# 18장. 전장 유전체 연관 분석(GWAS) 입문

앞선 여러 장에서 복합 형질(complex trait)의 이론을 차근차근 쌓아 왔습니다. 대부분의 형질은 작은 가산적 효과(additive effect)를 지닌 수천 개의 유전적 variant가 빚어내는 양적유전 형질(polygenic trait)이며 분산을 유전 성분(genetic component)과 환경 성분(environmental component)으로 나눌 수 있다는 사실도 배웠습니다. 이제 실용적인 질문으로 넘어가 봅시다. 그 수천 개의 variant를 실제로 어떻게 *찾아낼* 수 있을까요?

바로 여기에 **전장 유전체 연관 분석**(genome-wide association study, GWAS)이 등장합니다. GWAS는 복합 형질과 연관된 유전적 variant를 발굴하는 핵심 방법입니다. 키, 심장병, 자폐 등 어떤 형질을 연구하든 보통 GWAS가 첫걸음이 됩니다. 관심 있는 형질과 상관관계를 보이는 위치를 찾기 위해 DNA의 수백만 개 지점을 훑는 genome 전역 탐색과 같습니다.

GWAS가 수백만 건의 genotype 비교를 생물학적 이해로 바꾸는 과정을 따라가 봅시다. 연관 검정(association testing)의 작동 원리, **맨해튼 플롯**(Manhattan plot)과 **분위수-분위수**(quantile-quantile, QQ) 플롯으로 진짜 신호와 교란을 가려내는 방법, 최신 단일핵 조절 아틀라스(single-nucleus regulatory atlas)와 딥러닝 variant 예측 모델을 포함한 **pathway enrichment 분석** 및 **세포 유형 분석**(cell type analysis)으로 non-coding variant를 표적 유전자(target gene)에 연결하는 과정, 그리고 **polygenic score**가 작은 효과들을 합산해 위험을 예측하는 방식과 이를 의료 현장에 도입할 때의 윤리적 과제를 함께 살펴봅니다.

---

## GWAS의 개념

**GWAS**는 전장 유전체 연관 분석(genome-wide association study)의 약자입니다. 핵심 질문은 단순합니다. 특정 유전적 variant가 어떤 형질을 가진 사람들에게서 가지지 않은 사람들보다 더 흔하게 나타나는가 하는 물음입니다.

여기서 주로 다루는 variant는 DNA 서열의 한 글자 차이인 **단일 염기 다형성**(single-nucleotide polymorphism, SNP)입니다. 이들은 집단의 최소 1% 이상에서 발견되는 common variant이며 멘델 질환(Mendelian disorder)을 일으키는 rare mutation이 아니라 사람들 사이의 일상적인 유전적 차이를 구성합니다.

실제 GWAS는 다음과 같이 진행됩니다. 먼저 해당 형질이나 질환이 있는 **case군**(case group)과 없는 **대조군**(control group) 두 집단을 모읍니다. 그다음 두 집단의 genome 전역에 걸쳐 수백만 개 SNP의 genotype을 결정하고 두 집단 사이의 allele 빈도를 비교합니다. 특정 SNP allele이 대조군보다 case군에서 더 흔하다면 그 SNP가 형질과 연관되어 있음을 시사합니다(**그림18-1a**).

2000년대 중반 GWAS가 가능해지기 전까지 유전학 연구는 주로 하나의 mutation이 질환을 일으키는 낭포성 섬유증(cystic fibrosis)이나 겸상적혈구병(sickle cell disease) 같은 멘델 질환 가계의 rare mutation에 집중했습니다. GWAS는 작은 가산적 효과를 지닌 common variant 역시 중요함을 보여 주며 판도를 바꾸었습니다. Fisher의 1918년 양적유전 모형(polygenic model)을 당시에는 상상할 수 없었던 규모로 입증한 것입니다.

---

## GWAS의 작동 원리

일반적인 GWAS는 **수십만 개에서 수백만 개의 SNP**를 검정합니다. 최신 유전형 분석 칩(genotyping array)은 약 500,000개에서 100만 개(1 million)의 SNP를 직접 측정하며 genotype imputation(참조 haplotype을 바탕으로 미측정 유전형을 통계적으로 추정하는 기법)은 linkage disequilibrium(서로 다른 locus의 allele 간 비무작위적 상관) 패턴을 바탕으로 수백만 개를 추가로 추론합니다.

각 SNP에 대해 형질과의 연관성을 확인하는 통계 검정을 수행합니다. 그 결과로 나오는 **p-value**는 0과 1 사이의 숫자로 그 SNP에 실제로 아무 효과가 없을 때 관찰된 결과가 얼마나 이례적인지를 알려 줍니다.

많은 사람이 p-value를 혼동하므로 그 의미를 차분히 풀어 봅시다.

### Null hypothesis의 이해

통계학에서는 먼저 효과가 없다고 가정하고 출발하며 이를 **null hypothesis**(귀무가설, H₀)라고 합니다. GWAS에서 null hypothesis는 "이 SNP는 형질에 진정한 효과가 없으며 환자군과 대조군의 차이는 순전히 우연한 잡음일 뿐이다"라고 진술합니다.

반대로 **대립가설**(alternative hypothesis, H₁)은 "이 SNP는 형질과 연관되어 있으며 관찰된 차이는 우연이 아니라 실제 현상이다"라고 진술합니다.

여기서 핵심은 H₁이 참임을 직접 증명할 수는 없다는 점입니다. 우리가 할 수 있는 일은 H₀가 참이라고 가정할 때 관찰된 검정통계량과 같거나 그보다 더 극단적인 결과가 나타날 확률을 계산하는 것뿐이며 바로 그 확률이 p-value입니다.

법정에 비유해 봅시다. 피고인(SNP)은 유죄(형질과 연관)가 입증되기 전까지 무죄(효과 없음)로 추정됩니다. p-value는 증거의 무게와 같습니다. p-value가 0.00001처럼 아주 작다면 무죄 가정에 반하는 증거가 매우 강하다는 뜻입니다. SNP에 실제로 아무 효과가 없다면 이토록 극단적인 자료가 나올 가능성은 거의 없으므로 그 SNP가 형질과 연관되었을 가능성이 높다고 결론 내립니다.

<iframe src="../assets/animations/shuffled-labels.html" title="p-value가 측정하는 것: 환자군과 대조군 표지 무작위 섞기" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![p-value가 측정하는 것: 환자군과 대조군 표지 무작위 섞기](../assets/animations/shuffled-labels.png)

</iframe>

이 애니메이션은 null hypothesis를 직접 시험합니다. 어떤 SNP에 효과가 없다면 "환자군"과 "대조군"이라는 표지는 그 allele과 무관하므로 같은 사람들을 무작위로 나누어도 비슷한 차이가 나올 것입니다. 시뮬레이션된 80명을 1,000번 무작위로 나누어 우연만으로 어느 정도의 차이가 생기는지 확인하며 실제 두 집단만큼 또는 그보다 더 큰 차이가 나온 비율이 곧 p-value입니다(**그림18-1b**). 실제 GWAS 소프트웨어는 무작위 섞기 대신 수학 공식으로 이 값을 계산하지만 의미는 똑같습니다.

다만 주의할 점이 있습니다. "H₀를 기각한다"는 것이 인과관계(causation)를 증명하지는 않습니다. 단지 관찰된 패턴이 우연만으로 생겼을 가능성이 매우 낮다는 뜻일 뿐입니다. 해당 SNP는 형질에 직접 작용해서 연관될 수도 있고 실제 인과 variant와 강하게 연관되어 함께 유전되기 때문이거나 어떤 교란 요인(confounding factor) 때문일 수도 있습니다.

### 다중 검정 문제

이제 100만 개(1 million)의 SNP를 검정하는 GWAS를 수행한다고 가정해 봅시다. 여러 과학 분야에서 널리 쓰이는 유의성 기준값(significance threshold)인 p < 0.05를 그대로 적용하면 100만 개 SNP 모두 실제 연관성이 없다고 가정할 때 우연만으로 약 **50,000개의 위양성**(false positive)이 발생할 것으로 기대됩니다(**그림18-1c**). 어느 결과가 진짜인지 도저히 가려낼 수 없는 재앙이 벌어집니다.

이를 막기 위해 GWAS에서는 훨씬 엄격한 **genome-wide significance 기준**(genome-wide significance threshold)을 적용합니다.

```
p < 5 × 10⁻⁸
```

여기서 p는 개별 SNP 검정의 p-value이며 기준값 5 × 10⁻⁸은 0.00000005, 즉 1억(100 million) 번 중 5번 수준입니다. 이는 독립적인 100만 회 검정에 대한 **Bonferroni correction**(다중 검정에서 전체 위양성 오류율을 통제하기 위해 기준값을 검정 횟수로 나누는 보정 방법)과 대략 맞먹습니다. 다소 보수적이지만 위양성 비율을 낮게 유지해 줍니다.

따라서 GWAS 결과에서 p < 5 × 10⁻⁸을 만족하는 신호를 본다면 표본추출에 따른 잡음(sampling noise)이 아니라 실제 연관성을 반영할 가능성이 높다고 신뢰할 수 있습니다.

![Allele 점을 두 개씩 단 붉은 사람 40명과 푸른 사람 40명, 무작위로 나눈 차이의 막대그래프, 작은 네모 격자 두 개(하나에만 붉은 네모가 있음)](../assets/figures/ch18_fig01_association.png)

**그림 18-1. Allele의 수에서 유의성 기준까지.** (a) 사람마다 SNP를 두 copy 지닙니다. G allele(노란색)은 대조군(80개 중 30개)보다 환자군(80개 중 50개)에서 더 흔합니다. (b) 같은 80명을 1,000번 무작위로 나누었습니다. 실제 차이(25%포인트)와 같거나 그보다 큰 차이는 방향과 관계없이 한 번만 나왔으므로 p는 약 0.001입니다. (c) 네모 하나는 SNP 1,000개입니다. SNP 100만 개(one million) 가운데 효과가 있는 것이 하나도 없어도 약 5%는 p < 0.05를 통과합니다(붉은색). Genome-wide significance 기준을 통과하는 것은 대개 없습니다. (a)와 (b)는 시뮬레이션한 자료입니다.

<iframe src="../assets/interactive/ch18-multiple-testing.html" title="GWAS 다중 검정 위양성 계산과 전장 유전체 유의성 임계값 인터랙티브 모형" loading="lazy" style="display:block;width:100%;height:628px;margin:1.5em 0 1em;border:0">

![검정 SNP 수와 유의수준 변화에 따른 null distribution p-value 산점도(p = 5 × 10⁻⁸ 기준 포함)와 기대 위양성 개수를 표시한 화면](../assets/interactive/ch18-multiple-testing.png)

</iframe>

단일 검정에서 1,000,000개 동시 SNP 검정으로 규모가 커지면 통상적인 p < 0.05 기준만으로 귀무가설 아래 약 50,000개의 위양성이 발생하므로 약 100만 개 독립 haplotype 블록에 맞춘 Bonferroni 기준 p < 5 × 10⁻⁸이 필요합니다.

---

## GWAS 결과 시각화: 맨해튼 플롯과 QQ 플롯

GWAS는 각 SNP마다 하나씩 수백만 개의 p-value를 쏟아 냅니다. 이 방대한 자료를 어떻게 한눈에 이해할까요? 주로 맨해튼 플롯과 QQ 플롯 두 가지 그림을 사용합니다.

### 맨해튼 플롯

**맨해튼 플롯**(Manhattan plot)은 GWAS 결과를 상징하는 시각화입니다. 우뚝 솟은 peak들이 뉴욕 맨해튼의 마천루 스카이라인을 닮아 이런 이름이 붙었습니다. 각 점은 하나의 SNP를 나타내며 가로축(x축)에는 염색체 위치(1번, 2번, 3번 염색체 순서)가 배치됩니다. 세로축(y축)은 통계적 유의성을 **−log₁₀(p-value)** 값으로 표시합니다.

왜 −log₁₀을 쓸까요? p-value는 0.000001처럼 매우 작은 숫자여서 로그 척도로 변환하면 훨씬 다루기 쉽기 때문입니다. p-value가 0.05이면 −log₁₀(0.05) ≈ 1.3이 됩니다. Genome-wide significance 기준인 5 × 10⁻⁸은 −log₁₀(5 × 10⁻⁸) ≈ 7.3이 됩니다. 따라서 y축 값이 클수록 더 강한 통계적 유의성을 뜻합니다.

y ≈ 7.3에 그은 수평 점선이 genome-wide significance 기준선입니다. 이 선 위로 솟아오른 SNP들이 주목해야 할 대상이며 배경 잡음 위로 우뚝 솟은 "마천루"에 해당합니다(**그림18-2a**).

<iframe src="../assets/animations/association-peak.html" title="맨해튼 플롯에서 이웃한 SNP들이 함께 치솟는 이유" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![맨해튼 플롯에서 이웃한 SNP들이 함께 치솟는 이유](../assets/animations/association-peak.png)

</iframe>

이 애니메이션은 하나의 마천루가 왜 수많은 점으로 이루어지는지 보여 줍니다. 염색체에서 가까이 놓인 SNP들은 함께 유전되는 경향이 있으므로 그중 한 SNP의 특정 allele이 환자군에서 더 높은 빈도로 관찰되면 이웃한 SNP의 특정 allele 역시 환자군에서 높은 빈도로 관찰되는 경우가 많습니다. 가까이 있는 allele들 사이의 이러한 상관관계가 바로 **linkage disequilibrium**입니다. 따라서 하나의 GWAS peak는 특정 영역을 가리키며 가장 높이 솟은 SNP가 반드시 형질에 직접 작용하는 인과 SNP(causal SNP)인 것은 아닙니다(**그림18-2b**). 화면의 염색체는 시뮬레이션으로 만들었으며 각 p-value는 화면에 보이는 160개 염색체에서 계산했습니다.

![22개 염색체를 따라 늘어선 점과 점선 위로 솟은 peak 세 개, 환자군과 대조군의 염색체를 쌓은 그림과 SNP 9개를 두른 붉은 상자](../assets/figures/ch18_fig02_manhattan.png)

**그림 18-2. 맨해튼 플롯과 그 peak 하나.** 두 패널 모두 시뮬레이션입니다. (a) 점 하나는 SNP 하나이고 이웃한 염색체는 파란색의 짙기가 다릅니다. 기준선(점선)을 넘은 SNP는 붉은색입니다. (b) 세로줄 하나는 SNP 하나이고 얇은 가로줄 하나는 염색체 한 copy입니다. 짙은 파란색과 옅은 파란색은 서로 다른 allele입니다. 붉은 상자 안의 SNP는 함께 유전되는 일이 많아 여러 SNP가 환자군에서 함께 더 흔합니다. 위 그래프에서 붉은색이 짙을수록 이 시뮬레이션에서 질환에 영향을 주는 SNP와 상관이 높고 회색이면 상관이 거의 없습니다.

실제 연구 사례를 살펴봅시다. 심장 근육이 약해지고 늘어나는 심장 질환인 확장성 심근병증(dilated cardiomyopathy, DCM)의 대규모 GWAS에서는 **환자 14,256명**과 **대조군 1,199,156명**을 분석했습니다. 관련 심장 영상 형질을 결합한 다형질 공동 분석인 MTAG(multi-trait analysis of GWAS)와 함께 이 연구는 DCM과 연관된 **80개의 GWAS 연관 영역**(genomic loci)을 규명했습니다. 이 중 다수는 심장 근육 기능에 관여하는 *MAP3K7*, *NEDD4L*, *SSPN* 같은 유전자 부근에 모여 있었습니다([Zheng et al. 2024, Nature Genetics](https://doi.org/10.1038/s41588-024-01952-y), **그림18-3**).

![1번에서 22번 염색체에 걸친 확장성 심근병증 GWAS와 MTAG 연관성의 가로형 맨해튼 플롯](../assets/figures/Zheng2024-NatGenet-Fig2.png)

**그림 18-3. 새롭게 발견된 연관 영역과 기존에 보고된 연관 영역을 규명한 확장성 심근병증 GWAS 맨해튼 플롯.** 각 점은 하나의 SNP를 나타냅니다. 이 맨해튼 플롯은 옆으로 눕힌 형태여서 1–22번 염색체가 가운데를 따라 세로로 놓이고 −log₁₀(p-value)가 가로축으로 뻗어 나가므로 중심에서 멀리 떨어진 점일수록 연관성의 통계적 유의성이 높습니다. 왼쪽은 DCM GWAS 결과이고 오른쪽은 관련 심장 영상 형질 정보를 결합한 MTAG 결과입니다. 빨간색 peak는 새로 발견된 연관 locus, 주황색 peak는 기존에 알려진 연관 locus를 표시합니다. Source: Zheng, S. L. et al. (2024). Genome-wide association analysis provides insights into the molecular etiology of dilated cardiomyopathy. *Nature Genetics*, 56(12):2646–2658 ([DOI](https://doi.org/10.1038/s41588-024-01952-y)). License: CC BY 4.0.

<iframe src="../assets/interactive/ch18-manhattan-explorer.html" title="1번부터 22번 염색체 대표 연관 피크를 탐색하는 GWAS 맨해튼 플롯 인터랙티브 모형" loading="lazy" style="display:block;width:100%;height:614px;margin:1.5em 0 1em;border:0">

![−log₁₀(p) = 7.3 기준선 위로 솟은 1~22번 염색체 대표 GWAS 연관 피크들을 선택해 보는 화면](../assets/interactive/ch18-manhattan-explorer.png)

</iframe>

전장 유전체 유의성 기준선(−log₁₀p = 7.3) 위로 솟아오른 각 마천루 모양 피크는 단일 variant 하나가 아니라 linkage disequilibrium(LD)으로 함께 묶여 유전되는 연관 locus 주변 SNP 집단을 반영합니다.

### 분위수-분위수(QQ) 플롯

**분위수-분위수**(quantile-quantile, QQ) 플롯은 품질 관리(quality control, QC) 도구입니다. 관찰된 p-value 분포가 null hypothesis 아래에서 기대되는 분포와 일치하는지 점검합니다.

작동 원리는 다음과 같습니다. 어느 SNP에도 실제 효과가 없다면 모든 p-value는 0부터 1까지 어느 구간에도 동일한 비율로 퍼지는 균등분포(uniform distribution)를 따릅니다. QQ 플롯에서는 가로축에 **기대되는 −log₁₀(p)**(모든 SNP가 귀무 상태일 때 예상되는 값)를, 세로축에 **관찰된 −log₁₀(p)**(실제 분석에서 얻은 값)를 그립니다.

모든 SNP에 효과가 없다면 점들이 대각선(y = x) 위에 놓입니다(**그림18-4a**). 실제 연관성이 있다면 오른쪽 상단 꼬리 부분에서 점들이 위쪽으로 치솟는데 이는 가장 유의한 SNP들이 우연으로 기대되는 수준보다 훨씬 더 유의하기 때문입니다(**그림18-4b**). 이는 진짜 신호를 찾아냈다는 좋은 징후입니다.

반면 상단 꼬리뿐 아니라 분포 *전체*가 곡선 전반에 걸쳐 위로 들려 있다면 문제가 있습니다. 이는 대개 **population stratification**(유전적 계통 배경이 다른 집단이 섞여 거짓 연관성이 생기는 현상) 같은 **교란**(confounding)을 시사합니다. 환자군과 대조군이 서로 다른 유전적 계통(ancestry) 배경에서 모집되어 집단 간 유전적 차이가 허위 연관성을 만들어 낼 때 이런 현상이 생깁니다(**그림18-4c**). 현대 GWAS 방법은 주성분(principal component)이나 linear mixed model(LMM, 개인 간 유전적 연관 구조를 반영해 교란을 통제하는 통계 모형)을 사용해 이를 보정합니다.

![두 색으로 나타낸 환자군과 대조군 세 쌍, 점이 점선을 따르거나 끝에서만 벗어나거나 거의 처음부터 위로 벗어나는 그래프 세 개](../assets/figures/ch18_fig04_qq.png)

**그림 18-4. QQ 플롯의 세 가지 모양.** 그래프마다 시뮬레이션한 SNP 100,000개이며 점선은 y = x입니다. 사람의 두 색은 서로 다른 유전적 계통입니다. (a) 효과가 있는 SNP가 없습니다. (b) 소수의 SNP에만 효과가 있어 곡선의 끝만 올라갑니다. (a)와 (b)에서는 두 계통의 비율이 환자군과 대조군에서 같습니다. (c) 계통의 비율이 환자군과 대조군에서 달라 질환에 영향을 주는 SNP가 없는데도 곡선 전체가 올라갑니다. 8보다 큰 값은 표시하지 않았습니다.

DCM 연구의 QQ 플롯은 양호했습니다. 대부분의 점이 대각선 위에 놓였고 통계적으로 유의한 80개 연관 영역이 위치한 꼬리 부분에서만 위로 꺾였습니다. 이는 발견된 연관 신호가 전반적인 교란에 의해 발생했을 가능성이 낮고 실제 연관성을 반영할 가능성이 높음을 뒷받침합니다.

요약하면 맨해튼 플롯은 연관 신호가 *어디에* 있는지 알려 주고 QQ 플롯은 그 결과를 *신뢰할 수 있는지* 알려 줍니다(**그림18-2**, **그림18-4**).

<iframe src="../assets/interactive/ch18-qq-plot.html" title="잘 통제된 GWAS와 교란된 GWAS의 QQ 플롯 및 λ 값을 대비하는 인터랙티브 모형" loading="lazy" style="display:block;width:100%;height:590px;margin:1.5em 0 1em;border:0">

![정상 GWAS(λ 약 1.00)와 교란된 GWAS(λ 약 1.45)의 기대 대 관측 음의 로그 p-value 곡선을 비교한 화면](../assets/interactive/ch18-qq-plot.png)

</iframe>

관측 p-value가 귀무 대각선에서 어느 지점부터 벗어나는지 점검하면 꼬리 구간에서만 신호가 올라가는 정상 GWAS(유전체 인플레이션 계수 λ ≈ 1.00)와 population stratification 등으로 전체가 조기 상승하는 교란 GWAS(λ ≈ 1.45)를 구별할 수 있습니다.

---

## 생물학적 해석: 경로, 세포 유형, 기능적 수렴

80개의 연관 locus를 찾아낸 것은 고무적이지만 이는 생물학적으로 무엇을 의미할까요? Genome 전역에 흩어진 이 수많은 SNP가 어떻게 심장 질환에 기여할까요?

바로 이 지점에서 **pathway enrichment 분석**과 **세포 유형 분석**이 등장합니다. DCM 연구진은 DCM과 연관된 80개 locus 인근에서 **62개 후보 유전자**(candidate gene)를 우선 선정한 뒤 이 유전자들이 공통된 기능을 공유하는지 물었습니다.

답은 예였습니다. 62개 유전자는 다음과 관련된 경로에서 enrichment를 보였습니다.
- **근육 구조**(근육세포의 수축 단위인 근절, sarcomere)
- **세포 접착**(cell adhesion, 심장 근육세포들이 서로 단단히 붙어 있는 방식)
- **세포외기질**(extracellular matrix, ECM)의 조직화(organization, 심장 조직을 지탱하는 뼈대의 형성과 배열)

이 모두는 심장 근육의 구조적 완전성을 유지하는 핵심 요소입니다. ECM이 약해지거나 세포가 제대로 접착하지 못하면 심장이 효율적으로 수축하지 못해 DCM으로 이어집니다(**그림18-5**).

![22개 염색체의 표시에서 나온 선이 모이는 심장, 근육세포 두 개와 그 사이의 연결과 물결 모양 섬유와 방추형 세포 세 개를 확대한 상자](../assets/figures/ch18_fig05_converge.png)

**그림 18-5. 여러 locus와 하나의 조직.** (a) 확장성 심근병증과 연관된 80개 locus는 여러 염색체에 있습니다. 표시의 위치는 예시이고 이웃한 염색체는 파란색의 짙기가 다릅니다. (b) 이 locus 근처의 후보 유전자 62개에는 근육 구조(근절, 검은 선 사이의 붉은 필라멘트와 푸른 필라멘트), 세포 접착(두 근육세포를 잇는 초록색 연결), 섬유아세포가 만드는 세포외기질(노란 섬유)에 관여하는 유전자가 우연히 기대되는 것보다 많습니다. Zheng et al. (2024)에 근거해 그렸습니다.

연구진은 또한 단일핵 RNA 시퀀싱(single-nucleus RNA sequencing)을 활용해 어떤 세포 유형이 이 유전자들을 발현하는지 조사했습니다. 그 결과 여러 위험 관련 유전자(risk gene)가 특정 **세포 상태**(cell state)에 있는 **심근세포**(cardiomyocyte, 심장의 근육세포)와 **섬유아세포**(fibroblast, ECM을 생성하는 세포)에서 높은 수준으로 발현된다는 사실이 밝혀졌습니다. 이러한 세포 유형 특이성(cell type specificity)은 심장의 *어떤 세포 유형에서* 유전적 위험의 효과가 나타나는지에 대한 단서를 제공합니다.

이는 **기능적 수렴**(functional convergence)의 사례입니다. 80개 연관 locus가 genome 전역에 흩어져 있지만 이들과 연결된 후보 유전자들은 공통된 생물학적 경로로 수렴하는 양상을 보입니다. 같은 건물로 들어가는 서로 다른 80개의 출입구처럼 결국 모두 한곳으로 모입니다(**그림18-6**).

![확장성 심근병증 위험 관련 locus의 조직, 세포 유형 및 유전자 발현 enrichment 분석](../assets/figures/Zheng2024-NatGenet-Fig5.png)

**그림 18-6. 확장성 심근병증 위험과 연결된 조직 및 심장 세포 유형.** (a) 인체 조직 전반에서 DCM 유전 신호의 enrichment 양상으로 심장 조직에서 가장 강하게 정점을 이룹니다. (b) 심장 세포 유형별 enrichment 결과로 심근세포, 혈관벽세포(mural cells, 작은 혈관을 감싸는 세포), 섬유아세포가 두드러집니다. (c) 심장 세포 유형별 우선 선정 유전자의 발현 강도입니다. (d) DCM 심장에서 우선 선정 유전자의 differential expression(정상 심장과 비교해 유전자 발현량이 유의하게 달라지는 현상)입니다. (e, f) 섬유아세포, 심내막(endocardium), 심근세포 사이의 세포 간 신호 전달(intercellular signaling) 상호작용입니다. 수많은 locus와 유전자가 관여함에도 신호들은 심장 근육 구조를 유지하는 기전으로 일관되게 수렴합니다. Source: Zheng, S. L. et al. (2024). Genome-wide association analysis provides insights into the molecular etiology of dilated cardiomyopathy. *Nature Genetics*, 56(12):2646–2658 ([DOI](https://doi.org/10.1038/s41588-024-01952-y)). License: CC BY 4.0.

### Non-coding locus와 표적 유전자 및 세포 유형의 연결

대부분의 GWAS 연관 신호는 단백질 코딩 엑손(exon)을 직접 변화시키는 variant가 아니라 non-coding 조절 DNA 영역에 위치한 variant에서 나타나므로 linkage disequilibrium 때문에 어느 variant가 실제 원인인지, 어느 표적 유전자를 조절하는지, 어떤 세포 유형에서 작용하는지 가리기가 어렵습니다. 기존의 bulk tissue(여러 세포가 섞인 조직을 개별 세포로 구분하지 않고 분석하는 시료) 발현 연구는 조절 variant가 희귀한 세포 집단에서만 작용하거나 해당 유전자의 전체 전사산물 양을 변화시키는 대신 mRNA 가공(mRNA processing) 과정에 영향을 미칠 때 이러한 연결 고리를 놓치곤 합니다.

최근의 단일핵 유전 아틀라스는 **colocalization**(GWAS 신호와 분자 조절 신호가 동일한 기저 인과 variant를 공유하는지 통계적으로 평가하는 분석)을 통해 이 두 사각지대를 모두 해결합니다(**그림18-7a**). 다양한 유전적 계통(multi-ancestry)을 지닌 인간 전전두피질(prefrontal cortex) 시료 기증자 1,384명의 단일핵 560만 개(5.6 million)에서 유전자 발현량의 차이와 연관된 locus인 **eQTL**(expression quantitative trait locus)을 지도화한 연구에서는 bulk 조직 분석에서는 검출되지 않던 질환 신호와 colocalization하는 노화에 따라 효과가 달라지는 eQTL(dynamic aging eQTL)과 *trans*-eQTL 허브(예: 뇌의 별 모양 교세포인 astrocyte의 *RERE*–*AUTS2*)가 규명되었습니다([Zeng et al. 2026, Nature Genetics](https://doi.org/10.1038/s41588-026-02733-5), **그림18-7b**). 전사산물 총량 너머를 살핀 또 다른 연구에서는 379명의 뇌에서 얻은 단일핵 200만 개(2 million) 아틀라스를 바탕으로 **3′ 비번역 영역**(3′ untranslated region, 3′ UTR) 내 polyadenylation site의 선택 차이와 연관된 locus인 **3′aQTL**(3′ alternative polyadenylation quantitative trait locus)을 4,288개 유전자에서 지도화했습니다. 이를 통해 파킨슨병(Parkinson disease)에서 *SNCA* 3′ UTR isoform 선택과 세포 내 위치를 조절하는 variant를 포함해 기존 bulk eQTL 연구가 놓쳤던 뇌 관련 형질의 GWAS 연관 영역 168개를 alternative polyadenylation 조절 기전과 연결했습니다([Nan et al. 2026, Nature Genetics](https://doi.org/10.1038/s41588-026-02758-w), **그림18-7c**).

실험적 QTL 아틀라스와 함께 서열-기능(sequence-to-function) 딥러닝 모델도 이제 non-coding variant 해석을 genome 전역 규모로 확장하고 있습니다. **AlphaGenome 2**([Gayoso et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.11.765857))는 단일세포 및 bulk 분석에 해당하는 510개 조건에서 6,825,839개의 single-nucleotide variant(SNV)에 대해 variant의 효과 방향을 예측하고 해당 효과가 어떤 세포 유형과 관련되는지 평가하며 39,323개의 단백질 코딩 유전자와 긴 비코딩 RNA(long non-coding RNA, lncRNA) 유전자를 아우르는 640개 조건 전장 유전체 enhancer-to-gene(E2G) 아틀라스와 결합되어 있습니다. 단일핵 eQTL 및 3′aQTL colocalization을 조건 특이적 조절 모델과 결합하면 통계적 GWAS peak를 검증 가능한 조절 가설로 전환할 수 있으며(**그림18-7d**) 이 분자 도구들은 5부에서 깊이 다룹니다.

![나란히 맞거나 어긋난 peak 두 쌍, 초록색 네 개가 섞인 점 40개와 막대그래프 두 개, 끝이 짧거나 긴 mRNA, enhancer와 promoter가 만나는 DNA 고리](../assets/figures/ch18_fig07_noncoding.png)

**그림 18-7. Non-coding variant에서 유전자와 세포 유형까지.** (a)와 (b)의 자료는 원리를 보여 주려고 지어낸 것이며 별은 variant입니다. (a) 질환 위험의 peak(파란색)와 유전자 활성의 peak(초록색)는 인과 variant가 같을 수도 있고 가까이 있는 서로 다른 variant일 수도 있습니다. 점선은 질환의 인과 variant가 있는 위치입니다. (b) 이 variant는 astrocyte(초록색)에서만 작용하며 여기서는 핵 40개 가운데 4개입니다(나머지는 회색). 모든 핵을 평균하면 genotype에 따른 차이가 거의 사라집니다. (c) 3′ UTR(노란색)의 variant는 mRNA가 끝나는 위치를 바꾸어 짧은 mRNA나 긴 mRNA를 더 많이 만들게 할 수 있습니다. 검은 점은 5′ cap이고 물결선은 poly(A) 꼬리입니다. (d) Enhancer(노란색)의 variant는 멀리 있는 유전자의 활성을 바꿀 수 있습니다. DNA가 고리를 이루어 enhancer가 promoter(초록색) 가까이 오기 때문입니다. 보라색은 그 사이의 단백질입니다.

---

## Polygenic score(PGS)

우리는 DCM과 연관된 80개 locus를 찾았습니다. 각 locus는 질환 위험에 아주 조금씩 기여합니다. 이 모든 정보를 합쳐 개인에게 유용한 지표로 만들려면 어떻게 해야 할까요?

여기서 **polygenic score**(PGS)가 등장합니다. 질환 위험에 적용할 때는 **polygenic risk score**(PRS)라고도 불리는 polygenic score는 개인이 가진 모든 risk allele의 효과를 합산해 누적 유전적 위험을 정량화합니다.

계산 원리는 다음과 같습니다. 점수에 포함되는 각 SNP마다 GWAS가 해당 effect allele(효과 크기를 정의할 때 기준이 되는 allele)의 효과 크기(effect size)를 알려 줍니다. 각 SNP에서 개인이 가진 effect allele의 copy 수에 해당 allele의 효과 크기를 곱한 뒤 모든 SNP에 대해 이를 합산합니다(**그림18-8a**). 그 결과로 나오는 하나의 숫자가 그 사람의 DCM에 대한 유전적 liability(genetic liability, 질환 발생의 기저에 존재한다고 가정하는 연속적인 잠재 소인)를 나타냅니다.

<iframe src="../assets/animations/polygenic-score.html" title="Risk allele에서 polygenic score로, 점수에서 질환 위험으로 이어지는 과정" loading="lazy" style="display:block;width:100%;height:526px;margin:1.5em 0 1em;border:0">

![Risk allele에서 polygenic score로, 점수에서 질환 위험으로 이어지는 과정](../assets/animations/polygenic-score.png)

</iframe>

이 애니메이션은 시뮬레이션된 12개 SNP로 점수를 계산한 뒤 시뮬레이션된 500명을 점수 순으로 줄 세웁니다(**그림18-8b**). 점수가 높아질수록 질환자가 더 흔해지지만 모든 구간에서 질환자가 나타나며 점수 상위 10%에 속한 사람들 가운데서도 대부분은 해당 질환이 없습니다(**그림18-8c**). 여기서는 질환자 수를 셀 수 있도록 실제 DCM보다 질환을 훨씬 흔하게 설정했습니다.

![SNP 12개의 효과 막대와 allele 점과 그 합, 점수가 낮은 쪽에서 높은 쪽으로 늘어선 500명의 점, 붉은 점이 점점 늘어나는 50명씩의 묶음 열 개](../assets/figures/ch18_fig08_score.png)

**그림 18-8. 한 사람과 500명의 polygenic score.** 모두 시뮬레이션한 자료이며 애니메이션의 자료와는 다릅니다. (a) 파란 막대는 SNP 하나의 효과입니다. 이 사람은 risk allele(노란 점)을 0개, 1개 또는 2개 지니며(옅은 점은 다른 allele) 노란 막대는 효과에 copy 수를 곱한 값을 더 작은 눈금으로 그린 것입니다. 이를 모두 더하면 점수가 됩니다. (b) 점 하나는 한 사람입니다. (c) 같은 사람들을 점수 순으로 나누었습니다. 숫자는 묶음마다 50명 가운데 질환이 있는 사람(붉은색)의 수입니다.

Polygenic score는 단일 mutation 하나로 결과가 결정되지 않는 복합 형질에서 특히 가치가 큽니다. 하나의 유전자만 보는 대신 genome 전역의 수천 개 variant 정보를 통합하기 때문입니다.

### 사례: 확장성 심근병증(DCM)

DCM 연구에서는 genome-wide significance 기준을 충족한 80개의 연관 영역뿐 아니라 genome-wide significance 기준을 충족하지 못한 variant까지 함께 반영해 genome 전역의 **541,841개 SNP**로 **DCM용 PGS**를 계산했습니다. 해당 기준에 도달하지 못한 SNP도 여전히 작은 정보를 담고 있을 수 있기 때문입니다. 이어서 점수를 구축한 GWAS에서 제외해 둔 UK Biobank 참여자 347,585명을 대상으로 이 점수를 검증했습니다.

결과는 다음과 같았습니다.

PGS **상위 1%** 집단은 분포 중간층(40–60백분위)에 비해 DCM **오즈가 3.8배**였습니다. 최하위 1%와 비교하면 오즈가 약 7배였습니다. Common variant만으로 이처럼 큰 차이가 나타난 것입니다.

이 연관성은 DCM 유전자에 병원성(pathogenic) rare variant를 가진 사람이 약 0.5%에 불과한 **일반 집단**에서 관찰되었습니다. 즉 양적유전 배경(polygenic background)은 알려진 원인 mutation을 가진 가계 밖에서도 폭넓게 중요합니다.

더욱 흥미로운 사실은 병원성 rare variant(대부분 심근병증의 알려진 원인 유전자인 *TTN*의 protein-truncating variant, 즉 정상적인 전장 단백질의 생성을 방해하는 variant)를 지닌 1,546명 안에서도 PGS가 높은 사람이 낮은 사람보다 DCM을 가질 가능성이 **유의하게 더 높았다**는 점입니다. PGS 상위 20% 집단에 속하는 보유자에서는 7.3%에서 DCM이 발견된 반면 하위 20% 집단 보유자에서는 1.7%에 그쳤습니다.

이는 양적유전 배경이 침투도에 영향을 미침을 보여 줍니다. Rare mutation을 가지고 있다고 해서 반드시 질환이 발병하는 것은 아닙니다. Polygenic score로 반영되는 양적유전 배경이 modifier(특정 유전적 variant의 침투도나 표현형의 정도를 변화시키는 요인)로 작용해 임상적 질환이 나타날 가능성을 높이거나 낮춥니다(**그림18-9**).

![UK Biobank에서 확장성 심근병증 polygenic score와 질환 오즈 및 rare variant 침투도의 연관성](../assets/figures/Zheng2024-NatGenet-Fig6.png)

**그림 18-9. UK Biobank에서 질환 상태와 연관되고 rare variant 침투도에 영향을 미치는 확장성 심근병증 polygenic score.** (a) DCM 환자와 비환자의 polygenic score(PGS) 분포입니다. (b) 중간 집단(40–60백분위) 대비 점수 분위별 DCM odds ratio로 상위 1% 집단은 중간 집단 대비 오즈가 약 3.8배입니다. (c) 일반 집단에서 연령에 따른 누적 DCM 진단률로 점수가 높은 집단에서 더 빠르게 누적됩니다. (d) 병원성 rare variant 보유자의 누적 DCM 진단률로 점수 상위 20% 집단 보유자가 중간이나 하위 20% 집단보다 DCM을 더 자주 겪음을 보여 줍니다. (e) 다른 임상 형질들과의 전장 표현형 연관 분석(phenome-wide association) 결과입니다. Source: Zheng, S. L. et al. (2024). Genome-wide association analysis provides insights into the molecular etiology of dilated cardiomyopathy. *Nature Genetics*, 56(12):2646–2658 ([DOI](https://doi.org/10.1038/s41588-024-01952-y)). License: CC BY 4.0.

<iframe src="../assets/interactive/ch18-polygenic-score.html" title="확장성 심근병증 위험 allele의 log(OR) 가중치를 누적하는 양적유전점수(polygenic score, PGS) 인터랙티브 계산기" loading="lazy" style="display:block;width:100%;height:718px;margin:1.5em 0 1em;border:0">

![예시 DCM 위험 allele 20개의 log(OR) 합산 점수와 상위 1% 고위험 구간을 집단 정규분포에 표시한 화면](../assets/interactive/ch18-polygenic-score.png)

</iframe>

예시 위험 allele 20개의 log(OR) 가중치를 합산해 보면 개별 효과가 작은 common variant(OR 1.02–1.15)가 모여 종 모양 PGS 분포를 이루며 상위 1% 극단 꼬리에서는 실질적으로 높은 상대 위험(환자 14,256명과 80개 locus DCM GWAS에서 중간 집단 대비 OR 3.8)에 도달함을 이해할 수 있습니다.

---

## Polygenic score의 활용

Polygenic score는 연구 도구를 넘어 임상 응용으로 나아가고 있습니다. 주요 활용 분야는 다음과 같습니다.

**위험 예측과 조기 발견.** 심장 질환의 PGS가 높다면 심장초음파검사(echocardiography)나 운동부하검사(stress test) 같은 심장 선별검사(screening)를 더 일찍 받는 편이 유익할 수 있습니다. 식단 개선, 운동량 증가, 면밀한 혈압 관리 같은 예방 조치도 취할 수 있습니다. 목표는 문제가 심각해지기 전에 미리 찾아내는 것입니다.

**정밀 의학**(precision medicine). PGS와 rare variant 정보를 결합하면 유전적 위험을 훨씬 온전하게 파악할 수 있습니다. 병원성 mutation을 지니면서 PGS까지 높다면 의사는 환자가 특별히 고위험군임을 인지하고 치료 계획을 조정할 수 있습니다. 유전상담사(genetic counselor) 역시 이 정보를 활용해 더 정확한 위험 추정치를 제공할 수 있습니다(**그림18-10a**).

**집단 연구.** PGS를 활용하면 집단에 따라 유전적 조성(genetic architecture)이 어떻게 다른지 연구할 수 있습니다. 예를 들어 키의 유전적 기반이 유럽인과 동아시아인 사이에서 다른지, 유전적 위험 요인이 식이 요인이나 오염물질 노출 같은 환경적 노출(environmental exposure)과 어떻게 상호작용하는지 분석할 수 있습니다. PGS는 집단 간 비교가 가능한 정량적 유전 liability 지표를 제공합니다.

**신약 개발.** 양적유전 위험에 기여하는 유전자는 약물로 표적화할 수 있는 생물학적 경로를 가리키는 경우가 많습니다. 많은 DCM 위험 유전자가 ECM 조직화에 관여한다면 ECM을 강화하는 약물이 도움이 될 수 있습니다. GWAS와 PGS는 새로운 치료제를 찾을 방향을 안내합니다.

이러한 활용은 GWAS 결과가 단순한 발견에 머물지 않고 임상 및 중개 유전체학(translational genomics)의 실질적 도구로 자리 잡고 있음을 보여 줍니다.

---

## Polygenic score 사용의 윤리적 고려 사항

Polygenic score는 큰 가능성을 품고 있지만 심각한 윤리적 문제도 제기합니다. 이 기술을 어떻게 사용할지 신중하게 고민해야 합니다.

**형평성과 유전적 계통 편향**(ancestry bias). 대부분의 GWAS 데이터셋은 유럽인에 크게 치우쳐 있습니다. 2024년 기준으로 GWAS 참여자의 80% 이상이 유럽 유전적 계통(European ancestry)입니다(**그림18-10b**). 따라서 유럽인 자료로 학습된 polygenic score는 다른 집단에서는 제대로 작동하지 않는 경우가 많습니다. 유럽인 기반 PGS를 아프리카나 동아시아 유전적 계통(ancestry)의 사람에게 적용하면 예측이 크게 빗나갈 수 있습니다. 이는 건강 격차를 키워 대표성이 부족한 집단이 유전체 의학의 혜택을 고르게 누리지 못하게 만듭니다. 해법은 GWAS에 더 다양한 유전적 계통의 참여자를 포함하는 것이며 이는 여전히 진행 중인 과제입니다.

![붉은 점이 5개와 22개인 점 300개씩의 묶음 두 개, 81명이 파란색이고 19명이 노란색인 사람 100명](../assets/figures/ch18_fig10_people.png)

**그림 18-10. 점수가 더해 주는 정보와 점수를 만든 자료.** (a) 병원성 rare variant를 지닌 사람 가운데 DCM이 있는 사람(붉은색)과 없는 사람(회색)을 polygenic score의 하위 20% 집단과 상위 20% 집단으로 나누어 나타냈습니다. 보유자 1,546명에서 나온 비율을 점 300개 가운데 5개와 22개로 그렸습니다. 자료: Zheng et al. (2024). (b) GWAS 참여자 100명 가운데 80명 이상이 유럽 유전적 계통입니다. 여기서는 81명으로 그렸습니다.

**개인정보와 데이터 보호.** 유전 자료는 개인을 고유하게 식별합니다. Genome은 지문과 같으면서도 훨씬 더 사적이어서 본인뿐 아니라 친족의 정보까지 드러냅니다. 유전 자료가 유출되거나 오용되면 심각한 피해가 발생할 수 있습니다. 유전체 데이터베이스가 커질수록 유출을 막기 위한 엄격한 안전장치가 필수적입니다.

**해석과 소통.** 높은 polygenic score는 질환의 확정이 아니라 높아진 *확률*을 의미합니다. 심장 질환 PGS가 상위 10%에 들더라도 반드시 심장 질환에 걸린다는 뜻은 아닙니다. 평균보다 기저 위험(baseline risk)이 높다는 의미일 뿐입니다. 임상의는 이 차이를 명확하게 전달해야 하며 환자 역시 유전은 생활습관, 환경, 우연과 함께 작용하는 여러 요인 중 하나임을 이해해야 합니다.

**심리적, 사회적 영향.** 자신의 유전적 위험이 높다는 사실을 아는 일은 큰 심리적 부담이 될 수 있습니다. 정신 건강, 자기 인식, 인생 결정에 영향을 미칠 수 있습니다. 현재 완치할 수 있는 치료법이 없는 알츠하이머병(Alzheimer's disease)의 고위험군이라는 사실을 알고 싶으신가요? 사람마다 답이 다릅니다. 또한 보험사, 고용주, 심지어 가족에게 유전자 때문에 차별받는 유전적 낙인(genetic stigma)의 위험도 존재합니다.

**규제와 감독.** Polygenic score가 임상 현장으로 들어옴에 따라 사용을 규율할 명확한 정책이 필요합니다. 보험사가 위험 평가에 PGS를 쓰도록 허용해야 할까요? 고용주가 유전 자료에 접근할 수 있어야 할까요? 많은 국가가 유전적 차별(genetic discrimination)을 금지하는 법을 두고 있지만 집행 수준과 적용 범위는 제각각입니다. 유전체 의학의 이점과 개인의 권리 보호 사이에서 균형을 잡는 투명하고 공정한 정책이 필요합니다.

이러한 고민은 과학이 진공 속에서 존재하지 않음을 일깨워 줍니다. Polygenic score는 강력한 도구이지만 책임감 있게 적용되어야 합니다. 기술의 발전 속도가 윤리적 대응 역량을 앞지르고 있으므로 과학자, 임상의, 정책 입안자, 대중 사이의 지속적인 대화가 필수적입니다.

---

## 핵심 정리

전장 유전체 연관 분석(GWAS)은 대규모 코호트에서 수백만 개의 common 단일 염기 다형성(SNP)을 검정해 환자군과 대조군의 allele 빈도를 비교하며 약 100만 회 독립 검정에 따른 위양성을 통제하기 위해 엄격한 유의성 기준(p < 5 × 10⁻⁸)을 적용합니다. 맨해튼 플롯은 linkage disequilibrium의 영향을 받아 형성되는 연관 신호의 peak가 위치한 염색체 영역을 짚어 내며 분위수-분위수(QQ) 플롯은 상단 꼬리에서 나타나는 연관 신호와 population stratification에 의한 검정통계량의 전반적 인플레이션을 구분합니다.

통계적 연관 신호를 생물학적 기전으로 해석하려면 genome 전역에 흩어진, 대부분 non-coding 영역에 위치한 GWAS 연관 locus를 표적 유전자 및 variant의 인과적 효과가 매개되는 세포 유형과 연결해야 합니다. 확장성 심근병증에서는 80개의 연관 locus가 심근세포와 섬유아세포에서 근육 구조, 세포 접착, 세포외기질의 조직화 경로로 수렴하는 62개 후보 유전자를 우선 선정했습니다. 조절 수준에서는 단일핵 뇌 eQTL 및 3′aQTL colocalization 아틀라스와 AlphaGenome 2 같은 딥러닝 모델이 기존 bulk tissue 분석에서 놓쳤던 인핸서, 전사산물 isoform, 특정 세포 유형에 non-coding variant를 직접 연결합니다(**그림18-7**).

Polygenic score(PGS)는 genome 전역에서 effect allele의 copy 수에 효과 크기를 곱해 합산함으로써 누적 가산적 유전 liability(cumulative additive liability)를 정량화하고 질환 위험을 층화하며 확장성 심근병증의 *TTN* variant 보유자 사례처럼 양적유전 배경을 통해 병원성 rare mutation의 침투도에 영향을 미칩니다. 이러한 점수를 임상 진료에 책임감 있게 도입하려면 유전체 의학이 과학적으로 엄밀하면서도 사회적으로 형평성을 갖추도록 유전적 계통 편향, 개인정보 보호, 확률에 기반한 위험 정보의 전달, 심리적 영향, 규제 감독을 함께 해결해야 합니다. 19장에서는 개별 GWAS 결과에서 시야를 넓혀 common variant에 의한 양적유전 위험, 영향력이 큰 rare mutation, 그리고 유전적 효과를 변화시키는 다양한 맥락(modifying context)이 어떻게 결합해 복합 질환의 전체 유전적 조성을 이루는지 살펴봅니다.
