---
title: Melanocortin system
type: concept
created: 2026-05-25
updated: 2026-11-29
aliases: [melanocortin pathway, POMC-MC4R system]
---

> [!takeaway] 연구 방향 관점의 핵심
> Melanocortin system = **POMC·MC4R·MC3R·AgRP가 형성하는 hypothalamus 식욕 조절의 분자 backbone**. 인간 단일유전자 비만의 대부분 원인 회로 + setmelanotide 표적. 사용자 lab의 임상 환자 정밀의학·DTx의 회로 기반.

# Melanocortin system

## 구성
1. **POMC** (precursor) → enzymatic processing → α-MSH, β-MSH, γ-MSH, ACTH, β-endorphin.
2. **MC1R–MC5R** (G protein-coupled receptors).
   - MC1R = 피부 melanocyte.
   - **[[concept-mc3r|MC3R]]**·[[concept-mc4r|MC4R]] = 식이·EE 핵심. MC3R = rheostat/boundary, MC4R = sustained driver ([[seiler-2026-dual-activation-of-mc3r-and|Seiler 2026]]).
   - MC2R = adrenal cortex (ACTH receptor).
3. **AgRP** = MC3R/MC4R **inverse agonist** (전형).
4. **Agouti** = 피부 MC1R 길항.

## 회로
- ARC POMC → α-MSH → PVN·DMN·LHA MC4R → 식이 ↓ + EE ↑.
- ARC AgRP → MC4R 차단 + GABA·NPY → 식이 ↑.
- 두 집단 상호 길항 + 인근 BNC2 (Tan HL 2024) 보조.
- **위협 맥락의 POMC 출력**: 굶긴 쥐가 학습된 위협을 만나 먹기를 끊는 수 분 단위 결정을 ARC POMC가 매개하며, 하류는 α-MSH → PVN CRH → HPA축이다 — 조건화군에서 Crh⁺ 뉴런의 **90%가 c-fos 공발현**(비조건화 30%), PVN CRH c-fos가 ARC POMC c-fos와 상관(r²=0.44, p=0.02), 혈중 CORT↑. ARC POMC를 hM4Di로 억제하면 섭식 지연과 freezing이 **함께** 줄고(n=5/군), POMC-vGlut2-KO는 표현형이 없어 전달물질은 glutamate가 아니라 α-MSH로 보인다 ([[miralpeix-2026-hypothalamic-pomc-neurons-gate|Miralpeix 2026]]). ⚠️ POMC→CRH 직접 연결·α-MSH 방출·MC4R 관여는 모두 미검증(저자 명시).
- ⚠️ **AgRP의 보상축 출력은 멜라노코르틴 길항이 아니다**: PVH 국소 주입에서 **NPY만** 음식-dopamine·섭취를 증폭하고 MC4R 길항제 **SHU9119는 무효**(GABA_B baclofen도 무효), PVH **Y1R 뉴런 억제**가 AgRP 활성 효과를 재현했다 ([[bacharach-2026-a-hypothalamic-circuit-links-hunger|Bacharach 2026]], preprint). 위 "ARC AgRP → MC4R 차단 + GABA·NPY"(전형 서술)는 **섭식 항상성 축에 한정**해 읽어야 하며, hunger→mesolimbic dopamine 게이팅은 NPY–Y1R 쪽이다.

## 인간 단일유전자 비만 (★)
- **MC4R** 변이 가장 흔 (~5% 중증 조기 비만, Farooqi 2003 NEJM).
- **POMC** 변이 (희귀): 비만 + 부신부전 + 붉은 머리카락 (Krude 1998).
- **PCSK1** (PC1/3): POMC processing 효소 결손 (Jackson 1997, O'Rahilly 1995).
- **LEPR** (Clément 1998).

## Setmelanotide
- MC4R full agonist.
- POMC·LEPR·PCSK1·BBS 결핍 환자 임상 승인.
- EE 6.4% ↑ (Chen 2015), 일반 비만에 약함 (회로 보존 환자만).

## Heterogeneity (재정의)
- POMC subset (LepR·InsR·GLP1R·Drd2·5HT2C·CB1R·**Ghost POMC**) — [[jouque-2025-beyond-satiety-unraveling-the|Jouque 2025]].
- AgRP subset (ARC·**Hindbrain**·Pituitary·Adrenal) — [[faour-2025-emerging-role-of-agrp|Faour 2025]].
- MC4R subset = PVN·DMN·LHA·NTS·DMV·IML·spinal V2a 각자 다른 기능.
- **두 갈래의 분자적 분기점(leptin-STAT3)**: 같은 LepR–STAT3를 쓰면서도 STAT3 표적이 집단마다 갈린다 — AGRP/LepR → `Otp`·`Acvr1c`, POMC/LepR → `Ryr3`·`Lin28b`, BNC2/LepR → `Prex2`·`Kctd8` (ob/ob + leptin 시간대별 snRNA-seq 24,198핵·snATAC-seq 33,899핵). 성체 ARC에서 `Otp`를 CRISPR로 지우면 leptin의 AgRP 발화 억제와 급성 섭식 억제가 사라지고 10주간 지방량 중심 체중 증가 ([[tan-2026-single-cell-multi-omics-identify-otp|Tan 2026]], preprint).
- **DIO에서는 정식 ARC 두 갈래가 조용하다**: 15주 HFD에서 pSTAT3⁺ Lepr 뉴런의 **60% 이상**을 ventral DMH–caudal ARC의 Lepr/Glp1r 집단이 차지하고(해당 집단 21.1±1.1% vs chow 0.33±0.2%), Agrp·Pomc는 소폭 증가에 그친다. 즉 비만의 '렙틴 저항'은 신호 소실이 아니라 **대부분 세포형이 LepR 신호를 더 올리지 못하는 천장 + 한 집단의 동원**이다 ([[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons|Belmont-Rausch 2026]], EMBO J).

## De Solis 2024 model
- 식이 = AgRP **활성 + POMC 억제 동시** + PVN^Npy1R → NTS^Th+.
- Insulin·gluconeogenesis는 segregated autonomic branch.

## 발달
- POMC progenitor → POMC·AgRP·Kiss1 ploidy fate (Padilla 2010, Sanz 2015).
- Postnatal leptin surge → projection 발달 (Bouret 2004).
- 모체 비만 = NPY:POMC ratio 변화 + Ascl1 ↓ + epigenetic remodeling.

## 사용자 lab 함의
- 사용자 임상 환자 melanocortin pathway 변이 screening 가치.
- **MC4R agonist + [[concept-glp-1|GLP-1]] agonist 병용** 미래 path (Park 2025 + setmelanotide).
- Ghost POMC 가설 = 사용자 lab의 회로 가소성 모델 후보.

## 관련 페이지
- [[concept-pomc-neurons]] · [[concept-npy-agrp-neurons]] — 1차 뉴런.
- [[concept-mc4r]] — 핵심 수용체 (sustained driver).
- [[concept-mc3r]] — energy rheostat/boundary 수용체.
- [[seiler-2026-dual-activation-of-mc3r-and]] — MC3R/MC4R dual agonist NHP 감량 (division of labor).
- [[concept-ghost-pomc-neurons]] — atypical POMC.
- [[concept-arcuate-nucleus]] — 위치.
- [[concept-paraventricular-nucleus]] — 핵심 표적.
- [[concept-leptin]] — POMC 활성 호르몬.
- [[jouque-2025-beyond-satiety-unraveling-the]] — POMC heterogeneity.
- [[faour-2025-emerging-role-of-agrp]] — AgRP heterogeneity.
- [[perakakis-2021-leptin-in-leanness-and-obesity]] — 임상.
- [[rosenstock-2026-cagrilintide-semaglutide-cagrisema-as]] — amylin(cagrilintide)+GLP-1 복합 CagriSema; amylin·MC 상보적 포만 회로 임상(REIMAGINE 3).
- [[overview-next-gen-incretin-obesity-drugs-2026]] — 차세대 비만약 hub.
- [[concept-hippocampus-feeding]] — MCH(LH orexigenic neuropeptide)는 melanocortin 계열과 명칭만 유사할 뿐 별개 시스템(대비; Halpern 2023 인간 dlHPC).
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[azevedo-2020-a-limbic-circuit-selectively-links]] — [[concept-lateral-septum|lateral septum]] LS^Nts의 20%가 `Mc3r`⁺ — 멜라노코르틴 수용체의 limbic system 좌표(인과 미검증) (eLife 2020).
- [[wang-2015-whole-brain-mapping-of-the-direct]] — ★ 멜라노코르틴 **세 갈래 투사 뉴런(ARC POMC·NTS POMC·ARC AgRP)을 하나의 배선 지도**로 정렬한 해부 backbone. **12개 핵(BST·DM·LH·Rch·TC·PVN·ARC·PAG·EW·LPB·RMg·ROb)이 셋 모두에 직접 투사** = 계 전체를 동시에 조율할 수 있는 공통 상류. 세 집단 모두 주요 입력원으로 **역방향 투사**를 되보냄 (Front Neuroanat 2015).
- [[bonnefond-2026-the-genetics-of-obesity]] · [[concept-obesity-genetics]] — 단일유전자 비만 >85형 중 절반 이상이 leptin–melanocortin 경로; setmelanotide 3상(POMC/PCSK1 80%·LEPR 53%가 ≥10% 감량), FDA ≥2세 POMC·PCSK1·LEPR·BBS 승인, 이형접합 MC4R·PWS에선 미미 (Nat Metab 2026).
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — melanocortin 계를 **몸–뇌 소통의 관문**으로 재서술한 Neuron 리뷰. AgRP/POMC가 보상·학습·실행기능·사회행동까지 조형하고 말초에 대사 상태를 부과한다. ⚠️ MC4R **작용**이 AD 유사 모형 인지를 개선하는데 일부 기분·불안 패러다임에서는 **길항**이 유리 — 저자들은 회로 특이성으로 설명하되 집단을 특정하지 않는다.
