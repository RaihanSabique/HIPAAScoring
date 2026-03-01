# HIPAA Regulatory Assessment and Scoring System for Healthcare Applications

## Available artifacts (public)

The public artifact package (Anonymous 4OpenScience; see the paper’s artifact/multimedia appendix for the anonymous link) contains:

1. **KnowledgeBase/**  
   Contains **272 HIPAA security patterns** represented as YAML files for **Android**, **iOS**, and six web application frameworks (**Django**, **.NET**, **Express**, **Laravel**, **Ruby on Rails**, **Spring**).

2. **HIPAA_Security_Benchmark_Dataset.xlsx**  
   Contains the complete description of the benchmark dataset of **78 applications** with benchmark remarks, annotations, and labels.

3. **CVSS_Reports_With_Risk_Scores.pdf**  
   HIPAAScoring results for the dataset, including calculated risk scores and breakdown into control levels.

4. **HIPAAChecker_Testing_Procedure_and_Instruction.pdf**  
   Step-by-step testing protocols and detailed instructions for study participants.

5. **HIPAAChecker_Testing_Feedback.pdf**  
   Aggregated responses and feedback collected from participants (exported to PDF).

6. **AnalysisCode/**  
   Analysis scripts and a sample dataset used for statistical and predictive analysis of the results.

## Repository structure

- [KnowledgeBase/](KnowledgeBase/) — HIPAA security pattern knowledge base (YAML)
- [HIPAA_Security_Benchmark_Dataset.xlsx](HIPAA_Security_Benchmark_Dataset.xlsx) — dataset description, labels, annotations
- [CVSS_Reports_With_Risk_Scores.pdf](CVSS_Reports_With_Risk_Scores.pdf) — scoring output and risk breakdown
- [HIPAAChecker_Testing_Procedure_and_Instruction.pdf](HIPAAChecker_Testing_Procedure_and_Instruction.pdf) — testing protocol
- [HIPAAChecker_Testing_Feedback.pdf](HIPAAChecker_Testing_Feedback.pdf) — aggregated participant feedback
- [AnalysisCode/](AnalysisCode/) — notebooks/scripts + CSVs used in analysis

## Reproducibility (analysis notebook)

The statistical/predictive analysis reported in the paper can be reproduced from the notebook:

- [AnalysisCode/HIPAAScoringAnalysis.ipynb](AnalysisCode/HIPAAScoringAnalysis.ipynb)

### Prerequisites

- Python 3 (recommended: 3.9+)
- Jupyter Notebook/Lab

### Install dependencies

From the repository root:

```bash
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

### Run

```bash
cd AnalysisCode
jupyter notebook HIPAAScoringAnalysis.ipynb
```

The notebook uses the CSV files located in [AnalysisCode/](AnalysisCode/), including:
- [AnalysisCode/HIPAAScoring_Dataset.csv](AnalysisCode/HIPAAScoring_Dataset.csv)
- [AnalysisCode/SampleDataset.csv](AnalysisCode/SampleDataset.csv)

## Restricted artifacts

The complete benchmark dataset with codebase and application identifiers cannot be made fully public due to responsible disclosure considerations and potential harm to healthcare providers.

Individual participant responses remain confidential per IRB requirements. We provide anonymized dataset descriptions, representative scoring results, and aggregated feedback that enable reproducibility without compromising security or privacy.

## Post-acceptance commitment

We commit to registering artifacts for functionality evaluation and maintaining long-term availability with comprehensive documentation to support future research.
