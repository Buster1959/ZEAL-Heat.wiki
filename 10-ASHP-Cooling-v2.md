## 10. Long-term goal (v2): ASHP heating + cooling

Not v1, not v2's opening milestone either — a **long-term goal**, contingent
on a real physical retrofit (special cooling-rated radiators/emitters,
installed with help from the installation team) that will initially cover
only 3 rooms, cost being the limiting factor. Schema fields reserved now
(§10.1) so the eventual build doesn't need another breaking migration;
**no cooling logic exists yet** — this section is a design capture, not a
build log.

### 10.1 Schema (reserved now, hidden, not acted on)

Added to `const.py` and the zone/room dict construction in
`config_flow.py`, with safe defaults, **not exposed in any Options Flow
form**:

```
# per zone (only meaningful when heat_source == ashp)
ashp_capability: enum [heat_only, heat_and_cool]   # default: heat_only

# per room
cooling_capable: bool   # default: false — a standard radiator must NEVER
                         # be sent cold water; this only becomes true for
                         # a room once its physical retrofit exists AND
                         # someone deliberately marks it so
```

Every existing/new zone and room gets these fields with the safe default
today — an ASHP-heat_source zone silently carries `ashp_capability:
heat_only` and every room `cooling_capable: false`, identical in behaviour
to before this stub existed. No user-visible change, no Coordinator
behaviour change.

### 10.2 What "system mode" means, and why it's not yet resolved

A single physical ASHP unit is in *one* mode at a time — heating or
cooling — it cannot do both simultaneously. If one ASHP serves multiple
zones (the common case, and true of the current install), **mode is a
property of the heat source itself, not of any individual zone** — this is
a genuine open design question the schema above doesn't yet answer:

- Should `ashp_capability` (and by extension, current mode) live at the
  zone level as stubbed, or move to a new integration-instance-level
  concept of "this ASHP" that multiple zones reference? The current stub
  places it per-zone only because `heat_source` itself is already
  per-zone (§5's "Heat source pulled forward" decision) — but that
  decision was made for the re-enable-delay use case, where per-zone
  genuinely made sense (a house could have an ASHP zone and a legacy
  boiler zone). Cooling mode doesn't have that same justification if
  there's only ever one physical ASHP in the building.
- However mode is scoped, it needs to be **runtime state, not static
  config** — likely a mode-select entity or switch the integration
  creates (similar pattern to the existing per-zone override switch),
  toggled manually or eventually by season/schedule. Not designed yet.

**This needs resolving before 10.1's schema is extended further** — worth
revisiting once the physical retrofit is scheduled, not before, since the
real installation details (is it genuinely one ASHP, or could a future
system have independent units) will settle the question rather than
guesswork now.

### 10.3 The core logic requirement: actively closing non-cooling rooms, not just excluding them

The critical distinction, and the reason this isn't simply "reuse the
existing `active` flag pattern for cooling": when a zone switches to
cooling mode, a room with `cooling_capable: false` cannot just be *skipped*
in demand evaluation the way an inactive room is for heating. Skipping a
room only stops it influencing the *decision* to run the pump — it does
nothing to that room's own TRV/valve, which could still be sitting open.
An open valve on a standard (non-cooling-rated) radiator, with cold water
now circulating through the zone's pipework, risks condensation on that
radiator regardless of whether the room "counted" toward demand.

So cooling mode requires the Coordinator to **actively command every
non-cooling-capable room's TRV(s) closed** for the duration — not a
passive exclusion, a positive shutoff action, symmetric with how it
already actively drives switches rather than just reading them. This
depends on the TRV entity supporting a genuine closed/off state via
`climate.set_hvac_mode` (most Zigbee/Z-Wave TRVs do support an `off`
mode that closes the valve, but this should be verified per TRV model
during the real build, not assumed universal) — and it needs a way to
**restore** each room's prior TRV state when the system reverts to heating
mode, since forcing them off must not silently overwrite whatever
heating setpoint/schedule they were previously running.

### 10.4 Extending standard radiators via dew-point interlock (v2, contingent)

Beyond the 3 dedicated cooling-rated radiators (§10.1–10.3), it may be
possible to run cold water through **standard** radiators too, using a
dew-point-tracking safety interlock rather than the radiator's own rating
— the same principle used commercially in chilled-ceiling/cooled-beam
systems. Genuinely viable in theory, contingent on getting the safety
design right, since a standard radiator has no manufacturer tolerance for
condensation at all.

**Sensing.** Two waterproof probes (e.g. DS18B20 via a wired hub like a
Fibaro Smart Implant) clamped to that radiator's **inlet and outlet**
pipes specifically — not a surface/IR reading on the radiator body, and
not reused from a general-purpose room sensor — insulation-taped to
exclude ambient draft contamination. Inlet+outlet (rather than outlet
alone) also yields a delta-T across that specific radiator, independently
useful for detecting a stuck/blocked circuit unrelated to dew point. Pair
with a **humidity sensor located near that radiator**, not a general room
sensor, since a radiator on an exterior wall/near a window can sit in a
meaningfully colder, damper microclimate than the room average.

**Dew point itself is the easy part** (Magnus-Tetens approximation from
temp + RH, a few lines of code) — the design effort is entirely in how the
margin and fail-safes are built, not the formula:

- **Margin must cover more than static sensor error.** It needs to absorb
  control-loop/thermal-inertia lag (pipework keeps cooling briefly after
  the valve shuts), probe response lag from the insulation wrap (the same
  wrap that excludes drafts also slows response to genuine rapid change),
  and a **rate-of-change trigger** on humidity specifically — a shower,
  cooking, or an opened window on a muggy day can spike humidity faster
  than a dew-point margin computed from instantaneous readings would
  catch.
- **Fail-safe default: missing/stale data = unsafe, valve closes.**
  "No response" must mean "hasn't updated within the expected interval,"
  not just "isn't reporting `unavailable`" — a Z-Wave mesh routing issue
  can leave a device reading as available in HA while its last real update
  is many minutes stale. Battery health becomes a safety-relevant signal
  under this design (a dying battery correctly triggers the safe default),
  which means low-battery warnings need to surface well before actual
  failure, or the system starts tripping unexpectedly and invites being
  overridden — which defeats the entire point of a fail-safe.
- **Fault scoping must not escalate beyond the affected room** — this is
  the important correction driven specifically by thinking about a large
  multi-zone install (a hotel, in particular): a single room's stale
  sensor or dew-point breach must never be allowed to escalate to
  shutting down heating/cooling for rooms or zones that have nothing to
  do with the fault. Correct escalation:
  1. **Room-level fault** → close that room's TRV only. Covers the
     overwhelming majority of real faults, affects nobody else.
  2. **TRV doesn't confirm closed within a timeout** → escalate to *that
     zone's* switch only (stop the pump serving that zone). In a
     single-zone house this is functionally "turn off the ASHP," but the
     code must act at the zone level, not assume zone == whole system —
     that assumption breaks the moment this runs on anything bigger than
     one zone.
  3. **Zone-level action still can't contain it** (e.g. no per-zone
     isolation exists in the plumbing) — reserved as a documented
     limitation/installation requirement, not an automatic action. At
     this scope the correct response is very likely "notify a human," not
     "the integration silently shuts down the whole building's
     heating/cooling" — especially relevant for a commercial/hotel
     deployment where that has consequences well beyond one room.
- **Latch until acknowledged, don't silently auto-recover.** A tripped
  fault whose sensor blips back to healthy a minute later should not
  quietly resume cooling on its own — require an explicit acknowledgement
  (a `persistent_notification`, the same mechanism already planned for
  §9.1's schedule suggestions) so a real recurring problem doesn't go
  unnoticed just because it happened to clear itself between polls.

**Outside software's control, flag to the installer:** standard radiators
generally aren't rated by their manufacturer for sustained external
condensation even with a well-designed interlock — repeated wet/dry
cycling risks long-term corrosion on components not treated for it. This
is a materials/warranty conversation for the installation team, not
something a safety margin resolves in software.

### 10.5 Not designed yet, flagged for when this is picked up

- The system-mode scoping question in §10.2.
- Whether `cooling_capable` rooms get their own separate cooling setpoint
  (a room wants 21°C heat in winter, but perhaps 24°C as a cooling
  ceiling in summer — likely two different numbers, not one setpoint
  serving both directions) — probably yes, which would mean either a
  second TRV-setpoint concept or a dedicated cooling schedule, not
  reusing the existing heating setpoint field.
- How the TRV state snapshot/restore mechanic in §10.3 should work — reuse
  the same "recompute from schedule at expiry" pattern from §3.1's boost
  mechanic (avoids trusting a frozen snapshot that might now be stale), or
  does cooling genuinely need its own state-restore logic since the
  trigger condition (mode switching, not a timer) is different in kind?
- Whether the re-enable delay concept (§5) needs a cooling-specific
  equivalent, or whether ASHP cooling has different anti-short-cycling
  characteristics than ASHP heating worth a separate suggested default.
- The exact scoping/data model for §10.4's dew-point interlock (per-room
  sensor pair references, margin/thresholds, fault-latch state) — not
  reserved in the schema yet, unlike §10.1's capability flags, since the
  design is still this fluid.

See also: [V2 Future Enhancements](11-V2-Future-Enhancements) for the
room-level cooling *sequence* (pumps, TRV manual/open, ASHP mode) that
sits alongside this page's dew-point *safety interlock* — related but
separate design threads, kept on separate pages since one (this page) is
mostly about protecting standard radiators from condensation, and the
other is about orchestrating the whole cooling cycle regardless of
whether any given room even has that problem to worry about.


---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
