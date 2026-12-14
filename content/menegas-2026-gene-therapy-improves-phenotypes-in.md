---
title: "Gene therapy improves phenotypes in a SHANK3 marmoset model of autism"
type: paper
created: 2026-12-14
updated: 2026-12-14
source: "raw/2026 Nature. Gene therapy improves phenotypes in a SHANK3 marmoset model of autism.pdf"
authors: [William Menegas, Xian Gao, Erin Corbett, Kimberly Beliard, Kirsten Levandowski, Ken Y. Chan, Benjamin E. Deverman, Qiangge Zhang, Robert Desimone, Guoping Feng]
year: 2026
journal: Nature
doi: 10.1038/s41586-026-11397-4
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **이 논문의 진짜 산출물은 치료제가 아니라 _전임상 검증 틀_ 이다.** MIT McGovern(Feng·Desimone)이 AAV 캡시드 하나에 들어가는 **축소형 SHANK3 전이유전자(miniSHANK3)** 를 만들고, **마우스와 마모셋에서 _같은 치료제를 평행 검증_** 했다. 마모셋은 **정맥 1회 전신 투여**만으로 새 자극 반응·사회적 상호작용·터치스크린 인지과제의 일부, 그리고 **휴지기 fMRI의 피질–선조체 연결성**이 개선됐다(WT 13 / SHANK3⁺^/⁻ 6 / 치료 7).
> 섭식 연구자에게 중요한 것은 SHANK3가 아니라 **방법론 세 가지**다. ① **"설치류에서 효능, 영장류에서 독성"이라는 기존 CNS 유전자치료 관행을 깨고 영장류에서도 _효능_ 을 본다** — 종간에 갈리는 형질(감각 우선순위·사회구조·피질 구성)을 다루는 분야라면 **종 특이적 위양성**을 거르는 두 번째 독립 증거선이 된다. 사용자 lab의 인간 번역 라인(NMPU·DTx·시상하부 회로)이 늘 부딪히는 바로 그 문제다. ② **다영역 복합 표현형 + 개체 수준 분류기** — NHP는 대규모 코호트가 불가능하므로, 저자들은 행동/사회/인지/fMRI **4개 도메인 복합지표**와 **개체를 분류하는 모델**을 쓴다. "**집단 평균이 아니라 개체가 치료됐는가**"를 묻는 통계 틀은 **치료반응 이질성**이 핵심인 비만 약물 연구([[concept-glp1ra-response-variability]])에 그대로 필요하다. ③ **전신 AAV로 뇌에 도달시키는 공학**(Deverman 그룹 캡시드) — [[concept-blood-brain-barrier-shuttle|BBB 통과 전달]] 문제의 현재 최전선.
> ⚠️ **저자 스스로 "exploratory study"라고 쓴다.** 마모셋 n은 군당 6–8, **구제는 부분적**(마우스 rotarod는 미회복, 인지 일부 지표는 비유의), 개체 변이가 크다. fMRI의 region-to-region 그래프는 **"정량적 주장을 지지하지 않는 탐색적 시각화"** 라고 원문이 명시한다. 그리고 **이미 인간 1/2상이 진행 중이다**(NCT06662188) — 즉 전임상 근거의 강도와 임상 진입 속도 사이의 간극을 **논문 자신이 "독립 재현 연구가 필요하다"** 는 문장으로 메우고 있다.

# Gene therapy improves phenotypes in a SHANK3 marmoset model of autism (Menegas 2026)

## 한 줄 요약
시냅스후 비계단백질 **SHANK3**의 반수부족이 일으키는 단일유전자 자폐 모델에서, **AAV 1개 캡시드에 들어가도록 축소한 miniSHANK3를 전신 정맥 투여**해 **마우스와 마모셋 양쪽에서** 행동·시냅스·회로 이상의 **부분적 개선**을 보고한 Nature 논문(2026, MIT Yang Tan Collective·McGovern·Broad Stanley Center, open access).

## 핵심 내용

### Background — 왜 유전자 _대체_ 인가
- **SHANK3**는 글루탐산성 시냅스의 발달·기능·가소성에 핵심인 **시냅스후 비계(scaffolding) 단백질**. 22q13.3 결손은 **Phelan–McDermid 증후군**(지적장애·전반발달지연·근긴장저하·심한 언어지연·자폐행동), SHANK3 코딩영역에 국한된 병원성 변이도 사실상 구분되지 않는 증상을 낸다. 즉 **SHANK3 기능상실/반수부족은 중증 자폐의 단일유전자 원인**.
- 비계단백질이므로 결손 시 **다른 비계단백질·글루탐산 수용체·이온통로·접착분자가 시냅스에서 동시에 소실**되며, 그 양상이 **뇌영역 특이적**이다. 따라서 **하류 경로 하나를 겨냥하는 약물 전략은 충분하지 않을 가능성이 높고**, 비계단백질 자체는 약물화(druggable)가 어렵다 → **유전자 대체**로 간다.
- **마모셋(Callithrix jacchus)** 을 고른 이유: 작은 체구·빠른 번식주기, 그리고 **인간처럼 고도로 사회적이며 시각·청각 기반 사회적 상호작용을 광범위하게 사용**한다. CRISPR–Cas9로 SHANK3 변이 NHP 제작이 가능해진 것이 전제.

### Method
- **치료제**: **miniSHANK3** — 전장 SHANK3를 AAV 단일 캡시드 포장 한계에 맞게 **축소 설계**한 전이유전자. **AAV-miniSHANK3를 1회 전신(정맥) 투여**.
- **마우스**: Shank3⁻^/⁻(및 Shank3⁺^/⁻)에 단회 투여 → 행동 배터리(이동량·rearing·elevated zero maze 불안·rotarod·사회적 상호작용), 시냅스후 단백질 동원, **피질–선조체 시냅스 전달** 전기생리.
- **마모셋**: SHANK3 변이 마모셋(**두 F0 창시자 계통**, 둘 다 같은 엑손의 틀이동 변이) — WT / SHANK3⁺^/⁻ 비치료(SH) / 치료(GT) 비교.
  - 평가 도메인 4개: **행동**(새 자극 반응) · **사회** · **인지**(터치스크린 과제) · **휴지기 fMRI**. 각 도메인에 **4개 종결점**.
  - **실험자 맹검**: 동물에 ID 번호를 부여하고 유전형·치료 상태에 대해 맹검(마우스 실험도 동일).
- **벡터 분포**: GFP 리포터가 아니라 **치료 벡터 자체의 전사체를 WPRE3 in situ hybridization으로 정량**.
- **통계 전략**: 도메인별 복합지표 + **개체 수준 분류기**. 과적합 우려에 대한 대조로 **WT vs 치료 마모셋을 분류기가 구분하지 못함**을 보였다(구분됐다면 "치료군이 WT와 다르다"는 뜻이 되므로).

### Result

**마우스**
- 단회 투여로 **이동량·rearing·elevated zero maze 불안 지표가 WT 수준으로 회복**.
- **사회적 상호작용**: 변이체에서 감소한 상호작용 시간이 **치료군에서는 WT와 차이 없음**.
- **rotarod(운동 협응·균형)은 여전히 WT보다 낮다 → 부분 구제**(저자 명시).
- 시냅스후 단백질 동원 증가, **피질–선조체 시냅스 전달 개선**.

**마모셋 — 휴지기 fMRI 연결성 (Fig. 5, n = WT 13 / SH 6 / GT 7)**
- **시각피질 global connectivity**: Kruskal–Wallis H=10.71, P=0.005 (WT vs SH P=0.002; **SH vs GT P=0.028**).
- **전두–선조체 ROI**: H=9.66, P=0.008 (WT vs SH P=0.010; **SH vs GT P=0.010**).
- **피질–피질 연결성은 군간 차이 없음**(H=2.27, P=0.32) — 반면 **피질–선조체는 유의**(H=11.08, P=0.004; WT vs SH P=8.9×10⁻⁴; SH vs GT P=0.028). 즉 **선조체 쪽 축이 선택적으로 영향받고 선택적으로 회복**된다.
- 정규화 피질–선조체 연결성이 **WT에서는 6개 피질영역 모두 0과 유의하게 다르고**, **SH에서는 어느 영역도 0과 다르지 않으며**(전부 보정 후 P=1.0), **GT에서는 다시 유의**해진다. 이 세 패널의 대비가 이 논문에서 가장 깔끔한 그림이다.
- ⚠️ 원문 주석: **region-to-region 연결성 그래프(Fig. 5a, 5c)는 "정량적 주장을 지지하지 않는 탐색적 시각화"**.

**마모셋 — 행동·사회·인지**
- 치료 동물은 **새 자극에 대한 반응, 새로운 사회적 상호작용, 인지과제 수행의 일부**에서 SHANK3⁺^/⁻의 표현형을 보이지 않았다.
- 도메인별 분류기 점수에서 행동·사회·인지·fMRI 모두 군 분리(각각 ***/***/**/**).
- ⚠️ **모든 측정이 치료–비치료 간 유의차를 보인 것은 아니다**(저자 명시, 예: Cognitive 4는 GT–SH 대비에서 NS).
- **개체 변이가 크다** — 유전적 배경·발달 궤적·환경 요인 탓으로 추정. 저자들은 이를 한계이자 **"개체 수준 통계 틀이 필요하다"는 연구 의제**로 전환한다.
- **교란 점검**: 성비 불균형을 배제하기 위해 단일 성별로 제한해도 같은 결과; **두 창시자 계통 중 하나로 제한해도 같은 결과**.

**분포·발현·안전성**
- AAV 발현 세포가 **뇌 전체에서 검출**되되 비율은 **후뇌·시각피질·시상·소뇌에서 가장 높고 전두피질·선조체에서 낮다**(GFP 리포터 패턴과 대체로 일치). ⚠️ **치료 효과가 가장 뚜렷한 전두–선조체가 오히려 전달 효율이 낮은 영역**이라는 비대칭은 논문이 해소하지 않는다.
- 치료 **4년 후** 두 마리의 단일핵 RNA-seq: SHANK3 전사체 **약 2배 증가**(modest).
- **과발현 위험을 저자가 명시적으로 다룬다** — 생식선 Shank3 과발현 마우스는 흥분/억제 균형 이상과 조증 유사 행동을 보인다는 선행 보고가 있으나, **이 용량에서는 마우스·마모셋 모두 이상 행동이 관찰되지 않았고**, miniSHANK3를 주입한 Shank3⁺^/⁻·Shank3⁻^/⁻ 마우스에서 **발작 유사 활동도 없었다**. 차세대 과제는 **내인성 수준에 정밀하게 맞추는 발현 제어**.
- 생존·체중·ALT·크레아티닌을 5년까지 추적한 패널 제시(Fig. 6j–l).

### Claim
- **종을 가로질러** miniSHANK3 유전자치료가 회로 기능과 행동을 개선한다.
- **마우스 + 마모셋 병행 검증**은 **종 특이적 위양성**을 막는 전임상 틀이 된다 — 지금까지 CNS 유전자치료(예: 척수성 근위축증의 전신 AAV9)는 **설치류에서 효능, NHP는 독성 시험용**이라는 분업이었다.
- **독립 재현 연구를 통한 추가 번역 평가를 지지한다**(초록의 마지막 문장).
- **인간 1/2상이 이미 진행 중**(ClinicalTrials.gov **NCT06662188**).

## ⚠️ 한계
- **저자 스스로 exploratory study로 규정.** NHP 군당 n = 6–8(fMRI: 13/6/7), 대규모 코호트·독립 재현이 불가능한 조건.
- **부분 구제**: 마우스 rotarod 미회복, 마모셋 인지 일부 종결점 비유의.
- **개체 변이가 커서 집단 통계로는 "누가 치료됐는가"를 말할 수 없다**(저자 명시, 이것이 논문의 주요 미래 과제).
- **fMRI 네트워크 그래프는 탐색적 시각화**이며 정량 주장 불가(원문 명시). 또 WT 코호트 전체를 스캔하지 못한 제약이 본문에 언급된다.
- **전달 분포와 효과 영역의 불일치**(선조체·전두피질 전달률이 낮은데 그곳 연결성이 회복됨)에 대한 기전 설명이 없다.
- **장기 안전성**은 n이 매우 작고(4년 sn-RNA-seq은 2마리), 과발현 독성은 "관찰되지 않았다" 수준이지 배제된 것이 아니다.
- 이해관계·자금: 원문 competing interests 및 Nature 온라인 자료 참조(이 위키에 보충자료 없음).

## 사용자 연구 관점의 함의
1. **종간 번역 실패를 설계로 막는 틀** — 사용자 lab의 반복되는 문제는 "설치류 회로 발견이 인간으로 가지 않는다"이다. 이 논문의 답은 **같은 개입을 두 종에서 _평행하게_, 같은 도메인 구조로 검증**하는 것이다. 마모셋은 사회성·시각 의존이라는 점에서 인간에 가깝고, **섭식·보상 연구에도 적용 가능한 NHP 플랫폼**이다(위키의 [[ha-2024-hypothalamic-neuronal-activation-non-human|NHP 시상하부 활성화]] 자료와 같은 줄).
2. **개체 수준 반응 판정** — "집단 평균이 유의한가"가 아니라 "**이 개체에서 치료가 작동했는가**"를 묻는 분류기 기반 틀은, **치료반응 이질성이 본질**인 영역에 바로 필요하다: [[concept-glp1ra-response-variability]], [[su-2026-genetic-predictors-of-glp1-receptor]], [[concept-digital-therapeutics|DTx]]의 개인화. **분류기 과적합 대조(WT vs 치료군이 구분되지 않음을 보이기)** 는 모방할 가치가 있는 통계 관행이다.
3. **피질–선조체 축의 선택적 취약성** — 피질–피질은 멀쩡한데 **피질–선조체만 무너지고 또 회복된다**. 선조체를 중심에 둔 위키의 자료들([[concept-medium-spiny-neuron]], [[concept-nucleus-accumbens]], [[fallon-2026-striatal-pathways-dissociably-control-action]], [[concept-striatal-dopamine-gradient]])과 접속하며, **강박적·반복적 행동**의 회로 가설([[concept-compulsion]])과 같은 좌표다.
4. **전달 공학** — 전신 AAV로 뇌에 도달시키는 캡시드 공학(Deverman)은 [[concept-blood-brain-barrier-shuttle|BBB 셔틀]]·[[dolgin-2026-brain-shuttle-biologics-chart-new|brain shuttle 생물학제제]] 라인과 같은 문제를 다른 수단으로 푼다. 반대로 [[dai-2026-chemogenetic-neuromodulation-for-refractory|Dai 2026]]은 **국소 정위 주입**을 택했다 — **전신 vs 국소**는 표적 크기·필요 특이성·안전성이 결정한다.
5. **번역 속도에 대한 경고로도 읽을 것** — n=6–8의 탐색적 NHP 연구와 동시에 인간 1/2상이 돌아간다. 사용자가 전임상 근거를 인용해 임상 제안서를 쓸 때, **"어느 정도 근거에서 임상에 들어가는가"의 현실 기준점**으로 쓸 수 있는 사례다.

## 관련 페이지
- [[dai-2026-chemogenetic-neuromodulation-for-refractory]] — 같은 해의 인간 AAV CNS 적용(국소 주입·화학유전학 스위치)
- [[concept-chemogenetics-dreadd]] — AAV 기반 세포형 특이 조작 hub
- [[concept-blood-brain-barrier-shuttle]] · [[dolgin-2026-brain-shuttle-biologics-chart-new]] — CNS 전달 문제의 다른 해법
- [[concept-medium-spiny-neuron]] · [[concept-nucleus-accumbens]] · [[concept-striatal-dopamine-gradient]] — 피질–선조체 축
- [[concept-compulsion]] — 반복·강박 행동의 선조체 가설
- [[ha-2024-hypothalamic-neuronal-activation-non-human]] — NHP 플랫폼의 위키 내 선례
- [[concept-glp1ra-response-variability]] · [[su-2026-genetic-predictors-of-glp1-receptor]] — 개체 수준 치료반응 문제
- [[concept-joint-brain-behaviour-modelling]] · [[concept-computational-ethology]] — 다영역 표현형화·행동 정량화
