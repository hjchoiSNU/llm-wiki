---
title: "Improved physiological noise regression in fNIRS: A multimodal extension of the General Linear Model using temporally embedded Canonical Correlation Analysis (von Lühmann 2020)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2020 NeuroImage. Improved physiological noise regression in fNIRS- A multimodal extension of the General Linear Model using temporally embedded Canonical Correlation Analysis.pdf"
authors: [Alexander von Lühmann, Xinge Li, Klaus-Robert Müller, David A. Boas, Meryem A. Yücel]
year: 2020
journal: "NeuroImage 208:116472 (2020-03). DOI: 10.1016/j.neuroimage.2019.116472"
---

> [!takeaway] 연구 방향 관점의 핵심
> [[von-luehmann-2020-using-the-general-linear|GLM with short-separation]]의 **후속·확장판**. short-separation 채널만 nuisance regressor로 넣던 표준 GLM에, **혈압·PPG·호흡·가속도계·SS fNIRS를 시간지연(temporal embedding)까지 포함해 CCA로 묶은 regressor**를 넣으면 HRF 복원이 모든 지표에서 좋아진다 — 특히 대비대잡음비가 낮은 **단일시행**에서 F-Score가 HbO 최대 **3.25배**. 섭식·음식 cue·[[concept-digital-therapeutics|DTx]] 연구에 가져갈 실무 결론은 두 가지: (1) 보조 신호를 다 못 모으면 **SS fNIRS + 머리 가속도계** 두 가지만으로 최적치의 4% 이내에 도달하므로, 이 둘은 기본 장비로 갖출 것; (2) 앉아서 움직임이 적은 실험에서도 가속도계가 성능을 유의하게 올렸다 — 식사·씹기·자세 변화가 끼는 섭식 과제라면 더욱 필요하다. 단, 활성 채널이 늘어난 만큼 **위양성도 SS 단독보다 높다**(FPR HbO 14% vs 4%)는 점을 해석에 함께 적어야 한다.

# Improved physiological noise regression in fNIRS: A multimodal extension of the General Linear Model using temporally embedded Canonical Correlation Analysis

- **저널/연도**: NeuroImage 208:116472 (2020년 3월). PMC author manuscript, CC BY-NC-ND.
- **소속**: Boston University Neurophotonics Center · MGH Martinos Center · TU Berlin Machine Learning(Müller; 고려대 뇌공학과·Max Planck Informatics 겸직). 교신 Meryem A. Yücel, Alexander von Lühmann.
- **코드**: github.com/avolu/tCCA-GLM 공개, HOMER3에 구현 예정이라고 명시.

## 한 줄 요약
SS 회귀 GLM이 다루지 못하는 **비순간적·비일정 결합(시간지연을 두고 퍼지는 전신 생리)**과 **여러 보조 신호의 최적 활용** 문제를, 보조 신호를 시간 임베딩한 뒤 **정규화 CCA**로 fNIRS와 최대 상관인 잠재 성분을 뽑아 nuisance regressor로 쓰는 "GLM with tCCA"로 풀었다. 14명 안정상태 데이터 + 합성 HRF와 실제 시각자극 데이터에서 GLM with SS보다 Corr(HbO 최대 +45%), RMSE, F-Score(HbO 최대 3.25배), 활성 p-value, 잡음 바닥 파워 스펙트럼 모두 유의하게 개선됐다.

## 핵심 내용

### 배경 — GLM with SS가 남긴 문제
- fNIRS 신호는 피질 신호와, 흔히 더 큰 **두피·두개골 표층의 전신 생리 신호**(심박·호흡·저주파 진동에 따른 혈압 변동, 몸 움직임·자세)가 섞인 것. 현 best practice는 ~10 mm 간격 **short-separation 검출기**로 두피 혈역학을 따로 재 GLM regressor로 빼는 것([[von-luehmann-2020-using-the-general-linear]]가 BCI·단일시행 쪽에 이식한 그 방법).
- 움직임은 광학 탈착(optode decoupling) 아티팩트 외에, **간접적·비순간적으로** 혈압 변화나 자세 변화 후 혈액 고임 같은 생리적 간섭도 만든다. 무선·경량 웨어러블로 탈착 아티팩트는 줄었지만, 걷기·자전거 같은 자연 환경 측정이 늘면서 **움직임 유발 전신 간섭은 오히려 커진다**.
- 표준 GLM이 직접 다루지 못하는 세 가지 신호 특성:
  1. **비순간적·비일정 결합** — 심장·움직임 유발 혈압 변동이 혈관 경로를 따라 퍼지며 센서마다 **다른 시간지연**으로 간섭한다.
  2. **생리 잡음의 강한 상관** — 심장·호흡·Mayer wave 진동은 모든 채널에 걸쳐 높게 상관.
  3. **기저 생리 과정 간 통계적 의존성** — 자율신경계에 의한 상호 조절.
- 저자들은 앞서 이 문제를 GLM 밖에서 다루는 비지도 BSS 틀(가속도계 기반 움직임 유발 생리 아티팩트 제거, **BLISSA2RD**, von Lühmann 2019 — 위키 미수록)을 냈고, 여기서는 그 장점(다중 모달리티, 시간 임베딩 CCA)을 **지도식 GLM 안으로** 가져온다.

### 방법 — GLM with tCCA
- 기본 GLM은 Y = Gβ + E, β̂ = (GᵀG)⁻¹GᵀY. HRF는 Gaussian 기저함수열(σ와 간격 ~0.5 s)로, drift는 3차 다항식으로 모델링.
- **기존(GLM with SS)**: 생리 nuisance 성분 = SS 채널 신호들의 가중합.
- **제안(GLM with tCCA)**: 생리 nuisance 성분 = 보조 신호에서 tCCA로 찾은 **잠재 성분**들의 가중합. 절차:
  1. 보조 신호 J개를 행렬 Z로 모은다 — **SS fNIRS, 혈압(BP), 호흡(RESP), 손가락 PPG, 머리 가속도계(ACCEL)** 등 종류·개수 제한 없음.
  2. **시간 임베딩**: Z에 τ_d = d·Δt (d = 0…D)만큼 지연시킨 사본을 이어 붙여 Z_t ∈ ℝ^{T×(D+1)J}를 만든다. 보조 신호가 fNIRS보다 **앞선다**(인과성)는 가정으로 보조 신호만 지연.
  3. Z_t와 fNIRS Y 사이에서 **정규화 CCA** 수행 — 공분산 행렬을 shrinkage(λ는 Ledoit-Wolf 방식으로 해석적으로 결정)해 고차원·채널 간 고상관에서의 불안정을 막는다.
  4. 정준상관이 **임계값 ρ_thresh를 넘는 보조 성분만** GLM regressor로 사용 → 과적합·계산량 감소.
- tCCA를 거치는 이점(보조 신호를 GLM에 직접 넣는 것 대비): **regressor 직교성 보장, 차원 축소, 상관 임계값에 의한 regressor 잡음 제거**를 동시에 얻는다.
- 구현: HOMER2 `hmrDeconvHRF_DriftSS`(trange −2–17 s, 3차 drift). tCCA 조건은 SS 회귀 플래그를 끄고 tCCA regressor를 넣으며, SS 조건은 상관 최고 SS 채널 회귀를 켠다.

### 검증 데이터
- **참가자**: 건강한 성인 14명(21 ± 2세, 남 11/여 3, 오른손잡이 10), BU IRB.
- **장비**: TechEn CW6(690·830 nm), 50 Hz. 후두엽 위 프로브 — source 8개, long-separation 검출기 12개(~3 cm), **SS 검출기 2개(~1 cm)** → long-separation 26채널 + SS 2채널. 저자들은 SS 2채널이 프로브 아래 두피 전신 변화를 대표한다고 **가정**했다.
- **보조 기록**(BIOPAC MP160, 50 Hz 동시): 오른 검지 PPG, 흉부 호흡 벨트, 오른 엄지 혈압 파형, 머리띠에 고정한 3축 가속도계.
- **(1) 합성 ground truth**: 안정상태 5분을 150 s씩 두 fold로 나눠 2-fold 교차검증. 테스트 fold의 **무작위 절반 채널**에 감마 함수 HRF(time-to-peak 6 s, 길이 16.5 s)를 무작위 ISI로 얹어 6–8 시행 생성. 진폭 3단계:

  | 조건 | 690 / 830 nm 변화 | HbO 최고 | HbR 최고 |
  |---|---|---|---|
  | HRF 100 | +1% / −2% | 0.66 μM | −0.23 μM |
  | HRF 50 | +0.5% / −1% | 0.33 μM | −0.11 μM |
  | HRF 20 | +0.2% / −0.4% | 0.13 μM | −0.05 μM |

- **(2) 실제 과제**: 12 Hz 반전 radial 체커보드 10 s, 휴식 5–10 s(회색 화면). 처음 5명 24시행, 나머지 10시행. 중앙 점 밝기 변화에 버튼 반응으로 주의 유지.
- **전처리 공통**: 채널 pruning(`hmrPruneChannels`, SNR 5) → 25 Hz로 맞춤 → OD 변환·움직임 시행 제거(`hmrMotionArtifact`) → 0.5 Hz zero-phase 저역 → MBLL(PPF 6), 보조 신호는 z-score. CCA 필터는 **훈련 fold에서 학습해 테스트 fold에 적용**.
- **지표**: HRF 정답 대비 RMSE·Pearson Corr(단일시행별 평균, 시행 평균 HRF 두 방식), **F-Score**(채널별 기저선 −2–0 s vs 최고 5–10 s paired t-test, p < 0.05로 TP/FP/FN 판정), 실제 데이터에서는 활성 채널 수·p-value, 그리고 raw 50 Hz intensity의 대역별 파워 스펙트럼.

### 파라미터 선택 가이드
- 탐색 공간 **1,320점**: Δt ∈ {0.08, 0.16, …, 0.96 s}, τ_D ∈ {0, 1, …, 10 s}, ρ_thresh ∈ {0, 0.1, …, 0.9}. 제약 근거는 인과성, 결합 지연 ≤ 10 s, 최소 Δt는 장비 표본률(대개 ≤ 25 Hz)로 제한.
- 목적함수: RMSE·Corr·F-Score를 HbO·HbR 각각 min-max 정규화해 동일 가중으로 합산하고, HRF 진폭 3단계 × (단일시행/시행 평균) 6조건을 모두 더한 전역 목적함수로 최적화.
- **권장 영역**: Δt ≥ 0.08 s, **1.5 s ≤ τ_D ≤ 4 s, ρ_thresh ≤ 0.5**. **전역 최적 = Δt 0.08 s, τ_D 3 s, ρ_thresh 0.3**.
- **피해야 할 영역**: τ_D > 7 s, ρ_thresh > 0.5(regressor 수가 급감).
- FPR까지 목적함수에 넣으면 두 번째 최적 **Δt 0.64 s, τ_D 2 s, ρ_thresh 0.4** — FPR은 약간 낮아지고 TPR은 줄어든다(특히 HRF 20%).
- 최대 지연 ≤ 4 s는 수 초보다 긴 비순간 결합을 갖는 전신 과정이 알려져 있지 않다는 점에서 생리적으로 타당하다고 저자들이 해석. 이전 BLISSA2RD 연구의 가속도계–fNIRS 교차상관 최적 지연(< 2 s, 정점 ~0.6 s)과도 맞는다.
- 교차검증으로 고른 값이므로 **피험자·데이터셋 간 일반적 경험칙**이며, 개별 오프라인 분석에서는 데이터별 최적화로 더 나아질 수 있다 → 본문 비교 결과는 **보수적 하한 추정**이라고 저자들이 명시.

### 보조 신호 종류별 기여 (HRF 50%, 단일시행 대표 결과)
- **모든 보조 신호를 넣을 때가 최적**(Corr·F-Score 최대, RMSE 최소).
- 한 가지만 쓸 수 있다면 **SS fNIRS가 가장 유용** — 전체 대비 Corr 최대 −11%, F-Score −14%, RMSE +19%.
- 그래도 **SS만 넣은 tCCA가 SS만 넣은 표준 GLM보다 유의하게 우수**: Corr +13%/+5%, RMSE −29%/−14%, F-Score +31%/+34% (HbO/HbR). 즉 같은 입력이라도 **시간 임베딩 + CCA만으로 이득**이 있다.
- 두 가지라면 **가속도계**를 다른 어느 한 신호와 짝지어도 단일 신호보다 유의하게 좋았고, SS를 두 번째로 더해도 마찬가지. **SS fNIRS + ACCEL 조합은 전체 신호 최적치보다 4%만 낮다**.
- 가속도계 기여는 앉아서 머리 움직임이 적은 전통적 실험에서도 나타났다 — 저자들은 급격한 움직임 아티팩트로 잡히지 않는 **머리 움직임·자세/방향 변화가 만드는 fNIRS 비정상성**을 가속도계가 보완적으로 포착하기 때문으로 해석한다. 각 신호의 기여는 패러다임에 따라 달라질 수 있다(움직이는 피험자에서는 가속도계가 특히 중요).
