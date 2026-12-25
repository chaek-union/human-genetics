# 27장. *SCN2A* haploinsufficiency를 위한 CRISPRa 치료

활동전위(action potential)를 발화하려는 뉴런이 필요한 나트륨 채널(sodium channel)의 절반만 가지고 있는 상황을 떠올려 봅시다. 아예 작동하지 않는 것은 아니지만 반응이 둔해집니다. 신호는 약해지고 발화 시점은 어긋나며 신경회로 전체가 정상적으로 기능하는 데 어려움을 겪습니다. 이것이 바로 *SCN2A* haploinsufficiency에서 일어나는 현상입니다. Haploinsufficiency란 정상적으로 기능하는 allele이 하나만 남아 그 유전자 산물의 양이 정상적인 세포 기능을 유지하기에 부족한 상태를 말하며 이로 인해 뉴런은 정상적인 전기 활성을 만들어 내지 못합니다.

수십 년 동안 이런 유전적 문제에 대한 표준 접근법은 정상 카피를 새로 넣어 주는 유전자 대체 치료(gene replacement therapy)이거나 망가진 카피를 고치는 유전자 편집(gene editing)이었습니다. 그러나 유전자 대체 치료는 큰 물리적 장벽에 부딪힙니다. 단백질 코딩 서열(coding sequence, CDS) 길이가 약 6 kb인 *SCN2A*를 포함해 haploinsufficiency를 일으키는 신경발달장애(neurodevelopmental disorder, NDD) 유전자 227개 가운데 117개가 재조합 아데노 연관 바이러스(recombinant adeno-associated virus, rAAV) 벡터의 탑재 용량 한계(packaging capacity)인 약 4.7 kb를 넘기 때문입니다. *Nature*에 발표된 기념비적인 연구에서 Tamura 연구진은 다른 길을 택했습니다. 변이 유전자를 고치거나 대체하는 대신 **CRISPR 활성화**(CRISPR activation, CRISPRa)로 남아 있는 정상 카피의 발현을 끌어올린 것입니다([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

결과는 놀라웠습니다. 3.3 kb 크기의 소형 sadCas9-VP64 활성화 인자로 *Scn2a* 발현을 약 1.5배로 높이자 마우스 뉴런의 활동전위 특성과 시냅스 기능이 정상 수준으로 회복되었습니다. 치료받은 청소년기 *Scn2a*⁺/⁻ 마우스는 약물 유발 발작에 대한 감수성이 감소했고 야생형(wild-type, WT) 대조군에서도 발작 위험이 증가하지 않았으며 인간 *SCN2A*⁺/⁻ 뉴런에서도 반복 발화(repeated firing)와 축삭 초기 분절(axon initial segment, AIS) 가소성(plasticity)이 모두 회복되었습니다. 때로는 genome을 새로 고쳐 쓰는 것보다 손상되지 않은 내인성(endogenous) allele의 음량을 조절하는 편이 최선의 치료법이 될 수 있음을 보여 준 개념 증명(proof-of-concept)입니다.

---

## *SCN2A*와 haploinsufficiency의 문제

*SCN2A*는 뉴런의 흥분성(excitability)에 필수적인 전압 개폐 나트륨 채널(voltage-gated sodium channel)인 NaV1.2를 코딩합니다. 활동전위가 시작되면 나트륨 채널이 열려 Na⁺ 이온이 세포 안으로 빠르게 유입되면서 세포막이 탈분극(depolarization)되고 전기 신호가 전파됩니다. NaV1.2는 특히 초기 뇌 발달 단계와 특정 유형의 excitatory neuron(흥분성 신호를 전달하는 뉴런)에서 중요한 역할을 합니다.

Nonsense mutation, frameshift, 또는 splice-site variant로 인해 *SCN2A*의 기능성 카피 하나가 기능을 상실하면 개념적으로 정상의 약 50% 수준에 해당하는 NaV1.2 단백질만 생성됩니다. 이처럼 정상적으로 기능하는 카피 하나만으로는 정상적인 뉴런 발화를 유지하기에 부족한 상태를 **haploinsufficiency**라고 합니다(**표27-1**).

**표 27-1. 이배체(diploid) *SCN2A* 발현과 haploinsufficiency의 비교.**

| 상태 | Allele 1 | Allele 2 | 총 NaV1.2 단백질량과 뉴런 기능에 미치는 영향 |
|-------|----------|----------|------------------------------------------|
| **정상**(정상적으로 기능하는 allele 두 개) | *SCN2A*(50%) | *SCN2A*(50%) | 단백질 100% → 정상 뉴런 발화 |
| **Haploinsufficiency**(정상적으로 기능하는 allele 한 개) | *SCN2A*(50%) | Loss-of-function(0%) | 단백질 50% → 저흥분성(발달 지연, 자폐스펙트럼장애, 지적장애, 역설적 발작) |

그 결과는 무엇일까요? 뉴런이 저흥분성(hypoexcitability) 상태가 됩니다. 발화 빈도가 줄고 활동전위가 약해지며 빠르고 협응된 신경망 활동에 참여하기 어려워집니다. 임상적으로 *SCN2A* haploinsufficiency는 발달 지연(developmental delay), 자폐스펙트럼장애(autism spectrum disorder, ASD), 지적장애(intellectual disability)를 일으키는 경우가 많으며 일부 아동에서는 치료가 까다로운 뇌전증(epilepsy)이나 역설적 발작(paradoxical seizures)으로도 이어집니다.

그러나 여기에 핵심이 있습니다. 남아 있는 *SCN2A* allele 자체는 완벽하게 정상입니다. 단지 기능을 잃은 카피의 몫까지 보충할 만큼 단백질을 충분히 만들지 못할 뿐입니다. 따라서 질문은 자연스럽게 이렇게 바뀝니다. *남아 있는 정상 카피가 더 열심히 일하게 만들 수 있을까요?*

---

## 서로 다른 *SCN2A* variant의 유형

CRISPRa를 본격적으로 살펴보기 전에 *SCN2A* variant에는 여러 유형이 있으며 각 유형이 전기생리학(electrophysiology) 및 임상 표현형(clinical phenotype) 측면에서 매우 다른 문제를 일으킨다는 점을 분명히 짚어 둘 필요가 있습니다(**표27-2**).

**표 27-2. *SCN2A* variant의 기능적 분류와 상반된 전기생리학적 및 임상적 효과.**

| Variant 분류 | 기전 | 채널 활성 | 뉴런 기능에 미치는 영향 | 임상 표현형 | 예시 |
|---------------|-----------|------------------|-----------------|-------------------|----------|
| **Loss-of-function(LoF)** | 조기 종결, frameshift, 스플라이싱 결함(splice defect), 단백질 안정성을 저하시키는 missense variant | 감소 또는 소실 | **저흥분성**(뉴런이 정상적으로 발화하지 못함) | 발달 지연, ASD, 역설적 발작 | Nonsense, frameshift indel, 핵심 splice site |
| **Gain-of-function(GoF)** | 활성화 증가, 불활성화 장애(impaired inactivation) | 과도하거나 지속됨 | **과흥분성**(hyperexcitability, 뉴런이 과도하게 발화함) | 영아기에 시작되는 발작, 뇌전증성 뇌병증(epileptic encephalopathy) | 전압 센서(voltage sensor) 또는 불활성화 게이트(inactivation gate)의 missense |
| **부분 LoF**(Partial LoF) | 전도도(conductance) 감소, 개폐 특성(gating) 변화 | 중간 수준 | **경미한 저흥분성** | 다양함(잔존 기능에 따라 달라짐) | 일부 missense variant |

**Loss-of-function(LoF) variant**는 채널 활성을 떨어뜨리거나 없앱니다. 여기에는 다음 유형이 포함됩니다.
- 조기 종결 코돈(premature stop codon)을 도입하는 nonsense mutation
- 해독틀(reading frame)을 깨뜨리는 frameshift indel
- 필수 엑손(exon)을 건너뛰게 만드는 splice-site mutation
- 단백질을 불안정하게 만들거나 나트륨 전도 능력을 막는 일부 missense variant

일반적으로 LoF variant는 뉴런이 제대로 발화하지 못하는 **저흥분성**을 유발하며 이는 발달 지연과 때로는 역설적 발작으로 이어집니다(한 가지 유력한 이유는 NaV1.2가 각 활동전위를 종료시키는 칼륨 채널의 활성화에도 기여하기 때문입니다).

반면 **gain-of-function(GoF) variant**는 대개 채널이 너무 쉽게 열리거나 너무 오래 열려 있게 만듭니다. 이는 뉴런이 과도하게 발화하는 **과흥분성**을 일으켜 영아기에 시작되는 발작을 유발합니다([Ben-Shalom et al. 2017, Biological Psychiatry](https://doi.org/10.1016/j.biopsych.2017.01.009)).

2025년 연구는 LoF variant로 인한 *SCN2A* haploinsufficiency에 초점을 맞추었습니다. 전기생리학 실험 결과 정상적으로 기능하는 *Scn2a* allele을 하나만 지닌 마우스 뉴런은 열리는 나트륨 채널 수가 적은 만큼 예상대로 활동전위가 더 느리게 상승했습니다. 흥분성 시냅스(excitatory synapse) 역시 더 약했습니다(**그림27-1**).

![전전두피질 CRISPRa 전달이 Scn2a haploinsufficiency 마우스에서 활동전위, 시냅스, 수상돌기 가시를 회복시키는 결과](../assets/figures/Tamura2022-bioRxiv-Fig2.jpg)

**그림 27-1. 전전두피질(prefrontal cortex) CRISPRa 치료에 의한 *Scn2a* haploinsufficiency 뉴런의 기능 회복(rescue).** (A, B) 방법 개요: 활성화 인자 VP64가 융합된 dCas9과 *Scn2a* 프로모터(promoter)를 표적으로 삼는 가이드 RNA(guide RNA, gRNA)를 두 개의 아데노 연관 바이러스(adeno-associated virus, AAV)에 담아 생후 30–40일(P30–40) 마우스의 내측 전전두피질(medial prefrontal cortex, mPFC)에 주사합니다. (C) Haploinsufficiency 마우스(*Scn2a*⁺/⁻, 보라색)의 주사 반구에서 *Scn2a* mRNA가 비주사 반구 수준의 약 1.5배로 증가하는 반면 빈 벡터(empty vector, 분홍색)는 효과가 없습니다. (D) 나트륨 채널 수에 따라 결정되는 활동전위의 최대 상승 속도(peak dV/dt)는 미치료 *Scn2a*⁺/⁻ 뉴런(청록색)에서 야생형 뉴런(검은색)보다 느리지만 CRISPRa 치료 후 야생형 수준으로 회복됩니다(보라색). (E–G) 치료는 흥분성 시냅스 강도(AMPA:NMDA 비율)(E), 원위 수상돌기의 칼슘 신호(F), 수상돌기 가시(dendritic spine)의 형태와 수(G)도 함께 회복시킵니다. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

---

## CRISPRa의 개념과 작동 원리

CRISPRa는 **CRISPR 활성화**(CRISPR activation)의 약자입니다. 이를 이해하기 위해 먼저 일반적인 CRISPR–Cas9부터 살펴봅시다.

표준 genome 편집에서 Cas9은 분자 가위입니다. 어디를 자를지 알려 주는 가이드 RNA를 제공하면 Cas9이 DNA에 이중 가닥 절단(double-strand break, DSB)을 만듭니다. 세포가 절단 부위를 수복하려 할 때 이 수복 과정을 이용해 mutation을 도입하거나 교정할 수 있습니다.

하지만 Cas9이 *반드시* DNA를 잘라야 하는 것은 아닙니다. Cas9의 촉매 아미노산 잔기(catalytic residues)를 변이시키면 가이드 RNA의 표적 부위 DNA에는 여전히 결합하지만 절단하지는 못하는 **dCas9**(dead Cas9)을 얻을 수 있습니다. dCas9은 DNA 절단 활성을 잃었지만 표적 DNA에 결합하는 능력은 유지하므로 여기에 다른 기능성 단백질을 융합하면 DNA 서열을 편집하지 않고도 유전자 활성을 조절할 수 있는 프로그래밍 가능 플랫폼이 됩니다(**그림27-2**).

![표준 CRISPR-Cas9 이중 가닥 절단 편집, CRISPRa dCas9-VP64 활성화, CRISPRi dCas9-KRAB 억제의 기전 비교](../assets/figures/ch27_fig02_crispr_systems_comparison.png)

**그림 27-2. 표준 CRISPR–Cas9, CRISPRa, CRISPRi의 기전 비교.** (a) 표준 CRISPR–Cas9(산호색)은 가이드 RNA(gRNA)의 안내를 받는 촉매 활성 Cas9을 사용해 DNA 두 가닥을 모두 절단(이중 가닥 절단, DSB)합니다. 세포의 DNA 수복(DNA repair) 과정에서 mutation이 도입되어 영구적인 DNA 서열 변화가 생깁니다. (b) CRISPR 활성화(CRISPRa, 청록색)는 촉매 불활성 Cas9(dCas9)에 VP64 같은 전사 활성화 인자(transcriptional activator)를 융합해 프로모터에 위치시킴으로써 전사인자(transcription factor, TF)와 RNA 중합효소 II(RNA polymerase II, Pol II)를 불러모아 DNA 서열을 바꾸지 않고 mRNA와 단백질 산출을 늘립니다. (c) CRISPR 억제(CRISPR interference, CRISPRi, 남색)는 dCas9에 KRAB 같은 억제인자를 융합해 프로모터에 배치함으로써 입체적 방해(steric hindrance)에 의한 접근 차단을 일으켜 DNA는 그대로 둔 채 전사를 가역적으로 감소시킵니다.

**CRISPRa**는 dCas9에 전사 활성화 도메인(transcriptional activation domain)을 융합해 사용합니다. 여기에는 **VP64**나 p65처럼 크기가 작고 활성화 효과가 비교적 약한 인자도 있고 VP64, p65, Rta를 결합한 **VPR**처럼 더 강력한 다중 융합체도 있습니다. 이 복합체를 유전자의 프로모터로 안내하면 전사 기구(transcriptional machinery)가 모여들고 RNA 중합효소 활성이 높아집니다. 그 결과 해당 유전자에서 더 많은 mRNA가 생성되고 단백질 수준이 올라갑니다.

음량 조절 손잡이를 떠올려 보십시오. DNA 서열은 변하지 않지만 유전자의 산출량이 커집니다. 본질적으로 정상 allele에서 나오는 신호를 증폭하는 원리입니다.

다만 이 방식은 양쪽 allele의 전사를 동시에 증가시킵니다. 가이드 RNA는 프로모터 서열을 인식하며 프로모터보다 하류에 위치한 유전자 내부의 nonsense 또는 frameshift variant는 이 프로모터 서열에 영향을 주지 않기 때문입니다. 아래 애니메이션은 한 뉴런 안에서 두 allele이 어떻게 반응하는지 보여 줍니다. 양쪽 모두에서 전사가 증가하지만 nonsense-mediated mRNA decay(NMD)가 일어나는 경우 조기 종결 코돈을 포함하는 전사산물(transcript)은 대부분 정상적인 전장(full-length) 채널 단백질을 생성하지 못하고 분해되므로 추가되는 NaV1.2는 정상 allele에서 나옵니다. 또한 이 때문에 대상 variant는 반드시 순수한 loss-of-function이어야 합니다. 변이 allele이 유해한 단백질을 만든다면 CRISPRa가 그 유해 단백질까지 더 많이 만들어 버리기 때문입니다([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

<iframe src="../assets/animations/crispra-both-alleles.html" title="CRISPRa가 양쪽 SCN2A allele을 모두 활성화하지만 정상 allele만 NaV1.2 채널을 늘리는 원리" loading="lazy" style="display:block;width:100%;height:530px;margin:1.5em 0 1em;border:0">

![CRISPRa가 양쪽 SCN2A allele을 모두 활성화하지만 정상 allele만 NaV1.2 채널을 늘리는 원리](../assets/animations/crispra-both-alleles.png)

</iframe>

**CRISPR 억제**(CRISPRi)는 반대로 작동합니다. dCas9에 KRAB 같은 억제 단백질을 융합해 전사를 차단합니다. dCas9 복합체가 프로모터 위에 바리케이드처럼 앉아 RNA 중합효소가 유전자에 접근하지 못하게 막으면서 발현량이 감소합니다.

CRISPRa와 CRISPRi는 모두 DNA 서열을 바꾸지 않는 **전사 및 후성유전학적 조절 도구**(epigenetic tool)입니다. 유전 암호를 다시 쓰지 않고 그 암호를 얼마나 많이 읽어 들일지만 조절합니다.

---

## CRISPRa를 이용한 *SCN2A* haploinsufficiency의 기능 회복

2025년 연구에서 입증한 내용은 다음과 같습니다([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w)).

연구진은 야생형 *Scn2a* allele 하나와 비기능성 allele 하나를 지닌 마우스를 사용했습니다. 이 마우스의 대뇌피질 피라미드 뉴런(pyramidal neuron)은 활동전위 상승이 느리고 흥분성 시냅스가 약했으며 발작 유발 약물인 4-아미노피리딘(4-aminopyridine, 4-AP)에 더 민감했습니다. 물론 이 마우스가 인간 질환의 모든 특징을 그대로 모사하지는 않으며 특히 뚜렷한 행동 변화를 안정적으로 포착하기는 어려웠습니다.

5단계 실험 설계는 마우스 뇌, 신경회로, 인간 줄기세포 유래 뉴런 검증을 모두 아우릅니다(**그림27-1**, **그림27-3**, **그림27-4**).

1. **Haploinsufficiency 마우스 특성 규명**: *Scn2a*⁺/⁻ 마우스의 치료 전 전기생리학적 특성과 뇌파(electroencephalogram, EEG) 지표를 측정하여 기준값(baseline)을 설정합니다(느린 활동전위, 약한 시냅스, 4-AP 투여 후 증가한 발작 활동).
2. **CRISPRa 시스템 설계**: 3.3 kb 크기의 소형 sadCas9-VP64 활성화 인자와 *Scn2a* 프로모터를 표적으로 삼는 가이드 RNA를 각각 별도의 재조합 아데노 연관 바이러스(rAAV) 벡터에 탑재하여 CRISPRa 시스템을 구성합니다.
3. **치료 투여**: 청소년기 마우스(약 P30, P30–P40 범위)의 전전두피질에 뇌내 직접 주사하거나 혈액-뇌 장벽(blood-brain barrier, BBB)을 통과하는 AAV 캡시드(capsid) PHP.eB를 이용해 전신 주사(꼬리정맥 또는 안와 뒤 정맥 주사, retro-orbital injection)한 뒤 충분한 발현이 이루어지도록 최소 4주간 기다립니다.
4. **결과 측정**: *Scn2a* mRNA와 염색질 도메인 특이성(chromatin-domain specificity, 분자 수준), 활동전위 파형과 수상돌기 칼슘 신호(세포 수준), AMPA:NMDA 비율(시냅스 수준), 4-AP 투여 후 EEG(신경회로 수준)를 정량합니다.
5. **인간 세포 검증**: 정상적으로 기능하는 *SCN2A* allele을 하나만 지닌 인간 배아줄기세포(human embryonic stem cells, hESCs)에서 분화시킨 뉴런에서 반복 활동전위 발화와 축삭 초기 분절(AIS) 가소성을 검증합니다.

연구진은 *Scn2a* 프로모터 영역을 표적으로 삼는 가이드 RNA를 설계해 3.3 kb 소형 sadCas9-VP64 융합체와 함께 두 개의 별도 rAAV 벡터에 탑재했습니다. NaV1.2가 과도하게 만들어지는 것을 피하기 위해 활성화 효과가 비교적 약한 인자인 VP64를 선택했으며 전사체 프로파일링(transcriptional profiling) 결과 *Scn2a*가 속한 TAD(topologically associating domain, 내부 영역 간 chromatin 접촉 빈도가 상대적으로 높은 3차원 genome 영역) 내에서도 발현 증가가 *Scn2a*에 매우 특이적으로 국한됨이 확인되었습니다.

이 rAAV를 청소년기(약 P30) *Scn2a*⁺/⁻ 마우스의 전전두피질에 뇌내 주사하거나 PHP.eB를 통해 전신 전달한 뒤 최소 4주 후에 분자, 세포, 신경회로 효과를 측정했습니다.

### 마우스 뉴런에서의 결과

분자 분석과 전기생리학 기록은 치료를 받은 *Scn2a*⁺/⁻ 뉴런의 세포 및 시냅스 지표 전반에서 뚜렷한 기능 회복(rescue) 효과를 확인해 주었습니다(**표27-3**).

**표 27-3. CRISPRa 치료 후 *Scn2a*⁺/⁻ 마우스 피질 뉴런의 분자, 전기생리, 시냅스 회복 결과.**

| 측정 항목 | Haploinsufficiency(미치료) | CRISPRa 치료 후 | 회복 여부 |
|-------------|------------------------------|---------------|----------|
| *Scn2a* mRNA 수준 | 야생형(WT)의 약 50% | 약 1.5배로 증가(WT의 약 75%) | 부분 회복 |
| **활동전위의 최대 상승 속도(peak dV/dt)** | WT보다 느림 | WT 수준 | ✓ 회복됨 |
| **흥분성 시냅스 강도(AMPA:NMDA 비율)** | WT보다 낮음 | WT 수준 | ✓ 회복됨 |
| **원위 수상돌기 칼슘 신호** | 대부분 소실 | 회복됨 | ✓ 회복됨 |

- *Scn2a* mRNA가 같은 뇌의 미치료 반구 대비 약 1.5배로 증가했습니다. 정상 수준의 절반에서 출발했으므로 정상의 약 75%(4분의 3) 수준에 도달한 것입니다.
- 세포막에 존재하는 나트륨 채널 수를 반영하는 활동전위의 최대 상승 속도가 야생형 수준으로 되돌아왔습니다. 연구진은 이 지표를 사용했으며 나트륨 전류 자체를 직접 보고하지는 않았습니다.
- 흥분성 시냅스가 정상 강도를 되찾았습니다.
- 혈류를 통한 전신 주사도 뇌 직접 주사와 마찬가지로 전기생리학적 기능을 정상 수준 이상으로 과도하게 높이지 않으면서 활동전위 특성과 시냅스 기능을 효과적으로 회복시켰습니다(**그림27-3**).

![전신 AAV CRISPRa 전달이 마우스 뇌 전역에서 Scn2a haploinsufficiency 뉴런의 기능을 회복시키고 야생형 뉴런의 전기생리학적 기능을 정상 수준 이상으로 과도하게 높이지 않는 결과](../assets/figures/Tamura2022-bioRxiv-Fig3.jpg)

**그림 27-3. 전기생리학적 기능을 정상 수준 이상으로 과도하게 높이지 않으면서 뉴런의 기능을 회복시키는 전신 CRISPRa 치료.** (A, B) P30 시점에 꼬리정맥으로 주사한 두 개의 AAV가 뇌 전체로 퍼진 모습입니다(mCherry, 빨간색). (C) 활동전위의 최대 상승 속도(peak dV/dt)는 미치료 *Scn2a*⁺/⁻ 뉴런(청록색)에서 낮지만 CRISPRa 치료 후 야생형 수준으로 돌아옵니다(보라색). (D) AMPA:NMDA 비율은 치료한 *Scn2a*⁺/⁻ 뉴런과 치료한 야생형 뉴런에서 비슷합니다. (E, F) 과도한 *Scn2a* 발현의 영향 평가: 컴퓨터 모형에서는 NaV1.2가 정상의 200%까지 늘어나면 peak dV/dt가 계속 증가할 것으로 예측하지만(E) 실제 야생형 뉴런에서는 CRISPRa가 *Scn2a* mRNA를 약 175%까지 올려도 peak dV/dt가 정상 수준에 머무르며(F) 세포가 세포막에서 기능하는 NaV1.2 양을 제한함을 시사합니다. (G–J) EEG 기록과 발작 유발 약물 펜틸렌테트라졸(pentylenetetrazol, PTZ)에 대한 반응은 네 집단에서 유사하게 나타납니다. 아래에서 설명하듯 2025년 논문에서는 대신 4-AP를 사용했습니다. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

### 신경회로 수준에서의 결과

전신 PHP.eB 전달은 야생형 대조군에 추가 seizure burden(발작 빈도와 지속 시간 등으로 평가하는 전체적인 발작 부담)을 유발하지 않으면서도 온전한 신경회로를 4-AP 유발 발작으로부터 보호했습니다(**표27-4**).

**표 27-4. *Scn2a*⁺/⁻ 마우스 전신 CRISPRa 치료 후 신경회로 수준의 발작 보호 및 야생형 마우스에서의 안전성 평가 결과.**

| 측정 항목 | Haploinsufficiency(미치료) | CRISPRa 치료 후 | 결과 |
|-------------|------------------------------|---------------|---------|
| **4-AP 투여 후 발작 활동** | WT보다 많은 발작기 극파(ictal spike) | 미치료 WT와 동일 | ✓ 보호됨 |
| **WT 마우스에서 4-AP 투여 후 발작 활동** | 해당 없음 | 미치료 WT와 동일 | ✓ 추가 위험 관찰되지 않음 |
| **사회성 및 기타 행동** | 이 마우스 모델에서 뚜렷한 변화 없음 | 평가하지 않음 | 남은 과제 |

- 4-AP는 칼륨 채널을 차단해 EEG에서 발작과 유사한 집단성 방전 양상인 ictal spike를 유발합니다. *Scn2a*⁺/⁻ 마우스는 야생형 마우스보다 ictal spike가 더 많이 나타났습니다.
- P30에 CRISPRa 치료를 받고 42–65일 뒤에 4-AP를 투여받은 마우스는 미치료 야생형 마우스와 같은 낮은 수준의 ictal spike만 보였습니다.
- CRISPRa를 투여받은 야생형 마우스에서는 4-AP 유발 발작이 늘어나지 않았습니다. 이는 세포막에서 기능하는 NaV1.2 채널의 양에 일정한 상한이 있어 mRNA 발현량이 다소 증가하더라도 그 효과가 완충될 가능성을 시사합니다.
- 이 모든 효과는 청소년기에 치료를 시작했음에도 불구하고 나타났습니다.

### 인간 세포에서의 결과

연구진은 정상적으로 기능하는 *SCN2A* allele을 하나만 지닌 인간 배아줄기세포에서 분화시킨 뉴런에서도 CRISPRa를 검증했습니다. 치료하지 않으면 이 뉴런들은 활동전위를 거의 발화하지 못했고 각 활동전위가 느리게 상승했으며 축삭 초기 분절(AIS) 가소성도 손상되어 있었습니다. CRISPRa 시스템을 형질도입(transduction)하자 *SCN2A* mRNA가 증가했고 뉴런들이 정상 세포만큼 많은 활동전위를 발화했으며 AIS 가소성도 야생형에 가까운 양상으로 회복되었습니다([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w); **그림27-4**).

![CRISPRa가 인간 배아줄기세포 유래 SCN2A haploinsufficiency 뉴런의 반복 활동전위 발화를 회복시키는 결과](../assets/figures/Tamura2022-bioRxiv-Fig4.jpg)

**그림 27-4. 인간 *SCN2A* haploinsufficiency 뉴런의 반복 발화를 회복시키는 CRISPRa.** (A) 실험 설계: 인간 배아줄기세포(hESC)에서 배양한 뉴런에 배양 30일차에 두 개의 CRISPRa 벡터를 전달하고 배양 65일차에 전기생리학적 기록을 수행합니다. (B) 배양된 뉴런(MAP2, 자홍색)과 이를 지지하는 교세포(glial cell, GFAP, 초록색)입니다. (C) 세 뉴런에 단계적으로 증가하는 동일한 전류 자극(50에서 200 pA)을 주입하면 *SCN2A*⁺/⁺ 뉴런(검은색)은 전류가 증가함에 따라 반복 발화하고 미치료 *SCN2A*⁺/⁻ 뉴런(청록색)은 한 번만 발화하며 CRISPRa 치료를 받은 *SCN2A*⁺/⁻ 뉴런(보라색)은 다시 반복 발화합니다. (D) 치료한 뉴런의 활동전위 횟수는 *SCN2A*⁺/⁺ 뉴런과 차이가 없으며 두 집단 모두 미치료 *SCN2A*⁺/⁻ 뉴런보다 더 많이 발화합니다. (E) CRISPRa는 peak dV/dt도 높이지만 *SCN2A*⁺/⁺ 수준보다는 낮게 유지됩니다. Source: Tamura, S. et al. (2022). CRISPR activation rescues abnormalities in SCN2A haploinsufficiency-associated autism spectrum disorder. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.03.30.486483)). License: CC BY-NC-ND 4.0.

이 결과는 해당 접근법이 마우스에만 국한되지 않고 인간 세포에서도 작동함을 입증한다는 점에서 중요합니다.

왜 약 1.5배로 증가하는 것만으로 충분할까요? 아래 애니메이션은 나트륨 채널 수만 서로 다른 세 모형 뉴런에 같은 전류를 주입합니다. 채널 수가 정상의 절반뿐이면 유입되는 Na⁺가 너무 적어 두 번째 활동전위를 발생시키지 못합니다. 절반에서 1.5배로 늘어난 4분의 3 수준에 도달하면 반복적인 활동전위 발화가 다시 가능해집니다. 파형은 모의실험 결과이지만 연구진은 인간 줄기세포 유래 뉴런에서 똑같은 양상을 기록했습니다.

<iframe src="../assets/animations/scn2a-dose-and-firing.html" title="나트륨 채널이 전체, 절반, 4분의 3 수준인 뉴런에 같은 전류를 주입한 결과" loading="lazy" style="display:block;width:100%;height:546px;margin:1.5em 0 1em;border:0">

![나트륨 채널이 전체, 절반, 4분의 3 수준인 뉴런에 같은 전류를 주입한 결과](../assets/animations/scn2a-dose-and-firing.png)

</iframe>

---

## 의의: Dosage restoration therapy

이 연구는 **dosage restoration therapy**라는 새로운 치료 개념을 제시합니다. 새로운 유전자 카피를 추가하거나 변이 allele을 교정하는 대신 내인성 정상 allele의 발현을 높여 부족한 기능성 유전자 산물의 양을 회복하는 치료 전략입니다.

손상되지 않은 내인성 allele의 발현을 높이는 방식은 기존의 유전자 대체나 DNA 절단 전략에 비해 여섯 가지 기전적 및 임상적 장점을 지닙니다(**표27-5**).

**표 27-5. CRISPRa 기반 dosage restoration therapy의 기전적 및 임상적 장점.**

| 장점 | 설명 | 임상적 이점 |
|-----------|-------------|------------------|
| **DNA 절단이 필요 없음** | CRISPRa는 이중 가닥 절단을 일으키지 않음 | 비표적(off-target) mutation이나 염색체 재배열(chromosomal rearrangement) 위험 감소 |
| **내인성 조절 유지** | 정상 allele이 본래 프로모터와 인핸서(enhancer)의 제어를 유지 | 발달 및 생리 신호에 맞춰 발현 조절 가능 |
| **조절 가능성과 가역성** | 효과는 dCas9이 발현되는 동안만 유지되나 마우스에서 AAV 벡터에 탑재된 유전자 발현은 1년 이상 지속 가능 | DNA 서열이 변하지 않아 원리상 가역적임 |
| **다양한 LoF mutation에 적용** | 다른 한쪽이 정상이면 한 allele을 완전히 불활성화하는 다양한 variant에 원리상 적용 가능 | 다양한 mutation 유형(nonsense, frameshift, splice-site mutation)을 단일 전략으로 대응 |
| **본래 단백질 보존** | 추가되는 채널이 환자 자신의 유전자에서 유래 | dCas9은 외래 단백질이지만 추가로 생성되는 채널 단백질은 면역학적으로 외래 단백질에 해당하지 않음 |
| **발달 후기에도 치료 개입 가능** | 청소년기에 치료를 시작해도 효과가 나타남 | 초기 발달기를 넘어선 넓은 치료 개입 가능 시기(therapeutic window) 확보 |

**1. DNA 절단이 필요 없음**  
CRISPRa는 이중 가닥 절단을 만들지 않으므로 비표적(off-target) mutation이나 염색체 재배열 위험이 낮습니다. Genome을 영구적으로 바꾸는 것이 아니라 유전자가 사용되는 정도만 조정합니다.

**2. 내인성 조절 유지**  
정상 *SCN2A* allele은 본래의 프로모터와 인핸서 아래에 그대로 남습니다. 세포의 정상적인 신호전달 경로에 따라 계속 조절되므로 발달 단계나 생리적 신호에 맞춰 발현이 조율됩니다. 강력한 constitutive promoter(특정 유도 신호 없이 지속적으로 전사를 유도하는 프로모터)를 사용하는 도입 유전자(transgene)를 삽입해 엉뚱한 시기나 잘못된 세포에서 과발현 위험을 안는 방식보다 훨씬 정교합니다.

**3. 조절 가능성과 가역성**  
CRISPRa는 dCas9과 가이드 RNA가 존재하는 동안만 작동합니다. 세포가 이를 더 이상 만들지 않으면 유전자 발현은 기준선 쪽으로 돌아갑니다. 원리상 부작용이 생기면 투여 용량을 조정하거나 시스템을 끌 수 있습니다. 물론 AAV 전달에서는 아직 그리 단순하지 않습니다. 마우스에서는 주사 후 16개월이 지나도 AAV 벡터에 탑재된 유전자의 발현이 지속되었기 때문입니다. 그럼에도 유전자 편집이 영구적인 것과 달리 DNA 서열 자체는 변하지 않습니다.

**4. 다수의 haploinsufficiency 질환에 적용 가능**  
*SCN2A*는 수많은 사례 중 하나일 뿐입니다. *SHANK3*, *CHD8*, *FOXP1*, 그리고 X 염색체 불활성화를 함께 고려해야 하는 *MECP2* 등 한 카피의 기능을 잃었을 때 질환이 발생하는 유전자는 수백 개에 이릅니다. 정상 allele의 발현을 높이는 것만으로 기능이 회복되고 다른 쪽 allele이 유해 산물을 만들지 않는다면 원리상 어느 유전자에나 CRISPRa를 적용할 수 있습니다.

**5. 발달 후기에도 치료 개입 가능**  
주목할 점은 이 연구에서 초기 뇌 발달이 한참 지난 청소년기 마우스에 CRISPRa 치료를 시작해도 효과가 나타났다는 사실입니다. 이는 결정적 초기 발달기를 넘어 치료 개입 가능 시기가 확장될 수 있음을 시사하며 뒤늦게 진단받은 환자들에게도 희망을 줍니다.

---

## 다른 치료 접근법과의 비교

*SCN2A* haploinsufficiency를 치료할 수 있는 대안 전략들과 비교해 CRISPRa의 위치를 살펴봅시다(**표27-6**).

**표 27-6. *SCN2A* haploinsufficiency 및 관련 이온 채널병증(channelopathy) 치료 전략 비교.**

| 전략 | 기전 | 장점 | 단점 | 적합한 대상 |
|----------|-----------|------------|---------------|----------|
| **유전자 대체 치료** | AAV로 기능성 *SCN2A* transgene 전달 | 검증된 방법, 정밀한 표적 위치 지정 불필요 | 내인성 조절 상실, rAAV 탑재 용량 제한(약 4.7 kb; 코딩 서열 약 6 kb인 *SCN2A*를 포함해 haploinsufficiency NDD 유전자 227개 중 117개가 용량 초과), 과발현 위험 | 치료용 유전자의 서열 길이가 짧은 질환 |
| **염기 편집(base editing)** | Point mutation의 직접 교정 | 근본 원인 해결, 변이 allele을 WT로 복원 | 표적 세포 전반으로의 전달 필요, 비표적 편집(off-target editing) 위험, 특정 mutation 유형에만 적용 | Single-nucleotide mutation |
| **프라임 편집(prime editing)** | 작은 indel 또는 point mutation 교정 | 염기 편집보다 높은 유연성 | 큰 편집기 크기, 전달의 어려움, 효율 편차 | 작은 insertion 및 deletion |
| **저분자 약물(small molecule drugs)** | 채널 활성의 약리학적 조절 | 비침습적, 가역적, 혈액-뇌 장벽(BBB) 통과 가능 | 선택성 한계(일부 약물은 여러 나트륨 채널 아형에 작용), 투여 용량 조절 난이도, 제한적 효능 | Gain-of-function variant(예: *SCN8A*용 NBI-921352) |
| **CRISPRa** | 정상 allele 발현 증폭 | DNA 절단 불필요, 조절 기전 보존, 조절 가능, 완전 LoF variant 전반에 적용 가능, 청소년기 효과 | 바이러스 전달 필요, 탑재해야 하는 유전물질 크기 부담(활성화 인자와 가이드 RNA를 두 개 AAV로 분할), 비표적 활성화(off-target activation) 가능성, dCas9에 대한 면역반응 가능성, 장기 안전성 미확립 | 온전한 두 번째 allele이 있는 haploinsufficiency |

### 유전자 대체 치료

AAV 같은 바이러스로 기능성 *SCN2A* 카피를 세포에 전달하는 고전적 접근법입니다. 도입된 유전자는 주로 에피솜(episome) 형태로 남거나 드물게 genome에 통합되어 NaV1.2 단백질을 생산합니다.

**장점**: 잘 확립된 방법이며 genome 내 특정 locus를 정밀하게 표적화할 필요가 없습니다.  
**단점**: Transgene이 내인성 조절을 받지 못하므로 과발현되거나 잘못된 세포 유형에서 발현될 위험이 있습니다. 또한 AAV 탑재 용량 한계는 약 4.7 kb인데 *SCN2A* 코딩 서열은 약 6 kb여서 채널 유전자를 두 개의 AAV로 나누어 탑재해야 합니다.

### 염기 편집과 프라임 편집

Mutation이 point mutation이나 작은 indel이라면 염기 편집기나 프라임 편집기로 이를 직접 교정할 수 있습니다.

**장점**: 근본 원인을 해결해 변이 allele을 야생형으로 되돌립니다.  
**단점**: 영향을 받는 세포 전반에 편집기와 가이드 RNA를 전달해야 합니다. 비표적 편집 위험도 우려 요소이며 교정 가능한 유형의 mutation에만 적용할 수 있습니다(모든 LoF variant가 단일 염기 변화인 것은 아닙니다).

### 저분자 약물

일부 나트륨 이온 채널병증은 채널 활성을 조절하는 약물로 치료할 수 있습니다.

**장점**: 비침습적이고 가역적이며 혈액-뇌 장벽을 통과할 수 있습니다.  
**단점**: 일부 약물은 NaV1.2만이 아니라 다른 나트륨 채널 아형에도 작용해 비표적 효과(off-target effects)가 나타날 수 있으며 정밀한 투여 용량을 맞추기 어렵습니다.

### CRISPRa

**장점**: DNA를 자르지 않고 정상 allele 발현을 높이며 내인성 조절을 보존합니다. 조절 가능하고 다른 한쪽 allele이 온전한 다양한 완전 불활성화 variant에 적용할 수 있으며 발달 후기 개입에서도 효과가 있습니다.  
**단점**: 바이러스 전달이 필요하고 표준 dCas9의 크기가 약 4 kb로 커서 벡터 탑재가 까다롭습니다(이 연구에서는 VP64 포함 3.3 kb 크기의 소형 dCas9과 가이드 RNA용 두 번째 AAV를 사용했습니다). 가이드 특이성이 낮으면 비표적 활성화가 일어날 수 있고 장기 안전성도 평가가 필요합니다.

어느 접근법이나 장단점이 있습니다. CRISPRa는 온전한 두 번째 allele이 남아 있는 haploinsufficiency 질환에서 영구적인 genome 편집을 피하고 싶을 때 가장 빛을 발합니다(**그림27-5**).

![SCN2A haploinsufficiency의 CRISPRa 기반 dosage restoration 과정과 치료법별 장단점](../assets/figures/ch27_fig05_crispra_dosage_therapy.png)

**그림 27-5. *SCN2A* haploinsufficiency의 CRISPRa 기반 dosage restoration과 치료 접근법별 장단점.** (a) 왼쪽: 청소년기(P30–P40) *Scn2a*⁺/⁻ 마우스에서의 CRISPRa 치료 4단계 요약(Tamura et al. 2022/2025)으로 소형 dCas9-VP64 활성화 인자(약 3.3 kb)와 *Scn2a* 프로모터 가이드 RNA를 두 개의 AAV에 탑재해 전전두피질이나 전신으로 전달해 DNA를 절단하지 않고 온전한 allele의 발현을 높이는 과정을 나타냅니다. 오른쪽 상단: 100% 야생형 점선을 기준으로 *Scn2a* mRNA가 야생형의 약 50%(미치료, 회색)에서 약 1.5배로 상승해 약 75%(CRISPRa, 청록색)에 도달합니다(인접한 Tamura 전재 그림의 청록/보라색 대신 책 전체의 회색/청록색 팔레트를 사용했습니다). 오른쪽 하단: 야생형 수준으로 회복된 네 가지 지표인 활동전위의 최대 상승 속도(peak dV/dt)와 수상돌기 칼슘 신호, 흥분성 시냅스 강도(AMPA:NMDA 비율), 4-AP EEG ictal spike(치료한 WT 마우스의 발작 활동 증가 없음), 인간 hESC 유래 *SCN2A*⁺/⁻ 뉴런의 반복 발화를 정리합니다. (b) 왼쪽: 이 장에서 제시한 CRISPRa의 장점(DNA 서열을 변경하지 않음, 본래 프로모터와 인핸서 조절 보존, 한쪽 allele이 온전한 완전 LoF variant에 적용 가능)과 탑재 크기 비례 비교(소형 dCas9-VP64 약 3.3 kb, 표준 dCas9 약 4 kb, AAV 용량 약 4.7 kb, *SCN2A* 약 6 kb)를 보여 줍니다. 오른쪽: 이 장에서 언급한 유전자 대체(분할 AAV 필요), 염기 편집, 프라임 편집, 저분자 약물의 주요 한계를 요약합니다.

---

## Rescue의 개념

유전학 논문에서는 **rescue**라는 용어가 자주 등장합니다. 그 정확한 의미를 짚고 넘어갈 필요가 있습니다.

분자생물학에서 rescue 실험(rescue experiment)은 사라진 기능을 되살렸을 때 변이 표현형이 정상 상태로 회복되는지 검증하는 실험입니다. 유전자를 녹아웃(knockout)해 결함을 관찰한 뒤 정상 유전자를 다시 넣어 주거나 남아 있는 정상 allele의 발현을 높였을 때 결함이 사라진다면 이것이 바로 rescue이며 해당 유전자가 표현형의 원인임을 보여 주는 인과적 근거가 됩니다(**그림27-6a**).

Tamura 연구진의 논문에서 rescue는 다음을 의미합니다.

- *Scn2a* haploinsufficiency로 활동전위 상승이 느렸던 마우스 뉴런이 CRISPRa로 *Scn2a* 발현을 높인 뒤 정상 활동전위 특성을 회복했습니다.
- 활동전위를 거의 발화하지 못하던 인간 뉴런이 반복적으로 발화하게 되었습니다.
- 4-AP 투여 후 발작 활동이 증가했던 마우스가 야생형 마우스처럼 반응합니다.
- 시냅스 결함이 교정되었습니다.
- Gene dosage 회복을 통해 변이 표현형이 정상 상태로 되돌려졌습니다.

따라서 rescue는 단순한 비유가 아닙니다. *SCN2A* 발현을 높이는 것이 문제를 해결하는 데 충분한 치료 기전이 될 수 있음을 보여 주는 실험적 근거입니다.

---

## 전망: *cis* 조절 유전자 치료

Tamura 연구진의 성과는 새 유전자 카피를 삽입하는 대신 조절 DNA 서열을 표적으로 삼아 환자 자신의 유전자 활성을 조절하는 **_cis_ 조절 치료**(*cis*-regulatory therapy)라는 더 큰 흐름의 일부입니다([Tamura et al. 2025, Nature](https://doi.org/10.1038/s41586-025-09522-w); **그림27-6b**).

![Rescue 실험의 인과 논리와 cis 조절 유전자 치료 전략의 전체 구도](../assets/figures/ch27_fig06_rescue_and_cis_therapy.png)

**그림 27-6. Rescue 실험의 인과 논리와 *cis* 조절 유전자 치료 전략의 전체 구도.** (a) 기능 복원 후 표현형이 되돌아가는 인과관계를 뒷받침하는 rescue(굵은 실선 테두리)와 표현형이 유지되는 rescue 실패(점선 테두리)를 대조하는 일반 3단계 rescue 틀로, 온전한 allele의 CRISPRa 상향 조절이 활동전위의 최대 상승 속도, 흥분성 시냅스 강도, 4-아미노피리딘(4-AP) 발작 감수성을 야생형(WT) 수준으로 되돌린 *Scn2a*⁺/⁻ 마우스 연구와 대응됩니다. (b) 새 유전자 카피를 추가하지 않고 내인성 유전자 발현을 조절하는 *cis* 조절 유전자 치료 스펙트럼입니다. CRISPRa(청록색)는 발현량이 부족한 유전자(*SCN2A*, 드라베 증후군[Dravet syndrome]의 *SCN1A*, 레트 증후군[Rett syndrome]의 *MECP2*, 비만의 *SIM1*, 발현이 억제된 종양억제유전자[tumor suppressor gene])의 발현을 증가시키고 CRISPRi(남색, **그림27-2c**와 일치)는 과잉 또는 독성 발현(헌팅턴병[Huntington's disease]의 *HTT* 반복 서열, 독성 gain-of-function allele, 종양유전자[oncogene])을 억제하며 후성유전체 편집 도구(epigenetic editors, 호박색)는 비정상적인 DNA 메틸화(DNA methylation), 히스톤 표지(histone marks), 염색질 상태를 교정합니다.

다른 사례들도 있습니다.

- 드라베 증후군에서 CRISPRa로 *SCN1A* 발현을 높인 연구([Colasante et al. 2020, Molecular Therapy](https://doi.org/10.1016/j.ymthe.2019.08.018))
- Haploinsufficiency로 인한 비만에서 CRISPRa로 *SIM1* 발현을 높인 연구([Matharu et al. 2019, Science](https://doi.org/10.1126/science.aau0629))
- 헌팅턴병에서 CRISPRi로 독성을 유발하는 반복 서열 확장(repeat expansion)을 억제하는 전략
- 암에서 후성유전체 편집 도구로 발현이 억제된 종양억제유전자를 재활성화하는 전략

개별 프로모터를 표적으로 한 개념 증명 연구에서 수백 가지 신경발달장애에 적용 가능한 *cis* 조절 치료로 확장하려면 각 dosage-sensitive gene을 조절하는 세포 유형 특이적 인핸서가 무엇인지 규명해야 합니다. 이러한 표적을 체계적으로 발굴하기 위해 McDiarmid 연구진은 haploinsufficiency 관련 NDD 유전자 337개를 대상으로 뉴런에서 기능할 것으로 예측되는 원위 인핸서 후보 5,425개의 목록을 구축했습니다. 또한 lentiMPRA tile 44,312개를 평가하여 활성을 보이는 후보 *cis* 조절 요소 2,422개를 규명했고 인간 뉴런에서 CRISPRa 가이드 RNA 15,643개를 평가해 인간 대뇌 오가노이드(cerebral organoid)에서 활성을 보이는 내인성 *SCN2A* 인핸서를 포함하여 NDD 유전자 200개의 발현을 증가시키는 가이드 RNA 509개를 발굴했습니다([McDiarmid et al. 2025, bioRxiv](https://doi.org/10.1101/2025.11.04.686611)). 여러 조직에서 광범위하게 작동하는 프로모터 대신 특정 조직에서 선택적으로 활성화되는 인핸서(tissue-restricted enhancer)를 표적으로 삼으면 치료가 꼭 필요한 취약 세포 유형에서만 gene dosage를 선택적으로 조절할 수 있는 가능성이 열립니다.

이 모든 전략을 관통하는 공통 원리는 DNA를 절단하지 않고 발현 균형을 회복하는 것입니다. Haploinsufficiency에서는 CRISPRa로 온전한 allele의 발현을 높이고 독성 allele은 CRISPRi로 낮추며 청소년기에 치료를 시작하더라도 본래의 조절 구조를 보존합니다. 그러나 genome 전역의 프로모터와 인핸서를 정밀하게 설계하고 표적화하려면 먼저 세포가 프로모터, 인핸서, 3차원 염색질 도메인을 통해 같은 DNA를 서로 다르게 읽어 내는 원리를 깊이 이해해야 합니다. 바로 28장에서 다룰 주제입니다(**그림27-7**).

![SCN2A 나트륨 통로 상태, 청소년기 마우스 이중 rAAV CRISPRa 기능 회복, 인간 뉴런 및 대뇌 오가노이드 인핸서 표적화](../assets/figures/ch27_fig07_scn2a_channel_to_circuit_rescue.png)

**그림 27-7. *SCN2A* 나트륨 통로 상태에서 청소년기 마우스 이중 rAAV CRISPRa 기능 회복 및 인간 뉴런과 대뇌 오가노이드 인핸서 표적화까지의 다중 스케일 개요.** (a) 뉴런 세포막에서 NaV1.2 나트륨 통로(*SCN2A*)의 상반된 기능 상태로 야생형 *SCN2A*⁺/⁺ 뉴런(남색; 100% 통로 밀도와 정상 활동전위 발화), loss-of-function(LoF) *SCN2A*⁺/⁻ haploinsufficiency(회색 기저 상태와 청록색 CRISPRa 표적 표시; 50% 통로 밀도로 인한 저흥분성, 자폐 스펙트럼 장애, 지적장애, 역설적 발작), 그리고 gain-of-function(GoF) missense variant(산호색; Na⁺ 유입 연장으로 인한 과흥분성과 영아기 발병 뇌전증, LoF haploinsufficiency에 초점을 둔 이 장의 CRISPRa 표적 아님)를 대비합니다. (b) 청소년기(약 P30, P30–P40) *Scn2a*⁺/⁻ 마우스에서의 생체 내(*in vivo*) 이중 rAAV CRISPRa 기능 회복(Tamura et al. 2022 bioRxiv / 2025 *Nature*)으로 소형 3.3 kb sadCas9-VP64(청록색)와 프로모터 가이드 RNA(연한 청록색)를 탑재한 두 정이십면체 rAAV를 전전두피질(PFC) 또는 전신 PHP.eB 경로로 전달하면 TAD 범위 내에서 *Scn2a* mRNA가 약 1.5배(야생형의 약 50%에서 약 75%) 상승해 피질 피라미드 뉴런의 활동전위 최대 상승 속도(peak dV/dt), 수상돌기 칼슘 신호, 수상돌기 가시 형태, 흥분성 시냅스 강도(AMPA:NMDA 비율), 그리고 4-아미노피리딘(4-AP) 뇌파(EEG) ictal spike(2025 *Nature*)가 야생형 수준으로 회복됩니다. 야생형 마우스에서는 mRNA가 약 175%까지 증가해도 세포막 NaV1.2 상한 덕분에 peak dV/dt가 정상 수준에 머물고(Tamura et al. 2022, **그림27-3F**) 4-AP 발작 위험도 높아지지 않습니다(2025 *Nature*). 이 *Scn2a*⁺/⁻ 마우스에서는 사회성 및 기타 행동의 뚜렷한 기저 변화가 없었으며 CRISPRa 치료 후 행동은 평가되지 않았습니다(**표27-4**). (c) 인간 중개 연구 전망으로 인간 배아줄기세포(hESC) 유래 *SCN2A*⁺/⁻ 뉴런(왼쪽; 배양 30일 도입, 65일 기록; Tamura et al. 2025)에서 CRISPRa가 반복 활동전위 발화와 축삭 초기 분절(AIS) 가소성을 회복시키며 인간 뉴런 대상 대규모 인핸서 스크리닝(오른쪽; McDiarmid et al. 2025: 신경발달질환 유전자 337개의 후보 뉴런 인핸서 5,425개, lentiMPRA 타일 44,312개, CRISPRa 가이드 RNA 15,643개에서 유전자 200개에 걸친 활성화 가이드 RNA 509개 발굴)을 통해 인간 대뇌 오가노이드에서 활성인 내인성 *SCN2A* 인핸서(호박색)가 확인되어 dCas9 기반 활성화를 통한 조직 제한적 유전자 용량 조절의 길을 엽니다.

