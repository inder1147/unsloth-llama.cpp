# DiffusionGemma visual server ROCm/UMA startup fix

This repository's public branch does not currently include the generated
`examples/diffusion-gemma-server/` sources shipped in the prebuilt source asset
(`llama.cpp-source-commit-5747caa...`). The patch in:

```text
scripts/unsloth/patches/diffusion-gemma-visual-server-rocm-uma.patch
```

is intended to be applied to that source asset / internal branch.

## Why this should not be Strix-Halo-only

The observed system was Strix Halo / Radeon 8060S (`gfx1151`), but the bug is
not inherently Strix-specific:

- `n_batch = n_ubatch = n_ctx` couples advertised context length to graph reserve.
- At `MAXTOK=262144`, this attempted to reserve ~307 GiB of ROCm compute memory.
- Bounding `DG_UBATCH` keeps 256K addressable context while reserving a sane
  working graph (`DG_UBATCH=8192` used ~8.3 GiB compute buffer).
- `DG_NO_MMAP=1` is an opt-in escape hatch for ROCm/UMA systems where mmap-backed
  BF16 tensor upload is pathologically slow.

Tested with DiffusionGemma 26B A4B BF16 GGUF on Strix Halo:

- Before: model weights loaded, then startup timed out / failed before READY.
- After: `MAXTOK=262144 FA=1 DG_UBATCH=8192 DG_NO_MMAP=1` reached READY in ~40s.
