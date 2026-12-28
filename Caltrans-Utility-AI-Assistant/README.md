# Caltrans Utility AI Assistant

An independently developed engineering AI initiative exploring how **computer vision, engineering knowledge retrieval, and AI-assisted workflow tools** can be applied to practical transportation and utility engineering challenges.

## Overview

The **Caltrans Utility AI Assistant** explores the application of Artificial Intelligence and Machine Learning to engineering tasks involving transportation infrastructure, utility assets, engineering requirements, field information, and project documentation.

The project brings together three complementary capabilities:

1. **Utility-AI** — Computer vision for infrastructure asset identification.
2. **Infrastructure-RAG** — Engineering knowledge retrieval and information assistance.
3. **Plan Revision Comparison** — Computer vision and image registration for identifying visual differences between engineering plan revisions.

Together, these prototypes explore opportunities to connect field observations, engineering documentation, and project information with practical engineering workflows.

## 1. Utility-AI — Computer Vision

A computer vision system developed to detect and classify transportation and utility infrastructure assets from field imagery.

Development includes:

- Custom infrastructure image dataset development
- Image annotation and dataset refinement
- YOLO object detection
- Transfer learning
- Model training and evaluation
- Precision, recall, and F1 analysis
- Confusion-matrix analysis and diagnostics
- Independent field-image testing
- Engineering interpretation of detection results

The objective is to explore how field photographs can be used to identify infrastructure assets and provide a starting point for further engineering investigation when required.

## 2. Infrastructure-RAG — Engineering Knowledge

A Retrieval-Augmented Generation (RAG) system designed to help engineers locate, organize, and interpret relevant technical information from engineering references.

The system includes:

- Semantic document retrieval
- Chroma vector database
- Embeddings and cross-encoder reranking
- Engineering-specific prompt architecture
- Engineering procedures and SOP integration
- Caltrans District context
- Utility-owner context
- Structured engineering responses
- Source and page references
- Retrieval evaluation and diagnostics
- Streamlit application interface

An important focus is ensuring that retrieved information is relevant, traceable to its source, and presented with appropriate engineering context.

## 3. Plan Revision Comparison — Computer Vision

A computer vision prototype developed to identify and highlight visual differences between engineering plan revisions.

The system processes PDF plan sheets and uses image registration techniques to align corresponding drawings before generating visual comparisons.

Development includes:

- PDF plan-sheet processing
- Image alignment and feature matching
- Geometric registration using OpenCV and RANSAC
- Full-resolution image transformation
- Visual change highlighting and comparison overlays
- Alignment-quality statistics
- Comparison output and diagnostic reporting
- Engineer-led interpretation of detected differences

The objective is to help engineers identify areas of change between successive plan productions and focus their review on potentially significant revisions.

The system identifies visual differences; it does not independently determine their engineering significance or acceptability.

## The Engineering AI Concept

The three capabilities address different but related engineering information needs.

- **Field information:** Identify infrastructure assets and organize observations.
- **Engineering knowledge:** Retrieve relevant technical information and supporting references.
- **Plan information:** Compare engineering drawings and identify visual changes.

These capabilities can operate independently or form part of a broader engineering workflow.

The system also distinguishes between basic infrastructure identification and situations requiring further engineering investigation. Identifying an existing asset does not, by itself, imply a compliance issue. Where proposed work, utility conflicts, or project changes create engineering questions, the system can help retrieve relevant requirements and organize information for further review.

### Conceptual Workflow

```text
             ENGINEERING INFORMATION
                       |
          +------------+------------+
          |            |            |
          v            v            v
      FIELD        ENGINEERING     PLAN
    INFORMATION     KNOWLEDGE   DOCUMENTATION
          |            |            |
          v            v            v
    Computer       Knowledge      Computer
      Vision       Retrieval       Vision
          |            |            |
          v            v            v
    Asset ID       Technical      Revision
    & Context      References    Comparison
          |            |            |
          +------------+------------+
                       |
                       v
             ENGINEERING CONTEXT
                       |
                       v
             WORKFLOW ASSISTANCE
                       |
                       v
             HUMAN REVIEW /
             ENGINEERING JUDGMENT
```

The broader concept is:

> **Observe infrastructure → identify assets → compare engineering information → retrieve relevant knowledge → support engineering workflows.**

The goal is not to replace engineering judgment. These systems explore how AI can help engineers access information, organize technical knowledge, identify changes, and support repetitive or information-intensive engineering tasks.

## Why This Project?

Transportation and utility engineering involves substantial amounts of technical information distributed across:

- Engineering manuals
- Standard specifications
- Procedures and SOPs
- Utility-owner requirements
- Project documentation
- Historical engineering knowledge
- Field observations
- Engineering plans and revisions

At the same time, engineering decisions often depend on connecting information from multiple sources.

A field observation may need to be considered alongside applicable requirements, utility-owner information, project plans, and proposed construction activities.

This project explores the potential connection between **what can be observed in the field, what is documented in engineering references, and what changes between successive project designs**.

## Evaluation and Development

The project has been developed through iterative implementation, testing, and evaluation rather than relying solely on demonstrations.

### Computer Vision — Utility Asset Detection

Model development has included:

- Training and validation metrics
- Precision, recall, and F1 analysis
- Confusion-matrix analysis
- Representative validation predictions
- Independent field-image evaluation
- Dataset refinement based on observed model weaknesses

### Engineering RAG — Retrieval and Response Evaluation

The RAG system has been evaluated using realistic engineering questions, including:

- Relevant-page identification
- Retrieval accuracy
- Candidate expansion
- Cross-encoder reranking
- Retrieval diagnostics
- Difficult and ambiguous questions
- Engineering response quality
- Source verification

### Plan Revision Comparison — Alignment and Visual Evaluation

The plan comparison prototype has been tested using corresponding sheets from different plan productions.

Evaluation includes:

- Feature detection and matching
- Alignment quality and inlier statistics
- Geometric transformation assessment
- Visual comparison of aligned drawings
- Identification of potential differences
- Review of alignment-related artefacts and false indications

A major development lesson has been that **AI system performance depends on more than the underlying model**.

Dataset quality, retrieval quality, geometric alignment, engineering context, workflow logic, source material, and human evaluation all contribute to the usefulness of these systems.

## Engineering Knowledge and Responsible AI

The working engineering environment contains additional material that is intentionally excluded from this public repository.

Private material may include:

- Full engineering manuals
- Engineering notes
- Detailed SOPs
- Project-specific workflows
- Internal prompts and configuration
- Vector database contents
- Proprietary or project-specific reference material
- API credentials

The public repository demonstrates the **technical architecture, implementation approach, evaluation methodology, and development process** without publishing private or project-specific engineering information.

These systems are engineering-assistance prototypes. They do not replace applicable agency requirements, project-specific verification, field investigation, or qualified engineering judgment.

## Project Structure

```text
Caltrans-Utility-AI-Assistant/
│
├── README.md
│
├── presentation/
│   ├── README.md
│   └── Presentation.pdf
│
├── Utility-AI/
│   ├── docs/
│   ├── images/
│   └── YOLO_Model_Evaluation/
│
└── Infrastructure-RAG/
    ├── docs/
    ├── app.py
    ├── core_rag.py
    ├── README.md
    └── requirements.txt
```

Each component contains more detailed documentation and supporting material.

## Project Resources

### Project Presentation

A visual overview of the project, development process, evaluation, lessons learned, and future direction.

**[View the Project Presentation](presentation/)**

### Utility-AI

Computer vision development, dataset documentation, model evaluation, and representative results.

**[Explore Utility-AI](Utility-AI/)**

### Infrastructure-RAG

RAG architecture, application code, retrieval methodology, evaluation, and technical documentation.

**[Explore Infrastructure-RAG](Infrastructure-RAG/)**

## Future Direction

The current prototypes establish a foundation for deeper integration between field information, engineering knowledge, plan documentation, and engineering workflows.

Potential future development includes:

- Connecting detected assets directly to engineering knowledge retrieval
- Photo-based engineering investigation and analysis
- Improved mobile field workflows and live detection
- GIS and spatial context
- Additional utility-owner knowledge
- Supplemental engineering guidance
- Expanded engineering workflow support
- Improved retrieval and evaluation methods
- Expanded plan revision comparison and utility impact analysis
- Pavement and roadway condition detection
- Multi-step engineering workflow orchestration

The direction is not simply **more AI**.

It is deeper integration between:

> **Engineering knowledge + project context + field information + plan documentation + AI-assisted workflows + human engineering judgment.**

## Project Status

**Active development | Three engineering AI prototypes**

This project represents ongoing independent development and exploration of Artificial Intelligence, Machine Learning, computer vision, and knowledge retrieval applied to transportation and infrastructure engineering.

---

*Caltrans Utility AI Assistant is an independently developed prototype and is not an official Caltrans product or system.*
