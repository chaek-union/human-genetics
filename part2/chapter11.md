# Chapter 11. Haploinsufficiency

Here is a fundamental question: if we have two copies of each gene—one from Mom, one from Dad—why do we need both? For many genes, the answer is we don't. One working copy makes plenty of protein to keep things running smoothly. But some genes are pickier. They are called **haploinsufficient** genes, and they need both copies churning out protein to maintain normal function. Break one copy with a **protein-truncating variant (PTV)**, and you don't make enough protein—leading to problems like developmental disorders or cancer.

Not all genes are this sensitive, though. Some can lose one or even both copies without causing any noticeable harm. They are **loss-of-function tolerant**, acting like backup systems in our genome. How do scientists figure out which genes fall into which category? They use tools called **probability of loss-of-function intolerance (pLI)** and **loss-of-function observed/expected upper bound fraction (LOEUF)** that count how many PTVs show up in large populations compared to how many we would expect by chance. If a gene has far fewer PTVs than expected, that is a sign that evolution has been weeding them out—a process called **purifying selection**—because they reduce **fitness** (the ability to survive and reproduce).

This chapter explains haploinsufficiency, why some genes tolerate loss better than others, and how we measure these differences using population-scale data.

---

## Haploinsufficient Genes vs Haplosufficient Genes

Let's start with definitions. **Haploinsufficiency** happens when one copy of a gene gets knocked out (usually by a PTV), and the remaining copy can't produce enough protein to maintain normal function. The result? Disease or abnormal traits.

Think of it like baking a cake that requires two cups of sugar. If you only have one cup, you might still get something cake-like, but it won't taste right and the texture will be off. Haploinsufficient genes are like that recipe—they really need both copies to work.

In contrast, **haplosufficiency** describes genes that function normally with a single intact copy—so-called **haplosufficient** genes. It is like a recipe that works perfectly well with one cup of sugar because it is more forgiving. Some genes go even further—they are **loss-of-function (LoF) tolerant**, meaning you can completely inactivate one or both copies without causing health problems. These genes often have backup copies elsewhere in the genome, or they are simply not critical for survival and reproduction.

<iframe src="../assets/animations/gene-dosage.html" title="One working copy is too little for a neuron but enough for an airway cell" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![One working copy is too little for a neuron but enough for an airway cell](../assets/animations/gene-dosage.png)

</iframe>

The animation compares one gene of each kind. *SCN2A* encodes a sodium channel in neurons, and *CFTR* encodes a chloride channel in the cells that line the airway. In both cells, each gene copy supplies half of the channels, so a PTV in one copy leaves half. The neuron needs more than that, and the airway cell does not. This is why one broken copy of *SCN2A* causes disease, while people with one broken copy of *CFTR* are healthy carriers. The dashed lines show the idea, not measured thresholds.

Haploinsufficient genes are exquisitely sensitive to **gene dosage**—the amount of protein being produced. Cut that in half, and things go wrong. But here is the interesting part: even though PTVs are serious mutations that destroy gene function, healthy people walk around carrying about 100 PTVs each. Analysis of 185 genomes found that most of these PTVs sit in LoF-tolerant genes that don't affect health ([MacArthur et al. 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/)). So the mere presence of a PTV doesn't mean disaster—it depends entirely on which gene got hit.

Comparing PTV frequencies across different filtering criteria in healthy adults shows that high-confidence PTVs (after filtering out sequencing errors and other artifacts) are much rarer than the unfiltered set ([MacArthur et al. 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/), Figure 1). This is partly because many apparent PTVs are technical artifacts, and partly because real PTVs often occur in LoF-tolerant genes that do not strongly affect health. The genes that really matter—the haploinsufficient ones—rarely carry PTVs in healthy people.

---

## Natural Selection and Purifying Selection

Why are PTVs in haploinsufficient genes so rare? The answer is **natural selection**—the process that favors traits improving **fitness** (survival and reproduction) while weeding out harmful traits over generations.

Think of it as a very slow-motion race. If you have a mutation that helps you survive and have children—say, better disease resistance—that mutation spreads through the population. If you have a mutation that reduces your chances—say, a PTV in a gene critical for brain development—you might not survive to reproduce, and that mutation dies with you. This is how evolution shapes which variants stick around.

**Purifying selection** is a specific type of natural selection focused on removing harmful mutations. It is the genome's quality control system. PTVs in haploinsufficient genes are harmful because they cause diseases, reduce survival, or impair reproduction. Purifying selection actively removes these variants from the population, which is why they are rare when we look at large datasets of healthy people.

On the flip side, PTVs in LoF-tolerant genes are more common because they don't harm fitness. Take olfactory receptor genes—we have hundreds of them for detecting smells. Losing one doesn't matter much, so PTVs in these genes are relatively frequent. No selective pressure, no removal.

<iframe src="../assets/animations/purifying-selection.html" title="The same new PTVs are passed on in CFTR and lost in SCN2A" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![The same new PTVs are passed on in CFTR and lost in SCN2A](../assets/animations/purifying-selection.png)

</iframe>

The animation follows 16 people per generation for seven generations. The same 12 PTVs arise in both genes, so mutation is identical on the two sides. The only difference is that carriers of an *SCN2A* PTV rarely have children. Five PTVs also disappear from *CFTR*, but only by chance: each child inherits a parent's variant half of the time. The data are simulated, and the numbers are much smaller than in a real population.

This interplay between mutation (which constantly generates new PTVs) and purifying selection (which removes harmful ones) is key to understanding why some genes appear "intolerant" to loss-of-function mutations while others tolerate them.

---

## Measuring Haploinsufficiency with pLI and LOEUF

So how do scientists actually identify haploinsufficient genes? The trick is to look at large populations and ask: "How many PTVs does this gene have compared to how many it *should* have?" If a gene has far fewer PTVs than expected, purifying selection has probably been removing them because they are harmful. That gene is likely haploinsufficient.

Two massive datasets—the **Exome Aggregation Consortium (ExAC)** and the **Genome Aggregation Database (gnomAD)**—developed the **pLI** and **LOEUF** scoring systems to quantify this intolerance. Let's walk through each.

### The ExAC Study and pLI

Whole-exome sequencing data from 60,706 adults were analyzed to identify patterns of loss-of-function intolerance ([Lek et al. 2016, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). Crucially, these were adults without severe developmental disorders—essentially a healthy population baseline. The exome covers the protein-coding parts of the genome, where most disease-causing mutations hide.

#### What Is pLI?

pLI stands for **probability of loss-of-function intolerance**. It is a score from 0 to 1 that tells you how sensitive a gene is to PTVs. A pLI ≥ 0.9 means the gene is highly intolerant—it has far fewer PTVs than expected, suggesting it is haploinsufficient and critical for normal function. A pLI near 0 means the gene tolerates PTVs well, like LoF-tolerant genes.

#### How Is pLI Calculated?

The calculation starts with an expectation. Based on a gene's length and the background mutation rate, statisticians can predict roughly how many PTVs that gene *should* accumulate in a population of 60,706 people. This expected number accounts for the fact that bigger genes naturally acquire more mutations.

Then they compare this to the *observed* number of PTVs actually found in the ExAC data. If the observed number is dramatically lower than expected—say, near zero—that is strong evidence that purifying selection has been removing PTVs because they reduce fitness. The study identified 3,230 genes with pLI ≥ 0.9, indicating they are highly intolerant to loss of function. These genes tend to be involved in core cell machinery like the spliceosome, the ribosome, and the proteasome.

For example, *SCN2A*—a sodium channel gene critical for brain development—has a pLI of 1.0, the maximum score. In the 60,706 people of ExAC, about 60 PTVs are expected in this gene, but only 2 were observed. The later gnomAD v4.1 release, with 730,947 exomes, shows the same pattern for **predicted loss-of-function (pLoF)** variants: 165.8 expected and only 18 observed (**Figure 11-1**). This dramatic depletion (o/e = 0.11 in gnomAD v4.1) reflects strong purifying selection removing harmful PTVs because they cause epilepsy and neurodevelopmental disorders.

![Constraint metrics table for SCN2A in gnomAD v4.1 showing expected and observed variant counts](../assets/figures/gnomad-SCN2A.png)

**Figure 11-1. Mutational constraint metrics for *SCN2A* in gnomAD v4.1.** The table compares expected and observed variant counts across functional categories. For predicted loss-of-function (pLoF) variants, *SCN2A* expects 165.8 variants but only 18 are observed, yielding an observed/expected (o/e) ratio of 0.11 and a pLI score of 1.0. This extreme constraint indicates that PTVs in *SCN2A* are strongly selected against because they cause disease. The missense Z-score of 8.73 also shows substantial depletion of missense variants, reflecting the gene's overall intolerance to functional disruption. Source: gnomAD Browser, [*SCN2A* constraint metrics](https://gnomad.broadinstitute.org/gene/ENSG00000136531?dataset=gnomad_r4). License: Used with attribution.

Across the full ExAC gene set, missense and PTV constraint scores separate known severe haploinsufficient genes from recessive disease and olfactory receptor genes and correlate with broad tissue expression and regulatory variation (**Figure 11-2**).

![Gene-level missense and PTV constraint distributions and biological correlates in ExAC](../assets/figures/Lek2016-Nature-Figure3.png)

**Figure 11-2. Gene-level intolerance to missense variants and PTVs in ExAC.** (a) Constraint Z-scores: synonymous variants center on zero, while missense variants and PTVs shift rightward because fewer are observed than expected. (b) Share of genes with high pLI (≥0.9) across gene groups: known haploinsufficient genes, especially those causing severe disease, have the highest share, whereas recessive disease genes and olfactory receptor genes have few. (c–e) Highly constrained genes tend to be expressed in more tissues, are less likely to harbor a known expression quantitative trait locus (eQTL), and are more likely to lie near GWAS signals. (f) Mutability-adjusted proportion of singletons (MAPS), broken down by constraint score. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). License: CC BY 4.0.

#### Why Focus on Adults Without Developmental Delays?

This is a smart design choice. Haploinsufficient genes often cause developmental disorders when disrupted. By studying adults who *haven't* been diagnosed with these conditions, the study ensured they were looking at a population where harmful PTVs are rare because affected individuals either didn't survive or didn't reproduce. It is like inspecting a library's intact books to figure out which ones are essential—you won't find torn-up copies of the critical ones because those were removed from circulation. Across the 60,706 ExAC participants, protein-truncating and frameshift variants are sharply depleted and skewed toward singletons compared with synonymous variants (**Figure 11-3**).

![Population diversity, allele-frequency spectrum, and functional depletion of coding variants in ExAC](../assets/figures/Lek2016-Nature-Figure1.png)

**Figure 11-3. Patterns of protein-coding genetic variation in ExAC.** (a) ExAC is larger and more diverse than earlier exome datasets. (b) Individuals group by ancestry when compared across variants. (c) Most variants are extremely rare: 99% occur below 1% frequency, and 54% appear only once (singleton variants). (d) Share of all possible coding variants actually observed, which is lower for missense and nonsense variants than for synonymous variants because purifying selection removes harmful changes. (e, f) Small insertions and deletions in coding exons: frameshift variants are rarer and more often singletons than in-frame changes, reflecting purifying selection against harmful PTVs. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). License: CC BY 4.0.

### The gnomAD Study and LOEUF

In 2020, the **Genome Aggregation Database (gnomAD)** expanded on ExAC's work by analyzing 141,456 individuals—more than double the sample size ([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). This dataset included both whole-exome and whole-genome sequences, providing even more comprehensive coverage. Like ExAC, it focused on adults without severe developmental disorders.

gnomAD introduced a refined metric called **LOEUF** that improves on pLI in important ways.

#### What Is LOEUF?

LOEUF stands for **loss-of-function observed/expected upper bound fraction**. Instead of a binary "intolerant or not" classification, LOEUF provides a continuous score that ranks genes on a sliding scale of PTV sensitivity. A **low LOEUF score** (typically <0.35) indicates a gene with very few PTVs—likely haploinsufficient and critical for fitness. A high LOEUF score means the gene tolerates PTVs well.

#### How Is LOEUF Calculated?

The calculation follows a similar logic to pLI: compare observed PTVs to expected PTVs based on gene size and mutation rate. But gnomAD adds sophistication through the **LOFTEE** (Loss-of-Function Transcript Effect Estimator) tool, which filters out false-positive PTVs—variants that look like protein-truncating variants but are not, such as sequencing errors or variants in alternative transcripts that do not actually truncate the protein.

After identifying 443,769 high-confidence PTVs across the dataset, the observed-to-expected ratio for each gene was calculated, adjusted for statistical uncertainty (hence "upper bound fraction"). Genes with low LOEUF scores are depleted for PTVs far beyond what chance alone would explain. These tend to be genes critical for DNA repair, cell division, metabolism, and development—functions where losing one copy has serious consequences.

#### Why Continuous Scoring?

pLI is essentially a yes/no test: a gene either meets the threshold for intolerance (pLI ≥ 0.9) or it doesn't. LOEUF is more like a dimmer switch—it shows *how* intolerant a gene is on a spectrum. This granularity helps identify genes with moderate intolerance that pLI might miss, and it is particularly useful for genes involved in less severe disorders or for prioritizing variants in clinical diagnosis (**Figure 11-4**).

<iframe src="../assets/animations/observed-expected.html" title="From expected and observed PTVs to LOEUF and pLI" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![From expected and observed PTVs to LOEUF and pLI](../assets/animations/observed-expected.png)

</iframe>

The animation counts PTVs in three genes drawn to the same scale, using expected and observed numbers from gnomAD v4.1. *SCN2A* has the same values as in **Figure 11-1**. *ELN*, which encodes elastin, shows what a continuous score adds. Its pLI is 0.00, the same as for *CFTR*, but its LOEUF of 0.70 shows that a large share of the expected PTVs is missing. The placement of the variants along each gene is partly simulated.

![Derivation and comparison of pLI and LOEUF mutational constraint metrics across SCN2A, ELN, and CFTR](../assets/figures/ch11_fig04_constraint_pli_loeuf.png)

**Figure 11-4. How population PTV counts yield pLI and LOEUF constraint scores.** (a) Workflow linking sequence-based expected PTV counts and observed PTVs in healthy adult cohorts (ExAC, n = 60,706; gnomAD, n = 141,456 with LOFTEE filtering yielding 443,769 high-confidence PTVs) to the observed/expected (o/e) ratio, pLI (probability 0–1; ≥0.9 indicates intolerance, 3,230 genes in ExAC), and continuous LOEUF (90% upper bound of o/e; typically <0.35 for strongly constrained genes). (b) Exact gnomAD v4.1 metrics from this chapter. Top: *SCN2A* shows two-sided 90% confidence intervals across synonymous (753/809.1, o/e 0.93 [0.88–0.99], gray), missense (1,179/2,333.3, o/e 0.51 [0.48–0.53], Z = 8.73, navy), and pLoF variants (18/165.8, o/e 0.11 [0.07–0.16], coral). Bottom: gene-level pLoF comparison plots each exact o/e point (circle) linked rightward to its LOEUF upper bound (diamond): *SCN2A* (LOEUF 0.16, pLI 1.00), *ELN* (60/106.8, o/e 0.56, LOEUF 0.70, pLI 0.00), and *CFTR* (116/117.5, o/e 0.99, LOEUF 1.15, pLI 0.00). Dashed lines mark the typical LOEUF <0.35 cutoff (pLoF block only) and neutral o/e = 1.0.

Independent biological evidence—including human haploinsufficient disease genes, structural deletions, mouse heterozygous knockout lethality, and cellular essentiality screens—closely tracks LOEUF deciles (**Figure 11-5**).

![Correlation of LOEUF deciles with haploinsufficiency, deletion depletion, mouse lethality, and cellular essentiality](../assets/figures/Karczewski2020-Nature-Figure3.png)

**Figure 11-5. Biological validation of LOEUF deciles across disease, deletions, mouse knockouts, and cellular essentiality.** (a) Distribution of known haploinsufficient, autosomal recessive, and olfactory receptor genes across LOEUF deciles. (b) Observed-to-expected ratio of rare structural deletions across LOEUF deciles. (c) Percentage of mouse heterozygous lethal knockout genes by LOEUF decile, strongly enriched in the lowest deciles. (d) Enrichment of cell-essential genes in low-LOEUF deciles and cell-non-essential genes in high-LOEUF deciles, confirming that LOEUF reflects biological importance and evolutionary fitness. Source: Karczewski, K. J. et al. (2020). The mutational constraint spectrum quantified from variation in 141,456 humans. *Nature* ([DOI](https://doi.org/10.1038/s41586-020-2308-7)). License: CC BY 4.0.

---

## Constraint at Biobank Scale and Across the Proteome

ExAC (60,706 exomes) and gnomAD v2 (141,456 individuals) established population depletion as a quantitative lens on haploinsufficiency, yet both cohorts left two stubborn gaps: short genes had too few expected PTV sites for narrow confidence intervals, and dominant diseases caused by missense gain-of-function or dominant-negative variants often escaped PTV-only metrics. Recent biobank-scale sequencing and proteome-wide machine learning have begun closing both gaps.

### gnomAD v4, LOFTEE-2, and LOEUF-MIS

Jointly calling **730,947 unrelated exomes** on GRCh38 in **gnomAD v4** expanded reference exome scale more than fivefold over gnomAD v2, producing a near-complete catalog of coding variants above 0.01% allele frequency across five major ancestry groups ([Guez et al. 2026, medRxiv](https://doi.org/10.64898/2026.03.23.26349081)). Importantly, statistical power to resolve constrained genes with LOEUF has not reached a ceiling—power continues to rise with cohort size and is projected to keep improving through 10 million sequenced individuals. At this scale, filtering out benign annotation artifacts becomes even more critical, motivating **LOFTEE-2**, which calibrates predicted loss-of-function filtering using a neutral-probability estimate (`p_neutral`).

To overcome the blind spots of PTV-only scoring, Guez et al. (2026) introduced **LOEUF-MIS**, a combined constraint metric that integrates pLoF variants with the top 1% most deleterious missense variants in each gene, alongside Bayesian discovery scores (OMELET and DisPo). By pooling truncating changes with the most damaging amino acid substitutions, LOEUF-MIS sharpens constraint estimates for short genes that harbor few possible stop codons and captures dominant disease genes acting through gain-of-function or dominant-negative mechanisms rather than simple haploinsufficiency.

### Proteome-Wide Missense Constraint with popEVE

Constraint metrics tell us how intolerant an entire gene is, yet clinical geneticists still must judge whether a specific missense substitution in a patient is benign or pathogenic—and compare candidate missense variants located in completely different genes. Most earlier missense predictors scored amino acid changes relative to a single protein's evolutionary alignment, leaving scores poorly calibrated across different genes. **popEVE** addresses this limitation by combining deep evolutionary fitness models (EVE and ESM-1v) with human population variation inside a Gaussian process, placing missense severity on a single scale directly comparable across the entire human proteome ([Orenbuch et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02400-1)). Across clinical cohorts, popEVE cleanly separates severe childhood-onset disorders from adult-onset conditions (p < 0.001), nominates 123 novel developmental-disorder candidate genes, and ranks the causal *de novo* missense variant first in 98% of 513 severe-variant patients using proband-only whole-exome sequencing without requiring parental DNA.

Dosage sensitivity thus varies sharply across the genome: haploinsufficient genes—frequently encoding transcription factors, chromatin modifiers, ion channels, or structural proteins—require both intact copies, so purifying selection removes their PTVs from healthy adult cohorts and leaves a deep depletion signal captured by pLI, LOEUF, LOEUF-MIS, and proteome-wide models like popEVE. By contrast, haplosufficient and LoF-tolerant genes absorb the roughly 100 PTVs carried by every healthy adult without causing dominant disease—and in some cases natural knockouts are actively beneficial, as illustrated by *PCSK9* PTVs that lower blood cholesterol and guided the development of PCSK9 inhibitor therapies. Yet tolerating one broken copy does not mean a gene can safely lose both; Chapter 12 turns to what happens when both alleles are disrupted in recessive human disorders (**Figure 11-6**).

![Cellular heterozygous 50 percent dosage thresholds, generational purifying selection sieve, and multi-scale biological validation across cells, mice, and humans](../assets/figures/ch11_fig06_dosage_thresholds_organism_validation.png)

**Figure 11-6. Cellular dosage thresholds, purifying selection across generations, and multi-scale biological validation of haploinsufficiency.** (a) Divergent cellular outcomes of heterozygous loss of one gene copy (50% functional allele output; dial gauges depict conceptual dosage relative to cellular demand rather than measured absolute thresholds). Left (coral): *SCN2A* in cortical neurons (gnomAD v4.1 pLI = 1.00, LOEUF = 0.16) falls below required sodium-channel dosage, causing epilepsy and neurodevelopmental disorders. Center (teal): *CFTR* in airway epithelial cells (pLI = 0.00, LOEUF = 1.15) stays above its functional threshold, leaving heterozygous carriers healthy. Right (navy): natural *PCSK9* PTVs are actively beneficial, lowering blood cholesterol and guiding PCSK9 inhibitor therapies. (b) Equal mutational input of new PTVs enters constrained and tolerant genes each generation, but purifying selection removes *SCN2A* PTVs before reproduction—creating sharp depletion in healthy adult cohorts (ExAC n = 60,706: 2 observed vs ~60 expected; gnomAD v2 n = 141,456; gnomAD v4 n = 730,947: 18/165.8)—whereas haplosufficient *CFTR* (116/117.5 in gnomAD v4) and LoF-tolerant genes (such as olfactory receptors, contributing to the ~100 PTVs carried by each healthy adult; MacArthur et al. 2012, 185 genomes) persist across generations. (c) Multi-scale biological convergence of strongly constrained genes (low LOEUF < 0.35 in Karczewski et al. 2020; alongside ExAC's 3,230 high-pLI ≥ 0.9 genes enriched in spliceosome, ribosome, and proteasome core machinery in Lek et al. 2016) across cultured human cell essentiality screens, mouse heterozygous lethal knockouts, and human severe haploinsufficient disease with depletion of rare structural deletions.
