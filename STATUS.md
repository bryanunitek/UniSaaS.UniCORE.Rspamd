# STATUS — UniSaaS.UniCORE.Rspamd

- **Branches:** `main` = upstream Rspamd, anchored at 4.3.5, moved forward only by the weekly upstream-merge job; `unicore` = main + UniCORE overlay and, later, UniCORE work.
- **Purpose (SaaS twin, hosted on UniCORE.GVB):** spam scoring engine behind UniCORE Secure Messaging incl. email (Portals Wave 1, kind B: runs on the GVB, governed by a GVB native module, reached by the Portal only through the Web API / Middle Tier).
- **Owner:** GVB Services Claw (GVB module); UniCORE Claw (fork, merges, review).
- **Rules:** run the official upstream release matching this anchor; build from this fork only where we change code (Bryan GO 2026-12-27 20:25). Upstream Apache-2.0 licence, NOTICE and attribution kept; UniCORE additions under the repo's UniCORE terms; no feature claims until built and tested.
- **State 2026-12-28:** anchor + overlay only; no UniCORE code yet.
