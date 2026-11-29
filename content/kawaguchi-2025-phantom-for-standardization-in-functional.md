---
title: "Phantom for standardization in fNIRS, part 1: implementation and usage (Kawaguchi 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Neurophotonics. Phantom for standardization in functional near-infrared spectroscopy, part 1- implementation and usage.pdf"
authors: [Hiroshi Kawaguchi, Yukari Tanikawa, Toru Yamada, Marianne Floor-Westerdijk, Miriam van der Hoek, Lin Yang, Alexander von Lühmann, Patrick Britz, David R. Busch, Alessandro Torricelli, Antonio Pifferi, Dirk Grosenick, Heidrun Wabnitz]
year: 2025
journal: "Neurophotonics 12(4):045010 (Oct–Dec 2025; published 2025-12-05). DOI: 10.1117/1.NPh.12.4.045010"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> fNIRS 의료기기 국제표준 **IEC 80601-2-71**이 요구하는 표준 phantom을 실제로 만든 첫 공개 사례다(POM 감쇠체 2개 + 교체식 조리개 6 mm/4 mm). 총 광손실 약 **40 dB**, 조리개 전환 시 변화 **3.54–3.58 dB**로 규격(>40 dB, 3–4 dB)을 대체로 맞췄고, 일본·유럽 제조사 장비 **6대** 모두 "신호 크기 시험"(장비 출력 vs 기준 측정 차이 <5%)을 통과했다.
> - 섭식·[[concept-digital-therapeutics|DTx]] 연구실 관점에서 이 논문의 실용적 교훈은 **장비 간 HbO/HbR 절대값을 직접 비교하지 말라**는 것이다. 같은 감쇠 변화를 줘도 파장 조합(예: 695/830 vs 785/830 nm)과 장비 내부 흡수 스펙트럼(Wray vs Prahl) 선택에 따라 결과가 크게 달랐고, 한 장비는 ΔHHb·L > ΔO₂Hb·L로 순서까지 뒤집혔다. 다기관 섭식 연구나 장비 교체가 있는 종단 연구라면 **장비·파장·스펙트럼을 고정하고 보고**해야 한다.
> - 이 phantom은 **장비 성능 점검용**이지 뇌 활성·두피 혼입을 모사하지 않는다. 생리 혼입 문제는 [[tachtsidis-2016-false-positives-and-false]]·[[scholkmann-2022-systemic-physiology-augmented-functional]] 쪽에서 다뤄야 한다.

# Phantom for standardization in functional near-infrared spectroscopy, part 1: implementation and usage

- **저널/연도**: Neurophotonics 12(4):045010 (2025년 10–12월호), Research Paper. 2025-08-04 접수, 2025-11-05 수정, 2025-11-10 수락, 2025-12-05 게재. CC BY 4.0.
- **저자·소속**: 교신 Hiroshi Kawaguchi(일본 산업기술종합연구소 AIST). Artinis, NIRx(제조사), PTB Berlin, Politecnico di Milano, UT Southwestern 참여. IEC/ISO 공동작업반 "Oximeters" 활동의 결과. 산란·흡수 특성 측정과 Monte Carlo 모형은 동반 논문(part 2)에서 다룬다.

## 한 줄 요약
CW-fNIRS 장비 국제표준 IEC 80601-2-71(초판 2015, 2판 2025)의 성능 시험 대부분이 특정 혼탁 phantom에 의존하지만 그 구현이 공개된 적이 없었다. 저자들은 AIST와 일본 제조사들이 2010–2011년에 만든 phantom 시제품의 설계·재료 선택·광학 특성(광손실과 그 변화)을 보고하고, 일본(2010–2011)과 유럽(2022–2023 round-robin) 두 차례 측정 캠페인에서 여러 상용 장비로 주 시험인 "pathlength-dependent hemoglobin change" 시험을 수행해 시제품이 규격에 맞음을 보였다.

## 핵심 내용

### 배경 — 왜 표준 phantom인가
- fNIRS는 소아, 운동 재활, 보행처럼 다른 영상법을 쓰기 어려운 상황에 특히 유용하다. 정신의학·마취·신경학에서 주관적 평가를 보완하는 정량 biomarker 후보로도 거론된다. 일본에서는 여러 fNIRS 장비가 **PMDA 승인**을 받았고, **신경외과 수술 전 검사**와 **우울 상태 감별진단 보조**에 공공 의료보험이 적용된다.
- 임상 도입에는 표준화가 필수다. 일본 제조사들이 국내 표준을 만든 뒤 2011년 일본이 국제표준을 제안했다. **IEC 80601-2-71**("기능적 NIRS 장비의 기본 안전과 필수 성능에 관한 개별 요구사항")은 IEC 60601 의료전기기기 계열의 개별 표준이다. **CW-fNIRS만 다루고**, TD·FD fNIRS와 조직 산소측정기는 범위 밖이다. 초판 2015, 체계적 검토 후 2판 2025.
- 표준의 정량 성능 시험 대부분(신호 크기, SNR, 신호 안정성, 응답 시간, 신호 crosstalk)이 **"fNIRS standard phantom"**에 의존한다. 이 phantom은 사람 머리에 대한 fNIRS 측정과 비슷한 전체 확산 감쇠를 제공하고, 감쇠를 정해진 양만큼 바꾸는 장치를 갖춰야 한다. 기본 광학 개념은 Firbank & Delpy(UCL, 1994)가 장기 안정성 점검용으로 제시했다.

### 표준이 정한 요구사항
- 두 목표: (i) 사람 머리에서 나오는 빛처럼 **확산된 빛과 전형적인 총 감쇠**를 모사, (ii) 뇌 활성에 따른 혈색소 변화가 만드는 **감쇠 변화**를 모사. 머리 조직의 복잡한 빛 전파를 세부까지 모사할 필요는 없다.
- 구성: 혼탁한 원통형 감쇠체 2개 사이에 지름이 다른 교체식 원형 조리개 2개. 감쇠체의 크기, 흡수·환산 산란 계수, 표면 거칠기에 한계가 있고, 광학적으로 균질·등방이어야 한다.
- 상태 A(큰 조리개, 기준)의 **광손실(OL) > 40 dB**(일부 시험은 >60 dB). A→B 전환 시 **ΔOL 3–4 dB**. 두 조리개 지름 모두 **≤ 8 mm**. 재료, 정확한 치수, 조리개 크기는 정하지 않았고 광학 특성도 범위로만 정했다.
- OL = −10 log₁₀(P_ex,total / P_in). P_ex,total은 출구면 중앙에 붙인 **지름 8 mm 조리개**로 나가는 총 광출력.

### 시제품 구현
- **재료: polyoxymethylene(POM)** — 흰색 혼탁 플라스틱. 환산 산란 계수는 생체 조직과 대체로 비슷하고, 흡수 계수는 매우 낮으며 대부분 fNIRS 파장에서 거의 일정하다. 덩어리로 구하기 쉽고 가공이 쉽다.
- 치수(Fig. 1): 감쇠체 1(두께 20 mm, 지름 60 mm), 감쇠체 2(두께 10 mm, 지름 60 mm), 두 감쇠체 사이 1.2 mm. 0.5 mm 두께 알루미늄 slide bar(근적외선 반사를 줄이려 양극산화)에 조리개 **A 6.0 mm, B 4.0 mm**(면적비 2.25). 정지 장치로 조리개가 광축 중앙에 재현성 있게 오도록 했다. 표준에 없는 부품(검은 barrel cover, C-mount, optode·파워미터용 flange)은 주변광 차단(POM 흡수가 낮아 특히 중요)과 위치 재현성을 위한 것이다.
- **재료 선택**: POM copolymer 두 종(Duracon NE25X, Polypenco Acetal POM-NC)을 40 × 40 × 5 mm 조각 3개씩(표면 거칠기 Ra 0.8 μm)으로 깎아 적분구 분광광도계로 확산 반사율·투과율을 쟀다. 650–900 nm에서 시료 간 표준편차가 반사율 **0.16% vs 0.56%**, 투과율 **0.48% vs 0.58%**로 Duracon이 더 균질해 Duracon을 골랐다. homopolymer(Delrin 등 POM-H)는 "center line porosity" 문제가 알려져 있다.
- **60 dB용 필터**(OD 2 이상 = 투과 ≤1%) 비교:
  - 흡수형 ND 유리 NG3: 725–900 nm 투과 1–1.5%지만 670 nm에서 0.3% → 파장 의존성이 크다.
  - 반사형 ND520B: 강산란체 가까이 두면 빛이 phantom 안으로 다시 반사돼 필터 투과로 기대한 값보다 전체 투과가 **약 40% 많았다**(데이터 미제시) → 부적합.
  - 저반사 ND **OD 2.0 NIR #63-413**: 600 nm 1.28% → 845 nm 0.86%로 비교적 평탄 → 채택.

### 광학 특성 측정
- 광원: supercontinuum laser + 가변 필터, 600–845 nm, 대역폭 10 nm, 평균 출력 약 10 mW, 50 nm 간격. 출구에 8.02 mm 조리개를 붙이고 교정된 파워미터로 측정. 파워미터 감광면 크기(8.5 mm)와 거리 차이를 보정하는 복사 보정식을 적용했다. ΔOL은 slider를 손으로 여러 번 바꿔 가며 쟀다(레이저 출력 drift 억제).
- **OL(상태 A)**: 40 dB, 필터 추가 시 60 dB 요구를 "꽤 잘" 맞췄다. 측정값은 요구치보다 **약간 작았지만** 추정 총 불확도 **1 dB**(파워비 상대 불확도 20%)를 크게 넘지 않았다. 650→845 nm에서 **1.6 dB 감소**의 작은 파장 의존성이 있었는데, 60 dB 구성에서는 필터의 감쇠가 같은 범위에서 1.7 dB 늘어 거의 상쇄됐다. 불확도 요인: 파워미터의 6자릿수 선형성(10 mW 입력이 40 dB에서 1 μW, 60 dB에서 10 nW), 감광면 위치·지름·균질성의 불확실성.
- **ΔOL**: 면적비 2.25에서 기대값 **3.52 dB**. 측정값은 약간 커서 **600 nm 3.58 dB → 845 nm 3.54 dB**(파워비 0.9% 감소), 불확도 0.04 dB. 규격 3–4 dB 범위 안이다.
- 900 nm까지 쟀을 때 POM의 큰 흡수 peak 때문에 OL은 **45 dB**로 적당히 증가했고, ΔOL 변화는 850 nm 대비 **<0.06 dB 감소**로 아주 작았다. 상용 장비 대부분이 850 nm 이하 파장을 쓰므로 주 평가는 그 이하에서 했다.
