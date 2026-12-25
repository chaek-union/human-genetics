# Chapter 26. Reverse Genetics: From Gene to Function

You've done a burden test and found that *SCN2A* is enriched for loss-of-function mutations in individuals with epilepsy. You're pretty confident this gene matters. But *how* does it matter? What does *SCN2A* actually do in neurons? What happens when you lose it? Can you fix the problem by restoring its function?

These are the questions that **reverse genetics** answers. Instead of starting from a phenotype and hunting for genes, you start from a known gene—or even a specific variant—and deliberately manipulate it to see what happens.

Forward genetics got us from disease to gene. Reverse genetics takes us from gene to mechanism.

---

## The Logic of Reverse Genetics

Reverse genetics is essentially controlled experimentation on genes. You pick a gene, you change it (remove it, activate it, edit it), and you observe the result. The goal is to establish causality: does this gene *cause* the phenotype we're interested in?

In model organisms like yeast, flies, or mice, reverse genetics has been around for decades. Scientists could delete genes, overexpress them, or swap in mutant versions to understand their function. But in humans, we obviously can't do those experiments directly. Instead, we use:

1. **Cell models** (human induced pluripotent stem cells [iPSCs], patient-derived cells, organoids)
2. **Animal models** (mice, zebrafish, sometimes non-human primates)
3. **Computational predictions** (when we can't do wet-lab experiments)

The core idea is the same: perturb the gene and measure what changes.

---

## Classic Reverse Genetic Approaches

Before we talk about CRISPR (which has taken over the field), let's quickly review the fundamental types of genetic manipulation. These strategies form the conceptual backbone of reverse genetics, even if the tools have changed.

### Loss of Function: What Happens When the Gene Is Gone?

The simplest reverse genetic experiment is to remove a gene and see what breaks.

**Knockout** means completely eliminating the gene—either by deleting it, disrupting its coding sequence, or introducing a premature stop codon. If knocking out a gene causes lethality, that tells you the gene is essential. If it causes a specific defect—like neurons failing to fire action potentials—that tells you what the gene normally does.

**Knockdown** means reducing (but not eliminating) gene expression, often using RNA interference (RNAi). Small RNA molecules bind to the gene's mRNA and trigger its degradation, so less protein gets made. Knockdown is useful when complete knockout is lethal, or when you want to test partial loss of function.

For example, *Scn2a* knockout in mouse neurons eliminates sodium currents and prevents action potential generation, revealing that *Scn2a* encodes a sodium channel required for neuronal excitability.

### Gain of Function: What Happens When You Add More?

The flip side is to increase a gene's activity and see if that's sufficient to drive a phenotype.

**Overexpression** means cranking up gene expression—usually by putting the gene under a strong promoter that forces the cell to make lots of mRNA and protein. If overexpressing a gene causes a phenotype (say, excessive cell division), that tells you this gene is sufficient to trigger that process.

**Ectopic expression** means making a gene active in tissues or developmental stages where it's normally silent. For instance, expressing a neural transcription factor in skin cells might reprogram them into neurons, showing that the factor is sufficient to specify neural identity.

Both approaches test sufficiency: *Can this gene, by itself, produce a particular outcome?*

### Conditional and Inducible Systems: Controlling When and Where

Sometimes you need precise control over timing and location. If a gene is required early in development, knocking it out might kill the embryo before you can study its role in adults. The solution? Conditional systems that let you turn genes on or off at will.

**Inducible expression** uses external triggers (like adding a drug) to activate or silence a gene. For example, the tetracycline (tet-on/tet-off) system uses doxycycline to control gene expression. Add the drug, the gene turns on; remove the drug, it turns off. This lets you study time-dependent effects.

**CRE-lox recombination** is a clever genetic trick used mostly in mice. You flank a gene with *loxP* sites (short DNA sequences), then introduce CRE recombinase enzyme in specific tissues. CRE cuts out everything between the *loxP* sites, deleting the gene—but only in tissues where CRE is expressed. This gives you tissue-specific knockouts.

These tools have been workhorses of mouse genetics for 30 years. They're still widely used, but they're now often combined with CRISPR-based methods for even greater precision.

---

## CRISPR: A Unified Platform for Reverse Genetics

CRISPR changed everything. Instead of needing different tools for different tasks—one system for knockouts, another for overexpression, another for epigenetic modification—CRISPR provides a single, programmable platform that can do all of it ([Zhang et al. 2025, Genomics, Proteomics & Bioinformatics](https://doi.org/10.1093/gpbjnl/qzaf034)).

The core mechanism is simple: a guide RNA directs a Cas protein to a specific DNA sequence. What happens next depends on which version of Cas you use (**Figure 26-1**).

![Five CRISPR-Cas genome, epigenome, transcriptional, and transcriptome RNA editing modalities](../assets/figures/ch26_fig01_crispr_cas_innovations.png)

**Figure 26-1. Overview of CRISPR–Cas system technological innovations.** Five major gene-perturbation modalities extending beyond classical Cas9 double-strand DNA cleavage: (a) base editors fuse a deaminase (amber) to nickase Cas9 (nCas9, light navy) to install targeted single-base conversions (C>T or A>G) inside a narrow editing window without double-strand breaks (DSBs); (b) prime editors pair nCas9 with a fused reverse transcriptase (RT, coral) and prime-editing guide RNA (pegRNA) to write all base substitutions, insertions, and deletions without DSBs; (c) epigenome editors tether DNA (de)methylases or histone-modifying enzymes (teal) to catalytically dead Cas9 (dCas9, grey) for heritable epigenetic silencing (CRISPRoff) or activation (CRISPRon); (d) transcriptional regulators fuse effector domains such as KRAB (CRISPRi, light coral) or VP64 (CRISPRa, light teal) to dCas9 for reversible promoter and enhancer control; and (e) transcriptome editors deploy RNA-guided Cas13 (light coral) for targeted RNA degradation or dCas13 fused to a deaminase (amber) for transient RNA base conversions without cutting DNA. Adapted from Zhang, Y. et al. (2025). CRISPR–Cas system: Revolutionary technology in biological research and medical applications. *Genomics, Proteomics & Bioinformatics*, 23(1):qzaf008 ([DOI](https://doi.org/10.1093/gpbjnl/qzaf008)). License: CC BY 4.0.

### CRISPR Knockouts: Cutting DNA

The original CRISPR application uses **Cas9**, which cuts both strands of DNA at a target site. The cell tries to repair the break, but often makes mistakes—inserting or deleting a few bases. If this happens in a coding region, it shifts the reading frame and creates a premature stop codon, knocking out the gene.

This is now the standard way to create knockouts in human cells. You design a guide RNA targeting your gene of interest, deliver it along with Cas9, and wait a few days. Most cells will have frameshift mutations, and you can select the ones where the gene is fully inactivated.

For example, *SCN2A* knockout in human iPSC-derived neurons using CRISPR confirmed loss of sodium current—validating the mouse experiments.

### Base Editing and Prime Editing: Precision Changes

Sometimes you don't want to destroy a gene—you want to introduce a specific mutation, like changing a single nucleotide.

**Base editors** are modified versions of Cas9 fused to enzymes that chemically convert one DNA base into another. There are two main types:

- **Cytosine base editors (CBE)** convert C → T (or G → A on the opposite strand)
- **Adenine base editors (ABE)** convert A → G (or T → C)

This is incredibly useful for modeling disease mutations. If a patient has a C-to-T mutation in *SCN2A*, you can use a base editor to introduce that exact change in cultured neurons and study how it affects channel function.

**Prime editors** go even further. They can make small insertions, deletions, or any base-to-base change without a double-strand break. They cut only one of the two DNA strands. Think of prime editing as "find and replace" for the genome—you specify the target sequence and the desired replacement, and the editor writes in the new sequence. It's more flexible than base editing but also more complex.

The animation below compares Cas9 knockout and cytosine base editing on the same 18-base coding segment. Both use the same guide RNA beside a PAM sequence, but Cas9 breaks both strands so error-prone repair drops one base pair and introduces a premature stop codon, whereas the base editor nicks only one strand and converts a single C to T while keeping the reading frame intact.

<iframe src="../assets/animations/cas9-cut-vs-base-edit.html" title="How Cas9 knockout breaks both DNA strands while a base editor changes one letter" loading="lazy" style="display:block;width:100%;height:577px;margin:1.5em 0 1em;border:0">

![How Cas9 knockout breaks both DNA strands while a base editor changes one letter](../assets/animations/cas9-cut-vs-base-edit.png)

</iframe>

### CRISPRa and CRISPRi: Controlling Gene Expression

What if you don't want to edit the DNA at all? What if you just want to turn a gene up or down?

Enter **dCas9**—a "dead" version of Cas9 that can't cut DNA but can still bind to target sequences. By itself, dCas9 does nothing useful. But if you fuse it to other proteins, it becomes a programmable gene regulator.

**CRISPR activation (CRISPRa)** uses dCas9 fused to transcriptional activators. Guide the complex to a gene's promoter, and it recruits the transcriptional machinery, turning the gene on. This is essentially targeted overexpression—you're boosting a gene's output without changing its DNA sequence.

**CRISPR interference (CRISPRi)** uses dCas9 to block transcription. The dCas9 complex sits on the promoter like a roadblock, preventing RNA polymerase from transcribing the gene. It's a reversible, tunable knockdown.

These tools are powerful for studying gene regulation, especially in contexts where permanent DNA changes would be problematic. For instance, if a disease is caused by haploinsufficiency (losing one copy of a gene), you could use CRISPRa to boost expression from the remaining copy and potentially rescue the phenotype.

### Cas13: Targeting RNA

Most CRISPR systems work on DNA. But there's also **Cas13**, which targets RNA instead.

Cas13 can be used to knock down specific mRNA transcripts without touching the genome. This is like RNAi but more programmable and specific. It's especially useful for studying RNA biology—splicing, localization, stability—or for temporary gene silencing when you don't want permanent edits.

Cas13 is still a newer tool and less commonly used than DNA-targeting systems, but it's expanding the reach of CRISPR into the transcriptome.

---

## High-Throughput Reverse Genetics: Screening Thousands of Genes at Once

Traditional reverse genetics tests one gene at a time. But what if you want to know which of 20,000 genes affect a particular phenotype? That's where high-throughput screens come in.

### Pooled CRISPR Screens

The idea behind a **pooled CRISPR screen** is simple but powerful: create a library of guide RNAs that target every gene in the genome (or every gene in a pathway). Deliver this library to a large population of cells so that each cell gets one guide RNA and knocks out one gene. Then apply a selective pressure—maybe you treat the cells with a drug, or you sort them for a specific marker—and sequence which guide RNAs are enriched or depleted.

For example, you might screen for genes required for cancer cell survival. Knock out 20,000 genes across millions of cells, then grow them for a few weeks. Guides targeting essential genes will disappear (those cells died), while guides targeting non-essential genes will persist. Sequence the surviving guides, and you have a ranked list of genes required for cell survival.

Pooled screens are now routine and incredibly powerful. They've been used to identify:

- Drug resistance genes (which genes, when lost, make cancer cells sensitive to therapy?)
- Host factors for viral infection (which genes does a virus need to replicate?)
- Developmental regulators (which genes control differentiation into specific cell types?)

The animation below follows 16 cells carrying four guide RNAs (A, B, C, and D) in one shared dish over 14 days of simulated growth. Without ever separating the genes into separate wells, sequencing the surviving guide barcodes at Day 0 and Day 14 turns cell death into depletion of essential guide A and faster division into enrichment of growth-brake guide D.

<iframe src="../assets/animations/pooled-crispr-screen.html" title="How a pooled CRISPR screen turns cell survival into guide RNA counts" loading="lazy" style="display:block;width:100%;height:542px;margin:1.5em 0 1em;border:0">

![How a pooled CRISPR screen turns cell survival into guide RNA counts](../assets/animations/pooled-crispr-screen.png)

</iframe>

### Perturb-seq: Linking Perturbations to Transcriptomes

Pooled screens tell you *which* genes affect a phenotype, but not *how*. Enter **Perturb-seq**, which combines CRISPR perturbations with single-cell RNA sequencing.

Here's the workflow: knock out thousands of genes using a pooled CRISPR library, then do single-cell RNA-seq on the entire population. Each cell's transcriptome tells you (1) which gene was knocked out (because the guide RNA is barcoded) and (2) how the knockout changed the cell's gene expression program (**Figure 26-2**).

![Experimental workflow and single-nucleus readout of in vivo AAV-Perturb-seq in mouse brain](../assets/figures/Santinha2023-Nature-Figure1.png)

**Figure 26-2. *In vivo* AAV-Perturb-seq experimental design.** AAV-Perturb-seq enables direct *in vivo* CRISPR screening by combining adeno-associated virus (AAV) delivery with single-nucleus RNA sequencing. (a) Systemic injection of AAV particles carrying pooled gRNA libraries into mice expressing Cas9 or dCas9-KRAB is followed by brain-region dissection, nuclear isolation, and single-nucleus RNA-seq using a specialized 5′ capture method that simultaneously sequences both the cellular transcriptome and the gRNA identity. (b–e) Viral reporter expression in cortex, the targeted locus, UMAP clustering of brain cell classes, and perturbation recovery across cell types demonstrate multiplexed genetic screening directly in complex tissues like the adult brain, avoiding limitations of *in vitro* systems or developmental-stage restrictions of lentiviral methods. Source: Santinha, A. J. et al. (2023). Transcriptional linkage analysis with in vivo AAV-Perturb-seq. *Nature*, 622(7982):367–375 ([DOI](https://doi.org/10.1038/s41586-023-06570-y)). License: CC BY 4.0.

This is reverse genetics at scale: a single pooled experiment reveals both whether knocking out a gene alters cellular state and which downstream genes and pathways mediate that change. For instance, if knocking out a transcription factor causes 500 genes to change expression, you've just mapped its regulatory network ([Santinha et al. 2023, Nature](https://doi.org/10.1038/s41586-023-06570-y)).

### MPRA: Testing Regulatory Sequences

CRISPR screens focus on genes. But what about the 98% of the genome that doesn't code for proteins? How do you test whether a non-coding variant in an enhancer region affects gene regulation?

**Massively parallel reporter assays (MPRA)** let you test thousands of DNA sequences simultaneously. You synthesize a library of short DNA fragments—each one containing a different variant or regulatory element—and clone them upstream of a reporter gene (like GFP or a barcode). Transfect the library into cells, measure reporter expression, and you can see which sequences drive high or low expression (**Figure 26-3**).

![Large-scale lentiviral massively parallel reporter assay experimental design and activity measurements](../assets/figures/Agarwal2025-Nature-Figure1.png)

**Figure 26-3. Large-scale lentiMPRA experimental strategy.** Massively parallel reporter assays enable functional testing of thousands of regulatory sequences simultaneously. (a) Candidate regulatory elements—including both potential enhancers and promoters—are synthesized as oligonucleotide libraries, linked to a minimal promoter and random barcodes in a lentiviral reporter vector, and integrated into cell genomes; after culture, comparing RNA barcode counts (transcriptional activity) to DNA barcode counts (integration efficiency) yields normalized activity scores. (b, c) Library composition and normalized activity distributions across cell types (HepG2, K562, and WTC11) show that this genomic lentiviral approach provides physiologically relevant measurements in difficult-to-transfect cell types. Source: Agarwal, V. et al. (2025). Massively parallel characterization of transcriptional regulatory elements. *Nature*, 639(8054):411–420 ([DOI](https://doi.org/10.1038/s41586-024-08430-9)). License: CC BY 4.0.

For example, if a GWAS identifies a variant in an enhancer near a diabetes-risk gene, you can use MPRA to test whether the risk allele increases or decreases enhancer activity. This connects non-coding variants to functional effects ([Agarwal et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08430-9)).

Why does MPRA sequence both RNA and DNA barcodes? In the simulated assay below, the reference and SNP enhancer alleles produce the exact same number of RNA barcodes (12 each) only because the SNP construct integrated at three times as many DNA copies; dividing RNA counts by DNA counts separates their true transcriptional activities (6.0 versus 2.0).

<iframe src="../assets/animations/mpra-barcode-ratio.html" title="Why MPRA divides RNA barcode counts by DNA barcode counts" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![Why MPRA divides RNA barcode counts by DNA barcode counts](../assets/animations/mpra-barcode-ratio.png)

</iframe>

---

## Functional Rescue: Proving Causality

Once you've shown that losing or altering a gene causes a phenotype, the gold standard is to do a **rescue experiment**: restore the normal gene function and see if the phenotype goes away.

Rescue experiments prove causality. They show that the gene isn't just correlated with the phenotype—it's actually responsible for it.

There are three main rescue strategies:

### Gene Complementation: Adding Back a Normal Copy

The simplest rescue is to introduce a wild-type version of the gene into mutant cells or organisms.

For example, if zebrafish embryos with a *scn2a* mutation show abnormal brain development, you can inject wild-type *SCN2A* mRNA into the embryos. If the brain now develops normally, you've shown that *SCN2A* is necessary and sufficient for that developmental process.

In human cells, you can do the same thing—knock out a gene with CRISPR, then stably re-introduce a functional copy (often integrated at a safe harbor locus). If the phenotype disappears, the gene is confirmed as causal.

### Gene Correction: Fixing the Mutation

Instead of adding a new copy, you can use CRISPR to directly repair the mutated DNA sequence.

Base editors and prime editors are perfect for this. If a patient has a C-to-T mutation causing disease, you can use a base editor to convert the T back to C. If the cells now function normally, you've proven that this specific nucleotide change is responsible for the phenotype.

This approach is especially powerful because it corrects the mutation in its native genomic context—same promoter, same regulatory elements, same expression level. It's the cleanest possible test of causality.

### Allelic Activation: Boosting the Remaining Copy

For haploinsufficiency disorders—where losing one gene copy causes disease because the remaining copy can't produce enough protein—you can use CRISPRa to upregulate the intact allele.

For instance, *SCN2A* haploinsufficiency causes developmental and epileptic encephalopathy. If you use CRISPRa to boost expression of the remaining *SCN2A* allele in patient-derived neurons, and the cells regain normal sodium current, you've demonstrated that simply increasing dosage is sufficient to rescue function.

This has therapeutic implications: instead of replacing a gene with gene therapy, maybe you can just turn up the remaining copy.

---

## Putting It All Together: From Variant to Mechanism

Reverse genetics is the experimental engine that turns genetic discoveries into biological understanding.

Here's the full workflow:

1. **Forward genetics identifies a candidate gene** (GWAS or burden test)
2. **Reverse genetics tests its function** (knockout, overexpression, CRISPR screen)
3. **Functional rescue confirms causality** (complementation, correction, activation)
4. **Mechanistic studies reveal how it works** (Perturb-seq, live imaging, electrophysiology)

At each step, you're moving from association to causation, from correlation to mechanism (**Figure 26-4**).

![Reverse genetics CRISPR perturbation toolkit, high-throughput formats, and functional rescue workflow](../assets/figures/ch26_fig04_reverse_genetics_rescue.png)

**Figure 26-4. Reverse genetics perturbation toolkit, high-throughput functional formats, and causal rescue workflow.** (a) Top: four single-gene CRISPR perturbation modalities—Cas9 double-strand break (DSB) knockout (coral), precision base and prime editing (C → T / A → G or targeted replacement without DSBs, amber), reversible transcriptional activation (CRISPRa +) or repression (CRISPRi −) via dCas9 (teal), and transient Cas13 mRNA knockdown (cyan). Bottom: three high-throughput functional formats summarized in this chapter—pooled CRISPR screens (~20,000 genes) and Perturb-seq (pooled gRNAs plus single-cell RNA-seq), alongside massively parallel reporter assays (MPRA, gray), a non-CRISPR synthetic reporter format measuring non-coding regulatory sequences. (b) Top: three rescue strategies that establish causality (gene complementation, e.g., *SCN2A* mRNA in zebrafish or safe-harbor expression; direct gene correction; and CRISPRa allelic activation for haploinsufficiency). Bottom: the chapter's four-step *CHD8* autism validation cascade, highlighting how Step 3 (wild-type *CHD8* restoration) exemplifies gene complementation.

For example, let's trace the journey of *CHD8*, an autism risk gene:

- **Forward genetics**: Burden tests found that autism cases are enriched for *CHD8* loss-of-function mutations
- **Reverse genetics**: CRISPR knockout of *CHD8* in human neurons caused abnormal gene expression and synaptic defects
- **Rescue**: Adding back wild-type *CHD8* restored normal function
- **Mechanism**: Perturb-seq showed that *CHD8* regulates hundreds of genes involved in chromatin remodeling and neuronal differentiation

This is how you go from a statistical signal to a mechanistic understanding of disease (**Figure 26-5**).

![Reverse genetics experimental and computational model spectrum, knockout phenotypes, and three biological rescue routes](../assets/figures/ch26_fig05_reverse_genetics_models_rescue.png)

**Figure 26-5. Reverse genetics model spectrum, knockout phenotypes, and three biological rescue routes.** (a) Experimental and computational model systems ordered across the chapter's three categories: (1) human cellular models (2D human induced pluripotent stem cell [iPSC]-derived neural cells/neurons in culture and 3D organoids), (2) animal models (mouse, zebrafish, non-human primate, and classical models such as *Drosophila*), and (3) computational predictive models. (b) Perturbation-to-phenotype readouts: CRISPR–Cas9 knockout of *SCN2A* in human iPSC-derived neurons (coral)—paralleling classical *Scn2a* knockout in mouse neurons—eliminates sodium currents and action potentials via loss of neuronal sodium channels, while CRISPR–Cas9 knockout of *CHD8* in human neurons causes abnormal gene expression and synaptic defects compared with intact wild-type states (neutral black outline). (c) Three biological rescue strategies converging to establish causality: gene complementation (navy; injecting wild-type *SCN2A* mRNA into *scn2a*-mutant zebrafish embryos to restore normal brain development, analogous to safe-harbor wild-type *CHD8* restoration in human neurons), direct gene correction (amber; base or prime editing repairing a patient C>T substitution by converting T back to C in its native genomic context), and allelic activation (teal; catalytically dead dCas9–CRISPRa upregulating the remaining intact *SCN2A* allele in haploinsufficient neurons without cutting DNA to restore sodium current).

---

## The Future: Integrating Forward and Reverse Genetics

We've come a long way from Mendel's pea plants. Forward genetics now operates at the scale of millions of genomes. Reverse genetics operates at the scale of genome-wide perturbation screens. And increasingly, the two are merging.

Imagine a future where every GWAS hit is immediately followed by a CRISPR screen to test which genes in the locus actually matter. Or where every rare variant discovered in a patient triggers an automated base-editing experiment in iPSC-derived cells to confirm its pathogenicity.

We're not there yet, but we're close. Starting from a known gene or variant, reverse genetics now pairs classical loss-of-function, gain-of-function, and conditional logic with unified CRISPR–Cas platforms—spanning Cas9 knockouts, base and prime editors, reversible dCas9 transcriptional regulators (CRISPRa and CRISPRi), and RNA-targeting Cas13—alongside genome-scale pooled screens, Perturb-seq, and MPRA. When functional rescue through complementation, direct base correction, or allelic activation reverses the mutant defect, statistical association becomes causal mechanism. In Chapter 27, we follow that complete arc in a clinical case study: using CRISPRa dosage restoration to rescue neuronal excitability and seizure susceptibility in *SCN2A* haploinsufficiency.

