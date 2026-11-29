---
title: fNIRS (functional near-infrared spectroscopy, 기능적 근적외선 분광법)
type: concept
created: 2026-11-29
updated: 2026-11-29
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

### 위키 공백
- 위양성·위음성 종합 리뷰(Tachtsidis & Scholkmann 2016)와 움직임 보정 비교(Brigadoi 2014)는 우선순위로 골랐지만 PDF 미확보로 미수록.
- 섭식·음식 cue를 fNIRS로 잰 원 연구는 아직 위키에 없다.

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
