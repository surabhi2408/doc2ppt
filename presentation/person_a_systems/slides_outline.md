# Presentation Outline & Speaker Notes (Person A)
## Theme: Systems, Graphics, Binary Manipulation & Speech Engineering

This folder is dedicated to **Person A's** PowerPoint presentation. The bullet points below match the simplified, highly understandable widescreen slides that have been generated in **`systems_presentation.pptx`**.

---

### Slide 1: Title Slide
*   **Slide Title**: Multimodal Engineering and Binary-Level Injection for High-Fidelity Automated Slide Synthesis
*   **Visual Layout**: Widescreen cover: Deep navy side border strip, white background, department text, and both names with Harsh Raj highlighted.
*   **Presenter Info**: Harsh Raj (Systems & Multimodal Lead)
*   **Speaker Notes**:
    > *"Good morning, members of the committee. Today, I, along with my collaborator, am presenting our Master of Technology thesis project, Decify. Our work focuses on automating the transition of dense, multi-column scientific literature into narrated, presentation-ready media. In this talk, I will focus specifically on the systems, document geometry parsing, and binary-level PPTX manipulation challenges that we solved to make this framework possible."*

---

### Slide 2: The Core Problem: Slide Creation Bottleneck
*   **Slide Title**: The Core Problem: Slide Creation Bottleneck
*   **Visual Layout**: Widescreen divided panel: Left lists bullets, right displays `page_1_img_2.png` showing vertical column collisions.
*   **Slide Content**:
    *   **High Manual Effort**: It typically takes researchers between 4 to 8 hours to manually design and format a presentation deck from a paper.
    *   **Double-Column Problems**: Standard copy-paste or text extractors read across columns, scrambling mathematical symbols and text alignment.
    *   **Missing Diagrams**: Generic AI summarizers strip away critical visual elements like charts, graphs, and performance tables.
*   **Speaker Notes**:
    > *"The transition from a dense academic paper to a slide deck is a major bottleneck. A researcher typically spends up to 8 hours designing slides. Furthermore, academic papers are written in double columns. Normal copy-paste tools read straight across the page, mixing up vertical columns and rendering formulas completely unreadable. Lastly, general AI summarizers strip out important charts and performance tables, leaving slides dull and dry."*

---

### Slide 3: Our Solution: The Decify Engine
*   **Slide Title**: Our Solution: The Decify Engine
*   **Visual Layout**: Core Decify pipeline diagram (`page_1_img_1.png`) highlighted on Systems sections and greyed out on Graph/API sections.
*   **Slide Content**:
    *   **Layout-Aware Reading**: Measures text block coordinates to parse vertical paper columns in their correct sequence.
    *   **Visual Asset Cropping**: Automatically identifies, extracts, and crops high-resolution figures directly from the PDF.
    *   **Citation Connection Graphs**: Gathers external research contexts to fact-check every bullet point before writing.
    *   **Native Voice Narration**: Synthesizes neural audio scripts and embeds them directly inside PowerPoint slides.
*   **Speaker Notes**:
    > *"To solve this, we built Decify—an automated pipeline that turns complex research papers into fully narrated presentations. As shown in the active green boxes in our system architecture, my engineering layers handle sorting the document columns, extracting visual assets as high-resolution figures, and direct ZIP-level injection to weave neural voice narrator files directly into the PowerPoint output."*

---

### Slide 4: Reading Columns Correctly (Up-to-Down)
*   **Slide Title**: Reading Columns Correctly (Up-to-Down)
*   **Visual Layout**: Spacious text layout highlighting vertical sorted blocks.
*   **Slide Content**:
    *   **Coordinate Tracking**: Measures mathematical block boundaries to ensure columns are read up-to-down rather than left-to-right.
    *   **Removing Clutter**: Built-in rules identify and strip away running headers, footers, and page numbers to keep text clean.
    *   **Preserving Math**: Groups complex Greek variables and symbols to prevent them from breaking during line-wrapping.
*   **Speaker Notes**:
    > *"To read double columns correctly, our parser measures the physical coordinates of each text block in the PDF. Grouping blocks horizontally allows us to mathematically sort the reading order, ensuring the system reads from top-to-bottom of column one, then top-to-bottom of column two. We also automatically clean up the text by removing page headers and footers, and isolate equations so mathematical symbols aren't garbled."*

---

### Slide 5: Cropping and Aligning Figures
*   **Slide Title**: Cropping and Aligning Figures
*   **Visual Layout**: Left text columns; right panel displays `page_5_img_1.png` showing coordinate harvesting.
*   **Slide Content**:
    *   **Visual Scanning**: The parser scans the vector layouts of the PDF to identify exact coordinates of diagrams.
    *   **High-Resolution Crops**: Surgical extraction of bounding box regions yields clean PNG figures instead of blurry screenshots.
    *   **Smart Slide Placement**: Correlates mention keywords (e.g. 'Figure 3') in the text to automatically place the chart next to its related slide topic.
*   **Speaker Notes**:
    > *"Academic presentations are incomplete without data charts. Our system scans the vector layout of the PDF to find the exact coordinates of images and tables. Instead of taking low-quality screenshots, the engine surgically crops the figures as high-resolution PNGs. To make sure they land on the right slide, the engine scans the text for references. If a slide discusses 'Figure 3.1', the corresponding cropped chart is placed directly adjacent to those bullets."*

---

### Slide 6: Embedding Voice Narration Directly
*   **Slide Title**: Embedding Voice Narration Directly
*   **Visual Layout**: Technical structure diagram showing a `.pptx` unzipped structure and its internal `/media/` folder.
*   **Slide Content**:
    *   **Expressive Voices**: Generates high-fidelity, life-like presenter scripts using modern speech engines.
    *   **The ZIP File Modification**: PowerPoint files (.pptx) are actually compressed ZIP archives. We unzip them, write MP3s inside, and zip it back up.
    *   **No External Audio Folders**: Audio plays automatically on click. This ensures a clean slide sharing experience without broken file links.
*   **Speaker Notes**:
    > *"We wanted the slides to play narration automatically, but we didn't want users to have to manage a messy folder of separate MP3 files. PowerPoint files are actually compressed ZIP archives containing structured XML. Our backend unzips the generated slide deck, writes the neural MP3 files directly into PowerPoint's internal media folder, writes audio play commands into the slide XMLs, and re-compresses it. The result is a single, self-contained slide deck that speaks by itself."*

---

### Slide 7: Fast Asynchronous Server Backend
*   **Slide Title**: Fast Asynchronous Server Backend
*   **Visual Layout**: Clean sequence diagram of standard async jobs polling flow.
*   **Slide Content**:
    *   **Instant Client Response**: Backend provides an immediate response (202 Accepted) with a trackable job ID so clients don't block.
    *   **Background Worker Queue**: Custom RAM queues process compute-heavy tasks (PDF parsing, audio generation) in separate threads.
    *   **Live Dashboard Logs**: Simple, glassmorphic progress trackers display the active pipeline phase in real-time.
*   **Speaker Notes**:
    > *"Processing PDFs, calling APIs, and generating speech audio takes about 45 seconds. If a web server made you wait synchronously, the browser would crash or timeout. We built an asynchronous backend using FastAPI. When a user uploads a paper, the server immediately returns a unique Job ID. The browser then polls this ID, updating a clean glassmorphic dashboard with live status updates like 'PARSING' or 'GENERATING AUDIO' in the background."*

---

### Slide 8: Interactive Chat & Slide Hot-Swapping
*   **Slide Title**: Interactive Chat & Slide Hot-Swapping
*   **Visual Layout**: Diagram illustrating slide hot-swapping inside a ZIP stack in under 3 seconds.
*   **Slide Content**:
    *   **Chat with Slides**: Allows researchers to edit slide texts and voice-overs using conversational instructions (e.g. 'make this bullet shorter').
    *   **Surgical Slide Swapping**: Instead of regenerating the entire deck (taking 45 seconds), the server swaps only that single slide's XML and audio.
    *   **Zero Waiting Time**: Hot-swaps are completed in under 3 seconds, significantly reducing token costs and compute overhead.
*   **Speaker Notes**:
    > *"Generating a presentation is rarely perfect on the first try. We built an Interactive Refinement Bridge. If a user wants to edit Slide 4, they chat directly with it. Instead of rebuilding the entire deck—which wastes time and tokens—our engine executes a surgical hot-swap. It reconstructs only Slide 4's XML layout and audio, unzips the active deck, overrides that slide's specific XML file, and zips it back up in under 3 seconds."*

---

### Slide 9: Modern Widescreen Interface Design
*   **Slide Title**: Modern Widescreen Interface Design
*   **Visual Layout**: Interface screenshots showcasing file upload areas, terminal telemetry logs, and the chat box.
*   **Slide Content**:
    *   **Zero-NPM Web Architecture**: Built purely on standard HTML5, CSS3, and JavaScript, completely bypassing bloated framework downloads.
    *   **Instant Web Performance**: Webpages load in under 10 milliseconds with zero dependency security vulnerabilities.
    *   **Obsidian Glassmorphism Theme**: Clean visual panels, elegant blur overlays, and smooth canvas processing telemetries.
*   **Speaker Notes**:
    > *"For our user interface, we adhered to a strict Zero-NPM mandate. By avoiding complex frameworks like React or Vue, our frontend loads in under 10 milliseconds, has zero vulnerabilities, and can run in secure corporate environments. We achieved a premium Obsidian Glassmorphic look using raw CSS blur filters and tailored color gradients, ensuring a modern, responsive user experience."*

---

### Slide 10: System Speed and Performance Scaling
*   **Slide Title**: System Speed and Performance Scaling
*   **Visual Layout**: Left text column; right panel displays `page_6_table_2.png` showing processing latency metrics.
*   **Slide Content**:
    *   **Processing Speeds**: A complete, 15-slide narrated widescreen presentation is generated in an average of 42.5 seconds.
    *   **Parallel Speech Synthesis**: Generates voice narration streams simultaneously, cutting processing latency by half.
    *   **Cheap Operations Cost**: Maintains high-performance execution even on lightweight, budget cloud servers.
*   **Speaker Notes**:
    > *"We benchmarked the system across our corpus of 15 papers. The average processing time is 42.5 seconds. Our performance profiling showed that the neural TTS audio generation was our largest latency bottleneck. By parallelizing the TTS audio generation across multiple slide blocks simultaneously, we cut processing time by over 50%. The engine runs efficiently on a standard dual-core server."*

---

### Slide 11: Conclusion & Engineering Roadmap
*   **Slide Title**: Engineering Summary & Future Work
*   **Visual Layout**: Bulleted timeline pointing towards React/Next.js migration and voice-cloning.
*   **Slide Content**:
    *   **Key Contributions**: Layout-aware column parsing, direct PPTX XML audio injection, and asynchronous hot-swap slides editing.
    *   **Framework Migration**: Transitioning frontend structures to React to support multi-user collaborative rooms.
    *   **Personalized Voice Cloning**: Integrating voice-training layers to let slides speak in the researcher's cloned voice.
*   **Speaker Notes**:
    > *"In conclusion, we have designed and built a highly efficient systems pipeline that bridges layout analysis, visual asset extraction, and binary PPTX manipulation. In the future, we plan to move the interface to React to support collaborative rooms and integrate voice cloning so researchers can let the paper speak in their own voice. Thank you, and I will now hand over to my collaborator."*
