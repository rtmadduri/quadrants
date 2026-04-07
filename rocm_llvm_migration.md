# Migrating Quadrants to ROCm LLVM

This document summarizes all the issues encountered while switching the Quadrants build system from generic LLVM to **ROCm LLVM** (located at `/opt/rocm/llvm`), along with the solutions applied.

---

## Table of Contents

1. [LLVM_DIR Overwritten by Build Script](#1-llvm_dir-overwritten-by-build-script)
2. [Missing `xz-utils` System Package](#2-missing-xz-utils-system-package)
3. [Missing `zlib1g-dev` System Package](#3-missing-zlib1g-dev-system-package)
4. [NVIDIA-Specific LLVM Intrinsics Not Present in ROCm LLVM](#4-nvidia-specific-llvm-intrinsics-not-present-in-rocm-llvm)
5. [RTTI Mismatch Between Quadrants and ROCm LLVM](#5-rtti-mismatch-between-quadrants-and-rocm-llvm)

---

## 1. LLVM_DIR Overwritten by Build Script

### Problem

The CI/build helper script `.github/workflows/scripts/ti_build/llvm.py` contains a `setup_llvm()` function that unconditionally downloads a generic LLVM release and sets `LLVM_DIR` to that download location. This overwrites any user-specified `LLVM_DIR` environment variable, making it impossible to point the build at ROCm LLVM.

### Solution

Modified `setup_llvm()` in `.github/workflows/scripts/ti_build/llvm.py` to check whether `LLVM_DIR` is already set and points to a valid `LLVMConfig.cmake` file. If so, it respects the existing value and returns early without downloading anything.

```python
@banner("Setup LLVM")
def setup_llvm() -> str:
    # If LLVM_DIR is already set and points to a valid LLVMConfig.cmake, use it
    # as-is (e.g. ROCm LLVM at /opt/rocm/llvm).
    existing = os.environ.get("LLVM_DIR", "")
    if existing:
        candidate = os.path.join(existing, "LLVMConfig.cmake")
        if os.path.isfile(candidate):
            print(f"Using pre-configured LLVM_DIR={existing}")
            from pathlib import Path
            return str(Path(existing).resolve().parents[2])
    # ... rest of original download logic ...
```

### How to Use

Set the environment variable before building:

```bash
export LLVM_DIR=/opt/rocm/llvm/lib/cmake/llvm
```

---

## 2. Missing `xz-utils` System Package

### Problem

The build process downloads the Vulkan SDK as a `.tar.xz` archive. The extraction step failed because the `xz` decompression utility was not installed on the system.

### Solution

Install the `xz-utils` package:

```bash
sudo apt install -y xz-utils
```

---

## 3. Missing `zlib1g-dev` System Package

### Problem

CMake configuration failed with:

```
Could NOT find ZLIB (missing: ZLIB_LIBRARY ZLIB_INCLUDE_DIR)
The link interface of target "LLVMSupport" contains: ZLIB::ZLIB but the target was not found.
```

ROCm LLVM's `LLVMSupport` library depends on zlib, but the development headers/library were not installed.

### Solution

Install the `zlib1g-dev` package:

```bash
sudo apt install -y zlib1g-dev
```

---

## 4. NVIDIA-Specific LLVM Intrinsics Not Present in ROCm LLVM

### Problem

The file `quadrants/runtime/llvm/llvm_context.cpp` contained calls to NVIDIA-specific LLVM intrinsics:

- `Intrinsic::nvvm_barrier_cta_red_and_aligned_all`
- `Intrinsic::nvvm_barrier_cta_red_or_aligned_all`
- `Intrinsic::nvvm_barrier_cta_red_popc_aligned_all`

These intrinsics are part of the **NVPTX backend**, which is not included in ROCm LLVM. The build failed with errors like:

```
error: no member named 'nvvm_barrier_cta_red_and_aligned_all' in 'llvm::Intrinsic'
```

### Solution

Wrapped the three `patch_barrier_red()` calls and the associated lambda in `#ifdef QD_WITH_CUDA` guards, since these intrinsics are only relevant when compiling for NVIDIA GPUs:

```cpp
#ifdef QD_WITH_CUDA
    auto patch_barrier_red = [&](std::string name, Intrinsic::ID intrin,
                                 bool result_is_i1) {
      // ... lambda body ...
    };
    patch_barrier_red("block_barrier_and_i32",
                      Intrinsic::nvvm_barrier_cta_red_and_aligned_all, true);
    patch_barrier_red("block_barrier_or_i32",
                      Intrinsic::nvvm_barrier_cta_red_or_aligned_all, true);
    patch_barrier_red("block_barrier_count",
                      Intrinsic::nvvm_barrier_cta_red_popc_aligned_all, false);
#endif
```

### File Changed

- `quadrants/runtime/llvm/llvm_context.cpp`

---

## 5. RTTI Mismatch Between Quadrants and ROCm LLVM

### Problem

After fixing the intrinsics issue, the linker produced errors like:

```
undefined symbol: typeinfo for llvm::FunctionPass
undefined symbol: typeinfo for llvm::ModulePass
undefined symbol: typeinfo for llvm::CallbackVH
```

**Root cause:** ROCm LLVM is built with `-fno-rtti` (`LLVM_ENABLE_RTTI=OFF`), which means LLVM's static libraries do not contain `typeinfo` symbols for LLVM classes. Quadrants code is compiled **with** RTTI enabled and subclasses LLVM types (e.g., `llvm::FunctionPass`, `llvm::ModulePass`). The C++ runtime needs `typeinfo` for base classes to support `dynamic_cast` and `typeid` on derived classes — but those base-class symbols are missing from LLVM.

### Failed Approach: Per-File `-fno-rtti`

The initial attempt was to add `-fno-rtti` to individual source files that subclass LLVM types:

- `llvm_context.cpp`
- `codegen_llvm.cpp`
- `jit_amdgpu.cpp`
- `amdgpu_device_test.cpp`

**This failed** because these files transitively include Quadrants headers (`ir.h`, `serialization.h`, `dict.h`, `type.h`, etc.) that use `dynamic_cast` and `typeid`. Compiling those headers with `-fno-rtti` causes errors like:

```
error: use of typeid requires -frtti
error: cannot use dynamic_cast with -fno-rtti
```

### Successful Approach: Weak RTTI Stub File

Created a **C source file** (`llvm_rtti_stub.c`) that provides the missing `typeinfo` symbols using the Itanium C++ ABI layout, with **weak linkage**:

| Symbol | Class | Type |
|--------|-------|------|
| `_ZTIN4llvm4PassE` | `llvm::Pass` | Root class (`__class_type_info`) |
| `_ZTIN4llvm15ValueHandleBaseE` | `llvm::ValueHandleBase` | Root class (`__class_type_info`) |
| `_ZTIN4llvm10ModulePassE` | `llvm::ModulePass` | Derived from `Pass` (`__si_class_type_info`) |
| `_ZTIN4llvm12FunctionPassE` | `llvm::FunctionPass` | Derived from `Pass` (`__si_class_type_info`) |
| `_ZTIN4llvm10CallbackVHE` | `llvm::CallbackVH` | Derived from `ValueHandleBase` (`__si_class_type_info`) |

**Why weak linkage?** If LLVM is ever built with RTTI enabled, LLVM's own symbols will override these stubs. The stubs are only used when LLVM omits them.

**Why a `.c` file?** The symbols are plain `void*` arrays. Using C avoids any C++ name-mangling complications — the symbol names are written out explicitly as they appear in the Itanium ABI.

### Files Changed

| File | Change |
|------|--------|
| `quadrants/runtime/llvm/llvm_rtti_stub.c` | **New file** — provides weak typeinfo symbols |
| `quadrants/runtime/llvm/CMakeLists.txt` | Added `llvm_rtti_stub.c` to `target_sources` |
| `cmake/QuadrantsCore.cmake` | Reverted — removed `LLVM_NO_RTTI_FLAG` logic |
| `quadrants/codegen/llvm/CMakeLists.txt` | Reverted — removed per-file `-fno-rtti` |
| `quadrants/runtime/amdgpu/CMakeLists.txt` | Reverted — removed per-file `-fno-rtti` |
| `cmake/QuadrantsTests.cmake` | Reverted — removed per-file `-fno-rtti` |

---

## Quick Start: Building Quadrants with ROCm LLVM

```bash
# 1. Install system dependencies
sudo apt install -y xz-utils zlib1g-dev

# 2. Set LLVM_DIR to ROCm's LLVM CMake config directory
export LLVM_DIR=/opt/rocm/llvm/lib/cmake/llvm

# 3. (Optional) Set the Clang compiler from ROCm
export CLANG_EXECUTABLE=/opt/rocm/llvm/bin/clang

# 4. Build
cd /root/quadrants
python ./build.py wheel
```

---

## Summary Table

| # | Issue | Root Cause | Solution |
|---|-------|-----------|----------|
| 1 | `LLVM_DIR` overwritten | `llvm.py` always downloads generic LLVM | Check for existing valid `LLVM_DIR` first |
| 2 | `xz` not found | Missing system package | `apt install xz-utils` |
| 3 | `ZLIB::ZLIB` not found | Missing dev headers | `apt install zlib1g-dev` |
| 4 | `nvvm_barrier_cta_red_*` not found | NVPTX backend absent in ROCm LLVM | `#ifdef QD_WITH_CUDA` guards |
| 5 | `typeinfo for llvm::*` undefined | ROCm LLVM built without RTTI | Weak typeinfo stub in `llvm_rtti_stub.c` |
