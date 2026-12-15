# Contributing

Thanks for helping improve XLSX Viewer.

## Local setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

For manual testing, copy the built runtime files into `.obsidian/plugins/xlsx-viewer/` in a test vault, reload the app, and open `.xlsx` files.

## Pull requests

- Keep the plugin read-only.
- Do not add network APIs in runtime plugin code.
- Do not add clipboard access without explicit user action and documentation.
- Preserve parser coverage for one-sheet workbooks, multi-sheet workbooks, empty sheets, basic value types, cached formula values, malformed input, and the render cap.
- Run `./scripts/check.sh` before opening a PR.

## Release assets

Community releases must include:

- `main.js`
- `manifest.json`
- `styles.css`

## Releasing

Only the maintainer, or an agent the maintainer asked to release. With the version bump and the changelog section (heading `## [0.2.2] - <date>`, with the brackets) merged to `main`:

- Dry run (everything except tag and publish): `./scripts/release-local.sh 0.2.2 --dry-run`
- Release: `./scripts/release-local.sh 0.2.2` builds from a clean clone of `main`, runs `./scripts/check.sh`, tags, publishes `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt`, and reads the release back with `./scripts/check.sh --release` (tag without `v`, not a draft, the assets and the manifest version).
- The release workflow in `.github/workflows` is not used while GitHub Actions is unavailable.
