# Chapter 29. Gene Regulation: Methods and Applications

In the previous chapter, we learned how cells with identical genomes create different identities through gene regulation—using promoters, enhancers, and 3D chromatin architecture. Now we'll explore how scientists actually measure and study these regulatory mechanisms in living cells.

This chapter covers the experimental toolkit that has revolutionized our understanding of gene regulation: methods to measure what genes are expressed, where regulatory elements are located, and which regions of chromatin are accessible. These technologies have transformed genomics from reading static DNA sequences to understanding dynamic gene regulation across cell types, developmental stages, and disease states.

---

## Measuring Gene Expression: RNA-seq

If gene regulation determines what a cell is, then measuring gene expression tells you what's actually being produced. The workhorse method for this is **RNA sequencing (RNA-seq)**.

Here's how it works, from RNA extraction and quality checking (RNA integrity number, RIN) through cDNA library preparation (200–500 bp fragments), short-read sequencing (50–150 bp), and bioinformatics processing (quality control with FastQC, alignment with STAR or HISAT2, gene counting with featureCounts or HTSeq, normalization, differential expression with DESeq2 or edgeR, and GO/KEGG pathway enrichment) (**Figure 29-1**):

![Experimental and computational workflow of bulk RNA-seq from RNA extraction to read alignment](../assets/figures/RNAseq-workflow-bulk.png)

**Figure 29-1. Bulk RNA-seq workflow for measuring gene expression.** RNA is extracted from a population of cells (left)—such as tissue, cultured cells, or sorted cell populations—converted to complementary DNA (cDNA) through reverse transcription, and fragmented into short pieces. Sequencing adapters are added so the fragments bind to the flow cell, generating millions of short sequence reads (typically 50–150 base pairs) that align back to the reference genome to identify their genes of origin. The number of reads mapping to each gene reflects its expression level, providing an average expression profile across all cells in the sample. This approach is powerful for comparing tissues (liver vs brain) or conditions (healthy vs diseased), but it masks cellular heterogeneity within the sample. Source: Microbe Notes, [Whole Transcriptome Sequencing](https://microbenotes.com/whole-transcriptome-sequencing-wts-total-rna-seq/). License: Used with attribution.

The output is a **count matrix**: for each gene, you get a number representing how many sequencing reads mapped to that gene. More reads = more mRNA = higher expression.

But raw counts aren't directly comparable across genes or samples because:
- Longer genes generate more reads (simply because there's more RNA to sequence)
- Some samples might have been sequenced deeper than others

To make expression estimates comparable across genes and samples, analysts apply standardized normalization methods (**Table 29-1**).

**Table 29-1. Common RNA-seq normalization methods and the technical biases each corrects.**

| Normalization Method | Formula | What It Corrects | When To Use |
|---------------------|---------|------------------|-------------|
| **CPM** (Counts Per Million) | (Counts / Total reads) × 10⁶ | Sequencing depth | Comparing samples from same experiment |
| **RPKM/FPKM** (Reads/Fragments Per Kilobase per Million) | (Counts × 10⁹) / (Gene length × Total reads) | Depth + gene length | Comparing genes within one sample |
| **TPM** (Transcripts Per Million) | (Counts / Gene length) / (Sum of all Counts/Length) × 10⁶ | Depth + length (better scale) | Cross-sample comparisons, preferred over FPKM |
| **DESeq2 normalization** | Median-of-ratios method | Depth + RNA composition | Differential expression analysis |

- **CPM (Counts Per Million)**: Scales counts by total sequencing depth. If sample A has 10 million reads and sample B has 20 million, CPM accounts for that difference.
  
- **FPKM/RPKM (Fragments/Reads Per Kilobase per Million)**: Normalizes for both sequencing depth and gene length. A 10 kb gene will naturally produce more reads than a 1 kb gene even if they're expressed at the same level, so FPKM corrects for that.

- **TPM (Transcripts Per Million)**: Similar to FPKM but rescaled so that all TPM values in a sample sum to 1 million. This makes cross-sample comparisons more intuitive.

The animation below follows three genes from mRNA to TPM. Genes A and B have the same number of mRNAs, but A is four times longer and gives four times as many reads. Dividing by gene length removes that difference. Sequencing the same sample twice as deep doubles every read count, but the share of each gene, which TPM reports, stays the same.

<iframe src="../assets/animations/reads-to-tpm.html" title="How read counts become TPM" loading="lazy" style="display:block;width:100%;height:593px;margin:1.5em 0 1em;border:0">

![How read counts become TPM](../assets/animations/reads-to-tpm.png)

</iframe>

Once you have normalized expression values, you can compare conditions. Tools like **DESeq2** and **edgeR** perform **differential expression** testing to identify **differentially expressed genes (DEGs)**—genes that are significantly up- or downregulated between two conditions (e.g., disease vs healthy, or cell type A vs cell type B).

RNA-seq can also measure **alternative splicing**—the process where different combinations of exons are joined together to create multiple mRNA isoforms from a single gene. Some genes produce dozens of isoforms, each potentially coding for a slightly different protein. By counting reads that span exon junctions, you can quantify which isoforms are present.

---

## Bulk vs Single-Cell RNA-seq

Traditional RNA-seq (bulk RNA-seq) sequences RNA from thousands or millions of cells at once. You get an average expression profile for the population. This is great for comparing tissues—liver shows high expression of metabolic genes like *ALB* (albumin) and *CYP3A4*, while skeletal muscle shows high expression of structural genes like *ACTA1* (actin).

But bulk RNA-seq hides cellular heterogeneity. If you sequence a piece of brain tissue, you're mixing neurons, astrocytes, microglia, oligodendrocytes, and endothelial cells. The resulting profile is one population average—showing, for example, 50 TPM for Gene A and 100 TPM for Gene B without revealing whether neurons, glia, or both express them.

**Single-cell RNA-seq (scRNA-seq)** solves this by barcoding and profiling individual cells (**Figure 29-2**). In the widely used droplet workflow (10x Genomics):

1. **Cell suspension**: Dissociate tissue into individual cells.
2. **Droplet generation**: Encapsulate cells in water-in-oil droplets (~100,000 droplets per channel; thousands hold one cell alongside one uniquely barcoded gel bead plus lysis and reverse-transcription reagents, while most remain empty).
3. **In-droplet reactions**: Lyse each cell, capture mRNA on oligo-dT primers, and attach a unique 16 bp cell barcode plus a unique molecular identifier (UMI) to every cDNA molecule during reverse transcription.
4. **Pool and sequence**: Break droplets, pool and amplify cDNA, and sequence on an Illumina platform; the cell barcodes trace every read back to its cell of origin.
5. **Computational analysis**: Demultiplex by cell barcode, count UMIs, filter empty droplets and doublets, normalize, reduce dimensionality (PCA, UMAP), cluster cell types, and test differential expression across clusters.

![Droplet-based single-cell RNA-seq workflow barcoding individual cell transcriptomes](../assets/figures/RNAseq-workflow-singlecell.png)

**Figure 29-2. Single-cell RNA-seq captures individual cellular identities.** Unlike bulk RNA-seq, single-cell approaches isolate individual cells before sequencing. In droplet-based methods (such as 10x Genomics, shown here), each cell is encapsulated in a tiny water-based droplet surrounded by oil along with a gel bead carrying a unique barcode sequence. When the cell lyses inside the droplet, its mRNA molecules are captured and tagged with that cell's specific barcode during reverse transcription, allowing pooled sequencing reads to be traced back to their cell of origin. The result is a cell-by-gene matrix where each row represents one cell's complete transcriptome, revealing rare cell types, transitional states, and cell-to-cell variability—such as dozens of neuronal subtypes, glial populations, and vascular cells in brain tissue—that bulk sequencing averages away. Source: Microbe Notes, [Single Cell Sequencing](https://microbenotes.com/single-cell-sequencing/). License: Used with attribution.

The output is a **cell-by-gene matrix**: each row is a cell, each column is a gene, and each value is the expression level in that cell.

The animation below measures the same eight brain cells twice. In bulk RNA-seq, the mRNA of all the cells mixes and one total remains for each gene. In single-cell RNA-seq, each cell's molecules get a barcode before they mix, so every read returns to the row of its cell. Adding up each column gives the bulk profile again. *SLC17A7* and *CX3CR1* have the same bulk total, but one comes from three excitatory neurons and the other from a single microglial cell.

<iframe src="../assets/animations/bulk-and-single-cell.html" title="What a cell barcode keeps and bulk RNA-seq loses" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![What a cell barcode keeps and bulk RNA-seq loses](../assets/animations/bulk-and-single-cell.png)

</iframe>

By clustering cells with similar expression profiles, you can identify distinct cell types. For example, scRNA-seq of blood reveals T cells (high *CD3*, *CD4*, *CD8*), B cells (high *CD19*, *MS4A1*), monocytes (high *CD14*, *LYZ*), and NK cells (high *NCAM1*, *NKG7*).

In the brain, scRNA-seq distinguishes excitatory neurons (high *SLC17A7*), inhibitory neurons (high *GAD1*), astrocytes (high *GFAP*), oligodendrocytes (high *MBP*), and microglia (high *CX3CR1*). All these cells have the same genome, but they express completely different gene sets.

Single-cell data are often visualized using dimensionality reduction—methods like **UMAP** or **t-SNE** that project thousands of genes down to 2D space while preserving similarities. Cells that are transcriptionally similar cluster together, revealing the diversity of cell states within a tissue (**Figure 29-3**).

![A scatter of cells in five colored groups, and five small copies of it in which one group each is red](../assets/figures/ch29_fig03_clusters.png)

**Figure 29-3. Finding cell types from RNA.** (a) Each dot is one cell. Cells with similar RNA lie close together, and five groups appear. The axes of a UMAP have no units. (b) The same map, colored by the RNA of one marker gene at a time. Each marker is high (red) in one group only, which tells you what kind of cell the group is. The data are simulated.

The takeaway: **cell identity is defined by gene expression, not by DNA sequence**. What makes a neuron a neuron isn't a unique genome—it's the specific combination of genes that are active at any given time.

---

## Measuring Gene Regulation: Chromatin Profiling

RNA-seq tells you *what* is expressed. But to understand *how* expression is controlled, you need to measure the regulatory landscape—where transcription factors bind, which regions of chromatin are open, and which genes are wrapped in repressive or active histone marks.

### Chromatin States and Histone Modifications

DNA in eukaryotic cells is wrapped around histone proteins to form nucleosomes—the DNA–protein complex known as **chromatin**. Each nucleosome is ~147 bp of DNA wound around a protein core made of histones H2A, H2B, H3, and H4. This packaging organizes the genome but also restricts access to transcription factors and RNA polymerase.

Cells control gene expression by adding chemical tags called **histone modifications**—acetylation, methylation, phosphorylation, and others. These modifications recruit different proteins that either open chromatin (making it accessible) or compact it (silencing genes) (**Table 29-2**, **Figure 29-4**).

**Table 29-2. Major histone modifications, their genomic locations, and associated chromatin states.**

| Histone Mark | Location | Function | Chromatin State | Biological Meaning |
|--------------|----------|----------|-----------------|-------------------|
| **H3K4me3** | Promoters | Active transcription start site | Open, active | Gene is being transcribed |
| **H3K27ac** | Promoters & Enhancers | Active regulatory regions | Open, active | Enhancer/promoter is ON |
| **H3K4me1** | Enhancers | Primed or active enhancers | Variable | Marks all enhancers (add H3K27ac = active) |
| **H3K36me3** | Gene bodies | Elongating transcription | Open | RNA Pol II is actively transcribing |
| **H3K27me3** | Regulatory regions | Polycomb repression | Closed, repressed | Developmental genes silenced |
| **H3K9me3** | Heterochromatin | Constitutive silencing | Closed, compacted | Permanent repression (centromeres, repeats) |
| **H3K9me2** | Facultative heterochromatin | Reversible silencing | Closed | Temporarily silenced genes |
| **H3K79me2** | Gene bodies | Transcription elongation | Open | Active transcription marker |

Some key histone marks explained:

**H3K4me3** (histone H3, lysine 4, trimethylated): Marks active promoters. If you see a sharp peak of H3K4me3 at a gene's TSS, that gene is likely being transcribed.

**H3K27ac** (histone H3, lysine 27, acetylated): Marks active enhancers and promoters. Acetylation neutralizes the positive charge on histones, loosening their grip on DNA and making it more accessible. H3K27ac is the signature of active regulatory regions.

**H3K4me1** (histone H3, lysine 4, monomethylated): Marks enhancers. By itself, it indicates a **primed enhancer**—one that's ready to be activated but not yet active. Add H3K27ac, and it becomes an active enhancer. Add the repressive mark H3K27me3 instead, and it is a **poised enhancer**, a state often seen in embryonic stem cells. Not every paper separates the two: some call an enhancer with H3K4me1 alone poised ([Creyghton et al. 2010, PNAS](https://doi.org/10.1073/pnas.1016071107)).

**H3K36me3** (histone H3, lysine 36, trimethylated): Found in gene bodies during active transcription. It's a mark of elongating RNA polymerase and helps recruit RNA splicing machinery.

**H3K27me3** (histone H3, lysine 27, trimethylated): A repressive mark deposited by Polycomb complexes. It silences developmental genes that aren't needed in a particular cell type. For example, in neurons, genes involved in liver development are marked with H3K27me3 to keep them off.

**H3K9me3** (histone H3, lysine 9, trimethylated): Marks constitutive heterochromatin—permanently silenced regions like centromeres and repetitive DNA. This is the most repressive chromatin state.

![Six stretches of DNA wound around gray nucleosomes with colored marks, from widely spaced with RNA polymerase to tightly packed](../assets/figures/ch29_fig04_states.png)

**Figure 29-4. Chromatin in six states.** DNA (blue) winds around nucleosomes (gray). Colored dots on their tails are histone marks. (a) At an active promoter, RNA polymerase (light blue) sits in a gap between nucleosomes, and the bent arrow marks where transcription starts. (b) An active enhancer carries transcription factors and co-activators (large ovals). (c) A primed enhancer has one factor (oval) and H3K4me1 but no H3K27ac. (d) H3K36me3 lies in the body of a gene while polymerase makes RNA (light purple thread). (e) Polycomb marks silent genes with H3K27me3, and the nucleosomes lie closer together. (f) In heterochromatin, nucleosomes with H3K9me3 are packed most tightly.

These marks create a **histone code**—a combinatorial system where different patterns of modifications define eight major chromatin states (**Table 29-3**).

**Table 29-3. Eight core chromatin states defined by combinatorial histone marks and chromatin accessibility.**

| Chromatin State | Signature Marks and Accessibility | Regulatory Outcome |
|-----------------|-----------------------------------|--------------------|
| **Active promoter** | H3K4me3 (high) + H3K27ac + open chromatin | Gene is actively transcribed |
| **Active enhancer** | H3K4me1 + H3K27ac + open chromatin | Enhancer drives distal gene expression |
| **Primed enhancer** | H3K4me1 + no H3K27ac + accessible chromatin | Enhancer is ready but not yet active |
| **Poised promoter (bivalent)** | H3K4me3 + H3K27me3 | Developmental gene is ready for rapid activation |
| **Polycomb-repressed** | H3K27me3 (high) + closed chromatin | Gene is silenced but can be reactivated |
| **Constitutive heterochromatin** | H3K9me3 + HP1 binding + tightly closed chromatin | Permanently silenced (repeats, centromeres) |
| **Transcribed gene body** | H3K36me3 + H3K79me2 | RNA Pol II is actively elongating |
| **Inactive / neutral** | Low marks across assays + closed chromatin | No transcription or regulatory activity |

### ChIP-seq: Mapping Protein-DNA Interactions

**ChIP-seq** (Chromatin Immunoprecipitation Sequencing) identifies where specific proteins—transcription factors or modified histones—bind to the genome. In the standard protocol, formaldehyde crosslinks proteins to DNA in living cells, nuclei are lysed and chromatin is fragmented (200–500 bp), target-specific antibodies and Protein A/G magnetic beads enrich bound fragments, crosslinks are reversed overnight at 65°C followed by proteinase K digestion and DNA purification, and libraries are sequenced (typically 25–50 million reads) for genome alignment and peak calling (**Figure 29-5**).

![ChIP-seq workflow using formaldehyde crosslinking, antibody immunoprecipitation, and DNA sequencing](../assets/figures/ChIPseq-workflow.png)

**Figure 29-5. ChIP-seq maps where proteins bind across the genome.** Living cells are treated with formaldehyde to chemically crosslink proteins to DNA, freezing protein-DNA interactions in place before chromatin is fragmented into 200–500 base pair pieces by sonication or enzymatic digestion. An antibody specific to the target protein—such as a transcription factor like p53, a histone modification like H3K27ac, or an architectural protein like CTCF—binds its target, and magnetic beads coated with Protein A or G pull down the antibody-protein-DNA complexes. After washing away unbound fragments, crosslinks are reversed and the enriched DNA is purified and sequenced. Immunoprecipitation enriches only DNA fragments bound by the target protein, yielding a genome-wide peak profile of active enhancers and promoters (H3K27ac), insulator sites (CTCF), or transcription factor binding sites. Source: Microbe Notes, [ChIP Sequencing (ChIP-seq)](https://microbenotes.com/chip-sequencing/). License: Used with attribution.

The output is a **peak profile**—regions with high read density indicate where the protein was bound. For example:

- ChIP-seq for H3K27ac identifies active enhancers and promoters
- ChIP-seq for H3K4me3 marks active promoters
- ChIP-seq for CTCF reveals insulator sites and loop anchors
- ChIP-seq for a transcription factor like p53 shows where p53 binds across the genome

By integrating multiple ChIP-seq datasets, you can build **epigenomic maps** that annotate the function of every region in the genome—promoter, enhancer, silencer, insulator, or repressed heterochromatin.

### ATAC-seq: Mapping Chromatin Accessibility

**ATAC-seq** (Assay for Transposase-Accessible Chromatin) measures how open or closed chromatin is at each genomic position.

The method uses a hyperactive transposase enzyme called **Tn5**. In permeabilized but intact nuclei, Tn5 cuts open DNA and inserts sequencing adapters in a single 30-minute tagmentation reaction at 37°C, followed by purification, 5–12 cycles of PCR barcoding, size selection (100–1,000 bp), paired-end sequencing (2 × 50 bp or 2 × 75 bp), peak calling, fragment-length profiling (<147 bp nucleosome-free, ~200 bp mononucleosome, ~400 bp dinucleosome), and TF footprinting (**Figure 29-6**).

![ATAC-seq workflow using Tn5 transposase tagmentation to map accessible open chromatin](../assets/figures/ATACseq-workflow.png)

**Figure 29-6. ATAC-seq reveals open chromatin regions across the genome.** The assay uses a hyperactive Tn5 transposase pre-loaded with sequencing adapters. When added to permeabilized nuclei, Tn5 binds to accessible (open) chromatin where DNA is not tightly wrapped around nucleosomes and simultaneously cuts the DNA and inserts sequencing adapters in a single tagmentation step. Because Tn5 cannot access DNA tightly wound around nucleosomes or buried in condensed heterochromatin, sequencing enriches only open regions, producing a genome-wide map of open versus closed chromatin. Sharp peaks indicate open promoters, active enhancers, and transcription factor binding sites, while valleys indicate closed chromatin. Library preparation takes about 3 hours, requires as few as 500 cells, and needs no antibodies, making it ideal for rare cell types and single-cell chromatin accessibility profiling (scATAC-seq). Source: Microbe Notes, [ATAC-Seq (Assay for Transposase-Accessible Chromatin using Sequencing)](https://microbenotes.com/atac-seq/). License: Used with attribution.

The output is an **accessibility map**:

- Sharp peaks indicate open promoters and enhancers
- Valleys indicate closed chromatin
- The width of peaks can tell you about nucleosome positioning

The animation below shows that each ATAC-seq fragment carries two kinds of information. Its position tells you where Tn5 could reach the DNA, and many fragments together form a peak over the open stretch. Its length tells you what lay between the two cuts: a short fragment held no nucleosome, one of about 200 bp held one, and one of about 400 bp held two.

<iframe src="../assets/animations/atac-fragment-length.html" title="What the position and the length of ATAC-seq fragments show" loading="lazy" style="display:block;width:100%;height:630px;margin:1.5em 0 1em;border:0">

![What the position and the length of ATAC-seq fragments show](../assets/animations/atac-fragment-length.png)

</iframe>

ATAC-seq is fast, requires very little input (as few as 500 cells), and works well for rare cell types. It's now widely used in single-cell form (**scATAC-seq**) to profile chromatin accessibility in thousands of individual cells, revealing cell-type-specific regulatory landscapes.

By looking for enriched transcription factor motifs within ATAC-seq peaks, you can infer which TFs are likely driving gene expression in that cell type—even if you don't have ChIP-seq data for those factors.

### CUT&RUN: High-Resolution Chromatin Profiling

**CUT&RUN** (Cleavage Under Targets and Release Using Nuclease) is a newer method that combines the best features of ChIP-seq and ATAC-seq while avoiding some of their limitations.

Instead of crosslinking and fragmenting chromatin, CUT&RUN immobilizes intact cells on Concanavalin A magnetic beads, permeabilizes them with digitonin, incubates overnight at 4°C with a target antibody, tethers a Protein A–Micrococcal Nuclease (pA-MNase) fusion to the antibody, activates cleavage with Ca²⁺ for 2 hours on ice, and purifies the small DNA fragments that diffuse out of the nuclei for library preparation and sequencing (**Figure 29-7**).

![CUT&RUN workflow using antibody-tethered pA-MNase cleavage to map protein-DNA binding at high resolution](../assets/figures/CUTandRUN-workflow.png)

**Figure 29-7. CUT&RUN provides high-resolution maps of protein-DNA binding.** Unlike ChIP-seq, CUT&RUN avoids formaldehyde crosslinking and sonication. Gently permeabilized cells are incubated with an antibody targeting a protein of interest (such as H3K27ac or CTCF), followed by a Protein A–Micrococcal Nuclease (pA-MNase) fusion protein that binds the antibody Fc region and positions the nuclease right at the DNA binding site. Adding calcium activates MNase to cleave DNA immediately adjacent to the bound protein—typically within 50–100 base pairs—allowing the small cleaved fragments to diffuse out of the nucleus for collection and sequencing. Targeted cleavage produces extremely sharp, high-resolution peaks with minimal background noise, eliminates crosslinking artifacts, and works with as few as 100 cells, making CUT&RUN particularly powerful for rare cell types and difficult-to-ChIP transcription factors. Source: BioRender, [CUT&RUN Procedure](https://www.biorender.com/template/cut-run-procedure). License: Used with attribution.

Because the nuclease cuts right at the binding site, CUT&RUN produces very sharp peaks with high signal-to-noise ratio. It requires less material than ChIP-seq, doesn't need crosslinking (which can introduce artifacts), and works well for both histone marks and transcription factors.

The animation below compares ChIP-seq and CUT&RUN at the same CTCF site. ChIP-seq shears all of the chromatin and then selects the pieces that carry CTCF, so its fragments are long and some unrelated pieces remain. CUT&RUN cuts only beside CTCF inside the intact nucleus, and only the short fragments leave. With the same number of fragments, ChIP-seq gives a broad peak over background and CUT&RUN gives a narrow one.

<iframe src="../assets/animations/chip-and-cutrun.html" title="Why ChIP-seq peaks are broad and CUT&amp;RUN peaks are narrow" loading="lazy" style="display:block;width:100%;height:660px;margin:1.5em 0 1em;border:0">

![Why ChIP-seq peaks are broad and CUT&RUN peaks are narrow](../assets/animations/chip-and-cutrun.png)

</iframe>

### Putting It All Together: Integrated Epigenomics

Each functional genomics technique captures a distinct layer of the regulatory architecture and requires a different number of input cells (**Table 29-4**, **Figure 29-8**).

**Table 29-4. Comparison of core transcriptomic and epigenomic profiling assays.**

| Method | What It Measures | Output | Best For | Input Needed |
|--------|-----------------|--------|----------|--------------|
| **RNA-seq** | Gene expression (mRNA levels) | Transcript counts per gene | Identifying which genes are ON/OFF | ~1M cells (a library needs ~100 ng RNA) |
| **scRNA-seq** | Single-cell gene expression | Cell-by-gene matrix | Cell type identification, heterogeneity | 500–50K single cells |
| **ChIP-seq** | Protein-DNA binding | Peak locations (where protein binds) | Mapping TF binding, histone marks | 10–50M cells |
| **ATAC-seq** | Chromatin accessibility | Open vs closed regions | Identifying regulatory elements | 500–50K cells |
| **CUT&RUN** | High-res protein-DNA binding | Sharp binding peaks | Precise TF/histone localization | 100–10K cells |
| **Hi-C** | 3D chromatin structure | Contact frequency matrix | TAD boundaries, enhancer-promoter loops | 1–25M cells |

- **RNA-seq**: What genes are expressed?
- **ChIP-seq**: Where are transcription factors and histone marks located?
- **ATAC-seq**: Which regions of chromatin are open?
- **CUT&RUN**: High-resolution mapping of specific chromatin features

By combining these datasets, you can reconstruct the regulatory logic of a cell (**Figure 29-8a**). For example:

- A region with open chromatin (ATAC-seq peak), H3K4me3 at the transcription start site, H3K27ac, RNA polymerase II, and high RNA-seq signal is an **active promoter** driving transcription
- A region with open chromatin (ATAC-seq peak), H3K4me1, and H3K27ac (often with RNA polymerase II producing enhancer RNAs) is an **active enhancer** controlling a nearby gene
- A region with closed chromatin, high H3K27me3, no H3K4me3, and silent expression is **Polycomb-repressed**
- A region with accessible chromatin and H3K4me1 but no H3K27ac is a **primed enhancer**—ready to be activated but not yet active

![Six rows of signal at four sites, with peaks in different rows at each site, above horizontal bars of cell numbers](../assets/figures/ch29_fig08_tracks.png)

**Figure 29-8. Reading several measurements together.** (a) Each column is one site in the genome, and each row is one measurement. An active promoter has open chromatin, H3K4me3, H3K27ac and RNA. An active enhancer has H3K4me1 and H3K27ac. A primed enhancer has H3K4me1 but no H3K27ac. A silent gene is covered with H3K27me3 and has closed chromatin. The signals are simulated. (b) Usual number of input cells for each method. For RNA-seq, the dot stands for about a million cells. Each step on the axis is ten times more cells.

When you integrate these data with RNA-seq, you can link chromatin state to gene expression: genes near active enhancers are transcribed; genes in repressed chromatin are silent.

This integrated view reveals how the same genome produces different cell types. Neurons have open chromatin at neuron-specific enhancers and closed chromatin at liver enhancers. Liver cells have the opposite pattern. The DNA is the same, but the regulatory architecture is completely different.

---

## Predicting Regulation from DNA Sequence

Wet-lab assays such as RNA-seq, ChIP-seq, ATAC-seq, CUT&RUN, and Hi-C directly measure regulatory states in living cells, yet no laboratory can run every assay in every human cell type across millions of candidate disease variants. In 2026, a new class of **sequence-to-function foundation models** emerged to bridge that gap by predicting multi-modal regulatory measurements directly from raw DNA sequence, enabling rapid *in silico* variant screening alongside experimental assays (**Figure 29-9a** and **b**).

![A row of bases, a network of dots and five predicted signals, two sequences that differ in one base with a high and a low peak, and a grid of small colored cells](../assets/figures/ch29_fig09_models.png)

**Figure 29-9. Predicting measurements from sequence.** (a) The model reads up to a million bases of DNA and predicts what many experiments would measure along it. (b) To score a variant, the model predicts the signal for both sequences. Here one changed base (red frame) makes the chromatin less open. (c) The same can be done for every possible change. Each column is a position, and each row is the new base. Blue lowers the predicted signal, red raises it, and gray is the base already there. The changes that matter most lie in one binding site. The network is a sketch, and all signals and scores are simulated.

- **AlphaGenome** ([Avsec et al. 2026, Nature](https://doi.org/10.1038/s41586-025-10014-0)) processes 1 Mb of DNA sequence context at 1-bp resolution to predict 5,930 human genomic tracks spanning 11 functional modalities—including RNA expression, chromatin accessibility, histone marks, transcription factor binding, 3D chromatin contacts, and splice junctions. Scoring a single variant in under 1 second, it matches or exceeds specialized single-modality tools on 25 of 26 variant-effect benchmarks.
- **AlphaGenome 2** ([Gayoso et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.11.765857)) extends this architecture with a condition-modulated U-Net that adds 3,977 single-cell pseudobulk tracks and 185 DNA methylation tracks, supports expression conditioning without task-specific fine-tuning, and builds a 640-condition genome-wide enhancer-to-gene (E2G) atlas covering 39,323 protein-coding and long non-coding RNA genes.
- **Evo 2** ([Brixi et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10176-5)) takes a complementary evolutionary route. Built on a StripedHyena 2 architecture (7B and 40B parameters) trained on 9 trillion base pairs across all domains of life with a 1 Mb single-nucleotide context, Evo 2 learns regulatory and coding constraints directly from evolutionary sequence without supervised epigenomic labels, supporting zero-shot variant scoring and yielding interpretable biological sequence features via sparse autoencoders.

These computational models complement rather than replace experimental genomics. Wet-lab ChIP-seq, ATAC-seq, CUT&RUN, and RNA-seq experiments supply the empirical ground truth on which supervised models train and remain essential for validating novel regulatory mechanisms and rare disease states; conversely, sequence models allow researchers to scan millions of non-coding variants *in silico* and prioritize the most plausible regulatory hypotheses before entering the lab (**Figure 29-9c**).

---

## Why This Matters for Genetics

Most disease-associated genetic variants identified by GWAS fall in non-coding regions—often in enhancers. A single nucleotide change can disrupt a transcription factor binding site (for instance, breaking one motif in a three-factor enhancer), weakening enhancer activity, reducing target gene expression, and lowering protein output (**Figure 29-10a** and **b**).

For example, type 2 diabetes risk variants are enriched in enhancers that are active in pancreatic islets, and some of them disrupt transcription factor binding and enhancer activity ([Pasquali et al. 2014, Nature Genetics](https://doi.org/10.1038/ng.2870)). Each variant has a small effect, but 100+ small-effect variants accumulate across the genome to raise disease risk (**Figure 29-10c**).

![Two copies of an enhancer with three and with two bound factors, more and less mRNA and protein, and a rising curve of risk over 100 variants](../assets/figures/ch29_fig10_variant.png)

**Figure 29-10. From one changed base to disease risk.** (a) With the usual allele, three transcription factors (TF1 to TF3) sit on the enhancer (blue), which contacts the promoter (arc). RNA polymerase (light blue) starts at the bent arrow. The gene (green) makes plenty of mRNA (purple) and protein (yellow). (b) The risk allele changes one base (red frame) in the site of TF2. TF2 no longer binds, the enhancer gets weaker (pale, dashed arc), and the cell makes less mRNA and protein. (c) One such variant changes the risk only a little, but many of them add up. The sequence, the amounts and the sizes of the effects are examples.

Understanding gene regulation is also essential for interpreting rare variants. If you find a *de novo* variant in a patient and it's in a conserved non-coding region marked by H3K27ac, there's a good chance it's disrupting an enhancer. Functional validation (using reporter assays or CRISPR deletion of the enhancer) can confirm whether the variant is causal.

Finally, gene regulation is a therapeutic target. If a disease is caused by insufficient gene expression, maybe you can use CRISPRa to boost expression of the normal allele—as we saw with *SCN2A* in previous chapters. If a disease is caused by overexpression, maybe you can use CRISPRi to turn it down. Understanding the regulatory landscape tells you where and how to intervene.

Combined across bulk and single-cell transcriptomics, normalized expression counts (CPM, FPKM, and TPM), combinatorial histone codes, chromatin accessibility (ATAC-seq), antibody-guided binding maps (ChIP-seq and CUT&RUN), and 2026 sequence-to-function foundation models, this toolkit reveals how active enhancers define cell identity and how non-coding variants perturb transcription. Knowing where regulatory elements sit in the genome leads directly to Chapter 30's central question: across human populations, which genetic variants measurably shift RNA abundance, RNA processing, and protein levels in living tissues and individual cell types?

