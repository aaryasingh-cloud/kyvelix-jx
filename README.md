# JX by Kyvelix

<p align="center">
  <strong>A next-generation JavaScript execution engine, engineered in Rust.</strong><br/>
  <sub>Bytecode VM · LLVM native execution · proof-driven optimization · memory-conscious runtime</sub>
</p>

<p align="center">
  <a href="https://github.com/aaryasingh-cloud/kyvelix-jx/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/aaryasingh-cloud/kyvelix-jx?include_prereleases&label=release"></a>
  <a href="https://github.com/aaryasingh-cloud/kyvelix-jx/releases/tag/jx-preview-20261210"><img alt="Linux x86-64" src="https://img.shields.io/badge/platform-Linux%20x86--64-2088ff"></a>
  <img alt="Rust" src="https://img.shields.io/badge/engine-Rust-d47642">
  <img alt="Status" src="https://img.shields.io/badge/status-technical%20preview-f2b84b">
  <img alt="Distribution" src="https://img.shields.io/badge/distribution-binary--only-7b8ba4">
</p>

---

> [!IMPORTANT]
> **JX is currently a technical preview.** This public repository distributes release binaries and documentation **without the proprietary/private Rust source tree**. The December 10 executable is a dynamically linked **Linux x86-64** build and requires a compatible **LLVM 21 shared library**. This is **not** a statically linked, portable Linux binary.

## Overview

**JX / Kyvelix** is an independent JavaScript engine project exploring a high-compatibility ECMAScript runtime with a custom virtual machine, native compilation pathways, and verified optimization techniques. The engine is implemented in Rust and developed with particular attention to JavaScript semantics, execution performance, compilation tradeoffs, and memory consumption.

Rather than presenting a benchmark as the whole story, JX is being developed across the full execution stack: source parsing, bytecode generation, object and value semantics, runtime operations, execution tiers, native lowering, runtime feedback, and conformance testing.

**In the development tree, a December 10 source count measured 605,208 lines across Rust files under `src/` and `tests/` (excluding paths named `generated`).** This is a development-codebase statistic, **not** the amount of source published in this repository.

### Highlights

| Area | Current direction |
| --- | --- |
| Language execution | Custom JavaScript VM and runtime |
| Native execution | LLVM-based native path, with other backends under development |
| Adaptive optimization | Runtime feedback, inline-cache and bytecode specialization work |
| Loop optimization | SPP/UDDP proof-driven analysis and guarded native admission |
| Correctness | Test262 conformance testing, differential tests, regression gates |
| Performance | Evaluation of execution time, startup, CPU instructions and memory |
| Distribution | Curated binary-only preview releases |

**Performance note:** JX's objective is to approach or exceed established engines in selected workloads while reducing overhead. That is an engineering goal, **not** a claim that this preview universally matches or outperforms V8.

## Get JX: Linux x86-64 preview

**Latest published artifact:** [JX Linux x86-64 Preview — December 10, 2026](https://github.com/aaryasingh-cloud/kyvelix-jx/releases/tag/jx-preview-20261210)

| Item | Details |
| --- | --- |
| Release tag | `jx-preview-20261210` |
| Platform | Linux, x86-64 (AMD64) |
| Archive | `jx-linux-x86_64-20261210.tar.gz` |
| Archive size | 17,980,862 bytes (~18 MB) |
| Contents | The `jx` executable |
| Runtime dependencies | `libLLVM.so.21.1` and compatible standard Linux shared libraries |
| Release status | Public **prerelease** |
| Verified smoke test | `print(6 * 7);` → `42` |

### 1. Download

Open the [release page](https://github.com/aaryasingh-cloud/kyvelix-jx/releases/tag/jx-preview-20261210), or run:

```bash
mkdir -p ~/kyvelix-jx && cd ~/kyvelix-jx

curl -fL -o jx-linux-x86_64-20261210.tar.gz \
  https://github.com/aaryasingh-cloud/kyvelix-jx/releases/download/jx-preview-20261210/jx-linux-x86_64-20261210.tar.gz

curl -fL -o SHA256SUMS \
  https://github.com/aaryasingh-cloud/kyvelix-jx/releases/download/jx-preview-20261210/SHA256SUMS
```

### 2. Verify the download

```bash
sha256sum -c SHA256SUMS
```

Expected:

```text
jx-linux-x86_64-20261210.tar.gz: OK
```

SHA-256 (archive):

```text
9eb80ca5c2673e7ef1bf39ead36167d51d4766f4c6ab6e60f9cadea557254eea
```

Checksums help detect corruption or modification relative to the published checksum. They are **not a substitute for signed provenance or a reproducible-build attestation**.

### 3. Extract and check dependencies

```bash
tar -xzf jx-linux-x86_64-20261210.tar.gz
chmod +x ./jx

file ./jx
ldd ./jx
```

Check that `ldd` does **not** display `not found`. In particular:

```text
libLLVM.so.21.1 => /path/to/libLLVM.so.21.1
```

**LLVM 21 is required by this specific artifact.** Install a distribution-compatible LLVM 21 runtime package if your system does not already provide `libLLVM.so.21.1`. Package naming and availability vary by distribution; do not substitute a different major LLVM version by renaming a symlink. This snapshot was built for a Linux environment and has **not** been certified against every distribution or glibc version.

### 4. Run JavaScript

Create `hello.js`:

```javascript
const engine = "JX";
const result = 6 * 7;
print(engine + ": " + result);
```

Run it:

```bash
./jx hello.js
```

Expected output:

```text
JX: 42
```

The example uses JX's `print(...)` host helper. **`print` is not a browser-standard global** and should not be taken as evidence of Node.js API compatibility.

### 5. Optional: add JX to your PATH

From the directory containing `jx`:

```bash
mkdir -p ~/.local/bin
install -m 755 ./jx ~/.local/bin/jx
export PATH="$HOME/.local/bin:$PATH"
jx hello.js
```

Add the `PATH` export to your shell startup file if you want it to persist. Installing in `~/.local/bin` does **not** automatically install the LLVM shared library dependency.

## CLI reference

The actual December 10 preview binary prints:

```text
usage: jx [--dump-ir|--check|--parse-only|--module|--prelude path|--lower-err|--pins] [--tier=hybrid|metal-only|vm-only|reference-only] [--tier=legacy-native-only] [--backend=llvm|cranelift] [--profile p] [-o out|--emit-artifact out] file.js
```

| Option | Purpose | Preview guidance |
| --- | --- | --- |
| `jx file.js` | Execute a JavaScript file | **Tested** |
| `--tier=vm-only` | Execute through the VM | **Tested** |
| `--tier=hybrid` | Use the hybrid execution path | **Tested** on a small example |
| `--tier=metal-only` | Request the compiled/native Metal tier | **Tested** on a small example |
| `--tier=reference-only` | Reference execution mode | Exposed by CLI; not validated for this release |
| `--tier=legacy-native-only` | Legacy native mode | Experimental; not validated here |
| `--backend=llvm` | Select LLVM native backend | Exposed by CLI |
| `--backend=cranelift` | Select Cranelift where built | Availability depends on the binary |
| `--parse-only` | Parse without execution | **Tested** |
| `--check` | Check/lower and report IR summary | **Tested** |
| `--dump-ir` | Print internal IR | **Tested**; intended for diagnostics |
| `--module` | Parse/run with module goal | **Tested** with a simple export-only module |
| `--prelude PATH` | Supply a prelude file | Advanced |
| `--profile PATH` | Profile-related input | Advanced; consult release behavior |
| `-o PATH`, `--emit-artifact PATH` | Emit an artifact in supported configurations | Advanced; may require native tier |
| `--lower-err`, `--pins` | Compiler diagnostics | Developer-facing |

> [!NOTE]
> The command-line name `metal-only` refers to **JX's native execution tier**, not Apple's Metal GPU API. The tested x86-64 binary printed `JX-BACKEND: llvm21-metal` for the compiled examples. Not every JavaScript program is admissible for native compilation.

### Execution examples

```bash
# Default engine execution
./jx hello.js

# Force VM execution
./jx --tier=vm-only hello.js

# Try hybrid execution
./jx --tier=hybrid hello.js

# Request native compilation for an admissible workload
./jx --tier=metal-only hello.js

# Parse / inspect the program without running it
./jx --parse-only hello.js
./jx --check hello.js
./jx --dump-ir hello.js
```

The `--tier=vm-only` command can print diagnostics such as `JX-TIER-ENTER: vm` and `JX-TIER: vm`; compiled execution can print `JX-TIER-ENTER: compiled`. These messages are diagnostic output, not JavaScript's `print` output.

### Small module example

Create `module.js`:

```javascript
export const answer = 42;
```

Run:

```bash
./jx --module module.js
```

This simple module was accepted in the preview smoke test. **It does not establish full Node.js ESM resolution, npm package support, or browser module-loading parity.**

## Architecture

JX uses several complementary execution and verification ideas:

```text
JavaScript source
       |
       v
   Frontend / parsing
       |
       v
   IR and bytecode
       |
       +---------------------> VM / runtime
       |                           |
       |                      Runtime feedback
       |                           |
       v                           v
 Native analysis <---------- Optimization guards
       |
       v
 Proof and admissibility checks (including SPP/UDDP)
       |
       v
 LLVM/native execution when supported
       |
       v
 Guarded execution and safe fallback paths
```

The diagram is a conceptual overview; not every feature or tier is enabled or reached for every program.

**SPP/UDDP** refers to JX's proof-oriented dependence and parallelization research, intended to identify when transformations are legal rather than assuming loops can be safely vectorized or parallelized. Unknown or unsupported proof cases should not be treated as successfully optimized.

## Compatibility and verification

Development verification is separate from this release archive's small smoke tests.

An internal **December 9, 2026 Test262 sign-off report** recorded:

| Metric | Recorded value |
| --- | ---: |
| Tests run | 104,193 |
| Passed | 101,577 |
| Failed | 2,616 |
| Reported pass rate | **97.52%** |
| Harness | Custom Test262 harness, 12 threads, 8-second timeout |

**Important scope:** These figures were reported for a **different frozen debug binary**, using the specified internal harness. They have **not** been independently rerun against the December 10 public prerelease executable. Raw counts, official Test262 certification, and the behavior of this downloadable artifact must not be conflated. JX is not represented here as an officially Test262-certified implementation.

Development also contains targeted VM, native, GC, differential, and regression checks. Future public releases should include a versioned, reproducible evidence report that binds the exact downloaded binary checksum to a full compatibility run.

## Performance and memory

The project researches:

- **Execution efficiency:** interpreted versus hybrid/native execution, dispatch overhead, inline caches, and common operations.
- **Compilation effectiveness:** native-admission decisions, compilation cost, optimization profitability and guarded execution.
- **Memory:** proportional set size (PSS), RSS, allocations, startup cost and compiled-artifact footprint.
- **Hardware efficiency:** retired instructions and cache misses under comparable benchmark conditions.
- **Correctness under optimization:** result checksums, VM/native parity and moving-GC safety.

**No universal “faster than V8” or “less memory than Node.js” claim is made for this release.** Proper comparisons depend on identical workloads, hardware, process isolation, warmup, measurement methods, and a stated engine configuration. A fast native kernel result should not be presented as a result for general-purpose JavaScript.

Where future benchmark data is published, it should include the release checksum, exact JX flags, reference-engine versions, machine information, run count, and correctness verification.

## Known limitations

- **Linux x86-64 only** for this published archive; no official macOS, Windows, ARM64 or WASM package is provided here.
- **LLVM 21 shared-library dependency**; this is not a static or self-contained executable.
- **Technical preview**, not a generally certified stable runtime.
- Compatibility is under active development; not every ECMAScript feature or host API is guaranteed.
- Native compilation is selective; attempting `--tier=metal-only` does not mean every program can be lowered.
- **Not a drop-in Node.js replacement**: Node built-ins, npm compatibility, native addons and standard streams are not certified by this release.
- Untrusted JavaScript should run only in a properly isolated sandbox. A JavaScript engine binary is **not** an operating-system security boundary.
- Binary-only distribution does not make the compiled implementation impossible to reverse-engineer.

## Troubleshooting

<details>
<summary><strong><code>libLLVM.so.21.1: cannot open shared object file</code></strong></summary>

Run `ldd ./jx` and install a compatible LLVM 21 runtime library supplied by your distribution or an appropriate trusted vendor. Do not replace the required soname with an arbitrary symlink to a different LLVM major version.

</details>

<details>
<summary><strong><code>Permission denied</code> when running JX</strong></summary>

Run `chmod +x ./jx`. If the filesystem is mounted `noexec`, move the extracted executable to a permitted location.

</details>

<details>
<summary><strong><code>Exec format error</code></strong></summary>

Check `uname -m`. This archive targets Linux `x86_64` / AMD64; it will not run directly on Windows, macOS, or ARM64.

</details>

<details>
<summary><strong><code>jx: cannot read ... No such file or directory</code></strong></summary>

Use an existing path or an absolute filename: `./jx /full/path/to/file.js`. The engine expects a source-file argument, not a JavaScript expression supplied directly as a positional command.

</details>

<details>
<summary><strong>Unexpected native-tier rejection or results</strong></summary>

First try `./jx --tier=vm-only your-file.js`, then compare with the default mode. Some features require fallback or are unavailable to the current native compiler. Report a minimal reproducible example without private data.

</details>

## Security, licensing and transparency

This repository deliberately contains **public-facing documentation and binary release assets only**. It does **not** mirror the private development repository. Distribution of the executable does not imply that its source code is open-source.

No source license is granted by the absence of an explicit license. Redistribution and usage rights for the binary should be confirmed in the applicable release terms; do not assume OSI-approved open-source licensing.

**Please do not execute binaries from unofficial mirrors.** Obtain releases from this repository and verify the SHA-256 checksum. Future plans may include signed release provenance and more reproducible builds.

## Project roadmap

Areas under active investigation include:

1. Closing remaining ECMAScript and Test262 compatibility gaps.
2. Improving VM throughput and reducing dispatch/value-management overhead.
3. Advancing inline caches, arrays, string handling and memory layout.
4. Strengthening profitable, correctly guarded native compilation.
5. Generalizing proof-driven loop analysis, dependence verification and safe execution.
6. Publishing better matched performance, memory and startup benchmarks.
7. Expanding the release matrix when build and compatibility gates support it.

Roadmap items represent engineering work, not promises of a particular release date.

## Releases and links

- **[Download the December 10 JX preview](https://github.com/aaryasingh-cloud/kyvelix-jx/releases/tag/jx-preview-20261210)**
- [All public releases](https://github.com/aaryasingh-cloud/kyvelix-jx/releases)
- [Release archive](https://github.com/aaryasingh-cloud/kyvelix-jx/releases/download/jx-preview-20261210/jx-linux-x86_64-20261210.tar.gz)
- [SHA-256 checksum file](https://github.com/aaryasingh-cloud/kyvelix-jx/releases/download/jx-preview-20261210/SHA256SUMS)

---

<p align="center">
  <strong>JX / Kyvelix</strong><br/>
  <sub>Building a JavaScript engine with rigorous semantics, measurable performance, and a careful path to native execution.</sub>
</p>
