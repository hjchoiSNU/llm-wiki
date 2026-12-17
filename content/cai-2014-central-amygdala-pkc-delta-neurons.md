---
title: "Central amygdala PKC-δ⁺ 뉴런이 다중 anorexigenic 신호를 매개한다 (Cai 2014)"
type: paper
created: 2026-07-05
updated: 2026-10-03
source: raw/Cai et al. 2014, Nat Neurosci — Central amygdala PKC-δ⁺ neurons mediate multiple anorexigenic signals.pdf
authors: [Cai H, Haubensak W, Anthony TE, Anderson DJ]
year: 2014
---

> [!takeaway] 연구 방향 관점의 핵심
> **CeA food-safety-alarm의 세포 원전.** central amygdala(CeA)의 **PKC-δ⁺ GABAergic 뉴런**이 CCK(포만)·LiCl(구역)·LPS(염증/병증)·쓴맛 등 성질이 다른 여러 **anorexigenic 신호를 하나의 노드로 수렴**시켜 섭식을 강력·즉각 억제함을 처음 규명. 이 세포군은 공포·불안이 아닌 **순수 식욕 억제**를 담당(공포·CTA·freezing 미유도)하고, LPB(CGRP)·insula·BLA 입력을 받아 국소 GABA로 CeA 출력을 재편한다. 최형진 랩의 [[overview-cea-glp1r-food-safety-alarm|food-safety-alarm]]에서 **"먹으면 안 되는 신호"의 CeA 통합 허브**로, [[concept-central-amygdala-glp1r|CeA^Glp1r]]·[[duran-2026-the-central-amygdala-integrates|Duran의 PKCδ 필요성]]과 직접 맞물리는 회로적 토대.

# Central amygdala PKC-δ⁺ 뉴런이 다중 anorexigenic 신호를 매개한다 (Cai 2014)

## 한 줄 요약
CeA의 PKC-δ⁺ GABAergic 뉴런이 포만·구역·병증·불쾌한 맛 등 여러 anorexigenic 신호를 통합하는 억제 허브이며, 이 세포의 활성은 배고픔 상태에서도 섭식을 강력·가역적으로 차단한다 (Nat Neurosci 2014).

## 핵심 내용

**Background.** 포만·sickness·혐오 자극은 모두 섭식을 억제하지만, 이 이질적 anorexigenic 신호들이 회로에서 **수렴(convergent)** 하는지 **병렬(parallel)** 인지 불명확했다. CeA는 섭식 조절에 관여한다고 제안됐으나 세포 이질성 탓에 역할이 혼란스러웠다.

**Method.** PKC-δ-Cre 마우스로 세포 표적화. ChR2(광활성)·eNpHR3.0(광억제)·hM4Di(CNO 화학억제)로 양방향 조작. 단시냅스 역행추적으로 입력 규명, ChR2-보조 회로매핑으로 출력 확인. 20분/24시간 섭식·불안검사(EPM·open-field·light-dark)·급성 슬라이스 패치클램프.

**Results.**
- **다중 신호 감지**: CCK·LiCl·LPS 투여 후 CeA Fos⁺의 약 80%가 PKC-δ⁺.
- **필요성**: hM4Di 억제 시 CCK의 섭식억제가 유의하게 rescue(LiCl 부분, LPS는 무관 → 선택적 매개).
  - ⚠️ **Fos 수렴 ≠ 기능적 필요성**: 상단 callout과 [[overview-cea-glp1r-food-safety-alarm]]·[[concept-central-amygdala-glp1r]]에 쓰인 "CCK·LiCl·LPS 다중 수렴"은 **Fos 수준의 수렴**(CeA Fos⁺의 ~80%가 PKC-δ⁺)을 가리킨다. 화학유전 억제에서 실제로 필요했던 것은 **CCK(및 부분적으로 LiCl)** 뿐이고 **LPS 식욕억제에는 불필요**했다. 병증(염증)성 anorexia를 CeA 경유로 설명할 때 이 제한을 반드시 붙일 것.
- **충분성**: 5 Hz 광활성 → 음식박탈 상태에서도 섭식 강력 억제(가역). 접근 지연↑·접근 횟수↓ (appetitive·consummatory 모두).
- **탈억제로 과식**: eNpHR 침묵 → 포만 마우스 섭취 ~2배↑, 포만 도달 T₀.₅ 8.2분(vs GFP 4.2분).
- **입력 수렴**: LPB·insula·BLA 등에서 역행 라벨. **LPB→CeA PKC-δ⁺ 입력의 ~60%가 CGRP⁺**([[campos-2016-parabrachial-cgrp-neurons-control-meal|CGRP^PBN]] 연결).
- **국소 기전**: PKC-δ⁺ → CeA PKC-δ⁻ 뉴런을 단시냅스 억제(20/20 IPSC); bicuculline로 광유발 섭식억제 차단(GABA 필수).
- **공포와 분리**: 광활성이 불안·CTA·freezing을 유도하지 않음 → 정서가 아닌 식욕 자체 억제.

**Main claim.** CeA PKC-δ⁺ GABAergic 뉴런 = 포만·병증·불쾌한 맛 등 다중 anorexigenic 신호의 **초기 수렴 억제중추**로, 국소 GABA 탈억제/억제를 통해 상황의존적으로 섭식을 종료시킨다.

## 관련 페이지
- [[concept-central-amygdala-glp1r]] — 같은 CeA 노드의 GLP-1R 세포군; PKC-δ와 비중복·상보 관계.
- [[duran-2026-the-central-amygdala-gates]] — Ex-4(GLP-1RA) hypophagia에 **Prkcd^CeA가 필요**함을 확정(본 논문의 기능적 후속; Mol Metab 출판판 — pellet retrieval은 암·수 모두, active poke은 암컷에서만 rescue되며 rescue는 불완전. 프리프린트는 [[duran-2026-the-central-amygdala-integrates]]).
- [[campos-2016-parabrachial-cgrp-neurons-control-meal]] — 상류 CGRP^PBN → PKC-δ^CeA 포만/혐오 입력(본 논문의 LPB CGRP 입력).
- [[concept-parabrachial-cgrp-alarm]] — CeA 상류 brainstem 일반경보 hub.
- [[douglass-2017-central-amygdala-circuits-modulate-food]] — 대조되는 CeA^Htr2a **양성-가치 섭식촉진** 극(PKC-δ 억제).
- [[concept-conditioned-taste-aversion]] — CeA가 처리하는 혐오학습(단, 본 세포는 CTA 미유도 = 순수 식욕억제).
- [[concept-insula]] — PKC-δ⁺로의 cortex 입력원(내수용).
- [[overview-cea-glp1r-food-safety-alarm]] — "먹으면 안 되는 신호"의 CeA 통합 허브로서의 종합.
- [[rossi-2018-overlapping-brain-circuits-for]] — CeA PKCδ(식욕 억제극)를 intermediate 노드 CeA의 섭식 제어 예로 인용한 Stuber lab 리뷰 (Cell Metab 2018).
- [[schmit-2026-transient-and-persistent-ensemble-encoding]] — **본 논문의 단일세포 후속(Cai lab)**: 같은 PKC-δ 집단을 miniscope로 기록해 접근 시 일시적 활성과 CCK/포만 시 지속적 활성이 **겹치지 않는 두 앙상블**임을 보임. 여기서 보인 'c-Fos 상 ~20%만 CCK 반응'의 실체이자, bulk 조작 해석의 한계를 지적.
