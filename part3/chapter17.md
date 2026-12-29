# Chapter 17. Partitioned Variance: Learn from Real-World Examples

We've spent the last few sections building up theory—Fisher's model, heritability, additive versus dominant effects. Now let's see how all of this actually works in real biomedical research. How do scientists use the concept of **partitioned variance** to answer messy, complicated questions about health and disease?

The idea is simple but powerful. When you measure a trait in a population, the variation you see comes from multiple sources: genes, environment, behavior, and their interactions. If you can statistically separate these sources—through **variance partitioning**—you can figure out what's really driving the trait. More importantly, you can avoid mistaking correlation for causation.

In this section, we'll look at two recent studies that beautifully illustrate this approach:

1. Yap et al. ([2021, Cell](https://doi.org/10.1016/j.cell.2021.10.015)) asked: Does the gut microbiome cause autism? They partitioned variance across biological layers—genome, diet, and microbiome—to find out.

2. Ahlqvist et al. ([2024, JAMA](https://doi.org/10.1001/jama.2024.3172)) asked: Does taking Tylenol during pregnancy increase autism risk? They partitioned variance into familial (shared) and environmental (unique) components using siblings.

Both studies reveal something surprising: associations that seem real at first glance can disappear when you properly account for where the variance comes from. Let's dive in.

---

## The Microbiome and Autism

You've probably heard claims about gut bacteria affecting everything from mood to brain development. One popular idea is that the gut microbiome might play a role in autism spectrum disorder (ASD). Some studies have found differences in gut bacteria between autistic and non-autistic children, and this has led to speculation—and even commercial products—claiming that changing the microbiome could help treat autism.

But here's the question: do those microbial differences actually *cause* autism, or are they just a reflection of something else?

Yap et al. (2021) set out to answer this question using a clever approach. They studied 247 children, including those with ASD, and measured three things: autism diagnosis, dietary patterns, and gut microbiome composition. Then they used a statistical method to estimate how much of the variation in each trait could be explained by differences in the microbiome.

They created a metric called the **microbiome-association index (b²)**, which works just like heritability (h²), but for microbes instead of genes (**Figure 17-1a,b**). If the microbiome explains a lot of variance in a trait, b² is high. If it explains little, b² is low.

### What They Found

Here's what the numbers showed:

The **microbiome explained almost none of the variance in ASD diagnosis**. The b² estimates ranged from 0% to 7%, and none was statistically different from zero (**Figure 17-1c**). In other words, knowing someone's gut microbiome composition tells you almost nothing about whether they have autism.

But the microbiome *did* explain a large chunk of variance in **dietary patterns and stool consistency**. For these traits, the strongest b² estimates were around 40–64%. That makes sense—what you eat directly affects which bacteria thrive in your gut and how your digestion works.

![Six rows of SNP squares beside people of increasing height, six bars of bacteria beside foods and circles for an autism diagnosis, and two bars on a scale from 0 to 100%](../assets/figures/ch17_fig01_b2.png)

**Figure 17-1. The microbiome-association index.** The rows in (a) and (b) are made-up people that show the idea. (a) Each square is one SNP, and darker squares carry more copies of one allele. Heritability is high when people with similar SNPs also have similar heights. (b) The index b² is high when people with similar gut bacteria are also similar in a trait. Each color is one kind of bacteria. Here people with similar bacteria also have similar diets, but not the same autism diagnosis (purple, diagnosis; white, none). (c) The range of the b² estimates for an autism diagnosis and the range of the strongest estimates for diet and stool consistency. Data for (c): Yap et al. (2021), 247 children.

So what's going on? If the microbiome doesn't explain autism, why do some studies find differences in gut bacteria between autistic and non-autistic kids?

The answer is **behavioral mediation** through indirect pathways. Here's how it works:

Autism affects behavior, including eating behavior. Many autistic children have selective eating patterns—they prefer certain textures, flavors, or routines around food. These dietary preferences shape the gut microbiome. If you eat a limited variety of foods, your microbiome becomes less diverse. If you eat mostly processed foods, certain bacteria thrive while others don't.

So the chain of causation goes like this (**Figure 17-2a**):
- Autism → selective eating → altered diet → different microbiome composition

The microbiome isn't causing autism. It's reflecting behavioral traits associated with autism. The microbiome is like a mirror—it shows you something about the person, but it's not the original cause.

![A child, a plate with two foods, the intestine and a circle with few kinds of bacteria joined by arrows, and four children with plates and gut bacteria](../assets/figures/ch17_fig02_diet.png)

**Figure 17-2. Diet links autism and the gut bacteria.** (a) Many autistic children eat a limited variety of foods, and the bacteria that use the missing foods become rare. (b) Two children with a varied diet have eight kinds of bacteria, and two children who eat only a few foods have four kinds, with or without an autism diagnosis. Each kind of bacteria has its own color and shape. The foods, bacteria and counts are illustrative, not data from the study.

<iframe src="../assets/animations/diet-and-gut-bacteria.html" title="Gut bacteria follow the diet, not the autism diagnosis" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![Gut bacteria follow the diet, not the autism diagnosis](../assets/animations/diet-and-gut-bacteria.png)

</iframe>

In the animation, each food feeds its own kind of bacteria, so a plate with only a few foods leaves only a few kinds in the gut. If you compare an autistic child who eats selectively with an undiagnosed child who eats everything, the bacteria seem to go with autism. Compare children who eat the same foods, and the difference between diagnoses disappears (**Figure 17-2b**). The foods, bacteria and counts are an illustration, not data from the study. Yap and colleagues reached the same conclusion statistically, by adjusting for diet. Because they sampled each child only once, they could not rule out an effect of the microbiome before diagnosis.

### Why This Matters for Variance Partitioning

This study is a great example of how variance partitioning extends beyond just genes and environment. Yap and colleagues effectively divided up the variance into layers:

**Genetic factors (VA or VD)** affect neurodevelopment and behavior. Some of the genes that increase autism risk also influence sensory processing and eating preferences.

**Behavioral factors** mediate the connection between genes and other traits. Selective eating is a behavior, shaped by both genetics and experience.

**Environmental factors**, including the microbiome, respond to those behaviors. Your gut bacteria are part of your environment, but they're shaped by what you do—especially what you eat.

**Gene-by-environment interactions (G × E)** might also play a role. Maybe certain gut bacteria affect physiology differently depending on your genetic background. But even if those interactions exist, they don't mean the microbiome is causing autism.

By partitioning variance across these biological layers—host genetics, behavior, diet, and microbiome—Yap's team showed that the apparent link between microbiome and autism is mostly a story about behavior, not microbial causation.

<iframe src="../assets/interactive/ch17-microbiome-b2.html" title="Interactive biological-layer variance partitioning in the Yap et al. 2021 microbiome b² study" loading="lazy" style="display:block;width:100%;height:586px;margin:1.5em 0 1em;border:0">

![Three-stage comparison of genetic h² versus microbiome b² and the downstream genetics-to-diet-to-microbiome pathway in 247 children](../assets/interactive/ch17-microbiome-b2.png)

</iframe>

Extending Fisher's variance partitioning to microbial composition via b² contrasts the 0–7% microbiome estimate for ASD diagnosis against 40–64% for dietary patterns and stool consistency across 247 children, placing gut microbial shifts downstream of host genetics, sensory preferences, and selective eating.

---

## Familial Confounding and Additive Factors—Acetaminophen and Autism

Let's look at a different kind of question. Does taking acetaminophen (Tylenol) during pregnancy increase the risk of autism or ADHD in children?

This question matters because acetaminophen is one of the most commonly used medications during pregnancy. It's generally considered safe for pain and fever. But over the past decade, some studies have suggested a link between prenatal acetaminophen use and neurodevelopmental disorders. Understandably, this has worried a lot of pregnant people.

Ahlqvist et al. (2024) tackled this question using a massive dataset: **2.48 million children born in Sweden**. They had access to detailed records of medication use during pregnancy and diagnoses of autism and ADHD in childhood.

### What They Found at First

When the researchers ran a standard population-level analysis, they found a weak association. Children whose mothers used acetaminophen during pregnancy had a slightly higher risk of autism and ADHD—about 5–7% higher (hazard ratio ≈ 1.05–1.07).

At first glance, this looks concerning. But here's where variance partitioning comes in.

### The Sibling-Control Analysis

Ahlqvist and colleagues did something clever: they performed a **sibling-control analysis** comparing **siblings born to the same parents**. In some families, the mother took acetaminophen during one pregnancy but not another. By comparing those siblings, the researchers could control for the factors that both pregnancies share—the mother's own genetics, long-term parental health, socioeconomic status, home environment, and so on.

When they ran this sibling-control analysis, the association completely disappeared. The hazard ratio dropped to about **1.0** for all outcomes—autism, ADHD, and intellectual disability. There was no evidence of a link.

### What This Means

The initial association wasn't due to acetaminophen causing neurodevelopmental problems. It was due to **familial confounding**—shared factors within families that influence both medication use and child outcomes.

Think about it: which families are more likely to use acetaminophen during pregnancy? Maybe families where the mother has more health problems, or more stress, or different health-seeking behaviors. Those same factors might also affect the child's neurodevelopment, either through genetics or through the prenatal environment (**Figure 17-3a**).

Here's the chain of hidden causation:
- Shared family factors → both acetaminophen use and child neurodevelopment

The acetaminophen isn't causing autism. It's just correlated with autism because both are influenced by the same underlying family-level factors.

By comparing siblings, the researchers effectively controlled for **shared family factors**: the mother's genotype, the home, and everything else the two pregnancies have in common. The control for genetics is only partial. Full siblings share about 50% of their DNA, so they still differ in the other half. What's left are the things that differ between siblings, including the **unique environment** of each pregnancy.

<iframe src="../assets/interactive/ch17-sibling-control.html" title="Interactive population versus sibling-control comparison in the Ahlqvist et al. 2024 acetaminophen study" loading="lazy" style="display:block;width:100%;height:586px;margin:1.5em 0 1em;border:0">

![Hazard ratio intervals for prenatal acetaminophen exposure dropping from population estimates of 1.05 and 1.07 to sibling-control estimates of 0.98](../assets/interactive/ch17-sibling-control.png)

</iframe>

Contrasting unpartitioned population hazard ratios (1.05 for autism and 1.07 for ADHD across 2.48 million Swedish children) against within-family sibling controls (0.98 for both outcomes across 1,773,747 siblings) isolates familial confounding from pregnancy-specific exposure.

And the effect of acetaminophen in that comparison? Close to zero.

<iframe src="../assets/animations/sibling-comparison.html" title="Comparing siblings removes the effect of a shared family background" loading="lazy" style="display:block;width:100%;height:558px;margin:1.5em 0 1em;border:0">

![Comparing siblings removes the effect of a shared family background](../assets/animations/sibling-comparison.png)

</iframe>

The animation shows why this works, using 48 simulated families. The teal homes have a family background that makes both acetaminophen use and autism more common, and the drug itself does nothing. Sorting all the children by drug use puts more children from teal homes in the exposed group, so autism looks more common there (25% versus 16%) (**Figure 17-3b**). In the 16 families where only one pregnancy was exposed, both siblings come from the same home, and the rates are equal (25% and 25%) (**Figure 17-3c**). The simulated difference is much larger than the real one: in the Swedish data the hazard ratio for autism was 1.05 (95% CI 1.02–1.08) across the population and 0.98 (0.93–1.04) between siblings (**Figure 17-3d**).

![A teal house with arrows to a capsule and a child, two groups of people, sixteen houses with two children each, and four hazard ratios with confidence intervals](../assets/figures/ch17_fig03_siblings.png)

**Figure 17-3. All children compared, and siblings compared.** (a) A family background can make both acetaminophen use and autism more common. (b) The 96 children of 48 simulated families. The drug has no effect in this simulation. Teal children come from families with the background in (a), and purple outlines mark an autism diagnosis. (c) The 16 simulated families in which only one pregnancy was exposed (capsule). Teal homes have the background. (d) Hazard ratios with 95% confidence intervals across 2.48 million children (filled circles) and between siblings (open circles). A ratio of 1 (dashed line) means no difference. Data for (d): Ahlqvist et al. (2024).

### Connecting This to Fisher's Model

This is a textbook example of variance partitioning in action. Remember Fisher's equation:

**VP = VA + VD + VI + VEnvironment**

In the population-level analysis, acetaminophen use was confounded with additive genetic factors (part of VA) and shared environment (part of VEnvironment). The association looked real because all these factors were tangled together.

In the sibling-control analysis, the researchers effectively subtracted out the shared environment and the genetic background that siblings have in common (**Figure 17-4a,b**). The genetic differences between siblings remained, so VA was not removed completely. Acetaminophen use during one specific pregnancy is part of the unique environment, and its estimated effect was close to zero (**Figure 17-4c**).

![A house with a mother and two children, chromosomes of two siblings with half of their length shared, and two bars in which some parts are empty for siblings](../assets/figures/ch17_fig04_shared.png)

**Figure 17-4. Differences that remain between siblings.** (a) Two siblings have the same mother and home, but only one pregnancy was exposed to acetaminophen (capsule). (b) Four simulated chromosome pairs of each of two full siblings. Blue parts were inherited from the same parental chromosome. (c) Sources of differences among all children and between siblings. Dashed parts are the same in both siblings and drop out of the comparison. About half of the genetic differences and the unique environment remain, and the unique environment includes acetaminophen use in one pregnancy. The sizes of the parts are illustrative.

This demonstrates why **additive variance (VA)** matters so much in real-world research. Additive effects explain why family members resemble each other, and they can create spurious associations in observational studies. If you don't account for shared familial factors, you can easily mistake correlation for causation.

---

## Connecting the Two Examples

Let's step back and see what these two studies have in common (**Figure 17-2**, **Figure 17-3**).

Yap et al. (2021) focused on the microbiome and behavioral mediation. They asked: Does the gut microbiome explain autism? Their approach was to partition variance using b² (the microbiome analog of heritability). They found that the apparent ASD–microbiome link was really a story about diet and behavior. The microbiome reflects dietary patterns, which in turn reflect autism-related eating behaviors. Once you account for behavior, the direct microbiome effect on autism vanishes.

Ahlqvist et al. (2024) focused on prenatal drug exposure and familial confounding. They asked: Does acetaminophen cause autism? Their approach was a sibling-control analysis, which partitions variance into shared family factors versus unique environmental effects. They found that the apparent Tylenol–ASD link was really a story about shared family characteristics. Once you compare siblings (controlling for shared family factors), the acetaminophen effect vanishes.

Despite studying completely different questions, both studies followed the same logic:
1. Observe an association in the population.
2. Partition variance to separate different sources of variation.
3. Discover that the association is driven by confounding factors, not direct causation.

In the Yap study, the confounding factor was **behavior** (selective eating). In the Ahlqvist study, the confounding factor was **shared family background** (genes and environment). But the principle is the same: don't assume correlation means causation until you've partitioned the variance.

Here's a side-by-side comparison:

**Yap et al. (2021)**: They studied the microbiome and behavioral mediation. Their approach used variance partitioning with b² (microbiome analog of heritability). The key finding was that the ASD–microbiome link was explained by diet and behavior, not direct microbial effects. The broader lesson: environmental variation (microbiome) can reflect behavior and gene-by-environment interactions, not causation.

**Ahlqvist et al. (2024)**: They studied prenatal drug exposure and familial confounding. Their approach used sibling-control analysis (within-family adjustment). The key finding was that the Tylenol–ASD link was explained by shared family factors, not the drug itself. The broader lesson: shared family factors must be accounted for to reveal true environmental effects.

Both studies show how **partitioning variance**—into additive, dominance, environmental, and behavioral components—helps answer complex biological questions. By properly accounting for shared influences and environmental interactions, researchers can distinguish genuine causal effects from correlations shaped by family background or behavior.

<iframe src="../assets/interactive/ch17-variance-framework.html" title="Interactive side-by-side synthesis of variance partitioning in Yap et al. 2021 and Ahlqvist et al. 2024" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![Parallel three-stage comparison linking observation, variance partitioning, and causal conclusion across both autism studies](../assets/interactive/ch17-variance-framework.png)

</iframe>

Placing both studies side by side across observation, partitioning, and conclusion shows that biological-layer b² modeling and within-family sibling controls implement the same Fisher decomposition principle before making causal claims.

---

## What We Learn from These Examples

Let's pull out the lessons that apply beyond these specific studies.

**Variance partitioning isn't limited to genetics.** Fisher's framework started with genes, but the logic applies to any biological or environmental variable. Yap's study shows you can partition variance between microbiome, diet, and behavior. The same approach could work for hormones, metabolites, or brain activity patterns. The key is to separate correlated factors and figure out which ones actually drive the trait.

**Apparent associations can disappear when you control for confounding factors.** Both studies found initial associations that looked real—microbiome differences in autistic kids, higher autism risk with Tylenol use. But once they partitioned variance properly, the associations vanished (**Figure 17-2**, **Figure 17-3**). This is a reminder to be skeptical of observational correlations, especially in complex traits.

**Distinguishing shared family factors from the unique environment is essential for causal inference.** If you don't account for shared family factors, both genetic and environmental, you'll mistake them for effects of the exposure you are studying. The sibling-control design is one powerful way to separate these components. Twin studies and polygenic scores are others.

**Understanding how variance is distributed across biological and social layers prevents misinterpretation.** Autism research is full of claims about potential causes—vaccines, diet, pollution, microbiome, you name it. Many of these claims come from studies that found correlations but didn't partition variance properly. When you do partition variance, such an association can shrink or disappear, as it did in both studies in this chapter.

**Fisher's framework remains a universal tool.** Whether you're studying genome, microbiome, or family-level effects, the logic is the same: VP = VA + VD + VI + VEnvironment. Partition the variance into components, model each one separately, and see which ones actually matter. More than 100 years after Fisher introduced this approach, it's still the gold standard for analyzing complex traits.

These real-world examples show why quantitative theory matters in clinical and epidemiological research. In Yap et al. (2021), the gut microbiome explained 0–7% of variance in ASD diagnosis (statistically indistinguishable from zero) yet 40–64% of variance in diet and stool consistency, demonstrating how behavioral mediation can create a convincing-looking microbial correlation. In Ahlqvist et al. (2024), a modest population-level association between prenatal acetaminophen exposure and ASD (HR = 1.05) vanished inside sibling-control models (HR = 0.98), revealing shared familial confounding rather than a drug effect. Both studies extend Fisher's variance-partitioning framework beyond genetics alone to separate correlation from causation. Whenever a headline claims that an environmental exposure causes a complex condition, the decisive questions are whether the study accounted for behavioral pathways and shared familial background. Having seen how variance partitioning quantifies aggregate genetic and environmental components, we turn in Chapter 18 to genome-wide association studies—the method that scans millions of variants to locate the specific regions of the genome contributing to complex traits.
