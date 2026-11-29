---
title: "Using functional near-infrared spectroscopy to study the early developing brain: future directions and new challenges (Gervain 2023)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2023 Neurophotonics. Using functional near-infrared spectroscopy to study the early developing brain- future directions and new challenges.pdf"
authors: [Judit Gervain, Yasuyo Minagawa, Lauren Emberson, Sarah Lloyd-Fox]
year: 2023
journal: "Neurophotonics 10(2), 023519 (2023). DOI: 10.1117/1.NPh.10.2.023519"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **영유아(0–2세) fNIRS의 25년을 정리하고 "다음 10년"의 과제를 짚은 perspective.** 사용자 lab이 소아·영아 비만/섭식 연구에 fNIRS를 들인다면 세 가지를 가져가야 한다. (1) **신경혈관 결합(neurovascular coupling)이 발달 중이라 영아의 혈역학 반응은 성인형(HbO↑·HbR↓)이 아닐 수 있다** — 미숙아에서는 EEG 반응이 정상인데 NIRS 반응은 약한 **탈동조**까지 보고됨. 연령 간·종단 비교의 해석 위험. (2) Gambia 영양 연구처럼 **fNIRS를 대규모 영양·건강 코호트 안에 내장**하는 모델이 이미 있다(미량영양소 개입 시험에서 영아 600명 종단 fNIRS 예정) — 영양 개입·[[concept-digital-therapeutics|DTx]] 효과의 뇌 지표로 쓰는 직접적 선례. (3) 재현성 대응으로 **메타분석**([[gemignani-2023-reproducibility-of-infant-fnirs]])과 **다기관 복제(ManyBabies 3 NIRS, 35개 lab·11개국)**가 진행 중이며, 그 복제 대상이 바로 [[gervain-2008-the-neonate-brain-detects]]다.

# Using functional near-infrared spectroscopy to study the early developing brain: future directions and new challenges

- **저널/연도**: Neurophotonics 10(2), 023519 (2023년 4월 3일 온라인). Perspective(문헌 리뷰가 아니라 추세·과제 제시가 목적이라고 저자가 명시).
- **소속**: University of Padua · Université Paris Cité/CNRS · Keio University · University of British Columbia · University of Cambridge. 교신 Gervain.

## 한 줄 요약
영유아 fNIRS는 2010년 이후 급증했고 2017년 이후 영아 연구 출판 증가세가 fMRI·EEG보다 크다. 저자들은 향후 분야를 이끌 추세로 **(1) 실험실 밖("in the wild")·global fNIRS·가정/지역사회 검사·hyperscanning, (2) wearable·고밀도(DOT) 하드웨어, (3) 개인차·발달 궤적과 종단 설계, (4) resting-state/과제 기반 연결성·machine learning·재현성(메타분석·다기관 복제)**을 꼽고, **표준화와 대규모 연구**를 핵심 목표로 제시한다.

## 핵심 내용

### 출발점 — "fNIRS가 더해 준 것(value-added)은 무엇인가"
- 첫 영아 적용(Meek 등 1998) 이후 초기 연구는 주로 **확인적**(다른 방법으로 이미 알려진 결과 재현, 영역 특이성 확인)이었다.
- Aslin(2012)의 질문 "영아 fNIRS로 다른 측정에서 몰랐던 무엇을 배웠는가?"를 이 논문 전체의 렌즈로 삼는다. 같은 리뷰가 제기한 **복제 가능성**과 **가설 주도 연구로의 전환**도 여전히 과제.
- 다연령·종단 연구의 fNIRS 특유 어려움: **신경혈관 결합의 발달적 변화**(지금도 잘 모름)와 **뇌 해부 변화로 인한 연령 간 위치 대응** 문제.
- 영아가 어려운 피험자인 이유: 짧은 주의 지속, 지시 불이해·불응, 움직임, 캡 거부. 반면 얇은 두개골·조직 덕에 빛이 성인보다 깊이 들어가고, 움직임에 비교적 강하다.

### 1. 실험실 밖으로 — 생태 타당도와 다양성
- **video deficit**: 영아는 비실시간 영상으로는 학습·수행이 떨어진다. 실제 "까꿍(peek-a-boo)"이 비실시간 제시보다 **전전두 반응을 더 크게** 유발했고, 실시간 행동 관찰은 운동 영역에서 성인형 활성 패턴을 냈지만 TV 버전은 그렇지 않았다.
- 표본 편향: 연구실이 도시 대학·병원에 있어 도시·교외 집단만 모이고, 사회경제적 취약 집단은 참여가 적다.
- 사례: 코트디부아르 농촌에서 **지프로 마을마다 장비를 옮겨** 측정; 콜롬비아 7–10세 아동에서 고밀도 광학 영상.

### 2. Global fNIRS
- 저·중소득국·저자원·농촌 등 과소대표 맥락에서의 fNIRS. 이전 global health 아동 연구는 주로 **행동 평가**였고, 그나마 취약성이 가장 큰 태아기·생후 초기가 아닌 아동기 후반에 측정되었다.
- **2014년 The Gambia 연구(영양결핍이 뇌 발달에 미치는 영향)**를 시작으로 확산. 대부분 대규모 global health 연구에 **내장**되어 **종단(0–5/7세)·다시점(5–15 시점)** 설계로 쓰인다.
- Gambia의 영양 개입 임상시험(INDiGO, ISRCTN15063705)에서 **영아 600명 종단 fNIRS** 예정 — 저자들이 아는 한 최대 발달 fNIRS 연구.
- Majority World(G8 외, 세계 인구 85%)에서 수행된 아동 발달 연구는 **5–15%**뿐 → 장비 비용·접근성 개선 필요.

### 3. Wearable fNIRS와 hyperscanning
- wearable 이점: 움직임 강건성↑(걷기·기기 연구 가능), 보육·학교 현장, **장시간 측정**(NICU 미숙아 모니터링), 학습·회복·재활 과정을 **사후가 아닌 진행 중에** 추적, ECG·EMG·EEG 동시 기록 용이.
- **wearable 고밀도 DOT**가 SNR을 높이고 영아 **배제율을 낮췄다**(Frijia 등 2021) → [[collins-jones-2024-whole-head-high-density-diffuse-optical]]의 기술 계보.
- Hyperscanning: 엄마가 2–3개월 영아를 안고 있을 때(분리 조건 대비) **좌측 전방 OFC의 개인 간 동기화가 더 강함**. 과제: 눈맞춤 등 미세 사회 신호의 **AI 자동 코딩**, transfer entropy·mutual information 같은 인과·정보량 분석, 전 채널 평균이 아닌 **영역 특이 동기화**, 자연 상호작용의 움직임·전신 아티팩트 **표준 제거법**, 동기화 주파수 대역 **사전 정의**(wavelet coherence).

### 4. 개인차와 발달 궤적
- **ASD**: ASD 가족력 고위험 5개월 영아가 사회 자극에 다른 피질 반응을 보였고, 한 연구에서는 **초기 반응이 3세 ASD 특성과 상관** → 행동 변화보다 먼저 드러나는 신경 지표 가능성.
- **인공와우**: fMRI(금속)·EEG(간섭)와 달리 fNIRS는 호환. 청각장애 12개월 영아의 음성 vs 비음성 반응 진폭이 **잔존 청력과 상관**.
- **미숙아(<33주)**: 시청각 학습의 신경·행동 지표는 정상이나 **감각 예측(top-down prediction)의 신경 지표가 없음**.
- **신경혈관 결합의 미성숙**: 미숙 신생아에서 EEG 반응은 거의 정상인데 NIRS 반응·혈류가 약한 **탈동조** — 활성 뉴런이 대사 영양을 충분히 받지 못할 위험. HbO·HbR의 위상 관계(hPod)는 생후 나이에 따라 동위상 → 역위상으로 변하며(조기 미숙아는 더 느림) 최소 10개월까지 이어진다.
- 어린 영아는 정형 HRF(HbO↑, HbR 약간↓) 대신 **가변적이거나 반대 방향의 반응**을 보일 수 있고, 재태·생후 나이, 자극 질, 과제 난이도가 이를 매개한다 → 종단·집단 간 비교의 특별한 난제.

### 5. 통계·분석의 진전
- **Resting-state**: 영아기 동안 단거리 → 장거리 연결 강화로 이동하나 일부 연결은 U자형 발달. **수면/각성 상태가 RSN에 영향**. 연령이 올라가면 무자극 각성 측정이 어려워 시각 자극으로 주의를 붙잡는데, 이것이 진짜 RSN인지 불분명. 일부 연구는 oxy-Hb만 보고 → **HbO·HbR·totalHb·oxCCO**를 모두 활용하자는 제안.
- **과제 기반 연결성**: 순서 예측 과제(vs 지각 통제)에서 영아의 큰 전두-두정 네트워크가 한 세션 안에서 동적으로 관여. 분석 결정 지점이 아직 정리 중.
- **Machine learning/decoding**: 단변량 분석에서 차이가 없던 과제를 MVPA가 해독. 단점: 대량 데이터 필요, 전통적 검정력 분석 불가(bootstrap 검정 사용), 질문-검정 연결 가설의 중요성.
- **재현성**: 발달 연구의 결측·모호한 배제 기준·짧은 세션·적은 시행·작은 표본·낮은 검정력. 발달 fNIRS 메타분석은 아직 극소수이나, 일부 결과가 **소–중간 효과크기로 재현 가능**함을 시사. **ManyBabies 3 NIRS**: 35개 lab·11개국·4대륙, **Gervain 등(2008) 복제**, registered report로 진행(2020년 2월 아이디어 → 2023년 초 Stage 1 → 2023년~ 수집).

### 저자의 결론
- 실험실 밖 연구는 환경 통제(조명·온도·소음·주의 분산)를 잃어 변동성이 커질 수 있으므로 **검정력·분석 기법·표본 크기**에 더 신경 써야 한다.
- 분야는 fNIRS 단독 국소화 연구에서 **다른 영상·생리·행동과 결합한 다중양식 데이터**, **표준화·공개 절차**, **다국가 연구 허브**로 이동 중.

### 한계·내부 불일치
- 체계적 리뷰가 아닌 perspective — 사례는 저자들의 선택이며 효과크기 종합은 없다.
- Discussion과 Conclusion의 두 문단이 **거의 문자 그대로 중복**된다.
- 범위를 0–2세로 정의하면서 키워드에는 "children"을, 본문 사례에는 7–10세·0–5/7세 종단을 포함 — 범위 정의가 느슨하다.
- 참고문헌 2(Lloyd-Fox 2009)의 권호가 "Neurosci. Biobehav. Rev. 4"로 적혀 있다(원문 그대로).

## 관련 페이지
- [[gervain-2008-the-neonate-brain-detects]] — ManyBabies 3 NIRS가 복제하는 원 연구(신생아 ABB 반복 구조 탐지).
- [[gemignani-2023-reproducibility-of-infant-fnirs]] — 같은 호의 짝 논문(ref 91). 본 논문이 "극소수"라고 말한 발달 fNIRS 메타분석의 실제 사례.
- [[greenhalgh-2026-cross-paradigm-fnirs-brain-activity]] — 본 논문이 소개한 Gambia global fNIRS 프로그램(BRIGHT 계열)의 1개월 영아 후속. 공저자 Lloyd-Fox.
- [[collins-jones-2024-whole-head-high-density-diffuse-optical]] — 본 논문이 꼽은 "wearable 고밀도 DOT" 추세의 영아 전두 적용 사례.
- [[rene-2025-prenatal-linguistic-exposure-shapes]] — 태내 경험이 신생아 언어 반응을 조형한다는 연구(Gervain 공저). 본 논문이 강조한 "개인차의 환경적 원인" 축.
- [[wu-2022-rapid-learning-of-a]] — 신생아 학습을 fNIRS로 진행 중에 잡은 예. "변화를 사후가 아니라 진행 중에 기록"이라는 본 논문의 제안과 맞닿음.
- [[yucel-2021-best-practices-for-fnirs]] — 본 논문이 표준화의 대표로 인용(ref 96).
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 분석 파이프라인에 따른 재현성 변동. 본 논문의 재현성 절을 분석 측면에서 보완.
- [[concept-fnirs]] — fNIRS hub.
- [[concept-early-life-adversity]] — global fNIRS가 겨냥하는 영양결핍·심리사회적 역경의 뇌 발달 영향.
- [[pena-2003-sounds-and-silence-an-optical]] — 신생아 언어 optical topography의 출발점(ETG-100, 24채널, 신생아 12명, FW vs BW vs 무음).
