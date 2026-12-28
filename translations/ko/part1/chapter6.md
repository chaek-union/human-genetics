# 6장. 유전체학에서의 NGS 응용

대규모 병렬 시퀀서(massively parallel sequencer)와 단일 분자 시퀀서(single-molecule sequencer)가 유전체 규모 데이터의 비용을 낮추자 임상의와 연구자는 실험 설계상의 현실적인 문제와 마주하게 되었습니다. **전장 유전체 시퀀싱**(whole-genome sequencing, WGS)으로 32억 염기쌍(3.2 billion bp) 전체를 읽을 것인지, 아니면 **전장 엑솜 시퀀싱**(whole-exome sequencing, WES)으로 단백질을 코딩하는 약 1–2%의 DNA에 시퀀싱 자원을 집중할 것인지 하는 선택입니다. 이 결정은 실험실 라이브러리 제작과 데이터 저장부터 어떤 질환 유발 mutation을 찾아내고 무엇을 놓치는지까지 모든 측면을 좌우하며 원시 read가 생물정보학적 variant calling 파이프라인을 거쳐 임상 해석으로 이어지는 흐름을 결정합니다.

---

## 전체를 항상 시퀀싱하지 않는 이유

시퀀싱 기술이 인간 genome의 32억 염기쌍(3.2 billion bp) 전체를 읽을 수 있는데 왜 일부만 골라 시퀀싱할까요? 집 안에서 잃어버린 열쇠를 찾고 있다고 가정해 봅시다. 왜 모든 방, 모든 서랍, 모든 주머니를 전부 뒤지지 않을까요? 답은 간단합니다. 시간, 비용, 현실적 효율성 때문입니다.

유전체학에서도 비슷한 절충에 직면합니다. 다음 두 방식 중 하나를 선택할 수 있습니다.

1. **전체 genome**: 32억 염기(3.2 billion) 전체, 즉 모든 유전자와 유전자 사이의 모든 구간
2. **Exome만 선택**: 단백질을 코딩하는 약 3,000만–5,000만 염기(30–50 million, genome의 약 1–2%)

이 두 접근법 사이의 선택은 우리가 질환 유전자를 발굴하고 환자를 진단하며 연구를 수행하는 방식을 형성해 왔습니다. 각 접근법이 무엇을 제공하고 언제 어떤 방법을 써야 하는지 살펴봅시다.

---

## Exome의 이해: 대부분의 질환 variant가 모인 영역

전장 유전체 시퀀싱(WGS)과 전장 엑솜 시퀀싱(WES)을 비교하기 전에 **exome**이 무엇이며 왜 특별한지 이해해야 합니다.

인간 genome에는 약 20,000개의 단백질 코딩 유전자가 들어 있습니다. 하지만 유전자는 끊김 없이 이어진 DNA 가닥이 아닙니다. 각 유전자는 다음 두 부분으로 나뉩니다.

- **엑손**(exon): RNA 스플라이싱 이후 성숙 RNA에 남는 서열 영역(보통 각 50–200 염기)으로, 단백질 코딩 유전자에서는 단백질 코딩 서열(coding sequence, CDS)뿐 아니라 비번역 영역(untranslated region, UTR)도 포함할 수 있습니다
- **인트론**(intron): 엑손 사이에 놓인 비코딩(non-coding) 부분(종종 수천 염기 길이)

세포가 단백질을 만들 때는 유전자 전체를 RNA로 전사한 뒤 인트론을 잘라내고 엑손만 이어 붙입니다(스플라이싱, splicing)(**그림6-1a**). 성숙 전령 RNA(messenger RNA, mRNA)에는 엑손 서열만 남으며 이 가운데 단백질 코딩 서열(CDS)이 단백질로 번역됩니다.

Genome 안의 모든 엑손을 모아 놓은 집합을 **exome**이라고 합니다. Exome은 전체 DNA의 1–2%, 즉 32억 염기쌍(3.2 billion bp) 가운데 약 3,000만–5,000만 염기쌍(30–50 million bp)에 불과합니다(**그림6-1b**). 그럼에도 exome이 중요한 이유가 있습니다.

**알려진 질환 유발 mutation의 약 85%가 엑손에서 발생합니다**(**그림6-1c**).

왜 그럴까요? 엑손에 단백질을 직접 코딩하는 서열이 들어 있기 때문입니다. 엑손의 단일 염기 치환은 아미노산 하나를 다른 아미노산으로 바꾸거나(missense) 조기 종결 신호를 만들 수 있으며(nonsense) 3의 배수가 아닌 염기 수의 insertion이나 deletion은 해독틀(reading frame)을 밀리게 할 수 있습니다(frameshift). 이러한 변화는 모두 단백질의 기능을 망가뜨려 질환을 일으킬 수 있습니다. 인트론이나 유전자 간 영역(intergenic region)의 변화도 유전자 조절(gene regulation)이나 RNA 스플라이싱에 *영향을 미칠 수는* 있지만 큰 기능적 영향을 낼 가능성은 상대적으로 낮습니다.

이처럼 질환 variant가 엑손에 높게 집중되어 있다는 사실은 새로운 기회를 열었습니다. 병원성 variant(pathogenic variant)의 대부분이 genome의 단 1–2%에 모여 있다면 시퀀싱 자원을 바로 그 구간에 집중할 수 있기 때문입니다.

![엑손이 mRNA에서 이어진 유전자, genome을 나타낸 네모 격자, genome과 알려진 질환 mutation에서 엑손이 차지하는 비율](../assets/figures/ch06_fig01_exome.png)

**그림 6-1. Genome의 작은 일부에 모인 질환 mutation.** (a) RNA에서 인트론을 잘라내고 엑손을 이어 붙입니다. (b) Genome은 네모 3,200개이며 모든 엑손을 합치면 30개(진한 남색)에서 50개(옅은 파란색까지)입니다. 실제 genome에서는 엑손이 모든 염색체에 흩어져 있습니다. (c) 엑손은 genome의 1–2%이지만 알려진 질환 유발 mutation의 약 85%가 엑손에 있습니다.

---

## WES 대 WGS의 직접 비교

세부 내용으로 들어가기 전에 두 접근법의 범위, 데이터 크기, 비용, variant 검출 민감도를 비교해 봅시다(**그림6-2**, **표6-1**).

![서로 다른 위치의 variant가 있는 같은 구간에서 본 WES와 WGS의 depth, 시료 하나의 데이터를 나타낸 네모](../assets/figures/ch06_fig02_wes_and_wgs.png)

**그림 6-2. WES와 WGS가 보는 것.** (a, b) Genome의 같은 구간에서 본 read depth입니다. 붉은색은 variant 네 개이며 채워진 동그라미는 그 검사로 찾은 variant입니다. WES는 엑손에서만 높이 솟고 그 사이에는 read가 없습니다. WGS는 더 낮지만 고른 depth를 보입니다. 곡선은 모의로 만들었습니다. (c) 옅은 네모는 90 GB에서 100 GB까지의 범위입니다.

**표 6-1. 전장 엑솜 시퀀싱(WES)과 전장 유전체 시퀀싱(WGS)의 직접 비교.**

| 항목 | 전장 엑솜 시퀀싱(WES) | 전장 유전체 시퀀싱(WGS) |
|---------|------------------------------|--------------------------------|
| **Coverage** | Genome의 약 1–2%(엑손만 해당) | Genome 전체를 표적으로 함(100%) |
| **표적 크기** | 3,000만–5,000만 염기(30–50 million) | 32억 염기(3.2 billion) |
| **시료당 데이터량** | ~6 GB | ~90–100 GB |
| **비용(2024년)** | ~USD 400–500 | ~USD 600–1,000 |
| **일반적인 read depth** | 100–150× | 30–40× |
| **엑손 내 SNV/indel** | ✓ 우수 | ✓ 우수 |
| **Structural variant** | ✗ 대부분 놓침 | ✓ 검출 가능 |
| **Non-coding variant** | ✗ 놓침 | ✓ 검출 가능 |
| **조절 영역** | ✗ 놓침 | ✓ 검출 가능 |
| **반복 서열 확장**(repeat expansion) | ✗ 놓침 | ✓ 검출 가능(특히 롱리드 활용 시) |
| **분석 복잡도** | 낮음(variant 수가 적음) | 높음(수백만 개 variant) |
| **해석 난이도** | 상대적으로 쉬움(코딩 영역 집중) | 어려움(비코딩 영역 해석 불확실) |
| **Diagnostic yield**(희귀 질환 원인 규명 비율) | 25–50% | 30–55%(소폭 더 높음) |
| **최적 활용** | 코딩 영역의 variant가 원인으로 알려진 질환, 비용 제약이 큰 연구 | 복합 사례, structural variant, 신규 발굴 |

---

## 전장 엑솜 시퀀싱(WES): 집중 접근법

### 작동 원리

WES는 실제로 엑손만 골라 시퀀싱하는 것이 아닙니다. 그렇게 하기는 기술적으로 까다롭기 때문입니다. 대신 **표적 포획**(target capture) 또는 표적 DNA 단편의 비율을 높이는 **농축**(enrichment)이라는 영리한 방법을 사용합니다.

1. DNA를 추출해 작은 조각으로 자릅니다(WGS와 동일합니다)
2. 바이오틴(biotin)으로 표지된, 엑손 서열에 상보적인 짧은 DNA 조각인 특수 "미끼(bait)" 분자를 넣습니다
3. 이 미끼 분자들이 상보적 염기쌍 형성(complementary base pairing)을 통해 엑손 DNA 단편에 결합합니다(**그림6-3a**)
4. 바이오틴과 강하게 결합하는 스트렙타비딘(streptavidin) 코팅 자성 비드(magnetic bead)를 첨가합니다
5. 자석을 이용해 엑손 서열을 포함한 DNA 단편이 결합된 자성 비드를 회수합니다
6. 엑손이 아닌 DNA(인트론과 유전자 간 영역)는 씻어 내 버립니다(**그림6-3b**)
7. 포획된 엑손 단편만 분리해 시퀀싱합니다

![엑손과 짝을 이룬 채 자성 비드에 붙은 미끼, 자석이 있는 용기, 엑손 다섯 개의 depth](../assets/figures/ch06_fig03_target_capture.png)

**그림 6-3. 미끼가 엑손을 골라내는 방법.** (a) 미끼(보라색)가 엑손과 짝을 이룹니다. 미끼의 바이오틴은 자성 비드에 붙은 스트렙타비딘(옅은 회색)에 결합합니다. (b) 자석(N극과 S극)이 엑손 조각이 붙은 비드를 붙잡습니다. 엑손이 없는 조각은 떠다니다가 씻겨 나갑니다. (c) 가상의 유전자에서 본 엑손별 depth입니다. 엑손 4는 G와 C의 비율이 극단적이어서 포획하기 어렵고 read가 적습니다.

여러 재료가 뒤섞인 더미에서 자석으로 금속 조각만 골라내는 장면을 떠올려 봅시다(**그림6-4**).

아래 애니메이션은 *DHODH* 유전자의 한 구간에서 얻은 DNA 조각들이 이 단계를 거치는 모습을 보여 줍니다. 프로브(probe)는 엑손 서열을 충분히 포함한 조각에만 결합하며 자석이 이 조각들을 붙잡는 동안 나머지는 씻겨 나갑니다. 포획된 조각들을 유전자 위에 다시 올려놓으면 엑손과 바로 인접한 인트론 일부가 덮입니다.

<iframe src="../assets/animations/exome-capture.html" title="바이오틴 프로브와 자석으로 엑손만 남겨 두는 과정" loading="lazy" style="display:block;width:100%;height:595px;margin:1.5em 0 1em;border:0">

![바이오틴 프로브와 자석으로 엑손만 남겨 두는 과정](../assets/animations/exome-capture.png)

</iframe>

![바이오틴 표지 표적 포획 프로브와 자성 비드를 사용하는 전장 엑솜 시퀀싱 작업 흐름](../assets/figures/microbenotes-wes.jpg)

**그림 6-4. 표적 포획을 이용한 WES 과정.** DNA 추출과 단편화(fragmentation) 이후 바이오틴 표지 프로브(미끼)가 엑손 서열에 특이적으로 결합합니다. 스트렙타비딘 코팅 자성 비드가 프로브가 결합한 조각을 포획해 엑손을 인트론과 유전자 간 영역으로부터 물리적으로 분리함으로써 시퀀싱 자원을 단백질 코딩 영역에 집중합니다. Source: Microbe Notes, [Whole Exome Sequencing](https://microbenotes.com/whole-exome-sequencing/). License: Used with attribution.

Agilent SureSelect, Illumina TruSeq, Twist Bioscience 같은 회사에서 공급하는 **상용 포획 키트**는 제품마다 겨냥하는 엑손 범위와 포획 효율(capture efficiency)이 조금씩 다릅니다. 모든 엑손이 똑같이 잘 포획되는 것은 아니어서 GC 함량이 극단적이거나 반복 서열, 복잡한 이차 구조(secondary structure)를 지닌 구간에는 coverage 공백이 자주 생기며(**그림6-3c**) 엑손 deletion이 발생하면 프로브 결합 자체가 사라집니다.

### 역사적 성과: 밀러 증후군(2010년)

WES는 이 접근법의 대표적인 사례가 된 2010년 논문으로 결정적 돌파구를 열었습니다. 연구진은 서로 형제자매 관계인 환자 2명과 혈연관계가 없는 환자 2명, 총 4명의 **밀러 증후군**(Miller syndrome) 환자를 연구하고 있었습니다. 밀러 증후군은 안면 기형을 유발하는 희귀 발달 질환으로, 전통적인 유전자 탐색 방법은 모두 실패한 상태였습니다.

전략은 단순했지만 획기적이었습니다.
1. 환자 4명의 모든 엑손을 시퀀싱합니다
2. 흔한 다형성(polymorphism)이 아닌 rare variant에 집중합니다
3. 열성 질환(recessive disease)에서 예상되는 대로 네 환자 모두에서 이러한 variant 두 개를 지닌 유전자를 찾습니다(**그림6-5a**)

네 환자 모두의 조건에 맞는 유전자는 *DHODH* 단 하나뿐이었습니다(**그림6-5b**). 검사를 받은 건강한 부모는 각자 variant를 하나씩만 지니고 있었기 때문에 질환이 나타나지 않았습니다. *DHODH*는 그전까지 어떤 인간 질환과도 연관된 적이 없는 유전자였습니다. 이 발견은 수년 대신 수개월 만에, 수백만 달러 대신 수천 달러의 비용으로 이루어졌습니다.

![건강한 보인자 부모와 환자인 두 자녀의 가계, 환자 네 명의 후보 유전자와 공통된 유전자 하나](../assets/figures/ch06_fig05_miller_syndrome.png)

**그림 6-5. 밀러 증후군 유전자를 찾는 과정.** (a) 막대 하나는 유전자 copy 하나이며 파란색은 어머니, 노란색은 아버지에게서 온 것입니다. 붉은색 띠와 보라색 띠는 이 유전자에 생긴 서로 다른 variant입니다. 부모는 각자 바뀐 copy 하나와 온전한 copy 하나를 지니며 건강합니다. 두 형제자매는 바뀐 copy를 양쪽에서 물려받았습니다. (b) 작은 막대 하나는 단백질을 바꾸는 rare variant를 두 개 이상 지닌 유전자입니다. 형제자매 두 명은 이 가운데 9개(각 줄의 파란색과 붉은색)를 공유하며 네 환자 모두에게 남는 유전자는 *DHODH*(붉은색)뿐입니다. 옅은 막대는 공유하지 않는 유전자입니다. 수치는 원래 논문의 값입니다.

아래 애니메이션은 논문에 발표된 수치를 바탕으로 이 탐색 과정을 재현합니다. 각 환자에게는 단백질의 아미노산 서열을 변화시키는 variant를 지닌 유전자가 수천 개 있지만 rare variant를 두 개 이상 지닌 유전자는 수십 개에 불과합니다. 모든 환자의 질환을 같은 유전자가 설명해야 하므로 환자를 한 명씩 추가할 때마다 후보가 걸러져 결국 *DHODH* 하나만 남습니다.

<iframe src="../assets/animations/miller-shared-gene.html" title="네 명의 exome이 밀러 증후군의 원인을 유전자 하나로 좁히는 과정" loading="lazy" style="display:block;width:100%;height:620px;margin:1.5em 0 1em;border:0">

![네 명의 exome이 밀러 증후군의 원인을 유전자 하나로 좁히는 과정](../assets/animations/miller-shared-gene.png)

</iframe>

이 논문은 WES 시대의 문을 열었습니다. 이제 연구자들은 환자 몇 명만 시퀀싱해도 희귀 질환의 원인 유전자를 찾아낼 수 있게 되었습니다.

### WES의 임상적 파급력

WES는 25–50%의 diagnostic yield(유전적 원인을 규명하는 비율)를 기록하며 희귀 질환 진단의 일차 유전학적 검사로 빠르게 자리 잡았습니다. 유전 질환이 의심되는 환자 가운데 약 4분의 1에서 절반의 사례에서 유전적 원인을 규명한다는 뜻입니다. 이 환자들이 대개 수년간 진단에 이르지 못한 검사를 거쳐 왔다는 점을 생각하면 놀라운 성과입니다.

**WES가 잘 작동하는 경우**:
- 희귀 멘델 유전 질환(Mendelian disorder, 단일 유전자 질환)
- 코딩 영역의 variant가 주원인으로 알려진 질환
- 여러 유전자를 한꺼번에 선별 검사해야 하는 상황
- 비용이 중요한 고려 요소인 경우

**WES가 한계를 보이는 경우**:
- 알려진 질환 유전자에서 variant가 발견되지 않은 경우
- 환자의 질환이 non-coding variant에서 비롯되었을 가능성이 있는 경우
- Structural variant가 관여했을 가능성이 있는 경우(WES도 다른 시료와 read depth를 비교해 일부 deletion과 duplication을 찾을 수 있으나 작은 deletion이나 duplication과 대부분의 재배열[rearrangement]은 놓칩니다)
- 기술적으로 포획이 까다로운 엑손에 coverage 공백이 생긴 경우

---

## 전장 유전체 시퀀싱(WGS): 포괄적 접근법

### 작동 원리

WGS는 개념적으로 WES보다 단순합니다. 말 그대로 전체를 시퀀싱합니다.

1. DNA를 추출해 조각으로 자릅니다
2. 시퀀싱용 어댑터를 붙입니다
3. 모든 조각을 시퀀싱합니다
4. Reference genome(기준이 되는 참조 유전체)에 정렬(alignment)합니다

표적 포획 단계도, 농축 단계도 없습니다. 전체를 그대로 시퀀싱합니다(**그림6-6**).

아래 애니메이션은 *DHODH* 유전자의 같은 구간을 두 방법으로 읽는 모습을 보여 줍니다. WGS read는 유전자 전체를 고르게 덮는 반면 WES read는 포획된 엑손 위에 집중적으로 쌓입니다. 엑손 안의 variant는 두 방법 모두에서 보이지만 인트론 한가운데의 variant는 WES에 read가 없으므로 WGS에서만 나타납니다.

<iframe src="../assets/animations/wes-wgs-depth.html" title="같은 유전자 위에 쌓이는 WGS와 WES read의 비교" loading="lazy" style="display:block;width:100%;height:632px;margin:1.5em 0 1em;border:0">

![같은 유전자 위에 쌓이는 WGS와 WES read의 비교](../assets/animations/wes-wgs-depth.png)

</iframe>

![표적 농축 없이 코딩 DNA와 비코딩 DNA를 모두 덮는 전장 유전체 시퀀싱 작업 흐름](../assets/figures/microbenotes-wgs.jpg)

**그림 6-6. 전장 유전체 시퀀싱(WGS) 작업 흐름.** WGS는 WES에서 사용하는 선택적 농축 단계 없이 단백질 코딩 엑손, 인트론, 조절 요소(regulatory element), 유전자 간 서열 등 genome 전반을 시퀀싱 범위에 포함하므로 다양한 유형의 variant를 검출할 수 있습니다. Source: Microbe Notes, [Whole Genome Sequencing](https://microbenotes.com/whole-genome-sequencing/). License: Used with attribution.

### 전체를 볼 수 있는 힘: 실제 사례

**Structural variant**: 발달 지연과 발작을 보이는 한 환자의 WES 검사에서는 원인 variant가 검출되지 않았습니다(negative 결과). 이어 시행한 WGS에서 한 신경발달 유전자의 엑손 3개를 통째로 없애는 큰 deletion이 드러났습니다. 엑손이 결실되면 미끼가 결합할 DNA가 없습니다. WES에서는 이 모습이 포획 불량과 비슷해 보여 deletion을 놓칩니다(**그림6-7a**). 반면 WGS는 해당 구간의 read depth 감소와 결실 경계(breakpoint)를 지지하는 read를 통해 deletion을 검출했습니다(**그림6-7b**). WES가 원인을 찾지 못한 사례의 약 5–10%에서 이런 일이 일어납니다.

![엑손 세 개가 결실된 유전자와 엑손 세 개를 포획하기 어려운 유전자, 각각의 WES와 WGS read](../assets/figures/ch06_fig07_empty_exons.png)

**그림 6-7. 엑손이 비어 보이는 두 가지 이유.** 왼쪽은 두 염색체 copy 모두에서 엑손 2–4가 결실된 경우입니다(붉은 점선 테두리). 오른쪽은 DNA가 온전하지만 미끼가 엑손 2–4를 잘 포획하지 못한 경우입니다. (a) WES에서는 deletion이 있으면 엑손 2–4의 read가 없고 포획이 나쁘면 거의 없거나 전혀 없으므로 두 경우가 비슷해 보입니다. (b) WGS는 두 경우를 구별합니다. Deletion이 있으면 read가 경계에서 끊기고 일부 read(붉은색)는 양쪽 DNA를 이어 줍니다. WES read는 노란색이고 WGS read는 파란색입니다. 유전자와 read는 가상의 예입니다.

아래 애니메이션은 WES에서 비어 있는 엑손을 해석하기 어려운 이유를 보여 줍니다. 엑손에 read가 없는 것은 DNA가 실제로 빠져서일 수도 있고 프로브 포획이 부실해서일 수도 있는데 WES에서는 두 상황이 똑같이 보입니다. 반면 WGS는 deletion 주변까지 빠짐없이 덮으므로 비어 있는 구간이 도드라지며 이어 붙은 양 끝을 가로지르는 read가 deletion의 경계를 정확히 표시합니다.

<iframe src="../assets/animations/missing-exons.html" title="엑손 세 개의 deletion이 WES와 WGS에서 보이는 차이" loading="lazy" style="display:block;width:100%;height:599px;margin:1.5em 0 1em;border:0">

![엑손 세 개의 deletion이 WES와 WGS에서 보이는 차이](../assets/animations/missing-exons.png)

</iframe>

**조절 영역 variant**(regulatory variant): 베타 지중해빈혈(beta-thalassemia, 헤모글로빈 생성 감소)의 일부 유형은 단백질 코딩 서열(CDS)이 아니라 *HBB* 유전자의 조절 영역에 생긴 mutation 때문에 발생합니다(**그림6-8a**). 이런 variant는 WES에서는 놓치지만 WGS로는 검출할 수 있습니다.

**Deep intronic variant**(인트론 내부 깊숙한 곳의 variant): WES가 엑손과 인트론의 경계 부위는 포획하지만 인트론 깊은 곳의 variant는 정상적으로 사용되지 않는 splice site를 활성화하거나 기존 부위를 망가뜨릴 수 있습니다(**그림6-8b**). 이러한 **cryptic splice variant**는 비정상적인 RNA 스플라이싱을 유발해 질환을 일으킬 수 있지만 WES의 범위 밖에 놓여 있습니다.

### Non-coding variant라는 새로운 개척지

WGS는 genome의 약 98%를 차지하는 비코딩 영역(non-coding region)에 존재하는 variant 연구의 문을 열어 줍니다. 비코딩 서열의 상당 부분은 기능적으로 중립이지만 일부 구간은 결정적인 역할을 합니다. 인핸서(enhancer)와 프로모터(promoter)는 유전자가 언제 어디서 발현될지 조절하므로 인핸서의 mutation은 수십만 염기 떨어진 유전자에 영향을 미쳐(**그림6-8c**) 유전자 자체를 건드리지 않고도 질환을 일으킬 수 있습니다.

![프로모터, 인트론, 멀리 떨어진 인핸서에 variant가 있는 유전자와 보통 유전자의 비교](../assets/figures/ch06_fig08_outside_the_exons.png)

**그림 6-8. 엑손 밖의 variant.** 붉은 핀은 variant이고 남색 상자는 엑손입니다. (a) 프로모터(보라색)의 variant는 mRNA의 양을 줄일 수 있습니다. (b) 인트론 깊은 곳의 variant는 새로운 splice site를 만들 수 있습니다. 그러면 인트론의 일부(금색)가 mRNA에 남습니다. (c) 인핸서(초록색)는 DNA 고리를 통해 프로모터와 만나며 단백질(베이지색)이 이 접촉을 붙잡아 줍니다. 인핸서에 variant가 생기면 접촉이 사라지고 유전자가 발현되지 않습니다. 모두 모식도입니다.

**남은 과제**: 어떤 non-coding variant가 실제로 중요한지는 아직 배워 가는 단계입니다. 인간 genome에는 수백만 개의 non-coding variant가 존재하며 기능적 variant와 중립적 variant를 가려내는 일은 여전히 어렵습니다.

---

## 기술적 과정: 시료에서 variant까지

전장 유전체를 시퀀싱하든 exome만 시퀀싱하든 기본 작업 흐름은 유사하며 WES에 엑손을 분리하는 표적 포획 단계가 추가된다는 점이 핵심 차이입니다. 이 절에서는 혈액 시료 하나가 유전적 variant 목록으로 바뀌기까지의 실험실 단계와 계산 단계를 차례로 따라갑니다.

### 1단계: 라이브러리 제작

**라이브러리 제작**(library preparation)은 DNA 시료를 시퀀싱 장비가 읽을 수 있는 형태로 변환하는 과정입니다. 작업 흐름은 숏리드(short-read) 플랫폼(Illumina)과 롱리드(long-read) 플랫폼(PacBio, Nanopore) 사이에서 크게 다르며 각 플랫폼 고유의 시퀀싱 화학(sequencing chemistry)에 맞추어 최적화되어 있습니다(**그림6-9**).

![세 플랫폼의 조각 길이를 축척에 맞춘 막대, 플랫폼별 라이브러리 분자, 준비 시간 막대](../assets/figures/ch06_fig09_libraries.png)

**그림 6-9. 라이브러리를 만드는 세 가지 방법.** (a) 막대는 Illumina와 PacBio에서 흔히 쓰는 조각 길이의 최댓값과 Oxford Nanopore의 100,000 bp를 나타냅니다. Oxford Nanopore는 이보다 훨씬 긴 분자도 읽을 수 있습니다. (b) 어댑터는 남색과 초록색이고 시료 DNA는 플랫폼의 색으로 나타냈습니다. 분자의 크기는 축척에 맞지 않습니다. (c) 준비 시간은 각각 4–8시간, 3–6시간, 10분–2시간입니다. 값은 **표6-2**와 같습니다.

#### Illumina 라이브러리 제작(숏리드 시퀀싱)

Illumina 라이브러리 제작은 WGS와 WES 모두에서 가장 널리 쓰이는 방식으로, 수십억 개의 짧고 매우 정확한 read를 생성하는 데 최적화되어 있습니다.

**동영상 자료**: Illumina 라이브러리 제작의 상세한 시연은 Nextera 라이브러리 제작 모범 사례를 다루는 [Illumina 전문가 튜토리얼](https://www.youtube.com/watch?v=o8wXyRTHIkk)에서 확인할 수 있습니다.

**작업 흐름 개요**:

**1. DNA 추출과 품질 관리**
- 투입량: WGS 약 1 μg, WES 약 200–500 ng
- 품질의 중요성: 분해된 DNA는 불량한 결과로 이어집니다
- 분광광도법(spectrophotometry, UV 흡광도)과 형광측정법(fluorometry)으로 품질을 평가합니다

**2. 단편화**
- **단편화가 필요한 이유**: Illumina 시퀀서는 긴 DNA 분자를 읽을 수 없습니다
- **방법**: 초음파 파쇄(sonication) 또는 효소 절단(enzymatic digestion)
- **목표 크기**: 150–500 bp 조각
- 결과: 숏리드 시퀀싱에 적합한 크기의 DNA 단편이 생성됩니다

**3. 말단 수선과 어댑터 연결**
- 단편화 직후 DNA 단편의 양 끝은 고르지 않은 상태입니다
- 효소로 끝을 다듬어 깔끔한 평활 말단(blunt end)을 만듭니다(말단 수선, end repair)
- 양 끝에 짧은 합성 DNA 서열인 **어댑터**(adapter)를 연결합니다(어댑터 연결, adapter ligation).
  - 프라이머 결합 부위(primer binding site) 제공
  - 플로우 셀 부착 기능 부여
  - 여러 시료를 섞어 동시에 읽는 멀티플렉싱(multiplexing)용 바코드 포함

**4. PCR 증폭**(PCR amplification)
- 라이브러리를 약 12–15 사이클로 증폭합니다
- 시퀀싱에 필요한 수십억 개의 복제본을 생성합니다
- **절충점**: GC 함량이 높거나 낮은 영역의 증폭 효율이 달라 일부 편향이 생깁니다

**5. 표적 포획(WES 전용)**
- WES와 WGS를 가르는 추가 단계입니다
- 엑손에 상보적인 바이오틴 표지 프로브를 사용합니다
- 자성 비드로 프로브가 결합한 조각을 포획합니다
- 비엑손 DNA는 씻어 냅니다
- 자세한 설명은 앞선 WES 절을 참조하십시오

**6. 품질 관리**
- Bioanalyzer/TapeStation: 조각 크기 분포 확인
- qPCR/형광측정법: 라이브러리 농도 측정
- WES의 경우: 엑손 농축 성공 여부 확인

**핵심 강점**: 높은 정확도(>99.9%), 대규모 처리량(수십억 read), 잘 정립된 프로토콜

**한계**: 숏리드는 반복 영역과 structural variant의 구조 규명에 취약합니다

#### PacBio 라이브러리 제작(롱리드 HiFi 시퀀싱)

PacBio 라이브러리 제작은 같은 분자를 여러 번 반복해 읽을 수 있는 원형 DNA 주형(DNA template)을 만들어 정확도가 높은 롱리드를 얻습니다.

**동영상 자료**: PacBio와 Nanopore 라이브러리 제작 작업 흐름은 이 [비교 튜토리얼](https://www.youtube.com/watch?v=5U57_0SWFr4)에서 확인할 수 있습니다.

**작업 흐름 개요**:

**1. DNA 추출과 품질 관리**
- 투입량: 고분자량 DNA(high-molecular-weight DNA, HMW DNA) 약 500 ng
- **핵심 조건**: DNA의 품질이 높고 온전해야 하며 단편화가 일어나면 롱리드의 장점이 사라집니다
- 긴 분자를 보존하기 위해 DNA 손상을 최소화하는 추출법을 사용합니다

**2. 단편화(완만한 처리)**
- **목표 크기**: 15,000–20,000 bp(Illumina read 길이의 약 100배)
- 더 긴 조각을 유지하기 위해 **제어된 전단 처리**(controlled shearing)를 사용합니다
- 초장쇄 DNA 분자를 다룰 때는 단편화를 완전히 생략할 수도 있습니다

**3. 말단 수선과 헤어핀 어댑터 연결**
- 조각 말단을 정돈합니다
- **핵심 차이**: **헤어핀 어댑터**(hairpin adapter)를 붙여 **SMRTbell 주형**을 만듭니다
- SMRTbell은 DNA 단편의 양쪽 말단이 헤어핀 어댑터로 연결된 원형 DNA 주형입니다
- 이 원형 구조 덕분에 중합효소가 같은 분자를 여러 차례 반복해 읽을 수 있습니다

**4. PCR 증폭 없음(일반적으로 생략)**
- PacBio HiFi는 대부분 **native DNA**(PCR 증폭을 거치지 않아 원래의 염기 변형 정보를 보존하고 있는 DNA)를 직접 시퀀싱합니다
- PCR을 생략하면 증폭 편향이 없어지고 메틸화(methylation) 같은 DNA 변형이 그대로 보존됩니다
- 후성유전 표지(epigenetic mark)를 동시에 검출할 수 있습니다

**5. 품질 관리**
- 조각 길이 분포 확인(롱리드에서 결정적으로 중요합니다)
- SMRTbell 주형 온전성 점검
- 라이브러리 농도 정량

**HiFi의 강점**: 중합효소가 SMRTbell 주형을 10–20회 순환하며 같은 DNA 서열을 반복해 읽습니다. 여러 차례 반복 판독한 결과에서 consensus sequence를 계산해 긴 read에서도 >99.9%의 정확도를 달성합니다.

**핵심 강점**: 롱리드(10–20 kb), 높은 정확도, PCR 편향 없음, DNA 변형 검출 가능

**한계**: Illumina보다 낮은 처리량, 염기당 높은 비용

#### Oxford Nanopore 라이브러리 제작(ultra-long-read 시퀀싱)

Nanopore 라이브러리 제작은 가장 단순하고 빠르며 ultra-long read와 휴대형 시퀀싱까지 가능하게 합니다.

**동영상 자료**: Nanopore 작업 흐름은 앞서 소개한 [비교 튜토리얼](https://www.youtube.com/watch?v=5U57_0SWFr4)을 참조하십시오.

**작업 흐름 개요**:

**1. DNA 추출과 품질 관리**
- 투입량: 가변적(매우 적은 양으로도 수행 가능)
- **목표**: 초고분자량 DNA(ultra-high-molecular-weight DNA) 추출
- 일부 프로토콜에서는 >100 kb, 심지어 >1 Mb의 온전한 분자를 얻습니다

**2. 최소한의 단편화 또는 무단편화**
- Nanopore는 **단편화하지 않은 native DNA**를 그대로 시퀀싱할 수 있습니다
- 분자가 길수록 read도 길어집니다
- 일부 프로토콜은 단편화 단계를 아예 건너뜁니다

**3. 어댑터 연결**
- **두 가지 방식**:
  - **연결 기반**(Ligation-based): DNA 말단에 어댑터를 연결하는 방식(정확도가 더 높습니다)
  - **Transposase 기반**(Rapid Kit): 제작 속도가 빠르지만 AT가 풍부한 영역에서 약간의 편향이 생깁니다
- 어댑터에는 DNA를 나노포어로 밀어 넣는 **모터 단백질**(motor protein)이 붙어 있습니다

**4. PCR 증폭 없음(PCR-Free)**
- Nanopore는 **native DNA**를 직접 시퀀싱합니다
- 염기 변형(base modification)을 포함한 모든 생물학적 정보를 그대로 보존합니다
- 모든 플랫폼 중 라이브러리 제작이 가장 빠릅니다(Rapid Kit 사용 시 약 10분 만에 완료 가능)

**5. 최소한의 품질 관리**
- 간단한 농도 확인
- 곧바로 시퀀서에 탑재할 수 있습니다

**Nanopore의 강점**: 가장 단순한 라이브러리 제작, 실시간 시퀀싱(데이터 생성을 실시간으로 확인), ultra-long read(>100 kb, 때로는 >1 Mb), 휴대형 장비(USB 크기의 MinION)입니다.

**핵심 강점**: Ultra-long read, 최단 시간 라이브러리 제작, 휴대형 시퀀싱, 실시간 결과, native DNA 시퀀싱

**한계**: Illumina/PacBio보다 염기당 오류율이 높고(빠르게 개선 중) 시퀀싱 run당 처리량이 낮습니다

#### 플랫폼별 비교와 응용 선택

라이브러리 제작 단계, read 길이, 정확도, 증폭 요건은 시퀀싱 플랫폼마다 뚜렷하게 다릅니다(**표6-2**).

**표 6-2. Illumina, PacBio HiFi, Oxford Nanopore 플랫폼의 라이브러리 제작과 성능 비교.**

| 항목 | Illumina | PacBio HiFi | Oxford Nanopore |
|---------|----------|-------------|-----------------|
| **라이브러리 제작 시간** | 4–8시간 | 3–6시간 | 10분–2시간 |
| **Read 길이** | 150–300 bp | 10–20 kb | 10–100+ kb |
| **정확도** | >99.9% | >99.9% | 95–99% |
| **PCR 증폭** | 있음(보통) | 없음(보통) | 없음 |
| **최적 활용** | WES, 고처리량 WGS | Structural variant, phasing(각 allele이 어느 염색체 copy에 속하는지 결정하는 과정) | Ultra-long read, genome assembly |
| **단편화** | 필수 | 제어된 단편화 | 최소화 또는 생략 |
| **핵심 특징** | WES용 표적 포획 | SMRTbell 원형 주형 | 모터 단백질, 휴대성 |

**핵심 판단 기준**: 과학적 질문에 맞추어 플랫폼을 선택하십시오.
- 저렴하고 정확한 수십억 개의 read가 필요하다면 → Illumina
- Structural variant의 구조 규명이나 haplotype phasing이 필요하다면 → PacBio
- Ultra-long read나 휴대형 또는 신속 시퀀싱이 필요하다면 → Nanopore

### 2단계: 시퀀싱

#### Illumina 시퀀싱(WGS와 WES의 표준)

제작된 라이브러리는 실제 시퀀싱이 일어나는 수백만 개의 미세 지점이 있는 유리 슬라이드인 **플로우 셀**(flow cell)에 탑재합니다.

**클러스터 생성**: 라이브러리 조각이 플로우 셀 표면의 올리고뉴클레오타이드(oligonucleotide)에 결합한 뒤 "브리지 증폭(bridge amplification)"을 거쳐 약 1,000개의 동일 복제본이 밀집된 클러스터를 형성합니다. 단일 분자 하나만으로는 검출할 만큼 충분한 신호가 나오지 않으므로 클러스터로 신호를 증폭합니다.

**합성 기반 시퀀싱**(Sequencing by Synthesis, SBS):
1. 서로 다른 형광 염료가 붙은 네 가지 뉴클레오타이드(A, C, G, T)를 DNA 중합효소와 함께 넣습니다
2. 중합효소가 합성 중인 각 가닥에 염기 하나를 붙입니다. 이 염기는 추가 결합을 막는 **가역 종결자**(reversible terminator)입니다
3. 카메라가 각 클러스터에서 어떤 색(즉, 어떤 염기)이 결합했는지 촬영해 기록합니다
4. 형광 표지와 종결자를 화학적으로 제거합니다
5. 이 과정을 150–300 사이클 반복합니다

이 과정을 통해 수백만 개의 숏리드가 동시에 생성되며 일반적으로 각 조각의 양 끝을 모두 읽는 **페어드엔드 시퀀싱**(paired-end sequencing)으로 2×150 bp를 산출합니다.

**일반적인 산출량**:
- WES: 약 5,000만–1억 개(50–100 million) read(데이터 약 6–10 GB)
- WGS: 약 10억 개(1 billion) read(데이터 약 90–100 GB)

#### PacBio Revio 시퀀싱(WGS, 특히 structural variant용)

PacBio는 **zero-mode waveguide**(ZMW)라 불리는 미세한 well 2,500만 개(25 million)가 배열된 **SMRT Cell**을 사용합니다. 각 well에는 DNA 중합효소 한 분자가 들어 있습니다.

**단일 분자 실시간 시퀀싱**(Single-Molecule Real-Time sequencing, SMRT 시퀀싱):
- 각 ZMW에 원형 DNA인 SMRTbell 주형 하나를 넣습니다
- 중합효소가 염기를 결합할 때마다 짧은 빛의 펄스가 반짝입니다
- 중합효소가 주형을 여러 번 돌며 같은 서열을 반복해서 읽습니다
- **HiFi read**: 같은 분자를 10–20회 읽고 consensus sequence를 구함으로써 >99.9%의 정확도를 달성합니다

**Read 길이**: 평균 15,000–20,000 bp이며 일부는 100,000 bp를 넘습니다. 이처럼 길고 정확한 read는 유전자 전체를 가로지르고 structural variant의 구조를 규명하며 variant의 phasing을 수행하고 반복 서열 영역을 가로질러 시퀀싱할 수 있습니다.

#### Oxford Nanopore 시퀀싱(ultra-long read용)

Nanopore 시퀀싱은 막에 박힌 단백질 구멍으로 DNA를 통과시킵니다. 염기가 지나갈 때마다 전류를 고유한 방식으로 교란하므로 ultra-long read(>100,000 bp, 때로는 >100만 bp[1 million bp]), 실시간 결과, USB 크기의 MinION 같은 휴대형 장비 운용이 가능합니다.

### 3단계: Variant calling, read에서 생물학적 의미까지

시퀀싱이 끝나면 수백만에서 수십억 개의 read가 손에 들어옵니다. 이제부터는 이 사람의 genome이 어떻게 생겼고 참조 서열과 무엇이 다른지 밝혀내는 계산 과정이 시작됩니다(**그림6-10**).

![Read의 품질 점검, 정렬, duplicate 표시, variant 검출, 필터링, 주석을 차례로 보여 주는 작은 그림 여섯 개](../assets/figures/ch06_fig10_from_reads_to_variants.png)

**그림 6-10. Read에서 variant까지.** 파란색은 read이고 붉은색은 참조 서열과 다른 부분입니다. (a) Read 끝의 점수가 낮은 염기를 잘라냅니다(FastQC로 점검). (b) 각 read를 참조 서열의 제자리에 놓습니다(BWA, Minimap2). (c) 시작과 끝이 같은 read는 한 분자의 복제본입니다. 하나만 남기고 나머지(점선)는 표시해 둡니다(Picard). (d) 여러 read에서 나타나는 차이는 variant입니다. Read 하나에만 나타나는 차이는 대개 오류입니다(GATK, FreeBayes, DeepVariant). (e) Depth가 낮거나 지지하는 read가 하나뿐인 결과는 제거합니다. (f) 주석 단계에서 variant에 대해 알려진 정보를 덧붙입니다(VEP, ANNOVAR, SnpEff).

#### 원시 read 품질 관리

각 base call에는 품질 점수(quality score, Q 점수)가 부여됩니다.
- Q20 = 99% 정확도(100 염기당 오류 1개)
- Q30 = 99.9% 정확도(1,000 염기당 오류 1개)
- Q40 = 99.99% 정확도(10,000 염기당 오류 1개)

**FastQC**는 염기 위치별 품질, 서열 중복 수준, 어댑터 오염, GC 함량 분포를 점검합니다. 주로 read 양 끝에 몰려 있는 저품질 염기와 어댑터 서열을 잘라냅니다(트리밍, **그림6-10a**).

#### Reference genome 정렬

Read를 genome상의 원래 위치에 다시 배치해야 합니다.

**정렬 도구**(aligner):
- **BWA**(Burrows-Wheeler Aligner): Illumina 숏리드의 표준 aligner입니다
- **Minimap2**: 롱리드(PacBio, Nanopore)용으로 설계된 aligner입니다

Aligner는 각 read를 reference genome(예: GRCh38 또는 T2T-CHM13)과 비교해 가장 잘 일치하는 위치를 찾고(**그림6-10b**) **BAM 파일**(Binary SAM format, Sequence Alignment/Map의 바이너리 형식)을 생성합니다.

**어려운 점**: 반복 영역은 숏리드에 정렬 모호성을 일으킵니다. Structural variant는 잘못된 정렬을 유발하거나 정렬 자체를 막기도 합니다.

#### PCR duplicate 식별 및 표시

PCR 과정에서 동일한 원본 DNA 분자의 복제본이 많이 만들어지는데 이를 **PCR duplicate**라고 합니다. **Picard MarkDuplicates** 같은 도구는 read의 정렬 좌표와 방향 등의 정보를 이용해 PCR duplicate를 식별하고 표시합니다(**그림6-10c**). 이러한 duplicate를 독립적인 read로 취급하면 read depth가 인위적으로 부풀려지고 variant calling에 편향이 생길 수 있습니다.

#### Variant 검출

정교한 소프트웨어 도구가 통계 모형을 이용해 실제 variant와 시퀀싱 오류를 구별합니다.

**대표적인 도구**:
- **GATK**(Genome Analysis Toolkit): 브로드 연구소(Broad Institute)에서 개발한 표준 도구입니다
- **FreeBayes**: 베이지안(Bayesian) 방식의 variant caller입니다
- **DeepVariant**: 구글(Google)이 딥러닝과 AI를 적용해 개발한 도구입니다

**작동 방식**: Genome의 각 위치에서 variant caller는 그 위치를 덮는 모든 read를 쌓아 올려(**그림6-10d**) 각 염기를 지지하는 read 수를 집계하고 시퀀싱 오류 대비 실제 variant일 가능도(likelihood)를 계산하며 품질 점수와 read depth(20–30개 이상이면 높은 신뢰도)를 확인한 뒤 통계 필터를 적용합니다.

**예시**:
- 참조 서열의 chr1:12345 위치: G
- 시료 결과: read 28개가 A를 지지(모두 Q30 이상), read 2개가 G를 지지(Q15, Q20)
- 결론: G/G가 아닌 실제 **동형접합**(homozygous) **SNV**(A/A)일 가능성이 높습니다(**그림6-11a**)

**출력**: 검출된 모든 variant의 위치, reference allele(REF, 기준 서열 allele)과 alternate allele(ALT, 기준 서열과 다른 allele), 품질 점수, genotype, read depth를 정리한 **VCF 파일**(Variant Call Format)이 생성됩니다.

![참조 염기가 G인 위치에 쌓인 read 30개의 세 가지 예, A를 보이는 read는 각각 28개, 15개, 9개](../assets/figures/ch06_fig11_reads_at_one_position.png)

**그림 6-11. 한 위치를 덮는 read 30개.** 참조 염기는 G(노란색)이고 초록색은 A를 보이는 read입니다. 화살표 하나가 read 하나이며 화살표 방향이 read의 방향입니다. (a) 거의 모든 read가 A이므로 두 염색체 copy가 모두 variant를 지닙니다. 옅은 네모 두 개는 품질이 낮은 염기 G입니다. (b) Read의 절반이 A이며 copy 하나만 variant를 지닐 때 예상되는 모습입니다. (c) A가 정방향 read에만 나타납니다. 실제 variant라면 양쪽 방향에서 모두 나타나야 합니다. Read는 가상의 예입니다.

#### Variant 필터링

초기 variant calling 결과에는 위양성(false positive)이 섞여 있습니다. 다음 기준에 따라 분석 artifact를 걸러냅니다(**그림6-10e**).
- 최소 read depth(≥10–20개 read)
- 품질 임계값(≥20 또는 ≥30)
- 가닥 편향(strand bias, 지지하는 read가 모두 한쪽 가닥에서만 나왔다면 오류일 가능성이 큽니다, **그림6-11c**)
- Allele balance(이형접합[heterozygous] variant라면 각 allele을 지지하는 read가 약 50%씩 나타나는 것이 정상입니다, **그림6-11b**)

**결과**: WGS인지 WES인지에 따라 수천 개에서 수백만 개의 신뢰도 높은 variant 집합이 완성됩니다.

#### Variant 주석

**주석 도구**(VEP, ANNOVAR, SnpEff)가 각 variant에 생물학적 맥락을 덧붙입니다(**그림6-10f**).

**유전체 위치**: 유전자 내부인지, 어느 유전자인지, 엑손, 인트론, 유전자 간 영역 중 어디인지 확인합니다.

**기능적 영향**:
- **Synonymous variant**: DNA 서열은 바뀌지만 아미노산은 바뀌지 않습니다
- **Missense variant**: 아미노산이 다른 아미노산으로 바뀝니다
- **Nonsense variant**: 조기 종결 코돈이 생깁니다
- **Frameshift variant**: Insertion이나 deletion으로 해독틀이 밀립니다
- **Splice site variant**: RNA 스플라이싱 과정에 영향을 미칩니다

**집단 빈도**(population frequency): gnomAD 같은 데이터베이스에서 얼마나 흔한지 확인합니다. 희귀 멘델 유전 질환의 원인 variant를 탐색할 때 흔한 variant(>1%)는 대개 benign(질환을 유발하지 않는 것으로 분류됨)일 가능성이 높아 우선순위가 낮습니다. 다만 집단 빈도만으로 임상적 병원성을 확정할 수는 없습니다.

**임상적 의의**(clinical significance): ClinVar에 등재되어 있는지, 임상적 분류(pathogenic, benign, VUS)가 무엇인지 확인합니다.

**예측 점수**: CADD, REVEL 점수로 deleteriousness(기능적 유해성)와 병원성 가능성을 가늠합니다.

**출력**: 주석이 달린 VCF 파일이 만들어지며 해석하기 쉽도록 스프레드시트 형태로 변환하는 경우가 많습니다.

### 전체 작업 흐름 요약

**1–3일차**: DNA 추출 및 라이브러리 제작(WES는 exome 포획 포함)

**4–5일차**: NovaSeq 6000에서 시퀀싱을 수행해 WES 기준 약 2,500만–5,000만 쌍(25–50 million read pairs, 총 5,000만–1억 개[50–100 million] read) 생성

**6–7일차**: 생물정보학 품질 관리, 정렬, PCR duplicate 표시, variant calling, 필터링

**8–10일차**: 해석 단계로 rare variant를 추리고 증상과 관련된 유전자에 집중하며 기능적 영향이 클 것으로 예측되는 variant를 우선적으로 검토하고 ClinVar를 조회한 뒤 생어 시퀀싱(Sanger sequencing)으로 검증합니다

**결과**: 과거 방식으로 수개월에서 수년이 걸리던 유전 진단이 약 10일 만에 마무리됩니다.

---

## 임상 의사결정 트리와 검사 선택

WES와 WGS 가운데 어떤 검사를 의뢰할지는 임상 양상, 의심되는 variant 유형, 이전 검사 이력에 따라 임상 의사결정 트리(clinical decision tree)를 참고해 결정합니다(**그림6-12a**).

![의심되는 원인 네 가지와 그에 맞는 WES 또는 WGS, WES에 이어 WGS를 받은 환자 100명](../assets/figures/ch06_fig12_which_test_first.png)

**그림 6-12. 어떤 검사를 먼저 할까?** 남색 상자와 화살표는 엑손과 유전자이고 붉은색은 variant이며 점선 상자는 deletion입니다. (a) 원인이 엑손에 있을 가능성이 크면 WES를 먼저 합니다. 큰 deletion이나 duplication, 조절 요소(초록색)의 variant가 의심되면 WGS를 먼저 합니다. (b) 본문의 범위 안에서 만든 예입니다. WES는 환자의 25–50%에서 원인을 찾으며 여기서는 100명 중 40명입니다. 이어서 WGS가 나머지의 10–30%에서 원인을 찾으며 여기서는 60명 중 12명입니다.

### WES로 시작하는 경우

1. **원인 variant 대부분이 코딩 영역에 있는 알려진 멘델 유전 질환의 특징을 보이는 경우**
2. **많은 유전자를 동시에 선별해야 하는 경우**(예: 난청은 100개 이상[>100]의 유전자가 관여할 수 있습니다)
3. **대규모 연구나 자원이 제한된 환경에서 비용이 중요한 경우**
4. **단백질 loss-of-function**(단백질의 정상 기능이 사라지는 변화) 같은 코딩 영역 variant가 시사되는 표현형인 경우

### WGS로 전환하는 경우

1. **WES에서 원인 variant가 검출되지 않았지만 여전히 유전적 원인이 강하게 의심되는 경우**(WGS는 WES negative 사례의 약 10–30%에서 원인을 찾아냅니다, **그림6-12b**)
2. **Structural variant가 의심되는 경우**(비전형적인 형태학적 특징[dysmorphic features]을 동반한 발달 지연, 다발성 선천 기형 등)
3. **표현형이 복합적이거나 비전형적이어서 조절 영역 variant가 관여했을 가능성이 있는 경우**
4. **가능한 모든 유전적 원인을 배제하기 위해 포괄적 선별이 필요한 경우**
5. **비코딩 영역 지식이 늘어남에 따라 향후 재분석할 수 있는 데이터를 확보하고자 하는 경우**

### 실제 임상 의사결정 사례

**환자**: 지적장애, 자폐(autism), 비전형적인 안면 형태를 보이는 8세 남아

**검사 전략**:
1. **염색체 마이크로어레이**(chromosomal microarray, 저렴하고 신속함) → 정상
2. **WES** → 임상적 의의가 불확실한 variant(variant of uncertain significance, VUS) 몇 개만 발견, 진단적 소견 없음
3. **WGS** → 신경발달 유전자의 첫 5개 엑손을 제거하는 150 kb deletion 발견

이 deletion은 포획할 엑손이 없어 WES에서 놓쳤고 마이크로어레이로 검출하기에는 크기가 너무 작았습니다. 다른 방법들이 실패한 뒤 WGS가 해답을 제시했습니다.

---

## 경제성과 실제 운영 과제

### 비용 변화 추이

2010년부터 2024년 사이에 WES와 WGS의 비용 격차는 급격히 줄어들었습니다(**그림6-13a**, **표6-3**).

**표 6-3. 2010년부터 2024년까지 전장 엑솜 시퀀싱(WES)과 전장 유전체 시퀀싱(WGS)의 비용 수렴 추이.**

| 연도 | WES 비용 | WGS 비용 | 격차 |
|------|----------|----------|------------|
| 2010 | ~USD 5,000 | ~USD 50,000 | 10× |
| 2015 | ~USD 1,000 | ~USD 5,000 | 5× |
| 2020 | ~USD 500 | ~USD 1,000 | 2× |
| 2024 | ~USD 400–500 | ~USD 600–1,000 | 1.5× |

비용이 수렴할수록 WES를 고수할 논거는 약해집니다. 머지않아 WGS 비용이 WES와 같아질 수도 있습니다.

![2010년부터 2024년까지 내려간 WES와 WGS의 가격, 시료 1,000개의 저장 공간과 한 사람의 variant 수를 나타낸 네모](../assets/figures/ch06_fig13_cost_and_data.png)

**그림 6-13. 가격, 데이터, variant.** (a) 가격은 로그 축으로 나타냈습니다. 점선 옆의 수는 WGS가 WES보다 몇 배 비쌌는지를 뜻합니다. 2024년의 짧은 세로선은 가격 범위이고 점은 그 가운데 값입니다. (b) 시료 1,000개의 저장 공간입니다. (c) 한 사람의 variant 수입니다. 옅은 네모는 400만에서 500만 개(4 to 5 million)까지의 범위입니다. (a)의 값은 **표6-3**과 같습니다.

### 저장 공간과 연산 자원

**저장 공간 수요**:
- WES: 시료당 6 GB(시료 1,000개 = 6 TB)
- WGS: 시료당 90 GB(시료 1,000개 = 90 TB)(**그림6-13b**)

대규모 바이오뱅크에서는 이 15배 차이가 크게 작용합니다. UK Biobank는 500,000명의 genome을 시료당 90 GB로 시퀀싱했으며 총 45페타바이트(45 PB)에 달해 막대한 인프라가 필요했습니다.

### 분석의 병목 구간

시퀀싱은 빠르지만 해석은 느립니다.

- **WES**: 1인당 약 20,000개의 variant가 나오며 대부분 기능적 효과가 알려진 코딩 영역이어서 수일 내에 분석합니다
- **WGS**: 1인당 400만–500만 개(4–5 million)의 variant가 나오고(**그림6-13c**) 해석이 불확실한 수백만 개의 non-coding variant가 포함되어 수주가 걸립니다

한 유전학자는 이를 두고 "데이터에 굶주리던 시대에서 데이터에 익사하는 시대로 옮겨 왔다"고 표현했습니다.

---

## 향후 전망과 WES의 역할

흥미로운 주장이 힘을 얻고 있습니다. 바로 **WES가 과도기적 기술일 수 있다**는 관점입니다.

### "먼저 WGS 수행, exome 우선 해석" 전략

WGS를 먼저 수행하되 초기 분석은 엑손 영역만 들여다보면 전체 데이터셋을 보존하면서도 WES에 상응하는 수준의 초기 분석 결과를 얻을 수 있습니다. 이 전략의 이점은 다음과 같습니다.
1. 즉각적인 WES 수준 분석(엑손만 우선 검토)
2. 엑손 영역 분석에서 질환의 원인이 되는 variant를 찾지 못하면 비코딩 영역으로 분석을 곧바로 확장할 수 있는 선택권
3. 미래 대비: non-coding variant에 대한 지식이 축적되면 같은 데이터를 재분석 가능(**그림6-14a**)

![지금은 엑손만 해석하고 나중에 나머지도 해석하는 구간, 숏리드와 롱리드가 덮는 두 variant](../assets/figures/ch06_fig14_reading_again_and_long_reads.png)

**그림 6-14. 같은 데이터를 다시 해석하기와 더 길게 읽기.** 남색 상자는 엑손, 보라색 상자는 프로모터, 붉은색은 variant입니다. (a) 같은 WGS read를 두 번 이용합니다. 노란 바탕은 해석한 부분입니다. 이 가상의 사례에서는 원인이 인핸서(초록색)에 있으며 조절 요소까지 해석해야 찾을 수 있습니다. (b) Phasing은 어떤 variant들이 같은 염색체 copy에 있는지 알아내는 일입니다. 파란색과 노란색은 부모에게서 하나씩 받은 copy입니다. 숏리드는 두 variant 중 하나만 덮으므로 두 경우가 똑같아 보입니다. 롱리드는 두 위치를 모두 덮어 차이를 보여 줍니다.

### 전환을 이끄는 동력

1. **비용 수렴**: WGS 가격이 WES 수준에 근접하고 있습니다
2. **롱리드 시퀀싱 발전**: PacBio와 Oxford Nanopore가 structural variant와 반복 서열을 훨씬 잘 처리합니다
3. **해석 도구의 고도화**: AI와 머신러닝이 non-coding variant 해석을 돕고 있습니다
4. **임상 근거**: WGS의 diagnostic yield가 WES보다 일관되게 5–10% 높습니다

### 여전히 유효한 WES의 강점

그럼에도 WES에는 여전히 분명한 장점이 남아 있습니다.
- 규모가 커질수록 저장 공간과 비용이 크게 작용하는 대규모 집단 연구
- 알려진 코딩 영역 variant에 집중하는 질환 연구
- 비용 한 푼이 중요한 경제적 자원이 제한된 환경
- 높은 read depth가 필요한 경우(같은 비용으로 엑손 영역을 더 높은 depth로 시퀀싱할 수 있습니다)

---

## 롱리드 시퀀싱의 미래

오늘날 대부분의 WGS와 WES는 숏리드 시퀀싱(Illumina)에 의존하며 이는 반복 영역과 structural variant, phasing에서 어려움을 겪습니다.

**롱리드 시퀀싱**(PacBio HiFi, Oxford Nanopore)은 15,000–20,000 bp 또는 >100,000 bp에 이르는 read로 이 구도를 바꾸고 있으며 다음이 가능합니다.
- 단일 read로 유전자 전체를 가로지르기
- Structural variant를 직접 드러내기
- Variant의 phasing을 직접 수행하기(**그림6-14b**)
- 반복 서열 영역을 가로질러 시퀀싱하기

최초의 완전한 인간 genome인 T2T-CHM13 역시 롱리드로 완성되었습니다. 롱리드 WGS의 비용이 더 내려가면 결국 숏리드 접근법을 대체하게 될 가능성이 큽니다.

---

## 핵심 정리

WES와 WGS는 단순히 같은 검사의 축소판과 확대판이 아니라 서로 다른 절충을 바탕으로 설계된 별개의 실험 전략입니다. 전장 엑솜 시퀀싱은 바이오틴 프로브 포획을 통해 단백질 코딩 exome 약 1–2%(30–50 Mb)를 평균 100–150×의 read depth로 읽어(시료당 약 6 GB) 알려진 멘델 질환 variant의 약 85%를 포착하고 더 낮은 비용과 저장 부담으로 희귀 질환 사례의 25–50%를 해결합니다. 전장 유전체 시퀀싱은 표적 농축 없이 3.2 Gb 전체를 평균 30–40×의 read depth로 비교적 균일하게 읽어(시료당 약 90–100 GB) 희귀 질환 전체 diagnostic yield 30–55%에 도달하고 WES negative 사례에서 10–30%를 추가로 규명하며 특히 WES에서 포획 불량과 구별하기 어려운 다중 엑손 deletion, deep intronic splice variant, 조절 영역 mutation을 찾아냅니다.

표적 범위와 무관하게 DNA 시료를 신뢰도 높은 variant calling 결과로 바꾸는 과정은 동일한 전체 분석 workflow를 따릅니다. 플랫폼별 라이브러리 제작, 시퀀싱, read 품질 관리(FastQC), 참조 서열 정렬(BWA 또는 Minimap2), PCR duplicate 표시(Picard), variant calling(GATK, FreeBayes 또는 DeepVariant), 필터링, 주석 단계가 차례로 이어집니다. WES와 WGS 비용이 수렴함에 따라 "먼저 WGS 수행, exome 우선 해석" 전략과 롱리드 WGS가 포괄적 유전체 시퀀싱을 미래의 임상 표준으로 이끌고 있습니다. 그러나 수만 개에서 수백만 개의 variant가 담긴 필터링된 VCF 파일을 얻는 것은 진단의 절반에 불과합니다. 어느 단 하나의 변화가 환자의 표현형과 질환 발생을 실제로 설명하는지 가려내려면 체계적인 variant 주석, 집단 데이터베이스, 계산 기반 예측 도구가 필요하며 이를 7장에서 살펴봅니다.