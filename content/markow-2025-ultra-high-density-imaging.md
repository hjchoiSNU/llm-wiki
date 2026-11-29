---
title: "Ultra high density imaging arrays in diffuse optical tomography for human brain mapping improve image quality and decoding performance (Markow 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Sci Rep. Ultra high density imaging arrays in diffuse optical tomography for human brain mapping improve image quality and decoding performance.pdf"
authors: [Zachary E. Markow, Jason W. Trobaugh, Edward J. Richter, Kalyan Tripathy, Sean M. Rafferty, Alexandra M. Svoboda, Mariel L. Schroeder, Tracy M. Burns-Yocum, Karla M. Bergonzi, Mark A. Chevillet, Emily M. Mugler, Adam T. Eggebrecht, Joseph P. Culver]
year: 2025
journal: "Scientific Reports 15:3175 (2025; 2023-05-19 접수, 2025-01-06 수락). DOI: 10.1038/s41598-025-85858-7"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> "HD-DOT의 13 mm 간격이 최적인가?"를 시뮬레이션(13·10·6.5·3.25 mm)과 실제 **6.5 mm [[concept-diffuse-optical-tomography|UHD-DOT]]**(광원 126·검출기 126, 후두부 120×55 mm)로 검증. 같은 장비의 14.5 mm 부분집합 대비 해상도(FWHM) **30–50% 개선**, 시각 자극 위치 디코딩 오차 **19–35% 감소**. 다만 **n = 4(전원 여성)**, 시각피질 한정이다.
> - 섭식 연구에 옮길 교훈: 피질 지도의 **밀도가 디코딩 성능을 직접 바꾼다**. 음식 vs 비음식 cue 같은 범주 디코딩을 fNIRS로 하려면 sparse 30 mm 배열이 아니라 HD 이상 배열이 필요하고, 6.5 mm 아래로는 해상도 이득이 작다.
> - **반대급부**: fiber 기반이라 6.5 mm 배열은 13 mm보다 **4배 무겁고**, optode 사이 공간이 좁아 머리카락 결합이 나빠질 수 있다(정량 평가는 안 함). 실험실 밖 섭식 측정에는 바로 쓰기 어렵고, 착용형 장비에서 밀도를 지키라는 설계 지침으로 읽는다([[obrien-2024-ninjanirs-an-open-hardware]]).

# Ultra high density imaging arrays in diffuse optical tomography for human brain mapping improve image quality and decoding performance

- **저널/연도**: Scientific Reports 15:3175, 2025. Open access.
- **소속**: Washington University in St. Louis(Mallinckrodt Institute of Radiology, 전기·생체공학, 물리학과), UPMC 정신과, University of Cincinnati, Purdue, **Meta Reality Labs**(Chevillet, Mugler). 공동 제1저자 Markow·Trobaugh·Richter, 공동 책임 Eggebrecht·Culver.
- **이해상충·지원**: Culver·Trobaugh는 **EsperImage LLC** 지분 보유. NIH(U01EB027005 등) + **Meta Sponsored Academic Research Agreement**.
- **데이터·코드**: 데이터는 요청 시, 코드는 NeuroDOT(NITRC).

## 한 줄 요약
DOT 격자 간격을 13 mm에서 6.5 mm로 줄이면 측정 수가 간격의 4제곱으로 늘어 잡음–해상도 trade-off가 좋아진다는 시뮬레이션 예측을, 동적 범위 약 3×10⁸의 6.5 mm UHD-DOT를 직접 만들어 phantom·인간 4명의 retinotopic 자극으로 확인하고, 자극 위치 디코딩에서도 HD 부분집합보다 유의하게 나았다고 보고했다.

## 핵심 내용

### 배경과 질문
- sparse fNIRS(30 mm, 단일 거리) → HD-DOT(13 mm, 다거리)로 가며 뇌 특이도·해상도·CNR이 좋아졌고 resting-state 연결성·retinotopy·언어 과제에서 fMRI와 더 비슷해졌다. 초기 시뮬레이션은 해상도가 조직 깊이의 1/3–1/2로 선형 비례할 수 있어 깊이 15 mm에서 **5–7 mm 해상도**가 가능하다고 예측했지만, 13 mm HD-DOT는 실제로 **약 13–16 mm**에 그쳤다.
- 밀도를 높이는 과제: 광전자(동적 범위, crosstalk, 짧아진 dwell time에서의 검출력), 광기계(배치 밀도 vs 검출 면적, 머리카락 사이로 빗기, 결합), 계산(head model 해상도). 기회: **optode 밀도는 간격의 제곱, 측정(SD 쌍) 수는 간격의 4제곱**으로 늘어난다.

### 시뮬레이션
- 간격 dNN1 = 13·10·6.5·3.25 mm, SD 거리 dNN1–40 mm. 5조직(두피·두개골·CSF·회백질·백질) MRI 기반 head mesh, 확산 방정식 FEM(NIRFAST), 1 mm voxel 단일 목표 **105,175개**로 PSF. 계산 폭발 때문에 격자를 **후두부 120×55 mm**로 제한하고 중앙 100×35 mm, 깊이 5–25 mm 구역에서 평가(측면으로는 대체로 shift-invariant라 더 넓은 배열에 일반화된다고 봄).
- 잡음: 이전 HD-DOT 생체 데이터의 분산(전자 잡음 + 전신 생리 + 자발 뇌활동 포함), 거리 의존, **채널 간 공분산 0**.
- 재구성: 공간가변 Tikhonov 정규화 pseudo-inverse, λ1(최대 특이값의 비율)로 잡음–해상도 조절, λ2 = 0.1.
- 결과: 13 mm 격자는 λ1 ≈ 0.005–0.01에서 **0이 아닌 특이값이 바닥나** 해상도 한계에 도달. 6.5 mm는 특이값이 더 많고 느리게 감소해 λ1을 낮출수록 계속 좋아진다. 같은 NSR에서 FWHM **30–50% 작음**, 위치오차·SNR도 개선. 깊이 8–20 mm에서 13→6.5 mm로 해상도 **5–7 mm**, 위치오차 **2–4 mm**, 유효 해상도 **1.5–2.0배**, NSR **1.4–2.0배** 개선 예측. 6.5→3.25 mm는 해상도 이득이 훨씬 작고(위치오차·NSR은 여전히 개선) 현재 optode 고정 재료·기구로는 제작 불가.

### UHD-DOT 장비
- **6.5 mm 간격, 광원 126·검출기 126, 2파장(685·830 nm)**, 후두부 120×55 mm. 재구성에 쓸 수 있는 채널(≤ 40 mm) 파장당 **4,917개** — 같은 면적 13 mm 격자의 약 **20배**.
- 13 mm 대비 필요했던 개선: 가까운 쌍의 큰 광량을 수용하려 **동적 범위 30배 이상**(→ 약 3×10⁸), crosstalk 그만큼 감소, 시간 인코딩 단계가 16→91로 늘어 **dwell time이 1/10**이 되는데도 같은 유효 잡음 바닥 유지. LED → **레이저 다이오드**(광량 3배). **Two-pass 인코딩**: "bright" 50% duty(먼 검출기용) + "dim" 1% duty(가까운 검출기 포화 방지). 주파수(685 nm 13,228 Hz, 830 nm 19,841 Hz)·시간·공간 인코딩. frame rate **7.33 Hz**.
- 성능: 잡음 바닥 1.0 pW(910 Hz), 입력 환산 NEP **19 fW/√Hz**(APD 사양과 일치). 동적 범위 **10⁷(910 Hz, 140 dB)**, **3×10⁸(1 Hz)**. 심박 pulse SNR 모든 optode에서 **> 20 dB**. 캡 결합은 < 20 mm 쌍(두개골 아래에 거의 민감하지 않음)의 평균 광량으로 점검.

### 잡음–해상도 평가 (3가지 방법)
UHD 전체 격자 vs 같은 장비의 **14.5 mm 부분집합(HDss)** 비교.
1. **Head phantom**(전기광학 잡음만): λ1 전 범위에서 FWHM 30–50% 낮음. 시스템 잡음이 생체 잡음보다 약 **5배 낮다**.
2. **인간 잡음 + 시뮬레이션 PSF**(superficial = short-channel regression 후): 두 격자 차이가 phantom보다 작지만, λ1 < 0.0033 전까지 UHD가 NSR 급증 없이 더 높은 해상도. 생체 NSR이 phantom의 약 5배(생리 잡음이 시스템 잡음의 약 5배라 예상된 결과).
3. **인간 기능 데이터**: 회전 쐐기·확장/수축 고리. 활성 부피의 세제곱근(FVHM^1/3)이 같은 NSR에서 UHD가 **30–50% 작고**, 1/FVHM(공간–대역폭 곱에 비례)은 **3–5배 큼**.

### 참가자·과제
- **4명**, 20–33세, 신경학적 질환 없음, **전원 오른손잡이 여성**. WashU IRB #201707092.
- 시각 자극: 45° 쐐기(24 s에 360°, 초당 15°) 시계/반시계, 로그 체커보드 고리 12위치(1–15°, 24 s 주기), 8 Hz flicker, 중앙 고정. DOT는 run 유형마다 3 run × 13 cycle(피험자 2는 일부 2 run), fMRI는 유형마다 1 run × 6 cycle.
- DOT 전처리: 두피·두개골 superficial(short-channel) regression, 1 Hz downsampling, 0.02–0.2 Hz 대역통과, 10 mm 평활. fMRI: Siemens PRISMA 3T, 0.02–0.2 Hz, 움직임 6변수 회귀, FD 기반 처리, 10 mm 평활.

### 결과 — 반복성·fMRI 비교·디코딩
- Retinotopy에서는 한 자극이 여러 시각 영역에 반복 표상돼 활성이 **여러 cluster로 갈라진다**. 데이터 3등분 각각의 t-map에서 UHD가 더 세밀하고 작은 활성 영역을 일관되게 보였고(잡음이 만든 갈라짐이 아니라는 근거), fMRI에서 갈라지는 시점에 UHD·HDss도 갈라졌으나 HDss cluster가 더 넓었다. 극각·이심률 retinotopic 지도가 예상 구조를 따랐다.
- **디코딩**: HbO 영상으로 자극 위치(쐐기 24-way, 고리 12-way) 추정. 반복의 2/3로 위치별 template, 나머지 1/3의 각 시점과 공간 상관 최대값(두피 제외 mask), 훈련/테스트 분할 20회. UHD의 **평균 절대 위상 오차가 HDss보다 19–35% 낮음**(최적 λ1 구간), 디코딩이 가장 좋은 λ1 구간(PDF 텍스트 추출이 깨져 경계가 불확실하나 대략 0.0066–0.1)에서 유의(paired permutation 10,000회, p < 10⁻⁴; 13 s 간격 480 시점), 그림 설명상 λ1 0.01 기준으로 피험자마다 유의. 디코딩 최적 λ1은 해상도 최적 λ1과 달랐다 — 단순 24·12-way 과제에서는 해상도보다 SNR이 더 중요할 수 있다.

### 한계 (저자 서술)
- fMRI와의 유사성은 **정성적**이다. fMRI 반복이 자극 유형당 6회뿐이라 상관·Dice 같은 정량 유사도 비교가 어려웠다. MRI 조직 모형이 정중선 **시상정맥동(sagittal sinus)**을 구분하지 않아 DOT 활성이 정중선 기준으로 이동했을 수 있다. 해상도가 높을수록 위치 오차가 유사도 지표를 더 깎는다.
- 머리카락: 모든 참가자 머리 길이 ≥ 1 inch, 2명은 > 4 inch. 묶고 빗기로 대체로 해결(피험자 4 제외 가능). 머리카락 길이·굵기 정량 측정이 없고 인원이 적어 결합 실패 비율을 평가할 수 없다.
- fiber 기반에서 6.5 mm는 13 mm보다 **4배 무겁다**. fiberless/무선 DOT는 이 무게 불이익이 없으므로 착용 장비에서도 **높은 격자 밀도를 유지하라**는 것이 저자들의 메시지.

### 내부 불일치·주의점
- **"오차 감소" vs "정확도 증가"**: 초록·결과·그림 설명은 디코딩 오차가 19–35% **낮다**고 하지만, 고찰에서는 "19–35% higher accuracy"로 바꿔 적었다. 오차 감소율과 정확도 증가율은 같은 값이 아니다.
- **비교 기준 간격**: 시뮬레이션은 13 mm와 비교하지만 생체 비교는 14.5 mm 부분집합(HDss)이다. 초록의 "previous HD-DOT 대비" 표현은 이 차이를 드러내지 않는다.
- **동적 범위 두 가지 값**: 초록은 140 dB(=10⁷, 910 Hz 기준), 본문 요약은 3×10⁸(1 Hz 기준). 대역폭이 다를 뿐 모순은 아니지만 인용 시 기준 대역폭을 밝혀야 한다.
- **표본**: n = 4, 전원 여성, 시각피질만. 일반화 범위가 좁다. 접수(2023-05)에서 수락(2025-01)까지 1년 8개월이 걸렸고, 그 사이 bioRxiv판이 [[obrien-2024-ninjanirs-an-open-hardware]] 등에 인용됐다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. "배열 밀도 → 해상도·디코딩" 관계를 정량화한 장비 축 논문.
- [[fogarty-2025-functional-brain-mapping-using]] — 같은 그룹의 후속 전두피 VHD-DOT(9.75 mm). 본 논문의 "6.5 mm 아래는 이득 감소"와 전두피 확장의 부담을 근거로 9.75 mm를 절충점으로 골랐다.
- [[sherafati-2025-a-high-density-diffuse-optical]] — 같은 그룹의 13 mm HD-DOT 자연 시청 데이터셋. 본 논문의 "HD 기준선"에 해당하는 장비 세대.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — HD 정의(≥3거리, 겹치는 민감도)와 착용형 전환 흐름. 본 논문은 그 흐름에 "밀도를 지켜라"는 정량 근거를 준다.
- [[obrien-2024-ninjanirs-an-open-hardware]] — 착용형 전두피 HD(18 mm). 이 논문(bioRxiv판)을 HD 이점의 근거로 인용.
- [[middell-2026-cedalion-tutorial-a-python-based]] — 같은 Tikhonov·공간가변 정규화 DOT 재구성을 Python에서 구현.
- [[yucel-2021-best-practices-for-fnirs]] — §3.3.3(장비 개발 논문: phantom 평가, crosstalk, 동적 범위)과 §3.6.9(영상 재구성 보고)에 잘 맞는 사례. 효과 크기(Cohen's d)·95% CI는 보충자료에만 있다.
- [[von-luehmann-2020-using-the-general-linear]] — 디코딩(분류) 성능을 쓸 때 전처리까지 훈련/테스트 분리를 지켜야 한다는 기준. 본 논문은 template만 훈련 세트로 만들고 superficial regression·필터는 전체 run에 적용했다(시간 필터라 누설 위험은 작지만 확인할 지점).
- [[eggebrecht-2014-mapping-distributed-brain-function-and]] — 이 논문이 해상도 한계를 정량한 13 mm HD-DOT 격자의 원 논문.
