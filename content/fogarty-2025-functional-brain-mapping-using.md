---
title: "Functional brain mapping using whole-head very high-density diffuse optical tomography (Fogarty 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Imaging Neurosci (Camb). Functional brain mapping using whole-head very high-density diffuse optical tomography.pdf"
authors: [Morgan Fogarty, Sean M. Rafferty, Zachary E. Markow, Anthony C. O'Sullivan, Calamity F. Svoboda, Tessa George, Kelsey King, Dana Wilhelm, Kalyan Tripathy, Emily M. Mugler, Stephanie Naufel, Allen Yin, Jason W. Trobaugh, Adam T. Eggebrecht, Edward J. Richter, Joseph P. Culver]
year: 2025
journal: "Imaging Neuroscience 3 (2025; 2024-12-27 접수, 2025-06-03 수락, 2025-06-05 온라인). DOI: 10.1162/IMAG.a.54"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> WashU Culver 그룹의 **전두피 very high-density DOT([[concept-diffuse-optical-tomography|VHD-DOT]])**: 광원 255·검출기 252, 최근접 간격 **9.75 mm**, 40 mm 이내 측정 약 **1만 개**. 같은 8명의 fMRI와 맞대어 "fMRI 대용(surrogate)" 수준을 보였다. 섭식 연구자에게 주는 의미는 다음과 같다.
> - **해상도·시야**: 시뮬레이션 FWHM 10–13 mm(기존 HD 13–16 mm), 전두·두정까지 덮어 MRI 피질 voxel의 약 **37%**. 전전두·측두 피질의 음식 cue 반응을 fMRI와 비교 가능한 지도로 그리려면 이 계열이 기준이다. 다만 **깊은 구조(시상하부·선조체·섬엽 깊은 부분)는 원리상 보이지 않는다**.
> - **자연 자극 디코딩**: 10분 영화의 4-way 디코딩 68.8%(fMRI 75%), 6-way localizer 76.4%(fMRI 87.5%). 음식 영상·광고 같은 자연 자극을 쓰는 cue 연구 설계(feature regressor + template matching)를 그대로 옮겨 볼 수 있다.
> - **한계**: 이 장비는 **fiber 기반·고정형**(천장 구조물에서 fiber가 내려옴, 의자에 앉아서)이다. 착용형이 아니므로 실제 식사 장면에는 쓸 수 없고, 저자들도 다음 단계를 wearable VHD로 둔다([[obrien-2024-ninjanirs-an-open-hardware]]와 비교).

# Functional brain mapping using whole-head very high-density diffuse optical tomography

- **저널/연도**: Imaging Neuroscience 3, 2025. CC BY 4.0.
- **소속**: Washington University in St. Louis(Mallinckrodt Institute of Radiology, 전기·생체공학과; 교신 Morgan Fogarty, 책임 Joseph P. Culver·Adam T. Eggebrecht), University of Pittsburgh(Tripathy), **Meta Reality Labs**(Mugler, Naufel, Yin).
- **데이터·코드**: VHD-DOT 데이터와 캡 3D 프린팅 STL 파일은 OXI를 통해 공개, MRI는 요청 시. 처리 코드 NeuroDOT(NITRC), 논문별 코드 GitHub(WUSTL-CulverLab/VHD-System-Paper).

## 한 줄 요약
기존 HD-DOT(13 mm 간격)보다 측정 밀도를 4배 높인 9.75 mm 간격 전두피 VHD-DOT를 만들고, 시뮬레이션에서 해상도·위치오차·SNR이 모두 개선됨을 보인 뒤, 건강 성인 8명의 기능 localizer 6종과 영화 시청에서 **같은 피험자 fMRI와 일치하는 지도**와 fMRI에 근접한 **template 기반 디코딩**을 보고했다.

## 핵심 내용

### 배경
- 영화·이야기 듣기·VR 같은 **자연주의 과제**는 resting-state보다 몰입되고 block 과제보다 생태적 타당도가 높으며, 기능 연결성에서 resting-state를 앞서기도 한다. fMRI는 시끄럽고 좁은 bore, 금속·전자 이식물 불가, 소아 어려움이 있다. EEG는 공간해상도가 낮고, OPM-MEG는 차폐실이 필요하다.
- fNIRS는 휴대형·무방사선·이식물 호환·무소음이지만 공간해상도가 낮다. HD-DOT(Zeff 2007, Eggebrecht 2014 계열)는 겹치는 다거리 측정 + 단층 재구성으로 fMRI 수준 활성·네트워크를 복원했고, 측정 수 약 1200–2500개, 간격 약 13 mm, 해상도 약 13–16 mm였다. 6.5 mm UHD-DOT([[markow-2025-ultra-high-density-imaging]])는 해상도 약 9–11 mm지만 **시각피질만** 덮었다.
- 착용형 HD 장비는 처음엔 국소 배열이었고 최근 전두피 커버가 나왔다(Collins-Jones 2024, [[obrien-2024-ninjanirs-an-open-hardware]]).

### 시뮬레이션 (§2.1, §3.1)
- 선형 forward model y = Ax(+ 잡음 n). 한 참가자의 T1·T2 MRI로 5층 head mesh(FreeSurfer + NeuroDOT 분할, NIRFAST mesh·FEM). 머리 전체 약 **20만 voxel**에 단일 voxel 활성을 넣어 point spread function(PSF) 재구성. source–detector 거리 **< 40 mm**만 사용.
- 잡음: 기존 HD-DOT 데이터 기반, 거리 의존 분산의 다변량 Gaussian, **채널 간 공분산 0**(저자들도 생물학적으로 의미 있는 비대각 성분을 뺀 것을 한계로 적음).
- 역변환: Tikhonov(λ1 = 0.01) + 공간가변 정규화(λ2 = 0.1, 표면 편향 보정).
- 지표(깊이 5–25 mm): FWHM, 위치오차(PSF 중심–목표 거리), 유효 해상도(둘을 합친 공간 불확실성), SNR. **네 지표 모두 VHD > HD**. FWHM **VHD 10–13 mm vs HD 13–16 mm**. 배열 구역 가운데가 가장 좋고 가장자리로 갈수록 나쁨.
- 시야: 이전 HD-DOT 대비 전두·두정 커버가 늘어 피질 voxel 약 **2배**, MRI 전체 대비 **36.9 ± 0.05%**의 피질 voxel.

### 장비 (§2.2)
- 레이저 광원 255개(685·830 nm; 1.1 mW/mm², ANSI 한계 4 mW/mm²), APD 검출기 252개(Hamamatsu C12703-112), 96 kHz ADC. 주파수·시간·공간 인코딩으로 crosstalk 최소화, **two-pass 인코딩**으로 최근접(약 9.75 mm)부터 5번째 이웃(약 40 mm)까지 측정 → frame rate **7.8 Hz**. 인코딩 구역 4개(구역당 광원 64개).
- 광섬유로 연결, 무게는 금속 프레임과 나무 halo 두 개가 지지(머리 위 압력 약 0.5 lb 이하로 counterbalance).
- **캡**: 이전의 손으로 성형한 열가소성 캡 대신 Fusion 360 설계 + TPU 70-A SLS 3D 프린팅(6.25 mm 구멍, 9.75 mm 균일 격자), 좌·우·뒤·윗면 4패널. 자전거 헬멧식 **ratchet**으로 압력을 고르게 분산, fiber 끝을 8 mm 움직이는 **스프링 장착**.
- 착용 절차: 긴 머리는 양쪽으로 묶고, 캡을 쓴 뒤 끈으로 빗듯이 optode를 머리카락 사이로 통과시키고, tragus 기준 표식으로 위치 맞춤. optode가 512개라 개별 조정보다 **전체 빗질 동작**을 먼저, 개별 조정은 보통 15개 미만. 숙련 팀 약 15분, 25분이 넘으면 중단. 7개 이상 각도에서 사진 촬영.

### 참가자·과제 (§2.3)
- 11명(21–36세, 남 6) 측정 → MRI 데이터 부족 1명, 전처리 후 측정 유지율 **< 80%** 2명 제외 → **최종 8명(24–31세, 남 4)**. 1인당 3회(VHD-DOT 2회 + MRI 1회, 다른 날, 회기 간 **최소 3주**).
- Localizer 6종: 단어 듣기(15 s × 6블록), 동사 생성(속으로), 좌/우 시각 쐐기 체커보드(8 Hz, 10 s on/24 s off, 16블록 pseudo-random), 좌/우 손가락 두드리기(2 Hz, 10 s/24 s, 16블록).
- 자연 자극: **The Good, The Bad, and The Ugly** 10분 시청각 클립, 중심 고정 없이, 한 회기에 2번(총 4번 시청: DOT 2 + MRI 2).
- MRI: Siemens PRISMA 3T, T1 MPRAGE·T2, 다중밴드 EPI(TR 1.23 s, 2.4 mm). fMRIPrep 22.0.2, DOT와 맞춰 0.02–0.2 Hz 대역통과 + 10 mm FWHM 평활.

### 처리 (§2.4)
- 전처리: log-mean ratio → 채널 시간 표준편차 **> 7.5%** 제거, 참가자 측정 유지율 < 80%면 제외 → 0.02 Hz 고역 + 1 Hz 저역 → **superficial signal regression**(최근접 측정 평균을 회귀로 제거; 두피 전신 신호) → 0.2 Hz 저역 → 1 Hz downsampling.
- 개인별 광 모형: 개인 MRI head mesh에 tragus·inion과 사진으로 격자 위치를 맞춘 뒤, **같은 참가자 fMRI 단어 듣기 지도와 Dice > 0.2**가 될 때까지(최대 5회) 위치를 조정. 개인별 측정 수 9,408–10,330.
- 데이터 품질 지표: 거리별 광량 감쇠(light fall-off) 곡선(캡 구역별), 시간 분산 히스토그램, 심박 0.5–2 Hz 대역 **pulse SNR** 지도.
- Localizer: GLM(성인 HD-DOT 기반 HRF), 좌/우 대비, MNI152로 변환 후 **fixed-effect t**. fMRI와 25%·50% 최대값 임계 이진화 후 Dice.
- 디코딩: 과제당 6블록(30 s로 절단, 처음 4 s 제외, 16 s 반응) → 교대로 훈련 3·테스트 3블록 → 평균 시공간 template 6개와 단일 시행의 공간 Pearson 상관 최대값으로 분류(뇌 + 인접 CSF mask). 영화는 1회차를 template, 2회차를 test로 2·4·8·15·30조각(300·150·75·40·20 s, 조각 사이 6 s 제외).
- 영화 feature: 저수준(청각 envelope, 휘도)·고수준(말소리, 얼굴, 손; 평가자 3명이 1 s 단위 이진 코딩) → canonical HRF convolve → voxel별 상관 → fixed-effect t.

## 결과
- **장비 특성**: 측정 약 9,757개(< 40 mm). light fall-off가 로그-선형이고 60 mm 가까이까지 잡음 바닥 위, 최근접 측정 기준 동적 범위 약 10⁶(원문 표기 "106", 위첨자 소실로 보임). 심박 피크 약 1 Hz, 대부분 측정이 7.5% 분산 기준 통과, pulse SNR은 전 배열 **> 10 dB**, 최대 약 30 dB. 운동 패드 뒤쪽과 시각·측면 패널 연결부는 SNR이 낮다(캡 곡률 불일치). 피험자별 시야는 약간 다르지만 대체로 같은 영역을 덮는다.
- **Localizer 지도**: 단어 듣기 → 양측 청각피질, 동사 생성 → 언어 영역 + 시각피질, 손가락·체커보드 → 대측 운동·시각 피질. 단일 run 개인 지도도 모든 과제에서 가능. 최대 t값이 fMRI와 비슷. HbO 증가·HbR 감소가 예상대로 나타남.
- **Dice(25% 임계)**: 단어 듣기 0.54, 우측 시각 0.23, 좌측 시각 0.40, 동사 생성 0.30. 동사 생성은 VHD-DOT 활성이 fMRI보다 **앞쪽으로 이동**, 운동 과제가 가장 낮은 겹침(윗면 패널 SNR이 낮은 것과 일치).
- **6-way localizer 디코딩**: 대표 참가자 88.9%, 전체 **76.4%**(우연 16.7%), fMRI **87.5%**. 8명 모두 우연 이상, 3명은 DOT = fMRI, 3명은 차이 < 15%, 2명은 > 20%. 오류는 주로 좌/우 시각·운동 구분. HbR로도 비슷한 결과.
- **영화 feature 지도**: 말소리 → 양측 청각(단어 듣기 localizer와 유사), 얼굴 → 상측두고랑·후두 얼굴 영역, 손 → 시각피질·MT, envelope·휘도 → 청각·시각피질. 단일 voxel 상관: 손 regressor–시각 0.35(fMRI 0.37), 말소리–청각 0.47(fMRI 0.20).
- **영화 반복성**: 1·2회차 시청 간 시공간 상관이 청각·시각 피질에서 높고 fMRI와 비슷. 집단 평균 단일 voxel HbO와 BOLD 상관 **0.66**.
- **영화 디코딩**: 4-way **68.8%**(fMRI 75%), 8-way **42.2%**(fMRI 65.6%). 2–30-way 모두 우연 이상, 평균 VHD-DOT가 fMRI보다 **11.1 ± 7.4%** 낮음. 가장 큰 차이는 8-way(조각당 55 s)로 DOT가 더 많은 시점을 필요로 할 수 있음.

## 고찰·한계
- 6.5 mm 간격은 해상도를 더 높이지만([[markow-2025-ultra-high-density-imaging]]) 전두피로 키우면 광기계·광전자·인체공학 부담에 비해 이득이 작아 **9.75 mm를 절충점**으로 택했다.
- 콘솔 같은 광전자 부분은 보급이 어렵지만 캡·스프링 fiber 끝·ratchet은 STL로 공유. 정량적 착용감 평가는 하지 않았고, 참가자들은 캡 착용 포함 **1–1.5시간** 세션을 마쳤다. 성인 크기 캡이라 소아에는 쓸 수 없다.
- 해상도가 높아질수록 **해부 정합 오차가 드러난다**(동사 생성 앞쪽 이동). 정합 개선(사진 측량, MRI 없을 때 atlas 기반 head model, 집단 fMRI를 표적으로 한 기능 정렬)이 과제.
- 반복 시청 습관화 우려에는 회기 간 3주 간격을 두었고, 이전 연구에서 일 간 습관화는 보이지 않았다고 적는다(이 연구에서 직접 검증하지는 않음).
- fNIRS 디코딩은 보통 2–6범주에 그쳤고 장비는 100채널 미만이었다. VHD-DOT는 채널 수가 약 100배라 의미 디코딩 같은 fMRI 분석 파이프라인을 들여올 수 있다.
- 장비는 의자에 앉아 fiber가 위에서 내려오는 고정형이다. 그래도 무소음·개방 환경이라 팔다리 움직임, 모방 과제, 대면 상호작용이 가능하다. 저자들은 상용화 흐름이 wearable HD-DOT에 있다고 보고([[vidal-rosas-2023-wearable-high-density-fnirs-and]], [[obrien-2024-ninjanirs-an-open-hardware]]), **wearable VHD-DOT 개발**을 다음 단계로 둔다.

### 내부 불일치·주의점
- **광원·검출기 수 뒤바뀜**: 초록·방법·결과는 "광원 255·검출기 252"인데 고찰 §4.1에 "252 sources and 255 detectors"로 적혀 있다.
- **캡 착용 시간**: 방법은 "숙련 팀 약 15분, 25분 넘으면 중단", 고찰은 "흔히 15분 미만"으로 적었다.
- **그림 참조**: 피험자별 시야 겹침을 본문은 Fig. 2F로 인용하지만 그림 설명에서는 Fig. 2H다. Fig. 6 설명은 2회차 시청을 "training data"라 했지만 방법에서는 test data다.
- **정합의 순환성**: 개인별 광 모형 위치를 **같은 참가자의 fMRI 단어 듣기 지도와 Dice > 0.2**가 되도록 맞춘 뒤, 단어 듣기 지도의 DOT–fMRI 일치(Dice 0.54, 가장 높음)를 보고했다. 이 과제의 일치도는 정렬 과정 때문에 부풀었을 수 있다. 논문은 이 점을 따로 논의하지 않는다.
- 집단 지도는 n = 8의 **fixed-effect** t라 모집단 추론(random effects)으로 일반화하기 어렵다.
- 동적 범위 "106"은 PDF 텍스트에서 위첨자가 소실된 것으로 보인다(10⁶로 해석).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 논문은 "HD/DOT 영상" 축에서 현재 가장 넓은 시야·높은 밀도의 fiber 기반 사례.
- [[markow-2025-ultra-high-density-imaging]] — 같은 그룹의 6.5 mm UHD-DOT(시각피질 한정). 본 논문은 해상도 일부를 양보하고 시야를 전두피로 넓힌 짝.
- [[sherafati-2025-a-high-density-diffuse-optical]] — 같은 그룹·같은 영화 클립(The Good, the Bad and the Ugly)의 13 mm HD-DOT 공개 데이터셋(58명). 본 논문의 영화 분석과 직접 비교 가능.
- [[obrien-2024-ninjanirs-an-open-hardware]] — 착용형 전두피 HD-fNIRS. 저자들이 다음 단계로 둔 "wearable VHD" 방향의 대표 사례.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — fiber 기반 HD-DOT에서 착용형으로 가는 흐름을 정리한 perspective.
- [[middell-2026-cedalion-tutorial-a-python-based]] — DOT 영상 재구성(forward model·Tikhonov 정규화)을 Python으로 구현한 프레임워크. 본 논문은 MATLAB 기반 NeuroDOT를 썼다.
- [[yucel-2021-best-practices-for-fnirs]] — §3.6.9(영상 재구성 보고 항목: head model, 분할, mesh, 정합, 민감도 모형, 정규화)를 거의 모두 충족하는 사례. 집단 통계는 fixed effects라 §3.6.4 기준에서는 약점.
- [[kirilina-2012-the-physiological-origin-of]] — superficial signal regression(최근접 9.75 mm 측정 평균)이 겨냥하는 두피 혼입의 생리적 기원.
- [[concept-cue-reactivity]] — 영화 feature regressor + template 디코딩 설계를 음식 영상 cue 반응 지도에 옮길 수 있다(위키 해석).
- [[eggebrecht-2014-mapping-distributed-brain-function-and]] — 이 논문이 개선 대상으로 삼은 WashU HD-DOT 원 논문(광원 96·검출기 92, 13 mm, RSN FC의 fMRI 공간 상관 r = 0.72–0.84).
