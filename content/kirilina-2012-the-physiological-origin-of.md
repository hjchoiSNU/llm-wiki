---
title: "The physiological origin of task-evoked systemic artefacts in functional near infrared spectroscopy (Kirilina 2012)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2012 NeuroImage. The physiological origin of task-evoked systemic artefacts in functional near infrared spectroscopy.pdf"
authors: [Evgeniya Kirilina, Alexander Jelzow, Angela Heine, Michael Niessing, Heidrun Wabnitz, Rüdiger Brühl, Bernd Ittermann, Arthur M. Jacobs, Ilias Tachtsidis]
year: 2012
journal: "NeuroImage 61:70–81 (online 2012-03-09). DOI: 10.1016/j.neuroimage.2012.02.074"
---

> [!takeaway] 연구 방향 관점의 핵심
> 이마(prefrontal)에서 fNIRS를 재면 **과제 자체가 교감신경 반응을 일으켜 두피 정맥 혈액량을 바꾸고, 그 HbO 변화가 과제와 시간 동기돼 있어 필터로 걸러지지 않고 뇌 활성으로 오인될 수 있다**는 것을 [[concept-fnirs|fNIRS]]·fMRI·MR angiography·말초생리 측정으로 보여준 논문. 섭식 연구에 그대로 해당되는 경고다 — 저자들은 이마 혈류에 영향을 주는 요인으로 **미각 자극(gustatory stimulation)**, 인지·사회 스트레스, 정서를 꼽는다(Drummond 1997 인용). 음식 cue·시식·갈망 과제, [[concept-digital-therapeutics|DTx]] 개입 전후 비교에서 prefrontal HbO 증가를 해석하려면 (1) **HbR도 함께 보고**(이 아티팩트는 HbO에만 나타났다), (2) **short-separation 같은 두피 regressor를 GLM에 넣고**, (3) **대조 조건을 자율신경 각성 수준까지 맞추고**, (4) 피부 전도도·심박·혈압을 함께 기록해야 한다. 또한 두피 아티팩트는 **균질하지 않고 정맥(특히 콧뿌리 부근 supraorbital·supratrochlear vein 합류부) 위치에 몰려** 있어, 단일 SS 채널로 머리 전체를 대표한다는 가정이 깨질 수 있다.

# The physiological origin of task-evoked systemic artefacts in functional near infrared spectroscopy

- **저널/연도**: NeuroImage 61 (2012) 70–81. Open access (CC BY).
- **소속**: Free University Berlin(Dahlem Institute of Neuroimaging of Emotion) · Physikalisch-Technische Bundesanstalt(PTB, Berlin) · University College London(Med. Physics and Bioengineering, Tachtsidis). 교신 Evgeniya Kirilina.

## 한 줄 요약
이마에서 측정한 fNIRS의 강한 과제 유발 성분은 뇌가 아니라 **두피를 배출하는 피하 정맥(지름 1–2 mm, 피부 아래 3–5 mm)**의 혈액량 변화에서 오며, 그 생리적 기원은 **과제 유발 교감신경성 동맥 수축 → 정맥 혈액량 감소**라고 결론 — 이 아티팩트는 **HbO에만** 나타나고, fMRI 두피 신호에서 얻은 extracranial predictor를 GLM에 넣으면 뇌 신호와 분리할 수 있었다.

## 핵심 내용

### 배경 — 무엇이 문제였나
- fNIRS는 두피 혈역학에 매우 민감하다. 표층에 대한 민감도는 깊은 피질 조직보다 **10–20배 높다**고 추정된다(source–detector 거리와 모델에 따라 다름). 뇌는 자동조절(autoregulation)로 혈류가 안정되지만 피부 혈류는 전신 생리에 더 크게 흔들린다. 심박·호흡·~0.1 Hz Mayer wave 같은 생리 잡음이 fNIRS 신호 변화의 **10% 이상**을 차지하는 경우가 많다.
- 더 큰 문제는 **과제 유발(task-evoked)** 피부 관류 변화다. 자극과 시간 동기되므로 필터로 분리되지 않고 활성 지도의 **위양성**을 만든다.
- 피부 혈류는 체온 조절, 투쟁-도피 반응, 기립 시 혈압 안정에 관여하며 국소 기전과 자율신경(교감·부교감)의 지배를 받는다. 이마 혈류는 국소·전신 체온, 통증, **미각 자극**, 인지·사회 스트레스, 정서에 영향을 받는다고 인용된다(Drummond 1997).
- 기존 분리법의 두 가정을 문제 삼는다.
  - **공간 균질성**: short-distance detector, NIRS tomography, time-domain 광자 비행시간 분석 등은 두피 신호가 머리 전체에 고르게 분포한다고 가정한다 — 모세혈관·소혈관에는 맞을 수 있으나 두피의 큰 동·정맥에는 덜 정확할 수 있다.
  - **통계적 독립성**: adaptive filtering, 전신 regressor를 넣은 SPM, ICA, superficial signal regression은 표층·뇌 신호가 독립이라고 가정한다 — 과제가 피부 관류를 바꾸면 이 가정이 깨진다.
- 목표: 표층 신호의 **해부학적 위치, 시간 특성, 생리적 기원**을 밝히고 뇌 신호와 분리하는 방법을 제시.

### 방법 — fNIRS·fMRI는 **동시측정이 아니다**
- **피험자**: 건강한 성인 **15명**(여 5/남 10, 평균 34.9 ± 7.2세, 오른손잡이 13). 13명은 fNIRS 세션 후 **1시간 뒤** fMRI 세션, 1명은 1주 간격, 1명은 fMRI 먼저 하고 1주 뒤 fNIRS. 5명은 2–4주 뒤 **고해상도 이마 fMRI 세션**(n-back 과제)에 추가 참여. 1명은 고혈압, 1명은 저혈압 문제를 보고(약물 치료 없음).
  - 제외: fMRI 분석에서 움직임으로 1명, fNIRS에서 계단형 움직임 아티팩트로 2명 제외. 그런데 fNIRS 결과·부록은 **"14명"**의 β 값과 DPF를 보고한다(15 − 2 = 13과 맞지 않음 — 원문 내 불일치).
- **과제**: 관심 영역 **BA10(전두극)**. semantic Continuous Performance Task(sem-CPT; 추상어 뒤 구체어면 왼쪽 버튼)와 통제 과제 word-CPT(특정 단어쌍 탐지). 단어 1 s 제시 + 1 s 간격. **블록 34.15 s × 18개(각 조건 9)**, 휴지 31.15 s → 블록 주기 약 65 s. fNIRS는 1 run(앞뒤 120 s 기저선), fMRI는 6블록씩 3 run. 추가 세션은 2-back vs 통제, 30 s 블록 15개.
- **fNIRS**: PTB **time-domain** brain imager. 피코초 다이오드 레이저 3파장(689·797·828 nm), TCSPC로 광자 비행시간 분포(DTOF)를 24.4 ps 해상도·20 Hz로 기록. 반구당 source 1 + detector 2, **source–detector 3 cm** → 채널 4개(이마). short-separation 채널은 없음.
  - DTOF의 통계적 moment로 두 종류의 HbO/HbR를 계산: (a) **총 광자수(attenuation) 기반** — 일반 CW-fNIRS와 유사, (b) **분산(variance V) 기반** — 표층 흡수 변화에 덜 민감(깊이 선택성). DPF는 표값이 아니라 개인·위치·파장별 실측 평균 비행시간으로 계산(14명 평균 6.40 ± 0.20, 5.97 ± 0.16, 5.70 ± 0.18).
  - 전처리: 0.5 Hz 저역 + 0.001 Hz 고역(zero-phase 5차 Butterworth). 블록 평균은 시작 전 −7 ~ −3 s로 재기저.
- **fMRI**: 3 T Siemens Verio, 32채널 코일, GE-EPI(TE/TR 30/2000 ms, 3 mm 등방성, fat saturation). 추가로 이마만 덮는 **1.5 mm 등방성** 고해상도 run(5명). 전 피험자에 T1w와 **whole-head phase-contrast MR angiography**(면내 0.41 mm). fNIRS optode 위치에 fiducial marker 부착.
  - 두 분석을 따로 수행: (i) **뇌 활성**(Talairach 정규화, 집단 분석), (ii) **두피(extracranial) 신호** — 정규화로는 두피가 정렬되지 않으므로 **개인 수준에서만**, 개인 T1w·angiography와 정합. 보통 fMRI 분석에서 brain mask로 버려지는 두피 신호를 쓴 것이 새로운 점.
- **말초생리(fNIRS 세션 중 동시 기록)**: ECG 심박, 손가락 평균 혈압(PortaPress), 피부 전도도(SC, 왼손), **laser Doppler**(670 nm, emitter–detector ~1 mm, 침투 깊이 550–750 µm)로 이마 피부 혈류(SBF)와 적혈구 농도(RBC) — probe는 오른쪽 source(S2) 위. fMRI 중에는 손가락 맥파로 심박만.
- **GLM**: fNIRS·두피 fMRI 모두 뇌 predictor(boxcar ⊗ HRF, sem-CPT·word-CPT)에 더해 **extracranial predictor = 블록 주기의 cosine 함수(위상은 과제 시작에 고정)**를 넣었다. fNIRS용 cosine의 시간 모양은 **두피 정맥 fMRI 신호에서 가져왔다**. 개인 β → 피험자 간 one-sample t-test(2차 분석).

### 결과
**1) fMRI 뇌 활성** — 두 과제(vs 고정점)에서 **양측 BA10** 활성, 오른쪽 우세. 최대점 Talairach (32, 48, 11)·(−29, 42, 14), 오른쪽 클러스터 부피 7665 mm³. sem-CPT > word-CPT. 시간 경과는 전형적 HRF(과제 시작 후 ~10 s에 plateau, 종료 후 기저선 복귀). 활성 영역의 평균 신호 변화는 **0.2%**로 3 T 운동·시각 과제의 ~4%보다 훨씬 작다. 내측 전전두(3, 56, 13)에서는 deactivation(default-mode network로 해석; fNIRS 채널이 덮지 않음). (본문은 활성이 채널 1·4 위치라고, Fig. 2 설명은 채널 3·4 아래라고 적어 원문 표기가 엇갈린다.)

**2) fMRI 두피 신호 — 아티팩트의 해부학적 위치**
- 모든 피험자에서 두피의 연속된 voxel들이 **블록 주기로 변동**: 과제 블록 동안 신호가 **계속 감소**하고 휴지 동안 서서히 원래 값으로 돌아온다(전형적 HRF와 다른 모양). 진폭과 voxel 패턴은 개인차가 크지만, 개인 안에서는 run 간 재현됐다.
- 고해상도 이마 fMRI(n-back)에서도 **같은 공간 패턴** → 과제 종류(CPT vs working memory)와 무관.
- MR angiography와 겹쳐 보니 활성 voxel이 **두피를 배출하는 정맥과 공간적으로 일치**. 이마를 배출하는 세 쌍의 정맥 — **supraorbital vein, frontal(supratrochlear) vein, superficial temporal vein** — 모두에서 과제 유발 변화가 관찰됐다.
- 해당 정맥은 **지름 약 1–2 mm**, **피부 표면 아래 3–5 mm의 hypodermis**에 위치. 진피의 작은 혈관층이 아니라 hypodermis의 큰 정맥 voxel에서만 변화가 보였다.

**3) fNIRS — 아티팩트의 크기와 성분**
- 4채널 모두, 두 Hb 종, attenuation·variance 신호 모두에서 강한 과제 유발 변화. 그러나 **HbO 집단 평균은 두피 fMRI와 비슷한 주기적 변화가 지배**했고, 진폭은 **내측 채널(2·3)이 외측보다 크며 HbO에서 HbR보다 뚜렷**했다.
- GLM 2차 분석(Table 1, 단위 µM, 평균 ± SEM):
  - **Extracranial 성분 — HbO(attenuation)**: 4채널 모두 유의. 채널 1 0.112 ± 0.034, 채널 2 **0.18 ± 0.03**, 채널 3 **0.19 ± 0.05**, 채널 4 0.084 ± 0.037.
  - **Extracranial — HbO(variance)**: 채널 1–3 유의(0.065 ± 0.026, 0.097 ± 0.015, 0.052 ± 0.015), 채널 4는 비유의. attenuation 기반 진폭이 variance 기반보다 **최소 2배** → 깊이 선택성 차이로 보아 **표층 기원**을 뒷받침.
  - **Extracranial — HbR**: 어느 채널·신호에서도 **유의하지 않음**.
  - **Cerebral 성분**(두피 성분 보정 후): 채널 4 HbO(attenuation) 0.13 ± 0.05, HbR는 채널 3·4에서 유의(attenuation −0.042 ± 0.015, −0.053 ± 0.017; variance −0.037 ± 0.013, −0.038 ± 0.011). sem-CPT vs word-CPT 차이는 유의하지 않음. 오른쪽 우세 양측 BA10 활성으로 fMRI와 대응.
- 즉 **보정하면 fNIRS가 0.2% 수준의 작은 prefrontal 반응도 검출**할 수 있었지만, 보정 전 HbO 블록 평균은 두피 성분이 지배했다.
- extracranial predictor와 cerebral predictor의 상관계수는 **0.39** — 둘 다 과제 유발이므로 서로 시간 상관된다.

**4) 말초생리 — 자율신경 연관성**
- **피부 전도도 증가** → 과제 중 교감신경 출력 증가.
- **혈압**: 과제 중 증가, 휴지 중 기저선 복귀. **심박**: 과제 시작 시 잠깐 증가 후 즉시 감소, 이후 블록 동안 단조 증가, 휴지 중 단조 감소. fMRI 세션의 심박도 비슷(데이터 미제시).
- **laser Doppler**: 이마 **피부 혈류가 평균 4% 감소**, 적혈구 농도(RBC)는 유의한 변화 없음(잡음 ~2%).

**5) 정맥 혈액량 추정** — 피부 fMRI 신호는 혈관 내(intravascular) 변화로 귀속된다(피부의 혈관 외 조직 신호는 무시할 만큼 작음). water relaxation 모형으로 ΔS/S ≈ 1.6·Δ(HbO)/(HbO+HbR) − 0.4·Δ(HbR)/(HbO+HbR)을 유도했고(TE 30 ms, 정맥 산소포화 70% 가정), fNIRS에서 두피 HbR 변화가 ≈0이므로 **fMRI 신호 변화 ∝ 정맥 혈액량 상대 변화(배율 1.6)**. 예시 피험자 2명의 fMRI 신호 변화 4%·9% → **정맥 혈액량 약 2.5%·5.5% 감소**.

### 해석 — 생리적 기원
- 저자 결론: 과제 → **교감신경 활성(SC↑)** → 이마 피부의 **교감신경성 동맥 수축**(laser Doppler 혈류 감소가 시사) → 동맥 유입 감소 → **정맥 혈액량 감소** → 두피 정맥의 HbO 감소. 피부의 대사 요구는 과제에 영향받지 않을 것이므로 **HbR은 거의 안 변한다** — fNIRS 결과와 일치. 정맥의 높은 compliance로 정맥 반응이 지연돼 블록 동안 서서히 감소하는 시간 경과를 설명할 수 있다고 본다(BOLD 정맥 성분 모형과 유사한 논리).
- 혈압 증가는 심박출량 증가 또는 사지 혈관 수축으로 해석.
- 이마 혈류는 sympathetic vasoconstrictor·sympathetic vasodilator·parasympathetic vasodilator 세 기전의 지배를 받는다. Takahashi 2011(verbal fluency)은 반대로 **혈류·혈액량 증가**(교감신경성 혈관 확장으로 해석)와 강한 habituation을 보고했는데, 이 연구에서는 habituation이 없었다 → 이마 혈류 조절이 **과제·설계에 따라 방향이 달라질 수 있다**.
- 두개 내외 정맥 교통(diploic·emissary vein)을 통한 혈액 교환 기여는 배제할 수 없으나, 정상 흐름 방향(밖→안)과 이마 diploic vein의 작은 지름으로 보아 수 % 정맥 혈액량 변화를 설명하기는 어렵다고 본다.
- 블록 주기 65 s는 0.01–0.1 Hz 저주파 진동 대역에 들며, resting-state fNIRS 연결성에서 보고된 강한 전신 성분과 **같은 생리적 기원일 수 있다**고 추정(유보).
- laser Doppler RBC가 변하지 않은 것은, 이 기기가 550–750 µm 깊이만 보므로 3–5 mm 깊이의 정맥을 볼 수 없고 잡음(~2%)에 작은 표층 변화가 묻혔을 수 있기 때문. 표층 소혈관층과 큰 정맥의 상대 기여는 **이 연구에서 정량할 수 없다**고 명시. laser Doppler가 probe 배치·피부 압박·NIRS 간섭으로 최적 작동하지 않았을 가능성도 인정.

### 저자 권고·경고
- **거의 모든 fNIRS 연구에 해당**: 인지·정서 처리는 거의 언제나 고유한 자율신경 반응을 동반하므로, 이마 fNIRS에는 이런 아티팩트가 **거의 모든 연구에 있을 것**으로 예상. 두 과제(CPT, working memory)에서 같은 패턴이 나왔다.
- **설계**: 대조 조건을 **자율신경 반응 면에서 과제와 맞추면** 피부 혈역학 변화를 줄일 수 있을지 모른다. 자율신경 조절은 나이에 따라 다르고 조현병·우울증 등에서 체계적으로 변할 수 있으므로 **집단 비교 fNIRS 연구에서 특히 주의**.
- **HbR 활용**: 아티팩트가 HbO에만 나타났으므로 **HbR만으로 활성 지도를 만들면** 위양성을 피할 수 있다(단 HbR은 진폭이 작다는 한계). HbR이 fMRI와 상관이 더 높다는 문헌과도 맞는다.
- **GLM에 전신 predictor 추가**: fMRI 두피 신호에서 얻은 predictor로 분리에 성공했지만 대부분 연구엔 fMRI가 없다 → **정맥 근처에 short-separation source–detector 쌍**을 두는 등 대안이 필요. 피부의 HRF를 확립하면 다른 과제·설계용 skin predictor가 될 것.
- **Outlook 두 가지 함의**:
  1. 표층 아티팩트는 두피에 **균질하게 분포하지 않고 배출 정맥에 국재**한다 → multi-distance 측정에서 균질층 가정을 쓸 수 없고, source·detector에 대한 **정맥의 상대 위치**를 고려해야 한다. 내측 채널(2·3)에서 가장 강했던 것은 supraorbital·supratrochlear vein이 **콧뿌리 부근에서 자주 합류**하는 것과 맞는다.
  2. 정맥 아티팩트는 과제 유발이라 **뇌 반응과 시간 상관**(이 연구 r = 0.39)한다 → short-distance 신호를 상관 최소화로 배율을 정해 빼는 superficial signal regression은 **뇌 신호 일부를 함께 제거할 수 있다**.
- **fMRI 쪽 함의**: 일반 whole-brain fMRI의 이마 정맥 신호에서 **과제 유발 교감신경 반응을 직접 읽을 수 있다** — 현재는 brain mask로 버려지는 정보.
- 이마가 특히 취약한 이유로 (i) 이마의 교감신경성 혈관 수축이 더 뚜렷하고, (ii) 공기 찬 부비동 때문에 피부–뇌 거리가 멀어 뇌 민감도가 낮을 수 있다는 점을 든다. 후두엽·운동 영역에서도 과제 유발 표층 신호가 보고된 바 있다.

### 한계
- **fMRI와 fNIRS를 동시에 측정하지 않았다.** 자세(누움 vs 앉음), 환경(스캐너 vs 실험실), 과제 친숙도(대부분 fMRI가 두 번째)가 달랐다. 저자들은 분석이 진폭의 정량 비교가 아니라 **시간 경과의 유사성**에만 기댄다는 점, 자세는 기저 교감 출력은 바꿔도 자극에 대한 교감 반응은 바꾸지 않는다는 점을 들어 정당화하지만, 정량 비교에는 동시측정과 정맥을 해부학적으로 반영한 광전파 모형이 필요하다고 인정.
- **고정 길이 블록 설계**(블록 주기 65 s)만 사용 — 피부 혈역학의 반응 함수가 알려지지 않아 event-related나 다른 블록 길이로 일반화하려면 추가 실험 필요. 가변 블록 길이로 아티팩트를 피할 수 있는지도 미검증.
- prefrontal 뇌 신호 자체가 감각·운동 영역보다 작아 이마에서 두피 신호의 **상대 기여가 특히 클 수 있다**.
- **건강한 성인**만 대상 — 영아·노인 등은 별도 확인 필요. 채널은 이마 4개뿐(3 cm), 피험자 수 보고에 불일치(위 방법 참조).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 논문은 "과제 유발 두피 아티팩트의 해부·생리적 기원"을 다룬 고전적 근거.
- [[von-luehmann-2020-using-the-general-linear]] — GLM + short-separation regressor 파이프라인. 본 논문이 "fMRI 대신 정맥 근처 short-separation 쌍을 써야 한다"고 제안한 방향을 구현한 셈이며, 그 논문의 "과제 동기 전신 성분이 분류 정확도를 부풀린다"는 경고의 생리적 근거가 바로 이 논문이다.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — 보조 생리 신호(심박·혈압 등)를 temporally embedded CCA로 regressor화. 본 논문이 보인 SC·혈압·심박의 과제 동기 변화가 그런 보조 신호를 쓰는 이유.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS. fNIRS와 전신 생리를 함께 기록하는 접근. 본 논문의 fNIRS + SC·혈압·심박·laser Doppler 동시 기록 설계와 같은 발상.
- [[yucel-2021-best-practices-for-fnirs]] — fNIRS 출판 best practice. 본 논문이 보인 "HbO에만 나타나는 두피 아티팩트"는 HbO·HbR를 함께 보고하고 두피 신호 보정을 명시해야 하는 이유가 된다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 분석 파이프라인에 따라 결과가 달라진다는 재현성 연구. 두피 성분 처리 방식이 결과를 바꾸는 이유를 이 논문이 생리적으로 설명.
- [[wu-2022-rapid-learning-of-a]] — 신생아 fNIRS 학습 연구. 본 논문은 결과가 건강한 성인에 한정되며 영아는 별도 확인이 필요하다고 명시.
- [[concept-digital-therapeutics]] — 인지·정서 과제 기반 DTx 효과를 prefrontal fNIRS로 잴 때, 개입이 바꾸는 자율신경 각성 자체가 HbO "활성"으로 섞일 수 있다.
- [[concept-transcranial-electrical-stimulation]] — 이마에 전극을 두는 비침습 자극의 효과를 fNIRS로 읽을 때, 자극이 유발할 수 있는 피부·자율신경 반응을 뇌 반응과 분리해야 한다는 점에서 같은 문제.
- [[tachtsidis-2016-false-positives-and-false]] — 위양성·위음성 정의와 대응 4가지. O₂Hb·HHb가 같은 방향이면 전신 혼입 의심.
- [[ward-2026-full-model-optimisation-of-the]] — 파이프라인 자동 최적화(PSO). ⭐ HbO 단독 block 평균 판정기라 가설 확인 쪽으로 최적화될 위험.
- [[zinos-2024-spatial-correspondence-of-cortical-activity]] — 머리 전체 fNIRS vs fMRI에서 개인 수준 위양성(PPV 약 41.5%)을 두피 혈류 등 비피질 신호로 해석. 단 PCA로 두피 성분을 뺀 뒤에는 HbO·HbR 간 fMRI 대응 우열이 없었다.
- [[yucel-2015-short-separation-regression-improves]] — 같은 관찰(SS 회귀가 HbO만 크게 바꾸고 HbR은 거의 불변)을 통증 전기자극·finger tapping에서 재현. 두피 HbO 방향은 과제에 따라 반대(통증 ↓, tapping ↑).
- [[huppert-2006-a-temporal-comparison-of-bold]] — 같은 NIRS–fMRI 동시 측정 계열의 앞선 연구. 운동 과제에서 HbR–BOLD R = 0.98, HbT–ASL R = 0.91. 두피 혼입 처리는 없었다.
- [[scholkmann-2014-a-review-on-continuous-wave]] — 이 논문을 '다변량 2형'(외부 신호 회귀) 방법과 과제 유발 교감 혈관 수축의 근거로 인용한 리뷰.
