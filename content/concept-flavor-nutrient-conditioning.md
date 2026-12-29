---
title: Flavor-nutrient conditioning (FNC, 향미-영양 조건화)
type: concept
created: 2026-05-01
updated: 2026-11-30
---

> [!takeaway] 연구 방향 관점의 핵심
> Anthony Sclafani 1969–2018의 50년 paradigm — **칼로리 함량이 oral taste보다 식이 선호 결정에 우월**함을 밝힌 행동 패러다임. [[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]] RL framework의 행동적 토대, [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]가 회로 정체 규명 (left aBLA). 사용자 연구 활용:
> 1. **사용자 임상 환자 행동 진단 도구** — "음식 선호가 어떻게 형성되었는가"의 회로별 분류.
> 2. **[[concept-glp-1|GLP-1]]·bariatric 후 식이 변화 측정 paradigm** — FNC 기반.
> 3. **Hijacked brain 5 type 중 'cue/habit'과 'food preference (post-ingestive 학습)' 구분**.

# Flavor-nutrient conditioning (FNC)

## 정의
동물이 **post-ingestive nutrient signal**에 따라 그와 짝 지어진 flavor에 선호를 형성하는 학습. Pavlovian conditioning의 한 형태.

## 핵심 원리 ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]] paradigm)
- 두 flavored solution (예: grape vs lime, 0.2% saccharin + 0.1% Kool-Aid)을 두고:
- **Flavor A**: 마우스가 lick 할 때마다 IG **glucose** 1 μL 주입.
- **Flavor B**: lick 시 IG **water** 1 μL 주입.
- 6일 학습 → 2-bottle test에서 flavor A 선호 ~80%로 상승.

→ Flavor 자체엔 칼로리 없음. **Post-oral nutrient만**이 선호 만듦.

## 핵심 발견들 (Sclafani et al. 50년)

### 1. Sweet taste 불필요·불충분
- Sweet taste-blind 마우스도 sugar로 FNC 형성 (de Araujo 2008).
- Sucralose (비영양 감미료)는 long-term FNC 유지 못함.
- → **Taste ≠ reinforcer**.

### 2. Glucose oxidation이 진짜 reinforcer
- 2DG (glucose antimetabolite, ATP 차단)이 FNC와 DA 방출 동시 차단 (Tellez 2013).
  > ⚠️ 정정(2026-11-30, 원문 재확인): 여기서 말하는 "Tellez 2013"은 위키에 페이지가 있는 [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement|Tellez 2013 *Biol Psychiatry*(지방 intragastric 자가투여)]]가 **아니다**. 그 논문에는 2DG 실험이 없고 당도 다루지 않는다(지방 emulsion 전용, dorsal striatum microdialysis). 같은 lab·같은 해의 **다른 당 대사 논문**을 가리키는 서술이므로, 이 줄의 출처는 아직 위키에 원문이 없는 미확인 항목으로 둔다.
- Mannitol·fructose (SGLT1 비활성)은 FNC 안 됨.
- Galactose·MDG (SGLT1 활성)는 FNC 됨 ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]).
- → **SGLT1 transporter** + **portal vein glucose oxidation**이 핵심 (Zhang 2018).

### 3. Fat의 평행 경로
- Upper intestine PPAR-α → vagus.
- GPR40/120 + CD36 차단으로 fat-FNC 차단.
  > ⚠️ 교차 충돌 메모(2026-11-30, 양측 원문 재확인): 이 "3중 차단"은 [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]의 **약리 동시 차단**이고 지표는 **aBLA 도파민 소실**이다. 반면 [[li-2022-gut-brain-circuits-for-fat-preference|Li 2022]]는 CRISPR로 7가지 조합을 전수 검증해 **CD36는 불요**(단독 P=0.99, CD36 포함 이중 P≥0.96; 48h 지방 선호도 정상 획득), **GPR40/GPR120 이중 결손에서만** 미주 반응(P=5×10⁻⁶)·선호 형성(P=0.81, 즉 비형성)이 무너진다고 보고했다. 3중 차단 결과는 GPR40/120만으로도 설명되므로 **CD36 필요성의 증거가 아니다**. 자세한 대조표는 [[concept-free-fatty-acid-receptors]] 참조.
- Sugar + fat **supra-additive** — calorie 동일 대비 둘 다 있는 음식이 더 강한 reinforcer ([[concept-dopamine-reward-system]] 비만 단서).
- **미각 비의존 gut-brain 지방 선호** ([[li-2022-gut-brain-circuits-for-fat-preference|Li 2022, Zuker]]): TRPM5-KO(지방 맛맹)도 지방 선호 형성; 두 병렬 미주 경로(CCK-의존 VIP generalist·CCK-비의존 TRPA1 fat-only). 장 수용체는 **[[concept-free-fatty-acid-receptors|GPR40/GPR120]] 필수, [[concept-cd36|CD36]] 불요**(CRISPR) — 구강 taste bud CD36([[laugerette-2005-cd36-involvement-in-orosensory-detection|Laugerette 2005]])와 부위별 분리.

#### Li 2022가 추가한 정밀 사실 (2026-11-30 원문 재확인)
- **패러다임**: 1.5% Intralipid vs 3 mM AceK **2-bottle 48h**(초기에는 감미료 선호 → 24h에 거의 지방만, 48h 전환 완료; n=7, **P=1.9×10⁻⁵**). **물·먹이 제한 없이** 수행 — FNC 실험에서 박탈 상태가 결과를 왜곡한다는 저자의 강한 경고가 붙어 있다.
- **칼로리가 원인이 아님을 분리한 설계**: 비교자로 **SGLT1을 켜지 않는 fructose**를 골라(= 후섭취 선호를 만들지 않는 칼로리원) 등칼로리(0.15 kcal/ml, n=7 **P=8×10⁻⁴**) 및 **2배 칼로리**(0.3 kcal/ml, n=7 **P=1×10⁻⁵**) 조건에서도 전원이 지방으로 전환. → **FNC의 강화 신호는 '칼로리량'이 아니라 '수용체로 읽히는 영양소 identity'**.
- **generalist 축의 발견**: 미주 뉴런 1,813개 중 **151개(당·지방·아미노산 공통 = nutrient responder)** 와 **153개(fat-only)** 가 비중첩. **당·아미노산에는 반응하나 지방에는 반응하지 않는 뉴런은 1,884개 중 14개(ganglion당 1개 미만)** → 영양소 identity는 미주 수준에서 **보존되지 않는다**. 저자 표현: 장세포가 켜진 뒤 회로는 "어떤 영양소였는지"를 보존할 필요 없이 **선호를 촉발하기만** 하면 된다.
- **CCK가 generalist 전달자**: devazepide 4 mg/kg로 nutrient responder의 당·지방·아미노산 반응 전부 소실(각 n=37, **P=1×10⁻⁹**), fat-only는 무영향(n=38, **P=0.11**). 글루타메이트 길항(AP3+kynurenic acid)은 무효 → Buchanan 2022의 glutamate 전달 주장과 **직접 대립**(저자는 organoid·전신경 기록·장시간 자극의 방법 한계를 ED Fig. 6b에서 조목조목 반박).
- **인공 영양소 신호만으로 FNC를 만들 수 있다**: VIP 미주 뉴런에 hM3Dq를 넣고 **덜 선호하던 flavour(cherry/grape)에 clozapine을 섞어** 48h 노출하면 **전원이 그 flavour로 선호를 전환**(n=6, **P=9.6×10⁻⁴**; 비발현 대조 n=8, P=0.061). → **미주 generalist 축의 활성 자체가 FNC의 US(무조건 자극)로 충분**. Grove 2025의 "VTA→aBLA 광자극으로 충분"과 **같은 논리를 말초 층위에서** 보여주는 결과.
- **영양소별 해리**: TRPA1 미주 뉴런 침묵 → **지방 FNC만 소실(P=1.1×10⁻³), 당 FNC 보존(P=0.23)**. VIP 침묵 → **둘 다 소실**(지방 P=3×10⁻⁴, 당 P=6×10⁻⁴). 어느 조작에서도 **즉각 매력·총 섭취량·체중은 정상**(ED Fig. 8) → 포만·섭식 일반 결함이 아닌 **학습 선택적 차단**.

### 4. Lever press 안 됨, lick만
- 동물은 IG nutrient 받기 위해 lever press 안 함, **lick** 행동만 한다 (Holman 1969).
- → "Privileged pathway" — flavor와 nutrient 사이 hardwired 연결 시사. 이걸 [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]가 회로 정체로 해명.

### 5. CTA와 분리
- Conditioned **taste aversion** (LiCl pairing)은 VTA-DA 침묵·aBLA 침묵에 영향 없음 ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]).
- → FNC와 CTA는 별도 회로 (BLA의 anterior=appetitive, posterior=aversive).

### 6. FNC의 경계 — flavor가 아예 없을 때 (2026-11-30 추가)
[[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement|Tellez 2013 *Biol Psychiatry*]]는 FNC의 **CS(flavor)를 완전히 제거**한 극단 조건이다. 마우스가 **마른 spout를 핥으면** 위로 지방 emulsion이 주입되고, 구강에는 아무 자극도 없다.
- **학습은 일어나지만 FNC가 아니다**: 획득되는 것은 flavor 선호가 아니라 **반응 타이밍**(펌프 작동 중 핥기는 주입을 만들지 않으므로 무효 핥기가 감소, **F(9,135)=9.0, P<0.001**). 자가주입 칼로리는 세션에 걸쳐 sigmoid로 증가(R²=0.99, 전이점 4세션)하지만 **핥기 총수는 ~150회에서 변동만(R²=0.36)**.
- **대신 비구강 CS가 CS 역할을 대체**: 좌우 두 dry sipper 중 활성 쪽 **공간 선호**를 획득·반전(F(5,30)=4.0, P=0.006), **1초 청각 cue**는 소거 후 재도입만으로 선호를 되살린다(cue-induced reinstatement, 군×세션 F(3,30)=3.52, P=0.02; Cue+/− 군 내 t(5)=3.4, P=0.02). → **FNC의 '향미' 자리는 어떤 감각 양식으로도 채울 수 있다**(hardwired "privileged pathway"가 구강 양식에 한정되지 않는다).
- **칼로리 보상(compensation)의 속도**: emulsion 칼로리 밀도를 낮추면 핥기가 늘어 총 칼로리가 유지되고(총량 F(2,30)=0.25, **P=0.77**), 이 조정이 **세션 시작 6분 내**에 달성된다. 농도는 **세션 간 무작위**로 배정돼 동물이 예측할 수 없다.
- **구강 < 장**: 같은 emulsion을 구강에 방울로 주는 wet lick보다 위내 주입의 **PR break point가 높다**(박탈 F(1,16)=4.75, P=0.04 / 보상 수 기준 F(1,16)=10.5, P=0.005). ⚠️ 경계적 유의이고 전달량이 동등하다는 보장이 없으므로 "구강보다 장이 더 보상적"을 일반 명제로 쓰지 말 것.
- **도파민**: **dorsal(medial) striatum** microdialysis에서 maintenance ~120%(F(1,5)=15.7, P=0.01), extinction 말기 ~90%, reinstatement 회복(F(1,5)=49.7, P=0.001). ⚠️ extinction의 하강은 **주효과가 아니라 시간 상호작용**으로만 유의(주입 효과 P=0.26), N=6. → [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]의 "**striatal DA는 GI nutrient에 반응이 약하고 flavour 학습에 불충분**"과 정면 비교해야 하는 1차 자료다(microdialysis 분 단위 vs GRAB-DA, 자가투여 중 vs 수동 주입, medial dorsal striatum vs DLS).

### 7. 반대 방향의 루프 — 구강 → 뇌 → 장 (2026-11-30 추가)
[[dipatrizio-2011-endocannabinoid-signal-in-the-gut|DiPatrizio 2011]]은 FNC와 **신호 방향이 반대**인 되먹임을 보인다. rat에서 위 cannula로 후섭취 신호를 제거한 **sham feeding**(corn oil 25%, 30분) 조건에서, **구강 지방 자극만으로** 공장(jejunum) **2-AG·anandamide**가 올라가고 이는 **횡격막하 vagotomy로 폐지**된다 — 즉 **미주 원심성(efferent)** 신호다. 십이지장 내 rimonabant는 지방 sham 섭취를 억제(**ED50 ≈ 0.3 mg/kg**)하고 정상 chow 섭취에는 덜 강력.
- FNC 틀에서의 위치: 이 루프는 **학습(선호 형성)이 아니라 진행 중인 식사의 유지·증폭**(cephalic positive feedback)에 해당한다. **후섭취 영양 신호가 제거된 상태에서도 작동**하므로, FNC의 US 경로와 **독립적인 층위**로 병기해야 한다.
- 음성 대조가 중요: 같은 조작에서 **혀·위·회장·간·췌장과 striatum·시상하부·PBN·소뇌의 endocannabinoid는 변하지 않았고**, 포만 지질 **OEA도 불변**(sham 패러다임이 실제로 후섭취 신호를 제거했음의 증거). ⚠️ CB1의 세포 소재(장내 신경 vs 미주 섬유 vs 상피)는 규명되지 않았고, 저자도 하류 매개체를 가설로만 제시한다.

## 회로 정체 ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]] 결정작)

```
Sugar → SGLT1 → vagus → nodose →    
                                  → hindbrain → VTA-DA-CCK → left aBLA D1R
Fat   → GPR40/120 + CD36 → vagus →   
```

- **VTA-DA**: 필요 (silencing → 학습 차단).
- **NAc-DA**: 무관 (silencing → 학습 정상; VTA→NAc 자극 → 학습 안 일어남).
- **aBLA-D1R**: 필요 (silencing → 학습 차단).
- **VTA→aBLA 자극**: 충분 (학습 유발).

## RL framework 안의 FNC ([[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]])

- FNC는 **proxy reward (oral taste) → primary reward (post-oral nutrient)** 학습.
- Flavor가 secondary reward 아님 — primary와 직접 연결.
- 따라서 RL의 standard "TD learning over CS-US"의 변형 — **shaping** 역할에 가까움.
- Credit assignment 문제 (분~시간 지연된 nutrient signal을 lick 행동에 어떻게 부여?) 의 자연 실험.

## Storage 가설 ([[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]])

- **저장 가능 자원** (food = fat 저장): 만복 후에도 reinforcing → over-consumption 진화적 압력 → **비만**.
- **저장 불가 자원** (water): 결핍 시점에만 reinforcing → over-drinking 안 일어남.
- → FNC가 식이 회로에 작동하는 방식과 water reward 회로 ([[grove-2022-dopamine-subsystems-track-internal|Grove 2022]])의 차이를 진화적으로 설명.

## Flavor-toxin avoidance (CTA)와의 분리

| 측면 | FNC | CTA |
|---|---|---|
| Outcome | 영양 → 선호 ↑ | LiCl·toxin → 회피 |
| 학습 시간 | 분 ~ 시간 (slow) | 빠름 (one-trial) |
| 시간 지연 허용 | 짧아야 함 (overlap 필요) | 김 (수 시간 OK) |
| VTA-DA | 필요 | 불필요 |
| BLA 부위 | Anterior | Posterior (Grove 2025) |
| Vagal afferent | 필요 (sugar/fat sensor) | LiCl: AP·NTS 별도 회로 |

## 임상·DTx 응용

### 진단
- 환자의 비만 표현형을 FNC 회로 단위로 분류:
- "**Cue-reactive type**" ([[lee-2025-hijacked-brain-modern-obesity-cue|Hijacked brain]]) — secondary reward 과대.
- "**Postingestive learner type**" — FNC 과대 활성, aBLA-D1R 강화 가설.

### GLP-1 agonist 효과 측정
- Semaglutide·tirzepatide가 FNC를 약화시키는지? (직접 측정 가능 paradigm.)
- DMH GLP-1R cognitive satiation ([[park-2025-glucagon-like-peptide-1-and-hypothalamic]])이 FNC와 어떻게 연결?

### Bariatric 후 변화
- RYGB 후 sweet preference 감소·fat aversion 증가 — FNC 회로 재구성.
- 회로 단위 측정 paradigm 후보.

## 주요 paradigm variant
- **Closed-loop FNC** ([[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]): lick-triggered IG infusion. 자연 행동 가까움.
- **Delayed FNC**: flavor consumption 후 한참 뒤 IG infusion → 학습 안 됨 (overlap 필요, Grove 2025 Extended Fig 9a).
- **Optogenetic FNC**: VTA→aBLA 자극이 nutrient signal 대체 → 학습 충분.

## 관련 페이지
- [[grove-2025-lateralized-pathway-associating-nutrients]] — 회로 정체 규명.
- [[li-2022-gut-brain-circuits-for-fat-preference]] — 미각 비의존 gut-brain 지방 선호·두 병렬 미주 경로 (Nature 2022, Zuker).
- [[concept-fat-taste]] — 구강 지방 감지(proxy) — post-oral과 대비.
- [[concept-cd36]] · [[concept-free-fatty-acid-receptors]] — 지방 sensor(구강 CD36 vs 장 GPR40/120).
- [[aitken-2024-negative-feedback-control-of-hypothalamic]] — 맛(sweet/fat) vs 칼로리 분리; 영양분이 DMH^LepR 맛 응답을 시간에 걸쳐 potentiate (Neuron 2024, Knight lab).
- [[weber-2025-interoceptive-origin-reinforcement-learning]] — RL framework.
- [[concept-basolateral-amygdala]] — aBLA가 학습 hub.
- [[concept-primary-reward-signals]] — FNC가 primary reward의 prototype 행동.
- [[concept-dopamine-reward-system]] — DA의 자원·표적별 분리.
- [[concept-vagal-afferent-neurons]] — sensor → vagus → 회로.
- [[concept-enteroendocrine-cells]] — sugar/fat sensor.
- [[concept-cck]] — fat 회로의 핵심 + VTA-DA-CCK marker.
- [[concept-interoception]] — interoceptive learning prototype.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 임상 type 분류.
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — GLP-1 cognitive satiety와 평행.
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] — NMPU의 Utility 회로.
- [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory]] — gut hormone 종합 (FNC sensor 분자).
- [[proposal-oral-fat-taste-pleasure-desire]] — taste≠reinforcer(sucralose) 논리를 구강 지방에 적용; oral vs post-oral 지방 신호 분리 연구계획서.
- [[woods-1991-the-eating-paradox-how]] — 맛-대사결과 학습(cephalic 조건화)의 이론 배경.
- [[bai-2022-enteroendocrine-cell-types-that-drive]] — 조건화 풍미 선호(CFP)의 세포 기반(Cck·Gcg EEC).
- [[tellez-2016-separate-circuitries-encode-hedonic-nutritional]] — taste-nutrient conditioning에 dorsal D1r 필수.
- [[concept-one-shot-learning]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] — 소수 시행으로 성립하는 식이 학습의 시냅스 규칙 문제. striatum eCB-LTP(짧은 1회) vs NMDA-LTP(반복) 분업은 FNC의 **시행 수 의존성**을 다시 묻게 한다(미검증 가설).
- [[domingos-2013-hypothalamic-melanin-concentrating-hormone]] — **hypothalamus(LH MCH) 경유 FNC 후보**(eLife 2013, Friedman·de Araujo). 단맛을 못 느끼는 **Trpm5⁻/⁻**에서 4일 sucrose/sucralose 교대 조건화 후 sucrose 자리 선호가 대조군 70–79%, **MCH 제거군 50%**(무차별)였다. VTA DA 뉴런 cFos도 감소했다. sucrose 섭취 중 striatum DA(+118%)도 MCH에 의존한다. ⚠️ 이 페이지의 회로 정체(sugar → SGLT1 → vagus → hindbrain → VTA-DA → left aBLA, **NAc-DA 무관**; [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]])에는 LH가 없다. MCH가 vagal 경로의 하류인지(직렬), 별개의 중추 포도당 감지 경로인지(병렬)는 미검증이다. 구강 sucrose vs 위내 주입이라는 패러다임 차이와 함께 병기한다.
- [[subramanian-2023-hypothalamic-melanin-concentrating-hormone-neurons]] — **FNC를 증폭하는 중추 노드로서 LH MCH**(Nat Commun 2023, Kanoski lab, rat). 비칼로리 saccharin+Kool-Aid 향미 두 개를 **매 핥기 IG glucose**와 짝지으면서 한쪽만 MCH 화학유전 활성(DCZ)과 짝지었더니, 그 향미(CS+) 선호가 훈련 후 증가했고(P=0.0028) 변화량이 CS−보다 컸다(P=0.0353) — 세션당 1499 핥기 상한으로 glucose 총량은 동일화. 같은 논문에서 MCH 활동은 **섭취 중 식사 초기에 최대이고 총 칼로리를 예측**(R²=0.9299)해 Sclafani의 **appetition**과 연결된다. ⚠️ 저자들도 효과가 구강 쾌락 증폭인지 식후 영양 처리 증폭인지 구분하지 못한다고 명시하고, **MCH-1R 결손 마우스는 glucose 기반 FNC가 정상**(Sclafani 2016)이라는 반대 증거를 병기한다. [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]의 VTA-DA-CCK→left aBLA 필요 경로 상에서 MCH의 위치는 미지.
- [[hutelin-2026-metabolic-and-neural-responses-to]] — 인간 영양 일치 UPF vs non-UPF 교차 급식에서 식후 carbohydrate oxidation 차이가 food-cue caudate·ventral striatum 반응과 음(−)의 상관(n=29); flavour-nutrient learning 가설의 인간 상관 근거 (Nat Metab 2026).
- [[concept-parabrachial-cgrp-alarm]] — **경계선**: FNC 회로(VAN→hindbrain→VTA-DA-CCK→left aBLA)에 PBN이 명시되지 않고, PBN 병변도 conditioned flavor preference를 보존한다(Reilly 1993). 영양소의 혐오·포만 출력만 PBN을 지난다.
- [[liu-2026-a-learned-oral-signal-drives]] — 갈증판 FNC. 물은 소거, 고장성 식염수는 역방향 강화로 양방향 학습 입증.
- [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement]] — flavor를 제거하고 nutrient만 남긴 극단 조건. 조건화 없이도 칼로리가 도구적 행동을 유지시킨다(위 §6에 정량 정리).
- [[dipatrizio-2011-endocannabinoid-signal-in-the-gut]] — 방향이 반대인 cephalic 되먹임(구강 지방 → 미주 원심성 → 공장 2-AG·anandamide → 국소 CB1 → 지방 섭취 유지). sham feeding으로 후섭취 신호를 제거한 상태에서 성립하므로 FNC의 US 경로와 독립 층위(위 §7).
- ★ [[khorisantono-2026-the-human-hypothalamus-encodes]] — **연합이 깨질 때**를 본 인간 연구. 유제품으로 학습한 질감–지방 관계를 soy·protein·CMC가 위반하면 판단 정확도가 떨어지고(F(6,147) = 5.66), 그 위반량을 시상하부가 부호화.
- [[yang-2024-holistic-inside-and-outside-the]] — 맛(외수용)과 영양분(내수용)의 통합을 "inside/outside" 틀로 정리한 Preview 논평.
