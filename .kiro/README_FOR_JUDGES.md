# Re:Claim - README for Kiroween 2026 Judges

## Compliance Checklist

| Rule | Status | Evidence |
|------|--------|----------|
| Working software application | ✅ | Fully playable at http://localhost:8080 |
| Uses Kiro (vibe coding, agent hooks, steering docs, MCP, or specs) | ✅ | Specs, steering, hooks, sub-agents used throughout |
| Contains `/.kiro` directory | ✅ | Present at repo root with all docs |
| All code written during Submission Period | ✅ | Oct 30 - Dec 4, 2026 |
| No secrets committed | ✅ | `.env.example` provided, no real credentials |
| Assets licensed for reuse | ✅ | OFL fonts, code-generated textures, no third-party images |

## What Judges Need to Know

### 1. Read the Story First

**`.kiro/specs/reclaim/STORY.md`** - Complete narrative in one read. This is your key to understanding:

- Folklord vs Saint Nicholas
- The visitor becomes cursed, then realizes they're the ghost
- Every product tells a piece of the same story
- Ending: blood confession, receipt of dark patterns

### 2. Run the App

```bash
docker compose up --build
```

Then visit http://localhost:8080

**Test flow:**
1. Browse the Christmas shop
2. Add a few items to cart (watch horror escalate)
3. Catch the bat (Reveal)
4. Inspect objects (find the haunted versions)
5. Go to checkout and accept
6. Read the receipt of dark patterns

### 3. Accessibility Features

- **Keyboard nav:** All 3D objects have DOM controls with accessible names
- **Reduced motion:** Fades instead of animations, end states shown
- **Contrast:** Both palettes meet WCAG AA (verified by unit test)
- **No audio:** No autoplay concerns
- **WebGL fallback:** Cards show product name on velvet when WebGL2 unavailable

### 4. The Innovation

**One DOM, two states:** The shop doesn't rebuild - it reveals. Same layout, same cart, same grid positions. Only lighting, palette, and decay change.

**Dark patterns as horror:** Every manipulative e-commerce trick becomes the haunting:
- Fake scarcity ("Only 1 left")
- Countdown timers
- Confirmshaming ("Leave her here?")
- Tracking (footprints, ghost photos)

### 5. Kiro Usage Evidence

| Kiro Feature | Used For |
|--------------|----------|
| Specs (`.kiro/specs/reclaim/`) | 30 requirements, design, tasks |
| Steering docs | Rules, design direction, code conventions |
| Property tests | Core logic verified with Vitest + fast-check |
| Sub-agents | Parallel product builds from feedback briefs |
| Hooks | Auto-run tests, asset checks, usage logging |

## Documentation Structure

```
.kiro/
├── HISTORY.md                    # Kiro usage history for judges
├── README_FOR_JUDGES.md          # This file
├── specs/reclaim/
│   ├── requirements.md          # 30 EARS requirements
│   ├── design.md                # Architecture and state design
│   ├── tasks.md                 # 79 tasks with status
│   └── STORY.md                 # Complete narrative
├── steering/
│   ├── hackathon-rules.md       # Always-active rules
│   ├── design-direction.md      # Palettes, composition
│   └── code-conventions.md      # TypeScript, React
└── hooks/
    ├── core-property-tests.json
    ├── assets-license-guard.json
    └── kiro-usage-log.json
```

## Questions for Judges

If you have questions about the project, here's what we recommend checking:

1. **Story unclear?** → Read `.kiro/specs/reclaim/STORY.md`
2. **Tech stack?** → `docs/TECH_STACK.md`
3. **Architecture?** → `docs/ARCHITECTURE.md`
4. **How Kiro was used?** → `.kiro/HISTORY.md`
5. **Testing approach?** → `docs/KIRO_USAGE.md` section "Property-based testing"

## Contact

This is a **Kiroween 2026** submission in the **Costume Contest** category.

---

*Last updated: 2026-12-01*