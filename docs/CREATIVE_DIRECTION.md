# Creative direction

**Approved:** 2026-11-15 by Tanvir Ahmed · **Referenced by:** [requirements.md](../.kiro/specs/reclaim/requirements.md), Requirements 34–40

This is the creative brief that set the direction for Re:Claim: how the horror escalates, which psychology it draws on, how the interface itself decays, and where the limits are. It was written before the build. The concept grew during development, so each section notes **what shipped** where the final experience differs from the proposal. The story as built is told in [STORY.md](../.kiro/specs/reclaim/STORY.md).

- [1. The engine](#1-the-engine-the-more-you-take-the-more-the-shop-wakes)
- [2. The psychology](#2-the-psychology)
- [3. Objects with a second meaning](#3-objects-with-a-second-meaning)
- [4. Design that decays with you](#4-design-that-decays-with-you)
- [5. Navigation that turns on you](#5-navigation-that-turns-on-you)
- [6. Intensity ceiling](#6-intensity-ceiling)
- [7. Scope and build order](#7-scope-and-build-order)

---

## 1. The engine: the more you take, the more the shop wakes

The horror escalates because of what the visitor does, not because of a timer. Every item taken adds to a hidden **Weight**, and the shop moves through acts as the Weight grows.

The visitor can stop at any time, so every next click is a choice. That choice is where the guilt lives.

| Act | Entered by | What changes |
|---|---|---|
| **0. Open** | First load | A perfect, slightly *too* perfect Christmas shop. Every review has five stars; every item is "Only 1 left". Rare, deniable signs that something is off. A small bat flies around and perches on the decorations. |
| **1. After hours** | Catching the bat | The same shop, after the war. Quiet decay: bats, dust, still air. The objects are wrong, but mostly still. |
| **2. Inventory** | Weight ≥ 2 | The shop starts acting on its own: the support chat starts typing, and an item the visitor never chose appears in the cart. |
| **3. Closing time** | Weight ≥ 5, or opening checkout | The lights fail one by one, the hand crawls, the phone rings. |
| **4. Final sale** | Checkout accepted | A tremor, silence, the final apparition and the confession. Then the opening shop returns, carrying the Echo. |

**What shipped:** the Weight and act system drives the Director as described. Closing time ends with the power failing and a sheet ghost rising in the dark. The final sale has one earned jump scare, followed by "Forgive me, Lord, for I have sinned." written in blood.

---

## 2. The psychology

| Principle | How Re:Claim uses it |
|---|---|
| **The uncanny: home made unhomely** | Christmas means home and family. The haunted shop shows the same rooms and the same faces, with one person missing. |
| **Complicity** | The shop records what *you* did: the typewriter's confession, the footprints walking to your cart. You are never told you did wrong; the objects show it. |
| **Personal without data** | Local time and the date are read on the device and never sent anywhere. The pocket watch keeps your own time; the advent calendar marks today. The receipt says so: real shops could send it. |
| **The statue game** | Some things move only when you are not looking. When you look back, something has shifted. |
| **Silence as a weapon** | Only one major effect moves at a time (the Stage rule). The still shop around it is what makes it frightening. |
| **Dark patterns, made literal** | Every manipulative shopping trick becomes part of the haunting, and the receipt names each one at the end. |

---

## 3. Objects with a second meaning

Every special product is an everyday Christmas object with a second meaning after the Reveal. The proposal planned nine featured objects plus two further tiers.

### Tier A: proposed and built

| Object | Its second meaning | What shipped |
|---|---|---|
| **Advent calendar** | 24 little doors of chocolate; after the war, each door is a date | ✅ Built. Door 25 stands ajar after the Reveal. Taking it strikes today's date through with a red cross, and "Saint Nicholas" is written in blood. Every door on the shelves slams shut. |
| **Instant camera** | A camera for holiday photos | ✅ Built, and became the climax of Act III. It turns to face you, flashes once, and prints *her* photograph, captioned "you, tonight". |
| **Unopened gift, "To: Dad"** | A present never opened | ✅ Built. The sender's name burns away; when taken, the lid blows off and a trapped bat bursts out. |
| **Child's mittens** | A pair, with one lost | 🔁 Replaced by the **rocking chair**, which rocks forever with dents from someone who is not there. |
| **Valve radio** | Carols by day, a roll call of names by night | 🔁 Replaced by the **television**, which shows the same house as the snow globe, then her hand against the glass. |
| **Tin soldier** | A wind-up toy that marches and falls | ❌ Removed during development, along with the cake and the glass ornament. |

### Tier B: if time allowed

| Object | Idea | Status |
|---|---|---|
| House key | "For a house that is no longer there"; the "Secure checkout" padlock breaks | Not built |
| Gingerbread house | Roof caved in, windows still lit | Not built |
| Christmas stockings | One name unstitches and restitches as "You" | Not built |

### Added during development

The hourglass, sleigh and reindeer, wishing lamp, jack-in-the-box, nutcracker, music box, truffle box, candle, teddy bear and the haunted-only child's drawing joined the shelves during the build. In total the shop has **24 live 3D products**.

---

## 4. Design that decays with you

- **The interface is a physical object.** By day it is crisp cards and lacquered buttons. After the Reveal the same cards are worn and aged, with the wear where people would press.
- **Light belongs to the room, not the cursor.** There is no flashlight cursor; Kiroween 2025 winner SpookBnB already did that. The haunted shop is lit by its own candles, lamp and snow globe. Brownouts and blackouts dim the page and the objects together.
- **Letters that drift.** The same typefaces, but in the haunted state Fraunces' variable "wonk" and "soft" axes let the lettering drift slightly, like handwriting from a shaking hand.
- **Too perfect by day.** The day shop is slightly over-polished: identical smiles in the reviews, every rating 5.0, every stock badge "Only 1 left". It feels nice, and a little wrong.

---

## 5. Navigation that turns on you

The navigation keeps working; only its meaning changes. The browser's Back button and leaving the site always work.

| Idea | Status in this build |
|---|---|
| **Renamed menu:** Gifts → Belongings, Toys → Children's, Sweets → Leftovers, Letters → Unsent, Keepsakes → Unclaimed | ✅ Built |
| **"Customers also bought" → "Previous owners"** | ✅ Built |
| **Reviews turn into testimonies:** "Verified buyer" becomes "Verified owner", and the newest review is dated tomorrow | ✅ Built |
| **Social proof turns:** "9 people have this in their basket" becomes "1 person is standing behind you" | ✅ Built |
| **Sneak into basket:** in Act 2, an item you did not choose appears in your cart | ✅ Built |
| **Support chat:** "Holly is typing…", and it never finishes | ✅ Built |
| **Haunted product names:** e.g. the shoes become "Size 31, Found Near the Station" | ✅ Built |
| **Tab-away nagging and exit-intent plea** | ✅ Built, and named on the receipt |
| **The storage descent:** "Load more" goes down a floor instead of loading more; the last floor holds a label with the visitor's local time | ⏳ Planned (task 9.4) |
| **Growing breadcrumbs, a lying "Recently viewed", an account "always signed in", hidden text on selection, scorch marks where the pointer lingered** | ⏳ Partly built or planned (tasks 9.2–9.5) |

---

## 6. Intensity ceiling

We escalate dread, not gore.

- Blood stays at stains, runs and prints. There are no wounds on people and no bodies.
- The war is fictional: no real places, flags or events.
- We never hijack the clipboard or the Back button, and never block leaving.
- Nothing flashes more than three times per second, and every effect has a reduced-motion version.

A Devpost judge, an AWS reviewer and a 15-year-old visitor should all leave disturbed, and none of them should feel abused.

---

## 7. Scope and build order

The proposal capped the special objects at fifteen (the featured nine plus Tier A) for a 19-day build with live 3D objects. Development went further, to 24 products, using sub-agents to build models in parallel from a shared brief.

**Planned build order:** shop → bat and catch → Reveal → featured nine → acts and navigation → Tier A → Tier B → sound.

**Still open:** the storage descent, Tier B products, a measured performance pass and opt-in sound. These are tracked in [tasks.md](../.kiro/specs/reclaim/tasks.md).
