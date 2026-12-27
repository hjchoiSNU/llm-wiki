---
title: "High-fat diet 비만 실험에서 “원인 신경”을 찾는다는 것"
type: concept
created: 2026-12-27
updated: 2026-12-27
aliases: [lean mouse test, 마른 쥐 대조 검정, 마른 쥐 대조, lean control, 원인 신경, DIO 인과 검정, mediator vs modulator, bystander consequence, occlusion test, 식이유발비만 인과추론]
---

> [!takeaway] 연구 방향 관점의 핵심
> 식이유발비만(DIO) 회로 논문을 읽거나 설계할 때 **가장 먼저 물어야 할 한 줄**: "이 조작을 **마른 쥐**에 하면 같은 일이 일어나는가?" 일어난다면 그 회로는 고지방식이가 *만든* 것이 아니라 **원래 있던 손잡이**이고, 비만 쥐에서의 발견은 비만 기전의 발견이 아니다. [[concept-hedonic-devaluation|Hedonic]]·binge 회로는 거의 전부 이 범주에 들어가므로, 자기 실험을 설계할 때 lean control을 **비용 대비 가장 많이 가르는 대조군**으로 먼저 배치한다. 동반 검정은 occlusion(상호작용 항), washout, reversal, pair-feeding 넷.

# High-fat diet 비만 실험에서 “원인 신경”을 찾는다는 것

> 핵심 검정의 이름은 **lean mouse test** (마른 쥐 대조 검정)이다. 이 페이지는 그 검정과, 그것이 속한 인과 판정 틀 전체를 다룬다.

## 한 줄 요약

비만 쥐에서 어떤 뉴런 집단을 조작해 섭식·체중이 바뀌었다는 관찰은, **“식이가 그 회로를 만들었다”** 와 **"원래 있던 회로를 식이가 썼을 뿐이다"** 두 가설로 똑같이 설명된다. 두 가설은 **마른 쥐에서만 서로 다른 예측**을 하므로, lean control이 둘을 가르는 결정적 대조군이다.

## 1. 왜 필요한가 — 질문의 범주 오류

DIO 실험에서 **원인은 단 하나, 실험자가 고지방 사료를 제공한 행위**다. 동물 안에서 일어나는 모든 일 — 간 지질 대사, 장내 미생물, [[concept-arcuate-nucleus|ARC]]의 유전자 발현, [[concept-lateral-hypothalamus|LH]] 뉴런의 흥분성 — 은 정의상 그 원인의 **하류**다. 따라서 "HFD 비만의 **원인 뉴런**을 찾았다"는 문장은 범주 오류이고, 답이 있는 질문은 다음 형태다.

> 고지방 사료 제공이 **<지정된 outcome>**을 일으키는 경로에서, 어떤 변화가 그 효과를 **운반**(mediate)하며, 그 변화를 고정하면 사료의 효과가 **사라지는가**?

![[fig-dio-01-cause-outside-animal.svg]]
*원인은 점선 바깥에 있다. 뇌 안에서 발견된 어떤 변화도 그 자체로는 cause가 아니며, 질문은 “어느 것이 mediator인가”로 바뀌어야 한다.*


### 지위 네 가지

| 지위 | 정의 | 데이터에서의 모습 |
|---|---|---|
| **Cause** | 실험자가 조작한 것 (고지방 사료 제공) | 유일하게 외부에서 설정된 변수 |
| **Consequence (outcome)** | 설명하려는 종착점 (fat gain / hedonic eating / binge) | 측정 대상 |
| **Mediator** | cause와 그 outcome 사이 사슬 **위에** 놓인 변화 | cause·outcome 양쪽과 상관 |
| **Bystander consequence** | cause가 만든 변화지만 outcome으로 가는 화살표가 **없는** 가지 | **cause·outcome 양쪽과 똑같이 상관** |

핵심은 마지막 줄이다. **Mediator와 bystander는 상관 데이터에서 구별되지 않는다.** 이것이 common cause model이 만드는 착시다.

![[fig-dio-02-cause-mediator-bystander.svg]]
*Bystander는 cause와도 outcome과도 완벽하게 상관한다. 상관만으로는 영원히 구분되지 않는다.*


## 2. 왜 bystander가 압도적으로 많은가 — 산술

HFD는 단일 조작처럼 보이지만 실제로는 다중 경로 입력이다. 혈중 지질, 인슐린, leptin, 담즙산, 장내 미생물, 장-미주신경 신호, BBB 투과성, 미세아교세포 활성, 그리고 음식의 맛·질감이 **동시에** 바뀐다. 수용체를 가진 거의 모든 뉴런 집단이 "유의한 변화"를 보인다.

- 변화의 개수: 수천 개 (snRNA-seq 한 번에 DEG 수천 개는 흔하다)
- 특정 outcome 하나로 가는 사슬의 폭: 훨씬 좁다

→ **사전 확률상 관찰된 변화의 압도적 다수는 bystander여야 한다.** 실험이 부실해서가 아니라 구조적으로 그렇다. 그리고 표본을 늘리면 가짜 상관의 통계적 유의성만 강해지므로 **p-value는 이 문제에 아무 정보도 주지 않는다.**

![[fig-dio-03-candidate-explosion.svg]]
*조작이 강할수록 후보 수가 늘고, 각 후보의 상관은 강해지며, mediator일 사전 확률은 낮아진다.*

### 관찰과 개입은 다른 질문이다

관찰은 "X가 이 값인 개체에서 Y는 어떤가"를 묻고, 그 답에는 common cause Z가 X를 통해 들어온 흔적이 섞여 있다. 개입은 "X를 내가 이 값으로 **설정했을 때** Y는 어떤가"를 묻는다. 개입은 Z→X 화살표를 **물리적으로 끊는다** — 통계적 보정이 아니라 그래프 구조의 변경이다. 다만 개입이 증명하는 것은 **X→Y 화살표의 존재**일 뿐, **Z→Y 경로가 X를 통과한다**는 것이 아니다(§7 occlusion).

![[fig-dio-04-observation-vs-intervention.svg]]
*개입은 인과 그래프에서 화살표 하나를 제거하는 조작이다. 이것이 상관 연구와 질적으로 다른 유일한 지점.*


## 3. 검정의 구조

비만 쥐에서 회로 X를 조작했더니 섭식이 바뀌었다 → 두 해석이 동등하다.

1. **식이가 X를 만들었다** — HFD가 새로 만든 상태이고, 조작은 그 손상을 되돌린 것.
2. **X는 원래 있었다** — 식이와 무관하게 존재하던 섭식 조절 기계이고, 조작은 그 손잡이를 돌린 것.

**마른 쥐에서의 예측이 갈린다.**

![[fig-dio-05-lean-mouse-test.svg]]
*비만 쥐에서의 관찰은 두 가설로 똑같이 설명되고, 두 가설은 마른 쥐에서만 서로 다른 예측을 한다.*


| | 마른 쥐에서 효과 **없음** | 마른 쥐에서 효과 **있음** |
|---|---|---|
| **비만 쥐에서 효과 있음** | 식이가 만든 상태일 수 있다 → 다음 검정으로 | **원래 있던 손잡이** → 비만 기전 주장 불가 |
| **비만 쥐에서 효과 없음** | 섭식 조절과 무관한 회로 | 상태 의존적 **역전**(드묾, 흥미로운 결과) |

오른쪽 위 칸이 DIO 회로 논문에서 가장 자주 나오는 결과이며, 가장 자주 과대해석되는 칸이다.

## 4. Hedonic eating과 binge eating에 특히 치명적인 이유

이 논증이 섭식 분야에서 특히 강한 이유는, **기호성 섭취를 구동하는 회로가 원래부터 그 일을 하도록 존재하는 기계**이기 때문이다.

- 마른 쥐에게 sucrose·지방 유화액을 주면 필요 이상으로 먹는다 ([[tellez-2016-separate-circuitries-encode-hedonic-nutritional|Tellez 2016]]의 hedonic/nutritional 분리 회로 자체가 lean 쥐에서 정의되었다).
- 마른 쥐에서 [[concept-dopamine-reward-system|보상 회로]]나 [[concept-hedonic-hotspot|hedonic hotspot]]을 자극하면 배부른 상태에서도 먹는다.
- 마른 쥐에서 그 회로를 억제하면 기호성 음식 섭취만 선택적으로 줄어든다.

→ 비만 쥐에서 같은 회로를 조작해 같은 결과를 얻는 것은 **새로운 인과 정보를 거의 주지 않는다.** HFD가 제공한 것은 회로가 아니라 **그 회로가 작동할 재료(기호성 높은 음식)의 무제한 공급**이다.

![[fig-dio-06-same-circuit-both-states.svg]]
*같은 손잡이가 두 상태에서 같은 결과를 낸다. HFD가 만든 것은 회로가 아니라 그 회로를 쓸 기회다.*


### Binge eating은 뇌 상태가 아니라 프로토콜의 속성

Binge는 **접근 패턴**이 만드는 현상이지 비만 상태가 만드는 현상이 아니다.

| 프로토콜 | Binge 유사 섭취 | 체중 |
|---|---|---|
| Continuous HFD | **감소** (늘 먹을 수 있으면 폭식할 이유가 없다) | 증가 |
| Intermittent access, **마른 쥐** | 출현 | 정상 |
| Restriction → refeeding | 출현 | 정상~저하 |
| 초기 역경 스트레스 모델 | 출현 ([[shin-2023-early-adversity-promotes-binge-like-eating|Shin 2023]]) | 비만 불필요 |

따라서 "비만 쥐에서 binge 관련 뉴런을 찾았다"는 설계는 **두 번 어긋난다**. ① binge를 만든 것은 비만이 아니라 급여 스케줄이고, ② 그 뉴런은 마른 쥐에 간헐 급여만 해도 똑같이 드러난다.

![[fig-dio-07-binge-follows-protocol.svg]]
*Binge를 결정하는 변수는 체지방이 아니라 접근 스케줄이다. 가운데 줄은 마른 쥐에서 성립한다.*


## 5. Outcome을 먼저 지정하라

**Mediator 지위는 뇌 영역의 속성이 아니라 (cause, outcome) 쌍에 대한 속성이다.** 같은 영역이 한 outcome에는 mediator, 다른 outcome에는 bystander일 수 있다.

| Outcome | 사슬 | 흔한 혼동 |
|---|---|---|
| **Fat gain** | 에너지 수지 ([[concept-lh-gabaergic-neurons|LH^Vgat]], ARC 등 homeostatic 축) | 기호성 섭취 감소를 fat gain 매개로 보고 |
| **Hedonic eating** | 보상 가소성 (striatal DA, [[concept-appetitive-consummatory-phases|appetitive phase]]) | 표준 사료 섭취 불변을 "특이성"으로 보고 |
| **Binge eating** | 간헐성·제한 (continuous HFD로는 오히려 ↓) | 비만 모델에서 찾으려 함 |

세 사슬을 하나의 mediator 후보군으로 묶는 순간 논리가 무너진다.

![[fig-dio-08-three-outcomes.svg]]
*세 outcome은 서로 다른 사슬을 가지며, binge는 continuous HFD로 오히려 억제된다.*


## 6. 실행 설계 — lean control을 제대로 놓는 법

1. **같은 조작을 같은 강도로.** 동일 바이러스·역가·좌표·발현 기간. lean 군에서 효과가 없을 때 "조작이 약했다"는 변명이 나오지 않도록 발현량을 정량한다.
2. **마른 쥐에게도 기호성 음식 접근을 준다.** ⚠️ 가장 흔한 설계 실수. chow만 주고 "lean에서 효과 없음"을 보고하면 그것은 특이성이 아니라 **바닥 효과**다. Chow는 애초에 과식을 유발하지 않으므로 브레이크를 풀어도 변할 것이 없다. Sucrose solution·Ensure·지방 유화액 같은 palatable probe를 lean 군에 반드시 포함한다.
3. **같은 outcome을 같은 방식으로 측정한다.** lick 수, 세션 섭취량, 체중 궤적을 두 군에서 동일 프로토콜로.
4. **체중을 맞춘 비교도 고려한다.** 비만 쥐와 lean 쥐는 기저 섭취량·활동량이 다르므로, 효과 크기 비교 시 baseline 정규화를 명시한다.
5. **2×2로 보고한다.** 주효과만 보고하지 말고 **virus × diet 상호작용**을 보고한다 (§7).

## 7. 동반 검정 네 가지

Lean mouse test를 통과해도(=마른 쥐에서 효과 없음) 매개가 증명된 것은 아니다. 다음 넷이 남는다.

### Occlusion — 상호작용 항이 전부다

조작 변수를 고정했을 때 식이 효과가 **완전히 소실**되어야 한다.

| | Mediator라면 | Modulator(병렬 브레이크)라면 |
|---|---|---|
| 2×2 패턴 | 조작군에서 선이 **평평해짐** | 두 선이 **평행하게** 내려감 |
| 통계 | 강한 virus × diet **상호작용** | 두 **주효과**가 독립적으로 가산 |
| diet 주효과 | 소실 | **그대로 유지** |

"조작군의 비만이 덜했다"는 문장만으로는 이 둘이 구분되지 않는다. **주효과의 유의성이 아니라 상호작용과 식이 효과의 소실 여부를 보고해야 한다.**

![[fig-dio-09-occlusive-vs-additive.svg]]
*왼쪽만이 매개의 서명이다. 오른쪽은 사슬 옆에서 이득을 조절하는 병렬 브레이크의 서명.*


### Washout — 원인을 끊었을 때 무엇이 함께 사라지는가

HFD를 중단하면 쥐는 다시 정상적으로 먹고 lean으로 돌아간다. cause가 제거되고 outcome도 사라졌으므로 **mediator도 반드시 함께 사라져야 한다** — 상관 검정이 아니라 논리적 필연이다.

- 신경 변화가 체중 정상화 **후에도 남아** 있으면 → 유지 기전이 아니며, 생성 기전이라는 주장도 크게 약해진다.
- 아직 비만인 시점에 신경 변화가 **먼저** 정상화되면 → 그 변화 없이도 비만이 유지된다는 뜻.
- **재노출**: washout 후 신경 변화는 남았는데 HFD 재급여 시 비만이 더 빨리 오지 않으면, 남은 변화는 기능적으로 비어 있는 흔적.

![[fig-dio-10-washout.svg]]
*회복 시간상수가 어긋나는 순간 mediator 가설은 관찰 하나로 반증된다.*


### Reversal — 예방과 치료를 혼동하지 말 것

대부분의 DIO 회로 논문은 바이러스를 **식이 시작 전**에 주입한다. 이것은 **예방(prevention)** 실험이며, 이미 형성된 변화를 되돌렸을 때 비만이 풀리는지는 전혀 검증하지 않는다. "유지 기전"을 주장하려면 비만 확립 **후** 조작이 필요하다.

### Pair-feeding — 섭취량의 결과인가 지방 성분의 효과인가

HFD 군을 칼로리 일치시켰을 때 신경 변화가 사라지면 그것은 **섭취량(또는 비만 상태)의 결과**이지 지방 성분의 직접 효과가 아니다. Hedonic 경로와 fat gain 경로를 분리하는 데도 필수.

## 8. 읽을 때의 체크리스트

| 검정 | 질문 | 통과하지 못하면 |
|---|---|---|
| **Lean mouse test** | 마른 쥐에서도 같은 효과인가 | 식이가 만든 것이 아니라 원래 있던 손잡이 |
| 시간적 선행 | 신경 변화가 outcome보다 먼저인가 | 결과이거나 단순 지표(readout) |
| Sufficiency | 식이 없이 그 변화만으로 outcome이 재현되는가 | 매개가 아니라 조건부 gain 조절 |
| Occlusion | 변수를 고정하면 식이 효과가 소실되는가 | 사슬 위가 아니라 평행 브레이크 |
| Washout | 중단 시 체중과 신경 변화가 함께 회복하는가 | 유지 기전 아님 |
| Reversal | 이미 비만한 개체에서 복원하면 풀리는가 | 예방 효과일 뿐 |
| Pair-feeding | 칼로리를 맞추면 변화가 사라지는가 | 섭취량의 결과 |
| Outcome 지정 | fat gain인가 hedonic인가 binge인가 | 세 사슬을 뒤섞은 주장 |
| 성별·계통 | 암컷에서도 성립하는가 | 일반 DIO 기전 주장 불가 |

## 9. 흔한 함정 다섯

1. **"Chow에서 효과 없음 = diet-specific mediation"** — 아니다. 바닥 효과와 구분되지 않는다 (§6-2).
2. **"과발현으로 비만이 예방됨 = 복원"** — 과발현은 보통 기저선 **위로** 올린다. 사슬 밖 평행 브레이크를 세게 밟아도 outcome은 막힌다. 필요한 것은 "chow 수준에 **고정**"이다.
3. **Naive 동물에서의 효과를 부수 결과로 취급** — 손상 없는 동물에서도 같은 방향으로 작동하는 조작은 그 손상이 사슬 위에 있다는 증거가 **되지 못한다**. 오히려 modulator의 서명이다.
4. **수천 개 DEG에서 고른 유전자를 "핵심"이라 부름** — 선택의 자유도를 보고하지 않으면 거의 항상 "조작하면 섭식이 바뀌는" 유전자를 찾게 된다. snRNA-seq 생물학적 반복 수(군당 n)를 반드시 확인한다.
5. **4주차 단면으로 1주차 현상을 설명** — 과식이 1주차부터 시작했는데 분자·전기생리 측정이 4주차뿐이라면 시간적 선행이 입증되지 않았다.

## 10. 적용 사례 — [[jiang-2025-high-fat-diet-disrupts-a-septal|Jiang 2025]]

위키 안의 교과서적 사례. 4주 HFD가 [[concept-lateral-septum|LS]]^GABA의 `Hcn1`·`Gad2`를 내리고, 둘 중 하나를 과발현하면 HFD 비만이 예방된다는 보고다. 체크리스트를 적용하면 결과가 갈린다.

| 검정 | 결과 |
|---|---|
| X→Y 손잡이 | ✅ knockdown·과발현 모두 섭취를 움직임 |
| **Sufficiency** | ❌ `Hcn1`을 HFD 수준보다 **더 낮게** 내려도 chow 군은 섭취·체중 불변 |
| **Occlusion** | ❌ `Hcn1`을 높게 고정해도 체중의 **식이 주효과가 그대로**(diet F₁,₁₆ = 48.9 vs virus F₁,₁₆ = 4.8) — 가산형 |
| 시간적 선행 | ❌ 과식은 1주차부터, 측정은 4주차 단면 |
| **이력 의존성** | ⚠️ HFD 경험 없는 naive 쥐에서도 과발현이 sucrose·Ensure 섭취를 줄임 |
| Washout·Reversal | ❌ 미시행 (바이러스는 식이 3주 전 주입 = 예방 설계) |

⚠️ 결정적으로 **chow 군에 palatable probe를 주지 않은 채** "chow 무효"를 특이성으로 읽었다(§6-2의 바닥 효과). 저자들도 Discussion에서 효과가 기호성 음식에 한정됨을 인정한다. → 데이터가 지지하는 결론은 "기호성 섭취의 손잡이"이고, 제목의 "promote obesity"는 과잉 라벨이다. 자세한 수치와 위키 내 충돌(chow 조건에서 [[lu-2024-dorsolateral-septum-glp-1r-neurons|Lu 2024]]·[[azevedo-2020-a-limbic-circuit-selectively-links|Azevedo 2020]]과 어긋남)은 논문 페이지 참조.

## 관련 페이지

- [[jiang-2025-high-fat-diet-disrupts-a-septal]] — ★ 이 틀의 적용 사례 (§10). 역으로 그 논문의 인과 주장을 판정하는 기준이 이 페이지.
- [[rossi-2019-obesity-remodels-activity-and]] — "비만이 브레이크를 리모델링한다" 계열의 선례. 저자들이 **식단 되돌림 시 회복 여부를 미해결로 남겼다** = washout 검정의 빈칸.
- [[concept-weight-regain-defended-adiposity]] — washout·reversal 결과가 직접 답하는 질문.
- [[concept-hedonic-devaluation]] — hedonic 축 outcome 정의. 이 검정에서 "어떤 outcome인가"를 지정할 때 기준.
- [[concept-hedonic-hotspot]] — 마른 쥐에서 정의된 쾌락 회로. lean에서 이미 완비되어 있다는 §4 논증의 근거.
- [[concept-dopamine-reward-system]] — 기호성 섭취 손잡이의 대표. 비만 쥐에서의 변화가 bystander일 수 있는 전형 사례.
- [[tellez-2016-separate-circuitries-encode-hedonic-nutritional]] — hedonic과 nutritional 회로 분리. outcome 지정의 필요성을 보여주는 실험적 선례.
- [[shin-2023-early-adversity-promotes-binge-like-eating]] — binge가 비만 없이 성립함을 보여주는 예 (§4).
- [[concept-appetitive-consummatory-phases]] — outcome을 phase 수준에서 더 쪼갤 때의 틀.
- [[concept-lateral-hypothalamus]] · [[concept-lh-gabaergic-neurons]] · [[concept-arcuate-nucleus]] — DIO 연구에서 가장 자주 "원인 회로"로 지목되는 노드들. 각각에 이 체크리스트를 적용할 것.
- [[concept-chemogenetics-dreadd]] — 개입 도구. 개입은 common cause 화살표를 끊지만, 그것만으로 매개를 증명하지 못한다 (§7).
- [[concept-monosynaptic-rabies-tracing]] — 해부학적 연결 ≠ 기능적 매개라는 같은 계열의 함정 정리.
