---
title: "Two parallel lateral hypothalamic GABAergic projections differentially modulate pain and anxiety in mice"
type: paper
created: 2026-12-07
updated: 2026-12-14
source: "raw/2026 PLOS BIOLOGY. Two parallel lateral hypothalamic GABAergic projections differentially modulate pain and anxiety in mice.pdf"
authors: [Yi-Ling Sun, Yi-Ting Peng, Xue Zhang, Cui Yin, Cheng Xiao, Junping Chen, Chunyi Zhou]
year: 2026
journal: PLoS Biology
doi: 10.1371/journal.pbio.3004096
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **같은 LH^Vgat 집단이 표적을 바꾸면 통증의 "감각 차원"과 "정서 차원"으로 갈린다** — LH→LPB는 통증 역치만, LH→PVT는 불안·혐오만 움직인다. [[concept-lh-gabaergic-neurons]] hub가 이미 경고한 "LH^Vgat 전체 활성을 하나의 변수로 읽으면 안 된다"에 **여덟 번째 축(통증-정서)** 과 가장 깨끗한 투사별 이중해리를 보탠다.
> [[concept-need-motivation-pleasure-utility|NMPU]] 설계에 직접 쓸 교훈은 **"부호화 ≠ 인과"** 다. photometry에서는 두 터미널이 **똑같이** 통각·혐오·보상(sucrose) 전부에 반응하는데(= 공통 salience), 광조작 결과는 완전히 갈린다. 즉 LH 터미널 bulk 신호로 채널을 구분하려는 시도는 원리적으로 실패한다 — 채널은 **표적이 정의**한다.
> 기전 쪽에서는 LH^GABA가 LPB **국소 GABA 중간뉴런을 억제해 glutamatergic 출력을 탈억제**한다(61.57% GAD67⁺ 표적). 위키의 식품 경보 노드 [[concept-parabrachial-cgrp-alarm]]에 **시상하부 하향 gain 입력**이 처음 붙는다.
> ⚠️ 단 통증 모델(SNI) 연구이고 섭식 지표는 전혀 없다. 암수를 "거의 같은 수"로 썼다면서 **성별 분리 통계가 하나도 없고**, 전부 **편측·급성** 조작이며, LPB 표적의 CGRP 정체는 미검정. "효과 없음"으로 서술된 칸 몇 개는 실제로 P = 0.062–0.069다.

# Two parallel lateral hypothalamic GABAergic projections differentially modulate pain and anxiety (Sun 2026)

## 한 줄 요약
LH GABAergic 뉴런은 **LPB와 PVT로 평행하게(대부분 서로 배타적으로) 투사**하며, 두 경로는 통증 경험의 다른 차원을 담당한다 — **LH→LPB = 대측 통각(nociception) 전용 양방향 조절**(불안·CPP 무영향), **LH→PVT = 불안·혐오 전용**이고 그 억제는 **신경병증 통증 상태에서만** 진통+항불안을 함께 낸다. LPB 쪽 기전은 국소 GABA 중간뉴런 억제를 통한 **탈억제(disinhibition)**. *PLoS Biol* 24(11):e3004096 (2026-11-05), Xuzhou Medical University 마취과학 교실 (Chunyi Zhou·Junping Chen 교신).

## 핵심 내용

### Background
- 신경병증 통증 환자의 **30–50%** 가 불안·우울을 동반한다(저자 인용). 감각 차원과 정서 차원을 **회로 수준에서 분리**하는 것이 치료 표적 설계의 전제다.
- **LPB**: 척수 후각의 통각 입력을 직접 받고, 흥분성 LPB 뉴런의 지속 활성만으로 만성통증 유사 상태가 만들어진다. 위키에서는 [[concept-parabrachial-cgrp-alarm|식품·내장 경보 노드]]로 이미 등재돼 있다.
- **PVT**: 거의 100% glutamatergic 정중선 thalamus로 스트레스·각성·정서·통증의 통합자이며 NAc·PFC로 광범위 투사한다 → [[concept-paraventricular-thalamus]].
- **LH**: 항상성 행동을 넘어 스트레스·보상·통증 조절로 확장 중. LH GABAergic 뉴런은 주요 **억제성 투사 뉴런**이고, 보상 추구(섭식·사냥·사회성)와 회피를 **같은 집단이** 매개하며 처벌과 보상을 동시에 부호화하는 하위집합도 있다 — [[concept-lh-gabaergic-neurons]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic|Korotkova 2026]]의 arbitration 틀.
- 저자들의 공백: **LH GABA의 LPB·PVT 투사가 통각 지각 vs 통증 관련 음성 정서를 따로 조절하는지** 는 미탐색.

### Method
- **동물**: Vgat-Cre (JAX 017535)와 WT C57BL/6, **암수를 거의 같은 수로** 사용, 수술은 8주령 이상. AAV 역가 2 × 10¹² – 5 × 10¹² vg/ml (Brain VTA, Wuhan). 승인번호 202207S123.
- **통증 모델**: sciatic nerve **SNI**(spared nerve injury). 수술 4주 후 기계적 allodynia(PWT↓)·열 hyperalgesia(PWL↓)와 불안(EPM 개방부 시간·빈도↓, OFT 중앙부↓) 확립, **이동량은 불변**.
- **조작**: 모두 **편측** LH 주입 + 표적 위 광섬유. ChR2-eYFP(473 nm, 20 Hz, 5 ms) 활성 / NpHR-eYFP(589 nm, 지속) 억제 / eYFP 대조. 역행표지는 AAVretro-hSyn-mCherry(→PVT)·AAVretro-hSyn-eGFP(→LPB).
- **지표**: PWT(von Frey)·PWL(열) + OFT·EPM·**CPP**(3일 조건화: 오전 비짝 chamber 30분, 오후 광짝 chamber 30분).
- **photometry**: LH^Vgat에 GCaMP6s, 광섬유를 PVT 또는 LPB 위에. 이중색 실험은 LH^Vgat에 **ChrimsonR**(633 nm 자극) + LPB에 GCaMP6s(470 nm 기록) — LPB glutamatergic은 `AAV-CaMKII-GCaMP6s`, LPB GABAergic은 Vgat-Cre의 `DIO-GCaMP6s`.
- **표적 세포 정체**: 순행 trans-synaptic `AAV-hSyn-DIO-WGA-Flp`(LH) + `AAV-hSyn-fDIO-eYFP`(LPB), GAD67-mCherry 공주입 + Vglut2 항체.
- **epistasis**: LH에 ChR2 + LPB GABA 뉴런에 **hM3Dq**, CNO 1 mg/kg i.p. → 광자극 효과가 LPB GABA 활성으로 차단되는지.

### 결과 1 — 두 경로는 해부학적으로 평행하고 대부분 배타적이다
| 항목 | 값 |
|---|---|
| 역행표지 GABA성 뉴런 중 **PVT 전용** | **55.4%** |
| **LPB 전용** | **36.9%** |
| **양쪽 모두(collateral)** | **7.5%** (n = 346 뉴런 / 5마리) |
| GABA⁺ 분율(역행표지 집단 중), 두 표적 차이 | ns (t = 1.07, P = 0.32, n = 5마리) — 각각 **30% 초과** |
| LH 전후축 분포 | **전방 LH에서 PVT 투사가 더 많고**, 다른 AP 면에서는 비슷 |
| 섬유 밀도 AP 구배 | **PVT는 균일**, **LPB는 전방 > 후방**(유의) |

- 슬라이스에서 두 표적 모두 **단일시냅스 IPSC**: PVT F(2,6) = 10.93, P = 0.01 (n = 4 cells) / LPB F(1.29,9.02) = 58.00, P < 0.0001 (n = 8 cells). **TTX(0.3 µM)+4-AP(100 µM) 비민감**, **picrotoxin 50 µM으로 소거** = monosynaptic GABAergic.
- 자발 발화 억제: PVT t = 12.49, P < 0.0001 (n = 9) / LPB t = 6.44, P = 0.0004 (n = 8).
- → 위키의 기존 서술 **"LH^GABA→LHb는 약하고 대신 바로 아래 PVT를 지배한다"**([[stuber-2016-lateral-hypothalamic-circuits-for|Stuber 2016]], [[concept-lh-gabaergic-neurons]] §3.2)에 **정량 근거**가 붙었다 — 역행표지 GABA 뉴런의 과반(55.4%)이 PVT행. [[concept-lateral-habenula|LHb]]와의 분업은 이 논문이 직접 재지 않았다.

### 결과 2 — LH→PVT: 통증은 안 건드리고 불안·혐오만 (상태 의존)
**활성(ChR2)**
- 통증 **불변**: PWT F(1,14) = 0.044, P = 0.84 / PWL F(1,14) = 0.88, P = 0.37 (n = 8/군).
- **불안↑**: OFT 중앙부 진입 빈도 t = 3.03, P = 0.008 · 중앙부 체류 t = 3.02, P = 0.009 (n = 9 ChR2 vs 8 eYFP); EPM 개방부 체류 t = 2.81, P = 0.013.
- **이동량 불변**: 총 거리 t = 0.51, P = 0.62 · 속도 t = 0.25, P = 0.80 → 불안 지표가 운동 부작용이 아니다.
- **혐오**: CPP에서 광짝 chamber 체류 **감소** t = 4.92, P = 0.0012 (n = 9). eYFP는 변화 없음(t = 0.47, P = 0.65).
- naïve 마우스에서도 같은 불안 유발 효과(S3).

**억제(NpHR) — SNI에서만**
- **진통(양측 발 모두)**: PWT F(1,14) = 27.85, P = 0.0001 (n = 8) / PWL F(1,12) = 67.04, P < 0.0001 (n = 7). **대측·동측 SNI 발 모두** 역치가 올랐다 — LPB 경로와 달리 **편측성이 없다**.
- **항불안**: OFT 중앙부 **체류** t = 2.86, P = 0.011. ⚠️ 그런데 **진입 빈도는 t = 2.006, P = 0.062로 비유의**다. EPM 개방부 **체류** t = 2.30, P = 0.038, ⚠️ **진입 빈도는 t = 1.69, P = 0.11로 비유의**. 즉 항불안 증거는 "체류 시간" 한 종류에 실려 있다.
- **양성 정서**: CPP 선호 t = 6.54, P = 0.0003 (n = 8).
- **naïve에서는 전부 무효**(S3F–S3M) → 이 경로의 치료적 창은 **만성통증 상태에서만 열린다**(저자 표현: context-dependent).

### 결과 3 — LH→LPB: 대측 통각 전용, 양방향
**활성(naïve)**
- **대측 pronociception**: PWT F(1.79,28.63) = 13.56, P = 0.0001 (n = 9) / PWL F(1.78,31.94) = 13.92, P < 0.0001 (n = 10). **동측은 변화 없음**.
- 불안 **무영향**: OFT(t = 0.52–0.89, P = 0.39–0.60) · EPM(t = 0.39·1.72, P = 0.70·0.11) · **CPP 무효**(t = 1.26, P = 0.25).

**억제(NpHR)**
- **SNI 대측 발 진통**: PWT F(1.04,14.50) = 17.22, P = 0.0008 / PWL F(1.37,19.13) = 25.38, P < 0.0001 (n = 9 NpHR, 7 eYFP).
- 정서 **무영향**: ⚠️ OFT 두 지표가 **t = 1.95, P = 0.069·0.068** 로 경계값인데 본문은 "무영향"으로 쓴다. EPM·CPP는 분명히 ns(P = 0.10–0.81).
- **naïve 기저 역치도 올린다**(대측만): PWT F(1.66,23.22) = 13.04, P = 0.0003 / ⚠️ PWL F(1.82,21.83) = **3.58, P = 0.049** (경계). 동측 ns.
- → **생리적·병리적 상태 양쪽에서 작동**하는 통각 gain 손잡이. LH→PVT의 상태 의존성과 정반대 성질이다.

### 결과 4 — ⚠️ 부호화는 똑같은데 인과는 갈린다 (이 논문의 가장 중요한 교훈)
GCaMP6s terminal photometry에서 **PVT 터미널과 LPB 터미널이 다섯 자극 전부에 유의하게 반응**한다:

| 자극 | LH→PVT 터미널 | LH→LPB 터미널 |
|---|---|---|
| 기계 통각 (2.0 g von Frey) | t = 6.81, P < 0.0001 | t = 2.36, P = 0.022 |
| 열 통각 (48 °C) | t = 5.26, P < 0.0001 | t = 3.11, P = 0.0029 |
| 혐오 (얼굴 water spray) | t = 6.46, P < 0.0001 | t = 5.94, P < 0.0001 |
| 불안 (EPM 개방부 탐색) | t = 6.06, P < 0.0001 | t = 3.78, P = 0.0004 |
| **보상 (sucrose licking)** | t = 6.41, P < 0.0001 | t = 4.40, P < 0.0001 |

(PVT n = 23–32 trial/군, LPB n = 20–44 trial/군, 모두 eYFP 대조와 비교.)

- 저자 해석: 두 터미널이 **valence를 가로지르는 공통 salience**를 싣는다. 그러면서 광조작 결과는 완전히 갈리므로, **기능 특이성은 터미널 활성이 아니라 표적 미세회로가 만든다**.
- ⚠️ 이는 bulk terminal photometry의 한계와 구분할 수 없다 — 섞인 하위집단의 평균일 수 있다. 위키의 같은 경고: [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles|Lee 2026]]의 motivational salience ensemble(51/189)과 ingestion ensemble(46/189)은 **단일세포에서만** 분리된다. [[jung-2022-a-forebrain-neural-substrate-for|Jung 2022]]의 thermal P&R ∩ 칼로리 보상 중복이 **17개뿐**이라는 결과도 같은 방향이다.
- SNI에서는 자극 강도를 조정했다(naïve 2 g, SNI **0.4 g** suprathreshold) — 두 상태의 photometry 진폭을 직접 비교할 수 없다는 뜻이고, 저자도 이를 명시한다.

### 결과 5 — LPB 기전: 국소 GABA 중간뉴런을 억제해 glutamatergic 출력을 탈억제
- **표적 세포 정체**(WGA-Flp 순행 trans-synaptic): LH GABA 입력을 받는 LPB 뉴런의 **61.57%가 GAD67⁺**, **14.51%만 Vglut2⁺** (총 146 cells, 5마리). ⚠️ 합이 **76%** 로, 남은 약 24%의 정체는 보고되지 않았다.
- **만성통증에서 경로가 실제로 동원된다**: SNI 마우스의 c-Fos⁺ LH→LPB 투사 뉴런 비율이 sham보다 유의하게 높다(S5).
- **억제 → LPB 흥분성 활성↓**: 30분 589 nm 조명 후 LPB c-Fos⁺ 세포 수 감소(t = 6.58, P = 0.0002, n = 5마리), **c-Fos⁺/Vglut2⁺ 비율도 감소**(t = 6.44, P = 0.0002).
- **이중색 photometry로 부호 확인**: LH GABA 터미널 활성이
  - LPB **glutamatergic** 반응을 **증강** — vF F(2,66) = 12.27, P < 0.0001 / 48 °C F(2,71) = 13.88, P < 0.0001
  - LPB **GABAergic** 반응을 **감소** — vF F(2,71) = 16.66, P < 0.0001 / 48 °C F(2,94) = 30.64, P < 0.0001
  - 외부 자극이 없을 때도 같은 방향(S6E–G), SNI에서도 재현(S7).
- **행동 epistasis(opto × chemo)**:
  - **naïve**: 광자극 → pronociception. CNO 단독은 기저 역치 **불변**이지만 광자극 효과를 **차단**. mCherry 대조에서는 CNO가 차단하지 못함.
  - **SNI**: CNO 단독이 **진통**(PWT F(1.04,7.25) = 11.55, P = 0.01 / PWL F(1.80,12.61) = 47.34, P < 0.0001). 그 진통을 **광자극이 상쇄**. mCherry SNI에서는 둘 다 무효(PWT F = 2.99, P = 0.086).
  - → LPB GABA 중간뉴런이 **필수 중간 노드**임을 양방향으로 보였다.
- 위키 연결: 이 탈억제 입력은 [[concept-parabrachial-cgrp-alarm]]의 경보 신호에 **시상하부발 gain 조절**을 추가한다. ⚠️ **다만 이 논문은 CGRP를 전혀 재지 않았다** — 증강된 Vglut2⁺ 집단이 [[campos-2018-encoding-of-danger-by-parabrachial|Campos 2018]]·[[palmiter-2018-parabrachial-nucleus-cgrp-neurons-function|Palmiter 2018]]의 CGRP 경보 뉴런인지, [[essner-2026-brainstem-sensing-of-multiple-body|Essner 2026]]이 LPB에서 공간적으로 분리한 기능 집단(구강 < 0.9 s / 위 신장 / 달리기) 중 어디인지는 **열린 질문**이다.

### 결과 6 — 저자들이 스스로 꺼낸 PVT 문헌과의 모순
- 통상 보고는 **PVT glutamatergic 활성 → 불안↑**(vmPFC·BLA 투사 경유)인데, 이 논문은 **PVT로 가는 GABA 입력을 억제**(= PVT 탈억제)했을 때 **항불안**을 얻었다. 방향이 맞지 않는다.
- 저자 설명(⚠️ **검정하지 않은 사후 해석**): 지속적 GABA 억제가 PVT 뉴런을 과분극·침묵시키면서 **T-type Ca²⁺ 채널의 inactivation을 해제**해 **rebound burst firing**을 촉진할 수 있고, 그 버스트가 하류 불안 핵을 강하게 구동할 수 있다. 더해서 PVT는 하위집단이 정서에 **반대 방향**으로 작용하는 이질적 핵이다(PVN oxytocin 입력 수용 뉴런·preBötC 투사 수용 뉴런은 불안을 **완화**).
- 저자들의 추가 논점: 자신들은 "PVT 일반"이 아니라 **LH GABA가 억제하는 특정 하위집단**을 건드렸다.
- 7.5% **이중투사 뉴런**이 통증과 정서의 **동반 조절(co-regulation)의 구조적 기반**일 수 있다 — 명시적 **추측**(조작 실험 없음).
- 편측성은 같은 그룹의 **STN→LPB** 대측 통증 조절과 일치한다고 주장.

### 한계
**저자 명시 3가지**
1. Vgat-Cre로 GABA성을 잡았지만 **LH는 고도로 이질적**이고 입출력 프로필이 다른 GABA 하위유형들을 해상하지 못했다.
2. 조절된 **PVT·LPB 뉴런의 하류 표적**(행동 변화를 실제로 구동하는 지점)을 규명하지 않았다.
3. 대부분 **급성** 광조작이다 — 장기 조절 효과는 미탐색.

**위키가 덧붙이는 것**
- ⚠️ **성별**: "암수를 거의 같은 수로" 썼다고 했지만 **성별을 변수로 넣은 분석이 본문에 하나도 없다**. 통증·불안 모두 성차가 큰 지표라 이 생략은 가볍지 않다.
- ⚠️ **전부 편측 조작**이고 SNI도 편측이다. LH→PVT 진통이 양측 발에 나온 것과 LH→LPB가 대측 전용인 것의 대비는 흥미롭지만, 양측 조작 대조가 없다.
- ⚠️ "효과 없음"으로 서술된 칸 중 **P = 0.049(유의 쪽 경계), 0.062, 0.068, 0.069, 0.086** 가 섞여 있다. n = 7–10의 소표본이고 다중비교 보정 서술이 없다.
- ⚠️ **PWT/PWL은 반사적 철회 지표**다. LH→PVT 억제가 불안을 낮춰서 반사 역치가 올라간 것인지(정서 → 감각 전이) 저자들은 분리하지 않았다. 반대 방향(통증 완화 → 불안 감소)도 똑같이 가능하다 — **인과 순서 미결**.
- ⚠️ 섭식 지표가 **전혀 없다**. LH^Vgat의 섭식 축([[cheon-2025-lateral-hypothalamus-and-eating-cell|Cheon 2025]]·[[sumarli-2026-multidimensional-control-of-ingestive-behavior|Sumarli 2026]])과 이 통증-정서 축이 같은 뉴런인지 겹치지 않는지 알 수 없다. 광조작이 급성 섭식을 바꿨는지도 측정되지 않았다.
- LPB 표적 24% 미규명(결과 5), CGRP 미검정, PVT rebound burst 가설 미검정.

## 관련 페이지
- [[concept-lh-gabaergic-neurons]] — **주 hub**. §3.2 출력 표에 PVT(55.4%)·LPB(36.9%)·이중(7.5%) 정량과 "표적이 채널을 정의한다"는 결론이 들어간다. hub의 핵심 경고(LH^Vgat bulk 활성을 단일 변수로 읽지 말 것)를 이 논문이 **투사 수준에서 재증명**.
- [[concept-paraventricular-thalamus]] — LH GABA 입력이 PVT의 **정서 전용** 손잡이. 단 PVT glutamatergic 활성=불안이라는 기존 서술과 **방향이 충돌**하고, 저자는 T-type Ca²⁺ rebound burst로 설명한다(미검정).
- [[concept-parabrachial-cgrp-alarm]] — LPB 경보 노드에 붙는 **시상하부 하향 gain 입력**: 국소 GABA 중간뉴런 억제 → Vglut2⁺ 출력 증강. CGRP 아형과의 대응은 미검정.
- [[essner-2026-brainstem-sensing-of-multiple-body]] — LPB를 단일세포로 분해해 기능 집단이 **분자 아형과 1:1이 아니다**라고 보인 쪽. 이 논문의 "Vglut2⁺ 증강"이 그 지도 어디에 떨어지는지가 다음 질문.
- [[campos-2018-encoding-of-danger-by-parabrachial]] · [[palmiter-2018-parabrachial-nucleus-cgrp-neurons-function]] — LPB CGRP = 위험·경보 축. 본 논문의 탈억제가 이 축을 켜는지는 **열린 질문**.
- [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] — LH^Vgat의 **valence 무관 motivational salience ensemble**. 본 논문 photometry의 "통각·혐오·보상 전부에 반응"과 **같은 현상을 터미널 수준에서** 본 것으로 읽힌다(단 bulk).
- [[jung-2022-a-forebrain-neural-substrate-for]] — 체온 P&R ∩ 칼로리 보상 중복이 17/260뿐. "같은 집단, 다른 채널"의 선례.
- [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]] · [[nieh-2016-inhibitory-input-from-the]] — LH^GABA→VTA 탈억제. 본 논문의 LPB 탈억제와 **같은 회로 문법(GABA→GABA→disinhibition)** 이 다른 표적에서 반복된다.
- [[stuber-2016-lateral-hypothalamic-circuits-for]] — "LH^GABA는 LHb보다 PVT를 지배한다"의 출처. 본 논문이 55.4%로 정량화.
- [[korotkova-2026-balancing-acts-lateral-hypothalamic]] ([[person-korotkova-tatiana|Korotkova]]) — LH = hunger×안전×사회성 arbitration. **통증**이라는 네 번째 경쟁 drive를 이 논문이 추가한다.
- [[gordon-2026-lateral-hypothalamic-control-of-the]] — LHA^GABA/LHA^Glut **비(ratio)** 가 striatal DA 지형을 싣는다. 본 논문은 같은 집단의 **비-striatal 출력**이 통증·정서로 갈라진다는 보완 축.
- [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] — LHA^VGAT→MRN 고집 축. LH^Vgat 출력별 기능 분화의 또 다른 사례.
- [[concept-lateral-hypothalamus]] · [[overview-lateral-hypothalamus-synthesis]] — LH 전체 지도에서 통증-정서 출력의 자리.
- [[supiot-2026-a-prefrontal-cortex-lateral-hypothalamus]] — 피질→LH 하향 입력. 본 논문은 LH의 **하향 출력** 쪽 대응.
- [[concept-need-motivation-pleasure-utility]] — "부호화 ≠ 인과" 교훈: terminal bulk 신호를 Motivation 지표로 쓰면 통증·혐오·보상이 한 채널에 섞인다.
- [[concept-emotional-eating]] — 통증·불안이 섭식을 바꾸는 경로를 LH 출력으로 설명할 후보 회로(단 본 논문에 섭식 지표 없음).
- [[concept-chemogenetics-dreadd]] — 이 논문의 탈억제(GABA 중간뉴런 억제 → Vglut2⁺ 탈억제)와 '부호화 ≠ 인과'가 화학유전 결과 해석의 교과서 사례로 인용됨
