---
title: Need-Motivation-Pleasure-Utility framework
type: concept
created: 2026-04-30
updated: 2026-11-30
aliases: [NMPU, Need Motivation Pleasure Utility]
---

> [!takeaway] 연구 방향 관점의 핵심
> **사용자 본인 lab의 이론 backbone.** 동기 행동의 4 심리 components를 명확히 분리: (1) **Need** = 예측된 결핍 알람 (e.g. ARC AgRP), (2) **Motivation** = 행동 구동력 (LH·VTA·NAc), (3) **Pleasure** = 즉각 결과 교사 (NAc·VP·IC), (4) **Utility** = 지연 결과 교사 (NTS·VMH·BLA). Wiki의 모든 회로 페이지는 이 lens로 해석. 비만의 5 maladaptive types도 framework로 매핑.

# Need-Motivation-Pleasure-Utility (NMPU) framework

## 정의
[[kim-2024-unified-theoretical-framework-underlying-regulation|Kim YB, Lee YH, Park SJ, Choi HJ. BioEssays 2024]]에서 제안된 동기 행동 통합 framework. 기존 이론들 (Hull's drive reduction, Maslow's hierarchy, Schultz RPE, Berridge's wanting/liking)이 명확히 구분 못 한 4 component를 분리.

## 4 components

### 1. Need — predicted deficiency alarm
- 예측된 결핍 (e.g. 1시간 후 저혈당 예측).
- 단순 현재 결핍 ≠ Need; **anticipation·prediction** 핵심.
- 음식 회로: [[concept-npy-agrp-neurons|ARC AgRP 뉴런]] (Kim KS 2024 Sci Adv가 Need 인코딩으로 입증).
- 다양한 needs: physiological (영양·수분·체온) vs psychological (사회·hedonic).
- Competing needs는 motivation level에서 적분 가능성.

### 2. Motivation — direct behavior driver
- Need의 누적이 Motivation 형성. 한 번 형성되면 다른 need에 흔들리지 않음.
- 두 종류:
  - **Target-dependent** (seeking + consumption — 특정 음식)
  - **Target-independent** (foraging — 일반 탐색)
- 음식 회로: [[concept-lateral-hypothalamus|LH]] 뉴런 (Lepr·Vgat·Vglut2 다양), ZI 도파민, [[concept-dopamine-reward-system|VTA DA → NAc]].
- Need ≠ Motivation: 전쟁터 군인은 need 있어도 motivation 없음; 만복 + 케이크는 need 없어도 motivation 발생.

### 3. Pleasure — immediate outcome teacher
- 즉각 (초~분) 결과 가치 (e.g. 입 안의 단맛 가치).
- Forward: 다음 motivation에 영향 (RPE).
- Reverse: 현재 motivation에 즉시 영향 (실망 → 즉시 중단).
- 음식 회로: NAc, [[concept-ventral-pallidum|ventral pallidum]] (VP), insular cortex (IC), 도파민.
- Pain/aversion은 부정적 pleasure.

### 4. Utility — delayed outcome teacher
- 지연 (시간~일) 최종 결과 가치 (e.g. 식후 혈당·영양 상태).
- Pleasure와 달리 의식 하 (unconscious) 작동 가능 — "gut feeling".
- **Pleasure decoding 알고리즘을 reshape** — 처음 쓴 커피가 학습 후 즐거워짐 (food poisoning 후 굴이 혐오).
- **Need 알고리즘도 reshape** — 새 음식 (Jello)에 처음엔 need 없으나 utility 학습 후 cue가 need 유발.
- 음식 회로: NTS (post-ingestive sugar/fat sensing), VMH (glucose), LH^HON (NEAA), BLA 도파민.

## Bidirectional cycle (Figure 3)

```
   Sensory cue/prediction
            ↓
        NEED → MOTIVATION → BEHAVIOR
                              ↓
                          IMMEDIATE OUTCOME
                              ↓
                          PLEASURE
                              │
                              ↓ teaches
                          MOTIVATIONₙ₊₁
                              ↓ delayed
                          FINAL OUTCOME
                              ↓
                          UTILITY
                              │
                              ↓ reshapes
                       PLEASURE algorithm
                       NEED algorithm
                       MOTIVATION algorithm
```

## 고전 학습 paradigm 재해석

| Paradigm                         | Framework 해석                                    |
| -------------------------------- | ----------------------------------------------- |
| Pavlovian classical conditioning | **Utility reshapes Need** (cue가 결핍 예측 신호로)      |
| Operant conditioning             | **Pleasure/Utility reshape Motivation** (행동 강화) |
| Conditioned taste aversion       | **Utility reshapes Pleasure** (단맛 → 혐오)         |

## 임상·번역적 함의

### 비만 약물 표적별 매핑 ([[lee-2025-hijacked-brain-modern-obesity-cue|Lee 2025]])
- **GLP-1RA** (semaglutide): Need + Motivation 감소 (DMH GLP-1R cognitive satiation, [[park-2025-glucagon-like-peptide-1-and-hypothalamic|Park JS 2025]]).
- **MC4R agonist** (setmelanotide): Utility 회로 downstream.
- **Bupropion-naltrexone**: Pleasure (NAc opioid).
- **Bariatric surgery**: gut → Utility 회로 reshape.

### 5 maladaptive eating types와의 매핑
- **Cue-evoked**: 외부 cue가 Need·Motivation 비정상적 활성.
- **Habit-context**: Motivation의 자동화 (goal-directed → habitual).
- **[[concept-food-addiction|Food addiction]]**: Pleasure 둔감화 + Motivation 폭주.
- **[[concept-emotional-eating|Emotional eating]]**: 부정 감정이 Need·Motivation reshape.
- **Restrained eating**: 인지 통제가 Motivation 억제 → 역설적 disinhibition.

## 2026 hypothalamus cluster 통합

REMD 2026 special issue 7편 ingest 이후 NMPU 회로 매핑 갱신:

### Need 회로 — 분자 substrate 확장
- **AgRP heterogeneity** ([[faour-2025-emerging-role-of-agrp|Faour 2025]]): ARC + AgRP^Hindbrain (Bachor 2024) + pituitary/adrenal AgRP — Need 신호의 분산.
- **Circadian Need**: SCN→DMH^Trh→ARC AgRP feed-forward (Douglass 2024 Cell Metab) — Need가 시간 anticipation까지 인코딩.
- **BNC2+/Lepr+ ARC GABA** (Tan HL 2024 Nature, Friedman lab): AgRP보다 빠른 식이 cue 반응. Need 갱신 회로 추가 노드.
- **Trh⁺/Glp1r⁺/Lepr⁺ caudal ARC 억제성 subset** (Webster 2024 RAMPANT; 위키 내 다수 페이지가 부위를 **caudal ARC**로 기록 → [[concept-arcuate-nucleus]]): liraglutide의 Need 차단 분자 회로 **후보**. 사용자 lab의 [[kim-2024-glp-1-increases-preingestive-satiation|DMH^GLP-1R]] 집단과 동일 세포인지는 미확정이며, [[heyward-2025-single-nucleus-transcriptional-and-chromatin|Heyward 2025]]는 Lepr×Glp1r 뉴런이 ARC=Trh형(74.4%)·DMH=Ebf1형(~60%)으로 갈린다고 보고한다.

### Motivation 회로 — Korotkova arbitration framework
- [[korotkova-2026-balancing-acts-lateral-hypothalamic|Korotkova 2026]]: LH가 **hunger × safety × social 3 motivational drive arbitration**.
- LH **beta oscillation + transition cells** ~2초 전 행동 전환 (Chen 2024 Nat Neurosci) — Motivation 전환의 회로 시간 동역학.
- **LepR LH** subset이 anxiety×식이 trade-off 매개 + anorexia nervosa 회로 (Figge-Schlensok 2025).
- → NMPU에서 Motivation은 **단일 hunger axis가 아닌 multi-need 통합 우선순위 결정**.

### Pleasure 회로 — POMC β-endorphin paradox
- **POMC→PVT β-endorphin→MOR → sugar appetite ON** (Minère 2025 Science): POMC가 α-MSH (satiety) + β-endorphin (orexigenic) **이원 분비**.
- → Pleasure가 동일 anorexigenic 뉴런에서 paradoxically 생산 가능. NMPU의 Pleasure axis 회로 substrate 확장.
- **CB1R-POMC = cannabinoid hyperphagia** (Koch 2015) — 같은 메커니즘.

### Utility 회로 — Microbiota·BLA·VAN 통합
- **Microbiota-hypothalamus axis** ([[barros-2026-from-diet-to-hypothalamic-dysfunction|Barros 2026]]): SCFA·LPS·bile acid가 Utility 신호의 분자 매개자.
- ARC acetate → POMC GPR43-AMPK 회로 = post-ingestive Utility의 새 회로.
- TGR5 hypothalamus가 Utility-Pleasure decoding 매개 (Castellanos-Jankiewicz 2021).
- **VAN neuropod → [[concept-vagal-afferent-neurons|vagal afferent]]** (millisecond) = Utility의 빠른 입력 (이미 [[de-lartigue-2026-critical-role-gut-brain-signalling|de Lartigue 2026]]에서 정립).

### Algorithm reshape — POMC 정체성 가소성
- **Ghost POMC** ([[concept-ghost-pomc-neurons|Leon 2024 Nat Commun]], Quarta lab): 비만 환경에서 POMC functional identity 자체가 atypical로 shift. 
- → NMPU의 **알고리즘 reshape (Utility reshapes Pleasure·Need algorithm)** 의 분자 substrate 후보.
- 비만 환자의 회로 가소성이 단순 strength 변화가 아닌 **cell identity transformation** 수준.

### 발달 가소성 — 모체 비만 programming
- [[freire-agulleiro-2026-early-life-programming-of|Freire-Agulleiro 2026]]: 모체 비만이 자손 Need:Motivation balance를 sex-specific하게 reshape.
- Postnatal leptin surge blunting → ARC projection 손상 → Need 신호 default 강화.
- VMH(SF1/BDNF)→LH connectivity 강화 → Motivation hyperactive predisposition.
- → NMPU의 **알고리즘이 발달 단계에서 한번 calibrate되면 lifelong 영향** 임을 시사.

### Single-cell atlas era
- **HypoMap mouse + 인간 atlas** ([[concept-hypomap|Tadross 2025 Nature]]): NMPU 4 component를 cluster-level resolution으로 매핑 가능.
- **인간 POMC = LepR + GLP1R 공발현** — 사용자 lab의 NMPU framework 인간 번역 분자 정당성.

## 외부 framework와의 정렬 (2025) ★

[[weber-2025-interoceptive-origin-reinforcement-learning|Weber, Yee, Small, Petzschner 2025 Trends Cogn Sci]]가 RL framework를 interoception 기반으로 재정의 — NMPU와 핵심적으로 호환:

| NMPU                            | Weber 2025 RL framework                                                      |
| ------------------------------- | ---------------------------------------------------------------------------- |
| **Need** (predicted deficiency) | Drive (anticipatory, AgRP/SFO encoding **expected future state**)            |
| **Motivation**                  | Secondary reward + effort (NAc DA dynamics)                                  |
| **Pleasure**                    | Proxy reward (oral taste, "early affective draft")                           |
| **Utility**                     | Primary reward (post-oral interoceptive, [[concept-primary-reward-signals]]) |

→ Weber framework의 **state-driven (water) vs event-driven (sugar/fat)** 구분도 NMPU 안에 흡수 가능 — Utility의 두 sub-type.

[[knight-liberles-2025-interoception|Knight & Liberles 2025]] editorial의 **저자 약력란**에 실린 anticipatory homeostasis 진술(homeostatic neuron이 sensory cue로 bodily change를 **anticipate**)은 NMPU의 Need definition과 **개념적으로 정합**하다(위키의 해석 — editorial 본문은 NMPU를 언급하지 않는다).

→ **사용자 lab의 NMPU framework가 2025 frontier가 도달한 결론과 정렬**. NMPU는 4-component 분리·bidirectional cycle·algorithm reshape 등에서 더 ambitious. RL 분야에 NMPU를 push할 timing.

회로 매핑 갱신:
- **Utility** (지연 outcome)의 분자 회로:
  - State-driven (water): LH GABAergic → VTA DA ([[grove-2022-dopamine-subsystems-track-internal|Grove 2022]]).
  - Event-driven (sugar/fat): VTA-DA-CCK → **left aBLA D1R** ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]], [[concept-basolateral-amygdala]]).
- 이로써 NMPU의 Utility hub가 **NTS, VMH, BLA, LH-VTA** 4개 분리.

## 일반화

eating 외에 갈증·체온·사회 행동·약물 추구에도 framework 적용 가능. 마우스 회로 실험 + 인간 fMRI + 임상 phenotyping의 공통 언어.

## 관련 페이지
- [[concept-liking-wanting]] — Pleasure=‘좋아함(liking)’·Motivation=‘갈망(wanting)’ 대응; Berridge 이중 해리가 NMPU 2축의 외부 정렬.
- [[concept-hedonic-hotspot]] — Pleasure 축(‘좋아함’)의 오피오이드 분자 substrate.
- [[concept-incentive-sensitization]] — Motivation 축(‘갈망’)의 병적 과활성 기전.
- [[guillaumin-2023-disentangling-the-role-of-nac]] — NAc D1/D2 세포 = Pleasure·Motivation 분리의 세포 substrate.
- [[onimus-2026-dopamine-ensembles-regulating-appetite]] — DA ensemble = NMPU의 Motivation·Utility 축에 분산 회로 substrate 제공 (TEM 2026).
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] — 1차 reference.
- [[concept-npy-agrp-neurons]] — Need 회로.
- [[concept-arcuate-nucleus]] — Need + cognitive update hub.
- [[concept-lateral-hypothalamus]] — Motivation hub.
- [[concept-dopamine-reward-system]] — Motivation·Pleasure.
- [[hoang-2026-methamphetamine-potentiates-the-use-of]] — cue가 **target-dependent Motivation**(outcome-specific motivational property)을 얻는 VTADA→LH 회로; devaluation 민감성=Utility reshape Motivation의 회로 증거 (Neuron 2026).
- [[person-sharpe-melissa]] — cognitive LH·결과-특이적 Motivation 외부 framework.
- [[cheon-2025-lateral-hypothalamus-and-eating-cell]] — LH 세부.
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — DMH GLP-1R cognitive satiation = Need 갱신.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 임상 응용.
- [[adam-2026-dopamine-takes-hit-how-neuroscience]] — DA의 multi-function (Pleasure 단일 아님).
- [[kim-2024-normative-framework-dissociates-need]] — NMPU 정량 backbone (AgRP=Need, LH^LepR=Motivation).
- [[walker-2026-a-hypothalamic-circuit-for]] — Need 축이 *내부 feedback*뿐 아니라 **외부 인지·맥락 예측**으로도 구동됨을 보이는 회로 증거(PVH^Sim2→AgRP, cortex ACC·ventral hippocampus 입력) (Neuron 2026, Lowell lab).
- [[garfield-2016-dynamic-gabaergic-afferent-modulation]] — 음식의 **가치·질**(초콜릿>chow)을 식전에 부호화하는 vDMH^LepR→AgRP 억제 입력 = Utility/Pleasure 신호를 Need 회로로 전달 (Nat Neurosci 2016, Lowell lab).
- [[aitken-2024-negative-feedback-control-of-hypothalamic]] — orosensory(맛)가 **Pleasure(liking=bout 크기)** 와 **satiation 음성 피드백(incentive value=bout 수)** 을 분리 부호화; 맛→DMH^LepR→AgRP (Neuron 2024, Knight lab).
- [[proposal-nmpu-human-translation]] — NMPU 4축을 인간(침습 전기생리·7T fMRI·계산모델)으로 번역하는 연구계획서.
- [[proposal-hunger-need-encoding-human-translation]] — Need 축(배고픔)만 심화: '영양소 정체 기반 미래 결핍 예측'으로 재정의 + 인간 Need biomarker 번역 연구계획서.
- [[xu-2020-behavioral-state-coding-by]] — PVH가 상태·Need를 grouped-ensemble로 부호화(salience·conductor); NMPU 부호화 회로 증거.
- [[lee-2023-lateral-hypothalamic-leptin-receptor]] — LH^LepR seeking·consummatory 분리.
- [[ha-2024-hypothalamic-neuronal-activation-non-human]] — NHP LHA chemogenetic NMPU 행동 입증.
- [[johansen-2025-brain-control-of-energy]] — wanting/liking·motivational competition을 회로 종합으로; 사용자 lab 인용 (Cell 2025).
- [[stuber-2025-the-neurobiology-of-overeating]] — medial(Need=AgRP)/lateral(Motivation=LH^LepR) 분해 채택; 시냅스 가소성 substrate (Neuron 2025).
- [[godschall-2026-a-brain-reward-circuit-inhibited]] — CeA hedonic gate가 Motivation·Pleasure 축의 GLP1RA 약리 진입점 (Nature 2026).
- [[duran-2026-the-central-amygdala-integrates]] — Glp1r^CeA가 hedonic feeding 전담 = Pleasure 축의 GLP-1RA 약리 진입점 (bioRxiv 2026).
- [[hjort-2026-prefrontal-to-ventral-tegmental-area]] — Utility(지연 결과 → 알고리즘 reshape) 축에 meta-RPE·contingency degradation의 mPFC↔VTA substrate (Nature 2026).
- [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[concept-anccr]] — Pleasure의 "Forward: 다음 motivation에 영향(RPE)" 옆에 놓을 **회고적 교사 신호** 대안: NAc 도파민 = "이 사건의 원인을 학습하라"(meaningful causal target). state 타일링 없는 eligibility-trace 추론이라 지연 Utility 학습의 알고리즘 후보(연결 가설; 원전 검증은 초~분 범위) (Science 2022).
- [[weber-2025-interoceptive-origin-reinforcement-learning]] — RL framework 정렬.
- [[knight-liberles-2025-interoception]] — anticipatory homeostasis frontier.
- [[grove-2022-dopamine-subsystems-track-internal]] · [[grove-2025-lateralized-pathway-associating-nutrients]] — Utility 회로 분자 정체.
- [[concept-interoception]] — NMPU의 토대 개념.
- [[concept-primary-reward-signals]] — Utility의 분자 정의.
- [[giovanniello-2025-a-dual-pathway-architecture-for]] — 만성 스트레스가 Utility(outcome-value/agency, BLA→DMS) 연산을 끄고 habit(CeA→DMS)을 고착; goal-directed↔habit 전환 회로 (Nature 2025).
- [[concept-basolateral-amygdala]] — Utility 회로 hub.
- [[concept-flavor-nutrient-conditioning]] — Utility 학습 paradigm.
- [[liu-2026-granular-motivational-interaction-and]] — 자매 framework: NMPU의 구성요소 분해와 직교하는 동기의 시간적 sub-state 분해; Motivation 축이 preparation·initiation phase로 전개 (Neuron 2026).
- [[concept-dorsomedial-hypothalamus]] — DMH Need 갱신 회로.
- [[concept-paraventricular-nucleus]] — Motivation 출력 hub (MC4R·OXT·CRH).
- [[concept-ventromedial-hypothalamus]] — SF1·BDNF · sex-dimorphic.
- [[concept-melanocortin-system]] · [[concept-mc4r]] — POMC·AgRP backbone.
- [[concept-ghost-pomc-neurons]] — algorithm reshape 분자 substrate.
- [[concept-nucleus-accumbens]] — Pleasure 축 핵심 구조물; 인간 침습 데이터.
- [[person-halpern-casey]] — Pleasure(NAc/OFC) 축에 인간 침습 전기생리·자극 증거 제공.
- [[concept-loss-of-control-eating]] — Pleasure/Utility 축 병적 과활성의 임상 출구.
- [[concept-microbiota-gut-brain-axis]] — Utility 매개 (SCFA·bile acid·LPS).
- [[concept-maternal-programming-hypothalamus]] — 발달 algorithm calibration.
- [[concept-hypomap]] — NMPU 4 component cluster-level 매핑 resource.
- [[korotkova-2026-balancing-acts-lateral-hypothalamic]] — Motivation arbitration framework.
- [[faour-2025-emerging-role-of-agrp]] — Need 회로 4-modality integrator.
- [[jouque-2025-beyond-satiety-unraveling-the]] — Pleasure β-endorphin paradox.
- [[proposal-pomc-endorphin-food-pleasure]] — Pleasure 축의 hypothalamus 기원(POMC β-endorphin)을 정박하는 연구계획서; liking vs wanting 인과 분리.
- [[proposal-oral-fat-taste-pleasure-desire]] — Pleasure(구강 proxy)·Motivation(wanting)·Utility(post-oral) 분리를 지방 감각에서 실증하는 연구계획서.
- [[freire-agulleiro-2026-early-life-programming-of]] — 발달 programming.
- [[barros-2026-from-diet-to-hypothalamic-dysfunction]] — Utility 매개 microbiota.
- [[lopez-2026-hypothalamic-regulation-of-energy]] — 분야 editorial.
- [[thanarajah-2019-food-intake-recruits-orosensory]] — 인체 PET; wanting(motivation)이 즉시 orosensory DA와 양의 상관·post-ingestive(utility) DA와 음의 상관 — wanting vs 영양가치 분리의 인체 증거 (Cell Metab 2019).
- [[concept-central-amygdala-glp1r]] — Pleasure·Motivation 축에 약리 진입하는 hedonic GLP-1R gate(CeA^Glp1r→VTA→NAc).
- [[onimus-2026-the-gut-brain-vagal-axis-governs]] — Motivation/Pleasure 축에 body→brain(미주 tone) 입력을 추가하는 인과 증거 (Sci Adv 2026).
- [[overview-behavioral-neuroscience-of-motivation-2016]] — "cost-benefit arbiter→direction&vigor"·다중 의사결정계 arbitration이 NMPU와 동형인 편저서 hub (Simpson & Balsam 2016).
- [[woods-2016-regulation-of-the-motivation]] — homeostatic↔hedonic crosstalk·예측적 항상성(섭식 동기의 생리 토대).
- [[odoherty-2016-multiple-systems-for-the-motivational]] — 인간 goal-directed/habitual/Pavlovian 분해 + PIT·arbitration(NMPU 인간 번역 틀).
- [[redish-2016-the-computational-complexity-of-valuation]] — 가치의 다중성(단일 common currency 거부)·craving·CM(계산 관점).
- [[dong-2026-nose-to-brain-axis-spoiled-food]] — 운동방어(retching) vs 가치방어(aversion) 해리.
- [[palmiter-2018-parabrachial-nucleus-cgrp-neurons-function]] — CGRP^PBN 혐오 경보 = 부적 정동/utility 축.
- [[coppin-2022-does-glp-1-receptor-agonist]] — GLP-1RA가 Pleasure(liking) 축을 바꾸지 않는다는 **인간 null 결과**. ⚠️ 근거 등급 주의: **미심사 preprint·분석 n=44·사전 설계된 검정력 없음** — 저자 스스로 확정 아님이라 명시(단 상호작용항 BF=0.041로 null 쪽을 지지).
- [[meye-2014-feelings-about-food-the]] — need vs hedonic/정서 drive 구분(VTA 회로).
- [[petzold-2023-complementary-lateral-hypothalamic-populations]] — LH^LepR Motivation의 다중 욕구 arbitration.
- [[concept-inhibitory-control-demand]] — Utility(자기통제·미래가치) 성분의 회로 구현: craving-비례 [[concept-prefrontal-cortex-feeding|dlPFC]]·ACC 제어부하(trouble resisting).
- [[weinreb-2026-spontaneous-behavior-is-a]] — 자발적 행동을 self-directed task(목표)의 연속으로 분해; 섭식을 상태화된 과제로 보고 dmPFC 상태 코딩에 매핑하는 프레임(goal/utility 접점).
- [[concept-effort-based-decision-making]] · [[mehrhof-2026-computational-phenotyping-of-effort]] — Motivation/Utility(effort·미래가치) 축의 인간 계산 정량화; T2D에서 대사적 손상.
- [[fleming-2026-metabolism-and-the-mind]] · [[concept-metabolic-interoception]] — Need(에너지 상태)→보상학습/기분 다리.
- [[gruzdeva-2026-hunger-neurons-track-available-food]] — Need 축(AgRP)에 **공간 예측** 차원 추가: 먹이까지의 학습된 거리에 비례한 양방향 ramp.
- [[concept-computational-ethology]] · [[liu-2025-castle-a-training-free-foundation-model]] — N/M/P/U를 행동으로 분해하려면 필요한 초 단위 미세행동 라벨을 사람 손 없이 얻는 계측 계열.
- [[jamieson-2026-neural-circuits-for-mammalian-parental]] · [[concept-medial-preoptic-area]] — **동기 간 arbitration의 깔끔한 실험 사례**: 배고픔(AgRP/NPY)↔돌봄(MPOA)이 시냅스 수준에서 서로를 끄고, 호르몬 상태가 그 확률을 gating하며, 선행 사회 경험이 경쟁 결과를 안정화. NMPU가 다루는 "여러 Need 중 무엇이 이기는가"를 회로로 보여줌 (NRN 2026).
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[concept-joint-brain-behaviour-modelling]] — Need/Motivation/Pleasure가 실제로 분리 가능한 신경 부분공간인지 **contrastive latent 정렬로 검정**하는 방법론 경로.
- [[zhang-2026-inherited-input-and-local-transformations]] — Motivation→행동 개시 전이를 striatum **accumulator**(pVLS dSPN ramp)로 읽을 가능성; 가치 신호의 상속 vs 국소 변환 해리 (bioRxiv 2026).
- [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]] · [[concept-hedonic-devaluation]] — **Pleasure 축의 분자·투사 정의 후보**: NAcLat^Nts→VTA. 만성 HFD에서 Pleasure는 내려가는데 섭취는 유지되는 해리를 회로로 인과 증명 (Nature 2025).
- [[bhatti-mazo-2026-feature-specific-threat-coding-in]] — 위협(비섭식) 도메인에서 **hippocampus=경험 기반 결과 예측 / hypothalamus=행동 구동·현저성** 분업이 입력 수준에서 실측됨. NMPU의 "Motivation은 hypothalamus, 학습된 Utility는 cortex-hippocampus" 배치와 **독립 도메인에서 수렴**하는 증거 (Nature 2026). → [[concept-lateral-septum]]
- [[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral]] — **맥락 게이팅이 Motivation 크기와 분리 가능**함을 보인 드문 인과 증거: DLS^Pdyn 억제는 총 섭취량을 바꾸지 않고 **보상 맥락 귀속만** 무너뜨렸다 (Neuron 2026). → [[concept-lateral-septum]]
- [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through]] — **Motivation 축의 지속(engagement)**을 eCB가 매개; 총 섭취량(Need)과 해리된다는 점에서 두 축 분리의 실험적 사례 (Nature 2026).
- [[davila-2026-agrp-neurons-are-required-for]] — Need 축(AgRP)이 **섭취량과 분리되어 체중 결과를 좌우**한 사례: AgRP 기능 결손 암컷에서 GLP-1RA의 칼로리 섭취 억제는 유지되나 전신 지방 이용 전환과 체중 감량이 약화됨 (PNAS 2026).
- [[mingote-2019-dopamine-glutamate-neuron-projections-to]] — ***Stay on task* ↔ *Switch task***를 Motivation 축의 행동 화폐 후보로 제시. NAc medial shell을 Pleasure 축으로만 배정하면 **같은 구획의 유연성·전환 기능**을 담을 자리가 없다는 점에 주의.
- [[holton-2026-the-adaptive-value-of-stubborn]] · [[concept-goal-commitment]] — Utility(지연 결과)→Motivation(순간 구동) 변환의 알고리즘 후보: 추상 가치→구체 목표→기본 보상 신호라는 **동기 비계(scaffolding)**. "기본 보상(배고픔) 목표는 몰입 표지가 약해야 한다"는 예측 포함.
- ★ [[gordon-2026-lateral-hypothalamic-control-of-the]] · [[concept-striatal-dopamine-gradient]] — **NMPU에 "어디"라는 공간 축을 더한다**: 소비 중 **가치·최근 이력**(Pleasure/Utility의 교사 신호 성격)은 전방·ventral striatum에, **핥기라는 행동 출력과 과제 타이밍**은 후방·dorsal에 실린다(GLM ΔR²). 상류 변수는 LHA^GABA/Glut의 **비**이고, 신호는 **절대 가치가 아니라 선택지 집합에 대한 상대 가치**를 싣는다. 행동적으로 도파민은 Motivation의 **개시** 성분을 강화한다 (Neuron 2026, Stuber lab).
- [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] — Motivation 뉴런 판정에 혐오 자극·물 대조가 필요하다는 설계 기준(salience ensemble은 valence 비특이, ingestion ensemble은 가치 스케일 섭취). 또 LH^Vgat 섭취 반응 진폭이 Need(금식)와 영양가(농도)에 따라 달라지고 Ex-4로 감소하므로 NMPU 곱셈 구조의 단일세포 검증 지표 후보다(연결 가설; 원문은 3조건이라 상호작용 미판정) (Cell Rep 2026).
- [[jung-2022-a-forebrain-neural-substrate-for]] — LH^Vgat은 체온 동기 행동에도 필요하고 열 자극 집단과 칼로리 집단이 단일세포 수준에서 분리 → LH^Vgat 집단 활성을 Motivation으로 읽을 때의 주의점 (Neuron 2022)
- [[blid-skoldheden-2026-semaglutide-engages-distinct-brainstem]] — GLP-1RA 약리의 **phase 선택성**: 세마글루타이드 반응 NTS→ARC·→DMH 경로가 **정상 암기 chow 섭취는 보존**하면서 단식 재급식·초콜릿 폭식만 억제하고 AgRP(=Need) 활성을 낮춘다 → "약물이 Need/Motivation 증폭 단계를 깎는다"는 NMPU 좌표 후보(연결 가설; 원문은 NMPU 비언급) (bioRxiv preprint 2026).
- [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] — 위 'Motivation 회로' 절의 **"LepR LH subset이 anxiety×식이 trade-off 매개 (Figge-Schlensok 2025)"의 1차 자료**(Nat Neurosci 28:2262–2272, Korotkova lab). LH^LepR는 anxiogenic 자극에 흥분하고(EPM open arm-excited 34% vs closed 8%), 활성화는 불안을 줄이며 **anxiogenic 맥락에서만** 섭식 개시를 앞당긴다(P=0.0286; 익숙·어두운 맥락 무효). 연결 가설 — [[kim-2024-normative-framework-dissociates-need|LH^LepR = Motivation]] 산출을 `Behavior ∝ Motivation × g(안전도)`로 확장하고 **g를 같은 세포의 활동으로 읽는다**(원문 주장 아님). ⚠️ 정밀화: 'Tac1·Galanin·Opcml·Ebf1 공발현 subset'은 **서로 다른 두 Lepr⁺ 클러스터**(Gal⁺/**Ebf1**⁺ vs **Tac1**⁺·Htr2c⁺/**Opcml**⁺)이고, 불안과 음의 상관이 실측된 것은 Ebf1 공발현뿐이다(ISH P=0.029).
- [[liu-2023-an-iterative-neural-processing]] — 조각난 섭식(C-W-n(E-W)-C)을 NMPU 시간 전개로 매핑: AgRP=preparation/Need, LH^GABA=initiation/Motivation 역치, DRN^GABA(쾌락 섭식 정점↑)=maintenance/Pleasure(Neuron 2023, 연결 가설 — 원문 주장 아님).
- [[de-vrind-2019-effects-of-gaba-and]] — Motivation 노드(LH^LepR)를 **비-phase 특이적으로 수 시간** 켠 화학유전 사례: 포만 동물에서 빈 우리 수평 운동↑(t7=−4.820, P=0.002)·체온↑·3일 반복 체중↓인데 cage-top chow 섭취는 불변 → Motivation 산출이 목표 없는 탐색 운동·에너지 지출로 소비되는 상황의 후보. 같은 논문의 LH^Vgat 활성이 "chow 무게↑"를 갉기 spillage로 만든 결과는 Motivation과 **consummatory 운동 프로그램(biting)** 의 분리를 요구한다(Obesity 2019, 연결 가설).
- [[siemian-2021-lateral-hypothalamic-lepr-neurons]] — LH^LepR 인과 조작이 **섭취(소비)는 전혀 안 바꾸고 cue 변별 학습·place preference만** 움직임 → Motivation은 소비 집행이 아니라 접근·학습 단계의 변수라는 매핑에 독립 근거. LH^LepR→VTA 억제가 학습 asymptote를 올리는 것은 Utility→Motivation 되먹임 회로 후보(연결 가설).
- [[concept-habit]] — habit-context(Motivation의 자동화)·devaluation 민감성(Utility→Motivation 재형성)을 회로 근거로 정리한 hub.
- [[rangel-2008-a-framework-for-studying-the]] — 신경경제학의 5단계 계산(표상·가치평가·행동선택·결과평가·학습)과 NMPU의 대응(위키 해석): 내부 상태 표상 ≈ Need, 가치평가·행동선택 ≈ Motivation, 결과평가 ≈ Pleasure, 학습 ≈ Pleasure·Utility의 교사 기능. Rangel 틀은 결과평가를 즉각/지연으로 나누지 않으므로 **Utility의 분리가 NMPU의 추가분**이고, 반대로 Rangel의 "세 가치계(Pavlovian·습관·목표지향) 간 통제권 배정"은 NMPU의 Motivation 내부를 나누는 축이다 (Nat Rev Neurosci 2008).
- [[zhu-2025-hedonic-eating-is-controlled-by]] — 소비 국면을 Motivation(개시)과 분리된 독립 축으로 다룰 인과 근거.
- [[schultz-2016-dopamine-reward-prediction-error-signalling]] — Pleasure "Forward(RPE)" 교사 신호의 고전 후보(utility PE). ⚠️ Schultz의 utility = 즉각 보상의 경제학적 효용으로 NMPU Utility(지연)와 다른 개념.
- [[concept-reward-prediction-error]] — Pleasure "Forward(RPE)" 교사 신호의 후보들(효용 PE vs ANCCR)과 두 개의 'utility' 용어 충돌.
- [[kang-2011-dopamine-system-and-antipsychotic-drugs]] — Panksepp 탐색 시스템: 욕구가 추구를 켜고 포만(일종의 쾌감)이 끄며, 항상성과 무관한 욕구를 만드는 자극 = 중독. ⚠️ Kang의 'need'와 '포만 = 쾌감'은 NMPU의 Need·Utility와 용어가 다름.
- [[alsio-2012-feed-forward-mechanisms-addiction-like-behavioral]] — craving이 칼로리 결핍이 아니라 쾌락 박탈로 유발된다는 리뷰 정리 → craving을 Need와 분리해 Motivation 편향으로 보는 근거(연결 가설).
- [[zhao-2026-serotonin-neurons-in-the-dorsal]] — SK3 결손이 chow-only 조건의 임신기 섭취(Need)는 바꾸지 않고 간헐 기호식 추구만 되돌림 → Need/Motivation의 분자 수준 해리 후보(연결 가설).
- [[concept-dopamine-learning-rate]] — Need가 가치뿐 아니라 학습률도 바꾸는가(포만 → α↓ 추측, Grima 2026). NMPU에 학습 속도 축을 붙이는 연결 가설.
- [[touponse-2026-cholinergic-modulation-of-dopamine-release]] — NAc ACh = **노력만**, 도파민 = 크기 + 노력 → Motivation(비용·지속)과 Pleasure/Utility(크기)를 세포 수준에서 가를 후보(연결 해석).
- [[burke-2026-duration-between-rewards-controls-the]] — Pleasure의 회고적 교사 신호 강도가 같은 결과의 드묾(보상 간격)에 비례한다는 정량 규칙(연결 해석).
- [[concept-will-volition-motivation]] — '의지'의 두 뜻을 NMPU에 배치: 기본 준비성(일할 의지) = Motivation, 충동을 참는 자기통제 = Utility(연결 해석).
- [[volkow-2026-glp-1-receptor-agonists-in]] — 내수용 신호(배고픔·스트레스·불편·각성)가 중limbic system 도파민 학습을 거쳐 물질 추구와 묶인다는 서술. NMPU의 약리 검증 축.
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — Need 축을 '결핍의 크기'가 아니라 **전환 능력([[concept-metabolic-flexibility|대사 유연성]])** 으로 다시 쓸 수 있다는 제안. POMC의 opioid 분비는 Pleasure 축과도 얽힌다.
- [[molina-2026-semaglutide-quiets-food-noise-in]] — GLP-1RA 매핑("Need + Motivation 감소")의 **Motivation 쪽을 lick 단위로 지지**: 단회 semaglutide가 이동 비용을 치르는 active pursuit만 낮추고 Pleasure(passive 소비·palatability)는 보존, 회복기 반동 과식은 chow로 향함 (bioRxiv preprint 2026).
- [[overview-grand-quest-feeding-as-learning]] — NMPU를 **구성요소 분해에서 학습 알고리즘으로** 한 걸음 더 미는 읽기(위키 해석): Utility의 algorithm reshape를 credit assignment로 정식화하고, 5 maladaptive types를 "학습 파라미터 5세트"로 재해석. 그랜드 퀘스트 답안(2026-11-22).
- [[concept-lh-gabaergic-neurons]] — LH^Vgat hub. 'LH^Vgat 전체 활성을 Motivation으로 읽을 때 섞여 드는 것'과 배정 규칙·2×2 검정 설계가 §6 연결 가설
- [[machado-2026-motivation-dependent-communication-between-cortex]] — Motivation(appetitive) 단계와 소비 단계를 다영역 결합 지표(communication subspace)로 분리 측정한 사례.
- [[douglass-2026-a-hypothalamic-pathway-for-energy]] — Need(에너지 결핍)가 Motivation(섭식)뿐 아니라 대사 소비 억제로도 분기하는 사례.
- [[khorisantono-2026-the-human-hypothalamus-encodes]] — 구강 지방 예측오차가 WTP(가치)를 움직였으나 **liking/wanting은 분리되지 않았다** — 가치 지표 하나로 두 성분을 읽을 때의 한계 사례.
- [[allen-2026-integrating-hitop-and-computational-psychiatry]] — NMPU 4축에 **구성개념 타당화 부담**을 지운다: 계산 파라미터가 차원과 "상관"하는 것으로는 부족하고 **각 축이 왜 내부적으로 공변하고 왜 옆 축과 분리되는지**(lumping/splitting)를 설명해야 한다는 요구. ⚠️ 논문에 섭식·NMPU 언급은 없다.
