---
title: "A transcriptomic axis aligns with in vivo functional dynamics in hippocampal inhibitory circuits (Yong 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 bioRxiv. A transcriptomic axis aligns with in vivo functional dynamics in hippocampal inhibitory circuits.pdf"
authors: [Hyun Choong Yong, Stephanie A. Herrlinger, Margaret E. Conde Paredes, Cliodhna K. O'Toole, Juyoun Yoo, Bovey Y. Rao, Tiberiu S. Mihaila, Jingcheng Shi, Subhrajit Dey, Erdem Varol, Attila Losonczy]
year: 2026
journal: "bioRxiv preprint (posted 2026-04-08; not peer reviewed). DOI: 10.64898/2026.04.07.716935"
---

> [!takeaway] 연구 방향 관점의 핵심
> **in vivo 2-photon 기록 뉴런 610개에 사후 MERSCOPE(MERFISH, 500-유전자) 정체를 붙인** 파이프라인. 결과의 핵심은 "세포타입 = 이산 범주"가 아니라 **연속 전사체 축(tPC2, Pvalb→Lamp5)** 위의 위치가 속도 조절·새 맥락 반응·**보상 선택성**을 정렬한다는 것.
> 사용자에게: (1) [[concept-activity-molecular-registration|활성–분자정체 정합]]의 MERFISH 기반 구현 사례(고다중 패널 + 층 위치 보존) — hypothalamus feeding 뉴런 기록 후 [[concept-hypomap|HypoMap]] 타입을 붙이는 설계에 그대로 참고 가능. (2) 연속 축 개념은 AgRP/POMC/[[concept-lh-gabaergic-neurons|LH GABA]] 같은 "타입"의 기능 이질성을 해석하는 틀이 될 수 있다. 다만 전처리 preprint, 4마리, 보상 반응은 공간 항해 과제의 물 보상이다.

# A transcriptomic axis aligns with in vivo functional dynamics in hippocampal inhibitory circuits

- **저널/연도**: bioRxiv preprint (2026년 4월 8일 게시, 동료심사 전). DOI: 10.64898/2026.04.07.716935
- **소속**: Columbia University Zuckerman Institute · UT Southwestern · NYU Tandon. 교신 Hyun Choong Yong·Erdem Varol·Attila Losonczy.

## 한 줄 요약
VGAT-Cre 마우스 dorsal CA1 interneuron(IN)을 VR 맥락 전환 과제 중 2-photon으로 기록하고, 같은 조직을 in vivo z-stack → ex vivo confocal → MERSCOPE로 단계별 정합해 610개 IN을 5개 subclass(Pvalb·Sst·Lamp5·Vip·Chrm2)·14개 type으로 분류했다. 생리 반응(속도 조절, 새 맥락에서 활성 변화, 보상 선택성)은 두 번째 전사체 주성분(tPC2, Pvalb→Lamp5 축) 위치와 상관했고, 생리 특징만으로 훈련한 분류기도 같은 연속 순서를 재현했다.

## 핵심 내용

### 배경
- 피질 회로에는 전사체로 구분되는 세포타입이 수백 개 있지만, 이 다양성이 in vivo 기능 이질성과 어떻게 대응하는지는 불분명하다. 기존 접근(사후 면역염색, Cre 계통, 활성 의존 표지, phototagging 등)은 **세포타입 전반에 걸친 단일세포 수준의 확장 가능한 전사체–기능 연결**을 주지 못한다.
- [[concept-spatial-transcriptomics|공간전사체]]가 해법이 될 수 있지만 in vivo 영상·ex vivo 영상·공간전사체 세 모달리티의 해상도·스케일·조직 상태가 달라 정합이 핵심 장벽.
- CA1 GABAergic IN은 분자·해부·기능적으로 매우 다양하고 pyramidal cell 활동과 네트워크 동역학을 조절한다 → 시험대로 선택.

### 방법 — 3단계 정합 파이프라인
- **표지·과제**: VGAT-Cre 마우스 dorsal CA1에 AAV1-hSyn-FLEX-jGCaMP8s. head-fixed VR 선형 트랙(3 m)에서 두 고정 보상 구역을 학습시킨 뒤(물 제한), **familiar ↔ novel 맥락을 10바퀴씩 교대**(총 60바퀴). stratum oriens와 stratum pyramidale를 두 세션에 나눠 다중평면 2-photon 영상.
- **정합**: 영상 후 고해상도 in vivo z-stack → 뇌 적출, 영상 평면과 같은 방향의 12 µm 수평 절편 → confocal로 GCaMP8s 촬영 → **MERSCOPE PanNeuro Cell Type 500-유전자 패널**.
  - in vivo ↔ ex vivo: sparse GCaMP⁺ IN을 fiducial로 수동 정합 + 변형 보정(normalized cross-correlation·mutual information 유의 증가).
  - ex vivo ↔ MERSCOPE: MERSCOPE의 투명화가 GCaMP 형광을 지우므로 **anti-GFP 면역표지**를 보조 기준으로, DAPI로 핵 정합, 분할 mask 간 Euclidean 거리로 세포 매칭 후 3D 공간에서 수동 확인.
  - 4마리에서 **IN 610개**(마리당 152.5 ± 24.5) 확보.
- **분류**: 품질 관리 후 hippocampus 세포 **274K** → Leiden 군집 → 5개 class → GABAergic IN 재군집 → 5 subclass → 각 subclass 재군집 → **14 type**(silhouette·ARI로 단계 결정, 문헌 근거로 명명). Allen Brain Cell Atlas 참조 MERFISH(Zhang 2023)에 매핑해 subclass 일치 확인.

### 결과 1 — CA1 IN 전사체·공간 분류
- IN subclass 비율: Pvalb 42.2% (5,733), Sst 22.5% (3,053), Lamp5 18.6% (2,520), Vip 13.9% (1,880), Chrm2 2.8% (386). 기존 hippocampus scRNA-seq 비율과 일치.
- 14 type 예: Pvalb Basket·Axo-axonic(AAC)·BiStratified, Sst 4 type(Reln·Crh·Hpse·Dcn·Npas1로 구분), Lamp5 안의 CGE/MGE 유래 neurogliaform(NGFC; MGE NGFC는 Ivy cell 포함), Vip 안의 Cck Basket·Cck Border·IN-selective IN 2 type. Chrm2 subclass는 retrohippocampal 투사 IN과 일치.
- 층 분포가 알려진 해부와 일치(Pvalb·Vip → stratum pyramidale·superficial radiatum, Sst·Chrm2 → oriens). 마리당 약 30개 연속 절편으로 CA1 IN 3D 분자 지도 재구성.

### 결과 2 — 새 맥락·보상에 대한 subclass별 반응
- **속도 조절**: 새 맥락에서 Pvalb subclass는 속도 조절이 감소(주로 Pvalb Basket·AAC), Chrm2는 증가.
- **평균 활성**(속도 성분 회귀 제거 후): 새 맥락에서 Pvalb 감소, Lamp5 증가(CGE·MGE NGFC 모두 증가).
- **보상 선택성(RSI)**: Pvalb는 두 맥락 모두 첫 번째 보상 구역 앞 활성 선호, Lamp5는 편향 없음, Sst는 새 맥락에서 첫 보상 구역 선호가 사라짐.

### 결과 3 — 연속 전사체 축 tPC2
- 영상·정합된 IN의 cell-by-gene 행렬 차원 축소: **tPC1 = 층 위치**(oriens vs pyramidale), **tPC2 = subclass를 연속으로 정렬하는 축**. tPC2 유전자 loading은 Pvalb 관련 → Lamp5 관련 마커로 이어진다. AAC는 Pvalb보다 Sst 쪽에 위치(visual cortex 관찰과 유사), Lamp5·Vip는 반대쪽 끝에 섞임. tPC2는 subclass 내부의 미세 층 위치도 보존.
- tPC2와 생리의 상관(subclass 수준, 마리별 평균):
  - 속도 조절: familiar r = −0.81 (p = 0.00018; type 수준 r = −0.64), 새 맥락에서도 유지.
  - 맥락 간 평균 ΔF/F 변화: r = 0.51 (p = 0.032) — tPC2 낮은 쪽(Pvalb 쪽)이 새 맥락에서 활성 감소.
  - RSI: familiar r = −0.63 (p = 0.007), **새 맥락에서는 유의하지 않음**(r = −0.34, p = 0.15) → 맥락 의존.
  - **공간 튜닝**(rate map 상관·sparsity 변화)은 tPC2로 예측되지 않음.
- **역방향 검증**: 생리 특징 30개만으로 훈련한 random forest(leave-one-animal-out; Vip·Chrm2는 n=43이라 합침)의 one-vs-rest decision margin이 tPC2를 따라 매끄럽게 교차 → subclass 경계가 생리에서도 급격하지 않고 연속적.

### 주장
- 해마 회로에서 **행동 중 공간 해상 전사체–생리 매핑을 처음 달성**했다는 주장(저자 표현 "to our knowledge"). 층 위치·분자 정체·생리를 같은 세포에서 분석할 수 있다.
- CA1 IN 기능 이질성은 무작위가 아니라 **연속 전사체 축을 따라 등급적**으로 조직된다 — neocortex에서 보고된 transcriptomic axis(Bugeon 2022)를 해마로 확장.

### 한계
- Vip·Chrm2가 영상 세포 중 각 약 7%(n = 22, 21)로 적다 → tPC2 전이 구간 검정이 약함(저자 명시; subclass 특이 Cre·enhancer AAV 제안).
- tPC2는 일부 생리 특징(속도·활성 수준·보상)만 설명, 공간 튜닝은 설명 못 함.
- 4마리, 상관 분석(인과 조작 없음), 동료심사 전 preprint. in vivo↔ex vivo 정합 일부가 수동.

## 관련 페이지
- [[concept-activity-molecular-registration]] — 활성–분자정체 정합 방법론 hub. 이 논문은 in vivo → ex vivo → MERSCOPE 3단계 정합 + 500-유전자 패널 구현(hippocampus).
- [[wang-2026-multimodal-alignments-of-in]] — TRU-FACT(Soma-print 자동·통계적 매칭, MERFISH + projection barcode). 이 논문은 fiducial 기반 반수동 정합이라 규모(610개)·자동화에서 대비된다.
- [[xu-2020-behavioral-state-coding-by]] — CaRMA(PVH, Sternson). 저자들이 "전사체 정체를 in vivo 활성에 잇기 시작한 선행 연구"로 인용.
- [[zhao-2026-multimodal-imaging-of-gene-expression]] — IMC: 같은 뉴런의 활성 + 전뇌 형태 + 30-유전자 2cEASI-FISH(VISp). 유전자 수는 적지만 형태·세포 내 RNA 위치를 더한 3-modal 접근.
- [[concept-spatial-transcriptomics]] — 공간전사체(MERFISH 등) 방법론 hub.
- [[concept-hippocampus-feeding]] — hippocampus의 섭식 관련 역할 hub. 이 논문은 섭식이 아니라 공간 항해·물 보상 과제지만, 보상 위치 선택성이 IN 전사체 축과 정렬됨을 보인다.
- [[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral]] — dorsal hippocampus → [[concept-lateral-septum|lateral septum]] → LHA 맥락–섭식 회로. 맥락(familiar vs novel)에 따른 CA1 억제 회로 변화와 같이 읽을 만하다.
- [[trouche-2019-a-hippocampus-accumbens-tripartite-neuronal]] — dCA1 → NAc의 PV⁺ feedforward 억제가 공간 보상 기억을 행동으로 옮김. 이 논문의 Pvalb subclass 보상 선택성과 연결.
- [[zong-2022-large-scale-two-photon-calcium]] — CA1 공간 튜닝을 대규모 2-photon으로 기록한 도구(MINI2P).
- [[singh-alvarado-2026-easi-pass-an-accessible-pipeline]] — 같은 활성→전사체 정합 계열(EASI-FISH 기반, 통상 현미경).
