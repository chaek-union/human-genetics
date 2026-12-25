# 11장. 반수체 기능 부전

근본적인 질문 하나에서 시작해 보겠습니다. 우리는 어머니에게서 하나, 아버지에게서 하나씩 모든 유전자의 사본을 두 개 가지고 있는데 왜 두 사본이 모두 필요할까요? 많은 유전자에서는 굳이 둘 다 필요하지 않습니다. 정상 작동하는 사본 하나만으로도 세포 기능을 원활히 유지할 만큼 충분한 단백질을 만들어 냅니다. 그러나 어떤 유전자들은 훨씬 까다롭습니다. 이런 유전자를 **반수체 기능 부전(haploinsufficient)** 유전자라고 하며 정상 기능을 유지하려면 두 사본 모두 단백질을 계속 생산해야 합니다. **Protein-truncating variant(PTV)**로 사본 하나가 망가지면 단백질이 충분히 만들어지지 않아 발달 장애나 암 같은 문제가 발생합니다.

물론 모든 유전자가 이처럼 민감한 것은 아닙니다. 일부 유전자는 사본 하나는 물론 둘 다 잃어도 뚜렷한 해가 나타나지 않습니다. 이러한 **loss-of-function 내성(loss-of-function tolerant)** 유전자는 우리 genome의 예비 시스템처럼 작동합니다. 과학자들은 어떤 유전자가 어느 범주에 속하는지 어떻게 알아낼까요? 대규모 집단에서 실제로 관찰되는 PTV 수를 우연히 기대되는 수와 비교하는 **loss-of-function 불내성 확률(probability of loss-of-function intolerance, pLI)**과 **loss-of-function 관측 대 기대 상한 비율(loss-of-function observed/expected upper bound fraction, LOEUF)**이라는 지표를 사용합니다. 특정 유전자에서 PTV가 기대치보다 훨씬 적게 나타난다면 이는 해당 variant가 생존과 번식 능력인 **적합도(fitness)**를 낮추기 때문에 진화 과정에서 **정화 선택(purifying selection)**이 이를 제거해 왔다는 신호입니다.

이 장에서는 반수체 기능 부전(haploinsufficiency)의 개념, 일부 유전자가 기능 소실을 다른 유전자보다 잘 견디는 이유, 그리고 집단 규모 데이터를 이용해 이러한 차이를 측정하는 방법을 설명합니다.

---

## 반수체 기능 부전 유전자와 반수체 기능 충족 유전자

먼저 정의부터 살펴보겠습니다. **반수체 기능 부전**은 유전자 사본 하나가 대개 PTV로 인해 기능을 잃었을 때 남은 사본 하나만으로 정상 기능을 유지할 만큼 충분한 단백질을 생산하지 못하는 현상입니다. 그 결과 질환이나 비정상 형질이 나타납니다.

설탕 두 컵이 꼭 필요한 케이크 레시피를 떠올려 보십시오. 설탕이 한 컵밖에 없다면 케이크 비슷한 것은 구워질지 몰라도 맛과 식감이 제대로 나오지 않습니다. 반수체 기능 부전 유전자는 바로 그런 레시피처럼 두 사본이 모두 제 역할을 해야 합니다.

반면 **반수체 기능 충족(haplosufficiency)**은 온전한 사본 하나만으로도 정상 작동하는 **반수체 기능 충족(haplosufficient)** 유전자의 특성을 뜻합니다. 설탕 한 컵만으로도 충분히 맛있게 완성되는 관대한 레시피에 비유할 수 있습니다. 한 걸음 더 나아가 사본 하나는 물론 두 사본 모두를 완전히 비활성화해도 건강 문제를 일으키지 않는 **loss-of-function(LoF) 내성** 유전자도 있습니다. 이러한 유전자는 genome의 다른 위치에 예비 사본이 있거나 생존과 번식에 결정적이지 않은 경우가 많습니다.

<iframe src="../assets/animations/gene-dosage.html" title="정상 사본 하나가 신경세포에는 부족하지만 기도 세포에는 충분한 이유" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![정상 사본 하나가 신경세포에는 부족하지만 기도 세포에는 충분한 이유](../assets/animations/gene-dosage.png)

</iframe>

이 애니메이션은 두 유형에 속하는 유전자를 하나씩 비교합니다. *SCN2A*는 신경세포의 나트륨 채널을, *CFTR*은 기도 내벽 세포의 염화물 채널을 암호화합니다. 두 세포 모두 각 유전자 사본이 채널의 절반씩을 공급하므로 사본 하나에 PTV가 생기면 채널의 절반만 남습니다. 신경세포는 그 이상이 필요하지만 기도 세포는 절반으로도 충분합니다. 이 때문에 *SCN2A*의 손상된 사본 하나는 질환을 일으키는 반면 *CFTR*의 손상된 사본 하나를 지닌 사람은 건강한 보인자로 지냅니다. 점선은 실제 측정된 역치가 아니라 개념을 나타낸 것입니다.

반수체 기능 부전 유전자는 생산되는 단백질의 양인 **유전자 용량(gene dosage)**에 극도로 민감합니다. 그 양이 절반으로 줄어들면 문제가 생깁니다. 그런데 흥미로운 사실이 있습니다. PTV는 유전자 기능을 파괴하는 심각한 mutation임에도 건강한 사람 한 명이 평균 약 100개의 PTV를 지닌 채 살아갑니다. 185개의 genome을 분석한 연구에 따르면 이러한 PTV의 대부분은 건강에 영향을 주지 않는 LoF 내성 유전자에 위치합니다([MacArthur et al. 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/)). 따라서 PTV가 존재한다는 사실만으로 곧바로 재앙이 닥치는 것은 아니며 어느 유전자가 타격을 입었는지가 결정적입니다.

건강한 성인에서 필터링 기준에 따른 PTV 빈도를 비교해 보면 시퀀싱 오류와 기타 인공 산물을 걸러낸 고신뢰 PTV는 필터링 전 전체 집합보다 훨씬 드뭅니다([MacArthur et al. 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/), 그림 1). 이는 겉보기 PTV 중 상당수가 기술적 오류인 데다 실제 PTV도 건강에 큰 영향을 주지 않는 LoF 내성 유전자에 흔히 생기기 때문입니다. 진정으로 중요한 유전자, 즉 반수체 기능 부전 유전자에서는 건강한 사람에게서 PTV가 거의 발견되지 않습니다.

---

## 자연선택과 정화 선택

반수체 기능 부전 유전자에서 PTV가 이토록 드문 이유는 무엇일까요? 해답은 세대를 거듭하며 **적합도**(생존과 번식)를 높이는 형질은 보존하고 해로운 형질은 걸러내는 과정인 **자연선택(natural selection)**에 있습니다.

이를 아주 느리게 진행되는 경주에 비유해 보겠습니다. 질병 저항성 향상처럼 생존과 출산에 유리한 mutation을 지니고 있다면 그 mutation은 집단 전체로 퍼져 나갑니다. 반대로 뇌 발달에 필수적인 유전자의 PTV처럼 생존이나 번식 가능성을 떨어뜨리는 mutation을 지니고 있다면 자손을 남기지 못해 그 mutation은 당대에서 사라집니다. 진화는 이런 방식으로 어떤 variant가 집단에 남을지 결정합니다.

**정화 선택**은 그중에서도 해로운 mutation을 제거하는 데 초점을 맞춘 자연선택의 한 형태입니다. 말하자면 genome의 품질 관리 시스템입니다. 반수체 기능 부전 유전자의 PTV는 질환을 일으키거나 생존을 위협하거나 번식을 저해하므로 해롭습니다. 정화 선택이 이러한 variant를 집단에서 적극적으로 제거하기 때문에 건강한 사람의 대규모 데이터셋에서는 극히 드물게 관찰됩니다.

반면 LoF 내성 유전자의 PTV는 적합도를 해치지 않으므로 더 흔합니다. 냄새를 감지하는 후각 수용체 유전자가 좋은 예입니다. 우리 genome에는 이런 유전자가 수백 개나 있어 그중 하나를 잃어도 큰 문제가 없으므로 PTV가 비교적 자주 나타납니다. 선택압이 없으면 제거도 일어나지 않습니다.

<iframe src="../assets/animations/purifying-selection.html" title="동일한 신규 PTV가 CFTR에서는 전달되고 SCN2A에서는 소실되는 과정" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![동일한 신규 PTV가 CFTR에서는 전달되고 SCN2A에서는 소실되는 과정](../assets/animations/purifying-selection.png)

</iframe>

이 애니메이션은 7세대에 걸쳐 세대당 16명의 변화를 추적합니다. 두 유전자에서 동일한 12개의 PTV가 발생하므로 mutation 조건은 양쪽이 똑같습니다. 유일한 차이는 *SCN2A* PTV 보유자가 자손을 남기는 경우가 거의 없다는 점입니다. *CFTR*에서도 다섯 개의 PTV가 사라지지만 이는 각 자녀가 부모의 variant를 절반 확률로 물려받는 과정에서 우연히 일어난 결과입니다. 이 데이터는 시뮬레이션이며 실제 집단보다 규모가 훨씬 작습니다.

끊임없이 새로운 PTV를 만들어 내는 mutation과 해로운 PTV를 제거하는 정화 선택 사이의 이러한 상호작용은 어떤 유전자가 loss-of-function mutation에 "불내성"을 보이고 어떤 유전자가 내성을 보이는지 이해하는 핵심입니다.

---

## pLI와 LOEUF를 이용한 반수체 기능 부전 측정

그렇다면 과학자들은 반수체 기능 부전 유전자를 실제로 어떻게 찾아낼까요? 핵심 전략은 대규모 집단을 살피며 "이 유전자에서 관찰된 PTV 수가 *기대되는* 수에 비해 얼마나 되는가?"라고 묻는 것입니다. 관찰된 PTV 수가 기대치보다 훨씬 적다면 해롭기 때문에 정화 선택이 제거해 왔을 가능성이 큽니다. 그런 유전자가 바로 반수체 기능 부전 유전자일 가능성이 높습니다.

두 대규모 데이터셋인 **Exome Aggregation Consortium(ExAC)**과 **Genome Aggregation Database(gnomAD)**는 이러한 불내성을 정량화하기 위해 **pLI**와 **LOEUF** 점수 체계를 개발했습니다. 각각을 차례로 살펴보겠습니다.

### ExAC 연구와 pLI

연구진은 성인 60,706명의 전장 엑솜 시퀀싱 데이터를 분석하여 loss-of-function 불내성 패턴을 규명했습니다([Lek et al. 2016, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). 결정적으로 이들은 심각한 발달 장애가 없는 성인으로 사실상 건강한 집단 기준선 역할을 했습니다. Exome은 질환 유발 mutation의 대부분이 자리한 genome의 단백질 암호화 영역을 다룹니다.

#### pLI의 개념

pLI는 **loss-of-function 불내성 확률(probability of loss-of-function intolerance)**의 약자입니다. 유전자가 PTV에 얼마나 민감한지를 0에서 1 사이의 점수로 나타냅니다. pLI ≥ 0.9이면 유전자가 강한 불내성을 보인다는 뜻으로 기대치보다 PTV가 훨씬 적어 반수체 기능 부전 유전자이며 정상 기능에 필수적임을 시사합니다. pLI가 0에 가까우면 LoF 내성 유전자처럼 PTV를 잘 견딘다는 의미입니다.

#### pLI의 계산 방법

계산은 기대치 산출에서 출발합니다. 통계학자들은 유전자의 길이와 배경 mutation rate를 바탕으로 60,706명 규모의 집단에서 해당 유전자에 대략 몇 개의 PTV가 축적되어야 하는지 예측합니다. 이 기대치는 큰 유전자일수록 자연히 더 많은 mutation을 얻게 된다는 사실을 보정합니다.

그런 다음 이를 ExAC 데이터에서 실제로 *관찰된* PTV 수와 비교합니다. 관찰된 수가 0에 가까울 정도로 기대치보다 극적으로 적다면 적합도를 떨어뜨리는 PTV를 정화 선택이 제거해 왔다는 강력한 근거가 됩니다. 이 연구는 loss of function에 강한 불내성을 보이는 pLI ≥ 0.9 유전자 3,230개를 확인했습니다. 이러한 유전자들은 스플라이소솜, 리보솜, 프로테아솜 같은 핵심 세포 기계에 관여하는 경향이 있습니다.

예를 들어 뇌 발달에 필수적인 나트륨 채널 유전자 *SCN2A*의 pLI는 최고점인 1.0입니다. ExAC의 60,706명 가운데 이 유전자에서는 약 60개의 PTV가 기대되지만 실제로는 단 2개만 관찰되었습니다. 730,947명의 exome을 담은 후속 gnomAD v4.1 공개 자료에서도 **예측 loss-of-function(predicted loss-of-function, pLoF)** variant에 대해 동일한 양상이 나타납니다. 165.8개가 기대되지만 실제로는 18개만 관찰되었습니다(**그림11-1**). gnomAD v4.1에서 관측 대 기대 비율 o/e = 0.11로 나타나는 이 극적인 고갈은 뇌전증(epilepsy)과 신경발달장애를 일으키는 해로운 PTV를 강력한 정화 선택이 제거하고 있음을 반영합니다.

![gnomAD v4.1에서 SCN2A의 기대 및 관찰 variant 수를 보여 주는 제약 지표 표](../assets/figures/gnomad-SCN2A.png)

**그림 11-1. gnomAD v4.1에서의 *SCN2A* mutation 제약 지표.** 표는 기능적 범주별로 기대 variant 수와 관찰 variant 수를 비교합니다. 예측 loss-of-function(pLoF) variant의 경우 *SCN2A*에서는 165.8개가 기대되지만 18개만 관찰되어 관측 대 기대(o/e) 비율이 0.11이고 pLI 점수가 1.0입니다. 이 극단적인 제약은 *SCN2A*의 PTV가 질환을 일으키므로 강한 음의 선택을 받는다는 사실을 보여 줍니다. Missense Z-score 8.73 역시 missense variant가 크게 고갈되었음을 나타내며 기능 교란 전반에 대한 이 유전자의 불내성을 반영합니다. Source: gnomAD Browser, [*SCN2A* constraint metrics](https://gnomad.broadinstitute.org/gene/ENSG00000136531?dataset=gnomad_r4). License: Used with attribution.

ExAC 전체 유전자 집합을 보면 missense 및 PTV 제약 점수가 알려진 중증 반수체 기능 부전 유전자를 열성 질환 유전자 및 후각 수용체 유전자와 뚜렷하게 구분하며 광범위한 조직 발현 및 조절 변이와도 상관관계를 보입니다(**그림11-2**).

![ExAC에서의 유전자 수준 missense 및 PTV 제약 분포와 생물학적 상관 특성](../assets/figures/Lek2016-Nature-Figure3.png)

**그림 11-2. ExAC에서의 missense variant 및 PTV에 대한 유전자 수준 불내성.** (a) 제약 Z-score 분포입니다. Synonymous variant는 0을 중심으로 모이는 반면 missense variant와 PTV는 기대치보다 적게 관찰되어 오른쪽으로 이동합니다. (b) 유전자군별 높은 pLI(≥0.9) 비율입니다. 알려진 반수체 기능 부전 유전자, 특히 중증 질환을 일으키는 유전자에서 비율이 가장 높고 열성 질환 유전자와 후각 수용체 유전자에서는 매우 낮습니다. (c–e) 강한 제약을 받는 유전자일수록 더 많은 조직에서 발현되고 알려진 발현 양적 형질 유전자좌(eQTL)를 보유할 가능성이 낮으며 GWAS 신호 부근에 위치할 가능성이 높습니다. (f) 제약 점수 구간별로 분해한 변이성 보정 싱글톤 비율(MAPS)입니다. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). License: CC BY 4.0.

#### 발달 지연이 없는 성인을 대상으로 한 이유

이는 매우 영리한 연구 설계입니다. 반수체 기능 부전 유전자는 손상될 때 흔히 발달 장애를 일으킵니다. 이러한 질환 진단을 받지 *않은* 성인을 연구함으로써 환자가 생존하지 못했거나 번식하지 못해 해로운 PTV가 드물게 남아 있는 집단을 관찰할 수 있습니다. 이는 도서관에 멀쩡하게 남아 있는 책을 점검해 어느 책이 필수 도서인지 알아내는 일과 같습니다. 훼손된 필수 도서는 이미 대출 목록에서 빠졌기 때문에 찾아볼 수 없습니다. ExAC 참가자 60,706명 전체에서 protein-truncating 및 frameshift variant는 synonymous variant에 비해 급격히 고갈되어 있고 싱글톤(singleton) 쪽으로 치우쳐 있습니다(**그림11-3**).

![ExAC의 집단 다양성, allele 빈도 스펙트럼, 암호화 variant의 기능별 고갈](../assets/figures/Lek2016-Nature-Figure1.png)

**그림 11-3. ExAC에서 나타난 단백질 암호화 유전 변이의 양상.** (a) ExAC은 이전 exome 데이터셋보다 규모가 크고 다양합니다. (b) Variant 전반을 비교하면 개인들이 계통에 따라 군집을 이룹니다. (c) 대부분의 variant는 극히 드뭅니다. 99%가 빈도 1% 미만이고 54%는 단 한 번만 나타나는 싱글톤 variant입니다. (d) 가능한 모든 암호화 variant 중 실제 관찰된 비율로 정화 선택이 해로운 변화를 제거하기 때문에 missense 및 nonsense variant는 synonymous variant보다 비율이 낮습니다. (e, f) 암호화 엑손의 작은 insertion과 deletion입니다. Frameshift variant는 인프레임(in-frame) 변화보다 더 드물고 싱글톤 비율이 높아 해로운 PTV에 대한 정화 선택을 반영합니다. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). License: CC BY 4.0.

### gnomAD 연구와 LOEUF

2020년 **Genome Aggregation Database(gnomAD)**는 표본 크기를 두 배 이상 늘려 141,456명을 분석함으로써 ExAC의 연구를 확장했습니다([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). 이 데이터셋은 전장 엑솜과 전장 유전체 서열을 모두 포함해 훨씬 포괄적인 coverage를 제공했습니다. ExAC과 마찬가지로 심각한 발달 장애가 없는 성인에 초점을 맞췄습니다.

gnomAD는 pLI를 중요한 측면에서 개선한 정교한 지표인 **LOEUF**를 도입했습니다.

#### LOEUF의 개념

LOEUF는 **loss-of-function 관측 대 기대 상한 비율(loss-of-function observed/expected upper bound fraction)**을 뜻합니다. "불내성인가 아닌가"의 이분법 대신 PTV 민감도를 연속 척도로 순위화하는 점수를 제공합니다. **낮은 LOEUF 점수**(보통 <0.35)는 PTV가 매우 적어 반수체 기능 부전이며 적합도에 필수적일 가능성이 큰 유전자를 가리킵니다. 높은 LOEUF 점수는 유전자가 PTV를 잘 견딘다는 뜻입니다.

#### LOEUF의 계산 방법

계산 논리는 pLI와 비슷하게 유전자 크기와 mutation rate를 토대로 관찰된 PTV와 기대되는 PTV를 비교합니다. 여기에 gnomAD는 **LOFTEE**(Loss-of-Function Transcript Effect Estimator) 도구를 더해 정교함을 높였습니다. 이 도구는 시퀀싱 오류나 실제로는 단백질을 절단하지 않는 대체 전사체의 variant처럼 겉보기만 protein-truncating variant인 위양성 PTV를 걸러냅니다.

데이터셋 전체에서 고신뢰 PTV 443,769개를 선별한 뒤 각 유전자의 관측 대 기대 비율을 계산하고 통계적 불확실성을 반영해 상한을 구했습니다(그래서 "상한 비율"이라 부릅니다). 낮은 LOEUF 점수를 보이는 유전자는 우연만으로 설명할 수 있는 범위를 훨씬 넘어 PTV가 고갈되어 있습니다. 이들은 DNA 복구, 세포 분열, 대사, 발달처럼 사본 하나를 잃으면 심각한 결과를 초래하는 핵심 기능 유전자인 경우가 많습니다.

#### 연속 점수의 장점

pLI는 사실상 예/아니오 판별에 가깝습니다. 유전자가 불내성 기준(pLI ≥ 0.9)을 넘거나 넘지 못하거나 둘 중 하나입니다. 반면 LOEUF는 유전자가 *어느 정도로* 불내성을 보이는지 스펙트럼 위에서 보여 주는 조광 스위치에 가깝습니다. 이러한 세밀함은 pLI가 놓칠 수 있는 중등도 불내성 유전자를 찾아내는 데 도움이 되며 덜 심각한 질환에 관여하는 유전자를 다루거나 임상 진단에서 variant의 우선순위를 정할 때 특히 유용합니다(**그림11-4**).

<iframe src="../assets/animations/observed-expected.html" title="기대 및 관찰 PTV 수에서 LOEUF와 pLI로 이어지는 과정" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![기대 및 관찰 PTV 수에서 LOEUF와 pLI로 이어지는 과정](../assets/animations/observed-expected.png)

</iframe>

이 애니메이션은 gnomAD v4.1의 기대 수와 관찰 수를 사용해 같은 축척으로 그린 세 유전자에서 PTV를 셉니다. *SCN2A*의 값은 **그림11-1**과 같습니다. 엘라스틴을 암호화하는 *ELN*은 연속 점수가 어떤 정보를 더해 주는지 보여 줍니다. *ELN*의 pLI는 *CFTR*과 똑같이 0.00이지만 LOEUF는 0.70으로 기대되는 PTV 중 상당 부분이 결여되어 있음을 드러냅니다. 각 유전자 위 variant 위치는 부분적으로 시뮬레이션했습니다.

![SCN2A, ELN, CFTR에 걸친 pLI 및 LOEUF mutation 제약 지표의 도출과 비교](../assets/figures/ch11_fig04_constraint_pli_loeuf.png)

**그림 11-4. 집단 PTV 수에서 pLI와 LOEUF 제약 점수를 도출하는 과정.** (a) 건강한 성인 코호트(ExAC n = 60,706; LOFTEE 필터링으로 고신뢰 PTV 443,769개를 선별한 gnomAD n = 141,456)의 서열 기반 기대 PTV 수와 관찰 PTV 수를 관측 대 기대(o/e) 비율, pLI(0–1 확률, ≥0.9는 불내성으로 ExAC에서 3,230개 유전자), 연속 LOEUF(o/e의 90% 상한, 강한 제약 유전자는 보통 <0.35)로 연결하는 흐름입니다. (b) 이 장에 나온 gnomAD v4.1의 정확한 지표입니다. 상단은 *SCN2A*의 양측 90% 신뢰구간을 synonymous(753/809.1, o/e 0.93 [0.88–0.99], 회색), missense(1,179/2,333.3, o/e 0.51 [0.48–0.53], Z = 8.73, 남색), pLoF variant(18/165.8, o/e 0.11 [0.07–0.16], 산호색)에 걸쳐 보여 줍니다. 하단은 유전자별 pLoF 비교로 각 정확한 o/e 값(원)을 오른쪽 LOEUF 상한(마름모)에 연결해 *SCN2A*(LOEUF 0.16, pLI 1.00), *ELN*(60/106.8, o/e 0.56, LOEUF 0.70, pLI 0.00), *CFTR*(116/117.5, o/e 0.99, LOEUF 1.15, pLI 0.00)을 비교합니다. 점선은 일반적인 LOEUF <0.35 기준선(pLoF 구간만 표시)과 중립선 o/e = 1.0을 나타냅니다.

인간 반수체 기능 부전 질환 유전자, 구조적 deletion, 생쥐 이형접합 녹아웃(knockout) 치사성, 세포 필수성 스크리닝 등 독립적인 생물학적 근거도 LOEUF 십분위수와 긴밀하게 일치합니다(**그림11-5**).

![LOEUF 십분위수와 반수체 기능 부전, deletion 고갈, 생쥐 치사성, 세포 필수성의 상관관계](../assets/figures/Karczewski2020-Nature-Figure3.png)

**그림 11-5. 질환, deletion, 생쥐 녹아웃, 세포 필수성 전반에 걸친 LOEUF 십분위수의 생물학적 검증.** (a) LOEUF 십분위수별 알려진 반수체 기능 부전 유전자, 상염색체 열성 유전자, 후각 수용체 유전자의 분포입니다. (b) LOEUF 십분위수별 희귀 구조적 deletion의 관측 대 기대 비율입니다. (c) LOEUF 십분위수별 생쥐 이형접합 치사 녹아웃 유전자 비율로 가장 낮은 십분위수에 강하게 집중(enrichment)되어 있습니다. (d) 낮은 LOEUF 십분위수에서의 세포 필수 유전자 과대표현(enrichment)과 높은 LOEUF 십분위수에서의 세포 비필수 유전자 과대표현으로 LOEUF가 생물학적 중요성과 진화적 적합도를 반영함을 확인해 줍니다. Source: Karczewski, K. J. et al. (2020). The mutational constraint spectrum quantified from variation in 141,456 humans. *Nature* ([DOI](https://doi.org/10.1038/s41586-020-2308-7)). License: CC BY 4.0.

---

## 바이오뱅크 규모와 프로테옴 전체로 확장된 제약 분석

ExAC(60,706개 exome)과 gnomAD v2(141,456명)는 집단 내 variant 고갈을 반수체 기능 부전의 정량적 렌즈로 확립했지만 두 코호트 모두 풀리지 않은 두 가지 공백을 남겼습니다. 짧은 유전자는 기대 PTV 부위가 너무 적어 신뢰구간을 좁히기 어려웠고 missense gain-of-function이나 우성 음성 variant로 발생하는 우성 질환은 PTV 전용 지표에서 자주 벗어났습니다. 최근의 바이오뱅크 규모 시퀀싱과 프로테옴 전체를 아우르는 기계학습은 이 두 공백을 메우기 시작했습니다.

### gnomAD v4, LOFTEE-2, LOEUF-MIS

**gnomAD v4**는 GRCh38 기준으로 **혈연관계가 없는 730,947개의 exome**을 공동 판정하여 참조 exome 규모를 gnomAD v2 대비 다섯 배 이상 키웠으며 다섯 주요 계통 집단에 걸쳐 allele의 빈도 0.01% 이상인 암호화 variant의 거의 완전한 목록을 구축했습니다([Guez et al. 2026, medRxiv](https://doi.org/10.64898/2026.03.23.26349081)). 주목할 점은 LOEUF로 제약 유전자를 판별하는 statistical power가 아직 한계에 이르지 않았다는 사실입니다. Statistical power는 코호트 규모가 커질수록 계속 높아지고 있으며 시퀀싱 대상이 1,000만 명(10 million)에 이를 때까지 지속적으로 향상될 것으로 예측됩니다. 이 정도 규모에서는 양성 주석 오류를 걸러내는 작업이 더욱 중요해지므로 중립 확률 추정치(`p_neutral`)로 예측 loss-of-function 필터링을 보정하는 **LOFTEE-2**가 개발되었습니다.

PTV 전용 점수의 사각지대를 극복하기 위해 Guez et al.(2026)은 베이지안 발굴 점수(OMELET 및 DisPo)와 함께 각 유전자의 pLoF variant와 가장 유해한 상위 1% missense variant를 통합한 복합 제약 지표 **LOEUF-MIS**를 제시했습니다. 절단 변화와 가장 손상이 큰 아미노산 치환을 함께 묶음으로써 LOEUF-MIS는 가능한 종결 코돈 수가 적은 짧은 유전자의 제약 추정치를 정교화하고 단순 반수체 기능 부전이 아니라 gain-of-function이나 우성 음성 기전으로 작용하는 우성 질환 유전자까지 포착합니다.

### popEVE를 이용한 프로테옴 전체의 missense 제약

제약 지표는 유전자 전체가 얼마나 불내성을 보이는지 알려 주지만 임상유전학자는 여전히 환자에게서 발견된 특정 missense 치환이 양성인지 병원성인지 판단하고 전혀 다른 유전자에 놓인 후보 missense variant들을 서로 비교해야 합니다. 기존의 missense 예측 도구 대부분은 단일 단백질의 진화적 정렬을 기준으로 아미노산 변화를 점수화했기 때문에 서로 다른 유전자 간 점수 보정이 미흡했습니다. **popEVE**는 심층 진화 적합도 모델(EVE와 ESM-1v)과 인간 집단 변이를 가우시안 과정(Gaussian process) 안에서 결합해 이 한계를 해결하며 인간 프로테옴 전체에서 직접 비교 가능한 단일 척도로 missense 심각도를 나타냅니다([Orenbuch et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02400-1)). 임상 코호트 전반에서 popEVE는 중증 소아기 발병 질환과 성인기 발병 질환을 뚜렷하게 구분하고(p < 0.001) 123개의 신규 발달 장애 후보 유전자를 제시했으며 부모 DNA 없이 proband(발단자) 단독 전장 엑솜 시퀀싱만으로 중증 variant 환자 513명 중 98%에서 원인 *de novo* missense variant를 1순위로 꼽았습니다.

이처럼 용량 민감도는 genome 전반에서 크게 다릅니다. 전사인자, 염색질 조절 인자, 이온 채널, 구조 단백질을 암호화하는 경우가 많은 반수체 기능 부전 유전자는 온전한 두 사본을 모두 필요로 하므로 정화 선택이 건강한 성인 코호트에서 이들의 PTV를 제거하며 pLI, LOEUF, LOEUF-MIS, 그리고 popEVE 같은 프로테옴 전역 모델이 포착하는 깊은 고갈 신호를 남깁니다. 반면 반수체 기능 충족 및 LoF 내성 유전자는 건강한 성인 모두가 지닌 약 100개의 PTV를 우성 질환 없이 흡수합니다. 심지어 혈중 콜레스테롤을 낮추어 PCSK9 억제제 치료제 개발을 이끈 *PCSK9* PTV의 사례처럼 자연 녹아웃이 적극적으로 이로운 경우도 있습니다. 그러나 손상된 사본 하나를 견딘다고 해서 두 사본 모두를 안전하게 잃을 수 있는 것은 아닙니다. 12장에서는 열성 인간 질환에서 양쪽 allele이 모두 손상될 때 어떤 일이 일어나는지 살펴봅니다.
