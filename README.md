# AI for Transportation & Infrastructure Engineering

**Michael Pedersen**  
San Diego, California

**Civil Engineering | Transportation Infrastructure | Artificial Intelligence**

25+ years of engineering experience | Current focus: **Computer Vision • Engineering Knowledge Systems • AI-Assisted Workflows**

---

## About

I am a Civil Engineer with more than 25 years of experience delivering transportation and infrastructure projects across the United States and Australia.

My professional background spans transportation engineering, utility coordination, environmental engineering, water resources, construction delivery, project management, and GIS.

I am now applying Artificial Intelligence and Machine Learning techniques to practical engineering challenges, with a particular focus on transportation infrastructure, utility engineering, infrastructure asset identification, engineering knowledge systems, and project documentation.

This portfolio documents that work through independently developed prototypes, technical experiments, evaluation, and practical application.

My approach combines engineering domain knowledge with emerging AI technologies, with an emphasis on identifying where these technologies can provide genuine value in engineering practice.

## Vision

To develop practical AI-assisted tools and workflows that help transportation and infrastructure engineers work more effectively with field information, engineering documentation, technical requirements, and project data.

The approach brings together:

- Computer vision and infrastructure asset identification
- Engineering knowledge retrieval
- Engineering document and plan analysis
- Structured, workflow-aware AI assistance
- Domain-specific engineering knowledge
- Human engineering judgment

The objective is not to replace engineering judgment, but to explore how AI can make engineering information more accessible, support technical investigation, and improve repetitive or information-intensive workflows.

## Featured Project

# Caltrans Utility AI Assistant

**Computer Vision | Engineering Knowledge Retrieval | Plan Revision Comparison | AI-Assisted Engineering Workflows**

The Caltrans Utility AI Assistant is an independently developed engineering AI initiative exploring how computer vision, knowledge retrieval, and workflow-aware applications can be combined to support transportation and utility engineering.

The project currently brings together three complementary working prototypes.

### 1. Utility-AI — Computer Vision

A computer vision system for detecting and classifying transportation and utility infrastructure assets from field imagery.

Development includes:

- Custom infrastructure image dataset development
- Image annotation using Label Studio
- YOLO object detection and transfer learning
- Dataset refinement based on model performance and observed weaknesses
- Model evaluation and diagnostics
- Independent field-image evaluation
- Engineering interpretation of detection results

The objective is to explore how field imagery can support infrastructure identification and provide useful information for subsequent engineering activities.

### 2. Infrastructure-RAG — Engineering Knowledge

A Retrieval-Augmented Generation (RAG) system designed to help engineers locate, organize, and interpret relevant technical information from engineering references and structured workflows.

Development includes:

- Semantic document retrieval using Chroma
- Engineering manual and reference retrieval
- Retrieval evaluation using realistic engineering questions
- Cross-encoder reranking and retrieval diagnostics
- Engineering-specific response instructions
- Runtime selection of relevant engineering SOPs
- Caltrans District and utility-owner context
- Standard and specification lookup
- Section 77 drafting workflow
- Integration of engineering reference notes
- Source and page references
- Streamlit-based user interface

An important aspect of the work is the use of engineering context, source verification, and structured instructions to distinguish documented requirements from assumptions, alternatives, and matters requiring further engineering judgment.

### 3. Plan Revision Comparison — Computer Vision

A computer vision prototype developed to identify and highlight visual differences between engineering plan revisions.

Development includes:

- PDF plan-sheet processing
- Image alignment and feature matching
- Geometric registration using OpenCV and RANSAC
- Full-resolution image transformation
- Visual comparison overlays and change highlighting
- Alignment-quality statistics
- Comparison output and diagnostic reporting
- Engineer-led interpretation of detected differences

The objective is to help engineers identify areas of change between successive plan productions and focus their review on potentially significant revisions.

The system identifies visual differences; engineering significance and acceptability remain matters for qualified review.

### Connecting the Capabilities

The three prototypes address different parts of the engineering information process:

```text
           ENGINEERING INFORMATION
                     |
          +----------+----------+
          |          |          |
          v          v          v
        FIELD    ENGINEERING    PLAN
     INFORMATION  KNOWLEDGE  DOCUMENTATION
          |          |          |
          v          v          v
     COMPUTER     KNOWLEDGE   COMPUTER
       VISION     RETRIEVAL     VISION
          |          |          |
          v          v          v
      ASSET ID   TECHNICAL    REVISION
      & CONTEXT  REFERENCES  COMPARISON
          |          |          |
          +----------+----------+
                     |
                     v
            ENGINEERING CONTEXT
                     |
                     v
            WORKFLOW ASSISTANCE
                     |
                     v
           HUMAN REVIEW / JUDGMENT
```

The longer-term concept is:

> **Observe infrastructure → identify assets → compare engineering information → retrieve relevant knowledge → support engineering workflows.**

Importantly, identifying an existing infrastructure asset does not automatically imply a compliance issue or require an extensive engineering assessment. Further investigation becomes relevant when proposed work, utility conflicts, project changes, or other engineering questions require it.

**Project status:** Active development — three engineering AI prototypes.

**[Explore the Caltrans Utility AI Assistant](Caltrans-Utility-AI-Assistant/)**

**[View the Project Presentation](Caltrans-Utility-AI-Assistant/presentation/)**

---

## Why This Work?

Transportation and infrastructure engineering involves large amounts of technical information distributed across:

- Engineering manuals and standard specifications
- Procedures and engineering standards
- Utility-owner requirements
- Project plans and documentation
- Historical engineering knowledge
- Field observations and infrastructure records

At the same time, engineering decisions often require information from several of these sources to be considered together.

AI provides an opportunity to explore new ways of identifying, retrieving, comparing, and organizing this information.

The work investigates three complementary questions:

**Computer Vision**

What can AI identify from infrastructure field imagery?

**Engineering Knowledge Systems**

How can AI help engineers locate, organize, and apply relevant technical information?

**Plan Analysis**

How can computer vision help identify changes between successive engineering plan productions?

The longer-term objective is to connect these capabilities within practical engineering workflows.

## Engineering Lessons Learned

Development of these prototypes has highlighted several important considerations.

### Dataset quality matters

Improving annotation consistency, bounding-box quality, class definitions, and difficult examples can produce more meaningful improvements than simply increasing model complexity.

### Validation metrics are not enough

Standard validation results can look encouraging while independent field imagery exposes weaknesses that are not apparent in training or validation datasets.

Independent testing therefore became an important part of model development.

### Retrieval quality matters

A RAG system can contain the correct engineering information and still fail to provide a useful answer if the relevant material is not retrieved.

This led to experimentation with:

- Query formulation and retrieval vocabulary
- Candidate expansion
- Cross-encoder reranking
- Retrieval diagnostics
- Engineering-specific evaluation

### Engineering context matters

AI systems operating in engineering environments need more than general language capability.

They require appropriate engineering context, traceable source references, workflow awareness, and clear distinctions between documented requirements, possible alternatives, assumptions, and engineering judgment.

### Visual differences require engineering interpretation

Identifying a difference between two engineering drawings is not the same as determining its significance.

Image alignment, linework, annotations, and drawing presentation can all influence comparison results. Automated visual analysis therefore needs to be supported by engineering review.

## Current Research and Development Areas

- AI-assisted utility and transportation asset detection
- Engineering knowledge retrieval using RAG
- Utility coordination and engineering workflows
- Infrastructure inspection and field information
- Engineering document and plan analysis
- AI-assisted technical information retrieval
- Plan revision comparison and utility impact analysis
- GIS and spatial context
- Integration of computer vision and engineering knowledge systems

## Technology

**Artificial Intelligence / Machine Learning**

- Python
- YOLO
- Computer Vision
- Object Detection
- Transfer Learning
- Retrieval-Augmented Generation (RAG)
- Large Language Models

**Engineering / Data**

- Transportation Engineering
- Utility Engineering
- Infrastructure Asset Management
- GIS
- Engineering Document Retrieval
- Dataset Development
- Model Evaluation
- Image Registration and Feature Matching

**Development Tools**

- Streamlit
- LangChain
- Chroma
- Hugging Face
- OpenCV
- Label Studio
- Google Colab
- Jupyter
- VS Code
- Git / GitHub

## Portfolio Structure

```text
engineering-ai-portfolio/
│
├── README.md
│
├── Caltrans-Utility-AI-Assistant/
│   ├── README.md
│   │
│   ├── presentation/
│   │   ├── README.md
│   │   └── Presentation.pdf
│   │
│   ├── Utility-AI/
│   │   ├── README.md
│   │   ├── docs/
│   │   ├── images/
│   │   └── YOLO_Model_Evaluation/
│   │
│   └── Infrastructure-RAG/
│       ├── README.md
│       ├── docs/
│       ├── app.py
│       ├── core_rag.py
│       └── requirements.txt
│
├── resume/
│
├── .gitignore
└── LICENSE
```

Private engineering manuals, SOPs, vector databases, model weights, prompts, and project-specific reference material are intentionally excluded from the public repository.

The portfolio provides the overall engineering and AI context, while the Caltrans Utility AI Assistant contains the detailed technical documentation and development history.

## Future Direction

Future development will explore deeper integration of computer vision, engineering knowledge systems, and project information into a more connected infrastructure engineering environment.

Potential areas include:

- Connecting field-image asset detection with engineering knowledge retrieval
- Expanded mobile field workflows and photo-based engineering investigation
- AI-assisted plan revision and utility impact analysis
- Additional engineering procedures and utility-owner references
- GIS and spatial integration
- Improved retrieval and evaluation methods
- Expanded engineering workflow support
- Multi-step engineering workflow orchestration

The emphasis will remain on **practical engineering applications, transparent evaluation, and responsible use of AI**.

## Professional Background

My professional experience includes more than 25 years across transportation engineering and infrastructure delivery in the United States and Australia.

Areas of experience include:

- Transportation and civil engineering
- Utility coordination and utility relocation
- Environmental engineering
- Water resources
- Construction delivery
- Project management
- Geographic Information Systems (GIS)
- Engineering documentation and technical review

This experience provides the engineering domain context for the AI projects documented in this portfolio.

**[View Resume](resume/)**

## GitHub

**[Explore my engineering AI projects](https://github.com/pedersen7/engineering-ai-portfolio)**

---

This portfolio documents ongoing independent development and exploration of Artificial Intelligence and Machine Learning applied to transportation and infrastructure engineering.
