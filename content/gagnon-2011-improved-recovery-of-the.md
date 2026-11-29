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
