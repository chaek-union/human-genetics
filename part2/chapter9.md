# Chapter 9. Transmission: How Variants Pass Through Generations

## Two Sources of Your Variants

When you were conceived, you received ~3.2 billion base pairs of DNA—half from each parent. Within that DNA are ~4–5 million variants that differ from the reference genome.

Where did they come from?

**Two sources**:

1. **Inherited variants** (>99.99%): Already in your parents' genomes, passed through sperm and egg, traveling through populations for generations

2. **Newly arisen (*de novo*) variants** (<0.01%): Brand-new mutations—occurred for the first time in you, not present in either parent

Understanding this distinction is crucial for genetics, medicine, and evolution (Figure 9-1). This chapter explores both.

![Family pedigree contrasting inherited genetic variants with newly arisen de novo variants](../assets/figures/fig9-1_v2.png)

**Figure 9-1. Inherited and *de novo* variants are the two sources of human genetic variation.** Pedigree symbols represent mother (circle), father (square), and unaffected child (white diamond). (a) Inherited variants (>99.99% of variants, ~4–5 million per genome; navy) are present in parents and transmitted across generations via Mendelian segregation. (b) *De novo* variants (<0.01%, ~50–200 per genome; coral) arise for the first time in the child during gametogenesis or early embryonic development, are absent in both parents, and are identified by trio sequencing. Coral here highlights newly arisen mutations rather than sequencing errors or pathogenicity.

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

This is **Mendelian segregation** directly observable in DNA sequences.

### Identity by Descent (IBD): Relatedness in DNA

When you inherit a DNA segment, you get an exact copy—**identity by descent (IBD)**. This reveals relationships:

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

Average: 50% IBD, but actual sharing varies (45–55% typical range), as illustrated alongside Mendelian segregation in Figure 9-2.

![Mendelian segregation of maternal and paternal chromosomes and identity by descent sharing between siblings](../assets/figures/fig9-2_v2.png)

**Figure 9-2. Mendelian segregation and identity by descent (IBD).** (a) During meiosis, each parent randomly transmits one of their two chromosomes (`M1`/`M2` maternal, `P1`/`P2` paternal; 50% each), yielding four equally likely combinations (25% each). At the *CFTR* locus (`M1 = A`, `M2 = G`, `P1 = P2 = G`), a child inherits `A/G` (50%) or `G/G` (50%). (b) Comparing two siblings across autosomal loci illustrates the three IBD states: sharing both parental copies (`IBD = 2`, 25%), sharing one maternal or paternal copy (`IBD = 1`, 50% total), or sharing neither copy (`IBD = 0`, 25%). Across the genome, siblings share an average of 50% IBD (typical range 45–55%).

### Recombination: Shuffling Between Generations

Chromosomes don't pass intact. During meiosis, **recombination** (crossing over) exchanges segments between the two parental chromosomes before transmission.

**Result**: Your mother's chromosome 1 is a mosaic:

```
Position 1–50 Mb:    From maternal grandmother
Position 50–200 Mb:  From maternal grandfather
Position 200–250 Mb: From maternal grandmother
```

**Impact** (Figure 9-3):
- Creates novel allele combinations
- Explains sibling diversity
- ~1–2 crossovers per chromosome per generation

![Meiotic recombination creating a three-segment mosaic chromosome 1 from maternal grandparents](../assets/figures/fig9-3_v2.png)

**Figure 9-3. Recombination creates mosaic chromosomes.** Illustrative example of chromosome 1 (0–250 Mb) undergoing two meiotic crossovers at 50 Mb and 200 Mb between the mother's maternal grandmother (navy) and maternal grandfather (amber) homologs. The transmitted chromosome 1 is a three-segment mosaic (0–50 Mb grandmother, 50–200 Mb grandfather, 200–250 Mb grandmother). Human chromosomes average approximately 1–2 crossovers per chromosome per generation, creating novel allele combinations and sibling diversity.

<iframe src="../assets/animations/grandparent-mosaic.html" title="How recombination mixes two grandparents into one chromosome, and how two siblings compare" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![How recombination mixes two grandparents into one chromosome, and how two siblings compare](../assets/animations/grandparent-mosaic.png)

</iframe>

The animation follows the example above. In a cell that forms an egg, the mother's two copies of chromosome 1 are duplicated, pair up, and exchange segments at 50 and 200 Mb. Only one of the four resulting chromatids enters the egg. The next egg goes through the same steps with a crossover at a different position, so a second child receives a different combination. Placing the two children's chromosomes side by side shows where both inherited DNA from the same grandparent. Those stretches are identical by descent.

### Common vs Rare Inherited Variants

| Feature | Common Variants (>1%) | Rare Variants (<1%) |
|---------|---------------------|-------------------|
| **Age** | Ancient (thousands–millions of years) | Recent (hundreds–thousands of years) |
| **Selection** | Survived selection → usually benign | May be deleterious, not yet eliminated |
| **Clinical** | Complex trait risk factors | Often cause Mendelian diseases |
| **Example** | *APOE* ε4 (~15% frequency, Alzheimer's risk) | Family-specific *BRCA1* nonsense mutations |

---

## *De Novo* Variants

### What Are They?

*De novo* variants are mutations that occurred for the first time in you—not present in either parent.

**Where they arise**:
- **Mostly in gametogenesis**: During sperm or egg formation
- **Sometimes postzygotic**: In early embryonic divisions (→ mosaicism)

**How many**: ~50–200 per person, depending on sequencing technology and what is counted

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

**Key finding**: Father's age at conception is the dominant factor in *de novo* mutation rate.

### The Biology

**Why males contribute more mutations**:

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

Each division creates an opportunity for replication errors, producing a stark contrast between paternal and maternal mutation accumulation (Figure 9-4).

![Germline cell divisions across parental age and accumulation of paternal and maternal de novo mutations](../assets/figures/fig9-4_v2.png)

**Figure 9-4. The paternal age effect drives *de novo* mutation accumulation.** (a) Continuous spermatogenesis after puberty accumulates germline cell divisions across age (amber), whereas oogenesis completes a fixed ~23 divisions before birth with oocytes arrested until ovulation (navy). (b) Additional *de novo* mutations accumulated after parental age 20 based on Jónsson et al. (2017; 1,548 trios, ~80% paternal origin): paternal age drives a strong increase (+1.51 mutations/year, 95% CI 1.45–1.57), whereas maternal age exerts a weaker but significant effect (+0.37 mutations/year, 95% CI 0.32–0.43). Shaded bands show slope 95% confidence intervals propagated from the age-20 baseline.

<iframe src="../assets/animations/parental-age.html" title="How new mutations build up in sperm and eggs between parental ages 20 and 40" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![How new mutations build up in sperm and eggs between parental ages 20 and 40](../assets/animations/parental-age.png)

</iframe>

The animation counts the mutations added after age 20. Each time a sperm stem cell divides, one daughter cell goes on to form sperm and the other remains a stem cell. A copying error in the remaining cell is therefore passed to every sperm made later, and new errors are added on top of it. Egg cells wait without dividing and gain mutations more slowly. The rates are those reported by Jónsson et al. (2017), described in the next section: 1.51 mutations per year of the father's age and 0.37 per year of the mother's age.

---

## Quantifying the Effect: Landmark Studies from Iceland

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

5. **Parent-of-origin ratio**: ~80% paternal (4:1 ratio, consistent with Kong et al. 2012)

Figure 9-4(b) summarizes these paternal and maternal age slopes; visual comparisons of paternal vs maternal age effects across all mutations and by mutation class appear in the original study ([Jónsson et al. 2017, Nature](https://doi.org/10.1038/nature24018), Figures 1e and 2c).

**Key implications**:

The discovery of maternal age effects and regional mutation hotspots fundamentally changed our understanding of human mutation. While paternal age remains the dominant factor (due to continuous cell divisions in spermatogenesis), maternal age also contributes—particularly for certain mutation types and in specific genomic regions. The regional C > G enrichment suggests distinctive mutational processes in aging oocytes, possibly related to double-strand break repair mechanisms.

### Porubsky et al. (2025): Long-Read Revolution

A recent study measured the most accurate rate of *de novo* variants (including all variant types) using long-read sequencing technologies ([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2)).

**New findings** (Figure 9-5):

1. **Higher total count**: 98–206 mutations per child
   - 74.5 SNVs
   - 65.3 indels or structural variants in tandem repeats (hard to detect with short reads)
   - 7.4 indels outside tandem repeats
   - 12.4 Y chromosome mutations (per male)

2. **75–81% paternal contribution** (confirmed with more precision)

3. **16% of *de novo* SNVs were postzygotic** (arose after fertilization)
   - No parent-of-origin bias
   - Can cause mosaicism

4. **Mutation hotspots**:
   - Tandem repeats (polymerase slippage), including 32 loci that mutated more than once in this family
   - Centromeres (satellite DNA)
   - Segmental duplications

5. **No link between crossovers and *de novo* structural variants**

![De novo variant counts, allele balance, parental age effects, and regional mutation rates in the CEPH 1463 pedigree](../assets/figures/Porubsky2025-Nature-Figure2.png)

**Figure 9-5. *De novo* variants across classes and genomic regions in the CEPH 1463 pedigree.** (a) Number of germline *de novo* SNVs, postzygotic SNVs, insertions (<50 bp), deletions (<50 bp), and tandem-repeat mutations in G2 parents and G3 children. (b) Allele-balance comparison across sequencing platforms showing germline SNVs clustering near 0.50 while postzygotic SNVs show lower allele balance (<0.25). (c) Strong paternal age effect for germline *de novo* SNVs but not postzygotic SNVs, compared with maternal age. (d) Estimated *de novo* SNV mutation rates by genomic region, showing significant excess in repetitive regions including segmental duplications, centromeres, and chromosome Y. Source: Porubsky, D. et al. (2025). Human *de novo* mutation rates from a four-generation pedigree reference. *Nature* ([DOI](https://doi.org/10.1038/s41586-025-08922-2)). License: CC BY 4.0.

---

## Clinical Implications

### For Genetic Counseling

**Paternal age considerations**:

| Father's Age | Additional Risk |
|--------------|----------------|
| 20 | Baseline mutation rate (~44 mutations) |
| 30 | +20 mutations (~45% increase) |
| 40 | +40 mutations (~90% increase) |
| 50 | +60 mutations (~140% increase) |

**Most mutations are harmless**, but risk of specific conditions increases in certain disorders.

### For Clinical Diagnosis

**When a child has a disorder not present in parents**:

**1. Look for *de novo* mutations** (Figure 9-1):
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

**Standard workflow**:

### Trio Sequencing Strategy

1. **Sequence**: The proband (affected child), mother, and father.
2. **Compare**: Contrast variants called in the child against variants present in both parents.
3. **Select *de novo* candidates**: Keep variants present in the child, absent in both parents, and passing the quality filters below (illustrated in the animation at the end of this section).

### Quality Control Steps

**Challenge**: Sequencing errors can look like *de novo* mutations.

**Filters applied**:

| Filter | Purpose | Typical Threshold |
|--------|---------|------------------|
| Read depth | Ensure reliable calls | >20× coverage |
| Allele balance | Check heterozygous ratio | 30–70% variant reads |
| Mapping quality | Avoid mismapped reads | MAPQ >30 |
| Parental absence | Confirm not inherited | 0 variant reads in parents |
| Validation | Confirm by Sanger or PCR | For clinical variants |

**False-positive sources**:
- Sequencing errors (especially at low coverage)
- Parental mosaicism (mutation in some parental cells)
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

## Summary Table: Inherited vs *De Novo*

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

| Scale | Timeframe | Example |
|-------|-----------|---------|
| Individual | This generation | Your ~50–200 *de novo* variants |
| Population | 100–10,000 generations | ABO blood types, lactose tolerance |
| Species | 100,000+ generations | Human–chimp fixed differences (~35 million SNVs) |
| New genes | 1–10 million years | Gene duplications, *de novo* gene birth |

### Three Mechanisms Drive Long-Term Evolution

**1. Accumulation of point mutations**

The same replication errors causing your *de novo* variants, accumulated over millions of years, create species boundaries ([Montañés et al. 2023, Molecular Biology and Evolution](https://doi.org/10.1093/molbev/msad098)). Humans and chimpanzees differ by ~35 million single-nucleotide changes, each starting as a *de novo* mutation in some ancestor.

**2. Gene duplication creating new functions**

Genes can be duplicated by unequal crossing over or retrotransposition. Usually the duplicate copy degrades, but occasionally it evolves a new function. Classic example: the globin gene family (myoglobin, α-globin, β-globin, fetal γ-globin) all arose from ancient duplications of a single ancestral gene. Each duplication allowed functional specialization—fetal hemoglobin has higher oxygen affinity for placental transfer, while adult hemoglobin optimizes oxygen delivery to tissues.

**3. *De novo* gene birth from non-coding DNA**

Entirely new genes can emerge from previously non-coding sequences. Recent comparative genomics studies show many species-specific genes arose this way, though most (~80%) are rapidly lost. Survivors start small and gradually acquire function under selection ([Montañés et al. 2023, Molecular Biology and Evolution](https://doi.org/10.1093/molbev/msad098)).

### Case Study: *FOXP2* and Speech Evolution

The *FOXP2* gene illustrates how point mutations can drive major phenotypic changes. Discovered in a British family with severe speech disorder, *FOXP2* encodes a transcription factor critical for speech motor control ([Atkinson et al. 2018, Cell](https://doi.org/10.1016/j.cell.2018.06.048)).

The human FOXP2 protein differs from the chimpanzee protein by only two amino acids (at positions 303 and 325). Originally thought to be a recent selective sweep enabling modern human language, genomic studies revealed these changes were already present in Neanderthals, indicating an older origin (>300,000 years ago). While no evidence exists for recent selection, these ancient changes likely contributed to vocal motor learning in the human lineage ([Atkinson et al. 2018, Cell](https://doi.org/10.1016/j.cell.2018.06.048)).

Recent work identified additional speech-related genes (*CHD3*, *SETD1A*, *WDR5*) through whole-genome sequencing of children with speech disorders, revealing that speech acquisition involves a regulatory network of genes co-expressed in the developing brain.

### The Connection: Micro to Macro

**Your *de novo* mutations**:
- ~50–200 new changes this generation
- Most neutral or slightly harmful
- Will likely disappear within a few generations

**Your ancestors' *de novo* mutations**:
- Some accumulated to distinguish humans from other primates
- Some created new genes through duplication
- Some enabled uniquely human traits like speech

The DNA replication errors adding ~1.5 mutations per year of your father's age (and ~0.4 per year of your mother's age) are the same molecular process that, over evolutionary time, created all genetic diversity—from individual differences to the origin of new species.

---

## Key Takeaways

- **Two sources of genetic variants**: More than 99.99% of your ~4–5 million variants are inherited from your parents via Mendelian segregation and meiotic recombination, whereas <0.01% (~50–200 per genome) arise *de novo* in gametogenesis or early embryonic development.
- **Paternal age dominates *de novo* mutation rates**: Continuous spermatogenesis causes fathers to contribute 75–81% of *de novo* mutations (+1.51 mutations/year), while maternal age exerts a smaller but significant effect (+0.37 mutations/year) with distinct regional C > G mutation hotspots.
- **Long-read sequencing reveals hidden *de novo* variation**: Long-read trio and multi-generation studies nearly double detected *de novo* variant counts (98–206 per child) by resolving tandem repeats, centromeres, and segmental duplications, and show that ~16% of *de novo* SNVs arise postzygotically.
- **Trio sequencing separates true *de novo* variants from artifacts**: Comparing proband reads against both parents with strict read-depth, allele-balance, mapping-quality, and mosaicism checks is essential for diagnosing severe developmental disorders and guiding recurrence counseling.
- **Individual mutations power long-term evolution**: Today's common polymorphisms began as ancestral *de novo* variants; over millions of years, point mutations, gene duplications, and *de novo* gene birth shape species differences and traits such as human speech.
