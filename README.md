# Re:Claim

> *A Christmas shop that becomes your confession.*
> Kiroween 2026 submission, **Costume Contest** category.

**Overview**  
Re:Claim turns a familiar Christmas shop into an interactive haunting, where every object you take reveals something of the life behind it.

It begins with shopping at Reclaim & Co. Holiday Market. You can search, filter, browse live 3D products, inspect them from different angles and collect them in a cart.

Then a bat catches your attention.

Catch it, and its wings cover the screen. The lights change. The objects decay. The same familiar storefront becomes a place where Christmas never quite ended.

A house that remembers you. The snow globe, television, mirror and family portrait share a familiar house and the same trapped soul, revealed through hands against glass, watching eyes and haunting faces.
The lives left behind. The doll, the bear it holds and the little shoes carry traces of those who once called it home. Across the other objects, unexplained movements betray an unseen presence.
A search for a way out. A letter, a watch, a sand timer, a typewriter and a telephone deepen the need to escape, to reach someone, to find help before time slips away.
The face in the photograph. Finally, the camera turns towards you. As the photograph develops, it reveals your own face.
The price of leaving. Checkout asks for time, age or a memory. Accepting the bargain brings the final apparition, a confession and the return of Christmas.

The intended audience includes people who enjoy interactive stories, and for shoppers, students and designers curious about how interfaces influence their choices. It is a designed experience, not a real payment service.

**Story and design philosophy:** [.kiro/specs/reclaim/STORY.md](.kiro/specs/reclaim/STORY.md)

**Content note:** fictional war, blood, psychological horror, brief darkness effects. Nothing flashes more than three times per second. Reduced motion is supported.

## Links

- Live app: _TBD_
- Demo video (YouTube): _TBD_
- Devpost: _TBD_

## Documentation

| Document | What it covers |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, visitor workflow and rendering diagrams |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Every technology and version, and how the frontend draws everything without image files |
| [docs/SUBMISSION.md](docs/SUBMISSION.md) | Devpost text, testing instructions for judges, submission checklist |
| [docs/KIRO_USAGE.md](docs/KIRO_USAGE.md) | How Kiro was used: specs, steering, hooks, property tests, agents |
| [docs/KIROWEEN_RULES.md](docs/KIROWEEN_RULES.md) | Hackathon rules summary |
| [docs/CREATIVE_DIRECTION.md](docs/CREATIVE_DIRECTION.md) | Story and visual direction |
| [deploy/README.md](deploy/README.md) | AWS and GitHub setup for the automatic deploy |
| [ASSETS.md](ASSETS.md) | Third-party assets (fonts) and their licences |

![Re:Claim system architecture](docs/diagrams/architecture.svg)

## What it does

Re:Claim turns a familiar Christmas shop into an interactive haunting, where every object you take reveals something of the life behind it.

It begins with shopping at Reclaim & Co. Holiday Market. You can search, filter, browse live 3D products, inspect them from different angles and collect them in a cart.

Then a bat catches your attention.

Catch it, and its wings cover the screen. The lights change. The objects decay. The same familiar storefront becomes a place where Christmas never quite ended.

**Layers of discovery, layers of meaning.** The storefront opens into another world, and its objects reveal smaller worlds within it. As you move deeper, the distance between the haunting and your own life begins to close. What first appears strange gradually becomes familiar—and more unsettling.

### The haunted objects

**A house that remembers you.** The snow globe, television, mirror and family portrait share a familiar house and the same trapped soul, revealed through hands against glass, watching eyes and haunting faces.

**The lives left behind.** The doll, the bear it holds and the little shoes carry traces of those who once called it home. Across the other objects, unexplained movements betray an unseen presence.

**A search for a way out.** A letter, a watch, a sand timer, a typewriter and a telephone deepen the need to escape, to reach someone, to find help before time slips away.

**The face in the photograph.** Finally, the camera turns towards you. As the photograph develops, it reveals your own face.

**The price of leaving.** Checkout asks for time, age or a memory. Accepting the bargain brings the final apparition, a confession and the return of Christmas.

### Features

- **The Christmas shop:** search, categories, price filter, sort, grid and list view (all kept in the URL), a product view with a turnable live object, a cart drawer and a checkout.
- **Live objects:** all 24 products are real-time 3D, built in code. When the shop turns, one shared decay shader burns, tears, rots, dusts and ages the same objects in place.
- **The bat:** it hangs from the decorations and flies between perches. Over it the cursor becomes a reaching hand and the lights flicker. Catch it (click, Enter, or two taps) and it jerks round, lunges and covers the screen with its wings, and the shop turns in the dark.
- **The haunted shop:** palette, copy, menu and logo change, but the layout does not. Bats fly in the dark with glowing eyes, and brownouts come and go. A severed hand crawls up. A scarecrow creaks in the hero, a werewolf howls on a far tower, and skeletons move in the graveyard under the shelves.
- **Takes and consequences:** adding a product to the cart in the haunted shop is a Take. The object answers back inside its own picture:
  - the shoes walk to the cart;
  - the watch and the shop clock run backward;
  - the doll's head snaps round to you;
  - the letter opens on a photo;
  - the typewriter types a confession;
  - a face rises in the mirror;
  - the phone's receiver lifts and bleeds;
  - the candle goes out and its smoke shows a face;
  - black hands press against the snow globe from inside;
  - the camera turns to you and prints;
  - and so on for every product.
- **Closing time, checkout and the ending:**
  - On the way to checkout, dust sheets fall, eyes open and a sheet ghost passes.
  - You pay with time, age or a memory.
  - After Accept comes one tremor and one found-footage jump scare, then the final ghost appears. The screen goes black, and "Forgive me, Lord, for I have sinned." is written in blood. Then the shop returns with what you left behind.
  - A receipt lists every dark pattern the shop used, with the final line: "We never sent this data anywhere. Real shops can."
- **Echo:** the next visitor finds what the previous player left. No identifiers are stored.

## How we built it

The browser is the stage, and the products are its actors.

**React and TypeScript** provide the storefront. **Three.js, React Three Fiber and drei** bring its objects to life: Christmas products and an additional haunted discovery.

The models, surface textures, photographs and scenery are generated in code through geometry, shaders, Canvas 2D, inline SVG and CSS. A shared decay shader transforms the objects in place, preserving the connection between each Christmas object and its haunted counterpart.

### Rendering pipeline

A **pure story reducer** handles decisions and state. A separate **Director** controls timing, lighting and consequences. This separation lets us test the story's rules without waiting for animations.

**Zustand** connects the state to the interface, **local storage** preserves a run, and **GSAP** coordinates the sequences.

One shared WebGL canvas draws the shop's objects. A second context exists while the inspection dialog is open, allowing the product and its effects to appear correctly inside the browser's top layer.

### Echo service

The Echo service uses **Fastify and Node's built-in SQLite**. It stores an object, its condition and a timestamp without personal identifiers. Writes are validated and rate limited; a timeout and local fallback keep the story playable when the service is unavailable.

### Deploy

**Docker Compose** runs nginx and the API on AWS EC2. **GitHub Actions** checks the code before deployment, then uses GitHub OIDC and AWS Systems Manager to deploy with short-lived credentials.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the system diagram.

## How Kiro shaped the work

Entirely built by Kiro, guided by prompts and creative direction.

**Specs gave the story a structure.** We began in Kiro IDE with requirements, design and implementation tasks in `.kiro/specs/reclaim`. As the concept evolved, the specifications changed with it: the reveal trigger became a flying bat, and static product pictures became live objects.

**Steering kept the decisions consistent.** Dedicated documents carried the story direction, code conventions, accessibility expectations and hackathon requirements across development rounds.

**The agent helped turn feedback into visible changes.** We supplied written feedback and visual references. Built-in sub-agents developed groups of products from shared briefs, while the main agent integrated their work and reviewed the results.

**Property-based testing challenged our assumptions.** A coverage check found that only 55 of 1,000 generated runs reached the haunted state. We redesigned the generator to exercise later phases. Other tests exposed a negative-zero persistence mismatch and an API validator that silently removed unknown fields instead of rejecting them.

**Hooks capture repeatable checks.** Three hook configurations cover core property tests, asset-licence reminders and usage logging.

The project used **Kiro IDE** and its built-in sub-agents. MCP, Kiro Powers, custom agents and a Kiro Crew app were not used.

See [docs/KIRO_USAGE.md](docs/KIRO_USAGE.md) for the full development log.

## Challenges

**Keeping objects attached to their shelves.** A fixed WebGL canvas could lag behind the page during scrolling, making products appear to float away from their cards. Moving the canvas into the scrolling document kept the browser's movement and the rendered objects together.

**Making the reveal visible.** Glass could hide ghost meshes. Materials could retain an outdated shader. A moving receiver or emerging photograph could escape its frame. Visual review led to corrected materials, reserved animation bounds and more deliberate timing.

**Keeping the shop usable as it changes.** Keyboard-accessible DOM controls sit alongside the 3D rendering. Reduced-motion paths use fades or final states, while a no-WebGL fallback preserves the storefront interface. Further accessibility checks and device testing remain part of our next pass.

## Accomplishments

We built a story that draws visitors deeper through each layer of a familiar shop. Carefully chosen objects connect the haunting to memories of home, family and childhood, allowing visitors to feel the story through something of their own.

**Layers of discovery, layers of meaning.** The storefront opens into another world, and its objects reveal smaller worlds within it. As visitors move deeper, the distance between the haunting and their own lives begins to close. What first appears strange gradually becomes familiar—and more unsettling.

**A storyline carried by clues.** A recurring house, a familiar face, a bear seen in another object's arms. These connections let visitors piece the story together through observation and memory, giving each discovery meaning beyond its immediate reveal.

**Emotions rooted in everyday life.** Home, childhood, family, words left unsaid and time slipping away are experiences visitors can recognise. We used those connections to move between nostalgia, grief, fear and hope, allowing the story to reach people through their own memories.

**A carefully shaped emotional curve.** Quiet moments invite attention. Small disturbances create doubt. Recognition deepens the tension, while possible ways out offer brief hope. The journey builds towards a personal confrontation before finding release in forgiveness and the return of Christmas.

Together, these layers give visitors room to discover, remember and feel, making their own curiosity part of what carries the story forward.

## What we learned

A browser can hold more than a page. Building live 3D objects and letting them respond to ordinary shopping actions expanded what we imagined a website could be. A familiar interface could become a place to explore, with objects that seem to notice and answer the visitor.

**Detailed direction gives Kiro more to work with.** Explaining the intention, emotional context, references and expected behaviour helped Kiro connect the details and develop a fuller plan before building. Reviewing that interpretation early brought the implementation closer to what we had imagined.

**Tests need to reach the story they protect.** Passing property tests meant little when most generated runs never reached the haunted state. Measuring coverage taught us to examine what our tests actually explored, rather than trusting a green result alone.

**Visual work needs the same scrutiny.** An animation can run without errors and still reveal too little, move outside its frame or arrive at the wrong moment. Watching the result showed us whether the visitor could actually see and understand what the code intended.

**Frontend design is a form of painting with attention.** Composition, movement, stillness and timing guide where people look and what they feel. A single movement, placed carefully in a familiar setting, can suggest an unseen presence. The visitor's imagination completes what the screen leaves unsaid.

We learned that interaction can reach beyond the cursor. With the right context, a small response on a website can feel unexpectedly personal, turning something rendered in a browser into a moment of real unease.

## What's next

We want to develop Re:Claim into an embeddable interactive experience engine, allowing other websites to host memorable events around their own products.

A store could choose an occasion, describe the feeling it wants to create and connect its product catalogue. The engine would build an experience around those products, bringing together visual transformations, interactions, story cues and carefully timed reveals.

The proposed foundation is a client-side JavaScript SDK, added through a lightweight integration. It would render an experience layer alongside the existing website and connect to selected product and cart events through defined integration points, while preserving the store's core shopping flow.

An optional MCP server could later let an AI assistant configure event themes, map products to interactions and prepare experiences for the site owner to preview and approve. The SDK would deliver the experience in the browser; MCP would support its creation and management.

Our vision is to give stores a new way to celebrate: turning the products they already sell into experiences their visitors remember.

### With Docker

```sh
docker compose up --build
```

Open http://localhost:8080. nginx serves the Shop, and `/api` goes to the Echo service. Defaults can be changed in a `.env` file (see [.env.example](.env.example)). No secrets are needed.

### Without Docker

You need Node.js 24 or newer (tested on 26).

```sh
cd api && npm install && npm run dev      # Echo service on :3000
cd web && npm install && npm run dev      # Shop on http://localhost:5173 (proxies /api)
```

The Shop also runs without the API. The Echo is simply empty then.

**Fallback:** without WebGL2, or with `?nogl` in the URL, the cards show the product name on velvet instead of a live object.

## Tests

```sh
cd web && npm run typecheck && npm run lint && npm test   # 62 unit and property tests
cd api && npm run typecheck && npm test                   # 7 API tests
cd e2e && npm install && npx playwright install chromium && npm test   # desktop, 390 px phone, reduced motion
```

## Deploy

Every push to `main` is tested by GitHub Actions. If the tests pass, it is deployed to AWS EC2 through GitHub OIDC and AWS Systems Manager. No keys are stored and no SSH port is open. Setup: [deploy/README.md](deploy/README.md).

## Project layout

| Path | What |
| --- | --- |
| `web/` | The Shop: Vite, React, TypeScript, three.js / React Three Fiber |
| `api/` | Echo service: Fastify with Node's built-in SQLite |
| `e2e/` | Playwright tests |
| `.kiro/` | Kiro specs, steering and hooks used to build this project |
| `docs/` | Architecture, tech stack, submission text, Kiro usage log, rules notes |
| `deploy/` | EC2 deploy script and IAM policies |

## Accessibility and privacy

- **Accessibility:**
  - Both palettes meet WCAG AA contrast, which a unit test checks.
  - Every control works from the keyboard, and every 3D object has a DOM control with an accessible name.
  - `prefers-reduced-motion` replaces motion with end states and fades.
  - There is no audio in this build.
- **Privacy:**
  - No analytics, trackers or third-party requests. The only network call is the same-origin Echo API.
  - nginx access logs and API request logs are off, so no IP addresses or user agents are stored.

## Third-party software, services and terms

**APIs and data:** the app calls no third-party API at runtime and uses no external dataset.

**Libraries:** all open source and used under their licences. Exact versions are in each `package.json`.

| Library | Licence |
| --- | --- |
| React, React DOM, React Router, zustand, three.js, React Three Fiber, drei, Fastify, `@fastify/rate-limit`, Vite, Vitest, fast-check, ESLint, Prettier | MIT |
| TypeScript, Playwright | Apache-2.0 |
| GSAP | GSAP Standard "no charge" licence (https://gsap.com/standard-license), free for this use |

**Fonts:** Fraunces, Inter and Creepster, all SIL Open Font License 1.1, self-hosted from `@fontsource` packages. See [ASSETS.md](ASSETS.md).

**Services:**
- GitHub and GitHub Actions host the code and run CI, under the GitHub Terms of Service.
- AWS (EC2, Systems Manager, IAM) hosts the app, under the AWS Customer Agreement.
- Docker images `node:26-alpine` and `nginx:stable-alpine` are used under their licences.

**Images, models, sound:** none. Every object, texture, "photo" and effect is made in code. The reference pictures used during development are not in the repository. See [docs/TECH_STACK.md](docs/TECH_STACK.md#where-the-pictures-come-from-there-are-no-image-files).

## Pre-existing code

None. All code in this repository was written during the Kiroween 2026 Submission Period (from Oct 30, 2026). The project uses only the open-source libraries listed above, including the three.js examples modules `RoomEnvironment` and `BufferGeometryUtils` that ship with the `three` package. No starter template was used.

## Status

Still open, tracked in [.kiro/specs/reclaim/tasks.md](.kiro/specs/reclaim/tasks.md):

- the storage descent behind "Load more"
- Tier B products
- a measured performance pass
- opt-in sound
- an uptime check until Jan 29, 2027
- the demo video and the Devpost submission

## How Kiro was used

See [docs/KIRO_USAGE.md](docs/KIRO_USAGE.md). The spec is in [.kiro/specs/reclaim](.kiro/specs/reclaim), steering in [.kiro/steering](.kiro/steering) and hooks in [.kiro/hooks](.kiro/hooks).

## License

[MIT](LICENSE) © 2026 Tanvir Ahmed
