# mirror-herdrdev

OCX mirror for [herdr](https://github.com/herdrdev/herdr), a terminal workspace
manager for AI coding agents, its [desktop app](https://github.com/herdrdev/herdr-app)
and [herdr-core](https://github.com/herdrdev/herdr-core), the terminal core behind
them.
One repository, one spec directory per package.

| Package | Spec | Publishes to | Announced as | Upstream SPDX |
|---|---|---|---|---|
| [herdr](https://github.com/herdrdev/herdr) | [`herdr/mirror.yml`](herdr/mirror.yml) | `ghcr.io/ocx-contrib/herdrdev/herdr` | [`ocx.sh/herdrdev/herdr`](https://index.ocx.sh/herdrdev/herdr) | `Apache-2.0` |
| [herdr-app](https://github.com/herdrdev/herdr-app) | [`herdr-app/mirror.yml`](herdr-app/mirror.yml) | `ghcr.io/ocx-contrib/herdrdev/herdr-app` | `ocx.sh/herdrdev/herdr-app` (announced once published) | `Apache-2.0` |
| [herdr-core](https://github.com/herdrdev/herdr-core) | [`herdr-core/mirror.yml`](herdr-core/mirror.yml) | `ghcr.io/ocx-contrib/herdrdev/herdr-core` | `ocx.sh/herdrdev/herdr-core` (announced once published) | `Apache-2.0` |

Each upstream release is discovered, re-bundled, smoke-tested per
`(version, platform)` and only then pushed with cascade tags, after which the
result is announced into the OCX index.

`herdrdev` is the project's own brand organisation — it holds the repository,
the site `herdr.dev` and `@herdrdev` — so the namespace is the org, not the
tool. The `herdr` GitHub handle belongs to an unrelated personal account, so
there is no vendor handle to prefer over it.

## Layout

```
mirror-base.yml         repo-wide policy the spec inherits via `extends:`
herdr/
├── mirror.yml          the spec — never at the repo root
├── metadata.json       bundle interface
├── CATALOG.md          → ocx package describe
├── logo.svg / logo.png describe assets, 512px PNG
└── tests/smoke.star    Starlark smoke test
herdr-app/              same shape, plus scripts/generate.py (url_index source)
herdr-core/             same shape as herdr-app
```

`LICENSE` and `NOTICE.md` are shared at the root. The logo is **not** — it sits
beside the spec, because a repo-root `logo.*` sits in no workflow's `paths:`
filter, so replacing it would publish nothing until some unrelated edit
happened to fire.

⚠️ `extends:` is a **shallow** merge of top-level keys. A spec that restates
`platforms:` to change one runner drops every `containers:` entry with it, and
nothing reds — the legs simply stop existing, and every `os.features` claim
goes back to being asserted rather than verified. `herdr/mirror.yml` does not
restate `platforms:` at all; the measured matrix lives in `mirror-base.yml`.
`herdr-app/mirror.yml` **does** restate it — in full, and says so — because the
base matrix is written for the static `herdr` binary (bare keys + alpine) and
`herdr-app` is a dynamically linked glibc GUI binary. It restates `verify:` for
the same reason (`url_index_digest: require` instead of the base's
`github_asset_digest`).

## Platforms

Upstream ships five assets per release: a raw executable for
`linux/{x86_64,aarch64}` and `macos/{x86_64,aarch64}`, plus one
`herdr-windows-x86_64.zip`. All five are declared. `windows/arm64` is **not** —
upstream publishes no ARM64 Windows build, and a declared platform matching
zero assets is silently skipped rather than reported.

Both Linux binaries are **fully static** (`file` → "static-pie linked" /
"statically linked", `readelf -l | grep -c INTERP` → 0, `readelf -d | grep -c
NEEDED` → 0, no `GLIBC_*` symbol versions), measured at both ends of the
declared range. So both Linux keys are **bare** — no `+libc.*` suffix — and the
container matrix is ubuntu + alpine + fedora on each arch. The **alpine leg is
what makes the universal claim evidence** rather than an assertion.

The Windows zip has no wrapper directory: `herdr.exe`, `conpty/` and
`THIRD-PARTY-NOTICES/` sit at the archive root, so it unpacks with
`strip_components: 0` and `conpty/` stays a sibling of the executable, where
herdr looks for it. That platform carries `min_version: "0.8.2"` — v0.8.0
shipped no Windows asset.

### `herdr-app`

Upstream publishes **no GitHub Releases** for `herdr-app`, only git tags. Its
binaries live on `releases.herdr.dev`, and every version carries an immutable
`app/<version>/manifest.json` naming each target's URL and sha256.
`herdr-app/scripts/generate.py` lists the git tags, reads each manifest and emits
a `url_index` document; every digest is verified (`url_index_digest: require`).

The Linux binaries are dynamically linked against glibc 2.35 and the X11 client
libraries, so the keys are `linux/{amd64,arm64}+libc.glibc`, tested on ubuntu and
fedora only (no alpine), each leg provisioned through `containers[].setup`.
`versions.min` is `0.1.6`, the first version with the stable four-target set.
darwin/arm64 and windows/amd64 are written but commented out in the spec, to be
enabled one pass at a time after Linux is green. `darwin/amd64` is not declared:
upstream stopped shipping a macOS x86_64 build after 0.1.5.

### `herdr-core`

Same source shape as `herdr-app`: no GitHub Releases, only git tags, with a
per-version `core/<version>/manifest.json` on `releases.herdr.dev`;
`herdr-core/scripts/generate.py` is the `herdr-app` generator pointed at the
core's repo and URL prefix. Five assets per version from `0.1.10` (the first
tag), all declared. The Linux binaries are fully static (checked at `0.1.10` and
`0.1.21`, both arches), so the keys are bare and the matrix is ubuntu + alpine +
fedora.

`herdr-core/mirror.yml` **restates `platforms:` in full** rather than inheriting
the base: the base pins `windows/amd64` to `min_version: "0.8.2"` for the
`herdr` package, which would exclude every `0.1.x` herdr-core version from
Windows. The executable is `herdr-core` — upstream's installer adds an `hc`
link, this package does not. Its smoke test drives `exec` and `file
write|read|edit` through a private core (`HC_SESSION`, scratch state, and on
Unix a short `HC_SOCKET` because scratch paths overflow the 107-byte socket
limit) and stops that core before asserting.

### Self-update is pinned off

Both `herdr-app` and `herdr-core` replace themselves in place from
`releases.herdr.dev` — the app on its own (hourly check, swap on quit, then
`hc update`), the core on `herdr-core update`. Inside OCX that rewrites a
content-addressed layer behind a digest pin, so each package's
`metadata*.json` switches it off.

`herdr-app` sets `HERDR_APP_NO_UPDATE=1`, upstream's switch for package
managers ([herdrdev/herdr-app#207](https://github.com/herdrdev/herdr-app/issues/207)).
The app reads it from 0.1.21 on: no check, no download, no swap, and no
`hc update` started by the app. Versions 0.1.6 to 0.1.20 ignore that variable
and were published with the `HERDR_RELEASES_URL` pin described below. Never
run `patch-herdr-app` with a `min_version` below 0.1.21: it would replace
their metadata and switch their updater back on.

`herdr-core` has no such switch, so its metadata sets `HERDR_RELEASES_URL` to
an unresolvable `.invalid` host: every release lookup fails and nothing is
staged. Its smoke test asserts `herdr-core update` fails against that host,
with the variable arriving from the composed package env.
`herdr-core update --from <file>` is not covered, and neither is an executable
started outside the OCX environment. `herdr` only notifies; `herdr update` is
an explicit command.

## Editing

Change the **spec**, never the generated workflow YAML. `verify-generated.yml`
fails CI with exit 65 on any hand-edit.

```bash
direnv allow                                    # once, to activate the toolchain
ocx-mirror package validate herdr/mirror.yml
ocx-mirror package validate herdr-app/mirror.yml
ocx-mirror package validate herdr-core/mirror.yml
ocx-mirror package pipeline generate ci --spec herdr/mirror.yml --spec herdr-app/mirror.yml --spec herdr-core/mirror.yml
ocx-mirror package pipeline generate ci --check --spec herdr/mirror.yml --spec herdr-app/mirror.yml --spec herdr-core/mirror.yml
```

`--spec` **appends** rather than replaces, so a command naming a subset
silently stops rendering the rest. Name every spec in the repository.

Before pushing a `smoke.star` edit, run it locally against a real native
bundle — a Starlark dialect error otherwise costs a full macOS/Windows matrix
round trip to find:

```bash
ocx-mirror package pipeline prepare --spec /tmp/native.yml --version 0.9.0 --work-dir /tmp/nb
cp /tmp/nb/0.9.0/linux_amd64/{metadata.json,bundle-metadata.json}
ocx package test --platform linux/amd64 \
  --identifier ghcr.io/ocx-contrib/herdrdev/herdr:0.9.0 \
  /tmp/nb/0.9.0/linux_amd64/bundle.tar.xz --script herdr/tests/smoke.star
```

Mirror repos take no PRs — commit and push straight to `main`.
