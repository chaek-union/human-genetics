# 20장. Allele 빈도

언뜻 당연해 보이지만 깊이 파고들면 매우 중요한 질문이 있습니다. 어떤 유전적 variant는 드문 것일까요, 흔한 것일까요?

한 사람의 genome을 시퀀싱해 참조 서열(reference sequence)에는 없는 variant를 발견했다면 그 사실만으로 무엇을 알 수 있을까요? 사실 별로 알 수 있는 것이 없습니다. 전 세계 수백만 명이 지닌 해롭지 않은 차이일 수도 있고 이 사람에게서 막 생겨난 질환 유발 mutation일 수도 있으며 그 중간 어딘가일 수도 있습니다. 한 사람의 genome만 들여다봐서는 판단할 수 없습니다.

유전적 변이(genetic variation)는 개인에게서 관찰되지만 그 의미는 **집단**(population) 안에서 바라볼 때 비로소 드러납니다. 한 사람에게만 나타난 DNA variant는 개인 특이적 사건에 불과해 생물학적으로 중요한 variant인지 별다른 의미가 없는 variant인지 알 수 없습니다. 반면 여러 사람에게 공유된 variant는 수천 세대에 걸쳐 유전적 지형을 빚어 온 **mutation, 자연선택**(natural selection), **유전적 부동**(genetic drift)의 복합적인 작용을 반영합니다.

Variant가 얼마나 흔하거나 드문지 나타내기 위해 유전학자들은 **allele 빈도**(allele frequency)라는 개념을 사용합니다. 어떤 locus에 존재하는 전체 allele copy 중 특정 variant를 지닌 copy의 비율이 얼마인지 묻는 단순한 개념이지만 놀라울 만큼 강력한 힘을 발휘합니다. Allele 빈도는 진화 역사, 질환 위험, 집단 구조(population structure)를 한눈에 보여 줍니다.

최근의 대규모 genome 분석 덕분에 allele 빈도를 전례 없는 해상도로 관찰할 수 있게 되었습니다. gnomAD 데이터베이스에는 다양한 집단의 **141,456명**을 시퀀싱한 자료가 담겨 있으며 수억 개의 variant가 목록화되어 있습니다([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). 수십만 명 가운데 단 한두 명에게만 나타나는 variant까지 포착할 만큼 방대한 이 데이터셋은 유전적 변이를 바라보는 방식을 근본적으로 바꾸어 놓았습니다.

이제 기본 개념부터 출발해 allele 빈도가 왜 중요한지 차근차근 살펴봅시다.

---

## Allele 빈도의 정의

**Allele 빈도**(allele frequency)는 집단 내 특정 locus(genome상의 특정 위치 또는 영역)에서 관찰되는 전체 allele 가운데 특정 allele이 차지하는 비율입니다. 집단의 모든 사람에게서 해당 locus의 allele copy를 전부 모았을 때 이 특정 variant를 지닌 copy가 몇 분의 몇인지 묻는다고 생각하시면 됩니다.

이때 인간이 이배체(diploid)라는 사실이 중요합니다. 사람은 모든 상염색체(autosome) locus의 allele을 어머니에게서 하나, 아버지에게서 하나씩 총 두 copy씩 물려받습니다. 따라서 한 사람은 집단의 전체 allele copy 수에 두 개의 allele을 기여합니다.

구체적인 예를 따라 계산해 봅시다. 21번 염색체의 특정 위치를 살펴보고 있다고 가정해 봅시다. 이 위치에서 대부분은 A(아데닌)를 지니지만 간혹 T(티민)를 지닌 사람이 있습니다.

이제 gnomAD 데이터셋 규모에 해당하는 **141,456명**을 시퀀싱했다고 떠올려 봅시다. 그중 **단 한 명**이 이 variant의 이형접합체(heterozygote)여서 A 하나와 T 하나를 가지고 있고 나머지 모든 사람은 AA입니다.

T allele의 빈도는 어떻게 계산할까요?

먼저 데이터셋에 포함된 전체 allele 수를 셉니다.
```
141,456명 × 사람당 allele 2개 = 전체 282,912개 allele
```

다음으로 관찰된 T allele이 몇 개인지 셉니다. 이형접합체 한 명이 T allele을 하나 지니고 있으므로 다음과 같습니다.
```
전체 282,912개 allele 중 T allele 1개
```

따라서 allele 빈도는 다음과 같습니다.
```
1 ÷ 282,912 = 0.0000035
```

보통 이 값은 백분율로 나타내어 **0.00035%**, 즉 100만 개당 약 3.5개꼴로 표기하는 극도로 드문 빈도입니다.

---

## Allele 빈도 계산 방법

일반 공식은 간단합니다.

**Allele 빈도 = (variant allele 수) ÷ (2 × 개인 수)**

핵심은 해당 variant allele의 동형접합체(homozygote, TT)에서는 variant allele을 두 개, 이형접합체(AT)에서는 하나 센다는 점입니다(**그림20-1a**, 결측 genotype이 없는 상염색체 기준이며 일반적으로는 관찰된 allele copy 수인 AC를 판정된 전체 allele copy 수인 AN으로 나눈 AF = AC ÷ AN으로 계산합니다). gnomAD 데이터셋(141,456명 = 전체 282,912개 allele)에서 네 가지 variant 보유 사례(carrier scenario)를 비교하면 이 개수가 빈도로 어떻게 환산되는지 분명하게 알 수 있습니다(**표20-1**, **그림20-1b**).

**표 20-1. gnomAD(전체 282,912개 allele)에서 variant 보유 사례별 allele 빈도 계산 예시.**

| 시나리오 | 이형접합체(AT) | 동형접합체(TT) | T allele 수 | 계산식 | 빈도 |
|----------|-------------------|------------------|-----------|-------------|-----------|
| T allele을 지닌 사람 1명 | 1 | 0 | 1 | 1 ÷ 282,912 | 0.00035% |
| 이형접합체 2명, 동형접합체 3명 | 2 | 3 | 8 | 8 ÷ 282,912 | 0.0028% |
| 이형접합체 10명 | 10 | 0 | 10 | 10 ÷ 282,912 | 0.0035% |
| 동형접합체 10명 | 0 | 10 | 20 | 20 ÷ 282,912 | 0.0071% |

**계산 규칙**: 이형접합체 한 명은 variant allele 1개를, 동형접합체 한 명은 variant allele 2개를 기여합니다. 네 사례의 빈도는 모두 0.1%보다 훨씬 낮으므로 이 장 뒷부분에서 다루는 분류 체계상 모두 극희귀변이(ultra-rare variant)에 해당합니다.

![염색체 쌍을 함께 그린 사람 20명, 붉은 띠가 다섯 개 있는 염색체 40개의 줄, 네모 밭과 그중 하나를 점 1,000개로 확대한 그림](../assets/figures/ch20_fig01_counting.png)

**그림 20-1. 사람 수가 아니라 copy 수 세기.** (a) 사람마다 염색체 copy가 두 개 있습니다. 붉은 띠가 T이고 띠가 없는 copy에는 A가 있습니다. AT인 세 명은 T를 하나씩, TT인 한 명은 두 개를 더합니다. 맨 아래 줄은 copy 40개를 모두 늘어놓은 것입니다. 시뮬레이션한 자료입니다. (b) gnomAD 규모의 표본이며 AT인 사람은 한 명(붉은색)입니다. 왼쪽의 네모 하나는 1,000명이고 폭이 좁은 마지막 네모는 456명입니다. 짙은 네모를 오른쪽에 확대했으며 점 하나가 한 사람입니다.

아래 애니메이션은 이 규칙을 시뮬레이션된 20명에게 먼저 적용한 뒤 gnomAD의 이형접합체 1명 사례에 적용합니다. 각 사람에게서 염색체 copy가 분리되어 나오는 모습을 살펴보십시오. 분모는 사람 수가 아니라 염색체 copy 수입니다.

<iframe src="../assets/animations/allele-count.html" title="해당 locus의 allele copy 수를 세어 allele 빈도를 구하는 과정" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![해당 locus의 allele copy 수를 세어 allele 빈도를 구하는 과정](../assets/animations/allele-count.png)

</iframe>

---

## Minor allele 빈도(MAF)

Genome의 대부분 위치에서는 집단 내에 두 가지 allele이 관찰됩니다. 두 가지 allele 가운데 빈도가 높은 쪽을 **major allele**, 빈도가 낮은 쪽을 **minor allele**이라고 부릅니다. Minor allele이 차지하는 비율이 **minor allele 빈도**(minor allele frequency, MAF)입니다.

예를 들어 어떤 위치의 allele 분포가 다음과 같다고 가정해 봅시다.
- 전체 allele의 92%가 A(major allele)
- 전체 allele의 8%가 T(minor allele)

이때 MAF는 0.08, 즉 8%입니다.

왜 굳이 minor allele에 주목할까요? 집단유전학(population genetics)과 전장 유전체 연관 분석(genome-wide association study, GWAS)에서는 주로 덜 흔한 variant에 관심을 두기 때문입니다. Major allele은 특정 집단에서 흔히 "기준" 또는 "일반적인" 상태에 해당하는 경우가 많습니다(다만 reference allele과 반드시 같지는 않습니다). 변화가 나타나는 쪽은 대개 minor allele이며 유전학이 연구하는 대상이 바로 그 변이입니다.

MAF는 variant를 분류할 때도 유용합니다. MAF > 5%인 variant는 많은 사람이 지닌 common variant입니다. MAF < 1%인 variant는 소수만 지닌 rare variant입니다. Common variant와 rare variant는 연구에서의 특성과 진화적 함의가 서로 다르므로 이러한 구분이 중요합니다.

---

## 빈도에 따른 variant 분류

유전학자들은 allele 빈도에 따라 variant를 여러 범주로 나눕니다. 그러나 **정확한 기준값은 연구와 맥락에 따라 상당히 다릅니다**. 보편적으로 합의된 단일 기준은 없으며 각 분야는 구체적인 연구 질문과 데이터셋 특성에 맞추어 서로 다른 기준값을 적용합니다.

### 주요 분류 체계

문헌에는 서로 다른 연구 질문과 설계를 반영한 여러 분류 체계가 공존합니다(**표20-2**, **그림20-2a**).

**표 20-2. 주요 인간 유전학 연구에서 사용하는 대표적 allele 빈도 분류 기준.**

| 연구 | Common | Low-frequency | Rare | 극희귀변이(Ultra-rare)/Singleton |
|-------|--------|---------------|------|----------------------|
| **1000 Genomes ([Byrska-Bishop et al. 2022, Cell](https://doi.org/10.1016/j.cell.2022.08.004))** | AF > 1% | – | AF ≤ 1% (singleton 제외) | Singleton(AC = 1, 한 copy만 관찰) |
| **조현병 유전학 ([Akingbuwa et al. 2022, Molecular Psychiatry](https://doi.org/10.1038/s41380-022-01621-8))** | MAF > 1% | – | AF < 0.1% (singleton 제외) | Singleton만 포함 |
| **유전자 발현(gene expression) 유전력(heritability) ([Hernandez et al. 2019, Nature Genetics](https://doi.org/10.1038/s41588-019-0487-7))** | – | – | – | Singleton; gnomAD MAF < 0.01% |
| **알츠하이머병/치매 GWAS ([Andrews et al. 2023, EBioMedicine](https://doi.org/10.1016/j.ebiom.2023.104511))** | MAF > 5% | 1–5% | 0.1–1% | MAF < 0.1% |
| **COVID-19 중증도 ([Fallerini et al. 2021, Human Genetics](https://doi.org/10.1007/s00439-021-02397-7))** | MAF ≥ 5% | 1% ≤ MAF < 5% | 0.1% ≤ MAF < 1% | MAF < 0.1% |

**핵심 관찰**: 한 종설 논문에서 지적했듯이 "rare variant의 MAF 기준값은 아직 명확히 규정되지 않았으며" 연구에 따라 0.1%에서 5% 사이로 달라집니다([Momozawa & Mizukami 2021, Journal of Human Genetics](https://doi.org/10.1038/s10038-020-00845-2)). 기준값은 어느 정도 편의적인 경계이므로 구체적인 연구 질문, 질환 침투도(penetrance), 확보 가능한 표본 크기(sample size)에 따라 선택해야 합니다.

### 기준값이 연구마다 다른 이유

빈도 기준값의 차이는 연구마다 강조하는 우선순위가 다름을 보여 줍니다.

**질환별 특성**: 침투도가 높은 신경정신질환에서는 최근에 발생했으며 적응도에 매우 해로운 영향을 미치는 mutation일 가능성이 큰 극희귀변이나 singleton에 집중하는 경우가 많습니다. 조현병 유전학 연구에서는 극희귀변이(singleton만 포함)가 질환과 가장 강한 연관을 보인 반면 singleton을 제외한 "rare" variant(AF < 0.1%)에서는 유의한 enrichment가 나타나지 않았습니다([Akingbuwa et al. 2022, Molecular Psychiatry](https://doi.org/10.1038/s41380-022-01621-8)). 이는 가장 해로운 variant가 진정한 의미의 극희귀변이임을 시사하며 특정 질환에서 엄격한 기준값을 사용하는 근거가 됩니다.

**방법론적, 기술적 제약**: 같은 논문 안에서도 기준값이 달라질 수 있습니다. 1000 Genomes 프로젝트를 높은 coverage(30×)로 다시 시퀀싱했을 때 연구진은 발굴한 variant를 singleton, rare(AF ≤ 1%), common(AF > 1%)으로 나누었습니다. 같은 논문에서 imputation 성능을 평가할 때는 very rare(MAF < 0.5%), rare(0.5% ≤ MAF < 5%), common(MAF ≥ 5%) 기준을 적용했습니다([Byrska-Bishop et al. 2022, Cell](https://doi.org/10.1016/j.cell.2022.08.004)). Genotyping array 기반 GWAS는 imputation 한계 때문에 전통적으로 MAF > 5%에 집중해 왔지만 전장 유전체 시퀀싱(whole-genome sequencing, WGS)의 도입으로 더 세밀한 구간 구분이 가능해졌습니다.

**통계적, 생물학적 고려**: 유전자 발현을 다룬 연구에서는 singleton이 설명하는 유전력의 90%가 gnomAD 집단 빈도 < 0.01%인 variant에서 비롯된다는 사실을 밝혔습니다([Hernandez et al. 2019, Nature Genetics](https://doi.org/10.1038/s41588-019-0487-7)). 기능적으로 중요한 조절 variant(regulatory variant)가 자연선택에 의해 극도로 낮은 빈도로 유지된다는 뜻이며 특정 생물학적 질문에서 "극희귀변이"의 정의를 더욱 엄격하게 잡는 이유가 됩니다.

유전학 논문을 읽을 때는 저자가 빈도 범주를 어떻게 정의했는지 항상 확인해야 합니다. 해석의 방향이 달라지기 때문입니다.

### Singleton의 신뢰성과 singleton heritability 이해하기

연구에서 singleton을 강조할 때는 두 가지 실무적 질문이 자연스럽게 따라옵니다. 첫째, 수천 명 가운데 단 한 사람에게만 관찰된 variant를 무작위 시퀀싱 오류(sequencing error)와 어떻게 구분할 수 있을까요? 핵심은 코호트 차원의 횟수와 개인 차원의 read 근거를 구별하는 것입니다. Allele count가 `AC = 1`이라는 말은 코호트 안에서 그 variant를 지닌 사람이 한 명이라는 뜻이지 시퀀싱 read가 하나뿐이라는 뜻이 아닙니다. 보유자 한 사람의 genome을 36× 깊이로 시퀀싱했을 때 실제 이형접합 singleton은 정방향과 역방향 가닥의 약 절반에 해당하는 read에서 높은 유전형 품질(genotype quality)과 함께 관찰되는 반면(예: 대립유전자 깊이 `AD = [18, 18]`), 무작위 염기 판정 오류는 read 한두 개에만 치우칩니다(`AD = [35, 1]`). 이어서 gnomAD 같은 대규모 외부 참조 데이터베이스와 대조하면 코호트 내 singleton이 실제 집단에서도 극도로 드문 variant인지 아니면 작은 표본에서 우연히 한 번 뽑힌 저빈도 allele인지 가려낼 수 있습니다([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)).

둘째, 한 사람에게만 관찰된 variant로 **singleton heritability**를 어떻게 추정할 수 있을까요? 개별 singleton마다 회귀 기울기를 따로 구하려 하면 보유자가 한 명뿐이어서 자유도가 부족하므로 표준 단일 variant 회귀는 작동하지 않습니다. 대신 분산 성분 모형(variance-component model)과 Haseman–Elston 회귀는 유전자 주변 구간이나 전체 genome에 걸쳐 모든 singleton을 하나의 희귀변이 부담 점수나 유전적 유사도 요약값으로 묶어, 극희귀 singleton을 더 많이 지닌 개인(또는 희귀변이 양상을 공유하는 쌍)에서 표현형 분산이나 극단적 발현 편차가 체계적으로 커지는지를 추정합니다([Weiner et al. 2023, Nature](https://doi.org/10.1038/s41586-022-05684-z)). 또한 "singleton 유전력의 90%가 gnomAD 빈도 < 0.01%인 variant에서 나온다"는 문장을 읽을 때는 분모를 정확히 보아야 합니다. 전체 형질 분산이 100이고 모든 singleton을 합쳐 설명하는 유전력이 2(2%)라면, singleton 유전력의 90%는 전체 100 중 90이 아니라 2 중 1.8을 뜻합니다. 90%라는 수치는 작은 표본에서 우연히 한 번 관찰된 흔한 allele이 아니라 진정한 극희귀변이가 singleton 유전력 몫의 대부분을 차지함을 보여 줍니다.

### 일반적인 분류 틀

연구마다 정확한 경계값은 조금씩 다르지만 대다수 분석은 **표20-3**과 **그림20-2b**에 정리한 일반적인 틀을 따릅니다.

**표 20-3. Minor allele 빈도의 일반적 범주, 전형적인 allele 발생 후 경과 시간(allele age), 자연선택 양상 및 연구 시사점.**

| 범주 | 전형적인 MAF 범위 | 전형적인 allele 발생 후 경과 시간(allele age) | 자연선택 양상 | 연구 시사점 |
|----------|-------------------|-------------------|-------------------|-------------------|
| **Common** | > 5% | 수천 년에서 수만 년 | 대개 중립이거나 약한 선택 | GWAS에 유용함; 높은 statistical power(실제 연관을 검출할 통계적 능력) |
| **Low-frequency** | 1–5% | 중간 | 약한 선택 또는 최근 확산 | 중간 수준의 statistical power; 특화된 설계 필요 |
| **Rare** | 0.1–1% (또는 < 1%) | 최근(수백 년에서 수천 년) | 흔히 정화 선택(purifying selection)을 받음; 기능적일 가능성 | 효과는 크지만 연구하기 어려움; 낮은 statistical power |
| **Ultra-rare(극희귀변이)** | < 0.1% | 매우 최근 | 강한 선택; 해로운 경우가 많음 | 주로 시퀀싱으로 탐지; 특정 개인이나 가족에 국한되는 경우가 많음 |
| **Private(singleton 포함)** | ~0% | 최근 발생한 경우가 많음(1–10세대); *de novo*일 수도 있음 | 빈도만으로 선택의 여과 여부를 판단하기 어려움 | 생물학적 의미가 불확실함; 대부분 소실됨 |

### 범주별 핵심 특징

**Common variant**는 적응도(fitness)를 크게 해치지 않았기 때문에 수많은 세대를 거쳐 살아남았습니다. 대부분 비코딩(non-coding) 영역에 위치하거나 기능적 영향이 미미합니다. 자연선택이 작용할 충분한 시간이 지난 오래된 variant이므로 적응도에 매우 큰 해를 끼쳤다면 이미 사라졌을 가능성이 높습니다. 빈도가 높다는 특성 덕분에 연관을 탐지하려면 해당 variant를 지닌 사람이 많이 필요한 GWAS에 이상적입니다.

**Rare variant**는 전혀 다른 이야기를 들려줍니다. gnomAD 데이터에는 인상적인 양상이 나타납니다. 조기 종결 코돈(premature stop codon)을 만들거나 스플라이싱(splicing)을 방해하여 유전자 산물의 기능을 감소시키거나 상실시킬 수 있는 loss-of-function variant를 조사했을 때 대다수가 **singleton**(데이터셋에서 allele이 한 copy만 관찰된 variant)으로 확인되었습니다([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). 각 variant가 141,456명 중 단 한 사람에게만 나타난 것입니다. 중요한 유전자가 손상되면 적응도가 떨어져 **정화 선택**(purifying selection)이 이 해로운 variant가 퍼지기 전에 제거하기 때문입니다. Rare variant는 생물학적 기능에 영향을 미치는 경우가 많고 적응도에 해로운 영향을 주는 경우도 많으며 자연선택이 끊임없이 빈도를 억제하기 때문에 드문 상태로 유지됩니다.

"Rare"의 정의는 맥락에 따라 달라집니다. 이형접합체에서도 증상이 나타나는 고침투도 멘델 질환(Mendelian disease)에서는 benign variant(병원성이 없는 variant)를 걸러내기 위해 더 엄격한 기준(MAF < 0.1% 또는 < 0.01%)을 적용하는 경우가 많습니다([Hall et al. 2018, European Journal of Human Genetics](https://doi.org/10.1038/s41431-018-0169-4)). 침투도가 낮은 복합 질환(complex disease)에서는 보다 완화된 기준(MAF < 1% 또는 < 5%)이 흔히 쓰입니다. 적절한 기준은 예상 질환 유병률(prevalence), 침투도, 유전적 이질성(genetic heterogeneity)에 따라 결정됩니다.

**Private variant**(특정 개인, 가족 또는 집단에 국한되어 관찰되는 variant)는 발생한 지 너무 최근이라 자연선택에 대한 정보를 많이 주지 못합니다. 아직 진화적 힘의 검증을 거치지 않았기 때문입니다. 대부분 해당 개인에서 *de novo*로 생겨났거나 새로운 mutation을 지닌 부모에게서 막 물려받은 것입니다. 대부분은 앞으로 몇 세대 안에 우연이나 자연선택으로 사라지겠지만 중립이거나 유리한 극소수는 살아남거나 확산될 수도 있습니다.

데이터셋이 커지면서 이 범주들 사이의 구분은 훨씬 또렷해졌습니다. 140,000명 이상을 시퀀싱한 덕분에 수백 명에게 나타나는 variant와 단 한두 명에게만 나타나는 variant를 자신 있게 구분할 수 있게 되었습니다. 작은 표본에서는 불가능했던 일입니다.

![끝나는 빈도가 서로 다른 색 막대 다섯 줄, 빈도가 높을수록 짙은 점이 많아지는 점 100개짜리 격자 네 개와 그 아래의 색 빈도 축, 나이를 나타내는 노란 쐐기](../assets/figures/ch20_fig02_categories.png)

**그림 20-2. 빈도 범주, 기준값, 보유자 수.** (a) **표20-2**의 기준값입니다. 빈 구간은 그 연구에서 범주를 정하지 않은 범위입니다. 조현병 연구에서 rare variant는 0.1% 미만, common variant는 1% 초과입니다. 유전자 발현 연구에서 극희귀변이는 0.01% 미만입니다. (b) 짙은 점은 100명 가운데 copy를 하나 이상 지닌 사람이며 allele 빈도 0.05%, 0.5%, 2%, 8%에서 기대되는 수입니다. Singleton은 전체 데이터셋에서 한 copy만 보인 variant입니다. 두 빈도 축은 모두 로그 척도이며 극희귀변이는 왼쪽으로 더 이어집니다. 노란 쐐기는 allele의 전형적인 나이이며 빈도가 높을수록 오래되었습니다.

---

## 자연선택과 allele 빈도

Allele 빈도는 기술 통계량(descriptive statistic)인 동시에 진화 역사를 들여다보는 창입니다. 어떤 variant의 빈도를 보면 자연선택이 그 variant에 어떻게 작용했는지 짐작할 수 있습니다.

자연선택을 일종의 체로 생각해 봅시다. 유리한 mutation은 퍼지는 경향이 있지만 copy 수가 몇 개뿐일 때는 새로 생겨난 유리한 mutation도 대부분 우연에 의해 사라집니다. 중립 mutation(neutral mutation)은 무작위로 떠돌다 일부는 남고 일부는 사라집니다. 해로운 mutation은 체에 걸려 제거됩니다. Variant의 빈도는 이 과정들 가운데 무엇이 지배적이었는지 반영합니다.

### 빈도와 기능적 영향의 관계

Genome 데이터에는 뚜렷한 경향이 나타납니다. **Variant의 기능적 영향이 심각할수록 빈도가 더 낮아지는 경향입니다.**

- **Synonymous variant**(아미노산을 바꾸지 않음, **그림20-3a**) → 흔한 경우가 많음
- **Missense variant**(아미노산 하나를 바꿈) → 중간 정도의 빈도
- **Nonsense variant**(조기 종결 코돈을 형성하여 단백질 번역을 조기에 종료시킴) → 거의 항상 드묾

이러한 단계적 빈도 변화는 자연선택의 강도를 반영합니다. 유전자를 완전히 망가뜨리는 variant는 빠르게 제거됩니다. 영향이 미세한 variant는 제거되는 데 더 오래 걸리거나 효과가 충분히 작다면 중간 빈도까지 부동으로 올라갈 수 있습니다(**그림20-3b**).

![한 코돈이 세 가지로 바뀐 모습과 그 아미노산 사슬, 가는 선이 각각 높은 빈도와 그보다 낮은 빈도와 매우 낮은 빈도까지 올라간 그래프 세 개](../assets/figures/ch20_fig03_effect.png)

**그림 20-3. 해로운 variant는 드문 상태로 남습니다.** (a) 코돈 CAA에서 한 글자(색칠한 칸)가 바뀌었습니다. Synonymous 변화는 아미노산을 유지하고 missense 변화는 아미노산을 바꾸며(보라색) nonsense 변화는 사슬을 멈추어(정지 표지) 나머지(점선)가 만들어지지 않습니다. (b) 선 하나는 새로운 variant 하나이며 copy 1,000개 가운데 1개(0.1%)에서 시작합니다. 맨 아래에 닿은 선은 사라진 variant이며 제목의 숫자는 common variant가 된 수입니다. 굵은 선은 5%(점선, 파란 영역)를 넘은 variant입니다. 이 시뮬레이션에서 synonymous, missense, nonsense variant는 각각 0%, 2%, 20% 덜 전달됩니다. 이 값은 설명을 위해 정한 것입니다. 빈도 축은 로그 척도입니다.

아래 애니메이션은 이러한 빈도 차이가 형성되는 과정을 보여 줍니다. 시뮬레이션된 500명 규모의 집단에서 각 유형의 신규 variant 500개를 추적합니다. 적응도 감소량(fitness cost)은 실제 variant에서 측정한 값이 아니라 설명을 위해 설정한 값입니다.

<iframe src="../assets/animations/effect-frequency.html" title="1,000세대 동안 추적한 신규 synonymous, missense, nonsense variant" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![1,000세대 동안 추적한 신규 synonymous, missense, nonsense variant](../assets/animations/effect-frequency.png)

</iframe>

### 선택 계수와 유효 집단 크기

새로운 variant의 운명은 두 가지 요소에 달려 있습니다.
1. **선택 계수**(selection coefficient, s): 적응도에 미치는 영향의 크기
2. **유효 집단 크기**(effective population size, Ne): 실제 집단과 동일한 수준의 유전적 부동을 나타내는 이상적인 집단의 크기

여기에 핵심 관계식이 성립합니다.

> **자연선택은 s > 1/Ne일 때만 효과적으로 작용합니다**

선택 계수가 이 근사적 경계값보다 작으면 해당 variant는 중립처럼 행동합니다. 그 운명은 자연선택이 아니라 무작위적 우연(**유전적 부동**)의 상대적 영향에 의해 결정됩니다(**그림20-4a**).

**큰 집단에서는**:
- Ne가 크므로 1/Ne이 작음
- 아주 미세한 적응도 차이도 중요하게 작용함
- 자연선택이 해로운 variant를 효율적으로 제거함
- 해로운 allele이 거의 살아남지 못함

**작은 집단에서는**:
- Ne가 작으므로 1/Ne이 큼
- 큰 적응도 영향만이 부동을 이길 수 있음
- 약하게 해로운 variant도 중립처럼 행동함
- 더 많은 해로운 allele이 우연히 존속함(**그림20-4b**)

아래 애니메이션은 먼저 부동만으로 시작하여 매 세대가 이전 세대에서 무작위로 고른 allele copy를 복사하는 과정을 보여 줍니다. 이어서 동일한 해로운 allele(s = 1%)을 25명 집단과 5,000명 집단에 투입합니다. 이 예시는 시뮬레이션이며 여기서 Ne는 집단의 사람 수와 같습니다.

<iframe src="../assets/animations/drift-selection.html" title="작은 집단과 큰 집단에 놓인 동일한 해로운 allele" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![작은 집단과 큰 집단에 놓인 동일한 해로운 allele](../assets/animations/drift-selection.png)

</iframe>

인간 집단의 유효 집단 크기는 유전적 계통(genetic ancestry)에 따라 중간 수준(Ne ≈ 10,000–50,000)이므로 자연선택은 적응도에 미치는 영향이 약 0.01–0.002% 수준으로 매우 작은 variant에도 작용할 수 있습니다(**그림20-4c**). 그럼에도 약간 해로운 많은 variant는 낮은 빈도로 유지되며 결국 자연선택에 제거되거나 우연히 사라질 때까지 집단 속에 머뭅니다.

이 점이 loss-of-function variant가 압도적으로 드물지만 완전히 사라지지는 않는 이유를 설명합니다. Mutation을 통해 계속 새로 생겨나고 유한한 집단에서는 자연선택이 이를 완전히 걸러내는 데 시간이 걸리기 때문입니다. 일부는 사라지기 전까지 몇 세대 동안 남아 있고 소수는 자연선택이 따라잡기 전에 우연히 더 높은 빈도까지 올라가기도 합니다.

![선으로 이어진 붉은 점과 파란 점 여덟 줄, 작은 집단과 큰 집단의 선 열 개씩을 그린 그래프 두 개, 대각선을 경계로 초록색과 보라색으로 나뉜 그래프](../assets/figures/ch20_fig04_drift.png)

**그림 20-4. 유전적 부동과 자연선택.** (a) 한 줄은 copy 20개로 이루어진 한 세대이며 맨 위가 첫 세대입니다. 붉은 copy가 T, 파란 copy가 A입니다. 선은 각 copy와 그 copy가 유래한 앞 세대의 copy(무작위로 고름)를 잇습니다. 백분율은 T의 빈도이며 여기서 T는 이롭지도 해롭지도 않습니다. (b) 40%에서 시작한 해로운 allele을 10번씩 시뮬레이션했습니다. 25명에서는 우연이 결과를 정하며 10번 가운데 3번은 100%에 이르렀습니다. 5,000명에서는 10번 모두 줄었습니다. (c) s = 1/Ne 선의 위쪽(초록색)에서는 자연선택이, 아래쪽(보라색)에서는 부동이 결과를 정합니다. 두 점은 (b)의 두 집단이고 색이 더 짙은 띠는 인간 집단(Ne 10,000–50,000)입니다. 두 축 모두 로그 척도입니다. (a)와 (b)는 시뮬레이션한 자료입니다.

### Allele 빈도와 효과 크기의 스펙트럼

Allele 빈도와 효과 크기(effect size) 사이의 역의 관계는 유전 질환에서 뚜렷한 양상을 만들어 냅니다. Genome 전역의 variant는 얼마나 흔한지(minor allele 빈도)와 질환 위험에 얼마나 큰 영향을 미치는지(효과 크기)라는 두 차원 위에 놓이며 알츠하이머병의 유전적 조성(genetic architecture) 사례가 이를 잘 보여 줍니다(**그림20-5**).

![Minor allele 빈도와 효과 크기로 나타낸 알츠하이머병의 유전적 조성](../assets/figures/Andrews2023-EBioMed-Fig1.jpg)

**그림 20-5. 알츠하이머병의 유전적 조성(genetic architecture)에서 나타나는 allele 빈도와 효과 크기의 관계.** Variant는 집단 내 minor allele 빈도(x축, 로그 척도)와 odds ratio(OR)로 나타낸 효과 크기(y축, 로그 척도)의 두 차원에 개념적으로 배치되어 있습니다. 상염색체 우성(autosomal dominant) 알츠하이머병을 일으키는 *APP*, *PSEN1*, *PSEN2*의 고침투도 mutation은 극도로 드물면서 효과 크기가 매우 크므로 수치 축 바깥의 왼쪽 위에 별도로 표시되어 있습니다. *APOE* genotype은 중간 양상을 보이며 ~3% 빈도의 *APOE* ε4/ε4 genotype은 상당한 위험(OR ~12)을 부여합니다. GWAS로 발굴된 variant 대부분은 common variant 또는 low-frequency variant(MAF > 0.01)에 해당하며 효과 크기가 작습니다(OR < 1.5). 회색 음영 영역은 각 빈도에서 80% statistical power로 탐지할 수 있는 효과 크기 범위를 유효 표본 크기(effective sample size)가 382,472인 경우(위쪽 경계)부터 1,000,000(1 million)인 경우(아래쪽 경계)까지 나타냅니다. 이러한 양상은 자연선택의 결과입니다. 해로운 효과가 강한 variant는 정화 선택에 의해 드문 상태로 유지되며 오래 살아남은 common variant는 적응도에 미치는 영향이 약하거나 중립이어야 합니다. 빈도와 효과 크기 사이의 같은 역의 관계는 많은 복합 질환에서 공통으로 나타납니다. Source: Andrews, S. J. et al. (2023). The complex genetic architecture of Alzheimer's disease: novel insights and future directions. *EBioMedicine*, 90:104511 ([DOI](https://doi.org/10.1016/j.ebiom.2023.104511)). License: CC BY-NC-ND 4.0.

---

## 정리와 다음 장 안내

사람 수가 아니라 염색체 copy 수를 세는 일은 집단유전학의 핵심입니다. 인간은 이배체이므로 allele 빈도는 variant allele의 수(이형접합체당 1개, 동형접합체당 2개)를 전체 개인 수의 두 배로 나누어 구합니다(일반적으로는 AC ÷ AN). Genome 전반에 걸친 빈도 범주, 즉 오래된 흔한 다형성(polymorphism, MAF > 5%)부터 최근의 rare variant(< 1%)와 새로 생긴 singleton에 이르는 분포는 정화 선택과 유전적 부동 사이의 균형을 포착합니다. gnomAD의 대다수 loss-of-function mutation과 *APP*, *PSEN1*, *PSEN2*의 효과가 큰 allele처럼 강하게 해로운 variant는 적응도 감소량이 부동 경계(`s > 1/Ne`)를 넘어설 때마다 드문 상태로 억제됩니다. 반면 인간 집단(`Ne ≈ 10,000–50,000`)에서는 약하게 해로운 allele이 낮은 빈도로 부동하며 남을 수 있고 common variant는 개별 효과는 작지만 그 효과가 합쳐져 복합 형질(complex trait)의 유전력에 기여합니다. 이러한 빈도 양상은 임상에서 희귀한 pathogenic 후보와 흔한 benign 다형성(benign polymorphism)을 가려내는 중요한 해석 기준이 되며 GWAS와 rare variant 시퀀싱 연구의 statistical power 설계에도 직접적인 지침을 제공합니다.

이제 한 가지 중요한 질문이 남습니다. 왜 같은 variant라도 집단에 따라 빈도가 다를까요? 이어서 **집단 구조**(population structure)를 살피면 이주, 격리, 유전적 혼합(admixture)이라는 인류 역사가 집단 간 점진적인 빈도 차이를 어떻게 만들었는지, 유전적 계통이 사회적 범주와 어떻게 다른지, 그리고 principal component analysis(주성분 분석, PCA)가 연관 분석에서 유전적 계통에 의한 교란(ancestry confounding)을 어떻게 줄이는지 이해할 수 있습니다.

나아가 **유전적 연관**(genetic linkage), **재조합**(recombination), **haplotype**을 따라가면 염색체상에서 서로 가까운 variant들이 함께 유전되면서 어떻게 상관관계를 형성하고 재조합이 이를 다시 섞으며 haplotype이 그 역사를 어떻게 보존하는지 살펴볼 수 있고, 마지막으로 **Variant Call Format(VCF)**에서는 allele 빈도, genotype, 주석(annotation) 정보가 집단 규모 유전체학을 뒷받침하는 표준 데이터 구조에 어떻게 저장되는지 알아봅니다.

