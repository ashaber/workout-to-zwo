# TrainerRoad → ZWO Skill

## What we're building

A Claude.ai **skill** that takes a TrainerRoad workout description (pasted text or
structured interval data) and produces a valid `.zwo` file loadable in MyWhoosh
(and compatible with the standard Zwift/ZWO XML format).

The end product is a `SKILL.md` (with optional supporting `references/` files) that
can be packaged as a `.skill` file and installed in Claude.ai.

---

## Project structure
```
trainerroad-to-zwo/
├── CLAUDE.md               ← you are here
├── SKILL.md                ← the skill Claude.ai will read (build this)
├── references/
│   └── zwo-format.md       ← ZWO XML spec, interval types, attribute reference
└── tests/
    ├── inputs/             ← sample TrainerRoad workout descriptions (text)
    └── expected/           ← expected .zwo output for each input
```

---

## Skill behavior (what SKILL.md must produce)

### Input

The user pastes a TrainerRoad workout description. This may be:
- **Natural language** — e.g. "3x8 min at 95-105% FTP, 5 min recovery at 55%"
- **Structured block list** — copied from TrainerRoad workout detail page
- **Mixed** — workout name + description paragraph with embedded interval details

The skill should handle all three without requiring the user to reformat input.
every workout should have 3 minutes of warmup and cooldown if not listed in the description.  

### Required clarifications (ask if not provided)
1. **FTP** — used to set `ftpOverride` in ZWO header. Default to FTP-relative % only.
2. **Workout name** — used in `<n>` tag. Default to TrainerRoad name if detectable.
3. **Author** — optional, default to empty string.

### Output

A valid `.zwo` XML file, offered as a downloadable artifact. Must:
- Open with `<?xml version="1.0" encoding="utf-8"?>` declaration
- Use `<workout_file>` as root element
- Include `<n>`, `<description>`, `<sportType>bike</sportType>`, `<author>` tags
- Encode all intervals inside `<workout>` element
- Use FTP-relative power as decimal fractions (0.75 = 75% FTP), NOT absolute watts
- Express all durations in **seconds**

### ZWO interval types to support

| TrainerRoad pattern              | ZWO element       |
|----------------------------------|-------------------|
| Steady-state block               | `<SteadyState>`   |
| Ramp up or down                  | `<Ramp>`          |
| Intervals (work + rest repeating)| `<IntervalsT>`    |
| Free ride / recovery             | `<FreeRide>`      |
| Warmup                           | `<Warmup>`        |
| Cooldown                         | `<Cooldown>`      |

---

## Build order for Claude Code

### Phase 1 — Reference documentation
- [ ] Research and write `references/zwo-format.md`
  - Full ZWO XML schema (all elements, required vs optional attributes)
  - Power encoding rules (decimal FTP fractions)
  - Duration encoding (seconds)
  - Known MyWhoosh compatibility notes vs standard Zwift ZWO
  - 2+ annotated example ZWO files (simple + complex)

### Phase 2 — SKILL.md draft
- [ ] Write `SKILL.md` with YAML frontmatter (name, description)
- [ ] Description triggers on: "convert TrainerRoad workout", "make a ZWO file",
  "generate a Whoosh workout", "build a structured workout file"
- [ ] Body covers: input handling, clarification questions, ZWO construction rules,
  output format, edge cases

### Phase 3 — Test cases
- [ ] `tests/inputs/simple.txt` — warmup + steady-state + cooldown
- [ ] `tests/inputs/intervals.txt` — repeating intervals (e.g. 4x5 min)
- [ ] `tests/inputs/complex.txt` — mixed ramps, holds, recovery blocks
- [ ] Matching `tests/expected/*.zwo` for each — valid, well-formed XML

### Phase 4 — Validation
- [ ] Run skill against each test input, diff against expected
- [ ] Fix parsing or encoding errors in SKILL.md
- [ ] Flag for Andrew to load output in MyWhoosh (manual verification)

---

## Key constraints

- FTP-relative output only — always decimal fractions, never absolute watts
- No external dependencies — skill works with Claude alone, no API calls
- ZWO is the only output format (not ERG, not MRC)
- MyWhoosh compatibility is primary target
- Cadence targets: include `Cadence` attribute if in input, omit if not mentioned

---

## Open questions (resolve in Phase 1)

- Does MyWhoosh support all standard ZWO elements or only a subset?
- Does MyWhoosh require `ftpOverride` to be set, or is it optional?
- Any ZWO attributes MyWhoosh ignores that TrainerRoad commonly produces?

---

## Definition of done

- `SKILL.md` complete and self-contained
- `references/zwo-format.md` complete and accurate
- 3+ test cases pass
- Andrew has loaded at least one output file in MyWhoosh successfully
