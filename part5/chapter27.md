# Chapter 27. CRISPRa Therapy for *SCN2A* Haploinsufficiency

Imagine you're a neuron trying to fire an action potential, but you only have half the sodium channels you need. You can still work, but you're sluggish—your signals are weak, your timing is off, and the whole circuit struggles to function normally. That's what happens in *SCN2A* haploinsufficiency, where losing one functional copy of the gene leaves neurons unable to generate normal electrical activity.

For decades, the standard approach to this kind of genetic problem was either gene replacement therapy (add a new working copy) or gene editing (fix the broken copy). Yet gene replacement faces a major physical barrier: 117 of 227 haploinsufficient neurodevelopmental disorder (NDD) genes—including *SCN2A* at roughly 6 kb—exceed the ~4.7 kb packaging capacity of recombinant adeno-associated virus (rAAV) vectors. A landmark study published in *Nature* took a different approach: instead of fixing or replacing the mutant gene, Tamura and colleagues turned up expression of the remaining normal copy using **CRISPR activation (CRISPRa)** ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

The results were striking. Raise *Scn2a* expression about 1.5-fold with a compact 3.3 kb sadCas9-VP64 activator, and mouse neurons regain normal action potentials and synapses. Treated adolescent mice are protected against drug-evoked seizures without elevating seizure risk in wild-type controls, and human *SCN2A*⁺/⁻ neurons regain both repeated firing and axon initial segment (AIS) plasticity. It is a proof-of-concept that sometimes the best therapy is adjusting the volume of the intact endogenous allele rather than rewriting the genome.

---

## *SCN2A* and the Haploinsufficiency Problem

*SCN2A* encodes NaV1.2, a voltage-gated sodium channel that's critical for neuronal excitability. When an action potential starts, sodium channels open and let Na⁺ ions rush into the cell, depolarizing the membrane and propagating the electrical signal. NaV1.2 is especially important in early brain development and in certain types of excitatory neurons.

When you lose one working copy of *SCN2A*—through a nonsense mutation, a frameshift, or a splice-site variant—you're left with only 50% of the normal amount of NaV1.2 protein. This is called **haploinsufficiency**: one copy isn't enough to maintain normal neuronal firing (**Table 27-1**).

**Table 27-1. Comparison of diploid *SCN2A* expression and haploinsufficiency.**

| State | Allele 1 | Allele 2 | Total NaV1.2 Protein and Neuronal Effect |
|-------|----------|----------|------------------------------------------|
| **Normal** (two functional alleles) | *SCN2A* (50%) | *SCN2A* (50%) | 100% protein → normal neuronal firing |
| **Haploinsufficiency** (one functional allele) | *SCN2A* (50%) | Loss-of-function (0%) | 50% protein → hypoexcitability (developmental delay, autism spectrum disorder, intellectual disability, and paradoxical seizures) |

The consequences? Neurons become hypoexcitable. They fire less frequently, generate weaker action potentials, and struggle to participate in fast, coordinated network activity. Clinically, *SCN2A* haploinsufficiency often causes autism spectrum disorder and intellectual disability and, in a subset of children, epilepsy that is hard to treat.

But here's the key point: the remaining *SCN2A* allele is perfectly normal. It's just not producing enough protein to compensate for the missing copy. So the question becomes: *Can we make the good copy work harder?*

---

## Not All *SCN2A* Variants Are the Same

Before we dive into CRISPRa, it's worth clarifying that *SCN2A* variants come in different flavors, and they cause very different electrophysiological and clinical problems (**Table 27-2**).

**Table 27-2. Functional classes of *SCN2A* variants and their opposing electrophysiological and clinical effects.**

| Variant Class | Mechanism | Channel Activity | Neuronal Effect | Clinical Phenotype | Examples |
|---------------|-----------|------------------|-----------------|-------------------|----------|
| **Loss-of-function (LoF)** | Premature stop, frameshift, splice defect, destabilizing missense | Reduced or absent | **Hypoexcitability** (neurons can't fire properly) | Developmental delay, ASD, paradoxical seizures | Nonsense, frameshift indels, critical splice sites |
| **Gain-of-function (GoF)** | Increased activation, impaired inactivation | Excessive or prolonged | **Hyperexcitability** (neurons fire too much) | Infantile-onset seizures, epileptic encephalopathy | Missense in voltage sensor or inactivation gate |
| **Partial LoF** | Reduced conductance, altered gating | Intermediate | **Mild hypoexcitability** | Variable—depends on remaining function | Some missense variants |

**Loss-of-function (LoF) variants** reduce or eliminate channel activity. These include:
- Nonsense mutations that introduce a premature stop codon
- Frameshift indels that disrupt the reading frame
- Splice-site mutations that skip essential exons
- Some missense variants that destabilize the protein or block its ability to conduct sodium

LoF variants cause **hypoexcitability**—neurons can't fire properly, leading to developmental delays and sometimes paradoxical seizures (one likely reason is that NaV1.2 also helps activate the potassium channels that end each action potential).

**Gain-of-function (GoF) variants**, on the other hand, make channels open too easily or stay open too long. These cause **hyperexcitability**—neurons fire too much, leading to seizures that begin in infancy ([Ben-Shalom et al. 2017, Biological Psychiatry](https://doi.org/10.1016/j.biopsych.2017.01.009)).

The 2025 study focused on *SCN2A* haploinsufficiency caused by LoF variants. Electrophysiology experiments showed that mouse neurons with only one functional *Scn2a* allele produce action potentials that rise more slowly, as expected when fewer sodium channels open. Their excitatory synapses are also weaker (**Figure 27-1**).

![Prefrontal cortex CRISPRa delivery rescues action potentials, synapses, and dendritic spines in Scn2a haploinsufficient mice](../assets/figures/Tamura2022-bioRxiv-Fig2.jpg)

**Figure 27-1. CRISPRa in the prefrontal cortex rescues *Scn2a* haploinsufficient neurons.** (A, B) Method overview: dCas9 fused to the activator VP64 and a guide RNA targeting the *Scn2a* promoter are packaged into two adeno-associated viruses (AAVs) and injected into the medial prefrontal cortex of mice at postnatal day 30–40 (P30–40). (C) *Scn2a* mRNA in the injected hemisphere of haploinsufficient mice (*Scn2a*⁺/⁻, purple) rises to about 1.5 times the level in the uninjected hemisphere, while an empty vector (pink) has no effect. (D) Action potential rise velocity (peak dV/dt), which depends on the number of sodium channels, is slower in untreated *Scn2a*⁺/⁻ neurons (cyan) than in wild-type neurons (black) and returns to the wild-type level after CRISPRa (purple). (E–G) Treatment also restores the strength of excitatory synapses (AMPA:NMDA ratio) (E), calcium signals in distant dendrites (F), and the shape and number of dendritic spines (G). Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

---

## What Is CRISPRa, and How Does It Work?

CRISPRa stands for **CRISPR activation**. To understand it, let's start with regular CRISPR–Cas9.

In standard genome editing, Cas9 is a molecular scissor. You give it a guide RNA that tells it where to cut, and Cas9 makes a double-strand break in the DNA. The cell tries to repair the break, and you can use that repair process to introduce or correct mutations.

But Cas9 doesn't *have* to cut. If you mutate the catalytic residues in Cas9, you get **dCas9** (dead Cas9)—a protein that can still bind to DNA at the guide RNA's target site, but it can't cut. By itself, dCas9 is useless. But if you fuse it to other proteins, it becomes a programmable platform for manipulating gene activity without editing the DNA sequence (**Figure 27-2**).

![Mechanistic comparison of standard CRISPR-Cas9 double-strand break editing, CRISPRa dCas9-VP64 activation, and CRISPRi dCas9-KRAB repression](../assets/figures/ch27_fig02_crispr_systems_comparison.png)

**Figure 27-2. Mechanistic comparison of standard CRISPR–Cas9, CRISPRa, and CRISPRi.** (a) Standard CRISPR–Cas9 (coral) uses catalytically active Cas9 guided by a guide RNA (gRNA) to cut both DNA strands (double-strand break, DSB); cellular DNA repair introduces mutations, creating a permanent DNA sequence change. (b) CRISPR activation (CRISPRa, teal) fuses catalytically dead Cas9 (dCas9) to a transcriptional activator such as VP64 at the promoter, recruiting transcription factors (TFs) and RNA polymerase II (Pol II) to increase mRNA and protein output without altering the DNA sequence. (c) CRISPR interference (CRISPRi, navy) fuses dCas9 to a repressor such as KRAB at the promoter, creating a steric roadblock that blocks Pol II access and decreases transcription reversibly while leaving DNA unchanged.

**CRISPRa** uses dCas9 fused to transcriptional activator domains—compact, modest activators such as **VP64**, p65, or stronger multipart fusions such as **VPR** (a combination of VP64, p65, and Rta). When you guide this complex to a gene's promoter, it recruits the transcriptional machinery and boosts RNA polymerase activity. The result? More mRNA gets made from that gene, and protein levels go up.

Think of it as a volume knob. The DNA sequence doesn't change, but the gene's output increases. You're essentially amplifying the signal from the normal allele.

The knob, however, turns both alleles at once. A guide RNA recognizes the promoter sequence, and a nonsense or frameshift variant further down the gene leaves that sequence unchanged. The animation below follows both alleles in one neuron. Transcription rises on both, but transcripts with a premature stop are mostly broken down before they can yield a full-length channel, so all of the added NaV1.2 comes from the working allele. This is also why the variant must be a true loss-of-function: if the mutant allele made a harmful protein, CRISPRa would make more of that too ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

<iframe src="../assets/animations/crispra-both-alleles.html" title="CRISPRa turns up both SCN2A alleles, but only the working allele adds NaV1.2 channels" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![CRISPRa turns up both SCN2A alleles, but only the working allele adds NaV1.2 channels](../assets/animations/crispra-both-alleles.png)

</iframe>

**CRISPR interference (CRISPRi)** does the opposite. It uses dCas9 fused to repressor proteins (like KRAB) to block transcription. The dCas9 complex sits on the promoter like a roadblock, preventing RNA polymerase from accessing the gene. Expression goes down.

Both CRISPRa and CRISPRi are **epigenetic tools**. They don't rewrite the genetic code—they just tune how much it's read.

---

## Rescuing *SCN2A* Haploinsufficiency with CRISPRa

Here's what the 2025 study demonstrated ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

The study used mice with one wild-type *Scn2a* allele and one nonfunctional allele. Their cortical pyramidal neurons had slower action potentials and weaker excitatory synapses, and the mice were more sensitive to 4-aminopyridine (4-AP), a drug that triggers seizures. The mice don't copy every feature of the human disorder. In particular, it has been hard to find robust behavioral changes in them.

The five-step experimental design spanned mouse brain, circuit, and human stem cell-derived neuron tests (**Figures 27-1, 27-3**, and 27-4):

1. **Study haploinsufficient mice**: Establish baseline electrophysiology and EEG in *Scn2a*⁺/⁻ mice (slower action potentials, weaker synapses, and increased seizure activity after 4-AP).
2. **Design the CRISPRa system**: Pair a compact 3.3 kb sadCas9-VP64 activator with a guide RNA targeting the *Scn2a* promoter in two recombinant adeno-associated viruses (rAAVs).
3. **Administer therapy**: Inject intracranially into the prefrontal cortex or systemically via the blood-brain-barrier-crossing AAV capsid PHP.eB (tail vein or retro-orbital) in adolescent mice (~P30, spanning P30–P40), then wait at least 4 weeks for expression.
4. **Measure outcomes**: Quantify *Scn2a* mRNA and chromatin-domain specificity (molecular), action potential shape and dendritic calcium signals (cellular), AMPA:NMDA ratio (synaptic), and EEG after 4-AP (circuit).
5. **Test in human cells**: Validate repeated action potential firing and axon initial segment (AIS) plasticity in neurons differentiated from human embryonic stem cells carrying one working *SCN2A* allele.

A guide RNA targeting the promoter region of *Scn2a* was designed and packaged alongside the compact 3.3 kb sadCas9-VP64 fusion into two separate rAAVs. VP64 is a modest activator, chosen to avoid making too much NaV1.2, and transcriptional profiling confirmed that upregulation remained highly specific to *Scn2a* within its topologically associating domain (TAD).

The rAAVs were delivered to adolescent (~P30) *Scn2a*⁺/⁻ mice, either intracranially into the prefrontal cortex or systemically via PHP.eB. At least four weeks later, the molecular, cellular, and circuit effects were measured.

### Results in Mouse Neurons

Molecular and electrophysiological recordings confirmed substantial rescue across cellular and synaptic endpoints in treated *Scn2a*⁺/⁻ neurons (**Table 27-3**).

**Table 27-3. Molecular, electrophysiological, and synaptic recovery in *Scn2a*⁺/⁻ mouse cortical neurons after CRISPRa.**

| Measurement | Haploinsufficient (untreated) | After CRISPRa | Recovery |
|-------------|------------------------------|---------------|----------|
| *Scn2a* mRNA level | ~50% of WT | ~1.5-fold higher (about 75% of WT) | Partly restored |
| **Action potential rise (peak dV/dt)** | Slower than WT | WT level | ✓ Rescued |
| **Excitatory synapse strength (AMPA:NMDA ratio)** | Lower than WT | WT level | ✓ Rescued |
| **Calcium signals in distant dendrites** | Mostly absent | Restored | ✓ Rescued |

- *Scn2a* mRNA increased about 1.5-fold compared with the untreated hemisphere of the same brain. Starting from half the normal amount, that gives about three-quarters
- The speed at which the action potential rises, which reflects how many sodium channels are in the membrane, returned to the wild-type level. The study used this measure and did not report sodium current directly
- Excitatory synapses regained normal strength
- Injection into the bloodstream rescued the action potential and the synapses as well as injection into the brain did (**Figure 27-3**)

![Systemic AAV CRISPRa delivery across mouse brain rescues Scn2a haploinsufficient neurons without overshooting in wild-type neurons](../assets/figures/Tamura2022-bioRxiv-Fig3.jpg)

**Figure 27-3. Systemic CRISPRa rescues neurons without overshooting.** (A, B) Two AAVs injected into the tail vein at P30 spread through the whole brain (mCherry, red). (C) Peak dV/dt of the action potential is low in untreated *Scn2a*⁺/⁻ neurons (cyan) and returns to the wild-type level after CRISPRa (purple). (D) The AMPA:NMDA ratio is similar in treated *Scn2a*⁺/⁻ and treated wild-type neurons. (E, F) Testing excess *Scn2a* dosage: a computer model predicts that peak dV/dt keeps rising as NaV1.2 increases to 200% of normal (E), whereas in real wild-type neurons, CRISPRa raises *Scn2a* mRNA to about 175% while peak dV/dt stays at the normal level (F), suggesting that the cell limits how much NaV1.2 functions in the membrane. (G–J) EEG recordings and the response to a seizure-inducing drug, pentylenetetrazol (PTZ), look similar across the four groups; the 2025 paper used 4-AP instead, as described below. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

### Results at the Circuit Level

Systemic PHP.eB delivery also protected intact neural circuits from 4-AP-evoked seizures without triggering excess seizure burden in wild-type controls (**Table 27-4**).

**Table 27-4. Circuit-level seizure protection and wild-type safety outcomes after systemic CRISPRa in *Scn2a*⁺/⁻ mice.**

| Measurement | Haploinsufficient (untreated) | After CRISPRa | Outcome |
|-------------|------------------------------|---------------|---------|
| **Seizure activity after 4-AP** | More ictal spikes than WT | Same as untreated WT | ✓ Protected |
| **Seizure activity after 4-AP in WT mice** | Not applicable | Same as untreated WT | ✓ No added risk seen |
| **Social and other behaviors** | No robust change in these mice | Not evaluated | Open question |

- 4-AP blocks potassium channels and triggers ictal spikes, which are seizure-like bursts in the EEG. *Scn2a*⁺/⁻ mice had more of them than wild-type mice
- Mice treated with CRISPRa at P30 and given 4-AP 42–65 days later had ictal spikes at the same low level as untreated wild-type mice
- Wild-type mice given CRISPRa did not experience additional 4-AP-evoked seizures, pointing to an apparent membrane ceiling on functional NaV1.2 channels that buffers modest mRNA overexpression
- All of these effects were seen even though treatment started in adolescence

### Results in Human Cells

The study also tested CRISPRa in human neurons differentiated from embryonic stem cells with only one working *SCN2A* allele. Without treatment, these neurons fired few action potentials, each action potential rose slowly, and axon initial segment (AIS) plasticity was impaired. After transduction with the CRISPRa system, *SCN2A* mRNA increased, the neurons fired as many action potentials as normal cells, and AIS plasticity was reversed toward wild-type behavior ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w); **Figure 27-4**).

![CRISPRa restores repeated action potential firing in human embryonic stem cell-derived SCN2A haploinsufficient neurons](../assets/figures/Tamura2022-bioRxiv-Fig4.jpg)

**Figure 27-4. CRISPRa restores repeated firing in human *SCN2A* haploinsufficient neurons.** (A) Experimental design: neurons grown from human embryonic stem cells (hESCs) receive the two CRISPRa vectors on day 30 in culture and are recorded on day 65. (B) Neurons (MAP2, magenta) and supporting glial cells (GFAP, green) in the culture. (C) Equal current steps (50 to 200 pA) injected into three neurons show that *SCN2A*⁺/⁺ neurons (black) fire repeatedly as current increases, untreated *SCN2A*⁺/⁻ neurons (cyan) fire only once, and CRISPRa-treated *SCN2A*⁺/⁻ neurons (purple) fire repeatedly again. (D) Action potential counts in treated neurons do not differ from *SCN2A*⁺/⁺ neurons, and both fire more than untreated *SCN2A*⁺/⁻ neurons. (E) CRISPRa also raises peak dV/dt, though it stays below the *SCN2A*⁺/⁺ level. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

This is important because it shows the approach isn't mouse-specific—it works in human cells too.

Why would a 1.5-fold increase be enough? The animation below injects the same current into three model neurons that differ only in the number of sodium channels. With half the channels, too little Na⁺ enters to start a second spike. With three-quarters, which is what a 1.5-fold increase from half gives, spikes repeat again. The traces are simulated, but the study recorded the same pattern in human stem cell-derived neurons.

<iframe src="../assets/animations/scn2a-dose-and-firing.html" title="The same current injected into neurons with all, half, and three-quarters of their sodium channels" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![The same current injected into neurons with all, half, and three-quarters of their sodium channels](../assets/animations/scn2a-dose-and-firing.png)

</iframe>

---

## Why This Matters: Dosage Restoration Therapy

This study demonstrates a new therapeutic concept: **dosage restoration therapy**. Instead of adding a new gene or fixing the mutant allele, you upregulate the endogenous normal allele to compensate for the loss.

Boosting the intact endogenous allele offers six mechanistic and clinical advantages over conventional replacement or DNA-cutting strategies (**Table 27-5**).

**Table 27-5. Mechanistic and clinical advantages of CRISPRa dosage restoration therapy.**

| Advantage | Explanation | Clinical Benefit |
|-----------|-------------|------------------|
| **No DNA cutting** | CRISPRa doesn't introduce double-strand breaks | Lower risk of off-target mutations or chromosomal rearrangements |
| **Endogenous regulation** | Normal allele remains under native promoter/enhancers | Expression can be modulated by developmental and physiological cues |
| **Tunable and reversible** | Effect lasts only while dCas9 is expressed, but AAV expression can last more than a year in mice | DNA sequence is unchanged, so the effect is reversible in principle |
| **Works across LoF mutations** | Works for any variant that fully inactivates one allele, as long as the other is intact | Single approach for diverse mutation types (nonsense, frameshift, splice) |
| **Preserves native protein** | The added channels come from the patient's own gene | The channel itself is not foreign to the immune system, although dCas9 is |
| **Late intervention possible** | Works even when treatment starts in adolescence | Therapeutic window extends beyond early development |

**1. No DNA cutting**  
CRISPRa doesn't introduce double-strand breaks, so there's less risk of off-target mutations or chromosomal rearrangements. You're not permanently altering the genome—you're just changing how much it's used.

**2. Endogenous regulation**  
The normal *SCN2A* allele remains under its native promoter and enhancers. It's still regulated by the cell's normal signaling pathways, so expression can be modulated in response to developmental or physiological cues. This is much cleaner than inserting a transgene with a strong constitutive promoter, which might overexpress the protein at the wrong time or in the wrong cells.

**3. Tunable and reversible**  
CRISPRa works only while dCas9 and the guide RNA are present. If the cell stops making them, gene expression drifts back toward baseline. In principle, you could adjust the dose or turn the system off if there are side effects. With AAV delivery this is not simple yet: in the mice, the vectors were still being expressed 16 months after injection. Still, the DNA sequence is unchanged, while a gene edit is permanent.

**4. Applicable to many haploinsufficiency disorders**  
*SCN2A* is just one example. There are hundreds of genes where losing one copy causes disease—*SHANK3*, *CHD8*, *MECP2*, *FOXP1*, and many others. CRISPRa could, in principle, be applied to any of them, as long as boosting the normal allele is sufficient to restore function and the other allele makes no harmful product.

**5. Late intervention is possible**  
Remarkably, the study showed that CRISPRa treatment works even when started in adolescent mice—long after early brain development. This suggests a therapeutic window that extends beyond the critical early developmental period, offering hope for patients who weren't diagnosed until later.

---

## How Does This Compare to Other Approaches?

Let's put CRISPRa in context by comparing it with alternative strategies for treating *SCN2A* haploinsufficiency (**Table 27-6**).

**Table 27-6. Comparison of therapeutic strategies for *SCN2A* haploinsufficiency and related channelopathies.**

| Strategy | Mechanism | Advantages | Disadvantages | Best For |
|----------|-----------|------------|---------------|----------|
| **Gene replacement therapy** | AAV delivers functional *SCN2A* transgene | Well-established method, no need for precise targeting | Loss of endogenous regulation, rAAV size limits (~4.7 kb; 117 of 227 haploinsufficient NDD genes—including *SCN2A* at ~6 kb—exceed capacity), potential overexpression | Diseases with small genes |
| **Base editing** | Direct correction of point mutation | Fixes root cause, restores mutant allele to WT | Requires delivery to all cells, off-target editing risk, works only for specific mutation types | Single-nucleotide mutations |
| **Prime editing** | Corrects small indels or point mutations | More flexible than base editing | Large editor size, delivery challenges, efficiency varies | Small insertions/deletions |
| **Small molecule drugs** | Pharmacological modulation of channel activity | Non-invasive, reversible, can cross BBB | Non-specific (affects all sodium channels), dosing challenges, limited efficacy | Gain-of-function variants (e.g., NBI-921352 for *SCN8A*) |
| **CRISPRa** | Boost expression of normal allele | No DNA cutting, preserves regulation, tunable, works for any complete LoF variant, works in adolescence | Requires viral delivery, large payload (activator and guide RNA in two AAVs), potential off-target activation, possible immune response to dCas9, long-term safety unknown | Haploinsufficiency with intact second allele |

### Gene Replacement Therapy

This is the classic approach: use a virus (like AAV) to deliver a functional copy of *SCN2A* into cells. The new gene integrates randomly or remains as an episome, and produces NaV1.2 protein.

**Pros**: Well-established method, doesn't require targeting a specific genomic locus  
**Cons**: The transgene isn't under endogenous regulation, so you risk overexpression or expression in the wrong cell types. AAV has packaging size limits (~4.7 kb), and *SCN2A* is about 6 kb, so you'd need to split the channel across two AAVs.

### Base Editing or Prime Editing

If the mutation is a point mutation or small indel, you could use base editors or prime editors to directly correct it.

**Pros**: Fixes the root cause, restoring the mutant allele to wild-type  
**Cons**: Requires delivery of the editor plus guide RNA to every affected cell. Off-target editing is a concern. Works only if the mutation is correctable (not all LoF variants are single-base changes).

### Small Molecule Drugs

Some sodium channelopathies can be treated with drugs that modulate channel activity.

**Pros**: Non-invasive, reversible, can cross the blood-brain barrier  
**Cons**: Drugs typically act on all sodium channels, not just NaV1.2, leading to off-target effects. Hard to achieve precise dosage.

### CRISPRa

**Pros**: Boosts the normal allele without cutting DNA, preserves endogenous regulation, tunable, works for any variant that fully inactivates one allele (as long as the other is intact), effective even with late intervention  
**Cons**: Requires viral delivery, dCas9 is large (~4 kb for the standard version) so packaging can be challenging (the study used a smaller dCas9, 3.3 kb with VP64, and a second AAV for the guide RNA), potential for off-target activation if guides aren't specific, long-term safety needs evaluation

Each approach has trade-offs. CRISPRa shines when you have a haploinsufficiency disorder with an intact second allele and you want to avoid permanent genome edits (**Figure 27-5**).

![CRISPRa dosage restoration cascade for SCN2A haploinsufficiency and therapeutic trade-offs](../assets/figures/ch27_fig05_crispra_dosage_therapy.png)

**Figure 27-5. CRISPRa dosage restoration for *SCN2A* haploinsufficiency and stated trade-offs across therapeutic approaches.** (a) Left: four-step summary of CRISPRa therapy in adolescent (P30–P40) *Scn2a*⁺/⁻ mice (Tamura et al. 2022/2025): packaging a compact dCas9-VP64 activator (~3.3 kb) and *Scn2a* promoter guide RNA into two AAVs (delivered to prefrontal cortex or systemically) boosts expression from the intact allele without cutting DNA. Top right: *Scn2a* mRNA rises ~1.5-fold from ~50% of wild-type (untreated, gray) to ~75% of wild-type (CRISPRa, teal) relative to the 100% WT dashed line (book-wide gray/teal palette used here rather than the cyan/purple colors of the adjacent reproduced Tamura figures). Bottom right: four endpoints rescued to wild-type levels—action potential rise (peak dV/dt) and dendritic calcium signals, excitatory synapse strength (AMPA:NMDA ratio), 4-AP EEG ictal spikes (without increasing seizure activity in treated WT mice), and repeated firing in human hESC-derived *SCN2A*⁺/⁻ neurons. (b) Left: chapter-stated advantages of CRISPRa (DNA sequence unchanged, preserved native promoter and enhancer regulation, applicable across complete LoF variants when one allele is intact) alongside a proportional payload-size comparison (compact dCas9-VP64 ~3.3 kb, standard dCas9 ~4 kb, AAV capacity ~4.7 kb, *SCN2A* ~6 kb). Right: primary limitations noted in the chapter for gene replacement (split AAV needed), base editing, prime editing, and small molecules.

---

## What Does "Rescue" Mean?

You'll often see the term "**rescue**" in genetics papers. It's worth clarifying what it means.

In molecular biology, a rescue experiment tests whether restoring a missing function can reverse a mutant phenotype. If you knock out a gene and observe a defect, then you add back the normal gene or boost the remaining normal allele and the defect disappears—that's a rescue, providing causal evidence that the gene is responsible for the phenotype (**Figure 27-6a**).

In the study by Tamura and colleagues, "rescue" means:

- Mouse neurons whose action potentials rose slowly (because of *Scn2a* haploinsufficiency) now have normal action potentials (after CRISPRa upregulates *Scn2a*)
- Human neurons that fired few action potentials now fire repeatedly
- Mice that had more seizure activity after 4-AP now respond like wild-type mice
- Synaptic deficits were corrected
- The phenotype was reversed by restoring gene dosage

So "rescue" isn't just a metaphor—it's experimental proof that boosting *SCN2A* expression is sufficient to fix the problem.

---

## Looking Ahead: *Cis*-Regulatory Gene Therapy

The study by Tamura and colleagues is part of a broader movement toward **_cis_-regulatory therapy**—treatments that modulate the activity of a patient's own genes by targeting regulatory DNA sequences rather than inserting a new copy of the gene ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w); **Figure 27-6b**).

![Causal logic of rescue experiments and the cis-regulatory gene therapy landscape](../assets/figures/ch27_fig06_rescue_and_cis_therapy.png)

**Figure 27-6. Causal logic of rescue experiments and the *cis*-regulatory gene therapy landscape.** (a) General three-step rescue framework contrasting causal rescue (heavy solid outline: phenotype reverses after restoring function) against non-rescue (dashed outline: phenotype persists), aligned with the *Scn2a*⁺/⁻ mouse study in which CRISPRa upregulation of the intact allele returned action potential rise velocity, excitatory synapse strength, and 4-aminopyridine (4-AP) seizure susceptibility to wild-type (WT) levels. (b) *Cis*-regulatory gene therapy spectrum modulating endogenous gene expression without adding a new gene copy: CRISPRa (teal) elevates underexpressed genes (including *SCN2A*, *SCN1A* in Dravet syndrome, *MECP2* in Rett syndrome, *SIM1* in obesity, and silenced tumor suppressors), CRISPRi (navy, matching Figure 27-2(c)) suppresses excess or toxic expression (such as *HTT* repeats in Huntington's disease, toxic gain-of-function alleles, and oncogenes), and epigenetic editors (amber) correct aberrant DNA methylation, histone marks, or chromatin states.

Other examples include:

- Using CRISPRa to boost *SCN1A* expression in Dravet syndrome ([Colasante et al. 2020, Molecular Therapy](https://doi.org/10.1016/j.ymthe.2019.08.018))
- Using CRISPRa to boost *SIM1* in obesity caused by haploinsufficiency ([Matharu et al. 2019, Science](https://doi.org/10.1126/science.aau0629))
- Using CRISPRi to silence toxic repeat expansions in Huntington's disease
- Using epigenetic editors to reactivate silenced tumor suppressor genes in cancer

Scaling *cis*-regulation therapy from single proof-of-concept promoters to hundreds of neurodevelopmental disorders also requires knowing which cell-type-specific enhancers control each dosage-sensitive gene. To map those targets systematically, McDiarmid and colleagues cataloged 5,425 distal candidate neuronal enhancers across 337 haploinsufficient NDD genes, tested 44,312 lentiMPRA tiles (identifying 2,422 active candidate *cis*-regulatory elements) alongside 15,643 CRISPRa guide RNAs in human neurons, and discovered 509 activating guide RNAs spanning 200 NDD genes—including an endogenous *SCN2A* enhancer active in human cerebral organoids ([McDiarmid et al. 2025, bioRxiv](https://doi.org/10.1101/2025.11.04.686611)). Targeting tissue-restricted enhancers rather than ubiquitous promoters opens a route to tuning gene dosage exclusively in the vulnerable cell types that need it.

The unifying principle across these strategies is restoring expression balance without cutting DNA: turning an intact allele up with CRISPRa in haploinsufficiency, turning a toxic allele down with CRISPRi, and preserving native regulatory architecture even when treatment begins in adolescence. To design and target those promoters and enhancers across the genome with precision, however, we first need a deeper understanding of how cells read the same DNA differently through promoters, enhancers, and 3D chromatin domains—the subject of Chapter 28 (**Figure 27-7**).

![SCN2A sodium channel states, adolescent mouse dual-rAAV CRISPRa circuit rescue, and human neuron and organoid enhancer targeting](../assets/figures/ch27_fig07_scn2a_channel_to_circuit_rescue.png)

**Figure 27-7. Multiscale overview from *SCN2A* sodium-channel states to adolescent mouse dual-rAAV CRISPRa rescue and human organoid enhancer targeting.** (a) Opposing functional states of the neuronal NaV1.2 sodium channel (*SCN2A*) in the plasma membrane: wild-type *SCN2A*⁺/⁺ neurons (navy; 100% channel density and normal action-potential firing), loss-of-function (LoF) *SCN2A*⁺/⁻ haploinsufficiency (grey baseline with teal CRISPRa target marker; 50% channel density leading to hypoexcitability, autism spectrum disorder, intellectual disability, and paradoxical seizures), and gain-of-function (GoF) missense variants (coral; prolonged Na⁺ influx driving hyperexcitability and infantile-onset epilepsy, not targeted by the LoF CRISPRa approach). (b) *In vivo* dual-rAAV CRISPRa rescue in adolescent (~P30, P30–P40) *Scn2a*⁺/⁻ mice (Tamura et al. 2022 bioRxiv / 2025 *Nature*): two icosahedral rAAV capsids delivering compact 3.3 kb sadCas9-VP64 (teal) and a promoter-targeting guide RNA (light teal) via prefrontal cortex (PFC) or systemic PHP.eB injection elevate *Scn2a* mRNA ~1.5-fold within the native TAD (from ~50% to ~75% of wild-type levels), restoring cortical pyramidal-neuron action-potential peak dV/dt, dendritic calcium transients, dendritic spine morphology, excitatory synaptic strength (AMPA:NMDA ratio), and protection against 4-aminopyridine (4-AP) EEG ictal spikes (2025 *Nature*). In wild-type mice, elevating mRNA to ~175% leaves peak dV/dt at normal levels owing to a membrane NaV1.2 ceiling (Tamura et al. 2022, Figure 27-3F) without increasing 4-AP seizure risk (2025 *Nature*). Social and other behaviors showed no robust baseline deficit in *Scn2a*⁺/⁻ mice and were not evaluated after CRISPRa treatment (Table 27-4). (c) Human translational horizon: in human embryonic stem cell (hESC)-derived *SCN2A*⁺/⁻ neurons (left; transduced at day 30, recorded at day 65; Tamura et al. 2025), CRISPRa restores repeated action-potential firing and axon initial segment (AIS) plasticity; in parallel, large-scale human-neuron enhancer screening (right; McDiarmid et al. 2025: 5,425 candidate neuronal enhancers across 337 neurodevelopmental-disorder genes, 44,312 lentiMPRA tiles, and 15,643 CRISPRa guide RNAs yielding 509 activating guide RNAs across 200 genes) identified an endogenous *SCN2A* enhancer (amber) active in human cerebral organoids, opening a route toward tissue-restricted dosage tuning via dCas9-mediated activation.

