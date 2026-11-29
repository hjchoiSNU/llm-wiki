---
title: "NiReject: toward automated bad channel detection in fNIRS (Gerloff 2024)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2024 Neurophotonics. NiReject- toward automated bad channel detection in functional near-infrared spectroscopy.pdf"
authors: [Christian Gerloff, Meryem A. Yücel, Lena Mehlem, Kerstin Konrad, Vanessa Reindl]
year: 2024
journal: "Neurophotonics 11(4):045008 (Oct–Dec 2024; published 2024-11-04). DOI: 10.1117/1.NPh.11.4.045008"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]] 섭식·DTx 연구에서 "어떤 채널을 버렸는가"는 결과를 바꾸는 분석 선택인데, 2022년 최다 인용 fNIRS 논문 100편 중 **68%가 bad channel 처리를 아예 보고하지 않았다**. 이 논문의 시뮬레이션에서는 bad channel을 거르지 않으면 집단 GLM에서 장거리 16채널 중 4채널의 유의성이 사라졌다. 실무 처방: (1) 고정 임계값 하나(SCI·CoV)에 기대지 말고, 가능하면 **소수 채널만 전문가가 평가하는 semi-supervised/hybrid 탐지**(여기서는 신호의 15–21%만 평가)를 쓰고, (2) 저자들이 제안한 **bad channel reporting card**로 방법·임계값·오염률·제외 채널·제외 참가자를 보고하고, (3) short-separation 채널도 따로 품질 점검하라(나쁜 SS 채널은 회귀로 장거리 채널을 오염시킨다). 딥러닝 기반 후속 대안은 [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]].

# NiReject: toward automated bad channel detection in functional near-infrared spectroscopy

- **저널/연도**: Neurophotonics 11(4):045008(2024년 10–12월호). 2024-04-24 접수, 2024-07-27 수정, 2024-08-15 수락, 2024-11-04 게재. CC BY 4.0.
- **소속**: Jülich Research Centre(INM-11), RWTH Aachen 소아청소년정신과, Cambridge(DAMTP), Boston University Neurophotonics Center, MGH Martinos, Nanyang Technological University. 교신 Christian Gerloff. Yücel은 [[yucel-2021-best-practices-for-fnirs]]·[[yucel-2025-fnirs-reproducibility-varies-with]]의 저자.
- **코드·자료**: GitHub `ChristianGerloff/nireject-publication`, GIN(R22·합성 자료), OSF(N21), reporting card 템플릿 `ChristianGerloff/badchannelcard`. Docker·MLflow로 재현 가능하게 실행.

## 한 줄 요약
신호 품질이 너무 나빠 뇌·잡음 성분을 분리할 수 없는 **"bad channel"을 자동으로 찾는 해석 가능한 ML 탐지기 NiReject**(비지도·반지도·hybrid 3종)를 개발해, fNIRS 기존 임계값 방법 6개와 타 분야 방법 11개를 공개 실제 자료 2개(전문가 평가)와 합성 시나리오 14개, 총 **29,924개 신호**로 비교했다. **반지도 NiReject가 precision에서 최고**였고(XGBOD와 차이는 실질적 의미가 없음), 비지도 NiReject는 평가 없이 쓸 수 있는 방법 중 최고였으며, hybrid NiReject는 전체 신호의 **14.8–21.3%만** 사람이 평가해 비지도보다 성능을 올렸다.

## 핵심 내용

### 배경
- 필터링, short-separation 회귀, 가속도계 기반 보정, ML 잡음 제거 등으로 많은 잡음을 줄일 수 있지만, optode–두피 접촉이 오래 끊기는 등의 **기술·기계적 잡음은 신호를 되살릴 수 없게** 만든다. 이런 채널은 분석 전에 걸러내야(pruning) 한다.
- 현재 주류는 **사후 육안 검사**인데, 평가자 경험·지시·지각에 따라 달라지고 optode 수와 표본이 늘면서 비용상 비현실적이 됐다.
- 기존 자동 방법은 고정 임계값: **CoV**(표준편차/평균), **SNR**(CoV의 역수), **SCI**(심박 대역에서 두 파장 OD의 zero-lag 교차상관; 동기적 심박 맥동 = 좋은 접촉), **peak power**, 둘을 결합한 **Phoebe**, signal level, 규칙 기반 SQI. 임계값 선택이 자의적이고 성능 변동과 위양성이 크다.
- 지도학습 시도(SVM, random forest, CNN; N ≈ 15, N ≈ 65)는 단일 내부 자료에 기댔고, 한 연구는 **전체 자료의 75%를 수작업 평가**해야 했다. 비지도·반지도 ML은 fNIRS에서 시도된 적이 없다.

### NiReject 방법
- **입력 특징(Z)**: sinusoidal SNR·harmonic distortion(Kaiser 창), 국소 peak 비율, CoV와 파장 간 CoV 차이, SCI(창 단위 OD), 그리고 **FOOOF**로 추정한 개인별 심박 주기 성분의 peak power와 중심 주파수(심박수가 과제·연령에 따라 달라 고정 대역이 어렵기 때문). 공정 비교를 위해 domain-agnostic 탐지기들도 같은 특징을 입력으로 받았다.
- **비지도 NiReject**: 특징별 경험적 누적분포의 **꼬리 확률(empirical copula; ECOD 계열)**로 각 신호가 일반 분포에서 얼마나 벗어났는지 계산. 핵심 확장은 **사전지식으로 꼬리를 제한**(p = −1 왼쪽, +1 오른쪽, 0 자동)해 "예외적으로 좋은 신호"를 bad로 잡지 않는 것(예: SNR은 낮은 쪽만 bad에 기여). 특징별 기여도(−1–+1)가 나와 **해석 가능**. amplitude-adjusted Fourier transform으로 증강한 신호와의 일관성 손실로 오염률을 추정해 **이진(0/1) 점수**를 낸다.
- **반지도 NiReject**: 비지도 단계의 품질 서명에 **채널 위치 정보**를 붙인 표현 + 일부 평가 라벨로 **XGBoost** 분류기 학습(불균형 자료에 적합).
- **Hybrid NiReject**: 비지도 점수로 정렬한 신호를 높음·중간·낮음 순으로 번갈아(12개 묶음 안에서 무작위 순서) 전문가에게 제시 → 평가로 확인된 bad 수가 처음 탐지된 bad 수의 일정 비율 τ(여기서 **30%**)에 이르면 멈추고 반지도 학습.

### 자료
- **R22**(공개): Hitachi ETG-4000, 10 Hz, 전전두 22채널, 파장당 **5984 신호**, 아동 34명(14.26 ± 2.21세; 2과제 × 2런)·성인 68명(33.22 ± 11.80세; 1런). 오염률 **4.22%**.
- **N21**(공개, 다른 연구실이 독립 평가): NIRx NIRSport, 7.81 Hz, 전전두·측두-두정 16채널, 파장당 **640 신호**, 아동 20명(5.4세)·성인 20명(37.2세). 오염률 **9.38%**. 평가 때 평균 signal level도 사용해 이 자료에서는 signal level 탐지기를 평가에서 뺐다.
- **합성 S1–S14**: AnalyzIR([[santosa-2018-the-nirs-brain-analyzir]]) 기본 probe(전두 16채널, 690·830 nm, 10 Hz), 100명, 파장당 1600 신호, 오염률 10%. 정상 신호 = 공간 상관(ρ = 0.33)·AR(p = 10) 잡음 + 심박(~1.2 Hz)·호흡(~0.25 Hz)·Mayer wave(~0.1 Hz) + canonical HRF(R22와 같은 설계: 휴식 3블록, 과제 2블록 × 자극 20개).
- bad channel 현상 5종: **spike**(분당 6·36·60개; S1–S3), **단방향 shift**(분당 12·24·36개; S4–S6), **양방향 shift**(S7–S9), **신호 소실**(0 V, 1·5·10 s; S10–S12), **파장 간 비정상 생리 결합**(심박 대역 결합 약화; S13). S14는 여러 현상을 섞고 short-distance 채널 9개를 추가(2500 신호).

### 평가
- 계층화 60/40 train-test 분할, 시드를 바꿔 10회 반복. 실제 자료의 정답은 전문가 평가, 합성 자료는 알려진 정답.
- 주 지표는 **precision**(위양성은 재검토 부담이 되므로 "bad라고 한 것이 맞는가"를 중시) + ROC-AUC(불균형에서 편향될 수 있음 주의). 평가량 실험은 AUC-PR(average precision).
- 비교: Bayesian signed-rank test, ROPE ±0.01, 신뢰수준 90%의 critical difference 도표.
