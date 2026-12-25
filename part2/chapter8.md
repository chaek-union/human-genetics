# Chapter 8. Genetic Variants

Every human genome differs from the reference sequence at roughly four to five million positions, yet the vast majority of those differences are harmless marks of normal human diversity. Clinical and population genetics begin with a single practical problem: sorting through millions of DNA changes—from one-letter substitutions to massive chromosomal rearrangements—to recognize the rare variants that alter protein function, disturb gene regulation, and cause disease.

---

## The Molecular Basis of "Different"

When Mendel crossed purple and white pea plants, he observed predictable patterns but didn't know what caused the difference. Today, we can answer his question at the molecular level: the difference is a change in DNA sequence—a **genetic variant**.

When you sequence a genome, you don't get one string of As, Ts, Gs, and Cs. You get *millions of differences* from the reference genome (**Figure 8-1**). Understanding these differences is the foundation of modern genetics. This chapter explains what variants are, how we classify them, and what effects they have.

![Single-base DNA variant compared against a gray reference genome and taxonomy of variants, mutations, and polymorphisms](../assets/figures/ch08_fig01_genetic_variant_definition.png)

**Figure 8-1. A genetic variant is a DNA sequence difference from the reference genome.** (a) A genetic variant is a difference in DNA sequence between an individual's genome and the reference genome (gray), shown here as a single-base change (G > T, highlighted in navy). Every human genome contains approximately 4–5 million variants (~1 every 600–800 bases). (b) Relationship among neutral terminology: all variants include rare or new mutations (often disease-causing, e.g., *CFTR*) and common polymorphisms (>1% frequency, usually benign, e.g., *ABO*, including single-nucleotide polymorphisms, SNPs).

---

## Terminology: Quick Reference

The terms **mutation**, **variant**, and **polymorphism** are often used inconsistently in the literature, so clinical genomics adopts clear practical boundaries among them (**Table 8-1**).

**Table 8-1. Practical distinctions among variant, mutation, polymorphism, and SNP.**

| Term | Definition | Connotation | When to Use |
|------|------------|-------------|-------------|
| **Variant** | Any DNA sequence difference | Neutral | Default term—safe for any difference |
| **Mutation** | DNA change, especially rare or new | Often implies disease | Rare changes causing disease |
| **Polymorphism** | Common variant (>1% frequency) | Usually benign | Common variation like blood types |
| **SNP** | Single-nucleotide polymorphism | Common, benign | Pronounced "snip"—common single-base changes |

**The relationship**: All variants encompass both rare or new mutations (often disease-causing) and common polymorphisms (>1% frequency, usually benign), as illustrated in **Figure 8-1b**.

**Examples**:
- "*CFTR* mutation" = rare disease-causing change (cystic fibrosis)
- "*ABO* polymorphism" = common blood-type variants
- "Novel variant" = newly discovered difference (unknown significance)

In this chapter, we use "variant" as the default neutral term.

---

## Variant Classification Framework

Understanding variants requires multiple perspectives. The same variant can be described simultaneously by its size—such as a **single-nucleotide variant (SNV)**, an **insertion or deletion (indel)**, or a **structural variant (SV)**—as well as its genomic location, functional effect—including **loss-of-function (LoF)**, missense, or synonymous changes—and population frequency (**Figure 8-2**).

![Four-lens classification framework for genetic variants by size, genomic location, functional effect, and population frequency](../assets/figures/ch08_fig02_classification_framework.png)

**Figure 8-2. The variant classification framework.** The same genetic variant can be described simultaneously across four lenses: (a) by size (SNV 1 bp in navy, indel 1–50 bp in amber, structural variant >50 bp in teal), (b) by genomic location (2% coding exons versus 98% non-coding and regulatory regions), (c) by functional effect (synonymous, missense, or loss-of-function), and (d) by population frequency across the 1% threshold (rare <1% versus common >1%). Panels (b)–(d) use neutral monochrome diagrams so color identifies variant size exclusively.

### Comparing the Four Classification Lenses

Detecting and interpreting these variant classes depends on assay choice—particularly **whole-exome sequencing (WES)** versus **whole-genome sequencing (WGS)**—as summarized across all four lenses (**Table 8-2**).

**Table 8-2. Four classification lenses for genetic variants across detection methods and clinical interpretation.**

| Classification | Types | Detection | Clinical Importance |
|----------------|-------|-----------|---------------------|
| **By Size** | SNV, indel, structural variant | SNVs easiest; SVs need long reads | Size affects detection and impact |
| **By Location** | Coding, non-coding, regulatory | WES sees coding; WGS sees all | Location determines interpretability |
| **By Effect** | LoF, missense, synonymous | Coding effects predictable; non-coding uncertain | Effect determines pathogenicity |
| **By Frequency** | Common (>1%), rare (<1%) | All methods | Common variants rarely cause severe disease |

---

## Variants by Size

### Single-Nucleotide Variants (SNVs)

**Definition**: One base differs from the reference.

```
Reference: ...ATGCGATCG...
Your DNA:  ...ATGCTATCG...
                 ↑
              G→T change
```

**Frequency**: ~4–5 million per genome (one every 600–800 bases)

**Detection**: Easiest to detect with both WGS and WES—the "bread and butter" of variant calling

### Insertions and Deletions (Indels)

**Definition**: Small pieces of DNA added or removed (typically 1–50 bp)

**Deletion example**:

```
Reference: ...ATGCGATCG...
Variant:   ...ATG---TCG... (CGA deleted)
```

**Insertion example**: three bases (AAA) are added to the variant sequence.

```
Reference: ...ATGCGATCG...
Variant:   ...ATGCAAAGATCG... (AAA inserted)
```

**Critical factor—divisible by 3?**
- **Yes (3, 6, 9 bp)**: In-frame indel—adds or removes whole amino acids
- **No (1, 2, 4, 5 bp)**: Frameshift—scrambles everything downstream

**Frequency**: ~400,000–500,000 per genome

**Detection**: Slightly harder than SNVs, especially in repetitive regions

### Structural Variants (SVs)

**Definition**: Large-scale changes (>50 bp, often >1 kb)

**Types**:
- Large deletions (can remove entire genes)
- Duplications (extra gene copies)
- Inversions (DNA segment flipped)
- Translocations (DNA moved between chromosomes)
- Copy-number variants (CNVs)

These three size classes—SNVs, indels, and SVs—span from a single base to entire chromosomal segments (**Figure 8-3**).

![Comparison of genetic variants by size across single-nucleotide variants, indels, and structural variants](../assets/figures/ch08_fig03_variants_by_size.png)

**Figure 8-3. Variants by size: SNVs, indels, and structural variants.** Comparison of the three major size classes against a gray reference sequence: (a) single-nucleotide variants (SNVs, 1 bp, navy; ~4–5 million per genome), (b) insertions and deletions (indels, 1–50 bp, amber; ~400,000–500,000 per genome, shown with a 3 bp deletion and 3 bp insertion), and (c) structural variants (>50 bp, teal, with a cyan partner chromosome for translocation; spanning deletions, duplications, inversions, and translocations).

**Impact**: ~7,400 SVs per person (median from short-read genomes in gnomAD-SV, see Chapter 13), affecting more total bases than all SNVs combined.

Detecting structural variants depends strongly on sequencing read length and genomic coverage (**Table 8-3**).

**Table 8-3. Structural variant detection capabilities across sequencing technologies and strategies.**

| Technology | SV Detection Capability |
|------------|------------------------|
| Short-read (Illumina) | Poor—can infer but not confirm |
| Long-read (PacBio/Nanopore) | Excellent—reads span breakpoints |
| WES | Very poor—most breakpoints lie outside the captured exons |
| WGS | Good with long reads |

---

## Variants by Location and Effect

The genome isn't uniform. A variant's effect depends critically on *where* it lands.

### The 98/2 Rule

- **2% coding (exons)**: Most known disease variants occur here—effects on proteins are predictable
- **98% non-coding**: Effects on gene regulation are subtle and harder to interpret

**Why coding variants are easier**:
- Direct protein consequence (change amino acid X to Y)
- Predictable functional impact
- Well-studied in databases

**Why non-coding variants are harder**:
- Indirect effects on gene expression
- Tissue-specific or context-dependent
- Limited database information

---

## Coding Variants: Five Main Types

All coding variants affect how DNA is translated into protein. Understanding requires knowing the genetic code reads in 3-base units (codons):

```
DNA:     ATG CAT GCA TTG AAA
Protein: Met-His-Ala-Leu-Lys
```

### Comparing Coding Variant Classes

Depending on how a DNA change alters the codon sequence or reading frame, coding variants fall into five principal classes—**synonymous variants**, **missense variants**, **nonsense variants**, **frameshift variants**, and **in-frame indels**—with distinct protein and clinical consequences (**Table 8-4**).

**Table 8-4. Five major classes of protein-coding variants and their typical clinical impact.**

| Type | DNA Change | Protein Effect | Pathogenicity | Example Disease |
|------|------------|----------------|---------------|-----------------|
| **Synonymous** | `GAA` → `GAG` | Glu → Glu (same) | Usually benign | Rarely disease-causing |
| **Missense** | `GAG` → `GTG` | Glu → Val (different) | **Variable** | Sickle cell (*HBB*) |
| **Nonsense** | `CAG` → `TAG` | Gln → **Stop** | Almost always harmful | Many *CFTR* variants |
| **Frameshift** | `ATG\|CAT\|GCA` → `ATG\|CA_\|GCA` | Scrambles downstream | Almost always harmful | Duchenne muscular dystrophy |
| **In-frame indel** | `ATG\|CAT\|GCA\|TTG` → `ATG\|CAT\|TTG` | Removes or adds amino acid(s) | Variable | *EGFR* in lung cancer |

<iframe src="../assets/animations/one-codon-three-outcomes.html" title="Ribosomes read four copies of HBB that differ by one base in the same codon" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![Ribosomes read four copies of HBB that differ by one base in the same codon](../assets/animations/one-codon-three-outcomes.png)

</iframe>

The animation follows one codon of *HBB*, the gene for β-globin. Four ribosomes read four copies of the mRNA, and three copies differ from the reference by a single base in the same GAG codon. GAA still brings in glutamate (synonymous). GUG brings in valine instead (missense), which is the change that causes sickle cell disease. UAG is a stop codon, so the chain is released before the protein is finished (nonsense). In a cell, an mRNA with such an early stop codon is often destroyed by **nonsense-mediated decay** as well.

### Key Insights

**1. Synonymous (Silent)**:
- ~25% of coding changes due to codon redundancy
- Usually benign, but can affect splicing or translation efficiency

**2. Missense (Most Complex)**:
- Effect depends on amino acid properties and location
- Conservative changes (similar amino acids) are often benign
- Radical changes (charged ↔ hydrophobic) are often harmful
- **Challenge**: Many remain classified as a **variant of uncertain significance (VUS)**

**3. Loss-of-Function (LoF) = Nonsense + Frameshift**:
- Both produce truncated or absent proteins
- Almost always pathogenic (with exceptions for specific genes)
- Subject to nonsense-mediated decay (mRNA destroyed)

**4. In-Frame Indels**:
- Effect depends on what is added or removed and where
- Example: *EGFR* deletions in lung cancer make the receptor hyperactive

### Frameshift vs In-Frame Indels

Whether an indel length is divisible by three determines whether the downstream reading frame stays intact or scrambles into a premature stop codon (**Figure 8-4**).

![Reading-frame comparison between a 1 bp frameshift deletion and a 3 bp in-frame deletion](../assets/figures/ch08_fig04_frameshift_vs_inframe.png)

**Figure 8-4. Frameshift vs in-frame indels have contrasting protein consequences.** Comparison from the shared normal reading frame (`ATG|CAT|GCA|TTG|AAA`, gray, encoding Met-His-Ala-Leu-Lys): (a) a 1 bp deletion (`T` of `CAT`) shifts the downstream reading frame (coral), generating altered amino acids and a premature `TGA` stop codon that yields a truncated, non-functional protein (e.g., Duchenne muscular dystrophy); (b) a 3 bp deletion (`GCA`) preserves the downstream reading frame (teal), removing a single alanine residue while keeping the rest of the protein intact (e.g., *EGFR* deletions in lung cancer).

```
Normal:      ATG|CAT|GCA|TTG|AAA
             Met-His-Ala-Leu-Lys

Frameshift   ATG|CA_|GCA|TTG|AAA  (1 base deleted)
(1 bp del):  ATG|CAG|CAT|TGA|AA...
             Met-Gln-His-STOP ← Wrong amino acids, early stop

In-frame     ATG|CAT|___|TTG|AAA  (3 bases deleted)
(3 bp del):  ATG|CAT|TTG|AAA
             Met-His-Leu-Lys ← One amino acid missing, frame preserved
```

<iframe src="../assets/animations/shifting-frame.html" title="Deleting one, two and three bases from the same sequence and reading it again" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![Deleting one, two and three bases from the same sequence and reading it again](../assets/animations/shifting-frame.png)

</iframe>

The animation removes bases one at a time from the normal reading frame. The white boxes are the reading frame, which starts at ATG and does not move, and the bars mark the original codons. After one or two bases are lost, every later base sits in a different box, so the codons and amino acids change. After the third, the sequence has moved by exactly one codon and the original codons fit the boxes again. Only alanine is missing. The deleted base here is the G of GCA, while the 1-base example deletes the T of CAT. Both shift the frame and create the same TGA stop codon.

---

## Non-Coding Variants: More Complex, Less Understood

### Splice-Site Variants: Breaking the Cut-and-Paste

**Background**: Genes have introns (removed) and exons (kept). Splicing happens at precise **canonical splice sites**:
- 5′ splice site (donor): GT
- 3′ splice site (acceptor): AG

**Canonical splice-site variants (`GT` → `AT` or `AG` → `AA`)**:
- Splicing usually fails catastrophically
- Intron retained, exon skipped, or cryptic sites used
- Usually causes loss of function

**Example**: *BRCA2* splice-site mutations → nonfunctional protein → hereditary breast cancer

<iframe src="../assets/animations/broken-splice-site.html" title="Splicing before and after the donor site of intron 2 changes from GT to AT" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![Splicing before and after the donor site of intron 2 changes from GT to AT](../assets/animations/broken-splice-site.png)

</iframe>

The animation splices a schematic gene with three exons. In normal splicing, the start of each intron (GU in RNA, GT in DNA) joins an A near the end of the intron, the exons are joined, and the looped intron is released. When the GT of intron 2 becomes AT, that donor site no longer works. Exon 2 may be skipped, intron 2 may be retained, or a cryptic GU inside the intron may be used. A real variant can produce one of these mRNAs or a mixture of them.

**Near-splice variants**:
- Within ~10–20 bp of splice sites
- Can weaken splicing without breaking it
- Harder to predict effects

### Regulatory Variants: Affecting Gene Expression

Regulatory variants act through distinct non-coding elements positioned near or far from their target genes (**Table 8-5**).

**Table 8-5. Non-coding regulatory elements affected by genetic variants.**

| Element | Location | Effect | Example |
|---------|----------|--------|---------|
| Promoter | Near gene start | Affects transcription initiation | *HBB* promoter → β-thalassemia |
| Enhancer | Can be 100+ kb away | Increases gene expression | *MYC* enhancer → cancer |
| 5′ untranslated region (5′ UTR) | Before start codon | Affects translation efficiency | Various |
| 3′ untranslated region (3′ UTR) | After stop codon | Affects mRNA stability, miRNA binding | *TP53* 3′ UTR → cancer risk |

**Challenge**: Unlike coding variants (direct amino acid change), regulatory effects are:
- Tissue-specific
- Context-dependent
- Difficult to quantify (how much expression change matters?)
- Hard to connect to distant genes

### Deep Intronic and Intergenic Variants

**Most are neutral**, but exceptions exist:
- Cryptic splice-site creation
- Hidden regulatory elements
- Long-range chromatin interactions

**Bottom line**: These are hardest to interpret—an active research area.

---

## Clinical Interpretation: Which Variants Matter?

When you sequence a genome and find millions of variants, you need a systematic filtering approach.

### The Clinical Filtering Pipeline

Sequential filters narrow ~4–5 million detected whole-genome variants down to a handful of likely causal candidates (**Figure 8-5**).

![Five-step clinical variant filtering funnel narrowing millions of whole-genome variants to candidate causal variants](../assets/figures/ch08_fig05_filtering_funnel.png)

**Figure 8-5. The clinical variant filtering funnel.** (a) Log₁₀-scale approximate candidate variant count ranges across sequential whole-genome filtering steps, narrowing from ~4–5 million detected variants (gray range bars) to 1–3 likely causal variants (coral). (b) Row-aligned filtering criteria: population frequency (>1% removed), genomic location (coding plus splice sites), gene relevance (phenotype match), effect prediction (LoF or pathogenic missense), and inheritance with family data.

### Evidence Integration Framework

**Strong evidence for pathogenicity**:
- ✓ Nonsense or frameshift in disease-relevant gene
- ✓ Rare (<0.01%) or absent in population databases
- ✓ High-constraint gene (probability of loss-of-function intolerance, pLI >0.9)
- ✓ Segregates with disease in family
- ✓ Matches known inheritance pattern
- ✓ Functional studies confirm effect

**Uncertain significance (VUS)**:
- ? Missense in relevant gene
- ? Moderate frequency (0.1–1%)
- ? Conflicting computational predictions
- ? Limited family data
- ? Novel variant, no prior reports

**Likely benign**:
- ✗ Common in population (>1%)
- ✗ Synonymous in non-splice region
- ✗ Multiple computational predictions: benign
- ✗ Seen in healthy individuals with same phenotype

---

## Practical Example: Interpreting a Novel Variant

Consider a child with developmental delays in whom WES detects a novel variant in the *KMT2D* gene. Clinical interpretation evaluates five complementary lines of evidence in sequence:

- **Population frequency**: The variant is absent from hundreds of thousands of reference individuals in gnomAD, supporting extreme rarity.
- **Variant consequence**: The DNA change introduces a premature stop codon (a nonsense variant), predicting loss of function.
- **Gene relevance and constraint**: *KMT2D* is the established Kabuki syndrome gene matching the child's phenotype and exhibits extreme intolerance to loss of function (pLI = 1.0).
- **Inheritance pattern**: Parental testing confirms the variant arose *de novo*—absent in both unaffected parents—fitting autosomal dominant inheritance for Kabuki syndrome.
- **Clinical databases and literature**: ClinVar and published cohorts classify numerous *de novo* *KMT2D* loss-of-function variants as pathogenic for Kabuki syndrome.

Together, these five lines of evidence classify the variant as pathogenic and establish a molecular diagnosis explaining the patient's phenotype.

---

## WGS vs WES: What Can You Detect?

Choosing between WES and WGS depends on which classes of genomic variation are most likely to explain a patient's phenotype (**Table 8-6**).

**Table 8-6. Variant classes detectable by whole-genome sequencing versus whole-exome sequencing.**

| Variant Type | WGS | WES | Notes |
|--------------|-----|-----|-------|
| Coding SNVs/indels | Yes | Yes | Both excellent |
| Splice sites (canonical) | Yes | Yes | WES captures exon boundaries |
| Deep intronic | Yes | No | WES misses most introns |
| Regulatory (promoter/enhancer) | Yes | No | WES misses non-coding |
| Structural variants | Limited | Poor | WES poor; WGS with long reads best |

In clinical diagnostics, testing often starts with WES when a Mendelian coding disorder is suspected because protein-coding exons and canonical splice sites make up roughly 2% of the genome yet account for most well-characterized pathogenic alleles. When WES is negative—or when deep intronic, regulatory, or large structural causes are suspected—WGS (ideally paired with long-read sequencing) provides the breadth needed to inspect the remaining 98% of the genome.

Every variant call ultimately sits at the intersection of scale (SNV, indel, or structural variant), genomic location, predicted molecular consequence, and population frequency. Loss-of-function changes such as nonsense, frameshift, and canonical splice-site variants typically disrupt protein production, synonymous variants are usually neutral, and missense variants span a wide spectrum that frequently leaves novel changes as variants of uncertain significance until population frequency, gene constraint, family segregation, and functional evidence converge. Knowing what kinds of variants exist raises the next question: where do these four to five million differences come from, and how do they pass from parents to children? That transmission story is the subject of Chapter 9.
