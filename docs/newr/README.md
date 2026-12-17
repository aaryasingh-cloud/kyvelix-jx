# Kyvelix NEWR — Neural Weight Representation

Research preview · 2026-12-17

NEWR is a separate experimental Kyvelix research initiative on lossless neural weight representation, differential checkpoint compression and memory-efficient CPU inference. This page documents completed experiments; it is not a release of the Rust runtime source code.

## Research tracks

### Reference-dependent lossless checkpoint compression

The published OLMo experiment encodes a target checkpoint relative to reference checkpoints. This is **not** standalone model compression: the references are required for reconstruction.

| Measurement | Reported result |
| --- | ---: |
| Model | OLMo-2-0425-1B-Instruct |
| Target checkpoint | step_600 |
| Reference checkpoints | step_400 and step_200 |
| Original target bytes | 2,969,854,224 |
| Differential archive bytes | 117,841,374 |
| Reduction | 96.032% |
| Target/archive ratio | 25.201x |
| Reconstruction bit errors | 0 |
| Output tokens | Identical in recorded comparison |

Model artifact and accompanying material: [NEWR-OLMo-1B-Lossless on Hugging Face](https://huggingface.co/ridhanhimmee/NEWR-OLMo-1B-Lossless).

No quantization or retraining was applied in this experiment. The inference comparison used reconstructed BF16 weights, not direct execution of the differential archive. Reported median CPU rates were 8.169 tokens/s for the original checkpoint and 9.883 tokens/s for reconstructed weights; this difference does not establish a causal compression-induced speedup. Reported peak RSS was approximately 2,833 and 2,818 MiB respectively.

### Native CPU inference research

A separate experimental Rust runtime investigates standalone disk-backed weight representations and bounded-memory streaming, including fused BF16-to-F32 AVX2/FMA matrix-vector operations, codec experimentation and batched execution.

Selected previously recorded development measurements (not newly reproduced for this publication):

| Configuration | Reported measurement | Important scope |
| --- | --- | --- |
| R9 NEWR-E streaming | 1.401 tokens/s; 23–54 MB peak RSS | Different runtime and archive from the differential checkpoint experiment |
| R10 batched streaming | 19.46 tokens/s aggregate at batch 32; 110.7 MB RSS | Aggregate throughput, not per-sequence generation rate |
| R10 serving configuration | 3.047 tokens/s; approximately 22 MB reported peak RSS | 4 threads, 1 sequence, 64 generated tokens, context 128 |
| R11 resident configuration | 32.53 tokens/s; approximately 2.04 GB RSS | 12 threads; does not satisfy the 120 MB target |
| R12 CPU benchmark | 6.12–6.40 tokens/s NEWR-E; 6.21 tokens/s raw BF16 | Four threads; archived report states exact output parity |

These experiments use different configurations and must not be treated as a single performance result. Process RSS does not measure total model size, filesystem cache or total machine memory use. The low-RSS configurations rely on disk-backed storage and may trade off latency and throughput. R10's reported standalone NEWR-E archive was approximately 2.257 GB; it is not the 117.8 MB reference-dependent archive.

## Project status

- Lossless differential artifact: previously published on Hugging Face; independent live download verification pending.
- Native runtime: experimental implementation and local benchmark reports exist; source and raw evidence have not yet been uploaded to this repository.
- Reproducibility: full runtime checkout, exact benchmark commands, machine configuration, commit IDs and raw measurements are pending publication.
- Production readiness: not established. No claim of general model compatibility, universally lower total memory use, or performance superiority is made.

## Development approach

Ridhan directs Kyvelix's technical vision, system architecture, engineering specifications, research priorities, performance targets and AI-assisted development workflows. Agentic coding systems assist with implementation, testing, debugging and iterative optimization. Experimental measurements should be independently reproduced before external reliance.

## Next milestone

Publish the original Rust source and frozen experiment reports in a dedicated NEWR repository; document checkpoint provenance, licensing, exact reproduction steps, storage accounting, memory measurement methodology and correctness validation.
