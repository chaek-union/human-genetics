# Chapter 30. QTLs: Connecting Alleles to Molecular Traits

You've learned about GWAS, which connects genetic variants to diseases. You've learned about gene regulation, which controls how much RNA and protein gets made. Now let's connect those two worlds.

Here's the question: if you carry a particular genetic variant, does it change how much of a gene gets expressed? Does it change how much protein is made? And if so, by how much?

This is what **quantitative trait locus (QTL)** analyses answer. QTLs measure whether genetic variants affect molecular traits—like RNA levels (**expression quantitative trait loci** or **eQTLs**) or protein levels (**protein quantitative trait loci** or **pQTLs**). They're the bridge between genotype and molecular phenotype, and they're essential for understanding how DNA variation actually works.

---

## What Is a QTL?

A QTL is a genetic variant that's statistically associated with variation in a quantitative trait. That trait could be anything you can measure numerically—height, blood pressure, cholesterol levels. In this chapter, we're focusing on **molecular traits**: gene expression (mRNA levels) or protein abundance.

Here's the basic idea. You have 100 people. You measure the expression of a gene—let's say *APOE*—in their liver tissue using RNA-seq. Some people have high *APOE* expression, some have low expression. Now you genotype a nearby SNP. You notice that people with the **A** allele have higher *APOE* expression on average, while people with the **G** allele have lower expression.

That SNP is an **eQTL** for *APOE*. It's associated with variation in *APOE* mRNA levels across individuals (**Figure 30-1**).

![Comparison of classical organismal QTLs with omics-enabled molecular eQTL and pQTL layers and the 100-participant liver APOE eQTL principle](../assets/figures/ch30_fig01_qtl_classical_to_molecular_apoe.png)

**Figure 30-1. From classical organismal QTLs to molecular QTLs (eQTL and pQTL) and the basic liver *APOE* eQTL design.** (a) Molecular assays extend classical quantitative trait locus (QTL) mapping—originally developed for macroscopic organismal phenotypes such as livestock milk yield and body weight or human height, blood pressure, and lipids (right, grey)—directly into intermediate molecular layers: RNA-seq measures transcript abundance to map expression QTLs (eQTLs, navy), and mass spectrometry measures protein abundance to map protein QTLs (pQTLs, teal), connecting the same DNA variant (genotype dosage 0, 1, 2) to cellular mechanisms upstream of whole-organism traits. (b) Basic eQTL workflow illustrating the chapter's liver *APOE* example (simulated illustration, n = 100 participants): liver tissue RNA-seq quantifies *APOE* mRNA expression across individuals while genotyping a nearby SNP partitions the cohort into AA (0 G copies, n = 28), AG (1 G copy, n = 48), and GG (2 G copies, n = 24) groups; individuals carrying the A allele show higher mean *APOE* expression and those carrying the G allele show lower expression, identifying the SNP as a liver *APOE* eQTL.

---

## How QTL Mapping Works

The mechanics are straightforward. You need three things:

1. **Genotype data** for a bunch of genetic variants (usually millions of SNPs across the genome)
2. **Molecular phenotype data**—RNA-seq for eQTLs, mass spectrometry for pQTLs
3. **Statistical tests** to see if genotype predicts phenotype

For each gene, you test whether any nearby (or distant) SNPs are associated with its expression or protein level.

### Encoding Genotypes

Genotypes are usually coded as 0, 1, or 2, representing the number of copies of the alternate allele:

- **0** = homozygous for the reference allele (e.g., AA)
- **1** = heterozygous (e.g., AG)
- **2** = homozygous for the alternate allele (e.g., GG)

This is called an **additive model** (or **additive encoding**) because it assumes each copy of the alternate allele has an additive effect. If one copy raises expression by 10%, two copies raise it by 20%.

### The Molecular Phenotype Matrix

Expression or protein data are organized as a matrix: rows are genes (or proteins), columns are individuals, and each cell contains a normalized expression value (like TPM for RNA or normalized intensity for proteins).

For example, if you measured 20,000 genes in 500 people, you'd have a 20,000 × 500 matrix. Each row is a gene's expression profile across those 500 people.

### Linear Regression

The simplest QTL test is linear regression:

```
Expression = β₀ + β₁ × Genotype + error
```

Where:
- **β₁** is the effect size—how much expression changes per copy of the alternate allele
- **β₀** is the baseline expression level

If β₁ is significantly different from zero, you've found a QTL.

In practice, you add covariates to control for confounding factors—things like sex, age, sequencing batch, or population structure. These can create spurious associations if not accounted for.

<iframe src="../assets/animations/genotype-expression-line.html" title="How genotype counts and expression become an eQTL slope" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![How genotype counts and expression become an eQTL slope](../assets/animations/genotype-expression-line.png)

</iframe>

The animation follows the *APOE* example from genotype to effect size. Three people show where the numbers 0, 1 and 2 come from: each chromosome copy makes its own mRNA, and in this example a copy with G makes less. Then 100 people are measured and a least-squares line is fitted, so its slope is β₁. The last part asks whether chance could give the same slope. The genotypes are dealt out again at random 200 times, and every shuffled slope is recorded. This is the idea behind the permutation-based thresholds described under Multiple testing below. All values are simulated.

### *Cis* vs *Trans* QTLs

QTLs come in two flavors:

**_Cis_-QTLs** are variants located near the gene they regulate—usually within ±1 megabase. These are the easiest to detect and interpret. If a SNP is 50 kb upstream of a gene and affects its expression, it's probably in a promoter or enhancer.

**_Trans_-QTLs** are variants that affect genes far away—on different chromosomes or many megabases distant. These are much weaker and harder to find. *Trans*-QTLs often work through intermediate factors, like transcription factors or signaling molecules. For example, a variant in a transcription factor gene might affect the expression of hundreds of downstream target genes.

<iframe src="../assets/animations/cis-trans-map.html" title="Where cis and trans QTLs fall on a genome-by-genome map" loading="lazy" style="display:block;width:100%;height:558px;margin:1.5em 0 1em;border:0">

![Where cis and trans QTLs fall on a genome-by-genome map](../assets/animations/cis-trans-map.png)

</iframe>

The animation shows why *cis*- and *trans*-QTLs look so different on a genome-wide map. A *cis* variant and its gene share almost the same position, so their dot falls on the diagonal. A variant in a transcription factor gene has one position but affects genes on many chromosomes, so its dots form a vertical column. The axes and colors match **Figure 30-2b** later in this chapter. Chromosome lengths are real, and the genes, variants, and QTL positions are simulated.

### Multiple Testing

When you test millions of SNPs against thousands of genes, you're doing billions of statistical tests. Most will be noise. To avoid false positives, **false discovery rate (FDR)** correction or permutation-based thresholds are used to determine which associations are real.

---

## eQTLs: Genetic Effects on RNA

eQTLs are the most common type of QTL. They tell you whether a genetic variant changes how much mRNA is produced from a gene.

Many disease-associated variants from GWAS act as eQTLs. They don't change protein sequences—they change gene expression. In the GTEx project, 43% of GWAS associations across 87 traits colocalized with a *cis*-eQTL, meaning that the two signals probably share a causal variant ([GTEx Consortium 2020, Science](https://doi.org/10.1126/science.aaz1776)). A single nucleotide change in an enhancer can reduce expression by 20–30%, and that's enough to shift disease risk.

For example, many type 2 diabetes risk variants fall in enhancers that regulate genes in pancreatic beta cells. The variants don't break the genes—they just turn down the volume slightly, reducing insulin production over time.

eQTLs can be tissue-specific. A variant might affect expression in the liver but not in the brain, because different tissues use different enhancers and have different chromatin states. The GTEx project mapped eQTLs across 49 human tissues and found that eQTL effects tend to be either shared by many tissues or specific to a few ([GTEx Consortium 2020, Science](https://doi.org/10.1126/science.aaz1776)).

---

## pQTLs: Genetic Effects on Protein

pQTLs take things one step further. Instead of measuring RNA, you measure protein levels—usually in blood plasma using mass spectrometry.

Proteins are closer to phenotype than RNA is. RNA tells you what the cell is *trying* to make; protein tells you what it *actually made*. And because proteins are subject to additional layers of regulation—translation efficiency, protein stability, secretion, degradation—pQTLs capture effects that eQTLs might miss.

Interestingly, only about **40–60% of eQTLs** have a corresponding pQTL for the same gene. This discordance happens because:

- **Translation efficiency varies**: Some mRNAs are translated more efficiently than others
- **Protein half-life differs**: Some proteins are quickly degraded after synthesis
- **Post-translational regulation**: Proteins can be modified, sequestered, or secreted in ways that don't depend on RNA levels

So eQTLs tell you about transcriptional control, while pQTLs tell you about the realized protein output after all regulatory layers.

---

## Example 1: Developmental Plasma pQTLs in Children

Plasma protein levels were measured in **2,147 children and adolescents** using mass spectrometry, identifying 1,216 high-confidence proteins. About **70% of these proteins** were influenced by at least one factor—genetics, age, sex, or BMI ([Niu et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02089-2)).

Genetic effects were widespread: **one-third of all proteins** had at least one significant pQTL. Some variants changed protein levels by just a few percent; others caused up to **30-fold changes**.

The pQTLs mapped to key biological pathways:

- **Growth**: Variants affecting IGF1 and IGFALS (part of the growth hormone axis)
- **Inflammation**: Variants affecting CRP, complement proteins, and coagulation factors
- **Metabolism**: Variants affecting ANGPTL3, APOE, and LBP (lipopolysaccharide-binding protein)

Using **Mendelian randomization**—a statistical method that uses genetic variants as natural experiments—the study linked **41 causal genes** to **33 cardiometabolic traits** like cholesterol, blood sugar, and inflammatory markers.

The key finding? Genetic control of protein levels is established early in life and persists into adulthood. When the analysis was replicated in adults, the same pQTLs were still active. This means that genetic variants shaping metabolism and immunity in childhood continue to influence lifelong health (**Figure 30-2**).

![Genome-wide distribution, cis versus trans architecture, and variant classes of plasma pQTLs in children and adolescents](../assets/figures/Niu2025-NatGenet-Fig3.png)

**Figure 30-2. Genome-wide pQTLs identified in children and adolescents.** (a) Primary pQTLs across all chromosomes, where each point represents a genetic variant tested for association with protein levels and higher points indicate stronger association. (b) Locations of pQTLs relative to the genes encoding their target proteins, revealing that most pQTLs cluster along the diagonal near their corresponding genes (*cis*-pQTLs). (c) Categorization of pQTLs by variant consequence, showing that most are non-coding variants in introns or intergenic regions while only 3% are missense mutations altering protein sequences. (e) Distinction between *cis*-pQTLs (variants within ±1 Mb of the gene) and *trans*-pQTLs (variants on different chromosomes or far from the gene), showing that local regulation dominates. Source: Niu, L. et al. (2025). Plasma proteome variation and its genetic determinants in children and adolescents. *Nature Genetics*, 57(3):635–646 ([DOI](https://doi.org/10.1038/s41588-025-02089-2)). License: CC BY 4.0.

---

## Example 2: Parent-of-Origin Effects in pQTLs

Most genetic analyses assume that a variant has the same effect whether it comes from your mother or your father. But that's not always true. Some genes are **imprinted**, meaning only one parental copy is expressed.

UK Biobank data were used to test whether variants for complex traits and protein levels show **parent-of-origin effects (POEs)**—cases where the maternal and paternal alleles have different effects on protein levels or disease risk ([Hofmeister et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09357-5)).

The study analyzed ~109,000 participants and tested 59 complex traits and over 14,000 known pQTLs for parent-specific effects. More than **30 POEs** were identified in total, most of them for complex traits such as height and type 2 diabetes. Among the known pQTLs, four showed a significant POE: those for DLK1, CPA4, ADAM23, and PER3. The trait effects included classic imprinted loci like:

- *H19*–*IGF2*: Involved in growth; the paternal allele of *IGF2* is expressed while the maternal allele is silenced
- *KCNQ1*: A potassium channel gene implicated in diabetes; shows parent-specific regulation
- *KLF14*/*MEST*: Two nearby genes with opposite imprinting patterns—*KLF14* is maternally expressed, *MEST* is paternally expressed

What's striking is that **more than one third of these POEs showed opposite effects**—the maternal and paternal alleles pushed traits in opposite directions. For example, at one locus, the maternal allele increased triglycerides while the paternal allele decreased them.

This matters because standard additive models miss these effects. If you average over maternal and paternal contributions, you underestimate the true variance explained by genetics.

<iframe src="../assets/animations/parent-of-origin.html" title="Same genotype, different protein level, depending on the parent" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![Same genotype, different protein level, depending on the parent](../assets/animations/parent-of-origin.png)

</iframe>

The animation compares two children with the same genotype, AG. Because only the paternal copy of *IGF2* is expressed, G changes the protein level only when it comes from the father. The same thing appears in many people: the AG group is really two groups, and a line fitted to the number of G copies runs between them. At a locus with opposite parental effects, that line is flat and the association disappears until the group is split by parent. The data are simulated, and the effects are drawn much larger than those found in real studies.

The findings were replicated in the Estonian Biobank (~85,000 people) and Norwegian MoBa cohort (~42,000 offspring), with **87% of the associations that could be tested confirmed**.

---

## Example 3: Multi-Ancestry Brain pQTLs

Most QTL studies have been done in European-ancestry populations, but genetic architecture can differ across ancestries. Brain pQTLs were mapped in a multi-ancestry cohort: **1,362 brain donors** from African-American, Hispanic/Latino, and non-Hispanic White backgrounds ([Wingo et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02291-2)).

The study quantified ~11,750 proteins and identified **858 fine-mapped causal pQTLs**. By integrating these pQTLs with GWAS data for neurological and psychiatric diseases, **119 pQTL-protein-trait triads** were found linking genetic variants to protein levels to disease risk.

The causal proteins fell into several functional categories:

- **Synaptic signaling**: Proteins involved in neurotransmitter release and receptor trafficking
- **Immune and complement pathways**: Inflammation in the brain, especially relevant for Alzheimer's disease
- **Mitochondrial metabolism**: Energy production and oxidative stress

Among the causal pQTLs linked to these diseases, about **29%** were coding variants, and most of those change the protein sequence. The rest were **non-coding**, including variants in untranslated regions (UTRs), showing that both transcriptional and post-transcriptional regulation shape brain protein levels.

Importantly, **ancestry-specific signals** were found. For example, novel loci for alcohol use disorder appeared only in African-ancestry data. This highlights that genetic architecture isn't universal—some regulatory variants are population-specific.

Predictive models trained on one ancestry generally worked well in others, but not perfectly. This means multi-ancestry studies are essential for capturing the full picture of genetic regulation (**Figure 30-3**).

![LocusZoom plots comparing African-American-specific DDX58 brain pQTL and multi-ancestry shared PPIL3 brain pQTL](../assets/figures/Wingo2025-NatGenet-Fig2.png)

**Figure 30-3. Population-specific and shared brain pQTLs across ancestries.** LocusZoom plots illustrate genetic regulation patterns across populations. (a) At the *DDX58* locus on chromosome 9, a pQTL (purple diamond) is specific to African-American (AA) donors, strongly associating with DDX58 protein levels in AA donors but not in Hispanic or non-Hispanic White (NHW) donors. (b) At the *PPIL3* locus on chromosome 2, a pQTL is shared across all three populations, demonstrating multi-ancestry regulation. Each point represents a genetic variant plotted by genomic position (x-axis) and association strength (−log₁₀ p-value, y-axis), with colors indicating linkage disequilibrium (r²) with the lead causal variant (purple diamond). Source: Wingo, A. P. et al. (2025). Multiancestry brain pQTL fine-mapping and integration with genome-wide association studies of 21 neurologic and psychiatric conditions. *Nature Genetics*, 57(9):2156–2165 ([DOI](https://doi.org/10.1038/s41588-025-02291-2)). License: CC BY 4.0.

---

## Example 4: Single-Nucleus, Interaction, and 3′ Polyadenylation QTLs in the Human Brain

Bulk tissue QTL maps blend dozens of distinct cell types together, concealing variants whose regulatory effects act only in one cellular lineage, shift with age, or alter RNA processing rather than total transcript count. Three 2026 human brain atlases expanded QTL mapping to single-cell and post-transcriptional resolution.

First, Zeng and colleagues built a multi-ancestry single-nucleus eQTL atlas of the human prefrontal cortex across 5.6 million nuclei from 1,384 donors, resolving 8 major cell classes and 27 subclasses ([Zeng et al. 2026, Nature Genetics](https://doi.org/10.1038/s41588-026-02733-5)). Using a composite cell-type specificity test, they separated broadly shared effects from lineage-restricted eQTLs, uncovered dynamic aging eQTLs whose effects change across adulthood, and mapped *trans*-eQTL hubs—such as an astrocyte *RERE*–*AUTS2* regulatory axis—that colocalize with brain-trait GWAS signals invisible in bulk cortex RNA.

Second, Jia and colleagues scaled cellular-context **interaction eQTLs (ieQTLs)** across 2,443 human brain donors, testing where a variant's expression effect varies with cell-type composition or cellular state ([Jia et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-77304-7)). They identified 9,306 interaction eGenes (ieGenes), including 3,763 interaction long non-coding RNAs (ieLncRNAs)—74% of which were previously unannotated in GENCODE—and linked these context-specific transcriptional effects across 36 brain phenotypes.

Third, genetic variants also act after transcription begins by altering where an mRNA terminates and receives its poly(A) tail. Profiling 2 million cells from 379 human brains, Nan and colleagues mapped more than 30,000 polyadenylation sites and identified cell-type-resolved **3′ alternative polyadenylation QTLs (3′aQTLs)** affecting 4,288 genes ([Nan et al. 2026, Nature Genetics](https://doi.org/10.1038/s41588-026-02758-w)). They confirmed causal 3′aQTL variants at *DHX34* and *DNAJA1* directly using prime editing and connected 168 brain-trait GWAS loci missed by bulk expression studies—including a variant shifting *SNCA* 3′ UTR isoform choice and transcript localization in Parkinson disease. Together, these single-nucleus and post-transcriptional maps show that many non-coding GWAS associations act in narrow cellular windows or through RNA processing layers that bulk eQTL catalogs overlook.

---

## Interpreting QTLs: What They Tell You (and What They Don't)

QTLs are powerful, but they come with caveats.

### Association Is Not Causation

A significant QTL means a variant correlates with a molecular trait. But correlation doesn't prove the variant directly causes the change. The variant might be in linkage disequilibrium with the true causal variant, or it might act through an intermediate factor.

For example, the famous *FTO* locus is associated with obesity. But the causal mechanism doesn't involve *FTO* itself—it involves a distant enhancer that regulates *IRX3*, a gene involved in energy metabolism. The *FTO* variants are just markers tagging the real functional element.

To prove causality, you need functional validation: CRISPR perturbations, reporter assays, or colocalization with disease GWAS signals.

### Tissue and Cell-Type Specificity

Most QTL effects are context-dependent. A variant might regulate expression only in specific tissues or cell types.

For example:
- An *APOE* eQTL in the liver affects cholesterol metabolism
- An *IL2RA* eQTL in T cells affects immune activation, but only after cytokine stimulation
- A *KLF14* pQTL in adipose tissue regulates insulin sensitivity, but only in females

This is why eQTL databases like GTEx provide tissue-specific data. If you want to understand a diabetes risk variant, you should look at pancreatic islet eQTLs, not brain eQTLs.

### eQTLs Don't Always Predict pQTLs

RNA and protein levels are correlated, but not perfectly. Many eQTLs have no corresponding pQTL because:

- **Post-transcriptional regulation**: mRNA splicing, stability, or localization can change without affecting protein
- **Translation efficiency**: Some mRNAs are translated more efficiently than others
- **Protein stability**: Some proteins are rapidly degraded after synthesis

So eQTLs tell you about *potential* protein changes, while pQTLs tell you about *realized* protein output.

### Effect Sizes Are Usually Small

Most QTLs have modest effects. A typical *cis*-eQTL explains 5–20% of variance in gene expression. *Trans*-QTLs explain less than 1%. pQTLs tend to be even smaller—1–5% per locus—because additional regulatory layers dilute the genetic signal.

But small effects matter. Complex traits are shaped by thousands of small-effect variants, and the cumulative burden adds up. That's the essence of polygenic architecture.

### Statistical Challenges

QTL mapping involves testing millions of SNP-gene pairs, so multiple testing correction is essential. Population structure can also create spurious associations if not controlled. And measurement noise—batch effects in RNA-seq, variability in proteomics—can obscure real signals or inflate false ones.

Large sample sizes help. For *trans*-QTLs and rare-variant effects, you need tens of thousands of samples to achieve statistical power.

---

## Integrating QTLs with GWAS: Finding Causal Genes

The real power of QTLs emerges when you combine them with GWAS.

Here's the workflow:

1. **Identify a GWAS locus**: GWAS identifies a disease-associated locus—let's say a region on chromosome 8 linked to Alzheimer's disease
2. **Map molecular QTLs**: eQTL/pQTL mapping shows that the same variants affect *CLU* expression in astrocytes
3. **Test colocalization**: **Colocalization** analysis tests whether the GWAS signal and the QTL signal are driven by the same causal variant
4. **Prioritize the causal gene**: If they colocalize, you have strong evidence that dysregulation of *CLU* mediates Alzheimer's risk

This approach has identified causal genes for hundreds of GWAS loci. Without QTL data, GWAS can only point to a genomic region—it can't tell you which gene in that region actually matters.

<iframe src="../assets/animations/colocalization.html" title="Do a GWAS signal and an eQTL signal share one causal variant?" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![Do a GWAS signal and an eQTL signal share one causal variant?](../assets/animations/colocalization.png)

</iframe>

The animation compares one GWAS peak with the eQTL signals of two nearby genes. Both genes have an eQTL in the region, so overlap alone cannot separate them. Comparing the signals SNP by SNP does: for gene A the same variant is strongest in both, and for gene B the GWAS and the eQTL point to different variants in linkage disequilibrium. The genotypes and p-values are simulated, so the causal variants are known. In real data they are not known, and a colocalization test instead estimates the probability that the two signals share one. Even a high probability does not prove that the gene causes the disease, because one variant can affect several traits independently.

Mendelian randomization takes this further. It uses genetic variants as instrumental variables to test whether changing a molecular trait causally affects disease risk. For example, if raising APOE protein levels reduces Alzheimer's risk, that suggests APOE is a therapeutic target.

---

## QTLs in Systems Biology: Building Regulatory Networks

QTLs don't act in isolation. They're part of larger regulatory networks where transcription factors, signaling pathways, and chromatin modifiers interact.

By integrating eQTLs, pQTLs, and protein-protein interaction data, you can map how genetic variants propagate through molecular layers:

```
DNA variant → RNA expression (eQTL) → Protein level (pQTL) → Pathway activity → Cellular phenotype → Disease risk
```

This systems view reveals:
- **Master regulators**: Variants in transcription factors that affect hundreds of downstream genes
- **Shared regulation**: Gene modules that are co-regulated by the same variants
- **Pathway-level effects**: How variants influence entire biological processes, not just individual genes

For example, variants in immune genes often form *trans*-eQTL hotspots—single loci affecting dozens of immune response genes. This suggests they regulate a shared immune pathway rather than acting on each gene independently (**Figure 30-4**).

![Multi-layer variant-to-disease QTL cascade and GWAS-QTL causal interpretation](../assets/figures/ch30_fig04_qtl_gwas_cascade.png)

**Figure 30-4. Multi-layer QTL propagation from DNA variants to disease risk and causal interpretation of GWAS loci.** (a) Systems-biology cascade from additive genotypes (0, 1, 2; mostly non-coding) through mRNA eQTLs (navy; *cis* ±1 Mb explaining 5–20% of expression variance, *trans* <1%; GTEx across 49 human tissues, where 43% of GWAS associations colocalized with a *cis*-eQTL) and post-transcriptional filtering (amber; only 40–60% of eQTLs produce a matching pQTL owing to translation efficiency, protein half-life, and post-translational regulation) to plasma and brain pQTLs (teal; typically 1–5% variance explained, with individual effects up to 30-fold; among >30 total parent-of-origin effects across 59 complex traits and 14,000+ pQTLs in Hofmeister et al. 2025, 4 known pQTLs showed significant POEs) and downstream disease links (coral; 41 plasma genes across 33 traits in Niu et al. 2025; 119 brain triads in Wingo et al. 2025). (b) Synthesis of the chapter's causal-interpretation sections: left, integrating an Alzheimer's GWAS locus (e.g., chr 8) with tissue-matched astrocyte eQTL/pQTLs (e.g., *CLU*) via colocalization and Mendelian randomization (testing whether changing a protein level such as APOE alters disease risk) prioritizes candidate causal genes; right, association does not prove causation—obesity GWAS tag SNPs at the *FTO* locus mark a distant enhancer that regulates *IRX3* (energy metabolism) rather than *FTO* itself.

Viewed across all of these layers—bulk and single-nucleus eQTLs, cellular-context ieQTLs, post-transcriptional 3′aQTLs, and developmental, imprinted, and multi-ancestry pQTLs—molecular QTL mapping replaces a static "gene → disease" picture with a mechanistic "variant → regulation → molecular trait → disease" cascade. Although individual *cis*- and *trans*-QTLs typically explain modest fractions of variance and RNA changes translate imperfectly into protein abundance, colocalization and Mendelian randomization convert statistical GWAS signals into prioritized causal genes and drug targets (**Figure 30-5**).

![Organ- and context-specific molecular QTL atlas, single-nucleus brain QTL resolution, and physical eQTL-to-pQTL molecular filter](../assets/figures/ch30_fig05_tissue_celltype_molecular_qtls.png)

**Figure 30-5. Organ- and context-specific molecular QTLs, single-nucleus brain QTL resolution, and the physical eQTL-to-pQTL filter.** (a) Tissue- and stimulus-specific QTLs anchored across the human body: brain multi-ancestry proteomics identifies 119 pQTL–protein–trait triads across 1,362 donors (Wingo et al. 2025, teal) alongside astrocyte *CLU* eQTL/pQTL colocalization with Alzheimer's disease GWAS (coral); liver *APOE* eQTLs affect cholesterol metabolism (navy); developmental plasma proteomics in 2,147 children identifies pQTLs for one-third of 1,216 proteins with effects up to 30-fold (including *IGF1*, *CRP*, *ANGPTL3*, and *APOE*; Niu et al. 2025, teal); and T-cell *IL2RA* eQTLs affect immune activation only after cytokine stimulation (navy). (b) Resolving prefrontal cortex (PFC) bulk washout (grey dashed line) into major brain cell classes uncovers three 2026 single-cell and post-transcriptional QTL layers: single-nucleus eQTLs (sn-eQTL, 5.6 million nuclei across 1,384 donors; astrocyte *RERE*–*AUTS2* *trans* hub and aging eQTLs; Zeng et al. 2026, navy), cellular-context interaction eQTLs (ieQTL, 2,443 donors, 9,306 ieGenes and 3,763 ieLncRNAs across 36 brain phenotypes; Jia et al. 2026, navy), and 3′ alternative polyadenylation QTLs (3′aQTL, 2 million cells across 379 brains, 4,288 genes and 168 GWAS loci, including *SNCA* 3′ UTR isoform and localization shifts in Parkinson disease; Nan et al. 2026, cyan). (c) Physical molecular cascade explaining why only 40–60% of eQTLs propagate to matching pQTLs: genetic effects on mRNA abundance (*cis*-eQTLs, 5–20% variance; navy) pass through ribosome translation efficiency, protein half-life and rapid degradation, and post-translational regulation or secretion (amber gates), splitting into concordant pQTLs (1–5% variance per locus, up to 30-fold individual effects; teal) versus buffered or discordant protein output (grey).

Yet even million-nucleus QTL atlases, epigenomic profiles, and genome-wide Perturb-seq screens sample only a tiny slice of all possible genetic variants, cell states, and chemical or genetic perturbations. Can we unify everything we have studied across this book—evolutionary DNA and protein sequence conservation, regulatory chromatin grammar, single-cell transcriptomic atlases, and experimental perturbations—inside predictive computational models of living cells? Chapter 31 closes the book by examining that frontier: evolutionary foundation models and AI virtual cells.

