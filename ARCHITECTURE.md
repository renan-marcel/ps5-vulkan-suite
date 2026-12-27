# Architecture — PS5 Vulkan & SDK Suite

This document describes how **`PS5_PayloadSDK`**, **`PS5_Vulkan`**, and **`PS5_VulkanTemplate`** interlock as a single layered graphics and homebrew development stack for PlayStation 5 (`FW 1.00–14.42`).

## Layer 1 — `PS5_PayloadSDK` (Toolchain, CRT, Platform Layer & Rust `no_std`)

- **Dynamic `.sprx` Linking & CRT (`crt/`):** Resolves exported console symbols at runtime without shipping proprietary Sony libraries. `crt/kernel.c` includes verified kernel offsets across **FW 1.00–14.42** (`v1.7.2` / `v1.7.3` added `14.20–14.42` CRT support for payloads and titles).
- **Platform Layer (`libps5platform.a`):**
  - **Direct-Memory Multi-Arena Heap (`heap.h`):** Up to 8 thread-local `dlmalloc` mspaces backed by PS5 direct memory so parallel shader compilation threads never contend on libc's small private heap.
  - **POSIX / libc Completion (`libc.h`):** Supplies console-missing/restricted routines (`statvfs`, `getaddrinfo`, `memfd_create`, `regex`, C-locale `localeconv` for glTF/JSON parsers, `backtrace`, `*at` family).
  - **GPU / Media / JIT Bridges:** `agc.h`, `videoout.h`, `exec.h` / `shm.h` (executable direct memory for JITs), `microphone.h` (DualSense S16 mono capture), `klog.h`, `ps5_memory_info_query`.
- **Rust Workspace (`rust/`):** `#![no_std]` crates `ps5-platform` and `ps5-sys`, 25 standalone Rust samples, starter/template crates, and the **195-step hardware verification suite** (`PPSA99516.zip` title: 195/195 pass on FW 13.60; `suite.elf` payload: 189/189 pass + 6 N/A).

## Layer 2 — `PS5_Vulkan` (RADV Vulkan 1.4 & `ps5vk` Vulkan 1.1)

- **RADV (`Mesa 26.2.0` via `PS5_Mesa` fork, `-Dradv-winsys=ps5`):**
  - Full **ACO + NIR** shader compiler pipeline running natively on PS5 AMD RDNA2 hardware (handling the GC 10.1.3 fixed-function block beside GFX10.3 shaders).
  - **PS5 Winsys:** Allocates GPU buffers from direct memory, copies command streams into the ring via `sceAgcDriverSubmitDcb`, flushes via `CLFLUSHOPT`, and offloads submission kicks to a dedicated kick thread.
  - **WSI (`VK_KHR_display` on VideoOut):** Registers swapchain buffers with `libSceVideoOut`, flips at vblank up to **3840×2160 @ 120 Hz** with **HDR10** support.
  - **Exclusive On-Disk Pipeline Cache:** Persists compiled pipelines inside `<title>/radv-shader-cache/` keyed by Mesa revision.
  - **Khronos Vulkan 1.4.6.2 CTS Validation:** `1,569,390 PASS`, `0 FAIL` (`full-1` on real PS5 hardware).
- **`ps5vk` (Vulkan 1.1):** Lightweight Mesa-derived Vulkan 1.1 fallback driver selectable via `PS5_VULKAN_DRIVER=ps5vk`.
- **Rust Reference 1.0.0 & Stress Suite:** Verified `256/256` batch + `384/384` readbacks matching lavapipe + 600-frame presentation + 3,000-frame graphics stress benchmarks.

## Layer 3 — `PS5_VulkanTemplate` (Foundation, Generator, 51+ Samples, UI Kit & Skills)

- **Foundation (`base/`, `ps5/`, `rust/`):** Complete title lifecycle (boot, DualSense pad + rumble + light bar, audio, klog, 4K/120Hz presentation, clean shell exit) in both **C++** and **Rust**.
- **One-Command Title Generator (`ps5/tools/new-title.py`):** Generates a ready-to-build `PPSAxxxxx` title from the 3D glTF starter or any of the **21 UI designs** (`--ui <design>`).
- **51+ Hardware-Proven 4K Samples:**
  - **16 Core C++ & Rust Samples** (Starter, glTF, Mipmaps, PBR IBL, Shadow Mapping, Deferred, Bloom, MSAA, Instancing, Indirect Draw, Compute Particles, Bindless Textures, Dynamic Rendering, ImGui, Mesh Shaders, Ray Queries) — all 42/42 C++ title programs passed at **119.9 fps @ 4K**.
  - **15 Advanced Rust Graphics Samples** (250k Compute Cull/LOD, Parallax, Planar Reflections, Water, Terrain Tessellation, SSR, Hi-Z Occlusion, Volumetric Lighting, Reprojection, Temporal Upscaling, Orbital Station, glTF Skinning, SSAO, Cascaded Shadows, Compute Cloth).
  - **12 Rust Ray Tracing & Path Tracing Samples** (RT Pipelines, Materials, Hard/Soft RT Shadows, Reflections, Glass Refractions, RT AO, Dynamic TLAS, Procedural Spheres, Temporal Denoiser, Multi-Bounce GI, Path Tracing).
  - **8 Rust Hardware Diagnostics & Benchmarks** (Memory Stress, Texture Compression, Pipeline Cache, Multithread Recording, Freeze Diagnostic, Frame Pacing 30/40/60, Descriptor Benchmark, Geometry Benchmark) — validated on PS5 Fat FW `13.60` (257 runs, 248/249 reference pictures within 1/255).
- **UI Kit (`PS5_VKHomebrewUI`):** 21 complete designs, 30 themes, 99 widgets, 67 sound effects.
- **AI Agent Integration:** 4 structured skills (`ps5-homebrew`, `ps5-console`, `ps5-porting`, `ps5-release`) + seamless pairing with the [PS5 MCP Suite](https://renan-marcel.github.io/ps5-mcp-suite/).
