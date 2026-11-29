---
title: "Reproducibility of infant fNIRS studies: a meta-analytic approach (Gemignani 2023)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2023 Neurophotonics. Reproducibility of infant fNIRS studies- a meta-analytic approach.pdf"
authors: [Jessica Gemignani, Irene de la Cruz-Pavía, Anna Martinez, Caroline Nallet, Alessia Pasquini, Gaia Lucarini, Francesca Cavicchiolo, Judit Gervain]
year: 2023
journal: "Neurophotonics 10(2), 023518 (2023). DOI: 10.1117/1.NPh.10.2.023518"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **영아 fNIRS 23개 연구(487명, 0–9개월, 4개 lab)를 모아 "lab과 연구는 효과크기를 바꾸지 않았다"를 보인 최초의 영아 fNIRS 메타분석.** 장비(Hitachi ETG-4000 vs NIRx NIRScout), 파장(695/830 vs 760/850 nm), 샘플링(10–15.6 Hz)이 달라도 좌측 측두 반응의 효과크기는 통계적으로 구별되지 않았다. 사용자 관점에서 가져갈 숫자는 **효과크기 d ≈ 0.27–0.29(조건 vs 기저선)**, **조건 간 차이는 d ≈ 0.04–0.19로 작고 대부분 비유의**라는 점이다 — 영아·아동 대상 음식 cue vs 비음식 cue 같은 **조건 간 대비를 1차 결과로 잡으면 표본이 매우 커야 한다**는 검정력 근거로 쓸 수 있다. 또 **원시 농도가 아닌 개인별 효과크기(평균/시행 간 SD)를 종속변수로 삼는** 방법은 장비·기관이 섞인 다기관 fNIRS 설계에 바로 이식 가능하다. 단, 분석 대상이 사실상 **한 연구 계보(Gervain 및 공동연구자)·한 패러다임(반복 규칙 학습)**이라 일반화에는 한계가 있다.

# Reproducibility of infant fNIRS studies: a meta-analytic approach

- **저널/연도**: Neurophotonics 10(2), 023518 (2023년 3월 8일 온라인). 같은 호의 [[gervain-2023-using-functional-near-infrared-spectroscopy]]와 짝.
- **소속**: University of Padua · University of the Basque Country/Ikerbasque · Université Paris Cité/CNRS. 교신 Gemignani.

## 한 줄 요약
반복 기반(R; 예 ABB) vs 다양성 기반(N; ABC) 규칙을 다룬 영아 fNIRS 23개 연구(공개 12 + 미공개 11, 487명)의 **좌측 측두 ROI(ch 3·6)** 효과크기를 random-effects 메타분석과 개인 수준 혼합효과모형으로 분석한 결과, **연구·lab은 어떤 비교에서도 유의한 조절변수가 아니었고**, 효과크기는 **R vs 0 = 0.271(95% CI 0.144–0.398)**, **N vs 0 = 0.18**, **R vs N = 0.08(비유의)**이었다. 나이는 효과를 조절했다(6개월 > 신생아). fail-safe N = 126, funnel plot 비대칭 없음.

## 핵심 내용

### 배경
- 재현성 위기의 원인(문서화 안 된 방법 다양화, 불투명한 배제 기준, 영결과 미출판, HARKing, p-hacking)은 발달 연구에서 더 심하다: 결측 많음, 모호한 배제 기준, 짧은 세션 → 적은 시행, 작은 표본, 낮은 검정력. fNIRS는 표준화가 최근에야 시작되었다.
- 반복 기반 규칙 학습을 고른 이유: 비슷한 자극·설계를 쓴 공개·미공개 연구가 많아 **lab 간 변동**(장비, 실험자, 머리카락 밀도·색 같은 보고되지 않는 요인)을 추정하기 좋다. 목적은 이론이 아니라 **방법론적**.

### 자료
- PubMed·Google Scholar 검색("repetition-based regularity", "rule learning", "fNIRS", "infants") 43건 → 비전형 집단·비 NIRS 제외 → **공개 12개 연구** + 마지막 저자 lab의 **미공개 11개**(일부 박사논문). 다른 미공개 연구는 모른다고 명시.
- **총 487명, 0–9개월**, 4개국(캐나다·프랑스·이탈리아·미국), 4개 lab(Trieste·Paris·Vancouver·Boston). 연구별 n = 13–24.
- 비교별 포함 연구 수: **R vs 0 = 23, R vs N = 19, N vs 0 = 17**.
- 포함 연구 예: [[gervain-2008-the-neonate-brain-detects]]의 ABB-ABC·ABA-ABC(각 22명, Trieste), Gervain 등 2012(Vancouver), Bouchon 박사논문/2015(Paris), Berent 등 2021(6개월 시각), Wagner 등 2011(7·9개월, Boston, n = 13·15).
- 장비: Hitachi ETG-4000(695·830 nm, 10 Hz) 또는 NIRx NIRScout 8×16/10×8(760·850 nm, 15.625 또는 10.417 Hz). 광원 8–10개·검출기 8개, 간격 2.5–3 cm, 반구당 10–12채널.

### 전처리·효과크기 정의
- 연구 1–21: 원 출판과 같은 절차 — 수정 Beer–Lambert(경로길이×DPF = 1, 단위 mM·mm), **0.01–0.7 Hz 대역통과**, 0.2 s 내 >0.1 mM·mm 변화 또는 포화 시 블록 제거(채널별), 유효 블록 2개 미만 채널 제외. **시행 포함률 52–100%(평균 65.1%, SD 12.8%)**. 연구 22–23(Boston)은 저자에게서 받은 개인 평균만 사용 → 메타분석에만 포함.
- 시간창: 자극 시작부터 블록 종료 후 15 s까지 평균.
- **원시 농도는 사람·장비 간 비교 불가하므로 종속변수로 쓰지 않음**. 대신
  - 연구 수준 d(study): 개인 평균의 평균 ÷ SD, 표본 크기로 가중(Vd = (2n + d²)/4n).
  - 개인 수준 d(infant): 각 영아의 조건 평균 ÷ 시행 간 SD.
- ROI: **좌측 측두(ch 3·6)** — 원 신생아 연구에서 가장 강했고, 연령 간 해부 대응이 비교적 안정.
- 통계: metafor random-effects(REML) + lab·age(신생아/6/7/9개월)·반복 위치(초/말) 조절 메타분석; 개인 효과크기에 대한 선형혼합효과모형(random: study·lab·age → 수렴 실패 시 순차 제거, AIC로 선택); funnel plot(Kendall 순위상관)·fail-safe N.
- 분석 세트: Set 1 전체, Set 2 말소리 자극만(R vs 0: 20, N vs 0: 14, R vs N: 16), Set 3 말소리 인접 반복 3음절(R vs 0: 16, R vs N: 13).

### 결과 1 — 비조절 메타분석(HbO)
| 비교 | Set 1 | Set 2 | Set 3 |
|---|---|---|---|
| R vs 0 | **0.271** [0.144, 0.398], z = 4.20, p < 0.001 | 0.282 [0.146, 0.418] | 0.288 [0.136, 0.439] |
| N vs 0 | **0.18** [0.03, 0.33], p < 0.05 | 0.17 [0.01, 0.34] | — |
| R vs N | **0.08** [−0.06, 0.22], ns | 0.10 [−0.05, 0.25], ns | 0.14 [−0.04, 0.32], ns |
- 연령별(R vs 0, Set 1): 신생아 0.273, 6개월 0.289, 7–9개월 0.266. N vs 0: 신생아 0.14, 6개월 0.20, 7–9개월 0.25(나이와 함께 증가 경향). R vs N: 신생아 0.12 → 6개월 0.04 → 7–9개월 0(감소).

### 결과 2 — 조절 분석·편향
- **lab은 모든 비교·모든 세트에서 비유의**, 나이도 메타분석에서는 비유의(Set 3 R vs N에서만 경향: 신생아 절편 0.19, p < 0.1). **lab과 나이는 강한 공선성**(일부 나이는 일부 lab에서만 검사) → 혼합모형에서 함께 평가.
- 반복 위치(초/말)는 효과 없음.
- funnel plot 비대칭 없음(HbO R vs 0 Kendall τ = 0.05 등 전부 ns). **fail-safe N = 126**(R vs 0, Set 1).

### 결과 3 — 개인 수준 혼합효과모형(연구 1–21)
- HbO R vs 0: 나이 주효과 Set 1 F(1,410) = 3.96, p < 0.05(6개월 > 신생아, 경계적: t(19) = −1.97, p = 0.06); Set 2 F(1,343) = 5.48(t(26) = −2.33, p = 0.02); Set 3 F(1,266) = 7.02, p < 0.01(t(20) = −2.63, p = 0.01).
- HbR R vs 0: Set 1 F(1,414) = 6.34(t(19) = 2.49), Set 2 F(1,348) = 8.45(t(23) = 2.89), Set 3 F(1,270) = 11.95, p < 0.001(t(17) = 3.43).
- N vs 0, R vs N: 모든 세트에서 유의 효과 없음. **lab 효과는 어디에서도 없음**.

### 저자의 결론
- 장비·파장·머리카락 특성·실험 공간 등이 달라도 효과크기가 lab·연구 간에 통계적으로 구별되지 않음 → **영아 NIRS도 견고하게 재현된다**는 첫 증거.
- 효과크기는 R vs 0 ≈ 0.3(중간), N vs 0 0.14–0.20, R vs N 0.04–0.19(작음) — 행동 발달 연구와 비슷한 수준.
- 두 발달 경향: R vs N 차이는 나이와 함께 감소(특히 7개월부터; N 반응이 커지기 때문), R 반응은 0→6개월 증가.

### 한계·내부 불일치
- **ROI를 좌측 측두 한 곳으로 미리 고정** — 연구마다 최대 효과가 다른 곳에 있을 수 있음(저자 명시). 기능적·데이터 기반 ROI는 향후 과제.
- 연구 대부분이 **마지막 저자 lab과 그 공동연구자**에서 나왔고, 11/23이 미공개 — 독립 재현이라기보다 **같은 계보 내 일관성**에 가깝다. 그만큼 "lab 효과 없음"의 일반성은 제한적.
- lab·나이 공선성, 7·9개월은 Boston 2개 연구(개인 데이터 없음)뿐 → 혼합모형에 7–9개월이 빠져 **메타분석(R vs N 감소)과 혼합모형(R vs 0 증가)의 연령 결과가 서로 다른 것을 다룬다**(저자는 자료 차이로 설명).
- HbO 혼합모형에서 "6개월이 더 크다"는 해석에 붙은 추정치는 음수(−0.166, −0.27, −0.36), HbR에서는 양수(0.49, 0.78, 1.2)로 부호 관례가 설명되지 않는다.
- "**첫 영아 NIRS 메타분석**"이라고 주장하나, 짝 논문 [[gervain-2023-using-functional-near-infrared-spectroscopy]]는 Baek 등 2023 영아 fNIRS **탈락률 메타분석**을 함께 인용한다(주제가 효과크기는 아님).
- 모든 효과크기가 GLM·short-separation 없는 블록 평균 기반 — 두피·전신 혼입이 lab 간에 비슷하게 섞여 있을 가능성은 다루지 않음.

## 관련 페이지
- [[gervain-2008-the-neonate-brain-detects]] — 메타분석의 출발 연구이자 ROI(좌 측두 ch 3·6) 선정 근거. 이 논문의 ABB·ABA 두 실험이 데이터셋에 포함됨.
- [[gervain-2023-using-functional-near-infrared-spectroscopy]] — 같은 호 짝 perspective. 메타분석과 다기관 복제(ManyBabies 3 NIRS)를 재현성 대응의 두 축으로 제시.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 대조적 결론: 같은 데이터라도 **분석 파이프라인**에 따라 결과가 갈림. 본 논문은 lab마다 **동일 전처리**를 적용했기 때문에 lab 효과가 없었을 가능성을 함께 생각할 것.
- [[yucel-2021-best-practices-for-fnirs]] — 배제 기준·시행 포함률 보고 등 본 논문이 문제 삼은 항목의 체크리스트.
- [[wu-2022-rapid-learning-of-a]] — 같은 연구 질문 계열(신생아 말소리 학습)의 후속 단일 연구. 비보정 채널 P값을 쓴 점은 본 메타분석의 검정력 논의와 대비.
- [[rene-2025-prenatal-linguistic-exposure-shapes]] — 신생아 언어 fNIRS의 2025년 사례(Gervain 공저). 효과크기 f = 0.25를 가정한 사전 검정력 분석(최소 36명)을 했다는 점에서 본 메타분석의 "조건 간 차이는 작다"는 결과와 대조해 볼 것.
- [[concept-fnirs]] — fNIRS hub(재현성 절).
