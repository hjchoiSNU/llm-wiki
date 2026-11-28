---
title: "LabOS: The AI-XR Co-Scientist That Sees and Works With Humans (Cong 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 LabOS- The AI-XR Co-Scientist That Sees and Works With Humans.pdf"
authors: [Le Cong, David Smerkous, Xiaotong Wang, Di Yin, Zaixi Zhang, Ruofan Jin, Mengdi Wang]
year: 2026
journal: "preprint (PDF에 저널·DOI 표기 없음). Stanford · Princeton AI Lab · NVIDIA"
---

> [!takeaway] 연구 방향 관점의 핵심
> AI 에이전트를 **화면 밖 실험대까지** 끌어낸 첫 통합 시연 — XR 안경의 1인칭 영상을 실험실 특화 VLM이 5–10초 단위로 읽어 **단계 안내·무균조작 위반/배양시간 오류 지적·자동 기록**을 실시간으로 한다. 사용자 lab 관점에서 두 갈래로 쓸모 있다. (1) **행동 측정 기술의 이웃**: [[concept-computational-ethology]]·[[liu-2025-castle-a-training-free-foundation-model|CASTLE]]가 동물 행동을 라벨 없이 읽어내듯, 같은 계열의 비디오 파운데이션 모델이 **사람의 조작 행동**을 읽는다 — 인간 섭식행동 자동 코딩으로 전용할 여지. (2) **재현성 인프라**: 광유전·photometry·수술처럼 암묵지가 큰 프로토콜을 기록·전수하는 도구(미숙련자가 expert 수준 80%+ 효율 달성). 단, 섭식·대사 신경과학에 직접 적용된 사례는 이 논문에 없다.

# LabOS: The AI-XR Co-Scientist That Sees and Works With Humans

- **저자/소속**: 교신 Le Cong(Stanford Pathology·Genetics)·Mengdi Wang(Princeton AI Lab). Stanford 의대·Princeton·Oregon State·UW·NVIDIA 공동.
- **분야**: AI × Neuroscience / 연구 방법 인프라 (섭식 회로 내용 없음).

## 한 줄 요약
**디지털 추론(자기진화형 multi-agent LLM)**과 **물리 실험(XR 안경 + 실험실 특화 VLM + cobot)**을 하나로 묶어, AI가 "연구자가 보는 것을 같이 보고" 실시간으로 지시·오류지적·기록을 수행하는 co-scientist 플랫폼. 세 가지 생의학 과제(NK 세포 면역치료 표적, 세포융합 조절유전자, 줄기세포 조작)에서 가설→물리 검증 고리를 닫았다.

## 핵심 내용

### 배경 — 무엇이 공백이었나
- 최근 agentic AI는 **디지털 영역에만** 머문다: 텍스트·데이터·시뮬레이션으로 실험을 계획하지만 실제 실험실을 **지각하거나 행동하지 못한다**.
- 실험실 로봇 자동화는 대개 **규칙 기반·맞춤 제작** — 다른 과제로 옮기기 비싸고 현실 변동에 취약.
- 그 결과 병목은 계산이 아니라 **물리 실험실**(지각·조율·재현성, 그리고 전수되지 않는 암묵지)에 남아 있다.

### 구조 — 두 모듈
1. **Digital (dry) lab — 자기진화 agent**: STELLA framework 확장. Manager(계획 분해) → Developer(Python 코드 생성·실행) → Critic(평가·수정)의 반복 루프. 여기에 **Tool-Creation Agent**가 PubMed·웹에서 새 분석도구를 자율 생성해 공유 저장소 **"Tool Ocean"**에 쌓고, 성공한 추론 흐름은 **Template Library**로 일반화된다.
2. **Physical (wet) lab — XR 인터페이스**: AR/XR 안경이 1인칭 영상·음성을 GPU 서버로 스트리밍 → **5–10초 단위 영상 조각**을 VLM(4 frames/s 입력)에 보내 분석 → 구조화 JSON으로 되돌려 Unity/Android 앱이 시각·음성 피드백 렌더링. 전 스트림은 timestamp와 메타데이터로 자동 기록. 하드웨어 사양: 85 g 미만, 2시간+ 배터리, 1200+ Nits, 6DoF·손제스처(무균 작업 중 비접촉 조작).
3. **Robotics 모듈**: agentic AI가 cobot(xArm+gripper+RealSense)을 제어해 vortexing·96-well 조작·tube 핸들링 등 반복 단계를 넘겨받고, XR-VLM 통합으로 사람↔로봇 인계.

### 방법·결과 1 — 생의학 추론 벤치마크
- Humanity's Last Exam: Biomedicine **~32%**, LAB-Bench DBQA **61%**, LAB-Bench LitQA **65%** — 차순위 모델 대비 최대 **8%p** 우위.
- 성능이 **inference-time compute(test-time scaling)에 따라 체계적으로 상승** = 자기진화 설계의 직접 증거.

### 방법·결과 2 — LabSuperVision(LSV) 벤치마크: 기존 모델은 실험실을 못 읽는다
- 연구자 7명이 XR 안경/액션캠을 착용하고 실제 실험(bench·tissue culture room·기기실)을 기록 → **200+ 세션**(보통 2–10분, 최대 45분). 전문가 5인이 ① gold-standard 프로토콜에 맞춘 단계 구간, ② 오류 사건 유형(**무균 위반, 단계 불일치, 타이밍 이탈**), ③ 핵심 파라미터·시약을 주석.
- 평가 과제: (1) **프로토콜 정렬**(영상→단계별 프로토콜 생성), (2) **이슈 식별**(gold-standard 대비 이탈 탐지). 0–5점 채점, 전문가 5인 + GPT-5 평가.
- **결과(핵심 음성 결과)**: 최상위 Gemini 2.5 Pro가 프로토콜 정렬 **2.86/5**, 오픈소스 Cosmos-1은 2.24. **오류 식별은 Gemini·GPT-4o 모두 ~2/5**. 재료과학 실험실에서도 같은 결론. → 범용 파운데이션 모델은 프로토콜 서술은 어느 정도 하지만 **오류 탐지·교정에서 크게 부족**.

### 방법·결과 3 — LabOS-VLM 후학습
- 기반 모델 Qwen-VL. 학습 데이터 = **FineBio**(세분 주석 실험영상) + **JoVE**(표준 절차영상) + LSV, 80/10/10 분할.
- 파이프라인: **LoRA SFT → 강화학습(GRPO)**. GRPO 보상은 규칙 기반 — 절차 정확도·안전 준수·기술 서술 상세도 + 그룹 내 상대보상으로 전문가 일치 추론 선호.
- 산출: LabOS-VLM **7B / 32B / 72B / 235B**. held-out에서 **235B가 오류탐지 정확도 >90%**, Claude Opus 4.1·GPT-5·Gemini 2.5 Pro를 전 지표에서 앞섬.
- 실제 영상 검증: CRISPR 유전자편집기 transfection 영상에서 **2건의 구체적 조작 오류 지목**; Cas9 RNA 복합체 준비 다단계 작업에서 단계 인식·맥락 경고·다음 동작 제안.

### 방법·결과 4 — 3D/4D 실험실 world model
- egocentric + multiview 영상으로 **MapAnything**(카메라 위치·depth·point cloud) + **3D Gaussian splatting**, **4D-LangSplat**(시간 인식·의미 검색 가능한 3D 환경)을 결합한 digital twin.
- 손·도구 추적: **HAPTIC**(손 동작) + **MegaPose**(pipette의 6-DoF pose, CAD 모델 기반), 둘의 스케일 불일치는 **HORT**로 정합.
- 목적: replay·"what-if" 분석·시뮬레이션 훈련, 그리고 안전·재현·이식 가능한 자동화의 공간적 기반.

### 방법·결과 5 — 실제 발견 사례 세 건
- **NK 면역치료 표적**: A375 melanoma + 1차 인간 NK 공배양 **CRISPRa surfaceome 스크린** 데이터를 agent가 반복 enrichment 분석으로 재랭킹 → **CEACAM6**를 하위에서 최상위로 끌어올림. TCGA 생존분석을 자동 수행해 환자 결과와 연결. 개별 CRISPRa 검증에서 CEACAM6 활성화가 NK 살상 저항을 유의하게 증가시킴을 확인.
- **AI 튜터로서의 전수**: 위 CEACAM6 과발현·NK 살상 측정 실험을 expert가 수행하는 동안 LabOS가 기록·수치화 → 그 기록으로 junior 연구자를 안내해 **>80% 효율** 달성.
- **세포융합 기전**: agent가 pathway enrichment·상호작용 prior로 **ITSN1**을 세포융합 핵심 조절자로 제안 → 사람이 CRISPRi + FAST 융합원 유도 U2OS 융합 assay로 검증, **ITSN1 knockdown 시 융합 유의 억제**.

### 한계·유보
- 논문 자체가 **플랫폼 시연** 성격 — 무작위·대조 설계로 "LabOS 사용이 재현성·속도를 얼마나 개선하는가"를 정량 비교하지 않았다. 향상 주장(재현성·기술 전수)은 사례 기반.
- LSV 벤치마크는 **연구자 7명·200여 세션**으로 규모가 작고, 평가에 GPT-5를 comparator로 쓴 부분은 모델-모델 순환 평가의 한계가 있다.
- cobot 모듈은 **proof-of-concept** 수준(vortex·plate·tube 등 단순 반복 단계).
- 신경과학·행동실험에 적용한 사례는 없다. 동물 수술·행동 측정처럼 변동이 큰 작업으로의 일반화는 미검증.

## 관련 페이지
- [[concept-computational-ethology]] — 비디오·keypoint 파운데이션 모델로 **행동을 자동 정량화**하는 계보. LabOS는 같은 기술 계열을 동물이 아닌 **실험자의 조작**에 적용한 사례.
- [[liu-2025-castle-a-training-free-foundation-model]] — SAM+DINOv2를 재학습 없이 엮어 행동을 발견. LabOS-VLM은 반대로 **도메인 후학습(SFT→GRPO)**이 범용 모델의 실험실 이해 부족을 메운다는 증거.
- [[mueller-2025-privi-towards-general-purpose-video]] — 영장류 행동 video foundation model. LabOS-VLM과 함께 "전문 도메인 영상에는 전용 후학습이 필요하다"는 같은 결론.
- [[concept-ai-drug-discovery]] — AI가 표적을 제안하는 축. LabOS는 여기에 **물리 검증 루프**(CEACAM6·ITSN1)를 붙였다.
- [[pun-2026-target-identification-and-assessment-in]] — 멀티오믹스+지식그래프 기반 AI 표적 발굴. LabOS의 NK 표적 사례는 그 파이프라인을 **단일 에이전트가 자율 재랭킹**으로 수행한 축약판.
- [[mathis-2026-leveraging-insights-from-neuroscience-to]] — 적응형 AI 설계 원리(내부 모델·예측오차·모듈성). LabOS의 Manager-Developer-Critic + Tool Ocean은 그 모듈성·자기개선 원리의 공학적 구현.
