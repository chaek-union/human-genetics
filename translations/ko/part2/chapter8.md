# 8장. 유전적 variant

모든 인간의 genome은 참조 서열(reference sequence)과 약 400만–500만 개 위치에서 다르지만 이러한 차이의 대부분은 정상적인 인간 다양성을 보여 주는 무해한 표지입니다. 임상 유전학과 집단유전학은 하나의 실질적인 문제에서 출발합니다. 한 글자 치환부터 대규모 염색체 재배열에 이르는 수백만 개의 DNA 변화를 가려내어 단백질 기능을 바꾸고 유전자 조절을 교란하며 질환을 일으키는 rare variant를 찾아내는 일입니다.

---

## "다름"의 분자적 기반

멘델이 보라색 완두콩과 흰색 완두콩을 교배했을 때 그는 예측 가능한 양상을 관찰했지만 그 차이를 일으키는 원인은 알지 못했습니다. 오늘날 우리는 그의 질문에 분자 수준에서 답할 수 있습니다. 그 차이는 DNA 서열의 변화, 즉 **유전적 variant(genetic variant)**입니다.

Genome을 시퀀싱하면 A, T, G, C로 이루어진 문자열 하나만 얻는 것이 아닙니다. 참조 유전체(reference genome)와 비교해 *수백만 개의 차이*를 얻게 됩니다(**그림8-1**). 이러한 차이를 이해하는 것은 현대 유전학의 토대입니다. 이 장에서는 variant가 무엇인지, 어떻게 분류하는지, 그리고 어떤 영향을 미치는지 설명합니다.

![회색 참조 유전체와 비교한 단일 염기 DNA variant 및 variant, mutation, 다형성의 분류 체계](../assets/figures/ch08_fig01_genetic_variant_definition.png)

**그림 8-1. 유전적 variant는 참조 유전체와 다른 DNA 서열 차이입니다.** (a) 유전적 variant는 개인의 genome과 참조 유전체(회색) 사이의 DNA 서열 차이이며 여기서는 단일 염기 변화(G > T, 남색 강조)로 표시했습니다. 모든 인간의 genome에는 약 400만–500만 개(4–5 million)의 variant가 들어 있습니다(600–800염기당 약 1개). (b) 중립적 용어 사이의 관계입니다. 전체 variant에는 드물거나 새로 발생한 mutation(흔히 질환 유발, 예: *CFTR*)과 흔한 다형성(polymorphism, 빈도 >1%, 대개 양성, 예: *ABO*, 단일 염기 다형성(SNP) 포함)이 모두 포함됩니다.

---

## 용어 핵심 정리

**Mutation**, **variant**, **다형성(polymorphism)**이라는 용어는 문헌에서 일관되지 않게 쓰이는 경우가 많으므로 임상 유전체학에서는 이들 사이에 분명한 실용적 경계를 둡니다(**표8-1**).

**표 8-1. Variant, mutation, 다형성, SNP의 실용적 구분.**

| 용어 | 정의 | 어감 | 사용 시점 |
|------|------------|-------------|-------------|
| **Variant** | 모든 DNA 서열 차이 | 중립적입니다 | 기본 용어로 모든 차이에 안전하게 사용합니다 |
| **Mutation** | DNA 변화, 특히 드물거나 새로운 변화 | 흔히 질환을 암시합니다 | 질환을 일으키는 드문 변화에 사용합니다 |
| **다형성(polymorphism)** | Common variant(빈도 >1%) | 대개 양성입니다 | 혈액형 같은 흔한 변이에 사용합니다 |
| **SNP** | 단일 염기 다형성(single-nucleotide polymorphism) | 흔하고 양성입니다 | "스닙(snip)"으로 발음하는 흔한 단일 염기 변화에 사용합니다 |

**상호 관계**: **그림8-1b**에 나타난 것처럼 전체 variant는 드물거나 새로 발생한 mutation(흔히 질환 유발)과 흔한 다형성(빈도 >1%, 대개 양성)을 모두 포괄합니다.

**예시**:
- "*CFTR* mutation" = 질환을 일으키는 드문 변화(낭포성 섬유증)
- "*ABO* 다형성(polymorphism)" = 흔한 혈액형 variant
- "신규(novel) variant" = 새로 발견된 차이(임상적 의의 미상)

이 장에서는 중립적인 기본 용어로 "variant"를 사용합니다.

---

## Variant 분류 체계

Variant를 이해하려면 여러 관점이 필요합니다. 같은 variant라도 **single-nucleotide variant(단일 염기 변이, SNV)**, **insertion 또는 deletion(indel)**, **structural variant(구조 변이, SV)**처럼 크기에 따라 설명할 수 있고 유전체 위치, **loss-of-function(기능 소실, LoF)**이나 missense variant, synonymous variant 같은 기능적 영향, 그리고 집단 내 빈도에 따라 동시에 설명할 수 있습니다(**그림8-2**).

![크기, 유전체 위치, 기능적 영향, 집단 빈도의 네 가지 관점으로 본 유전적 variant 분류 체계](../assets/figures/ch08_fig02_classification_framework.png)

**그림 8-2. Variant 분류 체계.** 같은 유전적 variant를 네 가지 관점에서 동시에 설명할 수 있습니다. (a) 크기 기준(SNV 1 bp 남색, indel 1–50 bp 호박색, structural variant >50 bp 청록색), (b) 유전체 위치 기준(암호화 엑손 2% 대 비암호화 및 조절 영역 98%), (c) 기능적 영향 기준(synonymous, missense 또는 loss-of-function), (d) 1% 기준선을 중심으로 한 집단 빈도 기준(rare variant <1% 대 common variant >1%)입니다. 패널 (b)–(d)에는 중립적인 단색 도식을 사용하여 색상이 오직 variant 크기만을 나타내도록 했습니다.

### 네 가지 분류 관점의 비교

이러한 variant 유형의 검출과 해석은 검사 방법, 특히 **전장 엑솜 시퀀싱(whole-exome sequencing, WES)**과 **전장 유전체 시퀀싱(whole-genome sequencing, WGS)** 중 무엇을 선택하는지에 달려 있으며 네 가지 관점 전반의 특징은 **표8-2**에 정리되어 있습니다.

**표 8-2. 검출 방법과 임상 해석에 따른 유전적 variant의 네 가지 분류 관점.**

| 분류 기준 | 유형 | 검출 | 임상적 중요성 |
|----------------|-------|-----------|---------------------|
| **크기 기준** | SNV, indel, structural variant | SNV가 가장 쉽고 SV에는 롱리드가 필요합니다 | 크기가 검출과 영향에 작용합니다 |
| **위치 기준** | 암호화, 비암호화, 조절 영역 | WES는 암호화 영역을, WGS는 전체를 봅니다 | 위치가 해석 가능성을 결정합니다 |
| **영향 기준** | LoF, missense, synonymous | 암호화 영역의 영향은 예측 가능하나 비암호화 영역은 불확실합니다 | 영향이 병원성을 결정합니다 |
| **빈도 기준** | Common(>1%), rare(<1%) | 모든 방법으로 검출합니다 | Common variant는 중증 질환을 거의 일으키지 않습니다 |

---

## 크기별 variant 분류

### Single-nucleotide variant(SNV)

**정의**: 참조 서열과 염기 하나가 다릅니다.

```
참조 서열:  ...ATGCGATCG...
개인의 DNA: ...ATGCTATCG...
                   ↑
                G→T 변화
```

**빈도**: genome당 약 400만–500만 개(4–5 million, 600–800염기당 1개)

**검출**: WGS와 WES 모두에서 가장 쉽게 검출되며 variant calling의 기본 대상입니다.

### Insertion과 deletion(indel)

**정의**: 작은 DNA 조각이 추가되거나 제거된 변화입니다(일반적으로 1–50 bp).

**Deletion 예시**:

```
참조 서열: ...ATGCGATCG...
Variant:   ...ATG---TCG... (CGA deletion)
```

**Insertion 예시**: variant 서열에 염기 세 개(AAA)가 추가됩니다.

```
참조 서열: ...ATGCGATCG...
Variant:   ...ATGCAAAGATCG... (AAA insertion)
```

**핵심 요인(3의 배수 여부)**:
- **예(3, 6, 9 bp)**: In-frame indel이며 온전한 아미노산이 추가되거나 제거됩니다.
- **아니오(1, 2, 4, 5 bp)**: Frameshift가 일어나 뒤따르는 서열 전체가 뒤섞입니다.

**빈도**: genome당 약 400,000–500,000개

**검출**: SNV보다 약간 어려우며 특히 반복 서열 영역에서 그렇습니다.

### Structural variant(SV)

**정의**: 대규모 변화입니다(>50 bp, 흔히 >1 kb).

**유형**:
- 대규모 deletion(유전자 전체를 제거할 수 있습니다)
- 중복(duplication, 추가 유전자 사본)
- 역위(inversion, DNA 절편의 방향이 뒤집힌 변화)
- 전좌(translocation, 염색체 사이로 DNA가 이동하는 변화)
- Copy-number variant(복제수 변이, CNV)

SNV, indel, SV의 세 크기 범주는 단일 염기에서 염색체 절편 전체에 이릅니다(**그림8-3**).

![Single-nucleotide variant, indel, structural variant에 걸친 크기별 유전적 variant 비교](../assets/figures/ch08_fig03_variants_by_size.png)

**그림 8-3. 크기별 variant: SNV, indel, structural variant.** 회색 참조 서열과 세 주요 크기 범주를 비교한 그림입니다. (a) Single-nucleotide variant(SNV, 1 bp, 남색; genome당 약 400만–500만 개, 4–5 million), (b) insertion과 deletion(indel, 1–50 bp, 호박색; genome당 약 400,000–500,000개, 3 bp deletion과 3 bp insertion 예시 표시), (c) structural variant(>50 bp, 청록색, 전좌 대상 염색체는 하늘색; deletion, 중복, 역위, 전좌 포함)입니다.

**영향**: 1인당 약 7,400개의 SV가 존재하며(gnomAD-SV의 숏리드 genome 중앙값, 13장 참조) 모든 SNV를 합친 것보다 더 많은 염기에 영향을 미칩니다.

Structural variant 검출 능력은 시퀀싱 read 길이와 유전체 coverage에 크게 좌우됩니다(**표8-3**).

**표 8-3. 시퀀싱 기술과 전략별 structural variant 검출 능력.**

| 기술 | SV 검출 능력 |
|------------|------------------------|
| 숏리드(Illumina) | 낮습니다(추론은 가능하지만 확증하기 어렵습니다) |
| 롱리드(PacBio/Nanopore) | 매우 우수합니다(read가 절단점을 직접 가로지릅니다) |
| WES | 매우 낮습니다(대부분의 절단점이 포획된 엑손 밖에 놓입니다) |
| WGS | 롱리드와 결합할 때 우수합니다 |

---

## 위치와 영향에 따른 variant 분류

Genome은 균일하지 않습니다. Variant의 영향은 그것이 *어디에* 위치하는지에 결정적으로 좌우됩니다.

### 98/2 법칙

- **2% 암호화 영역(엑손)**: 알려진 질환 variant 대부분이 이곳에 생기며 단백질에 미치는 영향을 예측할 수 있습니다.
- **98% 비암호화 영역**: 유전자 조절에 미치는 영향이 미묘해 해석하기 더 어렵습니다.

**암호화 영역 variant가 더 쉬운 이유**:
- 단백질에 직접적인 결과를 미칩니다(아미노산 X를 Y로 변경).
- 기능적 영향을 예측할 수 있습니다.
- 데이터베이스에 잘 축적되어 있습니다.

**비암호화 영역 variant가 더 어려운 이유**:
- 유전자 발현에 간접적인 영향을 미칩니다.
- 조직 특이적이거나 맥락에 따라 달라집니다.
- 데이터베이스 정보가 제한적입니다.

---

## 암호화 영역 variant의 다섯 가지 주요 유형

모든 암호화 영역 variant는 DNA가 단백질로 번역되는 과정에 영향을 줍니다. 이를 이해하려면 유전 암호가 3염기 단위(코돈, codon)로 읽힌다는 사실을 알아야 합니다.

```
DNA:    ATG CAT GCA TTG AAA
단백질: Met-His-Ala-Leu-Lys
```

### 암호화 영역 variant 유형 비교

DNA 변화가 코돈 서열이나 해독틀(reading frame)을 어떻게 바꾸는지에 따라 암호화 영역 variant는 **synonymous variant(동의 변이)**, **missense variant(과오 변이)**, **nonsense variant(넌센스 변이)**, **frameshift variant(틀이동 변이)**, **in-frame indel**의 다섯 가지 주요 유형으로 나뉘며 각기 뚜렷한 단백질 및 임상적 결과를 낳습니다(**표8-4**).

**표 8-4. 단백질 암호화 영역 variant의 다섯 가지 주요 유형과 전형적인 임상 영향.**

| 유형 | DNA 변화 | 단백질 영향 | 병원성 | 질환 예시 |
|------|------------|----------------|---------------|-----------------|
| **Synonymous** | `GAA` → `GAG` | Glu → Glu (동일) | 대개 양성 | 드물게 질환 유발 |
| **Missense** | `GAG` → `GTG` | Glu → Val (변경) | **가변적** | 겸상 적혈구 빈혈(*HBB*) |
| **Nonsense** | `CAG` → `TAG` | Gln → **종결(Stop)** | 거의 항상 유해 | 다수의 *CFTR* variant |
| **Frameshift** | `ATG\|CAT\|GCA` → `ATG\|CA_\|GCA` | 하위 서열 전체 교란 | 거의 항상 유해 | 뒤셴 근이영양증 |
| **In-frame indel** | `ATG\|CAT\|GCA\|TTG` → `ATG\|CAT\|TTG` | 아미노산 제거 또는 추가 | 가변적 | 폐암의 *EGFR* |

<iframe src="../assets/animations/one-codon-three-outcomes.html" title="같은 코돈에서 염기 하나가 서로 다른 HBB 사본 네 개를 읽는 리보솜" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![같은 코돈에서 염기 하나가 서로 다른 HBB 사본 네 개를 읽는 리보솜](../assets/animations/one-codon-three-outcomes.png)

</iframe>

이 애니메이션은 β-글로빈(β-globin)을 암호화하는 *HBB* 유전자의 코돈 하나를 따라갑니다. 네 개의 리보솜이 네 사본의 mRNA를 읽으며 그중 세 사본은 같은 GAG 코돈에서 참조 서열과 염기 하나씩 다릅니다. GAA는 여전히 글루탐산을 지정합니다(synonymous). GUG는 대신 발린을 지정하며(missense) 바로 이 변화가 겸상 적혈구 빈혈을 일으킵니다. UAG는 종결 코돈이므로 단백질이 완성되기 전에 사슬이 방출됩니다(nonsense). 세포 안에서 이처럼 조기 종결 코돈을 지닌 mRNA는 대개 **넌센스 매개 mRNA 분해(nonsense-mediated decay)**로 함께 파괴됩니다.

### 핵심 통찰

**1. Synonymous(침묵) variant**:
- 코돈 중복성 때문에 암호화 영역 변화의 약 25%를 차지합니다.
- 대개 양성이지만 스플라이싱이나 번역 효율에 영향을 줄 수 있습니다.

**2. Missense variant(가장 복잡한 유형)**:
- 아미노산의 성질과 위치에 따라 영향이 달라집니다.
- 보존적 변화(비슷한 아미노산)는 대개 양성입니다.
- 급격한 변화(전하성 ↔ 소수성)는 대개 유해합니다.
- **과제**: 상당수가 **임상적 의의가 불확실한 variant(variant of uncertain significance, VUS)**로 남습니다.

**3. Loss-of-function(LoF) = Nonsense + Frameshift**:
- 두 유형 모두 잘린 단백질이나 단백질 부재를 초래합니다.
- 거의 항상 병원성입니다(특정 유전자의 예외 제외).
- 넌센스 매개 mRNA 분해(mRNA 파괴)의 대상이 됩니다.

**4. In-frame indel**:
- 무엇이 어디에 추가되거나 제거되는지에 따라 영향이 달라집니다.
- 예시: 폐암의 *EGFR* deletion은 수용체를 과활성 상태로 만듭니다.

### Frameshift와 in-frame indel 비교

Indel의 길이가 3으로 나누어떨어지는지 여부에 따라 하위 해독틀이 그대로 유지될지 조기 종결 코돈으로 뒤섞일지가 결정됩니다(**그림8-4**).

![1 bp frameshift deletion과 3 bp in-frame deletion의 해독틀 비교](../assets/figures/ch08_fig04_frameshift_vs_inframe.png)

**그림 8-4. Frameshift indel과 in-frame indel의 대조적인 단백질 결과.** 공통 정상 해독틀(`ATG|CAT|GCA|TTG|AAA`, 회색, Met-His-Ala-Leu-Lys 암호화)을 기준으로 비교했습니다. (a) 1 bp deletion(`CAT`의 `T`)은 하위 해독틀을 밀어내어(산호색) 변형된 아미노산과 조기 `TGA` 종결 코돈을 만들고 잘려서 기능하지 않는 단백질을 생성합니다(예: 뒤셴 근이영양증). (b) 3 bp deletion(`GCA`)은 하위 해독틀을 유지한 채(청록색) 알라닌 잔기 하나만 제거하고 나머지 단백질은 온전하게 남깁니다(예: 폐암의 *EGFR* deletion).

```
정상:        ATG|CAT|GCA|TTG|AAA
             Met-His-Ala-Leu-Lys

Frameshift   ATG|CA_|GCA|TTG|AAA  (1염기 deletion)
(1 bp del):  ATG|CAG|CAT|TGA|AA...
             Met-Gln-His-STOP ← 잘못된 아미노산, 조기 종결

In-frame     ATG|CAT|___|TTG|AAA  (3염기 deletion)
(3 bp del):  ATG|CAT|TTG|AAA
             Met-His-Leu-Lys ← 아미노산 1개 누락, 해독틀 유지
```

<iframe src="../assets/animations/shifting-frame.html" title="같은 서열에서 염기를 하나, 둘, 셋씩 제거하며 다시 읽는 과정" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![같은 서열에서 염기를 하나, 둘, 셋씩 제거하며 다시 읽는 과정](../assets/animations/shifting-frame.png)

</iframe>

이 애니메이션은 정상 해독틀에서 염기를 한 번에 하나씩 제거합니다. 흰색 상자는 ATG에서 시작해 움직이지 않는 해독틀이며 막대는 원래 코돈을 표시합니다. 염기 하나나 둘이 빠지면 그 뒤의 모든 염기가 다른 상자에 놓이므로 코돈과 아미노산이 바뀝니다. 세 번째 염기가 빠지면 서열이 정확히 한 코돈만큼 이동해 원래 코돈들이 다시 상자에 들어맞습니다. 알라닌 하나만 빠진 상태가 됩니다. 여기서 제거된 염기는 GCA의 G이며 위의 1염기 예시에서는 CAT의 T를 제거합니다. 두 경우 모두 해독틀을 밀어내어 같은 TGA 종결 코돈을 만듭니다.

---

## 더 복잡하고 덜 이해된 비암호화 영역 variant

### Splice-site variant: 절단과 이어붙이기의 손상

**배경**: 유전자는 제거되는 인트론(intron)과 남는 엑손(exon)으로 구성됩니다. 스플라이싱은 정확한 **정규 스플라이싱 부위(canonical splice site)**에서 일어납니다.
- 5′ 스플라이싱 부위(공여 부위, donor): GT
- 3′ 스플라이싱 부위(수용 부위, acceptor): AG

**정규 splice-site variant(`GT` → `AT` 또는 `AG` → `AA`)**:
- 대개 스플라이싱이 치명적으로 실패합니다.
- 인트론이 남거나(intron retention) 엑손이 건너뛰어지거나(exon skipping) 잠복 스플라이싱 부위(cryptic site)가 사용됩니다.
- 대개 loss of function을 일으킵니다.

**예시**: *BRCA2* splice-site mutation → 기능하지 않는 단백질 → 유전성 유방암

<iframe src="../assets/animations/broken-splice-site.html" title="인트론 2의 공여 부위가 GT에서 AT로 바뀐 전후의 스플라이싱" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![인트론 2의 공여 부위가 GT에서 AT로 바뀐 전후의 스플라이싱](../assets/animations/broken-splice-site.png)

</iframe>

이 애니메이션은 엑손 세 개로 이루어진 모식 유전자의 스플라이싱을 보여 줍니다. 정상 스플라이싱에서는 각 인트론의 시작 부분(RNA에서는 GU, DNA에서는 GT)이 인트론 끝부분의 A와 결합하고 엑손들이 이어지며 고리 모양의 인트론이 떨어져 나갑니다. 인트론 2의 GT가 AT로 바뀌면 그 공여 부위는 더 이상 작동하지 않습니다. 엑손 2가 건너뛰어지거나 인트론 2가 남거나 인트론 내부의 잠복 GU가 쓰일 수 있습니다. 실제 variant는 이러한 mRNA 중 하나를 만들거나 여러 종류가 섞인 형태로 만들 수 있습니다.

**인접 스플라이싱 부위(near-splice) variant**:
- 스플라이싱 부위에서 약 10–20 bp 이내에 위치합니다.
- 스플라이싱을 완전히 망가뜨리지 않고 약화시킬 수 있습니다.
- 영향을 예측하기 더 어렵습니다.

### 유전자 발현에 영향을 미치는 조절 영역 variant

조절 영역 variant는 표적 유전자 가까이 또는 멀리 놓인 다양한 비암호화 요소를 통해 작용합니다(**표8-5**).

**표 8-5. 유전적 variant의 영향을 받는 비암호화 조절 요소.**

| 요소 | 위치 | 영향 | 예시 |
|---------|----------|--------|---------|
| 프로모터(promoter) | 유전자 시작 부위 근처 | 전사 개시에 영향 | *HBB* 프로모터 → β-지중해빈혈 |
| 인핸서(enhancer) | 100 kb 이상 떨어진 위치 가능 | 유전자 발현 증가 | *MYC* 인핸서 → 암 |
| 5′ 비번역 영역(5′ untranslated region, 5′ UTR) | 개시 코돈 앞 | 번역 효율에 영향 | 다양한 사례 |
| 3′ 비번역 영역(3′ untranslated region, 3′ UTR) | 종결 코돈 뒤 | mRNA 안정성, miRNA 결합에 영향 | *TP53* 3′ UTR → 암 위험 |

**과제**: 아미노산이 직접 바뀌는 암호화 영역 variant와 달리 조절 영역의 영향은 다음과 같은 특성을 보입니다.
- 조직 특이적입니다.
- 맥락 의존적입니다.
- 정량화하기 어렵습니다(어느 정도의 발현 변화가 임상적으로 중요한지 판단하기 어렵습니다).
- 멀리 떨어진 유전자와 연결하기 어렵습니다.

### 심부 인트론 및 유전자 간 variant

**대부분은 중립적**이지만 예외도 존재합니다.
- 잠복 스플라이싱 부위 생성
- 숨겨진 조절 요소
- 장거리 염색질(chromatin) 상호작용

**핵심 요약**: 이러한 non-coding variant는 해석하기 가장 어렵고 활발한 연구 분야입니다.

---

## 임상 해석과 중요 variant 선별

Genome을 시퀀싱해 수백만 개의 variant를 찾았다면 체계적인 필터링 접근법이 필요합니다.

### 임상 필터링 파이프라인

순차적인 필터링 단계를 거쳐 전장 유전체에서 검출된 약 400만–500만 개(4–5 million)의 variant를 소수의 유력한 원인 후보로 좁혀 나갑니다(**그림8-5**).

![수백만 개의 전장 유전체 variant를 원인 후보 variant로 좁혀 나가는 5단계 임상 variant 필터링 깔때기](../assets/figures/ch08_fig05_filtering_funnel.png)

**그림 8-5. 임상 variant 필터링 깔때기.** (a) 순차적인 전장 유전체 필터링 단계에 따른 후보 variant 수의 근사 범위를 Log₁₀ 척도로 나타낸 그래프이며 검출된 약 400만–500만 개(4–5 million)의 variant(회색 범위 막대)에서 유력한 원인 variant 1–3개(산호색)로 좁혀집니다. (b) 각 행에 맞춘 필터링 기준입니다. 집단 빈도(>1% 제거), 유전체 위치(암호화 영역과 스플라이싱 부위), 유전자 관련성(표현형 일치), 영향 예측(LoF 또는 병원성 missense), 가족 데이터를 활용한 유전 양상을 차례로 적용합니다.

### 근거 통합 프레임워크

**병원성에 대한 강력한 근거**:
- ✓ 질환 관련 유전자의 nonsense 또는 frameshift variant
- ✓ 집단 데이터베이스에서 극히 드문 빈도(<0.01%) 또는 미검출
- ✓ 높은 gene constraint(유전자 제약)를 보이는 유전자(loss-of-function 불내성 확률, probability of loss-of-function intolerance, pLI >0.9)
- ✓ 가족 내에서 질환과 함께 분리되는 양상
- ✓ 알려진 유전 양상과의 일치
- ✓ 기능 연구를 통한 영향 확인

**임상적 의의가 불확실한 variant(VUS)**:
- ? 관련 유전자의 missense variant
- ? 중간 수준의 빈도(0.1–1%)
- ? 상충하는 전산 예측 결과
- ? 제한적인 가족 데이터
- ? 기존 보고가 없는 신규 variant

**양성 가능성(Likely benign)**:
- ✗ 집단에서 흔한 빈도(>1%)
- ✗ 비스플라이싱 영역의 synonymous variant
- ✗ 다수의 전산 예측에서 양성 판정
- ✗ 같은 표현형 조건의 건강한 개인에서 관찰

---

## 실전 사례: 신규 variant 해석

발달 지연이 있는 아동에서 WES로 *KMT2D* 유전자의 신규 variant가 검출된 상황을 가정해 봅시다. 임상 해석에서는 상호 보완적인 다섯 가지 근거를 순서대로 평가합니다.

- **집단 빈도**: 이 variant는 gnomAD에 등록된 수십만 명의 참조 집단에서 전혀 발견되지 않아 극도로 드물다는 점을 뒷받침합니다.
- **Variant 결과**: 이 DNA 변화는 조기 종결 코돈을 도입하며(nonsense variant) loss of function을 예측하게 합니다.
- **유전자 관련성과 gene constraint**: *KMT2D*는 아동의 표현형과 일치하는 확립된 가부키 증후군 유전자이며 loss of function에 대한 극도의 불내성을 보입니다(pLI = 1.0).
- **유전 양상**: 부모 검사를 통해 이 variant가 질환이 없는 양쪽 부모에게는 없고 자녀에게서 *de novo*로 발생했다는 사실이 확인되어 가부키 증후군의 상염색체 우성 유전 양상과 부합합니다.
- **임상 데이터베이스와 문헌**: ClinVar와 출판된 코호트 연구들은 수많은 *de novo* *KMT2D* loss-of-function variant를 가부키 증후군의 병원성 variant로 분류하고 있습니다.

이 다섯 가지 근거를 종합하면 해당 variant는 병원성으로 분류되며 환자의 표현형을 설명하는 분자 진단이 확립됩니다.

---

## WGS와 WES의 검출 범위 비교

WES와 WGS 중 무엇을 선택할지는 환자의 표현형을 설명할 가능성이 가장 높은 유전체 변이 유형에 따라 달라집니다(**표8-6**).

**표 8-6. 전장 유전체 시퀀싱과 전장 엑솜 시퀀싱으로 검출 가능한 variant 유형.**

| Variant 유형 | WGS | WES | 비고 |
|--------------|-----|-----|------|
| 암호화 영역 SNV/indel | 가능 | 가능 | 두 방법 모두 우수합니다 |
| 정규 스플라이싱 부위 | 가능 | 가능 | WES는 엑손 경계를 포획합니다 |
| 심부 인트론 | 가능 | 불가 | WES는 대부분의 인트론을 놓칩니다 |
| 조절 영역(프로모터/인핸서) | 가능 | 불가 | WES는 비암호화 영역을 놓칩니다 |
| Structural variant | 제한적 | 취약 | WES는 매우 취약하며 롱리드 WGS가 가장 좋습니다 |

임상 진단에서는 멘델성 암호화 영역 질환이 의심될 때 대개 WES부터 시작합니다. 단백질 암호화 엑손과 정규 스플라이싱 부위는 genome의 약 2%에 불과하지만 잘 규명된 병원성 allele 대부분을 차지하기 때문입니다. WES에서 원인을 찾지 못하거나 심부 인트론, 조절 영역, 대규모 구조적 원인이 의심될 때는 WGS(이상적으로는 롱리드 시퀀싱 병행)를 통해 나머지 98%의 genome을 폭넓게 살펴볼 수 있습니다.

모든 variant 판정은 결국 크기(SNV, indel 또는 structural variant), 유전체 위치, 예측된 분자적 결과, 그리고 집단 빈도가 만나는 지점에 놓입니다. Nonsense variant, frameshift variant, 정규 splice-site variant 같은 loss-of-function 변화는 대개 단백질 생성을 중단시키며 synonymous variant는 대개 중립적이고 missense variant는 넓은 스펙트럼에 걸쳐 있어 집단 빈도, gene constraint, 가족 내 분리 양상, 기능적 근거가 모일 때까지 신규 변화가 임상적 의의가 불확실한 variant로 남는 경우가 많습니다. 어떤 종류의 variant가 존재하는지 알았으니 다음 질문이 떠오릅니다. 이 400만–500만 개의 차이는 어디에서 왔으며 부모에서 자녀로 어떻게 전달될까요? 바로 그 전달 이야기가 9장의 주제입니다.
