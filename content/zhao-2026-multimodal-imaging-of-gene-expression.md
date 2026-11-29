---
title: "Multimodal imaging of gene expression, morphology, and activity of the same neuron (Zhao 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Cell. Multimodal imaging of gene expression, morphology, and activity of the same neuron.pdf"
authors: [Yuchen Zhao, Ziqi Shi, Xinglan Liu, Lin Cong, Peng Yu, Xiaoxue Shi, Lu Bai, Yujie Zhang, Liqin Gu, Xiaofei Wang, Chenxi Jin, Liuqin Qian, Wei Deng, Xinhe Zhang, Tielin Zhang, Ninglong Xu, Shengjin Xu, Kai Wang]
year: 2026
journal: "Cell 189, 1–18 (2026, Resource; in press). DOI: 10.1016/j.cell.2026.05.041"
---

> [!takeaway] 연구 방향 관점의 핵심
> **같은 뉴런 하나에서 in vivo 활성 + 뇌 전체 axon 투사(완전 형태) + 30-유전자 in situ 발현(세포 내 mRNA 위치까지)** 을 모두 얻는 3-modal 플랫폼(IMC). [[concept-activity-molecular-registration|활성–분자정체 정합]]에 **whole-brain 단일뉴런 형태**라는 세 번째 축을 더했고, 형태와 전사체가 **서로 보완적으로** 기능을 예측함을 보였다(결합 모델 정확도 78% > 형태 73% > 전사체 68%).
> 사용자에게: hypothalamus feeding 뉴런을 기록한 뒤 "이 hunger-반응 뉴런의 분자 정체 + 어디로 투사하는가"를 **같은 세포에서** 답하는 설계의 참고 모델. 분자 readout은 [[wang-2021-expansion-assisted-iterative-fish-defines-lateral|EASI-FISH]](LHA 지도에 쓰인 방법)의 개량판(2cEASI-FISH)이라 LHA 적용 가능성이 높다. 다만 2-photon 피질 시연이며 sparse labeling으로 처리량이 낮다.

# Multimodal imaging of gene expression, morphology, and activity of the same neuron

- **저널/연도**: Cell 189, 1–18 (2026년 8월 20일, Resource). DOI: 10.1016/j.cell.2026.05.041
- **소속**: Institute of Neuroscience, Chinese Academy of Sciences (Shanghai). 교신 Shengjin Xu·Kai Wang.

## 한 줄 요약
in vivo 2-photon Ca²⁺ 영상 → 투명화한 뇌 전체의 다중평면 2-photon 영상(MP-TPM)으로 단일뉴런 완전 형태 재구성 → 재수화·두꺼운 절편에서 2색 hairpin 부호화 EASI-FISH(2cEASI-FISH)로 30개 유전자 발현과 세포 내 RNA 위치를 읽는 **IMC 플랫폼**을 만들어, mouse VISp 투사 뉴런 141개의 3-modal 프로필을 얻었다. 형태·전사체 특징이 서로 보완적으로 시각 반응 유형을 예측했고, Vglut1⁺/Vip⁺ PT 아형을 새로 정의했다.

## 핵심 내용

### 배경
- 뉴런의 기능은 유전자 발현·형태·뇌 전체 연결이 함께 정한다. 기존 방법은 두 축씩만 잇는다: in vivo Ca²⁺ + 사후 유전자 프로파일링([[xu-2020-behavioral-state-coding-by|CaRMA]] 등), in vivo 기록 + sparse labeling 후 전뇌 재구성, DNA barcoding(투사+전사체, 형태 세부 손실), Patch-seq(국소 형태+전사체+전기생리, 주로 slice).
- 세 축을 **같은 뉴런**에서 얻으려면 (1) 단계마다 조직·mRNA·형광을 보존하고 (2) 모달리티 간에 같은 세포를 추적해야 한다. 저자들은 광학 영상만으로 이 둘을 해결하는 **imaging-based multimodal characterization(IMC)** 을 제안.

### 방법 — IMC 3단계
1. **in vivo 기능**: 저역가 Cre 바이러스 + Cre 의존 GCaMP6s/8m 공동 주입으로 뉴런 수십 개만 sparse labeling. 각성 head-fixed 마우스에서 contrast-reversing checkerboard와 drifting grating 제시, 얼굴 움직임 동시 기록. GLM으로 반응 분류.
   - 이후 Cre 의존 **membrane-targeted mEGFP**를 추가 주입(유연한 창으로 직접 관통) → 가는 neurite 표지 강화(GCaMP 대비 약 6배 밝음). GCaMP⁺ 중 93.7%가 mEGFP⁺. 같은 FOV의 in vivo z-stack을 정합 기준으로 확보.
2. **전뇌 형태**: mRNA를 보존하도록 최적화한 유기용매 기반 투명화 + 새로 만든 **multi-plane two-photon microscope(MP-TPM)**. holographic beam splitter로 8개 빔을 축 방향으로 어긋난 평면에 집속, galvo x-스캔 + stage y-스캔. NA 1.0·작동거리 6.5 mm 맞춤 대물렌즈, 측면/축 분해능 0.5/2.5 μm. 뇌 하나 영상에 약 100시간. light-sheet보다 불완전한 투명도·굴절률 불일치에 강하고, 뇌를 통째로 보존해 이후 절편화가 가능.
3. **in situ 전사체**: 재수화 → 관상 두꺼운 절편 → **2cEASI-FISH**: HCR hairpin 쌍의 조합 논리를 이용한 2색 hairpin 부호화로 라운드당 6개 유전자(원래 EASI-FISH의 2배), 5라운드 = 30개(VISp 마커 29 + housekeeping Eef2). 두 채널 colocalization 비율이 fragment 부호화 0.316 대비 hairpin 부호화 0.992. 팽창 현미경 해상도 덕분에 **단일 mRNA의 세포 내 위치**도 측정.
- 전체 뇌는 Allen CCFv3에 정합(오차 <20 μm).

### 결과 1 — 기능 × 형태
- 12마리에서 207개 뉴런 Ca²⁺ 기록: checkerboard 선택 39, grating 선택 36, 둘 다 19, 얼굴 움직임 상관 22, 비반응 91.
- 207개 모두 재구성, axon 품질 기준 통과 170, dendrite 132 (기능+완전형태 동시 성공률 약 58%). 투사로 **PT 157 / IT 50** 분류(CT는 깊이 한계로 없음). 축삭 길이는 기존 데이터셋(Peng et al.)과 차이 없음.
- PT 뉴런에서 dendrite와 axon의 총길이·분지수가 양의 상관(R² 0.24·0.23, n=91).
- 층 위치·3D soma 위치만으로는 반응 유형 예측 불가. 그러나 38개 형태 특징(형태 22 + 13개 영역 투사강도 + soma 위치) LassoGLM에서 **VISp 내 투사 강도**가 checkerboard-우세 vs grating-우세를 가장 잘 구분(grating-우세가 VISp 내 axon이 더 많음), 다음이 SCsg. grating-우세 뉴런은 laterodorsal thalamus(LD) core·ventral 투사가 더 약함.

### 결과 2 — 전사체 × 투사
- 141개 뉴런(PT 105, IT 36)에서 30-유전자 프로필 완성. 비지도 분류 2개 아형: **TS1**(Fezf2/Bcl11b/Bcl6) ≈ PT(105/114, L5), **TS2**(Satb2/Cux2/Rorb) = IT(27/27, L2/3).
- 일부 흥분성(Vglut1⁺) 뉴런이 Vip·Gad1·Pvalb 같은 "억제성 마커"를 공동 발현(Allen Brain Cell Atlas에서도 관찰).
- IT 뉴런은 axon 길이·발현 모두 PT보다 이질적. IT 안에서 전체 29-유전자 거리는 axon 길이 차이와 무관하나 Rorb 발현 차이는 상관(Spearman r 0.27).
- **세포 내 RNA 위치(subRNA-Loc)**: 8개 위치 지표(polarization·dispersion·peripheral 등) × 30 유전자 = 240 특징. Cck는 더 polarized, Col6a1은 핵 안에 몰림. subRNA-Loc 비지도 아형도 PT/IT와 일치 → **발현량과 별개의 분자 축**.

### 결과 3 — 기능 예측 (PT 105개)
- 비지도 전사체 아형은 기능 아형과 잘 맞지 않음 → 지도 분석. checkerboard-우세 > 비반응에서 Rbp4·Vip·Penk·Tbr1 발현 높음.
- checkerboard-우세 vs 비반응 분류 정확도: RNA 발현량 72.7%, subRNA-Loc 68.4%, 둘 결합 74.1%.
- **형태 + 전사체 결합(상위 5 특징) 78% (auROC 0.82)** > 형태만 73.3% > 전사체만 67.6% → 두 모달리티가 상보적. 결합 모델의 예측자: Rbp4(RNA) + VISp·GENd 투사(형태).
- **Vglut1⁺/Vip⁺ PT 아형(C2)**: checkerboard-반응 PT 28개를 Vip 발현 + soma 위치로 나누니, C2(Vip 높음, medial)는 nasal 방향 grating에도 함께 반응. Vip + medial-lateral 좌표 두 변수 로지스틱 회귀로 92% 정확도. 저자들은 시각 유발 방어 행동과 관련된 visuomotor 채널일 가능성을 제시(가설).
- **검증**: Rbp4-Cre::GCaMP6s 마우스(뉴런 3,485개)에서 checkerboard-only 뉴런 비율이 Thy1-GCaMP6s 대비 유의하게 높음 → Rbp4가 checkerboard 반응의 마커라는 예측 확인. (가장 Rbp4가 높은 세포는 GCaMP⁻/Gad1⁺ 억제성이었음.)

### 주장
- IMC는 Patch-seq(시간해상도·전사체 깊이 우위)와 달리 **in vivo 행동 관련 기능 + 전뇌 투사 + 세포 내 유전자 발현 위치**를 같은 세포에서 잇는다. 단일모달·이중모달 데이터셋을 잇는 ground-truth 자원으로도 쓸 수 있다(데이터: mouse.digital-brain.cn/trimodal).

### 한계 (저자 명시)
- **처리량**: sparse labeling 때문에 FOV당 뉴런이 적고, 전뇌 영상 약 100시간, FISH 5라운드 30개 유전자로 제한.
- **표본 편향**: CT 뉴런 없음, PT가 IT보다 과다(저역가 바이러스 tropism 추정). IT 기능 아형은 표본이 적어 분석에서 제외.
- 작은 표본 때문에 보수적 선형 모델만 사용. 시각 자극 2종만 시험.

## 관련 페이지
- [[concept-activity-molecular-registration]] — 활성–분자정체 정합 방법론 hub. IMC는 여기에 **전뇌 단일뉴런 형태**를 더한 3-modal 구현.
- [[wang-2026-multimodal-alignments-of-in]] — TRU-FACT: 활성↔MERFISH↔RNA-barcode 투사 정합. 투사를 barcode로 읽는 TRU-FACT와 달리 IMC는 완전 형태를 광학 재구성(처리량↓, 형태 세부↑).
- [[xu-2020-behavioral-state-coding-by]] — CaRMA(칼슘+반복 RNA-FISH). IMC의 활성–유전자 정합 선행 방법.
- [[wang-2021-expansion-assisted-iterative-fish-defines-lateral]] — 원래 EASI-FISH(LHA 분자 지도). 2cEASI-FISH는 라운드당 검출 유전자 수를 2배로 늘린 개량판.
- [[concept-spatial-transcriptomics]] — 공간전사체 방법론 hub. 저자들은 고다중 3D 공간전사체 대신 오류 내성을 위해 순차 FISH를 택했다고 설명.
- [[yong-2026-a-transcriptomic-axis-aligns-with]] — 같은 시기의 활성→공간전사체(MERSCOPE) 정합 연구(hippocampus CA1 interneuron). 같은 질문, 다른 분자 readout.
- [[singh-alvarado-2026-easi-pass-an-accessible-pipeline]] — 같은 EASI-FISH 계열의 활성–전사체 정합. EASI-PASS는 형태 없이 통상 장비로 보급형 구현.
- [[essner-2026-brainstem-sensing-of-multiple-body]] — 이 방법이 왜 필요한지를 보여 주는 문제 사례. LPBN 기능 집단을 MERFISH **좌표 정렬**로만 분자 아형과 맞추려 하자 1:1 대응이 깨졌고, 저자들은 세포 단위 해결을 활성–전사체 동시 측정의 몫으로 남겼다 (Neuron 2026, Andermann).
