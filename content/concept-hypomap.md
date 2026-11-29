---
title: HypoMap — single-cell hypothalamus atlas
type: concept
created: 2026-05-25
updated: 2026-11-29
aliases: [HypoMap, hypothalamus single-cell atlas, human hypothalamus atlas]
---

> [!takeaway] 연구 방향 관점의 핵심
> **hypothalamus single-cell sequencing era의 표준 resource**. Mouse HypoMap (Steuernagel 2022 Nat Metab) + 인간 atlas (Tadross 2025 Nature)가 cell type-level resolution 제공. 사용자 lab의 LH·DMH·ARC 회로를 분자 cluster 수준으로 정의 + **인간에서 GLP-1R·LepR 공발현 POMC** 등 종간 차이 확립 → 약물 표적 인간 번역 ground truth.

# HypoMap & 인간 hypothalamus atlas

## Mouse HypoMap (Steuernagel et al. 2022 Nat Metab)
- 18 single-cell/single-nucleus RNA-seq dataset 통합.
- **384,925 세포**, 465 unique cluster.
- 전 hypothalamus 영역 (preoptic → ventroposterior).
- Annotation: glutamatergic·GABAergic neuron + astrocyte·ependymal·oligodendrocyte·microglia·endothelial.
- bacTRAP으로 Glp1r+·Pnoc+ 등 cross-region heterogeneity 매핑.
- Yeo·Brüning lab.

## 인간 hypothalamus atlas (Tadross et al. 2025 Nature)
- BMI-normal donor **11명**.
- snRNA-seq **433,369 세포** + 10X Visium spatial transcriptomics (9 antero-posterior slice).
- 5 level multi-cluster, **452 unique cluster**.
- 3D spatial 매핑 완료.

## 종간 비교 핵심 발견
| 비교 | Mouse | Human |
|---|---|---|
| ARC neuron well-shared | AgRP·POMC·AVP 등 | 동일 |
| DMH heterogeneity | 단순 | **더 복잡** |
| ARC·VMH·DMH cluster | 33% 인간-specific | — |
| **POMC LepR·GLP1R** | **분리된 cluster** | **co-express** ★ |
| Sst+/Glp1r+ | Glp1r 있음 | Glp1r **없음** |
| SST+/GAL+/CALCR+/GLP1R+ | Glp1r 없음 | 있음 |
| Mouse Glp1r POMC cluster | Glp1r marker | 인간 매칭은 **CALCR** 발현 |

→ **약물 표적 종간 발산** — rodent atlas만으로 인간 임상 예측 부족.

## Macaque atlas (Lei 2024 Cell Metab)
- 8 male macaque, **465,632 세포** (3 control + 3 obese + 2 T2DM).
- Obesity vs T2DM 별 differential expression — INF·PVN·neuron·microglia·[[concept-tanycytes|tanycyte]] 모두 변화.
- POMC+/TBX3+ in INF (인간 ARC 대응).
- CRH+ macaque = glutamatergic vs mouse GABAergic.

## Functional 신회로
HypoMap·atlas 시대의 발견:
- **Webster 2024 Nat Metab** (RAMPANT): AgRP synaptic input 14 type, **Trh+/Glp1r+/Lepr+ caudal ARC subset**이 liraglutide 매개.
  - ⚠️ 이 집단의 좌표는 아직 확정되지 않았다. [[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons|Belmont-Rausch 2026]]은 같은 세포를 "caudal ARC subset"이 아니라 **ventral DMH–caudal ARC에 걸친 하나의 GABA성 집단**으로 다루고 양쪽 모두 AgRP에 직접 입력한다고 보고한다(역행 rabies 표지 중 Glp1r⁺ ARC 약 36%·DMH 약 48%). 위 Webster 2024 기반 서술(caudal ARC)과 함께 읽을 것.
- **BNC2+/Lepr+ ARC GABA** (Tan HL 2024 Nature, Friedman lab): leptin 활성 신규 anorexigenic cluster.
- **Pnoc+** (Solheim 2025 Cell, Brüning): diet-induced hyperphagia.
- **VMH^BDNF** (Kosse 2024 Nature): premotor jaw movement 식이.
- **Xenium + pSTAT3 동일 절편** ([[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons|Belmont-Rausch 2026 EMBO J]]): custom 300-유전자 패널로 >312,000 hypothalamus 세포를 읽어 뉴런 17집단·기존 Lepr 집단 7개를 식별하고, DIO에서 pSTAT3⁺ Lepr 뉴런의 **60% 초과**가 **Lepr/Glp1r 집단 하나**에 몰린다고 보고(해당 집단 21.1 ± 1.1% vs chow 0.33 ± 0.2%, P < 1 × 10⁻¹⁰). atlas 주석에 **신호 상태(pSTAT3)를 같은 절편에서 겹쳐 읽는** 설계 사례.
- **ARC·PVH snRNA-seq + snATAC-seq 시계열** ([[tan-2026-single-cell-multi-omics-identify-otp|Tan & Tan 2026, Friedman lab]]): ob/ob + leptin 보충(3·27·75 h), snRNA **24,198 핵** / snATAC **33,899 핵**, ARC 21·PVH 23 cluster. **모든 조건에서 cluster 구조가 동일** → leptin은 성숙 뉴런의 정체성이 아니라 **상태(state)만** 바꾼다. 새 집단으로 ARC **LEF1 뉴런**, PVH **PIEZO2 뉴런**을 추가하고, 공유된 STAT3가 집단마다 다른 표적을 쓴다(AGRP/LepR → `Otp`·`Acvr1c`, POMC/LepR → `Ryr3`·`Lin28b`, BNC2/LepR → `Prex2`·`Kctd8`). preprint(미심사).

## Single-cell methodology Fig 2 (Littleton 2025)
| Method | 용도 |
|---|---|
| Whole-brain imaging | tissue clearing + light-sheet |
| Projectomics | 7,180 peptidergic neuron projection (Jiao 2025) |
| RAMPANT | hypothalamus input neuron snRNA-seq (Webster 2024) |
| scRNA / snRNA-seq | transcriptome |
| SUM-PAINT / cycleHCR | single-protein imaging |
| Spatial: Xenium·MERFISH·TRISCO | image-based |
| Spatial: Visium·Slide-seq·Stereo-seq | sequencing-based |

## 사용자 lab 직격 함의
- **LH 4 subdivision × cell type** ([[cheon-2025-lateral-hypothalamus-and-eating-cell|Cheon 2025]])를 HypoMap·인간 atlas로 cross-validation 가능.
- **DMH GLP-1R cognitive satiation** ([[park-2025-glucagon-like-peptide-1-and-hypothalamic|Park 2025]])의 cluster identity가 atlas에서 정의됨.
- **인간 POMC = LepR+GLP1R co-express**: 사용자 lab [[concept-glp-1|GLP-1]] 임상 연구의 분자 정당성.
- 사용자 lab이 인간 sample 분석 시 직접 reference.

## 관련 페이지
- [[concept-arcuate-nucleus]] · [[concept-paraventricular-nucleus]] · [[concept-ventromedial-hypothalamus]] · [[concept-dorsomedial-hypothalamus]] · [[concept-lateral-hypothalamus]] — 매핑된 영역.
- [[concept-pomc-neurons]] · [[concept-npy-agrp-neurons]] — heterogeneity.
- [[concept-ghost-pomc-neurons]] — atlas-defined subtype.
- [[littleton-2025-from-identity-to-function-unveiling]] — 본 atlas review.
- [[yang-2026-spatial-transcriptomics-identifies-the-molecular]] — 인간 hypothalamus 공간전사체 3D 아틀라스(serial ST+HD+[[concept-spatial-transcriptomics|MERFISH]]+snRNA); DMH 비보존·Ltu 인간특이·GWAS 질환 niche (preprint 2026).
- [[jouque-2025-beyond-satiety-unraveling-the]] — POMC atlas integration.
- [[lopez-2026-hypothalamic-regulation-of-energy]] — editorial.
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[person-yeo-giles]] — atlas 책임자.
- [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] — **상보적 접근**(IHC/LCM-Seq bulk): snRNA-seq의 ~2,000 transcript/cell 대비 14,000–16,000 검출로 희귀 수용체·lncRNA 포착; HypoMap의 POMC-CALCR(C4-374) third ventricle 근접 분포를 RNAscope로 독립 검증. 대가는 세포 이질성 분해 불가 (Nat Commun 2026).
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — atlas에 **크로마틴 접근성 층**을 추가: LepR 뉴런 39아형의 세포타입 특이 OCR → 인간 비만 GWAS/eQTL 교차. 본 atlas를 label transfer reference로 사용(19 클러스터 대응) (bioRxiv 2025).
- [[mickelsen-2019-single-cell-transcriptomic-analysis-of]] — HypoMap 통합에 들어간 **LHA 단독 census**(Nat Neurosci 2019, Jackson lab; GEO **GSE125065**). 7,129 세포 → 비뉴런 + **GABAergic 15 + glutamatergic 15** 클러스터, marker를 RNAscope FISH와 FACS 단일세포 qPCR로 교차검증. ⚠️ 원문 본문은 비뉴런을 13개, Discussion은 11개로 적는다(내부 불일치). 또 2019년형 droplet 방식의 **저검출 한계**를 보여주는 사례다 — LHA^GABA에서 **Lepr·Mc4r이 거의 안 잡혀** Lepr-Cre 정렬세포 qPCR로 우회했다(cf. [[heyward-2025-single-nucleus-transcriptional-and-chromatin|Heyward 2025]]의 LepR 표지 기반 39아형).
- [[borchers-2026-obesity-pharmacotherapies-and-cognition]] — atlas를 **약물 표적 수용체 지도의 세포 수준 근거**로 인용(Steuernagel 2022·Tadross 2025 = refs 10–11): GIPR가 뉴런보다 **주피세포·희소돌기아교세포·혈관평활근** 등 비뉴런 세포에 두드러진다는 점이 GIP와 GLP-1의 기전 차이 논거가 된다. 동시에 "수용체 발현 지도만으로는 직접 작용의 증거가 아니다"라는 제동도 건다.
- [[yong-2026-a-transcriptomic-axis-aligns-with]] — 방법·개념 축(해마 억제회로): in vivo 2-photon 기록 뉴런 610개에 사후 MERSCOPE 500-유전자 정체를 붙여, 기능 이질성이 **이산 세포타입이 아니라 연속 전사체 축(tPC2)** 위에 정렬됨을 보인다. atlas의 cluster 라벨을 기록된 뉴런에 붙이는 설계의 참고 사례이자, 본 hub의 "cluster = 타입" 해상도를 어떻게 읽을지에 대한 단서. preprint, 4마리.
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — 사람 hypothalamus 지도 **HypoAD**(노화·AD)를 인용: 대사·스트레스·circadian 조절 하위영역의 취약성, 염증·circadian 경로가 AD의 핵심 세포 예측인자. 전사체만으로는 대사 상태가 온전히 포착되지 않는다는 한계도 지적(lipizone).
