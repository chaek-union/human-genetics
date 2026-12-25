# 26장. 역방향 유전학: 유전자에서 기능까지

Burden 검정(burden test)을 수행해 뇌전증(epilepsy) 환자군에서 *SCN2A*의 loss-of-function mutation이 enrichment를 보인다는(기대보다 유의하게 많이 나타난다는) 사실을 발견했습니다. 이 유전자가 중요하다는 확신은 꽤 큽니다. 하지만 *어떻게* 중요할까요? *SCN2A*는 뉴런에서 실제로 어떤 일을 할까요? 이 유전자가 소실되면 무슨 일이 벌어질까요? 기능을 되살려 문제를 고칠 수 있을까요?

바로 이러한 질문에 답하는 분야가 **역방향 유전학**(reverse genetics)입니다. 표현형(phenotype)에서 출발해 유전자를 찾아가는 대신 이미 알고 있는 유전자나 특정 variant에서 출발해 이를 의도적으로 조작하고 어떤 결과가 나타나는지 관찰합니다.

순방향 유전학(forward genetics)이 질환에서 유전자로 이끌었다면 역방향 유전학은 유전자에서 기전으로 이끌어 줍니다.

---

## 역방향 유전학의 논리

역방향 유전학은 본질적으로 유전자를 대상으로 수행하는 통제된 실험입니다. 유전자 하나를 고른 뒤 이를 변화시키고(제거, 활성화, 편집) 그 결과를 관찰합니다. 목표는 인과관계를 확립하는 것입니다. 이 유전자가 우리가 관심 있는 표현형을 실제로 *일으킬까요*?

효모, 초파리, 마우스 같은 모델 생물(model organism)에서는 수십 년 전부터 역방향 유전학이 활용되어 왔습니다. 과학자들은 유전자의 기능을 이해하기 위해 유전자를 결실시키거나 과발현하거나 mutant 형태로 교체할 수 있었습니다. 하지만 인간을 대상으로 이런 실험을 직접 수행할 수는 없으므로 대신 다음 세 가지 접근법을 사용합니다.

1. **세포 모델**(인간 유도 만능 줄기세포[induced pluripotent stem cell, iPSC], 환자 유래 세포, 오가노이드[organoid])
2. **동물 모델**(마우스, 제브라피시, 경우에 따라 비인간 영장류)
3. **계산 기반 예측**(computational prediction, wet-lab 실험을 직접 수행할 수 없는 경우)

핵심 발상은 같습니다. 유전자의 기능이나 발현을 의도적으로 변화시키는 perturbation을 가하고 무엇이 달라지는지 측정하는 것입니다.

---

## 고전적 역방향 유전학 접근법

현재 분야를 주도하는 CRISPR를 살펴보기 전에 유전자 조작의 기본 유형부터 짚고 넘어갑시다. 도구는 달라졌지만 이러한 전략은 여전히 역방향 유전학의 개념적 뼈대를 이룹니다.

### Loss of function: 유전자 소실의 결과

가장 단순한 역방향 유전학 실험은 유전자를 제거하고 어떤 기능이 망가지는지 관찰하는 것입니다.

**녹아웃**(knockout)은 유전자를 결실시키거나 단백질 코딩 서열(coding sequence, CDS)을 교란하거나 조기 종결 코돈(premature stop codon)을 도입하는 등의 방법으로 유전자 기능을 완전히 제거하는 방식입니다. 어떤 유전자를 녹아웃했을 때 치사성(lethality)이 나타나면 그 유전자가 생존에 필수적임을 알 수 있습니다. 뉴런이 활동전위(action potential)를 발화하지 못하는 것처럼 특정 결함이 나타나면 그 유전자가 정상 상태에서 맡고 있는 역할을 파악할 수 있습니다.

**녹다운**(knockdown)은 유전자 기능을 완전히 제거하는 대신 주로 RNA 간섭(RNA interference, RNAi)을 이용해 발현량을 줄이는 방식입니다. 작은 RNA 분자가 표적 유전자의 mRNA에 결합해 분해를 유도함으로써 단백질 생성량을 줄입니다. 녹다운은 완전 녹아웃이 치명적이거나 부분적인 loss of function을 검증하고 싶을 때 유용합니다.

예를 들어 마우스 뉴런에서 *Scn2a*를 녹아웃하면 나트륨 전류(sodium current)가 크게 감소하고 활동전위 생성이 저해되며 이를 통해 *Scn2a*가 뉴런의 흥분성(excitability)에 필수적인 나트륨 채널을 코딩한다는 사실이 드러납니다.

### Gain of function: 유전자 활성 증가의 결과

반대 접근법은 유전자 활성을 높였을 때 그것만으로 특정 표현형을 일으키기에 충분한지 확인하는 것입니다.

**과발현**(overexpression)은 대개 강한 프로모터(promoter) 아래에 유전자를 배치해 세포가 다량의 mRNA와 단백질을 만들도록 발현을 끌어올리는 방식입니다. 어떤 유전자를 과발현했을 때 과도한 세포 분열 같은 표현형이 유발된다면 이 유전자가 해당 과정을 촉발하는 데 충분조건임을 알 수 있습니다.

**이소성 발현**(ectopic expression)은 정상적으로는 발현되지 않는 조직이나 발달 단계에서 유전자를 활성화하는 방식입니다. 예를 들어 피부 세포에서 신경 전사인자(transcription factor)를 발현시켰을 때 세포가 뉴런으로 재프로그래밍(reprogramming)된다면 이 인자만으로도 세포에 뉴런으로서의 세포 정체성(neural identity)을 부여할 수 있음을 보여 줍니다.

두 접근법 모두 충분조건을 검증합니다. *이 유전자 하나만으로 특정 결과를 만들어 낼 수 있을까요?*

### 조건부 및 유도성 시스템: 시기와 위치 제어

때로는 유전자 조작이 일어나는 시점과 조직을 정밀하게 제어해야 합니다. 초기 발달에 필수적인 유전자를 처음부터 녹아웃하면 성체에서의 역할을 연구하기도 전에 배아가 사망할 수 있습니다. 이때 원하는 시점에 유전자를 켜거나 끌 수 있는 조건부 시스템(conditional system)이 해법이 됩니다.

**유도성 발현**(inducible expression)은 약물 투여 같은 외부 신호로 유전자 발현을 활성화하거나 억제(gene silencing)합니다. 예를 들어 테트라사이클린(tetracycline, Tet-On/Tet-Off) 시스템은 독시사이클린(doxycycline)으로 유전자 발현을 조절합니다. Tet-On 시스템에서는 약물을 첨가하면 유전자가 켜지고 빼면 꺼지며(Tet-Off에서는 반대로 작동) 이를 통해 시간에 따른 효과를 연구할 수 있습니다.

**Cre-loxP 재조합**(recombination)은 주로 마우스에서 쓰이는 영리한 유전학적 기법입니다. 유전자 양옆에 같은 방향의 짧은 DNA 서열인 *loxP* 부위를 배치한 뒤 특정 조직에서만 Cre 재조합효소(recombinase)를 발현시킵니다. Cre는 *loxP* 부위 사이의 DNA를 잘라내어 유전자를 결실시키되 Cre가 발현되는 조직에서만 작용하므로 조직 특이적 녹아웃(tissue-specific knockout)을 만들 수 있습니다.

이 도구들은 지난 30년 동안 마우스 유전학의 핵심 수단으로 활약해 왔습니다. 지금도 널리 쓰이지만 최근에는 한층 높은 정밀도를 얻기 위해 CRISPR 기반 방법과 결합되는 경우가 많습니다.

---

## CRISPR: 역방향 유전학의 통합 플랫폼

CRISPR는 판도를 완전히 바꾸어 놓았습니다. 녹아웃용 시스템, 과발현용 시스템, 후성유전적 변형(epigenetic modification)용 시스템을 각각 따로 써야 했던 과거와 달리 CRISPR는 이 모든 작업을 수행할 수 있는 단일 프로그래밍 가능 플랫폼을 제공합니다([Zhang et al. 2025, Genomics, Proteomics & Bioinformatics](https://doi.org/10.1093/gpbjnl/qzaf034)).

핵심 원리는 단순합니다. 가이드 RNA(guide RNA, gRNA)가 Cas 단백질을 특정 DNA 서열로 안내하며 그다음 어떤 변화가 일어나는지는 어떤 버전의 Cas를 쓰느냐에 달려 있습니다(**그림26-1**).

![유전체, 후성유전체, 전사 조절 및 전사체 RNA 편집을 아우르는 다섯 가지 CRISPR-Cas 기술 모식도](../assets/figures/ch26_fig01_crispr_cas_innovations.png)

**그림 26-1. CRISPR–Cas 시스템 기술 혁신 개관.** 고전적 Cas9 이중가닥 DNA 절단(DSB)을 넘어 확장된 다섯 가지 주요 유전자 perturbation 기법입니다. (a) 염기 편집기(base editor)는 nickase Cas9(nCas9, 연한 남색)에 탈아미노효소(deaminase, 호박색)를 융합해 이중가닥 절단 없이 좁은 편집 구간에서 표적 단일 염기 치환(C>T, A>G)을 유도합니다. (b) 프라임 편집기(prime editor)는 nCas9에 역전사효소(RT, 산호색)와 pegRNA를 결합해 이중가닥 절단 없이 모든 염기 치환, insertion, deletion을 기록합니다. (c) 후성유전체 편집기(epigenome editor)는 촉매 활성을 없앤 Cas9(dCas9, 회색)에 DNA 메틸화/탈메틸화 효소나 히스톤 변형 효소(청록색)를 연결해 유전되는 후성유전적 침묵(CRISPRoff) 또는 활성화(CRISPRon)를 일으킵니다. (d) 전사 조절 도구(CRISPRi/CRISPRa)는 dCas9에 KRAB(CRISPRi, 연한 산호색) 또는 VP64(CRISPRa, 연한 청록색) 조절 도메인을 융합해 프로모터와 인핸서를 가역적으로 제어합니다. (e) 전사체(RNA) 편집기는 RNA 유도 Cas13(연한 산호색)으로 표적 RNA를 분해하거나 dCas13에 탈아미노효소(호박색)를 융합해 DNA를 자르지 않고 일시적 RNA 염기 치환을 수행합니다. 출처: Zhang, Y. et al. (2025). CRISPR–Cas system: Revolutionary technology in biological research and medical applications. *Genomics, Proteomics & Bioinformatics*, 23(1):qzaf008 ([DOI](https://doi.org/10.1093/gpbjnl/qzaf008)) 기반으로 재작도. License: CC BY 4.0.

### CRISPR 녹아웃: DNA 절단

가장 먼저 개발된 CRISPR 응용법은 표적 부위에서 DNA 두 가닥을 모두 절단하는 **Cas9**을 사용합니다. 세포는 절단된 부위를 수복하려 하지만 이 과정에서 흔히 오류가 생겨 몇 개의 염기가 삽입되거나 결실됩니다. 단백질 코딩 영역에서 3의 배수가 아닌 insertion이나 deletion이 발생하면 해독틀(reading frame)이 어긋나 조기 종결 코돈이 만들어지고 결국 유전자 기능이 소실될 수 있습니다.

이 방식은 이제 인간 세포에서 녹아웃을 제작하는 표준 방법입니다. 관심 유전자를 표적으로 하는 가이드 RNA를 설계해 Cas9과 함께 전달하고 며칠 기다리면 됩니다. 대부분의 세포에 frameshift mutation이 생기며 이 가운데 유전자가 완전히 불활성화된 세포를 선별할 수 있습니다.

예를 들어 CRISPR를 사용해 인간 iPSC 유래 뉴런에서 *SCN2A*를 녹아웃한 결과 나트륨 전류의 현저한 감소가 확인되어 마우스 실험 결과를 인간 세포에서도 검증할 수 있었습니다.

### 염기 편집과 프라임 편집: 정밀한 서열 변경

때로는 유전자를 완전히 망가뜨리는 대신 단일 뉴클레오타이드를 바꾸는 것처럼 특정 mutation을 정확히 도입하고 싶을 때가 있습니다.

**염기 편집기**(base editor)는 한 DNA 염기를 다른 염기로 화학적으로 전환하는 효소를 변형 Cas9에 융합한 도구입니다. 대표적인 유형은 두 가지입니다.

- **시토신 염기 편집기**(cytosine base editor, CBE): C → T(반대 가닥에서는 G → A)로 전환합니다.
- **아데닌 염기 편집기**(adenine base editor, ABE): A → G(반대 가닥에서는 T → C)로 전환합니다.

이는 질환 mutation을 모델링하는 데 매우 유용합니다. 어떤 환자가 *SCN2A*에 C에서 T로 바뀌는 mutation을 지니고 있다면 염기 편집기로 배양 뉴런에 정확히 같은 변화를 도입해 채널 기능에 미치는 영향을 연구할 수 있습니다.

**프라임 편집기**(prime editor)는 한 걸음 더 나아갑니다. 이중 가닥 절단(double-strand break, DSB) 없이 작은 insertion, deletion, 또는 어떤 염기 간 치환도 수행할 수 있습니다. DNA 두 가닥 중 한 가닥만 절단합니다. 프라임 편집(prime editing)은 genome을 위한 "찾아 바꾸기" 기능에 비유할 수 있습니다. 표적 서열과 원하는 치환 서열을 지정하면 편집기가 새 서열을 써 넣습니다. 염기 편집보다 유연하지만 그만큼 구조도 복잡합니다.

아래 애니메이션은 동일한 18염기 단백질 코딩 구간에서 Cas9 녹아웃과 시토신 염기 편집을 비교합니다. 둘 다 PAM 서열 옆의 같은 가이드 RNA를 사용하지만 Cas9은 두 가닥을 모두 끊어 오류가 잦은 수복 과정에서 염기쌍 하나가 빠지며 조기 종결 코돈이 생기는 반면 염기 편집기는 DNA 한 가닥만 절단해 해독틀을 유지한 채 단일 C를 T로 전환합니다.

<iframe src="../assets/animations/cas9-cut-vs-base-edit.html" title="Cas9 녹아웃이 DNA 두 가닥을 모두 절단하는 반면 염기 편집기가 한 글자만 바꾸는 원리" loading="lazy" style="display:block;width:100%;height:577px;margin:1.5em 0 1em;border:0">

![Cas9 녹아웃이 DNA 두 가닥을 모두 절단하는 반면 염기 편집기가 한 글자만 바꾸는 원리](../assets/animations/cas9-cut-vs-base-edit.png)

</iframe>

### CRISPRa와 CRISPRi: 유전자 발현 제어

DNA를 전혀 편집하지 않고 유전자 발현량만 높이거나 낮추고 싶다면 어떻게 할까요?

이때 등장하는 것이 **dCas9**입니다. DNA를 자르지는 못하지만 표적 서열에 결합하는 능력은 그대로 유지한 "절단 불활성(dead)" Cas9입니다. dCas9 단독으로는 특별한 기능을 하지 못하지만 다른 단백질과 융합하면 프로그래밍 가능한 유전자 조절 도구로 탈바꿈합니다.

**CRISPR 활성화**(CRISPRa)는 dCas9에 전사 활성인자를 융합해 사용합니다. 이 복합체를 유전자의 프로모터로 안내하면 전사 기구(transcriptional machinery)를 불러모아 유전자를 켭니다. 본질적으로 표적 과발현과 같으며 DNA 서열을 바꾸지 않고 유전자 발현량을 끌어올립니다.

**CRISPR 억제**(CRISPRi)는 dCas9으로 전사를 차단합니다. dCas9 복합체가 프로모터에 자리 잡아 RNA 중합효소(RNA polymerase)의 전사를 물리적으로 방해하거나 KRAB 같은 전사 억제인자로 발현을 억제합니다. 가역적이고 세기 조절이 가능한 녹다운 방식입니다.

이러한 도구는 유전자 조절을 연구할 때 특히 영구적인 DNA 변형이 문제가 되는 상황에서 매우 강력합니다. 예를 들어 유전자 한 카피의 기능이 소실되어 나머지 정상 카피만으로는 충분한 유전자 산물을 생산하지 못하는 haploinsufficiency가 질환의 원인이라면 CRISPRa로 남아 있는 정상 카피의 발현을 높여 이상 표현형 회복(phenotypic rescue)을 시도할 수 있습니다.

### Cas13: RNA 표적 제어

대부분의 CRISPR 시스템은 DNA에 작용하지만 대신 RNA를 표적으로 삼는 **Cas13**도 있습니다.

Cas13은 genome을 건드리지 않고 특정 mRNA 전사산물(transcript)을 녹다운하는 데 쓸 수 있습니다. RNAi와 비슷하지만 프로그래밍 가능성과 특이성이 더 높습니다. 스플라이싱(splicing), 세포 내 위치 조절(localization), 안정성 같은 RNA 생물학 연구나 영구 편집을 피하고 싶은 일시적 유전자 발현 억제에 특히 유용합니다.

Cas13은 DNA 표적 시스템에 비해 비교적 최신 도구여서 활용 빈도는 아직 낮지만 CRISPR의 적용 범위를 전사체(transcriptome) 영역까지 넓히고 있습니다.

---

## 고처리량 역방향 유전학: 수천 개 유전자 동시 스크리닝

전통적인 역방향 유전학은 한 번에 유전자 하나씩 검증합니다. 하지만 20,000개 유전자 가운데 어떤 유전자가 특정 표현형에 영향을 미치는지 알고 싶다면 어떻게 해야 할까요? 이때 고처리량 스크리닝(high-throughput screening)이 등장합니다.

### Pooled CRISPR 스크리닝

**Pooled CRISPR 스크리닝**(pooled CRISPR screen)의 원리는 단순하면서도 강력합니다. Genome의 모든 유전자(또는 특정 경로의 모든 유전자)를 표적으로 삼는 가이드 RNA 라이브러리를 제작합니다. 이 라이브러리를 대규모 세포 집단에 전달해 각 세포가 가이드 RNA 하나를 받아 유전자 하나만 녹아웃되도록 합니다. 이어서 약물 처리나 특정 마커 기반 세포 분류 같은 선택압(selective pressure)을 가한 뒤 시퀀싱을 통해 어떤 가이드 RNA의 상대적 빈도가 증가했는지(enrichment) 또는 감소했는지(depletion) 확인합니다.

예를 들어 암세포 생존에 필수적인 유전자를 스크리닝한다고 가정해 봅시다. 수백만 개 세포에서 20,000개 유전자를 녹아웃한 뒤 몇 주간 배양합니다. 필수 유전자(essential gene)를 표적으로 하는 가이드 RNA를 가진 세포는 사멸하므로 해당 가이드 RNA의 상대적 빈도가 감소하는 반면 비필수 유전자를 표적으로 하는 가이드 RNA는 생존 세포 집단에서 계속 검출됩니다. 생존 세포에 포함된 가이드 RNA를 시퀀싱하면 세포 생존에 필요한 유전자의 순위 목록을 얻을 수 있습니다.

Pooled 스크리닝은 이제 일상적으로 쓰이는 강력한 도구로 자리 잡았으며 다음과 같은 대상을 발굴하는 데 활용되어 왔습니다.

- 약물 내성 유전자(drug resistance gene, 소실되었을 때 암세포를 치료제에 민감하게 만드는 유전자)
- 바이러스 감염의 숙주 인자(host factor, 바이러스가 복제하는 데 필요한 세포 유전자)
- 발달 조절인자(developmental regulator, 특정 세포 유형으로의 분화를 제어하는 유전자)

아래 애니메이션은 한 배양접시 안에서 네 가지 가이드 RNA(A, B, C, D)를 지닌 세포 16개가 14일간 자라는 모의실험을 보여 줍니다. 유전자별로 배양 용기를 따로 나누지 않아도 0일차와 14일차에 생존 세포의 가이드 바코드(barcode)를 시퀀싱하면 세포 사멸은 필수 유전자를 표적으로 하는 가이드 RNA A의 depletion으로, 빠른 세포 분열은 증식 억제 유전자를 표적으로 하는 가이드 RNA D의 enrichment로 드러납니다.

<iframe src="../assets/animations/pooled-crispr-screen.html" title="Pooled CRISPR 스크리닝이 세포 생존 차이를 가이드 RNA 수로 변환하는 과정" loading="lazy" style="display:block;width:100%;height:542px;margin:1.5em 0 1em;border:0">

![Pooled CRISPR 스크리닝이 세포 생존 차이를 가이드 RNA 수로 변환하는 과정](../assets/animations/pooled-crispr-screen.png)

</iframe>

### Perturb-seq: Perturbation과 전사체의 연결

Pooled 스크리닝은 *어느* 유전자가 표현형에 영향을 미치는지는 알려 주지만 *어떻게* 작용하는지는 알려 주지 않습니다. 이때 CRISPR perturbation과 단일세포 RNA 시퀀싱(single-cell RNA sequencing)을 결합한 **Perturb-seq**이 해답이 됩니다.

작업 흐름은 다음과 같습니다. Pooled CRISPR 라이브러리로 수천 개 유전자를 표적화한 뒤 전체 세포 집단에 단일세포 RNA-seq을 수행합니다. 각 세포의 전사체와 가이드 RNA 바코드 정보는 (1) 어떤 유전자가 perturbation의 표적이었는지와 (2) 해당 perturbation이 세포의 유전자 발현 프로그램(gene expression program)을 어떻게 바꾸었는지를 함께 알려 줍니다(**그림26-2**).

![마우스 뇌에서 수행하는 in vivo AAV-Perturb-seq의 실험 흐름과 단일핵 측정 결과](../assets/figures/Santinha2023-Nature-Figure1.png)

**그림 26-2. *In vivo* AAV-Perturb-seq 실험 설계.** AAV-Perturb-seq은 아데노 연관 바이러스(adeno-associated virus, AAV) 전달과 단일핵 RNA 시퀀싱(single-nucleus RNA sequencing)을 결합해 생체 내(*in vivo*) 직접 CRISPR 스크리닝을 가능하게 합니다. (a) Cas9 또는 dCas9-KRAB을 발현하는 마우스에 pooled gRNA 라이브러리를 담은 AAV 입자를 전신 주사한 뒤 뇌 영역 해부, 핵 분리, 그리고 세포의 전사체와 각 세포에 도입된 gRNA의 식별 정보를 동시에 확보할 수 있는 특수한 5′ capture 방식의 단일핵 RNA-seq을 수행합니다. (b–e) 대뇌 피질의 바이러스 리포터 발현, 표적 locus, 뇌 세포군의 UMAP 군집화, 세포 유형별 perturbation 검출 결과는 시험관 내(*in vitro*) 시스템의 한계나 렌티바이러스(lentivirus) 방식의 발달 단계 제약을 피하면서 성체 뇌 같은 복잡한 조직에서 직접 다중 유전자 스크리닝을 수행할 수 있음을 보여 줍니다. Source: Santinha, A. J. et al. (2023). Transcriptional linkage analysis with in vivo AAV-Perturb-seq. *Nature*, 622(7982):367–375 ([DOI](https://doi.org/10.1038/s41586-023-06570-y)). License: CC BY 4.0.

이것이 대규모 역방향 유전학입니다. 단 한 번의 pooled 실험으로 특정 유전자 녹아웃이 세포 상태를 바꾸는지 여부와 그 변화를 매개하는 downstream 유전자 및 경로를 동시에 파악할 수 있습니다. 예를 들어 한 전사인자를 녹아웃했을 때 500개 유전자의 발현이 변한다면 그 조절 네트워크 전체를 한 번에 지도로 그려 낸 셈입니다([Santinha et al. 2023, Nature](https://doi.org/10.1038/s41586-023-06570-y)).

### MPRA: 조절 서열의 기능 검증

CRISPR 스크리닝은 주로 유전자에 초점을 맞춥니다. 그렇다면 단백질을 코딩하지 않는 나머지 98%의 genome은 어떻게 다룰까요? 인핸서(enhancer) 영역에 놓인 non-coding variant가 유전자 조절에 영향을 미치는지는 어떻게 검증할까요?

**Massively parallel reporter assay**(MPRA, 수천 개의 조절 서열 활성을 병렬로 측정하는 리포터 분석법)를 이용하면 수천 개의 DNA 서열을 동시에 검증할 수 있습니다. 각각 서로 다른 variant나 조절 요소(regulatory element)를 담은 짧은 DNA 조각 라이브러리를 합성해 GFP 같은 리포터 유전자(reporter gene)와 고유 바코드를 포함하는 construct(실험용으로 설계해 제작한 DNA 구성물)의 상류(upstream)에 클로닝(cloning)합니다. 이 라이브러리를 세포에 transfection으로 도입하고 리포터 발현량을 측정하면 어느 서열이 높은 발현이나 낮은 발현을 유도하는지 확인할 수 있습니다(**그림26-3**).

![대규모 렌티바이러스 massively parallel reporter assay 실험 설계와 활성 측정 결과](../assets/figures/Agarwal2025-Nature-Figure1.png)

**그림 26-3. 대규모 lentiMPRA 실험 전략.** Massively parallel reporter assay를 사용하면 수천 개의 조절 서열 기능을 동시에 검증할 수 있습니다. (a) 잠재적 인핸서와 프로모터를 포함한 후보 조절 요소를 올리고뉴클레오타이드(oligonucleotide) 라이브러리로 합성해 렌티바이러스 리포터 벡터의 최소 프로모터(minimal promoter)와 무작위 바코드에 연결한 뒤 세포 genome에 통합합니다. 배양 후 RNA barcode count(전사 활성)를 DNA barcode count(통합된 construct의 상대적 비율)로 정규화해 정규화된 활성 점수(normalized activity score)를 산출합니다. (b, c) 세포 유형별(HepG2, K562, WTC11) 라이브러리 구성과 정규화된 활성 분포는 이러한 genome 통합 렌티바이러스 접근법이 transfection이 까다로운 세포 유형에서도 생리학적으로 타당한 측정값을 제공함을 보여 줍니다. Source: Agarwal, V. et al. (2025). Massively parallel characterization of transcriptional regulatory elements. *Nature*, 639(8054):411–420 ([DOI](https://doi.org/10.1038/s41586-024-08430-9)). License: CC BY 4.0.

예를 들어 GWAS가 당뇨병 위험 유전자 근처의 인핸서에서 한 variant를 찾아냈다면 MPRA로 risk allele이 인핸서 활성을 높이는지 낮추는지 직접 시험할 수 있습니다. 이처럼 MPRA는 non-coding variant를 기능적 효과와 연결해 줍니다([Agarwal et al. 2025, Nature](https://doi.org/10.1038/s41586-024-08430-9)).

MPRA에서 RNA 바코드와 DNA 바코드를 모두 시퀀싱하는 이유는 무엇일까요? 아래 모의 분석에서 인핸서의 reference allele과 SNP allele은 정확히 같은 수의 RNA 바코드(각 12개)를 만들어 냅니다. 이는 SNP construct가 DNA 카피 수 기준으로 세 배나 많이 통합되었기 때문이며 RNA barcode count를 DNA barcode count로 나누어 정규화하면 두 allele의 상대적인 전사 활성 차이(6.0 대 2.0)가 분명히 드러납니다.

<iframe src="../assets/animations/mpra-barcode-ratio.html" title="MPRA에서 RNA 바코드 수를 DNA 바코드 수로 나누는 이유" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![MPRA에서 RNA 바코드 수를 DNA 바코드 수로 나누는 이유](../assets/animations/mpra-barcode-ratio.png)

</iframe>

---

## 기능 회복(functional rescue): 인과관계의 증명

어떤 유전자를 소실시키거나 변형했을 때 특정 표현형이 나타난다는 사실을 확인했다면 다음으로 거쳐야 할 가장 확실한 검증 방법은 **rescue 실험**(rescue experiment)입니다. 정상 유전자 기능을 복원했을 때 비정상 표현형이 회복되는지 확인하는 절차입니다.

Rescue 실험은 인과관계를 증명합니다. 해당 유전자가 표현형과 단순히 상관되어 있을 뿐 아니라 실제로 그 표현형의 원인임을 입증해 줍니다.

Rescue 전략에는 크게 세 가지가 있습니다.

### 유전자 상보(gene complementation): 정상 카피 추가

가장 단순한 rescue 방식은 변이 세포나 생물에 야생형(wild-type) 유전자를 넣어 주는 것입니다.

예를 들어 *scn2a* mutation을 지닌 제브라피시 배아에서 뇌 발달 이상이 나타난다면 배아에 야생형 *SCN2A* mRNA를 주입할 수 있습니다. 그 결과 뇌가 정상적으로 발달한다면 관찰된 발달 이상이 *SCN2A*의 loss of function에 의해 발생했다는 강력한 인과적 근거를 확보한 셈입니다.

인간 세포에서도 같은 원리를 적용할 수 있습니다. CRISPR로 유전자를 녹아웃한 뒤 정상적으로 기능하는 카피를 안정적으로 다시 도입합니다. 이때 흔히 내인성 유전자 기능에 대한 교란을 최소화하면서 외래 유전자를 안정적으로 발현시킬 수 있는 safe harbor locus를 이용하며 비정상 표현형이 사라지면 해당 유전자가 원인임이 확정됩니다.

### 유전자 교정(gene correction): mutation의 직접 수복

새 카피를 덧붙이는 대신 CRISPR로 변이된 DNA 서열 자체를 직접 수복할 수도 있습니다.

염기 편집기와 프라임 편집기가 이 목적에 안성맞춤입니다. 환자에게 질환을 일으키는 C에서 T로의 mutation이 있다면 염기 편집기로 T를 다시 C로 되돌릴 수 있습니다. 그 결과 세포가 정상적으로 기능한다면 바로 그 단일 뉴클레오타이드 변화가 표현형의 원인임을 증명한 것입니다.

이 접근법은 같은 프로모터, 같은 조절 요소, 같은 발현 수준이라는 본래의 genome 내 맥락 안에서 mutation을 교정하기 때문에 특히 강력합니다. 인과관계를 검증할 수 있는 가장 깔끔한 방법입니다.

### Allele 활성화(allelic activation): 잔존 카피의 발현 증폭

유전자 한 카피의 기능이 소실되어 남은 카피만으로는 충분한 단백질을 만들지 못하는 haploinsufficiency 질환에서는 CRISPRa를 이용해 손상되지 않은 정상 allele의 발현을 높일 수 있습니다.

예를 들어 *SCN2A* haploinsufficiency는 발달성 뇌전증성 뇌병증(developmental and epileptic encephalopathy)을 비롯한 다양한 신경발달장애 및 뇌전증 표현형과 연관됩니다. 환자 유래 뉴런에서 CRISPRa로 남아 있는 *SCN2A* allele의 발현을 높였을 때 세포가 정상 나트륨 전류를 되찾는다면 유전자 용량(gene dosage)을 높이는 것만으로 기능을 회복시킬 수 있음을 입증한 것입니다.

이 결과는 중요한 치료적 함의를 지닙니다. 유전자 치료를 통해 정상 카피를 새로 도입하는 대신 남아 있는 정상 allele의 발현만 높이는 치료 전략이 가능할 수 있기 때문입니다.

---

## 전체 통합: variant에서 기전까지

역방향 유전학은 유전적 발견을 생물학적 이해로 전환하는 실험적 원동력입니다.

전체 작업 흐름은 다음과 같습니다.

1. **순방향 유전학으로 후보 유전자 발굴**(GWAS 또는 burden 검정)
2. **역방향 유전학으로 기능 검증**(녹아웃, 과발현, CRISPR 스크리닝)
3. **기능 회복으로 인과관계 확정**(유전자 상보, 유전자 교정, allele 활성화)
4. **기전 연구로 작동 원리 규명**(Perturb-seq, 살아 있는 세포를 관찰하는 live imaging, 전기생리학[electrophysiology])

단계가 진행될 때마다 연관에서 인과로, 상관에서 기전으로 한 걸음씩 나아갑니다(**그림26-4**).

![역방향 유전학 CRISPR perturbation 도구, 고처리량 기능 분석 형식, 기능 회복 흐름도](../assets/figures/ch26_fig04_reverse_genetics_rescue.png)

**그림 26-4. 역방향 유전학 perturbation 도구, 고처리량 기능 분석 형식, 인과적 rescue 흐름도.** (a) 상단: 네 가지 단일 유전자 CRISPR perturbation 방식인 Cas9 이중 가닥 절단(DSB) 녹아웃(산호색), 정밀 염기 및 프라임 편집(DSB 없는 C → T / A → G 전환 또는 표적 치환, 호박색), dCas9 기반 가역적 전사 활성화(CRISPRa +) 또는 억제(CRISPRi −)(청록색), 일시적 Cas13 mRNA 녹다운(하늘색)을 보여 줍니다. 하단: 이 장에서 정리한 세 가지 고처리량 기능 분석 형식으로 pooled CRISPR 스크리닝(약 20,000개 유전자), Perturb-seq(pooled gRNA와 단일세포 RNA-seq 결합), 그리고 non-coding 조절 서열을 측정하는 CRISPR 비의존적 합성 리포터 형식인 massively parallel reporter assay(MPRA, 회색)를 나타냅니다. (b) 상단: 인과관계를 확립하는 세 가지 rescue 전략(제브라피시 *SCN2A* mRNA 주입이나 safe harbor locus를 이용한 유전자 발현 같은 유전자 상보, 직접 유전자 교정, haploinsufficiency를 위한 CRISPRa allele 활성화)을 제시합니다. 하단: 자폐(autism) 관련 *CHD8*의 4단계 기능 검증 과정을 보여 주며 3단계(야생형 *CHD8* 복원)가 유전자 상보의 대표 사례임을 강조합니다.

자폐 위험 유전자인 *CHD8*의 연구 여정을 예로 들어 따라가 봅시다.

- **순방향 유전학**: Burden 검정에서 자폐 환자군에 *CHD8* loss-of-function mutation이 유의하게 많이 나타났습니다(enrichment).
- **역방향 유전학**: 인간 뉴런에서 *CHD8*을 CRISPR로 녹아웃하자 비정상적인 유전자 발현과 시냅스 결함(synaptic defect)이 나타났습니다.
- **Rescue**: 야생형 *CHD8*을 다시 도입하자 정상 기능이 회복되었습니다.
- **기전**: Perturb-seq 결과 *CHD8*이 염색질 리모델링(chromatin remodeling)과 뉴런 분화(neuronal differentiation)에 관여하는 수백 개의 유전자를 조절함이 드러났습니다.

이처럼 통계적 신호에서 출발해 질환의 기전적 이해에 도달할 수 있습니다(**그림26-5**).

![역방향 유전학 모델 시스템 스펙트럼, 녹아웃 표현형, 세 가지 생물학적 rescue 경로](../assets/figures/ch26_fig05_reverse_genetics_models_rescue.png)

**그림 26-5. 역방향 유전학의 모델 시스템 스펙트럼, 녹아웃 표현형 및 세 가지 생물학적 기능 회복(rescue) 경로.** (a) 이 장에서 제시한 세 범주 순서대로 배치한 실험 및 계산 플랫폼입니다. (1) 인간 세포 모델(배양접시의 2D 인간 유도만능줄기세포[iPSC] 유래 신경세포 및 뉴런과 3D 오가노이드), (2) 동물 모델(마우스, 제브라피시, 비인간 영장류 및 초파리 같은 고전 모델 생물), (3) 계산 예측 모델을 나란히 보여 줍니다. (b) Perturbation에서 표현형 판독까지의 과정으로 온전한 야생형 상태(중립 검정 윤곽)와 대비해 인간 iPSC 유래 뉴런의 *SCN2A* CRISPR–Cas9 녹아웃(산호색)과 마우스 뉴런의 고전적 *Scn2a* 녹아웃은 뉴런 나트륨 통로 소실에 따른 나트륨 전류와 활동전위 상실을 유발하며 인간 뉴런의 *CHD8* CRISPR–Cas9 녹아웃은 비정상 유전자 발현과 시냅스 결함을 일으킵니다. (c) 인과관계를 입증하는 세 가지 생물학적 rescue 경로로 유전자 상보(남색; *scn2a* 변이 제브라피시 배아에 야생형 *SCN2A* mRNA를 미세주입해 정상 뇌 발달을 회복시키며 인간 뉴런의 safe harbor 야생형 *CHD8* 복원과 상응), 직접 유전자 교정(호박색; 염기 편집 또는 프라임 편집으로 본래 유전체 맥락에서 환자의 C>T 단일 염기 variant를 T>C로 되돌려 직접 수복), 그리고 allele 활성화(청록색; DNA를 절단하지 않는 dCas9–CRISPRa로 haploinsufficiency 뉴런의 온전한 *SCN2A* allele을 상향 조절해 나트륨 전류를 복원)가 모두 표현형 회복을 통해 인과적 증거로 수렴합니다.

---

## 미래 전망: 순방향과 역방향 유전학의 통합

우리는 멘델의 완두콩에서 참 멀리 걸어왔습니다. 순방향 유전학은 이제 수백만 개 genome 규모로 작동합니다. 역방향 유전학은 genome-wide perturbation 스크리닝 규모로 작동합니다. 그리고 두 분야는 점점 더 긴밀하게 융합되고 있습니다.

모든 GWAS 신호가 발견되자마자 곧바로 CRISPR 스크리닝으로 해당 GWAS 연관 영역에서 실제로 중요한 유전자를 가려내는 미래를 떠올려 봅시다. 또는 환자에게서 새로운 rare variant가 발견될 때마다 iPSC 유래 세포에서 자동화된 염기 편집 실험이 실행되어 병원성(pathogenicity)을 확정하는 모습도 그려 볼 수 있습니다.

아직 그 단계에 완전히 도달하지는 못했지만 머지않았습니다. 이미 알고 있는 유전자나 variant에서 출발하는 역방향 유전학은 이제 고전적 loss-of-function, gain-of-function, 조건부 실험 논리에 CRISPR–Cas 통합 플랫폼(Cas9 녹아웃, 염기 및 프라임 편집기, 가역적 dCas9 전사 조절인자인 CRISPRa와 CRISPRi, RNA 표적 Cas13)과 genome 규모 pooled 스크리닝, Perturb-seq, MPRA를 결합하고 있습니다. 유전자 상보, 직접 염기 교정, allele 활성화를 통한 기능 회복(functional rescue)으로 variant로 인한 기능적 결함이 회복될 때 통계적 연관은 비로소 인과적 기전으로 확립됩니다. 27장에서는 임상 관련 사례 연구를 통해 이 전체 여정을 따라갑니다. 바로 *SCN2A* haploinsufficiency에서 CRISPRa를 이용해 유전자 용량을 회복함으로써 뉴런의 비정상적인 흥분성과 발작 감수성(seizure susceptibility)을 정상화한 연구입니다.

