<div align="center">
  <h1>🎙️ VoxSlide</h1>
  <p><strong>An Intelligent Multi-Modal System for Automated Slide Synthesis and Neural Audio Narration from Academic Literature</strong></p>

  [![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
  [![Backend: FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

## 🌟 Overview

**VoxSlide** is an advanced academic research project developed for the final M.Tech thesis. It addresses the growing challenge of literature overload by automating the conversion of dense, static research papers (PDFs) into engaging, self-presenting, and fully narrated multi-modal presentations (PPTX). 

By combining cutting-edge NLP parsing, abstractive LLM summarization, and modern neural Text-to-Speech (TTS) synthesis, VoxSlide generates complete, high-fidelity slide decks with fully synchronized, natural-sounding audio narration embedded directly within the slides. This project makes scientific literature highly accessible, interactive, and easy to digest for researchers, educators, and auditory learners.

---

## ✨ Research & Technical Novelty

- 🗣️ **Synchronized Auditory Neural Synthesis**: Implements high-quality neural voice cloning and generation (Edge-TTS) integrated directly into PowerPoint speaker notes, generating fully self-presenting academic slideshows.
- 🧠 **Layout & Semantic Section Classifier**: Leverages logical structure detection to automatically parse and organize academic PDF papers into standard sections (Introduction, Methodology, Experiments, Results, and Future Works).
- ⚙️ **Abstractive Presentation Engine**: Employs Large Language Models (LLMs) to perform target-length academic summarization, distilling dense paragraphs into clean, slide-friendly bullet points without losing factual accuracy.
- 💬 **Interactive Refinement Loop**: Features an innovative conversational interface that allows the presenter to "chat" with the system, ask questions about specific slide nodes, and trigger on-the-fly targeted re-generation of any slide.
- 🎨 **Obsidian-Glassmorphic Dashboard**: A premium, high-fidelity front-end built using raw HTML5 and modern CSS containing custom ambient moving orbs, telemetry feedback, and interactive log consoles.

---

## 📂 System Architecture & Pipeline

```text
       ┌────────────────────────┐
       │   Input Research PDF   │
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │   PDF Layout Parser    │  (io.py - Text & Metadata Extraction)
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │ Semantic Classifier    │  (sections.py - Classifies Paper Sections)
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │ Abstractive Summarizer │  (summarize.py - Generates Slide Bullets)
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │  PPTX Builder Engine   │  (pptx_builder.py - Compiles PPTX File)
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │  Speech Synthesis Net  │  (tts_generator.py - Generates Speech)
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │  Binary Audio Injector │  (ppt_audio_embedder.py - Embeds Synced Audio)
       └───────────┬────────────┘
                   ▼
       ┌────────────────────────┐
       │  Final Narrated PPTX   │  (Self-playing slide presentation)
       └────────────────────────┘
```

### Module Structure
```text
Paper2Slides_Narration/
├── main_api.py                  # FastAPI Backend Server & Background Job Queue
├── static/index.html            # Premium Obsidian Glassmorphic Front-End Dashboard
├── paper2ppt_cli.py             # Primary Extraction & Pipeline Orchestration Harness
├── paper2slides.py              # Main Terminal (CLI) Orchestrator & Chat Loop
├── models/
│   └── mistral_llm.py           # LLM Orchestration & Retry-Loop Handler
├── paper2ppt_core/
│   ├── io.py                    # PDF Text Extraction Utility
│   ├── sections.py              # Logical Section Classifier
│   ├── summarize.py             # Abstractive Prompts & Summarization Engine
│   ├── pptx_builder.py          # Native XML PowerPoint Presentation Compiler
│   └── tts.py                   # Edge-TTS Interface API
└── ppt_narration_project/       
    ├── main.py                  # Narration Pipeline Entrypoint
    ├── narration_generator.py   # Speaker Notes Script Generator
    ├── tts_generator.py         # Asynchronous Neural Text-to-Speech Engine
    └── ppt_audio_embedder.py    # Binary Audio Stream Embedding Engine
```

---

## 🚀 Installation & Local Deployment

### 1. Project Setup
Open your terminal inside the project directory:
```bash
cd Paper2Slides_Narration
```

### 2. Install Dependencies
Make sure you are running a Python 3.11+ environment:
```bash
pip install -r requirements.txt
```

### 3. Configure API Credentials
Create a `.env` file in the root directory to store your Amazon Bedrock / LLM credentials:
```env
AWS_ACCESS_KEY_ID="your-aws-access-key"
AWS_SECRET_ACCESS_KEY="your-aws-secret-key"
AWS_REGION="us-east-1"
BEDROCK_MODEL_ID="mistral.mistral-large-2402-v1:0"
```

### 4. Run the Server
Start the FastAPI server:
```bash
uvicorn main_api:app --host 0.0.0.0 --port 80
```
Open your browser and navigate to `http://localhost` to interact with the obsidian dashboard.

---

<div align="center">
  <i>Submitted in Partial Fulfillment of M.Tech Degree Requirements.</i>
</div>
