---
title: fNIRS (functional near-infrared spectroscopy, 기능적 근적외선 분광법)
type: concept
created: 2026-11-29
updated: 2026-11-30
aliases: [fNIRS, NIRS, functional near-infrared spectroscopy, 근적외선 분광법, 기능적 근적외선 분광법, SPA-fNIRS]
---

> [!takeaway] 연구 방향 관점의 핵심
> fNIRS는 인간 섭식·음식 cue·[[concept-digital-therapeutics|DTx]]·비침습 자극 효과를 **실생활에 가깝게, 싸고 휴대형으로** 잴 수 있는 피질 혈역학 도구다. 그러나 위키의 방법론 논문들이 한목소리로 경고하는 것은 하나다: **신호에 섞인 두피 혈류·전신 생리(자율신경, 혈압, CO2)를 빼지 않으면 '뇌 활성'이 아니라 몸의 반응을 잴 수 있다.** 음식 cue·식사·각성 조작은 바로 그 자율신경 반응을 일으키므로 섭식 연구에서 이 위험이 특히 크다. 최소 처방은 (1) short-separation 채널 동시 측정, (2) GLM 기반 분석과 HbO·HbR 동시 보고, (3) 가능하면 심박·호흡·혈압·가속도계 같은 전신 신호를 함께 기록(SPA-fNIRS), (4) ROI·분석 파이프라인 사전 정의.

# fNIRS (functional near-infrared spectroscopy)

## 한 줄 요약
두피에 놓은 광원–검출기 쌍으로 근적외선을 비춰 피질의 **HbO·HbR 농도 변화**를 재는 비침습 광학 신경영상. 휴대성·움직임 내성·생태적 타당도가 강점이고, 침투 깊이·공간해상도가 낮고 **두피·전신 생리 혼입**에 취약한 것이 약점이다([[von-luehmann-2020-using-the-general-linear]]).

## 핵심 내용

### 신호에 무엇이 섞이나
- [[scholkmann-2022-systemic-physiology-augmented-functional]]: fNIRS 신호는 뇌·두피 각각의 신경 유발 성분과 전신 성분 등 **여러 성분의 합**이다. 전신 생리(PaCO2·평균 동맥압·자율신경)만으로 활성화와 비슷한 모양을 만들어 **위양성**을 내거나, 실제 반응을 지워 **위음성**을 낼 수 있다.
- [[kirilina-2012-the-physiological-origin-of]]: 이마 fNIRS에서 과제 유발 아티팩트의 해부학적 출처는 **두피 피하 정맥**(supraorbital·supratrochlear·superficial temporal vein)이며, 교감신경성 혈관 수축에 따른 정맥 혈액량 변화로 해석된다. 아티팩트는 **HbO에만** 나타났다. 두피 predictor와 뇌 predictor가 **r = 0.39**로 상관해, short-separation 회귀가 뇌 신호 일부까지 지울 수 있다는 경고가 붙는다.

### 혼입 제거 방법 — 발전 순서
1. **Short-separation(SS) 채널**: 두피층에만 민감한 짧은 간격 채널(<15 mm; 성인 최적 8 mm, 영아 4–5 mm — [[yucel-2021-best-practices-for-fnirs]]).
2. **GLM with SS**: SS 신호를 nuisance regressor로 넣은 GLM. 단일시행 분석·분류에서는 **교차검증 fold 안에서** 학습해야 정보 누설이 없다. HRF 복원 상관 0.73→0.90, 분류 정확도 +7.4%p([[von-luehmann-2020-using-the-general-linear]]).
3. **GLM with tCCA**: SS·혈압·PPG·호흡·가속도계를 시간 임베딩한 뒤 정규화 CCA로 nuisance regressor를 만든다. GLM with SS 대비 단일시행 HbO 상관 최대 +45%, F-Score 최대 3.25배. 대가로 위양성률이 올라갔다(14% vs 4%) ([[von-luehmann-2020-improved-physiological-noise-regression]]).
4. **SPA-fNIRS**: 심박·호흡·평균 동맥압·호기말 CO2·SpO2·피부전도를 함께 재서 혼입을 제거할 뿐 아니라 **뇌–몸 상호작용 자체를 연구 대상**으로 삼는 틀([[scholkmann-2022-systemic-physiology-augmented-functional]]). SS와 전신 신호는 서로 보완한다.

### 분석 선택과 재현성
- [[yucel-2025-fnirs-reproducibility-varies-with]] (FRESH): 38개 팀(102명)이 같은 데이터를 분석했는데 같은 파이프라인을 쓴 팀이 없었다. 집단 수준 가설 7개 중 5개에서 팀 80% 이상이 일치했지만, 개인 수준은 일치도가 낮고 **SNR이 낮을수록 더 떨어졌다**. 변동 원인은 저품질 데이터 처리, 반응 모델링(block averaging vs GLM), 통계(채널 vs ROI, 다중비교 보정). 저자들은 일치가 곧 정확성은 아니라고 경고한다.
- [[yucel-2021-best-practices-for-fnirs]]: Society for fNIRS의 보고 지침. 절별 체크리스트 37문항. long-separation 단독·생리 미처리 결과를 권하지 않고, HbO·HbR 동시 보고, ML에서는 전처리(GLM 포함)까지 교차검증 안에 넣을 것을 권한다.

### 응용 사례 (위키)
- [[wu-2022-rapid-learning-of-a]] — 신생아 음운 학습. 시행 평균 기반 혼합효과 모형을 썼고 SS 회귀는 없었다. 영아 데이터의 움직임·배제 절차가 쟁점.
- [[jo-2026-non-invasive-high-precision-and]] — 인간 비침습 시간간섭 자극(TI)의 효과 평가 수단 후보로 fNIRS 언급.

### 섭식·DTx 연구에 옮길 때 (위키 해석)
- 음식 cue·식사·배고픔 조작은 자율신경·두피 혈류를 바꾼다 → SS + 전신 신호 기록 + HbR 함께 보기 + 각성을 맞춘 대조 조건([[kirilina-2012-the-physiological-origin-of]], [[scholkmann-2022-systemic-physiology-augmented-functional]]).
- 개인 단위 반응자 판정(예: 자극·DTx 반응자)은 팀 간 일치가 가장 낮은 영역 → 사전 등록한 ROI·파이프라인, 정답을 아는 합성 데이터로 검증([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 분류 정확도가 높게 나와도 전신 생리에서 왔을 수 있다([[von-luehmann-2020-using-the-general-linear]], [[concept-joint-brain-behaviour-modelling]]).

### 2026-11-29 특집 확장 — 30편 추가
특집 읽는 순서: [[overview-fnirs-methodology]](방법론 지도) → [[overview-fnirs-hrf-analysis]](HRF 모델링, HbO 중심 분석) → [[overview-fnirs-event-related-analysis]](event 이후 반응 분석 단계별) → [[concept-diffuse-optical-tomography]](고밀도 DOT).

**위양성·위음성의 정의**
- [[tachtsidis-2016-false-positives-and-false]]: 위양성·위음성을 "신경혈관 결합이 아닌 전신 생리·두피 혈류가 만든 신호 변화"로 정의한다. 대응은 설계, short channel(성인 8.4 mm), GLM/ICA/PCA, 다중모달 측정 네 가지다. **O₂Hb·HHb가 같은 방향으로 움직이면 전신 혼입을 의심**하고, O₂Hb가 HHb보다 더 오염된다고 본다.

**HbO 중심 분석의 위험 (⭐)**
- [[ward-2026-full-model-optimisation-of-the]]는 파이프라인 최적화의 활성 판정을 **block 평균 HbO 하나**로 했다. 근거는 FRESH 다수 관행이다. 판정은 자극 전 vs 기대 정점, 기대 정점 vs 2× 시점의 두 t 검정(0.5 s 창, t = 50)이다. 그런데 과제 유발 두피 아티팩트는 HbO에 몰린다([[kirilina-2012-the-physiological-origin-of]]). 따라서 HbO만 보는 분석에는 HbR 방향 확인과 SS 회귀가 필수다. 상세는 [[overview-fnirs-hrf-analysis]].
- 초기 BCI 관행도 HbO 평균·기울기 특징과 LDA가 주류였다([[naseer-2015-fnirs-based-brain-computer-interfaces]]).

**신호 품질·움직임 보정**
- 사후 보정법 비교: spline이 MSE, wavelet이 CNR에서 최고였고, 시행 배제는 이득이 없었다([[cooper-2012-a-systematic-comparison-of]]). 발화 과제의 턱 움직임처럼 HRF와 시간 동기된 아티팩트에는 wavelet이 최선이었다([[brigadoi-2014-motion-artifacts-in-functional]]). → 씹기·삼키기 과제에 직접 관련된다(위키 해석).
- 반대 입장도 있다. 움직임 보정 없이 AR-IRLS robust 통계로 위양성을 통제하자는 것이다([[santosa-2018-the-nirs-brain-analyzir]]). 앞의 두 연구는 HRF 복원 정확도를, 이 입장은 위양성 통제를 최적화한다.
- bad channel 자동 탐지와 보고 카드([[gerloff-2024-nireject-toward-automated-bad]]): 최다 인용 100편 중 68%가 채널 배제를 보고하지 않았다. 심박 대역 scalogram을 CNN에 넣는 품질 판정도 있다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]).

**표준·데이터·도구**
- 용어 322개 합의([[stute-2025-the-fnirs-glossary-project-a]]), NIRS-BIDS/SNIRF([[luke-2025-nirs-bids-brain-imaging-data]]), IEC 표준 phantom([[kawaguchi-2025-phantom-for-standardization-in-functional]]), Python 프레임워크 Cedalion([[middell-2026-cedalion-tutorial-a-python-based]]), MATLAB AnalyzIR([[santosa-2018-the-nirs-brain-analyzir]]).
- 파이프라인 자동 최적화([[ward-2026-full-model-optimisation-of-the]]): 찾은 순서는 OD → TDDR → HP 0.001 Hz → MBLL → LP 0.27 Hz → SSR이다. 비용함수가 가설 일치라 순환성 위험이 있다.

**재현성·신뢰도**
- 개인 활성의 재검사 ICC는 0.13–0.18로 낮다. 집단 ROI 패턴(r = .87)과 연결성(r ≈ .7/.97)은 안정적이다([[kelly-2026-evaluating-the-reliability-of-functional]]). 영아 23개 연구 메타분석에서는 lab 효과가 없었지만, 거의 한 lab 계보의 자료다([[gemignani-2023-reproducibility-of-infant-fnirs]]). 다세션 dense sampling으로 개인 신뢰도가 0.25에서 0.92로 올랐다([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]).

**장비 — 착용형·고밀도**
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]], [[obrien-2024-ninjanirs-an-open-hardware]], [[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]], [[sherafati-2025-a-high-density-diffuse-optical]] → hub [[concept-diffuse-optical-tomography]].

**영아·발달**
- [[gervain-2008-the-neonate-brain-detects]], [[gervain-2023-using-functional-near-infrared-spectroscopy]](미성숙 신경혈관 결합, 영아 HRF는 정형이 아님), [[collins-jones-2024-whole-head-high-density-diffuse-optical]], [[rene-2025-prenatal-linguistic-exposure-shapes]], [[greenhalgh-2026-cross-paradigm-fnirs-brain-activity]]. 이들 중 다수는 short-separation 회귀가 없다.

**응용**
- 인지신경과학 전망([[pinti-2020-the-present-and-future-use]]), 인공와우 결과 예측([[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]), 연속 이야기 속 event 단위 GLM([[yu-2025-neural-processing-of-childrens-theory]]), fNIRS 표적 rTMS RCT([[li-2026-fnirs-guided-neuronavigated-rtms-augments]]), hyperscanning 주파수 대역([[zhou-2026-addressing-arbitrary-choices-of-frequency]]).

**문헌 간 충돌 (확인 필요)**
- short-separation 거리: 성인 <10 mm([[cooper-2012-a-systematic-comparison-of]]) vs <15 mm([[yucel-2021-best-practices-for-fnirs]]). 영아 2.15 mm([[tachtsidis-2016-false-positives-and-false]]) vs 4–5 mm([[yucel-2021-best-practices-for-fnirs]]).
- 채널 정의: 파장 하나([[luke-2025-nirs-bids-brain-imaging-data]]) vs 광원–검출기 쌍([[yucel-2021-best-practices-for-fnirs]], [[stute-2025-the-fnirs-glossary-project-a]]).
- FRESH 참여 팀 수: 38팀([[yucel-2025-fnirs-reproducibility-varies-with]]) vs 35팀(Cedalion 논문 서술, [[middell-2026-cedalion-tutorial-a-python-based]]).

### 2026-11-30 추가 — 12편
- **기초·검증**: CW-fNIRS 장비·mBLL·신호 성분 고전 리뷰 [[scholkmann-2014-a-review-on-continuous-wave]](3 cm 채널 흡수의 약 76%가 두피, 회백질 약 3%). BOLD에 대응하는 것은 **HbR**(R = 0.98, [[huppert-2006-a-temporal-comparison-of-bold]]). 개인 수준 fMRI 대응은 TPR 약 50%·PPV 41.5%로 낮다([[zinos-2024-spatial-correspondence-of-cortical-activity]]).
- **혼입 제거 계보**: SS와 HRF 동시 추정 [[gagnon-2011-improved-recovery-of-the]] → 과제별 자율신경 반응 방향과 SS 0.8 cm 회귀 [[yucel-2015-short-separation-regression-improves]] → [[von-luehmann-2020-using-the-general-linear]]. 통계 축은 AR-IRLS 원 논문 [[barker-2013-autoregressive-model-based-algorithm]](OLS 위양성률 32–43% → 5–9%).
- **품질·재현성**: 머리카락·피부 효과 [[yucel-2025-quantifying-the-impact-of-hair]](115명) · 개인 내 10–11 세션 재현성 [[wagner-2025-reproducibility-of-fnirs-within]](Dice 0.16–0.43).
- **DOT·발달·사회**: HD-DOT와 fMRI FC r = 0.72–0.84 [[eggebrecht-2014-mapping-distributed-brain-function-and]] · 신생아 광학 토포그래피의 출발점 [[pena-2003-sounds-and-silence-an-optical]] · 대면 대화 hyperscanning [[jiang-2012-neural-synchronization-during-face-to-face]] · hyperscanning 지표 리뷰 [[hakim-2023-quantification-of-inter-brain-coupling]](fNIRS+WTC 최다, 대역 선택 double-dipping 경고).
- **새로 생긴 충돌**:
  - 침투 깊이: 0.5–2 cm(Huppert) vs 1.5–2 cm(Pinti) vs 3–4 cm(Kelly) vs 연막 아래 약 10 mm(Eggebrecht). 기준면(두피 vs 연막)이 서로 다를 수 있다.
  - HbO vs HbR: HbO가 더 재현적이다(Wagner) vs 두피 혼입이 가장 크다(Kirilina·Yücel 2015). 재현성은 타당성과 다르다.
  - AR 차수 기준: BIC(Barker) vs AIC(Santosa 페이지).
  - SS 위치: GLM 안에서 동시 추정(Gagnon) vs 전처리 단계(Ward·Esmaelpoor).
  - 움직임 보정: 불필요(Barker, 검출 지표 기준) vs 일상적으로 필요(Cooper·Brigadoi, HRF 복원 기준).

### 위키 공백
- (해소) Tachtsidis & Scholkmann 2016, Brigadoi 2014 — 2026-11-29 수록.
- 섭식·음식 cue를 fNIRS로 잰 원 연구는 아직 위키에 없다.
- TMS·hyperscanning 개념 페이지가 없다(hyperscanning 원 연구·리뷰 2편은 2026-11-30 수록: Jiang 2012·Hakim 2023).

## 관련 페이지
- [[von-luehmann-2020-using-the-general-linear]] — GLM with short-separation, 단일시행 분석 기준.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — 위 방법의 다중 모달 확장(tCCA).
- [[kirilina-2012-the-physiological-origin-of]] — 과제 유발 전신 아티팩트의 해부·생리적 출처.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS 틀.
- [[yucel-2021-best-practices-for-fnirs]] — 보고 지침·체크리스트.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 분석 파이프라인에 따른 재현성.
- [[wu-2022-rapid-learning-of-a]] — 신생아 응용.
- [[concept-digital-therapeutics]] — 휴대형 측정이 필요한 분야.
- [[concept-transcranial-electrical-stimulation]] — 비침습 자극 효과를 읽는 도구로서의 fNIRS.
- [[concept-interoception]] — SPA-fNIRS가 다루는 뇌–몸 상호작용.
- [[overview-fnirs-methodology]] · [[overview-fnirs-hrf-analysis]] · [[overview-fnirs-event-related-analysis]] — fNIRS 특집 종합 3편.
- [[concept-diffuse-optical-tomography]] — 고밀도 DOT hub.
- 2026-11-30 추가 12편은 `### 2026-11-30 추가` 절에 있다.
- 2026-11-29 추가 논문 30편은 위 `### 2026-11-29 특집 확장` 절에 주제별로 연결돼 있다.
