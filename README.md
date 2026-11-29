# Rustrak for musl

Static `x86_64-unknown-linux-musl` builds of [Rustrak](https://github.com/rustrak/rustrak) for servers without glibc
(Alpine) and without Docker. The server is built from an unmodified upstream commit, pinned here as the git submodule
`rustrak`, with the upstream release profile. This repository holds only the workflow that does it. It is not affiliated
with the Rustrak project.

## What a release holds

- `rustrak-<tag>-x86_64-unknown-linux-musl.tar.gz`: the `rustrak` server binary;
- `static.tar.gz`: the dashboard (`static/`, for `RUSTRAK_DASHBOARD_DIR`), built from the same commit;
- `SHA256SUMS`: their SHA-256 (`sha256sum -c SHA256SUMS`);
- the release notes name the upstream commit it was built from.

## The one difference from upstream

The dashboard is built with `VITE_RUSTRAK_VERSION_CHECK_ENABLED=false`, a build-time switch upstream provides
(`apps/dashboard/src/shared/api/version-check.ts`): the browser does not ask `https://rustrak.dev/versions.json` for new
versions. The source is not changed, and the build uses the commands of upstream's dashboard image (Node 24, the pnpm
version of `packageManager`, `pnpm install --frozen-lockfile`, `pnpm --filter "@rustrak/dashboard..." build`), with
`--ignore-scripts` added to the install: no workspace package runs an install script. The workflow stops if the
compiled check is still on. Everything else equals `/app/static` of the official image `rustrak/rustrak-server:<tag>`.
Releases up to `v0.34.1-musl` hold no dashboard.

## Build another version

1. Move the submodule to the upstream tag and commit it:
   `git -C rustrak fetch --tags && git -C rustrak checkout v0.33.0 && git add rustrak && git commit -m "Pin Rustrak v0.33.0"`
2. Push, then Actions, "Build Rustrak for musl", Run workflow, with the same tag. With `publish` off (the default) the
   run only builds and leaves the files as an artifact of the run, to check first; with `publish` on it also makes the
   release.
3. To release the files already checked instead of building again, run it with `publish` on and `run-id` set to the
   number of that run. The release is made only if that run is a successful run of this workflow, from the same commit
   or one before it, built from the commit of the same tag, and its artifact downloads with the SHA-256 recorded in the
   run. Artifacts expire after the repository's retention period (90 days); after that, build again.

The run stops if the pinned commit is not the commit of that tag. It has two jobs. `build` compiles on `alpine:3.24`
with `git`, `apk`, `rustup` and `npm` (to install the pnpm version upstream pins), with read-only permissions and no
token or secret, since building the dashboard runs the code of its npm packages there. `publish`, the only job that can
write, runs no npm or cargo code: it computes `SHA256SUMS` and makes the release with the `gh` CLI. The only actions are
GitHub's `upload-artifact` and `download-artifact`, pinned to a commit, which carry the files from one job to the other.

## Licenses

The files of this repository are MIT ([LICENSE](LICENSE)). Rustrak is AGPL-3.0-only; the binary and the dashboard are builds of
its unmodified source, which every release names.
