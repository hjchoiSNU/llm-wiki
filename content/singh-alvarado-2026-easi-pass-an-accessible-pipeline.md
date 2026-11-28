---
title: "EASI-PASS: 기능 영상과 mRNA 프로파일링을 잇는 보급형 파이프라인 (Singh Alvarado 2026, bioRxiv)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 bioRxiv (Andermann) EASI-PASS- An accessible pipeline for linking functional imaging and 1mRNA profiling.pdf"
authors: [Jonnathan Singh Alvarado, Crystian Massengill, Josh Stern, Oren Amsalem, Bettina Ventura, Ahram Jang, Sarah Cook, Ana Veliche, Praneel Sunkavalli, Diti Patel, Juliana Colaccino, Kathryn Evans, Yuhan Wang, Mark L. Andermann]
year: 2026
journal: "bioRxiv 2026.08.21.746328 (2026-08-28 게시), doi:10.64898/2026.08.21.746328 — BIDMC/Harvard, 교신 Mark L. Andermann. preprint(미심사), CC-BY 4.0."
---

> [!takeaway] 연구 방향 관점의 핵심
> **방법론 도구** — 기록한 뉴런 하나하나에 사후 **EASI-FISH 유전자 발현**을 붙이는 파이프라인으로, 특수 장비 없이 통상의 2-photon·confocal만으로 **세포의 ~78%**를 정합한다. 사용자 lab 관점의 가치: GRIN 렌즈·miniscope로 기록한 hypothalamus·brainstem 섭식 뉴런에 사후 분자 정체(AgRP/POMC/GLP1R/Calca/Pdyn 등)를 부여할 수 있어, "기능 집단 ↔ 분자 아형" 간극을 메운다. 같은 Andermann lab의 [[essner-2026-brainstem-sensing-of-multiple-body]]가 남긴 한계(MERFISH를 좌표로만 정렬)의 직접적 해법이며, [[wang-2026-multimodal-alignments-of-in|TRU-FACT]]의 보급형 대안으로 비교해 둘 만하다.

# EASI-PASS (Singh Alvarado 2026, bioRxiv)

## 한 줄 요약
**EASI-PASS**(EASI-FISH Post-hoc Alignment by Spatial Segmentation)는 살아 있는 조직의 칼슘 영상과 사후 **EASI-FISH**(팽창·투명화한 두꺼운 조직의 다중 라운드 in situ hybridization) 영상을 **세포 모양·위치 기반으로 정합**해 기록된 뉴런 수천 개의 유전자 발현을 읽어내는 공개 파이프라인이며, 두 응용에서 (1) spinoparabrachial 입력을 받는 PBN 뉴런이 ***Syt10***에 농축돼 있고 (2) 시각피질 interneuron class·subtype마다 각성 조절과 상관의 공간 감쇠가 다르다는 결과를 냈다. (bioRxiv 2026, Andermann lab)

## 핵심 내용

### 문제
- 기능 영상(수천 세포, 수일 추적)과 공간전사체([[concept-spatial-transcriptomics]])는 각각 성숙했지만, **같은 세포에서 둘을 합치는 일**은 주류가 되지 못했다. 박절·조작 중 조직 변형, 양 모달리티 간 세포 형광 강도·공간 프로필 차이 때문.
- 기존 해법들은 특수 장비를 요구하거나 정합 효율이 낮고 시야가 작아(보통 < 0.5 mm²) 실험당 정합 세포 수가 적었다.

### 설계 — 왜 되는가
1. **픽셀 단위 정합이 아니라 분할된 세포의 위치·모양**으로 등록 → 계산량이 적다.
2. 얇은 절편이 아니라 **팽창·투명화한 두꺼운 슬랩(최대 500 µm)**에 정합 → 약간의 기울기 불일치를 견딘다.
3. 생체·사후 양쪽에 남는 **드문 형광 표지**(예: tdTomato 축삭)를 초기 거친 정합의 앵커로 사용.
4. soma 국한 **Ribo-GCaMP8s**: EASI-FISH 분할용 cytoDAPI 염색과 세포 모양이 비슷해 매칭률이 오르고, GCaMP6/8보다 잘 씻겨 나가 **mRNA용 색 채널이 하나 더 확보**된다.
- 워크플로: (1) TIFF 입력 → (2) BigWarp로 수동 landmark → (3) 세포 분할 후 mask 기반 정합·매칭 → (4) FISH 라운드 간 등록·발현값 추출 → 하나의 표로 출력. stitching·분할·라운드 등록·신호 추출 모듈 포함, 대부분 자동 실행이며 사람 개입은 landmark 배치와 품질 확인뿐.

### 매칭 성능
- 자체 **Soma-print** 지표(이웃 세포들의 기하 배치로 매칭하고 2순위 점수 분포로 보정 → 세포별 정합 확률)와 IoU(>0.3) 매칭은 둘 다 매칭된 경우 **약 94%**가 같은 짝을 골랐고, Soma-print가 **약 9% 더 많은** 세포를 매칭했다.
- 단계적 정합을 거칠수록 mask 중첩·매칭 비율·1–2순위 점수 차가 모든 표본에서 개선.
- 최종: **in vivo 27,152 세포 중 83%**(5마리), **급성 절편 20,397 세포 중 72%**(7마리 7슬랩) 매칭 — 요약상 ~78%.

### 응용 1 — spinoparabrachial 입력을 받는 PBN 뉴런은 *Syt10*+
- PBN은 spinal·vagal·체액 신호가 모이는 감각 hub이고([[concept-parabrachial-cgrp-alarm]]), 분자 세포형은 소구역별로 모여 있지만 겹침도 있다. 표적: **lumbar dorsal horn → PBN** 경로(통증·가려움·온도 전달)를 받는 PBN 뉴런의 분자 서명.
- 방법: PBN에 Ribo-GCaMP8s, lumbar dorsal horn 축삭에 ChrimsonR-tdTomato. 급성 절편에서 축삭 광자극 + 칼슘 영상(저배율로 PBN 대부분을 1.2 mm² 한 시야에, 슬랩당 평균 2,914 뉴런). tdTomato 축삭이 EASI-FISH 후에도 남아 정합 앵커로 쓰임.
- 광자극은 거의 전적으로 **lateral PBN(LPBN)에 국한된** 부분집합을 흥분시켰다. 7라운드 EASI-FISH로 최대 20개 marker 유전자(라운드당 3개) 측정, PBN 뉴런만 분석(6슬랩 9,024 매칭 뉴런). 그중 **1,242개(13.7%)**가 광자극에 활성.
- 활성 뉴런은 ***Syt10*, *Th*, *Pdyn*** 발현이 더 높았고 나머지 유전자는 대체로 겹쳤다. 발현 십분위별로 보면 *Syt10*·*Pdyn*·*Th* 최상위 십분위에서 유발 반응이 더 컸고, 활성 뉴런 비율도 십분위를 따라 증가. P(gene+|activated)와 P(activated|gene+) 모두 ***Syt10*이 최고**.
- **국소 특이성 검증**: (a) 유전자 발현 + 주변 ChrimsonR 축삭 밀도 + 완만한 위치 경사를 함께 넣은 다중회귀에서도 *Syt10*이 반응 크기의 최강 예측자, (b) 반경 50 µm 안의 저발현 이웃과 비교해도 *Syt10*+ 뉴런이 더 크게·더 자주 활성 → **미세 규모의 분자 특이성**.
- 함의: *Syt10*은 dorsolateral PBN을 표지하며, 선행 연구가 후보로 제시한 *Tacr1*·*Calca*보다 spinorecipient 뉴런을 잘 예측한다. 통증 관련 집단만 겨냥하고 호흡·malaise 담당 이웃은 보존하는 표적화의 출발점.

### 응용 2 — 시각피질 interneuron class·subtype의 각성·공간 상관
- Sst-Cre;Ai14 마우스 시각피질에 Ribo-GCaMP8s 범뉴런 발현, layer 2/3의 40 µm 간격 3개 평면(각 5.2 Hz, 평면당 ~1.2 mm²)을 자발 행동(러닝휠) 중 기록. tdTomato가 거친 정합 앵커 겸 검증 지표.
- 한 실험에서 *Pvalb*·*Sst*·*Vip* 각 class당 **~150–250개 interneuron**과 흥분성 추정 뉴런 ~4,000개를 동시에 확보. 검증: EASI-FISH로 *Sst*+인 뉴런의 75% 이상이 tdTomato+(*Pvalb*+는 6.8%, *Vip*+는 <1%), VIP/SST의 layer 2/3 내 깊이 분포도 기존 지식과 일치.
- **각성(pupil) 조절**: class마다 중앙값이 다름 — PV는 양·음 상관이 거의 반반, VIP는 대부분 양, SST는 중간. *Calb2* 공발현 subtype은 SST·VIP 모두에서 각성과의 양의 상관이 더 높았다.
- **공간 상관 감쇠**: 같은 class 쌍의 상관은 거리에 따라 지수적으로 감소. 흥분성 추정 뉴런과 PV 쌍은 급격히 감쇠, **VIP는 먼 거리에서도 상관 유지**, SST는 중간. *Calb2*+ SST·VIP 쌍은 공간 감쇠 상수(λ)가 유의하게 더 컸다. 절편(가까운 이웃 간 상관)은 class 간 차이 없음.
- **두 모델 비교**: (1) class별로 공유 흥분성 입력의 측방 범위가 다르다 vs (2) class별 각성 결합의 기여도가 다르다. VIP에서는 λ가 클수록 각성 양의 조절이 강해 모델 2와 부합했으나, PV·SST에서는 관계가 약하고 비표지 뉴런에서는 부호가 뒤집혔다 → 다른 class에서는 국소 흥분성 입력 통합 등 다른 요인(모델 1)이 더 클 수 있다. *Calb2*+/− subtype 각각에서도 같은 경향이고, class별 지수 적합 품질 차이로 인한 인공물도 배제.

### 한계
- **preprint(미심사)**.
- 초기 정합의 landmark는 수동(조직 방향 기록이 잘 돼 있으면 보통 30분 이내).
- EASI-FISH의 **균일한 팽창·완전한 투명화**에 정합 품질이 좌우되므로 조직·응용마다 프로토콜 조정이 필요할 수 있다.
- 분자 신호를 **평균 형광 강도**로 요약했다(단일 mRNA puncta 계수 아님) — 처리량·비용을 위한 선택으로, 발현량이 적은 유전자(예: GPCR)에는 puncta 계수를 덧붙여야 한다.
- 절편 응용에서 광자극 활성이 **단일시냅스 spinoparabrachial 연결 때문인지 확인되지 않았다**(향후 anterograde transsynaptic tracing 병용 제안).

## 관련 페이지
- [[essner-2026-brainstem-sensing-of-multiple-body]] — 같은 lab의 LPBN 대규모 이미징. 거기서 미완으로 남긴 "기능 집단 ↔ 분자 아형의 세포 단위 연결"을 본 파이프라인이 겨냥한다.
- [[wang-2026-multimodal-alignments-of-in]] — TRU-FACT(Schnitzer lab): 같은 문제(in vivo 활성 × 공간생물학 세포 단위 정합)의 경쟁 해법. 본 논문은 **특수 장비 없이** 통상 현미경으로 하는 보급형 설계가 차별점.
- [[concept-spatial-transcriptomics]] — EASI-FISH가 속한 방법군. 본 논문은 이를 기능 기록과 연결.
- [[concept-parabrachial-cgrp-alarm]] — PBN 분자 아형 hub(*Calca*). 본 논문은 spinorecipient 뉴런이 *Calca*·*Tacr1*보다 ***Syt10***으로 더 잘 정의됨을 보탠다.
- [[concept-interoception]] — PBN을 내수용감각 hub로 보는 틀. 본 논문의 응용 1은 그 입력 경로 중 spinal 축을 분자적으로 특정.
- [[zong-2022-large-scale-two-photon-calcium]] — 대규모 2-광자 칼슘 이미징(MINI2P). 본 파이프라인이 후속 분자 표지를 붙일 수 있는 전형적 입력 데이터.
