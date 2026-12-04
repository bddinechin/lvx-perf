# Where each suite comes from

Every benchmark suite in `lvx-perf` is a submodule pointing at a repository
under `github.com/bddinechin/`. None of them is written from scratch: each
starts from an upstream benchmark, and the way it was brought in falls into one
of three models. The model decides how upstream is kept, how the LVX changes
are separated from it, and what you would do to take a newer upstream.

| Suite | Model | Upstream | Base | LVX branch |
|---|---|---|---|---|
| `lvx-polybench` | tarball import | PolyBench/C 4.2.1-beta, SourceForge | `ec89404` (pristine import) | `main` |
| `lvx-mibench` | tarball import | MiBench, U. Michigan | `8bddcfd` (pristine import) | `main` |
| `lvx-ssw` | git fork | `mengyao/complete-striped-smith-waterman-library` | `a66636b` (upstream `master`) | `lvx-ssw` |
| `lvx-tsvc2` | git fork | `UoB-HPC/TSVC_2` | `911fc63` (upstream `main`) | `lvx-tsvc2` |
| `lvx-turbopfor` | git fork | `powturbo/TurboPFor-Integer-Compression` | `1f646d9` (upstream `master`) | `lvx-turbopfor` |
| `lvx-rodinia` | git fork | `ivanradanov/rodinia` | `55ba933c` (upstream `main`) | `lvx-rodinia` |
| `lvx-kernels` | selective translation | `sergisiso/autovec-benchmark`, `src/microkernels/` | translated from `46e029a`; no upstream history | `main` |

The branch column is the one `.gitmodules` names, and the one
`sync-from-work.sh` keeps each suite on.

What the three models share is one rule: **upstream's code and the LVX changes
to it are never mixed in one commit.** A port is a reviewable diff against
upstream, so `git log` (or `git log BASE..`) in a suite is the complete list of
what running it on LVX required. That is the same reason `lvx-binutils` and
`lvx-gcc` are forks with upstream as their base.

## Model 1 — tarball import: `lvx-polybench`, `lvx-mibench`

Used when upstream publishes release tarballs rather than a git repository
worth forking.

1. Download the tarballs, and record their SHA-256 in `ORIGIN-checksums.txt`.
2. Unpack them exactly as shipped and commit the tree **unmodified** as the
   repository's first commit.
3. Write `ORIGIN.md`: where, when, which files, and what they contain.
4. Every LVX change — instrumentation, harness, reference outputs — is a later
   commit.

The repository has a single `main` branch; the first commit *is* upstream. To
check the import, download the same files and compare against
`ORIGIN-checksums.txt`.

### `lvx-polybench`

- **Source:** <https://sourceforge.net/projects/polybench/>,
  `polybench-c-4.2.1-beta.tar.gz`, downloaded 2026-10-09.
- **Pristine commit:** `ec89404` "Pristine import of PolyBench/C 4.2.1-beta".
- **Record:** `lvx-polybench/ORIGIN.md`, `lvx-polybench/ORIGIN-checksums.txt`.
- **What the port changed:** `git log --follow utilities/polybench.c` lists
  every change porting PolyBench to LVX required; `harness/` is project-authored.
- **Licence:** upstream's `LICENSE.txt`, the Ohio State University Software
  Distribution License.

### `lvx-mibench`

- **Source:** <https://vhosts.eecs.umich.edu/mibench/source.html>, six group
  tarballs (`automotive`, `consumer`, `network`, `office`, `security`,
  `telecomm`), downloaded 2026-10-09.
- **Pristine commit:** `8bddcfd` "Import MiBench 2026-10-09 from
  vhosts.eecs.umich.edu/mibench, unmodified".
- **Record:** `lvx-mibench/ORIGIN.md`, `lvx-mibench/ORIGIN-checksums.txt`.
- **Size:** 180 MB, most of it input data (`large.tif`, `large.pcm`, the sphinx
  model). The data is part of the benchmark, so it is committed rather than
  fetched.
- **Licence:** none for the suite as a whole; each program carries its own in
  its directory, imported untouched.

### Taking a newer upstream release

Commit the new tarball's unpacked tree over the old one as a single commit
(again unmodified, and update `ORIGIN.md` and `ORIGIN-checksums.txt` in that
commit), then rebase or re-apply the LVX commits on top. The pristine-import
commits stay identifiable by their subject line.

## Model 2 — git fork: `lvx-ssw`, `lvx-tsvc2`, `lvx-turbopfor`, `lvx-rodinia`

Used when upstream is a git repository. The `bddinechin/` repository is a fork
that carries **upstream's full history**, so authorship and every upstream
commit survive.

- Upstream's default branch (`master` or `main`) is kept in the fork and
  **tracks upstream unchanged**.
- The LVX port lives on a branch named after the suite, which starts at the
  upstream commit named as the base in the table above.
- The port's documentation is a separate file, `README-LVX.md`, so upstream's
  `README.md` stays upstream's. The LVX code lives under `lvx/` and `harness/`,
  apart from upstream's sources.

`git merge-base <upstream-branch> <lvx-branch>` gives the base, and
`git log <base>..<lvx-branch>` lists the port.

### `lvx-ssw`

- **Upstream:** <https://github.com/mengyao/complete-striped-smith-waterman-library>.
- **Base:** `a66636b` (2026-01-14, "added LICENSE.txt file"), the tip of
  upstream `master`. The other upstream branches (`32bitMSVC`, `M1CPU`, …) are
  carried as remote branches in the fork.
- **The port:** pointing upstream's SIMD include at SIMDe's SSE2
  (`#include <simde/x86/sse2.h>`) is the only change to upstream source;
  everything else is new files. SIMDe is not vendored — it is `lvx-simde`, in
  `lvx-csw`.
- **Record:** `lvx-ssw/README-LVX.md`.
- **Licence:** MIT.

### `lvx-tsvc2`

- **Upstream:** <https://github.com/UoB-HPC/TSVC_2>.
- **Base:** `911fc63` (2026-10-14), the tip of upstream `main`.
- **Record:** `lvx-tsvc2/README-LVX.md`.
- **Licence:** upstream's `license.txt` (University of Illinois).

### `lvx-turbopfor`

- **Upstream:** <https://github.com/powturbo/TurboPFor-Integer-Compression>.
- **Base:** `1f646d9` (2026-10-08), the tip of upstream `master`.
- **Nested submodules removed on the LVX branch only.** Upstream carries
  `lib/ext/` submodules (lz4, zstd, bitshuffle, Turbo-Range-Coder) reached only
  from the comparison-codec and application layer, which this benchmark does
  not use. `lvx-turbopfor` drops them so that
  `git clone --recurse-submodules` of `lvx-perf` does not fetch zstd and lz4 for
  nothing (`93341be`). `master` keeps upstream's `.gitmodules` as it is.
- **The port:** two lines in `lib/include_/conf.h` are LVX-specific; the others
  are fixes for GCC 14+ strictness that upstream would also need.
- **Record:** `lvx-turbopfor/README-LVX.md`.
- **Licence:** GPL v2.

### `lvx-rodinia`

- **Upstream:** <https://github.com/ivanradanov/rodinia>, a derivative of the
  University of Virginia's Rodinia 3.1 that adds per-host make configurations,
  timing scripts and many more CUDA programs.
- **Base:** `55ba933c` (2024-07-05, forked 2026-12-04), the tip of upstream
  `main`. Upstream's other branches (`cgo24`, `hip`, …) are carried in the fork.
- **Only the C/C++ variants on the LVX branch.** `openmp/`, the 19 benchmarks
  in their OpenMP form, is kept; `cuda/`, `hip/`, `opencl/` and `mcuda-test/`
  are removed (`fbc42ff2`), the working tree going from 180 MB to 6.5 MB.
  `main` keeps them. The history still holds them, so a clone is no smaller.
- **Input data is not committed yet.** `data/` is empty upstream, and the
  inputs are a separate download from the Rodinia 3.1 release, whose host
  (`lava.cs.virginia.edu`) did not answer on 2026-12-04. The files in use came
  from two GitHub copies of Rodinia 3.1's `data/`,
  `msasongko17/rodinia_data` and `jchen706/gpu-rodinia`, which agree where
  they overlap (one file byte-identical, one differing only in CRLF line
  endings). `harness/make-inputs.sh` derives the smaller inputs the ISS can
  run. Whether to fetch the inputs at run time or commit the small ones is
  still open.
- **Status:** 15 of the 19 OpenMP benchmarks ported (16 programs: `srad`
  has two versions); `cfd`, `heartwall`,
  `leukocyte` and `mummergpu` are not, for the reasons in `README-LVX.md`.
- **Record:** `lvx-rodinia/README-LVX.md`.
- **Licence:** upstream's `LICENSE`, the University of Virginia's BSD-style
  terms.

### Taking a newer upstream

None of the forks has an `upstream` remote configured: `origin` is the
`bddinechin/` fork. To update:

```bash
cd lvx-tsvc2
git remote add upstream https://github.com/UoB-HPC/TSVC_2.git   # once
git fetch upstream
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout lvx-tsvc2 && git merge main                         # or rebase
```

Merge rather than rebase once the LVX branch has been pushed:
`sync-from-work.sh` stops if a suite's branch was rebased elsewhere.
After moving the base, update the "forked at" line in `README-LVX.md`.

## Model 3 — selective translation: `lvx-kernels`

Used when only part of an upstream is wanted, and it cannot be used as it is.

- **Upstream:** <https://github.com/sergisiso/autovec-benchmark>,
  `src/microkernels/` only. The paper is Siso, Armour and Thiyagalingam, ACM
  TACO 16(4), 2019, [doi:10.1145/3356842](https://doi.org/10.1145/3356842).
- **Why not a fork:** upstream is C++11, and the LVX target has no C++ standard
  library. Each kernel is therefore **translated by hand to C**, one file per
  kernel (`src/convolution.c`, `src/mandelbrot.c`, `src/binomial.c`,
  `src/black_scholes.c`), keeping upstream's loop nest unchanged. A fork would
  also bring in autovec-benchmark's TSVC half, which `lvx-tsvc2` already covers
  from a different upstream.
- **No upstream history:** the repository starts with the project's own
  commit `75ab940`. Provenance is per file instead: each `src/*.c` header names
  the upstream file it translates, such as
  `autovec-benchmark/src/microkernels/convolution/convolution_serial.cpp`.
  `src/mandelbrot_masked.c` is **not** from upstream; it is a variant written
  here, and its header says so.
- **Deliberate differences** from upstream (problem sizes, two defects in
  upstream's binomial that are not copied) are recorded in
  `lvx-kernels/README.md`.
- **Licence:** `LICENSE.txt` reproduces upstream's three stacked BSD-3-Clause
  notices verbatim and says which kernels each one covers.
- **Upstream revision:** translated from `46e029a` (2020-05-19), upstream's
  `master`. `src/microkernels/` last changed in `198726b` (2020-01-27), so
  `git log 198726b.. -- src/microkernels` in an upstream clone shows anything
  newer. Recorded in `lvx-kernels/README.md`.

### Taking a newer upstream

In an upstream clone, `git diff 46e029a.. -- src/microkernels` shows what
changed since the translation; carry it into the C by hand, and update the
revision in `lvx-kernels/README.md`.

## What is not here, and cannot be

The toolchain, the ISS and SIMDe are build products or repositories of
`lvx-csw`, not of this repository, so they are neither submodules nor vendored
here. Each harness finds them through the `lvx-csw` path chain described in the
top-level `README.md`.

## Adding a suite

1. Pick the model: an upstream git repository → fork (Model 2); release
   tarballs → pristine import (Model 1); part of an upstream that needs
   rewriting → translation (Model 3), with per-file provenance and the upstream
   commit recorded in the README.
2. Create `bddinechin/lvx-<name>`, keep upstream pristine in its own commit or
   branch, and record where it came from (`ORIGIN.md` or `README-LVX.md`).
3. Add it here with its LVX branch in `.gitmodules`:

   ```bash
   git submodule add -b <branch> git@github.com:bddinechin/lvx-<name>.git lvx-<name>
   git config -f .gitmodules submodule.lvx-<name>.update merge
   ```

4. Add a row to the table at the top of this file, and to the suite table and
   licensing table in the top-level `README.md`.
