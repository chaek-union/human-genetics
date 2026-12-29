# Chapter 28. Gene Regulation: How Cells Read the Same Book Differently

Your liver cells and your neurons have exactly the same DNA. So do your immune cells, your skin cells, and every other cell in your body. They all carry the same 20,000 protein-coding genes. Yet a liver cell looks nothing like a neuron, and a T cell behaves completely differently from a muscle cell.

How is this possible? The answer is **gene regulation**—the process that controls which genes are turned on or off in each cell type. Think of the genome as a massive library. Every cell has access to the same collection of books, but each cell type reads a different subset. Neurons read the synapse chapter. Liver cells read the metabolism chapter. Immune cells read the defense chapter (**Figure 28-1**).

![Four cells, each next to the same row of five genes, with a different gene colored and making mRNA in each cell](../assets/figures/ch28_fig01_cells.png)

**Figure 28-1. The same genes, read differently.** Each row is the same stretch of DNA in another cell type. Colored genes are switched on and make mRNA (waves in the same color), and white genes are silent. Each cell type reads its own special genes. Housekeeping genes, which every cell needs, are on in all four. The genes are drawn side by side only for the picture.

Gene regulation determines what a cell is and what it does, governing how much, when, and where every gene is expressed rather than merely toggling genes on or off. Understanding gene regulation is essential for interpreting human genetic variation, because most disease-associated variants alter *when* and *how much* genes are expressed rather than changing protein sequences.

---

## The Central Dogma, Revisited

The classic central dogma says: DNA → RNA → protein. That's true, but incomplete. The interesting question isn't *can* DNA be transcribed into RNA—it's *is* it transcribed, and how much?

Gene expression has five major control points from DNA to functional protein (**Figure 28-2**):

1. **Transcriptional regulation (primary control)**: Promoters (local control), enhancers (long-range control), silencers (repression), and chromatin accessibility—if a gene is not transcribed, nothing downstream matters.
2. **RNA processing**: Alternative splicing (exon selection), 5′ capping, 3′ polyadenylation, and RNA editing (pre-mRNA → mature mRNA).
3. **mRNA stability**: 3′ UTR regulatory elements, RNA-binding proteins, and microRNA targeting in the cytoplasm.
4. **Translation**: Ribosome recruitment, translation initiation factors, and codon usage (mRNA → protein).
5. **Protein stability**: Post-translational modifications, ubiquitination (degradation signals), and protein folding or chaperones (protein → functional protein).

![A cell with a gene, an RNA being spliced and a finished mRNA in the nucleus, and mRNA fragments, ribosomes and a protein in the cytoplasm](../assets/figures/ch28_fig02_control.png)

**Figure 28-2. Five points of control.** In the nucleus, RNA polymerase (light blue) copies a gene (green exons) into RNA (purple). Processing removes the introns (thin lines), joins the exons (dashed lines) and adds a cap (black dot) and a tail. In the cytoplasm, an mRNA lasts for a shorter or longer time before it is broken down. Ribosomes (yellow) read it and make protein (yellow beads). A chain of ubiquitin (red beads) marks a protein for breakdown. The cell can change the amount of protein at each of the five steps.

The first step—transcriptional regulation—is the most fundamental. If a gene isn't transcribed, nothing downstream matters. And transcriptional regulation is mostly controlled by two things: **promoters** (local control) and **enhancers** (long-range control).

---

## Promoters: Where Transcription Starts

A **promoter** is the DNA region immediately upstream of a gene where RNA polymerase II and its associated transcription factors assemble to begin transcription. Think of it as the on-ramp to the gene.

Promoters contain short DNA sequence motifs that anchor and orient the transcriptional machinery (**Table 28-1**, **Figure 28-3a** and **b**).

**Table 28-1. Core eukaryotic promoter motifs and their roles in transcription initiation.**

| Promoter Element | Location | Sequence | Function | Notes |
|-----------------|----------|----------|----------|-------|
| **TATA box** | ~30 bp upstream of TSS | TATAAA | Recruits TATA-binding protein (TBP) | Classic element, but not universal (~10–20% of genes) |
| **Initiator (Inr)** | Overlaps TSS | PyPyA+1NT/APyPy | Positions RNA polymerase | Found in TATA-less promoters |
| **CpG islands** | −200 to +200 bp around TSS | High CG content | Marks housekeeping genes | Usually unmethylated when active |
| **DPE (Downstream Promoter Element)** | +28 to +32 bp | RGWYV | Alternative to TATA box | Common in *Drosophila* |
| **BRE (TFIIB Recognition Element)** | Flanking TATA box | G/C-rich | TFIIB binding site | Modulates transcription level |

For transcription to start, RNA polymerase II doesn't just land on the DNA and start copying. It needs help from a set of **general transcription factors (GTFs)**—proteins like TFIIA, TFIIB, TFIID, TFIIE, TFIIF, and TFIIH. Together, they form the **pre-initiation complex (PIC)** at the promoter and proceed through promoter-proximal pausing and pause release.

![A stretch of DNA with four colored motifs above a scale in base pairs, 100 dots of which 10 to 20 are yellow, and two curves of polymerase along a gene](../assets/figures/ch28_fig03_promoter.png)

**Figure 28-3. The parts of a promoter.** (a) Core promoter motifs at their positions around the transcription start. Few promoters have all of them. The green band is a CpG island, which can reach from about 200 bp before the start to 200 bp after it. (b) Each dot is one of 100 genes. About 10 to 20 have a TATA box (yellow, pale for the uncertain part). (c) The height of the curve shows how much RNA polymerase II sits at each position. Before a signal, most of it waits 20 to 60 bp after the start. After a signal, it moves on into the gene. The curves are simulated.

Interestingly, RNA polymerase often pauses shortly after it starts transcribing—about 20–60 base pairs downstream of the TSS. This **promoter-proximal pausing** is a regulatory checkpoint. Paused polymerase is like a runner in the starting blocks, ready to go but waiting for a signal. Factors like P-TEFb can release the pause and allow the polymerase to proceed into the gene body (**Figure 28-3c**). This pause-release mechanism allows rapid gene activation in response to signals—important for genes like *FOS* and *JUN* that need to be turned on quickly during stress or immune responses.

The animation below follows RNA polymerase II through these steps. The general transcription factors gather one by one at the TATA box, TFIIH opens the DNA, and the polymerase moves only a short way before it pauses, still holding a short RNA. P-TEFb then adds phosphate groups to its tail, and it moves into the gene. The next polymerase soon waits at the same place.

<iframe src="../assets/animations/promoter-pausing.html" title="How RNA polymerase II starts, pauses, and is released" loading="lazy" style="display:block;width:100%;height:463px;margin:1.5em 0 1em;border:0">

![How RNA polymerase II starts, pauses, and is released](../assets/animations/promoter-pausing.png)

</iframe>

---

## Enhancers: Long-Range Control

Promoters are local regulators—they sit right next to the gene. But most of the interesting regulatory complexity comes from **enhancers**—DNA elements that can be located hundreds of thousands of base pairs away from the genes they control.

Enhancers are short (50–1,500 bp) sequences that serve as binding platforms for transcription factors (TFs). When multiple TFs bind to an enhancer, they recruit co-activator proteins—like the **Mediator complex** and histone acetyltransferases like **p300/CBP**—that physically loop through space to contact the promoter and boost transcription.

### Key Properties of Enhancers

Enhancers share a distinct set of spatial, chromatin, and evolutionary properties that separate them from core promoters (**Table 28-2**).

**Table 28-2. Defining molecular, spatial, and evolutionary properties of transcriptional enhancers.**

| Property | Description | Example |
|----------|-------------|---------|
| **Distance-independent** | Can be 1 Mb away, upstream/downstream/intronic | *SHH* gene regulated by ZRS enhancer ~1 Mb away |
| **Orientation-independent** | Work in both forward and reverse orientation | Unlike promoters which are directional |
| **Combinatorial logic** | Require multiple TFs binding simultaneously | Muscle enhancers: MYOD + MEF2 + SRF |
| **Cell-type-specific** | Active only in cells expressing right TF combination | Neuron enhancers: NEUROD1 + SOX11 |
| **H3K27ac marked** | Active enhancers have this histone acetylation | Universal signature across cell types |
| **H3K4me1 marked** | All enhancers (active and primed) have this mark | Distinguishes enhancers from promoters |
| **Produce eRNAs** | Active enhancers transcribe short enhancer RNAs | Bidirectional, unstable transcripts |
| **Rapidly evolving** | Sequence changes faster than coding regions | 50–60% human-mouse similarity |
| **Functionally conserved** | Important developmental enhancers deeply conserved | *HOX* enhancers similar across vertebrates |

### They Work at a Distance

An enhancer can be 1 megabase away from its target gene. It doesn't matter if it's upstream, downstream, or even inside an intron. As long as it can physically contact the promoter via chromatin looping, it can activate transcription.

For example, the *SHH* (sonic hedgehog) gene—essential for limb and brain development—is regulated by an enhancer called ZRS that's located about 1 million base pairs away. ZRS normally turns on *SHH* only at the back (posterior) edge of the developing limb bud. Point mutations in ZRS cause polydactyly (extra fingers) in humans, and mouse models show why: *SHH* is also turned on at the front (anterior) edge, where it should be off ([Lettice et al. 2003, Human Molecular Genetics](https://doi.org/10.1093/hmg/ddg180); **Figure 28-4a**).

![A blue enhancer far from a green gene above two limb buds and two hands, a DNA loop with three factors next to a cell without the loop, and two grids of 100 squares](../assets/figures/ch28_fig04_enhancer.png)

**Figure 28-4. How enhancers work.** (a) The enhancer ZRS lies about 1 Mb from *SHH*. In the limb bud, it normally turns on *SHH* (green) only at the back edge. With a point mutation in ZRS, *SHH* is also on at the front edge, and an extra finger (red) forms. (b) In a muscle cell, MYOD, MEF2 and SRF sit together on the enhancer (blue). They recruit Mediator and p300, the DNA folds into a loop, and RNA polymerase (light blue) makes mRNA (purple) from the gene (green). A liver cell has SRF but no MYOD, so the same enhancer (pale) stays inactive and the gene is silent. (c) Each square is one of 100 aligned bases, colored where human and mouse are the same. The positions of the differences are random.

### They Integrate Multiple Signals

Enhancers typically bind multiple transcription factors simultaneously. This creates **combinatorial logic**: the enhancer is only active when the right combination of factors is present (**Figure 28-4b**).

For example, muscle-specific enhancers require binding of **MYOD**, **MEF2**, and **SRF** to recruit Mediator and p300 and loop to the target promoter, whereas liver cells lack MYOD and leave the same enhancer inactive and silent. Neuron-specific enhancers use other factors, such as **NEUROD1** and **SOX11**. This combinatorial binding allows precise spatial and temporal control—the same DNA produces different cell types because each expresses a different transcription factor combination. SRF, for example, is found in almost every cell type, but MYOD is not.

### They're Marked by Specific Histone Modifications

Active enhancers are marked by **H3K27ac** (histone H3 lysine 27 acetylation) and **H3K4me1** (histone H3 lysine 4 monomethylation). These are molecular signatures that say "this is an active regulatory region." Chromatin profiling studies can identify thousands of enhancers across the genome by looking for regions with these marks.

Interestingly, many active enhancers also produce short RNAs called **enhancer RNAs (eRNAs)**. These are often unstable and don't code for proteins, but their production correlates with enhancer activity. Whether eRNAs are just a byproduct or actually help activate transcription is still debated.

### They Evolve Rapidly, but Functionally Important Ones Are Conserved

Enhancer sequences evolve much faster than protein-coding genes. You can align human and mouse coding sequences and see 85–90% identity, but many enhancers are only 50–60% similar (**Figure 28-4c**). This makes sense: changing an enhancer might alter *when* or *where* a gene is expressed without breaking the protein itself.

Despite this rapid evolution, some enhancers are deeply conserved across hundreds of millions of years. These **conserved non-coding elements (CNEs)** usually regulate essential developmental genes. For example, enhancers controlling *HOX* genes (which define body segment identity) are remarkably similar across vertebrates—fish, mice, and humans share recognizable *HOX* enhancers.

At the same time, species-specific enhancers drive evolutionary diversity. Changes in enhancer activity can rewire gene regulatory networks without changing proteins. This is thought to underlie much of human brain evolution—not new genes, but new patterns of gene expression driven by enhancer changes.

---

## How Enhancers Contact Promoters: 3D Chromatin Looping

Enhancers are far away in linear DNA sequence, but they get physically close to promoters through **chromatin looping**. DNA isn't a straight line in the nucleus—it's folded into complex 3D structures.

The main architectural proteins involved are:

- **CTCF**: A DNA-binding protein (~40,000–60,000 asymmetric motif sites per genome) that acts as an insulator and loop anchor; its N-terminus directionally blocks cohesin
- **Cohesin**: A ring-shaped protein complex that extrudes DNA loops bidirectionally ("loop extrusion") until stopped by CTCF

Together, CTCF and cohesin create loop structures within **topologically associating domains (TADs)**—insulated genomic neighborhoods (typically 100 kb to a few megabases, often with CTCF sites at their boundaries) where enhancers readily contact promoters inside the same TAD while cross-boundary interactions remain rare (**Figure 28-5a**). In a human cell line, when each end of a loop had a single CTCF motif, the two motifs faced each other in 92% of cases ([Rao et al. 2014, Cell](https://doi.org/10.1016/j.cell.2014.11.021)). Because CTCF blocking is directional, motif orientation determines loop stability (**Figure 28-5b**):
- **Convergent (`> <`)**: Stable loop forms as cohesin stops at both ends
- **Divergent (`< >`)**: No loop forms as cohesin passes through both sites
- **Tandem (`> >` or `< <`)**: Weak loop as cohesin stops at only one end

![A map of contacts with two red triangles above a row of genes and CTCF sites, and three pairs of CTCF arrows with a full loop, no loop and a dashed loop](../assets/figures/ch28_fig05_loops.png)

**Figure 28-5. Neighborhoods and loops.** (a) A contact map shows how often two positions touch. The color at a point gives the contacts between the two positions below it on the left and on the right. Contacts are frequent (red) inside each TAD and rare between the two. The enhancer (blue) can reach its own gene (green) but rarely touches the oncogene (red) next door. Navy triangles are CTCF sites, and their tips show the direction of the motif. The map is simulated. (b) Cohesin (yellow ring) stops at a CTCF site that points toward it. Two sites that face each other give a stable loop. Sites that point apart give none, and with sites in the same direction the loop is weak (dashed).

The animation below shows why the direction of CTCF matters. Cohesin reels in chromatin from both sides until each side runs into the N-terminus of a CTCF protein. When the two CTCF proteins face each other, both sides stop, and the enhancer and promoter are held side by side. When one CTCF is turned around, cohesin runs past it and the gene is carried away from the enhancer.

<iframe src="../assets/animations/loop-extrusion.html" title="How cohesin and CTCF bring an enhancer to its promoter" loading="lazy" style="display:block;width:100%;height:469px;margin:1.5em 0 1em;border:0">

![How cohesin and CTCF bring an enhancer to its promoter](../assets/animations/loop-extrusion.png)

</iframe>

This structure prevents enhancers from accidentally activating the wrong genes. For instance, if an enhancer controlling a developmental gene is in TAD A, and an oncogene is in TAD B, the enhancer won't activate the oncogene—they're in separate neighborhoods.

But sometimes things go wrong. **Enhancer hijacking** occurs when a chromosomal rearrangement (like a translocation or deletion) breaks a TAD boundary and brings an enhancer into contact with a new target gene. A classic example is T-cell acute lymphoblastic leukemia (T-ALL), where a t(8;14) translocation places a potent T-cell receptor super-enhancer near the *MYC* oncogene, driving massive *MYC* overexpression and cancer (**Figure 28-6**).

![Chromosomes 8 and 14 before and after they swap their ends, and enlarged views in which a blue enhancer first contacts a green gene and then the red gene MYC](../assets/figures/ch28_fig06_hijack.png)

**Figure 28-6. An enhancer hijacked by a translocation.** (a) Chromosome 8 (blue) carries *MYC*, and chromosome 14 (purple) carries a strong enhancer of a T-cell receptor gene. After the translocation, the two lie side by side on one of the new chromosomes. The other new chromosome is very short. Lengths are to scale. (b) Before, the enhancer (blue boxes) contacts its own gene (arc), and *MYC* makes little mRNA (purple). After the swap, the enhancer contacts *MYC* instead, and the cell makes far too much of its mRNA. The dashed line marks the break. The numbers of mRNAs are schematic.

### A Real Example: *IGF2*/*H19* Imprinting

The *IGF2*/*H19* locus provides a beautiful example of how 3D chromatin architecture controls gene expression (**Figure 28-7**). This locus contains two genes—*IGF2* (insulin-like growth factor 2) and *H19* (a long non-coding RNA)—that are regulated by genomic imprinting, meaning they're expressed differently depending on whether they came from mom or dad.

Both genes share the same distal enhancer, but CTCF-mediated looping determines which gene gets activated:

**Paternal chromosome** (*IGF2* ON, *H19* OFF):
- The DMR (differentially methylated region) between the genes is methylated
- CTCF cannot bind to methylated DNA
- Without CTCF insulation, the enhancer loops directly to the *IGF2* promoter
- *IGF2* is expressed, *H19* is silenced

**Maternal chromosome** (*IGF2* OFF, *H19* ON):
- The DMR is unmethylated
- CTCF binds and creates an insulator boundary
- This blocks the enhancer from reaching *IGF2*
- The enhancer instead loops to the *H19* promoter
- *H19* is expressed, *IGF2* is silenced

This demonstrates a crucial principle: **the same DNA sequence can produce opposite outcomes depending on 3D chromatin structure**. The enhancer's activity doesn't change—what changes is which promoter it can physically contact.

The animation below compares the two parental chromosomes. The zoomed sequence is one of the CTCF binding sites in the human DMR. Its letters are the same on both copies, but methyl groups on the paternal copy keep CTCF away, so the enhancer can fold over to *IGF2*. On the maternal copy CTCF binds, and the enhancer reaches *H19* instead.

<iframe src="../assets/animations/igf2-h19-imprinting.html" title="How one enhancer turns on IGF2 or H19" loading="lazy" style="display:block;width:100%;height:624px;margin:1.5em 0 1em;border:0">

![How one enhancer turns on IGF2 or H19](../assets/animations/igf2-h19-imprinting.png)

</iframe>

Chromatin loops are dynamic. They form and dissolve in response to developmental cues or environmental signals. For example, when neurons are activated, enhancer-promoter loops rapidly form to turn on immediate early genes like *FOS*. This allows fast transcriptional responses without having to rebuild the entire regulatory architecture.

![3D chromatin looping and allele-specific CTCF insulation at the imprinted IGF2 and H19 locus](../assets/figures/Merkenschlager2013-Cell-Fig1.png)

**Figure 28-7. 3D chromatin architecture brings distant regulatory elements together at the *IGF2*/*H19* locus.** The imprinted *IGF2*/*H19* locus illustrates how chromatin loops create functional regulatory neighborhoods. In the linear genome (box at bottom left), the *IGF2* and *H19* promoters (green arrows) are separated by a differentially methylated region (DMR, red insulator), and the distal enhancer they share (blue box) lies beyond *H19*. On the paternal allele (left loop), the DMR is methylated and CTCF cannot bind, inactivating the insulator and allowing the enhancer to loop to and activate the *IGF2* promoter through contacts held by Mediator, Nipbl, and cohesin (yellow circles indicate transcription factors). On the maternal allele (right loop), the unmethylated DMR binds CTCF, creating an insulated boundary that blocks enhancer–*IGF2* communication and redirects the enhancer to activate *H19*, silencing *IGF2*. Cohesin helps hold enhancers and promoters together in 3D space, and gray circles represent nucleosomes carrying chromatin-mark flags. Source: Merkenschlager, M. & Odom, D. T. (2013). CTCF and Cohesin: Linking Gene Regulatory Elements with Their Targets. *Cell*, 152(6):1285–1297 ([DOI](https://doi.org/10.1016/j.cell.2013.02.029)). License: Used with attribution.

Cell identity therefore emerges from regulatory architecture rather than DNA sequence differences alone. Core promoters assemble the pre-initiation complex to start transcription locally, while enhancers marked by H3K27ac and H3K4me1 apply combinatorial transcription factor logic across megabases through cohesin-driven chromatin looping inside CTCF-bounded TADs—an organization whose disruption through enhancer hijacking can drive cancer. Knowing how promoters, enhancers, and 3D chromatin neighborhoods operate raises the next practical question addressed in Chapter 29: how do scientists map gene expression, histone marks, chromatin accessibility, and protein binding in living cells, and how do modern sequence-to-function models predict those regulatory layers directly from DNA?

