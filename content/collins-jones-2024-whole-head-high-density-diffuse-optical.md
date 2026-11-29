---
title: "Whole-head high-density diffuse optical tomography to map infant audio-visual responses to social and non-social stimuli (Collins-Jones 2024)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2024 Imaging Neurosci (Camb). Whole-head high-density diffuse optical tomography to map infant audio-visual responses to social and non-social stimuli.pdf"
authors: [Liam H. Collins-Jones, Louisa K. Gossé, Borja Blanco, Chiara Bulgarelli, Maheen Siddiqui, Ernesto E. Vidal-Rosas, Nida Duobaitė, Reuben W. Nixon-Hill, Greg Smith, James Skipper, Tim Sargent, Samuel Powell, Nicholas L. Everdell, Emily J.H. Jones, Robert J. Cooper]
year: 2024
journal: "Imaging Neuroscience 2 (2024). DOI: 10.1162/imag_a_00244"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **5–7개월 영아 16명에게 머리 전체를 덮는 wearable [[concept-diffuse-optical-tomography|HD-DOT]](Gowerlabs LUMO 33 tile, 광원 99·검출기 132, 약 480 g)를 씌워 깨어 있는 상태로 피질 전역을 찍은 첫 시연.** 사용자 관점에서 중요한 점: (1) 10–60 mm의 **다중 간격 채널**이 깔려 있어 짧은 채널(10 mm)이 두피 성분을 따로 잡을 수 있는 구조이며, 참가자당 **유효 채널 1,380개(<40 mm)**를 확보했다 — 영유아 섭식 연구에서 [[concept-prefrontal-cortex-feeding|전전두]]·측두·두정을 **한꺼번에** 보고 싶을 때의 현실적 상한선. (2) 그러나 이 논문 자체는 **GLM도 short-separation 회귀도 쓰지 않은 블록 평균 + 시각 검사로 고른 11–15 s 창**이다. 감각운동 영역의 "역전 반응"이 실은 **기저선 동안 영아가 보채며 움직인 결과**로 해석된 것은, 음식 cue 블록 사이 휴식기의 움직임·각성 변화가 **대조 조건 자체를 오염**시킬 수 있다는 직접적 경고다. (3) 장비 개발사(Gowerlabs) 소속 저자가 다수 — 이해충돌이 명시되어 있다.

# Whole-head high-density diffuse optical tomography to map infant audio-visual responses to social and non-social stimuli

- **저널/연도**: Imaging Neuroscience 2 (2024년 7월 15일 온라인; 접수 2024-02-21).
- **소속**: UCL DOT-HUB · University of Cambridge · Birkbeck CBCD(ToddlerLab) · Gowerlabs Ltd. 교신 Collins-Jones.

## 한 줄 요약
기존 영아 HD-DOT은 특정 영역만 덮었다. 저자들은 LUMO 모듈을 **머리 전체(33 dock)**로 확장한 영아용 캡을 만들어 5–7개월 영아(최종 **N = 16**)에게 사회(동요 부르는 배우 영상) vs 비사회(움직이는 기계 장난감) 시청각 자극을 보여주었고, **양측 측두 활성(최대: 우측 posterior STS, 좌측 TPJ)**이라는 기존 fNIRS 결과를 재현하는 동시에 **후두·하전두·내측 전두**의 조건 차이와 **감각운동 영역의 명백한 역전 반응**을 처음으로 지도화했다.

## 핵심 내용

### 배경
- fNIRS는 조용하고 비침습적이며 휴대 가능하고 움직임에 비교적 강해 깨어 있는 영아에 적합. 사회 뇌 연구의 핵심 ROI는 **pSTS–TPJ**이며, Lloyd-Fox 등의 패러다임이 재현 가능한 사회/비사회 반응을 유발해 왔다.
- **HD-DOT**: 다중 간격·중첩 채널로 3차원 영상 재구성 → fMRI에 근접하는 공간해상도. 10–40 mm 연속 분포 채널은 **비뇌(두피) 혈역학 분리**에도 유리.
- 선행: Frijia 등 2021이 영아 첫 wearable LUMO(광원 36·검출기 48, 4–7개월). 한계는 **좁은 시야(field-of-view)** — 청각·시각 단서가 다른 피질에서 통합되는 사회 처리에는 특히 치명적.

### 장비·캡
- LUMO tile: 육각형 모듈당 **이중파장 LED 3개(735·850 nm) + 광다이오드 4개**, tile 내 간격 약 10·20 mm.
- 45 cm 머리둘레 팬텀으로 배치 설계 → **33 dock = 광원 99·검출기 132**. 머리둘레 42–44 cm·44–46 cm용 캡 2종, 무게 **약 480 g**(tile 포함). 고정은 턱끈 Velcro뿐.
- 채널: 처음 5명은 가능한 모든 쌍 **13,068 채널 @ 4.17 Hz**, 펌웨어 업그레이드 후 가장 먼 쌍(>60 mm)을 버려 **5,544 채널 @ 8.33 Hz**.
- 머리 모델: 6개월 영아 평균 MRI(Neurodevelopmental MRI Database) 4층 사면체 mesh(GM·WM·CSF·두피외조직). 머리둘레·Nz–Cz–Iz·Ar–Cz–Al로 반복 스케일링(5 mm 이내까지). 캡 회전은 **iPhone 11 TrueDepth 카메라 + Scandy Pro**로 얼굴 앞면 1–2 s 스캔 → CloudCompare로 코뿌리 대비 기준점 위치를 측정해 추정(1명은 스캔 없어 템플릿 사용).

### 참가자·패러다임
- 건강한 만삭 **24명 모집 → 8명 제외**: 실험자 오류 1, 유효 시행 부족 1, tile–캡 연결 끊김(소프트웨어 오류) 3, 캡 고정 불량 3. 최종 **16명(여 11·남 5)**, 나이 평균 188.1일(153–237), 머리둘레 43.3 cm(41–45).
- 부모 무릎에 앉아 화면 약 70 cm. **사회**: 동요를 부르는 배우 영상, **비사회**: 움직이는 기계 장난감 영상(둘 다 소리 동반), 각 9–12 s. **기저선**: 교통수단 정지 사진 1–3 s마다 교체, 총 12–14.5 s. 조건당 최대 9회, 전체 약 7분. 시선을 돌리면 주의 환기음(그 직후 시행은 제거).
- 시행 유효 기준: 화면 응시 **≥60%**, 조건당 유효 시행 ≥3. 유효 시행 중앙값 사회 8(4–9), 비사회 7(3–9).

### 전처리·재구성·통계
- Homer2. 좋은 채널 기준: **변동계수 <8%**, 강도 >5×10⁻⁵ V, 간격 <60 mm.
- 움직임: hmrMotionArtifactByChannel(tMotion 1 s, AMPthresh 0.5, STDEVthresh 15, tMask 1 s) → **cubic spline 보간(p = 0.99) + wavelet(iqr 0.8)**(Di Lorenzo 2019 권고 따름).
- 채널별 OD 블록 평균(−2 ~ +20 s) → 4 Hz로 다운샘플 → **0차 Tikhonov 정규화(하이퍼파라미터 0.01)** 재구성 → 피질 표면 3 mm 반경 평균. **블록 평균 후 재구성**은 계산 부담을 줄이려는 선택.
- 재구성은 **<40 mm 채널만** 사용(>40 mm는 커버리지 변동이 큼). 커버리지: 1 cm³ 조직의 μa 10% 변화가 강도 >1% 변화를 낳으면 "민감"(Brigadoi 2018 지표). 그룹 영상은 **참가자 75% 이상이 커버하는 노드**만.
- 통계: **11–15 s 창**(시간 경과를 시각적으로 보고 선택, 선행 연구와 일치) 평균에 대해 노드별 일표본 t, 조건 간 paired t, **노드 수 기준 Bonferroni**(매우 보수적).

### 결과 1 — 시스템 성능
- 강도는 간격에 따라 로그-선형 감쇠. **27.5–32.5 mm 구간 채널의 90%가 품질 기준 통과**(영아 fNIRS 통상 간격은 20–25 mm).
- 참가자당 유효 채널 평균 **1,380개(1,153–1,531; <40 mm)**, **1,649개(1,261–2,175; <60 mm)**.
- 커버리지: <40 mm에서 측두·전두·두정·후두 전반을 커버. 측두 최하부·전두 최전방은 가변. 40–50 mm부터는 **앞→뒤로 커버 일관성 급감**(뒤쪽에 머리카락이 많음). 외측 후두에는 tile 간 최대 간격에 해당하는 빈틈.
- 데이터 품질 자체가 나빠 제외된 참가자는 **0명**.

### 결과 2 — 활성 지도
- **양 조건 모두**: 측두·후두·두정·전두에서 HbO 유의 증가. **사회 조건 최대 효과: 우측 posterior STS(화살표 A)와 좌측 TPJ(B)**, HbO↑·HbR↓ 동반.
- **비사회 조건**: 측두에서 더 넓은 범위(특히 우측 전방 측두 초점, C), 후두 활성도 더 넓음(D), 내측 후두에서만 HbR 감소 동반. 우측 하전두회 HbO 증가가 더 넓음(E·F). **좌측 하전두회는 양 조건에서 유의 감소**.
- **사회 조건에만**: 양측 **내측 전두회** HbO 증가(G).
- **감각운동(중심앞·뒤이랑) 역전 반응**: HbO 감소 + HbR 증가(H), 사회 조건에서 더 넓음. pre-central seed에서 HbO 최저점 약 10–11 s.
- 조건 간 paired t: 비사회 > 사회가 전두·후두·하측두의 넓은 영역; 반대로 **사회 > 비사회는 우측 pSTS의 작은 영역에서만** 유의했다.
- seed 시간 경과: 측두는 양측 정형 HRF(HbO 정점 좌 약 13 s, 우 약 12 s); 후두는 HbO↑지만 뚜렷한 HbR↓ 없음; 하전두는 사회 조건에서 뚜렷한 반응 없음, 비사회에서는 반응.
- 기저선 시작 시점으로 다시 평균하자 운동 seed에서 **정형 활성**이 나타남 → 역전 반응은 **기저선 중 보채며 움직임 → 실험 조건 시작 시 주의 집중으로 움직임 감소**의 결과로 해석.

### 저자의 결론
- 깨어 있는 영아의 **피질 전역 활성을 스캐너 밖에서** 지도화하는 것이 가능하다. pSTS–TPJ의 사회 선택성(공간적으로 더 국소적)이 재현되었고, 비사회 자극은 피질 전반에 더 넓은 반응을 냈다.
- 전망: 4–6개월 pSTS–TPJ 저활성이 이후 자폐 진단과 연관된다는 선행(Lloyd-Fox 2018)처럼, 전두·후두까지 포함한 **전역 지표로 신경발달 질환을 조기 예측**하는 임상 응용.

### 한계·내부 불일치
- 저자 명시: 평평한 tile이라 **머리카락이 광로를 막을 위험**(light guide 미사용), 블록 평균 + 사전 정의 창은 반응 모양을 반영하지 못함, **GLM 미사용**(영아용 정형 HRF 파라미터 필요), 일부 seed에서 20 s까지 기저선으로 돌아오지 않음(기저선이 짧음), 평균 MRI라 고랑(sulcus) 수준 매핑 불가, 캡 회전 추정에 가정 필요.
- **탈락률 서술 불일치**: 결과에서는 8/24(33%) 제외가 "영아 fNIRS에서 **전형적인** 수준"이라 하고, 논의에서는 "영아 fNIRS 평균 제외율보다 **낮다**"고 한다.
- "데이터 품질 때문에 제외된 참가자 0명"이라 하지만 **캡 고정 불량 3명·tile 연결 끊김 3명**은 장비/착용 문제로 따로 분류되어 있다.
- 참가자 간 **샘플링 속도·채널 수가 다르다**(처음 5명 4.17 Hz·13,068 채널, 나머지 8.33 Hz·5,544 채널).
- 분석 창(11–15 s)을 **데이터를 보고** 골랐다.
- 짧은 간격 채널을 갖췄지만 **short-separation 회귀를 하지 않았다** — 다중 간격의 이점이 재구성의 깊이 분해에만 쓰였다.
- 이해충돌: 프로토타입이 Gowerlabs 기술이며 일부 저자가 소속. 참가자 데이터는 윤리 승인상 공개 불가(코드는 DOT-HUB GitHub 공개).

## 관련 페이지
- [[gervain-2023-using-functional-near-infrared-spectroscopy]] — "wearable 고밀도 DOT가 SNR을 높이고 영아 배제율을 낮췄다"는 추세의 소개(Frijia 2021 인용). 본 논문은 그 다음 단계(전두~후두 전체).
- [[greenhalgh-2026-cross-paradigm-fnirs-brain-activity]] — 같은 Lloyd-Fox 계열의 사회 선택성(음성 vs 비음성) 패러다임을 1개월 영아·Gambia/영국에 적용한 후속. 공저자 Blanco·Bulgarelli 겹침.
- [[wu-2022-rapid-learning-of-a]] — 같은 영아 광학 영상이지만 52채널 신생아 연구. 채널 수와 커버리지 차이를 비교해 볼 것.
- [[yucel-2021-best-practices-for-fnirs]] — 영아 short-separation 최적 거리(4–5 mm)와 GLM 권고. 본 논문은 10 mm 채널이 있으나 회귀에 쓰지 않았다.
- [[von-luehmann-2020-using-the-general-linear]] — 저자들이 미래 과제로 꼽은 GLM 기반 분석의 방법론.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 기저선 중 움직임·각성 변화가 대조 조건을 오염시킨 본 논문의 감각운동 "역전 반응"은 전신 생리·행동 상태를 함께 기록해야 할 이유의 예.
- [[concept-fnirs]] — fNIRS/HD-DOT hub.
