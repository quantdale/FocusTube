# FocusTube Onboarding

Practical setup for a new workstation or fresh agent environment. For development philosophy, autonomy rules, and safeguards, see [`AGENTS.md`](AGENTS.md).

## 1. Host & prerequisites

- **Authoring:** Windows, Linux, or macOS. Platform-neutral logic in `Sources/FocusTubeCore/` builds and tests anywhere Swift is installed.
- **iOS build, Simulator & device release:** Requires macOS + Xcode + XcodeGen (local Mac or GitHub Actions macOS CI).

**Core tools**
- Git
- Swift toolchain (compatible with `Package.swift`)
- XcodeGen (`xcodegen` — generates `FocusTube.xcodeproj` from `project.yml`; never commit the generated project)
- Xcode on macOS for iOS builds, Simulator UI tests, and physical iPhone installation

## 2. Quick bootstrap

```bash
swift --version
swift test

# On macOS when building/running the iOS app:
xcodegen generate
swift package resolve
```

Use SourceKit-LSP / Xcode diagnostics when available so edits stay type-safe.

## 3. Secrets, signing & privacy

- Never commit secrets, OAuth credentials, API keys, Apple signing identities, or `Config/Secrets.local.xcconfig`.
- For personal iPhone signing on a Mac, copy `Config/Secrets.local.xcconfig.example` → `Config/Secrets.local.xcconfig` (gitignored) and follow [`PERSONAL_RELEASE_CHECKLIST.md`](PERSONAL_RELEASE_CHECKLIST.md).
- Authentication for GitHub and agent CLIs lives in machine-local configuration, never in tracked files.

## 4. Discovery vs. qualification

- **During product discovery (feature branches):** Start building and iterating quickly once your local toolchain works. Do not block creative exploration on full CI hardening or physical-device gates.
- **Before merging to `main` or releasing to device:** Verify `swift test`, macOS/Xcode CI build/tests, and applicable items in [`PERSONAL_RELEASE_CHECKLIST.md`](PERSONAL_RELEASE_CHECKLIST.md). If an external/owner prerequisite is missing (e.g., physical iPhone or Apple Team signing), log it concisely in `docs/BLOCKERS.md` and continue unblocked work.
