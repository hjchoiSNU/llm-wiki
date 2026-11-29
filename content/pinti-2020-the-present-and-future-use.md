---
title: "The present and future use of fNIRS for cognitive neuroscience (Pinti 2020)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2020 Ann N Y Acad Sci. The present and future use of functional near-infrared spectroscopy (fNIRS) for cognitive neuroscience.pdf"
authors: [Paola Pinti, Ilias Tachtsidis, Antonia Hamilton, Joy Hirsch, Clarisse Aichelburg, Sam Gilbert, Paul W. Burgess]
year: 2020
journal: "Annals of the New York Academy of Sciences 1464:5–29 (2020; Special Issue: The Year in Cognitive Neuroscience; © 2018, 온라인 선게재 2018). DOI: 10.1111/nyas.13948"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> UCL·Yale 그룹이 정리한 **인지신경과학용 [[concept-fnirs|fNIRS]] 입문 겸 전망 리뷰**. 핵심 논지는 "fMRI 스캐너 안에서는 실제 행동(움직임, 대면 상호작용, 자기주도 행동)을 잴 수 없고, fNIRS는 그 공백을 채운다"는 생태적 타당도 주장이다.
> - **섭식 연구로 옮기면**: 실제 식사·장보기·식당 같은 자연 상황에서 전전두 활동을 잴 수 있다는 근거가 된다. 원문은 실제 사과 깎기가 모의 과제보다 PFC 활성을 더 높였다는 연구를 인용한다(원문은 섭식 자체를 다루지 않음).
> - **사건 시점을 모르는 자연 상황**에서는 비디오 코딩 대신 fNIRS 데이터에서 사건 onset을 찾는 **AIDE**(brain-first) 같은 방법이 필요하다. 자유 식사 중 "음식에 손이 가는 순간" 같은 사건을 다룰 때 참고할 설계 문제다.
> - 이 리뷰는 전신 생리 혼입을 짧게만 언급한다. 실제 설계에는 [[yucel-2021-best-practices-for-fnirs]]·[[scholkmann-2022-systemic-physiology-augmented-functional]]의 기준을 함께 써야 한다.

# The present and future use of functional near-infrared spectroscopy (fNIRS) for cognitive neuroscience

- **저널/연도**: Annals of the New York Academy of Sciences 1464 (2020) 5–29. 저작권 표기는 2018(온라인 선게재 후 2020년 권호 수록; 2018-09-07 저자명 정정 기록). CC BY.
- **소속**: UCL Medical Physics & Biomedical Engineering, UCL Institute of Cognitive Neuroscience, Yale School of Medicine(Hirsch). 교신 Paola Pinti. Wellcome Trust 104580/Z/14/Z, ERC 313398-INTERACT, NIH R01 MH107513·MH111629, R37 HD090153 지원.
- **성격**: 서술형 리뷰(실험 데이터는 예시 그림만).

## 한 줄 요약
fNIRS의 역사·물리 원리·혈역학 반응·분석법·장단점을 정리하고, fMRI·EEG/MEG·PET와 비교한 뒤, fNIRS가 가장 큰 가치를 낼 분야로 **자연 상황에서의 인지(특히 전전두피질 기능)**와 **사회신경과학·hyperscanning**을 꼽는다. 저자들은 fNIRS가 초기 fMRI처럼 "방법 중심"에서 "질문 중심"으로 넘어가는 분기점에 있으며, 분석 인프라가 이미 있어 fMRI보다 더 빨리 성장할 것이라고 전망한다.

## 핵심 내용

### 왜 지금 fNIRS인가 (서론)
- 가장 성공한 응용은 **신경발달**(사물·얼굴·언어 처리, 시각·청각·감각운동 기능 특화)과 자폐·ADHD 같은 비정형 발달 연구.
- 정신과: 조현병에서 verbal fluency 과제 중 PFC의 혈역학 반응 역학 차이, 활성 감소, 비정형 연결성.
- 움직임 내성과 휴대성 덕분에 보행 중 과제(보행 중 스마트폰 사용과 낙상 위험, 길찾기 중 정신 부하), 신경재활 평가가 가능. 예: 뇌졸중 환자 2개월 재활 전후 비교에서 이환 반구 전운동피질 활성 증가가 보행 회복과 연관. 파킨슨병·경도인지장애 노인의 이중과제 보행 중 PFC 기능 이상.

### 역사와 물리 원리
- NIR 창(650–950 nm)은 1977년 Jöbsis가 발견. 1990년대 초 단일채널 → 다채널(지형도) → 착용형·무광섬유(fibreless) 장비로 발전.
- 성장 지표: 논문 수가 **3.5년마다 2배**. Society for fNIRS 2014년 설립, 학회 초록 수 2010년 49 → 2014년 221 → 2016년 247. 공식 학술지는 Neurophotonics.
- 흡수: 수분(체중의 약 70%)은 NIR 창에서 흡수가 최소. 가장 중요한 가변 흡수체는 혈색소. **800 nm 초과에서는 HbO₂, 미만에서는 HbR 흡수가 더 크다.** 동맥혈 포화도 약 98%, 정맥혈 약 75%.
- 산란은 흡수보다 약 100배 잦다. 산란이 많을수록 경로가 길어지고 흡수 확률이 커진다.
- **CW 장비**: 입사/출사 광 비율로 감쇠를 재고, 첫 측정을 빼서(differential spectroscopy) modified Beer–Lambert law로 농도 **변화**만 얻는다(절대 농도 불가). 인지신경과학은 기저선 대비 변화를 보므로 CW로 충분하다.
- **FD 장비**(강도 변조 광)와 **TD 장비**(수 ps 펄스 + 시간분해 검출, 비행시간으로 깊이 정보)는 흡수와 산란을 분리해 **절대 농도**를 얻는다.
- 채널 위치: source–detector 중점, 깊이는 대략 **거리의 절반**. Monte Carlo 연구 하나는 성인에서 **55 mm**가 뇌 민감도가 더 높다고 했지만, 거리가 늘면 SNR이 떨어지므로 **성인 30–35 mm, 영아 20–25 mm**가 통상 절충값.
- 배열: 고정 거리 지형도(topography) vs 다거리 중첩 채널의 **DOT**(단층영상).
- 착용형·무광섬유 장비: 배터리, LED가 머리에 직접 닿음, 광섬유 묶음이 없어 가볍고 움직임에 강함, 무선 전송.

### 혈역학 반응과 fMRI 대응
- 신경 활동 → 세동맥 확장 → CBF·CBV 과공급(functional hyperemia) → 산소 공급이 소비보다 커서 **HbO₂ 증가·HbR 감소**.
- 예시 그림: Hitachi ETG-4000(최대 52채널)으로 잰 체커보드 시각 자극(10 블록 평균), Hitachi WOT(16채널)로 잰 전전두 prospective memory 과제.
- 반응은 자극 후 **약 5 s에 정점**, 약 **16 s**에 기저선 복귀(Advantages 절에서는 "약 6 s 정점"으로 씀). 정점·undershoot 지연은 영역·과제·연령에 따라 다르다.
- fMRI BOLD와 HbO₂는 양의 상관, HbR과는 음의 상관.

### 분석법
- 초기: 육안·진폭 역치 → 시행 평균 + 통계 검정 → **SPM 방식 GLM**(시계열 전체 사용, 표본화율 대개 최대 10 Hz를 활용해 평균보다 검정력이 높음) → ICA·PCA·task-related component analysis 같은 데이터 기반 방법 → **MVPA**.
- **behavior-first vs brain-first**: 컴퓨터 과제는 자극 시점을 알고 GLM에 넣는다(behavior-first). 실제 런던 거리에서 prospective memory 과제를 하는 연구처럼 사건 시점을 참가자·외부 세계가 정하면, 비디오 코딩은 시간이 많이 들고 부정확하다. 저자들의 **AIDE(Automatic IDentification of Functional Events)**는 전처리된 fNIRS 데이터의 패턴에서 사건 onset·지속시간을 찾아 행동과 다시 연결한다(brain-first; 자극 시점 사전 지식 불필요).
- **연결성**: 느린 신호(<0.1 Hz) 상관. 10 Hz 표본화는 fMRI보다 심박(약 1 Hz) 같은 고주파의 aliasing 위험이 작다. fNIRS–fMRI 동시 측정으로 검증됐고 영아에게 진정제 없이 쓸 수 있다. seed 기반 상관·coherence, cluster 분석, ICA, dynamic causal modeling.

### 장단점과 다른 영상법 비교 (Table 1·2)
- **장점**: 안전, EEG보다 공간해상도·fMRI보다 시간해상도 우수, 움직임 내성(보행·대화·춤 중에도 측정), HbO₂·HbR 동시 측정, 휴대성, 저비용, 무소음, 장시간 연속 측정, 다중모달 결합, 전기·자기 장비와 호환(인공와우 같은 이식 장치 착용자에게도 무해), 모든 연령·배제 기준 없음.
- **단점**: EEG/MEG보다 시간해상도 낮음, fMRI보다 공간해상도 낮음(2–3 cm), **침투 깊이 1.5–2 cm**(피질만), 구조 영상 불가, **전신 간섭**, 가변 SNR, 머리카락 부위·다채널 설치 시간, 광섬유 고밀도 배열은 무게 때문에 움직임 오류 증가, **분석 표준화 부족**.
- Table 2 수치: fNIRS 표본화 최대 10 Hz, fMRI 1–3 Hz, EEG/MEG >1000 Hz, PET <0.1 Hz. 공간해상도 fNIRS 2–3 cm, EEG/MEG 5–9 cm, PET 4 mm, fMRI는 "0.3 mm voxel"로 인쇄돼 있다(아래 '내부 모순' 참조).
- 전신 혈류 변화는 fMRI·fNIRS 모두의 문제이고 **자유롭게 움직이는 참가자에서 더 두드러질 수 있으며**, 위양성·위음성을 낳는다(Tachtsidis & Scholkmann 리뷰 인용).
- 분석 표준화 부족: 채널 배제·움직임 보정·잡음 제거·추론 방식의 조합에 따라 결과가 달라진다는 선행 연구를 인용한다. **HbO₂**는 진폭·SNR이 높지만 생리 간섭에 더 오염되고, **HbR**은 검정력이 낮지만 전신 변화에 더 강하다. 논문들은 흔히 한 색소만으로 결론을 내리며 어느 쪽을 쓸지 합의가 없다.

### 하드웨어 전망
1. **DOT**: fMRI에 가까운 공간해상도의 3차원 영상. 고밀도·전두부 전체 배열의 무게·인체공학 문제는 미해결.
2. **TD-fNIRS**: 깊이 분해, 경로길이·산란 정량. 비싸고 대부분 실험실 시제품. TD 장비 비용·크기는 지난 20년간 **4자릿수(10⁴배)** 줄었다.
3. **Broadband NIRS**: 수백 파장으로 **cytochrome c oxidase 산화 상태(oxCCO)** 변화를 재 피질 대사를 본다. 대부분 CW 기반, 최근 TD 광대역도 개발. 상용 아님.
- 미래 장비 요건: 휴대성, 쉬운 조작, 다른 장비와 연동, 넓은 적용성, 실시간 시각화, 간단한 분석, 넓은 커버리지, 안전·저가.

### 인지신경과학에서 fNIRS가 필요한 이유 — 생태적 타당도
- HCP(1000명 이상, 1인당 약 4시간), UK Biobank(약 10만 명) 같은 대규모 영상 사업은 개인차 접근으로 실생활 관련성을 보완하지만, 측정이 실제 상황(in situ)에서 이뤄지지 않는다는 비판은 남는다.
- 저자들은 fMRI가 적합한 조건을 10가지 **배제 조건**으로 나열한다: (1) 머리를 포함한 신체 움직임 (2) 직접적 대인 상호작용 (3) 자연스러운 행동 (4) 화면이 아닌 자연 자극 처리 (5) 반응 방식 선택(말 vs 손짓) (6) 환경 안에서의 이동 (7) 조용한 환경 (8) 열린 환경 (9) 누워서 하지 않는 행동 (10) 관찰당한다는 사실에 영향받는 정신 상태. 이 중 하나라도 관련되면 fMRI로는 연구하기 어렵다는 논지다.
- 신경심리학의 자연주의 평가(일상에서 어려움이 드러나는 상황을 모사한 과제)처럼, fNIRS도 일상 수행과 직접 관련된 뇌 체계를 현장에서 잴 수 있다.

### 새 응용 개관
- 건강한 성인과 파킨슨병·경도인지장애 환자에서 자유 보행 중 인지 과제 측정.
- 야외 사용 시 **햇빛 산란광에 의한 검출기 포화** → 차광 모자, 고동적범위 검출기, 산란광만 재는 기준 검출기를 빼는 방식(예: Artinis Brite23·OctaMon).
- **BRIGHT 프로젝트**: 감비아 영아(6–24개월)에서 영양실조·사회환경적 어려움이 신경발달에 미치는 영향. UCL optical topography 12채널. 4–8개월군과 9–13·12–16·18–24개월군 사이에 전측두피질의 청각 사회 자극 특화가 달라졌다(9개월 무렵 변화).

### 자연 상황에서의 인지 — PFC
- fNIRS가 PFC 연구에 맞는 이유 두 가지: 기술적으로 이마에 머리카락이 적고, 더 중요하게는 PFC가 **자발적·자기주도 행동과 열린(ill-structured) 상황**을 다루기 때문.
- 실험자가 반응 공간을 미리 좁히면 PFC가 원래 하던 top-down "반응 공간 조각(sculpting the response space)" 처리가 사라져 **구성 타당도**를 잃는다는 논지. 생태적 타당도는 일반화 가능성과 대표성으로 나눠 설명한다.
- 사례: 실제 고속도로(비공개 구간)에서 주차·가속·감속·정속·U턴 중 PFC를 쟀더니, 감독주의체계(supervisory attentional system)의 gateway 가설 예측대로 U턴 중 **rostral PFC(BA 10)** 활성이 주차보다 컸다. 실제 사과 깎기가 모의 과제보다 PFC 활성이 높았다.
- 새 개념 문제: 자기주도 행동은 정신 사건의 시점을 정하기 어렵다. 결과에 time-lock한 평균에서 가장 이른 차이 시점을 찾는 접근(EEG readiness potential, lateralized readiness potential, 최근 fMRI 응용).
- fNIRS의 해결책: fMRI보다 좋은 시간해상도, 장시간 측정 가능(런던 거리 연구에서 **최대 1.5시간** 착용, 헤드셋 700 g + 허리 처리장치 650 g), 무소음·무구속, AIDE로 자극과 무관한 사고(stimulus-independent thought) 탐색. 저자들은 **MRI 스캐너 안에서 우리는 정말 쉬고 있는가**라는 질문을 던지며 resting-state 측정에도 fNIRS가 유용할 수 있다고 본다.

### 사회신경과학과 hyperscanning
- 단일 참가자: 얼굴·정서 지각, theory of mind; 영아와 엄마가 서로 웃는 영상을 볼 때 PFC 양성 반응; 정서적 촉각; 모방 과제(곡선형 비정상 동작을 볼 때 우측 하두정피질 활성 증가, fMRI 결과 재현); fNIRS를 biofeedback으로 쓰는 사회적 가상 캐릭터.
- 발달·장애: 신체 지각, 직시 응시, 말소리 반응. **자폐 위험 4개월 영아**에서 사회 자극 반응 차이(조기 진단 가능성), 자폐 성인의 모방·얼굴 보기 차이, 감비아 농촌 영양실조 영아 추적.
- **Hyperscanning**: fMRI 연결(스캐너 체인, 순차 스캔)은 대면 실시간 상호작용을 담지 못한다. fNIRS hyperscanning 첫 연구는 **2012년** 컴퓨터 협동 게임 중 두 사람 전두피질 측정. 뇌간 동기화는 주로 **wavelet coherence**(기능적 hyperconnectivity) 또는 **Granger causality**(유효 hyperconnectivity)로 정량하고, 참가자·시간창을 섞은 **pseudo-interaction**과 비교하는 것이 핵심 통계 기준이다.
- 저자들의 경고: 이 기준도 **공통 입력**에 대한 두 사람의 반응이나 **심박·호흡 같은 생리 신호 동기화**가 만든 가짜 동기화를 완전히 배제하지 못한다. 원인을 분리하는 새 분석법 개발이 향후 과제.
- 사례: 노래, 협동 손 게임, 속임수 카드 게임, 모방. **3인 대화**에서 한 명이 리더 역할을 하며 리더의 측두두정접합(TPJ)이 추종자들과 더 동기화(추종자끼리보다). 3인 설계는 세 명이 같은 자극에 노출돼 공통 입력 문제를 일부 극복한다. 4인 hyperscanning 시도도 있다.
- **눈맞춤 연구(Hirsch 그룹)**: 실제 눈맞춤 vs 사진 얼굴 응시. Shimadzu LABNIRS로 두 사람을 동시 측정하고 시선추적·음성 녹음·Kinect 얼굴 분류·연속 주관 평정 다이얼을 동기화. 실제 눈맞춤에서 좌측 측두–두정 복합체(SMG, STG, MTG, subcentral area, 좌측 전운동피질)의 뇌간 coherence가 사진 조건보다 컸고(P < 0.001), 짝을 계산상 뒤섞으면 사라졌다. **subcentral gyrus(BA 43)**가 실제 눈맞춤에서만 선택적으로 활성화되고 얼굴·언어·감각운동·실행 체계와 기능적으로 연결됐다.
- 전망: second-person neuroscience와 interactive brain hypothesis 검증의 핵심 도구.

### 미래 (결론)
- HbO₂–HbR 관계의 영역·과제별 역학은 아직 거의 연구되지 않았고 근본적 발견이 있을 수 있다.
- EEG·fMRI, **심박·혈압·호흡 같은 전신 측정**, 시선추적·동작 포착·비디오 같은 행동 기록과 쉽게 결합해 "360°" 뇌–몸 관점을 얻을 수 있다(불안·스트레스, 정서–인지 경계 연구).
- fNIRS는 초기 fMRI처럼 물리·공학 쪽이 질문과 독립적으로 방법을 개척하는 단계에 있으며, 이제 인지과학자와 물리학자의 협업이 일상화되는 분기점이라고 본다. 분석 소프트웨어·실험 설계 표준이 이미 있어 fMRI보다 빨리 성장할 것으로 전망.

### 내부 모순·주의할 점
- **HRF 정점 시간**: "약 5 s 후 정점"(혈역학 반응 절)과 "대개 약 6 s 후 정점"(장단점 절)이 다르게 쓰였다.
- **눈맞춤 hyperscanning 채널 수**: 본문은 LABNIRS **134채널**(두 사람에게 반씩)이라 하고, Figure 9 설명은 **84채널**이라고 쓴다.
- **침투 깊이**: 물리 원리 절은 빛이 "수 cm" 침투한다고 하고, Table 1은 침투 깊이를 **1.5–2 cm**로 든다(빛의 확산 거리와 피질 민감 깊이를 구분하지 않은 표현으로 보인다).
- **Table 2의 fMRI 공간해상도 "0.3 mm voxels"**: 통상적 fMRI 해상도와 맞지 않아 인쇄 오류(3 mm 등)일 가능성이 있다. 같은 표의 EEG/MEG 공간해상도 5–9 cm도 출처 없이 제시된다.
- "모든 참가자 적격(배제 기준 없음)"이라는 장점 서술은, 다른 문헌이 보고하는 머리카락·피부 특성에 따른 신호 품질 차이와 긴장 관계가 있다([[yucel-2021-best-practices-for-fnirs]] §3.1).
- 전신 생리 혼입은 한 문단으로만 다루고 short-separation 회귀 같은 구체적 처방은 없다. 자연 상황(보행·대화)일수록 혼입이 커진다고 스스로 인정하므로, 이 리뷰의 낙관적 전망은 방법론 논문들과 함께 읽어야 한다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 리뷰는 hub의 "왜 fNIRS인가(생태적 타당도)" 축의 기본 문헌.
- [[naseer-2015-fnirs-based-brain-computer-interfaces]] — 같은 배치의 BCI 리뷰. 이 리뷰가 한 줄로만 언급한 BCI 응용을 자세히 다룬다.
- [[yucel-2021-best-practices-for-fnirs]] — 이 리뷰가 "분석 표준화 부족"이라고 지적한 문제에 대한 Society for fNIRS의 후속 답(보고 체크리스트).
- [[yucel-2025-fnirs-reproducibility-varies-with]] — "파이프라인 선택이 결과를 바꾼다"는 이 리뷰의 경고를 38팀 비교로 실증.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 이 리뷰 결론의 "360° 뇌–몸 관점"(전신 측정 결합)을 SPA-fNIRS로 정식화. 같은 UCL·Zurich 계열(Tachtsidis·Scholkmann).
- [[zhou-2026-addressing-arbitrary-choices-of-frequency]] — 이 리뷰가 hyperscanning의 미해결 과제로 든 "가짜 동기화(공통 입력·생리 동기화) 분리"와 wavelet coherence 주파수 대역 선택 문제를 직접 다룬 후속 방법론 연구.
- [[yu-2025-neural-processing-of-childrens-theory]] — 이 리뷰가 사회신경과학 응용으로 든 fNIRS theory of mind 연구의 자연주의(이야기 듣기) 사례.
- [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]] — 이 리뷰가 장점으로 든 "인공와우 같은 이식 장치 착용자에게도 사용 가능"의 실제 응용.
- [[concept-cue-reactivity]] — 실제 음식 환경에서 cue 반응을 잴 때 이 리뷰의 brain-first(AIDE) 접근과 PFC 생태적 타당도 논지가 걸린다.
- [[concept-prefrontal-cortex-feeding]] — 이 리뷰가 fNIRS의 주 표적으로 든 PFC를 섭식 맥락에서 다루는 hub.
- [[hakim-2023-quantification-of-inter-brain-coupling]] — 같은 UCL 그룹(Pinti 공저)의 hyperscanning IBC 계산법 리뷰(215편, 27종). 이 리뷰의 hyperscanning 절을 방법론 쪽으로 확장.
- [[jiang-2012-neural-synchronization-during-face-to-face]] — 대면 대화 fNIRS hyperscanning(10쌍, 좌측 IFC WTC). pseudo-interaction(무작위 재짝짓기) 대조를 쓴 초기 사례.
- [[scholkmann-2014-a-review-on-continuous-wave]] — 6년 앞선 CW 장비·방법 리뷰. 3 cm 채널 흡수 에너지의 약 76%가 두피, 회백질은 약 3%라는 수치와 신호 성분 6분류(SC1–SC6).
- [[huppert-2006-a-temporal-comparison-of-bold]] — ⚠️ HbR이 BOLD와 가장 닮았다(R = 0.98 vs HbO 0.71). 침투 깊이를 0.5–2 cm로 적어 이 리뷰의 1.5–2 cm와 다르다.
