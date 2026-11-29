---
title: "fNIRS 특집 — 방법론 지도"
type: overview
created: 2026-11-29
updated: 2026-11-30
aliases: [fNIRS 특집, fNIRS 방법론 지도, fNIRS methodology map]
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 위키에 쌓인 [[concept-fnirs|fNIRS]]·DOT 논문 약 40편을 "신호 → 장비 → 품질 → 처리 → 통계 → 표준 → 응용" 순서로 엮은 특집 입구 페이지다. 섭식·[[concept-digital-therapeutics|DTx]] 연구자가 가져갈 결론은 세 가지다(위키 종합).
> 1. **음식 cue·식사는 자율신경·두피 혈류를 움직이는 조작이다.** short-separation 채널, 가속도계, 심박·호흡·혈압 기록과 HbO·HbR 동시 보고 없이는 "뇌 반응"을 주장하기 어렵다([[tachtsidis-2016-false-positives-and-false]], [[kirilina-2012-the-physiological-origin-of]], [[scholkmann-2022-systemic-physiology-augmented-functional]]).
> 2. **같은 데이터도 파이프라인에 따라 결과가 갈린다.** 집단 수준 결론은 비교적 견고하지만 개인 수준 판정(반응자·바이오마커)은 팀 간 일치도와 재검사 신뢰도가 낮다. ROI·파이프라인을 사전 등록하고, 개인 판정이 목표라면 여러 세션을 반복 측정해야 한다([[yucel-2025-fnirs-reproducibility-varies-with]], [[kelly-2026-evaluating-the-reliability-of-functional]], [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]).
> 3. **fNIRS는 피질 표면만 본다.** 시상하부·선조체는 원리상 측정할 수 없다. 섭식 연구에서 fNIRS가 잴 수 있는 것은 전전두·측두 같은 피질의 평가·억제 반응이다([[fogarty-2025-functional-brain-mapping-using]], [[pinti-2020-the-present-and-future-use]]).

# fNIRS 특집 — 방법론 지도

## 한 줄 요약
fNIRS 신호에는 뇌 말고도 두피 혈류와 전신 생리가 섞인다. 이 혼입을 줄이려고 장비(short-separation, HD/DOT, 착용형), 품질 관리(bad channel·움직임), 처리(GLM + 생리 회귀), 통계·재현성(FRESH, 신뢰도), 표준(용어집·NIRS-BIDS·phantom)이 발전해 왔다. 이 페이지는 위키에 있는 관련 페이지 전체를 그 흐름에 따라 배치하고, 페이지 사이의 충돌, 섭식·DTx 연구 설계 권고, 위키 공백을 정리한다.

## 핵심 내용

### 0. 특집 읽는 순서
1. **이 페이지** — 방법론 전체 지도와 페이지 간 충돌.
2. [[overview-fnirs-hrf-analysis]] — HRF 추정, GLM, 생리 잡음 회귀의 세부.
3. [[overview-fnirs-event-related-analysis]] — event-related 설계와 분석의 세부.
4. [[concept-diffuse-optical-tomography]] — HD/VHD/UHD-DOT 개념 허브(forward model, 해상도, 장비, 공개 데이터).
- 기초 개념은 [[concept-fnirs]] 허브에 있다. 다만 이 허브의 "위키 공백" 항목은 [[tachtsidis-2016-false-positives-and-false]]와 [[brigadoi-2014-motion-artifacts-in-functional]]를 아직 미수록으로 적고 있다. 두 페이지는 이제 위키에 있다(아래 §8).

### 1. 신호와 혼입 — 위양성·위음성
- **정의**: 측정한 혈역학 반응이 신경혈관 결합이 아니라 과제에 따른 전신 생리 변화나 뇌 밖 조직 혈류에서 왔는데 이를 뇌 활성으로 읽으면 **위양성**이다. 실제 뇌 활성을 가리면 **위음성**이다. 신호는 출처(뇌/뇌외), 자극 관련성(유발/비유발), 원인(신경/전신)으로 나뉘는 6성분의 합이다. 원하는 성분은 neuronal·task-evoked·cerebral 하나뿐이고 나머지 5개는 모두 잠재적 혼입이다([[tachtsidis-2016-false-positives-and-false]]).
- **과제가 일으키는 전신 변화의 크기**: 말하기는 PaCO₂를 최대 약 −9 mmHg 바꾸고, 팔 들기는 평균 동맥압을 약 6 mmHg 바꾼다. 두피 혈류는 혈압·자율신경과 강하게 결합한다([[tachtsidis-2016-false-positives-and-false]]).
- **간단한 판정 규칙**: O₂Hb와 HHb가 함께 오르거나 함께 내리면 전신 혼입을 의심한다. 다만 전형적 패턴(O₂Hb↑·HHb↓)이 보여도 혼입이 없다는 근거는 되지 않는다([[tachtsidis-2016-false-positives-and-false]]).
- **6성분의 확장과 비선형성**: 혈관운동(vasomotion)과 측두근 활동도 성분에 들어간다. PaCO₂ 상승은 정상 혈역학 반응을 흉내 낸다. O₂Hb와 평균 동맥압의 관계는 강하게 비선형이다. 현대적 이해에서 cerebral autoregulation의 plateau는 좁고 개인차가 크다. 그래서 fNIRS와 함께 심박, 호흡수, 연속 혈압, PETCO₂, SpO₂, 피부전도를 재는 **SPA-fNIRS**를 권한다([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- **해부학적 출처**: 이마 fNIRS의 과제 유발 아티팩트는 두피 피하 정맥에서 왔고 **HbO에만** 나타났다. 원인은 교감신경성 혈관 수축으로 해석됐다. 표층 민감도는 피질의 10–20배로 추정되고, 이마 혈류에 영향을 주는 요인으로 **미각 자극**이 인용된다(Drummond 1997). 두피 아티팩트는 정맥 위치에 몰려 있어 "두피 신호는 머리 전체에 균질하다"는 가정이 깨질 수 있다([[kirilina-2012-the-physiological-origin-of]]).
- **깊이와 해상도의 한계**: 침투 깊이 1.5–2 cm, 공간해상도 2–3 cm. HbO는 진폭·SNR이 높지만 생리 간섭에 더 오염되고, HbR은 검정력이 낮지만 전신 변화에 강하다([[pinti-2020-the-present-and-future-use]]).
- **주파수 영역에서도 생리가 섞인다**: hyperscanning 뇌간 동기화 연구에서 찾은 주파수 대역 대부분이 심박(1–2 Hz), 호흡성 동성부정맥(0.12–0.45 Hz), Mayer wave(약 0.1 Hz) 대역과 겹쳤다([[zhou-2026-addressing-arbitrary-choices-of-frequency]]). 다른 리뷰는 기준값을 과제 유발 성분 약 0.025 Hz, Mayer wave 약 0.09 Hz, 호흡 약 0.25 Hz, 심박 약 1.3 Hz로 들고, 블록 반복 빈도가 이 성분과 겹치지 않게 설계하라고 권한다([[hakim-2023-quantification-of-inter-brain-coupling]]).
- **fMRI 대비 개인 수준 위양성**: 머리 전체 102채널 fNIRS를 같은 날 fMRI와 개인 단위로 겹쳐 보자, fNIRS 활성 voxel 중 fMRI와 겹친 비율(PPV)은 운동 과제 평균 41.5%였다. 저자들은 나머지를 과제 연동 두피 혈류·움직임 같은 비피질 신호로 해석하고 short-separation 채널을 권한다(이 연구에는 없음)([[zinos-2024-spatial-correspondence-of-cortical-activity]]).

### 2. 장비와 밀도
- **측정 방식(CW·FD·TD)**: 용어집은 CW·FD·TD-NIRS를 모두 포괄한다([[stute-2025-the-fnirs-glossary-project-a]]). 국제표준 IEC 80601-2-71은 CW 장비 성능 시험을 다룬다([[kawaguchi-2025-phantom-for-standardization-in-functional]]). 위키의 실제 사례는 다음과 같다.
  - **TD**: [[kirilina-2012-the-physiological-origin-of]]는 PTB time-domain 장비로 광자 비행시간 분포를 기록했다. 분산 기반 moment는 표층 흡수에 덜 민감해 깊이 선택성을 준다.
  - **FD**: [[brigadoi-2014-motion-artifacts-in-functional]]는 frequency-domain ISS Imagent를 썼다.
  - **착용형 TD**: Kernel Flow(2021)는 최초 상용 착용형 TD 장비다. TD는 흡수·산란 계수의 절대값을 구할 수 있어 gold standard로 여겨진다. 다만 2023년 시점에는 영상 검증이 제한적이었다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
- **"고밀도(HD)"의 기준**: short(<15 mm)부터 long(30 mm)까지 최소 3개 거리의 채널이 있고 민감도가 공간적으로 겹쳐야 한다. optode 밀도는 0.5–2 cm⁻² 이상이다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
- **밀도 단계**: HD-DOT 13 mm(해상도 약 13–16 mm) → VHD-DOT 9.75 mm(FWHM 10–13 mm) → UHD-DOT 6.5 mm(같은 장비의 14.5 mm 부분집합 대비 FWHM 30–50% 개선). 자세한 내용은 [[concept-diffuse-optical-tomography]]에 있다([[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]]).
- **착용형과 무선의 trade-off**: 2023년 시점 HD·전두피 장비는 유선이고, 완전 무선 장비(Brite, NIRSport)는 채널·시야가 좁다. 원인은 광원 약 200개·검출기 약 200개에 드는 전력과 데이터 대역폭이다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
  - **ninjaNIRS**(오픈 하드웨어, 전두피 HD): 광원 56, 검출기 최대 192. 머리 캡 910 g에 본체 3.8 kg·배터리 0.9 kg을 몸에 단다. 데이터 전송은 USB 유선이고 설치에 5–20분이 든다([[obrien-2024-ninjanirs-an-open-hardware]]).
  - **LUMO**: 영아 머리 전체를 덮는 33 tile 구성(광원 99·검출기 132, 약 480 g)([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
  - **가정용 자가 착용 헤드밴드**: 광원 5·검출기 12, 28 mm 채널 17개와 9 mm short channel 8개, 전전두만 덮는다. HD는 아니다([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]).
- **phantom 표준화**: IEC 표준 phantom의 첫 공개 구현은 총 광손실 약 40 dB, 조리개 전환 시 변화 3.54–3.58 dB였다. 장비 6대가 모두 신호 크기 시험(차이 <5%)을 통과했다. 그런데 같은 감쇠 변화에서도 파장 조합과 흡수 스펙트럼 선택에 따라 결과가 크게 달랐고, 한 장비는 ΔHHb와 ΔO₂Hb의 크기 순서가 뒤집혔다. 그래서 장비 간 HbO/HbR 절대값은 직접 비교하지 않는다([[kawaguchi-2025-phantom-for-standardization-in-functional]]). 같은 연구실 안에서도 레이저 출력 변경(0.30–0.35 → 0.75 mW) 하나로 두 실험을 비교할 수 없게 된 사례가 있다([[gervain-2008-the-neonate-brain-detects]]).
- **머리카락·피부**:
  - 115명 체계 검증: 머리색·형태·굵기와 피부 색소가 신호·SCI를 낮췄고(p < 0.001), 짙은 피부에서는 850 nm 쪽이 유리했다. 꼼꼼히 착용하면 SCI가 6–21% 올랐다([[yucel-2025-quantifying-the-impact-of-hair]], 2026-11-30 추가).
  - 어두운 피부색·머리색이 불량 채널 증가와 연관됐다. 다만 사후 비교는 p = .082·.084로 경계 수준이었다([[kelly-2026-evaluating-the-reliability-of-functional]]).
  - 머리숱이 많아 모든 채널 SNR이 나쁜 참가자 3명을 제외했다([[brigadoi-2014-motion-artifacts-in-functional]]).
  - 머리카락 상태에 따라 모든 채널을 좋게 만들 수는 없었다([[obrien-2024-ninjanirs-an-open-hardware]]).
  - optode 간격이 좁을수록 머리카락 결합이 나빠질 수 있지만, 정량 평가는 하지 않았다([[markow-2025-ultra-high-density-imaging]]).
  - 어둡고 촘촘한 머리카락은 채널 배제율을 높일 수 있다([[zhou-2026-addressing-arbitrary-choices-of-frequency]]).
  - 고정 압력을 세게 하면 두피 혈액이 빠지지만, 통증이 자율신경을 자극해 오히려 혼입을 키울 수 있다([[tachtsidis-2016-false-positives-and-false]]).

### 3. 데이터 품질과 움직임
- **bad channel 보고 공백**: 2022년 최다 인용 fNIRS 논문 100편 중 68%가 bad channel 처리를 보고하지 않았다. 시뮬레이션에서 bad channel을 거르지 않으면 집단 GLM에서 장거리 16채널 중 4채널의 유의성이 사라졌다. 반지도 NiReject가 precision에서 가장 좋았고, hybrid 방식은 신호의 14.8–21.3%만 전문가가 평가했다. 저자들은 bad channel reporting card를 제안하고, short-separation 채널도 따로 품질을 점검하라고 권한다([[gerloff-2024-nireject-toward-automated-bad]]).
- **딥러닝 QC**: 품질 기준을 "심박 맥동이 신호에 꾸준히 보이는가"로 정의한 CNN 도구는 hold-out 정확도 91.89%, 저품질 F1 87.84%였다. 고정 임계값인 CV > 15%(재현율 16.84%)와 SCI < 0.75(특이도 77.37%)보다 균형이 좋았다. 다만 성인 resting-state 자료로만 학습했고, 과제 유발 반응을 아티팩트로 오인할 수 있다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]).
- **품질이 결과를 바꾼다**: HD-DOT 영화 데이터에서는 pulse SNR 상위 집단에서만 intersubject correlation이 감각 영역 밖으로 넓어졌다([[sherafati-2025-a-high-density-diffuse-optical]]). FRESH는 SNR이 낮을수록 개인 수준 팀 간 일치도가 떨어졌다고 보고했고, pruning에 SNR 하나가 아니라 여러 품질 지표를 쓰라고 권한다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- **움직임 보정**:
  - **시뮬레이션**: 실제 resting 아티팩트에 합성 HRF를 더한 비교에서 spline이 MSE를 가장 많이 줄였고(중앙값 −55%), wavelet이 CNR을 가장 많이 높였다(중앙값 +39%). 시행 배제는 62%의 경우 오히려 MSE를 늘렸다([[cooper-2012-a-systematic-comparison-of]]).
  - **실제 과제 자료**: 소리 내어 말할 때의 턱 움직임은 HRF와 닮은 과제 연동 아티팩트를 만든다. 여기서는 wavelet이 가장 좋았다(AUC0–2를 93%에서 감소, 시행 100% 회수). 시행 배제는 평균 약 40%의 시행을 버렸다([[brigadoi-2014-motion-artifacts-in-functional]]).
  - **반대 입장**: AnalyzIR는 움직임 보정이나 사전 필터 없이 AR-IRLS(사전백색화 + robust 회귀)로 위양성을 통제하라고 권한다. 예시 시뮬레이션에서 OLS는 명목 p = 0.05에서 실제 위양성률이 30%에 가까웠다([[santosa-2018-the-nirs-brain-analyzir]]).
  - **가속도계**: 앉아서 하는 실험에서도 머리 가속도계 regressor가 성능을 유의하게 높였다([[von-luehmann-2020-improved-physiological-noise-regression]]).

### 4. 처리 파이프라인과 생리 회귀 (요약 — 세부는 [[overview-fnirs-hrf-analysis]], [[overview-fnirs-event-related-analysis]])
- **표준적인 처리 순서의 예**: FRESH 운동 데이터에서 최적화 알고리즘이 찾아낸 순서는 OD → motion correction → highpass 0.001 Hz → MBLL → lowpass 0.27 Hz → short-channel regression이었다([[ward-2026-full-model-optimisation-of-the]]).
- **생리 회귀의 발전 순서**([[concept-fnirs]] 허브 요약):
  1. **short-separation 채널** 측정.
  2. **GLM with SS**: SS 신호를 nuisance regressor로 넣는다. HRF 복원 상관이 0.73에서 0.90으로, 분류 정확도가 +7.4%p 올랐다. 단일시행 분석에서는 GLM을 교차검증 fold 안에서 학습해야 정보가 새지 않는다([[von-luehmann-2020-using-the-general-linear]]).
  3. **GLM with tCCA**: SS·혈압·PPG·호흡·가속도계를 시간 임베딩해 regressor로 쓴다. 단일시행 F-Score가 HbO에서 최대 3.25배 좋아졌다. SS와 가속도계 두 가지만 있어도 최적치의 4% 이내에 들었다. 대신 위양성률이 SS 단독의 4%에서 14%로 올랐다([[von-luehmann-2020-improved-physiological-noise-regression]]).
  4. **SPA-fNIRS**: 전신 신호를 함께 재서 혼입을 빼고, 뇌–몸 상호작용 자체도 연구한다([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- **SS 회귀의 한계**: 두피 predictor와 뇌 predictor가 r = 0.39로 상관해, SS 회귀가 뇌 신호 일부까지 지울 수 있다([[kirilina-2012-the-physiological-origin-of]]).
- **DOT의 표층 회귀**: HD/VHD-DOT에서는 최근접 거리 측정의 평균을 회귀로 빼는 superficial signal regression을 쓴다([[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]]).
- **도구 구현**: Cedalion은 short-channel·tCCA regressor를 GLM에 넣는 기능과, 심박·호흡·EDA를 함께 다루는 구조를 제공한다([[middell-2026-cedalion-tutorial-a-python-based]]).

### 5. 분석·통계·재현성
- **FRESH (many-analyst)**: 102명이 참여해 38개 고유 분석을 제출했다(데이터셋별로는 35개). 어떤 두 팀도 같은 파이프라인을 쓰지 않았다. 집단 수준 가설은 7개 중 5개에서 팀 80% 이상이 일치했지만, 개인 수준은 일치도가 낮았다. 변동의 주원인은 저품질 데이터 처리, HRF 모델링(GLM vs block averaging), 통계 공간(채널 vs ROI)과 다중비교 보정이었고, 참여 팀의 52%는 다중비교 보정을 하지 않았다. 저자들은 일치가 곧 정확도는 아니라고 경고한다([[yucel-2025-fnirs-reproducibility-varies-with]]). 결과가 잘 맞은 팀일수록 GLM(92.3% vs 78.3%)과 SS 회귀(77.0% vs 69.5%)를 더 많이 썼다([[von-luehmann-2020-using-the-general-linear]]).
- **파이프라인 최적화 (Ward)**: 파이프라인 설계를 혼합 이산–연속 공간의 full model selection으로 정식화했다. gradient를 섞은 PSO가 합성 데이터에서 20회 중 19회 수렴했고, 그래프 가지치기로 탐색 공간을 1957 노드에서 686 노드로 줄였다. 비용 함수는 "가설과 추론된 활성의 불일치"이고, 활성은 block 평균 HbO만으로 판정한다(임계 t = 50). 위키 해석으로는 가설을 확인하도록 파이프라인을 고르는 순환 구조다. 독립 localizer나 별도 데이터로 파이프라인을 정해 고정한 뒤에만 써야 한다([[ward-2026-full-model-optimisation-of-the]]).
- **재검사 신뢰도 (Kelly)**: 젊은 성인 73명 중 26명을 2–4주 간격으로 재검사했다. 조건 간 대비의 재검사 ICC는 0.13, 과제 vs 기저선은 0.18이었다. 반면 집단 ROI 공간 패턴은 r = .87, 기능 연결성은 개인 r ≈ .70–.74, 집단 r = .97로 안정적이었다. 다만 저자들이 인용한 경고처럼 안정적인 전신·두피 생리가 연결성 신뢰도를 부풀릴 수 있다. 블록 9개(약 7–8분) 이후 이득이 줄었다([[kelly-2026-evaluating-the-reliability-of-functional]]).
- **fMRI 대비 공간 타당도 (Zinos)**: 성인 18명(시각 과제 9명), 머리 전체 102채널 + 개인 MRI Monte Carlo forward model + LORETA로 재구성해 같은 날 3T fMRI와 voxel 단위로 비교했다. 집단 수준 TPR 평균 53%(29–68%)·PPV 51%·DSC 0.37–0.60, 개인 수준 TPR 운동 47.25%·시각 51%, PPV 운동 41.5%, DSC 0.03–0.66이었다. HbO와 HbR 간 fMRI 대응 우열은 없었다. 다만 fNIRS 반응이 강한 사람만 사전 선별했고, 진폭 임계값을 fMRI와의 DSC가 최대가 되도록 골라 수치는 낙관적 상한에 가깝다(위키 해석)([[zinos-2024-spatial-correspondence-of-cortical-activity]]).
- **dense sampling**: 가정 자가 측정을 10세션 반복하자 개인 연결성 신뢰도가 0.25에서 최대 0.92로 올랐다. 첫 세션 집단 평균에서는 유의 채널이 없었다([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]).
- **영아 메타분석 (Gemignani)**: 영아 fNIRS 23개 연구(487명, 4개 lab)에서 연구·lab은 효과크기를 조절하지 않았다. 효과크기는 조건 vs 기저선 0.271(95% CI 0.144–0.398), 조건 간 차이(R vs N) 0.08(비유의)이었다. 원시 농도 대신 개인별 효과크기를 종속변수로 쓰는 방식이다. 다만 분석 대상이 사실상 한 연구 계보와 한 패러다임이다([[gemignani-2023-reproducibility-of-infant-fnirs]]).
- **보고 지침 (Yücel 2021)**: Society for fNIRS의 best practice 지침이다. 성인에서 long-separation만 쓰고 생리 처리를 하지 않은 결과는 권하지 않는다. HbO·HbR을 모두 보고하고, 다중비교를 보정하고, 효과크기와 신뢰구간을 쓰고, 분류기를 쓸 때는 GLM과 채널 선택까지 교차검증 안에 넣으라고 권한다. 조건 순서와 ISI는 pseudo-randomize한다([[yucel-2021-best-practices-for-fnirs]]).
- **기타 통계 도구**: AnalyzIR는 시행별 변수를 parametric regressor로, 인구통계를 mixed-effects 공식으로 넣을 수 있다. 채널별 검정력(MDC)과 ROC 기반 파이프라인 비교도 제공한다([[santosa-2018-the-nirs-brain-analyzir]]). hyperscanning에서는 long 채널 IBC에서 short 채널 IBC를 빼 주파수 대역을 정하자는 제안이 있다. 쌍 32개 이상, 채널 배제율 5–7%에서 결과가 안정적이었다([[zhou-2026-addressing-arbitrary-choices-of-frequency]]). hyperscanning 215편 리뷰는 IBC 계산법 27종을 정리하고, fNIRS 119편 중 89편(본문 표기 91편)이 WTC를 썼으며 107편의 분석 대역이 평균 0.067–0.381 Hz로 제각각이었다고 보고했다. 육안이나 과제 vs 휴식 검정으로 대역을 고르는 것은 double-dipping이라며 독립 출처·사전 등록을 권하고, 행동(시선·동작)·생리 자료를 cross-brain GLM 같은 다변량 모형에 넣으라고 권한다([[hakim-2023-quantification-of-inter-brain-coupling]]).
- **BCI 정확도의 해석**: 2004–2014년 fNIRS-BCI의 분류 정확도(약 62–97%)는 대부분 SS·전신 생리 회귀 없이 얻은 값이다([[naseer-2015-fnirs-based-brain-computer-interfaces]]). 높은 분류 정확도가 전신 생리에서 왔을 수 있다([[von-luehmann-2020-using-the-general-linear]], [[concept-joint-brain-behaviour-modelling]]).

### 6. 표준과 공유
- **용어집**: 76명이 5단계 합의로 322개 용어를 6개 범주로 정의했다. 실무에 바로 쓸 정의는 short-separation channel(성인 보통 1 cm 이하, long channel 3 cm), HRF 정점 약 6 s(4–8 s), motion artifact(spike vs baseline shift)다([[stute-2025-the-fnirs-glossary-project-a]]).
- **NIRS-BIDS·SNIRF**: SNIRF 파일 포맷은 2022년에 승인됐고, NIRS-BIDS는 BIDS v1.8.0에 병합됐다. 장비에 내장된 가속도계·심박·호흡 센서 자료는 SNIRF `aux` 필드에 넣고, 별도 장비로 잰 생리 신호는 BIDS physiological recordings로 따로 저장한다. `participants.tsv`에 나이를 넣는 이유는 연령별 DPF 선택이다. 공개 예제 데이터셋 4개가 있다([[luke-2025-nirs-bids-brain-imaging-data]]).
- **장비 표준**: IEC 80601-2-71과 표준 phantom([[kawaguchi-2025-phantom-for-standardization-in-functional]]).
- **분석 도구**:
  - **Cedalion**(Python, MIT, v26.5): Xarray 데이터 구조 위에서 SNIRF·BIDS 입력, head model, GLM, DOT 재구성, ML, 합성 데이터 증강을 notebook 7개로 시연한다([[middell-2026-cedalion-tutorial-a-python-based]]).
  - **Brain AnalyzIR**(MATLAB): AR-IRLS, mixed-effects, 영상 재구성, 연결성, hyperscanning을 지원하고 HOMER-2·NIRS-SPM과 연동된다([[santosa-2018-the-nirs-brain-analyzir]]).
  - **그 밖의 도구**: Homer2/3, AtlasViewer, NeuroDOT, NIRStorm, MNE-NIRS 등([[middell-2026-cedalion-tutorial-a-python-based]], [[vidal-rosas-2023-wearable-high-density-fnirs-and]]).
- **공개 데이터**:
  - FRESH 데이터는 OSF, 분석 코드는 GitHub에 있다([[yucel-2025-fnirs-reproducibility-varies-with]]).
  - HD-DOT 영화 시청 데이터: 58명, 106 세션, OpenNeuro ds004569([[sherafati-2025-a-high-density-diffuse-optical]]).
  - NiReject 자료(R22·N21·합성): GIN·OSF([[gerloff-2024-nireject-toward-automated-bad]]).
  - DL-QC 코드·모형·자료: GitHub([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]).
  - VHD-DOT 데이터: OXI([[fogarty-2025-functional-brain-mapping-using]]).
  - 영아 HD-DOT 데이터는 윤리 승인상 공개할 수 없고 코드만 공개됐다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).

### 7. 대상 집단과 응용
- **영아·발달**
  - 신생아 언어 optical topography의 출발점: 생후 2–5일 수면 신생아 12명 × 24채널(ETG-100)에서 정방향 말이 역방향 말·무음보다 좌반구 측두 totalHb를 더 올렸다(FW > BW F(1,11) = 8.73, P = 0.013). totalHb만, 채널별 비보정 검정이다([[pena-2003-sounds-and-silence-an-optical]]).
  - 생후 1–6일 신생아 22명이 반복 구조(ABB)에 더 큰 oxyHb 반응을 보였다. 고전적인 설계다([[gervain-2008-the-neonate-brain-detects]]).
  - 출생 후 몇 시간 안의 모음 학습: peak latency가 먼저 변하고 진폭은 수면 후에 변했다([[wu-2022-rapid-learning-of-a]]).
  - 태내 외국어 노출이 출생 시 좌측 측두 반응을 바꿨다. 다만 비유의 결과를 유사성으로 해석했다는 문제가 있다([[rene-2025-prenatal-linguistic-exposure-shapes]]).
  - 영유아 fNIRS 25년 전망 리뷰. 영아의 신경혈관 결합은 발달 중이라 성인형 반응이 아닐 수 있다. ManyBabies 3 NIRS(35개 lab, 11개국) 다기관 복제와 Gambia 영양 코호트 내장 사례를 소개한다([[gervain-2023-using-functional-near-infrared-spectroscopy]]).
  - Gambia 영아 181명과 영국 영아 58명을 생후 1개월에 18채널로 측정했다. 식량 불안정 환경에서의 측정 배터리 사례다([[greenhalgh-2026-cross-paradigm-fnirs-brain-activity]], [[concept-food-insecurity]]).
  - 5–7개월 영아에게 머리 전체 HD-DOT를 썼다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
  - 아동 51명이 이야기를 듣는 동안 단어 단위 regressor로 자연주의 GLM을 돌렸다([[yu-2025-neural-processing-of-childrens-theory]]).
  - 영아 재현성 근거는 [[gemignani-2023-reproducibility-of-infant-fnirs]]에 있다.
- **BCI·디코딩**
  - 전전두 신호로 두 음료 중 선호를 맞힌 연구가 있다(n = 9, LDA 약 80%). LDA가 연구의 약 45%를 차지했다([[naseer-2015-fnirs-based-brain-computer-interfaces]]).
  - GLM + SS를 교차검증 안에 넣는 단일시행 디코딩([[von-luehmann-2020-using-the-general-linear]]).
  - VHD-DOT 자연 자극 디코딩([[fogarty-2025-functional-brain-mapping-using]]).
- **인공와우**: 인공와우 1개월 뒤의 network switching rate가 낮을수록 12개월 뒤 말소리 이해가 좋았다(CI 29명). 상관의 크기는 보고되지 않았다([[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]).
- **rTMS 표적화**: 개인 fNIRS 활성 정점에 neuronavigated rTMS를 준 이중맹검 RCT(완료 27명)에서 BNT가 활성군 +4.64점, sham군 +0.69점이었다. 대조군이 같은 표적의 sham이라, "fNIRS 유도 표적이 표준 표적보다 낫다"는 검증하지 않았다([[li-2026-fnirs-guided-neuronavigated-rtms-augments]], [[concept-transcranial-electrical-stimulation]]).
- **hyperscanning**: 대면 대화 고전 — 10쌍, 좌반구 23채널, HbO만, WTC 0.01–0.1 Hz에서 마주 보고 대화할 때만 좌측 IFC 동기화가 휴식보다 증가했다. 단 대화 vs 독백 직접 대비는 유의하지 않았다(p = 0.156)([[jiang-2012-neural-synchronization-during-face-to-face]]). IBC 계산법 27종 리뷰([[hakim-2023-quantification-of-inter-brain-coupling]]), 주파수 대역 선택이 임의적이었다는 리뷰와 그 대안([[zhou-2026-addressing-arbitrary-choices-of-frequency]]), 사회신경과학 응용 전망([[pinti-2020-the-present-and-future-use]]), AnalyzIR의 hyperscanning 지원([[santosa-2018-the-nirs-brain-analyzir]]).
- **자연 상황·가정·dense sampling**
  - 자연 상황에서 사건 시점을 모를 때 fNIRS 데이터로 onset을 찾는 AIDE 방법이 있다([[pinti-2020-the-present-and-future-use]]).
  - 가정 자가 착용과 클라우드 업로드로 3주에 10세션을 측정했다. 개발자 2명은 Walnot, Inc.에 이해관계가 있다([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]).
  - 실험실 밖("in the wild") 측정 추세([[gervain-2023-using-functional-near-infrared-spectroscopy]]).
- **DTx·신경조절**: 휴대형 측정이 필요한 분야로서의 DTx([[concept-digital-therapeutics]]), SPA-fNIRS로 자율신경을 함께 읽어야 하는 VNS([[concept-vagus-nerve-stimulation]]), 인간 비침습 시간간섭 자극의 효과 평가 수단 후보([[jo-2026-non-invasive-high-precision-and]]), 뇌–몸 결합의 측정치로서의 [[concept-interoception]].

### 8. 위키 페이지 사이의 충돌
| 쟁점 | 한쪽 | 다른 쪽 | 위키 메모 |
|---|---|---|---|
| short-separation 거리(성인) | <15 mm, 최적 8 mm([[yucel-2021-best-practices-for-fnirs]]); 8.4 mm([[tachtsidis-2016-false-positives-and-false]]) | <10 mm([[cooper-2012-a-systematic-comparison-of]]); 보통 1 cm 이하([[stute-2025-the-fnirs-glossary-project-a]]) | 실제 장비는 8 mm([[zhou-2026-addressing-arbitrary-choices-of-frequency]], [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]), 9 mm([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]), 10 mm([[collins-jones-2024-whole-head-high-density-diffuse-optical]])를 썼다. ninjaNIRS는 19 mm 채널 평균을 SS regressor로 써서 어느 기준에도 맞지 않는다([[obrien-2024-ninjanirs-an-open-hardware]]). |
| short-separation 거리(영아) | 만삭 영아 2.15 mm([[tachtsidis-2016-false-positives-and-false]], Brigadoi & Cooper 2015 인용) | 영아 4–5 mm([[yucel-2021-best-practices-for-fnirs]]) | 출처와 연령 정의가 다를 수 있다. 원 연구는 위키 자료 없음. |
| "채널"의 정의 | 파장 하나의 광 신호([[luke-2025-nirs-bids-brain-imaging-data]], NIRS-BIDS) | source–detector 사이 영역([[stute-2025-the-fnirs-glossary-project-a]]); 같은 optode 쌍의 여러 파장은 한 채널([[yucel-2021-best-practices-for-fnirs]]) | 채널 수를 보고할 때 어느 정의인지 밝혀야 한다. |
| FRESH 팀 수 | 38개 팀(102명)([[yucel-2025-fnirs-reproducibility-varies-with]]) | 35개 국제 팀([[middell-2026-cedalion-tutorial-a-python-based]]) | FRESH 페이지는 "38개 고유 분석 제출, 데이터셋별 35개"로 적는다. Cedalion의 35는 데이터셋별 수로 보인다(위키 해석). |
| 움직임 보정 | 보정을 일상적으로 적용하라: spline·wavelet([[cooper-2012-a-systematic-comparison-of]], [[brigadoi-2014-motion-artifacts-in-functional]]) | 보정·필터 없이 robust 통계로 분석하라([[santosa-2018-the-nirs-brain-analyzir]]); WTC는 필터 없이 분석([[zhou-2026-addressing-arbitrary-choices-of-frequency]]) | 앞쪽은 HRF 복원 정확도를, 뒤쪽은 위양성 통제를 목표로 한 결론이다. Brigadoi의 "항상 보정이 낫다"는 본문 결과에 비해 과장에 가깝다(위키 해석). |
| HbO만 vs 둘 다 | HbO·HbR 둘 다 보고([[yucel-2021-best-practices-for-fnirs]], [[tachtsidis-2016-false-positives-and-false]]) | HbO만 분석: [[ward-2026-full-model-optimisation-of-the]], [[cooper-2012-a-systematic-comparison-of]], [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]], [[zhou-2026-addressing-arbitrary-choices-of-frequency]], [[yu-2025-neural-processing-of-childrens-theory]] | 과제 유발 두피 아티팩트는 HbO에 몰린다([[kirilina-2012-the-physiological-origin-of]]). 그래서 HbO만 쓴 결과일수록 혼입 위험이 크다(위키 해석). |
| 침투 깊이 | 1.5–2 cm([[pinti-2020-the-present-and-future-use]]); 두피에서 약 1.5 cm([[hakim-2023-quantification-of-inter-brain-coupling]]) | "약 3–4 cm"(Kelly 2026 서론, [[kelly-2026-evaluating-the-reliability-of-functional]] 페이지 메모); 두피 아래 2–3 cm, 3 cm보다 깊은 곳은 못 잰다([[pena-2003-sounds-and-silence-an-optical]], 신생아) | 용어집의 "깊이 ≈ SD 거리의 절반"은 시각화 관례다. 확산 근사상 실제 깊이는 그보다 상당히 작다([[stute-2025-the-fnirs-glossary-project-a]], [[tachtsidis-2016-false-positives-and-false]]). |
| tCCA의 이득과 대가 | 단일시행 HRF 복원 크게 개선 | 위양성률 14% vs SS 단독 4%([[von-luehmann-2020-improved-physiological-noise-regression]]) | 같은 논문 안의 trade-off다. |
| hyperscanning 대역의 해석 | long > short이면 뇌 기원이라는 방법 전제 | 찾은 대역을 저자들이 심박·호흡·Mayer wave로 설명([[zhou-2026-addressing-arbitrary-choices-of-frequency]]) | 논문 내부 모순이다. |
| hyperscanning 대역 선택의 처방 | 독립 출처·사전 등록으로 정하라; 데이터로 고르면 double-dipping([[hakim-2023-quantification-of-inter-brain-coupling]]) | 같은 데이터의 long − short IBC 차이로 FOI를 정하라([[zhou-2026-addressing-arbitrary-choices-of-frequency]]); 0.01–0.1 Hz 고정([[jiang-2012-neural-synchronization-during-face-to-face]]) | Zhou 방법도 데이터 기반 선택이라 Hakim 기준으로는 순환 위험이 남는다. Jiang의 고정 대역은 순환은 아니지만 상한이 Mayer wave 경계에 걸친다(위키 해석). |
| HbO vs HbR의 fMRI 대응 | 과제 유발 두피 아티팩트는 HbO에 몰린다([[kirilina-2012-the-physiological-origin-of]]) | fMRI 대응에서 HbO·HbR 우열 없음, 집단 왼손 과제는 HbR TPR 0.29로 최저([[zinos-2024-spatial-correspondence-of-cortical-activity]]) | Zinos는 PCA로 두피 성분을 먼저 뺐다. 혼입 위험과 fMRI 대응은 다른 질문이다(위키 해석). |
| 개인 수준 신뢰성 | 재검사 ICC 0.13, 집단 ROI 공간 패턴 r = .87([[kelly-2026-evaluating-the-reliability-of-functional]]) | fMRI 대비 개인 DSC 0.03–0.66([[zinos-2024-spatial-correspondence-of-cortical-activity]]) | 시간 안정성과 공간 타당도라는 다른 축이다. 결론 방향(개인은 불안정)은 같다. |
| 신생아 좌반구 우세의 기원 | 출생 시 갖춰진 좌반구 말소리 우세([[pena-2003-sounds-and-silence-an-optical]]) | 태내 언어 노출이 출생 시 좌측 측두 반응을 바꾼다([[rene-2025-prenatal-linguistic-exposure-shapes]]) | Peña의 모국어 FW > BW는 생득 구조와 태내 학습을 구분하지 못한다. |
| 허브 페이지의 신선도 | [[concept-fnirs]]는 Tachtsidis 2016·Brigadoi 2014를 "미수록"으로 적음 | 두 페이지는 현재 위키에 있다 | 허브 갱신이 필요하다. |

### 9. 섭식·DTx fNIRS 연구 설계 권고 (위키 종합 — 위키의 해석)
위키 논문 중 섭식을 직접 다룬 fNIRS 연구는 없다(§10). 아래는 방법론 논문들의 결론을 섭식 맥락에 옮긴 **위키의 해석**이다.
1. **장비 기본 구성**: 관심 ROI마다 short-separation 채널(성인 약 8 mm)을 두고 머리 가속도계를 단다. 이 두 가지만으로 tCCA 최적치의 4% 이내에 들었다([[von-luehmann-2020-improved-physiological-noise-regression]], [[yucel-2021-best-practices-for-fnirs]]). 가능하면 심박·호흡·연속 혈압·PETCO₂·피부전도도 기록한다(SPA-fNIRS — [[scholkmann-2022-systemic-physiology-augmented-functional]]).
2. **음식 cue·시식은 자율신경 조작이다**: 이마 혈류는 미각 자극에 반응한다고 인용되고, 과제 유발 두피 아티팩트는 HbO에만 나타났다. 그러니 HbR도 함께 보고하고, "O₂Hb·HHb가 같은 방향으로 움직이면 혼입 의심" 규칙을 점검한다([[kirilina-2012-the-physiological-origin-of]], [[tachtsidis-2016-false-positives-and-false]]).
3. **대조 조건과 설계**: 대조 조건의 자율신경 각성 수준을 맞추고, 조건 순서와 ISI를 pseudo-randomize한다. 공복 시간·지시문("평가하라 vs 그냥 보라")처럼 동기를 바꾸는 조건은 모두 기록한다([[yucel-2021-best-practices-for-fnirs]], [[concept-cue-reactivity]]). 블록 사이 휴식기의 움직임이나 보챔이 대조 조건 자체를 오염시킬 수 있다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
4. **씹기·삼키기·말하기 아티팩트**: 턱 움직임은 HRF와 닮은 과제 연동 아티팩트를 만든다. 시행 배제보다 wavelet 계열 보정을 쓰거나, robust 통계 노선(AR-IRLS)을 택한다. 어느 쪽이든 사전 등록하고, 자기 자료에 합성 HRF를 넣어 미리 비교한다([[brigadoi-2014-motion-artifacts-in-functional]], [[santosa-2018-the-nirs-brain-analyzir]], [[middell-2026-cedalion-tutorial-a-python-based]]).
5. **품질 관리 보고**: 여러 품질 지표로 pruning하고 bad channel reporting card를 쓴다. DL-QC 같은 모형은 식사 과제 자료로 재학습하거나 검증한 뒤 쓴다([[gerloff-2024-nireject-toward-automated-bad]], [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]). 피부색·머리색과 머리카락 상태도 기록한다([[kelly-2026-evaluating-the-reliability-of-functional]]).
6. **분석은 사전에 고정한다**: GLM + SS 회귀, 사전 정의 ROI, 다중비교 보정을 쓴다([[yucel-2025-fnirs-reproducibility-varies-with]]). 주 가설 데이터로 파이프라인을 최적화하지 않는다([[ward-2026-full-model-optimisation-of-the]]).
7. **개인 반응자 판정은 조심한다**: "음식 cue − 비음식 cue" 차이 점수의 개인 재검사 ICC는 0.13 수준이었다([[kelly-2026-evaluating-the-reliability-of-functional]]). DTx 반응자 판정이나 가정 모니터링은 여러 세션 dense sampling을 전제로 설계한다([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]). 개입 직후 지표로 장기 결과를 예측하는 설계 틀은 [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]를 참고한다.
8. **검정력**: 영아에서 조건 간 대비의 효과크기는 d ≈ 0.04–0.19로 작았다. 아동 음식 cue 연구에서 조건 간 대비를 1차 결과로 잡으면 큰 표본이 필요하다([[gemignani-2023-reproducibility-of-infant-fnirs]]).
9. **장비·종단 설계**: 장비, 파장, 흡수 스펙트럼, 출력을 고정하고 보고한다([[kawaguchi-2025-phantom-for-standardization-in-functional]], [[gervain-2008-the-neonate-brain-detects]]).
10. **디코딩**: 음식 vs 비음식 범주 디코딩에는 HD 이상 배열이 유리하다([[markow-2025-ultra-high-density-imaging]], [[fogarty-2025-functional-brain-mapping-using]]). 전처리는 교차검증 fold 안에 둔다([[von-luehmann-2020-using-the-general-linear]]).
11. **함께 먹는 상황**: 공동 식사나 부모–아이 급식의 뇌간 동기화는 몸의 동기화일 수 있다. short 채널을 반드시 넣고, 찾은 주파수 대역이 심박·호흡 대역과 겹치는지 확인한다([[zhou-2026-addressing-arbitrary-choices-of-frequency]]). 설계 틀은 마주 봄 vs 등 맞댐 × 대화 vs 독백의 2 × 2와 무작위 재짝짓기 대조를 응용할 수 있다(예: 함께 식사 vs 칸막이 식사 vs 혼자 식사)([[jiang-2012-neural-synchronization-during-face-to-face]]). 대역과 IBC 지표는 사전 등록하고, 한입·씹기·시선 시점을 영상·동작 추적으로 기록해 cross-brain GLM에 행동 regressor로 넣는다([[hakim-2023-quantification-of-inter-brain-coupling]]). 조건 간 직접 대비를 검정한다(휴식 대비 유의/비유의 비교로 갈음하지 않는다).
15. **개인 지도 해석**: 개인별 음식 cue "활성 지도"는 fMRI 기준 PPV 약 40% 수준일 수 있다. 개인 판정이 목표라면 optode 3D 디지타이징, 개인 MRI 기반 forward model, short channel을 갖춘다([[zinos-2024-spatial-correspondence-of-cortical-activity]]).
16. **대조 조건 구조**: 저수준 물리 특성은 맞추고 의미 구조만 없앤 대조(역방향 말 ↔ scrambled 음식 사진)와, 무음 블록에도 가짜 자극 표지를 보내 같은 시간창으로 분석하는 무자극 조건을 함께 둔다([[pena-2003-sounds-and-silence-an-optical]]; 섭식 응용은 위키 해석).
12. **데이터 저장**: NIRS-BIDS/SNIRF로 저장한다. 별도 장비로 잰 생리 신호는 BIDS physio로 둔다. BMI·공복 시간은 `participants.tsv`에 넣을 수 있다(원문은 나이만 예시로 든다 — [[luke-2025-nirs-bids-brain-imaging-data]]).
13. **측정 범위의 한계**: 시상하부·선조체·섬엽 깊은 부분은 측정할 수 없다. fNIRS의 목표 영역은 전전두([[concept-prefrontal-cortex-feeding]], [[concept-orbitofrontal-cortex]])와 측두 같은 피질이다([[fogarty-2025-functional-brain-mapping-using]]).
14. **학습 기반 개입**: 같은 개체에서 전후를 재고 active control을 두는 설계로 학습 효과를 분리할 수 있다([[wu-2022-rapid-learning-of-a]]). 태내 노출 → 신생아 반응 설계 틀은 [[rene-2025-prenatal-linguistic-exposure-shapes]]에 있다(맛 학습 응용은 위키 해석 — [[concept-flavor-nutrient-conditioning]], [[concept-maternal-programming-hypothalamus]]).

### 10. 위키 공백
- **음식 cue·식사·배고픔/포만 조작을 fNIRS로 잰 원 연구**: 위키 자료 없음([[concept-fnirs]]).
- **씹기·삼키기 아티팩트를 직접 정량한 연구**: 위키 자료 없음. 가장 가까운 유사 사례는 발화 턱 움직임이다([[brigadoi-2014-motion-artifacts-in-functional]]).
- **[[concept-glp-1|GLP-1]] 계열 약물·VNS·tES 중 fNIRS + 전신 생리를 동시 측정한 연구**: 위키 자료 없음.
- **비만·섭식장애 집단, 소아 비만을 대상으로 한 fNIRS 연구**: 위키 자료 없음.
- **fNIRS neurofeedback DTx 임상시험**: 위키 자료 없음.
- **영아 short channel 최적 거리의 원 연구(Brigadoi & Cooper 2015)**, Sinfield 2025(연결성 신뢰도 부풀림 경고), ManyBabies 3 NIRS 결과: 모두 위키 자료 없음(다른 페이지에서 인용만 됨).
- **착용형 TD 장비(Kernel Flow)의 영상 검증**: 2023년 시점 제한적이라는 기술만 있다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]).

## 관련 페이지
- [[concept-fnirs]] — fNIRS 기초 개념 허브.
- [[overview-fnirs-hrf-analysis]] — 특집 2편: HRF·GLM·생리 회귀 세부.
- [[overview-fnirs-event-related-analysis]] — 특집 3편: event-related 설계·분석.
- [[concept-diffuse-optical-tomography]] — 특집 4편: HD/VHD/UHD-DOT 허브.
- 신호·혼입: [[tachtsidis-2016-false-positives-and-false]], [[kirilina-2012-the-physiological-origin-of]], [[scholkmann-2022-systemic-physiology-augmented-functional]], [[pinti-2020-the-present-and-future-use]].
- 장비: [[vidal-rosas-2023-wearable-high-density-fnirs-and]], [[obrien-2024-ninjanirs-an-open-hardware]], [[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]], [[collins-jones-2024-whole-head-high-density-diffuse-optical]], [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]], [[kawaguchi-2025-phantom-for-standardization-in-functional]].
- 품질·움직임: [[gerloff-2024-nireject-toward-automated-bad]], [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]], [[cooper-2012-a-systematic-comparison-of]], [[brigadoi-2014-motion-artifacts-in-functional]].
- 처리·통계: [[von-luehmann-2020-using-the-general-linear]], [[von-luehmann-2020-improved-physiological-noise-regression]], [[santosa-2018-the-nirs-brain-analyzir]], [[ward-2026-full-model-optimisation-of-the]], [[yucel-2025-fnirs-reproducibility-varies-with]], [[kelly-2026-evaluating-the-reliability-of-functional]], [[zhou-2026-addressing-arbitrary-choices-of-frequency]], [[zinos-2024-spatial-correspondence-of-cortical-activity]].
- hyperscanning: [[jiang-2012-neural-synchronization-during-face-to-face]], [[hakim-2023-quantification-of-inter-brain-coupling]], [[zhou-2026-addressing-arbitrary-choices-of-frequency]].
- 표준·공유: [[yucel-2021-best-practices-for-fnirs]], [[stute-2025-the-fnirs-glossary-project-a]], [[luke-2025-nirs-bids-brain-imaging-data]], [[middell-2026-cedalion-tutorial-a-python-based]], [[sherafati-2025-a-high-density-diffuse-optical]].
- 영아·발달: [[pena-2003-sounds-and-silence-an-optical]], [[gervain-2008-the-neonate-brain-detects]], [[gervain-2023-using-functional-near-infrared-spectroscopy]], [[gemignani-2023-reproducibility-of-infant-fnirs]], [[rene-2025-prenatal-linguistic-exposure-shapes]], [[greenhalgh-2026-cross-paradigm-fnirs-brain-activity]], [[wu-2022-rapid-learning-of-a]], [[yu-2025-neural-processing-of-childrens-theory]].
- 응용: [[naseer-2015-fnirs-based-brain-computer-interfaces]], [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]], [[li-2026-fnirs-guided-neuronavigated-rtms-augments]], [[jo-2026-non-invasive-high-precision-and]].
- 섭식·DTx 연결: [[concept-digital-therapeutics]], [[concept-cue-reactivity]], [[concept-interoception]], [[concept-transcranial-electrical-stimulation]], [[concept-vagus-nerve-stimulation]], [[concept-joint-brain-behaviour-modelling]], [[concept-prefrontal-cortex-feeding]], [[concept-orbitofrontal-cortex]], [[concept-food-insecurity]], [[concept-flavor-nutrient-conditioning]], [[concept-maternal-programming-hypothalamus]].
