---
title: "Neural synchronization during face-to-face communication (Jiang 2012)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2012 J Neurosci. Neural synchronization during face-to-face communication.pdf"
authors: [Jing Jiang, Bohan Dai, Danling Peng, Chaozhe Zhu, Li Liu, Chunming Lu]
year: 2012
journal: "J Neurosci 32(45), 16064–16069 (2012-11-07), Brief Communications. DOI: 10.1523/JNEUROSCI.2926-12.2012"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **대면 대화 [[concept-fnirs|fNIRS]] hyperscanning의 고전.** 10쌍이 마주 보고 대화할 때만 **좌측 하전두피질(IFC, CH3)의 뇌간 wavelet coherence가 휴식보다 증가**했고, 등을 맞댄 대화·독백에서는 증가하지 않았다. 증가는 차례 주고받기(turn-taking)·표정·몸짓이 있던 시점에 몰렸다.
> - **함께 먹기(social eating) 연구에 그대로 옮길 수 있는 설계 틀**: 마주 봄 vs 등 맞댐(시각 단서 유무) × 대화 vs 독백(상호작용 유무)의 2 × 2, **무작위 재짝짓기(random pair) 대조**, 영상 부호화로 "상호작용 시점 vs 비상호작용 시점" coherence 비교. 함께 식사 vs 칸막이 식사 vs 혼자 식사로 바꿔 쓸 수 있다(위키 해석).
> - **그대로 옮기면 안 되는 부분**: HbO만, short channel 없음, 생리 기록 없음, 0.01–0.1 Hz 고정 대역. 말하기는 PaCO₂를 크게 바꾸므로([[tachtsidis-2016-false-positives-and-false]]), 두 사람이 번갈아 말하는 조건에서는 호흡·자율신경의 동기화가 "뇌 동기화"로 보일 수 있다. 씹기·말하기가 겹치는 식사 상황에서는 더 그렇다([[zhou-2026-addressing-arbitrary-choices-of-frequency]]).

# Neural synchronization during face-to-face communication

- **저널/연도**: Journal of Neuroscience 32(45), 16064–16069 (2012년 11월 7일), Brief Communications. 2012-06-20 접수, 09-17 수락.
- **소속**: State Key Laboratory of Cognitive Neuroscience and Learning, Beijing Normal University. 교신 Chunming Lu.

## 한 줄 요약
서로 아는 동성 성인 10쌍(20명, 23 ± 2세)을 Hitachi ETG-4000으로 동시에 측정하며(좌반구만, 3 × 4 probe 20채널 + 배외측 전전두 3채널, HbO만) 마주 보고 대화(f2f_d), 마주 보고 독백(f2f_m), 등 맞대고 대화(b2b_d), 등 맞대고 독백(b2b_m)을 각 10분씩 시켰다. 두 사람 HbO의 **wavelet transform coherence(0.01–0.1 Hz 평균) − 휴식기 coherence**를 동기화 지표로 쓰자, **f2f_d에서만 CH3(좌측 IFC)가 유의하게 증가**했고(FDR p < 0.05) 무작위로 짝지은 쌍에서는 어떤 조건에서도 증가가 없었다. CH3 동기화는 상호작용 시점(SI)이 비상호작용 시점(SDI)보다 높았고(f2f_d t(9) = 3.491, p = 0.007; b2b_d에서는 차이 없음), coherence 값만으로 상호작용 여부를 일반화율 0.86으로 분류했다. 다만 **f2f_d와 f2f_m·b2b_m의 직접 비교는 FDR 보정 후 유의하지 않았다**.

## 핵심 내용

### 배경
- 인간 뇌는 진화적으로 대면 의사소통(표정·몸짓·말의 행동 동기화)에 적응했을 것이라는 관점에서, 전화·이메일과 구별되는 대면 의사소통의 신경 특성을 묻는다.
- 대면 의사소통의 두 특징: (1) **다감각 정보 통합**(상대의 입 움직임·표정·몸짓; McGurk 효과), (2) **연속적인 차례 주고받기**(turn-taking).
- 선행 근거: 화자–청자 뇌 동기화(Stephens 2010, 녹음 제시), fNIRS hyperscanning이 비언어 협동 과제에서 가능함(Cui 2012). 이 연구는 fNIRS hyperscanning을 **자연스러운 언어 대화**로 확장했다.

### 방법
- **참가자**: 20명(10쌍; 남–남 4쌍, 여–여 6쌍), 평균 23 ± 2세, 모든 쌍이 실험 전부터 아는 사이. 친밀도 자기평가는 짝 사이에 차이 없음(t(18) = 0.429, p = 0.673). BNU 윤리위원회 승인.
- **과제**: 3분 휴식 기저선(눈 감고 가만히) 후 4개 과제 세션을 쌍마다 역균형 순서로 진행.
  - **f2f_d / b2b_d**: 시사 화제 2개로 10분 대화(화제 순서 역균형). 화제 친숙도는 조건·짝 간 차이 없음. 대화 중 몸짓·표정 허용.
  - **f2f_m / b2b_m**: 한 명이 10분간 자기 경험을 이야기하고 다른 한 명은 말·비언어 소통 없이 듣는다(화자 순서 역균형). 청자는 끝난 뒤 요점을 반복(전원 통과).
  - 대화 직후 소통 품질을 5점 척도로 평가: f2f_d > b2b_d(t(9) = 2.449, p = 0.037), 짝 간 차이 없음.
  - 대비 논리: f2f_d vs b2b_d → 다감각 통합, f2f_d vs f2f_m → 차례 주고받기, b2b_m → 통제.
  - 각 세션 앞뒤에 30 s 휴식, 전 과정 영상 녹화.
- **fNIRS**: **Hitachi ETG-4000**, **695·830 nm**, **10 Hz**. **좌반구만** 측정(언어 우세, IFC·IPC = mirror neuron system 노드라는 근거). 3 × 4 probe(광원 6·검출기 6, **20채널**, 30 mm) → 좌 전두·측두·두정, CH2를 10-20 시스템 **T3**에 맞춤. 2 × 2 probe(광원 2·검출기 2, 3채널) → 배외측 전전두. 쌍 사이·참가자 간 위치 일관성 확인. **HbO만 분석**(Cui 2012를 근거로 "가장 민감한 지표"). short-separation 채널·생리 기록 없음.
- **동기화 지표**:
  1. 세션 앞뒤 구간을 잘라 **500 s** 과제 자료.
  2. 채널마다 두 사람 HbO 시계열에 **WTC**(Grinsted 2004 MATLAB 패키지) → 2-D coherence 지도.
  3. **0.01–0.1 Hz** 평균(고·저주파 잡음 제거 목적) → 시간 평균.
  4. 과제 coherence − 휴식 coherence = 동기화 증가량 → z 변환 → 쌍에 걸친 일표본 t 검정, **FDR p < 0.05**, spline 평활한 t-map.
- **검증**: 20명을 실제로 대화하지 않은 상대와 **무작위로 다시 짝지어** 같은 분석.
- **기여 분석**: coherence 시계열을 1 Hz로 낮추고, 영상에서 상호작용 시점(차례 주고받기, 입 움직임·표정·몸짓)을 표시해 **SI**(상호작용 중 coherence)와 **SDI**(상호작용 밖 coherence)를 따로 평균. 평가자 2명의 급내 신뢰도 f2f_d 0.905, b2b_d 0.932. SI vs SDI는 쌍에 걸쳐 t 검정.
- **분류**: SI·SDI 점을 같은 수로 무작위 추출, coherence 값을 특징으로 **Fisher 선형판별 + leave-one-out 교차검증**.

### 결과
- **f2f_d**: CH3(좌측 IFC)에서 휴식보다 동기화 증가(FDR p < 0.05). b2b_d·f2f_m·b2b_m에서는 유의한 증가 채널 없음.
- **CH3 조건 간 직접 비교**(FDR 보정): f2f_d > b2b_d **t(9) = 4.475, p = 0.002**; f2f_d vs f2f_m t(9) = 1.547, **p = 0.156**; f2f_d vs b2b_m t(9) = 1.85, **p = 0.097** → 대화 vs 독백, 대화 vs 통제 차이는 **유의하지 않았다**.
- **CH13(전운동 영역)**: b2b_d에서 휴식보다 낮았지만, 다른 조건과의 직접 비교는 FDR 후 유의하지 않음(f2f_d t(9) = 2.877, p = 0.018 비보정 등).
- **무작위 쌍**: 네 조건 어디에서도 유의한 증가 없음.
- **SI vs SDI(CH3)**: f2f_d에서 SI > SDI(t(9) = 3.491, p = 0.007), b2b_d에서는 차이 없음(t(9) = 0.363, p = 0.725). SI는 coherence 곡선의 정점이나 상승 구간에 몰렸다.
  - 검증 1: CH3 coherence를 무작위로 반으로 나누면 차이 없음(t(9) = 0.513, p = 0.62).
  - 검증 2: CH13(전운동)·CH15(좌측 IPC)는 f2f_d·b2b_d 모두 SI = SDI.
- **분류 정확도**(f2f_d, LOOCV): 민감도 **0.74 ± 0.13**, 특이도 **0.96 ± 0.07**, 일반화율 **0.86 ± 0.07**; 모두 우연 수준(0.5)보다 높음(t = 5.745, 20.294, 16.162; 모두 p < 0.0001).

### 저자 주장
- 대면 대화, 특히 차례를 주고받는 대화는 다른 소통 방식에 없는 신경 특성(좌측 IFC 뇌간 동기화)을 갖는다.
- f2f_d vs b2b_d 차이는 단순한 언어 신호 전달이 아니라 **직접 상호작용**(차례 주고받기, 몸짓 언어)에서 왔다.
- 좌측 IFC는 mirror neuron이 있는 영역이며, 대면 소통의 action–perception 시스템 다리일 수 있다. 좌측 IPC 채널에서는 증가가 없었다.
- 의사소통 장애 아동을 위한 neurofeedback/BCI 응용 가능성, "사람들은 더 많이 대면 소통해야 한다"는 제언.

### 한계와 주의할 점 (위키 메모)
- **"f2f_d 특이성"의 통계 근거**: 초록은 증가가 f2f_d에서만 있고 다른 조건에는 "없다"고 쓰지만, 이는 조건마다 휴식 대비 유의/비유의를 나눈 결과다. CH3의 직접 대비는 b2b_d만 유의했고 f2f_m(p = 0.156)·b2b_m(p = 0.097)과는 유의하지 않았다. "유의성의 차이"를 "차이의 유의성"으로 읽은 셈이라, 차례 주고받기 효과(f2f_d vs f2f_m)는 이 자료로 입증되지 않았다.
- **표본 10쌍**, 표본 크기 근거 없음. 아는 사이·동성 쌍만.
- **HbO만**, **short-separation 채널·생리 기록 없음**. 대화 조건에서 두 사람이 번갈아 말하면 호흡·PaCO₂·심박이 함께 변하고, 마주 보면 각성·자율신경 반응이 커질 수 있다. 이것이 coherence에 섞였는지 확인할 수단이 없다([[tachtsidis-2016-false-positives-and-false]], [[scholkmann-2022-systemic-physiology-augmented-functional]]).
- **말하기 움직임**: 대화 조건은 턱 움직임 아티팩트가 있고 독백 청자는 말을 하지 않는다. 움직임 보정 절차는 기술되지 않았다([[brigadoi-2014-motion-artifacts-in-functional]]).
- **분류 분석의 독립성**: SI·SDI 점은 같은 coherence 시계열에서 1 Hz로 뽑은 서로 자기상관된 시점이라, 점 단위 leave-one-out은 학습·검증 자료가 독립이 아니다. 정확도 0.86은 낙관적일 수 있다([[von-luehmann-2020-using-the-general-linear]]의 교차검증 원칙 참고).
- 좌반구만 측정해 우반구(예: TPJ)의 역할은 볼 수 없다.

### 위키 내 다른 주장과의 관계
- ⚠️ **주파수 대역 선택**: 이 연구는 0.01–0.1 Hz를 "고·저주파 잡음 제거"라는 이유로 고정했다. [[zhou-2026-addressing-arbitrary-choices-of-frequency]]는 hyperscanning 96편의 대역 선택이 임의적이었다고 비판하고, 실제 long − short 비교로 찾은 대역 중 **약 [0.07, 0.16] Hz가 Mayer wave(약 0.1 Hz)와 겹친다**고 보고했다. 이 연구의 상한 0.1 Hz는 그 경계에 걸쳐 있다. [[hakim-2023-quantification-of-inter-brain-coupling]]은 대역을 독립 근거나 사전 등록으로 정하라고 권한다. 이 연구는 데이터로 대역을 고르지는 않았으므로 double-dipping에는 해당하지 않지만, 대역의 생리적 근거는 제시하지 않았다.
- **무작위 쌍(pseudo-pair) 대조**: [[pinti-2020-the-present-and-future-use]]가 hyperscanning의 핵심 통계 기준으로 든 pseudo-interaction 비교를 이 연구가 일찍 적용했다.
- **wavelet coherence의 지배**: [[hakim-2023-quantification-of-inter-brain-coupling]]의 리뷰에서 fNIRS hyperscanning 119편 중 89편(본문 표기 91편)이 WTC를 썼다. 이 연구는 그 흐름의 초기 대표 사례다.

## 관련 페이지
- [[hakim-2023-quantification-of-inter-brain-coupling]] — hyperscanning 215편의 뇌간 결합 지표 27종 리뷰. 이 연구가 쓴 WTC의 가정·대역 선택 문제를 정리한다.
- [[zhou-2026-addressing-arbitrary-choices-of-frequency]] — WTC 대역 선택이 임의적이었다는 비판과 long − short 대역 정의법. 이 연구의 0.01–0.1 Hz 선택과 대조.
- [[pinti-2020-the-present-and-future-use]] — fNIRS hyperscanning의 전망과 pseudo-interaction 통계 기준.
- [[concept-fnirs]] — fNIRS 허브. 사회 상호작용(대면·공동 식사) 측정 응용.
- [[tachtsidis-2016-false-positives-and-false]] — 말하기가 PaCO₂를 바꿔 위양성을 만든다는 근거. 대화 조건 hyperscanning의 핵심 혼입.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 뇌간 동기화를 전신 생리 동기화와 구분하려면 SPA-fNIRS가 필요하다.
- [[santosa-2018-the-nirs-brain-analyzir]] — hyperscanning 분석을 지원하는 도구.
- [[overview-fnirs-methodology]] — 방법론 지도 §7(hyperscanning)·§9(함께 먹는 상황 권고).
- [[zinos-2024-spatial-correspondence-of-cortical-activity]], [[pena-2003-sounds-and-silence-an-optical]] — 같은 배치로 들어온 fNIRS 논문.
