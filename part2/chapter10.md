# Chapter 10. Dominant Alleles in Human Disorders

When you hear "dominant allele" in genetics, you might think back to Mendel's peas—where one version of a gene masks the other. In medical genetics, dominance means something more specific: **a single mutated copy of a gene is enough to cause disease**, even when the other copy is perfectly normal. This contrasts with recessive diseases, where you need mutations in both copies to see a phenotype.

Why does one bad copy matter so much? Usually, the mutation disrupts the gene's function in a way that one good copy can't fully compensate for. **Whole-exome sequencing (WES)** and targeted sequencing have made it much easier to find these dominant alleles by letting us scan protein-coding regions (or specific non-coding regions) for rare variants that cause disease.

This chapter walks through how dominant alleles cause disease, focusing on two main types of mutations: **protein-truncating variants (PTVs)** that cut proteins short, and **missense variants** that swap one amino acid for another. We'll look at real examples from Kabuki syndrome, autism, seizures, congenital heart disease, and neurodevelopmental disorders caused by mutations in small RNA genes. Each example shows how sequencing, combined with smart filtering for rare variants and predictions of which changes are harmful, helps us connect a dominant allele to a disease.

---

## Molecular Mechanisms of Dominant Alleles

So how does a single mutant copy—in what we call a **heterozygous** genotype (one mutant, one normal)—cause disease? Two main mechanisms:

**Protein-Truncating Variants (PTVs)**: These are mutations that chop proteins short. **Nonsense mutations** introduce a premature stop sign in the genetic code, while **frameshift mutations** shift the reading frame, scrambling everything downstream. Both produce incomplete, usually nonfunctional proteins. The result is often **haploinsufficiency** (**Figure 10-1b**)—one good copy can't make enough protein to keep things running smoothly. Think of a developmental gene: if you don't have enough of its product, critical processes during embryonic development can go wrong, leading to birth defects.

**Missense Variants**: These swap out a single amino acid in the protein. Depending on where and what gets swapped, this can have dramatic effects. Some missense mutations create a protein with a new, harmful function—a **gain-of-function (GoF)** mechanism (**Figure 10-1d**). Others produce a defective protein that gums up the works by interfering with the normal version—a **dominant-negative effect** (**Figure 10-1c**). For instance, a missense mutation in an ion channel gene might disrupt the channel's ability to open and close properly, throwing off cellular signaling in neurons and causing neurological problems.

These mechanisms explain why dominant alleles are, well, dominant: one mutant copy can overpower the normal one, affecting everything from embryonic development to brain function to heart formation. Let's see how this plays out in specific diseases.

![Two gene copies with the protein pairs that they produce, in a normal cell and with three kinds of change, each with a bar for the activity](../assets/figures/ch10_fig01_mechanisms.png)

**Figure 10-1. Three ways one changed copy can cause disease.** The protein in this invented example works only as a pair. Blue comes from the intact copy, and red from the changed copy. The dashed line is the normal activity. (a) Two intact copies give the normal amount. (b) Haploinsufficiency: a stop codon (stop sign) leaves half of the protein. (c) Dominant-negative effect: the changed protein joins the normal one, and no pair with a changed protein works (crosses). If the partners meet at random, only one pair in four is intact. (d) Gain of function: the changed protein is too active.

---

## Kabuki Syndrome: PTVs in *KMT2D*

Kabuki syndrome is a developmental disorder that shows us PTVs in action. **WES** was used to figure out what was going wrong at the genetic level, revealing that mutations in the *KMT2D* gene (formerly called *MLL2*) were the culprit—and these mutations behave as dominant alleles ([Ng et al. 2010, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2930028/)).

### Finding *KMT2D* Mutations with WES

The study started with ten people who had Kabuki syndrome but were unrelated to each other. WES was used to sequence all the protein-coding parts of their genomes—about 1–2% of the total genome, but the part where most disease-causing mutations hide.

To zero in on disease-causing variants, **allele frequency filtering** was applied: any variant already listed in dbSNP129 or the 1000 Genomes Project, or seen in control exomes, was removed. The logic? If a variant causes a serious developmental disorder, it shouldn't be common in the general population. Filtering alone was not enough. The only gene with a new variant in all ten people was *MUC16*, a very long gene that was probably a false positive. The answer came from ranking the patients by how typical their Kabuki features were and keeping only nonsense, frameshift, and other loss-of-function variants. *KMT2D* then stood out, with a nonsense or frameshift mutation in seven of the ten exomes. Sanger sequencing found mutations in two more people, making nine out of ten (**Figure 10-2a**).

To confirm this wasn't a fluke, *KMT2D* was sequenced in 43 more people with Kabuki syndrome, with mutations found in 26 of them (**Figure 10-2b**). That is convincing evidence that *KMT2D* is a major player in this disease.

![Ten patients in three rows, 43 more patients, squares for 32 mutations, and small family trees](../assets/figures/ch10_fig02_finding_kmt2d.png)

**Figure 10-2. Finding the gene of Kabuki syndrome.** (a) Each person icon is one of the ten patients. All ten had a new variant in the very long gene *MUC16* (yellow), which was probably a false positive. Seven had a PTV in *KMT2D* (red), and Sanger sequencing found mutations in two more (dashed frames). (b) Of 43 more patients, 26 had a mutation. (c) Each square is one of the 32 mutations in the first study. (d) Red marks people with the mutation. It was new in all twelve children whose parents could both be tested, and in two other families it came from an affected parent. Which parent is red is arbitrary. Data: Ng et al. (2010).

What kinds of mutations were found? Mostly **nonsense** and **frameshift** mutations—both PTVs. Nonsense mutations turn a "keep going" signal into a "stop here" signal, while frameshifts shift the three-letter reading frame of the genetic code, producing gibberish. The result in both cases: a truncated, useless protein instead of the full-length histone methyltransferase that *KMT2D* normally encodes.

Mapping these 32 mutations across the 54 exons of *KMT2D* reveals 20 nonsense mutations, 7 small insertions or deletions, and 5 amino acid substitutions distributed across its functional domains (**Figure 10-2c**; [Ng et al. 2010, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2930028/), Figure 1). Most cluster before the SET domain at the end of the gene, which is critical for the enzyme's methylation activity. If you cut the protein off before you get there, you lose function.

Interestingly, in all twelve cases where DNA from both parents was available, the mutation was *de novo*—it appeared spontaneously in the affected individual and wasn't present in either parent (**Figure 10-2d**). In two other families, the mutation was passed from an affected parent to a child. Both scenarios make sense for a dominant disorder: you only need one mutant copy to have the disease.

### How It Causes Disease

The mechanism here is **haploinsufficiency**. *KMT2D* encodes a histone methyltransferase—an enzyme that adds methyl groups to histones, the proteins that DNA wraps around. This modification is like a dimmer switch for genes: it helps control which genes are turned on or off during development.

When you have a PTV in one copy of *KMT2D*, you lose about half of the enzyme. That doesn't sound too bad, but development is incredibly sensitive to gene dosage. One good copy just can't make enough enzyme to maintain normal gene expression patterns. The result? Abnormal development, particularly affecting the face, skeleton, heart, and brain—the hallmarks of Kabuki syndrome.

As mapped across the KMT2D protein ([Ng et al. 2010, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2930028/), Figure 1), most PTVs hit before the SET domain, meaning the truncated protein is missing the key part that performs methylation. Even if the cell tries to make protein from the mutant allele, it is useless. You are left with just the output from one functioning allele, and that is not enough (**Figure 10-3**).

![An intact and a shortened protein drawn to scale, and two rows of nucleosomes with many and with few marks](../assets/figures/ch10_fig03_set_domain.png)

**Figure 10-3. Why a shortened KMT2D protein does not work.** (a) The SET domain (red) attaches the methyl groups, and it lies at the very end of the protein. The nonsense mutation p.Lys4527* (K4527X in the original study) stops the protein before it (stop sign), and the dashed part is missing. Blue and purple boxes are other domains. The lengths are to scale. (b) With two working copies, many histone tails carry a methyl mark. (c) With one working copy, there is half as much enzyme, and fewer tails are marked. The numbers of enzymes and marks are illustrative.

<iframe src="../assets/animations/kmt2d-set-domain.html" title="Why a truncated KMT2D protein cannot methylate histones" loading="lazy" style="display:block;width:100%;height:593px;margin:1.5em 0 1em;border:0">

![Why a truncated KMT2D protein cannot methylate histones](../assets/animations/kmt2d-set-domain.png)

</iframe>

This animation follows one nonsense mutation from the study, K4527X, which was passed from an affected parent to a child in one family. Protein lengths and domain positions are drawn to scale. The ribosome stops at codon 4,527 of 5,537, and the SET domain begins only at about codon 5,400, so even a truncated protein that survives cannot methylate histones. The numbers of enzymes and marked histone tails are illustrative.

This is textbook dominant inheritance: one mutant copy is sufficient to cause disease. The prevalence of *de novo* mutations explains why most cases are sporadic (parents are unaffected, but the child has the disorder). When mutations are inherited, it is from an affected parent, confirming the dominant pattern. WES, combined with careful filtering and validation, made it possible to nail down *KMT2D* as the culprit gene, showing how dominant PTVs can derail development by disrupting critical molecular processes.

---

## Autism and Seizures: Diverse *SCN2A* Variants

The *SCN2A* gene gives us a more complex story. It encodes NaV1.2, a sodium channel protein that is essential for neurons to fire properly. Mutations in *SCN2A* can cause several different neurological problems—autism spectrum disorder (ASD), benign infantile familial seizures (BIFS), and epileptic encephalopathy (EE)—depending on exactly how the mutation affects the protein. Again, we are talking about dominant alleles: one mutant copy in a heterozygous individual is enough to cause disease. Many of these mutations were found with **WES**, and the effects of the ASD variants were then tested in cells to understand how they work ([Ben-Shalom et al. 2017, Biological Psychiatry](https://doi.org/10.1016/j.biopsych.2017.01.009)).

### Finding *SCN2A* Variants with WES

The study collected 148 *SCN2A* variants from the literature, found in 148 families with ASD, BIFS, EE, and related conditions. The variants chosen for testing in cells came from WES of 4,109 people with ASD. To filter out noise, **allele frequency filtering** was applied: any variant that showed up more than 10 times per million alleles (frequency > 10⁻⁵) in the ExAC database was excluded. This meant the focus was on extremely rare variants—the kind that might cause severe disease.

For **missense variants** (which change one amino acid), prediction tools like SIFT and PolyPhen were used to figure out which ones were likely to be harmful. These tools look at how important each amino acid is based on evolution—if an amino acid has been conserved for millions of years across species, changing it is probably bad news.

What was found? In ASD, about half the mutations were PTVs (52%) and half were missense variants (48%, **Figure 10-4d**), and almost all were *de novo*—new mutations in the affected child. In BIFS and EE, the vast majority (95–96%) were missense variants. BIFS variants were often inherited from a parent who also had seizures, while EE variants were mostly *de novo*.

![Sodium channels in a membrane and the impulses of a model neuron with normal copies, with a loss of function and with a gain of function, and bars for the kinds of variants](../assets/figures/ch10_fig04_scn2a.png)

**Figure 10-4. Opposite effects of *SCN2A* variants.** (a) Blue channels come from the normal copy, and small yellow dots are sodium ions. The gray bar marks the input current. (b) A PTV makes no channel (dashed), and some missense variants make a channel that carries no current (crossed). In both cases half of the current is lost, and the neuron fires less. (c) The changed channels (red) open too easily, and the neuron fires more. (d) PTVs are navy, missense variants are yellow, and other variants are gray. Seizures stand for BIFS and EE. The impulses come from a simplified simulation with half of the channels in (b) and I1473M in one copy in (c). The proportions are from Ben-Shalom et al. (2017).

These mutations map onto the NaV1.2 protein structure in a revealing pattern (**Figure 10-5**). The protein has four repeating domains (I–IV), each with six transmembrane segments. ASD missense variants (red) cluster around the pore loop—the channel's ion selectivity filter—while ASD PTVs (blue) are spread along the protein. BIFS variants (yellow) and EE variants (green) cluster in the voltage sensor region (segments 4–5), which controls whether the channel opens or closes. The named variants like C959X (a nonsense mutation causing ASD) and R1319Q (a missense mutation causing BIFS) show how different types of mutations in different locations lead to different diseases.

![Distribution of SCN2A variants across the four transmembrane domains of the NaV1.2 sodium channel](../assets/figures/BenShalom2017-BiolPsy-Figure1.jpg)

**Figure 10-5. *SCN2A* genotypes and clinical phenotypes map onto distinct domains of the NaV1.2 channel.** (A) Benign infantile familial seizure (BIFS; yellow) and epileptic encephalopathy (EE; green) missense variants cluster in voltage-sensor segments across the four NaV1.2 transmembrane domains (I–IV). (B) Autism spectrum disorder (ASD) PTVs (blue) span the protein, whereas ASD missense variants (red) cluster in the pore-loop ion selectivity filter; circle size indicates the number of individuals carrying each variant. (C) Eight ASD missense variants concentrate in the pore loops. (D) Non-verbal IQ distributions among ASD cases with or without *SCN2A* *de novo* variants. Source: Ben-Shalom, R. et al. (2017). Opposing effects on NaV1.2 function underlie differences between *SCN2A* variants observed in individuals with autism spectrum disorder or infantile seizures. *Biological Psychiatry*, 82(3):224–232 ([DOI](https://doi.org/10.1016/j.biopsych.2017.01.009)). License: CC BY-NC-ND 4.0.

### How They Cause Disease

Here is where it gets interesting. The study didn't just find the mutations—it tested them in cells to see what they actually do to the channel.

In ASD, PTVs like C959X cause **haploinsufficiency** (**Figure 10-4b**): you lose half your functional sodium channels because one allele makes a truncated, useless protein. But the ASD missense variants (like R379H in the pore loop) also reduce channel function, just through a different mechanism—**loss-of-function**. The mutant channel either doesn't conduct sodium ions properly or doesn't get to the cell surface. Either way, neurons don't fire as readily as they should during development, which apparently contributes to ASD.

In contrast, BIFS and EE missense variants (like L1563V in BIFS and I1473M in EE) cause **gain-of-function** (**Figure 10-4c**): the mutant channel is hyperactive. It opens too easily or stays open too long, making neurons fire excessively. The result? Seizures. The difference between BIFS (relatively mild seizures in infancy that usually go away) and EE (severe, treatment-resistant seizures) seems to relate to how much the channel is hyperactivated and when in development the mutation exerts its effects.

**Figure 10-6** shows the loss-of-function side of this story. ASD variants were expressed in HEK293 cells, and sodium current through the channels was measured. The PTVs and most of the missense variants carried no current. Three missense variants (D12N, D82G, and T1420M) still carried current, but altered how the channel opened or closed, or how many channels worked. BIFS and EE variants are not included in **Figure 10-6**.

![Sodium currents measured across NaV1.2 variants in HEK293 cells](../assets/figures/BenShalom2017-BiolPsy-Figure2.jpg)

**Figure 10-6. Autism-associated *SCN2A* variants reduce or abolish NaV1.2 sodium currents.** All recordings are from HEK293 cells expressing wild-type and mutant channels. (A) Representative sodium current traces for wild-type (WT) channels, contrasted with absent current from C959X (a PTV) and R937H (a missense variant). (B) Peak current density across tested variants; variants in red and yellow do not differ from cells lacking the channel. (C, D) Voltage dependence of activation and inactivation, showing that D82G channels require stronger depolarization to open. (E) Fast inactivation kinetics. (F, G) Single-channel conductance and functional channel count, which are reduced for D82G and T1420M. Source: Ben-Shalom, R. et al. (2017). Opposing effects on NaV1.2 function underlie differences between *SCN2A* variants observed in individuals with autism spectrum disorder or infantile seizures. *Biological Psychiatry*, 82(3):224–232 ([DOI](https://doi.org/10.1016/j.biopsych.2017.01.009)). License: CC BY-NC-ND 4.0.

<iframe src="../assets/animations/scn2a-loss-and-gain.html" title="How two SCN2A variants change neuronal firing in opposite directions" loading="lazy" style="display:block;width:100%;height:585px;margin:1.5em 0 1em;border:0">

![How two SCN2A variants change neuronal firing in opposite directions](../assets/animations/scn2a-loss-and-gain.png)

</iframe>

This animation gives three model neurons the same input current. C959X leaves half the usual number of channels, so the neuron fires less. R379H ends in a similar loss by another route: the channel is made but carries no current. I1473M, one of the EE variants mapped in **Figure 10-5A**, makes a channel that opens at a more negative voltage, so the neuron fires more. The voltage traces and spike counts come from a simplified simulation, not from recordings of patient neurons.

Why are these dominant alleles? Because one mutant copy is enough to cause disease. In ASD, you lose about half your channel function, either because a PTV makes no working channel or because a missense variant makes a channel that does not work properly. The study found no sign that channels carrying no current interfere with the normal channels, so the problem is the missing half. In BIFS and EE, the hyperactive mutant channels throw off the balance even though you still have normal channels from the other allele. The mutant allele dominates the cellular phenotype.

The prevalence of *de novo* mutations in ASD and EE explains why these are usually sporadic cases—the parents don't have the mutation. In BIFS, inherited mutations show classic dominant inheritance: an affected parent passes it to a child. WES, combined with functional testing in cells, revealed how the same gene can cause different diseases depending on where and how it is mutated—a great example of genetic complexity.

---

## Congenital Heart Disease: Multiple Dominant Genes

Congenital heart disease (CHD)—structural heart defects present at birth—can be caused by mutations in many different genes. A massive study looked at over 11,000 people with CHD using **WES** and targeted sequencing, identifying 60 genes where rare variants significantly increased disease risk ([Sierant et al. 2025, PNAS](https://doi.org/10.1073/pnas.2420343122)).

### Finding CHD Genes with WES and Targeted Sequencing

The study analyzed 11,555 people with CHD, using WES to scan the whole exome and targeted sequencing to zoom in on 248 genes already suspected of causing heart defects. **Allele frequency filtering** focused on rare variants—those with frequencies of 10⁻⁵ or lower (one in 100,000 or rarer) in the BRAVO and EVS databases. People in gnomAD served as controls. For missense variants, Meta-SVM was used to predict which ones were likely damaging. This effort identified 60 genes with significant burdens of PTVs and damaging missense variants, explaining about 10% of CHD cases (**Figure 10-7a**). About half of the damaging variants were *de novo* (new mutations in the child), and half were inherited from a parent. Three genes stood out as major contributors: *NOTCH1*, *KMT2D* (the same Kabuki syndrome gene—it also causes heart defects), and *MYH6*. *NOTCH1* missense variants were particularly common in tetralogy of Fallot, a specific type of CHD (**Figure 10-8**). *KMT2D* PTVs caused both heart and neurodevelopmental problems. *MYH6* missense variants often caused isolated heart defects without affecting the brain.

![One hundred patients of whom ten are marked, a heart and a brain with risk grids for two genes, and a chain of amino acids with three cysteine pairs](../assets/figures/ch10_fig07_heart_genes.png)

**Figure 10-7. Dominant genes of congenital heart disease.** (a) Variants in the 60 genes explain about 10% of the cases (red). (b) Each grid has 100 squares, and red shows the share of patients with a neurodevelopmental disorder. *MYH6* mainly affects the heart, and *CHD7* almost always affects the brain as well. (c) Each circle is an amino acid of an EGF-like domain. Six cysteines (C) form three pairs (yellow lines). (d) When a variant replaces one cysteine (red), its partner stays alone (red ring). The positions in the chain are schematic. Data for (a) and (b): Sierant et al. (2025).

The relationship between CHD and neurodevelopmental disorders (NDD) varies dramatically across these 60 genes (**Figure 10-7b**). Some genes, like *MYH6*, rarely cause NDD (about 4% risk)—the mutation mainly affects the heart. Others, like *CHD7*, almost always cause NDD in addition to heart defects (95% risk). NDD is also very common with *KMT2D* PTVs, while *NOTCH1* PTVs are found both in people with only a heart defect and in people who also have NDD. This spectrum makes sense: some genes are expressed mainly in the heart, while others are critical for both heart and brain development.

![Rare damaging NOTCH1 missense variants mapped across EGF-like domains in congenital heart disease](../assets/figures/Sierant2025-PNAS-Figure3.jpg)

**Figure 10-8. Rare *NOTCH1* missense variants cluster in EGF-like domains in congenital heart disease.** (A) Rare damaging missense variants along the NOTCH1 protein. Variants above the protein were found in people with tetralogy of Fallot (TOF) or conotruncal defects (CTD), and variants below in people with other types of CHD. Yellow marks variants that add or remove a cysteine, and green marks all others; line height reflects how often each variant was seen. Most cysteine-altering variants lie in the first 18 EGF-like domains, especially domain 5, and nearly all occur in TOF or CTD. (B) Structure of EGF-like domain 5: black lines mark disulfide bonds between paired cysteines that hold the domain in shape, and blue labels mark amino acids changed to or from cysteine. Source: Sierant, M. C. et al. (2025). Genomic analysis of 11,555 probands identifies 60 dominant congenital heart disease genes. *PNAS* ([DOI](https://doi.org/10.1073/pnas.2420343122)). License: CC BY 4.0.

### How They Cause Disease

The three main mechanisms mirror what we have seen before:

**Haploinsufficiency** (*KMT2D*): PTVs in *KMT2D* produce truncated, nonfunctional histone methyltransferases. One working copy can't make enough enzyme to properly regulate the genes needed for heart development. *KMT2D* mutations also frequently cause neurodevelopmental problems because the same chromatin regulation is critical in the developing brain.

**Altered protein structure** (*NOTCH1*): Many *NOTCH1* missense variants add or remove a cysteine residue in the EGF-like domains (**Figure 10-7c,d**, **Figure 10-8B**). Cysteines form pairs that hold each domain in shape, so these variants leave one cysteine without a partner. NOTCH signaling is essential for heart formation, and these variants are linked mainly to tetralogy of Fallot and related defects. *NOTCH1* PTVs are linked to a broader range of heart defects. How the cysteine variants act when normal NOTCH1 protein is also present is not settled by this study.

**Altered protein function** (*MYH6*): Missense variants in *MYH6*, which encodes cardiac myosin, likely alter the motor protein's ability to contract properly. The exact mechanism might involve gain-of-function (abnormal contractile activity) or dominant-negative effects (interfering with normal myosin), but either way, one mutant copy is enough to disrupt heart muscle development and function.

The statistical enrichment of PTVs and damaging missense variants across these 60 genes confirms that a single mutant allele significantly increases CHD risk. In a heterozygous individual, one bad copy of *KMT2D*, *NOTCH1*, or *MYH6* is sufficient to disrupt heart development. *De novo* mutations explain many sporadic CHD cases, while inherited mutations (especially in *MYH6*) show classic dominant inheritance patterns.

This study demonstrates the power of large-scale sequencing: by analyzing over 11,000 individuals, dozens of dominant CHD genes could be statistically validated, improving genetic diagnosis and revealing the molecular diversity underlying congenital heart defects.

---

## Neurodevelopmental Disorders: Non-Coding Variants in *RNU4-2*, *RNU5B-1*, and *RNU5A-1*

All the examples so far have been in protein-coding genes. But what about mutations outside of exons? A striking example comes from neurodevelopmental disorders caused by mutations in **small nuclear RNA (snRNA)** genes like *RNU4-2*, *RNU5B-1*, and *RNU5A-1*. These genes don't encode proteins—they encode RNA molecules that are part of the spliceosome, the cellular machine that cuts and pastes pre-mRNA to make mature mRNA. Whole-genome sequencing (WGS)—not WES, since these genes are non-coding—was used to search for these mutations in a French cohort of 23,649 people with rare disorders, and more patients were added through international collaborations ([Nava et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02184-4)).

### Finding snRNA Variants with Whole-Genome Sequencing

Since WES only covers protein-coding regions, whole-genome sequencing was needed to examine snRNA genes. **Allele frequency filtering** focused on rare variants—specifically, those with fewer than 10 alleles in the gnomAD database (v4.1.0), making them extremely rare in the general population. For **pathogenicity** assessment, traditional protein prediction tools like SIFT don't work because there is no protein. Instead, conservation scores (is this nucleotide unchanged across species?) and structural analysis (does the mutation disrupt the RNA's folded structure?) were used. snRNAs fold into specific 3D shapes to function properly, and mutations that disrupt these structures are likely harmful.

The study found 150 people with variants in *RNU4-2*. In 146 of them (145 probands and one identical twin), the variant was classified as pathogenic or likely pathogenic, which means that it causes or probably causes ReNU syndrome. The other 4 had variants of uncertain significance. Another 21 people had variants in *RNU5B-1* or *RNU5A-1*. Almost all were *de novo* mutations—new in the affected child. The variants were mostly single-nucleotide changes or small insertions. The pathogenic variants in *RNU4-2* map onto the U4 snRNA secondary structure, clustering in critical regions like stem III and the T-loop/quasi-pseudoknot—parts of the RNA that are essential for the spliceosome to work and are almost completely conserved and devoid of variation in gnomAD (**Figure 10-9**). One insertion, n.64_65insT, was found in 106 of the 150 people (71%, **Figure 10-10d**), suggesting it is a hotspot.

![Evolutionary conservation and gnomAD population variation across U4 and U5 snRNA genes](../assets/figures/Nava2025-NatGenet-ExtDataFig1.png)

**Figure 10-9. Evolutionary conservation and population depletion of U4 and U5 snRNA genes.** (a) *RNU4-2*: top rows align the U4 sequence across species alongside human *RNU4-2* and *RNU4-1*. Arrowheads mark variants found in this study (black for pathogenic or likely pathogenic, gray for uncertain), most falling within an 18-base region (gray bar). Plots below show how often each position varies in gnomAD, with pink shading marking invariant positions; in *RNU4-2*, the 18-base region is almost empty of variants in the general population. (b) Same view for *RNU5B-1* and related U5 genes, where pathogenic variants gather in 5′ loop I (gray bar). Source: Nava, C. et al. (2025). Dominant variants in major spliceosome U4 and U5 small nuclear RNA genes cause neurodevelopmental disorders through splicing disruption. *Nature Genetics* ([DOI](https://doi.org/10.1038/s41588-025-02184-4)). License: CC BY-NC-ND 4.0.

### How They Cause Disease

These variants disrupt RNA structure and function directly. The mutant snRNA is thought to act within the spliceosome, where it interferes with pre-mRNA splicing. For example, the *RNU4-2* n.64_65insT insertion lies in the T-loop and probably disturbs how U4 interacts with U6 (another snRNA component, **Figure 10-10a,b**). This makes the choice of 5′ splice site less accurate. The result? Splicing changes in many genes, but each change is mild. Most are shifts in the balance between mRNA isoforms that people without the variant also make, not new abnormal isoforms (**Figure 10-10c**).

![Paired U4 and U6 sequences without and with an extra base, an exon with two possible ends, stacks of mRNAs, and a grid of patients](../assets/figures/ch10_fig10_rnu4_2.png)

**Figure 10-10. One extra base in U4 snRNA.** (a) U4 pairs with U6 on both sides of a loop. The framed bases of U6 (ACAGAGA) read the 5′ splice site. The sequences are real, and U6 is written from its 3′ end. (b) The insertion n.64_65insT adds one U (red) and is thought to loosen the position of the framed bases. (c) An exon of *MAP4K4* has two 5′ splice sites that lie 24 bases apart. The blue line joins the exons without these bases, and the red line joins them with the bases (yellow). With the changed U4, more mRNAs contain them. The black dot and the wavy line are the two ends of an mRNA. The numbers of mRNAs are illustrative. (d) Each square is one person with an *RNU4-2* variant, and 106 of 150 have this same insertion (red). Data for (d): Nava et al. (2025).

<iframe src="../assets/animations/rnu4-2-splice-site.html" title="How one extra base in U4 snRNA shifts the choice of 5′ splice site" loading="lazy" style="display:block;width:100%;height:448px;margin:1.5em 0 1em;border:0">

![How one extra base in U4 snRNA shifts the choice of 5′ splice site](../assets/animations/rnu4-2-splice-site.png)

</iframe>

This animation shows real U4, U6, and *MAP4K4* sequences. *MAP4K4* is one of the genes whose 5′ splice-site choice shifts in people with *RNU4-2* variants; the alternative site lies 24 bases downstream, so the exon becomes 24 bases longer. The loop shape is simplified, and the way the extra base loosens the U6 ACAGAGA sequence is a proposed mechanism rather than an observed one. The numbers of mRNAs are illustrative.

RNA sequencing of lymphocytes from 19 people with *RNU4-2* variants found altered splicing patterns, particularly at 5′ splice sites, where 111 events differed from controls. *RNU5B-1* and *RNU5A-1* variants lie in the loop of U5 that helps align exons during splicing. The six people tested did not share one splicing pattern; the effects seemed to differ from variant to variant. Unlike the haploinsufficiency we saw with *KMT2D* or the gain-of-function in *SCN2A*, this is more like throwing a wrench into a complex machine. The mutant snRNA acts as a dominant allele not because there isn't enough functional RNA (there is still one good copy), but because the defective RNA seems to disturb spliceosome function. The result is a widespread but mild shift in splicing. Several of the affected genes are already linked to neurodevelopmental disorders, which may help explain disorders like ReNU syndrome, although splicing was measured in blood cells and not in neurons.

Why dominant? One mutant copy of *RNU4-2* produces enough defective snRNA to disrupt splicing, even in the presence of normal snRNA from the other allele. The prevalence of *de novo* mutations explains why these disorders are usually sporadic. The recurrent n.64_65insT insertion shows that this particular change is especially potent—one bad allele is all it takes. This example expands our understanding of dominant alleles beyond proteins to include non-coding RNAs, showing that WES alone isn't enough for comprehensive genetic diagnosis. Whole-genome sequencing is necessary to catch these non-coding culprits.

---

## Genetic Variant as Allele Leading to Phenotypic Changes

Let's zoom out for a moment and connect this back to what Mendel discovered with his peas. Mendel figured out that traits are determined by **alleles**—different versions of a gene. In his experiments, a purple flower allele dominated over a white flower allele. In modern terms, those alleles are **genetic variants**—specific DNA sequences at a genomic location that differ from a reference sequence or from other versions in the population. A genetic variant is an allele. In dominant disorders, one mutant allele in a **heterozygous** individual (one mutant, one normal) is sufficient to cause disease. According to the **central dogma** of molecular biology (DNA → RNA → protein → cellular function → tissue function → organism phenotype), changes in DNA propagate through this cascade to produce observable traits or diseases. This section traces how dominant alleles travel through the central dogma, from variant to phenotype, using our examples.

### Variants as Alleles in the Central Dogma

A genetic variant acts as an allele by changing the DNA sequence, which then affects everything downstream. In dominant disorders, one mutant allele disrupts this molecular cascade enough to cause disease, even with a normal allele present. In Kabuki syndrome, a mutant *KMT2D* allele alters the DNA sequence, producing defective mRNA (with a premature stop codon or frameshifted sequence), which is translated into a truncated, nonfunctional protein. Without enough functional histone methyltransferase, chromatin regulation goes awry in developing cells and tissues, leading to the developmental defects characteristic of Kabuki syndrome. In ASD, a mutant *SCN2A* allele affects the sodium channel protein, altering how neurons fire during brain development. In CHD, mutant *NOTCH1* alleles produce defective signaling proteins that disrupt heart formation. In ReNU syndrome, mutant *RNU4-2* alleles create defective snRNA, shifting splicing in many genes and affecting brain development.

### Codon Changes in Coding Regions

When a variant occurs in an exon (protein-coding region), it changes the **codon**—the three-nucleotide unit that specifies an amino acid. These changes affect RNA and protein in specific ways:

**Nonsense Variants**: A codon for an amino acid (like CAG for glutamine) is changed to a stop codon (like TAG). This produces an mRNA with a premature termination signal, leading to a truncated protein. The result is usually **haploinsufficiency**: the cell makes half as much functional protein as it should. In Kabuki syndrome, nonsense variants in *KMT2D* create mRNAs that encode truncated methyltransferases. These shortened proteins lack the critical SET domain and can't methylate histones. One functioning allele can't produce enough enzyme to maintain normal gene expression during development, leading to facial, skeletal, cardiac, and neurological abnormalities.

**Missense Variants**: One codon is changed to another, swapping one amino acid for a different one (like GAA for glutamic acid to GCA for alanine). Depending on where this happens and which amino acids are involved, the effect can range from harmless to devastating. In CHD, *NOTCH1* missense variants often alter cysteines in EGF-like domains. These cysteines form disulfide bonds that stabilize the protein's structure. Adding or removing one leaves a cysteine without a partner, which can disturb the shape of the domain. One altered copy is enough to raise the risk of heart defects, even though cells still make normal protein from the other allele.

**Frameshift Variants**: Insertions or deletions that aren't multiples of three nucleotides shift the reading frame downstream of the mutation. This scrambles the amino acid sequence and usually introduces a premature stop codon shortly after. In ASD, *SCN2A* frameshift variants produce mRNAs encoding aberrant NaV1.2 proteins that are nonfunctional. This reduces the number of working sodium channels in developing neurons, decreasing excitability and contributing to neurodevelopmental abnormalities.

### Non-Coding Variants and Splicing Disruption

Not all variants affect codons. Non-coding variants in regulatory regions can also act as dominant alleles by disrupting RNA processing.

In neurodevelopmental disorders, variants in *RNU4-2* alter the DNA sequence of an snRNA gene. The transcribed snRNA is defective in a region that spliceosomes need to choose the right 5′ splice site. This causes widespread but mild changes in splicing, mostly shifts in the balance between existing isoforms. For example, the *RNU4-2* insertion n.64_65insT lies in the T-loop and probably disturbs the U4/U6 interaction critical for splicing. Even though the cell has normal U4 snRNA from the other allele, the mutant snRNA is enough to shift splicing in many genes, leading to ReNU syndrome. This looks like a dominant-negative effect at the RNA level.

---

## Dominant Alleles Shape Phenotypes

Across all four clinical stories, a single heterozygous variant drives dominant disease by redirecting the central-dogma cascade from DNA sequence to tissue phenotype (**Figure 10-11**).

![Four rows that follow a changed gene copy to its RNA, its protein or RNA machine, the cell and the organ](../assets/figures/ch10_fig11_cascade.png)

**Figure 10-11. From one changed copy to a disorder.** Blue is the intact copy with its products, and red marks the changed copy or the change. (a) *KMT2D* in Kabuki syndrome: a stop codon removes the working domain (green), and fewer histone tails are marked. (b) *SCN2A*, here with a loss of function: half of the channels carry no current (crosses), and the neuron fires less (red trace) than normal (gray trace). (c) *NOTCH1* in congenital heart disease: one domain has a changed shape. (d) *RNU4-2* in ReNU syndrome: the RNA with the extra base (star) enters the spliceosome, and more mRNAs get longer exons (yellow). The same schematic chromosome stands for all four genes. The organs are those that are mainly affected. Kabuki syndrome also affects the face and the skeleton.

In dominant disorders, a single mutant allele drives disease by disrupting the flow from DNA to phenotype (**Figure 10-11a–d**):

In Kabuki syndrome,

```
KMT2D nonsense variants → defective mRNA → truncated protein → 
	impaired chromatin regulation in developing cells → abnormal gene expression in tissues → 
		developmental defects (facial features, heart structure, brain development).
```

In *SCN2A*-related disorders,

```
missense or PTV variants → altered or absent NaV1.2 protein → 
	disrupted sodium channel function in neurons → 
		abnormal brain cell excitability → 
			ASD or seizures, depending on whether channels are under- or over-active.
```

In CHD,

```
NOTCH1 missense variants → altered signaling protein → 
	disrupted cardiac cell differentiation → abnormal heart tissue formation → 
		structural heart defects.
```

In ReNU syndrome,

```
RNU4-2 variants → defective snRNA → 
 impaired spliceosome function → mild splicing shifts in many genes → 
   brain development abnormalities → 
   	neurodevelopmental disorder
```

These four clinical examples demonstrate how heterozygous variants cause dominant disorders through distinct molecular routes (**Figure 10-11**): truncating *KMT2D* before its SET domain halves enzyme dosage (haploinsufficiency in Kabuki syndrome); opposing *SCN2A* variants either reduce NaV1.2 sodium currents (PTVs and pore-loop missense changes causing ASD) or hyperactivate the voltage sensor (gain-of-function causing infantile seizures); domain-specific variants across 60 genes in 11,555 congenital heart disease probands—including cysteine-altering *NOTCH1* EGF-like domain substitutions in tetralogy of Fallot, *KMT2D* PTVs, and *MYH6* missense alleles—disrupt cardiac development; and *de novo* variants in non-coding spliceosomal snRNA genes (*RNU4-2*, *RNU5B-1*, and *RNU5A-1*) perturb 5′ splice-site selection in many genes, requiring whole-genome sequencing for detection. In every case, one mutant copy is sufficient because it either starves the cell of required dosage, creates excessive activity, or interferes with a normal molecular machine. That raises an immediate genome-wide question: why are genes such as *KMT2D* and *SCN2A* acutely sensitive to losing one copy while thousands of other human genes tolerate truncating mutations without harm? Chapter 11 examines how population sequencing measures haploinsufficiency and mutational constraint across the entire human genome.

