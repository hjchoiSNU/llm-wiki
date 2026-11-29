---
title: "단일세포 multi-omics로 찾은 leptin 작용 조절자 OTP와 NOVA1 (Tan & Tan 2026, Friedman lab)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 bioRxiv. (Friedman) Single-cell multi-omics identify OTP and NOVA1 as regulators of leptin action in hypothalamic feeding circuits.pdf"
authors: [Han L. Tan, Yuqi Tan, Jenelys Ruiz-Ortiz, Matt Paul, Zhaoyu Han, Leah Kelly, Anduena Toci, Kaja Plucinska, Yoko Tajima, Rani Shiao, Bora Lee, Anoj Ilanges, Robert B. Darnell, Paul Cohen, Jeffrey M. Friedman]
year: 2026
journal: "bioRxiv 2026.11.04.764326 (posted 2026-11-06), doi:10.64898/2026.11.04.764326 — Rockefeller University / HHMI, 교신 Han L. Tan·Jeffrey M. Friedman. preprint(미심사)."
---

> [!takeaway] 연구 방향 관점의 핵심
> "하나의 호르몬(leptin)이 같은 수용체·같은 STAT3를 쓰면서 어떻게 AgRP는 끄고 POMC는 켜는가"라는 오래된 역설에, **STAT3가 세포유형마다 다른 표적 유전자를 쓴다**는 multi-omic 답을 준다. 사용자 lab에 주는 것: ① ARC→PVH **위계적 상태 전파**라는 회로 수준 틀(PVH 변화가 ARC보다 더 큼), ② 성인 AgRP 뉴런에서 leptin 반응을 가능케 하는 전사인자 **OTP**, ③ PVH SIM1 뉴런에서 섭식·체중을 **양방향으로** 조절하는 RNA 결합 단백질 **NOVA1** — 모두 [[concept-glp-1|GLP-1]] 비반응·leptin 저항 연구의 분자 표적 후보. GLP-1RA가 leptin 신호 없이는 듣지 않는다는 선행 사실과 직접 연결된다.

# 단일세포 multi-omics로 찾은 leptin 작용 조절자 OTP와 NOVA1 (Tan & Tan 2026, Friedman lab)

## 한 줄 요약
ob/ob 마우스에 leptin을 시간대별로 투여하며 ARC·PVH 뉴런의 snRNA-seq와 snATAC-seq를 동시에 재면, leptin은 **세포 정체성을 바꾸지 않고 상태(state)만** 바꾸며 그 변화가 ARC→PVH로 **위계적으로 전파**되고, 공유된 STAT3가 집단마다 **다른 표적**을 쓰며, 그중 AgRP의 **OTP**는 leptin의 AgRP 억제에 필수이고 PVH의 **NOVA1**은 섭식·체중을 양방향 조절한다. (bioRxiv 2026, Friedman lab)

## 핵심 내용

### 배경·문제
- [[concept-leptin|Leptin]]은 LepRb → JAK-STAT3 경로로 작동하지만, 같은 수용체·같은 STAT3를 쓰면서도 **AgRP/LepR 뉴런은 억제**하고 **POMC/LepR·BNC2/LepR 뉴런은 활성화**한다. 이 역설의 분자적 근거가 불명.
- 또한 leptin 신호가 LepR을 발현하지 **않는** 하류 뉴런(특히 PVH)으로 어떻게 전파되는지 체계적으로 평가된 적이 없다.
- 치료적 동기: **GLP-1R 작용제는 leptin 신호가 온전해야 듣는다** — leptin 결핍/LepR 결핍 마우스, GLP1R 뉴런에서 LepR을 없앤 마우스에서 효과가 없다. 즉 leptin이 "포만 신호에 반응할 수 있는 상태"를 만들어 둘 가능성.

### 모델·방법
- 야생형 대조와 **ob/ob(leptin 결핍)** 마우스에서 ARC·PVH를 미세해부 → flow cytometry로 뉴런 핵 농축 → **snRNA-seq + snATAC-seq**를 baseline과 leptin 투여 **3·27·75시간** 시점에 동시 수행(27·75시간은 8시간마다 투여, 조직은 마지막 주사 3시간 후 채취).
- QC 후 snRNA-seq **24,198 핵**, snATAC-seq **33,899 핵**.
- 분석: Leiden clustering, 시간대별 differential expression(LepDEG), **Hotspot** 공발현 모듈, **RNA velocity**(상태 전이 방향), cis-regulatory element(CRE)-유전자 연결(<250 kb), **SCENIC+** regulon 추론, **CellChat** 세포간 통신 추론.
- 기능 검증: `AGRP-Cre × LSL-Cas9-GFP`에 ARC로 AAV-sgOtp(또는 sgCtrl) 주입(CRISPR), `SIM1-Cre × LSL-Cas9-GFP`에 PVH로 sgNova1; 추가로 `Sim1-Cre::Nova1^fl/fl` 및 AAV-DIO-Nova1-GFP 과발현. 전기생리(발화율), 섭식량, 체성분, indirect calorimetry(EE·RER), 당부하·인슐린 민감도.

### 결과 1 — leptin은 정체성이 아니라 "상태"를 바꾼다
- ARC에서 21개, PVH에서 23개 뉴런 cluster. 모든 조건(WT·ob/ob·leptin 처치)에서 **cluster 구조가 동일** — 처치 특이 cluster 없음 → leptin은 성숙 뉴런 정체성 유지에 필요하지 않고 **상태만 조절**.
- 알려진 집단(AGRP/LepR, POMC/LepR, BNC2/LepR; PVH의 BDNF·GLP1R 뉴런)을 모두 회수했고, 새 집단으로 ARC의 **LEF1 뉴런**, PVH의 **PIEZO2 뉴런**을 발견. PVH 분석은 `Sim1`⁺ 흥분성 집단에 한정(GABA성 cluster는 PVH 특이 marker가 없어 제외).
- 예상대로 `Fos`는 POMC/LepR에서 ↑, AGRP/LepR에서 ↓. `Stat3`·`Socs3`는 세 LepR 집단에서 유도.
- LepDEG는 점진적 유도형·점진적 억제형·이상성(biphasic) 등 여러 시간 패턴으로 나뉘며, GO는 신경 발달·시냅스 전달·신경펩타이드 호르몬 활성·펩타이드 생합성.
- Hotspot 모듈: a-M1 = AGRP/LepR 정체성 모듈(`Agrp`·`Npy`·`Otp`·`Acvr1c`, 조건에 걸쳐 거의 보존), a-M2(미토콘드리아 에너지 대사, leptin에 ↑), a-M4(신경 신호·발달, ↓).

### 결과 2 — ARC→PVH로의 위계적 상태 전파와 통신망 재편
- RNA velocity pseudotime에서 leptin 처치 세포는 ob/ob와 WT **중간**에 위치하고, 3·27·75시간 사이 차이는 ob/ob–WT 간 차이에 비해 작음 → **빠르고 안정적인 상태 전환**. 단 75시간에도 WT에 완전히 도달하지는 못함.
- **PVH는 LepR을 발현하지 않는데도 pseudotime 이동이 ARC보다 컸다** → ARC가 먼저 반응하고 하류 PVH에서 더 광범위한 전사 재구성이 일어나는 **위계적 조직**.
- ARC cluster 16(`Sim1`)·18(`Sema3e`)은 질서 있는 전이를 보이지 않음 → leptin과 대체로 독립적인 집단.
- velocity 기여 유전자는 세포유형 특이적: AGRP/LepR은 `Npy`·`Lepr`·`Ghr`·`Calcr`·`Acvr1c`·**`Otp`**; POMC/LepR은 `Pomc`·`Calb1`·`Cacna2d1`·`Htr2c`·`Irs4`·`Alcam`.
- CellChat: 기존 상호작용(BNC2/LepR→AGRP/LepR, AGRP/LepR→POMC/LepR)을 회수하고 새 후보 **BNC2/LepR→GHRH 뉴런**을 제시. leptin 처치 후 **LepR 뉴런은 상호작용 수가 증가**, 비-LepR ARC·PVH 뉴런은 **감소**하되 특이성 비율은 상승 → leptin은 연결을 균일하게 늘리는 게 아니라 **광범위·저특이 신호를 쳐내고 선택적 신호를 강화**(network refinement). ARC에서 NPY 신호는 ob/ob에서 최소였다가 leptin에 따라 WT 수준으로 회복, PVH의 FGF 신호는 ob/ob에서 최고.

### 결과 3 — 공유된 STAT3가 집단마다 다른 프로그램을 돌린다
- snATAC 기반 cis-regulatory map: 많은 leptin 반응 유전자에서 연결된 CRE 접근성이 전사 변화를 따라갔으나, 일부는 **염색질 재구성 없이** 전사만 변함.
- SCENIC+: 정체성 regulon(ARC c19 `Lef1`, ARC c16 `Ebf3`, PVH c3 `Nr3c2`)은 안정. leptin 의존적으로 변하는 regulon도 존재 — ARC c10에서 **`Tcf7l2`(당뇨 연관 전사인자) 활성 감소**, ARC c7 `Meis1`·PVH c16 `Ar` 활성 증가.
- STAT3 motif 접근성·regulon 활성은 **모든 LepR 아형에서 증가**. 그러나 추론된 STAT3 표적은 집단마다 크게 다름:
  - AGRP/LepR → `Otp`, `Acvr1c`
  - POMC/LepR → `Ryr3`, `Lin28b`
  - BNC2/LepR → `Prex2`, `Kctd8`
  GO도 갈라짐(AGRP는 glycosyl/hexosyltransferase·metalloendopeptidase, BNC2는 호르몬 결합·단백분해효소 결합·세포접착).

### 결과 4 — OTP: leptin의 AgRP 억제에 필수
- leptin은 `Otp` 발현을 **AGRP/LepR 뉴런에서만 선택적으로** 올린다. OTP는 velocity 상위 + STAT3 예측 표적 + AGRP 특이 발현으로 세 분석에서 모두 지목.
- 성체 ARC에서 CRISPR로 `Otp` 제거(sgOtp):
  - **전기생리**: 대조 뉴런은 leptin에 발화율이 억제되는데, OTP 결손 AgRP 뉴런은 **억제되지 않음**.
  - **행동**: leptin의 급성 섭식 억제가 **사라짐**.
  - **장기**: 10주간 체중 증가(주로 **지방량**, 제지방량 불변), 일일 섭식량 증가. EE는 체중 보정(ANCOVA) 후 차이 없음, RER·운동량 불변 → **섭식 증가가 주 원인**. 이후 내당능·인슐린 민감도 악화.
- 발달기 `Otp` 결손은 AgRP 뉴런 자체를 없애지만, **성체 결손은 AgRP 계통 세포 수를 줄이지 않음**(10주 후 mCherry 표지 뉴런 수 동등) → 생존이 아니라 **성숙 상태 유지**의 문제.
- 함의: 빠른 전기생리 반응은 STAT3 전사에 직접 의존할 수 없으므로, 저자들은 **STAT3 프로그램이 "허용 상태(permissive state)"를 미리 깔아 두고** 그 위에서 급성 반응이 일어난다고 해석.

### 결과 5 — NOVA1: PVH에서 섭식·체중을 양방향 조절
- PVH velocity 상위 유전자로 **`Nova1`**(RNA 결합 단백질, 주로 억제성 뉴런에서 연구됨)이 지목. ob/ob PVH에서 높고 leptin 투여로 감소. 반대로 **밤샘 절식**이나 **AGRP/LepR 뉴런 화학유전 활성화**는 PVH NOVA1 단백질을 증가 → ARC 하류에서 **공복 구동에 따라 조절**.
- PVH SIM1 뉴런에서 `Nova1` CRISPR 제거: 10주 체중 증가 **감소**(지방·제지방 모두), 일일 섭식량 **감소**, EE는 체중 보정 후 차이 없음. 유전적 `Sim1-Cre::Nova1^fl/fl`도 같은 방향.
- NOVA1 **과발현**: 섭식 증가·점진적 체중 증가(지방·제지방 모두), 그리고 **leptin의 섭식 억제 효과를 무디게 함**.
- 즉 NOVA1은 흥분성 PVH SIM1 뉴런에서 작동하는 **전사후(post-transcriptional) 조절 층** — 기존 NOVA1 연구(억제성 뉴런 중심)와 다른 영역.

### 해석·한계
- 모델: leptin은 ① 세포유형 특이 전사 조절, ② 염색질 재구성, ③ 전사후 조절(NOVA1), ④ 회로 수준 통신 재편의 **다층 구조**로 에너지 균형을 조절하며, 빠른 생리 반응이 가능한 **허용 상태**를 만든다.
- 한계: **preprint(미심사)**. ① 선천적 leptin 결핍(ob/ob) + 단기 보충이라는 모델이라 **식이유발비만·leptin 저항 상태로 일반화되는지 미검증**(저자들도 명시), ② STAT3가 어떻게 세포마다 다른 표적을 고르는지(염색질·보조인자) 미해결, ③ CellChat·SCENIC+·velocity는 모두 **추론 기반**이며 직접 검증되지 않음, ④ OTP·NOVA1의 하류 표적 유전자·스플라이싱 변화는 아직 밝혀지지 않음, ⑤ 75시간으로도 WT 상태에 수렴하지 않아 더 긴 노출이 필요할 가능성.
- 추가 후보 유전자(검증 안 됨): `Acvr1c`(비만 유전 연관·치료 표적 탐색 중), `Alcam`, `Ryr3`, `Lin28b`.

## 관련 페이지
- [[concept-leptin]] — leptin hub. 본 논문은 "같은 LepR-STAT3가 왜 반대 효과를 내는가"에 **STAT3 표적 분기**라는 답을 제시하고, leptin이 정체성이 아니라 **상태**를 조절함을 보임.
- [[concept-npy-agrp-neurons]] — AgRP 뉴런에서 leptin 반응을 가능케 하는 전사인자 **OTP**를 추가. 성체 AgRP 뉴런의 "성숙 상태 유지" 층.
- [[concept-pomc-neurons]] · [[concept-melanocortin-system]] — POMC/LepR의 STAT3 표적(`Ryr3`·`Lin28b`)이 AgRP와 전혀 다름 → melanocortin 양 갈래의 분자적 분기점.
- [[concept-paraventricular-nucleus]] — PVH가 LepR 없이도 **ARC보다 큰 상태 변화**를 보이는 하류 effector이며, 그 안에서 NOVA1이 섭식·체중을 양방향 조절.
- [[concept-arcuate-nucleus]] — ARC 1차 leptin 표적. 새 집단(LEF1 뉴런)과 leptin 비반응 cluster(`Sim1`·`Sema3e`)를 보탬.
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — 같은 **snRNA-seq + snATAC-seq로 LepRb 뉴런**을 본 선행 연구(세포아형 특이 cis-조절요소와 인간 비만 연관). 본 논문은 거기에 **시간 경과·ob/ob 보충·PVH 하류 전파**를 더한다.
- [[concept-cis-regulatory-element-obesity]] — CRE-유전자 연결과 SCENIC+ regulon 분석의 개념적 틀. 본 논문의 `Tcf7l2` regulon 변화 등이 여기에 붙는다.
- [[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons]] — leptin과 GLP-1R이 겹치는 시상하부 집단. 본 논문의 "GLP-1RA는 leptin 신호가 있어야 듣는다"는 전제와 직결.
- [[davila-2026-agrp-neurons-are-required-for]] — GLP-1RA 체중감소에 AgRP 뉴런이 필요. 본 논문은 그 AgRP 뉴런의 leptin 반응성을 만드는 분자(OTP)를 제공.
- [[concept-hypomap]] — 시상하부 단일세포 아틀라스. 본 논문의 cluster 주석을 비교·확장할 참조 틀.
- [[bacharach-2026-a-hypothalamic-circuit-links-hunger]] — AGRP→PVH 축의 회로·행동 쪽 증거. 본 논문은 같은 축의 **분자·전사 상태** 쪽을 채운다.
- [[person-friedman-jeffrey]] — 교신 저자(leptin 발견자) 연구 계보.
