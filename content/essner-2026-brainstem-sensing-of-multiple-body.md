---
title: "섭식 중 brainstem LPBN의 다중 신체신호 감지 (Essner 2026, Neuron)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Neuron. (Andermann) Brainstem sensing of multiple body signals during food consumption.pdf"
authors: [Rachel A. Essner, Kiersten Ruda, Hannah J. Choh, Hakan Kucukdereli, Oren Amsalem, Julia Edelhaus, Gracesenia Chahyadinata, Sverre Grødem, Kristian K. Lensjø, Teresa E. Lever, Mark L. Andermann]
year: 2026
status: in-progress
journal: "Neuron 115, 1–19 (issue 2027-02-03; online 2026), doi:10.1016/j.neuron.2026.08.015 — BIDMC/Harvard, 교신 Mark L. Andermann. Essner·Ruda 공동 제1저자."
---

> [!takeaway] 연구 방향 관점의 핵심
> 한 번 핥아 먹는 행동이 **구강(pre-swallow) → 식도·위(post-ingestive) → 위 팽창(수십 분)**으로 이어지는 신체신호의 시간 사슬을 만들고, lateral parabrachial nucleus(LPBN)는 이를 **공간적으로 모인 서로 다른 뉴런 집단**으로 나눠 받는다. X-ray videofluoroscopy로 "음식이 언제 어디 있는가"를 뉴런 반응 시점에 맞춘 방법은 사용자 lab의 섭식 회로 기록(특히 consummatory·satiation 단계)에 바로 쓸 수 있는 설계다. 또 **insular cortex → LPBN 하향 입력이 post-ingestive·malaise 뉴런만 골라 구동**한다는 결과는 "예측된 내장 신호"라는 top-down 경로를 [[concept-need-motivation-pleasure-utility|NMPU]]의 Need·Utility 평가 회로에 넣을 근거가 된다. 또 하나의 시사점: 행동(달리기·핥기)을 함께 기록하지 않으면 brainstem 반응을 통증·내장 신호로 잘못 해석할 수 있다.

> [!warning] 작성 중
> 결과 절(Early/Late 뉴런, 공간 배치, InsCtx 입력)이 아직 비어 있습니다. 마지막 저장 지점: `### 방법`.

# 섭식 중 brainstem LPBN의 다중 신체신호 감지 (Essner 2026)

## 한 줄 요약
마우스 LPBN 뉴런 수백 개를 기울인 1-mm GRIN 렌즈로 여러 날 2-광자 칼슘 이미징한 결과, 섭식(Ensure 핥기)은 LPBN 전체에 수 초짜리 활성 파동을 일으키며 그 시점이 X-ray videofluoroscopy로 잰 **음식의 상부 위장관 통과 시간**과 맞고, 구강 신호·위 팽창·visceral malaise(LiCl)·각성·달리기를 부호화하는 뉴런 집단은 **서로 대체로 겹치지 않고 공간적으로 모여 있으며**, insular cortex(InsCtx) 입력은 그중 **post-ingestive·malaise 집단만** 선택적으로 활성화한다. (Neuron 2026, Andermann lab)

## 핵심 내용

### 배경·문제
- LPBN은 식욕·체온·체액·호흡·통증·가려움 신호가 모이는 [[concept-interoception|내수용감각]] hub이고, 기존 연구는 주로 분자 아형(CGRP/*Calca*, *Pdyn*, *Satb2* 등) 하나를 골라 드물게 기록했다([[concept-parabrachial-cgrp-alarm]], [[campos-2018-encoding-of-danger-by-parabrachial]]).
- 섭식 중 신체신호는 (1) 위장관 속 음식 이동의 실제 시간이 잘 알려지지 않았고, (2) 각성 증가·운동 감소 같은 동반 변화와 섞이며, (3) 포만·malaise 같은 상태는 되돌릴 수 없어 한 세션에서 반복 제시가 안 된다. 저자들은 이 세 문제를 함께 다루는 플랫폼을 목표로 했다.

### 방법
- **X-ray videofluoroscopy**(head-fixed, 깨어 있는 마우스): Ensure + 조영제 iohexol 20 μL를 20초마다 제공하고 DeepLabCut으로 볼루스 이동을 추적.
- **만성 2-광자 칼슘 이미징**: 모든 LPBN 뉴런에 soma 국한 Ribo-GCaMP8s 발현, LPBN 바로 위에 **1-mm GRIN 렌즈를 비스듬히** 삽입해 넓은 시야(평균 825 × 530 μm) 확보. 9마리에서 약 3,600개 뉴런(기록당 ~400개)을 여러 날 같은 세포로 추적. Allen Mouse Brain CCF에 3D 정렬.
- 같은 뉴런에서 Ensure 섭취, i.p. LiCl(malaise), CCK·amylin(포만 호르몬), 꼬리 전기자극, 자발 달리기, pupil(각성)을 측정하고, 다음 날 **마취 상태에서 위 풍선 팽창(0.45 mL)**으로 위 신장 반응을 따로 측정.
- 행동변수(달리기·핥기·pupil 크기·pupil 변화) **GLM**으로 뉴런별 설명력 분해. 기존 LPBN **MERFISH** 데이터셋을 같은 좌표계에 정렬([[concept-spatial-transcriptomics]]). InsCtx에 ChrimsonR 발현 후 GRIN 렌즈로 LPBN 내 InsCtx 축삭 광자극 + 동시 이미징. CGRP(*Calca*-Cre) 뉴런 fiber photometry.


### 결과 1 — 위장관 통과 시간: 초 단위로 입 → 위, 분 단위로 위 팽창
- **입 → 위는 약 2.7초.** 핥기 시작 후 Ensure는 목 뒤 vallecular space에 평균 **1.52 ± 0.32 s** 동안 모였다가 첫 연하(swallow)가 일어나고(한 시행당 평균 ~4회 연하), 식도 통과에 **1.15 ± 0.11 s**가 걸려, 핥기 시작부터 위 진입까지 총 **2.68 ± 0.30 s**였다(4마리). 이 값은 액체 음식의 점도에 의존하지 않았고 같은 쥐의 기록일 간·쥐 간에도 대체로 일정했다.
- **위 → 십이지장은 빠르면 5초.** 조영제가 아직 위에 쌓이지 않은 초기 시행에서는 볼루스가 위에 들어간 지 **5초 만에** 십이지장으로 배출되는 장면이 보였다(매 시행마다 일어나지는 않음). 즉 **섭취 시작 후 9–11초면** 액체 음식이 영양소를 감지하는 십이지장에 도달할 수 있다. 일부 시행에서는 음식이 forestomach로 일시 저장되기도 했다.
- **분 단위로는 위가 크게 늘어난다.** 30분 세션(Ensure+iohexol 약 1–1.5 mL 섭취) 동안 위 면적이 최대 **4.9배**까지 확장됐다. → 섭식 한 번이 *초 단위 구강 신호 → 초 단위 post-ingestive 신호 → 수십 분짜리 위 팽창*이라는 시간 사슬을 만든다.
## 관련 페이지
- [[concept-parabrachial-cgrp-alarm]] — LPBN CGRP 일반경보 hub. 본 논문은 CGRP 아형을 넘어 LPBN 전체를 세포 단위로 넓게 기록.
- [[concept-interoception]] · [[concept-metabolic-interoception]] — LPBN은 내수용감각 통합 hub.
- [[concept-vagal-afferent-neurons]] · [[concept-area-postrema]] — 위 신장·malaise 신호가 LPBN에 올라오는 상류 경로.
- [[livneh-2020-estimation-of-current-and-future]] — insular cortex의 현재·예상 생리상태 부호화. 본 논문의 InsCtx→LPBN 하향 입력 해석의 바탕.
- [[concept-conditioned-taste-aversion]] — InsCtx·LPBN이 모두 필요한 학습. 본 논문이 제시하는 InsCtx→LPBN malaise 뉴런 구동 가설과 연결.
- [[concept-spatial-transcriptomics]] — MERFISH 좌표 정렬로 기능 집단과 분자 아형을 비교.
