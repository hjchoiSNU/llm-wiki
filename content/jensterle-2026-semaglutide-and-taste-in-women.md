---
title: "Semaglutide and Taste in Women With Obesity and Polycystic Ovary Syndrome: A Randomized Placebo-Controlled Study"
type: paper
created: 2026-12-14
updated: 2026-12-14
source: "raw/2026 JCEM Semaglutide and Taste in Women With Obesity and Polycystic Ovary Syndrome.pdf"
authors: [Mojca Jensterle, Jernej Kovac, Andrej Vovk, Simona Ferjan, Saba Battelino, Tadej Battelino, Andrej Janez]
year: 2026
journal: "J Clin Endocrinol Metab 111(1):e270–e280"
doi: 10.1210/clinem/dgaf278
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **혀(전사체) → 미각 행동 → 뇌(fMRI)를 한 RCT 안에서 동시에 잰, 드문 3층 설계.** PCOS 동반 비만 여성 30명을 semaglutide 1.0 mg/주 vs 위약으로 16주 무작위 배정해: ① **미각 인지 점수가 향상**(11.9±1.9 → 14.4±1.0, ETD **+2.5점**, 95% CI 1.7–3.3, 주로 **저농도 단맛·짠맛 식별** 개선), ② **혀 생검 RNA-seq**에서 미각 전달·미뢰 재생 관련 유전자 **EYA1·PRMT8·CRLF1·CYP1B1이 하향**(위약군은 FDR 보정 후 유의 유전자 0), ③ **fMRI**에서 고열량 음식 시각단서에 대한 **배외측 putamen 활성 감소** + 식후 단맛 용액 자극에 대한 **angular gyrus 활성 증가**(둘 다 P<0.001).
> 사용자 lab에 주는 것은 **방법론 템플릿**이다. "GLP-1RA가 맛을 바꾼다"를 **설문(VAS·CoEQ)이 아니라 혀 조직·직접 화학자극·뇌 반응의 삼중 측정으로 잡는 구조** — 특히 **인간 혀 생검 전사체를 개입 전후로 얻는다**는 발상은 사용자의 [[proposal-oral-fat-taste-pleasure-desire|구강 지방 미각 제안서]]에 그대로 이식할 수 있다(지방 축으로 바꾸면 [[concept-cd36]]·[[concept-free-fatty-acid-receptors|FFAR]] 타깃 패널이 바로 생긴다). 또 **putamen↓(단서 반응) vs AG↑(실제 맛 자극)** 의 해리는 [[concept-liking-wanting|cue-driven wanting과 소비 시 감각처리가 반대로 움직일 수 있음]]을 인간에서 보여준다.
> ⚠️ **그러나 이 결과는 [[khan-2025-glp-1-receptor-agonists-significantly|Khan & Doty 2025]]와 방향이 정반대다**(향상 vs 저하). 설계 위계는 RCT인 이쪽이 높지만, **n=30 · PCOS 여성 전원 · 단일맹검 · 미각 과제가 "식별 점수"**(학습·연습 효과에 열려 있음, **기저 11.9/16에서 14.4/16은 천장 접근**)라는 제약이 있고, 저자 스스로 **"약물 효과인지 체중감소 효과인지 알 수 없다"** 고 적는다(semaglutide군 −7.8 kg). 두 논문의 충돌 관리는 [[concept-glp1ra-taste-chemosensation]]에.

# Semaglutide and Taste in Women With Obesity and PCOS (Jensterle 2026)

## 한 줄 요약
PCOS(Rotterdam phenotype A) 동반 비만 여성 30명(평균 33.7세, BMI 36.4)을 **semaglutide 1.0 mg 주1회 vs 위약**으로 16주 단일맹검 무작위 배정해, **4가지 기본맛 × 4농도 스트립 미각 인지검사 · 혀 생검 RNA-seq · 음식 시각단서와 단맛 용액에 대한 fMRI** 를 동시에 측정한 RCT로, semaglutide가 **미각 인지를 향상시키고 혀 전사체와 뇌 반응을 함께 바꾸었음**을 보고한다(JCEM 2026;111(1):e270–e280, Univ. Medical Centre Ljubljana).

## 핵심 내용

### Background
- 비만–미각 관계 문헌은 **일관되지 않고 방법론 의존적**이다: 비만이 미각 지각을 손상시킨다(가역적)는 보고, 비만군이 단맛을 덜 강하게 느껴 더 많은 단맛원을 요구한다는 보고, 체지방이 설유두(fungiform papillae) 밀도와 역상관이라는 보고, 미뢰 유전자 발현 변화 보고가 있는 반면, sweet-liking 표현형과 체지방의 관계를 부정하는 메타분석도 있다.
- **GLP-1의 미각 영향은 거의 미지**이며, 기존 임상연구는 전부 **간접 측정**이었다(저자 정리):
  - Flint: 1일 GLP-1 주입 → palatability 하위척도 중 **lunch appearance만** 유의, 맛·뒷맛·전반 기호성은 무변화.
  - Kadouh: liraglutide → VAS로 단·짠·지방·감칠 **욕구 감소**.
  - STEP 5: 19항목 CoEQ — **Craving for Savory**는 20·52·104주 모두 개선, **Craving for Sweet**는 20·52주 개선하나 **104주에는 유의하지 않음**. 사후분석에서 단맛/감칠 갈망 개선은 체중감소와 양의 상관.
- 즉 선행 문헌은 전부 **선호·갈망(preference/craving)** 이고, **혀에 직접 화학자극을 주는 인지 검사**는 없었다 — 이 논문의 빈틈 주장.

### Method — 3층 측정
- **설계**: 16주, **단일맹검**, 위약대조, 1:1 무작위(각 군 15명). semaglutide 1.0 mg 주1회.
- **대상**: PCOS Rotterdam **phenotype A**(불규칙 월경 + 고안드로겐증 + 다낭성 난소 형태) 동반 비만 여성. 기저 특성은 군간 균형(Table 1; ⚠️ 원 PDF 표의 열 정렬이 붕괴해 개별 수치의 행 귀속이 불확실 — 인용 전 원문 확인 필요). 기저 LDL만 P=.045로 차이.
- **미각 검사**: **4가지 기본맛 × 4농도 = 16개 스트립**을 혀에 직접 적용해 맛 품질을 식별 → 총점 16점.
- **혀 생검 + RNA-seq**: 개입 전후 혀 조직 생검. **SALMON(alignment-free)과 STAR(alignment-based) 두 파이프라인을 모두 돌려 교집합만 채택**하는 보수적 다층 전략 + FDR<0.05 + |fold change|>2.
- **fMRI**(AFNI 22.3.06, FSL topup으로 susceptibility 왜곡 보정, FWHM 4.0 가우시안 평활): ① **고열량 단맛·감칠맛 음식의 시각단서**(표준 유동식 섭취 후), ② **혀에 단맛 용액 적하 3초 → 증류수 6방울 → 삼킴, 시행간 16초**. **식전/식후(표준식 30분 후) 조건 분리.**

### Result

**① 미각 인지 — 향상**
- 총점 **11.9 ± 1.9 → 14.4 ± 1.0**, 위약 대비 **ETD +2.5점 (95% CI 1.7–3.3)**.
- 향상의 주된 출처는 **저농도 단맛·짠맛의 식별 개선**.

**② 혀 전사체 — 미각 관련 유전자 하향**
- 16주 시점 차등발현 유전자: SALMON 285개 / STAR 294개. |FC|>2 & FDR<0.05 조건에서 SALMON 10개, STAR 12개.
- **두 파이프라인 교집합에서 일관되게 하향**: **CRLF1 · CYP1B1 · PRMT8 · EYA1** (+ DCT는 역할 불명확해 본문 그림에서 제외).
- **위약군은 FDR 보정 후 유의 유전자 0개** — 저자는 이를 특이성의 근거로 든다.
- 기능 주석(저자): **EYA1 = 미각 전달(taste transduction)**, **PRMT8 = 수상돌기 성장·시냅스 성숙·가소성**, **CRLF1 = 미뢰 발달**, **CYP1B1 = Wnt 경로 → 미뢰세포 재생·분화**.
- ⚠️ 저자 스스로 다는 **대안 해석**: semaglutide·체중감소의 **전신 염증 감소**로도 설명될 수 있다. 그리고 **발현이 _하향_ 인데 기능은 _향상_** 이라는 방향 불일치를 논문은 명시적으로 해소하지 않는다.

**③ fMRI — 단서와 자극이 반대로 움직인다**
- **배외측 putamen**: 표준 유동식 섭취 후 **고열량 단맛·감칠맛 음식의 시각단서**에 대한 활성이 **감소**(semaglutide vs 위약, P<0.001).
- **angular gyrus(AG, 하두정피질)**: 식후 30분, **단맛 용액 vs 증류수** 자극에 대한 활성이 **증가**(P<0.001). **이 차이는 표준식 섭취 후 포만 상태에서만 검출**됐다.
- 저자 해석: AG는 직접적 미각계가 아니라 **다감각 통합·개념처리·주의 재배치의 교차 허브**이며, 인간 두정피질에 GLP-1 수용체가 보고돼 있다(ref 40). 즉 **미각경로 바깥에서 맛 지각·인지를 바꾸는 경로**일 수 있다.
- 선행 대조: liraglutide 연구에서는 **10일째 insula·putamen의 음식사진 반응 감소가 12주에는 사라졌다**(ref 37). 본 연구는 16주에도 유지 — 저자는 liraglutide vs semaglutide의 중추 작용 차이로 설명.

**대사·안전**
- semaglutide: 체중 **−7.8 kg (ETD, P<.001)** / −7.7% / BMI −2.8 / 허리둘레 −11.5 cm / **VAT 질량 −124.0 g** / HbA1c −0.2% / 공복혈당 −0.4 mmol/L / HDL −0.2, **심박수 +8.1 bpm(P=.053)**.
- 이상반응: semaglutide군 14/15(93%)—오심 46.6%, 설사 33%, 구토 20%, 두통 20%, 복통 20%. 위약군 3/15(20%). **전부 경·중등도, 중대 이상반응 없음**.

### Claim
- PCOS 동반 비만 여성에서 semaglutide는 **미각 인지 점수를 높이고, 혀 전사체를 바꾸고, 음식 단서·단맛 자극에 대한 뇌 반응을 수정했다**.
- 세 가지 모두 **처음 보고**(직접 화학자극 기반 RCT, 인간 혀 조직 전사체, 단맛 용액 fMRI).

## ⚠️ 한계
- **저자 명시**: (i) 실험실 환경의 미각검사가 일상 경험을 반영하지 않을 수 있음, (ii) 미각은 유전·경험에 따라 개인차가 크다, (iii) **PCOS 무배란 폐경전 여성이라는 매우 특수한 코호트** — 남성·비PCOS 여성으로 일반화 제한, (iv) mRNA는 단백질 수준·활성을 대변하지 않음, (v) **bulk RNA-seq이라 이질적 혀 조직 안에서 어느 세포가 변했는지 모른다**(미각수용체세포/지지세포/신경요소 구분 불가), (vi) **"약물 효과인지 체중감소 효과인지 알 수 없다"**.
- **위키에서 추가로 다는 주의**:
  - **단일맹검**이며 맹검 확인 절차가 기술되지 않았다. 오심 93% vs 20%는 사실상 **참가자가 배정을 추정할 수 있게 한다**.
  - 미각 **인지(recognition) 점수는 학습·연습 효과에 취약**하다. 위약군의 전후 변화가 본문에 수치로 제시되지 않아(Fig. 3A의 그림으로만) 연습 효과의 크기를 독립적으로 평가하기 어렵다. **기저 11.9/16 → 14.4/16은 천장(16점)에 근접**한다.
  - **n=15/군**에서 RNA-seq·fMRI·행동을 모두 돌렸다. 이중 파이프라인 교집합이라는 보수적 처리를 했어도 **전사체 발견은 탐색적**이다.
  - fMRI 결과의 **다중비교 보정 방식**이 본문에서 명시되지 않는다(P<0.001만 제시).
  - 결과 위계(1차/2차 종결점)와 사전등록 여부가 본문에서 확인되지 않는다.

## 사용자 연구 관점의 함의
1. **설계 이식** — "말초 수용기 조직 + 직접 화학자극 행동 + 중추 반응"의 3층을 한 RCT에 넣는 틀은 **지방 미각**으로 그대로 옮길 수 있다. 혀 생검 패널을 [[concept-cd36|CD36]]·[[concept-free-fatty-acid-receptors|GPR120/GPR40]]로 바꾸고, 자극을 지방 유화액으로 바꾸면 [[proposal-oral-fat-taste-pleasure-desire]]의 인간 팔이 완성된다.
2. **putamen↓ / AG↑ 해리** — **단서에 대한 반응은 내려가고 실제 맛 자극에 대한 피질 반응은 올라간다**. [[concept-liking-wanting|wanting ↓ · 감각/의미 처리 ↑]]라는 읽기가 가능하고, 이는 [[molina-2026-semaglutide-quiets-food-noise-in|Molina 2026]]의 설치류 결과(wanting만 하락, liking 보존)와 **같은 방향**이다. 사용자의 [[concept-need-motivation-pleasure-utility|NMPU]] 틀에서는 Motivation↓ · Pleasure 보존에 해당.
3. **"식후에만 나타난다"** — AG 효과가 포만 상태에서만 검출된 점은 **대사 상태가 미각 처리의 게이트**임을 뜻한다. 사용자 lab의 [[concept-metabolic-interoception|대사 내수용]] 라인과 직결되며, 모든 인간 미각 실험에서 **prandial state를 설계변수로 고정**해야 한다는 실무 교훈.
4. **PCOS라는 창** — 고안드로겐·인슐린저항이 미각·보상에 미치는 영향은 위키에 자료가 없다. 이 코호트 특이성은 일반화의 약점이자, **성호르몬×GLP-1×미각**이라는 미개척 축의 입구다.

## 관련 페이지
- [[concept-glp1ra-taste-chemosensation]] — Khan & Doty와의 충돌 관리 hub
- [[khan-2025-glp-1-receptor-agonists-significantly]] — 정반대 방향(미각 저하) 사례-대조
- [[chong-2026-changes-in-eating-behaviour-during]] — 환자 1인칭: 오심 유무로 기호성 방향이 갈린다
- [[molina-2026-semaglutide-quiets-food-noise-in]] — wanting 선택적 하락(설치류 대응물)
- [[concept-glp-1]] · [[concept-glp1ra-cns-penetrance]] — 약리 hub
- [[concept-taste-valence-coding]] · [[concept-fat-taste]] · [[concept-cd36]] — 미각 부호화·수용체
- [[concept-liking-wanting]] · [[concept-need-motivation-pleasure-utility]] — 해리 해석 틀
- [[concept-metabolic-interoception]] — 식후에만 나타난 효과
- [[proposal-oral-fat-taste-pleasure-desire]] — 이 설계를 이식할 사용자 제안서
- [[concept-cue-reactivity]] — putamen 단서 반응 감소
