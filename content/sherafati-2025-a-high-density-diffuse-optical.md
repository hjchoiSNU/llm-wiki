---
title: "A high-density diffuse optical tomography dataset of naturalistic viewing (Sherafati 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Sci Data. A high-density diffuse optical tomography dataset of naturalistic viewing.pdf"
authors: [Arefeh Sherafati, Aahana Bajracharya, Michael S. Jones, Emma Speh, Monalisa Munsi, Chen-Hao P. Lin, Andrew K. Fishell, Tamara Hershey, Adam T. Eggebrecht, Joseph P. Culver, Jonathan E. Peelle]
year: 2025
journal: "Scientific Data 12:1762 (2025; 2024-01-09 접수, 2025-09-25 수락). DOI: 10.1038/s41597-025-06041-1"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 건강 성인 **58명(18–76세), 106 세션**이 영화 *The Good, the Bad, and the Ugly* 10분을 보는 동안 잰 **[[concept-diffuse-optical-tomography|HD-DOT]] 공개 데이터셋**(OpenNeuro ds004569, SNIRF·NeuroDOT·NIfTI, BIDS). 섭식 연구자에게는 세 가지 쓸모가 있다.
> - **파이프라인 연습장**: 음식 영상·광고 같은 자연 자극 fNIRS/DOT 연구를 설계하기 전에, intersubject correlation(ISC)·움직임 censoring·품질 지표를 실제 HD 데이터로 먼저 돌려 볼 수 있다([[middell-2026-cedalion-tutorial-a-python-based]]의 SNIRF 입력과 호환).
> - **품질이 결과를 바꾼다는 실증**: pulse SNR 상위 집단에서만 ISC가 감각 영역 밖으로 넓어졌다(집단 평균 r 0.0084 vs 0.0019–0.0021, Welch ANOVA F = 13.4). 섭식 연구에서 "고차 영역 반응이 없다"는 결과가 데이터 품질 탓일 수 있음을 보여 준다.
> - **한계**: 객관적 움직임 측정(가속도계)·심박·호흡 기록이 없고, 신호 기반 움직임 대용 지표(GVTD)만 있다. 자율신경 혼입을 따로 분리할 수 없는 데이터다([[scholkmann-2022-systemic-physiology-augmented-functional]]).

# A high-density diffuse optical tomography dataset of naturalistic viewing

- **저널/연도**: Scientific Data 12:1762, 2025. CC BY 4.0. Data Descriptor.
- **소속**: Washington University in St. Louis(방사선·물리·정신과; Culver·Eggebrecht·Hershey), Northeastern University(교신 Jonathan E. Peelle). 공동 제1저자 Sherafati·Bajracharya.
- **데이터·코드**: OpenNeuro **ds004569**, 검증 코드 github.com/jpeelle/GBUDOT. 영화 자극은 저작권 때문에 공유 불가(요청 시 안내).
- **이해상충**: 없음. NIH R01 DC019507 등 지원.

## 한 줄 요약
2012–2022년 WashU의 여러 프로젝트에서 같은 10분 영화 클립을 본 성인 58명의 HD-DOT 데이터를 모아 채널(SNIRF)·NeuroDOT·표준공간(NIfTI) 형식으로 공개하고, pulse SNR과 GVTD(움직임 대용) 품질 지표, intersubject correlation으로 기술적 타당성을 보였다.

## 핵심 내용

### 배경
- 실험실 과제는 통제가 강하지만 일상 경험의 풍부함이 없다. 영화는 청각·시각·언어를 동시에 자극해 **10분 영화가 30분의 영역별 과제를 대신**할 수 있고, 시간적 대응에 기반한 기능 연결성 분석에도 쓸 수 있다.
- 광학 영상의 장점: 무소음(fMRI의 청각 혼입 없음), **인공와우·DBS 전극 같은 이식 기기 사용자 측정 가능**, 대면 상호작용 측정. 전통적 fNIRS의 약점(좁은 커버, 고르지 않은 민감도, 두피 성분 제거용 깊이 정보 부족)을 HD-DOT가 보완한다.
- 기존 공개 fMRI 영화 데이터셋을 보완하고, 품질 관리 지표·움직임 처리·준연속 변수 모델링 같은 방법 개발을 돕는 것이 목적.

### 참가자·자극·절차
- **58명**, 18–76세(평균 31세), 남 23·여 35, 오른손 55·왼손 2·양손 1, 49명이 영어 모국어. 정상 시력·청력, 신경질환 병력 없음. WashU HRPO 승인(3개 protocol).
- **36명이 두 번 이상 시청 → 총 106 세션**(초록 기준).
- 자극: *The Good, the Bad, and the Ugly*(1966) 16:48–27:30 구간 약 10분. 더 길게 본 참가자는 같은 구간으로 잘랐다. 이전 시청 여부는 체계적으로 기록하지 않았다(대부분 처음 본다고 답함). 같은 클립을 청각·시각·운동·언어·resting-state 과제와 함께 썼고, 그중 7명의 분석은 Fishell 2019로 이미 출판(공개 데이터는 아님).
- 방음실, 76 cm 거리 LCD, 스피커 약 150 cm·±21°, 약 65 dBA(보정 안 함). 실시간 coupling coefficient로 캡 결합 최적화. Psychophysics Toolbox 3.

### 장비
- 연속파(CW) HD-DOT 캡 두 종류: (1) **광원 96·검출기 92**(LED 750·850 nm) — 9명, fMRI와 localizer·영화·resting-state 연결성으로 검증된 장비. (2) 위에 패드를 더한 **광원 128·검출기 125**(레이저 685·830 nm) — 49명.
- 최근접 1–4번째 거리 **1.3, 3.0, 3.9, 4.7 cm**, 시간·주파수·공간 인코딩으로 **10 Hz**.
- 원자료(.mat, SNIRF)에는 전체 측정이 있지만, 분석·NIfTI는 일관성을 위해 49명의 추가 운동 패드 측정을 빼고 **96×92 구성으로 통일**.

### 처리 (NeuroDOT)
- log-mean ratio → run 중 GVTD가 가장 낮은 60초 구간에서 시간 표준편차 **≥ 7.5%**인 측정 제외 → 남은 비율: 1번째 이웃 644쌍 중 **99 ± 1%**, 2번째 이웃 1068쌍 중 **95 ± 5%**. SNR이 낮아 **3번째 이웃 이상은 사용하지 않음**.
- 0.02 Hz 고역통과 → **1번째 이웃(1.3 cm) 평균을 global superficial signal로 회귀** → 0.5 Hz 저역통과(심박 제거) → 10→1 Hz downsampling.
- 5조직(두피·두개골·CSF·회백질·백질) **atlas** 기반 광 전파 모형, Tikhonov + 공간가변 정규화 재구성, HbO·HbR·HbT 계산, 3×3×3 mm 표준 atlas로 affine 재표집 → NIfTI. ndot2snirf → snirf2bids로 BIDS 메타데이터.

### 기술적 검증
- **품질 지표 2개**(객관적 움직임 측정 없음):
  - **GVTD**(global variance of temporal derivatives): 광량 시간 미분의 전역 분산, fMRI DVARS와 비슷한 움직임 대용. 이전 연구에서 가속도계 움직임과 높은 상관.
  - **Pulse SNR**: 광학밀도 신호의 0.5–2 Hz 창에서 심박 피크 FFT 크기 대 잡음 바닥(NeuroDOT PlotCapPhysiologyPower). pulse SNR이 낮으면 주로 optode–두피 결합 불량이고 혈역학 대역 SNR도 낮을 가능성이 크다.
- **Intersubject correlation(ISC)**: 참가자별 pulse SNR이 가장 높은 세션 하나만 사용, 프레임 평균 제거 후 모든 쌍의 voxel별 Pearson 상관. **청각·시각피질에서 가장 높음**(이전 fMRI·HD-DOT와 일치).
- **SNR 집단별**: low 3.0–6.0, medium 6.0–14.5, high 14.5–25.5로 나누면 **high 집단에서 r이 뚜렷이 높고 감각 영역 밖으로 확장**.
- **움직임 censoring**: GVTD > 5×10⁻⁴인 프레임을 해당 쌍 계산에서 제외. 절대 r은 낮아졌지만 공간 패턴은 유지 → 시간 정렬이 맞다는 근거. censoring 후 집단 평균 r: 0.0019(s² 0.0068), 0.0021(s² 0.0061), **0.0084(s² 0.0131)**, Welch ANOVA **F = 13.4, p = 4.2×10⁻⁶**.

### 내부 불일치·주의점
- **거리 정보**: 초록은 1–4번째 이웃(최대 4.7 cm) 배열을 강조하지만, 실제 처리·NIfTI에는 **1·2번째(1.3·3.0 cm)만** 썼다.
- **품질 지표 명칭·단위**: 같은 지표를 본문은 "pulse SNR", Fig. 4·집단 정의는 "pulse amplitude"로 부르고, Fig. 3 색 막대는 dB(7.9–27.6)로, 집단 구분은 3–25.5 범위의 단위 없는 값으로 표시해 단위가 섞여 있다. Welch's ANOVA는 "Welsh's"로 오기.
- **세션 구성**: 106 세션과 "36명 반복 시청"은 초록에만 있고, 본문은 세션별 구성(누가 몇 번, 어느 캡)을 따로 표로 주지 않는다.
- **장비 이질성**: 두 캡(LED vs 레이저, 파장 다름)이 섞였고 수집 기간이 10년(2012–2022)에 걸친다. 분석은 96×92로 맞췄지만 파장·광원 차이는 남는다.
- **atlas 기반 광 모형**이라 개인 해부 차이를 반영하지 않는다(같은 그룹의 [[fogarty-2025-functional-brain-mapping-using]]은 개인 MRI 모형 사용).
- 저역통과 0.5 Hz는 같은 그룹 [[fogarty-2025-functional-brain-mapping-using]]의 0.2 Hz와 다르다(재분석 시 맞춰 볼 지점).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 위키에서 처음 들어온 **공개 HD-DOT 자연 자극 데이터셋**.
- [[fogarty-2025-functional-brain-mapping-using]] — 같은 그룹·같은 영화 클립을 VHD-DOT(9.75 mm)와 개인 fMRI로 분석. 본 데이터셋(13 mm HD)과 해상도·디코딩을 비교할 짝.
- [[markow-2025-ultra-high-density-imaging]] — 같은 그룹의 밀도 비교 연구. 본 데이터의 장비 세대(13 mm)가 그 논문의 "HD 기준선".
- [[middell-2026-cedalion-tutorial-a-python-based]] — SNIRF·BIDS 입력을 받는 Python 분석 프레임워크. 이 데이터셋을 바로 불러 연습할 수 있다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 데이터 품질(SNR)이 낮을수록 분석 결과가 갈린다는 재현성 연구. 본 데이터셋의 "SNR 집단별 ISC 차이"와 같은 방향의 경고.
- [[yucel-2021-best-practices-for-fnirs]] — §7.1(데이터 공유·SNIRF·BIDS) 권고의 실제 구현 사례. 채널별 남은 측정 비율 보고(§3.4.1)도 충족.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — §4.3–4.4가 전망한 SNIRF·BIDS 기반 공유·클라우드 재분석 흐름의 실례.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 이 데이터셋에 없는 전신 생리 동시 기록이 왜 필요한지의 근거.
- [[concept-cue-reactivity]] — 자연 자극(영화) ISC 설계를 음식 영상 cue 연구로 옮길 때의 참조(위키 해석).
- [[eggebrecht-2014-mapping-distributed-brain-function-and]] — 같은 WashU HD-DOT 장비 계열의 원 논문. HD-DOT/fMRI 쌍 자료를 XNAT에 먼저 공개.
