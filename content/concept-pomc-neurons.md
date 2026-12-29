---
title: POMC neurons
type: concept
created: 2026-04-29
updated: 2026-11-29
aliases: [pro-opiomelanocortin neurons, POMC]
---

> [!takeaway] 연구 방향 관점의 핵심
> POMC 뉴런은 **식욕을 끄고 에너지 소모를 늘리는 anorexigenic axis의 출발점**. Leptin이 활성화하지만 인간 비만에선 leptin 신호 자체가 잘 안 먹힘. 그러나 **MC4R agonist** (예: setmelanotide)는 인간 단일유전자 비만에서 효과 — 회로 downstream은 임상적으로 살아있다는 증거.
>
> ★ **2025–26 패러다임 전환** ([[jouque-2025-beyond-satiety-unraveling-the|Jouque 2025]], Quarta lab): POMC = 단일 satiety 집단이 아닌 **분자·전기생리·해부·신경전달 4-차원 heterogeneity의 mosaic**. **[[concept-ghost-pomc-neurons|Ghost POMC]]** (비만에서 atypical identity recruit) + **β-endorphin → sugar appetite** (Minère 2025 Science) — POMC가 paradoxically 식이 촉진도 가능.

# POMC neurons

## 위치
[[concept-arcuate-nucleus|hypothalamus arcuate nucleus]] (Nucleus of the solitary tract에도 별도 집단). Pro-opiomelanocortin 전구체를 발현.

> 두 집단은 같은 유전자를 쓰지만 **입력·출력 배선이 서로 다르다** — ARC POMC는 hypothalamus·forebrain에서 입력을 받고, NTS POMC는 입력의 ~80%를 pons·medulla에서 받는다. 아래 "whole-brain 배선 지도" 절 참조 ([[wang-2015-whole-brain-mapping-of-the-direct|Wang 2015]]).

## 산물
POMC 전구체가 단백질가수분해로 다음으로 처리:
- **α-MSH** (alpha-melanocyte stimulating hormone) — 식욕 억제 핵심.
- β-endorphin — opioid 효과 (보상회로 관련).
- ACTH (pituitary POMC 세포에서; ARC POMC와는 다른 처리).

## 작용
- α-MSH → MC3R / MC4R 활성 → 식욕 ↓, 에너지 소모 ↑.
- [[concept-leptin|Leptin]]이 ObRb 통해 활성화 (POMC 발현 ↑).
- [[concept-npy-agrp-neurons|NPY/AgRP 뉴런]]의 GABA·AgRP에 의해 억제 (양방향 길항).

## 임상 관련
- **MC4R 변이**: 인간 단일유전자 비만의 가장 흔한 원인 (~5% 중증 조기 비만).
- **POMC 변이**: 비만 + 부신부전 + 붉은 머리카락 (희귀).
- **Setmelanotide** (MC4R agonist): POMC/LEPR/PCSK1 결손 환자에서 체중 감소 임상 승인.
- 일반 비만에서 leptin은 무력하지만, downstream MC4R agonist는 효과 가능 → leptin analog 차세대 전략 중 하나 ([[perakakis-2021-leptin-in-leanness-and-obesity|Perakakis 2021]]).

## Heterogeneity (Jouque/Quarta 2025 추가)

### 분자 subset
- **LepR+** ~25%, **InsR+** ~64%, **GLP1R+** ~10% — overlap 부분적. 36%는 LepR·InsR 둘 다 없음.
- **AgRP·NPY co-express** ~27% (Ghost POMC와 겹침).
- **Drd2+** subset (Gaziano 2022) = "classical" acute satiety + EE.
- **CB1R-POMC** = cannabinoid hyperphagia via β-endorphin (Koch 2015).
- **GABAergic vs Glutamatergic POMC** = mTORC1 억제에 반대 반응; GABA POMC가 fasting에 활성 (Saucisse 2021).
- ★ **같은 LepR–STAT3가 POMC와 AgRP에서 다른 표적을 쓴다** ([[tan-2026-single-cell-multi-omics-identify-otp|Tan & Tan 2026]], Friedman lab): ob/ob 마우스에 leptin을 3·27·75시간 투여하며 ARC·PVH를 snRNA-seq(24,198 핵) + snATAC-seq(33,899 핵)로 동시에 읽으면, **STAT3 motif 접근성·regulon 활성은 세 LepR 집단(AGRP·POMC·BNC2) 모두에서 오르지만 추론된 표적은 갈린다** — **POMC/LepR → `Ryr3`·`Lin28b`**, AGRP/LepR → `Otp`·`Acvr1c`, BNC2/LepR → `Prex2`·`Kctd8`. GO 범주도 갈린다. 즉 "하나의 호르몬이 같은 수용체로 POMC는 켜고 AgRP는 끈다"는 역설에 **STAT3 표적 분기**라는 분자 답이 붙는다. POMC/LepR의 상태 전이 주도 유전자는 `Pomc`·`Calb1`·`Cacna2d1`·`Htr2c`·`Irs4`·`Alcam`. 또 **모든 조건에서 cluster 구조가 동일**해, leptin은 성숙 POMC 뉴런의 **정체성이 아니라 상태(state)만** 바꾼다(위 [[concept-ghost-pomc-neurons|Ghost POMC]]의 정체성 가변성과는 층위가 다른 주장). ⚠️ preprint(미심사)이고 모델이 **선천 leptin 결핍(ob/ob)+단기 보충**이어서 식이유발비만·leptin 저항 상태로의 일반화는 저자들도 미검증으로 남긴다.

### 인간 vs 마우스 (Tadross 2025)
- **인간 POMC = LepR + GLP1R 공발현** ★ (마우스는 분리). → GLP-1·dual agonist 임상 효과 분자 기반.
- Mouse Glp1r POMC ↔ 인간 CALCR (calcitonin receptor) POMC.

### β-endorphin (orexigenic POMC!)
- POMC→PVT 광유전 → β-endorphin → MOR → **sugar appetite ON** (Minère 2025 Science).
- α-MSH (satiety) vs β-endorphin (appetite) 이원 분비 가능.

### Time scale 분리
- **NTS POMC** = 즉시 satiety.
- **ARC POMC** = 수시간 sustained; 식이 anticipation 즉시 활성 (Chen·Knight 2015) → 간 mitochondrial fragmentation prep (Brandt 2018).

## ★ whole-brain 배선 지도 ([[wang-2015-whole-brain-mapping-of-the-direct|Wang 2015]])

세포타입 특이 [[concept-monosynaptic-rabies-tracing|단시냅스 광견병 추적]] + 순행 AAV를 같은 개체에 적용해 **입력과 출력을 같은 기준으로** 매핑한 해부 기준선.

### ARC POMC vs ARC AgRP — 지형은 공유, 밀도는 다름
| | ARC POMC | ARC AgRP |
|---|---|---|
| 시작세포 | ~900 | ~800 |
| forebrain 입력 뉴런 | **43,990 ± 8,596** | 17,191 ± 4,526 |
| **수렴비** | **~49** | ~21 |
| 입력 영역 수 | **52** | 35 (POMC의 부분집합) |
| hypothalamus 비중 | ~60% | ~70% |

- **52영역 중 35영역을 AgRP와 공유**하고, 그 35영역 대부분에서 **POMC 쪽 입력 밀도가 유의하게 높다**(LS·MPO·AH·VTg·NI·VS).
- **유일한 역전 = SO(supraoptic nucleus)** — AgRP에 더 많이 투사하며 AgRP 개체에서 가장 조밀하게 표지된 핵.
- **POMC 전용 17영역**은 총 입력의 **~7%** 로 소수: **DS(dorsal subiculum)** · **HDB** · **DRN** 등.
- 주요 hypothalamus 입력: AH · **DM**(수 1위) · LA · PVN · LH · **SO**(밀도 1위) · VMH · PH · MPA/MPO · LPO. hypothalamus 밖 forebrain(~15%)는 **subiculum · [[concept-lateral-septum|LS]] · [[concept-bed-nucleus-stria-terminalis|BST]]**.
- 통상 추적이 놓쳤던 **subiculum · [[concept-zona-incerta|ZI]]** 입력을 새로 검출한 반면, 통상 추적이 보고한 **SCN→ARC**는 미표지.

> ⚠️ **층위 주의**: 이 "35영역 공유"는 **영역 수준**이다. 같은 핵 안의 **같은 뉴런**이 POMC·AgRP 둘 다에 투사하는지는 이 실험으로 판정 불가(저자 명시, 이중색 추적 필요). 실제로 [[garfield-2016-dynamic-gabaergic-afferent-modulation|Garfield 2016]]은 그 공유 영역인 DM 안에서 **vDMH^LepR/pDYN이 AgRP 100% vs POMC 9%로 선택적**임을 보였다. 영역 공유와 세포 선택성은 모순이 아니라 **다른 층위**다.

### ★ NTS POMC = ARC POMC와 배선이 다른 세포
"NTS POMC = 즉시 satiety"라는 기능적 한 줄에 **해부학적 실체**를 부여한 결과.

| | ARC POMC | **NTS POMC** |
|---|---|---|
| 수렴비 | ~49 | **~74** (시작세포 ~300, 입력 22,061 ± 5,092) |
| 입력 출처 | hypothalamus·forebrain 중심 | **pons·medulla ~80%** + **cerebellar nuclei**(Lat·Med) |
| forebrain 입력 | 대부분 | **~10%** 뿐 — **CeM · PVN · PSTh** |
| 최다 밀도 입력 | SO | **Su5**(supratrigeminal nucleus) · **IRt** |
| 축삭 표적 | hypothalamus(AH·MPA/MPO·LH·DM·VMH·PVN·PSTh·PH) + BST·LS·DB·Acb + PAG·DpG·DpMe | brainstem 중심(PCRt·MdD/MdV·SubC·Gi·PnO·IRt·Su5·LPB), rostral로 **Acb까지** |

- hindbrain 입력은 **29개 핵**에 분포(LC·Gi·RMg·Rn·PnO/PnC 등). cortex에서는 M1·M2·AI·S1·S2에 산발.
- **ARC → NTS POMC 입력은 희박**하나, **ARC POMC → NTS**와 **NTS POMC → ARC** 축삭은 둘 다 존재 → 두 POMC 집단이 서로 투사.
- **12개 핵이 ARC POMC·NTS POMC·ARC AgRP 셋 모두에 직접 투사**: BST · DM · LH · Rch · TC · PVN · ARC · PAG · EW · LPB · RMg · ROb. PSTh를 빼면 NTS POMC로 투사하는 hypothalamus 영역은 모두 ARC POMC로도 투사한다.
- 함의: 같은 *Pomc* 유전자를 쓰지만 **다른 회로에 사는 세포**. [[concept-dorsal-vagal-complex|DVC]] 무대의 GLP-1RA 약리와 hypothalamus 경로가 왜 상보적인지를 배선 수준에서 설명한다.

### 상호 연결 (reciprocal)
총 입력의 **1%를 넘는 모든 영역**이 POMC 뉴런으로부터 **역방향 투사를 되받는다**. ARC POMC → LS · PVT · MPO; NTS POMC → IRt · LPB · PVN. **PVN은 멜라노코르틴 세 갈래 모두와 상호 연결**. → 이 회로들을 일방향 화살표로 그리면 안 된다.

## 발달 / 가소성
- POMC progenitor → AgRP·Kiss1까지 분화 가능.
- Postnatal leptin surge (P0–P14) → projection 발달 (Bouret 2004).
- **모체 비만** → POMC promoter hypermethylation·projection 손상·Ghost recruit ([[freire-agulleiro-2026-early-life-programming-of|Freire-Agulleiro 2026]]).

## 관련 페이지
- [[concept-arcuate-nucleus]] — 위치.
- [[concept-npy-agrp-neurons]] — 길항 짝.
- [[concept-leptin]] — 핵심 활성화 호르몬.
- [[concept-ghost-pomc-neurons]] — atypical identity (Quarta 2024).
- [[concept-melanocortin-system]] — 통합.
- [[concept-mc4r]] — 핵심 수용체.
- [[concept-glp-1]] — POMC GLP1R subset.
- [[perakakis-2021-leptin-in-leanness-and-obesity]] — POMC 회로와 leptin downstream 전략 자세히.
- [[jouque-2025-beyond-satiety-unraveling-the]] — heterogeneity 종합.
- [[freire-agulleiro-2026-early-life-programming-of]] — 발달 가소성.
- [[littleton-2025-from-identity-to-function-unveiling]] — atlas heterogeneity.
- [[liskiewicz-2026-glp-1r-gipr-ppar]] — 5중작용제(GLP-1–GIP–Lani)가 GLP-1–GIP보다 POMC 활성을 더 강하게 유도(fiber photometry·whole-cell patch). 단 저자는 이를 추가 체중감소의 **후보 기전으로 "suggest"** 할 뿐 매개를 입증하지 않았고(조작은 POMC 특이가 아닌 Vglut2-Cre *Glp1r*-KO, hindbrain 기전 병존 명시), ARC·DMH·AP·NTS FOS는 두 약물 간 동일했다 (Nature 2026).
- [[namkoong-2017-central-administration-of-glp-1]] — ICV GLP-1+GIP 병용이 ARC β-endorphin(POMC)↑; 단 활성 c-fos⁺ 세포는 POMC와 비공존(별도 집단) (BBRC 2017).
- [[lee-2017-glp-1-based-combination-therapy]] — 중추 GLP-1/GIP 병용의 ARC POMC↑를 병용요법 맥락에서 종합한 사용자 lab editorial (JOMES 2017).
- [[kim-2025-mechanisms-of-glucagon-like-peptide]] — 뇌 GLP-1R 리뷰; ARC POMC 등 부위별 GLP-1R 작용을 종합 (APEM 2025, 사용자 lab).
- [[seiler-2026-dual-activation-of-mc3r-and]] — POMC→α-MSH→MC3R/MC4R 하류 dual-agonism 약리 (Nat Commun 2026).
- [[proposal-pomc-endorphin-food-pleasure]] — POMC β-endorphin이 음식 쾌락(liking)·만족(NMPU Pleasure)을 부호화하는지 검증하는 연구계획서(이원 분비 세포·회로·인과 해부).
- [[lim-2026-hypothalamic-pomc-neurons-regulate]] — ARC POMC **PKA→α-MSH→MC4R(DMV)→미주 원심성→장 SGLT1↓** 회로가 식후 혈당↓(인슐린 비의존); 세마글루타이드 혈당강하가 POMC PKA 의존 (Nat Commun 2026, Min-Seon Kim).
- [[gomez-valades-2026-glycogen-drives-the-sensory]] — POMC의 **sensory(sight/smell) 활성이 뉴런 국소 글리코겐(Gys1)을 연료**로 함(혈당·ghrelin 반응은 보존); AgRP는 글리코겐 비의존 (Nat Metab 2026, Claret lab).
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] — **인간** POMC 전사체: `GLP1R`·`CALCR`·`RAMP1/3`·`CNR1`·`HTR2C`·`OPRM1`·`PRLR`·`HCRTR2` 보유, **CART 음성**(rodent 정반대), `Glp1r`는 마우스가 더 높음; DM(CALCR·SSTR1·RAMP1) vs VL(LEPR·GLP1R·RAMP3) 공간 분업 (Nat Commun 2026).
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — POMC가 **Pomc/Glipr1형(저 LepR)** 과 **Pomc/Prdm12형(~4배 LepR)** 으로 분할; 두 클러스터 모두 Gad1/2 상당량 발현(POMC ~40% GABAergic과 일치). Prdm12형은 인간 비만 유전 증거 수렴 클러스터 (bioRxiv 2025).
- [[wang-2015-whole-brain-mapping-of-the-direct]] — ★ **ARC POMC와 NTS POMC의 whole-brain 입력·출력 지도**(본 페이지 'whole-brain 배선 지도' 절의 1차 출처). POMC 입력 52영역·수렴비 ~49, AgRP와 35영역 공유하되 밀도는 POMC 우세, SO만 역전. NTS POMC는 입력 ~80%가 pons·medulla로 **ARC POMC와 별개 회로** (Front Neuroanat 2015, Luo·Zhan lab).
- [[concept-monosynaptic-rabies-tracing]] — 위 지도가 나온 방법의 원리·대조군·해석 함정 hub.
- [[yang-2011-hunger-states-switch-a-flip-flop]] — ★ **POMC의 비정규 기능**: POMC 뉴런이 방출하는 **오피오이드(β-endorphin 추정)** 가 AgRP 흥분성 시냅스의 전시냅스 AMPK를 꺼서 배고픔 상태를 **reset**한다. leptin의 AgRP 시냅스 효과는 직접이 아니라 이 POMC 오피오이드 경유이며, 멜라노코르틴(MTII)으로는 재현되지 않고 **naltrexone으로 차단**된다. 또한 단식은 POMC 자신의 흥분성 입력을 **감소**시킨다(AgRP와 정반대 방향의 시냅스 가소성) (Cell 2011, Sternson lab).
- [[davila-2026-agrp-neurons-are-required-for]] — GLP1R을 직접 발현하는 POMC와 달리, **GLP1R 비발현 AgRP**가 GLP-1RA 체중 감량에 필수라는 간접 경로(길항 짝의 비대칭) (PNAS 2026).
- [[concept-agrp-synaptic-plasticity]] — 위 reset 신호가 작동하는 시냅스 가소성 개념 hub.
- [[liu-2012-fasting-activation-of-agrp-neurons]] — **가소성 축에서의 POMC 비대칭**: POMC 수상돌기는 사실상 **가시가 없고**(AgRP는 풍부), POMC에서 `Grin1`(NMDAR)을 삭제해도 체중·지방·섭취에 **아무 변화가 없다**. 단식 시 `Pomc` mRNA 감소도 POMC의 NMDAR과 무관. AgRP/POMC가 길항 짝이라는 통념에 "가소성에서는 대칭이 아니다"를 더한다 (Neuron 2012, Lowell lab).
- [[bonnefond-2026-the-genetics-of-obesity]] — 인간 유전학이 본 POMC 뉴런 조절자: LEPR–JAK2–STAT3·TRPC5(급성 탈분극)·SH2B1·MAGEL2(LEPR 재순환)·cilia(BBSome·ALMS1)·NCOA1·HTR2C·GHR, POMC→PCSK1/CPE→α-MSH 결손 모두 단일유전자 비만 (Nat Metab 2026).
- ★ [[miralpeix-2026-hypothalamic-pomc-neurons-gate]] — **에너지 상태가 아니라 "학습된 위협"이 POMC를 모집한다**: 굶긴 쥐가 공포 톤을 만나면 POMC c-fos↑(부동시간·섭식 지연과 상관), hM4Di 억제는 **섭식 지연과 freezing을 함께** 낮춘다. 하류는 PVN CRH(Crh⁺의 90%가 c-fos, 비조건화 30%)→HPA(CORT↑), 전달물질은 **glutamate가 아니라 α-MSH**(POMC-vGlut2-KO 무표현형). **POMC의 CB1R**이 gate 크기를 정하고 결손 시 위협에도 먹는 쪽으로 기운다 — ⚠️ **수컷 한정**, 체중·섭취는 정상이라 위 "CB1R-POMC = cannabinoid hyperphagia(β-endorphin)" 축과 **해리**된다. ⚠️ POMC→CRH 직접 연결·α-MSH 방출·MC4R 관여는 **모두 미검증**(저자 명시) (Adv Sci 2026, Bordeaux Cota·Marsicano lab).
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — 같은 리뷰. POMC는 melanocortin 외 **내인성 opioid로 섭취를 촉진**하고 기호성·보상을 조형한다(포만 전용이 아님). 세포 쪽은 미토콘드리아 **fusion**(MFN2)·mTOR·탄수화물 구동이고 **ROS가 발화의 필수 신호**다. 노화에서는 mTOR↑→KATP↑로 **세포 자율적 침묵**. POMC 유래 **pregnenolone**이 hippocampal 기억을 조절하고 사람 CSF 농도가 인지 점수와 양의 상관. · [[person-horvath-tamas]]
- [[person-cota-daniela]] — POMC heterogeneity·mTORC1 축(GABA vs Glut POMC의 반대 반응, Saucisse 2021)과 'POMC는 포만 전용이 아니다' 라인의 책임자.
- [[shi-2026-shared-and-cell-type-biased-brain-wide-monosynaptic]] — POMC가 GABA성·글루탐산성 하위집단을 **모두** 포함해 전달물질 계층 구획을 가로지른다는 점(전달물질 기반 아틀라스의 해상도 한계).
