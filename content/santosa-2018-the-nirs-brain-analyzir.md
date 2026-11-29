---
title: "The NIRS Brain AnalyzIR Toolbox (Santosa 2018)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2018 Algorithms. The NIRS Brain AnalyzIR Toolbox.pdf"
authors: [Hendrik Santosa, Xuetong Zhai, Frank Fishburn, Theodore Huppert]
year: 2018
journal: "Algorithms 11(5):73 (2018-05). DOI: 10.3390/a11050073 (HHS author manuscript, PMC 2024-07-02)"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 인간 섭식·[[concept-digital-therapeutics|DTx]] 연구에 [[concept-fnirs|fNIRS]]를 들일 때 **분석 소프트웨어를 고르는 문제**에 대한 1차 자료. AnalyzIR(Huppert lab, MATLAB, 오픈소스)의 핵심 주장은 "**전처리로 아티팩트를 지우기보다, 아티팩트에 강한 통계 모형(AR 사전백색화 + robust 가중회귀 = AR-IRLS)으로 위양성을 통제하라**"는 것이다. 예시 시뮬레이션에서 OLS는 p = 0.05라고 보고했지만 실제 위양성률이 30%에 가까웠다. 쓸 만한 기능: 반응시간·배고픔 점수 같은 **시행별 변수를 parametric regressor로** 넣기, 나이·BMI 같은 인구통계를 **mixed-effects 공식**(Wilkinson–Rogers)으로 넣기, 채널별 검정력(MDC) 보고, **ROC로 파이프라인 비교**. 단, 이 "움직임 보정 안 함" 권고는 [[cooper-2012-a-systematic-comparison-of]]·[[brigadoi-2014-motion-artifacts-in-functional]]의 "보정을 일상적으로 하라"와 방향이 다르다 — 둘 다 효과크기(검정력) vs 위양성 통제라는 다른 목표에서 나온 결론이다.

# The NIRS Brain AnalyzIR Toolbox

- **저널/연도**: Algorithms 11(5):73, 2018년 5월. 원본 파일은 HHS Public Access author manuscript(PMC 2024-07-02 공개). CC BY 4.0.
- **소속**: University of Pittsburgh(Radiology, Bioengineering, Psychiatry, CTSI, Center for the Neural Basis of Cognition). 교신 Theodore Huppert. NIH-NIBIB R01EB013210 지원. 초기 개발자 Jeffrey Barker에게 감사.
- **배포**: BitBucket(`huppertt/nirs-toolbox`)과 NITRC(`AnalyzIR`). MATLAB 2014b 이상 필요. 핵심 기능은 추가 MATLAB toolbox 없이 동작.

## 한 줄 요약
fNIRS 자료의 **고유한 잡음 구조**(시간상관된 생리 잡음, 움직임에 의한 heavy-tailed 이상치, 채널·참가자마다 몇 배씩 다른 SNR)를 분석 끝까지 보존해 통계에 반영하도록 설계한 **객체지향 MATLAB 툴박스**를 소개하는 방법 논문. 자료 관리·전처리·1단계(개인) GLM·2단계(집단) mixed-effects·영상 재구성·ROI·연결성·hyperscanning·ROC 기반 파이프라인 비교까지 다루며, HOMER-2·NIRS-SPM과 연동된다. 저자들의 기본 권고는 **움직임 보정·사전 필터 없이 robust 통계 모형으로 분석**하는 것이다.

## 핵심 내용

### 배경 — 왜 fNIRS 전용 통계 도구인가
- fNIRS는 650–900 nm 빛으로 혈액량·산소화 변화를 재며, 뇌 표면 약 **5–8 mm**의 바깥 피질까지만 보고 두피 표층 생리 혼입에 민감하다.
- 기존 분석은 fMRI 방법을 빌리거나 OLS·SPSS·SAS처럼 양식과 무관한 방법을 썼는데, fNIRS 잡음의 특징을 고려하지 않아 위양성(type-I) 통제가 안 될 수 있다.
- fNIRS 잡음 특징: **공간·시간 구조를 가진 잡음과 아티팩트**, 희소한 probe 배치의 비균일 민감도와 정합 의존성, 머리카락·두개골 두께 때문에 **이마(털 적음)와 후두부(털·뼈 두꺼움) 사이 SNR이 몇 배씩 차이**. 가정이 맞지 않는 모형은 위발견과 통제 안 된 type-I 오류를 낳는다.
- 설계 원칙: 1단계 잡음 추정치(채널 간 공분산 포함)를 ROI·영상 재구성·2단계 모형까지 넘겨 **공분산 백색화·의존 잡음 반영·robust 통계**에 쓴다.

### 구조 — 객체(class)와 모듈
- **데이터 클래스**: `nirs.core.Data`(채널×시간 자료 + 자극 정보 + 인구통계; CW·FD·초분광 모두), `nirs.core.Probe`(배치·정합; 평면·10-20·3D 그리기), `nirs.core.ChannelStats`(1·2단계 통계 결과와 공분산), `ImageStats`(재구성 영상 통계), `ChannelFStats`. EEG·MEG·표면 기반 fMRI(CIFTI)도 제한적으로 지원.
- 자극은 이산 사건(`StimulusEvent`: onset·duration·amplitude)과 연속 벡터(`StimulusVector`)로 저장. 연속 벡터로 **전신 생리 측정이나 short-separation 신호를 nuisance regressor**로 넣을 수 있다.
- `ChannelStats`: t 통계, 저장된 모든 추정치에 대한 **Benjamini–Hochberg FDR**(채널·HbO/HbR·조건을 모두 담으면 매우 보수적 → 조건이나 자료형을 나눠 완화 가능). `MyStats.ttest('task1-task2')` 같은 문자열 대비. 결과 표에 계수·t·p·q와 **검정력** 포함.
- **검정력(MDC, minimum detectable change)**: 예) n = m = 500, 측정 t = 3.0, α = 0.05 단측 임계 t = 1.64 → 검정력 1−β = **0.82**. fMRI와 달리 fNIRS는 probe 위치·머리카락에 따라 검정력이 크게 다르므로 채널별로 보고한다.
- HbO·HbR 결합 검정은 **Hotelling T²**(F 분포).
- **처리 모듈**은 파이프라인으로 연결되며, 자료 관리(조건 이름 변경·분할 등), 리샘플링, OD 변환, mBLL 등을 포함.

### 전처리 모듈(특이한 것)
- **Baseline correction**: 채널별 ARI(p,1) 모형(차수 p는 BIC, 기본 최대 = 샘플링률 × 8, 예 10 Hz → 80) → innovations에서 spike·shift가 통계적 이상치가 된다는 점을 이용해 **Huber bisquare 가중**(조정 상수 4.685, 정규 오차에서 95% 효율)으로 눌러준 뒤 AR 과정을 정방향으로 다시 적용해 시계열 복원.
- **PCAfilter**: Zhang 2005 공간 PCA. 움직임 보정(모든 자료형에 걸쳐 성분 계산) 또는 생리 보정(자료형 내, 전체·기저 구간·별도 기저 파일) 모드. 성분 수 또는 공분산 비율(예: 80%)로 지정. 관련 **Kurtosis filter**는 성분 시계열의 첨도로 가중.
- **CMRO2**: steady-state(Hoge) 및 dynamic(Riera) 모형으로 혈류·OEF·CMRO2를 숨은 상태 변수로 추정(비선형 탐색 또는 extended Kalman). 직접 측정이 아니므로 모형의 한계를 이해하고 쓰라고 경고.
- **HOMER-2 인터페이스**: HOMER-2의 전처리·필터 함수만 지원(통계 처리 방식 차이 때문). 임의 MATLAB 함수 래퍼도 있음.

### 1단계 통계(개인)
- Y = Xβ + ε. 설계행렬은 canonical 모형 또는 deconvolution.
- **OLS**: HOMER·HOMER-2가 역사적으로 쓴 모형.
- **AR-IRLS**(Barker 2013): (1) robust 회귀로 풀고 잔차를 AR 모형(차수는 AIC)으로 맞춤 → (2) 양변에 AR 백색화 필터 적용 → 수렴까지 반복. AR은 생리·움직임에서 오는 **시계열 상관 오차**를, **Tukey bisquare 가중**(조정 상수 4.685)은 움직임의 **heavy-tailed 이상치**를 다룬다. 한 파일의 모든 채널을 동시에 풀어 **채널 간 전체 잡음 공분산**을 얻는다.
- NIRS-SPM 연동(pre-whitening, pre-coloring, AR, MDL wavelet), **비선형 GLM**(canonical HRF 모양 모수를 반복 추정; 자료형·조건별 다른 모양 허용).
- **기저함수**: canonical(double gamma; 기본 peak a1 = 4 s, undershoot a2 = 16 s, 비율 c = 1/6, 도함수 선택), gamma(undershoot 없음, peak 6 s), boxcar(lag 3 s, IRF 길이 5 s), **FIR deconvolution**(bin 폭·수 지정; 창은 과제 길이보다 대략 12–18 s 길게; `ttest('taskA[2:8s]')`처럼 시간창 대비), FIR impulse-response(과제 길이가 다른 자기주도 과제용, 선형 가산 가정), 사용자 정의 canonical, **vestibular canonical**(전정 자극 반응이 길어 기본 40 s 연장).
- **Parametric model**: `nirs.design.split_parametric`에 `'<condition> * (1 + amp + amp^2)'`처럼 공식을 주면 블록별 진폭(예: 반응시간)·시간·지속시간에 따라 변하는 regressor를 만든다(기본 평균 중심화). 예시는 같은 과제 3블록에서 "학습이 일어났나?"를 `'<condition> * (1 + time)'`로 검정.
- **모형 비교 예시(Fig. 3)**: AR 잡음 시뮬레이션(움직임 없음/있음), 모형당 200회 반복 ROC. **OLS와 일부 NIRS-SPM 옵션은 유의성을 과대 보고**(보고 p = 0.05인데 실제 위양성률 약 30%). AR-IRLS가 AUC가 가장 높고, 움직임이 있을 때 다른 방법들의 AUC가 약 0.5(우연 수준)로 떨어질 때도 우연 이상을 유지했으며, type-I 통제가 이상선에 가장 가까웠다.

### 2단계 통계(집단)
- fixed/mixed-effects·ANOVA를 **Wilkinson–Rogers 공식**으로 지정(예: `beta ~ -1 + cond + cond:age + (1|subject)`; 20명 × 3조건 = 60개 β 예시). 인구통계 변수(범주·연속)를 바로 쓴다.
- 1단계 공분산의 역으로 만든 백색화 행렬로 **가중최소제곱**, 모든 채널을 Kronecker 곱으로 동시에 모형화해 **공간 의존성**까지 반영. robust 반복 가중으로 이상치 하향 가중. SPSS처럼 모든 측정의 잡음을 같다고 보거나 대각 성분만 쓰는 방식과 대비.
- 시뮬레이션(Fig. 4): 10개 파일, 32채널 중 **4채널을 접촉 불량 이상치**로 만들면 공분산 가중 모형이 FE·RE 모두에서 ROC AUC가 더 높았다. 잡음이 균일하면 모든 모형이 같았다. type-I 통제는 모두 양호.

### 영상 재구성·연결성·유틸리티
- **영상 재구성**: NIRFAST·MMC·MCX·tMCimg·semi-infinite slab로 forward model(Jacobian) 생성 → **계층 Bayesian ReML**(EM으로 영상과 잡음 hyperparameter를 함께 추정해 사용자 조정값이 필요 없음). 집단 수준은 모든 참가자를 한 역문제로 동시에 풀어(Abdelnour) 정합·해부 차이에 따른 점 퍼짐과 저밀도 probe의 사각지대를 줄인다. voxel별 t 검정.
- **연결성**: 생리 잡음 때문에 단순 Pearson 상관은 위발견에 취약 → **AR 사전백색화(BIC 차수)로 innovations끼리 상관** + Tukey bisquare robust 가중. Morlet **wavelet coherence**(robust·고차 AR 백색화 적용), Granger 인과, 집단 연결성(Fisher Z, 대칭성을 고려한 FDR), Brain Connectivity Toolbox 호환 그래프 지표(예: page rank centrality).
- **Hyperscanning**: 참가자 쌍 표(NIRx는 자동), 대칭성 플래그(부모–아동처럼 역할이 비대칭이면 끄기).
- **Probe 정합**: 10-20/10-10/10-5 기준점을 anchor·attractor로 지정하고 스프링 네트워크 이완으로 구형 머리에 정합(AtlasViewer와 달리 스프링 자동 생성). 머리 크기는 nasion–inion·좌우·둘레로 조정. Colin27 atlas(FreeSurfer 층 모형, AAL2·aparc 표지) 포함.
- **Depth map**: 각 optode·채널 중점에서 피질 표면까지 거리와 영역별 상대 민감도.
- **ROI 분석**: 채널 가중 대비(c·β)로 계산. forward model과 뇌 영역 마스크로 가중치를 만들 수 있다. 저자 주의: 이 검정은 "ROI 신호가 0인가"를 검정할 뿐 **활성이 그 영역에서만 왔는지는 검정하지 않으며**, 정합·forward model 불일치는 type-II 오류를 늘리지만 type-I 오류는 늘리지 않는다고 설명.
- **ROC 회귀 테스트**: 채널 간 상관된 AR 잡음 + ROI 내 자극(지수분포 간격)으로 자극 있음/없음 자료를 만들어 voxel·ROI 수준 ROC와 "보고 p vs 실제 FPR" 그림을 그린다.
- **GUI**: `nirs.viz.jobmanager`(파이프라인), `nirs.viz.nirsviewer`(HOMER 유사 뷰어), `nirs.viz.StimUtil`(자극 편집).

### 최소 처리 권고와 향후
- 권고: **자료 조작은 최소로**. 생리(시계열 상관·colored noise)와 움직임(통계적 이상치)에 강한 통계 모형을 쓰면 아티팩트를 미리 지우지 않아도 위양성률을 통제할 수 있으므로, 선호 파이프라인에는 **움직임 보정·사전 필터가 전혀 없다**. 단 아티팩트는 효과크기·검정력을 낮춰 type-II 오류를 늘리며, 전처리는 효과크기를 키우지만 "one-size-fits-all"이 드물다고 인정.
- 기본 파이프라인(`nirs.modules.default_modules`): OD 변환 → mBLL → **5 Hz 리샘플** → AR-IRLS. 단일 개인 canonical, 단일 개인 FIR, 원자료→집단 mixed-effects 세 가지.
- short-separation 모듈은 이미 구현됐다고 언급. 새 방법을 제안할 때 **ROC 분석으로 기존 방법과 비교**하라고 권장.

### 내부 불일치·주의점
- 소프트웨어 소개 논문이라 **실제 인간 자료로 검증한 결과는 없고**, 성능 근거(Fig. 3·4)는 툴박스 자체 시뮬레이션(AR 잡음)이다. 비교 대상 시뮬레이션이 저자 방법(AR-IRLS)의 가정과 같은 AR 잡음 모형으로 생성돼 유리할 수 있다(위키 해석).
- 절 제목 "2.1.2. nirs.core.Data"가 실제로는 Probe 클래스를 설명한다(제목 오기).
- §6.4.1은 자극 반응을 "Equation (15)"로 시뮬레이션한다고 쓰지만, 식 (15)는 집단 mixed-effects 모형이다(HRF 식은 13–14). 식 번호도 (15)·(25b)가 중복되고 (16)이 없다.
- §6.4.2는 FPR과 TPR을 "자극 있음 자료와 잡음만 있는 자료로 **각각**" 계산한다고 써서 순서가 뒤바뀌어 있다(FPR은 잡음만 있는 자료에서 나와야 함). 또 p값을 "귀무가설이 참일 때 기각할 확률"로 정의하는데, 이는 유의수준의 정의에 가깝다.
- forward model 구현을 "NIRFAST toolbox [19,20]"로 인용하지만 [19]·[20]은 본문 다른 곳에서 HOMER-2·NIRS-SPM 참고문헌이다.
- "보정 없이 robust 통계" 권고는 [[cooper-2012-a-systematic-comparison-of]]·[[brigadoi-2014-motion-artifacts-in-functional]]의 "움직임 보정을 일상적으로 적용" 권고와 충돌한다. 앞의 두 논문은 HRF 복원 정확도(MSE·CNR)를, 이 논문은 위양성 통제를 목표로 한 결론이다.
- 원본 PDF는 author manuscript라 출판본과 세부가 다를 수 있다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 분석 소프트웨어·통계 모형 선택 항목.
- [[von-luehmann-2020-using-the-general-linear]] — GLM에 short-separation regressor를 넣는 방법. AnalyzIR의 `StimulusVector` nuisance regressor 기능과 대응.
- [[yucel-2021-best-practices-for-fnirs]] — prewhitening·colored noise·다중비교 보고 권고. AR-IRLS·FDR이 구체 구현 예.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 채널 vs ROI, 다중비교, GLM 선택이 결과를 바꾼다는 근거. AnalyzIR의 ROI·mixed-effects 설계 선택과 직접 관련.
- [[cooper-2012-a-systematic-comparison-of]] · [[brigadoi-2014-motion-artifacts-in-functional]] — "움직임 보정을 하라"는 반대 권고(HRF 복원 정확도 관점).
- [[gerloff-2024-nireject-toward-automated-bad]] — AnalyzIR 기본 probe로 합성 자료를 만들었고 AnalyzIR의 SNR·SCI·peak power·Phoebe 구현을 비교 대상으로 씀.
- [[zinos-2024-spatial-correspondence-of-cortical-activity]] — AnalyzIR의 AR-IRLS GLM·mixed-effects로 머리 전체 102채널을 분석하고 fMRI와 개인 수준 공간 대응을 비교한 응용 사례.
- [[barker-2013-autoregressive-model-based-algorithm]] — AR-IRLS 원 논문. OLS 명목 p = 0.05에서 실제 위양성률 32–43%, AR 차수는 **BIC**로 선택(이 페이지의 AIC 서술과 다름 ⚠️).
- [[wagner-2025-reproducibility-of-fnirs-within]] — AnalyzIR + TDDR + AR-IRLS로 개인 내 10–11 세션 재현성을 본 응용 연구.
