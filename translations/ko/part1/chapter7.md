# 7장. 유전적 variant 주석과 데이터베이스

전장 엑솜 시퀀싱(whole-exome sequencing, WES)이나 전장 유전체 시퀀싱(whole-genome sequencing, WGS)으로 필터링된 VCF 파일을 생성하는 일(6장)은 측정의 문제를 해결해 주지만 그에 못지않게 어려운 해석의 문제를 남깁니다. 모든 인간의 genome에는 참조 서열(reference sequence)과 다른 서열 차이가 수백만 개 들어 있으며 그 대다수는 해가 없기 때문입니다. 환자의 질환을 일으키는 단 하나의 variant를 찾아내거나 연구 코호트에서 후보 allele의 우선순위를 매기려면 체계적인 **variant 주석**(variant annotation), 전 세계 집단 및 임상 데이터베이스, 정량적으로 보정된 병원성 예측 도구(pathogenicity predictors)가 필수적입니다.

---

## 데이터 폭증 문제

NGS로 한 사람의 genome을 시퀀싱하면 reference genome(기준이 되는 참조 유전체)과 비교해 수백만 개의 차이를 얻게 됩니다. 일반적인 사람 한 명에게는 다음과 같은 변이가 존재합니다.

- 약 400만–500만 개(4–5 million)의 **single-nucleotide variant**(SNV)
- 약 400,000–500,000개의 작은 **insertion과 deletion**(indel)
- 수천 개의 더 큰 **structural variant**

여기서 마주하는 압도적인 질문은 **어느 variant가 실제로 중요한지**입니다.

수많은 variant 가운데 건초더미 속 바늘처럼 숨어 있는 생물학적 또는 임상적으로 중요한 variant를 찾아내려면 각 variant에 의미를 부여하는 주석과, 발견한 결과를 기존 지식과 대조하는 **데이터베이스**가 필요합니다.

---

## Variant 주석의 개념

**Variant 주석**(variant annotation)은 각 variant에 생물학적 맥락과 임상적 맥락을 덧붙이는 과정입니다. 발견된 모든 서열 차이에 대해 주석은 네 가지 핵심 질문에 답하도록 돕습니다(**그림7-1**).

1. **위치(LOCATION)**: 유전자 내부일까요? 엑손(exon)일까요? 조절 영역(regulatory region)일까요?(**그림7-1a**)
2. **기능(FUNCTION)**: 단백질이 바뀔까요? 스플라이싱(splicing)에 영향을 미칠까요?(**그림7-1b**)
3. **집단(POPULATION)**: 흔할까요, 희귀할까요?(**그림7-1c**)
4. **임상(CLINICAL)**: 알려진 질환 연관성이 있을까요?(**그림7-1d**)

![CFTR 유전자의 variant 하나와 그 위치인 엑손 12, 새로 생긴 종결 코돈, 유전자 copy 10,000개에서 차지하는 수, 임상 분류](../assets/figures/ch07_fig01_four_questions.png)

**그림 7-1. Variant 하나에 던지는 네 가지 질문.** 이 variant는 *CFTR* p.Gly542\*입니다. (a) *CFTR*를 축척에 맞게 그렸으며 세로 막대는 엑손입니다. Variant는 엑손 12에 있습니다. (b) 염기 하나가 G에서 T로 바뀌면서 글리신 코돈이 종결 코돈이 됩니다. 단백질은 아미노산 1,480개 가운데 541개까지만 만들어집니다. (c) 작은 네모 하나는 gnomAD의 유전자 copy 하나입니다. 약 10,000개 가운데 4개(붉은색)가 이 variant를 지닙니다. (d) ClinVar는 이 variant를 다섯 단계 가운데 첫째인 Pathogenic으로 분류합니다.

<iframe src="../assets/animations/variant-annotation.html" title="CFTR 유전자의 네 variant에 위치, 기능, 집단 빈도, 임상 분류를 부여하는 과정" loading="lazy" style="display:block;width:100%;height:595px;margin:1.5em 0 1em;border:0">

![CFTR 유전자의 네 variant에 위치, 기능, 집단 빈도, 임상 분류를 부여하는 과정](../assets/animations/variant-annotation.png)

</iframe>

이 애니메이션은 *CFTR* 유전자의 실제 variant 네 개에 이 네 가지 질문을 적용합니다. Variant 파일에서는 네 개 모두 위치와 염기 한 글자의 변화로 똑같아 보입니다. 유전자 위에 올려놓으면 하나는 인트론(intron)에, 세 개는 엑손에 위치합니다. 엑손에 있는 세 개 가운데 하나는 아미노산을 바꾸고(missense), 하나는 아미노산을 그대로 두며(synonymous), 하나는 아미노산을 지정하는 코돈(codon)을 종결 코돈으로 바꿉니다(stop-gain). 이어 집단 데이터를 확인하면 세 개는 흔한 반면 stop-gain variant인 `p.Gly542*`는 gnomAD에서 유전자 카피(해당 위치의 allele copy) 10,000개당 약 4개에서만 관찰됩니다. ClinVar는 이 variant를 낭포성 섬유증(cystic fibrosis)에 대한 Pathogenic(병원성) variant로 등재하고 있습니다. Missense variant는 단백질을 바꾸고도 여전히 benign(질환을 유발하지 않음)일 수 있으므로 어느 한 가지 질문만으로는 판단이 충분하지 않다는 점에 주목하십시오.

---

## 주석 도구

세 가지 대표 소프트웨어 도구가 variant 주석을 자동화하며 각기 상호 보완적인 강점을 지닙니다(**표7-1**).

**표 7-1. 주요 variant 주석 소프트웨어 도구와 핵심 강점.**

| 도구 | 핵심 강점 | 최적 활용 | 출력 예시 |
|------|-----------------|---------------|----------------|
| **VEP**(Ensembl) | 포괄적인 유전체상 위치 매핑, 조절 영역 포함 | Non-coding 영역을 포함한 전장 유전체 분석 | "*CFTR* 엑손 12, stop-gain, `p.Gly542*`" |
| **ANNOVAR** | 다중 데이터베이스 통합, 유연한 필터링 | 대규모 데이터셋에서 variant 우선순위 선정 | gnomAD 빈도, 진화적 보존성 점수(conservation score), 질환 연관성 추가 |
| **SnpEff** | 자동 기능적 영향도 분류 | 질환 유발 variant의 신속 선별 | HIGH(stop-gain), MODERATE(missense), LOW(synonymous) |

실제 분석에서는 여러 주석 도구의 결과를 상호 확인하기 위해 두 가지 이상의 도구를 함께 사용하는 경우가 많습니다. 예를 들어 *CFTR*의 stop-gain variant를 분석할 때 각 도구는 다음과 같이 기여합니다.
- VEP는 정확한 위치와 단백질 변화를 식별합니다
- ANNOVAR는 집단 빈도 데이터를 덧붙입니다
- SnpEff는 우선 검토 대상으로 HIGH 영향도 표시를 붙입니다

---

## Variant 데이터베이스의 3단계 체계

Variant 데이터베이스는 알려진 variant → 집단 빈도 → 임상적 의의(clinical significance)로 이어지는 계층적 정보 구조를 이룹니다(**그림7-2**).

![알려진 variant 자리를 표시한 염기 서열, gnomAD에 포함된 사람을 나타낸 네모, 분류가 바뀐 variant 하나와 ClinVar의 다섯 단계](../assets/figures/ch07_fig02_three_databases.png)

**그림 7-2. 세 데이터베이스가 더해 주는 정보.** (a) 붉은 핀은 알려진 variant 자리입니다. 염기 32억 개(3.2 billion)인 genome에 11억 개(1.1 billion)가 있으므로 약 세 염기마다 하나꼴입니다. 서열은 가상의 예입니다. (b) 파란 네모는 exome을 시퀀싱한 사람이고 노란 네모는 genome을 시퀀싱한 사람입니다. (c) ClinVar의 다섯 단계입니다. 한 검사실이 *SCN1A* p.Ala104Asp를 2018년에는 임상적 의의 불확실로, 새 근거가 나온 뒤인 2021년에는 Pathogenic으로 분류했습니다.

### 1단계: dbSNP(variant 카탈로그)

**개요**: **dbSNP**는 미국 국립생물공학정보센터(NCBI)가 1998년부터 운영해 온 인간 유전적 변이의 포괄적 카탈로그입니다.

**핵심 특징**:
- 11억 개(1.1 billion) 이상의 variant 위치 수록(**그림7-2a**)
- 각 variant에 고유한 rs 번호 부여(예: rs429358)
- 답하는 질문: "이 variant가 기존에 보고된 적이 있을까요?"

**활용법**: 해당 variant에 rs 번호가 있는지 확인합니다. 집단 빈도가 높다면(>5%) 희귀 유전 질환의 맥락에서는 일반적으로 benign(질환을 유발하지 않음)일 가능성이 큽니다.

### 2단계: gnomAD(집단 참조 데이터베이스)

**개요**: **Genome Aggregation Database**(gnomAD)는 버전 4 기준 전 세계 다양한 유전적 계통(genetic ancestry)의 약 807,000명(전장 유전체 시퀀싱 자료와 함께 여러 샘플을 통합해 variant와 genotype을 결정하는 joint variant calling을 수행한 혈연관계 없는 730,947명의 exome 포함)에서 얻은 고품질 시퀀싱 데이터를 통합합니다(**그림7-2b**).

**핵심 특징**:
- 집단별 **allele 빈도**(allele frequency) 제공
- 답하는 질문: "이 variant가 얼마나 흔할까요?"
- 핵심 논리: 흔한 variant(>1%)는 일반적으로 희귀하고 중증인 우성 질환(dominant disease)의 원인이 되기 어렵습니다(**그림7-3a**). 보인자(carrier)가 건강하게 지내는 열성 질환(recessive disease)은 예외여서 낭포성 섬유증의 가장 흔한 원인인 *CFTR* F508del은 유럽계 genetic ancestry 집단에서 약 1.5%의 빈도를 보입니다(**그림7-3a,b**)

**예시**: 발달 장애 환자에서 발견된 새로운 variant를 해석해 봅시다.
- gnomAD에서 1% 빈도로 관찰됨 → 우성 질환이라면 너무 흔하므로 원인이 아닐 가능성이 큽니다
- 807,000명 전체에서 관찰되지 않음 → 해당 위치의 coverage가 충분하다면 의심스러운 후보이므로 추가 조사가 필요합니다

![로그 축에 나타낸 variant 다섯 개의 빈도, 열성 질환의 보인자와 환자를 나타낸 사람과 네모](../assets/figures/ch07_fig03_too_common.png)

**그림 7-3. 희귀 질환의 원인이라기에는 너무 흔할까?** (a) 붉은 점은 병원성 variant이고 초록 점은 benign variant입니다. 1%가 넘는 초록 영역의 variant는 희귀하고 중증인 우성 질환의 원인이라기에는 너무 흔합니다. *CFTR* p.Ile556Val은 유럽계 집단에서는 희귀하지만 동아시아계 집단에서는 흔합니다. p.Phe508del(F508del)은 유럽계 집단에서 1%를 넘지만 낭포성 섬유증은 열성 질환이어서 copy 하나만 지닌 사람은 건강합니다. *SCN1A* p.Ala104Asp는 관찰되지 않고 *CFTR* p.Val470Met은 흔한 variant입니다. (b) 빈도가 1.5%인 variant로 계산한 값입니다. 100명 중 약 3명은 copy 하나(노란색)를 지니며 건강합니다. 오른쪽 네모 하나는 한 사람이며 약 4,400명 중 1명(붉은색)은 copy 두 개를 지니며 질환이 나타납니다.

**다양성이 중요한 이유**: 한 집단에서 흔한 variant가 다른 집단에서는 희귀할 수 있습니다. 집단별 데이터가 있어야 오분류를 막을 수 있습니다.

<iframe src="../assets/animations/matched-population.html" title="유럽 데이터에서는 희귀해 보이지만 동아시아 데이터에서는 흔한 CFTR Ile556Val variant" loading="lazy" style="display:block;width:100%;height:573px;margin:1.5em 0 1em;border:0">

![유럽 데이터에서는 희귀해 보이지만 동아시아 데이터에서는 흔한 CFTR Ile556Val variant](../assets/animations/matched-population.png)

</iframe>

이 애니메이션은 실제 variant 하나(*CFTR* p.Ile556Val)를 두 참조 집단에서 추적합니다. gnomAD의 유럽계 genetic ancestry 집단에서는 약 117만 개(1.17 million)의 유전자 카피 가운데 12개(0.001%)에서만 나타나므로 유럽계 데이터만 비교하면 의심스러울 만큼 희귀해 보입니다. 그러나 동아시아계 집단에서는 44,708개 카피 중 1,877개(4.2%), 즉 200명당 약 16명꼴로 관찰됩니다. 이토록 흔한 variant는 일반적으로 희귀 중증 질환을 설명하기 어려우며 ClinVar도 이를 Benign/Likely benign(질환을 유발하지 않음/그럴 가능성이 높음)으로 분류합니다.

### 3단계: ClinVar(임상 해석 데이터베이스)

**개요**: **ClinVar**는 인간 variant를 근거 기반 분류와 함께 질환에 연결해 둔 공개 임상 variant 데이터베이스입니다.

**분류 체계**:

Variant는 5단계 척도로 분류됩니다. **Pathogenic**(병원성, 질환 유발) ← **Likely Pathogenic**(병원성 가능성 높음) ← **Variant of Uncertain Significance**(VUS, 임상적 의의가 불확실한 variant) ← **Likely Benign**(benign 가능성 높음) ← **Benign**(질환을 유발하지 않음) 순입니다(**그림7-2c**).

**임상 해석 절차**:
1. 유전 질환이 의심되는 환자 → 관련 유전자 시퀀싱
2. Variant 발견 → ClinVar 분류 확인
3. "Pathogenic"이고 임상 양상과 일치 → 진단을 뒷받침하는 핵심 근거로 활용
4. "VUS"인 경우 → 추가 근거 확보 필요

**VUS의 과제**: 많은 variant가 분류를 확정할 만한 근거가 아직 부족합니다. 데이터가 쌓이면서 VUS가 재분류되므로 환자들은 대개 해마다 결과를 다시 확인합니다.

<iframe src="../assets/animations/vus-reclassified.html" title="2018년 임상적 의의 불확실에서 2021년 병원성으로 재분류된 SCN1A Ala104Asp" loading="lazy" style="display:block;width:100%;height:552px;margin:1.5em 0 1em;border:0">

![2018년 임상적 의의 불확실에서 2021년 병원성으로 재분류된 SCN1A Ala104Asp](../assets/animations/vus-reclassified.png)

</iframe>

이 애니메이션은 ClinVar의 실제 사례인 *SCN1A* p.Ala104Asp를 보여 줍니다. 2018년 한 검사실은 이 variant를 VUS로 분류했습니다. 당시 집단 데이터에서 이 variant를 보유한 사람이 관찰되지 않았고 예측 도구들의 결과가 엇갈렸으며 이 variant를 지닌 환자 보고도 없었기 때문입니다. 2020년 아르헨티나의 한 병원이 드라베 증후군(Dravet syndrome) 아동에서 이 variant를 보고했습니다([Juanes et al. 2020, Epilepsy & Behavior](https://doi.org/10.1016/j.yebeh.2020.107322)). 부모 어느 쪽도 지니지 않은 *de novo* variant였습니다. 검사실은 2021년에 근거를 다시 검토하고 분류를 Pathogenic(병원성)으로 변경했습니다. Variant 자체는 변하지 않았고 그에 관한 근거만 달라진 것입니다.

---

## Variant 병원성 예측

아직 ClinVar에 없는 variant의 경우, 계산 기반 도구가 진화적 보존성(evolutionary conservation), 서열 맥락(sequence context), 단백질 구조, 인간 집단 데이터를 바탕으로 예상되는 기능적 영향을 예측합니다(**그림7-4**, **표7-2**).

![다섯 종에서 본 같은 단백질 부분, 안쪽과 표면에 variant가 있는 접힌 단백질, CADD 순위로 늘어놓은 네모 1,000개](../assets/figures/ch07_fig04_predictors.png)

**그림 7-4. 예측 도구가 살피는 단서.** (a) 가상의 단백질 일부입니다. 노란색은 인간과 다른 아미노산입니다. 한 번도 바뀌지 않은 자리(붉은 테두리)는 중요할 가능성이 크고 자주 바뀐 자리(초록 테두리)는 다른 아미노산도 허용합니다. (b) 동그라미 하나는 접힌 단백질의 아미노산 하나이며 빽빽한 안쪽은 진한 색입니다. 안쪽의 변화는 접힘을 방해하는 경우가 많고 표면의 변화는 별다른 영향이 없는 경우가 많습니다. (c) CADD는 variant의 순위를 매깁니다. 점수가 20을 넘으면 1,000개 중 가장 해로운 10개에, 30을 넘으면 맨 위 하나에 듭니다.

**표 7-2. Coding 및 non-coding variant를 위한 계산 기반 병원성 예측 도구.**

| 도구 | 점수 체계 | 해석 임계값(interpretation threshold) | 최적 활용 |
|------|----------------|-------------------------|----------|
| **CADD** | Phred 유사 척도 | >20 = 예측 점수 기준 상위 1% deleterious, >30 = 상위 0.1% | 전반적인 variant 영향 평가 |
| **REVEL** | 0–1 척도 | >0.5 = 병원성 가능성이 높음(보조 예측 기준) | 멘델 질환(Mendelian disease)의 missense variant |
| **AlphaMissense** | AI 기반 분류 | Benign/Ambiguous/Pathogenic | 7,100만 개(71M) variant에 대한 구조 기반 예측 |
| **popEVE** | 전체 단백질체(proteome-wide)에 걸쳐 보정된 영향도 점수 | 모든 인간 유전자 간 직접 비교 가능 | Proteome 전체에 걸친 영향이 큰 missense variant 우선순위 선정(가계에서 최초로 질환 진단을 받은 대상자인 proband 단독 WES 포함) |

**중요한 한계**: 이러한 점수는 증명이 아니라 *예측*일 뿐입니다. 이러한 예측을 확인하려면 기능적 검증 연구나 임상 근거가 필요하며 여러 유형의 근거를 종합적으로 평가해야 합니다(**그림7-5**).

![근거 네 개 때문에 병원성 쪽으로 기운 저울과 근거 두 개 때문에 benign 쪽으로 기운 저울](../assets/figures/ch07_fig05_evidence.png)

**그림 7-5. 근거의 무게 달기.** 붉은 블록은 병원성을, 초록 블록은 benign을 지지하는 근거입니다. 저울이 왼쪽으로 기울면 benign, 오른쪽으로 기울면 병원성입니다. 두꺼운 블록일수록 강한 근거를 뜻하지만 두께는 모식적으로 나타낸 것입니다. (a) *SCN1A*의 *de novo* variant(아이에게 새로 생긴 variant)이며 gnomAD에 없고 증상과도 맞습니다. 예측 도구(CADD, REVEL, AlphaMissense)는 무게를 조금만 보탭니다. (b) *CFTR* p.Ile556Val은 아미노산을 바꿉니다. 그러나 동아시아계 집단에서 빈도가 높다는 근거가 훨씬 무겁습니다.

---

## 집단 데이터 기반 constraint와 variant 보정의 최신 발전(2025–2026년)

2025년과 2026년 사이에 이루어진 세 가지 주요 진전은 집단 규모 참조 카탈로그와 임상 variant 해석 사이의 연결을 한층 단단히 조였습니다. gnomAD v4에서의 정밀한 exome constraint 모델링, `popEVE`를 이용한 proteome 전체에서 비교 가능한 missense 보정(calibration), 그리고 ClinGen 기준에 따른 계산 기반 예측 도구의 공식 임상 보정이 그것입니다.

### gnomAD v4의 gene constraint 분석 확장: LOFTEE-2와 LOEUF-MIS

**gnomAD v4**에서 GRCh38을 기준으로 **서로 혈연관계가 없는 730,947명의 exome** 데이터에 대해 joint variant calling을 수행한 결과 다섯 genetic ancestry 집단에 걸쳐 allele 빈도가 0.01%를 넘는 인간 coding variant의 거의 완전한 카탈로그가 구축되었습니다([Guez et al. 2026, medRxiv](https://doi.org/10.64898/2026.03.23.26349081)). 이 코호트는 더욱 정밀한 allele 빈도 기반 필터링을 가능하게 했을 뿐 아니라 11장에서 깊이 다루는 **LOEUF**(loss-of-function observed/expected upper bound fraction, 관찰된 pLoF variant 수와 기대되는 pLoF variant 수의 비율에 대한 신뢰구간 상한)로 정량화되는 유전자 수준에서 자연선택에 의한 constraint(selective constraint)를 측정하는 statistical power(유전자 수준의 제약을 통계적으로 탐지하는 능력)가 표본 규모에 따라 계속 증가하며 표본 규모를 1,000만 명(10 million)까지 확장하는 경우에도 이러한 추세가 이어질 것으로 추정되었습니다. 이러한 유전자 수준 constraint 추정치를 더욱 정교하게 산출하기 위해 gnomAD v4 배포판은 **LOFTEE-2**(`p_neutral` 보정을 적용해 기술적 및 분석적 요인으로 잘못 부여된 **predicted loss-of-function**[pLoF] 주석을 제거), **LOEUF-MIS**(pLoF variant와 기능에 미치는 부정적 영향이 가장 클 것으로 예측된 상위 1%의 missense variant를 결합해 길이가 짧은 유전자뿐 아니라 gain-of-function 또는 dominant-negative[변형된 유전자 산물이 정상 allele 산물의 기능까지 방해하는 기전] 기전으로 질환을 유발하는 유전자의 constraint까지 정밀하게 평가), 그리고 베이지안 유전자 발굴 점수(Bayesian gene-discovery scores)인 **OMELET**과 **DisPo**를 도입했습니다.

### popEVE를 이용한 proteome 전체의 missense 점수 산정

이전 missense 예측 도구의 오랜 한계는 서로 *다른* 유전자 사이에서 산출된 점수를 신뢰성 있게 비교하기 어렵다는 점이었습니다. 한 단백질에서 얻은 높은 점수가 다른 단백질에서 얻은 같은 점수와 동일한 임상적 중증도를 뜻하지는 않았기 때문입니다(**그림7-6a**). **popEVE**는 딥러닝 기반 진화적 적합도(evolutionary fitness) 모델인 EVE와 ESM-1v를 가우스 과정(Gaussian process)을 통해 인간 집단의 유전적 변이 데이터와 결합함으로써 missense variant의 영향도를 proteome 전체에 공통으로 적용할 수 있는 단일 척도 위에 올려놓아 이 간극을 해소했습니다(**그림7-6b**)([Orenbuch et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02400-1)). 여러 임상 코호트에서 `popEVE`는 소아기 발병 질환과 성인기 발병 질환의 중증도를 뚜렷이 구분하고(p < 0.001), **123개의 신규 발달 장애 후보 유전자**를 제시하며 부모를 시퀀싱하지 않은 proband 단독 전장 엑솜 시퀀싱만으로 영향이 큰 variant를 보유한 환자 **513명 중 98**%에서 원인 *de novo* missense variant를 1순위로 선정했습니다(**그림7-6c**).

![세 유전자의 variant를 각자의 척도와 공통 척도에 놓은 모습, 환자 513명을 나타낸 점, 근거로 쓰는 임계값을 표시한 두 곡선](../assets/figures/ch07_fig06_one_scale.png)

**그림 7-6. 서로 비교할 수 있는 점수.** (a) 동그라미 하나는 가상의 유전자에 생긴 missense variant 하나입니다. 점선 테두리 안의 세 variant는 점수가 같지만 중증도는 서로 다릅니다. (b) popEVE의 척도에서는 중증도가 비슷한 variant가 어느 유전자에서나 비슷한 점수를 얻습니다. (c) 동그라미 하나는 환자 513명 중 한 명입니다. 이 가운데 98%(파란색)에서 popEVE가 원인 *de novo* variant를 1순위로 꼽았습니다. (d) Benign variant(초록색)와 병원성 variant(붉은색)의 점수이며 모의로 만들었습니다. 낮은 점수는 benign의 근거(BP4), 높은 점수는 병원성의 근거(PP3)로 인정하고 그 사이의 점수는 어느 쪽 근거로도 쓰지 않습니다.

### ClinGen 지침에 따른 정량적 임상 보정

임상 진단 검사실에서 계산 기반 예측이 병원성을 지지하는 근거(**PP3**)나 benign을 지지하는 근거(**BP4**) 같은 공식 근거 점수로 인정받으려면 점수 임계값이 실제 임상 결과 데이터를 근거로 보정되어 있어야 합니다(**그림7-6d**). 2026년의 한 벤치마크 연구는 ClinVar, ClinGen, 임상 전장 엑솜 시퀀싱 코호트를 대상으로 ClinGen PP3/BP4 기준에 맞추어 **AlphaMissense**, **PrimateAI-3D**, **REVEL**을 보정했습니다([Zhuo et al. 2026, Genetics in Medicine](https://doi.org/10.1016/j.gim.2026.102606)). 이 보정 결과는 단일 만능 승자를 가리기보다 유전 양식(inheritance mode, 상염색체 우성[autosomal dominant] 대 상염색체 열성[autosomal recessive])과 **pLI**(probability of loss-of-function intolerance, loss-of-function variant에 대한 유전자의 불내성 확률)로 측정한 gene constraint에 따라 각 도구가 상호 보완적인 강점을 보임을 밝혔습니다. 현장 유전학자에게 주는 교훈은 분명합니다. 최신 AI 예측 도구는 임상 기준에 정량적으로 보정되어 genetic ancestry가 일치하는(ancestry-matched) 집단의 allele 빈도 및 환자 표현형과 함께 통합될 때 가장 큰 힘을 발휘합니다.

---

## 유전체 주석의 참조 틀

Variant에 주석을 달기 전에 유전자, 엑손, 조절 영역이 어디에 자리 잡았는지 보여 주는 genome 지도가 먼저 필요합니다.

### GENCODE 대 RefSeq

연구자와 임상 검사실은 **GENCODE**와 **RefSeq**라는 두 핵심 참조 유전자 카탈로그에 의존하며 두 카탈로그의 범위와 큐레이션(curation) 원칙은 상호 보완적인 수요를 충족합니다(**그림7-7a**, **표7-3**).

**표 7-3. GENCODE와 RefSeq 인간 genome 주석 집합 비교.**

| 항목 | GENCODE | RefSeq |
|---------|---------|--------|
| **Coverage** | 포괄적: 약 63,000개 유전자(단백질 코딩 유전자 + non-coding RNA 유전자) | 보수적: 약 20,000개 단백질 코딩 유전자 |
| **큐레이션** | 수동 + 자동 | 주로 수동 |
| **식별자** | ENSG/ENST | NM_/NP_ |
| **최적 활용** | 연구, non-coding RNA 연구 | 임상 진단 |
| **갱신 주기** | 잦음 | 상대적으로 적고 안정적 |

**임상 예시**: 특정 공통 선조에서 유래해 후손 집단에 전달된 *BRCA1* founder variant는 임상 현장의 표준인 RefSeq 좌표를 사용해 "NM_007294.3:c.5266dup"으로 보고됩니다(**그림7-7b**).

![GENCODE와 RefSeq의 유전자를 나타낸 네모, 전사체와 그 안의 위치를 가리키는 variant 이름](../assets/figures/ch07_fig07_gene_catalogs.png)

**그림 7-7. 유전자 카탈로그와 variant 이름.** (a) 네모 하나는 유전자 1,000개입니다. 남색은 단백질 코딩 유전자이고 보라색은 그 밖의 유전자입니다. (b) 이름의 첫 부분은 전사체와 그 버전입니다. 막대는 이 전사체의 코딩 서열입니다. 글자 c.는 코딩 서열의 염기를 센다는 뜻이고 5266은 위치, dup은 duplication을 뜻합니다. Variant(붉은색)는 코딩 서열의 끝 가까이에 있습니다.

---

## 바이오뱅크: genotype과 표현형의 연결

**바이오뱅크**(biobank)는 상세한 건강 정보와 연결된 대규모 DNA 시료 집합입니다. 바이오뱅크는 "이 variant를 지닌 사람들이 특정 질환 발병률이 더 높을까요?"라는 질문에 답합니다(**그림7-8a**).

### 주요 바이오뱅크 비교

대규모 집단 바이오뱅크는 다양한 genetic ancestry 전반에서 유전체 시퀀싱과 장기간 추적된 건강 기록(longitudinal health records)을 결합합니다(**그림7-8b**, **표7-4**).

![Variant를 지닌 사람과 지니지 않은 사람 가운데 환자의 수, 다섯 바이오뱅크의 인원을 나타낸 네모](../assets/figures/ch07_fig08_biobanks.png)

**그림 7-8. 바이오뱅크.** (a) 가상의 예이며 진한 색은 환자입니다. Variant를 지닌 사람(40명 중 12명, 30%)은 지니지 않은 사람(80명 중 6명, 7.5%)보다 이 질환이 더 흔합니다. (b) 참여한 사람의 수입니다. 값은 **표7-4**와 같습니다.

**표 7-4. 유전적 변이와 임상 표현형을 연결하는 주요 글로벌 집단 바이오뱅크.**

| 바이오뱅크 | 규모 | 대상 집단 | 핵심 강점 | 대표 성과 |
|---------|-------|------------|--------------|----------------------|
| **UK Biobank** | 500,000 | 영국 성인 | NHS 건강 기록 + 영상 자료 | 유전자-환경 상호작용(gene-environment interaction, 커피 섭취, 수면 습관, 심장 질환) |
| **All of Us** | 245,000+ | 미국 다양성 중심 | 건강 격차 해소 | 집단 특이적 약물 대사 variant |
| **KOVA** | 5,305 | 한국인 | 동아시아 variant 참조 | 유럽 데이터베이스 대비 22.8% 향상된 필터링 |
| **FinnGen** | 500,000+ | 핀란드인 | 창시자 효과(founder effect)를 활용한 rare variant 연구 | 희귀 심장 및 대사 질환 variant |
| **ToMMo** | 150,000 | 일본인(3세대) | 유전자-환경 상호작용의 장기 추적 | 재난 후 스트레스 및 외상 유전학 |

**임상적 의의**: 집단 특이 데이터베이스는 오분류를 예방합니다. 적절한 참조 데이터가 없다면 동아시아계 집단에서는 흔하지만 유럽계 데이터베이스에는 없는 variant가 잘못해서 병원성으로 판정될 수 있습니다.

---

## 임상 사례: 모든 자원의 통합 활용

**환자**: 발달 지연, 발작, 뇌 MRI 이상을 보이는 4세 아동(**그림7-9a**).

![25,000개에서 하나로 줄어드는 variant 네모, 아이에게 새로 생긴 variant가 있는 가족, 점수 축 두 개](../assets/figures/ch07_fig09_diagnosis.png)

**그림 7-9. 진단에 이르는 길.** (a) 네모 하나는 각 단계 뒤에 남은 variant 하나입니다. (b) 부모에게는 variant(붉은 띠)가 없으므로 아이에게 새로 생긴 것입니다. 파란 염색체 copy는 어머니 쪽, 노란 copy는 아버지 쪽에서 왔습니다. Variant가 있는 copy는 예로 고른 것입니다. (c) 두 점수 모두 붉은 영역에 있습니다. 붉은 영역은 CADD 30 초과(상위 0.1%)와 REVEL 0.5 초과입니다.

**진단 작업 흐름**:

1. **25,000개 variant 검출**(전장 엑솜 시퀀싱)
2. **주석**(VEP + ANNOVAR) → 단백질 기능에 영향을 미치는 rare variant 약 200개
3. **필터링**(ClinVar + gnomAD <0.5%) → 후보 variant 40개
4. **우선순위 선정**(유사 증상을 일으키는 유전자) → 관련 유전자 내 variant 3개
5. **예측**(CADD, REVEL, AlphaMissense) → *SCN1A* variant 규명:
   - CADD: 32(상위 0.1%)(**그림7-9c**)
   - REVEL: 0.89(높은 병원성 예측 점수)
   - gnomAD: 미관찰
   - *De novo*(유전되지 않고 새로 발생한 variant)(**그림7-9b**)
6. **진단**: 드라베 증후군(Dravet syndrome)

**결과**:
- 길었던 진단 여정 종료
- 치료 최적화(맞춤형 항발작제[anti-seizure medication] 선택)
- 이후 출생할 자녀에게 동일한 유전 질환이 발생할 위험(recurrence risk)이 낮음
- 가족을 지원 자원과 연계

---

## 통합 해석의 의의

원시 시퀀싱 데이터 파일을 생물학적 이해나 임상 진단으로 바꾸려면 이 장에서 다룬 모든 층위를 통합해야 합니다. VEP, ANNOVAR, SnpEff 같은 주석 도구가 유전체 위치, 단백질에 미치는 영향, 집단 빈도, 임상적 관련성이라는 네 가지 핵심 질문에 답하는 사이, variant 카탈로그인 dbSNP, 집단 참조인 gnomAD, 큐레이션된 임상 variant 정보 저장소인 ClinVar로 이루어진 3단계 데이터베이스 체계는 흔한 benign polymorphism(다형성)과 희귀 질환 유발 allele을 구별하는 데 핵심 역할을 합니다. 보정된 계산 기반 예측 도구(CADD, REVEL, AlphaMissense, PrimateAI-3D, `popEVE`)는 이러한 우선순위 선정을 처음 보는 missense 및 non-coding variant까지 확장해 주지만 흔한 지역 특이 allele을 병원성 mutation으로 오인하지 않으려면 반드시 임상 표현형, 가족 내 segregation, genetic ancestry가 일치하는 바이오뱅크 데이터와 함께 무게를 달아야 합니다.

전 세계 바이오뱅크와 임상 현장에서 집단 시퀀싱 규모가 커질수록 새로 시퀀싱되는 genome 하나하나가 constraint 추정치를 정교하게 다듬고 임상적 의의가 불확실했던 variant의 재분류를 가능하게 하며 기존 유전체 데이터에서 충분히 대표되지 못한 genetic ancestry 집단의 variant 해석 및 임상적 격차를 줄여 줍니다. 이로써 단일 reference genome 중심의 참조 체계가 pangenome 기반 체계로 발전한 과정, 시퀀싱 플랫폼이 수십억 염기를 읽는 원리, WES와 WGS 파이프라인이 VCF 파일을 생성하는 흐름, 데이터베이스가 variant에 주석을 다는 방식을 모두 짚어 본 1부를 마칩니다. 이제 2부에서는 개별 유전적 variant가 어떻게 분류되고 세대를 거쳐 전달되며 멘델 유전 방식의 인간 질환으로 나타나는지 살펴봅니다.