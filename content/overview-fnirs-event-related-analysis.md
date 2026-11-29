---
title: fNIRS event 이후 반응 분석 방법 — 전처리부터 통계까지
type: overview
created: 2026-11-29
updated: 2026-11-30
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 음식 cue를 보여 주거나 실제로 먹게 한 뒤의 [[concept-fnirs|fNIRS]] 반응을 분석하려면 단계마다 선택지가 있다. 위키 문헌이 가장 강하게 경고하는 지점은 네 곳이다. (1) **채널 QC를 단일 임계값으로 하지 말 것**과 그 보고([[gerloff-2024-nireject-toward-automated-bad]]: 최다 인용 논문의 68%가 보고 안 함). (2) **씹기·말하기 같은 턱 움직임**은 자극 직후 1–2초에 몰리는 저주파 아티팩트를 만든다. 이것은 탐지 기반 spline으로는 잡히지 않고 wavelet이 가장 나았다([[brigadoi-2014-motion-artifacts-in-functional]]). (3) **자율신경·두피 혈류 혼입**은 HbO에 몰리므로 short-separation·전신 생리 regressor와 HbR 보고가 필요하다([[kirilina-2012-the-physiological-origin-of]]). (4) **개인 수준 판정은 불안정**하다(재검사 ICC 0.13–0.18 — [[kelly-2026-evaluating-the-reliability-of-functional]]). 그래서 파이프라인을 사전등록하고 집단·ROI 수준 결론을 우선한다.
> - 위키에서 찾은 후보 순서의 공통 골격은 **QC → OD → 움직임 보정 → 필터(또는 GLM drift) → MBLL → SS/생리 회귀를 넣은 GLM → 집단 혼합모형**이다. HRF 모델링과 HbO/HbR 선택의 세부는 짝 페이지 [[overview-fnirs-hrf-analysis]]에 있다.

# fNIRS event 이후 반응 분석 방법 — 전처리부터 통계까지

## 한 줄 요약
사건·자극 뒤의 fNIRS 반응을 분석하는 실무 파이프라인을 위키 논문으로 단계별 정리한 종합 페이지다. 단계는 설계, 채널 QC, OD 변환, 움직임 보정, 필터, MBLL, 생리 회귀, 반응 추정, HbO/HbR 결정, 통계, 보고다. 단계마다 위키 안의 선택지와 근거, 서로 다른 권고(예: 움직임 보정을 하라는 Cooper·Brigadoi vs 하지 말고 robust 통계를 쓰라는 Santosa)가 왜 갈리는지를 적었다. 위키에 나온 실제 파이프라인 순서(von Lühmann §2, Ward 2026 최적화 결과, FRESH 전문가 그룹, 응용 연구들)를 비교하고, 연속 자연 자극의 event-level GLM(Yu 2025)과 섭식 cue·식사 과제용 체크리스트로 마무리한다.

## 핵심 내용

### 0. 전체 흐름 한눈에
1. 설계(block/event, ISI, 반복 수, 생리 동시 기록) → 2. 측정 준비(SS 배치, 정합, 신호 품질) → 3. 채널 QC → 4. 광강도 → OD → 5. 움직임 보정(또는 robust 통계로 대체) → 6. 필터·drift → 7. MBLL → 8. SS·전신 생리 회귀(대개 GLM 안에서) → 9. 반응 추정(epoch·기저선, block average vs GLM) → 10. HbO/HbR 결정 → 11. 1·2수준 통계와 다중비교 → 12. 보고.
- 모든 단계가 늘 필요한 것은 아니다([[yucel-2021-best-practices-for-fnirs]] Fig. 3). FRESH에서는 **어떤 두 팀도 같은 워크플로를 쓰지 않았다**([[yucel-2025-fnirs-reproducibility-varies-with]]).

### 1. 설계
**block vs event-related vs 연속 자연 자극**
- 대부분의 패러다임은 block, event-related, resting-state 중 하나다. fNIRS 신호는 생리 혼입이 지배적이라 **조건마다 거의 항상 여러 번 반복**해야 반응을 분리할 수 있다. block averaging을 쓰려면 HRF의 시간 특성 때문에 자극 간격에 하한이 생긴다([[yucel-2021-best-practices-for-fnirs]]).
- 연속 자연 자극 안의 사건을 코딩해 GLM으로 분석하는 방식은 §14에 정리했다.

**위키 안의 설계 사례**

| 연구 | 사건·block 길이 | 간격 | 반복 |
|---|---|---|---|
| [[yucel-2025-fnirs-reproducibility-varies-with]] 청각 | speech 5.25 s, noise·silence 5 s | 무작위, 10–20 s | 조건당 20회 |
| 같은 연구 운동 | finger tapping 2 s·3 s | 휴식 10–20 s | 30회·25회 × 4 run |
| [[brigadoi-2014-motion-artifacts-in-functional]] | 소리 내어 색 이름 말하기(~850 ms 제시) | ISI 10·11·12 s | 160시행 |
| [[wu-2022-rapid-learning-of-a]] 신생아 | 6 s | 12–16 s 무음 | 조건당 12 |
| [[kirilina-2012-the-physiological-origin-of]] | block 34.15 s | 휴지 31.15 s(주기 약 65 s, 고정) | 18 block |
| [[kelly-2026-evaluating-the-reliability-of-functional]] | block 36 s | 16·18·20 s jitter | 조건당 9 block |
| [[collins-jones-2024-whole-head-high-density-diffuse-optical]] 영아 | 9–12 s | 기저선 12–14.5 s | 조건당 최대 9 |
| [[li-2026-fnirs-guided-neuronavigated-rtms-augments]] | 이름대기 35 s | 대조 30 s | 5회 |
| [[obrien-2024-ninjanirs-an-open-hardware]] | 공 쥐기 5 s | 15 s | 14회 × 3 run |

**간격·순서**
- 규칙적 간격으로 제시하면 호흡이 block에 맞춰져 위양성이 늘 수 있다. **조건 순서와 ISI를 pseudo-randomize**한다([[yucel-2021-best-practices-for-fnirs]]).
- 고정 길이 block(주기 65 s)은 0.01–0.1 Hz 저주파 진동 대역에 든다. Kirilina 2012는 가변 block 길이로 두피 아티팩트를 피할 수 있는지 검증하지 않았다고 명시한다([[kirilina-2012-the-physiological-origin-of]]).
- 기저선이 짧으면 반응이 돌아오지 않는다. 영아 연구에서 일부 seed는 20 s까지 기저선으로 돌아오지 않았다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).

**반복 수 — Kelly 2026의 "약 9 block"**
- 과제 vs 기저선에서 평균 β와 SE가 block이 늘수록 줄고 유의 채널 비율이 늘었다. **9 block 이후 수확체감**이었고, 지형도는 9 block부터 거의 변하지 않았다(36 s block 기준 약 7–8분. 원문 안에서 "약 7분"과 "약 9 block" 표기가 섞여 있다)([[kelly-2026-evaluating-the-reliability-of-functional]]).
- 그러나 조건 차이 대비(2차 vs 1차)는 18 block에서도 SE가 컸고, 채널별 유의 여부가 block 수에 따라 크게 뒤바뀌었다. 또 전반과 후반의 공간 패턴이 달라, 누적 효과에는 **세션 내 신경 변화**(효율화 또는 이탈)가 섞여 있다. 저자들은 이 값을 보편적 최적 길이로 해석하지 말라고 한다.
- 위키 해석: 음식 vs 비음식 cue 같은 **차이 대비**가 주 가설이면 9 block보다 많이 필요할 수 있다. 음식 cue는 반복 노출로 반응이 줄 수 있으므로 전반/후반을 따로 보고하는 것이 좋다.

**생리·행동 동시 기록**
- 최소 HR, RR, MAP(연속 비침습), PETCO₂, SpO₂, 피부전도를 권한다. 말하기처럼 호흡을 바꾸는 과제에서는 PETCO₂가 필수다([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- 보조 신호를 다 못 모으면 **SS fNIRS + 머리 가속도계**를 기본으로 한다. 이 둘로 전체 신호 최적치의 4% 이내에 도달했고, 앉아서 하는 실험에서도 가속도계가 도움이 됐다([[von-luehmann-2020-improved-physiological-noise-regression]]).
- 지시문·보상·피드백·조명·설치 시간처럼 **동기·주의를 바꾸는 조건을 모두 기록**한다([[yucel-2021-best-practices-for-fnirs]]).
- 대조 조건을 **자율신경 각성 수준까지 맞추면** 피부 혈역학 변화를 줄일 수 있을지 모른다([[kirilina-2012-the-physiological-origin-of]]). 강한 전신 활성을 일으키는 과제와 추가 스트레스·불편을 피한다([[tachtsidis-2016-false-positives-and-false]]).

**표본 크기**: 고정 규칙은 없다. power analysis를 할 때는 효과 크기의 근거와 도구를 보고한다([[yucel-2021-best-practices-for-fnirs]]). Kelly 2026은 사전 power 분석으로 **채널당 고품질 참가자 ≥ 23명**을 요구했고, 이 기준에 못 미친 두정부 채널을 뺐다([[kelly-2026-evaluating-the-reliability-of-functional]]).

### 2. 측정 준비
- **SS 채널**: 성인 약 8 mm, 목표 영역마다, 여러 개 둔다. 거리 기준은 문헌마다 조금 다르다([[overview-fnirs-hrf-analysis]] §4 표). 이마 두피 아티팩트는 정맥 위치에 몰리므로 SS를 정맥 근처에 두는 것을 고려한다([[kirilina-2012-the-physiological-origin-of]]).
- **정합**: optode 위치를 실험 전에 등록하고 해부 정합 후 ROI로 옮기면 채널 수준 공간 변동이 준다([[yucel-2025-fnirs-reproducibility-varies-with]]). 방법으로는 전자기 추적(FRESH 운동 자료), photogrammetry([[middell-2026-cedalion-tutorial-a-python-based]]), 스마트폰 깊이 카메라([[collins-jones-2024-whole-head-high-density-diffuse-optical]])가 있다.
- **반복 세션이면 세션마다 정합**: 같은 사람 10–11 세션에서 캡 위치는 세션 중심 대비 회전 1.25–4.15°, 호 길이 2–9 mm 흔들렸다. 시각 과제에서 optode가 1 cm 이동할 때마다 유의 영역 Dice가 HbO 0.22, HbR 0.16 줄었다. 세션별 Polhemus 위치로 source 공간에 옮기면 채널 분석보다 재현성이 높았고(PVA 84–88% vs 78%), **정합만 하면 기본(Colin) head model도 개인 MRI만큼** 재현적이었다(102채널 배치)([[wagner-2025-reproducibility-of-fnirs-within]]).
- **머리카락·피부**: 신호 품질은 머리카락 색·굵기·밀도에 좌우된다([[yucel-2021-best-practices-for-fnirs]]). 피부색과 머리색이 불량 채널 수를 예측했다(사후 비교 일부는 경계 수준)([[kelly-2026-evaluating-the-reliability-of-functional]]). 상두정부는 두개골이 두꺼워 측정이 어렵다(같은 논문).
- **현장 피드백**: HD 장비에서 실시간 신호 품질 지도로 머리카락을 정리하는 데 5–20분이 걸렸다. 그래도 모든 채널을 최적으로 만들 수는 없었다. 햇빛·PWM 조명은 주변광 오염을 만든다([[obrien-2024-ninjanirs-an-open-hardware]]).
- **optode 압박**: 세게 붙이면 두피 혈액을 짜내지만, 불편·통증이 자율신경을 자극해 혼입을 키울 수 있다([[tachtsidis-2016-false-positives-and-false]]).

### 3. 채널 QC — 무엇을 버릴지
**왜 중요한가**
- optode–두피 접촉이 오래 끊기는 등의 잡음은 신호를 되살릴 수 없게 만든다. 시뮬레이션에서 bad channel을 거르지 않으면 집단 GLM에서 장거리 16채널 중 **4채널의 유의성이 사라졌다.** 그런데 2022년 최다 인용 fNIRS 논문 100편 중 **68%가 bad channel 처리를 보고하지 않았고**, 제외 참가자 수를 보고한 논문은 3%뿐이었다([[gerloff-2024-nireject-toward-automated-bad]]).
- FRESH에서 pruning 방식은 팀 간 결과 차이의 원인 중 하나였다. 일치도 높은 팀 중 **SNR만 단독 지표로 쓴 팀은 0**이었고, 수동(시각) pruning은 저유사도 군에서만 나타났다([[yucel-2025-fnirs-reproducibility-varies-with]]).

**지표와 임계값 — 위키에 나온 값**

| 지표 | 정의 요지 | 위키 사용 예 | 알려진 약점 |
|---|---|---|---|
| SNR | 원시 광강도 dc 대 변동, 20 log10(μ/σ) | SNR > 20 dB 예시([[yucel-2021-best-practices-for-fnirs]]), SNR 5 pruning([[von-luehmann-2020-improved-physiological-noise-regression]]) | 단독 사용은 일치도 낮은 팀의 특징(FRESH) |
| CoV(CV) | 표준편차/평균 | CoV < 8%([[collins-jones-2024-whole-head-high-density-diffuse-optical]]), CV > 15% = 불량(비교 기준, [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]) | 지나치게 보수적: 특이도 99%대, 저품질 재현율 16.84%(결합 hold-out) |
| SCI | 심박 대역에서 두 파장 OD의 zero-lag 교차상관 | SCI 0.7(QT-NIRS, [[kelly-2026-evaluating-the-reliability-of-functional]]), SCI < 0.5 제외([[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]), SCI < 0.75 비교 기준(DL-QC) | 재현율은 높지만 위양성이 많아 precision 낮음, 자료 간 변동 큼(σ = 0.117), 다중 spike·단방향 shift를 못 잡음([[gerloff-2024-nireject-toward-automated-bad]]) |
| PSP | 심박 peak spectral power | PSP 0.1(QT-NIRS, Kelly) | FRESH에서는 항상 다른 지표와 결합해서만 쓰임 |
| 심박 성분 power | 10 Hz 정도로 표본화하면 심박은 접촉의 좋은 지표 | [[yucel-2021-best-practices-for-fnirs]] | 임계값 보고 필요 |
| NiReject(비지도·반지도·hybrid) | 특징별 꼬리 확률 + 사전지식 꼬리 제한, 반지도는 XGBoost | [[gerloff-2024-nireject-toward-automated-bad]] | 반지도가 precision 최고, hybrid는 신호의 14.8–21.3%만 사람이 평가. 다만 전문가 육안 평가의 precision이 더 높았다 |
| DL-QC(scalogram + CNN) | 개인별 심박 대역 맥동이 지속되는가 | [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]] | 결합 hold-out 정확도 91.89%. **성인 resting-state로만 학습**해 과제 유발 HbO 급증을 아티팩트로 오인할 수 있음 |

**실무 원칙(위키 종합)**
- 단일 고정 임계값에 기대지 않고 복수 지표를 결합한다([[yucel-2025-fnirs-reproducibility-varies-with]], [[gerloff-2024-nireject-toward-automated-bad]]).
- **SS 채널도 따로 품질 점검**한다. 나쁜 SS 채널은 회귀로 장거리 신호를 오염시킨다([[gerloff-2024-nireject-toward-automated-bad]]).
- 참가자 제외 기준을 처리의 어느 시점에, 일괄 적용했는지 사례별로 적용했는지 보고한다. **채널별 남은 참가자 수**를 보고한다([[yucel-2021-best-practices-for-fnirs]]). Kelly 2026은 불량 채널 수가 평균 + 1 SD(> 27개)를 넘은 7명을 뺐다([[kelly-2026-evaluating-the-reliability-of-functional]]).
- 보고 양식으로 **bad channel reporting card**(도구, 방법, 변수, 오염률, 제외 신호·참가자 수, 채널별 점수)를 쓴다([[gerloff-2024-nireject-toward-automated-bad]]).
- DL-QC는 segment 단위로 시간에 따른 품질 변화를 보여 준다. 그래서 식사 중 optode가 밀리는 구간을 찾는 데 쓸 수 있다(위키 해석). 다만 과제 자료로 재학습하거나 검증한 뒤에 쓴다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]).

### 4. 광강도 → 광학밀도(OD)
- 위키의 거의 모든 파이프라인이 OD 변환을 첫 처리 단계로 둔다([[ward-2026-full-model-optimisation-of-the]]의 f1, [[brigadoi-2014-motion-artifacts-in-functional]], [[santosa-2018-the-nirs-brain-analyzir]], [[middell-2026-cedalion-tutorial-a-python-based]]). Ward 2026은 OD와 MBLL을 필수로 두고 OD가 MBLL보다 앞서야 한다는 제약을 걸었다. 저자들은 이것이 형식 체계가 아니라 영역 지식에 따른 휴리스틱 제약이라고 밝혔다.
- 장비 잡음과 움직임은 농도로 바꾸기 **전에** 제거하는 것이 낫다는 견해가 있다([[naseer-2015-fnirs-based-brain-computer-interfaces]]).
- 용어집에서 OD는 산란 효과까지 포함하는 attenuation의 동의어로도 쓰인다([[stute-2025-the-fnirs-glossary-project-a]]).

### 5. 움직임 보정 — 무엇을 쓰고, 왜 권고가 갈리나
**아티팩트 유형**: spike, baseline shift, 저주파 변동이 있다. 고립된 사건일 수도, HRF와 시간상 상관될 수도 있다. 머리뿐 아니라 **눈썹·턱 움직임**도 아티팩트를 만든다([[brigadoi-2014-motion-artifacts-in-functional]]). 원인은 주로 optode–두피 접촉 이탈이다. 같은 자리에 다시 붙으면 spike, 다른 자리에 앉으면 baseline shift가 된다([[stute-2025-the-fnirs-glossary-project-a]]).

**방법별 정리**

| 방법 | 원리 | 좋았던 근거 | 나빴던 근거 |
|---|---|---|---|
| spline interpolation | 탐지된 구간을 3차 spline으로 모형화해 빼고 이후 구간을 이동 | 시뮬레이션에서 MSE 중앙값 −55%로 최고([[cooper-2012-a-systematic-comparison-of]]) | 실제 발화 자료에서 거의 효과 없음. **탐지 의존**이라 HRF와 닮은 아티팩트를 못 잡음([[brigadoi-2014-motion-artifacts-in-functional]]) |
| wavelet | 이산 wavelet detail 계수의 이상치를 0으로 | CNR 중앙값 +39%([[cooper-2012-a-systematic-comparison-of]]). 실제 발화 자료에서 거의 모든 지표 최고, 시행 100% 회수([[brigadoi-2014-motion-artifacts-in-functional]]) | 원래 HRF가 정확할 때 악화가 잦음(Cooper). HRF 계수까지 0으로 만들어 반응을 과소추정할 수 있음(Brigadoi) |
| TDDR | 원리는 위키 자료 없음 | Ward 2026 최적 해에 포함, Kelly 2026·Esmaelpoor 2025·Cedalion에서 사용 | 위키에 비교 성능 자료 없음. Ward 합성 자료에서는 움직임이 없는데도 최적 해에 들어감(과처리 사례) |
| PCA | 분산 비율 α까지 앞쪽 성분 제거 | α 97%가 시뮬레이션 최적(Cooper) | 실제 자료에서 PCA_97이 **HRF 자체를 지움**. 얼굴 근육 아티팩트는 국소적이라 가정이 깨짐(Brigadoi) |
| Kalman filter | AR 모형 기반 | AUC ratio 최고(Brigadoi) | 18명 중 약 5명에서 불안정(Brigadoi), 시뮬레이션에서 R² 비유의(Cooper) |
| CBSI | 활성 중 HbO·HbR 음의 상관 가정 | 지표 전반 양호(Brigadoi) | **HbR을 HbO에서 만들어 냄** → 복원 HbR은 실제 측정과 무관(Brigadoi) |
| 시행 배제 | 오염 시행을 평균에서 뺌 | 오염 시행이 적고 시행이 많을 때만 | 62% 사례에서 MSE 증가(Cooper), 약 40% 시행 손실(Brigadoi) |
| 보정 없이 robust 통계 | AR 백색화 + bisquare 가중(AR-IRLS)으로 이상치 하향 가중 | 위양성 통제([[santosa-2018-the-nirs-brain-analyzir]]). 원 논문: 합성 spike·shift와 **실제 아동 22명 자료**에서 부분 AUC 최고, 실제 자료에서 OLS보다 유의하게 나은 유일한 방법, 움직임 없을 때 손해 없음([[barker-2013-autoregressive-model-based-algorithm]]) | 아티팩트는 효과크기·검정력을 낮춰 type-II 오류를 늘림(Santosa 저자 인정). shift 아티팩트에서 type I 과대추정 → shift는 전처리 제거 권고(Barker) |
| 시행 배제 + SS 회귀 | −2–15 s 안에 움직임이 있는 시행 제외 후 SS GLM | 움직임이 심한 참가자를 사전 제외한 성인 과제에서 사용([[yucel-2015-short-separation-regression-improves]]) | 배제 시행 수 미보고. Cooper의 "배제 ≠ 개선" 결과와 긴장 |

- 실제 조합 예: spline + wavelet([[collins-jones-2024-whole-head-high-density-diffuse-optical]]), TDDR + wavelet([[middell-2026-cedalion-tutorial-a-python-based]]). FRESH에서는 88.6%가 보정했고 방법이 매우 다양했지만, **움직임 보정 단계는 팀 간 결과 차이를 유의하게 설명하지 않았다**([[yucel-2025-fnirs-reproducibility-varies-with]]).

**Cooper vs Brigadoi vs Santosa — 왜 다른 결론인가**
1. **자료의 아티팩트가 다르다.** Cooper 2012는 뇌졸중 환자 resting-state의 짧은 spike(평균 4.2 s)에 합성 HRF를 얹었다. Brigadoi 2014는 실제 발화 과제에서 **자극 직후 1–2 s에 몰리고 HRF와 크기·주파수가 비슷한** 턱 움직임 아티팩트를 다뤘다. 그래서 탐지 기반 spline은 Cooper에서는 최고였지만 Brigadoi에서는 실패했다.
2. **목표가 다르다.** Cooper·Brigadoi는 HRF 복원 정확도(MSE, CNR, 생리적 모양 지표)를 목표로 했다. Santosa 2018은 위양성(type-I) 통제를 목표로 했다. 위키 페이지들은 이 충돌을 "효과크기(검정력) vs 위양성 통제"의 차이로 정리한다([[santosa-2018-the-nirs-brain-analyzir]]).
3. **검증 근거의 성격이 다르다.** Brigadoi는 참 HRF를 몰라 생리적 대리 지표를 썼다. 이 지표는 "2–4 s 정점, SD가 작을수록 좋다"는 가정에 기댄다. Santosa의 근거는 AR-IRLS의 가정과 같은 AR 잡음으로 만든 툴박스 자체 시뮬레이션이다(위키 해석). 원 논문 Barker 2013은 실제 아동 resting 자료(SS 없음, 4 Hz)를 배경 잡음으로도 써서 이 약점을 일부 보완했지만, 반응은 합성이고 과제 연동 움직임은 없었다. 그 자료에서 HOMER2 spline(SDThresh 16)·wavelet(IQR 1.5) + OLS는 HRF 그림은 깨끗해 보여도 ROC·type I 이득이 없었다 — 저자도 변수가 최적이 아니었을 수 있다고 인정한다([[barker-2013-autoregressive-model-based-algorithm]]).
4. **실무 결론(위키 해석)**: 둘은 함께 쓸 수 있다. 섭식처럼 시행이 적고 과제 연동 턱 아티팩트가 예상되면 시행 배제보다 wavelet 계열 보정을 쓰고, 이어 AR-IRLS GLM으로 남은 이상치와 시간상관을 다룬다. Barker 2013 스스로 shift는 전처리에서 제거하라고 권하므로 "보정 + AR-IRLS" 병용은 원 논문과도 맞는다. 실제 병용 예: TDDR → AR-IRLS([[kelly-2026-evaluating-the-reliability-of-functional]], [[wagner-2025-reproducibility-of-fnirs-within]]). 보정법은 자료마다 within/between-subject SD와 회수 시행 수로 비교한다([[brigadoi-2014-motion-artifacts-in-functional]]). 가속도계를 regressor로 넣는 것도 보완이 된다([[von-luehmann-2020-improved-physiological-noise-regression]]).
- 보고: 탐지 임계값, 보정 변수, **남은 시행 수**를 보고하고 알고리즘 성능을 검증한다([[yucel-2021-best-practices-for-fnirs]]).

### 6. 필터와 drift
- **원칙**([[yucel-2021-best-practices-for-fnirs]]): 저역 차단은 대개 0.5 Hz 이상으로 둔다. 고역 차단은 block 길이와 겹치지 않게 한다(0.05 Hz 고역은 20 s 자극의 반응을 지울 수 있다). 필터 종류·차수·차단 주파수를 보고한다(예: 3차 zero-phase Butterworth 0.01–0.5 Hz). IIR은 zero-phase 보정이 필요해 오프라인 전용이고, FIR은 온라인에도 안전하다. 대안은 GLM drift regressor다. **호흡·Mayer wave는 대역통과로 뺄 수 없다.**
- 위키 안의 설정: 0.01–0.5 Hz 대역통과(Cooper·Brigadoi), 0.5 Hz 저역(두 von Lühmann 논문), 0.001 Hz 고역 + 0.5 Hz 저역(Kirilina), highpass 0.001 Hz + lowpass 0.27 Hz(Ward 실제 자료 최적 해), lowpass 0.13 Hz(Ward 합성 자료 최적 해), 0.01–0.2 Hz(Wu), 0.01–0.10 Hz(Li), 0.035–0.40 Hz(Esmaelpoor), 0.01–0.7 Hz(Gemignani 메타분석). FRESH에서는 90%가 smoothing(band-pass 70%, low-pass 20%)을 썼다.
- **경계할 설정**: 0.1–0.4 Hz 대역통과 권고는 Mayer wave 경계와 호흡 대역을 통과시키고, 10 s 주기 과제의 기본 주파수도 경계에 걸린다([[naseer-2015-fnirs-based-brain-computer-interfaces]] 페이지의 점검). 0.01–0.10 Hz 필터만 쓰고 SS 회귀가 없는 발화 과제는 두피·호흡 혼입을 배제할 수 없다([[li-2026-fnirs-guided-neuronavigated-rtms-augments]] 페이지의 점검).
- **필터는 자기상관을 만든다.** 이 상관을 GLM의 시간상관 추정에 반영하지 않으면 자유도·표준오차가 편향된다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- OD 대신 HbO에서 필터·변환해도 최종 통계에 차이가 없다는 선행연구가 DL-QC 논문에 인용돼 있다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]). 필터를 MBLL 앞에 둘지 뒤에 둘지를 체계적으로 비교한 위키 자료는 Ward 2026의 최적화 결과(고역은 앞, 저역은 뒤) 외에는 없다.

### 7. MBLL — 농도 변환
- CW-NIRS에서는 평균 경로길이를 모른다. (a) 문헌 DPF로 몰 농도(μM)를 보고하거나, (b) DPF 없이 농도 × 경로길이(μM·mm)로 보고한다. 같은 채널도 보정 없이 40 μM·mm, DPF 6·거리 30 mm 보정 시 0.22 μM처럼 크게 달라지므로 **방법·변수·단위를 명시**한다([[yucel-2021-best-practices-for-fnirs]]).
- 위키 사용 예: PPF 6(두 von Lühmann 논문), DPF 6(DL-QC), 개인·위치·파장별 실측 DPF(TD 장비, 14명 평균 5.70–6.40 — [[kirilina-2012-the-physiological-origin-of]]), 경로길이 × DPF = 1로 두고 mM·mm 단위([[gemignani-2023-reproducibility-of-infant-fnirs]]), 연령 의존 DPF([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]] GUI, [[zhou-2026-addressing-arbitrary-choices-of-frequency]], [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]).
- MBLL은 산란이 시간에 따라 변하지 않고, DPF가 파장과 무관하다고 가정한다([[stute-2025-the-fnirs-glossary-project-a]]). DPF는 나이·성별·파장에 따라 다르다(같은 용어집).
- 파장 조합과 흡수 스펙트럼 선택에 따라 장비 간 값이 크게 달라진다. **장비 간 절대값을 직접 비교하지 말고**, 다기관·종단 연구에서는 장비·파장·스펙트럼을 고정하고 보고한다([[kawaguchi-2025-phantom-for-standardization-in-functional]]).

### 8. SS·전신 생리 회귀
- 세부 방법(SS 선택 방식, tCCA 모수, 전신 생리 regressor와 PRF, 전 채널 회귀의 위험)은 [[overview-fnirs-hrf-analysis]] §4에 있다.
- **위치**: 위키의 최근 파이프라인은 대개 SS·생리 신호를 **GLM 안의 nuisance regressor**로 넣는다([[von-luehmann-2020-using-the-general-linear]], [[kelly-2026-evaluating-the-reliability-of-functional]], [[middell-2026-cedalion-tutorial-a-python-based]]). Ward 2026과 Esmaelpoor 2025는 SS 회귀를 별도 전처리 단계로 둔다. ⚠️ 합성 HRF 비교에서 SS를 먼저 빼는 두 단계 방식(adaptive filter → 평균)은 SS에 섞인 HRF까지 지워 반응을 과소추정했고, GLM 안에서 동시에 추정하는 쪽이 R²·MSE 모두 나았다([[gagnon-2011-improved-recovery-of-the]]). 이 근거는 GLM 안 배치를 지지한다.
- **과제에 따라 SS 회귀가 결론을 뒤집는다**: 통증 전기자극은 두피 HbO를 낮춰 SS 회귀 없이 감각운동피질 전체가 "비활성"으로 보였다. finger tapping은 두피 HbO를 올렸지만 영향이 작았다([[yucel-2015-short-separation-regression-improves]]). 자율신경을 움직이는 과제일수록 SS의 필요성이 커진다.
- 교차검증 분석이면 CCA 필터·SS 가중치도 **훈련 fold에서 학습해 테스트 fold에 적용**한다([[von-luehmann-2020-improved-physiological-noise-regression]]).
- Yücel 2021의 핵심 권고: 성인에서 **long-separation 채널만 쓰고 생리 처리를 하지 않은 결과는 보고하지 않는 것이 좋다**([[yucel-2021-best-practices-for-fnirs]]).

### 9. 반응 추정 — epoch 창, 기저선, block average vs GLM
**epoch 창과 기저선 — 위키에 나온 값**

| 출처 | epoch·기저선·평가 창 |
|---|---|
| [[von-luehmann-2020-using-the-general-linear]] | no-GLM 단일시행 −2 ~ +15 s |
| [[von-luehmann-2020-improved-physiological-noise-regression]] | GLM trange −2–17 s, 판정은 기저선 −2–0 s vs 정점 5–10 s |
| [[obrien-2024-ninjanirs-an-open-hardware]] | GLM −2–16 s, 지도는 HRF 5–10 s 평균 |
| [[kirilina-2012-the-physiological-origin-of]] | block 평균을 시작 전 −7 ~ −3 s로 재기저 |
| [[cooper-2012-a-systematic-comparison-of]] | CNR = 정점 7 s 중심 2 s 평균 ÷ 자극 전 5 s 표준편차 |
| [[collins-jones-2024-whole-head-high-density-diffuse-optical]] | −2 ~ +20 s, 통계 창 11–15 s(데이터를 보고 선택) |
| [[gemignani-2023-reproducibility-of-infant-fnirs]] | 자극 시작부터 block 종료 후 15 s까지 |
| [[wu-2022-rapid-learning-of-a]] | 자극 후 6–16 s 평균, 시행별 정점 지연 |
| [[santosa-2018-the-nirs-brain-analyzir]] | FIR 창은 과제 길이보다 약 12–18 s 길게 |

- 위키 해석에 따른 원칙. (1) 창은 HRF가 기저선으로 돌아올 때까지 덮는다(정점 약 6 s, 복귀 약 16 s — [[pinti-2020-the-present-and-future-use]], [[stute-2025-the-fnirs-glossary-project-a]]). (2) 통계 창은 **사전에** 정한다. 데이터를 보고 고르면 순환 분석이 된다. (3) 기저선 구간의 행동 상태(움직임·보챔)가 반응 부호를 바꿀 수 있으므로 기저선 구간의 움직임도 점검한다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
- **block average vs GLM, HRF 기저 선택**: [[overview-fnirs-hrf-analysis]] §2–3. 요약하면 GLM + SS + 유연한 기저가 위키의 기본 처방이다. block average는 전신 생리를 처리하지 못하고, FRESH에서 팀 간 차이를 가장 많이 설명한 선택이었다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- **parametric regressor**: 시행별 반응시간, 배고픔 평정 같은 변수로 진폭이 변하는 regressor를 만들 수 있다. AnalyzIR의 `split_parametric` 기능이다([[santosa-2018-the-nirs-brain-analyzir]]). 배고픔 평정 예시는 그 위키 페이지의 적용 메모다.

### 10. HbO vs HbR 결정
- 상세 근거는 [[overview-fnirs-hrf-analysis]] §6(⭐ HbO 중심 분석 vs HbO+HbR)에 있다.
- 요약: 과제 유발 두피·교감신경 아티팩트는 HbO에 몰린다([[kirilina-2012-the-physiological-origin-of]]). HbO·HbR이 같은 방향으로 크게 움직이면 전신 혼입을 의심한다([[tachtsidis-2016-false-positives-and-false]]). 결과는 HbO와 HbR을 둘 다 보고한다([[yucel-2021-best-practices-for-fnirs]]). HbO 단독 판정(예: [[ward-2026-full-model-optimisation-of-the]]의 block-average 두 t 검정)을 쓰려면 HbR 방향 확인을 2차 조건으로 붙인다. CBSI로 보정한 자료의 HbR은 방향 확인에 쓰지 않는다([[brigadoi-2014-motion-artifacts-in-functional]]).

### 11. 통계 — 1·2수준, 채널 vs ROI, 다중비교, 개인 vs 집단
**1수준(개인)**
- 잔차에 시간상관이 있으면 prewhitening/precoloring을 쓴 GLS를 쓴다. 단일 contrast는 t, 다중 contrast는 F다([[yucel-2021-best-practices-for-fnirs]]). AR-IRLS는 시간상관과 이상치를 함께 다룬다([[santosa-2018-the-nirs-brain-analyzir]]).
- FRESH에서 검정 대상은 GLM β가 69%였다. **84%는 정규성 검정을 하지 않았다**([[yucel-2025-fnirs-reproducibility-varies-with]]).

**2수준(집단)**
- fixed/random/mixed effects 중 무엇인지 명시한다. random effects는 개인 내·개인 간 변동을 모두 반영해 모집단 추론이 가능하다([[yucel-2021-best-practices-for-fnirs]]).
- AnalyzIR은 1수준 공분산으로 가중한 혼합모형을 Wilkinson–Rogers 공식(예: `beta ~ -1 + cond + cond:age + (1|subject)`)으로 지정하고, 채널 간 공간 의존성까지 반영한다. 접촉 불량 채널이 섞인 시뮬레이션에서 공분산 가중 모형의 ROC AUC가 더 높았다([[santosa-2018-the-nirs-brain-analyzir]]). Kelly 2026도 1수준 공분산을 쓴 가중 최소제곱 혼합모형과 강건 회귀를 썼다([[kelly-2026-evaluating-the-reliability-of-functional]]).
- 효과 크기와 신뢰구간을 보고한다([[yucel-2021-best-practices-for-fnirs]]). 채널별 검정력(MDC)을 보고할 수 있다. fNIRS는 probe 위치·머리카락에 따라 채널마다 검정력이 크게 다르기 때문이다([[santosa-2018-the-nirs-brain-analyzir]]).

**채널 vs ROI**
- FRESH에서 통계 공간(channel vs ROI)은 **9개 가설**에서 팀 간 차이를 설명했다(보정 전). 저자들은 실험 전 optode 등록과 해부 정합 후 ROI·voxel 공간으로 옮기라고 권한다. 채널 수준은 공간 변동에 민감하다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 그러나 ROI는 **미묘한 조건 차이를 지울 수 있다.** Kelly 2026에서 2차 > 1차는 12채널에서 유의했지만 ROI 수준에서는 하나도 유의하지 않았다. 반대로 과제 vs 기저선은 ROI에서 더 강하고 넓었다. 저자들은 채널(국소·조건 특이 효과, 개인차)과 ROI(넓은 효과, 집단 재현성)를 함께 쓰는 **혼합 전략**을 권한다([[kelly-2026-evaluating-the-reliability-of-functional]]).
- ROI 검정은 "ROI 신호가 0인가"를 검정할 뿐, 활성이 그 영역에서만 왔는지는 검정하지 않는다([[santosa-2018-the-nirs-brain-analyzir]]).

**다중비교**
- 사전 지식으로 정한 단일 채널·ROI면 미보정 p도 가능하다. 여러 채널·영역이면 Bonferroni, Holm, FDR, effective multiplicity, random field theory, permutation 중에서 고르고 **p값에 보정 종류를 표기**한다([[yucel-2021-best-practices-for-fnirs]]).
- FRESH에서 다중비교 보정을 한 팀은 48%뿐이었다. 64채널에 보정 없이 p = 0.05를 쓰면 평균 **약 3채널이 위양성**일 수 있다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 예: Kelly 2026은 채널 36 × HbO·HbR × 조건 3에 걸쳐 BH-FDR을 적용했다. AnalyzIR의 BH-FDR은 채널·HbO/HbR·조건을 모두 담으면 매우 보수적이라 조건이나 자료형을 나눠 완화할 수 있다([[santosa-2018-the-nirs-brain-analyzir]]).

**개인 수준 vs 집단 수준 신뢰도**
- FRESH: 집단 수준 가설 7개 중 5개에서 팀의 80% 이상이 같은 결론을 냈다. 개인 수준은 일치도가 낮았고, **SNR이 낮은 피험자에서 더 낮았다**(예: H1 일치율 고SNR 52% vs 저SNR 31%)([[yucel-2025-fnirs-reproducibility-varies-with]]). 같은 데이터에서 "어느 참가자가 활성인가"에 대한 FRESH 전문가 그룹 간 Krippendorff's α는 0.14였다([[ward-2026-full-model-optimisation-of-the]]).
- Kelly 2026(재검사 2–4주): 개인 활성 ICC는 과제 vs 기저선 **0.18**, 조건 차이 대비 **0.13**이었다. 반면 집단 ROI 패턴은 r = .87로 안정적이었다. 차이 점수는 측정 오차가 누적되므로 조건별 β가 더 신뢰할 만하다([[kelly-2026-evaluating-the-reliability-of-functional]]).
- 기능 연결성은 개인 수준에서도 매우 안정적이었다(r ≈ .70–.74). 그러나 1차·2차 조건의 연결성 행렬이 r = .997로 같았다. 안정적인 생리·뇌외 신호가 신뢰도를 부풀릴 수 있다는 Sinfield 2025의 경고가 적용될 수 있다([[kelly-2026-evaluating-the-reliability-of-functional]]).
- **개인 내 다세션 검출 재현성**: 4명 × 10–11 세션의 강한 시각·운동 과제에서 기대 영역 검출은 84.5 ± 15.7%(1명 제외 시 91.3 ± 9.4%)였다. 그러나 세션 쌍 간 유의 영역 Dice는 참가자 평균 0.16–0.43이었고, 한 세션의 비유의가 모든 쌍의 Dice를 20% 깎았다. HbO가 HbR보다 PVA가 높았다(p = 0.028)([[wagner-2025-reproducibility-of-fnirs-within]]). Kelly 2026의 낮은 ICC와 다른 결론처럼 보이지만, 지표(유의 여부의 반복 vs 진폭 순위 안정성)와 과제 강도가 다르다(위키 해석).
- 과제 유발 전신 변화의 크기는 개인의 심리생리 상태에 크게 좌우되므로 개인 수준 분석도 중요하다. 다중모달 측정으로 **전신 반응이 큰 개인을 찾아 제외**하거나 기저선과 과제 조건의 전신 상태가 비슷한지 검증할 수 있다([[tachtsidis-2016-false-positives-and-false]]).

### 12. 보고 체크리스트(위키 종합)
[[yucel-2021-best-practices-for-fnirs]] Table 1의 37문항을 바탕으로, 다른 위키 페이지의 보강 항목을 붙였다.
- [ ] 참가자: 인구통계, 포함·제외 기준과 적용 시점, IRB, 최종 표본. **피부색·머리카락 표현형**([[kelly-2026-evaluating-the-reliability-of-functional]]이 표준 항목화를 권고). 섭식 관련 특성(BMI·공복 시간 등)은 Yücel 2021 페이지의 적용 메모.
- [ ] 설계: 조건 수, 조건당 block·시행 수, 순서, 길이, 간격, 지시·보상·피드백, 자극 예시와 타이밍 도식.
- [ ] 장비: 제조사, CW/FD/TD, 파장, 출력, 표본화율, optode·채널 수, 거리, **SS 채널 거리·개수·위치**, 정합 방법, 민감도 지도.
- [ ] QC: 지표·임계값·도구, 제외 채널·참가자 수, 채널별 남은 참가자 수, **bad channel reporting card**([[gerloff-2024-nireject-toward-automated-bad]]), SS 채널 QC.
- [ ] 움직임: 탐지 임계값, 보정 방법·변수, 남은 시행 수.
- [ ] 필터·drift: 종류, 차수, 차단 주파수(또는 drift regressor 차수).
- [ ] MBLL: DPF/PPF, 흡수 스펙트럼, 단위.
- [ ] 생리 혼입: SS 회귀 방식, 전신 신호 종류·지연·위상, tCCA 모수.
- [ ] HRF·GLM: 기저 종류와 모수, 모든 regressor, 가중치 추정법(OLS/AR-IRLS), 최종 분석 시행 수, 시간상관 처리.
- [ ] 통계: 검정, 자유도, 효과 크기·CI, 1·2수준 모형, 채널/ROI, 다중비교 보정 종류.
- [ ] 결과: **HbO와 HbR 둘 다** 지도와 시간경과(표준편차 이상), 분포 그림, null 결과, **사전 계획 분석과 탐색적 분석의 구분**.
- [ ] ML: 교차검증 종류, 훈련/테스트 분리 범위(GLM·필터·채널 선택 포함), 분류기 가중치 해석.
- [ ] 공유: 사전등록 URL, 데이터·코드, SNIRF·BIDS([[luke-2025-nirs-bids-brain-imaging-data]]). Cedalion은 실행 중 호출한 방법의 인용을 자동으로 모아 준다([[middell-2026-cedalion-tutorial-a-python-based]]).

### 13. 위키에 나온 파이프라인 순서 비교

| 출처 | 순서 | 비고 |
|---|---|---|
| von Lühmann 2020 §2 "표준 파이프라인"(Ward 2026 페이지에 인용된 형태) | OD → motion correction → temporal filtering → MBLL → short-channel regression → 통계 모형 | [[ward-2026-full-model-optimisation-of-the]]가 외적 타당도 근거로 든 순서 |
| [[von-luehmann-2020-using-the-general-linear]] 실제 검증 | 0.5 Hz 저역(zero-phase Butterworth) → MBLL(PPF 6) → GLM(Gaussian 기저 + 상관 최고 SS + 1차 drift) | 합성 HRF 자료 |
| [[von-luehmann-2020-improved-physiological-noise-regression]] | pruning(SNR 5) → 25 Hz → OD·움직임 시행 제거 → 0.5 Hz 저역 → MBLL(PPF 6) → GLM(tCCA 또는 SS, 3차 drift) | 보조 신호는 z-score |
| **Ward 2026 최적화 결과(실제 FRESH 운동 자료)** | **OD → TDDR → highpass 0.001 Hz → MBLL → lowpass 0.27 Hz → short-channel regression** | 최종 오류 4/10. 고역은 MBLL 앞, 저역은 뒤로 나뉘어 von Lühmann 순서와 완전히 같지는 않음 |
| Ward 2026 최적화 결과(합성 자료) | OD → lowpass 0.13 Hz → TDDR → MBLL | 움직임이 없는 자료인데 TDDR 포함(과처리) |
| FRESH 고경력 5개 그룹([[ward-2026-full-model-optimisation-of-the]] Table 3) | motion correction을 앞에, 어떤 형태든 필터, HR 복원은 GLM + short-channel regression | 10년 넘은 그룹들 사이에도 함수 선택·순서·모수가 달랐음 |
| [[santosa-2018-the-nirs-brain-analyzir]] 기본 | OD → MBLL → 5 Hz 리샘플 → AR-IRLS | 움직임 보정·사전 필터 없음 |
| [[kelly-2026-evaluating-the-reliability-of-functional]] | QT-NIRS 배제 → OD → TDDR → 1.5 Hz → MBLL → AR-IRLS GLM(SS nuisance, canonical) → 가중 혼합모형 → BH-FDR | 응용 연구 |
| [[brigadoi-2014-motion-artifacts-in-functional]] | OD → 저강도 채널 제거 → 움직임 탐지 → 보정 → 재탐지 후 잔여 오염 시행 배제 → 0.01–0.5 Hz → MBLL → block average | 비교 연구 |
| [[middell-2026-cedalion-tutorial-a-python-based]] | SCI·PSP mask → OD → TDDR + wavelet / MBLL → 심박 제거 저역 → GLM(SS 평균 nuisance, Gaussian 기저, AR-IRLS) | 튜토리얼 노트북 |
| [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]] | OD → SCI < 0.5 제외 → TDDR → MBLL → short-channel 회귀 → band-pass 0.035–0.40 Hz | 연결성 분석 |
| [[yu-2025-neural-processing-of-childrens-theory]] | 5 Hz 리샘플 → OD → MBLL → AR-IRLS 계열 GLM | 움직임 보정·SS·band-pass 단계 미기술 |
| [[gagnon-2011-improved-recovery-of-the]] | 농도 → 0.01–1.25 Hz 대역통과 → SS(1 cm)·Gaussian 기저 동시 추정(Kalman + RTS smoother) → 0.5 Hz 저역 → drift 없는 GLM | 방법 논문, 합성 HRF |
| [[barker-2013-autoregressive-model-based-algorithm]] | OD → MBLL → (전처리 없음) → AR(P)-IRLS GLM(FIR 또는 canonical) | 방법 논문, AnalyzIR 기본 순서의 원형 |
| [[yucel-2015-short-separation-regression-improves]] | 채널 제외(80 dB 미만·140 dB 초과) → OD → MBLL(PPF 6) → 움직임 시행 배제 → GLM(Gaussian 기저 + 상관 최고 SS, OLS) | 실제 과제, HOMER2 |
| [[wagner-2025-reproducibility-of-fnirs-within]] | OD → TDDR → MBLL → 기저선 PCA(SS 대체) → AR-IRLS GLM(canonical) → 잔차 분산 bad channel 제거 → BH-FDR → MNE source localization | 개인 내 다세션, SS 없음 |

- 공통 골격(위키 해석): OD가 처음이고, MBLL은 중간이며, 생리 회귀와 통계는 끝에 온다. 크게 갈리는 지점은 세 곳이다. (1) 움직임 보정을 할지(Cooper·Brigadoi), 하지 않고 robust 통계로 대신할지(Santosa). (2) 필터를 쓸지, GLM drift regressor로 대신할지. (3) SS 회귀를 GLM 안에 넣을지(von Lühmann·Kelly·Cedalion), 별도 전처리 단계로 둘지(Ward·Esmaelpoor).
- Ward 2026은 파이프라인을 자동으로 찾을 수 있음을 보였다. 그러나 그 비용 함수는 가설과 맞는 HbO 활성을 보상한다. 그래서 본 가설 자료에 맞춰 최적화하지 말고, **독립 localizer나 별도 자료로 정한 뒤 고정하고 사전등록**한다는 것이 위키 페이지의 해석이다([[ward-2026-full-model-optimisation-of-the]]).

### 14. 자연주의·연속 자극의 event-level GLM
- **Yu 2025의 틀**: 아동 51명이 *이상한 나라의 앨리스* 1장(12.4분)을 듣는 동안, **단어마다 붙인 속성**을 canonical HRF와 합성곱해 GLM regressor로 썼다. 속성은 정신상태 단어 여부와 GPT-2 surprisal이다. 통제 regressor로 word rate(모든 단어 = 1)와 word frequency를 함께 넣었고, 초점 대비는 정신상태 단어 − 지각 단어였다. 개인 GLM은 AR 사전백색화 + 가중 최소제곱이었고, 집단은 LMEM, FWE 보정이었다. 세션 중단 0명, 움직임 배제 0건이었다([[yu-2025-neural-processing-of-childrens-theory]]).
- **한계**(같은 페이지): short-separation·전신 생리 회귀가 없고 HbO 중심이다. 단어 사건이 초 단위로 촘촘해 합성곱 regressor 간 공선성이 클 수 있는데 상관이 보고되지 않았다. 사건 수도 본문에 없다. power 분석은 같은 자료로 한 사후 분석이다.
- **비슷한 접근**: [[concept-diffuse-optical-tomography|HD-DOT]] 영화 시청에서 평가자 3명이 1 s 단위로 이진 코딩한 feature(말소리·얼굴·손)를 canonical HRF와 합성곱해 voxel별로 상관을 냈다([[fogarty-2025-functional-brain-mapping-using]]).
- **사건 시점을 모를 때**: 자연 상황에서는 비디오 코딩이 느리고 부정확하다. AIDE는 전처리된 fNIRS 패턴에서 사건 onset·지속시간을 찾는 brain-first 방법이다([[pinti-2020-the-present-and-future-use]]). 성능 검증 자료는 위키 자료 없음.
- **섭식으로 옮기면(위키 해석)**: 요리 영상·음식 광고·식사 장면 안의 사건(음식 등장, 음식 단어, 한 입 먹는 순간)을 프레임·초 단위로 코딩해 regressor로 쓸 수 있다. 이때 (1) 시각 변화량·소리·말소리 같은 저수준 통제 regressor를 함께 넣고, (2) regressor 간 상관(VIF)을 보고하고([[scholkmann-2022-systemic-physiology-augmented-functional]]의 다중공선성 경고), (3) Yu 2025에 없던 SS·전신 생리 regressor를 추가한다. 반복 시행 과제가 어려운 아동·임상군 음식 cue 연구에 특히 맞는 설계다.

### 15. 섭식 cue·식사 과제 적용 체크리스트
위키 원문은 섭식 과제를 직접 다루지 않는다. 아래는 위키 근거를 섭식 과제에 옮긴 **위키 해석**이고, 근거 페이지를 함께 적었다.

**A. 씹기·삼키기·턱 움직임**
- [ ] 소리 내어 말할 때의 턱 움직임은 optode를 밀어 **자극 후 첫 1–2 s에 몰리는 느린 아티팩트**를 만들었다. 이 아티팩트는 HRF와 상관되고 크기가 피질 반응과 비슷하며, **채널 특이적이고 가장 앞쪽 채널에 흔했다.** 머리숱이 적어 홀더가 단단히 고정된 사람은 덜했다([[brigadoi-2014-motion-artifacts-in-functional]]). 씹기는 같은 성질의 아티팩트를 낼 가능성이 크다(그 페이지의 해석).
- [ ] 보정은 시행 배제 대신 **wavelet 계열**을 1순위로 둔다. 탐지 기반 spline은 이런 아티팩트를 놓친다. PCA 97%는 HRF를 지울 수 있다. CBSI는 HbR을 만들어 내므로 피한다([[brigadoi-2014-motion-artifacts-in-functional]]).
- [ ] 이 악물기·눈썹 올리기는 혈류 변화를 일으키는 혼입원이다([[yucel-2021-best-practices-for-fnirs]]). fNIRS 신호 성분에는 **측두근 활동에 따른 근육 유발 변화**도 있다([[scholkmann-2022-systemic-physiology-augmented-functional]]). 씹기는 측두근을 쓰므로 측두 채널 해석에 특히 주의한다(위키 해석).
- [ ] **머리 가속도계**를 붙여 regressor로 쓴다. 앉아서 하는 실험에서도 성능을 올렸다([[von-luehmann-2020-improved-physiological-noise-regression]]). ninjaNIRS처럼 IMU를 장비에 내장할 수도 있다([[obrien-2024-ninjanirs-an-open-hardware]]).
- [ ] 설계(위키 해석): cue 제시 구간과 섭취 구간을 시간상 분리하고, 섭취 구간은 별도 regressor(지속 시간 반영)로 모델링한다. cue 반응 분석 창에 씹기 구간이 들어가지 않게 한다. 삼키기 자체의 fNIRS 아티팩트 특성은 위키 자료 없음.

**B. 자율신경·두피 혈류**
- [ ] 이마 혈류에 영향을 주는 요인으로 **미각 자극**, 인지·사회 스트레스, 정서가 인용된다. 과제 유발 교감신경 반응이 두피 정맥 혈액량을 바꾸고, 그 HbO 변화가 과제와 시간 동기돼 있어 필터로 걸러지지 않는다([[kirilina-2012-the-physiological-origin-of]]).
- [ ] 이마 내측(콧뿌리 부근 정맥 합류부) 채널이 특히 취약했다. SS를 정맥 근처에 두고, HbR을 함께 보고하고, 피부전도·심박·혈압을 함께 기록한다([[kirilina-2012-the-physiological-origin-of]]).
- [ ] 단순 시각 자극에서도 PFC [O₂Hb]의 장기 추세가 PETCO₂(r = 0.711)·MAP(r = 0.520)와 상관했다. 식사는 호흡을 바꾸므로 **capnograph(PETCO₂)**를 넣는다([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- [ ] 자율신경 반응의 **방향은 자극 종류·강도에 따라 다르다**(통증 orienting 반응은 두부 혈관 수축·심박 감속, finger tapping은 두피 HbO 증가·심박 증가). SS 회귀 없이 낸 음식 cue "비활성/활성"은 부호부터 의심하고, SS 채널 자체의 과제 반응을 그림으로 보고한다([[yucel-2015-short-separation-regression-improves]]).
- [ ] 대조 조건을 각성 수준까지 맞춘다(예: 음식 vs 각성을 맞춘 비음식 cue)([[kirilina-2012-the-physiological-origin-of]]). 전신 반응이 큰 개인을 찾아 따로 다루거나 제외 기준을 사전에 정한다([[tachtsidis-2016-false-positives-and-false]]).
- [ ] 장시간 식사 과제에서는 optode 압박의 통증이 자율신경을 자극할 수 있으니 착용감을 관리한다([[tachtsidis-2016-false-positives-and-false]]). 머리 캡 무게(HD 장비 910 g — [[obrien-2024-ninjanirs-an-open-hardware]])도 고려한다.

**C. 상태·지시**
- [ ] 공복·포만 상태, "먹고 싶은 정도 평가" vs 수동 시청 같은 지시, 실제 음식 보상 여부를 기록·보고한다. 이 항목들은 동기·주의를 바꾸는 조건이다([[yucel-2021-best-practices-for-fnirs]] 페이지의 적용 메모).
- [ ] 같은 세션 안에서도 반응이 바뀐다(전반·후반 공간 패턴 차이, 재검사 시 진폭 감소 — [[kelly-2026-evaluating-the-reliability-of-functional]]). 식사가 진행되며 배고픔이 바뀌는 과제는 시간 효과를 모형에 넣는다(위키 해석). 시행별 배고픔 평정은 parametric regressor로 넣을 수 있다([[santosa-2018-the-nirs-brain-analyzir]]).

**D. QC·분석**
- [ ] SS 채널 포함 복수 지표 QC와 reporting card를 쓴다([[gerloff-2024-nireject-toward-automated-bad]]). DL-QC를 쓰면 과제 HbO 급증이 저품질로 분류되는지 확인한다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]).
- [ ] GLM + SS(가능하면 tCCA·전신 생리) + 유연한 HRF 기저 + AR-IRLS로 분석하고, HbO+HbR을 보고한다([[overview-fnirs-hrf-analysis]]).
- [ ] 음식 cue 디코딩의 정확도는 자율신경 성분이 부풀릴 수 있다. GLM·채널 선택까지 교차검증 안에 넣는다([[von-luehmann-2020-using-the-general-linear]], [[yucel-2021-best-practices-for-fnirs]]).
- [ ] 1수준 GLM은 OLS가 아니라 AR-IRLS(또는 prewhitening + robust 회귀)로 푼다. OLS의 명목 p = 0.05는 실제 위양성률 32–43%였다([[barker-2013-autoregressive-model-based-algorithm]]).
- [ ] DTx·신경조절 **전후 반복 측정**이면 세션마다 optode 위치를 디지타이즈하고 source/ROI 공간에서 비교한다. 1 cm 이동이 시각 HbO Dice를 0.22 낮췄다. 같은 세션에 강한 localizer(체커보드·finger tapping)를 넣어 측정 품질을 확인한다([[wagner-2025-reproducibility-of-fnirs-within]]).
- [ ] 비만·DTx 반응자 판정처럼 **개인 수준 주장**은 신중히 한다. 차이 점수의 재검사 ICC는 0.13이었고([[kelly-2026-evaluating-the-reliability-of-functional]]), 개인 수준은 팀 간 일치도 낮았다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- [ ] 비만·당뇨·고혈압 집단은 NVC가 다를 수 있다. NVC 감소 질환 목록에 제2형 당뇨와 고혈압이 있다([[scholkmann-2022-systemic-physiology-augmented-functional]]). 집단 비교에서 반응 차이를 신경 차이로만 해석하지 않는다. 자율신경 조절의 집단 차이도 주의 대상이다([[kirilina-2012-the-physiological-origin-of]]).

**E. 사전등록·검증**
- [ ] 파이프라인·판정 임계값·ROI·분석 창을 **독립 localizer나 별도 자료로 정한 뒤 고정하고 사전등록**한다. 본 가설 자료에 맞춰 최적화하지 않는다([[ward-2026-full-model-optimisation-of-the]]).
- [ ] 투명성·데이터·코드 공유를 하고, 가능하면 ground truth를 아는 합성 자료로 파이프라인 정확도를 검증한다. 일치가 정확도를 뜻하지는 않는다([[yucel-2025-fnirs-reproducibility-varies-with]]). 자기 resting 자료에 합성 HRF를 넣어 파이프라인이 반응을 되찾는지 시험하는 증강 모듈이 Cedalion에 있다([[middell-2026-cedalion-tutorial-a-python-based]]).
- [ ] 사전 계획 분석과 탐색적 분석을 구분해 보고하고, null 결과도 보고한다([[yucel-2021-best-practices-for-fnirs]]).

### 16. 위키 공백과 페이지 간 불일치
**위키 자료 없음**
- 음식 cue·식사·씹기·삼키기를 fNIRS로 잰 원 연구와, 그 아티팩트를 직접 비교한 연구.
- TDDR의 원리와 다른 움직임 보정법과의 비교 성능.
- event-related fNIRS의 최적 ISI·시행 수를 정량적으로 제시한 연구(Kelly 2026의 block 수 분석과 설계 사례만 있음).
- 가변 block 길이가 두피 아티팩트를 줄이는지에 대한 검증(Kirilina 2012가 미검증으로 명시).

**페이지 간 불일치**
- **움직임 보정 권고**: 일상적으로 보정하라([[cooper-2012-a-systematic-comparison-of]], [[brigadoi-2014-motion-artifacts-in-functional]]) vs 보정 없이 robust 통계([[santosa-2018-the-nirs-brain-analyzir]]). 또 spline은 Cooper에서 최고였지만 Brigadoi에서 거의 효과가 없었다(§5).
- **SCI 평가**: NiReject 비교에서 ROC-AUC는 공동 1위였지만 precision은 낮았다([[gerloff-2024-nireject-toward-automated-bad]]). DL-QC hold-out에서는 Dataset 2에서 DL-QC와 SCI의 오류 양상 차이가 유의하지 않았다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]). 같은 지표가 연구마다 다르게 평가된다.
- **"표준 파이프라인과 거의 같다"**: Ward 2026의 최적 해는 필터링을 MBLL 앞뒤로 나눴다. 반면 von Lühmann 순서는 temporal filtering을 한 단계로 MBLL 앞에 둔다. Ward 페이지는 "강한 외적 타당도"라는 표현이 과하다고 본다([[ward-2026-full-model-optimisation-of-the]]).
- **FRESH 팀 수**: 38개 팀([[yucel-2025-fnirs-reproducibility-varies-with]]) vs Cedalion 원문의 "35개 국제 팀"([[middell-2026-cedalion-tutorial-a-python-based]]). 데이터셋별 제출 수가 35개였던 것과 관련 있을 수 있다(FRESH 페이지: 데이터셋별 35개). Ward 2026은 FRESH를 "Yücel et al. 2024"로 인용한다.
- **최적 데이터 양**: Kelly 2026 안에서 "약 7분"과 "약 9 block(약 8분)"이 섞여 있다.
- **SS 거리 기준**: 성인 8 mm / 8.4 mm / ≤ 1 cm / < 10 mm / < 15 mm, 영아 4–5 mm vs 2.15 mm vs 0.2 cm([[overview-fnirs-hrf-analysis]] §4). ninjaNIRS는 19 mm 채널을 SS로 썼다.
- **움직임 보정 vs AR-IRLS(원 논문 추가)**: [[barker-2013-autoregressive-model-based-algorithm]]은 "AR-IRLS면 보정 필요 여부를 판단할 필요 없다"고 주장하지만, 같은 논문이 shift에서는 type I 과대추정을 보고하고 shift 전처리 제거를 권한다. 검출(ROC) 지표에서는 spline·wavelet + OLS가 이득이 없었고, HRF 복원 지표([[cooper-2012-a-systematic-comparison-of]], [[brigadoi-2014-motion-artifacts-in-functional]])에서는 보정이 이득이었다.
- **시행 배제**: [[yucel-2015-short-separation-regression-improves]]는 움직임 시행을 배제했다. Cooper 2012에서는 배제가 보정 안 함보다 낫지 않았다.
- **HbO 재현성**: [[wagner-2025-reproducibility-of-fnirs-within]]은 HbO가 HbR보다 재현적이라 보고하지만(SS 없음), HbO는 두피·자율신경 혼입을 가장 많이 받는다([[overview-fnirs-hrf-analysis]] §6.3, §9).
- **SS 회귀 위치**: GLM 안 동시 추정이 두 단계보다 낫다([[gagnon-2011-improved-recovery-of-the]]) vs 별도 전처리 단계([[ward-2026-full-model-optimisation-of-the]], [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]).
- **hub 갱신 필요**: [[concept-fnirs]]의 "위키 공백" 절은 Tachtsidis 2016과 Brigadoi 2014가 미수록이라고 적고 있지만, 둘 다 현재 위키에 있다.

## 관련 페이지
- [[overview-fnirs-hrf-analysis]] — 짝 페이지. HRF 모양·기저 선택, nuisance regression 세부, 단일시행 β, **⭐ HbO 중심 분석 vs HbO+HbR**(Ward 2026 판정기 상세).
- [[concept-fnirs]] — fNIRS hub.
- [[yucel-2021-best-practices-for-fnirs]] — 설계·전처리·통계·보고 체크리스트의 기준 문헌.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — FRESH. pruning·HRF 추정·통계 공간·다중비교가 결과를 가른다는 근거.
- [[ward-2026-full-model-optimisation-of-the]] — 최적화된 파이프라인 순서, 사전등록 논거, HbO 단독 판정기.
- [[von-luehmann-2020-using-the-general-linear]] · [[von-luehmann-2020-improved-physiological-noise-regression]] — GLM + SS, tCCA, 가속도계, 교차검증 안의 전처리.
- [[kirilina-2012-the-physiological-origin-of]] · [[tachtsidis-2016-false-positives-and-false]] · [[scholkmann-2022-systemic-physiology-augmented-functional]] — 자율신경·두피 혼입과 SPA-fNIRS.
- [[cooper-2012-a-systematic-comparison-of]] · [[brigadoi-2014-motion-artifacts-in-functional]] · [[santosa-2018-the-nirs-brain-analyzir]] — 움직임 보정 비교와 robust 통계 대안.
- [[barker-2013-autoregressive-model-based-algorithm]] — AR-IRLS 원 논문, OLS 위양성 32–43%, 움직임 보정 없이 robust 통계 입장의 근거.
- [[gagnon-2011-improved-recovery-of-the]] · [[yucel-2015-short-separation-regression-improves]] — SS 회귀를 GLM 안에서 동시에 추정해야 하는 이유, 과제마다 다른 자율신경 반응과 HbO 부호 반전.
- [[wagner-2025-reproducibility-of-fnirs-within]] — 반복 세션의 optode 정합, source vs 채널 재현성, 기본 head model.
- [[gerloff-2024-nireject-toward-automated-bad]] · [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]] — 채널 QC 자동화와 reporting card.
- [[kelly-2026-evaluating-the-reliability-of-functional]] — block 수, 채널 vs ROI, 개인·집단 신뢰도, 피부·머리카락.
- [[yu-2025-neural-processing-of-childrens-theory]] · [[fogarty-2025-functional-brain-mapping-using]] · [[pinti-2020-the-present-and-future-use]] — 연속 자연 자극의 event-level GLM, brain-first 사건 탐지.
- [[middell-2026-cedalion-tutorial-a-python-based]] · [[obrien-2024-ninjanirs-an-open-hardware]] · [[luke-2025-nirs-bids-brain-imaging-data]] — 분석 도구, HD 장비와 IMU, 데이터 표준.
- [[stute-2025-the-fnirs-glossary-project-a]] — 움직임 아티팩트·OD·MBLL·SS 채널 정의.
- [[naseer-2015-fnirs-based-brain-computer-interfaces]] — 과거 BCI 전처리(band-pass 중심)와 그 한계.
- [[collins-jones-2024-whole-head-high-density-diffuse-optical]] · [[gemignani-2023-reproducibility-of-infant-fnirs]] · [[gervain-2023-using-functional-near-infrared-spectroscopy]] · [[wu-2022-rapid-learning-of-a]] — 영아 설계·QC·block average 사례.
- [[li-2026-fnirs-guided-neuronavigated-rtms-augments]] · [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]] · [[kawaguchi-2025-phantom-for-standardization-in-functional]] · [[zhou-2026-addressing-arbitrary-choices-of-frequency]] · [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]] — 응용 연구의 필터·DPF·SS 처리 사례, 장비 간 비교 주의.
- [[concept-cue-reactivity]] · [[concept-interoception]] · [[concept-digital-therapeutics]] · [[concept-prefrontal-cortex-feeding]] — 음식 cue 반응, 뇌–몸 결합, DTx, 섭식 관련 전전두 영역.
