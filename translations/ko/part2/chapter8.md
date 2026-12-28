# 8장. 유전적 variant

모든 인간의 genome(한 개체의 전체 유전 정보)은 참조 서열(reference sequence)과 약 400만–500만 개 위치에서 다르지만 이러한 차이의 대부분은 정상적인 인간 다양성을 보여 주는 무해한 표지입니다. 임상 유전학(clinical genetics)과 집단유전학(population genetics)은 하나의 실질적인 문제에서 출발합니다. 단일 염기 치환(single-base substitution)부터 대규모 염색체 재배열(chromosomal rearrangement)에 이르는 수백만 개의 DNA 변화를 가려내어 단백질 기능을 바꾸고 유전자 조절(gene regulation)을 교란하며 질환을 일으키는 rare variant를 찾아내는 일입니다.

---

## "다름"의 분자적 기반

멘델이 보라색 완두콩과 흰색 완두콩을 교배했을 때 그는 예측 가능한 양상을 관찰했지만 그 차이를 일으키는 원인은 알지 못했습니다. 오늘날 우리는 그의 질문에 분자 수준에서 답할 수 있습니다. 그 차이는 DNA 서열의 변화, 즉 **유전적 variant**(genetic variant)입니다.

Genome을 시퀀싱하면 A, T, G, C로 이루어진 문자열 하나만 얻는 것이 아닙니다. Reference genome(기준이 되는 참조 유전체)과 비교해 *수백만 개의 차이*를 얻게 됩니다(**그림8-1a,b**). 이러한 차이를 이해하는 것은 현대 유전학의 토대입니다. 이 장에서는 variant가 무엇인지, 어떻게 분류하는지, 그리고 어떤 영향을 미치는지 설명합니다.

![염기 하나가 다른 두 짧은 서열, variant 하나가 있는 염기 격자, 드문 variant와 흔한 variant를 지닌 두 집단](../assets/figures/ch08_fig01_variant.png)

**그림 8-1. 유전적 variant.** (a) Variant는 reference genome과 다른 부분이며 여기서는 G가 T로 바뀌었습니다. (b) 네모 하나는 염기 하나입니다. Genome에는 variant가 400만–500만 개(4–5 million), 곧 600–800염기마다 약 하나 있습니다. 이 격자는 네모 700개와 variant 하나(붉은색)입니다. (c) 사람 모양 하나는 한 사람이고 붉은색은 variant를 지닌 사람입니다. Rare variant는 빈도가 1%보다 낮고 common variant, 곧 다형성은 1%보다 높습니다. 두 집단은 가상의 예입니다.

---

## 용어 핵심 정리

**Mutation**(DNA 서열에 발생한 변화), **variant**, **다형성**(polymorphism)이라는 용어는 문헌에서 일관되지 않게 쓰이는 경우가 많으므로 임상 유전체학(clinical genomics)에서는 이들 사이에 분명한 실용적 경계를 둡니다(**표8-1**).

**표 8-1. Variant, mutation, 다형성, SNP의 실용적 구분.**

| 용어 | 정의 | 어감 | 사용 시점 |
|------|------------|-------------|-------------|
| **Variant** | 모든 DNA 서열 차이 | 중립적입니다 | 기본 용어로 모든 차이에 안전하게 사용합니다 |
| **Mutation** | DNA 변화, 특히 드물거나 새로운 변화 | 흔히 질환을 암시합니다 | 질환을 일으키는 드문 변화에 주로 사용합니다 |
| **다형성(polymorphism)** | Common variant(빈도 >1%, 관례적 기준) | 대개 benign입니다 | 혈액형 같은 흔한 변이에 사용합니다 |
| **SNP** | 단일 염기 다형성(single-nucleotide polymorphism) | 흔하고 대개 benign입니다 | "스닙(snip)"으로 발음하는 흔한 단일 염기 변화에 사용합니다 |

**상호 관계**: **그림8-1c**에 나타난 것처럼 전체 variant는 드물거나 새로 발생한 mutation(흔히 질환 유발)과 흔한 다형성(빈도 >1%, 대개 benign)을 모두 포괄합니다.

**예시**:
- "*CFTR* mutation" = 질환을 일으키는 드문 변화(낭포성 섬유증, cystic fibrosis)
- "*ABO* 다형성(polymorphism)" = 흔한 혈액형 variant
- "신규(novel) variant" = 새로 발견된 차이(임상적 의의 미상)

이 장에서는 중립적인 기본 용어로 "variant"를 사용합니다.

---

## Variant 분류 체계

Variant를 이해하려면 여러 관점이 필요합니다. 같은 variant라도 **single-nucleotide variant**(SNV, 단일 염기가 다른 variant), **insertion 또는 deletion**(indel, DNA 서열의 삽입 또는 결실), **structural variant**(SV, 대규모 DNA 구조 변화)처럼 크기에 따라 설명할 수 있고 유전체 내 위치(genomic location), **loss-of-function**(LoF, 유전자 산물의 기능이 감소하거나 상실되는 변화)이나 missense variant, synonymous variant 같은 기능적 영향, 그리고 집단 내 빈도(population frequency)에 따라 동시에 설명할 수 있습니다(**그림8-2**).

![세 크기 범주를 나타낸 길이 축, 다섯 위치에 variant가 있는 유전자, 단백질 사슬 세 개, 빈도 축](../assets/figures/ch08_fig02_four_views.png)

**그림 8-2. Variant를 설명하는 네 가지 방법.** (a) Single-nucleotide variant(SNV)는 염기 하나가 바뀐 것이고 indel은 염기 1–50개가 더해지거나 빠진 것이며 structural variant는 그보다 큽니다. (b) Variant(붉은 핀)는 엑손(남색), 인트론, 프로모터, 인핸서, 유전자 사이에 있을 수 있습니다. (c) 동그라미 하나는 아미노산입니다. 붉은색은 바뀐 아미노산이고 정지 표지는 단백질이 일찍 끝난 자리입니다. (d) Rare와 common을 나누는 기준은 보통 1%입니다. (a)와 (d)의 축은 로그 척도입니다.

### 네 가지 분류 관점의 비교

이러한 variant 유형의 검출과 해석은 검사 방법, 특히 **전장 엑솜 시퀀싱**(whole-exome sequencing, WES)과 **전장 유전체 시퀀싱**(whole-genome sequencing, WGS) 중 무엇을 선택하는지에 달려 있으며 네 가지 관점 전반의 특징은 **표8-2**에 정리되어 있습니다.

**표 8-2. 검출 방법과 임상 해석에 따른 유전적 variant의 네 가지 분류 관점.**

| 분류 기준 | 유형 | 검출 | 임상적 중요성 |
|----------------|-------|-----------|---------------------|
| **크기 기준** | SNV, indel, structural variant | SNV가 가장 쉽고 SV 검출과 규명에는 롱리드가 유리합니다 | 크기가 검출과 영향에 작용합니다 |
| **위치 기준** | 코딩 영역(coding region), 비코딩 영역(non-coding region), 조절 영역(regulatory region) | WES는 주로 코딩 영역을, WGS는 전체를 봅니다 | 위치가 해석 가능성을 결정합니다 |
| **영향 기준** | LoF, missense, synonymous | 코딩 영역의 영향은 비교적 예측 가능하나 비코딩 영역은 불확실합니다 | 영향이 병원성(pathogenicity)을 결정합니다 |
| **빈도 기준** | Common(>1%), rare(<1%) | 모든 방법으로 검출합니다 | Common variant는 중증 질환을 거의 일으키지 않습니다 |

---

## 크기별 variant 분류

### Single-nucleotide variant(SNV)

**정의**: 참조 서열과 염기 하나가 다릅니다(**그림8-3a**).

```
참조 서열:  ...ATGCGATCG...
개인의 DNA: ...ATGCTATCG...
                   ↑
                G→T 변화
```

**빈도**: genome당 약 400만–500만 개(4–5 million, 600–800염기당 1개)

**검출**: WGS와 WES 모두에서 가장 쉽게 검출되며 variant calling(시퀀싱 데이터에서 reference genome과 다른 위치 및 서열 형태를 검출하는 과정)의 기본 대상입니다.

### Insertion과 deletion(indel)

**정의**: 작은 DNA 조각이 추가되거나 제거된 변화입니다(일반적으로 1–50 bp, **그림8-3b**).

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

**핵심 요인(코딩 영역에서 길이가 3의 배수인지 여부)**:
- **예(3, 6, 9 bp)**: In-frame indel(해독틀을 유지하는 삽입 또는 결실)이며 해독틀을 유지하면서 아미노산이 추가되거나 제거됩니다.
- **아니오(1, 2, 4, 5 bp)**: Frameshift(코돈을 읽는 해독틀이 바뀌는 변화)가 발생하여 변이 위치 이후의 해독틀이 바뀌고 그 결과 이후의 아미노산 서열이 달라집니다.

**빈도**: genome당 약 400,000–500,000개

**검출**: SNV보다 약간 어려우며 특히 반복 서열 영역(repetitive region)에서 그렇습니다.

### Structural variant(SV)

**정의**: 대규모 변화입니다(>50 bp, 흔히 >1 kb, **그림8-3c**).

**유형**:
- 대규모 deletion(유전자 전체를 제거할 수 있습니다)
- 중복(duplication, 특정 DNA 구간의 카피가 추가되는 변화)
- Inversion(DNA 단편의 방향이 뒤집히는 변화)
- Translocation(염색체 사이로 DNA가 이동하는 변화)
- Copy-number variant(CNV, 특정 DNA 구간의 카피 수가 달라지는 variant)

SNV, indel, SV의 세 크기 범주는 단일 염기에서 염색체 단편 전체에 이릅니다(**그림8-3**).

![염기 하나가 바뀐 서열, 염기 세 개가 빠지거나 들어간 서열, 구간이 재배열된 염색체, variant 수를 나타낸 네모](../assets/figures/ch08_fig03_sizes.png)

**그림 8-3. 크기별 variant.** (a) 염기 하나가 바뀐 경우입니다(붉은 테두리). (b) 염기 세 개가 빠진 경우와 들어간 경우입니다(노란 테두리). (c) 글자는 염색체의 구간입니다. 구간이 없어지거나 두 배가 되거나 뒤집히거나(화살표는 뒤집힌 방향) 두 염색체가 끝부분을 맞바꿉니다. (d) 격자는 SNV 450만 개(4.5 million), indel 450,000개, structural variant 약 7,400개를 나타냅니다.

**영향**: 1인당 약 7,400개의 SV가 존재하며(**그림8-3d**, gnomAD-SV에서 숏리드 시퀀싱으로 분석한 개인별 SV 개수의 중앙값, 13장 참조) 모든 SNV를 합친 것보다 더 많은 염기에 영향을 미칩니다.

Structural variant 검출 능력은 시퀀싱 read(시퀀싱으로 얻은 개별 염기서열) 길이와 유전체 coverage(분석 대상 영역이 read로 얼마나 덮이는지를 나타내는 정도)에 크게 좌우됩니다(**표8-3**).

**표 8-3. 시퀀싱 기술과 전략별 structural variant 검출 능력.**

| 기술 | SV 검출 능력 |
|------------|------------------------|
| 숏리드(Illumina) | 낮습니다(유형에 따라 추론은 가능하지만 breakpoint 규명과 확증이 어렵습니다) |
| 롱리드(PacBio/Nanopore) | 매우 우수합니다(read가 breakpoint(SV가 발생하는 경계 지점)를 직접 가로지릅니다) |
| WES | 매우 낮습니다(대부분의 breakpoint가 포획된 엑손(captured exon) 밖에 놓입니다) |
| WGS | 롱리드와 결합할 때 우수합니다 |

---

## 위치와 영향에 따른 variant 분류

Genome은 균일하지 않습니다. Variant의 영향은 그것이 *어디에* 위치하는지에 결정적으로 좌우됩니다.

### 98/2 법칙

- **2% 단백질 코딩 영역(coding region, 단백질의 아미노산 서열을 지정하는 엑손 영역)**: 알려진 질환 variant 대부분이 이곳에 생기며 단백질에 미치는 영향을 비교적 예측할 수 있습니다.
- **98% 비코딩 영역(non-coding region)**: 유전자 조절에 미치는 영향이 미묘해 해석하기 더 어렵습니다.

**코딩 영역 variant가 해석하기 더 쉬운 이유**:
- 단백질에 직접적인 영향을 미칩니다(아미노산 X를 Y로 변경).
- 기능적 영향을 예측할 수 있습니다.
- 데이터베이스에 잘 축적되어 있습니다.

**비코딩 영역 variant가 해석하기 더 어려운 이유**:
- 유전자 발현(gene expression)에 간접적인 영향을 미칩니다.
- 조직 특이적(tissue-specific)이거나 맥락에 따라 달라집니다.
- 데이터베이스 정보가 제한적입니다.

---

## 코딩 영역 variant의 다섯 가지 주요 유형

모든 코딩 영역 variant는 DNA가 RNA로 전사된 뒤 mRNA가 단백질로 번역되는 과정에 영향을 줍니다. 이를 이해하려면 유전 암호(genetic code)가 3염기 단위(코돈, codon)로 읽힌다는 사실을 알아야 합니다.

```
DNA:    ATG CAT GCA TTG AAA
단백질: Met-His-Ala-Leu-Lys
```

### 코딩 영역 variant 유형 비교

DNA 변화가 코돈 서열이나 해독틀(reading frame)을 어떻게 바꾸는지에 따라 코딩 영역 variant는 **synonymous variant**(아미노산 서열이 바뀌지 않는 variant), **missense variant**(특정 아미노산을 다른 아미노산으로 바꾸는 variant), **nonsense variant**(조기 종결 코돈을 생성하는 variant), **frameshift variant**(코돈을 읽는 해독틀을 바꾸는 variant), **in-frame indel**(해독틀을 유지하는 삽입 또는 결실)의 다섯 가지 주요 유형으로 나뉘며 각기 뚜렷한 단백질 및 임상적 결과를 낳습니다(**그림8-4**, **표8-4**).

![다섯 가지 변화 전후의 코돈과 그 결과 생기는 아미노산 사슬](../assets/figures/ch08_fig04_five_types.png)

**그림 8-4. 코딩 영역 variant의 다섯 유형.** 각 줄에서 위는 참조 서열이고 아래는 variant입니다. 진한 색은 바뀌거나 자리를 옮긴 염기입니다. 동그라미 하나는 가상의 단백질에 있는 아미노산입니다. (a) 새 코돈이 같은 아미노산을 지정합니다. (b) 아미노산 하나가 바뀝니다(붉은색). (c) 종결 코돈 때문에 단백질이 일찍 끝나며 점선 부분은 만들어지지 않습니다. (d) 염기 하나가 빠집니다. 이어지는 아미노산이 잘못되고(노란색) 곧 종결 코돈이 나타납니다. (e) 염기 세 개가 빠져 붉은 화살촉 자리의 아미노산 하나가 없어집니다.

**표 8-4. 단백질 코딩 영역 variant의 다섯 가지 주요 유형과 전형적인 임상 영향.**

| 유형 | DNA 변화 | 단백질 영향 | 병원성 | 질환 예시 |
|------|------------|----------------|---------------|-----------------|
| **Synonymous** | `GAA` → `GAG` | Glu → Glu (동일) | 대개 benign | 드물게 질환 유발 |
| **Missense** | `GAG` → `GTG` | Glu → Val (변경) | **가변적** | 겸상적혈구병(*HBB*, sickle cell disease) |
| **Nonsense** | `CAG` → `TAG` | Gln → **종결(Stop)** | 대개 유해 | 다수의 *CFTR* variant |
| **Frameshift** | `ATG\|CAT\|GCA` → `ATG\|CA_\|GCA` | 변이 위치 이후의 해독틀 변화 | 대개 유해 | 뒤셴 근이영양증(Duchenne muscular dystrophy) |
| **In-frame indel** | `ATG\|CAT\|GCA\|TTG` → `ATG\|CAT\|TTG` | 아미노산 제거 또는 추가 | 가변적 | 폐암의 *EGFR* |

<iframe src="../assets/animations/one-codon-three-outcomes.html" title="동일한 코돈 위치에서 서로 다른 염기서열을 갖는 네 종류의 HBB mRNA를 번역하는 리보솜" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![동일한 코돈 위치에서 서로 다른 염기서열을 갖는 네 종류의 HBB mRNA를 번역하는 리보솜](../assets/animations/one-codon-three-outcomes.png)

</iframe>

이 애니메이션은 β-글로빈(β-globin)을 코딩하는 *HBB* 유전자의 코돈 하나를 따라갑니다. 네 개의 리보솜(ribosome)이 네 종류의 mRNA를 번역하며 그중 하나는 reference이고 나머지 세 종류는 같은 GAG 코돈에서 reference와 염기 하나씩 다릅니다. GAA는 여전히 글루탐산(glutamate)을 지정합니다(synonymous). GUG는 대신 발린(valine)을 지정하며(missense) 바로 이 변화가 겸상적혈구병(sickle cell disease)을 일으킵니다. UAG는 종결 코돈(stop codon)이므로 단백질이 완성되기 전에 사슬이 방출됩니다(nonsense). 세포 안에서 이처럼 조기 종결 코돈(premature stop codon)을 포함하는 mRNA는 대개 **nonsense-mediated decay**(NMD, 조기 종결 코돈을 포함한 mRNA를 인식하여 분해하는 기전)에 의해 분해됩니다.

### 핵심 정리

**1. Synonymous variant**(별칭 silent variant):
- 여러 코돈이 동일한 아미노산을 지정할 수 있기 때문에(codon redundancy, 유전 암호의 축퇴성) 코딩 영역 변화의 약 25%를 차지합니다.
- 대개 benign이지만 스플라이싱(splicing)이나 번역 효율(translation efficiency)에 영향을 줄 수 있습니다.

**2. Missense variant(가장 복잡한 유형)**:
- 아미노산의 성질과 위치에 따라 영향이 달라집니다.
- 보존적 아미노산 치환(conservative change, 비슷한 성질의 아미노산으로의 치환)은 대개 benign입니다(**그림8-5a**).
- 물리화학적 성질이 크게 다른 아미노산으로의 비보존적 치환(radical change, 전하성 ↔ 소수성 등)은 대개 유해합니다(**그림8-5a,b**).
- **과제**: 상당수가 **임상적 의의가 불확실한 variant**(variant of uncertain significance, VUS)로 남습니다.

![글루탐산, 아스파르트산, 발린의 곁사슬과 둥근 적혈구, 낫 모양 적혈구](../assets/figures/ch08_fig05_missense.png)

**그림 8-5. 보존적 missense 변화와 비보존적 missense 변화.** (a) 큰 동그라미는 단백질 사슬 속 아미노산이고 막대는 그 곁사슬입니다. 글루탐산과 아스파르트산은 모두 음전하를 띤 산성기로 끝나므로 둘 사이의 치환은 보존적 치환입니다. 발린은 전하가 없고 물을 밀어내므로 글루탐산이 발린으로 바뀌는 것은 비보존적 치환입니다. (b) β-글로빈(*HBB*)에 이 변화가 생기면 헤모글로빈 분자가 서로 붙어 긴 섬유를 이루고 적혈구가 낫 모양으로 휩니다.

**3. Loss-of-function(LoF)을 유발하는 대표적인 variant(nonsense와 frameshift)**:
- 두 유형 모두 정상보다 짧은 절단형 단백질(truncated protein)을 생성하거나 단백질이 생성되지 않게 할 수 있습니다.
- 유전자, 전사산물 구조, variant 위치에 따라 예외가 있으나 질환 관련 유전자에서는 병원성일 가능성이 높습니다.
- 조기 종결 코돈의 위치와 전사산물 구조에 따라 NMD(mRNA 분해)의 대상이 될 수 있습니다.

**4. In-frame indel**:
- 무엇이 어디에 추가되거나 제거되는지에 따라 영향이 달라집니다.
- 예시: 폐암의 *EGFR* deletion은 수용체를 과활성 상태로 만듭니다.

### Frameshift와 in-frame indel 비교

코딩 영역에서 indel의 길이가 3으로 나누어떨어지는지에 따라 변이 위치 이후의 해독틀이 유지되거나 바뀝니다. 해독틀이 바뀌면 조기 종결 코돈이 생성될 수 있습니다(**그림8-6**).

![염기 하나가 빠진 서열과 염기 세 개가 빠진 서열을 다시 코돈으로 읽은 모습](../assets/figures/ch08_fig06_reading_frame.png)

**그림 8-6. Deletion 뒤의 해독틀.** 굵은 테두리는 코돈이고 선은 각 염기가 옮겨 간 자리를 보여 줍니다. (a) 염기 하나가 빠지면(붉은 가위표) 그 뒤의 염기가 모두 한 자리씩 옮겨 갑니다(붉은 선). 아미노산 두 개가 잘못되고(노란색) TGA는 종결 코돈입니다. 뒤셴 근이영양증에는 frameshift로 생긴 사례가 많습니다. (b) 염기 세 개가 빠지면 그 뒤의 염기가 코돈 하나만큼 옮겨 갑니다(초록 선). 알라닌 하나만 없어집니다. 폐암의 *EGFR* deletion이 이 유형입니다.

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

## 더 복잡하고 덜 이해된 비코딩 영역 variant

### Splice-site variant: 절단과 이어붙이기의 손상

**배경**: 유전자는 제거되는 인트론(intron)과 남는 엑손(exon)으로 구성됩니다. 스플라이싱은 정확한 **canonical splice site**(전형적인 스플라이싱 경계 부위)에서 일어납니다(**그림8-7a**).
- 5′ splice site(공여 부위, donor): GT
- 3′ splice site(수용 부위, acceptor): AG

**Canonical splice-site variant(`GT` → `AT` 또는 `AG` → `AA`)**:
- 정상 스플라이싱을 심각하게 교란할 수 있습니다.
- 인트론이 남거나(intron retention) 엑손이 건너뛰어지거나(exon skipping) cryptic splice site(평소에는 거의 사용되지 않지만 특정 조건에서 스플라이싱 부위로 인식될 수 있는 서열)가 사용됩니다(**그림8-7b**).
- 대개 loss of function을 일으킵니다.

**예시**: *BRCA2* splice-site mutation → 기능하지 않는 단백질 → 유전성 유방암(hereditary breast cancer)

![엑손 세 개가 이어지는 유전자, 공여 부위가 바뀐 같은 유전자와 서로 다른 mRNA 세 가지](../assets/figures/ch08_fig07_splice_site.png)

**그림 8-7. 망가진 splice site.** (a) 인트론은 GT로 시작해 AG로 끝납니다. 점선은 어느 엑손의 끝이 서로 이어지는지 보여 줍니다. (b) 인트론 2의 공여 부위가 GT에서 AT로 바뀌었습니다(붉은 테두리). 엑손 2를 건너뛰거나 인트론 2 전체(노란색)가 mRNA에 남거나 인트론 안의 다른 GT를 써서 인트론 일부가 남을 수 있습니다. 유전자는 모식도이고 인트론은 줄여서 그렸습니다.

<iframe src="../assets/animations/broken-splice-site.html" title="인트론 2의 공여 부위가 GT에서 AT로 바뀐 전후의 스플라이싱" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![인트론 2의 공여 부위가 GT에서 AT로 바뀐 전후의 스플라이싱](../assets/animations/broken-splice-site.png)

</iframe>

이 애니메이션은 엑손 세 개로 이루어진 모식 유전자의 스플라이싱을 보여 줍니다. 정상 스플라이싱에서는 각 인트론의 5′ 말단(RNA에서는 GU, DNA에서는 GT)이 인트론의 3′ 말단 근처에 위치한 branch point의 아데노신(A)과 연결되어 올가미 모양의 구조(lariat)를 형성하면서 엑손들이 이어지고 인트론이 떨어져 나갑니다. 인트론 2의 GT가 AT로 바뀌면 그 공여 부위는 더 이상 작동하지 않습니다. 엑손 2가 건너뛰어지거나 인트론 2가 남거나 인트론 내부의 cryptic GU가 쓰일 수 있습니다. 실제 variant는 이러한 mRNA 중 하나를 만들거나 여러 종류가 섞인 형태로 만들 수 있습니다.

**Splice site 인접 variant(near-splice variant)**:
- Splice site에서 약 10–20 bp 이내에 위치합니다.
- 스플라이싱을 완전히 망가뜨리지 않고 약화시킬 수 있습니다.
- 영향을 예측하기 더 어렵습니다.

### 유전자 발현에 영향을 미치는 조절 영역 variant

조절 variant(regulatory variant)는 표적 유전자(target gene) 가까이 또는 멀리 놓인 다양한 비코딩 요소를 통해 작용합니다(**그림8-8**, **표8-5**).

![인핸서, 프로모터, 비번역 영역이 있는 유전자와 각 위치의 variant에 따라 달라지는 mRNA와 단백질의 양](../assets/figures/ch08_fig08_regulatory.png)

**그림 8-8. 단백질의 양을 바꾸는 variant.** (a) 붉은 핀은 variant입니다. 비번역 영역(UTR, 옅은 파란색)은 mRNA에 들어 있지만 번역되지 않습니다. 빗금 두 개는 100 kb 이상의 거리를 줄인 표시입니다. (b) *HBB* 프로모터의 일부 variant는 전사를 줄여 β-지중해빈혈을 일으킵니다. (c) 인핸서의 variant는 전사를 늘릴 수 있으며 암의 *MYC*가 그 예입니다. (d) 5′ UTR의 variant는 mRNA의 양이 그대로여도 번역을 줄일 수 있습니다. (e) 3′ UTR의 variant는 mRNA를 불안정하게 만들 수 있습니다(점선 조각). 양은 가상의 예이며 각 요소의 variant가 반대 방향으로 작용할 수도 있습니다.

**표 8-5. 유전적 variant의 영향을 받는 비코딩 조절 요소.**

| 요소 | 위치 | 영향 | 예시 |
|---------|----------|--------|---------|
| 프로모터(promoter) | 유전자 시작 부위 근처 | 전사 개시(transcription initiation)에 영향 | *HBB* 프로모터 → β-지중해빈혈(β-thalassemia) |
| 인핸서(enhancer) | 100 kb 이상 떨어진 위치 가능 | 유전자 발현 증가 | *MYC* 인핸서 → 암 |
| 5′ 비번역 영역(5′ untranslated region, 5′ UTR) | 개시 코돈 앞 | 번역 효율에 영향 | 다양한 사례 |
| 3′ 비번역 영역(3′ untranslated region, 3′ UTR) | 종결 코돈 뒤 | mRNA 안정성(mRNA stability), miRNA 결합에 영향 | *TP53* 3′ UTR → 암 위험 |

**과제**: 아미노산이 직접 바뀔 수 있는 코딩 영역 variant와 달리 조절 영역의 영향은 다음과 같은 특성을 보입니다.
- 조직 특이적입니다.
- 맥락 의존적입니다.
- 정량화하기 어렵습니다(어느 정도의 발현 변화가 임상적으로 중요한지 판단하기 어렵습니다).
- 멀리 떨어진 유전자와 연결하기 어렵습니다.

### Deep intronic variant와 유전자 간 variant

**대부분은 중립적**이지만 스플라이싱 경계에서 멀리 떨어진 인트론 내부의 deep intronic variant나 유전자 간 variant(intergenic variant)에도 예외가 존재합니다.
- Cryptic splice site 생성
- 숨겨진 조절 요소
- 장거리 염색질 상호작용(long-range chromatin interaction)

**핵심 요약**: 이러한 non-coding variant는 해석하기 가장 어렵고 활발한 연구 분야입니다.

---

## 임상 해석과 중요 variant 선별

Genome을 시퀀싱해 수백만 개의 variant를 찾았다면 체계적인 필터링 접근법이 필요합니다.

### 임상 필터링 파이프라인

순차적인 필터링 단계를 거쳐 전장 유전체에서 검출된 약 400만–500만 개(4–5 million)의 variant를 소수의 유력한 원인 후보로 좁혀 나갑니다(**그림8-9**).

![점점 짧아지는 막대 여섯 개와 막대 사이의 질문](../assets/figures/ch08_fig09_filters.png)

**그림 8-9. 수백만 개에서 몇 개로.** 막대는 남은 variant의 수이며 로그 척도입니다. 점선은 필터이고 각 필터는 오른쪽의 질문을 던집니다. 수는 대략적인 값이며 환자마다 다릅니다. 끝에 남은 variant(붉은색)가 유력한 원인입니다.

### 근거 통합 프레임워크

**병원성에 대한 강력한 근거**:
- ✓ 질환 관련 유전자의 nonsense 또는 frameshift variant
- ✓ 집단 데이터베이스에서 극히 드문 빈도(<0.01%) 또는 미검출
- ✓ 높은 gene constraint(특정 유형의 variant가 집단에서 기대치보다 적게 관찰되는 정도)를 보이는 유전자(loss-of-function intolerance 확률, probability of loss-of-function intolerance, pLI >0.9; 단 pLI는 유전자 수준 지표이므로 개별 variant의 병원성과 구별해 해석합니다)
- ✓ 가족 구성원에서 해당 variant의 유전 양상과 질환의 발생 양상이 함께 나타남(가족 내 분리 양상, co-segregation)
- ✓ 알려진 유전 양상과의 일치
- ✓ 기능 연구를 통한 영향 확인

**임상적 의의가 불확실한 variant(VUS)**:
- ? 관련 유전자의 missense variant
- ? 중간 수준의 빈도(0.1–1%)
- ? 상충하는 전산 예측(computational prediction) 결과
- ? 제한적인 가족 데이터
- ? 기존 보고가 없는 신규 variant

**Likely benign(병원성이 낮을 것으로 추정되는 variant)**:
- ✗ 집단에서 흔한 빈도(>1%)
- ✗ 비스플라이싱 영역의 synonymous variant
- ✗ 다수의 전산 예측에서 benign으로 예측됨
- ✗ 해당 질환의 표현형을 보이지 않는 건강한 개인에서 관찰

---

## 실전 사례: 신규 variant 해석

발달 지연이 있는 아동에서 WES로 *KMT2D* 유전자의 신규 variant가 검출된 상황을 가정해 봅시다. 임상 해석에서는 상호 보완적인 다섯 가지 근거를 순서대로 평가합니다.

- **집단 빈도**: 이 variant는 gnomAD에 등록된 수십만 명의 참조 집단에서 전혀 발견되지 않아 극도로 드물다는 점을 뒷받침합니다.
- **Variant의 분자적 영향(variant consequence)**: 이 DNA 변화는 조기 종결 코돈을 도입하며(nonsense variant) loss of function을 예측하게 합니다.
- **유전자 관련성과 gene constraint**: *KMT2D*는 아동의 표현형(phenotype)과 일치하는 확립된 가부키 증후군(Kabuki syndrome) 유전자이며 loss-of-function variant에 대한 극도로 낮은 허용도를 보입니다(pLI = 1.0).
- **유전 양상**: 부모 검사를 통해 이 variant가 질환이 없는 양쪽 부모에게는 없고 자녀에게서 *de novo*(부모에게서 물려받지 않고 새롭게 발생)로 발생했다는 사실이 확인되어 가부키 증후군의 상염색체 우성 유전(autosomal dominant inheritance) 양상과 부합합니다.
- **임상 데이터베이스와 문헌**: ClinVar에 등록된 정보와 기존 코호트(cohort) 연구 결과는 여러 *de novo* *KMT2D* loss-of-function variant가 가부키 증후군의 병원성 variant임을 뒷받침합니다.

이 다섯 가지 근거의 강도와 적용 조건을 종합적으로 평가하면 해당 variant는 병원성(pathogenic)으로 분류되며 환자의 표현형을 설명하는 분자 진단(molecular diagnosis)이 확립됩니다.

---

## WGS와 WES의 검출 범위 비교

WES와 WGS 중 무엇을 선택할지는 환자의 표현형을 설명할 가능성이 가장 높은 유전체 변이 유형에 따라 달라집니다(**표8-6**).

**표 8-6. 전장 유전체 시퀀싱과 전장 엑솜 시퀀싱으로 검출 가능한 variant 유형.**

| Variant 유형 | WGS | WES | 비고 |
|--------------|-----|-----|------|
| 코딩 영역 SNV/indel | 가능 | 가능 | 두 방법 모두 우수합니다 |
| Canonical splice site | 가능 | 가능 | WES는 엑손 경계를 포획합니다 |
| Deep intronic variant | 가능 | 대부분 어려움 | WES는 대부분의 인트론을 표적에 포함하지 않습니다 |
| 조절 영역(프로모터/인핸서) | 가능 | 대부분 어려움 | WES는 비코딩 영역 대부분을 놓칩니다 |
| Structural variant | 제한적 | 취약 | WES는 매우 취약하며 롱리드 WGS가 가장 좋습니다 |

임상 진단에서는 코딩 variant에 의한 멘델성 질환이 의심될 때 대개 WES부터 시작합니다. 단백질 코딩 엑손과 canonical splice site는 genome의 약 2%에 불과하지만 현재까지 잘 규명된 병원성 allele(특정 locus에서 관찰되는 서열 형태)의 대부분이 이 영역에서 발견되기 때문입니다. WES에서 원인을 찾지 못하거나 deep intronic variant, 조절 영역, 대규모 구조적 원인이 의심될 때는 WGS(이상적으로는 롱리드 시퀀싱 병행)를 통해 나머지 98%의 genome을 폭넓게 살펴볼 수 있습니다.

검출된 모든 variant는 결국 크기(SNV, indel 또는 structural variant), 유전체 내 위치, 예측된 분자적 영향, 그리고 집단 내 빈도가 만나는 지점에 놓입니다. Nonsense variant, frameshift variant, canonical splice-site variant와 같은 변화는 정상적인 단백질 생성을 방해하여 loss of function을 일으킬 수 있으며 synonymous variant는 대개 중립적이고 missense variant는 넓은 스펙트럼에 걸쳐 있어 집단 빈도, gene constraint, 가족 내 분리 양상, 기능적 근거가 모일 때까지 신규 변화가 임상적 의의가 불확실한 variant로 남는 경우가 많습니다. 어떤 종류의 variant가 존재하는지 알았으니 다음 질문이 떠오릅니다. 이 400만–500만 개의 차이는 어디에서 왔으며 부모에서 자녀로 어떻게 전달될까요? 바로 그 전달 이야기가 9장의 주제입니다.
