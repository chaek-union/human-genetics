# 24장. Allele과 집단에 관한 데이터 형식

처음에는 당연하게 지나치기 쉬운 질문이 있습니다. Genome을 어떻게 데이터로 바꿀 수 있을까요?

누군가의 DNA를 시퀀싱(sequencing)하면 각각 약 100–150 염기 길이의 서열 조각인 수십억 개의 숏리드를 얻게 됩니다. 이 read들을 조립(assembly)하고 reference genome(참조 유전체)에 정렬(alignment)해 비교해야 이 사람의 DNA가 참조 서열(reference sequence)과 어디에서 다른지 알아낼 수 있습니다. 단일 염기 다형성(single-nucleotide polymorphism, SNP), 작은 insertion과 deletion, 그리고 더 큰 variant까지 이 모든 차이를 찾아냈다면 이제 이를 어떻게 기록해야 할까요? 컴퓨터가 읽고 다른 과학자가 활용하며 데이터베이스가 검색할 수 있는 파일에 어떻게 저장해야 할까요?

그 해답이 바로 **Variant Call Format**(VCF)이라는 표준 파일 형식입니다. VCF는 유전적 변이를 기술하는 보편적인 언어입니다. 개인의 서열과 참조 서열 사이의 차이를 찾아내는 소프트웨어인 모든 variant caller가 VCF 파일을 출력합니다. 모든 유전 데이터베이스가 VCF 또는 밀접하게 관련된 형식으로 데이터를 저장합니다. Variant를 다루는 거의 모든 분석 도구가 입력으로 VCF를 요구합니다.

VCF에 대한 이해는 현대 유전체학의 필수 기반입니다. 실제 DNA 분자의 차이인 생물학적 변이를 전 세계에서 분석하고 비교하며 공유할 수 있는 구조화된 데이터로 바꾸는 다리가 바로 VCF이기 때문입니다.

---

## 시퀀싱에서 variant calling까지

DNA 시료에서 variant 목록에 이르는 과정은 여러 단계를 거칩니다. 먼저 DNA를 추출하고 Illumina 같은 기술로 시퀀싱해 원시 서열 조각인 수백만에서 수십억 개의 숏리드를 얻습니다(**그림24-1a**).

다음으로 이 read들을 **reference genome**에 정렬합니다. 인간의 경우 현재 표준 reference genome assembly(reference assembly)인 GRCh38을 주로 사용합니다. 정렬은 BWA나 Bowtie2 같은 소프트웨어를 사용해 각 read가 genome의 어느 위치에서 유래했는지 찾는 과정입니다. 그 결과물은 모든 read와 정렬 위치를 정렬된 형태로 담은 BAM 파일(또는 더 높은 압축률의 CRAM 파일)입니다.

이제 **variant calling** 단계입니다. 정렬된 read를 reference genome과 비교해 시료가 참조 서열과 다른 위치를 식별합니다. 참조 서열의 1번 염색체 12345번 위치에 "A"가 있는데 시료의 read들이 일관되게 "T"를 보인다면 A→T 치환(substitution)이라는 variant를 발견한 것입니다.

GATK, DeepVariant, FreeBayes 같은 variant calling 소프트웨어는 BAM 파일의 모든 위치를 훑으며 해당 위치를 덮는 read들을 살핀 뒤 이것이 실제 variant인지 판단합니다. 이때 read 품질(read quality), mapping quality(각 read가 올바른 위치에 정렬되었는지에 대한 신뢰도, MAPQ), 가닥 편향(strand bias) 등 여러 요소를 종합적으로 고려합니다. Read의 절반쯤이 참조 서열과 다른 염기를 지니면 그 사람은 두 allele을 하나씩 지닌 것입니다(**그림24-1b**). Variant caller의 출력이 바로 탐지된 모든 variant를 나열한 텍스트 파일인 VCF입니다.

![채혈관과 DNA 이중나선과 시퀀서와 많은 숏리드, 그 아래 한 위치에 쌓인 read 32개와 초록색 염기 16개와 붉은색 염기 16개](../assets/figures/ch24_fig01_reads.png)

**그림 24-1. 혈액 시료에서 genotype까지.** (a) 혈액에서 얻은 DNA를 조각내면 시퀀서가 조각들을 무작위 순서로 읽습니다. (b) Alice의 한 위치를 덮은 read 32개를 참조 서열 아래에 늘어놓았습니다. 절반은 참조 염기 A(초록색)를, 절반은 T(붉은색)를 지니므로 genotype은 0/1입니다. 회색 표시는 read 하나에서만 다른 염기로, 시퀀싱 오류일 가능성이 큽니다. 실제 read는 양쪽으로 훨씬 더 길게 이어집니다. Read는 시뮬레이션으로 만들었습니다.

---

## VCF 파일의 구조

VCF 파일은 개념적으로 놀라울 만큼 단순합니다. Variant 하나당 한 줄로 이루어진 일반 텍스트 파일입니다. 각 줄에는 variant의 위치, reference allele(참조 서열에 있는 allele), alternate allele(참조 서열과 다른 allele), 그리고 판정의 신뢰도가 기록됩니다.

### 핵심 열

**CHROM**은 어느 염색체인지를 알려 줍니다(chr1, chrX, chrM 등).

**POS**는 variant가 발생한 정확한 염기쌍 좌표(base pair coordinate)인 genome 위치입니다(1-기반 좌표계, 1-based coordinate system).

**ID**는 선택적 식별자입니다. dbSNP에 등록되어 있으면 rs12345678 같은 "rs" 번호가 붙고 새로운 variant라면 점(.)으로 표시합니다.

**REF**는 해당 위치에서 reference genome의 서열을 나타내는 reference allele입니다.

**ALT**는 reference allele과 다른 하나 이상의 alternate allele을 나타냅니다.

**QUAL**은 품질 점수(quality score)입니다. 숫자가 클수록 신뢰도가 높습니다. QUAL 30은 약 99.9%의 신뢰도, 10은 90%의 신뢰도를 뜻합니다.

**FILTER**는 variant가 품질 필터를 통과했는지 나타냅니다. "PASS"는 variant가 신뢰할 만함을 뜻하며 "LowQual"이나 "StrandBias" 같은 값은 잠재적 문제가 있음을 시사합니다.

**INFO**는 read 지지 수준(read support), allele 빈도, 기능적 주석(functional annotation) 등 variant에 관한 메타데이터를 담습니다. 세미콜론으로 구분된 key=value 쌍의 목록입니다.

**FORMAT**은 뒤에 이어지는 시료별 데이터의 구조를 정의하며 "GT:DP:AD"처럼 콜론으로 구분된 필드 이름 목록입니다.

**시료 열**(Sample columns)은 FORMAT 뒤에 나옵니다. 한 사람당 한 열씩 배정되므로 1,000명이면 1,000개의 열이 붙습니다. 각 열은 해당 variant 위치에서 그 개인의 genotype과 관련 지표를 제공합니다.

구체적인 예를 살펴봅시다.
```
chr1  1234567  rs12345  A  T  99.0  PASS  AC=3;AN=6;AF=0.5  GT:DP  0/1:32
```

이 한 줄은 다음을 뜻합니다. 1번 염색체 1,234,567번 위치에서 reference genome은 A이지만 T variant(rs12345)가 발견되었습니다. 신뢰도가 매우 높고(품질 99) 필터를 통과했습니다. 세 사람에 걸쳐 집계한 전체 allele 6개 중 alternate allele이 3개(빈도 50%)입니다. 여기에는 한 사람의 시료 열만 표시되어 있으며 이 사람의 genotype은 0/1(이형접합, heterozygous)이고 이 위치를 덮는 read는 32개입니다.

---

## INFO 필드: 집단 수준 통계량

INFO 필드는 집단 수준의 통계량이 저장되는 자리입니다.

**AC**(Allele Count, alternate allele copy 수)는 전체 시료에서 각 alternate allele copy가 몇 개 발견되었는지 알려 줍니다. 100명(인간은 이배체(diploid)이므로 상염색체 기준 전체 allele 200개)을 시퀀싱했는데 그중 10개가 alternate allele이라면 AC=10입니다.

**AN**(Allele Number, 판정된 전체 allele copy 수)은 이 위치에서 성공적으로 판정된 모든 allele의 copy 수입니다. 이상적으로는 2 × 시료 수와 같습니다. 일부 시료에서 특정 위치의 시퀀싱 품질이 낮으면 결측(missing, ./.)으로 표시되며 그만큼 AN이 줄어듭니다.

**AF**(Allele Frequency, alternate allele 빈도)는 단순히 AC ÷ AN으로 구하는 alternate allele의 비율입니다. AC=10이고 AN=200이면 AF=0.05(5%)입니다.

이 세 필드는 집단유전학(population genetics)의 기본입니다. Variant가 얼마나 흔한지 알려 주므로 해당 variant가 pathogenic(질환을 일으키는 병원성 variant)일 가능성이 큰지(질환 유전자의 rare variant인 경우가 많음), 아니면 benign(병원성이 없는 것으로 분류되는 variant)일 가능성이 큰지(흔한 variant인 경우가 많음) 판단하는 데 핵심적인 역할을 합니다.

---

## FORMAT 필드와 genotype

INFO 필드 다음에는 각 시료에 어떤 정보가 기록되는지 정의하는 FORMAT 필드가 옵니다. 가장 흔한 FORMAT 필드는 다음과 같습니다.

**GT**(Genotype)는 개인의 allele 조합으로 "/" (phasing되지 않은 상태, unphased) 또는 "|" (phasing된 상태, phased)로 구분된 숫자로 표기합니다. 숫자는 allele을 가리키며 0은 reference allele, 1은 첫 번째 alternate allele, 2는 두 번째 alternate allele(여러 개인 경우) 등을 뜻합니다.

### Genotype 코드

표준 unphased genotype 코드는 reference allele 동형접합(homozygous reference), 이형접합, alternate allele 동형접합(homozygous alternate), 결측 판정(missing call)을 구분합니다(**표24-1**).

**표 24-1. 표준 unphased VCF genotype(GT) 코드와 생물학적 의미.**

| Genotype | 유형 | Phasing 여부 | 의미 |
|----------|------|---------|---------|
| `0/0` | Reference allele 동형접합(Homozygous reference) | Unphased | 두 allele 모두 참조 서열과 일치함(variant 없음) |
| `0/1` | 이형접합(Heterozygous) | Unphased | Reference allele 1개와 alternate allele 1개를 각각 지님 |
| `1/0` | 이형접합(Heterozygous) | Unphased | 0/1과 동일함(phasing되지 않은 상태에서는 순서가 무관함) |
| `1/1` | Alternate allele 동형접합(Homozygous alternate) | Unphased | 두 allele 모두 variant를 지님 |
| `./.` | 결측(Missing) | Unphased | 대개 시퀀싱 coverage가 너무 낮거나 read 품질이 나빠 genotype을 판정할 수 없음 |

`0|1`, `0|0`, `1|1`처럼 세로 막대(|)로 표기된 genotype도 볼 수 있습니다. 구분 기호는 phasing(여러 위치의 allele이 어느 haplotype에 함께 존재하는지 결정하는 과정) 여부를 알려 줍니다.
- **/** (슬래시) = **phasing되지 않은 genotype**(unphased genotype). 어떤 allele들이 존재하는지는 알지만 어느 쪽이 어머니에게서 왔고 어느 쪽이 아버지에게서 왔는지는 알지 못합니다
- **|** (세로 막대) = **phasing된 genotype**(phased genotype). 어느 allele들이 같은 염색체 copy(haplotype)에 놓여 있는지(그리고 가족 정보 등이 있으면 어느 부모에게서 왔는지) 알고 있습니다(**그림24-2b**)

Alternate allele이 여러 개인 경우(예: REF=A, ALT=T,G)에는 0/2(reference allele과 두 번째 alternate allele), 1/2(첫 번째와 두 번째 alternate allele; **그림24-2a**), 2/2(두 allele 모두 두 번째 alternate allele) 같은 표기도 나타날 수 있습니다.

**DP**(Depth, read depth)는 이 시료에서 해당 위치를 덮은 시퀀싱 read가 몇 개인지 나타내는 read depth입니다. 일반적으로 값이 클수록 좋습니다. DP=5는 신뢰하기 어려울 수 있지만 DP=30 이상이면 훨씬 높은 신뢰도를 제공합니다.

**AD**(Allelic Depth, allele별 read 수)는 read depth를 allele별로 나누어 보여 줍니다. DP=30이고 AD=15,15라면 read 15개가 reference allele을, 나머지 15개가 alternate allele을 지지하여 두 allele을 지지하는 read 수가 균형을 이루므로 이형접합 genotype인 0/1에 부합합니다. AD=30,0이면 모든 read가 reference allele을 지지하며(0/0에 부합) AD=0,30이면 모두가 alternate allele을 지지합니다(1/1에 부합; **그림24-2c**).

![염기 A와 T와 G나 물음표가 있는 염색체 다섯 쌍, 두 가지 배열에 모두 들어맞는 genotype 한 쌍, read가 30개씩 쌓인 세 묶음](../assets/figures/ch24_fig02_genotypes.png)

**그림 24-2. Genotype 코드, phasing, allele별 read 수.** (a) 숫자는 염색체 두 copy에 놓인 allele을 하나씩 나타냅니다. 0은 참조 염기 A, 1은 첫 번째 alternate allele인 T, 2는 두 번째 alternate allele인 G입니다. 이 위치를 덮은 read가 너무 적으면 genotype은 결측(./.)입니다. (b) 두 위치에서 모두 0/1인 사람입니다. Phasing되지 않은 코드로는 어느 allele들이 같은 copy에 있는지 알 수 없습니다. Phasing된 코드에서는 세로 막대 앞의 숫자가 언제나 같은 copy(여기서는 파란색)를 가리키므로 알 수 있습니다. 첫 위치에서는 A가 reference allele, T가 alternate allele입니다. 둘째 위치에서는 C가 reference allele, G가 alternate allele입니다. (c) 한 위치를 덮은 read(막대)를 각 read가 지닌 염기에 따라 칠했습니다. A는 초록색, T는 붉은색입니다. AD는 reference allele과 alternate allele을 지닌 read의 수입니다. Read는 시뮬레이션으로 만들었습니다.

예시:
```
chr1  1003215  .  A  T  99  PASS  .  GT:DP:AD  0/1:32:16,16
```

이 시료는 이형접합(0/1)이며 총 32개의 read가 A reference allele(16개)과 T alternate allele(16개)에 고르게 나뉘어 있습니다. 이러한 균형 잡힌 비율은 이형접합 판정을 뒷받침합니다.

---

## 멀티 샘플 VCF: 집단 데이터

VCF의 진정한 힘은 여러 시료를 하나의 **멀티 샘플 VCF**(multi-sample VCF, msVCF)로 함께 분석할 때 발휘됩니다. 각 variant 위치가 한 행을 이루고 각 시료가 한 열을 이룹니다. INFO 필드는 집단 수준의 통계량을 요약하고 각 시료 열은 그 개인의 genotype을 기록합니다.

Alice, Bob, Carol 세 사람을 시퀀싱했다고 가정해 봅시다. 위치 chr1:1234567에서 참조 서열은 A이고 T variant가 발견되었습니다.

```
#CHROM  POS      ID       REF  ALT  QUAL  FILTER  INFO               FORMAT  Alice  Bob  Carol
chr1    1234567  rs12345  A    T    99    PASS    AC=3;AN=6;AF=0.5   GT      0/1    1/1  0/0
```

- Alice: **0/1**(이형접합) = A 하나, T 하나
- Bob: **1/1**(alternate allele 동형접합) = 두 allele 모두 T
- Carol: **0/0**(reference allele 동형접합) = 두 allele 모두 A

INFO 필드의 집단 통계량은 다음과 같습니다.
- **AC=3**: Alice가 T allele 1개, Bob이 T allele 2개, Carol이 0개를 기여합니다. 합계는 T allele 3개입니다
- **AN=6**: 세 사람 × 사람당 allele 2개 = 전체 allele 6개입니다
- **AF=0.5**: 3 ÷ 6 = allele 빈도 50%입니다

핵심은 **variant**와 **genotype**이 서로 다른 개념이라는 점입니다. **Variant**는 집단 내에 alternate allele이 존재하는 변이(그리고 그 variant 위치인 variant site, "일부 사람에게 이 위치에 T가 있음")를 뜻합니다. **Genotype**은 해당 위치에서 한 개인이 지닌 allele 조합("Alice는 A 하나와 T 하나를 지님")을 뜻합니다.

하나의 variant에 수많은 genotype이 대응합니다. Variant는 집단 수준이고 genotype은 개인 수준입니다(**그림24-3**).

![참조 서열을 확대한 1번 염색체, 염색체 쌍에 A와 T를 지닌 세 사람, 아래의 글 한 줄로 이어지는 화살표](../assets/figures/ch24_fig03_row.png)

**그림 24-3. 멀티 샘플 VCF의 한 행.** 본문에 나온 행입니다. 위치와 참조 염기는 reference genome에서 옵니다. Alternate allele은 사람들에게서 발견된 다른 염기이며 여기서는 T입니다. 앞쪽 열(파란색)은 variant를 설명합니다. INFO(노란색)는 염색체 copy 여섯 개를 모두 세며 그중 세 개가 T를 지닙니다. Genotype(초록색)은 한 사람에게 하나씩 있습니다. QUAL, FILTER, FORMAT 열은 그리지 않았습니다. 1번 염색체의 표시는 실제 위치이고 양옆의 염기는 가상입니다.

아래 애니메이션은 정렬된 read에서 이 한 행이 만들어지는 과정을 보여 줍니다. Variant caller가 Alice의 read에서 한 위치의 염기를 세어 0/1로 판정합니다. 같은 위치에서 Bob과 Carol의 read는 각각 1/1과 0/0으로 판정되며 각 사람이 같은 행에 한 열씩 추가됩니다. 그다음 세 사람의 genotype에서 AC, AN, AF가 집계됩니다. 이 read들은 시뮬레이션으로 생성되었습니다.

<iframe src="../assets/animations/reads-to-vcf.html" title="정렬된 read가 하나의 VCF 행과 세 사람의 genotype이 되는 과정" loading="lazy" style="display:block;width:100%;height:495px;margin:1.5em 0 1em;border:0">

![정렬된 read가 하나의 VCF 행과 세 사람의 genotype이 되는 과정](../assets/animations/reads-to-vcf.png)

</iframe>

---

## Joint genotyping: 완전한 데이터 구성

여러 시료를 분석할 때 각 시료에서 독립적으로 variant를 판정한 뒤 VCF를 합치는 방법도 생각해 볼 수 있습니다. 그러나 이렇게 하면 한 개인에게서는 alternate allele이 관찰되지만 다른 개인에게서는 reference allele만 관찰되는 위치가 일관되게 기록되지 않아 결측 데이터(missing data)가 생기고 allele 빈도가 부정확해지는 문제가 발생합니다.

**Joint genotyping**(여러 시료의 genotype을 함께 판정하는 과정)은 모든 시료의 정보를 함께 고려해 이 문제를 해결합니다. Variant caller가 모든 시료의 read(또는 시료별 gVCF 정보)를 한꺼번에 살피며 대다수가 reference allele 동형접합인 위치를 포함해 모든 위치에서 모든 시료의 genotype을 판정합니다.

출석 부르기에 비유해 봅시다. 이름을 하나씩 불러 "예"라고 답한 사람만 적으면 누가 결석했는지 알 수 없습니다. 반면 전체 명단을 두고 모든 사람 옆에 출석 또는 결석을 표시하면 완전한 정보를 얻게 됩니다.

Joint genotyping은 VCF의 모든 위치에 모든 시료의 genotype 항목이 빠짐없이 들어가도록 보장합니다. Alice가 0/1, Bob이 1/1, Carol이 0/0이라면 세 사람의 genotype이 모두 파일에 기록됩니다. 덕분에 AC와 AN을 계산할 때 완전한 데이터를 사용할 수 있습니다.

Joint genotyping이 없다면 Carol의 0/0 genotype이 기록되지 않아 allele 빈도 계산이 틀어질 수 있습니다. Joint genotyping을 거치면 Carol의 0/0이 명시적으로 남아 AF=0.5(전체 allele 6개 중 3개)를 정확히 계산할 수 있습니다.

아래 애니메이션은 같은 세 사람에게 두 위치를 더 추가합니다. 각 사람을 따로 판정하면 병합된 표에 빈칸이 남으며 빈칸만으로는 왜 비어 있는지 알 수 없습니다. Joint genotyping은 각 빈칸에 해당하는 위치의 read를 다시 확인합니다. 그 위치의 read가 참조 서열과 일치하면 0/0으로 판정하고 read가 전혀 없으면 ./.으로 표시해 AN에서 제외합니다. 이 read들은 시뮬레이션으로 생성되었습니다.

<iframe src="../assets/animations/joint-genotyping.html" title="Joint genotyping이 0/0과 결측 데이터를 구분하는 과정" loading="lazy" style="display:block;width:100%;height:493px;margin:1.5em 0 1em;border:0">

![Joint genotyping이 0/0과 결측 데이터를 구분하는 과정](../assets/animations/joint-genotyping.png)

</iframe>

Joint genotyping은 gnomAD, UK Biobank, All of Us 같은 집단 규모 시퀀싱 프로젝트의 표준 절차입니다.

---

## 저장 전략: 밀집 형식 대 희소 형식

시퀀싱 프로젝트가 수십만 개의 genome 규모로 커지면서 VCF 파일은 어마어마하게 거대해졌습니다. UK Biobank는 약 500,000명을 시퀀싱했습니다. 모든 사람에 대해 모든 variant 위치를 저장하면 수십억 개의 행 각각에 500,000개의 genotype 열이 붙게 되어 파일 크기가 감당하기 어려운 수준에 이릅니다.

그 genotype의 대다수는 reference allele 동형접합인 0/0입니다. 전체 variant의 대부분을 차지하는 rare variant의 경우 499,990명이 0/0이고 단 10명만 0/1 또는 1/1일 수 있습니다. "0/0" 항목을 499,990번 반복 저장하는 일은 막대한 낭비입니다.

### 밀집 VCF와 희소 VCF 비교

밀집(dense) VCF와 희소(sparse) VCF의 구조를 비교하면 바이오뱅크 규모에서 중복되는 reference allele 동형접합 항목을 생략하는 일이 왜 필수적인지 분명해집니다(**표24-2**).

**표 24-2. 코호트(cohort) 규모별 밀집 VCF와 희소 VCF 저장 전략 비교.**

| 항목 | 밀집 VCF(Dense VCF) | 희소 VCF(Sparse VCF) |
|---------|-----------|------------|
| **저장 방식** | 모든 위치에서 모든 시료의 genotype을 빠짐없이 저장 | Non-reference genotype(reference allele과 다른 allele을 하나 이상 포함하는 genotype: 0/1, 1/1 등)만 저장 |
| **0/0 genotype** | 명시적으로 기록함 | 생략함(결측 genotype을 별도로 표시한 경우에만 0/0으로 해석) |
| **파일 크기** | 매우 크며 시료 수에 대해 초선형(superlinear)으로 증가 | 훨씬 작고 효율적인 저장 |
| **적합한 규모** | 소규모 프로젝트(수십~수백 시료) | 대규모 프로젝트(수천~수백만 시료) |
| **집단 통계량** | INFO 필드에 저장 | INFO 필드에 저장 |
| **예시** | 500,000명 코호트의 rare variant = genotype 항목 500,000개 | 500,000명 코호트의 rare variant = genotype 항목 ~10–100개 |
| **중복성** | 높음(rare variant에서 대부분이 0/0 항목) | 낮음(해당 variant를 지닌 개인의 genotype만 기록) |
| **계산 자원 측면의 실현 가능성(computational feasibility)** | 바이오뱅크 규모에서 비현실적 | 대규모 유전체 분석을 가능하게 함 |

희소 형식은 파일 크기를 획기적으로 줄여 줍니다. 500,000명 중 10명에게만 존재하는 variant는 500,000개가 아니라 단 10개의 genotype 항목만 저장하면 됩니다(**그림24-4a**). 집단 통계량(AC, AN, AF)은 여전히 INFO 필드에 저장되므로 각 위치의 요약 정보는 그대로 유지됩니다.

하지만 여기에는 함정이 하나 있습니다. 파일이 0/0과 ./.을 둘 다 단순히 생략해 버리면 참조 서열과 일치하는 사람과 데이터가 없는 사람을 구분할 수 없고 0/0 시료의 read depth 정보도 사라집니다. 실용적인 희소 형식들은 **참조 블록**(reference block)으로 이 문제를 해결합니다. 각 블록은 해당 개인의 genome에서 read coverage가 확보되고 reference allele과 일치하는 것으로 판정된 연속 구간을 read depth 및 품질 정보와 함께 기록합니다(**그림24-4b**; [Poterba et al. 2024, Bioinformatics](https://doi.org/10.1093/bioinformatics/btae746)).

참조 블록은 **genomic VCF**(gVCF)에서 나옵니다. GATK의 HaplotypeCaller는 한 사람당 하나의 gVCF를 출력할 수 있으며 여기에는 variant 위치와 variant가 없는 위치들의 구간(non-variant sites) 블록이 함께 담깁니다. 이렇게 만든 gVCF들을 모아 [GenotypeGVCFs](https://github.com/broadinstitute/gatk/blob/master/src/main/java/org/broadinstitute/hellbender/tools/walkers/GenotypeGVCFs.java)에 전달하면 joint genotyping이 완료된 VCF가 출력됩니다. 이 최종 파일은 일반적인 밀집 VCF입니다. [BCFtools](https://samtools.github.io/bcftools/bcftools.html) 역시 gVCF 블록을 작성하고 병합할 수 있습니다. 대규모 코호트에서는 Sparse Project VCF(spVCF)나 Hail의 VDS 같은 형식이 희소 저장을 담당합니다. 예를 들어 gnomAD v3는 [희소 Hail Matrix Table](https://gnomad.broadinstitute.org/news/2020-10-gnomad-v3-1-new-content-methods-annotations-and-data-availability/)에 저장되었습니다. 이러한 형식 덕분에 대규모 유전체 분석을 현실적인 계산 자원으로 수행할 수 있게 되었습니다.

![큰 네모와 작은 네모 열 개로 확대한 아주 작은 점, 회색 블록과 붉은 표시와 빈 구간이 있는 가로줄 세 개](../assets/figures/ch24_fig04_sparse.png)

**그림 24-4. 희소 형식의 genotype 저장.** (a) 넓이는 실제 비율입니다. 큰 네모가 genotype 500,000개이고 확대선 끝의 붉은 점이 참조 서열과 다른 10개입니다. (b) 세 사람의 genome 한 구간입니다. 회색 블록은 read가 덮었고 참조 서열과 일치하는 구간이며 블록마다 read depth를 저장합니다. 붉은 표시는 그 사람에게 variant가 있는 위치입니다. 노란 세로줄은 세 variant 위치입니다. 노란 세로줄이 붉은 표시 없이 회색 블록을 지나는 곳의 genotype은 0/0입니다. Bob은 둘째 위치에 read가 없으므로(점선) genotype이 결측(./.)입니다. Read depth는 가상의 값입니다.

---

## VCF의 미래: 대규모 유전체 시대의 확장성

유전적 변이 데이터의 폭발적인 증가는 VCF에 전례 없는 과제를 안겨 주었습니다. 유럽의 1+ Million Genomes 이니셔티브, 미국의 All of Us 연구 프로그램, Australian Genomics 같은 국가 프로젝트들이 수백만 명의 데이터를 생산하고 있습니다. 데이터가 이처럼 급증함에 따라 유전적 변이를 표현하는 방식도 함께 확장되어야 합니다.

### 확장성의 과제

VCF는 근본적인 확장성(scalability) 문제에 직면해 있습니다. 멀티 샘플 VCF에 새로운 시료를 추가하면 새로 관찰된 variant를 위한 행을 추가해야 할 뿐 아니라 새 variant 행에 기존 시료들의 genotype을 채우고 기존 variant 행에도 새 시료들의 genotype을 반영해 갱신해야 합니다. 이러한 갱신은 다른 모든 시료에 대해 저장해야 하는 데이터양을 부풀려 파일 크기가 시료 수에 단순 비례하는 선형 속도를 넘어 초선형으로 커지게 만듭니다.

아래 애니메이션은 시뮬레이션된 사람들을 밀집 파일과 희소 파일에 한 명씩 추가합니다. 새 사람이 들어올 때마다 열 하나와 처음 보는 variant 몇 행이 추가됩니다. 밀집 파일은 새로 생긴 모든 행에 기존 사람 전원의 0/0을 채워 넣어야 하므로 가로와 세로 두 방향으로 동시에 커집니다. 반면 희소 파일은 참조 서열과 다른 genotype만 기록합니다.

<iframe src="../assets/animations/dense-sparse.html" title="시료가 추가될 때 밀집 VCF와 희소 VCF 파일이 커지는 방식" loading="lazy" style="display:block;width:100%;height:491px;margin:1.5em 0 1em;border:0">

![시료가 추가될 때 밀집 VCF와 희소 VCF 파일이 커지는 방식](../assets/animations/dense-sparse.png)

</iframe>

예를 들어 gnomAD(Genome Aggregation Database)의 데이터를 VCF로 내보내면 페타바이트 규모에 이릅니다. gnomAD의 규모가 두 배로 커지면 VCF 형식으로 내보내고 교환하는 일은 사실상 불가능해집니다. 단순한 불편을 넘어 페타바이트 규모의 데이터 교환은 분석 파이프라인을 늦추고 저장 및 전송 비용을 크게 끌어올립니다.

### GA4GH의 확장 전략

국제 유전체 보건 연맹(Global Alliance for Genomics and Health, GA4GH)은 대규모 유전체학 작업반(Large-Scale Genomics Work Stream)을 통해 VCF 표준을 관리합니다. 2019년에 구성된 Future of VCF 워킹 그룹은 매달 회의를 열어 VCF 확장성 과제를 논의하고 이를 해결하기 위해 개발된 여러 접근법을 검토합니다. 이 그룹의 주된 목표는 확장 해법을 평가하고 표준 권고안을 마련하며 증가하는 데이터 크기와 복잡성에 발맞추어 VCF가 계속 발전하도록 보장하는 것입니다.

VCF의 확장은 특정 genome 구간의 변이 데이터를 내려받는 htsget, 유전적 variant를 질의하는 Beacon, 시퀀싱 read 데이터를 표현하는 CRAM/SAM/BAM 파일 형식 등 다른 GA4GH 표준과의 상호운용성(interoperability)을 유지하는 데에도 중요합니다.

### 세 가지 확장 접근법

현재 논의되는 확장 해법은 서로 연관된 세 가지 접근법으로 크게 나눌 수 있습니다.

**첫째: VCF 명세 개선**으로 시료 수에 대해 선형(linear) 또는 선형보다 느리게 증가하도록(sublinear) 만드는 방식입니다. 대표적인 예는 다음과 같습니다.
- Sparse Allele Vectors(SAV): 매우 큰 규모의 genotype과 haplotype dosage(특정 haplotype의 copy 수 또는 그 기대값)를 저장하는 형식으로 파일 크기가 작고 빠른 연관 분석(association analysis)에 최적화되어 있습니다
- Scalable Variant Call Representation(SVCR): 참조 블록 압축을 활용해 시료 수에 비례하는 선형 확장을 보장하는 형식입니다
- Sparse Project VCF(spVCF): 엔트로피가 높은(high-entropy) 품질 관리 정보(quality control information)를 선택적으로 축소하고 reference genotype으로 판정되는 구간의 coverage 정보를 런렝스 부호화(run-length encoding)하는 방식으로 작동합니다

이 해법은 구현이 비교적 쉬워 빠르게 보급될 수 있지만 커뮤니티가 하나의 채택 방식에 뜻을 모으느냐에 달려 있습니다.

**둘째: 새로운 이진 파일 형식**(binary file format)을 설계해 대규모 데이터셋과 다양한 질의 연산(예: 한 시료의 모든 데이터 조회, 또는 모든 시료에서 특정 구간 조회)을 지원하는 방식입니다. SAV는 VCF의 이진 형식인 BCF의 확장입니다. 이 접근법은 여러 커뮤니티 라이브러리가 지원을 구현해야 하므로 널리 채택되기까지 어려움이 따를 수 있습니다.

**셋째: API 기반 해법**으로 데이터를 가져오는 프로토콜과 반환되는 데이터 형식을 규정하며 어떤 VCF 형식이든 뒷받침할 수 있습니다. VCF 명세 개선과 VCF와 상호작용하는 프로토콜 개발을 병행하는 혼합 접근법으로 향후 가장 유망한 방향으로 평가됩니다.

### VCF 확장의 중요성

VCF 확장 해법의 성공적인 도입은 과학계 전체에 매우 중요합니다. 이러한 해법이 자리 잡아야 대규모 집단 기반 유전체 및 보건 데이터셋을 재활용할 수 있습니다. 여러 연구의 데이터를 결합해 statistical power(실제 연관을 검출할 통계적 능력)를 높이는 가상 코호트(virtual cohort) 기법은 VCF 확장 해법의 혜택을 특히 크게 입게 됩니다(**그림24-5**). 이는 오랜 기간 수행된 여러 연구에서 수집한 소규모 집단에 의존해야 하는 희귀 질환 연구에서 더욱 중요합니다.

![A와 T에 관해 묻는 사람, 데이터베이스 세 개로 향하는 화살표와 몇 명만 붉은 작은 사람들, 붉은 사람 아홉 명이 있는 원](../assets/figures/ch24_fig05_cohort.png)

**그림 24-5. 여러 연구를 묶은 가상 코호트.** 연구자가 데이터베이스 세 곳에 같은 질문을 보냅니다. 이 variant를 지닌 사람은 누구일까요? 프로토콜이 같으면 각 데이터베이스는 조건에 맞는 데이터만 돌려주고 전체 파일은 제자리에 둡니다. 연구마다 variant가 없는 사람(회색)은 많지만 보유자(붉은색)는 몇 명뿐입니다. 모두 합치면 아홉 명이 되어 statistical power가 높아집니다. 수는 가상입니다.

GA4GH Future of VCF 워킹 그룹은 연구자와 데이터 서비스 제공자가 직면한 확장성 과제를 함께 해결하는 이상적인 협력 틀을 제공하며 각자 고립되어 남았을 아이디어와 경험을 교류하는 독보적인 장을 열고 있습니다.

---

## VCF의 의의와 정리

VCF는 현대 집단유전체학(population genomics)의 상호운용성을 가능하게 하는 공통 데이터 구조입니다. VCF가 생기기 전에는 연구실과 도구마다 variant를 제각각 표현해 연구 간 비교가 번거롭고 재현성(reproducibility)을 확보하기 어려웠습니다. 정렬된 read를 표준화된 행으로 변환하여 각 행마다 variant 위치 좌표(`CHROM`, `POS`, `ID`, `REF`, `ALT`, `QUAL`, `FILTER`), 집단 수준 `INFO` 요약(`AC`, `AN`, `AF`), 시료별 `FORMAT` 지표(`GT`, `DP`, `AD`)를 짝지음으로써 VCF는 개인의 genotype(`0/0`, `0/1`, `1/1`, `./.`, phasing되지 않은 `/` 또는 phasing된 `|`)과 집단 수준 variant 기록을 명확히 구분합니다. 여기에 확인된 reference allele 동형접합 판정(`0/0`)과 read가 없는 결측 위치(`./.`)를 구분해 주는 joint genotyping이 결합되면 코호트 규모와 무관하게 정확한 전체 allele copy 수와 allele 빈도를 산출할 수 있습니다.

gnomAD와 ClinVar 같은 데이터베이스는 전 세계에 수백만 개의 variant를 VCF로 배포하고 임상 검사실은 진단 판정을 VCF로 보고하며 거의 모든 전장 유전체 연관 분석(genome-wide association study, GWAS) 도구와 variant 주석(variant annotation) 도구가 VCF를 직접 입력으로 받습니다. 바이오뱅크가 수십만 개에서 수백만 개의 genome으로 확장되면서 중복되는 `0/0` 항목 때문에 밀집 멀티 샘플 VCF가 초선형으로 커지자 참조 블록 기반 희소 표현(gVCF, SVCR, spVCF, Hail VDS), 압축 이진 벡터(SAV), GA4GH API 프로토콜이 대규모에서도 정확한 variant 및 coverage 요약을 보존해 줍니다. 단일 A→T 치환을 기록하든 100만 genome 규모의 바이오뱅크를 저장하든 VCF는 인간의 유전적 다양성을 **0/0**, **0/1**, **1/1**이라는 간결한 디지털 언어로 옮겨 주며 집단 내 유전적 변이를 목록화하는 작업을 넘어 생물학적 기전(biological mechanism)을 실험적으로 검증하는 5부로 나아갈 준비를 갖추어 줍니다.

