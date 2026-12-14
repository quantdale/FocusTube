# Autonomous Execution Guide

**[`AGENTS.md`](../AGENTS.md) is authoritative.** This guide describes how agents operate autonomously on FocusTube without unnecessary ceremony.

## Default loop

1. **Orient quickly:** Inspect `git status`, current branch, `AGENTS.md`, and the relevant Swift code or ADRs (`docs/adr/`). Skip reading historical `.agent/` logs unless specifically needed.
2. **Choose the right mode:**
   - **Product discovery / feature work (branch):** Focus on the highest-leverage user experience improvement. Prototype boldly, critique the actual iOS experience, refine typography/layout/interaction, and delete or rewrite weak code.
   - **Bug fix / CI repair:** Reproduce, root-cause, apply a clean surgical fix, and verify.
   - **Integration / release qualification:** Run `swift test`, verify macOS/Xcode CI and Simulator journeys, confirm Shorts-blocking and privacy/security safeguards, and document any owner-only device checks (`PERSONAL_RELEASE_CHECKLIST.md`).
3. **Continue autonomously:** Do not stop to ask permission on ordinary design or implementation decisions. Parallelize independent research or disjoint edits when helpful.
4. **Handle blockers cleanly:** If blocked by owner-only hardware, Apple signing, or external credentials, log the concise blocker in `docs/BLOCKERS.md` and continue unblocked work. Never fabricate test runs, CI IDs, or physical-device results.

## When to escalate

Escalate only when:
- owner-only credentials, Apple signing, or physical iPhone verification is strictly required to proceed;
- continuing risks credential exposure, destructive data loss, or violating platform/security safeguards;
- a fundamental product direction decision genuinely requires the owner's input.
