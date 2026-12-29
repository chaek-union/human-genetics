# 10장. 인간 질환에서의 우성 allele

유전학에서 "우성 allele(dominant allele)"이라는 말을 들으면 한 allele의 표현형이 다른 allele의 표현형을 가리는 멘델의 완두콩 실험이 먼저 떠오를 수 있습니다. 의학유전학에서 우성은 이보다 더 구체적인 의미를 지닙니다. 다른 카피가 완전히 정상이더라도 **유전자 카피 하나에 생긴 mutation만으로도 질환이 발생할 수 있다**는 뜻입니다. 이는 표현형(phenotype)이 나타나려면 두 카피 모두에 mutation이 있어야 하는 열성 질환(recessive disease)과 대조됩니다.

손상된 카피 하나가 왜 이토록 큰 영향을 미칠까요? 대개 그 mutation이 정상 카피 하나만으로는 완전히 보완할 수 없는 방식으로 유전자 기능을 교란하기 때문입니다. **전장 엑솜 시퀀싱**(whole-exome sequencing, WES)과 표적 시퀀싱(targeted sequencing) 덕분에 단백질 코딩 영역(protein-coding region) 또는 특정 비코딩 영역(non-coding region)에서 질환을 일으키는 rare variant를 탐색해 이러한 우성 allele을 훨씬 쉽게 찾을 수 있게 되었습니다.

이 장에서는 정상보다 짧은 단백질 산물의 생성을 유발하거나 단백질 합성을 조기에 종결시키는 **protein-truncating variant**(PTV)와 아미노산 하나를 다른 아미노산으로 바꾸는 **missense variant**라는 두 가지 주요 mutation 유형을 중심으로 우성 allele이 질환을 일으키는 원리를 살펴봅니다. 가부키 증후군, 자폐, 발작, 선천성 심장 질환, 그리고 소핵 RNA 유전자 mutation으로 발생하는 신경발달장애의 실제 사례를 다룹니다. 각 사례는 시퀀싱에 정교한 rare variant 필터링과 유해성 예측을 결합해 우성 allele과 질환을 어떻게 연결하는지 보여 줍니다.

---

## 우성 allele의 분자 기전

그렇다면 **이형접합**(heterozygous) genotype(변이 allele 하나와 정상 allele 하나)에서 단 하나의 변이 allele은 어떻게 질환을 일으킬까요? 크게 두 가지 기전이 작용합니다.

**Protein-truncating variant(PTV)**: 정상보다 짧은 단백질 산물의 생성을 유발하거나 mRNA 분해로 이어질 수 있는 mutation입니다. **Nonsense mutation**은 유전 암호에 조기 종결 신호(premature termination signal)를 도입하고 **frameshift mutation**은 해독틀(reading frame)을 이동시켜 mutation 하류의 코돈 배열과 그에 따라 번역되는 아미노산 서열을 변화시킵니다. 두 유형 모두 조기 종결 코돈을 유발해 mRNA가 분해되거나 정상보다 짧고 대개 기능을 상실한 단백질이 생성되도록 만듭니다. 그 결과 흔히 **haploinsufficiency**(이배체에서 정상 기능 allele이 하나만 남아 유전자 산물 양이 부족한 상태, **그림10-1b**)가 발생하여 정상 카피 하나만으로는 세포 기능을 원활히 유지할 만큼 충분한 단백질을 만들지 못합니다. 발달 유전자를 떠올려 보십시오. 그 산물이 충분하지 않으면 배아 발달의 핵심 과정이 어긋나 선천성 기형으로 이어질 수 있습니다.

**Missense variant**: 단백질에서 아미노산 하나를 다른 아미노산으로 치환합니다. 치환 위치와 바뀌는 아미노산 종류에 따라 매우 큰 영향이 나타날 수 있습니다. 일부 missense mutation은 단백질의 기존 기능을 과도하게 증가시키거나 새롭고 해로운 기능을 획득하게 하는 **gain-of-function**(GoF) 기전으로 작용합니다(**그림10-1d**). 다른 경우에는 결함이 있는 변이 유전자 산물이 정상 유전자 산물의 기능까지 방해해 전체 기능을 저해하는 **dominant-negative 효과**를 일으킵니다(**그림10-1c**). 예를 들어 이온 채널 유전자의 missense mutation은 채널이 제대로 열리고 닫히는 능력을 망가뜨려 신경세포의 신호전달을 교란하고 신경학적 문제를 유발할 수 있습니다.

이러한 기전은 우성 allele이 왜 말 그대로 우성으로 작용하는지 설명해 줍니다. 변이 allele 하나가 정상 allele의 기능을 압도하여 배아 발달부터 뇌 기능, 심장 형성에 이르기까지 폭넓은 과정에 영향을 미칩니다. 이제 구체적인 질환에서 이 원리가 어떻게 나타나는지 살펴보겠습니다.

![정상 세포와 세 가지 변화가 있는 세포에서 두 유전자 copy가 만드는 단백질 쌍과 활성 막대](../assets/figures/ch10_fig01_mechanisms.png)

**그림 10-1. 바뀐 copy 하나가 질환을 일으키는 세 가지 방식.** 이 가상의 예에서 단백질은 둘씩 짝을 지어야만 일합니다. 파란색은 온전한 copy에서, 붉은색은 바뀐 copy에서 온 것입니다. 점선은 정상 활성입니다. (a) 온전한 copy 두 개가 정상 양을 만듭니다. (b) Haploinsufficiency: 종결 코돈(정지 표지) 때문에 단백질이 절반만 남습니다. (c) Dominant-negative 효과: 바뀐 단백질이 정상 단백질과 짝을 지으며 바뀐 단백질이 든 쌍은 일하지 못합니다(가위표). 짝이 무작위로 만난다면 네 쌍 중 하나만 온전합니다. (d) Gain-of-function: 바뀐 단백질의 활성이 지나치게 큽니다.

---

## 가부키 증후군: *KMT2D*의 PTV

가부키 증후군(Kabuki syndrome)은 PTV가 실제로 어떻게 작용하는지 잘 보여 주는 발달 장애입니다. 유전적 수준에서 무엇이 잘못되었는지 밝히기 위해 **WES**가 활용되었으며 그 결과 *KMT2D* 유전자(구 명칭 *MLL2*)의 mutation이 원인이며 이 mutation들이 우성 allele로 작용한다는 사실이 밝혀졌습니다([Ng et al. 2010, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2930028/)).

### WES를 통한 *KMT2D* mutation 발굴

연구는 서로 혈연관계가 없는 가부키 증후군 환자 열 명으로 시작했습니다. WES를 이용해 이들 genome의 모든 단백질 코딩 영역을 시퀀싱했습니다. 이 영역은 전체 genome의 약 1–2%에 불과하지만 질환 유발 mutation의 상당수가 숨어 있는 곳입니다.

질환 유발 variant를 좁히기 위해 **allele 빈도 필터링**(allele frequency filtering)을 적용해 dbSNP129나 1000 Genomes Project에 이미 등재되었거나 대조군 exome에서 관찰된 variant는 모두 제외했습니다. 심각한 발달 장애를 일으키는 variant라면 일반 집단에서 흔할 리 없다는 논리였습니다. 그러나 필터링만으로는 충분하지 않았습니다. 열 명 모두에서 새로운 variant가 발견된 유일한 유전자는 매우 길어 위양성(false positive)일 가능성이 높은 *MUC16*뿐이었습니다. 돌파구는 가부키 증후군의 특징이 얼마나 전형적인지에 따라 환자를 순위화하고 nonsense, frameshift 등 loss-of-function variant만 남기는 전략에서 나왔습니다. 그러자 *KMT2D*가 뚜렷하게 드러났고 열 명의 exome 중 일곱 명에서 nonsense 또는 frameshift mutation이 확인되었습니다. 이어 생어 시퀀싱(Sanger sequencing)으로 두 명에게서 mutation을 추가로 찾아 열 명 중 아홉 명에서 원인을 규명했습니다(**그림10-2a**).

이 결과가 우연이 아님을 확인하기 위해 가부키 증후군 환자 43명의 *KMT2D*를 추가로 시퀀싱했고 그중 26명에서 mutation을 발견했습니다(**그림10-2b**). 이는 *KMT2D*가 이 질환의 핵심 원인 유전자임을 입증하는 설득력 있는 근거입니다.

![세 줄로 그린 환자 열 명, 추가 환자 43명, mutation 32개를 나타낸 네모, 작은 가계도](../assets/figures/ch10_fig02_finding_kmt2d.png)

**그림 10-2. 가부키 증후군의 유전자를 찾은 과정.** (a) 사람 모양 하나는 환자 열 명 중 한 명입니다. 열 명 모두 매우 긴 유전자 *MUC16*에 새 variant가 있었지만(노란색) 위양성일 가능성이 높았습니다. 일곱 명은 *KMT2D*에 PTV가 있었고(붉은색) 생어 시퀀싱으로 두 명에게서 mutation을 더 찾았습니다(점선 테두리). (b) 추가 환자 43명 중 26명에게 mutation이 있었습니다. (c) 네모 하나는 첫 연구의 mutation 32개 중 하나입니다. 붉은색은 nonsense, 노란색은 작은 insertion이나 deletion, 초록색은 아미노산 변화입니다. (d) 붉은색은 mutation을 지닌 사람입니다. 부모를 모두 검사할 수 있었던 자녀 열두 명에서는 모두 새로 생긴 것이었고 다른 두 가계에서는 질환이 있는 부모에게서 왔습니다. 어느 부모를 붉게 칠했는지에는 뜻이 없습니다. 자료: Ng et al. (2010).

발견된 mutation의 유형은 무엇이었을까요? 대부분 PTV에 해당하는 **nonsense** 및 **frameshift** mutation이었습니다. Nonsense mutation은 "계속 번역하라"는 신호를 "여기서 멈추라"는 신호로 바꾸고 frameshift는 세 염기 단위의 해독틀을 이동시켜 mutation 하류의 코돈 배열과 아미노산 서열을 변화시킵니다. 두 경우 모두 *KMT2D*가 정상적으로 코딩하는 전장 히스톤 메틸전달효소(histone methyltransferase) 대신 정상보다 짧아 기능을 상실한 단백질이 생성되거나 mRNA가 분해됩니다.

*KMT2D*의 54개 엑손에 걸쳐 이 32개의 mutation을 배치해 보면 20개의 nonsense mutation, 7개의 작은 insertion 또는 deletion, 5개의 아미노산 치환(amino acid substitution)이 기능 도메인(functional domain) 전반에 분포합니다(**그림10-2c**, [Ng et al. 2010, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2930028/), 그림 1). 대부분은 단백질의 C-말단에 있는 SET 도메인보다 앞쪽에 분포합니다. SET 도메인은 효소의 메틸화 활성에 필수적입니다. 그 지점에 도달하기 전에 번역이 조기에 종결되면 효소 기능이 사라집니다.

흥미롭게도 부모 양쪽의 DNA를 모두 확보할 수 있었던 열두 사례 전부에서 mutation은 *de novo*였습니다. 즉 부모 어느 쪽에도 존재하지 않고 환자에게서 새로 발생한 것입니다(**그림10-2d**). 다른 두 가계에서는 질환이 있는 부모로부터 자녀에게 mutation이 전달되었습니다. 두 양상 모두 우성 질환에 잘 부합합니다. 변이 카피 하나만으로도 질환이 발생할 수 있기 때문입니다.

### 질환 유발 기전

여기서 작용하는 기전은 **haploinsufficiency**입니다. *KMT2D*는 DNA가 감겨 있는 히스톤 단백질에 메틸기를 붙이는 효소인 히스톤 메틸전달효소를 코딩합니다. 이러한 변형은 조광 스위치가 빛의 세기를 조절하듯 유전자 발현 수준을 조절하여 발달 과정에서 어떤 유전자가 발현될지 제어하는 데 기여합니다.

*KMT2D* 카피 하나에 PTV가 생기면 기능적 효소의 양을 약 절반 잃게 됩니다. 겉보기에는 그리 치명적이지 않아 보일 수 있지만 발달 과정은 유전자 용량(gene dosage)에 극도로 민감합니다. 정상 카피 하나만으로는 정상적인 유전자 발현 양상(gene expression pattern)을 유지할 만큼 충분한 효소를 만들지 못합니다. 그 결과 가부키 증후군의 특징인 얼굴, 골격, 심장, 뇌의 발달 이상이 나타납니다.

KMT2D 단백질 전체에 걸쳐 배치해 보면([Ng et al. 2010, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC2930028/), 그림 1) 대부분의 PTV가 SET 도메인 이전에 위치하므로 조기 종결된 단백질에는 메틸화를 수행하는 핵심 부위가 빠져 있습니다. 세포가 변이 allele로부터 단백질을 생성하더라도 기능을 수행하지 못합니다. 결국 기능을 수행하는 allele 하나의 산물만 남게 되며 그것만으로는 부족합니다(**그림10-3**).

![실제 비율로 그린 온전한 단백질과 짧아진 단백질, 표지가 많은 뉴클레오솜 줄과 적은 뉴클레오솜 줄](../assets/figures/ch10_fig03_set_domain.png)

**그림 10-3. 짧아진 KMT2D 단백질이 일하지 못하는 이유.** (a) 메틸기를 붙이는 SET 도메인(붉은색)은 단백질의 맨 끝에 있습니다. Nonsense mutation p.Lys4527*(원래 논문의 K4527X)는 그 앞에서 단백질을 끝내며(정지 표지) 점선 부분은 만들어지지 않습니다. 파란색과 보라색 상자는 다른 도메인입니다. 길이는 실제 비율입니다. (b) 일하는 copy가 두 개이면 많은 히스톤 꼬리에 메틸 표지가 붙습니다. (c) 일하는 copy가 하나이면 효소가 절반이고 표지가 붙은 꼬리도 줄어듭니다. 효소와 표지의 수는 이해를 돕기 위한 예시입니다.

<iframe src="../assets/animations/kmt2d-set-domain.html" title="조기 종결된 KMT2D 단백질이 히스톤을 메틸화하지 못하는 이유" loading="lazy" style="display:block;width:100%;height:593px;margin:1.5em 0 1em;border:0">

![조기 종결된 KMT2D 단백질이 히스톤을 메틸화하지 못하는 이유](../assets/animations/kmt2d-set-domain.png)

</iframe>

이 애니메이션은 연구에서 한 가계의 질환이 있는 부모로부터 자녀에게 전달된 nonsense mutation인 K4527X를 따라갑니다. 단백질 길이와 도메인 위치는 실제 비율에 맞춰 그렸습니다. 리보솜은 총 5,537개 코돈 중 4,527번째 코돈에서 번역을 멈추고 SET 도메인은 약 5,400번째 코돈 부근에서야 시작되므로 조기 종결된 단백질이 분해되지 않고 남더라도 히스톤을 메틸화할 수 없습니다. 그림 속 효소 수와 표지된 히스톤 꼬리 수는 개념 이해를 돕기 위한 예시입니다.

이는 교과서적인 우성 유전(dominant inheritance)입니다. 변이 카피 하나만으로도 질환이 발생할 수 있습니다. *De novo* mutation의 비율이 높다는 점은 왜 대부분의 사례가 산발성 사례(sporadic case)로 나타나는지(부모에게는 질환이 나타나지 않지만 자녀에게 질환이 발생)를 설명합니다. 유전되는 경우에는 질환이 있는 부모로부터 전달되어 우성 양상을 다시 확인해 줍니다. WES에 세심한 필터링과 검증을 결합함으로써 *KMT2D*를 원인 유전자로 특정할 수 있었으며 우성 PTV가 핵심 분자 과정을 교란해 발달을 어떻게 어긋나게 하는지 분명히 보여 주었습니다.

---

## 자폐와 발작: 다양한 *SCN2A* variant

*SCN2A* 유전자는 한층 더 복잡한 이야기를 들려줍니다. 이 유전자는 신경세포가 정상적으로 발화하는 데 필수적인 나트륨 채널 단백질 NaV1.2를 코딩합니다. *SCN2A*의 mutation은 단백질에 미치는 정확한 영향에 따라 자폐스펙트럼장애(autism spectrum disorder, ASD), 양성 가족성 영아 발작(benign infantile familial seizures, BIFS), 뇌전증성 뇌병증(epileptic encephalopathy, EE) 등 여러 서로 다른 신경학적 문제를 일으킬 수 있습니다. 여기서도 마찬가지로 우성 allele이 작용합니다. 이형접합 개인에서 변이 카피 하나만으로도 질환이 유발될 수 있습니다. 이러한 mutation 중 상당수는 **WES**로 발견되었으며 이후 ASD variant의 효과를 세포에서 직접 시험해 작동 원리를 규명했습니다([Ben-Shalom et al. 2017, Biological Psychiatry](https://doi.org/10.1016/j.biopsych.2017.01.009)).

### WES를 통한 *SCN2A* variant 발굴

이 연구는 ASD, BIFS, EE 및 관련 질환을 가진 148개 가계에서 보고된 148개의 *SCN2A* variant를 문헌에서 수집했습니다. 세포 실험 대상으로 선정된 variant들은 ASD 환자 4,109명의 WES 자료에서 나왔습니다. 잡음을 걸러내기 위해 **allele 빈도 필터링**을 적용하여 ExAC 데이터베이스에서 allele 100만 개당 10회 초과(빈도 > 10⁻⁵)로 나타난 variant는 모두 제외했습니다. 심각한 질환을 일으킬 가능성이 있는 극히 드문 variant에 초점을 맞춘 것입니다.

아미노산 하나를 바꾸는 **missense variant**에 대해서는 SIFT와 PolyPhen 같은 예측 도구를 사용해 유해할 가능성이 높은 variant를 가려냈습니다. 이들 도구는 진화적 관점에서 각 아미노산이 얼마나 중요한지 평가합니다. 여러 종에 걸쳐 수백만 년 동안 보존된 아미노산이라면 이를 바꾸었을 때 해로울 가능성이 큽니다.

결과는 어땠을까요? ASD에서는 mutation의 약 절반이 PTV(52%), 나머지 절반이 missense variant(48%, **그림10-4d**)였으며 거의 모두가 환자에게서 새로 생긴 *de novo* mutation이었습니다. 반면 BIFS와 EE에서는 대다수(95–96%)가 missense variant였습니다. BIFS variant는 발작 병력이 있는 부모로부터 유전된 경우가 많았고 EE variant는 대부분 *de novo*였습니다.

![정상 copy, loss-of-function, gain-of-function일 때 막의 나트륨 채널과 모형 신경세포의 활동전위, variant 종류를 나타낸 막대](../assets/figures/ch10_fig04_scn2a.png)

**그림 10-4. 서로 반대되는 *SCN2A* variant의 효과.** (a) 파란 채널은 정상 copy에서 온 것이고 작은 노란 점은 나트륨 이온입니다. 회색 막대는 입력 전류를 준 구간입니다. (b) PTV는 채널을 만들지 못하고(점선) 일부 missense variant는 전류가 흐르지 않는 채널을 만듭니다(가위표). 두 경우 모두 전류의 절반을 잃고 신경세포가 덜 발화합니다. (c) 바뀐 채널(붉은색)이 너무 쉽게 열려 신경세포가 더 자주 발화합니다. (d) PTV는 남색, missense variant는 노란색, 그 밖의 variant는 회색입니다. Seizures는 BIFS와 EE를 가리킵니다. 활동전위는 단순화한 모의 계산이며 (b)는 채널이 절반인 경우, (c)는 copy 하나에 I1473M이 있는 경우입니다. 비율은 Ben-Shalom et al. (2017)의 값입니다.

이 mutation들을 NaV1.2 단백질 구조 위에 표시하면 시사하는 바가 큰 분포가 나타납니다(**그림10-5**). 이 단백질은 각각 여섯 개의 막관통 분절(transmembrane segment)로 이루어진 네 개의 반복 도메인(I–IV)을 갖습니다. ASD missense variant(빨간색)는 채널의 이온 선택성 필터(ion selectivity filter)를 이루는 pore loop(이온 채널의 구조와 이온 선택성에 관여하는 고리 구조) 주변에 모여 있는 반면 ASD PTV(파란색)는 단백질 전체에 흩어져 있습니다. BIFS variant(노란색)와 EE variant(초록색)는 채널의 개폐를 조절하는 전압 감지 영역(voltage-sensor region, 분절 4–5)에 집중됩니다. ASD를 일으키는 nonsense mutation인 C959X와 BIFS를 일으키는 missense mutation인 R1319Q 같은 대표 사례는 서로 다른 위치의 서로 다른 mutation 유형이 어떻게 다른 질환으로 이어지는지 잘 보여 줍니다.

![NaV1.2 나트륨 채널의 네 막관통 도메인에 걸친 SCN2A variant의 분포](../assets/figures/BenShalom2017-BiolPsy-Figure1.jpg)

**그림 10-5. *SCN2A* genotype과 임상 표현형(clinical phenotype)에 따라 구분되는 NaV1.2 채널의 도메인 분포.** (A) 양성 가족성 영아 발작(BIFS, 노란색)과 뇌전증성 뇌병증(EE, 초록색)의 missense variant는 NaV1.2의 네 막관통 도메인(transmembrane domain, I–IV)에 걸친 전압 감지 분절에 몰려 있습니다. (B) 자폐스펙트럼장애(ASD)의 PTV(파란색)는 단백질 전반에 퍼져 있는 반면 ASD missense variant(빨간색)는 pore loop 이온 선택성 필터에 집중됩니다. 원의 크기는 각 variant를 지닌 개인 수를 나타냅니다. (C) 여덟 개의 ASD missense variant가 pore loop에 모여 있습니다. (D) *SCN2A* *de novo* variant 보유 여부에 따른 ASD 사례의 비언어적 지능지수(IQ) 분포입니다. Source: Ben-Shalom, R. et al. (2017). Opposing effects on NaV1.2 function underlie differences between *SCN2A* variants observed in individuals with autism spectrum disorder or infantile seizures. *Biological Psychiatry*, 82(3):224–232 ([DOI](https://doi.org/10.1016/j.biopsych.2017.01.009)). License: CC BY-NC-ND 4.0.

### 질환 유발 기전

여기서 이야기는 한층 흥미로워집니다. 연구진은 mutation을 찾는 데서 그치지 않고 세포에서 이를 직접 발현시켜 채널에 실제로 어떤 일이 일어나는지 측정했습니다.

ASD에서 C959X 같은 PTV는 **haploinsufficiency**를 일으킵니다(**그림10-4b**). 한쪽 allele이 정상보다 짧고 기능을 상실한 단백질을 만들거나 mRNA가 분해되기 때문에 정상 작동하는 나트륨 채널의 절반을 잃게 됩니다. 그런데 pore loop에 위치한 R379H 같은 ASD missense variant 역시 기전만 다를 뿐 마찬가지로 채널 기능을 떨어뜨리는 **loss-of-function** 효과를 나타냅니다. 변이 채널이 나트륨 이온을 제대로 통과시키지 못하거나 세포 표면으로 이동하지 못하는 것입니다. 어느 쪽이든 발달 중인 신경세포의 발화(neuronal firing)가 평소만큼 쉽게 일어나지 못하게 되며 이것이 ASD 발생에 기여하는 것으로 보입니다.

이와 대조적으로 BIFS의 L1563V나 EE의 I1473M 같은 missense variant는 **gain-of-function**을 일으켜 변이 채널을 과활성화합니다(**그림10-4c**). 채널이 너무 쉽게 열리거나 너무 오래 열린 채로 남아 신경세포가 과도하게 발화합니다. 그 결과가 바로 발작입니다. 영아기에 비교적 경미한 발작이 나타났다가 대개 사라지는 BIFS와 치료에 잘 반응하지 않는 중증 발작을 동반하는 EE의 차이는 채널이 얼마나 강하게 과활성화되는지 그리고 발달 중 어느 시점에 mutation의 효과가 나타나는지와 관련이 있는 것으로 보입니다.

**그림10-6**은 이 이야기 중 loss-of-function 측면을 보여 줍니다. 연구진은 HEK293 세포에 ASD variant를 발현시켜 채널을 흐르는 나트륨 전류를 측정했습니다. PTV와 대부분의 missense variant에서는 전류가 전혀 흐르지 않았습니다. 세 개의 missense variant(D12N, D82G, T1420M)는 전류를 유지했지만 채널이 열리고 닫히는 방식이나 정상 작동하는 채널 수가 달라졌습니다. BIFS와 EE variant는 **그림10-6**에 포함되지 않았습니다.

![HEK293 세포에서 측정한 NaV1.2 variant별 나트륨 전류](../assets/figures/BenShalom2017-BiolPsy-Figure2.jpg)

**그림 10-6. NaV1.2 나트륨 전류를 감소시키거나 소실시키는 자폐 연관 *SCN2A* variant.** 모든 기록은 야생형(wild-type, WT) 및 변이 채널을 발현시킨 HEK293 세포에서 얻었습니다. (A) 야생형(WT) 채널의 대표 나트륨 전류 파형과 전류가 사라진 C959X(PTV) 및 R937H(missense variant)의 대조 결과입니다. (B) 시험한 variant 전반의 최대 전류 밀도(peak current density)입니다. 빨간색과 노란색으로 표시된 variant를 발현시킨 세포의 최대 전류 밀도는 해당 채널이 없는 대조군 세포와 유의한 차이를 보이지 않습니다. (C, D) 활성화(activation)와 불활성화(inactivation)의 전압 의존성(voltage dependence)으로 D82G 채널이 열리려면 더 강한 탈분극(depolarization)이 필요함을 보여 줍니다. (E) 빠른 불활성화 동역학(fast inactivation kinetics)입니다. (F, G) 단일 채널 전도도(single-channel conductance)와 기능을 수행하는 채널 수(functional channel count)로 D82G와 T1420M에서 감소합니다. Source: Ben-Shalom, R. et al. (2017). Opposing effects on NaV1.2 function underlie differences between *SCN2A* variants observed in individuals with autism spectrum disorder or infantile seizures. *Biological Psychiatry*, 82(3):224–232 ([DOI](https://doi.org/10.1016/j.biopsych.2017.01.009)). License: CC BY-NC-ND 4.0.

<iframe src="../assets/animations/scn2a-loss-and-gain.html" title="서로 반대 방향으로 신경세포 발화를 바꾸는 두 SCN2A variant" loading="lazy" style="display:block;width:100%;height:585px;margin:1.5em 0 1em;border:0">

![서로 반대 방향으로 신경세포 발화를 바꾸는 두 SCN2A variant](../assets/animations/scn2a-loss-and-gain.png)

</iframe>

이 애니메이션은 세 모형 신경세포에 동일한 입력 전류를 가한 상황을 보여 줍니다. C959X는 정상 채널 수를 절반으로 줄여 신경세포의 발화가 감소합니다. R379H는 채널은 만들어지지만 전류가 흐르지 않는 다른 경로를 통해 비슷한 loss of function에 이릅니다. **그림10-5A**에 표시된 EE variant 중 하나인 I1473M은 더 낮은 막전위에서 열리는 채널을 만들어 신경세포가 더 자주 발화하게 합니다. 전압 파형과 활동전위 횟수는 환자 신경세포의 실제 기록이 아니라 단순화한 시뮬레이션 결과입니다.

이들이 우성 allele인 이유는 무엇일까요? 변이 카피 하나만으로도 질환이 발생할 수 있기 때문입니다. ASD에서는 PTV가 작동하는 채널을 아예 만들지 못하거나 missense variant가 제대로 작동하지 않는 채널을 만들어 전체 채널 기능의 절반가량을 잃습니다. 연구에서는 전류가 흐르지 않는 채널이 정상 채널을 방해한다는 근거가 없었으므로 문제의 본질은 결손된 절반에 있습니다. BIFS와 EE에서는 다른 allele에서 정상 채널이 만들어지더라도 과활성 변이 채널이 균형을 무너뜨립니다. 변이 allele이 세포의 표현형을 지배하는 것입니다.

ASD와 EE에서 *de novo* mutation이 우세하다는 점은 이 질환들이 주로 부모에게 mutation이 없는 산발성 사례로 나타나는 이유를 설명합니다. BIFS에서 유전되는 mutation은 질환이 있는 부모가 자녀에게 전달하는 전형적인 우성 유전 양상을 보입니다. WES와 세포 기능 실험의 결합은 같은 유전자라도 mutation의 위치와 방식에 따라 어떻게 전혀 다른 질환을 일으키는지 밝혀낸 유전적 복잡성의 훌륭한 사례입니다.

---

## 선천성 심장 질환: 우성 유전 양상을 보이는 여러 원인 유전자

출생 시부터 존재하는 심장의 구조적 결함인 선천성 심장 질환(congenital heart disease, CHD)은 매우 다양한 유전자의 mutation으로 발생할 수 있습니다. 대규모 연구에서 **WES**와 표적 시퀀싱으로 11,000명 이상의 CHD 환자를 분석하여 rare variant가 질환 위험을 유의하게 높이는 60개의 유전자를 규명했습니다([Sierant et al. 2025, PNAS](https://doi.org/10.1073/pnas.2420343122)).

### WES와 표적 시퀀싱을 통한 CHD 유전자 발굴

연구진은 CHD 환자 11,555명을 분석하며 WES로 exome 전체를 탐색하는 동시에 표적 시퀀싱으로 심장 결함 유발이 의심되던 248개 유전자를 집중적으로 살폈습니다. **Allele 빈도 필터링**에서는 BRAVO와 EVS 데이터베이스에서 빈도가 10⁻⁵ 이하(100,000분의 1 이하)인 rare variant에 초점을 맞췄습니다. gnomAD 참가자를 대조군으로 삼았고 missense variant 중 유해할 가능성이 높은 것을 예측하기 위해 Meta-SVM을 사용했습니다. 그 결과 PTV와 유해 missense variant의 burden이 유의하게 높은 60개 유전자를 찾아냈으며 이는 전체 CHD 사례의 약 10%를 설명했습니다(**그림10-7a**). 유해 variant의 약 절반은 자녀에게서 새로 생긴 *de novo*였고 나머지 절반은 부모로부터 유전되었습니다. 그중 *NOTCH1*, *KMT2D*(가부키 증후군과 같은 유전자로 심장 결함도 일으킴), *MYH6* 세 유전자가 주요 원인으로 두드러졌습니다. *NOTCH1* missense variant는 특정 CHD 유형인 팔로 사징(tetralogy of Fallot)에서 특히 흔했습니다(**그림10-8**). *KMT2D* PTV는 심장 문제와 신경발달 문제를 함께 일으켰습니다. *MYH6* missense variant는 뇌에 영향을 주지 않고 다른 장기의 이상을 동반하지 않는 심장 기형만 일으키는 경우가 많았습니다.

![열 명을 표시한 환자 백 명, 두 유전자의 위험을 나타낸 격자와 심장, 뇌, 시스테인 쌍 세 개가 있는 아미노산 사슬](../assets/figures/ch10_fig07_heart_genes.png)

**그림 10-7. 선천성 심장 질환의 우성 유전자.** (a) 60개 유전자의 variant는 사례의 약 10%(붉은색)를 설명합니다. (b) 격자 하나는 네모 100개이며 붉은색은 신경발달장애가 있는 환자의 비율입니다. *MYH6*는 주로 심장에 영향을 주고 *CHD7*은 거의 항상 뇌에도 영향을 줍니다. (c) 동그라미 하나는 EGF-like domain의 아미노산입니다. 시스테인(C) 여섯 개가 쌍 세 개를 이룹니다(노란 선). (d) Variant가 시스테인 하나를 바꾸면(붉은색) 짝이 혼자 남습니다(붉은 테두리). 사슬에서의 위치는 모식도입니다. (a)와 (b)의 자료: Sierant et al. (2025).

이 60개 유전자 전반에서 CHD와 신경발달장애(neurodevelopmental disorder, NDD)의 연관성은 극적으로 달랐습니다(**그림10-7b**). *MYH6* 같은 일부 유전자는 NDD 위험이 매우 낮아(약 4%) mutation이 주로 심장에만 영향을 미쳤습니다. 반면 *CHD7* 같은 유전자는 심장 결함과 더불어 거의 항상 NDD를 동반했습니다(위험도 95%). *KMT2D* PTV에서도 NDD가 매우 흔했으며 *NOTCH1* PTV는 심장 결함만 있는 환자와 NDD를 동반한 환자 모두에게서 발견되었습니다. 이러한 스펙트럼은 일부 유전자는 주로 심장에서 발현되고 다른 유전자는 심장과 뇌 발달 모두에 필수적이라는 점에서 자연스럽게 이해됩니다.

![선천성 심장 질환에서 EGF-like domain에 배치된 희귀 유해 NOTCH1 missense variant](../assets/figures/Sierant2025-PNAS-Figure3.jpg)

**그림 10-8. 선천성 심장 질환에서 EGF-like domain에 몰리는 희귀 *NOTCH1* missense variant.** (A) NOTCH1 단백질 전체에 걸친 희귀 유해 missense variant 분포입니다. 단백질 위쪽의 variant는 팔로 사징(TOF) 또는 원추동맥간 기형(conotruncal defects, CTD) 환자에서 발견되었고 아래쪽의 variant는 다른 유형의 CHD 환자에서 발견되었습니다. 노란색은 기존 시스테인 잔기를 다른 아미노산으로 치환하거나 다른 아미노산을 시스테인으로 치환하는 variant, 초록색은 그 외 모든 variant를 표시하며 선의 높이는 각 variant가 관찰된 빈도를 반영합니다. 시스테인 변화 variant의 대부분은 처음 18개의 EGF-like domain 중 특히 5번 도메인에 위치하며 거의 모두가 TOF 또는 CTD에서 나타납니다. (B) EGF-like domain 5의 구조입니다. 검은색 선은 도메인 형태를 유지하는 시스테인 쌍 사이의 이황화 결합(disulfide bond)을, 파란색 표지는 시스테인으로 바뀌었거나 시스테인에서 다른 아미노산으로 바뀐 위치를 나타냅니다. Source: Sierant, M. C. et al. (2025). Genomic analysis of 11,555 probands identifies 60 dominant congenital heart disease genes. *PNAS* ([DOI](https://doi.org/10.1073/pnas.2420343122)). License: CC BY 4.0.

### 질환 유발 기전

세 가지 주요 기전은 앞서 살펴본 원리와 맥락을 같이합니다.

**Haploinsufficiency**(*KMT2D*): *KMT2D*의 PTV는 조기 번역 종결이나 mRNA 분해를 유발해 기능을 상실한 히스톤 메틸전달효소를 만들거나 단백질 생성을 막습니다. 정상 카피 하나만으로는 심장 발달에 필요한 유전자를 적절히 조절할 만큼 효소를 충분히 생산할 수 없습니다. 같은 염색질(chromatin) 조절 과정이 발달 중인 뇌에서도 핵심적이기 때문에 *KMT2D* mutation은 신경발달 문제도 빈번히 유발합니다.

**단백질 구조 변화**(*NOTCH1*): 다수의 *NOTCH1* missense variant는 EGF-like domain에서 기존 시스테인 잔기(cysteine residue)를 다른 아미노산으로 치환하거나 다른 아미노산을 시스테인으로 치환합니다(**그림10-7c,d**, **그림10-8B**). 시스테인은 쌍을 이루어 각 도메인의 형태를 붙잡아 주므로 이러한 variant가 생기면 짝을 잃은 시스테인이 남게 됩니다. NOTCH 신호전달은 심장 형성에 필수적이며 이 variant들은 주로 팔로 사징 및 관련 결함과 연관됩니다. *NOTCH1* PTV는 더 넓은 범위의 심장 결함과 관련이 있습니다. 정상 NOTCH1 단백질이 함께 존재할 때 시스테인 variant가 구체적으로 어떤 방식으로 작용하는지는 이 연구에서 결론이 나지 않았습니다.

**단백질 기능 변화**(*MYH6*): 심장 미오신을 코딩하는 *MYH6*의 missense variant는 이 모터 단백질(motor protein)이 심장 근육의 수축에 필요한 힘을 정상적으로 생성하는 능력을 변화시키는 것으로 보입니다. 정확한 기전은 gain-of-function(비정상적 수축 활성)이나 dominant-negative 효과(정상 미오신 기능 방해)일 수 있지만 어느 쪽이든 변이 카피 하나만으로도 심장 근육의 발달과 기능이 교란될 수 있습니다.

이 60개 유전자 전반에서 확인된 PTV와 유해 missense variant의 통계적 enrichment는 단 하나의 변이 allele이 CHD 위험을 유의하게 높인다는 사실을 뒷받침합니다. 이형접합 개인에서 *KMT2D*, *NOTCH1*, *MYH6* 중 어느 하나라도 손상된 카피가 하나 있으면 심장 발달이 어긋날 수 있습니다. *De novo* mutation은 많은 산발성 CHD 사례를 설명하고 특히 *MYH6*에서 보이는 부모로부터 유전된 mutation은 전형적인 우성 유전 양상을 보여 줍니다.

이 연구는 대규모 시퀀싱의 위력을 잘 보여 줍니다. 11,000명 이상의 데이터를 분석함으로써 우성 유전 양상을 보이는 수십 개의 CHD 원인 유전자를 통계적으로 검증하고 유전 진단을 개선하며 선천성 심장 결함의 기저에 깔린 분자적 다양성을 밝혀낼 수 있었습니다.

---

## 신경발달장애: *RNU4-2*, *RNU5B-1*, *RNU5A-1*의 non-coding variant

지금까지 살펴본 사례는 모두 단백질 코딩 유전자에 관한 것이었습니다. 그렇다면 단백질을 코딩하지 않는 영역의 mutation은 어떨까요? *RNU4-2*, *RNU5B-1*, *RNU5A-1* 같은 **소핵 RNA**(small nuclear RNA, snRNA) 유전자의 mutation으로 발생하는 신경발달장애가 인상적인 사례를 보여 줍니다. 이 유전자들은 단백질을 코딩하지 않고 전구 mRNA(pre-mRNA)를 자르고 이어 성숙 mRNA를 만드는 세포 내 분자 기구인 스플라이소솜(spliceosome)을 구성하는 RNA 분자를 코딩합니다. 이 유전자들은 비코딩 영역이므로 WES가 아니라 전장 유전체 시퀀싱(whole-genome sequencing, WGS)을 활용해 프랑스의 희귀 질환 환자 23,649명에서 해당 mutation을 찾고 국제 협력으로 환자를 더 모았습니다([Nava et al. 2025, Nature Genetics](https://doi.org/10.1038/s41588-025-02184-4)).

### 전장 유전체 시퀀싱을 통한 snRNA variant 발굴

WES는 주로 단백질 코딩 영역을 대상으로 하므로 이들 snRNA 유전자를 포괄적으로 조사하기 위해 전장 유전체 시퀀싱이 사용되었습니다. **Allele 빈도 필터링**에서는 일반 집단에서 극히 드문 variant, 구체적으로 gnomAD 데이터베이스(v4.1.0)에서 해당 variant의 allele count(AC)가 10 미만인 rare variant에 초점을 맞췄습니다. 이들 유전자는 단백질을 코딩하지 않으므로 **병원성**(pathogenicity)을 평가할 때 SIFT와 같이 아미노산 치환의 기능적 영향을 예측하는 기존 도구를 사용할 수 없습니다. 대신 진화적 보존 점수(conservation score, 이 뉴클레오타이드가 여러 종에 걸쳐 변하지 않고 유지되는가?)와 구조 분석(이 mutation이 RNA의 접힘 구조를 망가뜨리는가?)을 활용했습니다. snRNA는 제 기능을 하려면 특유의 3D 형태로 접혀야 하므로 이 구조를 깨뜨리는 mutation은 해로울 가능성이 높습니다.

연구진은 *RNU4-2* variant를 지닌 사람 150명을 확인했습니다. 그중 146명(proband 145명과 일란성 쌍둥이 1명)의 variant는 병원성 또는 병원성 가능성이 높은 것으로 분류되었습니다. ReNU 증후군을 일으키거나 일으킬 가능성이 높다는 뜻입니다. 나머지 4명의 variant는 의미가 불확실한 것으로 분류되었습니다. *RNU5B-1* 또는 *RNU5A-1* variant를 지닌 사람은 21명이었습니다. 거의 모두가 환자에게서 새로 발생한 *de novo* mutation이었습니다. Variant 유형은 주로 단일 염기 치환이나 작은 insertion이었습니다. *RNU4-2*의 병원성 variant를 U4 snRNA 이차 구조(secondary structure)에 배치해 보면 스플라이소솜 작동에 필수적이며 진화적으로 거의 완전히 보존되어 있고 gnomAD에서도 variant가 거의 관찰되지 않는 stem III와 T-loop/quasi-pseudoknot 같은 핵심 영역에 몰려 있습니다(**그림10-9**). 그중 insertion 하나인 n.64_65insT는 이 150명 중 106명(71%, **그림10-10d**)에서 발견되어 mutation hotspot임을 시사했습니다.

![U4 및 U5 snRNA 유전자의 진화적 보존과 gnomAD 집단 변이 분포](../assets/figures/Nava2025-NatGenet-ExtDataFig1.png)

**그림 10-9. U4 및 U5 snRNA 유전자의 진화적 보존과 일반 집단에서의 variant 결핍(population depletion).** (a) *RNU4-2*의 상단 행은 여러 종의 U4 서열을 인간의 *RNU4-2* 및 *RNU4-1*과 나란히 정렬한 결과입니다. 화살촉은 이 연구에서 발견된 variant를 표시하며(검은색은 병원성 또는 병원성 가능성이 높은 likely pathogenic, 회색은 불확실) 대부분이 18염기 구간(회색 막대) 안에 놓입니다. 아래 그래프는 gnomAD에서 각 위치의 변이 빈도를 보여 주며 분홍색 음영은 변이가 전혀 없는 위치를 표시합니다. *RNU4-2*의 18염기 구간은 일반 집단에서 variant가 거의 관찰되지 않습니다. (b) *RNU5B-1* 및 관련 U5 유전자에 대한 동일한 분석으로 병원성 variant가 5′ loop I(회색 막대)에 집중되어 있습니다. Source: Nava, C. et al. (2025). Dominant variants in major spliceosome U4 and U5 small nuclear RNA genes cause neurodevelopmental disorders through splicing disruption. *Nature Genetics* ([DOI](https://doi.org/10.1038/s41588-025-02184-4)). License: CC BY-NC-ND 4.0.

### 질환 유발 기전

이 variant들은 RNA 구조와 기능을 직접 교란합니다. 변이 snRNA는 스플라이소솜 내부에서 작용하며 pre-mRNA 스플라이싱(splicing)을 방해하는 것으로 여겨집니다. 예를 들어 *RNU4-2*의 n.64_65insT insertion은 T-loop에 위치하여 또 다른 snRNA 구성 요소인 U6와 U4의 상호작용을 교란할 가능성이 큽니다(**그림10-10a,b**). 이로 인해 5′ splice site 선택의 정확도가 떨어집니다. 그 결과 수많은 유전자에서 스플라이싱 변화가 일어나지만 개별 변화의 폭은 경미합니다. 대부분은 새로운 비정상 isoform이 생기기보다 variant가 없는 사람도 만들어 내는 기존 mRNA isoform들의 상대적 비율이 변화하는 양상을 보입니다(**그림10-10c**).

![여분의 염기가 없을 때와 있을 때 U4와 U6의 서열, 끝이 두 곳인 엑손, mRNA 더미, 환자 격자](../assets/figures/ch10_fig10_rnu4_2.png)

**그림 10-10. U4 snRNA에 더해진 염기 하나.** (a) U4는 고리 양쪽에서 U6와 짝을 이룹니다. U6의 테두리 친 염기(ACAGAGA)가 5′ splice site를 읽습니다. 서열은 실제 서열이며 U6는 3′ 끝부터 적었습니다. (b) Insertion n.64_65insT는 U 하나(붉은색)를 더하며 테두리 친 염기의 자리를 느슨하게 하는 것으로 여겨집니다. (c) *MAP4K4*의 한 엑손에는 24염기 떨어진 5′ splice site가 두 곳 있습니다. 파란 선은 이 염기를 빼고 엑손을 잇고 붉은 선은 이 염기(노란색)를 넣어 잇습니다. U4가 바뀌면 이 염기가 들어간 mRNA가 늘어납니다. 검은 점과 물결선은 mRNA의 양 끝입니다. mRNA 수는 이해를 돕기 위한 예시입니다. (d) 네모 하나는 *RNU4-2* variant를 지닌 사람 한 명이며 150명 중 106명에게 이 insertion이 있습니다(붉은색). (d)의 자료: Nava et al. (2025).

<iframe src="../assets/animations/rnu4-2-splice-site.html" title="U4 snRNA의 여분 염기 하나가 5′ splice site 선택을 바꾸는 과정" loading="lazy" style="display:block;width:100%;height:448px;margin:1.5em 0 1em;border:0">

![U4 snRNA의 여분 염기 하나가 5′ splice site 선택을 바꾸는 과정](../assets/animations/rnu4-2-splice-site.png)

</iframe>

이 애니메이션은 실제 U4, U6, *MAP4K4* 서열을 보여 줍니다. *MAP4K4*는 *RNU4-2* variant 보유자에게서 5′ splice site 선택이 이동하는 유전자 중 하나로 대체 splice site가 24염기 하류에 위치하여 엑손이 24염기 더 길어집니다. 고리 모양은 단순화했으며 추가된 염기로 인해 U6의 ACAGAGA 서열 주변의 구조적 제약이 완화된다는 설명은 직접 관찰된 사실이 아니라 제안된 기전입니다. mRNA 개수는 이해를 돕기 위한 예시입니다.

*RNU4-2* variant 보유자 19명의 림프구를 대상으로 RNA 시퀀싱(RNA sequencing)을 수행한 결과 특히 5′ splice site와 관련하여 대조군과 차이를 보이는 111개의 splicing event가 확인되었습니다. *RNU5B-1*과 *RNU5A-1*의 variant는 스플라이싱 중 엑손 정렬을 돕는 U5 loop에 놓여 있습니다. 검사를 받은 여섯 명은 하나의 공통된 스플라이싱 패턴을 공유하지 않았고 효과가 variant마다 다른 것으로 나타났습니다. *KMT2D*의 haploinsufficiency나 *SCN2A*의 gain-of-function과 달리 이 기전은 정교한 분자 기구의 작동을 방해하는 상황에 더 가깝습니다. 변이 allele이 우성으로 작용하는 이유는 정상 카피 하나만 남아 기능적 RNA가 부족하기 때문이 아니라 해당 allele에서 생성된 기능적 결함이 있는 snRNA가 스플라이소솜 기능을 방해하기 때문입니다. 그 결과 광범위하지만 경미한 스플라이싱 변화가 일어납니다. 영향을 받는 유전자 중 여러 개는 이미 신경발달장애와 연관되어 있어 비록 스플라이싱 측정이 신경세포가 아닌 혈액 세포에서 이루어졌지만 ReNU 증후군 같은 질환을 설명하는 실마리가 됩니다.

왜 우성일까요? *RNU4-2*의 변이 카피 하나만으로도 다른 allele에서 만들어진 정상 snRNA가 있는 상태에서 스플라이싱을 교란할 만큼 충분한 기능적 결함이 있는 snRNA가 생성되기 때문입니다. *De novo* mutation이 대부분이라는 점은 이 질환들이 주로 산발적으로 발생하는 이유를 설명합니다. 반복적으로 발견되는 n.64_65insT insertion은 이 variant가 ReNU 증후군에서 중요한 recurrent variant임을 보여 주며 변이 allele 하나만으로도 질환이 유발될 수 있음을 뒷받침합니다. 이 사례는 우성 allele에 대한 이해를 단백질에서 비코딩 RNA까지 확장하며 포괄적인 유전 진단을 위해서는 WES만으로 충분하지 않고 이러한 비코딩 영역의 원인까지 포착할 수 있는 전장 유전체 시퀀싱이 필요함을 일깨워 줍니다.

---

## 표현형 변화를 일으키는 allele로서의 유전적 variant

잠시 시야를 넓혀 이 내용을 멘델이 완두콩에서 발견한 원리와 연결해 보겠습니다. 멘델은 한 유전자의 서로 다른 버전인 **allele**이 형질을 결정한다는 사실을 밝혀냈습니다. 그의 실험에서 보라색 꽃 allele은 흰색 꽃 allele에 대해 우성이었습니다. 현대 유전학에서 allele은 특정 genome 위치에서 관찰되는 서열 형태를 의미하며 **유전적 variant**는 참조 서열(reference sequence)이나 집단 내 다른 allele과 비교했을 때 나타나는 서열 차이를 의미합니다. 이러한 variant에 의해 구별되는 서열 형태가 서로 다른 allele을 구성합니다. 우성 질환에서는 **이형접합** 개인(변이 하나, 정상 하나)의 변이 allele 하나만으로도 질환이 발생할 수 있습니다. 분자생물학의 **중심원리**(central dogma)에 따른 유전정보의 전달과 그 이후의 분자 및 세포 수준의 연쇄 과정(DNA → RNA → 단백질 → 세포 기능 → 조직 기능 → 개체 표현형)을 통해 DNA 서열의 변화는 관찰 가능한 형질이나 질환으로 이어집니다. 이 절에서는 앞서 다룬 사례를 통해 우성 allele이 중심원리와 분자적 연쇄 과정을 따라 variant에서 표현형까지 어떻게 이어지는지 추적해 봅니다.

### 중심원리에서 allele로 작용하는 variant

유전적 variant는 DNA 서열을 바꿈으로써 allele로 작용하며 그 변화는 하류의 모든 단계에 영향을 미칩니다. 우성 질환에서는 정상 allele이 함께 존재하더라도 단 하나의 변이 allele이 이 분자적 연쇄를 질환이 발생할 만큼 교란합니다. 가부키 증후군에서는 변이 *KMT2D* allele이 DNA 서열을 바꾸어 조기 종결 코돈(stop codon)이나 해독틀 이동을 지닌 결함 mRNA를 만들고 이로 인해 mRNA가 분해되거나 정상보다 짧아 기능을 상실한 단백질로 번역됩니다. 기능적 히스톤 메틸전달효소가 부족해지면 발달 중인 세포와 조직의 염색질 조절이 어긋나 가부키 증후군 특유의 발달 결함으로 이어집니다. ASD에서는 변이 *SCN2A* allele이 나트륨 채널 단백질에 영향을 미쳐 뇌 발달 중 신경세포의 발화 양상을 바꿉니다. CHD에서는 변이 *NOTCH1* allele이 결함 신호전달 단백질을 만들어 심장 형성을 방해합니다. ReNU 증후군에서는 변이 *RNU4-2* allele이 기능적 결함이 있는 snRNA를 생성해 많은 유전자의 스플라이싱을 변화시키고 뇌 발달에 영향을 줍니다.

### 코딩 영역의 코돈 변화

Variant가 단백질 코딩 서열(coding sequence, CDS)에 생기면 mRNA에서 특정 아미노산을 지정하거나 번역의 종결을 지시하는 세 염기 단위인 **코돈**(codon)이 바뀝니다. 이러한 변화는 RNA와 단백질에 다음과 같은 구체적인 영향을 미칩니다.

**Nonsense variant**: 예를 들어 DNA의 coding strand에서 글루타민을 지정하는 CAG가 TAG로 바뀌면 mRNA에서는 CAG 코돈이 종결 코돈 UAG로 바뀝니다. 이로 인해 조기 종결 신호를 포함한 mRNA가 생성되어 mRNA가 분해되거나 정상보다 짧은 단백질이 만들어집니다. 그 결과 대개 세포가 필요한 정상 단백질의 절반만 만드는 **haploinsufficiency**가 나타납니다. 가부키 증후군에서 *KMT2D*의 nonsense variant는 조기 종결된 메틸전달효소를 코딩하는 mRNA를 만듭니다. 짧아진 이 단백질은 핵심 SET 도메인이 빠져 있어 히스톤을 메틸화할 수 없습니다. 정상 allele 하나만으로는 발달 중 정상 유전자 발현을 유지할 만큼 충분한 효소를 만들지 못해 얼굴, 골격, 심장, 신경계 이상이 생깁니다.

**Missense variant**: 한 코돈이 다른 코돈으로 바뀌어 아미노산 하나가 다른 아미노산으로 치환됩니다(예: 글루탐산의 GAA가 알라닌의 GCA로 변화). 발생 위치와 관여하는 아미노산에 따라 무해한 변화부터 심각한 기능적 영향까지 폭넓게 나타납니다. CHD에서 *NOTCH1* missense variant는 흔히 EGF-like domain의 시스테인을 바꿉니다. 이 시스테인들은 단백질 구조를 안정화하는 이황화 결합을 형성하므로 기존 시스테인이 다른 아미노산으로 치환되거나 다른 아미노산이 시스테인으로 치환되면 짝 없는 시스테인이 남아 도메인 형태가 흐트러질 수 있습니다. 세포가 다른 allele로부터 정상 단백질을 계속 만들더라도 변형된 카피 하나만으로 심장 결함 위험이 높아집니다.

**Frameshift variant**: 3의 배수가 아닌 개수의 염기가 변하는 insertion 또는 deletion이 생기면 mutation 하류의 해독틀이 이동합니다. 그 결과 하류의 아미노산 서열이 바뀌고 대개 얼마 지나지 않아 조기 종결 코돈이 나타납니다. ASD에서 *SCN2A* frameshift variant는 기능을 상실한 비정상 NaV1.2 단백질을 코딩하는 mRNA를 만듭니다. 이로써 발달 중인 신경세포에서 작동하는 나트륨 채널 수가 줄어 흥분성(excitability)이 낮아지고 신경발달 이상에 기여합니다.

### Non-coding variant와 스플라이싱 장애

모든 variant가 코돈에 영향을 미치는 것은 아닙니다. 조절 영역(regulatory region)의 non-coding variant 역시 RNA 가공(RNA processing) 과정을 교란하여 우성 allele로 작용할 수 있습니다.

신경발달장애에서 *RNU4-2*의 variant는 snRNA 유전자의 DNA 서열을 바꿉니다. 여기서 전사된 snRNA는 스플라이소솜이 올바른 5′ splice site를 고르는 데 필요한 부위에 결함을 지닙니다. 이로 인해 광범위하지만 경미한 스플라이싱 변화가 일어나며 주로 기존 isoform들의 상대적 비율이 변화합니다. 예를 들어 *RNU4-2*의 n.64_65insT insertion은 T-loop에 위치하여 스플라이싱에 필수적인 U4/U6 상호작용을 교란할 가능성이 높습니다. 세포가 다른 allele에서 나온 정상 U4 snRNA를 가지고 있더라도 변이 snRNA만으로 많은 유전자의 스플라이싱이 달라져 ReNU 증후군이 유발됩니다. 이는 RNA 수준에서 나타나는 dominant-negative 효과와 유사한 양상입니다.

---

## 표현형을 형성하는 우성 allele

네 가지 임상 사례 모두에서 단 하나의 이형접합 variant가 DNA 서열에서 조직 표현형으로 이어지는 분자적 연쇄 과정을 바꾸어 우성 질환을 일으킵니다(**그림10-11**).

![바뀐 유전자 copy에서 RNA, 단백질이나 RNA 분자 기구, 세포, 장기로 이어지는 네 줄](../assets/figures/ch10_fig11_cascade.png)

**그림 10-11. 바뀐 copy 하나에서 질환까지.** 파란색은 온전한 copy와 그 산물이고 붉은색은 바뀐 copy나 바뀐 부분입니다. (a) 가부키 증후군의 *KMT2D*: 종결 코돈 때문에 일하는 도메인(초록색)이 없어지고 표지가 붙은 히스톤 꼬리가 줄어듭니다. (b) *SCN2A*의 loss-of-function 예: 채널의 절반에 전류가 흐르지 않아(가위표) 신경세포가 정상(회색 파형)보다 덜 발화합니다(붉은 파형). (c) 선천성 심장 질환의 *NOTCH1*: 도메인 하나의 모양이 바뀝니다. (d) ReNU 증후군의 *RNU4-2*: 염기가 더해진 RNA(별)가 스플라이소솜에 들어가고 엑손이 길어진 mRNA가 늘어납니다(노란색). 네 유전자에 같은 염색체 모식도를 썼습니다. 장기는 주로 영향을 받는 곳입니다. 가부키 증후군은 얼굴과 골격에도 영향을 줍니다.

우성 질환에서는 단 하나의 변이 allele이 DNA에서 표현형으로 이어지는 흐름을 교란하여 질환을 일으킵니다(**그림10-11a–d**).

가부키 증후군에서는 다음과 같습니다.

```
KMT2D nonsense variant → 결함 mRNA → 조기 종결된 단백질 →
	발달 중인 세포의 염색질 조절 장애 → 조직 내 비정상적 유전자 발현 →
		발달 결함(얼굴 특징, 심장 구조, 뇌 발달).
```

*SCN2A* 관련 질환에서는 다음과 같습니다.

```
missense variant 또는 PTV → 변형되거나 결손된 NaV1.2 단백질 →
	신경세포의 나트륨 채널 기능 장애 →
		신경세포의 비정상적인 흥분성 →
			채널의 저활성 또는 과활성에 따른 ASD 또는 발작.
```

CHD에서는 다음과 같습니다.

```
NOTCH1 missense variant → 변형된 신호전달 단백질 →
	심장 세포 분화 장애 → 비정상적 심장 조직 형성 →
		구조적 심장 결함.
```

ReNU 증후군에서는 다음과 같습니다.

```
RNU4-2 variant → 기능적 결함이 있는 snRNA →
 스플라이소솜 기능 장애 → 다수 유전자의 경미한 스플라이싱 변화 →
   뇌 발달 이상 →
   	신경발달장애
```

이 네 가지 임상 사례는 이형접합 variant가 서로 다른 분자 경로를 통해 어떻게 우성 질환을 일으키는지 보여 줍니다(**그림10-11**). *KMT2D*가 SET 도메인 앞에서 조기 종결되면 기능적 효소의 양이 절반으로 감소하고(가부키 증후군의 haploinsufficiency), 서로 반대되는 *SCN2A* variant는 NaV1.2 나트륨 전류를 줄이거나(ASD를 일으키는 PTV와 pore loop missense 변화) 전압 감지 영역을 과활성화하며(영아 발작을 일으키는 gain-of-function), 선천성 심장 질환 proband(가계에서 최초로 질환 진단을 받은 대상자) 11,555명의 60개 유전자에서 발견된 도메인 특이적 variant(팔로 사징의 시스테인 잔기를 변화시키는 *NOTCH1* EGF-like domain 치환, *KMT2D* PTV, *MYH6* missense allele 포함)는 심장 발달을 교란합니다. 또한 비코딩 스플라이소솜 snRNA 유전자(*RNU4-2*, *RNU5B-1*, *RNU5A-1*)의 *de novo* variant는 많은 유전자의 5′ splice site 선택을 교란하며 이를 검출하려면 전장 유전체 시퀀싱이 필요합니다. 어느 사례에서나 변이 카피 하나만으로도 질환이 유발될 수 있는 이유는 세포에 필요한 기능적 유전자 산물의 양을 감소시키거나 과도한 활성을 만들거나 정상 분자 기구의 작동을 방해하기 때문입니다. 여기서 곧바로 genome 전체에 걸친 질문이 떠오릅니다. *KMT2D*나 *SCN2A* 같은 유전자는 카피 하나를 잃는 데 극도로 민감한 반면 수천 개의 다른 인간 유전자는 단백질의 조기 종결을 유발하는 mutation을 뚜렷한 유해 효과 없이 허용하는 이유는 무엇일까요? 11장에서는 집단 시퀀싱으로 인간 genome 전반의 haploinsufficiency와 mutational constraint를 어떻게 측정하는지 살펴봅니다.

