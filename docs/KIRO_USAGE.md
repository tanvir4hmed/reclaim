# How Kiro was used

Re:Claim was built entirely in **Kiro IDE** between Nov 15 and Dec 1, 2026, guided by written direction, feedback rounds and reference images from Tanvir Ahmed.

This document is the project's Kiro write-up. The first part follows the topics the Kiroween rules ask about. The second part is the development log, round by round, with concrete findings and numbers.

- [At a glance](#at-a-glance)
- [Kiro surfaces](#kiro-surfaces)
- [Spec-driven development](#spec-driven-development)
- [Steering docs](#steering-docs)
- [Agent hooks](#agent-hooks)
- [Property-based testing](#property-based-testing)
- [The agent and its sub-agents](#the-agent-and-its-sub-agents)
- [Custom agents, MCP and Kiro powers](#custom-agents-mcp-and-kiro-powers)
- [What we learned](#what-we-learned)
- [Development log](#development-log)

---

## At a glance

| Kiro feature | Used | Where | What it changed |
|---|---|---|---|
| **Kiro IDE** | ✅ | The whole project | Research, specs, code, tests, review and docs in one place |
| **Specs** | ✅ | `.kiro/specs/reclaim/` | 40 requirements, a design and implementation tasks before any code; revised three times as the concept changed |
| **Steering** | ✅ | `.kiro/steering/` (3 files) | Rules, design direction and code conventions held steady across 17 feedback rounds |
| **Hooks** | ✅ | `.kiro/hooks/` (3 files) | Property tests on save, licence reminders for assets, usage-log prompts |
| **Property-based testing** | ✅ | `web/tests/core`, `web/tests/director`, `api/src` | Found a coverage gap, a `-0` persistence bug and an API validator that silently accepted bad input |
| **Built-in sub-agents** | ✅ | Rounds 12–14 and long test runs | Parallel product builds from a shared brief; read-only pollers |
| Custom agents | ❌ | — | Not needed; see below |
| MCP | ❌ | — | The agent's built-in tools covered research and verification |
| Kiro powers | ❌ | — | Not used |
| Kiro CLI, Web, Crew | ❌ | — | Only the IDE was used |

**Numbers:** 40 requirements · 12 task groups · 17 feedback rounds · 24 live 3D products · 62 web unit and property tests · 7 API tests · 18 Playwright tests on three device profiles · 0 image, model or audio files in the app.

---

## Kiro surfaces

We used **Kiro IDE** only. It handled the whole loop in one place: researching the hackathon rules and past winners, writing the specs, building the app, running tests and Playwright captures, reviewing screenshots and writing the documentation.

Kiro CLI, Kiro Web and Kiro Crew were not used, so we cannot compare them from experience.

---

## Spec-driven development

### How the specs are structured

| File | What it holds |
|---|---|
| [`requirements.md`](../.kiro/specs/reclaim/requirements.md) | 40 requirements with EARS-style acceptance criteria, drafted by the agent from Tanvir's written plan, a mockup board and chat decisions |
| [`design.md`](../.kiro/specs/reclaim/design.md) | The architecture: layer stack, a pure reducer as the testable story core, a Director for timing and light, a shared decay shader, and a property-test plan mapped to requirement numbers |
| [`tasks.md`](../.kiro/specs/reclaim/tasks.md) | Implementation tasks in 12 groups, each linked to requirements, with a **quality gate** (task 4.5): Tanvir approved the first live object before the pipeline was used for the rest |
| [`STORY.md`](../.kiro/specs/reclaim/STORY.md) | The narrative and design philosophy |

### The spec changed with the concept

The spec was revised three times on Nov 15, before any code was written:

1. **First draft.** The reveal was triggered by an offer notification. Tanvir replaced it with a hiding cloth ghost, because judges might miss a notification that expires by itself. The agent added a WCAG 2.3.1 flash limit to the ghost's storm flicker, a two-tap rule for touch screens and keyboard access. Sound moved to the last phase.
2. **Revision 2.** A story and psychology section was added. Product photos became real-time 3D "live objects" (Requirement 31). A **Stage** rule allowing one anomaly at a time was added for pacing, along with new consequences for many products, ten more anomalies (Requirement 32) and a director mode (Requirement 33). The agent also flagged that embedding the official Kiro logo might conflict with the rules (section 11), so the ghost became an original homage instead.
3. **Revision 3.** Tanvir replaced the hiding ghost with a **bat** that flies around the shop. Catching it triggers the Reveal in the dark of its wings. The agent rewrote Requirements 8–9, replaced every "Ghost" reference across the spec with a script, and then checked that none were left.

### The design caught problems before the code did

While designing, the agent realised that one WebGL context cannot sit both under the product view's blur and above it. It changed Requirement 27.2 to allow a second context only while a product is being inspected. That decision survived unchanged to the final build.

### Specs compared with vibe coding

The specs gave the project its **skeleton**: the reducer/Director split, the layer order, the Stage rule and the test plan were all decided on day one and never had to be undone. The later rounds were closer to directed iteration: Tanvir wrote feedback, often with reference images, and the agent turned each request into a numbered brief (saved in `docs/prompts/`) before building.

The combination worked well. The spec made large changes cheap, because the architecture already had a place for them. Swapping the radio for a television, or removing three products, touched a known set of files. Free-form iteration on top of that skeleton kept the creative work fast.

---

## Steering docs

Three always-on steering files in `.kiro/steering/`:

| File | What it enforces |
|---|---|
| `hackathon-rules.md` | Kiroween 2026 compliance: never ignore `/.kiro`, keep the MIT licence, no pre-existing code, record every asset licence, English only, keep the app live until Jan 29, 2027, and the Costume Contest goals |
| `design-direction.md` | Palettes for both states, composition cues from the mockup, and craft rules: one layout for both states, *every horror effect needs a reason tied to the object*, slow and deniable motion over loud motion, a reduced-motion version of everything |
| `code-conventions.md` | Strict TypeScript, a pure `src/core`, one folder per product, only two `<Canvas>` elements ever, a DOM control for every 3D object, pinned dependencies, no analytics and no logged identifiers |

**The rule that mattered most:** *one request, one change.* Late in the project, when Tanvir tried a different final scare and then rolled it back, the agent reverted only that commit and restored exactly the pieces he named from git history (`git checkout <sha> -- <file>`), instead of rewriting them. Without a firm rule against unrequested edits, late feedback rounds tend to break things that already work.

The craft rule *every effect needs a reason* shaped the whole Take system: each product's scare is tied to what the object is, and there is exactly one jump scare in the experience.

---

## Agent hooks

| Hook | Trigger | Action |
|---|---|---|
| `core-property-tests.json` | **PostFileSave** on `web/src/core` and the Director's pure modules (`flash`, `stage`, `footprints`) | Runs `vitest run tests/core tests/director`, so the story invariants (cart unchanged by the Reveal, flash limit, Stage rule) are checked the moment a file is saved |
| `assets-license-guard.json` | **PostFileCreate** under `web/public` | Reminds the agent to add the source and licence to `ASSETS.md` before committing, as the Kiroween rules require |
| `kiro-usage-log.json` | **PostTaskExec** | After each spec task, prompts a dated entry in this file, recording only what actually happened |

The hooks were created on Nov 16, during the first long build session, and take effect from the next session. The assets hook never had anything to catch, because every visual was made in code and nothing was ever added to `web/public`. That was a design choice the hook helped keep honest.

---

## Property-based testing

Property tests use **fast-check** with Vitest, and they caught three problems that example-based unit tests would not have.

### What the properties cover

| Area | Properties | Requirements |
|---|---|---|
| **Story reducer** | The cart is unchanged by the Reveal; only `BAT_CAUGHT` leaves the day state; Weight and act only grow; each consequence plays once; checkout needs the agreement; reset works; save and load round-trip exactly | 6, 10, 12, 22, 37 |
| **Director** | The flash limiter never exceeds three flashes per second; the Stage scheduler keeps one major anomaly at a time | 26.5, 34, 35 |
| **Footprints** | The shoe-print path alternates feet and ends at the cart | 13 |
| **Echo API** | Only allowlisted values are accepted | 24 |

### What they caught

1. **A green test that tested almost nothing.** The first reducer properties all passed. The agent then added a coverage test that counts how many generated runs reach each story phase. Only **55 of 1,000** random runs ever reached the haunted state, so the properties about checkout, Accept and the ending were almost never exercised. The generator was rewritten to mix random events with scripted visitor actions (catch the bat, take a few items, go through checkout), and the coverage test now enforces minimum counts per phase.
2. **`-0` broke save and load.** On one random seed, a lasting mark with rotation `-0` came back from JSON as `0`, so the loaded state did not equal the saved one. No hand-written unit test would have tried `-0`. The agent wrote two regression tests, confirmed they failed without the fix, then made the reducer normalise `-0` and reject non-finite mark coordinates.
3. **The API accepted what it should have rejected.** The allowlist property failed because Fastify's default JSON validation silently *strips* unknown fields and then accepts the request. AJV was configured to reject them instead.

The same session's contrast test on the design tokens also failed: the haunted button outline was 1.6:1 against the cards. A dedicated outline colour now lets both palettes pass WCAG AA.

---

## The agent and its sub-agents

### Screenshot review

The agent drove Playwright to capture the shop, the product view and each Take, then **looked at the images itself**. This caught problems no code review could: a doll's dress washing out pink, a bat whose legs read as rabbit ears, a pumpkin face buried under the rind, a ruined skyline running behind the hero text, footprints walking *away* from the viewer.

### Measuring instead of guessing

When the bat needed refining, the agent first wrote a capture spec that **measured** the live bat (its box, silhouette, ears and feet) on the deployed build. The Christmas and haunted bats turned out to be different sizes (36 × 88 px and 42 × 103 px); both now share one 28.8 × 70.5 px box. Later captures sampled the lunge every animation frame to confirm where the bat's face stops, and exposed a real bug along the way.

### Sub-agents

- **Scatter-gather builds (rounds 12–14).** Six new products went to three sub-agents with a shared written brief (conventions, framing, Take timing, lint rules), and the haunted background additions went to a fourth. Meanwhile the lead agent did the registry, thirteen fixes and the review. Burst screenshots then showed where the sub-agents' builds had drifted from the reference images.
- **Pollers.** While the main shell was busy with a long Playwright run, read-only sub-agents polled the log and screenshot files.

---

## Custom agents, MCP and Kiro powers

- **Custom agents:** none defined. The built-in agent and sub-agents, held in line by the steering files and shared written briefs, covered every role we needed.
- **MCP:** not used. The agent's built-in web fetch, shell and file tools covered rule research and verification. For example, before installing anything, the agent searched the web and found that the dev machine's Node 20 had reached end of life, so Tanvir upgraded to Node 26.
- **Kiro powers:** not used.

---

## What we learned

1. **Detailed direction gives Kiro more to work with.** Intention, emotional context, references and expected behaviour produced a fuller plan before building. Reviewing that plan early kept the build close to the vision.
2. **A green test is not evidence on its own.** Measure what the generator actually reaches.
3. **Look at the result.** An animation can run without errors and still reveal too little, leave its frame or arrive at the wrong moment. Screenshots reviewed by the agent caught what code review could not.
4. **Measure before you refine.** Numbers from the live page settled questions that opinions could not.
5. **One request, one change.** A rule against unrequested edits matters most late in a project.
6. **Diagnose flaky tests instead of retrying them.** Every intermittent failure in this project turned out to have a real cause.

---

## Development log

Concise, dated entries for each round. The feedback briefs for rounds 4–13 are saved in [`docs/prompts/`](prompts/).

### Nov 15: research, specs and setup

- **Research:** the agent read the hackathon rules and studied the 2025 winners (see [KIROWEEN_RULES.md](KIROWEEN_RULES.md)).
- **Specs:** requirements, design and tasks were written and revised three times, as described [above](#spec-driven-development).
- **Task 1, setup:** the agent found that Node 20 had reached end of life on Apr 30, 2026, and Tanvir upgraded to Node 26 LTS. npm 11 blocked `better-sqlite3`'s native install script, so instead of approving a native build, the agent switched the Echo service to Node's built-in `node:sqlite`. That also removed a native build from the Docker image. It turned off Fastify's default request logs because they include client IP addresses (Requirement 24.4).
- **Tasks 2–3:** the reducer, persistence and the first property tests. These uncovered the coverage gap and the `-0` bug, and the contrast test fixed the haunted outline colour.

### Nov 16: tasks 3–12 in one long session

Tanvir granted blanket execution permission, and the agent worked through the plan.

- **Quality gate:** the agent screenshotted the day shop, the product view and the haunted grid, and reviewed them. The pocket watch passed; the doll's dress, the flat shoes and the over-dusted typewriter were tuned.
- **API:** the allowlist property caught Fastify silently stripping unknown fields.
- **End-to-end tests found three real bugs:**
  1. A quick second Add to Cart lost its consequence because the Stage refused it. Consequences now queue.
  2. Fast typing followed by Escape raced async router navigation. The shop query moved to a synchronous store, mirrored to the URL with `replaceState`.
  3. A quick second tap on the bat read stale React state. The handler now reads the store.
- **React Compiler lint rules** flagged refs written during render, `setState` in effects, `Math.random` in render and hook-value mutation. Each was refactored, not silenced.
- The three hooks were created.

### Nov 21: realism

Tanvir asked for realistic objects, a scarier bat, a skeleton-hand cursor, clear cart confirmation and stock limits, a fast checkout ghost and a shadow lady in the mirror.

- **Code-only realism:** generated surface textures (wood grain, leather, knit, fur, paper, metal, ceramic, wax) feed the shared material factory. The hero became a live 3D still life with a procedural ruined street behind it after the Reveal.
- **Screenshot review caught:** the skyline running behind the hero text, the flipped bat's legs reading as rabbit ears, and a bat hanging over a category title.
- **A flaky test diagnosed:** catches failed only in full runs. A probe showed the Reveal takes about 2.5 s on its own, but with two parallel workers, software WebGL starved the timers. The suite now runs one worker and reports the exact lunge step if the Reveal stalls.
- New coverage for the "Added to your cart" toast and the stock-limit refusal.

### Nov 22: rounds 2–5, a Take for every product

- **Round 2:** the bat was redrawn from reference images. The haunted hero's world was painted in code: red moon, smoke, gothic ruins, a Ferris wheel, rubble, embers and the XMAS → HALLOWEEN sign. Every product gained idle haunted life, and the jump scare after Accept was added.
- **Round 3:** a Take scare for every product, each tied to its object's story. A screenshot spec triggered them all in one run. Review caught footprints walking the wrong way, a teddy scene that read as a plain slit, and a blurry lunge (now laid out at full size and scaled *down*).
- **Round 4:** Tanvir asked for every Take to happen *in the object itself*, not as text overlays. The agent wrote the request up as a reusable brief and built a `useTaken` hook that shows each model's end state honestly on reload or under reduced motion. Then it rebuilt each Take inside its model.
- **Round 5:** an architectural finding. Several Takes appeared only after the product view closed, because the native `<dialog>` lives in the browser's top layer. The agent added a `TopLayer` portal so effects render *inside* the open dialog, plus a screenshot test that takes items from the product view to prove it.

### Nov 23–24: rounds 6–10, the bat

- **Round 6:** the agent **measured** the live bat before changing it and unified the two states' sizes (see [above](#measuring-instead-of-guessing)). The ears were halved without compounding the existing scale, and the anatomy was refined. The same round fixed the pocket watch running forward in the full view after being taken.
- **Round 7:** the bat now flies at the size it hangs at. The reference image was missing, so the agent said so and worked from the written brief. Frame-by-frame sampling exposed a bug: on slow renderers the dark step began while the black shade was still partly transparent, because a killed GSAP tween left its inline opacity behind.
- **Round 8:** the pocket watch's time became a pure function of the wall clock and the stored take time, with a unit test. Many Takes were rebuilt inside their models. Findings: a shader field with a different name in three.js's physical material; transmission glass hiding transparent meshes; a stale opaque shader on a reused material; blood that rendered as dark lumps; and a phone-only stall caused by footprints landing off a 390 px screen.
- **Round 9:** with the reference image now attached, the flying bat was redrawn from it. The lunge grows at a constant proportional rate, so the approach reads as a glide rather than a late rush.
- **Round 10:** the scripted turn was replaced by a Bézier flight path. Wing beats are driven from JavaScript with one continuous phase, so fast day flapping slows into wide strokes without a jump. The whole catch got faster (2.49 s → 2.12 s). The e2e run then failed on a machine at 80–100 % CPU, including unrelated tests; Tanvir chose to push with typecheck, lint and unit tests passing and re-run e2e afterwards.

### Nov 24: round 11, framing and physical layering

- **Framing:** the product view measures each model's visible bounds and moves the camera until it fits. Models whose Take grows beyond their resting shape reserve that space from the start.
- **Physical layering:** the envelope became separate meshes, so the letter is hidden by real occlusion. A clipping plane cuts the camera's print at its slot.
- **The doll** was rebuilt from a reference image, measured in units of her height.
- Screenshot review caught eyelids covering the eyes, a sliver in the envelope flap, overlapping footprints, a smoke ghost made of dots and a blood message too small to read.

### Nov 25: rounds 12–13, scroll lag and parallel builds

- **Scroll lag, found by reasoning about the compositor:** the fixed canvas redrew a frame *after* the browser had already scrolled the page on its own thread, so the objects floated. The canvas became a strip inside the scrolling document, slid to the scroll position each frame, so the browser carries it with the page. The darkness overlay moved above the canvas so objects dim with the page.
- **Scatter-gather sub-agents:** the hourglass, sleigh and reindeer, oil lamp, jack-in-the-box, nutcracker and a talking board were built in parallel, plus the scarecrow, werewolf and graveyard skeletons.
- **Removed products:** the cake, tin soldier and glass ornament, across ids, catalog, models, consequences, the API allowlist and tests.
- **A phone-only failure traced by a probe:** the single grid column changed width by about a pixel because a card's content set its minimum width. `min-width: 0` fixed it.
- **Round 13:** one shared size measure for every product (`gl/fit.ts`). Sub-agents rebuilt the candle and its smoke ghost, the instant camera and the telephone from reference images. The ghost photo became one shared drawing for the letter and the camera. The teddy's timing was *coupled* rather than tuned: the bear is cut a fixed time after the sword stroke appears, however late the overlay mounts. The talking board was removed.

### Nov 26: rounds 14–17, the ending and cleanup

- **Round 14:** the television replaced the radio. The doll, shoes, candle and teddy were rebuilt by sub-agents from reference images, and product sizes are remembered across reloads.
- **Credits running low:** Tanvir asked to develop and push without browser testing. The agent kept typecheck, lint and unit tests as a gate before every push, because a failing CI build blocks the deploy.
- **Rounds 15–17:** a different final scare was tried and rolled back with surgical restores from git history. The ending now goes from the last ghost to black, and to "Forgive me, Lord, for I have sinned." written in blood.
- **Cleanup:** the agent wrote a throwaway script to walk the import graph from `main.tsx` and check every export, dependency and CSS class. It removed an unused `postprocessing` dependency, an orphaned component, six unused exports, an empty nginx route and about 80 dead CSS rules.
- **Submission docs:** the architecture and tech-stack docs, three hand-written SVG diagrams and `.env.example` were written from the code itself (`package.json` files, Dockerfiles, nginx config, the CI workflow and the API routes).

### Dec 1: final documentation

The README was reorganised and the `.kiro/` folder was given a guide for judges.
