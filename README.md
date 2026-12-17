# TC Multilingual Subtitle Localization & Workflow Automation

**Organization:** Translation Commons (TC)  
**Role:** Localization Project Manager & Workflow Developer — Sumia Ferdousee Renesa  
**Project Guidance:** Soeren Eberhardt (Language Digitization Initiative & Advisory, TC)  
**Status:** Completed & Submitted (10 Finalized `.srt` Deliverables)

---

## ⚡ 30-Second Executive Summary

Led the end-to-end multilingual subtitle localization of *Sunuwar* by Dev Kumar Sunuwar (04:42 runtime | 503 source words | 61 content segments) across **English transcription and 9 target languages** (Arabic, Russian, French, Italian, Brazilian Portuguese, Latin American Spanish, Simplified Chinese, German, and Hindi).

Without relying on commercial Localization Management Systems (TMS), I architected a custom **Human-in-the-Loop AI-Assisted Localization Pipeline** inside Google Workspace using **Google Sheets, Google Apps Script, HTML/CSS/JS, and existing Gemini API infrastructure**.

### Key Highlights & Impact
* **Custom Modular Architecture:** Built a 37-column **Transcription Master File** (supporting independent Draft/Review/QA segmentation), nine 18-column **SRT Translation Workspaces**, and a **Central AI Translation Repository** (`Transcription`, `Translation`, `Review`, `Final`).
* **Smart Batch 61 Optimization:** Engineered a language-grouped batch processor on top of TC's existing Gemini API integration—bundling up to **61 segments per primary request** (a **~98.36% theoretical reduction** in primary API calls vs. single-segment runs) with automatic `30 + 31` fallback splitting, retry backoff, and daily quota protection.
* **Integrated HTML/JS Subtitle Preview Player:** Developed an in-sheet video player (Sidebar & Pop-up modes) enabling volunteer linguists to load local `.mp4` files, preview timecode-synced subtitles, navigate segments interactively, and monitor live CPS/CPL limits.
* **Three-Tier Quality Assurance:** Combined automated spreadsheet parameter checks (CPS, CPL ≤ 42, max 2 lines), native human review, and an **extended post-QA GPT linguistic cross-check** with structured cross-check sheets and mandatory human sign-off.
* **End-to-End Delivery:** Managed volunteer onboarding (instructional videos, in-sheet guides, structured briefs), progress tracking, and final delivery of **10 validated UTF-8 `.srt` files** complete with contributor acknowledgements.

## 🎥 Workflow & System Video Walkthrough

▶️ **[Watch Full Workflow & Subtitle Preview Player Demo (03:07 Walkthrough)](https://youtu.be/izZJ2uCNclE)**

---

## 🖼️ System & User Interface Overview

### 1. Transcription Master File — Workflow Menu & Controls
![Transcription Master File](images/01-Master-Spreadsheet-Menu.png)

### 2. SRT Translation Workspace & Automated QA
![SRT Translation Workspace](images/02-Translation-Workspace.png)

### 3. Integrated HTML/JS Subtitle Preview Player
![Subtitle Preview Player](images/03-Subtitle-Preview-Player.png)

### 4. Final SRT Export & Delivery Interface
![Final SRT Export](images/04-Final-SRT-Export.png)

---

## 🔄 Workflow & Quality Assurance Diagrams

### 1. End-to-End Localization Workflow
<p align="center">
  <img src="images/05-End-to-End-Workflow-Diagram.png" alt="End-to-End Localization Workflow" width="420" />
</p>

### 2. Transcription Management Workflow
<p align="center">
  <img src="images/06-Transcription-Management-Diagram.png" alt="Transcription Management Workflow" width="420" />
</p>

### 3. SRT Translation & Central Sync Workflow
<p align="center">
  <img src="images/07-SRT-Translation-Workflow-Diagram.png" alt="SRT Translation Workflow" width="420" />
</p>

### 4. Extended AI-Assisted Quality Assurance Loop
<p align="center">
  <img src="images/08-Extended-AI-QA-Diagram.png" alt="Extended AI-Assisted Quality Assurance" width="420" />
</p>

---

## 📂 Project Documentation (`docs/`)

All supporting project management, architectural, and quality assurance records are organized in the `docs/` directory:

* [01. Project Summary](docs/01-Project-Summary.pdf)
* [02. Project Scope](docs/02-Project-Scope.pdf)
* [03. Workflow Overview](docs/03-Workflow-Overview.pdf)
* [04. Translation Process Guide](docs/04-Translation-Process.pdf)
* [05. Quality Assurance Guidelines](docs/05-Quality-Assurance-Guidelines.pdf)
* [06. System Architecture](docs/06-System-Architecture.pdf)
* [07. Smart Batch 61 Optimization](docs/07-Smart-Batch-Optimization.pdf)
* [08. AI-Assisted QA Case Study](docs/08-AI-Assisted-QA-Case-Study.pdf)
* [09. Project Phases & Lifecycle](docs/09-Project-Phases.pdf)

---

## 🔒 Confidentiality & Attribution Policy
To respect Translation Commons' operational privacy, proprietary source code (Google Apps Script / JavaScript), internal spreadsheet identifiers, and contributor contact details are omitted from this repository. Pre-existing Gemini REST API connectivity was provided by Translation Commons under the guidance of Soeren Eberhardt; custom workflow architecture, batching optimization, preview tooling, and extended QA governance represent original project contributions.
