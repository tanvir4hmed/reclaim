# Architecture

Re:Claim is a single-page web app backed by a very small API. The whole story and all of the drawing happen in the visitor's browser. The server has two jobs: it serves the files, and it keeps an anonymous **Echo** of what the last visitors left behind.

- [System architecture](#system-architecture)
- [Visitor journey](#visitor-journey)
- [Rendering pipeline](#rendering-pipeline)
- [Source layout](#source-layout)
- [Design principles](#design-principles)

---

## System architecture

![Re:Claim system architecture](diagrams/architecture.svg)

### In the browser

| Part | Where | Responsibility |
|---|---|---|
| **React UI** | `web/src/shop` | Pages and controls. Each visitor action becomes a story event. |
| **Story core** | `web/src/core` | A pure reducer that turns each event into the next story state. It has no DOM, timers or randomness, so property tests can cover it. |
| **Director** | `web/src/director` | Handles everything that takes time: the Reveal, closing time, the Accept sequence and each product's Take. It reads the state, dispatches events and starts effects. |
| **Stores** | `web/src/store.ts`, `fx/fxStore.ts` | zustand stores hold the state and save the story to `localStorage`. React re-renders from them. |
| **Rendering** | `web/src/gl`, `web/src/fx` | Code-only layers draw everything: DOM and CSS, inline SVG, Canvas 2D textures and WebGL2. See [TECH_STACK.md](TECH_STACK.md). |

### On the server

One EC2 instance runs two containers with Docker Compose.

| Part | Responsibility |
|---|---|
| **nginx** | Serves the built Shop and proxies `/api/` to the API container. Access logs are off. |
| **Echo service** | Fastify with fixed allowlists and a write rate limit. It never logs visitors. |
| **SQLite** | One table on a named volume. Each row holds only `product`, `condition` and a timestamp. |

### Delivery

Every push to `main` runs the tests. If they pass, GitHub Actions deploys through GitHub OIDC and AWS Systems Manager, then checks `/api/health`. Setup is in [deploy/README.md](../deploy/README.md).

---

## Visitor journey

![Re:Claim visitor journey](diagrams/story-flow.svg)

| # | Step | What happens |
|---|---|---|
| 1 | **The Christmas shop** | A working store: search, filters, live 3D products, a cart and a checkout, with a few dark patterns hidden in plain sight. |
| 2 | **A bat gets in** | A small bat flies around and perches on the decorations. Over the bat, the cursor becomes a reaching hand. |
| 3 | **Catch it** | A click, Enter, or two taps on a touch screen. The bat lunges and its wings cover the screen. |
| 4 | **The Reveal** | In the dark, a shared decay shader ages every object in place. |
| 5 | **The haunted shop** | Same layout and same cart, but new light and new copy. |
| 6 | **Take something** | Adding an item to the cart is now a *Take*. |
| 7 | **It answers back** | Each Take plays a reaction inside that object's own picture. |
| 8 | **Closing time** | On the way to checkout the power fails and a sheet ghost rises out of the dark. |
| 9 | **Checkout** | You pay with time, age or a memory. |
| 10 | **Accept** | One tremor, then the only jump scare in the experience. |
| 11 | **The confession** | "Forgive me, Lord, for I have sinned." is written in blood on black. |
| 12 | **Christmas again** | The opening shop returns. A receipt lists every dark pattern the shop used, and where. |

At Accept, the browser posts the product this visitor left behind to the Echo service. The next visitor's shop reads it when it opens.

---

## Rendering pipeline

![How the browser draws Re:Claim](diagrams/rendering.svg)

- **One shared WebGL canvas** draws every product in the shop. Each card gets a drei `<View>` that renders into that card's picture box.
- **A second WebGL context** exists only while the product view is open. It lives inside the native `<dialog>`, because nothing on the page can paint above the browser's top layer.
- **Input always goes to real DOM controls.** The canvases only paint. Every interactive 3D object has a DOM control with an accessible name.

The full layer order and the reasons behind it are in [TECH_STACK.md](TECH_STACK.md#the-two-webgl-canvases).

---

## Source layout

| Path | What lives there |
|---|---|
| `web/src/core` | Pure story reducer, types and persistence (no DOM, no timers) |
| `web/src/director` | Sequences, Take consequences, the Stage scheduler, the Echo client |
| `web/src/shop` | Shop UI components, design tokens, the haunted world backdrop |
| `web/src/gl` | Shop canvas, inspection canvas, materials, decay shader, procedural textures, model fitting |
| `web/src/products/<id>` | One folder per product: its 3D model and its Take |
| `web/src/fx` | Overlays and effects: bats, hands, ghosts, scares, the confession, the receipt |
| `web/src/styles` | CSS, one file per area |
| `web/tests` | Unit and property tests (Vitest, fast-check) |
| `api/src` | Echo service (Fastify, `node:sqlite`) and its tests |
| `e2e/tests` | Playwright tests: desktop, a 390 px phone, reduced motion |
| `.kiro/` | Specs, steering and hooks used to build the project |
| `deploy/` | EC2 deploy script and IAM policies |

---

## Design principles

- **One layout, two faces.** The haunted shop is the same DOM, the same grid and the same cart as the Christmas shop. Only light, palette, copy and the condition of the objects change. You can point at any haunted object and name what it was by day.
- **Story rules are separate from timing.** The reducer decides *what* happens and the Director decides *when*. That split lets the story's rules be tested without waiting for animations.
- **One anomaly at a time.** The Stage scheduler lets only one major effect play at once. The still shop around it is what makes it unsettling.
- **The shop keeps working.** Navigation, the cart and leaving the site always work, in both states.

The full design, with requirement numbers, is in [.kiro/specs/reclaim/design.md](../.kiro/specs/reclaim/design.md).
