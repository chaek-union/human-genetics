# Chapter 20. Allele Frequency

Here's a question that might seem obvious but turns out to be profound: is a genetic variant rare or common?

If you sequence one person's genome and find a variant that's not in the reference sequence, what does that tell you? Not much, actually. Maybe it's a harmless difference that appears in millions of people worldwide. Maybe it's a disease-causing mutation that just arose in this person. Maybe it's somewhere in between. You can't tell from looking at one genome.

Genetic variation is observed in individuals, but its meaning emerges only when viewed within a **population**. When a DNA variant occurs in a single person, it's a private event—we don't know if it's important or just noise. But when it's shared among many individuals, it reflects the combined forces of **mutation, selection, and genetic drift** that have shaped the genetic landscape over thousands of generations.

To describe how common or rare a variant is, geneticists use the concept of **allele frequency**. It's a simple idea—what proportion of all copies of a gene carry this particular variant?—but it turns out to be remarkably powerful. Allele frequency tells us about evolutionary history, disease risk, and population structure all at once.

Recent large-scale genome analyses have given us an unprecedented view of allele frequency. **141,456 people** from diverse populations were sequenced in the gnomAD database, cataloging hundreds of millions of variants ([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). This dataset is large enough to detect variants that appear in only one or two people out of hundreds of thousands. It's revolutionized how we think about genetic variation.

Let's start with the basics and build up to why this matters.

---

## Definition of Allele Frequency

**Allele frequency** is the proportion of a specific allele among all alleles at a given genetic locus in a population. Think of it as asking: if we collected all the copies of this gene from everyone in the population, what fraction would have this particular variant?

Here's where being human (and diploid) matters. Each person has two copies of every autosomal gene—one from mom, one from dad. So each person contributes two alleles to the population count.

Let's work through a concrete example. Suppose we're looking at one specific position on chromosome 21. At this position, most people have an A (adenine), but occasionally someone has a T (thymine) instead.

Now imagine we've sequenced **141,456 people**—that's the size of the gnomAD dataset. We find that **one person** is heterozygous for this variant—they have one A and one T. Everyone else is AA.

How do we calculate the allele frequency of the T allele?

First, count the total number of alleles in the dataset:
```
141,456 people × 2 alleles per person = 282,912 alleles
```

Second, count how many T alleles we observed. Our one heterozygote has one T allele, so:
```
1 T allele out of 282,912 total alleles
```

The allele frequency is:
```
1 ÷ 282,912 = 0.0000035
```

We usually express this as a percentage: **0.00035%**. That's extremely rare—about 3.5 in a million.

---

## How to Calculate Allele Frequency

The general formula is simple:

**Allele frequency = (number of variant alleles) ÷ (2 × number of individuals)**

The key is remembering to count both alleles from homozygotes and one allele from heterozygotes (**Figure 20-1a**). Four carrier scenarios in the gnomAD dataset (141,456 people = 282,912 alleles) illustrate how these counts translate into frequencies (**Table 20-1**, **Figure 20-1b**).

**Table 20-1. Worked allele-frequency calculations across carrier scenarios in gnomAD (282,912 total alleles).**

| Scenario | Heterozygotes (AT) | Homozygotes (TT) | T alleles | Calculation | Frequency |
|----------|-------------------|------------------|-----------|-------------|-----------|
| One carrier | 1 | 0 | 1 | 1 ÷ 282,912 | 0.00035% |
| Two heterozygotes, three homozygotes | 2 | 3 | 8 | 8 ÷ 282,912 | 0.0028% |
| Ten heterozygotes | 10 | 0 | 10 | 10 ÷ 282,912 | 0.0035% |
| Ten homozygotes | 0 | 10 | 20 | 20 ÷ 282,912 | 0.0071% |

**Counting rule**: Each heterozygote contributes 1 variant allele, each homozygote contributes 2 variant alleles. All four frequencies are far below 0.1%, so all four variants count as ultra-rare in the categories described later in this chapter.

![Twenty people with chromosome pairs, a row of 40 chromosomes with five red bands, and a field of squares with one square enlarged into 1,000 dots](../assets/figures/ch20_fig01_counting.png)

**Figure 20-1. Counting copies, not people.** (a) Each person has two copies of the chromosome. Red bands are T, and copies without a band have A. Three people with AT add one T each, and one person with TT adds two. The bottom row lines up all 40 copies. The data are simulated. (b) A sample the size of gnomAD, with one person who has AT (red). Each square on the left is 1,000 people, and the last, narrower one is 456 people. The dark square is enlarged on the right, where each dot is one person.

The animation below applies this rule to 20 simulated people, then to the single heterozygote in gnomAD. Watch the chromosome copies leave each person: the denominator is the number of copies, not the number of people.

<iframe src="../assets/animations/allele-count.html" title="Counting gene copies to get an allele frequency" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![Counting gene copies to get an allele frequency](../assets/animations/allele-count.png)

</iframe>

---

## Minor Allele Frequency (MAF)

At most positions in the genome, we find two alleles in the population. One is more common—we call this the **major allele**. The other is less common—the **minor allele**. The frequency of the minor allele is called the **minor allele frequency (MAF)**.

For example, suppose at a certain position:
- 92% of alleles are A (the major allele)
- 8% of alleles are T (the minor allele)

The MAF is 0.08, or 8%.

Why do we care about the minor allele specifically? Because in population genetics and genome-wide association studies (GWAS), we're usually interested in the less common variant. The major allele is often just the "reference" or "normal" state. The minor allele is what varies, and variation is what we study.

MAF is also useful for categorizing variants. A variant with MAF > 5% is common—lots of people carry it. A variant with MAF < 1% is rare—few people have it. These categories matter because common and rare variants behave differently in studies and have different evolutionary implications.

---

## Variant Categories by Frequency

Geneticists divide variants into categories based on allele frequency. However, **the exact cutoffs vary considerably between studies and research contexts**. There is no universal consensus, and different fields use different thresholds depending on their specific questions and datasets.

### Commonly Used Classification Schemes

Multiple classification systems exist in the literature, reflecting different research questions and study designs (**Table 20-2**, **Figure 20-2a**).

**Table 20-2. Representative allele-frequency classification thresholds across major human genetics studies.**

| Study | Common | Low-frequency | Rare | Ultra-rare/Singleton |
|-------|--------|---------------|------|----------------------|
| **1000 Genomes ([Byrska-Bishop et al. 2022, Cell](https://doi.org/10.1016/j.cell.2022.08.004))** | AF > 1% | – | AF ≤ 1% (excluding singletons) | Singletons (AC = 1) |
| **Schizophrenia genetics ([Akingbuwa et al. 2022, Molecular Psychiatry](https://doi.org/10.1038/s41380-022-01621-8))** | MAF > 1% | – | AF < 0.1% (excluding singletons) | Singletons only |
| **Gene expression heritability ([Hernandez et al. 2019, Nature Genetics](https://doi.org/10.1038/s41588-019-0487-7))** | – | – | – | Singletons; gnomAD MAF < 0.01% |
| **AD/dementia GWAS ([Andrews et al. 2023, EBioMedicine](https://doi.org/10.1016/j.ebiom.2023.104511))** | MAF > 5% | 1–5% | 0.1–1% | MAF < 0.1% |
| **COVID-19 severity ([Fallerini et al. 2021, Human Genetics](https://doi.org/10.1007/s00439-021-02397-7))** | MAF ≥ 5% | 1% ≤ MAF < 5% | 0.1% ≤ MAF < 1% | MAF < 0.1% |

**Key observation**: As noted in a comprehensive review, "the threshold of MAF in rare variants has not yet been clearly defined" and varies between 0.1% and 5% across studies ([Momozawa & Mizukami 2021, Journal of Human Genetics](https://doi.org/10.1038/s10038-020-00845-2)). The cutoffs are somewhat arbitrary and should be chosen based on the specific research question, disease penetrance, and available sample size.

### Why Do Cutoffs Vary?

The variation in frequency thresholds reflects different research priorities:

**Disease-specific considerations**: For highly penetrant neuropsychiatric disorders, researchers often focus on ultra-rare variants or singletons that likely represent recent, highly deleterious mutations. In schizophrenia genetics, ultra-rare variants (singletons only) showed the strongest association with disease, while "rare" variants (AF < 0.1% excluding singletons) showed no significant enrichment ([Akingbuwa et al. 2022, Molecular Psychiatry](https://doi.org/10.1038/s41380-022-01621-8)). This suggests that the most deleterious variants are truly ultra-rare, supporting stringent thresholds for some disorders.

**Methodological and technological constraints**: Cutoffs can differ even within one paper. When the 1000 Genomes Project was resequenced at high coverage (30×), the authors sorted the discovered variants into singletons, rare (AF ≤ 1%), and common (AF > 1%). To test imputation in the same paper, they used very rare (MAF < 0.5%), rare (0.5% ≤ MAF < 5%), and common (MAF ≥ 5%) ([Byrska-Bishop et al. 2022, Cell](https://doi.org/10.1016/j.cell.2022.08.004)). Array-based GWAS historically focused on MAF > 5% due to imputation limitations, while whole-genome sequencing enables finer distinctions.

**Statistical and biological considerations**: Studies examining gene expression found that 90% of singleton heritability derives from variants with population frequency < 0.01% in gnomAD ([Hernandez et al. 2019, Nature Genetics](https://doi.org/10.1038/s41588-019-0487-7)). This suggests that functionally important regulatory variants are kept at extremely low frequencies by selection, motivating even stricter definitions of "ultra-rare" for specific biological questions.

When reading genetic studies, always check how the authors define their frequency categories—it matters for interpretation.

### Understanding Singletons and Singleton Heritability

Two practical questions arise whenever a study highlights singletons. First, how can a variant observed in only one person out of thousands be separated from a random sequencing error? The key is to distinguish cohort-level counts from individual-level read evidence. An allele count of `AC = 1` means that only one person in the cohort carries the variant, not that only one sequencing read observed it. In that carrier's genome sequenced at 36× depth, a true heterozygous singleton typically appears in roughly half of the aligned reads on both forward and reverse strands—for example, allelic depth `AD = [18, 18]` with high genotype quality—whereas a random base-calling error appears in only one or two reads (`AD = [35, 1]`). Checking large external reference databases such as gnomAD then determines whether a cohort singleton is genuinely ultra-rare in the wider population or merely a low-frequency allele sampled once by chance ([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)).

Second, if a singleton appears in only one individual, how can researchers estimate **singleton heritability** at all? Standard single-variant regression fails because one carrier provides no degrees of freedom to fit a separate slope per variant. Instead, variance-component models and Haseman–Elston regression aggregate all singletons across a gene window or across the genome into a joint rare-variant burden or genetic relatedness summary, asking whether individuals carrying more ultra-rare singletons (or sharing rare-variant profiles) show systematically larger phenotype variance or extreme expression shifts ([Weiner et al. 2023, Nature](https://doi.org/10.1038/s41586-022-05684-z)). Just as importantly, pay close attention to the denominator when reading statements such as "90% of singleton heritability derives from variants with frequency < 0.01% in gnomAD." Suppose total trait variance is 100 and all singletons combined explain 2 units of that variance (2% heritability); then 90% of singleton heritability means 1.8 out of those 2 units—not 90 out of 100. The 90% figure tells us which fraction of the singleton signal comes from truly ultra-rare variants rather than common or low-frequency alleles that happened to appear once in a smaller sample.

### General Framework

Despite variation in exact thresholds across studies, most analyses follow the general pattern summarized in **Table 20-3** and **Figure 20-2b**.

**Table 20-3. General minor allele frequency categories, typical allele ages, selection patterns, and study implications.**

| Category | Typical MAF Range | Typical Allele Age | Selection Pattern | Study Implications |
|----------|-------------------|-------------------|-------------------|-------------------|
| **Common** | > 5% | Thousands to tens of thousands of years | Usually neutral or weakly selected | Useful for GWAS; high statistical power |
| **Low-frequency** | 1–5% | Intermediate | Mild selection or recent spread | Moderate power; specialized designs needed |
| **Rare** | 0.1–1% (or < 1%) | Recent (hundreds to thousands of years) | Often under purifying selection; may be functional | Large effects but hard to study; low power |
| **Ultra-rare** | < 0.1% | Very recent | Strong selection; often deleterious | Detected mainly by sequencing; often private |
| **Private (singletons)** | ~0% | Very recent (1–10 generations); often *de novo* | Not yet filtered by selection | Uncertain significance; most will be lost |

### Key Insights by Category

**Common variants** have persisted through many generations because they don't harm fitness much. Most are in non-coding regions or have minimal functional impact. They're old enough that selection has had plenty of time to act—if they were harmful, they'd be gone by now. Their high frequency makes them ideal for GWAS, where you need many people carrying the variant to detect associations.

**Rare variants** tell a different story. Here's a striking pattern from the gnomAD data: when loss-of-function variants were examined—mutations that completely break a gene by introducing a premature stop codon or disrupting splicing—most were found to be **singletons** ([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). Each variant appeared in only one person out of 141,456. Why? Because breaking an important gene reduces fitness, and **purifying selection** removes these harmful variants before they can spread. Rare variants are often functional and frequently deleterious—they're kept rare by selection constantly pushing them down.

The definition of "rare" varies by context. For highly penetrant Mendelian diseases where even heterozygotes show symptoms, researchers often use stricter thresholds (MAF < 0.1% or even < 0.01%) to filter out benign variants ([Hall et al. 2018, European Journal of Human Genetics](https://doi.org/10.1038/s41431-018-0169-4)). For complex diseases with reduced penetrance, more relaxed thresholds (MAF < 1% or < 5%) are common. The choice depends on the expected disease prevalence, penetrance, and genetic heterogeneity.

**Private variants** are too new to tell us much about selection. They haven't been tested by evolutionary forces yet. Most arose recently—perhaps *de novo* in the individual, or inherited from a parent who got a new mutation. Most will disappear in the next few generations through random chance or selection, but a tiny fraction might persist or even spread if they happen to be neutral or beneficial.

The distinction between these categories has become sharper as datasets have grown. With over 140,000 people sequenced, we can confidently distinguish variants that appear in hundreds of people from those that appear in just one or two—something impossible with smaller sample sizes.

![Five rows of colored bars that end at different frequencies, and four grids of 100 dots with more dark dots at higher frequencies above a colored frequency scale and a yellow wedge for age](../assets/figures/ch20_fig02_categories.png)

**Figure 20-2. Frequency categories, carriers and cutoffs.** (a) The cutoffs in **Table 20-2**. An empty stretch is a range that the study gives no category for. In the schizophrenia study, rare variants are below 0.1% and common variants above 1%. In the gene expression study, ultra-rare variants are below 0.01%. (b) Dark dots are the people out of 100 who carry at least one copy, expected for allele frequencies of 0.05%, 0.5%, 2% and 8%. A singleton is seen as one copy in the whole dataset. Both frequency scales are logarithmic, and ultra-rare variants continue to the left. The yellow wedge shows the typical age of the alleles, which rises with frequency.

---

## How Selection Shapes Allele Frequency

Allele frequency serves as both a descriptive statistic and a window into evolutionary history. The frequency of a variant tells you something about how natural selection has acted on it.

Think of natural selection as a filter. Beneficial mutations tend to spread, although most new ones are still lost by chance while only a few copies exist. Neutral mutations drift through randomly—some make it, some don't. Harmful mutations get caught and removed. The frequency of a variant reflects which of these processes has been dominant.

### The Frequency-Function Relationship

There's a striking pattern in genomic data: **the more severe a variant's functional impact, the rarer it tends to be.**

- **Synonymous variants** (don't change the amino acid, **Figure 20-3a**) → often common
- **Missense variants** (change one amino acid) → intermediate frequencies
- **Nonsense variants** (truncate the protein) → almost always rare

This gradient reflects selection intensity. Variants that break genes completely are removed quickly. Variants with subtle effects take longer to remove, or may drift to moderate frequency if their effects are small enough (**Figure 20-3b**).

![One codon changed in three ways with the resulting chains of amino acids, and three plots of many thin lines that reach high, lower and very low frequencies](../assets/figures/ch20_fig03_effect.png)

**Figure 20-3. Harmful variants stay rare.** (a) The codon CAA with one letter changed (colored). The synonymous change keeps the amino acid, the missense change replaces it (purple), and the nonsense change stops the chain (stop sign), so the rest (dashed) is not made. (b) Each line is one new variant that starts as 1 of 1,000 copies (0.1%). Lines that reach the bottom were lost, and each heading gives the number that became common. Thick lines are variants that rose above 5% (dashed line, blue area). In this simulation, synonymous, missense and nonsense variants are passed on 0%, 2% and 20% less often. These costs are chosen for illustration. The frequency scale is logarithmic.

The animation below shows how this gradient builds up. It follows 500 new variants of each type in a simulated population of 500 people. The fitness costs are chosen for illustration, not measured from real variants.

<iframe src="../assets/animations/effect-frequency.html" title="New synonymous, missense and nonsense variants followed for 1,000 generations" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![New synonymous, missense and nonsense variants followed for 1,000 generations](../assets/animations/effect-frequency.png)

</iframe>

### Selection Coefficient and Population Size

The fate of a new variant depends on two things:
1. **Selection coefficient (s)**: How much it affects fitness
2. **Effective population size (Ne)**: How large the population is

Here's the critical relationship:

> **Selection is only effective when s > 1/Ne**

If your selection coefficient is smaller than this threshold, the variant behaves like it's neutral—its fate is determined by random chance (**genetic drift**) rather than by selection (**Figure 20-4a**).

**In large populations**:
- Ne is large → 1/Ne is small
- Even tiny fitness effects matter
- Selection efficiently removes harmful variants
- Few deleterious alleles persist

**In small populations**:
- Ne is small → 1/Ne is large
- Only large fitness effects overcome drift
- Mildly harmful variants behave neutrally
- More deleterious alleles persist by chance (**Figure 20-4b**)

The animation below starts with drift alone, as each generation copies randomly chosen gene copies from the one before. It then puts the same harmful allele (s = 1%) into a population of 25 people and a population of 5,000. This is a simulation, and Ne here equals the number of people.

<iframe src="../assets/animations/drift-selection.html" title="The same harmful allele in a small and a large population" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![The same harmful allele in a small and a large population](../assets/animations/drift-selection.png)

</iframe>

Human populations have moderate effective sizes (Ne ≈ 10,000–50,000, depending on ancestry), so selection can act on variants with effect sizes down to about 0.01–0.002% (**Figure 20-4c**). But that still means many mildly deleterious variants persist at low frequency, drifting around until selection eventually removes them or they disappear by chance.

This explains why loss-of-function variants are overwhelmingly rare but not completely absent. They keep arising through mutation, and in a finite population, it takes time for selection to purge them. Some stick around for a few generations before disappearing. A few get lucky and drift to higher frequency before selection catches up.

![Eight rows of red and blue dots joined by lines, two plots of ten lines for a small and a large population, and a plot split by a diagonal line into a green and a purple area](../assets/figures/ch20_fig04_drift.png)

**Figure 20-4. Genetic drift and natural selection.** (a) Each row is one generation of 20 copies, from the first at the top to the last at the bottom. Red copies carry T and blue ones A. Lines connect each copy to the randomly chosen copy it comes from. The percentages are the frequency of T, which here is neither helpful nor harmful. (b) Ten runs of a harmful allele that starts at 40%. Among 25 people, chance decides, and the allele reached 100% in 3 of the 10 runs. Among 5,000 people it declined in every run. (c) Selection decides above the line s = 1/Ne (green), and drift decides below it (purple). The points are the two populations in (b), and the darker band marks human populations (Ne of 10,000–50,000). Both axes are logarithmic. The data in (a) and (b) are simulated.

### The Allele Frequency-Effect Size Spectrum

This inverse relationship between allele frequency and effect size creates a distinctive pattern in genetic disease. Variants across the genome occupy different positions along two dimensions: how common they are (minor allele frequency) and how much they affect disease risk (effect size), as illustrated for Alzheimer's disease (**Figure 20-5**).

![Genetic architecture of Alzheimer's disease plotting minor allele frequency against effect size](../assets/figures/Andrews2023-EBioMed-Fig1.jpg)

**Figure 20-5. Genetic architecture of Alzheimer's disease showing the relationship between allele frequency and effect size.** Variants are conceptualized along two dimensions: population minor allele frequency (x-axis, log scale) and effect size as odds ratio (y-axis, log scale). Highly penetrant mutations in *APP*, *PSEN1*, and *PSEN2* causing autosomal dominant Alzheimer's disease are extremely rare with large effect sizes, so they are drawn separately at the upper left, off the numeric axes. *APOE* genotypes show intermediate patterns with the *APOE* ε4/ε4 genotype at ~3% frequency conferring substantial risk (OR ~12). Most variants discovered by GWAS are common to low-frequency (MAF > 0.01) with small effect sizes (OR < 1.5). The gray shaded area marks the effect sizes that can be detected with 80% power at each frequency, from an effective sample size of 382,472 (upper edge) to 1 million (lower edge). This pattern reflects natural selection: variants with strong detrimental effects are kept rare by purifying selection, while common variants that have persisted must have weak or neutral effects on fitness. The same inverse relationship between frequency and effect size appears across many complex diseases. Source: Andrews, S. J. et al. (2023). The complex genetic architecture of Alzheimer's disease: novel insights and future directions. *EBioMedicine*, 90:104511 ([DOI](https://doi.org/10.1016/j.ebiom.2023.104511)). License: CC BY-NC-ND 4.0.

---

## Looking Ahead

Counting chromosomes rather than people lies at the heart of population genetics: because humans are diploid, allele frequency divides the count of variant alleles (one per heterozygote, two per homozygote) by twice the number of individuals. Across the genome, frequency categories—from ancient common polymorphisms (MAF > 5%) down to recent rare variants (< 1%) and newly arisen singletons—capture the balance between purifying selection and genetic drift. Strongly deleterious variants, including most loss-of-function mutations in gnomAD and high-impact alleles in *APP*, *PSEN1*, and *PSEN2*, are kept rare whenever their fitness cost exceeds the drift boundary (`s > 1/Ne`), whereas in human populations (`Ne ≈ 10,000–50,000`) mildly deleterious alleles can drift at low frequency and common variants carry small individual effects that combine to drive complex-trait heritability. These frequency patterns guide both clinical variant interpretation and study design, distinguishing rare pathogenic candidates from common benign polymorphisms and shaping statistical power in GWAS versus rare-variant sequencing studies.

One key question remains: why do the same variants have different frequencies in different populations? Exploring **population structure** next shows how human history—migration, isolation, and admixture—created frequency gradients across populations, how genetic ancestry differs from social categories, and how principal component analysis (PCA) prevents ancestry confounding in association studies.

From there, tracing the discovery of **genetic linkage**, **meiotic recombination**, and **haplotypes** examines how physical proximity along chromosomes correlates nearby variants, how recombination reshuffles them, and how haplotypes preserve that history, before turning to **Variant Call Format (VCF)** to see how allele frequencies, genotypes, and annotations are encoded in a standardized data structure that powers population-scale genomics.

