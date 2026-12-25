# 12장. 인간 질환에서의 열성 allele

앞서 살펴본 우성 질환은 유전자 사본 하나만 손상되어도 문제가 발생합니다. 열성 질환은 다른 규칙을 따릅니다. 질환이 나타나려면 **한 유전자좌의 양쪽 allele**이 모두 손상되어야 합니다. 우리는 이배체 생물이므로 모든 상염색체 유전자의 사본을 어머니에게서 하나, 아버지에게서 하나씩 두 개 가지고 있습니다. 두 사본 모두 기능적 단백질을 만들지 못하면 세포가 의지할 예비 사본이 남지 않아 질환이 발생합니다.

여기서 핵심적인 특징이 있습니다. 손상된 사본을 하나만 지닌 사람, 즉 **보인자(carrier)**는 대개 완전히 건강합니다. 정상 작동하는 allele 하나만으로도 세포 기능을 정상적으로 유지할 만큼 충분한 단백질이 만들어지기 때문입니다. 이 때문에 열성 질환은 가족에게 뜻밖의 일로 다가오는 경우가 많습니다. 건강한 보인자 부모 두 사람이 만나 양쪽에서 손상된 allele을 물려받은 자녀가 질환을 보일 수 있습니다.

**전장 엑솜 시퀀싱(whole-exome sequencing, WES)**과 **전장 유전체 시퀀싱(whole-genome sequencing, WGS)** 같은 **차세대 시퀀싱(next-generation sequencing, NGS)** 기술은 열성 allele을 찾는 능력을 획기적으로 높였으며 특히 열성 allele이 잘 드러나는 집단에서 큰 성과를 거두었습니다. 친족 간 혼인이 문화적으로 흔한 영국 내 파키스탄계 및 방글라데시계 공동체 연구에서는 비근친 집단에서는 거의 검출하기 어려운 수백 건의 열성 질환 연관성이 밝혀졌습니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); [Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/); [Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

---

## Allele, genotype, variant

우리는 이배체이므로 모든 유전자좌에 어머니 유래 하나, 아버지 유래 하나로 두 개의 allele을 지닙니다. 가상의 유전자 X를 예로 들어 한 유전자좌에서 가능한 조합을 정리해 보겠습니다.

**기준 동형접합(homozygous reference)**은 두 allele이 모두 비교 기준으로 삼는 "표준" 서열인 참조 유전체(reference genome)와 일치하는 상태입니다. 이 genotype은 `ref/ref`(유전자 X의 경우 `Xref/Xref`)로 표기하며 대부분의 사람이 대부분의 유전자좌에서 보이는 상태입니다.

**이형접합(heterozygous)**은 한 allele은 기준 서열이고 다른 allele은 기준 서열과 달라진 variant를 지닌 상태입니다. 여기서 "alt"는 대체(alternative)를 뜻하며 `ref/alt`(`Xref/Xalt`)로 표기합니다. 정상 사본 하나와 변형된 사본 하나를 지니므로 열성 질환에서는 보인자 상태에 해당합니다.

**대체 동형접합(homozygous alternative)**은 두 allele이 모두 동일한 variant를 지닌 상태(`alt/alt`, `Xalt/Xalt`)입니다. 그 variant가 단백질을 절단하는 nonsense mutation처럼 유전자 기능을 망가뜨린다면 두 사본 모두의 기능을 잃게 됩니다. 바로 이때 열성 질환이 나타납니다.

여기서 "variant"는 주로 DNA 염기 하나가 다른 염기로 바뀐 **single-nucleotide variant(SNV)**이거나 몇 개 염기의 작은 **insertion 또는 deletion(indel)**입니다. 구체적인 예를 살펴보겠습니다.

SNV의 경우 참조 유전체의 특정 위치에 염기 G가 있다고 가정해 봅시다. **기준 동형접합** 개인은 두 염색체 모두에 G를 지닙니다(`G/G`). **이형접합** 개인은 한 염색체에 G를, 다른 염색체에 variant 염기인 T를 지닙니다(`G/T`). **대체 동형접합** 개인은 두 염색체 모두에 T를 지닙니다(`T/T`). 만약 이 T가 종결 코돈을 만드는 등 유전자 기능을 손상시킨다면 대체 동형접합 개인은 양쪽 allele 모두에서 기능을 잃습니다.

Indel의 경우 기준 서열이 ATG라고 가정해 봅시다. **기준 동형접합** 개인은 `ATG/ATG`를 갖습니다. **이형접합** 개인은 한 염색체에 ATG를, 다른 염색체에 1염기 insertion이 일어난 ATGT를 지닐 수 있습니다(`ATG/ATGT`). **대체 동형접합** 개인은 `ATGT/ATGT`입니다. 이 여분의 T가 해독틀을 밀어 하류 단백질 서열을 뒤섞는다면 이제 양쪽 allele 모두 무의미한 서열을 만들게 됩니다.

### 양쪽 allele(biallelic) 변이

두 allele 모두에 영향을 미치는 **양쪽 allele(biallelic) 변이**는 열성 질환의 핵심입니다. 이는 두 가지 방식으로 일어날 수 있습니다.

**동형접합(homozygous)**: 정확히 같은 variant가 양쪽 allele에 모두 존재합니다. 어머니와 아버지로부터 동일한 변이 allele을 물려받는 경우입니다. 부모가 친족 관계(근친혼)일수록 같은 조상의 mutation을 양쪽 모두 보유할 가능성이 높기 때문에 특히 흔합니다. 육촌(second cousin) 이하의 친족 부모를 둔 참가자가 다수 포함된 영국 파키스탄계 성인 3,222명 연구에서 희귀 동형접합 loss-of-function(rhLOF) variant의 94.9%가 최근 공통 조상으로부터 유래해 두 염색체가 동일한 DNA 구간인 **자가접합 구간(autozygous segment)** 안에서 발견되었습니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

**Compound heterozygous**: 서로 *다른* 두 variant가 각각 한쪽 allele에 놓여 둘 다 유전자를 손상시켜 **compound heterozygote(복합 이형접합체)**를 형성합니다. 어머니에게서 variant A를, 아버지에게서 variant B를 물려받았는데 둘 다 유전자 기능을 상실시키는 경우입니다. 동형접합 variant가 주를 이루는 근친혼 집단에서는 덜 흔하지만 비근친 집단에서 잘 나타납니다. 영국 파키스탄계 연구에서 rhLOF variant가 발견된 781개 유전자 중 167개는 아이슬란드에서 동형접합 또는 compound heterozygous LoF genotype으로 이미 보고되었고 299개는 ExAC에서 보고된 바 있습니다.

<iframe src="../assets/animations/carrier-parents.html" title="건강한 보인자 부모 사이에서 질환이 있는 자녀가 태어나는 과정" loading="lazy" style="display:block;width:100%;height:538px;margin:1.5em 0 1em;border:0">

![건강한 보인자 부모 사이에서 질환이 있는 자녀가 태어나는 과정](../assets/animations/carrier-parents.png)

</iframe>

이 애니메이션은 두 보인자 부모에서 유전자 X의 전달을 추적합니다. 부모 각자는 정상 사본을 하나 가지고 있으며 거기서 만들어지는 단백질만으로 충분합니다. 자녀는 부모 각자로부터 사본 하나씩을 물려받으므로 네 가지 조합이 가능하며 각각의 확률은 4분의 1입니다. 손상된 사본을 두 개 물려받은 자녀만 정상 단백질을 전혀 만들지 못합니다. 이 결과는 두 사본에 같은 variant가 있든(동형접합) 서로 다른 두 variant가 있든(compound heterozygous) 동일합니다.

이 장에서는 최근 열성 질환 발굴을 이끈 근친혼 코호트에서 더 흔히 관찰되는 동형접합 variant를 중심으로 논의합니다.

---

## 근친혼과 자가접합성

사촌(first cousin)이나 육촌(second cousin)처럼 가까운 친족 간의 혼인인 **근친혼(consanguinity)**은 최근 공통 조상으로부터 **공통 조상 유래 일치(identity by descent, IBD)**로 두 염색체가 동일한 genome 영역, 즉 **자가접합성(autozygosity)**을 높여 열성 질환 발생 가능성을 크게 끌어올립니다(이는 임의의 원인으로 두 allele이 같은 일반적인 동형접합성(homozygosity)과 구분됩니다).

왜 이것이 중요한지 살펴보겠습니다. 부모가 육촌 관계라고 가정해 봅시다. 두 사람은 증조부모 한 쌍을 공유합니다. 그 증조부모가 지녔던 희귀 mutation은 양쪽 가계선을 따라 부모 각자에게 전달된 뒤 자녀에게 함께 전해져 동일한 변이 allele 두 사본을 만들 가능성이 상당합니다. 양쪽 집안에서 똑같이 고장 난 도구를 하나씩 물려받는 셈입니다.

<iframe src="../assets/animations/autozygous-segment.html" title="조상의 염색체 한 조각이 양쪽 부모를 거쳐 자녀에게 도달하는 과정" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![조상의 염색체 한 조각이 양쪽 부모를 거쳐 자녀에게 도달하는 과정](../assets/animations/autozygous-segment.png)

</iframe>

이 애니메이션은 그러한 가계에서 염색체 하나가 전해지는 과정을 보여 줍니다. 세대마다 재조합이 일어나 증조부에게서 온 조각이 짧아지지만 rare variant T는 그 조각 위에 남아 있습니다. 육촌인 두 부모가 이 조각을 모두 자녀에게 물려주면 자녀의 두 염색체는 겹치는 구간 전체의 모든 위치에서 일치합니다. 이 겹침 영역이 바로 자가접합 구간입니다. 임의의 한 위치에서 육촌 사이 자녀가 같은 조상 유래 사본 두 개를 가질 확률은 64분의 1이며 사촌 사이 자녀에서는 16분의 1입니다.

이 효과는 영국 내 파키스탄계 및 방글라데시계 공동체에서 특히 두드러집니다. 이 공동체를 기반으로 한 Genes & Health 코호트에서는 참가자의 약 32%가 육촌 이하 친족 부모의 자녀입니다([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). 파키스탄계 성인 3,222명 연구에서는 암호화 genome의 평균 5.6%가 자가접합 상태(두 염색체가 공통 조상 유래 일치)였으며 이는 자가접합성이 거의 나타나지 않는 비근친 유럽 집단보다 훨씬 높은 수치입니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/); **그림12-1**).

![영국 파키스탄계 성인의 자가접합 구간 길이와 개수 및 희귀 동형접합 loss-of-function variant](../assets/figures/Narasimhan2016-Science-Fig1.jpeg)

**그림 12-1. 영국 파키스탄계 성인의 자가접합성과 희귀 동형접합 loss-of-function(rhLOF) variant.** (A) 영국 파키스탄계 참가자(파란색 원)와 1000 Genomes Project의 유럽인(주황색 점, CEU 집단) 사이에서 자가접합 구간의 평균 길이와 개수를 비교한 그래프입니다. 파키스탄계 개인 다수가 평균 5–10 Mb 길이의 구간을 30개 이상 지니는 반면 유럽인은 거의 지니지 않습니다. (B) 자가접합 genome 비율 구간별 개인 수(파란색 막대, 0–0.12)와 개인당 평균 rhLOF genotype 수(주황색 원, 오른쪽 축)로 자가접합성이 6%일 때 ~0.4개에서 10%일 때 ~0.6개로 증가합니다. (C) 781개 유전자에 걸친 1,111개 rhLOF genotype을 allele의 빈도와 접합성, 예측 단백질 영향(frameshift, 종결 코돈 획득, 스플라이스 공여/수용 부위), 전사체 완전성(전체 대 부분)별로 분류한 결과입니다. Source: Narasimhan, V. M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. *Science*, 352(6284):aac8624 ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). License: CC BY 4.0.

그 결과는 어땠을까요? 이 3,222명은 전체적으로 781개 유전자에 걸쳐 1,111개의 희귀 동형접합 LoF genotype을 보유했습니다. 동형접합 녹아웃(knockout)이 극도로 드문 비근친 집단에서는 거의 얻기 힘든 정보, 즉 완전히 녹아웃되었을 때 질환을 일으키는 유전자가 무엇인지를 드러내므로 유전학자에게는 보물창고나 다름없습니다.

영국 파키스탄계 및 방글라데시계 44,190명을 대상으로 한 더 큰 규모의 연구에서는 898개 질환을 검정하여 185개 유전자좌에서 가법(additive) 모형보다 열성 모형에서 더 강하게 나타나는 전장 유전체 유의 연관성을 발견했습니다(**그림12-2**). 이 코호트의 높은 자가접합성 덕분에 연관성의 40% 이상이 새롭게 밝혀진 결과였습니다([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

![영국 파키스탄계 및 방글라데시계 성인 44,190명에서 확인된 185개 열성 질환 유전자좌의 맨해튼 플롯과 열성 대 가법 비교](../assets/figures/Heng2025-AJHG-Fig1.jpg)

**그림 12-2. 영국 파키스탄계 및 방글라데시계 성인에서 나타난 열성 질환 연관성의 전장 유전체 지형.** (A) 898개 전자의무기록 질환에 대한 열성 연관 검정의 맨해튼 플롯으로 염색체 위치에 따른 통계적 강도(−log₁₀ p-value)를 나타냅니다. 점선은 전장 유전체 유의 수준(GWS, p < 5 × 10⁻⁸), 5% false discovery rate(FDR5, p < 3.7 × 10⁻⁸), Bonferroni 보정 기준선(p < 5.5 × 10⁻¹²)을 표시합니다. 파란색 점은 가법 모형보다 열성 모형에서 더 강한 근거를 보이는 전장 유전체 유의 variant이며 대표 variant는 마름모로 표시했습니다. 염색체 2, 11, 22번에는 Bonferroni 유의 군집 세 곳이 표기되어 있습니다. (B, C) 유의 유전자좌에서 열성 모형과 가법 모형의 −log₁₀ p-value 및 효과 크기(beta) 비교입니다. Source: Heng, T. H. et al. (2025). Widespread recessive effects on common diseases in a cohort of 44,000 British Pakistanis and Bangladeshis with high autozygosity. *American Journal of Human Genetics* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)). License: CC BY 4.0.

---

## 인간 가계도에서의 열성 유전 양상

여섯 근친혼 가계(NG26, NG30, NG190, NG294, NG339, NG537)의 *WDR62* mutation을 분석한 가계도와 시퀀싱 크로마토그램은 전형적인 상염색체 열성 유전을 잘 보여 줍니다([Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/), 그림 2). 각 크로마토그램은 변이 allele을 정상 기준 서열과 대조하며 frameshift(V1402GfsX12 등), nonsense mutation(E526X, Q470X), missense variant(W224S, E526K), 작은 deletion(G1280AfsX21) 등 다양한 mutation 유형이 서로 다른 가계에서 독립적으로 발생했음을 드러냅니다. 이는 같은 유전자의 서로 다른 mutation이 같은 질환을 일으킬 수 있는 유전적 이질성(genetic heterogeneity)을 보여 줍니다. 환자들은 모두 각 가계의 mutation에 대해 동형접합이며 이는 근친혼이 부모 양쪽으로부터 동일한 열성 allele을 물려받을 가능성을 높인다는 사실과 일치합니다.

---

## 멘델 질환과 복합 질환에서의 열성 allele

전통적으로 열성 질환이라 하면 뚜렷한 표현형과 명쾌한 유전 양상을 보이는 단일 유전자 질환인 **멘델 질환(Mendelian disease)**을 떠올립니다. 낭포성 섬유증, 겸상 적혈구 질환, 테이-삭스병이 고전적인 예입니다. 유전자 두 사본이 모두 망가지면 높은 침투도(penetrance)로 질환이 나타나 해당 genotype을 가진 거의 모든 사람에게 증상이 생깁니다.

그러나 NGS 연구는 열성 allele이 고혈압, 당뇨병, 간 질환처럼 여러 유전자와 환경 요인이 함께 작용하는 **복합 질환(complex disease)**에도 기여한다는 사실을 밝혀냈습니다. 효과는 더 미묘하지만 분명히 존재하며 임상적으로도 중요합니다.

### 멘델 질환

명확한 사례는 여러 근친혼 가계에서 WES로 *WDR62* 유전자의 동형접합 열성 mutation을 규명한 연구입니다. 환자들은 소두증(microcephaly, 비정상적으로 작은 머리), 뇌회비대증(pachygyria, 비정상적으로 두껍고 단순해진 대뇌 주름), 무뇌회증(lissencephaly, 정상 주름이 없는 매끈한 뇌) 같은 중증 뇌 기형을 보였습니다([Bilgüvar et al. 2010, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC3129007/)).

한 가계에서는 frameshift를 일으키는 4 bp deletion이, 다른 가계에서는 nonsense mutation이, 또 다른 가계에서는 missense variant가 발견되는 등 mutation 유형은 다양했지만 모두 *WDR62* 기능의 완전한 소실로 이어졌습니다. WDR62 단백질은 분열하여 발달 중인 뇌를 형성하는 신경 전구 세포에 필수적입니다. 기능적 WDR62 단백질이 없으면 이 세포들이 제대로 증식하지 못해 환아에게 보이는 심각한 구조적 결함이 생깁니다. 근친혼 가계도에서 확인된 이 mutation들의 동형접합 상태는 열성 유전을 결정적으로 입증했습니다.

### 복합 질환

영국 파키스탄계 및 방글라데시계 44,190명 코호트는 한층 놀라운 사실을 드러냈습니다. 흔한 질환과 열성 연관성을 보이는 185개 유전자좌를 찾아낸 것입니다. 이들은 극적인 멘델 질환이 아니라 일상적인 건강 질환입니다([Heng et al. 2025, American Journal of Human Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256797/)).

예를 들어 *SGLT4*의 missense variant(rs61746559)는 고혈압에 대한 보호 효과를 보였습니다. 이 variant를 동형접합으로 지닌 사람은 고혈압 오즈(odds)가 80% 낮았습니다(odds ratio = 0.2, p = 3 × 10⁻⁸). 흔한 질환으로서는 매우 큰 효과 크기입니다. 한 가지 가능한 설명은 이 variant가 신장의 나트륨-포도당 수송체 기능을 약화시켜 혈압을 조절하는 레닌-안지오텐신-알도스테론계에 영향을 미친다는 것이지만 아직 직접 검증되지는 않았습니다.

또 다른 사례로 *PNPLA3*의 인트론 variant(rs66812091)는 비알코올성 지방간 질환과 강한 연관성을 보였습니다(odds ratio = 1.3, 열성 p = 2 × 10⁻¹²). *PNPLA3*는 간에서 지방 대사에 관여합니다. 이 연관성은 가법 모형 연구에서도 이미 신호가 강하게 알려져 있었지만(이 코호트의 가법 p = 2 × 10⁻¹¹) 열성 검정은 추가 위험이 주로 두 사본을 지닌 사람에게 집중된다는 근거를 더해 주었습니다.

이 발견들은 열성 allele이 더 완만한 효과를 통해 복합 형질에도 영향을 미칠 수 있음을 보여 줍니다. 대개 가법 유전 모형을 가정하는 전통적인 **전장 유전체 연관 분석(genome-wide association study, GWAS)**은 이러한 열성 연관성을 놓치기 쉽습니다. 이 코호트에서도 185개 유전자좌 중 152개는 가법 검정에서 전장 유전체 유의 수준에 도달하지 못했습니다. 열성 효과를 직접 검정한 뒤에야 모습을 드러냈으며 높은 자가접합성으로 동형접합자가 더 많이 생기는 집단에서 훨씬 쉽게 포착되었습니다.

---

## 집단유전학과 선택

열성 allele, 특히 해로운 열성 allele은 동형접합 상태가 될 때 **자연선택**에 직면합니다. 열성 mutation이 중증 질환이나 사망을 일으키면 그 동형접합자는 생존해 번식하지 못하므로 해당 allele이 유전자 풀에서 제거됩니다. 이 때문에 정말로 유해한 열성 allele은 근친혼 집단에서도 드문 상태를 유지합니다.

<iframe src="../assets/animations/hidden-in-carriers.html" title="열성 allele이 건강한 보인자 안에 숨어 자연선택을 피하는 과정" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![열성 allele이 건강한 보인자 안에 숨어 자연선택을 피하는 과정](../assets/animations/hidden-in-carriers.png)

</iframe>

자연선택은 손상된 사본 두 개를 지닌 사람에게만 작용하므로 매우 느리게 진행됩니다. 이 애니메이션은 손상된 사본이 전체 사본의 10%를 차지하는 200명의 시뮬레이션 집단에서 시작합니다. 총 40개의 손상된 사본 중 36개는 건강한 보인자 안에 있고 단 4개만 두 사본을 모두 가진 사람에게 들어 있습니다. 손상된 사본을 두 개 가진 사람이 단 한 명도 자손을 남기지 못하더라도 10세대 동안 allele의 빈도는 10%에서 5%로 줄어드는 데 그칩니다. 빈도가 낮아질수록 두 사본이 한 사람 안에서 만나는 일이 더 드물어지므로 선택이 이를 제거하는 속도는 한층 더 느려집니다.

![희귀 동형접합 loss-of-function variant에 대한 정화 선택과 열성 치사 등가 부하 추정치](../assets/figures/Narasimhan2016-Science-Fig2.jpeg)

**그림 12-3. 열성 loss-of-function variant에 대한 자연선택.** (A) 자가접합 영역은 비자가접합 영역보다 단위 genome 길이당 LoF variant를 유의하게 적게 보유하는 반면(p = 2 × 10⁻¹⁶) synonymous variant는 차이가 없어(p = 0.71) 기술적 오류가 아닌 정화 선택이 작용함을 확인해 줍니다. (B) 16,708개 희귀 LoF variant 전반에서 희귀 동형접합 LoF genotype이 13.7% 결핍되었습니다. 빈도를 맞춘 synonymous variant에서 기대되는 975.5개(파란색 분포)에 비해 최소 한 명의 동형접합자가 관찰된 희귀 LoF variant는 842개(주황색 원)에 그쳤습니다. (C) 개인당 열성 치사 등가(lethal-equivalent) 추정치를 rhLOF 부분표본 추정(~1.6개, 주황색), 역학적 영아 사망률 자료(~0.5–2개, 파란색), 후터라이트 가계도 자료(~0.6개, 초록색) 사이에서 비교한 결과입니다. (D) 유럽인(CEU)과 비교한 집단별 파생 LoF allele 부하(Rxy)로 영국 파키스탄계 참가자(BB)에서 소폭 감소하고 핀란드인(FIN)에서 더 크게 감소하며 유의한 차이는 주황색으로 표시했습니다. Source: Narasimhan, V. M. et al. (2016). Health and population effects of rare gene knockouts in adult humans with related parents. *Science*, 352(6284):aac8624 ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)). License: CC BY 4.0.

파키스탄계 연구는 희귀 LoF variant를 같은 allele의 빈도를 지닌 synonymous variant와 비교해 이 효과를 정량화했습니다(**그림12-3**). 그 결과 최소 한 명의 동형접합자를 가진 LoF variant가 기대치보다 13.7% 부족했습니다. 사라진 동형접합자들에게는 무슨 일이 일어났을까요? 배아기나 태아기 손실로 이어져 성인기까지 도달해 연구에 포함되지 못했을 가능성이 큽니다([Narasimhan et al. 2016, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC4985238/)).

이 결핍을 모형화해 연구진은 사람마다 평균 약 1.6개의 열성 치사 등가(lethal-equivalent) LoF variant를 보유한다고 추정했습니다. 이는 동형접합 상태가 될 때 출생 전 사망이나 번식을 막는 중증 질환을 일으키는 mutation입니다. 이러한 variant가 동형접합으로 만나기 쉬운 근친혼 집단에서는 이 "유전적 부하(genetic load)"가 유산과 영아 사망률 증가로 나타납니다.

그러나 여기에 중요한 예외도 있습니다. 모든 열성 녹아웃이 해로운 것은 아닙니다. 같은 연구에서는 감수분열 재조합(정자와 난자 형성 시 염색체가 구간을 교환하는 과정)에 관여하는 *PRDM9* 유전자의 LoF mutation을 동형접합으로 지닌 건강한 어머니가 발견되었습니다. *Prdm9* 결손 생쥐는 암수 모두 완전히 불임이지만 이 여성은 세 명의 건강한 자녀를 두어 인간에서는 *PRDM9*의 완전한 소실이 건강에 미치는 영향이 미미함을 보여 주었습니다.

이는 loss of function이 자동으로 질환을 뜻하지는 않는다는 사실을 알려 줍니다. 일부 유전자는 없어도 무방하거나 중복된 예비 기능을 갖추었거나 특정 맥락에서만 중요합니다. 종합하면 자가접합 및 compound heterozygous 방식의 양쪽 allele 유전은 배아 치사부터 양성 녹아웃과 보호 allele에 이르는 넓은 표현형 스펙트럼을 아우릅니다(**그림12-4**).

![자가접합성 또는 compound heterozygous 경로를 통한 양쪽 allele 유전과 동형접합 열성 variant의 표현형 스펙트럼](../assets/figures/ch12_fig04_recessive_autozygosity.png)

**그림 12-4. 양쪽 allele 유전의 두 경로와 동형접합 열성 variant의 표현형 스펙트럼.** (a) 왼쪽은 4세대 사촌 가계도(유전자좌당 IBD 확률 1/16, 육촌은 1/64)로 조상의 변이 구간(남색) 하나가 양쪽 보인자 부모를 거쳐 질환이 있는 자녀에게 전달되어 자가접합 구간 안에 동형접합 genotype(`Xalt/Xalt`)을 형성하는 과정을 보여 줍니다(영국 파키스탄계 코호트 n = 3,222에서 rhLOF variant의 94.9%, 암호화 자가접합성 평균 5.6%). 오른쪽은 혈연관계가 없는 보인자 부모가 서로 다른 두 변이 allele(남색과 청록색)을 전달해 compound heterozygote(`Xalt1/Xalt2`)를 만드는 경로입니다(영국 파키스탄계 연구의 rhLOF 보유 유전자 781개 중 167개는 아이슬란드에서, 299개는 ExAC에서 동형접합 또는 compound heterozygous LoF genotype으로 보고됨). 표준 기호는 정상(빈 도형), 보인자(반채움), 환자(채움), 근친혼(이중선)을 뜻합니다. (b) 동형접합 열성 결과의 정성적 순서 스펙트럼으로 집단 수준의 배아 치사(산호색, 13.7% 결핍, 빈도 일치 synonymous 동형접합 기대치 975.5개 대비 842개 관찰, 1인당 ~1.6개 치사 등가)와 멘델 뇌 기형(남색, *WDR62*)에서 시작해 복합 질환 위험(호박색, 비알코올성 지방간 질환의 *PNPLA3* 인트론 variant rs66812091, OR = 1.3, 열성 p = 2 × 10⁻¹², n = 44,190에서 확인된 185개 열성 유전자좌 중 하나), 없어도 무방한 녹아웃(회색, *PRDM9*), 보호성 동형접합 missense variant(청록색, *SGLT4* rs61746559, 고혈압 오즈 80% 감소, OR = 0.2, p = 3 × 10⁻⁸)까지 이어집니다.

희귀 열성 allele 사본의 대부분은 건강한 보인자 안에 안전하게 숨어 있기 때문에 정화 선택은 우성 mutation보다 열성 mutation을 훨씬 느리게 제거합니다. 그럼에도 성인 집단에서 희귀 동형접합 LoF genotype의 13.7% 결핍(1인당 ~1.6개 치사 등가)이라는 측정 가능한 흔적을 남깁니다. 유전적, 인구학적으로 다양하고 자가접합성이 높은 코호트를 연구하면 중증 멘델 기형(*WDR62*)과 가법 GWAS가 상당수 놓친 185개 흔한 질환의 열성 유전자좌(*PNPLA3*)부터 없어도 무방한 녹아웃(*PRDM9*)과 *PCSK9*과 더불어 새로운 치료 표적을 제시하는 보호성 loss-of-function variant(*SGLT4* rs61746559)에 이르기까지 양쪽 allele 생물학의 양극단이 모두 드러납니다. 그러나 지금까지 살펴본 우성 및 열성 사례는 주로 단일 염기 치환과 작은 indel에 초점을 맞췄습니다. 13장에서는 염색체의 넓은 구간 전체를 재편하는 대규모 구조적 재배열과 불안정한 tandem repeat로 시야를 넓힙니다.
