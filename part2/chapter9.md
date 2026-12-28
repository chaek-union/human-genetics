# Chapter 9. Transmission: How Variants Pass Through Generations

Each human genome is a living record of transmission across two vastly different timescales. Almost every variant you carry traveled intact down centuries of ancestors through Mendelian segregation and meiotic recombination, yet a tiny handful—dozens to roughly two hundred changes per genome—appeared brand new in the sperm, egg, or early embryonic cells that formed you. Separating inherited alleles from newly arisen mutations is the basis of family-based clinical diagnosis, genetic counseling, and evolutionary genomics.

---

## Two Sources of Your Variants

When you were conceived, you received ~3.2 billion base pairs of DNA—half from each parent. Within that DNA are ~4–5 million variants that differ from the reference genome.

Where did they come from?

**Two sources**:

1. **Inherited variants** (>99.99%): Already in your parents' genomes, passed through sperm and egg, traveling through populations for generations

2. **Newly arisen (*de novo*) variants** (<0.01%): Brand-new mutations—occurred for the first time in you, not present in either parent

Understanding this distinction is crucial for genetics, medicine, and evolution (**Figure 9-1**). This chapter explores both.

![Two family trees with chromosomes. In one, a variant comes from the grandmother. In the other, a new variant comes with the sperm](../assets/figures/ch09_fig01_two_sources.png)

**Figure 9-1. The two sources of your variants.** Circles are women, squares are men, and the diamond is the child. Blue chromosomes come from the mother's side, and yellow ones from the father. Pale chromosomes in the grandparents do not matter here. (a) An inherited variant (purple) is already present in the grandmother and passes to the mother and then to the child. (b) A *de novo* variant (red) is absent from both parents. Here it arose in a sperm cell. The numbers are for the whole genome of one person.

---

## Inherited Variants

### Mendelian Segregation at the DNA Level

You received one chromosome copy from each parent at every position. At heterozygous sites (where a parent has two different alleles), you randomly got one or the other.

**Example—*CFTR* gene position**:

```
Mother: A/G (heterozygous)    You inherit: Either A or G (50% each)
Father: G/G (homozygous)      You inherit: G (100%)

Your possible genotypes:
→ A/G (50% chance)
→ G/G (50% chance)
```

This is **Mendelian segregation** directly observable in DNA sequences (**Figure 9-2**).

![A mother with the genotype A/G and a father with G/G, their eggs and sperm, and four possible children](../assets/figures/ch09_fig02_segregation.png)

**Figure 9-2. Mendelian segregation at one position.** The position in *CFTR* is the example from the text. (a) The two copies of the mother are dark and light blue, and those of the father dark and light yellow. Each egg and each sperm receives one copy. (b) The four combinations are equally likely, 25% each. Two of them give A/G, and two give G/G.

### Identity by Descent (IBD): Relatedness in DNA

When you inherit a DNA segment, you get an exact copy—**identity by descent (IBD)**. The expected fraction of the genome shared IBD declines predictably with generational distance, revealing biological relationships across a family (**Figure 9-3a**, **Table 9-1**).

**Table 9-1. Expected identity-by-descent sharing across family relationships.**

| Relationship | % IBD Shared | Why |
|--------------|--------------|-----|
| Parent–child | 50% | You got one chromosome copy from them at every position |
| Siblings | ~50% (varies) | Each randomly got one of two parental chromosomes |
| Grandparent–grandchild | ~25% | Two generations of 50% transmission |
| First cousins | ~12.5% | Four meioses separate them through each of two shared grandparents |

**Sibling variation explained**:

At each position, you and a sibling each randomly received one parental chromosome:
- 25%: Same from both parents (identical)
- 50%: Same from one parent (half-identical)
- 25%: Different from both (non-identical)

Average: 50% IBD, but actual sharing varies (45–55% typical range) (**Figure 9-3b**).

![A family tree shaded by the shared part of the genome, and chromosome pairs of two siblings in four cases](../assets/figures/ch09_fig03_relatives.png)

**Figure 9-3. DNA shared between relatives.** (a) A darker blue marks a larger part of the genome that a person shares with you by descent. White marks people whose share is not given here. (b) At any position, two siblings have both copies in common, one copy, or none. Blue copies come from the mother and yellow ones from the father, and a line joins copies that come from the same parental chromosome. Over the whole genome, the average is 50%, and it varies between about 45% and 55%.

### Recombination: Shuffling Between Generations

Chromosomes don't pass intact. During meiosis, **recombination** (crossing over) exchanges segments between the two parental chromosomes before transmission.

**Result**: Your mother's chromosome 1 is a mosaic:

```
Position 1–50 Mb:    From maternal grandmother
Position 50–200 Mb:  From maternal grandfather
Position 200–250 Mb: From maternal grandmother
```

**Impact** (**Figure 9-4a,b**):
- Creates novel allele combinations
- Explains sibling diversity (**Figure 9-4c**)
- ~1–2 crossovers per chromosome per generation

![Two copies of chromosome 1 with two exchanges, the copy that enters the egg, and the chromosomes of two children side by side](../assets/figures/ch09_fig04_recombination.png)

**Figure 9-4. Recombination makes mosaic chromosomes.** The example is chromosome 1 of the mother. (a) Her two copies, one from her mother (blue) and one from her father (green), exchange segments at 50 Mb and 200 Mb. (b) The copy that enters the egg has three segments. (c) A second child receives a copy with a crossover at another position. In the shaded parts, both children have DNA from the same grandparent, so these parts are identical by descent. The positions are invented.

<iframe src="../assets/animations/grandparent-mosaic.html" title="How recombination mixes two grandparents into one chromosome, and how two siblings compare" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![How recombination mixes two grandparents into one chromosome, and how two siblings compare](../assets/animations/grandparent-mosaic.png)

</iframe>

The animation follows the example above. In a cell that forms an egg, the mother's two copies of chromosome 1 are duplicated, pair up, and exchange segments at 50 and 200 Mb. Only one of the four resulting chromatids enters the egg. The next egg goes through the same steps with a crossover at a different position, so a second child receives a different combination. Placing the two children's chromosomes side by side shows where both inherited DNA from the same grandparent. Those stretches are identical by descent.

### Common vs Rare Inherited Variants

Inherited variants span a spectrum from ancient polymorphisms shared across continents to private family alleles that arose within recent centuries, carrying very different evolutionary histories and clinical roles (**Figure 9-5**, **Table 9-2**).

![A tree of ancestors that ends in a row of people, with one old and one young variant on its branches](../assets/figures/ch09_fig05_old_and_young.png)

**Figure 9-5. Old variants are common and young variants are rare.** The tree shows how the copies of one DNA segment in people of today go back to common ancestors. Each star marks the moment when a variant arose, and all descendants of that branch carry it. The old variant (navy) had time to spread to many people. The young variant (red) is found only in a few relatives. The tree is invented.

**Table 9-2. Comparison of common and rare inherited genetic variants.**

| Feature | Common Variants (>1%) | Rare Variants (<1%) |
|---------|---------------------|-------------------|
| **Age** | Ancient (thousands–millions of years) | Recent (hundreds–thousands of years) |
| **Selection** | Survived selection → usually benign | May be deleterious, not yet eliminated |
| **Clinical** | Complex trait risk factors | Often cause Mendelian diseases |
| **Example** | *APOE* ε4 (~15% frequency, Alzheimer disease risk) | Family-specific *BRCA1* nonsense mutations |

---

## *De Novo* Variants

### What Are They?

A *de novo* **variant** is a mutation that occurred for the first time in a child and is absent from both parents' constitutional genomes.

**Where they arise**:
- **Mostly in gametogenesis**: During sperm or egg formation
- **Sometimes postzygotic**: In early embryonic cell divisions, producing **postzygotic mosaicism** in which only a fraction of the child's cells carry the mutation (**Figure 9-6**)

**How many**: ~50–200 per person, depending on sequencing technology and what is counted

![Embryos with one, two, four and eight cells, with a mutation in all cells or in a quarter of them, and the reads of the child](../assets/figures/ch09_fig06_mosaic.png)

**Figure 9-6. A mutation before and after fertilization.** Each cell has one chromosome from the mother (blue) and one from the father (yellow). Red marks the mutation, and pale red cells carry it. Pale blue cells do not. (a) A mutation that came with the sperm is copied into all cells, and about half of the reads show it. (b) A mutation that arises in one of four cells reaches a quarter of the cells, if all four cells contribute equally to the body. About one read in eight shows it. The reads are invented.

<iframe src="../assets/animations/mosaic-embryo.html" title="Which cells carry a mutation that came with the sperm, and one that arose after fertilization" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![Which cells carry a mutation that came with the sperm, and one that arose after fertilization](../assets/animations/mosaic-embryo.png)

</iframe>

The animation compares the two origins. A mutation already present in the sperm is copied into every cell of the embryo, so about half of the child's sequencing reads carry it. A mutation that arises in one cell at the four-cell stage passes only to that cell's descendants. If all four cells contribute equally to the body, a quarter of the cells carry the mutation on one of their two chromosome copies, and about one read in eight shows it.

### Why They Matter

**1. Source of new genetic variation**  
All diversity started as *de novo* mutations. Evolution in action.

**2. Cause genetic diseases**  
Many severe developmental disorders:
- Autism (often *de novo* in neurodevelopmental genes)
- Achondroplasia (about 80% of affected people have a *de novo* variant and parents of average height)
- Schizophrenia (increased risk with older fathers)

**3. Reveal DNA replication biology**  
Studying where and when mutations occur teaches us about replication errors and repair mechanisms.

---

## The Paternal Age Effect

A father's age at conception is the single strongest biological determinant of a child's germline *de novo* mutation count—a phenomenon known as the **paternal age effect**.

### The Biology

The asymmetry between maternal and paternal mutation loads reflects sharply different germline cell-division histories in oogenesis versus spermatogenesis (**Table 9-3**).

**Table 9-3. Germline cell-division dynamics in human oogenesis versus spermatogenesis.**

| Female (Oogenesis) | Male (Spermatogenesis) |
|-------------------|----------------------|
| All eggs formed before birth | Sperm production starts at puberty |
| Cells arrested until ovulation | Continuous production throughout life |
| ~23 cell divisions total | Divisions every ~16 days |
| **Minimal age effect** | **Strong age-dependent effect** |

**The math**:
- Father age 20: ~150 sperm cell divisions
- Father age 30: ~380 divisions
- Father age 40: ~610 divisions
- Father age 50: ~840 divisions

Each division creates an opportunity for replication errors, producing a stark contrast between paternal and maternal mutation accumulation (**Figure 9-7a,b**).

![Rows of circles for cell divisions, two lines for the mutations added with age, and a grid that shows the parental origin of mutations](../assets/figures/ch09_fig07_parental_age.png)

**Figure 9-7. The paternal age effect.** Yellow stands for the father, and blue for the mother. (a) Sperm stem cells keep dividing throughout life, and egg cells finish their divisions before birth. (b) After age 20, the father's age adds 1.51 mutations per year (95% CI 1.45–1.57), and the mother's age adds 0.37 per year (95% CI 0.32–0.43). The shaded bands show these intervals. (c) About 80% of new mutations come from the father. The values in (b) and (c) are from Jónsson et al. (2017), a study of 1,548 trios.

<iframe src="../assets/animations/parental-age.html" title="How new mutations build up in sperm and eggs between parental ages 20 and 40" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![How new mutations build up in sperm and eggs between parental ages 20 and 40](../assets/animations/parental-age.png)

</iframe>

The animation counts the mutations added after age 20. Each time a sperm stem cell divides, one daughter cell goes on to form sperm and the other remains a stem cell. A copying error in the remaining cell is therefore passed to every sperm made later, and new errors are added on top of it. Egg cells wait without dividing and gain mutations more slowly. The rates are those reported by Jónsson et al. (2017), described in the next section: 1.51 mutations per year of the father's age and 0.37 per year of the mother's age.

---

## Quantifying the Effect: From Icelandic Trios to Long-Read Pedigrees

### Kong et al. (2012): Direct Counting in 78 Trios

Direct mutation counting in 78 Icelandic families revealed fundamental insights into human mutation rates ([Kong et al. 2012, Nature](https://doi.org/10.1038/nature11396)).

**Core findings**:

1. **Mutation rate**: 1.20 × 10⁻⁸ per base per generation
   - Translates to ~63 *de novo* SNVs per child (father age ~30)

2. **Paternal age effect**: +2 mutations per year of father's age
   ```
   Father age 20: ~44 mutations
   Father age 30: ~64 mutations
   Father age 40: ~84 mutations
   Father age 50: ~104 mutations
   ```

3. **Parent-of-origin ratio**: 4:1 (father:mother)
   - Father: ~55.4 mutations
   - Mother: ~14.2 mutations (appeared age-independent in this study)

4. **Mutation spectrum**:
   - CpG sites: 18× higher transition rate than non-CpG sites
   - Transitions (A → G, C → T): 67.8%
   - Transversions: 32.2%

5. **Disease associations**:
   - Schizophrenia risk ↑ with paternal age (p = 2 × 10⁻⁵)
   - Autism risk ↑ with paternal age (non-familial cases, p = 5.4 × 10⁻⁴)

### Jónsson et al. (2017): Expanded Analysis with 1,548 Families

A more comprehensive study from the same Icelandic research group analyzed **1,548 parent–child trios** (20-fold larger than Kong et al. 2012), identifying 108,778 *de novo* mutations ([Jónsson et al. 2017, Nature](https://doi.org/10.1038/nature24018)). This larger dataset confirmed the paternal age effect and revealed important new findings about maternal contributions.

**Updated findings**:

1. **Paternal mutations**: +1.51 per year of father's age (95% CI 1.45–1.57)
   - The Kong et al. (2012) estimate of +2 per year counted paternal and maternal mutations together. Here the paternal and maternal effects add up to a similar 1.88 per year

2. **Maternal mutations**: +0.37 per year of mother's age (95% CI 0.32–0.43)
   - **Important discovery**: Maternal age effect exists but is ~4× weaker than the paternal effect
   - Kong et al. (2012) reported maternal mutations as age-independent, but this larger study revealed a small but significant maternal age effect

3. **Mutation spectrum changes with maternal age**:
   - CpG > TpG mutations: decrease by 0.26% per year of maternal age
   - C > G mutations: increase by 0.33% per year of maternal age
   - These spectral changes are not uniform across the genome

4. **Regional variation**:
   - A 20 Mb region on chromosome 8p shows up to **50-fold higher maternal C > G mutation rate**
   - Similar enrichment found on chromosomes 2p, 7p, 9p, 16p, and 16q
   - This regional pattern is not limited to specific genes but affects entire chromosomal regions

5. **Parent-of-origin ratio**: ~80% paternal (**Figure 9-7c**; 4:1 ratio, consistent with Kong et al. 2012)

**Figure 9-7b** summarizes these paternal and maternal age slopes; visual comparisons of paternal versus maternal age effects across all mutations and by mutation class appear in the original study ([Jónsson et al. 2017, Nature](https://doi.org/10.1038/nature24018), Figures 1e and 2c).

**Key implications**:

The discovery of maternal age effects and regional mutation hotspots fundamentally changed our understanding of human mutation. While paternal age remains the dominant factor (due to continuous cell divisions in spermatogenesis), maternal age also contributes—particularly for certain mutation types and in specific genomic regions. The regional C > G enrichment suggests distinctive mutational processes in aging oocytes, possibly related to double-strand break repair mechanisms.

### Porubsky et al. (2025): Long-Read Revolution

Short-read trio studies could measure *de novo* variation accurately only across unique, non-repetitive DNA. A landmark four-generation near-T2T phased pedigree—the 28-member **CEPH 1463** family sequenced across five complementary platforms (PacBio HiFi, ultra-long Oxford Nanopore, Strand-seq, Illumina, and Element AVITI)—provided the first comprehensive census of *de novo* mutations across both euchromatin and previously inaccessible repeats ([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2)).

Across each transmission, children carried **98–206 total *de novo* mutations** when repetitive loci were included (averages in **Figure 9-8a**; **Figure 9-9**):

- **74.5 *de novo* SNVs** and **7.4 non-repeat indels** per generation in non-repetitive sequence
- **65.3 tandem-repeat indels and structural variants** per generation—nearly matching the entire SNV burden and largely invisible to short-read sequencing—including 32 loci that mutated recurrently within this single family
- **4.4 centromeric *de novo* mutations** per generation within satellite repeats, plus **12.4 Y-chromosome events per male transmission**

![Squares for the new mutations of each class, a grid with mutations that arose after fertilization, and two bars for mutation rates](../assets/figures/ch09_fig08_hidden_mutations.png)

**Figure 9-8. New mutations seen with long reads.** (a) Each square is one mutation, and a partly filled square is a fraction of one. The numbers are averages per child. Most of the mutations in tandem repeats are invisible to short reads. The mutations of the Y chromosome occur only in sons. (b) Each square is one *de novo* SNV on the autosomes. Red ones (16%) arose after fertilization, and the others were already present in the sperm or egg. (c) The rate on the short arms of the acrocentric chromosomes is shown relative to autosomal euchromatin. Data: Porubsky et al. (2025) for (a) and (b), Lin et al. (2026) for (c).

Germline mutations confirmed a **75–81% paternal contribution**, driven by paternal age. By contrast, **16% of autosomal *de novo* SNVs (119 of 745)** arose as **postzygotic mosaic** mutations after fertilization (**Figure 9-8b**), displaying lower allele balance (<0.25), no parent-of-origin bias, and **no paternal age effect** (**Figure 9-9b–c**). Equally striking, none of the 27 euchromatic *de novo* structural variants detected in the pedigree coincided with meiotic crossovers, indicating that new euchromatic structural rearrangements frequently arise outside classical meiotic crossing over (a point explored further in Chapter 13).

![De novo variant counts, allele balance, parental age effects, and regional mutation rates in the CEPH 1463 pedigree](../assets/figures/Porubsky2025-Nature-Figure2.png)

**Figure 9-9. *De novo* variants across classes and genomic regions in the CEPH 1463 pedigree.** (a) Number of germline *de novo* SNVs, postzygotic SNVs, insertions (<50 bp), deletions (<50 bp), and tandem-repeat mutations in G2 parents and G3 children. (b) Allele-balance comparison across sequencing platforms showing germline SNVs clustering near 0.50 while postzygotic SNVs show lower allele balance (<0.25). (c) Strong paternal age effect for germline *de novo* SNVs but not postzygotic SNVs, compared with maternal age. (d) Estimated *de novo* SNV mutation rates by genomic region, showing significant excess in repetitive regions including segmental duplications, centromeres, and chromosome Y. Source: Porubsky, D. et al. (2025). Human *de novo* mutation rates from a four-generation pedigree reference. *Nature* ([DOI](https://doi.org/10.1038/s41586-025-08922-2)). License: CC BY 4.0.

### Lin et al. (2026): Elevated Mutation Rates on Acrocentric Short Arms

Extending phased assemblies across the same CEPH 1463 pedigree into the short arms of the five human acrocentric chromosomes (chromosomes 13, 14, 15, 21, and 22) revealed an even sharper regional disparity ([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035)). Acrocentric short arms—packed with ribosomal DNA arrays and shared segmental duplications—accumulated *de novo* SNVs at roughly a **10-fold higher mutation rate** than autosomal euchromatin (**Figure 9-8c**). At the same time, canonical allelic recombination was depleted on these short arms, whereas the authors directly observed an ectopic non-allelic homologous recombination event exchanging sequence between chromosomes 13 and 21 across a shared 630 kb segmental duplication. Together, the CEPH 1463 studies establish that the human germline mutation rate is not a single constant: repetitive regions—tandem repeats, centromeres, chromosome Y, and acrocentric short arms—evolve far more rapidly than the unique coding genome.

---

## Clinical Implications

### For Genetic Counseling

From the Icelandic trio cohorts, a father's age at conception predicts a steady increase in the baseline count of transmitted *de novo* mutations (**Table 9-4**).

**Table 9-4. Approximate *de novo* SNV burden across paternal ages at conception.**

| Father's Age | Additional Risk |
|--------------|----------------|
| 20 | Baseline mutation rate (~44 mutations) |
| 30 | +20 mutations (~45% increase) |
| 40 | +40 mutations (~90% increase) |
| 50 | +60 mutations (~140% increase) |

**Most mutations are harmless**, but risk of specific conditions increases in certain disorders.

### For Clinical Diagnosis

**When a child has a disorder not present in parents**:

**1. Look for *de novo* mutations** (**Figure 9-1b**):
- Sequence the family trio (affected child and both parents)
- Identify variants present in the child but absent from both parents
- Prioritize loss-of-function (LoF) or damaging missense variants in disease-relevant genes
- Validate candidates and check for low-level parental mosaicism

**2. Consider sequencing technology**:
- Short-read (Illumina): Misses repetitive regions
- Long-read: Comprehensive, includes centromeres and tandem repeats

**3. Check for mosaicism**:
- Low-level parental mosaicism can explain apparent *de novo* variants
- Important for recurrence risk counseling

---

## Identifying *De Novo* Variants: The Trio Approach

The standard clinical method for separating newly arisen mutations from inherited variation is **trio sequencing**, which sequences an affected child (the proband) together with both biological parents.

### Trio Sequencing Strategy

1. **Sequence**: Generate matched exome or genome reads for the proband, mother, and father.
2. **Compare**: Contrast every variant called in the child against the reads observed at the same coordinate in both parents.
3. **Select *de novo* candidates**: Retain variants present in the child, absent in both parents, and passing the quality-control thresholds in **Table 9-5** (**Figure 9-10** and the accompanying animation).

![Reads of a child, the mother and the father at four positions, with the number of reads that carry the variant](../assets/figures/ch09_fig10_trio.png)

**Figure 9-10. Four positions in a trio.** Each thin bar is a read, and the gray bar above the reads is the reference sequence. The variant is purple in (a), where it was inherited from a carrier, and red elsewhere. (a) The mother carries the variant too. (b) Only one read of the child shows it, which points to a sequencing error. (c) Two reads of the father show it, so a small part of his cells carries the variant. (d) Half of the child's reads and none of the parents' reads show it. Only this one is accepted as a *de novo* variant. The reads are invented.

### Quality Control Steps

Sequencing errors, alignment artifacts, and low-level parental mosaicism can all mimic genuine *de novo* mutations, so pipelines enforce strict read-level filters across all three family members (**Table 9-5**).

**Table 9-5. Standard quality-control filters for identifying *de novo* variants in trio sequencing.**

| Filter | Purpose | Typical Threshold |
|--------|---------|------------------|
| Read depth | Ensure reliable calls | >20× coverage |
| Allele balance | Check heterozygous ratio | 30–70% variant reads |
| Mapping quality | Avoid mismapped reads | MAPQ >30 |
| Parental absence | Confirm not inherited | 0 variant reads in parents |
| Validation | Confirm by Sanger or PCR | For clinical variants |

**False-positive sources**:
- Sequencing errors (**Figure 9-10b**), especially at low coverage
- Parental mosaicism (mutation in some parental cells, **Figure 9-10c**)
- Poor reference alignment in complex regions

<iframe src="../assets/animations/trio-de-novo.html" title="How reads from a child and both parents separate a de novo variant from inherited variants and errors" loading="lazy" style="display:block;width:100%;height:600px;margin:1.5em 0 1em;border:0">

![How reads from a child and both parents separate a de novo variant from inherited variants and errors](../assets/animations/trio-de-novo.png)

</iframe>

The animation applies these filters to four positions where the child seems to carry a new base. The first variant is also present in the mother, although her first few reads happen to miss it, which is why read depth matters. The second appears in a single read and is a sequencing error. The third is present in a small fraction of the father's reads, so he is a mosaic and could pass it on again. Only the fourth is seen in about half of the child's reads and in none of the reads from either parent.

---

## Evolutionary Perspective

### Mutation as the Engine of Evolution

**Short-term (per generation)**:
- Each person: ~50–200 new mutations
- Most neutral or slightly deleterious
- Rare beneficial mutations

**Long-term (over millennia)**:
- Beneficial mutations increase in frequency (positive selection)
- Deleterious mutations decrease (negative selection)
- Neutral mutations drift randomly

**Today's polymorphisms = yesterday's *de novo* mutations**

The common SNPs distinguishing populations were once *de novo* mutations in individuals thousands of years ago.

### Population-Level Effects

**As average paternal age increases**:

```
1900s Iceland: Average father age = 34.9 years
1980s Iceland: Average father age = 27.9 years
2010s Iceland: Average father age = 33.0 years
```

**Consequence**: Population-wide mutation rate fluctuates with demographics.

**Debate**: Does delayed reproduction increase disease burden?
- Pro: More mutations → more genetic disease
- Con: Most mutations are harmless; modern medicine compensates

---

## Comparing Inherited and *De Novo* Variants

Because inherited alleles have already passed through previous generations of natural selection whereas *de novo* mutations appear unfiltered in the current generation, the two classes differ sharply in abundance, detection strategy, and clinical interpretation (**Table 9-6**).

**Table 9-6. Contrasting properties of inherited and *de novo* genetic variants.**

| Feature | Inherited Variants | *De Novo* Variants |
|---------|-------------------|------------------|
| **Frequency** | ~4–5 million per genome | ~50–200 per genome |
| **Source** | Parents' genomes | New mutations during reproduction |
| **Age** | Can be ancient (millions of years) | Brand new (this generation) |
| **Detection** | Standard variant calling | Trio sequencing required |
| **Inheritance** | Follow Mendelian segregation | Not inherited (absent in parents) |
| **Clinical** | Common → complex traits; rare → Mendelian diseases | Severe developmental disorders; dominant *de novo* conditions |
| **Selection** | Already filtered by selection | Have not faced selection yet |

---

## Beyond Individual Mutations: An Evolutionary Perspective

We have focused on *de novo* variants in individuals, but these mutations are also the raw material for evolution. Over long timescales, individual mutations accumulate to create species differences and even entirely new genes.

### From Individuals to Species: Time Scales

The same mutational processes operate continuously across individual, population, species, and deep evolutionary timescales (**Table 9-7**).

**Table 9-7. Genetic variation across individual, population, species, and gene-origin timescales.**

| Scale | Timeframe | Example |
|-------|-----------|---------|
| Individual | This generation | Your ~50–200 *de novo* variants |
| Population | 100–10,000 generations | ABO blood types, lactose tolerance |
| Species | 100,000+ generations | Human–chimp fixed differences (~35 million SNVs) |
| New genes | 1–10 million years | Gene duplications, *de novo* gene birth |

### Three Mechanisms Drive Long-Term Evolution

**1. Accumulation of point mutations**

The same replication errors causing your *de novo* variants, accumulated over millions of years, create species boundaries ([Montañés et al. 2023, Molecular Biology and Evolution](https://doi.org/10.1093/molbev/msad098)). Humans and chimpanzees differ by ~35 million single-nucleotide changes, each starting as a *de novo* mutation in some ancestor (**Figure 9-11a**).

**2. Gene duplication creating new functions**

Genes can be duplicated by unequal crossing over or retrotransposition. Usually the duplicate copy degrades, but occasionally it evolves a new function. Classic example: the globin gene family (myoglobin, α-globin, β-globin, fetal γ-globin) all arose from ancient duplications of a single ancestral gene (**Figure 9-11b**). Each duplication allowed functional specialization—fetal hemoglobin has higher oxygen affinity for placental transfer, while adult hemoglobin optimizes oxygen delivery to tissues.

**3. *De novo* gene birth from non-coding DNA**

Entirely new genes can emerge from previously non-coding sequences. Recent comparative genomics studies show many species-specific genes arose this way, though most (~80%) are rapidly lost (**Figure 9-11c**). Survivors start small and gradually acquire function under selection ([Montañés et al. 2023, Molecular Biology and Evolution](https://doi.org/10.1093/molbev/msad098)).

![Stretches of human and chimpanzee DNA with one difference, a tree of globin genes, ten young genes of which two remain, and three FOXP2 proteins](../assets/figures/ch09_fig11_evolution.png)

**Figure 9-11. From new mutations to differences between species.** (a) Each small box is one base, and the colored boxes mark the position where the two species differ. About 35 million single-base differences in a genome of about 3.2 billion bases make about one difference in 90 bases. (b) Each open circle is a gene duplication. Myoglobin now works in muscle. Hemoglobin contains α-globin together with β-globin after birth or γ-globin before birth. The branch lengths have no meaning. (c) Most genes that arise from non-coding DNA disappear again (dashed), and a few remain (red). (d) The human and the Neanderthal protein have the same amino acids at both positions (red), and the chimpanzee protein has others.

### Case Study: *FOXP2* and Speech Evolution

The *FOXP2* gene illustrates how point mutations can drive major phenotypic changes. Discovered in a British family with severe speech disorder, *FOXP2* encodes a transcription factor critical for speech motor control ([Atkinson et al. 2018, Cell](https://doi.org/10.1016/j.cell.2018.06.048)).

The human FOXP2 protein differs from the chimpanzee protein by only two amino acids (at positions 303 and 325, **Figure 9-11d**). Originally thought to be a recent selective sweep enabling modern human language, genomic studies revealed these changes were already present in Neanderthals, indicating an older origin (>300,000 years ago). While no evidence exists for recent selection, these ancient changes likely contributed to vocal motor learning in the human lineage ([Atkinson et al. 2018, Cell](https://doi.org/10.1016/j.cell.2018.06.048)).

Recent work identified additional speech-related genes (*CHD3*, *SETD1A*, *WDR5*) through whole-genome sequencing of children with speech disorders, revealing that speech acquisition involves a regulatory network of genes co-expressed in the developing brain.

### The Connection: Micro to Macro

More than 99.99% of your four to five million genetic variants arrived from your parents through Mendelian segregation and meiotic recombination, whereas fewer than 0.01%—roughly 50 to 200 mutations depending on whether tandem repeats, centromeres, and acrocentric short arms are resolved with long reads—arose *de novo* in gametogenesis or early embryonic development. Paternal age dominates germline mutation counts (+1.51 mutations per year, accounting for 75–81% of transmitted events), maternal age adds a smaller but distinct contribution (+0.37 per year with regional C > G hotspots), and roughly 16% of autosomal *de novo* SNVs arise postzygotically without any paternal age effect. Clinically, careful trio sequencing with strict depth, allele-balance, mapping-quality, and parental mosaicism checks isolates these newly arisen mutations as a leading cause of severe developmental disorders.

Over evolutionary time, the exact same replication and repair errors that generate dozens of new changes in a single child provide the raw material for population polymorphisms, species divergence, gene duplications, and uniquely human traits such as speech. Once a *de novo* or inherited mutation lands in a critical gene, however, why does disrupting just a single chromosome copy cause severe disease in some disorders while remaining harmless in others? Chapter 10 turns to the molecular mechanisms of dominant alleles.
