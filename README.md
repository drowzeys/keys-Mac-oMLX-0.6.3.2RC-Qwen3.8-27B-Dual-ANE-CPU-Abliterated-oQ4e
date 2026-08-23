# keys-Mac-oMLX-0.6.3.2RC-Qwen3.8-27B-Dual-ANE-CPU-Abliterated-oQ4e

**1.0 Beta** · Mac Studio M3 Ultra · oMLX **0.6.3rc2** (pack name: 0.6.3.2RC — there is no `0.6.3.2c` tag; this is Dual-ANE+CPU on `0.6.3rc2`) · Qwen3.8-27B abliterated oQ4e · Dual-ANE + CPU prefill · Lightning MTP

Previous 0.6.1 pack: [`previous-version/`](previous-version/README.md)

## Big thanks

This recipe stands on other people's work. Please star them.

- **[jundot/omlx](https://github.com/jundot/omlx)** — oMLX, oQ, Lightning MTP, Dual-ANE prefill  
- **[@onthehub97](https://github.com/onthehub97)** — Dual-ANE/GPU prompt processing  
- **Qwen / Alibaba**, **[huihui-ai](https://huggingface.co/huihui-ai)**, **[root4k](https://huggingface.co/root4k)** — base, ablit, oQ4e-mtp  
- **[ml-explore/MLX](https://github.com/ml-explore/mlx)** and Apple Neural Engine  

Full list: **[CREDITS.md](CREDITS.md)**. Please donate / support: **[GoFundMe](https://t.co/5O4WUxexXa)**.

## Headline (measured 2026-08-23, M3 Ultra 256 GB)

Real-serve, thinking **off**, decode = post-TTFT. Model id `qwen38-27b-ablit-fp16` (Huihui oQ4e Dual-ANE+GDN+CPU path).

| Task | C1 median decode | notes |
|---|---:|---|
| **list** | **77.6 tok/s** | best 83.6 |
| **structural** | **69.1 tok/s** | |
| **count** | **79.1 tok/s** | diagnostic |
| **essay** | **49.6 tok/s** | |
| **reading** | **49.1 tok/s** | |

0.6.1 Dual-ANE MLP-only (archived): code-edit **81.1 tok/s**, 16K prefill **394.7 tok/s** (+22% vs GPU). See [`previous-version/`](previous-version/README.md).

oQ4e is still the only quant that hits the ANE affine-4-bit gate. Other quants silently no-op Dual-ANE.

## One-shot

```bash
git clone https://github.com/drowzeys/keys-Mac-oMLX-0.6.3.2RC-Qwen3.8-27B-Dual-ANE-CPU-Abliterated-oQ4e.git
cd keys-Mac-oMLX-0.6.3.2RC-Qwen3.8-27B-Dual-ANE-CPU-Abliterated-oQ4e
bash oneshot-setup.sh
```

GHCR carrier (kernel + recipe, **not** a Mac runtime):

```bash
docker run --rm -v "$PWD":/out ghcr.io/drowzeys/keys-mac-omlx-qwen38-dualane:1.0-beta \
  cp -r /omlx/. /out/
```

## Stack

| Piece | Value |
|---|---|
| Host | Mac Studio M3 Ultra, 256 GB, macOS 26.x |
| Engine | oMLX **0.6.3rc2** (`brew tap jundot/omlx`) `:11500` |
| Weights | Huihui / root4k Qwen3.8-27B abliterated **oQ4e** (+ optional FP16 clone for GDN Dual-ANE) |
| Prefill | Dual-ANE MLP + CPU threads; GDN on when the checkpoint is affine-4-bit legal |
| Decode | Lightning MTP k=3 |
| Kernel | `qwen35_ane_prefill_*` (shipped in `prebuilt/`) |

`docs/model_settings.1.0-beta.json` is the Dual-ANE+CPU+GDN reference. Copy into `~/.omlx/config/model_settings.json` (merge, do not clobber other models).

## Credits

Thanks to everyone who contributed — full credits in **[CREDITS.md](CREDITS.md)** (oMLX, Dual-ANE authors, Qwen, Huihui, root4k, MLX). Pack: drowzeys / keys.
