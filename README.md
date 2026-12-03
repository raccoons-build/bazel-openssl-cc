# bazel-openssl-cc

[![Build & Test](https://github.com/raccoons-build/bazel-openssl-cc/actions/workflows/pr.yaml/badge.svg)](https://github.com/raccoons-build/bazel-openssl-cc/actions/workflows/pr.yaml)

Generates a bzlmod overlay to compile OpenSSL with `cc_library` targets. Based on
[`dbx_build_tools`](https://github.com/dropbox/dbx_build_tools/blob/master/thirdparty/openssl/BUILD.openssl.tail).

## Supported versions

The focus of this repository is OpenSSL's **long-term support** releases: the LTS line
(currently 3.5, supported upstream until April 2030) is what gets released here first and
kept green. The current non-LTS release line is supported as well, and any 3.0 or later
release can be generated.

| Line     | Upstream status                | Here                                                  |
| -------- | ------------------------------ | ----------------------------------------------------- |
| 3.5 LTS  | Supported until 2030-04        | Primary target; in the pull request matrix.           |
| 4.0      | Current release, 1-year support | In the pull request matrix.                            |
| 3.0 LTS  | End of life 2026-09-07         | Still builds (verified with 3.0.22); not in the matrix. |
| `master` | Development                    | Built nightly to catch upcoming changes early.         |

The generator takes an OpenSSL source tree and reads its version from `VERSION.dat`.
Everything that varies between releases comes from OpenSSL's own `configdata.pm`: source
lists, defines, the `util/dofile.pl` templates, and which generated headers differ per
platform (found by rendering each template for every platform and comparing). A version
that needs different overlay logic gets a `versions/` override, not a branch.

Pull requests build and test every version in
[`.github/openssl-versions.json`](.github/openssl-versions.json); a nightly job does the
same against upstream `master`. Releases are tags of the form `<OPENSSL_VERSION>.bcr.<N>`;
see [Releasing](CONTRIBUTING.md#releasing).

## Architecture

`generator/generate_constants.py` runs OpenSSL's `Configure` for 15 target platforms plus a
no-asm fallback, extracts source lists and defines, and pre-generates headers, sources and
perlasm assembly. It outputs an overlay for the OpenSSL source tree and a separate
pre-generated archive.

The module builds from the upstream source archive and the overlay alone: with
`--@openssl//:use-pregenerated=False` all code generation runs OpenSSL's own Perl scripts
at build time and nothing is fetched from this repository. The pre-generated archive only
removes Perl from the default build.

At build time, `select()` routes between three modes:

| Mode                        | When                                          | What happens                                                                                         |
| --------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Pre-generated** (default) | Known platform, `use-pregenerated=True`       | `pregen_files` symlinks static files to canonical output paths. Zero Perl.                           |
| **Perl fallback**           | Unknown platform, or `use-pregenerated=False` | `openssl_perl_genrule` + `openssl_perlasm` run Perl via `rules_perl`.                                |
| **No-asm**                  | `use-no-asm-fallback=True`                    | Portable C only. No assembly, no Perl.                                                               |

Platforms are identified by OS and CPU, plus the compiler on Windows. glibc is
assumed on Linux; libc constraints could come from
[platforms_contrib](https://github.com/bazel-contrib/platforms_contrib/) in the future.
On Windows x64 the pre-generated assembly is MASM, except for the `mingw-gcc` and
`clang` values of `@rules_cc//cc/compiler` (MinGW; not `clang-cl`), which get GNU
syntax (`mingw64`).

Both pregen and Perl paths produce outputs at identical canonical paths (e.g.
`include/openssl/bio.h`), so downstream targets need no mode-specific include paths.

The perlasm scripts pick instruction-set paths by probing `$CC`. The Perl path probes the
configured `cc_toolchain` compiler. The pre-generated path answers the probes with pinned
values (GNU as 2.38 for `elf`/`linux64`/`mingw64`, clang 15 for `macosx`/`ios64`; see
`_PERLASM_PROBE_PROFILES`), so the shipped assembly does not depend on where it was
generated. Those versions are its minimum assembler requirement; older toolchains should
use `use-pregenerated=False`.

## Build Flags

```
--@openssl//:use-pregenerated=False    # Force Perl genrule path
--@openssl//:use-no-asm-fallback=True  # Force portable C, no assembly
```

## Contributing

Working on the generator, testing a change and cutting releases are covered in
[CONTRIBUTING.md](CONTRIBUTING.md).
