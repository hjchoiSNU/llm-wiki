---
title: "Cedalion tutorial: a Python-based framework for comprehensive analysis of multimodal fNIRS and DOT from the lab to the everyday world (Middell 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Neurophotonics. Cedalion tutorial- a Python-based framework for comprehensive analysis of multimodal fNIRS and DOT from the lab to the everyday world.pdf"
authors: [Eike Middell, Laura B. Carlton, Shakiba Moradi, Tomás Codina, Thomas Fischer, Josef Cutler, Shannon M. Kelley, Jacqueline Behrendt, Theekshana Dissanayake, Nils Harmening, Meryem A. Yücel, David A. Boas, Alexander von Lühmann]
year: 2026
journal: "Neurophotonics 13(S3):S32602 (2026-01-07 접수, 2026-06-04 수정, 2026-07-10 수락, 2026-08-13 게재). DOI: 10.1117/1.NPh.13.S3.S32602"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> TU Berlin(von Lühmann)·Boston University(Boas·Yücel)의 **Python 기반 오픈소스 fNIRS/DOT 분석 프레임워크 Cedalion**(v26.5, MIT 라이선스) 튜토리얼. 실행 가능한 Jupyter notebook 7개로 head model·forward model → photogrammetry 정합 → 품질 평가·움직임 보정 → GLM → DOT 영상 재구성 → ML·다중모달 분해 → 합성 데이터 증강까지 한 흐름으로 보여 준다. 실험 결과 논문이 아니라 **도구 논문**이다.
> - 섭식 fNIRS 연구에 바로 쓸 지점: (1) GLM에 **short-channel·tCCA 생리 regressor**를 넣는 기능([[von-luehmann-2020-improved-physiological-noise-regression]]), (2) 심박·호흡·EDA·ECG를 NeuroKit2로 같이 다루는 **다중모달 구조**(SPA-fNIRS — [[scholkmann-2022-systemic-physiology-augmented-functional]]), (3) 단일시행 디코딩에서 **GLM을 교차검증 fold 안에** 두는 예제([[von-luehmann-2020-using-the-general-linear]]), (4) **실제 resting 데이터에 합성 HRF를 넣어** 파이프라인이 음식 cue 반응을 되찾는지 미리 검증하는 증강 모듈.
> - 분석 파이프라인을 논문과 함께 Colab·Code Ocean 컨테이너로 공개하는 구조라, [[yucel-2025-fnirs-reproducibility-varies-with]]가 보인 팀 간 결과 불일치를 줄이는 실무 수단이 된다. 대신 Python 학습 비용이 있고, 저자들도 **ML의 검증 엄밀성 책임은 사용자에게 있다**고 못 박는다.

# Cedalion tutorial: a Python-based framework for comprehensive analysis of multimodal fNIRS and DOT from the lab to the everyday world

- **저널/연도**: Neurophotonics 13(S3):S32602, 2026. CC BY 4.0. Tutorial.
- **소속**: TU Berlin Intelligent Biomedical Sensing(IBS) Lab·BIFOLD(공동 제1저자 Middell; 교신 Alexander von Lühmann), Boston University Neurophotonics Center(Carlton 공동 제1저자, Kelley, Yücel, Boas).
- **지원**: BMFTR BIFOLD25B, ERC Starting Grant 101163363, NIH U01-EB029856·UG3-EB034710 등.
- **이해상충**: "없음"으로 공시.
- **코드·데이터**: www.cedalion.tools(문서·예제 데이터·notebook), Code Ocean capsule 5432660(버전 고정 실행 컨테이너). 원고 편집에 ChatGPT-5.2와 Claude Opus 4.7 피드백을 썼다고 감사의 글에 명시.

## 한 줄 요약
MATLAB 중심(Homer2/3, AtlasViewer, Brain AnalyzIR, NeuroDOT, NIRStorm)으로 파편화된 fNIRS/DOT 분석을, 단위가 붙은 labeled array(Xarray) 데이터 구조와 SNIRF·BIDS 표준 위에서 scikit-learn·PyTorch·MNE-Python·NeuroKit2와 바로 연결되는 하나의 Python 프레임워크로 묶고, 7개 notebook으로 전체 분석 경로를 시연했다.

## 핵심 내용

### 동기 (§1)
- 신경과학이 실험실에서 자연 환경으로 옮겨 가며 뇌·몸·환경의 상호작용을 지속적으로 재는 **다중모달 플랫폼**이 필요하다. 착용형 fNIRS·HD-DOT가 길을 열었다([[vidal-rosas-2023-wearable-high-density-fnirs-and]]). 저자들은 최근 HD-DOT가 피질 표면에서 최신 fMRI Human Connectome Parcellation과 같은 공간해상도를 달성했다고 쓴다.
- 그러나 자연 행동·움직임은 유발 신경 활동과 전신 생리·움직임 아티팩트를 구분하기 어렵게 만들고, EEG·MEG·OPM-MEG·생리 신호와의 공동 분석도 쉽지 않다. 해법 하나가 고전·딥러닝 ML이며, ML의 fNIRS(특히 DOT) 영향은 "이제 막 시작" 단계.
- 기존 도구(Homer2/3, AtlasViewer, Brain AnalyzIR, NeuroDOT, NIRStorm)는 정형화된 패러다임 처리에는 강하지만 대부분 MATLAB 기반이고 다중모달·고급 ML 지원이 제한적이다.

### 설계 원칙
- scikit-learn·PyTorch 직접 통합, **SNIRF·BIDS 준수**(기존 MATLAB 도구와 호환), MNE-Python(EEG/MEG)·NeuroKit2(EDA·ECG·EMG)·Nipype(fMRI) 통합, Xarray·Pandas 기반 **물리 단위가 붙은 labeled array**, 뇌·parcel 공간 시각화, Jupyter + 클라우드 실행(Google Colab).
- 확장 기능 세 축: (1) 해부 head model·영상 재구성(개인 MRI·atlas, 기능 parcellation, photogrammetry 정합, photon simulation, 여러 정규화 DOT), (2) 신호 처리·GLM(품질 지표, 아티팩트, 필터, mBLL, 맞춤형 GLM), (3) ML·데이터 기반 분석(다중모달 융합, 분해, 단일시행 디코딩, 클러스터용 컨테이너, 합성 HRF·움직임 증강).
- **인용 자동 수집**: 함수 docstring에 원 논문이 연결되고, 실행 중 호출한 모든 방법의 인용을 모아 notebook 끝에 참고문헌 표로 만든다(툴박스만이 아니라 쓴 방법 각각을 인용하게).
- 버전 관리 + continuous integration 테스트, MIT 라이선스.

### 데이터 구조 (§2.1)
- 시계열은 Xarray **DataArray**(이름 붙은 차원 time·channel·wavelength/chromo, 좌표 라벨 "S1D1"·"HbO", 물리 단위). mBLL은 wavelength 차원을 chromo로, 영상 재구성은 channel 차원을 vertex·voxel·parcel로 바꾼다. 함수는 차원 비의존적.
- 단위 자동 변환 예: cm 좌표에서 채널 거리 ≤ 15 mm를 바로 골라 short channel 선택.
- **recording 컨테이너**가 SNIRF 구조를 따름(timeseries, geo3d, stim, aux_ts, meta_data); CW·FD·TD 모두 지원. SNIRF에 대응 항목이 없는 head model, mask, 영상 공간 시계열은 SNIRF 관리자·SfNIRS 표준화 위원회와 처리 결과 교환 표준을 논의 중.
- 예제 데이터는 버전 관리·캐시되며 함수 한 줄(get_fingertappingDOT)로 불러온다.
- **파이프라인**: Snakemake 통합 — 단계별 입력·출력 선언, 의존성·병렬 자동 결정, 바뀐 단계만 재실행, 단계마다 다른 런타임(Python·MATLAB 버전) 공존, 노트북과 HPC에서 동일 실행, YAML 설정 파일로 비전문가도 조정.

### 7개 튜토리얼 (§2.2–2.8)
주 예제는 **[[concept-diffuse-optical-tomography|HD-DOT]] 손가락 두드리기 운동 과제 데이터셋**(S1, S3, S4, S5, S6 일부), 보조로 photogrammetry 스캔(S2), 합성 fNIRS–EEG(S6), resting-state(S7).

1. **Head model·forward model**: TwoSurfaceHeadModel(개인 MRI 분할 또는 ICBM-152·Colin27 atlas, Schaefer parcellation; Freesurfer·CAT12 피질면 가능). voxel 공간 vs scanner 공간 vs 디지타이저 좌표계를 명시적으로 추적. probe를 기준점 기반 정합, 머리 크기 스케일, 채널 거리 왜곡을 최소화하는 spring relaxation. ForwardModel이 **MCX/MCX-CL(Monte Carlo)**과 **NIRFASTer(FEM)**를 같은 인터페이스로 감싸 민감도 행렬 A 계산.
2. **Photogrammetry 정합**: NIRx NIRSport2 optode 스프링 위 원형 색 스티커 → 구조광 3D 스캐너(EINSTAR)로 질감 mesh → HSV 색으로 스티커 검출 → 표면 법선 방향으로 optode 길이만큼 안쪽 이동해 두피 접촉점 → 5개 해부 기준점(Nz, Iz, Cz, LPA, RPA; 어려우면 optode 3개) → ICP로 몽타주와 대응해 라벨 할당 → BIDS tsv 또는 SNIRF로 저장. 스마트폰 스캔도 가능.
3. **신호 처리**: 품질 지표 GVTD, SNR, **SCI**, **PSP**; 움직임 보정 **TDDR**, wavelet, spline, splineSG, recursive PCA. 지표마다 시계열과 같은 차원의 **Boolean mask**를 만들어 논리 결합·차원 축약 후 분석 끝까지 운반. 노트북은 SCI·PSP 창별 mask → 채널별 깨끗한 시간 비율 두피 지도 → OD 변환 → TDDR + wavelet → GVTD로 효과 확인.
4. **GLM**: DesignMatrix가 공통 regressor와 **채널별 regressor**(가장 가까운 short channel 등)를 구분. nuisance: 다항식, Fourier(cosine), short channel, **tCCA 기반 보조 생리 regressor**. HRF: gamma(±도함수), Gaussian 기저. statsmodels로 적합(OLS) 또는 **AR-IRLS**(계열 상관 잡음). 노트북: mBLL → 심박 제거 저역통과 → long 채널만 모델링, short 채널 평균을 nuisance로 → Gaussian 기저 HRF → AR-IRLS → 가설 검정·유의 채널 두피 지도 → HRF와 불확실성.
5. **DOT 영상 재구성**: AtlasViewer의 표면 기반 재구성을 확장(정규화 전략·공간 기저 추가). 두 표면(두피·피질) 모형으로 미지수를 **10만–50만 voxel → 1만–5만 vertex**로 축소(광 민감도가 깊이에 따라 지수 감소하고 구획 안 기여가 높게 상관된다는 근거). CW·일반 FD HD-DOT에 맞고, TD는 시간분해·체적 재구성이 더 적합할 수 있다. ImageRecon: Tikhonov(측정 잡음) + 공간가변 정규화, 두피 활동 억제를 위한 민감도 재조정, **Gaussian 공간 기저 함수**. 농도 재구성은 직접(소광계수를 A에 포함) vs **간접(파장별 흡수 재구성 후 변환; chromophore 간 crosstalk가 적어 권장)**. 표준 head model에서는 vertex에 **Schaefer 2018(17 네트워크, 600 ROI)** 라벨이 붙어 parcel 평균 시계열로 전환. 현재 방법은 CW·농도 변화 대상이고 절대 농도 재구성은 향후 과제.
6. **ML·데이터 기반**: 2×2 지도(지도/비지도 × 선형/비선형). 지도 학습은 scikit-learn·PyTorch 인터페이스, 비지도는 sigdecomp 패키지 — **ICA-EBM·ICA-ERBM**(및 제약형), CCA 계열(ElasticNet·Sparse·Ridge, ssCCA, PLS), **temporally embedded CCA(tCCA·tssCCA·tElasticNetCCA)**, **SPoC/mSPoC**(fNIRS–EEG band power 공변). 특징: 통계량, GLM 계수, Fourier·wavelet. parcel 공간 덕에 피험자·연구 간 공유 좌표에서 학습 가능. 노트북: (a) SNR 조절 가능한 합성 fNIRS–EEG로 CCA 변형·tCCA(신경혈관 결합 지연)·mSPoC의 원천 복원 비교, (b) 운동 데이터 30채널에 ICA-ERBM → 1 Hz·0.1 Hz 주변 power로 **심박·Mayer wave 성분** 분리, (c) short-channel regression + 교차검증 + LDA 단일시행 분류 — **GLM이 test fold 데이터에 적합되지 않게** 주의, 특징을 원래 채널·좌표로 역추적.
7. **데이터 증강**: sim 패키지 — forward model로 지정 피질 좌표에 Gaussian 공간 프로필의 합성 HRF를 만들어 채널 공간으로 투영, 실제 **resting-state 데이터(NinjaNIRS 2022 전두피 장비, Carlton 등)**에 더해 재구성 결과를 정답과 비교. baseline shift·spike 합성 아티팩트를 넣고 TDDR + wavelet 보정 성능 평가.

### 고찰·한계 (§3)
- 다중모달: 혈압·PPG·EDA·ECG·EMG와의 결합 분석, 플러그인 확장(예: **SCOS·HD-SCOS로 혈류 지수**를 다루는 별도 패키지).
- 재현성: SNIRF·BIDS + 클라우드 실행으로 FRESH 연구([[yucel-2025-fnirs-reproducibility-varies-with]])가 보인 파이프라인 간 변동 문제에 대응. 임의의 SNIRF 묶음을 BIDS로 바꾸는 변환 도구.
- 한계(저자 서술): (1) MATLAB 사용자에게 Python 학습 곡선, (2) photon simulation·DOT·ML 학습은 소규모 연구실 자원을 넘을 수 있음(GPU/CPU 대안, 클러스터·클라우드 컨테이너), (3) **ML 방법론의 엄밀성(검증, 과적합 방지, 해석 가능성)은 연구자 책임**, (4) 장비·포맷·패러다임 다양성 — SNIRF를 넘어 DOT 영상·head model·민감도·parcel 매핑을 교환할 표준이 없음, (5) Cedalion을 포함한 커뮤니티 파이프라인 간 표준 데이터셋 벤치마크가 아직 없음.
- 전망: 세 번째 주 릴리스로 기반이 안정, 다음은 Snakemake 기반 YAML 템플릿으로 Homer 수준 사용성, 경량 사전학습 모델(품질 평가·아티팩트·생리 인지 분석), 처리 결과 표준화. 이름은 그리스 신화에서 눈먼 거인 Orion의 어깨에 올라 길을 안내한 Cedalion에서 따왔다.

### 내부 불일치·주의점
- **절 번호 어긋남**: §1.2와 §2 도입부는 head model을 "Sec. 2.1", photogrammetry "2.2", 전처리 "2.3", GLM "2.4", DOT "2.5", ML "2.6", 증강 "2.7"로 가리키지만, 실제 절은 각각 **2.2–2.8**이다(2.1은 데이터 구조). 한 칸씩 밀려 있다.
- **FRESH 팀 수**: §2.4는 FRESH를 "35개 국제 팀"이라 적었는데, 이 위키의 [[yucel-2025-fnirs-reproducibility-varies-with]] 페이지는 38개 팀(102명)으로 정리돼 있다. 집계 기준 차이일 수 있으나 원문 간 확인이 필요하다.
- **모듈 이름**: 튜토리얼 7 설명은 합성 아티팩트 함수를 synthetic_hrf 모듈에서 가져온다고 썼지만 Table 7은 아티팩트를 synthetic_artifact 모듈에 둔다.
- Table 1의 가속도계 행 시간 좌표가 epoch용 "[−10 s … 30 s]"로 적혀 있다(복사 오류로 보임).
- **이해상충**: 이 논문은 이해상충 "없음"이지만, 같은 교신저자(von Lühmann)는 [[obrien-2024-ninjanirs-an-open-hardware]](2024)에서 NIRx 자문을, [[vidal-rosas-2023-wearable-high-density-fnirs-and]](2023)에서 NIRx 유급 자문을 공시했다. 이후 관계가 끝났을 수 있으나 논문만으로는 알 수 없다.
- 튜토리얼 성능(예: LDA 분류 정확도, 증강 데이터 복원도)의 구체 수치는 본문에 없고 보충 notebook에만 있다. 이 PDF만으로는 각 방법의 성능을 판단할 수 없다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. "분석 도구" 축의 Python 통합 프레임워크.
- [[von-luehmann-2020-using-the-general-linear]] — 같은 교신저자의 GLM + short-separation 단일시행 분석. 튜토리얼 6의 "GLM을 교차검증 안에" 예제가 그 처방을 그대로 구현.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — GLM with tCCA. Cedalion의 tCCA regressor·모듈의 원 방법.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS. NeuroKit2 통합·생리 regressor·다중모달 구조가 겨냥하는 분석 틀.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — FRESH 재현성 연구. Cedalion이 컨테이너·클라우드 실행으로 대응하겠다는 문제(파이프라인 간 변동).
- [[yucel-2021-best-practices-for-fnirs]] — 보고 지침. SNIRF·BIDS·코드 공유(§7.1), ML 교차검증(§3.6.10), 영상 재구성 보고(§3.6.9)를 도구 수준에서 지원.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — §3.6이 지적한 "고채널 장비를 따라가지 못하는 파편화된 분석 도구" 문제에 대한 같은 저자 그룹의 응답.
- [[obrien-2024-ninjanirs-an-open-hardware]] — 튜토리얼 7의 resting-state 데이터를 만든 NinjaNIRS 2022 전두피 장비.
- [[sherafati-2025-a-high-density-diffuse-optical]] — SNIRF·BIDS로 공개된 HD-DOT 자연 시청 데이터. Cedalion으로 불러 연습하기 좋은 외부 데이터셋.
- [[fogarty-2025-functional-brain-mapping-using]], [[markow-2025-ultra-high-density-imaging]] — MATLAB NeuroDOT 기반 DOT 재구성(Tikhonov + 공간가변 정규화) 사례. Cedalion의 ImageRecon과 같은 원리.
- [[kirilina-2012-the-physiological-origin-of]] — 튜토리얼 6의 ICA-ERBM이 분리하는 심박·Mayer wave 같은 전신 성분의 생리적 배경.
- [[concept-digital-therapeutics]] — 클라우드 실행·컨테이너 파이프라인은 다기관·가정 측정 DTx 연구의 분석 표준화 수단이 될 수 있다(위키 해석).
