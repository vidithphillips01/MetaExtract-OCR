# MRI Report OCR and Biomarker Analysis

This repository provides an end-to-end pipeline for automated extraction and analysis of brain volumetric biomarkers from MRI report images.

## Overview

The workflow includes:

- OCR-based table detection and structured data extraction (EasyOCR with Tesseract refinement)  
- Automated parsing of biomarker values, Z-scores (standard deviations), and reference ranges  
- Metadata extraction (study date, age, sex)  
- Batch processing of report folders  
- Cohort-level aggregation and longitudinal scan handling  
- Stratified statistical analysis by age group and sex  
- Z-score profiling and publication-quality visualizations  

## Extracted Biomarkers

The following metrics are automatically parsed from MRI reports:

- **BPF** — Brain Parenchymal Fraction (%)  
- **MyCPF** — Myelin Correlated Fraction (%)  
- **MyC** — Myelin Correlated Volume (ml)  
- **CSF** — Cerebrospinal Fluid Volume (ml)  
- **BPV** — Brain Parenchymal Volume (ml)  
- **ICV** — Intracranial Volume (ml)  

For each biomarker, the pipeline extracts:

- Measured value  
- Z-score (SD from reference mean)  
- Reference range  

## Outputs

The pipeline generates:

- A structured, aggregated CSV dataset for all processed reports  
- Cohort-level summaries  
- Age- and sex-stratified analyses  
- Z-score heatmaps and distribution plots  
- Comparative visualizations suitable for research reporting  

## Intended Use

This project is designed for neuroimaging research, cohort biomarker stratification, and imaging informatics applications. It is not intended for direct clinical decision-making without independent validation.
