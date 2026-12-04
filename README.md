# vector-fbsd

Unofficial FreeBSD builds of [Vector](https://github.com/vectordotdev/vector) (`x86_64-unknown-freebsd`).

Upstream Vector does not currently compile on FreeBSD. This repo carries a small patch set and a GitHub Actions workflow that applies it to an upstream Vector tag, builds inside a real FreeBSD VM, and publishes the binary as a GitHub release.

## Repository layout

```
.github/workflows/build.yaml        # build + release workflow (manual trigger)
patches/0001-freebsd-build-support.patch
```

## Building a release

The workflow is triggered manually (`workflow_dispatch`).

1. Go to **Actions → Build Vector for FreeBSD → Run workflow**.
2. Fill in the inputs:
   - `vector_ref` (required): upstream Vector tag or commit, e.g. `v0.52.0`.
   - `freebsd_release` (default `15.0`): FreeBSD release for the build VM.
3. When the run finishes, the tarball `vector-<vector_ref>-x86_64-unknown-freebsd.tar.gz` is:
   - uploaded as the `vector-freebsd` workflow artifact, and
   - published as a GitHub release tagged `<vector_ref>-freebsd`.

### What the workflow does

1. Checks out this repo and `vectordotdev/vector` at `vector_ref`.
2. Applies every `patches/*.patch` with `git apply --3way`.
3. Boots a FreeBSD VM ([`vmactions/freebsd-vm`](https://github.com/vmactions/freebsd-vm), 14 GB RAM) and installs build dependencies (`curl git cmake gmake perl5 protobuf pkgconf llvm`) and Rust via rustup.
4. Runs `cargo build --release --no-default-features --features target-base`, using thin LTO and 16 codegen units to keep memory use manageable.
5. Smoke-tests with `vector --version` and packages the binary.

The job has a 6-hour timeout; a full build is slow.

## The patch

`patches/0001-freebsd-build-support.patch` makes the following changes to Vector:

- **`Cargo.toml`**: makes the `heim` dependency (a fork used for disk info) conditional on Linux, macOS and Windows, since it fails to compile elsewhere. Adds a `target-x86_64-unknown-freebsd` feature set (`target-base`).
- **`src/config/validation.rs`**: moves the buffer-capacity mountpoint lookup into `mountpoint_capacities()`. It uses `heim` on supported platforms and falls back to `sysinfo` on others, including FreeBSD.
- **`src/internal_events/mod.rs`, `src/sources/mod.rs`**: gates the `host_metrics` source and its internal events to Linux, macOS and Windows.

### Limitations

- The `host_metrics` source is not available in FreeBSD builds.
- The feature set is `target-base` only. Optional features such as jemalloc and vendored libraries are not enabled.
- Only `x86_64` is built.

## Using the binary

```sh
tar -xzf vector-<version>-x86_64-unknown-freebsd.tar.gz
./vector --version
```

## Updating the patches

If a new Vector release breaks the patch, check out Vector at that tag, make the changes by hand, and regenerate the patch:

```sh
git diff > ../vector-fbsd/patches/0001-freebsd-build-support.patch
```

Any `*.patch` files in `patches/` are applied in lexical order.

## License

Vector is licensed under the MPL-2.0 by its authors. This repo only contains patches and build automation for it.
