# DIRD+ Wiki

**DIRD+** is an open-source **desktop application** for diabetic retinopathy (DR) screening. It runs computer-vision models **entirely on the user's device** — no cloud, no backend, no per-screening cost. Packaged with **Tauri v2** (Rust + WebView).

> This wiki is the **technical / developer reference** for the current version of the app. For the project overview, epidemiology, and market context, see the [README](https://github.com/Debaq/Dird/blob/main/README.md).

> ⚠️ DIRD+ is a research-and-development system, **not** an approved medical device. Every finding must be reviewed by a qualified ophthalmologist.

## What the app does, end to end

1. **Patients & sessions** — register patients (clinical data) and create sessions (clinical visits).
2. **Upload** fundus images per eye (OD/OI).
3. **On-device AI** — ONNX detection + segmentation models run locally (WebAssembly) and find retinal lesions.
4. **Review** — an interactive multi-layer canvas lets the clinician inspect, correct, and annotate the AI output.
5. **Classify** — a pluggable clinical-guideline engine (ICDR 2024 / MINSAL 2017) turns detections into a severity grade with treatment and follow-up. This step is **deterministic and local** — no generative AI.
6. **Report** — a configurable PDF. The clinical conclusion is written by the guideline; an **optional local LLM** (llama.cpp, in-process) only polishes the prose.
7. **Export/Import** — portable, encrypted `.dird` containers.

Everything is stored in a **SQLite database encrypted at rest** (SQLCipher, AES-256, Argon2id key derivation).

## Key properties

- **100% local / offline** after the first model download. Patient data never leaves the device.
- **Model-agnostic** — plug in your own ONNX model via a model card. See [09. Model Interface](09.-Model-Interface).
- **Guideline-agnostic** — add clinical guidelines as JSON. See [10. Clinical Guidelines](10.-Clinical-Guidelines).
- **Encrypted at rest** with a dual-password model. See [11. Security & Privacy](11.-Security-&-Privacy).
- **No telemetry, no remote inference, no accounts.**

## Pages

- [01. Installation & Build](01.-Installation)
- [02. Architecture & Tech Stack](02.-Architecture)
- [03. Core Screens](03.-Core-Screens)
- [04. State Stores](04.-State-Stores)
- [05. Database](05.-Database)
- [06. Imports & Exports](06.-Imports-&-Exports)
- [07. Report Pipeline](07.-Report-Pipeline)
- [08. Inference & AI](08.-Inference-&-AI)
- [09. Model Interface](09.-Model-Interface)
- [10. Clinical Guidelines](10.-Clinical-Guidelines)
- [11. Security & Privacy](11.-Security-&-Privacy)
