---
title: Primary reward signals (1차 보상 신호)
type: concept
created: 2026-05-01
updated: 2026-11-29
---

> [!takeaway] 연구 방향 관점의 핵심
> [[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]] 가 RL framework에 추가한 핵심 정의 — **primary reward는 외부 자극이 아니라 신체 내부 (post-oral interoceptive) 신호**. 사용자 연구 직격:
> 1. **NMPU의 Utility 성분**과 등가 — 행동 결과 (action-outcome 가치).
> 2. **Sugar/fat/water 분리** 회로로 분자 정체 ([[grove-2022-dopamine-subsystems-track-internal|Grove 2022]] water, [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]] sugar/fat).
> 3. **State-driven vs Event-driven** 분류로 음식 vs 음수 회로 차이 설명.

# Primary reward signals (1차 보상 신호)

## 정의 ([[weber-2025-interoceptive-origin-reinforcement-learning|Weber et al. 2025]])

> "a reward signal capable of directly reinforcing behavior by activating the brain's dopamine system without dependence on another underlying reward signal or prior learning (unconditioned stimulus)"

**Primary**:
- 학습 없이 직접 행동 강화.
- DA system 활성.
- Other underlying signal에 의존 안 함.

대조:
- **Secondary reward**: 학습된 신호 (predictive cue, conditioned stimulus). Primary 없으면 reinforcement 유지 못 함.
- **Proxy reward**: oral taste·flavor — 즉시 dopamine·affective 반응 일으키지만 **혼자선 sustainable reinforcement 불가**. "Early affective draft" of expected primary value (Dayan 2022).

## 핵심 명제 ([[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]])

음식·음수의 **진짜 reinforcer는 oral taste가 아닌 post-oral interoceptive signal** — 칼로리·영양·수분의 신체 내 효과.

증거:
1. Sweet taste-blind 마우스도 sugar로 flavor 학습 (de Araujo 2008).
2. Sucralose는 long-term DA·flavor 학습 유지 못함 (Tellez 2013).
3. 2DG (ATP 차단)으로 sugar reward 차단 — **glucose oxidation = ATP 생성**이 진짜 reinforcer.
4. IG nutrient 직접 주입만으로 flavor 학습 가능 ([[concept-flavor-nutrient-conditioning|FNC]], Holman 1969).
5. Vagotomy로 fat reward 차단 (Tellez 2013).

## 두 type — State-driven vs Event-driven

### State-driven primary reward (Box 3 Weber 2025)

- 정의: **내부 state의 beneficial change** 자체가 reward.
- Trigger: 결핍이 있을 때만 (homeostatic drive reduction).
- 예: **Water** ([[grove-2022-dopamine-subsystems-track-internal|Grove 2022]]).
  - Hypertonic solution은 reward 안 일으킴.
  - Systemic osmolarity 회복 시점에만 VTA DA 반응.
  - LH GABAergic 뉴런이 fluid balance 추적해서 VTA에 전달.
- Drive (SFO 갈증) ≠ reward — drive는 amplifier만.

### Event-driven primary reward (Box 3 Weber 2025)

- 정의: **physiological event** (예: glucose oxidation) 자체가 reward, state 무관.
- Trigger: 결핍 없어도 작동 ("appetition", Sclafani 2018).
- 예: **Sugar, fat**.
  - 만복 후에도 sugar/fat reinforcing (over-consumption 가능).
  - SGLT1 (sugar) / GPR40+GPR120+CD36 (fat) sensors → vagus → nodose → hindbrain → VTA-DA → DS·**aBLA** ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]).
- Drive (AgRP hunger) → primary reward gain modulator만, reward 자체 아님.

### 가설: storage capacity가 architecture 결정
- 저장 가능 (food = fat depot) → event-driven, 만복 무관 reinforce → **비만 진화적 압력**.
- 저장 불가 (water = osmolarity 좁은 범위) → state-driven, 결핍 시만 reinforce → over-drinking 안 일어남.
- 함의: money, social reward 등 storable secondary reinforcer는 food와 회로 공유 가능.

## 회로 정체

| Resource | Sensor | Pathway | DA target |
|---|---|---|---|
| Glucose | Hepatoportal vein, upper intestine SGLT1 | Vagus → nodose → hindbrain | DS, **left aBLA** |
| Fat | Upper intestine PPAR-α, GPR40/120, CD36 | Vagus → nodose → hindbrain | DS, **left aBLA** |
| Water | Systemic osmolarity sensor (?) | LH GABAergic → VTA | VTA |

핵심:
- Sugar/fat **separate but parallel** subpopulations (McDougle 2024).
- Sugar+fat **supra-additive** (DiFeliceantonio 2018).
- Water는 별도 architecture (LH input).
- **Left aBLA가 nutrient (sugar/fat) 학습 hub**, NAc는 cue/effort.

## Drive와의 분리 (Box 3 Weber 2025)

| 측면 | Drive 뉴런 (anticipatory) | Primary reward |
|---|---|---|
| 신호 | Expected future deficit | Actual benefit (state change or event) |
| 예 | AgRP, SFO | VTA DA subsets |
| Cue로 inhibit | 즉시 inhibit (Chen 2015) | Cue로 직접 변화 안 함 |
| Allostatic vs ground-truth | Allostatic prediction | Ground-truth correction |
| RL 역할 | Modulator (gain) | TD error 본체 |

→ 사용자 lab의 [[kim-2024-unified-theoretical-framework-underlying-regulation|NMPU]] 의 **Need (anticipated deficit)** vs **Utility (action-outcome)** 분리와 동일.

## NMPU 매핑 ([[concept-need-motivation-pleasure-utility]])

- **Need** = anticipatory drive (AgRP/SFO) → primary reward의 modulator.
- **Pleasure** = oral proxy reward (taste hedonic).
- **Utility** = primary reward (post-oral)
- **Motivation** = secondary reward + effort (NAc DA dynamics).

## 임상 함의

### 비만의 primary reward 차원
- 현대 음식: sugar+fat 동시 (supra-additive primary reward).
- "Hedonic eating"은 misnomer — 사실 post-oral primary reward 강박일 수 있음 ([[lee-2025-hijacked-brain-modern-obesity-cue|Hijacked Brain]]의 addiction type).

### GLP-1 agonist의 primary reward 영향
- Semaglutide·tirzepatide가 primary reward 직접 약화 vs proxy 약화 — 측정 paradigm 필요 ([[concept-flavor-nutrient-conditioning|FNC]]).

### Bariatric 후 변화
- RYGB 후 sugar primary reward 약화 가능성. EEC redistribute → vagal sensor 변화 ([[de-lartigue-2026-critical-role-gut-brain-signalling|de Lartigue 2026]]).

## Outstanding questions ([[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]])
- Protein, Na, vitamin의 primary reward 신호?
- 호흡, 체온, 성, 사회적 자원의 primary reward?
- Storable secondary reinforcer (money)가 food와 회로 공유?
- Multi-dimensional RPE ([[lee-2024-feature-specific-prediction-error|Lee 2024]])와 multiple primary reward의 관계?
- Primary reward의 cognitive goal 일반화 가능성?

## 관련 페이지
- [[weber-2025-interoceptive-origin-reinforcement-learning]] — 본 개념의 정의 출처.
- [[grove-2022-dopamine-subsystems-track-internal]] — water (state-driven) prototype.
- [[grove-2025-lateralized-pathway-associating-nutrients]] — sugar/fat (event-driven) 회로.
- [[li-2022-gut-brain-circuits-for-fat-preference]] — 지방 event-driven primary reward의 gut-brain 회로·수용체(GPR40/120) (Nature 2022, Zuker).
- [[concept-fat-taste]] — 구강 지방(proxy) vs 장 지방(primary) 감지.
- [[concept-cd36]] · [[concept-free-fatty-acid-receptors]] — 지방 sensor 분자.
- [[concept-flavor-nutrient-conditioning]] — primary reward의 행동 paradigm.
- [[concept-interoception]] — primary reward는 interoceptive.
- [[concept-basolateral-amygdala]] — sugar/fat primary reward target.
- [[concept-dopamine-reward-system]] — DA의 자원별 분리.
- [[concept-need-motivation-pleasure-utility]] — NMPU 매핑.
- [[concept-vagal-afferent-neurons]] — peripheral sensor → vagal pathway.
- [[concept-enteroendocrine-cells]] — chemosensor 분자.
- [[concept-lateral-hypothalamus]] — water reward의 LH input.
- [[concept-arcuate-nucleus]] · [[concept-npy-agrp-neurons]] — drive (anticipatory) 분리.
- [[gershman-2024-explaining-dopamine-prediction-errors-beyond]] — RPE framework 호환.
- [[lee-2024-feature-specific-prediction-error]] — multi-dim RPE 호환.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 임상 type 분류.
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] — NMPU framework.
- [[proposal-oral-fat-taste-pleasure-desire]] — proxy(구강 지방 맛) vs primary(post-oral 영양) reward 분리를 지방에서 인과 검증하는 연구계획서.
- [[dong-2026-reward-prediction-is-encoded-by]] — 보상 예측 vs 보상 수령 활성 구분.
- [[jung-2022-a-forebrain-neural-substrate-for]] — "체온 primary reward?" 질문의 1차 자료: LH^Vgat이 열 보상·열 처벌을 양방향 부호화, LPB 입력이 열 보상 부호화에 필요 (Neuron 2022)
- [[domingos-2013-hypothalamic-melanin-concentrating-hormone]] — **sugar primary reward의 LH(MCH) 경유 후보**(eLife 2013, Friedman lab). MCH 제거 시 sucrose 섭취 중 striatum DA(+118%)와 Trpm5⁻/⁻ 영양 조건화(70–79% → 50%)가 사라진다. 단맛(proxy) 선호는 남는다. 즉 proxy reward와 primary reward를 **MCH 의존성으로 분리**한 사례다. 그러나 MCH 자극만으로는 보상이 아니고(물+광 무선호), 미각 proxy와 함께일 때만 가치를 더한다. 위 회로 정체 표에서 water만 "LH input"인데, sugar에도 LH 경로 후보가 있음을 병기한다(vagal-hindbrain 경로와의 관계는 미검증).
- [[subramanian-2023-hypothalamic-melanin-concentrating-hormone-neurons]] — **appetition(event-driven primary reward)의 중추 증폭기 후보**(Nat Commun 2023, Kanoski lab, rat). LH MCH 뉴런 활동이 섭취 중 올라가 **식사 초기에 최대·종료로 감쇠**하고(R²=0.2005) 그 식사의 **총 칼로리를 예측**하며(bout 내 ΔCa vs 누적 chow R²=0.9299), 화학유전 활성이 식사량(P=0.0277)과 **IG glucose 짝 비칼로리 향미 선호**(P=0.0028)를 키운다. 위키의 appetition 서술(결핍 없이도 작동하는 sugar/fat 신호)에 **"식사 내 시간 구조"** 를 추가한다 — 양성 되먹임은 초기에 몰려 있다.
- [[hutelin-2026-metabolic-and-neural-responses-to]] — 3대영양소·ED를 맞춘 UPF는 insulin↑·carbohydrate oxidation 둔화; 인간에서 carbohydrate oxidation이 post-ingestive 가치 신호 후보라는 상관 근거.
- [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement]] — 칼로리가 맛과 독립적으로 1차 강화자로 작동함을 보인 사례.
