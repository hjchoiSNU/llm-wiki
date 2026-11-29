---
title: "NIRS-BIDS: Brain Imaging Data Structure extended to near-infrared spectroscopy (Luke 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Sci Data. NIRS-BIDS- Brain Imaging Data Structure Extended to Near-Infrared Spectroscopy.pdf"
authors: [Robert Luke, Robert Oostenveld, Helena Cockx, Guiomar Niso, Maureen J Shader, Felipe Orihuela-Espina, Hamish Innes-Brown, Stephen Tucker, David Boas, Meryem A. Yücel, Remi Gau, Taylor Salo, Stefan Appelhoff, Christopher J. Markiewicz, David McAlpine, The BIDS Maintainers, Luca Pollonini]
year: 2025
journal: "Scientific Data 12:159 (2025). DOI: 10.1038/s41597-024-04136-9"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]] 데이터를 **BIDS 폴더·파일명 규칙**으로 정리하는 표준(BIDS v1.8.0에 병합, 2023 승인)을 설명한 데이터 기술 논문이다. 새 실험 결과는 없다.
> - 섭식 fNIRS 연구에서 실용적으로 중요한 규칙: fNIRS 장비에 **내장된** 가속도계·심박·호흡 센서 자료는 SNIRF의 `aux` 필드에 넣는다. **별도 장비**로 잰 심박·피부전도·호흡은 SNIRF에 넣지 말고 BIDS physiological recordings 규격으로 따로 저장한다. EEG·음성·영상 자극도 각자의 BIDS 폴더에 둔다. SPA-fNIRS([[scholkmann-2022-systemic-physiology-augmented-functional]])식 다중 측정 설계라면 처음부터 이 구조로 저장해야 나중에 공개·재분석이 쉽다.
> - `participants.tsv`에 나이를 넣으라는 이유가 **연령별 DPF 선택**이라는 점도 기억할 만하다. 섭식 연구라면 BMI·공복 시간 같은 변수도 같은 표에 둘 수 있다(원문은 나이 예시만 듦).
> - 주의: NIRS-BIDS는 **채널을 "파장 하나의 광 신호"로 정의**한다. 보통 쓰는 "source–detector 쌍 = 채널" 정의([[stute-2025-the-fnirs-glossary-project-a]], [[yucel-2021-best-practices-for-fnirs]])와 다르므로, 채널 수를 보고할 때 어느 정의인지 밝혀야 한다.

# NIRS-BIDS: Brain Imaging Data Structure Extended to Near-Infrared Spectroscopy

- **저널/연도**: Scientific Data 12:159 (2025), Article. Open access.
- **저자·소속**: 제1저자 Robert Luke(Macquarie University Hearing; AE Studio), 교신 Luca Pollonini(University of Houston; Basque Center on Cognition, Brain and Language). Donders(Oostenveld), Boston University(Boas, Yücel), BIDS maintainers 등 참여.

## 한 줄 요약
fNIRS 커뮤니티가 공통 파일 포맷 SNIRF(2022 승인)는 갖췄지만 연구 데이터 전체를 어떻게 조직할지 표준이 없었다. 그래서 MRI·EEG·MEG 등에 쓰이던 BIDS를 NIRS로 확장(BEP 절차 → BIDS Steering Group 검토 → **BIDS v1.8.0** 병합)하고, 필수·권장 파일 구성, fNIRS 고유 개념(optode, 파장별 채널, short channel, 좌표)의 표기법, 공개 예제 데이터셋 4개, 변환·검증 도구, 데이터셋 생성 5단계를 제시했다.

## 핵심 내용

### 배경
- fNIRS 장비는 optode 배치·헤드기어, 광 전달 방식, 파장 수, 휴대성, 측정 원리(CW·TD·FD)가 제각각이지만 얻는 데이터 유형은 비슷하다. 공통 저장 전략을 세울 수 있다는 뜻이다.
- **BIDS**는 계층적 폴더 구조와 메타데이터 규격으로 이루어진 커뮤니티 표준이다. MRI에서 시작해 MEG, EEG, iEEG, PET, 유전체, 현미경 자료로 확장됐다. FAIR 원칙(findability, accessibility, interoperability, reusability)을 따르며, INCF가 채택·지지한다(원문 본문에는 "ICNF"로 오기).
- 저자들이 기대하는 핵심 효과는 공개 데이터셋이 넓게 퍼지면서 **개인 수준 신뢰도·반복성**을 평가하는 새 지표·방법을 개발하는 것이다.
- 명칭은 NIRS-BIDS지만 현재 내용은 대부분 기능적(f)NIRS 데이터를 위한 것이고, 근육 생리 등 다른 NIRS 용도로 넓힐 여지를 남겼다.

### 데이터셋 구조 (Fig. 1)
- 피험자별 하위 폴더(`sub-01/` …), 필요하면 세션 폴더(`sub-01/ses-01/`), 그 안에 모달리티 폴더(`nirs/`, `eeg/` 등).
- **필수**: `dataset_description.json`(연구 개요·저자·감사), `participants.tsv`(참가자 목록, 나이 같은 선택 인구통계 — 통계 모형이나 **연령별 광경로 인자 선택**에 쓰도록).
- **선택**: `sourcedata/`(벤더 원본 등 비-BIDS 파일), `code/`(변환·처리 코드), `derivatives/`(영상 재구성 같은 후처리 결과).
- `nirs/` 안 파일명 규칙: `sub-YY_task-XX_nirs.snirf`, 세션·run이 있으면 `sub-YY_ses-1_run-1_task-XX_nirs.snirf`.
  - `*_nirs.json`: 측정 설정과 과제 설명(필수 메타데이터).
  - `*_channels.tsv`: optode 쌍, 파장, 샘플링 주파수 등 채널 속성.
  - `*_optodes.tsv`, `*_coordsystem.json`: optode 종류와 실측/표준 좌표(권장, 비필수).
  - `*_events.tsv`: 패러다임 이벤트가 있으면 onset, trial type, duration, 반응 등을 반드시 기록.

### fNIRS 고유 규정
- **CW-fNIRS 대상**. FD·TD로는 장비가 보급되는 대로 확장 예정.
- **SNIRF만 지원**. 벤더 고유 포맷은 SNIRF로 변환이 필수다. BIDS 메타데이터 파일은 SNIRF 안 정보를 일부 **의도적으로 중복**한다(SNIRF와 독립성 확보, 사람·기계가 읽기 쉬운 검색성). **BIDS 호환 SNIRF 파일에는 run 하나만** 담는다(SNIRF 자체는 여러 기록을 한 파일에 담을 수 있음).
- **용어**: source = 발광 장치, detector = 광전 변환기, optode = 둘 중 하나. transmitter·receiver 같은 다른 용어는 쓰지 않는다. **채널 = 단일 파장의 광 신호**(기존 BIDS와의 호환 때문). 그래서 source–detector 한 쌍에 서로 다른 파장의 채널이 보통 2개 이상 있다.
- **좌표**: 전자기 digitizer 실측 좌표(x, y, z) 또는 표준 좌표(`std_coord_x/y/z`, 예: MNI). 해부학적으로 맞는 3D 좌표가 바람직하지만, 역사적 이유로 template 머리 위의 평면 배치만 있으면 x·y만 주고 **z는 n/a**로 둔다.
- **short channel**: 제조사마다 구현(전용 source, 전용 detector, 헤드기어 기구)이 달라 `*_nirs.json`의 `ShortChannelCounts` 필드와 `*_channels.tsv`의 `short_channel` 열로 표시한다.
- **보조 센서**: 같은 장비에 통합된 가속도계·자이로·자력계·심박·호흡 센서 자료는 **SNIRF `aux` 필드**에 함께 저장한다. **다른 장비**로 동시에 잰 자료(예: 별도 심박계)는 SNIRF에 넣지 않고 해당 BIDS 규격(physiological and other continuous recordings)으로 저장한다.

### 공개 예제 데이터셋 4개 (OSF·Zenodo·Donders Repository)
| 데이터셋 | n | 과제·설계 | 배열 |
|---|---|---|---|
| Cockx 등, 자동/비자동 손가락·발 움직임 | 24 | 12자리 순서 tapping, 학습된(자동) vs 새 순서(비자동) × 이중과제 유무, block design | long 24 + short 12 채널. 좌측 M1, 좌측 전운동, 양측 DLPFC, 양측 후두정 |
| Luke & McAlpine, Motor task | 5 | 왼손 tapping / 오른손 tapping / 무운동, block design | source 8 · detector 8 + short-channel detector 8, 운동피질 |
| Luke 등, 수동 청각 과제 | 17 | 말소리 / 잡음 / 무자극, block design | source 16 · detector 16 + short detector 8. 청각피질·후두엽·좌측 IFG |
| Shader 등, 능동 시청각 과제 | 17 | 청각 말소리 / 시각 말소리 / 무자극, block design | source 16 · detector 16 + short detector 8. 같은 영역 |
- BIDS GitHub에는 도구 시험용 **0바이트 예제 데이터셋**도 있다.

### 도구
- **bids-validator**: 브라우저에서 파일 업로드 없이 누락 데이터·메타데이터를 검사.
- fNIRS→BIDS 변환 전용 도구(Luke & McAlpine 2021), 온라인 플랫폼 **BfNIRS Cloud**(생성·편집·검증·공유).
- NIRS-BIDS 읽기 지원: MATLAB의 Homer3, FieldTrip, Brainstorm, QT-NIRS, Brain AnalyzIR, Python의 MNE-BIDS·MNE-NIRS. 예: BIDS로 저장 → QT-NIRS로 품질 점검 → FieldTrip으로 전처리 → MNE-NIRS로 GLM.

### 개발 과정 (Methods)
- Society for fNIRS 협력망의 NIRS 연구자·벤더와 가상 회의로 시작해, 소그룹이 BIDS 거버넌스와 함께 공식 **BEP(BIDS Extension Proposal)**를 작성하고 커뮤니티 의견을 주기적으로 받았다.
- 거의 완성 단계였던 SNIRF 개발이 도움이 됐다. 반면 SNIRF와 BIDS 원칙 사이의 내용 충돌·중복, 그리고 EEG·MEG 등 다른 BEP와 용어·접근이 다르다는 점은 어려움이었다. 다른 BEP 개발자와 BIDS maintainers의 참여로 해결했다.
- 합의 후 BIDS Steering Group 검토, 공개 예제 준비, validator 갱신을 거쳐 **BIDS v1.8.0**으로 병합했다.

### NIRS-BIDS 데이터셋 만드는 5단계
1. 벤더 고유 파일을 **.snirf로 변환**(필수).
2. 폴더 구조를 만들고 SNIRF 파일 이름을 바꿔 복사.
3. 보조·다중모달 데이터 추가. EEG-NIRS 다중모달이나 오디오·비디오 자극은 SNIRF에 다 담을 수 없고 권하지도 않는다 → 별도 BIDS 모달리티 폴더(`eeg/` 등)와 자극 파일(.wav, .mov)로.
4. 누락된 실험 수준 메타데이터 추가(온톨로지 링크 — NIRS Glossary Project([[stute-2025-the-fnirs-glossary-project-a]])나 OntoNIRS, atlas 정보, 저자 목록, 인용 방법 등).
5. BIDS validator로 검증.

### 고찰 요지
- fNIRS 공개 데이터는 다른 영상법보다 아직 적다. optode 배치·쌍, 측정 원리, 장비 설계가 표준화되지 않아 데이터 비교·재사용이 어렵기 때문이다. SNIRF(2022)와 NIRS-BIDS(2023)가 이 문제를 겨냥한다. 주요 제조사는 모두 SNIRF 저장을 지원한다.
- EEG–fNIRS 다중모달 연구와 수십 개 optode·수백~수천 채널의 고밀도 배열, short channel 사용 증가에 메타데이터 조직이 특히 중요해진다.

### 한계와 내부 문제
- 데이터 기술(표준 설명) 논문이라 효과 크기·검증 수치가 없다.
- 이 논문은 Glossary Project 주소를 fnirsglossaryproject.github.io로, 용어집 논문은 openfnirs.org 페이지로 안내한다(둘 다 공식 경로일 수 있음).
- 본문에 BIDS를 지지하는 기관명을 "ICNF"로 적었으나 같은 문장의 URL은 incf.org(International Neuroinformatics Coordinating Facility)다 — 오기.
- **채널 정의 불일치**: 이 표준의 "채널 = 파장 하나"는 [[yucel-2021-best-practices-for-fnirs]] Table 2의 "같은 optode 쌍에서 나온 여러 파장·HbO/HbR 시계열은 같은 채널" 정의, 그리고 채널을 "source와 detector 사이 영역"으로 정의한 [[stute-2025-the-fnirs-glossary-project-a]]와 다르다. 저자들도 커뮤니티 관용과 다르다는 점을 인정하고, BIDS 호환성을 위해 선택했다고 밝힌다.
- 현재 범위는 CW뿐이며 FD·TD 지원은 향후 과제다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 데이터 저장·공유 표준 축.
- [[yucel-2021-best-practices-for-fnirs]] — §7.1이 SNIRF·BIDS 호환을 권고했다. 이 논문이 그 BIDS 규격을 구체화했다.
- [[stute-2025-the-fnirs-glossary-project-a]] — 같은 해 나온 용어 표준. NIRS-BIDS 5단계 중 4단계가 온톨로지 링크로 이 용어집을 예로 든다. 채널 정의가 서로 다르다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 같은 데이터를 여러 팀이 분석한 many-analyst 재현성 연구(FRESH). 공유 가능한 표준 데이터 구조가 이런 연구의 전제가 된다.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 전신 생리를 함께 재는 SPA-fNIRS. 내장 센서는 SNIRF `aux`에, 별도 장비 생리 신호는 BIDS physio 규격으로 저장하는 규칙이 바로 적용된다.
- [[von-luehmann-2020-using-the-general-linear]] — short-separation 회귀를 쓰는 GLM. `short_channel` 열 표기가 이런 분석 파이프라인의 입력이 된다.
- [[ward-2026-full-model-optimisation-of-the]] — FRESH 데이터를 .snirf로 읽어 파이프라인을 최적화한 논문. 표준 포맷이 자동 분석 도구의 입력이 되는 사례.
- [[kawaguchi-2025-phantom-for-standardization-in-functional]] — 장비 표준 phantom 논문. 장비마다 파장·흡수 스펙트럼에 따라 신호 크기가 달라지므로 공유 데이터에 파장 정보가 필요하다.
