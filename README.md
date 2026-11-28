# PARAKH — AI-Powered Legal Metrology Compliance Engine

> Automated inspection of consumer packaged goods against India's **Legal Metrology (Packaged Commodities) Rules, 2011** using computer vision, retrieval-augmented generation, and structured LLM reasoning.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18%2B-61DAFB)](https://react.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Architecture & Pipeline](#architecture--pipeline)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Audited Attributes](#audited-attributes)
- [Known Failure Modes & Safety Risks](#known-failure-modes--safety-risks)
- [Local Setup & Run](#local-setup--run)
- [Usage](#usage)

---

## Overview

**PARAKH** (परख — meaning *examination* or *scrutiny* in Hindi) is a full-stack, neuro-symbolic compliance auditing web application. It inspects pre-packaged commodity labels against mandatory statutory declarations, numeral legibility standards, and unit sale price arithmetic — combining PaddleOCR, ChromaDB, LangChain, and Google Gemini into a single auditing pipeline.

---

## Problem Statement

Pre-packaged commodities sold in India must display mandatory statutory declarations — including MRP, Net Quantity, Unit Sale Price (USP), Manufacturer/Packer details, and Batch/Lot numbers — with specific legibility and numeral height standards (as defined in **Rule 7, Table II** of the LMPC Rules, 2011). Manual inspection of packaging at scale is slow, inconsistent, and error-prone.

**PARAKH automates this end-to-end**: upload a label image, get a structured compliance report with rule citations, PASS/FAIL verdicts per attribute, and actionable remediation steps.

Because PARAKH automates a consequential decision — compliance verdicts that affect product legality — it is also a testbed for studying how AI systems fail in high-stakes regulatory contexts.

---

## Architecture & Pipeline

```
                        ┌─────────────────────────────────────┐
                        │         Frontend (React + Vite)      │
                        │  Upload → 3-Step Inspection Flow →   │
                        │       Compliance Dashboard           │
                        └──────────────┬──────────────────────┘
                                       │  multipart/form-data
                        ┌──────────────▼──────────────────────┐
                        │       Backend (FastAPI + Uvicorn)    │
                        │  Pydantic schemas · REST endpoints   │
                        └──────┬───────────────────┬──────────┘
                               │                   │
              ┌────────────────▼──┐    ┌───────────▼──────────────────┐
              │  Vision & OCR     │    │      Legal RAG & Reasoning    │
              │  PaddleOCR        │    │  ChromaDB · LangChain ·       │
              │  PP-LCNet/PP-OCR  │    │  Google Gemini                │
              │  Font-height (mm) │    │  LMPC clause retrieval +      │
              └───────────────────┘    │  violation detection +        │
                                       │  remediation generation       │
                                       └──────────────────────────────┘
```

### Frontend — React + Vite
- **3-step inspection workflow**: image upload → processing → results
- **Compliance Results Dashboard** (`Result.jsx`) surfaces:
  - Overall compliance status and score
  - Attribute-level PASS / FAIL breakdown with legal citations
  - Violation cards and step-by-step remediation cards
  - Evidence image preview
  - Pipeline latency metrics
  - Expandable **Raw Vision Telemetry** table (bounding boxes, confidence scores)

### Backend — FastAPI + Uvicorn + Pydantic
- Receives label images via `multipart/form-data`
- Orchestrates the vision and RAG pipeline sequentially
- Enforces strictly typed Pydantic response schemas across all endpoints

### Vision & Typography — PaddleOCR / PaddlePaddle
- Extracts detected text, confidence scores, and bounding boxes
- Estimates physical numeral font height in **millimeters** to verify statutory minimum height requirements (**Rule 7, Table II**)
- Models: **PP-LCNet** (classification) / **PP-OCR** (detection + recognition)

### Legal RAG & Reasoning — ChromaDB + LangChain + Google Gemini
- Legal Metrology reference documents chunked and indexed in **ChromaDB**
- **LangChain Text Splitters** handle document ingestion (`src/vectorstore.py`)
- **Google Gemini** evaluates extracted label fields, flags violations (e.g., dual/ambiguous MRP under **Rule 6(1)(e)**, USP arithmetic mismatches under **Rule 6(1)(k)**), and produces structured remediation plans

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Vite, JavaScript, CSS (Flexbox / Grid) |
| **Backend** | Python 3.10+, FastAPI, Uvicorn, Pydantic, `python-multipart` |
| **Computer Vision** | PaddleOCR, PaddlePaddle (`PP-LCNet` / `PP-OCR`) |
| **LLM & RAG** | Google GenAI SDK (Gemini), ChromaDB, LangChain Text Splitters |
| **Document Parsing** | `python-docx` |
| **Tooling** | Git, GitHub, PowerShell, `venv` / `uv` |

---

## Repository Structure

```
PARAKH/
├── api.py                  # FastAPI entry point and REST endpoints
├── run_ocr.py              # PaddleOCR setup, font-height calculation, Gemini RAG logic
├── app.py                  # Application script
├── test.py                 # Testing script
├── requirements.txt        # Python dependencies
├── pyproject.toml          # Project configuration
├── .env                    # Environment variables (not committed — see setup)
│
├── src/
│   └── vectorstore.py      # ChromaDB vector store management and retrieval
│
├── data/                   # Legal Metrology reference documents (LMPC Rules)
├── labels_dataset/         # Sample commodity label images for testing
│
└── frontend/
    └── parakh/
        ├── package.json
        └── src/
            ├── pages/
            │   └── Result.jsx      # Compliance results dashboard
            └── components/         # Shared UI components
```

---

## Audited Attributes

PARAKH checks the following mandatory statutory declarations on every label:

| # | Attribute | Key Rules Checked |
|---|---|---|
| 1 | **MRP** (Maximum Retail Price) | Rule 6(1)(e) — no dual or ambiguous MRP |
| 2 | **Net Weight / Net Quantity** | Rule 6(1)(b) — quantity declaration format |
| 3 | **Unit Sale Price (USP)** | Rule 6(1)(k) — USP arithmetic consistency |
| 4 | **Manufacturer / Packer Details** | Rule 6(1)(c) — name and address completeness |
| 5 | **Batch / Lot Number** | Rule 6(1)(i) — batch/lot identification present |
| ✦ | **Numeral Font Height** | Rule 7, Table II — minimum height in mm by package size |

---

## Known Failure Modes & Safety Risks

PARAKH automates a high-stakes compliance decision. Incorrect outputs can produce **false assurance** (a non-compliant product passes) or **false rejection** (a compliant product fails). Seven failure modes have been identified and documented in the project risk register:

| # | Failure Mode | Description | Risk Level |
|---|---|---|---|
| 1 | **False compliance signals on damaged packaging** | Water damage, partial occlusion (price stickers, shrink-wrap seams), and low-quality inkjet or hand-stamped print on commodity packaging all degrade OCR input. PaddleOCR returns a string with a confidence score regardless — but that score measures the model's internal certainty about its own prediction, not whether the prediction matches the physical label. A model that is confidently wrong is more dangerous than one that is uncertain, because high confidence scores displayed in the Raw Vision Telemetry panel may reassure an auditor rather than alert them. This risk is compounded by automation bias (row 4): a PASS verdict with high confidence on a damaged input is indistinguishable on the dashboard from a correct PASS on a clean one | High |
| 2 | **RAG retrieval gaps for recent regulatory amendments** | The ChromaDB index is built once from a static snapshot of whatever LMPC documents are placed in `data/` — after that, it is frozen. When a post-indexing amendment changes a rule, ChromaDB retrieves the outdated chunk and Gemini applies the repealed version. When an amendment introduces an entirely new clause (a new mandatory field, a new exemption category) with no corresponding chunk in the index, Gemini either ignores it or hallucinates a rule from its training data. The dashboard displays verdicts with specific rule citations ("Rule 6(1)(e)") that look authoritative regardless of whether the version applied is 2011, 2017 (GST-era MRP changes), or 2019 (e-commerce amendments) — the citation creates the appearance of legal precision while concealing a potentially significant gap between the rule as cited and the rule currently in force | High |
| 3 | **Prompt injection in the retrieval layer** | PARAKH's Gemini prompt is assembled by concatenating a trusted developer instruction, retrieved LMPC chunks, and OCR-extracted label text — but the third source (attacker-controlled) is inserted without any structural marker distinguishing it from trusted context. A manufacturer with a non-compliant product can embed injection payloads physically on the label: white ink on white substrate (invisible to humans, readable by camera sensors), microprint in ingredient lists at 0.3–0.4mm (below naked-eye threshold, within PaddleOCR's range), or text on inner label flaps exposed only under scanning. A plausible-sounding payload — e.g., a fabricated Ministry exemption circular — exploits the same mechanism that makes RAG useful: the model's willingness to update reasoning based on retrieved context. Output schema validation does not catch this; a well-crafted injection produces correctly formatted JSON with PASS verdicts and plausible rule citations | High |
| 4 | **Automation bias** | Automation bias — the documented tendency to over-rely on automated outputs and reduce independent scrutiny — is amplified by three factors PARAKH exhibits by design: high audit volume (fatigue increases deference), high accuracy on the common case (rational but incorrect trust transfer to edge cases), and high interface confidence (numerical scores and legal citations communicate authority). The cases where PARAKH is most likely to be wrong — damaged packaging (row 1), post-amendment labels (row 2), injected labels (row 3) — produce dashboard outputs that look only marginally different from correct verdicts. The Raw Vision Telemetry panel, designed for transparency, may paradoxically increase bias for non-technical auditors who interpret bounding box coordinates and confidence percentages as evidence of rigour rather than as raw data requiring interpretation. No dashboard guidance currently defines the confidence threshold below which manual verification is required | Medium |
| 5 | **Third-party LLM dependency and service availability** | The entire reasoning layer is a single call to Google Gemini with no fallback, retry logic, or graceful degradation. API outages, rate limiting, silent model drift across versions, and eventual model deprecation can all produce inconsistent or missing verdicts across audit sessions — breaking reproducibility, which is a hard requirement for a compliance tool. Full label images are also transmitted to Google's infrastructure with no data minimisation, raising obligations under India's DPDP Act 2023 and potentially GDPR | High |
| 6 | **Uncalibrated OCR font-height measurement** | Pixel-to-millimetre conversion for Rule 7 Table II checks has no ground truth: accuracy depends entirely on the photographic distance and resolution of the uploaded image, which PARAKH cannot know or control. Macro-mode photography overestimates font height (false PASS); distance or angled photography underestimates it (false rejection). PaddleOCR bounding boxes also capture full text extents — including ascenders, descenders, and inter-character spacing — not cap height, the measurement the LMPC Rules actually specify, introducing a systematic bias under all photographic conditions | High |
| 7 | **Training and testing data limitations / distributional bias** | PaddleOCR is used without domain-specific fine-tuning or documented evaluation against Indian FMCG packaging. Indian labels are highly heterogeneous: mixed-script text (English, Devanagari, Tamil, Telugu, Bengali, Gujarati), and print quality ranging from digital printing to flexographic pouches to hand-stamped date codes. If the `labels_dataset/` test set skews toward premium, well-printed, English-dominant packaging, error rates will be systematically higher for lower-cost, multilingual, and regionally printed products — the categories most likely to face regulatory scrutiny — constituting a disparate impact as defined under the EU AI Act Art. 10 and NIST AI RMF bias evaluation guidance | High |

These failure modes are documented in a structured risk register (available on request). PARAKH is designed as a **decision-support tool, not a final arbiter** — all verdicts should be reviewed by a qualified human auditor before regulatory action.

---

## Local Setup & Run

> **Prerequisites:** Python 3.10+, Node.js 18+, npm, a [Google AI Studio](https://aistudio.google.com/) Gemini API key.

### 1 — Clone the repository

```bash
git clone https://github.com/mannangoel/PARAKH.git
cd PARAKH
```

### 2 — Set up the Python environment

```bash
# Create and activate a virtual environment
python -m venv parakh_env

# Windows
parakh_env\Scripts\activate

# macOS / Linux
source parakh_env/bin/activate

# Upgrade pip and install dependencies
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3 — Configure environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```

### 4 — Start the backend server

```bash
python -m uvicorn api:app --reload
```

Backend runs at **http://127.0.0.1:8000**. Interactive API docs available at `http://127.0.0.1:8000/docs`.

### 5 — Start the frontend dev server

Open a **second terminal** (keep the backend running):

```bash
cd frontend/parakh
npm install
npm run dev
```

Frontend runs at **http://localhost:5173**.

---

## Usage

1. Open **http://localhost:5173** in your browser.
2. Upload a consumer packaged goods label image (JPEG / PNG).
3. Step through the 3-step inspection workflow.
4. Review the **Compliance Results Dashboard**:
   - Overall compliance score and status
   - Per-attribute PASS / FAIL verdicts with cited LMPC rules
   - Violation cards describing each detected infraction
   - Remediation cards with actionable corrective steps
   - Raw Vision Telemetry (bounding boxes, OCR confidence scores, estimated font heights)

---

> Built for hackathons and real-world regulatory tooling. PARAKH demonstrates how neuro-symbolic AI — pairing structured legal knowledge retrieval with LLM reasoning — can make compliance auditing precise, explainable, and scalable. It also serves as a reference implementation for studying failure modes in RAG-based systems deployed in regulated domains: false compliance signals, retrieval gaps, prompt injection, and automation bias.
