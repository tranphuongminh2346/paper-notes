---
title: "Use of the MLPA assay in the molecular diagnosis of gene copy number alterations in human genetic diseases"
authors:
  - Liborio Stuppia
  - Ivana Antonucci
  - Giandomenico Palka
  - Valentina Gatta
year: 2012
journal: "International Journal of Molecular Sciences"
doi: "10.3390/ijms13033245"
paper_url: "https://doi.org/10.3390/ijms13033245"
date_read: "2026-12-02"
category: "molecular-biology"
tags:
  - Molecular Diagnostics
  - Human Genetics
  - Copy Number Variation
  - MLPA
difficulty: "Introductory"
reading_status: "Completed"
---

# Use of the MLPA assay in the molecular diagnosis of gene copy number alterations in human genetic diseases

## 1. Paper Information

| Field | Details |
| :--- | :--- |
| Title | Use of the MLPA assay in the molecular diagnosis of gene copy number alterations in human genetic diseases |
| Authors | Liborio Stuppia, Ivana Antonucci, Giandomenico Palka, Valentina Gatta |
| Year | 2012 |
| Journal | International Journal of Molecular Sciences |
| DOI | [10.3390/ijms13033245](https://doi.org/10.3390/ijms13033245) |
| Link | [https://doi.org/10.3390/ijms13033245](https://doi.org/10.3390/ijms13033245) |
| Category | [Molecular Biology](README.md) |
| Reading status | `Completed` |
| Difficulty | Introductory |
| Date read | 2026-12-02 |

Citation: Stuppia, L., Antonucci, I., Palka, G., & Gatta, V. (2012). Use of the MLPA assay in the molecular diagnosis of gene copy number alterations in human genetic diseases. *International Journal of Molecular Sciences*, 13(3):3245–3276. https://doi.org/10.3390/ijms13033245

## 2. Research Question

This review examines how Multiplex Ligation-dependent Probe Amplification (MLPA) works and how it is applied in clinical molecular diagnostics to detect exon-level and gene-level copy number alterations in human genetic diseases.

## 3. Background

Copy number variations (CNVs) are deletions or duplications that change the number of copies of a DNA segment. They can span whole genes or single exons and cause many inherited disorders. Routine sequencing methods focused on point mutations often miss heterozygous exon deletions or duplications, so targeted dosage assays like MLPA became standard in diagnostic laboratories.

## 4. Hypothesis and Objectives

As a review article, this paper does not test a single experimental hypothesis. Its aims are to:

- Explain the molecular mechanism and five-step workflow of MLPA.
- Summarise diagnostic applications of MLPA across inherited human disorders and methylation-sensitive assays.
- Outline the main technical strengths and failure modes that clinicians and scientists need to consider when interpreting MLPA dosage ratios.

## 5. Methodology

MLPA follows five main steps:

1. DNA denaturation and overnight hybridisation of locus-specific probes to the target genomic DNA.
2. Ligation of two adjacent probe oligonucleotides bound side by side on the target sequence.
3. PCR amplification of ligated probes using a single universal primer pair.
4. Separation of amplified probe fragments by length via capillary electrophoresis.
5. Relative copy number calculation by comparing normalised peak heights against internal reference probes and diploid control samples.

A central aspect of MLPA is that PCR amplifies the ligated probes rather than the original genomic DNA templates.

## 6. Results and Figures

This review synthesises clinical applications rather than reporting a new primary experimental dataset. Main diagnostic applications covered include:

- Detecting single-exon and multi-exon deletions or duplications in inherited disease genes such as *DMD*, *SMN1*, and *PMP22*.
- Assessing DNA methylation status at imprinted loci and disease-associated promoters using Methylation-Specific MLPA (MS-MLPA).
- Serving as a targeted confirmation test alongside sequencing or microarray screening when CNVs are suspected.

## 7. Discussion and Interpretation

MLPA fills a practical diagnostic gap between single-gene Sanger sequencing and genome-wide microarrays or whole-genome sequencing. Since all ligated probes share one universal primer pair and separate cleanly by fragment length, a single reaction can measure relative copy number across dozens of exons simultaneously. Dosage drops must be interpreted carefully because a point variant at a probe ligation site can mimic an exon deletion and needs orthogonal confirmation.

## 8. Strengths and Limitations

### Strengths

- Analyses multiple genomic regions simultaneously in one reaction tube.
- Detects single-exon deletions and duplications that conventional sequencing can miss.
- Uses a straightforward laboratory workflow requiring relatively small amounts of input DNA.
- Works well for confirming suspected CNVs from other assays.

### Limitations

- Only interrogates genomic regions specifically targeted by the designed probes.
- Cannot routinely detect balanced rearrangements such as inversions or balanced translocations.
- Single-nucleotide variants or small indels at probe binding or ligation sites can prevent ligation and create false deletion signals.
- Does not reveal exact sequence breakpoints for most structural variants.

## 9. My Understanding

### 9.1. Why are two adjacent probes required?

Splitting each probe into two adjacent oligonucleotides enforces specificity at two levels. Each half-probe carries only one of the two universal PCR primer sequences, so unligated probes cannot be amplified during PCR. Ligation only happens when both halves hybridise right next to each other on the matching genomic sequence. Because DNA ligase is sensitive to even a single-base mismatch right at the junction, this step ensures that only alleles matching the target sequence get joined and amplified.

### 9.2. Why can MLPA distinguish one copy from two copies?

Every probe pair carries a stuffer sequence of distinct length so its PCR product forms a separate peak on capillary electrophoresis. Because all ligated probes are amplified by the same universal primer pair in the same reaction, amplification efficiency stays consistent across loci, keeping peak height proportional to the starting DNA copy number. After normalising each target peak against internal reference probes and a normal diploid control (two copies = ratio around 1.0), a heterozygous deletion (one copy) drops the relative peak ratio to roughly 0.5, while a duplication (three copies) raises it to roughly 1.5.

### 9.3. Why is PCR alone insufficient for reliable relative copy-number analysis?

In standard multiplex PCR, each target exon needs its own primer pair with different melting temperatures and binding kinetics. Over 25 to 35 exponential cycles, small differences in amplification efficiency between primer pairs cause large distortions in final product ratios. Endpoint PCR also enters a plateau phase where reagents become limiting, so samples starting with one copy versus two copies can finish with nearly identical band intensities, making reliable dosage comparisons impossible without a shared primer strategy or quantitative real-time monitoring.

### 9.4. How could MLPA help identify deletions in STRC-related hearing loss?

Heterozygous or homozygous *STRC* deletions are a frequent cause of mild-to-moderate sensorineural hearing loss, yet short-read sequencing struggles to call *STRC* copy number accurately because the *STRCP1* pseudogene is roughly 98% identical. In an MLPA assay, the ligation junction between two adjacent half-probes can be placed directly over nucleotide positions that differ between *STRC* and *STRCP1*. Because ligase rejects mismatches at the junction, only genuine *STRC* copies ligate and amplify, allowing clear detection of one-copy deletions (ratio ~0.5) or homozygous losses. Once MLPA confirms a heterozygous *STRC* deletion, targeted long-read Nanopore sequencing (as in Moteki et al., 2025) can then interrogate the remaining *STRC* allele for pathogenic point variants.

## 10. Questions and Future Directions

One computational follow-up direction would be to benchmark copy number estimates from MLPA against sequencing-based CNV callers (from both short-read and long-read datasets), focusing specifically on clinically relevant genes with highly homologous pseudogenes such as *STRC*/*STRCP1* or *SMN1*/*SMN2*. Comparing concordance, false-positive rates caused by probe-site SNVs, and breakpoint resolution could help define when MLPA remains necessary as an orthogonal clinical check. These are proposed follow-up ideas, not results from Stuppia et al. (2012).

## 11. Related Papers

- [Targeted long-read nanopore sequencing as a complementary approach for detecting STRC variants and distinguishing the STRCP1 pseudogene](../genetics/2025-moteki-long-read-nanopore-strc.md) (Moteki, Nishio & Usami, 2025): pairs with CNV screening of heterozygous *STRC* deletions to detect pathogenic SNVs on the remaining allele.

## 12. Code and Reproduction

No companion scripts or notebooks linked yet.

[Back to Molecular Biology](README.md) · [Papers archive](../README.md)
