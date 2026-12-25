# Chapter 15. Polygenic Models of Traits

In the last section, we saw how dominant alleles like those causing achondroplasia and Marfan syndrome can dramatically alter height with just one mutated copy. But we also learned that most people's height comes from thousands of additive alleles, each nudging the trait up or down by tiny amounts.

Now let's zoom out and ask: Is height unusual, or do most human traits work this way? And how do scientists actually measure whether a trait is shaped more by additive effects or dominant effects?

To answer these questions, we'll look at a massive study from the **UK Biobank**. The study analyzed over 1,000 different human traits—everything from height and weight to disease risks—in more than 360,000 people. The findings confirm what we suspected: most traits are influenced by many genetic variants acting additively, while dominant effects are surprisingly rare.

---

## Most Traits Are Influenced by Additive Alleles

Let's start with a quick refresher on how additive alleles work. Imagine you have a genetic variant with two versions: allele A and allele B. Since you inherit one copy from each parent, you can have three possible genotypes: AA, AB, or BB.

With **additive alleles**, each B allele adds a consistent small effect. Let's use height as an example:
- If you have **AA**, that's your baseline height—let's say 170 cm.
- If you have **AB** (one copy of B), you might be 170.5 cm—half a centimeter taller.
- If you have **BB** (two copies of B), you'd be 171 cm—a full centimeter taller than AA.

Notice the pattern: each additional B allele adds the same amount (0.5 cm). That's what makes it additive—unlike dominance or **overdominance**, where heterozygotes deviate from a straight line (**Figure 15-1**). It's like stacking blocks—each block adds the same height.

<iframe src="../assets/interactive/ch15-loci-to-bell-curve.html" title="Interactive convergence from discrete Mendelian ratios to a continuous normal bell curve" loading="lazy" style="display:block;width:100%;height:578px;margin:1.5em 0 1em;border:0">

![Binomial genotype distribution evolving from a 1:2:1 single-locus ratio into a smooth polygenic bell curve across 1 to 1,000 additive loci](../assets/interactive/ch15-loci-to-bell-curve.png)

</iframe>

Summing independent additive loci bridges discrete Mendelian segregation and continuous quantitative traits: 1 locus produces three discrete classes (1:2:1), 2 loci produce five classes (1:4:6:4:1), and combining 50 to 1,000 loci yields a smooth bell-shaped distribution.

![Three modes of allelic effects on quantitative traits: additive, dominance, and overdominance](../assets/figures/Palmer2021-bioRxiv-Fig1.jpg)

**Figure 15-1. Three modes of allelic effects on complex traits.** (A) Additive effects, where trait values increase linearly with genotype dosage (0, 1, or 2 copies) so that having two copies produces twice the effect of one copy. (B) Dominance, where heterozygotes (AB) deviate from the additive expectation and one copy produces most or all of the effect. (C) Overdominance, where heterozygotes have more extreme trait values than either homozygote. Each panel shows examples with different frequencies of the two alleles (p and q, where q = 1 − p), and the blue–red bars indicate the relative contributions of additive (blue) versus dominance (red) variance. Source: Palmer, D. S. et al. (2021). Analysis of genetic dominance in the UK Biobank. *bioRxiv* ([DOI](https://doi.org/10.1101/2021.08.15.456387)). License: CC BY-NC-ND 4.0.

Now, here's the key finding. The study examined **361,194 individuals** across **1,060 different traits**—physical measurements like height and BMI, blood biomarkers, disease outcomes, and more. The analysis tested 13.7 million genetic variants to see which traits showed additive versus dominant effects ([Palmer et al. 2023, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC10345642/)).

The result? About **700 of the 1,060 traits** showed detectable additive heritability. In other words, for roughly two-thirds of the traits examined, genetic variation could be explained by additive alleles acting together. This confirms that most human traits are **polygenic traits**—shaped by many small-effect variants rather than one or two big ones.

But what about dominant effects? Remember, **dominant alleles** have a strong impact with just one copy. We've seen this with achondroplasia (*FGFR3*) and Marfan syndrome (*FBN1*), where a single mutated allele overrides the normal one and causes extreme changes.

The study found **183 trait–locus pairs** with detectable dominance effects. Each pair is one genomic locus linked to one trait. One example is *MC1R*, a gene affecting hair color. Most people with red hair carry two copies of red-hair *MC1R* variants, so people with one copy do not fall halfway between the two homozygotes ([Morgan et al. 2018, Nature Communications](https://pmc.ncbi.nlm.nih.gov/articles/PMC6288091/)). But here's the kicker: even though 183 pairs were identified, dominance explained **less than 1% as much variance as additive effects** on average (about 1/120 in this study, and about 1/200, or 0.5%, in earlier estimates). They're there, but they're rare and weak compared to the cumulative power of additive effects (**Figure 15-2**).

![Genome-wide distribution of dominance and additive effects across UK Biobank traits](../assets/figures/Palmer2021-bioRxiv-Fig2.jpg)

**Figure 15-2. Genome-wide distribution of additive and dominance effects across 1,060 UK Biobank traits.** This mirrored Manhattan plot shows genomic loci with significant dominance (top) and additive (bottom) effects across chromosomes 1–22, with colors marking trait categories (cognitive function, physical measures, health biomarkers, and disease outcomes). Additive associations densely populate the lower panel, whereas dominance associations in the upper panel are sparse—only 183 trait–locus pairs detected across all traits examined, including labeled loci such as *MC1R* and *APOE*. Source: Palmer, D. S. et al. (2021). Analysis of genetic dominance in the UK Biobank. *bioRxiv* ([DOI](https://doi.org/10.1101/2021.08.15.456387)). License: CC BY-NC-ND 4.0.

---

## How Scientists Measure Additive and Dominant Effects

The UK Biobank is one of the largest genetic datasets in existence. It includes genetic information and health records for over 500,000 people in the United Kingdom. The study used **361,194 participants** and examined **13.7 million genetic variants** to understand how these variants influence traits.

The approach builds on a method called **linkage disequilibrium score regression (LDSC)**. LDSC is a statistical technique that estimates how much of a trait's variation comes from genetics, without needing to identify every single causal variant. The method was extended to separately measure **additive** and **dominance** components of heritability. This new approach was called **dominance LDSC (d-LDSC)**, and it allowed researchers to tease apart how much extra variation dominance effects add beyond what additive effects already explain.

Let's break down how each type of effect is measured.

### Measuring Additive Effects

Measuring additive effects is pretty straightforward. You look at how the trait changes as you go from AA to AB to BB. If the trait increases in a steady, predictable way, that's additive.

Let's use a concrete example. Suppose we're measuring height:
- **AA genotype**: You have two copies of allele A. Let's call this your baseline—170 cm.
- **AB genotype**: You have one A and one B. If B is a height-increasing allele, you might be 170.5 cm.
- **BB genotype**: You have two copies of B. You'd be 171 cm.

We can encode this numerically as 0, 1, 2—counting the number of B alleles. AA gets 0, AB gets 1, BB gets 2. If the trait value increases proportionally (0 → 1 → 2), the effect is additive.

The study found that for most traits, this additive pattern captures nearly all the measurable genetic influence. The trait value scales smoothly with the number of effect alleles you carry.

### Measuring Dominant Effects

Dominance is trickier to measure. By definition, dominance means that having one copy of a variant (AB) is enough to produce a noticeable effect—you don't need two copies.

Let's think about what complete dominance looks like. Imagine a trait where the B allele is completely dominant over A:
- **AA**: Baseline trait value—let's say 0.
- **AB**: The trait changes—let's say to 1.
- **BB**: The trait stays at 1 (same as AB).

So the pattern is 0–1–1. Having one B is enough; a second B doesn't add anything extra.

But here's the problem: this 0–1–1 pattern overlaps with the additive pattern 0–1–2. When you look at AB, you can't immediately tell whether it's following a dominant pattern or just the halfway point of an additive pattern. The AB genotype could be showing dominance, or it could just be intermediate between AA and BB.

To separate these two possibilities, the study used a trick called **orthogonalized dominance encoding**. This mathematical technique isolates the heterozygote effect so it doesn't overlap with the additive signal.

Here's how it works in practice:
- **Additive encoding**: AA = 0, AB = 1, BB = 2 (the steady increase)
- **Orthogonalized dominance encoding**, when A and B are equally common: AA = 0, AB = 1, BB = 0 (the special heterozygote effect)

Notice the dominance encoding: it's 0–1–0. This captures whether being a heterozygote (AB) gives you something special—something that can't be explained by simply counting alleles. If AB deviates from the linear trend between AA and BB, that's dominance.

<iframe src="../assets/interactive/ch15-genotype-effects.html" title="Interactive comparison of additive, dominant, and overdominant AA, AB, and BB genotype patterns" loading="lazy" style="display:block;width:100%;height:570px;margin:1.5em 0 1em;border:0">

![Genotype bar chart contrasting AA, AB, and BB trait values against the additive expectation midpoint across three inheritance modes](../assets/interactive/ch15-genotype-effects.png)

</iframe>

Comparing AA, AB, and BB directly against the straight line connecting the two homozygotes separates linear allele dosage (0, 1, 2) from dominance (0, 1, 1) and overdominance (0, 1.5, 1), where the heterozygote departs from the additive midpoint.

The key word here is "orthogonalized." In math, orthogonal means "independent" or "perpendicular"—two things that don't overlap. By orthogonalizing the dominance encoding, the analysis ensures that additive and dominance effects are statistically independent. Each one captures its own unique contribution to the trait. When one allele is more common than the other, the simple 0–1–0 code would overlap with the additive code again. The study therefore gave AA and BB different values, calculated from the allele frequency, so that the overlap is zero at any frequency.

<iframe src="../assets/animations/heterozygote-deviation.html" title="What a straight line leaves behind at a dominant variant" loading="lazy" style="display:block;width:100%;height:600px;margin:1.5em 0 1em;border:0">

![What a straight line leaves behind at a dominant variant](../assets/animations/heterozygote-deviation.png)

</iframe>

The animation shows where the 0–1–0 shape comes from. Each figure is one simulated person, sorted by genotype at two variants, one additive (0–1–2) and one dominant (0–1–1), with alleles A and B equally common. The best-fitting straight line is the additive effect, and it rises at both variants. Once that line is subtracted, the three genotypes at the additive variant are level, but at the dominant variant AB still stands above both AA and BB. That leftover is what the dominance encoding measures.

### Explaining "Orthogonalized Dominance" Without Math

Okay, that probably still sounds abstract. Let's try a different analogy.

Imagine you're listening to music through headphones with an equalizer. The equalizer has two controls:
- **Volume slider**: This is like the additive effect. Turn it up, and everything gets louder. The change is smooth and predictable.
- **Bass boost button**: This is like the dominance effect. It adds a special quality—extra bass—that you can't get by just turning up the volume.

If you adjust both controls at once, it's hard to tell how much of the sound change is from volume versus bass boost. So you need to separate them. You set the volume to a baseline level, then test the bass boost independently.

That's what orthogonalization does. It removes the overlap between additive (volume) and dominance (bass boost) so you can measure each one separately.

In genetic terms:
- The **additive effect** measures the steady increase as you go from 0 to 1 to 2 copies of an allele.
- The **dominance effect** measures the special boost you get from being a heterozygote (AB), after accounting for the additive trend.

<iframe src="../assets/interactive/ch15-orthogonalized-dominance.html" title="Interactive orthogonalized dominance decomposition separating additive dosage from heterozygote deviation" loading="lazy" style="display:block;width:100%;height:598px;margin:1.5em 0 1em;border:0">

![Stacked genotype chart showing orthogonal additive (0, 1, 2) and heterozygote dominance (0, 1, 0) vectors combining across AA, AB, and BB](../assets/interactive/ch15-orthogonalized-dominance.png)

</iframe>

Keeping the additive vector (0, 1, 2) statistically orthogonal to the dominance vector (0, 1, 0 when allele frequencies are equal) lets regression estimate the linear dosage slope and the residual heterozygote boost independently without confounding one with the other.

So when the analysis uses orthogonalized dominance encoding, it's asking: "Does being AB give you something extra that can't be explained by just having one B allele?" If yes, that's dominance.

### Measuring Genome-Wide Contributions to Traits

Using **additive LDSC** and **dominance LDSC (d-LDSC)**, the analysis quantified how much of each trait's variation comes from additive versus dominant effects.

Here's what was found:
- The **additive component** explained a detectable proportion of variance in about **700 of the 1,060 traits**. For most traits, additive effects accounted for a substantial chunk of the genetic influence.
- The **dominance component** was detected at **183 trait–locus pairs**, but on average it was **less than 1% of the additive component** (about 1/120 here, and about 1/200, or 0.5%, in earlier estimates).

![Orthogonalized dominance encoding and UK Biobank additive versus dominance variance](../assets/figures/ch15_fig03_orthogonal_dominance.png)

**Figure 15-3. Orthogonalized dominance encoding and additive versus dominance variance across 1,060 UK Biobank traits.** (a) Left: additive encoding (0–1–2) using the chapter height example (AA = 170.0, AB = 170.5, BB = 171.0 cm; +0.5 cm per B allele, navy fit). Center: complete dominance (0–1–1) fitted with an additive regression line under equal allele frequencies (p = q = 0.5, HWE weights 1/4, 1/2, 1/4; fitted values 0.25, 0.75, 1.25, navy dashed). Right: exact residuals after subtracting the additive line (AA = −0.25, AB = +0.25, BB = −0.25, amber), isolating the heterozygote deviation captured by orthogonalized 0–1–0 dominance encoding when alleles are equally common (adjusted by allele frequency otherwise). (b) Empirical UK Biobank d-LDSC summary (361,194 participants, 13.7 million variants, 1,060 traits; Palmer et al. 2023): about 700 traits show detectable additive heritability (top), dominance effects are detected at 183 trait–locus pairs, and dominance variance averages less than 1% of additive genetic variance (~1/120 in Palmer et al. 2023, ~0.5% in earlier estimates; bottom).

In other words, dominance effects are real—they exist—but they're rare and weak compared to additive effects (**Figure 15-3**). For the vast majority of traits, what matters is the cumulative sum of thousands of small additive variants, not a handful of dominant ones.

<iframe src="../assets/animations/sum-across-genome.html" title="Additive and dominance effects added up along the genome" loading="lazy" style="display:block;width:100%;height:582px;margin:1.5em 0 1em;border:0">

![Additive and dominance effects added up along the genome](../assets/animations/sum-across-genome.png)

</iframe>

The animation adds up these effects along chromosomes 1 to 22 for 40 simulated people at 1,000 variants. One variant moves a person only slightly, but the additive effects together carry people far apart. The lower panel adds the dominance deviations of the same people at the same variants, on the same scale, with their variance set to 0.5% of the additive variance. Everyone ends with nearly the same trait value.

One more thing: the additive and dominance components were **orthogonal**—statistically independent. This means they captured genuinely different aspects of genetic architecture. Additive effects tell you how many effect alleles you carry. Dominance effects tell you whether being a heterozygote gives you something special (**Figure 15-4**).

![Single-locus allelic modes across diploid chromosomes and human figures contrasted with genome-wide UK Biobank additive spread versus dominance collapse](../assets/figures/ch15_fig04_additive_vs_dominance_cohorts.png)

**Figure 15-4. Single-locus allelic modes and genome-wide cohort divergence across 361,194 UK Biobank participants.** (a) Three single-locus genotype-to-phenotype modes mapped across diploid chromosome pairs (AA, AB, BB) and human figures. Top (additive, navy): each B allele adds +0.5 cm to stature (AA = 170.0, AB = 170.5, BB = 171.0 cm; linear 0–1–2 stepping shown on a magnified broken-axis crown ruler above equal-height silhouettes). Middle (complete dominance, coral): one mutant copy suffices to produce the full shift (AA = 0, AB = 1, BB = 1; complete dominance 0–1–1; single-copy dominant disorders such as *FGFR3* achondroplasia and *FBN1* Marfan syndrome illustrate strong single-copy dominance, though homozygous *FGFR3* causes a far more severe neonatally fatal phenotype). Bottom (non-additive heterozygote deviation, amber accent): at *MC1R*, most red-haired individuals carry two red-hair variants (BB, coral-red hair), leaving heterozygotes (AB) off the midpoint between homozygotes (Morgan et al. 2018). (b) Per-individual genome-wide accumulation across chromosomes 1–22 in the UK Biobank (361,194 individuals, 13.7 million variants, 1,060 traits; Palmer et al. 2023): summing thousands of small additive effects pulls individuals smoothly apart across ~700 of 1,060 traits including physical measures (height, BMI), blood biomarkers (cholesterol), and disease outcomes (left cohort, navy), whereas summing dominance deviations across 183 detected trait–locus pairs (including *MC1R* and *APOE*) averages less than 1% (~1/120; ~0.5% in earlier estimates) of additive variance and clusters the same cohort tightly together (right cohort, amber).

### Why Additive Effects Dominate

So why do additive alleles explain most genetic variation, while dominant effects are so rare?

There are a few reasons. First, additive effects accumulate. Even if each individual variant has a tiny effect, thousands of them together can explain a lot of variation. It's like compound interest—small amounts add up over time (or in this case, across the genome).

Second, dominant effects require a very specific genetic architecture: the heterozygote has to deviate from the additive expectation. This is less common than simple additive effects, where each allele contributes independently.

Third, evolution plays a role. Strongly dominant variants—especially harmful ones—tend to get weeded out by natural selection. If having one copy of a variant is enough to cause a problem, that variant won't stick around in the population for long. The exceptions are dominant disease alleles that arise frequently by new mutation (like the *FGFR3* mutation causing achondroplasia) or that have late-onset effects (like Huntington's disease), which selection can't remove efficiently (**Figure 15-5**).

![Multi-generation purifying selection against deleterious dominant alleles versus persistence of small-effect additive alleles and two dominant-disease escape routes](../assets/figures/ch15_fig05_selection_sieve_additive_dominance.png)

**Figure 15-5. Purifying selection removes harmful dominant alleles rapidly while sparing small-effect additive variants and two classes of dominant exceptions.** (a) Multi-generation purifying selection across human cohorts (Gen 1 to Gen 3). Because a single copy of a strongly deleterious dominant allele immediately harms fitness (top track, coral), natural selection weeds out carriers rapidly across generations (crosses), keeping such alleles rare. By contrast, individual additive variants exert tiny effects that remain weakly exposed to selection (bottom track, navy and cyan), allowing them to persist across generations and accumulate genome-wide into continuous variation in height, BMI, cholesterol, and diabetes risk. (b) Two biological escape routes that allow dominant disease alleles to persist despite purifying selection. Top (coral): high-rate recurring *de novo* mutations arise freshly in the germline of unaffected parents each generation (for example, *FGFR3* in achondroplasia). Bottom (teal to coral): late-onset dominant disorders such as Huntington's disease often manifest after the allele has already been transmitted to offspring, shielding it from efficient selection.

What we're left with is a genome full of small-effect additive variants. These variants shape the continuous variation we see in traits like height, BMI, and disease risk. Dominant effects exist—183 trait–locus pairs were found—but they're the exception, not the rule.

This UK Biobank analysis across 361,194 participants and 1,060 traits confirms that **polygenic additive architecture is the norm across human biology**. By using orthogonalized dominance encoding (0–1–0 under equal allele frequencies, adjusted by allele frequency otherwise) within dominance LDSC (d-LDSC) to remove statistical overlap with additive dosage, researchers showed that roughly 700 traits carry detectable additive heritability, whereas dominance signals appear at only 183 trait–locus pairs—including classic loci such as *MC1R* for hair color and *APOE* for lipid and disease traits—and average less than 1% (~1/120) of additive genetic variance. Because natural selection efficiently weeds out strongly deleterious dominant alleles, complex traits such as height, diabetes risk, and cholesterol levels reflect the cumulative pull of thousands of small additive variants accumulating across the genome. Once we know that thousands of additive alleles shape these traits, the next question—taken up in Chapter 16—is how to measure what share of trait variation in a population comes from those genetic differences versus the environment.
