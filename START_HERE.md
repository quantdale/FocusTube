# START HERE — FocusTube Entry Point

**[`AGENTS.md`](AGENTS.md) is the single authoritative guide for working in this repository.** Read it first.

## What FocusTube is

FocusTube is a personal-use native iOS (SwiftUI) YouTube client built for calm, intentional long-form viewing without Shorts, vertical swipe feeds, or algorithmic rabbit holes.

## How to start a session

1. Read [`AGENTS.md`](AGENTS.md).
2. Inspect current branch, recent commits, and the relevant Swift files directly (`App/`, `Sources/FocusTubeCore/`).
3. Check [`docs/adr/`](docs/adr/) for active architectural decisions (such as ADR-0007 official IFrame player and ADR-0008 local-first Atom/oEmbed direction) rather than assuming older specs or historical `.agent/` logs are still current.
4. Check [`docs/BLOCKERS.md`](docs/BLOCKERS.md) only if you hit an external/owner-gated dependency (macOS signing, physical iPhone verification).

## Development workflow

- **Product discovery (branches):** Explore boldly, critique the real iOS experience, and iterate rapidly without bureaucratic ceremony. Legacy code is never sacred — simplify or replace it when a better product experience demands it.
- **Integration & release qualification (`main` / iPhone):** Validate `FocusTubeCore` via `swift test`, verify the iOS build and journeys on macOS/Xcode CI, uphold Shorts-blocking and security/privacy safeguards, and leave physical-device signing/verification to the owner (`PERSONAL_RELEASE_CHECKLIST.md`).

## Historical `.agent/` files

Files under `.agent/` (`STATE.yaml`, `WAYPOINTS.yaml`, `checkpoints/`, `work-packets/`) preserve historical campaign records from earlier milestones. Use them for reference when helpful, not as a rigid lock against new product work or architectural improvements.
