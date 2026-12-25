# 4장. 단일 참조 서열에서 pangenome까지

T2T-CHM13은 최초로 완성된 gap이 없는 인간 genome이라는 놀라운 성과입니다. 하지만 근본적인 한계가 있습니다. 하나의 genome에서 유래한 서열만 대표한다는 점입니다. 3장에서 살펴보았듯이 이는 CHM13만의 문제가 아니며 *단 하나의 genome*으로는 인간의 유전적 다양성(genetic diversity)을 담아낼 수 없습니다.

이 문제가 왜 중요할까요? 인간은 유전적으로 매우 다양하기 때문입니다. 자신의 genome을 다른 사람의 genome과 비교해 보면 수백만 개의 차이를 발견하게 됩니다. 여기에는 단일 DNA 염기의 작은 변화인 **단일 염기 다형성**(single-nucleotide polymorphism, SNP)뿐 아니라 DNA 구간이 insertion(삽입), deletion(결실), duplication(중복), 재배열(rearrangement)되는 더 큰 변화도 포함됩니다. 이러한 큰 변화를 **structural variant**(SV, DNA 구조가 크게 달라지는 변이)라고 합니다.

단일 reference genome(기준이 되는 참조 유전체)이 문제를 일으키는 이유는 다음과 같습니다.

**약물 반응 문제**: 특정 단백질에 결합해 작용하는 약물을 떠올려 봅시다. 이 단백질을 코딩하는 유전자에는 동아시아 집단에서 흔한 structural variant가 존재하며 작은 insertion이 단백질의 입체 구조를 미세하게 바꾼다고 가정해 봅시다. 사용하는 reference genome에 이 variant가 들어 있지 않다면 이 환자군에서 약물이 다르게 작용하는 이유를 놓칠 수 있습니다.

**진단 문제**: 아프리카 유전적 계통(African ancestry) 환자의 한 유전자 영역에서 큰 deletion이 발견되었다고 가정해 봅시다. 이것이 질환을 일으키는 mutation일까요, 아니면 해당 집단에서 흔한 정상 variant일까요? 소수의 사람만으로 구축한 단일 reference genome으로는 판단하기 어렵지만 다양한 집단을 반영한 pangenome이라면 답을 찾을 수 있습니다.

해결책은 분명합니다. 하나의 reference genome에 의존하지 않고 여러 reference genome을 함께 사용하는 것입니다(**그림4-1**).

![다양한 genome을 단일 선형 참조 서열과 다중 haplotype pangenome에 각각 정렬한 비교](../assets/figures/ch04_fig01_single_vs_multiple_reference.png)

**그림 4-1. 단일 reference genome만으로 충분하지 않은 이유.** (a) 다양한 개인의 genome을 단일 선형 참조 서열(single linear reference, GRCh38)에 정렬(alignment)하면 집단에서 관찰되는 variant가 불일치(mismatch), 정렬되지 않는 deletion 공백, 위치를 잡지 못한 insertion으로 나타납니다. (b) Pangenome이 다양한 유전적 계통(genetic ancestry)을 반영한 여러 참조 haplotype(94개 HPRC haplotype 가운데 대표 haplotype A–D 4개를 모식도로 표시)을 제공하면 각 개인의 서열이 잘 맞는 참조 서열에 높은 일치도로 정렬되어 개인 특이적인 작은 variant를 나타내는 private variant 표시만 남습니다.

---

## Pangenome의 개념

**Pangenome**(범유전체)은 한 집단이나 종이 지닌 유전적 변이의 전체 스펙트럼을 포착하기 위해 다양한 개인에게서 얻은 여러 개의 완전하고 고품질인 genome 서열을 모아 둔 집합입니다. 모든 사람의 DNA를 하나의 참조 서열(reference sequence)과 비교하는 대신 서로 다른 유전적 계통을 대표하는 genome 집합과 비교합니다.

**교과서 비유**: 단일 reference genome이 교과서 한 권만 두고 공부하는 것과 같다면 pangenome은 도서관 전체를 활용하는 것과 같습니다. 책마다 같은 개념을 다르게 설명하거나 서로 다른 예시를 담고 있으며 다른 책에는 없는 장이 들어 있기도 합니다. 여러 권을 함께 참고하면 훨씬 온전한 이해에 도달할 수 있습니다(**그림4-2**).

![단일 선형 참조 골격과 분기형 pangenome 변이 그래프의 비교](../assets/figures/ch04_fig02_linear_vs_pangenome_graph.png)

**그림 4-2. 선형 참조 서열 대 pangenome 그래프.** (a) 단일 선형 참조 서열(Haplotype 1에 해당하는 GRCh38)에서는 SNP, insertion, deletion을 하나의 참조 골격(reference backbone)에 대한 차이로 표현해야 합니다. (b) Pangenome 변이 그래프(variation graph)는 동일한 구간을 공유 서열 노드(shared sequence node)로 통합하고 각 variant 좌표에서 깔끔하게 분기(SNP 버블[SNP bubble], 삽입 서열을 포함하는 insertion 분기 경로, deletion 우회 경로[deletion bypass])하면서도 세 haplotype의 연속 경로를 모두 보존합니다.

아래 애니메이션은 같은 영역에서 얻은 서열 네 개로 작은 pangenome 그래프를 만드는 과정을 보여 줍니다. 네 서열이 모두 공유하는 염기는 한 구간으로 합쳐지고 경로는 SNP, insertion, deletion 위치에서만 갈라집니다. 각 서열은 그래프 안에서 고유한 경로로 남아 있으므로 그 경로를 따라가면 원래의 염기 서열을 그대로 되찾을 수 있습니다.

<iframe src="../assets/animations/pangenome-graph.html" title="네 개의 서열이 하나의 pangenome 그래프가 되는 과정" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![네 개의 서열이 하나의 pangenome 그래프가 되는 과정](../assets/animations/pangenome-graph.png)

</iframe>

### Human Pangenome Reference Consortium(HPRC)

2023년 **Human Pangenome Reference Consortium**(HPRC)은 최초의 인간 pangenome 초안을 발표했습니다([Liao et al. 2023, Nature](https://doi.org/10.1038/s41586-023-05896-x)). 여기에는 전 세계 유전적 다양성을 대표하도록 신중하게 선정한 **47명**의 완전한 고품질 genome 서열이 담겨 있습니다.

- **아프리카 계통**: 51%(감비아인, 아프리카계 카리브인, 멘데족, 요루바족, 에산족, 마사이족, 아프리카계 미국인)
- **아메리카 집단**: 34%(푸에르토리코인, 콜롬비아인, 페루인)
- **아시아 집단**: 13%(중국인, 베트남인, 펀자브인)
- **유럽 계통**: 2%(아슈케나지 유대인 1명)

인간은 이배체(diploid)이므로 각 염색체를 부모에게서 한 copy씩 물려받습니다. 따라서 이 47명의 genome에서 모계와 부계의 서열을 구분하면 총 94개의 **haplotype**(같은 염색체 copy에 함께 존재하는 allele과 서열의 조합), 즉 서로 구분되는 94개의 haplotype별 genome 서열을 구축할 수 있습니다(**그림4-3a**).

![HPRC 초안 pangenome에 포함된 47명의 유전적 다양성과 계통 구성](../assets/figures/Liao2023-Nature-Figure1.png)

**그림 4-3. HPRC pangenome의 유전적 다양성.** 패널 (a)의 principal component analysis(주성분 분석, PCA, 왼쪽)와 집단별 인원수(오른쪽)는 HPRC 표본 47명이 아프리카(51%), 아메리카(34%), 아시아(13%), 유럽(2%) 등 전 세계 주요 유전적 계통을 포괄함을 보여 줍니다. 패널 (b–j)는 94개 haplotype 전반에 걸친 acrocentric chromosome(동원체가 한쪽 끝에 가까이 위치하여 짧은 p arm을 갖는 염색체) 간 정렬, 조립 연속성(assembly contiguity), haplotype 정확도, 반복 서열 유형(repeat class)별 신뢰도, 정렬 coverage를 요약합니다. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

---

## Pangenome이 밝혀낸 사실

인간 pangenome 초안은 인간 유전적 변이의 네 가지 핵심 범주에 대한 우리의 시야를 넓혀 주었습니다(**그림4-4**).

![HPRC 초안 pangenome이 더 정확하게 포착한 인간 유전적 변이의 네 가지 유형](../assets/figures/ch04_fig04_pangenome_variation_types.png)

**그림 4-4. Pangenome이 밝혀낸 변이의 유형.** HPRC 초안 pangenome(94개 haplotype)은 인간 유전적 변이의 네 가지 핵심 유형에서 검출 성능을 높입니다. (a) Single-nucleotide variant(SNV, 집단 다형성 맥락에서는 SNP; small variant 검출 오류 34% 감소), (b) insertion, deletion, inversion(DNA 구간이 반대 방향으로 뒤집힌 변화)을 포함하는 structural variant(새로운 structural variant 서열 ~90 Mb 확보 및 haplotype당 structural variant 검출 104% 증가), (c) 유전자 copy-number variation(카피 수 변이; 2, 3, 4카피로 표시된 *AMY1* 등 개인마다 copy number가 다른 유전자 중복 1,115개), (d) 집단 특이 서열(population-specific sequence, 공유 블록 B1–B2와 집단 특이 블록 B3–B5). GRCh38에 없던 약 119 Mb의 서열 가운데 약 90 Mb를 structural variant가 차지합니다.

### 누락되어 있던 대량의 DNA 서열

HPRC 연구진이 이 47개의 genome을 조립(assembly)했을 때 큰 공백이 드러났습니다. 이들 genome을 통합적으로 분석한 결과 GRCh38 reference genome에는 전혀 포함되지 않은 DNA 서열이 약 **1억 1,900만 염기쌍**(119 million bp, 약 119 Mb)이나 확인되었습니다. 단일 reference genome이 보여 주던 것보다 대략 **4% 더 많은 DNA**입니다.

이렇게 "누락되어 있던" DNA는 쓸모없는 서열이 아니며 다음 요소를 포함합니다.
- **유전자 서열**: GRCh38에서 빠져 있던 완전한 유전자
- **조절 영역**(regulatory region): 유전자가 언제 어디서 켜질지 제어하는 DNA
- **Structural variant**: 큰 규모의 insertion, deletion, 재배열

새롭게 드러난 서열 가운데 약 **9,000만 염기쌍**(90 million bp)은 structural variant에서 비롯됩니다. 같은 서열 위의 단일 염기 차이만이 아니라 DNA 구조 자체가 사람마다 다른 영역입니다.

### 개인마다 다른 유전자 copy number

가장 중요한 발견 중 하나는 개인 간에 차이가 나는 **1,115개의 유전자 중복**(gene duplication)을 찾아낸 것입니다. 어떤 사람은 특정 유전자를 여러 카피 지니는 반면 다른 사람은 1–2카피만 지닙니다(**그림4-5b–c**).

![HPRC pangenome 전반의 유전자 copy-number variation과 집단별 유전자 중복 양상](../assets/figures/Liao2023-Nature-Figure2.png)

**그림 4-5. Pangenome에서의 유전자 copy-number variation.** 패널 (b)에서 대부분의 유전자는 1–2카피로 존재하지만 일부 유전자는 특정 개인에서 20카피 이상에 이릅니다. 패널 (c)에서는 집단마다 뚜렷하게 다른 유전자 중복 양상이 나타나며 각 막대는 유전적 계통에 따라 색을 구분한 개별 genome을 나타냅니다. AMR(아메리카, 빨간색), AFR(아프리카, 파란색), EAS(동아시아, 초록색), SAS(남아시아, 보라색), CHM13(주황색)의 비교는 단일 reference genome에서는 보이지 않던 copy number 다양성을 드러냅니다. Source: Liao, W. W. et al. (2023). A draft human pangenome reference. *Nature*, 617:312–324 ([DOI](https://doi.org/10.1038/s41586-023-05896-x)). License: CC BY 4.0.

**Copy number가 왜 중요할까요?** 유전자 카피 수(copy number)가 많으면 일반적으로 해당 유전자의 발현량이나 단백질 산물(protein product)의 양도 늘어날 수 있습니다. 이는 다음과 같은 생물학적 특성에 영향을 미칩니다.

**전분 소화**: *AMY1* 유전자는 전분을 분해하는 효소를 만듭니다. 선조가 전분이 풍부한 식단을 섭취해 온 사람들은 *AMY1* 카피를 더 많이(15카피 이상을 지니기도 함) 보유하는 경향이 있어 전분을 효율적으로 소화합니다. 역사적으로 전분 섭취가 적었던 집단 출신은 2–4카피만 지닐 수 있습니다.

**면역 반응**(immune response): 많은 면역계 유전자가 **copy-number variation**(유전자 카피 수 변이)을 보입니다. 카피 수가 많으면 특정 감염에 대한 방어력이 높아질 수 있고 카피 수가 적으면 자가면역질환(autoimmune disease) 위험이 낮아질 수 있습니다.

**약물 대사**(drug metabolism): 약물을 분해하는 유전자도 copy number가 다를 수 있습니다. 이는 체내에서 약물이 얼마나 빨리 제거되는지에 영향을 미치므로 적정 용량을 결정하는 데 매우 중요합니다.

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
- Small variant(SNP 및 작은 insertion/deletion)를 판별할 때 **오류가 34% 감소합니다**
- GRCh38만 사용할 때보다 haplotype당 **structural variant 검출 수가 104% 증가해** 약 두 배에 이릅니다

왜 이렇게 큰 향상이 나타날까요? 어떤 사람의 DNA를 여러 참조 서열과 비교하면 정확한 짝을 찾을 가능성이 커집니다. 그 사람의 집단에서 흔한 structural variant라면 이미 94개 haplotype 중 하나에 포함되어 있을 가능성이 높습니다.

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
- **부모의 Illumina 시퀀싱**: 어느 서열이 어머니에게서 왔고 어느 서열이 아버지에게서 왔는지 알려 주는 짧고 매우 정확한 숏리드
- **Hi-C**: DNA가 3D 공간에서 접히는 구조를 파악하는 기법으로 여기서는 두 haplotype이 정확하게 분리되었는지 검증하는 데 쓰입니다

### 핵심 과제: Phasing

염색체 두 copy가 거의 동일한 CHM13과 달리 이 47명은 일반적인 이배체 인간 genome이므로 각 염색체의 서로 다른 두 버전을 지닙니다. 따라서 조립 과정은 다음 세 가지를 달성해야 합니다.

1. **두 haplotype의 분리**: 모계 염색체와 부계 염색체를 정확히 구분해야 합니다
2. **정확도 유지**: 각 haplotype이 정확하게 조립되도록 해야 합니다
3. **Structural variant의 구조와 위치 규명**: 큰 insertion, deletion, 재배열을 정확한 위치에 배치해야 합니다

HPRC는 **phased assembly**(haplotype별로 분리된 genome assembly)를 달성해 개인마다 두 haplotype을 성공적으로 구분했습니다. 품질 또한 인상적이어서 대부분의 공백이 동원체(centromere)와 리보솜 DNA 배열(ribosomal DNA array, rDNA 배열) 같은 반복성이 매우 높은 영역에만 남을 정도로 T2T-CHM13에 육박하는 완성도를 보입니다.

아래 애니메이션은 phasing(각 allele이 어느 상동염색체 copy에 함께 존재하는지 결정하는 과정)의 원리를 보여 줍니다. 염색체 두 copy에서 나온 롱리드는 처음에 뒤섞여 있습니다. 두 read가 겹치는 구간에서 두 copy 간 차이가 나는 위치의 염기가 같으면 같은 염색체에, 다르면 다른 상동염색체 copy에 배치합니다. 이 비교를 반복하면 read를 각각의 haplotype에 해당하는 두 집합으로 깔끔하게 분류할 수 있습니다.

<iframe src="../assets/animations/phasing-reads.html" title="롱리드가 두 haplotype으로 분류되는 과정" loading="lazy" style="display:block;width:100%;height:510px;margin:1.5em 0 1em;border:0">

![롱리드가 두 haplotype으로 분류되는 과정](../assets/animations/phasing-reads.png)

</iframe>

---

## 실제 파급 효과와 중요성

### 임상 진단

**이전(단일 reference genome)**: 아프리카 유전적 계통 환자의 한 유전자에서 50 kb deletion이 발견된 교육용 사례를 가정해 봅시다. GRCh38과 다르다는 이유만으로 임상 보고서가 이 deletion을 "likely pathogenic(병원성 가능성 높음)"으로 표시하는 상황이 생길 수 있습니다.

**Pangenome 적용 후**: Pangenome의 아프리카 haplotype 가운데 30%에서 동일한 deletion이 확인됩니다. 이에 따라 "아프리카 집단에서 흔한 benign variant(질환을 유발하지 않는 것으로 분류됨)"로 재분류됩니다. 이 사례는 다양한 참조 서열이 **참조 편향**(reference bias)을 직접 바로잡아 환자의 불필요한 불안과 침습적 검사(invasive testing)를 줄여 줌을 보여 줍니다(**그림4-6**).

![GRCh38과 비교해 HPRC pangenome으로 50 kb deletion을 임상적으로 재분류한 사례](../assets/figures/ch04_fig06_reference_bias_reduction.png)

**그림 4-6. 참조 편향에서 공정한 유전체학으로.** 아프리카 유전적 계통 환자가 지닌 50 kb deletion의 임상적 해석입니다. (a) 단일 선형 참조 서열(GRCh38)과만 비교하면 참조 편향 때문에 환자 genome에서 결실된 구간이 "likely pathogenic(병원성 가능성 높음)"으로 분류됩니다. (b) 94개 haplotype으로 구성된 HPRC pangenome(아프리카 51%, 아메리카 34%, 아시아 13%, 유럽 2% 유전적 계통)과 비교하면 아프리카 haplotype의 30%에서 같은 deletion이 관찰되어 benign 집단 variant로 재분류됩니다.

### 신약 개발

제약회사는 다양한 집단을 대상으로 신약을 시험하지만 결과 분석에는 단일 reference genome을 사용하는 경우가 많습니다. 참조 서열에 없는 structural variant 때문에 특정 집단에서 약물 효과가 달라지더라도 그 variant를 놓칠 수 있습니다. Pangenome은 이러한 유전적 요인을 파악하는 데 도움을 주며 다음으로 이어집니다.
- 집단별로 더 정확한 투약 용량 권고
- 일부 환자에서 부작용이 나타나는 원인 규명
- 치료 효과를 가장 크게 얻을 환자군 선별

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

**가장 반복성이 높은 영역**(genome의 약 4.4%):
- 동원체 위성 반복 서열 배열(centromeric satellite array)
- 리보솜 DNA 배열(ribosomal DNA array)
- 일부 이질염색질 영역(heterochromatic region)

이 영역들은 개인 간 변동이 극심해 여전히 정렬하고 비교하기가 어렵습니다. 이는 기술의 실패가 아니라 이 영역들이 지닌 본래의 생물학적 복잡성을 반영합니다.

### 향후 확장 계획

HPRC의 장기 목표는 전 세계 다양한 집단에서 **350명**을 시퀀싱해 **700개의 haplotype**을 구축하는 것입니다. 이렇게 확장된 pangenome은 다음과 같은 변화를 가져옵니다.

- **더 많은 rare variant 포괄**: 집단 내부의 유전적 다양성을 더 촘촘하게 반영합니다
- **충분히 대표되지 못한 집단 포함**: 기존 유전 데이터베이스는 유럽 계통에 치우쳐 있으며 확장을 통해 형평성이 개선됩니다
- **세밀한 수준의 연구 가능**: 집단 및 세부 아집단 차원에서 변이 양상을 이해할 수 있습니다

아울러 인간 외의 다른 생물종에서도 pangenome 구축이 진행 중입니다.
- **농작물**(밀, 벼, 옥수수): 품종 개량과 병 저항성(disease resistance) 이해에 활용합니다
- **가축**(소, 돼지, 닭): 축산 형질 개량에 활용합니다
- **모델 생물**(model organism, 생쥐, 초파리): 의생명 연구에 활용합니다

---

## 2026년의 도약: 집단 규모 및 종간 pangenome

2026년에 이르러 인간 pangenome 연구는 47명 규모의 개념 검증(proof of concept) 단계를 넘어 세 가지 상호 보완적인 축으로 확장되었습니다. 조립 규모를 천 명 이상으로 넓히고 임상 분석이 까다로운 genome 영역의 조립 완성도를 끌어올리며 변이 그래프를 인류와 가장 가까운 영장류까지 확장한 것입니다.

### 집단 규모 확장: 1000 Chinese Pangenome

2023년 HPRC 초안 이후 핵심 질문 중 하나는 표본 크기가 수십 개 genome을 넘어설 때 얼마나 많은 인간 서열 다양성이 여전히 숨어 있는지였습니다. **1000 Chinese Pangenome**(1KCP) 프로젝트는 **pangenome 정보를 활용한 genome 조립**(pangenome-informed genome assembly, PIGA) 기법으로 이배체 genome assembly 기반 pangenome 규모를 **1,116개의 이배체 genome assembly**(2,232개의 반수체[haploid] genome)로 끌어올려 이 질문에 답했습니다([Wang et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10315-y)). 이들 assembly는 GRCh38과 T2T-CHM13 모두에 존재하지 않는 **405.3 Mb**의 비참조 서열(non-reference sequence)을 포함하는 **3.74 Gb** 규모의 pangenome 그래프를 구성하며 여기에는 초기 HPRC 및 중국 pangenome 컨소시엄 그래프에도 없던 277.5 Mb가 포함됩니다. 기능 유전체학(functional genomics) 관점에서 더욱 중요한 성과로 1KCP는 이러한 비참조 서열 내부에 직접 자리 잡은 약 **86만 개**(0.86 million)의 **nested variant**(비참조 서열 내부에 존재하는 variant)를 발굴했습니다. 또한 pan-variant(기존 참조 서열과 pangenome 비참조 서열 내 variant를 포괄) *cis*-eQTL(인접한 유전자의 발현량과 통계적으로 연관되는 genome 위치) 신호와 BioBank Japan의 전장 유전체 연관 분석(genome-wide association study, GWAS) 신호 사이에서 colocalization(두 연관 신호가 동일한 원인 variant를 공유하는지 통계적으로 평가하는 분석)을 확인해 이전에는 보이지 않던 집단 서열 변이를 유전자 발현과 복합 형질의 생물학적 기전에 직접 연결했습니다.

### 임상적으로 중요한 영역의 준완전한 재구성: 일본인 pangenome

집단 표본 확대와 나란히 의학적으로 복잡한 genome 영역의 롱리드 조립 품질도 비약적으로 높아졌습니다. **일본인 준완전 pangenome** 연구는 PacBio HiFi read, Oxford Nanopore ultra-long read(>100 kb), Omni-C 염색질 입체 구조(chromatin conformation) 데이터를 결합해 **20개의 준완전 일본인 haplotype**을 조립했으며 contig NG50 100 Mb 이상과 염기 정확도 QV 60 초과를 달성했습니다([Suzuki et al. 2026, Nature Communications](https://doi.org/10.1038/s41467-026-73461-x)). 이러한 조립 연속성의 비약적 향상 덕분에 **30개의 의학적으로 중요한 복잡 영역**의 완전 재구성률이 HPRC 1차 연도(Year-1) assembly의 **52.8**%에서 **91.2**%로 상승했습니다. 임상적으로는 새로운 면역 수용체(immune receptor) *KIR* haplotype, 척수성 근위축증(spinal muscular atrophy, SMA)과 관련된 3카피 *SMN1*/*SMN2* haplotype, 그리고 숏리드 진단 파이프라인에서 정확한 분석을 어렵게 만드는 서로 다른 locus 간 gene conversion(interlocus gene conversion, 상동 서열 사이에서 한쪽 서열 정보가 다른 쪽으로 비상호적으로 전달되는 현상) 사건을 정밀하게 규명했습니다.

### 진화적 맥락: 대형 유인원 pan-pangenome

Pangenome 그래프는 인간의 유전적 다양성과 영장류 진화를 잇는 다리 역할도 시작했습니다. 비교 **대형 유인원 pan-pangenome** 연구는 HPRC 인간 genome 47개와 함께 침팬지 24마리와 보노보 5마리에서 얻은 **58개의 haplotype-resolved assembly**(개별 haplotype을 구분해 구축한 assembly)를 통합했습니다([Rocha et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.06.730619)). 공유 변이 그래프 안에서 분석한 결과 structural variant는 single-nucleotide variant(SNV)보다 큰 기능적 영향을 지닐 가능성이 **170–260배 더 높았으며** 인간의 신경계 및 발달 질환과 연관된 tandem repeat 영역에서는 침팬지에 비해 인간 진화 계통에서 특이적인 반복 서열 확장이 관찰되었습니다. 이처럼 종을 넘나들어 다중 haplotype 그래프를 비교하면 어느 구조적 차이가 benign polymorphism에 해당하는지, 어느 차이가 진화 계통 특이적(lineage-specific)으로 새롭게 나타난 genome 특성이나 취약성을 반영하는지 정확히 짚어 낼 수 있습니다.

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