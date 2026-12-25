# 28장. 유전자 조절: 같은 책을 다르게 읽는 세포

간세포와 뉴런은 완전히 같은 DNA를 지니고 있습니다. 면역세포와 피부세포를 비롯한 우리 몸의 다른 모든 세포도 마찬가지입니다. 이들 모두 같은 20,000개의 단백질 코딩 유전자(protein-coding gene)를 가지고 있습니다. 그런데도 간세포는 뉴런과 전혀 다르게 생겼고 T세포는 근육세포와 완전히 다르게 행동합니다.

어떻게 이런 일이 가능할까요? 답은 각 세포 유형에서 어떤 유전자를 켜고 끌지 제어하는 과정인 **유전자 조절**(gene regulation)에 있습니다. Genome을 거대한 도서관으로 떠올려 봅시다. 모든 세포가 같은 장서에 접근할 수 있지만 각 세포 유형은 서로 다른 일부만 읽습니다. 뉴런은 시냅스 장을 읽고 간세포는 대사 장을 읽으며 면역세포는 방어 장을 읽습니다.

유전자 조절은 단순히 유전자를 켜거나 끄는 데 그치지 않고 모든 유전자가 얼마나 많이, 언제, 어디서 발현될지를 제어함으로써 세포의 정체성과 기능을 결정합니다. 질병과 연관된 variant 대부분이 단백질 서열을 바꾸기보다 유전자가 *언제*, *얼마나 많이* 발현되는지를 바꾸기 때문에 인간 유전적 변이를 해석하려면 유전자 조절을 이해하는 것이 필수적입니다.

---

## 중심 원리의 재조명

고전적인 중심 원리(central dogma)는 DNA → RNA → 단백질의 흐름을 제시합니다. 이는 사실이지만 전체 이야기는 아닙니다. 흥미로운 질문은 DNA가 RNA로 전사*될 수 있는가*가 아니라 실제로 전사*되는가*, 그리고 얼마나 많이 전사되는가입니다.

유전자 발현(gene expression)은 DNA에서 기능성 단백질에 이르기까지 다섯 가지 주요 조절 지점을 거칩니다(**그림28-3a**).

1. **전사 조절**(transcriptional regulation, 일차적 조절 단계): 프로모터(promoter, 국소 조절), 인핸서(enhancer, 원거리 조절), 사일런서(silencer, 억제), chromatin accessibility가 관여합니다. 유전자가 전사되지 않으면 이후 조절 단계는 의미가 없습니다.
2. **RNA 가공**(RNA processing): Alternative splicing(하나의 pre-mRNA가 서로 다른 방식으로 스플라이싱되어 다양한 RNA isoform을 생성하는 과정), 5′ 캡핑(5′ capping), 3′ 폴리아데닐화(3′ polyadenylation), RNA 편집(RNA editing; pre-mRNA → 성숙 mRNA)이 일어납니다.
3. **mRNA 안정성**(mRNA stability): 세포질에서 3′ 비번역 영역(untranslated region, UTR)의 조절 요소, RNA 결합 단백질(RNA-binding protein), microRNA에 의한 표적 mRNA 조절이 작용합니다.
4. **번역**: 리보솜 모집, 번역 개시 인자(translation initiation factor), 코돈 사용 양상(codon usage; mRNA → 단백질)이 관여합니다.
5. **단백질 안정성**(protein stability): 번역 후 변형(post-translational modification), 유비퀴틴화(ubiquitination, 분해 신호), 단백질 접힘(protein folding)과 샤페론(chaperone; 단백질 → 기능성 단백질)이 작용합니다.

첫 번째 단계인 전사 조절이 가장 근본적입니다. 유전자가 전사되지 않으면 그다음 단계는 아무런 의미가 없습니다. 전사 조절은 주로 국소 조절을 맡는 **프로모터**와 원거리 조절을 맡는 **인핸서**라는 두 요소가 담당합니다.

---

## 프로모터: 전사의 시작점

**프로모터**는 유전자 바로 상류에 위치하여 RNA 중합효소 II(RNA polymerase II)와 관련 전사인자(transcription factor)가 모여 전사를 시작하는 DNA 영역입니다. 유전자로 들어가는 진입로에 비유할 수 있습니다.

프로모터에는 전사 기구(transcriptional machinery)가 결합할 위치와 방향을 결정하는 짧은 DNA 서열 motif(반복적으로 관찰되는 짧은 특징적 서열)가 들어 있습니다(**표28-1**).

**표 28-1. 진핵생물 핵심 프로모터(core promoter) motif와 전사 개시에서의 역할.**

| 프로모터 요소 | 위치 | 서열 | 기능 | 비고 |
|-----------------|----------|----------|----------|-------|
| **TATA 박스(TATA box)** | 전사 시작점(transcription start site, TSS) 상류 ~30 bp | TATAAA | TATA 결합 단백질(TATA-binding protein, TBP) 모집 | 고전적 요소이지만 보편적이지 않음(유전자의 ~10–20%) |
| **개시 요소(Initiator, Inr)** | TSS와 겹침 | PyPyA+1NT/APyPy | RNA 중합효소 위치 지정 | TATA 박스가 없는 프로모터에서 발견 |
| **CpG 섬(CpG islands)** | TSS 주변 −200 ~ +200 bp | 높은 CG 함량 | housekeeping gene(하우스키핑 유전자) 표지 | 활성 상태에서는 대개 비메틸화 |
| **하류 프로모터 요소(downstream promoter element, DPE)** | +28 ~ +32 bp | RGWYV | TATA 박스의 대안 | *Drosophila*에서 흔함 |
| **TFIIB 인식 요소(TFIIB recognition element, BRE)** | TATA 박스 양옆 | G/C 풍부 | TFIIB 결합 부위 | 전사 수준 조절 |

전사가 시작되려면 RNA 중합효소 II가 단순히 DNA에 내려앉아 복사를 시작하는 것만으로는 부족합니다. TFIIA, TFIIB, TFIID, TFIIE, TFIIF, TFIIH 같은 **일반 전사인자**(general transcription factor, GTF) 단백질의 도움이 필요합니다. 이들은 프로모터에 함께 모여 **전사 개시 전 복합체**(pre-initiation complex, PIC)를 이루고 프로모터 인접 전사 일시정지(promoter-proximal pausing)와 일시정지 해제(pause release) 과정을 거쳐 진행합니다(**그림28-1**).

![프로모터 DNA 위 전사 개시 전 복합체의 순차적 조립과 P-TEFb에 의한 프로모터 인접 전사 일시정지 해제](../assets/figures/ch28_fig01_pic_assembly.png)

**그림 28-1. 전사 개시 전 복합체(PIC)의 순차적 조립과 프로모터 인접 전사 일시정지 해제.** (a) TFIIB 인식 요소(BRE), TATA 박스(상류 ~30 bp), 전사 시작점(TSS, +1)을 포함하는 핵심 프로모터에서의 6단계 조립 과정입니다. TATA 결합 단백질(TBP)을 포함하는 TFIID(남색)가 TATA 박스에 결합하고 TFIIB(연남색)가 BRE에 결합하여(1–2단계) TFIIF와 함께 RNA 중합효소 II(Pol II, 하늘색)를 모집한 뒤 TFIIE(연남색)가 합류합니다(3–4단계). 이어서 TFIIH(남색)가 결합해 헬리케이스(helicase) 활성으로 DNA 이중나선을 풀어 열린 transcription bubble(전사 버블)을 만듭니다(5–6단계). (b) RNA 합성을 개시한 뒤 Pol II(하늘색)는 보통 TSS 하류 ~20–60 bp 지점의 프로모터 인접 전사 일시정지 관문에서 짧은 신생 RNA(nascent RNA)를 단 채 멈춥니다(호박색 일시정지 막대, 7–8a단계). 전사 신장 촉진 인자 b(positive transcription elongation factor b, P-TEFb; 청록색)가 모집되어 Pol II의 C말단 도메인(C-terminal domain, CTD)을 인산화하면 일시정지가 해제되어 gene body(전사 시작점부터 전사 종결 영역까지의 유전자 영역)를 따라 생산적 전사 신장(productive elongation)이 진행됩니다(8b단계). 이 덕분에 *FOS*와 *JUN* 같은 스트레스 및 면역 반응에 관여하는 유전자의 발현을 신속하게 유도할 수 있습니다.

흥미롭게도 RNA 중합효소는 전사를 시작한 직후 TSS에서 하류로 약 20–60 염기쌍 지점에서 자주 멈춰 섭니다. 이러한 **프로모터 인접 전사 일시정지**는 하나의 조절 관문입니다. 멈춰 있는 중합효소는 출발 자세를 취한 채 신호를 기다리는 단거리 주자와 같습니다. P-TEFb 같은 인자가 일시정지를 해제하면 중합효소가 gene body를 따라 전사를 진행합니다. 이 일시정지-해제 기전은 스트레스나 면역 반응 중 빠르게 켜져야 하는 *FOS*와 *JUN* 같은 유전자를 신호에 맞추어 즉각 활성화할 수 있게 해 줍니다.

아래 애니메이션은 이러한 단계를 거치는 RNA 중합효소 II의 움직임을 따라갑니다. 일반 전사인자가 TATA 박스에 하나씩 모이고 TFIIH가 DNA를 열면 중합효소는 조금만 이동한 뒤 짧은 RNA를 붙잡은 채 멈춰 섭니다. 이어서 P-TEFb가 중합효소 꼬리에 인산기를 붙이면 중합효소가 유전자 안으로 나아갑니다. 곧이어 다음 중합효소가 같은 자리에 와서 대기합니다.

<iframe src="../assets/animations/promoter-pausing.html" title="RNA 중합효소 II의 전사 개시, 일시정지, 해제 과정" loading="lazy" style="display:block;width:100%;height:463px;margin:1.5em 0 1em;border:0">

![RNA 중합효소 II의 전사 개시, 일시정지, 해제 과정](../assets/animations/promoter-pausing.png)

</iframe>

---

## 인핸서: 원거리 조절

프로모터는 유전자 바로 옆에 자리한 국소 조절 요소입니다. 그러나 유전자 조절의 흥미로운 복잡성은 대부분 표적 유전자에서 수십만 염기쌍 떨어져 있을 수 있는 DNA 요소인 **인핸서**에서 비롯합니다.

인핸서는 전사인자(TF)의 결합 플랫폼 역할을 하는 짧은 서열(50–1,500 bp)입니다. 여러 전사인자가 인핸서에 결합하면 **Mediator 복합체**나 히스톤 아세틸전이효소(histone acetyltransferase)인 **p300/CBP** 같은 공동 활성인자(co-activator) 단백질을 모집합니다. 이들 공동 활성인자의 도움으로 염색질(chromatin) 고리가 형성되면서 인핸서가 프로모터와 물리적으로 접촉하고 전사가 크게 촉진됩니다.

### 인핸서의 핵심 특성

인핸서는 핵심 프로모터와 구별되는 고유한 공간적, 염색질 상태와 관련된, 진화적 특성을 지닙니다(**표28-2**).

**표 28-2. 전사 인핸서를 정의하는 분자적, 공간적, 진화적 특성.**

| 특성 | 설명 | 사례 |
|----------|-------------|---------|
| **거리 비의존성(distance independence)** | 상류, 하류, 인트론 내부 등 1 Mb까지 떨어져 존재 가능 | ~1 Mb 떨어진 ZRS 인핸서가 조절하는 *SHH* 유전자 |
| **방향 비의존성(orientation independence)** | 정방향과 역방향 모두에서 작동 | 방향성을 지니는 프로모터와 대조적 |
| **조합적 조절 원리(combinatorial logic)** | 여러 TF의 동시 결합 필요 | 근육 인핸서: MYOD + MEF2 + SRF |
| **세포 유형 특이성(cell-type specificity)** | 알맞은 TF 조합을 발현하는 세포에서만 활성 | 뉴런 인핸서: NEUROD1 + SOX11 |
| **H3K27ac 표지** | 활성 인핸서에 존재하는 히스톤 아세틸화 | 세포 유형 전반에 걸친 공통 signature |
| **H3K4me1 표지** | 모든 인핸서(활성 인핸서와 활성화 준비 상태의 poised enhancer)에 존재 | 인핸서와 프로모터를 구분하는 표지 |
| **인핸서 RNA(enhancer RNA, eRNA) 생성** | 활성 인핸서가 짧은 eRNA를 전사 | 양방향의 불안정한 전사산물 |
| **빠른 진화** | 단백질 코딩 영역보다 빠른 서열 변화 | 인간과 마우스 간 50–60% 유사성 |
| **기능적 보존** | 발달에 중요한 인핸서는 진화적으로 잘 보존됨 | 척추동물 전반에서 유사한 *HOX* 인핸서 |

### 원거리 작용

인핸서는 표적 유전자에서 1 Mb 떨어져 있을 수 있습니다. 상류에 있든 하류에 있든 심지어 인트론 안에 있든 상관없습니다. 염색질 고리 형성(chromatin looping)을 통해 프로모터와 물리적으로 접촉할 수만 있으면 전사를 활성화할 수 있습니다.

예를 들어 사지와 뇌 발달에 필수적인 *SHH*(sonic hedgehog) 유전자는 약 100만 염기쌍(1 Mb) 떨어진 ZRS라는 인핸서의 조절을 받습니다. ZRS는 정상적으로 발달 중인 사지싹(limb bud)의 뒤쪽(후측) 가장자리에서만 *SHH*를 켭니다. ZRS에 생긴 point mutation은 사람에게 다지증(polydactyly, 여분의 손가락)을 일으키며 마우스 모델은 그 이유를 보여 줍니다. 원래 꺼져 있어야 할 앞쪽(전측) 가장자리에서도 *SHH*가 켜지는 것입니다([Lettice et al. 2003, Human Molecular Genetics](https://doi.org/10.1093/hmg/ddg180)).

### 다중 신호의 통합

대개 하나의 인핸서에 여러 전사인자가 동시에 결합합니다. 이로써 알맞은 인자 조합이 모두 존재할 때만 인핸서가 활성화되는 **조합적 조절 원리**(combinatorial logic)가 작동합니다(**그림28-3a**).

예를 들어 근육 특이적 인핸서는 **MYOD**, **MEF2**, **SRF**가 결합해야 Mediator와 p300을 모집해 표적 프로모터로 고리를 형성하는 반면 간세포에는 MYOD가 없어 같은 인핸서가 비활성 상태로 유지됩니다. 뉴런 특이적 인핸서는 **NEUROD1**과 **SOX11** 같은 다른 인자를 사용합니다. 이러한 전사인자의 조합적 결합은 정교한 시공간적 조절을 가능하게 합니다. 각 세포 유형이 서로 다른 전사인자 조합을 발현하기 때문에 같은 DNA에서 서로 다른 세포 유형이 만들어집니다. 예를 들어 SRF는 거의 모든 세포 유형에 존재하지만 MYOD는 그렇지 않습니다.

### 특이적 히스톤 변형 표지

활성 인핸서는 **H3K27ac**(히스톤 H3 라이신 27 아세틸화)와 **H3K4me1**(히스톤 H3 라이신 4 단일메틸화)이라는 특정 히스톤 변형을 특징으로 합니다. 이들 히스톤 표지는 해당 영역이 활성 조절 영역임을 나타내는 molecular signature입니다. 염색질 프로파일링(chromatin profiling) 연구는 이러한 표지가 있는 영역을 탐색해 genome 전체에서 수천 개의 인핸서를 찾아낼 수 있습니다.

흥미롭게도 많은 활성 인핸서는 **인핸서 RNA**(enhancer RNA, eRNA)라고 불리는 짧은 RNA도 만들어 냅니다. eRNA는 대체로 불안정하며 단백질을 코딩하지 않지만 eRNA의 생성은 인핸서 활성과 상관관계를 보입니다. eRNA가 단순한 부산물인지 실제로 전사 활성화에 기여하는지는 여전히 논의가 이어지고 있습니다.

### 빠른 진화와 핵심 기능의 보존

인핸서 서열은 단백질 코딩 유전자보다 훨씬 빠르게 진화합니다. 인간과 마우스의 단백질 코딩 서열(coding sequence, CDS)을 정렬하면 85–90%의 서열 동일성(sequence identity)을 보이지만 많은 인핸서는 50–60%만 유사합니다. 이러한 차이는 충분히 설명할 수 있습니다. 인핸서가 바뀌면 단백질 자체를 망가뜨리지 않고도 유전자가 *언제* 또는 *어디서* 발현되는지를 바꿀 수 있기 때문입니다.

이처럼 빠른 진화에도 불구하고 일부 인핸서는 수억 년의 진화 과정에서도 높은 수준으로 보존되어 있습니다. 이러한 진화적으로 보존된 **비코딩 요소**(conserved non-coding element, CNE)는 보통 필수적인 발달 조절 유전자를 조절합니다. 예를 들어 신체 체절의 정체성을 결정하는 *HOX* 유전자를 조절하는 인핸서는 척추동물 전반에서 놀라울 만큼 유사하여 어류, 마우스, 인간이 서열의 유사성을 확인할 수 있는 *HOX* 인핸서를 공유합니다.

동시에 종 특이적 인핸서는 진화적 다양성을 이끕니다. 인핸서 활성의 변화는 단백질을 바꾸지 않고도 gene regulatory network(GRN, 유전자 간 조절 관계망)를 재구성할 수 있습니다. 인간 뇌 진화의 상당 부분도 새로운 유전자의 등장이 아니라 인핸서 변화가 만들어 낸 새로운 유전자 발현 양상에서 비롯된 것으로 여겨집니다.

---

## 인핸서와 프로모터의 접촉: 3D 염색질 고리 형성

인핸서는 선형 DNA 서열상 멀리 떨어져 있지만 **염색질 고리 형성**(chromatin looping)을 통해 프로모터와 물리적으로 가까워집니다. 세포핵 속 DNA는 곧게 뻗은 직선이 아니라 복잡한 3D 구조로 접혀 있습니다(**그림28-2**).

![수렴 방향의 CTCF motif와 코헤신 loop extrusion이 인핸서를 표적 유전자 프로모터로 이끌어 오는 과정](../assets/figures/Osato2019-bioRxiv-Fig1.jpg)

**그림 28-2. CTCF motif 방향이 결정하는 염색질 고리 형성.** (A) CTCF와 코헤신(cohesin)이 매개하는 염색질 고리 형성을 통해 인핸서와 프로모터가 가까워집니다. 코헤신 복합체(주황색 고리)는 DNA를 감싼 채 genome상의 특정 위치에 결합한 CTCF 단백질(초록색은 역방향, 빨간색은 정방향)을 만날 때까지 loop extrusion(DNA를 끌어들여 염색질 고리를 확장하는 기전)을 통해 염색질 고리를 확장하여 히스톤 표지가 있는 인핸서에 결합한 전사인자(TF, 갈색)를 표적 프로모터 가까이로 가져옵니다. 고리는 CTCF 결합 부위가 서로 마주 보는 수렴 방향(convergent orientation; 정방향과 역방향인 빨간색과 초록색 화살표가 서로를 향함)일 때 우선적으로 형성됩니다. (B) 선형 genome에서 가장 가까운 유전자를 조절 대상으로 할당하는 규칙(왼쪽)과 3D 염색질 구조(오른쪽)의 대조입니다. 3D 구조에서는 수렴 방향의 CTCF 부위가 고리를 만들어 인핸서를 특정 프로모터에 연결하면서 고리 바깥의 유전자는 배제합니다. 비대칭 CTCF motif 서열(아래쪽)이 이러한 방향성 고리 형성을 가능하게 하며 전체 염색질 고리의 90% 이상을 차지합니다. Source: Osato, N. (2019). Discovery of biased orientation of human DNA motif sequences affecting enhancer-promoter interactions and transcription of genes. *bioRxiv* ([DOI](https://doi.org/10.1101/290825)). License: CC BY 4.0.

여기에 관여하는 주요 구조 단백질은 다음 두 가지입니다.

- **CTCF**: Genome당 약 40,000–60,000개의 비대칭 motif 부위에 결합하여 insulator(인슐레이터)이자 loop anchor(염색질 고리의 양 끝을 고정하는 genome 영역) 역할을 하는 DNA 결합 단백질로, N말단이 방향성을 가지고 코헤신을 가로막습니다.
- **코헤신(cohesin)**: CTCF에 의해 차단될 때까지 양방향으로 DNA를 끌어들여 염색질 고리를 확장하는 loop extrusion을 수행하는 고리 모양의 단백질 복합체입니다.

CTCF와 코헤신은 함께 **TAD**(topologically associating domain, 내부의 DNA 영역끼리 다른 영역보다 상대적으로 높은 빈도로 상호작용하는 3D genome 영역) 내부에 고리 구조를 형성합니다. TAD는 보통 100 kb에서 수 Mb 크기의 구획된 genome 영역으로, 90% 이상에서 수렴 방향의 CTCF 부위가 경계를 이루며 같은 TAD 안에서는 인핸서가 프로모터와 쉽게 접촉하는 반면 경계를 넘는 상호작용은 드뭅니다. CTCF의 차단 작용에는 방향성이 있으므로 motif의 방향성이 고리의 안정성을 결정합니다.
- **수렴 방향(`> <`)**: 코헤신이 양쪽 끝에서 멈추어 안정적인 고리가 형성됩니다.
- **발산 방향(divergent orientation, `< >`)**: 코헤신이 양쪽 부위를 모두 통과하여 고리가 형성되지 않습니다.
- **동일 방향(tandem orientation, `> >` 또는 `< <`)**: 코헤신이 한쪽 끝에서만 멈추어 약한 고리가 형성됩니다.

아래 애니메이션은 CTCF의 방향이 중요한 이유를 보여 줍니다. 코헤신은 양쪽에서 염색질을 감아 들이다가 각 방향에서 CTCF 단백질의 N말단을 만나면 멈춥니다. 두 CTCF 단백질이 서로 마주 보면 양쪽이 모두 멈추어 인핸서와 프로모터가 나란히 붙어 있게 됩니다. 한쪽 CTCF의 방향이 뒤집히면 코헤신이 그 자리를 지나쳐 유전자가 인핸서에서 멀어집니다.

<iframe src="../assets/animations/loop-extrusion.html" title="코헤신과 CTCF가 인핸서를 프로모터로 가져오는 원리" loading="lazy" style="display:block;width:100%;height:469px;margin:1.5em 0 1em;border:0">

![코헤신과 CTCF가 인핸서를 프로모터로 가져오는 원리](../assets/animations/loop-extrusion.png)

</iframe>

이러한 구조는 인핸서가 엉뚱한 유전자를 우연히 활성화하지 않도록 막아 줍니다. 예를 들어 발달 조절 유전자를 조절하는 인핸서가 TAD A에 있고 발암유전자(oncogene)가 TAD B에 있다면 둘은 분리된 구역에 있으므로 인핸서가 발암유전자를 켜지 못합니다.

그러나 때로는 문제가 발생합니다. **Enhancer hijacking**은 translocation(염색체 간 구간 교환)이나 deletion(결실) 같은 염색체 재배열(chromosomal rearrangement)이 TAD 경계를 무너뜨려 인핸서가 새로운 표적 유전자를 비정상적으로 조절하게 될 때 일어납니다. 대표적인 예가 T세포 급성 림프구성 백혈병(T-cell acute lymphoblastic leukemia, T-ALL)입니다. t(8;14) translocation이 강력한 T세포 수용체 슈퍼인핸서(super-enhancer)를 *MYC* 발암유전자 근처로 옮겨 놓으면 원래의 발달 표적 유전자는 침묵하는 대신 *MYC*가 대량으로 과발현되어 암을 일으킵니다(**그림28-3**).

![다단계 유전자 조절, 인핸서의 조합적 조절 원리, TAD 경계를 넘는 enhancer hijacking](../assets/figures/ch28_fig03_regulation_3d_architecture.png)

**그림 28-3. 다단계 유전자 조절, 인핸서의 조합적 조절 원리, TAD 경계를 넘는 enhancer hijacking.** (a) 왼쪽은 DNA에서 기능성 단백질까지의 다섯 조절 지점을 보여 주며 전사 조절(남색)을 일차적 조절 단계로 강조합니다. 오른쪽은 동일한 genome DNA에서 작동하는 인핸서의 조합적 조절 원리입니다. MYOD, MEF2, SRF를 발현하는 근육세포는 Mediator와 p300을 모집하여 활성 인핸서(H3K4me1과 H3K27ac 표지, 청록색 호)가 염색질 고리 형성을 통해 표적 유전자의 프로모터와 접촉하여 전사를 촉진하는 반면 간세포는 SRF가 널리 존재함에도 MYOD가 없어 전사인자 조합이 불완전하므로 인핸서가 비활성 상태로 남고 유전자가 침묵합니다(회색). (b) 위쪽은 정상적인 TAD(TAD A와 TAD B, 보통 100 kb에서 수 Mb 크기이며 마주 보는 검은 삼각형으로 표시한 수렴 방향 CTCF 부위가 경계를 이루고 염색질 고리의 90% 이상이 수렴 부위에서 형성됨)가 발달 조절 인핸서를 *MYC*로부터 차단하는 모습입니다. 아래쪽은 T세포 급성 림프구성 백혈병(T-ALL)에서 t(8;14) 염색체 재배열이 TAD 경계의 차단 기능을 깨뜨려 강력한 슈퍼인핸서로 작동하는 T세포 수용체 인핸서가 *MYC*의 새로운 조절 요소로 작용하여 *MYC*의 과발현을 유도하고(산호색 호) 원래의 발달 조절 유전자는 침묵하는 과정입니다.

### 실제 사례: *IGF2*/*H19* 각인

*IGF2*/*H19* locus(genome상의 특정 위치 또는 조절 영역)는 3D 염색질 구조가 유전자 발현을 어떻게 제어하는지 잘 보여 주는 사례입니다(**그림28-4**). 이 locus에는 *IGF2*(insulin-like growth factor 2, 인슐린 유사 성장인자 2)와 *H19*(long non-coding RNA, lncRNA) 두 유전자가 있으며 유전체 각인(genomic imprinting)의 조절을 받아 모계에서 유래했는지 부계에서 유래했는지에 따라 다르게 발현됩니다.

두 유전자는 같은 원거리 인핸서를 공유하지만 CTCF가 매개하는 고리 형성이 어느 유전자를 활성화할지 결정합니다.

**부계 염색체**(*IGF2* 켜짐, *H19* 꺼짐):
- 두 유전자 사이의 differentially methylated region(DMR, 부계와 모계 간 메틸화 수준이 다른 영역)이 메틸화되어 있습니다.
- CTCF는 메틸화된 DNA에 결합할 수 없습니다.
- CTCF 차단이 없으므로 인핸서가 *IGF2* 프로모터로 직접 고리를 형성합니다.
- *IGF2*가 발현되고 *H19*는 침묵합니다.

**모계 염색체**(*IGF2* 꺼짐, *H19* 켜짐):
- DMR이 비메틸화 상태입니다.
- CTCF가 결합하여 insulator 경계를 만듭니다.
- 이 경계가 인핸서가 *IGF2*에 도달하지 못하도록 막습니다.
- 인핸서는 대신 *H19* 프로모터로 고리를 형성합니다.
- *H19*가 발현되고 *IGF2*는 침묵합니다.

이 사례는 핵심 원리를 보여 줍니다. **같은 DNA 서열이라도 3D 염색질 구조에 따라 정반대의 결과를 낳을 수 있습니다**. 인핸서 자체의 활성이 바뀌는 것이 아니라 물리적으로 접촉할 수 있는 프로모터가 달라지는 것입니다.

아래 애니메이션은 부계와 모계 염색체를 비교합니다. 확대된 서열은 인간 DMR에 있는 CTCF 결합 부위 중 하나입니다. 두 사본의 염기서열은 동일하지만 부계 사본의 메틸기가 CTCF의 접근을 막아 인핸서가 *IGF2* 쪽으로 접힐 수 있습니다. 모계 사본에서는 CTCF가 결합해 인핸서가 대신 *H19*에 닿습니다.

<iframe src="../assets/animations/igf2-h19-imprinting.html" title="하나의 인핸서가 IGF2 또는 H19를 켜는 방식" loading="lazy" style="display:block;width:100%;height:624px;margin:1.5em 0 1em;border:0">

![하나의 인핸서가 IGF2 또는 H19를 켜는 방식](../assets/animations/igf2-h19-imprinting.png)

</iframe>

염색질 고리는 역동적입니다. 발달 신호나 환경 신호에 따라 형성되었다가 풀리기를 반복합니다. 예를 들어 뉴런이 활성화되면 인핸서-프로모터 고리가 빠르게 형성되어 *FOS* 같은 즉시 초기 유전자(immediate early genes, IEGs)를 켭니다. 덕분에 전체 조절 구조를 처음부터 다시 만들지 않고도 신속한 전사 반응을 일으킬 수 있습니다.

![각인된 IGF2와 H19 locus에서의 3D 염색질 고리 형성과 allele 특이적 CTCF 차단](../assets/figures/Merkenschlager2013-Cell-Fig1.png)

**그림 28-4. *IGF2*/*H19* locus에서 먼 조절 요소를 한데 모으는 3D 염색질 구조.** 각인된 *IGF2*/*H19* locus는 염색질 고리가 기능적 조절 구획을 만드는 방식을 보여 줍니다. 선형 genome(왼쪽 아래 상자)에서는 *IGF2*와 *H19* 프로모터(초록색 화살표)가 differentially methylated region(DMR, 빨간색 insulator)으로 나뉘어 있으며 두 유전자가 공유하는 원거리 인핸서(파란색 상자)는 *H19* 너머에 자리합니다. 부계에서 물려받은 사본인 부계 allele(왼쪽 고리)에서는 DMR이 메틸화되어 CTCF가 결합하지 못하므로 insulator가 비활성화되고 인핸서가 Mediator, Nipbl 및 코헤신에 의해 유지되는 물리적 접촉을 통해 *IGF2* 프로모터로 고리를 이루어 활성화합니다(노란색 원은 전사인자). 모계 allele(오른쪽 고리)에서는 비메틸화 DMR에 CTCF가 결합하여 차단 경계를 형성하고 인핸서와 *IGF2* 사이의 조절 상호작용을 막아 인핸서가 *H19*를 활성화하고 *IGF2*는 침묵하게 만듭니다. 코헤신은 3D 공간에서 인핸서와 프로모터를 함께 유지하는 역할을 하며 회색 원은 염색질 표지를 지닌 뉴클레오솜(nucleosome)을 나타냅니다. Source: Merkenschlager, M. & Odom, D. T. (2013). CTCF and Cohesin: Linking Gene Regulatory Elements with Their Targets. *Cell*, 152(6):1285–1297 ([DOI](https://doi.org/10.1016/j.cell.2013.02.029)). License: Used with attribution.

결국 세포 정체성은 DNA 서열 차이만으로는 설명되지 않으며 조절 구조에서 비롯합니다. 핵심 프로모터가 전사 개시 전 복합체를 조립해 국소적으로 전사를 시작하는 한편 H3K27ac와 H3K4me1 표지를 지닌 인핸서는 CTCF로 구획된 TAD 안에서 코헤신이 이끄는 염색질 고리 형성을 통해 수 Mb 떨어진 곳까지 전사인자 조합에 따른 조절 원리로 표적 유전자의 발현을 조절합니다. 이러한 조직이 enhancer hijacking으로 무너지면 암이 유발될 수 있습니다. 프로모터, 인핸서, 3D 염색질 구획의 작동 방식을 이해했다면 이제 29장에서 다룰 실천적 질문으로 넘어갈 차례입니다. 과학자들은 살아 있는 세포에서 유전자 발현 양상과 히스톤 표지, chromatin accessibility, 단백질 결합의 genome 전반에 걸친 분포를 어떻게 파악하고 현대의 서열-기능 예측 모델(sequence-to-function model)은 DNA 서열만으로 이러한 조절 층위를 어떻게 예측할까요?

