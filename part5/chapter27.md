# Chapter 27. CRISPRa Therapy for *SCN2A* Haploinsufficiency

Imagine you're a neuron trying to fire an action potential, but you only have half the sodium channels you need. You can still work, but you're sluggish—your signals are weak, your timing is off, and the whole circuit struggles to function normally. That's what happens in *SCN2A* haploinsufficiency, where losing one functional copy of the gene leaves neurons unable to generate normal electrical activity.

For decades, the standard approach to this kind of genetic problem was either gene replacement therapy (add a new working copy) or gene editing (fix the broken copy). But a 2025 study took a different approach: instead of fixing or replacing the mutant gene, the study simply turned up the expression of the remaining normal copy using **CRISPR activation (CRISPRa)** ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

The results were striking. Raise *Scn2a* expression about 1.5-fold, and mouse neurons regain normal action potentials and synapses. Treated mice show less seizure activity when given a seizure-inducing drug, and human neurons grown in a dish fire repeatedly again. It's a proof-of-concept that sometimes the best therapy isn't to rewrite the genome—it's just to adjust the volume.

---

## *SCN2A* and the Haploinsufficiency Problem

*SCN2A* encodes NaV1.2, a voltage-gated sodium channel that's critical for neuronal excitability. When an action potential starts, sodium channels open and let Na⁺ ions rush into the cell, depolarizing the membrane and propagating the electrical signal. NaV1.2 is especially important in early brain development and in certain types of excitatory neurons.

When you lose one working copy of *SCN2A*—through a nonsense mutation, a frameshift, or a splice-site variant—you're left with only 50% of the normal amount of NaV1.2 protein. This is called **haploinsufficiency**: one copy isn't enough to maintain normal function.

```
Normal vs. Haploinsufficient State
==================================

Normal (two functional alleles):
Allele 1: SCN2A → 50% NaV1.2 protein
Allele 2: SCN2A → 50% NaV1.2 protein
Total:           100% protein → Normal neuronal firing

Haploinsufficiency (one functional allele):
Allele 1: SCN2A → 50% NaV1.2 protein  
Allele 2: Loss-of-function → 0% protein
Total:           50% protein → Hypoexcitability

Clinical consequences:
• Developmental delay
• Epilepsy (paradoxical seizures)
• Autism spectrum disorder
• Intellectual disability
```

The consequences? Neurons become hypoexcitable. They fire less frequently, generate weaker action potentials, and struggle to participate in fast, coordinated network activity. Clinically, *SCN2A* haploinsufficiency often causes autism spectrum disorder and intellectual disability and, in a subset of children, epilepsy that is hard to treat.

But here's the key point: the remaining *SCN2A* allele is perfectly normal. It's just not producing enough protein to compensate for the missing copy. So the question becomes: *Can we make the good copy work harder?*

---

## Not All *SCN2A* Variants Are the Same

Before we dive into CRISPRa, it's worth clarifying that *SCN2A* variants come in different flavors, and they cause very different problems.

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

The 2025 study focused on *SCN2A* haploinsufficiency caused by LoF variants. Electrophysiology experiments showed that mouse neurons with only one functional *Scn2a* allele produce action potentials that rise more slowly, as expected when fewer sodium channels open. Their excitatory synapses are also weaker (Figure 27-1).

![Prefrontal cortex CRISPRa delivery rescues action potentials, synapses, and dendritic spines in Scn2a haploinsufficient mice](../assets/figures/Tamura2022-bioRxiv-Fig2.jpg)

**Figure 27-1. CRISPRa in the prefrontal cortex rescues *Scn2a* haploinsufficient neurons.** (A, B) Method overview: dCas9 fused to the activator VP64 and a guide RNA targeting the *Scn2a* promoter are packaged into two adeno-associated viruses (AAVs) and injected into the medial prefrontal cortex of mice at postnatal day 30–40 (P30–40). (C) *Scn2a* mRNA in the injected hemisphere of haploinsufficient mice (*Scn2a*⁺/⁻, purple) rises to about 1.5 times the level in the uninjected hemisphere, while an empty vector (pink) has no effect. (D) Action potential rise velocity (peak dV/dt), which depends on the number of sodium channels, is slower in untreated *Scn2a*⁺/⁻ neurons (cyan) than in wild-type neurons (black) and returns to the wild-type level after CRISPRa (purple). (E–G) Treatment also restores the strength of excitatory synapses (AMPA:NMDA ratio) (E), calcium signals in distant dendrites (F), and the shape and number of dendritic spines (G). Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

---

## What Is CRISPRa, and How Does It Work?

CRISPRa stands for **CRISPR activation**. To understand it, let's start with regular CRISPR–Cas9.

In standard genome editing, Cas9 is a molecular scissor. You give it a guide RNA that tells it where to cut, and Cas9 makes a double-strand break in the DNA. The cell tries to repair the break, and you can use that repair process to introduce or correct mutations.

But Cas9 doesn't *have* to cut. If you mutate the catalytic residues in Cas9, you get **dCas9** (dead Cas9)—a protein that can still bind to DNA at the guide RNA's target site, but it can't cut. By itself, dCas9 is useless. But if you fuse it to other proteins, it becomes a programmable platform for manipulating gene activity without editing the DNA sequence.

```
CRISPR Systems Comparison
==========================

Standard CRISPR-Cas9 (Genome Editing)
┌─────────────────────────────────────┐
│  Guide RNA → Cas9 → DNA target      │
│            ↓                        │
│  Double-strand break (DSB)          │
│            ↓                        │
│  DNA repair machinery               │
│            ↓                        │
│  Mutation introduced                │
│                                     │
│  Result: Permanent DNA sequence     │
│          change                     │
└─────────────────────────────────────┘

CRISPRa (Transcriptional Activation)
┌─────────────────────────────────────┐
│  Guide RNA → dCas9-VP64 → Promoter  │
│            ↓                        │
│  Recruit transcription factors      │
│            ↓                        │
│  RNA polymerase activation          │
│            ↓                        │
│  Increased transcription            │
│                                     │
│  Result: More mRNA/protein          │
│          (DNA unchanged)            │
└─────────────────────────────────────┘

CRISPRi (Transcriptional Repression)
┌─────────────────────────────────────┐
│  Guide RNA → dCas9-KRAB → Promoter  │
│            ↓                        │
│  Block RNA polymerase access        │
│            ↓                        │
│  Transcription blocked              │
│            ↓                        │
│  Decreased transcription            │
│                                     │
│  Result: Less mRNA/protein          │
│          (DNA unchanged)            │
└─────────────────────────────────────┘

Key difference: 
• CRISPR-Cas9 = Permanent genetic change
• CRISPRa/i = Reversible expression change
```

**CRISPRa** uses dCas9 fused to transcriptional activators—proteins like VP64, p65, or VPR (a combination of VP64, p65, and Rta). When you guide this complex to a gene's promoter, it recruits the transcriptional machinery and boosts RNA polymerase activity. The result? More mRNA gets made from that gene, and protein levels go up.

Think of it as a volume knob. The DNA sequence doesn't change, but the gene's output increases. You're essentially amplifying the signal from the normal allele.

The knob, however, turns both alleles at once. A guide RNA recognizes the promoter sequence, and a nonsense or frameshift variant further down the gene leaves that sequence unchanged. The animation below follows both alleles in one neuron. Transcription rises on both, but transcripts with a premature stop are mostly broken down before they can yield a full-length channel, so all of the added NaV1.2 comes from the working allele. This is also why the variant must be a true loss-of-function: if the mutant allele made a harmful protein, CRISPRa would make more of that too ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

<iframe src="../assets/animations/crispra-both-alleles.html" title="CRISPRa turns up both SCN2A alleles, but only the working allele adds NaV1.2 channels" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![CRISPRa turns up both SCN2A alleles, but only the working allele adds NaV1.2 channels](../assets/animations/crispra-both-alleles.png)

</iframe>

**CRISPRi** (CRISPR interference) does the opposite. It uses dCas9 fused to repressor proteins (like KRAB) to block transcription. The dCas9 complex sits on the promoter like a roadblock, preventing RNA polymerase from accessing the gene. Expression goes down.

Both CRISPRa and CRISPRi are **epigenetic tools**. They don't rewrite the genetic code—they just tune how much it's read.

---

## Rescuing *SCN2A* Haploinsufficiency with CRISPRa

Here's what the 2025 study demonstrated ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

The study used mice with one wild-type *Scn2a* allele and one nonfunctional allele. Their cortical pyramidal neurons had slower action potentials and weaker excitatory synapses, and the mice were more sensitive to 4-aminopyridine (4-AP), a drug that triggers seizures. The mice don't copy every feature of the human disorder. In particular, it has been hard to find robust behavioral changes in them.

```
Experimental Design
===================

Step 1: Study haploinsufficient mice
├─ Genotype: Scn2a⁺/⁻ (one WT, one nonfunctional allele)
├─ Phenotype: Slower action potentials, weaker synapses,
│             more seizure activity after 4-AP
└─ Baseline measurements: Electrophysiology, EEG

Step 2: Design CRISPRa system
├─ Target: Scn2a promoter region
├─ Components: dCas9-VP64 + guide RNA
└─ Delivery: Two AAVs (adeno-associated viruses)

Step 3: Administer therapy
├─ Route: Injection into the prefrontal cortex, or
│         systemic (tail vein or retro-orbital injection)
├─ Timing: Adolescent mice (P30-P40)
└─ Wait at least 4 weeks for expression

Step 4: Measure outcomes
├─ Molecular: Scn2a mRNA level
├─ Cellular: Action potential shape, dendritic calcium signals
├─ Synaptic: AMPA:NMDA ratio
└─ Circuit: EEG after 4-AP

Step 5: Test in human cells
└─ Neurons made from embryonic stem cells
   with one working SCN2A allele
```

A guide RNA targeting the promoter region of *Scn2a* was designed. This guide RNA and dCas9–VP64 were packaged into two separate adeno-associated viruses (AAVs), a common gene therapy delivery vehicle. VP64 is a modest activator, chosen to avoid making too much NaV1.2.

The AAVs were given to adolescent mutant mice, either by injection into the prefrontal cortex or systemically (via tail vein or retro-orbital injection). At least four weeks later, the effects were measured.

### Results in Mouse Neurons

| Measurement | Haploinsufficient (untreated) | After CRISPRa | Recovery |
|-------------|------------------------------|---------------|----------|
| *Scn2a* mRNA level | ~50% of WT | ~1.5-fold higher (about 75% of WT) | Partly restored |
| **Action potential rise (peak dV/dt)** | Slower than WT | WT level | ✓ Rescued |
| **Excitatory synapse strength (AMPA:NMDA ratio)** | Lower than WT | WT level | ✓ Rescued |
| **Calcium signals in distant dendrites** | Mostly absent | Restored | ✓ Rescued |

- *Scn2a* mRNA increased about 1.5-fold compared with the untreated hemisphere of the same brain. Starting from half the normal amount, that gives about three-quarters
- The speed at which the action potential rises, which reflects how many sodium channels are in the membrane, returned to the wild-type level. The study used this measure and did not report sodium current directly
- Excitatory synapses regained normal strength
- Injection into the bloodstream rescued the action potential and the synapses as well as injection into the brain did (Figure 27-2)

![Systemic AAV CRISPRa delivery across mouse brain rescues Scn2a haploinsufficient neurons without overshooting in wild-type neurons](../assets/figures/Tamura2022-bioRxiv-Fig3.jpg)

**Figure 27-2. Systemic CRISPRa rescues neurons without overshooting.** (A, B) Two AAVs injected into the tail vein at P30 spread through the whole brain (mCherry, red). (C) Peak dV/dt of the action potential is low in untreated *Scn2a*⁺/⁻ neurons (cyan) and returns to the wild-type level after CRISPRa (purple). (D) The AMPA:NMDA ratio is similar in treated *Scn2a*⁺/⁻ and treated wild-type neurons. (E, F) Testing excess *Scn2a* dosage: a computer model predicts that peak dV/dt keeps rising as NaV1.2 increases to 200% of normal (E), whereas in real wild-type neurons, CRISPRa raises *Scn2a* mRNA to about 175% while peak dV/dt stays at the normal level (F), suggesting that the cell limits how much NaV1.2 functions in the membrane. (G–J) EEG recordings and the response to a seizure-inducing drug, pentylenetetrazol (PTZ), look similar across the four groups; the 2025 paper used 4-AP instead, as described below. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

### Results at the Circuit Level

| Measurement | Haploinsufficient (untreated) | After CRISPRa | Outcome |
|-------------|------------------------------|---------------|---------|
| **Seizure activity after 4-AP** | More ictal spikes than WT | Same as untreated WT | ✓ Protected |
| **Seizure activity after 4-AP in WT mice** | Not applicable | Same as untreated WT | ✓ No added risk seen |
| **Social and other behaviors** | No robust change in these mice | Not evaluated | Open question |

- 4-AP blocks potassium channels and triggers ictal spikes, which are seizure-like bursts in the EEG. *Scn2a*⁺/⁻ mice had more of them than wild-type mice
- Mice treated with CRISPRa at P30 and given 4-AP 42–65 days later had ictal spikes at the same low level as untreated wild-type mice
- Wild-type mice given CRISPRa did not have more ictal spikes, so raising *Scn2a* mRNA above normal did not make seizures more likely in this test
- All of these effects were seen even though treatment started in adolescence

### Results in Human Cells

The study also tested CRISPRa in human neurons differentiated from embryonic stem cells with only one working *SCN2A* allele. Without treatment, these neurons fired few action potentials, and each one rose slowly. After transduction with the CRISPRa system, *SCN2A* mRNA increased and the neurons fired as many action potentials as normal ones (Figure 27-3).

![CRISPRa restores repeated action potential firing in human embryonic stem cell-derived SCN2A haploinsufficient neurons](../assets/figures/Tamura2022-bioRxiv-Fig4.jpg)

**Figure 27-3. CRISPRa restores repeated firing in human *SCN2A* haploinsufficient neurons.** (A) Experimental design: neurons grown from human embryonic stem cells (hESCs) receive the two CRISPRa vectors on day 30 in culture and are recorded on day 65. (B) Neurons (MAP2, magenta) and supporting glial cells (GFAP, green) in the culture. (C) Equal current steps (50 to 200 pA) injected into three neurons show that *SCN2A*⁺/⁺ neurons (black) fire repeatedly as current increases, untreated *SCN2A*⁺/⁻ neurons (cyan) fire only once, and CRISPRa-treated *SCN2A*⁺/⁻ neurons (purple) fire repeatedly again. (D) Action potential counts in treated neurons do not differ from *SCN2A*⁺/⁺ neurons, and both fire more than untreated *SCN2A*⁺/⁻ neurons. (E) CRISPRa also raises peak dV/dt, though it stays below the *SCN2A*⁺/⁺ level. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

This is important because it shows the approach isn't mouse-specific—it works in human cells too.

Why would a 1.5-fold increase be enough? The animation below injects the same current into three model neurons that differ only in the number of sodium channels. With half the channels, too little Na⁺ enters to start a second spike. With three-quarters, which is what a 1.5-fold increase from half gives, spikes repeat again. The traces are simulated, but the study recorded the same pattern in human stem cell-derived neurons.

<iframe src="../assets/animations/scn2a-dose-and-firing.html" title="The same current injected into neurons with all, half, and three-quarters of their sodium channels" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![The same current injected into neurons with all, half, and three-quarters of their sodium channels](../assets/animations/scn2a-dose-and-firing.png)

</iframe>

---

## Why This Matters: Dosage Restoration Therapy

This study demonstrates a new therapeutic concept: **dosage restoration therapy**. Instead of adding a new gene or fixing the mutant allele, you upregulate the endogenous normal allele to compensate for the loss.

Here's why that's powerful:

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

Let's put CRISPRa in context by comparing it to alternative strategies for treating *SCN2A* haploinsufficiency.

| Strategy | Mechanism | Advantages | Disadvantages | Best For |
|----------|-----------|------------|---------------|----------|
| **Gene replacement therapy** | AAV delivers functional *SCN2A* transgene | Well-established method, no need for precise targeting | Loss of endogenous regulation, AAV size limits (~4.7 kb; *SCN2A* is ~6 kb), potential overexpression | Diseases with small genes |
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

Each approach has trade-offs. CRISPRa shines when you have a haploinsufficiency disorder with an intact second allele and you want to avoid permanent genome edits (Figure 27-4).

![CRISPRa dosage restoration cascade for SCN2A haploinsufficiency and therapeutic trade-offs](../assets/figures/chapter27_fig1_crispra_dosage_therapy.png)

**Figure 27-4. CRISPRa dosage restoration for *SCN2A* haploinsufficiency and stated trade-offs across therapeutic approaches.** (a) Left: four-step summary of CRISPRa therapy in adolescent (P30–P40) *Scn2a*⁺/⁻ mice (Tamura et al. 2022/2025): packaging a compact dCas9-VP64 activator (~3.3 kb) and *Scn2a* promoter guide RNA into two AAVs (delivered to prefrontal cortex or systemically) boosts expression from the intact allele without cutting DNA. Top right: *Scn2a* mRNA rises ~1.5-fold from ~50% of wild-type (untreated, gray) to ~75% of wild-type (CRISPRa, teal) relative to the 100% WT dashed line (book-wide gray/teal palette used here rather than the cyan/purple colors of the adjacent reproduced Tamura figures). Bottom right: four endpoints rescued to wild-type levels—action potential rise (peak dV/dt) and dendritic calcium signals, excitatory synapse strength (AMPA:NMDA ratio), 4-AP EEG ictal spikes (without increasing seizure activity in treated WT mice), and repeated firing in human hESC-derived *SCN2A*⁺/⁻ neurons. (b) Left: chapter-stated advantages of CRISPRa (DNA sequence unchanged, preserved native promoter and enhancer regulation, applicable across complete LoF variants when one allele is intact) alongside a proportional payload-size comparison (compact dCas9-VP64 ~3.3 kb, standard dCas9 ~4 kb, AAV capacity ~4.7 kb, *SCN2A* ~6 kb). Right: primary limitations noted in the chapter for gene replacement (split AAV needed), base editing, prime editing, and small molecules.

---

## What Does "Rescue" Mean?

You'll often see the term "**rescue**" in genetics papers. It's worth clarifying what it means.

In molecular biology, a rescue experiment tests whether restoring a missing function can reverse a mutant phenotype. If you knock out a gene and observe a defect, then you add back the normal gene and the defect disappears—that's a rescue. It's strong evidence that the gene is causally responsible for the phenotype.

```
Logic of Rescue Experiments
============================

Step 1: Establish mutant phenotype
Genotype: Loss-of-function mutation
Phenotype: Disease state observed
Conclusion: Gene disruption → phenotype

Step 2: Restore function
Intervention: Add back functional gene/protein
                OR
           Boost remaining normal allele

Step 3: Measure outcome
If phenotype disappears → RESCUE (gene is causal)
If phenotype persists → NOT RESCUED (gene not sufficient)

Example in SCN2A study:
────────────────────────
Mutation:      Scn2a haploinsufficiency
Phenotype:     Slower action potentials + weaker synapses
               + more seizure activity after 4-AP
Intervention:  CRISPRa to boost normal Scn2a allele
Result:        All three return to wild-type levels
Conclusion:    ✓ RESCUED → Proves SCN2A dosage 
               is the primary problem
```

In the study by Tamura and colleagues, "rescue" means:

- Mouse neurons whose action potentials rose slowly (because of *Scn2a* haploinsufficiency) now have normal action potentials (after CRISPRa upregulates *Scn2a*)
- Human neurons that fired few action potentials now fire repeatedly
- Mice that had more seizure activity after 4-AP now respond like wild-type mice
- Synaptic deficits were corrected
- The phenotype was reversed by restoring gene dosage

So "rescue" isn't just a metaphor—it's experimental proof that boosting *SCN2A* expression is sufficient to fix the problem.

---

## Looking Ahead: *Cis*-Regulatory Gene Therapy

The study by Tamura and colleagues is part of a broader trend toward *cis*-regulatory gene therapy—treatments that work by modulating the activity of a patient's own genes rather than adding a new copy of the gene ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

```
Cis-Regulatory Gene Therapy Landscape
======================================

Approach: Modulate endogenous gene expression
Goal: Restore balance without adding a new gene copy

Current Applications:
┌──────────────────────────────────────────────┐
│ CRISPRa (Activation)                         │
│ • SCN2A haploinsufficiency (Tamura 2025)     │
│ • SCN1A in Dravet syndrome (multiple studies)│
│ • MECP2 insufficiency (Rett syndrome)        │
│ • Tumor suppressor reactivation             │
│ • SIM1 in obesity (Matharu 2019)             │
│                                              │
│ CRISPRi (Inhibition)                         │
│ • Huntington's disease (silence HTT repeat)  │
│ • Toxic gain-of-function mutations           │
│ • Oncogene silencing in cancer               │
│                                              │
│ Epigenetic Editors                           │
│ • DNA methylation editing                    │
│ • Histone modification editing               │
│ • Chromatin remodeling                       │
└──────────────────────────────────────────────┘

Principle: Adjust gene expression to restore balance
• Too little expression? → CRISPRa
• Too much expression? → CRISPRi
• Wrong epigenetic state? → Epigenetic editors
```

Other examples include:

- Using CRISPRa to boost *SCN1A* expression in Dravet syndrome ([Colasante et al. 2020, Molecular Therapy](https://doi.org/10.1016/j.ymthe.2019.08.018))
- Using CRISPRa to boost *SIM1* in obesity caused by haploinsufficiency ([Matharu et al. 2019, Science](https://doi.org/10.1126/science.aau0629))
- Using CRISPRi to silence toxic repeat expansions in Huntington's disease
- Using epigenetic editors to reactivate silenced tumor suppressor genes in cancer

The unifying principle is: *adjust gene expression to restore balance*. Sometimes that means turning a gene up (CRISPRa). Sometimes it means turning a gene down (CRISPRi). Either way, you're fine-tuning the system rather than rewriting it.

CRISPRa for *SCN2A* haploinsufficiency is a proof-of-concept that this strategy can work for neurological disorders caused by gene dosage imbalance. The next steps—moving toward clinical trials, optimizing delivery, ensuring long-term safety—are already underway.

And if it works for *SCN2A*, it might work for dozens of other haploinsufficiency disorders too.

---

## Key Takeaways

- **Haploinsufficiency** means one gene copy isn't enough—neurons need more protein than a single allele can provide
- **CRISPRa** uses dead Cas9 fused to activators to boost gene expression without cutting DNA
- Boosting *SCN2A* expression restores action potentials and synapses and protects against drug-induced seizure activity in mice, and it restores repeated firing in human neurons ([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w))
- This approach is **tunable, reversible, and preserves endogenous regulation**—advantages over traditional gene therapy
- **Treatment works even when started in adolescence**, suggesting a broad therapeutic window
- *Cis*-regulatory therapy represents a new paradigm: instead of replacing or editing genes, adjust their expression to restore balance

---

## Key Terms

- **Loss-of-function (LoF)**: A mutation that reduces or eliminates protein activity
- **Gain-of-function (GoF)**: A mutation that increases or alters protein activity inappropriately
- **Haploinsufficiency**: A condition where one functional gene copy is not enough for normal function
- **CRISPRa (CRISPR activation)**: A system using dead Cas9 to increase gene transcription
- **CRISPRi (CRISPR interference)**: A system using dead Cas9 to decrease gene transcription
- **dCas9 (dead Cas9)**: Catalytically inactive Cas9 that binds DNA but doesn't cut
- **Rescue**: An experiment showing that a mutant phenotype can be reversed by restoring the missing function
- *Cis*-regulatory therapy: Treatment that modulates gene expression by targeting regulatory sequences
- **Dosage restoration therapy**: Therapeutic strategy that upregulates the normal allele to compensate for haploinsufficiency
- **VP64**: A compact, modest transcriptional activator domain, used with dCas9 in the *SCN2A* study
- **VPR**: A transcriptional activator domain (VP64-p65-Rta fusion) used in CRISPRa
