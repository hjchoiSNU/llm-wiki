---
title: "Lateral hypothalamus and eating: cell types, molecular identity, anatomy, temporal dynamics and functional roles"
type: paper
created: 2026-04-30
updated: 2026-11-29
source: "raw/2025 EMM Lateral hypothalamus and eating cell types, molecular identity, anatomy, temporal dynamics and functional roles.pdf"
authors: [Cheon DH, Park S, Park J, Koo M, Kim HH, Han S, Choi HJ]
year: 2025
journal: "Experimental & Molecular Medicine 57:925–937"
---

> [!takeaway] 연구 방향 관점의 핵심
> **사용자 lab의 LH 종합 리뷰.** LH를 4개 해부학적 subdivision (amLH, alLH, pmLH, plLH) × 다양한 분자 cell type (Vgat, Vglut2, Lepr, Nts, Orx, Mch, Crh, Penk, Gal 등) × 두 시간척도 phase (appetitive vs consummatory)로 정리. **LH는 [[kim-2024-unified-theoretical-framework-underlying-regulation|Need-Motivation-Pleasure-Utility framework]]에서 Motivation의 통합 hub** — ARC AgRP의 need 신호를 받아 VTA·NAc로 전달. Homeostatic·pleasure-induced·stress-induced 세 가지 섭식 모두 매개. DBS·gene therapy 표적의 임상 의미도 제시.

# Cheon et al. 2025 — Lateral hypothalamus and eating (EMM SOTA review)

## 한 줄 요약
LH의 세포 다양성, 4개 subdivision, 시간 동역학, 기능적 역할을 종합. **Cell type × Anatomy × Temporal dynamics 3차원** 통합 framework.

## 1. 분자 cell types (Figure 1)

| 신경전달물질 | 주요 markers (overlap) |
|---|---|
| **GABAergic** (Vgat) | Lepr, Crh, Nts (~80%), Penk (~42%), Gal (~50%) |
| **Glutamatergic** (Vglut2) | Orx, Mch (Vglut1·2), Nts (~20%), Penk (~52%) |
| **Camk2a** | 대부분 Vglut2 (~64-79%); Vgat 발현 일부 |

핵심 포인트:
- **Nts** 뉴런 95%가 Gal 공발현; **MC4R 뉴런의 약 75%가 Nts를 공발현**(원문 p.2 "about 75% of Mc4r neurons also coexpressing Nts" — 방향 주의, 'Nts의 75%가 MC4R'이 아님). Nts는 ~80% Vgat / ~20% Vglut2.
- **Lepr** 뉴런: **LH GABAergic 뉴런의 약 20%**(원문 'Lepr neurons' 절, ref 14·48·56 — ARC가 아니라 **LH** 기준). 공발현은 양방향으로 구분: **Crh 뉴런의 ~50%가 Lepr를, Lepr 뉴런의 ~52%가 Crh를** 발현(원문 p.2). 대부분 Vgat 양성이나 **~40%는 Vgat 음성**이라는 보고도 병기. ※ 사용자 lab 원저 [[lee-2023-lateral-hypothalamic-leptin-receptor|Lee 2023]]의 자체 매핑은 **LH GABA의 4%**(선행 보고는 <20%, 논문은 '4–20%'로 범위 병기)이고 그중 63%가 food-specific — 리뷰의 ~20%와 원저의 4%를 구분해 인용할 것.
- **Orx 뉴런**: 거의 모두 Pdyn ([[concept-dynorphin-kappa-opioid|dynorphin]]), Penk 공발현; Nts 일부 공발현.
- **Mch 뉴런**: Orx과 별도 집단; Cart, Npy5r, Mc4r, Lepr 공발현.
- 단일 세포가 Vgat·Vglut2 동시 발현하는 경우도 — 전통적 GABA/Glut 이분법 약화.

## 2. 해부학적 subdivision (Figure 2, Table 1·2)

좌표 기반 (bregma 기준):
- **amLH** (anteromedial): AP −0.8~−1.5, ML <1.0
- **alLH** (anterolateral): AP −0.8~−1.5, ML >1.0
- **pmLH** (posteromedial): AP −1.5~−2.2, ML <1.0
- **plLH** (posterolateral): AP −1.5~−2.2, ML >1.0

각 subregion이 별도의 cell composition과 projection 패턴을 가짐. 예:
- **amLH Vgat → VTA / LC** → 식이 ↑
- **alLH Vgat → PAG / PVH** → 식이 영향 다양
- **pmLH Lepr → seeking + consummatory** ↑ (Lee YH 2023, 본 lab)
- **plLH Penk → PAG** → high-fat diet 과식 (스트레스 매개)

### Upstream (Table 2)
- ARC AgRP → amLH, alLH (식이 ↑)
- LS, mPFC, IC, PBN → 다양한 subregion (식이 억제)
- BNST Vglut2 → pmLH (식이 ↑)

## 3. 시간 동역학 (Figure 3)

**Appetitive phase** (탐색/접근) vs **Consummatory phase** (섭취) 분리:

| Cell type | Appetitive | Consummatory |
|---|---|---|
| **GABAergic** (LH^Vgat) | 활성 ↑ peak at food contact | 일부 sustained ↑ (별도 subset) |
| **Lepr** | 활성 ↑ | 별도 subset이 sustained ↑ |
| **Glutamatergic** (LH^Vglut2) | sharp peak at contact | sharp ↑ time-locked (다른 subset) |
| **Camk2a** | hunting 중 ↑ | rapid baseline 회복 |
| **Orx** | sustained ↑ throughout appetitive | 식사 시작 시 급감 (post-ingestive 전) |
| **Mch** | 약 ↑ | **sustained ↑ during consumption** (Orx과 정반대) |

핵심 통찰:
- LH GABAergic은 **별도의 appetitive와 consummatory 뉴런 집단**을 가짐.
- **Glutamatergic 뉴런은 brake** — food contact 시 활성 ↑, aversive tastant에 더 강하게.
- **Orx는 foraging/anticipation**, **Mch는 consumption sustain**.

## 4. 기능적 역할

### Associative learning
- LH^Vglut2 → DMH Lepr → ARC AgRP 회로가 food cue가 AgRP를 빠르게 inhibit하는 학습된 기전 (Berrios 2021).
- LH GABAergic도 cue-food 연합 학습 필수.

### 3가지 섭식 type
- **Homeostatic eating**: LH Lepr·Orx가 leptin·ghrelin 매개; ARC AgRP가 LH로 positive reinforcement.
- **Pleasure-induced eating**: LH GABAergic → VTA GABAergic 억제 → DA disinhibition → NAc DA ↑. Sated 동물에서도 palatable food 섭취 유도. LH GABAergic 뉴런이 **palatability 인코딩** (caloric value 아님).
- **Stress-induced eating**: 사회 스트레스로 LH-VTA glutamatergic synapse 강화; LH Penk 뉴런이 predator odor → high-fat overconsumption.

## 5. 임상 시사

- **Bilateral LH DBS**: 난치성 비만 임상 시도, 안전성·체중·대사 ↑ ([[whiting-2013-lateral-hypothalamic-area-deep|Whiting 2013]], [[whiting-2019-deep-brain-stimulation-of|Whiting 2019]]).
- **Chemogenetic gene therapy** (LH GABAergic in non-human primate, [[ha-2024-hypothalamic-neuronal-activation-non-human|Ha 2024]], 동일 lab): 식이 행동 조절 가능 — 향후 새로운 비만 치료 path.

## 관련 페이지
- [[concept-lateral-hypothalamus]] — 본 페이지의 개념 hub.
- [[person-choi-hyung-jin]] — 본 lab.
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] — LH가 motivation hub인 이론.
- [[concept-arcuate-nucleus]] — LH의 핵심 입력원 (AgRP).
- [[concept-npy-agrp-neurons]] — DMH Lepr/LH^Vglut2 → AgRP 회로.
- [[concept-dopamine-reward-system]] — LH→VTA→NAc 회로.
- [[concept-leptin]], [[concept-ghrelin]] — LH에 직접 작용.
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — LH GLP-1R 일부.
- [[jia-2026-novelty-exploration-activated-ensemble-in]] — 본 리뷰를 인용(ref46); LH salience hub 논리를 통증·정서·novelty 축으로 확장 (Nat Commun 2026).
- [[chen-2025-the-integrated-function-of-the]] — 같은 시기 LHA 세포타입·에너지 항상성 종합 리뷰(비-사용자 lab); 본 리뷰와 상보적 LH taxonomy 레퍼런스 (Cells 2025).
- [[rossi-2023-control-of-energy-homeostasis]] — LHA cell-type 에너지항상성 외부 종합 리뷰.
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[ha-2024-hypothalamic-neuronal-activation-non-human]] — 본 리뷰가 임상 전망으로 언급한 NHP LHA GABA chemogenetic 유전자치료 원저(동일 lab, Neuron 2024).
- [[sumarli-2026-multidimensional-control-of-ingestive-behavior]] — 본 리뷰의 LH^Nts 항목에 대응하는 인과 침묵 실험(총 섭취 불변·음수/각성/자발운동 손상, bioRxiv 2026).
- [[gordon-2026-lateral-hypothalamic-control-of-the]] — 본 리뷰의 **"GABAergic=engine / Glutamatergic=brake"** 이분법에 **연속 ratio 변수**를 더한다: 소비 중 두 집단이 함께 켜지되 가치에 대한 **부호가 반대**이고, 그 비가 striatum 전후축 도파민 지형을 인과적으로 세운다 (Neuron 2026, Stuber lab). 개념 [[concept-striatal-dopamine-gradient]].
- [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] — 이 리뷰의 "LH GABAergic은 별도의 appetitive·consummatory 집단" 서술을 단일세포 종단 추적으로 정밀화한 SNU 김성연 lab 연구: LH^Vgat salience ensemble vs ingestion ensemble (Cell Rep 2026). ⚠️ 긴장 둘(병기): appetitive(cue) 세포가 **혐오 열자극에도 반응**하는 salience 코더라는 점은 "LH^Vgat appetitive = 음식 추구" 해석과, 위내 먹이 주입 반응이 구강 반응과 겹친다(r = 0.40)는 점은 "palatability 인코딩, calorie 아님" 서술과 맞지 않는다.
- [[jung-2022-a-forebrain-neural-substrate-for]] — 같은 LH^Vgat의 비섭식 기능: 행동성 체온조절에 필요, 열 자극 집단과 칼로리 집단 분리 (Neuron 2022, SNU 김성연 lab)
- [[jennings-2015-visualizing-hypothalamic-network-dynamics]] — 이 리뷰의 "LH GABAergic은 별도의 appetitive·consummatory 집단" 서술과 Figure 3 표(LH^Vgat subset A/B)의 **1차 출처**. microendoscope로 nose-poke(appetitive)·lick(consummatory) 반응 세포가 비중첩임을 보임 (Cell 2015, Stuber lab).
- [[siemian-2021-lateral-hypothalamic-lepr-neurons]] — 본 리뷰가 "Lepr = LH GABAergic의 ~20%"로 인용한 근거 계열(Schiffino 2019)을 쓴 같은 lab의 후속(Cell Rep 2021, NIDA Aponte). LH^Vgat 모집단과 LH^LepR를 같은 과제 묶음으로 비교해 **LepR는 섭취·체중·운동·불안 유사 행동을 전혀 바꾸지 않고 appetitive(cue 변별 학습·RTPP·sucrose CPP)만 바꾼다**고 보고한다. ⚠️ Figure 3 표의 "Lepr: appetitive 활성↑ / 별도 subset이 consummatory sustained↑"는 상관 영상 근거이고, 이 논문의 인과 조작은 consummatory 구동을 지지하지 않는다. 비율도 본 리뷰 ~20% vs 사용자 lab 실측 4%([[lee-2023-lateral-hypothalamic-leptin-receptor|Lee 2023]])로 갈려 있어, "부분집합 vs 모집단" 비교 해석 시 어느 비율을 쓰는지 밝혀야 한다(병기).
- [[liu-2023-an-iterative-neural-processing]] — LH^GABA(GAD2)를 섭식 조각 **개시** 노드로 규정했다(ARC^AgRP 준비 → LH^GABA 개시 → DRN^GABA 유지; Neuron 2023, Wang lab). ⚠️ 본 리뷰의 "LH GABAergic이 palatability 부호화"와 긴장: LH^GABA 반응 정점은 땅콩버터·일반 먹이·포만 탐침에서 비슷했고, 쾌락 섭식에서 정점이 커진 것은 DRN^GABA였다(bulk photometry, onset 정점 기준).
- [[de-vrind-2019-effects-of-gaba-and]] — LH^LepR hM3Dq 활성 → 섭식↓·운동↑·체온↑, LH^Vgat 활성 → 체온↑·운동↓·갉기(실제 섭취 불변) (Obesity 2019, Adan lab). 주입 AP −1.2(10° 각도, 끝점 ML 약 1.0 mm로 위키 추정) → 본 리뷰 분류상 amLH/alLH 경계. 'anterior LepR 활성 = 섭식↓ vs pmLH LepR(Lee 2023) = ↑' 아영역 대비에 부합하는 사례(연결 가설).
- [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]] — 본 리뷰 §Associative learning의 "LH GABAergic도 cue-food 연합 학습 필수"의 **실험 원전**(Curr Biol 2017, GAD-Cre rat). cue 구간 한정 광억제가 학습·발현을 모두 막고 섭취는 보존하며, **VTA 말단 억제는 학습을 촉진**한다. ⚠️ 리뷰가 LH를 Motivation 통합 hub로 둔 것과 달리 이 결과는 LH^GABA→VTA를 **학습 조절(teaching signal gain)** 축으로 본다 — 병기.
- [[sharpe-2024-the-cognitive-lateral-hypothalamus]] — 본 리뷰 'Associative learning' 절의 'LH GABAergic도 cue-food 연합 학습 필수'를 이론으로 확장한 Sharpe의 Opinion(Trends Cogn Sci 2024). LH^GABA는 보상 **근접** cue 학습을 밀고 중립·원위 cue 학습은 억누르는 dial이라는 주장이다(과활성 = 중독, 저활성 = 조현병). 본 리뷰의 'LH = Motivation hub' 프레임에 **학습 편향 축**을 더하는 외부 레퍼런스다. ⚠️ Opinion은 항상성 중심 LH 리뷰들(Rossi 2023 등)을 비판 대상으로 삼고, LepR를 'leptin-releasing'으로 잘못 적는다.
- [[rossi-2019-obesity-remodels-activity-and]] — §3의 "Glutamatergic 뉴런은 brake"에 **상태·식이 변조**를 더하는 원저(Science 2019, Stuber lab): 같은 LHA^Vglut2 뉴런의 sucrose 반응이 **prefed > 24 h fast**(포만 부호화)이고, 만성 HFD 12주에 반응·휴지기 활동·내재 흥분성이 감소. LHA scRNA-seq에서 HFD 전사체 변화·**인간 BMI 유전 연관이 Vglut2 클러스터에 최대** — 본 리뷰의 LH GABA(LepR) 중심 축을 보완하는 비만 쪽 근거. 공개 데이터(GSE130597)로 Lepr⁺·Crh⁺·Nts⁺ 아집단 HFD DEG 재분석 가능(연결 가설).
- [[rossi-2021-transcriptional-and-functional-divergence]] — 본 리뷰 §1 표의 **Glutamatergic(Vglut2) subgroup(Orx·Pdyn·Pax6)** 과 §2 해부 subdivision을 **하나의 투사 축으로 묶은** 원저(Neuron 2021, Stuber lab): **anterior LHA·Pax6⁺ → LHb**, **posterior LHA·Pdyn⁺/Hcrt⁺ → VTA**로 갈리고, 전기생리(LHb 투사 더 흥분성)·in vivo 반응(VTA 투사 quinine 우세, LHb 투사 포만 시 더 반응)·호르몬 민감성(leptin이 반대 부호)까지 분기한다. §4의 "LH^Vglut2 = 섭식 억제" 서술에 **투사별 책임 분담**을 더하는 레퍼런스다.
- [[rossi-2018-overlapping-brain-circuits-for]] — Stuber lab의 feeding–reward overlap 리뷰(Cell Metab 2018). "homeostatic/hedonic 분리 불가" 주장은 본 리뷰의 homeostatic/pleasure/[[concept-emotional-eating|stress eating]] 3분류와 대비(세포타입으로 재배치).
- [[wang-2021-expansion-assisted-iterative-fish-defines-lateral]] — tuberal LHA(Bregma 약 −1.2~−1.4, 본 리뷰 기준 amLH/alLH 띠)의 EASI-FISH 지도. Otp/Meis2 × Vglut2/Vgat로 **약 60° 기운 diagonal band** 등 9개 분자 하위구역을 정의했고, 48개 타입 중 45개가 특정 구역에 농축됐다 (bioRxiv 2021, Sternson lab). ⚠️ 본 리뷰의 **좌표 격자 4 subdivision과 경계 논리가 다르다**(분자 층판이 ML 1.0 경계를 가로지름). ⚠️ §1 표의 **Mch = Glutamatergic(Vglut1·2)**은 'Pmch⁺의 92% 이상이 **Gad1+Slc17a6 공발현**'과 병기해야 한다. **'Nts 95% Gal 공발현'**도 병기 대상이다. 이 논문에서 Nts는 4개 클러스터로 갈리고, Gal 공발현이 명시된 것은 Inh-14 하나뿐이다(비율은 제시되지 않아 직접 비교는 불가).
- [[jennings-2013-the-inhibitory-circuit-architecture]] — 본 리뷰 §3의 **"Glutamatergic 뉴런은 brake"** 서술의 인과 원전(Science 341:1517, 2013, Stuber lab): Vglut2^LH 광활성 → 굶긴 마우스 섭취·food zone 체류↓(F1,36=13.31 / 13.12, P<0.001)·장소 혐오, 광억제 → 포만 중 섭식 유발·기호식 선호. ⚠️ §2 Upstream 표기 **"BNST Vglut2 → pmLH (식이 ↑)"** 와 병기 필요 — 이 원전의 경로는 **Vgat^BNST(억제성) → LH^Vglut2**이며, BNST 단시냅스 입력은 LH^Vgat에는 최소다(F1,20=38.50, P<0.001). 서로 다른 BNST 출력 집단일 수 있으나 "BNST→LH 섭식 촉진"의 1차 근거는 GABAergic 쪽이다.
- [[mickelsen-2019-single-cell-transcriptomic-analysis-of]] — 본 리뷰 세포타입 표의 1차 census(Nat Neurosci 2019, Jackson lab): LHA 7,129 세포 → 흥분성 15 + 억제성 15 클러스터, 각 marker를 RNAscope FISH + FACS 단일세포 qPCR로 교차검증. ⚠️ 표의 **"LH^Nts 95%가 Gal 공발현"** 과 긴장: 원문은 Nts⁺ 세포를 **70.8% GABA / 29.2% glutamate**로 나누고, **Gal 공발현은 Nts⁺Slc32a1⁺의 59.0%**(308 세포)이며 Nts⁺Slc32a1⁻에서는 0%다. **Cartpt 공발현도 Nts⁺ 전체의 18.1%(FISH)·19.5%(scRNA-seq)뿐** — 클러스터 이름(Nts+Cartpt)은 구분 marker이지 집단 전체의 공발현율이 아니다(병기). 반대로 **Trh의 전후축 구배**(Syt2형 anterior / Cbln2형 posterior)는 am/al vs pm/pl 격자와 같은 축으로 정렬된다.
- [[leinninger-2009-leptin-acts-via-leptin]] — 본 리뷰 'Lepr neurons' 절과 "Lepr 대부분 Vgat 양성" 서술의 **가장 이른 1차 근거**(Cell Metab 2009, Myers lab). Gad1^EGFP에서 LHA pSTAT3/LepRb 뉴런이 **전부 GAD67⁺**이고 **MCH·OX와는 완전 비중첩**(colchicine + 고용량 i.c.v. leptin 3 µg 이중 검증), Ad-iZ/EGFPf cre-유도 추적(dorsal perifornical LHA, n=11)에서 **VTA 조밀 투사·striatum/NAc 투사 없음**. intra-LHA leptin은 rat 섭식·체중↓, *Lep^ob/ob*에서는 250 pg로 VTA *Th*~2.5배·NAc DA~40%↑. ⚠️ 본 리뷰가 병기한 "Lepr 뉴런의 ~40%는 Vgat 음성"·[[rossi-2021-transcriptional-and-functional-divergence|glutamatergic LepR 축]]과 대조해 **"2009년 단백 수준 분석에서는 전부 GABA"** 로 한정 인용할 것.
- [[nieh-2016-inhibitory-input-from-the]] — LH→VTA→NAc·pleasure-induced eating 서술의 1차 원전(Neuron 2016, Tye lab). GABA성 disinhibition→NAc DA↑, glutamate성은 DA↓·회피.
- [[bonnavion-2016-hubs-and-spokes-of]] — 상위 리뷰 계보(J Physiol 2016, de Lecea·Jackson). 세 펩타이드 집단 분류·Nts 80/20·MC4R 75% Nts·MCH 전달물질 혼합 서술의 선행 리뷰.
- [[hoang-2021-the-basolateral-amygdala-and]] — §4 'LH GABAergic도 cue–food 연합 학습 필수'의 리뷰 맥락(Sharpe lab, Curr Opin Behav Sci 2021). LH^GABA는 근접 예측자 학습에 필요하고 원위 cue 학습에는 반대한다. BLA→LH→VTA 회로에서 LH가 cue의 **현재 동기 상태 관련성**(배고픈 동물에게 음식)을 평가한다는 가설로, LH^LepR hunger-gated Motivation과 같은 방향이다(연결 가설).
- [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] — 본 리뷰의 **Lepr 행과 'stress-induced eating' 절에 붙는 불안 축 1차 자료**(Nat Neurosci 2025, Korotkova lab). LH^LepR가 anxiogenic 자극에 흥분하고(EPM open arm-excited 34% vs closed 8%), 활성화는 불안을 줄이며, **밝고 새로운 arena에서만** 섭식 개시를 앞당긴다(P=0.0286; 익숙·어두운 우리 무효). 좌표 AP −1.3·ML 0.9로 본 리뷰 분류상 **amLH** 쪽이며([[petzold-2023-complementary-lateral-hypothalamic-populations|Petzold 2023]]과 동일), 분자적으로 Lepr⁺가 **Gal⁺/Ebf1⁺**와 **Tac1⁺/Htr2c⁺/Opcml⁺** 두 클러스터로 갈린다(GSE188646 재분석) — 본 리뷰의 cell type 표에 ED·불안 위험 유전자 축을 더할 수 있다.
- [[yamanaka-2003-hypothalamic-orexin-neurons-regulate]] — 본 리뷰의 "Homeostatic eating: LH Orx가 leptin·ghrelin 매개" 서술의 1차 근거(Neuron 2003, Sakurai·Yanagisawa lab). OX 뉴런의 포도당·leptin 억제·ghrelin 흥분(해리 세포)과 단식 유발 각성의 OX 의존성. ⚠️ leptin의 OX 작용이 직접인지(이 논문) 간접인지([[leinninger-2011-leptin-action-via-neurotensin|Leinninger 2011]])는 열린 문제로 병기.
- [[harris-2005-a-role-for-lateral]] — ★ 본 리뷰 §temporal dynamics 표의 **"Orx = appetitive 내내 상승, 식사 시작 시 급감"**·"Orx는 foraging/anticipation" 서술에 **보상 cue·재발 축을 더하는 1차 원전**(Nature 2005, Harris & Aston-Jones). morphine·cocaine·**음식** CPP 표현 중 **LH orexin 뉴런 48–52%가 Fos⁺**(비조건화 17±2%)이고 선호와 **R=0.72–0.90** 비례; 소거된 선호를 **LH 국소 Y4 작용제(rPP)** 와 **VTA orexin A 주입**이 복원하고 **OX1R 길항제가 차단**한다. 본 리뷰의 **4 subdivision 격자**와 맞물리는 지점: Harris는 **fornix lateral = LH, fornix dorsal·medial 0.4 mm = PFA, 그 medial = DMH**로 나누고 **LH에서만** 선호와의 상관을 얻었다(PFA·DMH는 P>0.20) — 즉 **ML 축 기준 아영역 특이성**이다. ⚠️ 음식 CPP는 **금식 없이** 수행돼 **Need 없이 cue만으로 작동하는 Motivation** 사례이며([[kim-2024-normative-framework-dissociates-need|Kim 2024]] 축에 추가), **novel object 보상에서는 LH orexin이 무반응(18±2%)** 이라 작용 범위는 소비성 보상 cue로 한정된다(병기).
- [[domingos-2013-hypothalamic-melanin-concentrating-hormone]] — §3 표의 **"Mch = consumption sustain"**에 붙는 인과 원전 중 하나(eLife 2013, Friedman lab). sucralose 섭취와 짝지은 MCH 20 Hz 자극은 lick과 striatum DA(+69%)를 늘리고 sucrose 선호를 82% → 20%로 뒤집는다. MCH 제거는 sucrose lick·DA(+118%)·sucrose-over-sucralose 선호(→ 40%)를 없앤다. **단맛 선호는 그대로**다 → MCH는 섭취물의 **영양(post-ingestive) 가치** 채널이다. ⚠️ §1의 **"Mch 뉴런: … Lepr 공발현"**과 긴장: 이 논문은 "MCH 뉴런은 LepR를 발현하지 않는 것으로 보인다"(Leinninger 2011 인용)고 쓴다. [[leinninger-2009-leptin-acts-via-leptin|Leinninger 2009]]도 LepRb^EGFP–MCH 공존을 검출하지 못했다(병기).
- [[subramanian-2023-hypothalamic-melanin-concentrating-hormone-neurons]] — ⚠️ 본 리뷰 §3 표의 **"Mch = appetitive 약 ↑ / consummatory sustained ↑(Orx과 정반대)"** 에 대한 rat 반례·보강(Nat Commun 2023, Kanoski lab). MCH 광계측은 학습된 소리 cue(P=0.0042)·음식 맥락 진입(P=0.0001)에 뚜렷이 반응하고 cue 반응이 추구 행동을 예측하며(R²=0.5039; 진입 반응↔선호전환 R²=0.7448), 화학유전 활성이 PIT 레버 압하·CPP를 키운다 → **appetitive 성분이 "약하다"고 요약하기 어렵다**. 섭취 쪽은 리뷰 서술과 정합하되(섭취 중 상승·지속), **식사 초기 최대 후 감쇠**하고 총 섭취 칼로리를 예측(R²=0.9299)해 **appetition** 신호로 해석된다. ⚠️ 종(rat)·학습된 cue 과제·기능 상실 실험 부재를 함께 적을 것.
- [[linders-2022-stress-driven-potentiation-of-lateral]] — ★ 본 리뷰 §3 "Stress-induced eating"의 **"사회 스트레스로 LH-VTA glutamatergic synapse 강화"** 한 줄이 인용하는 1차 원전(Nat Commun 2022, Meye·Adan lab). 요약에 빠진 세 가지를 보충한다: ⑴ 가소성이 **mPFC 투사 VTA^DA에만** 생기고 NAc medial shell 투사에는 없다(rectification KS p=0.006 vs NS), ⑵ 기전은 **후시냅스 GluA1-AMPAR 증가**(AMPAR/NMDAR F(1,23)=14.72, p=0.001; PPR 불변)이고 **VTA 내 dexamethasone 1 µg 주입이 이를 모사**해 지방 섭취를 늘린다(F(1,9)=7.03, p=0.03), ⑶ **1 Hz × 30 min 광유전 LFS로 depotentiate하면 스트레스성 지방 과식이 사라진다**(interaction stress×virus F(1,96)=7.16, p=0.009). chow는 늘지 않고(PSD2에는 감소) 체중도 불변 — "기호성 선택 편향"이다.
- [[tan-2022-lateral-hypothalamus-calcium-calmodulin-dependent-protein]] — ⚠️ 본 리뷰 §1의 **"LH는 분자 정체(molecular identity)로 세포를 정의해야 한다"** 는 요구에 대한 **반면교사 사례**(Research 2022, Zhejiang Chen lab). transgenic line이 아니라 **AAV-CaMKIIα 프로모터**로 정의한 LH 집단을 켜면 well-fed 마우스가 크리켓 5마리를 전부 사냥·섭취하고 사료 섭취도 폭증하지만(n=6, P<0.0001), 그 집단은 **vGluT2와 63.87%만 중첩**하고 **36.13%는 vGluT2⁻·비GABA성 미확인**이다. 저자들은 선행 "LH^Vglut2 = 섭식 brake"와의 모순을 바로 그 **미규명 36%**에 돌린다 — 즉 강한 행동 표현형을 얻고도 세포 정체는 미정으로 남았다. §3 표에 LH 행을 추가할 때 **프로모터 정의 집단의 해석 한계**를 함께 적을 근거다.
- [[concept-lh-gabaergic-neurons]] — LH^Vgat hub. 본 리뷰의 GABAergic 행(펩타이드 공발현·palatability 인코딩)을 1차 census와 대조해 한정했다(§1.4·§5-10)
