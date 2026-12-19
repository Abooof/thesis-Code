
# Code Vulnerability Detection Using Machine Learning

An undergraduate research project exploring machine-learning approaches to identifying security vulnerabilities in source code, with a focus on transformer-based code representations such as **CodeBERT**.

**Repository:** https://github.com/Abooof/thesis-Code

## Overview

This repository contains the notebooks, datasets, and supporting files used during the research and experimentation phase of the project.

The work investigates how machine-learning models can learn patterns associated with vulnerable source code and help automate parts of the code security review process. It includes experiments with CodeBERT and traditional machine-learning approaches.

The project is research-oriented, with notebooks documenting experimentation, model development, and evaluation.

## Research Objectives

- Explore transformer-based representations of source code for vulnerability detection.
- Fine-tune and experiment with CodeBERT for code-related classification tasks.
- Prepare and work with datasets containing source-code examples and vulnerability labels.
- Compare transformer-based approaches with traditional machine-learning baselines.
- Investigate how automated classification can support secure software development.

## Approaches Explored

### 1. CodeBERT

The repository includes Jupyter notebooks for CodeBERT experimentation, including training, fine-tuning, and model optimization workflows.

### 2. Traditional Machine Learning

A Random Forest implementation is included as a traditional machine-learning approach for comparison with transformer-based experiments.

### 3. CWE Classification

The research also explores vulnerability classification using Common Weakness Enumeration (CWE) categories, including:

- CWE-79: Cross-Site Scripting (XSS)
- CWE-89: SQL Injection
- CWE-20: Improper Input Validation
- CWE-74: Injection

## Repository Structure

```text
thesis-Code/
│
├── mcanoglu/
│
├── DacosDataset_final.csv
├── dacos_with_code_snippets.csv
│
├── codeBert.ipynb
├── codeBert_manual_traning.ipynb
├── codebertNewTuning.ipynb
├── codebert_manual_training_tuning.ipynb
│
├── models.ipynb
├── randomForest.ipynb
│
└── README.md
```

## Technologies and Tools

- Python
- Jupyter Notebook
- PyTorch
- Hugging Face Transformers
- CodeBERT
- Scikit-learn
- Pandas
- NumPy

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Abooof/thesis-Code.git
cd thesis-Code
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**

```powershell
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install Jupyter Notebook

```bash
pip install notebook
```

Install the additional dependencies required by the specific notebook you want to run.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the desired notebook and execute its cells.

## Datasets

The repository includes CSV datasets used during experimentation:

- `DacosDataset_final.csv`
- `dacos_with_code_snippets.csv`

These datasets provide the input data for model training and experimentation.

Dataset preprocessing, feature extraction, and labeling are handled within the corresponding notebooks.

## Project Goals and Future Improvements

The project provides a foundation for further research and development in automated source-code security analysis.

Potential improvements include:

- Improving model performance and generalization.
- Expanding vulnerability coverage across additional CWE categories.
- Comparing additional transformer-based architectures.
- Improving false-positive and false-negative analysis.
- Developing explainable vulnerability predictions.
- Building a practical tool that integrates automated vulnerability detection into developer workflows.
- Improving experiment reproducibility and documentation.

## Project Status

This repository represents an academic research project and an evolving implementation.

The notebooks document research experiments and model development. The project is not currently presented as a production-ready security scanner.

## Limitations

- Model performance depends on dataset quality, preprocessing, and labeling.
- Predictions should not be treated as definitive proof that code is secure or vulnerable.
- The project does not replace professional security reviews or established static-analysis tools.
- Dataset and model licenses should be reviewed before redistribution or commercial use.

## Author

**Abdullah**

GitHub: [@Abooof](https://github.com/Abooof)

---

Developed as part of an undergraduate Computer Science research project.
