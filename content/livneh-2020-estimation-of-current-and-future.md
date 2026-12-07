---
title: "Insula의 현재·미래 생리상태 추정 (Livneh 2020)"
type: paper
created: 2026-07-05
updated: 2026-09-19
source: raw/Livneh et al. 2020, Neuron — Estimation of Current and Future Physiological States in Insular Cortex.pdf
authors: [Livneh Y, Sugden AU, Madara JC, et al., Lowell BB, Andermann ML]
year: 2020
---

> [!takeaway] 연구 방향 관점의 핵심
> **insula는 "지금 배고픔"과 "곧 배부를 것"을 동시에 부호화한다.** insula 뉴런의 **지속 활동(ongoing activity)** 이 현재 생리상태(배고픔/목마름)를 나타내고, 학습된 음식·물 **단서(cue)** 는 이 패턴을 즉시 **미래 포만상태**로 전환시킨다(실제 섭취 전 초 단위 예측). 회로적으로 hunger(AgRP)·thirst(MnPO) 뉴런이 **PVT→BLA→insula** 로 수렴한다. 최형진 랩의 [[concept-interoception|anticipatory interoception]]·[[concept-need-motivation-pleasure-utility|NMPU]]("Need=예측된 결핍") 이론의 **직접 신경 증거**이자, food-safety 결정 시 insula가 "섭취의 예상 결과"를 미리 시뮬레이션한다는 가설의 토대.

# Insula의 현재·미래 생리상태 추정 (Livneh 2020)

## 한 줄 요약
insular cortex가 지속 활동으로 현재 생리상태를, 학습된 단서반응으로 미래 포만상태를 부호화하는 두 독립 표현축을 유지하며, hypothalamus-gated amygdala 입력으로 이를 통합한다 (Neuron 2020).

## 핵심 내용

**Background.** 내수용감각은 항상성·인지·정서 결정의 기반이고 insula가 그 cortex 통합지지만, **세포 수준에서 insula가 생리상태를 어떻게 표현하고 예측단서와 연계**하는지는 미지였다.

**Method.** 2-photon 칼슘이미징(GCaMP6f)으로 insula L2/3 1,953 뉴런(9마리) 기록. 물/음식 제한으로 배고픔/목마름 유도, Go/No-Go 시각판별 과제. cue 반응 vs 지속활동 비교. PVT·MnPO·BLA→insula 입력 특성화. AgRP·SFO^GLUT·MnPO 광유전 조작으로 인과 검증.

**Results.**
- **현재 상태 = 지속활동**: thirsty vs quenched 상태에서 insula ongoing activity 패턴이 뚜렷이 분리, 과제 참여·각성·운동과 독립.
- **미래 상태 = 단서반응**: 물/음식 cue 제시 시 활동이 현재상태 패턴에서 **미래 포만 패턴으로 초 단위 즉시 전환**(실제 섭취는 수십 분 뒤).
- **수렴 회로**: hunger(AgRP)·thirst(MnPO) 뉴런이 공통 **PVT→BLA→insula** 로 수렴. 광유전 활성/억제로 단서반응·지속활동 조절.
- **hypothalamus 외 경로 시사**: AgRP 활성 단독은 지속활동 패턴 자체는 복원 못 함 → 내장/brainstem afferent 등 다른 경로로도 상태정보 도달.
- **BLA 입력의 지시적 역할**: BLA→insula 축삭이 물 cue·보상에 반응(~91%), 음식제한 시 음식 cue 반응 선택적 → 학습 동기단서를 insula로 라우팅.

**Main claim.** insula는 내장 감각입력과 hypothalamus-gated amygdala(학습단서) 입력을 통합해 **현재 상태의 지속 표현 + 예측적 미래상태 표현**을 유지하며, 임박한 항상성 회복의 생리결과를 신속히 "시뮬레이션"해 동기·의사결정을 안내한다.

## 관련 페이지
- [[concept-insula]] — 본 논문이 insula의 현재·미래 상태 이중부호화를 규명(insular gating).
- [[concept-interoception]] — anticipatory interoception("예측된 결핍")의 직접 세포 증거.
- [[concept-need-motivation-pleasure-utility]] — "Need = predicted deficit" 이론의 신경 대응.
- [[gehrlach-2019-aversive-state-processing-in-the]] — 같은 insula의 **혐오상태** 부호화·CeA/BNST 하향제어와 상보.
- [[concept-arcuate-nucleus]] — 상류 hunger(AgRP) 뉴런(PVT→BLA→insula 수렴).
- [[concept-lateral-hypothalamus]] — 내수용 상태·동기 부호화의 또 다른 상류.
- [[concept-basolateral-amygdala]] — 학습 동기단서를 insula로 라우팅하는 관문(BLA).
- [[huang-2021-the-insulo-opercular-cortex-encodes]] — 인간 insula의 음식 anticipation 선제 부호화(종간 대응).
- [[overview-appetite-energy-homeostasis]] — 예측적 항상성 큰 그림.
- [[overview-cea-glp1r-food-safety-alarm]] — 본 논문을 food safety alarm의 **cortex 내수용 예측층(6층)**으로 인용하는 종합 페이지(역방향 링크).
- [[schiff-2018-an-insula-central-amygdala-circuit]] — 같은 insula에서 출발하는 예측적 혐오 회피(IC→CeL) 학습 축.
- [[zhao-2026-direct-interoceptive-input-to-the]] — insula 심부층 LepR⁺ 뉴런이 섭식 직전↑·섭취 시↓로 상태를 추적(본 논문의 현재·미래 상태 부호화와 상보).
- [[essner-2026-brainstem-sensing-of-multiple-body]] — 같은 lab이 InsCtx의 하류를 본 편. **InsCtx→LPBN 축삭 광자극이 LPBN 뉴런의 29.8%만 구동하는데, 그 선택이 post-ingestive(Late Ensure)·LiCl·위 신장 뉴런 쪽으로 치우친다**(InsCtx 구동+Ensure 활성군의 65.2%가 Late vs Ensure 전용군 15.1%). 저자들은 본 논문의 "현재·예상 생리상태 부호화"를 받아 **InsCtx가 예상되는 내장 변화를 LPBN에서 미리 모사한다**는 가설을 제시한다. 또 LPBN에서도 수십 분 규모의 느린 활성 변화가 각성 변화 없이 나타나, 본 논문의 InsCtx 지속 활성의 **뇌간 쪽 대응물** 후보가 된다 (Neuron 2026).
- [[rafael-2026-a-cortical-basis-for-perception]] — **같은 lab의 직접 후속**. 2020이 insula의 현재·미래 생리상태 부호화를 집단 수준에서 보였다면, 2026은 같은 microprism·manifold 파이프라인으로 **단일 trial의 "지각 보고"** 까지 내려간다. 연속선이면서 해상도 전환.
