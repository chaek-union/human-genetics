# 11장. Haploinsufficiency

근본적인 질문 하나에서 시작해 보겠습니다. 우리는 어머니에게서 하나, 아버지에게서 하나씩 모든 상염색체 유전자의 카피를 두 개 가지고 있는데 왜 두 카피가 모두 필요할까요? 많은 유전자에서는 굳이 둘 다 필요하지 않습니다. 정상 작동하는 카피 하나만으로도 세포 기능을 원활히 유지할 만큼 충분한 단백질을 만들어 냅니다. 그러나 어떤 유전자들은 훨씬 까다롭습니다. 이런 유전자를 **haploinsufficient** 유전자라고 하며 정상 기능을 유지하려면 두 카피 모두 단백질을 계속 생산해야 합니다. **Protein-truncating variant**(PTV)로 카피 하나가 망가지면 단백질이 충분히 만들어지지 않아 발달 장애(developmental disorder)나 암 같은 문제가 발생합니다.

물론 모든 유전자가 이처럼 민감한 것은 아닙니다. 일부 유전자는 카피 하나는 물론 둘 다 잃어도 뚜렷한 해가 나타나지 않습니다. 이러한 **LoF 내성**(loss-of-function tolerant) 유전자는 우리 genome의 예비 시스템처럼 작동합니다. 과학자들은 어떤 유전자가 어느 범주에 속하는지 어떻게 알아낼까요? 대규모 집단에서 실제로 관찰되는 PTV 수를 중립적 mutation 모델에 따른 기대값과 비교하는 **pLI**(probability of loss-of-function intolerance, loss-of-function 불내성 확률)와 **LOEUF**(loss-of-function observed/expected upper bound fraction, loss-of-function 관측값/기대값 비율의 90% 신뢰구간 상한)라는 지표를 사용합니다. 특정 유전자에서 PTV가 기대치보다 훨씬 적게 나타난다면 이는 해당 variant가 생존과 번식 능력인 **적합도**(fitness)를 낮추기 때문에 진화 과정에서 **정화 선택**(purifying selection)이 이를 제거해 왔다는 신호입니다.

이 장에서는 haploinsufficiency(이배체에서 정상 기능 allele이 하나만 남아 유전자 산물 양이 부족한 상태)의 개념, 일부 유전자가 loss of function을 다른 유전자보다 잘 견디는 이유, 그리고 집단 규모 데이터를 이용해 이러한 차이를 측정하는 방법을 설명합니다.

---

## Haploinsufficient 유전자와 haplosufficient 유전자

먼저 정의부터 살펴보겠습니다. **Haploinsufficiency**는 유전자 카피 하나가 대개 PTV로 인해 기능을 잃었을 때 남은 정상 카피 하나만으로는 정상 기능을 유지할 만큼 충분한 유전자 산물을 생산하지 못하는 현상입니다. 그 결과 질환이나 비정상 형질(abnormal trait)이 나타납니다.

설탕 두 컵이 꼭 필요한 케이크 레시피를 떠올려 보십시오. 설탕이 한 컵밖에 없다면 케이크 비슷한 것은 구워질지 몰라도 맛과 식감이 제대로 나오지 않습니다. Haploinsufficient 유전자는 바로 그런 레시피처럼 두 카피가 모두 제 역할을 해야 합니다(**그림11-1a**).

반면 **haplosufficiency**(온전한 유전자 카피 하나만으로도 정상 기능을 유지할 수 있는 특성)는 정상 카피 하나만으로도 정상 작동하는 **haplosufficient** 유전자의 특성을 뜻합니다. 설탕 한 컵만으로도 충분히 맛있게 완성되는 관대한 레시피에 비유할 수 있습니다(**그림11-1b,c**). 한 걸음 더 나아가 한쪽 카피의 loss of function을 견디는 수준을 넘어 두 카피 모두를 완전히 비활성화해도 건강 문제를 일으키지 않는 **loss-of-function**(LoF) 내성 유전자도 있습니다. 이러한 유전자는 genome의 다른 위치에 예비 카피가 있거나 생존과 번식에 결정적이지 않은 경우가 많습니다.

![신경세포와 기도 세포, copy 두 개와 하나가 만드는 채널, 단백질 양에 따른 기능을 나타낸 곡선 두 개](../assets/figures/ch11_fig01_dosage.png)

**그림 11-1. 단백질 절반이 충분한 유전자와 부족한 유전자.** (a, b) 나란한 막대 두 개가 채널 하나입니다. 진한 파란색과 옅은 파란색 채널은 두 copy에서 하나씩 온 것이고 점선은 없어진 채널입니다. 막대는 채널의 양이고 점선은 세포에 필요한 양입니다. *SCN2A*는 copy 하나로는 부족하고(붉은색) *CFTR*은 copy 하나로 충분합니다(초록색). (c) 두 곡선은 정상량(검은 점)에서 만납니다. 단백질이 절반일 때 haplosufficient 유전자(초록색)는 기능을 거의 다 유지하고 haploinsufficient 유전자(붉은색)는 기능을 대부분 잃습니다. 필요한 양과 곡선은 개념을 나타낸 것이며 측정값이 아닙니다.

<iframe src="../assets/animations/gene-dosage.html" title="정상 카피 하나가 신경세포에는 부족하지만 기도 세포에는 충분한 이유" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![정상 카피 하나가 신경세포에는 부족하지만 기도 세포에는 충분한 이유](../assets/animations/gene-dosage.png)

</iframe>

이 애니메이션은 두 유형에 속하는 유전자를 하나씩 비교합니다. *SCN2A*는 신경세포의 나트륨 이온 채널(sodium channel)을, *CFTR*은 기도 내벽 세포의 염화 이온 채널(chloride channel)을 코딩합니다. 두 세포 모두 각 유전자 카피가 채널의 절반씩을 공급하므로 카피 하나에 PTV가 생기면 채널의 절반만 남습니다. 신경세포는 그 이상이 필요하지만 기도 세포는 절반으로도 충분합니다. 이 때문에 *SCN2A*의 손상된 카피 하나는 질환을 일으키는 반면 *CFTR*의 손상된 카피 하나를 지닌 사람은 건강한 보인자(carrier)로 지냅니다. 점선은 실제 측정된 역치(threshold)가 아니라 개념을 나타낸 것입니다.

Haploinsufficient 유전자는 기능적인 유전자 카피 수와 그에 따른 유전자 산물의 양, 즉 **유전자 용량**(gene dosage)에 극도로 민감합니다. 그 양이 절반으로 줄어들면 문제가 생깁니다. 그런데 흥미로운 사실이 있습니다. PTV는 유전자 기능을 파괴하는 심각한 mutation임에도 건강한 사람도 개인당 평균적으로 약 100개의 PTV를 지닐 수 있습니다(**그림11-2**). 185개의 genome을 분석한 연구에 따르면 이러한 PTV의 대부분은 건강에 영향을 주지 않는 LoF 내성 유전자에 위치합니다([MacArthur et al. 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/)). 따라서 PTV가 존재한다는 사실만으로 곧바로 재앙이 닥치는 것은 아니며 어느 유전자가 타격을 입었는지가 결정적입니다.

![붉은 표시 100개가 있는 1번부터 22번까지의 염색체 쌍](../assets/figures/ch11_fig02_hundred_ptvs.png)

**그림 11-2. 건강한 한 사람이 지닌 PTV 약 100개.** 붉은 표시 하나는 두 copy 중 하나에 있는 PTV 하나입니다. 상염색체를 그렸으며 길이는 실제 비율입니다. 이 variant는 대부분 copy 하나를 잃어도 견디는 유전자에 있습니다. 수는 본문에 나온 대략적인 값이고 위치는 임의로 정했습니다.

건강한 성인에서 필터링 기준에 따른 PTV 빈도를 비교해 보면 시퀀싱 오류와 기타 artifact를 걸러낸 high-confidence PTV는 필터링 전 전체 집합보다 훨씬 드뭅니다([MacArthur et al. 2012, Science](https://pmc.ncbi.nlm.nih.gov/articles/PMC3299548/), 그림 1). 이는 겉보기 PTV 중 상당수가 기술적 오류인 데다 실제 PTV도 건강에 큰 영향을 주지 않는 LoF 내성 유전자에 흔히 생기기 때문입니다. 진정으로 중요한 유전자, 즉 haploinsufficient 유전자에서는 건강한 사람에게서 PTV가 거의 발견되지 않습니다.

---

## 자연선택과 정화 선택

Haploinsufficient 유전자에서 PTV가 이토록 드문 이유는 무엇일까요? 해답은 세대를 거듭하며 **적합도**(생존과 번식)를 높이는 형질은 보존하고 해로운 형질은 걸러내는 과정인 **자연선택**(natural selection)에 있습니다.

이를 아주 느리게 진행되는 경주에 비유해 보겠습니다. 질병 저항성 향상처럼 생존과 번식에 유리한 mutation을 지니고 있다면 해당 mutation의 빈도가 세대를 거치며 집단 내에서 증가할 수 있습니다. 반대로 뇌 발달에 필수적인 유전자의 PTV처럼 생존이나 번식 가능성을 떨어뜨리는 mutation을 지니고 있다면 자손을 남기지 못해 그 mutation은 당대에서 사라집니다. 진화는 이런 방식으로 어떤 variant가 집단에 남을지 결정합니다.

**정화 선택**은 그중에서도 해로운 mutation을 제거하는 데 초점을 맞춘 자연선택의 한 형태입니다. 말하자면 genome의 품질 관리 시스템입니다. Haploinsufficient 유전자의 PTV는 질환을 일으키거나 생존을 위협하거나 번식을 저해하므로 해롭습니다. 정화 선택이 이러한 variant를 집단에서 적극적으로 제거하기 때문에 건강한 사람의 대규모 데이터셋에서는 극히 드물게 관찰됩니다(**그림11-3b**).

반면 LoF 내성 유전자의 PTV는 적합도를 해치지 않으므로 더 흔합니다(**그림11-3a**). 냄새를 감지하는 후각 수용체 유전자(olfactory receptor gene)가 좋은 예입니다. 우리 genome에는 이런 유전자가 수백 개나 있어 그중 하나를 잃어도 큰 문제가 없으므로 PTV가 비교적 자주 나타납니다. 선택압(selective pressure)이 없으면 제거도 일어나지 않습니다.

![일곱 세대에 걸친 16명의 격자 두 개. 한 유전자에서는 PTV가 전해지고 다른 유전자에서는 사라짐](../assets/figures/ch11_fig03_selection.png)

**그림 11-3. 선택이 없을 때와 있을 때의 같은 mutation.** 한 줄은 한 세대이고 맨 아래가 가장 최근 세대입니다. 붉은 사람은 PTV를 지니고 별은 새로 생긴 PTV이며 회색 선은 부모와 자녀를 잇고 붉은 선은 PTV가 전해진 길입니다. 두 유전자에 같은 PTV 열두 개가 생깁니다. (a) *CFTR* PTV를 지닌 사람은 보통처럼 자녀를 두며 PTV는 우연에 따라 퍼지거나 사라집니다. (b) *SCN2A* PTV를 지닌 사람은 자녀를 두는 일이 드물어 거의 모든 PTV가 한 세대 만에 사라집니다. 데이터는 모의로 만든 것이며 아래 애니메이션과 같습니다.

<iframe src="../assets/animations/purifying-selection.html" title="동일한 신규 PTV가 CFTR에서는 전달되고 SCN2A에서는 소실되는 과정" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![동일한 신규 PTV가 CFTR에서는 전달되고 SCN2A에서는 소실되는 과정](../assets/animations/purifying-selection.png)

</iframe>

이 애니메이션은 7세대에 걸쳐 세대당 16명의 변화를 추적합니다. 두 유전자에서 동일한 12개의 PTV가 발생하므로 mutation 조건은 양쪽이 똑같습니다. 유일한 차이는 *SCN2A* PTV 보유자가 자손을 남기는 경우가 거의 없다는 점입니다. *CFTR*에서도 다섯 개의 PTV가 사라지지만 이는 각 자녀가 부모의 variant를 절반 확률로 물려받는 과정에서 우연히 일어난 결과입니다. 이 데이터는 시뮬레이션이며 실제 집단보다 규모가 훨씬 작습니다.

끊임없이 새로운 PTV를 만들어 내는 mutation과 해로운 PTV를 제거하는 정화 선택 사이의 이러한 상호작용은 어떤 유전자가 loss-of-function mutation에 "불내성"을 보이고 어떤 유전자가 내성을 보이는지 이해하는 핵심입니다.

---

## pLI와 LOEUF를 이용한 haploinsufficiency 측정

그렇다면 과학자들은 haploinsufficient 유전자를 실제로 어떻게 찾아낼까요? 핵심 전략은 대규모 집단을 살피며 "이 유전자에서 관찰된 PTV 수가 *기대되는* 수에 비해 얼마나 되는가?"라고 묻는 것입니다. 관찰된 PTV 수가 기대치보다 훨씬 적다면 해롭기 때문에 정화 선택이 제거해 왔을 가능성이 큽니다. 그런 유전자가 바로 haploinsufficient 유전자일 가능성이 높습니다.

두 대규모 데이터셋인 **Exome Aggregation Consortium**(ExAC)과 **Genome Aggregation Database**(gnomAD)는 이러한 LoF 불내성(LoF intolerance)을 정량화하기 위해 **pLI**와 **LOEUF** 점수 체계를 개발했습니다. 각각을 차례로 살펴보겠습니다.

### ExAC 연구와 pLI

연구진은 성인 60,706명의 전장 엑솜 시퀀싱(whole-exome sequencing) 데이터를 분석하여 loss-of-function 불내성 패턴을 규명했습니다([Lek et al. 2016, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). 결정적으로 이들은 중증 소아기 발달 장애가 없는 성인으로 사실상 건강한 집단의 기준 데이터 역할을 했습니다. Exome은 질환 유발 mutation의 대부분이 자리한 genome의 단백질 코딩 영역(protein-coding region)을 다룹니다.

#### pLI의 개념

pLI는 **loss-of-function 불내성 확률**(probability of loss-of-function intolerance)의 약자입니다. 유전자가 PTV에 얼마나 민감한지를 0에서 1 사이의 점수로 나타냅니다. pLI ≥ 0.9이면 유전자가 강한 불내성을 보인다는 뜻으로 기대치보다 PTV가 훨씬 적어 haploinsufficient 유전자이며 정상 기능에 필수적임을 시사합니다. pLI가 0에 가까우면 강한 LoF 불내성에 대한 통계적 근거가 부족하여 LoF 내성 유전자처럼 PTV를 잘 견딜 가능성이 크다는 의미입니다.

#### pLI의 계산 방법

계산은 기대치 산출에서 출발합니다. 통계학자들은 유전자의 길이와 기본 mutation rate(background mutation rate)를 바탕으로 60,706명 규모의 집단에서 해당 유전자에 대략 몇 개의 PTV가 축적되어야 하는지 예측합니다. 이 기대값은 유전자 서열이 길수록 mutation이 발생할 수 있는 위치가 많아 기대 mutation 수도 증가한다는 점을 반영합니다.

그런 다음 이를 ExAC 데이터에서 실제로 *관찰된* PTV 수와 비교합니다. 관찰된 수가 0에 가까울 정도로 기대치보다 극적으로 적다면 적합도를 떨어뜨리는 PTV를 정화 선택이 제거해 왔다는 강력한 근거가 됩니다. 이 연구는 loss of function에 강한 불내성을 보이는 pLI ≥ 0.9 유전자 3,230개를 확인했습니다. 이러한 유전자들은 스플라이소솜(spliceosome), 리보솜(ribosome), 프로테아솜(proteasome) 같은 세포의 핵심 분자 기구에 관여하는 경향이 있습니다.

예를 들어 뇌 발달에 필수적인 나트륨 채널 유전자 *SCN2A*의 pLI는 최고점인 1.0입니다. ExAC의 60,706명 가운데 이 유전자에서는 약 60개의 PTV가 기대되지만 실제로는 단 2개만 관찰되었습니다. 730,947명의 exome을 담은 후속 gnomAD v4.1 공개 자료에서도 **predicted loss-of-function**(pLoF) variant에 대해 동일한 양상이 나타납니다. 165.8개가 기대되지만 실제로는 18개만 관찰되었습니다(**그림11-4**). gnomAD v4.1에서 관측값/기대값 비율(observed/expected ratio, o/e) = 0.11로 나타나는 이 기대치 대비 현저한 감소(depletion)는 뇌전증(epilepsy)과 신경발달장애(neurodevelopmental disorder)를 일으키는 해로운 PTV를 강력한 정화 선택이 제거하고 있음을 반영합니다.

![gnomAD v4.1에서 SCN2A의 기대 및 관찰 variant 수를 보여 주는 constraint 지표 표](../assets/figures/gnomad-SCN2A.png)

**그림 11-4. gnomAD v4.1에서의 *SCN2A* mutational constraint 지표.** 표는 기능적 범주별로 기대 variant 수와 관찰 variant 수를 비교합니다. Predicted loss-of-function(pLoF) variant의 경우 *SCN2A*에서는 165.8개가 기대되지만 18개만 관찰되어 관측값/기대값 비율(o/e)이 0.11이고 pLI 점수가 1.0입니다. 이 극단적인 constraint는 *SCN2A*의 PTV가 질환을 일으키므로 강한 정화 선택을 받는다는 사실을 보여 줍니다. Missense Z-score 8.73 역시 missense variant가 기대치보다 현저히 적게 관찰됨을 나타내며 기능 교란 전반에 대한 이 유전자의 불내성을 반영합니다. Source: gnomAD Browser, [*SCN2A* constraint metrics](https://gnomad.broadinstitute.org/gene/ENSG00000136531?dataset=gnomad_r4). License: Used with attribution.

ExAC 전체 유전자 집합을 보면 missense 및 PTV mutational constraint(특정 유형의 variant가 중립적 기대치보다 적게 관찰되는 정도) 점수가 haploinsufficiency로 인해 중증 질환을 일으키는 것으로 알려진 유전자를 열성 질환(recessive disease) 관련 유전자 및 후각 수용체 유전자와 뚜렷하게 구분하며 다양한 조직에서의 발현 및 유전자 발현 조절 관련 variant와도 상관관계를 보입니다(**그림11-5**).

![ExAC에서의 유전자 수준 missense 및 PTV constraint 분포와 상관관계를 보이는 생물학적 특성](../assets/figures/Lek2016-Nature-Figure3.png)

**그림 11-5. ExAC에서의 missense variant 및 PTV에 대한 유전자 수준 불내성.** (a) Constraint Z-score 분포입니다. Synonymous variant는 0을 중심으로 모이는 반면 missense variant와 PTV는 기대치보다 적게 관찰되어 오른쪽으로 이동합니다. (b) 유전자군별 높은 pLI(≥0.9) 비율입니다. 알려진 haploinsufficient 유전자, 특히 중증 질환을 일으키는 유전자에서 비율이 가장 높고 열성 질환 관련 유전자와 후각 수용체 유전자에서는 매우 낮습니다. (c–e) Constraint가 강한 유전자일수록 더 많은 조직에서 발현되고 알려진 eQTL(expression quantitative trait locus, 유전자 발현량과 연관된 locus)이 해당 영역에 존재할 가능성이 낮으며 전장 유전체 연관 분석(genome-wide association study, GWAS) 신호 부근에 위치할 가능성이 높습니다. (f) Constraint 점수 구간별로 나누어 나타낸 mutation 발생 가능성을 보정한 singleton(데이터셋에서 allele count가 1인 variant) 비율(mutability-adjusted proportion of singletons, MAPS)입니다. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). License: CC BY 4.0.

#### 발달 지연이 없는 성인을 대상으로 한 이유

이는 매우 영리한 연구 설계입니다. Haploinsufficient 유전자는 손상될 때 흔히 발달 장애를 일으킵니다. 이러한 질환 진단을 받지 *않은* 성인을 연구함으로써 환자가 생존하지 못했거나 번식하지 못해 해로운 PTV가 드물게 남아 있는 집단을 관찰할 수 있습니다. 이는 도서관에 멀쩡하게 남아 있는 책을 점검해 어느 책이 필수 도서인지 알아내는 일과 같습니다. 훼손된 필수 도서는 이미 열람이나 대출 대상에서 제외되었기 때문에 찾아볼 수 없습니다. ExAC 참가자 60,706명 전체에서 protein-truncating 및 frameshift variant는 synonymous variant에 비해 기대치보다 현저히 적게 관찰되며(depletion) singleton 쪽으로 치우쳐 있습니다(**그림11-6**).

![ExAC의 집단 다양성, allele 빈도 스펙트럼, coding variant의 기능적 범주별 depletion](../assets/figures/Lek2016-Nature-Figure1.png)

**그림 11-6. ExAC에서 나타난 단백질 코딩 유전 변이의 양상.** (a) ExAC 데이터셋은 이전 exome 데이터셋보다 규모가 크고 다양합니다. (b) Variant 전반을 비교하면 개인들이 유전적 계통(genetic ancestry, 집단의 유전적 배경)에 따라 군집을 이룹니다. (c) 대부분의 variant는 극히 드뭅니다. 99%가 빈도 1% 미만이고 54%는 단 한 번만 나타나는 singleton variant입니다. (d) 가능한 모든 coding variant 중 실제 관찰된 비율로 정화 선택이 해로운 변화를 제거하기 때문에 missense 및 nonsense variant는 synonymous variant보다 비율이 낮습니다. (e, f) 단백질 코딩 엑손의 작은 insertion과 deletion입니다. Frameshift variant는 in-frame 변화보다 더 드물고 singleton 비율이 높아 해로운 PTV에 대한 정화 선택을 반영합니다. Source: Lek, M. et al. (2016). Analysis of protein-coding genetic variation in 60,706 humans. *Nature* ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5018207/)). License: CC BY 4.0.

### gnomAD 연구와 LOEUF

2020년 **Genome Aggregation Database**(gnomAD)는 표본 크기를 두 배 이상 늘려 141,456명을 분석함으로써 ExAC의 연구를 확장했습니다([Karczewski et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2308-7)). 이 데이터셋은 전장 엑솜과 전장 유전체 서열(whole-genome sequence)을 모두 포함해 훨씬 포괄적인 coverage를 제공했습니다. ExAC과 마찬가지로 중증 발달 장애가 없는 성인에 초점을 맞췄습니다.

gnomAD는 pLI를 중요한 측면에서 개선한 정교한 지표인 **LOEUF**를 도입했습니다.

#### LOEUF의 개념

LOEUF는 **loss-of-function observed/expected upper bound fraction**(loss-of-function 관측값/기대값 비율의 90% 신뢰구간 상한)을 뜻합니다. "불내성인가 아닌가"의 이분법 대신 PTV 민감도를 연속 척도로 순위화하는 점수를 제공합니다. **낮은 LOEUF 점수**(보통 <0.35)는 PTV가 매우 적어 haploinsufficiency를 보이며 적합도에 필수적일 가능성이 큰 유전자를 가리킵니다. 높은 LOEUF 점수는 강한 LoF constraint에 대한 통계적 근거가 상대적으로 적어 유전자가 PTV를 잘 견딜 가능성이 크다는 뜻입니다.

#### LOEUF의 계산 방법

계산 논리는 pLI와 비슷하게 유전자 크기와 mutation rate를 토대로 관찰된 PTV와 기대되는 PTV를 비교합니다. 여기에 gnomAD는 **LOFTEE**(Loss-of-Function Transcript Effect Estimator) 도구를 더해 정교함을 높였습니다. 이 도구는 시퀀싱 오류나 alternative transcript(대체 전사산물)에 존재하지만 실제로는 단백질의 조기 종결을 일으키지 않는 variant처럼 PTV로 잘못 분류된 위양성(false-positive) variant를 걸러냅니다.

데이터셋 전체에서 high-confidence PTV 443,769개를 선별한 뒤 각 유전자의 관측값/기대값 비율을 계산하고 통계적 불확실성을 반영해 신뢰구간 상한을 구했습니다(그래서 "upper bound fraction"이라 부릅니다). 낮은 LOEUF 점수를 보이는 유전자는 우연만으로 설명할 수 있는 범위를 훨씬 넘어 PTV가 기대치보다 적게 관찰됩니다. 이들은 DNA 복구, 세포 분열, 대사, 발달처럼 카피 하나를 잃으면 심각한 결과를 초래하는 핵심 기능 유전자인 경우가 많습니다.

#### 연속 점수의 장점

pLI 자체는 0에서 1 사이의 확률값이지만 실제 분석에서는 흔히 불내성 분류 기준인 0.9 이상인지 아닌지(pLI ≥ 0.9)에 따라 예/아니오로 구분합니다. 반면 LOEUF는 유전자가 *어느 정도로* 불내성을 보이는지 스펙트럼 위에서 보여 주는 조광 스위치에 가깝습니다. 이러한 세밀함은 pLI가 놓칠 수 있는 중간 수준의 LoF 불내성(moderate intolerance)을 보이는 유전자를 찾아내는 데 도움이 되며 덜 심각한 질환에 관여하는 유전자를 다루거나 임상 진단에서 variant의 우선순위를 정할 때 특히 유용합니다(**그림11-7**).

![실제 비율로 그린 세 유전자와 위쪽의 기대 PTV, 아래쪽의 관찰 PTV, 구간을 함께 그린 두 값의 비율, pLI 스위치](../assets/figures/ch11_fig07_scores.png)

**그림 11-7. PTV 수에서 pLI와 LOEUF까지.** (a) 작은 네모 하나는 PTV 하나입니다. 유전자 위쪽은 기대되는 PTV(회색)이고 아래쪽은 관찰된 PTV(색)입니다. 위치는 부분적으로 시뮬레이션했습니다. (b) 동그라미는 관찰된 수를 기대되는 수로 나눈 값이고 선은 90% 신뢰구간입니다. 구간의 위쪽 끝(마름모)이 LOEUF이며 *SCN2A*는 0.16, *ELN*은 0.70, *CFTR*은 1.15입니다. 음영은 0.35보다 낮은 영역입니다. 점선은 PTV가 하나도 모자라지 않은 자리입니다. (c) pLI는 0.9에서 켜지는 스위치와 같아서 *ELN*과 *CFTR*이 똑같아 보입니다. 자료: gnomAD v4.1.

<iframe src="../assets/animations/observed-expected.html" title="기대 및 관찰 PTV 수에서 LOEUF와 pLI로 이어지는 과정" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![기대 및 관찰 PTV 수에서 LOEUF와 pLI로 이어지는 과정](../assets/animations/observed-expected.png)

</iframe>

이 애니메이션은 gnomAD v4.1의 기대 수와 관찰 수를 사용해 같은 축척으로 그린 세 유전자에서 PTV를 셉니다. *SCN2A*의 값은 **그림11-4**와 같습니다. 엘라스틴(elastin)을 코딩하는 *ELN*은 연속 점수가 어떤 정보를 더해 주는지 보여 줍니다. *ELN*의 pLI는 *CFTR*과 똑같이 0.00이지만 LOEUF는 0.70으로 기대되는 PTV 중 상당 부분이 결여되어 있음을 드러냅니다. 각 유전자 위 variant 위치는 부분적으로 시뮬레이션했습니다.

인간 haploinsufficient 질환 유전자, 구조적 deletion(structural deletion), 생쥐에서 이형접합(heterozygous) knockout이 치사(lethality)로 이어지는 유전자, 세포 생존과 증식에 대한 필수성(cellular essentiality) 스크리닝 등 독립적인 생물학적 근거도 LOEUF decile(십분위 그룹)과 긴밀하게 일치합니다(**그림11-8**).

![LOEUF decile과 haploinsufficiency, deletion depletion, 생쥐 치사성, 세포 필수성의 상관관계](../assets/figures/Karczewski2020-Nature-Figure3.png)

**그림 11-8. 질환, deletion, 생쥐 knockout, 세포 필수성 전반에 걸친 LOEUF decile의 생물학적 검증.** (a) LOEUF decile별 알려진 haploinsufficient 유전자, 상염색체 열성(autosomal recessive) 질환 관련 유전자, 후각 수용체 유전자의 분포입니다. (b) LOEUF decile별 희귀 구조적 deletion의 관측값/기대값 비율입니다. (c) LOEUF decile별로 생쥐에서 이형접합 knockout이 치사로 이어지는 유전자의 비율을 나타내며 LOEUF가 가장 낮은 그룹들에서 강한 enrichment를 보입니다. (d) 낮은 LOEUF decile에서는 세포 필수 유전자의 enrichment가, 높은 LOEUF decile에서는 세포 비필수 유전자의 enrichment가 나타나 LOEUF가 생물학적 중요성과 진화적 적합도를 반영함을 확인해 줍니다. Source: Karczewski, K. J. et al. (2020). The mutational constraint spectrum quantified from variation in 141,456 humans. *Nature* ([DOI](https://doi.org/10.1038/s41586-020-2308-7)). License: CC BY 4.0.

---

## 바이오뱅크 규모와 proteome 전체로 확장된 constraint 분석

ExAC(60,706개 exome)과 gnomAD v2(141,456명)는 집단에서 관찰되는 variant depletion을 haploinsufficiency의 정량적 렌즈로 확립했지만 두 코호트 모두 풀리지 않은 두 가지 공백을 남겼습니다. 짧은 유전자는 PTV가 발생할 수 있는 위치가 상대적으로 적어 기대 PTV 수가 작으므로 좁은 신뢰구간을 얻기 어려웠고(**그림11-9b**) missense gain-of-function이나 dominant-negative(변이 유전자 산물이 정상 유전자 산물의 기능까지 방해하는 기전) variant로 발생하는 우성 질환은 PTV 전용 지표에서 자주 벗어났습니다. 최근의 바이오뱅크 규모 시퀀싱과 proteome 전체를 아우르는 기계학습(machine learning)은 이 두 공백을 메우기 시작했습니다.

### gnomAD v4, LOFTEE-2, LOEUF-MIS

**gnomAD v4**는 GRCh38 기준으로 **혈연관계가 없는 730,947명의 exome** 데이터를 joint variant calling(여러 샘플을 함께 분석하여 variant와 genotype을 결정하는 과정)하여 참조 집단의 exome 데이터 규모를 gnomAD v2 대비 다섯 배 이상 키웠으며(**그림11-9a**) 다섯 주요 genetic ancestry 집단에 걸쳐 allele 빈도 0.01% 이상인 단백질 코딩 영역의 variant에 대한 거의 완전한 목록을 구축했습니다([Guez et al. 2026, medRxiv](https://doi.org/10.64898/2026.03.23.26349081)). 주목할 점은 LOEUF로 constraint가 강한 유전자를 판별하는 statistical power가 아직 한계에 이르지 않았다는 사실입니다. Statistical power는 코호트 규모가 커질수록 계속 높아지고 있으며 시퀀싱 대상이 1,000만 명(10 million)에 이를 때까지 지속적으로 향상될 것으로 예측됩니다. 이 정도 규모에서는 실제로는 해롭지 않은 variant가 pLoF로 잘못 분류되는 annotation artifact를 걸러내는 작업이 더욱 중요해지므로 중립 확률 추정치(neutral-probability estimate, `p_neutral`)로 predicted loss-of-function 필터링을 보정하는 **LOFTEE-2**가 개발되었습니다.

PTV 전용 점수의 사각지대를 극복하기 위해 Guez et al.(2026)은 베이지안 기반 질환 관련 유전자 발굴 점수(Bayesian discovery scores)인 OMELET 및 DisPo와 함께 각 유전자의 pLoF variant와 가장 유해한 상위 1% missense variant를 통합한 통합 constraint 지표 **LOEUF-MIS**를 제시했습니다. 단백질을 조기에 종결시키는 variant와 단백질 기능에 가장 큰 악영향을 미치는 것으로 예측된 아미노산 치환(amino acid substitution)을 함께 분석함으로써 LOEUF-MIS는 가능한 종결 코돈(stop codon) 수가 적은 짧은 유전자의 constraint 추정치를 정교화하고(**그림11-9c**) 단순 haploinsufficiency가 아니라 gain-of-function이나 dominant-negative 기전으로 작용하는 우성 질환 유전자까지 포착합니다.

![점점 커지는 세 집단, 각 데이터에서 짧은 유전자의 구간, 표시한 위치가 적은 짧은 유전자와 많은 짧은 유전자](../assets/figures/ch11_fig09_larger_cohorts.png)

**그림 11-9. 짧은 유전자를 위한 더 나은 점수.** (a) 사람 모양 하나는 약 10,000명입니다. (b) 가상의 짧은 유전자이며 오른쪽은 기대되는 PTV 수 가운데 관찰된 수입니다. 기대되는 수는 사람 수와 함께 늘어납니다. 동그라미는 두 수의 비율, 선은 계산한 90% 신뢰구간, 마름모는 LOEUF입니다. 음영은 0.35보다 낮은 영역이며 가장 큰 데이터에서만 마름모(붉은색)가 그 안에 들어갑니다. (c) 짧은 유전자에는 PTV가 생길 수 있는 자리(붉은 핀)가 적습니다. LOEUF-MIS는 가장 해로운 missense variant(노란 핀)를 더합니다. 위치는 가상의 값입니다.

### popEVE를 이용한 proteome 전체의 missense constraint

Constraint 지표는 유전자 전체가 얼마나 불내성을 보이는지 알려 주지만 임상유전학자는 여전히 환자에게서 발견된 특정 missense 치환이 benign(비병원성)인지 병원성(pathogenic)인지 판단하고 전혀 다른 유전자에 놓인 후보 missense variant들을 서로 비교해야 합니다. 기존의 missense 예측 도구 대부분은 개별 단백질과 진화적으로 관련된 단백질 서열들의 alignment를 기준으로 아미노산 변화를 점수화했기 때문에 서로 다른 유전자 간 점수 보정이 미흡했습니다. **popEVE**는 심층 진화 적합도 모델(deep evolutionary fitness models, EVE와 ESM-1v)과 인간 집단 변이를 가우시안 과정(Gaussian process) 안에서 결합해 이 한계를 해결하며 missense variant의 기능적 영향 정도를 인간 proteome 전체에서 직접 비교 가능한 단일 척도로 나타냅니다(**그림11-10a,b**, [Orenbuch et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02400-1)). 임상 코호트 전반에서 popEVE는 중증 소아기 발병 질환과 성인기 발병 질환을 뚜렷하게 구분하고(p < 0.001) 123개의 신규 발달 장애 후보 유전자를 제시했으며 부모 DNA 없이 proband(가계에서 최초로 질환 진단을 받은 대상자) 단독 전장 엑솜 시퀀싱만으로 기능적 영향이 큰 variant를 가진 환자 513명 중 98%에서 원인 *de novo* missense variant를 1순위로 꼽았습니다(**그림11-10c**).

![저마다 색 척도가 있는 단백질 세 개, 공통 척도에 놓은 같은 variant 세 개, 환자 513명의 격자](../assets/figures/ch11_fig10_one_scale.png)

**그림 11-10. 모든 단백질의 missense variant를 위한 하나의 척도.** (a) 구슬 사슬은 단백질이고 삼각형은 그 단백질에 있는 missense variant입니다. 단백질마다 척도가 다르므로 세 위치를 서로 비교할 수 없습니다. (b) 공통 척도에서는 단백질 C의 variant가 가장 해롭습니다. 단백질과 위치는 가상의 예입니다. (c) 네모 하나는 환자 513명 중 한 명입니다. 98%의 환자(붉은색)에서 popEVE는 질환의 원인 variant를 1위로 꼽았습니다. (c)의 자료: Orenbuch et al. (2025).

이처럼 유전자 용량 민감도(dosage sensitivity)는 genome 전반에서 크게 다릅니다(**그림11-11a,b**). 전사인자(transcription factor), 염색질 조절 인자(chromatin modifier), 이온 채널(ion channel), 구조 단백질(structural protein)을 코딩하는 경우가 많은 haploinsufficient 유전자는 온전한 두 카피를 모두 필요로 하므로 정화 선택이 중증 발달 장애가 없는 성인 참조 코호트에서 이들의 PTV를 제거하며 pLI, LOEUF, LOEUF-MIS, 그리고 popEVE 같은 proteome 전역 모델이 포착하는 강한 depletion 신호를 남깁니다. 반면 건강한 성인이 개인당 평균 약 100개 지닐 수 있는 PTV 중 상당수는 haplosufficient 유전자나 LoF 내성 유전자에 존재하며 우성 질환을 일으키지 않습니다. 심지어 혈중 콜레스테롤을 낮추어 PCSK9 억제제 치료제 개발을 이끈 *PCSK9* PTV(**그림11-11c**)의 사례처럼 자연적으로 발생한 knockout이 단순히 해롭지 않은 것을 넘어 오히려 유익한 효과를 나타내는 경우도 있습니다. 그러나 손상된 카피 하나를 견딘다고 해서 두 카피 모두를 안전하게 잃을 수 있는 것은 아닙니다. 12장에서는 열성 인간 질환에서 양쪽 allele이 모두 손상될 때 어떤 일이 일어나는지 살펴봅니다.

![일부가 붉은 유전자 격자, 세포의 분자 기구 세 가지, 콜레스테롤 입자가 많은 혈관과 적은 혈관](../assets/figures/ch11_fig11_genes.png)

**그림 11-11. 두 copy가 모두 필요한 유전자와 그렇지 않은 유전자.** (a) 네모 하나는 단백질 코딩 유전자 10개입니다. ExAC 연구에서 3,230개 유전자의 pLI가 0.9 이상이었습니다(붉은색). (b) 이 유전자들 가운데 많은 수가 리보솜, 프로테아솜, 스플라이소솜의 부품을 코딩합니다. (c) 혈관의 단면입니다. *PCSK9* copy 하나에 PTV가 있는 사람은 혈액 속 콜레스테롤(노란색)이 적습니다. 입자 수는 이해를 돕기 위한 예시입니다.

