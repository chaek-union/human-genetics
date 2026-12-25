# 14장. 가산적 allele과 우성 allele

지금까지 mutation이 유전자를 망가뜨려 질환을 일으키는 과정을 살펴보았습니다. 그런데 흥미로운 점이 하나 있습니다. 모든 유전적 variant가 같은 방식으로 작동하지는 않습니다. 어떤 variant는 켜고 끄는 스위치와 같아서 한 번만 누르면 방 전체가 바뀝니다. 다른 variant는 밝기를 미세하게 조절하는 조광 스위치에 가까워서 눈에 띄는 차이를 보려면 수많은 스위치를 함께 조절해야 합니다.

키를 예로 들어 봅시다. 키는 누구나 친숙한 형질이며 유전이 서로 매우 다른 두 방식으로 작용합니다. 먼저 mutation을 지닌 copy 하나만으로 극적인 변화를 일으키는 "켜고 끄는 스위치" 유형의 **우성 allele**(dominant allele)을 살펴봅니다. 이어서 수백 개에서 수천 개에 이르는 유전적 variant가 각각 키를 아주 조금씩 올리거나 내리는 "조광 스위치" 유형의 **가산적 allele**(additive allele)을 탐구합니다.

우성 allele이 실제로 작동하는 모습을 보기 위해 두 가지 유전 질환인 연골무형성증(achondroplasia, 키를 크게 낮춤)과 마르판 증후군(Marfan syndrome, 키를 크게 높임)을 살펴봅니다. 그다음 이를 대부분의 사람에게서 키가 결정되는 방식, 즉 common variant와 rare variant가 힘을 합쳐 친숙한 인간 키의 종 모양 곡선을 만드는 과정과 대조합니다. 이 장에서 모든 키 수치는 의학 측정의 표준 단위인 센티미터(cm)로 표기합니다.

---

## 우성 allele과 연골무형성증

연골무형성증(achondroplasia)은 가장 흔한 저신장증(dwarfism) 형태로 신생아 15,000명에서 25,000명당 약 1명꼴로 발생합니다. 이름의 어원은 "연골이 형성되지 않는다"라는 뜻이지만 이는 다소 오해의 소지가 있습니다. 연골무형성증 환자는 연골을 정상적으로 형성할 수 있으며 문제는 그다음 단계에서 일어납니다.

### 발병 기전

뼈가 두 단계를 거쳐 발달한다고 생각해 봅시다. 먼저 몸은 연골 틀을 만듭니다(연골은 코와 귀에서 만져지는 단단하면서도 유연한 조직입니다). 그다음 아동기와 청소년기를 거치며 이 연골은 골화(ossification)라는 과정을 통해 점차 단단한 뼈로 바뀝니다. 연골무형성증에서는 특히 팔과 다리의 긴뼈에서 이 전환 과정이 방해를 받습니다.

그 결과 치료를 받지 않은 연골무형성증 성인 남성의 평균 키는 약 131 cm(약 4피트 4인치)이며 성인 여성의 평균 키는 124 cm(약 4피트 1인치)입니다. 여러 집단에서 일반 성인 남성의 평균 키가 약 175 cm, 여성의 평균 키가 162 cm인 것과 비교해 보십시오.

하지만 키만이 유일한 특징은 아닙니다. 연골무형성증 환자는 대개 다음과 같은 특징을 보입니다.
- 평균 크기의 몸통(정상 체간 길이)
- 팔과 다리가 짧으며 특히 위팔과 넓적다리가 두드러지게 짧아지는 특징(의학에서는 이를 사지 근위부 단축, 즉 "rhizomelia"라고 합니다)
- 팔꿈치를 완전히 펴기 어려움
- 평균보다 큰 머리(대두증, macrocephaly)와 튀어나온 이마
- 짧은 손가락과 약지 및 중지 사이가 벌어져 손이 삼지창(trident)처럼 보이는 형태

놀라운 사실은 연골무형성증 사례의 약 80%가 가족력 없이 갑자기 나타난다는 점입니다. 부모의 키는 완전히 정상이며 그 아이를 만든 난자나 정자에서 mutation이 새로 발생합니다. 이러한 mutation을 *de novo* mutation이라고 하며 이처럼 가족력 없이 나타나는 경우를 산발성(sporadic) 사례라고 합니다([Ornitz et al. 2017, Developmental Dynamics](https://pmc.ncbi.nlm.nih.gov/articles/PMC5354942/)).

### 원인 유전자: *FGFR3*

연골무형성증은 4번 염색체 단완(short arm)에 위치한 *FGFR3* 유전자의 mutation으로 발생합니다. *FGFR3*는 "섬유아세포 성장인자 수용체 3(fibroblast growth factor receptor 3)"의 약자입니다. 이름이 길지만 그 안에 기능이 담겨 있습니다. 이 유전자는 성장판(growth plate)의 연골세포(chondrocyte) 표면에 자리 잡은 수용체 단백질을 만듭니다. 성장판은 긴뼈 양 끝 가까이에 있는 성장 조직 구역으로 어린 시절 키가 크도록 만드는 부위입니다.

여기서 핵심적인 사실은 연골무형성증 환자 거의 모두가 정확히 같은 mutation을 지닌다는 점입니다. 단백질 380번 위치의 글라이신(glycine)이 아르지닌(arginine)으로 바뀌는 단일 아미노산 치환(amino acid substitution)입니다. 과학자들은 이를 **p.Gly380Arg**(줄여서 G380R)이라고 표기합니다. 유전 암호의 한 글자 변화가 전 세계 여러 집단의 연골무형성증 환자에게서 똑같이 발견됩니다. 서로 다른 대륙에서 인쇄된 책에서 똑같은 오탈자를 발견하는 것과 같으며 바로 이 mutation이 핵심 원인임을 보여 줍니다(**그림14-1**).

![FGFR3 수용체 이합체 도메인과 p.Gly380Arg를 강조한 주요 치환 위치](../assets/figures/ch14_fig01_fgfr3_structure_mutations.png)

**그림 14-1. FGFR3 수용체 구조와 보고된 치환 위치.** FGFR3 수용체 이합체는 연골세포의 세포막을 가로질러 자리 잡습니다. 세포 바깥의 세포외 도메인(extracellular domain, EVD)에는 섬유아세포 성장인자(FGF) 및 헤파란 황산(heparan sulfate, HS)과 결합하는 세 개의 면역글로불린 유사 고리(Ig I, Ig II, Ig III)가 있습니다. 막관통 도메인(transmembrane domain, TM, 남색)은 인지질 이중층에 수용체를 고정하며 연골무형성증 환자의 97% 이상에서 나타나는 핵심 치환 p.Gly380Arg(G380R, 산호색)가 이 부위에 위치합니다. 세포 안쪽의 세포내 도메인(intracellular domain, IVD)에는 이합체화가 안정화될 때 성장 억제 신호를 전달하는 두 개의 티로신 인산화효소 영역(TK1, TK2, 청록색)이 있으며 세포외 및 막관통 도메인에 보고된 다른 *FGFR3* 치환 위치들을 호박색으로 함께 표시했습니다. 출처: Chen, H. et al. (2025). Advances in the mechanism and therapies of achondroplasia. *Genes & Diseases*, 12(4):101436 ([DOI](https://doi.org/10.1016/j.gendis.2024.101436)) 기반으로 재작도. License: CC BY 4.0.

### 이 mutation이 문제를 일으키는 이유

정상적인 상태에서 FGFR3는 뼈 성장의 브레이크 역할을 합니다. 성장인자가 수용체에 결합하면 수용체 분자 두 개가 서로 결합해 이량체 형성(dimerization)을 이루고 서로를 활성화한 뒤 세포 안으로 "뼈 성장을 늦추라"는 신호를 보냅니다. 이는 뼈가 과도하게 자라는 것을 막아 주는 정상적이고 건강한 조절 기전입니다.

그러나 G380R mutation은 이 균형을 무너뜨립니다. 이 mutation은 세포막 속에 파묻힌 막관통 도메인에 자리합니다. 작고 유연한 아미노산인 글라이신이 부피가 큰 곁사슬(side chain)을 가진 아르지닌으로 바뀌면 수용체의 거동이 달라집니다. 주변에 성장인자가 없는데도 수용체가 스스로 이량체를 형성하도록 촉진합니다([Hartl et al. 2022, bioRxiv](https://doi.org/10.1101/2022.04.11.487861)).

아무도 침입하지 않았는데도 계속 울리는 자동차 경보기를 떠올려 보십시오. 수용체가 "켜짐" 상태에 고정되어 성장판 연골세포가 정상적으로 자라야 할 때에도 성장 속도를 늦추라는 신호를 지속적으로 보냅니다. 이 수용체는 연골세포의 증식(proliferation)과 성숙(maturation)을 억제하는 신호 전달 경로(signaling pathway, MAPK와 STAT1)를 활성화합니다. 분열하는 연골세포가 줄고 연골 생성이 감소하면 특히 긴뼈의 성장이 저해되며 이는 수용체의 신호 활성을 정량적으로 측정하는 실험에서 관찰된 리간드 비의존적 신호 전달(ligand-independent signaling) 활성 증가를 그대로 반영합니다(**그림14-2**).

![GRB2 recruitment로 측정한 FGFR3 variant별 신호 전달 활성](../assets/figures/Hartl2022-bioRxiv-Fig3.jpg)

**그림 14-2. G380R 치환이 리간드 비의존적 FGFR3 신호 전달 활성을 높이는 양상.** 어댑터 단백질(adaptor protein)인 GRB2의 recruitment(활성화된 수용체의 신호 전달 복합체로 유도되어 결합하는 과정) 정도로 측정한 FGFR3 variant별 하위 신호 전달(downstream signaling) 강도입니다. (a) FGF2로 자극하지 않은 수용체와 FGF2로 활성화한 수용체를 비교한 개별 세포 측정값입니다. (b) FGF로 자극하지 않은 야생형(wild-type, WT) 수용체의 신호 강도를 1.0으로 정규화(normalization)했을 때 각 수용체의 상대적 신호 강도를 배수로 나타낸 것입니다. FGF를 넣지 않았을 때(흰 막대) 야생형 수용체는 낮은 기저 신호(baseline signal)만 내지만 G380R은 거의 두 배 강하게 신호를 보내며 이는 mutation을 지닌 copy 하나만으로 연골무형성증이 발생하는 이유를 설명해 줍니다. Source: Hartl, I. et al. (2022). Quantitation of FGFR3 signaling via GRB2 recruitment on micropatterned surfaces. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.04.11.487861)). License: CC BY-NC-ND 4.0.

### 우성 유전의 원리

핵심은 연골무형성증이 **우성 질환**(dominant disorder)이라는 점입니다. *FGFR3*에서 mutation을 지닌 copy가 하나만 있어도 질환이 나타납니다. 다른 부모에게서 물려받은 완전히 정상적인 copy가 하나 더 있지만 그 정상 copy가 결함을 상쇄할 수 없습니다. Mutation을 지닌 수용체가 지나치게 과활성화되어 전체 상황을 압도하기 때문에 이를 "우성 allele"이라고 부릅니다.

<iframe src="../assets/animations/fgfr3-always-on.html" title="G380R copy 하나에서 만들어진 수용체가 FGF 없이도 계속 신호를 보내 뼈 성장이 줄어드는 과정" loading="lazy" style="display:block;width:100%;height:440px;margin:1.5em 0 1em;border:0">

![G380R copy 하나에서 만들어진 수용체가 FGF 없이도 계속 신호를 보내 뼈 성장이 줄어드는 과정](../assets/animations/fgfr3-always-on.png)

</iframe>

이 애니메이션은 두 사람에게서 같은 기간 동안 일어나는 변화를 비교합니다. 첫 번째 사람은 *FGFR3* 두 copy가 모두 정상이어서 FGF가 결합해 있을 때만 수용체가 짝을 지어 신호를 보내고 FGF가 떨어지면 연골세포가 다시 빠르게 분열합니다. 두 번째 사람은 수용체의 절반이 G380R copy에서 만들어집니다. 이 수용체들은 FGF가 없어도 짝을 이루므로 정상 수용체가 꺼져 있을 때에도 MAPK와 STAT1 신호가 계속 이어집니다. 정상 copy는 제 역할을 하지만 이 신호를 막을 방법이 없습니다. 그 결과 성장판에 추가되는 세포가 줄어 뼈가 더 짧아집니다. 속도와 길이는 이해를 돕기 위한 예시입니다.

---

## 우성 allele과 마르판 증후군

이번에는 반대의 사례로 키를 작게 만드는 대신 크게 만드는 우성 질환을 살펴봅시다. 마르판 증후군(Marfan syndrome)은 몸의 조직을 지탱하는 결합조직(connective tissue)에 영향을 미치는 상염색체 우성 질환(autosomal dominant disorder)입니다. 마르판 증후군 환자는 대개 평균보다 훨씬 키가 큽니다. 성인 남성은 흔히 190 cm(약 6피트 3인치)를 넘고 여성은 보통 175–180 cm(5피트 9인치~5피트 11인치) 이상에 이릅니다.

그러나 큰 키는 전체 임상 양상의 한 조각일 뿐입니다. 마르판 증후군은 다음과 같은 특징적인 소견을 동반합니다.
- 가늘고 긴 팔다리와 손가락(긴 손가락을 의학에서는 거미손가락이라는 뜻의 "지주지증(arachnodactyly)"이라고 합니다)
- 수정체가 제자리에서 벗어날 수 있는 눈의 수정체 탈구(ectopia lentis)
- 몸의 주동맥 벽이 위험하게 부풀어 파열될 수 있는 흉부 대동맥류(thoracic aortic aneurysm) 소인

몸통 길이는 정상이면서 팔다리만 짧아지는 연골무형성증과 달리 마르판 증후군은 골격 전반의 비율을 길게 늘립니다([Sakai et al. 2016, Gene](https://pmc.ncbi.nlm.nih.gov/articles/PMC6639799/)).

### 원인 유전자: *FBN1*

마르판 증후군은 15번 염색체에 있는 *FBN1* 유전자의 mutation 때문에 발생합니다. *FBN1*은 구조 단백질(structural protein)인 **피브릴린-1**(fibrillin-1)을 코딩합니다. 피브릴린-1을 결합조직의 뼈대를 이루는 미세한 밧줄로 생각해 보십시오. 이 "밧줄"인 microfibril(피브릴린-1 단백질이 조립되어 형성되는 미세한 섬유 구조)은 대동맥, 눈의 수정체를 고정하는 인대, 뼈의 결합조직 등에 강도와 탄력을 부여합니다.

거의 모든 환자가 똑같은 mutation을 갖는 연골무형성증과 달리 마르판 증후군은 *FBN1*의 **1,000개가 넘는 서로 다른 mutation**으로 발생합니다. 여기에는 아미노산 치환을 일으키는 missense mutation, 조기 종결 신호(premature stop signal)를 만드는 nonsense mutation, pre-mRNA의 스플라이싱 과정에 오류를 일으키는 splice-site mutation, 작은 insertion이나 deletion이 모두 포함됩니다. 이러한 mutation 중 상당수는 피브릴린-1의 **칼슘 결합 EGF 유사 도메인**(calcium-binding EGF-like domain)이나 **8-시스테인 도메인**(8-cysteine domain)에 영향을 미쳐 단백질 구조나 접힘(protein folding)을 교란합니다([Learn.Genetics Utah](https://learn.genetics.utah.edu/content/genetics/marfan/)).

피브릴린-1 단백질은 길고 튼튼한 섬유로 조립되어 온몸의 결합조직을 보강합니다([Learn.Genetics Utah Marfan syndrome guide](https://learn.genetics.utah.edu/content/genetics/marfan/)에 그림으로 제시되어 있습니다). 피브릴린-1이 부족하거나 단백질 형태가 일그러지면 뼈대가 약해지며 바로 이 현상이 마르판 증후군에서 일어납니다.

### *FBN1* mutation이 큰 키를 유발하는 이유

*FBN1* mutation은 **우성 allele**이므로 결함이 있는 copy 하나만으로 마르판 증후군이 나타납니다. 그렇다면 결함이 있는 microfibril이 어떻게 과도한 키 성장으로 이어질까요?

피브릴린-1에는 구조적 지지 외에도 두 번째 임무가 있습니다. 바로 **TGF-β**(형질전환 성장인자 베타, transforming growth factor beta)라는 신호 분자를 조절하는 일입니다. 정상 상태에서는 피브릴린-1 microfibril이 TGF-β를 붙잡아 가두어 두고 과도하게 작용하지 못하게 억제합니다. 피브릴린-1에 결함이 생기면 TGF-β가 이 통제에서 벗어나 과활성화됩니다.

과도한 TGF-β 신호는 뼈를 포함한 결합조직의 비정상적인 성장을 촉진합니다. 이로 인해 긴뼈가 정상 범위를 넘어 길게 자라면서 마르판 증후군 특유의 큰 키와 긴 사지가 나타납니다. 따라서 정상 *FBN1* copy가 하나 있더라도 결함 copy가 microfibril 뼈대를 무너뜨리고 지나치게 많은 TGF-β를 방출해 정상 copy의 기능을 압도합니다(**그림14-3**). 이것이 우성 유전이 나타나는 이유입니다.

<iframe src="../assets/animations/fibrillin-tgfb.html" title="Mutation을 지닌 피브릴린-1이 섞인 microfibril이 끊어져 TGF-β를 방출하고 긴뼈가 더 자라는 과정" loading="lazy" style="display:block;width:100%;height:391px;margin:1.5em 0 1em;border:0">

![Mutation을 지닌 피브릴린-1이 섞인 microfibril이 끊어져 TGF-β를 방출하고 긴뼈가 더 자라는 과정](../assets/animations/fibrillin-tgfb.png)

</iframe>

이 애니메이션은 정상 *FBN1* copy 하나가 조직을 보호하지 못하는 이유를 보여 줍니다. 두 copy에서 만들어진 피브릴린-1 분자가 모두 같은 microfibril 속으로 조립됩니다. 모든 분자가 정상이면 섬유가 온전하게 유지되어 LAP로 싸이고 LTBP에 묶인 TGF-β를 수용체와 떨어진 채로 가두어 둡니다. Mutation을 지닌 분자가 섞이면 섬유가 끊어지며 TGF-β가 풀려납니다. 방출된 TGF-β가 수용체에 결합하면 인산화(phosphorylation)된 Smad가 핵으로 들어가고 긴뼈가 정상 길이 이상으로 자랍니다. 섬유의 수와 뼈의 길이는 이해를 돕기 위한 예시입니다.

![마르판 증후군에서 피브릴린-1 microfibril 손상, 과도한 TGF-beta SMAD 신호전달, 전신 결합조직 표현형](../assets/figures/ch14_fig03_marfan_tgfb_signaling.png)

**그림 14-3. 마르판 증후군에서의 TGF-β 신호 조절 이상.** (a) 세포외기질 격리 단계입니다. 정상 조직(위, 남색)에서는 온전한 피브릴린-1 microfibril이 LAP(latency-associated peptide)와 LTBP(latent TGF-β binding protein)로 구성된 잠복 복합체에 TGF-β를 묶어 두지만 마르판 증후군(아래, 산호색)에서는 *FBN1* mutation으로 microfibril이 부서지면서 활성 TGF-β(호박색)가 과도하게 방출됩니다. (b) 세포 내 신호전달 경로(청록색)입니다. 유리된 활성 TGF-β가 세포막 사합체 수용체에 결합하면 R-SMAD 인산화(P), SMAD4 복합체 형성, 전사인자(TF)와의 핵 내 이동을 거쳐 세포외기질 관련 유전자 전사가 교란됩니다. (c) 대동맥 근부 확장 및 흉부 대동맥류, 승모판 탈출증, 폐기종, 골격 과성장과 근병증 등 전신 결합조직 표현형(산호색)을 나타냅니다. 출처: Coelho, S. G. & Almeida, A. G. (2020). Marfan syndrome revisited: From genetics to clinical practice. *Revista Portuguesa de Cardiologia (English Edition)*, 39(4):215–226 ([DOI](https://doi.org/10.1016/j.repce.2020.04.004)) 기반으로 재작도. License: CC BY-NC-ND 4.0.

---

## 가산적 allele과 인간 키의 정상 범위 내 개인차

이제 시선을 돌려 봅시다. 방금까지 *FGFR3*나 *FBN1*의 단일 우성 mutation이 키를 얼마나 극적으로 바꾸는지 확인했습니다. 하지만 대부분의 사람은 연골무형성증이나 마르판 증후군을 갖고 있지 않습니다. 대다수 사람의 키는 common variant와 rare variant를 모두 포함해 각각 아주 작은 폭으로 키를 올리거나 내리는 수많은 **가산적 allele**의 영향을 받습니다.

단일 mutation이 스위치 하나를 딸깍 누르는 대신 수천 개의 작은 다이얼이 키를 조금씩 조정하는 모습을 떠올려 보십시오. 어떤 다이얼은 키를 조금 높이고 다른 다이얼은 조금 낮춥니다. 이 모든 다이얼의 누적 효과가 키 스펙트럼에서 개인의 위치를 결정합니다. 성별과 유전적 계통 등의 조건이 유사한 사람들 사이에서 인간 키가 대부분 평균 부근에 몰리고 아주 작거나 아주 큰 양 극단은 적은 **정규분포**(normal distribution), 즉 종 모양 곡선을 따르는 이유가 바로 여기에 있습니다.

### 키의 개인차에 대한 유전적 기반

키가 얼마나 강하게 양적유전(polygenic, 어원 그대로는 "많은 유전자"이나 실제로는 genome 전역의 수많은 유전변이 효과를 뜻함) 성격을 띠는 형질인지 실감하기 위해 구체적인 수치를 살펴봅시다.

다양한 유전적 계통(ancestry)을 지닌 **540만 명**(5.4 million)을 분석한 초대규모 전장 유전체 연관 분석(genome-wide association study, GWAS)이 수행되었습니다([Yengo et al. 2022, Nature](https://pmc.ncbi.nlm.nih.gov/articles/PMC9605867/)). 이 연구는 키와 연관된 **12,111개의 독립적인 단일 염기 다형성**(single-nucleotide polymorphism, SNP), 즉 DNA 서열의 한 염기 차이에 해당하는 variant를 찾아냈습니다. 이 SNP의 거의 대부분은 집단 내 해당 locus에서 빈도가 더 낮은 allele의 비율이 1%를 초과하는(**minor allele frequency**(MAF) > 1%) **common variant**입니다.

이 12,111개의 SNP는 전체 genome의 약 21%에 해당하는 **7,209개의 서로 다른 genome 영역**에 분포합니다. 이들은 모두 합쳐 common SNP로 탐지할 수 있는 키의 개인 간 차이 대부분을 설명합니다. 흥미롭게도 *FGFR3*와 *FBN1* 같은 유전자와 관련된 variant도 이 목록에 포함됩니다. 다만 이들은 연골무형성증이나 마르판 증후군을 일으키는 심각한 mutation이 아니라 키에 미세한 효과를 미치는 common variant입니다. 목록에 포함된 다른 유전자들도 앞서 살펴본 멘델 유전 질환(Mendelian disorder) 사례와 마찬가지로 성장판 기능과 결합조직 발달을 조절합니다.

그러나 common variant가 전부는 아닙니다. 보완적인 연구에서는 혈연관계가 없는 유럽인 **25,465명**의 전장 유전체 시퀀싱(whole-genome sequencing, WGS) 자료를 이용해 **빈도가 상대적으로 낮은 variant**(여기서는 minor allele frequency가 10% 미만, 즉 MAF < 0.1인 variant)의 역할을 탐구했습니다([Wainschtein et al. 2022, Nature Genetics](https://pmc.ncbi.nlm.nih.gov/articles/PMC9119698/)). Common variant와 빈도가 상대적으로 낮은 variant를 함께 고려했을 때 키의 유전력(heritability)은 **0.68**(표준오차, standard error 0.10)로 추정되었으며 이는 해당 연구 집단에서 관찰된 키의 표현형 분산(phenotypic variance) 중 약 68%를 유전적 차이로 설명할 수 있음을 뜻합니다.

여기서 흥미로운 점이 드러납니다. 빈도가 상대적으로 낮은 variant도 상당한 비중을 차지하지만 그 기여 방식은 **linkage disequilibrium**(LD)이라는 개념에 달려 있습니다. LD는 서로 다른 locus의 allele들이 집단에서 무작위로 기대되는 것과 다른 빈도로 함께 관찰되는 현상으로 주변 variant 사이의 통계적 연관 정도를 반영합니다. 주변의 common variant와 상관관계가 낮은 **LD가 낮고 빈도가 상대적으로 낮은 variant**(low-LD rarer variant)는 전체 표현형 분산의 **0.31**(31%)을 설명했습니다. 반면 GWAS가 이미 포착한 common variant와 강하게 연관된 **LD가 높고 빈도가 상대적으로 낮은 variant**(high-LD rarer variant)의 기여도는 **0.03**(3%)에 불과했습니다.

이 결과는 무엇을 의미할까요? LD가 낮고 빈도가 상대적으로 낮은 variant는 기존 GWAS에서 쉽게 포착되지 않는 새로운 독립적 유전 정보를 제공합니다. 반면 LD가 높은 variant는 이미 알려진 common variant에 사실상 "편승해 함께 움직이므로" 새로운 정보를 크게 더하지 못합니다. LD가 낮은 variant 그룹에서는 음성 선택(negative selection)을 받아 약간 해로운 효과 때문에 진화 과정에서 제거되는 경향이 있는 단백질 서열을 변화시키는 variant(protein-altering variant)가 상대적으로 높은 비율로 나타나는 enrichment가 관찰되지만 이 연구의 가산적 모형(additive model)에서는 우성이 아니라 **가산적으로** 기여하는 것으로 추정되었습니다.

### 가산적 allele의 작용 방식

구체적인 예로 살펴봅시다. 키를 0.2 cm 늘리는 SNP 하나를 물려받았다고 가정해 봅시다. 동시에 키를 0.15 cm 줄이는 SNP도 물려받습니다. 또 다른 SNP는 0.1 cm를 더하고 다른 하나는 0.05 cm를 뺍니다. 이런 과정이 수천 번 반복됩니다.

최종 키는 이 모든 미세한 증감 효과의 총합에 어린 시절의 영양과 건강 같은 환경 요인이 더해진 결과입니다. 개별 SNP의 효과가 너무 작기 때문에 한 사람의 키를 설명하려면 수천 개의 효과를 모두 합산해야 합니다.

이 가산적 모형이 친숙한 종 모양 곡선을 만듭니다. 대부분의 사람은 키를 늘리는 variant와 줄이는 variant를 대략 균형 있게 물려받아 집단 평균 근처에 자리합니다. 평균보다 키를 늘리는 variant를 더 많이 물려받은 소수의 사람은 키가 더 크고 키를 줄이는 variant를 더 많이 물려받은 소수의 사람은 키가 더 작습니다. 연골무형성증이나 마르판 증후군 같은 멘델 유전 질환이 없는 한 대부분의 사람에게서 키는 단일 우성 mutation 하나로 좌우되지 않습니다.

Rare variant를 분석에 포함하면 common SNP만으로는 설명되지 않았던 표현형 분산을 추가로 설명할 수 있습니다. 그러나 중요한 점은 이들 역시 가산적으로 작동한다는 사실입니다. 성장 관련 유전자에 단백질 서열을 변화시키는 rare variant가 있더라도 우성 mutation처럼 다른 모든 variant를 압도하지 않고 그저 전체 합계에 자신의 작은 효과를 보탤 뿐입니다.

---

## 우성 allele과 가산적 allele의 비교

![인간 키에서 단일 유전자 우성 스위치와 양적유전 가산적 효과에 따른 형질 변이의 비교](../assets/figures/ch14_fig04_dominant_vs_additive_height.png)

**그림 14-4. 인간 키 스펙트럼 전반에 걸친 단일 유전자 우성 효과와 양적유전 가산적 효과에 따른 형질 변이.** (a) 이 장에서 제시한 평균 175 cm를 중심으로 그린 성인 남성 키 분포 모식도(표준편차, 즉 standard deviation을 의미하지 않음, 성인 여성 평균 162 cm)를 *FGFR3*(연골무형성증, p.Gly380Arg, 4번 염색체, 남성 평균 131 cm, 여성 124 cm, 약 15,000–25,000명당 1명, 약 80% *de novo*, 산호색 삼각형)와 *FBN1*(마르판 증후군, 15번 염색체, 남성 >190 cm, 여성 175–180+ cm, 오른쪽 화살표가 붙은 청록색 마름모)의 단일 유전자 우성 극단과 대조합니다. 축 아래 막대는 성별과 유전적 계통(ancestry)에 따른 일반 성인 키 범위(157–183 cm)를 표시합니다. (b) 각 영역에 연결된 기전 비교로 *FGFR3*와 *FBN1*의 침투도(penetrance)가 완전한 우성 스위치와 두 별도 연구에서 확인된 양적유전 가산적 효과에 따른 형질 변이를 대조합니다. 두 연구는 540만 명(5.4M) 규모 GWAS(7,209개 genome 영역에 걸친 12,111개 SNP, 거의 대부분 common variant, Yengo et al. 2022)와 유럽인 WGS(n = 25,465, common variant와 빈도가 상대적으로 낮은 variant를 합쳐 h² = 0.68을 설명하며 MAF < 10%이고 LD가 낮은 variant가 0.31, LD가 높은 variant가 0.03을 차지함, Wainschtein et al. 2022)입니다.

지금까지 다룬 내용을 한데 모아 봅시다(**그림14-4**). 우리는 세 가지 시나리오를 살펴보았습니다.

**연골무형성증(우성)**: 4번 염색체의 *FGFR3* 유전자 mutation으로 발생하며 거의 항상 p.Gly380Arg 치환입니다. 이 단일 mutation만으로 성인 남성 약 131 cm, 여성 124 cm 수준의 저신장이 나타납니다. 이 mutation은 FGFR3 수용체를 과활성화해 성장판 연골세포의 증식을 억제합니다. **우성 allele**이므로 mutation을 지닌 copy 하나만으로 질환이 발병하며 완전 침투도(complete penetrance)를 보여 mutation을 가진 모든 사람에게 질환이 나타납니다. *FGFR3*의 두 copy가 모두 해당 mutation을 지니면 훨씬 심각한 형태의 연골무형성증이 나타나며 신생아 시기에 거의 항상 치명적입니다.

**마르판 증후군(우성)**: 15번 염색체의 *FBN1* 유전자에서 발생하는 1,000개 이상의 서로 다른 mutation이 원인입니다. 이 mutation들은 피브릴린-1 microfibril을 손상시켜 결합조직을 약화시키고 과도한 TGF-β 신호 전달을 촉발합니다. 그 결과 남성에서 흔히 190 cm를 넘는 큰 키와 함께 수정체 탈구 및 대동맥류 같은 특징이 나타납니다. 연골무형성증과 마찬가지로 **우성 allele**이어서 결함 copy 하나만으로 발병하며 침투도가 매우 높습니다(다만 개별 임상 특징의 발현 양상과 중증도는 사람마다 다를 수 있습니다).

**정상 범위 내 키의 개인차(가산적)**: *FGFR3*, *FBN1*을 포함한 여러 유전자에 걸친 수천 개의 variant가 영향을 미칩니다. 2022년 GWAS는 7,209개 genome 영역에 퍼진 **12,111개의 독립 SNP**(거의 대부분 MAF > 1%인 common variant)를 규명했습니다. Common variant와 빈도가 상대적으로 낮은 variant를 모두 합치면 키의 전체 표현형 분산 중 약 68%를 설명하며 그중 LD가 낮고 MAF가 10% 미만인 variant가 전체 표현형 분산 68%포인트 가운데 31%포인트를 설명합니다. 각 variant는 키를 1 cm의 일부분만큼 아주 조금씩 올리거나 내립니다. 개인의 키는 이 모든 효과의 누적 합계입니다. 대부분의 사람은 유전적 계통과 성별에 따라 157 cm에서 183 cm 사이(약 5피트 2인치~6피트)에 자리합니다. 이들은 각각 작은 효과를 지니는 **가산적 allele**이며 개인이 물려받은 allele의 조합과 각 allele의 효과가 합산되어 키의 연속적인 개인차를 형성합니다.

<iframe src="../assets/interactive/ch14-dominant-vs-additive-height.html" title="인간 키에서 가산적 allele 대 FGFR3 및 FBN1 우성 mutation의 효과 비교 인터랙티브 모형" loading="lazy" style="display:block;width:100%;height:656px;margin:1.5em 0 1em;border:0">

![성인 남성 평균 175 cm 분포에서 가산적 allele의 미세한 누적 이동과 FGFR3 및 FBN1 우성 mutation의 큰 이동을 대비한 화면](../assets/interactive/ch14-dominant-vs-additive-height.png)

</iframe>

이 모형은 양적유전 가산적 변이와 단일 유전자 우성 효과 사이의 크기 격차를 대비합니다. 수십 개의 가산적 allele은 성인 남성 평균 175 cm 주위에서 키를 수 cm 안팎만 이동시키지만 단일 우성 *FGFR3* p.Gly380Arg 치환은 −44 cm를 낮추고 우성 *FBN1* mutation은 키를 190 cm 이상으로 끌어올립니다.

이 대조는 뚜렷합니다(**그림14-5**). 단일 유전자 우성 allele은 전체를 제어하는 스위치처럼 작동합니다. 연골무형성증에서는 *FGFR3*의 단일 gain-of-function p.Gly380Arg 치환이 성장인자 자극이 없는 상태에서도 성장 억제 신호를 지속적으로 활성화하고 마르판 증후군에서는 1,000개가 넘는 *FBN1* mutation이 피브릴린-1 microfibril을 불안정하게 만들어 TGF-β 신호 전달을 과도하게 활성화함으로써 정상 copy를 압도해 예측 가능한 표현형을 만듭니다. 반면 가산적 allele은 위원회처럼 작동해 수천 개의 common SNP와 LD가 낮고 빈도가 상대적으로 낮은 variant가 각각 아주 작은 표를 던지고 그 합이 집단 전체에서 매끄러운 종 모양 분포를 이룹니다. 결정적으로 *FGFR3*와 *FBN1* 자체를 포함한 정확히 같은 유전자가 침투도가 완전한 rare 우성 mutation과 효과가 작은 common 가산적 variant를 모두 품을 수 있으며 이는 멘델 유전 질환과 정상 복합 형질(complex trait)의 개인 간 변이를 하나의 생물학적 연속선으로 연결합니다. 15장에서는 이러한 가산적 양적유전 양상이 인간 키에만 특유한 현상인지 아니면 인간 형질의 넓은 지형 전반을 지배하는지 살펴봅니다.

![연골무형성증, 양적유전 정상 키, 마르판 증후군의 전신 체형 비례와 장기 특징 및 염색체-성장판 기전 대조](../assets/figures/ch14_fig05_dominant_vs_polygenic_biology.png)

**그림 14-5. 단일 유전자 우성 스위치와 양적유전 가산적 allele이 만드는 전신 체형과 성장판 생물학의 대조.** (a) 공통 0–200 cm 성인 남성 키 눈금 위에 비율을 유지해 정렬한 성인 실루엣입니다(성인 여성 평균은 각 열에 별도 병기). 연골무형성증(왼쪽, 산호색, 남성 평균 약 131 cm, 여성 약 124 cm)은 정상 길이의 몸통과 함께 근위부 사지 단축(rhizomelia)과 대두증(macrocephaly)을 보입니다. 양적유전 정상 키(가운데, 남색, 남성 평균 약 175 cm, 여성 약 162 cm; 옆의 별도 괄호는 성별과 ancestry를 아우르는 일반 성인 범위 157–183 cm 표시)와 대조적으로 마르판 증후군(오른쪽, 청록색, 남성 >190 cm 열린 위쪽 화살표 표시, 여성 175–180+ cm)은 길고 가느다란 사지와 거미손가락증(arachnodactyly)과 함께 수정체 탈구(ectopia lentis, 앞쪽 안구 단면 확대창) 및 흉부 대동맥류(상행 및 흉부 대동맥 확장 확대창) 같은 전신 결합조직 이상을 동반합니다. (b) 각 체형 아래에 수직 정렬한 유전, 분자, 골격 기전입니다. 왼쪽(산호색): 4번 염색체 단완 *FGFR3*의 단일 우성 p.Gly380Arg 치환(환자의 97% 이상, 출생아 15,000–25,000명당 약 1명, 약 80% *de novo*)이 리간드 비의존적 수용체 이합체화와 지속적 MAPK/STAT1 억제 신호를 유발해 연골 생성을 줄이고 긴뼈를 짧게 만듭니다. 가운데(남색): 540만 명(5.4M) GWAS(전체 genome의 약 21%인 7,209개 영역에 걸친 12,111개 독립 SNP, 거의 대부분 MAF > 1%인 common variant이며 *FGFR3*와 *FBN1*의 미세 효과 common allele도 포함, Yengo et al. 2022)와 유럽인 WGS(n = 25,465, 전체 h² = 0.68, MAF < 10% low-LD variant 0.31, high-LD 0.03, Wainschtein et al. 2022)가 보여 주듯 키를 1 cm 미만으로 조금씩 올리거나 내리는 수천 개의 가산적 효과가 합산되어 정상적인 성장판 뼈 성장으로 이어집니다. 오른쪽(청록색): 15번 염색체 *FBN1*의 1,000개 이상 서로 다른 우성 mutation이 피브릴린-1 microfibril을 약화시켜 과도한 TGF-β 수용체 신호를 촉발하고 긴뼈의 과도한 신장을 일으킵니다.
