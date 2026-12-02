# Technology stack

This page lists every technology Re:Claim uses, with the exact versions pinned in the repository. It also explains how the frontend draws a whole haunted shop without a single image file.

- [At a glance](#at-a-glance)
- [Frontend](#frontend)
- [Where the pictures come from](#where-the-pictures-come-from)
- [The two WebGL canvases](#the-two-webgl-canvases)
- [Motion, accessibility and privacy](#motion-accessibility-and-privacy)
- [Backend: the Echo service](#backend-the-echo-service)
- [Delivery](#delivery)

---

## At a glance

| Layer | Technology | Version | Licence |
|---|---|---|---|
| Language | TypeScript (strict, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`) | 6.0.3 | Apache-2.0 |
| Runtime | Node.js | 26 (24 or newer works) | MIT |
| Frontend build | Vite + `@vitejs/plugin-react` | 8.3.8 / 6.3.0 | MIT |
| UI | React + React DOM | 19.3.1 | MIT |
| Routing | React Router | 8.5.1 | MIT |
| State | zustand | 5.1.0 | MIT |
| 3D | three.js | 0.187.0 | MIT |
| 3D in React | `@react-three/fiber` (R3F) | 9.8.2 | MIT |
| 3D helpers | `@react-three/drei` (`View`, `PerspectiveCamera`, `OrbitControls`, `Decal`, `RoundedBox`) | 10.7.9 | MIT |
| Animation | GSAP | 3.15.1 | GSAP Standard "no charge" licence |
| Fonts | `@fontsource-variable/fraunces`, `@fontsource-variable/inter`, `@fontsource/creepster` | 5.3.0 | Packages MIT, fonts SIL OFL 1.1 |
| API server | Fastify + `@fastify/rate-limit` | 5.12.8 / 11.2.2 | MIT |
| Database | SQLite through Node's built-in `node:sqlite` | bundled with Node | Public domain (SQLite) |
| Unit tests | Vitest, jsdom, Testing Library | 5.1.0 / 31.0.1 / 16.3.3 | MIT |
| Property tests | fast-check | 4.10.2 | MIT |
| End-to-end tests | Playwright (`@playwright/test`, Chromium) | 1.65.1 | Apache-2.0 |
| Lint and format | ESLint, typescript-eslint, `eslint-plugin-react-hooks` (React Compiler rules), Prettier | 10.15.0 / 8.72.2 / 7.1.1 / 3.10.1 | MIT |
| Containers | Docker images `node:26-alpine`, `nginx:stable-alpine`; Docker Compose v2 | — | Apache-2.0 / BSD-2 (nginx) |
| Hosting | AWS EC2, AWS Systems Manager Run Command, IAM with GitHub OIDC | — | AWS Customer Agreement |
| CI/CD | GitHub Actions (`actions/checkout@v5`, `actions/setup-node@v5`, `aws-actions/configure-aws-credentials@v6.3.0`) | — | MIT |
| Built with | Kiro IDE (specs, steering, hooks, agent, sub-agents) | — | Kiro terms |

All dependency versions are pinned exactly. Every library is used under its open-source licence, and the app calls no third-party server at runtime.

---

## Frontend

### Start-up

1. nginx sends `index.html`, the hashed JS and CSS bundles from `/assets/`, and the `.woff2` font files. Everything comes from the same origin; there is no CDN.
2. `web/src/main.tsx` imports the three fonts and all the style sheets, then React mounts `<App>`.
3. `App.tsx` sets up the routes (`/`, `/product/:id`, `/checkout`, `/receipt`), the header, footer, cart drawer, the effects layer and the Director.
4. `gl/webgl.ts` checks for WebGL2. If it is available, and the URL has no `?nogl`, the 3D shop canvas is lazy-loaded as its own chunk. Without WebGL2, each card shows the product name on velvet and the rest of the shop works the same.

### The app's own parts

| Part | Where | What it does |
|---|---|---|
| **Story core** | `src/core` | A pure reducer. Events such as `BAT_CAUGHT`, `ADD_TO_CART`, `OPEN_CHECKOUT` and `ACCEPT` turn one story state into the next. It never touches the DOM, timers, `Math.random` or `Date.now`, so it can be property-tested. |
| **Director** | `src/director` | Everything with time in it. It runs the Reveal, closing time and Accept sequences, plays each product's Take, keeps one anomaly on the Stage at a time and talks to the Echo API. |
| **Stores** | `src/store.ts`, `fx/fxStore.ts`, `shop/useQuery.ts` | zustand. The story state is saved in `localStorage`, so a reload keeps the run. The shop query (search, filter, sort, view) is mirrored in the URL. |
| **Shop UI** | `src/shop` | React function components: header, hero, category tiles, filters, product grid and cards, the product view in a native `<dialog>`, the cart drawer and checkout. |
| **Effects** | `src/fx` | Overlays for the bats, the skeleton-hand cursor, the crawling hand, closing time, the jump scare and the confession. A `TopLayer` portal renders effects inside the open `<dialog>`, because the browser's top layer sits above every z-index. |

---

## Where the pictures come from

The app ships no PNG, JPG, GIF, WebP, GLB/GLTF, HDR or audio files. The only image files in the repository are the three SVG diagrams in `docs/diagrams/`, which document the project and are not used by the app. Everything a visitor sees is produced by one of five pipelines.

| Pipeline | What it draws | How | Main files |
|---|---|---|---|
| **DOM + CSS** | Layout, text, buttons, cards, fabric and glow, the blood-written confession | React components. The palettes are CSS variables written to `:root` from `shop/tokens.ts`, switched by `data-state="day"` or `"haunted"` on `<html>`. Gradients, shadows and `@keyframes` animations. | `shop/*.tsx`, `styles/*.css`, `fx/Overlays.tsx` |
| **Inline SVG** | Bats (hanging, flying, the lunge), the skeleton-hand cursor, the crawling hand, the jump scare, the scarecrow, werewolf and grave skeletons, shoe prints, slash marks, the logo, icons | SVG written as TSX: paths, gradients, `feTurbulence` and blur filters. One CSS data-URI SVG adds film grain to the scare. | `fx/BatSvg.tsx`, `fx/SkeletonHand.tsx`, `fx/JumpScare.tsx`, `shop/world/*.tsx`, `shop/icons.tsx` |
| **Canvas 2D** | Surface textures (wood, leather, fabric, knit, fur, paper, metal, ceramic, wax), labels and price tags, the "photo" in the letter and on the camera's print, the TV picture, the candle's smoke, the haunted world behind the hero (sky, red moon, ruined city, graveyard) | Seeded noise and 2D drawing calls paint off-screen canvases once. Most become `THREE.CanvasTexture` colour, bump and roughness maps; the backdrop is shown as a canvas element. | `gl/surfaces.ts`, `gl/canvasTex.ts`, `gl/pumpkinTex.ts`, `shop/world/paint*.ts`, product models |
| **WebGL2** | All 24 products, the hero still life, the pumpkin | three.js geometry built in code (lathe profiles, tubes, extrusions, merged parts). One material factory, `gl/materials.ts`, injects a shared decay shader through `onBeforeCompile`: its `uDecay` uniform goes from 0 to 1 at the Reveal, and every object burns, rots, gathers dust and tears in place. Custom GLSL `ShaderMaterial`s draw the candle flame, the smoke ghosts and the TV. Lighting comes from three.js `RoomEnvironment` through `PMREMGenerator`, generated at runtime, so there is no HDR file. | `gl/*.ts(x)`, `products/*/Model.tsx` |
| **Fonts** | All text, and lettering drawn into canvas textures | Fraunces, Inter and Creepster (SIL OFL 1.1) from `@fontsource`, bundled by Vite and self-hosted. Canvas text waits for `document.fonts.load`. | `main.tsx`, [ASSETS.md](../ASSETS.md) |

The reference pictures shared during development (mockups, and photos of a candle, a camera, a phone and a priest) were used only as visual references. None of them are in the repository or the build.

---

## The two WebGL canvases

### Shop canvas (`gl/ShopCanvas.tsx`)

One WebGL context draws the whole shop. Each card, the hero and the pumpkin get a drei `<View>` that renders into that element's box.

The canvas is a strip 40 % taller than the window, placed inside the scrolling page. Every frame it slides to the current scroll position. Between frames the browser scrolls it together with the page, so the objects never lag behind their cards. It redraws only when needed: on scroll, on resize and while something animates.

### Inspection canvas (`gl/InspectionCanvas.tsx`)

A second context exists only while the product view is open. It lives inside the native `<dialog>`, because nothing on the page can paint above the browser's top layer. `OrbitControls` let the visitor turn the object. Each renderer makes its own environment map, because a PMREM texture cannot be shared between WebGL contexts.

No other `<Canvas>` is allowed. This is a project rule in `.kiro/steering/code-conventions.md`.

### Layer order, bottom to top

1. **Page DOM:** shelves, text, buttons, the painted backdrop
2. **Shop canvas:** the 3D objects inside their card boxes
3. **Darkness overlay** (z 4): brownouts dim the page and the 3D objects together
4. **Effects overlays:** bats, the crawling hand, ghosts, Take scares
5. **Product view `<dialog>`** in the browser's top layer, with the inspection canvas and the `TopLayer` effects
6. **After Accept only:** the confession screen (z 80) and the jump scare (z 90)

The canvases only paint. Pointer and keyboard input always go to real DOM controls, and every interactive 3D object has a DOM hit proxy with an accessible name.

---

## Motion, accessibility and privacy

- **Animation:** GSAP timelines for the bat's flight, the lunge and the story sequences; CSS keyframes for overlays; per-frame updates in R3F `useFrame` for the models.
- **Reduced motion:** with `prefers-reduced-motion`, every effect shows its end state or a fade, and each Take shows its final state.
- **Flashing:** no effect flashes more than three times per second.
- **Sound:** this build has no audio.
- **Storage:** `localStorage` keeps the story state, whether the ending was reached, the id of this visitor's own Echo, measured model sizes and the pocket watch's clock. Nothing leaves the browser except the Echo request.
- **Network:** the only runtime requests are a same-origin `GET /api/echo` when the shop opens and a `POST /api/echo` at Accept, each with a timeout. There are no analytics, trackers or third-party requests.

---

## Backend: the Echo service

**Fastify 5** on Node 26 (`api/src/app.ts`) with three routes:

| Route | Behaviour |
|---|---|
| `GET /api/health` | Returns `{ ok: true }`. |
| `GET /api/echo` | Returns the newest five echoes (`id`, `product`, `condition`), with `cache-control: no-store`. |
| `POST /api/echo` | Accepts `{ product, condition }`. Both values must come from fixed allowlists (`api/src/allowlist.ts`). Unknown fields are rejected, and the body limit is 1 KB. |

- **Rate limit:** 5 writes per minute per client. Clients are keyed by a salted SHA-256 hash of the address, kept only in memory. The salt changes every time the service starts.
- **No identifiers:** request logging is off, so no IP address or user agent is ever logged or stored.
- **Storage:** SQLite through Node's built-in `node:sqlite`, with no native build step and no ORM. One table, `echoes (id, product, condition, created_at)`, is trimmed to the newest 1,000 rows and kept on a named Docker volume.

---

## Delivery

- **Docker:** `web/Dockerfile` builds the Shop with `node:26-alpine` and serves `dist/` with `nginx:stable-alpine` on port 8080. `api/Dockerfile` builds the API and runs it as the `node` user on port 3000. `docker-compose.yml` joins the two and mounts the `echo-data` volume.
- **nginx** (`web/nginx.conf`): single-page fallback, the `/api/` proxy, access logs off, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, a `Permissions-Policy` that denies camera, microphone and geolocation, and a one-year cache for the hashed files in `/assets/`.
- **CI/CD** (`.github/workflows/ci-deploy.yml`): on every push to `main`, the test job runs `npm ci`, typecheck, lint, the unit and property tests, and the build for both `web` and `api`. Only if that passes, the deploy job signs in to AWS with GitHub OIDC (no stored keys), asks AWS Systems Manager to run `deploy/remote-deploy.sh` on the EC2 instance and checks `/api/health`. Details are in [deploy/README.md](../deploy/README.md).

See [ARCHITECTURE.md](ARCHITECTURE.md) for the diagrams.
