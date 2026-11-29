---
title: "ninjaNIRS: an open hardware solution for wearable whole-head high-density fNIRS (O'Brien 2024)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2024 Biomed Opt Express. ninjaNIRS- an open hardware solution for wearable whole-head high-density functional near-infrared spectroscopy.pdf"
authors: [W. Joseph O'Brien, Laura Carlton, Johnathan Muhvich, Sreekanth Kura, Antonio Ortega-Martinez, Jay Dubb, Sudan Duwadi, Eric Hazen, Meryem A. Yücel, Alexander von Lühmann, David A. Boas, Bernhard B. Zimmermann]
year: 2024
journal: "Biomedical Optics Express 15(10):5625–5644 (2024-10-01; 2024-06-03 접수, 2024-08-23 수락, 2024-09-04 게재). DOI: 10.1364/BOE.531501"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> Boston University(Boas·Zimmermann)가 회로·펌웨어·소프트웨어·3D 프린팅 파일을 모두 공개한 **착용형 전두피 HD-fNIRS**(광원 56, 검출기 최대 192, 실제 사용 144, 567채널×2파장). 섭식 연구자가 볼 점은 다음과 같다.
> - **전두피를 동시에** 볼 수 있다. 전전두(보상 평가·억제)·섬엽 인접 측두·체성감각처럼 섭식 관련 피질을 한 번에 덮는 배치를 실험실 밖에서도 쓸 수 있다는 뜻이다. 다만 본체(가슴 3.8 kg) + 배터리(허리 0.9 kg) + 머리 캡 **910 g**이고, 2024년 시점 데이터 전송은 **USB 유선**이다(Wi-Fi는 개발 중).
> - **설치 시간 5–20분**, 머리카락 상태에 따라 모든 채널을 좋게 만들 수는 없다. 반복 측정·가정 측정을 계획한다면 이 설치 부담을 비용에 넣어야 한다.
> - 인간 데이터는 **n = 3 공 쥐기 시연**뿐이고 진짜 short-separation(<15 mm) 채널이 없어 19 mm 채널 평균을 SS regressor로 썼다. 음식 cue처럼 두피 혈류가 큰 조작에 쓰려면 SS 채널 추가와 검증이 따로 필요하다([[kirilina-2012-the-physiological-origin-of]], [[yucel-2021-best-practices-for-fnirs]]).

# ninjaNIRS: an open hardware solution for wearable whole-head high-density functional near-infrared spectroscopy

- **저널/연도**: Biomedical Optics Express 15(10):5625, 2024. Optica Open Access.
- **소속**: Boston University Neurophotonics Center(교신 Bernhard B. Zimmermann), TU Berlin BIFOLD·IBS Lab(von Lühmann).
- **지원**: NIH NIBIB U01-EB029856("The Neuroscience of Everyday World"), NINDS R24-NS104096.
- **이해상충**: von Lühmann은 NIRx 자문. 시연에는 NIRx NSP2 optode를 썼다.
- **데이터**: 결과 데이터는 공개하지 않음(요청 시 제공). 하드웨어 설계는 openfNIRS.org에 공개.

## 한 줄 요약
광원 56개·검출기 최대 192개를 18 mm 육각 배열로 머리 전체에 배치하는 **오픈 하드웨어 착용형 HD-fNIRS(ninjaNIRS22)**의 회로·멀티플렉싱·펌웨어·소프트웨어를 상세히 공개하고, NEP 36 fW/√Hz·순간 동적 범위 131 dB(LED 출력 조절 포함 170 dB)·8.99 fps 성능과 n = 3 공 쥐기 과제의 영상 재구성 시연을 보고했다.

## 핵심 내용

### 배경
- HD-fNIRS는 일반 sparse fNIRS의 30 mm 대신 15–40 mm의 겹치는 다거리 측정으로 공간해상도·CNR·뇌 활성 특이도를 높인다. HD 이점의 근거로 Markow 등 bioRxiv 2023(제목상 [[markow-2025-ultra-high-density-imaging]]의 선행판으로 보임)을 인용하고, HD 성과로 영화 시청 디코딩, 엄지·새끼손가락 구분, 단어·문장 언어 처리, fMRI 수준 연결성을 든다.
- 상용 HD 장비(Gowerlabs LUMO, Kernel Flow)는 채널 수가 많지만 머리 크기·머리카락 특성 최적화가 진행 중이다. 진입 장벽을 낮추려 **오픈 하드웨어**로 공개(선례: von Lühmann의 openfNIRS, HEGduino). 배경 지형은 [[vidal-rosas-2023-wearable-high-density-fnirs-and]] 참고.

### 개발 이력
- 2016 시작 → **ninjaNIRS20**: optode 24개, 각 optode에 이중파장 LED + silicon photodiode(SiPD)를 8 mm 간격으로 결합(short-separation 목적). 지름 18 mm 패키지라 HD 확장 불가.
- **ninjaNIRS21**: 광원 8·검출기 12로 구조 시험.
- **ninjaNIRS22**(본 논문): 이중파장 광원 56, SiPD 검출기 최대 192 제어. 전두피 구현에는 검출기 144개만 사용(육각 배열, 최근접 18 mm).

### 시스템 구조 (§2)
- **제어 장치**: 제어 보드(FPGA, Lattice Mach XO2) + 검출기 backplane 최대 4개(각 인터페이스 카드 6장, 총 24장 = 192 검출기) + 광원 backplane 1개(카드 7장). 검출기 카드 자리에 IMU 카드를 꽂을 수 있다. 캡은 ninjaCap, 소프트웨어는 MATLAB 기반 ninjaGUI(USB 연결).
- **광원 optode**: 이중파장 LED(735·850 nm, Marubeni SMT735D/850D), 지름 3.0 mm 아크릴 light-pipe가 머리카락을 뚫고 결합. NIRx NSP2 스프링 장착과 호환. 7단계(대략 로그 간격) 출력 **0.7–61 mW peak**. 각 LED가 켜진 시간은 **2% 미만**이라 ANSI Z136.1 피부 노출 안전 한계 안.
- **검출기 optode**: SiPD(Vishay VEMD5160X01, 주광 필터 내장, 활성 면적 7.5 mm²) + 330 MΩ transimpedance 증폭기(OPA810), 50/60 Hz 차폐용 황동 하우징·전도성 필름. 카드당 16-bit ADC(AD7380) 4개, 4× on-chip × 237회 합산 = **948× oversampling**, RP2040이 24-bit로 전송.
- **IMU**: 6축 IMU(ISM330DHCX) 8×16 mm 보드, 카드당 최대 8개 — 움직임 아티팩트 제거·자세 추정용. 몸 여러 곳에 부착 가능.
- **제어 보드 부가 기능**: 보조 아날로그 입력 2개·디지털 I/O 2개(EEG 동기화, 생리 신호 직접 기록), 무선 트리거 수신기(손 리모컨·BNC trigger box), QWIIC 커넥터 4개(GPS·환경 센서 등), Raspberry Pi Zero 2(microSD 저장, 향후 Wi-Fi).
- **전원**: 허리 배터리 박스에 12 V DeWalt 공구 배터리 2개(광고 용량 최대 10 Ah), hot-swap. 고정 측정이면 의료용 전원 공급기.
- **케이스·하네스**: 레이저 컷 아크릴 + 3D 프린팅, 약 110×185×190 mm, 먼지 필터 달린 80 mm 팬(실험실 밖 사용 고려). 시판 아기띠(Infantino Flip)를 개조한 **가슴 장착 ninjaHarness** — 등받이 있는 의자에 앉을 수 있고, optode 200개 캡을 쓰고 벗기 쉽다. splitter box를 어깨끈에 달아 케이블 무게를 어깨로 분산.

### 성능 (§3)
- **무게**: 전두피 구성(광원 56·검출기 144) 배터리 제외 **4.7 kg**, 배터리 포함 **5.6 kg**. 머리에 얹는 ninjaCap + optode **910 g**(오토바이 헬멧보다 훨씬 가볍다고 기술), 배터리·홀더 900 g(허리), 제어 장치 3.8 kg(가슴).
- **전력**: 12 V에서 약 1.9 A. 5 Ah 배터리 실사용 용량 3.7 Ah → 2개로 약 **3.8시간**.
- **광원**: 피크 735/850 nm, FWHM 21/27 nm, 상승·하강 <2 μs. 최저 출력 0.5 mW(735)·0.7 mW(850), 최고 53 mW(735)·61 mW(850)(light-pipe 없이 측정).
- **검출기**: 1% 이내 안정 시간 274 μs → 상태 시작 holdoff 350 μs + 끝 10 μs, **상태 길이 1.25 ms → 초당 800 상태**, 표집 duty cycle 71%.
- **NEP 36.4 fW/√Hz**(850 nm), 116 nW에서 포화 → **순간 동적 범위 131 dB**, LED 출력 조절 39 dB를 더해 **유효 동적 범위 170 dB**. 신호 대 광출력 기울기 1.0045(선형). light-pipe는 투과를 약 50% 줄여 NEP를 두 배로 만든다(측정은 light-pipe 없이). 실제 실험에서는 89 상태 멀티플렉싱으로 duty cycle이 89분의 1로 더 줄어든다.
- **드리프트**: 60분, 1분 창 최대 변화 0.12%(735)·0.073%(850), rms 0.030%·0.019%. 검출기 간 전기적 crosstalk은 1 Hz 대역에서 측정 불가 수준.

### 멀티플렉싱 (§4)
- 시간 멀티플렉싱 + 암(dark) 상태로 주변광 추정 + **공간 멀티플렉싱**(머리를 광원 묶음 7구역 A–G로 나눠 멀리 떨어진 LED를 동시 점등). 각 LED는 프레임마다 **두 번** — 고출력(long 채널)·저출력(가까운 채널은 고출력에서 포화).
- 프레임당 89 상태(저출력 17 + 고출력 72) → **8.99 fps**. 공간 멀티플렉싱 없이는 175 상태 → 4.57 fps. 대가로 공간 멀티플렉싱 시 **최근접(18 mm)·2번째(33 mm) 검출기만** 측정 가능(3번째는 다른 동시 점등 LED와 crosstalk).
- 데이터율 상태당 533 bytes × 800 = **426 kB/s**(멀티플렉싱 방식과 무관).

### 펌웨어·소프트웨어 (§5–6)
- FPGA 상태 머신: RAM B(1.25 μs 단위 내부 이벤트, 1000 상태; ADC 237회 트리거)와 RAM A(1.25 ms 단위, 어떤 LED를 어떤 출력으로 켤지 = 멀티플렉싱 상태). USB 바쁠 때 대비 8 MB PSRAM FIFO.
- ninjaGUI: AtlasViewer로 만든 probe geometry 파일을 읽고, **LED 출력 보정(약 25초, 7단계 + dark)** → LED별 최적 HIGH/LOW 출력 자동 선택 → 채널별 dark level(주변광) 지도와 dark 신호 power spectrum 표시(실내 PWM LED 조명이 멀티플렉싱 주파수 근처면 오염) → **1초마다 갱신되는 신호 품질 지도**에서 가장 나쁜 광원·검출기를 짚어 머리카락 정리 유도.
- 실측: 햇빛 드는 창가에서는 주변광 누설, 블라인드 + 검은 샤워캡으로 dark level < 10⁻⁴. 포화 기준 0.7 AU.
- 신호 최적화에 **5–20분**(광원 56·검출기 144). 좋은 피험자에서 567채널×2파장의 거리별 신호가 **60 mm 넘어서도** 잡음 바닥(약 4×10⁻⁶ AU) 위.

### 인간 시연 (§7)
- **n = 3**, 오른손 공 쥐기 5 s / 휴식 15 s × 14회 = 5분 run, 3 run(총 42회). Boston University IRB 승인.
- 최근접(19 mm)·2번째(33 mm) 검출기 → 파장당 **567채널**. 자체 optode 200개를 아직 만들지 못해 **NIRx NSP2 dual-tip optode**를 사용(자체 optode보다 성능이 약간 더 좋았다).
- 처리: 광학밀도 변환 → 0.5 Hz 저역통과 → Homer3 GLM(−2–16 s 연속 Gaussian 기저, **모든 19 mm 채널 평균을 short-separation regressor**, 3차 다항식 drift) → HRF 5–10 s 평균 채널 지도와 두피·뇌 영상 재구성. 그림(Fig. 10)에 HbO 증가 영역과 ROI 시간경과(피험자 간 표준오차)를 제시. 정량 통계는 없음.

### 고찰·향후 개선 (§8)
- NEP 36 fW/√Hz·131 dB는 기존 SiPD 착용 시스템보다 **3배 이상 좋고** 최고 SiPD 시스템과 비슷. SiPM을 쓰면 **< 5 fW/√Hz** 기대 → 어둡고 굵은 머리카락 피험자 포함률 향상.
- 신호 최적화가 빨랐던 이유: 7단계 LED 출력, 2단계 출력 측정, <1 s 실시간 피드백, 머리카락에 접근 가능한 열린 캡. 그래도 HD 배열은 optode 사이 틈이 좁아 머리카락을 옆으로 치우면 이웃 optode 밑으로 들어가기 쉽고(특히 긴 머리), **모든 채널에서 "최적" 신호는 얻지 못한다**("최적" = 0.01–0.7 AU; 향후 scalp coupling index·pulse spectral power 기준 검토).
- 개선 계획: 동시 점등 LED별 개별 출력, peak > 1 W LED(duty <2%라 ANSI 범위 내; 어두운 피부·머리카락에 유리), SiPM 검출기, 상태 표집 900→650 μs로 1000 상태/s(+20% frame rate), 850 nm 단일 파장 시 8.99→14.04 fps, Raspberry Pi Wi-Fi로 **USB 무선화** 및 onboard 저장.

### 내부 불일치·주의점
- **최근접 거리**: 본문 §2·§4·Fig. 6 근처는 18 mm, §7 측정은 "nearest neighbor (19 mm)"로 적었다.
- **LED 출력 범위**: §2.1은 0.7–61 mW, §3.2 실측은 최저 0.5 mW(735 nm), §8은 "0.7 mW to 70 mW".
- **표집 시간**: §5는 1250 − 360 = 890 μs, §8은 "900 μs"로 적었다.
- **"Short-separation" regressor가 19 mm 채널 평균**이다. 이 위키의 다른 페이지들이 쓰는 SS 기준(<15 mm, 성인 최적 8 mm — [[yucel-2021-best-practices-for-fnirs]])보다 길어 뇌 신호 일부를 포함할 수 있다. 논문은 이 선택을 따로 논의하지 않는다.
- "오픈 하드웨어" 시스템이지만 시연은 상용(NIRx) optode로 했고, 결과 데이터는 공개하지 않았다.
- 성능 수치는 벤치 측정(light-pipe 없음, 적분구)이라 실제 머리 위 성능은 그보다 낮다(논문도 light-pipe 50% 손실, 89배 duty 감소를 명시).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 논문은 "장비·HD" 축의 오픈 하드웨어 사례.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — 착용형 HD-fNIRS/DOT의 지형도. NinjaNIRS를 민주화·오픈소스 사례로 들고, 전두피·무선·머리카락 과제를 정리했다. 본 논문은 그중 전두피·머리카락(실시간 결합 피드백) 과제에 대한 한 해답이고, 무선은 아직 미해결.
- [[fogarty-2025-functional-brain-mapping-using]] — 같은 시기 전두피 HD 장비의 다른 계열(WashU, fiber 기반 [[concept-diffuse-optical-tomography|VHD-DOT]], 광원 255·검출기 252). 착용성 vs 밀도·성능 비교 대상.
- [[markow-2025-ultra-high-density-imaging]] — HD 밀도를 더 높인 UHD-DOT(6.5 mm). 본 논문이 HD 이점의 근거로 인용.
- [[middell-2026-cedalion-tutorial-a-python-based]] — 같은 Boston–Berlin 그룹의 분석 프레임워크. ninjaNIRS 계열 HD 데이터의 GLM·영상 재구성을 Python으로 처리하는 사례가 실려 있다.
- [[yucel-2021-best-practices-for-fnirs]] — §3.3.3(장비 개발 논문 보고 항목: 블록도, crosstalk, 안전 기준, phantom 평가)과 대어 볼 사례. 본 논문은 벤치 성능은 상세하나 phantom 영상 평가는 없다.
- [[von-luehmann-2020-using-the-general-linear]] — §7 처리(GLM + Gaussian 기저 + SS regressor + 다항식 drift)의 방법론 원형.
- [[kirilina-2012-the-physiological-origin-of]] — 19 mm "SS" 채널로 두피 혼입을 충분히 뺄 수 있는지 판단할 때의 생리적 배경.
- [[yucel-2025-quantifying-the-impact-of-hair]] — 같은 BU 그룹이 NinjaCap으로 115명의 머리카락·피부 효과를 정량. 꼼꼼한 착용(최대 20분)이 SCI를 6–21% 올림.
