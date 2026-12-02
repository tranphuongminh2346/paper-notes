---
title: "Targeted long-read nanopore sequencing as a complementary approach for detecting STRC variants and distinguishing the STRCP1 pseudogene"
authors:
  - Hideaki Moteki
  - Shin-ya Nishio
  - Shin-ichi Usami
year: 2025
journal: "Scientific Reports"
doi: "10.1038/s41598-025-27816-x"
paper_url: "https://doi.org/10.1038/s41598-025-27816-x"
date_read: "2026-12-01"
category: "genetics"
tags:
  - Human Genetics
  - Bioinformatics
  - Genomic Sequencing
  - Hearing Loss
  - Nanopore
difficulty: "Intermediate"
reading_status: "Completed"
---

# Targeted long-read nanopore sequencing as a complementary approach for detecting STRC variants and distinguishing the STRCP1 pseudogene

## 1. Paper Information

| Field | Details |
| :--- | :--- |
| Title | Targeted long-read nanopore sequencing as a complementary approach for detecting STRC variants and distinguishing the STRCP1 pseudogene |
| Authors | Hideaki Moteki, Shin-ya Nishio, Shin-ichi Usami |
| Year | 2025 |
| Journal | Scientific Reports |
| DOI | [10.1038/s41598-025-27816-x](https://doi.org/10.1038/s41598-025-27816-x) |
| Link | [https://doi.org/10.1038/s41598-025-27816-x](https://doi.org/10.1038/s41598-025-27816-x) |
| Full text | [https://pmc.ncbi.nlm.nih.gov/articles/PMC12722244/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12722244/) |
| Category | [Genetics](README.md) |
| Reading status | `Completed` |
| Difficulty | Intermediate |
| Date read | 2026-12-01 |

Citation: Moteki, H., Nishio, S.-Y., & Usami, S.-I. (2025). Targeted long-read nanopore sequencing as a complementary approach for detecting STRC variants and distinguishing the STRCP1 pseudogene. *Scientific Reports*, 15(1):44261. https://doi.org/10.1038/s41598-025-27816-x

## 2. Research Question

This study investigates whether targeted long-read nanopore sequencing can improve the detection of pathogenic variants in the STRC gene, which is associated with mild-to-moderate sensorineural hearing loss.

Accurate variant detection in STRC is challenging because its highly homologous pseudogene STRCP1 shares about 98% sequence similarity. This causes ambiguous read mapping and missed or incorrect variant calls with conventional short-read sequencing.

The researchers combined long-range PCR with Oxford Nanopore sequencing to identify STRC variants previously undetected in individuals with unresolved hearing loss.

Specifically, the study addresses three research questions:

1. Can targeted long-read sequencing identify STRC variants missed by conventional short-read NGS?
2. Can long reads improve the discrimination between STRC and STRCP1?
3. Can this approach increase the diagnostic yield for individuals with unresolved sensorineural hearing loss and heterozygous STRC deletions?

## 3. Background

- STRC: A gene encoding stereocilin, a protein important for normal hearing. Biallelic pathogenic variants can cause autosomal recessive sensorineural hearing loss.
- STRCP1: A highly homologous pseudogene that complicates sequencing alignment and variant interpretation.
- Single Nucleotide Variant (SNV): A change affecting a single nucleotide in DNA.
- Copy Number Variation (CNV): A deletion or duplication that alters the number of copies of a genomic region.
- Compound Heterozygosity: The presence of different pathogenic variants on the two alleles of the same gene.
- Long-Read Sequencing: A sequencing approach capable of generating DNA reads spanning several thousand or more base pairs, improving alignment in repetitive or highly homologous regions.
- Mapping Quality (MAPQ): A measure of confidence in the genomic position assigned to an aligned sequencing read.

## 4. Hypothesis and Objectives

### Objectives

- Select individuals with unresolved mild-to-moderate hearing loss carrying a previously identified heterozygous STRC deletion.
- Amplify the STRC region via long-range PCR and sequence it using Oxford Nanopore MinION long-read sequencing.
- Compare long-read mapping quality against short-read sequencing and evaluate newly resolved clinical diagnoses under ACMG/ClinGen criteria.

## 5. Methodology

### 5.1. Patient Selection

The researchers selected 149 individuals from 6,151 unresolved hearing-loss cases.

The selected individuals had mild-to-moderate hearing loss and a previously identified heterozygous STRC deletion.

The researchers investigated whether the remaining STRC allele carried additional disease-associated variants.

### 5.2. Targeted Long-Read Sequencing

Long-range PCR was used to amplify an approximately 20.3 kb region containing STRC.

The PCR products were sequenced using the Oxford Nanopore MinION platform.

The average read length was 20.76 kb. The median sequencing depth was 2,780 across the target region.

### 5.3. Bioinformatics Analysis

The sequencing analysis involved:

- MinKNOW: Nanopore basecalling.
- NanoFilt: Read filtering and quality control.
- Minimap2: Alignment against the GRCh37/hg19 human reference genome.
- SAMtools: Coverage and alignment analysis.
- Clair3: SNV and small-indel calling.
- ANNOVAR: Variant annotation.
- SIFT, PolyPhen-2, REVEL and CADD: Computational assessment of variant effects.
- ACMG/ClinGen guidelines: Clinical variant classification.

The researchers compared long-read mapping performance with previously generated short-read sequencing data.

## 6. Results and Figures

### Finding 1: Long-Read Sequencing Improves STRC Mapping

Long-read sequencing produced much higher mapping quality for STRC than conventional short-read sequencing.

The mean mapping quality for STRC increased from 14.6 with short-read sequencing to 55.1 with long-read sequencing.

This improvement supports more reliable discrimination between STRC and its highly homologous pseudogene, STRCP1.

### Finding 2: Previously Missed Variants Were Identified

The researchers detected 27 distinct variants in 43 individuals.

Of these variants:

- 13 had previously been reported.
- 14 were novel.
- 8 were classified as pathogenic.
- 1 was classified as likely pathogenic.
- 18 were classified as variants of uncertain significance.

### Finding 3: Long-Read Sequencing Improved Diagnostic Yield

The study identified 22 individuals with newly resolved STRC-associated hearing loss.

This represented an additional diagnostic yield of 14.8% among the 149 selected individuals.

The findings demonstrate the value of targeted long-read sequencing as a complementary diagnostic method for complex genomic regions.

### Finding 4: Population Frequency Is Important for Variant Interpretation

The researchers highlighted that variants previously classified as pathogenic may require reassessment when considering population allele frequencies and current clinical classification guidelines.

This finding emphasises the importance of integrating sequencing evidence with population genetics and clinical interpretation.

## 7. Discussion and Interpretation

Targeted long-read sequencing answers all three research questions by raising mean STRC mapping quality from 14.6 to 55.1, resolving 27 variants across 43 individuals, and establishing compound heterozygous STRC diagnoses in 22 of 149 unresolved cases (14.8%). Rather than replacing short-read screening completely, it acts as a practical second-tier assay where pseudogene homology limits short-read alignment, while population frequency reassessment remains essential for accurate ACMG/ClinGen classification.

## 8. Strengths and Limitations

### Strengths

1. Clinical relevance: The study addresses a practical diagnostic challenge in inherited hearing loss.
2. Improved genomic resolution: Long reads help distinguish between a functional gene and a highly similar pseudogene.
3. Complementary sequencing strategy: The approach combines the strengths of existing short-read screening with targeted long-read analysis.
4. Additional molecular diagnoses: The identification of previously missed pathogenic variants demonstrates the potential clinical value of this approach.

### Limitations

1. Selected patient population: The diagnostic yield was measured in a selected cohort and cannot be generalised to all individuals with hearing loss.
2. Long-range PCR limitations: PCR-based enrichment may fail to detect certain complex structural variants or large rearrangements.
3. Sequencing errors: Nanopore sequencing can introduce basecalling errors, especially when detecting small variants. This requires adequate coverage and careful variant analysis.
4. Uncertain variant interpretation: Many identified variants remained classified as VUS, meaning their clinical significance was unresolved.
5. Broader applicability: Further studies are needed to determine how effectively this approach performs across different populations, genomic loci, and sequencing platforms.

## 9. My Understanding

### 9.1. Why Is STRC Difficult to Analyse Using Short-Read Sequencing?

My understanding is that the main difficulty comes from the high sequence similarity between STRC and STRCP1.

Short sequencing reads contain limited sequence context and may align to both regions with similar scores, creating ambiguity during read mapping and leading to incorrect or missed variant calls.

Long reads provide more sequence information and may span regions containing distinguishing variants, allowing more confident alignment.

### 9.2. Why Is Compound Heterozygosity Important?

STRC-associated hearing loss is commonly inherited in an autosomal recessive manner.

Therefore, identifying a deletion on only one allele may not fully explain the patient's phenotype.

If the remaining allele contains another pathogenic variant, the patient may have two affected copies of STRC.

This explains why detecting previously missed SNVs is clinically important.

### 9.3. Why Does Long-Read Sequencing Improve Mapping Quality?

I understand that longer reads can contain more unique sequence information than short reads.

Even when two genomic regions are highly similar, a sufficiently long read may cover several positions that distinguish them.

These additional sequence differences help alignment algorithms identify the correct genomic location with greater confidence.

Longer reads do not automatically eliminate sequencing errors. Accurate variant calling still requires reliable basecalling, adequate coverage, and careful quality control.

### 9.4. Why Is Long-Read Sequencing Complementary Rather Than a Complete Replacement?

Short-read sequencing remains useful for many routine diagnostic applications because of its established accuracy, throughput, and cost efficiency.

However, it may struggle in repetitive regions or regions containing highly homologous genes and pseudogenes.

I think a practical diagnostic strategy is to use short-read sequencing for initial screening and targeted long-read sequencing for unresolved regions where additional sequence context is needed.

## 10. Questions and Future Directions

### Improving Variant Detection in Highly Homologous Genomic Regions

One interesting question is whether computational approaches could further improve variant calling and read assignment in genomic regions containing highly homologous genes and pseudogenes.

Although this study demonstrates the benefits of targeted long-read sequencing, accurately distinguishing similar genomic regions remains an important bioinformatics challenge.

A potential computational research project could investigate:

1. How do different alignment algorithms perform when distinguishing STRC from STRCP1?
2. How does read length influence mapping quality and variant detection accuracy?
3. Can haplotype-aware or graph-based alignment approaches improve variant calling in highly homologous regions?
4. How do different long-read variant callers compare in sensitivity and precision?
5. Could machine learning help identify unreliable alignments or variant calls in complex genomic regions?

A possible starting point would be to use public sequencing datasets or simulated reads to compare alignment and variant-calling performance under controlled conditions.

This could combine human genetics, bioinformatics, sequencing technology, and computational method evaluation.

These are proposed research directions, not findings demonstrated in the original study.

## 11. Related Papers

- [Use of the MLPA assay in the molecular diagnosis of gene copy number alterations in human genetic diseases](../molecular-biology/2012-stuppia-mlpa-copy-number-alterations.md) (Stuppia et al., 2012): explains the MLPA assay used for targeted exon-level CNV screening alongside long-read sequencing in homologous loci such as *STRC*/*STRCP1*.

## 12. Code and Reproduction

No companion scripts or notebooks linked yet.

[Back to Genetics](README.md) · [Papers archive](../README.md)
