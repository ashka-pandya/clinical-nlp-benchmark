
# Clinical NLP Benchmark

A comparative study of clinical natural language processing pipelines for named entity extraction, contextual interpretation, and representation learning using MIMIC-IV discharge summaries.

## Overview

This project investigates how general-purpose, biomedical, and context-aware NLP frameworks differ in their ability to extract and represent clinical information.

Three NLP frameworks are evaluated on the same balanced clinical note sample:

- spaCy
- scispaCy
- medspaCy

The analysis extends beyond entity extraction to Word2Vec representations, dimensionality reduction, clinical context detection, and transformer-based contextual embeddings.

## Dataset

| Dataset Characteristic | Value |
|---|---:|
| Data source | MIMIC-IV and MIMIC-IV-Note |
| Clinical documents | 500 discharge summaries |
| Clinical groups | 5 |
| Notes per group | 100 |
| Sampling strategy | Balanced sampling |

The study focuses on discharge summaries associated with gynecologic malignancies.

## NLP Architecture

```mermaid
flowchart TD
    A[MIMIC-IV Clinical Notes] --> B[Cohort Construction]
    B --> C[Balanced Clinical Note Sampling]
    C --> D[spaCy]
    C --> E[scispaCy]
    C --> F[medspaCy]
    D --> G[General Entity Extraction]
    E --> H[Biomedical Entity Extraction]
    F --> I[Context-Aware Entity Extraction]
    G --> J[Word2Vec]
    H --> J
    I --> J
    J --> K[t-SNE Optimization]
    I --> L[Clinical Sentence Selection]
    L --> M[BioClinicalBERT]
    M --> N[Contextual Embeddings]
    N --> O[Dimensionality Reduction]
    K --> P[Comparative Analysis]
    O --> P
```

## Methodology

### 1. Clinical Data Processing

- Diagnosis-based clinical cohort construction
- Structured and unstructured data integration
- Chunked processing of clinical discharge summaries
- Balanced clinical note sampling
- Clinical text normalization

### 2. Named Entity Recognition

Three complementary entity extraction approaches were compared:

| Framework | Approach |
|---|---|
| spaCy | General-purpose named entity recognition |
| scispaCy | Biomedical entity extraction |
| medspaCy | Rule-based clinical entity and context extraction |

### 3. Clinical Context Detection

The medspaCy pipeline incorporates custom clinical target rules and ConText rules to identify:

- Negated findings
- Uncertain findings
- Historical conditions
- Family-history mentions

This distinction helps prevent every detected clinical entity from being interpreted as a currently present condition.

### 4. Representation Learning

- Entity-aware text tokenization
- Word2Vec skip-gram embeddings
- Semantic similarity analysis
- Contextual sentence embeddings using BioClinicalBERT

### 5. Dimensionality Reduction

- t-SNE visualization
- Perplexity tuning
- Initialization comparison
- Trustworthiness-based evaluation

## Entity Extraction Results

All three pipelines were applied to the same 500 discharge summaries.

| NLP Framework | Extracted Entity Mentions |
|---|---:|
| spaCy | 77,831 |
| scispaCy | 257,602 |
| medspaCy | 20,212 |

These counts represent entity coverage rather than extraction accuracy.

The frameworks use different entity definitions, vocabularies, and recognition strategies. A larger entity count does not necessarily indicate better clinical performance.

## Key Findings

- General-purpose spaCy provided a useful baseline but frequently assigned clinical concepts to general-domain entity categories.
- scispaCy provided broader biomedical entity coverage but used less specific entity labels.
- medspaCy produced more targeted clinical entities and enabled contextual interpretation through custom rules.
- Word2Vec captured distributional relationships between medical concepts but could not independently distinguish contextual meaning.
- BioClinicalBERT provided contextual sentence representations that complemented static word embeddings.

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| NLP | spaCy, scispaCy, medspaCy |
| Representation Learning | Word2Vec, Gensim, BioClinicalBERT |
| Deep Learning | PyTorch, Hugging Face Transformers |
| Machine Learning | scikit-learn |
| Data Processing | pandas, NumPy |
| Visualization | Matplotlib, t-SNE |
| Experimentation | Jupyter Notebook, Google Colab |

## Limitations

- The clinical note sample is restricted to gynecologic malignancy admissions.
- No manually annotated gold-standard dataset was used to establish entity-level precision or recall.
- Rule-based entity coverage depends on the selected clinical vocabulary.
- Context detection performance depends on the configured linguistic rules.
- t-SNE visualizations provide exploratory insights rather than definitive evidence of semantic relationships.
- Findings may not generalize to other clinical specialties or institutions.

## Data Access and Privacy

The project uses credentialed clinical data from MIMIC-IV and MIMIC-IV-Note.

Raw clinical notes, extracted patient-level entities, derived datasets, trained Word2Vec models, and patient-derived embeddings are not distributed through this repository.

Users must independently obtain approved access to the required datasets through PhysioNet.

MIMIC-IV:
https://physionet.org/content/mimiciv/3.1/

MIMIC-IV-Note:
https://physionet.org/content/mimic-iv-note/2.2/


## Getting Started

Clone the repository:

```bash
git clone https://github.com/ashka-pandya/clinical-nlp-benchmark.git
cd clinical-nlp-benchmark
pip install -r requirements.txt
```

Install the spaCy language model:

```bash
python -m spacy download en_core_web_sm
```

Install the biomedical model used in the original experiment:

```bash
pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.5.4/en_core_sci_sm-0.5.4.tar.gz
```

### Required Clinical Data

Authorized users must obtain the following files independently:

| Dataset | Required File |
|---|---|
| MIMIC-IV-Note | discharge.csv.gz |
| MIMIC-IV | diagnoses_icd.csv.gz |
| MIMIC-IV | d_icd_diagnoses.csv.gz |
| MIMIC-IV | admissions.csv.gz |

### Execution Workflow

1. Open `clinical_nlp_benchmark.ipynb` in Google Colab.
2. Configure the private clinical data directory.
3. Initialize the NLP frameworks and pretrained models.
4. Construct the balanced clinical note cohort.
5. Execute the entity extraction and context analysis pipelines.
6. Generate Word2Vec and BioClinicalBERT representations.
7. Perform dimensionality reduction and comparative analysis.

### Reproducibility Note

The original experiment used a Google Colab environment.
The notebook retains the experimental model configuration workaround used for scispaCy.

Results reported in this repository reflect the original academic experiment. Notebook outputs have been removed for public distribution.

No restricted datasets or patient-derived artifacts are included.


## Disclaimer

This project is intended for academic research and educational purposes. It is not a validated clinical information extraction or decision-support system.

---

Developed as part of the MS in Artificial Intelligence program at The University of Texas at Austin.
