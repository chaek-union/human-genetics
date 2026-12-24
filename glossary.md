# Glossary

This alphabetical glossary consolidates the key genetic, genomic, statistical, and computational terms introduced in **bold** across Chapters 1–31 of *Human Genetics*. Each entry notes the chapter or chapters where the term is introduced or developed.

---

## A

- **Adaptive introgression**: The acquisition of a beneficial allele from another hominin or related lineage via ancient admixture, exemplified by the Denisovan-derived *EPAS1* haplotype in Tibetan highlanders (Chapter 21).
- **Additive allele**: Genetic variant whose phenotypic effect increases linearly with allele dosage (0, 1, or 2 copies), such that each additional copy shifts a trait by a consistent increment (Chapter 14).
- **Additive baseline**: Simple reference predictor for combinatorial genetic perturbations that sums the individually measured single-gene perturbation effects, providing an essential yardstick for evaluating complex virtual-cell models (Chapter 31).
- **Additive genetic variance (VA)**: Portion of phenotypic variance attributable to the linear, independent effects of individual alleles, governing parent–offspring resemblance and evolutionary response to selection (Chapter 16).
- **Admixture**: Interbreeding between previously separated populations, producing descendant chromosomes that are mosaics of segments inherited from multiple ancestral groups (Chapter 21).
- **AI Virtual Cell (AIVC)**: Conceptual and computational architecture combining multi-scale Universal Representations of molecules, cells, and tissues with Decoder and Manipulator Virtual Instruments to simulate cellular states and perturbation responses *in silico* (Chapter 31).
- **Allele frequency**: The proportion of all gene copies at a locus in a population that carry a specific allele, calculated in diploid organisms as the count of that allele divided by twice the number of individuals (Chapter 20).
- **Allele frequency filtering**: The clinical genomics step of removing variants present above a disease-prevalence threshold in population references such as gnomAD to enrich for rare causal alleles (Chapter 10).
- **Allelic heterogeneity**: Occurrence of multiple distinct causal variants within the same gene that produce similar or graded clinical phenotypes (Chapter 19).
- **AlphaGenome / AlphaGenome 2**: Unified 1-Mb, 1-bp regulatory sequence-to-function models predicting thousands of bulk and single-cell functional genomic tracks across 11 modalities (including splice junctions) and genome-wide enhancer-to-gene links (Chapter 31).
- **AlphaGenome 2**: Condition-modulated sequence-to-function deep-learning model that scores millions of non-coding variants across hundreds of single-cell and bulk conditions with direction-of-effect and cell type attributions alongside a 640-condition enhancer-to-gene atlas (Gayoso et al. 2026) (Chapter 18).
- **Alternative polyadenylation QTL (3′aQTL)**: A genetic variant associated with differential polyadenylation site usage and 3′ untranslated region (3′ UTR) length across individuals or cell types, altering mRNA stability, localization, or translation (Chapter 30).
- **Alternative polyadenylation quantitative trait locus (3′aQTL)**: Genetic variant associated with shifts in cleavage and polyadenylation site choice within an mRNA's 3′ untranslated region (3′ UTR), altering transcript isoform structure or cellular localization (Chapter 18).
- **Alternative splicing**: Process by which exons from a single gene are joined in different combinations to produce multiple distinct mRNA transcripts and protein isoforms (Chapter 1).
- **Aneuploidy**: Abnormal chromosome number in a cell resulting from chromosome missegregation during cell division, associated with embryonic lethality, developmental disorders, and cancer (Chapter 2).
- **ATAC-seq**: Assay for Transposase-Accessible Chromatin using sequencing, a low-input method using hyperactive Tn5 transposase to cut and tag open nucleosome-free chromatin across the genome (Chapter 29).
- **Autozygosity**: The state in which both homologous chromosome segments in an individual are identical by descent from a recent common ancestor, unmasking rare recessive alleles in homozygous form (Chapter 12).

---

## B

- **Bacterial artificial chromosome (BAC)**: Large (100–200 kb) human DNA fragment cloned into a bacterial vector and sequenced clone-by-clone to assemble early human reference genomes such as GRCh38 (Chapter 3).
- **Bag-of-transcripts objective**: Generative single-cell training formulation in TranscriptFormer that models a cell's unordered mRNA collection by predicting both next-gene identity (categorical) and transcript copy count (zero-truncated Poisson) (Chapter 31).
- **BAM file**: Binary Alignment Map file storing sequencing reads mapped to their coordinate positions along a reference genome (Chapter 6).
- **Base editor**: A CRISPR–Cas9 nickase fused to a deaminase enzyme that chemically converts one DNA nucleotide into another (such as C to T or A to G) without creating a double-strand break (Chapter 26).
- **Behavioral mediation**: Indirect causal pathway in which genetic or clinical traits alter behavior—such as selective eating in autism—which in turn reshapes a downstream environmental or microbial measurement (Chapter 17).
- **Bermuda Principles**: 1996 agreement established by Human Genome Project leaders requiring public release of generated sequence data within 24 hours without patents or paywalls (Chapter 1).
- **Biallelic variation**: Disruption of both maternal and paternal copies of an autosomal gene—either identically in a homozygote or via two different mutations in a compound heterozygote—required for recessive disorders (Chapter 12).
- **Biobank**: Large-scale repository linking genomic data from tens or hundreds of thousands of participants (such as UK Biobank, All of Us, KOVA, FinnGen, and ToMMo) to longitudinal clinical and health records (Chapter 7).
- **Biological convergence**: Funneling of genetically heterogeneous variants across distinct loci into a compact set of shared molecular pathways, cellular processes, or developmental windows that drive the same clinical phenotype (Chapter 19).
- **Broad-sense heritability (H²)**: Proportion of total phenotypic variance in a population explained by all genetic variance components combined—additive, dominance, and epistatic—calculated as H² = (VA + VD + VI) / VP (Chapter 16).
- **Burden test**: A gene-level association test that aggregates rare damaging variants—such as nonsense, frameshift, splice-site, or predicted deleterious missense mutations—within each gene to compare total mutational burden in cases versus controls (Chapter 25).

---

## C

- **Canonical splice site**: The highly conserved dinucleotide boundary marking each intron–exon junction (5′ donor GT and 3′ acceptor AG in DNA), disruption of which typically causes exon skipping, intron retention, or cryptic splicing (Chapter 8).
- **Cell sentence**: Representation of a single cell as an ordered sequence of expression-weighted genes (1,024 tokens sorted by chromosomal position in UCE) translated through frozen ESM-2 protein embeddings (Chapter 31).
- **Centimorgan (cM)**: The standard unit of genetic map distance equal to a 1% recombination frequency between two linked loci, corresponding on average to roughly 1 Mb of human DNA (Chapter 22).
- **Centromere**: Constricted chromosomal region composed of tandem satellite DNA repeats (primarily 171 bp alpha satellite monomers in humans) where kinetochores attach to segregate chromosomes during cell division (Chapter 2).
- **Chiasma**: The visible microscopic cross-shaped junction formed during meiosis I where paired non-sister chromatids exchange DNA segments (Chapter 22).
- **ChIP-seq**: Chromatin Immunoprecipitation Sequencing, a genome-wide assay that crosslinks proteins to DNA, enriches fragments bound by a specific transcription factor or histone mark using antibodies, and maps binding peaks by sequencing (Chapter 29).
- **Chromatin**: The complex of eukaryotic genomic DNA wrapped around nucleosome histone cores, dynamically packaged into accessible open euchromatin or compacted silent heterochromatin (Chapter 29).
- **Chromatin looping**: Three-dimensional folding of genomic DNA, extruded by cohesin and anchored by CTCF, that brings distant regulatory elements such as enhancers into physical contact with target promoters (Chapter 28).
- **Chromothripsis**: A catastrophic mutational event in which a chromosome or chromosomal region shatters into many fragments that are chaotically reassembled with clustered breakpoints and lost segments (Chapter 13).
- **Cis-QTL and trans-QTL**: Molecular QTL classes distinguished by genomic distance: cis-QTLs act locally (typically within 1 Mb of the target gene via promoters or enhancers), whereas trans-QTLs act on distant genes or other chromosomes through diffusible factors (Chapter 30).
- **Cis-regulatory divergence**: Rapid evolutionary turnover of non-coding enhancers and regulatory wiring across species (only ~9–24% of shared mammalian enhancers retaining identical developmental programs) despite high conservation of protein-coding exons (Chapter 31).
- **Cis-regulatory therapy**: A therapeutic strategy that modulates the expression of a patient's endogenous gene by targeting its native promoter, enhancer, or chromatin state rather than inserting an exogenous transgene (Chapter 27).
- **ClinVar**: Public clinical archive curating human genetic variants and their evidence-based disease classifications across a five-tier scale from Benign to Pathogenic (Chapter 7).
- **Cohesin**: A ring-shaped architectural protein complex that extrudes chromatin loops bidirectionally until halted by convergently oriented CTCF proteins, organizing enhancers and promoters in three-dimensional nuclear space (Chapter 28).
- **Colocalization**: Statistical test evaluating whether a GWAS disease signal and a molecular quantitative trait locus (such as an eQTL or 3′aQTL) share the same underlying causal variant rather than coinciding by linkage disequilibrium (Chapters 18, 30).
- **Combinatorial logic**: A regulatory design principle in which an enhancer becomes active only when a specific combination of transcription factors binds simultaneously, ensuring cell-type-specific gene expression (Chapter 28).
- **Common variant**: Genetic variant observed at a minor allele frequency above 1% (MAF > 1%) in a population, typically contributing small additive effects to complex traits (Chapter 14).
- **Complete hydatidiform mole (CHM)**: Rare gestational tissue formed when an egg lacking maternal DNA is fertilized by a sperm whose haploid genome duplicates, producing a diploid but nearly homozygous paternal genome (Chapter 3).
- **Composite genetic architecture**: Multi-layered genetic structure of complex traits and disorders in which rare high-impact variants, common polygenic risk, modifiers, and environmental exposures act jointly (Chapter 19).
- **Compound heterozygote**: An individual carrying two different pathogenic variants on opposite parental alleles of the same gene, resulting in biallelic loss of function without homozygosity (Chapter 12).
- **Consanguinity**: Biological relatedness between parents (such as first or second cousins), which increases the probability that offspring inherit two identical copies of a rare ancestral recessive allele (Chapter 12).
- **Copy-number variant (CNV)**: A copy-number-altering structural variant (deletion, duplication, or multiallelic copy-number change) that changes the dosage of a genomic segment (Chapter 13).
- **Copy-number variation**: Variation in the number of copies of a DNA segment or gene (such as the salivary amylase gene AMY1) among individuals and populations (Chapter 4).
- **CPM, FPKM, and TPM**: RNA-seq normalization metrics—Counts Per Million (CPM), Fragments Per Kilobase per Million (FPKM), and Transcripts Per Million (TPM)—that adjust raw read counts for sequencing depth and, for FPKM and TPM, gene length (Chapter 29).
- **CRISPR activation (CRISPRa)**: A targeted gene-regulation system using catalytically dead Cas9 (dCas9) fused to transcriptional activator domains to increase endogenous gene expression without cutting DNA (Chapter 27).
- **CRISPR interference (CRISPRi)**: A targeted gene-regulation system using catalytically dead Cas9 (dCas9) fused to transcriptional repressor domains such as KRAB to block RNA polymerase and reversibly reduce gene transcription without cutting DNA (Chapter 27).
- **Crossing over**: The physical reciprocal exchange of DNA segments between non-sister chromatids of paired homologous chromosomes during meiosis I, generating recombinant gametes (Chapter 22).
- **Crossover (CO)**: A meiotic recombination event that reciprocally swaps large flanking chromosomal segments between homologous chromosomes (Chapter 23).
- **Crossover interference**: The suppression of a second crossover near an existing crossover along the same chromosome, partially counteracting the underestimate of long map distances caused by double crossovers (Chapter 22).
- **CTCF**: CCCTC-binding factor, a sequence-specific architectural DNA-binding protein whose asymmetric binding sites act as directional barriers to cohesin loop extrusion, anchoring chromatin loops and domain boundaries (Chapter 28).
- **CUT&RUN**: Cleavage Under Targets and Release Using Nuclease, a high-resolution, crosslinking-free chromatin profiling assay that tethers micrococcal nuclease to a target antibody inside intact nuclei to release sharply localized binding fragments (Chapter 29).

---

## D

- **De novo variant**: A newly arisen genetic mutation present in an offspring but absent from both biological parents' constitutional genomes, arising during gametogenesis or early embryonic development (Chapter 9).
- **Dead Cas9 (dCas9)**: A catalytically inactive mutant of the Cas9 protein that retains guide-RNA-directed DNA binding without cleaving either DNA strand, serving as a programmable scaffold for transcriptional or epigenetic regulators (Chapter 27).
- **Differential expression**: Statistical comparison of normalized RNA-seq counts between biological conditions or cell populations (using tools such as DESeq2 or edgeR) to identify genes with significant changes in expression (Chapter 29).
- **Dominance LDSC (d-LDSC)**: Extension of linkage disequilibrium score regression that quantifies the trait variance attributable to orthogonalized dominance effects separately from additive genetic variance using GWAS summary statistics (Chapter 15).
- **Dominant allele**: Genetic variant that produces a pronounced phenotypic effect when present in a single heterozygous copy, overriding or disrupting the function of the wild-type copy (Chapter 14).
- **Dominant-negative effect**: A dominant molecular mechanism in which an altered protein or RNA product actively interferes with the normal product encoded by the intact allele (Chapter 10).
- **Dosage restoration therapy**: A therapeutic approach for haploinsufficiency disorders that upregulates expression from the intact wild-type allele—for example via CRISPRa—to restore functional protein levels (Chapter 27).
- **Double Holliday junction (dHJ)**: A four-stranded DNA recombination intermediate formed when both ends of a double-strand break engage the homologous chromosome, resolving predominantly into crossovers as well as some non-crossovers (Chapter 23).
- **Double-strand break (DSB)**: A deliberate cut across both strands of a DNA duplex during early meiosis that initiates homologous recombination repair into either a crossover or a non-crossover (Chapter 23).

---

## E

- **Effective population size**: The size (Ne) of an idealized randomly mating population that experiences the same rate of genetic drift as a real population; human Ne is roughly 10,000–50,000 (Chapter 20).
- **Embedding**: Compact numerical vector learned by a neural model that places biologically similar genes, proteins, or cells near one another in continuous coordinate space (Chapter 31).
- **End-replication problem**: Inability of DNA polymerases to completely replicate the extreme ends of linear chromosomes, causing ~50–200 bp of telomere loss with each cell division (Chapter 3).
- **Endoreduplication**: Whole-genome DNA replication without subsequent cell division, duplicating the 23 paternal chromosomes of a fertilizing sperm into 46 nearly identical chromosomes in a complete hydatidiform mole (Chapter 3).
- **Energy-distance loss**: Distributional objective (a form of maximum mean discrepancy) that trains perturbation models to match the full population-level heterogeneity of perturbed cell sets rather than only a single mean profile (Chapter 31).
- **Enhancer**: A distal *cis*-regulatory DNA element that binds cell-type-specific transcription factors and loops through three-dimensional chromatin space to boost target promoter transcription across distances up to megabases (Chapter 28).
- **Enhancer RNA (eRNA)**: Short, typically bidirectional and unstable non-coding RNA transcripts synthesized at active enhancers whose production correlates with enhancer activity (Chapter 28).
- **Epigenomic map**: An integrated genome-wide annotation combining chromatin accessibility, histone modifications, transcription factor binding, and expression data to classify active, poised, and repressed regulatory elements (Chapter 29).
- **Epistasis**: Non-additive gene–gene interaction in which the phenotypic effect of a variant at one locus depends on the alleles carried at another locus (Chapter 16).
- **Euchromatic region**: Gene-rich, less condensed portion of chromosomes (~92% of the human genome) that was the primary target finished by the Human Genome Project (Chapter 1).
- **Evo 2**: StripedHyena 2 genomic language model (7B and 40B parameters) trained on >9 trillion base pairs across bacteria, archaea, eukarya, and phage at 1-Mb single-nucleotide context for zero-shot variant effect scoring and sequence modeling (Chapter 31).
- **Exome**: Complete set of protein-coding exons in a genome (~30–50 Mb, or 1–2% of human DNA), harboring roughly 85% of known Mendelian disease-causing mutations (Chapter 6).
- **Expression quantitative trait locus (eQTL)**: A genetic variant statistically associated with variation in a gene's mRNA abundance across individuals, tissues, or single-cell populations, including context-dependent interaction eQTLs (ieQTLs) (Chapters 18, 30).

---

## F

- **Familial confounding**: Spurious population-level association driven by shared genetic or household factors within families that jointly influence both an exposure and a child's outcome (Chapter 17).
- **Female protective effect**: Hypothesis explaining the ~4:1 male-to-female autism diagnosis ratio by proposing that females generally require a higher cumulative genetic burden to cross the clinical diagnostic threshold (Chapter 19).
- **Fine-mapping**: Statistical and functional prioritization within an associated GWAS locus to separate likely causal variants from correlated neighboring variants in linkage disequilibrium (Chapter 25).
- **Fixation index (FST)**: A summary statistic ranging from 0 to 1 that quantifies the fraction of total genetic variance attributable to allele-frequency differences between populations (typically 0.05–0.15 across major human continental groups) (Chapter 21).
- **Fork stalling and template switching (FoSTeS)**: A DNA replication-based mechanism in which a stalled replication fork switches to another template via microhomology and back, generating complex structural rearrangements (Chapter 13).
- **Forward genetics**: A discovery strategy that starts from an observable trait or disease and works backward through linkage, GWAS, or sequencing-based burden tests to identify the underlying genetic causes (Chapter 25).
- **Foundation model**: Large neural network pretrained on massive biological datasets (such as trillions of DNA bases or hundreds of millions of single cells) to learn general representations that transfer to diverse downstream genetic prediction tasks (Chapter 31).
- **Founder effect**: Reduced genetic diversity and shifted allele frequencies that occur when a small subset of individuals establishes a new isolated population, as seen in the Finnish Disease Heritage (Chapter 21).
- **Frameshift variant**: An insertion or deletion of a number of nucleotides not divisible by three within a coding exon, scrambling every downstream codon and usually introducing a premature stop codon (Chapter 8).
- **Functionally haploid**: Genome state, exemplified by CHM13 (46,XX), carrying a diploid count of 46 chromosomes whose duplicated paternal copies are nearly identical (<0.01% heterozygosity) and behave like a single haplotype during assembly (Chapter 3).

---

## G

- **Gain-of-function (GoF)**: A dominant molecular mechanism in which a mutant allele imparts abnormal hyperactivity or a novel harmful activity to the gene product, as in seizure-causing *SCN2A* voltage-sensor missense variants (Chapters 10, 27).
- **Gene dosage**: The number of functional copies of a gene and the resulting quantity of RNA or protein produced in a cell, to which haploinsufficient and dosage-sensitive genes are acutely vulnerable (Chapter 11).
- **Gene flow**: The exchange of genetic material between populations through migration and reproduction, which reduces allele-frequency divergence between groups (Chapter 21).
- **Gene regulation**: The coordinated molecular mechanisms that control whether, when, where, and how strongly genes are transcribed and translated, enabling cells with identical genomes to adopt distinct identities (Chapter 28).
- **Gene-by-environment interaction (G × E)**: Phenomenon in which the phenotypic effect of a genetic variant depends on an environmental exposure, or an environmental factor affects individuals differently according to genotype (Chapter 17).
- **Genetic architecture**: Complete structure of genetic influences on a trait or disorder, encompassing variant classes, allele frequencies, effect sizes, interactions, and tissue, sex, and developmental contexts (Chapter 19).
- **Genetic drift**: Random fluctuations in allele frequencies from one generation to the next caused by finite sampling of gametes, which dominates a variant's fate when the selection coefficient falls below 1/Ne (Chapter 20).
- **Genetic heterogeneity**: Phenomenon in which clinically similar or identical phenotypes arise from different causal genes or variant combinations across individuals (Chapter 19).
- **Genetic linkage**: The tendency of genes located near one another on the same chromosome to be inherited together rather than assorting independently during meiosis (Chapter 22).
- **Genetic variant**: Any DNA sequence difference between an individual genome and the reference genome, used as the neutral default term regardless of population frequency or clinical significance (Chapter 8).
- **Genome Aggregation Database (gnomAD)**: Large-scale population reference catalog (version 4 spanning ~807,000 individuals, including 730,947 jointly called unrelated exomes) providing ancestry-resolved allele frequencies and gene-level constraint metrics such as LOEUF (Chapter 7).
- **Genome-based restricted maximum likelihood (GREML)**: Method for estimating SNP-based heritability from genome-wide genotype data by relating pairwise genetic similarity among unrelated individuals to their phenotypic similarity (Chapter 16).
- **Genome-wide association study (GWAS)**: Observational scan testing hundreds of thousands to millions of genetic variants across large cohorts to identify loci whose allele frequencies correlate with a trait or disease (Chapter 18).
- **Genome-wide significance threshold**: Stringent multiple-testing cutoff (p < 5 × 10⁻⁸, corresponding to −log₁₀(p) ≈ 7.3) used in GWAS to control false positives across roughly one million independent common-variant tests (Chapter 18).
- **Genomic language model**: Self-supervised neural model trained to predict masked or upcoming nucleotides across vast DNA collections, learning exons, splice sites, motifs, and evolutionary constraints directly from sequence (Chapter 31).
- **Genomic VCF (gVCF)**: A per-sample VCF representation that stores both variant sites and compressed reference blocks summarizing read depth and quality across non-variant intervals to enable scalable joint genotyping and sparse storage (Chapter 24).

---

## H

- **H3K27ac**: Acetylation of lysine 27 on histone H3, an epigenomic mark that loosens DNA-histone interactions and identifies active enhancers and active promoters (Chapter 28).
- **H3K27me3**: Trimethylation of lysine 27 on histone H3, a repressive histone mark deposited by Polycomb complexes to silence developmental genes in cell types where they should remain off (Chapter 29).
- **H3K4me1**: Monomethylation of lysine 4 on histone H3, an epigenomic signature marking both poised and active distal enhancers (Chapter 28).
- **H3K4me3**: Trimethylation of lysine 4 on histone H3, a hallmark histone modification concentrated sharply at active gene promoters (Chapter 29).
- **Haploinsufficiency**: A dosage-sensitive condition in which a single intact gene copy cannot produce enough functional protein to sustain normal cellular or organismal physiology when the second allele is inactivated (Chapters 11, 27).
- **Haplosufficiency**: The capacity of a single functional gene copy to maintain normal biological function despite loss of function in the second allele (Chapter 11).
- **Haplotype**: A block of linked alleles carried together on a single chromosome copy inherited from one parent, whose boundaries record the history of recombination and population ancestry (Chapters 4, 23).
- **Hayflick limit**: Finite number of divisions (typically 40–60) that normal human somatic cells can undergo before progressive telomere shortening triggers cellular senescence (Chapter 3).
- **Heritability**: Population- and environment-specific statistic measuring the proportion of phenotypic variance among individuals attributable to genetic differences, rather than individual genetic predetermination (Chapter 16).
- **Heterozygosity**: Presence of two different alleles at a genomic locus on maternal and paternal homologous chromosomes, which introduces sequence ambiguity when assembling repetitive regions (Chapter 3).
- **HiFi read**: High-fidelity long sequencing read (~15–20 kb, >99.9% or Q30 accuracy) produced by circular consensus sequencing across repeated passes around a PacBio SMRTbell DNA molecule (Chapter 5).
- **Higher-order repeat (HOR)**: Tandemly repeated multi-monomer unit (such as the ~2,057 bp 12-mer alpha-satellite unit in the human X centromere) that forms megabase-scale centromeric arrays (Chapter 2).
- **Histone modification**: A covalent chemical tag—such as acetylation or methylation on histone tails—that alters chromatin compaction and recruits regulatory complexes to specify active, poised, or repressed chromatin states (Chapter 29).
- **Human Genome Project (HGP)**: International consortium (1990–2003) that sequenced and mapped ~3 billion base pairs of human DNA, establishing the first shared reference coordinate system and open genomic data release (Chapter 1).

---

## I

- **Identity by descent (IBD)**: DNA segments inherited as exact copies from a shared recent ancestor without intervening recombination, declining systematically with degree of biological relatedness (Chapter 9).
- **In-frame indel**: An insertion or deletion of a multiple of three nucleotides within a coding exon that adds or removes whole amino acids without disrupting the downstream reading frame (Chapter 8).
- **Indel**: Small insertion or deletion of one to several dozen base pairs in a DNA sequence (Chapter 7).
- **Independent assortment**: Mendel's second law stating that alleles of genes on different chromosomes—or far apart on the same chromosome—segregate independently during meiosis I (Chapter 22).
- **Insertion or deletion (indel)**: A small addition or loss of roughly 1–50 base pairs of DNA (roughly 400,000–500,000 per human genome), whose coding impact depends critically on whether its length is divisible by three (Chapter 8).

---

## J

- **Joint genotyping**: Simultaneous variant calling across all samples in a cohort so that confirmed homozygous-reference calls (0/0) are distinguished from uncovered missing sites (./.) and allele numbers remain accurate (Chapter 24).

---

## K

- **Knockdown**: Partial reduction of a gene's mRNA or protein output—using RNA interference, CRISPRi, or Cas13—without permanently removing the gene from the genome (Chapter 26).
- **Knockout**: Complete inactivation of a target gene by deleting its sequence, disrupting its reading frame, or introducing a premature stop codon to test whether the gene is necessary for a phenotype (Chapter 26).

---

## L

- **Liability threshold model**: Quantitative framework in which continuous underlying risk from rare, *de novo*, and common variants produces a discrete clinical diagnosis once cumulative liability crosses a threshold (Chapter 19).
- **Linkage analysis**: A family-based mapping method that tracks which chromosomal regions co-segregate with a Mendelian disease across generations to narrow the genomic location of the causal gene (Chapter 25).
- **Linkage disequilibrium (LD)**: The non-random statistical association between alleles at different loci in a population, shaped jointly by physical proximity, recombination history, and demographic history (Chapters 14, 22).
- **Linkage disequilibrium score regression (LDSC)**: Statistical method that estimates SNP-based heritability and separates polygenic signal from confounding using GWAS summary statistics and each variant's linkage disequilibrium with neighboring SNPs (Chapter 15).
- **Linkage group**: The complete set of genes physically situated on a single chromosome that tend to co-segregate during meiosis (23 linkage groups in humans) (Chapter 22).
- **Locus heterogeneity**: Form of genetic heterogeneity in which pathogenic variants in different genes cause the same clinical disorder (Chapter 19).
- **LOEUF-MIS**: A gnomAD v4 gene constraint metric combining predicted loss-of-function variants with the top 1% most deleterious missense variants per gene to improve resolution for short genes and gain-of-function or dominant-negative genes (Chapter 11).
- **Loss-of-function (LoF)**: A genetic variant or mutation that reduces or eliminates the normal activity of its encoded protein, often through nonsense, frameshift, essential splice-site, or destabilizing missense changes (Chapters 8, 27).
- **Loss-of-function observed/expected upper bound fraction (LOEUF)**: A continuous gnomAD constraint metric equal to the 90% upper confidence bound of a gene's observed-to-expected predicted loss-of-function variant ratio, where low values (<0.35) indicate strong purifying selection (Chapter 11).

---

## M

- **Manhattan plot**: Scatter plot displaying GWAS association significance (−log₁₀ p-value) on the vertical axis against chromosomal position across chromosomes 1–22 on the horizontal axis, where linkage disequilibrium produces skyscraper-like peaks (Chapter 18).
- **Marker-assisted polishing**: Assembly refinement strategy that uses rare, unique k-mer markers (such as 21 bp sequences) within tandem repeats to anchor long reads accurately to their true repeat copy (Chapter 2).
- **Massively parallel reporter assay (MPRA)**: A high-throughput assay that links thousands of synthetic candidate regulatory DNA sequences or variant alleles to unique transcribed barcodes and compares RNA to DNA barcode counts to quantify regulatory activity (Chapter 26).
- **Mendelian randomization**: A causal inference method that uses genetic variants associated with a molecular or physiological trait as natural instrumental variables to test whether altering that trait causally affects disease risk (Chapter 30).
- **Mendelian segregation**: The random transmission of one of a parent's two homologous chromosome copies at each locus during meiosis, yielding predictable 50% allele transmission probabilities observable directly in sequence reads (Chapter 9).
- **Microbiome-association index (b²)**: Quantitative metric analogous to heritability that estimates the proportion of variance in a host trait explained by variation in gut microbiome composition (Chapter 17).
- **Minor allele frequency (MAF)**: The frequency of the less common allele at a biallelic genetic locus in a population, widely used to classify variants from common (MAF > 5%) down to rare (< 1%) and ultra-rare (< 0.1%) (Chapters 14, 20).
- **Missense variant**: A coding single-nucleotide change that substitutes one amino acid for another, spanning effects from benign to severely pathogenic depending on residue chemistry and protein domain context (Chapter 8).
- **Mobile element insertion (MEI)**: Copy-and-paste retrotransposition of repetitive elements (Alu, SVA, or LINE1) via an RNA intermediate into new genomic sites, creating flanking 2–20 bp target-site duplications (Chapter 13).
- **Multi-sample VCF (msVCF)**: A joint Variant Call Format file storing one row per variant site and one column per individual, pairing cohort-wide INFO frequency summaries with per-sample genotype calls (Chapter 24).

---

## N

- **Nanopore sequencing**: Single-molecule sequencing technology (Oxford Nanopore) that threads native DNA through a membrane-embedded protein pore and decodes sequence and base modifications in real time from ionic current shifts, reaching ultra-long reads exceeding 1 Mb (Chapter 5).
- **Narrow-sense heritability (h²)**: Proportion of total phenotypic variance in a population attributable specifically to additive genetic variance, calculated as h² = VA / VP (Chapter 16).
- **Next-generation sequencing (NGS)**: Massively parallel DNA sequencing technologies capable of reading millions to billions of DNA fragments simultaneously, reducing per-genome sequencing costs by more than 100,000-fold (Chapter 5).
- **Non-allelic homologous recombination (NAHR)**: Misaligned crossing over between distinct but highly similar repetitive sequences (such as segmental duplications), generating reciprocal deletions, duplications, or inversions (Chapter 13).
- **Non-coding DNA**: Genomic DNA (~98.5% of the human genome) that does not encode proteins, encompassing regulatory elements, non-coding RNAs, structural sequences, and repetitive arrays (Chapter 1).
- **Non-crossover (NCO)**: A gene-conversion recombination event that copies a short DNA patch from one homolog to the other without exchanging flanking chromosome arms; NCOs outnumber crossovers and include both meiotic and pre-meiotic components (Chapter 23).
- **Non-homologous end joining (NHEJ)**: A double-strand break repair pathway that directly ligates broken DNA ends without a homologous template, producing blunt or 1–10 bp microhomology junctions, small indels, or translocations (Chapter 13).
- **Nonsense variant**: A coding substitution that converts an amino acid codon into a premature stop codon, truncating the protein and often triggering mRNA degradation (Chapter 8).
- **Nonsense-mediated decay**: A cellular mRNA surveillance pathway that detects and degrades transcripts carrying premature termination codons before full translation (Chapter 8).
- **Norn cell**: Rare erythropoietin-producing interstitial cell originally characterized in the kidney and recaptured across kidney, lung, and heart tissues using Universal Cell Embeddings (Chapter 31).

---

## O

- **Orthogonalized dominance encoding**: Genotype encoding (0–1–0 under equal allele frequencies, adjusted by allele frequency otherwise) that isolates heterozygote deviation so dominance effects are statistically independent of additive allele dosage (0–1–2) (Chapter 15).
- **Overdominance**: Mode of genetic action in which heterozygotes exhibit more extreme phenotypic values than either homozygote (Chapter 15).

---

## P

- **Pangenome**: Multi-genome reference collection—often structured as a variation graph—integrating complete haplotypes from diverse individuals to represent both shared backbone sequences and population-specific variation (Chapter 4).
- **Parameter-free baseline (scTOP)**: Lightweight linear projection method using minimal computation (10⁴–10⁵× fewer FLOPs per cell than large transformers) that closely rivals large foundation models on within-species cell-type classification (Chapter 31).
- **Parent-of-origin effect (POE)**: A genetic effect in which the impact of an allele on a molecular trait or complex phenotype depends on whether it was inherited from the mother or the father, commonly arising at imprinted loci (Chapter 30).
- **Paternal age effect**: The strong increase in germline *de novo* mutations with a father's age at conception (+1.51 mutations per year in Icelandic trios), driven by continuous post-pubertal spermatogonial stem-cell divisions (Chapter 9).
- **Perturb-seq**: A high-throughput functional assay that combines pooled CRISPR perturbations with single-cell RNA sequencing so each cell reports both the guide RNA it received and the resulting transcriptome-wide gene expression shift (Chapter 26).
- **Perturbscape**: Analytical framework pairing single-cell CRISPR Perturb-seq screens with GWAS heritability mapping via contrastive gene programs and Trait Relevance Scores to connect fine-mapped GWAS loci, rare-variant burden genes, and *trans*-regulatory pathways (Turhan et al. 2026) (Chapter 19).
- **Phased assembly**: Diploid genome reconstruction in which maternal and paternal homologous chromosomes are separated into two distinct, continuous haplotype sequences rather than collapsed into one consensus (Chapter 4).
- **Phased genotype**: A genotype encoded with a pipe separator (such as 0|1) in VCF indicating which alleles reside together on the same maternal or paternal chromosome copy, in contrast to unphased slash notation (0/1) (Chapter 24).
- **Phenotypic variance (VP)**: Total observable variation of a quantitative trait across a population, partitioned in Fisher's model into additive (VA), dominance (VD), epistatic (VI), and environmental (VEnvironment) components (Chapter 16).
- **Polygenic model**: Quantitative genetic framework introduced by R. A. Fisher in 1918 demonstrating that continuous trait variation arises from the summed small additive effects of many Mendelian loci (Chapter 16).
- **Polygenic score (PGS)**: Individual-level quantitative index—also called a polygenic risk score (PRS) for disease outcomes—computed by summing GWAS effect sizes weighted by the effect alleles a person carries across thousands to millions of variants (Chapter 18).
- **Polygenic trait**: Complex phenotype shaped by the cumulative small additive effects of hundreds to thousands of genetic variants distributed across the genome rather than by a single gene (Chapter 15).
- **Polymorphism**: A common genetic variant present at greater than 1% allele frequency in a population, typically benign or associated with normal traits and complex disease risk (Chapter 8).
- **popEVE**: A proteome-wide missense severity model combining deep evolutionary models (EVE and ESM-1v) with human population variation via a Gaussian process so scores are directly comparable across different human genes (Chapter 11).
- **Population bottleneck**: A sharp temporary reduction in population size that eliminates rare alleles by chance and leaves lasting signatures of reduced diversity and extended linkage disequilibrium (Chapter 21).
- **Population stratification**: Confounding in GWAS that arises when cases and controls differ systematically in genetic ancestry, inflating association statistics genome-wide unless statistically corrected (Chapters 18, 21).
- **Population structure**: Systematic, continuous differences in allele frequencies among subgroups of a species shaped by geographic isolation, genetic drift, founder effects, bottlenecks, admixture, and local selection (Chapter 21).
- **Postzygotic mosaicism**: The presence of a newly arisen mutation in only a fraction of an individual's cells because it occurred during mitotic cell divisions after fertilization, yielding reduced allele balance and no paternal age effect (Chapter 9).
- **Pre-initiation complex (PIC)**: The multi-protein assembly of RNA polymerase II and general transcription factors (TFIIA through TFIIH) that forms on core promoter DNA to unwind the double helix and initiate transcription (Chapter 28).
- **Prime editor**: A Cas9 nickase fused to a reverse transcriptase guided by a prime editing guide RNA (pegRNA) that installs targeted point substitutions, small insertions, or small deletions without double-strand DNA breaks (Chapter 26).
- **Principal component analysis (PCA)**: A linear dimensionality-reduction method that projects millions of genotype markers onto orthogonal axes (principal components) capturing the largest axes of genetic ancestry variation (Chapter 21).
- **Probability of loss-of-function intolerance (pLI)**: A population constraint score (0 to 1) introduced by ExAC quantifying the probability that a gene is strongly intolerant of heterozygous protein-truncating variants (typically pLI ≥ 0.9) (Chapter 11).
- **Promoter**: The core DNA region immediately surrounding a gene's transcription start site where general transcription factors and RNA polymerase II assemble to initiate transcription (Chapter 28).
- **Protein language model (ESM-2)**: Deep neural model (15B parameters for ESM-2) pretrained on millions of protein amino-acid sequences that maps each protein-coding gene to a dense evolutionary vector, enabling ortholog-free cross-species comparison (Chapter 31).
- **Protein quantitative trait locus (pQTL)**: A genetic variant statistically associated with variation in the abundance of a specific protein—for example in blood plasma or brain tissue—capturing transcriptional and post-transcriptional regulation (Chapter 30).
- **Protein-truncating variant (PTV)**: A sequence variant predicted to shorten a coding reading frame—including nonsense, frameshift, and essential splice-site variants—distinct from the broader functional class of loss-of-function variants (Chapter 10).
- **Pseudoautosomal region (PAR)**: Homologous terminal segments (PAR1 and PAR2) shared between the human X and Y chromosomes that pair and recombine during male meiosis and escape X-inactivation (Chapter 2).
- **Purifying selection**: Natural selection that removes deleterious variants reducing survival or reproduction from a population, leaving strong depletion of damaging alleles in reference cohorts of healthy adults (Chapters 11, 20).

---

## Q

- **Quality score**: Logarithmic Phred-scaled measure (Q score) of base-calling confidence, where Q20 denotes 99% accuracy (1% error), Q30 denotes 99.9% accuracy (0.1% error), and Q40 denotes 99.99% accuracy (Chapter 5).
- **Quantile-quantile (QQ) plot**: Diagnostic plot comparing observed GWAS −log₁₀(p-values) against the uniform distribution expected under the null hypothesis to distinguish true upper-tail signals from global confounding (Chapter 18).
- **Quantitative genetics**: Branch of genetics that analyzes continuous and complex traits by partitioning phenotypic variance and covariance among relatives without requiring identification of individual causal genes (Chapter 16).

---

## R

- **Recombination fraction**: The probability (r) that two loci are separated by recombination in a single meiosis, ranging from 0 for completely linked loci to 0.5 for independently assorting loci (Chapter 23).
- **Recombination hotspot**: A narrow genomic interval (typically 1–2 kb) where crossovers and non-crossovers occur far above the genome-wide average, directed in humans primarily by sequence-motif binding of PRDM9 (Chapter 23).
- **Reference bias**: Systematic tendency for sequencing reads carrying non-reference alleles or ancestry-specific structural variants to align poorly or be misclassified when compared against a single linear reference genome (Chapter 4).
- **Reference genome**: Standardized representative DNA sequence of a species providing a shared coordinate system for aligning sequencing reads, locating genes, and comparing variants across individuals (Chapter 1).
- **Rescue experiment**: A causal validation test demonstrating that restoring missing gene function—through complementation, direct sequence correction, or allelic upregulation—reverses a mutant phenotype (Chapter 27).
- **Reverse genetics**: An experimental strategy that starts from a known gene or variant and deliberately perturbs it—via knockout, knockdown, editing, or activation—to determine its causal effect on cellular or organismal phenotypes (Chapter 26).
- **Ribosomal DNA (rDNA)**: Tandemly repeated ~45 kb gene arrays on the short arms of human acrocentric chromosomes (13, 14, 15, 21, and 22) encoding ribosomal RNA for ribosome biogenesis in the nucleolus (Chapter 2).
- **RNA sequencing (RNA-seq)**: High-throughput sequencing of reverse-transcribed RNA (cDNA) to quantify transcript abundance, detect differential gene expression, and measure alternative splicing genome-wide (Chapter 29).

---

## S

- **Sanger sequencing**: First-generation dideoxy chain-termination sequencing method achieving >99.9% accuracy on single DNA fragments sequentially, used to generate the Human Genome Project reference (Chapter 5).
- **Segmental duplication**: Large DNA block (typically kilobases to megabases long) present at multiple genomic locations with 90–99% sequence identity, predisposing chromosomes to structural rearrangements (Chapter 2).
- **Selection coefficient**: A measure (s) of the relative fitness reduction or advantage conferred by an allele; selection efficiently purges harmful variants only when s exceeds 1/Ne (Chapter 20).
- **Sequence-to-function foundation model**: A large deep-learning model—such as AlphaGenome, AlphaGenome 2, or Evo 2—that takes long DNA sequence context (up to 1 Mb) and predicts regulatory chromatin tracks, splicing, expression, or variant effects directly from sequence (Chapter 29).
- **Sequencing by synthesis (SBS)**: Short-read NGS chemistry used by Illumina platforms in which fluorescently labeled reversible-terminator nucleotides are incorporated and imaged cycle-by-cycle across millions of clonal clusters on a flow cell (Chapter 5).
- **Sequencing depth**: Average number of overlapping sequencing reads covering each base position in a target region (typically at least 30× for human whole-genome sequencing) needed to separate true variants from sequencing errors (Chapter 5).
- **Shotgun sequencing**: Sequencing strategy that breaks DNA into many random overlapping fragments, reads them in parallel, and computationally reassembles the overlaps into a continuous sequence (Chapter 1).
- **Sibling-control analysis**: Within-family study design comparing differentially exposed siblings born to the same parents to adjust for shared household environment and shared parental genetics (Chapter 17).
- **Single-cell RNA-seq (scRNA-seq)**: RNA sequencing performed with cell-specific barcodes and unique molecular identifiers so each read maps back to an individual cell, exposing cellular heterogeneity and rare cell types masked in bulk tissue (Chapter 29).
- **Single-Molecule Real-Time (SMRT) sequencing**: Long-read PacBio sequencing technology in which a single DNA polymerase immobilized inside a zero-mode waveguide (ZMW) records nucleotide incorporation flashes in real time (Chapter 5).
- **Single-nucleotide polymorphism (SNP)**: Single-base DNA sequence difference among individuals in a population (typically common polymorphisms) used as genetic landmarks and in association studies (Chapter 1).
- **Single-nucleotide variant (SNV)**: Any single-base-pair substitution identified relative to a reference genome, regardless of its frequency in the population (Chapters 7, 8).
- **Singleton**: A private genetic variant observed on only a single chromosome copy (allele count AC = 1) in a sequenced cohort, typically arising recently and enriched among strongly deleterious loss-of-function variants (Chapter 20).
- **Small nuclear RNA (snRNA)**: A class of non-coding RNA molecules—such as U4 and U5 encoded by *RNU4-2*, *RNU5B-1*, and *RNU5A-1*—that assemble the spliceosome and can harbor dominant neurodevelopmental disease variants (Chapter 10).
- **Sparse autoencoder**: Interpretability method that decomposes dense neural-network activations into sparse, human-interpretable features such as exon boundaries, transcription-factor binding motifs, or reading-frame shifts (Chapter 31).
- **State (State Embedding and State Transition)**: Perturbation virtual-cell architecture pairing a 600M-parameter ESM-2-anchored atlas encoder (167M cells) with an energy-distance set-transformer trained across Tahoe-100M, Parse-PBMC, and Replogle-Nadig perturbation datasets (Chapter 31).
- **String graph**: Graph-based genome assembly representation in which nodes represent DNA sequences and edges capture sequence overlaps, enabling long reads to trace unambiguous paths through repetitive arrays (Chapter 2).
- **Structural variant (SV)**: A genomic rearrangement of 50 base pairs or larger—including deletions, duplications, insertions, inversions, translocations, and complex events—affecting more total bases per genome than all SNVs combined (Chapters 4, 13).
- **Synonymous variant**: A coding single-nucleotide change that alters a codon without changing the encoded amino acid, usually benign unless it perturbs splicing or translation efficiency (Chapter 8).
- **Synthesis-dependent strand annealing (SDSA)**: A meiotic double-strand break repair pathway in which an invading single strand copies a short segment from the homologous chromosome and re-anneals to its original partner, always yielding a non-crossover (Chapter 23).

---

## T

- **T2T-CHM13**: First complete, gapless assembly of the 22 human autosomes and X chromosome (3.055 Gb, 2022), generated by the Telomere-to-Telomere Consortium from the CHM13 cell line and combined with T2T-Y in T2T-CHM13v2.0 (Chapter 2).
- **Tandem repeat**: A genomic locus where a short DNA motif repeats head-to-tail, exhibiting elevated mutation rates via polymerase slippage and high motif-level heterozygosity resolved by long-read pangenomes (Chapter 13).
- **Target capture**: Hybridization-based enrichment step in whole-exome sequencing that binds biotinylated oligonucleotide baits to exonic DNA fragments and pulls them down with streptavidin magnetic beads while washing away non-coding DNA (Chapter 6).
- **Telomerase**: Ribonucleoprotein enzyme complex composed of the TERT reverse transcriptase catalytic subunit and TERC RNA template that adds TTAGGG repeats to chromosome ends, enabling cellular immortalization in lines such as CHM13hTERT (Chapter 3).
- **Telomere**: Protective repetitive DNA cap (tandem TTAGGG repeats in humans) at the physical ends of linear chromosomes that prevents degradation and chromosome fusion (Chapter 2).
- **Topologically associating domain (TAD)**: An insulated three-dimensional genomic neighborhood—typically 100 kb to a few megabases wide and bordered by convergent CTCF sites—within which enhancers preferentially contact local promoters (Chapter 28).
- **TranscriptFormer**: 12-layer generative transformer (302M active parameters) pretrained on 112 million cells across 12 species (~1.53 billion years of evolution) using ESM-2 protein embeddings and a bag-of-transcripts objective (Chapter 31).
- **Trio sequencing**: Simultaneous sequencing of an affected proband and both biological parents to distinguish true *de novo* mutations from inherited variants, sequencing errors, and parental mosaicism (Chapter 9).

---

## U

- **Uniform Manifold Approximation and Projection (UMAP)**: A nonlinear dimensionality-reduction technique that embeds high-dimensional genotype data into two or three dimensions while preserving local neighborhood relationships among individuals (Chapter 21).
- **Universal Cell Embeddings (UCE)**: 33-layer (>650M-parameter) self-supervised transformer trained on >36 million cells across 8 species that encodes chromosome-ordered, ESM-2-embedded cell sentences into a shared 1,280-dimensional cross-species cell space (Chapter 31).
- **Universal Representations and Virtual Instruments**: Core two-layer design of an AI Virtual Cell pairing shared multi-scale biological embeddings (Universal Representations) with Decoder modules (assay readouts) and Manipulator modules (perturbation transitions) (Chapter 31).

---

## V

- **Variance partitioning**: Statistical decomposition of observed trait variation into distinct genetic, behavioral, shared-family, microbial, and unique-environmental components to separate direct causes from confounders (Chapter 17).
- **Variant annotation**: Process of attaching biological and clinical context—genomic location, functional protein or splicing consequence, population allele frequency, and known disease links—to raw variant calls (Chapter 7).
- **Variant call format (VCF)**: Standard text file format listing genetic variants detected relative to a reference genome, including genomic coordinates, reference and alternate alleles, quality metrics, read depth, and sample genotypes (Chapters 6, 24).
- **Variant calling**: The computational process of comparing aligned sequencing reads against a reference genome to identify positions where a sample carries alternate alleles and infer individual genotypes (Chapter 24).
- **Variant of uncertain significance (VUS)**: Genetic variant lacking sufficient population, functional, or clinical evidence to be classified as either pathogenic or benign, often reclassified as new clinical and population data accumulate (Chapters 7, 8).
- **VCBench**: Multi-dimensional benchmark auditing virtual-cell models across combinatorial perturbation recovery (PRR), cross-species universality, gene-regulatory-network inference, RNA-to-protein transfer, and temporal ordering (Chapter 31).
- **Virtual Cell Challenge**: CASP-style open community blind benchmark evaluating single-cell perturbation prediction across ~300,000 scRNA-seq profiles spanning 300 CRISPRi perturbations in H1 human embryonic stem cells (Chapter 31).
- **Virtual embryo**: Multiscale spatiotemporal simulation scaling single-cell virtual models to 3D organogenesis by integrating spatial transcriptomics, time-resolved multi-omics, live imaging, and lineage tracing (Chapter 31).
- **VP64**: A compact, modest transcriptional activator domain fused to dCas9 in CRISPRa systems, used in the SCN2A haploinsufficiency study to boost expression without excessive overshoot (Chapter 27).
- **VPR**: A strong multipart transcriptional activator domain combining VP64, p65, and Rta fusions to drive high-level gene activation in CRISPRa systems (Chapter 27).

---

## W

- **Whole-exome sequencing (WES)**: Targeted NGS strategy using biotinylated complementary probes and magnetic beads to enrich and sequence protein-coding exons at high depth (typically 100–150×) (Chapter 6).
- **Whole-genome sequencing (WGS)**: Unbiased sequencing of an entire genome (~3.2 Gb in humans, typically 30–40× depth) without target enrichment, detecting coding, non-coding, regulatory, deep intronic, and structural variants (Chapter 6).

---

## Z

- **Zero-shot transfer**: Applying a pretrained foundation model directly to a new tissue, assay, or unseen species without updating model weights on labeled examples from that target domain (Chapter 31).
- **Zero-shot variant effect scoring**: Predicting the functional or pathogenic impact of a DNA mutation directly from a pretrained model's learned evolutionary sequence likelihood without fine-tuning on labeled clinical variants (Chapter 31).
