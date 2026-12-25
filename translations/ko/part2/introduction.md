# 2부. 차세대 시퀀싱 시대의 멘델 유전학: 완두콩에서 환자까지

1부에서는 인간 유전체 프로젝트(Human Genome Project)와 차세대 시퀀싱(next-generation sequencing, NGS)이 전체 genome을 읽을 수 있게 만들면서 유전학을 관찰 중심 학문에서 데이터 과학으로 어떻게 바꾸었는지 살펴보았습니다. 이제 우리는 멘델이 교배 양상으로만 추론할 수 있었던 DNA 서열을 직접 볼 수 있습니다.

그러나 시퀀싱 데이터를 확보하면 새로운 질문이 이어집니다. **어떤 variant가 질환을 일으킬까요? 이러한 variant는 어떻게 유전될까요? 왜 어떤 경우에는 mutation copy 하나만으로 질환이 생기지만 다른 경우에는 copy 두 개가 모두 필요할까요?**

이 부에서는 150년 전 멘델이 세운 원리가 현대 유전체 데이터에 어떻게 적용되는지 탐구합니다. 분리의 법칙과 독립의 법칙은 여전히 유전을 지배하지만 이제 우리는 이를 분자 수준에서 관찰합니다. 가족 단위로 특정 DNA variant를 추적하고 단백질 기능에 근거해 allele이 *왜* 우성이나 열성으로 작용하는지 이해하며 집단 데이터로부터 병원성(pathogenicity)을 예측할 수 있습니다.

이러한 변화는 매우 근본적입니다. 멘델은 꽃 색깔의 3:1 비율을 보고 보이지 않는 유전 인자를 *추론*했습니다. 우리는 가족의 염기서열을 분석해 정확한 DNA variant를 직접 확인하고 이들이 멘델의 법칙에 따라 분리되는 모습을 관찰함으로써 그의 통찰을 검증하는 동시에 그가 관찰하지 못했던 분자 기전을 밝혀냅니다.

---

## 이 부의 구성

이 부는 NGS 시대에 유전적 variant를 어떻게 해석하는지 설명하는 서로 연결된 여섯 개의 장으로 이루어져 있습니다.

### 8장. 유전적 variant

Single-nucleotide variant(SNV), insertion과 deletion(indel), structural variant(SV)처럼 DNA 변화에는 어떤 유형이 있을까요? gnomAD와 ClinVar 같은 데이터베이스를 활용해 수백만 개의 benign(질환을 유발하지 않는) 차이 속에서 질환을 일으키는 variant를 어떻게 구별하며 여러 필터링 기준을 통합해 원인 variant를 어떻게 찾아낼까요?

### 9장. 전달: 세대를 거쳐 이어지는 variant

시퀀싱 데이터에서 부모로부터 자녀로 이어지는 variant는 어떻게 추적할까요? 시퀀싱 read에서 직접 관찰한 멘델의 법칙은 어떤 모습일까요? 양쪽 부모 어느 쪽에서도 물려받지 않은 *de novo* variant는 어떻게 찾아낼까요? 또한 부모의 나이, 수정 후 모자이크 현상(postzygotic mosaicism), 롱리드 기반 가계 연구는 genome 전체의 mutation rate에 대한 우리의 이해를 어떻게 바꾸어 놓았을까요?

### 10장. 인간 질환에서의 우성 allele

왜 어떤 경우에는 mutation copy 하나만으로 질환이 발생할까요? 임상 사례를 통해 우성(dominant) 분자 기전을 살펴봅니다.
- **Haploinsufficiency**: 유전자 카피 하나만으로 충분한 단백질을 만들지 못하는 기전입니다(가부키 증후군).
- **Gain-of-function**: 변형된 단백질이 과도하거나 해로운 새로운 작용을 일으키는 기전입니다(영아 발작).
- **Dominant-negative 효과와 기능 변화**: 변형된 단백질이나 비코딩 RNA(non-coding RNA)가 정상적인 세포 과정을 방해하는 기전입니다(선천성 심장 질환, 신경발달장애).

### 11장. Haploinsufficiency

왜 어떤 유전자는 카피 하나를 잃는 데 민감한 반면 다른 유전자는 이를 잘 견딜까요? Loss-of-function intolerance 확률(probability of loss-of-function intolerance, pLI), loss-of-function 관측값/기대값 비율의 신뢰구간 상한(loss-of-function observed/expected upper bound fraction, LOEUF), 바이오뱅크 규모의 missense 통합 지표(LOEUF-MIS), 그리고 proteome 전반 모델(popEVE)은 집단 데이터를 이용해 gene constraint(특정 유형의 variant가 집단에서 기대치보다 적게 관찰되는 정도)를 어떻게 정량화할까요? 자연선택은 왜 핵심 유전자에서 발생하는 loss-of-function variant를 제거할까요?

### 12장. 인간 질환에서의 열성 allele

유전자 카피 두 개가 모두 손상되면 어떤 일이 일어날까요? 친족 간 혼인은 어떻게 자가접합성(autozygosity)을 높여 열성 allele을 드러낼까요? 근친혼이 흔한 집단(consanguineous population) 연구는 멘델 질환과 복합 질환 모두에서 질환 유전자 발굴을 어떻게 가속해 왔을까요?

### 13장. 인간 genome의 구조 변이

유전자 전체를 없애는 deletion, 유전자 용량(gene dosage) 불균형을 일으키는 중복(duplication), 염색체를 재배열하는 inversion이나 translocation, 그리고 불안정한 tandem repeat 같은 대규모 DNA 재배열은 어떨까요? 이러한 구조 변이(structural variation)는 어떻게 형성되고 인간과 대형 유인원 pangenome 전반에 어떻게 분포하며 왜 SNV보다 검출하기 어려울까요?

이 여섯 개 장을 거치면서 여러분은 variant 유형, 유전 양상, gene constraint, 집단 내 빈도, 기능 예측 정보를 결합해 초기 variant calling 결과에서 분자 진단으로 나아가는 방법을 익히게 됩니다.

---

## 추상적 법칙에서 분자적 실체로

열성 질환인 낭포성 섬유증(cystic fibrosis)을 생각해 봅시다. 전통적인 유전학 관점은 다음과 같습니다.
- 보인자(carrier) 부모 두 사람(Aa × Aa)
- 해당 질환이 없는 경우 25%(AA), 보인자 50%(Aa), 질환이 있는 경우 25%(aa)
- 고전적인 3:1 비율(멘델의 법칙)

NGS 분자 수준 관점은 다음과 같습니다.
- 환자와 부모의 *CFTR* 유전자를 시퀀싱합니다.
- 환자의 read에서 ΔF508 deletion(3 bp 소실)이 동형접합(homozygous) mutation 상태로 확인됩니다.
- 부모의 read에서는 정상 allele 하나와 deletion allele 하나를 지닌 이형접합(heterozygous) 상태로 나타납니다.
- 기전: ΔF508은 아미노산 하나를 제거하여 단백질 접힘 오류(misfolding)를 일으킵니다.
- 확인: 질환이 나타나려면 양쪽 allele이 모두 손상되어야 합니다(열성).

이것은 멘델이 기술한 것과 같은 유전 양상이지만 이제 우리는 다음을 직접 볼 수 있습니다.
- 정확한 분자 손상 부위(3 bp deletion)
- 열성으로 작용하는 이유(기능을 유지하는 카피 하나만으로 충분한 단백질 생성)
- 전달 경로(부모 각자에게서 allele 하나씩 유전)
- Genotype을 입증하는 시퀀싱 read

**이 부의 핵심은 해석입니다.** NGS 데이터에서 variant calling 결과를 얻은 뒤 어떤 variant가 실제로 중요하며 왜 질환을 일으키는지 어떻게 판단할 수 있을까요?

---

## 이 부를 공부하는 방법

### 암기가 아닌 기전 중심의 이해
"*KMT2D*가 가부키 증후군을 일으킨다"고 단순히 외우지 마십시오. 대신 다음을 이해해야 합니다.
- 우성으로 작용하는 *이유*(haploinsufficiency)
- 이를 *어떻게* 아는지(pLI = 1.0, 환자에서 발견되는 *de novo* variant)
- 이로부터 *무엇*을 예측할 수 있는지(loss-of-function variant의 병원성)

### 여러 근거의 통합

Variant를 해석하려면 다음 근거를 통합해야 합니다.
- **빈도**: gnomAD에서 드뭅니까? (예 → 병원성 가능성)
- **Gene constraint**: pLI가 높습니까? (예 → loss of function이 잘 허용되지 않음)
- **유전 양상**: 질환이 있는 자녀에게서 *de novo*로 발생했습니까? (예 → 강력한 근거)
- **기능**: 기능 손상으로 예측됩니까? (예 → CADD >30, REVEL >0.5)
- **임상 일치도**: 표현형이 알려진 유전자 기능과 일치합니까? (예 → 높은 진단 가능성)

단 하나의 근거만으로는 충분하지 않습니다. 병원성 여부는 여러 근거의 무게를 종합해 판단합니다.

### 아직 모르는 영역의 인식

- 전체 variant의 약 40–50%는 여전히 임상적 의의가 불확실한 variant(variant of uncertain significance, VUS)로 남아 있습니다.
- Non-coding variant(비코딩 영역 variant)는 해석하기 어렵습니다.
- 불완전 침투도(incomplete penetrance)는 아직 완전히 이해되지 않았습니다.
- 새로운 분자 기전이 계속 발견되고 있습니다.

이 분야는 빠르게 발전하고 있습니다. 데이터베이스가 커지면서 오늘 불확실한 내용도 내일은 해결될 수 있습니다.

---

## 고전 유전학과의 차이점

고전 유전학은 표현형 비율에서 보이지 않는 유전 인자를 추론했지만 NGS 시대의 유전학은 가족과 코호트 전체에서 서열 allele을 직접 검사합니다.

| 고전적 접근 | NGS 시대의 접근 |
|-------------------|------------------|
| 교배 결과의 표현형 비율 관찰 | 가족의 실제 DNA 서열 판독 |
| 교배 양상에서 genotype 추론 | 시퀀싱 데이터에서 genotype 직접 확인 |
| 연관 분석으로 유전자 염색체 위치 추정 | 모든 유전자의 원인 variant 동시 규명 |
| "이 유전자는 우성입니다" (관찰) | "이 variant는 haploinsufficiency를 일으킵니다" (기전) |
| 흔한 멘델 질환 연구 | 희귀 질환 진단과 복합 형질 이해 |
| 유전자 하나당 수년 소요 | 전체 유전자 분석에 수주 소요 |

멘델의 법칙은 여전히 유효합니다. 다만 우리는 그 결과를 관찰하는 단계에서 분자적 기반을 이해하는 단계로 나아갔습니다.

---

## 시작하며

1부에서는 genome을 읽는 방법을 배웠습니다. 2부에서는 이를 해석하는 방법을 다룹니다. 규모와 기능에 따라 variant를 분류하고 가족 trio에서 부모로부터 유전된 variant와 *de novo* variant의 전달을 추적하며 우성 기전과 열성 biallelic(두 allele 모두에 영향을 미치는) 요구 조건을 구별하고 집단 기반 constraint 지표를 해석하며 단일 염기 variant caller가 놓치는 대규모 구조 재배열을 인식하는 방법을 익히게 됩니다.

멘델은 완두콩 개체 수를 세어 법칙을 발견했습니다. 우리는 DNA 서열을 읽고 빈도, gene constraint 지표, 유전 양상, 기능 예측, 임상 표현형을 통합해 분자 진단을 내림으로써 바로 그 법칙을 검증합니다. 원리는 바뀌지 않았습니다. 바뀐 것은 해상도입니다.

이제 현대 유전체 데이터 속에서 멘델의 법칙이 어떻게 드러나는지 살펴봅시다.
