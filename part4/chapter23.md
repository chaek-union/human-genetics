# Chapter 23. Recombination, Linkage, and Haplotypes

Here's a question you've probably wondered about: why do siblings look different? You and your sister both got half your DNA from your mom and half from your dad, just like everyone else. So why don't all siblings look identical?

Part of the answer is which *specific* half you got. Your mom has two copies of each chromosome—one from her mother (your maternal grandmother) and one from her father (your maternal grandfather). When she makes an egg cell, she passes on one of those two copies at each chromosome. You might get mostly grandma's versions, while your sister might get mostly grandpa's versions. That alone creates variation.

But there's more to the story. Your mom doesn't pass on her mother's chromosome exactly as she received it. During the formation of egg cells—a process called **meiosis**—matching chromosomes pair up and actually **exchange DNA segments**. It's like shuffling a deck of cards, but with chromosomes. A piece of grandma's chromosome gets swapped with the matching piece from grandpa's chromosome. The result? The chromosome your mom passes to you is a mosaic—part grandma, part grandpa, mixed in new combinations (**Figure 23-1a**).

This process is called **recombination**, and it's one of nature's most elegant mechanisms for generating diversity. Without recombination, you'd inherit entire chromosomes intact from each grandparent. With recombination, you inherit *pieces* from all four grandparents, shuffled into novel combinations. That's why you might have your maternal grandfather's nose but your maternal grandmother's eye color, even though those traits are on the same chromosome.

Recombination is also why genetic mapping works, why genome-wide association studies (GWAS) can find disease genes, and why we can trace ancestry. Understanding recombination is essential for understanding modern genomics.

---

## Two Flavors of Recombination: Crossover and Non-Crossover

When geneticists first studied recombination, they focused on **crossovers (COs)**—the dramatic events where large chunks of DNA get swapped between chromosomes. Crossovers are relatively easy to detect because they create long stretches of DNA from one grandparent where you'd expect DNA from the other.

Think of crossovers like this: imagine two ropes, one red and one blue, lying side by side. You cut both ropes at the same position and swap the cut ends. Now you have one rope that's red on the left and blue on the right, and another that's blue on the left and red on the right. That's a crossover—a clean exchange of large DNA segments.

But in 2025, something remarkable was published. By analyzing whole-genome sequences from **2,132 Icelandic families** with **5,420 parent-child trios**, researchers mapped more than crossovers. They also mapped another type of recombination that earlier maps had left out: **non-crossovers (NCOs)**, also called **gene conversion** ([Palsson et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08450-5)).

Non-crossovers work differently. Instead of swapping large segments, a small stretch of DNA—typically around 100 base pairs, though a few reach several thousand—gets copied from one chromosome to the other. It's like patching a small section of the red rope with blue thread, while leaving everything else red. The surrounding chromosome structure stays intact, while the sequence changes locally.

Here's what makes NCOs fascinating: **they're more common than crossovers**. For every crossover a child inherits, there are about four non-crossovers from the father and about two from the mother. Earlier recombination maps left NCOs out because they are small and hard to detect.

Both types of recombination start the same way: with a **double-strand break (DSB)**—a deliberate cut in both strands of the DNA double helix. Your cells make these breaks on purpose during meiosis. It sounds dangerous (and it is if it goes wrong), but it's a controlled process. The break is repaired using the matching chromosome as a template, and depending on how the repair proceeds, you get either a crossover or a non-crossover (**Figure 23-1b**).

![Grandparents with a red and a blue chromosome, a mother with both, and four children with different red and blue mosaics, and below a broken chromosome with two possible outcomes](../assets/figures/ch23_fig01_mosaic.png)

**Figure 23-1. Recombination makes mosaics of the grandparents' chromosomes.** The grandmother's chromosome is red and the grandfather's is blue. (a) The mother carries one of each. Her egg cells receive different mosaics, so every child gets another combination. Only the chromosome from the mother is drawn. (b) A break in the red chromosome is repaired with the blue one as a template. In a crossover, everything beyond the break is exchanged. In a non-crossover, only a short patch of the blue sequence is copied into the red chromosome, and the blue one stays as it was. The patch is drawn larger than it is.

---

## What the Study Revealed

The **first complete human recombination map** that includes both crossovers and non-crossovers was created. Previous maps only tracked COs, so they were missing most of the action. By sequencing both parents and at least two children in each family, it was possible to work out which DNA segments came from which grandparent and find the places where the pattern switched ([Palsson et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08450-5)).

The findings are striking:

**Non-crossovers outnumber crossovers.** On average, a child inherits about 42 crossovers from the mother and about 26 from the father. The study estimated that the same child inherits about 82 non-crossovers from the mother and 105 from the father (**Figure 23-2a**). These are estimates because most NCOs can't be seen directly: they are so short that they often miss every site where the parent's two chromosomes differ.

**Mothers and fathers recombine differently.** This has been known for crossovers—maternal meiosis produces more COs than paternal meiosis. But the study found that mothers have **fewer but longer NCOs** than fathers. Most NCOs are short in both sexes, about 100 base pairs on average (102 in mothers and 123 in fathers, not a significant difference). The gap comes from a small group of extended NCOs that average several thousand base pairs (9.1 kb in mothers, 7.2 kb in fathers). They make up about 7% of maternal NCOs but only about 1% of paternal ones (**Figure 23-2b**). Why? We don't know yet, but it suggests that the molecular machinery works differently in eggs versus sperm.

**Maternal age increases non-crossovers.** As women age, the number of NCOs in their eggs goes up by about 20 per decade (**Figure 23-2c**), almost entirely outside the programmed recombination hotspots. Crossovers also increase with the mother's age, but most of the additional double-strand breaks are repaired as NCOs. No such age effect was seen in fathers. Eggs pause in meiosis for decades before ovulation, so some of the extra NCOs may come from repairing breaks that build up during the wait.

![Rows of dark and yellow dots next to an egg and a sperm, two plots with a tall peak near 100 base pairs and a low peak near 10,000, and three eggs with growing stacks of yellow dots](../assets/figures/ch23_fig02_numbers.png)

**Figure 23-2. Crossovers and non-crossovers inherited by one child.** (a) Each dot is one event, on average per child. The numbers of non-crossovers are estimates. (b) Share and mean length of short and extended non-crossovers. The means are 102 bp and 9.1 kb in mothers, and 123 bp and 7.2 kb in fathers. The height of each peak is its share. The widths are schematic, and the scale is logarithmic. (c) Extra non-crossovers in an egg compared with age 20, at about 20 more per decade. In fathers, no change with age was seen.

**Centromeres suppress crossovers but allow non-crossovers.** Near the **centromere**—the pinched region of a chromosome where spindle fibers attach during cell division—crossovers are rare. That makes sense: a CO near the centromere could disrupt chromosome segregation and cause errors. But NCOs happen readily in these regions. They might help chromosomes recognize each other and pair correctly without the risks of a full crossover.

These patterns show that recombination is carefully regulated rather than random DNA shuffling, with distinct mechanisms operating across chromosomal regions and life stages.

---

## How CO and NCO Form: The Molecular Dance

Let's look at what happens at the molecular level during recombination. It starts with a **double-strand break**—both strands of the DNA double helix are cut. This happens on one of the two paired chromosomes, let's say the red one.

The broken DNA end is processed to create a 3′ overhang—a single-stranded tail. This tail then "invades" the matching region on the blue chromosome. It's like the red chromosome reaching over, finding the corresponding sequence on blue, and using it as a template.

Now the cell has a choice. How does it resolve this structure?

**Path 1: synthesis-dependent strand annealing (SDSA)** leads to a non-crossover. The invading strand copies some information from the blue chromosome, then pulls back and re-anneals to its original partner. The result? A small patch of DNA has been converted from the red sequence to the blue sequence, but the chromosomes don't swap large segments. It's a local, short-range change.

**Path 2: double Holliday junction (dHJ)** formation is the main source of crossovers. Instead of pulling back, the invading strand stays attached, and DNA synthesis extends the connection. This creates two junctions where the chromosomes are physically joined. When these junctions are resolved—cut and rejoined—the result can be a crossover, in which large flanking regions get swapped. Depending on how the junctions are cut, it can also be a non-crossover.

Why does the cell sometimes choose one path and sometimes the other? That's one of the big mysteries in meiosis research. There seem to be proteins that promote one outcome versus the other, and the local chromatin context (how tightly the DNA is packaged) probably matters too. These repair pathways and the family-based pipeline used to map them are outlined in **Figure 23-3**.

<iframe src="../assets/animations/break-repair-paths.html" title="How one double-strand break becomes a non-cross-over or a cross-over" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![How one double-strand break becomes a non-cross-over or a cross-over](../assets/animations/break-repair-paths.png)

</iframe>

The animation follows one double-strand break through both paths, with the same strand layout as **Figure 23-3a**. Arrowheads mark the 3′ ends, and color shows which grandparent's chromosome the sequence came from. Compare the whole chromosomes on the right at the end: SDSA leaves a thin blue patch, while the crossover exchanges everything from the break to the end of the chromosome. The distances are not drawn to scale.

![Meiotic double-strand break repair pathways and family-based detection of recombination events](../assets/figures/Palsson2025-Nature-Fig1.png)

**Figure 23-3. From DNA double-strand breaks to complete human recombination maps.** (a) Molecular mechanism of meiotic recombination. Red and blue represent the two homologous chromosomes (one from each grandparent). The process begins when a double-strand break (DSB) is deliberately made in one chromosome (red). The broken end is processed to create a single-stranded tail, which then invades the partner chromosome (blue) to search for the matching DNA sequence. From this point, two different pathways can occur. In the top pathway, a second strand also invades, forming a structure called a double Holliday junction (dHJ), which can be resolved to produce either a crossover (CO) or a non-crossover (NCO). In the bottom pathway, called synthesis-dependent strand annealing (SDSA), the invading strand copies a small segment of information from the blue chromosome, then pulls back and rejoins its original red partner—this always produces an NCO. (b) Detection of recombination events in real family data. The top shows the father's two chromosomes, with red and blue dots marking DNA variants from each grandparent. Below are examples of detected events: (i) a simple NCO where a short stretch switches from red to blue, (ii) a complex NCO with multiple switches in a small region, and (iii) a complex CO, where short converted segments sit between flanking regions that come from different grandparents. (c) Computational pipeline used to identify and characterize these events across 2,132 families, ultimately producing complete recombination maps and revealing patterns such as sex differences and maternal age effects. Source: Palsson, G. et al. (2025). Complete human recombination maps. *Nature*, 639:700–707 ([DOI](https://doi.org/10.1038/s41586-024-08450-5)). License: CC BY-NC-ND 4.0.

---

## Linkage: Alleles That Travel Together

Now let's connect recombination back to the concept of linkage we learned about in the previous section. **Linkage** describes the tendency of alleles located close together on the same chromosome to be inherited together.

Why does this happen? Because recombination—whether CO or NCO—is a random process with respect to position (though it's biased toward hotspots, as we'll see). The closer two genetic variants are, the less likely that a recombination event will occur between them. And if no recombination separates them, they "travel as a pair" from parent to child.

We quantify linkage using the **recombination fraction (r)**. This is the probability that two loci will be separated by recombination in a single meiosis:

- **r = 0** means the loci are completely linked. They're so close together that recombination never separates them, so they always travel together.
- **r = 0.5** means the loci are unlinked. They recombine half the time, which is what you'd expect for loci on different chromosomes or very far apart on the same chromosome. This is independent assortment—Mendel's second law.
- **r = 0.1** means the loci recombine 10% of the time. They're close enough to show linkage, but far enough apart that occasional recombination separates them. This corresponds to about 10 cM of genetic distance.

The smaller the recombination rate, the stronger the linkage (**Figure 23-4**). The genome-wide average is roughly 1 cM per million base pairs. At that rate, two single-nucleotide polymorphisms (SNPs) that are only 1 kb apart have r of about 0.00001—they're almost never separated. Two SNPs that are 10 Mb apart have r of about 0.1—they're separated fairly often.

![Three rows with a pair of chromosomes on the left and 20 chromosomes from eggs or sperm on the right, with red triangles above none, two and ten of them](../assets/figures/ch23_fig04_fraction.png)

**Figure 23-4. The recombination fraction r.** Black bands are the alleles on the red chromosome, and white bands those on the blue one. On the right are 20 eggs or sperm from the same parent. Triangles mark those with a new combination of a black and a white band. Two sites 1 kb apart are almost never separated. Two sites 10 Mb apart are separated in about 2 of 20. Two sites on different chromosomes are separated in half of the cases, 10 of 20. The numbers are the expected values, and the distances are schematic.

Linkage is why genetic mapping works. If a disease gene is located near a particular DNA marker, that marker will often be inherited along with the disease allele. By tracking which markers co-segregate with the disease in families, you can narrow down where the disease gene must be. This principle underlies **linkage analysis** for Mendelian diseases and, in a modified form, GWAS for complex traits.

The study improved our understanding of linkage in two ways. First, by including NCOs in the recombination map, it captured the full picture of how often alleles get separated. NCOs can break linkage too, even if they don't swap large segments. Second, it showed that recombination rates vary by sex and age, which affects how strong linkage is depending on whether you're tracing maternal or paternal transmission ([Palsson et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08450-5)).

---

## Regional Differences: Not All Chromosomes Recombine Equally

If recombination were evenly distributed across the genome, genetic mapping would be simple. But it's not. Some regions are **recombination hotspots** where recombination happens frequently. Others are **coldspots** where it's rare. And some regions, like centromeres, have their own special rules.

Let's look at the patterns:

**Telomeres** (chromosome ends) are rich in crossovers, especially in paternal meiosis. When you plot CO frequency along a paternal chromosome, you see peaks near the telomeres (**Figure 23-5a–d**). This makes sense: COs near the ends don't disrupt the chromosome's structure much, and they help ensure proper segregation during meiosis. If chromosomes don't have at least one CO, they might fail to separate properly, leading to **aneuploidy** (wrong number of chromosomes).

**Centromeres** (chromosome centers) suppress crossovers but allow non-crossovers (**Figure 23-5**(e, f), **Figure 23-6a**). A CO near the centromere could interfere with how spindle fibers attach and pull chromosomes apart. So evolution has selected against COs in these regions. But NCOs still happen, and they might serve a function—perhaps helping the chromosomes recognize each other and pair up during early meiosis.

**Hotspots** are scattered across the genome. These are short (1–2 kb) regions where recombination—both CO and NCO—occurs much more frequently than average. Hotspots are marked by a DNA-binding protein called PRDM9, which recognizes specific sequence motifs and recruits the machinery that makes double-strand breaks. Most recombination events cluster at these hotspots.

Interestingly, hotspot locations vary between populations. A hotspot active in Europeans might be inactive in East Asians, and vice versa. This is because the *PRDM9* gene is highly polymorphic—different versions of the PRDM9 protein recognize different DNA motifs (**Figure 23-6b**). Over evolutionary time, hotspots shift across the genome as *PRDM9* alleles spread through populations.

![Chromosomal, sex-specific, and maternal-age patterns of human non-crossover recombination](../assets/figures/Palsson2025-Nature-Fig2.png)

**Figure 23-5. Human recombination patterns across chromosomes, sexes, and maternal age.** Chromosome 19 and genome-wide summaries illustrate how recombination is regulated. (a) Non-crossover (NCO) frequency along chromosome 19: paternal NCOs (blue line) are much more frequent near the chromosome ends, whereas maternal NCOs (red line) show lower rates there; in the bar below the graph, the red segment marks the centromere. (b) The metric ΔDSB compares how double-strand breaks are repaired at each position with the genome-wide average (positive values mean more NCOs than average; negative values mean more COs than average). On chromosome 19, both lines rise close to 1 at the centromere, where almost all breaks are repaired as NCOs. (c, d) Autosomal averages near telomeres (chromosome ends): the paternal NCO rate climbs to more than four times the genome average, while the maternal rate rises only about twofold, and within about 5 Mb of the telomere maternal repair leans toward NCOs. (e, f) Regions near the centromere: the NCO rate stays close to average in both sexes, while ΔDSB is positive because COs are suppressed, and this shift toward NCOs extends much farther from the centromere in paternal meiosis. (g, h) Maternal age effect: older mothers produce significantly more NCOs per meiosis (about 20 additional NCOs per decade of age), and ΔDSB rises as repair shifts toward NCOs. Source: Palsson, G. et al. (2025). Complete human recombination maps. *Nature*, 639:700–707 ([DOI](https://doi.org/10.1038/s41586-024-08450-5)). License: CC BY-NC-ND 4.0.

The study also revealed age-related changes (**Figure 23-5**(g, h)). As women age, their eggs accumulate extra NCOs, particularly outside the normal hotspots. The number of NCOs inside hotspots stays the same, so the extra ones seem to come from a different process, which the data do not identify. These extra NCOs may also help explain why older mothers pass on more new mutations ([Palsson et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08450-5)).

![A gray and a yellow curve above a chromosome with purple lines, and two rows of DNA with colored motifs and proteins that bind at different places](../assets/figures/ch23_fig06_landscape.png)

**Figure 23-6. Where recombination happens.** (a) Rates along a chromosome in fathers (filled curves, gray for crossovers and yellow for non-crossovers) and mothers (purple lines). Near the telomeres, both kinds of events are more frequent in fathers. At the centromere, crossovers disappear, but non-crossovers continue at about the average rate. The curves are schematic. (b) The zinc fingers of PRDM9 (colored circles) bind a DNA motif with matching colors. Another version of the protein binds another motif, so recombination (crosses) clusters at other places. The proteins and motifs are schematic.

---

## Direct Long-Read Views of Recombination and Acrocentric Arms

Family sequencing maps like the Icelandic pedigree study capture recombination across thousands of live births, yet two blind spots remained. Short conversion tracts often fall between widely spaced heterozygous markers and escape detection in short-read pedigrees, and highly repetitive regions—especially the short arms of acrocentric chromosomes—were largely absent from earlier human reference assemblies. In 2026, two long-read sequencing studies looked directly into both hidden domains.

### Pre-Meiotic Gene Conversion in Single Sperm Molecules

Instead of inferring recombination indirectly from children, researchers sequenced individual human sperm DNA molecules with high-fidelity long-read sequencing, resolving both COs and NCOs directly on single reads ([Schweiger et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10901-0)). This single-molecule resolution revealed two unexpected features of human gene conversion.

First, not all NCOs arise during meiosis. A distinct **pre-meiotic gene conversion** component occurs before meiotic recombination begins: unlike canonical meiotic NCOs, these pre-meiotic events do not cluster at PRDM9 and DMC1 hotspots and lack the usual GC-biased gene conversion, instead appearing enriched near chromosomal fragile sites (**Figure 23-7a**). Second, observing individual sperm molecules directly refined NCO tract-length estimates into a clear two-component distribution: the vast majority of tracts are very short (averaging ~31 bp), accompanied by a small fraction (~0.9%) of long conversion tracts averaging 1,220 bp (**Figure 23-7b**).

### Recombination on Acrocentric Short Arms

A companion advance targeted human **acrocentric chromosomes**—chromosomes 13, 14, 15, 21, and 22, whose centromeres sit close to one end, leaving compact, repeat-rich short arms (p-arms) that share large blocks of nearly identical sequence (**Figure 23-7c**). Using phased long-read assemblies of acrocentric short arms across a multi-generation pedigree, researchers mapped recombination directly across these historically inaccessible regions ([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035)).

Normal allelic recombination proved strongly depleted on the acrocentric short arms themselves, whereas the adjacent pericentromeric long arms (q-arms) displayed a pronounced maternal bias in recombination. At the same time, sequence similarity across different acrocentric chromosomes creates an opportunity for **non-allelic homologous recombination (NAHR)**—an ectopic exchange between non-homologous chromosomes rather than allelic partners. The pedigree assemblies directly captured an ectopic chromosome 13–chromosome 21 NAHR exchange occurring across a 630 kb shared segmental duplication, showing in real time how shared repetitive segments on acrocentric short arms can reshuffle sequence between different chromosomes (**Figure 23-7d**).

![A stem cell, a cell in meiosis and four sperm with red and blue DNA patches, a plot with a tall and a very low peak, five chromosomes with red short arms, and chromosomes 13 and 21 before and after an exchange](../assets/figures/ch23_fig07_longread.png)

**Figure 23-7. Long reads reveal hidden recombination.** (a) Red and blue are the two homologous chromosomes of one man. A patch copied before meiosis is already present in a stem cell and can be passed to many sperm. A patch copied during meiosis is in one of the four products (second sperm). Long reads show both in the DNA of single sperm. (b) Share and mean length of the two kinds of patches, 31 bp and 1,220 bp. The widths are schematic, and the scale is logarithmic. (c) The five chromosomes with a very small short arm (red), drawn to scale. (d) Chromosomes 13 and 21 share a nearly identical block of 630 kb (yellow) on the short arm. An exchange within this block swaps the ends of the short arms. The lengths are not to scale.

---

## Haplotypes: Blocks of Inherited DNA

Now we come to a concept that ties everything together: **haplotype**. A haplotype is a set of DNA variants (alleles) that are inherited together from a single parent. Because recombination only shuffles chromosomes occasionally, nearby variants tend to stay linked for many generations, forming "blocks."

<iframe src="../assets/animations/haplotype-blocks.html" title="How cross-overs at hotspots carve chromosomes into haplotype blocks" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![How cross-overs at hotspots carve chromosomes into haplotype blocks](../assets/animations/haplotype-blocks.png)

</iframe>

The animation shows where the blocks come from. Twelve chromosomes begin as intact copies of four ancestral haplotypes, and each crossover makes two of them trade everything on one side of the break. Because most crossovers fall in hotspots, the seams between ancestral pieces line up there, and the DNA between hotspots stays together. Two SNPs in the same block therefore remain linked, while two SNPs at the same distance on opposite sides of a hotspot are linked more weakly (**Figure 23-8a**). The data are simulated.

Let's use an analogy. Imagine a chromosome as a beaded necklace where each bead represents a DNA variant (a SNP, for example). Your maternal grandmother has one necklace, and your maternal grandfather has another. The beads on each necklace are in a specific order—grandma's might be red-blue-blue-green-red, while grandpa's is blue-red-green-green-blue.

Your mother inherits one necklace from each parent, so she carries both. When she makes an egg cell, pieces of the two necklaces get swapped during meiosis. Maybe the first three beads come from grandma (red-blue-blue), then a recombination breakpoint occurs, and the rest come from grandpa (green-blue). Now the necklace in that egg is a mosaic: red-blue-blue-green-blue. That specific combination—that pattern of beads—is a haplotype.

If you came from that egg, you inherit that haplotype. If no recombination had happened in this region, you would have received grandma's or grandpa's necklace intact. Each egg has its own breakpoints, so your sister probably received a different mosaic.

Haplotypes are incredibly useful for tracing inheritance. By looking at which haplotype blocks a child inherited, geneticists can figure out where recombination happened. Here's how:

Suppose you sequence a child and both parents and grandparents. You look at a region of chromosome 1. For a stretch of 5 Mb, the child's sequence matches the maternal grandmother's pattern. Then suddenly, at position 147,500,000, it switches to match the maternal grandfather's pattern. That switch point is a **recombination breakpoint**.

If the switch is large—the child has grandma's pattern for millions of base pairs on one side and grandpa's pattern for millions on the other side—it's likely a crossover. If the switch is small—just a hundred to a few thousand base pairs change before switching back—it's likely a non-crossover (gene conversion; **Figure 23-8b**).

![Twelve bars made of pieces in four colors that change at the same three places, and three chromosomes with letters of which the lowest is red, blue, red and blue](../assets/figures/ch23_fig08_haplotypes.png)

**Figure 23-8. Haplotype blocks and breakpoints.** (a) Each row is one chromosome, and the colors are four ancestral haplotypes. The bars on top show where the 46 simulated crossovers happened. Most fall in three hotspots, so the pieces between hotspots stay together. SNPs 1 and 2 lie in one block, and SNPs 2 and 3 on both sides of a hotspot. (b) Letters are sites at which the grandmother's (red) and the grandfather's (blue) chromosomes differ. In the child, three sites switch to the grandfather and back, which indicates a non-crossover. Farther right the sequence switches and stays, which indicates a crossover. The sequence is invented.

<iframe src="../assets/animations/grandparent-switch.html" title="How family data reveal a cross-over and a non-cross-over" loading="lazy" style="display:block;width:100%;height:585px;margin:1.5em 0 1em;border:0">

![How family data reveal a cross-over and a non-cross-over](../assets/animations/grandparent-switch.png)

</iframe>

The animation applies this logic to a simulated child. The letters are the variant sites where the mother's two chromosomes differ, because only those sites can tell the two grandparents apart. A crossover appears as one switch that does not come back, and a non-crossover as a short run of sites that switches and then returns. The switch itself can be located only to the gap between two neighboring sites, which is shown in gray.

Exactly this logic was used to identify tens of thousands of CO and NCO events across Icelandic families. The grandparents did not need to be sequenced. Comparing both parents with two or more of their children was enough to infer which grandparent each segment came from. Segments shorter than 100 kb with the same grandparent's DNA on both sides were counted as NCOs ([Palsson et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08450-5)).

---

## Why Recombination Matters

Recombination has direct consequences for evolution, reproductive health, and clinical genetics.

**Genetic diversity.** Recombination is one of the main engines of diversity in sexually reproducing organisms. Without it, each chromosome would be passed down intact through generations. Beneficial alleles on one chromosome and beneficial alleles on another could never be combined in the same individual. With recombination, new combinations form every generation, giving evolution more raw material to work with.

**Disease genetics.** Understanding recombination helps us find disease genes. If we know where recombination hotspots are, we can interpret linkage patterns more accurately. If we know that NCOs can break linkage too, we'll build better maps. The complete recombination map improves the resolution of genetic studies, helping researchers pinpoint causal variants more precisely.

**Reproductive health.** Errors in recombination cause problems. If crossovers don't happen where they should, chromosomes might not segregate properly, leading to aneuploidy—an egg or sperm with the wrong number of chromosomes. This is a major cause of miscarriage and disorders like Down syndrome (trisomy 21). Understanding how recombination is regulated, and how it changes with age, could lead to interventions that improve fertility outcomes.

**Human evolution.** Haplotype blocks carry signatures of past evolutionary events. Long haplotype blocks suggest recent selection or recent admixture. Short blocks suggest old, well-mixed populations. By analyzing haplotype structure across populations, researchers can reconstruct migration patterns, population splits, and adaptive sweeps. Recombination is what shapes these blocks, so understanding its rate and distribution is essential for interpreting human history.

---

## Putting It All Together

Recombination, linkage, and haplotypes form one continuous story of how genomes balance stability with variation. Every meiotic recombination event begins with a double-strand break repaired through either a double Holliday junction (yielding crossovers or non-crossovers) or synthesis-dependent strand annealing (always yielding a short gene-conversion non-crossover). Complete Icelandic family maps demonstrate that non-crossovers outnumber crossovers (~82 maternal and ~105 paternal NCOs versus ~42 maternal and ~26 paternal COs per child), with mothers showing a larger share of extended conversion tracts and gaining roughly 20 extra non-hotspot NCOs per decade of age. Along chromosomes, paternal crossovers surge near telomeres, centromeres suppress crossovers while permitting non-crossovers, and PRDM9 directs most programmed breaks to 1–2 kb hotspots whose locations diverge across human populations. Direct 2026 long-read sequencing studies add two further layers: single-molecule sperm reads uncover a pre-meiotic NCO component independent of PRDM9/DMC1 hotspots and GC bias (with a two-component tract distribution of ~31 bp short tracts and ~0.9% long tracts averaging 1,220 bp), while phased acrocentric assemblies reveal depleted short-arm allelic recombination, maternal-biased pericentromeric recombination, and direct ectopic chr13–chr21 NAHR across a 630 kb segmental duplication.

Because recombination operates selectively at these rates and locations, nearby alleles stay coupled (low recombination fraction r) within haplotype blocks bounded by hotspots, giving family-based linkage analysis and population-scale GWAS their power. Long ancestry switches across a pedigree reveal crossovers and short transient switches reveal non-crossovers, while haplotype block lengths across populations preserve signatures of demographic history, natural selection, and reproductive biology. Every child is a mosaic of four grandparents, with the seams between mosaic pieces marking where recombination acted. In the final chapter of Part 4, we examine how all of these variants, genotypes, phased haplotypes, and population allele frequencies are encoded digitally in Variant Call Format (VCF).

