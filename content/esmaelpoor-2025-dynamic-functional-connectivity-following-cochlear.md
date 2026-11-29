---
title: "Dynamic functional connectivity following cochlear implantation (Esmaelpoor 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Proc Natl Acad Sci U S A. Dynamic functional connectivity following cochlear implantation- Predicting speech outcomes and exploring brain network dynamics.pdf"
authors: [Jamal Esmaelpoor, Tommy Peng, Beth Jelfs, Darren Mao, Maureen J. Shader, Colette M. McKay]
year: 2025
journal: "PNAS 122(51):e2505086122 (published 2025-12-15). DOI: 10.1073/pnas.2505086122"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 신경보철(인공와우) 시술 **1개월 뒤 [[concept-fnirs|fNIRS]]로 잰 뇌 네트워크의 "안정성"이 1년 뒤 말소리 이해 성적을 예측**했다(CI 29명). 신경조절·[[concept-digital-therapeutics|DTx]] 연구자에게 의미 있는 점은 다음과 같다.
> - **치료 반응자 조기 예측 바이오마커 설계의 틀**: 개입 직후 한 번의 fNIRS 세션(과제 중 동적 연결성)으로 장기 결과를 예측하는 구조는, 비만 DTx·[[concept-vagus-nerve-stimulation|VNS]]·[[concept-transcranial-electrical-stimulation|tES]] 반응자 예측에 그대로 옮길 수 있다. 임상 변수(나이·난청 기간·잔존 청력)는 다변량 모형에서 유의하지 않았고 뇌 지표만 남았다.
> - **예측력은 과제 블록이 아니라 자극 사이 간격(ISI)에서 나왔다**: 설계 시 ISI를 충분히(여기서는 15–30 s) 두고 분석 단위로 쓸 가치가 있다.
> - 다만 상관의 크기(r)가 본문에 없고 P < 0.05만 보고되며, 초록과 결과가 PT/MT 영역을 서로 다르게 쓴다(아래 '내부 모순'). 탐색적 결과로 읽어야 한다.

# Dynamic functional connectivity following cochlear implantation: Predicting speech outcomes and exploring brain network dynamics

- **저널/연도**: PNAS 122(51):e2505086122, 2025-12-15 게재(2025-03-04 접수, 2025-11-11 수락). PNAS Direct Submission, CC BY-NC-ND 4.0.
- **소속**: University of Melbourne Medical Bionics, Bionics Institute(호주), University of Birmingham, Purdue University. 교신 Jamal Esmaelpoor. 호주 NHMRC GNT1163894 등 지원. 이해상충 없음.
- **설계**: 종단 관찰 연구(CI 사용자 2회 측정 + 정상청력 대조군 1회).

## 한 줄 요약
성인 후천성 난청 인공와우(CI) 사용자 29명과 정상청력(NH) 23명에게 소리만/입모양만 제시하는 이야기 과제를 주며 fNIRS(long 44 + short 8 채널)를 측정하고, sliding-window 상관 → multilayer modularity로 **동적 community 구조**를 추정했다. **CI 활성화 1개월 뒤 network switching rate가 낮을수록 12개월 뒤 말소리 이해 성적이 좋았고**(P < 0.05, 주로 ISI 구간이 주도), CI 사용자의 네트워크는 두 시점 모두 NH보다 불안정했으며, 중측두(MT)–시각피질의 cross-modal allegiance는 1개월에 NH보다 높다가 1년 뒤 차이가 사라졌고, MT의 반구 간 allegiance는 1년 뒤 개선됐다.

## 핵심 내용

### 배경
- CI는 가장 성공한 신경보철로 꼽히지만 사용자의 **약 30%**는 이득이 제한적이다. 난청 기간·발병 연령·잔존 청력·보청기 경험 같은 병력 요인은 결과 변동의 **20% 미만**만 설명한다.
- 기존 뇌영상 예측 연구는 (1) 시청각 자극에 대한 국소 활성, (2) 정적 기능 연결성을 봤다. 이 연구는 **시간에 따라 바뀌는 community(모듈) 구조**를 본다.
- 가설: 실험 중 network switching(= flexibility, 각 영역이 모듈 소속을 바꾸는 빈도)이 CI 사용자의 말소리 이해와 상관한다.
- fNIRS를 쓴 이유: CI와 완전히 호환되고 장치의 전기 간섭이 없다.

### 참가자
- CI: 영어 사용 성인 후천성(postlingual) 난청 31명 모집 → 말소리 점수 누락 1명, 데이터 품질 불량 1명 제외 → **29명**(평균 59.6 ± 14세, 남 17·여 12).
- NH 대조군: **23명**(62.0 ± 14세, 남 11·여 12), 양쪽 PTA < 30 dB HL.
- CI 사용자 전원 Trail Making Test A·B가 연령·학력 보정 정상 범위.
- 결과 측정(활성화 1년 뒤): **CNC 단어 50개(조용한 환경, 음소 정답률)**, **BKB 문장 15개(4명 babble 소음, SNR 10 dB, 단어 정답률)**. 65 dBA 자유음장, 반대쪽 귀 차폐. rationalized arcsine unit으로 변환.
- 윤리: Royal Victorian Eye and Ear Hospital HREC 19.1418H.

### 과제와 측정
- Beatrix Potter의 동화 *Mrs. Tittlemouse*를 호주 영어 여성 화자가 읽은 **36개 연속 구간**(평균 12.5 s): **소리만 18 시행, 입모양(시각)만 18 시행**, 회색 고정점 **대조 10 시행**. 시행 사이 **15–30 s** 침묵 고정점. 조건은 pseudorandomize하되 이야기 흐름은 유지. 소리 55 dBA, 스피커 1 m.
- 측정 시점: **활성화 후 1개월 이내**, **약 1년 뒤**. 같은 설정.
- 장비: CW NIRScout(NIRx), source 16·detector 16, 760·850 nm. **long 44채널(평균 3 cm)** — 하전두회, 양측 청각피질, 후두엽. **short 8채널(8 mm)**.

### 전처리
- MATLAB NIRS Toolbox. 광학밀도 변환 → **scalp coupling index < 0.5 채널 제외** → **TDDR** 움직임 보정 → mBLL로 HbO·HbR → **short-channel 회귀** → Butterworth band-pass(8차, **0.035–0.40 Hz**).
- 연결성 분석은 **HbO만** 사용(선행 연구에서 HbO가 coherence·연결성 패턴이 더 robust했다는 근거).

### 동적 연결성 분석
- **창 18 s, step 3 s** sliding-window Pearson 상관으로 창마다 채널 간 연결 행렬 → 인접 창끼리 같은 노드를 잇는 interlayer 결합으로 **multilayer 네트워크**(Mucha 방식) → multilayer Louvain으로 시공간 community 검출. 해상도 γ = 1, 결합 C = 0.2. 확률적 알고리즘이라 기록마다 **50회 반복**.
- 특징 3가지:
  - **Network switching**: 노드가 모듈 소속을 바꾼 횟수 / 가능한 변화 수. 전체 평균, 그리고 인접 창 사이의 time-dependent switching.
  - **Module allegiance**: 두 노드가 같은 모듈에 속한 창의 비율.
  - **Temporal community similarity(TCS)**: 두 시점 분할의 유사도(z-Rand score).
- 조건 라벨: 한 시행과 ≥90% 겹치는 창 = 소리/시각/대조, 어떤 시행과도 <10% 겹치는 창 = **ISI**, 10–90%는 전이 구간으로 제외.
- 강건성 점검(SI): 창별 단층 Louvain + participation coefficient, degree·strength 보존 null 모형 대비 modularity Q, 집단별 평균 community 크기 비교.

### 결과 1 — 1개월 switching이 12개월 말소리를 예측
- 1개월 측정의 평균 network switching과 12개월 CNC(조용) · BKB(소음) 점수가 **유의한 음의 상관(P < 0.05)**. 1년 측정의 switching과는 유의하지 않았다(1년 측정은 결과 평가와 같은 시점이라 예측용이 아니라 가소성 평가용).
- 조건별 탐색 분석(Benjamini–Hochberg FDR 보정): 상관은 **ISI 구간 switching**이 주도했고, 소리·시각·대조 시행 구간의 switching은 유의하지 않았다.
- 나이, 난청 기간, 비이식 귀 청력 역치를 넣은 다변량 모형에서도 **ISI switching만 유의**, 임상 변수는 모두 비유의.
- 저자 해석: ISI는 기저 안정 상태가 아니라 과제 섭동 후 네트워크가 기저로 돌아가는 **전이 구간**이며, 선행 fNIRS 연구에서 ISI가 실험 전 resting-state보다 과제 활동에 가까웠다. 재구성은 대사적으로 비싸므로 낮은 재구성(안정)이 장기 적응에 유리할 수 있다. 대안 해석: 높은 switching은 이식 전부터 진행된 보상적 가소성을 반영할 수 있다.

### 결과 2 — NH가 CI보다 네트워크가 안정
- 인접 창 n = 2–15 모든 경우에서 LME(Community Similarity ~ Group + Time + (1 + Time|Subject)): CI 두 시점 모두 NH보다 community similarity가 낮았다(**β ≈ −0.8, P < 0.001**). CI 1개월과 1년 사이 차이는 없었다.
- 시간 효과: CI 1개월 측정에서만 실험 진행에 따라 similarity가 **감소**(P < 0.001). NH와 CI 1년은 변화 없음.
- time-dependent switching은 similarity와 강한 음의 상관(**R > 0.90**, 인접 2창). CI 두 시점 모두 NH보다 switching이 높았고(**β ≈ 0.008, P < 0.001**), CI 1개월에서만 시간에 따라 증가(P < 0.001).

### 결과 3 — cross-modal 가소성 (시각–측두 allegiance)
- 측두 ROI 두 개: **PT**(후측두, 각회 포함), **MT**(중측두, 상·중측두회 일부; Shader 등의 정의).
- **MT–시각피질 allegiance**: CI 1개월 > NH(유의), 1년 뒤에는 차이 비유의 → 오랜 청각 박탈의 흔적이 CI 사용으로 줄어드는 경향.
- **PT–시각피질 allegiance**: 측정 세트 간 유의한 차이 없음. 다만 PT는 모든 세트에서 MT보다 시각피질과 allegiance가 높았다(해부학적으로 더 가까워 "topological efficiency"·뇌 경제 원리와 일치한다고 해석).

### 결과 4 — 반구 간 가소성
- **PT 반구 간 allegiance**: 세트 간 유의한 차이 없음.
- **MT 반구 간 allegiance**: 1년 뒤 유의하게 개선 → 1개월에 있던 NH와의 차이가 1년 뒤 비유의. 저자들은 난청이 뇌량 후부를 통한 청각피질 간 연결을 교란하고 CI가 이를 회복시킨다고 해석.

### 데이터 공개
- 분석 코드, community 행렬, 집단 평균 파형, 회귀 모형 코드, 영상 2개 공개. 원시 데이터 공개분은 **20명 30개 기록**(CI 10명 × 2회 + NH 10명)뿐이고 전체는 Bionics Institute 승인 필요.

### 내부 모순·한계
- **초록과 결과의 영역 불일치**: 초록은 "**PT**와 시각피질의 module allegiance 증가(1년 뒤 감소)"와 "**PT**의 반구 간 연결성 유의한 개선"을 핵심 결과로 쓰지만, 결과(Fig. 5·6)와 고찰·결론은 PT에서는 **유의한 차이가 없고 MT에서** 그 효과가 나타났다고 쓴다. 결론 절도 "midtemporal"로 적어 결과와 일치하므로 초록의 PT 표기가 오기일 가능성이 크다.
- 예측 상관의 **효과 크기(r, 신뢰구간)와 정확한 표본 수(1년 측정을 마친 CI 인원)가 본문에 없다**(SI로 미룸). 주 결과가 "P < 0.05"로만 제시된다.
- ISI 우세 결과는 조건별 **탐색 분석**에서 나왔다고 저자 스스로 밝힌다. 사전 등록 여부는 언급 없음.
- HbO만 분석했다. short-channel 회귀는 했지만 0.035–0.40 Hz 통과대역은 호흡·Mayer wave 대역과 겹치고, HbO는 전신 혼입에 더 취약하다([[yucel-2021-best-practices-for-fnirs]]는 연결성 분석에서 두피 혈관 대칭이 가짜 반구 간 상관을 만들 수 있다고 경고).
- NH 대조군은 1회만 측정해 CI의 1개월→1년 변화를 반복측정 효과·학습 효과와 분리할 수 없다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 신경보철 착용자에서 쓸 수 있는 영상법이라는 장점과 동적 연결성 응용의 사례.
- [[pinti-2020-the-present-and-future-use]] — 이 리뷰가 fNIRS 장점으로 든 "인공와우 같은 이식 장치와 호환"을 실제 종단 연구로 보여 준다.
- [[yucel-2021-best-practices-for-fnirs]] — §3.6.8(연결성: 창 길이·step, 대역, 두피 혈관 대칭에 의한 가짜 반구 간 상관) 체크 항목으로 이 연구의 반구 간 allegiance 결과를 점검할 수 있다.
- [[zhou-2026-addressing-arbitrary-choices-of-frequency]] — 연결성 분석에서 주파수 대역(여기서는 0.035–0.40 Hz)을 임의로 정하는 문제를 다룬 같은 배치의 방법론 연구.
- [[kelly-2026-evaluating-the-reliability-of-functional]] — 같은 배치. fNIRS 활성·연결성 지표의 재검사 신뢰도를 평가해, 이 연구처럼 개인차 지표로 장기 결과를 예측하려는 시도의 전제(측정 신뢰도)를 다룬다.
- [[li-2026-fnirs-guided-neuronavigated-rtms-augments]] — 같은 배치의 임상 응용. fNIRS를 개입 반응 예측(이 연구)이 아니라 개입 표적 선정에 쓴 사례.
- [[concept-vagus-nerve-stimulation]] — 신경조절 반응자 조기 예측 바이오마커를 설계할 때 이 연구의 "개입 직후 1회 측정 → 장기 결과 예측" 구조를 참고할 수 있다.
- [[concept-digital-therapeutics]] — DTx 반응자 층화에 동적 연결성 지표를 쓰는 아이디어의 근거 사례(원문은 DTx를 다루지 않음).
