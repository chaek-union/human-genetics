# 9장. 전달: 세대를 거쳐 이어지는 variant

모든 인간의 genome은 크게 다른 두 시간 척도에 걸친 전달의 살아 있는 기록입니다. 여러분이 지닌 거의 모든 variant는 멘델 분리(Mendelian segregation)와 감수분열 재조합(meiotic recombination)을 거쳐 수 세기 동안 조상에게서 온전히 내려왔지만 극소수인 genome당 수십 개에서 약 200개의 변화는 여러분을 형성한 정자, 난자 또는 초기 배아 세포에서 완전히 새롭게 생겨났습니다. 부모로부터 물려받은 allele과 새로 발생한 mutation을 구별하는 일은 가족 기반 임상 진단, 유전 상담(genetic counseling), 진화 유전체학(evolutionary genomics)의 토대입니다.

---

## Variant의 두 가지 기원

여러분이 수정으로 형성될 때 양쪽 부모로부터 절반씩 약 32억 염기쌍(3.2 billion bp)의 DNA를 물려받았습니다. 이 DNA 안에는 reference genome과 다른 약 400만–500만 개(4–5 million)의 variant가 들어 있습니다.

이 variant들은 어디에서 왔을까요?

**두 가지 기원**:

1. **유전된 variant**(>99.99%): 이미 부모의 genome에 존재하며 정자와 난자를 통해 전달되어 여러 세대에 걸쳐 집단 속을 이어 내려온 variant입니다.

2. **새로 발생한(*de novo*) variant**(<0.01%): 양쪽 부모에게는 없고 여러분에게서 처음 생겨난 완전히 새로운 mutation입니다.

이 구분을 이해하는 일은 유전학, 의학, 진화학에서 매우 중요합니다(**그림9-1**). 이 장에서는 두 기원을 모두 살펴봅니다.

![유전된 variant와 새로 발생한 de novo variant를 대조한 가족 가계도](../assets/figures/ch09_fig01_inherited_vs_denovo.png)

**그림 9-1. 인간 유전 변이의 두 기원인 유전된 variant와 *de novo* variant.** 가계도(pedigree) 기호는 어머니(원), 아버지(사각형), 해당 질환이 없는 자녀(흰색 마름모)를 나타냅니다. (a) 유전된 variant(전체 variant의 >99.99%, genome당 약 400만–500만 개, 4–5 million; 남색)는 부모에게 존재하며 멘델 분리를 통해 세대를 거쳐 전달됩니다. (b) *De novo* variant(<0.01%, genome당 약 50–200개; 산호색)는 배우자 형성(gametogenesis)이나 초기 배아 발달 과정에서 자녀에게 처음 발생해 양쪽 부모에게는 없으며 트리오 시퀀싱(trio sequencing)으로 찾아냅니다. 여기서 산호색은 시퀀싱 오류나 병원성(pathogenicity)이 아니라 새로 발생한 mutation을 강조한 표시입니다.

---

## 유전된 variant

### DNA 수준에서의 멘델 분리

상염색체의 일반적인 이배체 위치에서 여러분은 부모 각자에게서 염색체 copy를 하나씩 물려받았습니다. 이형접합(heterozygous) 위치(부모 한쪽이 서로 다른 두 allele을 가진 위치)에서는 둘 중 하나를 무작위로 받았습니다.

**예시(*CFTR* locus)**:

```
어머니: A/G (이형접합)             물려받는 allele: A 또는 G (각 50%)
아버지: G/G (동형접합, homozygous)  물려받는 allele: G (100%)

가능한 나의 genotype:
→ A/G (확률 50%)
→ G/G (확률 50%)
```

이것이 바로 DNA 서열에서 직접 관찰할 수 있는 **멘델 분리**입니다.

### 공통 조상 유래 일치(IBD)와 DNA 속 혈연관계

두 사람이 공통 조상의 DNA copy에서 유래한 DNA 단편을 물려받았다면 해당 구간은 **공통 조상 유래 일치**(identity by descent, IBD) 관계에 있습니다. IBD로 공유하는 genome의 기대 비율은 세대 거리에 따라 예측 가능하게 감소하며 가족 내 생물학적 관계를 드러냅니다(**표9-1**).

**표 9-1. 가족 관계에 따른 기대 공통 조상 유래 일치(IBD) 공유 비율.**

| 가족 관계 | 공유 IBD 비율 | 이유 |
|--------------|--------------|-----|
| 부모–자녀(유전적으로 1단계 친족) | 50% | 상염색체의 각 위치에서 부모에게서 염색체 copy 하나씩을 물려받습니다 |
| 형제자매(유전적으로 1단계 친족, 한국 촌수로 2촌) | ~50%(변동) | 부모의 두 염색체 중 하나를 각자 무작위로 물려받습니다 |
| 조부모–손자녀(유전적으로 2단계 친족) | ~25% | 두 세대에 걸쳐 50%씩 전달됩니다 |
| 사촌(유전적으로 3단계 친족, 한국 촌수로 4촌) | ~12.5% | 두 사촌은 공통 조부모 각각을 경유하는 네 번의 감수분열로 연결됩니다 |

**형제자매 간 공유 비율의 변동**:

각 위치에서 여러분과 형제자매는 부모의 염색체를 각자 무작위로 하나씩 물려받습니다.
- 25%: 양쪽 부모에게서 모두 같은 copy를 받습니다(완전 일치).
- 50%: 부모 중 한쪽에게서만 같은 copy를 받습니다(절반 일치).
- 25%: 양쪽 부모에게서 모두 다른 copy를 받습니다(불일치).

평균은 50% IBD이지만 실제 공유 비율은 달라지며(전형적 범위 45–55%) 이 양상은 멘델 분리와 함께 **그림9-2**에 나타나 있습니다.

![모계 및 부계 염색체의 멘델 분리와 형제자매 간 공통 조상 유래 일치 공유](../assets/figures/ch09_fig02_mendelian_segregation_ibd.png)

**그림 9-2. 멘델 분리와 공통 조상 유래 일치(IBD).** (a) 감수분열 동안 각 부모는 두 염색체 중 하나(`M1`/`M2` 모계, `P1`/`P2` 부계; 각 50%)를 무작위로 전달하여 확률이 같은 네 가지 조합(각 25%)을 만듭니다. *CFTR* locus(genome상의 특정 위치 또는 영역; `M1 = A`, `M2 = G`, `P1 = P2 = G`)에서 자녀는 `A/G`(50%) 또는 `G/G`(50%)를 물려받습니다. (b) 두 형제자매의 상염색체(autosomal) locus들을 비교하면 세 가지 IBD 상태가 나타납니다. 양쪽 부모 copy를 모두 공유하거나(`IBD = 2`, 25%), 모계 또는 부계 copy 하나만 공유하거나(`IBD = 1`, 합계 50%), 어느 copy도 공유하지 않습니다(`IBD = 0`, 25%). Genome 전체에서 형제자매는 평균 50% IBD를 공유합니다(전형적 범위 45–55%).

### 세대 간 서열을 섞는 재조합

염색체는 온전한 한 덩어리로 전달되지 않습니다. 감수분열 동안 **재조합**(교차, crossing over)이 일어나 전달되기 전에 부모의 두 염색체 사이에서 단편을 교환합니다.

**결과**: 어머니의 1번 염색체는 다음과 같은 모자이크가 됩니다.

```
위치 1–50 Mb:    외할머니 유래
위치 50–200 Mb:  외할아버지 유래
위치 200–250 Mb: 외할머니 유래
```

**영향**(**그림9-3**):
- 새로운 allele 조합을 만듭니다.
- 형제자매 간의 다양성을 설명합니다.
- 세대당 염색체 하나당 약 1–2회의 교차가 일어납니다.

![외조부모로부터 세 절편 모자이크 1번 염색체를 만드는 감수분열 재조합](../assets/figures/ch09_fig03_recombination_mosaic.png)

**그림 9-3. 모자이크 염색체를 만드는 재조합.** 어머니가 자신의 부모(자녀의 외할머니 남색, 외할아버지 호박색)로부터 물려받은 두 상동염색체(homologous chromosomes) 사이에서 50 Mb와 200 Mb 위치에 두 번의 감수분열 교차가 일어나는 1번 염색체(0–250 Mb)의 예시입니다. 전달되는 1번 염색체는 세 구간으로 이루어진 모자이크입니다(0–50 Mb 외할머니, 50–200 Mb 외할아버지, 200–250 Mb 외할머니). 인간 염색체에서는 세대당 염색체 하나당 평균 약 1–2회의 교차가 일어나 새로운 allele 조합과 형제자매 다양성을 만듭니다.

<iframe src="../assets/animations/grandparent-mosaic.html" title="재조합이 두 조부모의 서열을 하나의 염색체로 섞는 방식과 두 형제자매의 비교" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![재조합이 두 조부모의 서열을 하나의 염색체로 섞는 방식과 두 형제자매의 비교](../assets/animations/grandparent-mosaic.png)

</iframe>

이 애니메이션은 위의 예시를 그대로 따라갑니다. 난자를 만드는 세포에서 어머니의 1번 염색체 두 copy가 복제되고 쌍을 이룬 뒤 50 Mb와 200 Mb 위치에서 구간을 교환합니다. 그 결과 만들어진 네 개의 염색분체(chromatid) 중 단 하나만 난자로 들어갑니다. 다음 난자도 같은 과정을 거치지만 다른 위치에서 교차가 일어나므로 둘째 자녀는 서로 다른 조합을 물려받습니다. 두 자녀의 염색체를 나란히 놓아 보면 둘 다 같은 조부모에게서 DNA를 물려받은 구간이 드러납니다. 바로 그 구간이 공통 조상 유래 일치(IBD) 영역입니다.

### 흔한 유전된 variant와 드문 유전된 variant의 비교

유전된 variant는 여러 대륙의 집단에 걸쳐 공유되는 오래된 다형성(polymorphism)부터 최근 수 세기 안에 생겨난 특정 가계에만 존재하는 allele(private family allele)에 이르기까지 넓은 스펙트럼을 이루며 매우 다른 진화적 역사와 임상적 역할을 지닙니다(**표9-2**).

**표 9-2. 흔한 유전된 variant와 드문 유전된 variant의 비교.**

| 특성 | Common variant(>1%) | Rare variant(<1%) |
|---------|---------------------|-------------------|
| **기원 시기** | 오랜 기원(수천–수백만 년) | 최근 기원(수백–수천 년) |
| **자연선택** | 자연선택을 거쳐 집단에 남아 있으며 대체로 benign | 해로울 수 있으나 아직 제거되지 않은 상태 |
| **임상적 의의** | 복합 형질(complex trait)의 위험 인자 | 흔히 멘델 질환(Mendelian disease)의 원인 |
| **예시** | *APOE* ε4(빈도 약 15%, 알츠하이머병 위험) | 특정 가계에만 존재하는 *BRCA1* nonsense mutation |

---

## *De novo* variant

### 개념과 발생 위치

*De novo* **variant**는 자녀에게서 처음 확인되는 mutation으로 양쪽 부모의 constitutional genome(수정 시 확립되어 일반적으로 여러 조직에 공유되는 genome)에는 존재하지 않습니다.

**발생 시점**:
- **대부분 배우자 형성 과정**: 정자 또는 난자가 형성되는 동안 발생합니다.
- **때로는 수정 후(postzygotic)**: 초기 배아 세포 분열 과정에서 일어나 자녀의 세포 중 일부만 mutation을 지니는 **수정 후 모자이크 현상**(postzygotic mosaicism)을 만듭니다.

**개수**: 시퀀싱 기술과 집계 범위에 따라 1인당 약 50–200개입니다.

<iframe src="../assets/animations/mosaic-embryo.html" title="정자와 함께 들어온 mutation과 수정 후 발생한 mutation을 지니는 세포의 차이" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![정자와 함께 들어온 mutation과 수정 후 발생한 mutation을 지니는 세포의 차이](../assets/animations/mosaic-embryo.png)

</iframe>

이 애니메이션은 두 가지 기원을 비교합니다. 정자에 이미 들어 있던 mutation은 배아의 모든 세포로 복제되므로 자녀의 시퀀싱 read 중 약 절반이 이를 지닙니다. 4세포기(four-cell stage)의 세포 하나에서 발생한 mutation은 그 세포의 자손에게만 전달됩니다. 네 세포가 신체에 똑같이 기여한다면 전체 세포의 4분의 1이 두 염색체 copy 중 하나에 mutation을 지니게 되며 read 여덟 개당 약 하나에서 이 mutation이 관찰됩니다.

### *De novo* variant의 중요성

**1. 새로운 유전 변이의 원천**  
모든 유전적 다양성은 *de novo* mutation에서 시작되었습니다. 말 그대로 현재 진행 중인 진화입니다.

**2. 유전 질환의 원인**  
여러 중증 발달 장애를 일으킵니다.
- 자폐(신경발달 관련 유전자에서 발생한 *de novo* mutation이 원인이 되는 사례가 있음)
- 연골무형성증(환자의 약 80%가 *de novo* variant를 지니며 부모의 키는 평균 범위)
- 조현병(아버지의 연령이 높을수록 위험 증가)

**3. DNA 복제 생물학의 규명**  
Mutation이 어디서 언제 발생하는지 연구하면 DNA 복제 오류와 복구 기전(repair mechanism)을 이해할 수 있습니다.

---

## Paternal age effect

수태 시 아버지의 나이(paternal age)는 자녀의 germline(정자와 난자로 이어지는 생식세포 계열) *de novo* mutation 수를 결정하는 가장 강력한 단일 생물학적 요인이며 이 현상을 **paternal age effect**라고 부릅니다.

### 생물학적 배경

모계와 부계의 mutation load(mutation 수)가 비대칭적인 이유는 난자형성(oogenesis)과 정자형성(spermatogenesis)의 생식세포 계열 세포 분열 이력이 뚜렷하게 다르기 때문입니다(**표9-3**).

**표 9-3. 인간 난자형성과 정자형성의 생식세포 계열 세포 분열 양상.**

| 여성(난자형성) | 남성(정자형성) |
|-------------------|----------------------|
| 일차 난모세포(oocyte)가 모두 출생 전에 형성됩니다 | 사춘기부터 정자 생성이 시작됩니다 |
| 배란 때까지 감수분열이 멈춰 있습니다 | 평생 지속적으로 생성됩니다 |
| 전체 약 23회 세포 분열 | 약 16일마다 세포 분열 |
| **연령 효과가 매우 작습니다** | **강한 연령 의존적 효과가 나타납니다** |

**분열 횟수 계산**:
- 아버지 나이 20세: 정자 형성에 이르기까지 생식세포 계열에서 약 150회의 세포 분열
- 아버지 나이 30세: 약 380회 분열
- 아버지 나이 40세: 약 610회 분열
- 아버지 나이 50세: 약 840회 분열

세포 분열이 한 번 일어날 때마다 복제 오류가 생길 기회가 만들어지며 이로 인해 부계와 모계 사이에 뚜렷한 mutation 축적 차이가 나타납니다(**그림9-4**).

![부모 연령에 따른 생식세포 계열 세포 분열 횟수와 부계 및 모계 de novo mutation 축적](../assets/figures/ch09_fig04_paternal_age_effect.png)

**그림 9-4. *De novo* mutation 축적을 이끄는 paternal age effect.** (a) 사춘기 이후 지속적인 정자형성은 나이에 따라 생식세포 계열의 세포 분열을 계속 누적하는 반면(호박색) 난자형성은 출생 전 고정된 약 23회 분열을 마친 뒤 배란 때까지 난모세포가 정지 상태로 유지됩니다(남색). (b) Jónsson et al. (2017; 1,548개 trio, 약 80% 부계 유래)에 근거한 부모 나이 20세 이후 추가 *de novo* mutation 축적 양상입니다. Paternal age는 강한 증가를 이끌며(+1.51 mutation/년, 95% 신뢰구간(confidence interval, CI) 1.45–1.57) maternal age는 더 약하지만 유의한 영향을 미칩니다(+0.37 mutation/년, 95% CI 0.32–0.43). 음영 영역은 20세를 기준점으로 하여 연령 효과 추정치의 95% 신뢰구간을 반영한 범위를 나타냅니다.

<iframe src="../assets/animations/parental-age.html" title="부모 나이 20세에서 40세 사이에 정자와 난자에 새 mutation이 쌓이는 과정" loading="lazy" style="display:block;width:100%;height:580px;margin:1.5em 0 1em;border:0">

![부모 나이 20세에서 40세 사이에 정자와 난자에 새 mutation이 쌓이는 과정](../assets/animations/parental-age.png)

</iframe>

이 애니메이션은 20세 이후에 추가되는 mutation 수를 셉니다. 정원줄기세포(spermatogonial stem cell)가 분열할 때마다 딸세포 하나는 정자로 분화하고 다른 하나는 줄기세포로 남습니다. 따라서 줄기세포에 남은 복제 오류는 이후 만들어지는 모든 정자에 전달되며 그 위에 새로운 오류가 계속 쌓입니다. 난모세포는 분열하지 않고 대기하므로 mutation이 훨씬 느리게 늘어납니다. 이 속도는 다음 절에서 설명할 Jónsson et al. (2017)이 보고한 값으로 아버지 나이 1년당 1.51개, 어머니 나이 1년당 0.37개의 mutation이 추가됩니다.

---

## 효과의 정량화: 아이슬란드 trio에서 롱리드 기반 가계 연구까지

### Kong et al. (2012): 78개 trio의 직접 계수

아이슬란드 78가족을 대상으로 mutation을 직접 센 연구는 인간 mutation rate에 관한 핵심 통찰을 제시했습니다([Kong et al. 2012, Nature](https://doi.org/10.1038/nature11396)).

**핵심 결과**:

1. **Mutation rate**: 세대당 염기당 1.20 × 10⁻⁸
   - 자녀 1인당 약 63개의 *de novo* SNV에 해당합니다(아버지 나이 약 30세 기준).

2. **Paternal age effect**: 아버지 나이 1년당 mutation +2개
   ```
   아버지 나이 20세: 약 44개의 mutation
   아버지 나이 30세: 약 64개의 mutation
   아버지 나이 40세: 약 84개의 mutation
   아버지 나이 50세: 약 104개의 mutation
   ```

3. **부계와 모계 유래 비율(parent-of-origin ratio)**: 4:1(아버지:어머니)
   - 아버지: 약 55.4개의 mutation
   - 어머니: 약 14.2개의 mutation(이 연구에서는 연령과 무관해 보였습니다)

4. **Mutation 스펙트럼(mutation spectrum)**:
   - CpG 부위: 비-CpG 부위보다 18× 높은 transition rate(전이율)
   - Transition(전이, A → G, C → T): 67.8%
   - Transversion(전환): 32.2%

5. **질환 연관성**:
   - 조현병 위험이 paternal age와 함께 증가(p = 2 × 10⁻⁵)
   - 자폐 위험이 paternal age와 함께 증가(비가족성 사례(non-familial cases), p = 5.4 × 10⁻⁴)

### Jónsson et al. (2017): 1,548가족으로 확장한 분석

같은 아이슬란드 연구진이 수행한 더 포괄적인 연구에서는 **1,548개의 부모–자녀 trio**(Kong et al. 2012보다 20배 큰 규모)를 분석해 108,778개의 *de novo* mutation을 확인했습니다([Jónsson et al. 2017, Nature](https://doi.org/10.1038/nature24018)). 이 대규모 데이터셋은 paternal age effect를 확증하고 모계 기여에 관한 중요한 새 사실을 밝혀냈습니다.

**갱신된 결과**:

1. **부계 mutation**: 아버지 나이 1년당 +1.51개(95% 신뢰구간 1.45–1.57)
   - Kong et al. (2012)의 연간 +2개 추정치는 부계와 모계 mutation을 합쳐 센 값이었습니다. 이 연구에서도 부계와 모계 효과를 더하면 비슷한 수준인 연간 1.88개가 됩니다.

2. **모계 mutation**: 어머니 나이 1년당 +0.37개(95% 신뢰구간 0.32–0.43)
   - **중요한 발견**: Maternal age effect도 실제로 존재하지만 부계 효과보다 약 4× 약합니다.
   - Kong et al. (2012)에서는 모계 mutation이 연령과 무관하다고 보고했지만 이 대규모 연구는 작지만 유의한 maternal age effect를 드러냈습니다.

3. **Maternal age에 따른 mutation 스펙트럼 변화(전체 중 해당 유형 비율의 변화)**:
   - CpG > TpG mutation: 모계 연령 1년당 0.26% 감소
   - C > G mutation: 모계 연령 1년당 0.33% 증가
   - 이러한 스펙트럼 변화는 genome 전반에서 균일하지 않습니다.

4. **영역별 mutation rate 차이**:
   - 8번 염색체 단완(8p)의 20 Mb 영역에서는 **모계 C > G mutation rate가 최대 50배 높게** 나타납니다.
   - 2p, 7p, 9p, 16p, 16q에서도 유사한 C > G mutation enrichment(배경 수준보다 높은 빈도로 관찰되는 현상)가 관찰되었습니다.
   - 이러한 영역 패턴은 특정 유전자에 국한되지 않고 염색체 영역 전체에 영향을 미칩니다.

5. **부계와 모계 유래 비율**: 약 80% 부계(4:1 비율로 Kong et al. 2012와 일치)

**그림9-4b**는 이러한 부계와 모계의 연령 기울기를 요약하며 전체 mutation과 유형별 부계 대 모계 연령 효과의 시각적 비교는 원논문에서 확인할 수 있습니다([Jónsson et al. 2017, Nature](https://doi.org/10.1038/nature24018), 그림 1e와 2c).

**핵심 시사점**:

Maternal age effect와 영역별 mutation hotspot의 발견은 인간 mutation에 대한 우리의 이해를 근본적으로 바꾸어 놓았습니다. 정자형성의 지속적인 세포 분열 때문에 paternal age가 여전히 지배적인 요인이지만 maternal age 역시 특정 mutation 유형과 특정 genome 영역에서 기여합니다. 특정 영역에서의 C > G mutation enrichment는 노화하는 난모세포에서 이중 가닥 절단 복구(double-strand break repair) 기전과 관련되었을 가능성이 있는 독특한 mutation 발생 과정을 시사합니다.

### Porubsky et al. (2025): 롱리드 혁명

기존 숏리드 trio 연구는 비반복적인 고유 DNA 서열에서만 *de novo* 변이를 정확하게 측정할 수 있었습니다. 28명으로 구성된 4세대 **CEPH 1463** 가계를 대상으로 PacBio HiFi, Oxford Nanopore ultra-long read(100 kb를 넘는 매우 긴 DNA 서열을 포함하는 read), Strand-seq, Illumina, Element AVITI의 다섯 가지 상호 보완적 플랫폼을 활용하여 haplotype별 near-T2T 수준의 phased assembly(두 상동염색체의 haplotype을 구분하여 조립한 genome 서열)를 구축한 획기적인 가계 연구는 진정염색질(euchromatin)뿐 아니라 기존에 접근할 수 없었던 반복 서열까지 아울러 *de novo* mutation을 최초로 포괄적으로 집계했습니다([Porubsky et al. 2025, Nature](https://doi.org/10.1038/s41586-025-08922-2)).

반복 서열 영역까지 포함하면 각 전달 과정마다 자녀는 *de novo* mutation을 **총 98–206개** 지녔습니다(**그림9-5**).

- 비반복 서열에서 세대당 **74.5개의 *de novo* SNV**와 **7.4개의 비반복 서열에서 발생한 indel**
- 세대당 **65.3개의 tandem repeat indel 및 structural variant**(전체 SNV burden과 거의 맞먹으며 숏리드 시퀀싱에서는 대부분 포착되지 않았고 이 단일 가계 안에서 mutation이 반복적으로 발생한 32개 locus를 포함합니다)
- 위성 반복 서열(satellite repeat) 내 세대당 **4.4개의 동원체(centromere) *de novo* mutation**과 아버지에서 아들로 Y 염색체가 전달될 때마다 평균 **12.4개의 mutation event**

Germline mutation에서는 paternal age가 이끄는 **75–81%의 부계 기여**가 확인되었습니다. 반면 상염색체 *de novo* SNV의 **16%**(745개 중 119개)는 수정 후 발생한 **postzygotic mosaic** mutation으로 나타났으며 더 낮은 allele balance(해당 위치를 덮는 전체 read 중 variant allele을 지지하는 read의 비율, <0.25)를 보이고 부계와 모계 유래 편향도 없으며 **paternal age effect도 나타나지 않았습니다**(**그림9-5b–c**). 마찬가지로 주목할 점은 이 가계에서 검출된 27개의 진정염색질 *de novo* structural variant 중 어느 것도 감수분열 교차 위치와 겹치지 않았다는 사실입니다. 이는 새로운 진정염색질 구조 재배열(structural rearrangement)이 고전적인 감수분열 교차 밖에서 자주 발생한다는 점을 보여 줍니다(13장에서 더 자세히 다룹니다).

![CEPH 1463 가계의 de novo variant 개수, allele balance, 부모 연령 효과, 영역별 mutation rate](../assets/figures/Porubsky2025-Nature-Figure2.png)

**그림 9-5. CEPH 1463 가계에서 확인된 유형별, genome 영역별 *de novo* variant.** (a) G2 부모와 G3 자녀에서 관찰된 germline *de novo* SNV, 수정 후 발생한 SNV, insertion(<50 bp), deletion(<50 bp), tandem repeat mutation의 수입니다. (b) 시퀀싱 플랫폼 간 allele balance 비교입니다. Germline SNV는 0.50 부근에 모이는 반면 수정 후 발생한 SNV는 더 낮은 allele balance(<0.25)를 보입니다. (c) Maternal age와 비교했을 때 germline *de novo* SNV에서는 강한 paternal age effect가 나타나지만 수정 후 발생한 SNV에서는 나타나지 않습니다. (d) Genome 영역별 추정 *de novo* SNV mutation rate를 나타낸 결과이며 분절 중복(segmental duplication), 동원체 및 Y 염색체 등의 반복 영역에서 *de novo* SNV mutation rate가 유의하게 높음을 보여 줍니다. Source: Porubsky, D. et al. (2025). Human *de novo* mutation rates from a four-generation pedigree reference. *Nature* ([DOI](https://doi.org/10.1038/s41586-025-08922-2)). License: CC BY 4.0.

### Lin et al. (2026): Acrocentric chromosome 단완의 높은 mutation rate

같은 CEPH 1463 가계의 phased assembly를 인간 acrocentric chromosome(동원체가 한쪽 끝에 가까이 위치하여 짧은 p arm을 갖는 염색체) 다섯 개(13, 14, 15, 21, 22번 염색체)의 단완(short arm, p arm)까지 확장하자 영역 간 격차는 한층 더 뚜렷하게 드러났습니다([Lin et al. 2026, Cell](https://doi.org/10.1016/j.cell.2026.05.035)). 리보솜 DNA 배열과 공유 분절 중복으로 가득한 acrocentric chromosome의 단완은 상염색체 진정염색질보다 약 **10배 높은 mutation rate**로 *de novo* SNV를 축적했습니다. 동시에 이들 단완에서는 일반적인 allelic recombination(상동염색체의 서로 대응하는 locus 사이의 재조합)의 발생 빈도가 낮았습니다(depletion). 반면 연구진은 공유된 630 kb 분절 중복 영역을 통해 13번과 21번 염색체 사이에 서열을 교환하는 이소성(ectopic) non-allelic homologous recombination(NAHR) 사건을 직접 관찰했습니다. CEPH 1463 연구들을 종합하면 인간 germline mutation rate는 단일한 상수가 아닙니다. Tandem repeat, 동원체, Y 염색체, acrocentric chromosome의 단완 같은 반복 영역은 비반복 단백질 코딩 genome보다 훨씬 빠르게 진화합니다.

---

## 임상적 시사점

### 유전 상담에서의 의미

아이슬란드 trio 코호트 결과를 보면 수태 시 아버지의 나이가 많아질수록 전달되는 *de novo* mutation의 기준 개수가 꾸준히 증가합니다(**표9-4**).

**표 9-4. 수태 시 paternal age에 따른 대략적인 *de novo* SNV burden.**

| 아버지의 나이 | 예상 mutation 수 증가 |
|--------------|----------------|
| 20 | 기준 mutation 수(약 44개의 mutation) |
| 30 | +20개의 mutation(약 45% 증가) |
| 40 | +40개의 mutation(약 90% 증가) |
| 50 | +60개의 mutation(약 140% 증가) |

**대부분의 mutation은 무해**하지만 특정 질환에서는 발병 위험이 높아집니다.

### 임상 진단에서의 활용

**부모에게는 없는 질환이 자녀에게 나타난 경우**:

**1. 새로 발생한 mutation 탐색**(*de novo* mutation, **그림9-1**):
- 가족 trio(질환이 있는 자녀와 양쪽 부모)를 시퀀싱합니다.
- 자녀에게는 있지만 양쪽 부모에게는 없는 variant를 찾아냅니다.
- 질환 관련 유전자에서 발생한 loss-of-function(LoF) 또는 단백질 기능에 해로운 missense variant(damaging missense variant)를 우선순위에 둡니다.
- 후보를 검증하고 낮은 비율의 parental mosaicism이 있는지 확인합니다.

**2. 시퀀싱 기술 고려**:
- 숏리드(Illumina): 반복 영역을 놓칩니다.
- 롱리드: 동원체와 tandem repeat를 포함해 포괄적으로 검출합니다.

**3. 모자이크 현상 확인**:
- 낮은 비율의 parental mosaicism이 겉보기에 *de novo*인 variant를 설명할 수 있습니다.
- 다음 자녀에서도 동일한 유전 질환이 발생할 위험(recurrence risk)을 평가하고 상담하는 데 중요합니다.

---

## Trio 접근법을 통한 *de novo* variant 규명

새로 발생한 mutation을 유전된 변이와 분리하는 표준 임상 방법은 질환이 있는 자녀(proband, 가계에서 최초로 질환 진단을 받은 대상자)와 두 생물학적 부모를 함께 시퀀싱하는 **trio sequencing**입니다.

### Trio sequencing 전략

1. **시퀀싱**: Proband, 어머니, 아버지에 대해 동일한 조건의 exome 또는 genome read를 생성합니다.
2. **비교**: 자녀에서 검출된(calling된) 모든 variant를 양쪽 부모의 같은 좌표에서 관찰된 read와 대조합니다.
3. **후보 선별**: 자녀에게 존재하고 양쪽 부모에게는 없으며 **표9-5**의 품질 관리(quality control, QC) 기준을 통과한 *de novo* variant 후보를 남깁니다(아래 애니메이션 참조).

### 품질 관리 단계

시퀀싱 오류, alignment artifact(정렬 과정에서 발생한 기술적 오류), 낮은 비율의 parental mosaicism 모두 진짜 *de novo* mutation처럼 보일 수 있으므로 분석 파이프라인은 세 가족 구성원 모두에 걸쳐 엄격한 read 수준 필터를 적용합니다(**표9-5**).

**표 9-5. Trio sequencing에서 *de novo* variant를 찾기 위한 표준 품질 관리 필터.**

| 필터 | 목적 | 일반적 기준값 |
|--------|---------|------------------|
| Read depth | 신뢰도 높은 variant calling 보장 | >20× coverage |
| Allele balance | 이형접합 genotype에서 기대되는 allele balance 확인 | Variant allele을 지지하는 read의 비율 30–70% |
| Mapping quality | 잘못 정렬된 read 배제 | MAPQ >30 |
| 부모에서 variant 미검출 확인 | 유전되지 않았음을 확인(일반적 엄격 기준) | 부모에서 variant read 0개 |
| 검증 | 생어 시퀀싱(Sanger sequencing) 또는 PCR로 확인 | 임상적으로 중요한 variant 대상 |

**위양성(false-positive)의 원인**:
- 시퀀싱 오류(특히 낮은 coverage에서)
- Parental mosaicism(부모의 일부 세포에 mutation 존재)
- 복잡한 영역에서 reference genome에 대한 부정확한 read alignment

<iframe src="../assets/animations/trio-de-novo.html" title="자녀와 양쪽 부모의 read로 de novo variant를 유전된 variant 및 오류와 구분하는 과정" loading="lazy" style="display:block;width:100%;height:600px;margin:1.5em 0 1em;border:0">

![자녀와 양쪽 부모의 read로 de novo variant를 유전된 variant 및 오류와 구분하는 과정](../assets/animations/trio-de-novo.png)

</iframe>

이 애니메이션은 자녀가 새로운 염기를 지닌 것처럼 보이는 네 위치에 이러한 필터를 적용합니다. 첫 번째 variant는 어머니에게도 존재하지만 어머니의 처음 몇 개 read가 우연히 이를 놓쳤을 뿐이며 이것이 read depth가 중요한 이유입니다. 두 번째는 단 하나의 read에만 나타나며 시퀀싱 오류입니다. 세 번째는 아버지의 read 중 작은 비율에서 나타나므로 아버지가 모자이크 상태이며 이를 다시 자녀에게 물려줄 수 있습니다. 오직 네 번째 variant만 자녀의 read 중 약 절반에서 보이고 양쪽 부모의 read에서는 전혀 보이지 않습니다.

---

## 진화적 관점

### 진화의 원동력으로서의 mutation

**단기(세대당)**:
- 1인당 약 50–200개의 새로운 mutation이 발생합니다.
- 대부분은 중립적이거나 약간 해롭습니다.
- 드물게 유리한 mutation이 생깁니다.

**장기(수천 년에 걸쳐)**:
- 유리한 mutation은 빈도가 높아집니다(양성 선택, positive selection).
- 해로운 mutation은 빈도가 낮아집니다(음성 선택, negative selection).
- 중립적 mutation의 allele 빈도는 유전적 부동(genetic drift)에 의해 무작위로 변합니다.

**오늘날의 다형성 = 과거의 *de novo* mutation**

집단을 구분하는 흔한 SNP도 모두 수천 년 전 어느 개인에게서 생긴 *de novo* mutation이었습니다.

### 집단 수준의 영향

**평균 paternal age가 높아질 때**:

```
1900년대 아이슬란드: 아버지 평균 나이 = 34.9세
1980년대 아이슬란드: 아버지 평균 나이 = 27.9세
2010년대 아이슬란드: 아버지 평균 나이 = 33.0세
```

**결과**: 집단 전체의 mutation rate는 인구통계 변화에 따라 변동합니다.

**논쟁**: 출산 연령이 늦어지면 질병 부담(disease burden)이 커질까요?
- 찬성 측: 더 많은 mutation → 더 많은 유전 질환
- 반대 측: 대부분의 mutation은 무해하며 현대 의학이 이를 보완합니다.

---

## 유전된 variant와 *de novo* variant의 비교

유전된 allele은 이미 이전 세대의 자연선택을 거친 반면 *de novo* mutation은 여과되지 않은 채 현재 세대에 나타나므로 두 유형은 개수, 검출 전략, 임상 해석에서 뚜렷한 차이를 보입니다(**표9-6**).

**표 9-6. 유전된 variant와 *de novo* variant의 대조적 특성.**

| 특성 | 유전된 variant | *De novo* variant |
|---------|-------------------|------------------|
| **Genome당 개수** | Genome당 약 400만–500만 개(4–5 million) | Genome당 약 50–200개 |
| **기원** | 부모의 genome | 생식 과정의 새로운 mutation |
| **기원 시기** | 오랜 기원 가능(수백만 년) | 현재 세대의 새로운 발생 |
| **검출** | 표준 variant calling | Trio sequencing(표준 확인 방법) |
| **유전 양상** | 멘델 분리를 따릅니다 | 유전되지 않습니다(부모에서 미검출) |
| **임상적 의의** | 흔한 경우 → 복합 형질, 드문 경우 → 멘델 질환 | 중증 발달 장애, 우성 *de novo* 질환 |
| **자연선택** | 이미 선택으로 여과된 상태 | 아직 선택을 거치지 않은 상태 |

---

## 개별 mutation을 넘어선 진화적 관점

지금까지 개인의 *de novo* variant에 초점을 맞추었지만 이러한 mutation은 진화의 원재료이기도 합니다. 긴 시간 척도에 걸쳐 개별 mutation이 축적되면 종 간 차이를 만들고 나아가 완전히 새로운 유전자까지 탄생시킵니다.

### 개인에서 종까지 이어지는 시간 척도

동일한 mutation 발생 과정이 개인, 집단, 종, 그리고 깊은 진화 시간 척도에 걸쳐 연속적으로 작동합니다(**표9-7**).

**표 9-7. 개인, 집단, 종 및 신규 유전자 기원의 시간 척도에 따른 유전 변이.**

| 척도 | 시간 범위 | 예시 |
|-------|-----------|---------|
| 개인 | 현재 세대 | 개인의 약 50–200개 *de novo* variant |
| 집단 | 100–10,000세대 | ABO 혈액형, 유당 내성 |
| 종 | 100,000세대 이상 | 인간–침팬지 간 고정된 서열 차이(fixed differences, 약 3,500만 개, 35 million SNV) |
| 신규 유전자 | 100만–1,000만 년(1–10 million years) | 유전자 중복(gene duplication), *de novo* gene birth |

### 장기 진화를 이끄는 세 가지 기전

**1. Point mutation의 축적**

개인의 *de novo* variant를 만드는 바로 그 복제 오류가 수백만 년에 걸쳐 축적되면서 종 간 유전적 차이가 형성되고 종 분화에 기여합니다([Montañés et al. 2023, Molecular Biology and Evolution](https://doi.org/10.1093/molbev/msad098)). 인간과 침팬지는 약 3,500만 개(35 million)의 단일 염기 차이를 보이며 그 하나하나가 어느 조상에게서 *de novo* mutation으로 시작되었습니다.

**2. 새로운 기능을 만드는 유전자 중복**

유전자는 부등 교차(unequal crossing over)나 역전이(retrotransposition)로 중복될 수 있습니다. 대개 중복된 유전자 카피는 기능을 잃지만 드물게 진화 과정에서 새로운 기능을 획득합니다. 고전적인 예가 글로빈 유전자군(미오글로빈, α-글로빈, β-글로빈, 태아 γ-글로빈)이며 이들은 모두 단일 조상 유전자의 오래된 중복에서 기원했습니다. 각 중복은 기능적 전문화를 가능하게 하여 태아 헤모글로빈은 태반 전달에 적합한 더 높은 산소 친화도를 지니고 성인 헤모글로빈은 조직으로의 산소 전달을 최적화합니다.

**3. 비코딩 DNA에서의 *de novo* gene birth**

이전에는 비코딩 DNA(non-coding DNA)였던 영역에서 완전히 새로운 유전자가 출현할 수도 있습니다. 최근의 비교 유전체학(comparative genomics) 연구들은 많은 종 특이적 유전자가 이런 방식으로 생겨났음을 보여 주지만 대부분(약 80%)은 빠르게 소실됩니다. 살아남은 유전자는 작게 시작해 자연선택 아래에서 점차 기능을 획득합니다([Montañés et al. 2023, Molecular Biology and Evolution](https://doi.org/10.1093/molbev/msad098)).

### 사례 연구: *FOXP2*와 말하기 능력의 진화

*FOXP2* 유전자는 point mutation이 어떻게 큰 표현형(phenotype) 변화를 이끌 수 있는지 잘 보여 줍니다. 중증 말하기 장애가 있는 영국 가계에서 발견된 *FOXP2*는 발화 운동 조절(speech motor control)에 핵심적인 전사 인자(transcription factor)를 코딩합니다([Atkinson et al. 2018, Cell](https://doi.org/10.1016/j.cell.2018.06.048)).

인간 FOXP2 단백질은 침팬지 단백질과 아미노산 단 두 개(303번과 325번 위치)만 다릅니다. 원래는 현대 인류의 언어를 가능하게 한 최근의 selective sweep(유리한 allele의 빈도가 빠르게 증가하면서 주변 영역의 유전적 다양성에도 영향을 미치는 현상)으로 여겨졌지만 유전체 연구 결과 이 변화는 이미 네안데르탈인에도 존재해 훨씬 오래된 기원(300,000년 이상 전)을 지닌다는 사실이 밝혀졌습니다. 최근의 자연선택 근거는 없지만 이 오래된 변화는 인류 계통의 발성 운동 학습(vocal motor learning)에 기여했을 가능성이 높습니다([Atkinson et al. 2018, Cell](https://doi.org/10.1016/j.cell.2018.06.048)).

최근 연구에서는 말하기 장애가 있는 아동의 전장 유전체 시퀀싱(whole-genome sequencing)을 통해 추가적인 발화 관련 유전자(*CHD3*, *SETD1A*, *WDR5*)를 규명했으며 이를 통해 말하기 능력의 습득에는 발달 중인 뇌에서 함께 발현되는(co-expressed) 유전자로 이루어진 gene regulatory network(GRN)가 관여한다는 사실이 밝혀졌습니다.

### 미시적 변화와 거시적 진화의 연결

여러분이 지닌 400만–500만 개 유전적 variant의 99.99% 이상은 멘델 분리와 감수분열 재조합을 통해 부모에게서 전달되었고 0.01% 미만(롱리드로 tandem repeat, 동원체, acrocentric chromosome의 단완까지 규명하는지 여부에 따라 대략 50–200개의 mutation)은 배우자 형성이나 초기 배아 발달 과정에서 *de novo*로 발생했습니다. Paternal age는 germline *de novo* mutation 수에 가장 큰 영향을 미치며 아버지의 연령이 1년 증가할 때 부계 유래 mutation은 평균 +1.51개 증가하고 전체 germline *de novo* mutation 중 약 75–81%가 부계에서 유래합니다. Maternal age는 더 작지만 뚜렷한 기여를 더하며(연간 +0.37개, 영역별 C > G hotspot 동반) 상염색체 *de novo* SNV의 약 16%는 paternal age effect 없이 수정 후에 발생합니다. 임상에서는 엄격한 read depth, allele balance, mapping quality, parental mosaicism 검증을 갖춘 세심한 trio sequencing을 통해 중증 발달 장애의 주요 원인인 이러한 *de novo* mutation을 가려냅니다.

진화적 시간에 걸쳐 한 아이에게서 수십 개의 새 변화를 만드는 바로 그 복제와 복구 오류가 집단 다형성, 종 분화(species divergence), 유전자 중복, 그리고 말하기 능력 같은 인류 고유 형질의 원재료를 제공합니다. 그런데 일단 *de novo* 또는 유전된 mutation이 핵심 유전자에 자리 잡았을 때 왜 어떤 질환에서는 염색체 copy 하나만 손상되어도 중증 질환이 생기지만 다른 경우에는 무해할까요? 10장에서는 우성 allele(dominant allele)의 분자 기전을 살펴봅니다.
