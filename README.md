# PS5 Vulkan & SDK Suite

**Complete open-source graphics, platform, and homebrew development stack for PlayStation 5 (FW 1.00–14.42) — uniting C/C++/Rust `PS5_PayloadSDK`, native Vulkan 1.4 RADV (`PS5_Vulkan`), and 51+ hardware-proven 4K/Ray-Tracing templates (`PS5_VulkanTemplate`).**

🌐 **Interactive Portal (9 languages, diagrams, firmware matrix & copyable playbooks):** https://renan-marcel.github.io/ps5-vulkan-suite/  
🤖 **Companion AI Automation Ecosystem:** [PS5 MCP Suite](https://renan-marcel.github.io/ps5-mcp-suite/)

---

## The 3-Layer Stack

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│  03 · TITLES, SAMPLES & UI KIT — PS5_VulkanTemplate (rust-v1.5.1 / C++ & RS) │
│  • new-title.py one-command title generator  • 51+ 4K Samples (PBR, Mesh, RT)│
│  • 21 UI Designs · 30 Themes · 99 Components · 67 Sounds · 4 AI Agent Skills │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       ▼ Vulkan 1.4 / 1.1 API
┌──────────────────────────────────────────────────────────────────────────────┐
│  02 · NATIVE GPU DRIVERS — PS5_Vulkan (RADV Mesa 26.2.0 + ps5vk)             │
│  • Vulkan 1.4 (RADV + ACO + NIR) · 1,569,390 Khronos CTS Pass / 0 Fail       │
│  • PS5 Winsys (CLFLUSHOPT + Kick Thread) · VideoOut 4K 120Hz HDR10 WSI       │
│  • Rust Reference 1.0.0 (256/256 + 384/384 readbacks) · 3,000-Frame Bench    │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       ▼ libps5platform.a · CRT · Dynamic .sprx
┌──────────────────────────────────────────────────────────────────────────────┐
│  01 · SDK & PLATFORM LAYER — PS5_PayloadSDK (v1.7.2 / v1.7.3 · FW 1.00–14.42)│
│  • C/C++ & Rust no_std workspace (ps5-platform + ps5-sys + 25 Rust examples) │
│  • 8-thread Direct-Memory Heap · JIT exec/shm · AGC/VideoOut · DualSense Mic │
│  • 195-Step Hardware Test Suite (PPSA99516.zip + suite.elf)                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Repositories

| Layer | Repository | Version | Highlights | Portal / Docs |
| :---: | :--- | :---: | :--- | :--- |
| **01 · SDK** | [renan-marcel/PS5_PayloadSDK](https://github.com/renan-marcel/PS5_PayloadSDK) | `v1.7.2` / `v1.7.3` | C/C++/Rust `no_std` SDK, `libps5platform.a`, FW `1.00–14.42` CRT offsets, 25 Rust examples, 195-step test suite (`PPSA99516`) | [Docs](https://renan-marcel.github.io/PS5_PayloadSDK/) |
| **02 · Driver** | [renan-marcel/PS5_Vulkan](https://github.com/renan-marcel/PS5_Vulkan) | `RADV 1.4` / `Rust 1.0.0` | Mesa 26.2.0 RADV Vulkan 1.4 + HDR10 WSI + `ps5vk` Vulkan 1.1, **1.56M CTS pass / 0 fail**, Rust ref & 3,000-frame benchmarks | [Docs](https://renan-marcel.github.io/PS5_Vulkan/) |
| **03 · Template** | [renan-marcel/PS5_VulkanTemplate](https://github.com/renan-marcel/PS5_VulkanTemplate) | `rust-v1.5.1` | `new-title.py` generator, **51+ 4K samples** (16 C++/Rust + 15 Advanced Rust + 12 Ray/Path Tracing + 8 HW Benchmarks), 21 UI designs, 30 themes, 4 agent skills | [Docs](https://renan-marcel.github.io/PS5_VulkanTemplate/) |

## Quick Start

```bash
# 1. Clone the template & bootstrap PS5_Vulkan + PS5_Mesa + PS5_PayloadSDK
git clone https://github.com/renan-marcel/PS5_VulkanTemplate.git
cd PS5_VulkanTemplate
ps5/tools/bootstrap.sh --check
ps5/tools/bootstrap.sh

# 2. Generate a new PS5 Vulkan title (3D starter or UI design)
python3 ps5/tools/new-title.py ../PS5_MyGame --title-id PPSA99121 --name "My Game"
python3 ps5/tools/new-title.py ../PS5_MyApp  --title-id PPSA99122 --name "My App" --ui neon

# 3. Build, deploy to console, and run automated 300-frame verification
cd ../PS5_MyGame
ps5/tools/build.sh && ps5/tools/deploy.sh && ps5/tools/run.sh
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for deep technical details and the interactive portal at **https://renan-marcel.github.io/ps5-vulkan-suite/**.

## License & Disclaimer

Open-source homebrew ecosystem (GPL-3.0-or-later / MIT per upstream component; no Sony proprietary SDK, firmware, keys, or system modules are included). Not affiliated with Sony Interactive Entertainment.
