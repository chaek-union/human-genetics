# 30장. QTL: allele과 분자 형질의 연결

지금까지 유전적 variant를 질병에 연결하는 GWAS와, 얼마나 많은 RNA와 단백질이 만들어질지 조절하는 유전자 조절을 배웠습니다. 이제 이 두 세계를 하나로 이어 봅시다.

핵심 질문은 이렇습니다. 특정 유전적 variant를 가지고 있으면 어떤 유전자의 발현량이 달라질까요? 만들어지는 단백질의 양이 달라질까요? 그렇다면 얼마나 달라질까요?

이 질문에 답하는 방법이 **QTL**(quantitative trait locus, 양적 형질의 개인 간 차이와 통계적으로 연관된 genome상의 위치 또는 영역) 분석입니다. QTL은 유전적 variant가 RNA 수준(**eQTL**, expression quantitative trait locus)이나 단백질 수준(**pQTL**, protein quantitative trait locus) 같은 분자 형질에 영향을 미치는지 평가합니다. QTL은 genotype과 분자 표현형(molecular phenotype)을 잇는 다리이며 DNA 변이가 실제로 어떻게 작동하는지 이해하는 데 필수적입니다.

---

## QTL의 개념

QTL은 양적 형질(quantitative trait)의 개인 간 차이와 통계적으로 연관된 유전적 variant입니다. 양적 형질은 키, 혈압, 콜레스테롤 수치처럼 숫자로 측정할 수 있는 무엇이든 될 수 있습니다. 이 장에서는 유전자 발현량(mRNA 수준)이나 단백질 양(protein abundance) 같은 **분자 형질**(molecular trait)에 초점을 맞춥니다.

기본 원리를 살펴봅시다. 100명의 참여자가 있다고 가정해 봅시다. RNA-seq으로 이들의 간 조직에서 *APOE* 유전자의 발현량을 측정합니다. 어떤 사람은 *APOE* 발현이 높고 어떤 사람은 낮습니다. 이제 인근 SNP의 genotype을 판정합니다. 이때 **A** allele을 가진 사람들은 평균적으로 *APOE* 발현이 높고 **G** allele을 가진 사람들은 발현이 낮다는 사실을 발견합니다.

그렇다면 그 SNP는 *APOE*의 **eQTL**입니다. 개인 간 *APOE* mRNA 수준의 차이와 연관되어 있기 때문입니다(**그림30-1**).

![전통적 개체 수준 QTL과 오믹스 기반 분자 eQTL 및 pQTL 비교, 그리고 100명 참여자 간 조직 APOE eQTL 기본 원리](../assets/figures/ch30_fig01_qtl_classical_to_molecular_apoe.png)

**그림 30-1. 전통적 개체 수준 QTL에서 분자 수준 QTL(eQTL과 pQTL)로의 확장 및 간 조직 *APOE* eQTL 기본 원리.** (a) 오믹스 측정 기술의 발전으로 전통적 가축 육종(산유량, 체중)과 인간 복합 형질(키, 혈압, 지질) 같은 거시적 개체 표현형(오른쪽, 회색)에 쓰이던 양적 형질 locus(QTL) 분석이 중간 분자 층위로 직접 확장되었습니다. 동일한 DNA variant(genotype dosage 0, 1, 2)에서 출발해 RNA-seq으로 전사산물 양을 측정하면 eQTL(남색), 질량분석으로 단백질 양을 측정하면 pQTL(청록색)을 매핑하여 개체 표현형 이전의 세포 수준 기전을 직접 연결할 수 있습니다. (b) 이 장 초반부의 간 조직 *APOE* 예시를 나타낸 기본 eQTL 분석 흐름입니다(시뮬레이션 예시, 참여자 n = 100명). 간 조직 RNA-seq으로 개인별 *APOE* mRNA 발현량을 측정하고 인근 SNP의 genotype을 판정해 AA(G 0 copy, n = 28), AG(G 1 copy, n = 48), GG(G 2 copy, n = 24) 집단으로 나누면 A allele 보유자는 평균 *APOE* 발현량이 높고 G allele 보유자는 낮게 나타나 이 SNP가 간 *APOE*의 eQTL임을 확인할 수 있습니다.

---

## QTL mapping의 원리

작동 방식은 명쾌합니다. 다음 세 가지가 필요합니다.

1. **Genotype 데이터**: 보통 genome 전반에 걸친 수백만 개 SNP에 대한 개인별 genotype 정보
2. **분자 표현형 데이터**: eQTL을 위한 RNA-seq, pQTL을 위한 질량분석법(mass spectrometry) 자료
3. **통계 검정**: Genotype이 표현형을 예측하는지 평가하는 검정

각 유전자에 대해 주변(또는 먼 곳)의 SNP 중 해당 유전자의 발현량이나 단백질 수준과 연관된 것이 있는지 검정합니다.

### Genotype 부호화

Genotype은 보통 이배체 locus에서 기준 서열과 다른 allele인 alternate allele의 copy 수에 따라 0, 1, 2로 부호화(encoding)합니다.

- **0** = alternate allele이 없는 reference allele 동형접합(homozygous, 예: AA)
- **1** = alternate allele이 하나인 이형접합(heterozygous, 예: AG)
- **2** = alternate allele이 두 개인 동형접합(예: GG)

이 부호화는 alternate allele의 각 copy가 가산적 효과를 낸다고 가정하므로 **가산적 모형**(additive model) 또는 **가산적 부호화**(additive encoding)라고 부릅니다. Copy 하나가 발현을 10% 높이면 copy 두 개는 20% 높입니다.

### 분자 표현형 행렬

발현이나 단백질 데이터는 분자 표현형 행렬(molecular phenotype matrix) 형태로 정리합니다. 각 행은 유전자(또는 단백질), 각 열은 개인을 나타내며 각 칸에는 정규화된 발현값(RNA의 경우 TPM, 단백질의 경우 정규화된 신호 강도)이 들어갑니다.

예를 들어 500명에서 20,000개의 유전자를 측정했다면 20,000 × 500 행렬이 만들어집니다. 각 행은 그 500명에 걸친 한 유전자의 발현 프로필(expression profile)입니다.

### 선형 회귀

가장 단순한 QTL 검정은 선형 회귀(linear regression)입니다.

```
발현량 = β₀ + β₁ × Genotype + 오차
```

여기서 각 항의 의미는 다음과 같습니다.
- **β₁**은 효과 크기(effect size)로, alternate allele copy 하나당 발현량이 얼마나 변하는지 나타냅니다.
- **β₀**는 회귀모형의 절편(intercept)으로, genotype이 0일 때의 기대 발현량입니다.

β₁이 0과 통계적으로 유의하게 다르면 QTL을 발견한 것입니다.

실제 분석에서는 성별, 나이, 시퀀싱 배치(sequencing batch), 집단 구조(population structure) 같은 교란 요인(confounding factor)을 통제하기 위해 공변량(covariate)을 추가합니다. 이를 보정하지 않으면 허위 연관(spurious association)이 생길 수 있습니다.

<iframe src="../assets/animations/genotype-expression-line.html" title="Allele copy 수와 발현량으로부터 eQTL 회귀 기울기를 구하는 과정" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![Allele copy 수와 발현량으로부터 eQTL 회귀 기울기를 구하는 과정](../assets/animations/genotype-expression-line.png)

</iframe>

이 애니메이션은 *APOE* 사례에서 genotype이 효과 크기로 이어지는 과정을 따라갑니다. 세 사람의 예시는 숫자 0, 1, 2가 어디에서 오는지 보여 줍니다. 각 염색체 copy는 각자 mRNA를 만들어 내며 이 예에서는 G를 지닌 copy가 더 적은 mRNA를 만듭니다. 이어서 100명을 측정해 최소제곱 직선(least-squares line)을 적합하면 그 기울기가 β₁이 됩니다. 마지막 부분은 우연으로도 같은 기울기가 나올 수 있는지 묻습니다. 개인별 발현량은 그대로 두고 genotype의 배정을 무작위로 섞는 과정을 200번 반복하며 각 순열에서 계산된 회귀 기울기를 모두 기록합니다. 이것이 아래 다중 검정(multiple testing)에서 설명하는 permutation test 기반 임계값(permutation-based threshold)의 기본 원리입니다. 모든 수치는 모의실험 값입니다.

### *Cis*-QTL과 *Trans*-QTL

QTL은 두 가지 유형으로 나뉩니다.

**_Cis_-QTL**은 조절하는 유전자 가까이(보통 ±1 Mb 이내)에 위치한 variant입니다. 가장 검출하고 해석하기 쉽습니다. 어떤 SNP가 유전자 상류 50 kb에 있으면서 발현에 영향을 준다면 프로모터나 인핸서에 놓여 있을 가능성이 큽니다.

**_Trans_-QTL**은 다른 염색체나 수 Mb 이상 멀리 떨어진 유전자에 영향을 미치는 variant입니다. 효과가 훨씬 약하고 찾기도 어렵습니다. *Trans*-QTL은 흔히 전사인자나 신호 전달 분자 같은 매개 인자를 통해 작용합니다. 예를 들어 전사인자 유전자에 생긴 variant는 수백 개의 하류 표적 유전자 발현에 영향을 줄 수 있습니다.

<iframe src="../assets/animations/cis-trans-map.html" title="두 축에 genome상의 위치를 표시한 지도에서 cis-QTL과 trans-QTL이 놓이는 위치" loading="lazy" style="display:block;width:100%;height:558px;margin:1.5em 0 1em;border:0">

![두 축에 genome상의 위치를 표시한 지도에서 cis-QTL과 trans-QTL이 놓이는 위치](../assets/animations/cis-trans-map.png)

</iframe>

이 애니메이션은 genome 전반의 지도에서 *cis*-QTL과 *trans*-QTL이 왜 전혀 다르게 보이는지 보여 줍니다. *Cis* variant와 표적 유전자는 거의 같은 위치를 공유하므로 점이 대각선 위에 놓입니다. 반면 전사인자 유전자의 variant는 위치가 하나지만 여러 염색체의 유전자에 영향을 미치므로 점들이 수직 기둥을 이룹니다. 축과 색상은 이 장 뒤쪽의 **그림30-2b**와 일치합니다. 염색체 길이는 실제 값이며 유전자, variant, QTL 위치는 모의실험 값입니다.

### 다중 검정

수백만 개의 SNP를 수천 개의 유전자에 대해 검정하면 수십억 번의 통계 검정을 수행하게 됩니다. 대부분은 잡음입니다. 위양성(false positive)의 발생을 통제하기 위해 **false discovery rate**(FDR) 보정이나 permutation test 기반 임계값을 사용하여 통계적으로 유의한 연관을 판별합니다.

---

## eQTL: RNA에 미치는 유전적 효과

eQTL은 가장 흔한 QTL 유형입니다. 유전적 variant가 한 유전자에서 생성되는 mRNA 양을 바꾸는지 알려 줍니다.

GWAS에서 발견된 질병 연관 variant 상당수가 eQTL로 작용합니다. 이들은 단백질 서열을 바꾸는 대신 유전자 발현을 바꿉니다. GTEx 프로젝트에서는 87개 형질에 걸친 GWAS 연관의 43%가 *cis*-eQTL과 colocalization을 보였으며 이는 두 신호가 같은 원인 variant(causal variant)를 공유할 가능성이 크다는 뜻입니다([GTEx Consortium 2020, Science](https://doi.org/10.1126/science.aaz1776)). 인핸서의 단일 염기 변화가 발현을 20–30% 줄이는 것만으로도 질병 위험이 바뀔 수 있습니다.

예를 들어 제2형 당뇨병 위험 variant 중 다수는 췌장 베타세포의 유전자를 조절하는 인핸서에 자리합니다. 이 variant들은 유전자를 망가뜨리지 않고 발현량이라는 볼륨을 살짝 낮추어 시간이 흐르면서 인슐린 생산을 줄입니다.

eQTL은 조직 특이적(tissue-specific)일 수 있습니다. 조직마다 사용하는 인핸서와 염색질(chromatin) 상태가 다르므로 어떤 variant는 간에서는 발현에 영향을 주지만 뇌에서는 영향을 주지 않을 수 있습니다. GTEx 프로젝트는 49개 인간 조직에서 eQTL을 탐색해 지도를 구축하여 eQTL 효과가 많은 조직에서 공유되거나 소수 조직에만 특이적으로 나타나는 경향이 있음을 밝혔습니다([GTEx Consortium 2020, Science](https://doi.org/10.1126/science.aaz1776)).

---

## pQTL: 단백질에 미치는 유전적 효과

pQTL은 여기서 한 걸음 더 나아갑니다. RNA 대신 주로 질량분석법으로 혈장 속 단백질 수준을 측정합니다.

단백질은 RNA보다 표현형에 더 가깝습니다. RNA는 세포가 *만들려 하는* 대상을 보여 주는 반면 단백질은 *실제로 만든* 결과물을 보여 줍니다. 게다가 단백질은 번역 효율(translation efficiency), 단백질 안정성(protein stability), 분비, 분해 같은 추가 조절 층위를 거치므로 pQTL은 eQTL이 놓칠 수 있는 효과를 포착합니다.

흥미롭게도 같은 유전자에 대해 상응하는 pQTL을 동반하는 경우는 **전체 eQTL 중 약 40–60% 수준**에 불과합니다. 이러한 불일치는 다음 요인 때문에 발생합니다.

- **번역 효율의 차이**: 어떤 mRNA는 다른 mRNA보다 더 효율적으로 번역됩니다.
- **단백질 반감기(protein half-life)의 차이**: 어떤 단백질은 합성 직후 빠르게 분해됩니다.
- **번역 후 조절(post-translational regulation)**: 단백질은 RNA 수준과 무관하게 변형, 격리, 분비될 수 있습니다.

따라서 eQTL은 전사 조절을 알려 주고 pQTL은 모든 조절 층위를 거친 실제 단백질 양을 알려 줍니다.

---

## 사례 1: 소아 및 청소년의 성장 및 발달기 혈장 pQTL

질량분석법으로 **2,147명의 소아 및 청소년**에서 혈장 단백질 수준을 측정하고 1,216개의 단백질을 높은 신뢰도로 동정했습니다. **약 70%의 단백질**이 유전, 나이, 성별, 체질량지수(body mass index, BMI) 중 적어도 하나의 영향을 받았습니다([Niu et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02089-2)).

유전적 효과는 매우 광범위해 **전체 단백질의 3분의 1**에서 유의한 pQTL이 하나 이상 확인되었습니다. 어떤 variant는 단백질 수준을 겨우 몇 퍼센트 바꾸었지만 어떤 variant는 최대 **30배 변화**를 일으켰습니다.

이 pQTL들은 핵심 생물학적 경로에 연결되었습니다.

- **성장**: 성장호르몬 축의 일부인 IGF1과 IGFALS에 영향을 미치는 variant
- **염증**: CRP, 보체 단백질, 혈액응고 인자에 영향을 미치는 variant
- **대사**: ANGPTL3, APOE, LBP(lipopolysaccharide-binding protein, 지질다당류 결합 단백질)에 영향을 미치는 variant

유전적 variant를 자연 실험으로 활용하는 통계 방법인 **Mendelian randomization**을 적용한 결과 이 연구는 **41개의 원인 유전자**(causal gene)를 콜레스테롤, 혈당, 염증 표지자 같은 **33개의 심대사 형질**(cardiometabolic trait)에 연결했습니다.

핵심 발견은 무엇일까요? 단백질 수준의 유전적 조절은 생애 초기에 확립되어 성인기까지 이어집니다. 성인 집단에서 분석을 재현했을 때도 동일한 pQTL 효과가 관찰되었습니다. 즉 어린 시절의 대사와 면역을 형성하는 유전적 variant가 평생 건강에 계속 영향을 미칩니다(**그림30-2**).

![소아 및 청소년 혈장 pQTL의 genome 전반 분포, cis-QTL과 trans-QTL의 구성, variant 유형](../assets/figures/Niu2025-NatGenet-Fig3.png)

**그림 30-2. 소아 및 청소년에서 동정된 genome 전반의 pQTL.** (a) 모든 염색체에 걸친 primary pQTL 분포로, 각 점은 단백질 수준과의 연관을 검정한 유전적 variant이며 높을수록 연관이 강합니다. (b) 표적 단백질을 코딩하는 유전자 대비 pQTL의 위치로, 대부분의 pQTL이 해당 유전자 근처 대각선상에 모이는 것(*cis*-pQTL)을 보여 줍니다. (c) Variant consequence(variant의 위치 및 예상 기능적 영향에 따른 주석 유형)별 pQTL 분류로, 대부분이 인트론이나 유전자 간 영역의 non-coding variant이며 단백질 서열을 바꾸는 missense mutation은 3%에 불과합니다. (e) *Cis*-pQTL(유전자에서 ±1 Mb 이내의 variant)과 *trans*-pQTL(다른 염색체나 유전자에서 멀리 떨어진 variant)의 구분으로, 인접 영역에서의 *cis* 조절이 지배적임을 보여 줍니다. Source: Niu, L. et al. (2025). Plasma proteome variation and its genetic determinants in children and adolescents. *Nature Genetics*, 57(3):635–646 ([DOI](https://doi.org/10.1038/s41588-025-02089-2)). License: CC BY 4.0.

---

## 사례 2: pQTL의 부모 기원 효과

대부분의 유전 분석은 variant가 어머니에게서 왔든 아버지에게서 왔든 효과가 같다고 가정합니다. 그러나 언제나 그렇지는 않습니다. 일부 유전자는 **각인**(imprinted)되어 있어 부모 중 한쪽에서 물려받은 copy만 발현됩니다.

UK Biobank 자료를 활용해 복합 형질(complex trait) 및 단백질 수준과 연관된 variant가 **부모 기원 효과**(parent-of-origin effect, POE)를 보이는지 검정했습니다([Hofmeister et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09357-5)). POE는 동일한 allele이라도 어머니와 아버지 중 어느 쪽에서 물려받았는지에 따라 단백질 수준이나 질병 위험에 미치는 효과가 달라지는 현상입니다.

이 연구는 약 109,000명의 참여자를 분석해 59개 복합 형질과 알려진 14,000개 이상의 pQTL에서 부모 기원에 따른 효과를 검정했습니다. 총 **30개 이상의 POE**가 발견되었으며 대부분은 키나 제2형 당뇨병 같은 복합 형질에서 나타났습니다. 알려진 pQTL 중에서는 DLK1, CPA4, ADAM23, PER3 네 개가 유의한 POE를 보였습니다. 형질 효과에는 다음과 같은 잘 알려진 유전체 각인 영역이 포함되었습니다.

- *H19*–*IGF2*: 성장에 관여하며 *IGF2*의 부계 allele은 발현되고 모계 allele의 발현은 억제됩니다.
- *KCNQ1*: 당뇨병과 연관된 칼륨 채널 유전자로 부모 기원에 따른 조절을 보입니다.
- *KLF14*/*MEST*: 서로 반대 각인 양상을 지닌 인접한 두 유전자로 *KLF14*는 모계에서 물려받은 allele이 발현되고 *MEST*는 부계에서 물려받은 allele이 발현됩니다.

특히 주목할 점은 **이러한 POE 중 3분의 1 이상이 정반대 방향의 효과**를 보였다는 사실입니다. 모계 allele과 부계 allele이 형질을 서로 반대 방향으로 밀었습니다. 예를 들어 특정 locus에서는 모계 allele이 중성지방을 높인 반면 부계 allele은 낮추었습니다.

표준 가산적 모형은 이러한 효과를 놓치기 때문에 이 발견은 중요합니다. 모계와 부계 기여를 평균해 버리면 유전이 설명하는 실제 분산을 과소평가하게 됩니다.

<iframe src="../assets/animations/parent-of-origin.html" title="부모 기원에 따라 같은 genotype에서 달라지는 단백질 수준" loading="lazy" style="display:block;width:100%;height:591px;margin:1.5em 0 1em;border:0">

![부모 기원에 따라 같은 genotype에서 달라지는 단백질 수준](../assets/animations/parent-of-origin.png)

</iframe>

이 애니메이션은 같은 AG genotype을 지닌 두 아이를 비교합니다. *IGF2*는 부계 copy만 발현되므로 G는 아버지에게서 물려받았을 때만 단백질 수준을 바꿉니다. 많은 사람을 모아도 같은 현상이 나타납니다. AG 집단은 사실 두 집단이 섞여 있으며 G allele의 copy 수를 설명변수로 사용하여 적합한 회귀직선은 두 집단 사이를 지나갑니다. 부모 기원에 따라 효과 방향이 반대인 locus에서는 집단을 부모 기원별로 나누기 전까지 그 직선이 평평해져 연관이 사라져 버립니다. 자료는 모의실험 값이며 효과 크기는 실제 연구에서 관찰되는 것보다 훨씬 크게 그렸습니다.

이 결과는 에스토니아 바이오뱅크(약 85,000명)와 노르웨이 MoBa 코호트(약 42,000명 자손)에서 재현되었으며 **검정 가능한 연관의 87%가 확인**되었습니다.

---

## 사례 3: 다양한 ancestry를 포함한 뇌 pQTL

대부분의 QTL 연구는 유럽계 ancestry(유전적 계통, 즉 집단의 유전적 배경)를 가진 집단에서 이루어졌지만 유전적 조성(genetic architecture)은 ancestry에 따라 다를 수 있습니다. 아프리카계 미국인, 히스패닉/라티노, 비히스패닉 백인 배경의 **뇌 기증자 1,362명**으로 구성된 다양한 ancestry를 포함한 코호트에서 뇌 pQTL 지도를 구축했습니다([Wingo et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02291-2)).

이 연구는 약 11,750개의 단백질을 정량화하고 **fine-mapping을 거친 858개의 원인 pQTL**을 동정했습니다. 이러한 pQTL을 신경 및 정신 질환의 GWAS 자료와 통합해 유전적 variant, 단백질 수준, 질병 위험을 잇는 **119개의 pQTL-단백질-형질 세 요소 간 연결**(triad)을 찾아냈습니다.

원인 단백질들은 몇 가지 주요 기능 범주에 속했습니다.

- **시냅스 신호 전달**: 신경전달물질 방출과 수용체의 세포 내 이동(receptor trafficking)에 관여하는 단백질
- **면역 및 보체 경로**: 특히 알츠하이머병과 관련이 깊은 뇌 내 염증 반응
- **미토콘드리아 대사**: 에너지 생성과 산화 스트레스

이 질환들에 연결된 원인 pQTL 중 **약 29%는 coding variant**였고 그 대부분은 단백질 서열을 바꿉니다. 나머지는 비번역 영역(untranslated region, UTR) variant를 포함한 **non-coding** 영역에 있어 전사 조절과 전사 후 조절(post-transcriptional regulation)이 모두 뇌 단백질 수준을 형성함을 보여 줍니다.

중요하게도 **ancestry 특이적 신호**가 발견되었습니다. 예를 들어 알코올 사용 장애와 연관된 새로운 영역이 아프리카계 ancestry 자료에서만 나타났습니다. 이는 유전적 조성이 보편적이지 않으며 일부 조절 variant가 집단 특이적임을 강조합니다.

한 ancestry에서 학습한 예측 모델은 다른 ancestry에서도 대체로 잘 작동했지만 완벽하지는 않았습니다. 따라서 유전자 조절의 전체 그림을 포착하려면 다양한 ancestry를 포함한 연구가 필수적입니다(**그림30-3**).

![아프리카계 미국인 특이적 DDX58 뇌 pQTL과 다양한 ancestry에서 공유되는 PPIL3 뇌 pQTL을 비교하는 LocusZoom 플롯](../assets/figures/Wingo2025-NatGenet-Fig2.png)

**그림 30-3. Ancestry에 따른 집단 특이적 뇌 pQTL과 공유 뇌 pQTL.** LocusZoom 플롯은 집단별 유전자 조절 양상을 보여 줍니다. (a) 9번 염색체의 *DDX58* locus에서는 아프리카계 미국인(AA) 기증자에게 특이적인 pQTL(보라색 마름모)이 나타나 AA 기증자의 DDX58 단백질 수준과 강하게 연관되지만 히스패닉이나 비히스패닉 백인(NHW) 기증자에서는 연관되지 않습니다. (b) 2번 염색체의 *PPIL3* locus에서는 세 집단 모두에서 pQTL이 공유되어 여러 ancestry에 걸친 공유 조절을 보여 줍니다. 각 점은 genome상의 위치(x축)와 연관 강도(−log₁₀ p-value, y축)에 따라 표시한 유전적 variant이며 색상은 대표 원인 variant(lead causal variant, 보라색 마름모)와의 linkage disequilibrium(r²)을 나타냅니다. Source: Wingo, A. P. et al. (2025). Multiancestry brain pQTL fine-mapping and integration with genome-wide association studies of 21 neurologic and psychiatric conditions. *Nature Genetics*, 57(9):2156–2165 ([DOI](https://doi.org/10.1038/s41588-025-02291-2)). License: CC BY 4.0.

---

## 사례 4: 인간 뇌의 단일핵, 상호작용, 3′ 폴리아데닐화 QTL

Bulk 조직 기반 QTL 분석에서는 수십 가지 서로 다른 세포 유형의 신호가 함께 측정됩니다. 이 때문에 특정 세포 계통(cellular lineage)에서만 조절 효과를 나타내거나 나이에 따라 효과가 달라지거나 전체 전사산물(transcript) 수가 아니라 RNA 가공(RNA processing) 과정에 영향을 미치는 조절 variant를 발견하기 어려울 수 있습니다. 2026년에 발표된 세 편의 인간 뇌 지도 연구는 QTL mapping을 단일세포 해상도(single-cell resolution)와 전사 후 해상도로 확장했습니다.

첫째로 Zeng과 동료들은 1,384명의 기증자에서 얻은 560만 개(5.6 million)의 세포핵을 분석해 8개의 주요 세포 유형 범주와 27개의 하위 유형을 구분한 인간 전전두피질의 다양한 ancestry를 포함한 단일핵(single-nucleus) eQTL 지도를 구축했습니다([Zeng et al. 2026, Nature Genetics](https://doi.org/10.1038/s41588-026-02733-5)). 연구진은 세포 유형 특이성에 대한 복합 검정(composite cell-type specificity test)으로 널리 공유되는 효과와 특정 세포 계통에 제한된 eQTL을 분리하고 성인기에 걸쳐 효과가 달라지는 노화 관련 eQTL을 발견했으며 astrocyte의 *RERE*–*AUTS2* 조절 축처럼 bulk 피질 RNA에서는 보이지 않았지만 뇌 형질 GWAS 신호와 colocalization을 보이는 *trans*-eQTL 허브를 탐색했습니다.

둘째로 Jia와 동료들은 2,443명의 인간 뇌 기증자에서 세포 맥락(cellular context)에 따른 **interaction eQTL**(ieQTL) 분석을 확장하여 variant가 유전자 발현에 미치는 효과가 세포 유형 조성이나 세포 상태에 따라 달라지는 지점을 검정했습니다([Jia et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-77304-7)). 이들은 총 9,306개의 interaction eGene(ieGene)을 동정했으며 여기에는 세포 맥락에 따른 유전적 발현 효과가 확인된 3,763개의 interaction long non-coding RNA(ieLncRNA, 이 중 74%는 기존 GENCODE에 주석이 없던 것)가 포함되었고 이러한 세포 맥락 특이적 전사 효과를 36개 뇌 표현형에 연결했습니다.

셋째로 유전적 variant는 전사가 시작된 이후에도 pre-mRNA의 어느 위치가 절단되고 poly(A) tail이 부가되는지를 변화시켜 작용할 수 있습니다. Nan과 동료들은 인간 뇌 379개에서 얻은 200만 개(2 million)의 세포를 프로파일링해 30,000개 이상의 폴리아데닐화 부위(polyadenylation site)를 탐색하고 4,288개 유전자에 영향을 미치는 세포 유형별 **3′aQTL**(3′ alternative polyadenylation QTL, 3′ 선택적 폴리아데닐화 부위 선택과 연관된 QTL)을 찾아냈습니다([Nan et al. 2026, Nature Genetics](https://doi.org/10.1038/s41588-026-02758-w)). 연구진은 프라임 편집(prime editing)으로 *DHX34*와 *DNAJA1*의 원인 3′aQTL variant를 직접 검증하고 파킨슨병에서 *SNCA* 3′ UTR isoform 선택과 RNA 전사산물의 세포 내 위치를 바꾸는 variant를 포함해 bulk 발현 연구가 놓친 168개 뇌 관련 형질의 GWAS 연관 영역을 연결했습니다. 이 단일핵 및 전사 후 지도들은 많은 non-coding variant의 GWAS 연관 신호가 bulk eQTL 목록이 포착하기 어려운 제한된 세포 유형이나 상태 또는 RNA 가공 층위에서 작용함을 함께 보여 줍니다.

---

## QTL 해석의 범위와 한계

QTL은 강력한 도구이지만 주의해야 할 한계가 있습니다.

### 연관과 인과의 구분

유의한 QTL은 variant가 분자 형질과 상관을 보인다는 뜻입니다. 그러나 상관만으로 그 variant가 직접 변화를 일으킨다고 증명할 수는 없습니다. 해당 variant가 진짜 원인 variant와 linkage disequilibrium 상태에 있거나 매개 인자를 통해 간접적으로 작용할 수도 있습니다.

예를 들어 유명한 *FTO* locus는 비만과 연관되어 있습니다. 그러나 실제 원인 기전은 *FTO* 자체가 아니라 에너지 대사에 관여하는 유전자 *IRX3*을 조절하는 원거리 인핸서에 있습니다. *FTO* locus에서 발견된 variant들은 실제 기능적 조절 요소와 연관된 표지자일 뿐입니다.

인과적 관계를 규명하려면 CRISPR perturbation이나 리포터 분석법(reporter assay) 같은 실험적 기능 검증(functional validation)이 필요하며 질병 GWAS 신호와의 colocalization 분석은 이러한 인과적 관계를 평가하는 데 추가적인 통계적 근거를 제공합니다.

### 조직 및 세포 유형 특이성

대부분의 QTL 효과는 생물학적 맥락에 따라 달라집니다. 어떤 variant는 특정 조직이나 세포 유형에서만 발현을 조절할 수 있습니다.

예를 들면 다음과 같습니다.
- 간의 *APOE* eQTL은 콜레스테롤 대사에 영향을 미칩니다.
- T 세포의 *IL2RA* eQTL은 면역 활성화에 영향을 미치지만 사이토카인 자극 이후에만 나타납니다.
- 지방 조직의 *KLF14* pQTL은 인슐린 민감도를 조절하지만 여성에게서만 나타납니다.

GTEx 같은 eQTL 데이터베이스가 조직별 자료를 제공하는 이유가 여기에 있습니다. 당뇨병 위험 variant를 이해하려면 뇌 eQTL이 아니라 췌도(pancreatic islet) eQTL을 살펴보아야 합니다.

### eQTL과 pQTL 사이의 불일치

RNA 수준과 단백질 수준은 상관을 보이지만 완벽히 일치하지는 않습니다. 많은 eQTL이 상응하는 pQTL을 갖지 않는 이유는 다음과 같습니다.

- **전사 후 조절**: mRNA 스플라이싱, 안정성, 세포 내 위치가 바뀌어도 단백질 양에는 변화가 없을 수 있습니다.
- **번역 효율**: 어떤 mRNA는 다른 mRNA보다 더 효율적으로 번역됩니다.
- **단백질 안정성**: 어떤 단백질은 합성 직후 빠르게 분해됩니다.

따라서 eQTL은 *잠재적으로* 단백질 수준의 변화로 이어질 수 있는 RNA 발현량의 유전적 차이를 보여 주는 반면 pQTL은 *실제* 단백질 수준의 유전적 차이를 보여 줍니다.

### 작은 효과 크기의 누적

대부분의 QTL은 효과가 크지 않습니다. 전형적인 *cis*-eQTL은 유전자 발현 분산의 5–20%를 설명합니다. *Trans*-QTL은 1% 미만을 설명합니다. pQTL은 추가 조절 층위가 유전 신호를 희석하기 때문에 locus당 1–5%로 더욱 작은 편입니다.

그러나 작은 효과도 중요합니다. 복합 형질은 효과 크기가 작은 수천 개의 variant에 의해 형성되며 이러한 유전적 효과가 누적됩니다. 이것이 바로 양적유전 조성(polygenic architecture)의 본질입니다.

### 통계적 과제

QTL mapping에는 수백만 개의 SNP-유전자 쌍 검정이 수반되므로 다중 검정 보정(multiple testing correction)이 필수적입니다. 집단 구조도 통제하지 않으면 허위 연관을 만들 수 있습니다. 또한 RNA-seq의 배치 효과(batch effect)나 단백체학(proteomics)의 측정 변동성 같은 측정 잡음이 실제 신호를 가리거나 거짓 신호를 부풀릴 수 있습니다.

큰 표본 크기가 도움이 됩니다. *Trans*-QTL과 rare variant 효과를 검출해 충분한 statistical power를 얻으려면 수만 개 이상의 시료가 필요합니다.

---

## QTL과 GWAS의 통합을 통한 원인 유전자 탐색

QTL의 진정한 힘은 GWAS와 결합할 때 발휘됩니다.

분석 흐름은 다음과 같습니다.

1. **GWAS 연관 영역 확인**: GWAS가 질병 연관 영역을 찾아냅니다(예: 알츠하이머병과 연결된 8번 염색체 영역).
2. **분자 QTL mapping**: eQTL/pQTL mapping에서 같은 variant들이 astrocyte의 *CLU* 발현에 영향을 미치는 것으로 나타납니다.
3. **Colocalization 검정**: **Colocalization** 분석으로 GWAS 신호와 QTL 신호가 같은 원인 variant에서 비롯되는지 검정합니다.
4. **원인 유전자 우선순위 선정**: 두 신호가 동일한 원인 variant를 공유할 가능성이 높다는 colocalization 결과가 얻어지면 *CLU*의 조절 변화가 알츠하이머병 위험을 매개할 가능성을 뒷받침하는 강력한 근거가 됩니다.

이 접근법으로 수백 개의 GWAS 연관 영역에서 원인 유전자가 밝혀졌습니다. QTL 자료가 없다면 GWAS는 genome상의 영역만 가리킬 뿐 그 영역의 어느 유전자가 실제로 중요한지 알려 주지 못합니다.

<iframe src="../assets/animations/colocalization.html" title="GWAS 신호와 eQTL 신호가 같은 원인 variant를 공유하는지 판별하는 원리" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![GWAS 신호와 eQTL 신호가 같은 원인 variant를 공유하는지 판별하는 원리](../assets/animations/colocalization.png)

</iframe>

이 애니메이션은 하나의 GWAS peak를 인근 두 유전자의 eQTL 신호와 비교합니다. 두 유전자 모두 그 영역에 eQTL을 가지므로 단순한 위치 겹침만으로는 구분할 수 없습니다. SNP별로 신호를 비교하면 차이가 드러납니다. 유전자 A에서는 양쪽 모두에서 같은 variant가 가장 강하지만 유전자 B에서는 GWAS와 eQTL이 linkage disequilibrium 상태에 있는 서로 다른 variant를 가리킵니다. Genotype과 p-value는 모의실험 값이라 원인 variant를 알고 있습니다. 실제 자료에서는 원인 variant를 모르므로 colocalization 검정이 두 신호가 하나의 원인 variant를 공유할 확률을 추정합니다. 높은 확률이 나오더라도 하나의 variant가 여러 형질에 독립적으로 영향을 줄 수 있으므로 그 유전자가 질병의 직접 원인임을 곧바로 증명하지는 못합니다.

Mendelian randomization은 여기서 한 발 더 나아갑니다. 유전적 variant를 도구 변수(instrumental variable)로 사용해 분자 형질을 바꾸면 질병 위험이 인과적으로 변하는지 검정합니다. 예를 들어 APOE 단백질 수준을 높일 때 알츠하이머병 위험이 낮아진다면 APOE가 치료 표적 후보임을 시사합니다.

---

## 시스템 생물학에서의 QTL과 조절 네트워크 구축

QTL은 고립되어 작동하지 않습니다. 전사인자, 신호 전달 경로, 염색질 변형 인자(chromatin modifier)가 상호작용하는 더 큰 조절 네트워크의 일부입니다.

eQTL, pQTL, 단백질-단백질 상호작용 자료를 통합하면 유전적 variant의 효과가 여러 분자 층위를 거쳐 어떻게 전달되는지 분석할 수 있습니다.

```
DNA variant → RNA 발현량(eQTL) → 단백질 수준(pQTL) → 경로 활성 → 세포 표현형 → 질환 위험
```

이러한 시스템 관점은 다음 요소를 드러냅니다.
- **핵심 조절 인자(master regulator)**: 수백 개의 하류 유전자에 영향을 미치는 전사인자 내 variant
- **공유 조절**: 같은 variant에 의해 공동 조절되는 유전자 모듈
- **경로 수준 효과**: Variant가 개별 유전자뿐 아니라 생물학적 과정 전체에 미치는 영향

예를 들어 면역 유전자의 variant는 종종 하나의 locus가 수십 개의 면역 반응 유전자에 영향을 미치는 *trans*-eQTL hotspot(빈번하게 연관 신호가 집중되는 영역)을 형성합니다. 이는 각 유전자에 독립적으로 작용하기보다 공유된 면역 경로를 조절함을 시사합니다(**그림30-4**).

![다층적 variant-질환 QTL 연쇄 경로와 GWAS-QTL 인과 해석](../assets/figures/ch30_fig04_qtl_gwas_cascade.png)

**그림 30-4. DNA variant에서 질병 위험까지의 다층 QTL 효과 전파와 GWAS 연관 영역의 인과적 해석.** (a) 대부분 non-coding 영역에 위치한 DNA variant의 genotype을 가산적 방식(0, 1, 2)으로 부호화하는 단계에서 시작하여 mRNA eQTL(남색; *cis* ±1 Mb는 발현 분산의 5–20%, *trans*는 1% 미만 설명; 49개 인간 조직 GTEx에서 GWAS 연관의 43%가 *cis*-eQTL과 colocalization)과 전사 후 조절에 의한 효과의 선별 및 변화(호박색; 번역 효율, 단백질 반감기, 번역 후 조절 때문에 eQTL 중 40–60%만 상응하는 pQTL로 이어짐)를 거쳐 혈장 및 뇌 pQTL(청록색; 보통 분산의 1–5% 설명, 개별 효과는 최대 30배; Hofmeister et al. 2025에서 59개 복합 형질과 14,000개 이상 pQTL에 걸친 30개 초과의 전체 부모 기원 효과 중 알려진 pQTL 4개가 유의한 POE를 보임)과 이후 단계의 질병 연관성(산호색; Niu et al. 2025의 33개 형질 41개 혈장 유전자, Wingo et al. 2025의 119개 뇌 세 요소 간 연결)으로 이어지는 시스템 생물학(systems biology) 연쇄 경로입니다. (b) 이 장의 인과 해석 절을 종합한 모식도입니다. 왼쪽은 알츠하이머병 GWAS 연관 영역(예: 8번 염색체)을 조직이 일치하는 astrocyte eQTL/pQTL(예: *CLU*)과 colocalization 및 Mendelian randomization(APOE 같은 단백질 수준 변화가 질병 위험을 바꾸는지 검정)으로 통합해 원인 유전자 후보의 우선순위를 정하는 과정을 보여 줍니다. 오른쪽은 연관이 인과를 증명하지 않음을 나타내며 *FTO* locus의 비만 GWAS tag SNP가 *FTO* 자체가 아니라 에너지 대사 유전자 *IRX3*을 조절하는 원거리 인핸서를 표시하고 있음을 보여 줍니다.

Bulk 및 단일핵 eQTL, 세포 맥락에 따른 ieQTL, 전사 후 3′aQTL, 발달기 pQTL, 유전체 각인과 관련된 pQTL, 다양한 ancestry의 pQTL에 이르는 모든 층위를 종합해 보면 분자 QTL mapping은 정적인 "유전자 → 질병" 도식을 기전적인 "variant → 조절 → 분자 형질 → 질병" 연쇄 경로로 바꾸어 놓습니다. 개별 *cis*-QTL과 *trans*-QTL은 대체로 분산의 작은 몫을 설명하고 RNA 수준의 변화가 단백질 양의 변화로 그대로 이어지지는 않지만 colocalization과 Mendelian randomization은 통계적 GWAS 신호에서 우선 검증할 원인 유전자와 약물 표적 후보를 도출합니다(**그림30-5**).

![장기와 맥락 특이적 분자 QTL 지도, 인간 뇌 단일핵 QTL 해상도 및 eQTL에서 pQTL로의 물리적 분자 선별 과정](../assets/figures/ch30_fig05_tissue_celltype_molecular_qtls.png)

**그림 30-5. 장기 및 맥락 특이적 분자 QTL 지도, 인간 뇌 단일핵 QTL 해상도 및 eQTL에서 pQTL로의 물리적 분자 선별 과정.** (a) 인체 장기 및 세포 맥락별 QTL 지도입니다. 뇌에서는 1,362명 다인종 기증자의 단백체 분석으로 119개 pQTL-단백질-형질 삼중 연결이 규명되었고(Wingo et al. 2025, 청록색) astrocyte *CLU* eQTL/pQTL이 알츠하이머병 GWAS 신호와 colocalization하며(산호색) 간의 *APOE* eQTL은 콜레스테롤 대사에 영향을 미칩니다(남색). 소아 및 청소년 2,147명의 혈장 단백체에서는 1,216개 단백질 중 3분의 1에서 최대 30배 효과의 발달기 pQTL이 확인되었고(*IGF1*, *CRP*, *ANGPTL3*, *APOE* 등; Niu et al. 2025, 청록색) T세포의 *IL2RA* eQTL은 사이토카인 자극 이후에만 면역 활성화에 영향을 미칩니다(남색). (b) 전전두피질(PFC) bulk 분석에서 상쇄되는 신호(회색 점선)를 주요 뇌 세포 유형으로 분리하면 2026년 단일핵 및 전사 후 QTL 세 층위가 드러납니다. 1,384명 560만(5.6 million) 세포핵의 단일핵 eQTL(sn-eQTL, astrocyte *RERE*–*AUTS2* *trans* 허브와 노화 eQTL; Zeng et al. 2026, 남색), 2,443명에서 36개 뇌 표현형과 연결된 세포 맥락 상호작용 eQTL(ieQTL, 9,306개 ieGene과 3,763개 ieLncRNA; Jia et al. 2026, 남색), 그리고 379명 200만(2 million) 세포에서 4,288개 유전자와 168개 GWAS locus를 연결한 3′ 선택적 폴리아데닐화 QTL(3′aQTL, 파킨슨병에서 *SNCA* 3′ UTR isoform과 전사산물 위치를 바꾸는 변이 포함; Nan et al. 2026, 하늘색)입니다. (c) eQTL 중 40–60%만 상응하는 pQTL로 이어지는 물리적 분자 경로입니다. mRNA 양에 작용하는 유전 효과(*cis*-eQTL, 분산의 5–20%; 남색)는 리보솜 번역 효율, 단백질 반감기와 빠른 분해, 번역 후 조절 및 분비(호박색 관문)를 거치며 일치하는 pQTL(locus당 분산 1–5%, 개별 효과 최대 30배; 청록색)과 완충 및 불일치 단백질 출력(회색)으로 갈라집니다.

그러나 수백만 세포핵 규모의 QTL 지도, 후성유전체 프로필(epigenomic profile), genome 전반의 Perturb-seq 스크리닝조차 가능한 모든 유전적 variant, 세포 상태, 화학적 또는 유전적 perturbation(유전자 조작, 약물 처리, 외부 자극 등으로 생물학적 상태를 변화시키는 개입)의 아주 작은 단면만 표본으로 삼을 뿐입니다. 이 책 전체에서 배운 진화적 DNA 및 단백질 서열 보존, 염색질의 조절 문법(regulatory chromatin grammar), 단일세포 전사체 지도(single-cell transcriptomic atlas), 실험적 perturbation을 살아 있는 세포를 예측하는 계산 모델 안에 하나로 통합할 수 있을까요? 31장은 그 최전선인 진화 파운데이션 모델과 AI 가상세포(AI virtual cell)를 살펴보며 이 책을 마무리합니다.

