MRI Report OCR and Biomarker Analysis

This repository contains an end-to-end pipeline for automated extraction and analysis of brain volumetric biomarkers from MRI report images.

The workflow includes:

OCR-based table detection and structured data extraction (EasyOCR with Tesseract refinement)

Automated parsing of biomarker values, Z-scores (SD), and reference ranges

Metadata extraction (study date, age, sex)

Batch processing of report folders

Cohort-level aggregation and longitudinal scan handling

Stratified statistical analysis by age group and sex

Z-score profiling and publication-quality visualizations

Extracted biomarkers include:

Brain Parenchymal Fraction (BPF)

Myelin Correlated Fraction (MyCPF)

Myelin Correlated Volume (MyC)

Cerebrospinal Fluid (CSF)

Brain Parenchymal Volume (BPV)

Intracranial Volume (ICV)

The pipeline outputs a structured CSV dataset and generates cohort summaries, stratified comparisons, and Z-score visualizations suitable for research and exploratory analysis.

This project is intended for neuroimaging research and imaging informatics applications.
