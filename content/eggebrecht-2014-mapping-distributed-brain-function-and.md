---
title: "Mapping distributed brain function and networks with diffuse optical tomography (Eggebrecht 2014)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2014 Nat Photonics. Mapping distributed brain function and networks with diffuse optical tomography.pdf"
authors: [Adam T. Eggebrecht, Silvina L. Ferradal, Amy Robichaux-Viehoever, Mahlega S. Hassanpour, Hamid Dehghani, Abraham Z. Snyder, Tamara Hershey, Joseph P. Culver]
year: 2014
journal: "Nature Photonics 8(6):448–454 (2014-06). DOI: 10.1038/nphoton.2014.107 (raw 파일은 NIH PMC author manuscript)"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 넓은 시야의 [[concept-diffuse-optical-tomography|HD-DOT]](광원 96 · 검출기 92, 최근접 1.3 cm, 측정 >1,200개)로 **언어 위계 과제와 resting-state 네트워크(DMN·DAN·FPC)를 같은 피험자 fMRI와 voxel 수준에서 맞춘** WashU 계열 HD-DOT의 기준 논문이다. seed 기반 FC 지도의 fMRI 공간 상관은 r = 0.72–0.84, 피질 전체 13,107개 seed 평균 r = 0.72였다. 섭식 연구자에게 주는 시사점은 두 가지다.
> - **조용하고 금속에 안전하다**(약 10 dB vs MRI >120 dB). 이식 장치가 있는 환자, 소음에 민감한 과제, 자연스러운 앉은 자세 측정에 쓸 수 있다.
> - **피질 표면만 본다.** 저자들도 선조체·시상·섬엽·operculum은 볼 수 없다고 명시한다. 섭식 보상 회로의 깊은 마디는 원리상 측정할 수 없다. fiber 무게 때문에 의자에 매단 구조라 실제 식사 장면에는 바로 쓸 수 없다.

# Mapping distributed brain function and networks with diffuse optical tomography

- **저널/연도**: Nature Photonics 8(6):448–454, 2014-06. NIH PMC author manuscript(2014-07-29 공개).
- **소속**: Washington University School of Medicine(Radiology, Neurology, Psychiatry, Physics), WashU Biomedical Engineering, University of Birmingham(Dehghani). 교신 Joseph P. Culver.
- **이해상충**: Culver와 Washington University는 관련 광학 영상 기술을 라이선스받은 **Cephalogics LLC**에 재정적 이해관계가 있다.
- **후원**: NIH R01-EB009233, R01-NS078223 등, Autism Speaks 박사후 펠로십, Fulbright, McDonnell Centre.

## 한 줄 요약
96 광원·92 검출기 CW HD-DOT를 만들어 시각(체커보드·MT localizer), 언어 위계 4과제, 10분 resting-state를 성인 8명에게서 재고 같은 피험자의 비동시 fMRI와 비교했다. HD-DOT CNR은 대체로 fMRI의 2배 이내였고, 6개 RSN의 FC 지도는 fMRI와 r = 0.72–0.84로 일치했다. 심부뇌자극기(DBS)를 이식한 파킨슨병 환자 3명에서도 단어 듣기 반응과 RSN을 지도화했다. 데이터는 XNAT에 공개했다.

## 핵심 내용

### 배경
- PET은 방사선 때문에 아동 실험에 못 쓰고, fMRI는 DBS·심박조율기·인공와우 같은 이식 전자장치가 있으면 금기다. 광학 영상은 방사선이 없고 금속·전자장치와 호환된다.
- 기존 fNIRS는 sparse 배열(>3 cm 간격)이라 해상도가 낮고, 두피 혼입·낮은 신뢰도·해부 정합 부재가 문제였다. 고밀도(HD) 배열(<1.5 cm)은 해상도를 높였지만 시야가 좁았다(예: 한쪽 운동피질만). 가장 큰 기존 연속 광학 영상 장비도 검출기 24–36개 수준이었다.
- 목표: 해상도·뇌 특이성·넓은 시야·해부 정합·집단 공간 정규화를 한 장비에서 해결해, 1차 감각 영역과 고차 인지 반응을 **동시에** 지도화한다.

### 장비와 측정
- **CW HD-DOT**: LED 광원 **750 nm·850 nm**, APD 검출기(Hamamatsu C5460-01). 검출기마다 전용 24-bit ADC(96 kHz).
- **배열**: 광원 96 · 검출기 92 위치, 두 개의 엇갈린 직사각 격자. 1–4번째 최근접 거리 **1.3, 3.0, 3.9, 4.7 cm**. 사용 가능한 SD 쌍 **>1,200개**(파장당).
- **부호화**: 광원 위치를 6개 공간 영역(영역당 16개)으로 나누고, 시간(6.25 ms 단계)·주파수(두 파장을 17.9–31.3 kHz로 변조) 부호화를 섞었다. 프레임 속도 **10 Hz**, crosstalk <1 × 10⁻⁶.
- **SNR·동적 범위**: 본문은 "빛 세기 4자릿수에 걸쳐 SNR > 100:1", 그림 1c 설명은 동적 범위 >10⁷로 적는다.
- **캡**: 광섬유 번들 188개(지름 2.5 mm, 길이 4.2 m)를 의자 위 "double-halo" 구조에 매달아 무게를 분산했다. 열성형 플라스틱 패널 + 폼. 광섬유 끝이 캡 안쪽으로 약 3 mm(1–4 mm 자가 조정) 나와 머리카락을 빗듯 헤치고 두피에 닿는다. 착용 <15분, **2시간 넘는 세션**에도 불편 보고가 없었다. 실시간 결합·잡음 표시로 착용 중 품질을 감시했다.
- **광 모형**: 피험자 MRI 기반 FEM(NIRFAST 계열, Dehghani) head model로 전체 SD 쌍의 민감도를 계산하고 표준 atlas(MNI)로 정합했다. 측정을 모두 쓰면 **연질막 아래 약 10 mm까지** 민감도를 유지하고, 뇌와 두피 신호를 구분할 수 있다고 쓴다. 집단 결과는 모든 피험자가 공통으로 덮는 voxel만 썼다.
- **처리 5단계**: 해부 광 모형 → 광 강도 전처리 → 영상 재구성 → 분광(HbO·HbR·HbT) → 공간 정규화. 세부는 보충자료(raw 파일에는 없음).

### 피험자와 과제
- 건강한 오른손잡이 성인 18명(21–45세)을 모집했다. fMRI 탈락 5명, HD-DOT 탈락 5명으로 **두 장비 모두 완료한 8명**이 분석 대상이다(탈락 이유는 보충자료).
- 파킨슨병 환자 **3명**(68·74·76세): 시상하핵 양측 DBS, 자극기를 켠 최적 설정·평소 약물 상태. MRI는 찍지 않고 atlas head model을 썼다.
- 과제: (1) 깜빡이는 체커보드, (2) MT localizer(움직임 자극), (3) 언어 위계 과제(Petersen의 PET 단일 단어 연구 재현) — 단어 듣기, 소리 없이 읽기, 말하는 상상, 연상 동사 생성, (4) 10분 resting-state(십자 응시). 환자는 단어 듣기와 resting-state만 했다.
- fMRI: Siemens Trio 3T, EPI TR 2,000 ms, 4 mm voxel. HD-DOT의 점 퍼짐 함수(PSF)에 맞추려 fMRI를 **13 mm FWHM**으로 평활화해 비교했다(표준 6 mm 평활화도 참고로 제시). 두 측정은 동시가 아니다. HD-DOT는 방음실 스피커, fMRI는 헤드폰으로 자극했다.

### 결과
- **시각**: V1·V2와 고차 시각 영역 MT 반응이 fMRI와 강하게 대응했다(정량값은 보충자료).
- **언어 위계**: 위계 대비(예: 동사 생성 vs 말하기 상상)에서 Broca 영역을 포함한 HbO 활성이 fMRI와 공간적으로 겹쳤다. HbR·HbT 결과는 보충자료. 피험자 간 **CNR은 대체로 fMRI의 2배 이내**였고, 단일 피험자 반응도 정성적으로 비슷했다. 6 mm 평활 fMRI와 비교하면 단어 듣기·읽기는 겹침이 비슷했고, 말하기 상상·동사 생성은 약간 낮았다.
- **resting-state FC**(seed 반경 5 mm, 10분 자료): fcDOT와 fcMRI 지도의 공간 상관은

| 네트워크 | r |
|---|---|
| 시각(Vis) | 0.84 |
| 청각(Aud) | 0.77 |
| 운동(Mot) | 0.77 |
| 배측 주의(DAN) | 0.73 |
| 전두-두정 조절(FPC) | 0.83 |
| 기본 모드(DMN) | 0.72 |

  - 감각·운동 네트워크는 반대쪽 반구 대칭 영역과 강한 FC를 보였다. DAN·DMN의 전후 연결처럼 이전 DOT로는 보이지 않던 세부가 보였다.
  - 시각피질에서 MT로 seed를 옮기면 시각 네트워크 → DAN 전환이 fcDOT와 fcMRI 모두 **약 1 cm 범위**에서 일어났고, 두 장비 모두 7번째 seed 위치에서 DAN 앞쪽 마디가 처음 나타났다.
  - 공통 시야 안 피질의 모든 seed(**N = 13,107**)로 비교한 평균 공간 상관은 **r = 0.72**였고, 위치에 따른 탈락이나 아티팩트가 없었다.
- **DBS 파킨슨 환자 3명**: 단어 듣기 반응이 건강인처럼 양측 측두피질에 나타났다. 시각·운동·DAN FC 지도도 건강인과 비슷했고, 특히 시각피질 seed의 반대쪽 대칭 FC가 뚜렷했다.
- **데이터 공개**: HD-DOT와 fMRI 자료를 XNAT.org에 공개했다.

### 저자 주장
- HD-DOT는 fMRI가 금기인 상황에서 분산된 뇌 기능을 지도화하는 실용적 대안이다. 핵심 기술은 고채널 장비, 넓은 시야 광섬유 캡, 머리 전체 해부 광 모형, atlas 공간 집단 분석이다.
- fMRI보다 생태적으로 자연스럽다: 약 10 dB로 사실상 무음이고(MRI >120 dB), 앉은 자세에서 잰다. 미국에서 해마다 MRI 비호환 심박조율기 33만 개가 이식된다는 수치를 든다.
- 모든 알려진 RSN은 표층 피질에 마디가 있으므로, 깊은 구조를 못 봐도 주요 네트워크의 일부는 감시할 수 있다.
- 머리 전체 덮기는 현재 시야에서 50% 미만만 늘리면 가능하다. 착용성은 크게 개선해야 한다. 개인 MRI 없이 atlas head model을 써야 하는 응용이 많을 것이다.

### 한계
- **깊이**: 표층 피질만 본다. 선조체·시상 같은 피질하 구조와 섬엽·operculum 같은 깊은 피질은 측정할 수 없다(저자 명시).
- **표본**: 비교 대상 n = 8, 환자 n = 3. 18명 중 10명이 한쪽 장비에서 탈락했다.
- **비동시 비교**: fMRI와 HD-DOT를 따로 찍었고, 청각 자극 장치도 달랐다.
- **해상도 맞춤**: fMRI를 13 mm로 흐려 HD-DOT에 맞췄다. 표준 6 mm fMRI와 비교하면 일부 과제의 겹침이 낮아진다.
- **장비 형태**: 광섬유 188개를 의자 위 구조물에 매단 고정형이다. 착용형이 아니다.
- **보고 공백**: 언어 과제의 겹침 수치, 시각 반응 정량값, 처리 세부, 탈락 이유가 모두 보충자료에 있어 raw 파일로는 확인할 수 없다.
- **수치 불일치**: 동적 범위를 본문은 "4자릿수", 그림 1c 설명은 ">10⁷"로 적는다. 측정 단위 정의(광 세기 vs 전기 신호)가 다를 수 있다(위키 메모).
- **이해상충**: 교신저자와 대학의 Cephalogics LLC 재정 이해관계.

### 위키 내 다른 페이지와의 관계
- **WashU HD-DOT의 출발점**: 위키의 후속 연구들이 이 장비 계열을 기준으로 삼는다. 전두피 VHD-DOT(9.75 mm)는 이 논문 계열(약 13 mm, 측정 약 1,200–2,500개, 해상도 약 13–16 mm)을 개선 대상으로 소개한다([[fogarty-2025-functional-brain-mapping-using]]). UHD-DOT(6.5 mm)는 13 mm 격자의 해상도 한계를 정량했다([[markow-2025-ultra-high-density-imaging]]). 성인 58명 영화 시청 공개 데이터셋도 같은 WashU HD-DOT에서 나왔다([[sherafati-2025-a-high-density-diffuse-optical]]).
- **fMRI 비교 지표의 차이**: 이 논문은 FC 지도의 공간 상관(r)과 CNR 비율을 쓰고, VHD-DOT는 Dice 계수와 디코딩 정확도를 쓴다([[fogarty-2025-functional-brain-mapping-using]]). 수치를 직접 비교하면 안 된다.
- ⚠️ **민감 깊이**: 이 논문은 "연질막 아래 약 10 mm까지 민감도 유지"라고 쓴다. 위키의 다른 값은 침투 깊이 1.5–2 cm([[pinti-2020-the-present-and-future-use]], 두피 표면 기준으로 보임), 성인 0.5–2 cm([[huppert-2006-a-temporal-comparison-of-bold]])다. 기준면(두피 vs 연질막)이 달라 모순은 아닐 수 있다. 두피–피질 거리를 약 1 cm로 보면 두 값은 대략 맞는다(위키 해석).
- **파장**: 750/850 nm는 [[scholkmann-2014-a-review-on-continuous-wave]]의 "830 nm 근처와 짝지을 파장은 780 nm 미만" 권고 범위에 든다.
- **이식 장치 환자**: 인공와우 착용자에게 fNIRS를 쓴 사례는 [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]].

### 섭식 연구에서의 의미 (위키 해석)
- **resting-state 표현형**: DMN·FPC·DAN 같은 피질 네트워크를 fMRI 수준으로 재므로, 공복 vs 포만, 비만 vs 정상, GLP-1 계열 약물 투여 전후의 피질 FC 비교를 MRI 없이 할 수 있다. 다만 보상 회로의 선조체·섬엽 마디는 빠진다.
- **MRI 금기 집단**: 비만 수술 후 금속 클립, 심박조율기, DBS(예: 섭식장애·비만 대상 DBS 연구) 환자에게도 쓸 수 있다는 근거다. 해당 섭식 DBS 연구 자체는 위키 자료 없음.
- **조용한 환경**: 무음이고 앉은 자세라 음식 냄새·소리·맛 같은 자연스러운 cue 제시에 fMRI보다 유리하다. 하지만 광섬유를 의자 위에 매단 구조라 실제 씹기·삼키기 동작은 시험하지 않았다. 착용형 대안은 [[concept-diffuse-optical-tomography]]의 장비 표 참고.
- **공개 데이터 연습**: XNAT의 HD-DOT/fMRI 쌍 자료와 [[sherafati-2025-a-high-density-diffuse-optical]]의 공개 데이터로 재구성·FC 파이프라인을 미리 익힐 수 있다.

## 관련 페이지
- [[concept-diffuse-optical-tomography]] — DOT hub. 이 논문은 HD-DOT 계보의 기준점(13 mm, 측정 >1,200개).
- [[concept-fnirs]] — 상위 개념.
- [[fogarty-2025-functional-brain-mapping-using]] — 같은 WashU 계열의 후속 VHD-DOT(9.75 mm). fMRI 비교를 Dice·디코딩으로 확장.
- [[markow-2025-ultra-high-density-imaging]] — 13 mm 격자의 해상도 한계와 6.5 mm UHD-DOT.
- [[sherafati-2025-a-high-density-diffuse-optical]] — 같은 장비 계열의 성인 58명 공개 영화 데이터셋.
- [[scholkmann-2014-a-review-on-continuous-wave]] — 같은 해의 CW 장비·방법 리뷰. 다거리 중첩 측정이 단층영상으로 가는 배경.
- [[huppert-2006-a-temporal-comparison-of-bold]] — 단일 채널 수준의 NIRS–BOLD 시간 대응. 이 논문은 공간 대응을 다룬다.
- [[pinti-2020-the-present-and-future-use]] — DOT vs topography, 깊이 한계.
- [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]] — 이식 장치 착용자 광학 영상의 다른 사례.
- [[concept-cue-reactivity]] — 조용한 앉은 자세 측정이 음식 cue 제시 설계에 주는 이점(위키 해석).
- [[concept-prefrontal-cortex-feeding]], [[concept-orbitofrontal-cortex]] — 섭식 fNIRS/DOT의 주 표적과 측정 가능 범위.
