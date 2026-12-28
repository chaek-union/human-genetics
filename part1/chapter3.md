# Chapter 3. The CHM13 Cell Line

To understand why the T2T project used the CHM13 cell line, we need to understand a fundamental challenge in genome sequencing: **heterozygosity**. 

In a typical human genome, you inherit one set of chromosomes from your mother and another from your father. These two sets are similar but not identical—they differ at millions of positions, creating what we call **heterozygous variants**. For most of the genome, this isn't a problem. But in highly repetitive regions like centromeres or ribosomal DNA arrays, these small differences create a serious headache for genome assembly.

Here's why: when you sequence DNA, you break it into millions of fragments and then use computers to reassemble them, like putting together a jigsaw puzzle. If you have two slightly different copies of a repetitive region—one from mom, one from dad—the computer can't always tell which fragments belong to which copy. Should this read go with the maternal chromosome or the paternal one? In repetitive regions where the same sequence appears dozens or hundreds of times, this ambiguity makes accurate assembly nearly impossible.

The earlier human reference genome, GRCh38, was constructed from **bacterial artificial chromosomes (BACs)**—large pieces of DNA (100–200 kb) cloned into bacteria and then sequenced using Sanger technology (**Figure 3-1a**). These BACs were opportunistically assembled from multiple individuals, creating a **mosaic of haplotypes** (different genetic variants from different people) (**Figure 3-1b**). This approach resulted in about **151 million base pairs of unknown sequence (gaps)** (**Figure 3-1c**), mostly in repetitive regions where the heterozygous variants and structural differences between individuals made assembly too complex with available technology.

![DNA of several people cloned in bacteria and read by Sanger sequencing, the mosaic GRCh38 beside T2T-CHM13, and the amount of unknown sequence in each](../assets/figures/ch03_fig01_mosaic_reference.png)

**Figure 3-1. A reference genome pieced together from several people.** (a) Each color is the DNA of one person. The DNA was cut into large pieces, and each piece was put into a circular DNA (gray) that bacteria copy. The pieces were then read with Sanger sequencing. (b) GRCh38 joins pieces from different people, so its color changes along the chromosome. Hatched parts are gaps. T2T-CHM13 has one color because its DNA comes from one source. The number of people and the positions of pieces and gaps are schematic. (c) Unknown sequence in the two reference genomes.

The T2T Consortium needed a different approach. They needed DNA where both chromosome copies were identical—eliminating the confusion caused by heterozygous variants (**Figure 3-2**). That's where CHM13 comes in.

![Reads sorted by one differing base, reads from a repeat that cannot be sorted, and an assembly path that forks at two places into four possible sequences](../assets/figures/ch03_fig02_heterozygosity.png)

**Figure 3-2. How two different copies break an assembly.** Blue marks the copy from the mother and gold the copy from the father. (a) Outside repeats, a base that differs between the two copies (boxed) shows which copy a read comes from. (b) Gray arrows are repeat units with the same sequence, and light blue parts are unique sequence. Reads that lie inside the repeat (dashed boxes) fit many units on both copies, so the assembly has a gap there. (c) Light blue parts are the same in both copies. The path forks wherever the two copies differ. Two such places give four possible sequences, and only two of them exist in this person. Sequences and lengths are examples.

---

## What Is a Complete Hydatidiform Mole?

The CHM13 cell line comes from a rare biological phenomenon called a **complete hydatidiform mole (CHM)**. To understand what this is, let's compare normal fertilization with complete hydatidiform mole formation (**Figure 3-3**).

### Normal Fertilization vs CHM Formation

![An egg and a sperm that give two different chromosome sets, an empty egg and a sperm that give two identical sets, and the sex chromosomes of three kinds of moles](../assets/figures/ch03_fig03_mole.png)

**Figure 3-3. Normal fertilization and a complete hydatidiform mole.** Three of the 23 chromosomes are drawn for each set. Blue chromosomes come from the mother and gold ones from the father. (a) In normal fertilization, the egg and the sperm each bring one set. (b) The empty egg has lost its nucleus. The sperm brings the only set, and this set is copied once. (c) One sperm with an X gives 46,XX, the karyotype of CHM13. One sperm with a Y would give 46,YY, which is presumed not to be viable. Two sperm (gold and pink) can enter the same empty egg and give 46,XY, and these two sets differ. Only the sex chromosomes are drawn.

### Normal Fertilization

When a sperm fertilizes an egg, the resulting cell—the zygote—has 46 chromosomes: 23 from the mother (in the egg) and 23 from the father (in the sperm). Each chromosome from mom pairs with the corresponding chromosome from dad (chromosome 1 from mom with chromosome 1 from dad, and so on). This creates a **diploid** genome with two versions of every chromosome (**Figure 3-3a**).

Because mom and dad have different genetic variants, these chromosome pairs aren't identical. You might inherit brown-eye variants from dad and blue-eye variants from mom. At the DNA sequence level, humans typically differ at about **1 in every 1,000 base pairs** (0.1% of the genome), which translates to approximately **3 million heterozygous variants** between the two chromosome sets in a diploid genome. This genetic diversity is normal and healthy—it's why siblings look similar but not identical.

### What Happens in a Complete Hydatidiform Mole

A complete hydatidiform mole occurs when something goes wrong during fertilization. The egg loses its nucleus (and therefore all maternal nuclear DNA), leaving essentially an empty egg with cytoplasm but no nuclear genetic material. When a sperm fertilizes this empty egg, there's only paternal DNA in the nucleus. 

To compensate for the missing maternal contribution, **the sperm's DNA duplicates itself** through a process called **endoreduplication**. The single set of 23 paternal chromosomes replicates to create 46 chromosomes—but they're all identical copies from the father (**Figure 3-3b**).

The result is a cell with 46 chromosomes—a normal number—but all of them are identical copies from the father. There are two copies of dad's chromosome 1, two copies of dad's chromosome 2, and so on. **There is no maternal nuclear DNA at all.**

The animation below follows one stretch of chromosome 15 through both events. In fertilization, the two copies come from two parents, and one base differs. In the empty egg, the sperm's DNA opens and each strand is paired base by base, so the second copy matches the first.

<iframe src="../assets/animations/mole-genome.html" title="How a complete hydatidiform mole gets two identical chromosome sets" loading="lazy" style="display:block;width:100%;height:585px;margin:1.5em 0 1em;border:0">

![How a complete hydatidiform mole gets two identical chromosome sets](../assets/animations/mole-genome.png)

</iframe>

In most cases, complete hydatidiform moles have a **46,XX karyotype** because a single sperm carrying an X chromosome duplicated its DNA. If the sperm carries a Y instead, duplication gives YY, which is presumed not to be viable—human cells need at least one X chromosome to survive. About 10% of complete moles have a 46,XY karyotype. These form when two sperm, one carrying X and one carrying Y, fertilize the same empty egg, so their two chromosome sets are not identical (**Figure 3-3c**).

CHM13 has a **46,XX karyotype**, with all chromosomes derived from a single father's genome.

### Understanding "Functionally Haploid"

This creates what geneticists call a **functionally haploid** genome. Comparing true haploid gametes, normal diploid somatic cells, and CHM13 clarifies what this term means for genome assembly (**Figure 3-4**; **Table 3-1**).

![Chromosomes, an example sequence, the number of differences and the assembly path in a sperm or egg, a typical cell and CHM13](../assets/figures/ch03_fig04_functionally_haploid.png)

**Figure 3-4. What "functionally haploid" means.** (a) A sperm or an egg has one copy of each chromosome. (b) A typical cell has a copy from the mother (blue) and a copy from the father (gold), and the two differ at about 3 million positions. The assembly path splits at each difference. (c) CHM13 also has 46 chromosomes, but both copies come from the father and are nearly identical, so one path is enough. The cells in (b) and (c) are drawn with two X chromosomes. The sequences are examples.

**Table 3-1. Chromosome complement, sequence identity, and heterozygosity across true haploid, diploid, and functionally haploid genomes.**

| Term | Number of Chromosomes | Are They Identical? | Heterozygous Variants | Example |
|------|----------------------|---------------------|----------------------|---------|
| **True Haploid** | 23 (one copy of each) | N/A (only one copy) | 0 (no pairs to compare) | Sperm, Egg |
| **Diploid (Normal)** | 46 (two copies of each) | **No** (maternal ≠ paternal) | ~3 million | You, Me, Most People |
| **Functionally Haploid (CHM13)** | 46 (two copies of each) | **Yes** (both from duplicated paternal DNA) | ~Few thousand (<0.01%) | CHM13 |

"**Functionally haploid**" means that even though there are two copies of each chromosome (making it diploid in chromosome number), both copies are nearly identical—so it behaves like a haploid genome for sequencing purposes. There are almost no heterozygous variants to complicate assembly.

### Nearly Uniform Homozygosity

It's important to note that CHM13 is not *perfectly* homozygous—no biological system is perfect. When scientists sequenced CHM13, they found:

- **A few thousand heterozygous variants** scattered across the genome (**Figure 3-5a**)
- **One megabase-scale heterozygous deletion** within the rDNA array on chromosome 15 (**Figure 3-5b**)

These likely arose from (**Figure 3-5c**):
- Rare errors during the endoreduplication process that created the mole
- Somatic variants that occurred as the cell line was cultured

However, these variants represent **less than 0.01% of the genome**. For comparison:
- Normal diploid genome: ~3 million heterozygous variants
- CHM13: ~few thousand heterozygous variants
- **Reduction in heterozygosity**: about 99.9%

![Counts of heterozygous variants in a typical genome and CHM13, a deletion in one ribosomal DNA array of chromosome 15, and two ways in which a difference can arise](../assets/figures/ch03_fig05_remaining_differences.png)

**Figure 3-5. The differences that remain in CHM13.** (a) Each square is 1,000 heterozygous variants. The 3,000 squares on the left stand for about 3 million. The three squares on the right stand for a few thousand. (b) The two copies of chromosome 15 in CHM13. One copy lacks a megabase-scale part of its ribosomal DNA array (red). The number of units and the place of the deletion are schematic. (c) Two likely origins of the differences. An error (red band) can arise when the single set of chromosomes is copied, or later in one cell while the cell line grows.

So while CHM13 isn't perfectly homozygous, it's close enough—it has about 99.9% fewer heterozygous variants than a typical diploid genome, which was exactly what the T2T project needed to resolve repetitive regions, while karyotyping confirmed an intact 46,XX chromosome complement (**Figure 3-6**).

![Spectral karyotyping and G-banding confirming the normal 46,XX karyotype of CHM13](../assets/figures/Miga2020-Nature-ExtFig1.png)

**Figure 3-6. Karyotyping of CHM13.** Two independent chromosome analyses confirm structural integrity: (a) spectral karyotyping (SKY), where each chromosome type is labeled with a different fluorescent color, and (b) G-banding, which reveals chromosome structure through staining patterns. Both confirm that CHM13 has a normal 46,XX karyotype with no structural abnormalities such as translocations, deletions, or duplications. Source: Miga, K. H. et al. (2020). Telomere-to-telomere assembly of a complete human X chromosome. *Nature*, 585:79–84 ([DOI](https://doi.org/10.1038/s41586-020-2547-7)). License: CC BY 4.0.

### Why This Is Perfect for Sequencing

Because both chromosome copies in CHM13 are nearly identical, there are virtually no heterozygous variants to confuse the assembly process. When sequencing reads come from a repetitive region, the computer doesn't have to distinguish which chromosome copy they belong to—they're essentially the same either way.

Think of it this way: imagine you're assembling two jigsaw puzzles simultaneously. 

**In a normal diploid genome**: You have pieces from two similar but not identical puzzles mixed together—some pieces fit only in puzzle A, some only in puzzle B, and in repetitive regions (like a solid blue sky in both puzzles), many pieces might fit in either puzzle. The assembler must figure out which pieces belong to which puzzle, which becomes nearly impossible when you have hundreds of nearly identical pieces.

**In CHM13**: Both puzzles are essentially identical, so it doesn't matter which piece goes where—they fit the same pattern. This makes the assembly dramatically simpler, especially for the repetitive regions that plagued earlier sequencing efforts.

The animation below shows the same problem with sequencing reads. The assembler adds one repeat unit at a time by looking for a read that overlaps the end of the sequence. Where the two parental copies differ, two reads fit and the sequence forks. After two such places there are four possible sequences, and two of them do not exist in this person (**Figure 3-2c**). The two copies in CHM13 match, so the reads join into one sequence.

<iframe src="../assets/animations/two-copies-fork.html" title="Why two different chromosome copies make an assembly fork" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![Why two different chromosome copies make an assembly fork](../assets/animations/two-copies-fork.png)

</iframe>

This advantage is **critical** for regions like centromeres, where a 2 kb repeat might be copied 1,400 times. In a diploid genome, if mom's centromere has 1,387 copies and dad's has 1,421 copies, with slight sequence variations between them, the assembler faces an impossible task of separating and reconstructing both (**Figure 3-7a**). In CHM13, both copies have exactly the same number of repeats with virtually identical sequences (**Figure 3-7b**).

![Reads from two centromere arrays of different lengths that cannot all be sorted, and reads from the two matching arrays of CHM13 that join into one sequence](../assets/figures/ch03_fig07_centromere_arrays.png)

**Figure 3-7. Assembling a centromere with two different copies or two matching copies.** Each arrow is one repeat unit of about 2 kb. The red, purple, green and navy arrows are units with a rare difference in sequence. (a) In the example from the text, the two arrays differ in the number of copies and in some units. A read can be sorted only if it contains a unit that differs between the arrays (red, purple or navy). The green unit is present in both arrays, so it does not help. Dashed boxes with a question mark are reads that cannot be sorted. (b) In CHM13, both arrays have the same units in the same order. Every read fits both arrays, and overlapping reads join into one sequence. The 24 units and the positions of the unusual units are schematic.

---

## The hTERT Modification: Making Cells Immortal

The full name of the cell line is **CHM13hTERT**. The "hTERT" part refers to a genetic modification that was added to make the cells **immortal**—capable of dividing indefinitely in culture.

### The Telomere Problem

Normal human cells can only divide a limited number of times—typically **40 to 60 divisions** (known as the **Hayflick limit**)—before they stop. This limit exists because of structures called **telomeres**, which are repetitive DNA sequences (TTAGGG repeated thousands of times) that cap the ends of chromosomes, like the plastic tips on shoelaces (**Figure 3-8a**).

Every time a cell divides and copies its DNA, the telomeres get slightly shorter. This happens because of the **end-replication problem**: the DNA copying machinery (DNA polymerase) can't fully replicate the very ends of linear chromosomes. Each cell division results in the loss of approximately **50–200 base pairs** from the telomeres (**Figure 3-8b**).

Eventually, after many divisions, telomeres become so short that the cell recognizes them as damaged DNA and stops dividing—a state called **senescence** (cellular aging) (**Figure 3-8c**). If cells try to divide past this point, they can undergo programmed cell death (apoptosis).

![A chromosome with telomeres of repeated TTAGGG, the loss of the last primer at a chromosome end, and telomere length falling until cell division stops](../assets/figures/ch03_fig08_telomere_shortening.png)

**Figure 3-8. Why telomeres get shorter.** (a) Telomeres (red) cap both ends of a chromosome. They are drawn larger than they are. (b) One end of a chromosome, with telomere repeats in red, the rest of the chromosome in light blue and the newly made strand in green. DNA polymerase needs a primer (purple) to start. When the last primer is removed, nothing fills its place. In the next division, the shorter strand is copied, and the chromosome has lost 50–200 bp. The lost part is drawn larger than it is. (c) Telomeres shorten at each division until the cell stops dividing. The shaded range is the Hayflick limit of 40–60 divisions. The line is a schematic example that stops after 50 divisions.

This built-in limit is actually a **protective mechanism** that prevents damaged cells from dividing uncontrollably and potentially becoming cancerous. But for research purposes, it's a problem. If you're trying to grow cells for extensive sequencing experiments that require billions of cells over multiple years, you need a large, consistent supply of cells with identical DNA. Running out of cells halfway through your project isn't an option.

### Enter Telomerase

The solution is an enzyme called **telomerase**, which adds new TTAGGG repeats to telomeres, compensating for the bases lost during each cell division and preventing telomere shortening.

Telomerase consists of two key components:
- **TERT (Telomerase Reverse Transcriptase)**: The catalytic protein that adds DNA repeats
- **TERC (Telomerase RNA Component)**: An RNA template that specifies the TTAGGG sequence (**Figure 3-9a**)

Telomerase is naturally active in:
- **Germ cells** (cells that give rise to sperm and eggs): Need to divide many times and pass on full-length telomeres to offspring
- **Stem cells**: Need to replenish tissues throughout life
- **Some highly proliferative tissues**: Such as cells in the bone marrow or gut lining

But telomerase is **turned off in most adult somatic cells** (**Figure 3-9b**), which is why they have limited lifespans and eventually senesce.

Importantly, approximately **85–95% of cancer cells reactivate telomerase**, allowing them to divide without limit—one key reason tumors can grow indefinitely. The remaining 5–15% of cancers use an alternative mechanism called ALT (Alternative Lengthening of Telomeres) (**Figure 3-9b**).

### The *TERT* Gene

The CHM13 cells were genetically modified to express **human telomerase reverse transcriptase (hTERT)**, the key catalytic component of telomerase. This modification was done by introducing the *TERT* gene into the cells using a viral vector, causing the cells to produce telomerase continuously (**Figure 3-9c**).

This modification makes the cells **immortal**—they can divide indefinitely while maintaining stable telomeres and consistent DNA. Critically, **the hTERT modification only affects telomere maintenance**; apart from the added gene, it doesn't change the sequence of the 23 different chromosomes (22 autosomes + X) that the T2T project was trying to sequence.

![Telomerase adding six bases with its RNA template, cells with and without active telomerase, and CHM13 cells that receive the TERT gene from a virus](../assets/figures/ch03_fig09_telomerase.png)

**Figure 3-9. How telomerase keeps telomeres long.** (a) Telomerase consists of the protein TERT (green) and the RNA TERC. The RNA pairs with the 3′ end of the telomere and serves as the template for six new bases (red box). (b) Telomeres are drawn in red. Telomerase is active in the cells of the upper row, but it is off in most other cells of an adult. The bar shows how cancers keep their telomeres. The hatched part is the uncertainty between the two published ranges. (c) A viral vector carried the *TERT* gene into CHM13 cells. The green band is the added gene, and its position is schematic. The chromosomes are drawn as one pair.

The animation below follows the end of one chromosome. Each time the DNA is copied, the last stretch of the new strand cannot be filled in, and after about 50 divisions the cell stops. In a cell with hTERT, telomerase uses its RNA template to add bases to the end, so the telomere keeps its length and the cell goes on dividing.

<iframe src="../assets/animations/telomere-hTERT.html" title="Why telomeres shorten at every division and how hTERT keeps them long" loading="lazy" style="display:block;width:100%;height:585px;margin:1.5em 0 1em;border:0">

![Why telomeres shorten at every division and how hTERT keeps them long](../assets/animations/telomere-hTERT.png)

</iframe>

For the T2T project, this meant:
- Researchers could grow as many CHM13 cells as needed over the multi-year project
- They could extract large quantities of identical DNA for multiple rounds of sequencing
- The cells remain **genetically stable** through many passages
- The DNA sequenced at the beginning of the project matches the DNA sequenced years later

The CHM13 cells were first cultured in the early 2000s from a complete hydatidiform mole. They were then immortalized with hTERT, which later made the line available for research projects like T2T.

---

## Genetic Stability and Quality Control

One major concern when using any cell line for reference genome sequencing is **genetic stability**. Cells grown in culture for many generations can accumulate mutations, chromosomal rearrangements, or other changes that would compromise the reference genome.

The T2T Consortium performed extensive quality control to ensure CHM13's stability:

### Karyotype Analysis

**G-banding** and **spectral karyotyping (SKY)** were performed to visualize all 46 chromosomes and check for:
- Correct chromosome number (should be 46)
- Proper chromosome structure (no translocations, deletions, or duplications)
- No evidence of aneuploidy (extra or missing chromosomes) (**Figure 3-10a**)

Results confirmed a **normal, stable 46,XX karyotype** with no observable chromosomal abnormalities (**Figure 3-6**; [Miga et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2547-7)).

### Sequence-Level Validation

The assembly itself provided evidence of genetic stability:
- **Uniform read coverage** across all chromosomes (no large deletions or duplications) (**Figure 3-10b**)
- **Low heterozygosity** confirmed throughout the genome (~few thousand variants, as expected)
- **Consistent sequence quality** across multiple sequencing runs over several years

![Karyotypes of CHM13 and an unstable cell line, and the number of chromosome copies calculated from read depth in both](../assets/figures/ch03_fig10_quality_checks.png)

**Figure 3-10. Two checks for changes in a cell line.** Both panels compare CHM13 with an invented unstable cell line. (a) A karyotype shows the number and the shape of the chromosomes. The unstable line has one extra chromosome 8 (red), has lost one chromosome 13 and has exchanged parts between chromosomes 3 and 5 (green and purple). (b) Each dot is the number of copies calculated from the reads in one stretch of the genome. Red dots depart from two copies. Read depth shows the extra and the missing chromosome, but not the exchange. The dots are simulated.

### Why These Checks Matter

Unlike cancer cell lines (which also divide indefinitely through telomerase or ALT), CHM13hTERT maintains:
- **Normal chromosome structure**: No translocations or aneuploidy
- **Genetic stability**: Minimal mutations accumulating over time
- **Reproducible results**: The same DNA sequence across multiple years and experiments

This stability is crucial for creating a reference genome. If the cells were accumulating mutations or chromosomal changes, the reference would be unreliable.

---

## Ancestry and Genetic Background

The CHM13 genome doesn't represent all of humanity—it comes from a single source of DNA (one father's duplicated genome). Genetic ancestry analysis was performed using **maximum likelihood admixture analysis** to understand the genetic background of CHM13 (**Figure 3-11**).

![Maximum likelihood admixture analysis showing predominantly European ancestry of CHM13](../assets/figures/Miga2020-Nature-ExtFig2.png)

**Figure 3-11. Genetic ancestry analysis of CHM13.** Maximum likelihood admixture analysis for (a) K = 6 and (b) K = 9 ancestral components reveals that the CHM13 cell line has predominantly European ancestry, with smaller contributions from other ancestral populations. This ancestry information is important for understanding potential biases in using CHM13 as a reference genome and for comparative genomic studies across diverse human populations. Source: Miga, K. H. et al. (2020). Telomere-to-telomere assembly of a complete human X chromosome. *Nature*, 585:79–84 ([DOI](https://doi.org/10.1038/s41586-020-2547-7)). License: CC BY 4.0.

The analysis revealed:
- **Primarily European ancestry** (the majority of the genome)
- **Small amounts of admixture**: Possible South Asian, East Asian, or Native American ancestry
- **Traces of Neanderthal DNA**: Like most non-African modern humans, CHM13 carries approximately **1–2% Neanderthal DNA**, inherited from interbreeding that occurred roughly 50,000–60,000 years ago

### Does Ancestry Matter?

For the **T2T project's goals**, the specific ancestry of CHM13 doesn't significantly limit its usefulness. Here's why:

**What matters about CHM13**:
- **Lack of heterozygosity** → enables complete assembly of repetitive regions
- **Complete structural template** → shows where everything is located
- **Gap-free reference** → resolves previously unsequenced regions

**What doesn't matter as much**:
- **Specific genetic variants** → these vary between individuals anyway
- **Population-specific alleles** → the pangenome captures these
- **Ancestry composition** → any single genome has limitations

Think of it like creating the first complete map of a city's streets. It doesn't matter who drew the map or where the cartographer came from—what matters is that now we can see all the streets, buildings, and landmarks that were previously unmapped. Once we have that complete map, we can study how traffic patterns (genetic variants) differ in different neighborhoods (populations).

The key advantage of CHM13 isn't its specific genetic variants, but rather its **homozygous structure**, which enabled complete assembly of complex repetitive regions. Once you have that complete structural map, you can study how different variants exist in different populations—which is exactly what the **Human Pangenome Reference Consortium (HPRC)** is doing.

**Important context**: The limitation isn't CHM13's European ancestry specifically, but rather that *any single genome* can't represent all of humanity. Even if we had chosen a complete genome from an African, Asian, or South American individual, it still wouldn't capture human diversity. That's why we need pangenome references.

---

## Why CHM13 Specifically?

You might wonder: if complete hydatidiform moles create homozygous genomes, why not use any CHM cell line? Why CHM13 specifically?

Several factors made CHM13 the ideal choice:

### Availability and Characterization
CHM13 was already well-characterized and available to researchers. It had been used in previous genomics studies, including:
- Segmental duplication analysis
- As a benchmark for variant calling, combined with a second mole cell line (CHM1) to imitate a diploid genome
- Validating assembly methods

### Karyotype Stability
Unlike some cell lines that accumulate chromosomal abnormalities in culture, CHM13 maintained a **stable, normal 46,XX karyotype**. This stability is unusual and valuable.

### Favorable Karyotype (46,XX)
Having two X chromosomes (rather than XY) meant the project could immediately work on completing the X chromosome, which:
- Had been extensively studied
- Was chosen as the first target (completed in 2020)
- Provided proof of concept for the methods

### Successful hTERT Immortalization
The hTERT modification worked well in this line, ensuring:
- Unlimited cell availability
- Genetic stability despite unlimited passages
- No chromosomal abnormalities from the immortalization

### High-Quality DNA
CHM13 cells produce **high-quality, high-molecular-weight DNA** suitable for:
- Ultra-long-read Nanopore sequencing (reads >100 kb, with some >1 Mb)
- PacBio HiFi sequencing
- Multiple complementary technologies

### Community Support
By 2017, when the T2T project began seriously, CHM13 was already:
- Used by multiple research groups
- Used to patch gaps in the human reference genome
- Well-documented with shared protocols

Other CHM cell lines exist, but CHM13 had the right combination of properties, existing characterization, stability, and research community support to serve as the foundation for the T2T project.

---

## Why CHM13 Made T2T Possible

Let's bring all these pieces together. The T2T Consortium needed to sequence regions that had defeated earlier efforts—centromeres (multi-megabase satellite arrays), ribosomal DNA arrays (hundreds of tandem repeats), segmental duplications (>90% sequence identity), and heterochromatic regions like Yq12 (>30 Mb of satellites). These regions are highly repetitive, and in a normal diploid genome, small differences between the two chromosome copies make accurate assembly nearly impossible.

The **CHM13hTERT cell line** solved this problem through three key features:

### Functionally Haploid Genome
Both chromosome copies are nearly identical (duplicated paternal DNA), eliminating about 99.9% of the heterozygous variants that confuse assembly algorithms in repetitive regions. This single feature enabled assembly of:
- All 23 centromeres completely (active arrays from about 340 kb to 4.8 Mb)
- Short arms of acrocentric chromosomes (66.1 Mb total)
- Complex segmental duplications (6.61% of genome vs 5.00% in GRCh38)
- Y chromosome heterochromatin (>30 Mb, added from HG002 in v2.0)

The few thousand remaining heterozygous variants (<0.01% of genome) were manageable compared to the ~3 million variants in a normal diploid genome.

### Immortalized Cells
The hTERT modification allows unlimited cell division, providing a consistent, stable supply of DNA for extensive sequencing. The T2T project required enormous amounts of high-quality DNA (**Figure 3-12a**):
- **30× PacBio HiFi sequencing** (~20 kb reads, high accuracy)
- **120× Oxford Nanopore ultra-long-read sequencing** (>100 kb reads, up to 1+ Mb)
- **100× Illumina short-read sequencing** (for polishing)
- **Additional data**: Hi-C (chromatin conformation), Bionano optical mapping (physical map), Strand-seq (detecting inversions)

Generating this much data across multiple technologies over several years required a cell line that could provide unlimited, consistent DNA—which CHM13hTERT delivered (**Figure 3-12b**).

![Read depth of three data sets from CHM13, and a timeline from the first culture of the cells to the complete genome](../assets/figures/ch03_fig12_data_and_time.png)

**Figure 3-12. Sequencing the same cells for years.** (a) The height of each block is the average number of reads that cover one position of the genome. Lines are simulated reads. The lengths of the Illumina reads are not to scale, because these reads are too short to draw. (b) The years in which CHM13 cells were grown and sequenced. White circles mark the first culture in the early 2000s and the start of the T2T project in 2017. Red circles mark the complete X chromosome in 2020 and the complete genome T2T-CHM13 in 2022.

### Genetic Stability
Karyotype analysis confirmed a **normal 46,XX chromosome structure** with no abnormalities, ensuring the cells remain stable through many passages. Unlike some cancer cell lines (which also divide indefinitely), CHM13hTERT maintains:
- Normal chromosome number
- No translocations or large structural variants
- Minimal accumulation of mutations over time

This stability was critical for generating consistent data across the entire multi-year project timeline.

When combined with advanced long-read sequencing technologies and innovative computational methods (marker-assisted polishing, string graph assembly), CHM13's unique properties enabled the first complete human genome assembly—**all 3.055 billion base pairs with no gaps**, covering the 22 autosomes and the X chromosome. The Y chromosome was added later from a different genome (HG002, a male genome commonly used for benchmarking) to create T2T-CHM13v2.0.

This achievement wouldn't have been possible with DNA from a typical diploid individual. Even with today's best long-read technologies, assembling a diploid human genome to telomere-to-telomere completeness remains challenging because of the need to separate and assemble two similar but distinct haplotypes in repetitive regions.

**CHM13 provided the genomic simplicity needed to finally see what was hiding in the genome's most complex regions.**

---

## Comparing Haploid and Diploid Approaches

**Table 3-2** compares CHM13's functionally haploid assembly against the diploid mosaic approach used to construct GRCh38.

**Table 3-2. Comparison of the functionally haploid CHM13 assembly and the diploid mosaic GRCh38 reference genome.**

| **Feature** | **CHM13 (Functionally Haploid)** | **GRCh38 (Diploid, Mosaic)** |
|-------------|----------------------------------|------------------------------|
| **Source** | One complete hydatidiform mole (duplicated paternal DNA) | Multiple individuals, BAC clones from different donors |
| **Chromosome Copies** | Two nearly identical copies from duplicated paternal DNA | Mosaic of sequences from multiple individuals; represents different haplotypes |
| **Heterozygous Variants** | ~Few thousand (<0.01% of genome) | ~3 million per individual; structural differences between BAC clone donors |
| **Assembly Complexity** | Simple—minimal ambiguity in repetitive regions | Complex—heterozygous variants and structural differences create ambiguity, especially in repeats |
| **Gaps in Assembly** | **Zero gaps**—complete 3.055 billion bp coverage (with Y from HG002 in v2.0) | ~151 million bp of unknown sequence (N-bases), mostly in repetitive regions |
| **Centromeres** | Fully assembled—all 23 centromeres complete, base-to-base (plus Y from HG002 in v2.0) | Largely absent or represented by small consensus sequences (~few kb placeholders) |
| **Segmental Duplications** | 6.61% of genome (201.93 Mb) accurately assembled | 5.00%—many regions collapsed, incorrectly assembled, or missing |
| **Acrocentric Short Arms** | Complete—66.1 Mb including all rDNA arrays | Almost entirely absent—represented as gaps |
| **Y Chromosome** | Complete in v2.0 from HG002 (62.46 Mb, no gaps) | >50% missing in GRCh38-Y (represented as one 30+ Mb gap) |
| **Accuracy** | 99.99999% (about 1 error per 10 million bases); possible issues flagged in 0.3% of the assembly | Very high in non-repetitive regions; undefined/not measurable in gaps |
| **Technology** | Long-read sequencing (PacBio HiFi, ONT ultra-long) + polishing | BAC cloning + Sanger sequencing (technology of early 2000s) |
| **Assembly Approach** | String graphs, marker-assisted polishing, ultra-long reads | Clone-by-clone BAC sequencing, assembly of overlapping Sanger reads |
| **Strengths** | Complete structural template; enables studies of centromeres, satellites, and complex repeats; no reference gaps; high accuracy even in difficult regions | Represents some genetic diversity (though limited); historical milestone; mosaic includes some variant information; well-validated in non-repetitive regions |
| **Limitations** | Single genome source (one duplicated paternal genome); doesn't capture population diversity; no heterozygosity information; chimeric (X from CHM13, Y from HG002) | Incomplete in repetitive regions; mosaic of different individuals; reference bias toward source populations; major gaps in functionally important regions |
| **Best Use Cases** | Structural reference for complete genomic architecture; centromere and satellite DNA studies; complete gene annotations; understanding complex repeat organization | Standard variant calling in non-repetitive regions; clinical diagnostics (with known limitations); many established bioinformatics workflows |

---

## The Limitations of CHM13

While CHM13 was essential for creating the first complete human genome, it's important to understand its limitations:

### Represents Only One Genome Source
CHM13 is derived from a single father's duplicated DNA. It doesn't represent:
- **Genetic diversity across human populations**: Different populations have different variants, structural variants, and gene copy numbers
- **The typical diploid state**: Most humans have two different copies (maternal and paternal) of each chromosome
- **Maternal contributions**: All sequences come from one father
- **Common structural variants**: Many people carry structural variants (inversions, duplications, deletions) that aren't in CHM13 (**Figure 3-13a**)

![Variants in CHM13 and six other genomes, two variants on the same or on different copies of a gene, the chromosomes of T2T-CHM13v2.0, and RNA made from two copies of a gene](../assets/figures/ch03_fig13_limits.png)

**Figure 3-13. What one genome with matching copies cannot show.** (a) CHM13 and one copy from each of six people. Bands mark places where these seven genomes differ. Thin bands are small variants, and wide green bands are structural variants. CHM13 carries only one of the variants drawn here. (b) A gene with three exons (boxes) and two harmful variants (red crosses). If both lie on one copy, the other copy still works. If they lie on different copies, neither works. CHM13 cannot show this difference, because its two copies are the same. (c) The 24 chromosomes of T2T-CHM13v2.0. The Y chromosome comes from another genome, HG002. (d) Wavy lines are RNA made from each copy of a gene. In a typical cell, the sequence shows which copy an RNA came from. In CHM13, the RNA from both copies has the same sequence. The variants in (a) and the amounts in (d) are examples.

### Ancestry Bias
With primarily European ancestry, CHM13 may not optimally represent:
- **Variants common in African populations**: Africa has the most genetic diversity
- **Asian-specific structural variants**: Important variants in East Asian, South Asian, or Native American populations
- **Adaptive variants**: Genetic changes that helped populations adapt to different environments
- **Population-specific gene families**: Some genes show copy-number variation between populations

### No Heterozygosity Information
Because both chromosome copies are nearly identical, CHM13 can't inform:
- **Phasing of variants**: Which variants appear together on the same chromosome (linkage) (**Figure 3-13b**)
- **Compound heterozygous effects**: Different mutations on each chromosome copy (**Figure 3-13b**)
- **Heterozygous structural variants**: Many structural variants are heterozygous in populations

### Chimeric Reference (X and Y from Different Sources)
Because CHM13 is 46,XX:
- The **Y chromosome in T2T-CHM13v2.0 comes from HG002** (a different male genome) (**Figure 3-13c**)
- This creates a **chimeric reference** for researchers working with both X and Y
- The Y chromosome represents a different genetic background than the rest of the genome

### Cannot Study Allelic Imbalance
In normal diploid genomes, the two chromosome copies can have different expression levels or functions. CHM13 can't inform:
- **Allele-specific expression**: Whether maternal or paternal alleles are expressed differently (**Figure 3-13d**)
- **Parent-of-origin effects**: Whether inheriting a variant from mother versus father matters
- **X-inactivation patterns**: Normal females have one X inactivated; CHM13's pattern may differ

---

## Moving Beyond CHM13

While CHM13 was essential for creating the first complete human genome, it represents only one genome source—a single father's duplicated DNA. Human genetic diversity is vast, with populations differing in thousands of structural variants, gene copy numbers, and sequence variations.

**The key lesson**: The limitation isn't CHM13's specific ancestry, but rather that *any single genome* can't represent all of humanity. Even a complete genome from an African, Asian, or South American individual wouldn't capture human diversity. 

This is why the field is now moving toward **pangenome references**—collections of many complete, high-quality genomes that represent human diversity. The Human Pangenome Reference Consortium (HPRC) is building on the T2T foundation by sequencing hundreds of diverse individuals, creating graph-based references that show all the different "paths" through variable regions of the genome. We'll explore this in detail in the next chapter.

For now, understand that CHM13 provided something essential: the first complete structural template of a human genome. It showed us what was hiding in the 151 million base pairs of gaps. Now we can study how these complex regions vary across populations, but first we needed to see the complete structure.

Think of it like cartography: before mapping how every city differs, you first need to know what a complete city map looks like—including the streets that were previously unmapped. CHM13 gave us that complete map.

---

## Putting It All Together

The CHM13hTERT cell line made the T2T project possible through three unique features:

**1. Functionally haploid genome**: Nearly identical chromosome copies (>99.99% homozygous) eliminated the heterozygosity problem that prevented assembly of repetitive regions.

**2. Immortalized cells**: The hTERT modification provided unlimited, genetically stable DNA for the multi-year, multi-technology sequencing effort.

**3. Genetic stability**: Normal 46,XX karyotype with no chromosomal abnormalities, confirmed through extensive validation.

These properties enabled the first complete human genome—all 3.055 billion base pairs with zero gaps—closing ~151 million base pairs of GRCh38 gaps and revealing ~200 million base pairs of previously unresolved sequence across centromeres, rDNA arrays, segmental duplications, and heterochromatic regions.

CHM13's power and its limitation are two sides of the same biology. Derived from a complete hydatidiform mole formed through endoreduplication and immortalized with hTERT without losing its stable 46,XX karyotype, it supplied the near-homozygous simplicity needed to map human chromosome architecture end to end. Because it represents only a single duplicated paternal genome, however, it cannot capture global human diversity—the precise challenge that pangenome references address in Chapter 4.