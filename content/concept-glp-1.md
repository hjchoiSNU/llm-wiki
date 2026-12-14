---
title: Glucagon-like peptide-1 (GLP-1)
type: concept
created: 2026-04-29
updated: 2026-12-14
aliases: [GLP-1, glucagon-like peptide-1, GLP1]
---

> [!takeaway] 연구 방향 관점의 핵심
> **두 역할의 호르몬**: (1) 인간 incretin 효과의 절반을 담당 (T2DM 1차 표적). (2) Satiation·hunger 신호. **DMH GLP-1R 뉴런이 인지 단계의 pre-ingestive cognitive satiation 매개** ([[park-2025-glucagon-like-peptide-1-and-hypothalamic|Park JS 2025 DMJ; Kim KS 2024 Science]], 본 lab) — "신호등 보고 미리 브레이크". GLP-1RA는 vagus 우회로 작용하지만 인간에서 BBB 통과 적어 중추 작용 부위는 hypothalamus (DMH·ARC·PVH·LH·VMH) + brainstem (NTS satiety vs AP aversion 분리). 차세대 약물·DTx 표적의 핵심.

# Glucagon-like peptide-1 (GLP-1)

## 정의
Proglucagon에서 절단된 30-31 aa peptide. 두 활성형: GLP-1(7-37), **GLP-1(7-36)NH2** (인간 우세). DPP-4가 N-말단 절단 → GLP-1(9-37) / GLP-1(9-36)NH2 inactive (반감기 ~2분 systemic).

> 인간에서 분비된 active GLP-1의 ~25%만이 portal 도달, ~10-15%만이 systemic 도달 (돼지). 분비 측정은 active+inactive 합산 권장.

## 분비 부위
**L-cells**, [[concept-enteroendocrine-cells#개방형 (open-type)|개방형]]. **원위 소장 (jejunum 후반·ileum) > 근위 소장 + 대장**. NTS의 일부 뉴런도 GLP-1 발현 (별개 시스템).

대부분의 L-cell이 PYY와 공발현; 일부는 CCK / GIP / neurotensin / secretin도 함께.

## 두 phase 분비 패턴

### 빠른 phase (10-15분 onset)
- 음식이 pylorus 통과 즉시 근위 GLP-1 cell 자극.
- 위 배출 빠른 초기에 glucose가 근위 absorption 용량(0.9-1.4 kcal/min) 초과 → 원위 도달.
- Cephalic / vagal reflex 일부 기여.

### Sustained phase (30분 ~ 수시간)
- **원위 소장 (50-75 cm distal to pylorus 이상) 자극이 sustained 분비 필수** (Colombel 1988, Wu 2015).
- Acarbose (α-glucosidase 억제) → 탄수화물 distal 도달 ↑ → GLP-1 ↑.
- **Bile acids** → basolateral **TGR5 (GPBAR1)** → GLP-1 ↑.
- Colonic SCFA (fermentation) → FFAR2/3 → late phase.

## 영양소 자극

| 자극원 | 매개 수용체 |
|---|---|
| 글루코스 | TAS1R2/TAS1R3 + SGLT-1, GLUT2 (필수) |
| 지방 (≥C12 FA) | FFAR1, FFAR4 + GPR119 (oleoethylamine) |
| 단백질 가수분해물 | CASR + amino acid sensors |
| Fructose | SLC2A5 (GLUT5) |
| Bile acids | TGR5 (basolateral) |
| SCFA | FFAR2, FFAR3 |

가수분해 필요. 인공감미료는 GLP-1 자극 X.

## 수용체
**GLP-1R** (Class B GPCR): 췌장 β-cell, 위, vagus nerve 구심성, 뇌(area postrema, NTS, lateral parabrachial, VTA, PVN, NAcc, **DMH·ARC·PVH·LH·VMH**), 심방, 신장.

### 수용체 분자 프로필 (2026-10-03 추가 — 출처 [[thorens-2024-building-the-glucagon-like-peptide-1-receptor]])
- **클로닝**: rat GLP-1R 발현클로닝(Thorens 1992 PNAS) → **인간 GLP-1R 클로닝·기능발현**(Thorens et al., Diabetes 1993). human islet cDNA library 2차례 스크리닝 → 전장 cDNA, rat과 **~96% 상동**, **~2.6 kb** transcript, **463 아미노산**. 같은 시기 Boyd III(Tufts)·Merck가 독립 발표(교차확인: 463 aa, ~2.7 kb, rat 90–91% 상동).
- **1993년 약리 상수**(CHL 세포 과발현): GLP-1 결합 **IC50 0.5 nM**; cAMP **EC50 — GLP-1 93 pM, exendin-4(1-39) 33 pM**. **exendin-4(1-39) = full agonist**(→ Byetta), **exendin-(9-39) = full antagonist**. 결합친화도 대부분은 리간드 **C-말단**이 결정.
- **구조**: ECD 결정구조(Runge 2008) → cryo-EM 전장 GLP-1R–Gs 복합체. 펩타이드 작용제는 **C-말단으로 ectodomain에 결합**, 리간드 N-말단이 7TM에 관여(세포외 루프가 안정화); 활성화 시 **TM helix 6이 Gα의 α5 helix 쪽으로 굽음**. PDB **7LLL**(exendin-4)·**7VBI**(tirzepatide).
- **Trafficking**: 구성적 활성 거의 없음 / exendin-4에 **빠르고 광범위한 내재화** → endosomal cAMP 신호 · 재활용 · lysosome 분해. **β-arrestin 회피 편향 리간드는 내재화↓·표면 유지↑·desensitization 방지** → [[concept-biased-agonism]]. ⚠️ 이 데이터는 **β세포·세포주 기반**이며 **뉴런 GLP-1R trafficking은 미탐색**.
- **변이 효과의 결정 변수**: 희귀 GLP-1R 변이 ~60개의 효과가 **세포표면 발현**부터 경로특이 LoF/GoF까지 분포하고(Gao 2023 Nat Metab), **Gs 공역 강도가 변이 효과크기를 예측**(Lagou 2023 Nat Genet). → [[su-2026-genetic-predictors-of-glp1-receptor]]·[[concept-glp1ra-response-variability]]
- **화학생물학**: 항체로 내인성 GPCR을 보기 어려워(detergent가 에피토프를 가림) **exendin-4/exendin-(9-39)에 형광단·PET/MRI·올리고를 접합한 probe**가 뇌·췌장 GLP-1R 지도의 1차 도구. β-cell 풍부·α-cell 희박, 그리고 말초 exendin-4·semaglutide의 hypothalamus·brainstem 접근이 이 probe로 확인됐다.

> ⚠️ **BBB — 대상을 구분할 것**: 이 페이지의 정박 리뷰([[steinert-2017-ghrelin-cck-glp-1-pyy-secretory|Steinert Physiol Rev]])는 **내인성 GLP-1 펩타이드**에 대해 "뇌에 단순 확산으로 들어가는 것으로 보인다"(Kastin 2002 인용)고 적는다. 그러나 **GLP-1 의약(GLP-1RA)**은 다르다: 펩타이드 GLP-1RA는 BBB를 **효율적으로 통과하지 못하며**, 뇌 접근은 **circumventricular organ(area postrema·subfornical organ·OVLT·median eminence)**과 혈관 근접부, 그리고 [[concept-tanycytes|tanycyte]] GLP-1R 매개 수송에 국한되고 CSF 농도는 미량(exenatide CSF는 혈중의 ~1/100)이다([[fang-2025-glucagon-like-peptide-1-medicines|Fang 2025]]·[[sabbagh-2026-repurposing-glucagon-like-peptide-1|Sabbagh 2026]]·[[gao-2026-semaglutide-drives-weight-loss-through|Gao 2026]]). 단 Sabbagh는 liraglutide·semaglutide·exenatide의 BBB 통과를 시사하는 전임상도 병기하므로 "전혀 못 통과"가 아니라 **"효율적이지 않다"**가 정확한 표현이다. 예외적으로 경구 **소분자** danuglipron(555.6 Da)은 심부 CeA 뉴런을 직접 활성화함이 입증됐고, orforglipron은 AP보다 **NTS 편향 FOS**를 보였다([[godschall-2026-a-brain-reward-circuit-inhibited|Godschall 2026]]). → 이 항목은 [[concept-glp1-neuroprotection]]의 '뇌 도달 부족' 가설과 [[du-2026-oral-glp1-receptor-agonist-promotes|뇌투과형 설계]]의 전제다.

## 작용

### 1) Incretin (췌장 β-cell)
- **글루코스 의존적 인슐린 분비 자극** — 정상 혈당 미만에서 효과 X → 저혈당 위험 X.
- 글루카곤 분비 억제 (α-cell).
- 정상 성인 incretin effect의 절반 이상.
- 인간에서 PD/A 모두 충족 → physiological endocrine 입증.

### 2) Cognitive satiation (hypothalamus)

**핵심 발견** ([[park-2025-glucagon-like-peptide-1-and-hypothalamic|Park JS 2025; Kim KS 2024 Science]] — 본 lab):

- **DMH GLP-1R 뉴런**: 음식 시각 cue만으로 활성 (pre-ingestive). 광유전 활성 → 즉각 식사 종료, bout duration ↓. 광유전 억제 → exendin-4 효과 부분 차단.
- 회로: DMH GLP-1R → GABAergic → ARC AgRP 억제.
- 인간 fMRI에서 DMH 영역 신호 일치.
- "**신호등 보고 미리 브레이크**" 비유 — feed-forward cognitive control.

### 3) 다른 hypothalamus GLP-1R nucleus

| 부위 | 주요 cell type | 효과 |
|---|---|---|
| **DMH** | LepR 60-80% 공발현 | **pre-ingestive cognitive satiation** |
| **ARC** | POMC ~35%, TRH ~59% | direct/indirect satiation; AgRP를 GABA로 indirect 억제 |
| **PVH** | Oxt ~28%, Crh ~15%, MC4R ~38% | pre-ingestive 활성, 식이 ↓ |
| **LH** | (작은 분획) | food reinforcement 조절 |
| **VMH** | (rat에서만 명확) | thermogenesis, glucose sensing |

DMH-LepR-GLP-1R 공발현 cluster는 **GLP-1/leptin dual agonist** 표적.

### 3-1) ★ 부위별 GLP-1R은 서로 다른 출력을 통제한다 (2026 인과 실험 종합)

같은 수용체라도 **어느 부위에서 켜느냐에 따라 통제되는 변수가 다르다**. 아래는 모두 마우스 인과 실험이며, 인간 근거는 별도 표기.

| 부위 | 통제하는 출력 | 결정적 실험 | 출처 |
|---|---|---|---|
| **AP** | **체중 감량 그 자체** | DVC Gs(Gnas) 결손 → 감량 소실; **AP에만 Gs 보존해도 전량 회복(-7.2%)**; NTS는 무상관 | [[gao-2026-semaglutide-drives-weight-loss-through\|Gao 2026]] |
| **NTS–AP** | 표준식이 + 기호식 **둘 다** | 부위별 human GLP1R 발현 + danuglipron | [[godschall-2026-a-brain-reward-circuit-inhibited\|Godschall 2026]] |
| **BMH/DMH** | **표준식이(항상성)만**, HFD 무변 | 같은 부위별 발현 실험 | [[godschall-2026-a-brain-reward-circuit-inhibited\|Godschall 2026]] |
| **CeA** | **기호식(hedonic)만**, SD·체중 무변 | CeA hGLP1R+danuglipron·ChR2 → HFD만 억제; CeA Glp1r 삭제 → liraglutide의 HFD 억제 감소 | [[godschall-2026-a-brain-reward-circuit-inhibited\|Godschall]] · [[duran-2026-the-central-amygdala-gates\|Duran 2026]] |
| **ARC POMC(PKA)** | **식후 혈당** (체중 아님) | POMC PKA 결손 → 세마글루타이드 혈당강하·장 SGLT1↓ 소실, **체중감량은 무관**; tirzepatide는 비의존 | [[lim-2026-hypothalamic-pomc-neurons-regulate\|Lim 2026]] |

> **읽는 법**: "GLP-1RA가 식욕을 줄인다"는 한 문장으로 쓰면 이 분업이 지워진다. **체중=AP / 기호식=CeA / 항상성 섭취=DMH·BMH / 혈당=ARC POMC**로 분리해 쓰고, 병용·부위특이 설계는 이 표에서 출발할 것.
> ⚠️ **증거 등급**: 위 다섯 행은 전부 **마우스 인과**이고 상당수가 humanized 수용체(Glp1r^S33W)·화학유전 도구에 의존한다. 인간 쪽 근거는 [[kim-2024-glp-1-increases-preingestive-satiation|Kim 2024 Science]]의 RCT(preingestive satiation)와 [[gupta-2021-glucagon-like-peptide-1-and|인간 뇌 GLP-1R 분포]] 정도이며, 부위별 분업 자체가 인간에서 검증된 바는 없다.

### 4) Satiation/aversion 분리 (Hindbrain)

**Huang et al. 2024 Nature**:
- **NTS GLP-1R** → 영양소 자극에 satiety (메스꺼움 X).
- **AP GLP-1R** → 강한 aversion (Gfral·Casr 공발현 subset 매개).
- AP GLP-1R 절제 → aversion ↓, 식이 억제 보존.
- → **차세대 GLP-1RA**: AP 회피 → 메스꺼움 ↓ 약물.

⚠️ **단, AP 귀속은 미확정**: [[gao-2026-semaglutide-drives-weight-loss-through|Gao 2026]]은 **같은 세마글루타이드**로 AP Gs 보존만으로 체중 감량이 전량(−7.2%) 회복되고 NTS는 무상관임을 보고해 Huang의 NTS 주도와 반대다. 두 연구의 차이는 약물이 아니라 **조작 수준**(GLP-1R 뉴런 침묵 vs Gnas(Gs) 결손)과 **필요성 vs 충분성** 논리에 있다(Gao에는 AP 단독 결손군이 없어 AP 필요성은 상관 수준). 따라서 "AP 회피=효능 유지"는 아직 재확인이 필요하다. → [[cao-2024-hunting-for-heroes-brain]]

### 5) GI 운동성
- 위 배출 지연 (PD/A 모두 충족).
- Tachyphylaxis: 24h continuous infusion 시 효과 감소.

### 6) 추가 작용
- α-cell glucagon ↓.
- Hepatic glucose production ↓.
- 갈증·sodium·water homeostasis 일부 기여.
- LS GLP-1R: cocaine-induced locomotion·CPP 억제 → addiction 치료 가능성.

### 7) 신경보호 (대사·섭식 밖)
- 전임상 AD 모델에서 β-amyloid·tau·신경염증·뇌 인슐린저항·시냅스 손실을 다면적으로 개선.
- 관찰연구: dulaglutide 인지저하 지연(REWIND), liraglutide+semaglutide 치매 발생 감소, exenatide 파킨슨 개선.
- **그러나 결정적 3상은 음성**: [[cummings-2026-efficacy-and-safety-of-oral|EVOKE/EVOKE+]](경구 sema, 초기 AD, n=3,808) 임상 종점 완전 음성·조기 중단; [[edison-2026-liraglutide-in-mild-to-moderate|ELAD]]도 1차 음성. → 증상성 AD 임상 이득 미확립.
- 기전(세포종류 논쟁 중): **AD 관련 부위(hippocampus·cortex)를 본 마우스 연구**에서 GLP-1R가 성상교세포 표면에 우세하고 뉴런에는 소수로 관찰되며, AD 모델에서 성상교세포 GLP-1R가 **추가로 상향(보상성)**돼 약효 창을 만든다 — [[concept-astrocyte-neuron-lactate-shuttle|젖산 셔틀]]·H3K9la 경유([[du-2026-oral-glp1-receptor-agonist-promotes|OHP2, Cell Metab 2026]]; APP/PS1·5xFAD, **수컷 마우스만**. 저자 스스로 "선행 연구는 PVN·후각구에 집중했고 본 연구는 cortex·hippocampus를 본다"고 부위를 한정). 반면 [[sabbagh-2026-repurposing-glucagon-like-peptide-1|Sabbagh 2026]]은 CNS GLP-1R가 **주로 뉴런**이고 성상교세포·희소돌기아교세포·내피·혈관평활근·주피세포에도 발현한다고 기술한다. 본 hub가 정리하는 DMH/AP/POMC의 **뉴런** GLP-1R 회로와 충돌하지 않도록, 성상교세포 우세는 **부위·모델·성별 한정 소견**으로 읽을 것. sema 임상 실패의 **뇌 도달 부족** 귀인도 여러 후보 중 하나인 가설이다([[concept-glp1-neuroprotection]] 참조).
- 상세: [[concept-glp1-neuroprotection]].

## T2DM에서

- GLP-1 **분비**는 정상 또는 약간 ↓.
- **β-cell 반응** 부분 보존 (GIP는 거의 사라짐).
- 4주 혈당 정상화로 GLP-1·GIP 반응 회복.
- → **GLP-1RA가 T2DM 1차 약제**.

## 비만에서

- 공복 GLP-1 비슷; **식후 peak ↓** 일부 보고.
- 체중 감량 후 회복.
- β-cell GLP-1 반응성 보존.

## RYGB 후

- 식후 **GLP-1 폭증** (>10배) — 1주 내 시작, 영구 지속.
- 기전: pouch → jejunum 빠른 도달, bile acid 증가, 일부 L-cell proliferation.
- **Exendin(9-39)이 식후 인슐린 분비 / 혈당 조절 강하게 차단** → RYGB의 대사 효과는 GLP-1 매개 명확.
- 식이 효과: GLP-1 + PYY synergy (병용 차단 시 식사량 ↑).
- 동물 negative — Glp1r-/- 마우스도 RYGB 효과 동일 → 종간 차이.

## 약리 (약물)

| 약물 | 특성 | 적응증 |
|---|---|---|
| Liraglutide (Victoza/Saxenda) | 일일 1회 SC | T2DM, 비만 |
| Semaglutide (Ozempic/Wegovy/Rybelsus) | 주 1회 SC, 경구 | T2DM, 비만 |
| Tirzepatide (Mounjaro/Zepbound) | GIP/GLP-1 dual | T2DM, 비만 |
| Exenatide (Byetta/Bydureon) | DPP-4 저항 | T2DM |
| Retatrutide | GLP-1/GIP/glucagon triple | 임상 진행 |
| Danuglipron | 경구 small molecule | **개발 중단(간독성)** — 단 BBB 투과 회로 연구 도구로는 계속 사용([[concept-central-amygdala-glp1r]]) |
| Orforglipron | 경구 소분자, partial/biased agonist | **2026 FDA 승인**([[petersen-2026-the-evolving-landscape-of]]) |

### Tanycytes
- hypothalamus tanycytes (3rd ventricle 벽)에 GLP-1R 발현 — liraglutide·semaglutide의 hypothalamus transport 매개 (Imbernon 2022).

### 인간 fMRI 효과
- GLP-1RA → **음식 cue 뇌 반응 감쇠** (hypothalamus, putamen, insula, OFC, NAc).
- 단순 위장 효과 아닌 cognitive reshape.

## 차세대 후보

- **GLP-1 + amylin/PYY analog** 병용 (clinical).
- **GLP-1 + NMDA antagonist** (Petersen 2024 Nature) — preclinical.
- **AP 회피 약물** — nausea 줄이는 satiety-only.
- **저leptin 비만 phenotype 선별** + GLP-1/leptin dual.
- **임상 성적표 ([[nauck-2026-glp-1-receptor-agonists-and-next-generation|Nauck 2026 Lancet]], 검색 2025-10-13까지)**: 감량은 계열을 따라 커진다 — orforglipron 36 mg 72주 11.2%, survodutide 46주 최대 12.1%, mazdutide 6 mg 48주 14.0%, MariTide 52주 최대 16.2%, CagriSema 68주 위약 차 17.3%, amycretin 피하 36주 위약 차 23.2%, retatrutide 12 mg 48주 24.2%(위약 차 22.1%). 그러나 **GI 부담이 계열 공통 병목**이다(MariTide 오심 ≤87%·구토 ≤92%, amycretin 피하 중단 ≤35%) → 위 "AP 회피 약물" 노선의 임상적 근거. 저자들은 **GIPR 작용과 길항이 같은 방향으로 체중을 줄이는 역설**을 "표적 경로가 다르다"로 설명한다(GIPR 작용제는 **CNS GABAergic 뉴런**에 작용해 섭취↓, 반면 GABA 뉴런 GIPR 결손은 GLP-1RA 감량 반응성을 높인다). 약을 끊으면 체중은 "빠진 속도와 대략 같은 속도로" 재증가. ⚠️ 서술형 리뷰이고 본문(기저 대비)과 표(위약 차감)의 기준이 섞여 있어 수치는 기준을 밝혀 인용할 것.

## Microbiota 매개 (Barros 2026 ★)
- Semaglutide → acetate-producer (Bacteroides acidifaciens, Blautia coccoides) ↑ → ARC acetate → POMC GPR43 → 식이 ↓.
- Semaglutide + **Akkermansia muciniphila Akk11** 시너지 (Gao 2026).
- Tirzepatide 효과가 microbiota 의존 — antibiotic depletion 시 차단 (Ma 2025).
- **중단 rebound** (Wang 2026, 비만 여성 28명 전향 코호트): **참가자의 71.4%가 12주 이내 유의한 체중 재증가**(사람 비율 지표이지 체중 변화율 아님) + ursodeoxycholic acid ↓ + hypothalamus TGR5 ↓.

## 인간 hypothalamic atlas (Tadross 2025)
- **인간 POMC = LepR + GLP1R 공발현** (마우스 분리). → dual agonist 효과 분자 정당성.
- GLP1R+/GIPR+ → PVN·SON.
- GLP1R+/SIM1+/AVP+ → PVN.

## Webster 2024 RAMPANT
- AgRP synaptic input 14 type 중 **Trh+/Glp1r+/Lepr+ caudal ARC inhibitory subset**이 liraglutide satiety·체중 감소 매개.
- **비만에서 이 집단만 렙틴 민감성을 유지한다** ([[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons|Belmont-Rausch 2026 EMBO J]]): DIO 마우스에서 pSTAT3⁺ Lepr 뉴런의 **60% 초과**가 이 Lepr/Glp1r 집단이고(21.1 ± 1.1% vs chow 0.33 ± 0.2%), Agrp·Pomc는 소폭 증가에 그친다. 이 집단이 **Agrp로 가는 Lepr⁺ GABA성 입력의 ~80%**(그림 범례 ~78%)를 차지하며, 이 집단에서만 `Lepr`를 지우면 HFD 전환 초기 과식이 7일째에도 정상화되지 않고(genotype × time P = 5.7 × 10⁻⁹) 비만에서 사라졌던 ghrelin 과식 반응이 되살아난다(P = 1.7 × 10⁻⁴). → 위 "DMH-LepR-GLP-1R 공발현 cluster = GLP-1/leptin dual agonist 표적"에 **"비만에서 마지막까지 남는 렙틴 센서"**라는 근거가 붙는다.
  - ⚠️ **좌표 refinement**: 위 Webster 기반 서술은 이 집단을 **caudal ARC**로 적지만, Belmont-Rausch는 같은 세포를 **ventral DMH–caudal ARC에 걸친 하나의 GABA성 집단**으로 다루고 양쪽 모두 AgRP에 직접 입력한다고 보고한다(역행 rabies 표지 중 Glp1r⁺ ARC 약 36%·DMH 약 48%). [[heyward-2025-single-nucleus-transcriptional-and-chromatin|Heyward 2025]]의 "ARC=Trh·Tbx19형 / DMH=Ebf1형" 아형 구분과는 층위가 달라 아직 통합되지 않았다 — 두 서술을 병기할 것.

## NMPU framework 매핑
[[concept-need-motivation-pleasure-utility]]:
- DMH GLP-1R cognitive satiation = **Need 자체의 feed-forward 갱신** (sensory cue → predicted deficiency 해결 anticipation).
- Hindbrain NTS = Utility (post-ingestive nutrient sensing).
- AP = aversive Utility.
- **Motivation만 깎고 Pleasure는 남긴다** ([[molina-2026-semaglutide-quiets-food-noise-in|Molina 2026]], 생쥐 행동): 단회 semaglutide(123 µg/kg s.c.)는 맛을 쫓아 반대편 sipper로 **건너가는 active hit 확률을 0.92 → 0.60**으로 떨어뜨리는 반면, 제자리에서 받는 **passive hit는 0.94–1.00으로 천장 유지**였고 lick 리듬·bout 길이(palatability 지표)는 보존됐다. CTA 과제에서도 bout 길이가 짧아지는 것은 LiCl뿐이어서 semaglutide 쪽은 **혐오(aversion)가 아닌 회피(avoidance)**로 읽힌다. 환자가 말하는 "food noise 감소"의 행동 상관물로 제시된다. ⚠️ 급성 단회·마른 chow-fed 생쥐·preprint이며, 작용 부위는 다루지 않는다. [[zhu-2025-hedonic-eating-is-controlled-by|Zhu 2025]](semaglutide 1일째 bout 길이·VTA^DA 소비 반응 동시 감소)와는 소비 microstructure 보존 여부가 엇갈려 병기 필요.

## 관련 페이지

- [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory]] — physiological criteria 평가.
- [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — hypothalamus cognitive satiation (본 lab).
- [[concept-incretin-effect]] — 췌장 메커니즘.
- [[concept-cck]] — synergy.
- [[concept-pyy-3-36]] — L-cell 공발현.
- [[concept-ghrelin]] — 반대 방향.
- [[concept-arcuate-nucleus]] — DMH GLP-1R → AgRP 억제.
- [[concept-npy-agrp-neurons]] — 직접 표적.
- [[concept-pomc-neurons]] — direct ARC GLP-1R 표적.
- [[concept-enteroendocrine-cells]] — L-cell 구조.
- [[concept-vagal-afferent-neurons]] — Glp1r⁺ VAN.
- [[de-lartigue-2026-critical-role-gut-brain-signalling]] — vagal/hindbrain 보완.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 임상 위치.
- [[concept-dorsomedial-hypothalamus]] — DMH GLP-1R cognitive satiation.
- [[concept-tanycytes]] — liraglutide tanycyte uptake.
- [[concept-microbiota-gut-brain-axis]] — semaglutide microbiota 매개.
- [[concept-ghost-pomc-neurons]] — GLP1R 감소 subset.
- [[barros-2026-from-diet-to-hypothalamic-dysfunction]] — semaglutide·tirzepatide·rebound.
- [[johansen-2025-brain-control-of-energy]] — GLP-1R(NTS satiety vs AP aversion) 분리·incretin 약물 종합·GIPR 역설 (Cell 2025).
- [[stuber-2025-the-neurobiology-of-overeating]] — GLP-1R agonist BBB·CVO·SK3 K⁺ 기전·GLP-1-NMDAR conjugate (Neuron 2025).
- [[godschall-2026-a-brain-reward-circuit-inhibited]] — small-molecule GLP1RA(orforglipron·danuglipron)·NTS^Gcg→CeA^Glp1r→VTA→NAc DA↓·humanized Glp1r^S33W (Nature 2026).
- [[gao-2026-semaglutide-drives-weight-loss-through]] — 세마글루타이드 1차 표적=AP·Gs–cAMP 필수·Gq permissive·PDE4·elPBN (Nat Metab 2026).
- [[duran-2026-the-central-amygdala-integrates]] — 말초 Ex-4가 CeA in vivo 활성; Prkcd^CeA(hypophagia)·Glp1r^CeA(hedonic) 세포종류 분업 (bioRxiv 2026).
- [[liskiewicz-2026-glp-1r-gipr-ppar]] — GLP-1–GIP 골격에 PPAR 소분자(lanifibranor) 공유결합한 5중작용제; 글루타메이트성 GLP-1R→POMC 활성 강화로 체중감소 (Nature 2026).
- [[seiler-2026-dual-activation-of-mc3r-and]] — 710GO(MC3R/MC4R dual agonist)+semaglutide 병용 시너지·무GI distress (Nat Commun 2026).
- [[concept-central-amygdala-glp1r]] — hedonic feeding 전담 GLP-1R 노드(CeA^Glp1r→VTA→NAc DA↓) 개념 hub.
- [[concept-dorsal-vagal-complex]] — AP·NTS·DMX 분업 hub.
- [[jouque-2025-beyond-satiety-unraveling-the]] — GLP1R POMC > LepR POMC efficacy.
- [[choi-2025-brain-activity-associated-with-breakthrough]] — tirzepatide(GLP-1/GIP) 복용 중 인간 NAc delta-theta biomarker가 food preoccupation 돌파를 예고 (Nat Med 2025, Halpern).
- [[littleton-2025-from-identity-to-function-unveiling]] — 인간 atlas POMC LepR+GLP1R 공발현.
- [[namkoong-2017-central-administration-of-glp-1]] — ICV GLP-1+GIP 병용 시너지 식욕억제·ARC POMC↑(비-POMC 활성); 사용자 lab 초기 GLP-1/GIP 중추 paper (BBRC 2017).
- [[bae-2019-glucagon-like-peptide-1-receptor]] — 인체 lixisenatide fMRI; lean/obese T2DM의 food cue 뇌활성을 GLP-1RA가 차별적 조절 (DMJ 2019, 사용자 lab).
- [[lee-2017-glp-1-based-combination-therapy]] — GLP-1+GIP/glucagon/PYY/CCK/leptin 등 병용요법 종합 editorial (JOMES 2017, 사용자 lab).
- [[kim-2025-mechanisms-of-glucagon-like-peptide]] — 뇌 GLP-1R brain-wide 작용 종합 리뷰; 세포 내 신호경로·부위별 활성·약물 발전사 정리 (APEM 2025, 사용자 lab).
- [[overview-next-gen-incretin-obesity-drugs-2026]] — 2026 차세대 비만·대사 약물 임상(survodutide·elecoglipron·aleniglipron·CagriSema) hub.
- [[le-roux-2026-survodutide-once-weekly-for]] · [[kaplan-2026-survodutide-in-adults-with]] — glucagon/GLP-1 dual agonist phase 3(비만·MASLD).
- [[davies-2026-elecoglipron-an-oral-small]] · [[rosenstock-2026-oral-small-molecule-glp]] — 경구 소분자 GLP-1RA phase 2.
- [[campos-2016-parabrachial-cgrp-neurons-control-meal]] — GLP-1/Ex-4 식욕억제가 CGRP^PBel 활성화를 요구.
- [[zhang-2021-area-postrema-cell-types-that]] — exendin-4 malaise가 brainstem AP GLP1R 경유(vagal 아님).
- [[concept-area-postrema]] — AP GLP1R 오심 관문 hub.
- [[gupta-2021-glucagon-like-peptide-1-and]] — 인간 뇌 GLP-1/GLP-1R 부위별 분포·연령·종특이성 1차 해부.
- [[wan-2023-glp-1r-signaling-and-functional]] — GLP-1R 세포내 신호(Gαs/Gαq/β-arrestin)·biased agonism.
- [[drucker-2023-beyond-the-pancreas-contrasting-cardiometabolic]] — GLP-1 췌장외·중추 작용 대조 표준 리뷰.
- [[cao-2024-hunting-for-heroes-brain]] — GLP-1RA 매개 뇌 뉴런(DMH/hindbrain/LS) 비판적 종합.
- [[coppin-2022-does-glp-1-receptor-agonist]] — liraglutide가 food liking을 바꾸지 않았다는 인간 RCT(**미심사 preprint·n=44·저검정력 null**); 효과는 wanting 축이라는 해석의 간접 근거.
- [[concept-glp1-neuroprotection]] — GLP-1RA 신경퇴행 repurposing hub(대사 밖 뇌 작용).
- [[cummings-2026-efficacy-and-safety-of-oral]] — 경구 sema 초기 AD 3상 음성(EVOKE/EVOKE+, Lancet 2026).
- [[du-2026-oral-glp1-receptor-agonist-promotes]] — 뇌투과 GLP-1RA(OHP2)의 성상교세포 젖산·H3K9la 기전(Cell Metab 2026).
- [[concept-astrocyte-neuron-lactate-shuttle]] — 뇌 GLP-1R 작용의 성상교세포 대사 축.
- [[edison-2026-liraglutide-in-mild-to-moderate]] — liraglutide 알츠하이머 phase 2b(ELAD, Nat Med 2026).
- [[person-edison-paul]] — GLP-1 신경보호 임상 총괄.
- [[fleming-2026-metabolism-and-the-mind]] · [[concept-metabolic-interoception]] — 인슐린감수성 개선→보상학습·기분 경로(GLP-1RA 항우울 가설).
- [[mehrhof-2026-computational-phenotyping-of-effort]] — semaglutide가 T2D의 effort 동기 편향을 (단면) 회복 못 함(반례).
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[davila-2026-agrp-neurons-are-required-for]] — GLP1R **비발현** 세포(AgRP)가 GLP-1RA 체중 감량에 필수라는 간접 경로; GC→AgRP-GR 매개, 성별·식이·조작시점 의존 (PNAS 2026).
- [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] — 인간 POMC의 `GLP1R` 발현 확인(단 마우스보다 낮음), 인간 AgRP도 저수준 `GLP1R` 검출; VL POMC 아집단에 농축 (Nat Commun 2026).
- [[su-2026-genetic-predictors-of-glp1-receptor]] — `GLP1R` 미스센스 **rs10305420 (p.Pro7Leu)**가 인간 치료반응을 좌우(사본당 추가 −0.76 kg); 같은 좌위 변이가 오심·구토도 좌우하고 **효능 신호와 co-localize**(H4 96.6%) (Nature 2026, 23andMe GWAS n=27,885).
- [[concept-glp1ra-response-variability]] — 반응 이질성 hub(비유전 임상 ~21% + 유전 ~4%p + 행동 표현형 + 회로 4층).
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — hypothalamus **Lepr×Glp1r 공발현 뉴런 = Bnc2/Nkx2-4/Glp1r 3아형**(Ebf1/Trh/Tbx19); ARC는 Trh·Tbx19형, DMH는 Ebf1형 우세. PVH AVP 뉴런도 Glp1r 농축 (bioRxiv 2025).
- [[concept-lateral-septum]] — **LS^Glp1r**: [[duran-2026-the-central-amygdala-gates|Duran 2026]]·[[johansen-2025-brain-control-of-energy|Johansen 2025]]이 "GLP-1R 풍부하나 역할 불명"으로 남긴 limbic system 노드에 세포 좌표가 생긴 곳.
- [[bhatti-mazo-2026-feature-specific-threat-coding-in]] — LS^Crhr2의 **8.4%가 Glp1r 아형**이며, 위협 회피에서 **행동 개시(Av-run onset) 표상 1위**·SuM 최대 입력·BLA 선택적 입력을 받는 뚜렷한 세포군. ⚠️ 섭식·GLP-1RA는 시험되지 않음 (Nature 2026).
- [[azevedo-2020-a-limbic-circuit-selectively-links]] — ★ **LS^Nts 뉴런의 70%가 `Glp1r`⁺**이고, **LS 국소 exendin-4 투여만으로 섭취가 강하게 감소**. LS를 GLP-1RA limbic system 작용점으로 보는 가장 오래된 직접 약리 증거 (eLife 2020, Friedman lab).
- [[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral]] — LS snRNA-seq에서 `Glp1r`가 **`Pdyn`과 공발현**하며, DLS^Glp1r 자극이 섭식을 줄인다는 선행 보고와 수렴. → `Glp1r`는 LS의 **세 독립 좌표계**(Crhr2·Sst/Pdyn·Nts)에 모두 등장하는 수렴 마커 (Neuron 2026). → [[concept-lateral-septum]]
- [[thorens-2024-building-the-glucagon-like-peptide-1-receptor]] — **GLP-1R 분자생물학의 기원**: 1993년 인간 GLP-1R 클로닝(463 aa, CHL 발현, GLP-1 EC50 93 pM·exendin-4 33 pM)과 **exendin-4(1-39)=full agonist / exendin-(9-39)=full antagonist** 규정. 이후 30년의 약리·신호·유전·구조·화학생물학(형광·PET exendin probe) 계보 (Diabetes 2024 Classics).
- [[gonzalez-rellan-2026-weight-loss-independent-actions-of]] — ★ **체중 감소로 설명되지 않는 GLP-1 작용** 총정리: SELECT(체중 9.4%에 MACE 20%↓·중심지방이 효과의 1/3만 매개)·ESSENCE(간 종료점 50–70% 비체중)·STRIDE(BMI<30 다수)·hsCRP 매개 20.6–61.8%. **신경 GLP-1R이 말초 염증 억제에 필수** (Cell Metab 2026, Drucker).
- [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] — ★ "말초 GLP-1RA가 뇌에 들어가는가"를 전용으로 묻는 narrative review(Neurol Ther 2025, McIntyre 그룹, 14편)이자 위 "BBB — 대상을 구분할 것" 주석의 **약물별 정량 근거**: 설치류 뇌 유입속도(Ki)에서 **exendin-4 0.4231·lixisenatide 0.3271 μL/g-min, liraglutide·semaglutide는 측정 불가**; 원인으로 **acylation→albumin 결합**을 지목. 인간 근거는 뇌 영상(연결성·활성) 변화라는 **간접 대리지표**가 거의 전부이고 직접 수치는 PD 환자 **exenatide CSF 1–2%** 한 건뿐이며, 정신병리 관련 표적 engagement의 재현성은 미확립. ⚠️ 이 리뷰의 **초록**은 "전임상에서 liraglutide·semaglutide·exenatide가 BBB를 통과"라고 요약하지만 본문 데이터는 위와 같다 — 초록이 아니라 **본문 수치로** 인용할 것. 위 주석이 Sabbagh를 들어 적은 "BBB 통과를 시사하는 전임상"도 Sabbagh가 이 리뷰를 인용해 쓴 문장이다(Sabbagh ref #74).
- [[concept-glp1ra-cns-access]] — ★ 이 페이지의 BBB 경고 박스를 하나의 hub로 전개: 중추 접근 **4층**(CVO · tanycyte · BBB 본체 · 미주 간접)과 증거등급(A–F)·**약물별 접근 증거 표**. 병합 전의 '6가지 경로'(CVO·tanycyte·수용체매개·수동확산·저분자·회로중계)는 그 페이지의 대응표로 환산된다. 핵심 수치 — 비아실화 exendin-4는 BBB 본체를 직접 통과(Kastin & Akerstrom 2003), **아실화 liraglutide·semaglutide는 측정 가능한 BBB influx 없음**(Salameh/Rhea/Banks 2020, *Biochem Pharmacol* 180:114187)이고 CVO+tanycyte 한정, tirzepatide는 미통과로 보임(Rhea 2024; hub에 ⚠️ 병기 있음); 인간 CSF:plasma는 liraglutide **0.02%** · semaglutide **≈0.4%** · exenatide **1.4–2.1%**.
- [[aronne-2025-tirzepatide-as-compared-with-semaglutide]] — semaglutide 최대내약(1.7/2.4 mg) 72주 −13.7%; tirzepatide와의 head-to-head 비교군 (NEJM 2025, SURMOUNT-5)
- [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] — GLP-1R 작용제 Ex-4가 LH^Vgat의 음식 cue 반응과 섭취 반응 진폭을 모두 낮추고, Cue-Exc·F-Inh 뉴런의 기저 활동을 선택적으로 낮춘다 (2-photon, Cell Rep 2026).
- [[blid-skoldheden-2026-semaglutide-engages-distinct-brainstem]] — GLP-1R을 **발현하지 않는 하류 회로**가 약효를 나르는 사례: 세마글루타이드 반응 **NTS Adcyap1⁺→ARC / →DMH** 투사가 각각 ketogenesis·체중↓와 EE↓를 만들고, 둘 다 motivated feeding(단식 재급식·초콜릿 폭식)만 비혐오적으로 억제 (bioRxiv preprint 2026, Engström Ruud lab).
- [[lu-2024-dorsolateral-septum-glp-1r-neurons]] — ★ **GLP-1R 작용의 "시냅스 전" 좌표**: exendin-4가 **dLS^GLP-1R→LHA 억제 시냅스**의 광유발 IPSC를 키우고 **PPR을 낮춘다**(IPSC t(10)=2.312 p=0.0461 / PPR t(10)=3.135 p=0.0120, n=10 cells/3 mice) — GLP-1R 작용이 세포체 흥분성 변화가 아니라 **GABA 방출 확률 상승**으로 LH engine을 더 세게 누르는 기전. 회로 자체는 GABA성 단시냅스(oIPSC 5/8, TTX→4-AP, PTX 차단)이고 억제→섭취↑ / 투사 특이 활성·종말 광자극→섭취↓. ⚠️ `Glp1r`를 **삭제하지는 않았으므로** [[cao-2024-hunting-for-heroes-brain|Cao 2024]]의 "뉴런 조작 ≠ 수용체 결손" 비판이 그대로 적용되고, Discussion의 PPR 해석이 Results와 어긋난다(preprint 내부 불일치) (bioRxiv preprint 2024 → Mol Metab 85:101960; Pang·Rossi lab). → [[concept-lateral-septum]]
- [[de-vrind-2019-effects-of-gaba-and]] — **섭취를 건드리지 않고 체중을 줄이는 EE 축**의 대비 사례(Obesity 2019): LH^LepR 3일 반복 화학유전 활성은 cage-top chow·물 섭취를 바꾸지 않고 체온↑·체중↓를 냈다. GLP-1RA가 주로 섭취·포만 쪽을 깎는 것과 **상보적 표적 축** 후보라는 읽기(위키 추측; 체중 감소량이 원문에 없어 크기 비교는 불가).
- [[sumithran-2011-long-term-persistence-of-hormonal-adaptations]] — ★ **반례로 중요**: 내인성 활성 GLP-1은 10주째 유의 변화 **없음**, 62주째에만 기저보다 약간 낮음(P=0.005). 요요 방향 호르몬 적응 목록에 GLP-1은 들어가지 않는다.
- [[zhu-2025-hedonic-eating-is-controlled-by]] — 세마글루타이드가 **VTA DA 소비 반응까지** 억제하지만 투여 수일 만에 그 억제가 풀린다 — GLP-1R 포만과 쾌락 도파민의 길항.
- [[nusinovich-2026-going-beyond-glp-1]] · [[bluher-2026-obesity-management-medications-the]] · [[borchers-2026-obesity-pharmacotherapies-and-cognition]] · [[volkow-2026-glp-1-receptor-agonists-in]] · [[hicks-2026-glp-1-therapies-and-cancer]] · [[shadlen-2026-expanding-global-access-to]] — Science 394(6824) 특집 'GLP-1 and beyond'(2026-11-05) 수록 6편: 서문·임상 리뷰·인지·중독·암·세계 접근성.
- [[khan-2025-glp-1-receptor-agonists-significantly]] — GLP-1RA 사용자의 미각 기능 저하(5가지 맛 전부, η²=0.37)
- [[jensterle-2026-semaglutide-and-taste-in-women]] — 반대 방향: semaglutide RCT에서 미각 인지 향상 + 혀 전사체·fMRI
- [[chong-2026-changes-in-eating-behaviour-during]] — 환자 1인칭으로 본 dynamic/stable phase 섭식행동 변화
- [[concept-glp1ra-taste-chemosensation]] — 미각·후각 관련 자료와 그 충돌을 모아 둔 hub
- [[kim-2026-eating-disorder-treatment-clinical-guideline]] — 국내 섭식장애 지침(2026)에는 GLP-1RA의 폭식장애 적용이 권고안에 없다(공백)
