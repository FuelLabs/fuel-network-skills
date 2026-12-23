# Toolchain and packages

Verified against Sway `v0.73.1` (commit `0801354`, sources and the released
`forc` binary), Fuelup `v0.29.0` (commit `8832c98`), and the live channels on
2026-12-23. Run the version resolver before choosing a current baseline.

- [Select and inspect tooling](#select-and-inspect-tooling)
- [Create packages and workspaces](#create-packages-and-workspaces)
- [Maintain manifests](#maintain-manifests)
- [Change dependencies deliberately](#change-dependencies-deliberately)
- [Build and inspect](#build-and-inspect)
- [Build from source](#build-from-source)

## Select and inspect tooling

Fuelup mechanics below verified against the `FuelLabs/fuelup` sources at
`v0.29.0` (commit `8832c98`, 2026-12-18). Install Fuelup only with user
authorization and according to local supply-chain policy:

```sh
curl -fsSL https://install.fuel.network/ | sh
```

The installer needs `git` and `curl`, places `fuelup` in `~/.fuelup/bin`,
and offers to modify `PATH` — pass `--no-modify-path` to skip, then export
the path yourself. `FUELUP_DIR` moves only where the installer script puts
the binary: `fuelup` itself always keeps its toolchains in `~/.fuelup`, so
leave the variable unset. It warns when
cargo-installed `forc*` binaries in `~/.cargo/bin` would shadow the fuelup
proxies; remove those to avoid split-version confusion.

Then select a toolchain and inspect it:

```sh
fuelup toolchain install mainnet
fuelup default mainnet
fuelup show
forc --version
fuel-core --version
forc plugins
```

Use `testnet` when that is the target. Treat `latest` as an alias whose live
meaning must be resolved. Treat `nightly` as experimental.

Everyday fuelup surface: `fuelup component add <name>[@<version>]` /
`remove` / `list` (pin or trim components inside a toolchain),
`fuelup toolchain new <name>` (custom toolchain), `toolchain uninstall`,
`toolchain export`, `fuelup check` (compare installed versions against the
channel), `fuelup update` (update installed channel toolchains),
`fuelup self update` / `self uninstall`, `fuelup completions`.

Channels distribute, per `components.toml`: core `forc` with `forc-doc`,
`forc-fmt`, `forc-lsp`, `forc-debug`, `forc-migrate`, `forc-tx` (Sway repo);
the independently released `forc-crypto`,
`forc-client` (deploy/run/submit), `forc-node`, `forc-wallet`
(`FuelLabs/forc` repo, tags `<crate>-<version>`); and `fuel-core` plus
`fuel-core-keygen`. So the network-facing plugin families install through
the same channel or `fuelup component add` — but their versions move
independently of the Sway tag; check each command's `--help`. Fuelup
`v0.29.0` is the first release that installs `forc-client` and `forc-node`
from the channels (`0.28.1` and `0.27.4` skipped them silently), and it has
no `forc-publish` component. A channel is the file
`channel-fuel-<name>.toml` on the `gh-pages` branch of `FuelLabs/fuelup`. On
2026-12-23 `mainnet`, `latest` (the same file as `mainnet`) and `testnet`
all held forc `0.73.1`, forc-client `0.71.7`, forc-crypto `0.71.2`,
forc-node `0.71.4`, forc-wallet `0.16.4` and fuel-core `0.48.2`.

A project-root `fuel-toolchain.toml` overrides the default toolchain for
every `forc` command run under it, and the fuelup proxy **auto-installs the
declared toolchain and pinned components on the first `forc` invocation** if
missing. That is a network-and-install side effect of merely building —
relevant when authorization or air-gapping matters.

## Create packages and workspaces

Use the installed CLI to generate current scaffolding:

```sh
forc new my_contract --contract
forc new my_script --script
forc new my_predicate --predicate
forc new my_library --library
forc new my_workspace --workspace
forc init --path . --contract
```

A workspace root normally has:

```toml
[workspace]
members = ["contracts/core", "scripts/periphery", "libraries/interfaces"]
```

Run package operations from the workspace root so members share the root
`Forc.lock`, unless deliberately targeting one package.

## Maintain manifests

Use `[dependencies]` for source/library dependencies. Use
`[contract-dependencies]` when the build needs another contract's deterministic
`CONTRACT_ID`; it does not import that contract's source namespace.

```toml
[project]
authors = ["team"]
entry = "main.sw"
license = "Apache-2.0"
name = "example"
forc-version = "<minimum-tested-forc-version>"

[dependencies]
interfaces = { path = "../interfaces" }
src20 = { git = "https://github.com/FuelLabs/sway-standards", tag = "v0.11.0" }
audited_lib = { git = "https://github.com/org/repo", rev = "<commit>" }

[contract-dependencies]
target = { path = "../target", salt = "<32-byte-salt>" }
```

Treat `forc-version` as a minimum, not a full environment lock: forc checks
it for the project and for every dependency and fails with a clear message
when it is older than required. Keep `implicit-std = true` unless there is a
reviewed no-std requirement. Pin Git dependencies by immutable revision or
controlled release tag. Record contract dependency salts because they affect
IDs.

Since Sway `v0.73.0` the implicit `std` is a Git dependency on
`https://github.com/fuellabs/sway` at the tag `v<forc version>` (a nightly
forc pins the commit of its build), so the first build with a forc version
needs access to GitHub. forc `0.68.7` to `0.72.1` read `std` from the
forc.pub registry instead. `FORC_IMPLICIT_STD_GIT` selects another
repository, for example a mirror, and `FORC_IMPLICIT_STD_PATH` a local
`sway-lib-std`.

### Complete manifest surface

Verified against `forc-pkg/src/manifest/` at Sway `v0.73.1`. All keys are
kebab-case. Package `Forc.toml` sections and fields:

- `[project]` — required: `name`, `license`. Optional: `authors`, `version`,
  `description`, `organization`, `homepage`, `repository`, `documentation`,
  `categories`, `keywords`, `entry` (default `main.sw`), `implicit-std`,
  `forc-version`, `experimental` (map of feature name to bool), `metadata`
  (free-form table), `force-dbg-in-release`.
- `[dependencies]` — a detail table with `path`, or `git` plus one of
  `branch`/`tag`/`rev` (none means the default branch), `package` (rename),
  `ipfs`. The registry forms `pkg = "<version>"` and `version` with
  `namespace` still parse; they name one exact version that the read-only
  forc.pub registry already has.
- `[contract-dependencies]` — same source keys plus required `salt`
  (32-byte hex).
- `[patch.<source>]` — map of dependency name to replacement source; also
  valid in a workspace root manifest. It applies only to dependencies
  declared in the manifest (or workspace) that holds it, not to transitive
  ones. Since `v0.73.0` a patch of the implicit `std` uses the key
  `[patch.'https://github.com/fuellabs/sway']`, spelled exactly so, in lower
  case; `[patch.'forc.pub']` no longer reaches it.
- `[network]` — `url` for network-facing tooling.
- `[build-profile.<name>]` — `debug` and `release` exist implicitly
  (`opt-level` 0/1). Fields mirror compiler flags: `print-ast`, `print-ir`,
  `print-asm`, `print-bytecode`, `print-bytecode-spans`,
  `print-dca-graph`, `print-dca-graph-url-format`, `terse`, `time-phases`,
  `profile`, `metrics-outfile`, `include-tests`, `error-on-warnings`,
  `reverse-results`, `optimization-level`, `backtrace`, `dump`. Sway
  `v0.72.0` removed `verify-ir` (the IR is now always verified); forc
  `0.73.1` only warns about it as an unused key. A profile table written in
  the manifest must contain `dump` (`dump = {}` is enough), or forc `0.73.1`
  rejects the manifest with ``missing field `dump` ``.
- `[proxy]` — `enabled: bool` and optional `address`. When enabled, a
  compatible `forc deploy` plugin deploys/updates an SRC-14 proxy pointing at
  the new contract; the manifest only declares intent.
- Workspace root manifest: `[workspace]` with `members` and optional
  `metadata`, plus optional `[patch.<source>]`. No `[project]`.

## Change dependencies deliberately

```sh
forc add src20 --git https://github.com/FuelLabs/sway-standards --tag v0.11.0
forc add ownership --git https://github.com/FuelLabs/sway-libs --tag v0.28.0
forc add package --git https://github.com/org/repo --rev <commit>
forc add local_name --path ../local_name
forc add target --contract-dep --path ../target --salt <32-byte-salt>
forc remove package
forc update --check
forc update -d package
```

Add `--dry-run` to `forc add` or `forc remove` to see the change first.
Review both `Forc.toml` and `Forc.lock`. Do not run `forc update` in a
reproducible build job. Use `--locked` so resolution drift fails rather than
rewriting the lock.

A library is released as a Git tag of its repository and imported as a `git`
dependency on that tag. sway-standards `v0.11.0` and sway-libs `v0.28.0`
(both 2026-12-22) are such tags; every package in them declares
`forc-version = "0.73.1"`. The two tags name each other (`src17` uses
`merkle` from sway-libs `v0.28.0`, and the libs use the standards from
`v0.11.0`), so a project that uses both takes exactly this pair.

Forc does no version resolution. A Git dependency is identified by the text
of its URL plus its reference (`branch`, `tag`, `rev` or the default
branch), so two different references to one repository put two copies of a
package into one build, with no warning. Take every package of one
repository from one tag, written with one spelling of the URL. Since
`v0.73.0`, packages of one Git repository that depend on each other by
`path` are built as one copy when they are reached through the same URL and
reference.

The forc.pub registry is read-only since 2026-12: it accepts no new packages
or versions, and Sway `v0.73.0` removed `forc publish`. Versions that it
already has still resolve as exact versions (`forc add package@<version>`,
`package = "<version>"`), which matters for reproducing an older project,
not for a new dependency: sway-libs and sway-standards publish their
releases as Git tags only.

`--locked` is not a no-network promise. The first build with forc `0.73.x`
rewrites `Forc.lock` (the `std` entry becomes
`git+https://github.com/fuellabs/sway?tag=v0.73.1#<commit>`), so update the
lock deliberately before a `--locked` build. Traced with forc `0.73.1` and a
warm `~/.forc` cache: a locked project with only Git dependencies opened no
network connection, while a cached locked registry dependency still made
forc read the remote registry index, even under `--offline` (as in
`v0.71.2`). Test hermetic builds in a network-denied environment; use a
reviewed local/path vendoring strategy when true air-gapping is required.

## Build and inspect

Run the standard verification ladder (see
[testing-and-debugging.md](testing-and-debugging.md)). Use `forc fmt` without
`--check` only when formatting mutation is intended. Archive the release
artifacts that feed bindings or deployment: clean generated output, produce
them in one build and fail when a production ABI is missing. Treat Rust/npm
packages, bindings, generated names/exports, deployment records and addresses
as one compatibility surface; dry-run the exact package deployment consumes.
Compare artifacts across a change with `scripts/diff_fuel_artifacts.py`.

For deeper inspection:

```sh
forc build --release --locked --ir initial final --asm final --bytecode
forc build --release --locked --metrics-outfile build-metrics.json
forc parse-bytecode out/release/<package>.bin
forc contract-id --release
forc predicate-root --release
forc doc
```

## Build from source

Build a named release with its lockfile and tested Rust version:

```sh
git clone --branch <sway-tag> --depth 1 https://github.com/FuelLabs/sway.git
cd sway
cargo build --release --locked -p forc
```

Sway `v0.73.1` commits a `rust-toolchain.toml` that pins Rust `1.95.0`, so
rustup selects that compiler for every `cargo` run in the checkout. Its
lockfile holds `fuel-core-*` `0.48.2`, `fuel-vm`/`fuel-tx` `0.66.4` and
`fuels` `0.77.0`; a build without `--locked` resolves `fuel-core` `0.48.5`,
which requires Rust 1.95. Older tags differ: Sway `v0.71.2` CI pinned Rust
`1.93.0` through its workflow environment (that release commits no
`rust-toolchain` file or `rust-version` field), and its locked Fuel Core
dependencies required that compiler. Do not “fix” a release build by
updating its lockfile. Use the tag's CI/toolchain evidence, then run the
release's own tests.

Prefer the release binaries when no source build is needed: the GitHub
release `v0.73.1` has `forc-binaries-{linux,darwin}_{amd64,arm64}.tar.gz`
with `forc`, `forc-debug`, `forc-doc`, `forc-fmt`, `forc-lsp`,
`forc-migrate` and `forc-tx`. Skip `v0.73.0`: it was only half published
(11 of 21 crates, no binaries).

`forc publish` and the `forc-publish` plugin exist only up to Sway `v0.72.1`.
Sway `v0.73.0` removed them (FuelLabs/sway#7765): the forc.pub
registry no longer accepts packages, and a package is released as a Git tag of
its repository (see
[Change dependencies deliberately](#change-dependencies-deliberately)).

Release packages or install/update tooling only with explicit authorization.
Before a release, inspect the exact package contents, license, version,
secrets and local paths.
