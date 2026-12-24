# Chapter 12. Recessive Alleles in Human Disorders

Dominant disorders, as we've seen, need only one broken gene copy to cause problems. Recessive disorders play by different rules: you need **both alleles at a locus** to be disrupted before disease appears. Remember, we're diploid organisms—we carry two copies of every autosomal gene, one from Mom and one from Dad. If both copies fail to produce functional protein, the cell has nothing to fall back on, and disease results.

The catch? People with just one bad copy—**carriers**—are typically perfectly healthy. That single working allele makes enough protein to keep everything running normally. This is why recessive disorders often surprise families: two healthy carrier parents can have an affected child who inherited the bad allele from both sides.

**NGS** technologies like WES and WGS have dramatically improved our ability to find recessive alleles, especially in populations where they're more likely to show up. Studies in British Pakistani and Bangladeshi communities, where marriage between relatives is culturally common, have uncovered hundreds of recessive disease associations that would be nearly impossible to detect in outbred populations ([Narasimhan et al 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); [Bilgüvar et al 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/); [Heng et al 2025, Am J Hum Genet](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

---

## Alleles, Genotypes, and Variants

Since we're diploid, every locus contains two alleles—one maternal, one paternal. Let's break down the possibilities at any given locus, using a hypothetical gene we'll call Gene X:

**Homozygous reference** means both alleles match the reference genome—the "standard" sequence we use as a comparison point. You'd write this as X<sub>ref</sub>/X<sub>ref</sub>. This is what most people have at most loci.

**Heterozygous** means one allele is reference and the other carries a variant—some change from the reference sequence. Written as X<sub>ref</sub>/X<sub>alt</sub>, where "alt" stands for alternative. This is the carrier state for recessive disorders: you have one working copy and one altered copy.

**Homozygous alternative** means both alleles carry the same variant: X<sub>alt</sub>/X<sub>alt</sub>. If that variant disrupts gene function—say, it's a nonsense mutation that truncates the protein—you've lost function from both copies. This is when recessive disease appears.

The "variant" itself is usually a **single-nucleotide variant (SNV)**—one DNA base swapped for another—or a small **insertion or deletion (indel)** of a few bases. Let me give you concrete examples.

For an SNV, imagine a position where the reference genome has the base G. A **homozygous reference** individual has G on both chromosomes (G/G). A **heterozygous** individual has G on one chromosome and a variant base—say T—on the other (G/T). A **homozygous alternative** individual has T on both chromosomes (T/T). If that T disrupts the gene—maybe it creates a stop codon—the homozygous alternative person loses function from both alleles.

For an indel, let's say the reference sequence is ATG. A **homozygous reference** individual has ATG/ATG. A **heterozygous** individual might have ATG on one chromosome and ATGT on the other (a one-base insertion: ATG/ATGT). A **homozygous alternative** individual has ATGT/ATGT. If that extra T shifts the reading frame and scrambles the downstream protein sequence, both alleles are now producing nonsense.

### Biallelic Variation

**Biallelic variation**—affecting both alleles—is the key to recessive disorders. This can happen two ways:

**Homozygous**: The exact same variant appears on both alleles. You inherit the same mutant allele from Mom and from Dad. This is especially common when parents are related (consanguineous), because they're more likely to both carry the same ancestral mutation. In a study of 3,222 British Pakistani adults—many with parents who were second cousins or closer relatives—94.9% of rare homozygous loss-of-function (rhLOF) variants occurred within **autozygous segments**: stretches of DNA where both chromosomes are identical because they descended from a recent common ancestor ([Narasimhan et al 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

**Compound heterozygous**: Two *different* variants, one on each allele, both disrupt the gene. You might inherit variant A from Mom and variant B from Dad, and both knock out function. This is less common in consanguineous populations (where homozygous variants dominate) but shows up in outbred populations. Of the 781 genes with rhLOF variants in the British Pakistani study, 167 had already been reported with homozygous or compound heterozygous LOF genotypes in Iceland, and 299 had been reported in ExAC.

<iframe src="../assets/animations/carrier-parents.html" title="How two healthy carriers can have an affected child" loading="lazy" style="display:block;width:100%;height:538px;margin:1.5em 0 1em;border:0">

![How two healthy carriers can have an affected child](../assets/animations/carrier-parents.png)

</iframe>

The animation follows gene X in two carrier parents. Each parent has one working copy, and its protein is enough. A child receives one copy from each parent, so there are four possible combinations, and each has a 1 in 4 chance. Only the child with two broken copies makes no working protein. The outcome is the same whether the two copies carry the same variant (homozygous) or two different variants (compound heterozygous).

For this discussion, we'll focus mainly on homozygous variants, since they're more prevalent in the consanguineous cohorts that have powered recent recessive disease discoveries.

---

## Consanguinity and Autozygosity

**Consanguinity**—marriage between close relatives like first or second cousins—dramatically increases the chance of recessive disease because it boosts **autozygosity**: regions of the genome where both your chromosomes are identical by descent (IBD) from a recent common ancestor.

Here's why this matters. Imagine your parents are second cousins. They share a pair of great-grandparents. Any rare mutation those great-grandparents carried has a decent chance of being passed down both family lines to your parents, and then to you—giving you two copies of the same mutant allele. It's like inheriting the same broken tool from both sides of the family.

<iframe src="../assets/animations/autozygous-segment.html" title="How one ancestral chromosome segment reaches a child through both parents" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![How one ancestral chromosome segment reaches a child through both parents](../assets/animations/autozygous-segment.png)

</iframe>

The animation follows one chromosome through such a family. Recombination in each generation shortens the piece that came from the great-grandfather, but the rare variant T stays on it. When both second cousins pass this piece to their child, the child's two chromosomes match at every site along the overlap. This overlap is the autozygous segment. At any one site, the chance that a child of second cousins has two copies from the same ancestor is 1 in 64. For a child of first cousins it is 1 in 16.

This effect is particularly pronounced in British Pakistani and Bangladeshi communities in the UK. In one cohort from these communities, Genes & Health, about 32% of participants are offspring of second cousins or closer ([Heng et al 2025, Am J Hum Genet](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). In a study of 3,222 Pakistani-heritage adults, an average of 5.6% of the coding genome was autozygous—both chromosomes identical by descent. That's much higher than in outbred European populations, where almost no autozygosity exists ([Narasimhan et al 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

![Narasimhan et al. 2016, Science - Figure 1](../assets/figures/Narasimhan2016-Science-Fig1.jpeg)

**Figure: Autozygosity and rare homozygous loss-of-function variants in Pakistani-heritage individuals**. *Panel A compares autozygous segments between Pakistani-heritage subjects in the UK (blue circles) and European individuals from the 1000 Genomes Project (orange dots, CEU population). Each circle represents an individual, with the x-axis showing the average length of autozygous segments and the y-axis showing the number of such segments. Pakistani individuals show dramatically more and longer autozygous segments due to consanguinity—many have over 30 segments averaging 5-10 Mb in length, while Europeans have almost none. Panel B reveals the relationship between autozygosity and rare homozygous loss-of-function (rhLOF) genotypes. Blue bars show the number of individuals binned by the fraction of their genome that is autozygous (x-axis from 0 to 0.12, meaning 0% to 12%). Orange circles track the average number of rhLOF genotypes per individual (right y-axis). As autozygosity increases, individuals carry more rhLOF genotypes—those with ~6% autozygosity (typical for first-cousin offspring) carry about 0.4 rhLOF genotypes per person on average, while those with 10% carry about 0.6 per person. Panel C breaks down the 1,111 rhLOF genotypes discovered across 781 genes by variant properties: allele frequency (rare variants dominate), genotype (mostly rare homozygotes, shown in dark colors), predicted protein consequence (frameshift, stop gained, splice donor/acceptor mutations), and whether the LOF prediction applies to all gene transcripts (full) or only some (partial). This shows how consanguinity creates a natural experiment—revealing which genes can tolerate complete knockout and which cannot. Source: Narasimhan, V.M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. Science 352(6284):aac8624. https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/. License: CC-BY.*

The consequence? These 3,222 individuals collectively carried 1,111 rare homozygous LOF genotypes across 781 genes. That's a treasure trove for geneticists, because it reveals which genes cause disease when completely knocked out—information that's nearly impossible to get from outbred populations where homozygous knockouts are vanishingly rare.

In a larger study of 44,190 British Pakistani and Bangladeshi individuals, 898 diseases were tested, and 185 genetic loci showed genome-wide significant associations that were stronger under a recessive model than under an additive one. More than 40% of these associations were novel, helped by the high autozygosity of this cohort ([Heng et al 2025, Am J Hum Genet](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

![Heng et al. 2025, Am J Hum Genet - Figure 1A](../assets/figures/Heng2025-AJHG-Fig1.jpg)

**Figure: Genome-wide landscape of recessive associations in British Pakistanis and Bangladeshis**. *This Manhattan plot displays the results from recessive association testing across the genome. Each point represents a genetic variant tested for association with one of 898 diseases from electronic health records. The y-axis shows the strength of the statistical evidence (-log10 p-value), and the x-axis shows the chromosomal position. The dashed horizontal lines mark different significance thresholds: genome-wide significance (GWS; p < 5 × 10⁻⁸, the standard cutoff for GWAS), false discovery rate of 5% (FDR5; p < 3.7 × 10⁻⁸), and Bonferroni-corrected threshold (p < 5.5 × 10⁻¹²) which accounts for multiple phenotypes tested. Blue points highlight variants that reached genome-wide significance and had stronger evidence under a recessive model than an additive model. Diamonds mark the lead variants—the most significant variant at each independent locus. Three clusters of Bonferroni-significant associations are labeled: variants associated with non-alcoholic fatty liver disease (NAFLD) on chromosome 22, disorders of porphyrin and bilirubin metabolism on chromosome 2, and thalassemia and hereditary hemolytic anemias on chromosome 11. This visualization demonstrates how increased homozygosity in consanguineous populations reveals recessive disease architectures that remain hidden in outbred cohorts. Source: Heng, T.H. et al. (2025). Widespread recessive effects on common diseases in a cohort of 44,000 British Pakistanis and Bangladeshis with high autozygosity. Am J Hum Genet. https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/. License: CC-BY.*

---

## Recessive Inheritance Patterns in Human Pedigrees

See Figure 2 from Bilgüvar et al 2010, Nature, showing recessive inheritance of *WDR62* mutations in six families (NG26, NG30, NG190, NG294, NG339, NG537). The pedigrees illustrate classic autosomal recessive inheritance, with each chromatogram showing the mutant allele (left, red bases) and the normal sequence (right, green bases). Notice the variety of mutation types—frameshifts (like V1402GfsX12), nonsense mutations (E526X, Q470X), missense variants (W224S, E526K), and small deletions (G1280AfsX21)—all occurring independently in different families. This illustrates genetic heterogeneity: different mutations in the same gene can cause the same disease. All affected individuals are homozygous for their respective mutations, consistent with consanguinity increasing the likelihood of inheriting the same recessive allele from both parents ([Bilgüvar et al 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/)).

---

## Recessive Alleles in Mendelian and Complex Diseases

Traditionally, we think of recessive disorders as **Mendelian diseases**—single-gene conditions with dramatic phenotypes and clear inheritance patterns. Classic examples include cystic fibrosis, sickle cell disease, and Tay-Sachs. Break both copies of the gene, get the disease, with high penetrance (nearly everyone with the genotype shows symptoms).

But NGS studies have revealed that recessive alleles also contribute to **complex diseases**—conditions like hypertension, diabetes, and liver disease where multiple genes and environmental factors interact. The effects are subtler, but they're real and clinically important.

### Mendelian Disorders

A great example comes from WES that identified homozygous recessive mutations in the *WDR62* gene across several consanguineous families. Affected individuals had severe brain malformations: microcephaly (abnormally small heads), pachygyria (unusually thick, simplified brain folds), and lissencephaly (smooth brain, lacking normal folding) ([Bilgüvar et al 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/)).

The mutations varied—one family had a 4-base-pair deletion causing a frameshift, another had a nonsense mutation, others had missense variants—but all resulted in complete loss of *WDR62* function. This protein is critical for neural progenitor cells, which divide to build the developing brain. Without functional *WDR62*, these cells can't proliferate properly, leading to the severe structural defects seen in affected children. The homozygous nature of these mutations, revealed by the consanguineous pedigrees, definitively proved recessive inheritance.

### Complex Diseases

The 44,190-person British Pakistani and Bangladeshi cohort uncovered something more surprising: 185 loci with recessive associations to common diseases. These aren't dramatic Mendelian disorders—they're everyday health conditions ([Heng et al 2025, Am J Hum Genet](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

For instance, a missense variant in *SGLT4* (rs61746559) showed a protective effect against hypertension. People homozygous for this variant had 80% lower odds of high blood pressure (odds ratio = 0.2, p = 3 × 10⁻⁸). That's a huge effect size for a common disease. One possible explanation is that the variant weakens a sodium-glucose transporter in the kidney and so affects the renin-angiotensin-aldosterone system, which regulates blood pressure. This has not been tested directly.

Another example: an intronic variant in *PNPLA3* (rs66812091) was strongly associated with non-alcoholic fatty liver disease (odds ratio = 1.3, recessive p = 2 × 10⁻¹²). *PNPLA3* takes part in fat metabolism in the liver. This association was already known from additive studies, where the signal is also strong (additive p = 2 × 10⁻¹¹ in this cohort). What the recessive test added is evidence that the extra risk falls mainly on people with two copies.

These findings highlight how recessive alleles can influence complex traits through more modest effects. Traditional GWAS studies, which typically assume additive genetic models, often miss these recessive associations. In this cohort, 152 of the 185 loci were not genome-wide significant in the additive test. They became visible only by specifically testing for recessive effects, which is easier where high autozygosity produces more homozygotes.

---

## Population Genetics and Selection

Recessive alleles, especially harmful ones, face **natural selection** when they become homozygous. If a recessive mutation causes severe disease or death, individuals homozygous for it won't survive to reproduce, and that allele gets removed from the gene pool. This is why truly deleterious recessive alleles remain rare, even in consanguineous populations.

<iframe src="../assets/animations/hidden-in-carriers.html" title="How a recessive allele hides from selection in healthy carriers" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![How a recessive allele hides from selection in healthy carriers](../assets/animations/hidden-in-carriers.png)

</iframe>

Selection is slow because it acts only on people with two broken copies. The animation starts with a simulated population of 200 people in which the broken copy makes up 10% of all copies. Of these 40 broken copies, 36 are in healthy carriers and only 4 are in people with two of them. Even if no one with two broken copies ever has children, the allele falls only from 10% to 5% in ten generations. As it becomes rarer, two copies meet in one person less often, so selection removes it even more slowly.

![Narasimhan et al. 2016, Science - Figure 2](../assets/figures/Narasimhan2016-Science-Fig2.jpeg)

**Figure: Natural selection against recessive loss-of-function variants**. *This figure quantifies how natural selection removes harmful recessive variants. Panel A shows that autozygous regions (where variants become homozygous) have significantly fewer LOF variants per unit length compared to non-autozygous regions—a depletion visible when comparing "LOF A" (LOF in autozygous) to "LOF NA" (LOF in non-autozygous). In contrast, synonymous variants (which don't affect protein function) show no such difference, confirming this is selection against harmful variants, not a technical artifact. Panel B demonstrates a 13.7% deficit of rare homozygous LOF genotypes. The study compared 16,708 rare LOF variants to frequency-matched synonymous variants: only 842 rare LOF variants had at least one homozygote (orange circle), versus an expected 975.5 synonymous variants with homozygotes (blue distribution). This missing 13.7% likely represents lethal or severely deleterious variants that kept homozygotes from surviving to adulthood or from being healthy enough to join the study. Panel C compares different estimates of recessive lethal load—how many lethal-equivalent mutations each person carries. The direct estimate from rhLOF variants in this study (orange) finds ~1.6 lethal equivalents per person. Estimates from infant mortality data (blue circles) range from about 0.5 in this study's own birth cohort to about 2, and the estimate from Hutterite pedigrees (green) is about 0.6. Panel D shows that Pakistani-heritage populations (BB) have slightly reduced LOF allele burden compared to Europeans (CEU), but less reduction than the Finnish population (FIN), which experienced a severe bottleneck. The x-axis (Rxy) represents the relative number of population-specific derived LOF alleles (under neutrality, this ratio should be 1.0). Error bars show standard errors, with significant differences marked by orange circles. This fits the idea that purifying selection acts on recessive LOF alleles when related parents make them homozygous more often. Source: Narasimhan, V.M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. Science 352(6284):aac8624. https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/. License: CC-BY.*

The Pakistani-heritage study quantified this effect by comparing rare LOF variants with synonymous variants of the same allele frequency. A 13.7% deficit was found—fewer LOF variants than expected had at least one homozygote. What happened to the missing ones? They likely caused embryonic or fetal loss, preventing those individuals from reaching adulthood and being counted in the study ([Narasimhan et al 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

By modeling this deficit, the study estimated that each person carries approximately 1.6 recessive lethal-equivalent LOF variants. These are mutations that, when homozygous, cause death before birth or severe disease that prevents reproduction. In consanguineous populations, where these variants become homozygous more often, this "genetic load" manifests as increased rates of pregnancy loss and infant mortality.

But here's the nuance: not all recessive knockouts are harmful. The same study found a healthy mother who was homozygous for a LOF mutation in *PRDM9*, a gene involved in meiotic recombination (how chromosomes swap segments during sperm and egg formation). She had three healthy children, indicating that complete loss of *PRDM9* has minimal health impact in humans, even though mice of both sexes are sterile without it.

This shows that "loss of function" doesn't automatically mean "disease." Some genes are dispensable, or have redundant backups, or only matter in specific contexts. The *PRDM9* example reminds us that the effects of recessive alleles span a spectrum from lethal to neutral to occasionally even beneficial.

![Figure 12-1. Biallelic inheritance routes and the phenotypic spectrum of homozygous recessive variants](../assets/figures/chapter12_fig1_recessive_autozygosity.png)

**Figure 12-1. Two routes to biallelic inheritance and the phenotypic spectrum of homozygous recessive variants.** (a) Left: a four-generation first-cousin pedigree (1/16 IBD chance per locus; second cousins 1/64) showing how one ancestral mutant segment (navy) reaches an affected child through both carrier parents to yield a homozygous genotype (Xalt/Xalt) within an autozygous tract (94.9% of rare homozygous LOF variants in the British Pakistani cohort, n = 3,222, mean 5.6% coding autozygosity). Right: unrelated carriers transmitting two distinct mutant alleles (navy and cyan) produce a compound heterozygote (Xalt1/Xalt2; of the 781 genes with rhLOF variants in the British Pakistani study, 167 had been reported with homozygous or compound heterozygous LOF genotypes in Iceland and 299 in ExAC). Standard symbols denote unaffected (open), carrier (half-filled), affected (solid), and consanguineous union (double line). (b) Qualitative ordered spectrum of homozygous recessive outcomes from population-level embryonic lethality (coral; 13.7% deficit, 842 observed vs 975.5 expected frequency-matched synonymous homozygotes; ~1.6 lethal equivalents/person) and Mendelian brain malformation (navy; *WDR62*), through complex-disease risk (amber; intronic *PNPLA3* rs66812091 in NAFLD, OR = 1.3, recessive p = 2 × 10⁻¹²; part of 185 recessive loci in n = 44,190), to a dispensable knockout (grey; *PRDM9*) and a protective homozygous missense variant (teal; *SGLT4* rs61746559, 80% lower hypertension odds, OR = 0.2, p = 3 × 10⁻⁸).

---

## Summary

Recessive alleles reveal fundamental insights about human biology and disease across a spectrum from rare Mendelian disorders to common complex traits (Figure 12-1). By studying consanguineous populations where both copies of genes are more likely to be knocked out, we've learned several key lessons about human genetics.

**Gene essentiality varies widely.** Not all knockouts are harmful. The discovery of a healthy, fertile woman with complete *PRDM9* knockout demonstrates that some genes essential for fertility in mice are dispensable in humans ([Narasimhan et al 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). Her three healthy children and alternative meiotic recombination patterns show that humans have compensatory mechanisms not present in other mammals. This teaches us to be cautious when interpreting predicted loss-of-function variants—context matters, and human biology doesn't always follow animal models.

**Selection shapes the genetic landscape.** Each person carries approximately 1.6 recessive lethal-equivalent variants. Natural selection efficiently removes the most harmful recessive alleles when they become homozygous, explaining the 13.7% deficit of expected rare homozygous knockouts in adult populations. This "genetic load" manifests as increased embryonic lethality and infant mortality in consanguineous families, but the exact variants differ between individuals, spreading the burden across the genome.

**Recessive effects extend beyond Mendelian disease.** The identification of 185 loci with recessive associations to common diseases like hypertension and fatty liver disease challenges the additive model that dominates GWAS. Traditional studies often miss these effects because they appear mainly when variants are homozygous—rare in outbred populations but common where autozygosity is high. This suggests we've been missing a significant component of disease architecture.

**Clinical applications are emerging.** Severe recessive disorders like *WDR62* brain malformations enable genetic counseling and prenatal diagnosis for at-risk families. But the real excitement lies in protective variants like *SGLT4* for hypertension. If knocking out a gene lowers disease risk without side effects, that gene becomes a drug target. This is "human genetics-guided drug development"—using natural knockouts as proof-of-concept for therapeutic interventions, the same logic behind PCSK9 inhibitors for cholesterol.

**Diverse populations are essential for discovery.** The focus on European-ancestry cohorts has created blind spots in our understanding of human genetics. British Pakistani and Bangladeshi populations, with their unique demographic history, have uncovered hundreds of recessive associations invisible in other cohorts. This isn't just about ancestry—it's about studying populations with different evolutionary histories and demographic structures to build a complete picture of human genetic architecture.

As whole-genome sequencing becomes routine, we'll continue identifying natural human knockouts across diverse populations. Each discovery teaches us which genes are truly essential, which have redundant backups, and which harbor hidden recessive effects on common diseases. The key insight: two broken copies teach us different lessons than one broken copy, and both are essential for understanding human health and designing better therapies.