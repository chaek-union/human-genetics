# Chapter 24. Data Types for Alleles and Populations

Here's a question that might not seem obvious at first: how do you turn a genome into data?

When you sequence someone's DNA, you get billions of short reads—fragments of sequence, each maybe 100–150 bases long. Those reads need to be assembled, aligned to a reference genome, and compared to figure out where this person's DNA differs from the reference. Once you've identified all those differences—the single-nucleotide polymorphisms (SNPs), the small insertions and deletions, maybe some larger variants—how do you write them down? How do you store them in a file that computers can read, that other scientists can use, that databases can search?

The answer is a standardized file format called **Variant Call Format (VCF)**. It's the universal language for describing genetic variation. Every variant caller—the software that finds differences between your sequence and the reference—outputs VCF files. Every genetic database stores data in VCF or a closely related format. Every analysis tool that works with variants expects VCF as input.

Understanding VCF is essential for modern genomics. It's how we turn biological variation—the actual differences in DNA molecules—into structured data that can be analyzed, compared, and shared across the world.

---

## From Sequencing to Variant Calling

The path from DNA sample to variant list goes through several steps. You extract DNA and sequence it using a technology like Illumina, obtaining millions or billions of short reads—raw sequence fragments (**Figure 24-1a**). 

Next, you align those reads to a **reference genome**. For humans, that's usually GRCh38, the current standard reference assembly. Alignment means figuring out where each read came from in the genome using software like BWA or Bowtie2. The output is a BAM file (or its more compressed version, CRAM)—essentially a sorted list of all your reads and where they map.

Now comes **variant calling**. You compare the aligned reads to the reference genome and identify positions where your sample differs. If the reference has an "A" at position 12345 on chromosome 1, but your sample's reads consistently show a "T" instead, you've found a variant—an A→T substitution.

Variant calling software (like GATK, DeepVariant, or FreeBayes) scans through every position in your BAM file, looks at the reads covering that position, and decides: is this a variant or not? It considers read quality, mapping quality, strand bias, and other factors. When about half of the reads carry a different base, the person has one copy of each allele (**Figure 24-1b**). The output is a VCF file—a text file listing every detected variant.

![A blood tube, a DNA helix, a sequencer and many short reads, and below them 32 reads stacked over one position with 16 green and 16 red bases](../assets/figures/ch24_fig01_reads.png)

**Figure 24-1. From a blood sample to a genotype.** (a) DNA from blood is broken into fragments, and the sequencer reads the fragments in random order. (b) The 32 reads that cover one position in Alice, lined up under the reference. Half of them carry the reference base A (green), and half carry T (red), so the genotype is 0/1. Gray marks are bases that differ in only one read and are most likely sequencing errors. Real reads extend much farther to both sides. The reads are simulated.

---

## VCF File Structure

A VCF file is surprisingly simple in concept. It's a plain text file with one line per variant. Each line describes where the variant is, what the reference allele is, what the alternate allele is, and how confident we are about it.

### Core Columns

**CHROM** tells you which chromosome (chr1, chrX, chrM, etc.)

**POS** is the genomic position—the exact base pair coordinate where the variant occurs (1-based coordinate system)

**ID** is an optional identifier. If cataloged in dbSNP, it gets an "rs" number like rs12345678. If novel, this field is just a dot (.)

**REF** is the reference allele—what the reference genome has at this position

**ALT** is the alternate allele—what your sample has instead

**QUAL** is a quality score. Higher numbers mean more confidence. QUAL of 30 means roughly 99.9% confidence; 10 means 90% confidence

**FILTER** indicates whether the variant passed quality filters. "PASS" is good—the variant looks legitimate. Other values like "LowQual" or "StrandBias" suggest potential problems

**INFO** holds metadata about the variant: read support, allele frequency, functional annotations, and more. It's a semicolon-separated list of key=value pairs

**FORMAT** describes the structure of the per-sample data that follows—a colon-separated list of field names like "GT:DP:AD"

**Sample columns** come after FORMAT. One person = one column; 1,000 people = 1,000 columns. Each gives that person's genotype and related metrics at this variant site

Here's a concrete example:
```
chr1  1234567  rs12345  A  T  99.0  PASS  AC=3;AN=6;AF=0.5  GT:DP  0/1:32
```

This says: On chromosome 1 at position 1,234,567, the reference genome has an A, but we've found a T variant (rs12345). We're very confident (quality 99). It passed filters. There are 3 alternate alleles out of 6 total alleles (50% frequency), counted across three people. Only one person's sample column is shown here. That person has genotype 0/1 (heterozygous) with 32 reads covering this site.

---

## The INFO Field: Population-Level Statistics

The INFO field is where population-level statistics live.

**AC (Allele Count)** tells you how many copies of the alternate allele were found across all samples. If you sequenced 100 people (200 alleles, since humans are diploid), and 10 of those alleles are the alternate, AC=10.

**AN (Allele Number)** is the total number of alleles successfully called at this site. Ideally, this is 2 × number of samples. Sometimes sequencing quality is poor for some individuals at some sites, so those samples get marked as missing (./.), and AN is reduced.

**AF (Allele Frequency)** is simply AC ÷ AN—the proportion of alternate alleles. If AC=10 and AN=200, then AF=0.05 (5%).

These three fields are fundamental for population genetics. They tell you how common a variant is, which helps determine whether it's likely pathogenic (rare variants in disease genes often are) or benign (common variants usually are).

---

## The FORMAT Field and Genotypes

After the INFO field comes FORMAT, which defines what information appears for each sample. The most common FORMAT fields are:

**GT (Genotype)** is the individual's allele combination, coded as numbers separated by "/" (unphased) or "|" (phased). The numbers refer to alleles: 0 = reference allele, 1 = first alternate, 2 = second alternate (if multiple), etc.

### Genotype Codes

Standard unphased genotype codes distinguish reference homozygotes, heterozygotes, alternate homozygotes, and missing calls (**Table 24-1**).

**Table 24-1. Standard unphased VCF genotype (GT) codes and biological meanings.**

| Genotype | Type | Phasing | Meaning |
|----------|------|---------|---------|
| `0/0` | Homozygous reference | Unphased | Both alleles match the reference—you don't have the variant |
| `0/1` | Heterozygous | Unphased | One reference allele and one alternate allele—you're a carrier |
| `1/0` | Heterozygous | Unphased | Same as 0/1 (order doesn't matter when unphased) |
| `1/1` | Homozygous alternate | Unphased | Both alleles carry the variant |
| `./.` | Missing | Unphased | The genotype couldn't be determined, usually because sequencing coverage was too low or read quality was poor |

You may also see genotypes written with a pipe, such as `0|1`, `0|0`, or `1|1`. The separator tells you about phasing:
- **/** (slash) = **unphased genotypes**. We know which alleles are present but not which came from mom versus dad
- **|** (pipe) = **phased genotypes**. We know which allele came from which parent (or at least which alleles are on the same chromosome; **Figure 24-2b**)

If there are multiple alternate alleles (e.g., REF=A, ALT=T,G), you might see 0/2 (reference + second alternate), 1/2 (first alternate + second alternate; **Figure 24-2a**), or 2/2 (both second alternate).

**DP (Depth)** is read depth—how many sequencing reads covered this position for this sample. Higher is generally better. DP=5 might not be trustworthy; DP=30 or higher provides more confidence.

**AD (Allelic Depth)** breaks down the read depth by allele. If DP=30 and AD=15,15, that means 15 reads support the reference and 15 support the alternate—a balanced heterozygote consistent with 0/1. If AD=30,0, all reads support the reference (consistent with 0/0). If AD=0,30, all support the alternate (consistent with 1/1; **Figure 24-2c**).

![Five pairs of chromosomes with the bases A, T and G or question marks, one pair of genotypes that fits two arrangements on the chromosomes, and three stacks of 30 reads](../assets/figures/ch24_fig02_genotypes.png)

**Figure 24-2. Genotype codes, phase and allelic depth.** (a) Each number stands for the allele on one of the two chromosome copies: 0 is the reference A, 1 is the first alternate T and 2 is the second alternate G. When too few reads cover the site, the genotype is missing (./.). (b) A person is 0/1 at two sites. Unphased codes do not show which alleles lie on the same copy. Phased codes do, because the number before the pipe always belongs to the same copy, here the blue one. At the first site, A is the reference and T the alternate. At the second site, C is the reference and G the alternate. (c) Reads (bars) over one site, colored by the base that they carry: A green and T red. AD gives the number of reads with the reference allele and with the alternate allele. The reads are simulated.

Example:
```
chr1  1003215  .  A  T  99  PASS  .  GT:DP:AD  0/1:32:16,16
```

This sample is heterozygous (0/1), with 32 total reads, split evenly between the A reference allele (16 reads) and the T alternate allele (16 reads). That balanced ratio supports the heterozygous call.

---

## Multi-Sample VCF: Population Data

The real power of VCF comes when analyzing multiple samples together in a **multi-sample VCF (msVCF)**. Each variant site is one row, and each sample is one column. The INFO field summarizes population-level statistics, while each sample column gives that individual's genotype.

Imagine we've sequenced three people—Alice, Bob, and Carol. At position chr1:1234567, the reference is A and we've found a T variant:

```
#CHROM  POS      ID       REF  ALT  QUAL  FILTER  INFO               FORMAT  Alice  Bob  Carol
chr1    1234567  rs12345  A    T    99    PASS    AC=3;AN=6;AF=0.5   GT      0/1    1/1  0/0
```

- Alice: **0/1** (heterozygous) = one A, one T
- Bob: **1/1** (homozygous alternate) = both alleles are T
- Carol: **0/0** (homozygous reference) = both alleles are A

Population statistics in INFO:
- **AC=3**: Alice contributes 1 T allele, Bob contributes 2 T alleles, Carol contributes 0. Total: 3 T alleles
- **AN=6**: Three people × 2 alleles each = 6 total alleles
- **AF=0.5**: 3 ÷ 6 = 50% allele frequency

The key insight: **variant** and **genotype** are different concepts. A **variant** is a site where an alternate allele exists in the population—"there's a T at this position in some people." A **genotype** is an individual's allele combination—"Alice has one A and one T."

One variant, many genotypes. The variant is population-level. The genotypes are individual-level (**Figure 24-3**).

![Chromosome 1 with an enlarged reference sequence, three people with A and T on their chromosome pairs, and arrows that lead down to one line of text](../assets/figures/ch24_fig03_row.png)

**Figure 24-3. One row of a multi-sample VCF.** The row from the text. The position and the reference base come from the reference genome. The alternate allele is any other base found in the people, here T. The first columns (blue) describe the variant. INFO (yellow) counts all six chromosome copies: three carry T. The genotypes (green) belong to one person each. The columns QUAL, FILTER and FORMAT are not drawn. The mark on chromosome 1 is at its true position, and the neighboring bases are invented.

The animation below builds this row from aligned reads. The variant caller counts the bases at one position in Alice's reads and calls 0/1. Bob's and Carol's reads at the same position give 1/1 and 0/0, and each person adds a column to the same row. AC, AN, and AF are then counted from the three genotypes. The reads are simulated.

<iframe src="../assets/animations/reads-to-vcf.html" title="How aligned reads become one VCF row and three genotypes" loading="lazy" style="display:block;width:100%;height:495px;margin:1.5em 0 1em;border:0">

![How aligned reads become one VCF row and three genotypes](../assets/animations/reads-to-vcf.png)

</iframe>

---

## Joint Genotyping: Complete Data

When analyzing multiple samples, you could call variants on each sample independently and then merge the VCFs. But that creates a problem: sites that are variant in one person but reference in another might not be recorded consistently, leading to missing data and inaccurate allele frequencies.

**Joint genotyping** solves this by analyzing all samples together, simultaneously. The variant caller looks at reads from everyone at once and makes genotype calls for every sample at every site—even sites where most people are homozygous reference.

Think of it like taking attendance. If you call out names individually and only write down who answered "present," you won't know who's absent. But if you have a roster and mark everyone as either present or absent, you have complete information.

Joint genotyping ensures that every site in the VCF has a genotype entry for every sample. If Alice is 0/1, Bob is 1/1, and Carol is 0/0, all three genotypes appear in the file. That way, when you calculate AC and AN, you're using complete data.

Without joint genotyping, Carol's 0/0 genotype might not be recorded, leading to incorrect allele frequency calculations. With joint genotyping, Carol's 0/0 is explicit, so you correctly calculate AF=0.5 (3 out of 6 alleles).

The animation below adds two more sites to the same three people. Calling each person separately leaves blanks in the merged table, and a blank does not say why it is empty. Joint genotyping returns to the reads for each blank. If the reads there match the reference, the genotype is 0/0. If there are no reads, it is ./. and does not count toward AN. The reads are simulated.

<iframe src="../assets/animations/joint-genotyping.html" title="How joint genotyping tells 0/0 from missing data" loading="lazy" style="display:block;width:100%;height:493px;margin:1.5em 0 1em;border:0">

![How joint genotyping tells 0/0 from missing data](../assets/animations/joint-genotyping.png)

</iframe>

Joint genotyping is standard practice for population-scale sequencing projects like gnomAD, UK Biobank, and All of Us.

---

## Storage Strategies: Dense vs Sparse

As sequencing projects grow to hundreds of thousands of genomes, VCF files become enormous. The UK Biobank has sequenced about 500,000 people. If you store every variant site for every person, that's billions of lines, each with 500,000 genotype columns. The file size is staggering.

Most of those genotypes are 0/0—homozygous reference. For rare variants (which are the majority), maybe 499,990 people are 0/0 and only 10 are 0/1 or 1/1. Storing 499,990 "0/0" entries is wasteful.

### Dense vs Sparse VCF Comparison

Comparing dense and sparse VCF layouts highlights why omitting redundant homozygous-reference entries is essential at biobank scale (**Table 24-2**).

**Table 24-2. Comparison of dense and sparse VCF storage strategies across cohort scales.**

| Feature | Dense VCF | Sparse VCF |
|---------|-----------|------------|
| **Storage approach** | Stores every genotype for every sample at every site | Stores only non-reference genotypes (0/1, 1/1, etc.) |
| **0/0 genotypes** | Explicitly written | Omitted (read as 0/0 only if missing genotypes are marked separately) |
| **File size** | Very large, grows superlinearly with sample count | Much smaller, more efficient storage |
| **Best for** | Small projects (tens to hundreds of samples) | Large-scale projects (thousands to millions of samples) |
| **Population statistics** | Stored in INFO field | Stored in INFO field |
| **Example** | 500,000 samples with rare variant = 500,000 genotype entries | 500,000 samples with rare variant = ~10–100 genotype entries |
| **Redundancy** | High (most entries are 0/0 for rare variants) | Low (only variant carriers recorded) |
| **Computational feasibility** | Impractical at biobank scale | Enables large-scale genomics |

Sparse formats drastically reduce file size. A variant present in 10 people out of 500,000 only needs 10 genotype entries instead of 500,000 (**Figure 24-4a**). Population statistics (AC, AN, AF) are still stored in the INFO field, so the summary for each site is kept.

But there is a catch. If a file simply leaves out both 0/0 and ./., you can't tell a person who matches the reference from a person with no data, and the read depth of the 0/0 samples is gone too. Practical sparse formats solve this with **reference blocks**. Each block records a stretch where a person was covered and matched the reference, along with the depth and quality (**Figure 24-4b**; [Poterba et al. 2024, Bioinformatics](https://doi.org/10.1093/bioinformatics/btae746)).

Reference blocks come from the **genomic VCF (gVCF)**. GATK's HaplotypeCaller can write one gVCF per person, which stores variant sites and blocks of non-variant sites. The gVCFs are then combined and passed to [GenotypeGVCFs](https://github.com/broadinstitute/gatk/blob/master/src/main/java/org/broadinstitute/hellbender/tools/walkers/GenotypeGVCFs.java), which outputs a jointly genotyped VCF. That final file is an ordinary dense VCF. [BCFtools](https://samtools.github.io/bcftools/bcftools.html) can also write and merge gVCF blocks. For large cohorts, sparse storage comes from formats such as Sparse Project VCF (spVCF) and Hail's VDS. gnomAD v3, for example, was stored in a [sparse Hail Matrix Table](https://gnomad.broadinstitute.org/news/2020-10-gnomad-v3-1-new-content-methods-annotations-and-data-availability/). These formats make large-scale genomics computationally feasible.

![A large square next to a tiny point that is enlarged to ten small squares, and three horizontal lines with gray blocks, red marks and one gap](../assets/figures/ch24_fig04_sparse.png)

**Figure 24-4. Sparse storage of genotypes.** (a) Areas are to scale: the square stands for 500,000 genotypes, and the red point at the tip of the wedge for the 10 that differ from the reference. (b) A stretch of the genome in three people. Gray blocks were covered by reads and match the reference, and each stores its read depth. Red marks are sites at which the person carries a variant. Yellow columns are three variant sites. Where a yellow column crosses a gray block without a red mark, the genotype is 0/0. Bob has no reads at the second site (dashed line), so his genotype is missing (./.). The depths are invented.

---

## The Future of VCF: Scaling for a Genomic Revolution

The explosive growth of genetic variation data has created unprecedented challenges for VCF. National initiatives like Europe's 1+ Million Genomes Initiative, the US All of Us Research Program, and Australian Genomics are generating data from millions of individuals. This ballooning of data means that ways of representing genetic variation must also scale.

### The Scaling Challenge

VCF faces a fundamental scaling problem: when new samples are added to a multi-sample VCF, you need to add rows for newly observed variants, but you also need to update all existing rows to indicate that old samples did not contain the new variants. These updates expand the data held by all other samples, making file size grow superlinearly—faster than just linearly with sample count.

The animation below adds simulated people one at a time to a dense and a sparse file. Each new person brings a column and a few rows for variants not seen before. In every new row, the dense file must also write 0/0 for everyone who was already there, so it grows in two directions at once. The sparse file writes only the genotypes that differ from the reference.

<iframe src="../assets/animations/dense-sparse.html" title="How dense and sparse VCF files grow as people are added" loading="lazy" style="display:block;width:100%;height:491px;margin:1.5em 0 1em;border:0">

![How dense and sparse VCF files grow as people are added](../assets/animations/dense-sparse.png)

</iframe>

For example, exporting data from gnomAD (the Genome Aggregation Database) to VCF is in the petabyte range. Doubling the size of gnomAD would make export and interchange in VCF format completely infeasible. Beyond inconvenience, petabyte-scale interchange slows analysis workflows and drives up storage and transfer costs.

### GA4GH's Approach to Scaling

The Global Alliance for Genomics and Health (GA4GH) maintains the VCF standard through its Large-Scale Genomics Work Stream. The Future of VCF Working Group, formed in 2019, meets monthly to discuss VCF scaling challenges and review different approaches that have been developed to solve them. The group's main goal is to assess scaling solutions, make standards recommendations, and ensure that VCF keeps up with increasing data size and complexity.

Scaling VCF is important to maintain interoperability with other GA4GH standards, including htsget (for downloading variation data from specific genomic regions), Beacon (for querying genomic variants), and CRAM/SAM/BAM file formats (for representing sequencing read data).

### Three Approaches to Scaling

Current scaling solutions can be broadly considered as three related approaches.

**First: VCF specification modifications** that make it scale linearly or sublinearly. Examples include:
- Sparse Allele Vectors (SAV): a format for storing very large sets of genotypes and haplotype dosages that produces small file sizes and is optimized for fast association analysis
- Scalable Variant Call Representation (SVCR): a format which takes advantage of reference block compression to guarantee linear scaling with the number of samples
- Sparse Project VCF (spVCF): works by selectively reducing high-entropy quality control information and run-length encoding reference coverage information

This solution is relatively easy to accomplish and could gain adoption quickly, but adoption depends on the community coalescing around a chosen approach.

**Second: New binary file format** engineered to support large dataset sizes and different operations—for example, querying all data from one sample, or querying one region across all samples. SAV is an extension to BCF (the binary form of VCF). This approach could be challenging for community adoption, as it requires multiple community libraries to implement support.

**Third: API-based solution** with a protocol for how to retrieve data and the format in which data are returned, which could be any VCF format. This is a hybrid approach that exploits VCF specification improvements in parallel with development of protocols that interact with VCF, and is considered the most promising path forward.

### Why VCF Scaling Matters

Successful adoption of VCF scaling solutions is vital for the scientific community. These solutions will enable the reuse of large population-based genomics and health datasets. The method of virtual cohorts—combining data from multiple studies to increase statistical power—will particularly benefit from VCF scaling solutions (**Figure 24-5**). This is especially important for studying rare diseases, where research often relies on smaller populations from multiple studies conducted over time.

![A person with a question about A and T, arrows to three databases with rows of small people of whom a few are red, and a circle with nine red people](../assets/figures/ch24_fig05_cohort.png)

**Figure 24-5. A virtual cohort across studies.** A researcher asks three databases the same question: who carries this variant? With a shared protocol, each database returns only the matching data, and the full files stay where they are. Each study has only a few carriers (red) among many people without the variant (gray). Together there are nine, which gives more statistical power. The numbers are invented.

The GA4GH Future of VCF Working Group offers an ideal collaborative setup to tackle the scaling challenges facing researchers and data service providers, providing a unique forum for exchanging ideas and experience that might otherwise remain siloed.

---

## Why VCF Matters

VCF is the shared data structure that makes modern population genomics interoperable. Before VCF, every lab and every tool represented variants differently, making cross-study comparisons cumbersome and reproducibility difficult. By turning aligned reads into standardized rows—each pairing variant-site coordinates (`CHROM`, `POS`, `ID`, `REF`, `ALT`, `QUAL`, `FILTER`) with population-level `INFO` summaries (`AC`, `AN`, `AF`) and per-sample `FORMAT` metrics (`GT`, `DP`, `AD`)—VCF separates individual genotypes (`0/0`, `0/1`, `1/1`, `./.`, whether unphased `/` or phased `|`) from population-level variant records. Combined with joint genotyping to keep confirmed homozygous-reference calls (`0/0`) distinct from uncovered missing sites (`./.`), this structure ensures accurate allele numbers and frequencies across cohorts of any size.

Databases such as gnomAD and ClinVar distribute millions of variants worldwide in VCF, clinical laboratories report diagnostic calls through VCF, and nearly every genome-wide association study (GWAS) or variant-annotation tool reads VCF directly. As biobanks expand from hundreds of thousands to millions of genomes—where dense multi-sample VCFs grow superlinearly with redundant `0/0` entries—reference-block sparse representations (gVCF, SVCR, spVCF, Hail VDS), compact binary vectors (SAV), and GA4GH API protocols preserve exact variant and coverage summaries at scale. Whether encoding a single A→T substitution or a million-genome biobank, VCF turns human genetic diversity into a compact digital language of **0/0**, **0/1**, and **1/1**—ready for Part 5, where we move from cataloging population variation to testing biological mechanisms experimentally.

