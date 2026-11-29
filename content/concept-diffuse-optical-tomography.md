---
title: "DOT (diffuse optical tomography, 확산 광단층촬영)"
type: concept
created: 2026-11-29
updated: 2026-11-30
aliases: [DOT, HD-DOT, VHD-DOT, UHD-DOT, 확산 광단층촬영]
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> DOT는 겹치는 여러 거리의 [[concept-fnirs|fNIRS]] 측정을 3차원 영상으로 재구성해, 채널 지도 수준이던 fNIRS를 **fMRI에 가까운 피질 지도**로 끌어올린 방법이다. 섭식 연구자에게 의미 있는 점은 다음과 같다.
> - **밀도가 해상도와 디코딩을 바꾼다.** 13 mm → 9.75 mm → 6.5 mm로 간격을 좁히면 해상도와 디코딩이 좋아진다. VHD-DOT의 자연 영화 4-way 디코딩은 68.8%로 fMRI(75%)에 근접했다([[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]]). 음식 vs 비음식 cue 디코딩이나 음식 영상 같은 자연 자극 연구라면 sparse 배열보다 HD 이상 배열을 쓰는 편이 낫다(위키 해석).
> - **보이는 것은 피질뿐이다.** 시상하부·선조체·섬엽 깊은 부분은 원리상 측정할 수 없다([[fogarty-2025-functional-brain-mapping-using]]).
> - **고해상도 장비는 대부분 fiber 기반 고정형이다.** 착용형(LUMO, ninjaNIRS)은 아직 유선이거나 무겁다. 실제 식사 장면 측정과 해상도 사이에서 장비를 골라야 한다([[vidal-rosas-2023-wearable-high-density-fnirs-and]], [[obrien-2024-ninjanirs-an-open-hardware]]).

# DOT (diffuse optical tomography, 확산 광단층촬영)

## 한 줄 요약
여러 source–detector 거리의 겹치는 근적외선 측정(y)을 head model로 만든 민감도 행렬(A)과 정규화 역변환으로 피질 흡수 변화 영상(x)으로 바꾸는 방법이다(y = Ax). 고정 거리 채널 지도(topography)와 구별된다. 측정 밀도에 따라 HD(약 13 mm), VHD(9.75 mm), UHD(6.5 mm)로 나뉜다([[pinti-2020-the-present-and-future-use]], [[yucel-2021-best-practices-for-fnirs]], [[fogarty-2025-functional-brain-mapping-using]]).

## 핵심 내용

### 정의 — DOT와 "고밀도"
- fNIRS 배열은 고정 거리 지형도(topography)와 다거리 중첩 채널의 DOT(단층영상)로 나뉜다. DOT는 fMRI에 가까운 공간해상도의 3차원 영상을 주지만, 고밀도 전두부 배열의 무게와 인체공학 문제는 남아 있다([[pinti-2020-the-present-and-future-use]]).
- **HD의 기준**: short(<15 mm)부터 long(30 mm)까지 최소 3개 거리, 공간적으로 겹치는 민감도, optode 밀도 0.5–2 cm⁻² 이상([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
- **HD-DOT의 계보**: Zeff 2007, Eggebrecht 2014 계열의 HD-DOT는 측정 약 1200–2500개, 간격 약 13 mm, 해상도 약 13–16 mm로 fMRI 수준의 활성과 네트워크를 복원했다([[fogarty-2025-functional-brain-mapping-using]]).
  - **Eggebrecht 2014 원 논문**: CW, LED 750·850 nm, APD, 광원 96·검출기 92, 최근접 1.3 cm(2–4번째 3.0·3.9·4.7 cm), 파장당 SD 쌍 >1,200개, 10 Hz, 광섬유 188개를 의자 위 "double-halo"에 매단 고정형이다. 피험자 MRI FEM head model로 연질막 아래 약 10 mm까지 민감도를 유지한다고 썼다. 이 논문의 PSF는 13 mm로, fMRI를 13 mm FWHM으로 흐려 비교했다([[eggebrecht-2014-mapping-distributed-brain-function-and]]).
- **DOT 이전의 단계**(2014년 리뷰의 정리): 같은 거리 배열 + backprojection(해상도 ≈ 채널 중점 간격, 표층에 민감) → 약 5 mm 짧은 채널 추가 → 다거리 중첩 측정 + 3D 재구성. 육각 배열은 직사각 배열보다 동적 범위 요구가 낮다(Boas 2004). 해상도를 가장 크게 좌우하는 것은 측정 밀도이고, 중첩 경로 수에 따른 이득은 점근적으로 줄어든다(Tian 2009)([[scholkmann-2014-a-review-on-continuous-wave]]). 이 점근 이득은 6.5 mm 아래(3.25 mm)에서 이득이 작았다는 시뮬레이션과 같은 방향이다([[markow-2025-ultra-high-density-imaging]]).
- 10–40 mm의 연속 분포 채널은 두피(비뇌) 혈역학을 깊이로 분리하는 데도 유리하다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).

### Forward model과 재구성
- **기본식**: y = Ax(+ 잡음 n). A는 head model에서 계산한 민감도 행렬이다([[fogarty-2025-functional-brain-mapping-using]], [[yucel-2021-best-practices-for-fnirs]]). AnalyzIR는 이 forward model을 "Jacobian"으로 부른다([[santosa-2018-the-nirs-brain-analyzir]]).
- **보고할 단계**([[yucel-2021-best-practices-for-fnirs]] §3.6.9): (1) 머리 해부(개인 MRI 또는 잘 맞는 atlas), (2) 조직 분할, (3) mesh 생성(조직 수, 광학 특성), (4) 배열 정합, (5) 민감도 모형, (6) 정규화.
- **head model**:
  - 개인 T1·T2 MRI로 만든 5층 head mesh: FreeSurfer + NeuroDOT 분할, NIRFAST FEM, 약 20만 voxel([[fogarty-2025-functional-brain-mapping-using]]).
  - 5조직(두피·두개골·CSF·회백질·백질) MRI 기반 mesh, 확산 방정식 FEM(NIRFAST)([[markow-2025-ultra-high-density-imaging]]).
  - atlas 기반 5조직 광 전파 모형. 개인 해부 차이는 반영하지 않는다([[sherafati-2025-a-high-density-diffuse-optical]]).
  - 확산 방정식은 FEM(TOAST++, NIRFAST)이나 Monte Carlo로 푼다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
  - Cedalion의 두 표면(두피·피질) 모형은 미지수를 10만–50만 voxel에서 1만–5만 vertex로 줄인다. 개인 MRI 또는 ICBM-152·Colin27 atlas를 쓸 수 있다([[middell-2026-cedalion-tutorial-a-python-based]]).
- **정규화 역변환**:
  - Tikhonov(λ1 = 0.01) + 공간가변 정규화(λ2 = 0.1, 표면 편향 보정)([[fogarty-2025-functional-brain-mapping-using]]).
  - λ1(최대 특이값에 대한 비율)로 잡음–해상도를 조절한다. 13 mm 격자는 λ1 ≈ 0.005–0.01에서 0이 아닌 특이값이 바닥나 해상도 한계에 닿았다. 6.5 mm 격자는 λ1을 낮출수록 계속 좋아졌다([[markow-2025-ultra-high-density-imaging]]).
  - 영아 LUMO 연구는 계산 부담을 줄이려 블록 평균을 먼저 하고 0차 Tikhonov(0.01)로 재구성했다. 재구성에는 <40 mm 채널만 썼다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
  - AnalyzIR는 계층 Bayesian ReML로 영상과 잡음 hyperparameter를 함께 추정해 사용자가 조정할 값이 없다. 집단은 모든 참가자를 한 역문제로 동시에 푼다([[santosa-2018-the-nirs-brain-analyzir]]).
- **정합**: 해상도가 높아질수록 해부 정합 오차가 드러난다. 개인 광 모형의 위치를 같은 참가자 fMRI 지도와 Dice > 0.2가 될 때까지 조정한 사례가 있다([[fogarty-2025-functional-brain-mapping-using]]). photogrammetry 정합은 Cedalion notebook에 있다([[middell-2026-cedalion-tutorial-a-python-based]]).

### 해상도 지표
- **FWHM**(점 퍼짐 함수 폭), **위치오차**(PSF 중심과 목표 사이 거리), **유효 해상도**(둘을 합친 공간 불확실성), **SNR**. 단일 voxel 활성을 넣어 PSF를 재구성하는 시뮬레이션으로 계산하고, 깊이 5–25 mm에서 평가한다([[fogarty-2025-functional-brain-mapping-using]]).
- 실제 기능 데이터에서는 활성 부피의 세제곱근(FVHM^1/3)과 1/FVHM을 같은 NSR에서 비교한다([[markow-2025-ultra-high-density-imaging]]).
- **커버리지**: 1 cm³ 조직의 μa가 10% 변할 때 강도가 1% 넘게 변하면 "민감"으로 본다(Brigadoi 2018 지표). 집단 영상은 참가자 75% 이상이 커버하는 노드만 쓴다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
- **시뮬레이션의 공통 한계**: 두 WashU 시뮬레이션 모두 채널 간 잡음 공분산을 0으로 두었다([[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]]).

### 밀도와 해상도의 trade-off — 13 → 9.75 → 6.5 mm
- **원리**: optode 밀도는 간격의 제곱에, 측정(SD 쌍) 수는 간격의 4제곱에 비례해 늘어난다. 초기 시뮬레이션은 깊이 15 mm에서 5–7 mm 해상도를 예측했지만, 13 mm HD-DOT의 실제 해상도는 약 13–16 mm에 그쳤다([[markow-2025-ultra-high-density-imaging]]).
- **VHD 9.75 mm**: 측정 밀도가 HD의 4배다. FWHM은 VHD 10–13 mm, HD 13–16 mm였고 네 지표 모두 VHD가 나았다. 전두피 배열로 MRI 피질 voxel의 36.9%를 덮었다. 저자들은 6.5 mm를 전두피로 키우면 부담에 비해 이득이 작다고 보고 9.75 mm를 절충점으로 택했다([[fogarty-2025-functional-brain-mapping-using]]).
- **UHD 6.5 mm**: 같은 장비의 14.5 mm 부분집합(HDss)보다 FWHM이 30–50% 작았다. 시뮬레이션은 깊이 8–20 mm에서 13 → 6.5 mm로 해상도 5–7 mm, 위치오차 2–4 mm, 유효 해상도 1.5–2.0배 개선을 예측했다. 재구성에 쓸 수 있는 채널(≤40 mm)은 파장당 4,917개로 같은 면적 13 mm 격자의 약 20배다. 6.5 mm 아래(3.25 mm)는 시뮬레이션에서 이득이 작았다([[markow-2025-ultra-high-density-imaging]]).
- **대가**: fiber 기반에서 6.5 mm 배열은 13 mm보다 4배 무겁다. 광전자 쪽으로는 동적 범위를 30배 이상 늘려야 하고(약 3×10⁸), dwell time이 1/10로 줄어든다. 저자들의 메시지는 fiberless/무선 DOT에서도 격자 밀도를 높게 유지하라는 것이다([[markow-2025-ultra-high-density-imaging]]).

### 장비 — fiber 기반 vs 착용형
| 장비 | 형태 | 규모·간격 | 비고 |
|---|---|---|---|
| WashU HD-DOT | fiber | 약 13 mm, 측정 약 1200–2500개 | 해상도 약 13–16 mm([[fogarty-2025-functional-brain-mapping-using]]). 영화 공개 데이터셋의 출처다([[sherafati-2025-a-high-density-diffuse-optical]]) |
| VHD-DOT | fiber, 천장 구조물·의자 고정 | 광원 255·검출기 252, 9.75 mm, <40 mm 측정 약 9,757개, 7.8 Hz | 3D 프린팅 캡, 착용 약 15분(25분이 넘으면 중단), 세션 1–1.5시간. 성인 캡이라 소아에는 못 쓴다([[fogarty-2025-functional-brain-mapping-using]]) |
| UHD-DOT | fiber | 광원 126·검출기 126, 6.5 mm, 후두부 120×55 mm | NEP 19 fW/√Hz, 모든 optode에서 pulse SNR > 20 dB([[markow-2025-ultra-high-density-imaging]]) |
| ninjaNIRS22 | 착용형, 오픈 하드웨어 | 광원 56·검출기 최대 192(실사용 144), 18 mm 육각, 567채널 × 2파장 | 캡 910 g + 몸에 4.7 kg, USB 유선, 8.99 fps. 진짜 SS(<15 mm) 채널이 없다([[obrien-2024-ninjanirs-an-open-hardware]]) |
| Gowerlabs LUMO | 착용형, 모듈형 | 육각 tile(LED 3·광다이오드 4), 10–45 mm | 최초 상용 모듈형 착용 HD-DOT([[vidal-rosas-2023-wearable-high-density-fnirs-and]]). 영아 전두 33 tile 구성은 광원 99·검출기 132, 약 480 g([[collins-jones-2024-whole-head-high-density-diffuse-optical]]) |
| Kernel Flow | 착용형 TD | 모듈당 레이저 1 + 검출기 6, 최소 10 mm | 2023년 시점 전두피를 덮는 유일한 장비(균일하지 않음). 영상 검증은 제한적이었다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]) |
- **현실 제약(2023)**: 전두피·HD·착용·무선을 모두 갖춘 구매 가능한 장비는 없었다. 성인 전두피 HD에는 광원·검출기 각각 약 200개 위치가 필요하다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
- 가정용 착용 헤드밴드([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]])는 sparse 배열이라 DOT가 아니다.

### fMRI 비교와 디코딩
- **HD-DOT(13 mm) vs 같은 피험자 fMRI**(8명, 비동시 측정, fMRI 13 mm 평활)([[eggebrecht-2014-mapping-distributed-brain-function-and]]):
  - 언어 위계 4과제(단어 듣기·읽기·말하기 상상·동사 생성)의 HbO 활성이 Broca 영역을 포함해 fMRI와 공간적으로 겹쳤다. 피험자 간 CNR은 대체로 fMRI의 2배 이내였다.
  - resting-state seed FC 지도의 fMRI 공간 상관: 시각 0.84, 청각 0.77, 운동 0.77, DAN 0.73, FPC 0.83, DMN 0.72. 공통 시야의 seed 13,107개 전체 평균 r = 0.72였다.
  - 시각 → DAN 네트워크 경계가 fcDOT·fcMRI 모두 약 1 cm 범위에서 바뀌었다.
  - DBS를 이식한 파킨슨병 환자 3명에서도 단어 듣기 반응과 RSN을 지도화했다(MRI 금기 집단).
  - 지표가 Fogarty 2025(Dice, 디코딩)와 달라 수치를 직접 비교할 수 없다.
- **VHD-DOT vs 같은 피험자 fMRI**(8명)([[fogarty-2025-functional-brain-mapping-using]]):
  - Dice(25% 임계): 단어 듣기 0.54, 좌측 시각 0.40, 동사 생성 0.30, 우측 시각 0.23. 동사 생성 활성은 fMRI보다 앞쪽으로 이동했다.
  - 6-way localizer 디코딩: 76.4%(우연 16.7%), fMRI 87.5%.
  - 영화 디코딩: 4-way 68.8%(fMRI 75%), 8-way 42.2%(fMRI 65.6%). 평균적으로 fMRI보다 11.1 ± 7.4% 낮았다.
  - 집단 평균 단일 voxel HbO와 BOLD의 상관은 0.66이었다.
  - HbR로도 비슷한 디코딩 결과가 나왔다.
- **UHD-DOT retinotopy**(4명): 자극 위치 디코딩의 평균 절대 위상 오차가 HDss보다 19–35% 낮았다. fMRI와의 유사성은 정성적 비교에 그쳤다. 조직 모형이 시상정맥동을 구분하지 않아 활성 위치가 이동했을 수 있다([[markow-2025-ultra-high-density-imaging]]).
- 기존 fNIRS 디코딩은 보통 2–6범주에, 장비는 100채널 미만에 그쳤다. VHD-DOT는 채널 수가 약 100배라 fMRI 분석 파이프라인을 들여올 수 있다([[fogarty-2025-functional-brain-mapping-using]]).

### 영아 HD-DOT
- 5–7개월 영아 16명에게 머리 전체 LUMO를 씌웠다. 참가자당 <40 mm 유효 채널은 1,380개였다. 양측 측두 활성(우측 posterior STS, 좌측 TPJ)이라는 기존 fNIRS 결과를 재현했고, 감각운동 영역의 역전 반응을 처음 지도화했다. 이 역전 반응은 기저선 동안 영아가 보채며 움직인 결과로 해석됐다. 분석은 GLM과 SS 회귀 없이 블록 평균으로 했다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
- wearable 고밀도 DOT가 SNR을 높이고 영아 배제율을 낮췄다는 보고가 있다(Frijia 등 2021, [[gervain-2023-using-functional-near-infrared-spectroscopy]]).

### 공개 데이터와 도구
- **데이터**:
  - HD-DOT/fMRI 쌍 자료(언어·시각·resting, 성인 8명)를 XNAT.org에 공개한 것이 HD-DOT 공개 데이터의 시작이다([[eggebrecht-2014-mapping-distributed-brain-function-and]]).
  - HD-DOT 영화 시청: 성인 58명(18–76세), 106 세션, OpenNeuro ds004569. SNIRF·NeuroDOT·NIfTI 형식, BIDS 구조다. 품질 지표는 pulse SNR과 GVTD(움직임 대용)이고, 가속도계·심박·호흡 기록은 없다([[sherafati-2025-a-high-density-diffuse-optical]]).
  - VHD-DOT 데이터와 캡 STL은 OXI에서 공개됐고 MRI는 요청 시 제공된다([[fogarty-2025-functional-brain-mapping-using]]).
  - UHD-DOT 데이터는 요청 시 제공된다([[markow-2025-ultra-high-density-imaging]]).
  - 영아 LUMO 데이터는 공개할 수 없고 코드만 DOT-HUB GitHub에 있다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
- **도구**:
  - **NeuroDOT**(MATLAB, NITRC): WashU 계열의 전처리·재구성 도구([[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]], [[sherafati-2025-a-high-density-diffuse-optical]]).
  - **AtlasViewer**: ninjaGUI가 AtlasViewer로 만든 probe geometry를 읽는다([[obrien-2024-ninjanirs-an-open-hardware]]). Cedalion은 AtlasViewer의 표면 기반 재구성을 확장했다([[middell-2026-cedalion-tutorial-a-python-based]]).
  - **Cedalion**(Python): head model, forward model, photogrammetry 정합, 여러 정규화 DOT 재구성, 합성 HRF 증강(ninjaNIRS 2022 resting 데이터 사용)([[middell-2026-cedalion-tutorial-a-python-based]]).
  - **Brain AnalyzIR**: NIRFAST·MMC·MCX 등으로 forward model을 만들고 계층 Bayesian 재구성을 한다([[santosa-2018-the-nirs-brain-analyzir]]).
  - 분석 도구가 3D 재구성용 고채널 장비를 따라가지 못한다는 진단도 있다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
  - 2013년 시점 도구 지도: TOAST(UCL, FEM, 시간분해 자료), NIRFAST(FEM, 형광 재구성 가능), PMI(선형화 확산 방정식, 해부 정보 불가), MCX(GPU Monte Carlo), NAVI(NIRx 상용). forward model 풀이는 FEM, 선형화 해석해, Monte Carlo로 나뉜다([[scholkmann-2014-a-review-on-continuous-wave]]).

### 한계와 이해상충
- **깊이**: 피질 표면만 보인다. 시상하부·선조체·섬엽 깊은 부분은 원리상 보이지 않는다([[fogarty-2025-functional-brain-mapping-using]]). Eggebrecht 2014도 선조체·시상·섬엽·operculum을 볼 수 없다고 명시하고, 대신 모든 알려진 RSN이 표층 피질에 마디를 가진다는 점을 근거로 든다([[eggebrecht-2014-mapping-distributed-brain-function-and]]).
  - ⚠️ 깊이 수치는 기준면에 따라 다르다: 침투 깊이 1.5–2 cm([[pinti-2020-the-present-and-future-use]]), 성인 0.5–2 cm([[huppert-2006-a-temporal-comparison-of-bold]]), HD-DOT 민감도는 **연질막 아래** 약 10 mm([[eggebrecht-2014-mapping-distributed-brain-function-and]]), 거리 종류를 늘리면 20 mm보다 깊은 조직에 민감해진다는 시뮬레이션(Dehghani 2009, [[scholkmann-2014-a-review-on-continuous-wave]]). 두피 기준과 연질막 기준을 구분해 읽어야 한다(위키 메모).
- **생리 혼입**: DOT도 두피·전신 생리에서 자유롭지 않다. 공개 HD-DOT 데이터에는 심박·호흡 기록이 없다([[sherafati-2025-a-high-density-diffuse-optical]]). 영아 LUMO 연구는 짧은 채널을 갖추고도 SS 회귀를 하지 않았다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]). ninjaNIRS는 19 mm 채널 평균을 SS regressor로 썼다([[obrien-2024-ninjanirs-an-open-hardware]]).
- **통계**: VHD-DOT의 집단 통계는 fixed effects였다. [[yucel-2021-best-practices-for-fnirs]] 기준으로는 약점이다([[fogarty-2025-functional-brain-mapping-using]]).
- **표본**: UHD는 n = 4(전원 여성, 시각피질만)([[markow-2025-ultra-high-density-imaging]]), VHD는 n = 8([[fogarty-2025-functional-brain-mapping-using]]), 13 mm HD-DOT 원 논문은 fMRI 비교 n = 8(모집 18명 중 10명이 한쪽 장비에서 탈락)과 DBS 환자 n = 3([[eggebrecht-2014-mapping-distributed-brain-function-and]]), ninjaNIRS 인간 시연은 n = 3([[obrien-2024-ninjanirs-an-open-hardware]]).
- **이해상충·후원**:
  - Eggebrecht 2014: Culver와 Washington University가 관련 기술을 라이선스받은 Cephalogics LLC에 재정 이해관계([[eggebrecht-2014-mapping-distributed-brain-function-and]]).
  - Markow: Culver·Trobaugh가 EsperImage LLC 지분 보유, Meta Sponsored Academic Research Agreement([[markow-2025-ultra-high-density-imaging]]).
  - Fogarty: 저자 중 Meta Reality Labs 소속이 있다([[fogarty-2025-functional-brain-mapping-using]]).
  - Collins-Jones: 프로토타입이 Gowerlabs 기술이고 일부 저자가 Gowerlabs 소속이다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
  - Vidal-Rosas: Gowerlabs 연구원·자문, NIRx 자문이 저자에 있다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
  - ninjaNIRS: von Lühmann이 NIRx 자문이다([[obrien-2024-ninjanirs-an-open-hardware]]).
  - Sherafati 데이터셋: 이해상충 없음([[sherafati-2025-a-high-density-diffuse-optical]]).
- **페이지 내 수치 불일치**: Fogarty는 고찰에서 광원·검출기 수를 뒤바꿔 적었다(252 sources/255 detectors). ninjaNIRS는 최근접 거리를 18 mm와 19 mm로 섞어 적었다([[fogarty-2025-functional-brain-mapping-using]], [[obrien-2024-ninjanirs-an-open-hardware]]). UHD 해상도를 Fogarty는 "약 9–11 mm"로 소개하지만, Markow 페이지에는 같은 형태의 절대 해상도 값이 없다. Markow 페이지에는 13 → 6.5 mm 개선폭(5–7 mm)과 상대 개선(30–50%)만 있다(위키 메모).

### 섭식 연구에서의 의미 (위키 해석)
- **자연 자극 cue 연구**: 음식 영상·광고 같은 자연 자극에 feature regressor와 template 디코딩을 쓰는 VHD-DOT 설계를 옮겨 볼 수 있다([[fogarty-2025-functional-brain-mapping-using]]). 공개 HD-DOT 영화 데이터로 ISC와 품질 관리 파이프라인을 미리 연습할 수 있다([[sherafati-2025-a-high-density-diffuse-optical]]).
- **범주 디코딩**: 음식 vs 비음식 범주 디코딩에는 밀도가 중요하다. 6.5 mm 아래로는 이득이 작다([[markow-2025-ultra-high-density-imaging]]).
- **실제 식사 장면**: fiber 기반 고해상도 장비는 쓸 수 없다. 착용형(LUMO, ninjaNIRS)이 현실적이지만 무게·유선·설치 시간이 따른다([[obrien-2024-ninjanirs-an-open-hardware]], [[vidal-rosas-2023-wearable-high-density-fnirs-and]]). 씹기 동작과 optode 무게가 상호작용할 가능성도 있다. 이는 위키 해석이며, 고밀도 fiber 배열의 무게가 움직임 오류를 늘린다는 진술만 있다([[pinti-2020-the-present-and-future-use]]).
- **영유아 섭식**: 전전두·측두·두정을 한 번에 보는 영아 머리 전체 HD-DOT가 현실적 상한선이다. 휴식기 움직임이 대조 조건을 오염시킨다는 경고를 함께 고려해야 한다([[collins-jones-2024-whole-head-high-density-diffuse-optical]], [[concept-prefrontal-cortex-feeding]]).
- **resting-state 표현형·MRI 금기 집단**: HD-DOT FC가 DMN·FPC·DAN에서 fMRI와 r = 0.72–0.84로 맞았으므로, 공복 vs 포만이나 약물 전후의 피질 FC 비교, 금속 이식물·DBS 환자 측정에 쓸 수 있다. 장비가 약 10 dB로 조용해 냄새·소리 cue 제시에도 유리하다([[eggebrecht-2014-mapping-distributed-brain-function-and]]).
- **참가자 다양성**: 고밀도 배열일수록 머리카락 결합이 어렵다. 머리색·피부 색소가 신호와 SCI를 낮추고, 검출기 감도(NEP)가 낮으면 머리카락·피부 지표 최상위 집단의 채널 통과율이 50%까지 떨어진다는 sparse 배열 실측이 있다([[yucel-2025-quantifying-the-impact-of-hair]]). DOT 장비 비교 때 NEP를 함께 본다.
- **회로 연구와의 접점**: 시상하부 회로([[concept-lateral-hypothalamus]], [[concept-arcuate-nucleus]])를 직접 볼 수 없다. DOT는 그 회로의 하류 또는 상류인 피질 평가·억제 반응을 보는 도구로 자리매김해야 한다([[concept-orbitofrontal-cortex]]).

### 위키 공백
- 음식 cue나 섭식 과제를 DOT로 잰 연구: 위키 자료 없음.
- 착용형 TD(Kernel Flow) 영상 검증 원 연구: 위키 자료 없음([[vidal-rosas-2023-wearable-high-density-fnirs-and]]에 언급만 있음).
- wearable VHD-DOT의 실제 구현: 위키 자료 없음(Fogarty가 다음 단계로 제시).
- DOT에 SPA-fNIRS 전신 생리 회귀를 결합한 연구: 위키 자료 없음.
- 무선 착용형 장비로 낸 HD-DOT 영상의 fMRI 정량 비교: 위키 자료 없음.

## 관련 페이지
- [[concept-fnirs]] — 상위 개념: fNIRS 신호와 혼입.
- [[overview-fnirs-methodology]] — fNIRS 특집 1편: 방법론 지도.
- [[overview-fnirs-hrf-analysis]] — 특집 2편: HRF·GLM 세부.
- [[overview-fnirs-event-related-analysis]] — 특집 3편: event-related 분석.
- [[eggebrecht-2014-mapping-distributed-brain-function-and]] — WashU HD-DOT(13 mm) 원 논문: 언어 위계·RSN의 fMRI 대응, DBS 환자, XNAT 공개.
- [[scholkmann-2014-a-review-on-continuous-wave]] — CW 장비·probe 배치 발전사(backprojection → 다거리 → tomography), 2013년 재구성 도구.
- [[huppert-2006-a-temporal-comparison-of-bold]] — NIRS HbR–BOLD 시간 대응(R = 0.98). DOT의 HbO·HbR 해석의 기초.
- [[yucel-2025-quantifying-the-impact-of-hair]] — 머리카락·피부와 검출기 감도가 채널 통과율을 바꾼다.
- [[fogarty-2025-functional-brain-mapping-using]] — 전두피 VHD-DOT(9.75 mm), fMRI 비교·디코딩.
- [[markow-2025-ultra-high-density-imaging]] — UHD-DOT(6.5 mm), 밀도–해상도 trade-off.
- [[sherafati-2025-a-high-density-diffuse-optical]] — HD-DOT 공개 영화 데이터셋.
- [[collins-jones-2024-whole-head-high-density-diffuse-optical]] — 영아 머리 전체 LUMO HD-DOT.
- [[obrien-2024-ninjanirs-an-open-hardware]] — 오픈 하드웨어 착용형 HD-fNIRS.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — 착용형·HD fNIRS/DOT 지형도와 HD 정의.
- [[middell-2026-cedalion-tutorial-a-python-based]] — Python DOT 재구성 프레임워크.
- [[santosa-2018-the-nirs-brain-analyzir]] — MATLAB 툴박스의 계층 Bayesian 재구성.
- [[yucel-2021-best-practices-for-fnirs]] — 영상 재구성 보고 항목(§3.6.9).
- [[pinti-2020-the-present-and-future-use]] — DOT vs topography, 깊이 한계.
- [[gervain-2023-using-functional-near-infrared-spectroscopy]] — 영아 wearable 고밀도 DOT 추세.
- [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]] — 비교 대상인 sparse 착용형 장비.
- [[concept-prefrontal-cortex-feeding]], [[concept-orbitofrontal-cortex]], [[concept-lateral-hypothalamus]], [[concept-arcuate-nucleus]] — 섭식 회로와 측정 가능 범위.
