# ZWO Workout File Format Reference

ZWO is an XML-based workout format originating from Zwift, also supported by MyWhoosh and other training platforms. This document covers the full schema, encoding rules, and platform-specific notes needed to generate valid `.zwo` files from TrainerRoad workout descriptions.

---

## File structure overview

```xml
<?xml version="1.0" encoding="utf-8"?>
<workout_file>
  <!-- Metadata -->
  <n>Workout Name</n>
  <author>Author Name</author>
  <description>Workout description text.</description>
  <sportType>bike</sportType>
  <ftpOverride>250</ftpOverride>   <!-- optional: absolute watts -->

  <!-- Interval blocks -->
  <workout>
    <Warmup ... />
    <SteadyState ... />
    <IntervalsT ... />
    <Cooldown ... />
  </workout>
</workout_file>
```

---

## Encoding rules

### Power
- Always expressed as **decimal FTP fractions** — never absolute watts.
- `0.50` = 50% FTP, `0.75` = 75% FTP, `1.00` = 100% FTP, `1.20` = 120% FTP
- Floating-point representation artefacts are normal: `0.89999998` is 90% FTP.
- `ftpOverride` in the header is the **one exception** — it takes absolute watts and overrides the user's stored FTP for power calculations.

### Duration
- All durations are specified in **seconds**.
- 5 minutes → `300`, 10 minutes → `600`, 20 minutes → `1200`

### Cadence
- Specified in **RPM** as integer values.
- Omit cadence attributes entirely if no cadence target is specified.

---

## Root element and metadata

```xml
<workout_file>
```
Required root element.

| Child element        | Required | Description                                              |
|----------------------|----------|----------------------------------------------------------|
| `<n>`                | No       | Workout name displayed in the platform UI                |
| `<author>`           | No       | Creator name (free text, may be empty string)            |
| `<description>`      | No       | Free-text workout description                            |
| `<category>`         | No       | Organisational category (e.g. "Base Building")           |
| `<subcategory>`      | No       | Secondary category                                       |
| `<sportType>`        | No       | `bike` or `running` — default is bike                    |
| `<ftpOverride>`      | No       | Absolute watts; overrides user FTP for this workout      |
| `<ftpMaleOverride>`  | No       | FTP override for male users                              |
| `<ftpFemaleOverride>`| No       | FTP override for female users                            |
| `<workout>`          | **Yes**  | Container for all interval blocks                        |

---

## Interval block elements

All interval blocks live directly inside `<workout>`. Blocks execute in document order.

---

### `<Warmup>`

Progressive ramp from `PowerLow` up to `PowerHigh` over `Duration` seconds.

```xml
<Warmup Duration="600" PowerLow="0.40" PowerHigh="0.75" />
```

| Attribute      | Required | Type    | Description                        |
|----------------|----------|---------|------------------------------------|
| `Duration`     | **Yes**  | int     | Length in seconds                  |
| `PowerLow`     | **Yes**  | float   | Starting power (FTP fraction)      |
| `PowerHigh`    | **Yes**  | float   | Ending power (FTP fraction)        |
| `Cadence`      | No       | int     | Target cadence (RPM)               |
| `CadenceHigh`  | No       | int     | High end of cadence range          |
| `CadenceLow`   | No       | int     | Low end of cadence range           |

---

### `<Cooldown>`

Progressive ramp from `PowerHigh` down to `PowerLow` over `Duration` seconds. Attribute semantics mirror `<Warmup>`.

```xml
<Cooldown Duration="300" PowerLow="0.30" PowerHigh="0.75" />
```

Attributes identical to `<Warmup>`.

> **Note:** The naming is counterintuitive — `PowerHigh` is the *starting* power, `PowerLow` is the *ending* power (since you are ramping down).

---

### `<SteadyState>`

Constant power for `Duration` seconds.

```xml
<SteadyState Duration="1200" Power="0.88" Cadence="90" />
```

| Attribute      | Required | Type    | Description                              |
|----------------|----------|---------|------------------------------------------|
| `Duration`     | **Yes**  | int     | Length in seconds                        |
| `Power`        | **Yes*** | float   | Target power (FTP fraction)              |
| `PowerHigh`    | No       | float   | High end if a power range is given       |
| `PowerLow`     | No       | float   | Low end if a power range is given        |
| `Cadence`      | No       | int     | Target cadence (RPM)                     |
| `CadenceHigh`  | No       | int     | High end of cadence range                |
| `CadenceLow`   | No       | int     | Low end of cadence range                 |

\* Use either `Power` (single value) or `PowerHigh`/`PowerLow` (range). Single `Power` is preferred for clarity.

---

### `<Ramp>`

Progressive power change over `Duration` seconds — can ramp up or down depending on which value is higher.

```xml
<Ramp Duration="300" PowerLow="0.75" PowerHigh="1.20" />
```

| Attribute      | Required | Type    | Description                        |
|----------------|----------|---------|------------------------------------|
| `Duration`     | **Yes**  | int     | Length in seconds                  |
| `PowerLow`     | **Yes**  | float   | Lower bound of ramp (FTP fraction) |
| `PowerHigh`    | **Yes**  | float   | Upper bound of ramp (FTP fraction) |
| `Cadence`      | No       | int     | Target cadence (RPM)               |
| `CadenceHigh`  | No       | int     | High end of cadence range          |
| `CadenceLow`   | No       | int     | Low end of cadence range           |

> Direction (up vs down) is determined by whether the block follows increasing or decreasing order — `<Ramp>` itself is agnostic; the platform interpolates from `PowerLow` to `PowerHigh` or vice versa based on context. In practice: for a ramp-up, specify a lower `PowerLow` and higher `PowerHigh`; for a ramp-down, reverse them.

---

### `<IntervalsT>`

Repeating work/rest intervals. The entire on/off cycle repeats `Repeat` times.

```xml
<IntervalsT Repeat="4" OnDuration="300" OffDuration="180"
            OnPower="1.05" OffPower="0.55" />
```

| Attribute      | Required | Type    | Description                                      |
|----------------|----------|---------|--------------------------------------------------|
| `Repeat`       | **Yes**  | int     | Number of work+rest cycles                       |
| `OnDuration`   | **Yes**  | int     | Work interval duration in seconds                |
| `OffDuration`  | **Yes**  | int     | Rest interval duration in seconds                |
| `OnPower`      | **Yes**  | float   | Work interval power (FTP fraction)               |
| `OffPower`     | **Yes**  | float   | Rest interval power (FTP fraction)               |
| `Cadence`      | No       | int     | Target cadence during work intervals             |
| `CadenceHigh`  | No       | int     | High end of work cadence range                   |
| `CadenceLow`   | No       | int     | Low end of work cadence range                    |
| `CadenceResting` | No     | int     | Cadence target during rest intervals             |
| `PowerOnHigh`  | No       | float   | High end of work power range                     |
| `PowerOnLow`   | No       | float   | Low end of work power range                      |
| `PowerOffHigh` | No       | float   | High end of rest power range                     |
| `PowerOffLow`  | No       | float   | Low end of rest power range                      |

---

### `<FreeRide>`

Unstructured riding — power is rider-controlled. Used for recovery blocks where no target is appropriate.

```xml
<FreeRide Duration="300" />
```

| Attribute  | Required | Type | Description           |
|------------|----------|------|-----------------------|
| `Duration` | No       | int  | Length in seconds     |
| `Cadence`  | No       | int  | Suggested cadence     |

---

### `<textevent>` (sub-element)

Displays a coach text message at a specific time within a block. Lives inside any interval element.

```xml
<SteadyState Duration="600" Power="0.75">
  <textevent timeoffset="0" message="Settle in at 75% FTP" />
  <textevent timeoffset="300" message="Halfway — stay steady" />
</SteadyState>
```

| Attribute    | Required | Description                                           |
|--------------|----------|-------------------------------------------------------|
| `timeoffset` | **Yes**  | Seconds after block start when message appears        |
| `message`    | **Yes**  | Text content to display                               |

> **MyWhoosh note:** Text events placed before intervals are dropped during ZWO import/export cycles (known bug). For MyWhoosh targets, `<textevent>` elements are optional and may not display reliably.

---

## MyWhoosh compatibility notes

MyWhoosh supports ZWO import via its Workout Builder.

| Feature                          | MyWhoosh support    |
|----------------------------------|---------------------|
| `<Warmup>`, `<Cooldown>`         | Full                |
| `<SteadyState>`                  | Full                |
| `<Ramp>`                         | Full                |
| `<IntervalsT>`                   | Full                |
| `<FreeRide>`                     | Full                |
| `<textevent>`                    | Partial (buggy — messages before intervals may be dropped) |
| `<ftpOverride>`                  | Supported           |
| Cadence attributes               | Supported           |
| `<sportType>running</sportType>` | Not confirmed       |

**Recommendations for MyWhoosh targets:**
- Omit `<textevent>` elements or treat them as optional decoration.
- Include `<ftpOverride>` when the user's FTP is known — it ensures consistent power targets.
- All power values should be FTP fractions; MyWhoosh does not expect absolute watts in interval attributes.

---

## Common TrainerRoad → ZWO mappings

| TrainerRoad pattern                        | ZWO element      |
|--------------------------------------------|------------------|
| Warmup (progressive ramp up)               | `<Warmup>`       |
| Cooldown (progressive ramp down)           | `<Cooldown>`     |
| Steady effort / tempo / sweet spot block   | `<SteadyState>`  |
| Progressive ramp (not warmup/cooldown)     | `<Ramp>`         |
| Repeating intervals (e.g. 4×5 min @ 105%) | `<IntervalsT>`   |
| Recovery spin / unstructured               | `<FreeRide>`     |

---

## Annotated examples

### Example 1 — Simple (warmup + steady-state + cooldown)

```xml
<?xml version="1.0" encoding="utf-8"?>
<workout_file>
  <n>Tempo Ride</n>
  <author></author>
  <description>30 minutes at tempo pace, bookended by warmup and cooldown.</description>
  <sportType>bike</sportType>
  <ftpOverride>250</ftpOverride>
  <workout>
    <!-- 10-minute warmup: ramp from 40% to 65% FTP -->
    <Warmup Duration="600" PowerLow="0.40" PowerHigh="0.65" />

    <!-- 30-minute steady effort at 76% FTP (tempo zone) -->
    <SteadyState Duration="1800" Power="0.76" />

    <!-- 5-minute cooldown: ramp from 60% down to 30% FTP -->
    <Cooldown Duration="300" PowerLow="0.30" PowerHigh="0.60" />
  </workout>
</workout_file>
```

Total duration: 45 minutes (2700 seconds)

---

### Example 2 — Complex (warmup + ramp + intervals + recovery + cooldown)

```xml
<?xml version="1.0" encoding="utf-8"?>
<workout_file>
  <n>VO2 Max Builder</n>
  <author></author>
  <description>5×3 min at 120% FTP with 2 min recovery. Hard VO2 max work.</description>
  <sportType>bike</sportType>
  <ftpOverride>250</ftpOverride>
  <workout>
    <!-- 15-minute warmup: easy spin building to 70% FTP -->
    <Warmup Duration="900" PowerLow="0.40" PowerHigh="0.70" />

    <!-- 5-minute ramp up to threshold to prime the system -->
    <Ramp Duration="300" PowerLow="0.70" PowerHigh="1.00" />

    <!-- 5 rounds: 3 min hard @ 120%, 2 min recovery @ 55% -->
    <IntervalsT Repeat="5"
                OnDuration="180" OffDuration="120"
                OnPower="1.20" OffPower="0.55"
                Cadence="100" CadenceResting="85" />

    <!-- 3-minute easy spin before cooldown -->
    <SteadyState Duration="180" Power="0.50" />

    <!-- 10-minute cooldown -->
    <Cooldown Duration="600" PowerLow="0.25" PowerHigh="0.55" />
  </workout>
</workout_file>
```

Total duration: 55 minutes (3300 seconds) + interval set (5×(180+120) = 1500 s = 25 min)
→ Actual total: 15 + 5 + 25 + 3 + 10 = 58 minutes

---

## Naming quirks and gotchas

The ZWO format has inconsistent naming conventions — this is a known design flaw:

- Element names mix conventions: `<workout_file>` (snake_case) vs `<SteadyState>` (PascalCase) vs `<textevent>` (lowercase)
- Attribute names mix conventions: `PowerLow` (PascalCase) vs `timeoffset` (lowercase) vs `OnDuration` (PascalCase)
- `<Cooldown>` uses `PowerHigh` for the *starting* power and `PowerLow` for the *ending* power — the opposite of what the names suggest at first glance

These quirks must be reproduced exactly for files to be valid.
