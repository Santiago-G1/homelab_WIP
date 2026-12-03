# Building llama.cpp for the Tesla P100

`roles/llamacpp` builds llama.cpp from source on the AI container. Most runs
skip the build (`playbooks/llm-models.yml`); the details behind the flags live
here.

## Version

`llamacpp_repo` and `llamacpp_version` in `roles/llamacpp/defaults/main.yml`
are the only version knobs, and they point at our fork:

```yaml
llamacpp_repo: https://github.com/Santiago-G1/pascalcpp
llamacpp_version: d306b04d98a34063d520bbc1093c62983187af06   # branch p100
```

The fork carries the sm_60 kernels, the fp16 carve-out and the tunables, so
there is **nothing to patch and nothing to rebase**: a bump is that one line.
The role records the resolved commit in `/opt/llama.cpp/.ansible-build-flags`,
so a build is reproducible and a moved commit triggers a rebuild instead of
silently changing the tree.

## What the service runs

`llama-server` runs the role's own build,
`/opt/llama.cpp/build/bin/llama-server`, with the kernel tunables in
`llamacpp_env` exported by the unit. There is no second binary: the two drop-ins
that pointed at the hand-built `/opt/llama.cpp-kmic` tree (one overrode
ExecStart, the other pinned `LD_LIBRARY_PATH` to that build directory) are
deleted on any run where the new binary is there, so a stale copy on a host
cannot shadow what Ansible builds (and a skip-build run leaves them alone).
Before deleting anything the role runs the new binary with `--version`: if it
cannot start, the run stops with the old service still up. The hand-made tuning drop-ins that are not about that tree (`40-trim`,
`45-gemm-fold-sass`, `20-spec-sampler`, `99-nmax-acceptance`) are left alone:
they set variables this code reads.

Before this, the served binary was a Kmic-68 fork compiled by hand and the role
only pointed at it. That lineage's A/B figures (35B prefill 269 -> 406 t/s, and
the merge they came from) are in the commit that retired it.

## Bumping the fork

1. Pick the commit: `git ls-remote https://github.com/Santiago-G1/pascalcpp
   refs/heads/p100`, or reuse the SHA of a build that was verified.
2. Set `llamacpp_version` to it. Nothing else: there is no patch tag to move.
3. Run `site.yml`. The build signature changes, the tree is reset to the new
   commit and the CUDA tree is rebuilt (25-40 minutes on this host).
4. If it does not build, that commit is not one the fork tested: go back to the
   previous SHA. A failed build writes no signature, so the next run retries
   instead of assuming success.

A branch name also works as `llamacpp_version`, but then only the recorded
commit in `.ansible-build-flags` tells you what was built; pin the SHA for
anything you want to reproduce.

## The patch sets we compared (retired)

| repo | shape | why / why not |
|---|---|---|
| [sbendhiba/llama-cpp-pascal-patches](https://github.com/sbendhiba/llama-cpp-pascal-patches) | 41 patches at `v0.7.0`, **one tag per llama.cpp ref** | its tags were the upgrade path, and its `docs/patches.md` recorded what each rebase dropped and which hunks needed re-anchoring |
| [shinbunbun/llama-cpp-p100-patches](https://github.com/shinbunbun/llama-cpp-p100-patches) | 45 patches, the original set | the measurements and the reasoning live here (and `docs/benchmarking.md`, worth reading on its own), but its set tracks one ref at a time with no per-ref tags |
| [qr0n/p100-llama-cpp](https://github.com/qr0n/p100-llama-cpp) | a whole llama.cpp fork at `b10660`, 18 patches | strongest on multi-GPU `-sm tensor` (N-card AllReduce, cuBLAS-GEMM attention); a fork, so it does not compose with an upstream ref |
| [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | a separate llama.cpp derivative | documents Pascal/Volta support (`docs/pascal-volta.md`) and upstreamed the P100 fp16 flash-attention fix in its own tree; a backend migration, not a patch set |

We build none of them now (see *Version*); the comparison is kept so the
choice is not reopened without evidence. The CUDA 12/glibc work below is
independent of which of these you pick.

## CUDA 12 on Debian trixie

- CUDA 12.x is the newest line that can target Pascal: 13.x dropped compute
  capability 6.x. The container runs trixie but the **Debian 12** CUDA repo is
  used (`cuda_repo_distro`), because debian13 only ships the 13.x toolkit.
- apt on trixie verifies signatures with Sequoia, whose policy stopped accepting
  SHA1 on 2026-02-01 while NVIDIA still signs the repo key with SHA1. The role
  writes `/etc/crypto-policies/back-ends/apt-sequoia.config` to allow it;
  without that, apt rejects the whole repository.
- CUDA 12.x declares `sinpi`/`cospi` in `crt/math_functions.h` without an
  exception specification, while glibc 2.41 declares the same C23 functions
  `noexcept(true)`. `g++`/`clang++` accept the redeclaration but nvcc's cudafe++
  rejects every translation unit that includes `<math.h>`. The role patches the
  header with `replace` (the closing `;` in the pattern keeps it idempotent;
  a package upgrade that restores it is re-patched).

## Build flags

- `llamacpp_cuda_arch: 60-real` — the P100 is `sm_60`.
- `llamacpp_cuda_force_mmq: "OFF"` — `sm_60` has no dp4a; the runtime heuristic
  already picks MMQ for MoE (faster without dp4a) and cuBLAS for dense models.
  Forcing it slows the dense ones down.
- `GGML_AVX2`/FMA/BMI2/AVX512 off, `-march=ivybridge` — the CPU is the rig's.
- `llamacpp_build_jobs: 2` — nvcc is memory hungry and the AI host has 4 cores.
- **Host flags** `-march=ivybridge -mtune=ivybridge -ffp-contract=off`
  (`CMAKE_C_FLAGS`/`CMAKE_CXX_FLAGS`; empty meant the sampler compiled for SSE2).
  `-ffp-contract=off` keeps host arithmetic from contracting into FMA.
- `GGML_CUDA_FA=ON` and `GGML_CUDA_GRAPHS=ON`. `GGML_CUDA_FA_QUANTS` is set to
  the same four pairs as the binary we run: the tree default adds an `f8_e4m3`
  pair nothing here uses.
- `GGML_LTO=OFF` and `GGML_F16C=OFF`, as in that binary. The flags mirror
  `/opt/llama.cpp-kmic/build-opt/CMakeCache.txt` where it changes behaviour (FA
  quants, `-ffp-contract=off`, F16C, NCCL); `GGML_NATIVE=OFF` with explicit
  `-march=ivybridge` keeps the build independent of what the host cpu is. The
  one deliberate difference left is the host compiler (clang here, gcc there),
  which only touches CPU-side code: `-ngl 99` puts the matmuls on the GPUs.
- `GGML_CUDA_NCCL=OFF` — it defaults to `ON` and, when the library is found,
  forces peer access on a board with no P2P; two cards have no collective to
  offload either.

A crash during linking can leave a truncated `llama-server` that looks newer
than its objects; the role deletes a zero-size binary so make rebuilds it
(otherwise systemd fails with "Exec format error").

## Router mode

`llama-server` runs with `--models-dir`, `--models-preset` and `--models-max 1`,
so it loads one `.gguf` on demand. `models.ini.j2` renders `llamacpp_global_args`
plus each model's `args` from `llm_models` in
`ansible/inventories/host_vars/llm/models.yml`. See `llm-models.md`.

## The sm_60 kernel work

Why it matters on this card: GP100 is the only Pascal chip **without DP4A**
(so llama.cpp emulates the int8 dot product and falls back to cuBLAS for dense
matmuls) while it does have full-rate HFMA2. The sm_60 work attacks exactly that
asymmetry; only ~10 of the patches in the set we started from are Pascal-gated,
the rest are kernel fusions and
scheduler work that help any card.

The set used to be vendored here as a 19-patch subset of
[shinbunbun/llama-cpp-p100-patches](https://github.com/shinbunbun/llama-cpp-p100-patches),
trimmed by hand to a single upstream commit. That subset was stale: it was
missing 10, 13, 15, 17, 18, 22, 24–28 and 31 of its own set, and the newer
49–51 (N-card AllReduce, CUDA graphs on Pascal, the cuBLAS prefill algorithm) —
i.e. more than half of the work, and the reason the tree could not move. It is
gone, and so is `apply-patches.sh`: the fork carries the set we run.

The measurements below were taken with that 19-patch subset at `b11696` and are
kept as the record of what the sm_60-specific patches are worth on this card,
**not** as the current set's numbers. For the current figures, see the patch
repo's README (`What to expect`) and `docs/patches.md`.

| model | test | stock b11696 | 19-patch subset | |
|---|---|---:|---:|---|
| Qwen3.5 9B Q4_K | pp512 | 620 | 622 | — |
| | pp2048 | 615 | 615 | — |
| | tg128 | 33.2 | **43.4** | +31 % |
| 35B-A3B IQ3_S | pp512 | 496 | 501 | +1 % |
| | pp2048 | 497 | 458 | −8 % (known trade-off of the set) |
| | tg128 | 46.0 | **60.0** | +30 % |

End to end through `llama-server` with the MTP model (draft-mtp n=3, KV q8_0,
8k ctx): 15.9 → **22.2 t/s** (+39 %).

### Measured on this host: 19 patches (master) -> 41 patches (v0.7.0)

The upgrade itself, A/B on the same card: `-ngl 99 -fa on -t 4 -p 512,2048
-n 128 -r 3`, each model preloaded and given a discarded warmup run, 2
interleaved rounds with the arm order reversed, median of 6 reps, 44-47 °C. The
old arm is the previous binary (master `2a667032d`, build 11698, + the 19
patches) kept at `/opt/p100bench/bin-masterp` and run with its own libraries.

| model | test | old 19p | new 41p | |
|---|---|---:|---:|---|
| Qwen3.5 9B Q4_K | pp512 | 586.2 | **652.5** | **+11.3 %** |
| | pp2048 | 577.2 | **645.1** | **+11.8 %** |
| | tg128 | 40.86 | 40.64 | −0.5 % |
| Qwen3.6 35B-A3B IQ3_S | pp512 | 456.3 | 456.8 | +0.1 % |
| | pp2048 | 436.3 | 437.2 | +0.2 % |
| | tg128 | 55.27 | 54.72 | −1.0 % |

Decode is parity because both arms already carried the decode patches (01, 02,
12): the 22 extra patches buy dense prefill, not decode. The point of the change
is that the tree moves again without a hand rebase — this is what moving costs.
Both arms land ~6 % below the October table above for the same old binary
(best-of-3 then, median and a warm cache now), so compare the A/B deltas here,
not across tables.

### The fp16 carve-out (not applied, and not in the served binary)

The fork keeps upstream's gate: `common.cuh` still reads
`__CUDA_ARCH__ != 610`, so `sm_60` does get `FAST_FP16_AVAILABLE` in the first
two gates (the flash-attention kernels and `mmvf`). That is also what the binary
this host serves has — the hand-built tree and the published commit are
identical in that file.

The role used to run `files/carveout-sm60-fp16.py` to extend the sm_61 carve-out
to sm_60. It went away with the patch pipeline, deliberately: it only ever
changed the tree the role built, which the Kmic drop-in overrode, so the served
binary never had the carve-out and every number in RESULTS was measured without
it. Same root cause as
[llama.cpp#25593](https://github.com/ggml-org/llama.cpp/issues/25593): GP100 has
fast fp16 hardware, so llama.cpp does quality-sensitive math in fp16, ~0.0023
median KLD against an fp32 truth base.

Measured here when it was applied, 9B Q4_K (`-ngl 99 -fa on`, ub 512, same flags
both arms): pp512 649.6 -> 648.4, pp2048 644.6 -> 640.3, tg128 44.74 -> 44.86.

If it is ever wanted again it has to come back as a step — script or patch —
that warns instead of failing when a gate moves, and it needs the PPL gate
re-run: it changes what the model computes.

**The third gate is deliberately NOT patched.**
`fast_fp16_hardware_available()` selects the cuBLAS compute type, and on GP100
fp32 GEMM costs ~40 % prefill: 9B pp2048 644.6 -> 386.8 t/s. Forcing MMQ to
avoid cuBLAS instead collapses dense prefill (9B pp512 202 t/s). So the weight
path on this card stays fp16 in exchange for prefill speed; fixing its precision
needs an fp32-accumulate GEMM at fp16 rate, which Pascal does not have. A patch
set we no longer use took a different cut at the same problem (it made cuBLAS
pick a block-accumulating fp16 algorithm on Pascal: closer to fp32 **and** faster
at 512–1024 rows), so re-measure before assuming this gate is still the right
trade.

### ubatch

`llamacpp_model_overrides` carries the per-model `batch-size`/`ubatch-size` from
`models.yml`. On this card the ubatch is worth more than most flags: 9B pp2048
614 → 781 t/s at 2048; the 12-13 GiB models must stay at 1024 (at 2048 VRAM
pressure makes prefill erratic) and gain 486 → 669 (35B-A3B) and 134 → 153 (27B).
Decode does not move with the ubatch.

### Benchmarking gotcha

If the weights live on spinning storage, preload the `.gguf`
(`dd if=model of=/dev/null`) before a `llama-bench` run, or the 12-14 GiB models
are read from disk mid-test and prefill scatters by ±150 t/s.
