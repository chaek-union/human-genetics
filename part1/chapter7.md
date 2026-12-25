# Chapter 7. Annotation and Databases for Genetic Variants

Generating a filtered VCF file from whole-exome or whole-genome sequencing (Chapter 6) solves the measurement problem, yet leaves an equally daunting interpretation problem: every human genome carries millions of sequence differences relative to the reference, and the vast majority are harmless. Identifying the single variant responsible for a patient's disorder—or prioritizing candidate alleles in a research cohort—depends on systematic **variant annotation**, global population and clinical databases, and quantitatively calibrated pathogenicity predictors.

---

## The Data Deluge Problem

When you sequence someone's genome using NGS, you get millions of differences compared to the reference genome. A typical person has:

- About 4–5 million **single-nucleotide variants (SNVs)**
- Around 400,000–500,000 small **insertions and deletions (indels)**
- Thousands of larger **structural variants**

The overwhelming question is: **which ones matter?**

Finding those needle-in-a-haystack variants requires annotation (adding meaning to each variant) and **databases** (comparing your findings to what's already known).

---

## What Is Variant Annotation?

**Variant annotation** adds biological and clinical context to each variant. For every difference you find, annotation helps answer four key questions (**Figure 7-1**):

1. **LOCATION**: Gene? Exon? Regulatory region?
2. **FUNCTION**: Protein change? Splicing effect?
3. **POPULATION**: Common or rare?
4. **CLINICAL**: Known disease association?

![Four core questions of variant annotation from genomic location to clinical classification](../assets/figures/ch07_fig01_annotation_four_questions.png)

**Figure 7-1. The four core questions of variant annotation.** (a) Genomic location (for example, *CFTR* exon 11). (b) Functional consequence (for example, the stop-gain variant `p.Gly542*`). (c) Population frequency (common vs rare). (d) Clinical relevance across the five-tier classification spectrum.

<iframe src="../assets/animations/variant-annotation.html" title="Four variants in CFTR get their location, effect, population frequency and clinical classification" loading="lazy" style="display:block;width:100%;height:595px;margin:1.5em 0 1em;border:0">

![Four variants in CFTR get their location, effect, population frequency and clinical classification](../assets/animations/variant-annotation.png)

</iframe>

The animation asks the four questions about four real variants in the *CFTR* gene. In a variant file they look alike: a position and a change of one letter. On the gene, one falls in an intron and three fall in exons. Of those three, one swaps an amino acid (missense), one leaves the amino acid unchanged (synonymous), and one turns a codon into a stop (stop-gain). Population data then show that three of the variants are common, while the stop-gain, `p.Gly542*`, is in only about 4 of every 10,000 gene copies in gnomAD. ClinVar lists it as Pathogenic for cystic fibrosis. Note that the missense variant changes the protein and is still benign, so no single question is enough.

---

## Annotation Tools

Three major software tools automate variant annotation, each with complementary strengths (**Table 7-1**).

**Table 7-1. Major variant annotation software tools and their primary strengths.**

| Tool | Primary Strength | Best Used For | Output Example |
|------|-----------------|---------------|----------------|
| **VEP** (Ensembl) | Comprehensive location mapping, regulatory regions | Whole-genome analysis including non-coding regions | "*CFTR* exon 12, stop-gain, `p.Gly542*`" |
| **ANNOVAR** | Multi-database integration, flexible filtering | Prioritizing variants from large datasets | Adds gnomAD frequencies, conservation scores, disease links |
| **SnpEff** | Automatic impact classification | Quick screening for disease-causing variants | HIGH (stop-gain), MODERATE (missense), LOW (synonymous) |

In practice, researchers often use multiple tools for cross-validation. For example, when analyzing a *CFTR* stop-gain variant:
- VEP identifies the precise location and protein change
- ANNOVAR adds population frequency data
- SnpEff flags it as HIGH impact for prioritization

---

## Variant Databases: The Three-Tier System

Variant databases form a hierarchical information structure: known variants → population frequency → clinical significance (**Figure 7-2**).

### Tier 1: dbSNP (Variant Catalog)

**What it is**: **dbSNP** is the comprehensive catalog of human genetic variation maintained by NCBI since 1998.

**Key features**:
- Over 1.1 billion variant sites
- Each variant gets a unique rs number (e.g., rs429358)
- Question answered: "Has this variant been documented?"

**Usage**: Check if your variant has an rs number. If common (>5% frequency), likely benign.

### Tier 2: gnomAD (Population Reference)

**What it is**: The **Genome Aggregation Database (gnomAD)** aggregates high-quality sequencing data from about 807,000 individuals in version 4 (including 730,947 jointly called unrelated exomes alongside whole-genome sequences) across diverse global ancestries.

**Key features**:
- Provides **allele frequencies** by population
- Question answered: "How common is this variant?"
- Critical logic: Common variants (>1%) can't cause rare, severe dominant diseases. Recessive diseases are an exception because carriers stay healthy: *CFTR* F508del, the most common cause of cystic fibrosis, has a frequency of about 1.5% in Europeans

**Example**: A novel variant in a developmental disorder patient:
- In gnomAD at 1% → probably not the cause if the disorder is dominant (too common)
- Absent from all 807,000 individuals → suspicious, investigate further

**Why diversity matters**: What's common in one population may be rare in another. Population-specific data prevents misclassification.

<iframe src="../assets/animations/matched-population.html" title="The CFTR variant Ile556Val looks rare in European data but is common in East Asian data" loading="lazy" style="display:block;width:100%;height:573px;margin:1.5em 0 1em;border:0">

![The CFTR variant Ile556Val looks rare in European data but is common in East Asian data](../assets/animations/matched-population.png)

</iframe>

The animation follows one real variant, *CFTR* p.Ile556Val, through two reference populations. In gnomAD it is in 12 of about 1.17 million gene copies from European people (0.001%), so a comparison with European data alone makes it look suspiciously rare. In East Asian people it is in 1,877 of 44,708 copies (4.2%), or about 16 of every 200 people. A variant this common cannot explain a rare, severe disease, and ClinVar lists it as Benign/Likely benign.

### Tier 3: ClinVar (Clinical Interpretation)

**What it is**: **ClinVar** is a public clinical variant database linking human variants to diseases with evidence-based classifications.

**Classification system**:

Variants are classified on a five-tier scale: **Pathogenic** (causes disease) ← **Likely Pathogenic** ← **Variant of Uncertain Significance (VUS)** ← **Likely Benign** ← **Benign** (harmless).

**Clinical workflow**:
1. Patient with suspected genetic disease → sequence relevant genes
2. Find variant → check ClinVar classification
3. If "Pathogenic" + clinical match → diagnosis confirmed
4. If "VUS" → additional evidence needed

**The VUS challenge**: Many variants lack sufficient evidence for classification. As data accumulates, VUSs get reclassified—patients often recheck results annually.

<iframe src="../assets/animations/vus-reclassified.html" title="SCN1A Ala104Asp moves from uncertain significance in 2018 to Pathogenic in 2021" loading="lazy" style="display:block;width:100%;height:552px;margin:1.5em 0 1em;border:0">

![SCN1A Ala104Asp moves from uncertain significance in 2018 to Pathogenic in 2021](../assets/animations/vus-reclassified.png)

</iframe>

The animation shows a real case from ClinVar, *SCN1A* p.Ala104Asp. In 2018 a laboratory classified it as a VUS: nobody in the population data carried it, prediction tools disagreed, and no patient with it had been described. In 2020 a hospital in Argentina reported the variant in a child with Dravet syndrome ([Juanes et al. 2020, Epilepsy & Behavior](https://doi.org/10.1016/j.yebeh.2020.107322)). It was *de novo*, meaning that neither parent carried it. The laboratory reviewed the evidence again in 2021 and changed the classification to Pathogenic. The variant itself never changed. Only the evidence about it did.

![Three-tier variant database architecture connecting dbSNP, gnomAD, and ClinVar](../assets/figures/ch07_fig02_three_tier_databases.png)

**Figure 7-2. The three-tier variant database system.** dbSNP (>1.1 billion cataloged variants, e.g., rs429358) asks whether a variant has been seen before, gnomAD (140,000+ individuals in version 2 and about 807,000 in version 4) provides population allele frequencies, and ClinVar provides evidence-based five-tier clinical classifications.

---

## Predicting Variant Pathogenicity

For variants not yet in ClinVar, computational tools predict likely functional effects from evolutionary conservation, sequence context, protein structure, and human population data (**Table 7-2**).

**Table 7-2. Computational pathogenicity predictors for coding and non-coding variants.**

| Tool | Scoring System | Interpretation Threshold | Best For |
|------|----------------|-------------------------|----------|
| **CADD** | Phred-like scale | >20 = top 1% deleterious; >30 = top 0.1% | General variant impact |
| **REVEL** | 0–1 scale | >0.5 = likely pathogenic | Missense variants in Mendelian diseases |
| **AlphaMissense** | AI-based classification | Benign/Ambiguous/Pathogenic | Structure-based predictions for 71M variants |
| **popEVE** | Proteome-wide calibrated severity score | Comparable directly across all human genes | Ranking severe missense variants proteome-wide (including proband-only WES) |

**Important limitation**: These are *predictions*, not proof. Functional studies or clinical evidence are required for confirmation, integrating multiple evidence streams together (**Figure 7-3**).

![Integration of population frequency, clinical databases, phenotype, and computational predictions for variant interpretation](../assets/figures/ch07_fig03_clinical_evidence_integration.png)

**Figure 7-3. Integration of multiple evidence sources for clinical variant interpretation.** Reliable five-tier classification requires convergence of population frequency (gnomAD and global biobanks), clinical databases (ClinVar), patient phenotype (*de novo* occurrence or family segregation), and computational predictions (CADD, REVEL, AlphaMissense; dashed arrow indicates supportive evidence only, not standalone proof).

---

## Recent Advances in Population Constraint and Variant Calibration (2025–2026)

Between 2025 and 2026, three major advances tightened the link between population-scale reference catalogs and clinical variant interpretation: deeper exome constraint modeling in gnomAD v4, proteome-wide missense calibration with `popEVE`, and formal clinical calibration of computational predictors under ClinGen standards.

### Scaling Gene Constraint in gnomAD v4: LOFTEE-2 and LOEUF-MIS

Jointly calling **730,947 unrelated exomes** on GRCh38 in **gnomAD v4** produced a near-complete catalog of human coding variants down to allele frequencies above 0.01% across five genetic ancestry groups ([Guez et al. 2026, medRxiv](https://doi.org/10.64898/2026.03.23.26349081)). Beyond denser allele-frequency filtering, this cohort demonstrated that statistical power to measure gene-level selective constraint—quantified by the **loss-of-function observed/expected upper bound fraction (LOEUF)**, explored in depth in Chapter 11—continues to climb with sample size through a projected 10 million individuals. To sharpen those gene-level maps, the gnomAD v4 release introduced **LOFTEE-2** (using `p_neutral` calibration to remove artifactual **predicted loss-of-function [pLoF]** annotations), **LOEUF-MIS** (combining pLoF variants with the top 1% most deleterious missense variants to resolve selective constraint in short genes as well as gain-of-function and dominant-negative disease genes), and Bayesian **OMELET** and **DisPo** gene-discovery scores.

### Proteome-Wide Missense Scoring with popEVE

A long-standing headache of earlier missense predictors was that scores could not be compared reliably *across* different genes: a high score in one protein did not necessarily indicate the same clinical severity as the same score in another. **popEVE** resolved this gap by coupling deep evolutionary fitness models (EVE and ESM-1v) with human population variation through a Gaussian process, placing missense severity on a single proteome-wide scale ([Orenbuch et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02400-1)). Across clinical cohorts, `popEVE` separates childhood-onset from adult-onset disease severity (p < 0.001), nominates **123 novel developmental-disorder candidate genes**, and ranks the causal *de novo* missense variant first in **98% of 513 patients** carrying severe variants using proband-only whole-exome sequencing without sequencing either parent.

### Quantitative Clinical Calibration Under ClinGen Guidelines

In clinical diagnostic laboratories, computational predictions contribute formal evidence points—supporting pathogenic (**PP3**) or supporting benign (**BP4**)—only when score cutoffs are empirically calibrated against real clinical outcomes. A 2026 benchmark calibrated **AlphaMissense**, **PrimateAI-3D**, and **REVEL** under ClinGen PP3/BP4 thresholds across ClinVar, ClinGen, and clinical whole-exome sequencing cohorts ([Zhuo et al. 2026, Genetics in Medicine](https://doi.org/10.1016/j.gim.2026.102606)). Rather than crowning a single universal winner, the calibration showed complementary strengths depending on inheritance mode (autosomal dominant versus autosomal recessive) and gene constraint (measured by **probability of loss-of-function intolerance [pLI]**). For practicing geneticists, the lesson is clear: modern AI predictors are strongest when calibrated quantitatively to clinical thresholds and integrated alongside ancestry-matched population frequencies and patient phenotypes.

---

## Genomic Annotation: The Reference Framework

Before annotating variants, we need a map of the genome showing where genes, exons, and regulatory regions are located.

### GENCODE vs RefSeq

Researchers and clinical laboratories rely on two primary reference gene catalogs—**GENCODE** and **RefSeq**—whose scope and curation philosophies serve complementary needs (**Table 7-3**).

**Table 7-3. Comparison of GENCODE and RefSeq human genome annotation sets.**

| Feature | GENCODE | RefSeq |
|---------|---------|--------|
| **Coverage** | Comprehensive: ~63,000 genes (coding + non-coding RNA) | Conservative: ~20,000 protein-coding genes |
| **Curation** | Manual + automated | Primarily manual |
| **Identifiers** | ENSG/ENST | NM_/NP_ |
| **Best for** | Research, non-coding RNA studies | Clinical diagnostics |
| **Updates** | Frequent | Less frequent, more stable |

**Clinical example**: *BRCA1* founder variant reported as "NM_007294.3:c.5266dup" using RefSeq coordinates—the standard in clinical settings.

---

## Biobanks: Connecting Genotype to Phenotype

**Biobanks** are large collections of DNA samples linked to detailed health information. They answer: "Do people with this variant have higher disease rates?"

### Major Biobanks Comparison

Large-scale population biobanks pair genomic sequencing with longitudinal health records across diverse ancestries (**Table 7-4**).

**Table 7-4. Major global population biobanks linking genetic variation to clinical phenotypes.**

| Biobank | Scale | Population | Key Strength | Representative Finding |
|---------|-------|------------|--------------|----------------------|
| **UK Biobank** | 500,000 | UK adults | NHS health records + imaging | Gene-environment interactions (coffee, sleep, heart disease) |
| **All of Us** | 245,000+ | US diversity focus | Addressing health disparities | Population-specific drug metabolism variants |
| **KOVA** | 5,305 | Korean | East Asian variant reference | 22.8% better filtering vs European databases |
| **FinnGen** | 500,000+ | Finnish | Founder effect for rare variants | Rare heart/metabolic disorder variants |
| **ToMMo** | 150,000 | Japanese (3 generations) | Gene-environment over time | Post-disaster stress/trauma genetics |

**Clinical impact**: Population-specific databases prevent misclassification. A variant common in East Asians but absent from European databases could be wrongly labeled pathogenic without appropriate reference data.

---

## Clinical Case: Integrating All Resources

**Patient**: 4-year-old with developmental delays, seizures, and abnormal brain MRI (**Figure 7-4**).

![Stepwise diagnostic variant filtering from 25,000 exome variants down to one causal SCN1A variant](../assets/figures/ch07_fig04_diagnostic_filtering_case.png)

**Figure 7-4. Diagnostic variant filtering in a 4-year-old patient with seizures.** (a) Log₁₀-scale reduction in remaining candidate variants across five steps from 25,000 whole-exome variants down to 1 causal variant. (b) Corresponding workflow steps: whole-exome sequencing, functional annotation (VEP + ANNOVAR; ~200 variants), frequency and database filtering (ClinVar + gnomAD <0.5%; 40 variants), phenotype prioritization (3 genes), and computational prediction (CADD 32, REVEL 0.89) identifying a *de novo* *SCN1A* variant causing Dravet syndrome.

**Diagnostic workflow**:

1. **25,000 variants found** (whole-exome sequencing)
2. **Annotation** (VEP + ANNOVAR) → ~200 rare variants affecting protein function
3. **Filtering** (ClinVar + gnomAD <0.5%) → 40 candidate variants
4. **Prioritization** (genes causing similar symptoms) → 3 variants in relevant genes
5. **Prediction** (CADD, REVEL, AlphaMissense) → *SCN1A* variant identified:
   - CADD: 32 (top 0.1%)
   - REVEL: 0.89 (pathogenic)
   - gnomAD: Absent
   - *De novo* (new variant, not inherited)
6. **DIAGNOSIS**: Dravet syndrome

**Outcome**:
- Diagnostic odyssey ended
- Treatment optimized (specific anti-seizure medications)
- Low recurrence risk for future children
- Family connected to support resources

---

## Why This Matters

Turning raw sequencing files into biological understanding or a clinical diagnosis depends on integrating every layer covered in this chapter. Annotation tools such as VEP, ANNOVAR, and SnpEff answer the four core questions of genomic location, protein consequence, population frequency, and clinical relevance, while the three-tier database system—dbSNP as a variant catalog, gnomAD as a population reference, and ClinVar as a curated clinical archive—distinguishes common benign polymorphisms from rare disease-causing alleles. Calibrated computational predictors (CADD, REVEL, AlphaMissense, PrimateAI-3D, and `popEVE`) extend that prioritization to previously unseen missense and non-coding variants, provided they are weighed alongside clinical phenotype, segregation, and ancestry-matched biobank data so common regional alleles are never mistaken for pathogenic mutations (**Figure 7-5**).

![Integration of evolutionary sequence conservation, ancestry-matched population constraint, and clinical predictor calibration for variant interpretation](../assets/figures/ch07_fig05_evolution_population_calibration.png)

**Figure 7-5. Integrating evolutionary conservation, ancestry-matched population constraint, and clinical calibration for variant interpretation.** (a) Cross-species evolutionary conservation (represented across vertebrate lineages) and 3D protein structure (soluble and membrane folds) provide foundational sequence-conservation and structural inputs for deep evolutionary fitness models (EVE and ESM-1v) and structure-based missense predictors such as AlphaMissense (71 million missense variants). (b) Population reference scale in gnomAD v4 (730,947 jointly called unrelated exomes among ~807,000 individuals across five genetic ancestry groups) and global biobanks (UK Biobank 500,000, FinnGen 500,000+, All of Us 245,000+, ToMMo 150,000, and KOVA 5,305, providing 22.8% better filtering than European databases) prevents ancestry misclassification—illustrated by *CFTR* p.Ile556Val (0.001% in European vs 4.2% in East Asian copies; ClinVar Benign/Likely benign)—and refines gene-level constraint via LOFTEE-2 (p_neutral artifact removal) and LOEUF-MIS (combining pLoF with the top 1% most deleterious missense variants). (c) popEVE couples deep evolutionary fitness models (EVE and ESM-1v) with human population variation via a Gaussian process onto one proteome-wide severity scale that separates childhood-onset from adult-onset disease (*p* < 0.001), nominates 123 novel developmental-disorder candidate genes, and ranks the causal *de novo* missense variant first in 98% of 513 patients from proband-only WES; in parallel, 2026 ClinGen calibration maps AlphaMissense, PrimateAI-3D, and REVEL score cutoffs to supporting benign (BP4) and pathogenic (PP3) evidence stratified by inheritance mode (AD vs AR) and gene constraint (pLI).

As population sequencing scales across global biobanks and clinics, every newly sequenced genome sharpens constraint estimates, resolves variants of uncertain significance, and reduces disparities across underrepresented ancestries. With Part 1 complete—having traced how reference genomes evolved into pangenomes, how sequencing platforms read billions of bases, how WES and WGS pipelines generate VCF files, and how databases annotate variants—we now turn in Part 2 to how individual genetic variants are classified, transmitted across generations, and translated into Mendelian human disorders.