---
title: "Short separation regression improves statistical significance and better localizes the hemodynamic response obtained by near-infrared spectroscopy for tasks with differing autonomic responses (Yücel 2015)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2015 Neurophotonics. Short separation regression improves statistical significance and better localizes the hemodynamic response obtained by near-infrared spectroscopy for tasks....pdf"
authors: [Meryem A. Yücel, Juliette Selb, Christopher M. Aasted, Mike P. Petkov, Lino Becerra, David Borsook, David A. Boas]
year: 2015
journal: "Neurophotonics 2(3):035005 (Jul–Sep 2015; online 2015-09-11). DOI: 10.1117/1.NPh.2.3.035005"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **자율신경 반응의 방향은 과제마다 다르다.** finger tapping은 두피 HbO를 올렸고, 통증 전기자극은 두피 HbO를 **내렸다**(두부 혈관 수축). 그래서 short-separation(SS, 0.8 cm) 회귀가 없으면 통증 자극에 대한 감각운동피질 반응이 모든 채널에서 "비활성(HbO 감소)"으로 보였고, SS 회귀 뒤에야 국소화된 정상 HRF가 나타났다. 음식 cue·맛·냄새·식사도 자율신경을 움직이는 조작이므로 [[concept-fnirs|fNIRS]]에서 SS 없이 낸 "음식 cue 활성/비활성"은 부호부터 믿기 어렵다. 또 SS 없이 **유의성이 더 높게** 나온 경우(무해 자극)도 반응이 관심 영역 밖에 퍼져 있었다 — 유의성이 타당성을 뜻하지 않는다. HbR은 SS 회귀로 거의 바뀌지 않았다.

# Short separation regression improves statistical significance and better localizes the hemodynamic response obtained by near-infrared spectroscopy for tasks with differing autonomic responses

- **저널/연도**: Neurophotonics 2(3):035005, Jul–Sep 2015. 2015-05-06 접수, 2015-08-10 수락, 2015-09-11 온라인 게재.
- **소속**: MGH/HST Athinoula A. Martinos Center(Boas lab), Boston Children's Hospital Center for Pain and the Brain, Harvard Medical School Anesthesiology. 교신 Meryem A. Yücel. NIH P41-EB015896, R01-EB006385, R01-GM104986 지원. 이해상충: D.A.B.는 비침습 광학 뇌 모니터링 회사와 관련(MGH·Partners가 관리).

## 한 줄 요약
건강한 남성 11명이 왼손 finger tapping과 왼손 엄지 무해(innocuous, 통증 평정 3/10)·유해(noxious, 7/10) 전기자극을 받는 동안 감각운동·전두 영역 fNIRS(TechEn CW6, long 3 cm·SS 0.8 cm)를 쟀다. SS 회귀를 넣은 GLM(Gagnon 2011의 static estimator)과 넣지 않은 GLM을 비교했더니, finger tapping은 두 결과가 비슷했지만(SS 회귀 시 공간적으로 더 국소화), 전기자극은 SS 없이 전 채널 HbO 감소("비활성")였다가 SS 회귀 뒤 국소화된 양의 HRF가 나왔다. SS 회귀는 유해 자극의 유의성을 높이고, 무해 자극 반응의 공간 분산을 유의하게 줄였으며, 유해 vs 무해 HbO 차이를 더 유의하게(p = 0.008 vs 0.02) 만들었다.

## 핵심 내용

### 배경
- NIRS는 뇌와 표층(두피·두개골)을 함께 통과한 후방산란 빛을 잰다. 표층의 전신 생리 신호(심박, 호흡, Mayer wave 같은 저주파 진동, **과제 관련 전신 변화**)가 뇌 신호보다 클 수 있다.
- 저역 필터는 심박만 지운다. 0.2 Hz 이하 진동은 HRF와 겹친다. 대안으로 PCA, wavelet, adaptive average waveform subtraction, 비활성 영역 채널 빼기, 다층 모형 다중거리 측정, 혈압 같은 보조 기록, 그리고 **1 cm 미만 SS 검출기**가 있다.
- 자율신경 반응은 과제마다 크게 다르다. 같은 그룹이 앞서 통증 자극의 NIRS 반응을 보고했고(전두 영역 결과는 기출판), 이 논문은 감각운동 영역에서 SS 회귀가 해석을 얼마나 바꾸는지를 정량화했다.

### 방법
- **참가자**: 건강한 오른손잡이 남성 **11명**, 28 ± 5세. 신경 외상·정신과 병력자와 머리를 가만히 둘 수 없는 사람은 제외. MGH IRB 승인, Helsinki·IASP 지침.
- **장비**: TechEn CW6, **690·830 nm**. 광원 11개, long 검출기 16개, **SS 검출기 11개**. SD 거리 **long 약 3 cm, SS 0.8 cm**. 양반구 체성감각·운동 영역 일부와 전두피질을 덮음(AtlasViewer로 그린 Fig. 1). 초기 51채널.
- **자극 보정**: 본 실험 전 5 Hz 전기자극기(Neurometer CPT)로 왼손 엄지에 전류를 올려 주관적 통증 평정 **3/10(무해)과 7/10(유해)** 을 일으키는 개인별 전류를 정했다(최대 5 mA — 고찰).
- **과제**: (1) 왼손 finger tapping block(5 s on/25 s off × 12회, 총 6분). (2) 무해·유해 전기자극 무작위 순서, 각 5 s + 휴식 25 s, run 12.5분(각 12회). **습관화를 피하려고 전기자극 run의 처음 3분만** 분석.
- **전처리**: CW6 기준 고정 잡음 80 dB 미만 또는 포화 140 dB 초과 채널 제외(피험자별 51개 중 1–7개). OD → MBLL(partial pathlength factor 6, 두 파장). HOMER2로 움직임 탐지 후 **자극 −2–15 s 안에 움직임이 있는 시행은 제외.**
- **GLM**: HRF는 Gaussian 기저(SD 0.5 s, 간격 0.5 s, −2–20 s)로 모델링, **OLS**로 추정. SS 없는 분석은 표준 block-average 추정기, SS 있는 분석은 [[gagnon-2011-improved-recovery-of-the]]의 **static simultaneous estimator**(SS 회귀와 HRF를 동시에 추정). SS는 각 long 채널과 **상관이 가장 높은 SS 채널 하나**를 썼다. HOMER2(MATLAB).
- **심박**: SS 채널의 830 nm 신호에서 과제 0–10 s, 휴식 20–30 s를 block 평균해 계산.
- **통계**: 자극 후 4–10 s 평균 vs 기저선 −2–0 s의 paired t-test(p < 0.05). 무해 vs 유해 비교는 정점(5 s) 주변 **4–6 s**.
- **공간 분산(spatial dispersion)**: 반대측 반구 3 × 5 채널에서 4–10 s HRF 곡선하면적의 절댓값 A_ch로 가중한 중심(centroid)을 구하고, 중심에서 각 채널까지 거리의 A_ch 가중 RMS를 공간 분산으로 정의.

### 결과
- **반대측(오른쪽) 감각운동피질 집단 평균(n = 11)**:
  - finger tapping: SS 회귀 유무와 관계없이 HRF가 비슷했다. 다만 SS 회귀 없이 활성의 공간 범위가 더 넓었고, SS 회귀로 크기가 더 국소화됐다.
  - 무해·유해 전기자극: SS 회귀가 없으면 **모든 채널에서 HbO 감소("비활성")**. SS 회귀 뒤에야 잘 국소화된 전형적 양의 HRF("활성")가 나타났다.
- **SS 채널 자체의 반응(Fig. 3)**: finger tapping은 HbO·HbT **증가**, 전기자극은 **감소**였고, 음의 반응 앞뒤로 초기·후기 양의 정점이 있었다. 전기자극에서의 SS 변화는 모든 SS 채널에서 기저선 대비 유의했고(p < 0.05), finger tapping에서는 어느 SS 채널도 유의하지 않았다(p > 0.10).
- **t-map(HbO, 4–10 s)**: SS 회귀 시 유해 자극의 유의성이 더 높았다. finger tapping은 차이가 작았다. **무해 자극은 SS 없을 때 유의성이 더 높았지만, 반응이 퍼져 있고 대부분 해부학적으로 기대되는 관심 영역 밖**이었다.
- **공간 분산(Fig. 5)**: 무해 자극에서 SS 회귀 뒤 공간 분산이 유의하게 줄었다. 유해 자극은 감소 경향(유의 경계). 구체 수치는 그림에만 있다.
- **무해 vs 유해 구분**: HbO 반응(4–6 s)은 SS 회귀 시 유해 > 무해가 유의했고(**p = 0.008**), SS 없이는 유의성이 줄었다(**p = 0.02**). HbR 크기도 SS 회귀 시 유해 > 무해(**p = 0.002**), SS 없이도 거의 같았다(**p = 0.003**) → HbR은 SS 회귀의 영향을 거의 받지 않았다.
- **심박**: finger tapping 중 유의하게 증가(휴식 61.8 ± 2.2 → 과제 63.54 ± 2.05 BPM, p = 0.009). 전기자극에서는 유의 변화 없음(유해: 61.7 ± 2.8 → 60.7 ± 2.3, p = 0.15; 무해: 61.5 ± 2.7, p = 0.85). 유해 자극은 오히려 감소 경향.
- finger tapping t-map의 최고 t 채널이 4–6 s 창에서는 5–12 s 창보다 내측에 있었다(그림 미제시) → 가장 유의한 위치가 시간에 따라 이동한다. SS 회귀 없이는 보기 어렵다고 저자는 썼다.

### 저자 주장·해석
1. 과제마다 다른 자율신경 성분이 활성화되며, 이것이 두피 혈역학의 방향까지 바꾼다. SS 채널은 두피 반응과 뇌 반응을 구분하는 **필수(critical) 단계**다. 특히 통증처럼 자율신경을 자극하는 과제에서 그렇다.
2. 실험의 통증 자극(최대 5 mA)은 심박 감속 + 두부 혈관 수축을 보여 **orienting reflex**로 보인다. 고강도(예: Disbrow의 20.8 mA)는 심박을 올리는 defensive reflex를 낸다. 즉 같은 "통증"이라도 강도에 따라 자율신경 반응이 달라진다.
3. HbR이 SS 회귀로 거의 안 바뀌고 SS 채널에서도 작게 변한 것은 [[kirilina-2012-the-physiological-origin-of]]와 같은 관찰이다. 동맥·세동맥·정맥은 자율신경 지배를 받지만 HbR 변화가 주로 일어나는 세정맥·모세혈관은 그렇지 않다는 설명을 제시했다.

### 한계(위키 정리)
- 남성 11명, 단일 장비·배치. 전기자극은 run의 처음 3분만 분석해 자극당 시행 수가 적다(정확한 수는 본문에 없음; 3분 ÷ 30 s 주기 기준 약 6회 — 위키 계산).
- HRF는 OLS로 추정했고, 1수준 시간상관 처리는 기술되지 않았다. 통계는 피험자별 HRF의 집단 paired t-test이며 **다중비교 보정이 기술되지 않았다**(t = 2가 p ≈ 0.05로 표시된 t-map).
- 움직임이 있는 시행은 배제했다. 공간 분산의 유해 자극 결과는 경향 수준이다.
- 피부전도·혈압 같은 독립 자율신경 지표 없이 심박과 SS 신호 방향으로 자율신경 반응을 추론했다.
- **내부 불일치**: Fig. 7 캡션은 "Changes in HbO"라고 쓰지만 본문은 Fig. 7을 HbR 결과로 인용하고 색도 HbR(청색)이다. 이 페이지는 본문을 따랐다.

### 다른 위키 페이지와의 관계·충돌
- ⚠️ **SS 거리**: 0.8 cm는 [[yucel-2021-best-practices-for-fnirs]](최적 8 mm)·[[scholkmann-2022-systemic-physiology-augmented-functional]](~0.8 cm)·[[tachtsidis-2016-false-positives-and-false]](8.4 mm)와 맞는다. 선행 [[gagnon-2011-improved-recovery-of-the]]는 1 cm였고, 이 논문 서론은 SS를 "1 cm 미만"으로 정의한다.
- ⚠️ **움직임 시행 배제**: 이 논문은 −2–15 s 안에 움직임이 있는 시행을 버렸다. [[cooper-2012-a-systematic-comparison-of]]는 시행 배제가 보정 안 함보다 낫지 않았고(62%에서 MSE 증가), [[brigadoi-2014-motion-artifacts-in-functional]]도 약 40% 시행 손실을 지적한다. 다만 이 연구는 움직임이 심한 사람을 사전에 제외해 배제 비율이 낮았을 수 있다(배제 시행 수는 미보고).
- ⚠️ **OLS vs AR-IRLS**: HRF 추정이 OLS였다. [[barker-2013-autoregressive-model-based-algorithm]]·[[santosa-2018-the-nirs-brain-analyzir]]는 1수준 OLS의 위양성 부풀림을 경고한다. 이 논문의 핵심 비교는 집단 수준 paired t-test라 영향이 작을 수 있지만, 채널 t-map의 해석에는 주의가 필요하다(위키 해석).
- **HbO에 몰리는 혼입**: SS 회귀가 HbO를 크게 바꾸고 HbR은 거의 안 바꿨다. [[kirilina-2012-the-physiological-origin-of]](두피 아티팩트는 HbO에만), [[tachtsidis-2016-false-positives-and-false]]와 같은 방향이다.
- **과제에 따라 혼입 방향이 반대**: 두피 HbO가 과제에 따라 올라가거나(finger tapping) 내려간다(통증). [[kirilina-2012-the-physiological-origin-of]]는 인지 과제에서 이마 두피 정맥 성분이 **감소**했다. 따라서 "HbO↑·HbR↓ 반대 방향이면 진짜"라는 방향 규칙([[tachtsidis-2016-false-positives-and-false]])만으로는 부족하고, 두피 HbO 감소가 뇌 HbO 증가를 가려 **위음성**을 만드는 경우도 고려해야 한다(위키 해석).
- **유의성 ≠ 타당성**: 무해 자극에서 SS 없는 쪽의 유의성이 더 높았지만 위치가 틀렸다. [[kelly-2026-evaluating-the-reliability-of-functional]]가 인용한 "안정적인 전신 신호가 신뢰도를 부풀린다"는 경고와 같은 구조다.

### 섭식 fNIRS 설계에 옮기면(위키 해석)
- 맛·냄새·음식 cue·실제 섭취는 orienting·appetitive 자율신경 반응(심박·말초혈관 변화)을 일으킬 수 있다. 그 방향(두피 HbO 증가 vs 감소)은 자극 종류·강도에 따라 달라질 수 있으므로, **SS 회귀 없이 낸 음식 cue "비활성"이나 "활성"은 부호까지 의심**한다.
- SS(약 8 mm)를 관심 영역마다 두고, SS 채널 자체의 과제 반응도 그림으로 보고한다 — 과제마다 두피 반응이 어떤지가 해석의 일부다.
- HbR을 함께 보고한다. 이 논문에서 HbR은 SS 회귀에 둔감해, SS가 없는 자료의 교차 확인 지표가 된다(진폭이 작다는 대가는 [[overview-fnirs-hrf-analysis]] §6.3).
- 심박을 SS 830 nm 신호에서 뽑을 수 있지만, 피부전도·혈압을 함께 재면 자율신경 반응을 독립적으로 확인할 수 있다([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- 유의성이 오른 것만 보지 말고 **공간 국소화**(공간 분산, 관심 영역 안/밖)를 함께 보고한다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. "과제 유발 전신·두피 혼입과 SS 회귀"의 실제 과제 근거.
- [[gagnon-2011-improved-recovery-of-the]] — 이 논문이 쓴 static simultaneous estimator(SS 회귀 + HRF 동시 추정)의 원 논문.
- [[kirilina-2012-the-physiological-origin-of]] — 과제 유발 두피 아티팩트가 HbO에 몰리고 HbR은 거의 안 바뀐다는 같은 관찰, 교감신경 → 피부 혈관 수축 기전.
- [[tachtsidis-2016-false-positives-and-false]] — 위양성·위음성 정의. 이 논문의 통증 자극은 두피 HbO 감소가 뇌 활성을 가린 위음성 사례.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS. 심박 외 피부전도·혈압·PETCO₂로 자율신경 반응을 독립적으로 재는 틀.
- [[yucel-2021-best-practices-for-fnirs]] — 같은 제1저자의 보고 지침. SS 8 mm 권고, "생리 처리 없는 long 채널 결과는 보고하지 말 것"의 실증적 배경.
- [[von-luehmann-2020-using-the-general-linear]] — 같은 lab의 GLM + SS + Gaussian 기저 후속.
- [[barker-2013-autoregressive-model-based-algorithm]] — 이 논문의 OLS 추정과 대비되는 AR-IRLS.
- [[concept-cue-reactivity]] · [[concept-interoception]] — 음식 cue 반응과 자율신경·내수용 반응이 fNIRS 신호에 섞이는 응용 축.
- [[overview-fnirs-hrf-analysis]] · [[overview-fnirs-event-related-analysis]] — SS 회귀와 HbO/HbR 판정의 종합.
