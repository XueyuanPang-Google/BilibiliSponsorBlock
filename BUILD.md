# Build instructions

This document is provided for add-on reviewers. It reproduces the submitted package exactly.

## Requirements

- Node.js **20.x** (the release workflow uses `node-version: '20'`; Node 22 also works for local builds)
- npm **10.x** (ships with Node 20)
- Linux, macOS, or Windows. No platform-specific tooling is required for the Firefox build.
- Network access to the public npm registry (`https://registry.npmjs.org`). All dependencies are pinned in `package-lock.json`; no private registries, no build-time secrets.

## Build steps

```bash
npm ci
cp config.json.example config.json
npm run build:firefox
```

The build output is `dist/`. The submitted `firefox-extension.zip` is the contents of that directory zipped from the inside (i.e. `manifest.json` at the archive root).

To regenerate a byte-comparable zip:

```bash
npx web-ext build --source-dir dist --artifacts-dir artifacts --filename firefox-extension.zip --overwrite-dest
```

## Notes for reviewers

- `npm run build:firefox` runs `webpack --env browser=firefox --config webpack/webpack.prod.js`. Multiple source files under `src/` are bundled into the single files under `dist/js/`, which is why the package contains bundled output and the source is submitted separately.
- No code is downloaded or evaluated at runtime. The extension loads every script from inside the package.
- Validator warnings regarding `The Function constructor is eval` and `Unsafe assignment to innerHTML` originate in bundled third-party UI libraries (React, `antd` and their transitive dependencies). They execute code that is part of the package; no remote content is involved.
- `config.json.example` contains only default server addresses and category metadata; it contains no secrets.
- This repository is a community-maintained fork of `hanydd/BilibiliSponsorBlock` (upstream discontinued). The extension ID was changed for this fork, so it is an independent listing.

## Version

See `manifest/manifest.json` → `version`. The submitted package corresponds to the tagged release in this repository.
