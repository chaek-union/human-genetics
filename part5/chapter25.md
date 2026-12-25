# Chapter 25. Forward Genetics: From Phenotype to Gene

You've sequenced a patient's genome and found 4 million variants. The patient has a severe developmental disorder. Which variant is responsible?

This is the central challenge of **forward genetics**: starting from an observable trait or disease and working backward to find the genetic cause. It's detective work—you know something went wrong, but you need to figure out which gene is the culprit.

Forward genetics has been around since Mendel crossed pea plants in the 1860s, but the tools we use today are unrecognizable from those early days. Instead of breeding flies or counting wrinkled peas, we now scan entire genomes across thousands of people, looking for statistical patterns that link specific variants to disease risk.

---

## The Evolution of Gene Hunting

In the early 20th century, geneticists like Thomas Hunt Morgan worked forward from visible traits—like white eyes in fruit flies—to map genes on chromosomes. They didn't know what DNA was, but they could trace inheritance patterns through generations.

By the 1980s and 1990s, human geneticists were using **linkage analysis** to find disease genes in families. If a disease consistently travels with a chromosomal region across multiple generations, that region probably contains the causal gene. This approach identified hundreds of single-gene disorders, including cystic fibrosis (*CFTR*), Huntington's disease (*HTT*), and Duchenne muscular dystrophy (*DMD*).

<iframe src="../assets/animations/family-linkage.html" title="How a family narrows down the region that holds a disease gene" loading="lazy" style="display:block;width:100%;height:554px;margin:1.5em 0 1em;border:0">

![How a family narrows down the region that holds a disease gene](../assets/animations/family-linkage.png)

</iframe>

The animation follows one chromosome pair through a family with a dominant disease. Recombination reshuffles the chromosome in each generation, so every affected relative inherits a different part of the copy that carries the disease variant. Only the stretch that all of them share, and that the unaffected relatives lack, remains a candidate. The family and its crossover positions are illustrative.

But linkage analysis has limits. It works well for rare, high-penetrance Mendelian diseases that run in families. It struggles with common diseases like diabetes or schizophrenia, where hundreds of variants each contribute a tiny amount of risk and no single family can reveal the full picture. Each successive era expanded the scale of gene hunting from individual pedigrees to millions of genotyped and sequenced genomes (**Table 25-1**).

**Table 25-1. Historical eras of forward genetics from classical crosses to population sequencing.**

| Era | Approach | Method | Scale | Output and Key Successes |
|-----|----------|--------|-------|--------------------------|
| 1860s–1900s | Classical genetics (Mendel → Morgan) | Cross breeding, pedigree analysis, chromosome mapping | Single families, visible traits | Inheritance patterns |
| 1980s–1990s | Linkage analysis | Track chromosomal regions in families | Dozens of families, microsatellite markers | Chromosomal regions (cM resolution); *CFTR*, *HTT*, *DMD* identified |
| 2000s–2010s | GWAS era | Genotype millions of SNPs in thousands of people | 10K–1M individuals, common variants (>1% frequency) | Genomic loci (kb resolution); 100+ loci per complex trait |
| 2010s–present | Sequencing era | Whole-exome or whole-genome sequencing + burden tests | 10K–100K individuals, all variants | Specific genes and mutations; rare variant architecture revealed |

Enter the genomic era. In the 2000s, microarrays made it possible to genotype hundreds of thousands of variants across the genome in thousands of people simultaneously. This gave birth to **genome-wide association studies (GWAS)**, which revolutionized how we find genes for complex traits. At the same time, next-generation sequencing allowed discovery of ultra-rare variants that only appear in a handful of individuals—leading to the development of **burden tests** that aggregate rare variants within genes.

Today, forward genetics in humans relies on two complementary strategies leading from observable traits to candidate genes and reverse genetics (**Figure 25-1**).

![Forward genetics branching workflow from observable phenotype through GWAS or rare-variant burden tests to candidate genes and reverse genetics](../assets/figures/ch25_fig01_forward_genetics_workflow.png)

**Figure 25-1. Forward genetics workflow from observable phenotype to functional validation.** Starting from a disease or quantitative trait, investigators select between genome-wide association studies (GWAS; navy, targeting common variants with small individual effects) and rare-variant burden tests (coral, targeting rare variants with large individual effects). Both strategies yield prioritized candidate genes that advance to reverse genetics (teal) for experimental functional testing.

Let's see how each one works.

---

## Genome-Wide Association Studies (GWAS)

GWAS asks a simple question: across many people, are certain genetic variants more common in individuals with a disease compared to those without?

Here's how it works. Imagine you recruit 50,000 people with type 2 diabetes and 50,000 people without diabetes. You genotype about 1 million common single-nucleotide polymorphisms (SNPs) across the genome in each person. Then, for every SNP, you test whether the allele frequency differs between cases and controls and apply genome-wide multiple-testing correction (p < 5 × 10⁻⁸) to separate true association signals from background noise, typically identifying 10–400+ loci per trait (**Figure 25-2a**).

Most variants show no difference—they're just random noise. But some variants pop up significantly more often in people with diabetes. Those are your association signals.

GWAS typically identifies dozens to hundreds of genomic regions (called **loci**) associated with a trait. For example, the largest GWAS of type 2 diabetes to date found over 600 risk loci across 2.5 million participants ([Suzuki et al. 2024, Nature](https://doi.org/10.1038/s41586-024-07019-6)). Each individual locus has a tiny effect—maybe increasing disease risk by 5% or 10%—but together they point to biological pathways involved in insulin secretion, glucose metabolism, and pancreatic beta-cell function.

### What GWAS Tells You

GWAS results are usually summarized as **summary statistics**: for each variant, you get an effect size (how much it changes disease risk), a p-value (how confident you are it's real), and an allele frequency (how common it is in the population).

```
GWAS Summary Statistics Format
===============================

CHR    POS        SNP          A1  A2   FREQ   BETA    SE      P
-------------------------------------------------------------------
1      12345678   rs123456     T   C    0.35   0.082   0.015   4.2e-08
6      89012345   rs789012     G   A    0.12   0.145   0.023   2.1e-10
10     45678901   rs345678     C   T    0.48   0.063   0.012   1.5e-07

CHR  = Chromosome
POS  = Position (bp)
SNP  = Variant identifier
A1   = Effect allele
A2   = Reference allele
FREQ = Effect allele frequency
BETA = Effect size (log odds ratio)
SE   = Standard error
P    = p-value
```

These summary statistics support multiple downstream genetic analyses beyond initial locus discovery, including polygenic risk estimation, causal inference, and **fine-mapping** (**Table 25-2**).

**Table 25-2. Downstream applications of GWAS summary statistics beyond locus discovery.**

| Application | Description | Example |
|------------|-------------|---------|
| **Polygenic scores (PGS)** | Combine effects of thousands of variants into a single genetic risk estimate (also called polygenic risk scores, PRS, for diseases) | Top 10% of T2D PGS → 3–4× higher risk than median |
| **Genetic correlation** | Compare GWAS across traits to identify shared genetic factors | Schizophrenia and bipolar disorder show strong correlation |
| **Mendelian randomization** | Use variants as natural experiments to test causality | LDL-raising variants → heart disease implies causation |
| **Fine-mapping** | Narrow down causal variants within loci | Identify credible sets of likely causal SNPs |
| **Gene prioritization** | Integrate with expression quantitative trait locus (eQTL) data to identify target genes | Connect GWAS locus to regulated gene |

### What GWAS Doesn't Tell You

GWAS is powerful for finding *where* genetic risk lies, but it's frustratingly vague about *what* those variants actually do (**Table 25-3**).

**Table 25-3. Core limitations of GWAS and the follow-up methods required to resolve them.**

| GWAS Limitation | Challenge | Solution Needed |
|----------------|-----------|----------------|
| **Non-coding variants** | 93% of GWAS hits are outside genes | Regulatory annotation, eQTLs, functional screens |
| **Linkage disequilibrium** | Multiple correlated variants—which is causal? | Fine-mapping, statistical genetics |
| **Distant regulation** | Variant may regulate gene 500 kb away | Chromatin looping (Hi-C), enhancer mapping |
| **Common variants only** | Misses rare, high-impact mutations | Sequencing + burden tests |
| **Population-specific** | LD structure differs across ancestries | Multi-ancestry GWAS, functional validation |

First, most GWAS hits aren't in genes at all—they're in regulatory regions between genes. A variant might be 500 kilobases away from the nearest gene. Which gene does it regulate? You'll need additional experiments to figure that out.

Second, GWAS only detects **common** variants (usually >1% frequency in the population). If a disease is caused by hundreds of different ultra-rare mutations scattered across a gene, GWAS will miss them entirely.

That's where burden tests come in.

---

## Burden Tests: Hunting Rare Variant Effects

Many genetic diseases—especially severe developmental disorders or early-onset conditions—are caused by rare or even *de novo* (brand-new) mutations. These variants are so uncommon that you might see each one in only a single family, or even a single person.

Here's the problem: if a variant appears in just one individual out of 50,000, you can't do statistics on it. The sample size is literally 1.

The solution? Instead of testing variants one by one, test **genes**. Specifically, ask: *Do individuals with this disease carry more damaging mutations in a particular gene than expected by chance?*

This is called a **burden test**, because you're measuring the total mutational burden within a gene.

### How Burden Tests Work

Like GWAS, a rare-variant burden test follows a structured five-step pipeline—sequencing cohorts (for example, 10,000 cases and 10,000 controls), calling and filtering coding loss-of-function (LoF) and predicted damaging missense variants (such as those scored by CADD or PolyPhen) at minor allele frequency (MAF) < 0.1%, aggregating carriers across each gene, comparing case versus control burden per gene, and correcting for ~20,000 genes at p < 2.5 × 10⁻⁶ (**Figure 25-2**).

![Step-by-step five-stage workflows comparing genome-wide association studies and rare-variant burden tests](../assets/figures/ch25_fig02_gwas_burden_pipelines.png)

**Figure 25-2. Step-by-step workflows for genome-wide association studies (GWAS) and rare-variant burden tests.** (a) Five-step GWAS pipeline (navy): recruiting large cohorts (illustrated as 50,000 cases and 50,000 controls), genotyping ~1 million common single-nucleotide polymorphisms (SNPs) per individual, comparing allele frequencies in cases versus controls, separating true association signals from background noise, and applying genome-wide multiple-testing correction (p < 5 × 10⁻⁸) to identify typically 10–400+ associated loci. (b) Five-step burden-test pipeline (coral): sequencing cohorts (illustrated as 10,000 cases and 10,000 controls), calling and filtering coding loss-of-function (LoF) and predicted damaging missense variants at minor allele frequency (MAF) < 0.1%, aggregating carriers across each gene rather than testing single variants individually, comparing case versus control mutational burden per gene, and applying gene-level multiple-testing correction (p < 2.5 × 10⁻⁶ across 20,000 genes) to output ranked candidate risk genes.

Let's say you're studying autism. You perform whole-exome sequencing on 10,000 individuals with autism and 10,000 unaffected controls. For every gene, you count how many people carry a loss-of-function (LoF) mutation—nonsense, frameshift, or splice-site variants that knock out the gene.

In most genes, you'll see about the same number of LoF carriers in cases and controls. But in a few genes—like *CHD8*, *SCN2A*, or *SYNGAP1*—you'll see a striking excess in autism cases ([Satterstrom et al. 2020, Cell](https://doi.org/10.1016/j.cell.2019.12.036)). For example, 30 autism cases might carry a *CHD8* LoF mutation, while only 2 controls do. That imbalance is statistically significant and tells you *CHD8* is an autism risk gene.

<iframe src="../assets/animations/burden-test.html" title="How a burden test adds up rare variants across a gene" loading="lazy" style="display:block;width:100%;height:554px;margin:1.5em 0 1em;border:0">

![How a burden test adds up rare variants across a gene](../assets/animations/burden-test.png)

</iframe>

The animation uses the same numbers with simulated variant positions. Tested one at a time, each variant is one person against none, and its p-value is 1. Counted together as *CHD8* LoF carriers, 30 cases against 2 controls give p = 2.4 × 10⁻⁷ (Fisher's exact test), below the threshold of 2.5 × 10⁻⁶. Gene B also has LoF variants, but cases and controls carry them about equally, so its p-value stays at 1.

Burden tests are especially effective across four recurring rare-variant study designs (**Table 25-4**).

**Table 25-4. Genetic settings where gene-level burden tests provide high discovery power.**

| Use Case | Description | Why It Works |
|----------|-------------|--------------|
| *De novo* mutations | Brand-new mutations not inherited from parents | Even single occurrences are informative if recurrent across unrelated cases |
| **Ultra-rare variants** | Each mutation unique to one family | Aggregating across gene overcomes individual variant rarity |
| **Recessive diseases** | Requires two hits in same gene | Test for enrichment of compound heterozygotes or homozygotes |
| **Gene intolerance** | Identify genes critical for development | LoF-intolerant genes show depletion in controls (gnomAD pLI) |

### Burden Test Output

Burden test results are typically presented as a list of genes ranked by statistical significance. **Table 25-5** summarizes LoF variant counts and combined TADA false discovery rate (FDR) q-values for six top autism risk genes from [Satterstrom et al. (2020, Cell, Table S2)](https://doi.org/10.1016/j.cell.2019.12.036):

**Table 25-5. Loss-of-function variant counts and TADA false discovery rates for six top autism risk genes.**

| Gene | *De Novo* LoF (6,430 Family Cases) | LoF Variants (5,556 Other Cases) | LoF Variants (8,809 Controls) | FDR (q-Value) |
|------|------------------------------------|----------------------------------|-------------------------------|---------------|
| *CHD8* | 11 | 2 | 0 | < 1 × 10⁻¹⁴ |
| *SCN2A* | 9 | 3 | 0 | < 1 × 10⁻¹⁴ |
| *SYNGAP1* | 10 | 4 | 0 | < 1 × 10⁻¹⁴ |
| *ADNP* | 9 | 3 | 0 | < 1 × 10⁻¹⁴ |
| *GRIN2B* | 4 | 6 | 0 | 2.0 × 10⁻⁸ |
| *SHANK3* | 5 | 2 | 0 | 1.7 × 10⁻⁷ |

How to read these results:
- One statistical model (TADA) combines these LoF counts with damaging *de novo* missense variants and gene constraint.
- The study called a gene a risk gene at FDR ≤ 0.1; 102 genes passed, and these six lie far below that threshold.

These results tell you which genes carry more damaging mutations in cases than expected and are therefore likely risk genes for the disease (**Figure 25-4a**).

---

## GWAS vs Burden Tests: Two Sides of the Same Coin

GWAS and burden tests aren't competing methods—they're complementary strategies that detect opposite ends of the allele-frequency and effect-size spectrum (**Table 25-6**).

**Table 25-6. Comparison of GWAS and rare-variant burden tests across variant class, effect size, and clinical utility.**

| Feature | GWAS | Burden Tests |
|---------|------|--------------|
| **Variant type** | Common (MAF > 1%) | Rare/ultra-rare (MAF < 0.1%) |
| **Effect size** | Small (OR 1.05–1.3) | Large (OR 2–50) |
| **Variant location** | Mostly non-coding (93%) | Mostly coding (exons) |
| **Mechanism** | Gene regulation | Protein disruption |
| **Metaphor** | Volume knob | Light switch |
| **Sample size needed** | 50K–1M people | 5K–50K people |
| **Per-variant power** | Low (must be common) | High (aggregate effect) |
| **Population frequency** | Present in many individuals | Private to few families |
| **Clinical utility** | Polygenic scores (PGS) | Diagnostic testing |

**GWAS** finds common variants that individually have small effects but are shared across many people. These variants tend to sit in regulatory regions and fine-tune gene expression levels. Think of them as turning a volume knob: they don't break the system, but they shift it slightly up or down. Because each variant has a modest effect, you need large sample sizes (tens or hundreds of thousands of people) to detect them reliably.

**Burden tests** find rare variants that individually have large effects but are seen in only a few families. These variants tend to disrupt protein-coding sequences and knock out or severely damage gene function. Think of them as flipping a light switch off: the effect is dramatic, but each variant is unique. Because the effects are big, you can detect them with smaller sample sizes—though you still need thousands of individuals to find enough mutation carriers.

<iframe src="../assets/animations/common-and-rare.html" title="Why GWAS and burden tests find different variants in the same gene" loading="lazy" style="display:block;width:100%;height:648px;margin:1.5em 0 1em;border:0">

![Why GWAS and burden tests find different variants in the same gene](../assets/animations/common-and-rare.png)

</iframe>

The animation places both kinds of variants in the same gene and tests them in the same simulated cohort. The common enhancer variant lowers mRNA slightly, and more than half of both cases and controls carry it. The rare LoF variants remove the mRNA from one copy of the gene, but only a few people carry one. As the cohort grows, the burden test passes its threshold first, and GWAS needs more people to detect the small difference in frequency.

### Example: Schizophrenia Genetic Architecture

Here's a concrete example. In **schizophrenia**, GWAS has identified 287 common risk loci (each OR 1.03–1.15, 95% non-coding; [Trubetskoy et al. 2022, Nature](https://doi.org/10.1038/s41586-022-04434-5)). All common SNPs together account for about 24% of the variance in liability in people of European ancestry, but the SNPs that reach genome-wide significance explain only about 2.4%. The rest of the signal is spread across many variants that are still too weak to detect one by one. Most of the associated variants are in non-coding regions and probably affect gene regulation. But whole-exome sequencing and burden tests have also found that ultra-rare LoF mutations in 10 high-confidence risk genes dramatically increase schizophrenia risk ([Singh et al. 2022, Nature](https://doi.org/10.1038/s41586-022-04556-w)). Each mutation is found in roughly 0.01–0.1% of cases, but when you carry one, your risk goes up 3–50-fold:

- **Chromatin regulation and transcription**: *SETD1A* (histone methyltransferase), *SP4* (transcription factor)
- **Synaptic glutamate signaling and excitability**: *GRIN2A* (NMDA receptor subunit), *GRIA3* (AMPA receptor subunit), *TRIO* (Rho guanine nucleotide exchange factor), *CACNA1G* (voltage-gated calcium channel)
- **Protein turnover and transport**: *RB1CC1* (autophagy regulator), *CUL1* and *HERC1* (ubiquitin ligases), *XPO7* (nuclear export protein)

So the full genetic architecture of schizophrenia includes:

- **Hundreds of common variants** (GWAS), each shifting risk by a few percent
- **Ten rare variant genes** (burden tests), each shifting risk by several hundred percent

Both matter. GWAS tells you which biological pathways are involved at the population level. Burden tests tell you which genes, when severely disrupted, cause or strongly predispose to disease. Both sets of findings converge on synaptic function (glutamate signaling), chromatin regulation, and neuronal development pathways, giving you a comprehensive map of genetic risk (**Figure 25-3**).

![Historical evolution of forward genetics and complementary comparison of GWAS and burden tests](../assets/figures/ch25_fig03_forward_genetics_strategies.png)

**Figure 25-3. Historical evolution of forward genetics and complementary comparison of GWAS and burden tests.** (a) Summary of the four eras of gene hunting introduced earlier in the chapter, progressing from classical family crosses (1860s–1900s) and microsatellite linkage mapping (centimorgan, cM, regions; *CFTR*, *HTT*, *DMD*) to genome-wide association studies (GWAS; 10K–1M people, 100+ loci per complex trait) and whole-exome/whole-genome sequencing (WES/WGS) rare-variant burden tests. (b) Core contrast between GWAS (navy; minor allele frequency, MAF > 1%, odds ratio, OR 1.05–1.3, 93% of GWAS hits non-coding, p < 5 × 10⁻⁸) and rare-variant burden tests (coral; MAF < 0.1%, OR 2–50, coding exons and protein loss-of-function, LoF, p < 2.5 × 10⁻⁶), illustrated by schizophrenia studies—Trubetskoy et al. (2022; 287 GWAS loci, all common SNPs explaining ~24% of liability in Europeans and genome-wide significant SNPs alone ~2.4%, 95% non-coding) and Singh et al. (2022; 10 high-confidence genes including *SETD1A*, *GRIN2A*, and *GRIA3*, OR 3–50, 0.01–0.1% of cases)—which converge on shared synaptic glutamate, chromatin, and neurodevelopmental pathways.

---

## From Association to Causation

Forward genetics gets you from phenotype to a list of candidate genes. But association isn't causation. Just because a gene shows up in a GWAS or burden test doesn't mean you understand what it *does* or how it contributes to disease.

That's where the next step comes in: **reverse genetics**—deliberately manipulating those candidate genes to see what happens. Key questions answered by reverse genetics include whether a candidate gene is sufficient or necessary for the phenotype, which cellular processes it affects, whether restoring function rescues the phenotype, and which variants act through gain versus loss of function. We'll cover these approaches in the next chapter, where CRISPR, CRISPR activation (CRISPRa), base editing, and high-throughput screens close the loop from association signals to functional mechanisms (**Figure 25-4**).

![Autism burden-test LoF variant counts and the forward-to-reverse genetics validation loop](../assets/figures/ch25_fig04_association_to_causation.png)

**Figure 25-4. Autism rare-variant burden counts and the forward-to-reverse genetics validation loop.** (a) Loss-of-function (LoF) variant counts reported in Chapter 25 from Satterstrom et al. (2020, Table S2) across six top autism risk genes: *de novo* LoF variants in 6,430 family-based cases (coral) stacked with LoF variants in 5,556 other cases (amber), versus 0 LoF variants in 8,809 controls for every gene shown; total case counts and combined TADA FDR q-values (which integrate LoF counts, damaging *de novo* missense variants, and gene constraint; risk-gene threshold FDR ≤ 0.1) appear at the right of each bar. (b) Closed validation cycle from the chapter linking forward genetics (gray: phenotype → GWAS/burden tests → candidate genes, establishing which genes matter) to reverse genetics (light teal: CRISPR perturbation → phenotype measurement → confirmed causation and mechanism, establishing how they work) and back.

For now, remember the core principle of forward genetics: **start with the biology (the phenotype), and let population data lead you to the genes**. Across its evolution from family linkage mapping to biobank-scale GWAS of common non-coding loci and sequencing-based burden tests of rare coding loss-of-function mutations, forward genetics reveals how common regulatory variants and high-impact rare genes converge on shared disease pathways such as synaptic signaling and chromatin regulation. Yet statistical association alone stops short of mechanism—it delivers prioritized candidate genes that must be perturbed experimentally through reverse genetics, the subject of Chapter 26, to prove causation (**Figure 25-5**).

![Forward genetics scaling from classical Drosophila crosses to biobank GWAS and burden tests converging on schizophrenia cortical neuron biology](../assets/figures/ch25_fig05_forward_genetics_biological_convergence.png)

**Figure 25-5. Forward genetics from classical *Drosophila* crosses and human biobanks to schizophrenia molecular mechanisms and cortical neuron convergence.** (a) Expansion of phenotype-to-gene discovery from Thomas Hunt Morgan's white-eyed *Drosophila melanogaster* crosses to human biobank cohorts, where blood DNA branches into the two complementary discovery workflows summarized in Table 25-6: common-variant GWAS on genotyping microarrays (navy; MAF > 1%, typically 50K–1M participants, reaching 2.5M in the Suzuki et al. 2024 type 2 diabetes meta-analysis; *p* < 5 × 10⁻⁸) and rare-variant burden testing on WES/WGS (coral; MAF < 0.1%, 5K–50K participants; *p* < 2.5 × 10⁻⁶). (b) Molecular contrast between common non-coding GWAS variants (93% of all GWAS signals; 95% in schizophrenia), which act at distal chromatin enhancer loops like a volume knob tuning mRNA expression (OR 1.05–1.3; schizophrenia OR 1.03–1.15), and rare coding loss-of-function (LoF) variants, which act inside coding exons like a light switch cutting off protein output (OR 2–50; schizophrenia OR 3–50). (c) Subcellular mapping inside a human cortical pyramidal neuron: 287 common schizophrenia GWAS loci (Trubetskoy et al. 2022, navy; all common SNPs explaining ~24% of liability variance in Europeans and genome-wide significant loci ~2.4%) and 10 high-confidence rare LoF risk genes (Singh et al. 2022, coral; 0.01–0.1% of cases each) converge on chromatin regulation and transcription (*SETD1A*, *SP4*), excitatory glutamatergic synaptic signaling and excitability (*GRIN2A*, *GRIA3*, *TRIO*, *CACNA1G*), and neuronal development, whereas rare LoF risk genes additionally implicate protein turnover and nuclear transport (*CUL1*, *HERC1*, *RB1CC1*, *XPO7*; coral markers only).

