# Devpost submission

Ready-to-paste text for the Kiroween 2026 Devpost form, plus testing instructions for judges and a final checklist.

**Category:** Costume Contest · **Deadline:** Dec 4, 2026, 2:00 PM PT (Dec 5, 4:00 AM in Bangladesh) · **No edits after the deadline.**

Check every link before submitting. The rules are summarised in [KIROWEEN_RULES.md](KIROWEEN_RULES.md).

---

## Project name

Re:Claim

## Tagline

Where Halloween comes home for Christmas.

## Elevator pitch

A Christmas shop that sells what the war left behind, and shows you the tricks it used to sell it.

## Links

| | |
|---|---|
| Public repository | <https://github.com/tanvir4hmed/reclaim> |
| Live app | <https://reclaim.qleam.com> |
| Demo video (YouTube, under 3 minutes) | <https://www.youtube.com/watch?v=T6o12X2S0S0> |
| Devpost submission | <https://devpost.com/software/re-claim-otx7bi> |
| Blog post (Bonus Prize) | <https://dev.to/tanvir4hmed/reclaim-bringing-halloween-home-for-christmas-with-kiro-4c2d> |

---

## Inspiration

Halloween folklore tells of candles lit to guide lost souls home. But war had taken their house, and no one remained to kindle its flame. Halloween passed. Christmas came. Still, they waited. Who will guide the way home?

Re:Claim carries that unanswered plea into the glow of a Christmas storefront. Warmth spills across pre-loved treasures. Ribbons promise joy; cheerful offers invite you closer. Beyond the celebration stands a house ruined by war. Its belongings have found their way onto the shelves, each holding a memory of someone who once called it home. Take one, and its story unfolds.

Holiday shopping is also where online stores push hardest: countdowns that never end, "Only 1 left", add-ons that are already ticked, wording that shames you for saying no. A dark pattern is a quiet kind of haunting, something in the page that wants more from you than it says. We wanted people to *feel* those tricks rather than read about them, so the shop's cheerful pressure grows darker with every choice, until it brings you face to face with the souls behind the things you take.

## What it does

Re:Claim turns a familiar Christmas shop into an interactive haunting, where every object you take reveals something of the life behind it.

It begins with shopping at **Reclaim & Co. Holiday Market**. You can search, filter, browse 24 live 3D products, turn them to see every angle and collect them in a cart.

Then a bat catches your attention. Catch it, and its wings cover the screen. The lights change and the objects decay. The same storefront becomes a place where Christmas never quite ended. The layout stays exactly the same, so you can point at any haunted object and name what it used to be.

- **A house that remembers you.** The snow globe, television, mirror and family portrait share one house and one trapped soul, revealed through hands against glass, watching eyes and haunting faces.
- **The lives left behind.** The doll, the bear she holds and the little shoes carry traces of those who once called it home. Across the other shelves, unexplained movements betray an unseen presence.
- **A search for a way out.** A letter, a watch, an hourglass, a typewriter and a telephone deepen the need to escape, to reach someone, to find help before time runs out.
- **The face in the photograph.** Finally, the camera turns towards you, flashes once and prints *her* photograph, captioned "you, tonight".
- **The price of leaving.** Checkout asks you to pay with time, age or a memory. Accepting brings the one earned jump scare, a confession written in blood and the return of Christmas.
- **The receipt.** When the shop returns, a receipt names every dark pattern it used on you and where: the fake countdown, false scarcity, the pre-checked add-on, confirmshaming, the item sneaked into your basket and more.
- **The Echo.** The object you leave behind is passed anonymously to the next visitor.

**Who it is for:** people who enjoy interactive stories, and shoppers, students and designers curious about how interfaces influence their choices. It is a designed experience, not a real payment service.

## How we built it

*The browser is the stage, and the products are its actors.*

- **Frontend:** React 19 and TypeScript on Vite 8. three.js with React Three Fiber and drei brings the objects to life. zustand holds state, local storage preserves a run, and GSAP coordinates the sequences.
- **Everything is drawn in code.** The app ships no image, model or audio files. Every model, texture, "photo" and backdrop is generated at runtime with geometry, shaders, Canvas 2D, inline SVG and CSS. A shared decay shader transforms every object in place, preserving the link between each Christmas object and its haunted self.
- **Story and timing are separate.** A pure story reducer handles decisions and state. A separate Director controls timing, lighting and consequences. This lets us property-test the story's rules without waiting for animations.
- **Rendering:** one shared WebGL canvas draws all the shop's objects. A second context exists only while the inspection dialog is open, so the product and its effects appear correctly inside the browser's top layer.
- **The Echo service** runs on Fastify with Node's built-in SQLite. It stores an object, its condition and a timestamp, with no personal identifiers. Writes are validated against allowlists and rate limited; a timeout and local fallback keep the story playable if the service is down.
- **Delivery:** Docker Compose runs nginx and the API on AWS EC2. GitHub Actions tests every push, then deploys with GitHub OIDC and AWS Systems Manager, using short-lived credentials. No keys are stored and no SSH port is open.

Details: [TECH_STACK.md](TECH_STACK.md) and [ARCHITECTURE.md](ARCHITECTURE.md).

## How we used Kiro

Re:Claim was built entirely with Kiro IDE, guided by our prompts and creative direction. The full write-up is in [KIRO_USAGE.md](KIRO_USAGE.md).

- **Spec-driven development.** We began with requirements (EARS-style acceptance criteria), a design and implementation tasks in `.kiro/specs/reclaim`, before any code. As the concept evolved, the specs changed with it: the reveal trigger became a flying bat, and static product pictures became live 3D objects. A quality gate made us approve the first live object before the pipeline was used for the rest.
- **Steering docs.** Three always-on files carried the hackathon rules, the design direction and the code conventions across every development round: one layout for both states, an effect only with a reason, reduced-motion alternatives, no unrequested changes.
- **Property-based testing.** A coverage check found that only 55 of 1,000 generated runs reached the haunted state, so we redesigned the generator to exercise later phases. Other properties exposed a `-0` persistence mismatch and an API validator that silently removed unknown fields instead of rejecting them.
- **Agent hooks.** Three hooks: one runs the core property tests when story files are saved, one asks for a licence entry when an asset is added, and one prompts a usage-log entry after each spec task.
- **Agent and sub-agents.** We supplied written feedback and visual references round by round. The agent checked its own work with Playwright screenshots and frame-by-frame measurements. Built-in sub-agents built groups of products in parallel from a shared brief, while the main agent integrated and reviewed their work.
- **Not used:** MCP, Kiro powers, custom agents and Kiro Crew.

## Challenges we ran into

- **Keeping objects attached to their shelves.** A fixed WebGL canvas lagged behind the page while scrolling, so products seemed to float away from their cards. Moving the canvas into the scrolling document kept the browser's movement and the rendered objects in sync.
- **Making the reveal visible.** Glass hid ghost meshes. Materials kept an outdated shader. A lifted receiver or an emerging photograph escaped its frame. Visual review led to corrected materials, reserved animation bounds and more deliberate timing.
- **The browser's top layer.** A native `<dialog>` sits above every z-index, so effects inside the product view needed a portal, and the inspection needed its own WebGL context.
- **Haunted but usable.** Both palettes pass WCAG AA, effects never flash more than three times per second, every effect has a reduced-motion version, and every 3D object has a keyboard-reachable DOM control.

## Accomplishments that we're proud of

- **Layers of discovery.** The storefront opens into another world, and its objects reveal smaller worlds within it. As visitors move deeper, the distance between the haunting and their own lives begins to close.
- **A storyline carried by clues.** A recurring house, a familiar face, a bear seen in another object's arms. Visitors piece the story together through observation and memory.
- **A carefully shaped emotional curve.** Quiet moments invite attention, small disturbances create doubt, and possible ways out offer brief hope, before a personal confrontation and release in the return of Christmas.
- **One shop, two states, all in code.** 24 live 3D products and a whole haunted world, with no image files, and every haunted object traceable to its Christmas self.
- **Tested end to end.** 62 web unit and property tests, 7 API tests and a Playwright suite run on desktop, a 390 px phone and reduced motion.

## What we learned

- **A browser can hold more than a page.** Live 3D objects that respond to ordinary shopping actions turned a familiar interface into a place to explore.
- **Detailed direction gives Kiro more to work with.** Explaining intention, emotional context, references and expected behaviour helped Kiro plan more fully before building.
- **Tests need to reach the story they protect.** Passing property tests meant little until we measured what the generator actually reached.
- **Visual work needs the same scrutiny.** An animation can run without errors and still reveal too little, leave its frame or arrive at the wrong moment. Screenshots reviewed by the agent caught what code review could not.
- **Frontend design is painting with attention.** A single movement, placed carefully in a familiar setting, can suggest an unseen presence. The visitor's imagination completes the rest.

## What's next for Re:Claim

In the short term: opt-in sound, the storage descent behind "Load more", more products and a performance pass on mid-range phones.

Beyond that, we want to develop Re:Claim into an **embeddable interactive experience engine**. A store could choose an occasion, describe the feeling it wants and connect its product catalogue; the engine would build an experience around those products. A client-side JavaScript SDK would deliver it alongside the existing site without touching the core shopping flow, and an optional MCP server could let an AI assistant configure themes for the site owner to preview and approve.

## Built with

TypeScript, React, Vite, three.js, React Three Fiber, drei, zustand, GSAP, Fastify, SQLite (`node:sqlite`), Vitest, fast-check, Playwright, Docker, nginx, AWS EC2, AWS Systems Manager, GitHub Actions, Kiro

---

## Testing instructions for judges

No account or login is needed.

1. Open the live app in a desktop browser with WebGL2 (any current Chrome, Edge, Firefox or Safari). It also works on a phone.
2. Browse the Christmas shop. Open a product and drag to turn its 3D object.
3. Find the bat flying around the decorations. Click it, press Enter on it, or tap it twice.
4. In the haunted shop, add a few products to the cart, from their cards or from the product view, and watch each one answer back.
5. Open the cart, go to checkout, choose a payment, tick the agreement and press Accept.
6. After the ending, open the receipt to see the dark patterns the shop used.

**To start again**, clear the site's storage; the story is saved in `localStorage`. **Without WebGL2**, or with `?nogl` in the URL, the shop still works and shows each product's name in place of its 3D object.

**Content note:** fictional war, blood, psychological horror and brief darkness. Nothing flashes more than three times per second, and reduced motion is supported.

---

## Submission checklist

### Repository
- [x] Public GitHub repository with all source, assets and run instructions
- [x] MIT `LICENSE` at the root, detected in the repo's About section
- [x] `/.kiro` with specs, hooks and steering at the root, not in `.gitignore`
- [x] Third-party assets listed in `ASSETS.md`; libraries and services listed in the README
- [x] `.env.example` with placeholder values; no secrets in the repository
- [x] Pre-existing code disclosed (none beyond open-source libraries)
- [x] Everything in English

### Devpost form
- [x] Category: **Costume Contest**
- [x] Live app URL, free and open until **Jan 29, 2027**: <https://reclaim.qleam.com>
- [x] Demo video: under 3 minutes, public on YouTube, shows the app running, no copyrighted music: <https://www.youtube.com/watch?v=T6o12X2S0S0>
- [ ] Text above pasted into the form, with the live URL and video links filled in
- [ ] Kiro write-up pasted from `docs/KIRO_USAGE.md`
- [x] **Bonus Blog Prize:** <https://dev.to/tanvir4hmed/reclaim-bringing-halloween-home-for-christmas-with-kiro-4c2d>
- [ ] Social Blitz (`#KiroweenHackathon26`) - optional
- [ ] Submitted before **Dec 4, 2026, 2:00 PM PT**
