---
title: "동기 상태에 따라 달라지는 cortex–brainstem 소통 (Machado·Chen 2026, bioRxiv)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 bioRxiv (Deisseroth, Yiming Chen) Motivation-dependent communication between cortex and brainstem.pdf"
authors: [Timothy A. Machado, Yiming Chen, Manuel Beiran, Madhav Subramanian, Chandan Kadur, Susanna Bradbury, Kerry Nix, Brady Liu, Kanaka Rajan, Karl Deisseroth]
year: 2026
journal: "bioRxiv 2026.11.05.764652 (2026-11-06 게시), doi:10.64898/2026.11.05.764652 — UPenn/Stanford/Columbia/Harvard, 교신 T.A. Machado·K. Deisseroth. Machado·Chen·Beiran 공동 제1저자. preprint(미심사)."
---

> [!takeaway] 연구 방향 관점의 핵심
> **appetitive(보상 전) 핥기 vs consummatory(보상 후) 핥기**라는 [[concept-appetitive-consummatory-phases|두 phase 구분]]이 단지 행동 범주가 아니라 **뇌 영역 간 결합 강도의 전환**으로 나타난다 — cortex(MOs)→medulla 결합은 appetitive에서 강하고 consummatory에서 약해지며, medulla는 더 자율적으로 돌아간다. 사용자의 [[concept-need-motivation-pleasure-utility|NMPU]] 틀에서 Motivation 단계와 소비 단계의 신경 구현 차이를 **다영역 결합 지표**로 측정할 수 있다는 제안이며, 포만이 진행되면 appetitive 핥기가 먼저 사라지고 consummatory 핥기는 남는다는 행동 해리는 섭식 동기 측정 과제 설계에 바로 쓸 수 있다.

# 동기 상태에 따라 달라지는 cortex–brainstem 소통 (Machado·Chen 2026)

## 한 줄 요약
머리고정 마우스가 세 개의 spout를 향해 방향성 핥기를 하는 과제에서 secondary motor cortex(MOs)와 medullary motor-related region(MY-mot)을 Neuropixels로 동시에 기록한 결과, medulla는 **핥기 주기의 위상(phase)으로 혀의 방향을 부호화**하고 이 집단 코드는 개체·반구를 넘어 공유되며, **MOs–MY-mot 결합은 보상 전 appetitive 핥기에서 강하고 보상 후 consummatory 핥기에서 약해진다**(광유전 억제와 다영역 RNN 모델로 뒷받침). (bioRxiv 2026, Deisseroth lab)

## 핵심 내용

### 배경·문제
- 성체 마우스에서 cortex는 운동뉴런에 직접 입력을 거의 주지 않는다. 혀·입 운동뉴런은 대부분 근처 **premotor** 회로에서 입력을 받고, 이 운동·premotor 핵은 모두 **MY-mot**(Allen atlas 명명)에 들어 있다. 따라서 cortex의 구강운동 제어력은 MY-mot 집단활성에 얼마나 영향을 주느냐에 달려 있는데, 기존 연구는 대부분 cortex 활성과 **행동**의 관계만 봤다.
- MY-mot에는 호흡 주기에 동조된 핥기·씹기·수염운동 oscillator(CPG)가 배열돼 있지만, 같은 oscillator 집단이 **어떻게 서로 다른 운동 패턴을 만드는지**는 미해결. 거북이 척수 CPG 연구에서 뻗기 동작 종류에 따라 개재뉴런의 선호 위상이 바뀐다는 보고가 이 논문의 가설(위상 코드)을 낳았다.

### 과제·방법
- **VGAT-ChR2 마우스**, 세 개의 waterspout(중앙·좌·우)를 향한 방향성 핥기. 고속 카메라 2대 + UNet 분할로 혀를 3D 재구성, 최대 돌출 시점을 200 Hz로 추적.
- 시행 유형: **go**(후각 단서 → 먼저 **appetitive 핥기**로 물 방출을 유발 → 임의 spout에서 물이 나오면 **consummatory 핥기**), **free**(단서 없이 물 제공), **no go**(핥기 억제). spout가 얼굴에 닿아 있어 물 방출을 촉각으로 느낄 수 있다.
- MOs·MY-mot 단독 또는 **동시** Neuropixels 기록, 프로브 경로를 사후 Allen atlas에 정렬. MOs 억제는 경두개 광자극(억제성 개재뉴런 활성)으로 수행.
- 분석: PCA·k-means, 위상 튜닝, LDA로 핥기 방향 해독, 다중 집합 **CCA**로 개체 간 잠재공간 정렬, **reduced-rank regression**으로 communication subspace, 두 영역 **RNN + CURBD** 전류 분해.

### 결과 1 — appetitive 핥기가 더 높은 동기를 요구한다
- 2–3주 훈련 후 세션 중반 go 시행 성공률 80% 이상. 혀가 보상 방출 시점에 맞춰 이미 돌출돼 있도록 타이밍을 학습(핥기–보상 간격 중앙값 1.7 ± 0.3 ms, 9마리 1,854 licks; 9마리 중 6마리에서 유의).
- 보상 시작과 함께 핥기 속도가 증가 → appetitive와 consummatory의 행동적 구분(p<0.001, 39세션 9마리).
- go 시행 성공률이 free보다 낮은데, **세션 중반(50–100 시행)에는 차이가 없고 마지막 50시행에서만 유의**하게 벌어진다(p<0.001). 즉 포만이 오면 **appetitive 핥기를 먼저 포기**하고 얼굴에 닿는 free 보상에 대한 consummatory 핥기는 유지한다 → appetitive 쪽이 더 높은 동기를 요구한다.
- **MOs 양측 억제**(보상 시점): 전체 핥기 속도나 혀 돌출량(부피)은 변하지 않고, 보상 spout를 빗나가는 핥기가 늘며(보상 spout 지향 비율 0.65 ± 0.01 → 0.57 ± 0.02, p<0.001) 짧고 hypometric한 궤적이 된다(가장 먼 중앙 spout에서 가장 뚜렷). 즉 cortex는 핥기 생성 자체가 아니라 **방향·운동학의 미세 조정**에 기여.

### 결과 2 — medulla는 더 정밀하고, 위상으로 방향을 부호화한다
- 두 영역 모두 과제 단계에 맞춘 구조적 발화를 보이고 PCA·클러스터 구조도 질적으로 유사(첫 4개 PC 설명분산 MOs 55.5%, MY-mot 60.9%).
- 개별 핥기에 정렬하면 **MY-mot가 MOs보다 훨씬 시간적으로 밀착**. 한 번의 핥기에 최소 1 스파이크를 내는 비율은 MOs 0.297 ± 0.010(n=821) vs MY-mot 0.419 ± 0.015(n=509), p<0.001.
- 두 영역 집단활성 모두 선형회귀로 혀끝 3D 궤적을 예측 가능.
- **위상 튜닝**: 최대 돌출 시점 기준 vector strength가 MOs 0.053 ± 0.004(n=808) vs **MY-mot 0.200 ± 0.010**(n=509), p<0.001. 선호 위상은 주기 전체를 덮는다.
- 선호 위상은 **핥기 방향에 따라 체계적으로 이동**(방향 간 평균 위상 차: MOs 3.314 ± 0.117 vs 셔플 1.919; MY-mot 1.628 ± 0.118 vs 셔플 0.525; 모두 p<0.001).
- 스파이크 **위상 정보만으로** LDA가 핥기 방향을 예측: 정확도 MOs 0.77(셔플 0.47), **MY-mot 0.88**(셔플 0.57). → CPG 회로가 위상 배치 자체로 운동 종류를 표상한다는 증거.

### 결과 3 — 개체·반구를 넘는 공유 집단 코드
- 5마리의 medullary premotor 활성을 PCA 후 **다중 집합 CCA**로 정렬하면 공통 잠재공간이 생긴다(정렬된 canonical 성분 설명분산: free 6–16%, go 13–23%). 궤적은 보상 후 방향별로 갈라지며 그 시점이 올바른 방향 핥기 증가와 맞물린다.
- 시간대별 분류기는 학습에 쓰지 않은 보상 후 구간에도 높은 성능 유지 → 안정적 표상.
- **leave-one-mouse-out**: CCA 정렬 시 처음 보는 개체에서도 해독이 되지만, 정렬하지 않은 PCA 데이터는 개체 간 일반화가 거의 없다. cortex(MOs)에서도 같은 결과이며 정확도는 medulla와 비슷.
- 양측 반구 데이터가 섞여 있는데도 정렬이 되는 이유: 설명분산이 가장 큰 canonical 성분의 가중치 **부호만 뒤집으면** 반구가 정렬된다(PCA 가중치에는 이런 편측성이 없음).
- **hypoglossal nucleus**(혀 지배 운동뉴런) 활성에는 premotor로 학습한 모델이 전혀 일반화되지 않았다 → 이 공유 잠재공간은 단순한 근육활동 대리물이 아니다.

### 결과 4 — 동기 맥락에 따라 달라지는 영역 간 결합
- 동시기록 세션에서 MOs–MY-mot 쌍 상관은 보상 후 감소(절대 상관계수 0.225 ± 0.001 → 0.215 ± 0.001, n=326 epochs, p<0.001). 핥기당 스파이크 수도 consummatory 구간에서 감소.
- 반면 **noise correlation은 변하지 않는다**(appetitive 0.145 ± 0.004 vs consummatory 0.146 ± 0.003, Bonferroni 보정 p=1.000; 25,005 쌍/3 데이터셋). 쌍 수준에서 ΔNC와 Δ상관의 상관도 r=0.002 → 결합 감소는 시행 간 변동이 아니라 **시행 평균 활성 구조의 변화**가 만든 것.
- **Communication subspace**(cross-validated reduced-rank regression): 영역 내 subspace 차원은 3–6, 설명분산 50–80%. 영역 간 subspace는 차원이 하나 더 낮다. **MOs가 MY-mot을 예측하는 정확도가 그 반대보다 높아** top-down 비대칭이 뚜렷(medullary premotor 세션에서 영역 내 ~75% vs 영역 간 ~55%).
- appetitive vs consummatory로 나눠 계산하면 consummatory에서 **차원은 올라가고 설명분산은 떨어진다** → 소비 단계에서 두 회로가 더 많은 활성 패턴을 더 자율적으로 만든다.

### 결과 5 — 두 영역 RNN + CURBD
- 핥기·보상 사건과 3D 혀 부피(고유감각 되먹임 대리)를 외부 입력으로 주고 두 영역 RNN을 기록에 직접 적합(세션당 10개 학습), **CURBD**로 전류 기여를 분해.
- go 시행에서 MOs 전류는 주로 영역 내 재귀 연결에서, MY-mot 전류는 **cortex 기여와 국소 기여가 비슷한 크기**. 보상 후(consummatory)에는 **cortex → medulla 기여가 감소** → medulla가 더 자율적. 이 변화는 appetitive 핥기가 선행하지 않는 free 시행에서도 동일하게 나타난다.
- **검증**: 실제 광유전 MOs 억제는 MOs 발화를 크게 낮추지만 MY-mot에서는 반응이 이질적(일부 증가·일부 감소, 평균은 소폭 감소, 소수만 침묵). RNN에 억제 자극을 모사하자 같은 질적 패턴과, 저주파(1–3 Hz) 파워 감소·핥기 리듬대(6–8 Hz) 파워 유지라는 스펙트럼 변화까지 재현됐다.

### 해석·한계
- **preprint(미심사)**.
- 저자 해석: 보상 직전은 어느 spout에서 물이 나올지 모르는 **최대 불확실성** 구간이어서 cortex 개입이 강해진다 — "cortex는 빠른 행동 수정이 필요할 때 가장 관여한다"는 가설과 부합. 저자들은 "consummatory"가 보상의 존재 자체가 혀 제어를 바꾼다는 뜻은 아니라고 못 박는다(VTA 자극만으로는 cortex가 동원되지 않는다는 선행 결과 인용).
- 인과 방향은 완전히 확정되지 않았다. MOs→MY-mot 직접 투사와 medulla→thalamus→cortex 되먹임이 모두 있고, 기록하지 않은 영역·고유감각 입력의 공통 입력도 상관을 만들 수 있다.
- RNN/CURBD는 **가설 생성 도구**로 제시되며 신뢰도는 데이터·제약에 좌우된다고 명시. RNN은 rate 기반이고 Dale 법칙을 따르지 않아 섭동 후 회복이 실제보다 느리다.
- 동기 조작은 포만(물 섭취)과 과제 구조에 국한. 저자들은 보상–혐오 상충 상황(예: 심박 상승으로 유도한 불안 상태) 등 더 다양한 동기 맥락으로의 확장을 제안한다.

## 관련 페이지
- [[concept-appetitive-consummatory-phases]] — 섭식의 두 phase 구분. 본 논문은 그 구분이 **cortex–brainstem 결합 강도의 전환**으로 측정됨을 보여 phase 개념에 다영역 지표를 더한다.
- [[concept-need-motivation-pleasure-utility]] — Motivation 단계(appetitive)와 소비 단계의 신경 구현 차이. 본 논문의 결합 비대칭은 NMPU의 단계 분리를 회로 수준에서 조작·측정할 틀을 준다.
- [[essner-2026-brainstem-sensing-of-multiple-body]] — 같은 섭식 행동의 **감각 측면**(brainstem LPBN의 신체신호 감지). 본 논문은 같은 brainstem의 **운동 측면**(MY-mot premotor)을 다뤄 서로 보완적이다.
- [[concept-interoception]] — 소비 중 고유감각·내장 되먹임. 본 논문의 RNN은 혀 부피를 고유감각 입력으로 넣어 medulla 자율성을 설명한다.
- [[concept-prefrontal-cortex-feeding]] — 섭식에 대한 cortex 하향 제어. 본 논문은 운동피질(MOs)의 하향 제어가 **동기 맥락에 따라 세기가 변한다**는 점을 보탠다.
- [[concept-insula]] — 저자들이 논의에서 언급하는 심혈관·내장 신호의 forebrain 경유지(NTS→insula). 동기 상태 변화가 혀 제어에 미치는 영향의 후속 가설.
