---
title: "CeA PKC-δ 뉴런의 일시적·지속적 앙상블이 섭식 행동을 따로 부호화한다 (Schmit 2026, Nat Commun)"
type: paper
created: 2026-12-17
updated: 2026-12-17
source: "raw/2026 Nature Communications. Transient and persistent ensemble encoding of eating behaviors by central amygdala PKC-δ neurons in female mice.pdf"
authors: [Schmit MB, Miscevic M, Contreras M, Johnson C, Vu H, Nigam A, Schnapp WI, Rivera M, Ozturk G, Vo K, Hasneen T, Fang C, Cai H]
year: 2026
journal: Nature Communications (Article in Press)
doi: 10.1038/s41467-026-80279-0
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **"억제 허브"로만 알려진 [[cai-2014-central-amygdala-pkc-delta-neurons|CeA PKC-δ⁺]] 안에 동역학이 다른 두 앙상블이 있다.** 수 초짜리 **일시적(transient) 활성**은 음식 *접근* 때 나타나며 한 번의 섭식 bout에서 정상량을 먹는 데 **필요**하고, 수 분 이상 가는 **지속적(persistent) 활성**은 CCK·재급식 후 포만을 부호화한다. 두 집단의 겹침은 우연 수준이다.
> 같은 유전 표지 세포라도 **bulk 조작 결과만으로 기능을 단정하면 안 된다**는 방법론적 경고. 최형진 랩의 [[overview-cea-glp1r-food-safety-alarm|CeA food-safety-alarm]] 모델과 miniscope 계획([[proposal-habitual-overeating-dls-miniscope]])에 "같은 세포형 안의 시간척도별 앙상블"이라는 축을 더해야 한다.
> 질환 모델에서 두 동역학이 **반대로** 움직인다: ABA(거식 모델)에서는 지속↑·일시↓, Magel2-null(PWS 모델)에서는 지속↓·일시↑.

# CeA PKC-δ 뉴런의 일시적·지속적 앙상블이 섭식 행동을 따로 부호화한다 (Schmit 2026)

## 한 줄 요약
암컷 마우스 CeA PKC-δ⁺ 뉴런을 단일세포 microendoscope calcium imaging으로 기록해, 음식 접근 시의 일시적 활성(약 30–40% 뉴런, 섭식 bout당 섭취량에 필요)과 CCK·포만 시의 지속적 활성(약 34%, 섭식 억제)이 사실상 분리된 두 앙상블임을 보이고, 두 동역학이 ABA와 Magel2-null 모델에서 질환 표현형과 맞게 반대로 바뀜을 보고 (Nat Commun 2026, Cai lab, Univ. Arizona).

## 핵심 내용

**Background.** [[cai-2014-central-amygdala-pkc-delta-neurons|Cai 2014]] 이래 CeA^PKC-δ는 "활성화되면 섭식을 억제하는" 세포군으로 정립됐다. 그러나 근거는 ① c-Fos 매핑(시간해상도 거침), ② 전체 집단 bulk optogenetic 조작, ③ 세션 총 섭취량(행동 특이성 거침)에 의존했다. 결정적으로 c-Fos 상 **CCK에 활성화되는 세포는 전체의 ~20%뿐**이어서, 나머지 PKC-δ 뉴런이 같은 역할을 하는지는 미지였다. 자연스러운 섭식 중 이 뉴런들의 활동 동역학은 기록된 적이 없었다.

**Method.**
- PKC-δ-Cre 암컷 C57BL/6 마우스(거식증이 여성에 압도적으로 많다는 이유로 암컷 사용). CeA에 AAV5-Ef1a-DIO-GCaMP6s 일측 주입 + GRIN lens 식립 → **miniaturized microendoscope calcium imaging**.
- 행동은 frame-by-frame 수동 주석. **food approach** = 코가 음식 ~0.5 cm 이내 접근(목 뻗기·짧은 멈춤 동반), 직전 5초 내 다른 접근·섭식이 있으면 제외, 0.25초 미만 제외.
- **closed-loop optogenetics**: nose-poke에 고정한 pellet + IR beam break → Arduino → 593 nm laser. 접근(beam break) 때만 eNpHR3.0으로 양측 silencing, beam을 1초 이상 벗어나야 소등. 별도로 ChR2 활성화, 그리고 "섭식 시작 후" 조건도 시험.
- 포만 조건: CCK 5 μg/kg IP(전날 saline 대조), 18시간 절식 후 75분 refeeding, Ensure 1.5시간 섭취.
- 질환 모델: **ABA**(시간제한 급식 + running wheel, 체중 20% 감소까지), **Magel2-null**(PWS/Schaaf-Yang 모델).

**Results — 일시적 활성(transient, 음식 접근).**
- 접근·섭식 때 뚜렷한 일시적 활성. rearing·grooming에서는 없거나 약함 → 행동 특이적.
- 활성 **개시는 섭식이 아니라 접근 개시에 정렬**된다. 섭식으로 이어지지 않는 접근에서도 나타나고, 대개 bout가 끝나기 전에 역치 아래로 떨어진다. 활성 지속시간과 섭식 bout 길이 사이에 상관 없음 → **consummatory 단계는 이 활성에 불필요**.
- 접근은 대부분 수 초 미만(평균 1.07 ± 0.11초, 112 approaches/6마리). 접근 후 1.5초 − 전 1.5초로 반응 정량.
- **40%가 Approach^on**, 57% 무반응, 3% Approach^off (347 뉴런/6마리). Approach^on 뉴런은 평균적으로 접근의 **66%**에 반응.
- 활성의 **지속시간**은 접근 지속시간과 상관(ρ=0.66)하지만 **진폭**은 무관(ρ=−0.09).
- 섭식으로 이어지는 접근에서의 활성이 그렇지 않은 접근보다 유의하게 큼.

**Results — 일시적 활성은 "음식 접근"에 특이적이며 감각만으로는 안 난다.**
- 친숙한 비음식 물체 접근보다 음식 접근에서 유의하게 큼.
- **시각만**(유리병 속 pellet): 활성 없음. **후각만**(구멍 뚫린 용기): 뚜렷한 증가 없음. **시각+후각**(연필꽂이 아래 pellet, 접근 불가): 활성 없음 — 상호작용 시간은 늘었는데도.
- → 맛·후섭취 피드백·시각·후각 어느 것도 충분조건이 아니며, **"접근 후 실제로 먹을 수 있는" 상황**에서 나오는 행동 지향적 신호로 해석.

**Results — 일시적 활성은 bout당 정상 섭취량에 필요(예상과 반대).**
- 접근 시점 한정 silencing → 60분 세션에서 **접근 횟수 증가**(bulk 지속 silencing이 bout 수를 늘린 과거 결과와 유사), **총 섭취량은 불변**.
- 그러나 **섭식 bout당 섭취량은 유의하게 감소**. 총 접근시간은 늘었지만 접근 1회 길이는 불변.
- 섭식 거부로의 편향은 아님: 섭식으로 이어진 접근과 이어지지 않은 접근이 비슷하게 늘고 비율은 불변.
- **섭식 시작 이후** silencing은 bout 지표에 영향 없음 → 소비 단계에는 관여하지 않음.
- closed-loop **활성화**(ChR2)도 bout당 섭취량과 접근 길이를 작지만 유의하게 **감소**시킴 → 단순 on/off가 아니라 **활동 패턴 자체**가 중요하다는 해석(저자들도 bulk 조작의 한계로 명시).

**Results — 지속적 활성(persistent, 포만).**
- CCK IP 주입 시 거의 즉시 활성화되어 수 분간 지속(주입 후 4분 vs 전 2분 비교에서 유의). 음식도 동반 행동도 없는 상태에서 발생.
- 절식 후 refeeding: **45분 시점부터 유의 증가, 30분 이상 지속**. 75분 시점 지속 활성 수준이 섭취량과 선형 상관. Ensure 섭취 후에도 유의하게 더 활동적.
- **34%가 CCK^on**, 4% CCK^off, 62% 무반응(296 뉴런/5마리) — c-Fos 결과와 부합.

**Results — 두 동역학은 사실상 별개 앙상블.**
- 같은 동물·같은 뉴런에서 saline일 때 Approach^on 30%, CCK일 때 CCK^on 34%. **둘 다인 세포는 전체의 10%**로, 우연 기대치 10.4%와 다르지 않음(χ²=0.008, p=0.92).
- CCK 반응 크기와 접근 반응 크기 사이 **상관 없음**(ρ=0.028, p=0.62).
- 단, 히스토그램상 CCK 후에는 선택적 소집단만이 아니라 **전체 세포 활동이 전반적으로 상승**하는 경향도 관찰됨(역치 기반 분류의 한계로 저자가 명시).

**Results — 질환 모델에서 두 동역학이 반대 방향으로 변한다.**
- **ABA**: 음식 제시 후 지속 활성이 FRW(food restriction + wheel)보다 유의하게 크고 더 오래 감(15–30분, 30–45분 구간에서 유의). 지속 활성 세포 비율도 FRW 11% → ABA 20%. 반면 접근 시 **일시적 활성은 ABA에서 더 작음**. 두 동역학 사이에 약하지만 유의한 음의 상관. running wheel 없는 Fed/Fast 조건에서는 지속 활성이 나타나지 않음 → **wheel이 이 지속 활성 구동에 필요**.
- **Magel2-null(PWS/SYS 모델)**: CCK의 섭식억제 효과가 약화. 지속 활성은 여전히 있지만 **단일세포 수준 크기가 유의하게 작고**, CCK^on 비율도 대조군 34% → 12%. 반대로 **접근 시 일시적 활성은 증가**(Approach^on 30% → 69%). 여기서도 두 집단 겹침은 우연 수준(~8%), 상관 없음.

**Main claim.** 하나의 유전 표지(PKC-δ)·하나의 핵(CeA) 안에서도 **시간척도가 다른 기능적 앙상블이 공존**하며 섭식의 서로 다른 국면을 담당한다. 지속 활성 = 포만·섭식 억제(기존 모델 확인), 일시 활성 = 접근 국면에서 정상적인 한 끼를 성립시키는 데 필요(신규·예상 밖). 유전 표지로 라벨된 세포집단의 기능을 **bulk 조작 결과로부터 추론해온 관행 자체**를 재고해야 한다.

**한계·주의.**
- 암컷만 사용(거식증 역학을 이유로). 성차는 본 연구로 알 수 없음.
- 일시적 활성의 **상류 기전은 미해결**: 맛·후섭취·시각·후각은 배제됐지만 무엇이 그것을 만드는지는 모름.
- 정상 동물에서 **공복/포만 상태 간 일시적 활성 차이는 관찰되지 않음** — 민감도 한계일 수도, "먹을 수 있을 때의 섭식 의도"를 반영해 상태 독립적일 수도 있다고 저자가 양쪽 가능성을 남김.
- optogenetic 활성화의 해석 한계(CCK^on 세포까지 함께 활성화, 비자연적 고정 주파수). 저자는 **단일세포 해상도 조작**이 필요하다고 명시.
- CeA^PKC-δ의 분자적 하위분류(scRNA-seq)와 이 두 앙상블의 대응은 **미확인 과제**.
- 상류 [[concept-parabrachial-cgrp-alarm|LPB]] → NTS 축에서도 구강성·내장성 성분에 반응하는 비중복 두 집단이 보고된 바 있으나, 본 연구의 두 앙상블과의 관계는 미규명.

## 관련 페이지
- [[cai-2014-central-amygdala-pkc-delta-neurons]] — 같은 세포군의 원전(다중 anorexigenic 신호 수렴·섭식 억제). 본 논문은 그 "억제 허브" 상을 **일시/지속 두 앙상블로 분해**하고, c-Fos에서 보였던 "~20%만 CCK 반응"의 실체를 단일세포 수준에서 설명.
- [[douglass-2017-central-amygdala-circuits-modulate-food]] — PKC-δ를 억제해 섭식을 촉진하는 CeA^Htr2a 반대극. 본 논문은 **같은 PKC-δ 집단 내부에도** 섭식을 지지하는 성분이 있음을 보여 "두 극" 구도를 복잡하게 만든다.
- [[concept-central-amygdala-glp1r]] · [[overview-cea-glp1r-food-safety-alarm]] — CeA를 "먹으면 안 되는 신호"의 통합 허브로 보는 종합. 본 논문의 지속 활성은 이 모델과 정합, 일시 활성은 **추가 축**으로 편입 필요.
- [[duran-2026-the-central-amygdala-gates]] — Ex-4(GLP-1RA) hypophagia에 Prkcd^CeA가 필요함을 보인 기능적 후속. 본 논문의 앙상블 분해는 그 rescue가 왜 불완전한지에 대한 한 가지 가설(두 앙상블 동시 조작)을 제공.
- [[concept-cck]] — 본 논문의 지속 활성을 유발하는 포만 신호.
- [[concept-appetitive-consummatory-phases]] — appetitive(접근) vs consummatory(소비) 구분. 본 논문은 이 구분이 **같은 세포형 안에서 앙상블로 구현**됨을 보인 사례.
- [[concept-parabrachial-cgrp-alarm]] · [[campos-2016-parabrachial-cgrp-neurons-control-meal]] — CeA^PKC-δ의 상류 포만·경보 입력.
- [[concept-conditioned-taste-aversion]] — CeA가 처리하는 혐오학습 축(본 논문은 맛·후섭취 신호가 일시 활성에 불필요함을 보임).
- [[proposal-habitual-overeating-dls-miniscope]] — 사용자 랩의 miniscope 종단 기록 계획. 본 논문의 **동역학 기반 앙상블 분리 + closed-loop 행동잠금 조작** 설계는 직접 차용 가능한 템플릿.
- [[kim-2026-eating-disorder-treatment-clinical-guideline]] — 임상 거식증 치료 지침. ABA는 그 전임상 모델이며, 본 논문은 ABA에서 지속 활성 증강·일시 활성 감소라는 회로 표현형을 제시.
- [[concept-hypothalamic-obesity]] — PWS를 포함한 과식 표현형 맥락. 본 논문의 Magel2-null 결과는 **포만 신호 번역 실패**를 CeA 수준에서 보여준다.

