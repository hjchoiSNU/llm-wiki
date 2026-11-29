---
title: "Wearable, high-density fNIRS and diffuse optical tomography technologies: a perspective (Vidal-Rosas 2023)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2023 Neurophotonics. Wearable, high-density fNIRS and diffuse optical tomography technologies- a perspective.pdf"
authors: [Ernesto E. Vidal-Rosas, Alexander von Lühmann, Paola Pinti, Robert J. Cooper]
year: 2023
journal: "Neurophotonics 10(2):023513 (Apr–Jun 2023; 2022-12-07 접수, 2023-04-03 수락, 2023-05-17 온라인). DOI: 10.1117/1.NPh.10.2.023513"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 착용형(wearable)·고밀도(HD) [[concept-fnirs|fNIRS]]/DOT 분야의 **지형도와 용어 정의**를 주는 짧은 perspective(실험 데이터 없음). 인간 섭식 연구에 fNIRS를 들일 때 쓸 판단 기준은 세 가지다.
> - **"HD"의 기준**: short(<15 mm)부터 long(30 mm)까지 **최소 3개 거리**의 채널이 있고 그 민감도가 공간적으로 겹쳐야 한다(optode 밀도 0.5–2 cm⁻² 이상). 일반 sparse fNIRS로는 두피 혈류를 깊이로 분리하기 어렵고, 음식 cue·식사처럼 자율신경 반응이 큰 조작에서는 이 깊이 분리가 중요하다.
> - **현실 제약(2023 기준)**: HD·전두부 이상 넓은 시야를 주는 장비는 아직 **유선(tethered)**이고, 완전 무선 장비는 채널·시야가 좁다. 실제 식당·가정 식사 장면을 HD로 재려면 장비 선택에서 이 trade-off를 먼저 따져야 한다.
> - **식사 과제의 함정**: 자유롭게 움직이는 과제(말하기·걷기)에서는 움직임 아티팩트와 자세·전신 생리(심박·호흡·CO₂·혈압·표피 관류) 변화가 함께 커진다. 가속도계·eye-tracking·영상·SPA-fNIRS 같은 **다중모달 동시 기록**이 처방이다([[scholkmann-2022-systemic-physiology-augmented-functional]]).

# Wearable, high-density fNIRS and diffuse optical tomography technologies: a perspective

- **저널/연도**: Neurophotonics 10(2):023513, 2023. CC BY 4.0. Special Section perspective.
- **소속**: UCL DOT-HUB(Cooper), Gowerlabs Ltd.(Vidal-Rosas), TU Berlin BIFOLD·Boston University(von Lühmann), Birkbeck(Pinti). 교신 Robert J. Cooper.
- **이해상충**: Vidal-Rosas는 Gowerlabs(LUMO 제조사) 연구원, von Lühmann은 NIRx 유급 자문, Pinti는 Gowerlabs 유급 자문, Cooper는 Gowerlabs 공동창업자·전 CSO(현재 재정적 이해관계 없음, CoMind Ltd. CSO). 본문이 LUMO·NIRSport2를 사례로 많이 든다는 점을 감안해 읽는다.

## 한 줄 요약
광전자 기술 발전으로 **착용형·고밀도 fNIRS와 diffuse optical tomography(DOT)**가 처음으로 가능해졌다는 진단 아래, 이 기술의 역사(fiber 기반 [[concept-diffuse-optical-tomography|HD-DOT]] → 착용형 fNIRS → 모듈형 착용 HD-DOT·TD 장비), 남은 과제(시야, 무선, 무게·착용감, 머리카락, 다중모달, 분석 도구), 향후 10년 방향(장비, 민주화·오픈소스, 표준화, 클라우드·윤리, 지능형 분석)을 정리한 관점 논문.

## 핵심 내용

### 용어 정의 (§1.1)
- **fNIRS**: 근적외선으로 혈색소 농도 변화를 재 뇌 기능을 보는 방법. 원래 채널 단위 분석을 뜻했지만 점점 "확산광으로 뇌를 재는 모든 방법"의 총칭으로 쓰인다.
- **DOT**: fNIRS 측정으로 조직 광학 특성의 **3D 영상**을 만드는 것.
- **FOV(field of view)**: 배열이 민감한 조직 영역.
- **HD**: 합의된 정의가 아직 없어 저자들이 제안 — (a) short(<15 mm)부터 long(30 mm)까지 **최소 3개 source–detector 거리**를 갖고 (b) 이 다거리 채널의 민감도 분포가 겹쳐 **공간적으로 연속 표집**할 것. 실제로는 optode 밀도 **0.5–2 cm⁻² 이상**.
- **Wearable**: 모든 광전자 부품을 몸(대개 머리)에 착용하고, 전원·데이터용 최소 케이블만 있거나(무선이면) 케이블이 없는 시스템.
- HD 배열의 이점: 겹치는 민감도 → 측면 공간해상도 향상, partial volume 번짐 감소. 다거리 → **깊이 특이성**으로 뇌 외 조직 혼입 최소화.

### 역사 (§2)
- **착용형 fNIRS**: NIRx NIRSport2, Artinis Brite 같은 초경량·무선 상용 장비. 움직임·운동·동적 균형, 복강경 수술 숙련도, 거짓말, 수면 중 스트레스, 보행, 영아의 자연스러운 상호작용 연구에 쓰였다. 근거는 **생태적 타당도** — fMRI는 운동 과제를 mental imagery로 대신할 수밖에 없다.
- **Fiber 기반 HD-DOT**: Zeff 2007이 처음 도입(후두엽 부분 커버, 최소 간격 13 mm, 340채널, retinotopic mapping). Habermehl 2012(DYNOT 232, 5×6 fiber bundle, 900쌍, 같은 손 두 손가락의 운동피질 활성을 mm 범위 해상도로 구분). Eggebrecht 2014(확장 시야로 후두·측두·체성운동 피질의 고차 인지·연결망·언어 매핑). APD(avalanche photodetector)로 동적 범위를 확보했지만 실험실 전용. Bergonzi(200 μm 다중모드 fiber + 고속 CMOS 카메라, super-pixel) — 가볍지만 fiber가 약함. Fishell(이동형 fiber HD, 소아에서 시각·언어 반응 영상).
- **Fiberless로의 이행**: fiber 무게·움직임 취약성이 두피 결합 안정성을 떨어뜨려, 광원·검출기·전자부를 두피에 직접 올리는 설계로 이동. 과제는 무게·전력·발열·착용감, 그리고 **굽은 두피에 맞는 제조 가능한 회로**.
- Obelab **NIRSIT**(한국): 15–33 mm 거리, 일부 겹침 표집, 완전 무선이나 **이마 전용**이고 검증이 제한적.
- **모듈형 구조**가 전두피·HD로 가는 가장 중요한 단계: 자체 광전자 모듈 안팎으로 채널을 형성, 두피에 맞추기 쉽고 제조·전력·케이블 면에서 유리. 1세대 von Lühmann(모듈 간 채널 불가) → 2세대(모듈 간 채널, EEG 포함, DOT 없음) → **Chitnis: 최초 모듈형 HD-DOT**(10 mm–50 mm 초과 거리, 운동피질 영상, 이후 보행 과제).
- **Gowerlabs LUMO**: 최초 상용 모듈형 착용 HD-DOT(2018 fNIRS 학회 공개). 육각형 모듈, 10–45 mm 거리. 신생아·영아·성인에 적용. 12모듈 시각피질 검증, 24모듈로 가정 환경 기능 연결망 반복성 평가.
- Agato: 머리카락 사이를 빗는 연필형 광원·검출기의 fiberless HD-DOT, retinotopic 매핑에서 대형 fiber 시스템과 비슷한 성능.
- **Kernel Flow**(2021): 최초 상용 착용 **time-domain(TD)** 장비. 모듈당 이중파장 레이저 1개 + time-resolved 검출기 6개, 최소 거리 10 mm. TD는 흡수·산란 계수의 **절대값**을 구할 수 있어 NIRS의 gold standard로 여겨지지만, 저자들은 2023년 시점 Flow의 영상 검증이 제한적이라고 적는다.

### 남은 과제 (§3)
- **시야(§3.1)**: 상용 HD는 대개 전전두, 후두, 양측 측두, 전전두–후두 조합에 한정. 성인 전두피 HD에는 **광원 약 200개·검출기 약 200개 위치**가 필요. 집필 시점 전두피를 덮는 것은 Kernel Flow뿐(균일하지 않음). 전두피·HD·착용·무선을 모두 갖춘 구매 가능 장비는 없음.
- **무선(§3.2)**: 완전 무선 장비(Brite, NIRSport)는 채널 수·밀도·시야가 제한되고, HD·전두피 장비는 유선이다. 이유는 이중파장 광원 200개·검출기 200개의 **전력**과 optode 수에 따라 **초선형으로 늘어나는 데이터 대역폭**. LUMO 배터리 구동은 제한된 조건에서만 시연.
- **무게·착용감(§3.3)**: 구동·수집 전자부를 optode와 함께 머리에 두는 방식(LUMO)과 근처 수집 장치에 배선하는 방식(NIRSport). Kernel Flow는 고속 전자부의 열 관리로 무게 문제가 크다. 캡 설계는 optode 안정성·착용감·설치 용이성이 상충하고, 전두피는 머리 크기 차이까지 겹친다. 균일·표준화된 표집에는 **표준 캡 배치 합의**가 필요.
- **머리카락(§3.4)**: 색소·밀도가 NIR 흡수에 강하게 영향. 브러시형·스프링형 optode, 돌출형 light guide로 결합을 개선해도 **모낭 자체가 강한 흡수체**. Fang의 Monte Carlo 연구에서 모낭 밀도 1–11%를 넣으면 모낭 없는 모형 대비 **HbO 11–130%, HbR 26–292% 오산**. 모형 보정·개선된 조직 모형과 결합 품질 지표(PHOEBE 소프트웨어)가 필요.
- **다중모달(§3.5)**: 두 갈래 — (1) 데이터 악화: 걷기·말하기 중 움직임 아티팩트, 자세·전신 생리(심박, 호흡, PaCO₂, 혈압, 표피 관류) 변화가 뇌·뇌외 구획 혈류를 모두 바꾼다. (2) 해석: 실생활 맥락은 통제가 적어 계획 외 사건·방해자극이 가짜 혈역학 반응을 만든다. "뇌는 몸의 일부"이므로 뇌만 추적해서는 무엇이 활동을 일으켰는지 모를 수 있다. 처방은 가속도계(모듈 회로에 통합 가능), eye-tracking·움직임 추적·영상, EEG, **SPA-fNIRS**([[scholkmann-2022-systemic-physiology-augmented-functional]]). 아직 일상화되지 않은 이유는 장비 간 통합 부족과 데이터 형식 불일치(Homer3, NIRS-SPM, NIRS Toolbox, MNE-NIRS가 각자 형식 요구), 연결 장비가 늘 때의 배터리.
- **분석(§3.6)**: 2000년대 후반 이후 Homer2/3, NIRS-SPM, Brain AnalyzIR, MNE-NIRS, NIRSTORM이 분야를 대중화했지만, 3D 재구성용 고채널 장비를 따라갈 분석 도구가 부족하다. DOT 재구성은 확산 방정식(DE)을 FEM(TOAST++, NIRFAST)이나 Monte Carlo로 푸는데, 이 루틴이 전처리·통계 플랫폼과 통합돼 있지 않다(NeuroDOT가 통합 시도). 결국 연구자가 여러 toolbox를 오간다 — 이후 [[middell-2026-cedalion-tutorial-a-python-based]]가 이 공백을 겨냥한다.

### 향후 10년 (§4, Fig. 3)
- **방향**: fMRI의 인공적 환경을 착용 HD-DOT/fNIRS의 자연스러운 움직임·상호작용 영상이 점차 보완·일부 대체할 것으로 전망. "neuroscience of the everyday world(NEW)". 임상 후보로 파킨슨병, 경도인지장애, 자폐, ADHD.
- **장비**: 수년 안에 착용·무선·전두피 HD-DOT 상용화 예상. silicon photomultiplier(SiPM)가 photodiode·APD를 능가. TD-NIRS 소형화(Kernel 주도). 다파장 광원으로 **cytochrome-c-oxidase**까지 재 산소화·대사를 동시 영상. 중장기적으로 DCS나 speckle contrast optical spectroscopy/tomography와 결합해 **뇌혈류**까지 — 절대 혈색소·산소화·혈류·대사의 전피질 지도.
- **민주화·오픈소스**: opennirs, openfnirs, **NinjaNIRS**([[obrien-2024-ninjanirs-an-open-hardware]]), Open FlexNIRS, DIY-fNIRS. 감비아·방글라데시·코트디부아르 저자원 지역 fNIRS 연구 사례.
- **표준화**: 장비 표준 **IEC 80601-2-71**, 데이터 형식 **SNIRF**, **BIDS**, NeuroJSON, 보고 지침([[yucel-2021-best-practices-for-fnirs]]). EEG 10-20 같은 optode 배치 합의는 어렵지만, HD-DOT는 어떤 배열로든 균일 커버가 가능하므로 **민감도 분포의 정량 표준** 또는 기준을 충족하는 권장 배열 기하(육각·삼각 등)를 제안.
- **클라우드·윤리**: HD·TD 데이터가 커져 클라우드 연산이 필요. SNIRF 업로드 → BIDS 메타데이터 추출·준수 점검 → MNE-NIRS 품질 보고 → 처리 스크립트 공유·클라우드 재분석 흐름(openfnirs 쪽에서 구현 중). 윤리: 다중모달(eye-tracking·영상·움직임·GPS) 결합 데이터가 **신원 노출**, 건강·선호·성향 정보 누출 위험, 아직 구상되지 않은 분석에 대한 동의 문제.
- **지능형 분석**: (1) nuisance 신호의 강건한 제거 (2) 실세계 자극의 **자동 주석**과 적응 (3) HD-DOT·행동·EEG·움직임 데이터의 공동 분석 → ML·AI 기반.

### 한계와 성격
- 실험 데이터가 없는 관점 논문. 장비 사례는 저자 소속·자문 관계가 있는 회사(Gowerlabs, NIRx) 제품이 다수다.
- 2023년 시점 진단이라 무선·전두피 장비에 대한 "곧 나올 것" 전망은 이후 논문(예: [[obrien-2024-ninjanirs-an-open-hardware]]의 56 광원·최대 192 검출기 전두피 HD 장비)으로 일부 확인해야 한다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 논문은 "장비·HD/DOT" 축의 지형도와 HD·wearable 정의를 준다.
- [[obrien-2024-ninjanirs-an-open-hardware]] — §4.2가 오픈 하드웨어 사례로 든 NinjaNIRS의 전두피 HD 버전.
- [[fogarty-2025-functional-brain-mapping-using]] — fiber 기반 HD-DOT 계열(WashU)의 전두피 very high-density 확장. §2의 Zeff·Eggebrecht 계보.
- [[markow-2025-ultra-high-density-imaging]] — 같은 계보에서 간격을 6.5 mm까지 줄인 UHD-DOT. "샘플링 밀도↑ → 해상도↑" 주장을 실측.
- [[sherafati-2025-a-high-density-diffuse-optical]] — 자연 시청(영화) HD-DOT 공개 데이터셋. §4.3·4.4의 SNIRF·공유 방향의 실제 사례.
- [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]] — 무선 착용 fNIRS + AR 배치 안내 + 클라우드. §3.2(무선)·§4.4(클라우드) 방향의 sparse fNIRS 사례.
- [[middell-2026-cedalion-tutorial-a-python-based]] — §3.6이 지적한 "toolbox 파편화" 문제를 겨냥한 같은 저자(von Lühmann) 그룹의 Python 프레임워크.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — §3.5가 다중모달 처방으로 든 SPA-fNIRS.
- [[yucel-2021-best-practices-for-fnirs]] — §4.3이 표준화 사례로 든 보고 지침.
- [[kirilina-2012-the-physiological-origin-of]] — HD의 다거리 측정이 줄이려는 뇌 외(두피) 혼입의 생리적 출처.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — §4.5 "nuisance 신호의 강건한 제거"와 다중모달 보조 신호 활용의 구체 방법.
- [[concept-digital-therapeutics]] — 실생활·가정 측정(무선·착용·클라우드)이 필요한 분야.
