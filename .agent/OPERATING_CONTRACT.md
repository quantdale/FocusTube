# Agent Operating Contract

**[`AGENTS.md`](../AGENTS.md) is the single authoritative contract for FocusTube.** This file summarizes practical execution norms aligned with **Product First, Engineering Second**.

## Core operating norms

- **Lead with the product experience:** Design, visual polish, and playback/reading ergonomics are first-class from the start — never defer craft to an imaginary later pass.
- **Rewrite freely when warranted:** Existing abstractions, views, and legacy modules are not sacred. Simplify or replace inadequate code to serve the product vision.
- **Work in two modes:**
  - *Experimental product discovery (branches):* Iterate rapidly without work-packet ceremonies, speculative test hardening, or heavy state-file bookkeeping.
  - *Integration & release qualification (`main` / iPhone):* Ensure `swift test`, macOS/Xcode CI builds/tests, Shorts-blocking invariants, and security/privacy boundaries are truthfully verified before merge or release.
- **Keep scope proportional:** Keep routine bug fixes and CI repairs focused and surgical; do not force unrelated redesigns.
- **Protect non-negotiables:** Never commit secrets, signing material, or generated Xcode artifacts; never automate real Google credentials; never fabricate CI or device evidence.
- **Parallelize cleanly:** Subagents may investigate or build disjoint scopes in parallel; avoid conflicting writes to the same files.
- **Lightweight durable context:** Keep any handoff notes, ADRs, or `docs/BLOCKERS.md` entries brief and factual so fresh sessions can resume immediately without context rot.
