# Contributing

How this repository is laid out, how to regenerate and test the overlay, and how releases
are cut. What the module does and which OpenSSL versions it supports is in
[README.md](README.md).

## Repository layout

| Directory    | Contents                                                                                            |
| ------------ | --------------------------------------------------------------------------------------------------- |
| `generator/` | `//generator:generate` and its inputs (`extract_srcs.pl`, `configdata.pm.in`, `buildinf.h.in`).     |
| `overlay/`   | The BCR overlay in its shipped layout. `MODULE.bazel` is a template; the rest is copied as is.      |
| `pregen/`    | Root of the pre-generated archive attached to GitHub releases.                                      |
| `versions/`  | Per-OpenSSL-version overrides of the above; see [versions/README.md](versions/README.md).           |

`overlay/`, `pregen/` and `versions/` are in `.bazelignore`: their `BUILD.bazel` files are
templates, not packages of this repository.

## Regenerating the Overlay

Requires Bazel 7+, a C compiler, and optionally `nasm` for MASM perlasm.

```bash
bazel run //:generate -- \
  --openssl_source_dir /path/to/openssl \
  --output_dir /path/to/output
```

Standalone (needs system Python 3.10+, Perl 5, buildifier):

```bash
python3 generator/generate_constants.py \
  --openssl_source_dir /path/to/openssl \
  --output_dir /path/to/output
```

To also produce the BCR module files, pass `--bcr_dir`, `--source_archive` and a
`--tag` that starts with the version in the source tree's `VERSION.dat`:

```bash
bazel run //:generate -- \
  --openssl_source_dir /path/to/openssl-4.0.1 \
  --output_dir /path/to/overlay \
  --pregen_dir /path/to/pregen \
  --bcr_dir /path/to/bazel-central-registry \
  --tag 4.0.1.bcr.0 \
  --source_archive /path/to/openssl-4.0.1.tar.gz
```

## Testing

Write the overlay directly into the OpenSSL source tree, then build:

```bash
bazel run //:generate -- \
  --openssl_source_dir /path/to/openssl \
  --output_dir /path/to/openssl

cd /path/to/openssl
bazel test //test_bazel_build/...
bazel build //... --@openssl//:use-pregenerated=False   # test Perl path
bazel build //... --@openssl//:use-no-asm-fallback=True  # test no-asm path
```

A build only exercises the current platform's `select()` branches. To check
that the source files named by every branch exist in this OpenSSL version,
run `.github/scripts/check_source_files.sh` from a workspace that depends on
the module; CI does this on every pull request.

## Releasing

A release is a tag `<OPENSSL_VERSION>.bcr.<N>`, e.g. `4.0.1.bcr.3`: upstream OpenSSL 4.0.1,
revision 3 of this overlay for it (revisions start at 0).
[`release.yaml`](.github/workflows/release.yaml) runs the same pipeline however it starts:

- **Manually (recommended):** Actions -> Release -> Run workflow. Pick the branch (normally
  `main`) and enter the release, e.g. `4.0.1.bcr.3`, or just `4.0.1` for the next unused
  revision. Several releases can be cut in one run, comma separated, e.g. `3.5.4,4.0.1`:
  each gets its own tag and GitHub release, and the registry gets a single pull request
  titled `openssl@3.5.4.bcr.0, openssl@4.0.1.bcr.0`, so the registry changes never conflict
  with each other. The tags are created at the end, only after every job has passed.
- **Every version in the registry:** check `bcr_versions` instead of typing the list. The
  workflow reads `modules/openssl/metadata.json` from `main` of the Bazel Central Registry
  and cuts the next revision of every OpenSSL version found there (`4.0.3.bcr.2` gives
  `4.0.3.bcr.3`), skipping any revision this repository already has a tag for. Releases
  typed in the field are cut as well, and win for their OpenSSL version, so a new version
  can go out in the same run. A manual run with an empty field and the box unchecked fails.
- **By tag:** push the tag. To re-run an existing tag, enter it in the release field.

The pipeline:

1. Download `openssl-<version>.tar.gz` and run the generator, which refuses a tag that does
   not match `VERSION.dat`.
2. Package the pre-generated archive and register the module in a scratch copy of the Bazel
   Central Registry, once with the GitHub release URL and once with a local `file://` copy
   for testing.
3. Build and test `@openssl//...` from the local copy on Linux x86_64 and arm64, macOS and
   Windows, with Bazel 7, 8 and 9, in both modes, with `--incompatible_auto_exec_groups`.
   This is the pull request matrix.
4. Assemble the registry change (every module version plus their `metadata.json` entries,
   in one commit) and run the registry's `bcr_validation.py` on it.
5. Create each tag if needed, upload `bazel-openssl-cc-<tag>.tar.gz` as a release asset, and
   open one pull request to publish the modules on the Bazel Central Registry, from the
   branch `openssl-release-<run number>` of the fork.

Steps 1 to 3 run per version, in parallel; steps 4 and 5 run once, and only after every
version has passed. If anything fails, nothing is published and no tag is created: re-run
the failed jobs (same run, same registry branch), or fix `main` and release again, leaving
out a version that needs more work. Tags are never reused. Creating the tags needs
`contents: write`; if a tag protection rule blocks `GITHUB_TOKEN`, push the tag by hand
and re-run on it.

**Nightly.** [`nightly.yaml`](.github/workflows/nightly.yaml) runs steps 1 to 4 every night
against a snapshot of the current upstream `master` commit. A red nightly means the next
OpenSSL release will need overlay changes.

**Supported versions.** Before releasing a version this repository has not built, add it to
[`.github/openssl-versions.json`](.github/openssl-versions.json) and open a pull request;
that runs the pipeline without publishing and surfaces any version-specific breakage (see
[versions/README.md](versions/README.md)). Keep every version you still release in that
list.
