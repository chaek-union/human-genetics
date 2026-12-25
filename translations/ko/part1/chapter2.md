# 2장. Telomere-to-Telomere 유전체 프로젝트

2003년 인간 유전체 프로젝트(Human Genome Project, HGP)가 완성을 선언했을 때 전 세계는 이를 역사적 이정표로 기념했습니다. 그러나 "완전한" 인간 genome(유전체)은 실제로 완전하지 않았습니다. 과학자들이 시퀀싱을 원하지 않았기 때문이 아니라 당시 기술로는 다룰 수 없는 영역 때문에 인간 genome의 약 8%가 시퀀싱되지 못한 채 남아 있었습니다.

HGP에서 사용한 생어 시퀀싱(Sanger sequencing)은 수백 염기쌍(base pair, bp) 길이의 조각을 읽었고 뒤이어 등장한 숏리드(short read) 장비는 한 번에 약 100–200 염기쌍만 읽었습니다. 두 기술 모두 genome 대부분의 구간에서는 잘 작동했습니다. 그러나 같은 서열이 거듭 나타나는 반복성이 높은 영역에서는 어느 반복이 어느 위치에 해당하는지 구별할 수 없었습니다. 마치 똑같이 생긴 퍼즐 조각 수십 개를 어디에 맞춰야 할지 모른 채 끼워 넣으려는 것과 같았습니다(**그림2-1**).

누락된 영역은 무작위로 남겨진 부분이 아니었습니다. 여기에는 세포 분열 시 염색체 분리를 돕는 중심 구조인 **동원체**(centromere), 염색체 양끝을 보호하는 덮개인 **텔로미어**(telomere), 단백질 생산 장치를 만드는 유전자가 모인 **리보솜 DNA 배열**(ribosomal DNA array, rDNA array)처럼 염색체에서 기능적으로 가장 중요한 부위들이 포함되어 있었습니다. 이러한 공백(gap)은 염색체 안정성, 세포 분열, 나아가 유전 질환의 발병 기전을 이해하는 데 큰 제약이 되었습니다.

![반복 DNA 구간에서의 숏리드 시퀀싱 실패와 롱리드를 이용한 반복 영역 조립 비교](../assets/figures/ch02_fig01_short_read_repeat_failure.png)

**그림 2-1. 숏리드 시퀀싱이 반복 영역에서 실패한 이유.** (a) 짧은 DNA read(100–200 bp)는 반복성이 높은 genome 영역에서 내부 반복 구간 유래 read를 거의 동일한 반복 단위(repeat unit) 가운데 어느 위치에 배정해야 할지 유일하게 결정할 수 없어 양옆의 컨티그(contig) 사이에 미조립 구간(gap)을 남깁니다. (b) 롱리드(long read, 약 20 kb)와 ultra-long read(100 kb를 넘는 매우 긴 DNA 서열을 포함하는 read, >100 kb)는 여러 반복 단위를 한꺼번에 포괄하면서 양옆의 고유 인접 서열(unique flanking sequence)을 통해 위치를 특정할 수 있어 반복 영역을 포함하는 하나의 연속적인 컨티그 조립(assembly)을 가능하게 합니다.

2022년에 **Telomere-to-Telomere(T2T) 컨소시엄**이 이 판도를 바꾸었습니다(**그림2-2**). 컨소시엄은 모든 염색체의 한쪽 끝(telomere)에서 반대쪽 끝(telomere)까지 30억 5,500만 염기쌍(3.055 billion bp) 전체를 빠짐없이 담은 최초의 완전한 인간 genome assembly인 **T2T-CHM13**을 완성했습니다. 이름 역시 텔로미어에서 텔로미어까지 이어진다는 뜻에서 비롯되었습니다. 이 성과로 약 2억 염기쌍(200 million bp)의 새로운 서열이 추가되었고 이전에 알려지지 않았던 유전자 모델(gene prediction) 1,956개가 예측되었으며 그중 99개는 단백질 코딩(protein-coding) 유전자로 예측되었습니다([Nurk et al. 2022, Science](https://doi.org/10.1126/science.abj6987)).

![GRCh38과 T2T-CHM13의 좌표 비교 및 Telomere-to-Telomere 주요 이정표 연표](../assets/figures/ch02_fig02_t2t_assembly_concept.png)

**그림 2-2. Telomere-to-Telomere 조립 개념.** (a) 텔로미어와 동원체에 공백이 남아 약 8%가 시퀀싱되지 않은 GRCh38과 달리 텔로미어에서 동원체를 거쳐 반대쪽 텔로미어까지 공백 없이 연속으로 이어지는 T2T-CHM13의 좌표 비교입니다. (b) 최초의 완전한 인간 X 염색체(T2T-X, 2020년, 공백 29개 해소)에서 T2T-CHM13(2022년, 상염색체 22개 + X 염색체, 3.055 Gb, 약 200 Mb 추가, 단백질 코딩 99개를 포함한 예측 유전자 모델 1,956개), HG002 유래 T2T-Y(2023년, 62.46 Mb, Yq12에서 >30 Mb 추가), 그리고 24개 염색체를 모두 통합한 T2T-CHM13v2.0 reference genome에 이르는 이정표 연표입니다.

---

## T2T-CHM13을 가능하게 한 두 가지 돌파구

이전 시도들이 실패한 곳에서 T2T 프로젝트가 성공할 수 있었던 데는 두 가지 핵심 돌파구가 있었습니다. 바로 **새로운 시퀀싱 기술**과 **특별한 세포주**(cell line)입니다.

### 핵심 시퀀싱 기술

T2T 컨소시엄은 여러 최첨단 기술을 결합했습니다.

- **PacBio HiFi 시퀀싱**: 약 20,000 염기쌍(20 kb)에 달하는 훨씬 긴 DNA 조각을 높은 정확도로 읽는 기술입니다. 이러한 롱리드는 여러 반복 단위를 한 번에 포괄할 수 있어 서로 다른 반복 구간을 구별할 수 있게 해 줍니다.

- **Oxford Nanopore ultra-long-read 시퀀싱**: 100,000 염기쌍을 훌쩍 넘는 read를 생성해 훨씬 더 긴 반복 영역도 하나의 read에 포함할 수 있게 합니다.

- **보조 기법**: 비반복 영역의 작은 오류를 바로잡는 **Illumina 숏리드 시퀀싱**, DNA가 3차원(3D) 공간에서 어떻게 접히는지 지도로 그리는 **Hi-C**, genome의 물리 지도를 만드는 **Bionano 광학 지도화**(optical mapping), 그리고 각 염색체에서 한쪽 DNA 가닥만 읽어 잘못된 방향으로 조립된 구간을 찾아내는 **Strand-seq** 같은 보조 기법이 정확도를 뒷받침했습니다.

### String graph: 조립을 위한 도구

조립 과정에서는 가장 복잡한 반복 영역을 규명하는 데 강력한 전산 기법인 **고해상도 string graph**(high-resolution string graph)를 사용했습니다(**그림2-3**).

![T2T-CHM13 인간 genome assembly의 고해상도 string graph](../assets/figures/Nurk2022-biorxiv-Figure2.jpg)

**그림 2-3. T2T-CHM13 genome assembly의 고해상도 string graph.** (A) 각 선이 DNA 서열을, 연결선이 서열 중첩(sequence overlap)을 나타내는 whole genome string graph입니다. 얽힌 영역은 리보솜 DNA 배열이나 동원체 위성 DNA(centromeric satellite) 같은 반복성이 높은 구간을 드러냅니다. (B) 2번 염색체의 2p11 영역에서 규명된 반복 서열 통과 경로이며 숫자는 노드 방문 순서를 나타냅니다. (C) 9번 염색체의 9q12 영역에 나타나는 얽힌 이질염색질(heterochromatin) 반복 고리입니다. (D) Acrocentric chromosome(동원체가 한쪽 끝에 가까이 위치하여 짧은 p arm과 긴 q arm을 갖는 염색체) 단완(short arm, p arm)의 rDNA distal junction(DJ, rDNA 원위 접합부)입니다. Source: Nurk, S. et al. (2021). The complete sequence of a human genome. *bioRxiv* ([DOI](https://doi.org/10.1101/2021.05.26.445798)). License: CC BY 4.0.

단일 서열만 표현하는 전통적인 선형 reference genome과 달리 string graph는 노드(node)가 DNA 서열을, 간선(edge)이 서열 간 연결을 나타내는 네트워크로 DNA를 표현합니다. 역 사이의 여러 노선을 보여 주는 지하철 노선도처럼 그래프는 가능한 모든 연결을 펼쳐 보이고 롱리드는 반복 영역을 통과하는 올바른 경로를 결정하는 데 도움을 줍니다.

이 접근법은 반복 서열을 다루는 데 결정적이었습니다. 동원체처럼 동일한 DNA 서열이 수없이 많을 때 선형 접근법은 어느 조각이 어디에 이어지는지 혼란에 빠집니다. 반면 그래프는 가능한 모든 경로를 드러내고 반복 구간을 포괄하는 ultra-long read가 올바른 연결을 밝혀냅니다. 최종 T2T-CHM13 genome assembly는 **1,000만 염기당 오류 단 1건**(10 million bases당 1건)이라는 매우 높은 정확도를 달성했습니다.

<iframe src="../assets/animations/string-graph.html" title="동일한 반복 서열이 assembly를 string graph로 접어 넣는 과정과 ultra-long read가 올바른 경로를 찾는 방식을 보여 주는 애니메이션" loading="lazy" style="display:block;width:100%;height:565px;margin:1.5em 0 1em;border:0">

![반복 구간을 세 번 방문하는 string graph와 ultra-long read로 복원한 선형 서열](../assets/animations/string-graph.png)

</iframe>

반복 서열이 조립을 얽히게 만드는 과정과 단 하나의 read가 그 매듭을 푸는 과정입니다. 동일한 R 서열 세 copy에서 나온 read는 하나의 노드로 합쳐지고 copy들 사이의 서열은 고리가 됩니다. HiFi read는 고리의 두 순서 모두에 들어맞습니다. 반면 R의 한쪽에서 들어가 반대쪽으로 빠져나오는 ultra-long read는 어느 고리가 먼저 오는지 분명히 보여 줍니다. 경로를 따라 적힌 숫자는 **그림2-3B**의 숫자와 같은 의미로 염색체가 각 노드를 방문하는 순서를 뜻하므로 반복 구간에는 숫자가 둘 이상 붙습니다. 이 예시는 모의실험으로 구성했습니다.

T2T-CHM13은 한 개인을 대표하므로 선형 서열 형태로 제시되지만 유전체학의 미래는 여러 집단에 걸친 인간의 유전적 다양성을 더 잘 담아내는 **pangenome reference**(여러 개인의 genome 서열과 변이를 포괄하는 범유전체 참조 체계)로 나아가고 있습니다.

---

## 특별한 세포주: CHM13

T2T 프로젝트는 **완전 포상기태**(complete hydatidiform mole)에서 유래한 CHM13이라는 독특한 세포주의 DNA를 사용했습니다. 완전 포상기태는 유전 물질이 없는 난자가 정자와 수정된 뒤 정자가 자신의 genome을 스스로 복제하면서 형성되는 희귀한 조직입니다. 따라서 CHM13은 아버지에게서 온 동일한 염색체 copy 두 개를 지니며 어머니 쪽 염색체는 전혀 없습니다.

일반적인 이배체(diploid) genome에서는 양부모에게서 물려받은 모계와 부계 염색체(maternal/paternal chromosome) 두 세트가 비슷하지만 동일하지 않아 이형접합(heterozygous) 서열을 서로 구별해야 하므로 조립이 훨씬 복잡해집니다. 복제된 genome을 지닌 CHM13은 이 문제를 단순화했습니다. 두 상동염색체의 서열이 거의 동일하여 서로 다른 haplotype을 구별해야 하는 문제가 크게 줄어들었기 때문입니다(**그림2-4**). 다만 CHM13에는 Y 염색체가 없어 Y 염색체가 마지막으로 남은 조각이 되었습니다.

![이형접합 이배체 genome에서의 조립 경로 분기와 조립 관점에서 사실상 반수체인 CHM13의 선형 조립 비교](../assets/figures/ch02_fig04_chm13_advantage.png)

**그림 2-4. Genome 조립에서 CHM13이 지닌 이점.** (a) 일반적인 이배체 genome에서는 비슷하지만 동일하지 않은 모계와 부계 염색체 copy에서 나온 read가 반복 영역에서 모호성을 일으켜 조립 경로를 갈라지게 합니다. (b) 완전 포상기태에서 유래한 CHM13(46,XX)은 복제되어 거의 동일한 두 부계 염색체 copy를 지니므로 조립 관점에서 사실상 반수체(functionally haploid)의 단일 선형 경로로 단순화됩니다.

---

## 최초로 완성된 인간 염색체: X 염색체(2020년)

전체 T2T-CHM13 genome은 2022년에 발표되었지만 프로젝트의 첫 번째 주요 이정표는 **2020년 인간 X 염색체의 완성**이었습니다. 이는 텔로미어에서 텔로미어까지 공백 없이 조립된 최초의 염색체였습니다([Miga et al. 2020, Nature](https://doi.org/10.1038/s41586-020-2547-7)).

### X 염색체에서 시작한 이유

연구진이 첫 번째 목표로 X 염색체를 선택한 데는 몇 가지 전략적 이유가 있었습니다.
- **높은 초기 연속성**(initial continuity): Whole genome 조립에서 X 염색체는 동원체와 두 개의 큰 분절 중복(segmental duplication) 등 단 **세 곳**에서만 끊어져 있었습니다(**그림2-5b**).
- **잘 규명된 동원체**: X 염색체 동원체(DXZ1)는 이미 광범위하게 연구되어 검증 기준을 제공했습니다.
- **의학적 중요성**: X 염색체는 유전 질환과 유독 밀접하게 연관되어 있습니다.
- **기술적 이점**: CHM13 세포주(46,XX)에는 Y 염색체 없이 X 염색체 두 copy가 들어 있어 X 염색체의 조립이 상대적으로 수월했습니다.

![미해결 단절 지점 세 곳이 나타난 초기 CHM13 whole genome 및 X 염색체 조립](../assets/figures/Miga2020-Nature-Figure1.png)

**그림 2-5. 초기 CHM13 X 염색체 조립 결과.** 패널 (b)에서 X 염색체는 처음에 세 위치에서 끊어져 있었습니다. 조립 과정에서 여러 반복 copy가 하나 또는 더 적은 수의 copy로 합쳐진(collapsed) 동원체(collapsed centromere), 120 kb 크기의 분절 중복(*DMRTC1B*), 그리고 2번 염색체에 paralog(유전자 중복으로 갈라진 상동 유전자)가 존재하는 134 kb 크기의 분절 중복입니다. 검은 막대는 GRCh38 reference genome의 공백을, 붉은 막대는 알려진 분절 중복을 나타냅니다. Source: Miga, K. H. et al. (2020). Telomere-to-telomere assembly of a complete human X chromosome. *Nature*, 585:79–84 ([DOI](https://doi.org/10.1038/s41586-020-2547-7)). License: CC BY 4.0.

### 끊어진 구간의 완성

두 개의 분절 중복은 **반복 구간 전체를 완전히 포괄하고** 양옆의 고유 서열을 통해 위치를 특정할 수 있는 ultra-long read를 찾아냄으로써 규명했습니다. 덕분에 genome assembly 안에서 정확한 위치를 신뢰성 있게 확정할 수 있었습니다.

동원체는 훨씬 더 큰 난관이었습니다. 동원체는 반복성이 매우 높은 **3.1 Mb 크기의 알파 위성 DNA**(alpha satellite DNA) 배열이어서 표준 polishing(조립된 서열의 오류를 보정하는 과정) 기법이 통하지 않았습니다. 초기에 동원체 조립 결과에 polishing을 시도했을 때는 극심한 반복성 때문에 read가 잘못된 위치에 정렬되면서 오히려 **품질이 떨어졌습니다**.

### 혁신 기법: Marker-assisted polishing

연구진은 거대한 반복 영역을 완성하기 위해 독창적인 **marker-assisted polishing**(마커 보조 조립 서열 보정) 전략을 개발했습니다.

**1. 고유 서열 마커 목록화**: Genome 전체에서 단 한 번만 나타나는 짧은(21 bp) 고유 서열 마커(unique marker)를 찾아냈습니다. 놀랍게도 DXZ1 동원체 배열 내부에서도 반복 copy들 사이의 미세한 변이 덕분에 비교적 규칙적인 간격으로 고유 서열 마커를 확보할 수 있었습니다.

```
Whole genome: 마커 사이 평균 간격 = 66 bp
DXZ1 배열:    마커 사이 평균 간격 = 2.3 kb
DXZ1 내 고유 마커 사이의 최대 간격: 42 kb
```

**2. 정밀한 read 위치 배정**: 이 마커들은 polishing 과정에서 롱리드가 올바른 자리에 배치되도록 안내해 표준 방법에서 나타나던 품질 저하를 막아 주었습니다.

**3. 반복적 polishing**(iterative polishing): Nanopore, PacBio, Illumina 데이터 순으로 여러 차례 polishing을 거듭하며 단계마다 정확도를 높였습니다. Illumina read는 마커로 위치를 지정하기에는 너무 짧았기 때문에 고유 영역에만 사용했습니다(**그림2-6d**).

![Marker-assisted polishing 전후 GAGE locus의 read depth 비교](../assets/figures/Miga2020-Nature-Figure1.png)

**그림 2-6. 조립 품질을 개선하는 marker-assisted polishing.** 패널 (d)의 *GAGE* locus 예시는 marker-assisted polishing 이전(위)과 이후(아래)의 read depth(특정 염기 위치를 덮는 read의 수)를 보여 줍니다. 검은 점은 각 위치에서 가장 많이 관찰되는 allele(primary allele)의 read depth를, 붉은 점은 잘못 정렬된 read에서 관찰되는 두 번째 allele(secondary allele)의 신호를 나타냅니다. Polishing 이후 read depth가 고르게 유지되고 잘못된 정렬에서 비롯된 secondary allele 신호가 사라진 모습은 이 기법이 이룬 극적인 품질 향상을 보여 줍니다. Source: Miga, K. H. et al. (2020). Telomere-to-telomere assembly of a complete human X chromosome. *Nature*, 585:79–84 ([DOI](https://doi.org/10.1038/s41586-020-2547-7)). License: CC BY 4.0.

<iframe src="../assets/animations/centromere-markers.html" title="고유한 21염기 마커가 롱리드를 X 염색체 동원체 반복의 올바른 copy에 배치하는 과정을 보여 주는 애니메이션" loading="lazy" style="display:block;width:100%;height:573px;margin:1.5em 0 1em;border:0">

![고유 마커를 기준으로 DXZ1 배열에 정렬된 롱리드와 고르게 유지된 read depth 및 보존된 정확한 염기](../assets/animations/centromere-markers.png)

</iframe>

고유 마커가 polishing 중에 반복 구간을 보호하는 방식입니다. DXZ1 반복의 단 한 copy에만 나타나는 단일 G 염기 덕분에 그 주변의 21염기 서열이 배열 안에서 고유해집니다. 이런 마커가 없으면 다른 반복 copy에서 유래한 read가 이 위치에 잘못 정렬되어 실제로 올바른 염기보다 잘못된 염기를 지지하는 read가 더 많아질 수 있고 그 결과 polishing 과정에서 정확한 염기가 잘못된 염기로 바뀔 수 있습니다. 각 read를 마커가 일치하는 자리에 배치하면 read depth가 고르게 유지되고 정확한 염기가 보존됩니다. 서열과 마커 위치는 T2T-CHM13 X 염색체에서 가져왔으며 read는 모의실험으로 생성했습니다.

### X 염색체 동원체의 검증

3.1 Mb 크기의 DXZ1 동원체 배열은 약 2,057 bp 길이의 **고차 반복**(higher-order repeat, HOR) 단위 약 1,500개 copy로 이루어집니다. 이 대표 반복 단위(canonical repeat unit)는 서로 조금씩 다른 12개의 alpha satellite monomer(각 약 171 bp)가 정해진 순서로 배열된 구조입니다. 연구진은 여러 독립적인 방법으로 이 구조를 검증했습니다(**그림2-7**).

**실험적 검증**:
- **펄스장 겔 전기영동**(pulsed-field gel electrophoresis, PFGE): 배열 크기가 2.87 ± 0.16 Mb임을 확인
- **액적 디지털 PCR**(droplet digital PCR, ddPCR): 2,057 bp 반복 단위가 1,408 ± 41 copy임을 추정해 genome assembly의 copy 수와 근접함을 확인
- **광학 지도화**(optical mapping): 제한 효소 절단 패턴이 예측과 일치함을 확인

**서열 기반 검증**:
- **PacBio HiFi read**: 배열 전체에 걸쳐 균일한 coverage를 보임
- **Ultra-long Nanopore read**: 다수의 read가 동원체 100 kb 초과(>100 kb) 구간을 한 번에 포괄함
- **완전성 확인**: DXZ1에서 유래한 모든 HiFi read에 대응하는 서열이 genome assembly에 포함되어 있음을 확인함

![X 염색체 3.1 Mb DXZ1 동원체 배열의 전체 구조와 검증 결과](../assets/figures/Miga2020-Nature-Figure2.png)

**그림 2-7. 3.1 Mb X 염색체 동원체의 완전한 구조.** DXZ1 배열은 약 2 kb 크기의 고차 반복 단위 약 1,500개 copy로 구성됩니다. (a) 배열 구조를 보여 주는 예측 제한 효소 지도(restriction map)입니다. (b) *In silico* 예측과 일치하는 실험적 PFGE 서던 블롯(Southern blot) 결과입니다. (c) 네 세포주에서 ddPCR과 PFGE로 추정한 배열 크기입니다. (d) 대표 반복 단위(1,475 copy)와 배열 내부에서 확인된 33개의 structural variant 목록입니다. Source: Miga, K. H. et al. (2020). Telomere-to-telomere assembly of a complete human X chromosome. *Nature*, 585:79–84 ([DOI](https://doi.org/10.1038/s41586-020-2547-7)). License: CC BY 4.0.

이 genome assembly에는 alpha satellite monomer 12개로 구성된 canonical 12-mer 단위 1,475개(전체 단위의 98%)와 그 단위의 **structural variant 33개**가 포함되어 있습니다.
- 다양한 변형 HOR 단위(monomer 11개, 22개, 18개로 구성된 11-mer, 22-mer, 18-mer 등)
- 8.1 kb 길이의 LINE/L1 insertion 1건

이 수준의 정밀도는 이전 기술로는 불가능했으며 동원체의 진화와 기능을 이해하는 새로운 단서를 제공합니다.

### 완전한 X 염색체 조립의 성과

완전한 X 염색체 genome assembly는 다음과 같은 성과를 거두었습니다.
- GRCh38에 있던 **공백 29개 해소**(이전에 N으로 표시되었던 미확정 N-염기 총 1,147,861 bp, N-base)
- **99.991% 정확도**(세균 인공 염색체인 BAC, 즉 bacterial artificial chromosome 서열 기준 추정) 또는 **99.995% 정확도**(Illumina 데이터 기준) 달성
- 완성된 genome 서열에 관한 원래의 **버뮤다 기준**(Bermuda Standards) 충족(정확도 >99.99%, 10,000개 염기당 오류 <1건)
- 의학적으로 중요한 유전자군의 완전한 서열 추가:
  - *GAGE* 유전자: 완전 카피 19개 + 부분 카피 2개(각 9.5 kb)
  - *CT45* 유전자: 6개 카피
  - *CT47* 유전자: 7개 카피
- **가성상염색체 영역**(pseudoautosomal region, PAR)인 PAR1과 PAR2의 완전한 구조 규명
- 이전에 조각나 있던 암-고환(cancer-testis) 유전자군의 최초 완전 규명

### 메틸화 패턴의 발견

정밀하게 위치가 배정된 ultra-long read 덕분에 이전에는 메틸화(methylation) 연구에서 보이지 않던 복잡한 반복 구간까지 포함해 단일 염기 해상도(single-base resolution)의 **염색체 전체 메틸화 지도화**(methylation mapping)가 가능해졌습니다. 이 분석에서 여러 흥미로운 패턴이 드러났습니다(**그림2-8**).

- **PAR 영역의 저메틸화**(hypomethylation): X 염색체 불활성화(X-inactivation)를 회피하는 특성과 일치합니다.
- **DXZ1 동원체 내부의 약 60 kb 저메틸화 영역**(chrX: 59,217,708–59,279,205): 세포 분열 시 동원체판(kinetochore) 단백질이 결합하는 부위를 표시할 가능성이 있습니다.
- **DXZ4 거대위성(macrosatellite) 배열 내부의 뚜렷한 메틸화 띠**: X 염색체의 3차원 구조를 두 개의 큰 superdomain으로 나누는 반복 구간입니다.

![X 염색체의 PAR1, DXZ1 동원체, DXZ4 거대위성 구간의 메틸화 프로파일](../assets/figures/Miga2020-Nature-Figure3.png)

**그림 2-8. 완전한 X 염색체 전반의 메틸화 패턴.** Nanopore 시퀀싱으로 염색체 전체의 메틸화 패턴을 포착했습니다. (a) PAR1의 저메틸화 상태이며 확대 그림에서 비메틸화 염기(파란색)와 메틸화 염기(빨간색)를 구분해 보여 줍니다. (b) DXZ1 동원체 내부의 약 60 kb 저메틸화 영역이며 확대 구간은 약 93 kb에 걸쳐 있습니다. (c) 메틸화 영역에서 비메틸화 영역으로의 전환이 나타나는 DXZ4 거대위성 배열입니다. Source: Miga, K. H. et al. (2020). Telomere-to-telomere assembly of a complete human X chromosome. *Nature*, 585:79–84 ([DOI](https://doi.org/10.1038/s41586-020-2547-7)). License: CC BY 4.0.

동원체 내부의 저메틸화 영역은 특히 주목을 받았습니다. 연구진은 이 현상이 X 염색체에만 고유한지 아니면 동원체의 일반적인 특징인지 확인하기 위해 8번 염색체 동원체(D8Z2, 약 2.02 Mb)를 수작업으로 조립했고 거기에서도 **유사한 저메틸화 영역**을 발견했습니다. 이는 기능적 동원체를 표시하는 보존된 특징(conserved feature)일 가능성을 시사합니다.

### 파급 효과

2020년의 이 성과는 **인간 염색체 하나를 온전히 완성할 수 있음**을 증명했고 나머지 모든 염색체를 완성하는 데 쓰일 핵심 방법론을 확립했습니다.

1. 반복 구간 안의 희귀한 variant를 이정표 삼아 중첩시킨 **ultra-long read**(대체로 >100 kb)는 Mb 규모의 반복 서열도 조립할 수 있습니다.
2. **Marker-assisted polishing**은 대규모 tandem repeat를 정확히 조립하는 데 필수적입니다.
3. **서로 다른 측정 원리를 이용하는 독립적 검증 방법**(orthogonal validation methods: PFGE, ddPCR, 광학 지도화, HiFi read)으로 조립의 정확도를 독립적으로 검증할 수 있습니다.
4. **Nanopore 메틸화 판정**(methylation calling)은 반복성이 높은 영역에서도 효과적으로 작동합니다.

완전한 X 염색체는 인간 genome의 나머지를 마무리하는 든든한 토대가 되었습니다.

---

## T2T-CHM13의 새로운 발견(2022년)

X 염색체 완성의 성과를 발판으로 T2T 컨소시엄은 나머지 염색체들을 마저 완성해 전체 T2T-CHM13 genome을 구축했습니다. 이 genome assembly에는 이전 reference genome인 GRCh38에서 빠져 있거나 불완전했던 여러 유형의 영역이 포함되었습니다(**그림2-9**와 **그림2-10**).

![T2T-CHM13과 T2T-Y로 규명된 네 가지 유형의 복잡한 genome 영역](../assets/figures/ch02_fig09_t2t_revealed_regions.png)

**그림 2-9. T2T genome assembly가 밝혀낸 genome 영역.** T2T-CHM13과 T2T-Y는 이전에 누락되었거나 불완전했던 네 가지 주요 복잡한 genome 영역을 규명했습니다. (a) 동원체판 부착과 방추사에 의한 염색체 분리를 뒷받침하는 완전한 동원체 171 bp 알파 위성 배열(Y 염색체의 366 kb부터 X 염색체의 3.1 Mb까지), (b) 위치가 어긋난 서열 간 짝지음을 통해 structural variation(예: *AMY1*, FSHD)을 유발하는 분절 중복(전체 genome의 6.61%, 201.93 Mb; GRCh38에서는 5.00%; 서열 일치도 90–99%), (c) 인(nucleolus)의 리보솜에 쓰이는 rRNA를 코딩하는 45 kb rDNA 단위의 tandem array(CHM13에서 약 400 카피)를 지닌 acrocentric chromosome 다섯 개(13, 14, 15, 21, 22번 염색체; 총 66.1 Mb, 단완 간 서열 일치도 98.7%)의 완전한 단완(p arm), 그리고 (d) T2T-Y(HG002, 62.46 Mb)에서 DYZ1(HSat3)과 DYZ2(HSat1B) 위성 서열이 번갈아 나타나는 86개 블록으로 규명된 Y 염색체 이질염색질 영역 Yq12(GRCh38-Y에서는 >30 Mb 공백)입니다.

![T2T-CHM13 인간 genome assembly의 새로 추가된 영역과 ancestry track 이디오그램](../assets/figures/Nurk2022-biorxiv-Figure1.jpg)

**그림 2-10. T2T-CHM13 genome assembly 이디오그램(ideogram).** (A) 완전한 동원체와 다섯 개 acrocentric chromosome(13, 14, 15, 21, 22번)의 단완을 포함해 GRCh38 대비 T2T-CHM13에서 새로 추가된 영역(빨간색)을 표시한 염색체 이디오그램입니다. 각 염색체 위의 ancestry track(유전적 계통 정보 트랙)은 CHM13이 주로 유럽 유전적 계통(genetic ancestry, 집단의 유전적 배경)을 지님을 보여 줍니다. (B, C) 염색체별 및 서열 유형별 신규 염기 수입니다. (D) 역대 인간 reference genome 버전에 따른 누적 비공백 서열 길이입니다. Source: Nurk, S. et al. (2021). The complete sequence of a human genome. *bioRxiv* ([DOI](https://doi.org/10.1101/2021.05.26.445798)). License: CC BY 4.0.

T2T-CHM13은 이전에 빠져 있던 여러 핵심 영역을 완성했습니다(**그림2-10A**). 각 영역은 고유한 시퀀싱 난제를 안고 있었으며 세포 기능에서도 저마다 뚜렷한 역할을 담당합니다.

### 동원체 위성 배열

#### 구조와 개념

**동원체**(centromere)는 각 염색체에서 잘록하게 들어간 중심 부위로, **위성 배열**(satellite array)이라 불리는 반복성이 높은 DNA로 이루어집니다. 인간에서 가장 흔한 유형은 **알파 위성 DNA**로, 약 171 염기쌍의 짧은 서열이 수백에서 수천 번 연속적으로(in tandem) 반복됩니다.

#### 생물학적 역할

세포가 분열할 때 염색체는 양쪽으로 끌려가 딸세포에 균등하게 나뉘어야 합니다. 동원체는 방추사(spindle fiber)에 연결되어 염색체 분리를 수행하는 단백질 복합체인 **동원체판**(kinetochore)이 부착되는 자리 역할을 합니다.

동원체 기능이 잘못되면 염색체 분리 오류(chromosome missegregation)가 일어나 염색체 수가 비정상적인 상태인 **이수성**(aneuploidy)을 초래합니다. 이수성 배아는 대부분 생존하지 못하며 살아남은 세포의 이수성은 암이나 다운 증후군 같은 유전 질환과 연관됩니다.

#### T2T-CHM13의 발견

T2T-CHM13은 모든 동원체 영역을 완전히 시퀀싱해 사상 처음으로 전체 구조를 밝혀냈습니다. 각 동원체에는 고유한 특징이 있습니다.
- 활성 배열(active array)의 길이는 약 340 kb(21번 염색체)에서 4.8 Mb(18번 염색체)까지 다양합니다.
- 염색체마다 서로 다른 alpha satellite variant로 구성됩니다.
- 1, 5, 19번 염색체 같은 일부 동원체는 유사한 서열을 공유해 비교적 최근에 염색체 간 DNA 교환이 일어났음을 시사합니다.

### 분절 중복

#### 구조와 개념

**분절 중복**(segmental duplication)은 보통 수천에서 수백만 염기쌍에 이르는 거대한 DNA 서열이 90–99%의 서열 일치도(sequence identity)를 지닌 채 genome의 여러 위치에 반복해 나타나는 구간입니다.

#### 생물학적 역할

분절 중복은 **non-allelic homologous recombination**(NAHR, 서로 다른 genomic location에 존재하는 유사 서열 사이에서 일어나는 상동 재조합)을 통해 유전적 다양성과 진화를 이끕니다. 높은 서열 유사성(sequence similarity) 때문에 DNA 복제나 재조합 도중 위치가 어긋난 서열 간 짝지음이 일어나기 쉬우며 그 결과 중복(duplication), deletion, 재배열(rearrangement) 같은 **structural variant**가 만들어집니다.

일부 structural variant는 적응상 이점을 제공합니다. 침 속 아밀레이스를 코딩하는 *AMY1* 유전자의 **copy-number variation**(CNV, 특정 DNA 서열의 카피 수가 달라지는 변이)은 인류 집단별 식이 전분 섭취량과 상관관계를 보입니다.

그러나 structural variant는 질환의 원인이 되기도 합니다. 특정 중복은 근육이 약화되는 질환인 **안면견갑상완 근이영양증**(facioscapulohumeral muscular dystrophy, FSHD)을 비롯한 여러 유전 질환과 연관되어 있습니다.

#### T2T-CHM13의 발견

T2T-CHM13은 방대한 분절 중복 서열을 새로 추가하고 GRCh38에 있던 많은 오류를 바로잡았습니다. 완전한 조립 결과 전체 **genome의 약 6.61%**(201.93 Mb)가 분절 중복으로 이루어져 있음이 드러났으며 이는 GRCh38에서 제대로 식별할 수 있었던 5.00%보다 훨씬 큰 비중입니다. 여기에는 이전까지 불완전하거나 잘못 조립되어 있던 의학적으로 중요한 유전자 다수가 포함됩니다.

### Acrocentric chromosome의 단완

#### 구조와 개념

13, 14, 15, 21, 22번 염색체는 동원체가 한쪽 끝에 치우쳐 있어 짧은 p arm과 훨씬 긴 q arm을 이루는 **acrocentric chromosome**입니다.

이 단완에는 리보솜의 필수적인 구조 및 촉매 성분인 **리보솜 RNA**(ribosomal RNA, rRNA)를 코딩하는 유전자, 즉 **리보솜 DNA**(ribosomal DNA, rDNA)의 tandem array가 자리합니다. 각 rDNA 단위는 약 45,000 염기쌍 길이이며 수십에서 수백 번 반복됩니다.

#### 생물학적 역할

리보솜은 단백질 합성에 필수적입니다. Acrocentric chromosome의 rDNA 배열들은 한데 모여 리보솜이 조립되는 핵 내 구획인 **인**(nucleolus)을 형성합니다.

rDNA copy number는 개인마다 크게 다릅니다(CHM13에는 약 400개 카피가 있습니다). 이러한 변이가 단백질 합성 효율이나 성장, 노화, 암 감수성 같은 표현형(phenotype)에 영향을 미치는지는 현재도 연구가 진행 중입니다.

#### T2T-CHM13의 발견

T2T-CHM13은 다섯 개 acrocentric chromosome 모두의 단완을 사상 처음으로 온전히 밝혀냈으며 총 **66.1 Mb**에 이르는 신규 서열을 추가했습니다. 이 영역들은 비슷한 구조를 따릅니다. 텔로미어에서 동원체 방향으로 원위 반복 배열(distal repeat array), rDNA 배열, 그리고 다양한 위성 서열을 포함한 근위 반복 배열(proximal repeat array)이 차례로 놓입니다.

이 단완들은 약 **98.7%의 서열 일치도**를 공유하며 이는 염색체 간에 서열 교환이 빈번히 일어남을 시사합니다. 이러한 균질화(homogenization)는 간기(interphase) 동안 acrocentric chromosome들이 인 안에서 물리적으로 가까이 모여 있는 특성을 반영하는 것으로 보입니다.

---

## Y 염색체의 완성(2023년)

T2T-CHM13은 거대한 성과였지만 한 가지 제약이 있었습니다. CHM13은 46,XX 세포주이므로 Y 염색체가 없다는 점이었습니다. Y 염색체는 서로 역상보 관계에 있는 서열이 반대 방향으로 배열된 긴 palindrome(회문 구조), tandem repeat, 분절 중복 등 복잡한 반복 구조 때문에 시퀀싱하기 극도로 까다롭기로 악명이 높았습니다. 실제로 GRCh38에서는 Y 염색체의 절반 이상이 빠져 있었습니다.

2023년에 T2T 컨소시엄은 벤치마크(benchmark)용으로 널리 쓰이는 또 다른 genome인 HG002의 Y 염색체를 시퀀싱해 퍼즐의 마지막 조각을 맞췄습니다([Rhie et al. 2023, Nature](https://doi.org/10.1038/s41586-023-06457-y)). 그 결과물인 **T2T-Y** genome assembly는 공백 없이 62,460,029 염기쌍에 달하며 GRCh38-Y와 비교해 3,000만 염기쌍(30 million bp) 이상의 서열을 새로 더했습니다(**그림2-11a**).

![GRCh38-Y에 정렬한 인간 Y 염색체 T2T-Y genome assembly의 전체 구조 개요](../assets/figures/Rhie2022-biorxiv-Figure1.jpg)

**그림 2-11. 인간 Y 염색체의 완전한 구조.** 패널 (a)에서 T2T-Y를 GRCh38-Y에 정렬한 그림은 단백질 코딩 유전자군과 ampliconic gene(서열 유사성이 높은 다중 카피 영역에 존재하는 유전자) 군집의 위치, palindrome과 inverted repeat(역방향 반복 서열), 동원체와 위성 DNA의 세부 배열, 그리고 Y 염색체의 극심한 반복성을 보여 주는 서열 비교 dot plot을 함께 제시합니다. Source: Rhie, A. et al. (2022). The complete sequence of a human Y chromosome. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.12.01.518724)). License: CC0 1.0 (US Government work).

### Y 염색체의 특수성

Y 염색체는 남성 발달과 생식 능력에 핵심적인 유전자들을 지닙니다.

1. *SRY*: 남성의 성별 분화를 유도하는 핵심 조절 유전자입니다.

2. **Ampliconic gene**: 여러 카피로 존재하며 정자 생성에 중요한 역할을 합니다.
   - *TSPY*: Y 염색체에서 가장 큰 유전자군으로 HG002에는 **단백질 코딩 카피 45개**가 있습니다(GRCh38-Y에는 7개만 수록).
   - *DAZ*: 정자 생성에 관여하는 4개 카피입니다.
   - *RBMY*: 정자 형성(spermatogenesis)에 역시 필수적인 34개 카피입니다.

3. **AZF 영역**(무정자증 인자, Azoospermia Factors): AZFa, AZFb, AZFc 세 영역으로 이 구간에 deletion이 생기면 남성 불임을 일으킬 수 있습니다.

### Y 염색체 동원체

다른 염색체와 마찬가지로 Y 염색체에도 동원체가 있으며 T2T-Y는 그 고유한 특징을 밝혀냈습니다(**그림2-12b**).

![T2T-Y 동원체의 배열 구조와 저메틸화된 CENP-A 결합 영역](../assets/figures/Rhie2022-biorxiv-Figure1.jpg)

**그림 2-12. T2T-Y 동원체의 구조.** 패널 (b)에서 Y 염색체 동원체는 366 kb에 걸쳐 있으며 structural variant 3개를 지닌 DYZ3 알파 위성 배열로 이루어집니다. 주 배열 내부에는 전이 인자(transposable element)가 없고 CENP-A 단백질이 결합하는 두 개의 저메틸화 영역이 존재하며 서열 일치도 프로파일은 99.5–100%의 높은 반복 균질성(repeat homogeneity)을 보여 줍니다. Source: Rhie, A. et al. (2022). The complete sequence of a human Y chromosome. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.12.01.518724)). License: CC0 1.0 (US Government work).

Y 동원체는 366 kb 길이이며 매우 유사한 알파 위성 반복 서열로 구성됩니다. 흥미롭게도 T2T-Y 동원체에는 동원체판 단백질이 결합하는 **두 개의 뚜렷한 저메틸화 영역**이 나타나며 이러한 패턴은 일부 다른 염색체에서도 관찰됩니다.

### 이질염색질 영역(Yq12)

Y 염색체에서 가장 베일에 싸여 있던 부위는 장완의 거대한 이질염색질(heterochromatin) 영역인 Yq12입니다. GRCh38에서는 거의 통째로 빠져 30 Mb가 넘는 단일 gap으로 표시되어 있었습니다. T2T-Y는 마침내 그 내부를 밝혀냈습니다(**그림2-13d**). 두 가지 위성 서열군이 번갈아 배열된 **3,000만 염기쌍(30 million bp) 이상**의 블록으로 채워져 있었습니다.

- **DYZ1(HSat3)**: 80 kb에서 1,600 kb 크기(중앙값 370 kb)의 블록
- **DYZ2(HSat1B)**: 20 kb에서 1,200 kb 크기(중앙값 230 kb)의 블록

![Yq12의 형광 현미경 영상, DYZ1과 DYZ2 위성 DNA 블록의 교대 배열 지도, AluY 서열 구성](../assets/figures/Rhie2022-biorxiv-Figure1.jpg)

**그림 2-13. 베일을 벗은 Yq12 영역.** 패널 (d)는 Y 염색체의 형광 현미경 영상(fluorescence microscopy image)과 함께 DYZ2(HSat1B)와 DYZ1(HSat3)이 번갈아 나타나는 86개 대형 블록 지도를 보여 줍니다. 거의 모든 반복 단위가 consensus sequence와 >98% 일치하며 consensus sequence 프로파일은 DYZ2 안에 자리한 고대 AluY 조각을 강조합니다. Source: Rhie, A. et al. (2022). The complete sequence of a human Y chromosome. *bioRxiv* ([DOI](https://doi.org/10.1101/2022.12.01.518724)). License: CC0 1.0 (US Government work).

이 위성 블록들은 최근에 일어난 중복 사건의 흔적을 보여 줍니다. 어떤 중복은 최대 5 Mb에 달하며 여러 개의 DYZ1 및 DYZ2 블록을 함께 포함합니다. 흥미롭게도 HSat3은 여러 염색체에 널리 분포하는 반면 **HSat1B는 Y 염색체와 acrocentric chromosome 단완에만 거의 국한되어 존재합니다**.

---

## 핵심 요약: 복잡한 genome 영역

이전 선형 genome assembly들에 남아 있던 공백의 거의 전부는 네 가지 반복성이 높은 DNA 유형에서 비롯되었으며 각 영역은 고유한 생물학적 기능과 구조적 규모를 지닙니다(**표2-1**).

**표 2-1. T2T-CHM13과 T2T-Y genome assembly로 규명된 주요 복잡한 genome 영역.**

| **영역** | **구조와 개념** | **중요성** | **시퀀싱이 어려웠던 이유** | **T2T 기준 크기** |
|------------|----------------|-------------------|----------------------------------|-----------------|
| **동원체 위성 배열** | 염색체의 잘록한 중심부에 위치한 반복 DNA(171 bp 알파 위성 반복) | 세포 분열 시 단백질이 염색체를 양쪽으로 잡아당기는 손잡이 역할. 오류는 이수성, 암, 발달 장애를 유발할 수 있음 | 숏리드는 동일한 반복 서열을 구별할 수 없었음. 롱리드(20–100+ kb)가 마침내 규명 | 염색체마다 다름. Y 동원체는 366 kb, X 동원체는 3.1 Mb |
| **분절 중복** | 90–99%의 유사도를 지닌 채 genome 곳곳에 복사된 거대 DNA 덩어리(수천에서 수백만 bp) | Structural variant를 통해 유전적 다양성을 이끌며 형질(예: 전분 소화)에 영향을 주거나 질환(예: 근이영양증)을 유발할 수 있음 | 거의 동일한 서열은 숏리드로 서로 구별하기 어려웠음. 롱리드가 이를 구별해 실제 변이를 밝힘 | Genome의 6.61%(201.93 Mb), GRCh38에서는 5.00% |
| **Acrocentric chromosome의 단완** | 13, 14, 15, 21, 22번 염색체에 위치한 반복 rDNA 배열(45,000 bp 단위가 수십에서 수백 회 반복) | 리보솜용 rRNA를 코딩해 단백질 합성에 필수적이며 개인별 copy number가 다양함(CHM13에서 약 400 카피) | 숏리드로는 반복 배열을 구별할 수 없었음. 롱리드와 특화된 조립 알고리즘으로 전체 반복 copy의 구조를 규명함 | 다섯 염색체 전체 합계 66.1 Mb |
| **Y 염색체 이질염색질(Yq12)** | HSat1B/DYZ2와 HSat3/DYZ1 위성 반복이 번갈아 놓인 블록 | 기능은 아직 미상이나 최근 구조적 재배열의 흔적을 보이며 개인 간 변이가 큼 | 30 Mb가 넘는 극도로 긴 tandem repeat는 숏리드로 시퀀싱이 불가능했음 | 30 Mb 이상(GRCh38에서는 단일 공백) |

---

## 이 영역들이 중요한 이유

T2T 프로젝트 이전에는 동원체 위성 배열, 분절 중복, acrocentric chromosome 단완, Y 염색체 같은 구간이 시퀀싱 기술로 좀처럼 보이지 않았기 때문에 흔히 genome "암흑 물질(dark matter)"로 불렸습니다. 이 영역들은 GRCh37(hg19)이나 GRCh38(hg38) 같은 이전 reference genome에 거대한 공백으로 남아 있었습니다.

T2T 컨소시엄은 롱리드 시퀀싱 기술과 marker-assisted polishing 같은 혁신적 전산 기법을 활용해 마침내 이 영역들에 빛을 비추었습니다.

- **T2T X 염색체(2020년)**: 최초의 완전한 인간 염색체로 핵심 방법론 확립
- **T2T-CHM13(2022년)**: 상염색체(autosome) 22개와 X 염색체를 완성해 약 2억 염기쌍(200 million bp) 추가
- **T2T-Y(2023년)**: Y 염색체를 완성해 3,000만 염기쌍(30 million bp) 이상 추가

이 genome assembly들을 하나로 합쳐 **T2T-CHM13v2.0**(T2T-CHM13+Y라고도 함)이 만들어졌으며 이로써 24종 염색체 전체를 텔로미어에서 텔로미어까지 공백 없이 담은 최초의 완전한 인간 genome 서열이 완성되었습니다.

이러한 진전은 다음 분야의 이해를 한 단계 끌어올리고 있습니다.
- **염색체 기능**: 동원체가 정확한 세포 분열을 보장하는 방식
- **유전적 다양성**: 분절 중복과 structural variant가 개인 간 차이에 기여하는 방식
- **세포 내 분자 기구**: rDNA 배열이 단백질 합성을 뒷받침하는 방식과 이 배열의 변이가 건강에 미치는 영향
- **남성 생식력**: Y 염색체의 ampliconic gene이 작동하는 방식과 재배열이 불임을 일으키는 기전
- **진화**: 위성 서열이 염색체 사이에 퍼지는 과정과 Y 염색체가 시간에 따라 변화해 온 역사
- **후성유전학**(epigenetics): 동원체와 다른 복잡한 영역 전반에 메틸화 패턴이 조직되는 방식

이러한 통찰은 이미 대규모 연구에서 **variant calling**(유전적 차이의 검출)을 개선하고 질환 유발 mutation을 찾아 **정밀 의학**(precision medicine)을 뒷받침하며 반복 영역 전반의 메틸화 프로파일 분석(methylation profiling)을 정교화하고 **남성 불임**을 비롯한 Y 염색체 연관 질환 연구를 앞당기고 있습니다. T2T 컨소시엄은 PacBio HiFi 롱리드(약 20 kb), Oxford Nanopore ultra-long read(>100 kb), 고해상도 string graph, marker-assisted polishing을 조립 관점에서 사실상 반수체(functionally haploid)인 CHM13 세포주와 결합함으로써 GRCh38에서 접근하기 어려웠던 인간 genome의 약 8%에 해당하는 미조립 구간을 해결했습니다. X 염색체 동원체의 동원체판 단백질 결합과 관련된 약 60 kb 저메틸화 영역부터 66.1 Mb의 acrocentric chromosome 단완, 6.61%의 분절 중복, 그리고 *TSPY* 카피 45개를 품은 >30 Mb의 Yq12 이질염색질까지 모두 밝혀낸 것입니다.

그러나 롱리드와 그래프 알고리즘만으로는 일반적인 이배체 인간 genome 안에 들어 있는 Mb 규모의 tandem repeat를 풀어낼 수 없었습니다. 공백 없는 인간 genome assembly의 결정적 생물학적 열쇠가 바로 CHM13 세포주 자체였던 이유를 3장에서 깊이 살펴봅니다.

