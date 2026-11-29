---
title: "Full model optimisation of the processing pipeline in fNIRS (Ward 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Neuroinformatics. Full Model Optimisation of the Processing Pipeline in Functional Near-Infrared Spectroscopy.pdf"
authors: [Robert J. Ward, Gustavo Rodriguez-Gomez, Felipe Orihuela-Espina]
year: 2026
journal: "Neuroinformatics 24(2):20 (2026). DOI: 10.1007/s12021-026-09772-7 (raw 파일은 University of Birmingham 저장소의 peer-reviewed accepted version)"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]] 처리 파이프라인(함수 선택·순서 + filter 차단 주파수 같은 연속 모수)을 하나의 혼합 이산–연속 공간으로 보고, **gradient를 섞은 PSO**로 "주어진 기준을 가장 잘 만족하는 파이프라인"을 찾는 방법론 proof-of-concept다. 합성 데이터에서 20회 중 19회 수렴했다. FRESH 운동 데이터(n = 10)에서는 OD → motion correction → highpass 0.001 Hz → MBLL → lowpass 0.27 Hz → short-channel regression이라는 표준적인 순서를 다시 찾아냈다.
> - **섭식 fNIRS 연구자가 경계할 점**: 이 논문의 비용 함수는 **"가설(예: 반대쪽 운동피질 활성)과 추론된 활성의 불일치"**다. 즉 **가설을 확인하도록 파이프라인을 최적화**한다. 음식 cue 연구에 그대로 쓰면 원하는 결과가 나오는 처리법을 체계적으로 찾는 셈이 되어, 위양성 문제([[tachtsidis-2016-false-positives-and-false]])와 분석 유연성 문제([[yucel-2025-fnirs-reproducibility-varies-with]])를 더 키울 수 있다. 원문은 이 순환성을 직접 논하지 않는다(이 위키의 해석). 쓰려면 **독립 localizer 과제나 별도 데이터로 파이프라인을 정한 뒤 고정**하고, 본 가설 검정에는 사전등록된 그 파이프라인만 써야 한다.
> - 실무에 바로 쓸 수 있는 부분은 최적화 결과가 아니라 **"파이프라인 선택을 명시적 기준과 탐색 공간으로 기록·공개한다"**는 태도다.
> - ⭐ **HbO 중심 분석법이 이 논문의 숨은 핵심 가정이다** (아래 `### ⭐ HbO 중심 활성 판정` 절). 활성은 **block 평균 HbO 한 신호**로만 판정한다. 판정 방식은 "자극 전 vs 기대 정점", "기대 정점 vs 2× 정점 시점" 두 t 검정이고, 각 창은 0.5 s, 임계 t = 50이다. HbR은 최적화 기준 어디에도 들어가지 않는다. 그래서 찾아낸 "최적 파이프라인"은 **HbO에서 가설대로 보이게 만드는 처리법**이다. 위키의 다른 논문들에 따르면 과제 유발 두피·교감신경 아티팩트는 **HbO에 몰린다**([[kirilina-2012-the-physiological-origin-of]], [[tachtsidis-2016-false-positives-and-false]]). 따라서 섭식 과제에 이 방식을 쓰면 **HbR 방향 확인, short-separation 회귀, HbO·HbR 동시 보고**([[yucel-2021-best-practices-for-fnirs]])를 반드시 덧붙여야 한다.

# Full model optimisation of the processing pipeline in functional near-infrared spectroscopy

- **저널/연도**: Neuroinformatics 24(2), article 20 (2026). CC BY. raw 파일은 University of Birmingham 연구 포털의 peer-reviewed version(출판본과 쪽 배치가 다를 수 있음).
- **저자·소속**: Robert J. Ward(교신), Felipe Orihuela-Espina(University of Birmingham School of Computer Science), Gustavo Rodriguez-Gomez(INAOE, 멕시코). Orihuela-Espina는 [[stute-2025-the-fnirs-glossary-project-a]]·[[luke-2025-nirs-bids-brain-imaging-data]]의 공동저자이기도 하다.
- **코드**: https://github.com/ward-compsci/Metric-Tensor-Optimisation (Python 3.11.11, 노트북 CPU i7-13700H + RTX 4060, RAM 16 GB).

## 한 줄 요약
fNIRS 파이프라인 설계가 "장인의 기술"처럼 제각각이라 재현성과 객관적 비교가 어렵다는 문제(FRESH)에서 출발해, 파이프라인 설계를 **full model selection(FMS)** 문제로 정식화했다. 함수 조합 공간을 그래프(Hasse 구조)로, 모수 공간을 연속 공간으로 두고 둘을 함께 탐색하는 **gradient-augmented PSO**를 제안했으며, 그래프 가지치기로 탐색 공간을 1957 노드에서 686 노드로 줄였다. 합성 데이터와 FRESH 운동 과제 데이터로 "그럴듯한" 파이프라인을 찾을 수 있음을 보였다.

## 핵심 내용

### 문제 제기
- 원시 광강도가 HbO·HbR 통계로 바뀌기까지 거치는 함수와 모수의 합성이 **파이프라인**이다. FRESH 연구(원문은 Yücel 등 2024로 인용, 이 위키의 [[yucel-2025-fnirs-reproducibility-varies-with]])에서 **참여 그룹 수만큼 서로 다른 파이프라인**이 나왔다. 저자들은 이를 파이프라인 설계가 체계적 해법이 아니라 "artcraft"라는 신호로 읽는다.
- 여러 파이프라인이 통계적으로 비슷한 결과를 내더라도 비교할 공통 객관 기준이 없다. 실험 데이터에는 ground truth도 없으므로, 가장 많이 반복된 결과가 진실에 가장 가깝다고 가정할 수도 없다.
- 기존 fNIRS 최적화는 채널 선택(PSO·GA), 특정 전처리 개선처럼 **한 단계만** 다뤘다. 단계별 greedy 최적화가 전체 최적으로 수렴한다는 보장은 없다. fMRI 쪽(fMRIPrep, Churchill·Strother·LaConte)은 주로 이산 탐색이었다. ML의 FMS·CASH(Bayesian optimisation, 진화 알고리즘)는 derivative-free 방식이다.
- 저자들의 주장은 "겸손하게" 한정된다: **최적화 기준은 커뮤니티가 정할 일이고, 기준이 주어지면 그에 맞춰 파이프라인을 최적화할 수 있다.**

### 방법
- **정식화**: 함수 집합 F, 합성 공간 A에서 비용 h(a)를 최소화하는 파이프라인 a를 찾는다. **한 파이프라인 안에서 같은 함수는 한 번만** 쓴다(반복을 허용하면 이산 공간이 무한해진다). A = Ã(함수 조합) × Z(이산 모수) × R(연속 모수). 유한 이산 조합 공간에 가중 그래프 거리를 주고 임의의 부분순서(Hasse 그래프)를 부여해 이웃과 "gradient"를 정의한다.
- **최적화**: PSO의 개인 이력 벡터를 **국소 gradient 벡터**로 바꿨다. 이동 = 무작위 vr + 전역 최고 vg + 국소 gradient vl. 이산 공간에서는 그래프 간선 길이를 단계 크기로 한 유한 차분을 쓰고, 입자가 더 나쁜 상태로는 움직이지 못하게 했다.
- **조합 공간의 대수**: 한 번에 함수 하나를 특정 위치에 넣거나 빼는 연산(나머지 순서는 유지). 이산 모수는 증감 연산.
- **비용 함수**: 가설을 이진 벡터 H(채널·ROI별 활성 1/비활성 0)로, 파이프라인의 추론을 Ĥ로 두고 **Hamming 거리(XOR 합)**를 비용으로 쓴다. ROI 수준에서는 "ROI 안 채널 하나라도 활성이면 오류 0"인 don't-care 변형(Eq. 9)을 썼다. 임계 함수를 지나는 gradient는 부호 지시자와 유한 차분으로 근사한다. 연결성(행렬) 가설도 벡터로 펼 수 있다고 한다(시연은 분리형 활성 가설만).
- **활성 판정**: block 평균 **HbO만** 사용. 상세 절차와 함의는 아래 `### ⭐ HbO 중심 활성 판정` 절.
- **함수 도구상자(Table 2)**: f1 광강도→OD, f2 MBLL, f3 4차 Butterworth lowpass [0.05–2.0 Hz], f4 4차 Butterworth highpass [0.001–0.05 Hz], f5 TDDR(motion correction), f6 short-channel regression. 최적화 대상 연속 모수는 **두 필터의 차단 주파수 2개뿐**이고 나머지는 기본값으로 고정했다.
- **제약과 가지치기**: f1과 f2를 반드시 포함하고 f1이 f2보다 앞서야 한다. 6개 함수의 전체 조합 그래프는 **1957 노드, 62,346 간선**이다. 이 불변 조건을 그래프 생성 단계에서 적용해 **686 노드, 2317 간선**으로 줄였다(유효한 해는 잃지 않음). 무처리(null) 해도 포함했다.

### ⭐ HbO 중심 활성 판정 — 단계별 상세 (원문 §5.4, §5.7, §6.3)

이 논문의 모든 결과(수렴 여부, 최적 파이프라인, Krippendorff's α, odds ratio)는 아래의 **이진 활성 판정기** 하나에 달려 있다. 최적화기는 이 판정기의 출력이 가설 벡터 H와 맞도록 파이프라인을 고른다. 따라서 판정기의 성질이 곧 "최적" 파이프라인의 성질이 된다.

**원문이 밝힌 절차**
1. **전제(원문 §5.4)**: 활성은 국소 신경 발화 → 지연된 **HbO 증가와 HbR 감소**(= HR)로 정의된다. 원문은 HbR 감소까지 정의에 넣었지만, 판정에는 쓰지 않았다.
2. **신호 선택 — HbO 단독**: "HbO만 쓸지, HbO·HbR 결합 지표를 쓸지는 오래된 논쟁"이라며 [[tachtsidis-2016-false-positives-and-false]]를 인용한다. 그리고 **"FRESH 논문의 연구 다수에 맞춰"** HbO만 쓴다고 밝힌다. 이론적 정당화가 아니라 **관행 추종**이라는 점이 중요하다.
3. **block 평균**: 판정 방식은 두 가지가 가능하다. (a) block마다 검정해 최소 몇 block이 유의하면 활성으로 보거나, (b) **block 평균 신호**로 한 번 비교한다. 원문은 SNR이 필요할 때 (b)를 쓴다고 하며, **모든 실험에서 (b)를 썼다**.
4. **기대 정점 시점**: 2 s 자극 block을 double-gamma HRF(A1 = 1, A2 = 0.35, n1 = 6, n2 = 12)와 합성곱한 시뮬레이션으로 "기대 최대 반응 시점"을 정했다. 실제 FRESH 데이터에서도 같은 방식으로 실제 자료에 맞췄다. ⚠️ **정점 시각의 숫자(몇 초)는 본문에 적혀 있지 않다**(그림 7·8의 점선으로만 표시).
5. **두 개의 반복측정 t 검정**:
   - 검정 ①: **자극 전(pre-stimulus) vs 기대 정점**. 활성이면 정점에서 HbO가 높아야 한다.
   - 검정 ②: **기대 정점 vs 정점 시각의 2배 시점("post activation")**. 반응이 되돌아오는지를 본다. 원문은 이 검정이 "예상치 못한 신호 이동(signal shift)에서 오는 가짜 활성"을 걸러 준다고 설명한다. 즉 **기저선 drift나 계단형 이동처럼 올라가서 내려오지 않는 신호를 배제**하는 장치다.
   - 각 검정은 해당 시점을 중심으로 한 **0.5 s 창**(±0.25 s)에서 잰다.
6. **임계값**: **t 점수 50**. 두 검정을 모두 넘으면 그 채널을 활성(1)으로 둔다. 원문은 이를 "지나치게 단순화된 통계의 (오)용"이라고 인정하고, 최적화 틀 자체는 판정기 선택과 무관하다고 선을 긋는다.
7. **ROI 집계**: 실제 데이터에서는 우측 운동피질 ROI의 **채널 5개 중 하나라도 활성이면 그 참가자를 활성**으로 둔다(Eq. 9의 don't-care 규칙). 활성 채널이 하나도 없으면 오류 1이다. 코호트 비용은 10명의 오류 합이다(0–10).

**이 위키의 해석 — HbO 단독 판정이 결과에 미치는 영향**
- **(1) 최적화 목표가 HbO 모양이다.** 비용이 HbO 정점만 보므로, HbR이 반대 방향으로 움직이는지(전형 패턴), 함께 오르는지(전신 혼입 징후)는 **선택 압력을 받지 않는다**. [[tachtsidis-2016-false-positives-and-false]]의 판정 규칙인 "O₂Hb·HHb가 같은 방향이면 전신 혼입 의심"을 이 판정기로는 적용할 수 없다.
- **(2) 두피·교감신경 아티팩트는 HbO에 몰린다.** [[kirilina-2012-the-physiological-origin-of]]에서 이마 fNIRS의 과제 유발 두피 성분은 **HbO에서만 유의**했고 HbR은 어느 채널에서도 유의하지 않았다. [[tachtsidis-2016-false-positives-and-false]]도 O₂Hb가 HHb보다 전신·두피 과정에 더 오염된다고 정리한다. 이 논문의 합성 잡음 모형도 심박 맥동(dicrotic notch)을 **주로 HbO에** 넣었다(HbR은 0.1 s 지연 + 평활). → HbO 단독 판정기는 **혼입을 가장 많이 받는 신호에 최적화**하는 구조다.
- **(3) 완충 장치는 short-channel regression뿐이다.** 실제 데이터의 최적 해에는 마지막 단계로 short-channel regression이 들어갔다. 그러나 이는 비용을 줄였기 때문에 선택된 것이지 HbR 검증을 거친 것은 아니다. 합성 데이터에는 short channel이 없어 이 함수 자체를 뺐다.
- **(4) 0.5 s 창과 t = 50의 의미가 불분명하다.** 원문은 t 검정의 반복 단위(시간 표본인지 block인지)를 밝히지 않는다. block 평균 신호에 검정한다고 했으므로 창 안의 시간 표본으로 검정했을 가능성이 있다. 8.9 Hz에서 0.5 s 창이면 표본이 약 4–5개다. 이 계산과 추정은 위키의 것이며 원문에 없다. 그렇다면 시간 표본은 자기상관이 강해 독립이 아니므로, t 값은 통상의 유의성 해석이 불가능하다. 임계값 50도 그 척도에 맞춘 경험값으로 보인다.
- **(5) 느슨한 ROI 규칙과 결합된다.** 채널 5개 중 1개만 넘어도 활성이므로, HbO 단독 판정의 위양성 경향이 ROI 단계에서 더 커진다. 합성 실험이 중앙값 1 step에 수렴한 것(최소점이 많은 느슨한 비용)과 같은 맥락이다.
- **(6) GLM 기반 HRF 추정과 대비된다.** [[von-luehmann-2020-using-the-general-linear]]는 GLM으로 HRF 전체 모양을 추정하고 SS를 nuisance regressor로 넣는다. 이 논문의 판정기는 두 시점의 HbO 값만 비교하므로, 반응 모양·지연·HbR 정보를 버린다. FRESH 고경력 그룹들도 HR 복원에 GLM + short-channel regression을 선호했다(Table 3).

**섭식·음식 cue fNIRS에 HbO 중심 판정을 쓸 때의 최소 처방 (위키 종합)**
1. HbO로 판정하더라도 **HbR을 같은 창에서 함께 보고**하고, HbO↑·HbR↓ 반대 방향을 **2차 판정 조건**으로 둔다([[tachtsidis-2016-false-positives-and-false]], [[yucel-2021-best-practices-for-fnirs]]).
2. **short-separation 회귀를 필수 단계로 고정**한다. 최적화 후보로 두지 않는다. 전신 신호(심박·호흡·혈압·피부전도)를 함께 기록한다([[scholkmann-2022-systemic-physiology-augmented-functional]], [[von-luehmann-2020-improved-physiological-noise-regression]]).
3. 검정 ②처럼 **"올라갔다 돌아오는가"를 확인하는 반응 형태 검사**는 유용하다. 다만 고정된 두 시점보다 GLM의 HRF 추정이나 시간경과 그림으로 확인한다.
4. 파이프라인·판정 임계값은 **독립 데이터나 localizer로 정한 뒤 사전등록**한다. 본 가설 데이터에 맞춰 최적화하지 않는다.
5. 씹기·삼키기처럼 과제와 시간 동기된 움직임과 자율신경 반응은 HbO 위양성을 키운다. 움직임 보정 비교 근거는 [[brigadoi-2014-motion-artifacts-in-functional]], [[cooper-2012-a-systematic-comparison-of]]에 있다.

### 데이터와 검증 설계
- **합성 데이터**: 5채널(홀수 채널 활성, 짝수 비활성), 8.9 Hz(실제 데이터에 맞춤). 2 s 자극에 double-gamma HR(A1 = 1, A2 = 0.35, n1 = 6, n2 = 12)을 합성곱했다. 생리 잡음: dicrotic notch를 넣은 심박(1.08 ± 0.32 Hz; HbO에 주로 작용하고 HbR은 0.1 s 지연 + 평활), 호흡(0.22 ± 0.14 Hz), Mayer wave 등 저주파(0.082 ± 0.032 Hz). 척도는 각각 1.0, 0.3, 0.6에 **×3**을 곱했다("fNIRS 신호의 65% 이상이 잡음"이라는 추정을 근거로 HR을 압도하도록). short channel은 없어 f6을 뺐고(**107 노드, 262 간선**), 입자 10개 × 15 step × 20회 반복. 사전 power analysis(오류 1.0 → 0.0, SD 1.0, α 0.05, power 0.8)는 최소 16회를 제시했다.
- **실제 데이터**: FRESH 운동 데이터셋 **n = 10**. 개인 수준 가설 "왼손 finger tapping → 반대쪽(우측) 운동피질 반응"을 **코호트 전체에 하나의 파이프라인**으로 최적화(저자들은 더 어려운 설정이라고 함). ROI 채널 5개(Novi 등 2020 기준), long channel마다 가장 가까운 short channel. 입자 20개 × 최대 15 step. ground truth가 없어 예측 정확도용 고전적 LOO 대신, **9명으로 최적화하고 10명 전체에서 평가하는 LOO식 재표집**으로 안정성을 봤다.
- **수렴 목표**: FRESH에서 과반 그룹(>19개 팀)이 가설에 동의한 참가자가 10명 중 **5명**이었으므로 "10명 중 최소 5명 활성"을 목표로 했다(오류 10 → 5, SD 3 가정 시 최소 6회 필요 → LOO 10회).
- 비교군: 무작위 방향 + 전역 최고 + 개인 최고를 쓰는 **표준 PSO**(같은 LOO·설정).

### 결과
- **수렴**:
  - 합성 데이터: 20회 중 **19회**가 오류 0에 수렴(1회는 15 step 안에 실패). 평균 **2.3 ± 3.3 step**, 중앙값·최빈값 1 step. 저자들도 이를 **최소점이 많은 느슨한 비용 함수**의 표시로 해석한다.
  - 실제 데이터(제안법): LOO 10회 중 **8회**가 50% 참가자 기준에 수렴, 평균 **5.9 ± 5.4 step**. 10명 전체로 평가하면 **모든 해**가 기준을 달성했다.
  - 표준 PSO: LOO 중 **5회**만 수렴, 10명 평가 시 8/10 달성, 평균 **10.2 ± 5.3 step**(제안법의 약 2배). 반복 간 분산도 더 컸다.
- **찾은 파이프라인**:
  - 합성: OD → **lowpass 0.13 Hz** → motion correction(TDDR) → MBLL.
  - 실제(10 step, 최종 오류 4/10): OD → motion correction → **highpass 0.001 Hz** → MBLL → **lowpass 0.27 Hz** → short-channel regression. 저자들은 이 순서가 [[von-luehmann-2020-using-the-general-linear]] §2의 표준 파이프라인(OD → motion correction → temporal filtering → MBLL → short-channel regression → 통계 모형)과 "거의 같다"며 **외적 타당도**의 강한 근거로 본다.
- **평가자 간 신뢰도(Krippendorff's α, 어떤 참가자가 활성으로 판정됐는가)**: FRESH 전문가 그룹 간 **α = 0.14**, 최적화 반복 간 **α = 0.49**. 저자들은 이것이 제한된 탐색 공간과 같은 비용 함수 때문에 예상되는 결과이며 FRESH 그룹들의 결과를 깎아내리는 것이 아니라고 단서를 단다. 집단 수준 결론은 비슷해도 **어느 개인이 활성인지는 그룹마다 크게 달랐다**는 맥락이다.
- **무처리 대비 odds ratio**(Haldane–Anscombe 보정): 합성 OR = **319.80**, 95% CI [14.42, 7092.31], p < 0.001. 실제 OR = **441.0**, 95% CI [7.98, 24374.50], p < .001. 무처리 데이터는 항상 최대 오류(합성 1.0, 실제 10)였다.
- **FRESH 고경력 5개 그룹과 비교(Table 3)**: 같은 가설을 보고한 그룹 1, 4, 9, 17, 19(경력 **13.8 ± 2.3년**; 저자들은 일부 자기보고 점수가 질문을 오해한 듯하다고 언급). motion correction이 앞에 오고, 어떤 형태든 필터를 쓰며, HR 복원에는 **GLM + short-channel regression**을 선호했다. 그러나 10년 넘은 그룹들 사이에도 함수 선택·순서·모수가 눈에 띄게 달랐다. 보고가 상세하지 않아 직접 비교는 어렵다.

### 저자들이 밝힌 한계
- OD·MBLL 필수 포함과 순서는 형식 체계에서 나온 것이 아니라 영역 지식에 따른 **휴리스틱 제약**이다.
- 함수 반복 금지(허용하면 이산 공간이 무한해짐).
- 활성 추정기는 **의도적으로 단순**하다(신경 활동 추론법에 합의가 없고, 최적화 틀만 분리해 평가하려고).
- PSO 모수는 튜닝하지 않고 표준값을 썼다. 목표는 전역 최적 파이프라인이 아니라 혼합 공간에서 gradient 탐색이 가능함을 보이는 것.
- **과처리 방지 장치가 없다**(불필요하거나 중복된 단계를 막지 않음).
- 단일 목적 최적화만 다뤘고 다목적(생리적 타당성·재현성·검정력 등)은 향후 과제. COPS·다목적 Bayesian optimisation 같은 최신 전역 최적화기와의 벤치마크도 하지 않았다. 구조와 이론 측면에서 인간 전문가 파이프라인과의 일치(nomological validity)도 아직 실증하지 않았다.

### 내부 불일치·문제점 (이 위키의 점검)
- **순환성**: 비용 함수가 "가설과 일치하는 활성"을 보상하므로, 최적화된 파이프라인은 가설을 확인하도록 고른 것이다. 실제 데이터에서 무처리 대비 OR이 큰 것도 이 정의상 자연스럽다. 비교 대상이 "아무 처리도 안 한 데이터"라 효과 크기의 의미가 제한적이고, CI도 매우 넓다(실제 7.98–24,374.50).
- **Krippendorff's α 비교의 비대칭**: 독립적인 38개 팀(도구·지식이 서로 다름)과, 같은 6개 함수·같은 비용 함수로 반복한 최적화를 나란히 비교했다. 저자들도 인정하듯 높은 α는 제약에서 오는 것이지 정확성의 증거가 아니다.
- **"표준 파이프라인과 거의 같다"는 주장**: 찾은 해는 highpass를 MBLL **앞**, lowpass를 MBLL **뒤**에 두어 필터링을 나눴다. 반면 원문이 인용한 von Lühmann 순서는 temporal filtering을 한 단계로 MBLL 앞에 둔다. 또 그 해의 최종 오류는 4/10(참가자 6명 활성)이고 여러 해 중 하나를 골라 보인 것이다. "강한 외적 타당도"라는 표현은 다소 과하다.
- **합성 실험의 과처리**: 합성 데이터에는 motion artifact를 넣지 않았는데 최적 해에 motion correction(TDDR)이 들어 있다. 저자들이 밝힌 "과처리 방지 장치 없음" 한계가 실제로 드러난 사례다. 중앙값 1 step 수렴은 과제가 너무 쉬웠다는 뜻이기도 하다.
- **t 점수 임계값 50**은 통상 쓰는 값과 거리가 멀고 근거도 제시되지 않았다. 저자들도 이 통계 사용이 "지나치게 단순화된 (오)용"이라고 인정한다.
- **알고리즘 반복에 대한 power analysis**: 같은 neuroimage를 20번 반복 최적화하는 실험에 paired t-test 검정력 계산을 적용했다. 반복들이 독립 표본이 아니어서 의미가 불분명하다.
- **식 표기**: Eq. 4는 이동 벡터를 "평균"이라 설명하지만 식은 v = vr + vg + vl의 합으로 적혀 있다.
- **인용 오류**: Tachtsidis & Scholkmann 2016을 Neurophotonics 3(3):**030401**로 인용했지만 실제 논문 번호는 **031405**다([[tachtsidis-2016-false-positives-and-false]] 원문의 DOI 10.1117/1.NPh.3.3.031405).
- FRESH를 "Yücel et al. (2024)"로 인용한다. 이 위키의 FRESH 페이지는 2025 Communications Biology 출판본이다(인용본은 preprint로 추정되지만 원문에 명시는 없음).
- HbO만으로 활성을 판정했다. 이는 HbO·HbR을 함께 보라는 [[tachtsidis-2016-false-positives-and-false]]와 [[yucel-2021-best-practices-for-fnirs]]의 권고와 어긋난다. 저자들은 이 논문을 "논쟁 중인 주제"의 근거로 인용하면서도 FRESH 다수 관행을 따랐다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 분석 파이프라인 표준화 축.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 이 논문의 출발점이자 실제 데이터 출처인 FRESH. 그 연구가 보인 "팀마다 다른 파이프라인"을 최적화 문제로 바꾸려는 시도다.
- [[von-luehmann-2020-using-the-general-linear]] — 이 논문이 최적화 결과의 외적 타당도 근거로 든 "표준 파이프라인" 순서의 출처.
- [[yucel-2021-best-practices-for-fnirs]] — 방법론 일관성 부족의 근거로 인용. 그 지침의 HbO·HbR 동시 보고, 다중비교, 사전 계획 분석 권고는 이 논문의 HbO 단독·가설 맞춤 최적화와 긴장 관계에 있다.
- [[tachtsidis-2016-false-positives-and-false]] — HbO 단독 사용 논쟁의 근거로 인용됐다(인용 번호 오류 있음). 가설에 맞춰 파이프라인을 고르면 그 논문이 경고한 위양성을 키울 위험이 있다.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — 이 논문의 도구상자에는 단순 short-channel regression만 있고, GLM + tCCA 같은 진보된 생리 잡음 회귀는 들어 있지 않다. 탐색 공간을 넓힐 후보.
- [[luke-2025-nirs-bids-brain-imaging-data]] — 입력 데이터를 .snirf로 읽는다. 공동저자(Orihuela-Espina)가 겹친다.
- [[stute-2025-the-fnirs-glossary-project-a]] — 공동저자(Orihuela-Espina)가 겹친다. 파이프라인 함수 이름(OD, mBLL, short-separation channel, motion artifact)의 정의 출처.
