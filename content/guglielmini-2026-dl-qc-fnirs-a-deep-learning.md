---
title: "DL-QC-fNIRS: a deep learning tool for automated quality control in fNIRS signals (Guglielmini 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Neurophotonics. DL-QC-fNIRS- a deep learning tool for automated quality control in functional near-infrared spectroscopy signals.pdf"
authors: [Sabino Guglielmini, Zhuofei Chen, Martin Wolf]
year: 2026
journal: "Neurophotonics 13(1):015001 (Jan–Mar 2026; published online 2025-12-29). DOI: 10.1117/1.NPh.13.1.015001"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]] 채널 품질 판정을 "**심박 맥동이 신호에 꾸준히 보이는가**"라는 하나의 생리 기준으로 정의하고, 이를 개인별 심박 대역으로 맞춘 wavelet scalogram + CNN(GoogLeNet)으로 자동화한 도구. 결합 자료 hold-out에서 정확도 **91.89%**, 저품질 F1 **87.84%**로, 흔히 쓰는 고정 임계값 CV > 15%(재현율 16.84%)와 SCI < 0.75(특이도 77.37%)의 한쪽으로 치우친 오류를 피했다. 코드 없이 쓰는 MATLAB GUI와 사전학습 모형이 공개돼 있어 섭식 fNIRS 파일럿에서 **QC 기준을 표준화**하기 좋다. 단 **성인 resting-state 자료만으로 학습·검증**됐고 저자들도 과제 유발 반응을 아티팩트로 오인할 수 있다고 경고하므로, 식사·음식 cue 과제 자료에 적용하려면 자기 자료로 재학습하거나 검증이 필요하다. 반지도 대안은 [[gerloff-2024-nireject-toward-automated-bad]].

# DL-QC-fNIRS: a deep learning tool for automated quality control in functional near-infrared spectroscopy signals

- **저널/연도**: Neurophotonics 13(1):015001(2026년 1–3월호). 2025-09-23 접수, 2025-12-03 수정, 2025-12-12 수락, 2025-12-29 온라인 게재. CC BY 4.0.
- **소속**: University Hospital Zurich / University of Zurich Biomedical Optics Research Laboratory(신생아과), ETH Zurich D-ITET. 교신 Sabino Guglielmini(Guglielmini·Chen 공동 기여). UZH Candoc/Postdoc Grant FK-24-050.
- **이해관계**: Martin Wolf는 OxyPrem AG 이사회 의장·공동창업자.
- **코드·자료**: GitHub `zhuofeichen312/DL-QC-fNIRS`(GUI 소스, 학습 스크립트, 사전학습 모형, 사용 자료).

## 한 줄 요약
HbO 신호를 subject별로 찾은 심박 대역으로 필터한 뒤 **Morlet CWT scalogram**(224 × 224 RGB, 심박 대역을 고정 행에 정렬)으로 바꿔, 사전학습 CNN 4종(SqueezeNet, GoogLeNet, ResNet-50, EfficientNet-B0)을 전이학습으로 학습해 **segment 단위 고/저품질 이진 분류**를 했다. 독립 resting-state 자료 2개(NIRSport 1·2)와 결합 자료에서 GoogLeNet이 최고였고(결합 자료 교차검증 정확도 93.10%, hold-out 91.89%), CV·SCI보다 F1이 높고 민감도–특이도 균형이 좋았다. 오픈소스 MATLAB GUI로 배포.

## 핵심 내용

### 배경
- optode–두피 접촉 불량, 움직임, 생리 간섭은 저품질 채널을 만들고, 이를 거르지 않으면 집단 결과가 편향되는데도 공식 절차를 보고하는 논문은 소수다([[gerloff-2024-nireject-toward-automated-bad]]: 32%만 보고).
- 기존 지표의 두 한계: (1) **고정·사용자 정의 임계값**, (2) 기록 전체를 하나의 값으로 요약해 **시간에 따른 품질 변화**를 놓침(처음엔 맥동이 뚜렷하다가 optode가 밀려 나빠지는 채널, 짧은 움직임 때문에 지표만 일시적으로 떨어지는 채널).
- CV·SNR은 임계값이 연구·장비마다 제각각이고, SCI·심박 검출처럼 생리에 근거한 지표도 일시 아티팩트에 흔들리거나 일부 생리 정보가 있는 채널을 버린다. 다중 특징 복합 지수는 정확하지만 복잡하고 자료별 보정이 필요하다.

### 자료와 라벨
- **Dataset 1**: 건강한 성인 **40개 기록**, NIRSport 1(NIRx), 전두부 long-separation **20채널(30 mm)** + short-separation **8채널(8 mm)**, 760·850 nm, 7.812 Hz, 1780 s 휴식. 채널마다 356 s segment 5개 → **5600 segment**(40 × 28 × 5). 저품질 3347(59.8%), 고품질 2253(40.2%).
- **Dataset 2**: 이전 hyperscanning 연구의 성인 **92개 기록**, NIRSport 2, long-separation 14채널(전전두 6, 좌·우 측두-두정 각 4) + short-separation 8채널, 8.719 Hz, 눈 감은 휴식 2312 s. 462.5 s segment 5개 → **5060 segment**. 고품질 3227(63.8%), 저품질 1833(36.2%).
- **결합 자료**: 10,660 segment(고품질 5480 = 51.4%, 저품질 5180 = 48.6%). 장비·배치·품질이 다른 자료를 섞어 일반화를 노림.
- 라벨: 자체 GUI에서 **CWT scalogram을 보고 한 명의 전문가가** 판정(Dataset 1은 단일 평가자로 명시). 고품질 = 창 전체에 연속적이고 안정적인 심박 대역 진동. 저품질 = 심박 맥동이 없거나 끊기거나 아티팩트(움직임 광대역 burst, 검출기 포화)에 가려짐. 움직임이 심박 성분을 누른 segment는 저품질.

### 전처리 — 개인별 심박 대역
- 광강도 → OD → mBLL(DPF 6)로 **HbO**만 사용(HbR보다 대비·SNR이 높다는 이유). OD 대신 HbO에서 필터·변환해도 최종 통계에 차이가 없다는 선행연구 인용.
- 고정 심박 대역(0.5–2.5 Hz, 30–150 bpm)은 개인차를 반영하지 못하고 인접 잡음 peak를 포함할 수 있다 → **spectral fitting**: Welch PSD(Hamming, 50% 겹침) → 3차 Savitzky–Golay 평활 → log 스펙트럼에 3차 다항식을 맞춰 **1/f 비주기 성분 제거** → 전체 주파수 범위에서 prominence > 0.5 dB peak 탐지 → Gaussian 적합으로 중심 주파수(CF)·FWHM 추정. 대역폭은 더 보수적인 **FW10M**(최대값 10% 지점 폭).
- 대역 추정에는 좋은 채널만 사용: **QT-NIRS**로 CQI > 0.9, SCI > 0.8, cardiac PSD peak > 0.1인 채널을 고르고, 없으면 CQI 임계를 단계적으로 완화. subject별 대역 = 중앙값 CF ± 중앙값 FW10M/2.
- 각 segment를 그 대역으로 band-pass → Morlet CWT 크기 → 채널 안 segment들끼리 정규화 → jet colormap RGB. **심박 대역을 30번째 행에 오도록** 주파수 축을 자르고 채우고, 시간 축은 bilinear 보간으로 맞춰 **224 × 224** 이미지. 이 정렬이 정확도와 일반화를 크게 높였다고 보고.

### 모형과 평가
- 사전학습 CNN 4종을 전이학습(마지막 층 교체, 새 층 학습률 10배). MATLAB R2023b, GTX 1080 Ti.
- **subject 단위 분할**(정보 누설 방지): 자료마다 subject의 90% 개발 세트, 10% 독립 hold-out. 개발 세트에서 subject 단위 계층 10-fold 교차검증. class weight, L2 1 × 10⁻⁴, 무작위 이동·확대·자르기 증강, 15 epoch early stopping, Adam lr 1 × 10⁻⁴, batch 32, 최대 50 epoch. 모든 구조·자료에 같은 hyperparameter.
- **저품질 = 양성**. accuracy, precision, recall, specificity, F1. 구조 비교는 Friedman → Wilcoxon(BH-FDR), Cliff's δ. hold-out에서 CV·SCI와 비교는 **McNemar**(연속성 보정).
- 비교 기준: **CV > 15%** = 저품질(원시 광강도), **SCI < 0.75** = 저품질(원저자 권장값, 고정 0.5–2.5 Hz 대역).

### 결과
**교차검증(10-fold, subject 단위; 평균 ± SD)**

| 자료 | 최고 모형 | 정확도 | F1 | 구조 간 차이 |
|---|---|---|---|---|
| Dataset 1 | GoogLeNet | 89.20 ± 1.17% | 90.57 ± 0.99% | 네 구조 88.55–89.20%, 차이 없음(p > 0.05) |
| Dataset 2 | GoogLeNet | 91.00 ± 0.89% | 87.83 ± 1.01% | Friedman χ² = 9.12, p = 0.028, 사후 쌍별 차이 없음(모두 p ≥ 0.18) |
| 결합 | GoogLeNet | **93.10 ± 1.09%** | **92.71 ± 1.00%** | Friedman χ² = 7.32, p = 0.062(차이 없음) |

- 학습 시간: EfficientNet-B0가 가장 길었다(결합 자료 83.66분 vs GoogLeNet 26.09분, SqueezeNet 12.48분). GoogLeNet 선택은 통계적 우위가 아니라 **일관된 최고 평균과 계산 효율** 때문이라고 명시.
- segment당 추론 시간(약 200 ms 전처리 포함): SqueezeNet 201 ms, GoogLeNet 202 ms, ResNet-50 204 ms, EfficientNet-B0 209 ms.

**독립 hold-out 비교(GoogLeNet vs CV vs SCI)**

| 자료 | 방법 | 정확도 | Precision | Recall | F1 | 특이도 |
|---|---|---|---|---|---|---|
| Dataset 1 | CV | 63.93 | 96.88 | 23.66 | 38.04 | 99.33 |
| | SCI | 82.32 | 82.26 | 96.01 | 88.61 | 47.80 |
| | **DL-QC** | **89.11** | 91.67 | 93.27 | **92.46** | 78.62 |
| Dataset 2 | CV | 79.45 | 33.33 | 0.89 | 1.74 | 99.54 |
| | SCI | 86.00 | 62.59 | 77.68 | 69.32 | 88.13 |
| | **DL-QC** | **90.00** | 73.95 | 78.57 | **76.19** | 92.92 |
| 결합 | CV | 71.62 | 94.03 | 16.84 | 28.57 | 99.46 |
| | SCI | 84.14 | 77.76 | 92.00 | 84.26 | 77.37 |
| | **DL-QC** | **91.89** | 88.80 | 86.90 | **87.84** | 94.43 |

(단위 %, 저품질 = 양성. Table 4–6에서 정리.)
- **CV**는 지나치게 보수적인 필터: 특이도는 거의 완벽하지만 저품질을 대부분 놓친다. **SCI**는 재현율은 높지만 고품질 채널을 많이 버린다(Dataset 1 특이도 47.8%).
- McNemar: Dataset 1에서 DL-QC가 SCI(χ² = 48.79)·CV(χ² = 352.00) 모두보다 유의(p < 0.001). Dataset 2에서는 CV 대비 유의(χ² = 143.06, p < 0.001)지만 **SCI와는 오류 양상 차이가 유의하지 않았다**(χ² = 1.30, p = 0.254). 결합 자료에서는 SCI(χ² = 18.99)·CV(χ² = 496.03) 모두 대비 유의(p < 0.001).

### 소프트웨어
- 오픈소스 MATLAB GUI. `.snirf`·`.nirs`(Homer2/3 호환)·구조화 `.mat`(필수: OD `d`, probe `SD`; 선택: `t`, `s`, `aux`, `age`) 입력. 나이를 주면 **연령 의존 DPF** 적용. 단일·일괄 처리.
- **Pipeline A**(사전학습 모형 적용): 4개 구조 중 선택 → segment별 색 표시(빨강 저품질, 초록 고품질)와 **채널별 고품질 비율(%)**. 사용자가 segment 수를 정하고, 비율로 채널 유지 기준을 유연하게 정할 수 있다.
- **Pipeline B**(맞춤 학습): scalogram·스펙트럼을 보며 라벨링하는 도구(자동 저장), 80:10:10 분할, 학습 후 CV(> 15%)·SCI(< 0.75)와 나란히 비교 보고서.

### 고찰·한계(저자)
- 성능 원천: (1) **개인별 심박 대역**으로 맥동을 정밀하게 분리(Phoebe에도 비슷한 개념이 있으나 여기서는 DL에 통합), (2) scalogram이 시간 변화(일시적 burst는 무시하고 지속적 맥동 소실은 탐지)와 여러 품질 특징(맥동 강도·연속성, 주파수별 잡음, spike·계단 변화)을 함께 담음. 단 실제 비교 대상은 단일 지표(CV·SCI)뿐이었다고 인정.
- segment 단위라 짧은 움직임 뒤 결합 소실과 회복을 시간 해상도 있게 보여준다. resting 자료라 6–7분 segment를 썼지만 심박 주기가 여러 번 들어가면(10–15 s) 더 짧은 창에도 쓸 수 있고, 정규화된 이미지라 원래 샘플링률과 대체로 무관하다고 주장(검증은 향후 과제).
- **한계**: 모두 **성인 resting-state**. 과제 유발 HbO 급증은 학습에 없던 비정상성이라 **아티팩트로 오인될 수 있다**. 결합이 괜찮아도 일부 움직임이 맥동을 가리면 저품질로 분류될 수 있다. 라벨 품질에 종속(다수 전문가 합의·active learning 제안). CNN 해석 가능성 부족(class activation mapping 등 미적용 — colormap·가장자리 효과에 반응하는지 확인 못 함). CV·SCI는 흔한 기본 임계값으로만 비교. HbR 미사용(향후 HbO·HbR scalogram 동시 입력, 흡광 부공간 직교 성분 같은 비혈역학 성분 활용 제안). 오프라인 검증만(실시간 슬라이딩 창은 향후).
- 비슷한 하드웨어(같은 제조사 NIRx의 두 기종) 사이의 일반화만 보였고, 다른 제조사·샘플링률 검증이 필요하다고 명시.

### 내부 불일치·주의점
- **Dataset 2 segment 수가 맞지 않는다**: 92개 기록 × 22채널(14 long + 8 short) × 5 segment = 10,120인데 보고값은 5060(= 46 × 22 × 5). 기록 수나 채널 수 정의 중 하나가 본문과 다르다.
- 결과 절은 Dataset 2를 "저품질이 **작은 소수**"라고 하지만 라벨 분포는 저품질 36.2%다. 또 Dataset 2를 "higher-quality signals"라 부르는데, hold-out 저품질 F1은 Dataset 1(92.46%)보다 Dataset 2(76.19%)가 낮다.
- 초록은 결합 자료에서 "**>93%** 정확도"라고 하는데, 이는 교차검증 값(93.10%)이고 독립 hold-out 정확도는 91.89%다(고찰은 "92%"라고 씀).
- Dataset 1은 long·short 채널 28개를 모두 segment로 넣었다. short-separation 채널은 성질이 다른데 같은 기준으로 학습·평가됐는지, 두 채널 종류별 성능은 보고되지 않았다.
- 결합 자료 Friedman 결과 문장이 "for either accuracy (…)"에서 끊겨 F1 검정 결과가 빠져 있다. 방법에서 계산한다고 한 Cliff's δ 값도 본문에 제시되지 않는다.
- 라벨이 **CWT scalogram을 보고** 정해졌고 모형 입력도 같은 scalogram이므로, 성능은 "그 평가자의 scalogram 판독을 얼마나 재현하는가"이다. 반면 CV·SCI는 다른 정보(원시 광강도, 고정 대역)를 쓰므로 비교가 DL 쪽에 구조적으로 유리할 수 있다(위키 해석).
- 이해관계: 교신 그룹 책임자(Wolf)가 fNIRS 장비 회사 OxyPrem AG 공동창업자.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 채널 품질 관리 자동화 항목.
- [[gerloff-2024-nireject-toward-automated-bad]] — 해석 가능한 비지도·반지도·hybrid 탐지기. 라벨 부담이 적은 대안이며, 이 논문은 "완전 지도학습" 쪽 보완이라고 자리매김.
- [[yucel-2021-best-practices-for-fnirs]] — 심박 성분 power로 optode 접촉을 점검하라는 권고. 이 논문은 그 기준을 개인별 심박 대역·시간 해상도로 확장.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 같은 Zurich Biomedical Optics Research Laboratory 계열. 심박 등 전신 생리를 신호 성분으로 보는 관점.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 저SNR 자료에서 분석 일치도가 떨어진다는 근거. 표준화된 QC의 필요성.
