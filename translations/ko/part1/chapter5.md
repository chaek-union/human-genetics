# 5장. 차세대 시퀀싱 기술의 등장

1–4장에서 살펴본 reference assembly(기준으로 삼기 위해 조립한 genome 서열; 최초의 인간 유전체 프로젝트 초안부터 gap이 없는 T2T-CHM13과 집단 수준의 pangenome까지)를 구축할 수 있었던 배경에는 실제로 DNA를 읽어 내는 장비의 극적인 전환이 있었습니다. 2003년에는 인간 genome 하나를 읽는 데 수백 대의 장비가 수년 동안 가동되어야 했지만 20년 뒤 실험실들은 원래 비용의 1,000분의 1도 되지 않는 비용으로 매주 수천 개의 genome을 일상적으로 시퀀싱합니다. **차세대 시퀀싱**(next-generation sequencing, NGS) 플랫폼이 어떻게 이러한 규모를 달성했는지, 그리고 숏리드(short-read)와 롱리드(long-read) 기술이 read 길이, 정확도, 처리량(throughput), 휴대성 사이에서 어떤 상충 관계를 보이는지 이해하는 것은 현대 유전학 연구를 설계하고 해석하는 데 필수적입니다.

---

## 생어 시퀀싱의 병목

2003년 인간 유전체 프로젝트(Human Genome Project, HGP)가 마무리되었을 때 그것은 실로 놀라운 성취였습니다. 하지만 그 이면에 든 비용과 시간도 직시해야 합니다. 10년이 넘는 연구 기간, 전 세계 시퀀싱 센터의 참여, 그리고 초안 서열 작성에만 약 3억 달러(USD 300 million)가 투입되었습니다. 그 모든 노력을 들여 얻은 결과물은 단 하나의 reference genome(기준이 되는 참조 유전체)이었습니다.

당시 사용한 방법은 1970년대에 프레더릭 생어(Frederick Sanger, 이 업적으로 두 번째 노벨상을 수상)가 개발한 **생어 시퀀싱**(Sanger sequencing)이었습니다. 생어 시퀀싱은 오류율이 0.1% 미만으로 놀랄 만큼 정확하지만 근본적인 한계가 있었습니다. 한 번에 DNA 조각 하나만 읽을 수 있다는 점입니다(**그림5-1a**, **그림5-2**).

![레이저가 있는 유리관에서 한 조각을 읽는 동안 차례를 기다리는 DNA 조각, 첫 번째와 두 번째 인간 genome의 비용을 나타낸 네모](../assets/figures/ch05_fig01_one_fragment_at_a_time.png)

**그림 5-1. 한 번에 한 조각씩.** (a) 장비가 한 조각(초록색)을 읽는 동안 나머지 조각은 기다립니다. 가는 유리관 안에서 이 조각을 복사하다가 서로 다른 염기에서 멈춘 가닥들이 레이저 앞을 지나며 가장 짧은 가닥이 먼저 도착합니다. 가닥의 색은 마지막 염기를 나타냅니다. (b) 네모 하나가 100만 달러(USD 1 million)입니다. 첫 genome의 초안에는 약 3억 달러(USD 300 million)가 들었고 2003년에 두 번째 genome을 읽으려면 약 5,000만 달러(USD 50 million)가 필요했습니다.

![생어 다이데옥시 사슬 종결 시퀀싱의 단계별 작업 흐름](../assets/figures/microbenotes-sanger-sequencing.jpg)

**그림 5-2. 생어 시퀀싱 방법.** 다이데옥시 사슬 종결 시퀀싱(dideoxy chain-termination sequencing)은 형광 표지된 다이데옥시뉴클레오타이드(dideoxynucleotide)에 의해 합성이 종결된, 시작점은 같고 길이가 서로 다른 DNA 조각들을 생성하고 이를 모세관 전기영동(capillary electrophoresis)으로 크기별 분리해 단일 DNA 서열을 읽어 냅니다. Source: Microbe Notes, [DNA Sequencing](https://microbenotes.com/dna-sequencing/). License: Used with attribution.

책 100만 권을 옮겨 적어야 하는데 한 번에 한 문장만 읽고 베낀 뒤에야 다음 문장으로 넘어갈 수 있다고 가정해 봅시다. 생어 시퀀싱이 바로 그런 방식입니다. 인간 유전체 프로젝트에서는 DNA 암호 30억 글자(3 billion)를 한 조각씩 차례로 읽어야 했습니다. 수백 대의 시퀀싱 장비를 하루 24시간 주 7일(24/7) 가동해도 수년이 걸렸습니다.

HGP가 끝난 뒤 유전체학(genomics)이 이 속도로는 앞으로 나아가기 어렵다는 사실이 분명해졌습니다. 과학자들은 단 하나의 reference genome이 아니라 수천 개의 genome을 시퀀싱해 건강한 사람과 환자를 비교하고 집단 전반의 유전적 변이(genetic variation)를 연구하며 환자에서 질환을 일으키는 mutation을 찾아내고자 했습니다. 하지만 2003년 당시에도 두 번째 인간 genome을 시퀀싱하는 데 약 5,000만 달러(USD 50 million)가 들었기에(**그림5-1b**) 현실적으로 불가능했습니다.

유전체학 분야에는 더 빠르고 더 저렴하며 더 많은 서열을 읽는 혁명이 필요했습니다. 그 해답이 바로 NGS였습니다.

---

## NGS를 차세대로 만든 핵심 원리

NGS의 핵심 혁신은 단순하면서도 강력합니다. 바로 **병렬화**(parallelization)입니다. NGS는 DNA 조각을 하나씩 읽는 대신 수백만 개의 조각을 동시에 읽어 냅니다(**그림5-3a–b**).

![생어 시퀀싱으로 차례로 읽는 조각, NGS로 함께 읽는 조각, 3억 달러(USD 300 million)로 읽을 수 있는 genome 수를 나타낸 사람 그림](../assets/figures/ch05_fig03_all_at_once.png)

**그림 5-3. 차례로 읽기와 한꺼번에 읽기.** (a) 막대 하나는 조각 하나를 읽는 시간입니다. 생어 시퀀싱에서는 앞 조각이 끝나야 다음 조각을 읽습니다. (b) NGS는 모든 조각을 같은 시간에 읽습니다. 여기서는 조각 14개로 수백만 개를 나타냈습니다. 막대의 길이는 실제 시간의 비율과 다릅니다. (c) 3억 달러(USD 300 million)로 읽을 수 있는 인간 genome의 수입니다. 초안의 비용 약 3억 달러(USD 300 million)와 2014년의 genome당 비용 약 USD 1,000으로 계산했습니다. 오른쪽의 작은 사람 하나가 genome 1,000개입니다.

앞서 든 책 필사 비유로 돌아가 봅시다. 한 사람이 문장을 차례대로 베끼는 대신 100만 명이 각자 서로 다른 문장을 동시에 옮겨 적는다고 상상해 보십시오. 수년이 걸리던 작업이 단 며칠 만에 끝나게 됩니다.

이것이 바로 NGS의 원리입니다. 2007년 최초의 NGS 플랫폼이 상용화되었고 2014년에는 인간 genome 하나를 시퀀싱하는 비용이 약 USD 1,000까지 떨어져 불과 10여 년 만에 HGP 초안 대비 300,000배나 낮아졌습니다(**그림5-3c**). 오늘날에는 약 USD 600–1,000의 비용으로 몇 시간에서 며칠 안에 genome 하나를 시퀀싱할 수 있습니다.

컴퓨터 기술의 기하급수적 발전을 뜻하는 무어의 법칙(Moore's Law)마저 앞지른 이 극적인 비용 하락 덕분에 유전체학은 대규모 연구와 임상 의학 현장에서 실용적인 도구가 되었습니다.

---

## NGS의 핵심 기초 개념

개별 기술을 살펴보기 전에 이 장과 유전체학 연구 전반에서 자주 만나게 될 기본 용어들을 정리해 봅시다.

### 시퀀싱 반응과 Read

DNA를 시퀀싱할 때는 DNA를 작은 조각으로 자른 뒤 각 조각의 염기(A, C, G, T) 순서를 판별합니다. 성공적으로 서열을 읽어 낸 조각 하나가 하나의 **read**를 만들어 내며 말 그대로 그 조각의 서열을 "읽은 결과"를 뜻합니다(**그림5-4a**).

기술마다 생성하는 **read 길이**가 다릅니다(**그림5-4b**).
- Illumina(대표적인 NGS 플랫폼)는 50–300 염기쌍 길이의 read를 생성합니다
- PacBio Revio는 약 15,000–20,000 염기쌍 길이의 read를 생성합니다
- Oxford Nanopore는 100만 염기쌍(1 million bp)을 넘는 read도 생성할 수 있습니다

![여러 조각으로 자른 DNA와 한 read의 글자, 단계마다 확대한 세 플랫폼의 read 길이 막대](../assets/figures/ch05_fig04_reads_and_lengths.png)

**그림 5-4. 조각, read, read 길이.** (a) DNA를 조각으로 자릅니다. 한 조각(초록색)의 염기 순서가 read 하나입니다. (b) 세 플랫폼의 가장 긴 read입니다. 위쪽 두 막대 밑의 작은 상자는 바로 다음 막대를 같은 축척으로 그린 것입니다. 위에서 아래로 가면서 50배, 다시 약 67배 확대했습니다.

### Coverage와 read depth

서로 관련되어 있지만 구분되는 두 개념이 genome을 얼마나 충분히 시퀀싱했는지 측정합니다.

**Coverage**는 표적 DNA(전체 genome이나 특정 유전자 영역) 가운데 실제로 서열을 읽은 비율이 몇 퍼센트인지 알려 줍니다. 예를 들어 95% coverage는 genome의 95%를 성공적으로 읽었고 나머지 5%에는 데이터가 없음을 뜻하며(**그림5-5a**) 비어 있는 구간은 대개 시퀀싱이 까다로운 반복성이 높은 영역입니다.

**Read depth**(depth 또는 coverage depth)는 특정 염기 위치를 덮는 read의 수 또는 분석 영역 전체에서 각 염기가 평균 몇 번 시퀀싱되었는지 나타냅니다. Genome을 30×의 평균 depth("30배" depth)로 시퀀싱했다면 각 염기 위치가 평균 30개의 서로 다른 read로 덮여 있다는 뜻입니다(**그림5-5c**).

![Genome의 5%를 덮지 못한 read, read 2개와 30개로 덮은 같은 두 위치](../assets/figures/ch05_fig05_coverage_and_depth.png)

**그림 5-5. Coverage와 depth.** (a) Coverage는 read가 하나 이상 있는 부분의 비율입니다. 빗금 부분에는 read가 없습니다. (b, c) Depth는 한 위치를 덮는 read의 수입니다. 붉은색은 참조 서열과 다른 염기입니다. Read가 2개이면 실제 variant(왼쪽)와 오류(오른쪽)가 모두 2개 중 1개로 나타납니다. Read가 30개이면 variant는 20개에 나타나고 오류는 1개에만 나타납니다. Read는 가상의 예입니다.

Read depth가 왜 중요할까요? 시퀀싱은 완벽하지 않기 때문입니다. 모든 기술은 간헐적으로 오류를 내며 생물학적 시료에도 미세하게 다른 여러 DNA 분자가 섞여 있을 수 있습니다. 각 위치를 여러 번 반복해 읽으면 통계적 신뢰도를 바탕으로 실제 유전적 variant와 시퀀싱 오류를 가려낼 수 있습니다. Read 30개 중 20개가 지지하는 variant는 read 2개 중 1개가 지지하는 variant보다 훨씬 신뢰할 수 있습니다(**그림5-5b–c**).

아래 애니메이션은 한 사람의 DNA에서 두 위치를 따라갑니다. 한 위치에는 실제 variant가 있고 다른 위치에는 시퀀싱 오류가 있다고 가정해 봅시다. Read를 두 개만 얻었을 때는 두 위치 모두 두 read 중 하나가 참조 서열과 달라 완전히 똑같아 보입니다. Read가 30개까지 쌓이면 실제 variant는 read의 약 절반에서 나타나는 반면 오류는 여전히 한 번만 나타납니다.

<iframe src="../assets/animations/depth-error-variant.html" title="시퀀싱 depth가 실제 variant와 시퀀싱 오류를 가려내는 과정" loading="lazy" style="display:block;width:100%;height:583px;margin:1.5em 0 1em;border:0">

![시퀀싱 depth가 실제 variant와 시퀀싱 오류를 가려내는 과정](../assets/animations/depth-error-variant.png)

</iframe>

일반적인 인간 germline WGS 응용에서는 신뢰할 만한 variant 검출을 위해 평균 30× depth를 최소 기준으로 삼습니다.

### 염기 품질 점수

각 **base call**(특정 위치의 염기를 A, C, G, T 중 하나로 판정한 결과)에는 해당 판정의 추정 정확도를 반영하는 **품질 점수**(quality score)가 부여됩니다. 보통 Q 점수로 나타냅니다(**그림5-6a**).

- Q20 = 99% 정확도(오류율 1%)
- Q30 = 99.9% 정확도(오류율 0.1%)
- Q40 = 99.99% 정확도(오류율 0.01%)

품질 점수가 높은 염기(Q30 이상)는 신뢰할 수 있는 variant 검출(**그림5-6b**), 특히 희귀한 mutation을 찾을 때 매우 중요합니다.

![오류가 하나씩 있는 base call 100개, 1,000개, 10,000개의 격자, 품질 점수 세 가지에서 오류가 없는 read의 비율](../assets/figures/ch05_fig06_quality_scores.png)

**그림 5-6. 품질 점수의 뜻.** (a) 작은 네모 하나가 base call 하나입니다. 동그라미는 100개, 1,000개, 10,000개 가운데 하나꼴로 예상되는 틀린 판정입니다. (b) 염기 150개 길이의 read 가운데 오류가 하나도 없는 read의 비율입니다. 모든 염기의 점수가 같다고 가정하고 계산했습니다.

### 라이브러리와 어댑터

시퀀싱에 앞서 DNA는 양 끝에 **어댑터**(adapter)라 불리는 짧고 알려진 서열을 붙인 조각 모음인 **라이브러리**(library)로 준비해야 합니다(**그림5-7a**). 어댑터는 시퀀싱 장비가 DNA 조각을 붙잡고 필요에 따라 증폭할 수 있도록 돕는 손잡이 역할을 합니다(**그림5-7b**). NGS 플랫폼마다 라이브러리 제작법은 다르지만 기본 원리는 같습니다.

![똑같은 어댑터 두 가지가 붙은 여러 조각, 어댑터로 표면에 붙잡혀 복사되는 조각](../assets/figures/ch05_fig07_library.png)

**그림 5-7. 어댑터의 역할.** (a) 조각의 서열은 서로 다르지만 모두 똑같은 어댑터 두 가지(남색과 초록색)가 붙습니다. (b) Illumina 플로우 셀에서 어댑터를 쓰는 예입니다. 표면에 고정된 짧은 가닥이 어댑터와 짝을 이루어 조각을 붙잡습니다. 복사는 이 짧은 가닥에서 시작합니다. 여러 차례 복사하면 똑같은 가닥의 무리가 생깁니다. 옅은 색이 복사한 가닥입니다.

### 정렬과 Variant calling

수백만 개의 read를 얻고 나면 각 read가 genome의 어느 위치에서 나왔는지 찾아야 합니다. 각 read를 reference genome(예: GRCh38)과 전산 분석을 통해 비교해 원래 위치를 결정하는 이 과정을 **정렬**(alignment) 또는 **매핑**(mapping)이라고 합니다(**그림5-8a**).

정렬이 끝나면 시퀀싱한 DNA 서열을 참조 서열과 비교하여 서로 다른 서열 형태인 **variant**를 찾아낼 수 있습니다. Variant에는 다음이 포함됩니다.
- **단일 염기 다형성**(single-nucleotide polymorphism, SNP): 하나의 염기가 다른 염기로 바뀐 변화(예: A→G)로 일반적으로는 단일 염기 variant(single-nucleotide variant, SNV)라 부르며 집단 내 다형성 맥락에서는 SNP라고 합니다(**그림5-8b**)
- **Insertion과 deletion**(두 변이 유형을 통칭하는 **indel**): 염기가 추가되거나 빠져 있는 변화(**그림5-8c**)
- **Structural variant**: 중복과 결실(**그림5-8d**) 또는 재배열(rearrangement) 같은 대규모 구조 변화

![참조 서열의 세 곳과 비교한 read, 바뀐 염기와 추가되거나 빠진 염기, 두 번 나오거나 없는 구간이 있는 서열](../assets/figures/ch05_fig08_alignment_and_variants.png)

**그림 5-8. Read의 위치와 variant 찾기.** (a) Read를 참조 서열의 여러 위치와 비교합니다. 그중 세 곳을 그렸습니다. 붉은 테두리의 흰 칸은 일치하지 않는 염기입니다. 10개 중 9개가 일치하는 맨 아래가 이 read의 위치입니다. (b) 참조 서열이 A인 자리에서 모든 read가 G입니다. (c) 위쪽 read에는 염기 2개가 더 있고 아래쪽 read에는 염기 2개가 없습니다. (d) 한 구간(금색)이 한 genome에는 두 번 있고 다른 genome에는 없습니다. 실제 read는 더 길며 모두 가상의 예입니다.

---

## NGS 기술의 종류와 특징

NGS 플랫폼은 크게 **2세대**(숏리드, 고처리량)와 **3세대**(롱리드, 단일 분자)의 두 범주로 나뉩니다. 각 플랫폼은 read 길이에 따라 뚜렷한 강점과 용도를 지닙니다(**그림5-9**).

![짧은 반복과 긴 반복이 있는 영역, 세 가지 길이의 read, 각각으로 이어 붙일 수 있는 부분](../assets/figures/ch05_fig09_read_length_and_repeats.png)

**그림 5-9. Read 길이와 반복 서열.** 이 영역에는 10 kb 반복과 96 kb 반복(회색 화살표)이 있으며 모든 패널에서 같습니다. 흰색 read는 반복 안에만 있어서 위치를 알 수 없습니다. 결과에서 빗금 부분은 이어 붙이지 못한 곳입니다. (a) 숏리드로는 두 반복을 모두 풀지 못합니다. Read는 실제보다 여덟 배 길게 그렸습니다. (b) 20 kb read는 짧은 반복을 가로지르지만 긴 반복은 가로지르지 못합니다. (c) 약 120 kb read는 두 반복을 모두 가로지릅니다. 영역과 read는 가상의 예입니다.

### Illumina: 유전체학의 주력 장비(2세대)

**작동 원리**:

Illumina 시퀀싱은 **합성 기반 시퀀싱**(sequencing by synthesis, SBS)이라는 정교한 방식을 사용합니다. 과정을 간략히 정리하면 다음과 같습니다.

1. DNA 조각을 수백만 개의 미세한 지점이 배열된 평평한 표면인 **플로우 셀**(flow cell)에 붙입니다
2. 각 조각을 동일한 DNA 복제본 수천 개가 모인 클러스터(cluster)로 증폭합니다(각 조각의 copy를 수천 개 만드는 셈입니다) (**그림5-10a**)
3. 시퀀싱 장비가 서로 다른 색 형광 표지가 붙은 네 가지 뉴클레오타이드(nucleotide; A, C, G, T)를 한꺼번에 넣습니다. 새로 붙은 염기가 다음 염기의 결합을 일시적으로 막기 때문에 합성 중인 DNA 가닥마다 딱 한 염기만 결합합니다(**그림5-10b**)
4. 염기가 하나 추가될 때마다 카메라가 사진을 찍어 각 지점에서 어느 색(즉, 어느 염기)이 나타났는지 기록합니다(**그림5-10c**)
5. 형광 표지와 사슬 연장을 일시적으로 차단하는 화학기(blocking group)를 제거한 뒤 다음 염기를 읽기 위해 같은 과정을 반복합니다

이 과정이 수백만 개의 클러스터에서 동시에 일어나 한 번의 시퀀싱 run으로 수천억 염기의 서열 데이터를 생성합니다(**그림5-11**).

![플로우 셀 위의 똑같은 가닥 무리, 시퀀싱 사이클의 세 단계, 사진 다섯 장과 클러스터 두 개의 read](../assets/figures/ch05_fig10_one_base_per_cycle.png)

**그림 5-10. 한 사이클에 한 염기씩.** (a) 클러스터 하나는 한 조각의 복제본으로 이루어지며 세 가지 색은 서로 다른 조각 세 개입니다. 초록색과 남색 끝은 어댑터입니다. 실제 클러스터에는 복제본이 수천 개 있습니다. (b) 한 사이클입니다. 색 형광 표지(별)와 차단기(남색)가 달린 염기가 새 가닥(초록색)에 붙습니다. 사진을 찍은 뒤 형광 표지와 차단기를 제거하면 다음 염기가 붙을 수 있습니다. (c) 같은 표면을 다섯 사이클 동안 찍은 사진입니다. 빛나는 점 하나가 클러스터 하나입니다. 한 점의 색을 사진마다 차례로 읽으면 read가 됩니다. 실선 동그라미는 ACGTA이고 점선 동그라미는 TTGCA입니다.

아래 애니메이션은 하나의 클러스터를 옆에서 본 모습과 전체 표면을 위에서 내려다본 모습을 함께 보여 줍니다. 각 사이클마다 클러스터의 모든 복제본에 염기가 하나씩 추가되고 카메라가 전체 지점을 한 번 촬영합니다. 한 지점을 사진마다 차례로 따라가면 그 조각의 read 서열이 완성되며 다른 모든 지점도 바로 그 사진들에서 동시에 읽어 냅니다.

<iframe src="../assets/animations/sbs-cycles.html" title="Illumina 시퀀싱이 매 사이클마다 모든 클러스터에서 염기를 하나씩 읽는 과정" loading="lazy" style="display:block;width:100%;height:567px;margin:1.5em 0 1em;border:0">

![Illumina 시퀀싱이 매 사이클마다 모든 클러스터에서 염기를 하나씩 읽는 과정](../assets/animations/sbs-cycles.png)

</iframe>

![라이브러리 제작부터 read 정렬까지 Illumina 합성 기반 시퀀싱의 4단계 작업 흐름](../assets/figures/microbenotes-illumina-sequencing.jpg)

**그림 5-11. Illumina 합성 기반 시퀀싱(SBS).** Illumina 시퀀싱의 네 가지 핵심 단계입니다. (1) 라이브러리 제작 과정의 DNA 단편화(DNA fragmentation)와 어댑터 연결(adapter ligation), (2) 동일한 DNA 복제본으로 이루어진 클론 클러스터(clonal cluster)를 형성하기 위한 플로우 셀 위의 브리지 증폭(bridge amplification), (3) 형광 표지된 가역 종결 뉴클레오타이드(reversible-terminator nucleotide)의 반복적인 편입과 광학 영상 획득(optical imaging), (4) 숏리드 정렬을 통한 서열 재구성으로 이어집니다. Source: Microbe Notes, [Illumina Sequencing](https://microbenotes.com/illumina-sequencing/). License: Used with attribution.

**강점**:
- **높은 처리량**: 한 번의 시퀀싱 run으로 수천억 염기를 생성할 수 있습니다
- **낮은 비용**: 30× depth 기준 인간 genome 전체에 약 USD 600–1,000 수준입니다
- **높은 정확도**: 오류율이 약 0.1%로 생어 시퀀싱과 비슷한 수준입니다
- **성숙한 생태계**: 널리 쓰이고 있으며 잘 정립된 분석 도구가 풍부합니다

**한계**:
- **짧은 read**: 보통 150–300 염기쌍 길이여서 반복 영역이나 복잡한 structural variant를 규명하기 어렵습니다
- **PCR 증폭**(PCR amplification): 클러스터 형성 단계에서 증폭 편향(amplification bias)이 생길 수 있습니다

**적합한 활용**:

Illumina는 전장 유전체 시퀀싱(whole-genome sequencing, WGS), 전장 엑솜 시퀀싱(whole-exome sequencing, WES, 단백질 코딩 영역만 선택적으로 시퀀싱), SNP와 작은 indel 발굴, RNA 시퀀싱, 임상 진단 등 대부분의 유전체학 응용에서 표준으로 쓰입니다. 많은 시료를 합리적인 비용으로 정확하게 시퀀싱해야 할 때 Illumina는 여전히 핵심 선택지입니다.

### PacBio Revio: 정확도가 높은 롱리드(3세대)

**작동 원리**:

Pacific Biosciences(PacBio)는 **단일 분자 실시간 시퀀싱**(Single-Molecule Real-Time sequencing, SMRT 시퀀싱)을 사용합니다. 증폭된 클러스터를 읽는 Illumina와 달리 PacBio는 개별 DNA 분자를 실시간으로 읽어 냅니다.

핵심 원리는 다음과 같습니다.

1. DNA를 복제하는 분자 기계인 DNA 중합효소(DNA polymerase) 한 분자를 **zero-mode waveguide**(ZMW, 바닥의 극히 작은 영역에서 발생하는 형광 신호를 선택적으로 검출하는 미세한 well 형태의 나노 구조) 바닥에 고정합니다(**그림5-12b**)
2. 단일 DNA 분자가 이 중합효소에 결합해 있습니다
3. 중합효소가 합성 중인 DNA 가닥에 염기를 붙일 때마다 형광 표지 뉴클레오타이드가 결합 순간 짧게 빛을 냅니다(**그림5-12c**)
4. ZMW 바닥의 검출기가 이 빛의 섬광을 실시간으로 기록해 서열을 판별합니다(**그림5-13**)

![Well이 있는 칩, 바닥에 효소와 DNA가 있는 well의 단면, 염기마다 색이 다른 빛의 펄스](../assets/figures/ch05_fig12_one_molecule_in_a_well.png)

**그림 5-12. Well 하나에 분자 하나.** (a) 장비에 넣는 칩인 SMRT Cell과 그 일부를 확대한 모습입니다. (b) Well 하나의 단면입니다. 아래에서 비추는 빛은 가장 아랫부분에만 닿습니다. 효소가 붙잡은 염기는 그곳에서 빛나고 위쪽의 염기는 어둡습니다. (c) 한 well에서 시간에 따라 나타난 섬광입니다. 색마다 염기가 다르며 색의 순서가 서열입니다. 곡선은 모의로 만들었습니다.

![ZMW(zero-mode waveguide) 내부에서 이루어지는 PacBio 단일 분자 실시간 시퀀싱의 원리](../assets/figures/microbenotes-pacbio-sequencing.jpg)

**그림 5-13. PacBio 단일 분자 실시간(SMRT) 시퀀싱.** 단일 DNA 중합효소가 ZMW(zero-mode waveguide) 바닥에 고정되어 있습니다. ZMW는 바닥에서 결합 중인 뉴클레오타이드의 형광만 감지하는 나노 크기 well입니다. 중합효소가 원형 SMRTbell 주형(circular template)을 따라 상보 가닥(complementary strand)을 합성할 때 짧은 빛의 펄스가 동일한 DNA 주형을 반복적으로 읽는 여러 pass에 걸쳐 실시간으로 기록되어 정확도가 높은 롱리드를 만들어 냅니다. Source: Microbe Notes, [PacBio Sequencing](https://microbenotes.com/pacbio-sequencing/). License: Used with attribution.

최신 PacBio 장비인 **Revio**(2022년 출시)는 칩 하나에 2,500만 개(25 million)의 ZMW를 탑재해(**그림5-12a**) DNA 분자 2,500만 개(25 million)를 동시에 시퀀싱합니다. 또한 개선된 시퀀싱 chemistry(SPRQ)를 도입해 더 적은 초기 DNA량으로 더 높은 정확도를 달성합니다.

PacBio는 **HiFi read**(High-Fidelity read)를 생성합니다. DNA 분자를 고리 형태로 만들어 원형으로 여러 번 반복 시퀀싱함으로써(**그림5-14a**) 긴 read 길이(약 15,000–20,000 염기쌍)와 높은 정확도(>99.9%, Q30)를 동시에 달성합니다.

![양 끝이 고리로 닫힌 DNA 분자와 두 방향의 pass, 오류가 흩어진 pass 10개와 최종 read](../assets/figures/ch05_fig14_many_passes_one_read.png)

**그림 5-14. 여러 pass에서 정확한 read 하나로.** (a) 양 끝의 고리가 두 가닥을 이어 원을 만듭니다. 효소는 원을 돌며 두 가닥을 번갈아 읽습니다. 화살표로 pass 여덟 번을 그렸습니다. (b) 같은 분자를 열 번 읽은 결과입니다. 붉은 상자는 틀리거나 빠진 염기입니다. 오류의 위치가 서로 달라서 각 위치에서 가장 많이 나온 염기가 맞는 염기입니다. 서열은 가상의 예입니다.

아래 애니메이션은 하나의 원형 분자를 열 번 반복해 읽는 과정을 보여 줍니다. 한 번의 pass마다 몇몇 염기를 놓치거나 잘못 읽지만 오류는 매번 서로 다른 위치에서 발생합니다. 따라서 각 위치에서 가장 자주 관찰된 염기를 선택하면 단일 pass보다 훨씬 정확한 서열을 얻을 수 있습니다(**그림5-14b**). 여기서는 모든 염기가 잘 보이도록 원형 분자의 각 가닥에 염기 14개만 표시했습니다.

<iframe src="../assets/animations/hifi-passes.html" title="PacBio HiFi 시퀀싱이 원형 DNA 분자 하나를 반복해 읽는 과정" loading="lazy" style="display:block;width:100%;height:556px;margin:1.5em 0 1em;border:0">

![PacBio HiFi 시퀀싱이 원형 DNA 분자 하나를 반복해 읽는 과정](../assets/animations/hifi-passes.png)

</iframe>

**강점**:
- **길고 정확한 read**: 숏리드 시퀀싱으로 풀지 못하는 반복 영역을 정밀하게 규명합니다
- **Structural variant 검출**: 큰 insertion, deletion, 재배열을 한 번에 가로질러 정확하게 읽어 냅니다
- **후성유전 정보**(epigenetic information): 시퀀싱과 동시에 DNA 메틸화(methylation) 양상을 검출할 수 있습니다
- **PCR 증폭 불필요**: native DNA(PCR 증폭을 거치지 않아 원래의 화학적 변형 정보를 보존하고 있는 시료 유래 DNA) 분자를 그대로 읽어 증폭 편향을 피합니다

**한계**:
- **상대적으로 높은 비용**: 2024년 기준 PacBio의 정가는 genome당 USD 500 바로 아래 수준으로, Illumina 최대형 장비의 시퀀싱 시약 비용(약 USD 200)보다 높습니다
- **낮은 처리량**: Illumina만큼 많은 genome을 동시에 처리하지는 못합니다
- **더 많은 DNA 필요**: 라이브러리 제작에 대체로 시퀀싱에 필요한 초기 DNA가 더 많이 필요합니다

**적합한 활용**:

PacBio는 참조 서열 없이 genome을 처음부터 조립하는 *de novo* genome assembly, structural variant 검출, 동원체(centromere)와 텔로미어(telomere) 같은 반복 영역 시퀀싱, 구조적으로 복잡한 genome 영역 분석에 강점을 보입니다. T2T-CHM13 genome 역시 그동안 접근하지 못했던 영역을 완성하기 위해 PacBio HiFi read에 크게 의존했습니다.

### Oxford Nanopore: ultra-long read와 휴대형 시퀀싱(3세대)

**작동 원리**:

Oxford Nanopore는 전혀 다른 방식을 택합니다. 화학적 또는 광학적 검출 대신 전류를 이용합니다.

핵심 원리는 다음과 같습니다.

1. **나노포어**(nanopore)라 불리는 미세한 구멍 형태의 단백질 구조를 막에 끼워 넣습니다
2. 이 구멍을 통해 전류가 흐릅니다
3. 단일 가닥 DNA가 나노포어를 통과합니다(**그림5-15a**)
4. 염기들이 지나갈 때마다 전류 흐름을 고유한 방식으로 변화시킵니다(**그림5-15b**)
5. 전류 변화 양상을 분석해 DNA 서열을 알아냅니다(**그림5-16**)

![막 속의 나노포어와 모터 단백질과 DNA 가닥, 여섯 단계의 전류, 단계마다 좁은 부분에 놓인 염기](../assets/figures/ch05_fig15_current_through_a_pore.png)

**그림 5-15. 나노포어를 지나는 가닥과 전류.** (a) 모터 단백질이 두 가닥을 풀어 한 가닥을 나노포어로 보냅니다. 이온이 가닥 옆을 지나면서 전류가 흐릅니다. (b) 가닥이 한 염기씩 움직일 때마다 전류가 바뀝니다. (c) (b)의 여섯 단계에서 나노포어 안에 있는 염기입니다. 진한 색이 좁은 부분에 놓인 염기이며 여기서는 3개를 그렸습니다. (b)의 음영은 단계를 구분할 뿐이며 전류는 모의로 만들었습니다.

아래 애니메이션은 DNA 가닥과 전류 신호를 나란히 보여 줍니다. 구멍의 가장 좁은 지점에 인접한 염기 여러 개가 동시에 놓여 있으므로(**그림5-15c**) 가닥이 한 염기씩 이동할 때마다 나노포어를 통과하는 이온의 흐름이 제한되는 정도가 달라지면서 전류가 새로운 수준으로 계단처럼 바뀝니다. 소프트웨어는 이 전류 수준의 연속 변화를 읽어 가닥이 이동하는 도중에 실시간으로 염기를 판별합니다.

<iframe src="../assets/animations/nanopore-current.html" title="DNA 가닥이 나노포어를 통과하며 전류를 변화시키는 과정" loading="lazy" style="display:block;width:100%;height:554px;margin:1.5em 0 1em;border:0">

![DNA 가닥이 나노포어를 통과하며 전류를 변화시키는 과정](../assets/animations/nanopore-current.png)

</iframe>

![DNA 통과와 이온 전류 변화를 보여 주는 Oxford Nanopore 시퀀싱 원리](../assets/figures/microbenotes-nanopore-sequencing.jpg)

**그림 5-16. Oxford Nanopore 시퀀싱 기술.** (1) 모터 단백질(motor protein)이 이중 가닥 DNA를 풀어 이온 전류(ionic current)가 흐르는 막 속 나노포어로 단일 가닥을 통과시킵니다. (2) DNA 가닥이 나노포어를 지날 때 포어 내부에 놓인 여러 인접 뉴클레오타이드의 조합에 따라 특유의 이온 전류 변화가 일어나며 소프트웨어가 이를 실시간으로 분석해 DNA 서열을 판별합니다. Source: Microbe Notes, [Oxford Nanopore Sequencing](https://microbenotes.com/oxford-nanopore-sequencing/). License: Used with attribution.

**강점**:
- **Ultra-long read**: 100만 염기쌍(1 million bp)을 넘는 read를 생성할 수 있어 현존 시퀀싱 기술 중 read 길이가 가장 깁니다
- **실시간 분석**: 시퀀싱이 진행되는 동시에 데이터가 스트리밍되어 즉각 분석할 수 있습니다
- **휴대형 장비**: MinION 시퀀서는 USB 드라이브 크기 정도여서 어디서나 시퀀싱할 수 있습니다(에볼라 유행 감시, 남극 연구, 심지어 국제우주정거장에서도 사용되었습니다)
- **증폭이나 복잡한 전처리 불필요**: 최소한의 처리만으로 native DNA를 바로 시퀀싱할 수 있습니다

**한계**:
- **상대적으로 높은 오류율**: 과거에는 5–10% 수준이었으나 머신러닝을 적용한 최신 base calling 알고리즘으로 크게 개선되었습니다
- **덜 성숙한 기술**: Illumina나 PacBio에 비해 여전히 빠르게 변화하고 있습니다

**적합한 활용**:

Nanopore는 신속한 결과, ultra-long read, 현장 시퀀싱이 필요한 상황에 뛰어납니다. 감염병 유행 감시, 신속 임상 진단, 환경 시료 채취, 매우 복잡한 genome 영역 규명, 시료 전처리 시설이 제한된 환경에서의 연구가 대표적입니다. T2T 프로젝트에서도 ultra-long Nanopore read를 활용해 거대한 반복 영역 전체를 가로지르고 genome assembly의 scaffolding(서열 조각의 순서와 방향을 결정하고 연결하는 과정)에 필요한 정보를 확보했습니다.

---

## 플랫폼별 기술 비교

시퀀싱 플랫폼을 고를 때는 생물학적 질문에 맞추어 read 길이, 염기별 판정 정확도, 처리량, 비용 사이의 균형을 따져 보아야 합니다(**그림5-17**, **표5-1**).

![세 플랫폼의 read 길이와 정확도, 염기 1,000개에서 예상되는 오류](../assets/figures/ch05_fig17_length_and_accuracy.png)

**그림 5-17. Read 길이와 정확도.** (a) 가로축의 눈금 한 칸은 10배 차이입니다. Oxford Nanopore의 왼쪽이 흐려지는 것은 훨씬 짧은 read도 나온다는 뜻입니다. (b) 네모 하나가 염기 하나입니다. 정확도가 99.9%이면 1,000개 중 1개가 틀립니다. 95–99%이면 10–50개가 틀립니다. 진한 붉은색은 처음 10개이고 옅은 붉은색은 나머지 40개입니다. 값은 **표5-1**과 같습니다.

**표 5-1. Read 길이, 정확도, 비용, 주요 응용 분야에 따른 대표 차세대 시퀀싱 플랫폼 비교.**

| **플랫폼** | **Read 길이** | **정확도** | **Genome당 비용** | **핵심 강점** | **최적 활용** |
|--------------|-----------------|--------------|---------------------|------------------|--------------|
| **Illumina** | 150–300 bp | ~99.9%(Q30) | USD 600–1,000 | 높은 처리량, 낮은 비용, 검증된 신뢰도 | 일상적 WGS/WES, variant calling, 대부분의 임상 응용 |
| **PacBio Revio** | 15,000–20,000 bp | ~99.9%(Q30) HiFi | ~USD 500(정가) | 롱리드 + 높은 정확도 | Genome assembly, structural variant, 반복 영역 |
| **Oxford Nanopore** | 100만 bp 초과(>1 million bp)도 가능 | ~95–99%(지속 개선 중) | 가변적 | Ultra-long read, 실시간, 휴대성 | 복잡한 영역, 신속 진단, 현장 시퀀싱 |

---

## NGS가 바꾼 유전학

### 단일 유전자에서 전장 유전체로의 확장

NGS 이전에는 여러 환자에서 유전자 하나를 시퀀싱하는 일도 대형 연구 과제였습니다(**그림5-18a**). NGS는 수천 명을 대상으로 약 20,000개 단백질 코딩 유전자의 엑손 영역(전장 엑솜 시퀀싱, **그림5-18b**)이나 30억 염기쌍(3 billion bp) 전체(전장 유전체 시퀀싱, **그림5-18c**)를 시퀀싱하는 일을 일상으로 만들었습니다.

NGS는 또한 질환이 있는 사람과 없는 사람 수천 명의 유전적 variant를 비교해 위험 요인을 찾는 **전장 유전체 연관 분석**(genome-wide association study, GWAS)의 힘을 크게 키웠습니다(**그림5-18d**). 대부분의 GWAS는 저비용 유전형 분석 칩(genotyping chip)으로 미리 선정한 variant 집합의 genotype을 측정하고 NGS로 시퀀싱한 genome을 참조하여 직접 측정하지 않은 그 사이의 variant genotype을 통계적으로 추정(genotype imputation)합니다(**그림5-18e**). 당뇨병, 심장 질환, 조현병을 비롯한 수백 가지 질환의 유전적 위험 variant가 GWAS를 통해 규명되었습니다.

![유전자 하나, 많은 유전자, 전체를 색칠한 인간 염색체, 질환이 있는 사람과 없는 사람, 시퀀싱한 genome으로 채운 칩의 염기](../assets/figures/ch05_fig18_from_one_gene_to_the_genome.png)

**그림 5-18. 유전자 하나에서 genome 전체로.** (a–c) 인간 염색체 24개에서 읽는 부분을 색으로 나타냈습니다. (b)의 선은 개념을 보여 주며 유전자의 실제 위치가 아닙니다. (d) 질환이 있는 30명과 없는 30명 가운데 variant를 지닌 사람(붉은색)입니다. (e) 칩은 일부 위치만 읽습니다. 그 위치의 염기가 같은 genome(검은 테두리)을 찾아 그 사이의 염기를 추정합니다. (d)와 (e)는 가상의 예입니다.

### Variant 카탈로그의 구축

NGS는 인간 유전적 변이를 체계적으로 목록화하는 길을 열었습니다. **dbSNP** 데이터베이스에는 현재 11억 개(1.1 billion)가 넘는 variant가 기록되어 인간이 유전적으로 어떻게 다른지 보여 주는 포괄적 지도를 이룹니다. 이 변화는 유전자에 대한 개념도 바꾸어 놓았습니다. 이제 유전자는 고정된 단일 서열이 아니라 여러 allele이 존재할 수 있는 genome상의 locus로 이해됩니다. 여기서 allele은 특정 locus에서 관찰되는 서로 다른 서열 형태를 의미합니다.

### 임상 진단

NGS는 유전체 의학을 연구실에서 진료실로 끌어왔습니다. 전장 엑솜 시퀀싱(WES)은 이제 희귀 유전 질환의 표준 진단 도구로 자리 잡아 전체 사례의 25–50%에서 원인을 찾아냅니다(**그림5-19a**).

주목할 만한 초기 사례로 2010년 연구진은 서로 형제자매 관계인 환자 2명과 혈연관계가 없는 환자 2명, 총 4명의 환자만으로 WES를 수행해 밀러 증후군(Miller syndrome)의 원인을 규명했습니다. 네 사람 모두에서 두 개의 rare variant를 지닌 유전자는 *DHODH* 단 하나뿐이었고(**그림5-19b**) 그전까지 이 질환과 연결된 적이 전혀 없던 유전자였습니다. 전통적 방법으로는 수십 년이 걸렸을 발견이 NGS로 불과 몇 달 만에 이루어진 것입니다.

![원인을 찾았는지에 따라 색칠한 환자 100명, 환자 네 명의 유전자 격자와 공통된 유전자 하나](../assets/figures/ch05_fig19_finding_the_cause.png)

**그림 5-19. 희귀 질환의 원인 찾기.** (a) 엑솜 시퀀싱은 연구에 따라 환자 100명 중 25–50명에서 원인을 찾습니다. 초록색은 원인을 찾은 환자, 옅은 초록색은 일부 연구에서만 찾은 비율, 회색은 찾지 못한 환자입니다. (b) 색칠한 네모는 환자가 rare variant를 두 개 지닌 유전자입니다. 환자마다 이런 유전자가 여럿 있지만 네 명 모두에서 색칠된 것은 *DHODH*(붉은색)뿐입니다. 다른 유전자와 그 배치는 가상의 예입니다.

PacBio의 롱리드는 숏리드 시퀀싱이 놓치는 structural variant와 복잡한 genome 영역의 mutation을 드러냄으로써 진단 성능을 한층 더 향상시켰습니다.

### 인간 유전체의 완성

어쩌면 가장 극적인 성과는 NGS, 특히 PacBio와 Nanopore의 롱리드 시퀀싱이 마침내 인간 genome을 완성했다는 점입니다. T2T-CHM13 프로젝트는 이 기술들을 활용해 HGP가 시퀀싱하지 못했던 genome의 8%를 채워 넣고 동원체, 텔로미어, 그 밖의 반복성이 높은 영역을 모두 규명했습니다.

---

## 시퀀싱의 경제학

NGS의 파급력은 20년에 걸쳐 가파르게 떨어진 시퀀싱 비용 추이에서 한눈에 확인할 수 있습니다(**그림5-20**).

- **2001년**(HGP 초안): genome당 약 3억 달러(USD 300 million)
- **2007년**(초기 NGS 플랫폼): genome당 약 1,000만 달러(USD 10 million)
- **2010년**: genome당 약 USD 50,000
- **2014년**: genome당 약 USD 1,000
- **2024년**: genome당 약 USD 500(Illumina 또는 PacBio)

![2001년부터 2022년까지 인간 genome당 시퀀싱 비용과 무어의 법칙을 비교한 NHGRI 로그 스케일 그래프](../assets/figures/nhgri-sequencing-cost-2022.jpg)

**그림 5-20. 시간에 따른 인간 genome 시퀀싱 비용 변화.** 미국 국립인간유전체연구소(National Human Genome Research Institute, NHGRI) 데이터는 2001년부터 2022년까지 인간 genome당 시퀀싱 비용(초록선)이 무어의 법칙(흰선)에 비해 얼마나 빠르게 하락했는지 보여 줍니다. NGS 기술이 널리 보급된 2008년 이후 한 눈금 내려갈 때마다 비용이 10배 줄어드는 이 로그 스케일 그래프에서 시퀀싱 비용은 무어의 법칙보다 훨씬 가파르게 떨어졌습니다. Source: National Human Genome Research Institute, [DNA Sequencing Costs: Data](https://www.genome.gov/about-genomics/fact-sheets/DNA-Sequencing-Costs-Data). License: CC0 1.0 (US Government work).

컴퓨터 기술 발전 속도(무어의 법칙)를 훨씬 웃도는 이 기하급수적 비용 감소는 유전체학을 소수 기관의 거대 프로젝트에서 일상적 임상 현실로 바꾸어 놓았습니다.

---

## 현장에서의 점검 사항

연구나 임상 현장에서 NGS 데이터를 접할 때는 다음 네 가지를 살펴야 합니다.

**어떤 시퀀싱 플랫폼을 사용했을까요?** 플랫폼에 따라 read 길이, 오류 특성, 신뢰성 있게 검출할 수 있는 variant 유형이 결정됩니다.

**시퀀싱 depth는 어느 수준일까요?** 평균 read depth가 높을수록(30× 이상) variant calling의 신뢰도가 높아지며 특히 rare variant나 암의 체세포 variant(somatic variant)를 찾을 때 중요합니다(**그림5-21b**).

**시퀀싱 표적은 무엇일까요?** 전장 유전체, 전장 엑솜, 표적 패널(targeted panel) 중 어느 방식인지에 따라 coverage 양상과 민감도(sensitivity)가 달라집니다(**그림5-21a**).

![전장 유전체, 엑솜, 유전자 패널에서 같은 두 유전자를 덮는 read, 두 가지 depth에서 드문 variant를 지닌 read](../assets/figures/ch05_fig21_target_and_depth.png)

**그림 5-21. 표적과 depth.** (a) 유전자 두 개가 있는 같은 영역의 read 수입니다. 상자는 엑손입니다. 전장 유전체는 고르게 덮입니다. 엑솜에서는 모든 유전자의 엑손에 read가 있고 패널에서는 고른 유전자에만 있습니다. 점선은 read가 덮은 부분의 평균 depth입니다. (b) 네모 하나가 한 위치의 read 하나이고 붉은 read에는 분자의 10%에만 있는 variant가 들어 있습니다. Depth가 30×이면 read 약 3개가 예상되어 오류와 구별하기 어렵습니다. 300×이면 약 30개가 예상됩니다. 모의로 만든 자료입니다.

**정렬에 어떤 reference genome을 사용했을까요?** GRCh38에 정렬한 결과는 특히 복잡한 영역에서 T2T-CHM13이나 pangenome을 사용한 결과와 다를 수 있습니다.

시퀀싱 플랫폼, read depth(인간 WGS에서는 일반적으로 평균 30× 이상이며 Q30은 염기 판정 정확도 99.9%에 해당), 시퀀싱 대상 영역의 선택 전략, reference assembly라는 네 가지 기본 요소를 이해하면 원시 시퀀싱 데이터를 해석 가능한 근거로 바꿀 수 있습니다. 순차적인 생어 반응을 대규모 병렬화로 대체한 NGS는 인간 genome 시퀀싱 비용을 약 3억 달러(USD 300 million)에서 약 USD 500–1,000 수준으로 낮추면서 상호 보완적인 기술 생태계로 분화했습니다. 일상적인 임상 및 집단 variant calling을 담당하는 고처리량 Illumina 숏리드(150–300 bp)와 더불어 반복 서열을 가로지르고 structural variant를 규명하며 native DNA의 메틸화까지 직접 읽어 내는 단일 분자 PacBio HiFi(약 15–20 kb, >99.9% 정확도)와 Oxford Nanopore(1 Mb 초과도 가능, 실시간 및 휴대형) 롱리드가 그 축을 이룹니다(**그림5-22**).

![Variant, 반복 서열, 메틸기가 있는 영역, Illumina와 PacBio HiFi와 Oxford Nanopore의 신호와 read](../assets/figures/ch05_fig22_one_region_three_platforms.png)

**그림 5-22. 세 플랫폼으로 본 같은 영역.** 맨 위가 살펴볼 영역입니다. 붉은색은 variant이고 남색 동그라미는 메틸기입니다. (a) Illumina는 복제본으로 이루어진 클러스터의 사진을 찍습니다. 숏리드에서 variant는 보이지만 반복 서열의 read(흰색)는 위치가 불확실합니다. (b) PacBio는 분자 하나하나의 섬광을 기록합니다. 롱리드는 반복 서열을 가로지르고 메틸기도 보여 줍니다. (c) Oxford Nanopore는 나노포어의 전류를 기록합니다. 가장 긴 read는 이 영역 밖까지 이어지고(뾰족한 끝) 메틸기도 보여 주지만 오류(검은 선)가 더 많습니다. 길이는 축척대로 그리지 않았습니다.

시퀀싱 플랫폼을 고르고 나면 다음 전략적 결정이 기다립니다. 32억 염기쌍(3.2 billion bp) 전체를 읽을 것인지 아니면 단백질 코딩 엑손(exon)만 읽을 것인지 선택하고 원시 read를 필터링된 variant call set으로 변환하는 과정을 6장에서 살펴봅니다.

