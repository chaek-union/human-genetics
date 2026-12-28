# 용어 해설

이 알파벳순 용어 해설은 *인간 유전학* 1–31장에서 **굵게** 표시해 소개한 주요 유전학, 유전체학, 통계학, 계산생물학 용어를 모아 정리한 것입니다. 각 항목 끝에는 해당 용어가 처음 소개되거나 심화되는 장을 표기했습니다.

---

## A

- **Adaptive introgression** (적응적 유전자 이입): 고대 유전적 혼합을 통해 다른 고인류나 근연 계통으로부터 유리한 allele을 획득하는 현상입니다. 티베트 고원 거주민의 데니소바인 유래 *EPAS1* haplotype이 대표적입니다(21장).
- **Additive allele** (가산적 allele): 한 locus의 allele dosage(allele copy 수 0, 1, 2)에 따라 표현형 효과가 선형으로 증가해 copy가 하나 늘 때마다 형질이 일정한 폭으로 변하는 유전적 variant입니다(14장).
- **Additive baseline** (가산적 기준선): 개별 단일 유전자 perturbation에서 측정한 효과를 단순 합산해 조합 유전적 perturbation을 예측하는 기준 예측기로서 복잡한 가상세포 모형을 평가하는 필수 기준점을 제공합니다(31장).
- **Additive genetic variance (VA)** (가산적 유전 분산): 표현형 분산 중 개별 allele의 선형적이고 독립적인 효과에서 비롯되는 부분으로 부모와 자손의 닮음과 자연선택에 대한 진화적 반응을 결정합니다(16장).
- **Admixture** (유전적 혼합): 이전에 분리되어 있던 집단 사이의 교배로 인해 후손의 염색체가 여러 기원 집단에서 물려받은 분절의 모자이크로 이루어지는 현상입니다(21장).
- **AI Virtual Cell (AIVC)** (AI 가상세포): 분자, 세포, 조직 수준의 다중 척도 보편 표현(Universal Representations)과 Decoder 및 Manipulator 가상 기구(Virtual Instruments)를 결합해 세포 상태와 perturbation 반응을 *in silico*로 모의실험하는 개념적, 계산적 아키텍처입니다(31장).
- **Allele frequency** (allele 빈도): 한 집단 내 특정 locus의 전체 유전자 카피 중 특정 allele을 지닌 카피의 비율로 이배체 생물에서는 해당 allele copy 수를 개체 수의 2배로 나누어 계산합니다(20장).
- **Allele frequency filtering** (allele 빈도 필터링): 희귀한 원인 allele을 집중 선별하기 위해 gnomAD 같은 집단 참조 자료에서 질환 유병률 임계치를 초과하는 variant를 제거하는 임상 유전체학 단계입니다(10장).
- **Allelic heterogeneity** (allele 이질성): 같은 유전자 안의 서로 다른 여러 원인 variant가 유사하거나 단계적인 임상 표현형을 일으키는 현상입니다(19장).
- **AlphaGenome / AlphaGenome 2**: 1-Mb 범위와 1-bp 해상도로 11개 modality(데이터 유형, 스플라이싱 접합부 포함)에 걸친 수천 개의 bulk 및 단일세포 기능 유전체 트랙, 640개 조건의 전장 유전체 인핸서-유전자 연결, 510개 세포 상태의 효과 방향 variant 점수를 예측하는 통합 조절 서열-기능 모형입니다(18장, 29장, 31장).
- **Alternative polyadenylation quantitative trait locus (3′aQTL)**: 개체나 세포 유형에 따른 절단 및 폴리아데닐화 부위 선택과 3′ 비번역 영역(3′ UTR) 길이의 변화와 연관되어 mRNA isoform의 구조, 안정성, 세포 내 위치, 번역을 바꾸는 유전적 variant(선택적 폴리아데닐화 QTL)입니다(18장, 30장).
- **Alternative splicing**: 단일 유전자의 엑손들이 서로 다른 조합으로 연결되어 여러 개의 구별되는 mRNA 전사산물과 단백질 isoform을 만들어 내는 과정입니다(1장).
- **Aneuploidy** (이수성): 세포 분열 중 염색체 분리 오류(chromosome missegregation)로 인해 세포의 염색체 수가 비정상적으로 변하는 상태로 배아 치사, 발달 장애, 암과 연관됩니다(2장).
- **ATAC-seq**: 과활성 Tn5 transposase를 사용해 genome 전반의 열린 뉴클레오솜 비결합 염색질을 절단하고 표지하는 소량 시료 기반 시퀀싱 기법(Assay for Transposase-Accessible Chromatin using sequencing)입니다(29장).
- **Autozygosity** (자가접합성): 한 개인의 양쪽 상동 염색체 분절이 최근의 공통 조상에서 유래해 동일하게 일치하는 상태로 희귀한 열성 allele이 동형접합 형태로 드러나게 합니다(12장).

---

## B

- **Bacterial artificial chromosome (BAC)** (세균 인공 염색체): GRCh38 같은 초기 인간 reference genome을 조립하기 위해 세균 벡터에 클로닝한 뒤 클론별로 시퀀싱한 대형(100–200 kb) 인간 DNA 단편입니다(3장).
- **Bag-of-transcripts objective**: TranscriptFormer에서 다음 유전자 식별 정보(범주형)와 전사산물 수(zero-truncated Poisson (ZT-Poisson) 분포)를 함께 예측해 세포 내 순서 없는 mRNA 집합을 모형화하는 생성형 단일세포 학습 공식입니다(31장).
- **BAM file** (BAM 파일): Reference genome의 좌표 위치에 정렬된 시퀀싱 read를 저장하는 SAM(Sequence Alignment/Map)의 바이너리 형식(Binary SAM format) 파일입니다(6장).
- **Base editor** (염기 편집기): 이중 가닥 절단을 일으키지 않고 한 DNA 뉴클레오타이드를 다른 염기(예: C에서 T, A에서 G)로 화학적 변환하는 탈아미노효소를 CRISPR–Cas9 니케이스에 융합한 도구입니다(26장).
- **Behavioral mediation** (행동 매개): 자폐에서의 편식처럼 유전적 또는 임상적 형질이 행동을 변화시키고 그 행동이 다시 하위의 환경적 또는 미생물 측정값을 바꾸는 간접 인과 경로입니다(17장).
- **Bermuda Principles** (버뮤다 원칙): 생성된 서열 데이터를 특허나 유료 장벽 없이 24시간 이내에 공개하도록 규정한 1996년 인간 유전체 프로젝트 지도부의 합의입니다(1장).
- **Biallelic variation** (양쪽 allele 변이): 열성 질환 발현에 필요한 조건으로 상염색체 유전자의 모계와 부계 카피 모두가 동형접합에서 동일하게 또는 compound heterozygote에서 서로 다른 두 mutation으로 손상되는 현상입니다(12장).
- **Biobank** (바이오뱅크): UK Biobank, All of Us, KOVA, FinnGen, ToMMo처럼 수만 명에서 수십만 명에 이르는 참여자의 유전체 데이터를 장기간 추적된 임상 및 건강 기록과 연결한 대규모 저장소입니다(7장).
- **Biological convergence** (생물학적 수렴): 서로 다른 locus에 흩어진 유전적으로 이질적인 variant들이 같은 임상 표현형을 일으키는 소수의 공통 분자 경로, 세포 과정, 발달 시기로 모여드는 현상입니다(19장).
- **Broad-sense heritability (H²)** (광의의 유전력): 집단 내 전체 표현형 분산 중 가산적, 우성, 상위성 등 모든 유전 분산 성분을 합한 비율로 H² = (VA + VD + VI) / VP로 계산합니다(16장).
- **Burden test** (burden 검정): 환자군과 대조군의 전체 mutational burden을 비교하기 위해 각 유전자 안의 희귀한 유해 variant(nonsense, frameshift, splice-site 또는 유해 예측 missense mutation 등)를 모아 검정하는 유전자 단위 연관 검정입니다(25장).

---

## C

- **Canonical splice site**: 각 인트론과 엑손의 경계를 표시하는 고도로 보존된 이염기 서열(DNA 기준 5′ 공여 부위 GT, 3′ 수용 부위 AG)로 이 부위가 손상되면 보통 exon skipping, intron retention, cryptic splicing이 일어납니다(8장).
- **Cell sentence** (세포 문장): 고정된(frozen) ESM-2 단백질 임베딩을 거쳐 단일세포를 발현 가중 유전자들의 정렬된 서열(UCE에서 염색체 위치순으로 정렬된 1,024개 토큰)로 표현한 형식입니다(31장).
- **Centimorgan (cM)** (센티모건): 연관된 두 locus 사이의 1% 재조합 빈도에 해당하는 유전 지도 거리의 표준 단위로 인간 DNA에서는 평균 약 1 Mb에 대응합니다(22장).
- **Centromere** (동원체): 세포 분열 시 방추사가 붙는 동원체판이 결합해 염색체를 분리하는 잘록한 염색체 부위로 인간에서는 주로 171 bp alpha satellite monomer로 이루어진 위성 DNA tandem repeat 서열로 구성되어 있습니다(2장).
- **Chiasma** (교차점): 감수분열 I 동안 쌍을 이룬 비자매 염색분체가 DNA 분절을 교환할 때 현미경으로 관찰되는 십자형 접합 부위입니다(22장).
- **ChIP-seq**: 단백질을 DNA에 가교 결합한 뒤 항체로 특정 전사인자나 히스톤 표지가 결합한 단편을 선택적으로 농축하고 시퀀싱으로 결합 피크를 지도화하는 전장 유전체 기법(Chromatin Immunoprecipitation Sequencing)입니다(29장).
- **Chromatin** (염색질): 진핵생물 유전체 DNA가 뉴클레오솜 히스톤 코어에 감겨 있는 복합체로 접근 가능한 열린 진정염색질이나 응축된 침묵 이질염색질로 역동적으로 포장됩니다(29장).
- **Chromatin looping** (염색질 고리 형성): 코헤신이 밀어내고 CTCF가 고정하는 유전체 DNA의 삼차원 접힘으로 멀리 떨어진 인핸서 같은 조절 요소를 표적 프로모터와 물리적으로 접촉시킵니다(28장).
- **Chromothripsis**: 염색체나 그 일부가 수많은 조각으로 파쇄된 뒤 군집된 절단점과 소실된 분절을 남기며 무질서하게 재조립되는 파국적 mutation 사건입니다(13장).
- **Cis-QTL and trans-QTL**: 유전체 거리에 따라 구분되는 분자 QTL 범주로 *cis*-QTL은 프로모터나 인핸서를 통해 표적 유전자 근처(보통 1 Mb 이내)에서 국소적으로 작용하는 반면 *trans*-QTL은 확산 가능한 인자를 통해 멀리 떨어진 유전자나 다른 염색체에 작용합니다(30장).
- **Cis-regulatory divergence** (*cis*-조절 분화): 단백질 코딩 엑손은 높게 보존되는 반면 비코딩 인핸서와 조절 회로는 종에 따라 빠르게 진화적으로 교체되는 현상입니다(포유류가 공유하는 인핸서 중 동일한 발달 프로그램을 유지하는 비율은 약 9–24%에 불과합니다)(31장).
- **Cis-regulatory therapy** (*cis*-조절 치료): 외부 전이유전자를 삽입하는 대신 환자의 내재 유전자가 지닌 본래 프로모터, 인핸서, 염색질 상태를 표적으로 삼아 발현을 조절하는 치료 전략입니다(27장).
- **ClinVar**: 인간 유전적 variant와 근거 기반 질환 분류(Benign(비병원성)부터 Pathogenic(병원성)까지 5단계 척도)를 큐레이션하는 공개 임상 variant 정보 저장소입니다(7장).
- **Cohesin** (코헤신): 마주 보는 방향으로 배열된 CTCF 단백질에 막힐 때까지 염색질 고리를 양방향으로 밀어내며 삼차원 핵 공간에서 인핸서와 프로모터를 조직하는 고리 모양의 구조 단백질 복합체입니다(28장).
- **Colocalization**: GWAS 질환 신호와 분자 QTL(eQTL이나 3′aQTL 등)이 linkage disequilibrium 때문에 우연히 겹친 것이 아니라 실제로 같은 원인 variant를 공유하는지 평가하는 통계 검정입니다(18장, 30장).
- **Combinatorial logic** (조합 논리): 특정 조합의 전사인자가 동시에 결합할 때만 인핸서가 활성화되어 세포 유형 특이적 유전자 발현을 보장하는 조절 설계 원리입니다(28장).
- **Common variant**: 집단에서 minor allele 빈도 1% 초과(MAF > 1%)로 관찰되는 유전적 variant로 보통 복합 형질에 작은 가산적 효과를 기여합니다(14장).
- **Complete hydatidiform mole (CHM)** (완전 포상기태): 모계 DNA가 없는 난자에 정자가 수정된 뒤 정자의 반수체 genome이 복제되어 형성되는 희귀한 임신 조직으로 이배체이지만 거의 동형접합인 부계 genome을 지닙니다(3장).
- **Composite genetic architecture** (복합 유전적 조성): 희귀한 고영향 variant, 흔한 양적유전 위험, 조절 인자, 환경적 exposure(노출)가 함께 작용하는 복합 형질 및 질환의 다층적 유전적 조성입니다(19장).
- **Compound heterozygote**: 같은 유전자의 서로 다른 부모 유래 allele에 각기 다른 두 병원성 variant를 지녀 동형접합 없이도 양쪽 allele의 loss of function을 일으키는 개인입니다(12장).
- **Consanguinity** (근친혼): 사촌이나 육촌 등 부모 사이의 생물학적 혈연관계로 자손이 공통 조상에서 유래한 희귀한 열성 allele의 동일한 copy 두 개를 물려받을 확률을 높입니다(12장).
- **Copy-number variant (CNV)**: 유전체 분절의 copy number(카피 수)를 바꾸는 structural variant로 deletion, 중복, 다중 allele copy number 변화를 포함합니다(13장).
- **Copy-number variation**: 침샘 아밀레이스 유전자 AMY1처럼 개인과 집단 사이에서 DNA 분절이나 유전자의 copy number(카피 수)가 달라지는 현상입니다(4장).
- **CPM, FPKM, and TPM**: 시퀀싱 깊이와(FPKM 및 TPM의 경우) 유전자 길이에 대해 raw read count를 보정하는 RNA-seq 정규화 지표인 백만 당 카운트(CPM), 백만 및 킬로베이스 당 단편 수(FPKM), 백만 당 전사산물 수(TPM)입니다(29장).
- **CRISPR activation (CRISPRa)** (CRISPR 활성화): DNA를 절단하지 않고 내재 유전자 발현을 높이기 위해 촉매 활성을 없앤 Cas9(dCas9)에 전사 활성 도메인을 융합한 표적 유전자 조절 시스템입니다(27장).
- **CRISPR interference (CRISPRi)** (CRISPR 억제): DNA를 절단하지 않고 RNA 중합효소를 막아 유전자 전사를 가역적으로 줄이기 위해 촉매 활성을 없앤 Cas9(dCas9)에 KRAB 같은 전사 억제 도메인을 융합한 표적 유전자 조절 시스템입니다(27장).
- **Crossing over** (교차): 감수분열 I 동안 쌍을 이룬 상동 염색체의 비자매 염색분체 사이에서 DNA 분절이 물리적으로 상호 교환되어 재조합 생식세포를 만드는 과정입니다(22장).
- **Crossover (CO)** (교차): 상동 염색체 사이에서 양옆의 큰 염색체 분절을 상호 교환하는 감수분열 재조합 사건입니다(23장).
- **Crossover interference** (교차 간섭): 같은 염색체 위에서 기존 교차 가까이에 두 번째 교차가 일어나는 것을 억제하는 현상으로 이중 교차 때문에 긴 유전 지도 거리가 과소평가되는 경향을 부분적으로 상쇄합니다(22장).
- **CTCF**: 비대칭 결합 부위가 코헤신의 loop extrusion에 대한 방향성 장벽으로 작용해 염색질 고리와 도메인 경계를 고정하는 서열 특이적 구조 DNA 결합 단백질(CCCTC-binding factor)입니다(28장).
- **CUT&RUN**: 온전한 핵 안에서 미세구균 핵산분해효소를 표적 항체에 연결해 결합 부위 단편만 선명하게 방출시키는 고해상도 비가교 염색질 프로파일링 기법(Cleavage Under Targets and Release Using Nuclease)입니다(29장).

---

## D

- **De novo variant**: 생식세포 형성 과정이나 초기 배아 발생 중에 새로 생겨나 자손에게는 존재하지만 두 생물학적 부모의 체세포 genome에는 없는 유전적 mutation입니다(9장).
- **Dead Cas9 (dCas9)** (불활성 Cas9): 두 DNA 가닥 중 어느 쪽도 절단하지 않으면서 가이드 RNA가 지시하는 DNA 결합 능력은 유지해 전사 또는 후성유전 조절 인자의 프로그래밍 가능한 지지체로 쓰이는 촉매 불활성 Cas9 변이체입니다(27장).
- **Differential expression**: 생물학적 조건이나 세포 집단 사이에서 정규화된 RNA-seq 카운트를 DESeq2나 edgeR 같은 도구로 통계 비교해 발현이 유의하게 달라진 유전자를 찾는 분석입니다(29장).
- **Dominance LDSC (d-LDSC)**: GWAS 요약 통계량을 이용해 직교화된 우성 효과에서 비롯되는 형질 분산을 가산적 유전 분산과 분리해 정량화하는 linkage disequilibrium score 회귀의 확장 방법입니다(15장).
- **Dominant allele** (우성 allele): 이형접합 상태의 단일 copy만으로도 야생형 copy의 기능을 덮거나 방해해 뚜렷한 표현형 효과를 나타내는 유전적 variant입니다(14장).
- **Dominant-negative effect**: 변형된 단백질이나 RNA 산물이 온전한 allele에서 만들어진 정상 산물의 기능을 능동적으로 방해하는 우성 분자 기전입니다(10장).
- **Dosage restoration therapy** (용량 복원 치료): Haploinsufficiency 질환에서 기능성 단백질 수준을 되살리기 위해 CRISPRa 등을 이용해 온전한 야생형 allele의 발현을 높이는 치료 접근법입니다(27장).
- **Double Holliday junction (dHJ)** (이중 홀리데이 접합): 이중 가닥 절단의 양쪽 끝이 상동 염색체와 결합할 때 형성되는 네 가닥 DNA 재조합 중간체로 주로 교차로 해소되지만 일부는 비교차로도 해소됩니다(23장).
- **Double-strand break (DSB)** (이중 가닥 절단): 상동 재조합 복구를 개시해 교차나 비교차로 이어지도록 감수분열 초기에 DNA 이중 가닥을 의도적으로 절단하는 사건입니다(23장).

---

## E

- **Effective population size** (유효 집단 크기): 실제 집단과 같은 속도의 유전적 부동을 겪는 이상적인 무작위 교배 집단의 크기(Ne)로 인간의 Ne는 대략 10,000–50,000입니다(20장).
- **Embedding** (임베딩): 신경망 모형이 학습한 압축 수치 벡터로 생물학적으로 비슷한 유전자, 단백질, 세포를 연속 좌표 공간에서 서로 가깝게 배치합니다(31장).
- **End-replication problem** (말단 복제 문제): DNA 중합효소가 선형 염색체의 맨 끝부분을 완전히 복제하지 못해 세포가 한 번 분열할 때마다 약 50–200 bp의 텔로미어가 소실되는 현상입니다(3장).
- **Endoreduplication** (핵내배가): 뒤따르는 세포 분열 없이 전체 genome DNA가 복제되는 현상으로 완전 포상기태에서 수정한 정자의 부계 염색체 23개를 거의 동일한 46개 염색체로 배가시킵니다(3장).
- **Energy-distance loss** (에너지 거리 손실): Perturbation 모형이 단일 평균 프로파일뿐 아니라 perturbation을 가한 세포 집합 전체의 집단 수준 이질성을 맞추도록 학습시키는 분포 기반 목적함수(최대 평균 불일치의 한 형태)입니다(31장).
- **Enhancer** (인핸서): 세포 유형 특이적 전사인자와 결합해 삼차원 염색질 공간을 가로지르는 고리를 형성함으로써 최대 수 메가베이스 떨어진 표적 프로모터의 전사를 촉진하는 원거리 *cis*-조절 DNA 요소입니다(28장).
- **Enhancer RNA (eRNA)** (인핸서 RNA): 활성 인핸서에서 합성되는 짧고 주로 양방향성이며 불안정한 비코딩 RNA 전사산물로 그 생성량이 인핸서 활성과 상관됩니다(28장).
- **Epigenomic map** (후성유전체 지도): 활성, poised, 억제 상태의 조절 요소를 분류하기 위해 chromatin accessibility, 히스톤 변형, 전사인자 결합, 발현 데이터를 하나로 통합한 전장 유전체 주석입니다(29장).
- **Epistasis** (상위성): 한 locus의 variant가 나타내는 표현형 효과가 다른 locus에 지닌 allele에 따라 달라지는 비가산적 유전자 간 상호작용입니다(16장).
- **Euchromatic region** (진정염색질 영역): 인간 유전체 프로젝트가 중점적으로 완성한, 유전자가 풍부하고 덜 응축된 염색체 부분(인간 genome의 약 92%)입니다(1장).
- **Evo 2**: 제로샷 variant 효과 점수화와 서열 모형화를 위해 세균, 고세균, 진핵생물, 파지에 걸친 9조(9 trillion) 염기쌍 이상을 1-Mb 단일 염기 문맥으로 학습한 StripedHyena 2 genomic language model(매개변수 7B와 40B)입니다(31장).
- **Exome**: 한 genome의 단백질 코딩 엑손 전체 집합(인간 DNA의 약 30–50 Mb, 즉 1–2%)으로 알려진 멘델 질환 원인 mutation의 약 85%가 여기에 자리합니다(6장).
- **Expression quantitative trait locus (eQTL)**: 개체, 조직, 단일세포 집단 전반에서 특정 유전자의 mRNA 양 변화와 통계적으로 연관된 유전적 variant(유전자 발현량과 연관된 locus)로 문맥 의존적 상호작용 eQTL(ieQTL)을 포함합니다(18장, 30장).

---

## F

- **Familial confounding** (가족 내 공유 요인에 의한 교란): 특정 exposure(노출)와 자녀의 결과 모두에 영향을 미치는 가족 내 공유 유전 요인이나 가정환경 요인 때문에 나타나는 허위의 집단 수준 연관성입니다(17장).
- **Female protective effect** (여성 보호 효과): 여성이 임상 진단 역치를 넘기 위해 일반적으로 더 높은 누적 유전적 burden을 필요로 한다고 제안해 자폐 진단의 약 4:1 남녀 성비를 설명하는 가설입니다(19장).
- **Fine-mapping**: 연관된 GWAS locus 안에서 linkage disequilibrium으로 상관된 주변 variant들과 실제 원인 가능성이 높은 variant를 가려내는 통계적, 기능적 우선순위화 과정입니다(25장).
- **Fixation index (FST)** (고정 지수): 전체 유전 분산 중 집단 간 allele 빈도 차이에서 비롯되는 비율을 0에서 1 사이로 정량화하는 요약 통계량입니다(주요 인간 대륙 집단 간에는 보통 0.05–0.15입니다)(21장).
- **Fork stalling and template switching (FoSTeS)** (복제 분기점 정지 및 주형 전환): 정지된 DNA 복제 분기점이 미세상동성을 통해 다른 주형으로 옮겨 갔다가 되돌아오며 복잡한 구조 재배열을 만들어 내는 DNA 복제 기반 기전입니다(13장).
- **Forward genetics** (순방향 유전학): 관찰 가능한 형질이나 질환에서 출발해 연관 분석, GWAS, 시퀀싱 기반 burden 검정을 거슬러 올라가 원인 유전자를 찾는 발견 전략입니다(25장).
- **Foundation model** (파운데이션 모델): 다양한 하위 유전 예측 과제에 전이할 수 있는 일반 표현을 학습하기 위해 수조 개의 DNA 염기나 수억 개의 단일세포 같은 방대한 생물학 데이터셋으로 사전 학습한 대형 신경망입니다(31장).
- **Founder effect** (창시자 효과): 핀란드 질환 유산(Finnish Disease Heritage)에서 볼 수 있듯 소수의 개체가 새로운 고립 집단을 세울 때 유전적 다양성이 줄고 allele 빈도가 치우치는 현상입니다(21장).
- **Frameshift variant**: 단백질 코딩 엑손 안에서 3의 배수가 아닌 수의 뉴클레오타이드가 insertion 또는 deletion되어 뒤따르는 모든 코돈의 해독틀이 뒤섞이고 대개 조기 종결 코돈이 생기는 variant입니다(8장).
- **Functionally haploid** (기능적 반수체): CHM13(46,XX)이 대표하는 genome 상태로 이배체 수인 46개 염색체를 지니지만 복제된 부계 copy들이 거의 동일해(이형접합도 0.01% 미만) 조립 과정에서 단일 haplotype처럼 거동합니다(3장).

---

## G

- **Gain-of-function (GoF)**: 발작을 일으키는 *SCN2A* 전압 센서 missense variant처럼 변이 allele이 유전자 산물에 비정상적인 과활성이나 새로운 유해 활성을 부여하는 우성 분자 기전입니다(10장, 27장).
- **Gene dosage** (유전자 용량): 한 세포에서 기능하는 유전자 카피 수와 그 결과 만들어지는 RNA 또는 단백질의 양으로 haploinsufficiency를 보이는 유전자와 용량 민감성 유전자가 이에 매우 취약합니다(11장).
- **Gene flow** (유전자 흐름): 이주와 번식을 통해 집단 사이에 유전 물질이 교환되어 집단 간 allele 빈도 차이를 줄이는 현상입니다(21장).
- **Gene regulation** (유전자 조절): 유전자가 언제, 어디서, 얼마나 강하게 전사되고 번역될지를 조율해 동일한 genome을 지닌 세포들이 서로 다른 정체성을 갖게 하는 분자 기전입니다(28장).
- **Gene-by-environment interaction (G × E)** (유전자-환경 상호작용): 유전적 variant의 표현형 효과가 환경적 exposure(노출)에 따라 달라지거나 환경 요인이 개인의 genotype에 따라 다르게 작용하는 현상입니다(17장).
- **Genetic architecture** (유전적 조성): Variant 유형, allele 빈도, 효과 크기, 상호작용, 그리고 조직, 성별, 발달 맥락을 아우르는 형질이나 질환의 전체 유전적 구성입니다(19장).
- **Genetic drift** (유전적 부동): 생식세포의 유한한 표집으로 인해 세대가 지날수록 allele 빈도가 무작위로 변동하는 현상으로 선택 계수가 1/Ne보다 작을 때 variant의 운명을 지배합니다(20장).
- **Genetic heterogeneity** (유전적 이질성): 임상적으로 비슷하거나 동일한 표현형이 개인마다 서로 다른 원인 유전자나 variant 조합에서 비롯되는 현상입니다(19장).
- **Genetic linkage** (유전적 연관): 같은 염색체 위에서 가까이 위치한 유전자들이 감수분열 중 독립적으로 조합되지 않고 함께 유전되는 경향입니다(22장).
- **Genetic variant** (유전적 variant): 집단 빈도나 임상적 의의와 무관하게 중립적 기본 용어로 쓰이며 개인의 genome과 reference genome 사이의 모든 DNA 서열 차이를 가리킵니다(8장).
- **Genome Aggregation Database (gnomAD)**: 유전적 계통별 allele 빈도와 LOEUF 같은 유전자 단위 gene constraint 지표를 제공하는 대규모 집단 참조 목록입니다(버전 4는 joint variant calling을 수행한 비혈연 exome 730,947개를 포함해 약 807,000명을 포괄합니다)(7장).
- **Genome-based restricted maximum likelihood (GREML)** (유전체 기반 제한 최대우도법): 비혈연 개인 쌍 사이의 유전적 유사도와 표현형 유사도를 연결해 전장 유전체 genotype 데이터에서 SNP 기반 유전력을 추정하는 방법입니다(16장).
- **Genome-wide association study (GWAS)** (전장 유전체 연관 분석): 형질이나 질환과 allele 빈도가 상관되는 locus를 찾기 위해 대규모 코호트에서 수십만에서 수백만 개의 유전적 variant를 검정하는 관찰적 탐색 연구입니다(18장).
- **Genome-wide significance threshold** (전장 유전체 유의 임계치): 약 100만 개의 독립적인 common variant 검정 전반에서 위양성을 제어하기 위해 GWAS에서 사용하는 엄격한 다중검정 기준(p < 5 × 10⁻⁸, 즉 −log₁₀(p) ≈ 7.3)입니다(18장).
- **Genomic language model**: 방대한 DNA 서열 모음에서 가려진 염기나 다음에 올 염기를 예측하도록 자기지도 학습해 서열에서 직접 엑손, 스플라이싱 부위, motif, evolutionary constraint를 학습하는 신경망 모형입니다(31장).
- **Genomic VCF (gVCF)**: 확장 가능한 joint genotyping과 희소 저장을 가능하게 하기 위해 variant 위치뿐 아니라 비변이 구간의 read depth와 품질을 요약한 압축 참조 블록까지 함께 저장하는 시료별 VCF 표현입니다(24장).

---

## H

- **H3K27ac**: 히스톤 H3의 27번 라이신 아세틸화로 DNA와 히스톤 사이의 결합을 느슨하게 하며 활성 인핸서와 활성 프로모터를 식별하는 후성유전체 표지입니다(28장).
- **H3K27me3**: 히스톤 H3의 27번 라이신 삼중 메틸화로 발현되지 않아야 하는 세포 유형에서 발달 유전자를 침묵시키기 위해 폴리콤 복합체가 부착하는 억제성 히스톤 표지입니다(29장).
- **H3K4me1**: 히스톤 H3의 4번 라이신 단일 메틸화로 poised 상태와 활성 상태의 원거리 인핸서를 모두 표시하는 후성유전체 signature입니다(28장).
- **H3K4me3**: 히스톤 H3의 4번 라이신 삼중 메틸화로 활성 유전자 프로모터에 날카롭게 집중되는 대표적인 히스톤 변형입니다(29장).
- **Haploinsufficiency**: 두 번째 allele이 불활성화되었을 때 남은 하나의 온전한 유전자 카피만으로는 정상적인 세포 또는 개체 생리를 유지할 만큼 충분한 기능성 단백질을 만들지 못하는 용량 민감성 상태입니다(11장, 27장).
- **Haplosufficiency**: 두 번째 allele에서 loss of function이 일어나도 하나의 기능성 유전자 카피만으로 정상적인 생물학적 기능을 유지할 수 있는 능력입니다(11장).
- **Haplotype** (하플로타입): 한쪽 부모로부터 물려받은 단일 염색체 copy 위에 함께 실려 있는 연관 allele들의 블록으로 그 경계에는 재조합과 집단 ancestry의 역사가 기록되어 있습니다(4장, 23장).
- **Hayflick limit** (헤이플릭 한계): 정상 인간 체세포가 점진적인 텔로미어 단축으로 세포 노화가 촉발되기 전까지 거칠 수 있는 유한한 분열 횟수(보통 40–60회)입니다(3장).
- **Heritability** (유전력): 개인의 유전적 숙명이 아니라 특정 집단과 환경에서 개인 간 표현형 분산 중 유전적 차이에서 비롯되는 비율을 측정하는 통계량입니다(16장).
- **Heterozygosity** (이형접합성): 모계와 부계 상동 염색체의 한 locus에 서로 다른 두 allele이 존재하는 상태로 반복 영역을 조립할 때 서열 모호성을 일으킵니다(3장).
- **HiFi read**: PacBio SMRTbell DNA 분자를 여러 차례 반복해 읽는 원형 컨센서스 시퀀싱으로 생성하는 고정확도 롱리드(약 15–20 kb, 99.9% 이상 또는 Q30 정확도)입니다(5장).
- **Higher-order repeat (HOR)** (고차 반복 단위): 메가베이스 규모의 동원체 배열을 이루는 다중 단량체 tandem repeat 단위(예: 인간 X 동원체의 약 2,057 bp 12량체 alpha-satellite 단위)입니다(2장).
- **Histone modification** (히스톤 변형): 히스톤 꼬리에 붙어 염색질 응축 정도를 바꾸고 조절 복합체를 불러들여 활성, poised, 억제 염색질 상태를 지정하는 아세틸화나 메틸화 같은 공유 결합 화학 표지입니다(29장).
- **Human Genome Project (HGP)** (인간 유전체 프로젝트): 인간 DNA 약 30억(3 billion) 염기쌍의 서열을 분석하고 지도를 작성해 최초의 공용 참조 좌표계와 개방형 유전체 데이터 공개 원칙을 확립한 국제 컨소시엄(1990–2003)입니다(1장).

---

## I

- **Identity by descent (IBD)** (공통 조상 유래 일치): 중간 재조합 없이 최근의 공통 조상으로부터 동일한 copy로 물려받은 DNA 분절로 생물학적 혈연관계가 멀어질수록 체계적으로 줄어듭니다(9장).
- **In-frame indel**: 단백질 코딩 엑손 안에서 3의 배수 길이만큼 뉴클레오타이드가 insertion 또는 deletion되어 하위 해독틀을 깨뜨리지 않고 온전한 아미노산을 추가하거나 제거하는 indel입니다(8장).
- **Indel**: DNA 서열에서 1염기쌍에서 수십 염기쌍에 이르는 작은 insertion 또는 deletion입니다(7장).
- **Independent assortment** (독립의 법칙): 서로 다른 염색체에 있거나 같은 염색체 위에서 멀리 떨어진 유전자들의 allele이 감수분열 I 동안 독립적으로 분리된다는 멘델의 제2법칙입니다(22장).
- **Insertion or deletion (indel)**: 약 1–50 염기쌍 규모의 작은 DNA 추가나 소실(인간 genome당 약 400,000–500,000개)로 단백질 코딩 영역에서의 영향은 길이가 3의 배수인지에 크게 좌우됩니다(8장).

---

## J

- **Joint genotyping**: 확정된 reference allele 동형접합 판정(0/0)을 시퀀싱되지 않은 결측 위치(./.)와 구분하고 전체 allele copy 수가 정확히 유지되도록 코호트 내 모든 시료에서 동시에 variant calling을 수행하는 절차입니다(24장).

---

## K

- **Knockdown** (녹다운): Genome에서 유전자를 영구적으로 제거하지 않고 RNA 간섭, CRISPRi, Cas13 등을 사용해 해당 유전자의 mRNA나 단백질 산출량을 부분적으로 줄이는 기법입니다(26장).
- **Knockout** (녹아웃): 특정 유전자가 표현형에 필수적인지 검증하기 위해 서열을 deletion하거나 해독틀을 깨뜨리거나 조기 종결 코돈을 도입해 표적 유전자를 완전히 불활성화하는 기법입니다(26장).

---

## L

- **Liability threshold model**: Rare variant, *de novo* variant, common variant에서 비롯되는 연속적인 기저 위험이 누적 liability 역치를 넘을 때 이산적인 임상 진단으로 이어진다고 설명하는 정량적 틀입니다(19장).
- **Linkage analysis** (연관 분석): 멘델 질환의 원인 유전자 위치를 좁히기 위해 여러 세대에 걸쳐 질환과 함께 분리되는 염색체 영역을 추적하는 가계 기반 지도 작성 방법입니다(25장).
- **Linkage disequilibrium (LD)**: 한 집단에서 서로 다른 locus의 allele 사이에 나타나는 비무작위 통계적 연관으로 물리적 근접성, 재조합 역사, 집단 인구사의 영향을 함께 받습니다(14장, 22장).
- **Linkage disequilibrium score regression (LDSC)** (LD 점수 회귀): GWAS 요약 통계량과 각 variant가 주변 SNP와 맺는 linkage disequilibrium을 이용해 SNP 기반 유전력을 추정하고 양적유전 신호를 교란과 분리하는 통계 방법입니다(15장).
- **Linkage group** (연관군): 하나의 염색체 위에 물리적으로 자리해 감수분열 중 함께 분리되는 경향이 있는 유전자 전체의 집합(인간은 23개 연관군)입니다(22장).
- **Locus heterogeneity** (locus 이질성): 서로 다른 유전자에 생긴 병원성 variant가 같은 임상 질환을 일으키는 유전적 이질성의 한 형태입니다(19장).
- **LOEUF-MIS**: 짧은 유전자나 gain-of-function, dominant-negative 유전자에 대한 해상도를 높이기 위해 유전자당 predicted loss-of-function(pLoF) variant와 기능에 미치는 부정적 영향이 가장 클 것으로 예측된 상위 1%의 missense variant를 결합한 gnomAD v4 gene constraint 지표입니다(11장).
- **Loss-of-function (LoF)**: 주로 nonsense, frameshift, 필수 스플라이싱 부위, 또는 단백질 안정성을 해치는 missense 변화를 통해 해당 유전자가 코딩하는 단백질의 정상 활성을 줄이거나 없애는 유전적 variant 또는 mutation입니다(8장, 27장).
- **Loss-of-function observed/expected upper bound fraction (LOEUF)**: 유전자별 predicted loss-of-function(pLoF) variant의 관측 대비 기대 비율에 대한 90% 신뢰구간 상한과 같은 gnomAD 연속 gene constraint 지표로 값이 낮을수록(0.35 미만) 강한 정화 선택을 뜻합니다(11장).

---

## M

- **Manhattan plot** (맨해튼 플롯): 가로축에 1–22번 염색체 위치, 세로축에 GWAS 연관 유의성(−log₁₀ p-value)을 표시한 산점도로 linkage disequilibrium 때문에 고층 빌딩 모양의 피크가 나타납니다(18장).
- **Marker-assisted polishing** (마커 보조 조립 서열 보정): Tandem repeat 안에 드물게 존재하는 고유한 k-mer 마커(예: 21 bp 서열)를 이용해 롱리드를 정확한 실제 반복 카피에 배치하는 조립 정밀화 전략입니다(2장).
- **Massively parallel reporter assay (MPRA)**: 수천 개의 합성 후보 조절 DNA 서열이나 variant allele을 고유한 전사 바코드에 연결한 뒤 RNA 대 DNA 바코드 수를 비교해 조절 활성을 정량화하는 고속 대량 실험 기법입니다(26장).
- **Mendelian randomization**: 특정 분자 또는 생리 형질을 바꾸는 것이 질환 위험에 인과적 영향을 미치는지 검정하기 위해 해당 형질과 연관된 유전적 variant를 자연적 도구 변수로 활용하는 인과 추론 방법입니다(30장).
- **Mendelian segregation** (멘델의 분리): 감수분열 중 부모의 두 상동 염색체 copy 중 하나가 각 locus에서 무작위로 전달되는 과정으로 시퀀싱 read에서 직접 관찰할 수 있는 예측 가능한 50% allele 전달 확률을 낳습니다(9장).
- **Microbiome-association index (b²)** (마이크로바이옴 연관 지수): 유전력과 유사한 정량 지표로 숙주 형질의 분산 중 장내 마이크로바이옴 조성의 변이로 설명되는 비율을 추정합니다(17장).
- **Minor allele frequency (MAF)**: 집단 내 두 allele이 존재하는 locus에서 덜 흔한 allele이 차지하는 빈도로 common variant(MAF > 5%)부터 rare variant(1% 미만), 극희귀변이(0.1% 미만)까지 variant를 분류하는 데 널리 쓰입니다(14장, 20장).
- **Missense variant**: 한 아미노산을 다른 아미노산으로 치환하는 단백질 코딩 영역의 단일 염기 변화로 잔기의 화학적 성질과 단백질 도메인 맥락에 따라 benign(비병원성)에서 심각한 병원성까지 다양한 효과를 냅니다(8장).
- **Mobile element insertion (MEI)** (이동성 유전요소 삽입): Alu, SVA, LINE1 같은 반복 요소가 RNA 중간체를 거쳐 새로운 유전체 위치에 복사-붙여넣기 방식으로 역전이(retrotransposition)되면서 양옆에 2–20 bp 표적 부위 중복을 만드는 현상입니다(13장).
- **Multi-sample VCF (msVCF)**: Variant 위치당 한 행, 개인당 한 열을 저장해 코호트 전체의 INFO 빈도 요약과 시료별 유전형 판정을 함께 담는 통합 Variant Call Format 파일입니다(24장).

---

## N

- **Nanopore sequencing** (나노포어 시퀀싱): Native DNA를 막에 삽입된 단백질 구멍으로 통과시키며 이온 전류 변화로 서열과 염기 변형을 실시간 해독해 1 Mb를 넘는 ultra-long read까지 얻는 단일 분자 시퀀싱 기술(Oxford Nanopore)입니다(5장).
- **Narrow-sense heritability (h²)** (협의의 유전력): 집단 내 전체 표현형 분산 중 특히 가산적 유전 분산에서 비롯되는 비율로 h² = VA / VP로 계산합니다(16장).
- **Next-generation sequencing (NGS)** (차세대 시퀀싱): 수백만에서 수십억 개의 DNA 단편을 동시에 읽는 대규모 병렬 DNA 시퀀싱 기술로 genome당 시퀀싱 비용을 100,000배 이상 낮추었습니다(5장).
- **Non-allelic homologous recombination (NAHR)** (비대립 상동 재조합): 분절 중복처럼 서로 다른 위치에 있지만 매우 유사한 반복 서열 사이에 어긋난 교차가 일어나 상호 deletion, 중복, inversion을 생성하는 과정입니다(13장).
- **Non-coding DNA** (비코딩 DNA): 단백질을 코딩하지 않는 유전체 DNA(인간 genome의 약 98.5%)로 조절 요소, 비코딩 RNA, 구조 서열, 반복 배열을 포괄합니다(1장).
- **Non-crossover (NCO)** (비교차): 양옆 염색체 팔을 교환하지 않고 한 상동 염색체의 짧은 DNA 조각을 다른 쪽으로 복사하는 유전자 전환 재조합 사건으로 교차보다 훨씬 자주 일어나며 감수분열 성분과 감수분열 전 성분을 모두 포함합니다(23장).
- **Non-homologous end joining (NHEJ)** (비상동 말단 연결): 상동 주형 없이 끊어진 DNA 말단을 직접 이어 붙이는 이중 가닥 절단 복구 경로로 평활 말단이나 1–10 bp 미세상동 접합부, 작은 indel, translocation을 만들어 냅니다(13장).
- **Nonsense variant**: 아미노산 코돈을 조기 종결 코돈으로 바꾸어 단백질을 짧게 절단하고 흔히 mRNA 분해를 유발하는 코딩 영역의 염기 치환입니다(8장).
- **Nonsense-mediated decay** (넌센스 매개 mRNA 분해): 완전한 번역이 일어나기 전에 조기 종결 코돈을 지닌 전사산물을 감지해 분해하는 세포의 mRNA 감시 경로입니다(8장).
- **Norn cell**: 원래 신장에서 규명된 희귀 에리트로포이에틴 생성 간질 세포로 Universal Cell Embeddings를 사용해 신장, 폐, 심장 조직 전반에서 다시 포착되었습니다(31장).

---

## O

- **Orthogonalized dominance encoding** (직교화된 우성 부호화): 우성 효과가 가산적 allele dosage(allele copy 수 0–1–2)와 통계적으로 독립이 되도록 이형접합체의 편차를 분리하는 genotype 부호화 방식(동일한 allele 빈도에서는 0–1–0, 그 외에는 allele 빈도에 따라 보정)입니다(15장).
- **Overdominance** (초우성): 이형접합체가 어느 쪽 동형접합체보다도 더 극단적인 표현형 값을 보이는 유전 작용 양식입니다(15장).

---

## P

- **Pangenome**: 공통의 기본 서열과 집단 특이적 변이를 함께 표현하기 위해 다양한 개인의 완전한 haplotype을 통합한 다중 유전체 참조 모음(흔히 변이 그래프로 구성)입니다(4장).
- **Parameter-free baseline (scTOP)** (매개변수 없는 기준선): 대형 트랜스포머보다 세포당 10⁴–10⁵배 적은 연산량(FLOPs)만 사용하면서도 종 내 세포 유형 분류에서 대형 파운데이션 모델에 근접한 성능을 보이는 경량 선형 투영 방법입니다(31장).
- **Parent-of-origin effect (POE)** (부모 기원 효과): 대개 유전체 각인 locus에서 나타나며 allele이 분자 형질이나 복합 표현형에 미치는 영향이 어머니에게서 물려받았는지 아버지에게서 물려받았는지에 따라 달라지는 유전 효과입니다(30장).
- **Paternal age effect** (paternal age 효과): 사춘기 이후 지속되는 정원줄기세포 분열로 인해 수태 시 아버지의 나이(paternal age)가 많을수록 생식세포 *de novo* mutation이 크게 증가하는 현상(아이슬란드 트리오에서 연당 +1.51개 mutation)입니다(9장).
- **Perturb-seq**: 각 세포가 자신이 받은 가이드 RNA와 그에 따른 전사체 전반의 유전자 발현 변화를 함께 보고하도록 pooled CRISPR perturbation과 단일세포 RNA 시퀀싱을 결합한 고속 대량 기능 분석 기법입니다(26장).
- **Perturbscape**: Fine-mapping된 GWAS locus, rare-variant burden gene, *trans*-조절 경로를 연결하기 위해 대조 유전자 프로그램과 형질 관련 점수(Trait Relevance Scores)를 통해 단일세포 CRISPR Perturb-seq 스크리닝과 GWAS 유전력 지도 작성을 결합한 분석 틀(Turhan et al. 2026)입니다(19장).
- **Phased assembly**: 모계와 부계 상동 염색체를 하나의 컨센서스 서열로 합치지 않고 두 개의 구별되는 연속 haplotype 서열로 분리해 복원하는 이배체 genome 재구성 방식입니다(4장).
- **Phased genotype**: Phasing되지 않은(unphased) 슬래시 표기(0/1)와 대조적으로 어느 allele들이 같은 모계 또는 부계 염색체 copy 위에 함께 놓여 있는지를 VCF에서 세로막대 구분자(예: 0|1)로 나타낸 genotype입니다(24장).
- **Phenotypic variance (VP)** (표현형 분산): 집단 전체에서 관찰되는 양적 형질의 총 변이로 피셔의 모형에서 가산적(VA), 우성(VD), 상위성(VI), 환경(VEnvironment) 성분으로 분할됩니다(16장).
- **Polygenic model** (양적유전 모형): 연속적인 형질 변이가 수많은 멘델 locus의 작은 가산적 효과가 합쳐져 만들어진다는 사실을 1918년 R. A. Fisher가 보인 양적 유전학의 틀입니다(16장).
- **Polygenic score (PGS)**: 개인이 수천에서 수백만 개의 variant에 걸쳐 지닌 effect allele에 GWAS 효과 크기를 가중해 합산한 개인 수준 정량 지표로 질환 결과에서는 polygenic risk score(PRS)라고도 부릅니다(18장).
- **Polygenic trait** (양적유전 형질): 단일 유전자가 아니라 genome 전반에 분포한 수백에서 수천 개 유전적 variant의 작은 가산적 효과가 누적되어 형성되는 복합 표현형입니다(15장).
- **Polymorphism** (다형성): 집단에서 allele 빈도가 1%를 넘는 흔한 유전적 variant로 보통 benign(비병원성)이거나 정상 형질 및 복합 질환 위험과 연관됩니다(8장).
- **popEVE**: 서로 다른 인간 유전자 사이에서 점수를 직접 비교할 수 있도록 딥러닝 기반 진화적 적합도 모형(EVE와 ESM-1v)과 인간 집단 변이를 가우스 과정으로 결합한 전체 단백질체(proteome-wide) missense 영향도 예측 모형입니다(11장).
- **Population bottleneck** (집단 병목 현상): 집단 크기가 일시적으로 급감하면서 희귀 allele이 우연히 소실되고 다양성 감소와 확장된 linkage disequilibrium이라는 지속적인 signature를 남기는 현상입니다(21장).
- **Population stratification**: 환자군과 대조군의 유전적 계통이 체계적으로 다를 때 발생해 통계적으로 보정하지 않으면 genome 전반의 연관 통계량을 부풀리는 GWAS 교란 요인입니다(18장, 21장).
- **Population structure** (집단 구조): 지리적 격리, 유전적 부동, 창시자 효과, 병목 현상, 유전적 혼합, 국지적 자연선택으로 형성되는 종 내 하위 집단 간 allele 빈도의 체계적이고 연속적인 차이입니다(21장).
- **Postzygotic mosaicism** (수정 후 모자이크 현상): 수정 이후 체세포 분열 과정에서 새로운 mutation이 발생해 개인의 일부 세포에만 존재하는 현상으로 allele balance가 낮게 나타나고 paternal age 효과가 없습니다(9장).
- **Pre-initiation complex (PIC)** (전사 개시 전 복합체): 이중 나선을 풀고 전사를 시작하기 위해 핵심 프로모터 DNA 위에 형성되는 RNA 중합효소 II와 일반 전사인자(TFIIA부터 TFIIH까지)의 다중 단백질 복합체입니다(28장).
- **Prime editor** (프라임 편집기): DNA 이중 가닥 절단 없이 표적 점 치환, 작은 insertion, 작은 deletion을 도입하는 프라임 편집 가이드 RNA(pegRNA) 안내 역전사효소-Cas9 니케이스 융합 도구입니다(26장).
- **Principal component analysis (PCA)**: 수백만 개의 genotype 표지자를 유전적 계통 변이의 가장 큰 축을 포착하는 직교 축(주성분)에 투영하는 선형 차원 축소 방법입니다(21장).
- **Probability of loss-of-function intolerance (pLI)** (loss-of-function 불내성 확률): ExAC에서 도입한 0에서 1 사이의 집단 기반 gene constraint 점수로 유전자가 이형접합 protein-truncating variant를 강하게 견디지 못할 확률(보통 pLI ≥ 0.9)을 정량화합니다(11장).
- **Promoter** (프로모터): 일반 전사인자와 RNA 중합효소 II가 모여 전사를 시작하는, 유전자 전사 시작 지점 바로 주변의 핵심 DNA 영역입니다(28장).
- **Protein language model (ESM-2)** (단백질 언어 모형): 수백만 개의 단백질 아미노산 서열로 사전 학습해 각 단백질 코딩 유전자를 조밀한 진화 벡터로 매핑함으로써 ortholog 지정 없이 종 간 비교를 가능하게 하는 심층 신경망 모형(ESM-2 기준 매개변수 15B)입니다(31장).
- **Protein quantitative trait locus (pQTL)**: 혈장이나 뇌 조직 등에서 특정 단백질 양의 변이와 통계적으로 연관되어 전사 및 전사 후 조절을 함께 포착하는 유전적 variant(단백질 양과 연관된 locus)입니다(30장).
- **Protein-truncating variant (PTV)**: 더 넓은 기능적 범주인 loss-of-function variant와 구분되며 nonsense, frameshift, 필수 스플라이싱 부위 variant 등 단백질 코딩 해독틀을 짧게 자를 것으로 예측되는 서열 variant입니다(10장).
- **Pseudoautosomal region (PAR)** (가성상염색체 영역, 의사상염색체 영역): 인간 X와 Y 염색체가 공유하는 말단 상동 분절(PAR1과 PAR2)로 남성 감수분열 중 쌍을 이루어 재조합하며 X 불활성화를 회피합니다(2장).
- **Purifying selection** (정화 선택): 생존이나 번식을 떨어뜨리는 유해 variant를 집단에서 제거해 건강한 성인 참조 코호트에서 유해 allele의 강한 depletion(기대치 대비 감소)을 남기는 자연선택입니다(11장, 20장).

---

## Q

- **Quality score** (품질 점수): Base call 신뢰도를 로그 Phred 척도로 나타낸 지표(Q 점수)로 Q20은 99% 정확도(오류 1%), Q30은 99.9% 정확도(오류 0.1%), Q40은 99.99% 정확도를 뜻합니다(5장).
- **Quantile-quantile (QQ) plot** (분위수-분위수 플롯): 실제 상위 꼬리 신호와 전반적 교란을 구분하기 위해 관측된 GWAS −log₁₀(p-value)를 null hypothesis 아래에서 기대되는 균등 분포와 비교하는 진단 플롯입니다(18장).
- **Quantitative genetics** (양적 유전학): 개별 원인 유전자를 찾아내지 않고도 친족 간의 표현형 분산과 공분산을 분할해 연속 형질과 복합 형질을 분석하는 유전학 분야입니다(16장).

---

## R

- **Recombination fraction** (재조합 분율): 한 번의 감수분열에서 두 locus가 재조합으로 분리될 확률(r)로 완전히 연관된 locus의 0부터 독립적으로 조합되는 locus의 0.5까지 값을 가집니다(23장).
- **Recombination hotspot** (재조합 hotspot): 교차와 비교차가 genome 전체 평균보다 훨씬 높은 빈도로 일어나는 좁은 유전체 구간(보통 1–2 kb)으로 인간에서는 주로 PRDM9의 서열 motif 결합이 위치를 지정합니다(23장).
- **Reference bias** (참조 편향): 단일 선형 reference genome과 비교할 때 비참조 allele이나 계통 특이적 structural variant를 지닌 시퀀싱 read가 잘 정렬되지 않거나 잘못 분류되는 체계적 경향입니다(4장).
- **Reference genome**: 시퀀싱 read를 정렬하고 유전자 위치를 찾으며 개인 간 variant를 비교하는 공용 좌표계를 제공하는 한 종의 표준 대표 DNA 서열(기준이 되는 참조 유전체)입니다(1장).
- **Rescue experiment** (rescue 실험): 상보성, 직접 서열 교정, allele 발현 상향 조절 등을 통해 결손된 유전자 기능을 회복하면 변이 표현형이 정상으로 되돌아옴을 입증하는 인과 검증 실험입니다(27장).
- **Reverse genetics** (역방향 유전학): 알려진 유전자나 variant에서 출발해 녹아웃, 녹다운, 편집, 활성화 등으로 의도적인 perturbation을 가해 세포나 개체 표현형에 미치는 인과 효과를 규명하는 실험 전략입니다(26장).
- **Ribosomal DNA (rDNA)** (리보솜 DNA): 핵소체에서 리보솜을 생성하는 리보솜 RNA를 코딩하며 인간 acrocentric chromosome(13, 14, 15, 21, 22번)의 단완에 자리한 약 45 kb tandem repeat 유전자 배열입니다(2장).
- **RNA sequencing (RNA-seq)** (RNA 시퀀싱): 역전사한 RNA(cDNA)를 고속 대량으로 시퀀싱해 전장 유전체 수준에서 전사산물 양을 정량화하고 differential gene expression을 검출하며 alternative splicing을 측정하는 기법입니다(29장).

---

## S

- **Sanger sequencing** (생어 시퀀싱): 인간 유전체 프로젝트 참조 서열 생성에 쓰였으며 단일 DNA 단편을 순차적으로 읽어 99.9% 이상의 정확도를 달성하는 1세대 다이데옥시 사슬 종결 시퀀싱 방법입니다(5장).
- **Segmental duplication** (분절 중복): 염색체가 구조 재배열을 일으키기 쉽게 만들며 90–99% 서열 일치도로 여러 유전체 위치에 존재하는 대형 DNA 블록(보통 수 킬로베이스에서 수 메가베이스 길이)입니다(2장).
- **Selection coefficient** (선택 계수): 한 allele이 부여하는 상대적 적합도의 감소나 이점을 나타내는 척도(s)로 자연선택은 s가 1/Ne을 넘을 때만 유해 variant를 효율적으로 제거합니다(20장).
- **Sequence-to-function foundation model** (서열-기능 파운데이션 모델): AlphaGenome, AlphaGenome 2, Evo 2처럼 긴 DNA 서열 문맥(최대 1 Mb)을 입력받아 서열에서 직접 조절 염색질 트랙, 스플라이싱, 발현, variant 효과를 예측하는 대형 딥러닝 모형입니다(29장).
- **Sequencing by synthesis (SBS)** (합성 기반 시퀀싱): 형광 표지된 가역적 종결 뉴클레오타이드를 플로우 셀 위의 수백만 개 클론 클러스터에 사이클별로 결합하고 촬영하는 Illumina 플랫폼의 숏리드 NGS 화학입니다(5장).
- **Sequencing depth** (시퀀싱 depth, read depth): 실제 variant와 시퀀싱 오류를 구분하기 위해 표적 영역의 각 염기 위치를 덮는 평균 중첩 시퀀싱 read 수(인간 전장 유전체 시퀀싱에서는 보통 최소 30×)입니다(5장).
- **Shotgun sequencing** (샷건 시퀀싱): DNA를 무작위로 겹치는 수많은 단편으로 자른 뒤 병렬로 읽고 겹치는 부분을 계산적으로 재조립해 연속 서열을 얻는 시퀀싱 전략입니다(1장).
- **Sibling-control analysis** (형제 대조 분석): 공유된 가정환경과 부모 유전 요인을 보정하기 위해 같은 부모에게서 태어났지만 exposure(노출)가 서로 다른 형제자매를 비교하는 가족 내 연구 설계입니다(17장).
- **Single-cell RNA-seq (scRNA-seq)** (단일세포 RNA 시퀀싱): 각 read가 개별 세포로 연결되도록 세포 특이적 바코드와 고유 분자 식별자(UMI)를 붙여 수행하는 RNA 시퀀싱으로 bulk 조직에서는 가려지는 세포 이질성과 희귀 세포 유형을 드러냅니다(29장).
- **Single-Molecule Real-Time (SMRT) sequencing** (단일 분자 실시간 시퀀싱): Zero-mode waveguide(ZMW) 안에 고정된 단일 DNA 중합효소가 뉴클레오타이드를 결합할 때 발생하는 빛 신호를 실시간으로 기록하는 PacBio 롱리드 시퀀싱 기술입니다(5장).
- **Single-nucleotide polymorphism (SNP)** (단일 염기 다형성): 유전적 표지와 연관 분석에 쓰이는 집단 내 개인 간 단일 염기 DNA 서열 차이(보통 흔한 다형성)입니다(1장).
- **Single-nucleotide variant (SNV)**: 집단 내 빈도와 무관하게 reference genome 대비 확인되는 모든 단일 염기쌍 치환입니다(7장, 8장).
- **Singleton**: 시퀀싱된 코호트에서 단 하나의 염색체 copy에서만 관찰되는(allele copy 수 AC = 1) private variant로 대개 최근에 발생했으며 강하게 유해한 loss-of-function variant에 풍부합니다(20장).
- **Small nuclear RNA (snRNA)** (소핵 RNA): 스플라이소솜을 조립하며 우성 신경발달 질환 variant를 지닐 수 있는 비코딩 RNA 분자군으로 *RNU4-2*, *RNU5B-1*, *RNU5A-1*이 코딩하는 U4와 U5 등이 대표적입니다(10장).
- **Sparse autoencoder** (희소 오토인코더): 조밀한 신경망 활성값을 엑손 경계, 전사인자 결합 motif, 해독틀 이동처럼 사람이 해석할 수 있는 희소 특징으로 분해하는 해석 가능성 기법입니다(31장).
- **State (State Embedding and State Transition)**: Tahoe-100M, Parse-PBMC, Replogle-Nadig perturbation 데이터셋으로 학습한 에너지 거리 집합 트랜스포머에 ESM-2 기반 600M 매개변수 아틀라스 인코더(167M개 세포)를 결합한 perturbation 가상세포 아키텍처입니다(31장).
- **String graph**: 노드가 DNA 서열을, 간선이 서열 중첩을 나타내어 롱리드가 반복 배열을 통과하는 모호하지 않은 경로를 추적할 수 있게 하는 그래프 기반 genome assembly 표현입니다(2장).
- **Structural variant (SV)**: Deletion, 중복, insertion, inversion, translocation, 복합 사건을 포함하는 50염기쌍 이상의 유전체 재배열로 genome당 영향을 미치는 총 염기 수가 모든 SNV를 합친 것보다 많습니다(4장, 13장).
- **Synonymous variant**: 코돈은 바꾸지만 지정하는 아미노산은 바꾸지 않는 단백질 코딩 영역의 단일 염기 변화로 스플라이싱이나 번역 효율을 교란하지 않는 한 대개 benign(비병원성)입니다(8장).
- **Synthesis-dependent strand annealing (SDSA)** (합성 의존적 가닥 어닐링): 침입한 단일 가닥이 상동 염색체에서 짧은 분절을 복사한 뒤 원래 짝 가닥과 다시 결합해 언제나 비교차로 끝나는 감수분열 이중 가닥 절단 복구 경로입니다(23장).

---

## T

- **T2T-CHM13**: Telomere-to-Telomere 컨소시엄이 CHM13 세포주에서 구축한 인간 상염색체 22개와 X 염색체의 최초 완전 무공백 genome assembly(3.055 Gb, 2022)로 T2T-CHM13v2.0에서 T2T-Y와 통합되었습니다(2장).
- **Tandem repeat**: 짧은 DNA motif가 머리-꼬리 방향으로 연속 반복되는 locus로 중합효소 미끄러짐 때문에 mutation rate가 높으며 롱리드 pangenome을 통해 motif 수준의 높은 이형접합성이 규명됩니다(13장).
- **Target capture** (표적 포획): 전장 엑솜 시퀀싱에서 바이오틴이 붙은 올리고뉴클레오타이드 미끼를 엑손 DNA 단편에 결합시켜 스트렙타비딘 자성 비드로 회수하고 비코딩 DNA는 씻어 내는 혼성화 기반 표적 농축 단계입니다(6장).
- **Telomerase** (텔로머레이스): TERT 역전사효소 촉매 소단위와 TERC RNA 주형으로 이루어져 염색체 말단에 TTAGGG 반복 서열을 덧붙임으로써 CHM13hTERT 같은 세포주의 불멸화를 가능하게 하는 리보핵단백질 효소 복합체입니다(3장).
- **Telomere** (텔로미어): 분해와 염색체 융합을 막기 위해 선형 염색체의 물리적 말단에 자리하는 보호용 반복 DNA 덮개(인간에서는 TTAGGG tandem repeat)입니다(2장).
- **Topologically associating domain (TAD)**: 인핸서가 국소 프로모터와 우선적으로 접촉하는 절연된 삼차원 유전체 구역으로 보통 너비가 100 kb에서 수 메가베이스에 이르며 마주 보는 CTCF 부위로 경계 지어집니다(28장).
- **TranscriptFormer**: ESM-2 단백질 임베딩과 bag-of-transcripts 목적함수를 사용해 약 15억 3,000만 년(1.53 billion years)의 진화에 걸친 12개 종의 1억 1,200만 개(112 million) 세포로 사전 학습한 12층 생성형 트랜스포머(활성 매개변수 302M)입니다(31장).
- **Trio sequencing** (트리오 시퀀싱): 실제 *de novo* mutation을 유전된 variant, 시퀀싱 오류, 부모 모자이크 현상과 구분하기 위해 이환된 proband와 두 생물학적 부모를 동시에 시퀀싱하는 방법입니다(9장).

---

## U

- **Uniform Manifold Approximation and Projection (UMAP)**: 개인 간 국소 이웃 관계를 보존하면서 고차원 genotype 데이터를 2차원이나 3차원으로 임베딩하는 비선형 차원 축소 기법입니다(21장).
- **Universal Cell Embeddings (UCE)**: 염색체 순으로 정렬된 ESM-2 임베딩 세포 문장을 공유 1,280차원 종 간 세포 공간으로 부호화하며 8개 종의 3,600만 개(36 million) 이상 세포로 학습한 33층(매개변수 650M 초과) 자기지도 트랜스포머입니다(31장).
- **Universal Representations and Virtual Instruments** (보편 표현과 가상 기구): 공유 다중 척도 생물학 임베딩인 보편 표현(Universal Representations)에 Decoder 모듈(분석 판독)과 Manipulator 모듈(perturbation 전이)로 이루어진 가상 기구(Virtual Instruments)를 결합한 AI 가상세포의 핵심 2층 설계입니다(31장).

---

## V

- **Variance partitioning** (분산 분할): 직접 원인과 교란 요인을 분리하기 위해 관찰된 형질 변이를 유전, 행동, 공유 가족, 미생물, 비공유 환경 성분으로 통계적으로 분해하는 방법입니다(17장).
- **Variant annotation** (variant 주석): 원시 variant 판정 결과에 유전체 위치, 단백질 또는 스플라이싱에 미치는 기능적 영향, 집단 allele 빈도, 알려진 질환 연관성 같은 생물학적 및 임상적 맥락을 덧붙이는 과정입니다(7장).
- **Variant call format (VCF)**: 유전체 좌표, reference allele과 alternate allele, 품질 지표, read depth, 시료별 genotype 등 reference genome 대비 검출된 유전적 variant를 나열하는 표준 텍스트 파일 형식입니다(6장, 24장).
- **Variant calling**: 정렬된 시퀀싱 read를 reference genome과 비교해 시료가 alternate allele을 지닌 위치를 찾아내고 개인의 genotype을 추론하는 계산 과정입니다(24장).
- **Variant of uncertain significance (VUS)** (임상적 의의가 불확실한 variant): 병원성 또는 benign(비병원성)으로 분류할 충분한 집단, 기능, 임상 근거가 부족한 유전적 variant로 새로운 임상 및 집단 데이터가 쌓이면서 재분류되는 경우가 많습니다(7장, 8장).
- **VCBench**: 조합 perturbation 복구(PRR), 종 간 보편성, gene regulatory network(GRN) 추론, RNA-단백질 전이, 시간 순서 정렬에 걸쳐 가상세포 모형을 평가하는 다차원 벤치마크입니다(31장).
- **Virtual Cell Challenge**: H1 인간 배아줄기세포의 300개 CRISPRi perturbation에 걸친 약 300,000개 scRNA-seq 프로파일에서 단일세포 perturbation 예측을 평가하는 CASP 방식의 개방형 커뮤니티 블라인드 벤치마크입니다(31장).
- **Virtual embryo** (가상 배아): Spatial transcriptomics, 시간 분해 멀티오믹스, 생체 영상, 세포 계보 추적을 통합해 단일세포 가상 모형을 3D 기관 형성으로 확장하는 다중 척도 시공간 모의실험입니다(31장).
- **VP64**: 과도한 과발현 없이 발현을 높이기 위해 *SCN2A* haploinsufficiency 연구에서 사용되었으며 CRISPRa 시스템에서 dCas9에 융합되는 소형 완만 전사 활성 도메인입니다(27장).
- **VPR**: CRISPRa 시스템에서 높은 수준의 유전자 활성화를 유도하기 위해 VP64, p65, Rta 융합체를 결합한 강력한 다중 성분 전사 활성 도메인입니다(27장).

---

## W

- **Whole-exome sequencing (WES)** (전장 엑솜 시퀀싱): 바이오틴 표지 상보적 탐침과 자성 비드를 이용해 단백질 코딩 엑손을 표적 농축하고 높은 깊이(보통 100–150×)로 시퀀싱하는 표적 NGS 전략입니다(6장).
- **Whole-genome sequencing (WGS)** (전장 유전체 시퀀싱): 표적 농축 없이 전체 genome(인간 기준 약 3.2 Gb, 보통 30–40× 깊이)을 편향 없이 시퀀싱해 코딩, 비코딩, 조절, deep intronic variant와 structural variant를 모두 검출하는 기법입니다(6장).

---

## Z

- **Zero-shot transfer** (제로샷 전이): 표적 도메인의 레이블(label)이 붙은 예시로 모형 가중치를 갱신하지 않고 사전 학습된 파운데이션 모델을 새로운 조직, 분석법, 처음 보는 종에 직접 적용하는 방식입니다(31장).
- **Zero-shot variant effect scoring** (제로샷 variant 효과 점수화): 레이블(label)이 붙은 임상 variant로 fine-tuning(미세조정)하지 않고 사전 학습 모형이 학습한 진화 서열 우도만으로 DNA mutation의 기능적 또는 병원성 영향을 예측하는 기법입니다(31장).
