# 29장. 유전자 조절: 방법과 응용

앞 장에서 우리는 동일한 genome을 지닌 세포가 프로모터(promoter), 인핸서(enhancer), 3D 염색질(chromatin) 구조를 활용한 유전자 조절(gene regulation)로 서로 다른 정체성을 만들어 내는 과정을 살펴보았습니다. 이제 과학자들이 살아 있는 세포에서 이러한 조절 기전을 실제로 어떻게 측정하고 연구하는지 알아봅니다.

이 장에서는 유전자 조절에 대한 이해를 근본적으로 바꾼 실험 도구를 다룹니다. 어떤 유전자가 발현되는지, 조절 요소(regulatory element)가 어디에 위치하는지, 염색질의 어느 영역이 열려 있는지를 측정하는 방법들입니다. 이러한 기술은 유전체학(genomics)을 정적인 DNA 서열 읽기에 머무르지 않고 세포 유형, 발달 단계, 질병 상태에 따라 역동적으로 변하는 유전자 조절을 이해하는 학문으로 탈바꿈시켰습니다.

---

## 유전자 발현 측정: RNA-seq

유전자 조절이 세포의 정체성을 결정한다면 유전자 발현(gene expression) 측정은 실제로 무엇이 만들어지고 있는지 보여 줍니다. 이를 위한 핵심 방법이 **RNA 시퀀싱**(RNA sequencing, RNA-seq)입니다.

작동 과정은 RNA 추출과 RNA 완전성 지수(RNA integrity number, RIN)를 이용한 품질 확인에서 시작하여 cDNA 라이브러리 제작(cDNA library preparation, 200–500 bp 조각), 숏리드 시퀀싱(50–150 bp), 그리고 FastQC 품질 관리(quality control, QC), STAR 또는 HISAT2 정렬(alignment), featureCounts 또는 HTSeq를 이용한 유전자별 read 집계(gene counting), 정규화(normalization), DESeq2 또는 edgeR differential expression 분석, GO/KEGG를 이용한 gene set 및 pathway enrichment 분석 같은 생물정보학 처리로 이어집니다(**그림29-1**).

![RNA 추출에서 read 정렬까지 bulk RNA-seq의 실험 및 계산 작업 흐름](../assets/figures/RNAseq-workflow-bulk.png)

**그림 29-1. 유전자 발현 측정을 위한 bulk RNA-seq 작업 흐름.** 조직, 배양 세포, 분류된 세포 집단 같은 세포 무리에서 RNA를 추출한 뒤(왼쪽) 역전사(reverse transcription)로 상보적 DNA(complementary DNA, cDNA)로 변환하고 짧은 조각으로 절단합니다. 조각들이 플로셀(flow cell)에 결합할 수 있도록 시퀀싱 어댑터(sequencing adapter)를 붙이면 보통 50–150 염기쌍 길이의 짧은 서열 read가 수백만 개 생성되며 이를 reference genome에 정렬해 read가 유래한 유전자를 확인합니다. 각 유전자에 정렬된 read 수는 그 유전자의 발현 수준을 반영하며 시료 안 모든 세포의 평균 발현 프로필(expression profile)을 제공합니다. 이 방법은 간과 뇌 같은 조직 비교나 정상과 질병 같은 조건 비교에 강력하지만 시료 내부의 세포 이질성(cellular heterogeneity)은 가립니다. Source: Microbe Notes, [Whole Transcriptome Sequencing](https://microbenotes.com/whole-transcriptome-sequencing-wts-total-rna-seq/). License: Used with attribution.

그 결과로 유전자별 read 수를 기록한 행렬인 **count matrix**(카운트 행렬)가 얻어집니다. 각 유전자마다 해당 유전자에 정렬된 시퀀싱 read 수를 나타내는 숫자가 기록됩니다. Read가 많을수록 mRNA가 많고 발현 수준이 높습니다.

그러나 정규화 전 read 수인 raw count는 유전자 간이나 시료 간에 곧바로 비교할 수 없습니다. 그 이유는 다음과 같습니다.
- 긴 유전자는 전사산물 하나당 시퀀싱할 수 있는 서열이 더 길기 때문에 같은 수의 RNA 분자가 존재하더라도 더 많은 read를 생성합니다.
- 어떤 시료는 다른 시료보다 더 깊게 시퀀싱되었을 수 있습니다.

유전자와 시료 간에 발현 추정치를 비교할 수 있도록 분석가는 표준화된 정규화 방법을 적용합니다(**표29-1**).

**표 29-1. 주요 RNA-seq 정규화 방법과 각 방법이 보정하는 기술적 편향.**

| 정규화 방법 | 수식 | 보정 대상 | 사용 시점 |
|---------------------|---------|------------------|-------------|
| **CPM**(Counts Per Million) | (count / 전체 read 수) × 10⁶ | 시퀀싱 깊이(sequencing depth) | 같은 실험 내 시료 비교 |
| **RPKM/FPKM**(Reads/Fragments Per Kilobase per Million) | (count × 10⁹) / (유전자 길이 × 전체 read 수) | 깊이 + 유전자 길이 | 한 시료 내 유전자 간 비교 |
| **TPM**(Transcripts Per Million) | (count / 유전자 길이) / (전체 count/길이의 합) × 10⁶ | 깊이 + 길이(더 나은 척도) | 시료 간 비교, FPKM보다 선호 |
| **DESeq2 정규화** | 비율의 중앙값(median-of-ratios) 방법 | 깊이 + RNA 조성(RNA composition) | Differential expression 분석 |

- **CPM(Counts Per Million)**: 전체 시퀀싱 깊이에 맞추어 count를 조정합니다. 시료 A의 read가 1,000만 개(10M)이고 시료 B가 2,000만 개(20M)라면 CPM은 그 차이를 보정합니다.
  
- **FPKM/RPKM(Fragments/Reads Per Kilobase per Million)**: 시퀀싱 깊이와 유전자 길이를 모두 정규화합니다. 발현 수준이 같더라도 10 kb 유전자는 1 kb 유전자보다 자연히 더 많은 read를 생성하므로 FPKM이 이를 보정합니다.

- **TPM(Transcripts Per Million)**: FPKM과 비슷하지만 한 시료 안 모든 TPM 값의 합이 100만(1 million)이 되도록 척도를 다시 맞춥니다. 덕분에 시료 간 비교가 훨씬 직관적입니다.

아래 애니메이션은 세 유전자가 mRNA에서 TPM으로 변환되는 과정을 따라갑니다. 유전자 A와 B는 mRNA 개수가 같지만 A의 길이가 네 배 길어 네 배 많은 read를 만들어 냅니다. 유전자 길이로 나누면 그 차이가 사라집니다. 같은 시료를 두 배 깊게 시퀀싱하면 모든 read count가 두 배로 늘어나지만 TPM이 나타내는 각 유전자 전사산물의 상대적 비중은 그대로 유지됩니다.

<iframe src="../assets/animations/reads-to-tpm.html" title="Read count가 TPM으로 변환되는 과정" loading="lazy" style="display:block;width:100%;height:593px;margin:1.5em 0 1em;border:0">

![Read count가 TPM으로 변환되는 과정](../assets/animations/reads-to-tpm.png)

</iframe>

발현 비교 단계에서는 **DESeq2**나 **edgeR** 같은 도구가 정규화와 통계 모형을 적용해 **differential expression** 검정을 수행하여 두 조건(예: 질병 대 정상, 또는 세포 유형 A 대 세포 유형 B) 사이에서 유의하게 발현이 증가하거나 감소한 **differentially expressed gene**(DEG, 조건 간 발현 차이를 보이는 유전자)을 찾아냅니다.

RNA-seq은 서로 다른 엑손(exon) 조합을 이어 붙여 단일 유전자에서 여러 mRNA isoform을 만들어 내는 과정인 **alternative splicing**도 측정할 수 있습니다. 어떤 유전자는 수십 가지 isoform을 생성하며 각각 조금씩 다른 단백질을 코딩할 수 있습니다. Exon junction(엑손 간 연결 부위)을 가로지르는 read를 세면 어떤 isoform이 존재하는지 정량화할 수 있습니다.

---

## Bulk RNA-seq와 단일세포 RNA-seq의 비교

전통적인 RNA-seq(bulk RNA-seq)은 수천에서 수백만 개 세포의 RNA를 한꺼번에 시퀀싱하여 세포 집단의 평균 발현 프로필을 얻습니다. 이는 조직을 비교하는 데 매우 유용합니다. 간에서는 *ALB*(알부민)나 *CYP3A4* 같은 대사 유전자의 발현이 높고 골격근에서는 *ACTA1*(액틴) 같은 구조 유전자의 발현이 높게 나타납니다.

그러나 bulk RNA-seq은 세포 이질성을 가립니다. 뇌 조직 조각을 시퀀싱하면 뉴런, astrocyte, microglia, oligodendrocyte, 내피세포(endothelial cell)가 모두 섞입니다. 그 결과 얻어지는 프로필은 하나의 집단 평균입니다. 예를 들어 유전자 A가 50 TPM, 유전자 B가 100 TPM으로 나타나더라도 이를 뉴런이 발현하는지 교세포(glia)가 발현하는지 혹은 둘 다 발현하는지 알 수 없습니다.

**단일세포 RNA-seq**(single-cell RNA-seq, scRNA-seq)은 개별 세포에 바코드를 붙여 프로파일링함으로써 이 문제를 해결합니다(**그림29-2**). 널리 쓰이는 미세액적(droplet) 작업 흐름(10x Genomics)은 다음 단계로 진행됩니다.

1. **세포 현탁액 제작**(cell suspension): 조직을 개별 세포로 해리합니다.
2. **미세액적 생성**: 기름 속 물방울 형태의 미세액적에 세포를 가둡니다(채널당 약 100,000개 미세액적 생성. 이 중 수천 개에는 세포 하나와 고유 바코드가 달린 겔 비드(gel bead) 하나, 용해 및 역전사 시약이 함께 들어가며 대부분은 비어 있습니다).
3. **미세액적 내부 반응**: 각 세포를 용해(cell lysis)해 올리고-dT(oligo-dT) 프라이머로 mRNA를 포획하고 역전사 과정에서 각 cDNA 분자에 고유한 16 bp 세포 바코드와 고유 분자 식별자(unique molecular identifier, UMI)를 붙입니다.
4. **혼합 및 시퀀싱**: 미세액적을 깨뜨려 cDNA를 합치고 증폭한 뒤 Illumina 플랫폼에서 시퀀싱합니다. 세포 바코드가 모든 read를 원래 세포로 추적해 줍니다.
5. **계산 분석**: 세포 바코드로 디멀티플렉싱(demultiplexing)하고 UMI count를 집계하며 빈 미세액적과 doublet(두 세포가 하나의 세포로 기록된 경우)을 거른 뒤 정규화, 차원 축소(dimensionality reduction; PCA, UMAP), 세포 군집화(clustering) 및 세포 유형 분류, 군집 간 differential expression 검정을 수행합니다.

![개별 세포 전사체에 바코드를 붙이는 미세액적 기반 단일세포 RNA-seq 작업 흐름](../assets/figures/RNAseq-workflow-singlecell.png)

**그림 29-2. 개별 세포의 정체성을 포착하는 단일세포 RNA-seq.** Bulk RNA-seq과 달리 단일세포 접근법은 시퀀싱 전에 개별 세포를 분리합니다. 여기 제시된 미세액적 기반 방법(예: 10x Genomics)에서는 각 세포를 고유 바코드 서열이 달린 겔 비드와 함께 기름에 둘러싸인 아주 작은 물방울 안에 가둡니다. 미세액적 안에서 세포가 용해되면 역전사 과정에서 mRNA 분자가 포획되어 그 세포 고유의 바코드로 표지되므로 합쳐서 시퀀싱한 read도 원래 세포로 되돌려 추적할 수 있습니다. 결과는 각 행이 한 세포의 검출된 전사체(transcriptome)를 나타내는 세포-유전자 행렬이며 이를 통해 bulk 시퀀싱에서는 평균화되어 드러나지 않는 희귀 세포 유형, 전환 상태(transitional state), 세포 간 발현 변동성(cell-to-cell variability)을 확인할 수 있습니다. 예를 들어 뇌 조직에 존재하는 수십 가지 뉴런 아형, 교세포 집단, 혈관 세포를 구분할 수 있습니다. Source: Microbe Notes, [Single Cell Sequencing](https://microbenotes.com/single-cell-sequencing/). License: Used with attribution.

그 결과물은 각 행이 세포 하나, 각 열이 유전자 하나, 각 칸의 값이 그 세포의 발현 수준을 나타내는 **세포-유전자 행렬**(cell-by-gene matrix)입니다.

아래 애니메이션은 같은 뇌세포 여덟 개를 두 가지 방식으로 측정합니다. Bulk RNA-seq에서는 모든 세포의 mRNA가 섞여 유전자마다 합계 하나만 남습니다. 단일세포 RNA-seq에서는 섞이기 전에 각 세포 분자에 바코드가 붙으므로 모든 read가 원래 세포의 행으로 돌아갑니다. 각 열을 더하면 다시 bulk 프로필이 됩니다. *SLC17A7*과 *CX3CR1*은 bulk 합계가 같지만 하나는 excitatory neuron 세 개에서 나왔고 다른 하나는 microglia 한 개에서 나왔습니다.

<iframe src="../assets/animations/bulk-and-single-cell.html" title="세포 바코드가 보존하고 bulk RNA-seq이 잃는 정보" loading="lazy" style="display:block;width:100%;height:579px;margin:1.5em 0 1em;border:0">

![세포 바코드가 보존하고 bulk RNA-seq이 잃는 정보](../assets/animations/bulk-and-single-cell.png)

</iframe>

비슷한 발현 프로필을 가진 세포끼리 군집화하면 뚜렷한 세포 유형을 구분할 수 있습니다. 예를 들어 혈액 scRNA-seq은 T 세포(*CD3*, *CD4*, *CD8* 고발현), B 세포(*CD19*, *MS4A1* 고발현), 단핵구(monocyte; *CD14*, *LYZ* 고발현), NK 세포(*NCAM1*, *NKG7* 고발현)를 구분해 냅니다.

뇌에서는 scRNA-seq이 excitatory neuron(*SLC17A7* 고발현), inhibitory neuron(*GAD1* 고발현), astrocyte(*GFAP* 고발현), oligodendrocyte(*MBP* 고발현), microglia(*CX3CR1* 고발현)를 구별합니다. 이 세포들은 모두 같은 genome을 지니고 있지만 완전히 다른 유전자 집합을 발현합니다.

단일세포 데이터는 흔히 **UMAP**이나 **t-SNE**처럼 수천 개의 유전자 차원을 유사성을 보존하면서 2D 공간에 투영하는 차원 축소 방법으로 시각화합니다. 전사 양상이 비슷한 세포끼리 모여 군집을 이루며 조직 내 세포 상태의 다양성이 한눈에 드러납니다(**그림29-3**).

![색이 다른 다섯 무리로 모인 세포 산점도, 무리 하나씩만 붉게 칠한 같은 산점도 다섯 개](../assets/figures/ch29_fig03_clusters.png)

**그림 29-3. RNA로 찾아내는 세포 유형.** (a) 점 하나가 세포 하나입니다. RNA가 비슷한 세포끼리 가까이 놓이며 다섯 무리가 나타납니다. UMAP의 축에는 단위가 없습니다. (b) 같은 지도를 표지 유전자 하나씩의 RNA 양으로 칠했습니다. 각 표지 유전자는 한 무리에서만 높으므로(붉은색) 그 무리가 어떤 세포인지 알 수 있습니다. 자료는 시뮬레이션입니다.

핵심 결론은 분명합니다. **세포의 정체성은 DNA 서열이 아니라 유전자 발현으로 정의됩니다**. 뉴런을 뉴런답게 만드는 것은 고유한 genome이 아니라 특정 시점에 활성화된 유전자들의 조합입니다.

---

## 유전자 조절 측정: 염색질 프로파일링

RNA-seq은 *무엇이* 발현되는지 알려 줍니다. 그러나 발현이 *어떻게* 조절되는지 이해하려면 전사인자(transcription factor, TF)가 어디에 결합하고 염색질의 어느 영역이 열려 있으며 어떤 유전자 주변의 염색질에 억제성 또는 활성 관련 히스톤 표지(histone mark)가 존재하는지 조절 지형 전체를 측정해야 합니다.

### 염색질 상태와 히스톤 변형

진핵세포의 DNA는 히스톤 단백질을 감아 뉴클레오솜(nucleosome)을 이루며 이러한 DNA-단백질 복합체를 **염색질**이라고 합니다. 각 뉴클레오솜은 히스톤 H2A, H2B, H3, H4로 이루어진 히스톤 코어(histone core) 주위를 약 147 bp의 DNA가 감고 있는 구조입니다. 이 DNA 패키징 구조는 genome을 정돈하지만 동시에 전사인자와 RNA 중합효소(RNA polymerase)의 접근을 제한하기도 합니다.

세포는 아세틸화(acetylation), 메틸화(methylation), 인산화(phosphorylation) 같은 화학적 표지인 **히스톤 변형**(histone modification)을 붙여 유전자 발현을 조절합니다. 이러한 변형은 서로 다른 단백질을 불러들여 염색질을 열어 접근 가능하게 만들거나 촘촘히 응축해 유전자를 침묵시킵니다(**표29-2**, **그림29-4**).

**표 29-2. 주요 히스톤 변형과 genome상의 위치, 연관된 염색질 상태.**

| 히스톤 표지 | 위치 | 기능 | 염색질 상태 | 생물학적 의미 |
|--------------|----------|----------|-----------------|-------------------|
| **H3K4me3** | 프로모터 | 활성 전사 시작점(transcription start site, TSS) | 열림, 활성 | 유전자가 전사 중 |
| **H3K27ac** | 프로모터 및 인핸서 | 활성 조절 영역 | 열림, 활성 | 인핸서/프로모터 켜짐 |
| **H3K4me1** | 인핸서 | primed enhancer 또는 활성 인핸서 | 가변적 | 인핸서 표지(H3K27ac 추가 시 활성) |
| **H3K36me3** | gene body(전사 시작점부터 종결 영역까지의 유전자 영역) | 전사 신장(transcription elongation) | 열림 | RNA Pol II가 활발히 전사 중 |
| **H3K27me3** | 조절 영역 | 폴리콤(Polycomb) 억제 | 닫힘, 억제 | 발달 유전자 침묵 |
| **H3K9me3** | 구성적 이질염색질(constitutive heterochromatin) | 안정적 억제 | 닫힘, 응축 | 영구 억제(동원체, 반복 서열) |
| **H3K9me2** | 조건적 이질염색질(facultative heterochromatin) | 가역적 침묵 | 닫힘 | 일시적으로 침묵된 유전자 |
| **H3K79me2** | gene body | 전사 신장 | 열림 | 활성 전사 표지 |

주요 히스톤 표지의 역할을 정리하면 다음과 같습니다.

**H3K4me3**(히스톤 H3 라이신 4 삼중메틸화): 활성 프로모터를 표시합니다. 어떤 유전자의 TSS에서 H3K4me3의 날카로운 peak가 보인다면 그 유전자는 전사되고 있을 가능성이 높습니다.

**H3K27ac**(히스톤 H3 라이신 27 아세틸화): 활성 인핸서와 프로모터를 표시합니다. 아세틸화는 히스톤의 양전하를 중화하여 DNA를 붙잡는 힘을 느슨하게 만들고 접근성을 높입니다. H3K27ac는 활성 조절 영역의 대표적인 signature입니다.

**H3K4me1**(히스톤 H3 라이신 4 단일메틸화): 인핸서를 표시합니다. 단독으로 존재하면 활성화될 준비가 되어 있지만 아직 켜지지 않은 **primed enhancer**를 나타냅니다. 여기에 H3K27ac가 더해지면 활성 인핸서가 됩니다. H3K27ac 대신 억제 표지인 H3K27me3가 더해지면 **poised enhancer**라고 하며 배아줄기세포에서 자주 보입니다. 모든 논문이 둘을 구분하지는 않습니다. H3K4me1만 있는 인핸서를 poised라고 부르는 논문도 있습니다([Creyghton et al. 2010, PNAS](https://doi.org/10.1073/pnas.1016071107)).

**H3K36me3**(히스톤 H3 라이신 36 삼중메틸화): 활발히 전사되는 gene body에서 발견됩니다. 전사 신장 단계에 있는 RNA 중합효소와 관련된 표지이며 RNA splicing에 관여하는 분자 기구를 모집하는 데 도움을 줍니다.

**H3K27me3**(히스톤 H3 라이신 27 삼중메틸화): 폴리콤 복합체가 붙이는 억제 표지입니다. 특정 세포 유형에서 필요하지 않은 발달 유전자를 침묵시킵니다. 예를 들어 뉴런에서는 간 발달에 관여하는 유전자에 H3K27me3가 붙어 발현이 꺼진 상태로 유지됩니다.

**H3K9me3**(히스톤 H3 라이신 9 삼중메틸화): 동원체(centromere)나 반복 DNA처럼 안정적으로 침묵된 구성적 이질염색질을 표시합니다. 가장 강한 억제성 염색질 상태입니다.

![회색 뉴클레오솜에 감긴 DNA 여섯 가닥과 색이 다른 표지, RNA 중합효소가 있는 느슨한 배열부터 빽빽한 배열까지](../assets/figures/ch29_fig04_states.png)

**그림 29-4. 염색질의 여섯 상태.** DNA(파란색)가 뉴클레오솜(회색)에 감겨 있습니다. 꼬리에 달린 색 점은 히스톤 표지입니다. (a) 활성 프로모터에서는 뉴클레오솜 사이의 빈자리에 RNA 중합효소(연한 파란색)가 앉으며 꺾인 화살표는 전사가 시작되는 자리입니다. (b) 활성 인핸서에는 전사인자와 공동 활성인자(큰 타원)가 있습니다. (c) 준비된(primed) 인핸서에는 전사인자 하나(타원)와 H3K4me1은 있지만 H3K27ac는 없습니다. (d) H3K36me3는 중합효소가 RNA(연한 보라색 실)를 만드는 동안 유전자 몸통에 놓입니다. (e) Polycomb은 침묵한 유전자에 H3K27me3를 붙이며 뉴클레오솜이 더 가까이 모입니다. (f) 이질염색질에서는 H3K9me3가 붙은 뉴클레오솜이 가장 빽빽하게 쌓입니다.

이러한 표지들은 서로 다른 변형 조합이 여덟 가지 주요 염색질 상태를 정의하는 조합 체계인 **히스톤 코드**(histone code)를 이룹니다(**표29-3**).

**표 29-3. 히스톤 표지의 조합과 chromatin accessibility로 정의되는 여덟 가지 핵심 염색질 상태.**

| 염색질 상태 | 특징적인 히스톤 표지와 접근성 | 조절 결과 |
|-----------------|-----------------------------------|--------------------|
| **활성 프로모터** | H3K4me3(높음) + H3K27ac + 열린 염색질 | 유전자가 활발히 전사됨 |
| **활성 인핸서** | H3K4me1 + H3K27ac + 열린 염색질 | 인핸서가 원거리 유전자 발현 유도 |
| **Primed enhancer** | H3K4me1 + H3K27ac 없음 + 열린 염색질 | 준비 상태이지만 아직 비활성 |
| **Poised promoter(bivalent 상태)** | H3K4me3 + H3K27me3 | 활성 및 억제 표지가 공존하며 빠른 활성화 대기 |
| **폴리콤 억제(Polycomb-repressed)** | H3K27me3(높음) + 닫힌 염색질 | 침묵 상태이나 재활성화 가능 |
| **구성적 이질염색질** | H3K9me3 + HP1 결합 + 강하게 닫힌 염색질 | 영구 침묵(반복 서열, 동원체) |
| **전사 중인 gene body** | H3K36me3 + H3K79me2 | RNA Pol II가 활발히 전사 신장을 수행 중 |
| **비활성 / 중립** | 전반적으로 낮은 표지 + 닫힌 염색질 | 전사 및 조절 활성 없음 |

### ChIP-seq: 단백질-DNA 상호작용 지도 작성

**ChIP-seq**(염색질 면역침강 시퀀싱, Chromatin Immunoprecipitation Sequencing)은 전사인자나 변형된 히스톤 같은 특정 단백질이 genome의 어느 위치에 결합하는지 찾아냅니다. 표준 절차에서는 살아 있는 세포에 포름알데히드(formaldehyde)를 처리해 단백질과 DNA를 교차결합(crosslinking)하고 세포핵을 용해해 염색질을 200–500 bp 조각으로 자릅니다. 이어 표적 특이적 항체와 Protein A/G 자성 비드(magnetic bead)로 결합된 조각을 농축한 뒤 65°C에서 하룻밤 교차결합을 풀고 proteinase K 처리와 DNA 정제를 거쳐 라이브러리를 시퀀싱(보통 2,500만–5,000만 개(25–50M) read)하여 genome 정렬과 peak calling을 수행합니다(**그림29-5**).

![포름알데히드 교차결합, 항체 면역침강, DNA 시퀀싱을 이용한 ChIP-seq 작업 흐름](../assets/figures/ChIPseq-workflow.png)

**그림 29-5. Genome 전체에서 단백질 결합 위치를 지도화하는 ChIP-seq.** 살아 있는 세포에 포름알데히드를 처리해 단백질과 DNA를 화학적으로 교차결합시켜 단백질-DNA 상호작용을 그 자리에 고정한 뒤 초음파 파쇄(sonication)나 효소 절단으로 염색질을 200–500 염기쌍 조각으로 나눕니다. 전사인자 p53, 히스톤 변형 H3K27ac, 염색질 구조 형성 단백질(architectural protein) CTCF 등 표적 단백질에 특이적인 항체가 결합하면 Protein A 또는 G가 코팅된 자성 비드가 항체-단백질-DNA 복합체를 선택적으로 회수합니다. 결합하지 않은 조각을 씻어 낸 뒤 교차결합을 풀고 농축된 DNA를 정제해 시퀀싱합니다. 면역침강은 표적 단백질이 결합한 DNA 조각만의 선택적 농축을 통해 활성 인핸서와 프로모터(H3K27ac), 인슐레이터 부위(CTCF), 전사인자 결합 부위의 genome 전체 peak 프로필을 제공합니다. Source: Microbe Notes, [ChIP Sequencing (ChIP-seq)](https://microbenotes.com/chip-sequencing/). License: Used with attribution.

그 결과는 read 밀도가 높은 영역이 단백질 결합 위치를 나타내는 **peak 프로필**(peak profile)입니다. 예를 들면 다음과 같습니다.

- H3K27ac ChIP-seq은 활성 인핸서와 프로모터를 찾아냅니다.
- H3K4me3 ChIP-seq은 활성 프로모터를 표시합니다.
- CTCF ChIP-seq은 인슐레이터(insulator) 부위와 loop anchor(염색질 고리의 양 끝을 이루는 genome 영역)를 확인하는 데 활용됩니다.
- 전사인자 p53의 ChIP-seq은 genome 전체에서 p53이 결합하는 위치를 보여 줍니다.

여러 ChIP-seq 데이터셋을 통합하면 genome의 모든 영역에 프로모터, 인핸서, 사일런서(silencer), 인슐레이터, 억제성 이질염색질 같은 기능을 주석으로 붙인 **후성유전체 지도**(epigenomic map)를 구축할 수 있습니다.

### ATAC-seq: chromatin accessibility 지도 작성

**ATAC-seq**(Assay for Transposase-Accessible Chromatin)은 각 genome상의 위치에서 염색질이 얼마나 열려 있거나 닫혀 있는지를 측정합니다.

이 방법은 활성이 강화된 transposase(DNA를 절단하고 어댑터를 삽입하는 효소)인 **Tn5**를 사용합니다. 투과화(permeabilization)했지만 온전한 세포핵에서 Tn5는 37°C에서 단 30분간의 태그멘테이션(tagmentation) 반응으로 열린 DNA를 자르는 동시에 시퀀싱 어댑터를 삽입합니다. 이후 정제, 5–12회 주기의 PCR 바코딩, 크기 선별(size selection, 100–1,000 bp), 페어드엔드(paired-end) 시퀀싱(2 × 50 bp 또는 2 × 75 bp), peak calling, DNA fragment 길이 분포 분석(fragment-length profiling; 147 bp 미만은 뉴클레오솜 부재, ~200 bp는 단일뉴클레오솜, ~400 bp는 뉴클레오솜 두 개를 포함하는 dinucleosome), TF footprinting(전사인자 결합 흔적 분석)이 이어집니다(**그림29-6**).

![Tn5 transposase 태그멘테이션으로 접근 가능한 열린 염색질을 지도화하는 ATAC-seq 작업 흐름](../assets/figures/ATACseq-workflow.png)

**그림 29-6. Genome 전체의 열린 염색질 영역을 밝혀내는 ATAC-seq.** 이 분석법은 시퀀싱 어댑터를 미리 장착한 활성이 강화된 Tn5 transposase를 사용합니다. 투과화된 세포핵에 Tn5를 넣으면 DNA가 뉴클레오솜에 단단히 감겨 있지 않은 열린 염색질에 결합해 한 번의 태그멘테이션 단계에서 DNA 절단과 시퀀싱 어댑터 삽입을 동시에 수행합니다. Tn5는 뉴클레오솜에 꽉 감겨 있거나 응축된 이질염색질에 파묻힌 DNA에는 접근하기 어렵기 때문에 접근 가능한 염색질 영역에서 유래한 DNA fragment가 시퀀싱 라이브러리에 상대적으로 많이 포함되며 이를 통해 열린 염색질과 닫힌 염색질의 genome 전체 지도가 만들어집니다. 날카로운 peak는 열린 프로모터, 활성 인핸서, 전사인자 결합 부위를 나타내고 신호가 낮은 영역은 닫힌 염색질을 뜻합니다. 라이브러리 제작에 약 3시간이 걸리고 최소 500개 세포만 있으면 되며 항체가 필요 없어 희귀 세포 유형과 단일세포 chromatin accessibility 프로파일링(scATAC-seq)에 적합합니다. Source: Microbe Notes, [ATAC-Seq (Assay for Transposase-Accessible Chromatin using Sequencing)](https://microbenotes.com/atac-seq/). License: Used with attribution.

그 결과물은 **접근성 지도**(accessibility map)입니다.

- 날카로운 peak는 열린 프로모터와 인핸서를 나타냅니다.
- 신호가 낮은 영역은 닫힌 염색질을 나타냅니다.
- Peak의 너비를 통해 뉴클레오솜 배치(nucleosome positioning)를 파악할 수 있습니다.

아래 애니메이션은 각 ATAC-seq 조각이 두 가지 정보를 담고 있음을 보여 줍니다. 조각의 위치는 Tn5가 DNA에 닿을 수 있었던 곳을 알려 주며 많은 조각이 모이면 열린 구간 위에 peak를 이룹니다. 조각의 길이는 두 절단면 사이에 무엇이 놓여 있었는지 알려 줍니다. 짧은 조각에는 뉴클레오솜이 없었고 약 200 bp 조각에는 하나가, 약 400 bp 조각에는 두 개가 들어 있었습니다.

<iframe src="../assets/animations/atac-fragment-length.html" title="ATAC-seq 조각의 위치와 길이가 보여 주는 정보" loading="lazy" style="display:block;width:100%;height:630px;margin:1.5em 0 1em;border:0">

![ATAC-seq 조각의 위치와 길이가 보여 주는 정보](../assets/animations/atac-fragment-length.png)

</iframe>

ATAC-seq은 빠르고 최소 500개 세포라는 아주 적은 시료로도 작동하여 희귀 세포 유형에 매우 유용합니다. 현재는 단일세포 형태(**scATAC-seq**)로도 널리 쓰여 수천 개 개별 세포의 chromatin accessibility를 측정하고 세포 유형 특이적 조절 지형을 밝혀냅니다.

ATAC-seq peak 영역에서 전사인자 motif enrichment(통계적 기대 빈도보다 높게 관찰되는 현상)를 분석하면 해당 전사인자의 ChIP-seq 데이터가 없더라도 그 세포 유형에서 유전자 발현 조절에 관여할 가능성이 높은 전사인자를 추론할 수 있습니다.

### CUT&RUN: 고해상도 염색질 프로파일링

**CUT&RUN**(Cleavage Under Targets and Release Using Nuclease)은 ChIP-seq과 ATAC-seq의 장점을 결합하면서 기존 한계를 피하는 새로운 방법입니다.

CUT&RUN은 염색질을 교차결합하고 파쇄하는 대신 온전한 세포를 Concanavalin A 자성 비드에 고정하고 디지토닌(digitonin)으로 투과화한 뒤 4°C에서 하룻밤 표적 항체와 반응시킵니다. 이어 Protein A–Micrococcal Nuclease(pA-MNase) 융합 단백질을 항체에 결합시키고 얼음 위에서 2시간 동안 Ca²⁺으로 절단을 활성화한 뒤 세포핵 밖으로 확산해 나온 작은 DNA 조각을 정제해 라이브러리를 제작하고 시퀀싱합니다(**그림29-7**).

![항체에 연결된 pA-MNase 절단으로 단백질-DNA 결합을 고해상도로 지도화하는 CUT&RUN 작업 흐름](../assets/figures/CUTandRUN-workflow.png)

**그림 29-7. 단백질-DNA 결합의 고해상도 지도를 제공하는 CUT&RUN.** ChIP-seq과 달리 CUT&RUN은 포름알데히드 교차결합과 초음파 파쇄를 쓰지 않습니다. 온화한 조건에서 투과화한 세포에 H3K27ac나 CTCF 같은 관심 단백질을 표적으로 하는 항체를 반응시킨 뒤 항체의 Fc 부위에 결합하는 Protein A–Micrococcal Nuclease(pA-MNase) 융합 단백질을 붙여 핵산분해효소(nuclease)를 DNA 결합 부위 바로 옆에 배치합니다. 칼슘을 넣으면 MNase가 활성화되어 결합한 단백질 바로 인접한 DNA(보통 50–100 염기쌍 이내)를 절단하고 잘려 나온 작은 조각이 핵 밖으로 확산해 나와 수집과 시퀀싱에 쓰입니다. 표적 절단(targeted cleavage)은 배경 잡음(background noise)이 극도로 적고 매우 날카로운 고해상도 peak를 만들어 내며 교차결합으로 인해 발생하는 실험적 왜곡(artifact)을 피할 수 있고 최소 100개 세포만으로도 작동하므로 희귀 세포 유형과 ChIP-seq으로 분석하기 어려운 전사인자에 특히 강력합니다. Source: BioRender, [CUT&RUN Procedure](https://www.biorender.com/template/cut-run-procedure). License: Used with attribution.

핵산분해효소가 결합 부위 바로 옆을 자르기 때문에 CUT&RUN은 신호 대 잡음비(signal-to-noise ratio, SNR)가 높은 매우 날카로운 peak를 얻습니다. ChIP-seq보다 시료가 적게 들고 실험적 왜곡(artifact)을 유발할 수 있는 교차결합 과정이 필요 없으며 히스톤 표지와 전사인자 모두에 잘 작동합니다.

아래 애니메이션은 같은 CTCF 부위에서 ChIP-seq과 CUT&RUN을 비교합니다. ChIP-seq은 염색질 전체를 자른 뒤 CTCF가 붙은 조각을 골라내므로 조각이 길고 무관한 조각도 일부 남습니다. CUT&RUN은 온전한 세포핵 안에서 CTCF 바로 옆만 자르므로 짧은 조각만 빠져나옵니다. 조각 수가 같더라도 ChIP-seq은 배경 위에 넓은 peak를 만들고 CUT&RUN은 좁은 peak를 만듭니다.

<iframe src="../assets/animations/chip-and-cutrun.html" title="ChIP-seq peak가 넓고 CUT&amp;RUN peak가 좁은 이유" loading="lazy" style="display:block;width:100%;height:660px;margin:1.5em 0 1em;border:0">

![ChIP-seq peak가 넓고 CUT&RUN peak가 좁은 이유](../assets/animations/chip-and-cutrun.png)

</iframe>

### 통합 후성유전체학

각 기능유전체학(functional genomics) 기법은 조절 구조의 서로 다른 층위를 포착하며 필요한 입력 세포 수도 다릅니다(**표29-4**, **그림29-8**).

**표 29-4. 주요 전사체 및 후성유전체 프로파일링 기법 비교.**

| 방법 | 측정 대상 | 출력 결과 | 주요 용도 | 필요 시료량 |
|--------|-----------------|--------|----------|--------------|
| **RNA-seq** | 유전자 발현(mRNA 수준) | 유전자별 전사산물 count | 켜짐/꺼짐 유전자 판별 | ~1M 세포(라이브러리에는 RNA ~100 ng이면 충분) |
| **scRNA-seq** | 단일세포 유전자 발현 | 세포-유전자 행렬 | 세포 유형 분류, 이질성 분석 | 단일세포 500–50K |
| **ChIP-seq** | 단백질-DNA 결합 | Peak 위치(단백질 결합 부위) | TF 결합, 히스톤 표지 지도 작성 | 세포 10–50M |
| **ATAC-seq** | Chromatin accessibility | 열린 영역 대 닫힌 영역 | 조절 요소 탐색 | 세포 500–50K |
| **CUT&RUN** | 고해상도 단백질-DNA 결합 | 날카로운 결합 peak | 정밀한 TF/히스톤 위치 파악 | 세포 100–10K |
| **Hi-C** | 3D 염색질 구조 | 접촉 빈도 행렬(contact frequency matrix) | TAD 경계, 인핸서-프로모터 고리 | 세포 1–25M |

- **RNA-seq**: 어떤 유전자가 발현될까요?
- **ChIP-seq**: 전사인자와 히스톤 표지가 어디에 위치할까요?
- **ATAC-seq**: 염색질의 어느 영역이 열려 있을까요?
- **CUT&RUN**: 특정 염색질 특징의 고해상도 지도 작성

이 데이터셋들을 결합하면 세포의 조절 논리를 재구성할 수 있습니다(**그림29-8a**). 예를 들면 다음과 같습니다.

- 열린 염색질(ATAC-seq peak), TSS의 H3K4me3, H3K27ac, RNA 중합효소 II, 높은 RNA-seq 신호가 함께 나타나는 영역은 전사를 이끄는 **활성 프로모터**입니다.
- 열린 염색질(ATAC-seq peak), H3K4me1, H3K27ac가 함께 나타나고 흔히 RNA 중합효소 II가 인핸서 RNA(enhancer RNA, eRNA)를 만드는 영역은 주변 유전자를 조절하는 **활성 인핸서**입니다.
- 닫힌 염색질, 높은 H3K27me3, H3K4me3 부재, 발현 침묵을 보이는 영역은 **폴리콤 억제** 상태입니다.
- 열린 염색질과 H3K4me1은 있지만 H3K27ac는 없는 영역은 활성화 준비는 되었지만 아직 켜지지 않은 **primed enhancer**입니다.

![네 부위마다 봉우리가 다른 줄에 나타나는 신호 여섯 줄, 그 아래 세포 수를 나타낸 가로 막대](../assets/figures/ch29_fig08_tracks.png)

**그림 29-8. 여러 측정을 함께 읽기.** (a) 세로 칸은 genome의 한 부위이고 가로줄은 한 가지 측정입니다. 활성 프로모터에는 열린 염색질과 H3K4me3, H3K27ac, RNA가 있습니다. 활성 인핸서에는 H3K4me1과 H3K27ac가 있습니다. 준비된 인핸서에는 H3K4me1은 있지만 H3K27ac는 없습니다. 침묵한 유전자는 H3K27me3로 덮이고 염색질이 닫혀 있습니다. 신호는 시뮬레이션입니다. (b) 방법마다 보통 필요한 세포 수입니다. RNA-seq의 점은 약 100만 개 세포입니다. 축의 한 칸마다 세포 수가 열 배로 늘어납니다.

이 자료를 RNA-seq과 통합하면 염색질 상태를 유전자 발현에 연결할 수 있습니다. 활성 인핸서 근처의 유전자는 전사되고 억제된 염색질에 놓인 유전자는 침묵합니다.

이러한 통합 시각은 같은 genome이 어떻게 서로 다른 세포 유형을 만들어 내는지 드러냅니다. 뉴런에서는 뉴런 특이적 인핸서의 염색질이 열려 있고 간 인핸서의 염색질은 닫혀 있습니다. 간세포는 정반대 양상을 보입니다. DNA는 같지만 조절 구조는 완전히 다릅니다.

---

## DNA 서열 기반의 조절 예측

RNA-seq, ChIP-seq, ATAC-seq, CUT&RUN, Hi-C 같은 wet-lab 실험 기법은 살아 있는 세포의 조절 상태를 직접 측정하지만 어떤 연구실도 수백만 개의 질병 연관 후보 variant에 대해 모든 인간 세포 유형에서 모든 실험을 수행할 수는 없습니다. 2026년에는 원시 DNA 서열에서 여러 분자 데이터 유형(modality)의 조절 측정값을 직접 예측함으로써 그 간극을 메우는 새로운 **서열-기능 파운데이션 모델**(sequence-to-function foundation model)이 등장해 실험 분석과 함께 빠른 *in silico* variant 선별을 가능하게 했습니다(**그림29-9a**, **b**).

![염기 한 줄과 점으로 그린 신경망과 예측 신호 다섯 줄, 염기 하나가 다른 두 서열과 높고 낮은 봉우리, 색을 칠한 작은 칸의 격자](../assets/figures/ch29_fig09_models.png)

**그림 29-9. 서열에서 측정값을 예측하기.** (a) 모델은 최대 100만 염기의 DNA를 읽고 여러 실험이 그 위에서 무엇을 측정할지 예측합니다. (b) Variant를 평가할 때는 두 서열의 신호를 모두 예측합니다. 여기서는 바뀐 염기 하나(붉은 테두리)가 염색질을 덜 열리게 합니다. (c) 가능한 모든 변화에 같은 일을 할 수 있습니다. 세로줄은 위치이고 가로줄은 새로 들어간 염기입니다. 파란색은 예측 신호를 낮추고 붉은색은 높이며 회색은 원래 있던 염기입니다. 영향이 가장 큰 변화는 결합 부위 하나에 모여 있습니다. 신경망은 모식도이고 신호와 점수는 모두 시뮬레이션입니다.

- **AlphaGenome**([Avsec et al. 2026, Nature](https://doi.org/10.1038/s41586-025-10014-0))은 1 Mb의 DNA 서열 문맥(sequence context)을 1 bp 해상도로 처리해 RNA 발현, chromatin accessibility, 히스톤 표지, 전사인자 결합, 3D 염색질 접촉, splice junction 등 11개 기능적 modality에 걸친 5,930개의 인간 genomic track을 예측합니다. 단일 variant를 1초 미만에 평가하며 26개의 variant 효과 벤치마크 중 25개에서 단일 modality 전용 도구와 대등하거나 이를 능가하는 성능을 보였습니다.
- **AlphaGenome 2**([Gayoso et al. 2026, bioRxiv](https://doi.org/10.64898/2026.11.11.765857))는 조건 정보로 조절되는 U-Net(condition-modulated U-Net)으로 이 구조를 확장해 단일세포 pseudobulk 트랙 3,977개와 DNA 메틸화 트랙 185개를 추가하고 task별 미세조정(fine-tuning) 없이 expression conditioning(발현 정보를 조건으로 활용하는 방식)을 지원하며 단백질 코딩 유전자(protein-coding gene)와 long non-coding RNA(lncRNA) 유전자 39,323개를 포괄하는 640개 조건의 genome 전체 enhancer-to-gene(E2G) 지도를 구축했습니다.
- **Evo 2**([Brixi et al. 2026, Nature](https://doi.org/10.1038/s41586-026-10176-5))는 진화 정보를 활용하는 상호 보완적 접근법을 택합니다. 매개변수(parameter) 70억 개(7B)와 400억 개(40B) 규모의 StripedHyena 2 구조를 바탕으로 생명의 모든 domain에 걸쳐 수집한 9조 염기쌍(9 trillion bp)의 서열을 학습하고 개별 염기 단위로 1 Mb 길이의 서열 문맥을 처리하는 Evo 2는 지도학습에 필요한 후성유전체 레이블(label) 없이 진화 서열만으로 유전자 조절 및 단백질 코딩 서열에 작용하는 evolutionary constraint(진화 과정의 선택적 제약)를 학습합니다. 이를 통해 zero-shot variant scoring을 지원하고 희소 오토인코더(sparse autoencoder)로 해석 가능한 생물학적 서열 특징을 추출합니다.

이러한 계산 모델은 실험 유전체학을 대체하는 것이 아니라 보완합니다. ChIP-seq, ATAC-seq, CUT&RUN, RNA-seq wet-lab 실험은 지도학습 모델(supervised model)의 학습에 필요한 실험적 기준 데이터(ground truth)를 제공하며 새로운 조절 기전과 희귀 질환 상태를 검증하는 데 여전히 필수적입니다. 반대로 서열 모델은 연구자가 실험실에 들어가기 전에 수백만 개의 non-coding variant를 *in silico*로 탐색하고 우선 검증할 조절 가설을 선정할 수 있게 해 줍니다(**그림29-9c**).

---

## 유전학에서의 의의

GWAS가 찾아낸 질병 연관 유전적 variant 대부분은 비코딩 영역(non-coding region), 그중에서도 인핸서에 놓여 있습니다. 단 하나의 염기 변화가 전사인자 결합 부위(예: 세 인자가 결합하는 인핸서의 motif 하나)를 망가뜨리면 인핸서 활성이 약해지고 표적 유전자 발현이 줄어들어 단백질 생성량이 감소합니다(**그림29-10a**, **b**).

예를 들어 제2형 당뇨병 risk variant는 췌도(pancreatic islet)에서 활성화된 인핸서 영역에서 enrichment, 즉 배경 수준에 비해 높은 분포 빈도를 보이며 그중 일부는 전사인자 결합과 인핸서 활성을 손상시킵니다([Pasquali et al. 2014, Nature Genetics](https://doi.org/10.1038/ng.2870)). 각 variant의 효과는 작지만 100개 이상의 작은 효과 variant가 genome 전반에 걸쳐 누적되면서 질병 위험을 높입니다(**그림29-10c**).

![전사인자가 세 개와 두 개 붙은 인핸서, 많고 적은 mRNA와 단백질, variant 100개에 걸쳐 올라가는 위험 곡선](../assets/figures/ch29_fig10_variant.png)

**그림 29-10. 염기 하나의 변화에서 질병 위험까지.** (a) 흔한 allele에서는 전사인자 세 개(TF1~TF3)가 인핸서(파란색)에 앉고 인핸서가 프로모터에 닿습니다(호). RNA 중합효소(연한 파란색)는 꺾인 화살표에서 출발합니다. 유전자(초록색)는 mRNA(보라색)와 단백질(노란색)을 넉넉히 만듭니다. (b) Risk allele에서는 TF2 자리의 염기 하나(붉은 테두리)가 다릅니다. TF2가 더는 결합하지 못해 인핸서가 약해지고(옅은 색, 점선 호) mRNA와 단백질이 줄어듭니다. (c) 이런 variant 하나는 위험을 조금만 바꾸지만 여러 개가 쌓이면 커집니다. 서열과 양, 효과의 크기는 예시입니다.

유전자 조절에 대한 이해는 rare variant를 해석하는 데도 필수적입니다. 환자에게서 발견한 *de novo* variant가 H3K27ac로 표지된 진화적으로 보존된 non-coding 영역에 있다면 인핸서를 손상시킬 가능성이 큽니다. 리포터 분석법(reporter assay)이나 인핸서의 CRISPR 결실 같은 기능 검증(functional validation)으로 그 variant가 원인인지 확인할 수 있습니다.

마지막으로 유전자 조절은 치료 표적이기도 합니다. 유전자 발현 부족으로 생기는 질환이라면 앞선 장들의 *SCN2A* 사례처럼 CRISPRa를 이용해 정상 allele의 발현을 높일 수 있습니다. 반대로 과발현이 원인인 질환이라면 CRISPRi로 발현을 낮출 수 있습니다. 조절 지형을 이해하면 어디에 어떻게 개입해야 할지 알 수 있습니다.

Bulk 및 단일세포 전사체학(transcriptomics), 정규화된 발현값(CPM, FPKM, TPM), 히스톤 표지 조합 코드, chromatin accessibility(ATAC-seq), 항체 기반 결합 지도(ChIP-seq과 CUT&RUN), 2026년 서열-기능 파운데이션 모델을 한데 모으면 활성 인핸서가 세포 정체성을 정의하고 non-coding variant가 전사를 교란하는 방식을 밝혀낼 수 있습니다. Genome에서 조절 요소가 어디에 자리하는지 알았다면 이제 30장의 핵심 질문으로 자연스럽게 이어집니다. 인간 집단에서 어떤 유전적 variant가 살아 있는 조직과 개별 세포 유형의 RNA 양, RNA 가공(RNA processing), 단백질 수준을 측정 가능한 수준으로 변화시킬까요?

