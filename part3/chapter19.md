# Chapter 19. Genetic Architecture of Traits and Disorders

We've learned that GWAS can identify hundreds or even thousands of genetic variants associated with a trait. But here's a question that might be puzzling you: if we've found all these variants, why can't we fully predict who will get a disease? Why do some people with "high-risk" genes stay healthy, while others with seemingly lower genetic risk develop the condition?

The answer lies in **genetic architecture**—the full structure of genetic influences on a trait or disorder. Understanding genetic architecture requires looking beyond raw risk-allele counts to see how rare large-effect variants and common small-effect variants work together, how genes act in specific tissues, developmental windows, and biological contexts, and how distinct genetic routes can lead to the same clinical diagnosis.

Three complex disorders—dilated cardiomyopathy (DCM), Alzheimer's disease, and autism spectrum disorder (ASD)—illustrate how composite genetic architectures operate in practice, showing why different patients can arrive at the same disorder through distinct genetic mechanisms that funnel into shared biological pathways.

---

## What Is Genetic Architecture?

Think of genetic architecture like the layout of a city, where roads, utilities, parks, and neighborhoods interlock into a single working system. Some structures are huge and unmistakable, like a downtown skyscraper; others are small and numerous, like rows of individual houses. How the city operates depends as much on the connections among those components as on the components themselves.

**Genetic architecture** is the same idea, but for traits and diseases. It encompasses all the genetic contributors to a phenotype, including:

**Variant types**: Not all genetic changes are the same. You might have single-nucleotide variants (SNVs—single-letter changes), copy-number variants (CNVs—duplications or deletions of DNA segments), indels (small insertions or deletions), or larger structural variants. Each type can affect genes in different ways (**Figure 19-1a**).

**Effect sizes**: Some variants have large, dominant effects—like the *FGFR3* mutation causing achondroplasia that we discussed earlier. Others have tiny additive effects that only matter when combined with hundreds of other variants. The genetic architecture includes both ends of this spectrum.

**Allele frequency**: Are we talking about rare variants that appear in less than 0.1% of people, or common variants that show up in 10% or more? Rare variants tend to have bigger effects (otherwise natural selection would weed them out). Common variants usually have smaller effects but are easier to study because more people carry them (**Figure 19-1b**).

**Interactions**: Genes don't act in isolation. Gene-gene interactions (epistasis) happen when the effect of one variant depends on which alleles you have at another gene. Gene-environment interactions (G × E) occur when genetic risk is modified by environmental factors like diet, stress, or toxins.

**Context dependencies**: When does the gene act? During fetal development? In childhood? Only in old age? Which tissues matter? Does it work differently in males versus females? All of this context shapes how genetic variants manifest (**Figure 19-1c**).

![Four kinds of DNA changes, a plot of odds ratio against allele frequency, and pictures of genes, food and a medicine, ages, organs and sexes](../assets/figures/ch19_fig01_architecture.png)

**Figure 19-1. The parts of genetic architecture.** (a) In each pair, the lower strip carries the change: one letter replaced, a few letters deleted, a segment duplicated, or a segment turned around. (b) Each point is one variant. Its position from left to right is the allele frequency, and its height is the change in the odds of disease. The positions of the red points (below 0.1%) and the blue points (above 10%) are illustrative. Data for *APOE* ε4 (yellow, about 15% of alleles in people of European ancestry): about 3 times the risk with one copy and 12 times with two. (c) The effect of a variant can depend on other genes, the environment, age, the tissue and sex.

Modern genomics—whole-genome sequencing (WGS) and large GWAS cohorts with hundreds of thousands of people—reveals that most traits and diseases follow a **composite genetic architecture**. That means they're shaped by a mixture of rare and common variants, with modifiers and interactions layered on top. There's no single "disease gene" that explains everything. Instead, you have a complex landscape of genetic influences.

Let's look at three examples to see how this plays out.

<iframe src="../assets/interactive/ch19-composite-architecture.html" title="Interactive frequency-versus-effect-size map of composite genetic architecture" loading="lazy" style="display:block;width:100%;height:588px;margin:1.5em 0 1em;border:0">

![Log-scale allele frequency versus odds ratio scatterplot contrasting rare high-impact variants, common GWAS variants, and APOE epsilon 4](../assets/interactive/ch19-composite-architecture.png)

</iframe>

Mapping risk alleles across minor allele frequency and odds ratio visualizes composite genetic architecture: purifying selection keeps large-effect mutations (*TTN*, *LMNA*, *PSEN1*, *APP*) rare (<1%), common GWAS variants cluster at small effects (OR 1.03–1.3), and *APOE* ε4 (~15% frequency, OR 3–12×) bridges the middle.

---

## Example 1: Dilated Cardiomyopathy (DCM)

**Dilated cardiomyopathy (DCM)** is a heart condition where the left ventricle—the main pumping chamber—becomes enlarged and weakened. The heart stretches out, losing its ability to contract efficiently (**Figure 19-2a**). Over time, this leads to heart failure.

For decades, doctors knew DCM could run in families, suggesting a genetic component. But the genetic architecture turned out to be more complex than anyone expected.

### Rare High-Impact Variants

In about **20–35% of DCM patients**, clinical testing finds a genetic cause, usually a pathogenic mutation in a key heart gene like *TTN*, *LMNA*, *DSP*, or *FLNC* ([Hershberger et al. 2021, Circulation Research](https://pmc.ncbi.nlm.nih.gov/articles/PMC8158434/); **Figure 19-2b**). These are rare variants—each mutation might appear in only one family—but they have big effects. If you carry a pathogenic *TTN* mutation (*TTN* encodes titin, a giant protein that forms the scaffold of heart muscle), your risk of developing DCM is high.

But here's the thing: even among people with these pathogenic mutations, not everyone develops DCM. Some carriers stay healthy their whole lives. That tells us the rare mutation isn't the whole story.

### Polygenic Risk

A massive GWAS compared over **14,000 DCM cases** with more than **a million controls** and found **80 genomic loci** associated with DCM ([Zheng et al. 2024, Nature Genetics](https://doi.org/10.1038/s41588-024-01952-y)). These are common variants with small effects—the kind we talked about in the last chapter.

Each of these 80 loci nudges risk by only a small margin on its own, yet together their effects accumulate. When a polygenic score (PGS) for DCM was calculated, people in the **top 1% of PGS had about 3.8 times the odds** of DCM compared to those in the middle of the distribution, and about 7 times the odds of those in the lowest 1%.

### The Plot Thickens: Modifiers and Multi-Hit Models

Here's where it gets really interesting. Among people who carry rare pathogenic variants, those with high PGS were much more likely to develop DCM than carriers with low PGS.

In other words, your polygenic background modifies the penetrance of rare mutations. The rare mutation doesn't act alone—it's influenced by the cumulative effect of common variants across the genome.

<iframe src="../assets/animations/polygenic-penetrance.html" title="How a polygenic background changes the penetrance of a rare variant" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![How a polygenic background changes the penetrance of a rare variant](../assets/animations/polygenic-penetrance.png)

</iframe>

The animation starts with two people who carry the same kind of rare variant, a truncating variant in one copy of *TTN*, on different polygenic backgrounds. The two people, their risk-allele counts and their common variant positions are examples. The two groups at the end use published numbers: among 1,546 UK Biobank carriers of rare pathogenic variants in DCM genes, 1.7% of those in the bottom fifth of polygenic scores had DCM, compared with 7.3% in the top fifth ([Zheng et al. 2024, Nature Genetics](https://doi.org/10.1038/s41588-024-01952-y)). Most of these carriers had truncating variants in *TTN*.

Some DCM patients also carry **multiple rare variants** in different cardiomyopathy-relevant genes ([Hershberger et al. 2021, Circulation Research](https://pmc.ncbi.nlm.nih.gov/articles/PMC8158434/)). It's not one big hit; it's several smaller hits that accumulate. Each variant on its own might not be enough to cause disease, but together they cross a threshold (**Figure 19-2c**).

### Limited Yield of Clinical Panels

When the evidence for about 51 candidate genes often tested in clinical genetic panels was curated, only about **19 genes had definitive, strong, or moderate evidence** for causing monogenic DCM ([Jordan et al. 2021, Circulation](https://pmc.ncbi.nlm.nih.gov/articles/PMC8247549/); **Figure 19-2d**). This means that even our best-known "DCM genes" explain only a fraction of cases.

The rest? A mix of polygenic risk, rare variants in genes we don't yet fully understand, and environmental factors like viral infections or alcohol use.

![A normal and a dilated heart in section, 100 people of whom 20 to 35 are red, four columns of colored pieces with a dashed threshold, and 51 squares of which 19 are dark](../assets/figures/ch19_fig02_dcm.png)

**Figure 19-2. The genetic architecture of dilated cardiomyopathy.** (a) In dilated cardiomyopathy the left ventricle is wide and its wall is thin. (b) Clinical tests find a genetic cause in about 20 (dark red) to 35 (dark and light red) of 100 patients. (c) Each column is one person, and those above the dashed line develop DCM (red figures). Red is a rare variant with a large effect, each purple piece is a rare variant with a moderate effect, and thin blue pieces are common variants. The first two people carry the same rare variant. The heights are illustrative. (d) Of 51 genes often included in test panels, 19 had definitive, strong or moderate evidence for DCM caused by a single gene.

### Functional Convergence

Despite all this genetic diversity, there's a unifying theme. The genes identified in both the rare-variant studies and the GWAS converge on specific biological pathways: **muscle structure** (sarcomeres and cytoskeleton), **cell adhesion** (how heart cells stick together), and **extracellular matrix (ECM)** (the scaffolding that holds the heart together).

Many of these genes are highly expressed in **cardiomyocytes** (heart muscle cells) and **fibroblasts** (cells that produce the ECM). So even though patients might have different genetic variants, those variants often disrupt the same core mechanisms.

It's like many roads leading to the same destination. Different starting points, but they all converge on heart muscle dysfunction.

---

## Example 2: Alzheimer's Disease

**Alzheimer's disease (AD)** is the most common cause of dementia, characterized by progressive memory loss, cognitive decline, and brain pathology including amyloid plaques and neurofibrillary tangles. Its genetic architecture is similarly complex.

### Rare Mutations in Early-Onset Familial AD

A small fraction of Alzheimer's cases—less than 1%—are caused by **rare, highly penetrant mutations** in three genes: *APP*, *PSEN1*, and *PSEN2*. These mutations cause early-onset familial AD, where symptoms appear before age 65, sometimes as early as the 30s or 40s (**Figure 19-3a**). If you carry one of these mutations, your risk is nearly 100%. But these cases are exceptional.

### The *APOE* ε4 Allele

The biggest genetic risk factor for late-onset AD—the common form that affects people in their 60s, 70s, and beyond—is the *APOE* ε4 allele. *APOE* comes in three major versions: ε2, ε3, and ε4. The ε4 allele increases AD risk by about **3-fold if you have one copy** and **12-fold if you have two copies** (**Figure 19-3b**).

*APOE* ε4 is common. In people of European ancestry, it makes up about 15% of all *APOE* alleles, so roughly one in four people carries at least one copy ([gnomAD](https://gnomad.broadinstitute.org/variant/19-44908684-T-C?dataset=gnomad_r4); **Figure 19-3c**). Unlike the rare *APP*, *PSEN1*, or *PSEN2* mutations, ε4 is not a guarantee of disease. Plenty of ε4 carriers never develop Alzheimer's, and plenty of non-carriers do. It's a strong risk factor, not a deterministic cause.

![Two bars along an age axis, three rising bars above pairs of chromosomes, and 100 people of whom 26 are light yellow and 2 dark yellow](../assets/figures/ch19_fig03_apoe.png)

**Figure 19-3. Rare mutations and *APOE* ε4 in Alzheimer's disease.** (a) Familial forms start before age 65, sometimes in the 30s or 40s. The common form starts in the 60s or later. (b) Risk of Alzheimer's disease compared with people who have no ε4 allele. Yellow bands on the chromosomes are ε4. (c) Number of people with one or two copies, calculated from an allele frequency of 15% with the Hardy–Weinberg rule: 26 with one copy and 2 with two.

### Polygenic Background

Large GWAS meta-analyses have identified many additional loci with smaller effects. These variants implicate pathways involved in **immune function** (especially microglia, the brain's immune cells), **lipid metabolism** (how the brain handles cholesterol and other fats), and **endocytosis** (how cells take in material from outside) ([Bellenguez et al. 2022, Nature Genetics](https://doi.org/10.1038/s41588-022-01024-z); [Andrews et al. 2023, EBioMedicine](https://doi.org/10.1016/j.ebiom.2023.104511); **Figure 19-4**).

![Alzheimer's disease risk variants plotted by minor allele frequency and effect size](../assets/figures/Andrews2023-EBioMed-Fig1.jpg)

**Figure 19-4. Alzheimer's disease risk variants span the spectrum of allele frequency and effect size.** Each point represents a genetic variant or an *APOE* genotype. The horizontal axis shows global minor allele frequency, and the vertical axis shows how strongly the variant changes disease odds. Pathogenic mutations in *APP*, *PSEN1*, and *PSEN2* sit at the top left as very rare variants with very large effects, whereas rare variants such as *TREM2* R47H have intermediate effects. Most GWAS variants sit at the bottom right (enlarged in the lower panel) as common variants with small effects, while *APOE* ε4 stands apart by being both common and strongly impactful. Source: Andrews, S. J. et al. (2023). The complex genetic architecture of Alzheimer's disease: novel insights and future directions. *EBioMedicine*, 90:104511 ([DOI](https://doi.org/10.1016/j.ebiom.2023.104511)). License: CC BY-NC-ND 4.0.

### Converging Pathways: Microglial Efferocytosis

Despite the genetic complexity, many of the implicated genes converge on a specific biological process: **microglial efferocytosis**. This is the process by which microglia—the brain's resident immune cells—recognize and clear away dead cells and debris.

Think of microglia as the brain's garbage collectors. They patrol the brain, looking for damaged neurons, protein aggregates (like amyloid), and other cellular trash. When they find it, they engulf it, digest it, and recycle the components. This process is called efferocytosis, the uptake and removal of dead cells by phagocytes.

Here's the problem: many AD risk genes—both rare and common—affect this process. *TREM2*, *ABCA1*, *APOE*, *LPL*, and others are all involved in different stages of efferocytosis:
1. Detecting "eat-me" signals on damaged cells (like phosphatidylserine)
2. Engulfing debris into phagosomes
3. Digesting material through lysosomal fusion
4. Processing metabolic byproducts like cholesterol (**Figure 19-5a**)

If this clearance system is impaired, amyloid and other toxic proteins accumulate, driving neurodegeneration (**Figure 19-5b**, **Figure 19-6**).

![A large green cell that takes in a brown fragment, breaks it down and releases yellow cholesterol, and four small cells of which three have debris outside](../assets/figures/ch19_fig05_efferocytosis.png)

**Figure 19-5. How a microglial cell clears debris.** (a) Receptors at the surface (dark blue) detect the red signals on a dead cell or its debris. The debris is engulfed into a phagosome (white), which fuses with lysosomes (pink, with red enzymes), and is digested. The dark green circle is the nucleus. The cholesterol that remains (yellow) is exported through transporters (light blue) and carried away in particles. The names are examples of genes that act at each step. (b) When one step is weak, debris and amyloid (purple) build up outside the cell. Here the cell with weak detection has no receptors, weak digestion leaves full phagosomes, and weak export leaves cholesterol inside. The drawing is schematic.

<iframe src="../assets/animations/microglia-efferocytosis.html" title="How a microglial cell clears debris, and where Alzheimer's risk genes stall it" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![How a microglial cell clears debris, and where Alzheimer's risk genes stall it](../assets/animations/microglia-efferocytosis.png)

</iframe>

The animation first follows one fragment through all four stages. It then runs four cells side by side. In three of them, one gene weakens one stage: *TREM2* for detection, *GRN* for digestion in the lysosome, and *ABCA1* for cholesterol export. The cells fail in different ways on the inside, but debris and amyloid build up outside all three. The drawing is schematic: molecules are enlarged, and the pace of the buildup is illustrative.

![Convergence of Alzheimer's disease risk genes on microglial efferocytosis pathways](../assets/figures/Andrews2023-EBioMed-Fig3.jpg)

**Figure 19-6. Prioritized Alzheimer's disease risk genes converge on microglial efferocytosis.** Many Alzheimer's disease risk genes—both rare and common—converge on microglial efferocytosis, the process by which microglia clear dead cells and debris. Different genes affect distinct stages: recognizing targets (*TREM2*), engulfing debris, digesting material in lysosomes, and recycling components (cholesterol metabolism via *ABCA1*, *APOE*, and *LPL*). This functional convergence positions impaired microglial clearance as a key hub linking immune dysfunction, lipid metabolism, and neurodegeneration. Source: Andrews, S. J. et al. (2023). The complex genetic architecture of Alzheimer's disease: novel insights and future directions. *EBioMedicine*, 90:104511 ([DOI](https://doi.org/10.1016/j.ebiom.2023.104511)). License: CC BY-NC-ND 4.0.

### Composite Model of Risk

Late-onset Alzheimer's is influenced by a composite model: rare variants (and *APOE* ε4 homozygosity, which acts almost like a rare variant in terms of effect size), common polygenic risk, and environmental/vascular factors (hypertension, diabetes, cardiovascular health).

A recent study from the K-ROAD consortium looked at individuals with **multiple genetic risk factors**. Among *APOE* ε4 carriers, those who also had a high polygenic score or a structural variant had more amyloid, and those with a high polygenic score also had worse memory. Risk accumulates ([Kim et al. 2025, Nature Communications](https://doi.org/10.1038/s41467-025-59949-y); **Figure 19-7**).

![Cumulative impact of genetic risk factors on amyloid burden and cognitive scores in Alzheimer's disease](../assets/figures/KROAD2025-NatCommun-Fig5.png)

**Figure 19-7. Genetic risk factors accumulate to worsen amyloid burden and cognitive decline in Alzheimer's disease.** Violin plots showing how the number of genetic risk factors relates to Alzheimer's disease outcomes across non-carriers, single-factor carriers (rare non-coding variants only, structural variants only, high polygenic score only, or *APOE* ε4 only), and individuals carrying 2 or 3 combined risk factors (p-values compare each purple group with non-carriers). Carriers of *APOE* ε4 only, 2 factors, or 3 factors have higher amyloid-β (Aβ) burden, lower cognitive function (lower K-MMSE scores), worse dementia severity (higher CDR-SB scores), and poorer verbal and visual memory, whereas rare non-coding variants, structural variants, or a high polygenic score alone did not differ significantly from non-carriers. *APOE* ε4 alone already has a large effect, and additional factors matter most in people who carry it, illustrating composite genetic architecture in action. Source: Kim, J. P. et al. (2025). Whole-genome sequencing analyses suggest novel genetic factors associated with Alzheimer's disease and a cumulative effects model for risk liability. *Nature Communications*, 16:4870 ([DOI](https://doi.org/10.1038/s41467-025-59949-y)). License: CC BY-NC-ND 4.0.

<iframe src="../assets/interactive/ch19-risk-accumulation.html" title="Interactive multi-hit genetic risk accumulation model for amyloid burden and cognition in Alzheimer disease" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![Dual-axis trajectory showing rising amyloid burden and falling cognitive score as APOE epsilon 4, high PGS, rare variants, and structural variants stack](../assets/interactive/ch19-risk-accumulation.png)

</iframe>

Layering *APOE* ε4, a high polygenic score, a rare variant, and a structural variant sequentially illustrates how multi-hit genetic combinations compound amyloid-β pathology and cognitive decline—explaining why individuals sharing the same primary *APOE* genotype can follow markedly different clinical trajectories.

---

## Example 3: Autism Spectrum Disorder (ASD)

**Autism spectrum disorder (ASD)** is perhaps the most genetically heterogeneous condition we'll discuss. It's not one disorder—it's a spectrum of neurodevelopmental differences with diverse genetic causes.

### *De Novo* Variants

Many cases of autism—especially those classified as level 3 (requiring very substantial support)—are associated with *de novo* variants: new mutations that weren't inherited from either parent. These include:
- *De novo* protein-truncating variants (**dnPTV**): mutations that create premature stop codons
- *De novo* copy-number variants (**dnCNV**): large deletions or duplications

These variants often hit genes involved in brain development, especially during fetal and early postnatal periods. Each individual mutation is rare, yet across cohorts these events account for a meaningful fraction of autism cases.

### Inherited Rare Variants

Many people with autism carry **inherited rare variants**—missense mutations or regulatory variants passed from parents who may not have autism themselves. Each variant might slightly increase risk without being sufficient to cause the disorder on its own.

This is sometimes called the "additive rare-variant model." You inherit a few risk variants from each parent, they add up, and if you cross a threshold, you develop ASD (**Figure 19-8a**).

### Polygenic Risk

Common SNPs explain part of the **population-level liability** for autism, but estimates of how much depend on the study. A Swedish study of strictly defined autism estimated about 49% ([Gaugler et al. 2014, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC4137411/)), while a larger GWAS of autism spectrum disorder estimated about 12% ([Grove et al. 2019, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC6454898/); **Figure 19-8b**). These are the typical GWAS variants—thousands of common alleles with tiny effects. As with the other disorders, polygenic risk modulates the impact of rare variants.

### Syndromic Autism

Some autism cases occur as part of known genetic syndromes:
- **Fragile X syndrome** (mutation in *FMR1*)
- **Rett syndrome** (mutation in *MECP2*)
- **Tuberous sclerosis** (mutations in *TSC1* or *TSC2*)

In these cases, autism features are just one part of a broader clinical picture. These syndromic cases are easier to diagnose genetically, but they're a minority of all ASD.

### Sex Differences and the Female Protective Effect

Autism is diagnosed about **4 times more often in males** than in females (**Figure 19-8c**). One explanation is the **female protective effect**: females appear to require a higher genetic burden to develop autism. In other words, females can carry more risk variants without crossing the threshold into clinical diagnosis (**Figure 19-8d**). When females do develop autism, they often carry more rare variants or a higher polygenic score than affected males.

![Two families with chromosome pairs, two bars filled to 49% and 12%, four navy figures and one green figure, and two columns with dashed lines at different heights](../assets/figures/ch19_fig08_asd.png)

**Figure 19-8. Variants, thresholds and sex in autism.** Purple squares are children with autism. Yellow chromosomes come from the father and blue ones from the mother. (a) Left, a new variant (star) that neither parent carries. Right, rare variants (purple bands) that come from both parents without autism and add up in the child. (b) Share of the liability explained by common SNPs in a study of strictly defined autism (49%) and in a larger GWAS of autism spectrum disorder (12%). (c) Four males are diagnosed for each female. (d) A brother and sister inherit the same three rare variants (purple pieces). The brother is above his threshold (dashed line), and the sister is below hers. The heights are illustrative.

<iframe src="../assets/animations/family-threshold.html" title="How rare variants from two parents add up in their children" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![How rare variants from two parents add up in their children](../assets/animations/family-threshold.png)

</iframe>

The animation follows rare variants from two parents without autism to three of their children. It puts together three ideas from this section: inherited variants that add up, a *de novo* variant, and a higher threshold in females. A brother and sister with the same three variants end up on different sides of their thresholds. The effect sizes and threshold heights are illustrative, only three chromosome pairs are shown, and crossing over is left out.

This sex difference might be biological (X-linked genes, hormonal effects) or diagnostic (females with autism might be underdiagnosed because they present differently).

### Functional Convergence

Despite involving hundreds of different genes, autism-associated variants converge on specific biological processes:
- **Neuronal development** (how neurons form and migrate during brain development)
- **Synaptic signaling** (how neurons communicate at synapses)
- **Chromatin regulation** (how DNA is packaged and which genes are turned on or off)

Many of these genes are especially active during **mid-fetal cortical development**—the period when the cortex is forming. This suggests that autism often arises from disruptions during a specific developmental window ([Willsey et al. 2013, Cell](https://pmc.ncbi.nlm.nih.gov/articles/PMC3995413/)). Together, these *de novo*, rare, and common variants combine under a **liability threshold model** that differs between sexes (**Figure 19-9**) while converging onto a compact set of gene-expression and synaptic-communication pathways (**Figure 19-10**).

![Liability threshold model of multiple genetic contributors and sex differences in autism](../assets/figures/Kim2025-MolCells-Fig3.jpg)

**Figure 19-9. Multiple genetic contributors and sex-difference models under the autism liability threshold.** (A) The liability threshold model: a person is diagnosed when cumulative genetic burden passes a threshold (red dashed line). The jars illustrate three ways to reach it: a *de novo* variant of large effect (such as a protein-truncating variant in *SCN2A*) can be sufficient on its own; a rare variant of moderate effect (such as in *NAV3*) requires additional variants; and common variants of small effect must accumulate in large numbers. (B) Two models for the sex difference in autism: females may have a higher diagnostic threshold (Model 1), or liability may vary more broadly among males (Model 2). Source: Kim, S. W. & An, J. Y. (2025). Advancing precision diagnosis in autism: Insights from large-scale genomic studies. *Molecules and Cells*, 48(8):100248 ([DOI](https://doi.org/10.1016/j.mocell.2025.100248)). License: CC BY-NC-ND 4.0.

![Functional grouping of 102 autism-associated genes into gene-expression, neuronal-communication, cytoskeleton, and other categories](../assets/figures/Satterstrom2020-Cell-Fig4.jpg)

**Figure 19-10. Autism-associated genes converge onto gene-expression regulation and neuronal communication.** Functional grouping of 102 ASD-associated genes (panel E of the source figure): 58 regulate gene expression (including chromatin regulators), 24 act in neuronal communication at synapses, 9 link to the cytoskeleton, and 11 have other functions. Genes are split by whether disruptive *de novo* variants are more frequent in individuals ascertained for ASD (53 genes, left) or for severe neurodevelopmental delay (49 genes, right), showing how many distinct genes lead to a small number of shared processes. Source: Satterstrom, F. K. et al. (2020). Large-scale exome sequencing study implicates both developmental and functional changes in the neurobiology of autism. *Cell*, 180(3):568–584.e23 ([DOI](https://doi.org/10.1016/j.cell.2019.12.036)). License: Used with attribution.

---

## Genetic Heterogeneity and Biological Convergence

Let's step back and see the pattern (**Figure 19-11**). All three disorders—DCM, Alzheimer's, and autism—show **genetic heterogeneity**: different patients have different causal genes or variants leading to clinically similar outcomes.

In DCM, one patient might have a *TTN* mutation, another might have high polygenic risk, and a third might have multiple rare variants in different genes. Yet they all end up with a dilated, weakened heart.

In Alzheimer's, one patient might carry *APOE* ε4/ε4, another might have a rare *TREM2* variant, and a third might have high polygenic risk. But they all accumulate amyloid plaques and lose neurons.

In autism, one child might have a *de novo* CNV, another might inherit multiple rare variants, and a third might have high polygenic risk. But they all show differences in social communication and repetitive behaviors.

This is the paradox of complex diseases: **many genetic routes, but shared clinical outcomes**.

How is this possible? Because of **biological convergence**. Despite the genetic diversity, the variants funnel into common pathways:
- In DCM: sarcomere structure, cell adhesion, ECM
- In Alzheimer's: microglial clearance, lipid metabolism, amyloid processing
- In Autism: synaptic signaling, chromatin regulation, neuronal development

Think of it like a river system. Many small streams start in different places—some in mountains, some in forests, some in plains. But they all flow into the same major rivers, which eventually reach the ocean. The starting points are heterogeneous, but the end point converges.

![Three patients for each of three disorders with different symbols, lines that run together into a heart and two brains, and three circles with cells and molecules](../assets/figures/ch19_fig11_convergence.png)

**Figure 19-11. Many genetic routes, shared pathways.** Each person has a different kind of risk: one rare variant with a large effect (red star; *TTN*, *TREM2* or a *de novo* CNV), several rare variants (purple stars), many common variants (blue dots) or two copies of *APOE* ε4 (yellow). In each disorder the routes meet in one organ and in shared processes, drawn in the circles. (a) Dilated cardiomyopathy: the sarcomere, links between muscle cells (green) and the extracellular matrix (yellow). (b) Alzheimer's disease: microglia, cholesterol (yellow), debris (brown) and amyloid (purple). (c) Autism: the synapse, DNA packed on nucleosomes, and a developing neuron.

<iframe src="../assets/interactive/ch19-pathway-convergence.html" title="Interactive pathway convergence diagram across dilated cardiomyopathy, Alzheimer disease, and autism" loading="lazy" style="display:block;width:100%;height:620px;margin:1.5em 0 1em;border:0">

![Convergence funnel showing heterogeneous rare, common, and modifier genetic inputs focusing onto shared cellular pathways across DCM, Alzheimer disease, and ASD](../assets/interactive/ch19-pathway-convergence.png)

</iframe>

Across dilated cardiomyopathy (sarcomere and ECM integrity), Alzheimer disease (microglial efferocytosis and lipid clearance), and autism (mid-fetal cortical synaptic signaling and chromatin regulation), distinct rare and common inputs funnel into shared cellular pathways—pointing drug discovery toward convergent pathway bottlenecks rather than individual private mutations.

### Features of Complex Genetic Architecture

Let's summarize the key features that make genetic architecture complex:

**Locus heterogeneity**: Different genes can cause the same phenotype. In DCM, mutations in *TTN*, *LMNA*, *DSP*, or *FLNC* all lead to heart failure. The genes are different, but the outcome is similar (**Figure 19-12a**).

**Allelic heterogeneity**: Different mutations in the *same* gene can have different effects. Truncating mutations in *TTN* are found in about 20% of DCM cases, but the effect of most *TTN* missense mutations is uncertain, and only a few have been linked to disease ([Feo et al. 2026, Genome Medicine](https://doi.org/10.1186/s13073-026-01605-1)). Even within one gene, there's variability (**Figure 19-12b**).

**Temporal context**: When does the gene act? Some genes matter during fetal development (like many autism genes). Others act in adulthood (like Alzheimer's risk genes). The timing shapes the phenotype (**Figure 19-12c**).

**Sex differences**: Males and females can have different genetic susceptibilities. The female protective effect in autism is one example. Sex hormones, X-chromosome dosage, and other factors modulate genetic risk.

**Penetrance and modifiers**: Having a pathogenic mutation doesn't guarantee disease. Penetrance—the probability that a genotype leads to the phenotype—is influenced by polygenic background, other rare variants, and environmental factors.

**Environmental interactions**: Genetics doesn't act in a vacuum. Diet, infections, toxins, stress, and lifestyle all interact with genetic risk. In Alzheimer's, vascular health modifies genetic risk. In DCM, viral infections or alcohol use can trigger disease in genetically susceptible people.

**Pathway convergence**: This is the flip side of genetic heterogeneity. Diverse variants converge on shared biological pathways. It's what allows clinically similar outcomes despite genetic diversity.

So **genetic architecture** isn't a simple blueprint. It's a dynamic landscape where multiple factors interact. Different people reach the same disease endpoint through different paths, and the same genetic variant can have different effects depending on the context (**Figure 19-12**).

![Four genes with marked mutations leading to one wide heart, two forms of one gene, one leading to a normal heart with a question mark and one to a dilated heart, and bars along a lifespan under two brains and a heart](../assets/figures/ch19_fig12_timing.png)

**Figure 19-12. Different genes, different mutations and different times.** (a) Mutations (red stars) in different genes lead to a similar dilated heart. The exons are schematic. (b) Two mutations in *TTN* can differ in effect. A truncating mutation (red star), which cuts the protein short, can cause DCM. The effect of most missense mutations (purple star) is uncertain (question mark). (c) Many autism genes act in the middle of fetal development (purple bar). DCM is shown in adults (red bar), and the common form of Alzheimer's disease appears in the 60s or later (navy bar). The numbers are ages in years, and the ends of the bars are approximate.

### Mapping Convergent Gene Programs with Perturbations

Standard pathway analyses check whether GWAS genes overlap curated textbook lists, which misses unannotated cellular programs and downstream *trans*-acting cascades. To map hidden regulatory convergence directly from experimental data, a 2026 framework called **Perturbscape** links single-cell CRISPR perturbation screens (Perturb-seq)—where individual genes are systematically perturbed and transcriptional responses are read out across thousands of single cells—to GWAS heritability through contrastive gene programs and Trait Relevance Scores ([Turhan et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.03.762080); **Figure 19-13a**). Applied across 34 complex traits—including erythrocyte traits, LDL cholesterol, type 2 diabetes, and autism—these perturbation-induced gene programs bridge fine-mapped GWAS loci directly with rare-variant burden genes and the *trans*-regulatory pathways connecting upstream regulators to downstream effectors. Even when common GWAS variants and rare coding mutations hit completely different genes, perturbation-defined programs expose the shared cellular circuitry linking them (**Figure 19-13b**).

![Nine cells that each have one crossed-out square, and a heat map with three blocks of rows and columns](../assets/figures/ch19_fig13_perturb.png)

**Figure 19-13. Gene programs from switching off one gene at a time.** (a) In each cell a different gene (crossed-out square) is switched off, and the activity of the other genes is measured. (b) Each row is one gene that was switched off, and each column is another gene whose activity goes up (red) or down (blue). Rows with the same pattern form a program. A program can contain both genes near GWAS loci and genes with rare variants. The data are simulated.

---

## Why This Matters

Understanding genetic architecture carries direct practical consequences for how clinicians interpret genetic tests, counsel patients, and design therapies.

**Interpreting genetic tests**: If a patient has DCM and you find a *TTN* mutation, you can't just say "case closed." You also need to consider their polygenic risk. A *TTN* carrier with low PGS might never develop symptoms, while one with high PGS might develop severe disease early. The mutation is one piece of the puzzle, not the whole answer.

**Genetic counseling**: When you tell someone they carry a risk variant, context matters. Are they in a high polygenic risk group? Do they have other rare variants? What's their family history and environment? All of this shapes their actual risk.

**Drug development**: If multiple genetic variants converge on the same pathway—like microglial efferocytosis in Alzheimer's—that pathway becomes an attractive drug target. You don't need to fix every individual variant. You just need to boost the impaired pathway.

**Precision medicine**: Understanding genetic architecture allows personalized risk prediction and treatment. If someone has high polygenic risk for DCM, you can monitor them closely and intervene early. If someone has a rare variant plus high polygenic risk, they might need more aggressive treatment.

---

## Putting It All Together

Most complex traits and disorders follow **composite genetic architectures** that combine rare high-impact variants, common polygenic risk, and context dependencies including developmental timing, sex, and environmental exposures. Because of **genetic heterogeneity**—both locus heterogeneity across distinct genes and allelic heterogeneity within the same gene—patients who share a clinical diagnosis often reach it through different genetic routes.

At the same time, risk variants act cumulatively and modify penetrance across layers of architecture: polygenic scores shift disease rates among *TTN* truncating-variant carriers in dilated cardiomyopathy, multiple genetic factors compound amyloid burden and cognitive decline in *APOE* ε4 carriers with Alzheimer's disease, and rare, *de novo*, and common alleles combine against a sex-differentiated liability threshold in autism. Yet despite this breadth of genetic causes, risk variants converge onto core biological hubs—sarcomere structure, cell adhesion, and extracellular matrix pathways in DCM; microglial efferocytosis and lipid clearance in Alzheimer's disease; chromatin regulation and synaptic signaling in autism—and perturbation-based frameworks such as Perturbscape now link fine-mapped GWAS loci, rare-variant burden genes, and *trans*-regulatory pathways across dozens of traits.

That convergence turns genetic complexity into a clinical opportunity: rather than repairing every individual mutation, therapies can target the shared biological pathways where heterogeneous risk factors meet. Having traced how single genes scale to polygenic traits and complex disease architectures in Part 3, we turn in Part 4 to the population-genetic and recombination forces—allele frequency dynamics, ancestry structure, linkage, and crossovers—that shape human genetic variation across generations.
