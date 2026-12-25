# Chapter 4. From Single Reference to Pangenome

T2T-CHM13 is a remarkable achievement—the first complete, gapless human genome. But it has a fundamental limitation: it represents only one genome source. As we discussed in Chapter 3, this isn't unique to CHM13—*any single genome* can't capture human genetic diversity.

Why does this matter? Because humans are incredibly diverse genetically. If you compare your genome to someone else's, you'll find millions of differences—small changes in single DNA letters (called **SNPs**, or single-nucleotide polymorphisms), along with larger changes where chunks of DNA are inserted, deleted, duplicated, or rearranged. These larger changes are called **structural variants (SVs)**.

Here's why a single reference is problematic:

**The medication response problem**: Imagine a drug that works by binding to a specific protein. The gene for this protein has a common structural variant in East Asian populations—a small insertion that slightly changes the protein's shape. If your reference genome doesn't include this variant, you might miss why the drug works differently in these patients.

**The diagnosis problem**: A patient of African ancestry has a large deletion in a gene region. Is this a disease-causing mutation, or a normal variant common in their population? A single reference genome built from only a few people can't tell you—but a diverse pangenome can.

The solution? Don't use just one reference genome—use many (**Figure 4-1**).

![Alignment of diverse genomes to a single linear reference versus a multi-haplotype pangenome](../assets/figures/ch04_fig01_single_vs_multiple_reference.png)

**Figure 4-1. Why a single reference genome is not enough.** (a) When genomes from diverse individuals are aligned to a single linear reference (GRCh38), population variants appear as mismatches, unmapped deletion gaps, or unplaced insertions. (b) When a pangenome provides multiple ancestry-diverse reference haplotypes (4 representative haplotypes A–D of 94 HPRC haplotypes shown schematically), each individual aligns closely to a matching reference with only minor private variant ticks remaining.

---

## What Is a Pangenome?

A **pangenome** is a collection of multiple complete, high-quality genome sequences from diverse individuals, designed to capture the full range of genetic variation in a population or species. Instead of comparing everyone's DNA to a single reference, you compare it to a set of genomes representing different ancestries.

**The textbook analogy**: If a single reference genome is like having one textbook, a pangenome is like having a library. Different books might explain the same concept in different ways, include different examples, or contain chapters the others don't have. By consulting multiple books, you get a more complete understanding (**Figure 4-2**).

![Single linear reference backbone compared with a branching pangenome variation graph](../assets/figures/ch04_fig02_linear_vs_pangenome_graph.png)

**Figure 4-2. Linear reference vs pangenome graph.** (a) A single linear reference (GRCh38, corresponding to Haplotype 1) forces SNPs, insertions, and deletions to be encoded as deviations outside one backbone. (b) A pangenome variation graph aligns identical regions into shared sequence nodes and branches cleanly at each variant coordinate (SNP bubble, insertion loop, and deletion bypass) while preserving continuous paths for all three haplotypes.

The animation below builds a small pangenome graph from four sequences of the same region. Letters that all four share merge into one stretch, and the path splits only at a SNP, an insertion, and a deletion. Each sequence remains in the graph as its own path, so following that path returns the original letters.

<iframe src="../assets/animations/pangenome-graph.html" title="How four sequences become one pangenome graph" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![How four sequences become one pangenome graph](../assets/animations/pangenome-graph.png)

</iframe>

### The Human Pangenome Reference Consortium (HPRC)

In 2023, the **Human Pangenome Reference Consortium (HPRC)** released the first draft human pangenome ([Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x)). It includes complete, high-quality genome sequences from **47 individuals** carefully selected to represent global genetic diversity:

- **African ancestry**: 51% (Gambian, African Caribbean, Mende, Yoruba, Esan, Maasai, African American)
- **American populations**: 34% (Puerto Rican, Colombian, Peruvian)
- **Asian populations**: 13% (Chinese, Vietnamese, Punjabi)
- **European ancestry**: 2% (one Ashkenazi Jewish individual)

Because humans are diploid (we have two copies of each chromosome—one from each parent), these 47 individuals provide 94 **haplotypes**—94 distinct chromosome sequences (**Figure 4-3a**).

![Genetic diversity and ancestry composition of the 47 individuals in the HPRC draft pangenome](../assets/figures/Liao2023-Nature-Figure1.png)

**Figure 4-3. Genetic diversity in the HPRC pangenome.** In panel (a), principal component analysis (left) and population counts (right) show that the 47 HPRC samples span major global ancestries: African (51%), American (34%), Asian (13%), and European (2%). Panels (b–j) summarize acrocentric alignments, assembly contiguity, haplotype accuracy, reliability across repeat classes, and alignment coverage across the 94 haplotypes. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

---

## What the Pangenome Revealed

The draft human pangenome expanded our view across four major classes of human genetic variation (**Figure 4-4**).

![Four classes of human genetic variation captured more accurately by the HPRC draft pangenome](../assets/figures/ch04_fig04_pangenome_variation_types.png)

**Figure 4-4. Types of variation revealed by the pangenome.** The HPRC draft pangenome (94 haplotypes) improves detection across four major classes of human genetic variation: (a) single-nucleotide variants (SNPs; 34% fewer small-variant errors); (b) structural variants including insertions, deletions, and inversions (~90 Mb of new structural-variant sequence and 104% more structural variants detected per haplotype); (c) gene copy-number variation (1,115 variable gene duplications such as *AMY1*, shown with 2, 3, and 4 copies); and (d) population-specific sequences (shared blocks B1–B2 alongside group-specific blocks B3–B5). Structural variants account for ~90 Mb of the ~119 Mb of sequence beyond GRCh38.

### We Were Missing a Lot of DNA

When the HPRC team assembled these 47 genomes, they uncovered a major gap: collectively, these genomes contain about **119 million base pairs** of DNA sequence that isn't in the GRCh38 reference genome at all. That's roughly **4% more DNA** than the single reference showed us.

This "missing" DNA isn't junk—it includes:
- **Gene sequences**: Complete genes that were missing from GRCh38
- **Regulatory regions**: DNA that controls when and where genes are turned on
- **Structural variants**: Large insertions, deletions, or rearrangements

About **90 million base pairs** of this new sequence comes from structural variants—regions where different people differ in DNA structure rather than solely in single letters along the same sequence.

### Genes Come in Different Copy Numbers

One of the most important findings was the discovery of **1,115 gene duplications** that vary between individuals. Some people have multiple copies of certain genes, while others have just one or two (**Figure 4-5b–c**).

![Gene copy-number variation and population duplication profiles across the HPRC pangenome](../assets/figures/Liao2023-Nature-Figure2.png)

**Figure 4-5. Gene copy-number variation in the pangenome.** In panel (b), most genes exist in 1–2 copies, whereas a subset reaches 20 or more copies in some individuals. In panel (c), different populations display distinct patterns of gene duplication, with each bar representing one genome colored by ancestry: AMR (American, red), AFR (African, blue), EAS (East Asian, green), SAS (South Asian, purple), and CHM13 (orange), revealing copy-number diversity invisible in single reference genomes. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

**Why does copy number matter?** Having more copies of a gene typically means more of its protein product gets made. This can affect:

**Starch digestion**: The *AMY1* gene makes an enzyme that breaks down starch. People whose ancestors ate starch-rich diets tend to have more *AMY1* copies (up to 15+), helping them digest starches more efficiently. People from populations that historically ate less starch might have only 2–4 copies.

**Immune response**: Many immune system genes show **copy-number variation**. Having more copies might provide better protection against certain infections, while having fewer copies might reduce the risk of autoimmune diseases.

**Drug metabolism**: Genes that break down medications can vary in copy number. This affects how quickly drugs are cleared from your body—crucial for determining the right dose.

The single reference genome assumed everyone had the same number of copies. The pangenome shows the truth is much more complex.

### Better Detection of Structural Variants

Structural variants are large changes in DNA structure:
- **Deletions**: A chunk of DNA is missing
- **Insertions**: Extra DNA is added
- **Duplications**: A region is copied one or more times
- **Inversions**: A DNA segment is flipped backwards

These are important because:
- **Many diseases arise from structural variants** alongside single-letter changes
- **Structural variants affect more DNA** than all SNPs combined
- **They're harder to detect** with a single reference

The pangenome dramatically improves structural variant detection:
- **34% fewer errors** when identifying small variants (SNPs and small insertions/deletions)
- **104% more structural variants** detected per haplotype, about twice as many as with GRCh38 alone

Why such improvement? When you compare someone's DNA to multiple references, you're more likely to find the right match. If someone has a structural variant common in their population, it's probably already in one of the 94 haplotypes.

The animation below follows the short reads of a person who carries an insertion that the reference lacks. On the single reference, reads from inside the insertion have no place to align, and reads at its edges match only in part. When a haplotype with the same insertion adds a branch to the graph, the same reads align along that branch from end to end.

<iframe src="../assets/animations/reads-on-graph.html" title="Reads that find no place on one reference align to the pangenome graph" loading="lazy" style="display:block;width:100%;height:560px;margin:1.5em 0 1em;border:0">

![Reads that find no place on one reference align to the pangenome graph](../assets/animations/reads-on-graph.png)

</iframe>

---

## How Was the Pangenome Built?

Building high-quality genomes for 47 individuals required the same technologies used for T2T-CHM13:

### Key Technologies

- **PacBio HiFi sequencing**: Long, accurate reads (~20 kb)
- **Oxford Nanopore sequencing**: Ultra-long reads (>100 kb)
- **Illumina sequencing of the parents**: Short, highly accurate reads that show which sequences came from the mother and which from the father
- **Hi-C**: Maps how DNA folds in 3D space; used here to check that the two haplotypes were separated correctly

### The Challenge: Phasing

Unlike CHM13 (where both chromosome copies are identical), these 47 individuals are diploid—each has two different versions of every chromosome. The assembly must:

1. **Separate the two haplotypes**: Keep maternal and paternal chromosomes distinct
2. **Maintain accuracy**: Ensure each haplotype is correctly assembled
3. **Resolve structural variants**: Correctly place large insertions, deletions, and rearrangements

The HPRC achieved **phased assemblies**—meaning they successfully separated the two haplotypes for each individual. The quality is impressive: the assemblies are nearly as complete as T2T-CHM13, with most gaps only in the most repetitive regions (centromeres and rDNA arrays).

The animation below shows the idea behind phasing. Long reads from the two copies of a chromosome start out mixed together. Where two reads overlap, matching letters at the sites that differ between the copies place them on the same chromosome, and different letters place them on opposite ones. Repeating this comparison separates the reads into two haplotypes.

<iframe src="../assets/animations/phasing-reads.html" title="How long reads are sorted into two haplotypes" loading="lazy" style="display:block;width:100%;height:510px;margin:1.5em 0 1em;border:0">

![How long reads are sorted into two haplotypes](../assets/animations/phasing-reads.png)

</iframe>

---

## Real-World Impact: Why This Matters

### Clinical Diagnostics

**Before (single reference)**: A patient of African ancestry is found to have a 50 kb deletion in a gene. The clinical report flags it as "likely pathogenic" because it differs from GRCh38.

**With pangenome**: The same deletion is found in 30% of the African haplotypes in the pangenome. It's reclassified as "benign variant, common in African populations," illustrating how diverse references directly counter **reference bias** and spare the patient unnecessary worry and invasive testing (**Figure 4-6**).

![Clinical reclassification of a 50 kb deletion using the HPRC pangenome compared with GRCh38](../assets/figures/ch04_fig06_reference_bias_reduction.png)

**Figure 4-6. From reference bias to equitable genomics.** Clinical interpretation of a 50 kb deletion carried by an African-ancestry patient. (a) Compared only against a single linear reference (GRCh38), the absent segment is flagged as "likely pathogenic" due to reference bias. (b) Compared against the 94-haplotype HPRC pangenome (51% African, 34% American, 13% Asian, 2% European ancestry), the same deletion is observed in 30% of African haplotypes and reclassified as a benign population variant.

### Drug Development

Pharmaceutical companies test drugs on diverse populations, but analyze the results using a single reference genome. If a drug works differently in certain populations due to structural variants not in the reference, those variants might be missed. The pangenome helps identify these genetic factors, leading to:
- Better dose recommendations for different populations
- Understanding why some people have side effects
- Identifying who will benefit most from a treatment

### Disease Research

Many diseases linked to structural variants were hard to study with single references:
- **Autism spectrum disorders**: Often caused by duplications or deletions
- **Schizophrenia**: Associated with copy-number variants
- **Cardiovascular disease**: Some forms linked to structural variants in lipid metabolism genes

The pangenome's improved detection of these variants accelerates research into their causes and potential treatments.

---

## Current Limitations and Next Steps

The 2023 draft pangenome is a major advance, but it's not yet complete:

### What's Still Challenging

**The most repetitive regions** (about 4.4% of the genome):
- Centromeric satellite arrays
- Ribosomal DNA arrays  
- Some heterochromatic regions

These regions vary dramatically between individuals and are still difficult to align and compare. This isn't a failure—it reflects the genuine biological complexity of these regions.

### Future Expansion

The HPRC's long-term goal is to sequence **350 individuals** from diverse global populations, providing **700 haplotypes**. This expanded pangenome will:

- **Cover more rare variants**: Better represent genetic diversity within populations
- **Include underrepresented populations**: Current genetic databases are biased toward European ancestry; expansion will improve equity
- **Enable finer-scale studies**: Understand variation at the population and subpopulation level

Additionally, other species are getting pangenomes:
- **Plant crops** (wheat, rice, maize): To improve breeding and understand disease resistance
- **Livestock** (cattle, pigs, chickens): For agricultural improvement
- **Model organisms** (mice, fruit flies): For biomedical research

---

## Scaling Up in 2026: Population-Scale and Cross-Species Pangenomes

By 2026, human pangenomics moved beyond its 47-individual proof of concept along three complementary fronts: scaling assembly breadth to more than a thousand individuals, lifting assembly completeness across clinically challenging loci, and extending variation graphs across our closest primate relatives.

### Population-Scale Breadth: The 1000 Chinese Pangenome

One central question after the 2023 HPRC draft was how much human sequence diversity remained hidden once sample sizes climbed past a few dozen genomes. The **1000 Chinese Pangenome (1KCP)** answered that question by scaling diploid-assembly pangenomics to **1,116 diploid assemblies** (2,232 haploid genomes) using **pangenome-informed genome assembly (PIGA)** ([Wang et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10315-y)). Together, these assemblies form a **3.74 Gb** pangenome graph containing **405.3 Mb** of non-reference sequence absent from both GRCh38 and T2T-CHM13—including 277.5 Mb absent from the earlier HPRC and Chinese Pangenome Consortium graphs. Even more importantly for functional genomics, 1KCP uncovered **0.86 million nested variants** embedded directly inside those non-reference segments and demonstrated pan-variant *cis*-expression quantitative trait locus (*cis*-eQTL) colocalization with BioBank Japan genome-wide association studies (GWAS), linking previously invisible population sequence directly to gene expression and complex-trait biology.

### Near-Complete Clinical Resolution: The Japanese Pangenome

Alongside broader population sampling, long-read assembly quality in medically complex regions advanced sharply. A **Japanese near-complete pangenome** assembled **20 near-complete Japanese haplotypes** by combining PacBio HiFi reads, ultra-long Oxford Nanopore reads (>100 kb), and Omni-C chromatin conformation data, reaching contig NG50 values above 100 Mb and base accuracy exceeding QV 60 ([Suzuki et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-73461-x)). That jump in contiguity lifted complete reconstruction across **30 medically important complex regions** from **52.8%** in HPRC Year-1 assemblies to **91.2%**. Clinically, this level of completion resolved novel immune-receptor *KIR* haplotypes, three-copy *SMN1*/*SMN2* haplotypes relevant to spinal muscular atrophy, and interlocus gene conversion events that routinely confound short-read diagnostic pipelines.

### Evolutionary Context: A Great-Ape Pan-Pangenome

Pangenome graphs have also begun bridging human diversity with primate evolution. A comparative **great-ape pan-pangenome** combined **58 haplotype-resolved assemblies** from 24 chimpanzees and 5 bonobos alongside the 47 HPRC human genomes ([Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619)). Placed in a shared variation graph, structural variants proved **170–260-fold more likely** than single-nucleotide variants (SNVs) to carry high functional impact, and tandem repeat loci linked to human neurological and developmental diseases stood out as uniquely expanded in humans relative to chimpanzees. Comparing multi-haplotype graphs across species thus pinpoints which structural differences reflect benign polymorphism and which represent lineage-specific genomic innovations or vulnerabilities.

---

## Comparing Genome References: The Evolution

The progression from a single mosaic linear reference to population-scale pangenome graphs reflects an expanding effort to capture both complete chromosome architecture and global diversity (**Table 4-1**).

**Table 4-1. Evolution of human reference genomes from single linear assemblies to population-scale pangenomes.**

| **Reference** | **Year** | **Coverage** | **Key Achievement** | **Main Limitation** |
|---------------|----------|--------------|---------------------|---------------------|
| **GRCh38** | 2013 | ~95% | Most widely used; established standard for clinical and research genomics | ~151 Mb of gaps; represents a mosaic of several individuals, with about 73% from one person of African American ancestry; reference bias in diverse populations |
| **T2T-CHM13** | 2022 | 100% | First complete genome; no gaps; resolved all centromeres, telomeres, and rDNA arrays | Single genome source; doesn't capture human diversity |
| **HPRC Pangenome (draft)** | 2023 | >99% per haplotype | 94 haplotypes from diverse populations; captures structural variants; reduces reference bias | Some gaps in most repetitive regions; 47 individuals (goal: 350) |
| **Population-scale pangenomes (1KCP; Japanese near-complete)** | 2026 | >99% per haplotype; 91.2% across 30 complex medical loci | Scaled to 1,116 diploid assemblies (3.74 Gb, 405.3 Mb non-reference sequence, 0.86 million nested variants) and resolved complex *KIR* and *SMN1*/*SMN2* haplotypes | Cross-graph coordinate harmonization and clinical pipeline adoption remain ongoing |
| **HPRC Pangenome (expanded)** | ~2026–2027 | >99% per haplotype | 700 haplotypes; comprehensive global diversity; improved tools for clinical use | Most repetitive regions may remain challenging to compare |

---

## The Path Forward: From Reference to Resources

The future of genomics isn't about choosing *one* reference—it's about using the *right* reference(s) for your question:

**For studying genome structure**: T2T-CHM13 is ideal—it shows the complete architecture with no gaps.

**For clinical diagnostics**: The pangenome reduces false positives from reference bias and improves variant interpretation across populations.

**For population genetics**: The pangenome reveals patterns of variation that were invisible with single references.

**For evolutionary studies**: Comparing human pangenomes to those of other primates reveals what makes us uniquely human.

Think of it as having different maps for different purposes:
- A **detailed street map** (T2T-CHM13): Shows every street, building, and landmark—the complete structure
- An **atlas with many maps** (pangenome): Shows how different cities differ, capturing diversity
- A **historical map series**: Shows how things have changed over time (evolution)

---

## Why This Matters for You

If you pursue research or medicine involving genetics, understanding these references is essential:

**For researchers**: The pangenome enables more accurate studies of genetic variation, disease associations, and trait evolution across diverse populations.

**For clinicians**: As genome sequencing becomes routine in medicine, using references that capture diversity ensures accurate diagnoses and personalized treatments across all ancestries rather than favoring European-ancestry cohorts.

**For equity**: Using diverse references helps ensure that genomic medicine benefits everyone. Historically, genetic research has focused on populations of European ancestry, creating disparities in the quality of genetic medicine available to other populations. The pangenome is a step toward fixing this inequity.

**For understanding humanity**: Beyond clinical medicine, pangenomes reveal how humans share a common genomic blueprint while differing across environments and evolutionary history.

---

## Putting It All Together: One Map to Many Maps

The shift from a single linear reference to pangenome variation graphs marks a lasting change in how genetics represents human genomes. GRCh38 established a shared coordinate backbone despite ~151 Mb of gaps and ancestry-driven reference bias; T2T-CHM13 delivered the first gapless structural map of all human chromosomes, yet still represented a single genome source. The 2023 HPRC draft pangenome demonstrated the practical payoff of multi-haplotype alignment—integrating 94 phased haplotypes across 47 diverse individuals, recovering ~119 Mb of sequence beyond GRCh38 (~90 Mb from structural variants) and 1,115 variable gene duplications, cutting small-variant calling errors by 34%, and detecting 104% more structural variants per haplotype while preventing common ancestry-specific variants from being misclassified as pathogenic.

With 2026 population-scale resources such as the 1,116-assembly 1000 Chinese Pangenome, near-complete Japanese haplotypes, and comparative great-ape pan-pangenomes joining the expanding HPRC catalog toward 350 individuals (700 haplotypes), reference genomics now complements complete chromosome structure with true global diversity. Reading and assembling so many haplotypes, however, was only possible because DNA sequencing instruments themselves underwent a million-fold transformation in speed and cost—the technological revolution we examine in Chapter 5.