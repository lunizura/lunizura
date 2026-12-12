<div align="center">
  <img src="assets/header.svg?v=8" width="100%" alt="lunizura: Relativistic Crimson Singularity" />
</div>

## About

Undergraduate Computer Science student at **Universitas Sebelas Maret (UNS)** focused on **cybersecurity, reverse engineering, systems programming (C / C++20), game modification, Windows process internals, and binary asset pipelines**.

Driven by understanding software below the abstraction layer—from reversing undocumented binary file formats and inspecting live Win32 memory structures to building zero-dependency C++20 engines, standalone glTF 2.0 compilers, and civic open-data tools, also because of hobby.


---

## Zero-Dependency Binary, Reverse Engineering & 3D Toolkit

| Tool | Focus | Live Demo | Release |
| :--- | :--- | :---: | :---: |
| [`glbdiff`](https://github.com/lunizura/glbdiff) | Semantic diff, CI budget gate, Git `textconv` & 3D HTML5 inspector for glTF/GLB assets | [Live Demo](https://lunizura.github.io/glbdiff/) | [`v0.1.0`](https://github.com/lunizura/glbdiff/releases/tag/v0.1.0) |
| [`patchradar`](https://github.com/lunizura/patchradar) | PE32+/ELF64 semantic binary patch differ, 1-day CVE triage & SARIF 2.1.0 gate | [Live Demo](https://lunizura.github.io/patchradar/) | [`v0.1.0`](https://github.com/lunizura/patchradar/releases/tag/v0.1.0) |
| [`wirespec`](https://github.com/lunizura/wirespec) | PCAP/PCAPNG protocol RE -> Wireshark Lua, Kaitai `.ksy` & C++20 dissectors | [Live Demo](https://lunizura.github.io/wirespec/) | [`v0.1.0`](https://github.com/lunizura/wirespec/releases/tag/v0.1.0) |
| [`codecforge`](https://github.com/lunizura/codecforge) | Infer unknown binary formats -> round-trip-verified Python, C++20 & Kaitai codecs | [Live Demo](https://lunizura.github.io/codecforge/) | [`v0.1.0`](https://github.com/lunizura/codecforge/releases/tag/v0.1.0) |
| [`dllshim`](https://github.com/lunizura/dllshim) | NONAME/DATA-safe x64 Windows proxy DLLs & Win64 C++20 live JSONL API tracers | [Live Demo](https://lunizura.github.io/dllshim/) | [`v0.1.0`](https://github.com/lunizura/dllshim/releases/tag/v0.1.0) |
| [`structforge`](https://github.com/lunizura/structforge) | PE64/ELF64 RTTI & VTable harvester, heap-dump struct recovery & C++20 SDKs | [Live Demo](https://lunizura.github.io/structforge/) | [`v0.1.0`](https://github.com/lunizura/structforge/releases/tag/v0.1.0) |
| [`sigforge`](https://github.com/lunizura/sigforge) | Compiler-resilient x86-64 AOB signature synthesis & AVX2 C++20 scanners | [Live Demo](https://lunizura.github.io/sigforge/) | [`v0.1.0`](https://github.com/lunizura/sigforge/releases/tag/v0.1.0) |

---

## Featured Engineering Projects

### [glbdiff: Zero-Dependency glTF 2.0 Semantic Diff, CI Budget Gate & 3D Inspector](https://github.com/lunizura/glbdiff) · [Live Demo](https://lunizura.github.io/glbdiff/)
> **Stack:** Python 3.10+ (Zero Dependencies) • Khronos glTF 2.0 Binary Parser • HTML5 Canvas 3D • Pytest (28 Tests)

A semantic diff tool, breaking-change detector, Git `textconv` driver, CI budget gate, and offline dual-canvas 3D inspector for `.glb`/`.gltf` assets (`v0.1.0`):
- **Pure-Stdlib Binary glTF 2.0 Engine:** Parses GLB chunks, strided/interleaved vertex accessors, 4x4 column-major TRS world AABBs, skin hierarchies, animation clips, and embedded PNG/JPEG/WebP/KTX2 headers with zero runtime dependencies.
- **Breaking-Change & CI Policy Gate:** Automatically catches 100x meter/centimeter scale shifts, removed/reparented skeleton joints, dropped UVs/morph targets/clips, alpha-mode regressions, and triangle/VRAM budget spikes (`exit 0/1/2`).
- **Offline Dual-Canvas 3D Diff Inspector:** Generates zero-CDN dark-mode HTML5 reports with lockstep orbit/zoom, auto-fit scale toggles, rig bone overlays, and optional BYOK PR summaries (heuristic, Gemini Interactions `2026-05-20`, OpenAI, Ollama).

---

### [patchradar: Semantic PE32+/ELF64 Binary Patch Differ & 1-Day CVE Triage](https://github.com/lunizura/patchradar) · [Live Demo](https://lunizura.github.io/patchradar/)
> **Stack:** Python 3.10+ (Zero Dependencies) • x86-64 ILD • SARIF 2.1.0 • Pytest (33 Tests)

A Git `textconv` driver, silent vulnerability-patch hunter, and standalone HTML5 side-by-side disassembly diff inspector (`v0.1.0`):
- **Relocation-Normalized IR:** Decodes PE32+ & ELF64 sections and normalizes `E8` calls, IAT/PLT thunks, and string xrefs for **0% relocation noise** on untouched shifted functions.
- **Silent 1-Day CVE Triage:** Flags replaced unsafe sinks (`CRITICAL`), bounds/integer-overflow guards (`HIGH`), and mitigation regressions (`ASLR`, `NX`, `CFG`, `/GS`) with CI SARIF 2.1.0 gating.

---

### [wirespec: Zero-Dependency PCAP/PCAPNG Protocol RE & Dissector Compiler](https://github.com/lunizura/wirespec) · [Live Demo](https://lunizura.github.io/wirespec/)
> **Stack:** Python 3.10+ (Zero Dependencies) • Kaitai `.ksy` • Wireshark Lua • C++20 `std::span` • Pytest (30 Tests)

Reconstructs wire protocols from `.pcap`/`.pcapng` captures, proves framing resilience via a 3-Gate 100-trial TCP fuzzer, and compiles Wireshark `.lua` (`dissect_tcp_pdus`), `#pragma once` C++20 zero-copy dissectors, Python `StreamFramer`s, and interactive HTML5 packet waterfalls (`v0.1.0`).

---

### [codecforge: Autonomous Binary Format RE Synthesizer & Multi-Target Codec Compiler](https://github.com/lunizura/codecforge) · [Live Demo](https://lunizura.github.io/codecforge/)
> **Stack:** Python 3.10+ • C++20 / Python / Kaitai Struct (`.ksy`) Codegen • Pytest (51 Tests)

An autonomous, round-trip-verified binary format reverse-engineering synthesizer, code generator, and visual byte-map inspector (`v0.1.0`):
- **Differential Byte-Stream Probing:** Aligns invariant vs. shifted byte regions across 2+ unknown binary samples via Shannon entropy profiling, monotonic `SequenceMatcher` anchors, length-prefix probing, and trailer CRC32 detection.
- **3-Gate Anti-Cheat Verification Oracle:** Enforces bit-exact `encode(decode(x)) == x` round-trips, anti-passthrough entropy/magic coverage guards, and semantic mutation fuzzing across `length_of`, `count_of`, and `crc32_of` relations (offline heuristic or BYOK LLM self-healing loop).
- **Multi-Target Code Generation:** Compiles verified `CodecSpec` schemas into zero-dependency Python 3.10+ modules, single-header `#pragma once` C++20 codecs, Kaitai Struct (`.ksy`) specs, and standalone dark-mode HTML5 hex-map reports.

---

### [digital-works-compiler: Digital Works (`.dwm`) Binary Spec & Circuit Compiler](https://github.com/lunizura/digital-works-compiler)
> **Stack:** Python 3.10+ (Zero Dependencies) • Delphi VCL Binary RE • Pytest (226 Tests)

A reverse-engineered byte-level specification and pure-Python schematic compiler for Digital Works 3.0 `.dwm` files:
- **Proprietary Format Specification (`DWM_FORMAT.md`):** Documented Borland Delphi VCL `TWriter`/`TSerializeWriter` object-graph streams (`04 dd c4 22 00` header) from 20 calibration seed circuits.
- **Orthogonal Manhattan Wire Router & ASCII Preview:** Computes exact pin offsets, routes 90-degree Z/L channels, and previews circuits directly in the terminal.
- **Multi-Tier Verification:** 226 automated tests across Python `3.10–3.13` covering E2E circuits and white-box adversarial invariants.

---

### [uma-chibi-re: Umamusume Chibi 3D RE & glTF 2.0 Pipeline](https://github.com/lunizura/uma-chibi-re)
> **Stack:** Python 3.10+ • NumPy • UnityPy • C-FFI (`sqlite3mc_x64.dll`) • glTF 2.0 • CustomTkinter

An offline reverse-engineering suite and modular `.glb` extraction studio for game client archives:
- **AES-256-CBC SQLite Decryption:** Decrypts local `meta` catalogs via C-FFI bindings to SQLite3MultipleCiphers.
- **Vectorized Rolling XOR Engine:** NumPy-accelerated 88-byte keystream decryption (**73.8x speedup**, 19.4 ms per 5 MB bundle).
- **Standalone Binary glTF 2.0 Compiler:** Serializes buffers, accessors, skeletal nodes, and alpha-blended facial submeshes into Khronos-compliant `.glb` containers with a portable Windows studio executable (`v1.1.0`).

---

### [omnisbelli: Zero-Dependency C++20 Planetary Siege Engine](https://github.com/lunizura/omnisbelli)
> **Stack:** Modern C++20 • CMake • Win32 DIB Software Rasterizer • Clang ASan/UBSan

A macro-scale planetary attrition simulator and retro 640×360 software-rendered command cogitator:
- **Lanchester & Monte Carlo Combat Engine:** Simulates 100M+ entities via Square vs. Linear chokepoint attrition, synaptic cohesion graphs, munitions depletion, and 9 pluggable `IFactionRuleModule` rule engines.
- **Custom Software Pixel Pipeline:** Zero-dependency Win32 DIBSection framebuffer with Bayer 4×4 dithering, embedded bitmap glyphs, CRT scanline shaders, and integer nearest-neighbor scaling.
- **Cross-Platform Verified:** 34 C++20 engine test suites verified under both MSVC (Windows) and Clang ASan+UBSan (Ubuntu).

---

### [fm26-stat-modifier: Football Manager 26 Memory Engine & Tactical Scout](https://github.com/lunizura/fm26-stat-modifier)
> **Stack:** Python 3.10+ • Win32 API (`ReadProcessMemory` / `WriteProcessMemory`) • Zstandard • CustomTkinter

A live Windows process memory editor and `.fm` save-stream parser for Football Manager 26:
- **Runtime Struct Resolution:** Scans `ACTUAL_PLAYER@db` C++ objects in `fm.exe` to read/patch 54 attributes (`+0x15F`, 1–20 ↔ 5–100 internal scale), CA/PA, and positional ratings.
- **Fast Zstandard Indexing:** Decompresses `.fm` save streams indexing 46,500+ players and 988,000+ dictionary names in `<0.15s` for instant name-only lookup.

---

## Additional Desktop, Systems & Web Projects

| Repository | Stack | Highlights | Links |
| :--- | :--- | :--- | :---: |
| [`marrow-kiroween`](https://github.com/lunizura/marrow-kiroween) | TypeScript • React | 450 LOC pure-TS collaborative kernel powering 3 live multi-user AI worlds (Kiroween 2026) | [Live Demo](https://marrow-kiroween.vercel.app) |
| [`vaultbrief`](https://github.com/lunizura/vaultbrief) | TypeScript • Firebase AI | Zero-leak hybrid document review studio (Chrome Gemini Nano 4 + `gemini-4-hydrogen`) | [Live Demo](https://vaultbrief-b2ea7.web.app) |
| [`prismvault`](https://github.com/lunizura/prismvault) | TypeScript • Devvit • Redis | Daily 6x6 laser & prism optical puzzle built natively for Reddit | [Repo](https://github.com/lunizura/prismvault) |
| [`discord-wordle-destroyer`](https://github.com/lunizura/discord-wordle-destroyer) | C99 • Raylib 6.0 | 120 FPS frosted-glass Wordle solver using Shannon entropy & procedural C audio (`v1.0.1`) | [Release](https://github.com/lunizura/discord-wordle-destroyer/releases) |
| [`c-midterm-arena`](https://github.com/lunizura/c-midterm-arena) | C99 • HTML5/JS | Interactive CS101 C exam trap debugger (100 traps, visual memory stepper, CLI + Desktop + Web) | [Live Demo](https://lunizura.github.io/c-midterm-arena/) |
| [`minecraft-mod-menu`](https://github.com/lunizura/minecraft-mod-menu) | Python • NBT • CTk | Lossless binary NBT save editor, God-item forge & Hardcore reviver for Minecraft 26.x / 1.21 | [Release](https://github.com/lunizura/minecraft-mod-menu/releases) |
| [`stardew-mastermenu`](https://github.com/lunizura/stardew-mastermenu) | Python • XML/WGS | Stardew Valley 1.6+ save control suite supporting Steam, GOG & Xbox Game Pass `containers.index` | [Release](https://github.com/lunizura/stardew-mastermenu/releases) |
| [`gacha-builder-api-learninglabs`](https://github.com/lunizura/gacha-builder-api-learninglabs) | Flask • PostgreSQL | 14-table relational REST API on Vercel + Supabase with interactive SPA dashboard & 42 tests | [Live UI](https://gacha-builder-api-learninglabs.vercel.app/ui) |

---

## Technical Skills & Toolchain

| Domain | Technologies & Tools |
| :--- | :--- |
| **Languages** | Python, C++20, C (C99), TypeScript, JavaScript, SQL, PowerShell |
| **Systems & Reverse Engineering** | Win32 API, PE32+ / ELF64, Windows Internals, Process Memory Analysis, Binary Format RE, PCAP / Wireshark Lua, Kaitai Struct, Ghidra SRE, x64dbg, Cheat Engine |
| **3D Graphics & Rendering** | glTF 2.0 Binary Compilation, Software Rasterization, Raylib, Unity Asset Extraction, Blender |
| **Engineering & Tooling** | CMake, GitHub Actions CI, SARIF 2.1.0, Clang ASan/UBSan, Pytest/Unittest, Ruff, Flask, PostgreSQL, Git |

---

## Open Data & Civic Tools

Open educational datasets and interactive admissions explorers for Indonesian higher education (SNBP / SNBT / Mandiri):

| Repository | Scope | Live Explorer |
| :--- | :--- | :---: |
| [`keketatan-univ-indonesia`](https://github.com/lunizura/keketatan-univ-indonesia) | Top 50 PTN & PTS selectivity leaderboard & choice-portfolio risk simulator (ID / EN) | [Live Demo](https://lunizura.github.io/keketatan-univ-indonesia/) |
| [`ui-prodi-directory`](https://github.com/lunizura/ui-prodi-directory) | Universitas Indonesia study programs, quotas, and accreditation dataset | [Live Demo](https://lunizura.github.io/ui-prodi-directory/) |
| [`itb-prodi-directory`](https://github.com/lunizura/itb-prodi-directory) | Institut Teknologi Bandung TPB admission models & school accreditations | [Live Demo](https://lunizura.github.io/itb-prodi-directory/) |
| [`ugm-prodi-directory`](https://github.com/lunizura/ugm-prodi-directory) | Universitas Gadjah Mada academic directory, degree levels, and intake matrix | [Live Demo](https://lunizura.github.io/ugm-prodi-directory/) |
| [`uns-prodi-directory`](https://github.com/lunizura/uns-prodi-directory) | Universitas Sebelas Maret program accreditation & entrance capacity records | [Live Demo](https://lunizura.github.io/uns-prodi-directory/) |

---

<div align="center">
  <img src="assets/footer.svg?v=3" width="100%" alt="lunizura Crimson Horizons" />
</div>
