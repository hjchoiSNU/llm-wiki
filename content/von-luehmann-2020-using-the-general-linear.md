---
title: "Using the General Linear Model to Improve Performance in fNIRS Single Trial Analysis and Classification: A Perspective (von Lühmann 2020)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2020 Front. Hum. Neurosci. Using the General Linear Model to Improve Performance in fNIRS Single Trial Analysis and Classification- A Perspective.pdf"
authors: [Alexander von Lühmann, Antonio Ortega-Martinez, David A. Boas, Meryem Ayşe Yücel]
year: 2020
journal: "Frontiers in Human Neuroscience 14:30 (2020-02-18). DOI: 10.3389/fnhum.2020.00030"
---

> [!takeaway] 연구 방향 관점의 핵심
> fNIRS를 인간 섭식·[[concept-digital-therapeutics|DTx]] 연구에 쓸 때 **결과의 절반은 전처리에서 결정된다**는 방법론 논문. 핵심 처방은 두 가지 — (1) **short-separation 채널(~8 mm)을 반드시 함께 측정**해 두피 혈류·전신 생리를 nuisance regressor로 빼낼 것, (2) 시행 평균이 아니라 **GLM으로 개인·채널 특이 HRF를 학습한 뒤 그 가중치 β를 단일시행 특징으로 쓸 것**. 이렇게 하면 이진 분류 정확도가 평균 **+7.4%p** 올랐다. 섭식 연구 맥락에서 특히 중요한 경고가 있다: **음식 cue·식사·각성 같은 조작은 두피 혈류와 전신 생리 자체를 바꾸므로**, 전신 생리를 빼지 않으면 "뇌 반응"이 아니라 자율신경 반응을 측정하고도 분류 정확도는 오히려 좋아 보일 수 있다.

# Using the General Linear Model to Improve Performance in fNIRS Single Trial Analysis and Classification: A Perspective

- **저널/연도**: Frontiers in Human Neuroscience 14:30 (2020-02-18). Hypothesis and Theory 논문, Brain-Computer Interfaces 섹션.
- **소속**: Boston University Neurophotonics Center(Boas·Yücel) · TU Berlin Machine Learning. 교신 Alexander von Lühmann, Meryem Ayşe Yücel.

## 한 줄 요약
fNIRS 기반 BCI·단일시행 분석이 기계학습 쪽은 정교해진 반면 **전처리는 단순한 관행에 머물러 있다**고 지적하고, 신경영상에서 표준인 **GLM + short-separation 회귀**를 교차검증 안으로 올바르게 편입하는 방법을 제시 — 합성 ground truth 데이터로 HRF 복원 정확도와 분류 정확도가 모두 개선됨을 보였다.

## 핵심 내용

### 배경 — 무엇이 문제였나
- fNIRS는 근적외선으로 피질의 **HbO·HbR 농도 변화**를 재는 비침습 광학 기법. 휴대성·안전성·생태적 타당도가 높고 저렴해 실생활 측정에 적합하지만 **침투 깊이와 공간해상도가 낮다**.
- EEG에는 BCI 성능 최적화를 위한 **best-practice 전처리 레시피**가 확립돼 있으나 fNIRS에는 없다. 그 결과 특징 추출·분류기는 최신인데 전처리는 "대역통과 후 시행 평균" 수준에 머문다.
- 가장 큰 혼입원은 **전신 생리**(두피 혈류, 심박, 호흡, Mayer wave) — 뇌 신호와 섞여 대비대잡음비를 떨어뜨린다.
- 신경영상(fMRI·fNIRS)에서는 **GLM**으로 피험자·채널·과제 특이 HRF를 추정하고 독립적 nuisance regressor로 생리 혼입을 분리하는 것이 표준인데, BCI 쪽에서는 거의 쓰이지 않았다.

### 제안하는 파이프라인 — GLM with SS
GLM의 설계행렬 **G**는 세 묶음으로 구성된다.
1. **HRF regressor**: 각 자극 시점마다 반복되는 **Gaussian 기저함수열**(표준편차 0.5 s, 평균 간격 0.5 s). 추정된 HRF는 가중 기저함수들의 합.
2. **Short-separation(SS) regressor**: 대상 long-separation 채널과 **상관이 가장 높은 SS 채널** 신호 1개 — 전신 생리·두피 성분의 독립적 측정치.
3. **Drift regressor**: 1차 다항식(기저선 변동).

해는 선형 최소제곱 β̂ = (GᵀG)⁻¹GᵀY. 구현은 HOMER의 `hmrDeconvHRF_DriftSS`.

**교차검증 안에서의 2단계 절차(누설 방지가 핵심)**:
- **Step 1 (훈련 데이터)**: 테스트 구간의 샘플을 제외하고(설계행렬의 해당 행도 0으로), 시계열의 시간 구조는 유지한 채 GLM을 푼다 → 조건별·채널별 **개인 특이 HRF 추정치**를 얻는다. 테스트 데이터 정보가 전혀 들어가지 않는다.
- **Step 2 (훈련·테스트 공통)**: Step 1에서 학습한 HRF를 **regressor로 삼아** 각 단일시행의 반응을 추정. 그 **가중치 β 하나**가 새 특징이 된다.

### 검증 설계 — ground truth가 있는 합성 데이터
- **실측 안정상태 fNIRS**: 건강한 성인 13명(평균 연령 30 ± 17세)에게서 10분, 과제 없음. 장비는 long-separation 채널 48개 + **SS 검출기 8개(~8 mm 간격)**. BU IRB 승인.
- 여기에 **AFNI GAM 함수로 만든 합성 HRF**를 무작위 자극 간격으로 더해 **정답을 아는 데이터**를 만들었다(14명분 48채널).
- 전처리: 0.5 Hz 저역(zero-phase Butterworth, 유효 6차) → modified Beer-Lambert(부분 경로길이 인자 6)로 농도 변환. detrending은 (A) no-GLM에서는 시행별 선형 적합 차감, (B) GLM에서는 1차 다항 regressor로 처리.
- 비교 대상 두 파이프라인: **no-GLM**(자극 −2 s ~ +15 s 구간을 단일시행 HRF로 사용, 관행적 방식) vs **GLM with SS**.
- 분류: **shrinkage 정규화 LDA**(rLDA). 각 fold 안에서 훈련 데이터의 r² 상위 **25개 특징 자동 선택**. (문헌 조사상 fNIRS BCI에서 rLDA 39%, SVM 26%로 가장 많이 쓰인다.)

### 결과
- **HRF 복원**: GLM with SS로 추정한 단일시행 HRF가 정답과의 상관 **0.90 ± 0.15**(no-GLM은 0.73 ± 0.25). RMSE도 함께 개선되며, 모든 시행·피험자에 걸쳐 유의(paired t-test, P ≪ 10⁻³).
- **특징 분리도**: BCI에서 흔히 쓰는 average·slope·peak·peak-to-peak 네 특징 모두 GLM with SS 후에 **정답에 더 가깝고** 조건 간 분리가 좋아졌다 — Cohen's d와 점이연 상관(r²) 모두 증가.
- **새 특징 β**: 개인·채널 특이 HRF의 가중치 β는 기존 특징들의 정보를 **하나로 통합**한다. 분류 정확도가 가장 높았고, 동시에 **어떤 특징을 고를지에서 오는 편향·차선 선택 위험을 줄인다**.
- **분류 정확도**: 모든 특징 유형·피험자에 걸쳐 GLM with SS가 no-GLM 대비 평균 **+7.4%p**.

### 저자들이 붙인 중요한 경고
- **"전신 생리가 정확도를 올려줄 수 있다"는 함정**: 이 연구의 합성 데이터에는 과제 유발 전신 변화가 없다. 실제 상황에서는 과제가 **뇌 혈역학과 시간 동기된 표층 혈류 변화**를 만들 수 있고, 분류기는 가용한 모든 정보를 쓰므로 이 **생리 성분이 정확도를 올려버린다**. 그러나 이는 제약된 패러다임 밖(달리기 중 움직임 아티팩트, 정서 상태에 따른 두피 혈역학 변화)에서는 성능을 급격히 떨어뜨린다 → 실세계 일반화를 원하면 반드시 제거해야 한다.
- **비활성 채널의 위양성**: 조건 간 차이가 없는 채널에서도 학습된 HRF regressor가 단일시행 추정치에 **고정된 모양**을 강제해, 무작위 신호끼리 오히려 더 비슷해 보이게 만들 수 있다. 처방은 **채널·특징 선택**(훈련 데이터에서 통계검정으로 조건 간 유의한 채널만 사용).

### 한계
- **관점(Perspective) 논문**이며 검증은 **합성 HRF를 얹은 안정상태 데이터** 기반 — 실제 과제 데이터에서의 이득은 직접 측정되지 않았다.
- 피험자 13–14명, 성인 대상. 유아·신생아처럼 HRF 모양과 머리 광학 특성이 다른 집단으로의 이전은 별도 검증이 필요하다.
- 실시간(온라인) 구현은 논의 수준에서만 제시.

## 관련 페이지
- [[wu-2022-rapid-learning-of-a]] — 신생아 음운 학습 fNIRS 연구. 혼합효과 모형으로 시행 평균 진폭·latency를 분석했는데, 본 논문 기준으로는 **short-separation 회귀를 더하면 전신 생리 혼입을 더 걷어낼 수 있는** 사례.
- [[concept-digital-therapeutics]] — 휴대형·실생활 측정이 핵심인 분야. fNIRS의 생태적 타당도와, 그 대가로 치러야 하는 전신 생리 제거 문제가 함께 걸린다.
- [[concept-joint-brain-behaviour-modelling]] — 신경-행동 결합 모델링에서 **디코딩 정확도만으로 모델을 믿으면 안 된다**는 경고와 같은 논지: 여기서도 높은 분류 정확도가 생리 혼입에서 올 수 있다.
- [[concept-transcranial-electrical-stimulation]] — 비침습 자극의 효과를 재는 읽기 쪽 짝. 자극 중·후 혈역학 측정에 fNIRS가 쓰일 때 본 논문의 전처리 기준이 적용된다.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — 같은 그룹의 후속 방법. 이 논문의 GLM with SS를 기준선으로 삼고 보조 신호(SS·혈압·PPG·호흡·가속도계)를 시간 임베딩 CCA로 묶어 nuisance regressor를 개선(단일시행 F-Score 최대 3.25배).
- [[kirilina-2012-the-physiological-origin-of]] — '과제 동기 전신 성분이 정확도를 부풀린다'는 경고의 생리적 근거. 이마 두피 정맥이 교감신경 반응으로 HbO 아티팩트를 만든다.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS. short-separation만으로는 전신 성분(PaCO2·MAP·자율신경)을 다 잡지 못하므로 전신 생리 신호를 함께 재자는 보완 관점.
- [[yucel-2021-best-practices-for-fnirs]] — 같은 그룹의 fNIRS 보고 지침. 'GLM까지 교차검증 안에' 권고가 이 논문의 처방을 채택.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 38개 팀 many-analyst 연구. 결과가 잘 맞은 팀일수록 GLM(92.3% vs 78.3%)과 short-separation 회귀(77.0% vs 69.5%)를 더 많이 썼다.
- [[concept-fnirs]] — fNIRS hub: 신호 혼입, 혼입 제거 방법의 발전 순서, 재현성, 섭식 연구 적용.
- [[santosa-2018-the-nirs-brain-analyzir]] — AnalyzIR 툴박스: AR-IRLS GLM·mixed-effects·ROC 파이프라인 비교, "움직임 보정보다 robust 통계" 입장.
- [[ward-2026-full-model-optimisation-of-the]] — 파이프라인 자동 최적화(PSO). ⭐ HbO 단독 block 평균 판정기라 가설 확인 쪽으로 최적화될 위험.
- [[obrien-2024-ninjanirs-an-open-hardware]] — 오픈 하드웨어 착용형 전두피 HD-fNIRS(ninjaNIRS), GLM + Gaussian 기저 + SS 회귀 시연.
- [[middell-2026-cedalion-tutorial-a-python-based]] — Python fNIRS/DOT 분석 프레임워크 Cedalion(GLM·SS·tCCA·DOT 재구성·ML).
- [[naseer-2015-fnirs-based-brain-computer-interfaces]] — 2004–2014 fNIRS-BCI 리뷰: band-pass + HbO 평균·기울기 + LDA가 주류였던 관행.
- [[gagnon-2011-improved-recovery-of-the]] — SS 회귀와 HRF(Gaussian 기저 SD·간격 0.5 s)를 동시에 추정하는 방식의 원형. 두 단계(SS 먼저 빼기) 방식은 HRF를 과소추정.
- [[yucel-2015-short-separation-regression-improves]] — 같은 lab. 실제 통증·finger tapping 과제에서 SS 회귀 유무가 HbO 부호(비활성 → 활성)와 국소화를 바꾼 근거.
