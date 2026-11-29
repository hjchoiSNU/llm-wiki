---
title: "Motion artifacts in fNIRS: comparison of motion correction techniques applied to real cognitive data (Brigadoi 2014)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/nihms-473905.pdf"
authors: [Sabrina Brigadoi, Lisa Ceccherini, Simone Cutini, Fabio Scarpa, Pietro Scatturin, Juliette Selb, Louis Gagnon, David A. Boas, Robert J. Cooper]
year: 2014
journal: "NeuroImage 85(Pt 1), 2014-01-15. DOI: 10.1016/j.neuroimage.2013.04.082 (NIH author manuscript, PMC 2015-01-15)"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 섭식 [[concept-fnirs|fNIRS]] 실험에서 가장 걱정할 아티팩트가 바로 이 논문의 대상이다: **소리 내어 말할 때의 턱 움직임**이 만든, 자극 직후 1–2초에 몰리고 HRF와 크기·주파수가 비슷한 **과제 연동(task-correlated) 저주파 아티팩트**. 씹기·삼키기·맛보기 과제는 같은 성질의 아티팩트를 낼 가능성이 크다(원문은 섭식을 다루지 않음 — 위키 해석). 여기서 **wavelet filtering이 AUC0–2를 93% 사례에서 줄이고 시행을 100% 살려 가장 좋았고**, 탐지에 의존하는 spline은 이런 아티팩트를 못 잡아 거의 효과가 없었으며, 시행 배제는 평균 약 40%의 시행을 버렸다. 실무 처방: 턱·얼굴 움직임이 있는 과제는 (1) 시행 배제 대신 wavelet 계열 보정, (2) PCA는 분산 비율을 자료에 맞게 낮추거나 쓰지 않기, (3) 보정법을 자료마다 within/between-subject SD·남은 시행 수로 객관 비교.

# Motion artifacts in functional near-infrared spectroscopy: a comparison of motion correction techniques applied to real cognitive data

- **저널/연도**: NeuroImage 85(0 1), 2014-01-15. 원본 파일은 NIH Public Access author manuscript(PMC 2015-01-15 공개). © 2013 Elsevier.
- **소속**: University of Padova(발달심리·일반심리), MGH Martinos Center(Boas lab), UCL Biomedical Optics Research Laboratory. 교신 Sabrina Brigadoi. NIH P41-RR14075 지원.
- [[cooper-2012-a-systematic-comparison-of]]의 후속: 같은 그룹(Selb·Gagnon·Boas·Cooper)이 시뮬레이션 결론을 **실제 인지 과제 자료**에서 재검증.

## 한 줄 요약
건강한 대학생 18명이 단어 색을 **소리 내어 말하는** 과제(160시행)를 하는 동안 frequency-domain NIRS로 전두·전운동 영역을 쟀다. 발화 턱 움직임이 만든 HRF 연동 저진폭 아티팩트에 대해 보정법 5개(spline, PCA 80%/97%, wavelet, Kalman, CBSI)를 "보정 안 함"·"시행 배제"와 비교했다. 참 HRF를 모르므로 **생리적 HRF 모양에 근거한 지표 5개**를 새로 정의했고, **wavelet이 거의 모든 지표에서 최고**(AUC0–2를 93%에서 감소, within/between-subject SD를 100%에서 감소, 시행 전부 회수)였다.

## 핵심 내용

### 배경
- 움직임 아티팩트는 **spike, baseline shift, 저주파 변동** 세 유형으로 나뉘고, 고립된 사건일 수도 HRF와 시간상 상관될 수도 있다. 머리뿐 아니라 **눈썹·턱 움직임**도 아티팩트를 만든다. 따라서 최적 보정법은 자료에 따라 다를 것이다.
- 시행 배제는 아티팩트가 적고 시행이 많을 때만 적합하다. 영아·환자·아동처럼 시행 수가 제한된 집단에서는 비현실적이다.
- [[cooper-2012-a-systematic-comparison-of]]은 실제 resting-state 아티팩트 + 합성 HRF로 MSE·R²를 계산했지만, 대부분의 검증은 **무작위로 생기는 고주파 spike**에 대한 것이었다. 정상 혈역학 신호와 닮은 아티팩트를 분리하는 능력은 평가된 적이 없다.

### 자료
- University of Padova 학생 **22명**(남 10, 평균 25.54 ± 3.14세) 참여 → 과제 수행 불가 1명, 모든 채널 SNR 불량 3명(머리숱이 많은 탓으로 추정) 제외 → **18명** 분석.
- 과제: 색 단어가 아닌 단어의 **글자 색을 소리 내어 말하기**(color-naming). 4 조건 × 40시행 = **160시행**(80시행 2세트). 단어는 발화 시작까지(~850 ms) 제시, ISI 10·11·12 s. 어두운 방, 화면 거리 약 60 cm.
- 장비: **frequency-domain** ISS Imagent, 레이저 다이오드 32개(690 nm·830 nm 각 16), PMT 검출기 4개. 검출기마다 source 5개를 3 cm 간격으로 배치 → 파장당 **20채널**(반구당 10), 전두·전운동 영역. 샘플링 약 **7.8 Hz**.
- 아티팩트 성질: 입을 열고 닫을 때 optode가 밀려 **자극 후 첫 1–2초**에 나타나고, spike보다 느리며 HRF와 상관되고 크기가 피질 반응과 비슷해 **탐지가 어렵다**. 모든 참가자·채널에 있지 않았고(머리숱이 적어 홀더가 단단히 고정된 사람은 덜함) **채널 특이적**이어서 가장 앞쪽 채널에 흔했다 → 채널별 방법이 다채널 방법보다 유리할 것으로 예상.

### 보정법
- **Spline**(Scholkmann 2010): 채널별, 탐지된 구간에만 적용(`hmrMotionArtifactByChannel`). p = 0.99. 단점은 신뢰할 만한 탐지에 의존한다는 것, 장점은 baseline shift 제거.
- **PCA**(Zhang 2005): N = 40 측정. Cooper 2012 최적값 **97%** 제거는 아티팩트가 반응보다 훨씬 큰 자료에서 나온 값이라, 이 자료에서는 반응까지 지울 우려 → **PCA_97과 보수적인 PCA_80** 두 가지로 실행.
- **Wavelet**(Molavi & Dumont 2012): 채널별, Daubechies 5(db5), 분해 수준 L은 시계열 길이로 결정, α = 0.1.
- **Kalman**(Izzetoglu 2010): 채널별, AR 차수 M = 4(더 높으면 불안정), 1 Hz 이하 대역을 모형화하려 다운샘플. 측정 잡음 공분산 = 전체 분산, 과정 잡음 = 움직임 없는 구간 분산.
- **CBSI**(Cui 2010): 채널별, 활성 중에는 HbO·HbR이 음의 상관(≈ −1)이고 아티팩트 중에는 양의 상관이 된다는 가정. HbR을 HbO의 음의 상수배로 복원한다.

### 처리 파이프라인(Homer2)
- 광강도 → OD → 광강도 매우 낮은 채널 제거(`enPruneChannels`) → 오답 시행 제거 → `hmrMotionArtifact` 탐지(**AMPThresh = 0.4, SDThresh = 50, tMotion = 1, tMask = 1**; 잡음 많은 자료와 적은 자료 사이 절충).
- 경로 8개: 보정 6개(PCA_80, PCA_97, spline, wavelet, Kalman, CBSI) + 시행 배제 + 보정 안 함.
- 보정 경로는 보정 후 **탐지를 다시 돌려 여전히 오염된 시행은 배제**(Cooper 2012와 다른 점). 이어 3차 Butterworth 0.01–0.5 Hz → mBLL → 조건별 block average. CBSI는 농도 단위에서 작동하므로 필터·변환 후 적용.

### 지표(참 HRF를 모르므로 생리적 타당성 기반)
1. **AUC0–2**: 자극 후 0–2 s 평균 HRF 아래 면적. 혈류 증가는 1–2 s 뒤에 나타나므로 작을수록 아티팩트가 잘 제거된 것.
2. **AUC ratio** = AUC2–4 / AUC0–2: HRF가 2–4 s에 최대에 이른다는 가정. 클수록 좋음.
3. **within-subject SD**: 단일시행 반응 SD의 평균(시행 간 변동이 주로 아티팩트에서 온다고 가정). 값 1440개(18명 × 20채널 × 4조건).
4. **between-subject SD**: 채널·조건별 참가자 간 SD. 값 80개.
5. **평균에 들어간 시행 수**: 값 72개(18명 × 4조건).
- 통계: 참가자별로 채널·조건을 평균한 값으로 반복측정 ANOVA(기법 주효과 모든 지표 p < .01) → 양측 paired t-test.

### 결과
- HbO와 HbR 결과 패턴은 일관됐다.
- **시행 배제 vs 보정 안 함**: 시행의 **약 40%**가 배제됐다(참가자에 따라 0개부터 거의 전부까지). AUC0–2는 약 1/3 사례에서 감소, 약 1/3에서 증가, 나머지 1/3은 아티팩트 미탐지로 동일 → 유의차 없음(HbO p = .475, HbR p = .358). AUC ratio도 유의차 없음(HbO p = .487, HbR p = .072). between-subject SD는 배제가 더 나빴고(HbO 65%, HbR 60% 사례에서 증가), within-subject SD는 배제가 유의하게 좋았다(p < .05) — 시행을 많이 버린 사례가 이 지표에 덜 반영되기 때문.
- **AUC0–2**: **wavelet이 가장 효과적**(이미 낮은 경우 7%에서 약간 악화). 보정 안 함 대비 감소 비율: **Kalman 83%·CBSI 74%·PCA_97 76%(HbO), 85%·63%·72%(HbR)**. PCA_80은 HbO 37%·HbR 42%에서 오히려 증가. 이상 모두 p < .01. **spline은 거의 효과 없음**(HbO p = .091, HbR p < .05).
- **AUC ratio**: **Kalman 최고**, 이어 wavelet·CBSI(p < .05; 단 CBSI HbO p = .162). spline(HbO p = .434, HbR p = .247)과 PCA_80(p = .510, .307)은 비유의. **PCA_97은 최악** — HbO에서 보정 안 함보다 유의하게 나쁨(p < .05), HbR 경계(p = .069).
- **within-subject SD**: spline을 제외한 모든 기법이 유의하게 감소(p < .05; spline HbO p = .372, HbR p = .720). **wavelet은 100% 사례에서 감소**.
- **between-subject SD**: 같은 패턴 — wavelet 최고, spline 저조.
- **회수 시행 수**: **wavelet만 모든 시행을 회수**. 최악은 당연히 시행 배제.

### 고찰
- **시행 배제**: 아티팩트 수에 크게 좌우되어 이 자료에는 부적합. 아티팩트가 시행 수에 비해 적을 때만 쓸 만하다. 아티팩트 모양 탓에 탐지가 덜 되어 실제 오염 시행은 40%보다 많았을 것으로 저자들은 추정.
- **Spline**: 이전 연구([[cooper-2012-a-systematic-comparison-of]], Scholkmann 2010)에서는 매우 좋았지만 여기서는 효과가 거의 없었다. 원인은 **탐지 의존성** — 생리 성분과 닮은 아티팩트라 적용돼야 할 곳에 적용되지 않았다.
- **PCA**: 지표 대부분은 PCA_97이 성공한 것처럼 보였지만 **평균 HRF를 보면 HRF 자체를 지우고 있었다**. 모든 참가자·채널에 아티팩트가 있지 않아 97% 분산 제거가 반응·생리 성분까지 지운 것. PCA_80은 Cooper 2012와 같은 패턴(보정 안 함보다는 나음)이나 개선 폭이 미미. PCA는 아티팩트가 여러 채널에 있어야 하는데 **얼굴 근육 아티팩트는 국소적**이고, 아티팩트가 HRF와 시간 상관되어 성분 독립성 가정도 깨진다. 분산 비율의 최적값은 자료 의존적이며, PCA는 전신 진동 제거에 더 적합해 보인다.
- **Kalman**: AUC ratio 최고, AUC0–2·within-subject SD도 좋았지만 변동이 크다. **18명 중 약 5명에서 불안정**해 신호가 잡음으로 망가졌다. 탐지 의존성도 있음. 안정성 개선이 필요.
- **Wavelet**: 탐지 알고리즘에 의존하지 않고 거의 모든 지표에서 최고. 원래 고주파 spike용으로 설계됐는데 **전혀 다른 형태(미묘한 저주파)의 아티팩트에도 잘 작동**했다는 점이 중요. 단점: 계산 비용이 크고, 아티팩트와 HRF 주파수가 가까워 HRF 계수까지 0으로 만들어 **반응을 과소추정할 수 있다**.
- **CBSI**: 모든 지표에서 양호하나 (1) 아티팩트 중 HbO·HbR이 항상 양의 상관, (2) HbO/HbR 비율 일정이라는 가정이 깨질 수 있다. HbR을 HbO에서 상수배로 만들어내므로 **복원된 HbR이 실제 측정과 무관**하고, 뇌 병변 연구처럼 그 관계가 깨지는 상황에서 문제.
- **권고**: 보정은 fNIRS 파이프라인의 필수 단계다. spline은 아티팩트가 쉽게 탐지될 때만, PCA는 아티팩트가 주된 분산원일 때만 쓸 것. 보편적 방법이 정해질 때까지는 **이 논문의 두 SD 지표와 회수 시행 수로 자료마다 보정법을 객관적으로 골라라**. wavelet은 개선을 거쳐 표준이 될 잠재력이 있다.

### 내부 불일치·주의점
- 초록은 "**항상** 시행 배제보다 보정이 낫다"고 하지만, 본문에서 PCA_97은 AUC ratio에서 보정 안 함보다 유의하게 나빴고 평균 HRF에서 반응 자체를 지웠다. 또 within-subject SD에서는 시행 배제가 보정 안 함보다 유의하게 좋았다. "항상"은 과장에 가깝다.
- 결과 절에서 그림 번호가 엇갈린다: 처음에는 "AUC0–2, between-subject SD, within-subject SD → Fig. 7, 8, 9" 순서로 소개하고, 이어서 within-subject SD를 Fig. 8, between-subject SD를 Fig. 9로 인용한다.
- Kalman을 채널별 방법이라고 설명하지만, 움직임 없는 구간은 채널 구분이 없는 `hmrMotionArtifact`로 정했다.
- 지표들은 이 자료(자극 직후 0–2 s 아티팩트, 2–4 s HRF 정점 가정)에 특화돼 있고 참 HRF를 모르는 상태의 대리 지표다. "SD가 작을수록 좋다"는 가정은 생리적 시행 간 변동을 무시한다. 다른 과제로 일반화할 때 주의.
- 저자 스스로 아티팩트가 다 탐지되지 않았다고 인정하므로, 탐지 의존 방법(spline·Kalman·시행 배제)의 성적은 탐지기 성능과 분리되지 않는다.
- 원본 PDF가 편집 전 author manuscript라 최종 출판본과 표현이 다를 수 있다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 과제 연동 움직임 아티팩트는 섭식(씹기·삼키기) 과제 설계에서 특히 중요.
- [[cooper-2012-a-systematic-comparison-of]] — 선행 시뮬레이션 비교(spline·wavelet 최고). 이 논문은 그 결론을 실제 과제 자료로 재검증해 wavelet만 남김.
- [[santosa-2018-the-nirs-brain-analyzir]] — 보정 대신 robust 통계로 움직임 이상치를 하향 가중하는 대안 철학.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 저품질 자료·움직임 처리 선택이 팀 간 결과 차이의 주요 원인이라는 many-analyst 결과.
- [[kirilina-2012-the-physiological-origin-of]] — 과제 연동 아티팩트의 또 다른 출처(두피 정맥의 교감신경 반응). 움직임과 생리 혼입 모두 HRF와 시간상 겹칠 수 있다.
