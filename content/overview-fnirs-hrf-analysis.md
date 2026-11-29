---
title: fNIRS HRF 분석 — 모델링과 추정
type: overview
created: 2026-11-29
updated: 2026-11-30
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 음식 cue·식사 과제를 [[concept-fnirs|fNIRS]]로 분석할 때 결과를 가장 크게 바꾸는 선택은 세 가지다. 첫째는 **반응 추정 방식**(block average냐 GLM이냐), 둘째는 **HRF 기저**(고정 canonical이냐 유연한 Gaussian/FIR이냐), 셋째는 **어떤 신호로 판정하느냐**(HbO 단독이냐 HbO+HbR이냐)다. FRESH에서 팀 간 결과 차이를 가장 많이 설명한 단계가 앞의 두 가지였고, 참여 팀의 52%는 HbO만 썼다([[yucel-2025-fnirs-reproducibility-varies-with]]).
> - 그런데 과제와 시간이 맞물린 두피·교감신경 아티팩트는 **HbO에 몰린다**([[kirilina-2012-the-physiological-origin-of]], [[tachtsidis-2016-false-positives-and-false]]). 음식 cue·씹기·삼키기는 자율신경과 두피 혈류를 움직이는 조작이다. 따라서 HbO 단독 판정은 섭식 연구에서 위양성 위험이 가장 큰 선택이다(위키 해석).
> - 위키 근거로 정리한 기본값은 다음과 같다. **GLM + short-separation(가능하면 tCCA·전신 생리) regressor + 유연한 HRF 기저 + AR-IRLS**로 추정하고, **HbO와 HbR을 둘 다 보고**한다. 판정에는 "HbO↑·HbR↓ 반대 방향"을 2차 조건으로 둔다. 파이프라인과 판정 기준은 사전등록한다. 실제 처리 순서는 짝 페이지 [[overview-fnirs-event-related-analysis]]에 단계별로 정리했다.

# fNIRS HRF 분석 — 모델링과 추정

## 한 줄 요약
이 페이지는 fNIRS에서 사건 뒤의 혈역학 반응(HRF)을 어떻게 모델링하고 추정하는지를 위키 논문 25편 남짓으로 종합한다. 다루는 내용은 HRF의 모양·시간과 그 예외(영아, 두피 성분), block averaging과 GLM, HRF 기저 선택, nuisance regression, 단일시행 β와 교차검증 누설이다. 가장 비중을 두는 것은 **HbO 단독 분석과 HbO+HbR 분석의 차이**다. 결론은 이렇다. HbO 단독 판정은 흔하다. 그러나 그 근거는 대개 "관행"과 "SNR"이고, 위키의 생리 근거는 HbO가 전신 혼입을 가장 많이 받는 신호라고 말한다. 그래서 HbR을 함께 보고하고 방향을 확인하는 것이 위키 문헌들의 공통 처방이다.

## 핵심 내용

### 0. 그림으로 보기 — HbO 계산 vs HRF 계산
fNIRS 분석에는 계산이 두 번 들어간다. **계산 1(HbO)** 은 표본 하나마다 두 파장의 ΔOD로 ΔHbO·ΔHbR을 푸는 물리 계산이며 자극 시각을 쓰지 않는다. **계산 2(HRF)** 는 HbO 시계열 전체와 자극 시각으로 사건 뒤 반응의 모양·진폭을 추정하는 통계 계산이다. 계산 1의 오차(crosstalk, DPF)는 계산 2로 그대로 넘어가고, 계산 2는 넘겨받은 HbO가 뇌 신호만 담고 있다고 가정할 수 없다.

> [!note] 그림 출처와 한계
> 아래 4장은 위키에 적힌 식과 모수(Ward 2026 double-gamma, Gaussian 기저 σ 0.5 s 등)로 만든 **설명용 시뮬레이션**이다(2026-11-29, Opus 5.5). 실제 실험 자료가 아니다. 그림 2의 흡수계수는 가상값이다(위키에 혈색소 흡수계수 표 없음). 슬라이더로 조작하는 상호작용판은 비공개 아티팩트(https://claude.ai/artifact/Dvb4ygy4DSbvx3nao3mxj1)이며 소유자만 열 수 있다.

**그림 1 — 두 계산의 흐름.** 빛 → ΔOD → MBLL → ΔHbO·ΔHbR(계산 1), ΔHbO + 자극 시각 + 잡음 regressor → block average 또는 GLM → HRF·β → 판정(계산 2). 처리 순서의 근거는 [[overview-fnirs-event-related-analysis]].

![[fig-fnirs-hbo-vs-hrf-1-pipeline.svg]]

**그림 2 — HbO는 두 직선의 교점.** 파장마다 식 하나(평면 위 직선 하나)가 나오고 답은 교점이다. 두 파장의 흡수 비율이 비슷하면 직선이 거의 평행해져, 같은 ΔOD 잡음에서도 오차 SD가 0.05 → 0.21(HbO)·0.42(HbR)로 커지고 HbO·HbR 오차 상관이 −0.99로 묶인다(crosstalk). 근거: mBLL 정의([[stute-2025-the-fnirs-glossary-project-a]]), crosstalk와 파장 보고([[tachtsidis-2016-false-positives-and-false]]), 파장 조합·스펙트럼에 따른 비율 변화([[kawaguchi-2025-phantom-for-standardization-in-functional]]). DPF 오차는 교점 위치가 아니라 크기만 바꾼다([[yucel-2021-best-practices-for-fnirs]]).

![[fig-fnirs-hbo-vs-hrf-2-mbll.svg]]

**그림 3 — HRF는 겹친 반응을 풀어내는 추정.** 사건 간격 16 s에서는 block average와 GLM이 비슷했다(참 반응과 상관 0.96 vs 0.94). 간격 8 s에서는 앞 사건 반응이 기저선·정점에 섞여 block average가 무너졌고(상관 0.38) GLM은 모양을 되찾았다(0.96). 간격 16 s에서 GLM이 약간 더 흔들린 것은 기저 37개를 적은 시행으로 푼 결과로, §7 표의 "유연한 기저는 시행이 적으면 분산 증가"와 맞는다(위키 해석). 근거: §2, [[von-luehmann-2020-using-the-general-linear]], [[von-luehmann-2020-improved-physiological-noise-regression]].

![[fig-fnirs-hbo-vs-hrf-3-hrf-estimation.svg]]

**그림 4 — HbO 하나로 판정하면.** 판정 규칙 3개(HbO만 / HbO↑·HbR↓ 방향 규칙 / SS·전신 regressor 포함 GLM)를 상황 4개에서 비교했다. PaCO₂ 상승(B)은 정상 반응 모양을 흉내 내 앞의 두 규칙을 모두 속인다([[scholkmann-2022-systemic-physiology-augmented-functional]]). 두 신호가 함께 오르면(C) 방향 규칙이 혼입을 의심할 수 있다([[tachtsidis-2016-false-positives-and-false]]). HbO에만 들어간 과제 동기 성분(D, [[kirilina-2012-the-physiological-origin-of]]처럼 HbR 불변)은 판정은 맞혀도 HbO 진폭을 1.59 vs 뇌 성분 0.97로 부풀린다. 세 번째 규칙은 regressor가 전신 성분을 완전히 설명하는 이상적 경우이며, 실제로는 SS 회귀가 뇌 신호 일부도 지울 수 있다(§4a 한계 1). 상세 논의는 §6.

![[fig-fnirs-hbo-vs-hrf-4-hbo-only.svg]]


### 1. fNIRS의 HRF — 기대 모양과 시간

**전형적 모양**
- 신경 흥분이 일어나면 혈관이 확장해 CBF·CBV가 대사 요구보다 크게 늘어난다(functional hyperemia). 그 결과 **[HbO]↑, [HbR]↓, [tHb]↑**가 된다([[tachtsidis-2016-false-positives-and-false]], [[pinti-2020-the-present-and-future-use]]).
- 용어집의 정의도 같다. 국소 과산소화 때문에 보통 oxy-Hb가 크게 늘고 deoxy-Hb가 조금 준다. 다만 **부위에 따라 HbR이 변하지 않거나 늘 수도 있고**, HRF 특징은 나이·질환에 따라 달라진다([[stute-2025-the-fnirs-glossary-project-a]]).
- fMRI BOLD와 HbO는 양의 상관, HbR과는 음의 상관이다([[pinti-2020-the-present-and-future-use]]).

**정점 시각 — 위키 안의 값과 그 차이**

| 출처 | 정점·창 | 맥락 |
|---|---|---|
| [[stute-2025-the-fnirs-glossary-project-a]] | 사건 후 **약 6 s(4–8 s)** | 합의 용어 정의 |
| [[huppert-2006-a-temporal-comparison-of-bold]] | 2 s 운동 과제 **실측** HbO **4.0 ± 1.4 s**, HbR **6.0 ± 1.0 s**(개인 차 0–3.6 s) | BOLD·ASL 동시 측정(2026-11-30 추가) |
| [[pinti-2020-the-present-and-future-use]] | **약 5 s** 정점, 약 16 s 기저선 복귀(다른 절에서는 "약 6 s") | 리뷰. 한 논문 안에서 값이 엇갈림 |
| [[cooper-2012-a-systematic-comparison-of]] | 합성 gamma, **peak 7 s**, 길이 20 s | 시뮬레이션 설정 |
| [[von-luehmann-2020-improved-physiological-noise-regression]] | 합성 gamma, **time-to-peak 6 s**, 길이 16.5 s. F-Score 판정 창은 기저선 −2–0 s vs 정점 **5–10 s** | 시뮬레이션 설정 |
| [[santosa-2018-the-nirs-brain-analyzir]] | canonical 기본 **peak 4 s, undershoot 16 s**. gamma 기저는 peak 6 s | 툴박스 기본값 |
| [[ward-2026-full-model-optimisation-of-the]] | double-gamma(A1 = 1, A2 = 0.35, n1 = 6, n2 = 12)로 2 s 자극의 "기대 정점"을 시뮬레이션. **정점이 몇 초인지는 본문에 없음** | 판정기 설정 |
| [[brigadoi-2014-motion-artifacts-in-functional]] | 지표 설계에서 HRF가 **2–4 s에 최대**에 이른다고 가정(AUC ratio = AUC2–4/AUC0–2) | 발화 과제, 짧은 자극 |
| [[kirilina-2012-the-physiological-origin-of]] | 34 s block에서 fMRI 시간 경과가 과제 시작 후 **약 10 s에 plateau** | block 설계 |
| [[collins-jones-2024-whole-head-high-density-diffuse-optical]] | 5–7개월 영아, 9–12 s 자극. 측두 seed HbO 정점 **약 12–13 s**, 분석 창 11–15 s | 영아 block |
| [[obrien-2024-ninjanirs-an-open-hardware]] · [[wu-2022-rapid-learning-of-a]] | HRF 5–10 s 평균 / 자극 후 6–16 s 평균 [HbO] | 분석 창 |

- 이 위키의 해석: "정점 5–6 s"는 짧은 사건 하나에 대한 값이다. 자극이 길어질수록 반응은 겹쳐 더해지므로 block 설계에서는 정점이나 plateau가 더 늦다(Kirilina 약 10 s, Collins-Jones 약 12–13 s). 식사·시식처럼 지속 시간이 긴 사건은 짧은 cue와 같은 창으로 분석하면 안 된다.
- Brigadoi 2014의 "2–4 s 정점" 가정은 용어집의 4–8 s와 맞지 않는다. 그 논문 자료에 특화된 대리 지표라는 점을 원문 페이지도 경고한다.
- 지연(latency)도 결과 변수가 될 수 있다. 신생아 음운 학습에서는 진폭보다 **HbO 정점 지연**이 먼저 바뀌었다([[wu-2022-rapid-learning-of-a]]).

**정형 HRF가 아닌 경우**
- **영아**: 신경혈관 결합이 발달 중이라 어린 영아는 가변적이거나 **반대 방향의 반응**을 보일 수 있다. HbO·HbR의 위상 관계는 생후 나이에 따라 동위상에서 역위상으로 바뀌고, 이 변화는 최소 10개월까지 이어진다. 미숙아에서는 EEG 반응은 정상인데 NIRS 반응이 약한 탈동조도 보고됐다([[gervain-2023-using-functional-near-infrared-spectroscopy]]). 그래서 영아 [[concept-diffuse-optical-tomography|HD-DOT]] 연구는 "영아용 정형 HRF 모수"가 없어 GLM을 쓰지 않았다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
- **질환·생리 상태**: 제2형 당뇨, 고혈압, Alzheimer병 등에서 NVC가 대개 줄어든다. Hypercapnia는 NVC를 약하게 하고, 심폐 체력도 반응 진폭에 영향을 준다([[scholkmann-2022-systemic-physiology-augmented-functional]]). 임상군에서는 병리가 신경혈관 결합과 조직 광학 특성을 모두 바꿀 수 있다([[yucel-2021-best-practices-for-fnirs]]). 비만·당뇨 집단에서 HRF 모양을 정상 성인 canonical로 가정하는 것이 맞는지는 위키 자료 없음.
- **두피 성분의 모양**: 이마 두피 정맥 성분은 과제 block 동안 **계속 감소**하고 휴지 중에 서서히 돌아온다. 전형적 HRF와 다른 모양이다([[kirilina-2012-the-physiological-origin-of]]).
- **기저선 오염**: 영아 감각운동 영역의 "역전 반응"(HbO↓·HbR↑)은 기저선 동안 보채며 움직인 결과로 해석됐다. 대조 구간의 상태가 반응의 부호까지 바꿀 수 있다([[collins-jones-2024-whole-head-high-density-diffuse-optical]]).
- **전신 생리가 만든 가짜 HRF**: 과제 중 PaCO₂가 오르면 [O₂Hb] 큰 증가와 [HHb] 약간 감소라는 **정상 반응 모양을 그대로 흉내 낸다**([[scholkmann-2022-systemic-physiology-augmented-functional]]). 모양만으로 뇌 반응을 판정할 수 없다는 뜻이다.

### 2. 반응 추정 — block averaging vs GLM

**block averaging(시행 평균)**
- 자극 시점에 맞춰 시계열을 잘라 평균한다. HRF 모양에 사전 가정이 없다는 장점이 있다([[yucel-2021-best-practices-for-fnirs]]).
- 그러나 생리 모형이 없어 전신 생리를 처리하지 못한다. FRESH 저자들은 이를 "덜 강건한 방법"이라고 부른다. FRESH에서 HRF 추정 단계는 **block averaging(vs GLM)이 9개 가설**에서 팀 간 결과 차이를 유의하게 설명했다. 다만 47개 회귀에 FDR 보정을 하면 유의한 것이 남지 않으므로 경향으로 읽어야 한다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 위키 안의 사례: Kirilina 2012(과제 전 −7 ~ −3 s로 재기저 + GLM 병용), Cooper 2012·Brigadoi 2014(보정 후 block average), Collins-Jones 2024(−2 ~ +20 s, **데이터를 보고 고른** 11–15 s 창), 영아 메타분석([[gemignani-2023-reproducibility-of-infant-fnirs]]: 자극 시작부터 block 종료 후 15 s까지 평균, GLM·SS 없음), Ward 2026(block 평균 HbO).
- 창을 데이터를 보고 고르는 것은 순환 분석 위험이 있다(위키 해석. Collins-Jones 페이지가 이 점을 지적한다).

**GLM**
- Y = Gβ + E. 설계행렬 G에 HRF regressor, nuisance regressor(SS·생리), drift regressor를 함께 넣고 β̂ = (GᵀG)⁻¹GᵀY로 푼다([[von-luehmann-2020-using-the-general-linear]]).
- 혼입 요인을 자극 반응과 함께 모델링하므로 HRF가 **덜 편향**된다([[yucel-2021-best-practices-for-fnirs]]). 시계열 전체를 써서 평균보다 검정력이 높다([[pinti-2020-the-present-and-future-use]]).
- 정량 근거: 합성 ground truth에서 no-GLM(−2 ~ +15 s 단일시행)의 HRF 상관은 0.73 ± 0.25, GLM with SS는 0.90 ± 0.15였다([[von-luehmann-2020-using-the-general-linear]]).
- 더 이른 근거: 성인 6명 resting 자료 + 합성 HRF에서, SS 회귀와 HRF를 **한 모형에서 동시에** 추정한 방법(static·Kalman)이 "SS를 먼저 빼고 평균하는" 두 단계 adaptive filter보다 R²·MSE 모두 나았다(p < 0.05). 마지막 단계에서 시간 기저 없이 단순 block average를 쓰면 모든 방법의 MSE가 커졌다 → 시간 사전(temporal prior)이 추정 차원을 줄인다([[gagnon-2011-improved-recovery-of-the]]).
- FRESH: 팀의 약 79%가 GLM, 20%가 block averaging을 썼다. 결과가 잘 맞은 팀은 GLM을 더 많이 썼다(92.3% vs 78.3%)([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 단서: **시행을 많이 평균하면 방법 간 차이가 줄어든다.** tCCA 논문에서 SS와 tCCA의 차이는 단일시행에서 컸지만, 시행 평균 HRF의 상관 차이는 유의하지 않았다([[von-luehmann-2020-improved-physiological-noise-regression]]). 시행이 적은 섭식 과제일수록 GLM·nuisance 선택이 결과를 더 바꾼다(위키 해석).

### 3. HRF 기저 선택 — 무엇을 가정하나

| 기저 | 모양 가정 | 위키 사용처 | 비고 |
|---|---|---|---|
| **연속 Gaussian 기저**(σ 0.5 s, 간격 0.5 s) | 매끄러움만 가정, 모양은 자료에서 학습 | [[gagnon-2011-improved-recovery-of-the]](이 σ·간격이 MSE 최소로 최적화된 출처, 0–8 s 15개), [[yucel-2015-short-separation-regression-improves]](−2–20 s), [[von-luehmann-2020-using-the-general-linear]], [[von-luehmann-2020-improved-physiological-noise-regression]], [[obrien-2024-ninjanirs-an-open-hardware]](−2–16 s), [[middell-2026-cedalion-tutorial-a-python-based]] | [[yucel-2021-best-practices-for-fnirs]]가 GLM 보고 예시로 든 설정. FRESH의 "flexible" 범주 |
| **FIR deconvolution** | 모양 가정 없음. bin 폭·수 지정, 창은 과제 길이보다 약 12–18 s 길게 | [[santosa-2018-the-nirs-brain-analyzir]] | `ttest('taskA[2:8s]')`처럼 시간창 대비가 가능 |
| **canonical double-gamma** | 고정 모양. AnalyzIR 기본 peak 4 s, undershoot 16 s, 비율 1/6, 도함수 선택 | [[santosa-2018-the-nirs-brain-analyzir]], [[kelly-2026-evaluating-the-reliability-of-functional]], [[li-2026-fnirs-guided-neuronavigated-rtms-augments]], [[yu-2025-neural-processing-of-childrens-theory]], [[fogarty-2025-functional-brain-mapping-using]] | Kelly는 "10 s가 넘는 block에서 canonical이 ROC 최적"이라는 Santosa 2019를 근거로 들었다 |
| **gamma**(undershoot 없음) | 고정 모양, peak 6 s | [[santosa-2018-the-nirs-brain-analyzir]], [[middell-2026-cedalion-tutorial-a-python-based]](±도함수) | 합성 HRF로도 쓰임(Cooper, tCCA) |
| **AFNI GAM** | 고정 모양 | [[von-luehmann-2020-using-the-general-linear]] | 분석 기저가 아니라 **합성 정답 HRF를 만드는 데** 쓰였다 |
| boxcar(lag 3 s, IRF 5 s), FIR impulse-response(길이가 다른 자기주도 과제), vestibular canonical(40 s 연장), 사용자 정의 canonical | 각각 다름 | [[santosa-2018-the-nirs-brain-analyzir]] | 비선형 GLM으로 canonical 모양 모수를 반복 추정하는 옵션도 있음 |
| **기저 없음(두 시점 비교)** | 기대 정점 시각을 시뮬레이션으로 고정 | [[ward-2026-full-model-optimisation-of-the]] | 반응 모양·지연·HbR 정보를 버림(아래 §6) |

- **선택 원칙**([[yucel-2021-best-practices-for-fnirs]]): 고정 canonical은 모양을 미리 알 때 검정력이 높지만, 쓰려면 정당화가 필요하다. 집단·패러다임·영역 때문에 모양을 모르면 고정 모형은 검정력 손실과 편향을 낳으므로 유연한 기저가 낫다.
- **FRESH의 관찰**: HRF regressor는 FIR부터 canonical까지 6가지 변형이 쓰였다. flexible(vs fixed)과 "기저 없음(block averaging)"이 각각 4개 가설에서 결과 차이를 설명했다(보정 전). 결과가 잘 맞은 팀은 Gamma HRF를 더 많이 썼다(30.8% vs 4.3%). 저자들은 HRF regressor에 대한 **합의가 필요하다**고 썼다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 위키 안에서 두 처방이 엇갈린다. Yücel 2021은 모양을 모르면 유연한 기저를 권하고, FRESH에서 일치도 높은 팀은 고정 Gamma를 더 썼다. 다만 FRESH 과제는 모양이 잘 알려진 운동·청각 과제였으므로 두 결과가 반드시 충돌하지는 않는다(위키 해석).
- **섭식 과제 적용(위키 해석)**: 음식 cue·씹기·삼키기에 대한 HRF 모양과 비만·당뇨 집단의 HRF 모양은 위키 자료 없음. 그래서 유연한 기저(Gaussian 또는 FIR)를 1차 분석으로 두고, canonical은 민감도 분석으로 두는 편이 [[yucel-2021-best-practices-for-fnirs]]의 원칙과 맞는다. 영아에게는 성인 canonical을 쓰지 않는다([[gervain-2023-using-functional-near-infrared-spectroscopy]]).

### 4. Nuisance regression — 무엇을 함께 모델링하나

**(a) Short-separation(SS) regressor**
- 두피층에만 민감한 짧은 채널 신호를 GLM의 nuisance regressor로 넣는다. 선택 방식은 논문마다 다르다. 대상 long 채널과 **상관이 가장 높은 SS 1개**([[von-luehmann-2020-using-the-general-linear]]), **가장 가까운 SS**([[ward-2026-full-model-optimisation-of-the]], [[middell-2026-cedalion-tutorial-a-python-based]]), **SS 평균**([[middell-2026-cedalion-tutorial-a-python-based]] 노트북), SS의 주성분([[yucel-2025-fnirs-reproducibility-varies-with]]에서 일부 팀)이 쓰였다.
- 권장 거리는 위키 안에서 조금씩 다르다.

| 출처 | 성인 | 영아 |
|---|---|---|
| [[yucel-2021-best-practices-for-fnirs]] | < 15 mm, 최적 8 mm | 4–5 mm |
| [[tachtsidis-2016-false-positives-and-false]] | 8.4 mm | 만삭 영아 2.15 mm |
| [[scholkmann-2022-systemic-physiology-augmented-functional]] | ~0.8 cm, 대응 long 채널에서 1.5 cm 이내 | 만삭 영아 0.2 cm |
| [[stute-2025-the-fnirs-glossary-project-a]] | 보통 1 cm 이하 | — |
| [[cooper-2012-a-systematic-comparison-of]] | < 10 mm | — |
| [[gagnon-2011-improved-recovery-of-the]] | 1 cm(실측 배치; 영아는 더 짧게) | — |
| [[yucel-2015-short-separation-regression-improves]] | 0.8 cm(서론 정의는 "1 cm 미만") | — |

- **동시 추정 vs 두 단계**: SS를 별도 전처리로 먼저 빼면 SS에 섞인 HRF 성분까지 지워 반응을 과소추정한다. SS 회귀와 HRF를 동시에 추정하면 이 함정을 피한다. 가중치를 시변으로 둔 Kalman 추정이 정적 추정보다 나았다(전신 간섭은 비정상). SS–long 상관이 낮을 때(0.1 < R² < 0.2) Kalman은 표준 GLM보다 나빠지지 않았지만 adaptive filter는 나빠졌다. 이득은 SS–long 상관이 높은 HbO(평균 R² 0.47)가 HbR(0.22)보다 컸다([[gagnon-2011-improved-recovery-of-the]]). ⚠️ SS 회귀를 별도 단계로 둔 [[ward-2026-full-model-optimisation-of-the]]·[[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]와 대비된다.
- **과제마다 두피 반응의 방향이 다르다**: finger tapping은 SS 채널 HbO를 올렸고(비유의), 통증 전기자극은 유의하게 **내렸다**(두부 혈관 수축). 그래서 SS 회귀 없이 통증 반응은 감각운동피질 전 채널 "비활성"으로 보였고, SS 회귀 뒤 국소화된 양의 HRF가 나왔다. 무해 자극은 SS 없이 유의성이 더 높았지만 관심 영역 밖에 퍼져 있었다 — 유의성 ≠ 타당성. HbR은 SS 회귀로 거의 바뀌지 않았다(유해 vs 무해 p = 0.002 vs 0.003)([[yucel-2015-short-separation-regression-improves]]).

- **한계 1 — 뇌 신호도 함께 지울 수 있다**: 과제 유발 두피 predictor와 뇌 predictor가 r = 0.39로 상관했다. 둘 다 과제에 맞물려 있기 때문이다. 그래서 상관 최소화 방식의 superficial signal regression은 뇌 신호 일부를 제거할 수 있다([[kirilina-2012-the-physiological-origin-of]]).
- **한계 2 — 두피 성분은 균질하지 않다**: 아티팩트는 배출 정맥(특히 콧뿌리 부근 supraorbital·supratrochlear vein 합류부)에 몰렸다. SS 하나가 머리 전체를 대표한다는 가정이 깨질 수 있다([[kirilina-2012-the-physiological-origin-of]]).
- **한계 3 — 나쁜 SS 채널은 회귀로 long 채널을 오염시킨다**: SS를 여러 개 두고 품질 점검 후 나쁜 것을 뺀다([[gerloff-2024-nireject-toward-automated-bad]]).
- **한계 4 — "SS"의 정의가 느슨한 경우**: ninjaNIRS 시연은 19 mm 채널 평균을 SS regressor로 썼다. 위키 기준(< 15 mm)보다 길어 뇌 신호를 포함할 수 있다([[obrien-2024-ninjanirs-an-open-hardware]]).
- 성과: SS 회귀는 시행 간 변동을 줄이고 단일 피험자 재현성을 높인다([[yucel-2021-best-practices-for-fnirs]], [[scholkmann-2022-systemic-physiology-augmented-functional]]). FRESH에서 GLM 사용자의 약 71%가 SS 또는 그 주성분을 regressor로 넣었다([[yucel-2025-fnirs-reproducibility-varies-with]]).

**(b) GLM with tCCA**
- SS·혈압·PPG·호흡·머리 가속도계를 시간 지연까지 붙여(temporal embedding) 정규화 CCA로 묶고, 정준상관이 임계값을 넘는 성분만 regressor로 쓴다. 이렇게 하면 시간 지연을 둔 비순간적 결합도 모델링할 수 있다([[von-luehmann-2020-improved-physiological-noise-regression]]).
- 권장 모수: 전역 최적은 Δt 0.08 s, τ_D 3 s, ρ_thresh 0.3이고, 권장 영역은 1.5 s ≤ τ_D ≤ 4 s, ρ_thresh ≤ 0.5다.
- 이득: 저CNR 단일시행에서 가장 크다. HRF 20% 조건의 HbO F-Score가 3.25배가 됐다. 보조 신호를 다 못 모으면 **SS + 가속도계** 두 가지만으로 최적치의 4% 이내에 도달한다.
- 대가: **위양성률이 올라간다.** FPR(HbO/HbR)은 tCCA 최적 1이 14%/17%, GLM with SS가 4%/5%였다. 연구 목적에 맞춰 TPR–FPR 절충점을 고르라는 것이 저자 권고다.

**(c) 전신 생리 regressor(SPA-fNIRS)**
- 심박·호흡·평균 동맥압·PETCO₂·SpO₂·피부전도를 함께 재서 GLM regressor로 쓴다. SS와 전신 신호는 **공유 성분과 각자 고유 성분**을 가지므로 둘을 함께 쓰면 제거가 개선된다([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- 주의점 세 가지([[scholkmann-2022-systemic-physiology-augmented-functional]]). (1) 공변량끼리 상관하면 GLM이 불안정하다. VIF로 진단하고 Ridge·Lasso를 쓴다. (2) 전신 신호를 그대로 넣지 말고 physiological response function(PRF)과 합성곱하는 것이 중요할 수 있다. 그러나 **SPA-fNIRS용 일반 PRF는 아직 발표되지 않았다.** (3) 표준 절차가 아직 없다.
- Kirilina 2012는 fMRI 두피 정맥 신호에서 모양을 가져온 cosine 함수를 extracranial predictor로 썼다. 저자들은 "피부의 HRF"를 확립하면 다른 과제용 skin predictor가 될 것이라고 제안했다. 그런 피부 HRF는 위키 자료 없음.

**(d) 깊이 정보 없는 대안**: 전 채널 평균(global component) 회귀, ICA·PCA가 있다([[yucel-2021-best-practices-for-fnirs]], [[tachtsidis-2016-false-positives-and-false]]). 두피 혈관 구조가 이질적이라 뇌 활동을 지우거나 전신 성분을 덜 지울 위험이 있다. 위키 안에서는 [[rene-2025-prenatal-linguistic-exposure-shapes]]와 [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]가 전 채널 기반 회귀를 썼다. PCA는 group 수준에서는 SS 회귀와 비슷했지만 단일 피험자에서는 차이가 더 컸다([[scholkmann-2022-systemic-physiology-augmented-functional]]). SS가 없는 102채널 머리 전체 자료에서 **기저선 구간 PCA**로 Mayer wave·심박·호흡 정점이 있거나 두피 전체에 고른 성분(세션당 최대 5개)을 빼고, 과제 주파수 성분은 남긴 예가 있다. 저자들은 HbO 과대추정이 없었다고 보지만, 두피 혈류가 비균질하면 이 방법이 덜 효과적이라고 인정한다([[wagner-2025-reproducibility-of-fnirs-within]]).

**(e) Drift와 필터**
- GLM drift regressor로 1차 다항식([[von-luehmann-2020-using-the-general-linear]]), 3차 다항식([[von-luehmann-2020-improved-physiological-noise-regression]], [[obrien-2024-ninjanirs-an-open-hardware]], [[yucel-2021-best-practices-for-fnirs]] 예시), 다항식·Fourier cosine([[middell-2026-cedalion-tutorial-a-python-based]])이 쓰였다.
- 필터 주의점([[yucel-2021-best-practices-for-fnirs]]): 저역 차단이 너무 낮으면 뇌 반응을 지운다(대개 0.5 Hz 이상). 고역 차단이 높으면 block 길이와 겹쳐 반응을 지운다(예: 0.05 Hz 고역 vs 20 s 자극). **호흡과 Mayer wave는 HRF와 같은 대역이라 대역통과로 뺄 수 없다.**

**(f) 시간상관 잡음과 강건 통계 — AR-IRLS**
- fNIRS 잡음은 심박·호흡·혈압 때문에 colored·상관된 잡음이다. 그래서 GLM의 백색·무상관 가정이 깨진다. prefiltering, prewhitening, precoloring 중 하나 이상을 쓰고 방법을 밝힌다([[yucel-2021-best-practices-for-fnirs]]).
- **AR-IRLS**(Barker 2013)는 robust 회귀 → 잔차 AR 모형 → AR 백색화 필터를 수렴할 때까지 반복한다. AR은 시계열 상관을, Tukey bisquare 가중은 움직임의 heavy-tailed 이상치를 다룬다. AnalyzIR 시뮬레이션에서 **OLS는 p = 0.05로 보고했지만 실제 위양성률이 약 30%**였다. AR-IRLS는 움직임이 있을 때도 ROC AUC를 우연 이상으로 유지했다([[santosa-2018-the-nirs-brain-analyzir]]). 이 시뮬레이션은 AR-IRLS의 가정과 같은 AR 잡음으로 만들어 유리할 수 있다는 단서가 있다(같은 페이지의 위키 해석).
- **원 논문(Barker 2013)**: 합성 AR(5) 잡음과 **실제 3–5세 아동 22명의 resting 자료**(4 Hz, 전전두 24채널)에 합성 반응을 넣어 ROC로 검증했다. OLS는 명목 p = 0.05에서 실제 위양성률이 FIR 모형 **33–43%**, canonical 모형 **32–38%**였다(초록: 실제 자료 최대 37% → AR-IRLS 5–9%). AR(1) 백색화만으로는 실제 자료에서 block 17%·event 11%로 부족했다. 실제 자료에서 OLS보다 유의하게 나은 것은 AR(P)-IRLS뿐이었고, spline·wavelet 전처리 + OLS는 type I이 OLS와 비슷했다. 움직임 없는 합성에서도 손해가 없었다. 단 합성 spike·shift에서는 type I을 **과대추정**(보수화)했다. AR 차수는 표본화율이 높을수록 커졌다(실제 자료 중앙값 HbO 7, HbR 5)([[barker-2013-autoregressive-model-based-algorithm]]). 그래서 "실제 자료에도 적용됐다"는 근거는 있지만, 반응은 여전히 합성이다.
- ⚠️ **AR 차수 기준**: 원 논문은 **BIC**, [[santosa-2018-the-nirs-brain-analyzir]] 페이지는 AnalyzIR 구현을 **AIC**로 적는다. 쓰는 구현의 기준을 확인·보고한다.
- AR-IRLS는 시간상관과 이상치만 다룬다. 과제와 시간이 맞물린 자율신경·두피 성분은 이상치가 아니라 체계적 신호라 IRLS로 지워지지 않는다. SS·전신 생리 regressor와 함께 쓴다(위키 해석, [[barker-2013-autoregressive-model-based-algorithm]]).
- FRESH: GLM 사용자 중 AR-IRLS 46%, OLS 33%였다. 필터링으로 생긴 상관도 GLM의 시간상관 추정에 반영해야 한다. 무시하면 자유도와 표준오차가 편향된다([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 위키 응용 연구 중 AR-IRLS를 쓴 예: [[kelly-2026-evaluating-the-reliability-of-functional]], [[wagner-2025-reproducibility-of-fnirs-within]], [[yu-2025-neural-processing-of-childrens-theory]], [[middell-2026-cedalion-tutorial-a-python-based]] 노트북.

### 5. 단일시행 β 특징과 교차검증 누설
- **2단계 절차**([[von-luehmann-2020-using-the-general-linear]]): (1) 훈련 fold에서만 GLM을 풀어 조건·채널별 개인 HRF를 얻는다. 이때 테스트 구간의 샘플은 설계행렬 행까지 0으로 만들어 뺀다. (2) 그 HRF를 regressor로 삼아 각 단일시행의 가중치 **β 하나**를 특징으로 쓴다.
- 이 β는 average·slope·peak·peak-to-peak 특징의 정보를 하나로 통합하고, 특징 선택에서 오는 편향을 줄였다. 분류 정확도는 no-GLM 대비 평균 **+7.4%p**였다(rLDA, fold 안에서 r² 상위 25개 특징 선택).
- **누설 금지 범위**([[yucel-2021-best-practices-for-fnirs]] §3.6.10): 분류기뿐 아니라 **데이터 기반 채널·특징 선택, regressor·필터 학습, GLM**까지 훈련 세트에서만 한다. 자동 변수 선택이 있으면 nested CV를 쓴다. 전체 자료에 GLM·필터를 먼저 적용하면 무효다. Cedalion 튜토리얼도 GLM이 test fold에 적합되지 않게 하는 예제를 싣는다([[middell-2026-cedalion-tutorial-a-python-based]]).
- **두 가지 함정**([[von-luehmann-2020-using-the-general-linear]]). (1) 과제와 시간이 맞물린 전신 성분은 분류 정확도를 **올려 버리지만**, 통제된 패러다임 밖에서는 성능을 급락시킨다. (2) 조건 차이가 없는 채널에서도 학습된 HRF regressor가 고정된 모양을 강제해 위양성을 만들 수 있다. 처방은 훈련 데이터 안에서의 채널·특징 선택이다.
- **과거 BCI 수치를 기대치로 쓰지 말 것**: 2004–2014 fNIRS-BCI는 대부분 band-pass 필터와 HbO의 평균·기울기 특징을 썼고, 분류기는 LDA가 약 45%였다. 표의 정확도(대략 55.7–96.6%)는 교차검증 방식과 전처리 위치가 보고되지 않아 직접 비교할 수 없다([[naseer-2015-fnirs-based-brain-computer-interfaces]]). 그 표 안의 음료 선호 해독(Luu & Chau 2009, n = 9, LDA 약 80%)도 마찬가지다.
- 섭식 적용(위키 해석): 음식 vs 비음식 cue 디코딩은 자율신경 성분이 정확도를 부풀리기 쉬운 조합이다. 정확도와 함께 SS·전신 생리 regressor를 넣었을 때와 뺐을 때의 정확도 차이를 보고하면 이 위험을 드러낼 수 있다.

### 6. ⭐ HbO 중심 분석(HbO 단독) vs HbO+HbR

이 절은 위키에서 가장 많이 엇갈리는 분석 선택을 다룬다. 결론부터 말하면 이렇다. HbO 단독 판정은 흔하고 SNR 면에서 이유가 있다. 그러나 위키의 생리·방법론 근거는 **HbO가 과제 유발 전신·두피 혼입을 가장 많이 받는 신호**라고 일관되게 말한다. 따라서 음식 cue·섭식 과제에서는 HbR을 함께 보고하고 방향을 확인하는 장치가 필수다.

#### 6.1 대표 사례 — Ward 2026의 HbO 단독 block-average 두 t 검정 판정기
[[ward-2026-full-model-optimisation-of-the]]는 파이프라인 전체(함수 선택·순서·필터 차단 주파수)를 PSO로 최적화한 방법론 논문이다. 이 논문의 모든 결과(수렴, "최적" 파이프라인, Krippendorff's α, odds ratio)는 아래 이진 활성 판정기 하나에 달려 있다. 최적화기는 판정기 출력이 가설 벡터와 맞도록 파이프라인을 고른다. 그래서 판정기의 성질이 곧 "최적 파이프라인"의 성질이 된다.

**원문 절차(원문 §5.4, §5.7, §6.3, 위키 페이지 정리)**
1. **전제**: 활성은 국소 신경 발화 → 지연된 HbO 증가와 HbR 감소로 정의한다. HbR 감소까지 정의에 넣었지만, **판정에는 쓰지 않았다.**
2. **신호 선택 — HbO만**: "HbO만 쓸지 HbO·HbR 결합 지표를 쓸지는 오래된 논쟁"이라며 [[tachtsidis-2016-false-positives-and-false]]를 인용한다. 그리고 **"FRESH 연구 다수에 맞춰"** HbO만 쓴다. 이론적 정당화가 아니라 관행 추종이다.
3. **block 평균**: block마다 검정하는 방식과 block 평균 신호로 한 번 비교하는 방식 중, 모든 실험에서 후자를 썼다.
4. **기대 정점 시각**: 2 s 자극 block을 double-gamma(A1 = 1, A2 = 0.35, n1 = 6, n2 = 12)와 합성곱해 정했다. 정점이 몇 초인지는 본문에 없다(그림 점선으로만 표시).
5. **반복측정 t 검정 두 개**: ① 자극 전 vs 기대 정점(정점에서 HbO가 높아야 함). ② 기대 정점 vs 정점 시각의 2배 시점(반응이 돌아오는지 확인). ②는 올라가서 내려오지 않는 drift·계단형 이동을 걸러 주는 장치다. 각 검정은 해당 시점 중심의 **0.5 s 창**(±0.25 s)에서 잰다.
6. **임계값**: **t = 50**. 두 검정을 모두 넘으면 그 채널을 활성(1)으로 둔다. 원문도 이를 "지나치게 단순화된 통계의 (오)용"이라고 인정한다.
7. **ROI 집계**: 우측 운동피질 ROI의 채널 5개 중 **하나라도 활성이면** 그 참가자를 활성으로 둔다. 비용은 가설과의 Hamming 거리다.

**위키 해석 — HbO 단독 판정이 결과에 미치는 영향**(Ward 페이지의 점검을 요약)
- (1) 비용이 HbO 정점만 보므로, HbR이 반대로 움직이는지(전형 패턴) 같이 오르는지(혼입 징후)는 선택 압력을 받지 않는다. "같은 방향이면 혼입 의심"이라는 Tachtsidis의 규칙을 이 판정기로는 적용할 수 없다.
- (2) 최적화가 **혼입을 가장 많이 받는 신호**를 기준으로 이뤄진다(아래 6.3). 이 논문의 합성 잡음 모형도 심박 맥동을 주로 HbO에 넣었다.
- (3) 완충 장치는 실제 데이터 최적 해의 마지막 단계인 short-channel regression뿐이다. 그나마 비용을 줄였기 때문에 선택된 것이지 HbR 검증을 거친 것이 아니다.
- (4) t 검정의 반복 단위가 밝혀져 있지 않다. 8.9 Hz에서 0.5 s 창이면 표본이 약 4–5개이고, 시간 표본은 자기상관이 강하다. 따라서 t = 50을 통상의 유의성으로 읽을 수 없다(위키의 계산·추정).
- (5) "5채널 중 1개" ROI 규칙이 HbO 단독 판정의 위양성 경향을 더 키운다.
- (6) 두 시점의 HbO 값만 비교하므로 GLM의 HRF 전체 모양·지연·HbR 정보를 버린다. FRESH 고경력 그룹들은 HR 복원에 GLM + short-channel regression을 선호했다.
- 추가로, 비용 함수가 "가설과 일치하는 활성"을 보상하므로 최적화는 가설을 확인하는 쪽으로 파이프라인을 고른다. 이 순환성은 원문이 직접 논하지 않는다(위키 해석).

#### 6.2 HbO 단독이 왜 흔한가 — 위키에 나온 이유들
- **관행**: FRESH에서 신호 선택은 **HbO만 52%, HbO+HbR 40%**였다([[yucel-2025-fnirs-reproducibility-varies-with]]). Ward 2026은 이 다수 관행을 근거로 들었다.
- **진폭·SNR**: HbO는 진폭과 SNR이 높고, HbR은 검정력이 낮다([[pinti-2020-the-present-and-future-use]]). Kirilina 2012도 HbR의 한계로 작은 진폭을 든다. DL-QC는 HbR보다 대비·SNR이 높다는 이유로 HbO만 입력으로 썼다([[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]).
- **개인 내 다세션 재현성**: 4명 × 10–11 세션에서 HbO의 PVA가 HbR보다 유의하게 높았다(F(1, 66) = 5.03, p = 0.028). SNR은 비슷했지만 HbO의 유의 범위가 넓어 반복 검출 확률이 높았다. 단 SS 없이 기저선 PCA로 두피 성분을 뺀 자료다([[wagner-2025-reproducibility-of-fnirs-within]]). ⚠️ 재현성이 높다는 것이 뇌 신호라는 뜻은 아니다(§9 불일치).
- **BCI 특징 권고**: Naseer & Hong 2015는 HbO가 HbR·HbT보다 과제 활성 평가에 robust하고, Plichta 2006에서 HbO의 재검사 신뢰도가 더 높았다는 이유로 **HbO 기반 특징을 권했다**([[naseer-2015-fnirs-based-brain-computer-interfaces]]).
- **기타 근거**: BOLD와의 상관이 더 강하다([[rahimpour-jounghani-2025-wearable-fnirs-platform-for]]). 연결성·coherence 패턴이 더 robust했다([[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]]). HbO·HbR hyperscanning 결과가 서로 높게 상관했다([[zhou-2026-addressing-arbitrary-choices-of-frequency]]). 계산 편의를 위해 HbO만 평가했다([[cooper-2012-a-systematic-comparison-of]]).
- **위키 응용 연구 중 HbO 중심**: [[kelly-2026-evaluating-the-reliability-of-functional]](HbR은 보충), [[yu-2025-neural-processing-of-childrens-theory]](HbR은 보충), [[li-2026-fnirs-guided-neuronavigated-rtms-augments]](HbO만), [[rene-2025-prenatal-linguistic-exposure-shapes]](HbR은 보충), [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]](HbO만), [[wu-2022-rapid-learning-of-a]](HbO 진폭·지연). 영아 resting-state 연구 일부도 oxy-Hb만 보고한다([[gervain-2023-using-functional-near-infrared-spectroscopy]]).

#### 6.3 HbO가 가장 오염된다는 근거
- **직접 측정**: 이마 fNIRS의 과제 유발 extracranial 성분은 **HbO(attenuation)에서 4채널 모두 유의**했고(채널 2·3에서 0.18–0.19 µM), **HbR은 어느 채널·신호에서도 유의하지 않았다.** 두피 성분을 보정하기 전의 HbO block 평균은 두피 성분이 지배했다. 생리 기전으로는 과제 → 교감신경 활성(피부전도↑) → 피부 동맥 수축 → 정맥 혈액량 감소가 제시됐고, 피부의 대사 요구는 변하지 않으므로 HbR은 거의 안 변한다([[kirilina-2012-the-physiological-origin-of]]).
- **리뷰의 정리**: [O₂Hb]는 [HHb]보다 전신·두피 과정에 더 강하게 오염된다. 생리적 이유로 교감신경 섬유가 정맥보다 세동맥에 더 많이 분포한다는 점과, 심박 진동이 [O₂Hb]에서 더 뚜렷하다는 점을 든다. 단 **[HHb]가 덜 오염된다고 해서 오염되지 않는다는 뜻은 아니다**([[tachtsidis-2016-false-positives-and-false]]).
- **실제 과제에서 SS 회귀가 HbO만 바꿨다**: 통증 전기자극에서 SS 회귀 없이 HbO는 전 채널 감소(두부 혈관 수축)였고 회귀 뒤 국소 양의 반응이 됐지만, HbR은 회귀 전후 거의 같았다. 저자들은 HbR 변화가 주로 일어나는 세정맥·모세혈관이 자율신경 지배를 받지 않는다는 설명을 제시했다([[yucel-2015-short-separation-regression-improves]]). 또 resting 자료에서 SS–long 상관은 HbO 평균 R² 0.47, HbR 0.22였다([[gagnon-2011-improved-recovery-of-the]]).
- **혼입은 위음성도 만든다**: 두피 HbO가 과제 중 **감소**하는 경우(통증 자극, 인지 과제의 이마 정맥 성분) 뇌 HbO 증가를 가린다([[yucel-2015-short-separation-regression-improves]], [[kirilina-2012-the-physiological-origin-of]]). HbO 단독 판정은 위양성뿐 아니라 부호 반전·위음성 위험도 진다(위키 해석).
- **잡음 회귀 결과**: 저주파 진동·Mayer wave·심장·호흡 진동은 HbO에서 더 두드러진다. 그래서 생리 혼입을 빼는 필터는 HbO를 더 개선했다(실제 시각자극 자료에서 유의 채널 수 개선은 HbO만 유의)([[von-luehmann-2020-improved-physiological-noise-regression]]).
- **재현성 연구의 경고**: HbO는 반응이 크지만 과제 관련 전신 생리 변화에 더 취약해 false discovery가 늘 수 있다([[yucel-2025-fnirs-reproducibility-varies-with]]). HbR은 전신 변화에 더 강하다([[pinti-2020-the-present-and-future-use]]).
- **전형 패턴도 흉내 낼 수 있다**: PaCO₂ 상승은 HbO 큰 증가 + HbR 약간 감소를 만든다([[scholkmann-2022-systemic-physiology-augmented-functional]]). 그래서 "HbO↑·HbR↓가 보였다"는 것만으로 혼입이 없다는 근거가 되지 않는다([[tachtsidis-2016-false-positives-and-false]]).

**HbR 쪽의 한계 — HbR을 볼 때도 주의할 점**
- HbR은 진폭이 작아 검정력이 낮다([[kirilina-2012-the-physiological-origin-of]], [[pinti-2020-the-present-and-future-use]]).
- 파장 조합에 따라 한 chromophore의 실제 변화가 다른 chromophore의 가짜 변화로 나타나는 **crosstalk**가 생길 수 있다. 그래서 사용 파장을 보고한다([[tachtsidis-2016-false-positives-and-false]], [[stute-2025-the-fnirs-glossary-project-a]]). phantom 시험에서는 파장 조합과 흡수 스펙트럼 선택에 따라 한 장비가 ΔHHb·L > ΔO₂Hb·L로 순서까지 뒤집혔다([[kawaguchi-2025-phantom-for-standardization-in-functional]]).
- **CBSI는 HbR 확인 수단이 될 수 없다.** CBSI는 HbR을 HbO의 음의 상수배로 만들어 내므로, 복원된 HbR은 실제 측정과 무관하다([[brigadoi-2014-motion-artifacts-in-functional]]). CBSI를 쓴 자료에서 "HbO와 HbR이 반대 방향"이라는 확인은 정의상 항상 성립한다(위키 해석).
- 영아는 HbO·HbR 위상 관계 자체가 발달 중이라 "반대 방향" 규칙을 성인처럼 적용할 수 없다([[gervain-2023-using-functional-near-infrared-spectroscopy]]).

#### 6.4 결합 분석과 HbR 확인 — 위키의 처방
- **둘 다 보고**: HbO와 HbR을 둘 다 시각화하고 통계를 보고한다. 하나만 보고하면 정당화한다([[yucel-2021-best-practices-for-fnirs]]).
- **방향 규칙**: 둘 다 크게 오르거나 둘 다 크게 내리면 전신 혼입일 가능성이 높다. 신경과학적 결론은 [O₂Hb]·[HHb]의 시간 동역학과 둘의 관계를 모두 고려한 뒤에 낸다. 분석에서는 둘을 **같은 모형에 함께** 넣는 방법도 있다([[tachtsidis-2016-false-positives-and-false]]).
- **HbR 지도**: 아티팩트가 HbO에만 나타났으므로 HbR만으로 활성 지도를 만들면 위양성을 피할 수 있다(진폭이 작다는 대가)([[kirilina-2012-the-physiological-origin-of]]).
- **결합 검정**: AnalyzIR은 HbO·HbR 결합 검정으로 Hotelling T²를 제공한다([[santosa-2018-the-nirs-brain-analyzir]]).
- **여러 지표 활용**: 영아 resting-state에서는 HbO·HbR·totalHb·oxCCO를 모두 쓰자는 제안이 있다([[gervain-2023-using-functional-near-infrared-spectroscopy]]).
- **HbO 중심 판정을 꼭 써야 할 때의 최소 처방**(Ward 페이지의 위키 종합). (1) HbR을 같은 창에서 함께 보고하고, HbO↑·HbR↓ 반대 방향을 2차 판정 조건으로 둔다. (2) short-separation 회귀를 최적화 후보가 아닌 필수 단계로 고정하고, 전신 신호를 함께 기록한다. (3) "올라갔다 돌아오는가" 검사는 고정된 두 시점보다 GLM HRF 추정이나 시간경과 그림으로 한다. (4) 파이프라인·임계값은 독립 데이터나 localizer로 정한 뒤 사전등록한다. (5) 씹기·삼키기처럼 과제와 시간 동기된 움직임·자율신경 반응이 HbO 위양성을 키운다는 점을 고려한다([[ward-2026-full-model-optimisation-of-the]]).

**섭식 과제용 신호 선택 판단표(위키 해석)**

| 상황 | 권장 | 근거 |
|---|---|---|
| 이마·전전두 채널, 음식 cue·시식·갈망 과제 | HbO+HbR 동시 보고, HbR 방향을 2차 조건, SS·전신 신호 regressor 필수 | Kirilina(미각 자극을 이마 혈류 요인으로 인용), Tachtsidis |
| 씹기·삼키기·말하기가 들어간 실제 섭취 | 위와 같음 + HbO 단독 결론 금지, 움직임 regressor(가속도계) | Brigadoi, tCCA 논문 |
| 디코딩·BCI·neurofeedback | HbO·HbR 특징 모두 + SS/생리 regressor 유무에 따른 정확도 비교 | von Lühmann 2020a, Yücel 2021 |
| 집단 수준, 운동·청각처럼 근거가 강한 과제 | HbO 중심도 팀 간 일치가 높았음. 그래도 HbR 보고 | FRESH |
| 영아 | HbO·HbR·tHb 모두 보고, 성인 방향 규칙 적용 주의 | Gervain 2023 |
| CBSI를 쓴 자료 | HbR 방향 확인에 쓰지 않음 | Brigadoi |

### 7. 접근법 비교표

| 방법 | 가정 | 강점 | 위험 | 위키 출처 |
|---|---|---|---|---|
| block average + 고정 창 평균 | 창 안에 반응이 있음, 잡음은 평균으로 상쇄 | 모양 가정 없음, 단순 | 전신 생리 미처리, 창을 데이터 보고 고르면 순환, 시행 적으면 취약 | [[yucel-2021-best-practices-for-fnirs]], [[yucel-2025-fnirs-reproducibility-varies-with]], [[collins-jones-2024-whole-head-high-density-diffuse-optical]], [[gemignani-2023-reproducibility-of-infant-fnirs]] |
| HbO 단독 두 시점 t 검정(Ward 판정기) | 기대 정점 시각을 앎, HbO만으로 활성 판정 | 계단형 이동을 거르는 반응 복귀 검사 | HbR 미사용, t = 50 근거 없음, 자기상관 무시, 느슨한 ROI 규칙, 가설 맞춤 최적화와 결합 | [[ward-2026-full-model-optimisation-of-the]] |
| GLM + 고정 canonical/gamma | HRF 모양을 앎 | 모양이 맞으면 검정력 최고 | 모양이 다르면 검정력 손실·편향(영아, 미지 과제) | [[yucel-2021-best-practices-for-fnirs]], [[santosa-2018-the-nirs-brain-analyzir]], [[kelly-2026-evaluating-the-reliability-of-functional]] |
| GLM + 유연한 기저(Gaussian·FIR) | 매끄러움(Gaussian) 또는 가정 없음(FIR) | 모양을 자료에서 추정, 지연·모양 정보 보존 | 모수가 많아 시행 적으면 분산 증가(위키 해석), 시간창 대비를 사전에 정해야 함 | [[von-luehmann-2020-using-the-general-linear]], [[santosa-2018-the-nirs-brain-analyzir]] |
| GLM + SS regressor | SS가 두피 성분을 대표, 순간 결합 | HRF 복원 0.73 → 0.90, FPR 낮음(4%/5%), 동시 추정이 두 단계보다 나음, 통증 과제의 부호 반전 교정 | 뇌–두피 상관으로 뇌 신호 일부 제거, 정맥 국재, 나쁜 SS가 오염 | [[gagnon-2011-improved-recovery-of-the]], [[yucel-2015-short-separation-regression-improves]], [[von-luehmann-2020-using-the-general-linear]], [[kirilina-2012-the-physiological-origin-of]], [[gerloff-2024-nireject-toward-automated-bad]] |
| GLM + tCCA(다중 보조 신호) | 보조 신호가 fNIRS보다 앞섬, 지연 ≤ 수 초 | 저CNR 단일시행 F-Score 최대 3.25배, SS+가속도계로 4% 이내 | FPR 상승(14%/17%), 인공 주기성, 잡음 큰 보조 신호는 백색잡음 유입 | [[von-luehmann-2020-improved-physiological-noise-regression]] |
| GLM + 전신 생리 regressor(SPA-fNIRS) | 측정한 생리가 혼입을 설명, PRF 적절 | 혼입 제거 + 뇌–몸 상호작용 연구 | 일반 PRF 미발표, 다중공선성, 표준 절차 없음 | [[scholkmann-2022-systemic-physiology-augmented-functional]] |
| AR-IRLS(robust GLM) | 잡음이 AR 과정, 움직임은 이상치 | 위양성 통제(OLS 명목 5% → 실제 약 30%, 원 논문 32–43% 문제 해결), 실제 아동 자료에서 검증 | 시뮬레이션 근거가 같은 AR 가정, 효과크기 개선은 아님, shift 아티팩트에서 type I 과대추정(보수화), 과제 동기 혼입은 못 지움 | [[barker-2013-autoregressive-model-based-algorithm]], [[santosa-2018-the-nirs-brain-analyzir]], [[yucel-2025-fnirs-reproducibility-varies-with]] |
| 단일시행 β + 교차검증 | 훈련 fold의 HRF가 테스트에 일반화 | 특징 통합, 특징 선택 편향 감소, +7.4%p | 전체 자료로 GLM 시 누설, 전신 성분이 정확도 부풀림, 비활성 채널 위양성 | [[von-luehmann-2020-using-the-general-linear]], [[yucel-2021-best-practices-for-fnirs]] |
| 연속 자극 event-level GLM(단어·장면 속성을 HRF와 합성곱) | 사건별 반응이 선형 가산 | 반복 시행 없이 자연 자극, 아동 배제 0명 | regressor 공선성 미보고, SS·생리 회귀 없음 | [[yu-2025-neural-processing-of-childrens-theory]], [[fogarty-2025-functional-brain-mapping-using]] |
| brain-first 사건 탐지(AIDE) | fNIRS 패턴에서 사건 onset을 찾을 수 있음 | 사건 시점을 모르는 자연 상황 | 위키에 성능 검증 자료 없음 | [[pinti-2020-the-present-and-future-use]] |

### 8. 섭식 cue·식사 연구에 옮길 때의 요약(위키 해석)
- **추정**: GLM을 기본으로 한다. HRF는 유연한 기저를 1차로 두고, canonical은 민감도 분석으로 둔다. 짧은 cue와 긴 식사·시식 사건은 서로 다른 regressor(지속 시간 반영)로 모델링한다.
- **Nuisance**: SS(성인 약 8 mm, 이마 정맥 위치 고려, 여러 개)와 머리 가속도계는 최소 장비다. 가능하면 심박·호흡·혈압·피부전도·PETCO₂를 함께 재서 tCCA 또는 생리 regressor로 쓴다. 근거는 [[von-luehmann-2020-improved-physiological-noise-regression]], [[scholkmann-2022-systemic-physiology-augmented-functional]].
- **통계**: AR-IRLS 같은 시간상관·이상치 대응 GLM을 쓴다. 다중비교를 보정한다([[yucel-2025-fnirs-reproducibility-varies-with]]: 참여 팀의 52%가 하지 않음).
- **신호**: HbO+HbR을 보고하고 방향을 확인한다(§6).
- **처리 순서·QC·움직임 보정·보고 체크리스트**는 [[overview-fnirs-event-related-analysis]]에 정리했다.

### 9. 위키 공백과 페이지 간 불일치

**위키 자료 없음**
- 음식 cue·식사·씹기를 fNIRS로 잰 원 연구, 그 과제의 HRF 모양.
- 비만·제2형 당뇨 집단의 fNIRS HRF 모양(NVC 감소 질환 목록에 당뇨·고혈압은 있음 — [[scholkmann-2022-systemic-physiology-augmented-functional]]).
- 영아용 정형 HRF 모수, SPA-fNIRS용 일반 PRF, 피부(두피) HRF.
- Gaussian 기저와 canonical을 같은 자료에서 직접 비교한 위키 논문(FRESH의 범주 비교만 있음).

**페이지 간 불일치**
- HRF 정점: 약 6 s(4–8 s, [[stute-2025-the-fnirs-glossary-project-a]]) vs 약 5 s와 약 6 s가 한 논문 안에 공존([[pinti-2020-the-present-and-future-use]]) vs 2–4 s 정점 가정([[brigadoi-2014-motion-artifacts-in-functional]]) vs canonical 기본 peak 4 s([[santosa-2018-the-nirs-brain-analyzir]]).
- SS 거리: 성인 8 mm / 8.4 mm / ~0.8 cm / ≤ 1 cm / < 10 mm / < 15 mm, 영아 4–5 mm vs 2.15 mm vs 0.2 cm(§4 표). 원문 페이지들도 영아 값 차이를 지적한다. 초기 SS 방법 논문은 정확히 **1 cm**를 썼다([[gagnon-2011-improved-recovery-of-the]]) — Cooper 2012의 "< 10 mm" 정의에는 경계값이다.
- ⚠️ **HbO가 더 재현적 vs HbO가 더 오염됨**: 개인 내 10–11 세션에서 HbO의 검출 재현성이 HbR보다 높았다([[wagner-2025-reproducibility-of-fnirs-within]], SS 없음·PCA 대체). 반면 §6.3의 생리 근거는 HbO가 과제 유발 두피·자율신경 혼입을 가장 많이 받는다고 말한다. 안정적으로 반복되는 전신 성분도 재현성을 높일 수 있으므로(Kelly 2026이 인용한 Sinfield 2025), 두 결과는 "재현성 ≠ 타당성"으로 함께 읽어야 한다.
- ⚠️ **AR-IRLS의 AR 차수 기준**: BIC([[barker-2013-autoregressive-model-based-algorithm]]) vs AIC([[santosa-2018-the-nirs-brain-analyzir]] 페이지의 AnalyzIR 서술).
- ⚠️ **SS 회귀의 위치**: 동시 추정이 두 단계보다 낫다는 근거([[gagnon-2011-improved-recovery-of-the]]) vs SS 회귀를 별도 전처리로 둔 최적화 결과([[ward-2026-full-model-optimisation-of-the]]).
- HbO의 재검사 신뢰도가 더 높아 HbO를 쓰라는 BCI 권고([[naseer-2015-fnirs-based-brain-computer-interfaces]])와, 높은 신뢰도가 안정적인 전신·두피 생리에서 올 수 있다는 경고([[kelly-2026-evaluating-the-reliability-of-functional]]가 인용한 Sinfield 2025)는 서로 긴장 관계다. 신뢰도가 높다는 것이 뇌 신호라는 뜻은 아니다.
- [[concept-fnirs]]의 "위키 공백" 절은 Tachtsidis 2016과 Brigadoi 2014가 미수록이라고 적고 있다. 두 논문은 현재 위키에 있다([[tachtsidis-2016-false-positives-and-false]], [[brigadoi-2014-motion-artifacts-in-functional]]). hub 갱신이 필요하다.
- 움직임 보정을 일상적으로 하라는 권고([[cooper-2012-a-systematic-comparison-of]], [[brigadoi-2014-motion-artifacts-in-functional]])와 보정 없이 robust 통계를 쓰라는 권고([[santosa-2018-the-nirs-brain-analyzir]])가 충돌한다. 목표(HRF 복원 정확도 vs 위양성 통제)가 다르다. 자세한 비교는 [[overview-fnirs-event-related-analysis]].

## 관련 페이지
- [[overview-fnirs-event-related-analysis]] — 짝 페이지. 이 페이지의 HRF 모델링 선택을 실제 처리 순서(설계 → QC → 움직임 보정 → 필터 → MBLL → 생리 회귀 → 추정 → 통계 → 보고)에 배치했다.
- [[concept-fnirs]] — fNIRS hub. 신호 혼입, 혼입 제거 방법의 계보, 재현성.
- [[ward-2026-full-model-optimisation-of-the]] — §6.1의 HbO 단독 block-average 두 t 검정 판정기 원 페이지.
- [[kirilina-2012-the-physiological-origin-of]] — 과제 유발 두피 아티팩트가 HbO에만 나타난다는 직접 근거.
- [[tachtsidis-2016-false-positives-and-false]] — 위양성·위음성 정의, HbO·HbR 방향 규칙.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS, PaCO₂가 정상 HRF를 흉내 내는 문제, PRF.
- [[von-luehmann-2020-using-the-general-linear]] — GLM + SS, Gaussian 기저, 단일시행 β와 교차검증.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — GLM + tCCA, TPR–FPR 절충.
- [[yucel-2021-best-practices-for-fnirs]] — HRF 기저 선택 원칙, prewhitening, HbO·HbR 동시 보고, ML 누설 규칙.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — FRESH. block averaging·HRF regressor·HbO 단독 사용의 실태와 영향.
- [[santosa-2018-the-nirs-brain-analyzir]] — AR-IRLS, 기저함수 목록, Hotelling T².
- [[barker-2013-autoregressive-model-based-algorithm]] — AR-IRLS 원 논문. OLS 위양성 32–43%, 실제 아동 자료 검증.
- [[gagnon-2011-improved-recovery-of-the]] — SS 회귀 + HRF 동시 추정(static·Kalman)의 원형, Gaussian 기저 σ·간격 0.5 s의 출처.
- [[yucel-2015-short-separation-regression-improves]] — 과제마다 다른 자율신경 반응, SS 회귀 없이 통증 반응의 HbO 부호가 뒤집힌 사례.
- [[wagner-2025-reproducibility-of-fnirs-within]] — 개인 내 다세션 재현성, HbO > HbR 재현성(SS 없음).
- [[stute-2025-the-fnirs-glossary-project-a]] — HRF·SS 채널 정의.
- [[pinti-2020-the-present-and-future-use]] — HRF 시간, HbO·HbR의 SNR–혼입 절충, AIDE.
- [[naseer-2015-fnirs-based-brain-computer-interfaces]] — HbO 특징 권고와 과거 BCI 정확도.
- [[gervain-2023-using-functional-near-infrared-spectroscopy]] — 영아의 비정형 HRF.
- [[collins-jones-2024-whole-head-high-density-diffuse-optical]] — 영아 block average, 기저선 오염에 따른 역전 반응.
- [[gemignani-2023-reproducibility-of-infant-fnirs]] — block average 기반 영아 메타분석.
- [[cooper-2012-a-systematic-comparison-of]] · [[brigadoi-2014-motion-artifacts-in-functional]] — 합성 HRF 설정, CBSI의 HbR 문제.
- [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]] — HbO만 쓰는 QC 모형.
- [[middell-2026-cedalion-tutorial-a-python-based]] · [[obrien-2024-ninjanirs-an-open-hardware]] — Gaussian 기저 GLM·tCCA 구현 사례.
- [[kelly-2026-evaluating-the-reliability-of-functional]] · [[yu-2025-neural-processing-of-childrens-theory]] · [[li-2026-fnirs-guided-neuronavigated-rtms-augments]] · [[wu-2022-rapid-learning-of-a]] — HbO 중심 응용 연구 사례.
- [[rene-2025-prenatal-linguistic-exposure-shapes]] · [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]] · [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]] · [[zhou-2026-addressing-arbitrary-choices-of-frequency]] · [[fogarty-2025-functional-brain-mapping-using]] · [[kawaguchi-2025-phantom-for-standardization-in-functional]] — HbO 선택 근거, 전 채널 회귀, crosstalk, canonical feature 회귀 사례.
- [[concept-cue-reactivity]] · [[concept-interoception]] · [[concept-digital-therapeutics]] — 음식 cue 반응, 뇌–몸 결합, DTx 측정으로 이어지는 응용 축.
