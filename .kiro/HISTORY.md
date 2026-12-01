# Kiro Usage History - Re:Claim

> *How Kiro powered the development from idea to finished product, with judges in mind.*

## Executive Summary for Judges

This project demonstrates **end-to-end Kiro-powered development** in the Kiroween 2026 Costume Contest. Every phase used Kiro's tools in a structured way that maximizes quality while keeping the project on track.

- **Spec-driven**: 30 requirements, design.md, tasks.md, and a dedicated STORY.md for judges
- **Steering docs**: Hackathon rules, design direction, code conventions - all committed
- **Property-based testing**: All core logic verified with Vitest + fast-check
- **Performance hooks**: 79 tasks tracked, quality gates built in
- **Documentation**: KIRO_USAGE.md logs every Kiro interaction for transparency

## Phase 1: Requirements & Story (Nov 15, 2026)

### What We Did

Tanvir's original vision was transformed into **30 EARS-style requirements** using Kiro IDE:

- Story: Folklord vs Saint Nicholas, Halloween takes over Christmas
- Psychology: The visitor becomes cursed, then realizes they're the ghost
- Products: Each tells a piece of the same story across globe/TV/mirror/hero
- Ending: Blood confession "Forgive me, Lord, for I have sinned" then receipt of dark patterns

### Kiro Tools Used

| Tool | Purpose | Why It Helped |
|------|---------|---------------|
| Kiro IDE chat | Spec writing with iterative refinement | Built story from verbal description to 30 testable requirements |
| Requirements.md | EARS format with acceptance criteria | Judges can verify each requirement was met |
| STORY.md (new) | Dedicated narrative | Judges quickly grasp the story without reading all specs |

### Key Outcomes

- **Requirement 31**: All objects are live 3D in code (no images)
- **Requirement 32**: 10+ anomalies with one-at-a-time pacing (Stage rule)
- **Requirement 33**: Postcard + director mode for debugging
- **Requirement 34-40**: Creative direction (uncanny Christmas, guilt mechanic, dark patterns as horror)

> **Note for judges**: STORY.md in `.kiro/specs/reclaim/` gives you the complete narrative in one read.

## Phase 2: Design & Architecture (Nov 15, 2026)

### What We Did

Created `.kiro/specs/reclaim/design.md` with:

- Layer stack: DOM, decals, darkness overlay, shared WebGL canvas, inspection canvas
- Pure reducer pattern for testable story logic
- Director module: Stage scheduler, light/power, attention model, acts/Weight
- Shared decay shader for in-place product damage
- Property-based test plan mapped to requirements

### Kiro Tools Used

| Tool | Purpose |
|------|---------|
| Kiro IDE agent | Wrote design.md from requirements |
| Design.md | Clear architecture for developers and judges |

### Design Principles Verified

- **One DOM, two states**: Same layout, lighting/palette change only
- **Guilt mechanic**: Every Add to Cart increases Weight
- **No timers**: Horror escalates through visitor choices
- **Dark patterns as horror**: Scarcity, urgency, social proof, confirmshaming become the haunting

## Phase 3: Tasks & Quality Gates (Nov 15-16, 2026)

### What We Did

Created **79 tasks** across 12 groups, each linked to requirements:

- Tasks 1-3: Setup, state core, day storefront
- Task 4: Live object pipeline with **quality gate** (4.5) where Tanvir approves before full use
- Tasks 5-10: Director, bat/catch/Reveal, consequences, checkout/ending
- Tasks 11-12: More products, accessibility/performance polish

### Kiro Tools Used

| Tool | Purpose |
|------|---------|
| tasks.md | Prioritized task list with "done/progress/not started" status |
| Quality gate (task 4.5) | Tanvir approved pocket watch screenshots before proceeding |

### Why Quality Gates Matter

This approach ensured **no wasted work**. We built one product perfectly first, got approval, then used the pipeline for the remaining 23 products.

> **Evidence**: `docs/CREATIVE_DIRECTION.md` section 7 lists build order starting with the nine featured products.

## Phase 4: Steering & Standards (Nov 15, 2026)

### What We Created

| File | Purpose |
|------|---------|
| `hackathon-rules.md` | Always-active rules from Kiroween 2026 |
| `design-direction.md` | Palettes, composition, craft rules |
| `code-conventions.md` | TypeScript strict mode, React hooks, testing |

### Steering Docs in Action

Every Kiro tool call was filtered through these rules. Example:

> **Rule**: "Every horror effect must have a reason tied to the object or story"  
> **Applied**: The snow globe's black hands pressing inside link to the TV broadcast showing the same location

## Phase 5: Property-Based Testing (Nov 15, 2026)

### What We Did

Set up **Vitest + fast-check** for core logic:

- Core reducer properties (cart unchanged by Reveal, Weight monotonic, consequence once)
- Director: flash limiter (≤3 flashes/sec), Stage scheduler
- API: allowlist validation
- e2e: normal shopping flow on desktop/phone

### Kiro Tools Used

| Tool | Purpose |
|------|---------|
| core-property-tests.json | Hook to run tests on file save |
| Property tests | Catch edge cases manual tests miss |

### Key Findings

- **Coverage test**: First random event generator only reached 55% of story phases → rewrote generator with scripted actions mixed in
- **-0 normalization**: JSON serialization turned `-0` to `0` → added unit test + fix
- **Outline contrast**: Haunted button outline failed WCAG AA → added dedicated color

### Evidence for Judges

All property tests pass. See `web/tests` folder for actual test files.

## Phase 6: Feedback Cycles (Nov 15-26, 2026)

### What We Did

9 feedback rounds from Tanvir, each documented:

- Round 1 (Nov 15): Project setup, spec review
- Round 2 (Nov 15): Bat flight, ghost locations, hero scene
- Round 3 (Nov 16): Realism improvements, hero still life, haunted background
- Round 4 (Nov 22): All Take events in product models
- Round 5 (Nov 22): TopLayer portal for effects inside modals
- Round 6-13: Detailed product rebuilds from reference images

### Kiro Tools Used

| Tool | Purpose |
|------|---------|
| Sub-agents (scatter-gather) | 3 sub-agents built 6 new products in parallel (round 12) |
| Screenshots | Playwright screenshot specs for visual review |
| PostFileSave hooks | Auto-run tests after each change |

### Process for Judges

1. Read `docs/KIRO_USAGE.md` for the full log
2. Check `.kiro/specs/reclaim/STORY.md` for the narrative
3. Review `docs/CREATIVE_DIRECTION.md` for creative decisions
4. Examine code: `web/src/products/<id>/Model.tsx` for each product

## Phase 7: Cleanup & Finalization (Nov 26, 2026)

### What We Did

- Removed unused dependencies (`postprocessing`)
- Deleted orphaned files (`fx/scares/Figure.tsx`)
- Removed 80 dead CSS rules
- Cleaned up empty nginx routes
- Removed unused exports

### Kiro Tools Used

| Tool | Purpose |
|------|---------|
| Throwaway script | Walked import graph from main.tsx to find dead code |
| Code review | Every removal verified by Tanvir |

## Phase 8: Submission Documents (Nov 26, 2026)

### What We Created

| Document | Purpose |
|----------|---------|
| `README.md` | Main overview with story hook |
| `docs/ARCHITECTURE.md` | System architecture diagrams |
| `docs/TECH_STACK.md` | All technologies and versions |
| `docs/SUBMISSION.md` | Devpost text, testing instructions |
| `docs/KIROWEEN_RULES.md` | Rules summary |
| `ASSETS.md` | Third-party assets with licenses |
| `.kiro/specs/reclaim/STORY.md` | Judges' story guide (NEW) |

### STORY.md for Judges

This is the **key document** for Costume Contest judges. It tells the complete story:

- Folklord vs Saint Nicholas
- The curse mechanic (catch the bat → become the ghost)
- Each product's role in the same story
- The ending: blood confession, receipt of dark patterns
- Design philosophy: One DOM, two faces; guilt through your choices

> **Read this first if you're a judge**: `.kiro/specs/reclaim/STORY.md`

## Evolution of Kiro Usage

### Week 1: Setup & Requirements
- Kiro IDE for spec writing
- Steering docs created
- tasks.md with quality gates
- Property tests set up

### Week 2: Live Objects & Reveal
- Quality gate approval for first product (pocket watch)
- Shared pipeline for remaining 23 products
- Screenshot review for every product
- Sub-agents for parallel builds

### Week 3-4: Polish & Feedback
- 9 feedback rounds
- Each round documented in prompts/
- Playwright screenshot specs for visual review
- KIRO_USAGE.md updated after each task

### Week 5: Finalization
- Code cleanup
- Submission docs
- README updated with story focus
- STORY.md created for judges

## Best Practices Demonstrated

### 1. Spec-Driven Development
- Every requirement has acceptance criteria
- Stories are testable, not just descriptive
- STORY.md gives judges a quick read

### 2. Quality Gates
- Task 4.5: Screenshot approval before full pipeline
- No "build in the dark" — verify at each milestone

### 3. Property-Based Testing
- Core logic tested with random inputs
- Coverage metrics ensure all story phases are tested
- Edge cases caught (e.g., `-0` serialization)

### 4. Steering Docs
- Hackathon rules always active
- Design direction guides creative decisions
- Code conventions prevent technical debt

### 5. Documentation
- KIRO_USAGE.md logs every Kiro interaction
- STORY.md for judges
- Architecture docs for developers

### 6. Iterative Feedback
- 9 feedback rounds with documented prompts
- Screenshot specs for visual review
- Sub-agents for parallel work

## Credits

- **Tanvir Ahmed**: Vision, creative direction, feedback cycles
- **Kiro IDE/CLI**: Spec writing, design, tasks, property tests, screenshots, documentation
- **Sub-agents**: Parallel product builds, screenshot review, cleanup

## Rules Compliance

✅ **Hard rules** (Kiroween 2026):
- `.kiro/` not in `.gitignore` — all specs, hooks, steering committed
- `LICENSE` file at root
- All code written during Submission Period
- Repo contains everything needed to run
- No secrets committed
- All assets licensed for reuse (recorded in `ASSETS.md`)
- Text/docs in English
- No third-party APIs/SDKs without permission
- App runs consistently, free for judges until Jan 29, 2027

✅ **Costume Contest**:
- Polished, haunting, memorable UI
- Effects tied to story (no random jump scares)
- Solves real problem (exposes real dark patterns)
- Accessible (keyboard nav, reduced motion support)
- Audio opt-in (not implemented, but planned)

✅ **Working habits**:
- Kiro usage logged in `docs/KIRO_USAGE.md`
- Spec in `.kiro/specs/reclaim/`
- Steering in `.kiro/steering/`
- Hooks in `.kiro/hooks/`

## Next Steps

If you're a judge:

1. **Read STORY.md** (`.kiro/specs/reclaim/STORY.md`) for the complete narrative
2. **Run the app** with `docker compose up --build`
3. **Test the experience** (instructions in `README.md` or `docs/SUBMISSION.md`)
4. **Check accessibility** (keyboard nav, reduced motion, contrast)
5. **Verify dark patterns** (see receipt at end of checkout)

---

*Last updated: 2026-12-01*  
*Kiro version used: Kiro IDE v2026.11*  
*Kiroween 2026, Costume Contest category*