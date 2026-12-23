<!--
------------------------------------------------------------------------------
File:        README.md
Description: Official GitHub Profile README for Marc F. Crusan — Founder & Chief Systems Architect of Crusan & Co. and Creator of AxisOS™.
Author:      Marc F. Crusan (MFC) / Crusan & Co. w/ PP & AGY (AXEL)
Date:        2026111502
Version:     v2.4.2-Silicon
------------------------------------------------------------------------------
-->
<!-- 202612231156 (MFC/AGY) Consolidated Printify merch onto single green-padlock storefront https://axisos.printify.me/ (53 live items; retired crusan.printify.me). -->
<!-- 202612222135 (MFC/AGY) Switched storefront link from retail.crusan.net (unbonded subdomain cert) to valid-SSL https://crusan.net/retail/ (HTTP/2 200, CN=crusan.net valid through Jun 2027). -->
<!-- 202612221817 (MFC/AGY) Updated Published Books table to ALL 15 live Amazon KDP ASINs (Complete Volumes 1-12: added Vol. 8 B0HVZNLM49, Vol. 9 B0HVZY4NHS, Vol. 10 B0HX7Z18QR, Vol. 11 B0HX771L9N; corrected Vol. 3 B0HSP1ZXKX, Vol. 7 B0HTBD75TK, Coloring Book Ed. 2 B0HVR2VRXT) and updated Midnight Run to 20 live badges. -->
<!-- 202612191946 (MFC/AGY) Refreshed Published Books & Availability section to all 11 live Amazon print editions (adding Vol. 6 B0HTD6T1PF, Vol. 7 B0HSP1ZXKX, The Young Builders Encyclopedia B0HVKMYQF3, and Coloring Book Ed. 2 Unified Cast), updated dateTS to %Y%m%d%H%M, and linked retail.crusan.net, real bench hardware (/kits/), and Arcade/Roblox. -->
<!-- 2026120101 (MFC/AGY) Expanded Published Books & Availability section to list every live AxisOS™ print edition (Vols 1-5, 12, Command Ref, Coloring Book), all 6 Build IT books, Half-Pint Firefox Add-on, GZ Monthly comics, and owned storefronts. -->
<!-- 2026111502 (MFC/AGY) Restored hidden comment header block so GitHub Markdown renders cleanly without H1 header lines. -->
<!-- 2026111501 (MFC/AGY) Calibrated shipping vs. planned availability and added GitHub Sponsors link. -->
<!-- 2026110901 (MFC/PP/AGY) Upgraded GitHub Profile README to Crusan & Co. / AxisOS™ v2.0.0-Silicon standard. -->

# Marc F. Crusan (`@mcrusan`)
### **Founder & Chief Systems Architect — Crusan & Co. // Creator of [AxisOS™](https://axisos.pro)**
> **30+ yrs exp. ([see Bio](./BIO.md)) | Former U.S. Army Infantry SSG (`11B3G`). Founder, Crusan and Company (Crusan & Co.) — building AxisOS™, a distributed micro-enterprise solution. Updated: `202612221817`**

[![AxisOS™: HONEST • AUDITABLE • OWNED](https://img.shields.io/badge/AxisOS%E2%84%A2-HONEST%20%E2%80%A2%20AUDITABLE%20%E2%80%A2%20OWNED-brightgreen.svg)](https://axisos.pro)
[![Architecture: Freestanding C99 & Bare-Metal Silicon](https://img.shields.io/badge/Stack-Freestanding%20C99%20%E2%80%A2%20ARM64%20%E2%80%A2%20RP2350-blue.svg)](https://axisos.pro)
[![Company: Crusan & Co.](https://img.shields.io/badge/Enterprise-Crusan%20%26%20Co.-gold.svg)](https://crusan.net)
[![Sponsor @mcrusan](https://img.shields.io/badge/Sponsor-%40mcrusan-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/mcrusan)

- **Enterprise:** **[Crusan & Co.](https://crusan.net)**
- **Flagship Platform:** **[AxisOS™](https://axisos.pro)** (*U.S. Trademark Application Serial No. `99878469`*)
- **Sponsor Open-Source R&D:** **[github.com/sponsors/mcrusan](https://github.com/sponsors/mcrusan)**
- **Contact:** `marc@crusan.net`
- **Full Background:** **[Read BIO.md](./BIO.md)**
- Doh! Just call me the Homer Simpson of the computer world... A moment of brilliance followed by a lifetime of idiocy.
---

## 🛠️ What We Build at Crusan & Co.

After more than three decades building, securing, and operating mission-critical military, government, and enterprise systems—from the U.S. Army (`11B3G` Staff Sergeant, United Nations Command Security Force & War Fighter automation) to supervising multi-datacenter operations for the Alaska Legislative Affairs Agency—I founded **Crusan & Co.** to build systems the way they ought to be built: from first principles, grounded in real hardware state, with zero bloat.

Our flagship platform is **[AxisOS™](https://axisos.pro)**—a deterministic, RAM-resident operating system architecture and embedded micro-node ecosystem (currently in active bare-metal validation) engineered around **Three Inviolable Pillars**:

1. **HONEST**: Systems that know what they don't know. Every diagnostic reads live hardware registers, `/sys`, `/proc`, and physical bus state—never guesswork or synthetic placeholders.
2. **AUDITABLE**: Operations and code you can inspect at every layer—freestanding C99 utilities, direct kernel syscalls (`svc #0` / `syscall`), and deterministic `RAMGAK`-bracketed LPDDR4 RAM execution (leaving boot media unmounted during normal runtime to minimize flash wear and reduce power-loss corruption risk).
3. **OWNED**: Hardware and software you own outright. Designed for local, air-gapped sovereignty across workstations, Raspberry Pi 4 boards, and **RP2350 (Pico 2 W)** / **ESP32-S3** micro-nodes (`Cub`).

---

## 📂 Featured Public Repositories & Ecosystem Layers

| Repository | Layer | Description |
| :--- | :--- | :--- |
| **[`AxisOS_Flasher`](https://github.com/mcrusan/AxisOS_Flasher)** | Bare-Metal Tooling (`C11/POSIX`) | Deterministic pure-C RFC 1055 SLIP & ROM bootloader flasher (`axflash`) for ESP-series micro-nodes with zero Python dependencies |
| **[`AxisOS-Firmware-`](https://github.com/mcrusan/AxisOS-Firmware-)** | Embedded Silicon (`RP2350 / C11`) | Bare-metal `NO_SYS=1` lwIP cooperative scheduler & hardware watchdog firmware for Raspberry Pi Pico 2 W micro-nodes |
| **[`AxisOS-Viewer-Suite`](https://github.com/mcrusan/AxisOS-Viewer-Suite)** | Workbench Inspection (`C / GTK3`) | Dual-pane Hex, Octal, Binary, and ASCII binary inspector with hot-loadable `AxisPluginInfo` shared-object ABI |
| **[`AxisOS-AlexaPlus-Outpost`](https://github.com/mcrusan/AxisOS-AlexaPlus-Outpost)** | Voice & Edge MCP (`Python / C99 Bridge`) | Self-hosted Streamable HTTP Model Context Protocol (MCP) server uniting Alexa+, Fire TV 10-Foot HUD, Ring sensors, and the AxisOS™ Triad |
| **[`AxisOS-Nebula-Engine`](https://github.com/mcrusan/AxisOS-Nebula-Engine)** | Multi-Agent Orchestration | Sovereign multi-agent orchestrator bridging Nebius Token Factory, NVIDIA Nemotron, and the AxisOS™ RAM-resident Triad |
| **[`AxisOS-OmniCare`](https://github.com/mcrusan/AxisOS-OmniCare)** | Omnichannel Edge Control | Unified SMS, RCS, WhatsApp, and Amazon SES conversational control plane bridged to physical AxisOS™ edge nodes |

---

## 📚 *The Pocket Professor's Guide to AxisOS™*, *Build IT* Series & Availability

Browse the complete catalog on **[axisos.pro/store](https://axisos.pro/store/)** or the **[Amazon Author Page (`amazon.com/author/crusan`)](https://www.amazon.com/author/crusan)**:

### Published *AxisOS™* & *Young Builders* Print Editions (15 Live on Amazon — Volumes 1–12 Complete!)
| Edition | Focus | Amazon Link |
| :--- | :--- | :--- |
| ***AxisOS™ Volume 1: The RAID-5 Shelf Guide (Edition 2.a)*** | Two-track RAID-5 shelf guide, DDR4 RAM-boot & `svc #0` syscalls | [`B0H7LX9MNZ`](https://www.amazon.com/dp/B0H7LX9MNZ) |
| ***AxisOS™ Volume 2: Core Architecture*** | Freestanding C99 substrate, bare-metal AArch64 boot & RAMGAK | [`B0HRTDBQ72`](https://www.amazon.com/dp/B0HRTDBQ72) |
| ***AxisOS™ Volume 3: The Defensive Orchestrator*** | 360° Green/Yellow/Red Omnidirectional Zones & Kill Switch containment | [`B0HSP1ZXKX`](https://www.amazon.com/dp/B0HSP1ZXKX) |
| ***AxisOS™ Volume 4: The Micro-Enterprise Kit*** | Self-owned local-first micro-enterprise nodes & zero-subscription LANs | [`B0HSLDD412`](https://www.amazon.com/dp/B0HSLDD412) |
| ***AxisOS™ Volume 5: The Storage Pipeline*** | Multi-bay RAID-5 arrays, NFSv4 vaults & power-pull-safe checkpoints | [`B0HSL4RKYY`](https://www.amazon.com/dp/B0HSL4RKYY) |
| ***AxisOS™ Volume 6: PP Oracle Field Manual*** | Local, verifiable, honest workshop helpers without cloud lock-in | [`B0HTD6T1PF`](https://www.amazon.com/dp/B0HTD6T1PF) |
| ***AxisOS™ Volume 7: Network Distributed & Mayor Mesh*** | Shop computers, RP2350 Pico micro-nodes & private family/shop meshes | [`B0HTBD75TK`](https://www.amazon.com/dp/B0HTBD75TK) |
| ***AxisOS™ Volume 8: Micro Enterprise*** | Scaling a home workshop into a self-owned zero-rent micro-enterprise | [`B0HVZNLM49`](https://www.amazon.com/dp/B0HVZNLM49) |
| ***AxisOS™ Volume 9: Silicon Ignition (ROM Boot Contract)*** | Cold silicon power-on, VideoCore handoff, `0x00080000` `boot.S` & RAM ignition | [`B0HVZY4NHS`](https://www.amazon.com/dp/B0HVZY4NHS) |
| ***AxisOS™ Volume 10: The Sovereign Gateway*** | Zero-trust edge gateways, private multi-subnet tunnels & hardware perimeters | [`B0HX7Z18QR`](https://www.amazon.com/dp/B0HX7Z18QR) |
| ***AxisOS™ Volume 11: Universe Summation*** | Unifying RAID vaults, bare-metal nodes, local AI agents & family architecture | [`B0HX771L9N`](https://www.amazon.com/dp/B0HX771L9N) |
| ***AxisOS™ Volume 12: The Complete Works*** | Multi-volume flagship omnibus of the Sovereign Computing Series | [`B0HS72WS3P`](https://www.amazon.com/dp/B0HS72WS3P) |
| ***AxisOS™ Command, AI & Man-Page Reference Manual*** | Operator's desk reference for freestanding `svc #0` tools & `Sov-7½` daemons | [`B0HQFYMR1H`](https://www.amazon.com/dp/B0HQFYMR1H) |
| ***AxisOS™ Kids Coloring & Activity Book (8.5" × 11", Ed. 2)*** | 98-page Unified Cast edition — 40 fine-line plates, 56 puzzles & Diploma | [`B0HVR2VRXT`](https://www.amazon.com/dp/B0HVR2VRXT) |
| ***The Young Builders: Illustrated Encyclopedia (276p Full Color)*** | 19 chapters: binary, electronics, C99, 12 languages, 20 offline creator tools & 28 puzzles | [`B0HVKMYQF3`](https://www.amazon.com/dp/B0HVKMYQF3) |

### *The Build IT 6-Book Series* (*"Don't Rent IT — Build IT."*)
Backed by verified C99 source bundles at **[axisos.pro/build-it](https://axisos.pro/build-it/)**:
1. **Book 1:** *Legacy Games in C*
2. **Book 2:** *Screen Savers in C*
3. **Book 3:** *A Chat Server in C*
4. **Book 4:** *Build FreshStart*
5. **Book 5:** *Birth of an AI* — featuring **Half-Pint (`22 KB` Pure C99)** & the live **[Mozilla-Signed Firefox Add-on](https://addons.mozilla.org/addon/axisos-half-pint-companion/)**
6. **Book 6 (Capstone):** *Build Your Own OS*

### Direct Storefronts, Bench Hardware, Comics, Arcade & Support
- **Official Storefronts:** **[axisos.pro/store](https://axisos.pro/store/)** · **[crusan.net/retail](https://crusan.net/retail/)** · **Comics (`GZ Monthly` Vol. 1 — 12 Issues):** **[axisos.pro/comic](https://axisos.pro/comic/)**
- **Hardware Bench & First-Article Silicon:** **[axisos.pro/kits](https://axisos.pro/kits/)** (*Tri-Brain Deck Rev 1.2, Core-S3 MAX R1.0 & 3D-Printed Enclosure*) · **[Crusan and Company on Tindie](https://www.tindie.com/stores/crusan/)** (inquiries: `marc@crusan.net`)
- **Sovereign Arcade & Roblox:** **[axisos.pro/arcade](https://axisos.pro/arcade/)** · **[Midnight Run (3D Arcade Racer — 20 live badges)](https://www.roblox.com/games/118297983952539)** & *Oregon Coast Cookie Tycoon!* (50 live badges)
- **Unified Printify Merch Studio (53 Live Items · Direct Drop-Ship):** **[AxisOS™ / Crusan and Company Printify (`axisos.printify.me`)](https://axisos.printify.me/)**
- **Support Open-Source R&D:** Sponsor ongoing C99 tooling and documentation via **[GitHub Sponsors (`@mcrusan`)](https://github.com/sponsors/mcrusan)**.

---

**Copyright © 2026 Crusan & Co. (Marc F. Crusan). All Rights Reserved.**  
**AxisOS™** is a trademark of Crusan & Co. (*U.S. Trademark Application Serial No. `99878469`*).
