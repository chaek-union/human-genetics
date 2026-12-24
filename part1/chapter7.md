# Chapter 7. Annotation and Databases for Genetic Variants

## The Data Deluge Problem

When you sequence someone's genome using NGS, you get millions of differences compared to the reference genome. A typical person has:

- About 4–5 million **single-nucleotide variants (SNVs)**
- Around 400,000–500,000 small **insertions and deletions (indels)**
- Thousands of larger **structural variants**

The overwhelming question is: **which ones matter?**

Finding those needle-in-a-haystack variants requires **annotation** (adding meaning to each variant) and **databases** (comparing your findings to what's already known).

---

## What Is Variant Annotation?

**Variant annotation** adds biological and clinical context to each variant. For every difference you find, annotation helps answer four key questions (Figure 7-1):

1. **LOCATION**: Gene? Exon? Regulatory region?
2. **FUNCTION**: Protein change? Splicing effect?
3. **POPULATION**: Common or rare?
4. **CLINICAL**: Known disease association?

![Four core questions of variant annotation from genomic location to clinical classification](../assets/figures/chapter7_fig1_v2.png)

**Figure 7-1. The four core questions of variant annotation.** (a) Genomic location (for example, *CFTR* exon 11). (b) Functional consequence (for example, the stop-gain variant `p.Gly542*`). (c) Population frequency (common vs rare). (d) Clinical relevance across the five-tier classification spectrum.

<iframe src="../assets/animations/variant-annotation.html" title="Four variants in CFTR get their location, effect, population frequency and clinical classification" loading="lazy" style="display:block;width:100%;height:595px;margin:1.5em 0 1em;border:0">

![Four variants in CFTR get their location, effect, population frequency and clinical classification](../assets/animations/variant-annotation.png)

</iframe>

The animation asks the four questions about four real variants in the *CFTR* gene. In a variant file they look alike: a position and a change of one letter. On the gene, one falls in an intron and three fall in exons. Of those three, one swaps an amino acid (missense), one leaves the amino acid unchanged (synonymous), and one turns a codon into a stop (stop-gain). Population data then show that three of the variants are common, while the stop-gain, `p.Gly542*`, is in only about 4 of every 10,000 gene copies in gnomAD. ClinVar lists it as Pathogenic for cystic fibrosis. Note that the missense variant changes the protein and is still benign, so no single question is enough.

---

## Annotation Tools

Three major tools automate variant annotation. Each has distinct strengths:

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

Variant databases form a hierarchical information structure: known variants → population frequency → clinical significance (Figure 7-2).

### Tier 1: dbSNP (Variant Catalog)

**What it is**: The comprehensive catalog of human genetic variation maintained by NCBI since 1998.

**Key features**:
- Over 1.1 billion variant sites
- Each variant gets a unique rs number (e.g., rs429358)
- Question answered: "Has this variant been documented?"

**Usage**: Check if your variant has an rs number. If common (>5% frequency), likely benign.

### Tier 2: gnomAD (Population Reference)

**What it is**: High-quality sequencing data from about 807,000 individuals (version 4) across diverse populations.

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

**What it is**: Clinical variant database linking variants to diseases with evidence-based classifications.

**Classification system**:

Variants are classified on a five-tier scale: **Pathogenic** (causes disease) ← **Likely Pathogenic** ← **VUS** (Variant of Uncertain Significance) ← **Likely Benign** ← **Benign** (harmless).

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

![Three-tier variant database architecture connecting dbSNP, gnomAD, and ClinVar](../assets/figures/chapter7_fig2_v2.png)

**Figure 7-2. The three-tier variant database system.** dbSNP (>1.1 billion cataloged variants, e.g., rs429358) asks whether a variant has been seen before, gnomAD (140,000+ individuals in version 2 and about 807,000 in version 4) provides population allele frequencies, and ClinVar provides evidence-based five-tier clinical classifications.

---

## Predicting Variant Pathogenicity

For variants not yet in ClinVar, computational tools predict likely effects:

| Tool | Scoring System | Interpretation Threshold | Best For |
|------|----------------|-------------------------|----------|
| **CADD** | Phred-like scale | >20 = top 1% deleterious; >30 = top 0.1% | General variant impact |
| **REVEL** | 0–1 scale | >0.5 = likely pathogenic | Missense variants in Mendelian diseases |
| **AlphaMissense** | AI-based classification | Benign/Ambiguous/Pathogenic | Structure-based predictions for 71M variants |

**Important limitation**: These are *predictions*, not proof. Functional studies or clinical evidence are required for confirmation, integrating multiple evidence streams together (Figure 7-3).

![Integration of population frequency, clinical databases, phenotype, and computational predictions for variant interpretation](../assets/figures/chapter7_fig3_v2.png)

**Figure 7-3. Integration of multiple evidence sources for clinical variant interpretation.** Reliable five-tier classification requires convergence of population frequency (gnomAD and global biobanks), clinical databases (ClinVar), patient phenotype (*de novo* occurrence or family segregation), and computational predictions (CADD, REVEL, AlphaMissense; dashed arrow indicates supportive evidence only, not standalone proof).

---

## Genomic Annotation: The Reference Framework

Before annotating variants, we need a map of the genome showing where genes, exons, and regulatory regions are located.

### GENCODE vs RefSeq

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

Biobanks are large collections of DNA samples linked to detailed health information. They answer: "Do people with this variant have higher disease rates?"

### Major Biobanks Comparison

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

**Patient**: 4-year-old with developmental delays, seizures, and abnormal brain MRI (Figure 7-4).

![Stepwise diagnostic variant filtering from 25,000 exome variants down to one causal SCN1A variant](../assets/figures/chapter7_fig4_v2.png)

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

Variant annotation databases and tools enable:

**Research**:
- Discover new disease genes
- Identify drug targets
- Study human evolution

**Medicine**:
- Diagnose rare genetic diseases
- Guide cancer treatment
- Predict drug response
- Assess disease risk

**Global Health**:
- Combat health disparities through diverse reference data
- Build collective knowledge that benefits all patients
- Understand that most genetic variation is benign—diversity is normal

As sequencing becomes widespread, every genome sequenced adds to our collective knowledge, making the next diagnosis faster and more accurate.

---

## Key Takeaways

- **Annotation adds meaning** to millions of variants through four key questions: location, function, population frequency, and clinical significance.
- **Three-tier database system**: dbSNP (catalog) → gnomAD (frequency) → ClinVar (clinical interpretation).
- **Multiple tools complement each other**: Use VEP, ANNOVAR, and SnpEff together, and combine CADD, REVEL, and AlphaMissense predictions with clinical and functional evidence.
- **Population diversity is essential**: Reference data must match patient ancestry to avoid misclassifying common population variants as pathogenic.
- **Integration is key**: Clinical diagnosis requires combining annotation tools, databases, pathogenicity prediction, and biobank data into a coherent workflow.