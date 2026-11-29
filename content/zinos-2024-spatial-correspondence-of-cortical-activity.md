---
title: "Spatial correspondence of cortical activity measured with whole head fNIRS and fMRI: toward clinical use within subject (Zinos 2024)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2024 Neuroimage. Spatial correspondence of cortical activity measured with whole head fNIRS and fMRI- Toward clinical use within subject.pdf"
authors: [Anthony Zinos, Julie C. Wagner, Scott A. Beardsley, Wei-Liang Chen, Lisa Conant, Marsha Malloy, Joseph Heffernan, Brendan Quirk, Robert Prost, Mohit Maheshwari, Jeffrey Sugar, Harry T. Whelan]
year: 2024
journal: "NeuroImage 290 (April 2024). raw 파일은 Marquette e-Publications의 저자 수락본(author's version)이며 DOI 표기가 비어 있다."
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **머리 전체(102채널) [[concept-fnirs|fNIRS]]를 같은 날 fMRI와 개인 단위로 겹쳐 본 검증 연구.** 개인 수준에서 fNIRS는 fMRI 활성 voxel의 약 절반(TPR 평균 47–52%)을 잡았지만, fNIRS가 "활성"이라 한 voxel 중 fMRI와 겹친 것은 약 40%(PPV 41.5%, 운동 과제)뿐이었고 개인 DSC는 0.03–0.66으로 흩어졌다.
> - **섭식 연구에 주는 교훈**: 음식 cue 과제에서 개인별 전전두 "활성 지도"를 그리면 그중 상당 부분이 fMRI로는 확인되지 않는 위양성일 수 있다. 저자들은 그 원인으로 두피 혈류·움직임 같은 과제 연동 비피질 신호를 꼽고 **short-separation 채널**을 해법으로 든다. 이 연구는 short 채널 없이 PCA로만 두피 성분을 뺐다.
> - 개인 수준 공간 정확도를 높인 요소는 **optode 3D 디지타이징 + 개인 MRI 기반 Monte Carlo forward model**이었다. 개인 반응자 판정을 목표로 하는 DTx·음식 cue 연구라면 이 둘을 기본으로 갖추고, OFC·dlPFC 같은 관심 영역에는 밀도를 높인 배열을 쓰는 편이 낫다([[concept-diffuse-optical-tomography]]).

# Spatial correspondence of cortical activity measured with whole head fNIRS and fMRI: toward clinical use within subject

- **저널/연도**: NeuroImage 290 (2024년 4월 15일). raw 파일은 저자 수락본이다(출판본과 다를 수 있음).
- **소속**: Marquette University·Medical College of Wisconsin 의공학과, MCW 신경과, Children's Wisconsin, Children's National Medical Center. 교신 Scott A. Beardsley.

## 한 줄 요약
건강한 성인 18명(시각 과제는 9명)이 같은 날 머리 전체 fNIRS(NIRScoutX, 광원 32·검출기 32, 102채널)와 3T fMRI에서 손가락 두드리기·체커보드 과제를 했다. 개인 MRI 기반 Monte Carlo forward model과 LORETA로 fNIRS를 voxel 공간에 재구성해 fMRI와 비교하자, **집단 수준 TPR은 최대 68%(평균 53%), PPV 51%, DSC 0.37–0.60**이었고, **개인 수준 TPR은 운동 47.25%·시각 51%, PPV는 운동 41.5%, DSC는 0.03–0.66**이었다. 저자들은 개인 수준 위양성이 두피 혈류·움직임 같은 과제 연동 비피질 신호에서 왔을 가능성이 크다고 보고 short-separation 채널 도입을 권한다.

## 핵심 내용

### 배경 — 왜 "개인 수준·머리 전체"인가
- fNIRS와 fMRI는 둘 다 혈역학 반응을 잰다. fMRI는 oxy/deoxy Hb의 자기적 성질 차이를 합쳐서 보고, fNIRS는 Beer–Lambert 법칙으로 HbO와 HbR을 따로 잰다.
- 시간적 대응(fNIRS–fMRI 시계열 상관)은 여러 연구에서 확인됐고, 그 강도는 두피–뇌 거리에 따라 달라진다(Cui 2011 인용).
- 공간적 대응을 본 선행 연구: 산수 과제에서 voxel 중첩 5–59%(Hernández-Martin 2017), 정중신경 자극에서 HbO–BOLD 공간 상관 R = 0.57·질량중심 최소 9 mm 차이(Huppert 2017). 그러나 모두 **ROI에 optode를 몰아 붙이고 집단 수준**으로 분석했다.
- 임상에 쓰려면 활성 위치를 미리 모르는 상황에서 **피질 전체를 개인 단위로** 맞혀야 한다. 머리 전체 배열은 과제와 먼 영역까지 덮어 **위양성률을 추정**할 수 있게 한다.

### 방법
- **참가자**: 사전 선별(간단한 운동 과제에서 fNIRS 반응이 강하게 잡히는 사람만) 후 건강한 오른손잡이 성인 22명(39.1 ± 15.1세, 남 6). 20명이 두 세션을 마쳤다(1명 fMRI 중 후두부 불편, 1명 optode 불편으로 중단). 운동 영역 채널 보정이 나쁜 2명을 빼 **운동 과제 18명**(40.5 ± 15.0세, 남 4), **시각 과제는 그중 9명**(37.5 ± 14.3세, 남 2).
- **fNIRS**: NIRx **NIRScoutX** 연속파, **760·850 nm**, 최대 출력 25 mW, 샘플링 **3.125 Hz**. 광원 32·검출기 32, 거리 약 3 cm, **102채널**. Polhemus FastTrack으로 채널·해부학 기준점 디지타이징. 어두운 방에 앉아 60 cm 거리 44 cm 화면 시청. **short-separation 채널 없음**.
- **fMRI**: GE 3T Signa Premier. T1(1 mm 등방), EPI TR 2.0 s·TE 23 ms·3.5 mm 등방·41 slice. 운동 205 volume, 시각 240 volume. fMRI 중에도 같은 캡을 쓰고 일부 채널 위치에 비타민 E 캡슐을 붙여 등록을 확인.
- **과제(블록, 20 s 과제/20 s 휴식)**: (1) 순차 손가락 두드리기 — 화면에 RIGHT/LEFT 단어, 손당 10블록. (2) 8 Hz 반전 체커보드 쐐기(시야 40°, 동심원 17개 × 쐐기 20개) — 9명이 12주기. 순서는 참가자·세션마다 무작위. fNIRS 세션 전 5분 휴식 기저선.
- **fNIRS 채널 분석**(MATLAB + NIRS Brain AnalyzIR, [[santosa-2018-the-nirs-brain-analyzir]]): 광학밀도 변환 → **TDDR** 움직임 보정 → MBLL → **5분 기저선의 머리 전체 PCA**로 두피 성분 제거(전역 분포이거나 심박·호흡·Mayer wave 주파수인 성분; HbO에서 보통 1–3개, HbR에서 0–2개 제거) → **AR 사전백색화 + IRLS GLM**(canonical HRF) → 집단은 mixed-effects, Benjamini–Hochberg FDR.
- **영상 재구성**: Brainstorm + **NIRSTORM** + MCXLAB. 개인 T1을 CAT12로 두피·두개골·CSF·회백질/백질로 분할하고, 채널당 **10⁷ 광자 Monte Carlo**로 민감도 행렬 계산(조직 광학 계수는 Strangman 2003). 채널 t값을 **LORETA**(l-curve로 정규화 계수)로 voxel에 역투영.
- **임계값**: 최대 총 민감도의 **1% 미만 voxel은 마스크**(fMRI도 같은 voxel 제외). 진폭 임계값은 채널 t값을 표준정규에서 뽑아 역모형에 통과시킨 **10,000회 null 분포**로 정했다. p를 [0.0001, 0.1] 범위에서 바꿔 **fMRI와의 평균 DSC가 최대가 되는 값**을 골랐다: 개인 운동 p = 0.0599, 시각 p = 0.0405, 집단 운동 p = 0.0003.
- **fMRI 분석**: fMRIPrep 1.4.1, 4 mm FWHM 평활, AFNI 3dREMLfit(운동 6 parameter 공변량), 집단 3dttest++, voxel p < 0.001 + 3dClustSim 군집 보정 p < 0.05.
- **비교 지표**: fMRI를 기준(gold standard)으로 TP/FP/FN을 세고 **PPV = TP/(TP+FP)**(fNIRS 활성 중 fMRI와 겹친 비율), **TPR = TP/(TP+FN)**(fMRI 활성 중 fNIRS가 잡은 비율), **DSC = 2TP/(2TP+FP+FN)**. 국소 활성이라 특이도는 의미가 없어 쓰지 않았다. 개인 간 공간 변이는 MNI 정규화 후 모든 쌍의 DSC(운동 18명 → 153쌍), Wilcoxon 순위합 검정.

### 결과 1 — 채널 수준
- 대표 참가자에서 반대쪽 운동피질의 HbO 증가·HbR 감소가 뚜렷했고, 같은 쪽 운동피질에도 작은 변화가 있었다. 그런데 **후두 채널에서도 두 색소·두 조건 모두 유의한 활성**이 나왔고, 왼손 HbR은 전두 채널에서 반대 부호로 유의했다(FDR p < 0.05, 임계 T = 2.47).

### 결과 2 — 개인 수준 fNIRS–fMRI 대응 (Table 2)
| 과제 | n | Hb | TPR 평균 [범위] | PPV 평균 [범위] | DSC 평균 [범위] |
|---|---|---|---|---|---|
| 오른손 운동 | 18 | HbO | 0.50 [0.02, 0.88] | 0.40 [0.06, 1.00] | 0.36 [0.03, 0.66] |
| | | HbR | 0.47 [0.05, 0.85] | 0.41 [0.03, 0.98] | 0.36 [0.04, 0.64] |
| 왼손 운동 | 18 | HbO | 0.47 [0.14, 0.93] | 0.43 [0.12, 0.83] | 0.40 [0.16, 0.64] |
| | | HbR | 0.45 [0.06, 0.81] | 0.42 [0.02, 0.79] | 0.39 [0.03, 0.59] |
| 시각 | 9 | HbO | 0.52 [0.07, 0.87] | 0.55 [0.31, 0.75] | 0.47 [0.14, 0.61] |
| | | HbR | 0.50 [0.20, 0.90] | 0.45 [0.17, 0.93] | 0.39 [0.24, 0.54] |
- 주된 중첩은 반대쪽 체감각·운동피질. 모든 비교에 fNIRS-only(위양성) 군집이 있었다. fMRI-only 영역은 대개 중첩 영역 옆이었다. **고랑(sulcus)과 반구 사이 활성은 fNIRS 민감도 임계 아래**였다.
- 시각 과제에서는 fMRI-only 활성이 fNIRS 군집보다 뒤쪽·아래쪽에 있었고, 위양성 군집은 더 드물고 fMRI 활성 옆에 몰려 있었다 → 저자 해석은 "가짜 신호보다 공간해상도 한계".
- 개인 간 공간 변이(쌍별 DSC 중앙값): fMRI 0.45, fNIRS HbO 0.47, HbR 0.48. HbO vs HbR 차이 없음(p = 0.44), fMRI vs fNIRS는 유의(p < 0.05). 저자들은 fNIRS가 더 흐릿해서 사람 간 지도가 더 비슷해졌다고 해석한다.

### 결과 3 — 집단 수준 (Table 3, 운동 과제만)
| 과제 | Hb | TPR | PPV | DSC |
|---|---|---|---|---|
| 왼손 | HbO | 0.68 | 0.50 | 0.58 |
| | HbR | 0.29 | 0.50 | 0.37 |
| 오른손 | HbO | 0.57 | 0.41 | 0.48 |
| | HbR | 0.58 | 0.63 | 0.60 |
- 집단 fNIRS 활성은 더 성겨서 PPV·DSC가 개인보다 높았다. 같은 쪽 운동피질의 작은 fMRI 군집은 fNIRS가 놓쳤다. 시각 과제는 표본이 작아 집단 분석을 하지 않았다.

### 저자 주장
- 집단 TPR 평균 53%(29–68%)는 Hernández-Martin 2017의 최대 59%와 비슷하고 그 연구 전체 평균 26.2%보다 높다.
- **HbO와 HbR 중 어느 쪽이 fMRI와 더 잘 맞는다는 뚜렷한 차이는 없었다**(선행 연구도 HbO 우세·HbR 우세로 갈림).
- 선행 연구와 달리 fNIRS 활성의 공간 범위가 fMRI와 비슷했다. LORETA의 평활 정규화가 넓은 활성을 선호하기 때문일 수 있고, 그 대가로 국소 원천(같은 쪽 운동피질) 민감도가 떨어졌다.
- 개인 수준에서 TPR이 유지된 것은 3D optode 위치 측정과 개인 머리 모형 등록 덕분이라고 본다.
- 개인 DSC가 넓게 흩어진 이유: 활성 피질과 optode의 상대 위치 차이, 조직 분할 정확도. 3 cm 성긴 배열의 점확산함수 FWHM은 **21.46 ± 4.6 mm**(White & Culver 2010 인용), 3T gradient-echo fMRI는 **3.9 ± 0.7 mm**(Parkes 2005 인용).
- 위양성의 원인 후보: 과제에 묶인 두피 혈류·움직임 아티팩트, Mayer wave 등 비피질 흡수. 해법으로 **short-separation 검출기(< 1 cm)**, ROI 고밀도·개인 최적 몽타주, HD 격자(국소화 오차 최대 5배 감소, White & Culver 2010), fNIRS에 맞는 **군집 크기 임계화** 개발을 제안한다.
- 임상 응용 예: 국소 뇌전증 발작의 침상 감시, EEG 병합.

### 한계 (원문 + 위키 메모)
- 시각 과제는 9명뿐이라 집단 분석이 없다(저자 명시).
- 표본이 여성 위주(운동 18명 중 남 4).
- **선별 편향**(위키 메모): 등록 전에 운동 과제 fNIRS 반응이 강한 사람만 뽑았다. 일반 환자 집단에서는 대응이 더 낮을 수 있다.
- **임계값 순환성**(위키 메모): fNIRS 진폭 임계값을 "fMRI와 DSC가 최대가 되도록" 골랐다. 보고된 TPR·PPV·DSC는 fMRI 정보가 없는 실제 임상 상황보다 낙관적인 상한에 가깝다.
- fMRI에는 군집 보정을 했지만 fNIRS에는 하지 않아 위양성이 fNIRS 쪽에 더 많이 생길 수 있다(저자 명시).
- short-separation 채널이 없고 생리 신호(심박·호흡·혈압)도 기록하지 않았다. 두피 성분은 휴식기 PCA로만 뺐다.
- fNIRS와 fMRI는 같은 날 **다른 세션**이라 동시 측정이 아니다. 세션 간 상태 차이도 대응 수치에 섞인다.
- 수치 표기: 초록의 "개인 평균 중첩 최대 47.25%"와 "PPV 41.5%"는 운동 과제 4개 값의 평균이고, 시각 과제 TPR(0.52)·PPV(0.55)는 이보다 높다. "최대"라는 표현이 표와 맞지 않는다.

### 위키 내 다른 주장과의 관계
- ⚠️ **개인 수준 신뢰도**: [[kelly-2026-evaluating-the-reliability-of-functional]]는 조건 대비의 재검사 ICC 0.13을 보고하면서도 **집단 ROI 공간 패턴은 r = .87로 안정적**이라고 했다. 이 연구는 다른 축(같은 날 fMRI 대비 **공간 타당도**)에서 개인 DSC가 0.03–0.66으로 넓게 흩어짐을 보였다. 두 연구 모두 "집단은 견고, 개인은 불안정"이라는 결론이지만, 하나는 시간 안정성, 다른 하나는 공간 정확도를 쟀으므로 수치를 직접 비교하지 않는다. [[yucel-2025-fnirs-reproducibility-varies-with]]의 FRESH(개인 수준 팀 간 일치도 낮음)와도 같은 방향이다.
- ⚠️ **HbO vs HbR**: 위키는 과제 유발 두피 아티팩트가 HbO에 몰린다고 적는다([[kirilina-2012-the-physiological-origin-of]], [[overview-fnirs-methodology]] §8). 그런데 이 연구에서는 fMRI 대응에서 HbO·HbR 간 뚜렷한 우열이 없었고, 집단 왼손 과제에서는 오히려 HbR TPR이 0.29로 가장 낮았다. 이 연구는 두피 성분을 PCA로 미리 뺐으므로 HbO의 오염이 일부 줄었을 수 있다(위키 해석).
- **공간해상도**: 점확산 FWHM 약 21 mm는 위키의 "공간해상도 2–3 cm"([[pinti-2020-the-present-and-future-use]])와 맞고, HD/VHD-DOT의 10–16 mm([[concept-diffuse-optical-tomography]], [[fogarty-2025-functional-brain-mapping-using]])보다 거칠다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS 허브. fNIRS–fMRI 공간 대응을 개인 수준에서 정량한 근거.
- [[overview-fnirs-methodology]] — 방법론 지도. §5(재현성)·§8(충돌)에 이 연구의 개인 수준 공간 대응 수치를 넣었다.
- [[concept-diffuse-optical-tomography]] — Monte Carlo forward model·역문제 재구성의 개념 허브. 이 연구는 HD가 아닌 3 cm 성긴 배열에 DOT식 재구성을 적용한 사례다.
- [[santosa-2018-the-nirs-brain-analyzir]] — 이 연구가 채널 분석에 쓴 도구(AR-IRLS GLM, mixed-effects).
- [[kelly-2026-evaluating-the-reliability-of-functional]] — 개인 수준 재검사 신뢰도. 이 연구는 개인 수준 공간 타당도.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 개인 수준 결론이 파이프라인에 따라 흔들린다는 FRESH 결과.
- [[tachtsidis-2016-false-positives-and-false]] — 저자들이 위양성의 원인으로 든 과제 연동 두피·전신 생리 혼입의 개념 틀.
- [[kirilina-2012-the-physiological-origin-of]] — 두피 아티팩트가 HbO에 몰린다는 근거. 이 연구의 HbO/HbR 무차이와 대조.
- [[fogarty-2025-functional-brain-mapping-using]] — 밀도를 높였을 때의 공간해상도. 저자들이 해법으로 든 HD 격자의 실제 예.
- [[yucel-2021-best-practices-for-fnirs]] — short-separation 채널 없이 long 채널만 쓴 성인 결과를 권하지 않는 지침. 이 연구의 핵심 한계와 직결.
- [[pena-2003-sounds-and-silence-an-optical]], [[jiang-2012-neural-synchronization-during-face-to-face]], [[hakim-2023-quantification-of-inter-brain-coupling]] — 같은 배치로 들어온 fNIRS 논문.
