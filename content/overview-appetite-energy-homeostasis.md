---
title: Appetite & energy homeostasis — synthesis
type: overview
created: 2026-04-29
updated: 2026-11-22
---

> [!takeaway] 연구 방향 관점의 핵심
> 섭식·에너지 항상성을 **세 layer로 통합**: (1) **이론** — Need-Motivation-Pleasure-Utility framework ([[kim-2024-unified-theoretical-framework-underlying-regulation|Kim 2024]]); (2) **회로** — Gut → Vagus → DVC → ARC ↔ LH ↔ VTA/NAc; (3) **약리·임상** — GLP-1RA / 5 maladaptive eating types / DTx·electroceutical. 사용자 lab 4편 ([[kim-2024-unified-theoretical-framework-underlying-regulation|BioEssays]] · [[cheon-2025-lateral-hypothalamus-and-eating-cell|EMM]] · [[park-2025-glucagon-like-peptide-1-and-hypothalamic|DMJ]] · [[lee-2025-hijacked-brain-modern-obesity-cue|JOMES]] + [[de-lartigue-2026-critical-role-gut-brain-signalling|NRGH]] 공저)이 본 framework의 spine.

# Appetite & energy homeostasis (synthesis)

## Layer 1 — 이론 framework

[[concept-need-motivation-pleasure-utility|Need-Motivation-Pleasure-Utility (NMPU)]]:

| Component | 음식 맥락 | 신경기질 후보 |
|---|---|---|
| **Need** | 예측된 결핍 | [[concept-npy-agrp-neurons\|ARC AgRP]] |
| **Motivation** | 행동 driver | [[concept-lateral-hypothalamus\|LH]], [[concept-dopamine-reward-system\|VTA·NAc]] |
| **Pleasure** | 즉각 결과 | NAc·VP·IC, dopamine |
| **Utility** | 지연 결과 | NTS, VMH, BLA dopamine |

**Bidirectional cycle**: Sensory cue → Need → Motivation → Behavior → Pleasure → next Motivation; 그리고 Utility → Pleasure·Need·Motivation 알고리즘 reshape.

**자매 framework — granular motivational states** ([[liu-2026-granular-motivational-interaction-and|Liu·Wang 2026 Neuron]]): NMPU가 동기의 *구성요소*(축)를 분해한다면, 이 리뷰는 동기의 *시간적 sub-state*(food seeking→approaching→investigation→sustained eating→satiation→aversion)를 분해하고 5 phase(preparation·initiation·maintenance·interruption·termination)별 전용 회로를 매핑. 둘은 경쟁이 아닌 **직교 보완** — NMPU의 Motivation 축이 preparation·initiation phase로 시간 전개됨.

> 계보 메모: 이 분해의 출발점은 사용자 lab의 [[lee-2019-food-craving-seeking-and|Lee YH 2019 JOMES]] — craving→seeking→consumption 3 phase와 종별(rodent·NHP·human) 측정법 표, 그리고 **human food seeking 전용 비-computerized 측정법 부재**라는 방법론 공백 지적.

## Layer 2 — 회로

### Gut → Brain
[[de-lartigue-2026-critical-role-gut-brain-signalling|NRGH 2026]]: [[concept-vagal-afferent-neurons|VANs]]가 1차 conduit. Mechanosensors (Glp1r⁺·Oxtr⁺) + chemosensors (Cckar⁺·Gpr65⁺·Vip⁺·TRPA1⁺) + 4 signaling mode (endocrine·neurocrine·paracrine·**neuropod**).

### 호르몬 phase별 ([[steinert-2017-ghrelin-cck-glp-1-pyy-secretory|Steinert 2017]])

| Phase | 시간척도 | 주 신호 | 출처 | 1차 작용 |
|---|---|---|---|---|
| 식전 (premeal) | 분~시간 | [[concept-ghrelin\|Ghrelin]] | 위 oxyntic | NPY/AgRP↑ |
| 식사 중 (intra-meal) | 분 | [[concept-cck\|CCK]] | I-cells (근위 소장) | Vagal→NTS satiation |
| 식후 (postprandial) | 30분~수시간 | [[concept-glp-1\|GLP-1]], [[concept-pyy-3-36\|PYY(3-36)]] | L-cells (원위 소장) | β-cell, 위 배출, NTS |
| 장기 (tonic) | 일~주 | [[concept-leptin\|Leptin]] | 지방조직 | POMC↑, NPY/AgRP↓ |

### hypothalamus 통합

```
        Sensory cue (sight/smell/taste of food)
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      DMH GLP-1R   DMH LepR    LH^Vglut2
          │            │            │
          └────────────┴───→ ARC AgRP
                              (feed-forward 억제)
                              = Need 갱신

   Gut hormones ──→ ARC AgRP / POMC ──→ PVH / DMH / LH
                                            │
                                            ▼
                                      VTA → NAc
                                        (Motivation/Pleasure)
```

[[park-2025-glucagon-like-peptide-1-and-hypothalamic|DMJ 2025]]: DMH GLP-1R 뉴런이 음식 인지 단계 satiation 매개.

### LH 통합 ([[cheon-2025-lateral-hypothalamus-and-eating-cell|EMM 2025]])
- 4 subdivisions × 다양한 cell type (Vgat·Vglut2·Lepr·Orx·Mch·Nts·Penk).
- **Appetitive vs consummatory** ([[concept-appetitive-consummatory-phases]]) — 별도 ensemble.
- LH GABAergic → VTA disinhibition → NAc DA → **pleasure-induced eating**.
- LH-VTA glutamatergic 강화 → **stress-induced eating**.
- **섭취 밖의 출력**: [[concept-lh-gabaergic-neurons|LH^Vgat]]·LH^LepR 화학유전 활성은 체온↑·체중↓를 내고(LH^Vgat는 수평 운동이 **줄어도** 체온↑), LH^Vgat의 "chow 섭취↑"는 상당 부분 갉기 spillage다 — [[de-vrind-2019-effects-of-gaba-and]] (Obesity 2019). LH는 섭식 driver이자 **에너지 소비 축**이기도 하다.

### 인간 입증 현황 (Steinert 2017 Table 5)

| 호르몬 | 식이 | GI 운동성 | 혈당 |
|---|---|---|---|
| Ghrelin | ?/? | ?/? | ?/? |
| **CCK** | **YES/YES** ✓ | Yes/Yes | YES/No |
| GLP-1 | YES/No | Yes/Yes | **YES/YES** ✓ |
| PYY(3-36) | No/? (illness) | Yes/? | ?/? |

→ CCK satiation과 GLP-1 incretin만 인간에서 완전 입증.

### Local signaling 한계
[[concept-enteroendocrine-cells]]: 농도 hierarchy (neuropod > vagal > paracrine > portal > systemic). 인간 IV로 paracrine·neuropod 재현 불가 — 동물에서만.

### 학습이 호르몬 신호를 덮는다 — 근거 등급

식사량은 호르몬의 무조건 신호만으로 결정되지 않고, 그 음식에 대한 **학습된 예측**이 신호를 덮는다. 위키 안 근거는 등급이 다르다.

| 출처 | 주장 | 근거 종류 |
|---|---|---|
| [[woods-1991-the-eating-paradox-how\|Woods 1991]] | 임의 단서(소리·시각·하루 시각)와 음식을 연합해 **cephalic insulin을 조건화**할 수 있고, 차단 시 glucose intolerance → 동물은 소식으로 보상 | 조건화 실험 종합(고전 리뷰) |
| [[woods-2016-regulation-of-the-motivation\|Woods & Begg 2016]] | **CCK-칼로리 연합을 깨면 쥐가 CCK 신호를 무시** → satiation은 hardwired 반사가 아님 | 설치류 실험 |
| [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory\|Steinert 2017]] Fig 12 | 친숙식에서는 expected satiation·portion-size 추정이 무조건 신호를 덮어 같은 CCK 주입 효과가 40%→20%로 감소 | **사고실험(thought experiment)** — 데이터 아님 |

→ **설계 함의**: 친숙한 음식으로 수행하는 인간 satiation·GLP-1RA 시험은 호르몬/약물의 무조건 효과를 **과소평가**할 수 있다. 신규식 조건, 노출 이력, portion-size 기대치를 통제 변수로 둘 것. [[concept-cephalic-phase-response]]·[[concept-flavor-nutrient-conditioning]] 참조.

### RYGB 자연 실험
- CCK ↑(~2배), GLP-1 ↑↑↑(>10배), PYY ↑↑.
- 인간 GLP-1 매개 대사 효과 명확; 동물 RYGB는 다른 기전.

## Layer 3 — 임상·약리·DTx

### 5 Maladaptive eating types ([[lee-2025-hijacked-brain-modern-obesity-cue|JOMES 2025]])

| Type | 회로 dysregulation |
|---|---|
| **Cue-evoked** | OFC·ventral striatum hyperactive, dlPFC ↓ |
| **Habitual-context** | dorsolateral striatum ↑, vmPFC·caudate ↓ |
| **Food addiction** | VTA→NAc DA, OFC, amygdala; D2R ↓ |
| **Emotional eating** | amygdala·insula·vmPFC ↑, dlPFC ↓; HPA·cortisol → leptin 저항 |
| **Restrained eating** | ACC·dlPFC·OFC·NAc·insula 동시 ↑ — 통제 vs 보상 충돌 |

### 약물
| 표적 | 약물 | NMPU |
|---|---|---|
| 일반 비만 | **GLP-1RA** (semaglutide) | Need·Motivation ↓ |
| GIP/GLP-1 dual | tirzepatide | + 더 강함 |
| GLP-1/GIP + PPARα/γ/δ | 5중작용제 ([[liskiewicz-2026-glp-1r-gipr-ppar\|Liskiewicz 2026]]) | incretin Need·Motivation↓ + PPAR 대사 (전임상) |
| MC4R | setmelanotide | Utility downstream |
| Pleasure | bupropion-naltrexone | NAc opioid |
| Anorexia | ghrelin agonist | Need ↑ |
| Leptin 결핍 | metreleptin | Need 회복 |

- **유전 층화** ([[bonnefond-2026-the-genetics-of-obesity|Bonnefond 2026]] · [[concept-obesity-genetics]]): setmelanotide는 상류 결손(POMC/PCSK1 80%·LEPR 53%가 1년 ≥10% 감량; FDA ≥2세 POMC·PCSK1·LEPR·BBS)에만 강하고 이형접합 MC4R엔 ~3 kg; PWS엔 diazoxide choline(2025 FDA). 흔한 비만 유전자는 insula·SN(보상) 농축 주장 — 단일유전자=Need 결손 vs polygenic=보상축 개인차(연결 가설).

### DTx (digital therapeutics)
- CBT 기반 + EMA 실시간 + AI 코칭 + VR cue exposure.
- 본 lab Kim 2020 RCT (multidimensional CBT-DTx).

### Electroceuticals
- tDCS·rTMS ([[concept-prefrontal-cortex-feeding|dlPFC]]) → cue·habit 억제.
- TIS·tFUS → 심부 회로 (NAc·LH).
- [[concept-vagus-nerve-stimulation|taVNS]] → vagal interoception 회복.

### 3-stage diet-induced obesity
[[de-lartigue-2026-critical-role-gut-brain-signalling|NRGH 2026]]:
1. Reinforcement-driven (DA reinforcement)
2. Compensatory (vagal mechano titration — 보호)
3. **Vagal dysfunction** (terminal remodelling, leptin resistance, CART ↓)

> ⚠️ **비가역성은 아직 질문이다.** [[de-lartigue-2026-critical-role-gut-brain-signalling|de Lartigue 2026]]은 Box 2(Key knowledge gaps)에서 "threshold 또는 'point-of-no-return'이 존재하는가", "비만이 손상시킨 gut-brain 신호를 되돌릴 수 있는가·어느 정도까지", "체중 감량만으로 정상 gut-brain 통신이 복구되는가"를 **미해결 질문 목록**에 올려두었다. 원문 Box 3의 서술도 "재보정이 점점 어려워져 부적응적 섭식·체중 증가가 self-sustaining해진다"까지다. stage 3을 '돌이킬 수 없는 단계'로 단정하지 말 것.

## 핵심 lessons

1. **NMPU framework**가 회로·약물·임상 표현형을 통합하는 lens.
2. **인간 ↔ 동물 차이**: leptin·ghrelin은 큼; GLP-1·CCK는 비교적 일관.
3. **Cognitive satiation** (DMH GLP-1R)이 GLP-1RA 효과의 인지 차원 — 단순 위장 작용 X.
4. **Vagal dysfunction**이 비만의 sustained driver — GLP-1RA 우회로는 근본 미해결.

   > ⚠️ 이 문장은 [[de-lartigue-2026-critical-role-gut-brain-signalling|de Lartigue 2026]]의 **저자 주장**이며 중단 후 재증가의 원인 검증 결과가 아니다. 위키 안에는 최소 네 가지 경쟁 설명이 있다 — vagal dysfunction(de Lartigue), microbiota·담즙산 reset 실패([[barros-2026-from-diet-to-hypothalamic-dysfunction]]), PVH^TRH→AgRP 시냅스 증폭기와 NMDAR 관문([[concept-weight-regain-defended-adiposity]]), AgRP 급성 억제의 소실([[stuber-2025-the-neurobiology-of-overeating]]). 대조표는 [[concept-weight-regain-defended-adiposity]]에 정리돼 있다.

5. **5 maladaptive eating types**별 personalized 표적이 차세대 임상.
6. **도파민 ≠ pure RPE** ([[adam-2026-dopamine-takes-hit-how-neuroscience]]) — multi-function 재정의 진행 중.

## 정리된 페이지

### 논문 (26)
- [[gao-2026-semaglutide-drives-weight-loss-through]] — Nat Metab 2026 (Krashes lab); 세마글루타이드 1차 표적=[[concept-area-postrema|area postrema]]·Gs–cAMP 필수·Gq permissive·PDE4·downstream elPBN.
- [[liskiewicz-2026-glp-1r-gipr-ppar]] — Nature 2026 (Müller lab); GLP-1R–GIPR 이중 펩타이드(MAR709)+PPARα/γ/δ(lanifibranor) 공유결합 5중작용제; 두 incretin 수용체+PPAR 모두 체중·당대사 기여, ARC POMC 활성 강화·BBB 미투과 (hindbrain AP/NTS 작용).
- [[duran-2026-the-central-amygdala-integrates]] — bioRxiv 2026 (Hardaway lab); CeA가 말초 GLP-1RA(Ex-4) 통합 노드; Prkcd^CeA=hypophagia, Glp1r^CeA=hedonic feeding 전담 (사용자 Kim 2024 Science 인용).
- [[johansen-2025-brain-control-of-energy]] — Cell 2025 field-spanning 종합 리뷰 (비만 원인론→회로→neuroplasticity→약물); 사용자 lab 3편 인용.
- [[stuber-2025-the-neurobiology-of-overeating]] — Neuron 2025 (Lüscher·Stuber); 과식의 addiction-circuit·시냅스 가소성 모델; [[concept-food-addiction|food addiction]] 신중론; 사용자 Kim 2024 인용.
- [[liu-2026-granular-motivational-interaction-and]] — Neuron 2026 (Liu·Wang); 섭식을 granular motivational states로 분해, 5 phase별 회로 지도 + BBQSM/AI 자연주의 패러다임; NMPU의 자매 framework; 사용자 Lee 2023 인용.
- [[godschall-2026-a-brain-reward-circuit-inhibited]] — Nature 2026; small-molecule GLP1RA가 NTS→CeA→VTA→NAc DA↓로 hedonic feeding 억제; 사용자 Kim 2024 Science 인용.
- [[seiler-2026-dual-activation-of-mc3r-and]] — Nat Commun 2026 (Endevica Bio); 경구 MC3R/MC4R dual agonist 710GO가 비만 macaque에서 지방 선택적·제지방 보존 감량·semaglutide 시너지; MC3R=rheostat/MC4R=driver division of labor.
- [[cummings-2001-preprandial-rise-in-plasma-ghrelin]] · [[perakakis-2021-leptin-in-leanness-and-obesity]] · [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory]]
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] (사용자 lab) — NMPU
- [[cheon-2025-lateral-hypothalamus-and-eating-cell]] (사용자 lab) — LH
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] (사용자 lab) — GLP-1 cognitive satiation
- [[de-lartigue-2026-critical-role-gut-brain-signalling]] (사용자 공저) — gut-brain
- [[lee-2025-hijacked-brain-modern-obesity-cue]] (사용자 lab) — hijacked brain
- [[namkoong-2017-central-administration-of-glp-1]] (사용자 lab) — ICV GLP-1/GIP 중추 식욕억제·incretin 병용 첫 신경기전 (BBRC 2017)
- [[lee-2017-glp-1-based-combination-therapy]] (사용자 lab) — GLP-1 병용요법(GIP·glucagon·PYY 등) 종합 editorial; tirzepatide·triagonist 선행 비전 (JOMES 2017)
- [[bae-2019-glucagon-like-peptide-1-receptor]] (사용자 lab) — 인체 lixisenatide fMRI; lean/obese T2DM food cue 뇌활성 차별 조절 (DMJ 2019)
- [[kim-2025-mechanisms-of-glucagon-like-peptide]] (사용자 lab) — 뇌 GLP-1R brain-wide 작용 종합 리뷰; cAMP-PKA 신호·부위별(AP/NTS/DMH/ARC) 활성·약물 발전사·비만 너머 응용 (APEM 2025)
- [[adam-2026-dopamine-takes-hit-how-neuroscience]] — dopamine 논쟁
- [[thanarajah-2019-food-intake-recruits-orosensory]] — 인체 PET(rDA); 즉시 orosensory DA vs 지연 post-ingestive DA 분리, wanting의 도파민 기질 (Cell Metab 2019)
- [[onimus-2026-the-gut-brain-vagal-axis-governs]] — Sci Adv 2026 (Gangarossa); SDV가 mesolimbic VTA→NAc DA·음식/약물 보상을 약화(DS 보존, hypothalamus 항상성 노드 불변); 미주 tone이 보상 DA를 gating

### 호르몬
[[concept-ghrelin]] · [[concept-leptin]] · [[concept-cck]] · [[concept-glp-1]] · [[concept-pyy-3-36]]

### 회로/세포
[[concept-arcuate-nucleus]] · [[concept-npy-agrp-neurons]] · [[concept-pomc-neurons]] · [[concept-lateral-hypothalamus]] · [[concept-vagal-afferent-neurons]] · [[concept-dorsal-vagal-complex]] · [[concept-enteroendocrine-cells]] · [[concept-dopamine-reward-system]]

### 메커니즘·framework
[[concept-incretin-effect]] · [[concept-need-motivation-pleasure-utility]] · [[concept-appetitive-consummatory-phases]]

### 인물
[[person-choi-hyung-jin]]

### 참고 단행본
[[overview-behavioral-neuroscience-of-motivation-2016]] — 동기 신경과학 편저서(Simpson & Balsam 2016) hub; cost-benefit arbiter·다중 의사결정계가 NMPU와 동형. 추출 장: [[woods-2016-regulation-of-the-motivation]](섭식 동기)·[[odoherty-2016-multiple-systems-for-the-motivational]](인간 통제계)·[[redish-2016-the-computational-complexity-of-valuation]](가치 계산).

### 향후 방향
[[overview-future-research-directions]] — 본 wiki gap에서 도출한 사용자 lab 연구 로드맵(Tier 1–3).
- [[wang-2015-whole-brain-mapping-of-the-direct]] — Front Neuroanat 2015 (Luo·Zhan lab); ARC POMC·AgRP와 NTS POMC의 **whole-brain 입력·출력 지도**. POMC·AgRP 입력 지형은 대부분 공유(52 중 35)되고 SO만 AgRP 우세; NTS POMC는 입력 ~80%가 pons·medulla로 **ARC POMC와 별개 회로**; 주요 입력원은 거의 모두 **상호 연결**.
- [[yang-2011-hunger-states-switch-a-flip-flop]] — Cell 2011 (Sternson lab); AgRP 흥분성 시냅스의 **전시냅스 AMPK 양성 되먹임**이 배고픔 상태를 기억(hysteresis)하고, **leptin→POMC 오피오이드**가 reset. 항상성 제어를 **set point가 아니라 set range(SR flip-flop)** 로 재기술.
- [[grzelka-2023-a-synaptic-amplifier-of-hunger]] — Cell Metab 2023 (Fenselau·Lowell); 체중 감소가 **PVH^TRH→AgRP 시냅스만** 선택 증폭하고, 이 증폭이 **잃은 체중 회복에 필요·충분**하며 **NMDAR 의존**. 다이어트·약물 중단 후 재증가의 첫 회로 기질.

### Layer 4 — 상태의 gain과 유지 (2026-09 추가)
회로 배선(누가 누구에게)과 부호화(무엇을 표상하는가) 위에 **시냅스 강도**라는 세 번째 축이 있다. 같은 배선·같은 입력이라도 강도가 달라지면 같은 자극이 다른 크기의 배고픔을 만들고, 그 강도는 **자극이 사라진 뒤에도 수 시간–수 주 남는다**. 이 축이 **체중 유지 실패**를 설명하는 자리다.
- 개념 hub: [[concept-agrp-synaptic-plasticity]] · [[concept-circuit-bistability-hysteresis]] · [[concept-weight-regain-defended-adiposity]]
- 임상 접점: [[aronne-2023-continued-treatment-with-tirzepatide-for|SURMOUNT-4 rebound]] · [[petersen-2026-the-evolving-landscape-of|유지생물학·부위특이 NMDA 길항]] · [[proposal-glp1ra-rebound-microbiota|사용자 lab 제안]]
- 인물: [[person-sternson-scott]] · [[person-fenselau-henning]]

> **핵심 lesson 7**: 항상성 회로는 반드시 set point 비교기가 아니다. 배고픔은 **래치된 상태**일 수 있고, 그렇다면 치료 질문은 "설정점을 어떻게 낮추는가"가 아니라 **"무엇이 이 상태를 reset하는가"** 가 된다.

## 관련 페이지
- [[sumithran-2011-long-term-persistence-of-hormonal-adaptations]] — 감량 후 호르몬 적응의 지속이라는 임상 사실을 큰 그림에 연결.
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — 이 종합의 틀을 **항상성에서 대사 유연성으로** 옮기자는 2026 Neuron 리뷰. AgRP·POMC를 섭식 조절자가 아니라 개체 수준 연료 협응의 허브로 재배치하고, 노화·신경퇴행까지 같은 축으로 잇는다. ⚠️ 저자들이 요구한 **지방조직 재구성** 쪽 생물학은 위키에 1차 자료가 없다.
- [[overview-grand-quest-feeding-as-learning]] — 이 spine을 **하나의 질문으로 압축한 페이지**(2026-11-22): 통념(먹는 뇌=섭취량 조절기) 4겹을 열거하고, 대안으로 "섭식 회로의 1차 기능은 지연 결과 학습"을 제시. lesson 7(래치된 상태)·Layer 4(시냅스 강도)가 그 가설의 핵심 근거로 들어간다.
