# 19장. 형질과 질환의 유전적 조성

GWAS가 어떤 형질(trait)과 연관된 수백 개, 심지어 수천 개의 유전적 variant를 찾아낼 수 있다는 점을 배웠습니다. 그런데 여기서 의문이 남습니다. 이처럼 수많은 variant를 발견했는데도 왜 누가 질환에 걸릴지 완벽하게 예측하지 못할까요? 왜 "고위험" 유전자를 가진 사람이 건강하게 지내는 반면 유전적 위험이 낮아 보이는 사람이 질환을 겪기도 할까요?

그 해답은 형질이나 질환에 작용하는 유전적 영향의 전체 구조인 **유전적 조성**(genetic architecture)에 있습니다. 유전적 조성을 이해하려면 단순히 risk allele 개수를 세는 수준을 넘어 영향력이 큰 rare variant와 효과가 작은 common variant가 어떻게 함께 작동하는지, 유전자가 특정 조직과 발달 시기 및 생물학적 맥락에서 어떻게 기능하는지, 그리고 서로 다른 유전적 경로가 어떻게 동일한 임상 진단으로 이어지는지 살펴야 합니다.

세 가지 복합 질환인 확장성 심근병증(dilated cardiomyopathy, DCM), 알츠하이머병(Alzheimer's disease, AD), 자폐스펙트럼장애(autism spectrum disorder, ASD)는 복합 유전적 조성이 실제로 어떻게 작동하는지 잘 보여 줍니다. 서로 다른 환자들이 각기 다른 유전적 기전을 거쳐 결국 공통된 생물학적 경로로 모여 같은 질환에 도달하는 이유를 확인할 수 있습니다.

---

## 유전적 조성의 개념

유전적 조성을 도로, 기반 시설, 공원, 주거지가 하나의 작동하는 체계로 맞물린 도시의 구조에 비유해 봅시다. 도심의 마천루처럼 거대하고 눈에 띄는 구조물도 있고 줄지어 선 개별 주택처럼 작고 수없이 많은 구조물도 있습니다. 도시가 어떻게 돌아가는지는 개별 구성 요소 자체만큼이나 구성 요소들 사이의 연결 방식에 크게 좌우됩니다.

**유전적 조성**은 형질과 질환에 적용한 똑같은 개념입니다. 표현형(phenotype)에 기여하는 모든 유전적 요소를 아우르며 다음을 포함합니다.

**Variant 유형**: 모든 유전적 변화가 똑같지 않습니다. 한 글자가 바뀌는 single-nucleotide variant(SNV), DNA 구간의 중복이나 deletion인 copy-number variant(CNV), 작은 insertion이나 deletion인 indel, 더 큰 규모의 structural variant가 있습니다. 각 유형은 유전자에 서로 다른 방식으로 영향을 미칩니다.

**효과 크기**(effect size): 앞서 살펴본 연골무형성증을 일으키는 *FGFR3* mutation처럼 표현형에 매우 큰 영향을 미치는 variant도 있습니다. 반면 수백 개의 다른 variant와 합쳐져야 비로소 의미가 생기는 아주 작은 가산적 효과(additive effect)를 내는 variant도 있습니다. 유전적 조성은 이 스펙트럼의 양 끝을 모두 포함합니다.

**Allele 빈도**(allele frequency): 전체 사람의 0.1% 미만에서 나타나는 rare variant인지, 아니면 10% 이상에서 발견되는 common variant인지에 따라 특성이 다릅니다. 질환에 큰 유해 효과를 미치는 variant는 음성 선택(negative selection)의 영향을 받아 낮은 빈도로 존재하는 경우가 많습니다. 반면 common variant는 대개 효과가 작지만 보유자가 많아 연구하기가 수월합니다.

**상호작용**: 유전자는 홀로 작동하지 않습니다. 한 variant의 효과가 다른 유전자에서 어떤 allele을 지니는지에 따라 달라질 때 유전자 간 상호작용(gene–gene interaction)인 상위성(epistasis)이 일어납니다. 유전적 위험이 식단, 스트레스, 독소 같은 환경 요인에 따라 달라질 때는 유전자-환경 상호작용(gene–environment interaction, G × E)이 나타납니다.

**맥락 의존성**(context dependency): 유전자가 언제 작동할까요? 태아 발달기일까요, 아동기일까요, 아니면 노년기일까요? 어느 조직이 중요하며 남성과 여성에서 다르게 작동할까요? 이러한 맥락 모두가 유전적 variant의 효과가 표현형으로 나타나는 방식을 좌우합니다.

전장 유전체 시퀀싱(whole-genome sequencing, WGS)과 수십만 명 규모의 대규모 GWAS 코호트를 비롯한 현대 유전체학은 대부분의 형질과 질환이 **복합 유전적 조성**(composite genetic architecture)을 따른다는 사실을 보여 줍니다. 즉 rare variant와 common variant가 섞여 작용하고 그 위에 modifier(특정 유전적 variant의 침투도나 표현형의 정도를 변화시키는 요인)와 상호작용이 겹겹이 쌓여 있습니다. 모든 것을 설명하는 단 하나의 "질환 유전자"는 존재하지 않으며 대신 복잡한 유전적 영향의 지형이 펼쳐집니다.

세 가지 사례를 통해 이 구조가 실제로 어떻게 펼쳐지는지 살펴봅시다.

<iframe src="../assets/interactive/ch19-composite-architecture.html" title="복합 유전적 조성의 allele 빈도 대 효과 크기(odds ratio, OR) 지형 인터랙티브 탐색기" loading="lazy" style="display:block;width:100%;height:588px;margin:1.5em 0 1em;border:0">

![로그 allele 빈도 축과 odds ratio (OR) 축 위에 희귀 고영향 변이, common GWAS 변이, APOE ε4 분포를 표시한 화면](../assets/interactive/ch19-composite-architecture.png)

</iframe>

Allele 빈도와 odds ratio (OR) 공간에 위험 variant를 배치하면 복합 유전적 조성의 전체 지형이 한눈에 드러납니다. 정화 선택으로 큰 효과 변이(*TTN*, *LMNA*, *PSEN1*, *APP*)는 1% 미만으로 희귀하게 유지되고 common GWAS 변이는 작은 효과(OR 1.03–1.3)에 모이며 *APOE* ε4(빈도 약 15%, OR 3–12배)가 중간 영역을 차지합니다.

---

## 사례 1: 확장성 심근병증(DCM)

**확장성 심근병증**(dilated cardiomyopathy, DCM)은 혈액을 온몸으로 펌프질하는 주된 방인 좌심실이 커지고 약해지는 심장 질환입니다. 심장이 늘어나 효율적으로 수축하는 능력을 잃으면서 시간이 지나면 심부전으로 이어집니다.

수십 년 동안 의사들은 DCM이 특정 가족 내에서 반복적으로 발생하는 현상을 관찰해 왔으며 이를 통해 유전적 요인이 작용할 가능성을 추정했습니다. 그러나 그 유전적 조성은 예상보다 훨씬 복잡했습니다.

### 영향력이 큰 rare variant

**DCM 환자의 약 20–35%에서는** 임상 유전자 검사를 통해 원인이 밝혀지며 대개 *TTN*, *LMNA*, *DSP*, *FLNC* 같은 핵심 심장 유전자의 병원성 mutation(pathogenic mutation)입니다([Hershberger et al. 2021, Circulation Research](https://pmc.ncbi.nlm.nih.gov/articles/PMC8158434/)). 이들은 한 가계에서만 발견될 만큼 드문 rare variant이지만 효과가 매우 큽니다. 심장 근육의 뼈대를 이루는 거대 단백질 타이틴(titin)을 코딩하는 *TTN*에 병원성 mutation을 지니고 있다면 DCM 발병 위험이 높습니다.

그러나 중요한 점이 있습니다. 이러한 병원성 mutation을 지닌 사람이라도 모두가 DCM을 겪지는 않습니다. 일부 보유자는 평생 건강하게 지냅니다. 이는 rare mutation 하나가 전체 이야기의 전부가 아님을 말해 줍니다.

### 양적유전 위험

**14,000명이 넘는 DCM 환자**와 **100만 명 이상의 대조군**을 비교한 대규모 GWAS는 DCM과 연관된 **80개 GWAS 연관 영역**(genomic loci)을 찾아냈습니다([Zheng et al. 2024, Nature Genetics](https://doi.org/10.1038/s41588-024-01952-y)). 이들은 앞 장에서 다룬 작은 효과의 common variant입니다.

이 80개 연관 영역 각각은 홀로 위험을 아주 조금 높일 뿐이지만 모두 모이면 효과가 축적됩니다. DCM용 polygenic score(PGS)를 계산했을 때 **상위 1%** PGS 집단의 DCM 오즈(odds)는 분포 중간층의 **약 3.8배**, 최하위 1% 집단의 약 7배였습니다.

### Modifier와 multi-hit model

여기서 이야기가 한층 더 흥미로워집니다. 병원성 rare variant를 가진 사람들 가운데에서도 PGS가 높은 사람이 낮은 사람보다 DCM을 겪을 가능성이 훨씬 높았습니다.

다시 말해 양적유전 배경(polygenic background)이 rare mutation의 침투도(penetrance)에 영향을 미칩니다. Rare mutation은 홀로 작동하지 않으며 genome 전역에 퍼진 common variant의 누적 효과에 영향을 받습니다.

<iframe src="../assets/animations/polygenic-penetrance.html" title="양적유전 배경이 rare variant의 침투도를 바꾸는 원리" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![양적유전 배경이 rare variant의 침투도를 바꾸는 원리](../assets/animations/polygenic-penetrance.png)

</iframe>

이 애니메이션은 *TTN* 한 copy에 동일한 유형의 rare variant인 protein-truncating variant(PTV, 정상적인 전장 단백질의 생성을 방해하는 variant)를 지녔지만 양적유전 배경이 서로 다른 두 사람으로 시작합니다. 두 사람과 risk allele 수, common variant 위치는 이해를 돕기 위한 예시입니다. 마지막 두 집단의 수치는 실제 발표된 자료를 사용했습니다. DCM 유전자의 병원성 rare variant를 지닌 UK Biobank 참여자 1,546명 가운데 polygenic score 하위 20% 집단에서는 1.7%만 DCM을 보인 반면 상위 20% 집단에서는 7.3%가 DCM을 보였습니다([Zheng et al. 2024, Nature Genetics](https://doi.org/10.1038/s41588-024-01952-y)). 이들 보유자의 대부분은 *TTN*의 protein-truncating variant를 가지고 있었습니다.

일부 DCM 환자는 서로 다른 심근병증 관련 유전자에 **여러 개의 rare variant**를 동시에 지니기도 합니다([Hershberger et al. 2021, Circulation Research](https://pmc.ncbi.nlm.nih.gov/articles/PMC8158434/)). 한 번의 큰 타격이 아니라 여러 번의 작은 타격이 쌓이는 multi-hit model 방식입니다. 각 variant 하나만으로는 질환을 일으키기에 부족하지만 함께 모여 역치를 넘어섭니다.

### 임상 유전자 패널의 한계

임상 유전자 패널에서 흔히 검사하는 약 51개 후보 유전자의 근거를 체계적으로 평가한 결과 단일 유전자성 DCM(monogenic DCM)을 유발한다는 확정적, 강력 또는 중등도 근거가 확인된 유전자는 **약 19개**에 불과했습니다([Jordan et al. 2021, Circulation](https://pmc.ncbi.nlm.nih.gov/articles/PMC8247549/)). 이는 가장 잘 알려진 "DCM 유전자"들조차 전체 환자 중 일부만 설명한다는 뜻입니다.

그렇다면 나머지 환자는 어떨까요? 양적유전 위험(polygenic risk), 아직 충분히 규명되지 않은 유전자의 rare variant, 그리고 바이러스 감염이나 음주 같은 환경 요인이 복합적으로 작용합니다.

### 기능적 수렴

이처럼 유전적 다양성이 크지만 그 바탕에는 하나의 통합된 흐름이 있습니다. Rare variant 연구와 GWAS에서 밝혀진 유전자들은 모두 **근육 구조**(근절인 sarcomere와 세포골격인 cytoskeleton), **세포 접착**(cell adhesion, 심장 세포들이 결합하는 방식), **세포외기질**(extracellular matrix, ECM, 심장을 지탱하는 뼈대)이라는 특정 생물학적 경로로 기능적 수렴(functional convergence)을 보입니다.

이 유전자들 중 다수는 **심근세포**(cardiomyocyte, 심장 근육세포)와 **섬유아세포**(fibroblast, ECM을 만드는 세포)에서 높은 발현 수준을 보입니다. 따라서 환자마다 지닌 유전적 variant는 달라도 결국 같은 핵심 기전을 손상시키는 경우가 많습니다.

마치 여러 갈래의 길이 한 목적지로 모이는 것과 같습니다. 출발점은 달라도 모두 심장 근육 기능 장애로 수렴합니다.

---

## 사례 2: 알츠하이머병

**알츠하이머병**(Alzheimer's disease, AD)은 가장 흔한 치매 원인으로 점진적인 기억 상실, 인지 저하, 그리고 아밀로이드 플라크(amyloid plaque)와 신경섬유 엉킴(neurofibrillary tangle) 같은 뇌 병리가 특징입니다. 그 유전적 조성 역시 마찬가지로 복잡합니다.

### 조기 발병 가족성 알츠하이머병의 rare mutation

알츠하이머병 전체 사례 중 1% 미만이라는 아주 작은 비율은 *APP*, *PSEN1*, *PSEN2* 세 유전자의 **침투도가 매우 높은 rare mutation**으로 발생합니다. 이 mutation들은 65세 이전, 때로는 30대나 40대에 증상이 시작되는 조기 발병 가족성 AD(early-onset familial AD)를 일으킵니다. 이러한 mutation을 지니면 발병 위험이 거의 100%에 가깝지만 이는 예외적인 경우에 속합니다.

### *APOE* ε4 allele

60대, 70대 이후에 나타나는 흔한 형태인 후기 발병 AD(late-onset AD)에서 가장 큰 유전적 위험 요인은 *APOE* ε4 allele입니다. *APOE*에는 ε2, ε3, ε4 세 가지 주요 형태가 있습니다. ε4 allele은 **한 copy를 지니면 약 3배**, **두 copy를 지니면 약 12배**까지 AD 위험을 높입니다.

*APOE* ε4는 common allele입니다. 유럽 유전적 계통(European ancestry) 집단에서 전체 *APOE* allele의 약 15%를 차지하므로 대략 네 명 중 한 명이 최소 한 copy를 지닙니다([gnomAD](https://gnomad.broadinstitute.org/variant/19-44908684-T-C?dataset=gnomad_r4)). 희귀한 *APP*, *PSEN1*, *PSEN2* mutation과 달리 ε4는 발병을 확정 짓지 않습니다. ε4를 지니고도 평생 알츠하이머병에 걸리지 않는 사람이 많고 ε4가 없는데도 발병하는 사람도 많습니다. 결정론적 원인이 아니라 강력한 위험 요인입니다.

### 양적유전 배경

대규모 GWAS 메타분석을 통해 효과가 더 작은 수많은 추가 GWAS 연관 영역이 규명되었습니다. 이 variant들은 **면역 기능**(특히 뇌의 상주 면역세포인 microglia), **지질 대사**(뇌가 콜레스테롤과 여러 지질을 처리하는 방식), **세포내이입**(endocytosis, 세포가 외부 물질을 안으로 받아들이는 과정)과 관련된 경로를 가리킵니다([Bellenguez et al. 2022, Nature Genetics](https://doi.org/10.1038/s41588-022-01024-z), [Andrews et al. 2023, EBioMedicine](https://doi.org/10.1016/j.ebiom.2023.104511), **그림19-1**).

![Minor allele frequency와 효과 크기별로 표시한 알츠하이머병 위험 variant](../assets/figures/Andrews2023-EBioMed-Fig1.jpg)

**그림 19-1. Allele 빈도와 효과 크기의 스펙트럼 전반에 걸쳐 분포하는 알츠하이머병 위험 variant.** 각 점은 하나의 유전적 variant 또는 *APOE* genotype을 나타냅니다. 가로축은 전 세계 집단에서의 minor allele frequency(MAF, 특정 집단에서 상대적으로 빈도가 낮은 allele의 빈도)를, 세로축은 해당 variant 또는 genotype과 질환 간 연관성의 효과 크기를 odds ratio(OR)로 나타냅니다. *APP*, *PSEN1*, *PSEN2*의 병원성 mutation은 매우 드물고 효과가 매우 큰 왼쪽 위에 자리하며 *TREM2* R47H 같은 rare variant는 중간 크기의 효과를 보입니다. 대부분의 GWAS variant는 흔하고 효과가 작은 오른쪽 아래(아래 패널에 확대 표시)에 모여 있는 반면 *APOE* ε4는 흔하면서도 영향력이 큰 독보적 위치에 놓입니다. Source: Andrews, S. J. et al. (2023). The complex genetic architecture of Alzheimer's disease: novel insights and future directions. *EBioMedicine*, 90:104511 ([DOI](https://doi.org/10.1016/j.ebiom.2023.104511)). License: CC BY-NC-ND 4.0.

### 수렴 경로: microglia의 efferocytosis

유전적 복잡성에도 불구하고 관여 유전자 중 다수는 **microglia의 efferocytosis**(microglial efferocytosis, 사멸세포를 인식하고 포식하여 제거하는 과정)라는 특정 생물학적 과정으로 수렴합니다. 이는 뇌의 상주 면역세포인 microglia가 죽은 세포와 잔해를 인식해 제거하는 과정입니다.

Microglia를 뇌의 청소부로 생각해 보십시오. 뇌를 순찰하며 손상된 신경세포, 아밀로이드 같은 단백질 응집체, 기타 세포 노폐물을 찾아냅니다. 노폐물을 발견하면 삼켜 소화하고 구성 성분을 재활용합니다. 이 과정을 efferocytosis(말 그대로 죽은 세포를 인식해 포식하고 제거하는 과정)이라고 합니다.

문제는 rare variant와 common variant를 막론하고 많은 AD 위험 유전자가 바로 이 과정에 영향을 미친다는 점입니다. *TREM2*, *ABCA1*, *APOE*, *LPL* 등의 유전자는 efferocytosis의 서로 다른 단계에 관여합니다.
1. 손상된 세포 표면의 "나를 먹어 달라"는 신호(예: 포스파티딜세린, phosphatidylserine) 감지
2. 잔해를 포식소체(phagosome) 안으로 삼키기
3. 리소좀(lysosome) 융합을 통한 물질 소화
4. 콜레스테롤 같은 대사 부산물 처리

이 제거 체계가 손상되면 아밀로이드와 독성 단백질이 쌓여 신경퇴행(neurodegeneration)을 촉진합니다(**그림19-2**).

<iframe src="../assets/animations/microglia-efferocytosis.html" title="Microglia가 잔해를 제거하는 과정과 알츠하이머병 위험 유전자의 기능 이상이 이를 멈추는 지점" loading="lazy" style="display:block;width:100%;height:569px;margin:1.5em 0 1em;border:0">

![Microglia가 잔해를 제거하는 과정과 알츠하이머병 위험 유전자의 기능 이상이 이를 멈추는 지점](../assets/animations/microglia-efferocytosis.png)

</iframe>

이 애니메이션은 먼저 잔해 조각 하나가 네 단계를 모두 통과하는 과정을 보여 준 뒤 네 개의 세포를 나란히 실행합니다. 그중 세 세포에서는 각기 다른 유전자 하나의 기능 이상이 한 단계를 약화시킵니다. *TREM2*의 기능 이상은 표적 인식을, *GRN*의 기능 이상은 리소좀 내 분해를, *ABCA1*의 기능 이상은 콜레스테롤 배출을 저해합니다. 세포 내부의 실패 방식은 서로 다르지만 세 세포 바깥에는 모두 잔해와 아밀로이드가 쌓입니다. 이 그림은 모식도로 분자를 확대해 그렸으며 축적 속도는 이해를 돕기 위한 예시입니다.

![Microglia의 efferocytosis 경로로 수렴하는 알츠하이머병 위험 유전자](../assets/figures/Andrews2023-EBioMed-Fig3.jpg)

**그림 19-2. Microglia의 efferocytosis로 수렴하는 우선순위가 높은 알츠하이머병 위험 유전자.** Rare variant와 common variant를 아우르는 다수의 알츠하이머병 위험 유전자가 microglia가 죽은 세포와 잔해를 제거하는 과정인 efferocytosis로 수렴합니다. 서로 다른 유전자가 표적 인식(*TREM2*), 잔해 포식, 리소좀 내 물질 분해, 성분 재활용(*ABCA1*, *APOE*, *LPL*을 통한 콜레스테롤 대사) 등 각기 다른 단계에 영향을 미칩니다. 이러한 기능적 수렴은 손상된 microglia의 제거 기능이 면역 이상, 지질 대사, 신경퇴행을 잇는 핵심 허브임을 보여 줍니다. Source: Andrews, S. J. et al. (2023). The complex genetic architecture of Alzheimer's disease: novel insights and future directions. *EBioMedicine*, 90:104511 ([DOI](https://doi.org/10.1016/j.ebiom.2023.104511)). License: CC BY-NC-ND 4.0.

### 복합 위험 모형

후기 발병 알츠하이머병은 rare variant(그리고 효과 크기 면에서 거의 rare variant처럼 작용하는 *APOE* ε4 동형접합 상태, 즉 homozygosity), common variant의 누적 효과에 의한 양적유전 위험, 그리고 고혈압, 당뇨병, 심혈관 건강 같은 환경 및 혈관 요인이 결합한 복합 위험 모형(composite model of risk)의 영향을 받습니다.

최근 K-ROAD 컨소시엄 연구에서는 **복수의 유전적 위험 요인**을 가진 사람들을 분석했습니다. *APOE* ε4 보유자 중 높은 polygenic score나 structural variant를 함께 가진 사람은 amyloid burden(뇌에 존재하는 아밀로이드 병리의 양 또는 정도)이 더 높았고 높은 polygenic score를 함께 가진 사람은 기억력도 더 떨어졌습니다. 위험이 누적되는 것입니다([Kim et al. 2025, Nature Communications](https://doi.org/10.1038/s41467-025-59949-y), **그림19-3**).

![알츠하이머병에서 유전적 위험 요인이 amyloid burden과 인지 점수에 미치는 누적 영향](../assets/figures/KROAD2025-NatCommun-Fig5.png)

**그림 19-3. 알츠하이머병에서 amyloid burden과 인지 저하를 악화시키는 유전적 위험 요인의 누적.** 연구에서 정의한 유전적 위험 요인을 보유하지 않은 집단, 한 가지 위험 요인만 보유한 집단(rare non-coding variant 단독, structural variant 단독, 높은 polygenic score 단독, 또는 *APOE* ε4 단독), 그리고 2개 또는 3개의 위험 요인을 함께 지닌 집단 사이에서 유전적 위험 요인 수가 알츠하이머병 결과와 어떻게 연관되는지 보여 주는 바이올린 플롯(violin plot)입니다(p-value는 각 보라색 집단을 위험 요인 비보유 집단과 비교한 값). *APOE* ε4 단독, 2개 요인, 3개 요인 집단은 아밀로이드-β(Aβ) burden이 더 높고 인지 기능이 낮으며(낮은 K-MMSE 점수) 치매 중증도가 높고(높은 CDR-SB 점수) 언어 및 시각 기억력이 더 떨어졌지만 rare non-coding variant, structural variant, 높은 polygenic score 단독 집단은 위험 요인 비보유 집단과 유의한 차이를 보이지 않았습니다. *APOE* ε4 단독으로도 이미 큰 효과가 있으며 추가 요인들은 이를 지닌 사람에서 가장 두드러지게 작용해 복합 유전적 조성이 실제로 작동하는 모습을 보여 줍니다. Source: Kim, J. P. et al. (2025). Whole-genome sequencing analyses suggest novel genetic factors associated with Alzheimer's disease and a cumulative effects model for risk liability. *Nature Communications*, 16:4870 ([DOI](https://doi.org/10.1038/s41467-025-59949-y)). License: CC BY-NC-ND 4.0.

<iframe src="../assets/interactive/ch19-risk-accumulation.html" title="알츠하이머병의 아밀로이드 축적과 인지 저하를 단계별로 추적하는 다중 요인 위험 누적 인터랙티브 모형" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![APOE ε4, 높은 PGS, 희귀 변이, 구조 변이가 중첩될 때 아밀로이드 축적 상승과 인지 점수 하락을 이중 축으로 나타낸 화면](../assets/interactive/ch19-risk-accumulation.png)

</iframe>

*APOE* ε4 위에 높은 PGS, 희귀 변이, 구조 변이를 차례로 겹쳐 보면 다중 유전 요인이 아밀로이드-β 병리와 인지 저하를 누적 악화시키는 양상이 드러나며 동일한 *APOE* genotype 보유자 사이에서도 임상 경과가 크게 갈리는 이유를 설명합니다.

---

## 사례 3: 자폐스펙트럼장애(ASD)

**자폐스펙트럼장애**(autism spectrum disorder, ASD)는 아마도 우리가 다루는 질환 중 유전적으로 가장 이질적인 상태일 것입니다. 단일 질환이 아니라 다양한 유전적 원인을 지닌 신경발달 특성의 스펙트럼입니다.

### *De novo* variant

자폐 사례 중 상당수, 특히 매우 많은 지원이 필요한 수준 3(level 3)으로 분류되는 사례는 부모 어느 쪽에서도 물려받지 않고 새로 생긴 mutation인 *de novo* variant와 연관됩니다. 여기에는 다음이 포함됩니다.
- *De novo* protein-truncating variant(**dnPTV**): 조기 종결 코돈(premature stop codon) 등을 만들어 정상적인 전장 단백질의 생성을 방해하는 mutation
- *De novo* copy-number variant(**dnCNV**): 큰 규모의 DNA deletion이나 중복

이러한 variant는 주로 태아기와 출생 직후 뇌 발달에 관여하는 유전자를 손상시킵니다. 개별 mutation은 각각 드물지만 코호트 전체로 보면 이러한 사건이 자폐 사례의 상당한 비중을 설명합니다.

### 부모에게서 물려받은 rare variant

많은 자폐인은 부모에게서 물려받은 **rare variant**(inherited rare variant), 즉 missense mutation이나 regulatory variant를 지니고 있습니다. 이러한 variant를 전달한 부모 자신에게는 자폐 특성이 나타나지 않을 수도 있습니다. 각 variant는 홀로 질환을 일으키기에는 부족하지만 위험을 조금씩 높일 수 있습니다.

이를 흔히 "가산적 rare variant 모형(additive rare-variant model)"이라고 부릅니다. 양쪽 부모에게서 위험 variant를 몇 개씩 물려받아 효과가 쌓이면서 역치를 넘으면 ASD가 나타납니다.

### 양적유전 위험

Common SNP는 집단 내 자폐 **liability**(질환 발생의 기저에 존재한다고 가정하는 연속적인 잠재 소인) 분산의 일부를 설명하지만 그 비율인 SNP 기반 유전력(SNP-based heritability)의 추정치는 연구에 따라 다릅니다. 엄격하게 정의된 자폐를 다룬 스웨덴 연구에서는 약 49%로 추정했고([Gaugler et al. 2014, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC4137411/)) 더 큰 규모의 자폐스펙트럼장애 GWAS에서는 약 12%로 추정했습니다([Grove et al. 2019, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC6454898/)). 이들은 아주 작은 효과를 지닌 수천 개의 common allele이라는 전형적인 GWAS variant입니다. 다른 질환들과 마찬가지로 양적유전 위험은 rare variant의 영향에 modifier로 작용합니다.

### 증후군성 자폐

일부 자폐 사례는 알려진 유전 증후군의 일부인 증후군성 자폐(syndromic autism)로 나타납니다.
- **취약 X 증후군**(Fragile X syndrome, *FMR1*의 mutation)
- **레트 증후군**(Rett syndrome, *MECP2*의 mutation)
- **결절성 경화증**(Tuberous sclerosis, *TSC1* 또는 *TSC2*의 mutation)

이 경우에는 자폐 특성이 더 넓은 임상 양상의 일부로 동반됩니다. 증후군성 사례는 유전적 진단이 비교적 수월하지만 전체 ASD에서는 소수에 해당합니다.

### 성별 차이와 여성 보호 효과

자폐는 여성보다 **남성에서 약 4배 더 자주 진단**됩니다. 이를 설명하는 가설 중 하나는 여성이 자폐를 발현하려면 더 큰 genetic burden이 필요하다는 **여성 보호 효과**(female protective effect)입니다. 즉 여성은 임상 진단 역치를 넘지 않고도 더 많은 위험 variant를 견딜 수 있으며 실제로 자폐가 진단된 여성은 자폐가 진단된 남성보다 더 많은 rare variant나 더 높은 polygenic score를 지니는 경우가 많습니다.

<iframe src="../assets/animations/family-threshold.html" title="두 부모에게서 물려받은 rare variant가 자녀에게서 합산되는 과정" loading="lazy" style="display:block;width:100%;height:550px;margin:1.5em 0 1em;border:0">

![두 부모에게서 물려받은 rare variant가 자녀에게서 합산되는 과정](../assets/animations/family-threshold.png)

</iframe>

이 애니메이션은 자폐가 없는 두 부모의 rare variant가 세 자녀에게 전달되는 과정을 보여 줍니다. 여기에는 이 절에서 다룬 세 가지 개념인 합산되는 inherited variant, *de novo* variant, 그리고 여성의 더 높은 역치가 함께 담겨 있습니다. 동일한 세 variant를 물려받은 남매가 각자의 역치를 기준으로 서로 다른 쪽에 놓입니다. 효과 크기와 역치 높이는 이해를 돕기 위한 예시이며 염색체 세 쌍만 표시하고 교차(crossing over)는 생략했습니다.

이러한 성별 차이는 생물학적 요인(X 염색체 연관 유전자, 즉 X-linked gene과 호르몬 효과)에서 비롯될 수도 있고 자폐 여성의 발현 양상이 달라 과소 진단되는 진단적 요인 때문일 수도 있습니다.

### 기능적 수렴

수백 개의 서로 다른 유전자가 관여함에도 자폐 연관 variant들은 특정 생물학적 과정으로 수렴합니다.
- **신경세포 발달**(neuronal development, 뇌 발달 과정에서 신경세포가 생성되고 이동하는 과정)
- **시냅스 신호 전달**(synaptic signaling, 신경세포가 시냅스에서 신호를 주고받는 과정)
- **염색질 조절**(chromatin regulation, DNA가 포장되고 유전자가 켜지거나 꺼지는 방식)

이 유전자 중 다수는 대뇌피질이 형성되는 시기인 **태아 중기 피질 발달**(mid-fetal cortical development) 기간에 특히 활발하게 작용합니다. 이는 자폐가 특정 발달 시기의 교란에서 비롯되는 경우가 많음을 시사합니다([Willsey et al. 2013, Cell](https://pmc.ncbi.nlm.nih.gov/articles/PMC3995413/)). 이러한 *de novo*, rare, common variant는 성별에 따라 달라지는 **liability threshold model** 아래에서 합산되며(**그림19-4**) 소수의 유전자 발현 조절 및 시냅스를 통한 신경세포 간 신호 전달 경로로 수렴합니다(**그림19-5**).

![자폐에서 다수의 유전적 기여 요인과 성별 차이를 설명하는 liability threshold model](../assets/figures/Kim2025-MolCells-Fig3.jpg)

**그림 19-4. 자폐 liability threshold model 아래에서의 다중 유전적 기여 요인과 성별 차이 모형.** (A) Liability threshold model: 누적 genetic burden이 역치(빨간 점선)를 넘을 때 진단이 이루어집니다. 항아리는 역치에 도달하는 세 가지 경로를 보여 줍니다. *SCN2A*의 protein-truncating variant처럼 효과가 큰 *de novo* variant는 홀로 역치를 넘기에 충분할 수 있고 *NAV3*처럼 중간 효과의 rare variant는 추가 variant가 필요하며 효과가 작은 common variant는 아주 많은 수가 쌓여야 합니다. (B) 자폐의 성별 차이를 설명하는 두 모형으로 여성의 진단 역치가 더 높거나(Model 1) 남성에서 liability 분포의 폭이 더 넓을 수 있습니다(Model 2). Source: Kim, S. W. & An, J. Y. (2025). Advancing precision diagnosis in autism: Insights from large-scale genomic studies. *Molecules and Cells*, 48(8):100248 ([DOI](https://doi.org/10.1016/j.mocell.2025.100248)). License: CC BY-NC-ND 4.0.

![유전자 발현, 신경세포 간 신호 전달, 세포골격 및 기타 범주로 나눈 자폐 연관 유전자 102개의 기능적 분류](../assets/figures/Satterstrom2020-Cell-Fig4.jpg)

**그림 19-5. 유전자 발현 조절과 신경세포 간 신호 전달로 수렴하는 자폐 연관 유전자.** ASD 연관 유전자 102개의 기능적 분류(원문 그림의 패널 E): 58개는 유전자 발현 조절에 관여하며 이 범주에는 염색질 조절 인자(chromatin regulator)가 포함됩니다. 24개는 시냅스에서의 신경세포 간 신호 전달에 작용하며 9개는 세포골격과 연결되고 11개는 기타 기능을 수행합니다. 유전자들은 유전자 기능을 손상시키는 *de novo* variant가 ASD를 기준으로 모집된 대상자에서 더 자주 관찰되는 군(53개 유전자, 왼쪽)과 중증 신경발달 지연(neurodevelopmental delay)을 기준으로 모집된 대상자에서 더 자주 관찰되는 군(49개 유전자, 오른쪽)으로 나뉘며 수많은 개별 유전자가 소수의 공통 과정으로 이어짐을 보여 줍니다. Source: Satterstrom, F. K. et al. (2020). Large-scale exome sequencing study implicates both developmental and functional changes in the neurobiology of autism. *Cell*, 180(3):568–584.e23 ([DOI](https://doi.org/10.1016/j.cell.2019.12.036)). License: Used with attribution.

---

## 유전적 이질성과 생물학적 수렴

![확장성 심근병증, 알츠하이머병, 자폐의 복합 유전적 조성과 생물학적 수렴](../assets/figures/ch19_fig06_heterogeneity_convergence.png)

**그림 19-6. 세 복합 질환에서 서로 다른 유전적 경로가 공통된 생물학적 경로로 수렴하는 양상.** (a) 세 질환의 복합 유전적 조성: 확장성 심근병증(DCM, 임상 검사로 약 20–35%에서 유전적 원인 규명, 약 51개 패널 유전자 중 약 19개가 확정적, 강력, 또는 중등도 단일 유전자 근거를 갖춤, 80개 GWAS 연관 영역에서 양적유전 위험 상위 1%는 중간 40–60백분위 대비 약 3.8배, 최하위 1% 대비 약 7배의 오즈를 보이며 병원성 rare DCM 유전자 variant 보유자 1,546명에서 유병률(prevalence)이 PGS 하위 20% 집단 1.7%에서 상위 20% 집단 7.3%로 상승), 알츠하이머병(유럽 유전적 계통 집단에서 *APOE* ε4가 전체 *APOE* allele의 약 15%를 차지해 대략 4명 중 1명이 1개 이상 지니며 1 copy일 때 약 3배, 2 copy일 때 약 12배 위험 상승), 자폐스펙트럼장애(ASD, *de novo* 및 부모에게서 물려받은 rare variant, *FMR1*, *MECP2*, *TSC1*/*TSC2* 같은 증후군성 유전자, Grove et al. 2019의 약 12%에서 Gaugler et al. 2014의 약 49%에 이르는 common SNP 기반 유전력 추정치, 약 4:1의 남녀 진단 비율). (b) 각 질환에서 이질적인 variant들이 공통된 생물학적 허브로 수렴하는 기능적 수렴입니다.

한 걸음 물러나 전체 패턴을 살펴봅시다(**그림19-6**). DCM, 알츠하이머병, 자폐 세 질환 모두 서로 다른 환자가 서로 다른 원인 유전자나 variant를 지녔는데도 임상적으로 비슷한 결과에 도달하는 **유전적 이질성**(genetic heterogeneity)을 보입니다.

DCM에서는 어떤 환자가 *TTN* mutation을, 다른 환자가 높은 양적유전 위험을, 또 다른 환자가 서로 다른 유전자의 여러 rare variant를 지닐 수 있습니다. 하지만 모두 확장되고 약해진 심장을 갖게 됩니다.

알츠하이머병에서는 어떤 환자가 *APOE* ε4/ε4를, 다른 환자가 rare *TREM2* variant를, 또 다른 환자가 높은 양적유전 위험을 지닐 수 있습니다. 하지만 모두 아밀로이드 플라크가 쌓이고 신경세포를 잃게 됩니다.

자폐에서는 어떤 아이가 *de novo* CNV를, 다른 아이가 부모에게서 물려받은 여러 rare variant를, 또 다른 아이가 높은 양적유전 위험을 지닐 수 있습니다. 하지만 모두 사회적 소통과 반복 행동에서 차이를 보입니다.

바로 이것이 복합 질환의 역설입니다. **유전적 경로는 수없이 많지만 임상 결과는 공통됩니다.**

이 일이 어떻게 가능할까요? 바로 **생물학적 수렴**(biological convergence) 덕분입니다. 유전적 다양성에도 불구하고 variant들은 공통 경로로 모여듭니다.
- DCM: 근절 구조, 세포 접착, 세포외기질(ECM)
- 알츠하이머병: microglia의 제거 기능, 지질 대사, 아밀로이드 처리
- 자폐: 시냅스 신호 전달, 염색질 조절, 신경세포 발달

강물 체계를 떠올려 보십시오. 수많은 작은 시냇물이 산, 숲, 평야 등 각기 다른 곳에서 발원하지만 결국 같은 큰 강으로 흘러들어 바다에 이릅니다. 출발점은 이질적이지만 도착점은 하나로 수렴합니다.

<iframe src="../assets/interactive/ch19-pathway-convergence.html" title="확장성 심근병증, 알츠하이머병, 자폐에서 유전적 이질성이 공통 세포 경로로 수렴하는 인터랙티브 도식" loading="lazy" style="display:block;width:100%;height:620px;margin:1.5em 0 1em;border:0">

![DCM, 알츠하이머병, ASD의 이질적인 희귀 변이와 common 변이가 공통 생물학적 경로로 모이는 수렴 깔때기 화면](../assets/interactive/ch19-pathway-convergence.png)

</iframe>

확장성 심근병증(근절 구조와 세포외기질), 알츠하이머병(microglia의 efferocytosis와 지질 제거), 자폐(태아 중기 피질 시냅스 신호와 염색질 조절) 모두 이질적인 희귀 변이와 common 변이가 공통 세포 경로로 수렴하며 이는 개별 희귀 변이보다 공유 경로 병목을 겨냥하는 치료 전략의 근거가 됩니다.

### 복합 유전적 조성의 특징

유전적 조성을 복잡하게 만드는 핵심 특징을 정리해 봅시다.

**Locus 이질성**(locus heterogeneity): 서로 다른 locus의 variant가 동일하거나 유사한 표현형을 일으킬 수 있습니다. DCM에서 *TTN*, *LMNA*, *DSP*, *FLNC*의 mutation은 모두 심부전으로 이어집니다. 유전자는 달라도 결과는 비슷합니다.

**Allele 이질성**(allelic heterogeneity): *같은* 유전자 안에서도 서로 다른 mutation이 서로 다른 효과를 낼 수 있습니다. *TTN*의 missense mutation은 경미한 DCM을 일으킬 수 있는 반면 protein-truncating mutation은 심각한 조기 발병 질환을 유발합니다. 하나의 유전자 안에서도 다양성이 존재합니다.

**시간적 맥락**(temporal context): 유전자가 언제 작용하는가가 중요합니다. 많은 자폐 유전자처럼 태아 발달기에 중요한 유전자도 있고 알츠하이머병 위험 유전자처럼 성인기와 노년기에 작용하는 유전자도 있습니다. 작용 시기가 표현형을 결정짓습니다.

**성별 차이**: 남성과 여성의 유전적 취약성이 다를 수 있습니다. 자폐의 여성 보호 효과가 대표적입니다. 성호르몬, X 염색체 dosage(X 염색체 유전자의 copy 수와 기능적 발현량에 관련된 효과), 기타 요인이 유전적 위험에 영향을 미칩니다.

**침투도와 modifier**: 병원성 mutation을 가졌다고 해서 반드시 질환이 발병하지는 않습니다. Genotype이 표현형으로 이어질 확률인 침투도는 양적유전 배경, 다른 rare variant, 환경 요인의 영향을 받습니다.

**환경 상호작용**: 유전은 진공 속에서 작동하지 않습니다. 식단, 감염, 독소, 스트레스, 생활습관이 모두 유전적 위험과 상호작용합니다. 알츠하이머병에서는 혈관 건강이 유전적 위험에 영향을 미치며 DCM에서는 바이러스 감염이나 음주가 유전적 소인이 있는 사람에게서 질환을 촉발할 수 있습니다.

**경로 수렴**(pathway convergence): 이는 유전적 이질성의 이면입니다. 다양한 variant들이 공통된 생물학적 경로로 수렴하기 때문에 유전적 다양성에도 불구하고 임상적으로 비슷한 결과가 나타납니다.

따라서 **유전적 조성**은 단순한 설계도가 아니라 여러 요인이 상호작용하는 역동적 지형입니다. 서로 다른 사람이 각기 다른 경로를 거쳐 같은 질환에 도달하고 같은 유전적 variant도 맥락에 따라 서로 다른 효과를 냅니다(**그림19-7**).

![ASD, DCM, 알츠하이머병의 생애주기 작용 시기, 장기-세포 수렴 및 다중 요인 침투도 조절](../assets/figures/ch19_fig07_organ_lifespan_architecture.png)

**그림 19-7. 세 복합 질환의 생애주기 작용 시기, 장기-세포 수렴 및 다중 요인 침투도 조절.** (a) 자폐스펙트럼장애(ASD, 남색), 확장성 심근병증(DCM, 산호색), 알츠하이머병(AD, 청록색)에 걸쳐 작용 시기, 이질적인 유전 및 환경 입력, 표적 장기, 수렴 세포 및 세포 내 허브를 위에서 아래로 대응시킨 도식입니다. ASD에서는 *de novo* PTV 및 CNV, 부모 유래 rare variant, 증후군성 유전자(*FMR1*, *MECP2*, *TSC1*/*TSC2*), common SNP 기반 양적유전 소인(Grove et al. 2019 약 12%에서 Gaugler et al. 2014 약 49%)이 태아 중기 대뇌피질 발달 시기(Willsey et al. 2013)의 태아기 피질 신경세포, 시냅스 신호 전달, 염색질 조절로 수렴합니다. 성인기 DCM에서는 *TTN*, *LMNA*, *DSP*, *FLNC* 등의 영향력이 큰 rare variant(임상 유전 검사 규명률 약 20–35%, Hershberger et al. 2021; 약 51개 패널 유전자 중 약 19개가 확정적, 강력, 중등도 단일 유전자 근거, Jordan et al. 2021), 80개 GWAS 연관 영역(Zheng et al. 2024), 바이러스 감염 및 음주 같은 환경 촉발 요인이 성인 심장의 심근세포와 섬유아세포에서 근절 구조, 세포 접착, 세포외기질(ECM)로 수렴합니다. 노년기(60–70대 이후 발병; <1%는 *APP*, *PSEN1*, *PSEN2*에 의한 65세 미만 조기 발병 가족성) 알츠하이머병에서는 *APOE* ε4(유럽 계통 allele의 약 15%, 대략 4명 중 1명 보유, 1 copy 약 3배 및 2 copy 약 12배 위험), *TREM2*, 양적유전 GWAS 위험, 고혈압과 당뇨병 등 혈관 요인이 노화 뇌의 microglia efferocytosis, 아밀로이드-β(Aβ) 제거 및 리소좀 지질 대사로 수렴합니다(Andrews et al. 2023). (b) 동일한 1차 위험 variant(호박색 별표)를 지닌 인간 코호트에서의 다중 요인 침투도 및 역치 조절을 각 질환 열 아래에 정렬했습니다. ASD(왼쪽)에서는 동일한 유전 rare variant 조합을 지닌 남매가 성별에 따른 역치 차이로 서로 다른 결과에 놓이며(남녀 진단 비율 약 4:1, 더 높은 여성 역치, 넓은 남성 분포 또는 진단 차이 반영) DCM(가운데)에서는 병원성 rare DCM 유전자 variant(주로 *TTN* protein-truncating variant) 보유자 1,546명에서 유병률이 PGS 하위 20% 집단 1.7%에서 상위 20% 집단 7.3%로 높아지고(Zheng et al. 2024) 알츠하이머병(오른쪽)에서는 K-ROAD 코호트의 *APOE* ε4 보유자에서 높은 PGS 또는 구조 변이(SV)가 더해지면 Aβ 축적이 증가하고 높은 PGS가 동반되면 기억력 저하가 더욱 심화됩니다(Kim et al. 2025).

### Perturbation 실험을 통한 유전자 프로그램의 수렴 양상 규명

기존의 경로 분석(pathway analysis)은 GWAS 관련 유전자가 사전에 정리된 교과서적 목록과 얼마나 겹치는지 평가하므로 아직 기능적 주석이 충분히 이루어지지 않은 세포 프로그램이나 하류 *trans* 조절 연쇄 반응(downstream *trans*-acting cascades)을 놓칠 수 있습니다. 실험 자료로부터 이러한 숨겨진 조절 기전의 수렴 양상을 직접 규명하기 위해 2026년에 발표된 **Perturbscape** 프레임워크는 개별 유전자의 기능이나 발현을 체계적으로 변화시키는 perturbation(유전자 조작 등으로 생물학적 상태를 변화시키는 개입)을 가하고 수천 개의 단일세포에서 전사 반응을 읽어 내는 단일세포 CRISPR perturbation screen(Perturb-seq)을 contrastive gene program(전사 반응의 대비를 이용해 도출한 유전자 프로그램)과 Trait Relevance Score를 통해 GWAS 기반 유전력(heritability)과 연결합니다([Turhan et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.03.762080)). 적혈구 형질, LDL 콜레스테롤, 제2형 당뇨병, 자폐를 포함한 34개 복합 형질에 적용된 이러한 perturbation-induced gene program은 fine-mapping을 거친 GWAS 연관 영역과 rare-variant burden gene(rare variant의 집합적 효과를 평가하는 burden 분석에서 형질과의 연관성이 확인된 유전자)을 직접 연결하며 상류 조절 인자(upstream regulator)에서 하류 effector로 이어지는 *trans* 조절 경로도 함께 연결합니다. GWAS에서 발견된 common variant와 rare coding mutation이 서로 완전히 다른 유전자에 영향을 미치더라도 perturbation 실험으로 정의된 유전자 프로그램은 이들을 연결하는 공통의 세포 내 조절 회로를 드러냅니다.

---

## 유전적 조성 이해의 임상적 의의

유전적 조성을 이해하는 일은 임상의가 유전 검사(genetic testing)를 해석하고 환자를 상담하며 치료법을 설계하는 방식에 직접적이고 실질적인 영향을 미칩니다.

**유전 검사 해석**: DCM 환자에게서 *TTN* mutation을 발견했다고 해서 "진단 끝"이라고 단정할 수 없습니다. 환자의 양적유전 위험도 함께 고려해야 합니다. 병원성 *TTN* variant를 보유하더라도 PGS가 낮은 사람은 평생 증상이 나타나지 않을 수 있지만 PGS가 높은 보유자는 이른 나이에 중증 질환을 겪을 수 있습니다. Mutation은 전체 해답이 아니라 퍼즐의 한 조각입니다.

**유전 상담**(genetic counseling): 누군가에게 위험 variant를 지녔다고 알릴 때는 맥락이 중요합니다. 높은 양적유전 위험군에 속하는지, 다른 rare variant를 함께 지니는지, 가족력과 환경은 어떠한지 모두가 실제 위험을 좌우합니다.

**신약 개발**: 알츠하이머병의 microglia efferocytosis처럼 여러 유전적 variant가 같은 경로로 수렴한다면 그 경로는 매력적인 약물 표적이 됩니다. 개별 variant를 일일이 고칠 필요 없이 손상된 공통 경로의 기능을 북돋워 주면 됩니다.

**정밀 의학**(precision medicine): 유전적 조성을 이해하면 맞춤형 위험 예측과 치료가 가능해집니다. DCM 양적유전 위험이 높은 사람은 면밀히 추적 관찰하며 조기에 개입할 수 있고 rare variant와 높은 양적유전 위험을 함께 가진 사람에게는 더 적극적인 치료 전략을 세울 수 있습니다.

---

## 핵심 정리

대부분의 복합 형질과 질환은 영향력이 큰 rare variant, common variant에 의한 양적유전 위험, 그리고 발달 시기, 성별, 환경 노출 같은 맥락 의존성이 결합한 **복합 유전적 조성**을 따릅니다. 서로 다른 유전자에 걸친 locus 이질성과 같은 유전자 내의 allele 이질성을 모두 포함하는 **유전적 이질성** 때문에 같은 임상 진단을 공유하는 환자들도 서로 다른 유전적 경로를 거쳐 그 지점에 도달하는 경우가 많습니다.

동시에 위험 variant들은 유전적 조성의 여러 층위에 걸쳐 누적적으로 작용하고 침투도에 영향을 미칩니다. 확장성 심근병증에서는 polygenic score에 따라 *TTN* protein-truncating variant 보유자 중 DCM을 보이는 사람의 비율이 달라지고 알츠하이머병에서는 여러 유전 요인이 *APOE* ε4 보유자의 amyloid burden과 인지 저하를 가중하며 자폐에서는 rare, *de novo*, common allele의 효과가 누적되어 성별에 따라 서로 다른 liability threshold가 적용됩니다. 그럼에도 이러한 폭넓은 유전적 원인들은 핵심 생물학적 허브로 수렴합니다. DCM의 근절 구조, 세포 접착, 세포외기질 경로, 알츠하이머병의 microglia efferocytosis와 지질 제거 및 처리, 자폐의 염색질 조절과 시냅스 신호 전달이 대표적이며 Perturbscape 같은 perturbation 기반 프레임워크는 이제 수십 개 형질에서 fine-mapping을 거친 GWAS 연관 영역, rare-variant burden gene, *trans* 조절 경로를 직접 연결합니다.

이러한 수렴은 유전적 복잡성을 임상적 기회로 바꾸어 줍니다. 개별 mutation을 하나씩 수리하는 대신 이질적인 위험 요인들이 만나는 공통 생물학적 경로를 표적으로 삼아 치료할 수 있기 때문입니다. 3부에서는 단일 유전자 수준의 유전적 효과에서 출발해 양적유전 형질과 복합 질환의 유전적 조성까지 살펴보았으니 4부에서는 세대를 거쳐 인간 유전 변이를 빚어내는 집단유전학과 재조합의 힘, 즉 allele 빈도 동역학(allele frequency dynamics), 유전적 계통 구조(ancestry structure), 유전적 연관(linkage), 교차를 살펴봅니다.
