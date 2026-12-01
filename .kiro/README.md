# .kiro/ — How This Project Used Kiro

> **For Kiroween 2026 judges:** This folder shows how Re:Claim was built entirely with Kiro IDE from Nov 15 to Dec 1, 2026.

## Quick Navigation

| File/Folder | What It Contains |
|-------------|------------------|
| `specs/reclaim/` | 30 requirements, design architecture, 79 tasks, complete story |
| `steering/` | Hackathon rules, design direction, code conventions |
| `hooks/` | Auto-run property tests, asset license checks |
| `../docs/KIRO_USAGE.md` | Full development log with 17 feedback rounds |

## Compliance

✅ **Working software:** Fully playable Christmas horror shop  
✅ **Uses Kiro:** Spec-driven development, steering docs, property testing, sub-agents  
✅ **Contains `/.kiro`:** You're reading it  

## What We Built With Kiro

**Nov 15, 2026** — Project kickoff in Kiro IDE
- Spec writing: 30 EARS requirements from verbal description
- Architecture: Pure reducer + Director pattern for testable story
- Quality gate: Approve one product before building 23 more

**Nov 16-26, 2026** — 17 feedback rounds
- Property-based testing caught: -0 serialization bug, 55% coverage gap, API validation flaw
- Screenshot review: Agent looked at images, found layout bugs humans missed
- Sub-agents: Parallel product builds (scatter-gather pattern)
- e2e testing: Found 3 real bugs (Consequence queue, router race, stale React state)

**Nov 26-Dec 1, 2026** — Polish and submission
- Cleanup: Removed all unused code
- Documentation: Architecture diagrams, tech stack, submission guide
- Story: Added `.kiro/specs/reclaim/STORY.md` for judges

## Key Kiro Features Used

### 1. Spec-Driven Development

**Files:** `specs/reclaim/requirements.md`, `design.md`, `tasks.md`

The agent transformed Tanvir's vision into 30 testable requirements, then designed the architecture and broke it into 79 tasks with a quality gate at task 4.5.

**Result:** No wasted work. Built pocket watch first, got approval, then used the pipeline for 23 more products.

### 2. Steering Docs

**Files:** `steering/hackathon-rules.md`, `design-direction.md`, `code-conventions.md`

Always-active rules kept the project compliant and consistent across 17 feedback rounds.

**Example:** "Every horror effect must have a reason tied to the object" prevented random jump scares.

### 3. Property-Based Testing

**Files:** `hooks/core-property-tests.json`, `../web/tests/`

Vitest + fast-check verified core logic with random inputs.

**Findings:**
- Coverage test: Only 55% of runs reached haunted state → rewrote generator
- Persistence: `-0` rotation became `0` after JSON → added normalization
- API: Fastify silently stripped unknown fields → switched to reject mode

### 4. Sub-Agents (Scatter-Gather)

**Used in:** Rounds 12-14

Three sub-agents built 6 new products in parallel from a shared brief while the main agent did integration work.

**Products:** hourglass, sleigh, oil lamp, jack-in-the-box, nutcracker, haunted backgrounds

### 5. Screenshot Review

**Used in:** Every feedback round

The agent drove Playwright to capture screenshots, then looked at the images itself to find visual bugs.

**Caught:** Bat legs reading as rabbit ears, pumpkin face buried in geometry, scare elements too small to see

## Development Timeline

```
Nov 15: Requirements, design, tasks
Nov 16: Quality gate (pocket watch approval)
Nov 21: Realism round (code-only textures, ruined street)
Nov 22: Take scares for every product
Nov 23-24: Bat refinement (3 rounds, reference images)
Nov 25: Scroll lag fix, parallel sub-agent builds
Nov 26: Cleanup, final ending, submission docs
Dec 1: README optimization, .kiro/ update
```

## What Made This Work

**Iterative feedback:** 17 rounds with concrete feedback, visual references, and screenshot verification

**Quality gates:** Approve milestones before proceeding (task 4.5, screenshot reviews)

**Property testing:** Random inputs exposed edge cases manual tests missed

**Sub-agents:** Parallel work for independent tasks

**Steering docs:** Consistent rules across all feedback rounds

**Screenshot review:** Visual verification caught layout bugs

## Numbers

- **30** requirements (EARS format)
- **79** tasks across 12 groups
- **24** live 3D products (code-generated)
- **17** feedback rounds (Nov 16-26)
- **62** unit and property tests
- **7** API tests
- **12** e2e tests (desktop, phone, reduced motion)
- **0** image files (all textures, photos, scenery in code)
- **3** sub-agents used (scatter-gather)
- **1** quality gate (task 4.5)

## For Judges: Where to Start

1. **Read the story:** `specs/reclaim/STORY.md` (5 min)
2. **Run the app:** `docker compose up --build` (see `../README.md`)
3. **Check the specs:** `specs/reclaim/requirements.md` (30 requirements)
4. **See the work log:** `../docs/KIRO_USAGE.md` (full dev history)

## Rules Compliance

| Kiroween 2026 Rule | Status | Evidence |
|--------------------|--------|----------|
| Working software | ✅ | Runs on http://localhost:8080 |
| Uses Kiro | ✅ | Specs, steering, hooks, sub-agents |
| Contains `/.kiro` | ✅ | This folder |
| All code during Submission Period | ✅ | Oct 30 - Dec 4, 2026 |
| LICENSE file | ✅ | MIT at repo root |
| No secrets committed | ✅ | `.env.example` only |
| Assets licensed | ✅ | OFL fonts in `ASSETS.md` |
| English docs | ✅ | All docs in English |

## Project Structure

```
.kiro/
├── README.md                    # This file (for judges)
├── specs/reclaim/
│   ├── requirements.md         # 30 EARS requirements
│   ├── design.md               # Architecture and state design
│   ├── tasks.md                # 79 tasks with status
│   └── STORY.md                # Complete narrative
├── steering/
│   ├── hackathon-rules.md      # Kiroween 2026 rules
│   ├── design-direction.md     # Palettes, composition
│   └── code-conventions.md     # TypeScript, React
└── hooks/
    ├── core-property-tests.json  # Auto-run tests on save
    ├── assets-license-guard.json # Asset license reminders
    └── kiro-usage-log.json       # Usage logging
```

---

**Last updated:** 2026-12-01  
**Kiro IDE version:** 2026.11  
**Category:** Kiroween 2026 Costume Contest
