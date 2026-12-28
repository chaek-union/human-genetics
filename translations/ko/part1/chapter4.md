# 4장. 단일 참조 서열에서 pangenome까지

T2T-CHM13은 최초로 완성된 gap이 없는 인간 genome이라는 놀라운 성과입니다. 하지만 근본적인 한계가 있습니다. 하나의 genome에서 유래한 서열만 대표한다는 점입니다. 3장에서 살펴보았듯이 이는 CHM13만의 문제가 아니며 *단 하나의 genome*으로는 인간의 유전적 다양성(genetic diversity)을 담아낼 수 없습니다.

이 문제가 왜 중요할까요? 인간은 유전적으로 매우 다양하기 때문입니다. 자신의 genome을 다른 사람의 genome과 비교해 보면 수백만 개의 차이를 발견하게 됩니다. 여기에는 단일 DNA 염기의 작은 변화인 **단일 염기 다형성**(single-nucleotide polymorphism, SNP)뿐 아니라 DNA 구간이 insertion(삽입), deletion(결실), duplication(중복), 재배열(rearrangement)되는 더 큰 변화도 포함됩니다. 이러한 큰 변화를 **structural variant**(SV, DNA 구조가 크게 달라지는 변이)라고 합니다.

단일 reference genome(기준이 되는 참조 유전체)이 문제를 일으키는 이유는 다음과 같습니다.

**약물 반응 문제**: 특정 단백질에 결합해 작용하는 약물을 떠올려 봅시다. 이 단백질을 코딩하는 유전자에는 동아시아 집단에서 흔한 structural variant가 존재하며 작은 insertion이 단백질의 입체 구조를 미세하게 바꾼다고 가정해 봅시다. 사용하는 reference genome에 이 variant가 들어 있지 않다면 이 환자군에서 약물이 다르게 작용하는 이유를 놓칠 수 있습니다.

**진단 문제**: 아프리카 유전적 계통(African ancestry) 환자의 한 유전자 영역에서 큰 deletion이 발견되었다고 가정해 봅시다. 이것이 질환을 일으키는 mutation일까요, 아니면 해당 집단에서 흔한 정상 variant일까요? 소수의 사람만으로 구축한 단일 reference genome으로는 판단하기 어렵지만 다양한 집단을 반영한 pangenome이라면 답을 찾을 수 있습니다.

해결책은 분명합니다. 하나의 reference genome에 의존하지 않고 여러 reference genome을 함께 사용하는 것입니다(**그림4-1**).

![GRCh38과 비교한 네 사람, 참조 서열 네 개 중 가장 비슷한 것과 비교한 같은 네 사람](../assets/figures/ch04_fig01_one_or_many_references.png)

**그림 4-1. 참조 서열이 하나일 때와 여럿일 때.** (a) GRCh38과 비교하면 사람마다 차이(붉은색)가 여러 개 나타납니다. 가는 띠는 단일 염기의 차이, 막대 위의 상자는 삽입된 서열, 점선 상자는 빠진 서열입니다. 오른쪽 숫자는 차이의 수입니다. (b) 네 참조 서열 가운데 가장 비슷한 것과 비교합니다. 참조 서열에 이미 대부분의 차이(남색)가 들어 있어 남는 차이는 하나뿐입니다. 여기서는 모든 차이를 막대 안에 그렸습니다. 사람과 그 차이는 모두 가상의 예입니다.

---

## Pangenome의 개념

**Pangenome**(범유전체)은 한 집단이나 종이 지닌 유전적 변이의 전체 스펙트럼을 포착하기 위해 다양한 개인에게서 얻은 여러 개의 완전하고 고품질인 genome 서열을 모아 둔 집합입니다. 모든 사람의 DNA를 하나의 참조 서열(reference sequence)과 비교하는 대신 서로 다른 유전적 계통을 대표하는 genome 집합과 비교합니다.

**교과서 비유**: 단일 reference genome이 교과서 한 권만 두고 공부하는 것과 같다면 pangenome은 도서관 전체를 활용하는 것과 같습니다. 책마다 같은 개념을 다르게 설명하거나 서로 다른 예시를 담고 있으며 다른 책에는 없는 장이 들어 있기도 합니다. 여러 권을 함께 참고하면 훨씬 온전한 이해에 도달할 수 있습니다(**그림4-2**).

![나란히 놓은 haplotype 3개, 참조 서열 하나에 적은 같은 차이, haplotype마다 경로가 하나씩 있는 그래프](../assets/figures/ch04_fig02_pangenome_graph.png)

**그림 4-2. 나란한 서열에서 그래프로.** (a) 같은 영역의 haplotype 3개입니다. 하늘색은 셋이 모두 같은 부분입니다. Haplotype 2는 염기 하나가 다르고(G) 삽입된 부분(붉은색)이 있습니다. Haplotype 3에는 한 부분(진한 회색)이 없습니다. (b) 참조 서열이 하나이면(여기서는 haplotype 1의 서열) 나머지는 모두 그 서열과 다른 점으로 적어야 합니다. (c) 그래프에서는 공유하는 부분이 한 번만 나타나고 haplotype이 서로 다른 곳에서 경로가 갈라집니다. 색 선 하나가 haplotype 하나의 경로입니다. 선을 왼쪽에서 오른쪽으로 따라가면 그 haplotype의 서열이 나옵니다.

아래 애니메이션은 같은 영역에서 얻은 서열 네 개로 작은 pangenome 그래프를 만드는 과정을 보여 줍니다. 네 서열이 모두 공유하는 염기는 한 구간으로 합쳐지고 경로는 SNP, insertion, deletion 위치에서만 갈라집니다(**그림4-2c**). 각 서열은 그래프 안에서 고유한 경로로 남아 있으므로 그 경로를 따라가면 원래의 염기 서열을 그대로 되찾을 수 있습니다.

<iframe src="../assets/animations/pangenome-graph.html" title="네 개의 서열이 하나의 pangenome 그래프가 되는 과정" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![네 개의 서열이 하나의 pangenome 그래프가 되는 과정](../assets/animations/pangenome-graph.png)

</iframe>

### Human Pangenome Reference Consortium(HPRC)

2023년 **Human Pangenome Reference Consortium**(HPRC)은 최초의 인간 pangenome 초안을 발표했습니다([Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x)). 여기에는 전 세계 유전적 다양성을 대표하도록 신중하게 선정한 **47명**의 완전한 고품질 genome 서열이 담겨 있습니다(**그림4-3a**, **그림4-4a**).

- **아프리카 계통**: 51%(감비아인, 아프리카계 카리브인, 멘데족, 요루바족, 에산족, 마사이족, 아프리카계 미국인)
- **아메리카 집단**: 34%(푸에르토리코인, 콜롬비아인, 페루인)
- **아시아 집단**: 13%(중국인, 베트남인, 펀자브인)
- **유럽 계통**: 2%(아슈케나지 유대인 1명)

인간은 이배체(diploid)이므로 각 염색체를 부모에게서 한 copy씩 물려받습니다. 따라서 이 47명의 genome에서 모계와 부계의 서열을 구분하면 총 94개의 **haplotype**(같은 염색체 copy에 함께 존재하는 allele과 서열의 조합), 즉 서로 구분되는 94개의 haplotype별 genome 서열을 구축할 수 있습니다(**그림4-3b**).

![유전적 계통 네 집단으로 나눈 47명, 한 사람에게서 얻는 haplotype 2개](../assets/figures/ch04_fig03_people_and_haplotypes.png)

**그림 4-3. Pangenome 초안에 참여한 사람들.** (a) 47명을 유전적 계통별로 나누었습니다. 위에서부터 아프리카, 아메리카, 아시아, 유럽 계통입니다. (b) 사람마다 각 염색체를 어머니와 아버지에게서 한 copy씩 받으므로 47명에게서 haplotype 94개를 얻습니다. 작은 염색체 하나가 haplotype 하나이며 색은 (a)의 집단입니다. 수의 출처: [Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x).

![HPRC 초안 pangenome에 포함된 47명의 유전적 다양성과 계통 구성](../assets/figures/Liao2023-Nature-Figure1.png)

**그림 4-4. HPRC pangenome의 유전적 다양성.** 패널 (a)의 principal component analysis(주성분 분석, PCA, 왼쪽)와 집단별 인원수(오른쪽)는 HPRC 표본 47명이 아프리카(51%), 아메리카(34%), 아시아(13%), 유럽(2%) 등 전 세계 주요 유전적 계통을 포괄함을 보여 줍니다. 패널 (b–j)는 94개 haplotype 전반에 걸친 acrocentric chromosome(동원체가 한쪽 끝에 가까이 위치하여 짧은 p arm을 갖는 염색체) 간 정렬, 조립 연속성(assembly contiguity), haplotype 정확도, 반복 서열 유형(repeat class)별 신뢰도, 정렬 coverage를 요약합니다. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

---

## Pangenome이 밝혀낸 사실

인간 pangenome 초안은 인간 유전적 변이의 네 가지 핵심 범주에 대한 우리의 시야를 넓혀 주었습니다(**그림4-5**).

![염기 하나의 변화, structural variant 네 종류, copy 수가 2개에서 4개까지 다른 유전자, 일부 genome에만 있는 서열](../assets/figures/ch04_fig05_classes_of_variation.png)

**그림 4-5. 변이의 네 가지 유형.** (a) Single-nucleotide variant는 염기 하나(테두리)가 바뀐 것입니다. (b) Structural variant는 더 큰 부분이 바뀐 것입니다. 화살표는 구간의 방향이고 보라색은 새로 끼어든 서열입니다. Inversion에서는 한 구간의 방향이 반대입니다. (c) 유전자의 copy 수가 염색체마다 다릅니다. (d) 어떤 서열(초록색, 보라색, 붉은색)은 일부 genome에만 있습니다. 한 줄이 genome 하나이고 회색 줄은 GRCh38입니다. 모두 모식입니다.

### 누락되어 있던 대량의 DNA 서열

HPRC 연구진이 이 47개의 genome을 조립(assembly)했을 때 큰 공백이 드러났습니다. 이들 genome을 통합적으로 분석한 결과 GRCh38 reference genome에는 전혀 포함되지 않은 DNA 서열이 약 **1억 1,900만 염기쌍**(119 million bp, 약 119 Mb)이나 확인되었습니다(**그림4-6a**). 단일 reference genome이 보여 주던 것보다 대략 **4% 더 많은 DNA**입니다.

이렇게 "누락되어 있던" DNA는 쓸모없는 서열이 아니며 다음 요소를 포함합니다.
- **유전자 서열**: GRCh38에서 빠져 있던 완전한 유전자
- **조절 영역**(regulatory region): 유전자가 언제 어디서 켜질지 제어하는 DNA(**그림4-6b**)
- **Structural variant**: 큰 규모의 insertion, deletion, 재배열

새롭게 드러난 서열 가운데 약 **9,000만 염기쌍**(90 million bp)은 structural variant에서 비롯됩니다. 같은 서열 위의 단일 염기 차이만이 아니라 DNA 구조 자체가 사람마다 다른 영역입니다.

![GRCh38의 길이와 비교한 119 Mb의 추가 서열, 유전자와 조절 영역이 들어 있는 삽입 서열](../assets/figures/ch04_fig06_missing_sequence.png)

**그림 4-6. GRCh38에 없는 서열.** (a) 추가된 서열을 GRCh38 끝에 축척대로 붙이고 확대했습니다. 실제로는 genome의 여러 곳에 흩어져 있습니다. (b) GRCh38에 없는 서열(분홍색, 보라색, 금색 부분)의 예입니다. 유전자(금색 exon)와 이 유전자를 제어하는 조절 영역(보라색)이 들어 있습니다. 꺾인 화살표는 유전자가 시작하는 곳입니다. 값의 출처: [Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x).

### 개인마다 다른 유전자 copy number

가장 중요한 발견 중 하나는 개인 간에 차이가 나는 **1,115개의 유전자 중복**(gene duplication)을 찾아낸 것입니다. 어떤 사람은 특정 유전자를 여러 카피 지니는 반면 다른 사람은 1–2카피만 지닙니다(**그림4-7b–c**).

![HPRC pangenome 전반의 유전자 copy-number variation과 집단별 유전자 중복 양상](../assets/figures/Liao2023-Nature-Figure2.png)

**그림 4-7. Pangenome에서의 유전자 copy-number variation.** 패널 (b)에서 대부분의 유전자는 1–2카피로 존재하지만 일부 유전자는 특정 개인에서 20카피 이상에 이릅니다. 패널 (c)에서는 집단마다 뚜렷하게 다른 유전자 중복 양상이 나타나며 각 막대는 유전적 계통에 따라 색을 구분한 개별 genome을 나타냅니다. AMR(아메리카, 빨간색), AFR(아프리카, 파란색), EAS(동아시아, 초록색), SAS(남아시아, 보라색), CHM13(주황색)의 비교는 단일 reference genome에서는 보이지 않던 copy number 다양성을 드러냅니다. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

**Copy number가 왜 중요할까요?** 유전자 카피 수(copy number)가 많으면 일반적으로 해당 유전자의 발현량이나 단백질 산물(protein product)의 양도 늘어날 수 있습니다. 이는 다음과 같은 생물학적 특성에 영향을 미칩니다.

**전분 소화**: *AMY1* 유전자는 전분을 분해하는 효소를 만듭니다. 선조가 전분이 풍부한 식단을 섭취해 온 사람들은 *AMY1* 카피를 더 많이(15카피 이상을 지니기도 함) 보유하는 경향이 있어 전분을 효율적으로 소화합니다(**그림4-8a**). 역사적으로 전분 섭취가 적었던 집단 출신은 2–4카피만 지닐 수 있습니다.

**면역 반응**(immune response): 많은 면역계 유전자가 **copy-number variation**(유전자 카피 수 변이)을 보입니다. 카피 수가 많으면 특정 감염에 대한 방어력이 높아질 수 있고 카피 수가 적으면 자가면역질환(autoimmune disease) 위험이 낮아질 수 있습니다.

**약물 대사**(drug metabolism): 약물을 분해하는 유전자도 copy number가 다를 수 있습니다. 이는 체내에서 약물이 얼마나 빨리 제거되는지에 영향을 미치므로(**그림4-8b**) 적정 용량을 결정하는 데 매우 중요합니다.

![아밀레이스 유전자가 3 copy와 12 copy인 두 사람과 전분을 자르는 효소, 유전자가 1, 2, 4 copy일 때 혈액 속 약물의 양](../assets/figures/ch04_fig08_effect_of_copy_number.png)

**그림 4-8. 유전자 copy 수가 다르면 달라지는 것.** (a) *AMY1*(금색 화살표)이 두 염색체를 합해 3 copy 있는 사람과 12 copy 있는 사람입니다. Copy가 많으면 효소(초록색)가 많이 만들어지고 전분(노란색 사슬)이 더 잘게 잘립니다. 효소는 유전자 copy 하나에 하나씩 그렸습니다. (b) 약물을 분해하는 유전자의 copy가 많으면 약물이 혈액에서 더 빨리 사라집니다. 그러면 약효가 나타나는 범위(음영) 아래로 더 일찍 떨어집니다. 곡선은 분해 속도가 copy 수에 비례하는 예를 계산한 것입니다.

단일 reference genome만으로는 모든 사람이 같은 수의 유전자 카피를 지닌 것처럼 단순화되어 개인 간 copy number 다양성을 충분히 표현하기 어렵습니다. Pangenome은 실제 생물학이 훨씬 더 복잡함을 보여 줍니다.

### Structural variant 검출 성능의 향상

Structural variant는 DNA 구조의 큰 변화를 뜻합니다.
- **Deletion**(결실): DNA 구간이 빠져 있는 변화
- **Insertion**(삽입): 여분의 DNA가 끼어든 변화
- **Duplication**(중복): 한 영역이 한 번 이상 복제된 변화
- **Inversion**: DNA 구간이 반대 방향으로 뒤집힌 변화

이 변화들이 중요한 이유는 다음과 같습니다.
- **단일 염기 변화와 더불어 많은 질환이 structural variant에서 비롯됩니다**
- **Structural variant는 모든 SNP를 합친 것보다 더 많은 DNA 염기에 영향을 미칩니다**
- **단일 참조 서열만으로는 검출하기가 훨씬 어렵습니다**

Pangenome은 structural variant 검출 성능을 획기적으로 높여 줍니다.
- Small variant(SNP 및 작은 insertion/deletion)를 판별할 때 **오류가 34% 감소합니다**(**그림4-9a**)
- GRCh38만 사용할 때보다 haplotype당 **structural variant 검출 수가 104% 증가해** 약 두 배에 이릅니다(**그림4-9b**)

왜 이렇게 큰 향상이 나타날까요? 어떤 사람의 DNA를 여러 참조 서열과 비교하면 정확한 짝을 찾을 가능성이 커집니다. 그 사람의 집단에서 흔한 structural variant라면 이미 94개 haplotype 중 하나에 포함되어 있을 가능성이 높습니다(**그림4-9c**).

![Small variant의 오류 수, 찾아낸 structural variant 수, GRCh38에는 없고 pangenome의 일부 haplotype에는 있는 insertion](../assets/figures/ch04_fig09_better_detection.png)

**그림 4-9. Pangenome으로 높아진 검출 성능.** (a, b) GRCh38을 썼을 때의 수를 100으로 놓았습니다. Pangenome을 쓰면 small variant의 오류가 34% 줄고 haplotype당 structural variant가 104% 더 많이 나옵니다([Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x)). (c) 한 사람에게 insertion(붉은색)이 있습니다. GRCh38에는 없지만 pangenome의 일부 haplotype에는 들어 있습니다. 나머지 색은 haplotype을 구분할 뿐이며 집단을 뜻하지 않습니다. 이 예는 가상입니다.

아래 애니메이션은 참조 서열에는 없는 insertion을 지닌 사람의 숏리드(short-read)가 정렬되는 과정을 따라갑니다. 단일 참조 서열에서는 insertion 내부에서 나온 read가 갈 곳을 찾지 못하고 경계에 걸친 read도 일부만 일치합니다. 같은 insertion을 지닌 haplotype이 그래프에 분기를 추가하면 바로 그 read들이 분기를 따라 끝에서 끝까지 깔끔하게 정렬됩니다.

<iframe src="../assets/animations/reads-on-graph.html" title="단일 참조 서열에서 자리를 못 찾던 read가 pangenome 그래프에 정렬되는 과정" loading="lazy" style="display:block;width:100%;height:560px;margin:1.5em 0 1em;border:0">

![단일 참조 서열에서 자리를 못 찾던 read가 pangenome 그래프에 정렬되는 과정](../assets/animations/reads-on-graph.png)

</iframe>

---

## Pangenome 구축 방법

47명의 고품질 genome을 구축하기 위해 T2T-CHM13에 쓰인 것과 동일한 핵심 기술들이 투입되었습니다.

### 핵심 기술

- **PacBio HiFi 시퀀싱**(sequencing): 길고 정확한 롱리드(long-read, ~20 kb)
- **Oxford Nanopore 시퀀싱**: **ultra-long read**(100 kb를 넘는 매우 긴 DNA 서열을 포함하는 read, >100 kb)
- **부모의 Illumina 시퀀싱**: 어느 서열이 어머니에게서 왔고 어느 서열이 아버지에게서 왔는지 알려 주는 짧고 매우 정확한 숏리드(**그림4-10a**)
- **Hi-C**: DNA가 3D 공간에서 접히는 구조를 파악하는 기법으로 여기서는 두 haplotype이 정확하게 분리되었는지 검증하는 데 쓰입니다(**그림4-10c**)

### 핵심 과제: Phasing

염색체 두 copy가 거의 동일한 CHM13과 달리 이 47명은 일반적인 이배체 인간 genome이므로 각 염색체의 서로 다른 두 버전을 지닙니다. 따라서 조립 과정은 다음 세 가지를 달성해야 합니다.

1. **두 haplotype의 분리**: 모계 염색체와 부계 염색체를 정확히 구분해야 합니다
2. **정확도 유지**: 각 haplotype이 정확하게 조립되도록 해야 합니다
3. **Structural variant의 구조와 위치 규명**: 큰 insertion, deletion, 재배열을 정확한 위치에 배치해야 합니다

HPRC는 **phased assembly**(haplotype별로 분리된 genome assembly)를 달성해 개인마다 두 haplotype을 성공적으로 구분했습니다(**그림4-10b**). 품질 또한 인상적이어서 대부분의 공백이 동원체(centromere)와 리보솜 DNA 배열(ribosomal DNA array, rDNA 배열) 같은 반복성이 매우 높은 영역에만 남을 정도로 T2T-CHM13에 육박하는 완성도를 보입니다.

![표지가 있는 부모의 숏리드, 이 표지로 나눈 자녀의 롱리드, 맞는 조립과 틀린 조립의 Hi-C 접촉](../assets/figures/ch04_fig10_phasing.png)

**그림 4-10. 두 haplotype을 나누는 방법.** (a) 부모의 숏리드를 비교하면 부모 중 한 사람에게만 있는 짧은 서열(표지)을 알 수 있습니다. (b) 자녀의 롱리드에 어머니의 표지(파란색)가 있으면 어머니에게서 받은 copy에서 나온 read입니다. 금색 표지는 아버지의 것입니다. 이렇게 나눈 read를 따로 조립하면 haplotype이 하나씩 완성됩니다. (c) Hi-C는 세포핵 안에서 가까이 있는 부분을 찾습니다. 이런 접촉(선)은 대부분 한 염색체 copy 안에서 일어납니다. 두 copy 사이의 접촉(붉은색)이 많으면 서로 다른 copy를 잘못 이은 것입니다. 모두 모식입니다.

아래 애니메이션은 phasing(각 allele이 어느 상동염색체 copy에 함께 존재하는지 결정하는 과정)의 원리를 보여 줍니다. 염색체 두 copy에서 나온 롱리드는 처음에 뒤섞여 있습니다. 두 read가 겹치는 구간에서 두 copy 간 차이가 나는 위치의 염기가 같으면 같은 염색체에, 다르면 다른 상동염색체 copy에 배치합니다. 이 비교를 반복하면 read를 각각의 haplotype에 해당하는 두 집합으로 깔끔하게 분류할 수 있습니다.

<iframe src="../assets/animations/phasing-reads.html" title="롱리드가 두 haplotype으로 분류되는 과정" loading="lazy" style="display:block;width:100%;height:510px;margin:1.5em 0 1em;border:0">

![롱리드가 두 haplotype으로 분류되는 과정](../assets/animations/phasing-reads.png)

</iframe>

---

## 실제 파급 효과와 중요성

### 임상 진단

**이전(단일 reference genome)**: 아프리카 유전적 계통 환자의 한 유전자에서 50 kb deletion이 발견된 교육용 사례를 가정해 봅시다(**그림4-11a**). GRCh38과 다르다는 이유만으로 임상 보고서가 이 deletion을 "likely pathogenic(병원성 가능성 높음)"으로 표시하는 상황이 생길 수 있습니다(**그림4-11b**).

**Pangenome 적용 후**: Pangenome의 아프리카 haplotype 가운데 30%에서 동일한 deletion이 확인됩니다. 이에 따라 "아프리카 집단에서 흔한 benign variant(질환을 유발하지 않는 것으로 분류됨)"로 재분류됩니다. 이 사례는 다양한 참조 서열이 **참조 편향**(reference bias)을 직접 바로잡아 환자의 불필요한 불안과 침습적 검사(invasive testing)를 줄여 줌을 보여 줍니다(**그림4-11c**).

![유전자 안에 deletion이 있는 환자, GRCh38과 비교한 결과, pangenome의 haplotype 10개와 비교한 결과](../assets/figures/ch04_fig11_deletion_in_the_clinic.png)

**그림 4-11. Deletion 하나에 대한 두 가지 해석.** 가상의 사례입니다. (a) 환자의 한 유전자 안에서 50 kb(붉은 점선 상자)가 빠져 있습니다. Deletion이 있는 copy만 그렸습니다. (b) GRCh38에는 이 deletion이 없으므로 드문 변화로 보이고 병원성 가능성이 높다고 보고됩니다. (c) Pangenome에서는 아프리카 haplotype의 30%에 같은 deletion이 있습니다. 건강한 사람에게 이렇게 흔한 deletion이 드문 질환을 일으킬 가능성은 낮으므로 benign으로 보고됩니다.

### 신약 개발

제약회사는 다양한 집단을 대상으로 신약을 시험하지만 결과 분석에는 단일 reference genome을 사용하는 경우가 많습니다. 참조 서열에 없는 structural variant 때문에 특정 집단에서 약물 효과가 달라지더라도(**그림4-12a**) 그 variant를 놓칠 수 있습니다(**그림4-12b**). Pangenome은 이러한 유전적 요인을 파악하는 데 도움을 주며 다음으로 이어집니다.
- 집단별로 더 정확한 투약 용량 권고
- 일부 환자에서 부작용이 나타나는 원인 규명
- 치료 효과를 가장 크게 얻을 환자군 선별

![삽입된 부분이 있는 단백질과 없는 단백질 중 한쪽에만 맞는 약물, insertion 유무로 나눈 환자](../assets/figures/ch04_fig12_insertion_and_drug.png)

**그림 4-12. 약물의 효과를 바꾸는 insertion.** (a) Insertion(보라색) 때문에 단백질에 새 부분이 생깁니다. 이 부분이 오목한 결합 자리를 채워 약물(붉은색)이 더는 들어맞지 않습니다. (b) 같은 환자 24명을 두 번 그렸습니다. 초록색은 약이 듣는 환자이고 회색은 듣지 않는 환자입니다. Insertion을 모르면 반응의 차이가 우연처럼 보입니다. Insertion 유무로 환자를 나누면 이유가 드러납니다. 가상의 예이며 실제 환자의 차이가 이렇게 뚜렷한 경우는 드뭅니다.

### 질환 연구

Structural variant와 연관된 많은 질환은 단일 reference genome만으로 연구하기 어려웠습니다.
- **자폐스펙트럼장애**(autism spectrum disorder): 일부 사례에서 duplication이나 deletion 같은 structural variant가 질환 위험과 연관됩니다
- **조현병**(schizophrenia): Copy-number variant와 연관되어 있습니다
- **심혈관 질환**(cardiovascular disease): 일부 유형은 지질 대사(lipid metabolism) 유전자의 structural variant와 연결됩니다

Pangenome이 이러한 variant의 검출 성능을 끌어올리면서 질환의 원인 규명과 치료법 탐색이 빨라지고 있습니다.

---

## 현재의 한계와 향후 과제

2023년 pangenome 초안은 큰 진전이지만 아직 완전히 끝난 것은 아닙니다.

### 남아 있는 난제

**가장 반복성이 높은 영역**(genome의 약 4.4%, **그림4-13a**):
- 동원체 위성 반복 서열 배열(centromeric satellite array)
- 리보솜 DNA 배열(ribosomal DNA array)
- 일부 이질염색질 영역(heterochromatic region)

이 영역들은 개인 간 변동이 극심해 여전히 정렬하고 비교하기가 어렵습니다. 이는 기술의 실패가 아니라 이 영역들이 지닌 본래의 생물학적 복잡성을 반영합니다.

### 향후 확장 계획

HPRC의 장기 목표는 전 세계 다양한 집단에서 **350명**을 시퀀싱해 **700개의 haplotype**을 구축하는 것입니다. 이렇게 확장된 pangenome은 다음과 같은 변화를 가져옵니다.

- **더 많은 rare variant 포괄**: 집단 내부의 유전적 다양성을 더 촘촘하게 반영합니다(**그림4-13b**)
- **충분히 대표되지 못한 집단 포함**: 기존 유전 데이터베이스는 유럽 계통에 치우쳐 있으며 확장을 통해 형평성이 개선됩니다
- **세밀한 수준의 연구 가능**: 집단 및 세부 아집단 차원에서 변이 양상을 이해할 수 있습니다

![동원체, 리보솜 DNA, 이질염색질을 표시한 염색체 24개, haplotype 94개와 700개에 어떤 variant가 들어 있을 확률](../assets/figures/ch04_fig13_what_is_left.png)

**그림 4-13. 앞으로 남은 일.** (a) 아직 비교하기 어려운 영역입니다. 남색은 동원체, 금색은 리보솜 DNA, 보라색은 이질염색질입니다. 이질염색질은 가장 큰 네 곳만 표시했습니다. 위치는 근삿값이며 동원체의 폭은 축척대로 그리지 않았습니다. (b) Variant의 빈도에 따라 haplotype 가운데 하나 이상이 그 variant를 지닐 확률입니다. 가로축의 눈금 한 칸은 10배 차이입니다. 빈도가 *p*이고 haplotype이 *n*개이면 확률은 1 − (1 − *p*)ⁿ입니다. 한 집단에서 haplotype을 무작위로 뽑았다고 가정했습니다.

아울러 인간 외의 다른 생물종에서도 pangenome 구축이 진행 중입니다.
- **농작물**(밀, 벼, 옥수수): 품종 개량과 병 저항성(disease resistance) 이해에 활용합니다
- **가축**(소, 돼지, 닭): 축산 형질 개량에 활용합니다
- **모델 생물**(model organism, 생쥐, 초파리): 의생명 연구에 활용합니다

---

## 2026년의 도약: 집단 규모 및 종간 pangenome

2026년에 이르러 인간 pangenome 연구는 47명 규모의 개념 검증(proof of concept) 단계를 넘어 세 가지 상호 보완적인 축으로 확장되었습니다. 조립 규모를 천 명 이상으로 넓히고 임상 분석이 까다로운 genome 영역의 조립 완성도를 끌어올리며 변이 그래프를 인류와 가장 가까운 영장류까지 확장한 것입니다.

### 집단 규모 확장: 1000 Chinese Pangenome

2023년 HPRC 초안 이후 핵심 질문 중 하나는 표본 크기가 수십 개 genome을 넘어설 때 얼마나 많은 인간 서열 다양성이 여전히 숨어 있는지였습니다. **1000 Chinese Pangenome**(1KCP) 프로젝트는 **pangenome 정보를 활용한 genome 조립**(pangenome-informed genome assembly, PIGA) 기법으로 이배체 genome assembly 기반 pangenome 규모를 **1,116개의 이배체 genome assembly**(2,232개의 반수체[haploid] genome, **그림4-14a**)로 끌어올려 이 질문에 답했습니다([Wang et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10315-y)). 이들 assembly는 GRCh38과 T2T-CHM13 모두에 존재하지 않는 **405.3 Mb**의 비참조 서열(non-reference sequence)을 포함하는 **3.74 Gb** 규모의 pangenome 그래프를 구성하며(**그림4-14b**) 여기에는 초기 HPRC 및 중국 pangenome 컨소시엄 그래프에도 없던 277.5 Mb가 포함됩니다. 기능 유전체학(functional genomics) 관점에서 더욱 중요한 성과로 1KCP는 이러한 비참조 서열 내부에 직접 자리 잡은 약 **86만 개**(0.86 million)의 **nested variant**(비참조 서열 내부에 존재하는 variant)를 발굴했습니다(**그림4-14c**). 또한 pan-variant(기존 참조 서열과 pangenome 비참조 서열 내 variant를 포괄) *cis*-eQTL(인접한 유전자의 발현량과 통계적으로 연관되는 genome 위치, **그림4-14d**) 신호와 BioBank Japan의 전장 유전체 연관 분석(genome-wide association study, GWAS) 신호 사이에서 colocalization(두 연관 신호가 동일한 원인 variant를 공유하는지 통계적으로 평가하는 분석)을 확인해 이전에는 보이지 않던 집단 서열 변이를 유전자 발현과 복합 형질의 생물학적 기전에 직접 연결했습니다.

![세 자료의 haplotype 수, 참조 서열에 없는 서열의 길이, 새로운 서열 안에 있는 variant, 유전형에 따른 유전자 발현](../assets/figures/ch04_fig14_population_scale.png)

**그림 4-14. 1000 Chinese Pangenome.** (a) 점 하나가 haplotype 하나입니다. HPRC의 목표는 700개입니다. (b) 그래프의 붉은 부분은 GRCh38과 T2T-CHM13에 모두 없는 서열입니다. 확대한 막대는 이 서열을 이전 그래프에도 없던 것(진한 붉은색)과 이전 그래프에는 있던 것(연한 붉은색)으로 나눕니다. (c) Nested variant는 참조 서열에 없는 서열(붉은색) 안에 있습니다. 참조 서열만으로는 볼 수 없습니다. (d) Variant와 가까운 유전자의 발현이 연관될 수 있습니다. 점 하나가 한 사람이고 검은 선은 평균이며 모의실험 자료입니다. (a)와 (b)의 값 출처: [Wang et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10315-y).

### 임상적으로 중요한 영역의 준완전한 재구성: 일본인 pangenome

집단 표본 확대와 나란히 의학적으로 복잡한 genome 영역의 롱리드 조립 품질도 비약적으로 높아졌습니다. **일본인 준완전 pangenome** 연구는 PacBio HiFi read, Oxford Nanopore ultra-long read(>100 kb), Omni-C 염색질 입체 구조(chromatin conformation) 데이터를 결합해 **20개의 준완전 일본인 haplotype**을 조립했으며 contig NG50 100 Mb 이상과 염기 정확도 QV 60 초과를 달성했습니다([Suzuki et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-73461-x)). 이러한 조립 연속성의 비약적 향상 덕분에 **30개의 의학적으로 중요한 복잡 영역**의 완전 재구성률이 HPRC 1차 연도(Year-1) assembly의 **52.8**%에서 **91.2**%로 상승했습니다(**그림4-15a**). 임상적으로는 새로운 면역 수용체(immune receptor) *KIR* haplotype, 척수성 근위축증(spinal muscular atrophy, SMA)과 관련된 3카피 *SMN1*/*SMN2* haplotype(**그림4-15b**), 그리고 숏리드 진단 파이프라인에서 정확한 분석을 어렵게 만드는 서로 다른 locus 간 gene conversion(interlocus gene conversion, 상동 서열 사이에서 한쪽 서열 정보가 다른 쪽으로 비상호적으로 전달되는 현상) 사건을 정밀하게 규명했습니다(**그림4-15c**).

![두 연구에서 완전하게 재구성한 복잡 영역의 비율, 유전자가 2개와 3개인 SMN haplotype, SMN2로 복사된 SMN1의 일부](../assets/figures/ch04_fig15_medical_regions.png)

**그림 4-15. 의학적으로 중요한 복잡 영역.** (a) 의학적으로 중요한 복잡 영역 30개를 완전하게 재구성한 비율입니다([Suzuki et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-73461-x)). (b) *SMN1*과 *SMN2*가 하나씩 있는 haplotype과 유전자가 3개인 haplotype의 두 가지 예입니다. 두 유전자는 서열이 거의 같아서 숏리드로는 수를 정확히 세기 어렵습니다. (c) Gene conversion에서는 한 유전자의 일부가 다른 유전자로 복사됩니다. 여기서는 *SMN2*가 *SMN1*의 일부를 받고 *SMN1*은 그대로입니다. 위쪽 줄은 일어나기 전, 아래쪽 줄은 일어난 뒤입니다. 복사된 부분의 크기와 위치는 모식입니다.

### 진화적 맥락: 대형 유인원 pan-pangenome

Pangenome 그래프는 인간의 유전적 다양성과 영장류 진화를 잇는 다리 역할도 시작했습니다. 비교 **대형 유인원 pan-pangenome** 연구는 HPRC 인간 genome 47개와 함께 침팬지 24마리와 보노보 5마리에서 얻은 **58개의 haplotype-resolved assembly**(개별 haplotype을 구분해 구축한 assembly)를 통합했습니다(**그림4-16a**)([Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619)). 공유 변이 그래프 안에서 분석한 결과 structural variant는 single-nucleotide variant(SNV)보다 큰 기능적 영향을 지닐 가능성이 **170–260배 더 높았으며**(**그림4-16b**) 인간의 신경계 및 발달 질환과 연관된 tandem repeat 영역에서는 침팬지에 비해 인간 진화 계통에서 특이적인 반복 서열 확장이 관찰되었습니다(**그림4-16c**). 이처럼 종을 넘나들어 다중 haplotype 그래프를 비교하면 어느 구조적 차이가 benign polymorphism에 해당하는지, 어느 차이가 진화 계통 특이적(lineage-specific)으로 새롭게 나타난 genome 특성이나 취약성을 반영하는지 정확히 짚어 낼 수 있습니다.

![사람, 침팬지, 보노보의 haplotype 수, structural variant가 큰 영향을 줄 상대적 가능성, 사람에게서 더 긴 반복 서열](../assets/figures/ch04_fig16_great_apes.png)

**그림 4-16. 세 종을 담은 그래프.** (a) 그래프에 들어 있는 세 종과 서로의 관계입니다. 작은 막대 하나가 haplotype 하나입니다. 가지의 길이는 시간을 나타내지 않습니다. (b) Structural variant가 유전자에 큰 영향을 줄 가능성은 염기 하나가 바뀐 variant의 170–260배입니다. 빗금은 두 값 사이의 범위입니다. (c) 사람에게서 더 긴 tandem repeat(화살표)의 예를 모식으로 그렸습니다. 회색 상자는 반복 서열의 양옆 서열입니다. 값의 출처: [Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619).

---

## Reference genome의 진화 비교

단일 모자이크 선형 참조 서열에서 집단 규모 pangenome 그래프로 이어지는 발전은 완전한 염색체 구조와 전 세계 다양성을 함께 담아내려는 지속적인 노력의 결과입니다(**표4-1**).

**표 4-1. 단일 선형 assembly에서 집단 규모 pangenome까지 인간 reference genome의 진화.**

| **참조 서열** | **연도** | **Genome coverage(포괄 범위)** | **핵심 성과** | **주요 한계** |
|---------------|----------|--------------|---------------------|---------------------|
| **GRCh38** | 2013 | ~95% | 가장 널리 쓰이는 참조 서열; 임상 및 연구 유전체학 표준 확립 | 약 151 Mb의 공백; 여러 개인의 genome 서열을 조합한 모자이크 구조(약 73%가 아프리카계 미국인 한 명 유래)로 인한 다양한 집단에서의 참조 편향 |
| **T2T-CHM13** | 2022 | 100% | 최초의 완전한 genome; 공백 없이 모든 동원체, 텔로미어(telomere), rDNA 배열 규명 | 하나의 genome에서 유래한 서열로 인간 다양성 미반영 |
| **HPRC Pangenome(초안)** | 2023 | Haplotype당 >99% | 다양한 집단의 94개 haplotype; structural variant 포착 및 참조 편향 완화 | 반복성이 매우 높은 영역에 일부 공백 잔존; 47명 규모(목표 350명) |
| **집단 규모 pangenome(1KCP, 일본인 준완전)** | 2026 | Haplotype당 >99%, 의학적으로 중요한 30개 복잡 영역의 완전 재구성률 91.2% | 1,116개 이배체 genome assembly로 확장(3.74 Gb, 비참조 서열 405.3 Mb, nested variant 86만 개[0.86 million]) 및 복합 *KIR*, *SMN1*/*SMN2* haplotype 규명 | 그래프 간 좌표 정합(cross-graph coordinate harmonization)과 임상 파이프라인 도입이 진행 중 |
| **HPRC Pangenome(확장판)** | ~2026–2027 | Haplotype당 >99% | 700개 haplotype; 포괄적인 전 세계 다양성 반영 및 임상용 도구 개선 | 가장 반복성이 높은 영역은 여전히 비교 난이도가 높음 |

---

## 앞으로의 방향: 단일 참조에서 맞춤형 자원으로의 전환

유전체학의 미래는 *단 하나의* 참조 서열을 고르는 데 있지 않고 연구 질문에 *알맞은* 참조 서열들을 선택해 쓰는 데 있습니다.

**Genome 구조 연구**: 공백 없이 전체 구조를 보여 주는 T2T-CHM13이 이상적입니다.

**임상 진단**: Pangenome은 참조 편향으로 인한 위양성(false positive)을 줄이고 여러 집단에 걸친 variant 해석 정확도를 높입니다.

**집단유전학**(population genetics): Pangenome은 단일 참조 서열에서는 보이지 않던 변이 양상을 드러냅니다.

**진화 연구**: 인간 pangenome을 다른 영장류의 pangenome과 비교하면 인간을 고유하게 만드는 유전적 특징을 파악할 수 있습니다.

목적에 따라 서로 다른 지도를 꺼내 쓰는 상황과 같습니다.
- **정밀 시가지 지도**(T2T-CHM13): 모든 거리와 건물, 주요 지형지물을 빠짐없이 보여 주는 완전한 구조 지도입니다
- **여러 지도를 묶은 지도책**(pangenome): 도시마다 어떻게 다른지 비교해 다양성을 보여 줍니다
- **역사 지도 모음**: 시간의 흐름에 따라 구조가 어떻게 바뀌어 왔는지(진화) 보여 줍니다

---

## 이 변화의 의의

유전학과 관련된 연구나 의학 분야로 나아간다면 이러한 참조 자원을 이해하는 일이 필수적입니다.

**연구자에게**: Pangenome을 활용하면 다양한 집단 전반에서 유전적 변이, 질환 연관성, 형질 진화(trait evolution)를 훨씬 정확하게 연구할 수 있습니다.

**임상의에게**: Genome 시퀀싱이 의료 현장의 일상 검사가 되어 가는 지금, 다양성을 반영한 참조 서열을 사용하면 유럽 계통 코호트(cohort)에 치우치지 않고 모든 유전적 계통의 환자에게 정확한 진단과 맞춤 치료를 제공할 수 있습니다.

**형평성 측면에서**: 다양한 참조 서열은 유전체 의학(genomic medicine)의 혜택이 모두에게 돌아가도록 돕습니다. 역사적으로 유전학 연구는 유럽 계통 집단에 집중되어 다른 집단이 받는 유전체 의료의 질에 격차를 낳았습니다. Pangenome은 이러한 불균형을 바로잡는 중요한 발걸음입니다.

**인류 이해 측면에서**: 임상 의학을 넘어 pangenome은 인류가 공통된 유전체 설계도를 공유하면서도 서로 다른 환경과 진화사를 거치며 어떻게 다양해졌는지 보여 줍니다.

---

## 핵심 정리: 하나의 지도에서 여러 지도로의 전환

단일 선형 참조 서열에서 pangenome 변이 그래프로의 전환은 유전학이 인간 genome을 표현하는 방식의 영구적인 변화를 뜻합니다. GRCh38은 약 151 Mb의 공백과 유전적 계통에 따른 참조 편향이라는 한계에도 공통 좌표 골격을 확립했고 T2T-CHM13은 상염색체와 X 염색체를 포함한 인간 염색체의 공백 없는 최초 구조 지도를 완성했지만 여전히 하나의 genome에서 유래한 서열에 머물렀습니다. 2023년 HPRC 초안 pangenome은 다중 haplotype 정렬의 실질적 가치를 입증했습니다. 다양한 47명의 phasing을 통해 구분한 haplotype 94개를 통합해 GRCh38에 없던 약 119 Mb의 서열(그중 structural variant에서 약 90 Mb)과 개인마다 copy number가 다른 유전자 중복 1,115개를 발굴했고 small variant calling 오류를 34% 줄이는 동시에 haplotype당 structural variant 검출을 104% 늘렸으며 흔한 집단 특이 variant가 병원성으로 오분류되는 일을 막았습니다.

여기에 1,116개 genome assembly 규모의 1000 Chinese Pangenome, 준완전 일본인 haplotype, 비교 대형 유인원 pan-pangenome 같은 2026년 집단 규모 자원들이 350명(700개 haplotype)을 향해 확장 중인 HPRC 카탈로그에 합류하면서 참조 genome 연구는 완전한 염색체 구조를 재구성하는 데서 나아가 전 세계 인류의 유전적 다양성을 더욱 폭넓게 반영하는 방향으로 발전하고 있습니다. 하지만 이토록 많은 haplotype을 읽고 조립할 수 있었던 것은 DNA 시퀀싱 장비 자체가 속도와 비용 면에서 백만 배에 달하는 혁신을 겪었기 때문입니다. 바로 그 기술 혁명을 5장에서 살펴봅니다.