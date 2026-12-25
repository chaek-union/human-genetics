# Chapter 13. Structural Variation in Human Genomes

So far, we have been talking mainly about small changes in DNA—single-nucleotide variants (SNVs) or small insertions and deletions (indels). But the genome can undergo much bigger rearrangements called **structural variants (SVs)**. These involve chunks of DNA that are 50 nucleotides or longer—sometimes stretching into the thousands or even millions of base pairs.

Think of the genome as a book. SNVs are like single-letter typos: "cat" becomes "bat." But SVs? They are entire paragraphs being cut out, duplicated, flipped upside down, or moved to a different chapter. These large-scale changes can have dramatic effects on gene function, human genetic diversity, and disease risk.

This chapter introduces SVs using insights from a landmark short-read reference study that analyzed 14,891 human genomes to build gnomAD-SV ([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)), complemented by newer long-read pedigree, tandem-repeat, and comparative great-ape pangenome studies. We examine what SVs are, how they are classified, where they occur in the genome, how they form, and what impact they have on health and evolution.

---

## What Are Structural Variants?

**Structural variants** are DNA rearrangements that can include insertions (new DNA added), deletions (DNA removed), duplications (DNA copied), inversions (DNA flipped), or translocations (DNA moved between chromosomes). The key difference from SNVs is scale: while an SNV changes one letter, an SV can affect thousands to millions of letters at once.

These rearrangements can seriously disrupt genes or the regulatory elements that control them. Delete a critical exon, and the gene stops working. Duplicate a gene, and you might produce too much of its protein. Flip a regulatory region, and a gene might get turned on at the wrong time or in the wrong tissue. Understanding SVs is essential for understanding both normal genetic variation and disease.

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

**Complex SVs** involve multiple types of rearrangements happening together. For example, you might have an inversion flanked by copy-number changes, or **chromothripsis**—a catastrophic event where a chromosome shatters and gets pieced back together in a chaotic way. Depending on how the pieces reassemble, these can be copy-number-neutral or copy-number-altering (**Figure 13-1**).

![Classification of structural variant classes and cohort-level size, ancestry, and allele-frequency distributions in gnomAD-SV](../assets/figures/Collins2020-Nature-Fig1.png)

**Figure 13-1. Classification and population distribution of structural variants in gnomAD-SV.** (a) Structural variant classes grouped by copy-number effect: copy-number-altering deletions (DEL), duplications (DUP), and multiallelic copy-number variants (MCNV); other SVs including insertions (INS), inversions (INV), translocations (CTX), and complex SVs (CPX); and unresolved breakends (BND). (b, c) Cohort scale (14,237 genomes) and 433,371 discovered SVs compared with earlier projects. (d) Principal component analysis of common SVs separating ancestry groups. (e) Median of 7,439 SVs per genome across ancestries. (f) SV size distribution with peaks for Alu (~300 bp), SVA (~2,100 bp), and LINE1 (~6,000 bp) mobile element insertions. (g, h) Allele-count distribution and singleton proportion showing that larger SVs are increasingly rare. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

---

## Distribution of SVs

The gnomAD-SV dataset analyzed 14,237 genomes from diverse populations to understand how SVs are distributed across humanity (**Figure 13-1b–h**). The cohort was remarkably diverse: 54% of individuals were non-European, mainly of African or African American (35%), East Asian (9%), and Latino (9%) ancestry. This diversity matters because SV patterns differ across populations, reflecting their unique evolutionary histories ([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)).

### How Many SVs Does Each Person Have?

The study identified 433,371 different SVs across all genomes analyzed. But how many does a typical person carry? The median was **7,439 SVs per genome**—far more than the 3,441 SVs per genome estimated by the earlier 1000 Genomes Project, which used lower-coverage sequencing that missed many variants.

Think about that number: each of us carries over 7,000 structural rearrangements in our genome. Most don't cause problems—they are just part of normal human genetic variation. But a small fraction can contribute to disease.

### Size Matters

Most SVs are relatively small—under 10,000 base pairs—but there is interesting structure in the size distribution. When you plot the number of SVs at each size, distinct peaks appear at specific lengths. These peaks correspond to mobile element insertions:

- A peak around **300 base pairs** from Alu insertions
- A peak around **2,100 base pairs** from SVA insertions
- A peak around **6,000 base pairs** from LINE1 insertions

These mobile elements are constantly creating new insertions in human genomes, and their characteristic sizes show up clearly in the data.

### Rare Variants Dominate

Here is a striking finding: **49.8% of all SVs are singletons**—they appear in only one person out of 14,237. Why are so many SVs this rare? Partly because they are recent mutations that haven't had time to spread, and partly because many large SVs disrupt important genes. If an SV knocks out a gene you need for normal development or survival, you are less likely to pass it on. Natural selection keeps these harmful variants rare.

The pattern is clear in the data: larger SVs are rarer than smaller ones. A deletion removing 100 base pairs might be tolerable, but a deletion removing 100,000 base pairs that spans multiple genes? That is more likely to cause problems and less likely to stick around in the population.

### Population Structure

When a **principal component analysis (PCA)** was performed on 15,395 common SVs (variants found in multiple individuals), people clustered by genetic ancestry—African, European, East Asian, and Latino groups separated in the analysis. This tells us that SV patterns differ across populations, shaped by unique demographic histories like population bottlenecks, expansions, and migrations. Some SVs might be common in one population but rare or absent in another.

---

## Mechanisms of SV Formation

How do these large-scale rearrangements actually happen? Five major molecular mechanisms—**non-allelic homologous recombination (NAHR)**, **non-homologous end joining (NHEJ)**, **mobile element insertion (MEI)**, **fork stalling and template switching (FoSTeS)**, and **chromothripsis**—generate SVs, each leaving characteristic signatures in the genome (**Figure 13-2**).

![Five major molecular mechanisms generating structural variants in human genomes](../assets/figures/ch13_fig02_sv_mechanisms.png)

**Figure 13-2. Five major mechanisms generate structural variants in human genomes.** Panel colors identify each mechanism only and carry no quantitative scale. (a) Non-allelic homologous recombination (NAHR; teal) occurs when similar repeats flanking a region misalign during meiosis, producing a duplication (2×) on one chromosome and a deletion (0×) on the other. (b) Non-homologous end joining (NHEJ; amber) directly ligates double-strand breaks without a homologous template (blunt or 1–10 bp microhomology junctions), introducing small indels or joining different chromosomes into translocations. (c) Mobile element insertion (MEI; cyan) uses copy-and-paste retrotransposition (DNA → RNA → reverse-transcribed DNA inserted at a new locus), generating flanking target-site duplications (TSD, 2–20 bp) and characteristic size peaks for Alu (~300 bp), SVA (~2,100 bp), and LINE1 (~6,000 bp). (d) Fork stalling and template switching (FoSTeS; navy) occurs when a stalled replication fork switches to another fork or template via microhomology and back, producing complex rearrangements. (e) Chromothripsis (coral) shatters a chromosome into fragments followed by chaotic reassembly with lost pieces and clustered breakpoints—rare in healthy individuals but common in cancer.

### Non-Allelic Homologous Recombination (NAHR)

During meiosis—the cell division that produces sperm and eggs—chromosomes pair up and exchange segments in a process called recombination. Usually this works perfectly: matching sequences on each chromosome (homologous sequences) line up correctly and swap corresponding pieces.

But sometimes things go wrong. If two repetitive sequences that aren't actually at the same position—say, two Alu elements separated by thousands of base pairs—mistakenly pair up, recombination between them produces a deletion on one chromosome and a duplication on the other. This is **non-allelic homologous recombination (NAHR)**: homologous sequences that shouldn't recombine do anyway, because they are similar enough to trick the cellular machinery.

NAHR happens most often in regions with **segmental duplications**—large blocks of highly similar sequence scattered throughout the genome. The breakpoints (where the DNA breaks and rejoins) fall within these homologous regions, and the resulting SVs are typically deletions, duplications, or inversions. For example, phased long-read assemblies across the CEPH 1463 pedigree directly captured an ectopic NAHR exchange between acrocentric chromosomes 13 and 21 across a shared 630 kb segmental duplication ([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035)). Yet the same four-generation pedigree delivered an important surprise for single-copy regions of the genome: **none of the 27 euchromatic *de novo* structural variants (0 of 27) coincided with meiotic crossovers** ([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2)). While NAHR remains a central mechanism inside segmental duplications, many newly arising euchromatic structural variants instead originate through non-crossover repair, mobile elements, or replication-based mechanisms.

This animation follows one misaligned crossover event. Two nearly identical repeats lie on either side of gene A. When the chromosomes slip, repeat 2 of one chromosome pairs with repeat 1 of the other, and a crossover takes place inside the paired repeats. One chromosome ends up with two copies of gene A, and the other has none.

<iframe src="../assets/animations/misaligned-crossover.html" title="How a misaligned crossover makes a deletion and a duplication" loading="lazy" style="display:block;width:100%;height:534px;margin:1.5em 0 1em;border:0">

![How a misaligned crossover makes a deletion and a duplication](../assets/animations/misaligned-crossover.png)

</iframe>

### Non-Homologous End Joining (NHEJ)

What happens when a chromosome suffers a double-strand break—both strands of the DNA double helix snap? Cells have repair mechanisms, but they are not always precise. **Non-homologous end joining (NHEJ)** is a quick-and-dirty repair method: the cell glues the broken ends back together without looking for matching sequences to guide the repair.

This can work fine if the break is clean. But NHEJ often introduces small errors at the junction—tiny insertions or deletions. Sometimes the cell joins the wrong ends together, creating translocations (if pieces from different chromosomes get joined) or complex rearrangements.

NHEJ-mediated SVs show characteristic features: **microhomology** (just 1–10 matching base pairs) or completely blunt junctions at the breakpoints. Depending on what gets joined to what, these SVs can be copy-number-neutral (like a simple translocation) or copy-number-altering (if pieces are lost or duplicated).

### Mobile Element Insertion (MEI)

We mentioned Alu, LINE1, and SVA elements earlier. These **retrotransposons** create SVs through a "copy-and-paste" mechanism. Here is how it works:

1. The mobile element gets transcribed into RNA
2. That RNA is reverse-transcribed back into DNA
3. The new DNA copy inserts into a new location in the genome

The result is a copy-number gain—you have inserted new DNA that wasn't there before. These insertions create **target-site duplications (TSDs)**: short repeated sequences (2–20 base pairs) flanking the insertion, formed when the insertion machinery cuts the target DNA.

Mobile element insertions are common—we each carry hundreds of them—and they are constantly creating new genetic variation. The distinctive size peaks in the SV distribution we saw earlier come directly from these insertions.

This animation shows how an Alu element copies itself and where the target-site duplication comes from. The original Alu stays in place, and only its RNA copy travels. At the new site, the two DNA strands are cut a few bases apart. Reverse transcriptase builds the new DNA on the cut end, and when the single-stranded gaps are filled, the bases between the two cuts appear on both sides of the insertion.

<iframe src="../assets/animations/retrotransposon-insertion.html" title="How an Alu element copies itself into a new place" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![How an Alu element copies itself into a new place](../assets/animations/retrotransposon-insertion.png)

</iframe>

### Replication-Based Mechanisms (Fork Stalling and Template Switching)

DNA replication isn't always smooth. Sometimes the replication fork—the Y-shaped structure where DNA is being copied—stalls. Maybe it hits a difficult-to-replicate sequence, or there is damage in the DNA. When this happens, the replication machinery might switch to a different DNA template to finish copying, then switch back. This is called **fork stalling and template switching (FoSTeS)**.

If the machinery switches to the wrong template or switches multiple times, the result is a complex SV with multiple breakpoints and rearrangements. These can be copy-number-neutral (like inversions) or copy-number-altering (like duplications), and they tend to occur in **fragile sites**—regions of the genome that are prone to replication stress.

This animation follows the end of one new strand. Copying stops at damage in segment 4. The free end moves to another fork, where a few matching bases are enough to hold it, and copies segment 11. It then switches back and continues from segment 5. The finished strand reads 1, 2, 3, 11, 5, 6, so a single event has produced both a deletion and a duplication.

<iframe src="../assets/animations/template-switching.html" title="How a stalled replication fork switches templates" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![How a stalled replication fork switches templates](../assets/animations/template-switching.png)

</iframe>

### Chromothripsis

**Chromothripsis** is the most dramatic mechanism—the name literally means "chromosome shattering." In a single catastrophic event, a chromosome or chromosomal region breaks into dozens or hundreds of pieces. The cell's repair machinery then frantically tries to reassemble the pieces, but not always in the right order. The result is a complex SV with multiple breakpoints clustered in one region, often combining deletions, duplications, and inversions.

Chromothripsis is rare in healthy individuals but more common in cancer, where it can drive tumor evolution by disrupting multiple genes at once. When it does occur, it leaves a distinctive signature: many breakpoints concentrated in a small genomic region, with evidence of chaotic reassembly.

This animation shows one region of a chromosome breaking into 24 pieces. The pieces are joined end to end in a scrambled order. Some are flipped, and six are never rejoined and are lost. The ribbons at the end trace each piece from its old position to its new one: the breakpoints crowd into one region, while the rest of the chromosome is unchanged.

<iframe src="../assets/animations/chromosome-shattering.html" title="Chromothripsis: a chromosome shatters and is rejoined in the wrong order" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![Chromothripsis: a chromosome shatters and is rejoined in the wrong order](../assets/animations/chromosome-shattering.png)

</iframe>

---

## Impact of SVs

SVs don't just passively exist in the genome—they have functional consequences that can affect health and evolution. The impact depends on what type of SV it is and where it occurs.

### Gene Dosage Effects

Copy-number-altering SVs—deletions and duplications—directly affect **gene dosage**. When all SV types are counted, SVs account for **25–29% of the rare protein-truncating events in each genome** ([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)). The rest come from SNVs and small indels, so more than one in four of these events would be missed without SVs. When you delete an entire exon or gene, the result is complete loss of function from that allele, just as devastating as a premature stop codon.

Duplications can be harmful too. More isn't always better—having three copies of a gene instead of two can disrupt tightly regulated processes. Genes intolerant to loss-of-function SNVs (those with high pLI scores that we learned about earlier) also have fewer rare deletions and whole-gene duplications than expected. Both too little and too much gene product can be problematic.

### Structural Rearrangements

Copy-number-neutral SVs—inversions and translocations—don't change gene dosage, but they can still cause problems. An inversion might disrupt a gene by breaking it in the middle, or it might alter gene regulation by moving a gene away from its normal regulatory elements or placing it next to new ones. Selection acts on these variants too: in gnomAD-SV, even inversions that flip a whole gene were kept rarer than SVs outside genes, though the signal was weaker than for SVs that truncate a protein.

### Selection Pressure

Purifying selection scales directly with the predicted functional consequence of each SV class and aligns closely with SNV constraint across genes (**Figure 13-3**).

![Purifying selection across functional classes of structural variants and correlation with SNV constraint in gnomAD-SV](../assets/figures/Collins2020-Nature-Fig4.png)

**Figure 13-3. Natural selection acts differently on structural variants according to functional impact.** (a, b) Classes of SVs overlapping genes—predicted loss-of-function (pLoF), copy gain (CG), intragenic exon duplication (IED), and whole-gene inversion (INV)—and the number of genes altered per genome across 14,237 diverse human genomes. (c) Adjusted proportion of singletons (APS) for each class: zero matches intergenic SVs, whereas higher values indicate stronger purifying selection, peaking for protein-truncating SVs while intragenic exon duplications, whole-gene inversions, and promoter or intronic SVs show weaker positive selection signals and whole-gene duplications show no excess beyond size expectations. (d) Correlation between rare SV depletion and gene-level SNV constraint (LOEUF percentile), showing that genes depleted for protein-truncating SNVs are likewise depleted for rare protein-truncating SVs and, more modestly, whole-gene duplications. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

SVs that truncate a protein face the strongest negative selection—they are kept rare in the population because they reduce fitness. SVs in non-coding regions (like introns or promoters) face milder selection, since disrupting these regions is less likely to affect gene function.

Interestingly, the pattern mirrors what we see with SNVs: genes that are intolerant to SNVs are also intolerant to SVs. This makes sense—whether you disrupt a gene with a point mutation or by deleting it entirely, the result is loss of function, and selection weeds out variants that eliminate essential genes.

---

## Long-Read Frontiers: Tandem Repeats and Great-Ape Pangenomes

Short-read catalogs such as gnomAD-SV revealed the global scale and selective constraints of structural variation across 14,237 genomes, yet short reads break down inside repetitive loci where structural mutations occur most rapidly. Long-read pangenome assemblies now illuminate both rapidly mutating repeats within human populations and the deep evolutionary contrast between human SVs and those of our closest primate relatives.

### Population-Scale Tandem Repeat Dynamics (TRCompDB)

A **tandem repeat** is a stretch of DNA in which a short sequence motif repeats head-to-tail—spanning simple microsatellites to kilobase-scale variable-number tandem repeats. Using population-scale long-read assemblies from the Human Pangenome Reference Consortium (HPRC) and the Human Genome Structural Variation Consortium (HGSVC), [Gu et al. 2026, bioRxiv](https://doi.org/10.1101/2024.08.07.607105) assembled **TRCompDB**, cataloging **4.42 million non-centromeric tandem repeats** on GRCh38 (covering 4.2% of the human genome, and 4.16 million loci on T2T-CHM13). Earlier methods scored tandem repeats solely by total allele length, treating two alleles of identical length as identical variants. By resolving the exact **motif composition** inside every repeat tract, TRCompDB lifted observed heterozygosity **2.4-fold** over length-only calls and estimated locus-specific mutation rates across 4.04 million autosomal repeat loci.

### Evolutionary Impact in the Great-Ape Pan-Pangenome

Comparing human structural variation directly against our closest evolutionary relatives shows why large rearrangements carry disproportionate functional weight. By uniting 58 haplotype-resolved assemblies from 24 chimpanzees and 5 bonobos alongside 47 HPRC human genomes into a comparative **Pan-pangenome**, [Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619) found that structural variants are **170–260-fold more likely than SNVs** to cause high-impact functional changes. Equally revealing, human disease-associated tandem repeat loci are uniquely expanded in humans compared with chimpanzees. Because longer repeat tracts become increasingly prone to replication slippage across generations, this human-specific expansion helps explain the molecular basis of clinical **anticipation**—the phenomenon in which repeat-expansion disorders appear at earlier ages or with greater severity in successive generations (**Figure 13-4**).

![Great-ape Pan-pangenome phylogeny, TRCompDB motif-resolved tandem repeats, and human-specific repeat expansion with clinical anticipation](../assets/figures/ch13_fig04_pan_pangenome_tandem_repeats.png)

**Figure 13-4. Long-read assemblies resolve great-ape structural impact, tandem-repeat motif diversity, and human-specific repeat expansion.** (a) Comparative great-ape *Pan*-pangenome phylogeny uniting 47 HPRC human genomes (*Homo sapiens*, navy) with 58 haplotype-resolved assemblies from 24 chimpanzees (*Pan troglodytes*, teal) and 5 bonobos (*Pan paniscus*, amber; Rocha et al. 2026); across this comparative framework, structural variants are 170–260-fold more likely than single-nucleotide variants (SNVs) to cause high-impact functional changes (bottom track, coral vs grey). (b) Population-scale tandem-repeat resolution in TRCompDB across HPRC and HGSVC long-read assemblies (Gu et al. 2026): whereas short reads break down inside repetitive loci (top right), long-read assemblies span full repeat tracts; compared with earlier methods that scored alleles solely by total length—collapsing equal-length alleles with different internal sequences into one call (middle)—decoding exact internal motif composition (bottom) lifts observed heterozygosity 2.4-fold across 4.42 million non-centromeric tandem repeats on GRCh38 (4.2% of the human genome; 4.16 million on T2T-CHM13; locus-specific mutation rates across 4.04 million autosomal loci). (c) Human-specific tandem-repeat expansion and clinical anticipation (Rocha et al. 2026): compared side by side with chimpanzees (left), human disease-associated tandem repeat loci are uniquely expanded; across successive human generations (Gen I to Gen III, right), longer tracts become prone to replication slippage and lengthen further, producing earlier age of onset and greater clinical severity.

Across copy-number-altering events (deletions, duplications, insertions, and multiallelic CNVs), copy-number-neutral rearrangements (inversions, translocations, and complex SVs), and millions of polymorphic tandem repeats, large-scale variation shapes a major share of human genetic architecture. Each human genome carries thousands of mostly rare structural rearrangements generated by NAHR, NHEJ, mobile element insertion, FoSTeS, and chromothripsis; SVs account for 25–29% of rare protein-truncating events per genome, face purifying selection closely tracking SNV gene constraint (pLI and LOEUF), and exhibit dramatically higher per-variant functional impact than point mutations. With Part 2 complete, we have traced how single-gene Mendelian variants—from one-letter SNVs to megabase deletions—arise, segregate, and disrupt biology. Most common human traits and diseases, however, are not governed by a single broken gene; Part 3 turns to polygenic genetics and the complex traits shaped by thousands of variants acting together.
