# Chapter 4. From Single Reference to Pangenome

T2T-CHM13 is a remarkable achievement—the first complete, gapless human genome. But it has a fundamental limitation: it represents only one genome source. As we discussed in Chapter 3, this isn't unique to CHM13—*any single genome* can't capture human genetic diversity.

Why does this matter? Because humans are incredibly diverse genetically. If you compare your genome to someone else's, you'll find millions of differences—small changes in single DNA letters (called **SNPs**, or single-nucleotide polymorphisms), along with larger changes where chunks of DNA are inserted, deleted, duplicated, or rearranged. These larger changes are called **structural variants (SVs)**.

Here's why a single reference is problematic:

**The medication response problem**: Imagine a drug that works by binding to a specific protein. The gene for this protein has a common structural variant in East Asian populations—a small insertion that slightly changes the protein's shape. If your reference genome doesn't include this variant, you might miss why the drug works differently in these patients.

**The diagnosis problem**: A patient of African ancestry has a large deletion in a gene region. Is this a disease-causing mutation, or a normal variant common in their population? A single reference genome built from only a few people can't tell you—but a diverse pangenome can.

The solution? Don't use just one reference genome—use many (**Figure 4-1**).

![Four people compared with GRCh38, and each of them compared with the most similar of four references](../assets/figures/ch04_fig01_one_or_many_references.png)

**Figure 4-1. One reference or several.** (a) Compared with GRCh38, each person shows several differences (red): single bases (thin bands), inserted sequence (boxes above the bar) and deleted sequence (dashed boxes). The numbers on the right count them. (b) Each person is compared with the most similar of four references. The reference already contains most of the differences (navy), and only one is left over. Here all differences are drawn inside the bars. The people and their differences are invented.

---

## What Is a Pangenome?

A **pangenome** is a collection of multiple complete, high-quality genome sequences from diverse individuals, designed to capture the full range of genetic variation in a population or species. Instead of comparing everyone's DNA to a single reference, you compare it to a set of genomes representing different ancestries.

**The textbook analogy**: If a single reference genome is like having one textbook, a pangenome is like having a library. Different books might explain the same concept in different ways, include different examples, or contain chapters the others don't have. By consulting multiple books, you get a more complete understanding (**Figure 4-2**).

![Three haplotypes as rows, the same differences as notes on one reference, and a graph with one path for each haplotype](../assets/figures/ch04_fig02_pangenome_graph.png)

**Figure 4-2. From rows of sequence to a graph.** (a) Three haplotypes of the same region. Light blue parts are the same in all three. Haplotype 2 has another base (G) and an inserted part (red). Haplotype 3 lacks one part (dark gray). (b) With one reference, here the sequence of haplotype 1, everything else has to be noted as a difference from it. (c) In the graph, shared parts appear once, and the path splits where the haplotypes differ. Each colored line is the path of one haplotype. Following a line from left to right gives back the sequence of that haplotype.

The animation below builds a small pangenome graph from four sequences of the same region. Letters that all four share merge into one stretch, and the path splits only at a SNP, an insertion, and a deletion (**Figure 4-2c**). Each sequence remains in the graph as its own path, so following that path returns the original letters.

<iframe src="../assets/animations/pangenome-graph.html" title="How four sequences become one pangenome graph" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![How four sequences become one pangenome graph](../assets/animations/pangenome-graph.png)

</iframe>

### The Human Pangenome Reference Consortium (HPRC)

In 2023, the **Human Pangenome Reference Consortium (HPRC)** released the first draft human pangenome ([Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x)). It includes complete, high-quality genome sequences from **47 individuals** carefully selected to represent global genetic diversity (**Figure 4-3a**, **Figure 4-4a**):

- **African ancestry**: 51% (Gambian, African Caribbean, Mende, Yoruba, Esan, Maasai, African American)
- **American populations**: 34% (Puerto Rican, Colombian, Peruvian)
- **Asian populations**: 13% (Chinese, Vietnamese, Punjabi)
- **European ancestry**: 2% (one Ashkenazi Jewish individual)

Because humans are diploid (we have two copies of each chromosome—one from each parent), these 47 individuals provide 94 **haplotypes**—94 separate genome sequences (**Figure 4-3b**).

![Forty-seven people in four ancestry groups, and the two haplotypes that each person provides](../assets/figures/ch04_fig03_people_and_haplotypes.png)

**Figure 4-3. The people behind the draft pangenome.** (a) The 47 people by ancestry. (b) Each person has one copy of every chromosome from the mother and one from the father, so 47 people give 94 haplotypes. Each small chromosome stands for one haplotype, and its color shows the group in (a). Numbers: [Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x).

![Genetic diversity and ancestry composition of the 47 individuals in the HPRC draft pangenome](../assets/figures/Liao2023-Nature-Figure1.png)

**Figure 4-4. Genetic diversity in the HPRC pangenome.** In panel (a), principal component analysis (left) and population counts (right) show that the 47 HPRC samples span major global ancestries: African (51%), American (34%), Asian (13%), and European (2%). Panels (b–j) summarize acrocentric alignments, assembly contiguity, haplotype accuracy, reliability across repeat classes, and alignment coverage across the 94 haplotypes. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

---

## What the Pangenome Revealed

The draft human pangenome expanded our view across four major classes of human genetic variation (**Figure 4-5**).

![A change of one base, four kinds of structural variants, genes with two to four copies, and sequence that only some genomes contain](../assets/figures/ch04_fig05_classes_of_variation.png)

**Figure 4-5. Four classes of variation.** (a) A single-nucleotide variant changes one base (boxed). (b) Structural variants change larger parts. Arrows show the direction of a segment, and purple is new sequence. In an inversion, one segment points the other way. (c) The number of copies of a gene differs between chromosomes. (d) Some sequence (green, purple and red) occurs only in some genomes. Each row is one genome, and the gray row is GRCh38. All examples are schematic.

### We Were Missing a Lot of DNA

When the HPRC team assembled these 47 genomes, they uncovered a major gap: collectively, these genomes contain about **119 million base pairs** of DNA sequence that isn't in the GRCh38 reference genome at all (**Figure 4-6a**). That's roughly **4% more DNA** than the single reference showed us.

This "missing" DNA isn't junk—it includes:
- **Gene sequences**: Complete genes that were missing from GRCh38
- **Regulatory regions**: DNA that controls when and where genes are turned on (**Figure 4-6b**)
- **Structural variants**: Large insertions, deletions, or rearrangements

About **90 million base pairs** of this new sequence comes from structural variants—regions where different people differ in DNA structure rather than solely in single letters along the same sequence.

![The added 119 Mb next to the length of GRCh38, and an inserted piece with a gene and its regulatory region](../assets/figures/ch04_fig06_missing_sequence.png)

**Figure 4-6. The sequence that GRCh38 lacks.** (a) The added sequence is drawn to scale at the end of GRCh38 and then enlarged. In the genomes, it is spread over many places. (b) An example of a piece that GRCh38 lacks (pink, purple and gold). It contains a gene (gold exons) and a regulatory region (purple) that controls the gene. The bent arrow marks the start of the gene. Values: [Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x).

### Genes Come in Different Copy Numbers

One of the most important findings was the discovery of **1,115 gene duplications** that vary between individuals. Some people have multiple copies of certain genes, while others have just one or two (**Figure 4-7b–c**).

![Gene copy-number variation and population duplication profiles across the HPRC pangenome](../assets/figures/Liao2023-Nature-Figure2.png)

**Figure 4-7. Gene copy-number variation in the pangenome.** In panel (b), most genes exist in 1–2 copies, whereas a subset reaches 20 or more copies in some individuals. In panel (c), different populations display distinct patterns of gene duplication, with each bar representing one genome colored by ancestry: AMR (American, red), AFR (African, blue), EAS (East Asian, green), SAS (South Asian, purple), and CHM13 (orange), revealing copy-number diversity invisible in single reference genomes. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

**Why does copy number matter?** Having more copies of a gene typically means more of its protein product gets made. This can affect:

**Starch digestion**: The *AMY1* gene makes an enzyme that breaks down starch. People whose ancestors ate starch-rich diets tend to have more *AMY1* copies (up to 15+), helping them digest starches more efficiently (**Figure 4-8a**). People from populations that historically ate less starch might have only 2–4 copies.

**Immune response**: Many immune system genes show **copy-number variation**. Having more copies might provide better protection against certain infections, while having fewer copies might reduce the risk of autoimmune diseases.

**Drug metabolism**: Genes that break down medications can vary in copy number. This affects how quickly drugs are cleared from your body (**Figure 4-8b**)—crucial for determining the right dose.

![People with 3 and 12 amylase gene copies and their enzymes cutting starch, and the level of a drug in the blood with one, two and four gene copies](../assets/figures/ch04_fig08_effect_of_copy_number.png)

**Figure 4-8. What a different number of gene copies can do.** (a) Two people with 3 and 12 copies of *AMY1* (gold arrows) on their two chromosomes together. More copies make more enzyme (green), and more enzyme cuts starch (yellow chains) into smaller pieces. One enzyme is drawn for each gene copy. (b) A drug leaves the blood faster when a person has more copies of the gene that breaks it down. The level then falls sooner below the range in which the drug works (shaded). The curves are calculated for an example in which the rate is proportional to the number of copies.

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
- **34% fewer errors** when identifying small variants (SNPs and small insertions/deletions) (**Figure 4-9a**)
- **104% more structural variants** detected per haplotype, about twice as many as with GRCh38 alone (**Figure 4-9b**)

Why such improvement? When you compare someone's DNA to multiple references, you're more likely to find the right match. If someone has a structural variant common in their population, it's probably already in one of the 94 haplotypes (**Figure 4-9c**).

![Errors in small variants, structural variants found, and an insertion that is absent from GRCh38 but present in some haplotypes of the pangenome](../assets/figures/ch04_fig09_better_detection.png)

**Figure 4-9. Better detection with the pangenome.** (a, b) The number found with GRCh38 is set to 100. With the pangenome, there are 34% fewer errors in small variants and 104% more structural variants per haplotype ([Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x)). (c) One person has an insertion (red). GRCh38 lacks it, but some haplotypes of the pangenome contain it. The other colors only separate the haplotypes and do not show ancestry. This example is invented.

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
- **Illumina sequencing of the parents**: Short, highly accurate reads that show which sequences came from the mother and which from the father (**Figure 4-10a**)
- **Hi-C**: Maps how DNA folds in 3D space; used here to check that the two haplotypes were separated correctly (**Figure 4-10c**)

### The Challenge: Phasing

Unlike CHM13 (where both chromosome copies are nearly identical), these 47 individuals are diploid—each has two different versions of every chromosome. The assembly must:

1. **Separate the two haplotypes**: Keep maternal and paternal chromosomes distinct
2. **Maintain accuracy**: Ensure each haplotype is correctly assembled
3. **Resolve structural variants**: Correctly place large insertions, deletions, and rearrangements

The HPRC achieved **phased assemblies**—meaning they successfully separated the two haplotypes for each individual (**Figure 4-10b**). The quality is impressive: the assemblies are nearly as complete as T2T-CHM13, with most gaps only in the most repetitive regions (centromeres and rDNA arrays).

![Short reads of the parents with marks, long reads of the child sorted by these marks, and Hi-C contacts in correct and wrong assemblies](../assets/figures/ch04_fig10_phasing.png)

**Figure 4-10. How the two haplotypes are separated.** (a) Short reads of the parents show short sequences (marks) that only one of the parents has. (b) A long read of the child that carries a mark of the mother (blue) comes from the copy inherited from her. Gold marks belong to the father. Each group of reads is then assembled into one haplotype. (c) Hi-C finds parts that lie close together in the cell nucleus. Most of these contacts (lines) are within one copy of a chromosome. Many contacts between the two copies (red) mean that the assembly has joined the wrong parts. All examples are schematic.

The animation below shows the idea behind phasing. Long reads from the two copies of a chromosome start out mixed together. Where two reads overlap, matching letters at the sites that differ between the copies place them on the same chromosome, and different letters place them on opposite ones. Repeating this comparison separates the reads into two haplotypes.

<iframe src="../assets/animations/phasing-reads.html" title="How long reads are sorted into two haplotypes" loading="lazy" style="display:block;width:100%;height:510px;margin:1.5em 0 1em;border:0">

![How long reads are sorted into two haplotypes](../assets/animations/phasing-reads.png)

</iframe>

---

## Real-World Impact: Why This Matters

### Clinical Diagnostics

**Before (single reference)**: Imagine that a patient of African ancestry is found to have a 50 kb deletion in a gene (**Figure 4-11a**). The clinical report flags it as "likely pathogenic" because it differs from GRCh38 (**Figure 4-11b**).

**With pangenome**: The same deletion is found in 30% of the African haplotypes in the pangenome. It's reclassified as "benign variant, common in African populations," illustrating how diverse references directly counter **reference bias** and spare the patient unnecessary worry and invasive testing (**Figure 4-11c**).

![A patient with a deletion in a gene, the comparison with GRCh38 and the comparison with ten haplotypes of the pangenome](../assets/figures/ch04_fig11_deletion_in_the_clinic.png)

**Figure 4-11. One deletion, two interpretations.** The case is invented. (a) The patient lacks 50 kb (dashed red box) within a gene. The drawing shows the copy with the deletion. (b) GRCh38 does not have the deletion, so the deletion looks unusual and is reported as likely pathogenic. (c) In the pangenome, 30% of the African haplotypes have the same deletion. A deletion that is so common in healthy people is unlikely to cause a rare disease, so it is reported as benign.

### Drug Development

Pharmaceutical companies test drugs on diverse populations, but analyze the results using a single reference genome. If a drug works differently in certain populations due to structural variants not in the reference (**Figure 4-12a**), those variants might be missed (**Figure 4-12b**). The pangenome helps identify these genetic factors, leading to:
- Better dose recommendations for different populations
- Understanding why some people have side effects
- Identifying who will benefit most from a treatment

![A protein with and without an inserted part and a drug that fits only one of them, and patients sorted by the insertion](../assets/figures/ch04_fig12_insertion_and_drug.png)

**Figure 4-12. An insertion that changes the effect of a drug.** (a) The insertion (purple) adds a part to the protein. This part fills the pocket, and the drug (red) no longer fits. (b) The same 24 patients are shown twice. The drug works in the green patients and not in the gray ones. Without knowledge of the insertion, the different responses seem random. When the patients are sorted by the insertion, the reason becomes visible. The example is invented. Real differences between patients are rarely so clear.

### Disease Research

Many diseases linked to structural variants were hard to study with single references:
- **Autism spectrum disorders**: In some cases linked to structural variants such as duplications or deletions
- **Schizophrenia**: Associated with copy-number variants
- **Cardiovascular disease**: Some forms linked to structural variants in lipid metabolism genes

The pangenome's improved detection of these variants accelerates research into their causes and potential treatments.

---

## Current Limitations and Next Steps

The 2023 draft pangenome is a major advance, but it's not yet complete:

### What's Still Challenging

**The most repetitive regions** (about 4.4% of the genome; **Figure 4-13a**):
- Centromeric satellite arrays
- Ribosomal DNA arrays  
- Some heterochromatic regions

These regions vary dramatically between individuals and are still difficult to align and compare. This isn't a failure—it reflects the genuine biological complexity of these regions.

### Future Expansion

The HPRC's long-term goal is to sequence **350 individuals** from diverse global populations, providing **700 haplotypes**. This expanded pangenome will:

- **Cover more rare variants**: Better represent genetic diversity within populations (**Figure 4-13b**)
- **Include underrepresented populations**: Current genetic databases are biased toward European ancestry; expansion will improve equity
- **Enable finer-scale studies**: Understand variation at the population and subpopulation level

![The 24 human chromosomes with centromeres, ribosomal DNA and heterochromatin, and the chance that a variant is included in 94 or 700 haplotypes](../assets/figures/ch04_fig13_what_is_left.png)

**Figure 4-13. What is left to do.** (a) Regions that are still hard to compare: centromeres (navy), ribosomal DNA (gold) and heterochromatin (purple). Only the four largest regions of heterochromatin are marked. The positions are approximate, and the centromeres are not drawn to scale. (b) The chance that at least one haplotype of the collection carries a variant, by the frequency of the variant. Each step on the horizontal axis is a tenfold change. For a frequency *p* and *n* haplotypes, the chance is 1 − (1 − *p*)ⁿ. The calculation assumes haplotypes drawn at random from one population.

Additionally, other species are getting pangenomes:
- **Plant crops** (wheat, rice, maize): To improve breeding and understand disease resistance
- **Livestock** (cattle, pigs, chickens): For agricultural improvement
- **Model organisms** (mice, fruit flies): For biomedical research

---

## Scaling Up in 2026: Population-Scale and Cross-Species Pangenomes

By 2026, human pangenomics moved beyond its 47-individual proof of concept along three complementary fronts: scaling assembly breadth to more than a thousand individuals, lifting assembly completeness across clinically challenging loci, and extending variation graphs across our closest primate relatives.

### Population-Scale Breadth: The 1000 Chinese Pangenome

One central question after the 2023 HPRC draft was how much human sequence diversity remained hidden once sample sizes climbed past a few dozen genomes. The **1000 Chinese Pangenome (1KCP)** answered that question by scaling diploid-assembly pangenomics to **1,116 diploid assemblies** (2,232 haploid genomes) (**Figure 4-14a**) using **pangenome-informed genome assembly (PIGA)** ([Wang et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10315-y)). Together, these assemblies form a **3.74 Gb** pangenome graph containing **405.3 Mb** of non-reference sequence absent from both GRCh38 and T2T-CHM13 (**Figure 4-14b**)—including 277.5 Mb absent from the earlier HPRC and Chinese Pangenome Consortium graphs. Even more importantly for functional genomics, 1KCP uncovered **0.86 million nested variants** embedded directly inside those non-reference segments (**Figure 4-14c**) and demonstrated pan-variant *cis*-expression quantitative trait locus (*cis*-eQTL; **Figure 4-14d**) colocalization with BioBank Japan genome-wide association studies (GWAS), linking previously invisible population sequence directly to gene expression and complex-trait biology.

![Haplotypes in three collections, sequence that is absent from the references, a variant inside new sequence, and gene expression by genotype](../assets/figures/ch04_fig14_population_scale.png)

**Figure 4-14. The 1000 Chinese Pangenome.** (a) Each dot is one haplotype. The goal of HPRC is 700 haplotypes. (b) The red part of the graph is absent from GRCh38 and T2T-CHM13. The enlarged bar divides it into sequence that earlier graphs also lacked (dark red) and sequence that they already had (light red). (c) A nested variant lies inside sequence (red) that the references lack. With the references alone, it cannot be seen. (d) A variant can be linked to the expression of a nearby gene. Each dot is one person, the black lines are the means, and the data are simulated. Values in (a) and (b): [Wang et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10315-y).

### Near-Complete Clinical Resolution: The Japanese Pangenome

Alongside broader population sampling, long-read assembly quality in medically complex regions advanced sharply. A **Japanese near-complete pangenome** assembled **20 near-complete Japanese haplotypes** by combining PacBio HiFi reads, ultra-long Oxford Nanopore reads (>100 kb), and Omni-C chromatin conformation data, reaching contig NG50 values above 100 Mb and base accuracy exceeding QV 60 ([Suzuki et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-73461-x)). That jump in contiguity lifted complete reconstruction across **30 medically important complex regions** from **52.8%** in HPRC Year-1 assemblies to **91.2%** (**Figure 4-15a**). Clinically, this level of completion resolved novel immune-receptor *KIR* haplotypes, three-copy *SMN1*/*SMN2* haplotypes relevant to spinal muscular atrophy (**Figure 4-15b**), and interlocus gene conversion events that routinely confound short-read diagnostic pipelines (**Figure 4-15c**).

![Share of complex regions completely reconstructed in two studies, SMN haplotypes with two and three genes, and a piece of SMN1 copied into SMN2](../assets/figures/ch04_fig15_medical_regions.png)

**Figure 4-15. Complex regions that matter in medicine.** (a) Share of complete reconstructions across 30 medically important complex regions ([Suzuki et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-73461-x)). (b) A haplotype with one *SMN1* and one *SMN2* gene, and two examples of haplotypes with three genes. The two genes are nearly identical, so short reads cannot count them reliably. (c) In gene conversion, a piece of one gene is copied into the other. Here *SMN2* receives a piece of *SMN1*, and *SMN1* stays the same. The upper row is before the event and the lower row after it. The size and the position of the piece are schematic.

### Evolutionary Context: A Great-Ape Pan-Pangenome

Pangenome graphs have also begun bridging human diversity with primate evolution. A comparative **great-ape pan-pangenome** combined **58 haplotype-resolved assemblies** from 24 chimpanzees and 5 bonobos alongside the 47 HPRC human genomes (**Figure 4-16a**) ([Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619)). Placed in a shared variation graph, structural variants proved **170–260-fold more likely** than single-nucleotide variants (SNVs) to carry high functional impact (**Figure 4-16b**), and tandem repeat loci linked to human neurological and developmental diseases stood out as uniquely expanded in humans relative to chimpanzees (**Figure 4-16c**). Comparing multi-haplotype graphs across species thus pinpoints which structural differences reflect benign polymorphism and which represent lineage-specific genomic innovations or vulnerabilities.

![People, chimpanzees and bonobos with their number of haplotypes, the relative chance of a high impact for structural variants, and a repeat that is longer in humans](../assets/figures/ch04_fig16_great_apes.png)

**Figure 4-16. A graph of three species.** (a) The three species in the graph and their relationship. Each small bar is one haplotype. The lengths of the branches do not show time. (b) A structural variant is 170–260 times as likely as a change of one base to have a high impact on a gene. The hatched part is the range between the two values. (c) A schematic example of a tandem repeat (arrows) that is longer in humans. The gray boxes are the sequence on both sides of the repeat. Values: [Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619).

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