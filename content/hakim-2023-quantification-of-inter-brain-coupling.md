---
title: "Quantification of inter-brain coupling: a review of current methods used in haemodynamic and electrophysiological hyperscanning studies (Hakim 2023)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2023 Neuroimage. Quantification of inter-brain coupling- A review of current methods used in haemodynamic and electrophysiological hyperscanning studies.pdf"
authors: [U Hakim, S De Felice, P Pinti, X Zhang, JA Noah, Y Ono, P.W. Burgess, A Hamilton, J Hirsch, I Tachtsidis]
year: 2023
journal: "NeuroImage 280, 120354 (2023), Review, open access (CC BY-NC-ND). DOI: 10.1016/j.neuroimage.2023.120354"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **hyperscanning 215편(2000–2022, PRISMA)에서 뇌간 결합(inter-brain coupling, IBC)을 계산한 방법 27종을 정리한 방법론 리뷰.** 가장 흔한 조합은 **[[concept-fnirs|fNIRS]] + wavelet transform coherence(WTC)**다(fNIRS 119편 중 89편). 저자들(UCL Tachtsidis·Hamilton, Yale Hirsch 그룹)의 핵심 경고는 세 가지다: (1) 지표마다 "결합"의 뜻이 다르다(WTC는 공통 주파수의 세기, PLV는 위상 고정). (2) **주파수 대역을 육안이나 과제 vs 휴식 검정으로 고르면 double-dipping**이다 — 독립 근거나 사전 등록으로 정하라. (3) IBC가 늘었다는 사실만으로는 상호작용의 내용을 알 수 없으니 **행동(시선·동작)과 생리 신호를 함께 기록해 다변량으로 분석**하라.
> - **함께 먹기·부모–아이 급식 연구에 주는 지침**: 지표를 가설에 맞춰 고르고 그 이유를 쓴다. 대역은 사전 등록한다. 한입·씹기·시선 시점을 영상·동작 추적으로 기록해 **cross-brain GLM**에 행동 regressor로 넣는 방식(Cañigueral 2021 사례)이 "같이 먹어서 생긴 뇌 반응"과 "같은 행동을 해서 생긴 신호"를 나누는 데 유리하다(위키 해석). 심박·호흡·혈압도 함께 잰다([[scholkmann-2022-systemic-physiology-augmented-functional]]).

# Quantification of inter-brain coupling: a review of current methods used in haemodynamic and electrophysiological hyperscanning studies

- **저널/연도**: NeuroImage 280, 120354 (2023). 2023-07-08 접수, 08-28 수락, 09-04 온라인. Review.
- **소속**: UCL 의공학·인지신경과학, Cambridge, Birkbeck, Yale 정신의학·신경과학, Meiji University. 교신 U Hakim. 이해관계: I Tachtsidis는 MetaboLight LTD 창업자·CEO(본 연구와 무관하다고 밝힘).

## 한 줄 요약
PubMed·Scopus에서 "hyperscanning" 또는 "two person neuroscience" × fNIRS/EEG/fMRI/MEG로 찾은 2000–2022년 원저 **215편**(fNIRS 119, EEG 71, fMRI 23, MEG 2)을 검토해, IBC 계산법 **27종**을 상관·회귀·coherence·위상 동기·인과의 5범주로 묶고 각 방법의 근거, 수학적 가정(선형성·대칭성·이변량/다변량), 모달리티별 적합성을 정리했다. fMRI는 상관, EEG는 위상 동기(PLV 20편), fNIRS는 coherence(WTC 91편 중 90편이 fNIRS)를 선호했다. fNIRS 연구 107편의 분석 대역은 평균 최소 0.067 Hz(SD 0.135)·평균 최대 0.3808 Hz(SD 0.6903)로 제각각이었고, 저자들은 대역 선택의 double-dipping을 피하고 행동·생리 자료를 통합한 다변량 방법과 공통 파이프라인이 필요하다고 결론짓는다.

## 핵심 내용

### 배경과 정의
- **hyperscanning** = 둘 이상의 참가자 뇌를 **동시에** 측정하면서 참가자들이 어떤 식으로든 정보를 주고받는 실험(컴퓨터 매개 상호작용 포함). 같은 영화를 따로따로 스캔해 비교하는 **순차 측정**(intersubject correlation, "neural alignment")은 같은 경험에 대한 반응 유사성만 알려 줄 뿐, 실시간 상호작용의 동역학은 담지 못한다 → 이 리뷰에서 제외.
- IBC의 인지적 해석은 아직 논쟁 중이다: 결합(coupling; Hasson & Frith 2016), 공유 환경에 대한 반응(Holroyd 2022), 상호 예측(Hamilton 2021). 사회적 연결감·조율의 바이오마커라는 주장(Hoehl 2021 등)은 아직 뒷받침되지 않았다고 본다.
- 기존 hyperscanning 리뷰 19편은 주로 결과 해석에 집중했고, 방법을 다룬 두 편(Czeszumski 2020, Tsoi 2022)은 범주 수준이거나 fMRI만 다뤘다. 이 리뷰는 **모든 모달리티의 모든 IBC 계산법을 개별적으로** 다룬다.

### 방법 (PRISMA)
- 검색: PubMed `(hyperscanning OR two person neuroscience)[Title/Abstract] AND (fmri OR eeg OR fNIRS OR MEG OR nirs)`, Scopus 동등 검색. 2000년(Montague 2002 2년 전)–2022년 말, 영어 학술지 논문.
- 흐름: 659건 → 중복 제거 354건 → 리뷰·학회 발표·비영어 등 116건 제외 → PICOS 제목·초록 선별 37건 제외(P 11, C 4, O 22) → 전문 선별 5건 제외(P 1, O 4) → 리뷰 논문에서 19편 추가 → **215편**.
- PICOS: 동시 측정 중 상호작용하는 참가자, 모든 기능 영상 모달리티, 두 명 이상, 뇌간 동역학 분석, 표준 인지신경과학 프로토콜. 임상 집단은 제한하지 않았다.
- 분류 틀: Ayrolles 2021의 Python hyperscanning toolbox 범주에 'Regression'을 추가한 **5범주**(상관, 회귀, coherence, 위상 동기, 인과).

### 분야 요약 통계
- 출판 수는 2014년 이후 매년 늘어 **2022년 46편**으로 최다. **2015년 이후 fNIRS가 가장 많이 쓰인 모달리티**.
- 대상: 성인 83%, 성인–영아(부모–자녀) 8%, 영아–영아 또는 성인–청소년 4%, 연령 미기술 5%. 72%가 정형 발달 집단(26%는 의학적 상태 미기술).

### 모달리티별 신호 특성 (Table 3)
| 모달리티 | 직접/간접 | 생물학적 대상 | 물리량 | 리뷰 수치 |
|---|---|---|---|---|
| fNIRS | 간접 | 혈역학 반응 | 광학 | 광원–검출기 보통 3 cm, 피질 표면(두피에서 **약 1.5 cm**)까지만, cm 단위 해상도, 샘플링 보통 **약 10 Hz** |
| EEG | 직접 | 시냅스후 전위 | 전기 | 전극 간격 2–3 cm지만 체적 전도로 국소화 5–15 cm, 1 kHz 이상 |
| fMRI | 간접 | 혈역학 반응 | 자기 | 약 3 mm voxel, TR 약 2 s(일부 2.5 s) |
| MEG | 직접 | 시냅스후 전위 | 자기 | 체적 전도 영향 없음, 역문제로 국소화 |
- **fNIRS 신호의 주파수 성분**(Pinti 2019 인용): 과제 유발 신경 성분 **약 0.025 Hz**(자극 제시 빈도에 따라 다름), **Mayer wave 약 0.09 Hz**, **호흡 약 0.25 Hz**, **심박 약 1.3 Hz**. 반복 블록의 빈도가 이 생리 성분과 겹치지 않게 설계하라고 권한다. 주변광·머리카락 간섭도 언급.
- fMRI hyperscanning은 두 사람을 다른 방의 스캐너에 눕혀 컴퓨터로 연결하므로 자연스러운 상호작용과 거리가 멀다고 평가한다.

### 분석 주파수 대역의 실태
- EEG 71편: delta 13, theta 39, alpha 43, beta 37, gamma 23, 기타 범위 22(39편은 여러 대역).
- fMRI 23편: 5편은 범위(0.0025–0.02, 0.008–0.009, 0.008–0.45, 0.01–0.8, 0.645–1 Hz), 17편은 단일 주파수(0.5 Hz가 7편으로 최다).
- **fNIRS 119편**: 12편은 대역 정보 없음. 나머지 107편은 모두 범위를 분석했고 **평균 최소 0.067 Hz(SD 0.135), 평균 최대 0.3808 Hz(SD 0.6903)**.

### 27가지 IBC 지표 (Table 7 요약)
- **상관(7종 + 미기술)**: Pearson(18편), cross-correlation(8; 지연을 둔 비대칭), partial correlation(12), Spearman(4), beta series correlation(2), dynamic time warping(1), amplitude envelope correlation(1). 4편은 어떤 상관인지 밝히지 않았다. Pearson은 선형·대칭·이변량이며, 입력 간 독립성이 깨지면(자기상관) 값이 부풀려진다.
- **회귀(GLM 계열)**: GLM classification(Anders 2011, fMRI), **cross-brain GLM**(상대의 뇌 신호를 predictor로; 시간 지연을 넣어 선도–추종 관계 평가 — Pinti 2021 등; 과제 시점 regressor 추가 — Liu 2017; 시선·얼굴 움직임과 상대 뇌 신호를 함께 넣은 다변량 GLM — Cañigueral 2021), PPI(Koide & Shimada 2018, 상대의 최대 활성 채널을 seed로). 혈역학 모달리티에 적합(canonical HRF 존재).
- **coherence**: 모두 magnitude squared coherence(MSC) 기반. Fourier coherence(7편; EEG 4, fMRI 2, MEG 1, 정상성 가정), **WTC(91편; EEG 1, 나머지 fNIRS)**, total interdependence, imaginary coherence(1, EEG, 0 위상 공통 잡음 제거), partial wavelet coherence(Zhou 2021, fNIRS 자기상관 통제·시간 지연 coherence 포함 → 비대칭), mutual coherence(Goelman, 방향성).
  - **WTC의 성질**: 시간–주파수 영역, 비정상 신호에 적합. 위상이 아니라 **공통 주파수의 세기(power)**에 민감해 위상이 어긋난 관계도 잡는다. 선형·대칭·이변량. 대응 위치끼리 계산하므로 공간해상도가 높을수록 의미가 있다. 아티팩트·전신 변화가 공통 주파수 세기로 들어가면 결합으로 오인된다. wavelet 함수가 원 신호를 잘 표현해야 한다(Zhang 2020).
- **위상 동기**: PLV(20편, EEG만), interbrain phase coherence/phase locking index, integrative coupling index, phase synchronization index, circular correlation, bispectral analysis, weighted phase lag index. 대부분 단일 뇌 EEG의 체적 전도 문제를 풀려고 만든 방법인데, **두 뇌 사이에는 체적 전도가 없으므로** 그 중 하나를 고르는 근거가 불분명하다고 지적한다. 같은 방법이 다른 이름으로 불리는 문제도 있다(IPC = PLI 등).
- **인과**: Granger·conditional Granger, multivariate Granger, partial directed coherence, phase slope index. 과거 시점을 많이 쓰므로 시간해상도가 높은 모달리티에 유리하다.

### 저자 주장 (Discussion·Conclusion)
- 방법 선호는 모달리티의 시간·공간 해상도를 따른다: 시간해상도가 높으면 주파수/위상 기반, 공간해상도가 높으면 회귀 기반.
- **지표 선택의 근거를 명시하라.** WTC(공통 주파수 세기)와 PLV(위상 고정)는 서로 다른 것을 잰다. 두 신호는 공통 주파수 세기가 높으면서 위상 고정은 아닐 수 있고, 그 반대도 가능하다.
- 대부분의 방법이 단일 뇌 기능 연결성에서 왔기 때문에 "두 뇌 사이의 간극이 어떻게 이어지는가"라는 질문을 건너뛴다. **IBC 증가 자체는 상호작용이 있었다는 것(대개 과제에 이미 내재된 사실) 이상을 말해 주지 않는다.** 행동 조율이 hyperscanning 효과를 만든다는 관점(Hamilton 2021)에서 시선 추적·동작 포착 같은 다중 모달 자료와 다변량 방법이 필요하다. 사례: Guglielmini 2022(눈맞춤 → 심박·호흡·피부전도·혈압 → fNIRS의 뇌–뇌·몸–몸·뇌–몸 WTC), Cañigueral 2021(시선·얼굴 움직임 + 뇌 신호 GLM).
- 다중 모달 통합 측면에서 fNIRS·EEG가 MR 호환 장비가 필요 없어 유리하고, fNIRS는 전기적 간섭에 강해 EEG보다 낫다.
- **fNIRS WTC의 대역 선택**: 혈역학 신호에서 주파수의 의미는 EEG 대역만큼 분명하지 않다(과제 동역학이 신호 주파수를 정할 수 있음). 실제 선택 방식은 육안(Li 2020 등), 과제 빈도(Osaka 2015 등), 선행 연구(Reindl 2018), 실제 vs 순열 쌍의 전 주파수 유의성(Zhao 2021 등), 과제 vs 휴식 paired t(Liu 2019 등)로 갈린다. **육안·과제 vs 휴식 검정은 차이를 먼저 찾고 분석하는 방식이라 double-dipping 위험이 크다(Kriegeskorte 2009)** → 독립 출처에서 대역을 정하거나 사전 등록하고, 기전적 정당화를 쓰라.
- 일관된 fNIRS hyperscanning 파이프라인이 없다. 부모–자녀 WTC 파이프라인(Nguyen 2021), WTC 수학적 모범 사례(Zhang 2020), EEG toolbox(Ayrolles 2021)·PLV 발달 파이프라인(Kayhan 2022)이 있지만 "질문에 맞는 지표를 고르는 일반 파이프라인"은 아직 없다.
- 장비가 휴대·착용형이 되면서 실험실 밖 자연 상황 hyperscanning이 늘고, 그에 맞는 분석법 개발이 필요하다.

### 한계·내부 불일치 (위키 메모)
- **WTC 편수 불일치**: 초록은 "fNIRS 119편 중 89편이 WTC", 본문 5.3.2절과 Table 7은 "91편(EEG 1, 나머지 fNIRS)" → fNIRS WTC는 90편. 집계 시점이나 기준 차이로 보이나 원문에 설명이 없다.
- Total interdependence는 본문에 "EEG 2편"(Dikker 2017, Chabin 2022)이라 쓰고 Table 7에는 3으로 보인다(표 추출 정렬 문제일 수 있음).
- Table 7의 총 편수는 187편(미기술 상관 5편 제외)으로, 215편과 다르다(한 연구가 여러 방법을 쓰거나 방법이 분류되지 않은 경우가 섞인 것으로 보이나 설명 없음).
- 방법을 "정리"할 뿐 실제 데이터로 지표 간 결과를 비교하지는 않았다. 어느 지표가 더 타당한지에 대한 실증은 없다.
- fNIRS 자료를 HbO/HbR 구분 없이 "fNIRS 데이터"로 다뤘다(저자 명시: 범위 밖).
- 검색어가 "hyperscanning"·"two person neuroscience"로 한정돼 다른 용어(dyadic, inter-brain synchrony 등)만 쓴 연구는 누락됐을 수 있다.

### 위키 내 다른 주장과의 관계
- ⚠️ **주파수 대역 선택 — [[zhou-2026-addressing-arbitrary-choices-of-frequency]]와의 관계**: 두 리뷰 모두 fNIRS hyperscanning의 대역 선택이 임의적이라고 진단한다. 그러나 (a) 표본이 다르다: 이 리뷰는 2022년까지 fNIRS hyperscanning 전체 119편(평균 범위 0.067–0.381 Hz), Zhou는 2024년 11월까지 협력·조정 과제 96편(FOI 평균 0.14 Hz, 평균 폭 0.16 Hz). (b) 처방이 긴장한다: 이 리뷰는 **데이터에서 대역을 찾는 방식 자체를 double-dipping 위험으로 보고 독립 출처·사전 등록**을 권하는데, Zhou의 제안(long 채널 IBC − short 채널 IBC가 유의한 bin을 FOI로)도 **같은 데이터로 대역을 고르는** 데이터 기반 선택이다. Zhou 방법은 과제 효과가 아니라 long vs short 차이로 고르므로 이후의 조건 비교와는 부분적으로 독립이지만, 같은 자료를 두 번 쓰는 구조는 남는다(위키 해석). (c) 생리 대역 기준값도 조금 다르다: 이 리뷰는 Mayer 약 0.09 Hz·호흡 약 0.25 Hz·심박 약 1.3 Hz, Zhou는 Mayer 약 0.1 Hz·RSA 0.12–0.45 Hz·심박 1–2 Hz.
- ⚠️ **fNIRS 침투 깊이**: 이 리뷰는 "두피에서 약 1.5 cm", [[pinti-2020-the-present-and-future-use]]는 1.5–2 cm, Kelly 2026 서론은 "약 3–4 cm"([[kelly-2026-evaluating-the-reliability-of-functional]]), [[pena-2003-sounds-and-silence-an-optical]]은 "두피 아래 2–3 cm"를 잰다고 쓴다. [[overview-fnirs-methodology]] §8의 침투 깊이 충돌 항목에 추가했다.
- **pseudo-pair**: [[pinti-2020-the-present-and-future-use]](같은 공저자 Pinti)가 핵심 기준으로 든 pseudo-interaction 비교를, 이 리뷰는 대역 선택 방식 중 하나("실제 vs 순열 쌍")로도 언급한다. [[jiang-2012-neural-synchronization-during-face-to-face]]는 무작위 재짝짓기를 검증으로 썼다.
- **생리 혼입**: 이 리뷰의 "fNIRS 분석 시 생리 모니터링 권장"은 [[tachtsidis-2016-false-positives-and-false]](같은 공저자 Tachtsidis), [[scholkmann-2022-systemic-physiology-augmented-functional]]과 같은 노선이다. 다만 short-separation 채널 회귀는 이 리뷰에서 구체적으로 다루지 않는다.

## 관련 페이지
- [[zhou-2026-addressing-arbitrary-choices-of-frequency]] — fNIRS hyperscanning 대역 선택 문제의 후속 리뷰·방법 제안. 이 리뷰의 "독립 출처·사전 등록" 처방과 긴장한다(위 ⚠️).
- [[jiang-2012-neural-synchronization-during-face-to-face]] — 이 리뷰가 지배적 조합으로 꼽은 fNIRS + WTC 대면 대화 hyperscanning의 초기 사례.
- [[pinti-2020-the-present-and-future-use]] — 같은 UCL 그룹의 fNIRS 전망 리뷰. hyperscanning과 pseudo-interaction 기준.
- [[tachtsidis-2016-false-positives-and-false]] — 같은 공저자(Tachtsidis)의 생리 혼입 틀. WTC에 생리 공통 주파수가 섞이는 문제의 근거.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 뇌–몸 결합까지 함께 재는 SPA-fNIRS. 이 리뷰가 권한 다중 모달 통합의 fNIRS 버전.
- [[concept-joint-brain-behaviour-modelling]] — 뇌 신호와 행동을 함께 모델링하는 개념. 이 리뷰의 "행동 자료를 다변량으로 통합하라"는 결론과 연결.
- [[santosa-2018-the-nirs-brain-analyzir]] — hyperscanning 분석을 지원하는 MATLAB 도구.
- [[concept-fnirs]] — fNIRS 허브. hyperscanning에서 fNIRS가 2015년 이후 최다 모달리티라는 근거.
- [[overview-fnirs-methodology]] — 방법론 지도 §5·§7·§8·§9.
- [[zinos-2024-spatial-correspondence-of-cortical-activity]], [[pena-2003-sounds-and-silence-an-optical]] — 같은 배치로 들어온 fNIRS 논문.
