---
title: "Improved recovery of the hemodynamic response in diffuse optical imaging using short optode separations and state-space modeling (Gagnon 2011)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2011 Neuroimage. Improved recovery of the hemodynamic response in diffuse optical imaging using short optode separations and state-space modeling.pdf"
authors: [Louis Gagnon, Katherine Perdue, Douglas N. Greve, Daniel Goldenholz, Gayatri Kaskhedikar, David A. Boas]
year: 2011
journal: "NeuroImage 56(3):1362–1371 (2011-06-01). DOI: 10.1016/j.neuroimage.2011.03.001"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 음식 cue·시식 과제처럼 자율신경이 움직이는 [[concept-fnirs|fNIRS]] 실험에서 **short-separation(SS) 신호를 "먼저 빼고 나서" 반응을 평균하면 뇌 반응까지 같이 깎인다.** 이 논문은 SS(1 cm) 회귀와 HRF 추정을 **한 모형 안에서 동시에** 푸는 것이 두 단계 방식(adaptive filter → block average)보다 낫다는 시뮬레이션 근거를 준다(R²·MSE 모두 p < 0.05). 오늘날 "GLM 안에 SS를 nuisance regressor로 넣는" 처방([[von-luehmann-2020-using-the-general-linear]])의 직계 원형이다. 실무 처방: SS 회귀를 별도 전처리로 두지 말고 GLM 안에 넣는다. 이득은 SS–long 채널 상관이 높을수록(=HbO에서) 크고, 상관이 낮아도 Kalman 방식은 표준 GLM보다 나빠지지 않았다.

# Improved recovery of the hemodynamic response in diffuse optical imaging using short optode separations and state-space modeling

- **저널/연도**: NeuroImage 56(3):1362–1371, 2011-06-01. NIH Public Access author manuscript(PMC 2012-06-01 공개).
- **소속**: MGH Athinoula A. Martinos Center(Boas lab), Harvard-MIT HST, MIT EECS, Dartmouth Thayer School. NIH P41-RR14075, R01-EB006385 지원.

## 한 줄 요약
성인 6명의 실제 resting-state NIRS(1 cm SS 채널 2개 + 주변 3 cm 채널 8개)에 **알려진 합성 HRF**(HbO +15 μM, HbR −7 μM)를 10·30·60개 더한 뒤, 네 방법으로 되찾았다: 표준 GLM(SS 없음), adaptive filter(AF, Zhang 2007 두 단계 방식), **static estimator**(SS 회귀와 HRF 추정을 동시에 푸는 최소제곱), **Kalman filter estimator**(같은 모형을 시변 상태공간으로 푼 것 + RTS smoother). Kalman filter가 모든 시행 수에서 HbO·HbR의 R²·MSE 모두 가장 좋았다(two-tailed paired t-test p < 0.05; 10시행 HbO R²에서 KF vs SE만 비유의).

## 핵심 내용

### 배경
- NIRS는 back-reflection 측정이라 두피·두개골 표층에 훨씬 민감하다. 심박·호흡·저주파 진동 같은 **전신(global) 간섭**이 신호를 지배한다.
- 저역 필터는 심박은 잘 지우지만 호흡·저주파 진동은 HRF와 주파수가 겹쳐 반응 모양·시간을 왜곡한다. 대안으로 adaptive average waveform subtraction, 비활성 영역 채널 빼기, PCA, wavelet이 쓰였다.
- 최근 대안은 활성 영역 안에 **짧은 SD 간격(1 cm) optode**를 더해 표층만 재고 이를 3 cm 채널의 regressor로 쓰는 것이다. Saager & Berger(LMMSE)와 Zhang 2007·2009(adaptive filter)는 **표층 제거와 HRF 추정을 두 단계로** 했다. 저자들은 이것이 최적이 아닐 수 있다고 보고, 상태공간 모형으로 두 일을 동시에 하는 방법을 제안했다.

### 자료
- 건강한 성인 **6명**, MGH IRB 승인. fMRI(BOLD)와 동시 측정한 **휴지 상태 6분 × 3 run**. 분석에는 NIRS만 썼다.
- 분석 채널: **1 cm SS 채널 2개 + 가장 가까운 3 cm 채널 8개**(probe 위치·모양은 Fig. 1에만 있고 본문에 영역명 없음). 표본화 10 Hz(부록의 "10 Hz temporal resolution").
- MBLL: pathlength correction factor 6, partial volume correction factor 50(모든 SD 쌍 동일).
- 장비 제조사·파장은 본문에 없다.

### 합성 HRF와 시뮬레이션 설계
- 3구획 biomechanical 모형(Huppert 2007·2009)에서 모수를 생리 범위 중간값으로 둬 **HbO +15 μM, HbR −7 μM** 반응을 만들었다(사람 운동 반응과 같은 크기).
- 필터 전 농도 자료에 ISI를 **균등분포 10–35 s**에서 무작위로 뽑아 6분 안에 **10, 30, 60개** 반응을 더했다. 이어 3차 Butterworth로 0.01 Hz 고역, 1.25 Hz 저역 필터.
- 채널 선택: 0.01–1.25 Hz 대역통과 후 각 1 cm HbO 채널과 가까운 3 cm HbO 채널 4개의 Pearson R²를 계산해 **R² < 0.1인 쌍을 버렸다.** 144개(6명 × 3 run × 8채널) 중 **94개(65%)** 가 남았다(피험자별 16, 14, 13, 17, 19, 15). 남은 채널의 평균 R²는 **HbO 0.47, HbR 0.22**. 합성 HRF를 넣기 전과 후의 R² 차이는 HbO 0.01, HbR 0.003으로 작았다 → 신호는 전신 생리가 지배했고, 채널 선택에 별도 휴지 자료가 필요 없다.
- Zhang 2009는 adaptive filter가 SS–long HbO 상관 **> 0.6**에서 잘 작동한다고 했으나, 이 연구는 상관이 0.5 미만일 때도 보기 위해 기준을 0.1로 낮췄다.
- 평균 SNR(합성 HRF 진폭 ÷ 신호 SD): **HbO 0.45, HbR 0.38**.
- 지표: 참 HRF와 추정 HRF의 **Pearson R²**(잔여 진동, 척도 불변)와 **MSE**(진폭 정확도). 채널마다 무작위 onset 배치를 **30회** 반복 → 방법별 2820개(94 × 30). R²는 Fisher 변환 후 평균·검정. 방법 간 two-tailed paired t-test.

### 네 방법
- **공통 HRF 모형**: 정규화한 **Gaussian 시간 기저 Nw = 15개**(SD 0.5 s, 평균 간격 0.5 s, 0–8 s FIR). 이 기저로 잡음 없는 합성 HRF를 R² 1.00(MSE HbO 9.2 × 10⁻⁵, HbR 2.1 × 10⁻⁵)으로 맞췄다. 기저 간격·폭을 바꿔 본 결과 0.5 s가 MSE 최저·R² 최고였고, Diamond 2006 값보다 3배 좁다.
- **(1) 표준 GLM**: SS 미사용. 0.5 Hz 3차 Butterworth 저역 후 Gaussian 기저 + **3차 다항식 drift**를 Moore-Penrose 유사역행렬로 풀었다.
- **(2) Adaptive filter(AF)**: Zhang 2007a 그대로. 1 cm·3 cm 신호를 각자 SD로 정규화, Widrow-Hoff LMS(μ = 1 × 10⁻⁴)로 필터한 출력을 다시 척도 복원 → 0.5 Hz 저역 → drift 없는 GLM. 시점 수 Na = 1이 MSE 최소였다(Zhang의 100점은 과적합으로 HRF를 더 지웠다).
- **(3) Static estimator(SE)**: y₃[n] = Σ wᵢbᵢ(onset 합성곱) + Σ aᵢy₁[n−i]. HRF 가중치 wᵢ와 표층 가중치 aᵢ를 **한 설계행렬 [U Y]로 동시에** 유사역행렬로 푼다(Saager LMMSE의 개선판). 가중치는 시간 불변. Na = 1.
- **(4) Kalman filter(KF)**: 같은 모형을 상태공간으로 바꿔 가중치가 **시간에 따라 변하도록** 허용. 초기 상태 = SE 해, 초기 공분산 P[0] 대각 1 × 10⁻¹(기저)·5 × 10⁻⁴(표층), 과정 잡음 Q 대각 2.5 × 10⁻⁶(기저)·5 × 10⁻⁶(표층)(표층 가중치가 더 빨리 변하게), 측정 잡음 R = 5 × 10⁻² × I. Kalman filter를 두 번 돌려 초기값 민감도를 줄이고, 역방향 Rauch–Tung–Striebel smoother 적용 → 복원 HRF를 0.5 Hz 저역 → drift 없는 GLM으로 최종 가중치. Q·R을 두 자릿수 범위로 바꿔도 결론은 같았다.

### 결과
- **R²**: 10·30·60시행 모두 KF > AF(HbO·HbR, p < 0.05). KF > SE도 모두 유의했으나 **10시행 HbO만 비유의**(p = 6 × 10⁻²).
- **MSE**: 세 시뮬레이션 모두 KF가 AF·SE보다 유의하게 낮았다(HbO·HbR, p < 0.05).
- **Table 1 p값(KF vs GLM)**: HbO R² 3 × 10⁻¹⁵ / 8 × 10⁻¹⁶ / 6 × 10⁻¹⁵(10/30/60시행), HbR R² 5 × 10⁻⁴ / 7 × 10⁻⁴ / 1 × 10⁻⁴. HbO MSE 2 × 10⁻¹² / 1 × 10⁻¹³ / 4 × 10⁻¹⁰, HbR MSE 6 × 10⁻⁸ / 3 × 10⁻⁷ / 4 × 10⁻⁶. → 저자 서술로는 **KF vs 표준 추정의 p값이 HbO에서 HbR보다 최소 다섯 자릿수 낮았다**(HbO 개선이 더 뚜렷). 다만 Table 1의 60시행 MSE는 4 × 10⁻¹⁰ vs 4 × 10⁻⁶으로 네 자릿수 차이라 이 서술과 완전히 맞지는 않는다.
- 두 단계 AF는 HbR에서 GLM과 차이가 없거나(10시행 R² p = 0.4) 오히려 나쁜 경우가 있었다. **SE vs GLM의 HbR MSE는 30·60시행에서 비유의**(p = 0.9, 1.0).
- **초기 상관이 낮을 때(0.1 < R² < 0.2)**: KF는 GLM보다 나빠지지 않았다(표층 가중치 aᵢ가 0으로 수렴). AF는 GLM보다 나빴다(Zhang 2009도 보고). 최악의 경우 KF = 표준 GLM.
- 1 cm 신호의 시점을 여러 개(Na > 1) 써도 KF는 개선되지 않았다 → 이 자료에서는 1 cm와 3 cm 사이에 지연이 없었다.
- 마지막 단계에서 시간 기저 없이 단순 block average를 쓰면 GLM·AF·KF 모두 MSE가 커지고 R²가 낮아졌다 → 시간 사전(temporal prior)으로 차원을 줄이는 것이 중요하다.

### 저자 주장
1. **동시 추정**: SS를 먼저 회귀로 빼면 SS에 섞인 HRF 성분까지 지워 반응을 **과소추정**한다. 동시에 풀면 이 함정을 피한다.
2. **동적 추정**: 전신 간섭은 비정상(non-stationary)이다. 지속적 흡수 변화가 1 cm와 3 cm 채널의 경로길이를 따로 바꿔 두 채널의 상대 진폭이 시간에 따라 변한다. 그래서 시변 KF가 SE보다 낫다.
3. **HbO > HbR**: HbO가 전신 간섭에 더 오염돼(Lina 2008) SS–long 상관이 높고(0.47 vs 0.22), SS 방법의 이득도 HbO에서 크다.
4. 알고리즘은 구현이 쉽고 다양한 NIRS 연구에 쓸 수 있다.

### 가정과 한계
- **모형 가정**: 3 cm와 1 cm의 잔차가 뇌 반응이라는 가정이다. 1 cm 채널이 피질에 닿지 않고, 전신 생리가 두 채널 모두를 오염시킬 때 성립한다(성인 인지 과제). 영아는 SS를 더 짧게 해야 한다.
- **깨지는 경우**: Valsalva처럼 머리 전체에 반응이 생기는 자극, 전신 생리가 뇌 조직에만 있는 경우, **간섭이 자극과 위상이 맞물린(phase-locked) 경우** — 마지막은 유연한 Gaussian 기저가 전신 성분을 HRF로 과적합할 수 있다. gamma 계열 같은 제한적 기저가 대안이다.
- 표본은 6명, 휴지 자료 위 합성 HRF라 **과제 유발 전신 반응은 검증되지 않았다.** 이 공백은 같은 그룹의 [[yucel-2015-short-separation-regression-improves]]가 실제 과제(통증·finger tapping)로 다룬다.
- SS 1개가 long 채널 여럿을 대표할 수 있는지(혈관 크기·길이·기하에 따른 위상 차)는 미해결로 남겼다.
- 채널 선택 기준(R² ≥ 0.1)으로 35%를 뺐으므로, SS 상관이 거의 없는 채널에서의 일반화는 제한된다.

### 다른 위키 페이지와의 관계·충돌
- ⚠️ **SS 거리**: 이 논문은 **1 cm**를 SS로 썼다. [[yucel-2021-best-practices-for-fnirs]]의 권고(< 15 mm, 최적 8 mm)에는 들지만, [[cooper-2012-a-systematic-comparison-of]]의 정의(성인 **< 10 mm**)에는 경계값으로 걸린다. 같은 Boas lab의 후속 [[yucel-2015-short-separation-regression-improves]]는 0.8 cm를 썼다.
- ⚠️ **SS 회귀의 위치**: 이 논문은 SS를 별도 전처리로 빼는 두 단계 방식이 HRF를 과소추정한다고 보였다. [[ward-2026-full-model-optimisation-of-the]]의 최적 해와 [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]는 SS 회귀를 별도 전처리 단계로 둔다. 이 논문의 근거는 GLM 안에 넣는 쪽([[von-luehmann-2020-using-the-general-linear]])을 지지한다.
- ⚠️ **지연 regressor**: 이 자료에서는 SS 시점을 여러 개 써도 이득이 없었다(지연 없음). [[von-luehmann-2020-improved-physiological-noise-regression]]의 tCCA는 time embedding τ_D 약 3 s가 최적이었다. 다만 tCCA는 SS 외에 혈압·PPG·호흡·가속도계까지 쓰므로 직접 충돌로 보기는 어렵다(위키 해석).
- **뇌–두피 상관 문제**: 이 논문의 KF도 "SS에는 뇌 반응이 없다"는 가정에 기댄다. [[kirilina-2012-the-physiological-origin-of]]는 과제 유발 두피 predictor와 뇌 predictor가 r = 0.39로 상관해 SS 회귀가 뇌 신호를 지울 수 있다고 경고한다. 동시 추정은 이 문제를 줄이지만 없애지는 못한다(위키 해석).
- Gaussian 기저 SD 0.5 s·간격 0.5 s 설정이 여기서 최적화됐다. 같은 설정이 [[von-luehmann-2020-using-the-general-linear]], [[yucel-2015-short-separation-regression-improves]], [[obrien-2024-ninjanirs-an-open-hardware]]에서도 쓰였다.

### 섭식 fNIRS 설계에 옮기면(위키 해석)
- 음식 cue·시식은 교감신경·두피 혈류를 움직이는 조작이다. SS 회귀는 **GLM 안에서 HRF와 동시에** 추정한다. "SS 빼기 → block average" 두 단계 처리는 반응을 깎을 수 있다.
- 시행이 적을수록(10시행) 방법 간 차이가 덜 유의했다. 짧은 섭식 세션은 시행 수 자체를 늘리는 설계가 먼저다.
- SS–long 상관을 채널별로 보고하면, SS 회귀 이득이 어디서 컸는지(HbO 대 HbR, 이마 대 측두) 해석할 수 있다.
- 과제와 위상이 맞물린 자율신경 반응(음식 제시 직후 피부 혈관 수축 등)은 유연한 기저가 HRF로 흡수할 수 있다는 저자 경고가 섭식 과제에 그대로 적용된다. canonical 기저 민감도 분석을 함께 둔다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 혼입 제거 방법의 계보에서 "SS 회귀 + HRF 동시 추정"의 출발점.
- [[von-luehmann-2020-using-the-general-linear]] — 같은 Boas lab 계열. SS를 GLM nuisance regressor로 넣고 Gaussian 기저(SD 0.5 s, 간격 0.5 s)를 쓰는 현재형 처방.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — SS 외 보조 생리 신호와 시간 지연까지 넣은 tCCA 확장.
- [[yucel-2015-short-separation-regression-improves]] — 이 논문의 static estimator를 실제 과제(finger tapping, 통증 전기자극)에 적용한 후속.
- [[cooper-2012-a-systematic-comparison-of]] — 같은 "resting 자료 + 합성 HRF" 검증 설계를 움직임 보정 비교에 쓴 같은 lab 논문. Kalman filter를 움직임 보정에 쓴 경우와 구분할 것.
- [[kirilina-2012-the-physiological-origin-of]] — SS 회귀가 뇌 신호를 지울 수 있다는 반대 방향의 생리적 경고.
- [[ward-2026-full-model-optimisation-of-the]] — SS 회귀를 별도 전처리 단계로 둔 최적화 결과. 이 논문의 "동시 추정" 근거와 대비.
- [[yucel-2021-best-practices-for-fnirs]] — SS 거리 권고(< 15 mm, 최적 8 mm)와 "생리 처리 없는 long 채널 결과는 보고하지 말 것".
- [[overview-fnirs-hrf-analysis]] · [[overview-fnirs-event-related-analysis]] — SS 회귀·HRF 기저 선택의 종합 위치.
