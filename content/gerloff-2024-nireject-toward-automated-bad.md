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

### 결과
**bad channel 탐지의 영향(S14 시뮬레이션)**
- 개인 평균 파형: 탐지 없이 분석하면 HRF와의 MSE가 **80.04 × 10⁻¹²**, 완벽한 탐지 후에는 **1.05 × 10⁻¹²**.
- 100명 집단 GLM(HbO, 선형혼합모형): 완벽한 탐지 시 좌측 전두에 유의한 효과가 있었지만 탐지 없이 분석하면 장거리 16채널 중 **4채널은 유의성 소실, 2채널은 유의성 감소, 1채널은 p값 증가**.

**현재 관행(2022년 최다 인용 fNIRS 논문 100편, PRISMA 준수 검색)**
- **68%가 bad channel 탐지를 보고하지 않음**(= 보고 32%). 가장 많이 쓴 방법: 육안 검사 12%, SNR 11%, CoV 8%. ML은 0편(추가 검색으로 지도학습 2편 확인).
- 탐지 변수 보고 20%, 제외 신호 수 보고 **7%**, 제외 참가자 수 보고 **3%**, 제외 채널 상세(위치 등) 1편. 가장 많이 쓴 도구는 Homer2(SNR·signal level).

**Q1 실제 자료 성능**
- ROC-AUC는 **SCI와 반지도 FEAWAD가 공동 1위**(rank 1.5). 그러나 SCI는 bad를 많이 잡는 대신 위양성이 많아 **precision이 낮다**(precision rank 9.5). Phoebe는 거의 모든 채널을 bad로, peak power는 거의 아무것도 bad로 잡지 않았다. signal level은 R22에서 낮은 성능.
- precision: **반지도 NiReject rank 1.0 > XGBOD 2.0 > FEAWAD 3.0 > 비지도 NiReject 4.0**. 단 NiReject–XGBOD 차이와 FEAWAD–비지도 NiReject 차이는 실질적 의미가 없었다. 비지도 NiReject는 모든 비지도·임계값 방법보다 precision이 높았다. HBOS는 precision rank 5.5지만 ROC-AUC는 SCI보다 낮음. CoV가 Phoebe보다 전문가 평가와 더 비슷.
- 자료 간 precision 변동: 비지도 NiReject σ = 0.030, 반지도 NiReject σ = 0.024, **SCI σ = 0.117**.
- 실행 시간: 반지도 NiReject 학습 14.39 s(N21)·44.40 s(R22) vs XGBOD 109.32 s·946.85 s. 비지도 NiReject 학습 0.27 s·1.15 s. HBOS가 가장 빠름.

**Q2 현상별 성능(S1–S13)**
- 임계값 방법은 특정 현상에만 강하다: CoV는 shift에 좋고 비정상 생리 결합에는 실패. SCI·CoV는 5개 현상 중 3개에 민감. **비지도 NiReject만 5개 현상 모두에 민감**. 그러나 모든 현상에서 1등인 방법은 없었고, 특화 지표(예: SCI)가 자기 영역에서는 일반 탐지기보다 나았다.
- SCI는 spike가 두 파장에 동시에 나타나 높은 SCI를 만들므로 다중 spike와 단방향 shift를 못 잡고, 양방향 shift는 잡았다. signal level은 단방향 shift에만 민감. Phoebe·peak power는 신뢰할 만한 탐지가 없었다(기본 임계값 탓일 수 있음).

**Q3 자료 특성 변화(R22)**
- 오염률 1–50%: SCI는 ROC-AUC 일정·precision은 오염률과 함께 상승(대부분의 bad와 상당수 정상 신호가 임계값을 넘기 때문). **반지도 NiReject만 오염률이 늘수록 성능이 함께 좋아졌다**. XGBOD는 c > 5%부터 ROC-AUC 급락, precision은 c ≈ 10%까지 오른 뒤 요동(구성 비지도 탐지기들이 오염률·중복 자료에 취약).
- 평가량: 반지도 NiReject와 XGBOD는 bad 채널의 약 **30%**가 평가되면 AUC-PR이 점근에 도달. FEAWAD는 3–6%면 충분했지만 최고치가 더 낮았다.
- 평가 오류: 모든 반지도 탐지기가 bad 라벨 오류 **15%까지는** 견뎠고, 그 이상에서 급락.

**Q4 Hybrid NiReject(S14)**
- 평가자 1: 신호 **533개(21.32%)** 평가, 그중 90개를 bad로(진양성 86). 평가자 2: **370개(14.8%)** 평가, 90개를 bad로(진양성 70). 두 경우 모두 hybrid가 비지도 NiReject보다 precision·ROC-AUC가 높았다. 지도학습 선행연구의 75% 평가와 대비.
- 다만 **전문가 육안 평가 자체의 precision이 두 모델보다 높았다** — 육안 검사는 정밀하지만 재현성이 낮다는 것이 저자 결론.

### 고찰·권고
- 반지도 NiReject는 성능·실행 시간·고오염 상황의 견고성에서 두드러졌고, 완전 자동이 필요하면 비지도 NiReject가 가장 정밀했다. 임계값 방법 중에서는 SCI가 가장 믿을 만한 후보(위양성 주의).
- 평가자 교육(시뮬레이션·공개 자료), 평가자 간 일치도 측정, 예·반례가 있는 명확한 지시를 권장.
- **Bad channel reporting card**(Fig. 9): 도구, 탐지 방법, 변수, 오염률, 제외 신호·참가자 수, 채널·참가자별 탐지 점수. [[yucel-2021-best-practices-for-fnirs]] 지침과 함께 쓰도록 제안.
- 한계·향후: 임계값 방법은 기본값만 평가(다른 임계값이면 결과가 달라질 수 있음). 연령 효과는 체계적으로 보지 못함(FOOOF로 일부 대응). **나쁜 short-distance 채널은 SS 회귀를 통해 장거리 신호를 오히려 망칠 수 있으므로** SS 채널을 여러 개 두고 나쁜 것을 제외할 것(반지도 NiReject는 위치 정보로 둘을 구분 가능). 영상·가속도계를 넣은 다중모달 탐지, neurofeedback·BCI용 온라인 탐지(HBOS·NiReject는 속도상 가능).

### 내부 불일치·주의점
- Hybrid 실험(§3.5)은 S14의 "참 오염률 c = 30%"라고 쓰지만, 방법(§2.2.2, Table 1)에서는 S14를 포함한 모든 합성 자료의 오염률이 **10%**다.
- R22 신호 수가 Table 1·§2.2.1에서는 5984, 고찰(§4.1.1)에서는 N = 5922로 다르다.
- §2.3.5 spike 절 제목이 "dataset S1–S13, S14"라고 쓰지만 Table 1에서 spike 자료는 S1–S3뿐이다. Table 1의 S8 빈도 표기("24 n n")도 오기.
- §3.4.1은 오염률 결과를 "Figure 5(a)"로 인용하지만 해당 그림은 Fig. 6(a)–(b)다.
- 연구 질문은 Q1–Q4인데 고찰 소절은 Q1–Q6으로 번호가 늘어난다. "XGBOT", "XBOD" 같은 오타.
- SCI를 특징으로 넣을 때 "창 단위 OD의 **autocorrelation**"이라고 쓰는데, 정의(§2.4.1)는 두 파장 간 **교차상관**이다.
- R22 아동(평균 14.26세)을 고찰에서는 "adolescents"라고 부른다.
- 실제 자료의 "정답"이 전문가 평가이므로 성능은 "평가자와의 일치도"이며, 영향 분석·hybrid 평가는 합성 자료(S14)에만 근거한다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 채널 품질 관리(bad channel pruning) 항목.
- [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]] — 지도학습 DL(scalogram + CNN) 대안. 이 논문의 "보고 32%" 결과를 인용.
- [[yucel-2021-best-practices-for-fnirs]] — 채널별 SNR·cardiac power 배제 기준과 남은 참가자 수 보고 권고. reporting card는 이를 보완.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 저품질 자료 처리 방식이 팀 간 결과 차이의 주요 원인. 공저자 Yücel.
- [[santosa-2018-the-nirs-brain-analyzir]] — 합성 자료 생성 함수와 기본 probe의 출처, 비교한 임계값 방법의 구현 도구.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — short-separation 회귀 기반 방법. 이 논문은 나쁜 SS 채널이 회귀를 통해 장거리 신호를 오염시킬 수 있다고 경고.
- [[cooper-2012-a-systematic-comparison-of]] · [[brigadoi-2014-motion-artifacts-in-functional]] — 채널을 버리지 않고 보정으로 살리는 단계(움직임 보정).
