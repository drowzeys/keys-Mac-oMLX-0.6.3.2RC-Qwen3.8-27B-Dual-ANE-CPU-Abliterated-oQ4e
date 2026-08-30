# Prebuilt `qwen35_prefill` ANE kernel — oMLX **0.6.4**

The 0.6.1-ABI prebuilt in [`prebuilt/`](../prebuilt/) fails ABI verification on
oMLX 0.6.4: the patch now requires `qwen35_ane_dual_cpu_fp16_q4_swiglu_t`,
which the old `_ext` does not export — Dual-ANE silently never engages
("No ANE prefill slices" in the server log). This directory is a fresh build
from the 0.6.4 source.

## Measured (M4 Max 128 GB, macOS 26.6.2, Jundot--Qwen3.8-27B-oQ4e-mtp, MTP k=3)

| | without ANE | with this kernel |
|---|---:|---:|
| Cold prefill, 36k-token prompt | 174 tok/s | **243 tok/s (+40%)** |

At load: "Warmed 224 ANE procedures in 3.0s", 64 MLP + 48 GDN procedures in 2
instance-pinned ANE programs. The 0.6.4 patch self-caps the ANE row fraction
0.5 → 0.375 (recurrent qkv stays off the approximate INT8 path).

## Build provenance — ABI-tied, check before using

| | |
|---|---|
| oMLX | **0.6.4** (brew `jundot/omlx`, tap checkout `v0.6.4-1-ge008a66b`) |
| Python | **3.11.16** (the formula's venv) |
| MLX | **0.32.0** |
| nanobind | **2.13.0** |
| cmake | 4.3.3 |
| macOS / SDK | 26.6.2 / 26.5 |
| Metal Toolchain | **17F109** (metal 32023.883) |

## Install

```bash
SP=$(brew --prefix omlx)/libexec/lib/python3.11/site-packages
cp qwen35_prefill/* $SP/omlx/custom_kernels/qwen35_prefill/
# cp invalidates the ad-hoc signature — re-sign or dlopen fails with
# "code signature does not cover entire file":
codesign --force -s - $SP/omlx/custom_kernels/qwen35_prefill/_ext.cpython-311-darwin.so \
                      $SP/omlx/custom_kernels/qwen35_prefill/libomlx_qwen35_prefill_kernel_ops.dylib
# if dlopen reports a missing libjaccl.dylib:
ln -sf $SP/mlx/lib/libjaccl.dylib $SP/omlx/custom_kernels/qwen35_prefill/libjaccl.dylib
# verify:
$(brew --prefix omlx)/libexec/bin/python -c \
  "from omlx.custom_kernels.qwen35_prefill import fast; print(fast._IMPORT_ERROR, fast._ext.qwen35_ane_available())"
# expect: None True   — then restart the server
```

## Reproducing the build (the traps, so you don't hit them)

1. Kernel source ships inside the brew tap:
   `$(brew --repository jundot/omlx)/omlx/custom_kernels/qwen35_prefill/csrc`.
2. On Xcode 26 the Metal compiler is a **separate downloadable component**
   (`xcodebuild -downloadComponent MetalToolchain`) — `xcrun -find metal`
   resolving does NOT mean it's installed; the build fails with
   "cannot execute tool 'metal'".
3. Build with cmake DIRECTLY (dodges both the Homebrew filtered-env problem
   and the jundot/omlx#2927 wheel-cache trap):
   ```bash
   PY=$(brew --prefix omlx)/libexec/bin/python
   $PY -m pip install nanobind==2.13.0
   cmake -S <csrc> -B build -DCMAKE_BUILD_TYPE=Release \
         -DPython_EXECUTABLE=$PY -DCMAKE_LIBRARY_OUTPUT_DIRECTORY=$PWD/out
   cmake --build build -j 8
   ```
4. The rpath fix for jundot/omlx#2233 is already in the 0.6.4 CMakeLists —
   no install_name_tool surgery needed.
