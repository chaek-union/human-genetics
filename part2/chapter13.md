# Chapter 13. Structural Variation in Human Genomes

So far, we have been talking mainly about small changes in DNA—single-nucleotide variants (SNVs) or small insertions and deletions (indels). But the genome can undergo much bigger rearrangements called **structural variants (SVs)**. These involve chunks of DNA that are 50 nucleotides or longer—sometimes stretching into the thousands or even millions of base pairs.

Think of the genome as a book. SNVs are like single-letter typos: "cat" becomes "bat." But SVs? They are entire paragraphs being cut out, duplicated, flipped upside down, or moved to a different chapter. These large-scale changes can have dramatic effects on gene function, human genetic diversity, and disease risk.

This chapter introduces SVs using insights from a landmark short-read reference study that analyzed 14,891 human genomes to build gnomAD-SV, of which 14,237 passed quality control ([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)), complemented by newer long-read pedigree, tandem-repeat, and comparative great-ape pangenome studies. We examine what SVs are, how they are classified, where they occur in the genome, how they form, and what impact they have on health and evolution.

---

## What Are Structural Variants?

**Structural variants** are DNA rearrangements that can include insertions (new DNA added), deletions (DNA removed), duplications (DNA copied), inversions (DNA flipped), or translocations (DNA moved between chromosomes) (**Figure 13-1**). The key difference from SNVs is scale: while an SNV changes one letter, an SV can affect thousands to millions of letters at once.

![Rows of lettered segments that are lost, doubled, flipped or moved, three bars for mobile elements, and gene copies in three people](../assets/figures/ch13_fig01_types.png)

**Figure 13-1. Types of structural variants.** (a) Each letter is a segment of a chromosome, and its tip shows the direction. Purple is newly inserted DNA. (b) The lengths of the three main mobile elements. (c) Three people carry two, three or four copies of the same gene (yellow) on their two chromosomes (lines). (d) An inversion turns B and C around. A translocation swaps the ends of two chromosomes. (e) A complex variant combines several changes, here a deletion and an inversion.

These rearrangements can seriously disrupt genes or the regulatory elements that control them. Delete a critical exon, and the gene stops working (**Figure 13-2a**). Duplicate a gene, and you might produce too much of its protein (**Figure 13-2b**). Flip a regulatory region, and a gene might get turned on at the wrong time or in the wrong tissue (**Figure 13-2c**). Understanding SVs is essential for understanding both normal genetic variation and disease.

![A gene that loses one of four exons, a gene that is doubled, and an enhancer that moves next to another gene](../assets/figures/ch13_fig02_effects.png)

**Figure 13-2. Structural variants can change genes.** (a) A deletion removes one exon (dashed frame), and no working protein is made. (b) A duplication makes a second gene copy, and the cell makes more protein (green). (c) The dashed frame holds an enhancer and a boundary, which normally keeps the enhancer away from the yellow gene. An inversion of this part puts the enhancer next to the yellow gene, and the gene makes mRNA. All three are simplified examples.

---

## Classification of SVs

SVs can be grouped based on whether they change the total amount of DNA in the genome—what we call **copy number**. Some SVs add or remove DNA, while others rearrange it without changing the total amount.

### Copy-Number-Altering SVs

These variants—termed **copy-number variants (CNVs)** when they delete or duplicate genomic segments—change how much DNA you have:

**Deletions (DEL)** remove a segment of DNA. If you delete part of a gene, you lose that genetic information, reducing gene dosage—the amount of protein that gene can make. For example, if a deletion removes one copy of a gene in a heterozygous individual, you are left with only one functional copy instead of two.

**Duplications (DUP)** create an extra copy of a DNA segment. Now you have more of that sequence than you should, increasing gene dosage. Some duplications are tandem (the extra copy sits right next to the original), while others insert elsewhere in the genome.

**Insertions (INS)** add new DNA that wasn't there before. Often these come from **mobile elements**—chunks of DNA that can copy themselves and jump to new locations. The three main types are:
- **Alu elements**: Short sequences, about 300 base pairs, that are the most abundant mobile elements in our genome
- **LINE1 (Long Interspersed Nuclear Element 1)**: Longer sequences, around 6,000 base pairs
- **SVA (SINE-VNTR-Alu)**: Composite elements, about 2,100 base pairs, that combine features of other repetitive sequences

These mobile elements leave distinctive signatures in the genome, which we will see in the population data below.

**Multiallelic Copy-Number Variants (MCNVs)** are regions where different people have different numbers of copies. You might have 2 copies of a region, your friend might have 3, and someone else might have 4. These show complex patterns of dosage variation across populations.

### Copy-Number-Neutral SVs

These variants rearrange DNA without changing the total amount:

**Inversions (INV)** flip a DNA segment 180 degrees. The same bases are there, but they are now in reverse orientation. Imagine reading a sentence backwards—the letters are all present, but the meaning changes.

**Translocations (CTX)** swap DNA segments between different chromosomes. You are not losing or gaining total DNA; it is just being moved around. You may also see the abbreviation BND, which stands for "breakend." In gnomAD-SV it marks a single breakpoint whose full rearrangement could not be worked out, and these were left out of the analysis.

**Complex SVs** involve multiple types of rearrangements happening together. For example, you might have an inversion flanked by copy-number changes, or **chromothripsis**—a catastrophic event where a chromosome shatters and gets pieced back together in a chaotic way. Depending on how the pieces reassemble, these can be copy-number-neutral or copy-number-altering (**Figure 13-3**).

![Classification of structural variant classes and cohort-level size, ancestry, and allele-frequency distributions in gnomAD-SV](../assets/figures/Collins2020-Nature-Fig1.png)

**Figure 13-3. Classification and population distribution of structural variants in gnomAD-SV.** (a) Structural variant classes grouped by copy-number effect: copy-number-altering deletions (DEL), duplications (DUP), and multiallelic copy-number variants (MCNV); other SVs including insertions (INS), inversions (INV), translocations (CTX), and complex SVs (CPX); and unresolved breakends (BND). (b, c) Cohort scale (14,237 genomes) and 433,371 discovered SVs compared with earlier projects. (d) Principal component analysis of common SVs separating ancestry groups. (e) Median of 7,439 SVs per genome across ancestries. (f) SV size distribution with peaks for Alu (~300 bp), SVA (~2,100 bp), and LINE1 (~6,000 bp) mobile element insertions. (g, h) Allele-count distribution and singleton proportion showing that larger SVs are increasingly rare. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

---

## Distribution of SVs

After quality control, the gnomAD-SV dataset kept 14,237 of the 14,891 genomes, from diverse populations, to understand how SVs are distributed across humanity (**Figure 13-3b–h**). The cohort was remarkably diverse: 54% of individuals were non-European, mainly of African or African American (35%), East Asian (9%), and Latino (9%) ancestry (**Figure 13-4a**). This diversity matters because SV patterns differ across populations, reflecting their unique evolutionary histories ([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)).

### How Many SVs Does Each Person Have?

The study identified 433,371 different SVs across all genomes analyzed. But how many does a typical person carry? The median was **7,439 SVs per genome**—far more than the 3,441 SVs per genome estimated by the earlier 1000 Genomes Project (**Figure 13-4b**), which used lower-coverage sequencing that missed many variants.

Think about that number: each of us carries over 7,000 structural rearrangements in our genome. Most don't cause problems—they are just part of normal human genetic variation. But a small fraction can contribute to disease.

### Size Matters

Most SVs are relatively small—under 10,000 base pairs—but there is interesting structure in the size distribution. When you plot the number of SVs at each size, distinct peaks appear at specific lengths. These peaks correspond to mobile element insertions:

- A peak around **300 base pairs** from Alu insertions
- A peak around **2,100 base pairs** from SVA insertions
- A peak around **6,000 base pairs** from LINE1 insertions

These mobile elements are constantly creating new insertions in human genomes, and their characteristic sizes show up clearly in the data.

### Rare Variants Dominate

Here is a striking finding: **49.8% of all SVs are singletons**—they appear in only one person out of 14,237 (**Figure 13-4c**). Why are so many SVs this rare? Partly because they are recent mutations that haven't had time to spread, and partly because many large SVs disrupt important genes. If an SV knocks out a gene you need for normal development or survival, you are less likely to pass it on. Natural selection keeps these harmful variants rare.

![A crowd of 100 people in five colors, two blocks of squares of different size, and a grid of 500 squares of which half are red](../assets/figures/ch13_fig04_per_person.png)

**Figure 13-4. Structural variants in people.** (a) The ancestry of the gnomAD-SV cohort, drawn as 100 people. (b) The number of structural variants found in one genome. Each square is 20 variants. The smaller number comes from sequencing at lower coverage. (c) Each square is 0.2% of all structural variants. Those found in only one person are red. Data: Collins et al. (2020).

The pattern is clear in the data: larger SVs are rarer than smaller ones. A deletion removing 100 base pairs might be tolerable, but a deletion removing 100,000 base pairs that spans multiple genes? That is more likely to cause problems and less likely to stick around in the population.

### Population Structure

When a **principal component analysis (PCA)** was performed on 15,395 common SVs (variants found in multiple individuals), people clustered by genetic ancestry—African, European, East Asian, and Latino groups separated in the analysis. This tells us that SV patterns differ across populations, shaped by unique demographic histories like population bottlenecks, expansions, and migrations. Some SVs might be common in one population but rare or absent in another.

---

## Mechanisms of SV Formation

How do these large-scale rearrangements actually happen? Five major molecular mechanisms—**non-allelic homologous recombination (NAHR)**, **non-homologous end joining (NHEJ)**, **mobile element insertion (MEI)**, **fork stalling and template switching (FoSTeS)**, and **chromothripsis**—generate SVs, each leaving characteristic signatures in the genome.

### Non-Allelic Homologous Recombination (NAHR)

During meiosis—the cell division that produces sperm and eggs—chromosomes pair up and exchange segments in a process called recombination. Usually this works perfectly: matching sequences on each chromosome (homologous sequences) line up correctly and swap corresponding pieces.

But sometimes things go wrong. If two repetitive sequences that aren't actually at the same position—say, two Alu elements separated by thousands of base pairs—mistakenly pair up, recombination between them produces a deletion on one chromosome and a duplication on the other (**Figure 13-5a,b**). This is **non-allelic homologous recombination (NAHR)**: homologous sequences that shouldn't recombine do anyway, because they are similar enough to trick the cellular machinery.

NAHR happens most often in regions with **segmental duplications**—large blocks of highly similar sequence scattered throughout the genome. The breakpoints (where the DNA breaks and rejoins) fall within these homologous regions, and the resulting SVs are typically deletions, duplications, or inversions. For example, phased long-read assemblies across the CEPH 1463 pedigree directly captured an ectopic NAHR exchange between acrocentric chromosomes 13 and 21 across a shared 630 kb segmental duplication ([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035); **Figure 13-5c**). Yet the same four-generation pedigree delivered an important surprise for single-copy regions of the genome: **none of the 27 euchromatic *de novo* structural variants (0 of 27) coincided with meiotic crossovers** ([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2); **Figure 13-5d**). While NAHR remains a central mechanism inside segmental duplications, many newly arising euchromatic structural variants instead originate through non-crossover repair, mobile elements, or replication-based mechanisms.

![Two chromosomes paired one repeat out of step with a crossover, the two products, chromosomes 13 and 21, and 27 circles](../assets/figures/ch13_fig05_nahr.png)

**Figure 13-5. Non-allelic homologous recombination.** (a) Two chromosomes (dark and pale blue) carry gene A between two similar repeats (yellow). Repeat 2 of one pairs with repeat 1 of the other, and they cross over. (b) One product has gene A twice, and the other has lost it. (c) An exchange (cross) between chromosomes 13 and 21 in one family. The shared segment (red) is drawn larger than its real size, and its position is schematic. (d) Each circle is one *de novo* structural variant from a four-generation family. None of the 27 lay at a meiotic crossover.

This animation follows one misaligned crossover event. Two nearly identical repeats lie on either side of gene A. When the chromosomes slip, repeat 2 of one chromosome pairs with repeat 1 of the other, and a crossover takes place inside the paired repeats. One chromosome ends up with two copies of gene A, and the other has none.

<iframe src="../assets/animations/misaligned-crossover.html" title="How a misaligned crossover makes a deletion and a duplication" loading="lazy" style="display:block;width:100%;height:534px;margin:1.5em 0 1em;border:0">

![How a misaligned crossover makes a deletion and a duplication](../assets/animations/misaligned-crossover.png)

</iframe>

### Non-Homologous End Joining (NHEJ)

What happens when a chromosome suffers a double-strand break—both strands of the DNA double helix snap (**Figure 13-6a**)? Cells have repair mechanisms, but they are not always precise. **Non-homologous end joining (NHEJ)** is a quick-and-dirty repair method: the cell glues the broken ends back together without looking for matching sequences to guide the repair.

This can work fine if the break is clean. But NHEJ often introduces small errors at the junction—tiny insertions or deletions (**Figure 13-6b**). Sometimes the cell joins the wrong ends together, creating translocations (if pieces from different chromosomes get joined; **Figure 13-6c**) or complex rearrangements.

NHEJ-mediated SVs show characteristic features: **microhomology** (just 1–10 matching base pairs; **Figure 13-6d**) or completely blunt junctions at the breakpoints. Depending on what gets joined to what, these SVs can be copy-number-neutral (like a simple translocation) or copy-number-altering (if pieces are lost or duplicated).

![Two pieces of double-stranded DNA with a red star between them, a joint without two bases, two chromosomes that swap ends, and two ends that share GT](../assets/figures/ch13_fig06_nhej.png)

**Figure 13-6. Non-homologous end joining.** The sequences are invented. (a) The red star is a double-strand break. (b) The ends are joined (red line), but the T and C on either side of the break are gone. (c) Two chromosomes break at the same time (zigzag lines), and each end is joined to the wrong partner. (d) Both ends carry the bases GT (red frames). They pair there, and only one GT is left in the joined DNA.

### Mobile Element Insertion (MEI)

We mentioned Alu, LINE1, and SVA elements earlier. These **retrotransposons** create SVs through a "copy-and-paste" mechanism. Here is how it works:

1. The mobile element gets transcribed into RNA
2. That RNA is reverse-transcribed back into DNA
3. The new DNA copy inserts into a new location in the genome (**Figure 13-7a**)

The result is a copy-number gain—you have inserted new DNA that wasn't there before. These insertions create **target-site duplications (TSDs)**: short repeated sequences (2–20 base pairs) flanking the insertion, formed when the insertion machinery cuts the target DNA (**Figure 13-7b**).

Mobile element insertions are common—we each carry hundreds of them—and they are constantly creating new genetic variation. The distinctive size peaks in the SV distribution we saw earlier come directly from these insertions.

![An Alu element, its RNA copy and a new Alu at another place, and a DNA sequence whose eight middle bases appear on both sides of the new Alu](../assets/figures/ch13_fig07_mobile.png)

**Figure 13-7. How an Alu element copies itself.** (a) The original element stays in place. Its RNA copy is turned back into DNA at another place in the genome. Yellow parts are the target-site duplications, drawn much larger than their real size. (b) The two strands of the target are cut a few bases apart (red lines). After the gaps are filled, the bases between the cuts (bright) stand on both sides of the new Alu (yellow frames). The sequence and the length of eight bases are an example.

This animation shows how an Alu element copies itself and where the target-site duplication comes from. The original Alu stays in place, and only its RNA copy travels. At the new site, the two DNA strands are cut a few bases apart. Reverse transcriptase builds the new DNA on the cut end, and when the single-stranded gaps are filled, the bases between the two cuts appear on both sides of the insertion.

<iframe src="../assets/animations/retrotransposon-insertion.html" title="How an Alu element copies itself into a new place" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![How an Alu element copies itself into a new place](../assets/animations/retrotransposon-insertion.png)

</iframe>

### Replication-Based Mechanisms (Fork Stalling and Template Switching)

DNA replication isn't always smooth. Sometimes the replication fork—the Y-shaped structure where DNA is being copied—stalls. Maybe it hits a difficult-to-replicate sequence, or there is damage in the DNA. When this happens, the replication machinery might switch to a different DNA template to finish copying, then switch back. This is called **fork stalling and template switching (FoSTeS)** (**Figure 13-8a**).

If the machinery switches to the wrong template or switches multiple times, the result is a complex SV with multiple breakpoints and rearrangements. These can be copy-number-neutral (like inversions) or copy-number-altering (like duplications), and they tend to occur in **fragile sites**—regions of the genome that are prone to replication stress.

This animation follows the end of one new strand. Copying stops at damage in segment 4. The free end moves to another fork, where a few matching bases are enough to hold it, and copies segment 11. It then switches back and continues from segment 5. The finished strand reads 1, 2, 3, 11, 5, 6, so a single event has produced both a deletion and a duplication.

<iframe src="../assets/animations/template-switching.html" title="How a stalled replication fork switches templates" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![How a stalled replication fork switches templates](../assets/animations/template-switching.png)

</iframe>

### Chromothripsis

**Chromothripsis** is the most dramatic mechanism—the name literally means "chromosome shattering." In a single catastrophic event, a chromosome or chromosomal region breaks into dozens or hundreds of pieces. The cell's repair machinery then frantically tries to reassemble the pieces, but not always in the right order. The result is a complex SV with multiple breakpoints clustered in one region, often combining deletions, duplications, and inversions (**Figure 13-8b**).

Chromothripsis is rare in healthy individuals but more common in cancer, where it can drive tumor evolution by disrupting multiple genes at once. When it does occur, it leaves a distinctive signature: many breakpoints concentrated in a small genomic region, with evidence of chaotic reassembly.

![Two rows of numbered segments joined by a line that jumps between them, and a chromosome whose colored pieces are connected by ribbons to new positions](../assets/figures/ch13_fig08_complex.png)

**Figure 13-8. Two ways to make a complex variant.** (a) Copying (dark line) stops at damage in segment 4 (star), continues on segment 11 of another template, and returns to segment 5. The new strand has lost segment 4 and gained segment 11. (b) Part of a chromosome breaks into 14 pieces in this example. Ribbons connect each piece with its new place, and a twisted ribbon is a flipped piece. Pieces marked with a cross are lost.

This animation shows one region of a chromosome breaking into 24 pieces. The pieces are joined end to end in a scrambled order. Some are flipped, and six are never rejoined and are lost. The ribbons at the end trace each piece from its old position to its new one: the breakpoints crowd into one region, while the rest of the chromosome is unchanged.

<iframe src="../assets/animations/chromosome-shattering.html" title="Chromothripsis: a chromosome shatters and is rejoined in the wrong order" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![Chromothripsis: a chromosome shatters and is rejoined in the wrong order](../assets/animations/chromosome-shattering.png)

</iframe>

---

## Impact of SVs

SVs don't just passively exist in the genome—they have functional consequences that can affect health and evolution. The impact depends on what type of SV it is and where it occurs.

### Gene Dosage Effects

Copy-number-altering SVs—deletions and duplications—directly affect **gene dosage**. When all SV types are counted, SVs account for **25–29% of the rare protein-truncating events in each genome** ([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8); **Figure 13-9a**). The rest come from SNVs and small indels, so more than one in four of these events would be missed without SVs. When you delete an entire exon or gene, the result is complete loss of function from that allele, just as devastating as a premature stop codon.

Duplications can be harmful too. More isn't always better—having three copies of a gene instead of two can disrupt tightly regulated processes. Genes intolerant to loss-of-function SNVs (those with high pLI scores that we learned about earlier) also have fewer rare deletions and whole-gene duplications than expected. Both too little and too much gene product can be problematic (**Figure 13-9b**).

### Structural Rearrangements

Copy-number-neutral SVs—inversions and translocations—don't change gene dosage, but they can still cause problems. An inversion might disrupt a gene by breaking it in the middle (**Figure 13-9c**), or it might alter gene regulation by moving a gene away from its normal regulatory elements or placing it next to new ones. Selection acts on these variants too: in gnomAD-SV, even inversions that flip a whole gene were kept rarer than SVs outside genes, though the signal was weaker than for SVs that truncate a protein.

![A grid of 100 squares with about a quarter in red, three bars of protein amount, and a gene with two exons turned around](../assets/figures/ch13_fig09_impact.png)

**Figure 13-9. Structural variants and gene function.** (a) Each square is 1% of the rare protein-truncating events in a genome. Structural variants cause 25% (red) to 29% (with the pale red squares), and SNVs and small indels cause the rest (grey). (b) For some genes, only the amount of protein from two copies (green bar) is in the right range (green band). The amounts are illustrative. (c) An inversion with both ends inside a gene (dashed frames) turns two exons around, so the gene can no longer be read correctly. Data for (a): Collins et al. (2020).

### Selection Pressure

Purifying selection scales directly with the predicted functional consequence of each SV class and aligns closely with SNV constraint across genes (**Figure 13-10**).

![Purifying selection across functional classes of structural variants and correlation with SNV constraint in gnomAD-SV](../assets/figures/Collins2020-Nature-Fig4.png)

**Figure 13-10. Natural selection acts differently on structural variants according to functional impact.** (a, b) Classes of SVs overlapping genes—predicted loss-of-function (pLoF), copy gain (CG), intragenic exon duplication (IED), and whole-gene inversion (INV)—and the number of genes altered per genome across 14,237 diverse human genomes. (c) Adjusted proportion of singletons (APS) for each class: zero matches intergenic SVs, whereas higher values indicate stronger purifying selection, peaking for protein-truncating SVs while intragenic exon duplications, whole-gene inversions, and promoter or intronic SVs show weaker positive selection signals and whole-gene duplications show no excess beyond size expectations. (d) Correlation between rare SV depletion and gene-level SNV constraint (LOEUF percentile), showing that genes depleted for protein-truncating SNVs are likewise depleted for rare protein-truncating SVs and, more modestly, whole-gene duplications. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

SVs that truncate a protein face the strongest negative selection—they are kept rare in the population because they reduce fitness. SVs in non-coding regions (like introns or promoters) face milder selection, since disrupting these regions is less likely to affect gene function.

Interestingly, the pattern mirrors what we see with SNVs: genes that are intolerant to SNVs are also intolerant to SVs. This makes sense—whether you disrupt a gene with a point mutation or by deleting it entirely, the result is loss of function, and selection weeds out variants that eliminate essential genes.

---

## Long-Read Frontiers: Tandem Repeats and Great-Ape Pangenomes

Short-read catalogs such as gnomAD-SV revealed the global scale and selective constraints of structural variation across 14,237 genomes, yet short reads break down inside repetitive loci where structural mutations occur most rapidly (**Figure 13-11a**). Long-read pangenome assemblies now illuminate both rapidly mutating repeats within human populations and the deep evolutionary contrast between human SVs and those of our closest primate relatives.

### Population-Scale Tandem Repeat Dynamics (TRCompDB)

A **tandem repeat** is a stretch of DNA in which a short sequence motif repeats head-to-tail—spanning simple microsatellites to kilobase-scale variable-number tandem repeats. Using population-scale long-read assemblies from the Human Pangenome Reference Consortium (HPRC) and the Human Genome Structural Variation Consortium (HGSVC), [Gu et al. 2026, bioRxiv](https://doi.org/10.1101/2024.08.07.607105) assembled **TRCompDB**, cataloging **4.42 million non-centromeric tandem repeats** on GRCh38 (covering 4.2% of the human genome, and 4.16 million loci on T2T-CHM13). Earlier methods scored tandem repeats solely by total allele length, treating two alleles of identical length as identical variants (**Figure 13-11b**). By resolving the exact **motif composition** inside every repeat tract, TRCompDB lifted observed heterozygosity **2.4-fold** over length-only calls (**Figure 13-11c**) and estimated locus-specific mutation rates across 4.04 million autosomal repeat loci.

![Short and long reads below a DNA segment with a repeat, two rows of ten three-letter motifs, and two bars](../assets/figures/ch13_fig11_tandem_repeats.png)

**Figure 13-11. Reading tandem repeats.** (a) Short reads (blue) fit only in the unique DNA beside the repeat. Reads from inside the repeat (dashed) match many positions. Long reads (purple) cover the whole repeat. (b) Two invented alleles with ten motifs each. Their lengths are equal, but three motifs of allele 2 are CAA (green) and not CAG. A method that measures only length sees one allele. (c) Observed heterozygosity when alleles are compared by length only and by their motifs. The length-only value is set to 1. Data for (c): Gu et al. (2026).

### Evolutionary Impact in the Great-Ape Pan-Pangenome

Comparing human structural variation directly against our closest evolutionary relatives shows why large rearrangements carry disproportionate functional weight. By uniting 58 haplotype-resolved assemblies from 24 chimpanzees and 5 bonobos alongside 47 HPRC human genomes into a comparative **Pan-pangenome** (**Figure 13-12a**), [Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619) found that structural variants are **170–260-fold more likely than SNVs** to cause high-impact functional changes (**Figure 13-12b**). Equally revealing, human disease-associated tandem repeat loci are uniquely expanded in humans compared with chimpanzees (**Figure 13-12c**). Because longer repeat tracts become increasingly prone to replication slippage across generations, this human-specific expansion helps explain the molecular basis of clinical **anticipation**—the phenomenon in which repeat-expansion disorders appear at earlier ages or with greater severity in successive generations (**Figure 13-12d**).

![A tree with a human, a chimpanzee and a bonobo, one blue square and a block of red squares, short and long repeats, and a family with growing repeats](../assets/figures/ch13_fig12_apes.png)

**Figure 13-12. Structural variants in humans and other apes.** (a) The genomes in the comparison. Those of chimpanzees and bonobos gave 58 assemblies. (b) The chance that one variant has a strong effect on function. The blue square is the chance for an SNV, and the red squares are 170 (dark) to 260 (with the pale ones) times that chance. (c) Repeats at human disease loci (yellow) are longer in humans than in chimpanzees. (d) A repeat that grows from grandfather (square) to mother (circle) to child (diamond) causes disease earlier in life in each generation. The numbers of repeats in (c) and (d) are illustrative. Data: Rocha et al. (2026).

Across copy-number-altering events (deletions, duplications, insertions, and multiallelic CNVs), copy-number-neutral rearrangements (inversions, translocations, and complex SVs), and millions of polymorphic tandem repeats, large-scale variation shapes a major share of human genetic architecture. Each human genome carries thousands of mostly rare structural rearrangements generated by NAHR, NHEJ, mobile element insertion, FoSTeS, and chromothripsis; SVs account for 25–29% of rare protein-truncating events per genome, face purifying selection closely tracking SNV gene constraint (pLI and LOEUF), and exhibit dramatically higher per-variant functional impact than point mutations. With Part 2 complete, we have traced how single-gene Mendelian variants—from one-letter SNVs to megabase deletions—arise, segregate, and disrupt biology. Most common human traits and diseases, however, are not governed by a single broken gene; Part 3 turns to polygenic genetics and the complex traits shaped by thousands of variants acting together.
