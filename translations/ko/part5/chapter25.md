# 25장. 순방향 유전학: 표현형에서 유전자까지

한 환자의 genome을 시퀀싱해 400만 개(4 million)의 variant를 찾아냈습니다. 이 환자는 중증 발달장애(developmental disorder)를 겪고 있습니다. 이 가운데 어떤 variant가 원인일까요?

이것이 바로 **순방향 유전학**(forward genetics)의 핵심 과제입니다. 관찰 가능한 형질(trait)이나 질환, 즉 표현형(phenotype)에서 출발해 거꾸로 거슬러 올라가 유전적 원인을 찾아내는 접근법입니다. 마치 탐정 수사와 같습니다. 어딘가 잘못되었다는 사실은 알지만 어느 유전자가 주범인지 밝혀내야 합니다.

순방향 유전학은 1860년대에 멘델이 완두콩을 교배한 시절부터 이어져 왔지만 오늘날 사용하는 도구는 당시와 비교할 수 없을 정도로 달라졌습니다. 초파리를 교배하거나 주름진 완두콩을 세는 대신 이제는 수천 명의 전체 genome을 스캔해 특정 variant를 질환 위험과 연결하는 통계적 패턴을 찾습니다.

---

## 유전자 탐색의 발전

20세기 초에 Thomas Hunt Morgan 같은 유전학자들은 초파리의 흰 눈처럼 눈에 보이는 형질에서 출발해 염색체 위 유전자의 위치를 지도로 그렸습니다. DNA가 무엇인지는 몰랐지만 세대를 거치며 이어지는 유전 양상을 추적할 수 있었습니다.

1980년대와 1990년대에 이르러 인간 유전학자들은 가계 안에서 질환 유전자를 찾기 위해 **연관 분석**(linkage analysis)을 사용했습니다. 어떤 질환이 여러 세대에 걸쳐 특정 염색체 구간과 일관되게 함께 전달된다면 그 구간 안에 원인 유전자(causal gene)가 들어 있을 가능성이 큽니다. 이 방법으로 낭포성 섬유증(cystic fibrosis, *CFTR*), 헌팅턴병(Huntington's disease, *HTT*), 뒤센 근이영양증(Duchenne muscular dystrophy, *DMD*)을 비롯한 수백 가지 단일 유전자 질환(single-gene disorder)의 원인 유전자가 밝혀졌습니다.

<iframe src="../assets/animations/family-linkage.html" title="가계 정보로 질환 유전자 후보 구간을 좁혀 가는 과정" loading="lazy" style="display:block;width:100%;height:554px;margin:1.5em 0 1em;border:0">

![가계 정보로 질환 유전자 후보 구간을 좁혀 가는 과정](../assets/animations/family-linkage.png)

</iframe>

이 애니메이션은 우성 질환이 나타나는 한 가계에서 염색체 쌍 하나가 전달되는 과정을 따라갑니다. 세대마다 재조합(recombination)이 염색체를 다시 섞기 때문에 질환이 있는 친족들은 질환 variant를 지닌 염색체 copy에서 서로 다른 조각을 물려받습니다. 이들이 모두 공유하면서 질환이 없는 친족에게는 나타나지 않는 구간만이 후보 영역으로 남습니다. 가계 구조와 교차 위치(crossover position)는 이해를 돕기 위한 예시입니다.

그러나 연관 분석에는 한계가 있습니다. 가계 내에 뚜렷하게 유전되는 희귀하고 침투도(penetrance)가 높은 멘델 질환(Mendelian disease)에는 잘 작동하지만 당뇨병(diabetes)이나 조현병(schizophrenia) 같은 흔한 질환에서는 힘을 쓰기 어렵습니다. 이런 질환에는 수백 개의 variant가 각기 아주 작은 위험을 보태므로 한 가계만으로는 전체 그림을 드러낼 수 없기 때문입니다. 시대가 흐를수록 유전자 탐색의 규모는 개별 가계 분석에서 수백만 명의 genome에 대한 genotyping 및 시퀀싱 분석으로 확장되었습니다(**표25-1**).

**표 25-1. 고전 교배에서 집단 시퀀싱까지 순방향 유전학의 시대별 변천.**

| 시대 | 접근법 | 방법 | 규모 | 산출 결과와 주요 성과 |
|-----|----------|--------|-------|--------------------------|
| 1860–1900년대 | 고전 유전학(멘델 → 모건) | 교배 실험, 가계도 분석(pedigree analysis), 염색체 지도 작성(chromosome mapping) | 단일 가계, 육안 관찰 형질 | 유전 양상 규명 |
| 1980–1990년대 | 연관 분석 | 가계 내 염색체 구간 추적 | 수십 개 가계, 미세위성 마커(microsatellite marker) | 염색체 구간(cM 해상도); *CFTR*, *HTT*, *DMD* 규명 |
| 2000–2010년대 | GWAS 시대 | 수천 명에서 수백만 개 SNP의 genotyping 수행 | 1만–100만 명(10K–1M), common variant(빈도 > 1%) | genome상의 locus(kb 해상도); 복합 형질(complex trait)당 100개 이상의 locus |
| 2010년대–현재 | 시퀀싱 시대 | 전장 엑솜 시퀀싱(whole-exome sequencing, WES) 또는 전장 유전체 시퀀싱(whole-genome sequencing, WGS)과 burden 검정 | 1만–10만 명(10K–100K), 모든 variant | 특정 유전자와 mutation; rare variant의 유전적 조성(genetic architecture) 규명 |

이제 유전체 시대가 열렸습니다. 2000년대에 마이크로어레이(microarray)가 보급되면서 수천 명을 대상으로 genome 전역의 수십만 개 variant에 대한 genotyping을 동시에 수행할 수 있게 되었습니다. 이를 바탕으로 **전장 유전체 연관 분석**(genome-wide association study, GWAS)이 탄생해 복합 형질의 유전자를 찾는 방식을 근본적으로 바꾸어 놓았습니다. 동시에 차세대 시퀀싱(next-generation sequencing, NGS)은 소수의 개인에게서만 나타나는 극희귀변이(ultra-rare variant) 발굴을 가능하게 했고 이는 유전자 단위로 rare variant를 합산해 검정하는 **burden 검정**(burden test)의 발전으로 이어졌습니다.

오늘날 인간의 순방향 유전학은 관찰 가능한 형질에서 후보 유전자(candidate gene)와 역방향 유전학(reverse genetics)으로 나아가는 두 가지 상보적 전략에 기반합니다(**그림25-1**).

![관찰 가능한 표현형에서 GWAS 또는 rare variant burden 검정을 거쳐 후보 유전자와 역방향 유전학으로 이어지는 순방향 유전학의 분기형 흐름도](../assets/figures/ch25_fig01_forward_genetics_workflow.png)

**그림 25-1. 관찰 가능한 표현형에서 기능 검증까지 이어지는 순방향 유전학 흐름도.** 질환이나 양적 형질(quantitative trait)에서 출발해 연구자는 전장 유전체 연관 분석(GWAS, 남색: 개별 효과가 작은 common variant 표적)과 rare variant burden 검정(산호색: 개별 효과가 큰 rare variant 표적) 가운데 알맞은 전략을 선택합니다. 두 전략 모두 우선순위가 매겨진 후보 유전자를 도출하며 이 후보들은 실험적 기능 검증(functional validation)을 위해 역방향 유전학(청록색)으로 이어집니다.

각 전략이 어떻게 작동하는지 살펴봅시다.

---

## 전장 유전체 연관 분석(GWAS)

GWAS는 단순한 질문에서 출발합니다. 많은 사람을 비교했을 때 특정 유전적 variant가 질환이 없는 사람보다 질환이 있는 사람에게서 더 자주 나타날까요?

작동 방식은 다음과 같습니다. 제2형 당뇨병(type 2 diabetes, T2D) 환자 50,000명과 비당뇨병 대조군 50,000명을 모집한다고 가정해 봅시다. 각 참여자의 genome 전역에서 약 100만 개(1 million)의 흔한 단일 염기 다형성(single-nucleotide polymorphism, SNP)에 대해 genotyping을 수행합니다. 그런 다음 모든 SNP에 대해 환자군과 대조군 사이에서 allele 빈도(allele frequency)가 다른지 검정하고 배경 잡음에서 실제 연관 신호(association signal)를 가려내기 위해 전장 유전체 다중검정 보정(multiple-testing correction, p < 5 × 10⁻⁸)을 적용하면 보통 형질당 10–400개 이상의 locus가 확인됩니다(**그림25-2a**).

대부분의 variant는 통계적으로 뚜렷한 차이를 보이지 않습니다. 그러나 일부 variant는 당뇨병 환자에게서 통계적으로 유의하게 더 자주 나타납니다. 이것이 바로 연관 신호입니다.

GWAS는 대개 한 형질과 통계적으로 연관된 수십에서 수백 개의 genome 영역, 즉 **locus**를 찾아냅니다. 예를 들어 지금까지 가장 큰 규모의 제2형 당뇨병 GWAS에서는 250만 명(2.5 million)의 참여자를 분석해 600개 이상의 질환 위험 연관 locus를 발견했습니다([Suzuki et al. 2024, Nature](https://doi.org/10.1038/s41586-024-07019-6)). 개별 locus의 효과는 질환 위험을 5%나 10% 높이는 정도로 아주 작지만 이 신호들을 함께 모으면 인슐린 분비, 포도당 대사, 췌장 베타세포 기능에 관여하는 생물학적 경로를 가리킵니다.

### GWAS가 알려 주는 정보

GWAS 결과는 보통 **요약 통계량**(summary statistics) 형태로 정리됩니다. 각 variant마다 효과 크기(effect size, 질환 위험을 얼마나 바꾸는지), p-value(연관성이 없다는 귀무가설 아래에서 관찰된 결과만큼 또는 그보다 극단적인 결과가 나타날 확률), 그리고 집단 내 allele 빈도를 얻을 수 있습니다.

```
GWAS 요약 통계량 형식
===============================

CHR    POS        SNP          A1  A2   FREQ   BETA    SE      P
-------------------------------------------------------------------
1      12345678   rs123456     T   C    0.35   0.082   0.015   4.2e-08
6      89012345   rs789012     G   A    0.12   0.145   0.023   2.1e-10
10     45678901   rs345678     C   T    0.48   0.063   0.012   1.5e-07

CHR  = 염색체(Chromosome)
POS  = 위치(bp)
SNP  = Variant 식별자
A1   = Effect allele(회귀계수를 추정할 때 copy 수를 세는 allele)
A2   = Reference allele(이 분석에서 효과 추정의 비교 기준으로 사용하는 allele)
FREQ = Effect allele 빈도
BETA = 효과 크기(log odds ratio)
SE   = 표준 오차(Standard error)
P    = p-value
```

이러한 요약 통계량은 초기 연관 영역 발굴을 넘어 양적유전 위험 추정(polygenic risk estimation), 인과 추론(causal inference), **fine-mapping** 등 다양한 후속 유전 분석의 토대가 됩니다(**표25-2**).

**표 25-2. Locus 발견 이후 GWAS 요약 통계량의 후속 응용.**

| 응용 분야 | 설명 | 예시 |
|------------|-------------|---------|
| **Polygenic score(PGS)** | 수천 개 variant의 효과를 하나의 유전적 위험 추정치로 결합(질환에서는 polygenic risk score, PRS라고도 함) | 제2형 당뇨병(T2D) PGS 상위 10% → 중앙값 대비 3–4× 높은 위험 |
| **유전적 상관관계(genetic correlation)** | 여러 형질의 GWAS 결과를 비교해 공유하는 유전 요인 규명 | 조현병과 양극성 장애(bipolar disorder) 사이의 강한 상관관계 |
| **Mendelian randomization** | Variant를 자연 실험 도구로 활용해 인과관계 검증 | LDL을 높이는 variant → 심장질환 유발의 인과성 시사 |
| **Fine-mapping** | 각 locus 내에서 원인 variant 후보 범위 축소 | 원인 SNP를 포함할 사후확률이 일정 수준 이상이 되도록 구성한 credible set 도출 |
| **유전자 우선순위화(gene prioritization)** | eQTL(expression quantitative trait locus, 유전자 발현량과 연관된 locus) 데이터와 통합해 표적 유전자 규명 | GWAS locus를 조절 대상 유전자와 연결 |

### GWAS의 한계

GWAS는 유전적 위험이 *어디에* 놓여 있는지 찾는 데는 강력하지만 그 variant들이 실제로 *무엇을* 하는지에 대해서는 답답할 만큼 정보가 제한적입니다(**표25-3**).

**표 25-3. GWAS의 핵심 한계와 이를 해결하기 위한 후속 방법.**

| GWAS 한계 | 과제 | 필요한 해결책 |
|----------------|-----------|----------------|
| **Non-coding variant** | GWAS 신호의 93%가 단백질 코딩 영역 바깥에 위치 | 조절 영역 주석(regulatory annotation), eQTL, 기능 스크리닝(functional screening) |
| **Linkage disequilibrium** | 서로 상관된 여러 variant 가운데 어느 것이 원인인지 불분명 | Fine-mapping, 통계유전학(statistical genetics) |
| **원거리 조절(distant regulation)** | Variant가 500 kb 떨어진 유전자를 조절할 수 있음 | 염색질 고리 형성(chromatin looping, Hi-C), 인핸서 위치 규명(enhancer mapping) |
| **Common variant 한정** | 효과가 큰 rare mutation을 놓침 | 시퀀싱과 burden 검정 |
| **집단 특이성(population specificity)** | 유전적 계통(genetic ancestry, 집단의 유전적 배경)에 따라 LD 구조가 달라짐 | Multi-ancestry GWAS, 기능 검증 |

첫째, GWAS에서 발견되는 연관 variant의 대부분은 단백질을 코딩하지 않는 non-coding 영역에 위치하며 여기에는 유전자 사이의 조절 영역뿐 아니라 인트론이나 UTR 등 유전자 내부의 영역도 포함됩니다. 어떤 variant는 가장 가까운 유전자에서 500킬로염기(500 kb)나 떨어져 있을 수도 있습니다. 그 variant가 실제로 어느 유전자를 조절하는지 알아내려면 추가 실험이 필요합니다.

둘째, 전통적인 GWAS는 주로 집단에서 빈도가 1%를 넘는 **common** variant 탐지에 적합합니다. 어떤 질환이 한 유전자 곳곳에 흩어진 수백 가지 서로 다른 극희귀변이(또는 mutation) 때문에 생긴다면 GWAS는 이를 거의 포착하지 못합니다.

바로 이 지점에서 burden 검정이 등장합니다.

---

## Burden 검정: rare variant 효과 탐색

많은 유전 질환, 특히 중증 발달장애나 조기 발병 질환은 희귀하거나 심지어 부모에게서 물려받지 않고 새로 생긴 *de novo* mutation에 의해 발생합니다. 이런 variant는 워낙 드물어서 단 한 가계나 심지어 단 한 사람에게서만 관찰되기도 합니다.

문제는 여기에 있습니다. 어떤 variant가 50,000명 중 단 1명에게만 나타난다면 개별 variant 수준에서는 연관성을 검출할 통계적 근거를 얻기 어렵습니다. 보유자 수가 말 그대로 1명뿐이기 때문입니다.

해법은 무엇일까요? Variant를 하나씩 검정하는 대신 **유전자** 단위로 검정하는 것입니다. 구체적으로는 *이 질환을 가진 사람들이 우연으로 기대되는 수준보다 특정 유전자에 기능을 손상시키는 mutation을 더 많이 지니고 있는가?*라고 묻습니다.

동일한 유전자에 존재하는 여러 mutation을 통합하여 유전자 단위의 mutational burden을 평가하므로 이를 **burden 검정**이라고 부릅니다.

### Burden 검정의 원리

GWAS와 마찬가지로 rare variant burden 검정도 체계적인 5단계 파이프라인을 따릅니다. 코호트(예: 환자 10,000명과 대조군 10,000명)를 시퀀싱하고 집단 내 빈도가 낮은 minor allele 빈도(minor allele frequency, MAF)가 0.1% 미만이며 단백질 기능에 영향을 주는 loss-of-function(LoF) variant와 CADD 또는 PolyPhen 등으로 기능 손상이 예측된 missense variant를 판정 및 필터링한 뒤 각 유전자별로 보유자를 합산해 환자군과 대조군의 mutational burden을 비교하고 약 20,000개 유전자에 대해 p < 2.5 × 10⁻⁶ 기준으로 다중검정 보정을 적용합니다(**그림25-2**).

![전장 유전체 연관 분석과 rare variant burden 검정의 5단계 흐름 비교](../assets/figures/ch25_fig02_gwas_burden_pipelines.png)

**그림 25-2. 전장 유전체 연관 분석(GWAS)과 rare variant burden 검정의 단계별 흐름.** (a) 5단계 GWAS 파이프라인(남색): 대규모 코호트를 모집하고(예시: 환자 50,000명과 대조군 50,000명) 개인당 약 100만 개(1 million)의 common SNP에 대해 genotyping을 수행한 뒤 환자군과 대조군의 allele 빈도를 비교해 배경 잡음에서 실제 연관 신호를 가려내며 전장 유전체 다중검정 보정(p < 5 × 10⁻⁸)을 적용해 보통 10–400개 이상의 GWAS 연관 영역을 도출합니다. (b) 5단계 burden 검정 파이프라인(산호색): 코호트를 시퀀싱하고(예시: 환자 10,000명과 대조군 10,000명) minor allele 빈도(MAF) < 0.1%인 단백질 코딩 영역의 loss-of-function(LoF) variant와 기능 손상이 예측되는 missense variant를 판정 및 필터링한 뒤 개별 variant가 아니라 각 유전자 단위로 보유자를 합산해 유전자별 환자군 대 대조군의 mutational burden을 비교하고 유전자 수준 다중검정 보정(20,000개 유전자 기준 p < 2.5 × 10⁻⁶)을 적용해 순위가 매겨진 후보 위험 유전자를 도출합니다.

자폐(autism)를 연구하는 상황을 떠올려 봅시다. 자폐 환자 10,000명과 비환자 대조군 10,000명을 대상으로 전장 엑솜 시퀀싱(WES)을 수행합니다. 모든 유전자에 대해 유전자 기능을 손상시킬 것으로 예측되는 loss-of-function(LoF) mutation, 즉 nonsense, frameshift, splice-site variant를 지닌 사람이 몇 명인지 셉니다.

대부분의 유전자에서는 환자군과 대조군의 LoF 보유자 수가 비슷하게 나타납니다. 하지만 *CHD8*, *SCN2A*, *SYNGAP1* 같은 일부 유전자에서는 자폐 환자군에서 보유자 수가 현저히 많게 나타납니다([Satterstrom et al. 2020, Cell](https://doi.org/10.1016/j.cell.2019.12.036)). 예를 들어 자폐 환자 30명이 *CHD8* LoF mutation을 지닌 반면 대조군에서는 2명만 지닐 수 있습니다. 이러한 불균형은 통계적으로 유의하며 *CHD8*이 자폐 위험 유전자임을 알려 줍니다.

<iframe src="../assets/animations/burden-test.html" title="Burden 검정이 한 유전자 안의 rare variant를 합산하는 방식" loading="lazy" style="display:block;width:100%;height:554px;margin:1.5em 0 1em;border:0">

![Burden 검정이 한 유전자 안의 rare variant를 합산하는 방식](../assets/animations/burden-test.png)

</iframe>

이 애니메이션은 같은 수치에 모의 variant 위치를 적용해 보여 줍니다. Variant를 하나씩 따로 검정하면 각각 1명 대 0명이 되어 p-value가 1에 머뭅니다. 이를 *CHD8* LoF 보유자로 한데 합산하면 환자 30명 대 대조군 2명이 되어 Fisher's exact test 기준 p = 2.4 × 10⁻⁷을 얻으며 이는 유의성 기준인 2.5 × 10⁻⁶보다 작습니다. 유전자 B에도 LoF variant가 존재하지만 환자군과 대조군에 비슷한 비율로 분포하므로 p-value는 여전히 1에 머뭅니다.

Burden 검정은 특히 다음 네 가지 rare variant 연구 설계에서 높은 statistical power(실제 효과를 통계적으로 탐지할 수 있는 능력)를 발휘합니다(**표25-4**).

**표 25-4. 유전자 수준 burden 검정이 높은 statistical power를 발휘하는 유전적 연구 설계.**

| 활용 사례 | 설명 | 효과적인 이유 |
|----------|-------------|--------------|
| *De novo* mutation | 부모에게서 물려받지 않고 새로 생긴 mutation | 혈연관계가 없는 환자들에게서 반복 출현하면 단발성 사건이라도 정보가 큼 |
| **극희귀변이** | 각 mutation이 한 가계에만 고유하게 존재 | 유전자 단위로 합산해 개별 variant의 희귀성을 극복 |
| **열성 질환(recessive disease)** | 동일 유전자의 두 allele 모두에 질환 관련 variant가 존재해야 함 | Compound heterozygote(서로 다른 두 variant가 각각 다른 염색체 copy에 존재하는 상태) 또는 동형접합체(homozygote)의 enrichment를 검정 |
| **Gene intolerance(기능 손상 variant에 대한 유전자의 낮은 허용도)** | 발달에 필수적인 유전자 규명 | LoF에 대한 허용도가 낮은 유전자에서는 기대되는 수보다 LoF variant가 적게 관찰됨(depletion; 예: gnomAD의 pLI 지표) |

### Burden 검정 결과의 해석

Burden 검정 결과는 보통 통계적 유의성 순으로 정렬한 유전자 목록으로 제시됩니다. **표25-5**는 [Satterstrom et al. (2020, Cell, Table S2)](https://doi.org/10.1016/j.cell.2019.12.036)에서 보고한 상위 여섯 개 자폐 위험 유전자의 LoF variant 수와 통합 TADA false discovery rate(FDR) q-value를 요약한 것입니다.

**표 25-5. 상위 여섯 개 자폐 위험 유전자의 loss-of-function variant 수와 TADA false discovery rate.**

| 유전자 | *De Novo* LoF(가계 기반 환자군 6,430명) | LoF Variant(기타 환자 5,556명) | LoF Variant(대조군 8,809명) | FDR(q-Value) |
|------|------------------------------------|----------------------------------|-------------------------------|---------------|
| *CHD8* | 11 | 2 | 0 | < 1 × 10⁻¹⁴ |
| *SCN2A* | 9 | 3 | 0 | < 1 × 10⁻¹⁴ |
| *SYNGAP1* | 10 | 4 | 0 | < 1 × 10⁻¹⁴ |
| *ADNP* | 9 | 3 | 0 | < 1 × 10⁻¹⁴ |
| *GRIN2B* | 4 | 6 | 0 | 2.0 × 10⁻⁸ |
| *SHANK3* | 5 | 2 | 0 | 1.7 × 10⁻⁷ |

이 결과를 읽는 방법은 다음과 같습니다.
- 단일 통계 모형(TADA)이 이러한 LoF 수에 기능을 손상시키는 *de novo* missense variant와 gene constraint(특정 유형의 variant가 자연선택 등의 영향으로 기대보다 적게 관찰되는 정도) 정보를 함께 결합합니다.
- 이 연구에서는 FDR ≤ 0.1 기준을 통과한 유전자를 위험 유전자로 판정했습니다. 총 102개 유전자가 이 기준을 통과했고 표에 실린 여섯 유전자는 그 기준보다 훨씬 아래에 위치합니다.

이 결과는 어느 유전자가 환자군에서 기대보다 더 많은 기능 손상 mutation을 지니고 있는지 알려 주며 따라서 해당 질환의 유력한 위험 유전자를 가리킵니다(**그림25-4a**).

---

## GWAS와 burden 검정: 동전의 양면

GWAS와 burden 검정은 경쟁하는 방법이 아니라 allele 빈도와 효과 크기 스펙트럼의 양 끝을 탐지하는 상보적 전략입니다(**표25-6**).

**표 25-6. Variant 유형, 효과 크기, 임상 활용 측면에서의 GWAS와 rare variant burden 검정 비교.**

| 항목 | GWAS | Burden 검정 |
|---------|------|--------------|
| **Variant 유형** | Common variant(MAF > 1%) | Rare variant 또는 극희귀변이(MAF < 0.1%) |
| **효과 크기** | 작음(OR 1.05–1.3) | 큼(OR 2–50) |
| **Variant 위치** | 대부분 비코딩 영역(non-coding region, 93%) | 대부분 단백질 코딩 영역(엑손, exon) |
| **작용 기전** | 유전자 조절 | 단백질 기능 손상 |
| **비유** | 음량 조절 손잡이 | 전등 스위치 |
| **필요 표본 크기** | 5만–100만 명(50K–1M) | 5천–5만 명(5K–50K) |
| **검정 단위와 statistical power** | 개별 variant 단위로 검정하며 빈도와 효과 크기에 영향을 받음 | 여러 rare variant를 유전자 단위로 통합하여 statistical power를 높임 |
| **집단 내 빈도** | 많은 사람에게 존재 | 소수 가계에만 고유하게 존재 |
| **임상적 활용** | Polygenic score(PGS) | 진단 검사 |

**GWAS**는 개별 효과는 작지만 많은 사람이 공유하는 common variant를 찾아냅니다. 이런 variant는 주로 조절 영역에 위치해 유전자 발현 수준을 미세하게 조율합니다. 음량 조절 손잡이를 돌리는 것에 비유할 수 있습니다. 시스템을 망가뜨리지는 않지만 발현을 살짝 높이거나 낮춥니다. 각 variant의 효과가 작기 때문에 이를 안정적으로 탐지하려면 수만에서 수십만 명에 이르는 큰 표본이 필요합니다.

**Burden 검정**은 소수 가계에서만 관찰되지만 개별 효과가 큰 rare variant를 찾아냅니다. 이런 variant는 주로 단백질 코딩 서열(coding sequence, CDS)을 손상시켜 유전자 기능을 없애거나 크게 떨어뜨립니다. 전등 스위치를 꺼 버리는 것에 비유할 수 있습니다. 효과는 극적이지만 각 variant는 개별 가계에 고유한 경우가 많습니다. 효과가 크기 때문에 상대적으로 작은 표본으로도 탐지할 수 있지만 충분한 수의 mutation 보유자를 확보하려면 여전히 수천 명 규모가 필요합니다.

<iframe src="../assets/animations/common-and-rare.html" title="GWAS와 burden 검정이 같은 유전자에서 서로 다른 variant를 찾는 이유" loading="lazy" style="display:block;width:100%;height:648px;margin:1.5em 0 1em;border:0">

![GWAS와 burden 검정이 같은 유전자에서 서로 다른 variant를 찾는 이유](../assets/animations/common-and-rare.png)

</iframe>

이 애니메이션은 두 종류의 variant를 같은 유전자에 배치하고 동일한 모의 코호트에서 검정합니다. Common 인핸서 variant는 mRNA를 소폭 낮추며 환자군과 대조군 모두에서 절반 이상이 이를 지닙니다. 이 모의 예시에서 rare LoF variant는 유전자 한 카피의 mRNA를 없애지만 이를 지닌 사람은 극소수입니다. 코호트 규모가 커지면 burden 검정이 먼저 유의성 기준을 통과하고 GWAS는 작은 빈도 차이를 포착하기 위해 더 많은 참여자를 필요로 합니다.

### 사례: 조현병의 유전적 조성

구체적인 사례를 살펴봅시다. **조현병**에서 GWAS는 질환 위험과 연관된 287개의 common locus를 찾아냈습니다(각 OR 1.03–1.15, 95%가 non-coding 영역; [Trubetskoy et al. 2022, Nature](https://doi.org/10.1038/s41586-022-04434-5)). 유럽계 ancestry 집단에서 모든 common SNP를 합치면 liability(질환 발생의 연속적인 잠재 성향) 분산의 약 24%를 설명하지만 genome-wide significance 기준에 도달한 SNP만 따로 떼어 내면 약 2.4%만 설명합니다. 나머지 신호는 아직 개별적으로 탐지하기에는 너무 약한 수많은 variant에 흩어져 있습니다. 연관된 variant는 대부분 non-coding 영역에 있어 유전자 조절에 관여할 가능성이 큽니다. 한편 WES와 burden 검정은 근거가 강한 10개의 위험 유전자에서 발생한 극희귀 LoF mutation이 조현병 위험을 크게 높인다는 사실도 밝혀냈습니다([Singh et al. 2022, Nature](https://doi.org/10.1038/s41586-022-04556-w)). 각 mutation은 환자의 약 0.01–0.1%에서만 발견되지만 보유 시 odds ratio가 3–50에 이를 만큼 발병 위험이 크게 높아집니다.

- **염색질 조절과 전사**: *SETD1A*(히스톤 메틸전달효소, histone methyltransferase), *SP4*(전사인자, transcription factor)
- **시냅스 글루탐산 신호전달(glutamate signaling)과 흥분성(excitability)**: *GRIN2A*(NMDA 수용체 소단위체, NMDA receptor subunit), *GRIA3*(AMPA 수용체 소단위체, AMPA receptor subunit), *TRIO*(Rho guanine nucleotide exchange factor, Rho GEF), *CACNA1G*(전압 개폐 칼슘 채널, voltage-gated calcium channel)
- **단백질 turnover(합성과 분해에 의한 교체)와 수송**: *RB1CC1*(자가포식 조절인자, autophagy regulator), *CUL1*과 *HERC1*(유비퀴틴 리가아제, ubiquitin ligase), *XPO7*(핵외 수송 단백질, nuclear export protein)

따라서 조현병의 전체 유전적 조성은 다음 두 축으로 이루어집니다.

- **수백 개의 common variant**(GWAS): 각각 위험을 몇 퍼센트씩 변화시킵니다.
- **Rare-variant burden gene 10개**(burden 검정으로 확인된 위험 유전자): 각각 위험을 수백 퍼센트씩 변화시킵니다.

두 축 모두 중요합니다. GWAS는 집단 수준에서 어떤 생물학적 경로가 관여하는지 알려 줍니다. Burden 검정은 어떤 유전자의 기능이 심각하게 손상되었을 때 질환이 발생하거나 질환 발생 위험이 크게 증가하는지를 알려 줍니다. 두 발견은 모두 시냅스 기능(글루탐산 신호전달), 염색질 조절, 신경발달 경로(neurodevelopmental pathway)로 수렴하며 유전적 위험의 포괄적인 지도를 완성합니다(**그림25-3**).

![순방향 유전학의 역사적 발전과 GWAS 및 burden 검정의 상보적 비교](../assets/figures/ch25_fig03_forward_genetics_strategies.png)

**그림 25-3. 순방향 유전학의 역사적 발전과 GWAS 및 burden 검정의 상보적 비교.** (a) 이 장 앞부분에서 소개한 유전자 탐색 네 시대의 요약으로 고전 유전학의 교배 실험(1860–1900년대)과 미세위성 연관 지도 작성(센티모건, cM 구간; *CFTR*, *HTT*, *DMD*)에서 전장 유전체 연관 분석(GWAS; 1만–100만 명[10K–1M], 복합 형질당 100개 이상의 locus) 및 전장 엑솜/전장 유전체 시퀀싱(WES/WGS) 기반 rare variant burden 검정으로 이어지는 흐름을 보여 줍니다. (b) GWAS(남색; minor allele 빈도, MAF > 1%, odds ratio, OR 1.05–1.3, GWAS 신호의 93%가 non-coding 영역, p < 5 × 10⁻⁸)와 rare variant burden 검정(산호색; MAF < 0.1%, OR 2–50, 단백질 코딩 엑손과 단백질 loss-of-function, LoF, p < 2.5 × 10⁻⁶)의 핵심 대조를 조현병 연구 사례로 제시합니다. Trubetskoy et al. (2022; GWAS locus 287개, 유럽계 ancestry 집단에서 전체 common SNP가 liability 분산의 약 24% 설명 및 genome-wide significance 기준 충족 SNP 단독 약 2.4% 설명, 95% non-coding)과 Singh et al. (2022; *SETD1A*, *GRIN2A*, *GRIA3* 등 근거가 강한 위험 유전자 10개, OR 3–50, 환자의 0.01–0.1%)의 결과는 공통의 시냅스 글루탐산, 염색질, 신경발달 경로로 수렴합니다.

---

## 연관에서 인과로

순방향 유전학은 표현형에서 출발해 후보 유전자 목록을 안겨 줍니다. 그러나 연관이 곧 인과는 아닙니다. 어떤 유전자가 GWAS나 burden 검정에서 포착되었다고 해서 그 유전자가 실제로 *무엇을* 하며 질환에 어떻게 기여하는지 자동으로 알 수 있는 것은 아닙니다.

여기서 다음 단계인 **역방향 유전학**이 필요합니다. 후보 유전자를 의도적으로 조작해 어떤 변화가 일어나는지 관찰하는 접근법입니다. 역방향 유전학이 답하는 핵심 질문에는 후보 유전자가 표현형 발생의 충분조건인지 필요조건인지, 어떤 세포 과정에 영향을 미치는지, 유전자 기능을 복원했을 때 이상 표현형이 회복되는지(phenotypic rescue), 그리고 어느 variant가 gain of function 또는 loss of function으로 작용하는지가 포함됩니다. 다음 장에서는 CRISPR, CRISPR 활성화(CRISPRa), 염기 편집(base editing), 고처리량 스크리닝(high-throughput screening)이 어떻게 연관 신호에서 기능적 기전으로 이어지는 순환 과정을 완성하는지 다룹니다(**그림25-4**).

![자폐 burden 검정의 LoF variant 수와 순방향-역방향 유전학 검증 순환 과정](../assets/figures/ch25_fig04_association_to_causation.png)

**그림 25-4. 자폐 환자군의 rare variant burden 검정 결과와 순방향-역방향 유전학 검증 순환 과정.** (a) 25장에서 다룬 Satterstrom et al. (2020, 표 S2)의 상위 여섯 개 자폐 위험 유전자별 loss-of-function(LoF) variant 수입니다. 가계 기반 환자군 6,430명의 *de novo* LoF variant(산호색)와 기타 환자 5,556명의 LoF variant(호박색)를 누적해 나타냈으며 제시된 모든 유전자에서 대조군 8,809명의 LoF variant는 0건이었습니다. 각 막대 오른쪽에는 환자군에서 관찰된 LoF variant의 총수와 통합 TADA FDR q-value(LoF 수, 기능 손상 *de novo* missense variant, gene constraint 통합; 위험 유전자 기준 FDR ≤ 0.1)를 표시했습니다. (b) 이 장에서 제시한 완결된 검증 순환 과정으로 순방향 유전학(회색: 표현형 → GWAS/burden 검정 → 후보 유전자, 어떤 유전자가 중요한지 규명)이 역방향 유전학(연청록색: 유전자 기능을 실험적으로 조작하는 CRISPR perturbation → 표현형 측정 → 인과관계 및 기전 확정, 어떻게 작동하는지 규명)으로 이어지고 다시 순환하는 구조를 보여 줍니다.

지금 기억해 두어야 할 순방향 유전학의 핵심 원리는 분명합니다. **생물학적 현상(표현형)에서 출발해 집단 데이터가 유전자로 이끌도록 하는 것입니다**. 가계 연관 지도 작성에서 common non-coding locus를 찾는 바이오뱅크 규모 GWAS, 그리고 단백질 코딩 영역의 rare loss-of-function mutation을 규명하는 시퀀싱 기반 burden 검정으로 발전하는 과정에서 순방향 유전학은 common regulatory variant와 효과가 큰 rare variant를 지닌 위험 유전자가 시냅스 신호전달과 염색질 조절 같은 공통 질환 경로로 수렴한다는 사실을 드러냈습니다. 그러나 통계적 연관만으로는 기전에 도달할 수 없습니다. 순방향 유전학은 우선순위가 매겨진 후보 유전자를 제시하며 인과적 근거를 확보하고 검증하려면 26장에서 다룰 역방향 유전학으로 이 후보 유전자의 기능을 실험적으로 조작해야 합니다(**그림25-5**).

![고전 초파리 교배와 인간 바이오뱅크 GWAS 및 burden 검정에서 조현병 피질 뉴런 기전으로 수렴하는 순방향 유전학 통합도](../assets/figures/ch25_fig05_forward_genetics_biological_convergence.png)

**그림 25-5. 고전 초파리 교배와 인간 바이오뱅크 발굴에서 조현병의 분자 기전 및 대뇌 뉴런 경로까지의 순방향 유전학 통합도.** (a) 표현형에서 유전자로 거슬러 오르는 순방향 유전학의 확장을 보여 줍니다. Thomas Hunt Morgan의 흰눈 초파리(*Drosophila melanogaster*) 교배에서 인간 바이오뱅크 코호트로 확장되며 혈액 DNA는 **표25-6**에 제시된 두 상보적 분석 경로인 common SNP용 genotyping microarray 기반 GWAS(남색; MAF > 1%, 통상 50K–1M명이며 제2형 당뇨병 Suzuki et al. 2024 메타분석은 2.5M명 규모, *p* < 5 × 10⁻⁸)와 rare variant용 WES/WGS 기반 burden 검정(산호색; MAF < 0.1%, 5K–50K명, *p* < 2.5 × 10⁻⁶)으로 분기합니다. (b) 분자 수준의 작용 방식 대비로 common non-coding GWAS variant(전체 GWAS 신호의 93%, 조현병 95%)는 원거리 염색질 인핸서 루프에서 mRNA 발현량을 미세하게 조절하는 볼륨 다이얼(volume knob)로 작용하는 반면(OR 1.05–1.3; 조현병 OR 1.03–1.15) rare coding loss-of-function(LoF) variant는 단백질 코딩 엑손에서 단백질 산출을 끊어 큰 효과를 내는 전등 스위치(light switch)로 작용합니다(OR 2–50; 조현병 OR 3–50). (c) 인간 대뇌피질 피라미드 뉴런 내부의 세포 구획 매핑으로 287개 조현병 common GWAS locus(Trubetskoy et al. 2022, 남색; 유럽계에서 전체 common SNP가 liability 분산의 약 24%, genome-wide significant SNP 단독 약 2.4% 설명)와 10개 rare LoF 위험 유전자(Singh et al. 2022, 산호색; 각각 환자의 0.01–0.1%)는 염색질 조절 및 전사(*SETD1A*, *SP4*), 흥분성 글루탐산 시냅스 신호 및 흥분성(*GRIN2A*, *GRIA3*, *TRIO*, *CACNA1G*), 신경발달 경로로 함께 수렴하며 단백질 전환 및 핵 수송 구획(*CUL1*, *HERC1*, *RB1CC1*, *XPO7*)은 rare LoF 위험 유전자군(산호색 표식 단독)에서 추가적으로 지목됩니다.

