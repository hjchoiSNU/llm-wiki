---
title: "Autoregressive model based algorithm for correcting motion and serially correlated errors in fNIRS (Barker 2013)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2013 Biomed Opt Express. Autoregressive model based algorithm for correcting motion and serially correlated errors in fNIRS.pdf"
authors: [Jeffrey W. Barker, Ardalan Aarabi, Theodore J. Huppert]
year: 2013
journal: "Biomedical Optics Express 4(8):1366–1379 (2013-08-01; online 2013-07-17). DOI: 10.1364/BOE.4.001366"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]] GLM을 **보통 최소제곱(OLS)으로 풀면 "p = 0.05"가 실제로는 위양성률 32–43%** 를 뜻했다(명목의 7–8배). 원인은 빠른 표본화가 만든 시간상관(serial correlation)과 움직임 이상치다. **AR-IRLS**(잔차 AR(P) 백색화 + Tukey bisquare 가중 반복)는 실제 아동 자료에서 이를 5–9%로 낮췄고, 움직임이 없을 때도 손해가 없었다. 실무 처방: 식사·씹기·아동·임상군처럼 움직임이 섞이는 섭식 fNIRS의 1수준 통계는 OLS 대신 AR-IRLS(또는 동등한 prewhitening + robust 회귀)로 한다. 단, baseline shift가 심하면 AR-IRLS도 위양성률을 **과대**추정(보수화)하므로 shift는 전처리에서 잡는 편이 낫다.

# Autoregressive model based algorithm for correcting motion and serially correlated errors in fNIRS

- **저널/연도**: Biomedical Optics Express 4(8):1366–1379. 2013-04-25 접수, 2013-06-07 수정, 2013-06-08 수락, 2013-07-17 온라인 게재.
- **소속**: University of Pittsburgh Radiology·Bioengineering, GRAMFC(Université de Picardie-Jules Verne). 교신 Jeffrey W. Barker. NIH 5R01EB013210 지원. 이후 [[santosa-2018-the-nirs-brain-analyzir]](AnalyzIR)의 기본 통계 모형이 된 알고리즘의 원 논문이다.

## 한 줄 요약
fNIRS GLM(FIR deconvolution과 canonical 회귀 둘 다)을 **AR(P) prewhitening(차수는 BIC 최소) + 반복 재가중 최소제곱(IRLS, Tukey bisquare)** 으로 푸는 AR(P)-IRLS를 제안하고, 합성 AR(5) 잡음(움직임 없음/spike/shift)과 **3–5세 아동 22명의 실제 "resting" 자료**에 합성 반응을 넣은 ROC 분석으로 OLS, AR(1)-OLS, Wavelet-OLS, Spline-OLS와 비교했다. OLS는 명목 p = 0.05에서 실제 위양성률이 32–43%였고, AR(P)-IRLS는 실제 자료에서 위양성률을 명목 수준 가까이 통제하며 부분 AUC도 가장 높았다.

## 핵심 내용

### 배경
- fNIRS의 두 큰 잡음원은 **전신 생리**(심박·호흡·혈압 진동)와 **움직임 아티팩트**(optode·캡이 두피에서 미끄러짐)다. 아동·영아 연구는 캡을 느슨하게 써서 움직임이 특히 흔하다.
- 기존 움직임 보정(PCA, spline, wavelet, Kalman)은 전처리 단계이며 주관적 조정이 들어간다. [[cooper-2012-a-systematic-comparison-of]]에서는 spline과 wavelet이 가장 좋았다.
- fNIRS는 10 Hz 이상으로 빠르게 표본화하는데 생리 진동은 느리다. 그래서 이웃 시점의 오차가 강하게 상관한다(serially correlated error). 움직임은 정규분포를 벗어난 **이상치**를 만든다. 둘 다 GLM의 "시점 간 독립" 가정을 깨 **type I 오류를 부풀린다.**
- fMRI(SPM8)는 ReML 안에서 전역 AR(1)만 추정한다. fMRI는 TR이 2–3 s라 시간상관 문제가 덜하고 voxel 수(약 122,880)가 많아 voxel마다 AR을 맞추기 어렵기 때문이다. fNIRS는 표본화가 빠르고 채널 수가 적어 이 근사가 맞지 않는다고 저자들은 본다.

### 알고리즘 — AR(P)-IRLS
- **AR prewhitening**: 잔차를 AR(P) 모형 εₜ = Σφᵢεₜ₋ᵢ + ηₜ로 맞추고, 필터 f = [1, −φ₁, …, −φ_P]를 자료 y와 설계행렬 X의 각 열에 똑같이 적용한다(Cochrane–Orcutt의 일반화). 차수 P는 **BIC(P) = −2LL + P ln(n)** 을 최소화해 고른다.
- **IRLS**: 백색화된 잔차에 **Tukey bisquare** 가중 w(r) = (1 − (r/κ)²)² (|r| < κ), 0 (|r| ≥ κ)을 준다. 조정 상수 **κ = 4.685**는 이상치가 없을 때 통계 효율 95%를 보존한다. 더 강건하게 하려면 효율 85% 수준까지 낮출 수 있다 → 조정 모수가 하나이고 객관적으로 정할 수 있다.
- **절차(채널마다)**: ① OLS로 초기화 → ② 잔차에 AR(P) 적합(BIC 최소 P) → ③ 백색화 필터 생성 → ④ y와 X에 필터 적용 → ⑤ IRLS(β 변화 < 1%까지 가중 갱신 반복) → ⑥ β 변화 < 1%가 될 때까지 ②–⑤ 반복.
- AR 계수 추정 자체도 움직임에 끌리지 않게, 순방향·역방향 예측오차를 bisquare 가중 최소제곱으로 최소화하도록 고쳤다.
- 검정: contrast 벡터 c로 t = cᵀβ / √(cᵀcov(β)c). FIR 모형에서는 기대 정점 시간창에 1을, canonical 모형에서는 관심 조건 열에 1을 둔다.
- 계산 시간: 24채널 × 1500점 한 피험자 기준 canonical 3 s, deconvolution 20 s(2.9 GHz Xeon 단일 코어). MATLAB `filter`와 `robustfit`로 구현 가능.

### 시뮬레이션 자료
- **합성 잡음**: MATLAB Econometrics toolbox로 **AR(5)** 과정, SD 0.05 μM. AR 계수는 실제 자료에서 AR(5)를 맞춘 피험자 중앙값(HbO용·HbR용 두 세트, 자료의 절반씩).
- **합성 움직임**: spike 5–10개(Laplace 함수, 진폭 0.25–1 μM, 척도 b 0–1.5 s) 또는 shift 1–3개(DC ±0.125–0.5 μM, 0.25–1.5 s 선형 전이). 모두 균등분포 무작위.
- **과제**: 짧은 과제(1 s 자극 15회, 20 s마다)와 긴 과제(10 s 자극 10회, 30 s마다). canonical HRF와 합성곱한 반응 **정점 0.01–0.10 μM**, HbR에는 절반 진폭. 진폭마다 > 100,000 채널, 정확히 절반에 반응 삽입.

### 실제 자료
- 건강한 **아동 22명(3–5세)**, 약 3분 "resting"(디즈니 영상 시청, 과제 cue 없음). 690·830 nm, **4 Hz**, 전전두 **24 SD 측정**. MBLL 외 전처리 없음. SS 채널 언급 없음.
- 300 s 설계를 담으려고 각 채널을 자기 자신과 이어 붙였다. event(1 s on/19 s off, 15회)와 block(10 s on/20 s off, 10회) 반응(HbO 0.01–0.1 μM, HbR 절반)을 무작위 절반 채널에 넣었다. 피험자마다 200 세트(> 100,000 채널).
- BIC가 고른 AR 차수(하위 사분위/중앙값/상위 사분위): **HbO 5/7/9, HbR 3/5/8**. 4/5, 1, 4/3, 2 Hz로 내려 표본화하면 중앙 차수가 표본화율과 함께 커졌다.

### 비교 방법과 지표
- OLS(움직임 보정 없음), AR(1)-OLS, **Wavelet-OLS**(HOMER2 `hmrMotionCorrectWavelet`, IQR 1.5), **Spline-OLS**(HOMER2 `hmrMotionCorrectSpline` + `hmrMotionArtifactByChannel`; AMPThresh 0.5, tMotion 0.5 s, tMask 2 s는 Cooper 2012를 따름, SDThresh는 Cooper의 12–20 사이인 16), AR(P)-IRLS.
- 지표: **부분 AUC(AUC₀.₀₅)** — 위양성률 0.05까지 ROC 적분. 무작위 = 0.00125, 완벽 = 0.05. 표준오차는 bootstrap 1000회. 그리고 **추정 p값 대비 실제 위양성률** 그림(type I 통제).

### 결과
- **백색화**: 예시 신호에서 BIC가 AR(2)를 골랐고, 백색화 뒤 자기상관이 크게 줄었으며 spike·shift가 이상치로 드러나 IRLS에서 거의 0 가중을 받았다.
- **FIR(deconvolution) ROC(반응 0.04 μM)**:
  - 움직임 없는 합성(AR/None): 모든 방법 비슷. AR(1)-OLS와 AR(P)-IRLS가 OLS보다 작지만 유의하게 높음.
  - spike(AR/Spike): **AR(P)-IRLS 최고**, 다음 Wavelet-OLS.
  - shift(AR/Shift): AR(P)-IRLS가 다른 방법보다 훨씬 높음. Spline-OLS는 OLS보다 약간 높음.
  - **실제 아동 자료: OLS보다 유의하게 나은 것은 AR(P)-IRLS뿐.** Wavelet-OLS는 HRF 그림에서는 아티팩트를 지운 것처럼 보였지만(Fig. 2) ROC에서는 통계적 이득이 없었다.
- **type I 오류(FIR)**: OLS는 모든 조건에서 명목 p = 0.05일 때 실제 위양성률 **33–43%**(7–8배). Wavelet-OLS·Spline-OLS의 type I은 OLS와 비슷했다. AR(1)-OLS는 크게 줄였지만 실제 자료에서 여전히 **block 17%, event 11%**. AR(P)-IRLS는 움직임 없는 합성과 실제 자료에서 통제가 정확했고, 합성 spike·shift에서는 type I을 **과대**추정했다(보수적).
- **canonical 회귀**: 움직임 없는 합성에서는 비슷. spike에서 AR(P)-IRLS 최고(다음 wavelet), shift에서 큰 우위. 실제 자료에서 AR(1)-OLS는 event에서 개선·block에서 악화, AR(P)-IRLS는 둘 다 중간 정도 개선. OLS의 위양성률은 **32–38%**. 실제 자료에서 AR(1)-OLS와 AR(P)-IRLS의 type I 통제는 비슷했고, AR(P)-IRLS는 shift 합성에서 과대추정.
- **반응 크기 의존성**: 위양성률은 반응 크기가 아니라 잡음 구조에 좌우됐다. AR(P)-IRLS의 AUC 이득은 CNR 중간 범위에서 가장 컸다(CNR이 아주 낮거나 높으면 모든 방법이 무작위/완벽에 수렴). 시험한 모든 조건에서 AR(P)-IRLS의 AUC₀.₀₅ ≥ OLS.
- 초록 수치: 실제 자료에서 OLS 위양성률은 **최대 37%**, AR(P)-IRLS는 **5–9%**.

### 저자 주장
1. AR(P)-IRLS는 시간상관(AR 백색화)과 움직임 이상치(IRLS)를 한 번에 다루며, spline·wavelet 전처리보다 움직임이 있을 때 더 낫다.
2. 움직임이 없을 때 손해가 없으므로 **"보정이 필요한가"를 주관적으로 판단하지 않고 모든 자료에 적용할 수 있다.**
3. AR(1)로는 type I 통제가 부족한 경우가 있다. 표본화율이 4 Hz보다 높으면 문제가 더 커질 것이다. 적응적 AR 차수는 계산 부담이 작아 표준 분석에 넣을 만하다.

### 한계
- 합성 spike·shift에서 type I 과대추정: 심한 움직임(특히 shift)이 AR 모형의 정상성 가정을 깨거나, 점근 공분산 추정(Eq. 13)이 무너진 탓일 수 있다. 실제 자료에서는 문제가 없었다. shift를 전처리에서 제거·식별하면 개선될 수 있다고 저자가 제안.
- Wavelet·spline 변수(IQR 1.5, SDThresh 16)가 이 자료에 최적이 아니었을 수 있다고 저자가 인정. 다양한 조건·집단에서 ROC 비교가 더 필요하다.
- 실제 자료는 SS 채널 없는 아동 전전두 3분 자료를 이어 붙인 것이고, 반응은 합성이다. **과제 연동(task-locked) 움직임**은 다루지 않았다.
- 지표가 검출(ROC·type I)이며, HRF 모양·진폭 복원 정확도(MSE)는 평가하지 않았다.

### 다른 위키 페이지와의 관계·충돌
- ⚠️ **AR 차수 선택 기준**: 이 원 논문은 **BIC**로 차수를 고른다. [[santosa-2018-the-nirs-brain-analyzir]] 페이지는 AnalyzIR 구현의 차수 기준을 **AIC**로 적고 있다. 툴박스 구현이 원 논문과 다를 수 있으므로 쓰는 버전의 기준을 확인·보고해야 한다(위키 해석).
- ⚠️ **OLS 위양성률 수치**: AnalyzIR 시뮬레이션은 명목 0.05에서 "약 30%"([[santosa-2018-the-nirs-brain-analyzir]]), 이 원 논문은 32–43%(초록의 실제 자료 최대 37%)다. 방향은 같고 크기만 조금 다르다.
- ⚠️ **움직임 보정의 필요성**: 이 논문은 AR-IRLS가 있으면 보정 여부를 판단할 필요가 없다고 주장한다. [[cooper-2012-a-systematic-comparison-of]]·[[brigadoi-2014-motion-artifacts-in-functional]]은 wavelet 등 보정을 일상적으로 하라고 권한다. 지표가 다르다: 이 논문은 **검출·type I**, Cooper·Brigadoi는 **HRF 복원(MSE·CNR·모양)**. 또 이 논문 스스로 shift가 있으면 AR-IRLS가 보수화된다며 전처리 shift 제거를 권하므로, 실제 처방은 "보정 + AR-IRLS" 병용과 크게 다르지 않다(위키 해석). 실제 병용 예: TDDR 후 AR-IRLS([[kelly-2026-evaluating-the-reliability-of-functional]], [[wagner-2025-reproducibility-of-fnirs-within]]).
- **AR-IRLS vs OLS의 실제 사용**: FRESH에서 GLM 사용 팀의 AR-IRLS 46%, OLS 33%였다([[yucel-2025-fnirs-reproducibility-varies-with]]). 같은 시기 Boas lab의 SS 논문들([[gagnon-2011-improved-recovery-of-the]], [[yucel-2015-short-separation-regression-improves]])은 HRF를 OLS(유사역행렬)로 추정한다. 다만 Gagnon은 1수준 p값이 아니라 합성 HRF 복원(R²·MSE)을, Yücel 2015는 피험자별 HRF에 대한 집단 paired t-test(n = 11)를 썼으므로, 이 논문이 보인 "1수준 OLS p값의 위양성 부풀림"이 그대로 적용되지는 않는다(위키 해석).
- 필터링이 만든 자기상관도 GLM 시간상관 추정에 반영해야 한다는 FRESH 저자 권고는 이 논문의 문제의식과 같다([[yucel-2025-fnirs-reproducibility-varies-with]], [[yucel-2021-best-practices-for-fnirs]]의 prewhitening 권고).

### 섭식 fNIRS 설계에 옮기면(위키 해석)
- 1수준 GLM은 OLS 대신 AR-IRLS로 푼다. 특히 아동·비만 임상군·식사 중 측정처럼 움직임이 섞이는 자료.
- AR 차수는 표본화율에 따라 커진다. 장비 표본화율(예: 10 Hz 이상)과 고른 차수 분포를 보고한다.
- 씹기·자세 변화는 baseline shift를 만들 수 있다. AR-IRLS만 믿지 말고 shift 계열 보정(spline·TDDR 등)을 앞에 두고, 남은 이상치를 IRLS가 다루게 한다.
- 이 알고리즘은 시간상관과 이상치만 다룬다. **과제와 시간이 맞물린 자율신경·두피 혼입은 이상치가 아니라 체계적 신호**라 IRLS로 지워지지 않는다. SS·전신 생리 regressor가 따로 필요하다([[yucel-2015-short-separation-regression-improves]], [[kirilina-2012-the-physiological-origin-of]]).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 통계 모형 선택(OLS vs prewhitening·robust GLM) 축의 원 논문.
- [[santosa-2018-the-nirs-brain-analyzir]] — 이 알고리즘을 기본 GLM으로 구현한 AnalyzIR 툴박스. "움직임 보정 대신 robust 통계" 입장의 근거가 이 논문.
- [[cooper-2012-a-systematic-comparison-of]] — spline·wavelet 변수 설정의 출처이자 "보정을 일상적으로 하라"는 반대 권고.
- [[brigadoi-2014-motion-artifacts-in-functional]] — 실제 과제 자료에서 wavelet이 최고였던 움직임 보정 비교. 지표가 HRF 복원이라 이 논문과 목표가 다르다.
- [[yucel-2021-best-practices-for-fnirs]] — colored noise에 prewhitening·precoloring을 쓰고 방법을 보고하라는 지침.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — FRESH에서 AR-IRLS 46% vs OLS 33%, 필터가 만든 자기상관 반영 권고.
- [[kelly-2026-evaluating-the-reliability-of-functional]] · [[wagner-2025-reproducibility-of-fnirs-within]] — TDDR 뒤 AR-IRLS를 쓴 응용·재현성 연구.
- [[gagnon-2011-improved-recovery-of-the]] · [[yucel-2015-short-separation-regression-improves]] — 같은 시기 SS 회귀 논문(OLS 기반 HRF 추정). AR-IRLS는 SS regressor와 함께 쓸 수 있다.
- [[overview-fnirs-hrf-analysis]] · [[overview-fnirs-event-related-analysis]] — §4(f) AR-IRLS, §5 움직임 보정 권고 충돌의 종합.
