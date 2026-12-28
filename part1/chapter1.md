# Chapter 1. The Human Genome Project

Imagine trying to understand how a car works by only looking at individual parts—a spark plug here, a piston there—without ever seeing the complete engine or having a manual. This was essentially how genetics worked before 1990.

Scientists knew about individual genes. They could identify genes responsible for specific diseases, like the gene for cystic fibrosis or sickle cell anemia. They understood that DNA carried genetic information. But they had no comprehensive map showing where all the genes were located, how many genes humans had, or what most of our DNA actually did.

Each discovery required years of painstaking work to isolate and characterize a single gene. If you wanted to study a new gene, you had to start almost from scratch, using indirect methods to figure out roughly which chromosome it was on, then narrowing down its location bit by bit (**Figure 1-1a**). It was like searching for a specific house in a city without having a map or knowing the address.

The **Human Genome Project (HGP)**, launched in 1990, aimed to change this fundamentally. The goal was audacious: sequence all 3 billion DNA base pairs in the human genome and create a complete reference map that any scientist could use. This would be biology's equivalent of the periodic table in chemistry or the standard model in physics—a foundational resource that would accelerate all future research (**Figure 1-1b**).

![Search for one gene from 24 chromosomes to a single DNA fragment, and the 24 human chromosomes with the positions of six genes](../assets/figures/ch01_fig01_gene_to_genome.png)

**Figure 1-1. A gene found without a map and genes with an address.** (a) Without a map, scientists first asked which chromosome carried the gene (red), then narrowed the search to a region, to overlapping fragments and finally to the gene. (b) The 24 human chromosomes drawn to the same scale, with six genes marked at their positions in the reference genome GRCh38. Once the sequence is known, every gene has an address. *CFTR* is the cystic fibrosis gene and *HBB* the gene behind sickle cell anemia. Changes in the other four cause Huntington's disease (*HTT*), phenylketonuria (*PAH*), Duchenne muscular dystrophy (*DMD*) and inherited or tumor-specific cancers (*TP53*). The red marks are wider than the genes.

---

## What Did the HGP Set Out to Do?

The Human Genome Project had several interconnected goals:

### Sequence the Entire Genome

The primary objective was to determine the exact order of all ~3 billion nucleotides (A, T, G, C) in human DNA (**Figure 1-2a**). This would create a **reference genome**—a standard reference sequence that scientists could use to locate genes, compare individual genomes, and understand genetic variation.

Think of it like creating the first complete, accurate map of an unexplored continent. Once you have that map, every future explorer can use it to navigate, mark new discoveries, and share their findings with others.

### Identify All Human Genes

Scientists wanted to catalog every gene in the human genome. At the time, estimates ranged wildly—some predicted 50,000 genes, others guessed as many as 100,000 (**Figure 1-2b**). The thinking was simple: humans are complex organisms, so we must have many more genes than simpler creatures like worms or flies.

This assumption turned out to be spectacularly wrong—and that surprise taught us something profound about how biology works.

### Develop New Technologies

In 1990, DNA sequencing was slow, expensive, and labor-intensive (**Figure 1-2c**). Sequencing even a small gene could take months. Sequencing 3 billion base pairs with existing technology would have taken centuries and cost billions of dollars.

The HGP needed to drive innovation in sequencing technology, robotics, and computational methods for assembling and analyzing huge amounts of data. This technological push was just as important as the scientific goals.

### Map Genetic Variation

Beyond the reference sequence, the HGP aimed to create genetic and physical maps showing landmarks along chromosomes—like mile markers on a highway. These landmarks, particularly **single-nucleotide polymorphisms (SNPs)**—single-letter DNA differences between individuals—would help scientists link specific genes to diseases or traits (**Figure 1-2d**).

This mapping laid the groundwork for understanding how humans differ genetically, which became crucial for personalized medicine (**Figure 1-2d**).

![Chromosome 7 enlarged to single bases, predicted and counted gene numbers, a sequencing gel next to automated machines, and landmarks with one single-nucleotide polymorphism](../assets/figures/ch01_fig02_hgp_four_goals.png)

**Figure 1-2. The four goals of the Human Genome Project.** (a) A reference sequence gives the order of the bases along every chromosome. Chromosome 7 is enlarged to a short stretch of DNA and then to single letters. (b) Each square stands for 1,000 genes. The blue blocks are two separate predictions. White squares show the range between 20,000 and 25,000. (c) At first, people read the bands of a gel by eye, one lane for each base. Automated machines record the four bases as colored peaks. (d) Flags mark landmarks along a chromosome. At a single-nucleotide polymorphism (SNP), two people carry different letters at the same position. The peaks and the sequences in (d) are examples.

---

## How Did They Do It? The HGP Journey

The HGP was a massive international collaboration involving sequencing centers in the United States, United Kingdom, France, Germany, Japan, China, and other countries. It was originally planned to take 15 years (1990–2005), but technological advances and intense collaboration—plus some competitive pressure—accelerated the timeline significantly.

### Key Milestones

**Early Years (1990–1998): Learning by Doing**

The project didn't jump straight into sequencing human DNA. Instead, scientists first practiced on simpler organisms. They sequenced the genomes of bacteria, yeast, and the roundworm *C. elegans* (completed in 1998)—creatures with much smaller genomes (**Figure 1-3**). These projects served as training exercises, helping researchers refine their methods and develop the computational tools needed to assemble millions of short DNA fragments into complete genome sequences.

The animation below shows how fragments become one sequence. Four copies of the same DNA break at different places, and the pieces lose their order. Once the pieces are read, the only clue left is the letters themselves: when the end of one piece matches the start of another, the two can be joined. A piece from one copy bridges each break in another copy, so the overlaps lead back to a single continuous sequence.

<iframe src="../assets/animations/fragment-assembly.html" title="How overlapping fragments become one reference sequence" loading="lazy" style="display:block;width:100%;height:538px;margin:1.5em 0 1em;border:0">

![How overlapping fragments become one reference sequence](../assets/animations/fragment-assembly.png)

</iframe>

**First Success (1999): Chromosome 22**

In 1999, researchers achieved their first major milestone: a nearly complete sequence of the long arm of human chromosome 22, one of the smallest chromosomes (**Figure 1-3**). This proved that sequencing on the scale of a human chromosome was feasible and provided a test case for the methods that would be used on the rest of the genome.

![Bars comparing the human genome with the genomes of E. coli, yeast and C. elegans and with human chromosome 22](../assets/figures/ch01_fig03_practice_genomes.png)

**Figure 1-3. Genomes sequenced on the way to the human genome.** The upper bar shows human chromosomes 1 to 22 and X end to end. The lower bars are enlarged 30 times, and the scale applies only to them. The year of publication is in parentheses. *C. elegans* was the largest of the practice genomes, and it is still about one thirtieth of the human genome. The part of chromosome 22 read in 1999 (red) covers 33.4 Mb of its long arm. The hatched part, mostly the short arm and the centromere, consists largely of repetitive DNA and was left out. Sizes: [Blattner et al. 1997, Science](https://doi.org/10.1126/science.277.5331.1453); [Goffeau et al. 1996, Science](https://doi.org/10.1126/science.274.5287.546); [*C. elegans* Sequencing Consortium 1998, Science](https://doi.org/10.1126/science.282.5396.2012); [Dunham et al. 1999, Nature](https://doi.org/10.1038/990031).

**The Race (2000): Two Competing Efforts**

By 2000, the public HGP faced an unexpected competitor: **Celera Genomics**, a private company led by Craig Venter. Celera used a different, faster approach called **shotgun sequencing** and claimed it could complete the genome more quickly and cheaply than the public consortium (**Figure 1-4**).

![Side-by-side steps of the public consortium, which mapped large pieces first, and Celera Genomics, which broke the whole genome at once](../assets/figures/ch01_fig04_two_strategies.png)

**Figure 1-4. Two ways to sequence the human genome.** Colors mark regions of the genome. (a) The public consortium cut the genome into large pieces, placed each piece on a map, and broke and joined the pieces one at a time. Neighboring pieces overlap at their ends, and overlaps among the small fragments had to be found only within one piece. (b) Celera broke the whole genome at once and searched for overlaps among all fragments by computer. Dashed boxes show how far each search for overlaps extends. The numbers and lengths of the fragments are schematic. Methods: [International Human Genome Sequencing Consortium 2001, Nature](https://doi.org/10.1038/35057062); [Venter et al. 2001, Science](https://doi.org/10.1126/science.1058040).

This created both rivalry and synergy. In June 2000, both groups announced they had completed "draft" sequences covering roughly 90% of the genome (**Figure 1-5a**). President Bill Clinton, along with British Prime Minister Tony Blair, held a joint press conference celebrating this achievement as a historic moment for humanity.

**Publication (2001): Two Versions**

In February 2001, both the HGP and Celera published their draft sequences—the public consortium in *Nature* and Celera in *Science*. These weren't finished sequences; they contained gaps and errors, particularly in repetitive regions. But they represented enormous progress: for the first time, scientists had a working draft of the entire human genome.

**Completion (2003): The "Finished" Genome**

In April 2003—exactly 50 years after Watson and Crick published the structure of DNA—the HGP announced completion of the human genome sequence. About 99% of the gene-containing portions (called **euchromatic regions**) had been sequenced to high accuracy (**Figure 1-5a**), with an error rate of less than 1 mistake per 100,000 bases (**Figure 1-5b**).

![Two strips of one hundred parts showing the draft and the finished sequence, and one wrong base among 100,000](../assets/figures/ch01_fig05_draft_and_finished.png)

**Figure 1-5. Coverage and accuracy of the draft and the finished sequence.** (a) Each strip is divided into 100 parts and white parts were not read. The draft strip stands for the whole genome, while the finished strip stands for the gene-containing (euchromatic) regions only. The positions of the gaps are schematic. (b) Each small square holds 100 bases, so the block holds 100,000. The gold square is enlarged on the right. One wrong base (red) in the whole block is the upper limit of the error rate of the finished sequence.

This "finished" genome, later refined and released as **GRCh37** (also called hg19) and then **GRCh38** (hg38), became the reference that researchers worldwide would use for the next two decades.

---

## The Big Surprise: Only 20,000 Genes?

One of the HGP's most striking discoveries was how few genes humans actually have. The final count came to approximately **20,000–25,000 protein-coding genes**—fewer than many scientists expected, and not dramatically more than much simpler organisms:

- Humans: ~20,000 genes
- Roundworms (*C. elegans*): ~20,000 genes  
- Fruit flies: ~14,000 genes
- Rice plants: ~40,000 genes

Wait—rice has more genes than humans? How can that be?

This discovery forced scientists to rethink what makes organisms complex (**Figure 1-6a**). Organismal complexity depends far less on gene count than on how those genes are regulated, combined, and expressed. Human genes can produce multiple proteins through processes like **alternative splicing** (where one gene can be read in different ways to make different proteins) (**Figure 1-6b**). Gene regulation—when and where genes are turned on or off—is also far more sophisticated in humans than in simpler organisms (**Figure 1-6c**).

The animation below follows alternative splicing in a real human gene, *CALCA*. Thyroid C cells and sensory neurons copy the same gene into RNA. The C cell joins exons 1, 2, 3 and 4 and makes calcitonin, a hormone that lowers calcium in the blood. The neuron skips exon 4, joins exons 1, 2, 3, 5 and 6, and makes calcitonin gene-related peptide (CGRP), which widens blood vessels.

<iframe src="../assets/animations/one-gene-two-proteins.html" title="How alternative splicing makes two proteins from one gene" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![How alternative splicing makes two proteins from one gene](../assets/animations/one-gene-two-proteins.png)

</iframe>

The HGP also revealed that only about 1.5% of the human genome actually codes for proteins (**Figure 1-6d**). The remaining ~98.5% includes regulatory sequences, structural elements, and repetitive DNA. Much of this **non-coding DNA**, once dismissed as "junk DNA," is now recognized as functionally important for controlling gene expression.

![Gene counts of four species, one gene making two proteins, the same genes active in different cells, and the coding share of the genome](../assets/figures/ch01_fig06_gene_number_and_use.png)

**Figure 1-6. Few genes, used in many ways.** (a) Approximate numbers of protein-coding genes, with humans in red. (b) Boxes are exons. Including or skipping the red exon gives two RNAs and two proteins from one gene. (c) Every cell carries the same genes, but each type of cell uses a different set. Red boxes with wavy lines are genes that are being copied into RNA. The five genes and their activity are examples. (d) The bar is the whole genome divided into 200 parts, and three of them code for protein.

---

## How the HGP Changed Genetics

The Human Genome Project didn't just produce a reference sequence—it fundamentally transformed how biological research is conducted. As geneticist Richard Gibbs observed, *"Its success should be measured by how this project transformed the rules of research, the way of practicing biological discovery, and the ubiquitous digitization of biological science."*

These transformations include:

### From Gene-by-Gene to Genome-Wide Analysis

Before the HGP, genetics meant studying one gene at a time (**Figure 1-7a**). Researchers would spend years isolating and characterizing a single gene. After the HGP, scientists could look at all genes simultaneously. To determine which genes are active in cancer cells versus normal cells, researchers can now compare the expression of all 20,000 genes simultaneously (**Figure 1-7b**). This shift from individual genes to whole-genome analysis opened entirely new research approaches.

### A Common Reference for Comparing Genomes

The reference genome provided a standard coordinate system—like longitude and latitude for the genome. Now when scientists discover a genetic variant associated with a disease, they can specify its exact location: "chromosome 7, position 117,559,593." Other researchers can immediately look up that location, see what genes are nearby, and replicate the finding.

The animation below shows where such an address comes from. Sequences from three people start at different points, so each one counts the same spot with a different number. Laid against the reference, all three share one set of positions, and two of them turn out to lack the same three bases. The position quoted above, 117,559,593 on chromosome 7, is the middle one of the three. It lies in exon 11 of *CFTR*, the cystic fibrosis gene.

<iframe src="../assets/animations/shared-coordinates.html" title="How a shared reference gives a DNA difference one address" loading="lazy" style="display:block;width:100%;height:538px;margin:1.5em 0 1em;border:0">

![How a shared reference gives a DNA difference one address](../assets/animations/shared-coordinates.png)

</iframe>

This standardization accelerated disease gene discovery. Before the HGP, finding a disease gene could take a decade or more. After the HGP, researchers could conduct **genome-wide association studies (GWAS)**, comparing DNA from thousands of people with and without a disease to identify genetic risk factors (**Figure 1-7c**). This has led to discoveries of genetic contributions to diabetes, heart disease, schizophrenia, and countless other conditions (**Figure 1-7d**).

![RNA of one gene in normal and cancer cells, RNA of many genes in the same cells, variant carriers with and without a disease, and association results along the chromosomes](../assets/figures/ch01_fig07_one_gene_to_genome_wide.png)

**Figure 1-7. From one gene to all genes at once.** (a) An experiment on one gene compares two amounts of RNA. (b) Each dot is a gene. Genes on the dashed line are equally active in both kinds of cells, purple dots are more active in cancer cells and blue dots in normal cells. The gene in (a) is one dot among them. (c) A GWAS asks whether a variant is more common in people with a disease than in people without it. (d) The same question is asked at positions along all chromosomes. Each dot is one variant, and a higher dot means stronger evidence. Red dots pass the dashed threshold, *P* = 5 × 10⁻⁸. All values are simulated.

### Technological Revolution

The HGP drove massive improvements in sequencing technology. In 1990, sequencing a single human genome would have cost billions of dollars. The draft sequence announced in 2000 cost about USD 300 million, and by 2003, producing a second human genome would have cost about USD 50 million. Today, thanks to technologies developed after the HGP, sequencing a genome costs less than USD 1,000 and takes just hours (**Figure 1-8**).

This cost reduction, far outpacing Moore's Law (which describes the exponential improvement in computer chips), made genomics practical for both basic research and clinical medicine. Genome sequencing is now used to diagnose rare genetic diseases, guide cancer treatment, and predict drug responses.

![Cost of one human genome from billions of US dollars in 1990 to less than 1,000 today, compared with a line that halves every two years](../assets/figures/ch01_fig08_sequencing_cost.png)

**Figure 1-8. Cost of sequencing one human genome.** Each step on the vertical axis is a tenfold change. The bar at 1990 stands for a cost of billions of US dollars, and the arrow means that the cost today is below 1,000 US dollars. The solid line starts at the middle of that bar, joins the values given in the text and does not show the changes from year to year. The dashed line starts at the 2003 value and halves every two years, the pace usually quoted for Moore's Law. The shaded area is the gap between the two.

### Open Data Sharing: The Bermuda Principles

Perhaps the HGP's most important legacy was establishing a culture of open data sharing in genomics. In 1996, project leaders met in Bermuda and agreed that all sequence data would be released publicly within 24 hours of generation—no patents, no paywalls, no waiting for publication.

This was revolutionary. In most scientific fields, researchers guard their data until they publish papers (**Figure 1-9a**). The **Bermuda Principles** established a different model: the genome belongs to everyone, and its sequence should be freely available to accelerate discoveries (**Figure 1-9b**).

![Data kept in one laboratory until a paper is published, and data sent to a public database within 24 hours and used by many laboratories](../assets/figures/ch01_fig09_bermuda_principles.png)

**Figure 1-9. Two ways to handle new sequence data.** Blue strips are sequence data. (a) In most fields, data build up inside one laboratory, and others see them only after the paper appears. (b) Under the Bermuda Principles, new sequence goes to a public database within 24 hours, so other laboratories can use it while the project is still running. The line from the database shows time passing, and each blue dot is a moment when laboratories take the data. The time axis is schematic.

This open-access approach became a hallmark of modern genomics, influencing projects like the 1000 Genomes Project, the Cancer Genome Atlas, and the Telomere-to-Telomere consortium that produced T2T-CHM13.

---

## What the HGP Couldn't Do: The 8% That Remained

Despite its achievements, the HGP left significant gaps. About 8% of the genome—roughly 240 million base pairs—remained unsequenced or poorly sequenced (**Figure 1-10a**). These gaps occurred mainly in highly repetitive regions (**Figure 1-10b**):

- **Centromeres**: The repetitive DNA at chromosome centers
- **Telomeres**: The repetitive caps at chromosome ends  
- **Ribosomal DNA arrays**: Hundreds of copies of genes needed for making ribosomes
- **Segmental duplications**: Large blocks of nearly identical DNA

![The 24 chromosomes with centromeres, telomeres, ribosomal DNA and segmental duplications marked, and the structure of each kind of repeat](../assets/figures/ch01_fig10_missing_8_percent.png)

**Figure 1-10. Where the missing 8% lies and how it is built.** (a) Regions that were missing or poorly read in 2003. Ribosomal DNA lies on the short arms of chromosomes 13, 14, 15, 21 and 22. Only some of the segmental duplications are marked, and all marks are larger than the real regions. (b) Structure of the four kinds of repeats, not to scale. In a centromere, short units follow one another. A telomere repeats TTAGGG. Each ribosomal DNA unit carries three genes for ribosomal RNA of different lengths (boxes) and a spacer (line). A segmental duplication is a large block that appears in two or more places. Structures: [Nurk et al. 2022, Science](https://doi.org/10.1126/science.abj6987).

These regions aren't genetic "junk." Centromeres are essential for cell division. Variations in ribosomal DNA copy number may affect protein synthesis and health. Segmental duplications are hotspots for genetic variation and disease-causing mutations.

The HGP's sequencing technology—Sanger sequencing, which read DNA only several hundred bases at a time—couldn't reliably distinguish between nearly identical repeats (**Figure 1-11a**). It's like trying to assemble a book where several pages are identical—you know those pages exist, but you can't tell where each one goes.

These limitations were addressed two decades later by the Telomere-to-Telomere project, which used long-read sequencing and the CHM13 cell line to finally complete these challenging regions, producing the first truly gapless human genome in 2022 (**Figure 1-11b**).

![A short read that fits six repeat copies and leaves a gap, and long reads that cross all six copies between unique sequences](../assets/figures/ch01_fig11_short_and_long_reads.png)

**Figure 1-11. Why repeats need long reads.** (a) A read shorter than the repeat fits every copy equally well, so its true position is unknown. Reads can be placed only in the unique sequence on each side, and a gap remains between them. (b) A long read carries unique sequence from both sides. It therefore shows how many copies lie between them and in what order. The number and length of the copies are schematic.

---

## Timeline at a Glance

The trajectory from early model-organism pilots to the gapless T2T-CHM13 assembly spans more than three decades of coordinated technical advances (**Table 1-1**).

**Table 1-1. Key milestones in human reference genome sequencing from 1990 to 2022.**

| **Year** | **Milestone** |
|----------|---------------|
| 1990 | Human Genome Project officially launches with 15-year timeline |
| 1995–1998 | Practice sequencing: model organism genomes completed (*E. coli*, yeast, *C. elegans*) |
| 1999 | First human chromosome sequenced (long arm of chromosome 22) |
| 2000 | Draft genome announced by both public HGP and private Celera Genomics (~90% coverage) |
| 2001 | Draft sequences published in *Nature* and *Science* |
| 2003 | "Finished" sequence released: 99% of gene-containing regions sequenced with <1/100,000 error rate |
| 2004 | Paper on the finished sequence estimates only 20,000–25,000 protein-coding genes |
| 2003–2013 | Reference genome refined (GRCh37/hg19, then GRCh38/hg38), but ~8% gaps remain |
| 2022 | T2T-CHM13 completes the remaining gaps, producing first truly gapless human genome |

---

## The Foundation for Everything That Followed

The Human Genome Project created the foundational ~3 billion bp coordinate system for modern genetics, shifting the field from studying isolated genes to performing genome-wide analyses across thousands of individuals. Every genetic discovery since 2003—from population-scale genome-wide association studies (GWAS) to clinical rare-disease diagnostics and precision oncology—builds on that shared reference and on the dramatic sequencing cost declines that HGP-era innovation set in motion.

Equally lasting were its conceptual and cultural legacies. Discovering that only ~1.5% of human DNA encodes roughly 20,000–25,000 protein-coding genes demonstrated that human biological complexity stems heavily from alternative splicing and intricate regulatory networks rather than raw gene count. At the same time, the Bermuda Principles established rapid 24-hour public data release as the norm for large-scale genomics, cementing the human genome as an open resource shared worldwide.

Yet the 2003 assembly left roughly 8% (~240 Mb) of highly repetitive DNA—centromeres, telomeres, ribosomal DNA arrays, and segmental duplications—beyond the reach of Sanger read lengths. Closing those final gaps required a new generation of long-read sequencing technologies and assembly strategies, which became the mission of the Telomere-to-Telomere Consortium explored in Chapter 2.