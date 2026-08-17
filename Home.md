# ZEAL — Zoned, Efficient, Adaptive, Learning heating control

This wiki holds the project definition, decisions log, and design docs for
ZEAL — a working name, still draft pre-v1, though the code now matches:
domain `zeal`, folder `custom_components/zeal/`), a Home Assistant custom
integration
for zone-based heating control. If you just want to **install and use**
the integration, see the [README](https://github.com/Buster1959/ZEAL#readme)
and [TEST_PLAN.md](https://github.com/Buster1959/ZEAL/blob/main/TEST_PLAN.md)
in the main repo instead — this wiki is the design/development record, not
end-user documentation.

## 📛 Standing pre-v1 policy

**Assume every schema/behaviour change is breaking until v1 is actually
tagged.** This is being designed and tested one stage at a time, with real
hardware surfacing what needs to change as testing happens — expect zones
to occasionally need reassignment or full recreation after an update.
Each [Decisions Log](05-Decisions-Log) entry states whether a given change
was breaking or not; where it doesn't say, assume breaking. This stops
being the default assumption once v1 ships.

## Page index

1. [Purpose and Naming](01-Purpose-and-Naming) — what this project is,
   why it's called ZEAL, rename status
2. [Architecture Decision](02-Architecture-Decision) — why a native HA
   integration instead of AppDaemon/Lovelace-card alternatives
3. [Components](03-Components) — Config Flow, Options Flow, Coordinator,
   entities, data model, current build status
4. [Migration Path](04-Migration-Path) — old AppDaemon setup → this
   integration, file by file
5. [Decisions Log](05-Decisions-Log) — every resolved design question,
   what was found, what was decided, breaking or not
6. [Testing Plan](06-Testing-Plan) — high-level test strategy (see the
   main repo's `TEST_PLAN.md` for the actual step-by-step walkthrough)
7. [Milestones](07-Milestones) — roadmap with current status per milestone
8. [Out of Scope](08-Out-of-Scope) — explicitly not in v1, and why
9. [Future Learning](09-Future-Learning) — adaptive schedule suggestions
   and thermal-lag preheat (post-v1)
10. [ASHP Cooling v2](10-ASHP-Cooling-v2) — long-term goal: heat+cool
    ASHP support, dew-point interlock for standard radiators, fault-scoping
    for multi-zone/hotel-scale installs
11. [V2 Future Enhancements](11-V2-Future-Enhancements) — parking lot for
    undecided ideas (cooling sequence design, open questions) so nothing
    discussed in conversation gets lost before it's ready to become a
    real decision

## Repo vs. wiki — why the split

Design/decision-log content lives here rather than in the main repo
because it's a fast-moving working document (edited far more often than
the code itself) and was outgrowing a single file. The main repo stays
focused on what someone installing this actually needs: source code,
`README.md`, `LICENSE`, and `TEST_PLAN.md`. See the README's footer for
how to get both if you're cloning.

**If you're a contributor:** the wiki has its own separate git history
from the main repo (`ZEAL.wiki.git`) — clone it separately if you want to
edit these pages via git rather than the GitHub web UI.
