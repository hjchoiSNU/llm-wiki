---
title: NPY/AgRP neurons
type: concept
created: 2026-04-29
updated: 2026-11-29
aliases: [AgRP neurons, NPY neurons, agouti-related peptide neurons]
---
	
> [!takeaway] 연구 방향 관점의 핵심
> NPY/AgRP 뉴런은 **식욕을 켜는 가장 강력한 known 회로 모듈** — 광유전 활성만으로도 즉시 폭식 유도. Ghrelin·단식의 1차 표적이며, leptin이 억제. 섭식 회로 manipulation 실험의 표준 entry point.
>
> ★ **2025 패러다임 확장** ([[faour-2025-emerging-role-of-agrp|Faour 2025]], Luquet lab): AgRP = 단순 hunger가 아닌 **metabolic·exteroceptive·interoceptive·circadian cue 4 modality 통합 master node**. **AgRP^Hindbrain** (AP/SubP/cNTS, Bachor 2024) + pituitary·adrenal AgRP — peripheral AgRP cell 등장. **Anorexia nervosa·sleep·thermogenesis·생식·뼈** 까지 광범위.

# NPY / AgRP neurons

## 위치
[[concept-arcuate-nucleus|hypothalamus arcuate nucleus]]에 거주. 두 종류의 orexigenic 펩타이드(Neuropeptide Y, Agouti-related peptide)를 공동 발현.

## 작용 메커니즘
- **NPY**: Y1/Y5 receptor 매개 식이 자극.
- **AgRP**: MC3R/MC4R **inverse agonist** — αMSH 작용을 차단.
- 동시에 GABA 분비 → [[concept-pomc-neurons|POMC 뉴런]] 직접 억제.

## 입력 (regulators) — 호르몬·체액성
| 요인 | 효과 |
|---|---|
| [[concept-ghrelin\|Ghrelin]] | 활성 (수용체 94% 발현, c-fos↑) |
| 단식 / 저혈당 | 활성 |
| [[concept-leptin\|Leptin]] | 억제 |
| Insulin | 억제 |
| PYY | 억제 |
| gastrointestinal tract post-ingestive 영양 | 억제 ([[concept-vagal-afferent-neurons\|VAN]]→AgRP; [[de-lartigue-2026-critical-role-gut-brain-signalling]]) |
| Fructose(영양소 정체 특이) | 억제 — PYY→말초 Y2R·미주 (glucose=spinal cord와 분리; [[mcknight-2026-attenuated-hypothalamic-response-to\|McKnight 2026]]) |

## ★ 입력 회로 지도 (synaptic afferents) — 흥분/억제 × 예측/실시간

rabies 정량([[krashes-2014-an-excitatory-paraventricular-nucleus-to\|Krashes 2014]]): AgRP 입력의 **ARC 국소 38% · DMH 26% · PVH 18%**. 핵심 fast-synaptic 입력:

> **whole-brain 좌표계** ([[wang-2015-whole-brain-mapping-of-the-direct|Wang 2015]]): AgRP는 **35개 뇌영역**에서 직접 입력을 받고 그 **전부가 [[concept-pomc-neurons|POMC]]의 52개 입력영역 안에 포함**된다(hypothalamus ~70%). 즉 **AgRP 전용 입력원은 없다**. 수렴비는 AgRP ~21 vs POMC ~49로, 공유 영역 대부분에서 POMC 쪽 입력 밀도가 유의하게 높다. **유일한 AgRP 우세 입력원이 SO(supraoptic nucleus)** 이며 AgRP 개체에서 가장 조밀하게 표지된 핵이다.
> ⚠️ 아래 표의 "선택성"(예: vDMH^LepR이 AgRP 100% vs POMC 9%)은 **세포 수준**이고, 위 "35영역 공유"는 **영역 수준**이다. 같은 핵의 같은 뉴런이 둘 다에 투사하는지는 이중색 추적이 필요하며 아직 미해결(저자 명시). 두 층위를 뒤섞으면 안 된다. → [[concept-monosynaptic-rabies-tracing]]

| 입력원 | 전달 | 부호 | 무엇에 반응 | 출처 |
|---|---|---|---|---|
| **PVH TRH/PACAP** | Glu+PACAP→PAC1 | **흥분 ↑** | hunger 기저 흥분 드라이브 | [[krashes-2014-an-excitatory-paraventricular-nucleus-to\|Krashes 2014]] |
| **PVH^Sim2** (위의 분자 정제 subset) | Glu+PACAP | **흥분 ↑** | **미래 결핍 예측**(먹이 부재·탐색 실패); 식전 cue엔 ↓. 자신은 cortex ACC·ventral hippocampus·LS·BNST·MeA 입력 | [[walker-2026-a-hypothalamic-circuit-for\|Walker 2026]] |
| **DMH glutamatergic** | Glu | 흥분 ↑(약) | — (PVH보다 ~3배 약·high failure) | [[krashes-2014-an-excitatory-paraventricular-nucleus-to\|Krashes 2014]] |
| **vDMH^LepR/pDYN** | GABA | **억제 ↓** | 음식 **sight/availability·가치**(초콜릿>chow), 식전 | [[garfield-2016-dynamic-gabaergic-afferent-modulation\|Garfield 2016]] |
| **DMH^LepR** | GABA | **억제 ↓** | 음식 **맛(taste, sweet/fat)**, 섭취 bout마다, meal termination | [[aitken-2024-negative-feedback-control-of-hypothalamic\|Aitken 2024]] |
| **DMH^GLP-1R** (LepR과 부분 공발현) | GABA (단일시냅스 IPSC 8/8) | **억제 ↓** | **인지·preingestive satiation**(음식 cue→"미리 브레이크"); **GLP-1RA 표적**·식이 시에만 잠재화 | ★ [[kim-2024-glp-1-increases-preingestive-satiation\|Kim 2024 Science]] (사용자 lab) |
| **ARC^Bnc2** | 억제 | **억제 ↓** | 식전 sensory cue (DMH^LepR과 병행) | [[concept-arcuate-nucleus\|Tan 2024]] |

**Walker의 3 feedforward 성분** — ① 음식-예측 cue 시: 흥분 ↓(PVH^Sim2) + 억제 ↑(vDMH^LepR·ARC^Bnc2) → 양방향으로 꺼짐; ② 먹이 제거·탐색 실패 시: PVH^Sim2 흥분 ↑(에너지 결핍 *이전*); ③ circadian SCN→[[concept-dorsomedial-hypothalamus\|DMH^Trh]]→AgRP (Douglass 2024; PVH^Sim2 비담당).

**DMH GABAergic 억제 cluster (부분 중첩)**: 세 DMH 억제 입력은 분자적으로 겹치는 한 GABAergic 집단의 모드들 — **Lepr/Glp1r 공발현**(Webster 2024 RAMPANT의 Trh⁺/Glp1r⁺/Lepr⁺ subset). ① sight/가치([[garfield-2016-dynamic-gabaergic-afferent-modulation\|Garfield 2016]], vDMH^LepR/pDYN) · ② taste([[aitken-2024-negative-feedback-control-of-hypothalamic\|Aitken 2024]], DMH^LepR) · ③ **인지·preingestive satiation**([[kim-2024-glp-1-increases-preingestive-satiation\|Kim 2024 Science]], DMH^GLP-1R, 사용자 lab). ③은 CRACM으로 DMH^GLP-1R→ARC NPY/AgRP 단일시냅스 IPSC(8/8)·회로 epistasis(DMH^GLP-1R hM4Di 또는 AgRP hM3Dq가 liraglutide 효과 차단)로 입증. (DMH glutamatergic 흥분 입력[Krashes]과는 별개 집단.)

> ⚠️ 위 통합('한 GABAergic 집단의 모드들')은 **가설**이며 아직 미검증이다. 반대 단서 셋: ① 분자 근거로 든 Webster 2024 집단은 위키 다른 페이지에서 **caudal ARC**로 기록된다(→ [[concept-arcuate-nucleus]]); ② [[kim-2024-glp-1-increases-preingestive-satiation|Kim 2024]] 자신이 DMH 안에 **GLP-1R-only / LepR-only / 공발현** 세 종류가 있고 GLP-1R⁺/LepR⁻가 별도 표적 후보라고 명시; ③ 행동 미세구조가 다르다 — [[aitken-2024-negative-feedback-control-of-hypothalamic|Aitken 2024]]의 DMH^LepR 억제는 **bout 수만** 늘리고 크기는 불변, [[kim-2024-glp-1-increases-preingestive-satiation|Kim 2024]]의 DMH^GLP-1R 억제는 **bout 지속시간**을 늘린다. 판정에는 동일 개체 이중표지 + 동일 미세구조 지표 비교가 필요.

**핵심 비대칭**: PVH 흥분 입력 = **인지·예측**(외부 맥락) vs DMH 억제 입력 = **감각·인지 피드백**(sight=Garfield / taste=Aitken / GLP-1R cognitive satiation=Kim). → [[kim-2024-normative-framework-dissociates-need\|AgRP=Need]]를 *어떻게 계산하는가*: 영양소 정체(McKnight)·미래 예측(Walker)·음식 가치/맛(Garfield·Aitken)·preingestive satiation(Kim). **약리**: GLP-1RA가 DMH^GLP-1R 억제 입력을 *식이 시에만* 잠재화해 AgRP를 끔 = 인간 체중감량의 cognitive·preingestive layer([[lee-2025-hijacked-brain-modern-obesity-cue\|hijacked brain]]·[[proposal-dmh-glp1r-human-imaging\|인간 번역 계획서]]).

> ⚠️ **약리 서술의 조건 주의**: "GLP-1RA가 AgRP를 끈다"는 위 회로(DMH^GLP-1R→AgRP, 급성 liraglutide 조건)에서 확립된 것이다. [[davila-2026-agrp-neurons-are-required-for|d'Ávila 2026]]은 **암컷 마우스 세마글루타이드 15일 투여에서 AgRP가 오히려 활성화·구조 재편**된다고 보고했다(`Agrp`/`Npy` mRNA↑, c-FOS↑, 미토콘드리아 밀도↑, 15일차 sIPSC 빈도만↓ → 순흥분). 그리고 AgRP 회로를 파괴하면 **섭취 억제는 유지되고 체중 감량만 약화**된다. 섭취(intake) 축과 체중·기질 이용 축을, 또 급성과 만성·성별을 분리해 읽을 것.

## ★ 시냅스 가소성 — Need 신호의 gain (배선·부호화와 구별되는 제3의 축)

위 표는 *누가 AgRP에 입력을 주는가*이고, 이 절은 *그 입력이 얼마나 세지는가*다. → 전용 hub [[concept-agrp-synaptic-plasticity]]

- **단식은 AgRP 흥분성 입력을 올리고 [[concept-pomc-neurons|POMC]] 입력은 내린다** (mEPSC 빈도 AgRP 1.4→3.0 s⁻¹ / POMC 3.3→1.8 s⁻¹). 단식 후 AgRP 발화 상승은 **CNQX로 사라진다** — 상태 의존 활성의 상당 부분이 세포 내재 흥분성이 아니라 **시냅스**에 있다 ([[yang-2011-hunger-states-switch-a-flip-flop|Yang 2011]]).
- **유발 신호보다 오래 간다**: ghrelin 5분 노출 후 수용체를 완전히 차단해도 3–5시간 지속되고, AMPK·CAMKK를 억제하면 10분 내 붕괴 → **능동 유지되는 양성 되먹임**(단순 흔적이 아님). 생체 내에서는 재급식 24시간 후에도 상승, 48시간에 복귀. → [[concept-circuit-bistability-hysteresis]]
- **입력마다 기전이 다르다**: PVH^TRH→AgRP는 양자 **빈도**↑(전시냅스 방출 부위 수), DMH^Vglut2→AgRP는 양자 **진폭**↑(후시냅스 전도도). "단식이 AgRP 입력을 올린다"를 하나로 뭉뚱그리면 안 된다 ([[grzelka-2023-a-synaptic-amplifier-of-hunger|Grzelka 2023]]).
- **체중 축에서는 훨씬 길다**: 저체중이 유지되는 한 PVH^TRH→AgRP 증폭이 계속 유지되고 **체중이 회복되어야 꺼진다**. 이 증폭은 **잃은 체중 회복에 필요·충분**하며 **NMDAR 의존**(MK-801이 과식·체중 증가 모두 차단). → [[concept-weight-regain-defended-adiposity]]
- **끄는 신호는 따로 있다**: [[concept-leptin|leptin]]은 직접 작용하지 않고 **POMC 오피오이드(β-endorphin 추정)** 를 통해 전시냅스 AMPK를 끈다. **naltrexone이 이를 차단**한다.

## 행동 효과 (광유전·화학유전 실험)
- AgRP 뉴런 활성화 → 즉시·강력한 섭식 (몇 분 내).
- AgRP 뉴런 침묵 → 식이 감소.
- Ad libitum-fed 쥐에서도 AgRP mRNA가 식사 직전 상승 → 식사 시작 신호로 제안 (Watson 1999, Cummings 2001 인용).

## ★ Kim KS 2024 — AgRP = Need (NMPU 정량 backbone)
[[kim-2024-normative-framework-dissociates-need|Kim KS et al. 2024 Sci Adv]] (사용자 lab) 가 normative framework로 입증:
- **AgRP 활성 = Predicted Deficit (예측된 결핍)** 인코딩 — predicted gain (seeking, contact) 시 ↓, predicted loss (inaccessibility, abandon) 시 ↑.
- 짝지어진 [[concept-lateral-hypothalamus|LH^LepR]] = Motivation (accumulated need).
- 광유전 자극 dynamics: AgRP 자극 → 자극 종료 후 sustained eating (motivation accumulation으로 천천히 식음). LH^LepR 자극 → time-locked (motivation 직접 surge).
- → [[concept-need-motivation-pleasure-utility|NMPU framework]]의 첫 두 component 회로 정체 규명.

[[lee-2023-lateral-hypothalamic-leptin-receptor|Lee YH 2023 Nat Comm]] (사용자 lab) 가 NPY→LH^LepR **permissive gate** 분자 기전 입증: NPY가 LH 내 GABAergic interneuron의 sIPSC frequency 감소 (presynaptic disinhibition). Fasted state에서 NPY ↑ → LH^LepR tonic inhibition 해제 → food cue에 응답 가능.

## 임상 관련
- AgRP/NPY 신호 차단은 [[concept-ghrelin|ghrelin]] orexigenic 효과를 약화 → ghrelin 작용의 핵심 매개체.
- Bariatric surgery 후 ghrelin 감소 → AgRP 톤 감소 가능성 가설.

## Heterogeneity 확장 (Faour 2025)

### 위치별 AgRP cell types
- **ARC AgRP** — 전형. 그러나 Cai 2023 (Cell Rep)이 ad libitum feeding 비필수성 보고.
- **AgRP^Hindbrain** ★ (Bachor 2024 Mol Metab): AP·SubP·cNTS. 단식에 ↑, chemogenetic 활성으로 ARC 독립 hyperphagia + 체중 ↑.
- **Pituitary AgRP** (Liu 2023 JCI) — chemogenetic 억제 시 체중 ↓.
- **Adrenal AgRP** (Gupta 2017) — fasting에 ↑.

### Projection별 segregation
- AgRP→PVN (~30%, 가장 dense) = 식이 핵심 (melanocortin 의존).
- AgRP→LH = 식이 ↑ + iBAT 억제 + insulin resistance (NPY 매개).
- AgRP→aBNST = 식이 + iBAT 전사 reprogramming.
- AgRP→PVT = food odor attraction (NPY-Y5 매개).
- AgRP→MeA = territorial aggression 억제 → 식이 우선.
- AgRP→PBN·PAG·CeA = fiber 자극만으로는 식이 유도 못 함.

## De Solis 2024 model
- 식이 = **AgRP 활성 + POMC 억제 동시 + 협동** → PVN^Npy1R → NTS^Th+.
- Insulin·gluconeogenesis는 segregated autonomic branch.

## Circadian (Douglass 2024 Cell Metab ★)
- AgRP intrinsic circadian rhythm.
- **SCN → DMH^Trh → ARC AgRP feed-forward** — phase 매개.
- Prodynorphin DMH가 anticipatory behavior.

## Sensory · 회로 외 작용
- Food sight·smell 즉시 억제 (Chen·Knight 2015) — 학습 의존.
- AgRP 활성 (food 부재) → 강박행동·anxiolysis (Dietrich 2015 Cell).
- AgRP→MeA = 영토 공격 ↓.
- Negative valence: 학습에서 회피 강화.
- AgRP→LH^Glut = sweet sensitivity ↑ (Fu 2019).

## Anorexia nervosa
- *AGRP* 변이가 AN 위험 (Vink 2001, Dardennes 2007).
- ABA 모델: AgRP daily 활성 → running ↑ but **survival ↑** (Miletta 2020 Nat Metab).
- AgRP ablation + food restriction → 72시간 내 사망.

## Nutrient partitioning
- AgRP 활성 → RER ↑ (carb), lipid oxidation ↓, WAT browning 차단, iBAT 억제.
- NPY 매개 iBAT insulin resistance (Engström Ruud 2020).
- mTORC1 매개 (Burke 2017).

## 관련 페이지
- [[concept-arcuate-nucleus]] — 위치하는 핵.
- [[concept-pomc-neurons]] — 상호 길항 짝.
- [[concept-ghrelin]] — 직접 활성화 호르몬.
- [[concept-leptin]] — 직접 억제 호르몬.
- [[concept-lateral-hypothalamus]] — AgRP→LH 식이·iBAT.
- [[concept-paraventricular-nucleus]] — AgRP 가장 dense projection.
- [[concept-dorsomedial-hypothalamus]] — DMH^Trh→AgRP circadian.
- [[concept-melanocortin-system]] — α-MSH 길항.
- [[cummings-2001-preprandial-rise-in-plasma-ghrelin]] — ghrelin → NPY/AgRP 가설을 인간에서 지지.
- [[perakakis-2021-leptin-in-leanness-and-obesity]] — leptin → NPY/AgRP 억제 자세히.
- [[faour-2025-emerging-role-of-agrp]] — heterogeneity 종합.
- [[kim-2024-normative-framework-dissociates-need]] — AgRP=Need 정량 입증 (사용자 lab).
- [[lee-2023-lateral-hypothalamic-leptin-receptor]] — NPY→LH^LepR disinhibition gate.
- [[concept-need-motivation-pleasure-utility]] — NMPU framework.
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — DMH GLP-1R → AgRP.
- [[liu-2026-granular-motivational-interaction-and]] — ARC^AgRP = feeding preparation phase hub(비섭식 동기 억제·음성 valence 부여) (Neuron 2026).
- [[kim-2025-mechanisms-of-glucagon-like-peptide]] — 사용자 lab 뇌 GLP-1R 리뷰; DMH GLP-1R → ARC AgRP 억제 회로를 brain-wide 맥락에서 정리 (APEM 2025).
- [[seiler-2026-dual-activation-of-mc3r-and]] — AgRP=MC3R/MC4R inverse agonist; 그 하류 수용체 dual-agonism 약리 (Nat Commun 2026).
- [[mcknight-2026-attenuated-hypothalamic-response-to]] — AgRP가 **칼로리 아닌 영양소 정체**에 반응(fructose≪glucose 억제); graded AgRP 억제가 food preference 지시; fructose 전용 PYY-Y2R-미주 경로 (Neuron 2026, Alhadeff lab).
- [[walker-2026-a-hypothalamic-circuit-for]] — ARC^AgRP의 상류 흥분성 입력 **PVH^Sim2**를 동정; 인지·맥락 예측 cue(먹이 부재·탐색 실패)가 PVH^Sim2→AgRP로 단식 초기 빠른 활성화 구동; gut/호르몬 feedback과 분리된 feedforward 예측 채널 (Neuron 2026, Lowell lab).
- [[garfield-2016-dynamic-gabaergic-afferent-modulation]] — AgRP preconsummatory suppression의 상류 **억제** 입력 **vDMH^LepR/pDYN GABAergic**(AgRP 100% vs POMC 9% 선택적); 음식 cue 시 활성·가치 부호화; Walker 2026 흥분성 입력의 거울상 (Nat Neurosci 2016, Lowell lab).
- [[krashes-2014-an-excitatory-paraventricular-nucleus-to]] — AgRP를 켜는 상류 **흥분성** 입력 **TRH⁺/PACAP⁺ PVH→AgRP**(글루타메이트+PACAP-PAC1) 동정; AgRP→PVH satiety GABA 역방향 = 상호 hunger 회로 (Nature 2014, Lowell lab).
- [[aitken-2024-negative-feedback-control-of-hypothalamic]] — AgRP가 hunger뿐 아니라 **bout-by-bout meal dynamics**도 조절: 음식 **맛(taste)**이 매 섭취 bout마다 AgRP를 일시 억제(DMH^LepR 매개)→satiation 앞당김 (Neuron 2024, Knight lab).
- [[kaduk-2026-glucose-levels-are-associated]] — AgRP가 신호하는 배고픔의 negative valence가 기분으로 번역되는 단계에 **의식적 지각(interoception)**이 매개(인간 CGM+EMA, Kroemer 랩).
- [[zhao-2026-direct-interoceptive-input-to-the]] — insula INS^LepR의 한 클러스터가 **섭취 직전↑·섭취 시↓**(AgRP와 유사)하며 포만상태 추적; AgRP hunger 회로의 cortex 대응물.
- [[gruzdeva-2026-hunger-neurons-track-available-food]] — AgRP가 부호화하는 변수 목록에 **학습된 공간 거리**를 추가: 자유 foraging에서 먹이 접근 시 하강·이탈 시 상승하는 양방향 ramp, 단식 상태·학습 이후에만 출현하며 기억 회상 중에도 유지 (bioRxiv 2026, Yapici lab).
- [[jamieson-2026-neural-circuits-for-mammalian-parental]] — ★ **AgRP를 '섭식 뉴런'에서 '경쟁 동기 억제 스위치'로 재규정**: 절식 또는 ARC AgRP 활성화가 **GABA·NPY 방출로 MPOA 뉴런을 억제**해 처녀 암컷의 새끼 방치·공격을 유발하고, 역으로 새끼의 존재·흥분성 MPOA 활성은 배고픔 유발 섭식을 억제. 발정주기 프로게스테론:에스트라디올 비가 이 억제의 확률을 gating하며, **새끼 감작 경험이 있으면 절식해도 공격이 안 나타남**. hypothalamus 밖에서는 절식이 **dorsal 봉선핵 Y1** 경유 NPY로 모성 돌봄을 억제 (NRN 2026). 개념 [[concept-medial-preoptic-area]].
- [[concept-medial-preoptic-area]] — AgRP/NPY의 억제 표적이자 양육 허브(동기 경쟁의 상대편).
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[davila-2026-agrp-neurons-are-required-for]] — ★ **통념 역전**: GLP-1RA(세마글루타이드)가 AgRP를 억제·우회하는 게 아니라 **모집**하며, AgRP 회로가 망가지면 식이 억제는 남되 **체중 감량이 무너진다**(지방 동원·β₃-교감신경 실패). 매개축 glucocorticoid→AgRP-GR, 암컷 특이 (PNAS 2026, Horvath lab).
- [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] — **인간** AgRP 뉴런 전사체: `ACVR1C`(최고 발현)·`GHSR`·`INSR`·`GHR`·`NR3C1`(GR)·`IL1R1`/`IL18R1`·`MC3R`·`AVPR1A`·`AGTR1`·후각수용체 3종; CART·GAL·TAC1·CRH·TRH 공동발현(rodent와 상이) (Nat Commun 2026).
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — AgRP 뉴런이 **Agrp/Sst형(ARC dorsal)** 과 **Agrp/Acvr1c(ALK7)형(ARC ventral)** 으로 분할; [[concept-spatial-transcriptomics|Xenium]] 검증 각 ~42%. Acvr1c는 마우스 기능상실 시 DIO 방어·인간 SNP는 저체중 연관 (bioRxiv 2025).
- [[wang-2015-whole-brain-mapping-of-the-direct]] — **AgRP 입력의 whole-brain 좌표계**: 35개 입력영역 전부가 POMC의 52개 영역 안에 포함(= AgRP 전용 입력원 없음), 수렴비 AgRP ~21 vs POMC ~49, **SO(supraoptic)만 AgRP 우세**. AgRP 축삭의 주요 표적(aBNST·PVH·LHA·PVT·LS·MPO)이 **동시에 AgRP의 입력원**이기도 함(상호 연결) (Front Neuroanat 2015, Luo·Zhan lab).
- [[concept-monosynaptic-rabies-tracing]] — 위 입력 지도들이 나온 방법의 원리·정량 단위(시작세포·수렴비)·해석 함정 hub. 영역 수준 공유와 세포 수준 선택성을 가르는 기준.
- [[yang-2011-hunger-states-switch-a-flip-flop]] — ★ AgRP 흥분성 시냅스가 **배고픔 상태를 기억한다**(ghrelin→전시냅스 AMPK 양성 되먹임·hysteresis), leptin은 **POMC 오피오이드 경유로만** 그것을 끈다. 단식 시 AgRP와 POMC의 시냅스 변화가 정반대 (Cell 2011, Sternson lab).
- [[grzelka-2023-a-synaptic-amplifier-of-hunger]] — ★ 체중 감소가 **PVH^TRH→AgRP 시냅스만 선택 증폭**(입력 특이성), 저체중이 유지되는 한 지속되며 **잃은 체중 회복에 필요·충분**, **NMDAR 의존**(MK-801 차단). 단회 자극으로 수주 지속 체중 증가 (Cell Metab 2023, Fenselau·Lowell).
- [[concept-agrp-synaptic-plasticity]] — 위 두 축을 정리한 **AgRP 시냅스 가소성** 개념 hub(Need 신호의 gain).
- [[concept-circuit-bistability-hysteresis]] — 상태가 래치되는 회로 논리(set point vs set range).
- [[concept-weight-regain-defended-adiposity]] — 그 가소성의 임상 표현형(다이어트·약물 중단 후 재증가).
- [[person-sternson-scott]] · [[person-fenselau-henning]] — 위 두 논문의 교신 그룹.
- [[liu-2012-fasting-activation-of-agrp-neurons]] — ★ **AgRP는 수상돌기 가시가 풍부하고 POMC는 사실상 없다**는 구조적 비대칭을 확립. 24시간 단식이 가시를 **67% 증가**시키고, AgRP에서만 `Grin1`(NMDAR)을 지우면 **단식 반응 전체**(가시형성·EPSC 빈도·탈분극·발화·c-Fos·`Agrp`/`Npy` mRNA)가 사라지며 저체중·저지방·저섭취·RER 감소가 나타난다. POMC에서 지우면 대사 표현형 없음 (Neuron 2012, Lowell lab).
- [[wang-2026-a-hypothalamic-circuit-links]] — ★ **AgRP의 불안 조절 능력은 만성 HFD 상태에서만 창발**(CD에선 억제=섭취↓·불안 무변, 활성=과식·불안 무변). HFD-취약군에서 ArcAgRP가 feeding-locked로 모집되어 **PVNCRH로 단일시냅스 투사**(oEPSC+oIPSC, net 흥분; AgRP ~30% glutamate 공발현). ⚠️ AgRP→PVNCRH 흥분성은 [[krashes-2014-an-excitatory-paraventricular-nucleus-to\|Krashes 2014]]의 AgRP=GABA성·PVH^CRH 무연결 틀과 긴장 (Nat Commun 2026).
- [[betley-2013-parallel-redundant-circuit-organization-for]] — ★ **AgRP 출력 배선의 1차 자료**: 서로 다른 AgRP 부분군이 축 담보 거의 없이(penetrance 4–27%) aBNST·PVH·LHA·PVT로 독립 투사하고, **aBNST·PVH·LHA는 각각 단독으로 섭식 충분**(PVT 부분적, CEA·PAG 불가). 정량 조직 PVH ~29.7% · aBNST ~18.3% · PBN ~3.3% · PVT ~2.1%. PVH 차단이 AgRP 유발 섭식을 ~50% 억제 (Cell 2013, Sternson lab). 본 페이지 "Projection별 segregation" 절의 수치는 이 논문을 1차로 확인할 것.
- [[blid-skoldheden-2026-semaglutide-engages-distinct-brainstem]] — AgRP 억제의 **상류가 brainstem에도 있다**: 세마글루타이드가 ghrelin(1 mg/kg)·단식으로 켜진 AgRP 활성을 억제하고(DIO·8일 투여에서도 유지), 이 억제는 **Adcyap1^AP/NTS 뉴런이 필요**(taCasp3 삭제 시 소실). AgRP^Gq를 CNO로 켜면 세마글루타이드의 섭취 감소가 **완전 역전·체중은 증가 전환**. NTS→ARC·NTS→DMH 두 투사 모두 단식 AgRP Fos를 억제 (bioRxiv preprint 2026).
  - ⚠️ [[davila-2026-agrp-neurons-are-required-for|d'Avila 2026]]과 병기: 저쪽은 세마글루타이드가 AgRP를 **모집**하고 AgRP 없으면 체중 감량이 붕괴(암컷). 본 preprint는 **급성 활성 억제**(수컷 DIO) — 시간척도·성별·판독이 다르며 저자들도 '맥락 의존'으로 유보.
- [[liu-2023-an-iterative-neural-processing]] — ARC^AgRP = 섭식 **준비(preparation)** 단계: 배고플 때만 접촉 사이 비섭식 탐색 중 재활성되어 탐색을 누르고 다음 접근을 준비한다(hM4Di 억제 시 E→Wn 전이↑·섭취↓, 자유급식 ChR2 시 Wa 전이↑·섭취↑). valence 논쟁(Betley 2015 음성 vs Chen 2016 양성)을 "비섭식 행동의 검출·억제"로 통합 시도 (Neuron 2023, Wang lab). ⚠️ "food sight로 즉시 억제된 뒤 유지" 그림과 달리 조각 단위로 진동한다 — 공간 규모·탐색 기회가 조건 변수.
- [[rossi-2018-overlapping-brain-circuits-for]] — AgRP의 **맥락 의존 valence**(먹이 없으면 회피, 있으면 자기자극; Betley 2015 vs Chen 2016)를 "먹이 존재 의존"으로 묶은 Stuber lab 리뷰. ARC=ventricular 진입점·"식욕 촉진 세포 활성=보상" 경험칙의 대표 예외 (Cell Metab 2018).
- [[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons]] — AgRP로 가는 Lepr⁺ GABA성 입력의 ~80%가 Lepr/Glp1r이며, 비만의 AgRP 탈감작·ghrelin 저항은 세포 내재적 결함이 아니라 **이 상류 집단의 leptin 의존적 억제** 때문(KO에서 단식·ghrelin 과식 복원) (EMBO J 2026).
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — Neuron 리뷰(Horvath 책임). AgRP 뉴런을 **대사 유연성의 조율자**로 세운다: 개별 분자(NPY·AgRP) 결손은 미미하나 뉴런 제거는 성체 치사 → 임계 실체는 집단. ghrelin→AMPK→CPT1→지방산 산화·미토콘드리아 fission이 지속 발화를 뒷받침하고, 급성 활성화는 섭취를 통제해도 말초 지질 이용·지방생성을 **부과**한다. · [[person-horvath-tamas]]
- ★ [[bacharach-2026-a-hypothalamic-circuit-links-hunger]] — AgRP의 **보상 회로 게이팅** 출력: AgRP 활성이 VTA dopamine 억제성 입력(mIPSC 빈도 −53%)을 줄여 NAc dopamine을 **음식에만** 선택 증폭(물체·코카인은↓). 매개는 **AgRP→PVH의 NPY→Y1R 뉴런 억제**(NPY만 재현). AgRP의 음성가치 vs 섭식 양성강화 역설을 "hunger는 불쾌하나 먹기를 더 보상적으로" 로 화해 (bioRxiv 2026, Alhadeff lab).
- [[douglass-2026-a-hypothalamic-pathway-for-energy]] — AgRP 출력에 **에너지 지출 억제·저체온(torpor)**을 추가. MnPO로의 NPY+GABA 공동 방출이 필요(둘 다 막으면 48h 절식에도 torpor 없음).
- [[tan-2026-single-cell-multi-omics-identify-otp]] — 성체 AgRP 뉴런의 leptin 반응성을 가능케 하는 전사인자 OTP(성체 결손 시 leptin의 섭식 억제 소실).
- [[yang-2024-holistic-inside-and-outside-the]] — AgRP가 GABA·NPY·AgRP를 공방출한다는 점에서, **시간 응답 패턴(bout당 일시 dip vs 지속 억제)에 따라 다른 전달물질을 방출할 가능성**을 제안한 Preview 논평(가설, 미검증).
- [[shi-2026-shared-and-cell-type-biased-brain-wide-monosynaptic]] — "ARC^GABA"가 AgRP의 대리가 **될 수 없는** 이유: AgRP/NPY는 GABA성이지만 같은 계층에 Kiss1·tuberoinfundibular 도파민 세포가 함께 묶인다.
