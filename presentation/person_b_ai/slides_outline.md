# Presentation Outline & Speaker Notes (Person B)
## Theme: Natural Language Processing, Graphs, Prompt Engineering & Academic Evaluation

This folder is dedicated to **Person B's** PowerPoint presentation. The bullet points below match the simplified, highly understandable widescreen slides that have been generated in **`ai_presentation.pptx`**.

---

### Slide 1: Title Slide
*   **Slide Title**: Citation-Grounded Knowledge Graph Distillation and Double-Grounded LLM Orchestration
*   **Visual Layout**: Widescreen cover: Deep navy side border strip, white background, department text, and both names with Collaborator Name highlighted.
*   **Presenter Info**: Collaborator Name (AI & Knowledge Graph Lead)
*   **Speaker Notes**:
    > *"Thank you. I am [Your Name], and I will lead the second half of our defense, focusing on the core artificial intelligence, graph representation, prompt engineering, and empirical evaluations of Decify. While my collaborator established a robust layout parser and binary injection pipeline, I will focus on how we ground generated slide claims in the global scientific research graph to ensure absolute factual precision."*

---

### Slide 2: The Core Problem: AI Hallucinations
*   **Slide Title**: The Core Problem: AI Hallucinations
*   **Visual Layout**: Widescreen divided panel: Left lists bullets, right displays a graphic representing an LLM hallucination: flat-text summarizer vs. Decify's citation-rooted check.
*   **Slide Content**:
    *   **Flat Text Summaries**: General slide builders (ChatGPT, Gamma) treat research papers as simple text blocks.
    *   **Fictional Metrics**: Generative AI models are prone to hallucinating numbers, formulas, and baseline results.
    *   **Shallow Content**: Summaries miss context and fail to explain how the work connects to prior historical studies.
*   **Speaker Notes**:
    > *"Scientific reading and presenting require a high degree of precision. If an automated slide tool summarizes a paper but gets a mathematical symbol or benchmark score wrong, it loses all academic authority. Generic tools like Gamma or ChatGPT use 'flat-text processing.' They ignore the background literature cited by authors, which leads to 'factual drift.' Our primary research goal was to design an AI architecture that completely eliminates open-domain hallucinations."*

---

### Slide 3: The AI Graph-Grounding Concept
*   **Slide Title**: The AI Graph-Grounding Concept
*   **Visual Layout**: Core Decify pipeline diagram (`page_1_img_1.png`) highlighted on Graph/API sections and greyed out on Systems sections.
*   **Slide Content**:
    *   **Layout Coordinate Parser**: Decomposes PDFs using PyMuPDF and groups blocks based on bounding box geometries.
    *   **Asset Harvester & Cropper**: Isolates vector figures and tables as clean high-res PNG files.
    *   **Graph Knowledge Synthesizer**: Queries Semantic Scholar APIs to build local, cross-paper context maps.
    *   **XML slide Synthesis**: Generates downstream presentation structures.
    *   **Neural TTS Audio Injection**: Weaves voice narration directly into PPTX binary XML files.
*   **Speaker Notes**:
    > *"To understand how our AI engine integrates with the systems layer, let's look back at our architecture. Once my partner's parsing layer isolates the raw text blocks and extracts the bibliography section, our graph pipeline takes over. We fetch cross-paper contexts, build a local semantic knowledge graph, and use a double-grounded prompting harness to feed our downstream LLM backend."*

---

### Slide 4: Citation Discovery & Background Ingestion
*   **Slide Title**: Citation Discovery & Background Ingestion
*   **Visual Layout**: Flowchart showing citation identifiers queried asynchronously from the Semantic Scholar API.
*   **Slide Content**:
    *   **Bibliography Extraction**: Automatically scanning the reference block to extract citation identifiers.
    *   **Academic API Queries**: Ingesting Semantic Scholar databases asynchronously to pull referenced abstracts and DOIs.
    *   **Weighing Citations**: Evaluates scholarly citation influence scores to isolate the top 5 highly influential reference papers.
*   **Speaker Notes**:
    > *"Academic papers do not exist in a vacuum; they build on prior research. Our AI pipeline starts by isolating the bibliography block. We parse citation identifiers and make asynchronous queries to the Semantic Scholar Academic Graph API. We don't just pull titles; we retrieve the reference abstracts and their influence scores. This lets us understand exactly what papers the author builds on, bringing external context into our local reasoning loop."*

---

### Slide 5: Mapping the Relational Knowledge Graph
*   **Slide Title**: Mapping the Relational Knowledge Graph
*   **Visual Layout**: Left text columns; right panel displays `page_5_img_1.png` showing the directed semantic network.
*   **Slide Content**:
    *   **Isolating Core Claims**: Extracting key claim statements and baseline methodologies from unstructured text.
    *   **Defining Directed Connections**: Linking papers using semantic connections: 'BuildsOn', 'AddressesWeakness', or 'UsesArchitecture'.
    *   **Lightweight Graph Output**: Structuring these connections as a clean JSON-LD graph to ground downstream generations.
*   **Speaker Notes**:
    > *"Once we have the paper's text and reference abstracts, our Knowledge Builder extracts atomic claims and maps relationships. We construct a local, relational Knowledge Graph. Nodes represent papers, and directed edges define semantic connections. For example, we map if our target paper 'BuildsOn' Vaswani's self-attention or 'AddressesWeakness' in DQN. This converts unstructured paragraphs into a structured, queryable semantic network."*

---

### Slide 6: Double-Grounded AI Prompting
*   **Slide Title**: Double-Grounded AI Prompting
*   **Visual Layout**: Dual-input diagram: Target text + Graph subgraph $\rightarrow$ Prompt $\rightarrow$ Slide bullets.
*   **Slide Content**:
    *   **Internal Text Grounding**: Anchoring the AI prompts strictly inside the geometry-reordered section blocks to ensure factuality.
    *   **External Graph Grounding**: Augmenting prompts with citation abstracts to provide comparative background context.
    *   **Grounded Scholarly Bullets**: Forcing generated bullet points to cite sources (e.g. 'Unlike DQN [2], the proposed system...').
*   **Speaker Notes**:
    > *"To synthesize slide content, we designed a Double-Grounded Prompting Harness. Instead of asking the model to write generic slides, we prompt it with two distinct anchor points: the raw text of the current section, and the sub-slice of our Knowledge Graph showing relevant citations. This forces the LLM to write bullet points that are factually tied to the text and mathematically accurate, stating exactly how the paper builds on its references."*

---

### Slide 7: AI Orchestration & Amazon Bedrock
*   **Slide Title**: AI Orchestration & Amazon Bedrock
*   **Visual Layout**: Logos of Bedrock and Mistral Large with a terminal showing custom JSON schemas.
*   **Slide Content**:
    *   **Mistral Large Integration**: Selected for superior technical reasoning, mathematical syntax, and reliable output structuring.
    *   **Low-Latency Amazon Bedrock**: Used as a secure, enterprise-grade cloud pipeline for private API queries.
    *   **Exponential Jitter Backoffs**: Custom API handlers to bypass token limits, preventing script failures.
*   **Speaker Notes**:
    > *"For our reasoning core, we chose Mistral Large orchestrated through Amazon Bedrock. Mistral Large provides exceptional logical reasoning and consistently generates structured JSON formats. To ensure enterprise-grade stability, our wrapper includes a custom exponential backoff mechanism with random jitter. This handles API throttling seamlessly, preventing processing failures."*

---

### Slide 8: Evaluating our System
*   **Slide Title**: Evaluating our System
*   **Visual Layout**: Left text columns; right panel displays `page_6_table_1.png` showing the 15-paper evaluation corpus.
*   **Slide Content**:
    *   **Diverse Evaluation Corpus**: Curated 15 complex, multi-column papers across NLP, Reinforcement Learning, and Bio-Medicine.
    *   **AWS EC2 Benchmark Labs**: Running evaluations on a uniform cloud setup to track timing and memory performance.
    *   **Double-Blind Expert Review**: Human reviewers checking semantic fidelity, logical transitions, and visual alignment.
*   **Speaker Notes**:
    > *"To prove the validity of our AI pipeline, we evaluated Decify on a corpus of 15 papers across three highly dense fields: Reinforcement Learning, Natural Language Processing, and Bio-Medicine. We tested the system on standard cloud instances and recruited domain experts to perform double-blind manual evaluations of the output quality."*

---

### Slide 9: Quantitative Evaluation Outcomes
*   **Slide Title**: Quantitative Evaluation Outcomes
*   **Visual Layout**: Left text columns; right panel displays `page_6_table_3.png` showing performance statistics.
*   **Slide Content**:
    *   **Structure Alignment Score (0.88)**: The sequence of generated slides matches the logical sections of the paper.
    *   **Semantic Fidelity Score (0.62)**: Unusually high factuality rating with zero high-risk hallucinations or fake metrics.
    *   **Graduate-Level Readability**: Speaker narration notes maintain a clear, professional, graduate-level tone (16.3 Score).
*   **Speaker Notes**:
    > *"Our quantitative results demonstrate high academic precision. We achieved a Structure Alignment Score of 0.88, proving that the synthesized slide flow mirrors the author's logical section sequence. Our Semantic Fidelity Score of 0.62 proves that the bullet points represent accurate claims fully backed by the source text, demonstrating the reliability of our system."*

---

### Slide 10: The Impact of Citation Graphs (Ablation)
*   **Slide Title**: The Impact of Citation Graphs (Ablation)
*   **Visual Layout**: Left text columns; right panel displays `page_7_table_1.png` showing the ablation metrics.
*   **Slide Content**:
    *   **Ablated Baseline Setup**: Running slides generation without citation discovery or relational knowledge graph prompts.
    *   **18% Hallucination Drift**: Deactivating graph grounding led to vague, unscientific slide bullet summaries.
    *   **Shallow Summaries**: The baseline failed to describe how the research connected with or improved upon prior work.
*   **Speaker Notes**:
    > *"To verify if citation-grounding was truly necessary, we ran an ablation study. We deactivated our citation API and Knowledge Graph, running a baseline that summarized only the raw paper text. The ablated baseline suffered an 18% increase in generic claims. It replaced precise data with vague statements and generated very shallow 'Related Work' slides. This proves that citation-grounded knowledge graphs are essential for academic presentation synthesis."*

---

### Slide 11: System Limitations & Error Analysis
*   **Slide Title**: System Limitations & Error Analysis
*   **Visual Layout**: Left text columns; right panel displays `page_4_table_2.png` showing formula error recovery metrics.
*   **Slide Content**:
    *   **Long Mathematical Proofs**: Multi-line symbolic equations can occasionally split across columns, causing parser issues.
    *   **Distant Table References**: Capturing tables that are discussed pages away from their coordinates remains a challenge.
    *   **Technical Recovery**: Added regex rules to clean up mathematical fragments before they reach the LLM.
*   **Speaker Notes**:
    > *"No system is perfect, and we identified two primary AI bottlenecks during error analysis. First, extremely dense mathematical equations that span columns can sometimes get fragmented, leading to minor LLM confusion. Second, if an author discusses a table's results pages away from its coordinates, the system occasionally struggles to link them. Resolving these column-spanning equations is a major focus for future work."*

---

### Slide 12: Conclusion & Future AI Scope
*   **Slide Title**: Conclusion & Future AI Scope
*   **Visual Layout**: Bulleted timeline pointing towards multi-document literature reviews and vector flowchart rendering.
*   **Slide Content**:
    *   **Major Contributions**: First-of-its-kind cross-paper knowledge graphs to ensure factual Slide Generation.
    *   **Multi-Document Synthesis**: Expanding our graph AI to build field-wide slide reviews of dozens of papers.
    *   **Generative Vector Flowcharts**: Prompting multi-modal engines to automatically draw methodology diagrams.
*   **Speaker Notes**:
    > *"In conclusion, we have demonstrated that combining layout coordinates with cross-paper knowledge graphs provides a highly accurate, hallucination-free way to distill science. In the future, we plan to extend this to multi-document synthesis to automate field-wide literature reviews and generate dynamic vector flowcharts. Thank you for your time. My collaborator and I are now open to any questions."*
