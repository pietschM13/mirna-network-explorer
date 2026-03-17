# miRNA Network Explorer

## Problem Statement

This project investigates how dysregulated miRNAs in type 2 diabetes shape regulatory networks by identifying their target genes and associated metabolic pathways, and visualizing these relationships through an interactive network model.

## Research Questions

1. Which miRNAs are differentially expressed in type 2 diabetes liver tissue?
2. Which genes are targeted by these dysregulated miRNAs?
3. Which biological pathways are enriched among these target genes?
4. Do multiple miRNAs converge on shared genes or pathways?
5. Which miRNAs appear to have the strongest regulatory influence?

## Approach

The analysis follows a structured pipeline:

miRNA expression data
→ differential expression analysis
→ identification of top dysregulated miRNAs
→ retrieval of target genes
→ pathway enrichment analysis
→ construction of miRNA–gene–pathway networks
→ interactive visualization

## Dataset

* Source: GEO (GSE176025)
* Condition: Type 2 diabetes vs healthy controls
* Tissue: Liver biopsy
* Platform: miRNA microarray

## Expected Outcomes

* Identification of key dysregulated miRNAs in type 2 diabetes
* Mapping of miRNA–gene regulatory interactions
* Identification of enriched metabolic pathways
* Detection of shared regulatory targets (network hubs)
* Interactive visualization of miRNA regulatory networks

## Project Structure

* `data/` — raw and processed datasets
* `notebooks/` — exploratory analysis and workflows
* `src/` — reusable analysis modules
* `figures/` — generated plots and visual outputs
* `results/` — processed outputs and intermediate data
* `app/` — interactive visualization (Streamlit)

## Setup

1. Create a virtual environment:

   ```
   python -m venv .venv
   source .venv/bin/activate
   ```

2. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

## Status

Project in development — currently focusing on dataset exploration and differential expression analysis.
