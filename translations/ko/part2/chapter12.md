# 12장. 인간 질환에서의 열성 allele

앞서 살펴본 우성 질환(dominant disorder)은 유전자 카피 하나만 손상되어도 문제가 발생합니다. 열성 질환(recessive disorder)은 다른 규칙을 따릅니다. Loss-of-function에 의한 상염색체 열성 질환이 나타나려면 **특정 locus**(genome상의 특정 위치 또는 영역)의 **두 allele**이 모두 손상되어야 합니다. 우리는 이배체(diploid) 생물이므로 일반적인 상염색체(autosome) 유전자의 카피를 어머니에게서 하나, 아버지에게서 하나씩 두 개 가지고 있습니다. 두 카피 모두 기능적 단백질을 만들지 못하면 세포가 의지할 예비 카피가 남지 않아 질환이 발생합니다.

여기서 핵심적인 특징이 있습니다. 손상된 카피를 하나만 지닌 사람, 즉 **보인자**(carrier)는 대개 완전히 건강합니다. 기능이 유지된 allele 하나만으로도 세포 기능을 정상적으로 유지할 만큼 충분한 단백질이 만들어지기 때문입니다. 이 때문에 열성 질환은 가족에게 뜻밖의 일로 다가오는 경우가 많습니다. 건강한 보인자 부모 두 사람이 만나 양쪽에서 손상된 allele을 물려받은 자녀가 질환을 보일 수 있습니다.

**전장 엑솜 시퀀싱**(whole-exome sequencing, WES)과 **전장 유전체 시퀀싱**(whole-genome sequencing, WGS) 같은 **차세대 시퀀싱**(next-generation sequencing, NGS) 기술은 열성 allele을 찾는 능력을 획기적으로 높였으며 특히 열성 allele이 잘 드러나는 집단에서 큰 성과를 거두었습니다. 친족 간 혼인이 문화적으로 흔한 영국 내 파키스탄계 및 방글라데시계 공동체 연구에서는 비근친 집단(outbred population)에서는 거의 검출하기 어려운 수백 건의 열성 질환 연관성이 밝혀졌습니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); [Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/); [Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

---

## Allele, genotype, variant

우리는 이배체이므로 일반적인 상염색체 locus에 어머니 유래 하나, 아버지 유래 하나로 두 개의 allele을 지닙니다. 가상의 유전자 X를 예로 들어 특정 locus에서 가능한 조합을 정리해 보겠습니다(아래 예시에서는 설명을 위해 reference allele이 정상 기능을 유지하고 alternate allele이 기능을 손상시킨다고 가정합니다).

**Reference allele 동형접합**(homozygous reference)은 두 allele이 모두 비교 기준으로 삼는 "표준" 서열인 reference genome과 일치하는 상태입니다. 이 genotype은 `ref/ref`(유전자 X의 경우 `Xref/Xref`)로 표기하며 대부분의 사람이 대부분의 locus에서 보이는 상태입니다.

**이형접합**(heterozygous)은 특정 locus의 두 allele이 서로 다른 상태로 biallelic locus에서는 흔히 한 allele이 reference 서열이고 다른 allele이 reference 서열과 다른 variant를 지닌 `ref/alt`(`Xref/Xalt`)로 표기합니다(여기서 "alt"는 alternate 또는 alternative를 뜻합니다). 병원성 열성 variant의 경우 기능이 유지된 카피 하나와 변형된 카피 하나를 지니므로 보인자 상태에 해당합니다.

**Alternate allele 동형접합**(homozygous alternate)은 두 allele이 모두 동일한 alternate allele을 지닌 상태(`alt/alt`, `Xalt/Xalt`)입니다. 그 variant가 단백질의 조기 번역 종결을 유발하는 nonsense mutation처럼 유전자 기능을 손상시킨다면 두 카피 모두 기능을 잃게 됩니다. 바로 이때 열성 질환이 나타납니다.

여기서 "variant"는 주로 DNA 염기 하나가 다른 염기로 바뀐 **single-nucleotide variant**(SNV)이거나 몇 개 염기의 작은 **insertion 또는 deletion**(indel)입니다. 구체적인 예를 살펴보겠습니다.

SNV의 경우 reference genome의 특정 위치에 염기 G가 있다고 가정해 봅시다. **Reference allele 동형접합** 개인은 두 염색체 모두에 G를 지닙니다(`G/G`). **이형접합** 개인은 한 염색체에 G를, 다른 염색체에 reference와 다른 염기인 T를 지닙니다(`G/T`). **Alternate allele 동형접합** 개인은 두 염색체 모두에 T를 지닙니다(`T/T`). 만약 이 T가 종결 코돈(stop codon)을 만드는 등 유전자 기능을 손상시킨다면 alternate allele 동형접합 개인은 양쪽 allele 모두에서 기능을 잃습니다(**그림12-1a**).

Indel의 경우 reference 서열이 ATG라고 가정해 봅시다. **Reference allele 동형접합** 개인은 `ATG/ATG`를 갖습니다. **이형접합** 개인은 한 염색체에 ATG를, 다른 염색체에 1염기 insertion이 일어난 ATGT를 지닐 수 있습니다(`ATG/ATGT`). **Alternate allele 동형접합** 개인은 `ATGT/ATGT`입니다. 추가된 T가 해독틀(reading frame)을 이동시켜 해당 위치 이후의 아미노산 서열을 바꾼다면 이제 두 allele 모두 정상적인 단백질을 생성하지 못하게 됩니다(**그림12-1b**).

![세 가지 genotype에서 염기 하나 또는 짧은 서열을 담은 유전자 copy 두 개와 정상 단백질의 양](../assets/figures/ch12_fig01_three_genotypes.png)

**그림 12-1. 한 위치의 세 가지 genotype.** (a) 막대 하나는 유전자 X의 copy 하나이며 파란색은 어머니, 노란색은 아버지에게서 온 것입니다. 이 예에서는 variant T(붉은색)가 유전자를 망가뜨립니다. 초록색 모양 하나는 제대로 일하는 단백질 하나이며 개수는 이해를 돕기 위한 예시입니다. (b) 더해진 T(붉은색)는 그 copy의 해독틀을 밀어냅니다.

### Biallelic variation

**Biallelic variation**(두 allele 모두에 영향을 미치는 변이)은 열성 질환의 핵심입니다. 이는 두 가지 방식으로 일어날 수 있습니다.

**동형접합**(homozygous): 정확히 같은 variant가 양쪽 allele에 모두 존재합니다(**그림12-2a**). 어머니와 아버지로부터 동일한 변이 allele을 물려받는 경우입니다. 부모가 친족 관계(근친혼)일수록 같은 조상의 mutation을 양쪽 모두 보유할 가능성이 높기 때문에 특히 흔합니다. 부모가 서로 육촌(second cousin)이거나 그보다 가까운 친족 관계인 참가자가 다수 포함된 영국 파키스탄계 성인 3,222명 연구에서 희귀 동형접합 loss-of-function variant(rare homozygous loss-of-function variant, rhLOF)의 94.9%가 두 상동염색체의 해당 DNA 구간이 최근의 공통 조상으로부터 유래한 **자가접합 구간**(autozygous segment) 안에서 발견되었습니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

**Compound heterozygous**: 서로 *다른* 두 variant가 각각 한쪽 allele에 놓여 둘 다 유전자를 손상시켜 **compound heterozygote**(서로 다른 두 변이 allele을 각각 한쪽씩 지닌 이형접합 개체)를 형성합니다(**그림12-2b**). 어머니에게서 variant A를, 아버지에게서 variant B를 물려받았는데 둘 다 유전자 기능을 상실시키는 경우입니다. 동형접합 variant가 주를 이루는 근친혼이 흔한 집단에서는 덜 흔하지만 비근친 집단에서 잘 나타납니다. 영국 파키스탄계 연구에서 rhLOF variant가 발견된 781개 유전자 중 167개에서는 아이슬란드 연구에서 이미 동형접합 또는 compound heterozygous LoF genotype이 보고되었으며 299개에서는 ExAC에서 보고된 바 있습니다(**그림12-2c**).

![건강한 보인자 부모와 질환이 있는 자녀로 이루어진 두 가족, 유전자 수를 나타낸 막대 세 개](../assets/figures/ch12_fig02_two_ways.png)

**그림 12-2. 두 copy를 모두 잃는 두 가지 방식.** 동그라미는 여성, 네모는 남성, 마름모는 자녀입니다. 반만 칠한 부모는 건강한 보인자입니다. 파란색 유전자 copy는 어머니, 노란색은 아버지에게서 온 것이며 옅은 색 copy에는 variant가 없습니다. (a) 부모가 같은 variant(붉은색)를 지닙니다. (b) 어머니와 아버지가 같은 유전자에 서로 다른 variant(붉은색과 보라색)를 지닙니다. 자녀에게는 온전한 copy가 없습니다. (c) 영국 파키스탄계 연구에서 희귀 동형접합 LoF variant가 발견된 유전자의 수입니다. 그중 299개는 ExAC에서, 167개는 아이슬란드에서도 LoF copy가 두 개인 사람이 보고되었습니다.

<iframe src="../assets/animations/carrier-parents.html" title="건강한 보인자 부모 사이에서 질환이 있는 자녀가 태어나는 과정" loading="lazy" style="display:block;width:100%;height:538px;margin:1.5em 0 1em;border:0">

![건강한 보인자 부모 사이에서 질환이 있는 자녀가 태어나는 과정](../assets/animations/carrier-parents.png)

</iframe>

이 애니메이션은 두 보인자 부모에서 유전자 X의 전달을 추적합니다. 부모 각자는 정상 카피를 하나 가지고 있으며 거기서 만들어지는 단백질만으로 충분합니다. 자녀는 부모 각자로부터 카피 하나씩을 물려받으므로 네 가지 조합이 가능하며 각각의 확률은 4분의 1입니다. 손상된 카피를 두 개 물려받은 자녀만 정상 단백질을 전혀 만들지 못합니다. 이 결과는 두 카피에 같은 variant가 있든(동형접합) 서로 다른 두 variant가 있든(compound heterozygous) 동일합니다.

이 장에서는 최근 열성 질환 발굴을 이끈 근친혼 가계가 많이 포함된 코호트(cohort)에서 더 흔히 관찰되는 동형접합 variant를 중심으로 논의합니다.

---

## 근친혼과 자가접합성

사촌(first cousin)이나 육촌(second cousin)처럼 가까운 친족 간의 혼인인 **근친혼**(consanguinity)은 동일한 조상 유래 allele을 부모 양쪽으로부터 물려받는 상태인 **자가접합성**(autozygosity)을 높여 열성 질환 발생 가능성을 크게 끌어올립니다. 이때 두 allele은 **공통 조상 유래 일치**(identity by descent, IBD) 관계에 있으며 이는 단순히 두 allele이 동일한 서열을 갖는 일반적인 동형접합성(homozygosity)과 구분됩니다.

왜 이것이 중요한지 살펴보겠습니다. 부모가 육촌 관계라고 가정해 봅시다. 두 사람은 증조부모 한 쌍을 공유합니다. 그 증조부모가 지녔던 희귀 mutation은 양쪽 가계를 따라 부모 각자에게 전달된 뒤 자녀에게 함께 전해져 동일한 변이 allele 두 카피를 만들 가능성이 상당합니다(**그림12-3a**). 양쪽 집안에서 똑같이 고장 난 도구를 하나씩 물려받는 셈입니다.

![다섯 세대의 가계도에서 점점 짧아지는 진한 염색체 구간과 붉은 네모가 하나씩 든 격자 두 개](../assets/figures/ch12_fig03_shared_ancestor.png)

**그림 12-3. 부모 양쪽을 거쳐 온 조상의 한 구간.** (a) 염색체의 진한 부분은 부모의 증조부 한 사람에게서 온 것이고 붉은색은 그 위에 있는 rare variant입니다. 반만 칠한 기호는 건강한 보인자이고 두 줄은 친족인 부모를 잇습니다. 마름모는 질환이 있는 자녀입니다. 이 구간은 세대마다 재조합으로 짧아집니다. 자녀는 이 구간을 양쪽에서 받으며 두 copy가 겹치는 부분(노란 틀)이 자가접합 구간입니다. 위치는 가상의 예입니다. (b) 한 위치에서 자녀가 같은 조상의 DNA를 두 copy 지닐 확률입니다.

<iframe src="../assets/animations/autozygous-segment.html" title="조상의 염색체 한 조각이 양쪽 부모를 거쳐 자녀에게 도달하는 과정" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![조상의 염색체 한 조각이 양쪽 부모를 거쳐 자녀에게 도달하는 과정](../assets/animations/autozygous-segment.png)

</iframe>

이 애니메이션은 그러한 가계에서 염색체 하나가 전해지는 과정을 보여 줍니다. 세대마다 재조합(recombination)이 일어나 증조부에게서 온 조각이 짧아지지만 rare variant T는 그 조각 위에 남아 있습니다. 육촌인 두 부모가 이 조각을 모두 자녀에게 물려주면 자녀의 두 염색체는 겹치는 구간 전체의 모든 위치에서 일치합니다. 이 겹침 영역이 바로 자가접합 구간입니다. 임의의 한 위치에서 육촌 사이 자녀가 같은 조상 유래 copy 두 개를 가질 확률은 64분의 1이며 사촌 사이 자녀에서는 16분의 1입니다(**그림12-3b**).

이 효과는 영국 내 파키스탄계 및 방글라데시계 공동체에서 특히 두드러집니다. 이 공동체를 기반으로 한 Genes & Health 코호트에서는 참가자의 약 32%가 부모가 서로 육촌이거나 그보다 가까운 친족 관계인 사람들입니다([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). 파키스탄계 성인 3,222명 연구에서는 genome의 단백질 코딩 영역(coding genome) 중 평균 5.6%가 자가접합 상태(두 염색체가 공통 조상 유래 일치)였으며 이는 자가접합성이 거의 나타나지 않는 비근친 유럽 집단보다 훨씬 높은 수치입니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); **그림12-4**, **그림12-5**).

![두 copy에 진한 구간이 있는 1번부터 22번까지의 염색체 쌍과 네모 100개로 된 격자 두 개](../assets/figures/ch12_fig04_segments.png)

**그림 12-4. Genome 속 자가접합 구간.** (a) 상염색체의 5.6%(연구의 평균값)가 자가접합 구간(진한 색)인 가상의 한 사람입니다. 이 구간에서는 두 copy가 공통 조상 유래로 일치합니다. 염색체 길이는 실제 비율입니다. (b) 이 구간은 단백질 코딩 영역의 5.6%에 그치지만 희귀 동형접합 LoF variant의 94.9%가 여기에 있습니다. 네모 하나는 1%입니다. (b)의 자료: Narasimhan et al. (2016).

![영국 파키스탄계 성인의 자가접합 구간 길이와 개수 및 희귀 동형접합 loss-of-function variant](../assets/figures/Narasimhan2016-Science-Fig1.jpeg)

**그림 12-5. 영국 파키스탄계 성인의 자가접합성과 희귀 동형접합 loss-of-function variant(rhLOF).** (A) 영국 파키스탄계 참가자(파란색 원)와 1000 Genomes Project의 유럽인(주황색 점, CEU 집단) 사이에서 자가접합 구간의 평균 길이와 개수를 비교한 그래프입니다. 파키스탄계 개인 다수가 평균 5–10 Mb 길이의 구간을 30개 이상 지니는 반면 유럽인은 거의 지니지 않습니다. (B) 자가접합 genome 비율 구간별 개인 수(파란색 막대, 0–0.12)와 개인당 평균 rhLOF genotype 수(주황색 원, 오른쪽 축)로 자가접합성이 6%일 때 ~0.4개에서 10%일 때 ~0.6개로 증가합니다. (C) 781개 유전자에 걸친 1,111개 rhLOF genotype을 allele 빈도와 접합 상태(zygosity), 예측된 단백질 수준의 영향(frameshift, stop gained, splice donor/acceptor), 전사산물 완전성(transcript completeness, 완전형과 부분형)별로 분류한 결과입니다. Source: Narasimhan, V. M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. *Science*, 352(6284):aac8624 ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). License: CC BY 4.0.

그 결과는 어땠을까요? 이 3,222명은 전체적으로 781개 유전자에 걸쳐 1,111개의 희귀 동형접합 LoF genotype을 보유했습니다. 동형접합 knockout이 극도로 드문 비근친 집단에서는 거의 얻기 힘든 정보, 즉 완전히 knockout되었을 때 질환을 일으키는 유전자가 무엇인지를 드러내므로 유전학자에게는 보물창고나 다름없습니다.

영국 파키스탄계 및 방글라데시계 44,190명을 대상으로 한 더 큰 규모의 연구에서는 898개 질환을 검정하여 185개 유전적 연관 영역(loci)에서 가산적 모형(additive model)보다 열성 모형(recessive model)에서 더 강하게 나타나는 genome-wide significance(genome 전체의 다중 검정을 고려한 통계적 유의성)를 충족하는 연관성을 발견했습니다(**그림12-6**). 이 코호트의 높은 자가접합성 덕분에 연관성의 40% 이상이 새롭게 밝혀진 결과였습니다([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

![영국 파키스탄계 및 방글라데시계 성인 44,190명에서 확인된 열성 질환 연관 locus 185개의 Manhattan plot과 열성 대 가산적 비교](../assets/figures/Heng2025-AJHG-Fig1.jpg)

**그림 12-6. 영국 파키스탄계 및 방글라데시계 성인에서 나타난 열성 질환 연관성의 genome 전반의 분포 양상.** (A) 전자의무기록(electronic health record, EHR)을 기반으로 정의된 898개 질환에 대한 열성 연관 검정의 Manhattan plot으로 염색체 위치에 따른 연관 검정의 통계적 유의성(−log₁₀ p-value)을 나타냅니다. 점선은 genome-wide significance(GWS, p < 5 × 10⁻⁸), 5% false discovery rate(FDR5, p < 3.7 × 10⁻⁸), Bonferroni correction 기준선(p < 5.5 × 10⁻¹²)을 표시합니다. 파란색 점은 가산적 모형보다 열성 모형에서 더 강한 근거를 보이는 genome-wide significance를 충족한 variant이며 대표 variant(lead variant)는 마름모로 표시했습니다. 염색체 2, 11, 22번에는 Bonferroni 유의 군집 세 곳이 표기되어 있습니다. (B, C) 통계적으로 유의한 연관 영역에서 열성 모형과 가산적 모형의 −log₁₀ p-value 및 효과 크기(effect size, beta) 비교입니다. Source: Heng, T. H. et al. (2025). Widespread recessive effects on common diseases in a cohort of 44,000 British Pakistanis and Bangladeshis with high autozygosity. *American Journal of Human Genetics* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). License: CC BY 4.0.

---

## 인간 가계도에서의 열성 유전 양상

여섯 근친혼 가계(NG26, NG30, NG190, NG294, NG339, NG537)의 *WDR62* mutation을 분석한 가계도(pedigree)와 시퀀싱 크로마토그램(sequencing chromatogram)은 전형적인 상염색체 열성 유전(autosomal recessive inheritance)을 잘 보여 줍니다([Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/), 그림 2). 각 크로마토그램은 변이 allele의 서열을 reference 서열과 비교하여 frameshift(V1402GfsX12 등), nonsense mutation(E526X, Q470X), missense variant(W224S, E526K), 작은 deletion(G1280AfsX21) 등 다양한 mutation 유형이 서로 다른 가계에서 독립적으로 발생했음을 드러냅니다(**그림12-7a**). 이는 유전적 이질성(genetic heterogeneity)의 한 유형인 allelic heterogeneity, 즉 같은 유전자의 서로 다른 mutation이 같은 질환을 일으킬 수 있음을 보여 줍니다. 환자들은 모두 각 가계의 mutation에 대해 동형접합이며 이는 근친혼이 부모 양쪽으로부터 동일한 열성 allele을 물려받을 가능성을 높인다는 사실과 일치합니다.

![mutation 여섯 개를 표시한 단백질, 주름진 큰 뇌와 매끈한 작은 뇌, 그 옆의 분열하는 세포](../assets/figures/ch12_fig07_wdr62.png)

**그림 12-7. *WDR62* loss-of-function과 뇌 발달.** (a) 본문에 나온 mutation 여섯 개를 아미노산 1,523개로 된 단백질 위에 표시했습니다. X는 종결 코돈, fs는 frameshift를 뜻합니다. (b) 신경 전구 세포가 여러 번 분열하여 크고 주름진 뇌를 만듭니다. (c) WDR62가 제대로 일하지 못하면 세포가 충분히 분열하지 못합니다(갈라지지 않은 선은 일어나지 않은 분열입니다). 뇌가 작고 표면이 매끈해질 수 있습니다. 세포 수는 예시이고 뇌는 모식도입니다.

---

## 멘델 질환과 복합 질환에서의 열성 allele

전통적으로 열성 질환이라 하면 뚜렷한 표현형(phenotype)과 명확한 유전 양상을 보이는 단일 유전자 질환(single-gene condition)인 **멘델 질환**(Mendelian disease)을 떠올립니다. 낭포성 섬유증(cystic fibrosis), 겸상적혈구병(sickle cell disease), 테이-삭스병(Tay-Sachs disease)이 고전적인 예입니다. 유전자 두 카피가 모두 망가지면 높은 침투도(penetrance)로 질환이 나타나 해당 genotype을 가진 거의 모든 사람에게 증상이 생깁니다.

그러나 NGS 연구는 열성 allele이 고혈압, 당뇨병, 간 질환처럼 여러 유전자와 환경 요인이 함께 작용하는 **복합 질환**(complex disease)에도 기여한다는 사실을 밝혀냈습니다. 효과는 더 미묘하지만 분명히 존재하며 임상적으로도 중요합니다.

### 멘델 질환

명확한 사례는 여러 근친혼 가계에서 WES로 *WDR62* 유전자의 동형접합 열성 mutation을 규명한 연구입니다. 환자들은 소두증(microcephaly, 비정상적으로 작은 머리), 뇌회비대증(pachygyria, 비정상적으로 두껍고 단순해진 대뇌 주름), 무뇌회증(lissencephaly, 정상 주름이 없는 매끈한 뇌) 같은 중증 뇌 기형을 보였습니다([Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/)).

한 가계에서는 frameshift를 일으키는 4 bp deletion이, 다른 가계에서는 nonsense mutation이, 또 다른 가계에서는 missense variant가 발견되는 등 mutation 유형은 다양했지만 모두 *WDR62* 기능을 손상시켰습니다. WDR62 단백질은 분열하여 발달 중인 뇌를 형성하는 신경 전구 세포(neural progenitor cell)에 필수적입니다. 기능적 WDR62 단백질이 없으면 이 세포들이 제대로 증식하지 못해 환아에게 보이는 심각한 구조적 결함이 생깁니다(**그림12-7b,c**). 근친혼 가계도에서 확인된 이 mutation들의 동형접합 상태와 질환의 분리 양상은 상염색체 열성 유전을 강하게 뒷받침했습니다.

### 복합 질환

영국 파키스탄계 및 방글라데시계 44,190명 코호트는 한층 놀라운 사실을 드러냈습니다. 흔한 질환과 열성 연관성을 보이는 185개 연관 영역(loci)을 찾아낸 것입니다. 이들은 극적인 멘델 질환이 아니라 흔히 발생하는 질환입니다([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

예를 들어 *SGLT4*의 missense variant(rs61746559)는 고혈압에 대한 보호 효과를 보였습니다. 이 variant를 동형접합으로 지닌 사람은 고혈압 오즈(odds)가 80% 낮았습니다(odds ratio = 0.2, p = 3 × 10⁻⁸, **그림12-8a**). 흔한 질환으로서는 매우 큰 효과 크기입니다. 한 가지 가능한 설명은 이 variant가 신장의 나트륨-포도당 수송체(sodium-glucose transporter) 기능을 약화시켜 혈압을 조절하는 레닌-안지오텐신-알도스테론계(renin-angiotensin-aldosterone system)에 영향을 미친다는 것이지만 아직 직접 검증되지는 않았습니다.

또 다른 사례로 *PNPLA3*의 인트론 variant(intronic variant, rs66812091)는 비알코올성 지방간 질환(non-alcoholic fatty liver disease, NAFLD)과 강한 연관성을 보였습니다(odds ratio = 1.3, 열성 p = 2 × 10⁻¹², **그림12-8b**). *PNPLA3*는 간에서 지방 대사에 관여합니다. 이 연관성은 기존의 가산적 모형 연구에서 이미 알려져 있었으며 가산적 모형에서도 강한 연관 신호가 관찰되었지만(이 코호트의 가산적 p = 2 × 10⁻¹¹) 열성 모형을 이용한 검정은 질환 위험의 증가가 주로 해당 variant에 대해 동형접합인 사람에게 나타난다는 근거를 더해 주었습니다.

이 발견들은 열성 allele이 상대적으로 작은 효과를 통해 복합 형질(complex trait)에도 영향을 미칠 수 있음을 보여 줍니다. 대개 가산적 유전 모형을 가정하는 전통적인 **전장 유전체 연관 분석**(genome-wide association study, GWAS)은 이러한 열성 연관성을 놓치기 쉽습니다. 이 코호트에서도 185개 연관 영역 중 152개는 가산적 검정에서 genome-wide significance에 도달하지 못했습니다(**그림12-8c–e**). 열성 효과를 직접 검정한 뒤에야 모습을 드러냈으며 높은 자가접합성으로 동형접합자가 더 많이 생기는 집단에서 훨씬 쉽게 포착되었습니다.

![신장과 간 옆의 오즈 막대, copy가 0, 1, 2개일 때의 위험을 나타낸 두 양상, 연관 영역 185개의 격자](../assets/figures/ch12_fig08_recessive_effects.png)

**그림 12-8. 흔한 질환에 미치는 열성 효과.** (a, b) Variant를 두 copy 지닌 사람의 질환 오즈를 나머지 모든 사람과 비교했습니다. *SGLT4* variant가 두 copy이면 고혈압 오즈가 낮아지고 *PNPLA3* variant가 두 copy이면 비알코올성 지방간 질환의 오즈가 높아집니다. (c) 가산적 효과에서는 copy(붉은색)가 하나 늘 때마다 위험이 같은 만큼 커집니다. (d) 열성 효과에서는 copy가 두 개일 때만 위험이 달라집니다. (c)와 (d)의 막대는 개념을 나타낸 예시입니다. (e) 네모 하나는 연관 영역 하나입니다. 열성 연관 영역 185개 중 152개(붉은색)는 가산적 검정에서 genome-wide significance에 이르지 못했고 나머지 33개(파란색)는 이르렀습니다. (a), (b), (e)의 자료: Heng et al. (2025).

---

## 집단유전학과 선택

열성 allele, 특히 해로운 열성 allele은 동형접합 상태가 될 때 집단유전학(population genetics) 관점에서 **자연선택**(natural selection)에 직면합니다. 열성 mutation이 중증 질환이나 사망을 일으키면 그 동형접합자는 생존해 번식하지 못하므로 해당 allele이 유전자 풀(gene pool)에서 제거됩니다. 그러나 집단에서 희귀 열성 allele의 copy는 대부분 건강한 보인자에게 있습니다(**그림12-9a**). 이 때문에 정말로 유해한 열성 allele은 근친혼이 흔한 집단에서도 드문 상태를 유지합니다.

![옅은 붉은색 36명과 붉은색 두 명이 섞인 200명, 50세대에 걸친 손상된 copy의 비율을 나타낸 곡선 두 개](../assets/figures/ch12_fig09_hidden.png)

**그림 12-9. 건강한 보인자에게 숨어 있는 손상된 copy.** (a) 한 유전자의 copy 가운데 10%가 손상된 집단입니다. 옅은 붉은색은 손상된 copy가 하나인 건강한 사람입니다. 붉은색 두 명은 손상된 copy가 두 개씩이고 회색은 하나도 없는 사람입니다. (b) 질환이 있는 사람이 자녀를 전혀 두지 않을 때 손상된 copy의 비율을 계산한 값입니다. 우성 allele(남색)은 한 세대 만에 사라집니다. 열성 allele(붉은색)은 10세대 동안 10%에서 5%로 줄고 그 뒤로는 더 느리게 줄어듭니다.

<iframe src="../assets/animations/hidden-in-carriers.html" title="열성 allele이 건강한 보인자 안에 숨어 자연선택을 피하는 과정" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![열성 allele이 건강한 보인자 안에 숨어 자연선택을 피하는 과정](../assets/animations/hidden-in-carriers.png)

</iframe>

이형접합자의 적합도에는 영향을 미치지 않는 완전 열성 allele을 가정하면 자연선택은 손상된 카피 두 개를 지닌 사람에게만 작용하므로 매우 느리게 진행됩니다(**그림12-9b**). 이 애니메이션은 손상된 카피가 전체 카피의 10%를 차지하는 200명의 시뮬레이션 집단에서 시작합니다. 총 40개의 손상된 카피 중 36개는 건강한 보인자 안에 있고 단 4개만 두 카피를 모두 가진 사람에게 들어 있습니다. 손상된 카피를 두 개 가진 사람이 단 한 명도 자손을 남기지 못하더라도 10세대 동안 allele 빈도는 10%에서 5%로 줄어드는 데 그칩니다. 빈도가 낮아질수록 두 카피가 한 사람 안에서 만나는 일이 더 드물어지므로 선택이 이를 제거하는 속도는 한층 더 느려집니다.

![희귀 동형접합 loss-of-function variant에 대한 정화 선택과 recessive lethal-equivalent load 추정치](../assets/figures/Narasimhan2016-Science-Fig2.jpeg)

**그림 12-10. 열성 loss-of-function variant에 대한 자연선택.** (A) 자가접합 영역은 비자가접합 영역보다 단위 genome 길이당 LoF variant를 유의하게 적게 보유하는 반면(p = 2 × 10⁻¹⁶) synonymous variant는 차이가 없어(p = 0.71) 기술적 오류가 아닌 정화 선택(purifying selection)이 작용함을 확인해 줍니다. (B) 16,708개 희귀 LoF variant 중 최소 한 명의 동형접합자가 관찰된 variant는 842개(주황색 원)에 그쳤으며 이는 allele 빈도를 맞춘 synonymous variant에서 기대되는 975.5개(파란색 분포)보다 13.7% 적은 수치입니다. (C) 개인당 recessive lethal equivalent(여러 유해 allele의 효과를 치사 allele에 해당하는 효과로 환산한 값) 추정치를 rhLOF subsampling을 이용한 추정(~1.6개, 주황색), 역학적 영아 사망률 자료(~0.5–2개, 파란색), 후터라이트 가계도 자료(~0.6개, 초록색) 사이에서 비교한 결과입니다. (D) 유럽인(CEU)과 비교한 집단별 derived LoF allele의 상대적 burden(Rxy)으로 영국 파키스탄계 참가자(BB)에서 소폭 감소하고 핀란드인(FIN)에서 더 크게 감소하며 유의한 차이는 주황색으로 표시했습니다. Source: Narasimhan, V. M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. *Science*, 352(6284):aac8624 ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). License: CC BY 4.0.

파키스탄계 연구는 희귀 LoF variant를 allele 빈도가 일치하도록 선정한 synonymous variant와 비교해 이 효과를 정량화했습니다(**그림12-10**). 그 결과 최소 한 명의 동형접합자가 관찰된 LoF variant 수가 기대치보다 13.7% 적었습니다(**그림12-11a**). 사라진 동형접합자들에게는 무슨 일이 일어났을까요? 배아 또는 태아의 사망으로 이어져 성인기까지 도달해 연구에 포함되지 못했을 가능성이 큽니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

이 기대치 대비 감소를 모형화해 연구진은 사람마다 평균 약 1.6개의 recessive lethal-equivalent LoF variant를 보유한다고 추정했습니다. 이는 동형접합 상태가 될 때 출생 전 사망이나 번식을 막는 중증 질환을 일으키는 mutation입니다. 이러한 variant가 동형접합으로 만나기 쉬운 근친혼이 흔한 집단에서는 이 "유전적 부하(genetic load)"가 유산과 영아 사망률 증가로 나타납니다.

그러나 여기에 중요한 예외도 있습니다. 모든 열성 knockout이 해로운 것은 아닙니다. 같은 연구에서는 감수분열 재조합(meiotic recombination, 정자와 난자 형성 시 염색체가 구간을 교환하는 과정)에 관여하는 *PRDM9* 유전자의 LoF mutation을 동형접합으로 지닌 건강한 어머니가 발견되었습니다. *Prdm9* 기능이 완전히 상실된 생쥐(*Prdm9*-null mice)는 암수 모두 불임이지만 이 여성은 세 명의 건강한 자녀를 두었습니다(**그림12-11b**). 이는 인간에서 *PRDM9* 기능의 완전한 상실이 반드시 불임이나 뚜렷한 건강 이상으로 이어지는 것은 아님을 보여 줍니다.

이는 loss of function이 자동으로 질환을 뜻하지는 않는다는 사실을 알려 줍니다. 일부 유전자는 뚜렷한 유해 표현형을 보이지 않거나 기능을 보완할 수 있는 다른 유전자 또는 경로를 갖추었거나 특정 맥락에서만 중요합니다. 종합하면 자가접합 및 compound heterozygous 방식의 biallelic inheritance는 배아 치사(embryonic lethality)부터 뚜렷한 유해 효과가 없는 knockout과 보호 효과를 보이는 allele에 이르는 넓은 표현형 스펙트럼을 아우릅니다.

![마지막 두 줄이 비어 있는 네모 975개의 격자, 자녀 세 명을 둔 여성, 새끼가 없는 생쥐](../assets/figures/ch12_fig11_missing.png)

**그림 12-11. 사라진 knockout과 해롭지 않은 knockout.** (a) 네모 하나는 연구에서 동형접합 성인이 한 명 이상 있어야 할 희귀 LoF variant 하나입니다. 842개(남색)에서는 그런 성인이 발견되었습니다. 약 133개(붉은 테두리), 곧 13.7%에서는 아무도 없었으며 많은 경우 출생 전이나 어린 시기에 사망했기 때문으로 보입니다. (b) *PRDM9*의 두 copy를 모두 잃은 경우입니다. 이 여성은 건강한 자녀 세 명을 두었지만 생쥐는 암수 모두 불임입니다(점선 모양은 태어나지 않은 새끼를 뜻합니다). 자료: Narasimhan et al. (2016).

희귀 열성 allele copy의 대부분은 건강한 보인자 안에 안전하게 숨어 있기 때문에 정화 선택은 우성 mutation보다 열성 mutation을 훨씬 느리게 제거합니다. 그럼에도 성인 집단에서 동형접합자가 관찰된 희귀 LoF variant 수의 기대치 대비 13.7% 감소(1인당 ~1.6개 lethal equivalent)라는 측정 가능한 흔적을 남깁니다. 유전적, 인구학적으로 다양하고 자가접합성이 높은 코호트를 연구하면 biallelic variation이 나타내는 광범위한 표현형 효과를 확인할 수 있습니다. 여기에는 멘델 유전 양상을 보이는 중증 기형(*WDR62*)과 가산적 GWAS에서 상당수가 검출되지 않았던 흔한 질환과 열성 연관성을 보이는 185개 locus(*PNPLA3*)부터 뚜렷한 유해 표현형이 관찰되지 않은 knockout(*PRDM9*), 그리고 *PCSK9*과 더불어 새로운 치료 표적(therapeutic target)의 가능성을 제시하는 보호 효과를 보이는 missense variant(*SGLT4* rs61746559)까지 포함됩니다. 그러나 지금까지 살펴본 우성 및 열성 사례는 주로 단일 염기 치환(single-base substitution)과 작은 indel에 초점을 맞췄습니다. 13장에서는 염색체의 넓은 구간 전체를 재편하는 대규모 구조 재배열(large-scale structural rearrangement)과 불안정한 tandem repeat로 시야를 넓힙니다.

