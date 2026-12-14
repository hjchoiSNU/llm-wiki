---
title: "Optogenetic mimicry of drug action: Tools and models to dissect the dopamine-dependent core of addiction"
type: paper
created: 2026-12-07
updated: 2026-12-14
source: "raw/2026 Neuron. Optogenetic mimicry of drug action-.Tools and models to dissect the dopamine-dependent core of addiction.pdf"
authors: [Christian Lüscher, Laurena Python, Yu Liu, Fabrice Chaudun, Vincent Pascoli]
year: 2026
journal: Neuron
doi: 10.1016/j.neuron.2026.06.011
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **약물을 빼고 도파민만 남겼더니 중독의 핵심이 그대로 재현됐다.** [[person-luscher-christian|Lüscher]] lab이 10년간 축적한 oDASS/oGABAsi를 "약리학 없는 중독 모델"로 정리한 리뷰다. 핵심 개념 이동은 두 가지: ① 중독의 충분조건은 약물 분자가 아니라 **스스로 유발한(self-induced) mesolimbic 도파민 transient**이고, ② 따라서 "용량"은 약리학 대신 **burst 수(2 vs 30)·주파수·지속시간으로 적분 가능한 실험 파라미터**가 된다.
> 사용자 lab에 직접 쓰이는 지점은 **자연보상 경쟁 실험의 설계 문법**이다. oDASS는 지방·sucrose와 **상호배타적 선택(choice) 과제**에서 강도를 올리고 내려 선호를 뒤집을 수 있는 유일한 "적분 가능한 인공보상"이며([[pascoli-2026-conditioned-accumbal-dopamine-transients|Pascoli 2026]]), 여기에 처벌을 얹으면 ~50%만 지속하는 **양봉분포**가 드러난다 → [[concept-compulsion|강박]]의 조작적 정의를 과식 연구로 이식할 때 필요한 바로 그 틀. 또 **OFC→dorsal striatum potentiation을 in vivo LTD로 되돌리면 강박이 사라진다**는 인과 결과는 [[concept-digital-therapeutics|DTx]]·[[concept-deep-brain-stimulation|neuromodulation]]을 "증상 억제"가 아닌 **시냅스 depotentiation** 으로 설계하는 근거다 → [[concept-drug-evoked-synaptic-plasticity]].
> ⚠️ 유추의 한계를 분명히 할 것. oDASS는 **자연보상 모델이 아니다** — 저자들 스스로 "음식 도파민은 예측되면 감쇠하지만 약물/oDASS 도파민은 지속된다"를 모델의 전제로 쓴다. 즉 oDASS는 음식 보상을 모사하는 게 아니라 **음식과 경쟁하는 비정상 교사신호**를 모사한다. Need(배고픔)·구강/장내 경로·post-ingestive 신호·금단이 모두 빠져 있어 [[concept-need-motivation-pleasure-utility|NMPU]]의 Need 축과 [[concept-negative-reinforcement-hyperkatifeia|음성강화]] 축은 이 모델로 접근할 수 없다(저자들도 인정).

# Optogenetic mimicry of drug action (Lüscher 2026)

## 한 줄 요약
중독성 약물의 공통분모가 **NAc 도파민 상승** 하나라면, 약물 없이 그 도파민만 동물이 스스로 유발하게 해도 중독의 핵심이 재현되어야 한다 — 이 예측을 **oDASS**(VTA 도파민 뉴런 직접 광자극 자기자극)와 **oGABAsi**(중뇌 GABA 중간뉴런 광억제를 통한 disinhibition) 두 프로토콜로 검증한 결과를 정신자극제·오피오이드 모델과 항목별로 대조하고, **"oDASS는 중독 증후군 전체의 모델이 아니라 그 도파민 의존적 핵심(DA-dependent core)의 모델"** 이라고 스스로 범위를 한정한 Neuron 리뷰(Neuron 114:4143–4155, 2026-11-25, Univ. of Geneva, CC BY).

## 핵심 내용

### Background — 왜 optogenetic mimicry인가
- **약리 모델의 구조적 결함**: 정맥 자가투여(i.v. self-administration)는 face·construct·predictive validity를 모두 갖춘 gold standard지만, 모든 약물은 중독과 무관한 off-target 효과를 함께 낸다 — 오피오이드의 강력한 **진통**, 코카인의 **혈압 상승**. 여기에 카테터 막힘, amphetamine류 독성 같은 기술적 제약이 겹친다. 이 잡음이 "중독 관련 기전"의 시야를 가린다는 것이 저자들의 출발점.
- **공통분모 = NAc 도파민**: 분자 표적이 전부 다른 중독성 약물들이 **세 가지 세포 기전**으로 수렴해 NAc 도파민을 올린다(Lüscher & Ungless 2006의 mechanistic classification, Figure 1B) — ① 정신자극제: **DAT 재흡수 차단**, ② 오피오이드: **GABA 뉴런 억제 → DA 뉴런 disinhibition**, ③ 니코틴: DA 뉴런 **직접 흥분 + 말단 방출 촉진**. 반대로 psychedelics 같은 "비중독성 drug of abuse"는 이 수렴점을 쓰지 않는다. → [[concept-dopamine-reward-system]]
- **ICSS의 세포형 특이적 후속**: oDASS는 1954년 Olds & Milner의 MFB **ICSS와 개념적 단절이 아니라 그것의 정교화**라는 것이 저자들의 자기 위치규정. ICSS는 D1R 길항제·D1R 유전자 결손으로 차단되지만 **D2R 개입으로는 차단되지 않으며**, 약물 저용량에서 촉진·고용량에서 occlusion되어 공통 기전을 시사했다. 다만 MFB는 LH를 종주하며 도파민·세로토닌·노르아드레날린 축삭이 섞인 다발이어서 전기자극으로는 회로·가소성 기전을 분해할 수 없었다. → [[concept-lateral-hypothalamus]]
- **구성 타당도의 보조 근거**: 동물은 D1/D2 agonist나 DA uptake inhibitor를 전신·NAc 국소로 자가투여한다.

### 두 프로토콜의 구성 (Figure 2, Table 1)
| | **oDASS** | **oGABAsi** |
|---|---|---|
| 마우스 라인 | DAT-Cre (**heterozygous** 교배 권장) | GAD2-Cre (변이형: **μOR-Cre → oMORsi**) |
| opsin | 흥분성(ChR2, Chrimson) | 억제성(ArchT3.0) |
| 작용 방식 | VTA DA 뉴런 **직접 자극** | VTA GABA 뉴런 억제 → **disinhibition** |
| 광 파라미터 | 473 또는 595 nm, **15초간 30 bursts @ 2 Hz**, 각 burst = **5 pulses, 4–10 ms, 20 Hz** | **593 nm 연속광 5–7.5초** |
| 발화 통제 | 실험자 지정(imposed), **ms 단위 정밀** | 회로 동역학에 의한 emergent — **in vivo 발화 패턴 미규명** |
| 반응률(안정기) | **~2 stimulations/min** (수일 훈련 후) | **~3 inhibitions/min** (5–7일) |
| 핵심 한계 | 인공적 발화 패턴 | 통제 정밀도 낮음, spike 구조 불명 |

- **operant 구조**: FR1에서 레버 1회 → 1–2초 cue light → **5초 지연** → 광자극.
- **"용량-반응곡선"**: burst 수를 10/20/30/40으로 적정하면 고전적 dose-response가 나오고 **half-maximal이 ~30 bursts** — 약리 패러다임의 **ED₅₀ 등가물**. 이것이 oDASS를 "적분 가능한 보상"으로 만드는 핵심 장치.
- **시간척도의 결정적 차이**(Figure 2C): dLight로 측정한 NAc 도파민 transient는 광유전 조작에서 **초(seconds)** 단위, 복강 투여 fentanyl 0.3 mg/kg·cocaine 10 mg/kg에서는 **분(minutes)** 단위. 저자들 스스로 캡션에 명시한다(n: oDASS 5, oGABAsi 3, fentanyl 9, cocaine 9).
- oGABAsi의 도파민 급증 폭은 oDASS와 **비슷**하며, 행동 반응은 유발된 도파민의 **크기·지속시간에 비례(scale)** 한다.
- **투사 특이성**: SNc·VTA 모두 어느 정도 자기자극을 지지하지만, **유연하고 지속적인 추구는 mesolimbic(VTA)에서만** 나오고 nigrostriatal은 시간 제한적·비확장적(non-scalable) action-specific 학습만 매개. **TH-Cre는 부적합**(VTA 바로 ventral의 interpeduncular nucleus에 off-target 발현), DAT-Cre homozygous·DAT-IRES-Cre는 **DAT 발현 감소·재흡수 손상**. → [[concept-striatal-dopamine-gradient]]
- **측정법**(Box 1, Figure 3): microdialysis(특이도↑·시간해상도↓) → FSCV(시간해상도↑·특이도↓, DA/NE 구분 난점) → **dLight/GRAB**(특이도·시간해상도 모두↑, ΔF/F 상대값) → **FLIM**(발현 비의존, 절대값 보정 → 개체 간 비교 가능). FSCV로 측정한 OFC 도파민은 NAc보다 **~10배 낮은 농도**.

### RPE의 "탈취(usurpation)" — 학습 기계의 납치
- 저자들은 burst 발화 = **RPE** 라는 합의를 전제로 쓴다. 투사별 분업: **NAc core 투사 DA 뉴런 = RPE**(cue·오차 신호 빠름), **NAc shell 투사 = 목표지향 행동·상대적 보상 기대**(행동·기대 국면에서 ramp) → 연합학습 채널과 동기 채널의 병렬 구조. **LH 투사 DA 뉴런은 RPE를 부호화하며 D2R 의존적으로 orexin 뉴런 활성을 조절**. → [[concept-reward-prediction-error]] · [[concept-orexin-neurons]] · [[overview-dopamine-roles-by-striatal-region]]
- 인과 증거: 광자극으로 positive RPE를 모사하면 보상추구가 **유발**되고(Steinberg 2013), 원래 학습되지 않을 cue에 대한 **unblocking을 구제**한다 — 단순히 보상 가치를 증폭한 게 아니라 **prediction error 신호를 생성**해서. 고주파·충분한 반복에서는 이 효과가 **unbounded** 가 되어 인공 오차가 자연 오차를 덮어쓴다. oDASS를 CS 후에 생략하면 **도파민 dip**이 관찰된다([[pascoli-2026-conditioned-accumbal-dopamine-transients|Pascoli 2026]]) — RPE 부호화의 추가 증거.
- **핵심 명제(저자들의 해석적 주장)**: 음식 같은 자연보상의 도파민은 예측되면 **감쇠**하지만 약물의 도파민은 **약물 복용 전체에 걸쳐 지속**된다 → 만성적 **비정상 교사신호**가 약물 선행 cue·행동을 과대평가시키고 경쟁 행동을 밀어낸다(Redish 2004; Schultz 2011). → [[schultz-2016-dopamine-reward-prediction-error-signalling]] · [[concept-incentive-sensitization]]

### 행동 적응 — 항목별 대조
- **CPP / RTPP**: VTA DA 뉴런 광자극으로 CPP 성립. **phasic(50 Hz) vs tonic(1 Hz)** 각 25 pulses 비교에서 마우스는 **phasic 쪽을 분명히 선호**. NpHR3.0 억제는 CPA를 만들고 여러 회기 후 수일 지속. 광유전의 빠른 on/off 동역학은 **real-time place preference(RTPP)** 라는 약물로는 불가능한 변형을 가능케 한다. BNST·ventral pallidum GABA 입력 자극으로 VTA GABA를 억제해도 RTPP가 나오고, 반대로 VTA/RMTg GABA 뉴런 자극은 회피를 유발하고 보상 소비를 교란. **DA 뉴런의 glutamate 공전달은 RTPP 획득에 불필요**.
- **자가투여·강화**: **200 ms** 짧은 mesolimbic 자극만으로도 operant 강화가 성립. NAc 내 말단 자극으로도 자기자극이 유지되고, NAc에 D1R·D2R 길항제를 주입하면 체세포 자기자극이 감소. 자기자극률은 **shell < core** 이며 core가 소거 후 cue 유발 추구에도 관여. **mPFC 말단** 자극도 (약한) 자기자극을 지지.
- **PR breakpoint**: oDASS에서 설치류는 **단 한 번의 광자극을 위해 레버를 수백 회까지** 누른다 — 중독성 약물의 breakpoint와 **비교 가능한 수준**. 약물 쪽 대조: 코카인 breakpoint는 용량 의존적으로 증가하고 DA 길항제(세로토닌 길항제는 아님) 전처리로 감소하며, remifentanil·fentanyl·morphine 등 오피오이드는 **palatable food보다 높은 breakpoint**를 보이는 일이 많다. oDASS의 장점은 자극 파라미터만 바꿔 **breakpoint의 동적 범위를 지도화**할 수 있다는 점.
- **Seek-take chain**: 동기적 seeking과 소비적 taking을 분리하는 2단 과제가 약물과 oDASS 모두에서 성립.
- **행동 감작**: oDASS 반복으로 locomotor sensitization이 **일일 회기마다 점증하고 최소 10일 지속**. 결정적으로 **광유전으로 감작된 개체는 코카인 locomotor 반응도 감작(priming)** 된다 → 회로·세포 기전 공유의 증거. 약물 쪽 대조: 코카인 감작 유도는 NAc **D1R → Gα_olf → adenylate cyclase → Fyn/NMDAR → ERK 인산화 → D1R-MSN 유전자발현·시냅스 변화** 경로를 요구. 오피오이드 감작은 강한 용량 의존성(고용량에서 **진정·운동저하**)이 있고 **인간에서는 오피오이드의 자극 효과가 사실상 없다** — 저자들은 oGABAsi에서 감작이 나오는지 **아직 검증되지 않았다**고 명시.
- **Cue 유발 추구·incubation of craving**: oDASS 후 **1개월 강제 금단** 동안 day 1 vs day 30을 비교하면, 광자극 없이도 조건화된 맥락 재노출이 **점점 강한 레버 누름**을 유발. oDASS 연합 자극은 **조건 강화자**가 되며, 쥐는 **VTA 자극과 연합된 cue만을 위해** 새 레버 누름을 획득·유지한다 — **SNc 자극에서는 나타나지 않음**(VTA DA 뉴런이 cue에 유인가치를 부여한다는 특이성). → [[concept-cue-reactivity]]
- **재발(reinstatement)**: 약물에서는 스트레스(foot shock)·cue·priming 주사가 헤로인·코카인 추구를 모두 복원. **oDASS의 소거 후 reinstatement는 "아직 검증되지 않았다(remain to be tested)"** — 리뷰가 명시한 공백.
- **처벌 무릅쓴 강박 ★**(Figure 4): 코카인 자가투여에 약한 foot shock을 도입하면 **15–20%가 처벌에도 지속**. oDASS에서는 sucrose 추구를 완전히 없앨 강도의 처벌 위험을 도입했을 때 **약 50%가 perseverer, 약 50%가 renouncer**로 갈린다. seek-take chain 판에서도 **동일한 비율**이 재현. → [[concept-compulsion]]
  - **왜 oDASS가 더 강박적인가 — 세로토닌 가설**: 코카인은 SERT도 차단해 세로토닌을 올리는데 이것이 강박 전이를 **억제**한다는 것이 저자들의 설명. 세 갈래 증거가 수렴한다 — ① 코카인에 둔감한 **SERT Met172 knockin**(도파민만 상승) 마우스는 강박 전이가 **~50%로 증가**, ② oDASS에 **SSRI**를 병용하면 50% → **~20%로 감소**, ③ 처벌에도 코카인을 추구한 쥐에서 전뇌 세로토닌 감소가 관찰. 영장류 ICSS에서도 도파민 선택적 releaser(fenfluramine)는 저율 반응을 올리고(abuse-related), 세로토닌 선택적 releaser(m-fluoroamphetamine)는 고율 반응을 억제(abuse-limiting). 회로 수준 기전으로는 **5-HT1B 수용체가 OFC→DS 투사의 presynaptic Gi/o 조절자로 LTP 유도 역치를 설정**(Figure 4B, Li 2026). 다만 저자들은 "그래도 코카인이 가장 중독성 강한 약물 중 하나"라고 단서를 붙여 **50% > 20%가 중독 강도 순위를 뜻하지 않음**을 못 박는다.
- **음성강화의 부재 ★**: oDASS는 **명백한 금단 유사 상태를 만들지 않는다** — 단, 저자들은 이것이 "우리 경험(in our experience)"이며 **somatic·affective·reward-threshold 측정 전반에 걸쳐 체계적으로 검증된 바 없다**고 직접 인정. 약물 쪽 대조: 오피오이드 금단은 naloxone으로 유발되는 jumping·wet-dog shakes·body tremor 같은 somatic sign에 불안 유사 행동·CPA가 동반되고, 정신자극제 금단은 더 미약해 **anhedonia·불안·우울 유사 행동**으로 나타난다. [[person-luscher-christian|Chaudun 2024 (Nature)]]의 해리가 결정적 — **VTA에서 μOR을 knockdown하면 fentanyl 유발 NAc 도파민과 양성강화가 소실되지만 금단은 변화 없고**, **CeA에서 μOR을 knockdown하면 특정 혐오 증상이 소실**된다. → 저자들의 결론: 중독 주기 **초기에는 양성강화 회로와 음성강화 회로가 구분되고 독립적**이며, oDASS는 전자만 모델링한다. → [[concept-negative-reinforcement-hyperkatifeia]] · [[vendruscolo-2026-neurobiology-of-negative-reinforcement]]

### 시냅스 적응 (Table 2 재구성)
> ⚠️ Table 2는 PDF 추출에서 열이 뒤섞여 나왔다. 아래는 행(시점×패러다임) × 열(부위)로 **재구성한 것**이며, 셀 몇 개(특히 Early/oDASS의 cortex, Prolonged/oDASS의 DS)는 재구성 과정의 해석이 섞여 있다. 원 PDF 표로 확인 권장.

- **세포 지형**: DS·NAc는 90–95%가 MSN(= SPN)이고 **D1R형 / D2R형**이 유전자 발현과 투사 표적으로 갈린다. 도파민은 이 MSN의 glutamate 입력에서 **가소성의 규칙을 설정(set the rules)** 하는 위치. 입력원은 BLA·hippocampus·mPFC(prelimbic/infralimbic)·paraventricular thalamus. → [[concept-medium-spiny-neuron]] · [[concept-basolateral-amygdala]] · [[concept-paraventricular-thalamus]]
- **세포내 신호**: D1R → adenylate cyclase → PKA(DARPP-32 증폭) → NMDAR·AMPAR 인산화 → **IEG 발현**. TH-Cre 쥐에서 DA 뉴런 광자극만으로도 striatum **c-Fos** 가 유도된다.
- **VTA**: 코카인 노출 후 DA 뉴런 흥분성 시냅스에 **AMPA/NMDA 비 상승 + GluA2 결손 AMPAR 삽입**(내향 정류 I/V)이 나타나고 **약 1주** 지속. morphine·alcohol·amphetamine도 동일 효과 → 공통 기전. **DA 뉴런 광자극도 같은 가소성을 유발하며 D1R 길항제로 차단**되고, GluA2 결손 AMPAR 삽입에는 **약 1시간의 광활성화**가 필요. → [[concept-drug-evoked-synaptic-plasticity]]
- **NAc**: 코카인 주사 **직후에는 시냅스 강도 감소** → 수시간~수일 내 **D1R-MSN에서 potentiation으로 전환되며 LTP가 occlusion**. ERK 경로 차단은 이 LTP와 locomotor sensitization을 함께 없애고, NAc 가소성의 광유전 역전은 **감작 성분만 제거하고 기저 코카인 운동반응은 복구**. morphine 반복은 강제금단 후 D1R-MSN의 흥분성 전달을 강화하고 GluA2 결손 AMPAR를 늘리는데, **infralimbic→NAc shell 입력 광자극으로 이 가소성을 역전시키면 CPP reinstatement가 차단**. **oDASS 금단 4주 후 NAc에서 D1R 발현 뉴런으로의 흥분성 입력이 potentiate**(AMPA/NMDA↑ + 정류 I/V) — **D2R-MSN에서는 아님**. → [[concept-nucleus-accumbens]]
- **Dorsal striatum — 강박의 좌표 ★**: 강박적 약물추구는 DS의 점진적 동원과 연결되고, DS 약리 억제는 처벌 하 코카인 추구를 줄인다. 강박적 코카인 자가투여는 **OFC 활성 증가**와 연관되며 OFC 억제가 강박 강화를 감소. (⚠️ "코카인 자가투여 금단 후 OFC 기능이 교란된다"는 문장의 인용번호 206·207이 실제로는 둘 다 NAc 가소성 논문(Kourrich 2007 / Hearing 2016)을 가리켜 **원문 참조 오류로 보인다** — 이 주장은 원 출처 확인 전까지 보류.) **강박적 oDASS 마우스에서 OFC→DS 시냅스가 potentiate**되고, 이는 **D1R·D2R 발현 SPN 모두에서 AMPA/NMDA 비 상승**으로 나타난다. 대조적으로 motor cortex·prefrontal cortex에서 각각 더 lateral·medial DS로 가는 입력에서는 **가소성이 검출되지 않음** → "중독 = 목표지향 행동의 장애"라는 관점 보강. **AMPA/NMDA 비는 코카인 자가투여와 oDASS 모두에서 perseverer > renouncer** — 유전형·처치와 무관하게 potentiated OFC→DS가 perseverance를 반영. 세분하면 코카인은 **모든 개체의 D1R-SPN에서 OFC→DS를 빠르게 potentiate하지만, D2R-SPN의 potentiation은 perseverer에서만** 나타난다. 결정적 인과: **in vivo 광유전 LTD로 기저 전달을 복구하면 강박적 oDASS가 예방된다.** → [[concept-orbitofrontal-cortex]] · [[concept-habit]]
- **Cortex**: 코카인 자가투여 설치류에서 **mPFC hypoexcitability, OFC hyperexcitability** 가 보고되었고 **oDASS에서도 동일하게 관찰**. prelimbic 뉴런 활성 구동은 강박적 코카인 추구를 **감소**시키고 halorhodopsin 억제는 (처벌 저항을 보이지 않던 쥐에서도) **증가**시킨다. 중독 유사 행동을 보이는 쥐의 prelimbic pyramidal 뉴런 시냅스에서는 **mGluR2/3 매개 LTD의 선택적 소실 + AMPA/NMDA 비 상승**. 저자들은 PFC 가소성에 대한 oDASS 실험이 **아직 수행되지 않았다**고 적는다.

### 약리 모델과의 대조표
각 셀은 본문이 실제로 서술한 범위만 채웠고, 리뷰가 다루지 않은 조합은 `—`.

| 항목 | **광유전 mimicry (oDASS / oGABAsi)** | **정신자극제 (코카인)** | **오피오이드 (morphine·heroin·fentanyl)** |
|---|---|---|---|
| 1차 작용점 | VTA DA 뉴런 **직접 자극**(oDASS) / VTA GABA 뉴런 **광억제 → disinhibition**(oGABAsi, μOR-Cre판 oMORsi) | **DAT 재흡수 차단** | **VTA GABA 뉴런의 μOR → disinhibition** |
| NAc 도파민 상승 | 예 (dLight 확인, oGABAsi ≈ oDASS 폭) | 예 | 예 (dLight로 **첫 노출에서도** heroin transient 관찰) |
| 도파민 transient 시간척도 | **초(seconds)**, 파라미터로 완전 통제 | **분(minutes)**, PK/PD 의존 | **분(minutes)**, PK/PD 의존 |
| CPP | 예; **phasic(50 Hz) ≫ tonic(1 Hz)**; 억제는 CPA | 예, **D1R 필요**(DA 뉴런 D2R knockdown은 CPP를 **증강**) | 사실상 모든 오피오이드에서 예. ⚠️ **모순**: D1R 길항제는 morphine-CPP를 줄이는데 **D1R 전신 KO·DA 결핍 마우스에서도 CPP가 관찰**됨 |
| RTPP / RTPA | 예 (빠른 on/off 동역학 덕에 가능) | — (방법상 불가) | — |
| 자가투여 획득 | 예; **200 ms 자극만으로도** 강화 성립; FR 증가에도 유지 | 예; **D1R KO·코카인 둔감 DAT 마우스는 획득 실패** | 예 |
| PR breakpoint | **단일 자극에 수백 회** 누름 — 약물과 비교 가능; 파라미터로 동적 범위 지도화 가능 | 용량 의존적 증가; DA 길항제로 감소(세로토닌 길항제로는 아님) | remifentanil·fentanyl·morphine에서 확립, **palatable food보다 높은 경우 많음** |
| Locomotor sensitization | 예; 회기마다 점증, **≥10일 지속**, **코카인 감작을 priming** | 예 (D1R→Gα_olf→AC→Fyn/NMDAR→ERK 의존) | 예, 강한 용량 의존(고용량 = 진정). **인간에서는 자극 효과 사실상 없음** |
| Cue 유발 추구 / incubation | 예 (**1개월** 금단, day1 vs day30) | 예 (수주에 걸쳐 점증 = incubation of craving) | morphine 연합 cue의 조건 강화 보고 |
| 조건 강화자(cue 단독 강화) | 예 — **VTA 자극 연합 cue에만, SNc는 아님** | 예 (sucrose·i.v. 코카인 모두) | 예 |
| 소거 후 reinstatement (cue/스트레스/priming) | **미검증** — 리뷰가 명시한 공백 | 예 (세 유형 모두) | 예 (세 유형 모두) |
| 처벌 무릅쓴 지속(강박) | **~50% perseverer**; seek-take chain판에서도 동일 비율; **SSRI 병용 시 ~20%로 감소** | **15–20%** 지속(Figure 4 본문 표기 ~20%); **SERT Met172 KI에서 ~50%로 증가** | — |
| 금단·음성강화 | **없음**(저자 경험; 체계적 미검증) → 양성강화 전용 모델 | 미약: anhedonia·불안·우울 유사 | 뚜렷: naloxone 유발 jumping·wet-dog shakes·tremor + 불안 + CPA; **CeA μOR 의존** |
| Escalation / extended access | — (리뷰가 주장하지 않음) | 간헐·연장 접근에서 escalation·강박 추구 | 동일 |
| VTA 가소성(AMPA/NMDA↑, GluA2 결손 AMPAR) | 예; **D1R 길항제로 차단**, **~1시간 활성화 필요** | 예, **~1주** 지속 | 예 (morphine; alcohol·amphetamine도 동일) |
| NAc D1R-MSN 가소성 | 금단 **4주 후** AMPA/NMDA↑ + 정류 I/V, **D1R-MSN 한정**(D2R-MSN 아님) | 즉시 depression → 수시간~수일 potentiation + LTP occlusion, **ERK 의존** | 강제금단 후 potentiation + GluA2 결손 AMPAR; **infralimbic→shell 역전이 CPP 재발 차단** |
| OFC→DS 가소성 | 강박 개체에서 **D1R·D2R SPN 모두** AMPA/NMDA↑; **perseverer > renouncer**; **in vivo LTD로 강박 예방** | **모든 개체의 D1R-SPN**은 빠르게 potentiate, **D2R-SPN은 perseverer에서만** | — |
| mPFC/OFC 흥분성 | mPFC hypo-·OFC hyperexcitability **재현** | mPFC hypo-·OFC hyperexcitability; prelimbic에서 mGluR2/3-LTD 소실 | — |
| 자연보상과의 상호 occlusion | 약물 전신투여가 **용량 의존적으로** oDASS를 억제; heroin·fentanyl이 oGABAsi를 억제 | (위와 동일 축) | (위와 동일 축) |
| 중독 외 off-target | **없음**(peripheral 효과 전무) | 혈압 상승, **세로토닌 상승(강박을 억제하는 방향)** | **강력한 진통**, 고용량 진정 |
| 비도파민 적응(DAT 발현 미세조정 등) | **우회됨(bypassed)** | 경험 의존적 조절 존재 | 존재 |
| 혼합 valence(니코틴·알코올형) | 모델링 불가(양성강화 전용) | — | — |

### 적용 사례 — 선택 과제와 occlusion
- **자연보상 vs 인공보상 choice**: 쥐에게 i.v. 코카인과 단맛(saccharin/sucrose)을 상호배타적으로 제시하면, **코카인 경험·감작·중독 상태·용량 증가에도 단맛을 선호하는 개체가 있다**. 선호가 갈리는 신경 결정인자는 cortico-striatal top-down 통제 — **코카인 선호 쥐의 OFC에는 코카인 부호화 뉴런이 불균형하게 많고 선택 직전 활동이 행동 선택을 편향**시키며, 비선호 개체에는 이 편향이 없지만 **약리적으로 유도할 수 있다**.
- oDASS는 이 원리를 **파라미터화**한다: 주파수·pulse 수·지속시간을 올리면 NAc 도파민 transient가 단계적으로 커지고, **긴 oDASS는 학습 후 cue에서 더 큰 조건화 도파민 반응**을 만든다. 약한 oDASS(**2 bursts**) vs 자연보상에서는 개체별 선호가 크게 갈리는데 이것이 **각 선택지의 조건화 도파민 신호로 정확히 예측**되고, 표준 조건(**30 bursts**)에서는 거의 모두 광자극을 선호한다. 여기에 약한 foot shock을 얹으면 **비정규 분포**가 드러나 일부는 비용을 무릅쓰고 지속, 일부는 자연보상으로 거의 완전히 이동. 저자들의 정리 4항: ① choice 과제 = 생태적으로 타당한 가치평가 assay, ② **oDASS 진폭 = 약물 용량의 proxy**, ③ 처벌 = 개체 취약성 노출 장치, ④ cue 도파민 = TD 학습과 일관된 학습된 가치 예측. → [[pascoli-2026-conditioned-accumbal-dopamine-transients]]
- **Occlusion 논리**(Figure 5): 두 강화자가 겹치는 기전을 쓰면 하나의 작동이 다른 하나의 반응을 **용량 의존적으로 감소**시켜야 한다. 실제로 전신 약물 투여는 oDASS를, heroin·fentanyl은 oGABAsi를 용량 의존적으로 억제 → mesolimbic 도파민 수준에서의 수렴.
- **자연보상과의 상호작용**: 식이제한 동물에서 VTA 자극은 **음식 연합 레버의 반응만 선택적으로 올리고 소비량은 올리지 않으며**, 소거 후 음식 추구를 복원시킨다(단 자극 자체의 강화 효과가 기여). ⚠️ 반대로 **VTA-NAc 경로의 tonic 광활성화는 물 섭취는 건드리지 않고 sucrose 소비만 감소**시킨다 — 지속적 도파민 신호가 자연보상의 동기·쾌락 가치를 **둔화**시킬 수 있다는 서술. (인용 번호가 OFC 논문(ref 212)으로 되어 있어 원문 참조 오류 가능 ⚠️) → [[stuber-2025-the-neurobiology-of-overeating]]

### 저자들이 남긴 공백·반론
- **oGABAsi의 발화 패턴이 in vivo에서 특성화되지 않았다** — burst를 촉진할 것으로 "기대"되지만 직접 증거 없음(Table 1에 명기).
- **oDASS의 reinstatement(cue/스트레스/priming) 미검증.**
- **oGABAsi의 locomotor sensitization 미검증** — 오피오이드 감작의 용량 역전 문제를 풀 수 있는 실험으로 제안.
- **금단 관련 측정의 체계적 미검증** — somatic·affective·reward-threshold 전반.
- **PFC 가소성의 oDASS 검증 미수행.**
- **D2R-MSN potentiation의 통합이 숙제** — "future experiments will have to integrate the potentiation onto D2R-MSNs."
- **오피오이드 강화에서 도파민의 역할 논쟁이 미결** — 여러 연구가 초기 오피오이드 자가투여에서 도파민 역할을 의문시했고, D1R KO·DA 결핍 마우스의 morphine CPP, "의존 동물에서만 도파민 급증"이라는 주장이 반증으로 제시되어 있다. 저자들은 dLight로 **첫 노출에서도 heroin transient가 보인다**는 점과 oGABAsi occlusion을 반대 증거로 든다. 이 지점을 "최근 연구가 결정적 역할을 지지한다"는 **저자 측 판정**으로 읽어야 한다.

### 한계 (저자들이 직접 쓴 LIMITATIONS)
1. **환원주의 그 자체** — oDASS는 설계상 mesolimbic 도파민을 **충분조건으로 취급**한다. 그러나 약물은 여러 전달계를 동원하고 그 상호작용이 취약성·escalation·강박 저항을 만든다. **일부 비도파민 작용은 강박 구동을 능동적으로 상쇄**(세로토닌)하고, 일부는 **음성강화의 병렬 회로를 동원**한다. 따라서 "약물의 복잡한 약리 지형을 온전히 재현할 수 없다."
2. **음성강화 미포착** — 오피오이드 사례처럼 약물이 유발하는 일부 적응이 빠진다. **DAT 발현의 미세조정 같은 경험 의존적 도파민 방출 조절도 우회**되는데, 이들이 취약성을 결정적으로 형성할 수 있다.
3. **Valence 문제** — 니코틴·알코올은 강화와 혐오를 **동시에** 갖고 그 균형이 섭취 패턴을 좌우한다. 현재 형태의 oDASS는 양성강화만 모델링해 **혼합 valence 동역학에 부적합**하며, 투사·집단 특이적 조작으로 정교화해야 한다.
4. **"bulk" 자극** — oDASS는 VTA DA 뉴런을 광범위하게 활성화한다. NAc 투사 집단(또는 core vs shell 하위회로)으로 제한해야 구성 타당도가 올라가지만, 고전적 양측 역행 전략은 어려웠고 intersectional 유전 접근이 대안. Box 2가 이 문제를 구체화한다 — bulk 자극은 PFC(인지 통제)·amygdala(정서)·hippocampus(맥락학습) 투사를 **동시에 동원**하며, posterior-medial VTA의 일부 DA 뉴런은 **LHb로만 투사해 GABA를 공방출하고 혐오성 LHb 출력을 억제**함으로써 보상 효과를 증폭한다. NAc 투사 안에서도 medial shell 투사는 medial·caudal, lateral shell/core 투사는 lateral에 위치하고 **Calb1** 발현으로 유전적으로 구분될 수 있다. 기능도 갈린다 — **ventral medial shell 말단은 예기치 않은 혐오 결과·혐오 예측 cue에 반응 증가, lateral shell은 혐오에 억제·보상 예측 cue에 강한 흥분**이지만 **오피오이드 보상은 medial shell에서 최강**이라 이 지도에 깔끔히 들어맞지 않는다. → [[concept-lateral-habenula]] · [[concept-striatal-dopamine-gradient]]
5. **자기 범위규정** — 결론부 원문: oDASS는 **"중독 증후군 전체의 모델이 아니라 그 도파민 의존적 핵심의 모델"** 이며, **"처벌 무릅쓴 강박적 보상추구가 가장 변별력 있는 행동 종점"**.

### 저자들의 전망
NAc 도파민 상승은 지금까지 검증된 모든 중독성 약물의 공통효과이고, oDASS는 약물 유발 시냅스 가소성과 중독 유사 행동의 많은 특징을 모사한다. 다음 표적으로 저자들이 꼽는 것: **mesolimbic 밖 오피오이드 수용체 발현의 역할**, **음성강화의 역할**, 그리고 중독을 넘어 **우울증·강박장애(OCD)** 등에서 동기·가치평가·강박 행동의 회로 논리를 cell-type × projection 특이성으로 분해하는 것. 스트레스·사회적 상호작용·의사결정 모델과의 통합도 제안.

## 사용자 연구와의 연결
- **"적분 가능한 인공보상"이라는 도구 개념**: 음식 보상은 용량을 자유롭게 바꾸기 어렵고 Need·post-ingestive 신호가 섞인다. oDASS는 **burst 수로 선형 적정되는 도파민 보상**이어서, 지방·sucrose와의 choice에서 **"음식이 지는 지점"을 정량화**할 수 있다. 과식·[[concept-food-addiction|음식 중독]] 연구의 설계 자원.
- **강박의 양봉분포 = 표본 설계 요건**: 처벌을 도입해야 분포가 갈리고, 코카인 15–20%·oDASS ~50%라는 비율은 그대로 **n 설계식**이 된다 → [[concept-compulsion]].
- **치료 설계**: OFC→DS를 **in vivo LTD로 되돌리면 강박이 예방**된다는 결과는 자극을 "회로 재설정"으로 설계하는 근거 → [[concept-drug-evoked-synaptic-plasticity]] · [[concept-deep-brain-stimulation]] · [[concept-digital-therapeutics]].
- **세로토닌이라는 브레이크**: oDASS + SSRI가 강박을 50% → 20%로 낮춘 결과는 **5-HT1B의 OFC→DS presynaptic LTP 역치 설정**이라는 구체적 회로 가설을 동반한다. 폭식·loss-of-control eating의 SSRI 반응 변이를 회로 언어로 옮길 때 참고 가능(⚠️ 섭식 데이터가 아니라 중독 데이터임).
- **NMPU 대응**: oDASS는 **Motivation(동기 추진)과 Utility(가치 교사신호)** 축을 Need·Pleasure 약리와 분리해 조작하는 장치다. 반대로 **Need 축은 원리적으로 접근 불가** → [[concept-need-motivation-pleasure-utility]].

## 관련 페이지
- [[person-luscher-christian]] — 이 리뷰의 교신저자이자 oDASS 프로그램의 설계자. 인물 페이지가 "oDASS = 약물 없이 강박 유도"로 요약해 둔 내용의 **방법론 원전**이 이 리뷰다(Chaudun 2024 Nature, Pascoli 2015/2018도 여기서 통합 서술).
- [[pascoli-2026-conditioned-accumbal-dopamine-transients]] — **동일 lab의 짝 논문**. 이 리뷰가 "oDASS 진폭 = 약물 용량 proxy, 2 bursts vs 30 bursts"로 쓰는 파라미터가 Pascoli 2026의 short/long-oDASS와 정확히 일치하고, cue 도파민이 선호를 예측한다는 결론을 리뷰가 "저자들의 정리 4항"으로 흡수했다. 일치.
- [[luscher-2021-consolidating-the-circuit-model-for]] — 같은 저자의 통합 회로 모델. ⚠️ **긴장 있음**: 2021년 판은 양성강화(D1-MSN)와 음성강화(D2-MSN)가 **합산되어** dorsalization → 강박으로 간다고 꿰었는데, 이 리뷰는 **금단이 전혀 없는 oDASS에서도 OFC→DS potentiation과 perseverance가 완성**됨을 보여 **음성강화가 강박의 필요조건이 아님**을 시사한다. 강박 전이율도 2021 쪽 기술(약물 20–30%)과 이 리뷰(코카인 15–20%)가 다르다.
- [[concept-compulsion]] — 처벌 저항·양봉분포·perseverer/renouncer의 조작적 정의. 이 리뷰가 **동일 비율이 seek-take chain판에서도 재현**됨과 **AMPA/NMDA 비가 perseverer > renouncer**임을 추가해, 강박을 행동 분류가 아닌 **시냅스 표지로 읽는 길**을 준다.
- [[concept-drug-evoked-synaptic-plasticity]] — depotentiation = 치료 표적이라는 명제의 **최신 인과 증거**. 광유전 LTD로 OFC→DS를 복구하면 강박적 oDASS가 예방되고, infralimbic→NAc shell 역전은 morphine CPP 재발을 차단한다.
- [[concept-dopamine-reward-system]] — 중독성 약물의 3대 세포 기전이 NAc 도파민으로 수렴한다는 분류(Lüscher & Ungless 2006)의 적용판. ⚠️ **긴장**: 이 리뷰는 도파민 가설을 "때때로 도전받았다"로 한 줄 처리하고 RPE 프레임을 전제로 삼는데, 위키의 [[jeong-2022-mesolimbic-dopamine-release-conveys-causal|ANCCR]]·[[concept-dopamine-learning-rate|학습률 가설]]은 그 전제 자체를 재정의한다.
- [[concept-nucleus-accumbens]] — core(RPE·자기자극률 높음·cue 추구) vs shell(목표지향·상대 기대) 분업과, oDASS 금단 4주 후 **D1R-MSN 한정 potentiation**의 부위.
- [[concept-medium-spiny-neuron]] — D1R/D2R-MSN 분기. ⚠️ **갱신 필요**: 이 리뷰는 **D2R-SPN의 OFC→DS potentiation이 perseverer에서만 나타난다**고 보고해, D2 축을 "음성강화·anhedonia 전용"으로 읽어 온 위키 서술에 **강박 축으로서의 D2** 를 추가한다.
- [[concept-orbitofrontal-cortex]] — OFC hyperexcitability + OFC→DS potentiation이 강박의 핵심 좌표이며, OFC의 코카인 부호화 뉴런이 선택 직전 활동으로 **선호를 편향**시킨다는 choice 결과가 이 페이지의 "가치 표상·유연한 선택" 서술에 중독 사례를 보탠다.
- [[concept-incentive-sensitization]] · [[robinson-2025-incentive-sensitization-30-years]] — "cue에 부여된 과도한 유인가치". 이 리뷰는 **VTA 자극과 연합된 cue만을 위해 새 레버 누름이 획득·유지되고 SNc에서는 안 된다**는 투사 특이적 증거를 준다. 다만 리뷰는 유인-감작을 독립 이론으로 다루지 않고 **RPE 탈취 서사에 흡수**하며, locomotor sensitization을 "incentive saliency의 반영"으로만 짧게 처리한다(프레임 차이).
- [[concept-negative-reinforcement-hyperkatifeia]] · [[vendruscolo-2026-neurobiology-of-negative-reinforcement]] — ⚠️ **정면 대비**. Koob 프레임은 hyperkatifeia 제거가 강박을 **구동**한다고 보지만, 이 리뷰는 **금단 없는 강박**을 제시하고 "중독 주기 초기에 두 회로는 구분되고 독립적"이라고 주장한다(VTA μOR = 양성강화, CeA μOR = 혐오 증상의 해리). 두 프레임은 **중독의 서로 다른 국면**을 설명하는 것으로 읽어야 한다.
- [[concept-striatal-dopamine-gradient]] · [[overview-dopamine-roles-by-striatal-region]] — Box 2의 VTA 하위집단 지도(medial/caudal = medial shell 투사, lateral = lateral shell/core, Calb1, LHb 전용 투사)가 **bulk 자극의 해석 한계**를 구체화한다. ⚠️ 리뷰 자신이 "오피오이드 보상은 medial shell에서 최강"이 valence 지도와 어긋남을 인정.
- [[schultz-2016-dopamine-reward-prediction-error-signalling]] · [[concept-reward-prediction-error]] — 이 리뷰의 "usurpation of the RPE" 논증(인공 오차가 자연 오차를 덮어쓰고 고주파에서 unbounded가 된다)의 이론 토대.
- [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[concept-dopamine-learning-rate]] — ⚠️ **대안 알고리즘**. 리뷰는 TD-RPE를 작업 전제로 쓰지만, ANCCR(회고적 인과 귀속)과 학습률 가설은 같은 oDASS 데이터를 다르게 읽을 수 있다. 특히 "소비 중 도파민 지속 = 비정상 교사신호"라는 핵심 명제는 **지속 도파민 = 학습률 상승**으로도 번역 가능.
- [[hjort-2026-prefrontal-to-ventral-tegmental-area]] — mPFC→VTA 루프가 contingency degradation(meta-RPE)을 구동. 이 리뷰의 **prelimbic 활성 구동 → 강박 감소 / 억제 → 강박 증가**와 같은 방향의 "PFC = 유연성 브레이크" 서술이며, mPFC hypoexcitability가 그 브레이크의 고장이라는 해석을 지지.
- [[stuber-2025-the-neurobiology-of-overeating]] — 같은 Lüscher 공저 축의 과식판. ⚠️ **주의**: 이 리뷰의 "tonic VTA-NAc 활성화가 sucrose 소비를 감소시킨다"는 서술은 "도파민↑ = 섭취↑"라는 단순 번역을 막는 반례이고, 과식 모델이 oDASS를 그대로 차용할 수 없는 이유(Need 축 부재)를 분명히 한다.
- [[concept-food-addiction]] — 이 리뷰가 제공하는 것은 "음식이 중독인가"의 답이 아니라 **판정 기준**이다: 처벌 저항, 조건 강화자 획득, OFC→DS potentiation, 그리고 **"예측돼도 감쇠하지 않는 도파민"**. 마지막 기준은 음식에서 성립하지 않는다고 리뷰가 전제한다.
- [[concept-lateral-hypothalamus]] · [[concept-orexin-neurons]] — MFB가 LH를 종주한다는 ICSS 해석 주의점과, **LH 투사 DA 뉴런이 RPE를 부호화하며 D2R 의존적으로 orexin 뉴런 활성을 올린다**는 연결(Harada 2024).
- [[concept-lateral-habenula]] — posterior-medial VTA의 LHb 전용 투사 DA 뉴런이 GABA 공방출로 혐오성 LHb 출력을 억제해 보상 효과를 증폭. bulk 자극이 의도치 않게 동원하는 채널.
- [[concept-cue-reactivity]] · [[concept-habit]] — incubation of craving(1개월)과 "중독 = 목표지향 행동의 장애"(motor/prefrontal→DS 입력에는 가소성 없음)로 각각 연결.
- [[concept-need-motivation-pleasure-utility]] — oDASS는 Motivation·Utility를 Need·Pleasure 약리와 **분리 조작**하는 장치이자, Need 축에는 **원리적으로 접근할 수 없는** 모델.
- [[concept-basolateral-amygdala]] · [[concept-paraventricular-thalamus]] — NAc MSN의 glutamate 입력원으로 열거되며, 도파민이 이들 시냅스의 가소성 규칙을 설정한다는 틀의 구성요소.
- [[concept-chemogenetics-dreadd]] — 광유전(ms·사건 수준) vs 화학유전(분–시간·상태 수준)의 분업
- [[dai-2026-chemogenetic-neuromodulation-for-refractory]] — 같은 계보의 조작이 인간 치료로 간 사례
