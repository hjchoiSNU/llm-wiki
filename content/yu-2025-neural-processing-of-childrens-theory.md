---
title: "Neural processing of children's theory of mind in a naturalistic story-listening paradigm (Yu 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Soc Cogn Affect Neurosci. Neural processing of children's theory of mind in a naturalistic story-listening paradigm.pdf"
authors: [Chi-Lin Yu, Rachel L. Eggleston, Kehui Zhang, Nia Nickerson, Xin Sun, Rebecca A. Marks, Xiaosu Hu, Jonathan R. Brennan, Henry M. Wellman, Ioulia Kovelman]
year: 2025
journal: "Social Cognitive and Affective Neuroscience 20(1):nsaf022 (Advance Access 2025-02-27). DOI: 10.1093/scan/nsaf022"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 아이들에게 *이상한 나라의 앨리스* 1장(12.4분)을 들려주며 [[concept-fnirs|fNIRS]]를 재고, **단어마다 붙인 속성(정신상태 단어 여부, GPT-2 surprisal)을 canonical HRF와 합성곱해 GLM regressor로 쓰는** 자연주의 설계. 아동 51명 전원 데이터를 썼다(움직임으로 배제 0명).
> - **음식 연구로 옮길 설계 틀**: 연속 자연 자극(요리 영상, 음식 광고, 식사 장면 내레이션) 안의 사건(음식 단어, 음식 장면 등장)을 단어/프레임 단위로 코딩해 event-related GLM으로 분석하는 방식은 반복 시행 과제가 어려운 아동·임상군 음식 cue 연구에 그대로 쓸 수 있다. 통제 regressor(단어 유무, 단어 빈도)를 함께 넣는 점도 따라 할 만하다.
> - **주의**: short-separation 채널·전신 생리 회귀가 없고 HbO만 주 분석했다. 정서·각성을 일으키는 음식 자극이라면 이 파이프라인 그대로는 두피 혈류 혼입을 배제할 수 없다([[yucel-2021-best-practices-for-fnirs]]).

# Neural processing of children's theory of mind in a naturalistic story-listening paradigm

- **저널/연도**: Social Cognitive and Affective Neuroscience 20(1):nsaf022. 2024-03-15 접수, 2025-02-25 수락, 2025-02-27 온라인. CC BY-NC-ND 4.0.
- **소속**: Oklahoma State University(교신 Chi-Lin Yu), University of Michigan(Kovelman·Wellman·Brennan), NYU Shanghai, UC Irvine, UBC, MIT McGovern, Purdue. 대만 정부, U-M, NICHD R01HD092498·R01HD111637·R01HD109224 지원. 이해상충 없음.
- **설계**: 단면 관찰 연구, 사전등록 없음(원문 명시). 데이터·스크립트·코딩 결과 공개(Deep Blue Data, doi:10.7302/zw4w-hp67). 데이터는 COVID-19 직전 수집.

## 한 줄 요약
학령기 아동 51명이 *Alice's Adventures in Wonderland* 1장을 듣는 동안 양측 전두·측두·측두두정 fNIRS(반구당 23채널)를 재고, **정신상태 단어 vs 지각 단어** 대비로 theory of mind(ToM)를, **GPT-2 surprisal**로 언어 처리를 같은 자극 안에서 동시에 추정했다. ToM은 **좌 IFG, 양측 TPJ, 우 MTG**를, 언어(surprisal)는 **좌측 편재 언어망(좌 IFG·TPJ·STG·MTG)**을 활성화했고, **우 TPJ는 ToM에서만** 나타났다(FWE P < .05). 나이가 많을수록 ToM 관련 활성이 13채널에서 커졌고 언어는 5채널에서만 나이와 관련됐다. 저자들은 ToM과 언어가 같은 과제에서도 신경적으로 분리된다고 결론짓는다.

## 핵심 내용

### 배경
- ToM(타인의 믿음·욕구 같은 정신상태 이해)은 3세 무렵부터 나타나며 이후 사회적 상호작용·정신건강에 영향. 성인 ToM 망: precuneus, 양측 TPJ, d/m/vMPFC(Schurz 2021).
- 아동 신경영상의 난점: 윤리적 보호, 발달 뇌의 변동, 움직임 아티팩트, 반복 시행·외현 반응 요구, 과제 이해 부족 → **20% 이상 데이터·참가자 손실**이 흔하다(Bowman 2015).
- 선행 자연주의 시도: Saxe 2009(60 s 이야기 12개), Gweon 2012(20 s 이야기 다수, 모든 아동이 일부 이상 사용 가능 데이터), Richardson 2018(5.6분 애니메이션, N = 122 중 17명(12%) 배제).
- ToM–언어 관계: 104개 연구 8891명 메타분석에서 유의한 상관(Milligan 2007). 그러나 신경영상은 ToM 과제(false-belief)와 언어 과제(단어·문장 판단)를 **서로 다른 과제**로 재서, 차이가 과제 차이 때문인지 알 수 없었다 → 같은 자극에서 둘을 동시에 재는 것이 이 연구의 두 번째 목표.

### 참가자와 행동 측정
- 영어 모국어 아동 **51명**(여 23명, **5.6–11.97세**, 평균 8.88 ± 1.80), 정상 청력, 지적·인지·운동 장애 및 뇌손상 이력 없음. 미시간 남동부 편의표본, 백인 87%·다인종 13%.
- 같은 날 fNIRS 세션 + 행동 세션.
- 어휘: PPVT(표준점수 111.76 ± 17.56, 원점수 166.24 ± 23.64; 분석에는 원점수). 작업기억(일반 지능 대리): WISC-V 거꾸로 숫자 따라하기(7.16 ± 1.77).

### 자극과 단어 단위 코딩
- Lewis Carroll *Alice's Adventures in Wonderland* 1장(librivox, **12.4분**). 성인 연구(Brennan 2012 등)에서 이미 쓰인 자극.
- **언어 처리 = surprisal**: surprisal(word) = −log₂ Pr(word | 앞 문맥). 웹페이지 800만 개로 학습한 **GPT-2**로 계산. 저자들은 이 방식을 fNIRS와 아동에 처음 적용했다고 쓴다.
- **ToM = 정신상태 단어**: think, know, want, hope, wish, wonder, consider, mind, knowledge, idea, stupid, funny, curious 등. 비교 범주: **지각 단어**(see, sight, hear, sound), 신체감각 단어(tired, sleepy, dozing), 정서 단어(pleasure, fear, glad). 코더 3명, 일치율 **95%**, **Cohen's κ = 0.89**. 이 이야기에는 술어 보어를 동반한 정서 단어(정신상태와 겹칠 수 있는 형태)가 없었다.
- 초점 대비는 **정신상태 단어 − 지각 단어**: 둘 다 행위자가 세계를 참조하는 표현이라("John knows…" vs "John saw…") 정신상태 이해만의 처리를 분리한다는 논리. 신체감각·정서 단어는 통제.
- 통제 regressor 2개: **word rate**(모든 단어 = 1)와 **word frequency**(HAL 코퍼스).

### fNIRS 측정과 전처리
- TechEN-CW6, 690·830 nm, **50 Hz**. source 12·detector 24(간격 2.7 cm) → **반구당 23채널**. 머리둘레 52·54·56 cm 실리콘 캡, 10-10 체계(F7·F8·T3·T4 기준점).
- MNI 좌표는 **별도 아동 표본**의 3D digitizer + MRI로 추정(Hu 2020 방식). 커버리지: 양측 하전두·측두·측두두정.
- 측정 전 품질 점검: 80–120 dB 범위, SNR > 0.2, 심박 신호 확인.
- NIRS Toolbox. 과제 중 SNR(= 신호 강도 / 신호 분산) **> 1**을 포함 기준으로 했고 **전원 통과**. 나이와 SNR 상관 없음(P > .4).
- 50 → 5 Hz 재표본화, 광학밀도 → mBLL. **HbO 중심** 분석(HbR은 Fig. S1 보충).
- 개인 GLM: **prewhitening 자기회귀 필터 + 가중 최소제곱**(AR-IRLS 계열)으로 자기상관과 움직임 아티팩트를 통제. 별도 움직임 보정·short-separation·band-pass 단계는 기술되지 않음.
  - 언어 GLM: surprisal + word rate + word frequency (3 predictor).
  - ToM GLM: 정신·지각·신체감각·정서 단어 + word rate + word frequency (6 predictor).
- 집단: 개인 beta를 종속변수로 한 **LMEM 6개**(언어 3·ToM 3) — 주효과, ×나이, ×PPVT. 공변량: 성별, 나이, PPVT 원점수, 숫자폭. 추가로 정신상태 단어와 surprisal을 한 모형에 넣은 직접 비교 모형. 모든 분석 **FWE 보정 P < .05**.

### 결과
- **ToM(정신 − 지각)**: 좌 IFG, **양측 TPJ**, 우 MTG 활성(Fig. 4a).
- **언어(surprisal)**: 좌 IFG·TPJ·STG·MTG의 넓은 좌측 편재 활성(Fig. 4b).
- **우 TPJ는 ToM에서만**, 좌 IFG·좌 TPJ는 두 과정 모두에서.
- 사후 power 분석(FWE α = 0.05, power 80%): ToM 활성 N = 34, 언어 활성 N = 36이면 충분.
- **× 나이**: ToM은 **13채널**(좌 5·우 8)에서 나이와 관련 — 나이 든 아동일수록 양측 precentral, **양측 TPJ**, 우 IFG, 우 MTG 활성 증가(N = 38이면 80% power). 언어는 **5채널**(좌 3·우 2)만 — 좌 IFG·양측 TPJ·우 MTG 증가, 좌 MTG 감소(N = 34).
- **× PPVT(어휘)**: ToM은 4채널(좌 3·우 1) — 어휘가 좋을수록 좌 TPJ·MTG·우 precentral 증가, 좌 precentral 감소(N = 33). 언어는 8채널(좌 5·우 3) — 우 IFG·MTG·좌 TPJ 증가, 좌 STG·MTG 감소(N = 35).
- **직접 비교**: 정신상태 단어 > surprisal → **우 TPJ**. surprisal > 정신상태 단어 → 좌 MFG·MOG, 우 IFG·MTG·MOG·precentral.
- (정신 − 지각) × 나이, (정신 − 지각) × PPVT 보충 분석(Fig. S2)도 같은 분리 패턴.
- 이탈: 세션을 중단한 아동 **0명**, 움직임 때문에 배제된 데이터 **0건**.

### 해석
- 전통 ToM 과제와 같은 양측 TPJ 관여와 나이에 따른 TPJ 증가 → 패러다임 타당성 확인.
- 같은 자극에서도 ToM과 언어가 갈렸다(특히 우 TPJ) → "언어 구조(that-보어절)가 ToM을 구성한다"는 가설을 약화시킨다고 주장(직접 검증은 아님).
- 저자들의 선호 틀은 **Interactive Specialization**(Johnson 2011): 우 TPJ가 ToM에 특화되면서 좌 IFG(언어망)도 함께 쓰이고, 나이가 들수록 우 TPJ가 우세해진다(좌 IFG는 나이 관련 증가 없음). 저자 스스로 **사후 해석**이라고 명시.
- 예상 밖 결과: surprisal > 정신상태 단어에서 후두(MOG) 활성. 들은 단어를 "시각화"했을 가능성, 또는 GPT-2 surprisal이 너무 광범위해 언어 비특이 효과를 담았을 가능성.

### 한계 (원문)
- 정형 발달 영어 모국어 아동 51명, 이야기 1편, 영어만.
- fNIRS 커버리지가 제한적: 전·중측두엽, 전전두피질(MPFC 포함)이 빠졌다. 깊이·귀 해부 때문에 깊은 피질·피질하·전측두는 볼 수 없다.
- 단어 수준 속성이 망라적이지 않다(품사, 문장 내 위치, 운율 경계 강도는 Table S2에만 제시하고 모형에는 미포함).

### 내부 모순·주의할 점 (위키 확인)
- **연령 범위 불일치**: 초록은 "6–12세", 방법은 "5.6–11.97세"이고, 서론은 "5, 6, 7세" 아동을 언급한다.
- **ToM 핵심 영역인 MPFC를 측정하지 않았다**(원문이 전전두 누락을 인정). precuneus는 일부 측두두정 채널의 해부 표지(Table 1: "TPJ, AG, precuneus, IPL, STG")에만 등장한다. 결과의 "ToM 망"은 사실상 측두두정·하전두에 한정된다.
- power 분석은 **같은 데이터로 한 사후 분석**이라 표본 크기 정당화로 보기 어렵다.
- SNR 정의(강도/분산 > 1)는 일반적인 dB 기준과 다르고 전원이 통과해 품질 배제가 사실상 없었다. short-separation·전신 생리 regressor가 없어, 이야기의 정서·각성 순간에 동반된 두피 혈류 변화를 배제할 수 없다. 정신상태 단어 수, 지각 단어 수 같은 사건 수도 본문에 없다.
- 단어 사건은 초 단위로 촘촘히 이어지므로 HRF 합성곱 regressor끼리 공선성이 클 수 있는데, regressor 간 상관은 보고되지 않았다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 아동 자연주의 설계(연속 자극 + 단어 단위 event-related GLM)의 사례.
- [[pinti-2020-the-present-and-future-use]] — 이 리뷰가 든 fNIRS의 사회신경과학·발달 응용과 생태적 타당도 논지를 아동 ToM에서 구현한 예.
- [[yucel-2021-best-practices-for-fnirs]] — §3.6.7(발달 연구: 배제 절차 문서화)과 §3.5(생리 혼입 전략) 기준으로 보면, 이 연구는 배제 0명을 강점으로 내세우지만 short-separation·전신 생리 처리가 없다.
- [[wu-2022-rapid-learning-of-a]] — 또 다른 발달 fNIRS 연구(신생아 음운 학습). 둘 다 short-separation 회귀 없이 HbO 중심으로 분석한 공통점이 있다.
- [[kelly-2026-evaluating-the-reliability-of-functional]] — 같은 배치. 발달·개인차 연구에 fNIRS를 쓰려면 필요한 재검사 신뢰도를 직접 평가한 연구. 이 연구의 "나이 × 활성" 개인차 결과를 해석할 때 전제가 된다.
- [[concept-cue-reactivity]] — 연속 자연 자극 속 음식 사건을 단위별로 코딩해 GLM regressor로 쓰는 음식 cue 설계로 옮길 수 있다(원문은 음식을 다루지 않음).
