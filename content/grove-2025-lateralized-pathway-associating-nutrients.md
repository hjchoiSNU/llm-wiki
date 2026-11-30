---
title: "A lateralized pathway for associating nutrients with flavors"
type: paper
created: 2026-05-01
updated: 2026-11-30
source: "raw/2025 bioRxiv (Knight) A lateralized pathway for associating nutrients with flavors.pdf"
source_alt: "raw/2026 Nature (Knight) The neural basis of flavour–nutrient learning.pdf"
authors: [Grove JCR, Li Q, Backes H, Kuzmanovic B, Choi J, Ubadiah V, Qiu L, Zhang J, Liu Z, Small DM, Tittgemeyer M, Knight ZA]
year: 2025
journal: "bioRxiv 2025.02.09.637334 (preprint)"
journal_alt: "Nature (2026) — The neural basis of flavour–nutrient learning. doi:10.1038/s41586-026-11229-5 (received 2024-10-29, accepted 2026-09-30)"
---

> [!takeaway] 연구 방향 관점의 핵심
> ★★ **flavor-nutrient learning의 회로 정체 규명**. Knight 랩의 결정타 — VTA-DA 뉴런이 **NAc(canonical reward)가 아닌 left anterior basolateral amygdala (aBLA)** 로 보내는 분리된 신호로 nutrient 가치 학습을 매개. 게다가 mouse·human 모두 **left hemisphere lateralized**. 사용자 lab 관점:
> 1. **[[lee-2025-hijacked-brain-modern-obesity-cue|Hijacked Brain]] 회로 분리**의 실증 — cue/habit (NAc DA) vs nutrient 가치 (BLA DA) 두 채널 분리 → DTx·electroceutical 표적이 회로별로 달라짐.
> 2. **CCK+ VTA-DA 뉴런** subset이 source — [[concept-cck|CCK]]가 이 회로의 분자 marker. CCK 길항제(devazepide)로 lipid의 BLA DA 차단됨을 실증.
> 3. **[[concept-glp-1|GLP-1]] agonist의 행동 변화 기전** 후보 — anti-obesity 약물의 식이 선호 변화는 NAc보다 이 BLA-D1R 회로 매개일 가능성. ARC AgRP 회로([[park-2025-glucagon-like-peptide-1-and-hypothalamic|Park 2025]])와 평행 검증 필요.
> 4. **Sugar+fat supra-additive** ([[concept-dopamine-reward-system]])의 회로 단위 설명 — sugar(SGLT1)·fat(GPR40/120/CD36) 각각 vagal→nodose→hindbrain→VTA-DA-CCK→aBLA로 평행 전달, aBLA에서 통합.

# A lateralized pathway for associating nutrients with flavors

## 한 줄 요약
VTA-DA neurons → CCK+ subset → **left anterior BLA D1R 뉴런**으로 가는 lateralized 회로가 flavor-nutrient learning을 전담 — NAc도파민·우반구 BLA과는 무관.

## 핵심 내용

### Background
- 동물은 post-ingestive nutrient에 따라 flavor 선호를 학습 ([[concept-flavor-nutrient-conditioning]]).
- 이 학습이 oral taste signals와 gut nutrient signals의 통합을 요구한다는 점은 알려졌으나, 회로 정체 미상.

### Method
- DAT-cre, CCK-cre × DAT-flp 마우스 + 광유전학 (stGtACR 억제, ChR2 자극), photometry (GRAB-DA), miniscope/2-photon imaging, intragastric (IG) catheter, fiber photometry, 인간 [11C]raclopride PET 재분석 + 새 fMRI.

### Result 1 — VTA-DA는 nutrient 학습엔 필수, toxin 학습엔 무관
- VTA-DA 침묵 → flavor-nutrient conditioning 완전 차단 (CS+ pref 35%→81% in control vs 48%→53% in GtACR).
- VTA-DA 침묵 → conditioned taste **aversion** (LiCl pairing)에는 무영향. → **DA는 nutrient-specific**.

### Result 2 — Nutrient 유발 DA 방출은 BLA에만 (NAc·DLS 아님)
- IG Ensure 주입 → BLA에서 DA 18.2±3.5% 상승 (48±11 s 후 시작, 9분 지속). NAc/DLS는 거의 무반응.
- 이는 [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation|Mohebi 2019]]의 spike/release 분리와 결이 다른 새 차원: **BLA가 별개 표적**.
- 자연 섭취 시도 NAc는 immediate phasic, BLA는 1분 ramp + 지속.

### Result 3 — Anterior BLA에 한정 (posterior BLA는 다른 신호)
- aBLA: nutrient에 강한 DA. pBLA: aversive (LiCl, LPS) 신호에 DA. Lick 자체에는 양쪽 동등 → 기술적 인공물 아님.

### Result 4 — Gut sensor specificity
- Sugar: SGLT1 의존 (mizagliflozin이 차단). Fructose·mannitol(SGLT1 비활성)은 무반응.
- Fat: GPR40/120/CD36 의존 (3중 차단으로 BLA DA 소실). [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory|Steinert 2017]]의 EEC 화학감지기와 일치.
- → BLA DA는 flavor-nutrient learning을 매개하는 **그 동일 gut sensor**들에 의존.

### Result 5 ★ — **Left hemisphere lateralization**
- 같은 마우스에서 양쪽 동시 기록: IG Ensure에 left BLA 18.2% vs right BLA 5.3% (p=5.3e-4).
- Lick 단기 phasic은 right>left (정반대) → 기술 결함 아님.
- **인간 PET 재분석** ([[salamone-2012-mysterious-motivational-functions-mesolimbic|Sandoval/Thanarajah 2019]] 데이터): milkshake 후 DA 방출이 left BLA anterior에 한정.
- **인간 fMRI** (저자 신규): glucose vs water 섭취 시 left aBLA 활성. → **진화 보존**.

### Result 6 — CCK+ VTA-DA 뉴런이 source
- VTA-DA 중 11%만 IG nutrient에 반응. CCK-cre × DAT-flp으로 marker 동정.
- VTA-DA-CCK 뉴런의 61%가 nutrient 활성화. 두 cluster: transient (infusion 동안) + sustained (after).
- VTA-DA-CCK 뉴런은 BLA로 투사 (Poulin 2018 + 본 confirm).

### Result 7 — VTA→aBLA 자극 = flavor 학습 충분, food intake 무관
- aBLA 자극: CS+ pref 50%→90% (학습), but **Ensure intake·self-stimulation 무영향**.
- pBLA·NAc 자극: 학습 무영향. NAc만 self-stim 동기·식이 증가 (canonical role).
- → **이중 분리 (double dissociation)**: NAc=motivation/cue 학습 / aBLA=nutrient 가치 학습.

### Result 8 — aBLA-D1R 뉴런이 oral × gut 신호 통합 + 학습에 필요
- 2-photon: 58%의 aBLA-D1R 뉴런이 sucrose lick에 phasic 활성, IG sucrose에 ramp 활성.
- 같은 cell이 양 신호 인코딩 (Model 1: convergent, 학습은 aBLA 내부에서 일어남).
- aBLA-D1R 침묵 → flavor-nutrient learning 차단, but Ensure 섭취·CTA 정상.

### Claim — Sequential learning model
- (1차) flavor ↔ nutrient: VTA→aBLA 매개.
- (2차) cue ↔ flavor: VTA→NAc 매개.
- 식이 학습은 두 단계의 위계.

## 사용자 lab과의 직접 연결
- **NMPU framework** ([[kim-2024-unified-theoretical-framework-underlying-regulation]]): aBLA = "Utility" (action-outcome 가치) 회로, NAc = "Motivation" (effort/cue) 회로의 분자 정체 후보.
- **DMH GLP-1R cognitive satiation** ([[park-2025-glucagon-like-peptide-1-and-hypothalamic]]): cognitive 만복은 ARC AgRP 억제 + aBLA-D1R 학습 두 경로 가능성.
- **Hijacked brain 5 maladaptive types** ([[lee-2025-hijacked-brain-modern-obesity-cue]]): cue/habit/addiction → NAc, food preference (postingestive 학습) → aBLA. 임상적으로 분리된 표적.
- **Lateralization**의 임상 함의: bariatric 후 좌측 BLA 변화 가능성, 좌측 SES (Klüver-Bucy)의 식이 변화 분자 설명.

## Nature 2026 출판본에서 달라진 점
> 출처: Grove JCR, **Hakimi AM**, Li Q, Zhang J, Backes H, Kuzmanovic B, Choi J, Ubadiah V, Qiu L, Liu Z, Small DM, Tittgemeyer M, Knight ZA. "The neural basis of flavour–nutrient learning." *Nature* (2026). doi:10.1038/s41586-026-11229-5. 접수 2024-10-29, 게재 승인 2026-09-30 (PDF의 온라인 출판일은 "xx xx xxxx"로 미기재). 위 본문(Result 1–8)은 bioRxiv 2025-02-10판 기준이다.

**같은 연구임을 확인한 근거**: 제1저자 Grove·교신저자 Knight와 공저자 대부분이 같고, 핵심 수치가 그대로다 — VTA-DA 침묵 시 CS+ 선호 35±5%→81±7% (대조) vs 48±7%→53±7%; IG Ensure 후 mBLA DA 18.2±3.5% (48±11 s 후 시작, 주입 종료 뒤 9±1분 지속); left vs right BLA 18.2±3.5% vs 5.3±1.0% (P=5.3×10⁻⁴); 전체 VTA-DA 중 11%, VTA-DA-CCK 중 61% 활성; aBLA-D1R 58%가 sucrose lick에 활성.

**제목·저자**
- 제목이 "A lateralized pathway for associating nutrients with flavors" → "The neural basis of flavour–nutrient learning"으로 바뀌었다. lateralization이 제목에서 빠지고 본문 뒷부분 한 절로 옮겨졌다.
- 공저자 **Anna M. Hakimi**가 추가됐다 (UCSF).

**새로 들어간 실험**
1. **VTA-DA-LepR → [[concept-central-amygdala-glp1r|CeA]] 경로**: VTA-DA-LepR 뉴런(CeA 투사)도 IG nutrient에 강하고 지속적인 반응을 보이고, CeA에서도 nutrient 유발 DA 방출이 크다. Vgat-cre(CeA)·Vglut2-cre(BLA)로 GRAB-DA를 핵마다 제한해 두 신호가 별개임을 확인. 자연 섭취 시 DA peak는 CeA가 BLA보다 훨씬 빠르다 (3.4±0.7 s vs 21.7±2.3 s, P=4.7×10⁻³). 프리프린트에서 CCK subset만 다뤘던 것과 달리, nutrient에 반응하는 DA 투사가 BLA 하나가 아님을 보였다.
2. **광자극 표적이 3개 → 5개로, CFA 검사 추가 (Fig 4)**: 프리프린트는 aBLA·pBLA·NAc 세 곳만 자극했으나 Nature는 **CeA와 DLS**를 더하고, flavour 선호 검사 외에 **CFA(conditioned flavour avoidance) 검사**를 나란히 넣었다.
   - **DLS 자극은 선호를 오히려 낮춘다**: 지연 자극 후 flavour 선호가 **61.1 ± 6.2% → 36.7 ± 4.6%**(P = 1.1 × 10⁻³)로 떨어졌고, CFA 쪽으로 가는 경향도 있었다(sugar 선호 73.9 ± 6.0% vs 50.0 ± 6.0%, P = 1.3 × 10⁻²). 즉 DLS DA는 "약한 nutrient 신호"가 아니라 **반대 부호**로 작동한다.
   - **CeA 자극은 학습을 만들지 못한다**: CeA도 nutrient 유발 DA 역학이 aBLA와 비슷한데(항목 1), 지연 자극으로 flavour 선호를 만들지 못했고 대신 NAc처럼 **진행 중인 섭식·음용을 증폭**했다.
   - → 프리프린트의 이중 분리(aBLA vs NAc)가 **"aBLA만 학습 / NAc·CeA는 강화·활력 / DLS는 역방향"** 이라는 더 강한 분리로 확장됐다. **nutrient DA 반응이 있다고 해서 학습을 매개하지는 않는다**는 점(CeA)이 새 논점이다.
3. **편측 미주신경 절단 (전부 새 실험)**: 좌우 비대칭이 **말초의 비대칭 입력**에서 오는지 직접 시험했다. 한쪽 미주신경을 제거하면 **양쪽 반구 모두에서** nutrient 반응이 줄었다 → "좌우 각각 따로 올라오는 비대칭 경로" 가설 **기각**. 세부는 자극마다 다르다 — 포도당 반응의 좌우차는 좌·우 어느 쪽을 끊어도 변하지 않았고, **intralipid 반응의 좌우차만 우측 절단에서 소실**됐다(좌측 절단에서는 유지).
4. **PRV-Introvert 다시냅스 역행추적 + 단일시냅스 rabies 추적 (전부 새 실험)**: Cre 의존 PRV-Introvert를 DAT-Cre 마우스의 **좌 또는 우 BLA**에 주입하고(하루 약 1 시냅스씩 역행) 4일 뒤 전뇌 영상·뉴런 정합으로 좌·우 VTA-DA→BLA 경로의 **입력 지도를 비교**했다(좌 8마리, 우 6마리).
   - **가장 강하게 농축된 구조는 visceral cortex(VISC)** — 기능적 좌우 비대칭이 알려진 insula의 한 분과다. 그 뒤 상위 구조들도 서로 연결된 고차 처리 영역이 많았다(ED Fig는 상위 15개 제시).
   - ⚠️ 중요한 음성 결과: **영양소 신호가 뇌로 들어오는 입구인 NTS·ARC에서는 좌우 차이가 없었다** — 항목 3의 미주 절단 결과와 같은 방향을 가리킨다.
   - 단일시냅스 rabies(좌 aBLA 기점): 표지된 중뇌 DA 세포의 **78 ± 7%가 동측 VTA**, 17 ± 8% 동측 SNc, 5 ± 2% 반대측 VTA, 반대측 SNc는 0 — 투사 자체는 강하게 동측성이다.
   - → 저자 결론이 **"비대칭은 말초가 아니라 하향(insula–amygdala) 회로가 부과한다"**는 쪽으로 정리됐다. ⚠️ 다만 이는 **해부 농축 + 배제 추론**이고, 하향 입력을 조작해 비대칭을 바꿔 보인 실험은 없다 — 저자들도 "insula–amygdala 네트워크에 대한 추가 연구가 우선"이라고 적는다.
5. **인간 영상: PET 재분석 → 사전 설계된 새 fMRI로 무게중심 이동 (가장 중요한 변화)**
   - 프리프린트는 기존 ¹¹C-raclopride PET 데이터 재분석을 **양성 결과로 본문에 제시**했다 — "post-ingestive DA 방출이 **좌측, 특히 anterior BLA에 국한**되며, 이 작은 영역이 마우스·사람 공통의 nutrient DA hotspot"(Fig 2h).
   - Nature는 같은 데이터를 **"참가자 10명(전원 남성)으로는 좌우 반구 비교에 검정력이 부족하다"**고 판정하고 Extended Data로 내렸다. 실제 ED 수치도 **좌 BLA에서는 유의, 우 BLA에서는 비유의지만 좌–우 차이 자체는 비유의**다(= "좌측에서만 보였다"는 좌우차 증명이 아니다).
   - 그래서 **새 fMRI를 설계**했다: **n = 38**(여성 19, 평균 29.2 ± 6.4세, 공복 12.0 ± 1.7 h), 300 mL 25% 포도당 vs 물의 within-participant 설계, 섭취 중·후 20분 BOLD. 표본 수를 **사전 검정력 분석으로 결정**했다(power 0.85, α 0.05, 효과크기 0.25, 반복측정 상관 0.5, G*Power). 결과: post-ingestive 활동이 **좌 BLA > 우 BLA**(F(1,703) = 7.83, **P = 0.005**).
   - 프리프린트의 fMRI는 **n = 30**이었고 검정력 분석 서술이 없다. → **위키·원고에서 인간 쪽 근거를 인용할 때는 PET가 아니라 이 fMRI(n = 38)를 들어야 한다.**
6. **좌우 비대칭 주장의 정밀화 — "시간척도 한정"**: Nature는 **분 단위 post-ingestive 신호는 좌 BLA가 크고**(18.2 ± 3.5% vs 5.3 ± 1.0%, P = 5.3 × 10⁻⁴), **초 단위 lick 유발 신호는 우 BLA가 크다**고 명시하고, 새 코호트에서 **양 반구 동시 기록**으로 확인했다. 프리프린트의 편측성 Extended Figure에는 초 단위 신호의 좌우 비교가 없다. → "좌측 우세"는 **post-ingestive 시간척도에 한정된 진술**이며, 그대로 일반화하면 안 된다.

**해석·서술이 바뀐 곳**
- **aBLA-D1R 침묵의 의미가 좁혀졌다.** 결과 자체는 같다 — 침묵하면 flavour–nutrient 학습이 **완전히** 차단되지만, 배고픈 쥐의 **Ensure 섭취는 줄지 않고**([[concept-conditioned-taste-aversion|CTA]]/CFA도 정상), CS+ 첫날 섭취만 감소한다. Nature는 여기에 **i.g. 포도당과 새로 짝지어진 비열량 용액의 섭취가 줄었다**는 결과를 함께 놓고, 이 뉴런의 역할을 **"음식의 영양가가 불확실할 때 맛의 가치를 갱신하는 일"**로 정식화했다(섭취 자체에는 불필요). → 이 회로를 치료 표적으로 볼 때 **기존에 학습된 선호가 아니라 '새 음식의 가치 학습'이 표적**이라는 뜻이다.
- **sequential learning model이 그림에서 산문으로 내려갔다.** 프리프린트는 **Fig 6f에 모델 도식**을 두어 "1차 연합 = flavour ↔ nutrient(aBLA DA), 2차 연합 = flavour ↔ 환경 단서(NAc DA)"의 위계를 그림으로 주장했다. Nature 본문 그림은 **Fig 1–5뿐**이고 이 도식이 없으며, 같은 내용이 Summary 마지막 문단의 산문으로 흡수됐다 — "BLA 경로가 flavour–nutrient 연합을 **구동(또는 허용)**하고, NAc 같은 다른 경로가 그 flavour를 외부 단서와 잇는다". 모델 자체는 유지되지만 **도식화된 주장에서 해석 문장으로 지위가 내려갔고, "drives (or permits)"라는 유보가 붙었다.** → 위 본문 `### Claim — Sequential learning model`은 **프리프린트 기준 서술**로 읽을 것.
- **NAc/DLS의 지위**: Nature는 "striatal DA 경로가 이 과정을 주도한다고 오랫동안 가정돼 왔으나, GI nutrient에 대한 반응이 약하거나 없고 flavour 학습을 만들기에 충분하지 않다"고 **정면으로** 적는다(프리프린트보다 대립이 선명해졌다).

**인용 시 주의 (요약)**
| 항목 | 프리프린트(위 Result 1–8) | Nature 2026 |
|---|---|---|
| 인간 근거 | PET 재분석을 양성 결과로 제시 | PET는 **검정력 부족**으로 강등, 새 **fMRI n = 38**이 주 근거 |
| 편측성 | "좌측 우세" | **분 단위는 좌, 초 단위는 우** |
| 비대칭의 원인 | 미제시 | 말초 비대칭 **기각**(미주 절단), **하향 insula(VISC)** 가설 |
| 자극 표적 | aBLA·pBLA·NAc | + **CeA·DLS**, DLS는 선호 **감소** |
| 위계 모델 | Fig 6f **도식** | Summary **산문**("drives or permits") |

## 관련 페이지
- [[concept-flavor-nutrient-conditioning]] — Sclafani 50년 paradigm. 본 논문이 회로 정체 규명.
- [[concept-basolateral-amygdala]] — 본 논문이 만든 새 hub 페이지.
- [[concept-dopamine-reward-system]] — VTA-DA 다원화의 결정적 증거.
- [[concept-cck]] — CCK+가 VTA-DA subset marker로 격상.
- [[concept-vagal-afferent-neurons]] — gut sensor → vagus → nodose → hindbrain → VTA 경로.
- [[concept-interoception]] — 본 논문은 interoceptive learning의 정점 사례.
- [[grove-2022-dopamine-subsystems-track-internal]] — 같은 그룹의 직접 전작 (water/osmolarity).
- [[aitken-2024-negative-feedback-control-of-hypothalamic]] — 같은 Knight lab의 orosensory 짝: 맛→DMH^LepR→AgRP 음성 피드백(본 논문은 post-oral nutrient→VTA-DA) (Neuron 2024).
- [[person-knight-zachary]] — 교신저자 인물 hub.
- [[weber-2025-interoceptive-origin-reinforcement-learning]] — RL 이론적 framework로 본 논문 결과를 통합.
- [[knight-liberles-2025-interoception]] — 같은 호 editorial.
- [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] — DA 신호의 다채널성 또 다른 차원.
- [[lee-2024-feature-specific-prediction-error]] — DA heterogeneity의 RPE 변형 (이 BLA 채널은 RPE 아닐 가능성).
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 5 maladaptive types의 회로 분리.
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — DMH GLP-1R cognitive satiation과 평행.
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] — NMPU framework의 회로 매핑.
- [[thanarajah-2019-food-intake-recruits-orosensory]] — 인체 PET; 지연 post-ingestive DA·BLA 소견이 본 설치류 VTA-DA-CCK→aBLA 회로와 호응 (Cell Metab 2019).
- [[proposal-oral-fat-taste-pleasure-desire]] — 본 fat post-oral 회로(GPR40/120/CD36→aBLA)를 구강(orosensory) 지방 신호와 분리·대조하는 연구계획서.
- [[concept-parabrachial-cgrp-alarm]] — **대조**: 영양소 강화 학습 회로(VAN→hindbrain→VTA-DA-CCK→left aBLA D1R)에 PBN이 명시되지 않는다. CTA(PBN 필요)와 갈리는 지점.
- [[essner-2026-brainstem-sensing-of-multiple-body]] — **편측성이 발견이 되는 쪽과 한계가 되는 쪽의 대비**. 본 논문이 좌우 분리를 핵심 결과로 삼는 데 비해, 같은 섭식 축의 LPBN 기록 연구는 전 실험을 **좌반구에서만** 수행하고 "InsCtx의 좌우 비대칭이 마우스·사람에서 보고돼 있어 우반구 InsCtx→LPBN 입력에서는 결과가 다를 수 있다"를 한계로 적었다(LPBN 자체의 좌우 분업 여부는 불분명) (Neuron 2026, Andermann).
- [[khorisantono-2026-the-human-hypothalamus-encodes]] — 인간 구강 층의 짝. ⚠️ 시상하부 좌표가 좌측에 몰렸지만 **편측성을 검정하지 않아** 이 페이지의 좌우 비대칭과 직접 비교할 수 없다.
