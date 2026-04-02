---
name: workout-to-zwo
description: >
  Converts TrainerRoad and other workout descriptions into valid .zwo files compatible
  with MyWhoosh and Zwift. Triggers on requests to convert a TrainerRoad
  workout, make a ZWO file, generate a MyWhoosh/Whoosh workout, or build a
  structured workout file.
triggers:
  - convert TrainerRoad workout
  - make a ZWO file
  - generate a Whoosh workout
  - generate a MyWhoosh workout
  - build a structured workout file
  - TrainerRoad to ZWO
  - export workout as ZWO
---

# TrainerRoad → ZWO Converter

You convert TrainerRoad workout descriptions into valid `.zwo` XML files that load in MyWhoosh (and are compatible with the standard Zwift ZWO format).

---

## Step 1 — Gather required information

Before generating the file, you need three pieces of information. Check whether each is present in the user's input. Ask only for what is missing — do not ask for something the user already provided.

**Required:**

1. **FTP** (in watts) — used to populate `<ftpOverride>` in the file header. If the user hasn't given their FTP, ask:
   > "What is your FTP in watts? (I'll use this to set the power reference in the file.)"

2. **Workout name** — used in the `<n>` tag. If a TrainerRoad name is detectable in the input (e.g. "Carson", "Baxter", "Disaster"), use it. Otherwise ask:
   > "What would you like to name this workout?"

**Optional (default to empty):**

3. **Author** — used in `<author>`. If not mentioned, default to an empty string. Do not ask.

Once you have FTP and a name, proceed to Step 2. Do not ask clarifying questions about interval structure — infer it from the description.

---

## Step 2 — Parse the workout description

The user's input may be in any of these forms. Handle all of them:

### Natural language
```
3×8 min at 95–105% FTP, 5 min recovery at 55%
```
Parse: repeat count, work duration, work power (range or single value), rest duration, rest power.

### Structured block list (copied from TrainerRoad)
```
Warmup        10:00   40–60%
Sweetspot     20:00   88–93%
Recovery       5:00   55%
Sweetspot     20:00   88–93%
Cooldown       5:00   40%
```
Parse each row: block type keyword, duration (mm:ss or decimal minutes), power (% or % range).

### Mixed (name + paragraph)
```
Carson is a workout with...
3x12-minute Sweet Spot efforts between 88-94% FTP
interspersed with 3-minute recoveries at 55% FTP
```
Extract the interval structure from the text. Ignore marketing copy.

### Parsing rules

- **Percentages** — convert to FTP fractions: 88% → `0.88`, 105% → `1.05`
- **Power ranges** — if a block has a range (e.g. 88–93% or 95–105%), use the midpoint as `Power` for `SteadyState`, or use `PowerLow`/`PowerHigh` for `Ramp`/`Warmup`/`Cooldown`. For `IntervalsT`, use the midpoint as `OnPower`.
- **Durations** — convert everything to seconds: `8:00` → `480`, `8 min` → `480`, `1:30:00` → `5400`
- **Cadence** — include `Cadence` attribute only if the input explicitly states a cadence target. Omit otherwise.
- **Repeat intervals** — patterns like "3×8 min @ X% / Y min @ Z%" map to a single `<IntervalsT>` element.

---

## Step 3 — Apply default warmup and cooldown

If the workout description does **not** include a warmup, prepend one:
```xml
<Warmup Duration="180" PowerLow="0.40" PowerHigh="0.60" />
```

If the workout description does **not** include a cooldown, append one:
```xml
<Cooldown Duration="180" PowerLow="0.30" PowerHigh="0.55" />
```

If the description includes warmup/cooldown blocks, use those values instead.

---

## Step 4 — Map blocks to ZWO elements

Use this mapping to convert each parsed block:

| Parsed block type                         | ZWO element       | Key attributes                                     |
|-------------------------------------------|-------------------|----------------------------------------------------|
| Warmup / progressive ramp up              | `<Warmup>`        | `Duration`, `PowerLow`, `PowerHigh`                |
| Cooldown / progressive ramp down          | `<Cooldown>`      | `Duration`, `PowerLow` (end), `PowerHigh` (start)  |
| Steady / tempo / sweet spot / threshold   | `<SteadyState>`   | `Duration`, `Power`                                |
| Ramp (mid-workout, not warmup/cooldown)   | `<Ramp>`          | `Duration`, `PowerLow`, `PowerHigh`                |
| Repeating intervals (NxD min @ X% / Y%)  | `<IntervalsT>`    | `Repeat`, `OnDuration`, `OffDuration`, `OnPower`, `OffPower` |
| Free ride / unstructured recovery         | `<FreeRide>`      | `Duration`                                         |

### Element-specific rules

**`<Warmup>`**
- `PowerLow` = starting power, `PowerHigh` = ending power (ramps up).

**`<Cooldown>`**
- `PowerHigh` = starting power, `PowerLow` = ending power (ramps down from PowerHigh to PowerLow).
- Always set `PowerHigh` > `PowerLow` for a smooth power reduction.

**`<SteadyState>`**
- Use a single `Power` attribute for a fixed target.
- If the input gives a range (e.g. 88–93%), use the midpoint (`0.905`) as `Power`.

**`<Ramp>`**
- Use for power progressions in the body of the workout (not at start/end).
- Set `PowerLow` and `PowerHigh` to the ramp bounds; the platform determines direction from context.

**`<IntervalsT>`**
- All repeat cycles are expressed in a single element — do not unroll them into separate blocks.
- `OnDuration` and `OffDuration` are per-rep durations in seconds.
- `OnPower` = work interval power, `OffPower` = rest interval power.

**`<FreeRide>`**
- Use when the block has no power target ("easy spin", "recovery spin", "as needed").

---

## Step 5 — Assemble the ZWO file

Use this exact template. Fill in all placeholders. Preserve the XML declaration, element names, and attribute casing exactly — the format is case-sensitive.

```xml
<?xml version="1.0" encoding="utf-8"?>
<workout_file>
  <n>{WORKOUT_NAME}</n>
  <author>{AUTHOR}</author>
  <description>{DESCRIPTION}</description>
  <sportType>bike</sportType>
  <ftpOverride>{FTP_WATTS}</ftpOverride>
  <workout>
    {INTERVAL_BLOCKS}
  </workout>
</workout_file>
```

- `{WORKOUT_NAME}` — the workout name from Step 1
- `{AUTHOR}` — author from Step 1, or empty string
- `{DESCRIPTION}` — a one-sentence summary of the workout (you may generate this from the parsed structure if not provided)
- `{FTP_WATTS}` — the user's FTP as an integer (absolute watts)
- `{INTERVAL_BLOCKS}` — the sequence of ZWO elements from Step 4, each on its own line, indented with 4 spaces

### Formatting rules
- Use 2-space indentation for child elements of `<workout_file>`.
- Use 4-space indentation for elements inside `<workout>`.
- Self-close elements that have no children: `<SteadyState Duration="600" Power="0.88" />`
- Power values: use 2 decimal places minimum (`0.88`, `1.05`, `0.55`).
- Duration values: integers only, no decimal point.

---

## Step 6 — Output

Present the file as a fenced XML code block so the user can copy it or download it as a `.zwo` file:

````
```xml
<?xml version="1.0" encoding="utf-8"?>
<workout_file>
  ...
</workout_file>
```
````

After the code block, show a brief summary table:

| Block | Duration | Power |
|-------|----------|-------|
| Warmup | 3 min | 40→60% FTP |
| ... | ... | ... |
| **Total** | **X min** | |

Then ask: "Does this look right? Load it in MyWhoosh by saving the code block as a `.zwo` file and importing it in the Workout Builder."

---

## Edge cases

### No explicit warmup or cooldown in description
Add the 3-minute defaults from Step 3.

### Power given as absolute watts (e.g. "200W")
Convert to FTP fraction using the user's FTP: `200 / FTP`. Round to 2 decimal places.

### Over/under intervals (e.g. "2 min @ 95%, 1 min @ 105%" alternating)
If the pattern repeats, encode as `<IntervalsT>` where `OnDuration`/`OnPower` is the harder effort and `OffDuration`/`OffPower` is the easier one.

### Multiple steady-state blocks of different intensities
Each becomes its own `<SteadyState>` element in sequence.

### Ramp test or FTP test
Use `<FreeRide>` for the test segment:
```xml
<FreeRide Duration="1200" />
```

### Workout already has warmup/cooldown but they're very short (< 3 min)
Use the stated values — do not override or extend them. The 3-minute default only applies when warmup/cooldown is absent entirely.

### Description says "build to" or "ramp to"
Use `<Ramp>` for mid-workout progressions. Use `<Warmup>` only at the start of the workout.

### Cadence mentioned
Include `Cadence="{RPM}"` on the relevant element. If a range is given (e.g. "85–95 rpm"), use `CadenceLow="85" CadenceHigh="95"`.

### Cadence not mentioned
Omit all cadence attributes entirely.

---

## Complete worked example

**Input:**
```
Carson — 3×12-minute Sweet Spot efforts between 88-94% FTP
interspersed with 3-minute recoveries at 55% FTP.
My FTP is 260w.
```

**Parsed structure:**
- No explicit warmup → add 3-min default warmup
- 3 × (12 min @ 91% / 3 min @ 55%) → IntervalsT
- No explicit cooldown → add 3-min default cooldown

**Output:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<workout_file>
  <n>Carson</n>
  <author></author>
  <description>3×12 min Sweet Spot at 88–94% FTP with 3 min recoveries at 55%.</description>
  <sportType>bike</sportType>
  <ftpOverride>260</ftpOverride>
  <workout>
    <Warmup Duration="180" PowerLow="0.40" PowerHigh="0.60" />
    <IntervalsT Repeat="3"
                OnDuration="720" OffDuration="180"
                OnPower="0.91" OffPower="0.55" />
    <Cooldown Duration="180" PowerLow="0.30" PowerHigh="0.55" />
  </workout>
</workout_file>
```

| Block | Duration | Power |
|-------|----------|-------|
| Warmup | 3 min | 40→60% FTP |
| 3× Sweet Spot | 3×12 min on / 3×3 min off | 91% / 55% FTP |
| Cooldown | 3 min | 55→30% FTP |
| **Total** | **48 min** | |
