# Chapter 12. Recessive Alleles in Human Disorders

Dominant disorders, as we have seen, need only one broken gene copy to cause problems. Recessive disorders play by different rules: you need **both alleles at a locus** to be disrupted before disease appears. Remember, we are diploid organisms—we carry two copies of every autosomal gene, one from Mom and one from Dad. If both copies fail to produce functional protein, the cell has nothing to fall back on, and disease results.

The catch? People with just one bad copy—**carriers**—are typically perfectly healthy. That single working allele makes enough protein to keep everything running normally. This is why recessive disorders often surprise families: two healthy carrier parents can have an affected child who inherited the bad allele from both sides.

**Next-generation sequencing (NGS)** technologies like **whole-exome sequencing (WES)** and **whole-genome sequencing (WGS)** have dramatically improved our ability to find recessive alleles, especially in populations where they are more likely to show up. Studies in British Pakistani and Bangladeshi communities, where marriage between relatives is culturally common, have uncovered hundreds of recessive disease associations that would be nearly impossible to detect in outbred populations ([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); [Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/); [Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

---

## Alleles, Genotypes, and Variants

Since we are diploid, every locus contains two alleles—one maternal, one paternal. Let's break down the possibilities at any given locus, using a hypothetical gene we will call Gene X:

**Homozygous reference** means both alleles match the reference genome—the "standard" sequence we use as a comparison point. You can write this genotype as `ref/ref` (for Gene X, `Xref/Xref`). This is what most people have at most loci.

**Heterozygous** means one allele is reference and the other carries a variant—some change from the reference sequence. Written as `ref/alt` (`Xref/Xalt`), where "alt" stands for alternative. This is the carrier state for recessive disorders: you have one working copy and one altered copy.

**Homozygous alternative** means both alleles carry the same variant: `alt/alt` (`Xalt/Xalt`). If that variant disrupts gene function—say, it is a nonsense mutation that truncates the protein—you have lost function from both copies. This is when recessive disease appears.

The "variant" itself is usually a **single-nucleotide variant (SNV)**—one DNA base swapped for another—or a small **insertion or deletion (indel)** of a few bases. Let's look at concrete examples.

For an SNV, imagine a position where the reference genome has the base G. A **homozygous reference** individual has G on both chromosomes (`G/G`). A **heterozygous** individual has G on one chromosome and a variant base—say T—on the other (`G/T`). A **homozygous alternative** individual has T on both chromosomes (`T/T`). If that T disrupts the gene—maybe it creates a stop codon—the homozygous alternative person loses function from both alleles (**Figure 12-1a**).

For an indel, let's say the reference sequence is ATG. A **homozygous reference** individual has `ATG/ATG`. A **heterozygous** individual might have ATG on one chromosome and ATGT on the other (a one-base insertion: `ATG/ATGT`). A **homozygous alternative** individual has `ATGT/ATGT`. If that extra T shifts the reading frame and scrambles the downstream protein sequence, both alleles are now producing nonsense (**Figure 12-1b**).

![Two gene copies with a base or a short sequence in each, for three genotypes, and the amount of working protein](../assets/figures/ch12_fig01_three_genotypes.png)

**Figure 12-1. Three genotypes at one position.** (a) Each bar is one copy of gene X, blue from the mother and yellow from the father. In this example, the variant T (red) breaks the gene. Each green shape is a working protein, and their numbers are illustrative. (b) An added T (red) shifts the reading frame of the copy that carries it.

### Biallelic Variation

**Biallelic variation**—affecting both alleles—is the key to recessive disorders. This can happen two ways:

**Homozygous**: The exact same variant appears on both alleles (**Figure 12-2a**). You inherit the same mutant allele from Mom and from Dad. This is especially common when parents are related (consanguineous), because they are more likely to both carry the same ancestral mutation. In a study of 3,222 British Pakistani adults—many with parents who were second cousins or closer relatives—94.9% of rare homozygous loss-of-function (rhLOF) variants occurred within **autozygous segments**: stretches of DNA where both chromosomes are identical because they descended from a recent common ancestor ([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

**Compound heterozygous**: Two *different* variants, one on each allele, both disrupt the gene, producing a **compound heterozygote** (**Figure 12-2b**). You might inherit variant A from Mom and variant B from Dad, and both knock out function. This is less common in consanguineous populations (where homozygous variants dominate) but shows up in outbred populations. Of the 781 genes with rhLOF variants in the British Pakistani study, 167 had already been reported with homozygous or compound heterozygous LoF genotypes in Iceland, and 299 had been reported in ExAC (**Figure 12-2c**).

![Two families with healthy carrier parents and an affected child, and three bars with numbers of genes](../assets/figures/ch12_fig02_two_ways.png)

**Figure 12-2. Two ways to lose both copies.** Circles are women, squares are men, and the diamond is the child. Half-filled parents are healthy carriers. Blue gene copies come from the mother, and yellow ones from the father. Pale copies have no variant. (a) Both parents carry the same variant (red). (b) The mother carries one variant (red) and the father another one in the same gene (purple). The child has no intact copy. (c) Genes with rare homozygous LoF variants in the British Pakistani study. For 299 of them, people with two LoF copies had also been reported in ExAC, and for 167 in Iceland.

<iframe src="../assets/animations/carrier-parents.html" title="How two healthy carriers can have an affected child" loading="lazy" style="display:block;width:100%;height:538px;margin:1.5em 0 1em;border:0">

![How two healthy carriers can have an affected child](../assets/animations/carrier-parents.png)

</iframe>

The animation follows gene X in two carrier parents. Each parent has one working copy, and its protein is enough. A child receives one copy from each parent, so there are four possible combinations, and each has a 1 in 4 chance. Only the child with two broken copies makes no working protein. The outcome is the same whether the two copies carry the same variant (homozygous) or two different variants (compound heterozygous).

For this discussion, we will focus mainly on homozygous variants, since they are more prevalent in the consanguineous cohorts that have powered recent recessive disease discoveries.

---

## Consanguinity and Autozygosity

**Consanguinity**—marriage between close relatives like first or second cousins—dramatically increases the chance of recessive disease because it boosts **autozygosity**: regions of the genome where both your chromosomes are identical by descent (IBD) from a recent common ancestor.

Here is why this matters. Imagine your parents are second cousins. They share a pair of great-grandparents. Any rare mutation those great-grandparents carried has a decent chance of being passed down both family lines to your parents, and then to you—giving you two copies of the same mutant allele (**Figure 12-3a**). It is like inheriting the same broken tool from both sides of the family.

![A family tree over five generations with a dark chromosome segment that becomes shorter, and two grids with one red square](../assets/figures/ch12_fig03_shared_ancestor.png)

**Figure 12-3. One ancestral segment through both parents.** (a) The dark part of each chromosome comes from one great-grandfather of the parents, and red is a rare variant on it. Half-filled symbols are healthy carriers, the double line joins the related parents, and the diamond is their affected child. Recombination shortens the segment in each generation. The child receives it from both sides, and the part that both copies share (yellow frame) is autozygous. The positions are invented. (b) The chance that a child has two copies of the same ancestral DNA at a given position.

<iframe src="../assets/animations/autozygous-segment.html" title="How one ancestral chromosome segment reaches a child through both parents" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![How one ancestral chromosome segment reaches a child through both parents](../assets/animations/autozygous-segment.png)

</iframe>

The animation follows one chromosome through such a family. Recombination in each generation shortens the piece that came from the great-grandfather, but the rare variant T stays on it. When both second cousins pass this piece to their child, the child's two chromosomes match at every site along the overlap. This overlap is the autozygous segment. At any one site, the chance that a child of second cousins has two copies from the same ancestor is 1 in 64. For a child of first cousins it is 1 in 16 (**Figure 12-3b**).

This effect is particularly pronounced in British Pakistani and Bangladeshi communities in the UK. In one cohort from these communities, Genes & Health, about 32% of participants are offspring of second cousins or closer ([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). In a study of 3,222 Pakistani-heritage adults, an average of 5.6% of the coding genome was autozygous—both chromosomes identical by descent—far higher than in outbred European populations, where almost no autozygosity exists ([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); **Figure 12-4**, **Figure 12-5**).

![Pairs of chromosomes 1 to 22 with dark segments on both copies, and two grids of 100 squares](../assets/figures/ch12_fig04_segments.png)

**Figure 12-4. Autozygous segments in a genome.** (a) An invented person with autozygous segments (dark) in 5.6% of the autosomes, the average in the study. In these segments, both copies are identical by descent. Chromosome lengths are to scale. (b) The segments make up 5.6% of the coding genome, but they contain 94.9% of the rare homozygous LoF variants. Each square is 1%. Data for (b): Narasimhan et al. (2016).

![Autozygous segment length and count and rare homozygous loss-of-function variants in British Pakistani adults](../assets/figures/Narasimhan2016-Science-Fig1.jpeg)

**Figure 12-5. Autozygosity and rare homozygous loss-of-function (rhLOF) variants in British Pakistani adults.** (A) Comparison of autozygous segments between British Pakistani participants in the UK (blue circles) and European individuals from the 1000 Genomes Project (orange dots, CEU population), plotting average segment length against segment count; many Pakistani-heritage individuals carry over 30 segments averaging 5–10 Mb, whereas Europeans carry almost none. (B) Number of individuals binned by autozygous genome fraction (blue bars, 0–0.12) alongside mean rhLOF genotypes per individual (orange circles, right axis), rising from ~0.4 at 6% autozygosity to ~0.6 at 10%. (C) Breakdown of 1,111 rhLOF genotypes across 781 genes by allele frequency and zygosity, predicted protein consequence (frameshift, stop gained, splice donor/acceptor), and transcript completeness (full vs partial). Source: Narasimhan, V. M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. *Science*, 352(6284):aac8624 ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). License: CC BY 4.0.

The consequence? Together, these 3,222 individuals carried 1,111 rare homozygous LoF genotypes across 781 genes. That is a treasure trove for geneticists, because it reveals which genes cause disease when completely knocked out—information that is nearly impossible to get from outbred populations where homozygous knockouts are vanishingly rare.

In a larger study of 44,190 British Pakistani and Bangladeshi individuals, 898 diseases were tested, and 185 genetic loci showed genome-wide significant associations that were stronger under a recessive model than under an additive one (**Figure 12-6**). More than 40% of these associations were novel, helped by the high autozygosity of this cohort ([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

![Manhattan plot and recessive vs additive comparison of 185 recessive disease loci in 44,190 British Pakistani and Bangladeshi adults](../assets/figures/Heng2025-AJHG-Fig1.jpg)

**Figure 12-6. Genome-wide landscape of recessive disease associations in British Pakistani and Bangladeshi adults.** (A) Manhattan plot of recessive association testing across 898 electronic-health-record diseases, plotting statistical strength (−log₁₀ p-value) by chromosomal position. Dashed lines mark genome-wide significance (GWS; p < 5 × 10⁻⁸), 5% false discovery rate (FDR5; p < 3.7 × 10⁻⁸), and the Bonferroni-corrected threshold (p < 5.5 × 10⁻¹²). Blue points highlight genome-wide significant variants with stronger evidence under a recessive than additive model, with lead variants as diamonds; three Bonferroni-significant clusters are labeled on chromosomes 2, 11, and 22. (B, C) Comparison of −log₁₀ p-values and effect sizes (beta) between recessive and additive models at significant loci. Source: Heng, T. H. et al. (2025). Widespread recessive effects on common diseases in a cohort of 44,000 British Pakistanis and Bangladeshis with high autozygosity. *American Journal of Human Genetics* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). License: CC BY 4.0.

---

## Recessive Inheritance Patterns in Human Pedigrees

Pedigree and sequencing chromatogram analyses of *WDR62* mutations across six consanguineous families (NG26, NG30, NG190, NG294, NG339, NG537) illustrate classic autosomal recessive inheritance ([Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/), Figure 2). Each chromatogram contrasts the mutant allele with the normal reference sequence, revealing a variety of mutation types—frameshifts (such as V1402GfsX12), nonsense mutations (E526X, Q470X), missense variants (W224S, E526K), and small deletions (G1280AfsX21)—all arising independently in different families (**Figure 12-7a**). This demonstrates allelic heterogeneity, one form of genetic heterogeneity: different mutations in the same gene can cause the same disease. All affected individuals are homozygous for their respective mutations, consistent with consanguinity increasing the likelihood of inheriting the same recessive allele from both parents.

![A protein with six mutations, and dividing cells beside a large folded brain and a small smooth brain](../assets/figures/ch12_fig07_wdr62.png)

**Figure 12-7. Loss of *WDR62* and brain development.** (a) The positions of the six mutations from the text in the protein of 1,523 amino acids. X marks a stop codon and fs a frameshift. (b) Neural progenitor cells divide many times and build a large, folded brain. (c) Without working WDR62, the cells divide too little (a line without a branch is a missed division). The brain stays small, and its surface can be smooth. The numbers of cells are illustrative, and the brains are schematic.

---

## Recessive Alleles in Mendelian and Complex Diseases

Traditionally, we think of recessive disorders as **Mendelian diseases**—single-gene conditions with dramatic phenotypes and clear inheritance patterns. Classic examples include cystic fibrosis, sickle cell disease, and Tay-Sachs disease. Break both copies of the gene, get the disease, with high penetrance (nearly everyone with the genotype shows symptoms).

But NGS studies have revealed that recessive alleles also contribute to **complex diseases**—conditions like hypertension, diabetes, and liver disease where multiple genes and environmental factors interact. The effects are subtler, but they are real and clinically important.

### Mendelian Disorders

A clear example comes from WES that identified homozygous recessive mutations in the *WDR62* gene across several consanguineous families. Affected individuals had severe brain malformations: microcephaly (abnormally small heads), pachygyria (unusually thick, simplified brain folds), and lissencephaly (smooth brain, lacking normal folding) ([Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/)).

The mutations varied—one family had a 4 bp deletion causing a frameshift, another had a nonsense mutation, others had missense variants—but all of them impaired *WDR62* function. The WDR62 protein is critical for neural progenitor cells, which divide to build the developing brain. Without functional WDR62 protein, these cells can't proliferate properly, leading to the severe structural defects seen in affected children (**Figure 12-7b,c**). The homozygous nature of these mutations, revealed by the consanguineous pedigrees, strongly supported recessive inheritance.

### Complex Diseases

The 44,190-person British Pakistani and Bangladeshi cohort uncovered something more surprising: 185 loci with recessive associations to common diseases. These aren't dramatic Mendelian disorders—they are everyday health conditions ([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

For instance, a missense variant in *SGLT4* (rs61746559) showed a protective effect against hypertension. People homozygous for this variant had 80% lower odds of high blood pressure (odds ratio = 0.2, p = 3 × 10⁻⁸; **Figure 12-8a**). That is a huge effect size for a common disease. One possible explanation is that the variant weakens a sodium-glucose transporter in the kidney and so affects the renin-angiotensin-aldosterone system, which regulates blood pressure. This has not been tested directly.

Another example: an intronic variant in *PNPLA3* (rs66812091) was strongly associated with non-alcoholic fatty liver disease (odds ratio = 1.3, recessive p = 2 × 10⁻¹²; **Figure 12-8b**). *PNPLA3* takes part in fat metabolism in the liver. This association was already known from additive studies, where the signal is also strong (additive p = 2 × 10⁻¹¹ in this cohort). What the recessive test added is evidence that the extra risk falls mainly on people with two copies.

These findings highlight how recessive alleles can influence complex traits through more modest effects. Traditional **genome-wide association studies (GWAS)**, which typically assume additive genetic models, often miss these recessive associations. In this cohort, 152 of the 185 loci were not genome-wide significant in the additive test (**Figure 12-8c–e**). They became visible only by specifically testing for recessive effects, which is easier where high autozygosity produces more homozygotes.

![A kidney and a liver with bars of odds, two patterns of risk for zero, one and two copies, and a grid of 185 loci](../assets/figures/ch12_fig08_recessive_effects.png)

**Figure 12-8. Recessive effects on common diseases.** (a, b) The odds of the disease in people with two copies of the variant, compared with all others. Two copies of the *SGLT4* variant lower the odds of hypertension, and two copies of the *PNPLA3* variant raise the odds of non-alcoholic fatty liver disease. (c) With an additive effect, each copy (red) adds the same risk. (d) With a recessive effect, only two copies change the risk. The bars in (c) and (d) are illustrative. (e) Each square is one locus. 152 of the 185 recessive loci (red) did not reach genome-wide significance in the additive test, and the other 33 (blue) did. Data for (a), (b) and (e): Heng et al. (2025).

---

## Population Genetics and Selection

Recessive alleles, especially harmful ones, face **natural selection** when they become homozygous. If a recessive mutation causes severe disease or death, individuals homozygous for it won't survive to reproduce, and that allele gets removed from the gene pool. In a population, however, most copies of a rare recessive allele are in healthy carriers (**Figure 12-9a**). This is why truly deleterious recessive alleles remain rare, even in consanguineous populations.

![A crowd of 200 people with 36 pale red and two red people, and two curves of the share of broken copies over 50 generations](../assets/figures/ch12_fig09_hidden.png)

**Figure 12-9. Broken copies hide in healthy carriers.** (a) A population in which 10% of all copies of a gene are broken. Pale red people carry one broken copy and are healthy. The two red people have two each, and grey people have none. (b) The calculated share of broken copies if people with the disorder never have children. A dominant allele (navy) is gone after one generation. A recessive allele (red) falls from 10% to 5% in ten generations and then even more slowly.

<iframe src="../assets/animations/hidden-in-carriers.html" title="How a recessive allele hides from selection in healthy carriers" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![How a recessive allele hides from selection in healthy carriers](../assets/animations/hidden-in-carriers.png)

</iframe>

Selection is slow because it acts only on people with two broken copies (**Figure 12-9b**). The animation starts with a simulated population of 200 people in which the broken copy makes up 10% of all copies. Of these 40 broken copies, 36 are in healthy carriers and only 4 are in people with two of them. Even if no one with two broken copies ever has children, the allele falls only from 10% to 5% in ten generations. As it becomes rarer, two copies meet in one person less often, so selection removes it even more slowly.

![Purifying selection against rare homozygous loss-of-function variants and recessive lethal-equivalent load estimates](../assets/figures/Narasimhan2016-Science-Fig2.jpeg)

**Figure 12-10. Natural selection against recessive loss-of-function variants.** (A) Autozygous regions carry significantly fewer LoF variants per unit genome length than non-autozygous regions (p = 2 × 10⁻¹⁶), whereas synonymous variants show no difference (p = 0.71), confirming purifying selection rather than a technical artifact. (B) A 13.7% deficit of rare homozygous LoF genotypes across 16,708 rare LoF variants: only 842 rare LoF variants have at least one homozygote (orange circle) versus 975.5 expected from frequency-matched synonymous variants (blue distribution). (C) Comparison of recessive lethal-equivalent estimates per person from rhLOF subsampling (~1.6, orange), epidemiological infant-mortality data (~0.5–2, blue), and Hutterite pedigrees (~0.6, green). (D) Relative derived LoF allele burden (Rxy) across populations compared with Europeans (CEU), showing a slight reduction in British Pakistani participants (BB) and a stronger reduction in Finns (FIN), with significant differences marked in orange. Source: Narasimhan, V. M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. *Science*, 352(6284):aac8624 ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). License: CC BY 4.0.

The Pakistani-heritage study quantified this effect by comparing rare LoF variants with synonymous variants of the same allele frequency (**Figure 12-10**). A 13.7% deficit was found—fewer LoF variants than expected had at least one homozygote (**Figure 12-11a**). What happened to the missing ones? They likely caused embryonic or fetal loss, preventing those individuals from reaching adulthood and being counted in the study ([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

By modeling this deficit, the study estimated that each person carries approximately 1.6 recessive lethal-equivalent LoF variants. These are mutations that, when homozygous, cause death before birth or severe disease that prevents reproduction. In consanguineous populations, where these variants become homozygous more often, this "genetic load" manifests as increased rates of pregnancy loss and infant mortality.

But here is the nuance: not all recessive knockouts are harmful. The same study found a healthy mother who was homozygous for a LoF mutation in *PRDM9*, a gene involved in meiotic recombination (how chromosomes swap segments during sperm and egg formation). She had three healthy children, indicating that complete loss of *PRDM9* has minimal health impact in humans, even though *Prdm9*-null mice of both sexes are completely sterile (**Figure 12-11b**).

This shows that loss of function does not automatically mean disease. Some genes are dispensable, or have redundant backups, or only matter in specific contexts. Together, autozygous and compound-heterozygous biallelic inheritance span a phenotypic spectrum from embryonic lethality to benign knockouts and protective alleles.

![A grid of 975 squares of which the last two rows are empty, a woman with three children, and a mouse without pups](../assets/figures/ch12_fig11_missing.png)

**Figure 12-11. Missing knockouts and harmless knockouts.** (a) Each square is one rare LoF variant that should have at least one homozygous adult in the study. Such adults were found for 842 variants (navy). About 133 variants (red outline), or 13.7%, have none, probably because many of these people died before birth or early in life. (b) Loss of both copies of *PRDM9*. The woman had three healthy children, but mice of both sexes are sterile (dashed shapes stand for missing pups). Data: Narasimhan et al. (2016).

Because most copies of a rare recessive allele hide safely inside healthy carriers, purifying selection removes recessive mutations far more slowly than dominant ones—yet still carves a measurable 13.7% deficit of rare homozygous LoF genotypes in adults (~1.6 lethal equivalents per person). Studying genetically and demographically diverse cohorts with elevated autozygosity illuminates both extremes of biallelic biology, from severe Mendelian malformations (*WDR62*) and 185 recessive common-disease loci, most of which the additive test missed, to dispensable knockouts (*PRDM9*) and a protective missense variant (*SGLT4* rs61746559) that nominates a new therapeutic target alongside *PCSK9*. Until now, however, our dominant and recessive case studies have focused mainly on single-base substitutions and tiny indels; Chapter 13 widens the lens to large-scale structural rearrangements and unstable tandem repeats that reshape whole segments of chromosomes.

