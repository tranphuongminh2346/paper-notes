---
title: "Inferring protein from transcript abundances using convolutional neural networks"
authors:
  - Patrick Maximilian Schwehn
  - Pascal Falter-Braun
year: 2025
journal: "BioData Mining"
doi: "10.1186/s13040-025-00434-z"
paper_url: "https://doi.org/10.1186/s13040-025-00434-z"
date_read: "2026-11-29"
category: "machine-learning"
tags:
  - Bioinformatics
  - Machine Learning
  - CNN
  - Transcriptomics
  - Proteomics
difficulty: "Intermediate"
reading_status: "Completed"
---

# Inferring protein from transcript abundances using convolutional neural networks

## 1. Paper Information

| Field | Details |
| :--- | :--- |
| Title | Inferring protein from transcript abundances using convolutional neural networks |
| Authors | Patrick Maximilian Schwehn, Pascal Falter-Braun |
| Year | 2025 |
| Journal | BioData Mining |
| DOI | [10.1186/s13040-025-00434-z](https://doi.org/10.1186/s13040-025-00434-z) |
| Link | [https://doi.org/10.1186/s13040-025-00434-z](https://doi.org/10.1186/s13040-025-00434-z) |
| Category | [Machine Learning](README.md) |
| Reading status | `Completed` |
| Difficulty | Intermediate |
| Date read | 2026-11-29 |

Citation: Patrick Maximilian Schwehn, Pascal Falter-Braun (2025). Inferring protein from transcript abundances using convolutional neural networks. *BioData Mining*, 18(1):18. https://doi.org/10.1186/s13040-025-00434-z

## 2. Research Question

Although mRNA abundance is often used as a proxy for gene expression, it does not reliably match protein levels because of post-transcriptional regulation, translation efficiency, and protein turnover. This study tests whether species-specific convolutional neural networks (CNNs) can predict protein abundance from mRNA abundance and sequence data in *Homo sapiens* and *Arabidopsis thaliana*. It asks four questions:

1. Can CNNs predict protein abundance more accurately from mRNA levels and sequence inputs?
2. Which sequence-derived inputs contribute most to predictive accuracy?
3. Are the same inputs informative in humans and *Arabidopsis thaliana*?
4. Does adding cellular-context expression data improve predictions further?

## 3. Background

- Transcript abundance is the relative amount of mRNA produced from a gene, usually quantified via RNA-seq (here in TPM).
- Protein abundance is the quantity of protein present in a sample, estimated here by mass spectrometry using iBAQ.
- Protein-to-mRNA ratio (PTR) links protein levels to transcript levels and depends on translation, RNA stability, and protein degradation.
- Untranslated regions (5' and 3' UTRs) are non-coding mRNA segments that can carry motifs controlling stability and translation.
- Codon usage is the relative frequency of synonymous codons in a coding sequence, which can affect translation rate.
- Convolutional neural networks (CNNs) learn local sequence motifs directly from nucleotide or amino acid sequences.

## 4. Hypothesis and Objectives

### Objectives

- Train CNN-based models on matched tissue transcriptomes and proteomes from *H. sapiens* and *A. thaliana*.
- Predict gene-specific slope and intercept parameters linking transcript and protein abundance on unseen genes.
- Compare sequence feature contributions across species and test whether adding expression profiles of other genes helps.

### Inferred Hypotheses

- Sequence motifs and compositional properties in UTRs, coding sequences, and proteins explain part of the variation in protein-to-mRNA relationships across genes.
- Incorporating expression levels of regulatory genes might capture tissue-specific post-transcriptional control if enough conditions are available.

## 5. Methodology

### Datasets

The authors used matched transcriptomic (TPM) and proteomic (iBAQ) measurements across 29 human tissues (7,606 genes) and 30 *Arabidopsis thaliana* tissues (11,230 genes).

### Inputs and architecture

Inputs included 5' and 3' UTRs, coding sequences, protein sequences, codon usage, nucleotide and amino acid composition, and sequence contexts around start and stop codons. Dense layers processed numerical counts and frequencies, while convolutional layers extracted local motifs from raw nucleotide and amino acid sequences. Rather than predicting raw abundance directly, the network predicted two gene-specific parameters:

$$\log_2(\text{iBAQ}) = a \times \log_2(\text{TPM}) + b$$

where $a$ is the slope and $b$ is the intercept. Models were evaluated using repeated tenfold cross-validation and held-out test genes, and learned weights and motifs were inspected afterwards.

## 6. Results and Figures

Note: Detailed panel-by-panel figure numbers can be added later. Main findings from my reading notes:

1. Transcript-to-protein slopes varied widely across genes, from strong positive correlations to weak, flat, or negative trends across tissues.
2. The combined model reached $R^2 = 0.30$ for *Homo sapiens* and $R^2 = 0.32$ for *Arabidopsis thaliana* on unseen genes. For humans, the authors reported nearly a 50% gain over previous sequence-based baselines, though most variance remained unexplained.
3. Informative inputs differed by species: amino acid composition contributed strongly in humans, whereas codon usage performed well in *Arabidopsis*. Coding and protein sequences also helped, and several learned motifs matched known translation initiation and mRNA-processing signals.
4. Adding transcript abundances of other potentially regulatory genes produced little gain, likely because 29 to 30 tissues are too few to learn complex context-dependent interactions.

## 7. Discussion and Interpretation

Sequence-based CNNs improve protein prediction over earlier sequence baselines and recover known regulatory motifs, showing that sequence alone encodes real post-transcriptional signal. At the same time, $R^2$ values near 0.30 and the weak gain from extra expression inputs show that static sequence features and small tissue panels still miss much of dynamic cellular regulation.

## 8. Strengths and Limitations

### Strengths

1. Integrates matched transcriptomics, proteomics, and multi-part sequence inputs in one framework.
2. Compares *H. sapiens* and *A. thaliana* side by side to reveal species-specific sequence effects.
3. Inspects learned weights and motifs to link model behaviour back to known biology.
4. Evaluates generalisation on held-out test genes.

### Limitations

1. $R^2$ around 0.30 leaves most variation in protein abundance unexplained.
2. Only 29 to 30 tissues limit the model's ability to learn condition-dependent regulation.
3. Sequence similarity among homologous genes across train and validation splits could cause data leakage and inflate scores.
4. Learned motifs indicate statistical association, not direct causal regulation.
5. Dynamic translation control, protein turnover, and stress responses are not explicitly modelled.

## 9. My Understanding

### 9.1. Why does mRNA abundance not always predict protein abundance?

Transcription sets how much mRNA is produced, but downstream steps control how much protein actually builds up. A transcript can be abundant yet poorly translated, or its protein may be degraded quickly. Two genes with similar mRNA levels can therefore end up with very different protein abundances.

### 9.2. Why can CNNs improve prediction?

Instead of relying only on hand-picked summary statistics like base composition, convolutional filters scan raw sequences for local motifs tied to regulatory mechanisms. That does not mean CNNs always beat simpler models; whether they help depends on dataset size, task structure, and how well splits prevent leakage.

### 9.3. What stood out most?

Two results stood out to me. First, different sequence properties mattered most in humans versus *Arabidopsis*, which implies that predictive rules learned in one organism may not transfer cleanly to another. Second, adding transcript levels of other genes barely changed accuracy, showing that adding more inputs does not help when sample diversity is too small to support them.

### 9.4. What can we learn from the model's features?

Recovering known regulatory motifs suggests the network is learning biologically meaningful sequence patterns rather than pure noise. Still, predictive importance does not prove causality, so any newly discovered motif would need experimental testing to confirm a regulatory role.

## 10. Questions and Future Directions

### Explaining protein abundance predictions with XAI

Although the authors examined learned weights, follow-up work could apply explainable AI (XAI) methods to compare feature attributions and interactions across both species:

1. Which sequence inputs drive predictions most strongly across individual genes?
2. How does the relative weight of codon usage, UTR motifs, amino acid composition, and coding sequences differ between humans and *Arabidopsis*?
3. Do Integrated Gradients, SHAP, and systematic feature ablation agree on the top motifs?
4. How sharply does accuracy drop when specific sequence modules are removed?
5. Do top attributed motifs match known mechanisms of translation control and protein stability?

Even with stronger interpretability methods, high attribution scores would remain correlational and would still require wet-lab validation. These are proposed follow-up ideas, not findings shown in Schwehn & Falter-Braun (2025).

## 11. Related Papers

- [Deep learning improves prediction of CRISPR–Cpf1 guide RNA activity](../bioinformatics/2018-kim-deep-learning-crispr-cpf1.md) (Kim et al., 2018): also applies CNNs to biological sequences to predict molecular activity.

## 12. Code and Reproduction

No companion scripts or notebooks linked yet.

[Back to Machine Learning](README.md) · [Papers archive](../README.md)
