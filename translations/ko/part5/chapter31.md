# 31장. 진화 파운데이션 모델과 AI 가상세포

25장에서 30장까지 우리는 하나의 유전적 variant를 첫 통계적 단서에서 분자 기전까지 추적해 왔습니다. 순방향 유전학(forward genetics)은 어떤 locus가 질병과 연관되는지 찾아냅니다. 역방향 유전학(reverse genetics)은 CRISPR로 해당 locus를 편집하거나 CRISPRa로 기능이 보존된 copy의 발현을 높입니다. 후성유전체학(epigenomics)은 특정 조직에서 어떤 인핸서(enhancer)의 chromatin accessibility가 높아지는지 지도화하고 단일세포 QTL 연구는 특정 세포 유형에서 어떤 variant가 RNA나 단백질 수준을 바꾸는지 보여 줍니다. 이러한 방법들은 인간 유전학을 통계적 연관성의 발견을 넘어 분자 기전을 규명하는 학문으로 발전시켰습니다.

그러나 동시에 우리는 거대한 현실적 병목에 직면해 있습니다. 인간 genome에는 약 30억 염기쌍, 수백 가지 세포 유형, 수백만 개의 후보 조절 요소(regulatory element)가 존재합니다. 고처리량 CRISPR 스크리닝(high-throughput CRISPR screening)을 동원하더라도 어떤 연구실도 모든 인간 세포 유형에서 모든 유전적 variant, 인핸서 편집, 약물 조합을 시험할 수는 없으며 발달 단계별 실험은 더욱 어렵습니다. 실험대에 서기 전 유전학자들은 점점 더 예측적 질문을 던지고자 합니다. *특정 DNA variant, 유전적 perturbation(유전자 조작, 약물 처리, 외부 자극 등으로 생물학적 시스템의 상태를 변화시키는 개입), 또는 약물이 주어졌을 때 살아 있는 세포 안에서는 무슨 일이 일어날까요?*

이 질문에 답하기 위해 유전학은 실험 생물학에 **파운데이션 모델**(foundation model)을 결합하고 있습니다. 파운데이션 모델은 새로운 과제에 적용되기 전에 방대한 생물학 데이터셋으로 사전학습(pretraining)되어 DNA, 단백질, 세포의 일반 규칙을 익히는 대규모 신경망(large neural network)입니다. 조직이나 질병마다 작은 모델을 따로 학습시키는 대신 수십억 개의 DNA 염기나 수억 개의 단일세포에서 패턴을 흡수해 variant 효과를 예측하고 종을 넘어 세포 정체성을 대응시키며 세포 반응을 모의실험합니다. 이러한 **AI 가상세포**(AI virtual cell)가 이미 무엇을 해낼 수 있는지, 그리고 진화생물학이 예측 가능성에 어떤 엄격한 한계를 부여하는지를 이해하는 것이 이 책에서 마지막으로 다루는 현대 인간 유전학의 최전선입니다.

---

## 선형 DNA 서열에서 진화 파운데이션 모델까지

Genome에서 어느 부분이 가장 중요한지 알고 싶다면 진화가 이미 역사상 가장 거대한 mutagenesis(변이 유발) 실험을 수행해 두었습니다. 약 35억 년(3.5 billion years) 동안 살아 있는 유기체 전반에 무작위 mutation이 나타났고 자연선택은 필수 단백질, 스플라이싱 부위(splice site), 조절 요소를 망가뜨리는 변화를 걸러 냈습니다(**그림31-1a**). 2부에서 우리는 종 간 genome 비교가 어떻게 진화적 보존(evolutionary conservation)과 유전적 제약(genetic constraint)을 드러내는지 살펴보았습니다. 현대의 DNA 파운데이션 모델은 바로 그 진화 기록을 예측 엔진으로 바꿉니다.

사전도 없이 여러 언어로 쓰인 책 수백만 권을 읽으며 모든 문장에서 다음 단어를 맞혀 보려고 한다고 상상해 봅시다. 충분히 많은 글을 거치면 문법, 구두점, 의미를 저절로 체득하게 됩니다. **Genomic language model**(유전체 언어 모델)은 이러한 자기지도학습(self-supervised learning) 원리를 DNA에 직접 적용합니다. 방대한 서열 집합에서 가려지거나 다음에 올 염기를 예측하면서 모델은 A, C, G, T로 이루어진 원래의 DNA 서열만으로 프로모터(promoter), 엑손-인트론 경계(exon–intron boundary), 전사인자 결합 부위(transcription-factor binding site), 해독틀(reading frame) 같은 생물학적 문법을 스스로 발견합니다(**그림31-1b**).

**Evo 2**는 진화적 DNA 사전학습이 현재 어디까지 도달했는지 잘 보여 줍니다([Brixi et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10176-5)). 70억 개(7 billion)와 400억 개(40 billion) 매개변수(parameter)의 StripedHyena 2 구조로 구축된 Evo 2는 세균, 고균, 진핵생물, 박테리오파지를 아우르는 9조 염기쌍(9 trillion bp) 이상을 최대 1 Mb 길이의 컨텍스트 윈도우(context window)에서 단일 염기 해상도로 학습했습니다. 엑손이나 splice junction 내부의 단일 염기 변화는 진화가 보존한 서열 패턴을 깨뜨리므로 Evo 2는 임상 질환 레이블(label) 학습 없이도 병원성 coding 및 non-coding mutation의 순위를 매기는 **제로샷 variant 효과 점수화**(zero-shot variant effect scoring)를 수행할 수 있습니다(**그림31-1c**). 생물학 전공 학생에게 더욱 놀라운 점은 연구진이 뒤엉킨 신경 신호를 해석 가능한 개별 특징(feature)으로 분리하는 도구인 **희소 오토인코더**(sparse autoencoder)로 Evo 2 신경망 내부의 활성값(internal activation)을 탐색했을 때 순수한 서열 예측만으로 엑손, 인트론, 전사인자 motif, 단백질 구조 요소, 프레임시프트 오류(frameshift error)에 선택적으로 반응하는 내부 표현이 모델 내부에 자발적으로 조직되어 있었다는 사실입니다.

Evo 2가 실험 assay 레이블(label) 없이 진화 DNA 서열에서 직접 학습하는 한편 이를 보완하는 지도학습 기반 서열-기능 예측 모델(supervised sequence-to-function model)은 긴 DNA 구간으로부터 28장과 29장에서 배운 기능적 측정값을 직접 예측합니다. **AlphaGenome**은 1 Mb DNA 창을 입력받아 유전자 발현, chromatin accessibility, 히스톤 변형(histone modification), 3D 염색질 접촉(3D chromatin contact), RNA splice junction 등 11개 분자 데이터 유형(modality)에 걸친 5,930개 인간 genomic track을 최대 1 bp 해상도로 1초 미만에 예측합니다([Avsec et al. 2026, Nature](https://doi.org/10.1038/s41586-025-10014-0); **그림31-1d**). 26개의 variant 효과 평가 벤치마크 중 이 단일 통합 모델은 25개에서 개별 assay에 특화된 모델과 대등하거나 이를 능가했습니다. **AlphaGenome 2**([Gayoso et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.11.765857))는 조건 정보로 조절되는 U-Net(condition-modulated U-Net)으로 이 구조를 확장해 단일세포 pseudobulk 트랙 3,977개와 DNA 메틸화(DNA methylation) 트랙 185개를 추가함으로써 모델을 별도로 미세조정(fine-tuning)하지 않고도 관찰된 세포 유형별 유전자 발현 정보를 조건으로 사용해 예측할 수 있습니다. 이 틀을 이용해 저자들은 510개 단일세포 및 bulk 조건에서 6,825,839개의 single-nucleotide variant 효과를 점수화하고 단백질 코딩 유전자(protein-coding gene)와 long non-coding RNA(lncRNA) 유전자 39,323개를 포괄하는 640개 조건의 genome 전체 enhancer-to-gene(E2G) 지도를 구축했습니다.

![엑손 끝에서 나란히 맞춘 네 종의 DNA, 다음 글자를 맞히는 예 두 가지, 점수를 매긴 변화 54개의 격자, 인핸서의 변화 전후 신호 곡선](../assets/figures/ch31_fig01_dna.png)

**그림 31-1. 모델이 DNA에서 읽어 내는 것.** (a) 엑손의 끝과 인트론의 시작입니다. 인간 서열과 다른 글자는 진한 색입니다. 엑손과 그 경계(GT)에서는 드물고 인트론 안쪽으로 가면 흔합니다. (b) 모델은 DNA 구간을 읽고 글자마다 다음에 올 확률(막대 높이)을 매깁니다. 엑손이 끝나고 인트론의 첫 G가 나온 자리에서는 T라고 거의 확신하고 인트론 한가운데에서는 확신하지 못합니다. (c) 칸 하나가 패널 a의 인간 서열에서 일어날 수 있는 변화 하나이고 검은 점은 원래 있던 글자입니다. 모델이 새 글자를 예상하지 못할수록(붉은색) 그 변화는 해로울 가능성이 큽니다. GT가 바뀌거나 종결 코돈이 새로 생기는 변화의 점수가 가장 나쁩니다. (d) AlphaGenome 같은 모델은 DNA에서 측정값을 예측합니다. 붉은 별은 인핸서(파란색)에 생긴 변화이고 초록 상자는 유전자의 엑손이며 꺾인 화살표는 유전자의 시작점입니다. 옅은 곡선은 변화가 없을 때, 진한 곡선은 변화가 있을 때의 예측입니다. 서열, 점수, 곡선은 예시입니다.

DNA 서열 모델은 한 mutation이 염색체 위의 국소 전사, 스플라이싱, 염색질 상태를 어떻게 바꾸는지 알려 줍니다. 그러나 살아 있는 세포는 개별 locus의 작용만으로 설명할 수 없으며 동시에 상호작용하는 수천 개 발현 유전자의 역동적 집합체입니다. 세포 전체를 모델링하고 인간, 동물 모델, 생명 나무의 먼 가지에 걸친 세포 상태를 비교하기 위해 유전학자들은 단일세포 수준에서 구축된 파운데이션 모델이 필요했습니다.

---

## 보편적 세포 언어로서의 단백질 진화: UCE와 TranscriptFormer

인간 뇌에서 얻은 단일세포 RNA-seq 데이터셋을 제브라피시 뇌나 심지어 해양 해면동물의 데이터셋과 비교하려고 한다고 가정해 봅시다. 얼핏 보면 유전자 발현 행렬을 나란히 세우고 비교하면 될 것처럼 간단해 보입니다. 그러나 실제로는 이 접근법이 거의 곧바로 무너집니다.

왜 그럴까요? 표준 단일세포 행렬은 유전자 이름을 임의의 행 이름으로 취급하기 때문입니다. 인간의 *SCN2A*, 마우스의 *Scn2a*, 제브라피시의 중복 유전자 *scn1laa*와 *scn1lab*은 문자열이 같지 않으며 수억 년의 진화 과정에서 일어난 유전자 중복(gene duplication)과 유전자 소실(gene loss)은 복잡한 일대다 및 다대다 **paralog**(유전자 중복으로 갈라진 상동 유전자) 유전자군을 만들어 냅니다. 전통적인 종 간 분석은 수작업으로 구축한 **일대일 ortholog 대응표**(one-to-one ortholog table; ortholog는 종 분화로 갈라진 상동 유전자)로 이 문제를 우회하려 하지만 이 방법은 중복 유전자를 버리고 계통 특이적 유전자(lineage-specific gene)를 누락시키며 계통적으로 멀리 떨어진 생물을 비교할 때는 완전히 작동하지 않습니다.

진화생물학의 핵심 통찰이 이 어휘 문제를 해결했습니다. 종 특이적 이름 대신 유전자가 코딩하는 단백질의 아미노산 서열로 유전자를 식별하는 것입니다. 생명 나무 전반의 수백만 개 단백질 서열로 사전학습된 150억 개(15 billion) 매개변수의 **단백질 언어 모델**(protein language model)인 **ESM-2**는 어떤 단백질의 아미노산 서열이든 5,120개 숫자로 이루어진 밀집 벡터(dense vector)인 **임베딩**(embedding)으로 변환합니다. 진화는 단백질 접힘(protein folding)과 생화학적 기능을 유지하는 아미노산 패턴을 보존하므로 인간, 마우스, 어류, 산호의 상동 단백질(homologous protein)은 ESM-2 벡터 공간에서 자동으로 서로 가까운 곳에 놓입니다. 이렇게 고정(freeze)한 ESM-2 단백질 임베딩을 모델에서 유전자를 표현하는 공통 어휘(gene vocabulary)로 삼으면 단일세포 모델은 ortholog 대응표 없이도 필요한 서열 정보가 확보된 모든 종에서 통하는 보편적 생물학 언어를 얻게 됩니다.

2026년에 발표된 두 기념비적 모델인 **Universal Cell Embeddings**(UCE)와 **TranscriptFormer**는 이러한 단백질 임베딩 기반 전략의 위력을 잘 보여 줍니다(**그림31-2**, **표31-1**).

아래 애니메이션은 인간, 제브라피시, 그리고 학습 데이터에 포함되지 않은 돌산호(unseen species)에 걸쳐 일대일 ortholog 대응표와 고정된 ESM-2 단백질 임베딩을 비교합니다. 유전자 기호 표는 중복된 제브라피시 paralog(`scn1laa`, `scn1lab`)와 대응되지 않는 산호 유전자(`LOC_8412`)에서 무너지지만 보존된 아미노산 motif는 높은 유사도의 ESM-2 벡터를 만들어 ortholog 대응표 없이도 세 종의 세포를 종 간 공통 세포 유형별 군집으로 모읍니다.

<iframe src="../assets/animations/protein-anchored-cell-space.html" title="ESM-2 단백질 임베딩이 ortholog 대응표 없이 종 간 세포를 정렬하는 방식" loading="lazy" style="display:block;width:100%;height:567px;margin:1.5em 0 1em;border:0">

![ESM-2 단백질 임베딩이 ortholog 대응표 없이 종 간 세포를 정렬하는 방식](../assets/animations/protein-anchored-cell-space.png)

</iframe>

### Universal Cell Embeddings(UCE)

**Universal Cell Embeddings**(UCE)는 8개 종의 300개 이상 데이터셋에서 추출한 3,600만 개(36 million) 이상의 세포로 학습한 33층, 6억 5,000만 개(650 million) 이상 매개변수의 자기지도학습 기반 트랜스포머(self-supervised transformer)입니다([Rosen et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10689-z)). 고정된 인간 유전자 목록에 의존하지 않고 세포를 트랜스포머에 입력하기 위해 UCE는 각 세포를 **세포 문장**(cell sentence)으로 바꿉니다. 그 세포에서 발현된 유전자 중 발현 수준에 가중치를 두어 1,024개의 유전자 토큰(gene token)을 표본 추출하고 염색체 위의 물리적 순서대로 정렬한 뒤 각 유전자를 고정된 5,120차원 ESM-2 단백질 벡터로 치환하고 요약 토큰(summary token, `CLS`)을 덧붙입니다. 이 세포 문장을 33층 인코더(encoder)에 통과시키면 세포의 생물학적 상태를 나타내는 하나의 1,280차원 벡터가 생성됩니다(**그림31-2a**).

![세포의 mRNA가 염색체 순서로 늘어선 단백질, 숫자 목록, 지도 위의 점으로 바뀌는 과정과 같은 세포를 주머니로 보고 유전자를 하나씩 더하는 과정](../assets/figures/ch31_fig02_cells.png)

**그림 31-2. 세포를 읽는 두 가지 방법.** 색 하나가 유전자 하나이고 회색은 다른 유전자입니다. 패널 a의 지도에서만 색이 세포 유형을 뜻합니다. (a) UCE는 세포가 발현하는 유전자 가운데 1,024개를 골라 염색체 위의 순서대로 늘어놓고 각 유전자를 그 단백질을 나타내는 숫자로 바꿉니다. 그러면 세포마다 숫자 1,280개의 목록(파란색의 짙고 옅음)이 하나 나오고 이 목록이 지도에서 세포의 자리(검은 점)를 정합니다. 같은 유형의 세포는 서로 가까이 놓입니다. (b) TranscriptFormer는 순서를 따지지 않습니다. 주머니에 이미 든 유전자를 보고 다음에 어느 유전자가 올지 묻고 이어서 그 mRNA가 몇 개인지 묻습니다. 유전자를 이미 골랐으므로 개수는 1부터 시작합니다. 유전자 여섯 개로 수천 개를 대신했고 양은 모두 예시입니다.

UCE는 종별 유전자 인덱스를 모델에 미리 고정해 두지 않으므로 재학습 없이 완전히 새로운 데이터셋은 물론 학습에 포함되지 않은 종까지 같은 공유 세포 임베딩 공간(shared cell space)에 배치하는 **제로샷 전이**(zero-shot transfer)를 수행할 수 있습니다. 581,430개 세포로 구성된 인간 Tabula Sapiens v.2 지도에서 UCE는 제로샷 세포 유형 표현 성능(cell-type representation)에서 Geneformer를 전반적으로 13.9% 앞섰습니다. 학습에 전혀 포함되지 않은 종에서도 UCE는 아프리카 녹색원숭이 세포 유형 17개 중 17개에서 대응하는 세포 유형의 참조 중심점(reference centroid)이 거리 기준 상위 3개에 포함되도록 정렬했고 벌거숭이두더지쥐 세포 유형 24개 중 17개를 대응하는 인간 세포 유형의 중심점에 가장 가깝게 배치했으며 발달 중인 닭 심장 세포 유형 15개 중 12개에서 대응하는 중심점이 상위 2개에 포함되도록 정렬했습니다(**그림31-3a**). 학습 중 발달 분류 체계를 제공받지 않았는데도 UCE의 세포 임베딩 공간은 세포 온톨로지(Cell Ontology) 계층을 복원하고 80% 이상의 정확도로 배엽(embryonic germ layer; 외배엽, 중배엽, 내배엽)에 따라 세포를 구분했습니다.

인간 유전학 관점에서 특히 돋보이는 성과는 보편 세포 지도가 조직 속에 숨어 있던 희귀 세포를 찾아낼 수 있다는 점입니다. 연구진은 UCE를 이용해 저산소 상태를 감지하고 적혈구 생성을 촉진하는 신장의 특수 세포인 에리트로포이에틴(erythropoietin, EPO) 생성 **Norn 세포**(Norn cell)를 탐색해 98.3% 정확도로 해당 세포를 다시 식별했고 이어 신장 바깥의 인간 폐, 심장, 그리고 특발성 폐섬유증(idiopathic pulmonary fibrosis, IPF) 폐 조직에서도 전사 양상이 일치하는 Norn 유사 세포를 발견했습니다([Rosen et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10689-z); **그림31-3b**).

### TranscriptFormer

UCE가 염색체 순서로 정렬된 세포 문장을 정적 요약 벡터(static summary vector)로 부호화한다면 **TranscriptFormer**는 진화 정보를 활용한 세포 모델링을 생성형 모델로 확장합니다([Pearce et al. 2026, Science](https://doi.org/10.1126/science.aec8514)). TranscriptFormer는 추론(inference) 시 활성 매개변수(active parameter) 3억 200만 개(302 million)이며 학습 과정에서 업데이트되지 않는 유전자 임베딩을 포함하면 총 약 10억 7,000만 개(1.07 billion)를 갖춘 12층 **생성형 트랜스포머**(generative transformer)로, 약 15억 3,000만 년(1.53 billion years)의 진화적 분기를 아우르는 12개 종의 1억 1,200만 개(112 million) 세포로 사전학습되었습니다. 가장 다양한 종을 포괄하는 모델인 `TF-Metazoa`는 척추동물 6종, 무척추동물 4종, 출아 효모, 말라리아 원충 *Plasmodium falciparum*을 통합하며 동반 모델로 `TF-Exemplar`(5개 종 1억 1,000만 개(110 million) 세포)와 `TF-Sapiens`(인간 5,700만 개(57 million) 세포)가 있습니다.

세포질 안에서 세포의 전사체(transcriptome)가 실제로 어떤 형태로 존재하는지 떠올려 봅시다. mRNA 분자들은 염색체상의 유전자 순서대로 배열되어 있지 않고 순서가 없는 전사산물(transcript)의 집합으로 함께 존재합니다. TranscriptFormer는 전사산물의 순서를 고려하지 않고 각 유전자의 전사산물 개수를 표현하는 생성형 **bag-of-transcripts** 모델링 방식으로 이러한 생물학적 특성을 직접 반영합니다. 고정된 ESM-2 단백질 임베딩과 시퀀싱 실험법을 명시하는 assay token(sequencing assay token)을 결합해 모델은 다음으로 생성할 전사산물이 *어느 유전자*에서 유래하는지(유전자에 대한 범주형 분포, categorical distribution)와 그 유전자의 *전사산물이 몇 개* 존재하는지(0-절단 포아송 분포, zero-truncated Poisson distribution)를 순차적으로 예측하며 세포의 전사산물을 생성하는 법을 학습합니다(**그림31-2b**).

이러한 생성형 방식과 광범위한 진화적 분기를 포괄하는 사전학습은 종 간 전이, 인간 세포 지도, 약물 반응 과제 전반에서 뚜렷한 성능 향상을 이끌었습니다(**그림31-3c**). 학습에 포함되지 않은 6개 종의 세포 유형 분류에서 `TF-Metazoa`는 평균 macro F1 0.778, `TF-Exemplar`는 0.770을 기록해 UCE의 0.701을 앞섰으며 인간과 약 6억 8,500만 년(685 million years) 전에 갈라진 미학습 돌산호에서도 0.65를 넘는 macro F1을 유지했습니다. 인간 Tabula Sapiens 2.0에서는 `TF-Exemplar`가 macro F1 0.910(`TF-Metazoa` 0.907, UCE 0.906)을 달성했고 SARS-CoV-2 감염 세포에서는 TranscriptFormer가 0.859를 기록했습니다. Tahoe-100M 데이터셋의 95개 약물 perturbation 평가에서는 `TF-Sapiens`가 평균 AUC 0.879에 도달해 UCE(0.779), scGPT(0.774), scVI(0.709)를 앞질렀습니다.

![짝을 찾은 세포 유형을 채운 점으로 나타낸 열 종의 계통수, 붉은 세포가 몇 개씩 있는 장기 세 개, 시험 점수 열 개의 점 그림](../assets/figures/ch31_fig03_species.png)

**그림 31-3. 종과 장기를 넘어.** (a) 점 하나가 UCE가 학습에서 보지 못한 종의 세포 유형 하나입니다. 초록 점은 맞는 세포 유형과 짝을 이룬 것입니다. 녹색원숭이는 맞는 유형이 가장 가까운 세 개 안에, 닭 심장은 두 개 안에 든 경우이고 벌거숭이두더지쥐는 인간의 같은 유형이 가장 가까운 경우입니다. 계통수는 갈라진 순서만 보여 주며 실제 거리를 나타내지 않습니다. 붉은 점은 돌산호와 갈라진 때와 말라리아 원충까지 포함한 TranscriptFormer의 학습 종 가운데 가장 오래전에 갈라진 때를 가리킵니다. (b) Norn 세포(붉은색)는 신장에 있는 드문 세포이며 UCE는 폐와 심장에서도 비슷한 세포를 찾았습니다. 세포 수는 예시입니다. (c) TranscriptFormer(TF, 초록색), UCE(파란색), 다른 모델(회색)의 점수입니다. 앞의 두 묶음은 macro F1이고 마지막 묶음은 약물 95개의 평균 AUC입니다. TF는 12개 종, 5개 종, 인간 세포로만 학습한 것이 있습니다. 축은 0.6에서 시작합니다.

TranscriptFormer의 임베딩 공간 안에 자발적으로 나타난 진화생물학적 구조 역시 놀랍습니다. 종 간 상동 세포 유형(homologous cell type) 사이의 cosine similarity는 진화적 분기 시간과 밀접하게 연동되어(Spearman r = −0.705, p = 0.004) 단일세포 유전자 발현만으로 계통발생적 관계를 재구성했습니다. 가장 초기에 분기한 동물 중 하나인 해면동물의 깃세포(choanocyte)가 척추동물의 감각 뉴런으로 대응되어 동물 감각 기능을 담당하는 생물학적 시스템의 기원에 관한 오랜 진화 가설을 뒷받침했습니다. 심지어 단세포 효모의 환경 스트레스 상태도 10건 중 9건에서 동물 배아 전구세포(embryonic progenitor cell) 상태로 대응되었습니다. 마지막으로 TranscriptFormer는 생성형 모델이므로 생물학자가 전사인자로 "프롬프트(prompt)"를 주어 함께 발현(co-expression)될 유전자를 물어볼 수 있습니다. 예를 들어 세포주기 조절자인 `FOXM1`을 프롬프트로 입력하자 우연히 기대되는 4.1개에 비해 STRING v12.0 네트워크에서 알려진 상호작용 파트너 105개를 반환했습니다([Pearce et al. 2026, Science](https://doi.org/10.1126/science.aec8514)).

아래 애니메이션은 sequencing assay token과 `FOXM1` 프롬프트에 조건화된 TranscriptFormer의 2단계 생성형 bag-of-transcripts 반복 생성 과정을 보여 줍니다. 각 단계에서 모델은 범주형 분포로부터 다음에 선택할 유전자 식별 정보를, 0-절단 포아송 분포(`k >= 1`)로부터 그 전사산물 수를 표본 추출하며 무관한 표지자(`GFAP`, `HBB`)보다 STRING 세포주기 파트너(`TPX2`, `CCNB1`, `KIF18B`)의 확률을 높입니다.

<iframe src="../assets/animations/transcript-bag-generation.html" title="TranscriptFormer가 bag-of-transcripts를 생성하고 FOXM1 프롬프트에 반응하는 과정" loading="lazy" style="display:block;width:100%;height:562px;margin:1.5em 0 1em;border:0">

![TranscriptFormer가 bag-of-transcripts를 생성하고 FOXM1 프롬프트에 반응하는 과정](../assets/animations/transcript-bag-generation.png)

</iframe>

**표 31-1. 인간 유전학의 주요 2026년 DNA, 진화 세포, perturbation 파운데이션 모델 비교.**

| 모델 | 생물학적 층위 | 학습 데이터(training corpus) | 진화적 범위 | 핵심 역량 | 참고문헌 |
|---|---|---|---|---|---|
| **Evo 2** | DNA 서열(1 Mb, 1 bp) | 9조 bp 이상(7B / 40B StripedHyena 2) | 세균, 고균, 진핵생물, 파지 | 제로샷 variant 점수화; 희소 오토인코더를 통한 엑손 및 motif 관련 특징 해석 | [Brixi et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10176-5) |
| **AlphaGenome / AlphaGenome 2** | DNA 서열에서 조절 관련 track 예측(1 Mb, 1 bp) | bulk 트랙 5,930개(11개 modality) + 단일세포(RNA 및 ATAC) 3,977개 / 메틸화 185개 트랙 | 인간 및 마우스 기능유전체학 | 통합 variant 효과 예측(1초 미만); 640개 조건 E2G 지도 | [Avsec et al. 2026, Nature](https://doi.org/10.1038/s41586-025-10014-0); [Gayoso et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.11.765857) |
| **UCE** | 단일세포 전사체(ESM-2 기반) | 세포 36M 이상(데이터셋 300개 이상; 33층 650M 이상 인코더) | 동물 8종 | 제로샷 종 간 세포 정렬; 희귀 세포 발굴(Norn 세포) | [Rosen et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10689-z) |
| **TranscriptFormer** | 생성형 단일세포 전사체(ESM-2 기반) | 세포 112M(12층 302M 활성 생성형 트랜스포머) | 12종(약 15억 3,000만 년(1.53 billion years)) | 산호로의 종 간 전이; 모델에서 창발적으로 나타난 계통발생적 관계; 전사인자 프롬프트 기반 유전자 예측 | [Pearce et al. 2026, Science](https://doi.org/10.1126/science.aec8514) |
| **State** | 단일세포 임베딩 + perturbation 상태 전이 | 세포 지도 167M(SE) + perturbation 세포 110.9M(ST) | 다종 ESM-2 기반 + 인간 perturbation 코호트 | 학습에서 제외한 조건에 걸친 집단 수준 perturbation 반응 예측 | [Adduri et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.07.052) |

---

## 정적 세포 지도에서 perturbation 가상세포와 가상 배아까지

UCE와 TranscriptFormer는 신경망이 *기존* 세포 상태의 통합 지도를 구축할 수 있음을 보여 주었습니다. 그러나 CRISPR 스크리닝 실험을 설계하거나 후보 치료제를 평가하는 유전학자에게 현재 세포의 모습을 기술하는 것은 목표의 절반에 불과합니다. 우리는 전사인자의 발현을 knockdown하거나 인핸서를 편집하거나 저분자 약물(small-molecule drug)을 처리했을 때 세포 상태가 어떻게 *변화*할지도 알고 싶습니다.

널리 인용된 학계 로드맵에서 연구자들은 이러한 목표를 **AI 가상세포**(AI Virtual Cell, AIVC)로 정립했습니다([Bunne et al. 2024, Cell](https://doi.org/10.1016/j.cell.2024.11.015); 기전적 세포 모의실험과 함께 검토한 종설은 [Ma et al. 2026, Briefings in Bioinformatics](https://doi.org/10.1093/bib/bbag562)). AIVC는 긴밀하게 맞물린 두 구성요소 위에 세워집니다.

- **보편 표현(Universal Representations, UR)**: 분자, 단일세포, 다세포 조직을 assay와 종을 넘어 공통 좌표 공간에 배치하는 공유 수학적 지도입니다.
- **가상 도구(Virtual Instruments, VI)**: 그 표현 공간 안에서 작동하는 전용 신경망 모듈로, 내부 세포 표현을 유전자 발현, chromatin accessibility, 세포 생존도(cell viability) 같은 구체적 실험 측정값으로 변환하는 **디코더**(Decoder)와 유전적 variant, CRISPR 편집, 사이토카인, 약물 같은 외부 perturbation이 perturbation을 가하지 않은 상태의 세포를 새로운 상태로 어떻게 변화시키는지 예측하는 **상태 변화 예측 모듈**(Manipulator)로 구성됩니다.

초기 단일세포 파운데이션 모델은 거의 전적으로 관찰 데이터 기반의 정적 세포 atlas만으로 학습되었습니다. 정적 세포 atlas 모델에게 전혀 새로운 유전적 perturbation을 예측하라고 요구하는 것은 세계 지도를 보고 다리가 무너졌을 때 교통량이 어떻게 우회할지 맞히라고 하는 것과 비슷합니다. 모든 동네의 위치를 아는 것은 도움이 되지만 실제로 통제가 생겼을 때 교통이 어떻게 반응하는지에 관한 자료가 여전히 필요합니다.

**State**는 표현 학습(representation learning)과 perturbation에 따른 상태 전이(state transition) 모델링을 명시적으로 분리함으로써 이 간극을 메웁니다([Adduri et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.07.052)). 첫 번째 구성요소인 **State Embedding**(SE)은 세포 상태를 포착하기 위해 14,420개 데이터셋의 1억 6,700만 개(167 million) 세포로 학습한 6억 개(600 million) 매개변수의 ESM-2 기반 모델입니다. 두 번째 구성요소인 **State Transition**(ST)은 약물을 처리한 **Tahoe-100M**(1억 60만 개(100.6 million) 세포), 사이토카인으로 자극한 면역세포 **Parse-PBMC**(970만 개(9.7 million) 세포), CRISPR 유전적 perturbation을 가한 **Replogle-Nadig**(643,000개 세포) 같은 대규모 perturbation 코호트로 직접 학습한 양방향 집합 트랜스포머(set-transformer)입니다. State Transition은 단일 평균 발현 프로필만 예측하는 대신 perturbation을 가하지 않은 세포 *집합*을 입력으로 사용하며 perturbation 이후 예측된 세포 상태 분포가 실제 실험 집단의 생물학적 이질성(biological heterogeneity)과 일치하도록 **energy-distance 손실**(maximum mean discrepancy, MMD 계열의 분포 거리 손실)을 최소화합니다(**그림31-4a**). 학습에서 제외되었으며 데이터에서 충분히 대표되지 않은 세포 조건에서 State는 perturbation 구별 성능(perturbation discrimination)을 Tahoe-100M에서 66%, Parse-PBMC에서 29%, Replogle-Nadig에서 10% 개선했으며(**그림31-4b**) 약물 유도 세포 생존도 변화 예측에서는 perturbation 평균 기준 모델(perturbation-mean baseline)의 0.31 대비 변화량에 대한 Pearson 상관계수(Pearson delta correlation) 0.52에 도달했습니다([Adduri et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.07.052)).

AlphaFold의 단백질 구조 예측 혁신을 이끈 CASP 블라인드 경진대회처럼 가상세포의 주장을 엄정하게 검증하기 위해 학계는 **가상세포 챌린지**(Virtual Cell Challenge)를 출범시켰습니다([Roohani et al. 2025, Cell](https://doi.org/10.1016/j.cell.2025.06.008)). 이 챌린지는 H1 인간 배아줄기세포(human embryonic stem cell)에서 수행한 300개 CRISPRi perturbation에 걸친 약 300,000개 scRNA-seq 프로필 표준 벤치마크를 중심으로 구성되며 학습용(training) perturbation 150개, 공개 검증용(validation) perturbation 50개, 평가 중 실험 정답이 비공개로 유지되는 테스트용(test) perturbation 100개로 나뉩니다(**그림31-4c**). 제출 모델은 differential expression 정확도, perturbation 구별 성능(한 perturbation의 예측 효과를 다른 perturbation과 구별할 수 있는지), 평균 절대 오차(mean absolute error)로 종합 평가됩니다.

![약물 전후의 세포와 두 가지 예측을 점으로 쌓은 그림, 개선 폭을 나타낸 막대 세 개, 세 무리로 나눈 점 300개](../assets/figures/ch31_fig04_perturb.png)

**그림 31-4. 세포의 반응을 예측하기.** (a) 점 하나가 세포 하나입니다. 약물을 준 뒤 세포의 절반은 어떤 유전자의 RNA를 더 많이 만들고 절반은 그대로입니다. 예측한 평균(파란 선)은 세포가 하나도 없는 곳에 놓입니다. 세포 집단 전체를 예측하는 모델(초록색)은 두 무리를 모두 보여 줄 수 있습니다. 세포는 시뮬레이션입니다. (b) 학습에서 뺀 세포 조건에서 State가 perturbation을 얼마나 더 잘 구별하는지 나타냅니다. 자료는 Tahoe-100M(약물), Parse-PBMC(사이토카인), Replogle-Nadig(CRISPR)입니다. (c) 가상세포 챌린지입니다. 점 하나가 인간 배아줄기세포에서 CRISPRi로 발현을 낮춘 유전자 하나입니다.

더 멀리 내다보면 인간 유전 질환은 배양 접시에 홀로 떠 있는 단일세포 안에서만 전개되는 경우가 드뭅니다. 발달 질환은 세포가 분열하고 이동하며 이웃과 신호를 주고받아 3D 장기로 접히는 과정에서 발생합니다. 2026년 전망 논문은 가상세포에서 3D spatial transcriptomics, 시간에 따른 변화를 측정한 멀티오믹스(multi-omics), 생세포 현미경 관찰(live microscopy), 세포 계통 추적(lineage tracing)을 결합해 시공간 속에서 기관 형성(organogenesis)을 모의실험하는 다중 척도 시공간 모델인 **가상 배아**(virtual embryo)로의 다음 확장을 제시합니다([Cao et al. 2026, Nature Methods](https://doi.org/10.1038/s41592-026-03055-4)).

---

## 공유 단백질과 perturbation 반응 불일치의 진화적 원인

이 시점에서는 더 큰 지도로 학습한 더 거대한 트랜스포머가 결국 유전학의 모든 예측 문제를 해결하리라고 생각하기 쉽습니다. 그러나 2026년 가상세포 연구가 남긴 가장 중요한 교훈은 지극히 생물학적인 것이며 28장에서 30장까지 익힌 단백질 코딩 유전자와 *cis*-조절 요소의 구분으로 곧바로 연결됩니다.

스스로에게 물어봅시다. *수억 년의 진화 동안 실제로 보존되는 것은 무엇이고 빠르게 변하는 것은 무엇일까요?*

단백질 코딩 엑손은 강한 **정화 선택**(purifying selection)을 받습니다. 나트륨 채널이나 RNA 중합효소 소단위체의 촉매 아미노산을 바꾸면 대개 단백질이 망가져 적합도(fitness)가 떨어집니다. 그 결과 ortholog 간 단백질 서열 유사성은 `dN/dS`로 평가한 evolutionary constraint(진화 과정의 선택적 제약, Spearman ρ ≈ −0.8)와 밀접한 상관관계를 보입니다(**그림31-5a**). 반면 유전자가 언제 어디서 켜질지, 신호전달 자극이나 전사인자에 얼마나 강하게 반응할지는 훨씬 빠르게 진화하는 non-coding 인핸서, 사일런서(silencer), 염색질 고리(chromatin loop)가 좌우합니다. 최근 비교 분석은 두 특성 간 연관성의 약화와 분리를 극명하게 보여 줍니다. 종 간 단백질 ortholog의 서열 동일성(sequence identity)은 유전자가 서로 다른 세포 상태에서 얼마나 유연하게 활용되는지와 거의 0에 가까운 상관을 보이며(Spearman ρ ≈ 0.01; [İnecik et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.11.766029); **그림31-5b**), 포유류 소뇌 발달의 비교 단일세포 후성유전체학 연구에서도 공유 인핸서 중 약 9–24%만 종 간에 동일한 발달 활성 프로그램을 유지했습니다([Sarropoulos et al. 2026, Science](https://doi.org/10.1126/science.adw9154); **그림31-5c**).

이러한 진화적 비대칭성은 AI 가상세포의 성능이 유전학 과제에 따라 극명하게 갈리는 이유를 설명합니다.

- **세포 정체성 정렬이 성공하는 이유**: 뉴런, 면역세포, 상피세포, Norn 세포 같은 주요 세포 유형은 오랜 진화 과정에서 보존된 단백질들의 상당 부분 공통된 조합을 발현합니다. 고정된 ESM-2 임베딩은 종을 넘어 이러한 공유 단백질 프로그램을 포착하는 데 탁월합니다(**그림31-3a**).
- **Perturbation 반응 예측이 조절 장벽에 부딪히는 이유**: 유전자 A를 knockdown했을 때 유전자 B가 바뀌려면 바로 그 종, 조직, 염색질 조건에서 A와 B를 연결하는 특정 인핸서 기반 조절 연결 관계(regulatory wiring, 유전자와 조절 요소 사이의 기능적 연결 관계)가 유지되고 관련 조절 영역에 접근할 수 있어야 합니다(**그림31-5d**). 두 단백질의 아미노산 서열이 똑같다는 사실만으로는 마우스와 인간 사이, 혹은 줄기세포와 피질 뉴런 사이에서 원거리 인핸서(distal enhancer)가 새로 생겼는지 사라졌는지, 혹은 조절 연결 관계가 재편되었는지(regulatory rewiring) 모델이 알아낼 수 없습니다.

![기울어진 점구름과 기울기가 없는 점구름, 9개는 진하고 15개는 옅은 파란색인 점 100개, 단백질 A가 있을 때와 없을 때의 인간과 마우스 유전자](../assets/figures/ch31_fig05_wiring.png)

**그림 31-5. 단백질은 남고 인핸서는 바뀐다.** (a) 점 하나가 유전자 하나입니다. 선택이 아미노산 변화를 강하게 제거할수록(dN/dS가 낮은 왼쪽) 두 종의 단백질이 더 비슷합니다. (b) 단백질이 비슷한 정도로는 그 유전자를 여러 세포 상태에서 얼마나 유연하게 쓰는지 거의 알 수 없습니다. 패널 a와 b의 점은 본문의 순위 상관계수(ρ)에 맞춘 시뮬레이션입니다. (c) 포유류 종들이 공유하는 인핸서 100개 가운데 9~24개(파란색, 불확실한 부분은 옅은 색)만 소뇌가 발달하는 동안 같은 활성을 유지합니다. (d) 인간에서는 단백질 A(붉은색)가 고리(호)를 이루어 유전자 B(초록색)에 닿는 인핸서(파란색)에 결합하므로 A가 없으면 유전자 B의 RNA(보라색)가 크게 줄어듭니다. 마우스에서는 단백질 A는 같지만 이 인핸서가 작동하지 않고(점선) 단백질 C(회색)가 인간에서는 작동하지 않는 다른 인핸서에서 유전자 B를 켭니다. 그래서 A를 없애도 달라지지 않습니다. 유전자는 예시입니다.

2026년의 엄격한 독립 벤치마크들은 가상세포 모델의 가능성과 현재 한계를 모두 확인해 주었습니다(**그림31-6**, **표31-2**). Perturbation 반응 예측, 종 간 보편성, gene regulatory network(GRN) 추론, RNA-단백질 전이, 시간적 순서 추론(temporal ordering)을 여러 측면에서 체계적으로 평가한 **VCBench**([Weidener et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.18.733146))에서 연구진은 Perturbation Response Recovery(PRR, perturbation 반응 재현 성능)로 복수 유전자를 조합하여 가한 71개 perturbation에 대한 모델 성능을 평가했습니다. 놀랍게도 유전자 A와 유전자 B의 개별 측정 효과를 단순히 더하기만 한 **가산적 기준 모델**(additive baseline; **그림31-6a**)이 PRR 0.890을 달성해 fine-tuning한 Geneformer(0.627), 단순 평균 기준 모델(naive mean baseline, 0.579), fine-tuning한 scGPT(0.545), 보정된 Arc State(0.402), 제로샷 TranscriptFormer(−0.165)를 모두 앞섰습니다(**그림31-6b**). 그러나 같은 벤치마크는 진화적 사전학습이 실질적 이득을 내는 영역도 보여 주었습니다. 서로 다른 데이터 modality 간 RNA-단백질 전이에서는 TranscriptFormer가 Pearson 상관계수 0.232로 세포 유형 평균 기준 모델 0.152 대비 +53% 높은 최고 성적을 거두었습니다(**그림31-6c**).

두 번째 벤치마크 연구는 표준 인간 세포 유형 분류에서도 거대 신경망이 항상 필요한지 검증했습니다([Souza et al. 2026, bioRxiv](https://doi.org/10.64898/2026.02.11.705358)). 분산분석(ANOVA) 기반 특징 선택(feature selection)과 결합한 단순한 **별도로 학습할 매개변수가 없는 기준 모델**(parameter-free baseline; `scTOP` 선형 투영, linear projection)만으로 저자들은 Tabula Sapiens 2.0의 5개 조직에서 평균 macro F1 0.899를 달성해 TranscriptFormer의 0.907–0.910에 육박했고 SARS-CoV-2 감염에서도 0.862를 기록했으며 세포당 연산량은 기존 모델보다 10⁴–10⁶배 적었습니다(세포당 `10¹¹`–`10¹²` FLOPs 대비 `2 × 10⁵`–`6 × 10⁶` 부동소수점 연산; FLOPs는 floating-point operations; **그림31-6d**). 이러한 과학적 회의주의가 생물학 연구에 얼마나 중요한지 주목해 보십시오. 단순한 선형 또는 가산적 기준 모델이 수십억 매개변수 모델과 대등하거나 이를 능가할 때마다 세포 생물학의 어느 측면이 국소적으로 선형인지가 분명해지고 연구 역량이 파운데이션 모델이 진정으로 가치를 더하는 비선형적이고 조건 특이적이며 종을 가로지르는 난제에 집중됩니다.

![유전자 하나와 둘을 perturbation했을 때를 나타낸 색 칸 네 줄, 점수 막대 여섯 개, RNA에서 단백질로 가는 예측의 막대 두 개, 계산량 축 위의 막대 두 개](../assets/figures/ch31_fig06_baseline.png)

**그림 31-6. 단순한 방법으로 충분할 때.** (a) 칸 하나가 유전자 하나이고 색은 유전자 A나 B, 또는 둘 다에 perturbation을 가했을 때 그 RNA가 달라지는 정도입니다. 대부분의 유전자에서는 각각의 효과를 더한 값이 실제 효과에 가깝습니다. 별은 그렇지 않은 유전자입니다. 값은 시뮬레이션입니다. (b) 71개 조합의 Perturbation Response Recovery이며 높을수록 좋습니다. 효과를 더한 값(노란색)이 모든 모델(파란색)을 앞서고 단순 평균(회색)도 일부 모델을 앞섭니다. (c) 예측한 단백질과 측정한 단백질의 상관계수입니다. 여기서는 TranscriptFormer가 평균보다 낫습니다. (d) 세포 하나에 드는 계산량(부동소수점 연산 수)이며 눈금 하나마다 열 배씩 커집니다. 막대 옆의 숫자는 인간 세포 유형을 분류한 macro F1입니다.

**표 31-2. 진화 AI 가상세포가 강점을 보이는 과제와 단순 기준 모델 또는 wet-lab 실험이 여전히 우세한 과제.**

| 유전학 과제 | 현재 최선 접근법 | 실증적 근거(2025–2026) | 생물학적 설명 |
|---|---|---|---|
| **미학습 종 세포 유형 정렬** | 단백질 임베딩 기반 파운데이션 모델(TranscriptFormer, UCE) | Macro F1 0.778(TF-Metazoa) 및 0.701(UCE); 미학습 돌산호(~685 MYA)에서 F1 > 0.65([Pearce et al. 2026, Science](https://doi.org/10.1126/science.aec8514); [Rosen et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10689-z)) | 핵심 세포 유형 정체성은 ESM-2가 포착하는 보존 단백질 코딩 유전자 모듈에 의존 |
| **세포 유형 annotation이 잘 구축된 인간 데이터의 분류** | 파운데이션 모델 또는 매개변수 없는 선형 기준 모델(`scTOP`) | `scTOP`이 10⁴–10⁶배 적은 연산량으로 Tabula Sapiens 2.0 5개 조직에서 macro F1 0.899 대 0.907–0.910 달성([Souza et al. 2026, bioRxiv](https://doi.org/10.64898/2026.02.11.705358)) | 충분한 표본 데이터가 확보된 단일 종 내부에서는 선형 유전자 발현 부분공간(linear gene-expression subspace)만으로도 주요 세포 유형이 깔끔하게 분리됨 |
| **서로 다른 데이터 modality 간 RNA-단백질 전이 및 희귀 세포 발굴** | 진화 파운데이션 모델(TranscriptFormer, UCE) | RNA-단백질 전이에서 평균 기준 모델 대비 +53%(Pearson 0.232 대 0.152; [Weidener et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.18.733146)); 장기 전반 98.3% Norn 세포 재식별 | 여러 장기의 데이터를 이용한 사전학습이 공유 조절 및 단백질 모듈의 공변동(co-variation)을 학습 |
| **학습에서 제외한 약물 또는 사이토카인 조건으로의 전이** | Perturbation 데이터로 학습한 상태 전이 모델(State) | 구별 성능 +66%(Tahoe-100M), +29%(Parse-PBMC), +10%(Replogle-Nadig) 향상; 세포 생존도 r = 0.52 대 0.31([Adduri et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.07.052)) | 수백만 개 perturbation 세포 집합에 대한 명시적 학습으로 집단 수준 상태 전이를 모델링 |
| **복합적인 유전적 상호작용과 임상적 인과관계 입증** | 가산적 기준 모델 + CRISPR 및 오가노이드(organoid)를 이용한 wet-lab 검증 | 71개 쌍에서 가산적 기준 모델 PRR 0.890 대 파운데이션 모델 −0.165–0.627([Weidener et al. 2026, bioRxiv](https://doi.org/10.64898/2026.06.18.733146)); 공유 인핸서 유지율 9–24%([Sarropoulos et al. 2026, Science](https://doi.org/10.1126/science.adw9154)) | 비가산적 상위성(non-additive epistasis)과 *cis*-조절 연결 관계 재편은 국소 염색질 및 인핸서 조건에 좌우됨 |

---

## 가상세포와 실험실 유전학의 선순환

잠시 한 걸음 물러나 *인간 유전학* 31개 장을 통해 걸어온 전체 여정을 되돌아봅시다.

1부에서는 그레고어 멘델이 보라색과 흰색 완두꽃을 세던 출발점에서 시작해 인간 유전체 프로젝트, 완전한 Telomere-to-Telomere genome assembly, 전 세계 pangenome 그래프로의 도약을 따라갔습니다. 2부에서는 세대마다 *de novo* mutation이 어떻게 생겨나고 정화 선택이 인간 유전자 전반에 어떤 측정 가능한 제약의 흔적을 남기며 structural variant와 tandem repeat가 염색체를 어떻게 재구성하는지 보았습니다. 3부에서는 단일 유전자 유전을 넘어 양적유전 복합 형질(polygenic complex trait), 유전력(heritability), 교란(confounding), 전장 유전체 연관 분석(genome-wide association study, GWAS)으로 나아갔습니다. 4부에서는 감수분열 재조합(meiotic recombination), 유전자 전환(gene conversion), 유전적 부동(genetic drift), 집단의 인구학적 역사(demographic history)가 인간 집단에서 allele 빈도를 어떻게 빚어내는지, 그리고 그 자료가 VCF 같은 실용 파일에 어떻게 담기는지 살펴보았습니다. 마지막으로 5부에서는 순방향 및 역방향 유전학, CRISPR 활성화 치료, 3D *cis*-조절, 후성유전체학, 단일세포 QTL, 그리고 이제 진화 AI 가상세포를 통해 variant를 실제 생물학적 기능과 연결했습니다.

한 세기에 걸친 이 흐름 속에서 *변하지 않은* 점이 무엇인지 주목해 보십시오. 멘델의 이항 비율(binomial ratio)이든 eQTL의 선형 회귀(linear regression)든 400억 개(40 billion) 매개변수의 진화 트랜스포머이든 계산 모델은 생물학 실험을 대체하지 않으며 실험의 설계와 검증을 더욱 정교하게 만듭니다. Evo 2나 AlphaGenome 같은 DNA 서열 기반 모델은 수백만 개의 non-coding variant를 몇 초 만에 소수의 후보 인핸서로 좁힐 수 있습니다. UCE나 TranscriptFormer 같은 보편 세포 모델은 질병 유전자가 작용하는 정확한 희귀 세포 집단이나 적합한 동물 모델을 가리킬 수 있습니다. State 같은 perturbation 모델은 병든 세포 집단을 건강한 쪽으로 되돌릴 가능성이 가장 큰 약물이나 CRISPR 표적 중 우선적으로 검증할 대상을 선정할 수 있습니다.

그러나 살아 있는 세포가 답을 내놓기 전까지 모든 계산 예측은 가설로 남습니다. 단백질이 보존되더라도 *cis*-조절 연결 관계는 종과 세포 상태에 따라 분기하므로 인간 유전학의 미래는 **lab-in-the-loop**(계산 모델의 예측을 실제 실험으로 검증하고 실험 결과를 다시 모델에 반영하는 반복적 연구 방식) 기반 연구에 있습니다. 진화 파운데이션 모델과 AI 가상세포로 더 효과적인 perturbation 실험을 설계하고 CRISPR, 프라임 편집(prime editing), 단일세포 멀티오믹스, 환자 유래 오가노이드로 그 예측을 직접 검증하며 새로운 실험 결과를 모델에 다시 반영하여 다음 세대 모델을 개선하는 순환입니다. Genome이 우리에게 부품 목록을 주었다면 이제 기능유전체학(functional genomics)과 AI 가상세포는 살아 있는 시스템이 어떻게 작동하는지, 그리고 고장 났을 때 어떻게 고칠 수 있는지를 가르쳐 주고 있습니다.

아래 애니메이션은 학습에 포함된 조절 조건과 조절 연결 관계가 재편된 조건에 걸친 perturbation 가상세포의 작동을 따라갑니다. 세포 상태 분포 전체의 변화를 모델링하면 학습에 포함된 조건에서 집단 이질성을 포착하고 energy distance를 최소화하지만 보존된 전사인자 단백질에도 원거리 인핸서 조절 연결 관계가 바뀐 새로운 조건에서는 예측이 빗나가며 lab-in-the-loop 피드백 이후 CRISPR 실험에서 관찰된 세포 상태 분포에 수렴합니다.

<iframe src="../assets/animations/perturbation-cell-shift.html" title="가상세포가 세포 상태 분포의 변화를 모델링하고 인핸서 조절 연결 재편에 부딪힌 뒤 lab-in-the-loop 피드백으로 갱신되는 과정" loading="lazy" style="display:block;width:100%;height:571px;margin:1.5em 0 1em;border:0">

![가상세포가 세포 상태 분포의 변화를 모델링하고 인핸서 조절 연결 재편에 부딪힌 뒤 lab-in-the-loop 피드백으로 갱신되는 과정](../assets/animations/perturbation-cell-shift.png)

</iframe>
