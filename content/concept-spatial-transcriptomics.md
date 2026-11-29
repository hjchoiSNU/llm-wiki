---
title: Spatial transcriptomics (공간전사체)
type: concept
created: 2026-07-04
updated: 2026-11-29
aliases: [SRT, Visium, Xenium, MERFISH, spatial transcriptomics, snRNA-seq atlas]
---

> [!takeaway] 연구 방향 관점의 핵심
> 조직의 공간 좌표를 유지한 채 전사체를 측정해 **어떤 세포타입이 어디에 있는가**를 지도화하는 방법. 최형진 lab 관점에서 hypothalamus·NAc 등 식욕·보상 회로의 인간 조직 아틀라스를 만들고, rodent에서 얻은 회로·약물반응 지식을 인간 공간에 투영(transfer learning)하는 핵심 인프라.

# Spatial transcriptomics (공간전사체, SRT)

## 한 줄 요약
개별 세포/스팟의 유전자 발현을 **조직 내 공간 위치와 함께** 측정하는 기술군으로, snRNA-seq(세포타입 해상도)과 짝지어 세포타입의 해부학적 조직화·공간 도메인·세포간 신호(ligand-receptor)를 규명한다.

## 핵심 내용
- **주요 플랫폼**:
  - **Visium**(10x): spot 기반(여러 세포 혼합), 전사체 전장(whole-transcriptome). deconvolution 필요.
  - **Xenium / MERFISH / smFISH**: 단일세포~아세포 해상도, targeted panel.
- **통합 분석 파이프라인**: snRNA-seq로 세포타입 reference 구축 → spot **deconvolution(RCTD 등)** → 데이터 기반 **공간 도메인(PRECAST 등)** → 연속 gradient(MERINGUE/NMF) → 세포간 통신(LIANA) → GWAS 유전율 공간 매핑(s-LDSC) → rodent 프로그램 **transfer learning** 투영.
- **신경과학 활용**: 인간 뇌 부위(hypothalamus, NAc 등)의 세포타입 지도, 질환 위험 유전자의 공간 국소화, 종간(rodent↔human) 보존/차이 비교.
- **한계**: 사후 조직·해상도·batch, spot 혼합, 라벨 부족 등.

## 관련 페이지
- [[ravichandran-2026-spatiomolecular-mapping-reveals-anatomical]] — 인간 NAc의 Visium+snRNA-seq 아틀라스(대표 적용 사례).
- [[yang-2026-spatial-transcriptomics-identifies-the-molecular]] — 인간 hypothalamus 공간전사체 아틀라스.
- [[littleton-2025-from-identity-to-function-unveiling]] — single-cell atlas era의 종간 번역 roadmap.
- [[concept-hypomap]] — hypothalamus 단일세포 아틀라스(HypoMap) 맥락.
- [[concept-medium-spiny-neuron]] — SRT로 인간 subtype 공간 정체가 규명된 세포군.
- [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] — **IHC/LCM-Seq**: RNA 보존 면역염색(PVSA 2%) + 레이저 캡처 + bulk RNA-seq. 침수고정 사람 사후 뇌에 적용, **단백질 기준 세포 정의 + 공간 맥락 보존 + bulk 깊이**의 조합. 항원부활이 RNA를 파괴하는 문제를 RNase 억제제로 해결 (Nat Commun 2026).
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — Xenium으로 AgRP 2아형·Bnc2/Glp1r 3아형의 ARC/VMH·DMH 공간 분포를 독립 검증 (bioRxiv 2025).
- [[concept-cis-regulatory-element-obesity]] — 전사체·공간에 이은 **조절 층** 방법론 hub.
- [[wang-2021-expansion-assisted-iterative-fish-defines-lateral]] — **EASI-FISH**: 2× 팽창 + 다라운드 HCR-FISH로 **300 µm 두꺼운 절편**에서 24유전자를 3D 단일세포 해상도로 측정한다(비바코드 순차 탐침, 상용 light-sheet, 오픈소스 Nextflow 파이프라인, Starfinity 3D 분할 정확도 95.5%). 마우스 tuberal LHA를 Otp/Meis2 × Vglut2/Vgat 조합으로 **9개 분자 하위구역**으로 나눴다 (bioRxiv 2021 → Cell 2021, Sternson·Tillberg lab).
- [[horvath-2026-hypothalamus-driven-brain-health-through]] — 대사 유연성 측정의 한계를 정리: 전사체 추론(GAM clustering·COMPASS)은 프로그램을 **추론**할 뿐이고, MALDI-MSI 지질체 지도의 **lipizone**은 전사체가 지질 분산의 일부만 설명함을 보였다 → 공간 전사체 + 공간 metabolomics 통합 요구.
- [[zhao-2026-multimodal-imaging-of-gene-expression]] — 두꺼운 절편 팽창 FISH(2cEASI-FISH)로 in vivo 기록 뉴런의 30-유전자 발현·세포 내 RNA 위치 측정.
- [[yong-2026-a-transcriptomic-axis-aligns-with]] — MERSCOPE를 in vivo 2-photon 기록 뉴런에 정합한 사례(CA1 interneuron 274K 세포 지도).
- [[singh-alvarado-2026-easi-pass-an-accessible-pipeline]] — EASI-FISH 두꺼운 슬랩을 기능 칼슘 영상과 세포 단위로 정합하는 파이프라인.
- [[essner-2026-brainstem-sensing-of-multiple-body]] — **좌표 수준 정렬의 한계 사례**. 기존 LPBN MERFISH를 Allen Brain Atlas 좌표로 옮겨 in vivo 기능 지도와 겹쳐 보니 *Calca*/*Pdyn* 구역 경계와 기능 집단이 **1:1로 맞지 않았고**, LiCl 활성 뉴런이 *Pdyn* 구역에 오히려 더 많아 기존 Fos 연구와 반대 방향이 나왔다. 저자들도 "세포 단위 대응은 활성–전사체 **동시 측정**이 필요하다"고 명시 (Neuron 2026).
