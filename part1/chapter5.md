# Chapter 5. The Emergence of Next-Generation Sequencing Technologies

Building the reference assemblies in Chapters 1–4—from the first Human Genome Project draft to gapless T2T-CHM13 and population-scale pangenomes—depended on an equally dramatic shift in the machines that actually read DNA. In 2003, reading a single human genome required hundreds of instruments running for years; two decades later, laboratories routinely sequence thousands of genomes a week at a fraction of a thousandth of the original cost. Understanding how **next-generation sequencing (NGS)** platforms achieve that scale—and how short-read and long-read technologies trade off read length, accuracy, throughput, and portability—is essential for designing and interpreting any modern genetics study.

---

## The Bottleneck of Sanger Sequencing

When the Human Genome Project finished in 2003, it was an extraordinary achievement. But let's be honest about what it took: over a decade of work, contributions from sequencing centers around the world, and approximately USD 300 million for the draft sequence alone. All of that effort produced one reference genome.

The method used was **Sanger sequencing**, developed in the 1970s by Frederick Sanger (who won his second Nobel Prize for it). Sanger sequencing is remarkably accurate—error rates of less than 0.1%—but it has a fundamental limitation: it reads one DNA fragment at a time (**Figures 5-1 and 5-2**).

![Serial processing bottleneck of Sanger sequencing compared with genome-scale demand](../assets/figures/ch05_fig01_sanger_bottleneck.png)

**Figure 5-1. The bottleneck of Sanger sequencing.** (a) Sanger sequencing processes DNA fragments sequentially, one fragment per reaction (<0.1% error per read). (b) Scaling this serial workflow to a 3 billion bp human genome required >10 years in the Human Genome Project (completed in 2003), with ~USD 300 million spent on the draft sequence alone.

![Step-by-step workflow of Sanger dideoxy chain-termination sequencing](../assets/figures/microbenotes-sanger-sequencing.jpg)

**Figure 5-2. Sanger sequencing method.** Dideoxy chain-termination sequencing generates nested fragments terminated by fluorescently labeled dideoxynucleotides, which are separated by size through capillary electrophoresis to read a single DNA sequence. Source: Microbe Notes, [DNA Sequencing](https://microbenotes.com/dna-sequencing/). License: Used with attribution.

Imagine you're trying to transcribe a million books, but you can only read and copy one sentence at a time before moving to the next. That's what Sanger sequencing does. For the Human Genome Project, this meant reading 3 billion letters of DNA code one fragment at a time. Even with hundreds of sequencing machines running 24/7, it took years.

After the HGP, it became clear that genomics couldn't progress at this pace. Scientists wanted to sequence thousands of genomes rather than a single reference—comparing healthy and sick individuals, studying genetic variation across populations, and identifying disease-causing mutations in patients. Even in 2003, sequencing a second human genome would have cost about USD 50 million, so this wasn't feasible.

The field needed a revolution: faster sequencing, cheaper sequencing, more sequencing. The answer came with NGS.

---

## What Makes NGS "Next-Generation"?

The key innovation of NGS is simple but powerful: **parallelization**. Instead of reading one DNA fragment at a time, NGS reads millions of fragments simultaneously (**Figure 5-3**).

![Comparison of serial Sanger sequencing and massively parallel next-generation sequencing](../assets/figures/ch05_fig03_ngs_parallelization.png)

**Figure 5-3. The core innovation of NGS: massive parallelization.** Comparison of (a) serial Sanger sequencing and (b) massively parallel next-generation sequencing (NGS). Processing millions of fragments simultaneously reduced human genome sequencing from >10 years and ~USD 300 million (the HGP draft) to ~USD 1,000 by 2014 (a 300,000-fold reduction) and USD 600–1,000 in hours to days today.

Let's return to our book transcription analogy. Instead of one person copying sentences sequentially, imagine you have a million people, each transcribing a different sentence at the same time. Suddenly, what took years can be done in days.

That's NGS. By 2007, the first NGS platforms were commercially available, and by 2014, the cost of sequencing a human genome had dropped to around USD 1,000—a 300,000-fold reduction from the HGP draft in just over a decade. Today, you can sequence a genome for about USD 600–1,000 in a matter of hours or days.

This dramatic cost reduction, which has outpaced even Moore's Law (the exponential improvement in computer technology), made genomics practical for large-scale research and clinical medicine.

---

## Understanding the Basics: Key Concepts in NGS

Before we dive into specific technologies, let's clarify some terms you'll encounter throughout this chapter and in genomics research.

### Sequencing Reactions and Reads

When we sequence DNA, we break it into fragments and determine the order of bases (A, C, G, T) in each fragment. Each successfully sequenced fragment produces a **read**—literally, a "reading" of that fragment's sequence.

Different technologies produce different **read lengths**:
- Illumina (a common NGS platform) produces reads of 50–300 base pairs
- PacBio Revio produces reads of ~15,000–20,000 base pairs
- Oxford Nanopore can produce reads exceeding 1 million base pairs

### Coverage and Depth

Two related but distinct concepts measure how thoroughly we've sequenced a genome:

**Coverage** tells us what percentage of the target DNA (like a genome or a specific gene region) we've sequenced at all. For example, 95% coverage means we successfully read 95% of the genome, but 5% has no data—usually in very repetitive regions that are hard to sequence.

**Depth** (or coverage depth) tells us how many times, on average, each base was sequenced. If we sequence a genome at 30× depth (pronounced "30-times depth"), each base position is covered by an average of 30 different reads (**Figure 5-4**).

![Illustration of genome coverage versus sequencing read depth at 2x and 30x](../assets/figures/ch05_fig04_reads_coverage_depth.png)

**Figure 5-4. Reads, coverage, and depth explained.** (a) Coverage measures the fraction of the reference genome sequenced at least once (≥1×) versus uncovered gaps. (b) Depth indicates how many overlapping reads cover each base: at 2× depth a single differing base (1 of 2 reads) is ambiguous, whereas at 30× depth a sequencing error (1 of 30 reads) is cleanly distinguished from a real variant (20 of 30 reads).

Why does depth matter? Because sequencing isn't perfect. Every technology makes occasional errors, and biological samples can contain multiple DNA molecules with slight differences. By sequencing each position multiple times, we can distinguish real genetic variants from sequencing errors through statistical confidence. A variant supported by 20 out of 30 reads is much more credible than one supported by 1 out of 2 reads.

The animation below follows two positions in one person's DNA. One holds a real variant and the other holds a sequencing error. After two reads they look exactly alike, because at each position one of the two reads differs from the reference. By 30 reads, the variant is present in about half of the reads, while the error still appears only once.

<iframe src="../assets/animations/depth-error-variant.html" title="How sequencing depth separates a real variant from a sequencing error" loading="lazy" style="display:block;width:100%;height:583px;margin:1.5em 0 1em;border:0">

![How sequencing depth separates a real variant from a sequencing error](../assets/animations/depth-error-variant.png)

</iframe>

For most applications, 30× depth is considered the minimum for reliable variant detection in humans.

### Base Quality Scores

Every base call (identifying whether a position is A, C, G, or T) comes with a **quality score** that reflects the sequencer's confidence. These are usually expressed as Q scores:

- Q20 = 99% confidence (1% error rate)
- Q30 = 99.9% confidence (0.1% error rate)
- Q40 = 99.99% confidence (0.01% error rate)

High-quality bases (Q30 or higher) are critical for reliable variant detection, especially when looking for rare mutations.

### Libraries and Adapters

Before sequencing, DNA must be prepared into a **library**—a collection of fragments with short, known sequences called **adapters** attached to both ends. These adapters serve as handles that allow the sequencing machine to grab and amplify the DNA fragments. Different NGS platforms require different library preparation methods, but the concept is universal.

### Alignment and Variant Calling

Once you have millions of reads, you need to figure out where they came from in the genome. This is called **alignment** or **mapping**—computationally comparing each read to a reference genome (like GRCh38) to determine its original location.

After alignment, you can identify **variants**—positions where the sequenced DNA differs from the reference. Variants include:
- **Single-nucleotide polymorphisms (SNPs)**: one-letter changes (e.g., A→G)
- **Insertions and deletions (indels)**: added or missing bases
- **Structural variants**: large-scale changes like duplications or rearrangements

---

## The NGS Technology Landscape

NGS platforms fall into two main categories: **second-generation** (short-read, high-throughput) and **third-generation** (long-read, single-molecule). Each has distinct strengths and uses, driven in large part by read length (**Figure 5-5**).

![Comparison of Illumina short reads, PacBio HiFi long reads, and Oxford Nanopore ultra-long reads spanning a repeat](../assets/figures/ch05_fig05_read_length_matters.png)

**Figure 5-5. Why read length matters.** (a) Short reads (Illumina, 150–300 bp) cannot span long repetitive arrays, leaving ambiguous repeat reads and assembly gaps. (b) PacBio HiFi reads (15–20 kb) and (c) Oxford Nanopore ultra-long reads (up to >1 Mb) bridge repeats into both unique flanking regions, enabling continuous assembly of complex loci.

### Illumina: The Workhorse of Genomics (Second-Generation)

**How It Works**:

Illumina sequencing uses a clever method called **sequencing by synthesis**. Here's the process simplified:

1. DNA fragments are attached to a flat surface called a **flow cell**, which contains millions of tiny spots
2. Each fragment is amplified into a cluster of identical copies (imagine making thousands of photocopies of each fragment)
3. The sequencing machine adds all four fluorescently labeled nucleotides (A, C, G, T) together, each with a different colored tag. Every growing strand takes up just one, because the added base blocks the next
4. A camera takes a picture after each addition, recording which color (and therefore which base) appeared at each spot
5. The fluorescent tag is removed, and the process repeats for the next base

This happens simultaneously for millions of clusters, generating billions of bases of sequence data in a single run (**Figure 5-6**).

The animation below shows one cluster from the side and the whole surface from above. In each cycle, every copy in the cluster gains one base and the camera takes one photo of all the spots. Following a single spot from photo to photo spells out the read for that fragment, and every other spot is read from the same photos.

<iframe src="../assets/animations/sbs-cycles.html" title="How Illumina sequencing reads one base from every cluster in each cycle" loading="lazy" style="display:block;width:100%;height:567px;margin:1.5em 0 1em;border:0">

![How Illumina sequencing reads one base from every cluster in each cycle](../assets/animations/sbs-cycles.png)

</iframe>

![Four-step workflow of Illumina sequencing by synthesis from library preparation to read alignment](../assets/figures/microbenotes-illumina-sequencing.jpg)

**Figure 5-6. Illumina sequencing by synthesis (SBS).** Overview of the four core stages of Illumina sequencing: (1) DNA fragmentation and adapter ligation during library preparation, (2) bridge amplification on a flow cell to form clonal clusters, (3) cyclic incorporation and optical imaging of fluorescently labeled reversible-terminator nucleotides, and (4) alignment of short reads into assembled sequences. Source: Microbe Notes, [Illumina Sequencing](https://microbenotes.com/illumina-sequencing/). License: Used with attribution.

**Strengths**:
- **High throughput**: Can generate hundreds of billions of bases per run
- **Low cost**: About USD 600–1,000 for a complete human genome at 30× coverage
- **High accuracy**: Error rates around 0.1%, comparable to Sanger sequencing
- **Well-established**: Widely used with mature analytical tools

**Limitations**:
- **Short reads**: Typically 150–300 base pairs, making it difficult to resolve repetitive regions or complex structural variants
- **PCR amplification**: The clustering step can introduce biases

**When to Use It**:

Illumina is the standard choice for most genomics applications: whole-genome sequencing (WGS), whole-exome sequencing (WES—sequencing just the protein-coding regions), identifying SNPs and small indels, RNA sequencing, and clinical diagnostics. For sequencing many samples affordably and accurately, Illumina remains the primary option.

### PacBio Revio: Long Reads with High Accuracy (Third-Generation)

**How It Works**:

Pacific Biosciences (PacBio) uses **Single-Molecule Real-Time (SMRT) sequencing**. Unlike Illumina, which sequences amplified clusters, PacBio sequences individual DNA molecules in real time.

Here's the concept:

1. A single DNA polymerase enzyme (the molecular machine that copies DNA) is placed at the bottom of a tiny well called a **zero-mode waveguide (ZMW)**
2. A single DNA molecule threads through this polymerase
3. As the polymerase adds bases to the growing DNA strand, fluorescently labeled nucleotides flash briefly as they're incorporated
4. A detector at the bottom of the well records these flashes in real time, determining the sequence (**Figure 5-7**)

![Principle of PacBio single-molecule real-time sequencing inside a zero-mode waveguide](../assets/figures/microbenotes-pacbio-sequencing.jpg)

**Figure 5-7. PacBio single-molecule real-time (SMRT) sequencing.** A single DNA polymerase is fixed at the bottom of a zero-mode waveguide (ZMW)—a nanoscopic well that detects fluorescence only from nucleotides being incorporated at the bottom. As the polymerase synthesizes the complementary strand on a circular SMRTbell template, brief pulses of light are recorded in real time across repeated passes to produce high-accuracy long reads. Source: Microbe Notes, [PacBio Sequencing](https://microbenotes.com/pacbio-sequencing/). License: Used with attribution.

The newest PacBio system, **Revio** (released in 2022), contains 25 million ZMWs per chip—25 million DNA molecules being sequenced simultaneously. The system uses improved chemistry (called SPRQ) that requires less starting DNA and achieves higher accuracy.

PacBio produces what are called **HiFi reads** (High-Fidelity reads). By sequencing each DNA molecule multiple times in a circular fashion (the DNA is formed into a loop), the technology achieves both long reads (~15,000–20,000 base pairs) and high accuracy (>99.9%, or Q30).

The animation below follows one circular molecule through ten passes. Each pass misses or misreads a few bases, but the mistakes fall in different places. Taking the most frequent base at each position therefore gives a sequence that is more accurate than any single pass. The circle here has only 14 bases on each strand so that every base can be seen.

<iframe src="../assets/animations/hifi-passes.html" title="How PacBio HiFi sequencing reads one circular molecule again and again" loading="lazy" style="display:block;width:100%;height:556px;margin:1.5em 0 1em;border:0">

![How PacBio HiFi sequencing reads one circular molecule again and again](../assets/animations/hifi-passes.png)

</iframe>

**Strengths**:
- **Long, accurate reads**: Resolves repetitive regions that defeat short-read sequencing
- **Structural variant detection**: Can span and accurately sequence large insertions, deletions, or rearrangements
- **Epigenetic information**: Can detect DNA methylation patterns while sequencing
- **No PCR amplification**: Sequences native DNA molecules, avoiding amplification biases

**Limitations**:
- **Higher cost**: In 2024, PacBio's list price was just under USD 500 per genome, compared with about USD 200 for the sequencing reagents on Illumina's largest instrument
- **Lower throughput**: Can't sequence as many genomes simultaneously as Illumina
- **More DNA required**: Library preparation typically needs more starting material

**When to Use It**:

PacBio excels at *de novo* genome assembly (building a genome from scratch without a reference), detecting structural variants, sequencing through repetitive regions (like centromeres and telomeres), and studying complex genetic regions. The T2T-CHM13 genome relied heavily on PacBio HiFi reads to complete previously inaccessible regions.

### Oxford Nanopore: Ultra-Long Reads and Portable Sequencing (Third-Generation)

**How It Works**:

Oxford Nanopore takes a completely different approach. Instead of using chemical or optical detection, it uses electrical current.

The concept:

1. A protein structure called a **nanopore** (a tiny hole) is embedded in a membrane
2. An electrical current flows through the pore
3. A single strand of DNA is threaded through the nanopore
4. As each base passes through, it disrupts the current in a characteristic way
5. The pattern of current changes reveals the DNA sequence (**Figure 5-8**)

The animation below shows the strand and the current together. Several neighboring bases sit in the narrowest part of the pore at the same time, so each move by one base changes how strongly the ions are blocked, and the current steps to a new level. Software reads the series of levels and works out the bases while the strand is still moving.

<iframe src="../assets/animations/nanopore-current.html" title="How a DNA strand passing through a nanopore changes the electric current" loading="lazy" style="display:block;width:100%;height:554px;margin:1.5em 0 1em;border:0">

![How a DNA strand passing through a nanopore changes the electric current](../assets/animations/nanopore-current.png)

</iframe>

![Principle of Oxford Nanopore sequencing showing DNA translocation and ionic current changes](../assets/figures/microbenotes-nanopore-sequencing.jpg)

**Figure 5-8. Oxford Nanopore sequencing technology.** (1) A motor protein unwinds double-stranded DNA and threads a single strand through a nanopore embedded in a membrane carrying an ionic current. (2) As each nucleotide passes through the nanopore, it produces a characteristic drop in ionic current that software decodes in real time to determine the DNA sequence. Source: Microbe Notes, [Oxford Nanopore Sequencing](https://microbenotes.com/oxford-nanopore-sequencing/). License: Used with attribution.

**Strengths**:
- **Ultra-long reads**: Can produce reads exceeding 1 million base pairs—the longest of any sequencing technology
- **Real-time analysis**: Data streams in as sequencing happens, allowing immediate analysis
- **Portable devices**: The MinION sequencer is about the size of a USB drive and can sequence anywhere (used in Ebola outbreak monitoring, Antarctic research, even on the International Space Station)
- **No amplification or special preparation**: Can sequence native DNA with minimal processing

**Limitations**:
- **Higher error rate**: Historically 5–10%, though newer base-calling algorithms using machine learning have improved this significantly
- **Less mature technology**: Still rapidly evolving compared to Illumina or PacBio

**When to Use It**:

Nanopore excels in situations requiring rapid results, ultra-long reads, or field sequencing—outbreak monitoring, rapid clinical diagnostics, environmental sampling, resolving extremely complex genomic regions, and research where sample preparation facilities are limited. The T2T project used ultra-long Nanopore reads to span entire repetitive regions and provide scaffolding for the assembly.

---

## Comparing the Technologies

Selecting a sequencing platform requires balancing read length, per-base accuracy, throughput, and cost against the biological question (**Table 5-1**).

**Table 5-1. Comparison of major next-generation sequencing platforms by read length, accuracy, cost, and primary applications.**

| **Platform** | **Read Length** | **Accuracy** | **Cost per Genome** | **Key Strength** | **Best For** |
|--------------|-----------------|--------------|---------------------|------------------|--------------|
| **Illumina** | 150–300 bp | ~99.9% (Q30) | USD 600–1,000 | High throughput, low cost, proven reliability | Routine WGS/WES, variant calling, most clinical applications |
| **PacBio Revio** | 15,000–20,000 bp | ~99.9% (Q30) HiFi | ~USD 500 (list price) | Long reads + high accuracy | Genome assembly, structural variants, repetitive regions |
| **Oxford Nanopore** | Up to >1 million bp | ~95–99% (improving) | Variable | Ultra-long reads, real-time, portable | Complex regions, rapid diagnostics, field sequencing |

---

## How NGS Changed Genetics

### From Gene-by-Gene to Genome-Wide

Before NGS, sequencing a single gene in multiple patients was a major research project. NGS made it routine to sequence all ~20,000 genes (whole-exome sequencing) or the entire 3 billion base pairs (whole-genome sequencing) in thousands of individuals.

NGS also strengthened **genome-wide association studies (GWAS)**, where researchers compare genetic variants across thousands of people with and without a disease to identify risk factors. Most GWAS read a preselected set of variants on low-cost genotyping chips, and genomes sequenced by NGS are used to fill in the variants between them. Diseases like diabetes, heart disease, schizophrenia, and hundreds of others now have known genetic risk variants identified through GWAS.

### The Variant Catalog

NGS enabled systematic cataloging of human genetic variation. The **dbSNP** database now contains over 1.1 billion recorded variants—a comprehensive map of how humans differ genetically. This redefined our concept of genes: rather than viewing genes as fixed sequences, we now understand them as loci with many possible alleles (variant forms).

### Clinical Diagnostics

NGS brought genomic medicine from research to the clinic. Whole-exome sequencing (WES) is now a standard diagnostic tool for rare genetic diseases, successfully identifying the cause in 25–50% of cases. 

A notable early example: in 2010, researchers used WES to identify the cause of Miller syndrome from just four patients: two siblings and two unrelated people. Only one gene, *DHODH*, carried two rare variants in all four. It had never been linked to the disease before. What might have taken decades with traditional methods took months with NGS.

PacBio's long reads have further improved diagnostics by revealing structural variants and mutations in complex genomic regions that short-read sequencing misses.

### Completing the Genome

Perhaps most dramatically, NGS—specifically long-read sequencing from PacBio and Nanopore—finally completed the human genome. The T2T-CHM13 project used these technologies to fill the 8% of the genome the HGP couldn't sequence, resolving centromeres, telomeres, and other highly repetitive regions.

---

## The Economics of Sequencing

One way to appreciate NGS's impact is through the steep decline in sequencing cost over two decades (**Figure 5-9**):

- **2001** (HGP draft): ~USD 300 million per genome
- **2007** (first NGS platforms): ~USD 10 million per genome
- **2010**: ~USD 50,000 per genome
- **2014**: ~USD 1,000 per genome
- **2024**: ~USD 500 per genome (Illumina or PacBio)

![Log-scale NHGRI graph of human genome sequencing cost per genome from 2001 to 2022 compared with Moore's Law](../assets/figures/nhgri-sequencing-cost-2022.jpg)

**Figure 5-9. The cost of sequencing a human genome over time.** Data from the National Human Genome Research Institute (NHGRI) show the rapid decrease in sequencing cost per human genome from 2001 to 2022 (green line) compared with Moore's Law (white line). After 2008, when NGS technologies became widely available, sequencing costs dropped far faster than Moore's Law on this logarithmic scale, where each step down represents a 10-fold cost reduction. Source: National Human Genome Research Institute, [DNA Sequencing Costs: Data](https://www.genome.gov/about-genomics/fact-sheets/DNA-Sequencing-Costs-Data). License: CC0 1.0 (US Government work).

This exponential cost reduction—far faster than the improvement in computer technology (Moore's Law)—transformed genomics from an elite research endeavor to a clinical reality.

---

## Practical Considerations

When you encounter NGS data in research or the clinic, consider:

**What sequencing platform was used?** This determines read length, error characteristics, and what types of variants can be reliably detected.

**What's the coverage depth?** Higher depth (30×+) gives more confidence in variant calls, especially for rare variants or somatic variants in cancer.

**What's the target?** Whole-genome, whole-exome, or targeted panels? Each approach has different coverage patterns and sensitivity.

**What reference genome was used for alignment?** Results aligned to GRCh38 might differ from those using T2T-CHM13 or the pangenome, especially in complex regions.

Understanding these four fundamentals—sequencing platform, coverage depth (typically ≥30× for human WGS with Q30 bases at 99.9% accuracy), target strategy, and reference assembly—turns raw sequencing outputs into interpretable evidence. By replacing serial Sanger reactions with massive parallelization, NGS cut human genome costs from ~USD 300 million to ~USD 500–1,000 while branching into complementary ecosystems: high-throughput Illumina short reads (150–300 bp) for routine clinical and population variant calling, alongside single-molecule PacBio HiFi (~15–20 kb, >99.9% accuracy) and Oxford Nanopore (up to >1 Mb, real-time and portable) long reads that bridge repeats, resolve structural variants, and read native DNA methylation directly (**Figure 5-10**).

![Biophysical sensing mechanisms, raw signal readouts, and read outputs across Illumina, PacBio Revio, and Oxford Nanopore sequencing platforms](../assets/figures/ch05_fig10_ngs_platform_mechanisms.png)

**Figure 5-10. Biophysical sensing mechanisms, raw signal readouts, and read outputs across major NGS platforms.** (a) Illumina optical sequencing by synthesis (SBS): DNA fragments are amplified into clonal PCR clusters on a flat flow cell; fluorescently labeled reversible-terminator nucleotides (A, C, G, T) are incorporated one base per cycle and imaged optically to produce high-throughput 150–300 bp short reads (~99.9% Q30 accuracy; USD 600–1,000 per genome). (b) PacBio Revio single-molecule real-time (SMRT) HiFi sequencing: each SMRT Cell houses 25 million zero-mode waveguides (ZMWs), where a single anchored DNA polymerase repeatedly loops around a native circular SMRTbell template without PCR, emitting real-time fluorescence pulses to yield 15–20 kb HiFi consensus reads (>99.9% Q30 accuracy), direct DNA methylation calls, and ~USD 500 list-price genomes. (c) Oxford Nanopore electrical sequencing: a motor protein unwinds native double-stranded DNA without PCR and threads a single strand through a membrane-embedded nanopore carrying an ionic current; characteristic real-time current step drops (pA) are decoded into ultra-long reads exceeding 1 Mb (~95–99% accuracy, improving) on portable devices such as the USB-sized MinION.

Once a sequencing platform is chosen, the next strategic decision is how much of the genome to sequence—all 3.2 billion bases or only the protein-coding exons—and how to transform raw reads into a filtered variant call set, which we examine in Chapter 6.

