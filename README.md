# Parameter-Efficient Fine-Tuning for Domain-Specific English–Norwegian Machine Translation

This repository contains code, data, and experiment outputs for a research project on **domain-specific neural machine translation** in the energy sector. The project investigates how a multilingual neural language model can be adapted to specialized **English–Norwegian** translation data through **parameter-efficient fine-tuning**.

The work uses **NLLB-200-distilled-600M** with **LoRA** and follows a three-stage experimental setup:
1. **Data scaling experiments**
2. **Parameter sensitivity / hyperparameter exploration**
3. **Final evaluation**

## Project Overview

General-purpose multilingual models often struggle with domain-specific terminology, stylistic consistency, and specialized translation patterns. This project studies whether **parameter-efficient adaptation** can improve translation quality on petroleum-domain English–Norwegian texts while keeping training relatively lightweight.

The project combines:
- **LoRA-based fine-tuning**
- **data scaling analysis**
- **hyperparameter exploration**
- **quantitative evaluation**
- **qualitative error analysis**

## Main Model and Task

- **Base model:** NLLB-200-distilled-600M  
- **Method:** LoRA fine-tuning  
- **Task:** English → Norwegian machine translation  
- **Domain:** Energy / petroleum-related text  

## Repository Structure

```text
.
├── 01_data_scaling_experiment.py
├── 02_parameter_sensitivity.py
├── 03_final_evaluation.py
├── configs/
├── data/
├── experiments/
├── utils/
└── mt_en_no_oil_report.pdf

Experiment Stages
1. Data Scaling

01_data_scaling_experiment.py

Runs experiments with different amounts of training data to examine how translation quality changes as training data size increases.

2. Parameter Sensitivity

02_parameter_sensitivity.py

Explores how different parameter settings affect model behaviour and final translation quality.

3. Final Evaluation

03_final_evaluation.py

Runs the final evaluation for the selected setup and compares it against the baseline using standard MT metrics.

Evaluation

The project uses both automatic metrics and qualitative analysis.

Automatic Metrics
BLEU
chrF++
COMET
Qualitative Analysis

The project also examines:

terminology handling
proper nouns
consistency
linguistic and orthographic variation
Data

The repository includes domain-specific English–Norwegian translation data used in the experiments.

Example data files include:

training split
validation split
test split
Experiment Outputs

The experiments/ directory contains selected outputs from the experimental stages, such as:

learning curves
summary files
result tables
recommended training size notes
Reproducibility Note

This repository is intended to document the structure, workflow, and main outputs of the project. The code reflects the research process and may require minor adjustments depending on the local environment, package versions, or file paths. It should therefore be understood as a research project repository rather than a fully packaged production system.

Report

A project report is included in this repository:

mt_en_no_oil_report.pdf