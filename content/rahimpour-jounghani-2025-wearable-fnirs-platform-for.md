---
title: "Wearable fNIRS platform for dense sampling and precision functional neuroimaging (Rahimpour Jounghani 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 NPJ Digit Med. Wearable fNIRS platform for dense sampling and precision functional neuroimaging.pdf"
authors: [Ali Rahimpour Jounghani, Anupam Kumar, Laura Moreno Carbonell, Ester Patrize Lopez Aguilar, Tulla Bee Picardi, Seth Crawford, Audrey K. Bowden, S. M. Hadi Hosseini]
year: 2025
journal: "npj Digital Medicine 8:271 (2025; 2024-09-21 접수, 2025-04-29 수락). DOI: 10.1038/s41746-025-01690-3"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> Stanford(Hosseini)의 **자가 착용·무선 전전두 fNIRS 헤드밴드 + 태블릿 앱 + HIPAA 클라우드** 플랫폼을 건강 성인 **8명 × 10세션(집·사무실)**으로 시험한 proof-of-concept. 이 배치에서 [[concept-digital-therapeutics|DTx]] 연구 설계에 가장 직접 닿는 논문이다.
> - **반복 측정이 개인 신호를 만든다**: 7분 한 세션의 연결성 신뢰도는 낮지만(최저 0.25) 여러 세션을 합치면 **최대 0.92**. 첫 세션 집단 평균에서는 유의 채널이 하나도 없었지만 세션을 합치자 과제별 전전두(OFC·DLPFC) 활성이 나왔다. DTx 반응자 판정이나 가정 내 식욕·충동 조절 모니터링을 fNIRS로 하려면 **단일 세션이 아니라 dense sampling**을 전제로 설계해야 한다는 근거다.
> - **장비 수준**: 광원 5·검출기 12, 28 mm 채널 17개 + **9 mm short channel 8개**, 전전두만. HD/DOT가 아니고 깊이 분리·영상 재구성은 없다([[vidal-rosas-2023-wearable-high-density-fnirs-and]] 기준으로는 sparse).
> - **주의**: 초록이 내세운 **AR 배치 안내는 이번 데이터 수집에 쓰지 않았다**(사후 개발, 수동 10-20 배치). n = 8, 과제 순서 고정, 연결성 분석에 전역 신호 회귀를 썼다. 개발자 2명(Kumar, Hosseini)이 Walnot, Inc.에 금전적 이해관계가 있다.

# Wearable fNIRS platform for dense sampling and precision functional neuroimaging

- **저널/연도**: npj Digital Medicine 8:271, 2025(Seoul National University Bundang Hospital 협력 저널). CC BY-NC-ND 4.0.
- **소속**: Stanford University 정신과 C-BRAIN Lab(교신 S. M. Hadi Hosseini), Vanderbilt University 생체공학(Bowden), Stanford 생명공학. 공동 제1저자 Rahimpour Jounghani·Kumar·Moreno Carbonell.
- **이해상충**: A.K.(Anupam Kumar)와 H.H.(Hosseini)는 **Walnot, Inc.**에 금전적 이해관계(이 연구 결과로 이득을 볼 수 있음).
- **지원**: NIMH R21MH123873 등.
- **데이터·코드**: 요청 시 제공(익명화).

## 한 줄 요약
정신건강 정밀의학(precision mental health)용 자가 시행 착용형 fNIRS 플랫폼으로 8명이 3주간 10세션(세션당 N-back·Flanker·Go/No-go·휴식 각 7분)을 집·사무실에서 스스로 측정했고, 데이터가 쌓일수록 개인 기능 연결성의 test–retest 신뢰도(0.25 → 0.92)와 개인 특이성, 과제 활성의 ICC가 높아졌으며 집단 평균이 가리는 개인별 활성 패턴이 드러났다고 보고했다.

## 핵심 내용

### 배경
- 정신질환은 평생 약 3명 중 1명에게 생기지만 절반 이상이 적절한 치료를 받지 못한다. 진단·치료 모니터링은 DSM-5 기반 면담·자기보고에 의존해 생물학적 기준이 없다. **Precision mental health**는 개인의 신경생물학적 특징에 맞춘 진단·개입을 목표로 한다.
- fMRI는 집단 평균 지도에 의존해 개인 특이 패턴이 가려지고, Gordon 등이 보였듯 개인 정밀 지도에는 **dense sampling**(여러 세션의 많은 데이터)이 필요하지만 fMRI로는 비용·실무상 어렵다. 개인 수준 task/rest fMRI 신뢰도는 ICC 0.2–0.6 정도로 낮다.
- 기존 fNIRS는 유선·번거롭고 실험실 기사용이라 가정·원격 측정에 맞지 않고, 기존 신뢰도 연구는 소표본·짧은 측정·단일 과제·실험실 환경이었다.

### 플랫폼
- **헤드밴드**: 기존 단일 채널 장비의 확장. 광원 5개(740·850 nm), 검출기 12개 → **일반 채널 17개(28 mm) + short channel 8개(9 mm)**, 전전두 커버(인지·실행기능 초점이라 PFC 선택). 무선.
- **태블릿 앱**: (a) 태블릿 카메라 기반 **AR 배치 안내**(10-20 위치 추적·정렬), (b) 태블릿용 인지 과제, (c) 뇌 활동·행동 반응의 무선 동기 기록.
- **HIPAA 준수 클라우드** + 웹 포털로 임상의가 원격 모니터링.
- **AR 기능은 이번 데이터 수집이 끝난 뒤 완성돼 사용하지 않았다.** 배치는 훈련된 연구자가 확인한 **수동 10-20 배치**. 참가자에게 품질 피드백은 주지 않았고, 연구자가 각 세션 시작 때 내장 품질 모듈로 확인했다.
- 채널 위치는 정확히 등간격이 아니어서 10-20 기반 위치를 NIRSite 3D head model로 모형화하고 거리 의존 감쇠를 pathlength correction factor로 보정.

### 참가자·설계
- 동의 11명(여 5·남 6, 20–34세, 평균 28.11 ± 5.42세) → 3명이 10세션 완료를 거부하거나 추적 소실 → **최종 8명(여 5·남 3, 평균 26.13 ± 5.99세)**. 신경학적 질환 없음. Stanford IRB-40332.
- **10세션, 3주**, 세션 간 최소 1일. 집 5명·사무실 3명, 조용한 방에 앉아 움직임 최소화. 세션당 약 **45분**(자가 준비·장착·설명·연습·과제).
- 과제(각 7분, 앞뒤 10 s 휴식, **고정 순서**): N-back(0·1·2-back, 수준당 10시행 × 4회), Flanker(물고기 방향 60자극, ISI 2·5·7.5 s jitter), Go/No-go(168시행, Go 75%·No-go 25%, X가 No-go, H·K·V·Y 제외), 눈 감은 휴식 7분. 매 세션 피드백 연습 블록.
- 1인당 휴식 **70분**(7분 × 10), 과제 **210분**(21분 × 10). 행동 정확도: N-back 90 ± 6%, Flanker 92 ± 4%, Go/No-go 88 ± 8%.

### 처리 (MATLAB, Brain AnalyzIR toolbox + 자체 코드)
- 채널 제외: **SNR < 20 dB 또는 SCI(scalp coupling index) < 0.5**. 세션당 평균 **13 ± 4 / 17** 채널 유지. 집단 연결성은 모든 참가자·세션에서 SCI > 0.5인 공통 채널만(참가자당 평균 76% 채널).
- DC shift(기저 평균 차감), 세션 이어붙임 shift 보정, **전 채널 평균 전역 신호 회귀**(전신 생리 잡음 제거 목적), sym8 wavelet 움직임 보정(5 SD 초과 제거), 0.01 Hz 고역통과, 연령 의존 DPF로 mBLL. **HbO 위주** 분석(BOLD와 상관이 더 강하다는 근거).
- **연결성**: robust regression + autoregressive partial correlation(채널 쌍), Fisher z, 집단 t-test, FDR.
- **활성**: **AR-IRLS** GLM에 short channel regressor, 일반화 선형 혼합모형, Benjamini–Hochberg FDR. ICC는 AR-IRLS t 통계 평균으로.
- **신뢰도**: 10세션을 무작위로 반반 나눠, 한쪽에서 49분, 다른 쪽에서 7분(1세션)–49분을 뽑아 연결성 행렬 상관, 500회 반복.

### 결과
- **연결성 신뢰도**: 7분(1세션)에서는 낮고(최저 **0.25**), 여러 세션(49분)을 합치면 **최대 0.92**로 급상승. 참가자 2·3은 Flanker에서 움직임 때문에 상대적으로(유의하지 않게) 낮았지만 같은 증가 추세.
- **특이성**: 모든 과제에서 연결성 행렬 유사도가 **참가자 내 > 참가자 간** → 개인 고유 RSFC·TBFC 패턴(fMRI "fingerprinting"과 같은 방향).
- **집단 연결성**(pFDR < 0.05): ch4–ch5(좌우 DLPFC), ch6–ch7(좌우 lateral frontopolar), ch7–ch8(좌 frontopolar–mPFC), ch10–ch14(좌 VLPFC–우 frontopolar), ch11–ch13(**좌우 OFC**) — 주로 **반구 간** 연결. 개인 간 변동은 N-back에서 ch2–ch7, ch3–ch7, ch3–ch8, ch8–ch16에서 두드러짐. 과제 간 연결성 차이는 FDR 후 유의한 쌍 없음.
- **과제 활성**: **첫 세션만으로는 집단 평균에서 유의 채널이 없었다.** 세션을 이어붙이자 N-back t(ch9, 좌 OFC) = 3.63(pFDR = 0.01); Flanker t(ch1, 우 DLPFC) = 1.78(pFDR < 0.05), t(ch9) = 3.38; Go/No-go t(ch13, 우 OFC) = 3.44(pFDR = 0.02), t(ch11, 좌 lateral frontopolar) = 3.85(pFDR = 0.01).
- **개인 활성**: 개인별 유의 영역 대부분이 집단 평균에는 없었다(**불일치율 67%**). 첫 세션에 유의 채널이 하나라도 있는 참가자는 최소 4/8(50%), 이어붙인 세션에서는 최소 7명.
- **ICC**: 단일 세션은 good(> 0.6) 채널이 소수, 5개 교차 세션 평균은 약 절반 채널이 > 0.6. N-back ch13·ch17(OFC), Flanker ch1(우 DLPFC), Go/No-go ch14가 excellent.

### 고찰·한계 (저자 서술)
- 쓰임새로 바이오마커 발굴, 저비용 대규모 코호트, 생태적 타당도, **임상시험의 가정 내 결과 지표**를 든다.
- 과제 간 연결성 구분이 약한 것은 낮은 공간해상도, 작은 표본, 세 과제가 겹치는 전전두 네트워크(DLPFC·VLPFC·OFC·mPFC)를 쓰기 때문으로 해석.
- n = 8, 인구 다양성 부족(예: 흑인 참가자 없음). 착용감은 정식 평가 없이 비공식 피드백만("대체로 잘 견딤"). 집·사무실 환경 변동과 활동이 아티팩트·혼입이 될 수 있다 → 자기보고·EMA·고급 연결성·ML 필요. 후속으로 ADHD 등 임상군, 약물·개입 효과, 스마트워치 결합 계획.

### 내부 불일치·주의점
- **AR 안내**: 초록과 Fig. 1은 AR 배치 안내를 플랫폼 구성요소로 제시하지만 본문은 이번 연구에서 쓰지 않았다고 명시한다. "AR로 재현 가능한 배치"는 이 데이터로 검증되지 않았다.
- **세션 수·데이터량**: 10세션을 반반(5세션 = 35분) 나눴다고 하면서 한쪽에서 **49분**(7세션 분량)을 뽑는다고 적었고, 방법 문장은 "five sessions: 49 min"이라고 했다. Fig. 2는 "1 to 7 sessions", Fig. 5는 "seven combined sessions", 본문은 "ten sessions concatenated", 고찰은 "seven sessions"로 서로 다르다.
- **비율 계산**: "최소 7명(82.5%)"은 7/8 = **87.5%**의 오기로 보인다.
- **"Short channel" 사용 범위**: 활성 분석(AR-IRLS)에는 short channel을 넣었지만, 연결성 분석은 **전 채널 평균 전역 신호 회귀**를 썼다. 전전두만 덮는 17채널에서 전역 신호 회귀는 실제 뇌 연결성 일부를 지울 수 있고, 반구 간 대칭 연결이 두피 혈류에서 올 수 있다는 경고([[yucel-2021-best-practices-for-fnirs]] §3.6.8)와 함께 읽어야 한다.
- **과제 순서 고정**(N-back → Flanker → Go/No-go → 휴식): 시간·피로 효과가 과제 효과와 혼입된다. 저자들도 향후 무작위화를 언급.
- 전신 생리(심박·호흡·혈압) 기록이 없어 OFC·frontopolar 채널의 반응이 두피·자율신경에서 왔을 가능성을 따로 배제하지 못한다([[kirilina-2012-the-physiological-origin-of]]).
- Flanker의 우 DLPFC t = 1.78이 FDR 후 유의로 보고된 것은 다른 채널(t ≈ 3.4–3.9)보다 상당히 낮은 값이다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. "가정·원격·반복 측정" 응용 축의 첫 사례.
- [[concept-digital-therapeutics]] — 가정 내 자가 측정 + 클라우드 원격 모니터링 + 임상시험 결과 지표라는 DTx형 설계를 직접 시험했다.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — 착용형 fNIRS의 무선·클라우드·윤리(다중모달 데이터의 신원 노출) 과제. 본 플랫폼은 무선·클라우드를 구현했지만 HD는 아니다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 개인 수준 결과가 분석 선택·SNR에 따라 크게 흔들린다는 재현성 연구. 본 논문의 "단일 세션 신뢰도 낮음 → dense sampling으로 개선"과 같은 문제의식.
- [[yucel-2021-best-practices-for-fnirs]] — 과제 순서 pseudo-randomize(§3.2), 연결성 보고(§3.6.8), 채널별 남은 데이터 보고(§3.4.1) 기준과 대어 볼 사례.
- [[von-luehmann-2020-using-the-general-linear]] — 활성 분석에 쓴 short channel regressor + GLM 방식의 방법론 기준.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 가정 측정에서 빠진 전신 생리 동시 기록의 필요성. 저자들이 언급한 스마트워치 결합이 SPA-fNIRS 방향.
- [[kirilina-2012-the-physiological-origin-of]] — 이마(전전두) 채널의 두피 정맥 아티팩트. 이 플랫폼이 덮는 바로 그 위치다.
- [[middell-2026-cedalion-tutorial-a-python-based]] — 클라우드 실행·재현 가능한 분석 파이프라인. 본 논문은 MATLAB·요청 시 코드 제공이라 대조적.
