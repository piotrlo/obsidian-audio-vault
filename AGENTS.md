# AudioVault plugin

Public Obsidian plugin. Read `README.md`, `manifest.json`, `package.json` and the affected source/tests before editing.

- The current README describes direct Cartesia generation and local MP3 playback. Do not assume the separate legacy backend handles the current plugin's audio.
- Internal task planning lives in Pracownia under AudioVault. Public support issues are not the internal backlog.
- Run the existing package scripts for typecheck, lint, tests and build; see `.github/workflows/checks.yml` for the checked sequence.
- Test interrupted generation, reuse of saved audio and offline playback when affected. Never use private vault notes or a paid live generation in automated tests.
- Preserve the documented key storage and privacy boundaries. Do not commit API keys, vault contents, recordings or private planning.
- A release build is not permission to tag, publish, submit or install in a user's vault.
- Documentation and commit subjects are English.
