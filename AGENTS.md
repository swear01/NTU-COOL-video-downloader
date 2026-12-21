## Project: NTU COOL Video Downloader

Chromium extension (MV3) that saves NTU COOL DASH videos as MP4.
Canonical repo: `swear01/NTU-COOL-video-downloader`. Upstream
`willychen0146/...` is a divergent legacy — never target it for PRs.

### Absolute rules

- `background/background.js` must keep the `onDeterminingFilename` listener
  scoped to our own in-flight MP4s only (see its comment block). An
  always-registered listener overrides every other downloader's filenames
  (Chrome: most recently installed extension wins; bare `suggest()` still
  counts as an empty override). See `docs/notes.md`.
- Releases go through the tag workflow: bump version (manifest.json,
  package.json, package-lock.json, README examples) → PR → merge → push
  `v<version>` tag. Never push a tag whose name differs from the manifest
  version.
- Chrome Web Store credentials live ONLY in the `cws-publish` GitHub
  environment; the store job is gated on the `CWS_ENABLED` repository
  variable. `scripts/publish-cws.mjs` must stay idempotent: same or newer
  store version = no-op.
- Every behavior change updates the relevant doc in the same change.

### Docs

- Store publishing setup & pipeline: `store/publishing.md`
- Agent handbook: `docs/overview.md`, `docs/structure.md`, `docs/notes.md`,
  `docs/commands.md`, `docs/plan.md`, `docs/roadmap.md`
