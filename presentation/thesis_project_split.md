# 🎙️ Joint M.Tech Final Year Presentation Deck

**Project Title:** *Decify: A Citation-Grounded Asynchronous Multimodal Presentation Synthesis Framework*  
**Presenters:** [Student 1 Name] (AI & NLP) & [Student 2 Name] (Systems & Interaction)

---

## 👥 Presenter Roles At a Glance

```mermaid
graph LR
    subgraph Student 1: AI & NLP
        A[PDF Parsing & Splitting] --> B[Citation Discovery]
        B --> C[Knowledge Graphs]
        C --> D[Grounded LLM Prompting]
    end

    subgraph Student 2: Systems & Multimodal
        E[OpenXML PPTX Layouts] --> F[Async Neural speech TTS]
        F --> G[PowerPoint Binary Injector]
        H[Asynchronous Telemetry & Refinement Chat] --> E
    end
    
    style Student 1 fill:#1f2937,stroke:#3b82f6,stroke-width:2px,color:#fff
    style Student 2 fill:#111827,stroke:#10b981,stroke-width:2px,color:#fff
```

---

## 🎴 Slide 1: Title Slide (Both Presenters)
*   **Slide Title:** Decify: A Citation-Grounded Asynchronous Multimodal Presentation Synthesis Framework
*   **Slide Content:**
    *   **Student 1 (AI & NLP):** [Student 1 Name] (Roll No: [Student 1 Roll No])
    *   **Student 2 (Systems & Interaction):** [Student 2 Name] (Roll No: [Student 2 Roll No])
    *   **Department:** Department of Computer Science & Engineering, IIT Patna
    *   **Supervisor:** [Supervisor Name]
*   **Visual:** Clean, dark mesh background representing a knowledge network and an audio wave.
*   **Speaker Script:**
    > **[Student 1]:** "Respected members of the panel, good morning. Today, my project partner [Student 2] and I will present our M.Tech final year project titled 'Decify: A Citation-Grounded Asynchronous Multimodal Presentation Synthesis Framework'. In this project, we automate the conversion of complex research PDFs into fully narrated PowerPoint presentations."
    > **[Student 2]:** "While [Student 1] engineered the AI, PDF layout decomposition, and citation-grounded knowledge graph pipeline, I developed the asynchronous systems architecture, native XML slide layouts, and neural audio embedding system. We will walk you through both parts."

---

## 🎴 Slide 2: Motivation & Problem Statement (Presenter: Student 1)
*   **Slide Title:** The Problem: Academic Summarization Pitfalls
*   **Slide Content:**
    *   **Layout Chaos:** Research PDFs are multi-column, dense, and full of running headers/page numbers.
    *   **Isolated Summaries:** Standard summarizers treat papers in isolation, ignoring their citations.
    *   **Factual Hallucinations:** Generic LLMs generate vague summaries rather than exact empirical facts.
    *   **Static Output:** Existing slide generators output non-editable web formats without voiceovers.
*   **Visual:** A graphic displaying a generic LLM outputting a vague/hallucinated bullet point vs. a clean research PDF.
*   **Speaker Script:**
    > "As researchers, we spend hours reading dense, multi-column articles. Standard AI summarizers suffer from layout breakdown and factual drift. They describe models vaguely rather than grounding their claims in exact empirical values. Furthermore, they ignore references, leaving out the foundational academic context. We set out to build a tool that solves layout extraction, anchors summaries in citation graphs to stop hallucinations, and automates narration."

---

## 🎴 Slide 3: Unified System Architecture (Presenter: Student 2)
*   **Slide Title:** The Decify Multimodal Pipeline
*   **Slide Content:**
    *   **Step 1:** Coordinate-based text decomposition and noise filtering.
    *   **Step 2:** Reference extraction and Semantic Scholar metadata fetching.
    *   **Step 3:** Atomic claim mapping into a local Knowledge Graph.
    *   **Step 4:** Synthesis using Double-Grounded prompts.
    *   **Step 5:** Native XML PPTX compiling and async Neural TTS voice synthesis.
    *   **Step 6:** Direct ZIP binary injection of MP3 streams into slides.
*   **Visual:** A simple horizontal block diagram mapping the data flow from raw PDF ➔ JSON Graph ➔ PPTX layout ➔ Embedded Audio.
*   **Speaker Script:**
    > "This is our unified system pipeline. When a researcher uploads a PDF, the FastAPI server accepts it asynchronously. The system extracts and segments the text, maps references, builds a semantic knowledge graph, synthesizes slides with a grounded LLM, builds native OpenXML layouts, generates neural voice narration, and injects the audio directly into PowerPoint slides. Let us deep-dive into each phase."

---

## 🎴 Slide 4: Phase 1: Coordinate-Based Text Splitting (Presenter: Student 1)
*   **Slide Title:** Multi-Column Text Splitting & Cleaning
*   **Slide Content:**
    *   **Geometric Text Extraction:**
        *   Uses `PyMuPDF` block coordinates ($x_0, y_0, x_1, y_1$).
        *   Reorders two-column text grids into logical reading order.
    *   **Section Boundary Segmentation (`sections.py`):**
        *   Scans lines against regex patterns for strict headings (e.g., Abstract, Introduction, Methodology).
        *   Segments pages into clean, isolated section dictionary blocks.
    *   **Heuristic Noise Removal:**
        *   Removes citation brackets (e.g., `[1, 2]`), running headers, page numbers, and URLs.
*   **Visual:** A visual split-screen. Left: A multi-column PDF page with coordinate boxes overlaying text. Right: A clean JSON text block split into "Abstract", "Methodology".
*   **Speaker Script:**
    > "To parse academic papers, we first decompose multi-column page layouts. Using PyMuPDF, we inspect the coordinates of text boxes, sorting them horizontally to avoid column overlap. Our text-splitting engine in `sections.py` scans lines for strict heading boundaries. It slices the text into isolated section chunks. During this splitting, we scrub academic noise like page numbers, URLs, and citation brackets to keep the LLM's context window pristine."

---

## 🎴 Slide 5: Phase 2 & 3: Citation discovery & Knowledge Graphs (Presenter: Student 1)
*   **Slide Title:** Citation-Anchored Knowledge Graphs
*   **Slide Content:**
    *   **Scholarly Discovery:**
        *   Regex-extracts the paper's bibliography references.
        *   Hits **Semantic Scholar API** asynchronously to fetch cited paper abstracts.
    *   **Atomic Claim Extraction:**
        *   LLM extracts the exact key claims from the source paper and cited abstracts.
    *   **Graph Construction (`knowledge_builder.py`):**
        *   Nodes represent papers; edges define relationships:
        *   `BuildsOn` (Architectures), `Improves` (Metrics), `AddressesWeakness` (Baselines).
*   **Visual:** A clean 2D node-link graph showing the "Core Paper" at the center, connected to 3 cited paper nodes via labeled edges.
*   **Speaker Script:**
    > "Unlike other tools, Decify does not analyze a paper in isolation. We isolate references and asynchronously fetch their abstracts using Semantic Scholar. We extract 'Atomic Claims' from these abstracts, building a local Relational Knowledge Graph. For example, if our target paper uses a transformer backbone, the graph defines a 'BuildsOn' edge to the Vaswani et al. node. This graph anchors our synthesis in the paper's academic ecosystem."

---

## 🎴 Slide 6: Phase 4: Grounded Summarization Synthesis (Presenter: Student 1)
*   **Slide Title:** Eliminating Hallucinations via Double-Grounding
*   **Slide Content:**
    *   **Double-Grounded Context:** LLM receives two parallel inputs:
        1.  *Section Text:* Raw split text (e.g., Methodology).
        2.  *Knowledge Subgraph:* Reference claims related to that section.
    *   **Strict Factuality Anchoring:** Prompt constraints prevent the LLM from making any claims not explicitly supported by coordinates or graph claims.
    *   **Contrastive Results:**
        *   *Without KG:* "We use a neural network to speed up processing." (Vague)
        *   *With KG:* "Building on the Transformer architecture (Vaswani et al., 2017), the model achieves a 15% speedup by integrating dual Q-value estimators." (Factual)
*   **Visual:** Visual card comparison showing the difference between a vague ablated bullet and a precise citation-anchored bullet.
*   **Speaker Script:**
    > "During summarization, we use 'Double-Grounded Prompting'. The LLM receives the section text and the relevant slice of our constructed Knowledge Graph. Without this, the model makes vague claims. With our graph context, the LLM generates highly precise bullets, citing previous works and exact quantitative details. This successfully eliminates factual drift and hallucination."

---

## 🎴 Slide 7: Phase 5: Native XML Slide Engine (Presenter: Student 2)
*   **Slide Title:** Dynamic Presentation Builder
*   **Slide Content:**
    *   **Native OpenXML Format (`pptx_builder.py`):**
        *   Generates real, editable `.pptx` presentations, not locked web files.
    *   **Visual Theme Adaptation:**
        *   Applies a premium, high-contrast dark academic styling.
    *   **Dynamic Slide Layouts:**
        *   Calculates text metrics and auto-scales font sizes to prevent box overflow.
        *   Automatically extracts high-density PDF diagrams and places them in side-by-side split layouts.
*   **Visual:** Dual slide mockups. Slide A: Bullet points only. Slide B: Dynamic split view with an extracted diagram on the right and text bullets on the left.
*   **Speaker Script:**
    > "Now, transitioning to the systems layer: we did not want to generate proprietary web pages. We built a native OpenXML engine that compiles actual editable PowerPoint presentations. It applies a clean, modern design theme. It calculates the text lengths dynamically to auto-scale font sizes, preventing text overflow. If the PDF contains high-density figures, the layout engine automatically adjusts to place them side-by-side with bullet points."

---

## 🎴 Slide 8: Phase 6: Neural Audio Injection (Presenter: Student 2)
*   **Slide Title:** Embedding Autoplay Narrations in PPTX Binaries
*   **Slide Content:**
    *   **Narration Scripts:** LLM writes natural speaker notes matching slide points.
    *   **Asynchronous TTS Stream (`tts_generator.py`):**
        *   Uses `Edge-TTS` to generate natural human voices in parallel.
    *   **PowerPoint Binary Injection (`ppt_audio_embedder.py`):**
        1.  Unpacks the PPTX (since PPTX is a ZIP container).
        2.  Writes raw `.mp3` files directly into `/ppt/media/`.
        3.  Updates XML relationships (`slideX.xml.rels`) and behavior properties.
        4.  Repacks into standard `.pptx` format.
*   **Visual:** A diagram showing a zipped PPTX folder opening, raw MP3s dropping into `/media`, and the ZIP file closing, resulting in a self-narrating presentation.
*   **Speaker Script:**
    > "To create self-narrating slideshows, we generate conversational scripts in the slide speaker notes. We feed these to Edge-TTS asynchronously. Standard PowerPoint APIs do not support embedding playable audio. To solve this, we manipulate the OpenXML binary directly: we unzip the PPTX file, write the raw MP3 files directly into PowerPoint's media folder, register them in XML relationship maps to trigger autoplay, and zip it back up. The presentation plays its own voiceover on open."

---

## 🎴 Slide 9: Systems Queue & Obsidian Telemetry (Presenter: Student 2)
*   **Slide Title:** Asynchronous Task Queue & Telemetry
*   **Slide Content:**
    *   **Non-Blocking Backend:** FastAPI queues processing jobs asynchronously, returning instant UUIDs.
    *   **Obsidian-Glass Web Dashboard:** A sleek, glassy interface designed for researchers.
    *   **Real-Time Progress Tracking:**
        *   `Queued` ➔ `Parsing PDF` ➔ `Building Graph` ➔ `Generating Narrations` ➔ `Injecting Audio` ➔ `Download ready`.
    *   **Concurrently Processing:** Telemetry allows processing multiple papers in separate tabs without resource locks.
*   **Visual:** A screenshot of the Decify dashboard highlighting the glassmorphic cards and progress trackers.
*   **Speaker Script:**
    > "Since PDF decomposition, graph mapping, and audio synthesis take time, a synchronous HTTP request would freeze the web page. We built a robust asynchronous background queue using FastAPI. When a user uploads a paper, they receive an immediate job tracker. Our obsidian-glassmorphic frontend connects to a telemetry cache to show exact process stages in real-time, allowing users to queue multiple papers concurrently."

---

## 🎴 Slide 10: Interactive Slide Refinement (Presenter: Student 2)
*   **Slide Title:** Neural Refinement: Chat with Slides
*   **Slide Content:**
    *   **The Problem:** Traditional generators are "one-shot"—a single layout error forces a complete rebuild.
    *   **Conversational Bridge (`paper2slides.py`):**
        *   Enables researchers to select an individual slide and prompt adjustments.
        *   User: *"Add more detail about the reinforcement learning algorithms."*
    *   **Targeted Node Reconstruction:**
        *   Triggers an API update cycle *only* for the target slide node.
        *   Re-synthesizes text, regenerates its specific voice file, and repacks the XML binary in **under 8 seconds**.
*   **Visual:** Visual mockup showing a slide next to a chat window executing slide rebuild commands.
*   **Speaker Script:**
    > "One-shot generators are highly rigid—if a slide is generated incorrectly, you have to run the whole pipeline again. We solved this by developing the Neural Refinement Chat. Researchers can select a single slide and type natural instructions to edit it. The system updates only that specific slide node, regenerating its layout and audio binary in under 8 seconds. This keeps the editing loop extremely rapid."

---

## 🎴 Slide 11: Experimental Setup & Case Study (Presenter: Student 1)
*   **Slide Title:** Experimental Evaluation & Datasets
*   **Slide Content:**
    *   **Test Corpus:** 15 highly complex technical manuscripts (AI, Systems, Networks).
    *   **Manuscript Criteria:** Multi-column formats, dense mathematical formulas, and citation densities ($20+$ references).
    *   **Hardware Setup:** Standardized cloud VM workspace.
    *   **Detailed Case Study: "CEC-DuelNet Evaluation"**
        *   Highly technical Reinforcement Learning paper.
        *   System successfully extracted 12 sections.
        *   Citation engine fetched 5 foundational DQN and RRL abstracts.
*   **Visual:** Grid layout illustrating parsed papers, highlighting CEC-DuelNet.
*   **Speaker Script:**
    > "To test Decify, we curated 15 highly complex technical papers with dense layouts and math formulas. A major highlight was our evaluation of the CEC-DuelNet paper, which is a reinforcement learning paper with complex equations. Our pipeline extracted all 12 sections and successfully discovered its key citation networks, showing that our structural parsing is highly stable."

---

## 🎴 Slide 12: Quantitative Results & Ablation (Presenter: Student 1)
*   **Slide Title:** Evaluation & Grounding Ablation
*   **Slide Content:**
    *   **Structure Alignment Score:** **0.88** (High layout mapping accuracy).
    *   **Semantic Fidelity Score:** **0.62** (High semantic overlap with source text).
    *   **The Ablation Experiment:** Disconnected Citation Graphs.
        *   **Factual Drift:** A **18% increase** in generic, non-factual claims.
        *   **Depth Collapse:** Related Work slides became shallow summaries, missing reference nodes entirely.
*   **Visual:** A simple bar chart comparing: Decify (Full KG) vs. Ablated (No KG) in terms of Factual Accuracy.
*   **Speaker Script:**
    > "We measured performance against ground-truth slides. The system achieved a Structure Alignment Score of 0.88 and a Semantic Fidelity score of 0.62. More importantly, we ran an ablation study where we disabled our citation graphs. Without the graph, factual drift increased by 18%, and the generated slides became incredibly shallow. This proves that citation-grounded knowledge graphs are essential for producing accurate technical slides."

---

## 🎴 Slide 13: Systems Latency & Optimization (Presenter: Student 2)
*   **Slide Title:** Latency & Audio Optimizations
*   **Slide Content:**
    *   **Mean Execution Latency:** **42.5 seconds** per paper.
    *   **Latency Breakdown:**
        *   *PDF Parsing & Graph Building:* 18.7s
        *   *Dynamic Slide Compiling:* 2.4s
        *   *Asynchronous Neural Speech Generation:* 18.2s
        *   *PowerPoint Binary Injection:* 3.2s
    *   **Audio Bitrate Optimization:**
        *   Compressed voice files at **48kbps**, reducing total file sizes by **75%** while preserving voice naturalness.
*   **Visual:** A simple pie chart or stacked horizontal bar showing the latency breakdown.
*   **Speaker Script:**
    > "On the systems side, we benchmarked total processing latency. The entire pipeline took an average of 42.5 seconds. Audio synthesis and graph building took up the majority of this time, while dynamic compiling and XML binary injection took only 5.6 seconds combined. We compressed the audio streams to 48kbps. This reduced total presentation file sizes by 75% while keeping the voices exceptionally natural."

---

## 🎴 Slide 14: Individual Contribution Matrix (Both Presenters)
*   **Slide Title:** Team Division of Labor
*   **Slide Content:**

| Component / Task | Student 1 (AI & NLP) | Student 2 (Systems & Audio) |
| :--- | :--- | :--- |
| **PDF Parser & Text Splitting** | Geometric block sorting & cleaning | XML layout integration & adapters |
| **External Integrations** | Semantic Scholar API discovery | Edge-TTS Voice synthesis stream |
| **Core Generation Logic** | Knowledge Graphs & Grounded Prompts | Task Queueing & Telemetry Widgets |
| **Slide Narration & Output** | Speaker notes script structuring | Binary OOXML Audio Injector (.pptx) |
| **Interactive Interfaces** | Refinement query routing | Dynamic slide-rebuild chat engine |
| **System Evaluation** | BERTScore & Ablation Factual Drift | System Latency & Audio Compression |

*   **Visual:** A balanced scale icon representing the equal division of labor.
*   **Speaker Script:**
    > **[Student 1]:** "To show how we worked together, here is our division of labor matrix. I focused on PDF parsing, citation graphs, grounded prompt engineering, and evaluating semantic accuracy."
    > **[Student 2]:** "And I engineered the XML slide generator, task queue, audio stream injection, telemetry widgets, refinement chatbot, and systems latency benchmarks. Our work is fully complementary."

---

## 🎴 Slide 15: Conclusion & Future Scope (Both Presenters)
*   **Slide Title:** Conclusion & Future Directions
*   **Slide Content:**
    *   **Achievements:**
        *   Developed a coordinate-based PDF column segmenter.
        *   Pioneered citation-grounded RAG to stop factual hallucinations.
        *   Automated PowerPoint audio injection for self-playing slideshows.
        *   Created a real-time conversational slide editing dashboard.
    *   **Future Scope:**
        *   Integrate mathematical OCR models (like Nougat) to parse complex equations.
        *   Extend the system to support voice commands for slide refinement.
*   **Visual:** A checklist showing completed goals, and a cloud icon showing future expansions.
*   **Speaker Script:**
    > **[Student 1]:** "In conclusion, Decify bridges the gap between scientific text and presentation slides. We solved layout parsing and LLM hallucinations in academic summarization."
    > **[Student 2]:** "We also solved async processing, PowerPoint audio autoplay, and interactive design refinement. In the future, we plan to support formula OCR models and voice commands. Thank you, and we welcome your questions."
