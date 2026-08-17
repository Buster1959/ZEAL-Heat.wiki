# 11. V2 Future Enhancements — parking lot

Purpose of this page: capture ideas and design threads that have come up
in conversation but aren't decided or built yet, so they don't get lost
between sessions. Nothing on this page is committed to — it's a holding
area, not a roadmap. Compare to page 10 (ASHP Cooling v2), which is the
more settled design for the dew-point safety interlock specifically; this
page is for everything *around* that which is still actively being
figured out, plus anything else that comes up later.

## Idea: room-level cooling sequence, using TRVs as dumb valves

**Source:** conversation, 17 Aug 2026. Not built, not fully decided —
captured here so the shape of the idea survives even if the details
change.

**The core problem this solves:** every Z-Wave/Zigbee TRV surveyed so far
only supports heating — there's no such thing as a TRV that modulates to
a *cooling* setpoint. `ZealRoomThermostat` (§3.1/§5, built) is the answer
for the software side of "what's the target temperature," but it doesn't
by itself solve the hardware problem of a physical TRV having no concept
of cooling at all.

**Proposed sequence, room by room, when a zone switches to cool mode:**

1. Every room's `ZealRoomThermostat` is set to cool mode.
2. Pumps for the zone turn off.
3. Every (cooling-capable) room's TRVs are opened fully and set to
   **manual** mode — i.e. the physical TRV stops trying to modulate to
   any setpoint at all; it becomes a dumb, always-open valve. The
   thermostat's own setpoint (now a *cooling* target) is what the
   Coordinator watches instead of the TRV.
4. The ASHP itself is set to cool mode.
5. Pumps turn back on.
6. As each room's temperature (from its sensors, same averaging logic
   already built) reaches its cooling target, that room's TRVs are turned
   **off** (closed) — this is the "off" state doing double duty as "valve
   shut, no more cold water to this radiator," same mechanism the dew-
   point interlock (page 10) already uses for its own reasons.
7. Once every room in a zone has reached its cooling target (all TRVs in
   the zone therefore off), the zone's pump turns off.

**Critical constraint, not yet reflected in the sequence above:** step 3
("open all valves fully") must **only** apply to rooms that are both
`cooling_capable: true` (§10.1's reserved schema field) **and** not
currently fault-latched by the dew-point interlock (page 10, §10.4). A
room already safety-latched closed must stay closed regardless of the
zone entering cool mode — this sequence cannot be allowed to override
that safety layer. The description above doesn't yet say this explicitly
in its own right; it needs to, once this gets built for real.

## Open questions / decisions still needed

### 1. Does the physical TRV actually support "manual + fully open"?
Same caution already logged for the dew-point interlock's own TRV `off`
behaviour (page 10, §10.3): whether a given TRV model genuinely supports
a manual/fully-open state (not just `off`) needs verifying per actual
hardware, not assumed universal across Z-Wave/Zigbee TRVs generally.

### 2. Where does "system mode" (heat vs. cool) actually live?
Raised in page 10 §10.2, still unresolved, and now sharpened by
`ZealRoomThermostat` actually existing: each thermostat currently has its
own independently-settable `hvac_mode` (`HEAT`/`OFF` only, for now). Once
`COOL` is added, does each room's thermostat get its mode set
independently by the user (risking some rooms in heat, others in cool,
simultaneously — physically meaningless for a single ASHP that can only
run one mode at a time), or does a **higher-level system/zone-level mode
control** (a new entity? a service call? see page 10 §10.2's original
framing) drive every room's thermostat mode together, with individual
per-room `hvac_mode` becoming effectively read-only/synced rather than a
free user choice? This wasn't a live tension before the thermostat
existed — it is now, since the entity's mode is technically a normal
climate control a user could try to change per-room today, with no
guardrail stopping them.

### 3. Re-entering cool mode: reopen every valve, or check temperature first?
Minor efficiency question, not a safety one: if a room already reached
its cooling target on a previous cycle and the zone re-enters cool mode
(e.g. after a brief pump-off), should step 3 unconditionally reopen every
cooling-capable room's valve, or check current temperature against target
first and skip rooms already satisfied? Not decided; low priority
compared to the safety-related open items above.

### 4. Cooling-specific re-enable delay?
Page 10 §10.5 already flags this: does the zone's re-enable delay concept
(§5, per-heat-source suggested defaults) need a cooling-specific
equivalent, or does ASHP cooling have different anti-short-cycling
characteristics worth a separate suggested default from ASHP heating?
Still open.

### 5. Cooling setpoint storage
Page 10 §10.5 also already flags: does a `cooling_capable` room get its
own separate cooling setpoint (a room might want 21°C heat in winter but
24°C as a cooling ceiling in summer — plausibly two different numbers,
not one setpoint serving both directions)? Now that `ZealRoomThermostat`
exists, this has a more concrete home: it could be a second stored
setpoint on the same entity, exposed once `ClimateEntityFeature` supports
dual setpoints for that mode, or a second thermostat concept entirely.
Not designed yet.

## Not on this page

Anything already reasonably settled lives in the main definition pages,
not here — in particular:
- The dew-point interlock's sensing, fail-safe defaults, and
  hotel-scale fault-scoping principle: page 10, §10.4.
- `ashp_capability`/`cooling_capable` reserved schema fields: page 10,
  §10.1.
- The multi-fuel `heat_source` field (built, used for re-enable-delay
  suggestions today): §5's "Heat source pulled forward" entry.

This page is specifically for things that are still just ideas in
conversation, not yet given a settled home elsewhere.


---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
