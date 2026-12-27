---
title: "High-fat diet disrupts a septal control on feeding to promote obesity in male mice (Jiang 2025, Nat Commun)"
type: paper
created: 2026-12-27
updated: 2026-12-27
source: "raw/jiang-2025-high-fat-diet-disrupts-a-septal.pdf"
authors: [Shaolei Jiang, Shishi Lai, Haiyang Jing, Xiaocong Wu, Fengling Li, Bo Chen, Jin Bao, Liping Wang, Gaowei Chen, Yingjie Zhu]
year: 2025
journal: "Nat Commun (2026) 17:1248; doi:10.1038/s41467-025-68010-x (online 2025-12-27; accepted 2025-12-15). Data: GSA CRA020474. Code: github.com/ZhuLab-SZ/Jiang_et_al_2025"
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-lateral-septum|LS]] hub에 **“HFD가 이 구조를 어떻게 바꾸는가”** 라는 축이 처음으로 들어온다. snRNA-seq + slice ephys + miniscope를 한 논문에 쌓아, 4주 HFD가 LS^GABA에서 `Hcn1`·`Gad2`를 내리고 흥분성과 LS→LH/TN 억제 출력을 함께 약화시킴을 보였다. [[rossi-2019-obesity-remodels-activity-and|Rossi 2019]]의 "비만은 엔진이 아니라 **브레이크**를 망가뜨린다"를 LHA^Vglut2에서 **LS^GABA로 한 층 상류로 옮긴 판**으로 읽으면 가장 쓸모가 있다.
> ⚠️ 다만 **제목 수준의 인과 주장("promote obesity")은 논문 내부 데이터가 지지하지 않는다.** Hcn1을 HFD 수준보다 더 낮춰도 chow에서는 비만이 생기지 않고(sufficiency 실패), Hcn1을 높게 고정해도 식이 주효과가 그대로 남는다(occlusion 실패). 이 논문은 [[concept-lean-mouse-test]]의 **교과서적 사례**로 읽는 것이 정확하다 — 발견된 것은 **기호성 섭취를 조절하는 실제 손잡이**이고, 그 손잡이를 HFD가 돌렸다는 증거는 아니다.
> 사용자 lab에 직접 쓸 수 있는 지점 셋: ① LS^Gad2→LH 억제 축이 [[lu-2024-dorsolateral-septum-glp-1r-neurons|Lu 2024]]·[[azevedo-2020-a-limbic-circuit-selectively-links|Azevedo 2020]]과 **chow 조건에서 정면 충돌**한다(아래 §6), ② Rossi 2019이 미해결로 남긴 "식단을 되돌리면 브레이크가 회복되는가"를 이 논문도 **또 비워 뒀다** — washout 설계의 빈칸이 두 논문에 걸쳐 남아 있다, ③ 공개 데이터(GSA CRA020474)로 LS^Gad2 아형별 HFD DEG 재분석이 가능하다.

# High-fat diet disrupts a septal control on feeding to promote obesity in male mice (Jiang 2025)

## 한 줄 요약

수컷 마우스 4주 고지방식이(60% fat)는 [[concept-lateral-septum|LS]]의 GABA 뉴런(LS^GABA)에서 `Hcn1`을 내려 고유 흥분성을 떨어뜨리고 `Gad2`를 내려 GABA 합성을 줄이며, 그 결과 LS→LH·TN 억제 출력이 약해진다. `Hcn1` 또는 `Gad2` 과발현은 HFD 과식과 비만을 막는다.

## 1. 설계

| 항목 | 내용 |
|---|---|
| 동물 | **수컷** C57BL/6J, Gad2-Cre. 총 338마리 |
| 식이 | HFD 60% fat / 15% protein / 25% carb vs chow 9% fat. **4주**, ad libitum |
| 핵심 조작 시점 | ⚠️ 바이러스 주입 → **3주 발현 → 그 다음** 식이 시작. 즉 모든 인과 실험이 **예방(prevention)** 설계 |
| 측정 | snRNA-seq(septal area), whole-cell patch(LS^Gad2), GRIN+miniscope GCaMP6s, ChR2 회로 ephys, qPCR, LC-MS(GABA), western |
| 섭취 측정 | 암기 초반 8–10 pm, 개별 사육 ≥3일. 체중은 군사육(3–5마리/케이지) |
| 기호성 probe | standard liquid food · 15% sucrose · 25% Ensure (lickometer) |

## 2. 전사체 — LS^GABA가 가장 크게 바뀐다

- 섭취량은 **1주차부터** 유의하게 높고, 체중 분리는 **3주차**에 유의(Fig. 1a).
- snRNA-seq: chow 15,543 핵 / HFD 19,432 핵, 9개 세포 클러스터. ⚠️ **생물학적 반복은 군당 n=2**.
- DEG는 **GABA 뉴런에 압도적**으로 몰렸다: **2,438 down / 355 up**(Fig. 1g).
- 인간 비만 유전자 세트(DisGeNET·MSigDB) signature score도 GABA 클러스터가 최고(F(8,34966)=24191, p<0.001).
- GO: synapse structure, neurotransmitter transport·secretion, synaptic plasticity, membrane potential. 네트워크 46개 유전자에 `Hcn1`·`Npas4`·`Grik2`·`Gabrg2` 포함.
- KEGG: down = 포도당 대사 경로, up = 지질 대사 경로.

## 3. 생체 내 활성 — 흥분성 반응만 무뎌진다

Gad2-Cre + GCaMP6s + GRIN lens, 자유행동 miniscope.

- 섭취 시 LS^GABA는 **excitatory / inhibitory / no-response** 세 프로파일로 갈린다. chow 선택 14.1%(exc 7.2 / inh 6.9), HFD 선택 20.1%(exc 11.9 / inh 8.2), 양쪽 13.2%(exc 8.7 / inh 4.5).
- SVM 집단 디코딩이 shuffle보다 유의 → 집단 활성이 **음식 정체(기호성·열량)를 부호화**.
- Day 1 vs Day 30: chow 군은 변화 없음. **HFD 군만 activated 뉴런의 peak 진폭이 감소**(p<0.001), inhibited 뉴런은 불변(p=0.75). 활성화/억제 뉴런의 **비율 자체는 불변**.

→ 비특이적 전반 손상이 아니라 **흥분성 응답의 선택적 감쇠**. 저자 해석: 섭식을 억누르는 LS^GABA의 활성화가 둔해진다.

## 4. 시냅스·내재 흥분성 — 입력과 출력이 함께 약해진다

| 측정 | HFD 변화 |
|---|---|
| sEPSC 진폭·빈도 | 둘 다 **↓** (p<0.001) |
| 전기자극 EPSC **PPR** | **↑** (p<0.001) → 흥분성 입력의 **방출확률 저하** |
| sIPSC | 빈도만 소폭 ↓ (p<0.05), 진폭 불변 |
| 자발 활동전위 빈도 | **↓** (p<0.05) |
| Input–output(step current) | 전 구간 **↓** |
| RMP · 입력저항 | **불변** (p=0.77 / p=0.74) |

RMP·Rin이 그대로인데 발화만 떨어진다 → 이온 통로 수준의 변화를 시사. LSd·LSi·LSv 하위영역 전반에서 일관.

## 5. Hcn1과 Gad2 — 두 축

### Hcn1 (흥분성 축)

- Hyperpolarizing step의 **voltage sag**(HCN 전류 지표)이 감소: −160 pA에서 sag > peak의 10%인 세포가 **chow 10/12 → HFD 3/12**. ZD7288(20 µM)로 완전 차단되어 HCN임을 확인.
- `Hcn1–4` 중 septal 뉴런에서 **`Hcn1`이 압도적으로 농축**. HFD에서 `Hcn1` 발현량 ↓(발현 **세포 비율**은 불변), 단백 면역형광도 LS^GABA에서만 ↓(medial septum은 불변).
- **shHcn1 knockdown**: sag·발화 ↓. liquid food 시험에서 standard는 불변(p=0.78), **sucrose·Ensure 섭취는 증가**(둘 다 p<0.001). HFD 군에서 섭취·체중 증가 **악화**, **chow 군에서는 무효**.
- **Hcn1 과발현**: sag·흥분성 ↑. standard 불변(p=0.94), **sucrose·Ensure 섭취 감소**(둘 다 p<0.001). HFD 비만 **예방**(체중이 chow 수준), chow에서는 무효.

### Gad2 (출력 축)

- `Gad2` snRNA-seq ↓ → qPCR 검증(p<0.01) → **LC-MS로 LS 조직 GABA 실제 감소**(p<0.05).
- SynaptoTag 추적: LS^GABA → **POA · TN · LH · SUM · VTA**. LH의 시냅스후 표적 후보는 [[concept-orexin-neurons|ORX]]·MCH·NTS 뉴런, TN은 SST 뉴런.
- ChR2로 LS^Gad2 축삭 자극 → LH·TN에서 **light-evoked IPSC 진폭 감소**, **PPR 증가**(둘 다 p<0.001) = **시냅스 전** 방출확률 저하.
- **TeNT로 LS^GABA 전달 차단**: HFD에서 섭취·체중 **증가**(p<0.001), **chow에서는 무효**.
- **Gad2 과발현**: western·GABA 증가. standard 불변(p=0.94), sucrose·Ensure **감소**(p<0.001). HFD 섭취↓·비만 예방, chow 무효. Supplementary Fig. 10b–g에서 **운동량·불안 행동은 불변**.

## 6. ⚠️ 해석 유보 — mediator인가 modulator인가

저자의 사슬은 `HFD → Hcn1·Gad2 ↓ → LS 브레이크 약화 → 과식 → 비만`이다. 그러나 **논문 내부 데이터가 이 사슬을 지지하지 않는다.** 판정 기준은 [[concept-lean-mouse-test]] 참조.

| 검정 | 이 논문의 결과 | 판정 |
|---|---|---|
| **시간적 선행** | 과식은 **1주차**부터, 분자·ephys 측정은 **4주차 단면**뿐 | ❌ 미충족 |
| **X→Y 손잡이** | knockdown·과발현 모두 섭취를 움직임 | ✅ 충족 |
| **Sufficiency** | shHcn1이 `Hcn1`을 HFD 수준(~0.6)보다 **더 낮게(~0.5)** 내리는데(Fig. 5m) **chow 군은 섭취·체중 모두 대조군과 차이 없음**(Fig. 5l) | ❌ **실패** |
| **Occlusion** | clamp 자체는 성립(Fig. 5m·6m·8j에서 virus 군은 Chow vs HFD가 ns). 그런데 Hcn1을 높게 고정해도 **체중의 식이 주효과가 거대하게 남음**(diet F₁,₁₆ = 48.9, p < 0.001 vs virus F₁,₁₆ = 4.8, p < 0.05). Gad2도 동일(virus F₁,₂₈ = 10.1 / diet F₁,₂₈ = 10.5, 둘 다 유의) | ❌ **실패 — 가산형** |
| **LS 출력 완전 차단** | TeNT로 LS^GABA 출력을 통째로 끊어도 **chow에서는 비만이 생기지 않음** | ❌ 브레이크 제거만으로 불충분 |
| **이력 의존성** | 과발현이 **HFD 경험 없는 naive 쥐에서도** sucrose·Ensure 섭취를 줄임 | ⚠️ **modulator의 서명** |
| **Washout / Reversal** | 전부 미시행. 바이러스는 식이 **3주 전** 주입 = 예방 설계 | ❌ 미검증 |
| **Outcome 특이성** | 효과가 전부 기호성(HFD·sucrose·Ensure)에 한정, 표준 사료는 불변. pair-feeding 없음 | ⚠️ hedonic/fat gain 미분리 |
| **성별** | 수컷 전용. 저자도 암컷 저항성을 한계로 명시 | ⚠️ 일반화 불가 |

**저자들 자신이 Discussion에서 hedonic 한정을 인정한다** — 조작 효과가 "palatable foods, such as the HFD, sucrose and Ensure, but not the standard chow"에 선택적이며, chow 섭취는 [[concept-arcuate-nucleus|ARC]] 같은 시상하부 회로가 지배하기 때문이라고 적는다. 즉 데이터가 지지하는 결론은 **“LS^GABA의 Hcn1·Gad2는 기호성 섭취를 조절하는 손잡이다”** 이고, 제목의 "promote obesity"는 그 손잡이를 통과한 칼로리의 downstream 귀결이다.

> [!warning] 한 줄로 쓰면
> 사슬 **위의 고리**가 아니라 사슬 **옆에서 이득을 조절하는 병렬 브레이크**의 서명이다. Chow에서 효과가 없다는 것은 특이성이 아니라 **바닥 효과**와 구분되지 않는다 — chow는 애초에 과식을 유발하지 않으므로 브레이크를 풀어도 변할 것이 없다.

## 7. 위키 내 충돌·대조

### ⚠️ chow 조건에서 LS 조작의 효과 — 3편이 어긋난다

| 논문 | 진입 | 조작 | 표준 식이에서의 효과 |
|---|---|---|---|
| [[azevedo-2020-a-limbic-circuit-selectively-links\|Azevedo 2020]] | LS^Nts | 세포체 **활성화** | 섭식 **↓** (효과 있음) |
| [[lu-2024-dorsolateral-septum-glp-1r-neurons\|Lu 2024]] | dLS^GLP-1R | 투사 **억제** | 섭취 **↑** (암기·명기·금식 재급식 전부) |
| **Jiang 2025** | LS^Gad2 (범 GABA) | TeNT **완전 차단** | **무효** |

가장 넓은 조작(범 GABA 출력 전면 차단)이 가장 작은 효과를 낸다는 역설. 가능한 설명은 (a) Gad2-Cre가 포괄하는 집단 안에서 섭식 촉진·억제 아형이 상쇄, (b) Jiang의 chow 섭취 측정이 암기 초반 2시간 창이라 민감도가 낮음, (c) Lu 2024이 보고한 dLS 내 **collateral 억제**로 광범위 차단의 순효과가 상쇄. 원문·위키 어디에도 직접 비교 데이터는 **없다**.

### Rossi 2019과의 짝 — 어느 브레이크인가

[[rossi-2019-obesity-remodels-activity-and|Rossi 2019]]는 같은 논리 구조를 **LHA^Vglut2**에서 보였다(전사체 최대 변화 + 흥분성·반응 감쇠 + 인간 BMI GWAS 수렴). Jiang 2025은 같은 서사를 그 **상류인 LS^GABA**에 놓는다. 두 논문을 겹치면 `LS^GABA → LH`라는 하나의 억제 축의 양 끝이 모두 "HFD로 둔해진다"가 되는데, **둘이 같은 사건의 두 측면인지 독립 사건인지는 미검증**이다.

더 중요한 공통점: **Rossi 2019이 미해결로 남긴 "식단을 되돌리면 브레이크가 회복되는가"를 Jiang 2025도 묻지 않았다.** [[concept-weight-regain-defended-adiposity|체중 재증가]] 질문과 직결되는 이 빈칸이 두 논문에 걸쳐 그대로 남아 있다.

### LS hub 좌표계와의 관계

[[concept-lateral-septum]]의 세 좌표계(`Crhr2` / `Pdyn` / `Nts`)와 달리 이 논문은 **`Gad2` = 범 GABA**로 진입한다. 따라서 Jiang의 "LS^GABA"는 기존 세 집단을 **모두 포함하는 상위 집합**이며, 아형 해상도가 없다. 공개 snRNA-seq(GSA CRA020474)에서 `Hcn1`·`Gad2` 변화가 어느 아형에 몰려 있는지를 재분석하는 것이 가장 자연스러운 후속이다.

## 8. 한계

1. **인과 설계가 전부 예방**이고 reversal·washout이 없다 (§6).
2. snRNA-seq **생물학적 반복 n=2/군**. 2,438개 DEG는 핵 단위 pseudo-replication으로 부풀려졌을 수 있다. `Hcn1`·`Gad2`는 이 목록에서 선택되었으므로 선택의 자유도가 크다.
3. **수컷 전용**.
4. `Gad2` 아형 해상도 없음 (§7).
5. 체중은 군사육 상태에서 측정 — 케이지 효과 통제 불명.
6. TN(tuberal nucleus) 축은 해부·ephys만 있고 **행동 인과 실험이 없다**. LH 축만 TeNT로 검증.

## 9. 사용자 연구에 쓸 지점

- **Lean control 설계의 실례.** 이 논문은 chow 군에 palatable probe를 주지 않은 채 "chow 무효"를 특이성으로 읽었다. 자기 실험에서는 마른 쥐 군에도 sucrose·Ensure를 반드시 포함할 것 → [[concept-lean-mouse-test]] §6.
- **2×2 보고 방식.** virus × diet **상호작용**과 식이 주효과의 소실 여부를 보고하면 이 논문이 빠진 함정을 피할 수 있다.
- **빈칸 두 개가 그대로 열려 있다**: (a) HFD 중단 후 체중 회복과 LS 변화 회복의 시간상수 비교, (b) 이미 비만한 개체에서 `Hcn1`/`Gad2` 복원. 둘 다 바이러스 주입 시점만 바꾸면 되는 저비용 실험이다.
- **공개 데이터 재분석**: GSA CRA020474 + github ZhuLab-SZ/Jiang_et_al_2025.

## 관련 페이지

- [[concept-lateral-septum]] — 이 논문이 들어가는 hub. `Gad2` = 범 GABA라는 **네 번째 좌표계**로 추가.
- [[concept-lean-mouse-test]] — ★ 이 논문의 인과 주장을 판정하는 틀. 역으로 이 논문은 그 틀의 교과서적 사례.
- [[rossi-2019-obesity-remodels-activity-and]] — 같은 논리를 LHA^Vglut2에서 보인 선례. "브레이크 리모델링" 서사의 짝이자, washout 빈칸을 공유.
- [[lu-2024-dorsolateral-septum-glp-1r-neurons]] · [[azevedo-2020-a-limbic-circuit-selectively-links]] — ⚠️ chow 조건 효과에서 정면 충돌 (§7).
- [[concept-lh-gabaergic-neurons]] · [[concept-lateral-hypothalamus]] — LS^Gad2의 하류 표적.
- [[concept-orexin-neurons]] — LH 내 시냅스후 표적 후보 중 하나.
- [[concept-arcuate-nucleus]] — 저자들이 "chow 섭취는 이쪽이 지배한다"고 명시적으로 귀속한 축.
- [[concept-hedonic-devaluation]] — 효과가 기호성에 한정된다는 점의 개념 축.
- [[concept-weight-regain-defended-adiposity]] — washout·reversal 빈칸이 직결되는 질문.
- [[concept-chemogenetics-dreadd]] — 개입 도구 일반론. 개입이 매개를 증명하지 못하는 이유는 [[concept-lean-mouse-test]] §7.
