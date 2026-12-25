# CYP2C19-Pharmacogenomics
A computational pharmacogenomics project investigating CYP2C19 genetic variants and their influence on clopidogrel response
# CYP2C19 Pharmacogenomics: A Computational Investigation of Clopidogrel Response

## Project Overview

Pharmacogenomics explores how genetic variations influence an individual's response to medications. This project investigates the role of the **CYP2C19 gene** in clopidogrel metabolism using publicly available pharmacogenomic resources and Python-based computational analysis.

Clopidogrel is an antiplatelet prodrug that requires metabolic activation. CYP2C19 contributes to the formation of its active metabolite. Genetic variations associated with reduced CYP2C19 function can influence drug activation and platelet inhibition.

The project explores the relationship between CYP2C19 genetic variants, star alleles, metabolizer phenotypes and potential clopidogrel response.

## Objectives

- Investigate clinically relevant CYP2C19 genetic variants.
- Retrieve and examine variant information from NCBI ClinVar.
- Explore CYP2C19 star allele definitions using PharmVar.
- Develop a preliminary genotype-to-diplotype matching workflow.
- Interpret candidate diplotypes in terms of CYP2C19 metabolizer phenotypes.
- Explore the pharmacological implications for clopidogrel response.

## Biological Background

CYP2C19 is a drug-metabolizing enzyme belonging to the cytochrome P450 family.

Clopidogrel requires metabolic activation to produce its active metabolite, which inhibits the platelet P2Y12 receptor.

Reduced-function CYP2C19 variants may result in:
- Reduced active metabolite formation.
- Reduced platelet inhibition.
- Potentially increased on-treatment platelet reactivity.

## Genetic Variants Investigated

| Variant | Associated star allele | Functional relevance |
|---|---|---|
| rs4244285 | CYP2C19*2 | No-function variant associated with abnormal RNA splicing |
| rs4986893 | CYP2C19*3 | No-function variant |
| rs12248560 | CYP2C19*17 | Increased-function variant |

## Data Sources

- **NCBI ClinVar:** https://www.ncbi.nlm.nih.gov/clinvar/
- **PharmVar:** https://www.pharmvar.org/
- **CPIC:** https://cpicpgx.org/

These resources provide variant classifications, pharmacogene allele definitions and clinical pharmacogenomic guidance.

## Computational Workflow

1. **Data retrieval:** Investigated CYP2C19 variants using ClinVar.
2. **Variant analysis:** Examined nucleotide changes, functional consequences and population allele frequencies.
3. **Allele reference extraction:** Retrieved CYP2C19 haplotype definitions from PharmVar.
4. **Genotype preparation:** Created hypothetical genetic profiles using selected CYP2C19 variants.
5. **Diplotype matching:** Compared genotype patterns against simplified star allele signatures.
6. **Phenotype interpretation:** Connected candidate diplotypes with metabolizer classifications.
7. **Drug response interpretation:** Explored the potential relationship between metabolizer phenotype and clopidogrel activation.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- Biopython
- NCBI ClinVar
- PharmVar

## Preliminary Results

Three hypothetical genotype profiles were examined.

| Profile | Genotype at selected markers | Candidate diplotype | Predicted phenotype |
|---|---|---|---|
| Profile 1 | G/G, G/G, C/C | *1/*1 | Normal Metabolizer |
| Profile 2 | G/A, G/G, C/C | *1/*2 | Intermediate Metabolizer |
| Profile 3 | A/A, G/G, C/C | *2/*2 | Poor Metabolizer |

The preliminary interpretation illustrates how CYP2C19 genetic variation can influence predicted metabolizer status and potentially affect clopidogrel activation.

## Limitations

- The genotype profiles are hypothetical and do not represent real patients.
- The current model evaluates only three selected genetic markers.
- The simplified allele-matching approach does not incorporate all PharmVar-defined variants and suballeles.
- Unphased genotype data can create ambiguity in chromosome-level haplotype assignment.
- Missing variants and structural variation are not comprehensively assessed.
- The workflow has not undergone clinical validation.

Consequently, the predicted diplotypes and phenotypes are educational candidates rather than confirmed clinical assignments.

## Future Improvements

- Incorporate complete CYP2C19 allele definitions.
- Improve haplotype and phase inference.
- Integrate additional pharmacogenomic reference resources.
- Validate predictions against established pharmacogenomic datasets.
- Expand the workflow to additional pharmacogenes and drug-response relationships.

## Conclusion

This project demonstrates a preliminary computational pharmacogenomics workflow connecting genetic variation in CYP2C19 with metabolizer phenotype interpretation and clopidogrel response.

It combines biological knowledge, public genomic resources and Python-based data analysis to explore the application of bioinformatics in personalized medicine.

---

**Disclaimer:** This project is intended exclusively for educational and research purposes. It is not a clinically validated diagnostic or drug-prescribing tool.
