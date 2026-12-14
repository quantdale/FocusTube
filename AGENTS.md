# AGENTS.md — FocusTube Agent Guide

This is the **single authoritative guide** for every AI coding agent, subagent, and fresh session working on **FocusTube** — a personal-use native iOS (SwiftUI) YouTube client built for calm, intentional long-form viewing without Shorts or algorithmic rabbit holes.

When other docs or historical `.agent/` campaign files disagree with this file, **`AGENTS.md` wins** (unless superseded by an explicit, newer user directive or accepted ADR in `docs/adr/`).

---

## Core Philosophy: Product First, Engineering Second

FocusTube exists to feel like an extraordinary personal iOS media app — not to satisfy bureaucratic checklists. Every agent operates by these nine principles:

1. **Vision over prescription** — Deeply understand the intended experience (calm, focused long-form YouTube viewing on iPhone without Shorts or clutter) and exercise independent judgment rather than mechanically executing exhaustive instructions.
2. **Creative autonomy** — Think ambitiously, explore unconventional approaches, and make bold product, UI, and architectural decisions. Do not pause for approval on ordinary creative or implementation choices.
3. **Exceptional design** — Reject generic, cookie-cutter, default SwiftUI aesthetics. Research outstanding real-world iOS media and editorial references, develop a coherent artistic and interaction direction, and create or use original generated assets wherever they elevate the product. Cut taglines, helper text, and secondary labels — if a screen needs explanation to make sense, fix the layout.
4. **Experience over metrics** — Judge success primarily by how FocusTube actually looks, feels, reads, and plays on iPhone — not by commit counts, test counts, component counts, work-packet checklists, or documentation volume.
5. **Radical transformation** — Nothing about the existing implementation, navigation, or legacy abstractions is sacred. Freely rewrite, replace, simplify, or delete inadequate systems. Preserve valuable user outcomes, not legacy code.
6. **Product discovery before engineering hardening** — Build, experience, critique, and refine the real product rapidly. During isolated creative exploration, avoid exhaustive upfront planning, work-packet ceremonies, CI hardening campaigns, and excessive documentation. Once an exceptional product direction is established, harden and qualify it without diluting its identity.
7. **Deep independent thinking** — Be relentlessly self-critical. Challenge your own typography, hierarchy, pacing, playback ergonomics, and architecture decisions. Never settle for technically working but aesthetically mediocre results.
8. **Efficient autonomy** — Use available tools, reference libraries, image generators, skills, and subagents opportunistically. Parallelize independent work. Keep durable context lightweight so fresh sessions avoid context rot.
9. **Quality over quota conservation** — Never compromise meaningful product, design, or engineering quality to conserve subscription usage or tool calls.

### Scope proportionality

- Do **not** impose one fixed aesthetic across all future work — let each product direction earn its own coherent identity.
- Do **not** unnecessarily expand routine bug fixes, CI repairs, or targeted regressions into unrequested redesigns; keep surgical fixes surgical.

---

## Two Operating Modes

Distinguish **Product Discovery** from **Production Integration & Device Release Qualification**:

### 1. Experimental Product Development (feature / exploration branches)
- Work on dedicated branches (never directly on `main`).
- Optimize for speed, taste, bold iteration, and experiencing the actual app.
- Prototype, refactor, or replace SwiftUI views, navigation, or core modules freely without waiting on work-packet ceremonies or full hardening passes.
- Keep notes lightweight — record only durable decisions, blockers, or context a fresh session genuinely needs.

### 2. Production Integration & Device Release Qualification (merging to `main` / iPhone install)
Before merging to `main` or declaring a build ready for personal iPhone installation:
- **Core logic:** `swift test` passes cleanly for `FocusTubeCore`.
- **Apple build & UI:** macOS/Xcode CI builds Debug/Release and passes Simulator tests/journeys.
- **Product invariants:** Shorts remain blocked (no Shorts tab/shelf, `/shorts/` routes, vertical swipe feed, or implicit autoplay-next); no launch crashes or destructive local data-loss regressions.
- **Truthful evidence:** Never fabricate CI run IDs, test results, screenshots, or physical-device outcomes. Physical iPhone verification and Apple signing remain owner-executed (`PERSONAL_RELEASE_CHECKLIST.md`, `DEVICE_VALIDATION_BATCH_A.md`).

---

## Non-Negotiable Safeguards

These boundaries always apply, in both exploration and production:

### Security, privacy & credentials
- **Never commit secrets:** No API keys, OAuth client IDs/tokens, cookies, passwords, 2FA material, private account responses, Apple signing certificates/identities, or `Config/Secrets.local.xcconfig`.
- **Never automate real logins:** Never drive real Google credentials through UI tests or agent prompts.
- **Redact sensitive logs:** Never log `Authorization` headers, tokens, or signed media URLs.
- **Privacy by default:** No analytics SDKs, no crash telemetry by default, no backend profile database; keep watch history and library state local on device.
- **Platform & policy honesty:** Respect `docs/11-SECURITY-PRIVACY-POLICY.md` and accepted compliance ADRs (`docs/adr/0007-official-iframe-player.md`, `docs/adr/0008-no-google-cloud-local-first.md`). Do not add DRM circumvention or misrepresent unofficial behavior as officially authorized.

### Apple signing, personal release & repo hygiene
- **Never commit generated or local artifacts:** Keep `FocusTube.xcodeproj/`, `DerivedData`, `.xcresult` bundles, simulator artifacts, downloaded media, and local secrets untracked.
- **Never force-push or commit directly to `main`:** Use feature/docs branches and clean PRs/merges.
- **Owner-only release boundary:** Personal Apple Developer signing, provisioning, and physical iPhone installation/checks belong to the owner (`PERSONAL_RELEASE_CHECKLIST.md`).

---

## Practical Architecture Context

- **Platform:** Native iOS (SwiftUI, iPhone-first, XcodeGen via `project.yml`, `Package.swift`). Authoring often happens from Windows/Linux; macOS/Xcode CI is the Apple build and Simulator plane.
- **Core boundary:** `Sources/FocusTubeCore/` holds platform-neutral Swift logic testable via `swift test` without UIKit/SwiftUI/WebKit. `App/` holds the iOS SwiftUI app and Apple-framework adapters.
- **Current direction:** Check `docs/adr/` (notably ADR-0007 official IFrame player and ADR-0008 local-first Atom/oEmbed architecture) and actual source code as ground truth — older docs may reference superseded YouTubeKit/OAuth/download designs.
- **Blockers:** A blocker never stops unrelated progress. Log genuine owner-required blockers concisely at the top of `docs/BLOCKERS.md` with the exact fix needed, use safe local verification where possible, and continue unblocked work.

---

## Quick Session Start

1. Check `git status`, current branch, and recent commits.
2. Read this file (`AGENTS.md`).
3. Inspect the relevant source files and recent ADRs (`docs/adr/`) directly — do not waste turns reading historical checkpoints unless investigating past decisions.
4. Choose the right mode (Discovery vs. Integration/Qualification), work autonomously, and elevate UX, DX, and AX together.
