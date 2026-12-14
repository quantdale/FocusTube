# CLAUDE.md

Read and follow [`AGENTS.md`](AGENTS.md) — it is the single authoritative guide for all agents working on FocusTube.

## Key reminders
- **Philosophy:** Product First, Engineering Second. Prioritize the actual iOS viewing experience, bold creative craft, and rapid product discovery before engineering hardening.
- **Branches & hygiene:** Work on dedicated branches; never commit directly to `main` or commit `FocusTube.xcodeproj/`, `DerivedData`, or secrets (`Config/Secrets.local.xcconfig`).
- **Two modes:** Iterate freely during experimental product discovery; qualify thoroughly (`swift test`, macOS/Xcode CI, Shorts-blocking and privacy/security safeguards) before merging to `main` or personal iPhone release.
- **Ground truth:** Trust current code and recent ADRs (`docs/adr/`) over historical `.agent/` logs.
