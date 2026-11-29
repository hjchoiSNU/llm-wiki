---
title: "The fNIRS glossary project (Stute 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Neurophotonics. The fNIRS glossary project- a consensus-based resource for functional near-infrared spectroscopy terminology.pdf"
authors: [Katharina Stute, Louisa K. Gossé, Samuel Montero-Hernandez, Guy A. Perkins, Meryem A. Yücel, Simone Cutini, Turgut Durduran, Ann-Christine Ehlis, Marco Ferrari, Judit Gervain, Rickson C. Mesquita, Felipe Orihuela-Espina, Valentina Quaresima, Felix Scholkmann, Ilias Tachtsidis, Alessandro Torricelli, Heidrun Wabnitz, Arjun G. Yodh, et al. (76명)]
year: 2025
journal: "Neurophotonics 12(2):027801 (Apr–Jun 2025; published 2025-04-18). DOI: 10.1117/1.NPh.12.2.027801"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 공학·신경과학·심리학 배경이 섞인 [[concept-fnirs|fNIRS]] 분야의 **용어 사전**이다. 76명이 5단계 합의 절차로 **322개 용어**를 6개 범주로 정의했다. 실험 결과가 담긴 논문이 아니다.
> - 섭식·비만 연구실이 fNIRS를 처음 들일 때 **연구원 교육 자료와 방법 절 용어 기준**으로 바로 쓸 수 있다. 예를 들어 "probe"는 침습적 탐침이 아니라 **optode 배열**이고, source·emitter·transmitter는 모두 광원이다. 공학 협력자와 같은 말을 쓰게 해 준다.
> - 실무에 직접 쓸 정의는 **short-separation channel(성인 1 cm 이하, long channel 3 cm)**, **HRF 정점 약 6 s(4–8 s)**, **motion artifact(spike vs baseline shift)**, **physiological noise**다. 식사·씹기 과제의 아티팩트를 분류하고 보고할 때 이 정의를 그대로 인용하면 된다.

# The fNIRS glossary project: a consensus-based resource for functional near-infrared spectroscopy terminology

- **저널/연도**: Neurophotonics 12(2):027801 (2025년 4–6월호), Tutorial. 2024-11-16 접수, 2025-03-10 수정, 2025-03-18 수락, 2025-04-18 게재. CC BY 4.0.
- **저자**: 공동 제1저자 Katharina Stute · Louisa K. Gossé, 교신 Meryem A. Yücel(Boston University Neurophotonics Center). 총 76명(박사과정생부터 15년 이상 경력 전문가까지). 전문가 패널에 Scholkmann, Tachtsidis, Torricelli, Wabnitz, Durduran, Yodh, Fang, Fantini, Hoshi, Obrig 등.
- **공개 자원**: openfNIRS 웹사이트(https://openfnirs.org/standards/fnirs-glossary-project/), CSV 원본은 GitHub(fnirsglossaryproject/glossary). 용어집 라이선스 CC BY-NC-SA 4.0. 현재 version 1.

## 한 줄 요약
fNIRS 분야의 학제 간 용어 혼란을 줄이려고, 76명의 연구자가 2022-06부터 2024-11까지 5단계(용어 목록 → 정의 초안 → 범주별 검토·Glossathon → 전문가 패널 → 원고·온라인판) 합의 절차로 CW·FD·TD-NIRS를 포괄하는 **322개 용어**(analysis 71, experimental design 42, hardware 53, maths 12, neuroscience 77, physics 67)를 정의했다. 논문 부록에는 그중 핵심 **32개 용어**를 실었다.

## 핵심 내용

### 동기
- 웨어러블 장비와 함께 fNIRS 사용자가 빠르게 늘었고(인지신경과학·임상·발달·스포츠과학), 커뮤니티 차원의 표준화 노력이 이어졌다: 보고 지침 합의 논문([[yucel-2021-best-practices-for-fnirs]]), 사전등록 가이드·템플릿, 공통 파일 포맷 **SNIRF**, **BIDS** 채택([[luke-2025-nirs-bids-brain-imaging-data]]), 같은 데이터를 독립 연구자들이 분석하게 한 **FRESH**(fNIRS REproducibility Study Hub) 프로젝트([[yucel-2025-fnirs-reproducibility-varies-with]]).
- 그래도 생리학·인지신경과학·하드웨어 공학·물리학이 교차해 신규 연구자의 진입 장벽이 높다. 예: "probe"는 일반 문맥에선 동사(조사하다), 의료영상에선 침습 탐침(두개내압 probe)이지만 fNIRS에선 광원·검출기 배열이다. "source·light source·emitter·transmitter"는 사실상 같은 뜻이다 → 온라인판에 **synonyms 필드**를 두었다.
- EEG·인지신경과학 용어집에 해당하는 **fNIRS 최초의 용어집**. 보고뿐 아니라 실험 설계부터 분석까지 연구 전 과정을 다룬다. 진입 장벽을 낮춰 다양성·형평·포용(DEI)에도 기여하리라 본다.

### 방법 — 5단계 합의 절차
- **모집**: 2022-10 Boston SfNIRS 학회 포스터, Google 가입 양식, SfNIRS Facebook 그룹·ResearchGate·X, 개인 초대.
- **Phase 1 (2022-06-15 ~ 11-07) 용어 목록**: lead team 5명(KS, LKG, SMH, GAP, MAYüc)이 초기 목록 **N = 324**를 만들었다. 그중 112개는 fNIRS 실험설계·분석 자동화 온톨로지 **OntoNIRS**에서, 18개는 fNIRS 장비 표준 **IEC 80601-2-71:2015**에서, 5개는 뇌 조직 산소측정기 표준 **ISO 80601-2-85:2021**에서 가져왔다.
- **Phase 2 (2022-11-08 ~ 12-18) 정의 초안**: 참가자가 용어 3개를 고르거나 새로 제안하고, 정의·범주·관련 용어·약어/기호·동의어·참고문헌·대안 정의를 구조화된 Google 양식으로 제출.
- **Phase 3 (2023-03-20 ~ 06-15) 검토·편집**: 범주별 문서로 나누고 상태 필드(Open for Review / Pending / **Agreement: 해당 범주 팀원 5명 이상 동의** / In-Conflict: 전문가 패널 검토 필요 / No Review: IEC·ISO 표준 용어)를 붙였다. 각 팀원은 최소 15개 용어를 검토. 범주별 온라인 회의 **Glossathon**(2023-04-17 ~ 21).
- **Phase 4 (2023-07-31 ~ 10-15) 전문가 패널**: 15년 이상 경력의 fNIRS 연구자들이 범주 문서를 검토하고 In-Conflict 용어 **6개**(analysis 1, experimental design 1, neuroscience 4)를 해결했다.
- **Phase 5 (2023-10-16 ~ 2024-11-16) 원고·온라인판**: 최종 **N = 322**(analysis 71, experimental design 42, hardware 53, maths 12, neuroscience 77, physics 67)에 IEC/ISO 표준에 이미 정의된 4개 용어를 더했다. 기여는 CRediT로 기록. 방법론은 FORRT(Framework for Open and Responsible Research Training) 용어집 프로젝트를 따랐다.
- **품질 기준**: 용어마다 **커뮤니티 구성원 5명 이상 합의 + 전문가 패널 1명 이상 승인**. 정의는 (1) 초보자도 이해 가능하고 (2) 숙련자에게도 쓸모 있을 만큼 완전해야 했다. 이를 위해 주니어 연구자가 모든 단계에 참여하도록 했다.

### 결과와 운영
- 온라인 용어집의 각 항목은 정의, 대안 정의, 동의어, 참고문헌, 관련 용어 필드를 갖는다(Fig. 2).
- **선호 약어 권고(예: 산소화 혈색소를 HbO로 쓸지 O₂Hb로 쓸지)는 범위 밖**으로 두었고, 분야 합의가 생기면 반영한다고 했다.
- 새 용어는 웹사이트의 Google 양식으로 제안 → lead team과 SfNIRS가 검토 → 격년 SfNIRS 학회에서 논의 후 반영. 향후 GitHub 버전 관리. 스페인어·중국어 등 다국어 번역을 검토 중.

### 부록의 핵심 용어 32개 — 실무에 걸리는 정의 위주 요약
| 용어 | 정의 요지 (원문) |
|---|---|
| Block design | 같은 조건의 시행을 블록으로 묶고 블록 사이에 휴식을 둔다. 원래 목적은 SNR을 높이고 시행 내 변동 영향을 줄이는 것. Fig. 3에 SOA·ISI·convolved HRF 표시 |
| Broadband NIRS (bNIRS) | 2–4파장 장비보다 훨씬 많은 파장(예: 600–1000 nm, 1 nm 해상도)으로 감쇠를 측정해 crosstalk·잡음을 줄이고, HbO/HbR 외에 **cytochrome-c-oxidase 산화환원(oxCCO)** 같은 대사 지표도 잰다. 텅스텐 할로겐 광원(200–2500 nm) + 분광기 |
| Channel | source와 detector 사이 영역. 흔히 두 점의 중점, **깊이 약 source–detector 거리의 절반**에 표시. long-separation 채널은 피질 활성 변화 **와 전신 생리**를, short-separation 채널은 주로 피부 관류를 반영 |
| Chromophore | 특정 파장 범위의 빛을 흡수하는 분자. 근적외선에서는 물, 혈색소, 지질, cytochrome oxidase. 조직 침투가 가장 깊은 파장은 약 **700–900 nm** |
| Continuous-wave | 일정 강도의 빛을 넣고 떨어진 곳에서 감쇠된 빛을 측정. 실제로는 광원이 켜졌다 꺼지지만, 그 주기가 시료의 완화 시간보다 길면 물리적으로 연속으로 본다 |
| Cross-talk | 한 chromophore의 실제 농도 변화가 다른 chromophore의 가짜 변화를 일으키는 현상(흡수·산란 계수 사이에도 적용). 하드웨어에선 다른 광원의 빛이 섞이는 것(time/frequency multiplexing으로 완화), SiPM의 인접 microcell 연쇄 방전 |
| Depth sensitivity | 깊은 조직의 국소 광학 특성 변화를 검출하는 능력. **fNIRS가 재는 단일한 깊이는 없고** 조직 부피에 걸친 연속 분포이며 시간·광학 특성에 따라 바뀐다. 대체로 거리가 길수록 깊다 |
| DPF | 평균 광경로 ÷ emitter–detector 거리. 단위 없음. **나이·성별·파장에 따라 다르다** |
| DCS | 결맞는 빛의 speckle 시간 요동의 자기상관으로 산란체(적혈구) 운동을 추정 → **혈류 지수(blood flow index)** |
| FD-NIRS | 광원을 보통 **~100 MHz**로 정현 변조해 위상 이동과 진폭 감쇠로 흡수·산란 계수 추정 |
| fNIRS | 초~시간 범위에서 측정 신호 변화를 정량해 뇌 기능 활성을 검출하는 비침습 확산광학 기법. 이 시간 범위에서 **산란은 일정하고 흡수만 변한다고 가정**한다. FD·TD는 절대값 추정이 가능하지만 덜 쓰인다 |
| Hemodynamic response | 신경 활동에 따른 국소 대사 요구 증가에 대한 혈류 변화. 혈류가 요구를 과보상해 국소 과산소화. **정점은 사건 후 약 6 s(4–8 s)**. 보통 oxy-Hb 큰 증가 + deoxy-Hb 작은 감소(부위에 따라 변화 없음·증가도 가능)의 반상관 구조. HRF 특징은 나이·질환에 따라 달라진다 |
| Hyperscanning | 두 명 이상의 뇌 활동을 동시에 기록. 참가자들이 언어·비언어로 소통하는 상황 |
| Image reconstruction | 머리 모형(개인 또는 atlas)을 공간 prior로, forward problem(빛 전파 계산)과 inverse problem(측정 신호 → 혈역학 분포)을 풀어 2D/3D 영상 생성. DOT라 부르기도 |
| mBLL | 조직 산란이 시간에 따라 변하지 않는다고 가정한 Beer–Lambert 법칙의 일반화. 적분형 OD = DPF·μa·r + G, 미분형 ΔOD = DPF·r·Δμa(G 일정, 흡수 변화가 작고 공간적으로 균일하다는 가정). 두 파장 × 두 chromophore 연립방정식으로 ΔHbO₂·ΔHb를 푼다(**DPF가 파장과 무관하다고 가정**) |
| Molar absorption coefficient | 옛 이름 molar decadic extinction coefficient. 단위 M⁻¹ cm⁻¹ |
| Motion artifact | 주로 머리·피부 움직임으로 **optode–두피 접촉이 떨어지는 것**이 원인. 같은 자리에 다시 붙으면 고주파 **spike**, 다른 자리에 앉으면 **baseline shift** (Fig. 5) |
| Optical density | 비산란 시료에서 입사/투과 복사 세기 비의 상용로그. fNIRS에서는 산란 효과까지 포함하는 **attenuation**의 동의어로도 쓰인다 |
| Partial volume effect | 영상 장치의 해상도 한계로 작은 대상의 대비가 손실되는 것 → 국소 혈색소 변화가 **과소추정** |
| Physiological noise | 관심 신경 혈역학 신호와 무관한 생리 활동(심박 관련 혈압 요동, 호흡, 저주파 진동). 전역 성분으로 잡거나 표층 혈관에서 측정해 제거할 수 있다 |
| Probe | optode 배열(probeset). 10-20 체계나 해부 기준점에 따라 배치, long·short 채널용 고정 간격 격자 |
| Registration | optode 위치를 해부 표상(개인 MRI → co-registration, 또는 Talairach·MNI152·Colin27 atlas)에 맞추는 과정. rigid-body 최소제곱, ICP 등 |
| Regularization | 행렬 조건수를 바꾸는 섭동. 가장 흔한 것은 대각선을 등방적으로 건드리는 1-모수 **Tikhonov**. 영상 재구성의 ill-posed inverse problem 안정화, L1 **sparsity** 정규화로 가장 활성인 영역 식별 |
| Sensitivity matrix | 행 = 채널, 열 = voxel(또는 표면 요소). 뇌 내 국소 흡수 변화를 채널별 OD 변화로 사상 |
| SNIRF | HDF5 기반 표준 파일 포맷. 측정 메타데이터, NIRS 데이터, 자극·trigger, probe 정보, 보조(aux) 데이터 포함 |
| Short-separation channel | 성인에서 **보통 1 cm 이하**(long channel은 3 cm). 주로 두피·두개골의 전신 활동에 민감하며, 회귀로 long channel의 뇌 외 오염을 뺀다 |
| TD-NIRS | 광자 비행시간 분포 히스토그램을 이론 모형에 맞춰 흡수·산란 계수 계산. Fourier 대응물은 swept frequency NIRS. 정보는 더 풍부하지만 **검출 채널당 비용이 높다** |
| Wavelength | fNIRS에서 쓰는 파장은 보통 **650–900 nm** |
(그 밖에 Absorption, Oxygenated hemoglobin, Scattering, Spectroscopy도 기초 정의로 실렸다.)

### 이해관계 공개
- 제1저자 KS는 fNIRS 제조사 Artinis 소속. 그 밖에 NIRx(CBar 고용, FS 자문), Gowerlabs(CBul·PP 자문), Kernel(FS 자문), PIONIRS(AT 공동창업, TD-NIRS), Hamamatsu 기부 석좌(YH), Metabolight(IT 창업, 뉴로마케팅 fNIRS), DCS 특허(RCM, DRB) 등이 공개됐다. 용어 정의가 특정 장비 방식에 치우칠 가능성은 다수 합의·전문가 검토로 완화하려 했다.

### 한계와 내부 문제
- 실험 데이터가 없는 **합의 기반 자원 논문**이다. 새 데이터를 만들거나 분석하지 않았다고 명시한다.
- **수치 표기**: 초록은 "300개 이상", 초기 목록은 324개, 최종 초안은 322개(범주 합계와 일치)이고, 여기에 IEC/ISO 정의 용어 4개를 "추가로 포함"했다. 최종 총수가 322인지 326인지 본문만으로는 모호하다.
- Phase 4 설명은 In-Conflict 표시를 "phase 2"에서 했다고 하지만, 상태 필드는 Phase 3에서 부여됐다고 서술되어 단계 번호가 어긋난다.
- 전문가 패널 명단(기존 참여자 10명 + 신규 9명)에 YH(Yoko Hoshi)가 없는데 neuroscience·physics 범주 검토자로는 등장한다.
- **다른 페이지와의 차이**:
  - Channel 정의의 "깊이 ≈ source–detector 거리의 절반"은 시각화 관례다. [[tachtsidis-2016-false-positives-and-false]]는 확산 근사상 침투 깊이가 **거리의 절반보다 상당히 작다**고 말한다. 같은 저자(Tachtsidis)가 두 논문에 모두 참여했지만 표현의 목적이 다르다.
  - [[luke-2025-nirs-bids-brain-imaging-data]]는 채널을 **파장 하나 단위**로 정의해 이 용어집의 채널 개념과 다르다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 용어 표준 축. hub에서 쓰는 short-separation·HRF·physiological noise 같은 용어의 공식 정의 출처.
- [[yucel-2021-best-practices-for-fnirs]] — 같은 교신저자(Yücel)의 보고 지침. 그 논문의 Table 2(용어 표)를 300여 개 용어로 확장한 셈이다.
- [[luke-2025-nirs-bids-brain-imaging-data]] — 같은 해의 데이터 구조 표준. NIRS-BIDS가 메타데이터 온톨로지 링크로 이 용어집을 권한다. 채널 정의는 다르다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 동기 절에서 인용한 FRESH 재현성 프로젝트.
- [[tachtsidis-2016-false-positives-and-false]] — cross-talk 정의가 그 논문의 문장과 거의 같다. 위양성·위음성 문제를 이해하는 데 필요한 용어(physiological noise, short-separation channel)의 정의를 여기서 찾을 수 있다.
- [[kawaguchi-2025-phantom-for-standardization-in-functional]] — 용어집 초기 목록 18개의 출처인 IEC 80601-2-71의 표준 phantom 구현. mBLL·molar absorption coefficient 정의가 그 논문의 장비 시험 계산에 그대로 쓰인다.
- [[von-luehmann-2020-using-the-general-linear]] — short-separation channel·HRF·GLM 용어를 실제 분석에 쓴 사례.
- [[ward-2026-full-model-optimisation-of-the]] — 공동저자(Orihuela-Espina)가 겹치는 파이프라인 자동 최적화 논문. 그 도구상자의 함수(OD, mBLL, motion correction, short-channel regression)를 이 용어집 정의로 읽을 수 있다.
