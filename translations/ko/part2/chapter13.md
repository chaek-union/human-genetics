# 13장. 인간 genome의 구조 변이

지금까지는 주로 single-nucleotide variant(SNV)나 작은 insertion과 deletion(indel)처럼 DNA의 작은 변화를 중심으로 다루었습니다. 그러나 genome은 **structural variant**(SV)라 부르는 훨씬 큰 규모의 재배열도 겪습니다. 이들은 길이가 50뉴클레오타이드 이상인 DNA 덩어리를 포함하며 때로는 수천에서 수백만 염기쌍에 이르기도 합니다.

Genome을 한 권의 책에 비유해 보겠습니다. SNV는 "cat"이 "bat"으로 바뀌는 한 글자 오타와 같습니다. 그렇다면 SV는 무엇일까요? 문단 전체가 잘려 나가거나 복제되거나 거꾸로 뒤집히거나 아예 다른 장으로 옮겨 가는 변화입니다. 이러한 대규모 변화는 유전자 기능, 인간 유전적 다양성, 질환 위험에 극적인 영향을 미칠 수 있습니다.

이 장에서는 인간 genome 14,891개를 분석해 품질 기준을 통과한 14,237개로 gnomAD-SV를 구축한 기념비적인 숏리드 기반 참조 데이터 구축 연구([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8))의 통찰에 최신 롱리드 기반 가계 연구, tandem repeat 연구, 대형 유인원 비교 pangenome 연구를 더해 SV를 소개합니다. SV의 정의와 분류, genome 내 분포, 형성 기전, 그리고 건강과 진화에 미치는 영향을 차례로 살펴봅니다.

---

## Structural variant의 개념

**Structural variant**는 insertion(새 DNA 추가), deletion(DNA 소실), 중복(duplication, DNA 복제), inversion(DNA 방향 반전), translocation(염색체 간 DNA 이동)을 포괄하는 DNA 재배열입니다(**그림13-1**). SNV와의 핵심 차이는 규모입니다. SNV가 글자 하나를 바꾼다면 SV는 수천에서 수백만 글자를 한꺼번에 바꿀 수 있습니다.

![글자가 적힌 구간이 사라지거나 늘거나 뒤집히거나 옮겨 간 줄, 이동성 유전요소의 길이를 나타낸 막대 세 개, 세 사람의 유전자 copy](../assets/figures/ch13_fig01_types.png)

**그림 13-1. Structural variant의 종류.** (a) 글자 하나는 염색체의 한 구간이고 뾰족한 끝은 방향을 나타냅니다. 보라색은 새로 끼어든 DNA입니다. (b) 주요 이동성 유전요소 세 가지의 길이입니다. (c) 세 사람이 두 염색체(선)에 같은 유전자(노란색)를 각각 2개, 3개, 4개 지닙니다. (d) Inversion은 B와 C를 돌려놓습니다. Translocation은 두 염색체의 끝을 맞바꿉니다. (e) 복합 SV에서는 여러 변화가 함께 일어나며 여기서는 deletion과 inversion입니다.

이러한 재배열은 유전자나 유전자를 제어하는 조절 요소(regulatory element)를 심각하게 교란할 수 있습니다. 핵심 엑손에 deletion이 생기면 유전자가 작동을 멈춥니다(**그림13-2a**). 유전자가 중복되면 단백질이 지나치게 많이 만들어질 수 있습니다(**그림13-2b**). 조절 영역(regulatory region)이 뒤집히면 유전자가 엉뚱한 시점이나 조직에서 켜질 수 있습니다(**그림13-2c**). 따라서 정상적인 유전 변이와 질환을 모두 이해하려면 SV를 파악하는 일이 필수적입니다.

![엑손 네 개 중 하나를 잃은 유전자, 두 개로 늘어난 유전자, 다른 유전자 옆으로 옮겨 간 enhancer](../assets/figures/ch13_fig02_effects.png)

**그림 13-2. 유전자를 바꾸는 structural variant.** (a) Deletion이 엑손 하나(점선 틀)를 없애 제대로 일하는 단백질이 만들어지지 않습니다. (b) 중복으로 유전자 copy가 하나 더 생겨 세포가 단백질(초록색)을 더 많이 만듭니다. (c) 점선 틀 안에는 enhancer와 경계가 있고 평소에는 경계가 enhancer를 노란색 유전자와 떼어 놓습니다. 이 부분이 뒤집히면 enhancer가 노란색 유전자 옆에 놓이고 그 유전자가 mRNA를 만듭니다. 셋 모두 단순하게 나타낸 예입니다.

---

## SV의 분류

SV는 특정 DNA 서열이나 영역의 카피 수, 즉 **copy number**를 바꾸는지 여부에 따라 나눌 수 있습니다. 일부 SV는 DNA를 더하거나 빼는 반면 다른 SV는 전체 양을 바꾸지 않고 배열만 바꿉니다.

### Copy number를 변화시키는 SV

Genome 구간에 deletion이나 중복을 일으킬 때 **copy-number variant**(CNV)라 부르는 이 variant들은 보유한 DNA의 양을 변화시킵니다.

**Deletion**(DEL)은 DNA 한 구간을 제거합니다. 유전자 일부에 deletion이 일어나면 해당 유전 정보를 잃어 유전자가 만들 수 있는 단백질 양인 유전자 용량(gene dosage)이 줄어듭니다. 예를 들어 이형접합(heterozygous)인 개인에서 deletion이 유전자 카피 하나를 없애면 기능을 유지하는 유전자 카피가 두 개에서 하나로 줄어듭니다.

**중복**(duplication, DUP)은 DNA 구간의 여분 copy를 만듭니다. 해당 서열을 원래보다 더 많이 지니게 되어 유전자 용량이 증가합니다. 일부 중복은 여분 copy가 원본 바로 옆에 나란히 놓이는 tandem 형태이고 다른 중복은 genome의 다른 위치에 삽입됩니다.

**Insertion**(INS)은 원래 없던 새로운 DNA를 추가합니다. 대개 스스로를 복사해 새 위치로 이동할 수 있는 DNA 조각인 **이동성 유전요소**(mobile element)에서 유래합니다. 주요 세 유형은 다음과 같습니다.
- **Alu 요소**: 약 300 bp 길이의 짧은 서열로 우리 genome에서 가장 풍부한 이동성 유전요소입니다.
- **LINE1(Long Interspersed Nuclear Element 1)**: 약 6,000 bp에 달하는 긴 서열입니다.
- **SVA(SINE-VNTR-Alu)**: 약 2,100 bp 길이로 다른 반복 서열의 특징을 결합한 복합 요소입니다.

이러한 이동성 유전요소는 genome에 특징적인 signature를 남기며 아래 집단 데이터에서도 그 특징을 확인할 수 있습니다.

**Multiallelic copy-number variant**(MCNV)는 집단 내에서 여러 copy-number allele이 관찰되어 사람마다 카피 수가 다양하게 나타나는 영역의 변이입니다. 어떤 사람은 특정 영역을 copy 2개, 친구는 copy 3개, 또 다른 사람은 copy 4개 지닐 수 있습니다. 이들은 집단 전반에 걸쳐 복잡한 gene dosage의 변이 양상을 보입니다.

### Copy number를 유지하는 SV

이 variant들은 DNA 총량을 바꾸지 않고 배열만 바꿉니다.

**Inversion**(INV)은 DNA 구간을 180도 뒤집습니다. 염기는 그대로 있지만 방향이 반대가 됩니다. 문장을 거꾸로 읽는 상황을 떠올려 보십시오. 글자는 모두 그대로지만 의미가 달라집니다.

**Translocation**(CTX)은 서로 다른 염색체 사이에서 DNA 구간을 맞바꿉니다. 전체 DNA를 잃거나 얻는 것이 아니라 위치만 옮겨집니다. **Breakend**를 뜻하는 BND라는 약어도 자주 보게 됩니다. gnomAD-SV에서 BND는 전체 재배열 구조를 온전히 규명하지 못한 단일 절단점(breakpoint)을 표시하며 분석에서는 제외되었습니다.

**복합 SV**(complex SV)는 여러 유형의 재배열이 한꺼번에 일어나는 경우입니다. 예를 들어 copy number 변화가 양옆을 감싼 inversion이나 염색체 또는 염색체 일부가 한 번의 파국적 사건으로 다수의 조각으로 파쇄된 뒤 복잡하게 재조립되는 현상인 **chromothripsis**가 있습니다. 조각이 어떻게 다시 이어지느냐에 따라 copy number가 유지될 수도 있고 바뀔 수도 있습니다(**그림13-3**).

![gnomAD-SV의 structural variant 분류와 코호트 수준의 SV 크기, genetic ancestry, allele 빈도 분포](../assets/figures/Collins2020-Nature-Fig1.png)

**그림 13-3. gnomAD-SV에서의 structural variant 분류와 집단 분포.** (a) Copy number에 미치는 영향에 따라 묶은 structural variant 범주입니다. Copy number를 바꾸는 deletion(DEL), 중복(DUP), multiallelic copy-number variant(MCNV), 그 외 insertion(INS), inversion(INV), translocation(CTX), 복합 SV(CPX), 그리고 재배열 구조가 규명되지 않은 breakend(BND)로 구분합니다. (b, c) 이전 프로젝트와 비교한 코호트 규모(14,237개 genome)와 발견된 433,371개의 SV입니다. (d) 유전적 계통(genetic ancestry, 각 집단의 유전적 배경)을 구분하는 common SV의 principal component analysis(주성분 분석, PCA) 결과입니다. (e) Ancestry별 genome당 중앙값 7,439개 SV입니다. (f) Alu(~300 bp), SVA(~2,100 bp), LINE1(~6,000 bp) 이동성 유전요소 insertion peak가 드러나는 SV 크기 분포입니다. (g, h) 큰 SV일수록 점점 더 드물다는 사실을 보여 주는 allele count 분포와 singleton(분석 대상에서 allele count가 1인 variant) 비율입니다. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

---

## SV의 분포

gnomAD-SV 데이터셋은 인류 전반에서 SV가 어떻게 분포하는지 이해하기 위해 전체 14,891개 가운데 품질 기준을 통과한 다양한 집단의 genome 14,237개를 분석했습니다(**그림13-3b–h**). 이 코호트는 매우 다양해서 참가자의 54%가 비유럽계였으며 주로 아프리카계 또는 아프리카계 미국인(35%), 동아시아계(9%), 라틴계(9%) genetic ancestry로 구성되었습니다(**그림13-4a**). SV 양상은 각 집단의 고유한 진화 역사를 반영해 달라지므로 이러한 다양성이 중요합니다([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)).

### 개인당 SV 개수

이 연구는 분석한 모든 genome에서 서로 다른 SV 433,371개를 확인했습니다. 그렇다면 일반적인 사람 한 명은 몇 개를 가지고 있을까요? 중앙값은 **genome당 7,439개**였습니다. 이는 더 낮은 coverage의 시퀀싱을 사용해 많은 variant를 놓쳤던 이전 1000 Genomes Project의 추정치인 genome당 3,441개보다 훨씬 많은 수치입니다(**그림13-4b**).

이 숫자를 생각해 보십시오. 우리 각자는 genome 안에 7,000개가 넘는 구조적 재배열을 지니고 있습니다. 대부분은 문제를 일으키지 않으며 정상적인 인간 유전 변이의 일부일 뿐입니다. 그러나 작은 일부는 질환에 기여할 수 있습니다.

### SV 크기의 분포

대부분의 SV는 10,000 bp 미만으로 비교적 작지만 크기 분포에는 특징적인 분포 양상이 나타납니다. 크기별 SV 개수를 그려 보면 특정 길이에서 뚜렷한 peak가 나타납니다. 이 peak들은 이동성 유전요소 insertion(mobile element insertion)에 해당합니다.

- Alu insertion에서 비롯된 약 **300 bp** 부근의 peak
- SVA insertion에서 비롯된 약 **2,100 bp** 부근의 peak
- LINE1 insertion에서 비롯된 약 **6,000 bp** 부근의 peak

이 이동성 유전요소들은 인간 genome에 끊임없이 새로운 insertion을 만들어 내며 그 특유의 크기가 데이터에 선명하게 드러납니다.

### Rare variant의 우세

인상적인 발견 하나는 **전체 SV의 49.8%가 singleton**, 즉 14,237명 중 단 한 사람에게서만 관찰되는(allele count가 1인) variant라는 사실입니다(**그림13-4c**). 왜 이토록 많은 SV가 드물까요? 일부는 아직 집단에 퍼질 시간이 없었던 최근 mutation이기 때문이고 일부는 많은 대형 SV가 중요한 유전자를 교란하기 때문입니다. 정상 발달이나 생존에 필요한 유전자를 SV가 망가뜨리면 자손에게 전달될 가능성이 낮아집니다. 자연선택이 이러한 해로운 variant를 드문 상태로 유지하는 것입니다.

![다섯 색으로 칠한 사람 100명, 크기가 다른 네모 묶음 두 개, 절반이 붉은 네모 500개의 격자](../assets/figures/ch13_fig04_per_person.png)

**그림 13-4. 사람들이 지닌 structural variant.** (a) gnomAD-SV 코호트의 genetic ancestry를 사람 100명으로 나타냈습니다. (b) Genome 하나에서 발견된 structural variant의 수입니다. 네모 하나는 variant 20개입니다. 적은 쪽은 더 낮은 coverage로 시퀀싱한 결과입니다. (c) 네모 하나는 전체 structural variant의 0.2%입니다. 한 사람에게서만 발견된 것은 붉은색입니다. 자료: Collins et al. (2020).

데이터에서 이 패턴은 명확합니다. 큰 SV일수록 작은 SV보다 더 드뭅니다. 100 bp를 없애는 deletion은 견딜 만할 수 있지만 여러 유전자에 걸친 100,000 bp deletion은 문제를 일으킬 가능성이 훨씬 크고 집단에 오래 남기 어렵습니다.

### 집단 구조

여러 개인에서 발견되는 common SV 15,395개를 대상으로 **PCA**를 수행하자 사람들이 아프리카계, 유럽계, 동아시아계, 라틴계 등 genetic ancestry에 따라 군집을 이루며 집단 구조(population structure)를 드러냈습니다. 이는 SV 양상이 집단 병목(population bottleneck), 집단 규모의 증가(population expansion), 이주(migration) 같은 각 집단의 고유한 인구학적 역사(demographic history)를 거쳐 형성되어 집단마다 다르다는 사실을 말해 줍니다. 어떤 SV는 한 집단에서는 흔하지만 다른 집단에서는 드물거나 아예 없을 수 있습니다.

---

## SV 형성 기전

이러한 대규모 재배열은 실제로 어떻게 생겨날까요? **비대립 상동 재조합**(non-allelic homologous recombination, NAHR), **비상동 말단 연결**(non-homologous end joining, NHEJ), **이동성 유전요소 삽입**(mobile element insertion, MEI), **복제분기 정체 및 주형 전환**(fork stalling and template switching, FoSTeS), **chromothripsis**라는 다섯 가지 주요 분자 기전이 SV를 생성하며 각 기전은 genome에 특징적인 signature를 남깁니다.

### 비대립 상동 재조합(NAHR)

정자와 난자를 만드는 세포 분열인 감수분열 동안 염색체들은 짝을 이루고 재조합(recombination)이라는 과정을 통해 구간을 교환합니다. 보통은 각 염색체의 대응하는 서열(상동 서열, homologous sequence)이 정확히 정렬되어 알맞은 조각을 맞바꿉니다.

그러나 가끔 문제가 생깁니다. 수천 염기쌍 떨어진 두 Alu 요소처럼 실제로는 같은 위치가 아닌 두 반복 서열이 잘못 짝을 지으면 그 사이에서 재조합이 일어나 한 염색체에는 deletion이, 다른 염색체에는 중복이 생깁니다(**그림13-5a,b**). 이것이 **비대립 상동 재조합**(non-allelic homologous recombination, NAHR)입니다. 서로 재조합해서는 안 될 상동 서열들이 세포 내 분자 기구를 속일 만큼 비슷해서 재조합이 일어나 버리는 것입니다.

NAHR은 genome 곳곳에 흩어진 매우 유사한 대형 서열 블록인 **분절 중복**(segmental duplication) 영역에서 가장 빈번합니다. DNA가 끊어졌다가 다시 이어지는 절단점은 이 상동 영역 안에 놓이며 그 결과 생성되는 SV는 대개 deletion, 중복, inversion입니다. 예를 들어 CEPH 1463 가계 구성원들의 phased 롱리드 assembly(haplotype별로 분리하여 구축한 genome assembly)는 13번과 21번 acrocentric chromosome(동원체가 한쪽 끝에 가까이 위치하여 짧은 p arm을 갖는 염색체)이 공유하는 630 kb 분절 중복 영역에서 비대응 위치 사이의 NAHR 교환(ectopic NAHR exchange)이 일어난 것을 직접 포착했습니다([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035); **그림13-5c**). 그러나 같은 4세대 가계 연구는 genome의 단일 copy 영역(single-copy region)에서 중요한 놀라움을 안겨 주었습니다(**그림13-5d**). **진정염색질(euchromatin)에서 새롭게 발생한 *de novo* structural variant 27개 중 단 하나도(27개 중 0개) 감수분열 교차(crossover)와 일치하지 않은 것입니다**([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2)). NAHR은 분절 중복 내부에서는 여전히 핵심 기전이지만 진정염색질에서 새로 생기는 많은 structural variant는 대신 교차를 수반하지 않는 복구(non-crossover repair), 이동성 유전요소, 또는 복제 기반 기전을 통해 기원합니다.

![반복 하나만큼 어긋나게 짝지어 교차하는 두 염색체, 그 결과로 생긴 두 염색체, 13번과 21번 염색체, 동그라미 27개](../assets/figures/ch13_fig05_nahr.png)

**그림 13-5. 비대립 상동 재조합.** (a) 두 염색체(짙은 파란색과 옅은 파란색)에서 유전자 A가 비슷한 두 반복 서열(노란색) 사이에 있습니다. 한쪽의 반복 2가 다른 쪽의 반복 1과 짝을 이루고 교차합니다. (b) 한쪽 산물에는 유전자 A가 두 개 있고 다른 쪽은 유전자 A를 잃었습니다. (c) 한 가족에서 13번과 21번 염색체 사이에 일어난 교환(가위표)입니다. 공유 구간(붉은색)은 실제보다 크게 그렸고 위치는 모식적입니다. (d) 동그라미 하나는 4세대 가족에서 찾은 *de novo* structural variant 하나입니다. 27개 중 감수분열 교차 위치와 일치한 것은 하나도 없습니다.

이 애니메이션은 어긋난 교차 사건 하나를 따라갑니다. 거의 동일한 두 반복 서열이 유전자 A의 양옆에 놓여 있습니다. 염색체가 미끄러지면서 한 염색체의 반복 2가 다른 염색체의 반복 1과 짝을 이루고 짝지어진 반복 내부에서 교차가 일어납니다. 결국 한 염색체는 유전자 A의 카피를 두 개 갖게 되고 다른 염색체는 하나도 갖지 못합니다.

<iframe src="../assets/animations/misaligned-crossover.html" title="어긋난 교차가 deletion과 중복을 만드는 과정" loading="lazy" style="display:block;width:100%;height:534px;margin:1.5em 0 1em;border:0">

![어긋난 교차가 deletion과 중복을 만드는 과정](../assets/animations/misaligned-crossover.png)

</iframe>

### 비상동 말단 연결(NHEJ)

염색체에서 DNA 이중 나선의 두 가닥이 모두 끊어지는 이중 가닥 절단(**그림13-6a**)이 생기면 어떤 일이 일어날까요? 세포에는 복구 기전이 있지만 늘 정밀하지는 않습니다. **비상동 말단 연결**(non-homologous end joining, NHEJ)은 복구를 안내할 일치 서열을 찾지 않고 끊어진 끝부분을 그대로 붙이는 신속하지만 정밀도가 낮을 수 있는 복구 방식입니다.

절단면이 깔끔하다면 별문제 없이 복구될 수도 있습니다. 그러나 NHEJ는 접합부에 아주 작은 insertion이나 deletion 같은 오류를 자주 남깁니다(**그림13-6b**). 때로는 세포가 엉뚱한 말단을 서로 이어 붙여 서로 다른 염색체 조각이 연결된 translocation이나 복합 재배열을 만들어 냅니다(**그림13-6c**).

NHEJ 매개 SV는 절단점에 **미세상동성**(일치하는 염기쌍 1–10개, **그림13-6d**)이나 평활 말단이 연결된 접합부가 나타나는 특징을 보입니다. 무엇과 무엇이 이어지느냐에 따라 단순 translocation처럼 copy number가 유지되기도 하고 조각이 소실되거나 복제되면 copy number가 변하기도 합니다.

![붉은 별을 사이에 둔 두 가닥 DNA 조각 두 개, 염기 두 개가 빠진 접합부, 끝을 맞바꾼 두 염색체, GT를 함께 지닌 두 말단](../assets/figures/ch13_fig06_nhej.png)

**그림 13-6. 비상동 말단 연결.** 서열은 가상의 예입니다. (a) 붉은 별은 이중 가닥 절단입니다. (b) 말단이 다시 이어졌지만(붉은 선) 절단 지점 양쪽의 T와 C가 사라졌습니다. (c) 두 염색체가 동시에 끊어지고(지그재그 선) 말단이 저마다 엉뚱한 상대와 이어집니다. (d) 두 말단 모두에 염기 GT(붉은 틀)가 있습니다. 두 말단은 여기서 짝을 이루고 이어진 DNA에는 GT가 하나만 남습니다.

### 이동성 유전요소 삽입(MEI)

앞서 Alu, LINE1, SVA 요소를 언급했습니다. 이러한 **레트로트랜스포존**(retrotransposon)은 "복사-붙여넣기" 기전으로 SV를 만듭니다. 작동 과정은 다음과 같습니다.

1. 이동성 유전요소가 RNA로 전사됩니다.
2. 그 RNA가 다시 DNA로 역전사(reverse transcription)됩니다.
3. 새 DNA copy가 genome의 새로운 위치에 삽입됩니다(**그림13-7a**).

그 결과 원래 없던 DNA가 추가되는 copy number 증가(copy-number gain)가 일어납니다. 이러한 insertion은 insertion을 매개하는 분자 기구가 표적 DNA를 자를 때 형성되어 insertion 양옆을 감싸는 짧은 반복 서열(2–20 bp)인 **표적 부위 중복**(TSD)을 남깁니다(**그림13-7b**).

이동성 유전요소 삽입은 매우 흔해서 우리 각자 수백 개를 지니고 있으며 끊임없이 새로운 유전 변이를 만들어 냅니다. 앞에서 본 SV 크기 분포의 뚜렷한 peak들이 바로 이 insertion에서 직접 비롯된 것입니다.

![Alu 요소와 그 RNA copy와 다른 곳에 생긴 새 Alu, 가운데 염기 여덟 개가 새 Alu 양쪽에 나타난 DNA 서열](../assets/figures/ch13_fig07_mobile.png)

**그림 13-7. Alu 요소가 스스로를 복사하는 방식.** (a) 원래 요소는 제자리에 남습니다. 그 RNA copy가 genome의 다른 위치에서 다시 DNA로 바뀝니다. 노란색 부분은 표적 부위 중복이며 실제보다 훨씬 크게 그렸습니다. (b) 표적의 두 가닥이 몇 염기 떨어진 곳에서 잘립니다(붉은 선). 빈 곳이 채워지면 두 절단 지점 사이의 염기(진한 색)가 새 Alu의 양쪽에 놓입니다(노란 틀). 서열과 염기 여덟 개라는 길이는 예시입니다.

이 애니메이션은 Alu 요소가 스스로를 복사하는 과정과 표적 부위 중복이 어디서 생기는지 보여 줍니다. 원래 Alu는 제자리에 남고 RNA copy만 이동합니다. 새 위치에서는 두 DNA 가닥이 몇 염기 간격을 두고 절단됩니다. 역전사효소(reverse transcriptase)가 절단된 끝에서 새 DNA를 합성하고 단일 가닥 공백(single-stranded gap)이 메워지면 두 절단 지점 사이의 염기가 insertion 양쪽에 똑같이 나타납니다.

<iframe src="../assets/animations/retrotransposon-insertion.html" title="Alu 요소가 스스로를 복사해 새 위치에 삽입되는 과정" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![Alu 요소가 스스로를 복사해 새 위치에 삽입되는 과정](../assets/animations/retrotransposon-insertion.png)

</iframe>

### 복제 기반 기전(복제분기 정체 및 주형 전환)

DNA 복제가 언제나 순조로운 것은 아닙니다. DNA가 복제되는 Y자형 구조인 복제분기(replication fork)가 때때로 정체되기도 합니다. 복제하기 까다로운 서열을 만나거나 DNA에 손상이 있을 때 일어납니다. 이때 DNA 복제 기구가 복사를 마치기 위해 다른 DNA 주형(template)으로 옮겨 갔다가 다시 돌아올 수 있는데 이를 **복제분기 정체 및 주형 전환**(fork stalling and template switching, FoSTeS)이라 합니다(**그림13-8a**).

DNA 복제 기구가 잘못된 주형으로 옮겨 가거나 여러 번 전환하면 여러 절단점과 재배열을 지닌 복합 SV가 생깁니다. 이는 inversion처럼 copy number를 유지할 수도 있고 중복처럼 copy number를 바꿀 수도 있으며 복제 스트레스(replication stress)에 취약한 genome 영역인 **취약 부위**(fragile site)에서 흔히 발생합니다.

이 애니메이션은 새로 합성되는 한 가닥의 끝을 따라갑니다. 구간 4의 손상 지점에서 복제가 멈춥니다. 새로 합성되던 DNA 가닥의 자유 말단이 몇 개의 일치하는 염기만으로도 결합할 수 있는 다른 복제분기로 이동해 구간 11을 복사합니다. 그런 다음 다시 돌아와 구간 5부터 복제를 이어 갑니다. 완성된 가닥은 1, 2, 3, 11, 5, 6 순서가 되어 단 한 번의 사건으로 deletion과 중복이 동시에 생깁니다.

<iframe src="../assets/animations/template-switching.html" title="정체된 복제분기가 주형을 전환하는 과정" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![정체된 복제분기가 주형을 전환하는 과정](../assets/animations/template-switching.png)

</iframe>

### Chromothripsis

**Chromothripsis**는 이름 자체가 문자 그대로 "염색체 분쇄"를 뜻하는 가장 극적인 기전입니다. 단 한 번의 파국적 사건으로 염색체 전체 또는 일부 구간이 수십에서 수백 조각으로 부서집니다. 세포의 DNA 복구 기구가 다급히 조각들을 다시 이어 붙이려 하지만 늘 원래 순서대로 맞추지는 못합니다. 그 결과 한 영역에 여러 절단점이 밀집하고 deletion, 중복, inversion이 뒤섞인 복합 SV가 형성됩니다(**그림13-8b**).

Chromothripsis는 건강한 사람에서는 드물지만 암에서는 더 흔하며 여러 유전자를 한꺼번에 교란해 종양 진화(tumor evolution)를 촉진할 수 있습니다. 일단 발생하면 genome 내 좁은 영역에 다수의 절단점이 집중되고 복잡하게 재조립된 특징적인 signature를 남깁니다.

![번호가 적힌 구간 두 줄 사이를 오가는 선, 색칠한 조각이 리본으로 새 위치와 이어진 염색체](../assets/figures/ch13_fig08_complex.png)

**그림 13-8. 복합 SV가 생기는 두 가지 방식.** (a) 복사(짙은 선)가 구간 4의 손상(별)에서 멈춘 뒤 다른 주형의 구간 11에서 이어지고 다시 구간 5로 돌아옵니다. 새 가닥은 구간 4를 잃고 구간 11을 얻었습니다. (b) 이 예에서는 염색체의 한 부분이 14조각으로 부서집니다. 리본은 조각과 새 위치를 잇고 꼬인 리본은 뒤집힌 조각입니다. 가위표가 있는 조각은 소실됩니다.

이 애니메이션은 염색체 한 영역이 24개 조각으로 부서지는 모습을 보여 줍니다. 조각들은 뒤섞인 순서로 끝과 끝이 이어집니다. 일부는 뒤집히고 여섯 조각은 끝내 이어지지 못한 채 소실됩니다. 마지막의 리본은 각 조각의 원래 위치와 새 위치를 연결합니다. 염색체의 나머지 부분은 변함없는 반면 절단점들은 한 영역에 빽빽이 몰려 있습니다.

<iframe src="../assets/animations/chromosome-shattering.html" title="Chromothripsis: 염색체가 파쇄되어 잘못된 순서로 재조립되는 과정" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![Chromothripsis: 염색체가 파쇄되어 잘못된 순서로 재조립되는 과정](../assets/animations/chromosome-shattering.png)

</iframe>

---

## SV의 영향

SV는 genome 안에 가만히 존재하기만 하는 것이 아니라 건강과 진화에 영향을 미치는 기능적 결과를 낳습니다. 그 영향은 SV의 유형과 발생 위치에 따라 달라집니다.

### 유전자 용량 효과

Deletion과 중복처럼 copy number를 변화시키는 SV는 **유전자 용량**에 직접 영향을 미칩니다. 모든 SV 유형을 합산하면 SV는 각 genome에서 발생하는 **rare protein-truncating event의 25–29%를** 차지합니다([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8); **그림13-9a**). 나머지는 SNV와 작은 indel에서 비롯되므로 SV를 보지 않으면 이러한 사건 중 네 건 중 한 건 이상을 놓치게 됩니다. 엑손이나 유전자 전체에 deletion이 생기면 조기 종결 코돈(premature stop codon)만큼이나 치명적으로 해당 allele의 완전한 loss of function이 일어납니다.

중복 역시 해로울 수 있습니다. 많다고 언제나 좋은 것은 아닙니다. 유전자 카피가 두 개가 아니라 세 개가 되면 정교하게 조절되는 생물학적 과정이 어긋날 수 있습니다. 앞서 배운 높은 pLI 점수를 지닌 유전자, 즉 loss-of-function SNV에 대한 gene constraint(선택적 제약)가 강한 유전자에서는 rare deletion뿐 아니라 유전자 전체 중복도 기대치보다 적게 관찰됩니다. 유전자 산물이 너무 적어도, 너무 많아도 문제가 될 수 있습니다(**그림13-9b**).

### 구조적 재배열

Inversion과 translocation처럼 copy number를 유지하는 SV는 유전자 용량을 바꾸지 않지만 여전히 문제를 일으킬 수 있습니다. Inversion이 유전자 한가운데를 끊어 기능을 망가뜨리거나(**그림13-9c**) 유전자를 본래의 조절 요소에서 떼어 내거나 새로운 조절 요소 옆으로 옮겨 유전자 조절을 바꿀 수 있습니다. 자연선택은 이러한 variant에도 작용합니다. gnomAD-SV에서는 유전자 전체를 뒤집는 inversion조차 protein-truncating SV보다는 신호가 약하지만 유전자 바깥의 SV보다 더 드문 상태로 유지되었습니다.

![4분의 1가량이 붉은 네모 100개의 격자, 단백질 양을 나타낸 막대 세 개, 엑손 두 개가 뒤집힌 유전자](../assets/figures/ch13_fig09_impact.png)

**그림 13-9. Structural variant와 유전자 기능.** (a) 네모 하나는 genome 하나에 있는 rare protein-truncating event의 1%입니다. Structural variant가 25%(붉은색)에서 29%(옅은 붉은색까지)를 일으키고 나머지(회색)는 SNV와 작은 indel에서 비롯됩니다. (b) 어떤 유전자에서는 copy가 두 개일 때의 단백질 양(초록색 막대)만 알맞은 범위(초록색 띠)에 듭니다. 양은 이해를 돕기 위한 예시입니다. (c) 양 끝이 한 유전자 안에 있는 inversion(점선 틀)은 엑손 두 개를 뒤집으므로 유전자를 더는 올바르게 읽을 수 없습니다. (a)의 자료: Collins et al. (2020).

### 선택압

정화 선택(purifying selection)과 선택압(selection pressure)은 각 SV 범주의 예측된 기능적 영향에 비례해 강해지며 유전자 전반의 SNV constraint와 긴밀하게 일치합니다(**그림13-10**).

![gnomAD-SV에서 structural variant의 기능적 범주별 정화 선택과 SNV constraint의 상관관계](../assets/figures/Collins2020-Nature-Fig4.png)

**그림 13-10. 기능적 영향에 따라 structural variant에 다르게 작용하는 자연선택.** (a, b) 유전자와 겹치는 SV 범주인 predicted loss-of-function(pLoF), copy gain(CG), 유전자 내 엑손 중복(intragenic exon duplication, IED), 전체 유전자 inversion(INV)과 다양한 인간 genome 14,237개에서 genome당 SV에 의해 영향을 받는 유전자 수입니다. (c) 각 범주의 보정된 singleton 비율(adjusted proportion of singletons, APS)입니다. 0은 유전자 간 SV와 같은 수준이며 값이 높을수록 정화 선택이 강함을 뜻합니다. Protein-truncating SV에서 가장 높고 유전자 내 엑손 중복, 전체 유전자 inversion, 프로모터 또는 인트론 SV는 더 약하지만 0보다 큰 정화 선택 신호를 보이며 전체 유전자 중복은 SV 크기를 고려한 기대치를 넘는 초과 신호를 보이지 않습니다. (d) Rare SV depletion(기대치 대비 감소)과 유전자 수준 SNV constraint(LOEUF 백분위수)의 상관관계로 protein-truncating SNV가 기대치보다 적게 관찰되는 유전자에서는 rare protein-truncating SV 역시 기대치보다 적게 관찰되며 유전자 전체 중복에서도 상대적으로 약하지만 유사한 양상이 나타납니다. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

Protein-truncating SV는 적합도(fitness)를 떨어뜨리므로 가장 강한 음성 선택(negative selection)을 받아 집단에서 드문 상태로 유지됩니다. 반면 인트론이나 프로모터 같은 비코딩 영역(non-coding region)의 SV는 유전자 기능에 영향을 줄 가능성이 낮아 더 완만한 선택을 받습니다.

흥미롭게도 이 패턴은 SNV에서 보았던 양상을 그대로 비춥니다. 기능을 교란하는 SNV에 대한 constraint가 강한 유전자는 SV에 대한 constraint도 강합니다. Point mutation으로 유전자를 망가뜨리든 통째로 deletion으로 없애든 결과는 똑같이 loss of function이므로 자연선택이 필수 유전자를 제거하는 variant를 걸러낸다는 점에서 자연스러운 결과입니다.

---

## 롱리드 연구의 새로운 영역: tandem repeat와 대형 유인원 pangenome

gnomAD-SV 같은 숏리드 기반 변이 카탈로그는 14,237개 genome 전반에서 인간 집단 전반의 구조 변이 규모와 선택적 제약(selective constraint)을 밝혀냈지만 구조적 mutation이 가장 빠르게 일어나는 반복 서열 영역 내부에서는 숏리드가 한계에 부딪힙니다(**그림13-11a**). 이제 롱리드 pangenome assembly는 인간 집단 내에서 빠르게 변이하는 반복 서열과 인간 SV를 진화적으로 가장 가까운 영장류의 SV와 대조한 깊은 진화적 차이를 함께 비추고 있습니다.

### 집단 수준의 tandem repeat 동역학(TRCompDB)

**Tandem repeat**는 짧은 서열 motif가 동일한 방향으로 연속해서 반복되는 DNA 구간으로 단순 미세위성(microsatellite)부터 킬로염기 규모의 variable-number tandem repeat(VNTR)까지 포괄합니다. [Gu et al. 2026, bioRxiv](https://doi.org/10.1101/2024.08.07.607105)는 Human Pangenome Reference Consortium(HPRC)과 Human Genome Structural Variation Consortium(HGSVC)의 집단 수준 롱리드 assembly를 활용해 **TRCompDB**를 구축하고 GRCh38 기준 **동원체 영역 밖의 tandem repeat 442만 개(4.42 million)**(인간 genome의 4.2% 차지, T2T-CHM13에서는 416만 개(4.16 million) locus)를 목록화했습니다. 기존 방법은 tandem repeat의 전체 allele 길이만을 기준으로 allele을 판정했기 때문에 길이가 동일한 두 allele을 같은 variant로 취급했습니다(**그림13-11b**). 모든 반복 구간 내부의 정확한 **motif 구성**(motif composition)을 규명함으로써 TRCompDB는 길이 기반 판정 대비 **2.4배** 높은 관찰 이형접합도(observed heterozygosity)를 얻었으며(**그림13-11c**) 상염색체의 반복 서열 locus 404만 개(4.04 million)에 걸쳐 locus별 mutation rate를 추정했습니다.

![반복 구간이 있는 DNA 아래의 숏리드와 롱리드, 세 글자 motif 열 개로 된 두 줄, 막대 두 개](../assets/figures/ch13_fig11_tandem_repeats.png)

**그림 13-11. Tandem repeat 읽기.** (a) 숏리드(파란색)는 반복 구간 옆의 고유한 DNA에만 들어맞습니다. 반복 구간 안에서 나온 리드(점선)는 여러 위치와 일치합니다. 롱리드(보라색)는 반복 구간 전체를 덮습니다. (b) Motif가 열 개씩인 가상의 두 allele입니다. 길이는 같지만 allele 2에서는 motif 세 개가 CAG가 아니라 CAA(초록색)입니다. 길이만 재는 방법에서는 allele이 하나로 보입니다. (c) Allele을 길이만으로 비교할 때와 motif로 비교할 때의 관찰 이형접합도입니다. 길이만으로 비교한 값을 1로 두었습니다. (c)의 자료: Gu et al. (2026).

### 대형 유인원 Pan-pangenome에서의 진화적 영향

인간의 구조 변이를 진화적으로 가장 가까운 영장류와 직접 비교하면 큰 재배열이 왜 상대적으로 훨씬 큰 기능적 영향을 지니는지 드러납니다. [Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619)는 침팬지 24마리와 보노보 5마리의 haplotype-resolved assembly(haplotype별로 분리하여 구축한 assembly) 58개를 HPRC 인간 genome 47개와 통합해 비교 **Pan-pangenome**을 구축하고(**그림13-12a**) structural variant가 SNV보다 **170–260배 더 높은 확률로** 큰 기능적 영향을 일으킨다는 사실을 밝혔습니다(**그림13-12b**). 마찬가지로 흥미로운 점은 인간 질환과 연관된 tandem repeat locus가 침팬지에 비해 인간에서 고유하게 확장되어 있다는 사실입니다(**그림13-12c**). 반복 구간이 길어질수록 세대를 거치며 복제 미끄러짐(replication slippage)이 일어나기 쉬워지므로 이러한 인간 특이적 확장은 반복 서열 확장 질환이 세대가 내려갈수록 더 이른 나이에 발병하거나 증상이 더 심해지는 **clinical anticipation**의 분자적 토대를 설명하는 데 도움이 됩니다(**그림13-12d**).

![사람과 침팬지와 보노보의 계통수, 파란 네모 하나와 붉은 네모 묶음, 짧은 반복과 긴 반복, 반복이 점점 길어지는 가족](../assets/figures/ch13_fig12_apes.png)

**그림 13-12. 사람과 다른 유인원의 structural variant.** (a) 비교에 쓴 genome입니다. 침팬지와 보노보에서 assembly 58개를 얻었습니다. (b) Variant 하나가 기능에 큰 영향을 줄 확률입니다. 파란 네모는 SNV의 확률이고 붉은 네모는 그 170배(진한 색)에서 260배(옅은 색까지)입니다. (c) 인간 질환과 연관된 locus의 반복(노란색)은 침팬지보다 사람에서 더 깁니다. (d) 할아버지(네모), 어머니(동그라미), 자녀(마름모)로 내려가며 길어지는 반복은 세대마다 더 이른 나이에 질환을 일으킵니다. (c)와 (d)의 반복 수는 이해를 돕기 위한 예시입니다. 자료: Rocha et al. (2026).

Copy number를 바꾸는 사건(deletion, 중복, insertion, multiallelic CNV), copy number를 유지하는 재배열(inversion, translocation, 복합 SV), 그리고 수백만 개의 다형성 tandem repeat에 걸쳐 대규모 변이는 인간 유전적 조성(genetic architecture)의 큰 비중을 차지합니다. 각 인간 genome은 NAHR, NHEJ, 이동성 유전요소 삽입, FoSTeS, chromothripsis로 생성된 수천 개의 대체로 희귀한 구조적 재배열을 지닙니다. SV는 genome당 rare protein-truncating event의 25–29%를 차지하며 SNV gene constraint(pLI와 LOEUF)를 긴밀히 따르는 정화 선택을 받고 point mutation보다 variant당 기능적 영향이 극적으로 큽니다. 이로써 2부를 마무리하며 단일 염기 SNV부터 Mb 규모의 deletion에 이르는 멘델 유전 양상을 보이는 단일 유전자 variant가 어떻게 발생하고 가계 내에서 분리 및 전달되며 생물학적 기능을 교란하는지 살펴보았습니다. 그러나 흔한 인간 형질과 질환의 대부분은 손상된 유전자 하나만으로 결정되지 않습니다. 3부에서는 수천 개의 variant가 함께 작용해 만들어 내는 양적유전학(polygenic genetics)과 복합 형질(complex traits)로 넘어갑니다.
