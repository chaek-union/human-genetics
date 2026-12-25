# 7장. 유전적 variant 주석과 데이터베이스

전장 엑솜 시퀀싱이나 전장 유전체 시퀀싱으로 필터링된 VCF 파일을 생성하는 일(6장)은 측정의 문제를 해결해 주지만 그에 못지않게 어려운 해석의 문제를 남깁니다. 모든 인간의 genome에는 참조 서열과 다른 서열 차이가 수백만 개 들어 있으며 그 대다수는 해가 없기 때문입니다. 환자의 질환을 일으키는 단 하나의 variant를 찾아내거나 연구 코호트에서 후보 allele의 우선순위를 매기려면 체계적인 **variant 주석(variant annotation)**, 전 세계 집단 및 임상 데이터베이스, 정량적으로 보정된 병원성 예측 도구가 필수적입니다.

---

## 데이터 폭증 문제

NGS로 한 사람의 genome을 시퀀싱하면 참조 유전체(reference genome)와 비교해 수백만 개의 차이를 얻게 됩니다. 일반적인 사람 한 명에게는 다음과 같은 변이가 존재합니다.

- 약 400만–500만 개(4–5 million)의 **single-nucleotide variant(SNV)**
- 약 400,000–500,000개의 작은 **insertion과 deletion(indel)**
- 수천 개의 더 큰 **structural variant**

여기서 마주하는 압도적인 질문은 **어느 variant가 실제로 중요한지**입니다.

건초더미 속 바늘 같은 원인 variant를 찾아내려면 각 variant에 의미를 부여하는 주석과, 발견한 결과를 기존 지식과 대조하는 **데이터베이스**가 필요합니다.

---

## Variant 주석의 개념

**Variant 주석(variant annotation)**은 각 variant에 생물학적 맥락과 임상적 맥락을 덧붙이는 과정입니다. 발견된 모든 서열 차이에 대해 주석은 네 가지 핵심 질문에 답하도록 돕습니다(**그림7-1**).

1. **위치(LOCATION)**: 유전자 내부일까요? 엑손일까요? 조절 영역일까요?
2. **기능(FUNCTION)**: 단백질이 바뀔까요? 스플라이싱에 영향을 미칠까요?
3. **집단(POPULATION)**: 흔할까요, 희귀할까요?
4. **임상(CLINICAL)**: 알려진 질환 연관성이 있을까요?

![유전체 위치부터 임상 분류까지 variant 주석의 네 가지 핵심 질문](../assets/figures/ch07_fig01_annotation_four_questions.png)

**그림 7-1. Variant 주석의 네 가지 핵심 질문.** (a) 유전체 위치(예: *CFTR* 엑손 11). (b) 기능적 결과(예: 조기 종결 variant `p.Gly542*`). (c) 집단 빈도(흔함 대 희귀함). (d) 5단계 분류 스펙트럼 전반의 임상적 관련성입니다.

<iframe src="../assets/animations/variant-annotation.html" title="CFTR 유전자의 네 variant에 위치, 기능, 집단 빈도, 임상 분류를 부여하는 과정" loading="lazy" style="display:block;width:100%;height:595px;margin:1.5em 0 1em;border:0">

![CFTR 유전자의 네 variant에 위치, 기능, 집단 빈도, 임상 분류를 부여하는 과정](../assets/animations/variant-annotation.png)

</iframe>

이 애니메이션은 *CFTR* 유전자의 실제 variant 네 개에 이 네 가지 질문을 적용합니다. Variant 파일에서는 네 개 모두 위치와 염기 한 글자의 변화로 똑같아 보입니다. 유전자 위에 올려놓으면 하나는 인트론에, 세 개는 엑손에 위치합니다. 엑손에 있는 세 개 가운데 하나는 아미노산을 바꾸고(missense), 하나는 아미노산을 그대로 두며(synonymous), 하나는 코돈을 종결 신호로 바꿉니다(stop-gain). 이어 집단 데이터를 확인하면 세 개는 흔한 반면 조기 종결 variant인 `p.Gly542*`는 gnomAD에서 유전자 사본 10,000개당 약 4개에서만 관찰됩니다. ClinVar는 이를 낭포성 섬유증(cystic fibrosis)의 병원성(Pathogenic)으로 등재하고 있습니다. Missense variant는 단백질을 바꾸고도 여전히 양성이므로 어느 한 가지 질문만으로는 판단이 충분하지 않다는 점에 주목하십시오.

---

## 주석 도구

세 가지 대표 소프트웨어 도구가 variant 주석을 자동화하며 각기 상호 보완적인 강점을 지닙니다(**표7-1**).

**표 7-1. 주요 variant 주석 소프트웨어 도구와 핵심 강점.**

| 도구 | 핵심 강점 | 최적 활용 | 출력 예시 |
|------|-----------------|---------------|----------------|
| **VEP**(Ensembl) | 포괄적인 위치 매핑, 조절 영역 포함 | 비암호화 영역을 포함한 전장 유전체 분석 | "*CFTR* 엑손 12, stop-gain, `p.Gly542*`" |
| **ANNOVAR** | 다중 데이터베이스 통합, 유연한 필터링 | 대규모 데이터셋에서 variant 우선순위 선정 | gnomAD 빈도, 보존성 점수, 질환 연관성 추가 |
| **SnpEff** | 자동 영향도 등급 분류 | 질환 유발 variant의 신속 선별 | HIGH(stop-gain), MODERATE(missense), LOW(synonymous) |

실제 분석에서는 cross-validation(교차 검증)을 위해 여러 도구를 함께 사용하는 경우가 많습니다. 예를 들어 *CFTR*의 stop-gain variant를 분석할 때 각 도구는 다음과 같이 기여합니다.
- VEP는 정확한 위치와 단백질 변화를 식별합니다
- ANNOVAR는 집단 빈도 데이터를 덧붙입니다
- SnpEff는 우선 검토 대상으로 HIGH 영향도 표시를 붙입니다

---

## Variant 데이터베이스의 3단계 체계

Variant 데이터베이스는 알려진 variant → 집단 빈도 → 임상적 의의로 이어지는 계층적 정보 구조를 이룹니다(**그림7-2**).

### 1단계: dbSNP(variant 카탈로그)

**개요**: **dbSNP**는 미국 국립생물공학정보센터(NCBI)가 1998년부터 운영해 온 인간 유전적 변이의 포괄적 카탈로그입니다.

**핵심 특징**:
- 11억 개(1.1 billion) 이상의 variant 위치 수록
- 각 variant에 고유한 rs 번호 부여(예: rs429358)
- 답하는 질문: "이 variant가 기존에 보고된 적이 있을까요?"

**활용법**: 해당 variant에 rs 번호가 있는지 확인합니다. 빈도가 높다면(>5%) 양성일 가능성이 큽니다.

### 2단계: gnomAD(집단 참조 데이터베이스)

**개요**: **Genome Aggregation Database(gnomAD)**는 버전 4 기준 전 세계 다양한 유전적 계통(genetic ancestry)의 약 807,000명(전장 유전체 시퀀싱 자료와 함께 공동 판정된 혈연관계 없는 730,947명의 exome 포함)에서 얻은 고품질 시퀀싱 데이터를 통합합니다.

**핵심 특징**:
- 집단별 **allele의 빈도(allele frequency)** 제공
- 답하는 질문: "이 variant가 얼마나 흔할까요?"
- 핵심 논리: 흔한 variant(>1%)는 희귀하고 중증인 우성 질환의 원인이 될 수 없습니다. 보인자가 건강하게 지내는 열성 질환은 예외여서, 낭포성 섬유증의 가장 흔한 원인인 *CFTR* F508del은 유럽인에서 약 1.5%의 빈도를 보입니다

**예시**: 발달 장애 환자에서 발견된 새로운 variant를 해석해 봅시다.
- gnomAD에서 1% 빈도로 관찰됨 → 우성 질환이라면 너무 흔하므로 원인이 아닐 가능성이 큽니다
- 807,000명 전체에서 관찰되지 않음 → 의심스러운 후보이므로 추가 조사가 필요합니다

**다양성이 중요한 이유**: 한 집단에서 흔한 variant가 다른 집단에서는 희귀할 수 있습니다. 집단별 데이터가 있어야 오분류를 막을 수 있습니다.

<iframe src="../assets/animations/matched-population.html" title="유럽 데이터에서는 희귀해 보이지만 동아시아 데이터에서는 흔한 CFTR Ile556Val variant" loading="lazy" style="display:block;width:100%;height:573px;margin:1.5em 0 1em;border:0">

![유럽 데이터에서는 희귀해 보이지만 동아시아 데이터에서는 흔한 CFTR Ile556Val variant](../assets/animations/matched-population.png)

</iframe>

이 애니메이션은 실제 variant 하나(*CFTR* p.Ile556Val)를 두 참조 집단에서 추적합니다. gnomAD의 유럽인 유전자 사본 약 117만 개(1.17 million) 가운데서는 12개(0.001%)에서만 나타나므로 유럽 데이터만 비교하면 의심스러울 만큼 희귀해 보입니다. 그러나 동아시아인에서는 44,708개 사본 중 1,877개(4.2%), 즉 200명당 약 16명꼴로 관찰됩니다. 이토록 흔한 variant는 희귀 중증 질환을 설명할 수 없으며 ClinVar도 이를 양성/양성 가능성 높음(Benign/Likely benign)으로 분류합니다.

### 3단계: ClinVar(임상 해석 데이터베이스)

**개요**: **ClinVar**는 인간 variant를 근거 기반 분류와 함께 질환에 연결해 둔 공개 임상 variant 데이터베이스입니다.

**분류 체계**:

Variant는 5단계 척도로 분류됩니다. **병원성(Pathogenic)**(질환 유발) ← **병원성 가능성 높음(Likely Pathogenic)** ← **임상적 의의가 불확실한 variant(Variant of Uncertain Significance, VUS)** ← **양성 가능성 높음(Likely Benign)** ← **양성(Benign)**(무해) 순입니다.

**임상 작업 흐름**:
1. 유전 질환이 의심되는 환자 → 관련 유전자 시퀀싱
2. Variant 발견 → ClinVar 분류 확인
3. "병원성"이고 임상 양상과 일치 → 진단 확정
4. "VUS"인 경우 → 추가 근거 확보 필요

**VUS의 과제**: 많은 variant가 분류를 확정할 만한 근거가 아직 부족합니다. 데이터가 쌓이면서 VUS가 재분류되므로 환자들은 대개 해마다 결과를 다시 확인합니다.

<iframe src="../assets/animations/vus-reclassified.html" title="2018년 임상적 의의 불확실에서 2021년 병원성으로 재분류된 SCN1A Ala104Asp" loading="lazy" style="display:block;width:100%;height:552px;margin:1.5em 0 1em;border:0">

![2018년 임상적 의의 불확실에서 2021년 병원성으로 재분류된 SCN1A Ala104Asp](../assets/animations/vus-reclassified.png)

</iframe>

이 애니메이션은 ClinVar의 실제 사례인 *SCN1A* p.Ala104Asp를 보여 줍니다. 2018년 한 검사실은 이 variant를 VUS로 분류했습니다. 집단 데이터에는 보유자가 없었고 예측 도구들의 결과가 엇갈렸으며 이 variant를 지닌 환자 보고도 없었기 때문입니다. 2020년 아르헨티나의 한 병원이 드라베 증후군(Dravet syndrome) 아동에서 이 variant를 보고했습니다([Juanes et al. 2020, Epilepsy & Behavior](https://doi.org/10.1016/j.yebeh.2020.107322)). 부모 어느 쪽도 지니지 않은 *de novo* variant였습니다. 검사실은 2021년에 근거를 다시 검토하고 분류를 병원성(Pathogenic)으로 변경했습니다. Variant 자체는 변하지 않았고 그에 관한 근거만 달라진 것입니다.

![dbSNP, gnomAD, ClinVar를 연결하는 3단계 variant 데이터베이스 구조](../assets/figures/ch07_fig02_three_tier_databases.png)

**그림 7-2. 3단계 variant 데이터베이스 체계.** dbSNP(11억 개[1.1 billion] 이상 수록, 예: rs429358)는 해당 variant가 이전에 보고된 적 있는지 묻고 gnomAD(버전 2의 140,000명 이상과 버전 4의 약 807,000명)는 집단별 allele의 빈도를 제공하며 ClinVar는 근거 기반 5단계 임상 분류를 제공합니다.

---

## Variant 병원성 예측

아직 ClinVar에 없는 variant의 경우, 계산 도구가 진화적 보존성, 서열 맥락, 단백질 구조, 인간 집단 데이터를 바탕으로 예상되는 기능적 영향을 예측합니다(**표7-2**).

**표 7-2. 암호화 및 비암호화 variant를 위한 계산적 병원성 예측 도구.**

| 도구 | 점수 체계 | 해석 임계값 | 최적 활용 |
|------|----------------|-------------------------|----------|
| **CADD** | Phred 유사 척도 | >20 = 상위 1% 유해, >30 = 상위 0.1% | 전반적인 variant 영향 평가 |
| **REVEL** | 0–1 척도 | >0.5 = 병원성 가능성 높음 | 멘델 질환의 missense variant |
| **AlphaMissense** | AI 기반 분류 | Benign/Ambiguous/Pathogenic | 7,100만 개(71M) variant에 대한 구조 기반 예측 |
| **popEVE** | 전단백체 보정 중증도 점수 | 모든 인간 유전자 간 직접 비교 가능 | 전단백체 차원의 중증 missense variant 순위화(proband 단독 WES 포함) |

**중요한 한계**: 이러한 점수는 증명이 아니라 *예측*일 뿐입니다. 확진을 위해서는 기능 연구나 임상 근거가 필요하며 여러 근거 흐름을 함께 통합해야 합니다(**그림7-3**).

![Variant 해석을 위한 집단 빈도, 임상 데이터베이스, 표현형, 계산 예측의 통합](../assets/figures/ch07_fig03_clinical_evidence_integration.png)

**그림 7-3. 임상 variant 해석을 위한 다중 근거 통합.** 신뢰할 수 있는 5단계 분류를 위해서는 집단 빈도(gnomAD 및 전 세계 바이오뱅크), 임상 데이터베이스(ClinVar), 환자 표현형(*de novo* 발생 또는 가족 내 분리 양상), 계산 예측(CADD, REVEL, AlphaMissense, 점선 화살표는 단독 증명이 아닌 보조 근거임을 표시)이 모두 한 방향으로 모여야 합니다.

---

## 집단 제약과 variant 보정의 최신 발전(2025–2026년)

2025년과 2026년 사이에 이루어진 세 가지 주요 진전은 집단 규모 참조 카탈로그와 임상 variant 해석 사이의 연결을 한층 단단히 조였습니다. gnomAD v4에서의 정밀한 exome 제약 모형화, `popEVE`를 이용한 전단백체 missense 보정, 그리고 ClinGen 기준에 따른 계산 예측 도구의 공식 임상 보정이 그것입니다.

### gnomAD v4의 gene constraint 확장: LOFTEE-2와 LOEUF-MIS

**gnomAD v4**에서 GRCh38 기준으로 **혈연관계 없는 730,947명의 exome**을 공동 판정한 결과, 다섯 개 유전적 계통 집단 전반에서 allele의 빈도 0.01%를 넘는 인간 암호화 variant에 대해 거의 완전한 카탈로그가 구축되었습니다([Guez et al. 2026, medRxiv](https://doi.org/10.64898/2026.03.23.26349081)). 이 코호트는 더욱 촘촘한 allele의 빈도 필터링을 넘어, 11장에서 깊이 다루는 **loss-of-function 관측치/기댓값 상한 비율(LOEUF)**로 정량화되는 유전자 수준의 선택적 제약(gene constraint)을 측정하는 statistical power(통계적 검정력)가 표본 규모에 따라 계속 높아져 향후 1,000만 명(10 million)에 이르기까지 이어짐을 입증했습니다. 이러한 유전자 수준 지도를 더욱 정교하게 만들기 위해 gnomAD v4 배포판은 **LOFTEE-2**(`p_neutral` 보정을 적용해 인위적인 **예측 loss-of-function [pLoF]** 주석을 제거), **LOEUF-MIS**(pLoF variant와 상위 1% 최유해 missense variant를 결합해 짧은 유전자뿐 아니라 gain-of-function 및 우성 음성[dominant-negative] 질환 유전자의 선택적 제약까지 정밀 측정), 그리고 베이지안 유전자 발굴 점수인 **OMELET**과 **DisPo**를 도입했습니다.

### popEVE를 이용한 전단백체 missense 점수화

이전 missense 예측 도구들의 오랜 골칫거리는 서로 *다른* 유전자 사이에서 점수를 신뢰성 있게 비교할 수 없다는 점이었습니다. 한 단백질에서 나온 높은 점수가 다른 단백질의 같은 점수와 동일한 임상적 중증도를 뜻하지는 않았기 때문입니다. **popEVE**는 심층 진화 적합도 모형(EVE와 ESM-1v)을 가우스 과정(Gaussian process)으로 인간 집단 변이와 결합해 missense 중증도를 하나의 전단백체 척도 위에 올려놓음으로써 이 간극을 해소했습니다([Orenbuch et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02400-1)). 임상 코호트 전반에서 `popEVE`는 소아기 발병 질환과 성인기 발병 질환의 중증도를 뚜렷이 구분하고(p < 0.001), **123개의 신규 발달 장애 후보 유전자**를 제시하며 부모를 시퀀싱하지 않은 proband(발단자) 단독 전장 엑솜 시퀀싱만으로 중증 variant를 지닌 **환자 513명 중 98%**에서 원인 *de novo* missense variant를 1순위로 꼽아냈습니다.

### ClinGen 지침에 따른 정량적 임상 보정

임상 진단 검사실에서 계산 예측이 병원성 지지(**PP3**)나 양성 지지(**BP4**) 같은 공식 근거 점수로 인정받으려면 점수 기준선이 실제 임상 결과에 맞추어 경험적으로 보정되어 있어야 합니다. 2026년의 한 벤치마크 연구는 ClinVar, ClinGen, 임상 전장 엑솜 시퀀싱 코호트를 대상으로 ClinGen PP3/BP4 기준에 맞추어 **AlphaMissense**, **PrimateAI-3D**, **REVEL**을 보정했습니다([Zhuo et al. 2026, Genetics in Medicine](https://doi.org/10.1016/j.gim.2026.102606)). 이 보정 결과는 단일 만능 승자를 가리기보다 유전 양식(상염색체 우성 대 상염색체 열성)과 **loss-of-function 불내성 확률(pLI)**로 측정한 gene constraint에 따라 각 도구가 상호 보완적인 강점을 보임을 밝혔습니다. 현장 유전학자에게 주는 교훈은 분명합니다. 최신 AI 예측 도구는 임상 기준에 정량적으로 보정되어 유전적 계통이 일치하는 집단 빈도 및 환자 표현형과 함께 통합될 때 가장 큰 힘을 발휘합니다.

---

## 유전체 주석의 참조 틀

Variant에 주석을 달기 전에 유전자, 엑손, 조절 영역이 어디에 자리 잡았는지 보여 주는 genome 지도가 먼저 필요합니다.

### GENCODE 대 RefSeq

연구자와 임상 검사실은 **GENCODE**와 **RefSeq**라는 두 핵심 참조 유전자 카탈로그에 의존하며 두 카탈로그의 범위와 큐레이션 철학은 상호 보완적인 수요를 충족합니다(**표7-3**).

**표 7-3. GENCODE와 RefSeq 인간 genome 주석 집합 비교.**

| 항목 | GENCODE | RefSeq |
|---------|---------|--------|
| **Coverage** | 포괄적: 약 63,000개 유전자(암호화 + 비암호화 RNA) | 보수적: 약 20,000개 단백질 암호화 유전자 |
| **큐레이션** | 수동 + 자동 | 주로 수동 |
| **식별자** | ENSG/ENST | NM_/NP_ |
| **최적 활용** | 연구, 비암호화 RNA 연구 | 임상 진단 |
| **갱신 주기** | 잦음 | 상대적으로 적고 안정적 |

**임상 예시**: *BRCA1* 창시자 variant는 임상 현장의 표준인 RefSeq 좌표를 사용해 "NM_007294.3:c.5266dup"으로 보고됩니다.

---

## 바이오뱅크: genotype과 표현형의 연결

**바이오뱅크(biobank)**는 상세한 건강 정보와 연결된 대규모 DNA 시료 집합입니다. 바이오뱅크는 "이 variant를 지닌 사람들이 특정 질환 발병률이 더 높을까요?"라는 질문에 답합니다.

### 주요 바이오뱅크 비교

대규모 집단 바이오뱅크는 다양한 유전적 계통 전반에서 유전체 시퀀싱과 종단 건강 기록을 결합합니다(**표7-4**).

**표 7-4. 유전적 변이와 임상 표현형을 연결하는 주요 글로벌 집단 바이오뱅크.**

| 바이오뱅크 | 규모 | 대상 집단 | 핵심 강점 | 대표 성과 |
|---------|-------|------------|--------------|----------------------|
| **UK Biobank** | 500,000 | 영국 성인 | NHS 건강 기록 + 영상 자료 | 유전자-환경 상호작용(커피, 심장 질환, 수면) |
| **All of Us** | 245,000+ | 미국 다양성 중심 | 건강 격차 해소 | 집단 특이적 약물 대사 variant |
| **KOVA** | 5,305 | 한국인 | 동아시아 variant 참조 | 유럽 데이터베이스 대비 22.8% 향상된 필터링 |
| **FinnGen** | 500,000+ | 핀란드인 | Rare variant에 유리한 창시자 효과 | 희귀 심장 및 대사 질환 variant |
| **ToMMo** | 150,000 | 일본인(3세대) | 시간에 따른 유전자-환경 변화 | 재난 후 스트레스 및 외상 유전학 |

**임상적 의의**: 집단 특이 데이터베이스는 오분류를 예방합니다. 적절한 참조 데이터가 없다면 동아시아인에서 흔하지만 유럽 데이터베이스에는 없는 variant가 잘못해서 병원성으로 판정될 수 있습니다.

---

## 임상 사례: 모든 자원의 통합 활용

**환자**: 발달 지연, 발작, 뇌 MRI 이상을 보이는 4세 아동(**그림7-4**).

![25,000개의 exome variant에서 원인 SCN1A variant 하나로 좁혀 가는 단계별 진단 필터링](../assets/figures/ch07_fig04_diagnostic_filtering_case.png)

**그림 7-4. 발작이 있는 4세 환자에서의 진단용 variant 필터링.** (a) 25,000개의 전장 엑솜 variant에서 1개의 원인 variant까지 다섯 단계에 걸쳐 후보 variant 수가 Log₁₀ 척도로 줄어드는 모습입니다. (b) 이에 대응하는 작업 흐름 단계는 전장 엑솜 시퀀싱, 기능 주석(VEP + ANNOVAR, 약 200개 variant), 빈도 및 데이터베이스 필터링(ClinVar + gnomAD <0.5%, 40개 variant), 표현형 우선순위화(3개 유전자), 계산 예측(CADD 32, REVEL 0.89)으로 이어지며 드라베 증후군을 일으키는 *de novo* *SCN1A* variant를 규명합니다.

**진단 작업 흐름**:

1. **25,000개 variant 검출**(전장 엑솜 시퀀싱)
2. **주석**(VEP + ANNOVAR) → 단백질 기능에 영향을 미치는 rare variant 약 200개
3. **필터링**(ClinVar + gnomAD <0.5%) → 후보 variant 40개
4. **우선순위화**(유사 증상을 일으키는 유전자) → 관련 유전자 내 variant 3개
5. **예측**(CADD, REVEL, AlphaMissense) → *SCN1A* variant 규명:
   - CADD: 32(상위 0.1%)
   - REVEL: 0.89(병원성)
   - gnomAD: 미관찰
   - *De novo*(유전되지 않고 새로 발생한 variant)
6. **진단**: 드라베 증후군(Dravet syndrome)

**결과**:
- 길었던 진단 여정 종료
- 치료 최적화(맞춤형 항발작제 선택)
- 향후 자녀에 대한 재발 위험이 낮음 확인
- 가족을 지원 자원과 연계

---

## 통합 해석의 의의

원시 시퀀싱 파일을 생물학적 이해나 임상 진단으로 바꾸려면 이 장에서 다룬 모든 층위를 통합해야 합니다. VEP, ANNOVAR, SnpEff 같은 주석 도구가 유전체 위치, 단백질 결과, 집단 빈도, 임상적 관련성이라는 네 가지 핵심 질문에 답하는 사이, variant 카탈로그인 dbSNP, 집단 참조인 gnomAD, 큐레이션된 임상 아카이브인 ClinVar로 이루어진 3단계 데이터베이스 체계는 흔한 양성 다형성과 희귀 질환 유발 allele을 가려냅니다. 보정된 계산 예측 도구(CADD, REVEL, AlphaMissense, PrimateAI-3D, `popEVE`)는 이러한 우선순위 선정을 처음 보는 missense 및 non-coding variant까지 확장해 주지만 흔한 지역 특이 allele을 병원성 mutation으로 오인하지 않으려면 반드시 임상 표현형, 가족 내 분리 양상, 유전적 계통이 일치하는 바이오뱅크 데이터와 함께 무게를 달아야 합니다.

전 세계 바이오뱅크와 임상 현장에서 집단 시퀀싱 규모가 커질수록 새로 시퀀싱되는 genome 하나하나가 제약 추정치를 정교하게 다듬고 임상적 의의가 불확실한 variant를 해결하며 과소 대표 계통 간의 격차를 줄여 줍니다. 이로써 참조 유전체가 pangenome으로 진화한 과정, 시퀀싱 플랫폼이 수십억 염기를 읽는 원리, WES와 WGS 파이프라인이 VCF 파일을 생성하는 흐름, 데이터베이스가 variant에 주석을 다는 방식을 모두 짚어 본 1부를 마칩니다. 이제 2부에서는 개별 유전적 variant가 어떻게 분류되고 세대를 거쳐 전달되며 멘델 유전 방식의 인간 질환으로 나타나는지 살펴봅니다.