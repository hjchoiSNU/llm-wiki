---
title: "Spatial correspondence of cortical activity measured with whole head fNIRS and fMRI: toward clinical use within subject (Zinos 2024)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2024 Neuroimage. Spatial correspondence of cortical activity measured with whole head fNIRS and fMRI- Toward clinical use within subject.pdf"
authors: [Anthony Zinos, Julie C. Wagner, Scott A. Beardsley, Wei-Liang Chen, Lisa Conant, Marsha Malloy, Joseph Heffernan, Brendan Quirk, Robert Prost, Mohit Maheshwari, Jeffrey Sugar, Harry T. Whelan]
year: 2024
journal: "NeuroImage 290 (April 2024). raw 파일은 Marquette e-Publications의 저자 수락본(author's version)이며 DOI 표기가 비어 있다."
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> **머리 전체(102채널) [[concept-fnirs|fNIRS]]를 같은 날 fMRI와 개인 단위로 겹쳐 본 검증 연구.** 개인 수준에서 fNIRS는 fMRI 활성 voxel의 약 절반(TPR 평균 47–52%)을 잡았지만, fNIRS가 "활성"이라 한 voxel 중 fMRI와 겹친 것은 약 40%(PPV 41.5%, 운동 과제)뿐이었고 개인 DSC는 0.03–0.66으로 흩어졌다.
> - **섭식 연구에 주는 교훈**: 음식 cue 과제에서 개인별 전전두 "활성 지도"를 그리면 그중 상당 부분이 fMRI로는 확인되지 않는 위양성일 수 있다. 저자들은 그 원인으로 두피 혈류·움직임 같은 과제 연동 비피질 신호를 꼽고 **short-separation 채널**을 해법으로 든다. 이 연구는 short 채널 없이 PCA로만 두피 성분을 뺐다.
> - 개인 수준 공간 정확도를 높인 요소는 **optode 3D 디지타이징 + 개인 MRI 기반 Monte Carlo forward model**이었다. 개인 반응자 판정을 목표로 하는 DTx·음식 cue 연구라면 이 둘을 기본으로 갖추고, OFC·dlPFC 같은 관심 영역에는 밀도를 높인 배열을 쓰는 편이 낫다([[concept-diffuse-optical-tomography]]).

# Spatial correspondence of cortical activity measured with whole head fNIRS and fMRI: toward clinical use within subject

- **저널/연도**: NeuroImage 290 (2024년 4월 15일). raw 파일은 저자 수락본이다(출판본과 다를 수 있음).
- **소속**: Marquette University·Medical College of Wisconsin 의공학과, MCW 신경과, Children's Wisconsin, Children's National Medical Center. 교신 Scott A. Beardsley.

## 한 줄 요약
건강한 성인 18명(시각 과제는 9명)이 같은 날 머리 전체 fNIRS(NIRScoutX, 광원 32·검출기 32, 102채널)와 3T fMRI에서 손가락 두드리기·체커보드 과제를 했다. 개인 MRI 기반 Monte Carlo forward model과 LORETA로 fNIRS를 voxel 공간에 재구성해 fMRI와 비교하자, **집단 수준 TPR은 최대 68%(평균 53%), PPV 51%, DSC 0.37–0.60**이었고, **개인 수준 TPR은 운동 47.25%·시각 51%, PPV는 운동 41.5%, DSC는 0.03–0.66**이었다. 저자들은 개인 수준 위양성이 두피 혈류·움직임 같은 과제 연동 비피질 신호에서 왔을 가능성이 크다고 보고 short-separation 채널 도입을 권한다.
