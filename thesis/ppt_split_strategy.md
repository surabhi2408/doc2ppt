# Splitting Strategy: Joint M.Tech Thesis Presentation for "Decify"
This document provides a highly strategic, professional plan to divide your collaborative Master of Technology thesis presentation (**"Decify: Citation-Grounded Knowledge Graph Distillation for Automated Narrated Research Presentations"**) into two distinct, high-impact PowerPoint presentations. 

By splitting the project along its natural architectural boundaries, both presenters can showcase individual expertise, satisfy separate grading committees, and maintain a seamless, collaborative narrative.

---

## 1. The Core Splitting Philosophy

To present a collaborative project successfully, you should avoid the trap of presenting the same slides twice or splitting them chronologically (e.g., Person A doing slides 1-7 and Person B doing slides 8-14). Instead, divide the project by **Technical Domain & Engineering Layers**.

```mermaid
graph TD
    subgraph Input & Parsing
        PDF[Raw Academic PDF] --> |Person A: Layout Parser| Parser[Coordinate-Aware Geom Parser]
        Parser --> |Person A: Asset Crop| Visuals[Cropped Vector Figures]
        Parser --> |Person B: Citation Extraction| Bib[Isolated Bibliography]
    end

    subgraph Relational AI & Graphs
        Bib --> |Person B: API Ingestion| Sem[Semantic Scholar Graph API]
        Sem --> |Person B: Graph Builder| KG[Relational Knowledge Graph]
        KG --> |Person B: Prompt Harness| LLM[Double-Grounded LLM Orchestration]
    end

    subgraph Binary Synthesis & Systems
        LLM --> |Person A: TTS Narration| EdgeTTS[Neural TTS Engine]
        EdgeTTS --> |Person A: XML Injection| PPTX[ZIP/XML PPTX Injector]
        Visuals --> PPTX
        PPTX --> |Person A: App Engine| FastAPI[FastAPI & Async Worker Backend]
        FastAPI --> |Person A: Partial Swap| Bridge[Interactive Refinement Bridge]
    end

    classDef personA fill:#003366,stroke:#006699,stroke-width:2px,color:#fff;
    classDef personB fill:#660033,stroke:#990066,stroke-width:2px,color:#fff;
    
    class PDF,Parser,Visuals,EdgeTTS,PPTX,FastAPI,Bridge personA;
    class Bib,Sem,KG,LLM personB;
```

### The Division of Responsibilities
*   **Person A: The Systems & Multimodal Interface Engineer**
    *   **Theme**: *Systems, Graphics, Binary Manipulation, Performance & Speech.*
    *   **Focus**: How the system processes documents, handles binary PPTX files, generates and embeds audio, runs background tasks asynchronously, and hosts a premium interface.
*   **Person B: The AI Orchestration & Knowledge Graph Engineer**
    *   **Theme**: *Natural Language Processing, Graphs, Relational Databases, Prompts & Academic Rigor.*
    *   **Focus**: How the system extracts citations, queries APIs, builds semantic graphs, double-grounds the LLM, evaluates correctness, and proves the novelty using scientific metrics.

---

> [!IMPORTANT]
> **The Coordination Rule**:
> In both slide decks, use the **same overall slide theme** (e.g., color scheme, fonts, and slide layout template) to signal that you are a unified team. 
> *   When presenting **Architecture Diagrams**, highlight your respective active components in full color and **grey out/dim** your partner's components. This demonstrates absolute precision in collaboration.

---

## 2. Presentation 1: Systems & Multimodal Interface Engineering
*   **Target Presenter**: Person A
*   **Core Message**: *"I engineered the robust multi-column geometric parser, developed the binary-level XML injection engine to weave neural narration directly into `.pptx` structures, and architected the asynchronous FastAPI job engine with surgical slide hot-swapping."*

### Slide-by-Slide Blueprint (Person A)

| Slide # | Slide Title | Visual / Diagram Concept | Core Talking Points |
| :--- | :--- | :--- | :--- |
| **1** | **Title Slide** | Clean, dark-mode cover: *"Multimodal Engineering and Binary-Level Injection for High-Fidelity Automated Slide Synthesis"* | State your name, advisor, and Dept of CSE, IIT Patna. Explicitly mention collaborating with Person B on the AI pipeline. |
| **2** | **The Document Parsing Bottleneck** | A graphic showing a two-column PDF section with arrows reading *across* columns (the wrong way) vs. *down* columns (the correct way). | Detail the "Fidelity-Context Gap." Explain why standard text extractors fail to parse double-column academic papers, scrambling tables and equations. |
| **3** | **System Architecture & Data Flow** | Full Decify Architecture Diagram. **Highlight**: Geometry Parser, Asset Cropper, TTS Audio, and PPTX ZIP Injection. *Grey out*: Semantic Scholar API and Knowledge Graph. | High-level system overview. Explain how an uploaded PDF undergoes physical decomposition and how binary slides and neural voice streams are stitched back together. |
| **4** | **Layout-Aware Coordinate Decomposition** | Code snippets or mathematical bounding-box formulas $(x_0, y_0, x_1, y_1)$ explaining layout sorting. | Explain `PyMuPDF` integration. Detail how geometric blocks are normalized, and how running headers, footers, and page numbers are surgically stripped via regular expressions. |
| **5** | **Multimodal Figure Extraction & Placement** | Before/After image showing a chart in a PDF page and its cropped equivalent placed precisely adjacent to its descriptive bullets in a slide. | Discuss coordinate-aware figure tracking. Explain how Decify parses image bounding-boxes, extracts figures as high-res PNGs, and places them side-by-side with related text. |
| **6** | **Neural TTS & XML Binary Injection** | A flow chart: Speaker notes text $\rightarrow$ Edge-TTS $\rightarrow$ MP3 $\rightarrow$ PPTX ZIP structure $\rightarrow$ XML slide definitions $\rightarrow$ Self-contained `.pptx`. | *The Technical Wow-Factor*: PPTX files are just ZIP archives of XML files. Explain how Decify unzips the PPTX, writes raw MP3s to `/ppt/media/`, writes sound play actions to slide XMLs, and re-compresses it. |
| **7** | **FastAPI Enterprise Backend & Job Telemetry** | A sequence diagram showing: User Upload $\rightarrow$ Instant `202 Accepted` status $\rightarrow$ Custom RAM job tracker running in background $\rightarrow$ Client polling status. | Explain why synchronous servers would block. Detail your custom job tracking queue, live status reporting (e.g., `PARSING`, `SLIDE_SYNTHESIS`, `COMPLETED`), and server efficiency. |
| **8** | **Interactive Refinement & Surgical Hot-Swapping** | An animation showing a single slide XML being replaced within the PPTX ZIP instead of the whole deck. | Explain the Interactive Refinement Bridge. If a user edits slide 4 via chat, the system performs a surgical XML edit and swaps only that slide's XML and audio in under 3 seconds, saving token costs. |
| **9** | **Zero-NPM Obsidian Glassmorphic UI** | Screenshots of the UI dashboard showing glassmorphic blur panels, interactive chat bridge, and canvas-based telemetry. | Explain the architectural design decision to stick to pure Vanilla HTML/CSS/JS. Instant loading (sub-10ms), zero dependency vulnerabilities, and standard-compliant. |
| **10** | **System Latency & Scale Performance** | A bar chart showing the breakdown of time spent per phase (e.g., Parsing: 3s, KG: 8s, TTS Audio: 12s, Injection: 2s) across different paper sizes. | Share engineering metrics. The system completes a complex 15-slide narrated deck in 42.5 seconds. Highlight the efficiency of parallelizing async audio tasks. |
| **11** | **Conclusion & Engineering Roadmap** | A bulleted timeline showing transition to React/Next.js for state tracking and customized local voice-cloning pipelines. | Summarize major systems contributions: PDF parsing, direct XML media injection, async job engine, and instant partial refinements. |

---

## 3. Presentation 2: AI Orchestration & Knowledge Graphs
*   **Target Presenter**: Person B
*   **Core Message**: *"I developed the citation discovery module, built the semantic cross-paper relational knowledge graph, designed the double-grounded prompting harness that completely eliminates LLM hallucinations, and conducted the quantitative ablation evaluation."*

### Slide-by-Slide Blueprint (Person B)

| Slide # | Slide Title | Visual / Diagram Concept | Core Talking Points |
| :--- | :--- | :--- | :--- |
| **1** | **Title Slide** | Clean, dark-mode cover: *"Citation-Grounded Knowledge Graph Distillation and Double-Grounded LLM Orchestration for Factual Presentation Synthesis"* | State your name, advisor, and Dept of CSE, IIT Patna. Explicitly mention collaborating with Person A on the Systems engineering. |
| **2** | **The Academic Hallucination Problem** | Graphic representing an LLM hallucination: flat-text summarizer vs. Decify's citation-rooted factual check. | Explain the limitations of commercial slide builders (Gamma, ChatGPT) which use "Flat Text Processing," ignore scholarly citations, and hallucinate math. |
| **3** | **System Architecture & Data Flow** | Full Decify Architecture Diagram. **Highlight**: Bibliography Extraction, Semantic Scholar Ingestion, Knowledge Graph, and LLM Prompting. *Grey out*: Geometry Parser, TTS, and PPTX Injection. | High-level system overview. Show how raw text is augmented with external scholarly knowledge to ground LLM reasoning. |
| **4** | **Citation Discovery & API Ingestion** | Flowchart: Bibliography parsing $\rightarrow$ Regex reference extraction $\rightarrow$ Async API queries to Semantic Scholar Graph $\rightarrow$ JSON metadata. | Detail citation parsing. How the system isolates references (e.g. `[1]`), calls Semantic Scholar APIs to pull abstracts and citation influence scores. |
| **5** | **Relational Knowledge Graph Construction** | A Node-Edge-Node diagram mapping a Target Paper (Center) connected via directed edges (`BuildsOn`, `AddressesWeakness`, `UsesArchitecture`) to Cited Papers. | Explain the semantic graph logic. How unstructured text sections and retrieved contexts are compiled into a unified, lightweight, queryable JSON-LD graph. |
| **6** | **The Double-Grounded Prompting Harness** | A conceptual prompt layout showing the two input layers: [1] Raw Section Text + [2] Relational Knowledge Graph Sub-Slice $\rightarrow$ Mistral Large. | Explain how LLM generation is anchored in both the target paper's text AND the background references, forcing the LLM to output highly authoritative, fact-checked claims. |
| **7** | **LLM Orchestration & Safety Guarantees** | System prompt snippets and custom JSON schema models. Mention retry-logic with jitter-based exponential backoffs for API rate limits. | Discuss choice of Mistral Large via Amazon Bedrock for technical reasoning. Explain safety prompting strategies to prevent open-domain drift. |
| **8** | **Experimental Methodology & Datasets** | A table listing the 15-paper evaluation corpus spanning three categories: Reinforcement Learning, NLP, and Bio-Medicine. | Outline the evaluation setup: testing on multi-column complex papers on an AWS EC2 instance. |
| **9** | **Quantitative Performance Evaluation** | A clean, premium table showing **Structure Alignment (0.88)**, **Semantic Fidelity (0.62)**, ROUGE-L (0.23), and average processing time. | Discuss evaluation metrics. Highlight that the extremely high alignment and fidelity prove the correctness of the distilled slides. |
| **10** | **The Crucial Ablation Study** | A bar graph comparing the **Grounded System (with KG)** vs. the **Ablated System (without KG)** across Factual Accuracy and Citation Depth. | *The Scientific Wow-Factor*: Prove that removing the Citation Discovery & KG modules results in an 18% increase in vague/hallucinated claims. |
| **11** | **Error Analysis & Edge Cases** | A list of failure modes: mathematical proof fragmentation and table-text coordinate disjunction. | Be honest about system limitations: low-level symbol parsing of long Greek formulas and linking tables across non-contiguous sections. |
| **12** | **Conclusion & Future AI Scope** | A bulleted timeline outlining multi-document literature syntheses, integration of multimodal LLMs for chart parsing, and advanced reasoning. | Summarize major AI contributions: Scholarly Graph integration, double-grounded prompting, and empirical validation of factual alignment. |

---

## 4. The Collaborative Presentation Strategy (How to Deliver)

To score maximum marks as a team, your defense must feel like a highly coordinated duet. Follow this presentation timeline:

```
[Start: Together] 
      |
      +---> [Minutes 0-2]: Co-introduction. One speaker introduces the project title,
      |                    explains the overall goal (Decify), and outlines the team division.
      |
[Split: Person A]
      |
      +---> [Minutes 2-10]: Systems & Multimodal Slide Synthesis
      |                     - Covers PDF Parsing, PPTX Binary Injection, Neural TTS,
      |                       FastAPI Job Queues, and UI Design.
      |
[Hand-off: A to B]
      |
      +---> [Transition]: "Now, I will hand over to my collaborator who will explain how
      |                    our citation-grounded knowledge graph feeds this layout structure."
      |
[Split: Person B]
      |
      +---> [Minutes 10-18]: AI Orchestration & Evaluation
      |                      - Covers Citation Discovery, KG Construction, Bedrock Prompting,
      |                        Quantitative Results, and the Ablation Study.
      |
[Conclusion: Together]
      |
      +---> [Minutes 18-20]: Future Work & Q&A. Both step forward.
                           - Person B concludes AI; Person A concludes Systems.
                           - Open floor for examiner questions.
```

### Strategic Q&A Navigation
When the committee asks questions, route them based on your divisions:
*   *If asked about API limits, speeds, UI choice, or how PowerPoint can play audio automatically*: **Person A handles it.**
*   *If asked about LLM hallucinations, why Mistral was chosen over GPT-4, how relationships were classified, or the evaluation metrics*: **Person B handles it.**

---
*Strategy drafted for M.Tech Thesis Defence under Dept of CSE, IIT Patna (May 2026).*
