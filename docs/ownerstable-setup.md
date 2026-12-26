# OwnersTable DSH Desktop

This fork builds the upstream DSH Desktop app. It adds this guide and a few
test fixes, and no feature of its own: long chats are compacted by the
Harness's own summarizer. The Harness packages are installed by npm and pinned
in `package-lock.json`, currently `0.2.1-rc.3`.

## Build on your machine

Use Node.js 22.12 or later and npm. Clone this fork, or use the desktop submodule
at the commit pinned by `developer-toolbox`:

```sh
git clone https://github.com/OwnersTable-Tools/dsh-desktop.git
cd dsh-desktop
npm ci
npm run package:dev:mac:arm64
```

On an Intel Mac use `npm run package:dev:mac:x64`. On Windows x64 use
`npm run package:dev:win` on Windows. Build on the target OS and architecture.
`developer-toolbox` offers the same process through `make dsh` on macOS.

These development packages are named **DSH Desktop Dev**, use a separate
profile, and write artifacts to `dist-dev/`. They do not migrate the existing
DSH Desktop profile. Local builds are not official signed/notarized releases;
signing depends on your build credentials. Follow the repository's release
runbook for a distributable release.

## Maintain and verify

```sh
npm test
npm run typecheck
npm run build
```

Keep the runtime pin and the lockfile together. Update the toolbox's desktop
pin only after the chosen commit is available in this fork.

## Upgrading from a build with Fast Jev

Earlier builds of this fork bundled a Fast Jev compaction plugin. It was removed
on 2026-12-26. Nothing needs changing: a saved on or off choice for it in
`desktop-host-plugins.json` is ignored.
