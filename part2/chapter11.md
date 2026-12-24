# Chapter 11. Haploinsufficiency

Here's a fundamental question: if we have two copies of each gene—one from Mom, one from Dad—why do we need both? For many genes, the answer is we don't. One working copy makes plenty of protein to keep things running smoothly. But some genes are pickier. They're called **haploinsufficient** genes, and they need both copies churning out protein to maintain normal function. Break one copy with a **protein-truncating variant (PTV)**, and you don't make enough protein—leading to problems like developmental disorders or cancer.

Not all genes are this sensitive, though. Some can lose one or even both copies without causing any noticeable harm. They're **loss-of-function tolerant**, acting like backup systems in our genome. How do scientists figure out which genes fall into which category? They use tools called **pLI** and **LOEUF** that essentially count how many PTVs show up in large populations compared to how many we'd expect by chance. If a gene has way fewer PTVs than expected, that's a sign that evolution has been weeding them out—a process called **purifying selection**—because they reduce **fitness** (the ability to survive and have kids).

This section explains haploinsufficiency, why some genes tolerate loss better than others, and how we measure these differences using population-scale data.

---

## Haploinsufficient Genes vs. Haplosufficient Genes

Let's start with definitions. **Haploinsufficiency** happens when one copy of a gene gets knocked out (usually by a PTV), and the remaining copy can't produce enough protein to maintain normal function. The result? Disease or abnormal traits.

Think of it like baking a cake that requires two cups of sugar. If you only have one cup, you might still get something cake-like, but it won't taste right and the texture will be off. Haploinsufficient genes are like that recipe—they really need both copies to work.

In contrast, **haplosufficient** genes are fine with one functional copy. It's like a recipe that works perfectly well with one cup of sugar because it's more forgiving. Some genes go even further—they're **loss-of-function (LoF) tolerant**, meaning you can completely inactivate one or both copies without causing health problems. These genes often have backup copies elsewhere in the genome, or they're simply not critical for survival and reproduction.

<iframe src="../assets/animations/gene-dosage.html" title="One working copy is too little for a neuron but enough for an airway cell" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![One working copy is too little for a neuron but enough for an airway cell](../assets/animations/gene-dosage.png)

</iframe>

The animation compares one gene of each kind. *SCN2A* encodes a sodium channel in neurons, and *CFTR* encodes a chloride channel in the cells that line the airway. In both cells, each gene copy supplies half of the channels, so a PTV in one copy leaves half. The neuron needs more than that, and the airway cell does not. This is why one broken copy of *SCN2A* causes disease, while people with one broken copy of *CFTR* are healthy carriers. The dashed lines show the idea, not measured thresholds.

Haploinsufficient genes are exquisitely sensitive to **gene dosage**—the amount of protein being produced. Cut that in half, and things go wrong. But here's the interesting part: even though PTVs are serious mutations that destroy gene function, healthy people walk around carrying about 100 PTVs each. Analysis of 185 genomes found that most of these PTVs sit in LoF-tolerant genes that don't affect health ([MacArthur et al 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/)). So the mere presence of a PTV doesn't mean disaster—it depends entirely on which gene got hit.

**See Figure 1 from MacArthur et al 2012** for a comparison of PTV frequencies across different filtering criteria in healthy adults. The data shows how high-confidence PTVs (after filtering out sequencing errors and other artifacts) are much rarer than the unfiltered set. This is partly because many apparent PTVs are actually mistakes, but also because real PTVs often occur in LoF-tolerant genes that don't matter much for health. The genes that really matter—the haploinsufficient ones—rarely carry PTVs in healthy people.

---

## Natural Selection and Purifying Selection

Why are PTVs in haploinsufficient genes so rare? The answer is **natural selection**—the process that favors traits improving **fitness** (survival and reproduction) while weeding out harmful traits over generations.

Think of it as a very slow-motion race. If you have a mutation that helps you survive and have kids—say, better disease resistance—that mutation spreads through the population. If you have a mutation that reduces your chances—say, a PTV in a gene critical for brain development—you might not survive to reproduce, and that mutation dies with you. This is how evolution shapes which variants stick around.

**Purifying selection** is a specific type of natural selection focused on removing harmful mutations. It's the genome's quality control system. PTVs in haploinsufficient genes are harmful because they cause diseases, reduce survival, or impair reproduction. Purifying selection actively removes these variants from the population, which is why they're rare when we look at large datasets of healthy people.

On the flip side, PTVs in LoF-tolerant genes are more common because they don't harm fitness. Take olfactory receptor genes—we have hundreds of them for detecting smells. Losing one doesn't matter much, so PTVs in these genes are relatively frequent. No selective pressure, no removal.

<iframe src="../assets/animations/purifying-selection.html" title="The same new PTVs are passed on in CFTR and lost in SCN2A" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![The same new PTVs are passed on in CFTR and lost in SCN2A](../assets/animations/purifying-selection.png)

</iframe>

The animation follows 16 people per generation for seven generations. The same 12 PTVs arise in both genes, so mutation is identical on the two sides. The only difference is that carriers of an *SCN2A* PTV rarely have children. Five PTVs also disappear from *CFTR*, but only by chance: each child inherits a parent's variant half of the time. The data are simulated, and the numbers are much smaller than in a real population.

This interplay between mutation (which constantly generates new PTVs) and purifying selection (which removes harmful ones) is key to understanding why some genes appear "intolerant" to loss-of-function mutations while others don't care.

---

## Measuring Haploinsufficiency with pLI and LOEUF

So how do scientists actually identify haploinsufficient genes? The trick is to look at large populations and ask: "How many PTVs does this gene have compared to how many it *should* have?" If a gene has far fewer PTVs than expected, purifying selection has probably been removing them because they're harmful. That gene is likely haploinsufficient.

Two massive datasets—the **Exome Aggregation Consortium (ExAC)** and the **Genome Aggregation Database (gnomAD)**—developed scoring systems called **pLI** and **LOEUF** to quantify this intolerance. Let's walk through each.

### The ExAC Study and pLI

Exome sequences from 60,706 adults were analyzed to identify patterns of loss-of-function intolerance ([Lek et al 2016, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). Crucially, these were adults without severe developmental disorders—essentially a healthy population baseline. The exome covers the protein-coding parts of the genome, where most disease-causing mutations hide.

#### What is pLI? 

pLI stands for **probability of being loss-of-function intolerant**. It's a score from 0 to 1 that tells you how sensitive a gene is to PTVs. A pLI ≥ 0.9 means the gene is highly intolerant—it has way fewer PTVs than expected, suggesting it's haploinsufficient and critical for normal function. A pLI near 0 means the gene tolerates PTVs just fine, like LoF-tolerant genes.

#### How is pLI Calculated? 

The calculation starts with an expectation. Based on a gene's length and the background mutation rate, statisticians can predict roughly how many PTVs that gene *should* accumulate in a population of 60,706 people. This expected number accounts for the fact that bigger genes naturally acquire more mutations.

Then they compare this to the *observed* number of PTVs actually found in the ExAC data. If the observed number is dramatically lower than expected—say, near zero—that's strong evidence that purifying selection has been removing PTVs because they reduce fitness. The study identified 3,230 genes with pLI ≥ 0.9, indicating they're highly intolerant to loss of function. These genes tend to be involved in core cell machinery like the spliceosome, the ribosome, and the proteasome.

For example, *SCN2A*—a sodium channel gene critical for brain development—has a pLI of 1.0, the maximum score. In the 60,706 people of ExAC, about 60 PTVs are expected in this gene, but only 2 were observed. The later gnomAD v4.1 release, with 730,947 exomes, shows the same pattern: 165.8 expected and only 18 observed. This dramatic depletion (o/e = 0.11 in gnomAD v4.1) reflects strong purifying selection removing harmful PTVs because they cause epilepsy and neurodevelopmental disorders.

![gnomAD constraint metrics for SCN2A](../assets/figures/gnomad-SCN2A.png)

**Figure: Constraint metrics for the SCN2A gene from gnomAD v4.1**. *The table shows expected versus observed variant counts across different categories. For protein-truncating variants (pLoF), SCN2A expects 165.8 variants but only 18 are observed, yielding an observed/expected (o/e) ratio of 0.11 and a pLI score of 1.0. This extreme constraint indicates that PTVs in SCN2A are strongly selected against because they cause disease. The missense Z-score of 8.73 also shows significant depletion of missense variants, reflecting the gene's overall intolerance to functional disruption. Source: gnomAD Browser. https://gnomad.broadinstitute.org/gene/ENSG00000136531?dataset=gnomad_r4.*

![Lek et al. 2016, Nature - Figure 3](../assets/figures/Lek2016-Nature-Figure3.png)

**Figure: Which genes are intolerant to missense variants and PTVs in ExAC**. *(a) Constraint Z scores. Synonymous variants center on zero, while missense variants and PTVs shift to the right because fewer are seen than expected. (b) The share of genes with a high pLI score (≥0.9) in different gene groups. Known haploinsufficient genes, especially those that cause severe disease, have the highest share, while recessive disease genes and olfactory receptor genes have few. This supports pLI as a tool for identifying genes where one broken copy causes problems. (c–e) The most constrained genes tend to be expressed in more tissues, are less likely to have a known eQTL, and are more likely to lie near GWAS signals. (f) A measure of how rare variants are (MAPS), broken down by constraint score. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. Nature. https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/. License: CC-BY 4.0.*


#### Why Focus on Adults Without Developmental Delays? 

This is a smart design choice. Haploinsufficient genes often cause developmental disorders when disrupted. By studying adults who *haven't* been diagnosed with these conditions, the study ensured they were looking at a population where harmful PTVs are rare because affected individuals either didn't survive or didn't reproduce. It's like inspecting a library's intact books to figure out which ones are essential—you won't find torn-up copies of the critical ones because those were removed from circulation.

![Lek et al. 2016, Nature - Figure 1](../assets/figures/Lek2016-Nature-Figure1.png)

**Figure: Patterns of genetic variation in ExAC**. *(a) ExAC is larger and more diverse than earlier exome datasets. (b) People group by population when compared across all their variants. (c) Most variants are extremely rare: 99% have a frequency below 1%, and 54% appear only once (singleton variants). (d) The share of all possible variants that was actually seen. It is lower for missense and nonsense variants than for synonymous ones, because selection removes harmful variants. (e, f) Small insertions and deletions in coding exons. Frameshifts are rarer than in-frame changes and more often singletons, which again reflects purifying selection: harmful PTVs don't stick around long enough to become common. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. Nature. https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/. License: CC-BY 4.0.*

### The gnomAD Study and LOEUF

In 2020, the **Genome Aggregation Database (gnomAD)** expanded on ExAC's work by analyzing 141,456 individuals—more than double the sample size ([Karczewski et al 2020, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC7334197/)). This dataset included both exome and whole-genome sequences, providing even more comprehensive coverage. Like ExAC, it focused on adults without severe developmental disorders.

gnomAD introduced a refined metric called **LOEUF** that improves on pLI in important ways.

#### What is LOEUF? 

LOEUF stands for **Loss-of-Function Observed/Expected Upper-bound Fraction**. Instead of a binary "intolerant or not" classification, LOEUF provides a continuous score that ranks genes on a sliding scale of PTV sensitivity. A **low LOEUF score** (typically <0.35) indicates a gene with very few PTVs—likely haploinsufficient and critical for fitness. A high LOEUF score means the gene tolerates PTVs well.

#### How is LOEUF Calculated? 

The calculation follows a similar logic to pLI: compare observed PTVs to expected PTVs based on gene size and mutation rate. But gnomAD adds sophistication through the **LOFTEE** (Loss-of-Function Transcript Effect Estimator) tool, which filters out false-positive PTVs—things that look like protein-truncating variants but aren't really, like sequencing errors or variants that occur in alternative transcripts where they don't actually truncate the protein.

After identifying 443,769 high-confidence PTVs across the dataset, the observed-to-expected ratio for each gene was calculated, adjusted for statistical uncertainty (hence "upper-bound fraction"). Genes with low LOEUF scores are depleted for PTVs far beyond what chance alone would explain. These tend to be genes critical for DNA repair, cell division, metabolism, and development—functions where losing one copy has serious consequences.

#### Why Continuous Scoring? 

pLI is essentially a yes/no test: a gene either meets the threshold for intolerance (pLI ≥ 0.9) or it doesn't. LOEUF is more like a dimmer switch—it shows *how* intolerant a gene is on a spectrum. This granularity helps identify genes with moderate intolerance that pLI might miss, and it's particularly useful for genes involved in less severe disorders or for prioritizing variants in clinical diagnosis.

<iframe src="../assets/animations/observed-expected.html" title="From expected and observed PTVs to LOEUF and pLI" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![From expected and observed PTVs to LOEUF and pLI](../assets/animations/observed-expected.png)

</iframe>

The animation counts PTVs in three genes drawn to the same scale, using expected and observed numbers from gnomAD v4.1. *SCN2A* has the same values as in the gnomAD table shown earlier. *ELN*, which encodes elastin, shows what a continuous score adds. Its pLI is 0.00, the same as for *CFTR*, but its LOEUF of 0.70 shows that a large share of the expected PTVs is missing. The placement of the variants along each gene is partly simulated.

![Figure 11-1. Derivation and comparison of pLI and LOEUF mutational constraint metrics](../assets/figures/chapter11_fig1_constraint_pli_loeuf.png)

**Figure 11-1. How population PTV counts yield pLI and LOEUF constraint scores.** (a) Workflow linking sequence-based expected PTV counts and observed PTVs in healthy adult cohorts (ExAC, n = 60,706; gnomAD, n = 141,456 with LOFTEE filtering yielding 443,769 high-confidence PTVs) to the observed/expected (o/e) ratio, pLI (probability 0–1; ≥ 0.9 indicates intolerance, 3,230 genes in ExAC), and continuous LOEUF (90% upper bound of o/e; typically < 0.35 for strongly constrained genes). (b) Exact gnomAD v4.1 metrics from this chapter. Top: *SCN2A* shows two-sided 90% confidence intervals across synonymous (753/809.1, o/e 0.93 [0.88–0.99], grey), missense (1,179/2,333.3, o/e 0.51 [0.48–0.53], Z = 8.73, navy), and pLoF variants (18/165.8, o/e 0.11 [0.07–0.16], coral). Bottom: gene-level pLoF comparison plots each exact o/e point (circle) linked rightward to its LOEUF upper bound (diamond): *SCN2A* (LOEUF 0.16, pLI 1.00), *ELN* (60/106.8, o/e 0.56, LOEUF 0.70, pLI 0.00), and *CFTR* (116/117.5, o/e 0.99, LOEUF 1.15, pLI 0.00). Dashed lines mark the typical LOEUF < 0.35 cutoff (pLoF block only) and neutral o/e = 1.0.

![Karczewski et al. 2020, Nature - Figure 3](../assets/figures/Karczewski2020-Nature-Figure3.png)

**Figure: Distribution of LOEUF scores across gene categories**. *This plot shows how LOEUF scores correlate with other measures of gene importance, like whether knocking out the gene kills mice or causes developmental abnormalities. Genes with low LOEUF scores (left side) are overwhelmingly essential in mouse models, while high-LOEUF genes (right side) can often be knocked out without major consequences. This external validation confirms that LOEUF captures something real about biological importance and links nicely to the concept of fitness—genes you can't lose without reducing survival or reproduction. Source: Karczewski, K.J. et al. (2020). The mutational constraint spectrum quantified from variation in 141,456 humans. Nature. https://pmc.ncbi.nlm.nih.gov/articles/PMC7334197/. License: CC-BY 4.0.*

---

## Summary

Haploinsufficiency reveals a fundamental principle about how genes work: **not all genes are created equal when it comes to dosage sensitivity**. Some genes—like those encoding transcription factors, chromatin modifiers, and structural proteins—operate on a tight budget. They need both copies producing protein at full capacity to maintain normal cellular function. Cut that production in half with a PTV, and the cell can't compensate. The result is disease, often manifesting as developmental disorders because these genes are critical during embryonic growth when cells are dividing rapidly and precise gene expression matters most.

Other genes, by contrast, have built-in redundancy. Maybe they have backup copies elsewhere in the genome, or maybe the cell simply doesn't need that much of their protein product. These LoF-tolerant genes can absorb PTVs without consequence, which is why healthy people carry around 100 of them without even knowing it.

The difference comes down to **evolutionary pressure**. Haploinsufficient genes are under constant surveillance by purifying selection. Any PTV that reduces fitness—by causing death, developmental delay, or reproductive problems—gets filtered out of the population over generations. This is why PTVs in these genes are vanishingly rare in healthy adults. LoF-tolerant genes, meanwhile, face no such pressure. PTVs accumulate freely because they don't affect survival or reproduction.

Tools like **pLI** and **LOEUF** translate this evolutionary signal into practical numbers. By comparing observed versus expected PTVs across tens of thousands of genomes, they identify which genes are haploinsufficient and which aren't. This has immediate clinical applications. When a patient with a genetic disorder undergoes exome sequencing and a rare PTV is identified, clinicians can check the pLI or LOEUF score to assess whether that gene is a likely culprit. A PTV in a gene with pLI = 1.0 or LOEUF = 0.1? That's highly suspicious and warrants further investigation. A PTV in a gene with pLI = 0 or LOEUF = 1.5? Probably not the cause.

There are even cases where PTVs improve health. PTVs in *PCSK9* lower cholesterol levels and reduce heart disease risk. Drug companies developed cholesterol-lowering medications that mimic this effect—essentially "PTVs in a pill." This shows how understanding LoF tolerance can guide therapeutic development.

In summary, haploinsufficiency links gene dosage to disease through the lens of evolution. Some genes tolerate loss; others don't. Purifying selection has spent millions of years sorting out which is which, and by reading that signal in population data, we can now predict disease risk, prioritize diagnostic variants, and even design new therapies.