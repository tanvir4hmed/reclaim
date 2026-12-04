# `.kiro/`: how Re:Claim was built with Kiro

> **For Kiroween 2026 judges:** this folder holds the specs, steering and hooks that guided Re:Claim, built entirely in Kiro IDE between Nov 15 and Dec 1, 2026. The full write-up is in [docs/KIRO_USAGE.md](../docs/KIRO_USAGE.md).

## Where to start

| If you have… | Read |
|---|---|
| 5 minutes | [`specs/reclaim/STORY.md`](specs/reclaim/STORY.md): the story and design philosophy |
| 10 minutes | [`docs/KIRO_USAGE.md`](../docs/KIRO_USAGE.md): how each Kiro feature was used, with concrete findings |
| Longer | [`specs/reclaim/requirements.md`](specs/reclaim/requirements.md), [`design.md`](specs/reclaim/design.md) and [`tasks.md`](specs/reclaim/tasks.md) |
| A terminal | `docker compose up --build` from the repo root, then open <http://localhost:8080> |

## What is in this folder

```
.kiro/
├── README.md                        This guide
├── specs/reclaim/
│   ├── requirements.md              40 requirements with EARS-style acceptance criteria
│   ├── design.md                    Architecture, state design and the property-test plan
│   ├── tasks.md                     Implementation tasks in 12 groups, with their status
│   └── STORY.md                     The story and design philosophy
├── steering/                        Always included in every agent session
│   ├── hackathon-rules.md           Kiroween 2026 compliance and Costume Contest goals
│   ├── design-direction.md          Palettes, composition and craft rules
│   └── code-conventions.md          TypeScript, React, 3D, testing and privacy rules
└── hooks/
    ├── core-property-tests.json     PostFileSave: runs the story property tests
    ├── assets-license-guard.json    PostFileCreate: asks for an ASSETS.md entry
    └── kiro-usage-log.json          PostTaskExec: prompts a usage-log entry
```

## Kiro features used

### 1. Spec-driven development

The agent turned Tanvir's written plan, a mockup board and chat decisions into **40 requirements**, then designed the architecture and broke it into **implementation tasks in 12 groups**, all before any code.

- The spec was **revised three times** as the concept evolved. The reveal trigger went from an offer notification, to a hiding ghost, to a flying bat. Product photos became live 3D objects.
- The design defined a **pure reducer** for the story and a separate **Director** for timing, so the story's rules can be property-tested without animations.
- A **quality gate** (task 4.5) required approval of the first live object, the pocket watch, before the pipeline was used for the other 23.

### 2. Steering docs

Three always-on files kept every change consistent across 17 feedback rounds. Two examples:

- *"Each horror effect must have a reason tied to the object or the story. No random jump scares."* Every product's Take is tied to what the object is, and there is exactly one jump scare.
- *One request, one change.* When a different ending was tried and rolled back, only the named pieces were restored from git history.

### 3. Property-based testing

Vitest and fast-check test the story reducer, the Director's flash limiter and Stage scheduler, the footprint path and the API allowlist. They caught three issues that unit tests missed:

- **Coverage gap:** only **55 of 1,000** generated runs reached the haunted state, so the generator was rewritten to reach every phase.
- **Persistence:** a `-0` rotation became `0` after a JSON round trip; the reducer now normalises it.
- **API validation:** Fastify silently stripped unknown fields; they are now rejected.

### 4. Agent hooks

Three hooks: story property tests run whenever core files are saved, a licence reminder fires when an asset is added, and a usage-log prompt follows each spec task.

### 5. Sub-agents

- **Scatter-gather (rounds 12–14):** four sub-agents built new products and background scenery in parallel from a shared written brief, while the main agent integrated and reviewed the results.
- **Pollers:** read-only sub-agents watched long Playwright runs while the main shell was busy.

### 6. Screenshot and measurement review

The agent drove Playwright to capture the shop and every Take, then reviewed the images itself. It also measured the live page frame by frame. This caught bat legs reading as rabbit ears, a pumpkin face buried in the geometry, footprints walking the wrong way, and a lunge that began before the screen was fully dark.

**Not used:** custom agents, MCP, Kiro powers, Kiro CLI, Web or Crew.

**Links:**
- Live app: <https://reclaim.qleam.com>
- Demo video: <https://www.youtube.com/watch?v=T6o12X2S0S0>
- Devpost: <https://devpost.com/software/re-claim-otx7bi>
- Blog post: <https://dev.to/tanvir4hmed/reclaim-bringing-halloween-home-for-christmas-with-kiro-4c2d>

## Timeline

| Date | Work |
|---|---|
| Nov 15 | Rules research, requirements, design, tasks; project setup |
| Nov 16 | Tasks 3–12 in one long session; quality gate; hooks created |
| Nov 21 | Realism round: code-only textures, the ruined street |
| Nov 22 | A Take for every product, inside the object itself |
| Nov 23–24 | Bat refinement from measurements and reference images |
| Nov 25 | Scroll-lag fix; parallel sub-agent builds |
| Nov 26 | Final ending, cleanup of unused code, submission docs |
| Dec 1 | README and documentation pass |
| Dec 2 | Final submission: Devpost, demo video, blog post for Bonus Prize |

## In numbers

| | |
|---|---|
| Requirements | 40 |
| Tasks | 79 in 12 groups |
| Feedback rounds | 17 |
| Live 3D products | 24, all generated in code |
| Web unit and property tests | 62 |
| API tests | 7 |
| Playwright tests | 18, run on desktop, a 390 px phone and reduced motion |
| Image, model or audio files in the app | 0 |

## Rules compliance

| Kiroween 2026 requirement | Status | Evidence |
|---|---|---|
| Working app built with Kiro | ✅ | Kiro IDE: specs, steering, hooks, sub-agents |
| `/.kiro` at the repo root, not in `.gitignore` | ✅ | This folder; see the note at the top of `.gitignore` |
| New project, started during the Submission Period | ✅ | Started Nov 15, 2026 (the period opened Oct 30) |
| Pre-existing code disclosed | ✅ | None beyond open-source libraries; see the README |
| Open-source licence detected by GitHub | ✅ | MIT `LICENSE` at the root |
| No secrets in the repository | ✅ | `.env.example` with placeholders only |
| Third-party assets licensed and listed | ✅ | OFL fonts in `ASSETS.md`; everything else is made in code |
| Everything in English | ✅ | All docs and UI text |
| App free for judges until Jan 29, 2027 | ✅ | Deployed at reclaim.qleam.com; monitoring active until Jan 29, 2027 |
