# 13장. 인간 genome의 구조 변이

지금까지는 주로 single-nucleotide variant(SNV)나 작은 insertion과 deletion(indel)처럼 DNA의 작은 변화를 중심으로 다루었습니다. 그러나 genome은 **structural variant(SV)**라 부르는 훨씬 큰 규모의 재배열도 겪습니다. 이들은 길이가 50뉴클레오타이드 이상인 DNA 덩어리를 포함하며 때로는 수천에서 수백만 염기쌍에 이르기도 합니다.

Genome을 한 권의 책에 비유해 보겠습니다. SNV는 "cat"이 "bat"으로 바뀌는 한 글자 오타와 같습니다. 그렇다면 SV는 무엇일까요? 문단 전체가 잘려 나가거나 복제되거나 거꾸로 뒤집히거나 아예 다른 장으로 옮겨 가는 변화입니다. 이러한 대규모 변화는 유전자 기능, 인간 유전적 다양성, 질환 위험에 극적인 영향을 미칠 수 있습니다.

이 장에서는 인간 genome 14,891개를 분석해 gnomAD-SV를 구축한 기념비적인 숏리드 참조 연구([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8))의 통찰에 최신 롱리드 가계도, tandem repeat, 유인원 비교 pangenome 연구를 더해 SV를 소개합니다. SV의 정의와 분류, genome 내 분포, 형성 기전, 그리고 건강과 진화에 미치는 영향을 차례로 살펴봅니다.

---

## Structural variant의 개념

**Structural variant**는 insertion(새 DNA 추가), deletion(DNA 소실), 중복(duplication, DNA 복제), 역위(inversion, DNA 반전), 전좌(translocation, 염색체 간 DNA 이동)를 포괄하는 DNA 재배열입니다. SNV와의 핵심 차이는 규모입니다. SNV가 글자 하나를 바꾼다면 SV는 수천에서 수백만 글자를 한꺼번에 바꿀 수 있습니다.

이러한 재배열은 유전자나 유전자를 제어하는 조절 요소를 심각하게 교란할 수 있습니다. 핵심 엑손에 deletion이 생기면 유전자가 작동을 멈춥니다. 유전자가 중복되면 단백질이 지나치게 많이 만들어질 수 있습니다. 조절 영역이 뒤집히면 유전자가 엉뚱한 시점이나 조직에서 켜질 수 있습니다. 따라서 정상적인 유전 변이와 질환을 모두 이해하려면 SV를 파악하는 일이 필수적입니다.

---

## SV의 분류

SV는 genome 전체 DNA 양, 즉 **복제수(copy number)**를 바꾸는지 여부에 따라 나눌 수 있습니다. 일부 SV는 DNA를 더하거나 빼는 반면 다른 SV는 전체 양을 바꾸지 않고 배열만 바꿉니다.

### 복제수를 변화시키는 SV

유전체 구간에 deletion이나 중복을 일으킬 때 **copy-number variant(CNV)**라 부르는 이 variant들은 보유한 DNA의 양을 변화시킵니다.

**Deletion(DEL)**은 DNA 한 구간을 제거합니다. 유전자 일부에 deletion이 일어나면 해당 유전 정보를 잃어 유전자가 만들 수 있는 단백질 양인 유전자 용량(gene dosage)이 줄어듭니다. 예를 들어 이형접합 개인에서 deletion이 유전자 사본 하나를 없애면 정상 사본이 두 개가 아니라 하나만 남습니다.

**중복(duplication, DUP)**은 DNA 구간의 여분 사본을 만듭니다. 해당 서열을 원래보다 더 많이 지니게 되어 유전자 용량이 증가합니다. 일부 중복은 여분 사본이 원본 바로 옆에 나란히 놓이는 직렬(tandem) 형태이고 다른 중복은 genome의 다른 위치에 삽입됩니다.

**Insertion(INS)**은 원래 없던 새로운 DNA를 추가합니다. 대개 스스로를 복사해 새 위치로 이동할 수 있는 DNA 조각인 **이동성 유전요소(mobile element)**에서 유래합니다. 주요 세 유형은 다음과 같습니다.
- **Alu 요소**: 약 300염기쌍 길이의 짧은 서열로 우리 genome에서 가장 풍부한 이동성 유전요소입니다.
- **LINE1(Long Interspersed Nuclear Element 1)**: 약 6,000염기쌍에 달하는 긴 서열입니다.
- **SVA(SINE-VNTR-Alu)**: 약 2,100염기쌍 길이로 다른 반복 서열의 특징을 결합한 복합 요소입니다.

이러한 이동성 유전요소는 genome에 뚜렷한 흔적을 남기며 아래 집단 데이터에서도 그 특징을 확인할 수 있습니다.

**다중 allele copy-number variant(multiallelic copy-number variant, MCNV)**는 사람마다 사본 수가 다양하게 나타나는 영역입니다. 어떤 사람은 특정 영역을 2사본, 친구는 3사본, 또 다른 사람은 4사본 지닐 수 있습니다. 이들은 집단 전반에 걸쳐 복잡한 용량 변이 양상을 보입니다.

### 복제수를 유지하는 SV

이 variant들은 DNA 총량을 바꾸지 않고 배열만 바꿉니다.

**역위(inversion, INV)**는 DNA 구간을 180도 뒤집습니다. 염기는 그대로 있지만 방향이 반대가 됩니다. 문장을 거꾸로 읽는 상황을 떠올려 보십시오. 글자는 모두 그대로지만 의미가 달라집니다.

**전좌(translocation, CTX)**는 서로 다른 염색체 사이에서 DNA 구간을 맞바꿉니다. 전체 DNA를 잃거나 얻는 것이 아니라 위치만 옮겨집니다. "절단점 말단(breakend)"을 뜻하는 BND라는 약어도 자주 보게 됩니다. gnomAD-SV에서 BND는 전체 재배열 구조를 온전히 규명하지 못한 단일 절단점을 표시하며 분석에서는 제외되었습니다.

**복합 SV(complex SV)**는 여러 유형의 재배열이 한꺼번에 일어나는 경우입니다. 예를 들어 복제수 변화가 양옆을 감싼 역위나 염색체가 산산조각 난 뒤 혼란스럽게 재조립되는 파국적 사건인 **염색체 산산조각 현상(chromothripsis)**이 있습니다. 조각이 어떻게 다시 이어지느냐에 따라 복제수가 유지될 수도 있고 바뀔 수도 있습니다(**그림13-1**).

![gnomAD-SV의 structural variant 분류와 코호트 수준 크기, 계통, allele 빈도 분포](../assets/figures/Collins2020-Nature-Fig1.png)

**그림 13-1. gnomAD-SV에서의 structural variant 분류와 집단 분포.** (a) 복제수 효과에 따라 묶은 structural variant 범주입니다. 복제수를 바꾸는 deletion(DEL), 중복(DUP), 다중 allele copy-number variant(MCNV), 그 외 insertion(INS), 역위(INV), 전좌(CTX), 복합 SV(CPX), 그리고 미해결 절단점(BND)으로 구분합니다. (b, c) 이전 프로젝트와 비교한 코호트 규모(14,237개 genome)와 발견된 433,371개의 SV입니다. (d) 계통 집단을 구분하는 흔한 SV의 principal component analysis 결과입니다. (e) 계통별 genome당 중앙값 7,439개 SV입니다. (f) Alu(~300 bp), SVA(~2,100 bp), LINE1(~6,000 bp) 이동성 유전요소 삽입 봉우리가 드러나는 SV 크기 분포입니다. (g, h) 큰 SV일수록 점점 더 드물다는 사실을 보여 주는 allele 수 분포와 싱글톤 비율입니다. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

---

## SV의 분포

gnomAD-SV 데이터셋은 인류 전반에서 SV가 어떻게 분포하는지 이해하기 위해 다양한 집단의 genome 14,237개를 분석했습니다(**그림13-1b–h**). 이 코호트는 매우 다양해서 참가자의 54%가 비유럽계였으며 주로 아프리카계 또는 아프리카계 미국인(35%), 동아시아계(9%), 라틴계(9%) 유전적 계통(genetic ancestry)으로 구성되었습니다. SV 양상은 각 집단의 고유한 진화 역사를 반영해 달라지므로 이러한 다양성이 중요합니다([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)).

### 개인당 SV 개수

이 연구는 분석한 모든 genome에서 서로 다른 SV 433,371개를 확인했습니다. 그렇다면 일반적인 사람 한 명은 몇 개를 가지고 있을까요? 중앙값은 **genome당 7,439개**였습니다. 이는 더 낮은 coverage의 시퀀싱을 사용해 많은 variant를 놓쳤던 이전 1000 Genomes Project의 추정치인 genome당 3,441개보다 훨씬 많은 수치입니다.

이 숫자를 생각해 보십시오. 우리 각자는 genome 안에 7,000개가 넘는 구조적 재배열을 지니고 있습니다. 대부분은 문제를 일으키지 않으며 정상적인 인간 유전 변이의 일부일 뿐입니다. 그러나 작은 일부는 질환에 기여할 수 있습니다.

### SV 크기의 분포

대부분의 SV는 10,000염기쌍 미만으로 비교적 작지만 크기 분포에는 흥미로운 구조가 숨어 있습니다. 크기별 SV 개수를 그려 보면 특정 길이에서 뚜렷한 봉우리가 나타납니다. 이 봉우리들은 이동성 유전요소 삽입(mobile element insertion)에 해당합니다.

- Alu insertion에서 비롯된 약 **300염기쌍** 부근의 봉우리
- SVA insertion에서 비롯된 약 **2,100염기쌍** 부근의 봉우리
- LINE1 insertion에서 비롯된 약 **6,000염기쌍** 부근의 봉우리

이 이동성 유전요소들은 인간 genome에 끊임없이 새로운 insertion을 만들어 내며 그 특유의 크기가 데이터에 선명하게 드러납니다.

### Rare variant의 우세

인상적인 발견 하나는 **전체 SV의 49.8%가 싱글톤(singleton)**, 즉 14,237명 중 단 한 사람에게서만 나타난다는 사실입니다. 왜 이토록 많은 SV가 드물까요? 일부는 아직 집단에 퍼질 시간이 없었던 최근 mutation이기 때문이고 일부는 많은 대형 SV가 중요한 유전자를 교란하기 때문입니다. 정상 발달이나 생존에 필요한 유전자를 SV가 망가뜨리면 자손에게 전달될 가능성이 낮아집니다. 자연선택이 이러한 해로운 variant를 드문 상태로 유지하는 것입니다.

데이터에서 이 패턴은 명확합니다. 큰 SV일수록 작은 SV보다 더 드뭅니다. 100염기쌍을 없애는 deletion은 견딜 만할 수 있지만 여러 유전자에 걸친 100,000염기쌍 deletion은 문제를 일으킬 가능성이 훨씬 크고 집단에 오래 남기 어렵습니다.

### 집단 구조

여러 개인에서 발견되는 흔한 SV 15,395개를 대상으로 **principal component analysis(PCA)**를 수행하자 사람들이 아프리카계, 유럽계, 동아시아계, 라틴계 등 유전적 계통에 따라 군집을 이루었습니다. 이는 SV 양상이 집단 병목, 팽창, 이주 같은 고유한 인구사를 거쳐 형성되어 집단마다 다르다는 사실을 말해 줍니다. 어떤 SV는 한 집단에서는 흔하지만 다른 집단에서는 드물거나 아예 없을 수 있습니다.

---

## SV 형성 기전

이러한 대규모 재배열은 실제로 어떻게 생겨날까요? **비대립 상동 재조합(non-allelic homologous recombination, NAHR)**, **비상동 말단 연결(non-homologous end joining, NHEJ)**, **이동성 유전요소 삽입(mobile element insertion, MEI)**, **복제 분기점 정지 및 주형 전환(fork stalling and template switching, FoSTeS)**, **염색체 산산조각 현상(chromothripsis)**이라는 다섯 가지 주요 분자 기전이 SV를 생성하며 각 기전은 genome에 고유의 흔적을 남깁니다(**그림13-2**).

![인간 genome에서 structural variant를 생성하는 다섯 가지 주요 분자 기전](../assets/figures/ch13_fig02_sv_mechanisms.png)

**그림 13-2. 인간 genome에서 structural variant를 생성하는 다섯 가지 주요 기전.** 패널 색상은 각 기전을 구분할 뿐 정량적 척도를 나타내지 않습니다. (a) 비대립 상동 재조합(NAHR, 청록색)은 한 영역의 양옆에 놓인 유사한 반복 서열이 감수분열 중 어긋나게 짝지을 때 일어나 한 염색체에 중복(2×), 다른 염색체에 deletion(0×)을 만듭니다. (b) 비상동 말단 연결(NHEJ, 호박색)은 상동 주형 없이 이중 가닥 절단을 직접 이어 붙여(평활 말단 또는 1–10 bp 미세상동성 접합) 작은 indel을 도입하거나 서로 다른 염색체를 이어 전좌를 만듭니다. (c) 이동성 유전요소 삽입(MEI, 하늘색)은 복사-붙여넣기 레트로전위(DNA → RNA → 새 유전자좌에 삽입된 역전사 DNA)를 이용하며 양옆에 표적 부위 중복(TSD, 2–20 bp)과 Alu(~300 bp), SVA(~2,100 bp), LINE1(~6,000 bp)의 특징적 크기 봉우리를 남깁니다. (d) 복제 분기점 정지 및 주형 전환(FoSTeS, 남색)은 멈춘 복제 분기점이 미세상동성을 통해 다른 분기점이나 주형으로 옮겨 갔다가 되돌아오면서 복합 재배열을 생성합니다. (e) 염색체 산산조각 현상(산호색)은 염색체가 조각난 뒤 일부 소실과 밀집된 절단점을 동반하며 혼란스럽게 재조립되는 현상으로 건강한 사람에서는 드물지만 암에서 흔합니다.

### 비대립 상동 재조합(NAHR)

정자와 난자를 만드는 세포 분열인 감수분열 동안 염색체들은 짝을 이루고 재조합(recombination)이라는 과정을 통해 구간을 교환합니다. 보통은 각 염색체의 대응하는 서열(상동 서열)이 정확히 정렬되어 알맞은 조각을 맞바꿉니다.

그러나 가끔 문제가 생깁니다. 수천 염기쌍 떨어진 두 Alu 요소처럼 실제로는 같은 위치가 아닌 두 반복 서열이 잘못 짝을 지으면 그 사이에서 재조합이 일어나 한 염색체에는 deletion이, 다른 염색체에는 중복이 생깁니다. 이것이 **비대립 상동 재조합(non-allelic homologous recombination, NAHR)**입니다. 서로 재조합해서는 안 될 상동 서열들이 세포 기계를 속일 만큼 비슷해서 재조합이 일어나 버리는 것입니다.

NAHR은 genome 곳곳에 흩어진 매우 유사한 대형 서열 블록인 **분절 중복(segmental duplication)** 영역에서 가장 빈번합니다. DNA가 끊어졌다가 다시 이어지는 절단점은 이 상동 영역 안에 놓이며 그 결과 생성되는 SV는 대개 deletion, 중복, 역위입니다. 예를 들어 CEPH 1463 가계도 전반의 위상 결정 롱리드 조립체는 말단동원체 염색체(acrocentric chromosome) 13번과 21번 사이의 공유 630 kb 분절 중복을 가로지르는 이소성 NAHR 교환을 직접 포착했습니다([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035)). 그러나 같은 4세대 가계도는 genome의 단일 사본 영역에서 중요한 놀라움을 안겨 주었습니다. **진정염색질의 *de novo* structural variant 27개 중 단 하나도(27개 중 0개) 감수분열 교차(crossover)와 일치하지 않은 것입니다**([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2)). NAHR은 분절 중복 내부에서는 여전히 핵심 기전이지만 진정염색질에서 새로 생기는 많은 structural variant는 대신 비교차(non-crossover) 복구, 이동성 유전요소, 또는 복제 기반 기전을 통해 기원합니다.

이 애니메이션은 어긋난 교차 사건 하나를 따라갑니다. 거의 동일한 두 반복 서열이 유전자 A의 양옆에 놓여 있습니다. 염색체가 미끄러지면서 한 염색체의 반복 2가 다른 염색체의 반복 1과 짝을 이루고 짝지어진 반복 내부에서 교차가 일어납니다. 결국 한 염색체는 유전자 A의 사본을 두 개 갖게 되고 다른 염색체는 하나도 갖지 못합니다.

<iframe src="../assets/animations/misaligned-crossover.html" title="어긋난 교차가 deletion과 중복을 만드는 과정" loading="lazy" style="display:block;width:100%;height:534px;margin:1.5em 0 1em;border:0">

![어긋난 교차가 deletion과 중복을 만드는 과정](../assets/animations/misaligned-crossover.png)

</iframe>

### 비상동 말단 연결(NHEJ)

염색체에서 DNA 이중 나선의 두 가닥이 모두 끊어지는 이중 가닥 절단(double-strand break)이 생기면 어떤 일이 일어날까요? 세포에는 복구 기전이 있지만 늘 정밀하지는 않습니다. **비상동 말단 연결(non-homologous end joining, NHEJ)**은 복구를 안내할 일치 서열을 찾지 않고 끊어진 끝부분을 그대로 붙이는 신속하고 거친 복구 방식입니다.

절단면이 깔끔하다면 별문제 없이 복구될 수도 있습니다. 그러나 NHEJ는 접합부에 아주 작은 insertion이나 deletion 같은 오류를 자주 남깁니다. 때로는 세포가 엉뚱한 말단을 서로 이어 붙여 서로 다른 염색체 조각이 연결된 전좌나 복합 재배열을 만들어 냅니다.

NHEJ 매개 SV는 절단점에 **미세상동성(microhomology)**(일치하는 염기쌍이 1–10개뿐)이나 완전히 평활한(blunt) 접합부가 나타나는 특징을 보입니다. 무엇과 무엇이 이어지느냐에 따라 단순 전좌처럼 복제수가 유지되기도 하고 조각이 소실되거나 복제되면 복제수가 변하기도 합니다.

### 이동성 유전요소 삽입(MEI)

앞서 Alu, LINE1, SVA 요소를 언급했습니다. 이러한 **레트로트랜스포존(retrotransposon)**은 "복사-붙여넣기" 기전으로 SV를 만듭니다. 작동 과정은 다음과 같습니다.

1. 이동성 유전요소가 RNA로 전사됩니다.
2. 그 RNA가 다시 DNA로 역전사됩니다.
3. 새 DNA 사본이 genome의 새로운 위치에 삽입됩니다.

그 결과 원래 없던 DNA가 추가되는 복제수 증가가 일어납니다. 이러한 insertion은 삽입 기계가 표적 DNA를 자를 때 형성되어 insertion 양옆을 감싸는 짧은 반복 서열(2–20염기쌍)인 **표적 부위 중복(target-site duplication, TSD)**을 남깁니다.

이동성 유전요소 삽입은 매우 흔해서 우리 각자 수백 개를 지니고 있으며 끊임없이 새로운 유전 변이를 만들어 냅니다. 앞에서 본 SV 크기 분포의 뚜렷한 봉우리들이 바로 이 insertion에서 직접 비롯된 것입니다.

이 애니메이션은 Alu 요소가 스스로를 복사하는 과정과 표적 부위 중복이 어디서 생기는지 보여 줍니다. 원래 Alu는 제자리에 남고 RNA 사본만 이동합니다. 새 위치에서는 두 DNA 가닥이 몇 염기 간격을 두고 절단됩니다. 역전사효소가 절단된 끝에서 새 DNA를 합성하고 단일 가닥 틈이 메워지면 두 절단 지점 사이의 염기가 insertion 양쪽에 똑같이 나타납니다.

<iframe src="../assets/animations/retrotransposon-insertion.html" title="Alu 요소가 스스로를 복사해 새 위치에 삽입되는 과정" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![Alu 요소가 스스로를 복사해 새 위치에 삽입되는 과정](../assets/animations/retrotransposon-insertion.png)

</iframe>

### 복제 기반 기전(복제 분기점 정지 및 주형 전환)

DNA 복제가 언제나 순조로운 것은 아닙니다. DNA가 복제되는 Y자형 구조인 복제 분기점이 때때로 멈추기도 합니다. 복제하기 까다로운 서열을 만나거나 DNA에 손상이 있을 때 일어납니다. 이때 복제 기계가 복사를 마치기 위해 다른 DNA 주형으로 옮겨 갔다가 다시 돌아올 수 있는데 이를 **복제 분기점 정지 및 주형 전환(fork stalling and template switching, FoSTeS)**이라 합니다.

복제 기계가 잘못된 주형으로 옮겨 가거나 여러 번 전환하면 여러 절단점과 재배열을 지닌 복합 SV가 생깁니다. 이는 역위처럼 복제수를 유지할 수도 있고 중복처럼 복제수를 바꿀 수도 있으며 복제 스트레스에 취약한 genome 영역인 **취약 부위(fragile site)**에서 흔히 발생합니다.

이 애니메이션은 새로 합성되는 한 가닥의 끝을 따라갑니다. 구간 4의 손상 지점에서 복제가 멈춥니다. 풀려난 끝부분이 몇 개의 일치 염기만으로 붙잡힐 수 있는 다른 분기점으로 이동해 구간 11을 복사합니다. 그런 다음 다시 돌아와 구간 5부터 복제를 이어 갑니다. 완성된 가닥은 1, 2, 3, 11, 5, 6 순서가 되어 단 한 번의 사건으로 deletion과 중복이 동시에 생깁니다.

<iframe src="../assets/animations/template-switching.html" title="멈춘 복제 분기점이 주형을 전환하는 과정" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![멈춘 복제 분기점이 주형을 전환하는 과정](../assets/animations/template-switching.png)

</iframe>

### 염색체 산산조각 현상

**염색체 산산조각 현상(chromothripsis)**은 이름 자체가 문자 그대로 "염색체 분쇄"를 뜻하는 가장 극적인 기전입니다. 단 한 번의 파국적 사건으로 염색체 전체 또는 일부 구간이 수십에서 수백 조각으로 부서집니다. 세포의 복구 기계가 다급히 조각들을 다시 이어 붙이려 하지만 늘 원래 순서대로 맞추지는 못합니다. 그 결과 한 영역에 여러 절단점이 밀집하고 deletion, 중복, 역위가 뒤섞인 복합 SV가 형성됩니다.

염색체 산산조각 현상은 건강한 사람에서는 드물지만 암에서는 더 흔하며 여러 유전자를 한꺼번에 교란해 종양 진화를 촉진할 수 있습니다. 일단 발생하면 작은 유전체 영역에 수많은 절단점이 몰려 있고 혼란스럽게 재조립된 뚜렷한 흔적을 남깁니다.

이 애니메이션은 염색체 한 영역이 24개 조각으로 부서지는 모습을 보여 줍니다. 조각들은 뒤섞인 순서로 끝과 끝이 이어집니다. 일부는 뒤집히고 여섯 조각은 끝내 이어지지 못한 채 소실됩니다. 마지막의 리본은 각 조각의 원래 위치와 새 위치를 연결합니다. 염색체의 나머지 부분은 변함없는 반면 절단점들은 한 영역에 빽빽이 몰려 있습니다.

<iframe src="../assets/animations/chromosome-shattering.html" title="염색체 산산조각 현상: 염색체가 부서져 잘못된 순서로 다시 이어지는 과정" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![염색체 산산조각 현상: 염색체가 부서져 잘못된 순서로 다시 이어지는 과정](../assets/animations/chromosome-shattering.png)

</iframe>

---

## SV의 영향

SV는 genome 안에 가만히 존재하기만 하는 것이 아니라 건강과 진화에 영향을 미치는 기능적 결과를 낳습니다. 그 영향은 SV의 유형과 발생 위치에 따라 달라집니다.

### 유전자 용량 효과

Deletion과 중복처럼 복제수를 변화시키는 SV는 **유전자 용량**에 직접 영향을 미칩니다. 모든 SV 유형을 합산하면 SV는 **각 genome에서 발생하는 희귀 protein-truncating 사건의 25–29%**를 차지합니다([Collins et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2287-8)). 나머지는 SNV와 작은 indel에서 비롯되므로 SV를 보지 않으면 이러한 사건 중 넷 중 하나 이상을 놓치게 됩니다. 엑손이나 유전자 전체에 deletion이 생기면 조기 종결 코돈만큼이나 치명적으로 해당 allele의 완전한 loss of function이 일어납니다.

중복 역시 해로울 수 있습니다. 많다고 언제나 좋은 것은 아닙니다. 유전자 사본이 두 개가 아니라 세 개가 되면 정교하게 조절되는 생물학적 과정이 어긋날 수 있습니다. 앞서 배운 높은 pLI 점수를 지닌 loss-of-function SNV 불내성 유전자는 희귀 deletion뿐 아니라 전체 유전자 중복도 기대치보다 적게 보유합니다. 유전자 산물이 너무 적어도, 너무 많아도 문제가 될 수 있습니다.

### 구조적 재배열

역위와 전좌처럼 복제수를 유지하는 SV는 유전자 용량을 바꾸지 않지만 여전히 문제를 일으킬 수 있습니다. 역위가 유전자 한가운데를 끊어 기능을 망가뜨리거나 유전자를 본래의 조절 요소에서 떼어 내거나 새로운 조절 요소 옆으로 옮겨 유전자 조절을 바꿀 수 있습니다. 자연선택은 이러한 variant에도 작용합니다. gnomAD-SV에서는 유전자 전체를 뒤집는 역위조차 단백질을 절단하는 SV보다는 신호가 약하지만 유전자 바깥의 SV보다 더 드문 상태로 유지되었습니다.

### 선택압

정화 선택(purifying selection)은 각 SV 범주의 예측 기능적 결과에 비례해 강해지며 유전자 전반의 SNV 제약과 긴밀하게 일치합니다(**그림13-3**).

![gnomAD-SV에서 structural variant의 기능적 범주별 정화 선택과 SNV 제약의 상관관계](../assets/figures/Collins2020-Nature-Fig4.png)

**그림 13-3. 기능적 영향에 따라 structural variant에 다르게 작용하는 자연선택.** (a, b) 유전자와 겹치는 SV 범주인 예측 loss-of-function(pLoF), 복제 증가(CG), 유전자 내 엑손 중복(IED), 전체 유전자 역위(INV)와 다양한 인간 genome 14,237개에서 genome당 변화하는 유전자 수입니다. (c) 각 범주의 보정 싱글톤 비율(APS)입니다. 0은 유전자 간 SV와 같은 수준이며 값이 높을수록 정화 선택이 강함을 뜻합니다. Protein-truncating SV에서 가장 높고 유전자 내 엑손 중복, 전체 유전자 역위, 프로모터 또는 인트론 SV는 더 약하지만 0보다 큰 정화 선택 신호를 보이며 전체 유전자 중복은 크기 기대치를 넘는 초과 신호를 보이지 않습니다. (d) 희귀 SV 고갈과 유전자 수준 SNV 제약(LOEUF 백분위수)의 상관관계로 protein-truncating SNV가 고갈된 유전자는 희귀 protein-truncating SV 역시 고갈되어 있으며 전체 유전자 중복도 완만하게 고갈되어 있음을 보여 줍니다. Source: Collins, R. L. et al. (2020). A structural variation reference for medical and population genetics. *Nature*, 581:444–451 ([DOI](https://doi.org/10.1038/s41586-020-2287-8)). License: CC BY 4.0.

단백질을 절단하는 SV는 적합도를 떨어뜨리므로 가장 강한 음의 선택을 받아 집단에서 드문 상태로 유지됩니다. 반면 인트론이나 프로모터 같은 비암호화 영역의 SV는 유전자 기능에 영향을 줄 가능성이 낮아 더 완만한 선택을 받습니다.

흥미롭게도 이 패턴은 SNV에서 보았던 양상을 그대로 비춥니다. SNV에 불내성인 유전자는 SV에도 불내성입니다. 점 mutation으로 유전자를 망가뜨리든 통째로 deletion으로 없애든 결과는 똑같이 loss of function이므로 자연선택이 필수 유전자를 제거하는 variant를 걸러낸다는 점에서 자연스러운 결과입니다.

---

## 롱리드의 최전선: tandem repeat와 유인원 pangenome

gnomAD-SV 같은 숏리드 목록은 14,237개 genome 전반에서 구조 변이의 세계적 규모와 선택적 제약을 밝혀냈지만 구조적 mutation이 가장 빠르게 일어나는 반복 유전자좌 내부에서는 숏리드가 한계에 부딪힙니다. 이제 롱리드 pangenome 조립체는 인간 집단 내에서 빠르게 변이하는 반복 서열과 인간 SV를 가장 가까운 영장류 친척의 SV와 대조한 깊은 진화적 차이를 함께 비추고 있습니다.

### 집단 규모 tandem repeat 동역학(TRCompDB)

**Tandem repeat**는 짧은 서열 모티프가 머리-꼬리 방향으로 연달아 반복되는 DNA 구간으로 단순 미세위성(microsatellite)부터 킬로염기 규모의 가변수 tandem repeat(VNTR)까지 포괄합니다. [Gu et al. 2026, bioRxiv](https://doi.org/10.1101/2024.08.07.607105)는 Human Pangenome Reference Consortium(HPRC)과 Human Genome Structural Variation Consortium(HGSVC)의 집단 규모 롱리드 조립체를 활용해 **TRCompDB**를 구축하고 GRCh38 기준 **비동원체 tandem repeat 442만 개(4.42 million)**(인간 genome의 4.2% 차지, T2T-CHM13에서는 416만 개(4.16 million) 유전자좌)를 목록화했습니다. 기존 방법은 전체 allele 길이만으로 tandem repeat를 점수화해 길이가 같은 두 allele을 동일한 variant로 취급했습니다. 모든 반복 구간 내부의 정확한 **모티프 조성(motif composition)**을 규명함으로써 TRCompDB는 길이 기반 판정 대비 관찰 이형접합성을 **2.4배** 높였으며 상염색체 반복 유전자좌 404만 개(4.04 million)에 걸쳐 유전자좌 특이적 mutation rate를 추정했습니다.

### 유인원 Pan-pangenome에서의 진화적 영향

인간의 구조 변이를 가장 가까운 진화적 친척과 직접 비교하면 큰 재배열이 왜 불균형적으로 큰 기능적 무게를 지니는지 드러납니다. [Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619)는 침팬지 24마리와 보노보 5마리의 haplotype 결정 조립체 58개를 HPRC 인간 genome 47개와 통합해 비교 **Pan-pangenome**을 구축하고 structural variant가 SNV보다 **170–260배 더 높은 확률로** 큰 기능적 영향을 일으킨다는 사실을 밝혔습니다. 마찬가지로 흥미로운 점은 인간 질환과 연관된 tandem repeat 유전자좌가 침팬지에 비해 인간에서 고유하게 확장되어 있다는 사실입니다. 반복 구간이 길어질수록 세대를 거치며 복제 미끄러짐(replication slippage)이 일어나기 쉬워지므로 이러한 인간 특이적 확장은 반복 확장 질환이 세대가 내려갈수록 더 이른 나이에 더 심하게 나타나는 임상적 **표현촉진(anticipation)**의 분자적 토대를 설명하는 데 도움이 됩니다.

복제수를 바꾸는 사건(deletion, 중복, insertion, 다중 allele CNV), 복제수를 유지하는 재배열(역위, 전좌, 복합 SV), 그리고 수백만 개의 다형성 tandem repeat에 걸쳐 대규모 변이는 인간 유전적 조성(genetic architecture)의 큰 비중을 차지합니다. 각 인간 genome은 NAHR, NHEJ, 이동성 유전요소 삽입, FoSTeS, 염색체 산산조각 현상으로 생성된 수천 개의 대체로 희귀한 구조적 재배열을 지닙니다. SV는 genome당 희귀 protein-truncating 사건의 25–29%를 차지하며 SNV gene constraint(pLI와 LOEUF)를 긴밀히 따르는 정화 선택을 받고 점 mutation보다 variant당 기능적 영향이 극적으로 큽니다. 이로써 2부를 마무리하며 한 글자 SNV부터 메가염기 deletion에 이르는 단일 유전자 멘델 variant가 어떻게 발생하고 분리되며 생물학적 기능을 교란하는지 살펴보았습니다. 그러나 흔한 인간 형질과 질환의 대부분은 손상된 유전자 하나만으로 결정되지 않습니다. 3부에서는 수천 개의 variant가 함께 작용해 만들어 내는 다유전자 유전학과 복합 형질로 넘어갑니다.
