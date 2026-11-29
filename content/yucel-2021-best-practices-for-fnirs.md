---
title: "Best practices for fNIRS publications (Yücel 2021)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2021 Neurophotonics. Best practices for fNIRS publications.pdf"
authors: [Meryem A. Yücel, Alexander v. Lühmann, Felix Scholkmann, Judit Gervain, Ippeita Dan, Hasan Ayaz, David Boas, Robert J. Cooper, Joseph Culver, Clare E. Elwell, Adam Eggebrecht, Maria A. Franceschini, Christophe Grova, Fumitaka Homae, Frédéric Lesage, Hellmuth Obrig, Ilias Tachtsidis, Sungho Tak, Yunjie Tong, Alessandro Torricelli, Heidrun Wabnitz, Martin Wolf]
year: 2021
journal: "Neurophotonics 8(1):012101 (Jan–Mar 2021; published online 2021-01-07, corrected 2021-01-13). DOI: 10.1117/1.NPh.8.1.012101"
---

> [!takeaway] 연구 방향 관점의 핵심
> Society for fNIRS가 모은 22명 합의로 만든 **fNIRS 논문 보고 체크리스트**(Table 1). 인간 섭식·음식 cue·[[concept-digital-therapeutics|DTx]]·[[concept-transcranial-electrical-stimulation|비침습 자극]] 효과를 [[concept-fnirs|fNIRS]]로 잴 때 설계 단계부터 바로 쓸 항목은 다음과 같다.
> - **설계**: 조건마다 여러 번 반복하고, **조건 순서와 ISI를 pseudo-randomize**해 호흡 같은 생리 리듬이 자극 블록에 맞춰지지 않게 한다(규칙적 간격은 위양성을 늘린다). 지시문·보상·피드백·조명·설치 시간처럼 **동기·주의를 바꾸는 조건을 모두 기록**한다. 원문 예시는 명시적 학습 지시 vs 암묵적 노출이고, 음식 cue 연구로 옮기면 공복 여부나 "평가하라 vs 그냥 보라" 같은 지시가 이 범주에 들어간다(원문은 섭식을 다루지 않음).
> - **장비·전처리**: 성인에서 **long-separation 채널만 쓰고 생리 처리를 하지 않은 결과는 보고하지 말라**고 권고한다. short-separation(<15 mm, 성인 최적 8 mm)과 심박·호흡·혈압·CO₂·피부전도 같은 **전신 생리 동시 측정(SPA-fNIRS)**을 권한다. 원문은 정서·신체 활동이 만든 두피 혈류가 위양성과 "좋아 보이는" 분류 정확도를 낳는다고 경고하는데, 음식 cue·각성 조작은 바로 이런 자율신경 반응을 일으키기 쉬운 조작이다.
> - **통계·보고**: HbO와 HbR을 **둘 다** 보고하고, 다채널이면 다중비교를 보정하며, 효과 크기·신뢰구간을 쓰고, null 결과와 탐색적 분석을 구분해 보고한다. 분류기(디코딩)를 쓰면 **GLM·채널 선택까지 교차검증 안에** 넣는다.

# Best practices for fNIRS publications

- **저널/연도**: Neurophotonics 8(1):012101 (2021년 1–3월호). 2020-11-25 접수, 2020-12-02 수락, 2021-01-07 온라인 게재(2021-01-13 정정). CC BY 4.0.
- **소속**: Society for Functional Near-Infrared Spectroscopy가 조직한 분야 리더 22명(Boston University Neurophotonics Center, MGH Martinos, UCL, Washington University, Zurich, Paris, Tokyo, Montreal, KBSI 등). 공동 제1저자 Meryem A. Yücel · Alexander v. Lühmann. 교신 Meryem A. Yücel. NIH R24NS104096 지원.

## 한 줄 요약
fNIRS 연구가 늘고 방법이 다양해지면서 보고 방식이 제각각이라 해석·재현이 어려워졌다는 문제의식에서, **논문 구조(제목–초록–서론–방법–결과–고찰–참고문헌–보충자료)를 따라 무엇을 보고해야 하는지** 권고를 정리하고, 저자 원고 준비와 심사자 평가에 쓰는 **절별 체크리스트(Table 1)**와 **용어 표(Table 2)**를 제시했다. 저자들은 이것이 "표준"이 아니라 "best practice"라고 명시한다.

## 핵심 내용

### 배경 — 왜 보고 지침이 필요한가
- fNIRS는 비침습·휴대형 뇌영상으로 실험실과 실생활 모두에서 쓰인다. 1977년 Jöbsis가 과호흡에 따른 뇌 산소화 변화를 처음 측정한 뒤, 상용 장비 보급과 함께 지난 20년간 연구량이 급증했다.
- 그 결과 **방법·자료처리·통계가 매우 다양해졌고**, 불충분한 보고가 심사를 방해하고 재현성을 떨어뜨린다. 분석 파이프라인 차이가 결과를 바꾸는 문제는 fMRI 쪽에서도 제기됐다.
- 범위: 장비 관련 지침은 **CW-NIRS 중심**이고 FD-NIRS·TD-NIRS·DCS는 짧게만 다룬다.

### 제목·초록·서론 (§2)
- **제목**: 짧고 구체적으로, 물음표·콜론·하이픈 없이, "방법을 설명하는 제목"보다 **"결과를 설명하는 제목"**(Paiva 등: 이런 제목이 인용·조회가 더 많다).
- **초록**: 본문처럼 Introduction·Aims·Methods·Results·Conclusion 구조로. Methods에는 설계/자극, 표본 크기, 관심 뇌 영역, 주요 처리·통계 단계. Results에는 관심 영역의 혈역학 변화와 유의성 같은 핵심 수치. 초록의 수치는 본문과 일치해야 한다.
- **서론**: (1) 연구 질문 (2) 관련 문헌과 공백 (3) 동기 (4) 가설·예측 (5) 방법 요약 (6) 구체 목표. fNIRS 기초 검증 논문을 매번 인용할 필요는 없다. 해당하면 **다른 영상법 대신 fNIRS를 쓴 이유**를 밝힌다. 목표는 결론과 대응해야 한다.

### 방법 — 재현 가능하게 (§3)
방법 절에는 그림으로 (1) 측정 장면(원본 사진 또는 그림) (2) 머리 위 optode 배열·채널 구성 (3) 실험 프로토콜 도식 (4) 선택적으로 관심 영역에 대한 **sensitivity analysis**를 넣는다. 처리 파이프라인이 복잡하면 입출력이 표시된 **블록 다이어그램**을 권한다.

**참가자 (§3.1)**
- 인원, 평균 연령과 변동(신생아는 시간, 영아는 월·일 단위), 성별, 포함·제외 기준, 필요하면 손잡이·민족·사회경제적 지위. **fNIRS 신호 품질은 머리카락 색·굵기·밀도에 좌우**되므로 편향된 참가자 선택은 일반화를 해친다.
- 임상군: 발병 후 기간, 병변 원인, 임상 소견을 (보충) 표로. 빈혈 같은 혈액 지표는 예상 밖 결과를 낼 수 있어 보고를 권한다.
- 분석에서 빠진 참가자가 있으면 최종 표본의 인구통계와 배제 기준을 보고하고, **배제 기준을 처리 과정의 어느 시점에, 일괄 적용했는지 사례별로 적용했는지** 밝힌다. IRB 이름·동의 절차·임상시험 등록 링크.
- **표본 크기**: 고정 규칙은 없다. power analysis(관례상 1−β = 0.8, α = 0.05) 시 표본 크기, power, α, 근거가 있는 효과 크기(선행연구·pilot), 검정 방법, 사용한 도구 인용을 보고.

**실험 설계 (§3.2)**
- fNIRS 신호는 생리 혼입이 지배적이라 **조건마다 거의 항상 여러 번 반복**해야 반응을 분리할 수 있다. block averaging을 쓰려면 HRF의 시간 특성상 자극 간격에 하한이 생긴다.
- **자극과 시간적으로 상관된 생리 혼입**: 블록을 규칙적 간격으로 제시하면 호흡 패턴이 블록에 맞춰져 위양성이 늘 수 있다. **조건 순서와 ISI 길이를 pseudo-randomize**해 기대 효과를 줄인다.
- 대부분의 패러다임은 block design, event-related design, resting-state(연결성) 중 하나. resting-state는 기록 시간, 환경(조명·소리·눈 뜸/감음·시야의 물체·화면), 지시문으로 기술한다.
- block/event-related에는 자극, 조건 수, 조건당 블록·시행 수, 제시 순서, 블록·시행 길이, 블록·시행 간 간격을 보고하고, 타이밍과 자극 예시 그림을 넣는다(Fig. 1은 n-back 예: 30블록, 블록 간격 15 s, 블록당 15시행, 지시 2 s, 글자 0.5 s, 시행 간격 1.5 s).
- **지시·훈련·상호작용**: 명시적 학습 지시와 암묵적 노출은 서로 다른 주의·동기·학습 기전을 부를 수 있다. 응답 시간 제한, 명시/암묵 과제, 과제 목적 설명, **피드백·보상**, 긴 설치 시간·어두운 조명·주변 방해 같은 조건을 보고한다.

**장비와 측정 (§3.3)**
- 장비 사양 보고 항목: (1) 제조사·버전 (2) 작동 모드(CW·FD·TD) (3) 파장 수와 파장 (4) 조사량(irradiance) 또는 평균 출력(ANSI·IEC-60825 안전 기준 준수) (5) 샘플링 속도, optode 수·종류와 채널 수, source–detector 거리 (6) 농도 변환 방법. mBLL의 가정(산란·수분 고정)과 extinction coefficient·DPF, 영아 종단 연구처럼 **DPF가 변할 때의 처리**도.
- **optode 배열**: source·detector 위치 수, 채널 수, source–detector 거리 분포를 담은 배열 그림, 가능하면 착용 사진(Fig. 2 예: 전전두에 source 12/detector 14, 34채널, 30 mm 간격, AtlasViewer 민감도 지도).
- **정합**: nasion·inion·preauricular point, EEG 10-20/10-10/10-5 기준점으로 위치를 기술. 채널 민감도를 gyrus 이름·Brodmann area·MNI·Talairach 좌표나 피질 민감도 지도로 보고하고, 그 해부 위치를 어떻게 정했는지(atlas 기반이면 출처와 한계, 개인별이면 3D 위치측정 시스템·neuro-navigation·photogrammetry와 optode 위치 분산)를 밝힌다.
- **장비 개발 논문**: 하드웨어 블록도, 소프트웨어 흐름도, 광원·검출기 종류, 채널 간 crosstalk 방지(time/frequency multiplexing), 가능하면 회로도. 단위면적당 출력(예: 0.2 W/cm²)과 눈·피부 노출 안전 기준. 의료기기 규격 **IEC 80601-2-71**, 전기안전 인증(UL·CE·PSE·CCC), 임상 배치 시 FDA·EU MDR·PMDA·NMPA 승인. **phantom 기반 성능 평가**(MEDPHOT, BIP, nEUROPt 프로토콜: contrast, CNR, 측면 해상도, depth sensitivity)와 phantom 종류·광학/기하 변수·배치·결과 보고. 응용 연구도 정기 품질 점검을 보고한다.

**전처리 (§3.4)** — Fig. 3에 기본 전처리 단계 개요(모든 단계가 늘 필요한 것은 아님).
- **신호 품질·채널 배제**: 장비 기원은 "noise", 생리·움직임 기원은 "confounding signal"로 구분. 단순 SNR 점검 또는 채널별 **심박 성분 power**(샘플링이 10 Hz 정도로 충분하면 심박은 optode–두피 접촉의 좋은 지표)로 점검하고, 배제 기준(예: SNR > 20 dB, cardiac power 임계값)을 보고. 채널마다 탈락 참가자가 다르므로 **채널별 남은 참가자 수**를 보고한다.
- **용어 구분**: SNR은 장비 채널 품질(원시 광강도의 dc 성분 대 변동, SNR = 20 log10(μ/σ)), CNR·CBR은 추출한 혈역학 반응을 배경 혼입·잡음과 비교하는 지표로 전처리에 따라 달라진다. 혼용하지 말 것.
- **움직임 아티팩트**: spike·baseline shift. 해당 시행을 빼거나 보정 알고리즘을 쓰되, 탐지 임계값·보정 변수와 **남은 시행 수**를 보고하고 알고리즘 성능을 검증한다.
- **mBLL**: CW-NIRS에선 평균 경로길이를 모른다. (a) 문헌 DPF를 써서 몰 농도(예: μM)로 보고 — 서로 다른 거리 채널을 비교할 때 적합, (b) DPF 없이 농도×경로길이(예: μM·mm)로 보고 — 단일 거리일 때는 가능하나 다중 거리에는 한계. 같은 채널도 보정 없이는 **40 μM·mm**, DPF 6·거리 30 mm 보정 시 **0.22 μM**처럼 크게 달라지므로 방법·변수·**단위**를 명시한다.
- **전신 생리 혼입의 영향**: 빛은 피질보다 **두피 등 뇌 외 조직을 더 많이** 지난다. 주요 혼입원은 (1) PaCO₂, 전신 혈압, 심박·혈관 긴장도 변화(자율신경계) (2) 머리 움직임·이 악물기·눈썹 올리기에 따른 혈류 변화. 무시하면 **위양성과 위음성 모두** 생긴다 → 전신 변수를 동시에 재는 **systemic physiology augmented fNIRS** 권고([[scholkmann-2022-systemic-physiology-augmented-functional]]).
- **통계 검정 전략**: 연구 목표는 대개 (1) 과제 vs 기저선 (2) 과제 간 비교 (3) 뇌 안·뇌 간 신호 상관. fNIRS 잡음은 심박·호흡·혈압 때문에 **colored·상관된 잡음**이라 GLM의 백색·무상관 가정을 깬다 → GLM 전에 (1) prefiltering (2) prewhitening(자기회귀 모형으로 시간상관 추정 → generalized least squares) (3) precoloring(평활 행렬로 시간상관 추정; 불편추정이나 최대 효율은 아님) 중 하나 이상, 선택 방법을 명시.
- **필터·drift**: 저역통과 차단 주파수가 너무 낮으면 뇌 반응을 지운다(대개 **0.5 Hz 이상**). 고역통과가 너무 높으면 과제 블록 길이와 겹쳐 반응을 지운다(예: 0.05 Hz 고역통과 vs 20 s 자극). 필터 종류·차수·차단 주파수 보고(예: 3차 zero-phase Butterworth 0.01–0.5 Hz). IIR(Butterworth)은 zero-phase 보정이 필요해 오프라인 전용, FIR은 선형 위상이라 온라인에도 안전. 대안은 GLM에 drift regressor(예: 3차 다항식). **호흡과 Mayer wave는 HRF와 같은 주파수 대역이라 대역통과 필터로 뺄 수 없다.**

**생리 혼입 대응 전략 (§3.5)**
- 핵심 권고: **long-separation 채널만으로, 전신 생리를 고려한 전용 처리 없이 낸 결과는 보고하지 않는 것이 좋다** — 특히 뇌 외 조직이 두꺼운 성인. Fig. 4는 depth sensitivity와 전신 생리 영향에 따라 피질 신호를 잡을 가능성을 판정하는 체크리스트다. 가능성이 높은 경우: (1) 유의한 전신 생리 변화를 배제할 수 있을 때 (2) depth-sensitive multidistance 측정과 뇌 외층 간섭 제거 처리 (3) long-separation만 있더라도 뇌 외 조직 영향을 줄이는 전용 처리. short-separation이 없으면 **채널 수를 늘리거나 전신 생리를 추가 측정**하면 도움이 된다.
- **전략 1 — 장비·처리로 depth sensitivity 확보**: **short-separation 채널(<15 mm; 최적 성인 8 mm, 영아 4–5 mm)**은 주로 뇌 외층 혈류를 본다. 이를 long-separation 신호에서 회귀로 빼는 **short-separation regression**(Saager·Berger 개척; 최소제곱, adaptive·Kalman filter 등). 최근 유망한 방법으로 **GLM + temporally embedded CCA**([[von-luehmann-2020-improved-physiological-noise-regression]]). short-separation 회귀는 시행 간 변동을 줄이고 뇌 외층의 강한 변화 영향을 줄인다. 그 밖의 depth-sensitive 방식: multidistance(확산 이론·다거리 기울기), **DOT**(HD 채널로 깊이 분해), **TD-NIRS**(광자 도달 시간 — 늦은 광자가 더 깊이 다녀옴).
- **전략 2 — 깊이 정보 없이 신호처리**: 모든 채널 평균(또는 중앙값)의 **global component**를 빼거나, ICA·PCA 같은 blind source separation.
- **전략 3 — 전신 생리 측정 결합**: 심박, 호흡률·호흡량, 동맥 CO₂, 혈압, 피부전도를 GLM의 추가 regressor(또는 시간 지연 혼합)로 넣거나 fNIRS와의 관계를 직접 분석. 쓴 신호와 위상·시간 지연을 보고. **전략 2·3은 두피 혈관 구조의 이질성 때문에 뇌 활동을 지우거나 전신 성분을 덜 지울 위험**이 있다.

**분석·통계 (§3.6)**
- **HRF 추정 — block averaging vs GLM**: block averaging은 HRF 모양에 사전 가정이 없고, GLM은 혼입 요인을 자극 반응과 함께 모델링해 **덜 편향된 HRF**를 준다. GLM 보고에는 모든 regressor와 변수, 가중치 추정법(예: "Gaussian 기저함수 표준편차 0.5 s, 간격 0.5 s, OLS 적합" — [[von-luehmann-2020-using-the-general-linear]]의 설정과 같음), **최종 분석에 들어간 시행 수**.
- **HRF regressor 선택**: 고정 canonical shape(gamma 변형)는 모양을 미리 알 때 통계 검정력이 높고, 고정 모양을 쓰면 정당화가 필요하다. 집단·패러다임·영역에 따라 모양을 모르면 고정 모형은 검정력 손실·편향을 낳으므로 **유연한 기저함수 모형**이 낫다.
- **일반 통계**: 주장마다 통계 근거, **효과 크기와 신뢰구간**(표본 크기와 무관해 연구 간 비교에 유리) 강력 권고, 표·그림 활용.
- **GLM 통계**: 잔차에 시간상관이 있으면 prewhitening/precoloring을 쓴 GLS. 단일 contrast는 t, 다중 contrast는 F. contrast에 들어간 regressor와 검정을 기술. 2차(집단) 분석은 fixed/random/mixed effects 중 무엇인지 명시 — random effects는 개인 내·개인 간 변동을 모두 반영해 모집단 추론이 가능.
- **다중비교**: 사전 지식으로 정한 단일 채널·ROI면 미보정 p 가능. 여러 채널·영역·네트워크면 Bonferroni, Holm, FDR, effective multiplicity, random field theory(보간 지형도에 적합), permutation 중 선택하고 **p값에 보정 종류 표기**, cluster 기반이면 cluster 크기 임계값과 보정 p.
- **임상군**: 집단 차이가 개인 진단·치료 지침으로 바로 이어지지는 않는다. 병리는 신경 신호(뇌전증)·혈관 반응(뇌졸중)·**신경혈관 결합**(치매)을 바꿀 수 있고, 위축(CSF 증가)·출혈처럼 조직 광학 특성도 바꾼다. (1) 수행 저하가 활성 저하로 보일 수 있으니 **수행·행동을 분석에 넣거나 보고** (2) 중증도·병변 위치·동반질환·병전 수행 보고와 분석 통합 (3) 같은 참가자의 비이환 영역을 참조 체계로.
- **발달 연구**: 시행이 적고 움직임이 많다. 보정 방법을 쓰되 보정에 쓸 데이터 품질이 충분해야 하고, 배제를 쓰면 기준·배제량·수동/자동 여부를 문서화. 영아는 머리가 작고 두개골·조직이 얇아 피질 가시성은 더 좋다. 연령에 맞는 설계와 attention getter.
- **연결성**: 상관 지표(Spearman, lagged correlation, mutual information, entropy, phase locking, wavelet coherence 등), 주파수 대역(예: 0.009–0.10 Hz), 전처리, 원시 신호인지 HbO/HbR인지, 반구 내/간, ROI 내/간, dynamic이면 창 길이·step(예: 100 s 창, 5 s step), Fisher z 변환·임계값·다중비교. 대역을 바꾼 sensitivity analysis 권장. **성인에서는 두피 혈관의 좌우 대칭이 long-separation 채널 간 높은 상관을 만들 수 있다** — 가장 믿을 만한 해법은 DOT·TD-NIRS 같은 깊이 분해 장비. 가까운 두 채널은 같은 피질을 일부 공유해 **가짜 연결성**을 보일 수 있고, fNIRS는 깊은 피질을 보지 못한다는 점을 고찰에 적는다.
- **영상 재구성(DOT)**: y = Ax. 보고 단계: (1) 머리 해부(개인 MRI 또는 잘 맞는 atlas) (2) 조직 분할 (3) mesh 생성(조직 수·광학 특성) (4) 배열 정합(전자기 위치측정 또는 10-20 기준) — 정합 오류는 엉뚱한 뇌 영역 결과로 직결 (5) Monte Carlo(TOAST++, MCX) 또는 확산 근사(NIRFAST)로 민감도 행렬 (6) 정규화 역변환(Tikhonov, spatially variant, total variation, elastic net). 소프트웨어 예: NeuroDOT, AtlasViewer, NIRS-SPM, NIRSTORM.
- **단일시행·기계학습**: 분류기는 판별 가능한 모든 변화와 아티팩트를 이용한다. **정서·신체 활동이 만든 두피 혈류 같은 비신경 성분은 위양성과 높은 판별력을 낳지만 통제된 패러다임 밖에서는 디코딩 성능을 급감**시킨다. 학습 중 모든 통계 추론은 훈련 세트에만 — 분류기뿐 아니라 **데이터 기반 채널·특징 선택, 회귀자·필터 학습**까지. 자동 변수 선택이 있으면 nested CV, GLM으로 HRF 모양을 학습하면 **GLM을 CV 안에** 넣어야 하며, 전체 데이터에 GLM·필터를 먼저 적용하면 무효([[von-luehmann-2020-using-the-general-linear]]). 분류기 가중치의 생리적 해석 노력도 보고.
- **다중모달**: 결합 이유는 대개 (1) 혈역학·산소화 정량 향상(fMRI·DCS·CCO와 결합해 CMRO₂ 등) (2) EEG로 잡는 일시적 사건(뇌전증 방전, 수면) 시점의 뇌 활동 (3) BCI와 **비침습 뇌자극 중 실시간 모니터링** (4) 복잡한 인지 과정의 동시 기록. 시간 동기화 방법, 센서 정합(neuro-navigation), 설치 그림, fMRI 내 광섬유 유도, EEG와의 montage(통합 센서·최적 배치·광섬유 접착), **TMS·MEG·fMRI 동시 측정 시 센서 두께**(TMS 코일을 두피에 가깝게 두려고 low-profile 센서) 보고.

### 결과 보고 (§4)
- **HbO와 HbR 둘 다** 시각화하고 통계(예: t값)를 뇌/머리 template 위에 표시. 하나만 보고하면 정당화.
- APA 통계 표기(예: "mean ± SD: 20 ± 5 μM·mm; one sample t-test, t(23) = 2.5, p < 0.05, Cohen's d = 0.5").
- 채널·ROI별 평균 HbO/HbR **시간경과 그래프**(시간 특성과 데이터 품질을 보여 줌)에 **표준편차는 최소 요건**. 대비는 개별 점이 보이는 box plot·분포로. 기계학습이면 ROC, confusion matrix, 분포 산점도.
- 그림은 분석 도구(MATLAB·R·Python)로 만든 뒤 벡터 그래픽 소프트웨어로 마무리.
- 결과는 간결하되 완전하게. 이미 출판된 결과와 새 결과를 구분. 확증 편향을 막기 위해 **양성·null 결과 모두 보고**, **사전 계획 분석(사전등록 URL)과 탐색적 분석을 구분**.

### 고찰·결론·인용·공유 (§5–7)
- 선행연구(fNIRS·fMRI·EEG 등)와 비교. **상관과 인과를 혼동하지 말 것.** 강점·한계를 별도 절로(한계 예: 작은 표본, 장비, 혼입). 영유아처럼 뇌 민감도가 높은 집단이라도 short-separation 같은 독립 측정이 없으면 **생리 혼입의 영향을 고찰**해야 한다. 후속 가설 제시.
- 결론은 목표·결과와 일치, 체크리스트 기준 **3–5개 결론**. 결론을 먼저 정해 두면 일관된 원고가 된다.
- 인용은 원문과 내용이 일치하는지 최종본에서 재확인.
- **사전등록**(NITRC, GitHub, OSF, Figshare 등), **데이터·코드·자극 공유**, 완전한 비식별화(IRB 지침), 공통 포맷 **SNIRF**와 **BIDS** 호환 권장. 하드웨어/소프트웨어 공개 예: openNIRS/openfNIRS.

### 체크리스트 전문 정리 (Table 1)
원문 Table 1의 37개 항목을 절 번호 순서대로 옮겼다(질문은 요약 번역). 오른쪽 열은 **이 위키의 적용 메모**로, 원문 내용이 아니라 섭식·음식 cue 실험에 옮길 때의 해석이다.

| 영역 | 절 | 체크 질문 | 섭식·음식 cue 적용 메모 |
|---|---|---|---|
| 제목·초록·서론 | 2.1.1 제목 | 짧고 구체적이며 결과를 알려 주는가? | |
| | 2.1.2 구조화 초록 | 핵심 정보를 동기 부여 방식으로 썼나? 더 줄일 수 있나? 본문 구조와 같나? 초록·본문 수치가 일치·완전한가? | |
| | 2.2.1 범위·맥락·의의·목표 | 범위·맥락·의의가 서 있나? 선행연구를 제대로 기술·인용했나? 목표와 가설이 명확한가? | fMRI 대신 fNIRS를 쓴 이유(실제 식사 장면·휴대성 등)를 적는다 |
| 참가자 | 3.1.1 인간 참가자 | 인구통계·임상 특성을 모두 기술했나? 참가자·데이터 포함/배제 기준이 명확한가? 윤리 절차와 IRB 승인? 제외된 참가자를 공개·정당화했나? | BMI·공복 시간·식이 제한 같은 섭식 관련 특성; 머리카락 특성이 신호 품질에 영향 |
| | 3.1.2 표본 크기·power | (효과가 없을 때) power analysis를 했나? 표본·power·α·효과 크기 선택을 보고·정당화했나? 사후 power analysis로 필요한 표본을 제시할 수 있다 | |
| 실험 설계 | 3.2.1 실험 설계 | 모든 연구: 기록 시간, 환경(조명·소리·시야의 물체/화면). block/event: 조건 수, 조건당 블록·시행 수, 제시 순서, 블록·시행 길이, 간격. 자극 타이밍 도식과 자극 이미지 | 음식/비음식 사진 예시와 타이밍 도식; 순서·ISI pseudo-randomize |
| | 3.2.2 지시·훈련·상호작용 | 보상·지시·피드백을 명확히 기술했나? 수행에 영향을 줬을 실험 조건은? | 공복/포만 상태, "먹고 싶은 정도 평가" vs 수동 시청 지시, 실제 음식 보상 여부 |
| 장비·측정 | 3.3.1 장비·측정 변수 | 시스템, 파장, 샘플링 속도, 채널 수 등 측정 설정을 충분히 기술했나? | |
| | 3.3.2 optode 배열·캡·목표 영역 | 배열 설계, 캡, 목표 뇌 영역 기술이 완전한가? | 목표 영역(예: 전전두)의 sensitivity 지도와 정합 방법 |
| | 3.3.3 장비 개발 논문 | 하드웨어·소프트웨어 성능과 검증 단계? 구조와 핵심 부품(광원·검출기·multiplexing)? 따른 표준·안전 규정(최대 허용 피부 노출)? 개발 논문은 phantom 성능 평가, 응용 연구는 정기 품질 점검을 보고했나? | |
| 전처리 | 3.4.1 신호 품질·채널 배제 | 채널 품질을 어떻게 점검했고 불량 채널을 배제했나? | 채널별 남은 참가자 수 |
| | 3.4.2 움직임 아티팩트 | 움직임 아티팩트를 어떻게 찾고 제거했나? | 씹기·삼키기·말하기가 있는 실제 섭취 과제는 아티팩트가 많다 |
| | 3.4.3 mBLL | 농도 도출의 가정·변수·모형은? 추정 오차를 어떻게 보정했고 단위는? | |
| | 3.4.4 전신 생리 혼입 | fNIRS 신호 변화를 이루는 여러 생리 과정을 어떻게 구분했나? 가능한 생리 혼입 요인을 모두 고려했나? | 음식 cue에 따른 심박·혈압·호흡 변화; 원문이 혼입원으로 든 **이 악물기**도 섭취 과제에서 생김 |
| | 3.4.5 통계 검정·혼입 제거 전략 | 전체 전처리와 통계 전략을 명확히 밝혔나? | |
| | 3.4.6 필터·drift | 관심 대역 밖 혼입을 어떻게 다뤘나(고/저역 필터, GLM drift)? | cue 블록 길이와 고역 차단 주파수가 겹치지 않게 |
| 생리 혼입 전략 | 3.5.1 측정 신뢰도 향상 전략 | 생리 혼입과 뇌 외 조직 변화를 어떤 전략으로 보정했나? 혼입을 어떻게 찾고 분리했으며 위양성/위음성 가능성을 어떻게 줄였나? | |
| | 3.5.2 전략 1: depth sensitivity | depth sensitivity를 어떻게 얻었나? multidistance면 거리는? 어떤 처리로 생리 성분을 뺐나? 한계 논의는? | short-separation 8 mm(성인)을 목표 영역마다 |
| | 3.5.3 전략 2: 깊이 정보 없는 처리 | multidistance가 없으면 어떤 처리로 생리 성분을 줄였나? 한계 논의는? | |
| | 3.5.4 전략 3: 전신 생리 측정 결합 | 어떤 생리 신호를 썼나? 관련 변수·단계를 충분히 기술했나? | 심박·호흡·피부전도 동시 기록 → GLM regressor |
| 분석·통계 | 3.6.1 HRF 추정 | HRF 추정에 쓴 유효 시행 수는? GLM이면 어떤 혼입 regressor를 어떻게 모델링했고 가중치를 어떻게 추정했나? | |
| | 3.6.2 HRF regressor 선택 | HRF를 어떻게 모델링했나(모양·함수·변수)? 고정 모양이면 정당화는? | cue 반응 모양을 모르면 유연한 기저함수 |
| | 3.6.3 일반 통계 | 어떤 검정을 했고 분포 가정·자유도·p 등을 보고했나? 효과 크기는? | |
| | 3.6.4 GLM 결과 통계 | 관심 효과와 혼입을 설명하려 GLM에 넣은 regressor는? 1·2수준 가설 검정의 모형·방법은? | |
| | 3.6.5 다중비교 | 여러 영역/voxel/네트워크면 family-wise error를 보정했나? 어떤 방법으로? | |
| | 3.6.6 임상군 | 임상 변동과 행동·신경·혈관 반응의 예상 변화를 해석에 고려했나? | 비만·섭식장애군: 수행·임상 변수를 분석에 포함 |
| | 3.6.7 발달 연구 | 발달군의 큰 잡음·아티팩트를 어떻게 다뤘나? 배제 절차를 문서화했나? | |
| | 3.6.8 연결성 | 어떤 상관 지표를 썼나? 통계 임계값은 어떻게 정했나? | |
| | 3.6.9 영상 재구성 | 어떤 머리 해부를 썼고 optode–머리 정합은? 분할 조직 종류, mesh 생성, 조직별 광학 특성, 민감도·재구성 모형은? | |
| | 3.6.10 단일시행·기계학습 | 분류기 가중치·출력을 해석하려는 노력은? 훈련·테스트 크기와 (hyper)parameter 선택? 학습된 필터·회귀자·GLM까지 훈련/테스트를 엄격히 분리했나? 교차검증 종류는? | 음식 cue 디코딩은 자율신경 성분이 정확도를 부풀릴 수 있다 |
| | 3.6.11 다중모달 | 센서 공동 배치·위치측정·정합을 충분히 기술했나? 데이터 융합·다중모달 분석 방법은? | tES·TMS와 동시 측정 시 시간 동기화·센서 두께 |
| 결과 | 4.1 그림·시각화 | 측정 설정, 배열 구성·배치, 프로토콜을 시각화했나? sensitivity analysis? 복잡한 파이프라인의 블록도? 뇌 지도와 시간경과 둘 다? 해부 위치 연결? **HbO와 HbR 둘 다**? 고차 통계(분포) 시각화? | |
| | 4.2 간결한 서술·엄밀성 | 간결·체계적인가? 확증 편향을 줄이려 무엇을 했나? 음성 결과를 보고했나? | |
| 고찰·결론·공유 | 5.1 고찰 | 관련 결과를 모두 논의했나? 제시하지 않은 결과에 기댄 논의는 없나? **생리 혼입의 주의점**을 충분히 다뤘나? 선행연구와 비교했나? 강점·약점? 다음 단계? | |
| | 5.2 결론 | 주요 결과를 요약하는 3–5개 결론인가? 의의를 담았나? 결과에 근거했나? | |
| | 6.1 인용 | 원문을 인용한 모든 문장이 원문 내용과 일치하나? | |
| | 7.1 사전등록·데이터·코드 공유 | 결과 재현용 데이터·코드를 공개했나? SNIRF 같은 공통 포맷인가? | |

### 용어 표 (Table 2) 요지
- **Channel**: 시스템이 기록할 수 있는 독립 측정 영역. 같은 optode 쌍에서 나온 시계열(다른 파장, HbO/HbR)은 **같은 채널**.
- **DPF**: source–detector 기하 거리와 전체 표본 영역 내 평균 광경로를 잇는 배율(산란으로 늘어난 경로 반영). **Mean pathlength** = 거리 × DPF.
- **Partial pathlength / partial pathlength factor**: 관심 조직(활성 영역) 안에서만의 경로와 그 배율.
- **Partial volume effect**: 혈색소 변화가 전체 표본 영역이 아니라 국소에서 일어나 농도 변화가 **과소추정**되는 현상. **Partial volume error**: 그 효과가 파장마다 달라 **역전된 trace**가 나올 수 있는 오류.
- **Frame**(모든 채널의 동시 표본 1개), **frame rate**(Hz), **sampling rate**(채널당 초당 표본 수), **time multiplexing**(채널을 하나씩 또는 묶음으로 켬), **frequency multiplexing**(광원을 서로 겹치지 않는 주파수로 변조).

### 한계와 성격
- 실험 데이터가 없는 **합의 기반 권고 논문**이다. 저자들은 지침이 "표준이 아니다"라고 하고, 참여 집단도 "대표적이지만 망라적이지 않다"고 밝힌다.
- 장비 지침은 CW-NIRS 중심이다.
- Fig. 4(피질 신호 가능성 판정 체크리스트·방법론 요인)는 그림으로만 실려 있어 이 페이지에는 본문 설명만 옮겼다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 체크리스트는 hub의 "방법론 기준" 축.
- [[von-luehmann-2020-using-the-general-linear]] — 같은 Boston 그룹(von Lühmann·Yücel)의 GLM + short-separation 단일시행 분석. 본 논문 §3.6.1의 GLM 보고 예시(Gaussian 0.5 s)와 §3.6.10의 "GLM을 교차검증 안에" 권고가 그 논문의 처방과 같다.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — §3.5.2가 "최근 유망한 방법"으로 든 GLM + temporally embedded CCA.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — §3.4.4·§3.5.4가 권고한 전신 생리 동시 측정(SPA-fNIRS)을 정식화한 후속 논문.
- [[kirilina-2012-the-physiological-origin-of]] — 과제 유발 전신 아티팩트의 생리적 기원. 본 논문이 long-separation 단독 보고를 말리는 이유의 근거 쪽.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 같은 제1저자의 재현성 연구. 파이프라인·연구자 경험에 따라 결과가 갈린다는 점이 이 보고 지침의 동기를 실증한다.
- [[wu-2022-rapid-learning-of-a]] — 신생아 fNIRS 연구. §3.6.7(발달 연구: 적은 시행, 많은 움직임, 배제 절차 문서화)과 short-separation 영아 최적 거리 4–5 mm 항목을 대어 볼 사례.
- [[concept-cue-reactivity]] — 음식 cue 반응을 fNIRS로 잴 때 §3.2(순서·ISI pseudo-randomize, 지시·동기 조건 보고)와 §3.4.4(자율신경 혼입)가 바로 걸린다.
- [[concept-transcranial-electrical-stimulation]] — §3.6.11이 다중모달 동기의 하나로 "비침습 뇌자극 중 실시간 모니터링"을 들고, 자극 장비와 함께 쓸 때 센서 두께·동기화 보고를 요구한다.
- [[concept-digital-therapeutics]] — 실생활·휴대형 측정에서 생리 혼입과 움직임 아티팩트 보고 기준이 그대로 적용된다.
- [[cooper-2012-a-systematic-comparison-of]] — 움직임 아티팩트 사후 보정법 비교(합성 HRF): spline이 MSE, wavelet이 CNR 최고, 시행 배제는 이득 없음.
- [[gerloff-2024-nireject-toward-automated-bad]] — bad channel 자동 탐지(NiReject)와 보고 카드. 최다 인용 100편 중 68%가 채널 배제를 보고하지 않음.
- [[gemignani-2023-reproducibility-of-infant-fnirs]] — 영아 fNIRS 23개 연구 메타분석: 전처리를 통일하면 lab 간 효과가 재현.
- [[collins-jones-2024-whole-head-high-density-diffuse-optical]] — 영아 머리 전체 wearable [[concept-diffuse-optical-tomography|HD-DOT]]. SS 회귀·GLM 없이 분석한 사례.
- [[stute-2025-the-fnirs-glossary-project-a]] — fNIRS 용어 322개 합의 정의(glossary).
- [[luke-2025-nirs-bids-brain-imaging-data]] — NIRS-BIDS 데이터 저장·공유 표준(BIDS v1.8.0, SNIRF). 채널 = 파장 하나 정의는 다른 문헌과 다름.
- [[kawaguchi-2025-phantom-for-standardization-in-functional]] — IEC 80601-2-71 표준 phantom 구현. 장비 간 HbO/HbR 절대값은 직접 비교 불가.
- [[markow-2025-ultra-high-density-imaging]] — UHD-DOT(6.5 mm): 배열 밀도가 해상도·디코딩을 바꾼다는 정량 근거.
- [[pinti-2020-the-present-and-future-use]] — 인지신경과학용 fNIRS 입문·전망 리뷰: 자연 상황 PFC 측정과 hyperscanning.
- [[yucel-2025-quantifying-the-impact-of-hair]] — 같은 제1저자의 후속. 참가자 머리카락·피부 메타데이터 표준과 집단별 채널 탈락 편향.
- [[huppert-2006-a-temporal-comparison-of-bold]] — HbO·HbR을 모두 보고해야 하는 근거: BOLD와 짝이 되는 것은 HbR(R = 0.98).
