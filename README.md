# ShafoueiMed
Iraqi Medical Al - Mind Map &amp; README

Iraqi Medical AI
│
├── User Interface (UI)
│   ├── Web App (Gradio)
│   │   ├── Question input (Arabic / English)
│   │   ├── Answer display
│   │   ├── Iraqi drugs panel
│   │   └── Educational disclaimer
│   └── Future
│       ├── Mobile PWA
│       ├── Offline mode
│       └── Quiz / Exam mode
│
├── Backend (Python)
│   ├── FastAPI / Local functions
│   ├── Request handling
│   ├── Language detection
│   └── Connects UI ↔ AI Engine
│
├── AI Engine
│   ├── Base Model: Llama 3.1 8B Instruct
│   ├── Fine-tuning: Unsloth (LoRA)
│   ├── Prompt system
│   │   ├── Iraqi medical teaching style
│   │   ├── Arabic + English
│   │   └── Safety / educational rules
│   └── Answer generation
│
├── RAG System (Knowledge)
│   ├── Medical texts (notes, summaries)
│   ├── PubMed abstracts
│   ├── Embeddings (sentence-transformers)
│   ├── Vector DB (FAISS)
│   └── Context retrieval
│
├── Drug Database (Iraq-specific)
│   ├── JSON file
│   ├── Generic drug names
│   ├── Arabic names
│   ├── Iraqi brands
│   └── Availability info
│
├── External Services
│   ├── PubMed (NCBI E-utilities API)
│   └── Deep links (UpToDate – later)
│
└── Future Extensions
    ├── 3D Anatomy (Z-Anatomy)
    ├── Voice (Whisper)
    ├── User accounts
    └── University partnerships
