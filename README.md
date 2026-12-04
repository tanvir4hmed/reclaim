# Re:Claim

> **Where Halloween comes home for Christmas.**

A Christmas shop that turns into an interactive haunting. Every object you take tells part of the story of the home it came from.

**Kiroween 2026 submission · Costume Contest category**

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

> **Content note:** fictional war, blood, psychological horror, brief darkness effects. Nothing flashes more than three times per second. Reduced motion is supported.

---

## Table of contents

- [Links](#links)
- [About](#about)
- [Features](#features)
- [Quick start](#quick-start)
- [Testing](#testing)
- [Project structure](#project-structure)
- [Architecture and tech stack](#architecture-and-tech-stack)
- [Built with Kiro](#built-with-kiro)
- [Accessibility](#accessibility)
- [Privacy](#privacy)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Third-party software and assets](#third-party-software-and-assets)
- [Kiroween 2026 submission notes](#kiroween-2026-submission-notes)
- [License](#license)

---

## Links

| | |
|---|---|
| Live app | <https://reclaim.qleam.com> |
| Demo video (YouTube) | <https://www.youtube.com/watch?v=T6o12X2S0S0> |
| Devpost | <https://devpost.com/software/re-claim-otx7bi> |
| Blog post | <https://dev.to/tanvir4hmed/reclaim-bringing-halloween-home-for-christmas-with-kiro-4c2d> |

---

## About

Halloween folklore tells of candles lit to guide lost souls home. But war had taken their house, and no one remained to kindle its flame. Halloween passed. Christmas came. Still, they waited. Who will guide the way home?

Re:Claim carries that unanswered plea into the glow of a Christmas storefront. Warmth spills across pre-loved treasures. Ribbons promise joy; cheerful offers invite you closer. Beyond the celebration stands a house ruined by war. Its belongings have found their way onto the shelves, each holding a memory of someone who once called it home. Take one, and its story unfolds.

A countdown whispers that time is running out. "Only one left" turns a passing glance into a hurried choice. A little extra finds its way into your basket, and the shop always offers one more reason to stay. With every choice, its cheerful promises grow darker, drawing you closer to the souls behind the things you take.

**Who it's for:** people who enjoy interactive stories, and shoppers, students and designers who are curious about how interfaces influence their choices.

> Re:Claim is a designed experience, **not** a real payment service.

Story and design philosophy: [`.kiro/specs/reclaim/STORY.md`](.kiro/specs/reclaim/STORY.md)

---

## Features

### The shop
You start out shopping at **Reclaim & Co. Holiday Market**. You can search, filter and browse live 3D products, turn them to see them from different angles and add them to a cart.

### The reveal
Then a bat catches your attention. Catch it, and its wings cover the screen. The lights change and the objects decay. The familiar storefront becomes a place where Christmas never quite ended.

### The story, told through objects
- **A house that remembers you.** The snow globe, television, mirror and family portrait share a familiar house and the same trapped soul, revealed through hands against glass, watching eyes and haunting faces.
- **The lives left behind.** The doll, the bear it holds and the little shoes carry traces of those who once called it home. Across the other objects, unexplained movements betray an unseen presence.
- **A search for a way out.** A letter, a watch, a sand timer, a typewriter and a telephone deepen the need to escape, to reach someone, to find help before time slips away.
- **The face in the photograph.** Finally, the camera turns towards you and flashes once. The print develops into her photograph, captioned "you, tonight".
- **The price of leaving.** Checkout asks for time, age or a memory. Accepting the bargain brings the final apparition, a confession and the return of Christmas.

### The receipt
When Christmas returns, a receipt lists every dark pattern the shop used on you and where it used it: the fake countdown, false scarcity, anchored discounts, the pre-checked add-on, confirmshaming, the item sneaked into your basket, social-proof pressure, tab-away nagging and the exit-intent plea. Real shops use the same tricks every holiday season.

### The Echo
The object you leave behind is passed anonymously to the next visitor, who finds it waiting in their shop.

### At a glance
- 24 live 3D products, each with a Christmas self, a haunted self and its own Take event
- One layout for both states: the haunted shop has the same pages, grid and cart
- Search, category filters, price range, sort, grid and list views, a cart drawer and a checkout
- Works with a mouse, a keyboard or touch, on desktop and on phones

---

## Quick start

### With Docker

```bash
docker compose up --build
```

Open <http://localhost:8080>. nginx serves the Shop and sends `/api` to the Echo service. You can change the defaults in a `.env` file (see `.env.example`). No secrets are needed.

### Without Docker

**Requirements:** Node.js 24 or newer (tested on 26).

```bash
cd api && npm install && npm run dev      # Echo service on :3000
cd web && npm install && npm run dev      # Shop on http://localhost:5173 (proxies /api)
```

The Shop also runs without the API. In that case the Echo is simply empty.

### No-WebGL fallback

Without WebGL2, or with `?nogl` in the URL, each card shows the product name on velvet instead of a live object.

---

## Testing

```bash
cd web && npm run typecheck && npm run lint && npm test   # 62 unit and property tests
cd api && npm run typecheck && npm test                   # 7 API tests
cd e2e && npm install && npx playwright install chromium && npm test   # 18 Playwright tests × desktop, 390 px phone, reduced motion
```

The Playwright suite starts the Shop's dev server itself. It runs one page at a time, because headless Chromium draws the 3D scenes in software and two parallel pages slow each other's timers.

---

## Project structure

| Path | What |
|---|---|
| `web/` | The Shop: Vite, React, TypeScript, three.js / React Three Fiber |
| `api/` | Echo service: Fastify with Node's built-in SQLite |
| `e2e/` | Playwright tests |
| `.kiro/` | Kiro specs, steering and hooks used to build this project |
| `docs/` | Architecture, tech stack, submission text, Kiro usage log, rules notes |
| `deploy/` | EC2 deploy script and IAM policies |

---

## Architecture and tech stack

*The browser is the stage, and the products are its actors.*

![Re:Claim system architecture](docs/diagrams/architecture.svg)

**Frontend.** React and TypeScript provide the storefront. Three.js, React Three Fiber and drei bring its objects to life: 23 Christmas products, plus a 24th that appears only in the haunted shop.

**Procedural assets.** The app ships no image, model or audio files. The models, surface textures, photographs and scenery are all generated in code using geometry, shaders, Canvas 2D, inline SVG and CSS. A shared decay shader transforms each object in place, so every Christmas object stays connected to its haunted counterpart.

**State and timing.** A pure story reducer handles decisions and state. A separate Director controls timing, lighting and consequences. Because the two are separate, the story's rules can be tested without waiting for animations. Zustand connects the state to the interface, local storage saves a run and GSAP coordinates the sequences.

**Rendering.** One shared WebGL canvas draws the shop's objects. While the inspection dialog is open, a second context exists so the product and its effects appear correctly inside the browser's top layer.

**Echo service.** The Echo service uses Fastify and Node's built-in SQLite. It stores an object, its condition and a timestamp, with no personal identifiers. Writes are validated and rate limited. A timeout and a local fallback keep the story playable when the service is unavailable.

**Infrastructure.** Docker Compose runs nginx and the API on AWS EC2.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/TECH_STACK.md`](docs/TECH_STACK.md) for details.

---

## Built with Kiro

The project was built entirely by Kiro, guided by our prompts and creative direction.

- **Specs gave the story a structure.** We started in Kiro IDE with requirements, design and implementation tasks in `.kiro/specs/reclaim`. The specs changed as the concept evolved: the reveal trigger became a flying bat, and static product pictures became live objects.
- **Steering kept the decisions consistent.** Dedicated steering documents carried the story direction, code conventions, accessibility expectations and hackathon requirements through each round of development.
- **The agent turned feedback into visible changes.** We supplied written feedback and visual references. Built-in sub-agents developed groups of products from shared briefs, and the main agent integrated and reviewed their work.
- **Property-based testing challenged our assumptions.** A coverage check found that only 55 of 1,000 generated runs reached the haunted state, so we redesigned the generator to exercise later phases. Other tests exposed a negative-zero persistence mismatch and an API validator that silently removed unknown fields instead of rejecting them.
- **Hooks capture repeatable checks.** Three hook configurations cover core property tests, asset-licence reminders and usage logging.

**Used:** Kiro IDE and its built-in sub-agents.
**Not used:** MCP, Kiro Powers, custom agents, a Kiro Crew app.

Specs: `.kiro/specs/reclaim` · Steering: `.kiro/steering` · Hooks: `.kiro/hooks`

**Read more:** [Blog post: Building Re:Claim with Kiro](https://dev.to/tanvir4hmed/reclaim-bringing-halloween-home-for-christmas-with-kiro-4c2d) · Full development log: [`docs/KIRO_USAGE.md`](docs/KIRO_USAGE.md)

---

## Accessibility

- Both palettes meet WCAG AA contrast, and a unit test checks this.
- Every control works from the keyboard, and every 3D object has a DOM control with an accessible name.
- `prefers-reduced-motion` replaces motion with end states and fades.
- There is no audio in this build.

---

## Privacy

- No analytics, trackers or third-party requests. The only network call is to the same-origin Echo API.
- nginx access logs and API request logs are turned off, so no IP addresses or user agents are stored.

---

## Deployment

Every push to `main` is tested by GitHub Actions. If the tests pass, it is deployed to AWS EC2 through GitHub OIDC and AWS Systems Manager, using short-lived credentials. No keys are stored and no SSH port is open.

Setup: [`deploy/README.md`](deploy/README.md)

---

## Roadmap

### Still open
Tracked in [`.kiro/specs/reclaim/tasks.md`](.kiro/specs/reclaim/tasks.md):

- [ ] The storage descent behind "Load more"
- [ ] Tier B products
- [ ] A measured performance pass
- [ ] Opt-in sound
- [ ] Further accessibility checks and device testing
- [ ] An uptime check until Jan 29, 2027
- [ ] The demo video and the Devpost submission

### Future vision
We want to develop Re:Claim into an **embeddable interactive experience engine**, so other websites can host memorable events around their own products.

A store could choose an occasion, describe the feeling it wants to create and connect its product catalogue. The engine would build an experience around those products, combining visual transformations, interactions, story cues and carefully timed reveals.

- **Client-side JavaScript SDK.** Added through a lightweight integration, it would render an experience layer alongside the existing website. It would connect to selected product and cart events through defined integration points and leave the store's core shopping flow unchanged.
- **Optional MCP server.** This could later let an AI assistant configure event themes, map products to interactions and prepare experiences for the site owner to preview and approve. The SDK would deliver the experience in the browser; MCP would support creating and managing it.

---

## Documentation

| Document | What it covers |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System architecture, visitor workflow and rendering diagrams |
| [`docs/TECH_STACK.md`](docs/TECH_STACK.md) | Every technology and version, and how the frontend draws everything without image files |
| [`docs/SUBMISSION.md`](docs/SUBMISSION.md) | Devpost text, testing instructions for judges, submission checklist |
| [`docs/KIRO_USAGE.md`](docs/KIRO_USAGE.md) | How Kiro was used: specs, steering, hooks, property tests, agents |
| [`docs/KIROWEEN_RULES.md`](docs/KIROWEEN_RULES.md) | Hackathon rules summary |
| [`docs/CREATIVE_DIRECTION.md`](docs/CREATIVE_DIRECTION.md) | Story and visual direction |
| [`deploy/README.md`](deploy/README.md) | AWS and GitHub setup for the automatic deploy |
| [`ASSETS.md`](ASSETS.md) | Third-party assets (fonts) and their licences |

---

## Third-party software and assets

**APIs and data.** The app calls no third-party API at runtime and uses no external dataset.

**Libraries.** All are open source and used under their licences. Exact versions are in each `package.json`.

| Library | Licence |
|---|---|
| React, React DOM, React Router, zustand, three.js, React Three Fiber, drei, Fastify, @fastify/rate-limit, Vite, Vitest, fast-check, ESLint, Prettier | MIT |
| TypeScript, Playwright | Apache-2.0 |
| GSAP | [GSAP Standard "no charge" licence](https://gsap.com/standard-license), free for this use |

**Fonts.** Fraunces, Inter and Creepster, all under the SIL Open Font License 1.1, self-hosted from `@fontsource` packages. See [`ASSETS.md`](ASSETS.md).

**Services.**
- GitHub and GitHub Actions host the code and run CI, under the GitHub Terms of Service.
- AWS (EC2, Systems Manager, IAM) hosts the app, under the AWS Customer Agreement.
- The Docker images `node:26-alpine` and `nginx:stable-alpine` are used under their licences.

**Images, models, sound.** None. Every object, texture, "photo" and effect is made in code. The only image files in the repository are three documentation diagrams in `docs/diagrams/`, written by hand as SVG and not used by the app. The reference pictures used during development are not in the repository. See [`docs/TECH_STACK.md`](docs/TECH_STACK.md).

---

## Kiroween 2026 submission notes

### Pre-existing code
None. All code in this repository was written during the Kiroween 2026 Submission Period (from Oct 30, 2026). The project uses only the open-source libraries listed above, including the three.js example modules `RoomEnvironment` and `BufferGeometryUtils` that ship with the `three` package. No starter template was used.

<details>
<summary><strong>Challenges</strong></summary>

- **Keeping objects attached to their shelves.** A fixed WebGL canvas could lag behind the page while scrolling, so products seemed to float away from their cards. Moving the canvas into the scrolling document kept the browser's movement and the rendered objects in sync.
- **Making the reveal visible.** Glass could hide ghost meshes. Materials could keep an outdated shader. A moving receiver or an emerging photograph could escape its frame. Visual review led to corrected materials, reserved animation bounds and more deliberate timing.
- **Keeping the shop usable as it changes.** Keyboard-accessible DOM controls sit alongside the 3D rendering. Reduced-motion paths use fades or final states, and a no-WebGL fallback keeps the storefront interface working.

</details>

<details>
<summary><strong>Accomplishments</strong></summary>

We built a story that draws visitors deeper through each layer of a familiar shop. Carefully chosen objects connect the haunting to memories of home, family and childhood, so visitors feel the story through something of their own.

- **Layers of discovery, layers of meaning.** The storefront opens into another world, and its objects reveal smaller worlds within it. As visitors go deeper, the distance between the haunting and their own lives begins to close. What first seems strange gradually becomes familiar, and more unsettling.
- **A storyline carried by clues.** A recurring house, a familiar face, a bear seen in another object's arms. These connections let visitors piece the story together through observation and memory, so each discovery means more than its own reveal.
- **Emotions rooted in everyday life.** Home, childhood, family, words left unsaid and time slipping away are experiences visitors recognise. We used them to move between nostalgia, grief, fear and hope, so the story reaches people through their own memories.
- **A carefully shaped emotional curve.** Quiet moments invite attention. Small disturbances create doubt. Recognition deepens the tension, while possible ways out offer brief hope. The journey builds to a personal confrontation, then finds release in forgiveness and the return of Christmas.

Together, these layers give visitors room to discover, remember and feel, and their own curiosity becomes part of what carries the story forward.

</details>

<details>
<summary><strong>What we learned</strong></summary>

- **A browser can hold more than a page.** Building live 3D objects that respond to ordinary shopping actions expanded what we imagined a website could be. A familiar interface could become a place to explore, with objects that seem to notice and answer the visitor.
- **Detailed direction gives Kiro more to work with.** Explaining the intention, emotional context, references and expected behaviour helped Kiro connect the details and develop a fuller plan before building. Reviewing its interpretation early brought the implementation closer to what we had imagined.
- **Tests need to reach the story they protect.** Passing property tests meant little when most generated runs never reached the haunted state. Measuring coverage taught us to check what our tests actually explored, rather than trusting a green result alone.
- **Visual work needs the same scrutiny.** An animation can run without errors and still reveal too little, move outside its frame or arrive at the wrong moment. Watching the result showed us whether the visitor could actually see and understand what the code intended.
- **Frontend design is a form of painting with attention.** Composition, movement, stillness and timing guide where people look and what they feel. A single movement, placed carefully in a familiar setting, can suggest an unseen presence. The visitor's imagination completes what the screen leaves unsaid.
- **Interaction can reach beyond the cursor.** With the right context, a small response on a website can feel unexpectedly personal, turning something rendered in a browser into a moment of real unease.

</details>

---

## License

[MIT](LICENSE) © 2026 Tanvir Ahmed
