---
title: "A temporal comparison of BOLD, ASL, and NIRS hemodynamic responses to motor stimuli (Huppert 2006)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2006 Neuroimage. A temporal comparison of BOLD, ASL, and NIRS hemodynamic responses to motor stimuli in adult humans.pdf"
authors: [Theodore J. Huppert, Rick D. Hoge, Solomon G. Diamond, Maria Angela Franceschini, David A. Boas]
year: 2006
journal: "NeuroImage 29(2):368–382 (2006-01-15). DOI: 10.1016/j.neuroimage.2005.08.065 (raw 파일은 NIH PMC author manuscript)"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|NIRS]]와 fMRI를 동시에 찍어 **BOLD는 HbR과 가장 닮았고(R = 0.98), ASL 혈류는 HbT·HbO와 닮았다(R = 0.91·0.83)**는 것을 2 Hz 시간해상도로 보인 고전 교차검증이다. 섭식 fNIRS 설계에 주는 시사점은 세 가지다.
> - **fMRI 음식 cue 문헌과 비교하려면 HbR을 함께 보고하라.** BOLD와 짝이 되는 것은 HbO가 아니라 HbR이다.
> - **HRF 시점**: 2 s 손가락 두드리기에서 정점은 HbO 약 4.0 s, HbR 약 6.0 s, BOLD 약 5.9 s였다. HbR은 HbO보다 평균 약 2 s 늦다. 다만 개인 차가 0–3.6 s로 커서 고정된 canonical HRF 하나로 모든 참가자를 모형화하면 위험하다.
> - **짧은 사건 관련 설계**(2 s 과제, ISI 4–20 s)가 긴 block보다 HbO·HbR의 시간 차이를 잘 드러낸다. 음식 사진 같은 짧은 cue 설계에 그대로 쓸 수 있는 근거다.

# A temporal comparison of BOLD, ASL, and NIRS hemodynamic responses to motor stimuli in adult humans

- **저널/연도**: NeuroImage 29(2):368–382, 2006-01-15. NIH PMC author manuscript(2009-06-08 공개).
- **소속**: Harvard Medical School Graduate Program in Biophysics; Athinoula A. Martinos Center for Biomedical Imaging, MGH. 교신 T.J. Huppert. NIH R01-EB002482, R01-EB001954, P41-RR14075, HHMI 박사과정 펠로십 지원. 이해상충 진술은 raw 파일에 없다.

## 한 줄 요약
성인 10명(연구당 5명)에게 2 s 손가락 두드리기 사건 관련 과제를 주고 NIRS를 BOLD-fMRI(연구 I) 또는 ASL-fMRI(연구 II)와 동시에 측정했다. 고정 HRF를 가정하지 않는 deconvolution으로 2 Hz 반응을 비교한 결과, BOLD는 HbR과(R = 0.98), ASL 혈류는 HbT와(R = 0.91) 가장 높게 상관했다. HbT는 BOLD 분산의 약 36%를 추가로 설명했다. 반응 시점의 큰 개인 차는 두 장비에서 함께 나타나, 측정 오차가 아닌 생리·해부 차이로 해석됐다.

## 핵심 내용

### 배경
- BOLD는 상자성 HbR이 만드는 자화율 변화(R2* 변화)에서 나온다. 따라서 BOLD와 NIRS HbR은 시간·공간적으로 대응해야 하고, 두 방법의 교차검증 기준이 된다.
- 그런데 기존 동시 측정 연구는 결과가 엇갈렸다. HbR이 BOLD와 더 닮았다는 보고(Toronov 2001·2003, MacIntosh 2003)도 있지만, 다수는 HbO가 약간 더 닮았거나(Yamamoto & Kato 2002, Strangman 2002) 어느 쪽인지 말하지 않았다.
- 저자들이 본 원인: (1) NIRS CNR이 낮고 HbO–HbR crosstalk가 있었다. (2) 긴 block 과제에서는 HbO와 HbR이 몇 초 안에 정체기에 도달해 시작·끝의 짧은 전이 구간 말고는 거의 같다. (3) fMRI 시간해상도가 HbO–HbR 시간 차이와 비슷하거나 더 거칠었다.
- 해결책: 짧은 2 s 과제 + 사건 관련 설계로 반복 수를 늘려 CNR을 높이고, 전이 구간에 초점을 맞추며, 3T로 시간해상도를 2 Hz까지 끌어올린다. ASL과 NIRS의 시간 관계를 겨냥한 첫 실험이기도 하다.

### 피험자
- 건강한 오른손잡이 11명(남 8, 여 3), 20–60세(평균 31 ± 10.5세). MGH IRB 승인.
- 연구 I(BOLD–NIRS): 6명 측정, 1명 제외(두 장비 모두 유의 활성 없음, NIRS SNR 매우 낮고 움직임 아티팩트 다수) → **5명**.
- 연구 II(ASL–NIRS): 6명 측정, 1명 제외(probe 결합 불량으로 NIRS SNR 극히 낮음) → **5명**.
- 한 명(B/F)이 두 연구에 모두 참여했다. 그래서 분석 대상은 10개 자료, 9명이다.

### 과제
- 화면에 "GO"가 나오는 2 s 동안 오른손 엄지와 손가락을 차례로 두드린다(자기 속도, 약 2–3 Hz). 이후 "STOP".
- ISI는 4–20 s(평균 12 s) 의사난수로, 500 ms 단위 deconvolution을 위한 균일한 시간 덮기를 최적화했다. 최소 ISI 4 s는 혈역학 불응기의 비선형 효과를 피하려는 값이다.
- run 1회 6분(자극 27–32회), 세션당 4–6 run(약 90분). 광섬유 센서로 두드리기를 기록해 수행을 확인했다(기술 문제로 5명만 신뢰할 만한 값). 두드리기 속도는 1.5–3 Hz(평균 2.4 ± 0.4 Hz)였다.

### NIRS
- **장비**: CW4(MGH Photon Migration Lab + TechEn). 레이저 690 nm(18 mW) 9개, 830 nm(7 mW) 9개, APD 16개 중 **광원 4 위치(2파장) + 검출기 8개** 사용. 파장은 CNR을 최대화하고 HbO–HbR crosstalk를 최소화하는 쌍으로 골랐다(Yamashita 2001, Sato 2004, Strangman 2003, Uludağ 2002·2004).
- 4–7.4 kHz 대역의 18개 주파수(약 200 Hz 간격)로 광원을 변조해 구분했다. APD는 약 40 kHz로 디지털화했다.
- **probe**: 검출기 2줄(4개씩) + 광원 1줄(4개)의 직사각 격자, 최근접 SD 거리 **2.9 cm**. 반대쪽(왼쪽) 1차 운동피질(M1) 위에 두고, 비타민 E 표지로 MRI에서 위치를 확인했다. 광섬유 길이 10 m로 스캐너실 밖 장비에 연결했다.
- **처리**(HomER): 10 Hz 대역 복조 → **0.8 Hz 저역통과**(심박 제거) → OD에 1/30 Hz 고역통과(drift 제거) → mBLL(**DPF 6, partial volume 보정 50**, 두 파장 동일) → OLS 선형 deconvolution. **고정된 canonical HRF(gamma 등)를 가정하지 않았다.** DPF를 ±20% 바꿔도 정규화 반응과 상관 결과가 크게 바뀌지 않았다(자료 미제시).
- 큰 갑작스런 변동이 보이는 움직임 구간은 제외했다. ROI는 유의(P < 0.05) 최근접 SD 쌍의 평균이다. 모든 채널을 넣어도 정성적 결과는 같았다. 해상도가 부족해 운동·감각 영역을 구분하지 않았다.

### fMRI
- **연구 I(BOLD)**: Siemens Allegra 3T, gradient-echo EPI, **TR 500 ms**/TE 30 ms, 6 mm 슬라이스 5장, 평면 해상도 3.75 mm. 움직임 보정, 6 mm 평활, OLS deconvolution(3차 다항식 drift). 혼합 효과 T 지도(P < 0.01)에서 probe 아래 voxel을 수동 선택했다.
- **연구 II(ASL)**: PICORE 표지 + Q2TIPS, post-label delay 1,400 ms, 표지 길이 700 ms, TR 2 s, TE 20 ms. 영상은 2 s마다 얻었지만 자극을 500 ms 단위로 jitter해 2 Hz 반응을 계산했다(SNR은 낮아짐). control 영상으로 BOLD도 함께 얻었다.
- 비교는 0–15 s 구간의 zero-lag Pearson 상관으로 했다. BOLD는 1/BOLD(≈R2*) 형태로 HbR과 비교했다.

### 결과
- **반응 크기**(10개 자료 평균 ± SD; partial volume·DPF 보정 가정 포함): HbO **7.9 ± 1.8 μM**, HbT 6.6 ± 1.5 μM, HbR **−2.2 ± 1.4 μM**. 기저값(HbR 25 μM, HbO 60 μM, Torricelli 2001) 대비 HbO +13.2%, HbT +7.8%, HbR −8.8%. BOLD 변화 2.6 ± 1.3%, ASL 혈류 변화 28.2 ± 11%.
- **정점 시간(Table 1)**, 평균(SD), 초:

| | HbO | HbT | HbR | BOLD | ASL |
|---|---|---|---|---|---|
| 연구 I 집단 | 4.6 (1.7) | 4.5 (1.7) | 6.0 (1.2) | 6.3 (0.8) | – |
| 연구 II 집단 | 3.4 (1.0) | 3.3 (0.9) | 5.9 (0.7) | 5.6 (0.9) | 3.4 (0.7) |
| 두 연구 평균 | **4.0 (1.4)** | **3.9 (1.5)** | **6.0 (1.0)** | **5.9 (0.9)** | 3.4 (0.7) |

  - 시간해상도: BOLD·ASL 약 500 ms, NIRS 약 100 ms.
  - HbR 정점은 HbO보다 평균 약 **2.0 s**(HbT보다 2.1 s) 늦었다. 모든 피험자에서 HbR이 늦었지만 지연 폭은 **거의 0–3.6 s**로 개인 차가 컸다. 한 피험자(D)는 HbO·HbT가 7 s 넘어서야 정점에 닿았지만 수행에는 문제가 없었다.
  - ASL과 BOLD의 정점 차이는 2.2 ± 0.9 s로, HbT–HbR·HbO–HbR 차이와 비슷했다.
- **연구 I: BOLD vs NIRS**(5명 집단 평균 반응, 0–15 s):
  - 1/BOLD와의 상관: **HbR R = 0.98**(P = 8 × 10⁻²¹), HbO R = 0.71(P = 1 × 10⁻⁵), HbT R = 0.53(P = 2 × 10⁻³).
  - 개인별 HbR–BOLD 상관은 0.64–0.94였다. 5명 중 4명에서 HbR이 가장 높았다. 예외(피험자 E)는 10–15 s 구간 HbR 잡음 때문이며, 0–10 s만 쓰면 HbR R = 0.84, HbO 0.56, HbT 0.42였다.
  - 집단 평균 1/BOLD 정점은 6.3 ± 0.8 s로 HbR을 약 12 s까지 밀접하게 따라갔다. HbO·HbT는 모양은 비슷하지만 시간상 앞당겨져 parametric plot이 타원형이었다.
- **연구 II: ASL vs NIRS**:
  - ASL 혈류와의 상관: **HbT R = 0.91**(P = 4 × 10⁻¹²), HbO R = 0.83(P ≈ 10⁻⁸), HbR R = 0.13(P = 0.5).
  - 5명 모두 ASL은 HbR보다 HbO·HbT와 더 닮았고, 4명은 HbT가 HbO보다 약간 높았다.
  - 같은 자료의 BOLD는 다시 HbR과 가장 닮았다(R = 0.80–0.81). 5명 중 4명에서 HbR이 최고였고, 예외(F)의 HbO 우위는 유의하지 않았다(P > 0.4).
  - 집단 평균에서 ASL 혈류는 처음 6 s 동안 HbT를 따라가다가 이후 HbT보다 깊게 기저선 아래로 내려갔다(post-stimulus undershoot). HbO·HbT도 undershoot를 보였지만 덜했다.
- **BOLD 측정 모형 검증**(Obata 2004/Ogawa 1993 모형: BOLD = HbR 항 + 혈액량 항):
  - HbR만 쓴 상관에서 HbT를 추가해도 R은 조금만 올랐다. 그러나 부분 F 검정에서 HbT 추가는 피험자 H를 빼고 모두 유의했고(P < 0.05), 부분 R²로 **BOLD 분산의 약 36%**를 HbT가 추가로 설명했다(두 연구 평균).
  - 계수 비 (k1 + k2)/(k2 + k3)는 연구 I 4.2 ± 1.0, 연구 II 2.5 ± 1.4(평균 ± SE)였다. 이론 예측(2.8:1, 2.7:1)과 대체로 맞았다. 차이는 partial volume·경로길이 오차로 설명할 수 있다고 봤다.
- **개인 차**: 정점 시간과 최대 진폭이 HbR에서 유의하게 상관했다(P < 0.05, 10명 전체). HbO는 비슷한 경향, HbT는 상관이 없었다.

### 저자 주장
- BOLD–HbR의 매우 강한 상관은 두 방법이 모두 뇌 HbR 동역학을 잰다는 교차검증이다. 이전 연구가 HbO 쪽을 더 높게 본 것은 긴 과제와 거친 시간해상도 때문에 SNR이 높은 HbO가 유리했던 결과로 해석한다.
- HbT(혈액량)가 BOLD에 작지만 유의하게 기여한다. 이는 BOLD가 포화도와 혈액량 둘 다에 의존한다는 Obata 2004 모형을 지지한다.
- 개인 간 시점 차이는 두 장비에서 함께 나타나므로 측정 오차가 아니다. 저자 가설: 개인마다 ROI 안 **큰 배출 정맥(약 1 mm까지의 pial vein)의 비율**이 달라, 그 비율이 클수록 반응이 늦고 크다. NIRS는 흡수 길이(800 nm에서 전혈 약 1 mm)보다 가는 혈관에 고르게 민감하고, 정맥동처럼 더 굵은 혈관은 빛을 거의 다 흡수해 기여가 작다. 그래서 NIRS와 GE-fMRI의 혈관 민감도가 비슷하다는 것이다.
- 이 개인 차는 하나의 반응 모양을 모든 피험자에게 가정하는 집단 분석에 문제가 된다. 저자들은 canonical 모형 대신 blind deconvolution을 썼다.
- NIRS 진폭의 개인 간 비교는 partial volume 차이(probe 위치, 활성 깊이, 두피·두개골 두께, 기저 광학 특성) 때문에 변동이 크지만, 표본을 늘리면 가능하다. 10명만으로도 진폭–지연 상관이 유의했다.

### 한계
- **표본이 작다**: 연구당 5명(총 10개 자료, 9명). 각 연구에서 1명씩 제외됐다.
- **과제 하나, 영역 하나**: 2 s 손가락 두드리기와 M1만 봤다. 저자들도 echo 시퀀스·자장 세기·뇌 영역이 다르면 결과가 조금 다를 수 있다고 쓴다. 시간 관계만 봤고 공간 관계는 후속 과제로 남겼다.
- **두피 혼입 미처리**: short-separation 채널이나 생리 회귀 없이 0.8 Hz 저역·1/30 Hz 고역 필터만 썼다. 손가락 두드리기 같은 운동 과제는 전신 반응이 작은 편이지만, 이 결과를 두피 혼입이 큰 과제(이마, 각성 자극)에 그대로 옮기기는 어렵다(위키 해석; 근거 [[kirilina-2012-the-physiological-origin-of]]).
- **진폭은 가정에 의존**: μM 값은 DPF 6과 partial volume 보정 50을 가정한 값이다. 기저 농도도 문헌값(Torricelli 2001)이다. HbT 기저값을 BOLD 모형에서는 85 μM, 백분율 계산에서는 HbO 60 + HbR 25 μM로 썼다(합은 같음).
- **ROI 선택**: 유의 채널·voxel만 평균했다(NIRS P < 0.05, fMRI P < 0.01, fMRI voxel은 수동 선택). 저자 가설대로라면 이 선택이 큰 정맥 쪽으로 가중을 준다.
- **수행 기록 불완전**: 두드리기 센서 값은 5명만 신뢰할 수 있었다.
- **내부 불일치**:
  - HbO–ASL 상관의 P 값을 본문 결과는 5 × 10⁻¹³, 고찰은 8 × 10⁻⁸, Table 3은 1 × 10⁻⁸로 적는다. HbT–ASL도 5 × 10⁻¹²와 4 × 10⁻¹²가 섞여 있다. R 값(0.83, 0.91)은 일치한다.
  - HbT 진폭–지연 상관을 본문은 P > 0.5, Table 5 설명은 P > 0.6으로 적는다.
  - Table 1 PDF 추출본은 행 이름(A–J)이 한 줄씩 밀려 있다. 이 페이지는 집단 평균과 본문 서술(피험자 D의 HbO 7.1 s)이 맞는 쪽으로 읽었다(위키 메모).

### 위키 내 다른 주장과의 관계
- ⚠️ **HRF 정점 시간**: 이 논문의 2 s 과제 실측 정점은 HbO 4.0 s, HbR 6.0 s다. 위키의 다른 값은 canonical 기본 peak 4 s([[santosa-2018-the-nirs-brain-analyzir]]), 약 6 s(4–8 s, [[stute-2025-the-fnirs-glossary-project-a]]), 합성 HRF peak 6 s([[von-luehmann-2020-improved-physiological-noise-regression]]), peak 7 s([[cooper-2012-a-systematic-comparison-of]])다. 정리는 [[overview-fnirs-hrf-analysis]]. 이 논문 기준으로는 HbO에 4 s, HbR에 6 s 근처를 쓰는 것이 맞고, 하나의 정점 값으로 HbO·HbR을 모두 모형화하면 한쪽이 어긋난다. 과제 길이가 길어지면 정점은 더 늦어진다(위키 해석).
- ⚠️ **HbO vs HbR**: BOLD와 짝이 되는 것은 HbR이다(R = 0.98 vs HbO 0.71). 위키에는 HbO만 분석한 논문이 여럿 있다([[ward-2026-full-model-optimisation-of-the]], [[cooper-2012-a-systematic-comparison-of]] 등, [[overview-fnirs-methodology]] 쟁점표). HbO가 SNR은 높지만 두피·전신 혼입에 더 취약하다는 점([[kirilina-2012-the-physiological-origin-of]], [[pinti-2020-the-present-and-future-use]])과 합치면, fMRI 결과와 비교할 목적이면 HbR을 반드시 함께 보고해야 한다. HbO·HbR 둘 다 보고하라는 지침은 [[yucel-2021-best-practices-for-fnirs]].
- ⚠️ **침투 깊이**: 이 논문은 성인 침투 깊이를 0.5–2 cm로 쓴다(Fukui 2003 인용). 위키의 다른 값은 1.5–2 cm([[pinti-2020-the-present-and-future-use]]), "약 3–4 cm"(Kelly 2026 서론, [[kelly-2026-evaluating-the-reliability-of-functional]]), HD-DOT의 연질막 아래 약 10 mm([[eggebrecht-2014-mapping-distributed-brain-function-and]])다.
- **반응 크기 단위**: 이 논문의 HbO 7.9 μM은 partial volume 보정 50을 넣은 값이다. [[scholkmann-2014-a-review-on-continuous-wave]]가 인용한 SC1 크기(HbO 약 0.5 μM)와 한 자릿수 이상 다르다. Cooper 2012의 합성 HRF(HbO +15 μM, HbR −5 μM)도 같은 보정 50을 포함한다([[cooper-2012-a-systematic-comparison-of]]). 문헌 간 진폭 비교 전에 보정 계수를 확인해야 한다.
- **HbO–HbR 시간 차를 쓰는 방법**: HbR이 HbO보다 늦고 개인 차가 크다는 결과는, 고정 HRF 대신 기저함수 deconvolution(FIR·Gaussian)을 쓰는 분석의 근거가 된다([[von-luehmann-2020-using-the-general-linear]], [[overview-fnirs-hrf-analysis]]).

### 섭식 연구에서의 의미 (위키 해석)
- **fMRI 음식 cue 문헌과의 다리**: 섭식 연구의 근거 대부분은 BOLD fMRI다(예: [[thanarajah-2019-food-intake-recruits-orosensory]]). fNIRS 결과를 이 문헌과 비교하거나 같은 ROI를 겨냥한다면 HbR이 BOLD의 직접 대응물이다. HbO만 보고하면 비교 근거가 약해진다.
- **짧은 cue 설계**: 2 s 사건 + ISI 4–20 s jitter + 500 ms 단위 deconvolution 설계는 음식 사진·냄새 같은 짧은 cue 제시에 그대로 옮길 수 있다. 사건 관련 분석은 [[overview-fnirs-event-related-analysis]].
- **개인 HRF 차이**: 정점 시간이 개인마다 0–3.6 s 차이 나므로, 비만·당뇨·나이처럼 혈관 특성이 다른 집단을 비교할 때 HRF 모양 차이가 활성 차이로 잘못 읽힐 수 있다. canonical HRF 대신 유연한 기저함수를 쓰거나 HRF 모양 자체를 보고하는 편이 안전하다.
- **반응 시간대**: 2 s 자극의 HbO 반응도 약 4 s에 정점, 12–15 s까지 이어진다. 연속 음식 cue 사이 간격을 최소 4 s 이상으로 두고(불응기), 겹침은 deconvolution으로 푼다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. HbO·HbR·HbT와 BOLD의 관계.
- [[overview-fnirs-hrf-analysis]] — HRF 모양·정점 값 비교표. 이 논문은 실측 정점의 기준 자료.
- [[overview-fnirs-event-related-analysis]] — 사건 관련 설계·deconvolution 절차.
- [[kirilina-2012-the-physiological-origin-of]] — fNIRS–fMRI 동시 측정으로 두피 혼입(HbO 쪽)을 밝힌 후속 연구. 이 논문이 다루지 않은 혼입 문제.
- [[pinti-2020-the-present-and-future-use]] — HbO vs HbR의 장단점과 침투 깊이 서술.
- [[santosa-2018-the-nirs-brain-analyzir]] — 이 논문 제1저자 Huppert 연구실의 후속 분석 툴박스(AnalyzIR). canonical HRF 기본값 비교 대상.
- [[von-luehmann-2020-using-the-general-linear]] — 같은 MGH/Boas 계열의 GLM + 기저함수 + short-separation 회귀.
- [[cooper-2012-a-systematic-comparison-of]] — 같은 Boas lab. 합성 HRF에 같은 partial volume 보정 50을 쓴 시뮬레이션.
- [[scholkmann-2014-a-review-on-continuous-wave]] — 690/830 nm 파장 선택 근거와 신호 성분 분류.
- [[eggebrecht-2014-mapping-distributed-brain-function-and]] — 시간 대응을 넘어 fMRI와의 공간 대응을 HD-DOT로 보인 연구.
- [[yucel-2021-best-practices-for-fnirs]] — HbO·HbR 모두 보고하라는 지침.
- [[thanarajah-2019-food-intake-recruits-orosensory]] — 비교 대상이 될 섭식 fMRI 연구의 예.
