---
title: "A systematic comparison of motion artifact correction techniques for fNIRS (Cooper 2012)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2012 Front Neurosci. A systematic comparison of motion artifact correction techniques for functional near-infrared spectroscopy.pdf"
authors: [Robert J. Cooper, Juliette Selb, Louis Gagnon, Dorte Phillip, Henrik W. Schytz, Helle K. Iversen, Messoud Ashina, David A. Boas]
year: 2012
journal: "Frontiers in Neuroscience 6:147 (2012-10-11). DOI: 10.3389/fnins.2012.00147"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 식사·씹기·삼키기·말하기·자세 변화가 들어가는 인간 섭식 [[concept-fnirs|fNIRS]] 실험은 움직임 아티팩트를 피하기 어렵다. 이 논문은 **"움직임이 섞인 시행을 버리는 것(trial rejection)"이 보정을 안 한 것보다 낫지 않았고(62%에서 오히려 MSE 증가), spline interpolation(MSE 중앙값 −55%)과 wavelet(CNR 중앙값 +39%)이 가장 좋았다**는 시뮬레이션 근거를 준다. 실무 처방: 시행 수가 적은 섭식 과제일수록 버리지 말고 보정하라. 단, 움직임이 드물고 원래 HRF가 정확한 자료에서는 보정이 오히려 해가 될 수 있다. 실제 인지 과제 자료로 이 결론을 다시 검증한 후속은 [[brigadoi-2014-motion-artifacts-in-functional]].

# A systematic comparison of motion artifact correction techniques for functional near-infrared spectroscopy

- **저널/연도**: Frontiers in Neuroscience 6:147 (Brain Imaging Methods). 2012-07-25 접수, 2012-09-17 수락, 2012-10-11 게재. CC BY.
- **소속**: MGH Martinos Center(Boas lab), Harvard-MIT HST, MIT EECS, Danish Headache Center·Stroke Unit(Glostrup Hospital, Copenhagen). 교신 David A. Boas. NIH P41RR14075·R01EB006385 지원.

## 한 줄 요약
움직임 아티팩트가 있는 **실제 resting-state NIRS 자료 20개**(성인 뇌졸중 환자)에 **알려진 합성 HRF**를 더한 뒤, 추가 입력이 필요 없는 사후 보정법 4개(PCA, spline interpolation, wavelet, Kalman filter)를 "보정 안 함"·"시행 배제"와 비교했다. 네 방법 모두 MSE를 유의하게 줄이고 CNR을 높였으며, **spline이 MSE를 가장 많이(중앙값 −55%), wavelet이 CNR을 가장 많이(중앙값 +39%)** 개선했다. 저자들은 움직임 보정을 일상적으로 적용할 것을 권한다.

## 핵심 내용

### 배경
- fNIRS 광섬유와 두피 사이의 상대 운동은 광 결합을 급변시켜 **고주파 잡음(spike)**을 만들고, 움직임이 끝난 뒤에도 결합이 바뀌어 **baseline shift**를 남긴다. 크기가 혈역학 변화보다 훨씬 커서 겹친 반응은 사실상 보이지 않는다.
- 당시 표준 대응은 (1) 시행을 충분히 많이 해 평균으로 희석하거나 (2) 아티팩트와 겹친 시행을 버리는 것이었다. 움직임이 많은 집단은 기록 시간도 짧아 시행 수가 부족하고, 배제는 시행 수를 더 줄여 CNR을 낮춘다.
- 보정법은 두 부류: 가속도계·reference NIRS 채널 같은 **추가 입력이 필요한 방법**(선형회귀, adaptive filter, Wiener filter)과 **표준 자료에 사후 적용하는 방법**. 이 논문은 후자만 평가했다.
- 기존 검증은 SNR 개선이나 시뮬레이션 아티팩트에 기대어 불충분했다. 실제 아티팩트에서는 참 반응을 몰라 개선을 정량화할 수 없었다 → **실제 아티팩트 + 합성 HRF** 설계로 해결.

### 자료
- Glostrup Hospital 성인 뇌졸중 환자 임상연구에서 **20개 자료** 선택. 각 10분 resting-state, 이마·전두-중심부 **8채널**(2파장, 3 cm 간격), TechEn CW6, 690·830 nm, **25 Hz**.
- 두 연구자(Cooper, Selb)가 육안으로 움직임 아티팩트가 있다고 판정한 자료만 골랐다.
- 아티팩트 탐지는 HOMER2 `hmrMotionArtifact`: 창 길이 tMotion 안에서 표준편차가 SDThresh배 넘게 늘거나 peak-to-peak 진폭이 AMPThresh를 넘으면 그 창부터 tMask 초까지를 움직임으로 표시. 일반값은 SDThresh = 20, AMPThresh = 0.5, tMotion = 0.5 s, tMask = 2 s지만, 이 연구는 탐지 정확도를 높이려 **SDThresh를 자료별로 12–20**에 맞췄다. 출력은 채널 구분이 없다(한 채널에서 잡히면 전 채널에 표시).
- 자료당 평균 **10.6%**(1.9–28.6%)가 움직임으로 표시됐고, 아티팩트 한 번의 평균 길이는 **4.2 s**(최소 길이는 tMask = 2 s가 결정) → 대부분 짧은 spike.

### 보정법 4개
- **PCA**: 공간 상관행렬 YᵀY를 SVD로 분해해, 분산 비율 합이 α_PCA에 이를 때까지 앞쪽 r개 성분을 제거. 측정 수 N = 16(8채널 × 2파장). 움직임이 분산의 대부분을 차지한다고 가정한다.
- **Spline interpolation**(Scholkmann 2010): 탐지된 움직임 구간마다 MATLAB `csaps` 3차 spline으로 모형화해 빼고, 이후 구간을 상수만큼 이동해 연속성을 맞춤. 변수 p_Spline(0 = 직선 최소제곱, 1 = 자연 3차 spline).
- **Wavelet**(Molavi & Dumont 2012): 이산 wavelet 분해 후 detail 계수가 가우스 분포라고 보고, 확률 임계값 α_Wav보다 드문 이상치 계수를 0으로 만든 뒤 역변환. Wavelab 850 사용.
- **Kalman filter**(Izzetoglu 2010): Yule–Walker 자기회귀 모형(차수 M = 4; 이 자료에서 안정적인 최고 차수), 1 Hz로 다운샘플, 시스템 잡음 = 움직임 없는 구간 분산, 측정 잡음 = 전체 분산.
- 모든 경로에서 보정 후 **3차 Butterworth 0.01–0.5 Hz 대역통과** → mBLL로 HbO·HbR 변환 → block average.

### 시뮬레이션 설계
- 각 자료의 10분 안에 **시행 25개**를 무작위로(최소 간격 20 s) 배치.
- 합성 HRF: gamma 함수, peak 7 s, 길이 20 s, **HbO +15 μM, HbR −5 μM**(partial volume 보정계수 50 포함; 690 nm 약 0.9%, 830 nm 약 2% 광강도 변화에 해당).
- 8채널 중 무작위 3채널의 OD에 HRF를 더하고, 채널·시행 배치를 바꿔 5회 반복 → 경로당 **HRF 300개**(20 자료 × 3 채널 × 5 반복).
- 경로 6개: 보정 안 함, 시행 배제, PCA, spline, wavelet, Kalman. 보정 경로에서는 보정 성공 여부와 관계없이 **모든 시행을 평균에 포함**.
- 지표: 참 HRF와의 **MSE**, Pearson **R²**, **CNR**(peak 7 s 중심 2 s 평균 ÷ 자극 전 5 s 표준편차). 계산 편의상 **HbO만** 평가.
- 민감도 분석으로 변수 최적화: α_PCA 50–99.9%, p_Spline 0–1, α_Wav 0.01–0.8 → 세 지표 모두에서 최적값이 하나로 모였다: **α_PCA = 97%, p_Spline = 0.99, α_Wav = 0.1**(Molavi 제안 0.15, Scholkmann 제안 0.99와 가깝거나 같음).

### 결과
- **시행 배제 vs 보정 안 함**: 배제된 시행은 25개 중 **7–23개(평균 13.9개)**. 시행 배제가 **62%** 사례에서 오히려 MSE를 늘렸고, 두 방법 차이는 유의하지 않았다(양측 paired t-test p = 0.18). 저자 해석: 최소 7/25가 배제될 만큼 배제 비율이 높았기 때문이며, 배제 시행이 적을 때는 배제가 유리했을 것.
- **MSE**: 네 보정법 모두 보정 안 함·시행 배제보다 MSE가 유의하게 낮았다(p < 0.01, 단측 paired t-test). 보정 안 함 대비 MSE **중앙값 감소: PCA 38%, spline 55%, wavelet 50%, Kalman 21%**.
- **보정이 오히려 MSE를 늘린 비율**: PCA 32%, spline 20%, wavelet 23%, Kalman 36%. 원래(보정 전) HRF가 이미 정확할 때 악화가 잦았다 — 특히 wavelet은 보정 전 MSE < 10 μM²에서 악화가 흔했고, > 20 μM²이면 반드시 개선됐다.
- **R²**: 네 방법 모두 증가. PCA·spline·wavelet은 유의(p < 0.01), Kalman은 비유의(p > 0.05). spline이 평균 R² 최고.
- **CNR**: 네 방법 모두 유의하게 증가. **wavelet 중앙값 CNR 10.9 vs 보정 안 함 6.9**, 쌍별 CNR 증가 중앙값 **39%**로 최고. 보정 전 CNR이 대략 5–15인 경우 일관되게 개선(특히 wavelet·Kalman), 보정 전 CNR이 높으면 효과가 매우 들쭉날쭉.

### 고찰·한계
- 저자 결론: spline(MSE·R² 최고)과 wavelet(CNR 최고)이 가장 성공적이며, 움직임 아티팩트가 흔한 자료에서는 보정을 **일상적으로** 써야 한다. 이 결과로 해당 기법을 HOMER2에 넣어 배포하려 했다.
- 움직임이 드물면 PCA·wavelet의 가정(움직임이 분산·이상치를 지배)이 무너져 **생리 성분까지 지울 수 있다** → 소수 시행만 오염됐다면 시행 배제가 나을 수 있다. wavelet은 보정 전 MSE와 개선의 관계가 뚜렷해, 적용 여부를 정하는 임계값(오염 비율이나 보정 전 CNR 기준)을 만들 수 있을 것이라고 제안.
- 개선 아이디어: PCA·Kalman을 **탐지된 움직임 구간에만** 적용, 보정 후 남은 아티팩트를 다시 탐지해 시행 배제와 결합, 아티팩트가 없어질 때까지 반복 보정.
- 한계: PCA 성능은 채널 수에 크게 좌우되는데 채널 수를 바꿔 보지 않았다. 뇌졸중 환자 자료라 아티팩트 유형·배경 혈역학·신호 질이 일반 fNIRS 연구와 다를 수 있다(저자는 영향이 무시할 만하다고 봄). 아티팩트 탐지 임계값을 자료별로 수동 조정했다.
- 추가 입력 방식의 전망: **short-separation 채널**(이 논문의 정의는 성인 **<10 mm**)은 표층 성분을 직접 재며, adaptive filtering·Kalman 입력으로 움직임 제거에도 유용할 것으로 예상.

### 내부 불일치·주의점
- 초록은 spline의 "가장 큰 **평균** MSE 감소(55%)"와 wavelet의 "가장 큰 **평균** CNR 증가(39%)"라고 쓰지만, 결과 절은 두 수치를 모두 **중앙값(median)**으로 보고한다. 이 페이지는 결과 절에 따라 중앙값으로 적었다.
- Fig. 5(CNR 산점도)를 설명하는 본문이 패널을 "Figure 4A–D"로 잘못 가리킨다.
- short-separation 기준이 이 논문에서는 성인 <10 mm로, [[yucel-2021-best-practices-for-fnirs]]의 <15 mm(최적 8 mm)와 다르다.
- 모든 지표가 **HbO만** 계산됐고, 자료가 resting-state 위 합성 HRF라 과제 관련(task-correlated) 움직임은 검증되지 않았다 — 이 공백을 [[brigadoi-2014-motion-artifacts-in-functional]]이 실제 과제 자료로 다룬다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 움직임 아티팩트 보정은 생리 혼입 제거와 별개의 전처리 축.
- [[brigadoi-2014-motion-artifacts-in-functional]] — 같은 그룹의 후속. 실제 발화 과제 자료에서 wavelet이 최고, 이 논문에서 좋았던 spline은 탐지 실패로 거의 효과 없음.
- [[santosa-2018-the-nirs-brain-analyzir]] — 반대 입장: 보정 없이 robust 통계(AR-IRLS)로 위양성 통제를 권고.
- [[yucel-2021-best-practices-for-fnirs]] — 움직임 탐지 임계값·보정 변수·남은 시행 수 보고를 요구하는 보고 지침.
- [[von-luehmann-2020-using-the-general-linear]] — 이 논문이 전망한 short-separation 기반 보정을 GLM 안에 넣은 후속 방법(같은 Boas lab).
- [[gerloff-2024-nireject-toward-automated-bad]] — 보정이 불가능할 만큼 나쁜 채널을 미리 거르는 단계(bad channel 탐지).
- [[barker-2013-autoregressive-model-based-algorithm]] — 이 논문의 spline 변수를 그대로 가져와 비교. 실제 아동 자료에서 검출(ROC)·type I 기준으로는 spline·wavelet 전처리가 OLS 대비 이득이 없고 AR-IRLS만 유의하게 나았다 ⚠️(지표가 HRF 복원이 아니라 검출).
- [[gagnon-2011-improved-recovery-of-the]] — 같은 lab의 "resting 자료 + 합성 HRF" 검증 설계를 SS 회귀(Kalman filter 상태공간)에 적용한 선행 논문.
