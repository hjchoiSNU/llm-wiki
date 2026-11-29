---
title: "섭식 중 brainstem LPBN의 다중 신체신호 감지 (Essner 2026, Neuron)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Neuron. (Andermann) Brainstem sensing of multiple body signals during food consumption.pdf"
authors: [Rachel A. Essner, Kiersten Ruda, Hannah J. Choh, Hakan Kucukdereli, Oren Amsalem, Julia Edelhaus, Gracesenia Chahyadinata, Sverre Grødem, Kristian K. Lensjø, Teresa E. Lever, Mark L. Andermann]
year: 2026
ingested_by: claude-opus5
journal: "Neuron 115, 1–19 (issue 2027-02-03; online 2026), doi:10.1016/j.neuron.2026.08.015 — BIDMC/Harvard, 교신 Mark L. Andermann. Essner·Ruda 공동 제1저자."
---

> [!takeaway] 연구 방향 관점의 핵심
> 한 번 핥아 먹는 행동이 **구강(pre-swallow) → 식도·위(post-ingestive) → 위 팽창(수십 분)**으로 이어지는 신체신호의 시간 사슬을 만들고, lateral parabrachial nucleus(LPBN)는 이를 **공간적으로 모인 서로 다른 뉴런 집단**으로 나눠 받는다. X-ray videofluoroscopy로 "음식이 언제 어디 있는가"를 뉴런 반응 시점에 맞춘 방법은 사용자 lab의 섭식 회로 기록(특히 consummatory·satiation 단계)에 바로 쓸 수 있는 설계다. 또 **insular cortex → LPBN 하향 입력이 post-ingestive·malaise 뉴런만 골라 구동**한다는 결과는 "예측된 내장 신호"라는 top-down 경로를 [[concept-need-motivation-pleasure-utility|NMPU]]의 Need·Utility 평가 회로에 넣을 근거가 된다. 또 하나의 시사점: 행동(달리기·핥기)을 함께 기록하지 않으면 brainstem 반응을 통증·내장 신호로 잘못 해석할 수 있다.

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

### 결과 2 — LPBN은 섭식에 "활성 파동"으로 반응한다: Early vs Late Ensure 뉴런
- Ensure 섭취는 기록된 뉴런의 **38%(1,352/3,602)**를 활성화했고, 시간 역학이 FOV마다 다양했다. 억제된 뉴런은 훨씬 적었다(**11%, 397/3,602**). 반응 역학은 한 세션 안의 시행 간에도, 연속된 날 사이에도 **같은 뉴런에서 일정**했고, 열량 밀도가 더 높은 음식으로 바꿔도 달라지지 않았다.
- 활성 뉴런을 반응 개시 시점으로 셋으로 나눴다: 개시 **<0.9 s**의 (1) 일시적(transient)·(2) 지속적(sustained) 반응 = **Early Ensure 뉴런**, 개시 **≥0.9 s** = **Late Ensure 뉴런**.
- **0.9 s라는 경계가 연하 시점이다.** X-ray에서 연하의 **76%가 0.9–1.9 s**에 몰렸다. 따라서 Early = 연하 이전(핥기 운동지령·맛·구강 기계감각), Late = 연하 이후(식도·위) 신호라는 해석이 나온다. 실제로 많은 Late Ensure 뉴런이 **첫 핥기 후 2–4초**에 활성화돼 위 진입 평균시각(~2.7 s)과 겹쳤다.
- 즉 **"음식이 지금 어디 있는가"가 LPBN 안에서 서로 다른 뉴런의 개시 시점으로 번역된다**는 것이 이 논문의 중심 주장이다.

### 결과 3 — Late Ensure 뉴런이 post-ingestive 신호(위 신장·malaise·포만 호르몬)를 받는다
- **LiCl(0.2 M, 14 mL/kg i.p.)**: 주사 후 3–5분 안에 **28%(1,235/4,447)**가 강하게 활성화돼 **최소 25분** 지속됐고, **18%(790/4,447)**는 억제됐다. 등장성 식염수에서는 같은 반응이 없었다. **Late Ensure 뉴런이 Early Ensure 뉴런보다 LiCl에 더 강하게, 더 자주 반응**했다.
- **위 풍선 팽창(0.45 mL, 거의 찬 위 부피)**: 깨어 있는 날 다음 날 isoflurane 마취 하에 측정해 **위 신장만 통증·각성과 분리**했다. 지속 반응이 다수, 일시 반응이 소수였다. 같은 뉴런을 두 날에 걸쳐 추적한 결과 — 위 신장에 반응한 뉴런은 LiCl 반응도 평균적으로 컸고, **LiCl 활성군의 51.9%가 위 신장 구동**인 반면 비-LiCl군은 **15.2%**였다. 또 **위 신장 + Ensure 양쪽에 반응한 집단의 53.6%가 Late**인 반면 Ensure에만 반응한 집단은 **23.2%**였다. ⚠️ 다만 **위 신장 반응의 평균 크기 자체는** Early·Late·비-Ensure 집단 간에 **차이가 없었다**(비율은 다르지만 강도는 아님).
- **CCK·amylin(각 10 μg/kg i.p.)**: 분 단위의 증가 또는 감소를 많은 뉴런에서 일으켰다. 여기서도 **CCK+Ensure 양쪽 구동 집단에 Late Ensure가 과대표**됐지만 평균 CCK 반응 크기는 집단 간 차이가 없었다. **LiCl 활성군과 CCK 활성군은 25%만 겹쳤다** — post-ingestive 신호 안에서도 포만과 malaise가 완전히 같은 뉴런은 아니다.
- 저자 해석: Late Ensure 뉴런의 구동원은 **위 신장·CCK를 함께 나르는 미주 경로**([[concept-vagal-afferent-neurons]])이고, **섭식에는 반응하지 않으면서 LiCl에만 강하게 반응하는 뉴런**은 [[concept-area-postrema|AP]]→LPBN 경로를 통한 **malaise 전용** 집단일 수 있다(이 뉴런들이 FOV의 전방에 몰려 있는 것이 전방 LPBN에 AP 축삭 밀도가 높다는 해부와 맞는다).

### 결과 4 — 가장 실용적인 경고: "통증 반응"의 상당 부분이 달리기였다
- 꼬리 전기자극(2 × 5 ms, 0.3 mA)은 많은 LPBN 뉴런을 1초 미만~약 5초간 활성화했지만, **동시에 달리기와 동공 확장도 일으켰다**.
- 자극과 무관한 **자발 달리기 발작**(시행 간 구간에서 1 cm/s 이상 1초)에 반응한 뉴런이 **꼬리 자극 반응 뉴런과 강하게 일치**했다. 달리기를 하나의 "자극"으로 포함시키자 **적어도 하나의 자극에 반응한 뉴런 비율이 60% → 91%**(1,190/1,966 → 1,800/1,966)로 뛰었다.
- **행동변수 GLM**(달리기 속도·핥기 빈도·동공 크기·동공 변화)에서 예측자를 하나씩만 넣어 비교하니, 전체 뉴런의 활동을 가장 잘 설명하는 변수는 **달리기 60%(1,171/1,966)**, 핥기 **26%(516/1,966)**, 동공 크기 10%, 동공 변화 5%였다. Ensure 활성 집단 안에서는 **핥기 51%(483/945)**, 달리기 **37%(357/945, 대부분 Early Transient)**.
- "마른 핥기(dry licking)" 구간만으로 따로 학습시킨 모델에서도 **섭식 관련 뉴런의 약 절반**이 핥기만으로 잘 설명됐다 — 이 뉴런들은 섭취가 아니라 **핥기의 감각운동 측면**에 반응한다는 뜻이다.
- 예상 밖으로 **Ensure에 억제된 뉴런의 67%(148/221)**는 핥기(9.5%, 21/221)가 아니라 **달리기**로 가장 잘 설명됐다 — 섭취 자체가 아니라 자세·호흡·심박 같은 동반 변화일 가능성.
- 저자들의 명시적 경고: **달리기를 기록하지 않았다면 이 뉴런들을 "통증·놀람 부호화"로 결론지었을 것**이다. 달리기 연동 LPBN 활동은 러닝휠 발디딤 같은 무해 촉각을 나르는 spinoparabrachial 입력에서 올 수 있다([[singh-alvarado-2026-easi-pass-an-accessible-pipeline]]에서 같은 lab이 분자 수준으로 다룬 그 경로다).

### 결과 5 — 기능 집단은 공간적으로 모여 있지만, 분자 아형과 1:1이 아니다
- **FOV 안에서**: Early Ensure 뉴런은 Late Ensure 뉴런보다 **더 후방·외측**에 있었다. 100 μm 미만 척도에서 Late가 Early와 분리돼 모이는 경향이 **9마리 중 6마리**에서 유의했다. **LiCl·위 신장 활성 뉴런은 전방**에서 Late Ensure 뉴런 근처에 몰렸고(각각 9/9, 7/7 마리에서 유의), **달리기 연동 뉴런은 더 후방**에 몰렸다(8/9 마리).
- **쥐를 합쳐 Allen Brain Atlas 좌표로 옮겨도** 군집이 유지됐다 — Late Ensure는 Early보다 **전방(약간 내측)**, LiCl 활성 뉴런의 hotspot도 같은 **전방-내측** 영역.
- **분자 아형과의 대조**(기존 LPBN MERFISH를 같은 ABA 좌표로 정렬, [[concept-spatial-transcriptomics]]): *Calca*·*Pdyn* 발현 밀도로 FOV 안에 "*Calca* 구역"과 "*Pdyn* 구역"의 경계를 그었다(각각 PBNel·PBNdl에 대응 추정). 그 경계를 기능 지도에 적용하니 **Late Ensure와 LiCl 활성 뉴런이 *Pdyn* 구역에 오히려 약간 더 많았다** — LiCl Fos가 주로 PBNel(=*Calca* 밀집)에 나온다는 **기존 Fos 연구와 반대 방향**이다. 저자 해석: 이 연구는 **큰 식사 직후** LiCl을 줬기 때문에 LiCl의 위 배출 지연 효과가 위 신장 신호를 과장했고, 위 신장 구동 뉴런은 *Pdyn* 발현이 많다. 한 FOV에서 *Calca*⁺ 뉴런을 BFP로 직접 표지해 **LiCl 활성 뉴런 다수가 *Calca*와 겹치지 않음**을 in vivo로 확인했다. 다만 전체적으로 기능 집단은 두 구역에 **걸쳐** 분포했다.
- **CGRP 집단 photometry**: *Calca*-Cre 뉴런의 집단 평균 신호는 Ensure(빠른 개시)·LiCl·꼬리 자극·자발 달리기 **전부에** 증가했다 — 같은 영역의 단일 뉴런들보다 **훨씬 넓은 튜닝**. 즉 **벌크 신호는 세포 단위 분업을 지운다**.
- 결론: **LPBN 기능 집단은 분자 아형과 일대일로 대응하지 않는다**. 각 분자 집단이 여러 기능 아형을 품고 있을 가능성이 크고(최근 연구도 *Calca* 뉴런이 섭취형·malaise형 둘로 나뉜다고 보고), 이를 풀려면 **같은 뉴런에서 활성과 분자 정체를 동시에 읽는 방법**이 필요하다([[singh-alvarado-2026-easi-pass-an-accessible-pipeline]]·[[zhao-2026-multimodal-imaging-of-gene-expression]] 계열).

### 결과 6 — 수십 분 규모의 느린 활성 변화는 빠른 반응과 별개의 축이다
- 30회 Ensure 시행 뒤 30분 자유섭식으로 포만시키고, **자극도 행동도 없는 조용한 구간만**(각 시행 간 구간의 마지막 10초, 섭식 전·중·후의 정지 구간) 이어 붙여 느린 변화를 봤다.
- 많은 뉴런이 **점진적 증가 또는 감소**를 보였고, 이 변화의 크기와 방향이 **연속 이틀에 걸쳐 재현**됐다(양일에 모두 잡힌 뉴런의 **52%, 1,505/2,897**가 같은 방향으로 유의한 변화). → 이미지 드리프트 같은 기술적 가짜가 아니다. 세션 동안 **동공 기반 각성은 변하지 않았다**.
- ⚠️ **그런데 느린 변화는 Early/Late 소속과 무관했다**(두 집단 간 평균 차이 없음). 즉 **초 단위 섭취 부호화와 수십 분 단위 상태 부호화를 담당하는 뉴런 패턴이 서로 다르다**.
- **식사 중 급성 반응은 오히려 안정적이다**: 한 세션 안에서 섭식 유발 반응이 이틀 모두 일관되게 변한 뉴런은 **4.1%(26/634, 8마리)**뿐이었다. 다만 **포만 후(2–3 mL 섭취)에는** 대부분의 Ensure 활성 뉴런이 **완만히 감소**했고 그 감소는 Early보다 **Late에서 약간 더 뚜렷**했다(포만 상태에서 핥기 지속시간 자체가 짧아진 점도 함께 작용).
- 저자 해석: 느린 변화는 누적 섭취량·위 부피를 추적할 수 있고, 같은 lab이 InsCtx에서 본 "허기→포만 전이를 반영하는 지속 활성"([[livneh-2020-estimation-of-current-and-future]])의 **뇌간 쪽 대응물**일 수 있다. ⚠️ 단, 식사 중·후에는 **체액 균형과 체온**도 함께 변하므로 느린 변화가 포만만 추적한다고 단정할 수 없다.

### 결과 7 — InsCtx → LPBN 하향 입력은 post-ingestive·malaise 뉴런만 골라 구동한다
- InsCtx 전역에 ChrimsonR을 발현시키고 **GRIN 렌즈를 통해 LPBN 안의 InsCtx 축삭만 광자극**하면서 동시에 2-광자 이미징했다(5마리).
- 자극은 **뚜렷한 행동 효과 없이** LPBN 뉴런을 강하고 일관되게 활성화했다 — InsCtx 입력만으로 LPBN을 구동하기에 충분하다. 그런데 광범위한 발현·축삭 분포에도 불구하고 **구동된 뉴런은 29.8%(481/1,614)뿐**이었다.
- **구동된 뉴런이 누구인가가 핵심이다**: InsCtx 구동 뉴런은 LiCl 반응이 평균적으로 더 컸고, **InsCtx와 LiCl 양쪽에 구동되는 뉴런은 위 신장 반응도 더 강했다**. Ensure 활성 집단 안에서도 **InsCtx 구동 + Ensure 활성 집단의 65.2%가 Late**인 반면 Ensure에만 반응한 집단은 **15.1%**였다. ⚠️ 반응 **크기**의 집단 간 차이는 유의하지 않았다(Early–Late p = 0.16) — 유의한 것은 **구성비**다.
- photometry에서 InsCtx^LPBN 자극은 **5/5 *Calca*-Cre 마우스에서 CGRP 뉴런을 활성화**했다 → CGRP 뉴런은 "InsCtx·LiCl·위 신장 구동" 집단의 **부분집합**으로 보인다([[concept-parabrachial-cgrp-alarm]]).
- 저자 가설: InsCtx는 몸의 항상성 이탈을 **예고하는 환경 단서**에 반응하므로, InsCtx→LPBN은 **예상되는 내장 변화를 미리 모사(simulate)하고 하류 반응을 준비시키는** 경로일 수 있다. 구체적으로 **LiCl과 짝지어진 맛에 다시 노출될 때 InsCtx^LPBN 축삭이 LiCl 활성 LPBN 뉴런을 구동해 malaise를 모사하고 회피를 끌어낸다**는, [[concept-conditioned-taste-aversion]]의 회로 모델을 제시한다(InsCtx·LPBN 둘 다 CTA에 필요하다는 기존 결과와 맞물린다).

### 한계·주의
- **X-ray와 칼슘 이미징은 별개 실험이다.** 통과 시간(4마리)과 뉴런 반응(9마리)을 각각 따로 재고 **평균값끼리 맞춰 본** 것이지, 같은 시행에서 "이 볼루스가 위에 들어간 순간 이 뉴런이 켜졌다"를 보인 것이 아니다. 저자들도 두 기법의 결합을 향후 과제로 남겼다. → **Early/Late의 생리적 귀속은 시간 정렬에 근거한 가설**이다.
- **Ensure(혼합 영양 액체) 하나만 썼다.** 지방·탄수화물·단백질을 분리해 post-ingestive **영양소 감지**를 본 실험이 없다. 십이지장 도달 시각(~10초)에 맞는 개시 시점을 가진 뉴런도 **관찰되지 않았다**(시행 간 배출 시점 변동 또는 예상 반응 때문일 수 있음).
- **마취 하 위 팽창**은 통증·각성과 분리하는 장점이 있지만, 깨어 있을 때의 위 신장 반응과 같다는 보장이 없다.
- **느린 활성 변화가 포만만 추적한다고 할 수 없다** — 체액 균형·체온 변화가 같은 시간대에 섞인다. 각성(동공)이 변하지 않았다는 통제만 있다.
- **기능 집단의 분자 정체는 미결**이다. MERFISH 정렬은 **좌표 수준의 추정**이고 *Calca*/*Pdyn* 구역 안에도 다른 세포형이 섞여 있다. 세포 단위 대응은 활성–전사체 동시 측정이 필요하다.
- **기법 자체의 비용**: 경사 삽입 1-mm GRIN 렌즈는 넓은 FOV를 주지만 **수술 성공률이 약 30%**로 처리량이 낮다.
- **좌반구만, 그리고 좌우 비대칭 문제.** 모든 실험을 **왼쪽 반구**에서 했다. InsCtx의 좌우 비대칭은 마우스와 사람 모두에서 보고돼 있어 **오른쪽 InsCtx→LPBN 입력에서는 결과가 다를 수 있고**, LPBN 자체의 좌우 분업 여부는 불분명하다. (위키 안의 대조군: [[grove-2025-lateralized-pathway-associating-nutrients]]는 섭식 회로의 **좌우 분리를 핵심 결과로** 보고한다 — 같은 섭식 축에서 한쪽은 편측성을 통제하지 못한 한계로, 다른 쪽은 발견으로 나온다.)
- **CGRP photometry의 넓은 튜닝은 "CGRP 뉴런이 전부에 반응한다"는 뜻이 아니다** — 집단 평균이 기능적으로 다른 부분집합들을 합산한 결과일 가능성을 저자들이 명시한다.

### 원문 PDF의 사용자 주석
raw PDF(Xodo로 주석)에 사용자가 직접 단 메모 5개가 텍스트로 남아 있다. 모두 **같은 공백 하나**를 겨눈다 — *영양소 감지가 빠졌다*.
- Discussion 머리: "gut x-ray result timing 을 2p result 과 직접 연결 안 했다."
- Fig 7 아래: "Ensure 말고, fat, carbohydrate 등 다양한 / post ingestive nutrition sensning??? 은 왜 안 연구? / nutrients 왜 안 함?"
- Discussion 말미: "nutriton signal 왜 안 함??"
- 분자 정체 미결 대목 옆: "CARMA 필요" → 활성–전사체 동시 측정 요구. 위키에 이미 그 계열이 있다([[singh-alvarado-2026-easi-pass-an-accessible-pipeline]]·[[zhao-2026-multimodal-imaging-of-gene-expression]]).

## 관련 페이지
- [[concept-parabrachial-cgrp-alarm]] — LPBN CGRP 일반경보 hub. 본 논문은 CGRP 아형을 넘어 LPBN 전체를 세포 단위로 넓게 기록.
- [[concept-interoception]] · [[concept-metabolic-interoception]] — LPBN은 내수용감각 통합 hub.
- [[concept-vagal-afferent-neurons]] · [[concept-area-postrema]] — 위 신장·malaise 신호가 LPBN에 올라오는 상류 경로.
- [[livneh-2020-estimation-of-current-and-future]] — insular cortex의 현재·예상 생리상태 부호화. 본 논문의 InsCtx→LPBN 하향 입력 해석의 바탕.
- [[concept-conditioned-taste-aversion]] — InsCtx·LPBN이 모두 필요한 학습. 본 논문이 제시하는 InsCtx→LPBN malaise 뉴런 구동 가설과 연결.
- [[concept-spatial-transcriptomics]] — MERFISH 좌표 정렬로 기능 집단과 분자 아형을 비교.
- [[singh-alvarado-2026-easi-pass-an-accessible-pipeline]] · [[zhao-2026-multimodal-imaging-of-gene-expression]] — 같은 미결 문제(기능 집단 ↔ 분자 정체)를 푸는 활성–전사체 동시 측정. 사용자 주석의 "CARMA 필요"가 가리키는 방향.
- [[grove-2025-lateralized-pathway-associating-nutrients]] — 섭식 회로의 좌우 비대칭. 본 논문은 좌반구만 기록해 이를 한계로 남겼다.
