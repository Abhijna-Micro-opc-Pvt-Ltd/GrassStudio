#  Grass Studio (Beta v1.0.2)

**Zero-Bloat Edge AI Workstation, Local LLM Testing Workbench & Autonomous Data Processing Suite**

[![Built with Rust](https://shields.io)](https://rust-lang.org)
[![Framework Tauri](https://shields.io)](https://tauri.app)
[![WebAssembly](https://shields.io)](https://webassembly.org)
[![Platform](https://shields.io)](#supported-silicon--platforms)


Engineered by **[Abhijna Micro](https://www.abhijnamicro.com)** on a memory-safe **Rust & Tauri** foundation, **Grass Studio** delivers instant startup, low RAM overhead on constrained edge Single-Board Computers (SBCs), and seamless local LLM orchestration across Linux, Windows, and embedded platforms [0.1.1].

> **Note:** This repository hosts official binary releases (`.deb`, `.exe`), version changelogs, and public issue tracking for **Grass Studio** [0.1.1].

---

## 📑 Table of Contents

- [Overview & Architecture](#overview--architecture)
- [Core Capabilities](#core-capabilities)
  - [Local LLM & Agentic AI Workflows](#1-local-llm--agentic-ai-workflows)
  - [Local Data Extraction & AI Presentation](#2-local-data-extraction--ai-presentation)
  - [Native Embedded Linux Execution](#3-native-embedded-linux-execution)
  - [Sarvam.ai Voice & DisplayBoard](#4-sarvamai-voice--displayboard)
- [Industry Use Cases & Kiosk Deployments](#industry-use-cases--kiosk-deployments)
- [Supported Silicon & Platforms](#supported-silicon--platforms)
- [Download & Installation](#download--installation)
- [Reporting Issues & Feedback](#reporting-issues--feedback)
- [Abhijna Micro Ecosystem](#ijna-micro-ecosystem)
- [Enterprise Customization & Contact](#enterprise-customization--contact)

---

## 🚀 Overview & Architecture

Unlike heavy Electron-based desktop tools that consume gigabytes of RAM, Grass Studio is built from the ground up using **Rust**, **Tauri**, **WebAssembly (WASM)**, and modern **HTML5/CSS** [0.1.1].

* **🦀 Memory-Safe Rust Core:** Deterministic, high-throughput backend processing with zero garbage-collection pauses [0.1.1].
* **⚡ Lightweight Tauri Framework:** Uses native OS webviews to keep binary sizes small and memory footprints minimal [0.1.1].
* **🕸 WebAssembly (WASM) Acceleration:** Near-native compute performance inside the UI layer for responsive data visualization and rendering [0.1.1].
* **🔒 Zero Telemetry & Offline-First:** Designed for air-gapped environments, privacy-compliant kiosks, and local-first AI workflows [0.1.1].

---

## 🧠 Core Capabilities

### 1. Local LLM & Agentic AI Workflows
Connect effortlessly to local inference servers or bring your own cloud keys without vendor lock-in [0.1.1]:
* **Local Model Servers:** Native integration with **Ollama** and **LM Studio** endpoints [0.1.1].
* **BYOK Cloud APIs:** Flexible support for **OpenAI**, **Anthropic Claude**, **Google Gemini**, **Groq**, and **OpenRouter** [0.1.1].
* **Autonomous Pipelines:** Chain multi-step agentic workflows for document analysis, summarization, and automated task execution with zero telemetry [0.1.1].

### 2. Local Data Extraction & AI Presentation
Turn raw local documents into interactive visual presentations completely offline or with hybrid media [0.1.1]:
* **Rust-Accelerated Ingestion:** Parse and extract structured insights from local **PDFs** and **PowerPoint (`.pptx`)** decks at native speed [0.1.1].
* **Rich Media Mixing:** Enrich extracted content with creative assets from **Stability AI**, **Pollinations**, and **Canva** [0.1.1].
* **Automated Presentations:** Generate and launch dynamic AI-driven slideshows directly from extracted source material [0.1.1].

### 3. Native Embedded Linux Execution
Engineered specifically to thrive on resource-constrained edge hardware [0.1.1]:
* **Multi-Architecture Support:** Runs smoothly on **x86_64**, **ARM64**, and **RISC-V** embedded Linux boards [0.1.1].
* **Minimal Footprint:** Low CPU and RAM utilization ensures smooth UI rendering even on fanless industrial panels and compact SBCs [0.1.1].

### 4. Sarvam.ai Voice & DisplayBoard
Built-in voice interaction and multi-mode kiosk presentation capabilities [0.1.1]:
* **Regional Voice AI:** Hands-free voice-to-text dictation and natural text-to-voice playback powered by **Sarvam.ai** [0.1.1].
* **Multi-User Local Profiles:** Manage isolated local user workspaces on shared terminals [0.1.1].
* **DisplayBoard Modes:** Switch seamlessly between interactive workstation mode, **Fullscreen Slideshows**, and **Split-Screen Kiosk Displays** [0.1.1].

---

## 🏭 Industry Use Cases & Kiosk Deployments

Grass Studio adapts to both desktop engineering workflows and dedicated commercial/industrial kiosk terminals [0.1.1]:

| Industry / Domain | Key Capabilities & Deployment Workflow |
| :--- | :--- |
| **🎂 Workplace HR & Celebration Boards** | Local employee profiles on shared office kiosks; team members type or dictate birthday/anniversary wishes via Sarvam.ai, attach AI artwork, and broadcast via **DisplayBoard Fullscreen Slideshows** on lobby TVs [0.1.1]. |
| **🏭 Industrial Automation & Operator HMIs** | Offline operator terminals on rugged Embedded Linux panels for local SOP document extraction, voice-assisted fault logging, and live split-screen telemetry boards [0.1.1]. |
| **🏥 Healthcare & Clinic Kiosks** | Privacy-compliant patient intake, multilingual voice-guided instructions via Sarvam.ai, and automated waiting-room educational slideshows with zero cloud data exposure [0.1.1]. |
| **🎓 Education, Labs & Wayfinding** | Moderated local AI workstations for student labs paired with interactive campus bulletin boards and automated event feedback kiosks [0.1.1]. |
| **🛍 Retail, Hospitality & Smart Signage** | Subscription-free split-screen digital menus, promotional slideshows, and voice-enabled customer feedback stations replacing recurring SaaS fees [0.1.1]. |
| **🔬 Local LLM Testing & Benchmarking** | Evaluate quantized open-weight models (**Llama**, **Qwen**, **Mistral**, **Gemma**) on target x86_64, ARM64, or RISC-V hardware against real documents and prompts [0.1.1]. |

---

## 🔌 Supported Silicon & Platforms

Grass Studio and Abhijna Micro's embedded Linux stack support a broad range of desktop and industrial silicon architectures [0.1.1]:

* **Desktop & Workstation:** Linux (`x86_64` `.deb`), Windows (`x86_64` `.exe`) [0.1.1]
* **Industrial & Edge SoCs:**
  * **TI Sitara**
  * **NXP i.MX**
  * **Renesas**
  * **STM32MP**
  * **NVIDIA Jetson**
  * **AMD / Xilinx Zynq & Versal**
  * **Raspberry Pi**
  * **Rockchip**
  * **Allwinner** [0.1.1]

---

## ⬇️ Download & Installation

Pre-compiled binaries for **Grass Studio (Beta v1.0.2)** are available in the **[Releases](../../releases)** section of this repository [0.1.1].

### Linux (Debian / Ubuntu / Embedded ARM64)
1. Navigate to the **[Latest Release](../../releases/latest)** page.
2. Download the `.deb` package matching your architecture (`amd64` or `arm64`).
3. Install via terminal:
   ```bash
   sudo dpkg -i grass-studio_1.0.2_*.deb
   sudo apt-get install -f
# GrassStudio
Grass  Studio   rust based AI  application suite  developed  for   Workflow erminal
