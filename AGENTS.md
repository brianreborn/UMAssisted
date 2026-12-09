# UMAssisted (public)

Requirements and GitHub Pages only. App source is **not** in this repo
(REQ-P3). Desktop brain: Grok Build on QODESH. Sibling private tree:
`../UMAssisted-private`.

- Source of truth: `REQUIREMENTS.md`.
- After edits: `python3.12 tools/gen_requirements_map.py` then commit
  `docs/index.html`, `docs/requirements-map.html`, `requirements-map.html`.
- CI: `.github/workflows/ci.yml` fails if the generated map is stale.
- Pages: https://brianreborn.github.io/UMAssisted/
- Do not add closed-source app files here.


---

# Android app (merged from UMAssisted-private)

# UMAssisted-private (dev)

Closed-source 1.0 alpha (REQ-P3). Desktop brain: Grok Build on QODESH.
Sibling public tree: `../UMAssisted` (requirements + capture scripts).

- Overlay: `docs/desktop-agent/`.
- Build: `./gradlew :app:assembleDebug` (or `gradlew.bat` on Windows).
- Tests: `./gradlew :app:testDebugUnitTest`.
- CI: `.github/workflows/ci.yml` on GitHub-hosted ubuntu (no device).
- `local.properties` is gitignored. Point `sdk.dir` at this machine's SDK.
- `captureScreen` expects `../UMAssisted/tools/capture_screen.sh`.
- Do not inject taps into the live Uma client (REQ-DEV1/DEV2).
- Do not assemble-release or publish unsigned APKs. Signing is local
  `keystore.properties` only.
