---
title: "The neonate brain detects speech structure (Gervain 2008)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2008 Proc Natl Acad Sci U S A. The neonate brain detects speech structure.pdf"
authors: [Judit Gervain, Francesco Macagno, Silvia Cogoi, Marcela Peña, Jacques Mehler]
year: 2008
journal: "Proc Natl Acad Sci U S A 105(37), 14222–14227 (2008). DOI: 10.1073/pnas.0806530105"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **생후 1–6일 신생아 22명 × 24채널 fNIRS만으로 "구조 탐지 + 노출에 따른 증가"를 같은 세션 안에서 분리한 고전 설계.** 사용자 관점의 교훈은 두 가지다. (1) **조건 간 차이(ABB > ABC)와 시간 경과 변화(첫 4블록 vs 마지막 4블록)를 따로 검정**하면 "즉각적 지각 편향"과 "반복 노출에 의한 학습"을 한 실험에서 구분할 수 있다 — 음식 cue 노출 반복에 따른 피질 반응 변화(습관화 vs 민감화)를 볼 때 그대로 쓸 수 있는 틀. (2) 두 실험 사이 **레이저 출력이 0.30–0.35 mW → 0.75 mW로 바뀌어 직접 비교가 불가능**해졌다 — 장비 업데이트 하나가 실험 간 비교를 무너뜨린다는, 종단·다기관 fNIRS 연구의 실무 경고다. 같은 연구 계보(Gervain lab)의 후속은 [[gervain-2023-using-functional-near-infrared-spectroscopy]], [[gemignani-2023-reproducibility-of-infant-fnirs]], [[rene-2025-prenatal-linguistic-exposure-shapes]].

# The neonate brain detects speech structure

- **저널/연도**: PNAS 105(37), 14222–14227 (2008년 9월 16일). Lila R. Gleitman communicated.
- **소속**: SISSA(Trieste) · University of British Columbia · Udine 대학병원 · Pontificia Universidad Católica de Chile. 교신 Gervain·Mehler.

## 한 줄 요약
생후 1–6일 신생아에게 **인접 반복 구조(ABB, 예: "mubaba")**와 **무작위 통제(ABC, "mubage")** 3음절 문자열을 들려주자 fNIRS에서 **측두·좌측 전두 영역의 oxyHb 반응이 ABB에서 더 컸고**, 이 차이는 **첫 블록부터 존재**했으며 **반복 노출에 따라 ABB 반응만 더 커졌다**. 반면 **비인접 반복(ABA)**은 ABC와 구별되지 않았다 → 학습이 아닌 **자동적 "지각적 반복 탐지기(perceptual repetition detector)"**가 출생 때 이미 작동한다는 주장.

## 핵심 내용

### 배경 — 규칙 학습인가, 지각 편향인가
- Marcus 등(1999): 7개월 영아가 2분 노출만으로 ABB vs AAB/ABA 문법을 구별·일반화 → 저자들은 **변수 위 추상 규칙 계산(symbolic rule extraction)**으로 해석.
- 대안: 성인은 **반복(repetition)**을 자동으로 탐지하는 **지각 편향(perceptual bias)**을 갖는다는 보고(Endress 등 2007) — 반복을 허용하지 않는 인공 문법은 일반화되지 않는다.
- 공백: 이런 구조 민감성이 **언제부터** 있는지, 가장 이른 시점(신생아)은 검증된 적이 없었다.

### 자극 설계
- 20개 CV 음절(ba, bi, du … zi)로 3음절 "문장" 생성. ABB: 2·3번째 음절 동일. ABC: ABB 문장의 반복 3번째 음절을 블록 안에서 섞어 만듦.
- **음절 빈도·위치별 빈도·음운·운율(평탄, 200 Hz 단조 pitch)·음절 간 전이확률(transitional probability)**을 두 문법 간에 일치시킴 → **통계 학습(statistical learning)으로는 구별 불가**하게 설계.
- MBROLA 프랑스어 여성 음성(fr4) 합성. 음절 270 ms(자음 120 + 모음 150 ms). ABB 140문장, 반복 없이 14블록 소진.
- 블록: 10문장, 약 18 s, 문장 간 0.5–1.5 s 휴지. 블록 간 간격 25–35 s(위상 고정 반응 방지). 문법당 14블록, 총 28블록 교차 제시(같은 유형 연속 2블록 이하), 의사무작위·피험자 간 역균형.
- 실험 2: ABB에서 첫 반복 음절을 앞으로 옮겨 **ABA(비인접 반복, "bamuba")**를 만들고, 같은 ABC와 대비.

### 참가자·측정
- 실험 1: 건강한 만삭 신생아 **22명**(여 12; 평균 3.14일, 범위 1–6일; Apgar ≥8), 이탈리아어 가정. 실험 2: 별도 **22명**(여 12; 평균 2.86일, 범위 2–5일).
- Udine 대학병원 방음 부스, 요람에 누워 **조용한 휴식 또는 수면** 상태로 22–25분 검사. 스피커 2개, 1.5 m 거리·30°.
- **Hitachi ETG-4000**, 광원–검출기 거리 **3 cm**, 연속파 **695·830 nm**, **24채널**(양반구). tragus와 vertex를 표면 기준점으로 perisylvian·전방 피질을 겨냥.
- 전처리: **0.01–0.7 Hz 대역통과**, 움직임 아티팩트 기준(실험 1: 0.2 ms 내 >0.1 mmol·mm 변화; 실험 2: >0.15 mmol·mm)을 넘는 **블록-채널 쌍 제거**, 블록 전 5 s와 시작 18 s 후 5 s 평균 사이 선형 기저선.
- ROI: 전방/후방 × 좌/우. 하위 ROI: **측두**(좌 ch 3·6, 우 ch 17·19), **전두**(좌 ch 2·5, 우 ch 13·15).

### 결과 1 — ABB vs ABC: 구별됨, 좌반구·측두 우세
- 채널별 paired t(비보정): ABB > ABC가 좌 ch 3(P < 0.001), ch 4(P < 0.01), ch 5·6(P < 0.05), 우 ch 19(P < 0.01), ch 20(P < 0.05). **deoxyHb는 차이 없음**(oxyHb가 더 민감하다는 선행 보고와 일치).
- 문법 × 반구 × ROI ANOVA(oxyHb): **문법 주효과 F(1,21) = 4.818, P = 0.040**; ROI 주효과 F(1,21) = 11.001, P = 0.003(전방 > 후방); **문법 × 반구 F(1,21) = 5.275, P = 0.033**(좌반구에서 ABB 우세; ABB 좌 > ABB 우 P = 0.017, ABC 좌 vs 우 P = 0.519).
- 문법 × 반구 × 영역(전두/측두) ANOVA: 문법 F(1,19) = 5.516, P = 0.030; **문법 × 영역 F(1,19) = 6.321, P = 0.021**(ABB 측두 > ABC 측두 P < 0.0001, ABB 전두 > ABC 전두 P = 0.016); 반구 × 영역 F(1,19) = 6.603, P = 0.019. 2명은 관심 영역의 유효 시행 부족으로 제외(→ df 19).
- 해석: 측두(청각) 영역에서 더 강한 차이 → **처리 초기의 지각적 구별**; 전두에서도 유지 → 기억 흔적 형성 가능성.

### 결과 2 — 시간 경과: ABB만 노출에 따라 증가
- 좌측 전방 ROI의 14블록 oxyHb 선형회귀: **ABB r² = 0.3427, ABC r² = 0.00002**.
- 첫 4블록 vs 마지막 4블록(좌 전두 ch 2·5) 문법 × 시간 ANOVA: 문법 주효과 F(1,21) = 7.174, P = 0.015; 시간 주효과 없음; **문법 × 시간 F(1,21) = 6.136, P = 0.023**.
- 해석: 차이가 **처음부터** 있음 → 자동 지각 기제; 이후 ABB만 증가 → 반복 노출이 그 형태의 인식을 priming(좌 전두 → 기억 과정 가능성).

### 결과 3 — ABA(비인접 반복) vs ABC: 구별 안 됨
- 채널별: ch 8에서만 ABC > ABA(P < 0.05, 비보정). 그 외 차이 없음; deoxyHb도 없음.
- ANOVA: 문법·반구 효과 없음, **ROI 효과만** F(1,21) = 11.470, P = 0.003(전방 > 후방) → 자극 자체는 지각했으나 **구조 차이는 탐지 못 함**. 전두/측두 ANOVA: 영역 효과 F(1,21) = 9.506, P = 0.006(측두 > 전두)만 유의. 시간 경과 효과 없음.

### 저자의 결론
- ABB 성공·ABA 실패 패턴은 추상 규칙 학습으로는 추가 가정 없이 설명하기 어렵다 → 시각의 Gestalt(Kanizsa 삼각형)처럼 청각에도 **자동적 반복 탐지기**가 있다는 제안.
- 반복 자극에 대한 **증강(enhancement)** 반응은 단일세포·전기생리의 반복 억제(repetition suppression)와 다르지만, 새롭고 복잡한 자극에서는 fMRI에서도 증강이 보고된다.
- 영아 지향 말(infant-directed speech)과 "baby·daddy·papà" 같은 **중첩(reduplication) 첫 단어**의 지각적 현저성이 첫 어휘 학습을 도울 가능성.
- 신생아 뇌는 미분화 상태가 아니라 성숙한 뇌의 기능 특화 일부를 이미 갖는다.

### 한계·유보·내부 불일치
- **두 실험의 레이저 출력이 달라(0.30–0.35 mW vs 0.75 mW) 실험 간 직접 통계 비교 불가**. 실험 2에서 ABC 반응이 훨씬 큰 것도 이 때문이라고 저자가 명시.
- 채널별 P값은 **다중비교 비보정**. ROI ANOVA가 주 검정.
- 합성 음성이라 반복 음절이 음향적으로 거의 동일 → **음향 유사성인지 음소 동일성인지** 구분 불가(저자 명시). 비언어 청각 자극에서도 작동하는지 미검증.
- 표본 크기 산정 근거 없음.
- 텍스트상 사소한 불일치: (a) 본문 레이저 출력이 한 곳은 "0.30–35 mW", 다른 곳은 "0.30–0.35 mW"로 표기. (b) Fig. 4B 범례는 y축을 "totalHb"라 하나 본문·패널 설명은 oxyHb. (c) HAL 표지의 인용은 "105(34)", 본문 쪽 표기는 "vol. 105 no. 37". (d) 아티팩트 기준의 시간 창이 실험 1은 "0.2 ms", 실험 2는 "0.1 msec"로 적혀 있어 단위가 의심스럽다(원문 그대로 옮김).

## 관련 페이지
- [[wu-2022-rapid-learning-of-a]] — 같은 질문(신생아의 말소리 학습)을 14년 뒤 **52채널·5시간 훈련·수면 후 재검사**로 확장. 본 논문의 "세션 내 첫 vs 마지막 블록" 비교를 "훈련 전후 + active control" 설계로 발전시킨 계보.
- [[gervain-2023-using-functional-near-infrared-spectroscopy]] — 같은 제1저자의 2023년 리뷰. 본 연구 같은 신생아 언어 fNIRS가 분야의 출발점이었음을 회고하고, **본 논문을 35개 lab·11개국이 복제하는 ManyBabies 3 NIRS 프로젝트**(registered report)를 소개.
- [[gemignani-2023-reproducibility-of-infant-fnirs]] — 같은 lab의 영아 fNIRS 메타분석. 본 논문의 반복 구조(ABB) 효과를 포함한 언어 패러다임들의 **재현성과 효과크기**를 점검.
- [[rene-2025-prenatal-linguistic-exposure-shapes]] — 신생아 언어 반응이 **태내 노출**에 따라 달라짐을 보인 후속(Gervain 공저). 본 논문의 "타고난 지각 편향" 해석과 짝을 이룸.
- [[concept-fnirs]] — fNIRS hub. 본 논문은 short-separation·GLM 이전 세대의 블록 평균 분석이라 두피·전신 생리 혼입 제거가 없다는 점을 염두에 둘 것.
- [[yucel-2021-best-practices-for-fnirs]] — 보고 체크리스트 관점에서, 이 논문의 장비 설정 변경(레이저 출력)·비보정 채널 검정은 현재 기준으로 보완이 필요한 항목.
- [[concept-one-shot-learning]] — 짧은 노출로 표상이 바뀌는 학습. 본 논문의 블록 경과에 따른 ABB 반응 증가는 그 발달 초기 사례.
- [[pena-2003-sounds-and-silence-an-optical]] — 같은 그룹(Peña·Mehler)의 선행 연구. 이 논문의 블록·가변 휴지·0.1 mmol·mm 아티팩트 기준·선형 기저선 골격의 원형이며, FW > BW 좌측 측두 우세(totalHb, n = 12)를 처음 보였다.
