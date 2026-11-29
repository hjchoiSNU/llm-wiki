---
title: "fNIRS-based brain-computer interfaces: a review (Naseer & Hong 2015)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2015 Front Hum Neurosci. fNIRS-based brain-computer interfaces- a review.pdf"
authors: [Noman Naseer, Keum-Shik Hong]
year: 2015
journal: "Frontiers in Human Neuroscience 9:3 (published 2015-01-28). DOI: 10.3389/fnhum.2015.00003"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 2004–2014년 [[concept-fnirs|fNIRS]]-BCI 연구를 신호 획득 → 전처리 → 특징 추출 → 분류 → 응용 순서로 정리한 초기 리뷰. 음식 cue·섭식 의사결정을 fNIRS로 **디코딩하거나 neurofeedback 형태의 [[concept-digital-therapeutics|DTx]]**로 만들려는 사람에게 쓸모 있는 점은 두 가지다.
> - **전전두 과제가 실용적이다**: 머리카락이 없어 신호가 좋고, 두 음료 중 선호를 전전두 신호로 맞힌 연구(Luu & Chau 2009, n = 9, LDA 약 80%)가 이미 있다. 음식 선호·갈망 디코딩의 출발 사례로 볼 수 있다.
> - **그러나 이 리뷰의 전처리 기준은 지금 기준으로 낡았다**: 대부분 band-pass 필터에 기댔고, 표에 정리된 분류 정확도(대략 62–97%)는 short-separation·전신 생리 회귀 없이 얻은 값이 많다. 음식 cue는 자율신경 반응을 일으키므로, 이 수치들을 기대치로 쓰기 전에 [[yucel-2021-best-practices-for-fnirs]]·[[von-luehmann-2020-using-the-general-linear]]의 기준(GLM·SS 회귀를 교차검증 안에)으로 다시 봐야 한다.

# fNIRS-based brain-computer interfaces: a review

- **저널/연도**: Frontiers in Human Neuroscience 9:3, 2015-01-28 게재.
- **소속**: 부산대학교 Cogno-Mechatronics Engineering·기계공학부. 교신 홍금식(Keum-Shik Hong). 한국연구재단 NRF-2014R1A2A1A10049727 지원.
- **성격**: 서술형 리뷰(체계적 문헌검색 절차 기술 없음). 2004–2014년 주요 연구를 Table 1로 정리.

## 한 줄 요약
fNIRS-BCI의 표준 다섯 단계(신호 획득, 전처리, 특징 추출·선택, 분류, 응용 인터페이스)를 정리한 리뷰로, **운동피질(motor imagery)과 전전두피질(mental arithmetic 등)이 가장 흔한 측정 부위**이고, 잡음 제거는 주로 band-pass 필터, 특징은 HbO의 **평균·기울기**, 분류기는 **LDA**(연구의 약 45%)가 주류라고 결론짓는다. 저자들은 앞으로 hybrid EEG–fNIRS, bundled-type probe, **initial dip** 검출이 정보전송속도 한계를 풀 것이라고 전망한다.

## 핵심 내용

### 배경과 역사
- BCI는 말초신경·근육을 거치지 않는 제어 통로로, ALS·척수손상·locked-in state(LIS) 환자의 의사소통과 신경재활을 목표로 한다.
- fNIRS는 근적외선(대개 650–1000 nm)으로 HbO·HbR 농도 변화를 modified Beer–Lambert law로 계산한다. 장점으로 저비용·휴대성·안전성·(fMRI 대비) 낮은 잡음·전기 잡음에 둔감함을 든다.
- 연대기: Coyle 2004가 처음 fNIRS-BCI 가능성을 보였다(공 쥐기 motor imagery, HbO 역치). 2007년 Coyle(Mindswitch on/off, 정확도 80% 이상), Sitaram(실행 vs 상상, SVM·HMM 80% 이상), Naito(ALS 40명, 그중 17명 완전 LIS; 암산·음악 상상 = "예", 휴식 = "아니오"). Naito에서 완전 LIS가 아닌 환자의 70%는 응답 해독에 성공했지만, 완전 LIS 환자는 **40%에서만** 작동했다(작동한 경우 정확도 약 80%).
- 2009년 Luu & Chau: 9명이 두 음료를 마음속으로 평가해 선호를 고르는 과제에서 전전두 광강도 신호 + LDA로 **선호 해독 약 80%**. 같은 해 Tai & Chau: 정서 유도 과제, 유전 알고리즘 특징 선택 후 LDA·SVM 75–94%.

### 신호 획득
- source–detector 거리는 깊이와 직결된다: 피질 측정에 약 **3 cm** 권장, **1 cm 미만은 피부층만**, **5 cm 초과는 신호가 너무 약함**.
- 배열 예: 전전두는 source 3·detector 8이면 대부분 과제에 충분, 운동피질은 6×6으로 전체를 덮는다.
- **운동피질**: motor execution(손가락 tapping, 팔 들기, 무릎 신전, 쥐기)은 근수축의 고유감각 피드백이 섞여 신호가 순수 중추성이 아닐 수 있다 → **motor imagery**(공 쥐기, 손가락 tapping 상상, 손목 굴곡 상상 등)가 더 선호된다.
- **전전두피질**: 머리카락이 없어 움직임 아티팩트·신호 감쇠가 적고 운동장애 환자에게 적합. 암산(특히 연속 뺄셈, 예: 450−15, 435−10…), 음악 상상, 숫자 세기, 풍경 상상, 문자 쓰기 상상, 물체 회전, 미로 과제, 정서 유도, 거짓말·선호·시각 자극 해독 등. fNIRS-BCI 연구의 **절반 이상이 전전두 과제**.
- Hwang 2014: 과제 조합 28가지를 비교해 **암산/물체 회전**, **암산/오른손 motor imagery**가 LDA로 가장 좋았다.

### 전처리
- 잡음을 장비 잡음, 실험 오류(움직임), 생리 잡음으로 나눈다. 장비 잡음·실험 오류는 광학밀도를 농도로 바꾸기 전에 제거하는 것이 낫다.
- 장비 잡음: 고주파 → 저역통과(예: 3–5 Hz 차단; 원문 PDF 추출에서 대시가 깨져 "35 Hz"로 보인다).
- 움직임: spike 형태. Wiener filter, PCA 기반 공간 필터, wavelet, Savitzky–Golay 등(비교는 Cooper 2012 참조).
- 생리 잡음: 심박(약 1–1.5 Hz), 호흡(0.2–0.5 Hz), **Mayer wave(약 0.1 Hz, 혈압 변동)**.
- **Band-pass 필터**가 가장 흔하다. 보고된 대역 예: 0.01–0.8, 0.1–0.5, 0.01–0.2, 0.1–0.5 Hz. 저자들은 "0.1–0.4 Hz 대역이 심박·Mayer wave를 대부분 제거하면서 10 s 주기 과제 반응을 보존한다"고 쓴다(아래 '내부 모순' 참조). Butterworth·elliptic·Chebyshev 간 우열은 보고되지 않았다.
- **고급 방법**: 호흡처럼 혈역학 반응과 대역이 겹치는 잡음은 band-pass로 못 뺀다 → adaptive filtering, PCA, ICA, 회귀 모형에 심박·호흡·혈압 성분 추가, 생리 신호를 외생 입력으로 넣는 **ARMAX** 모형. ICA는 저역통과보다 나았다는 연구(Hu 2011, Santosa 2013)가 있으나 실시간 적용은 미해결. PCA는 채널 수와 제거할 고유벡터 수에 성능이 크게 좌우돼 채널이 적으면 권하지 않는다. 그래서 실시간성 때문에 **band-pass가 여전히 지배적**.
- **두피 혈류**: short-distance detector, adaptive filter(short 채널로 global interference 추정 후 제거, Zhang 2007·2009), SPM에 아티팩트 regressor 추가, ICA(Kohno 2007은 IC 하나의 공간 분포가 laser Doppler로 잰 피부 혈류와 일치함을 확인; Funane 2014는 다거리 optode로 얕은/깊은 층 분리)로 제거할 수 있다. [[kirilina-2012-the-physiological-origin-of]]도 이 맥락에서 인용된다.

### 특징 추출·선택
- 광강도에서 직접 뽑기도 하지만 대부분 HbO·HbR·HbT·COE(= HbO − HbR)에서 뽑는다.
- 휴리스틱 특징: 평균, 기울기, 분산, 진폭, 왜도, 첨도, zero crossing. **연구의 거의 절반이 평균 또는 기울기**를 쓴다.
- 그 밖에 Kalman filter·재귀 최소제곱·wavelet 계수를 특징으로 쓰기도 하나 휴리스틱 대비 유의한 정확도 향상은 보이지 않았다. 유전 알고리즘(LDA를 적합도 함수로)으로 특징 선택.
- 저자들은 HbO가 HbR·HbT보다 과제 활성 평가에 robust하고, Plichta 2006에서 HbO의 재검사 신뢰도가 더 높았다는 이유로 **HbO 기반 특징을 권한다**.

### 분류
- **LDA**: Fisher 기준 J(v) = vᵀS_b v / vᵀS_w v 최대화. 단순·저연산이라 온라인 BCI에 적합. 2004–2014 연구의 **약 45%**가 LDA(Figure 3).
- **SVM**: margin 최대화, 정규화 상수 C로 이상치 허용, RBF kernel로 비선형 가능(연산 부담 증가).
- **ANN**, **HMM**(시계열 확률 분류), 그 밖에 PLSDA, QDA. 비선형 분류기가 정확도를 높인 예도 있으나 속도 때문에 선형 분류기가 선호된다.

### Table 1 요지 (2004–2014 주요 연구)
- 표에 실린 분류 정확도는 대략 **55.7%(HMM)에서 96.6%(LDA)** 범위다. PDF 텍스트 추출에서 표의 행 정렬이 어긋나 개별 수치를 연구에 정확히 대응시키기 어려운 곳이 있어, 여기서는 본문에서도 확인되는 값만 옮긴다: Naseer 2014 전전두 온라인 이진 의사소통 약 82%(본문), Fazli 2012 EEG+HbR 결합 motor execution 92.6%·motor imagery 83.1%(표 항목에 EEG+HbR로 명시). 표 후반의 이진 95.5%·삼진 92.4%·사진 91.5%는 행 순서상 Shin & Jeong 2014(Naive Bayes)로 보인다(정렬 불확실).
- Hwang 2014(과제 조합 비교)는 표에서 ">70%(암산·물체 회전)", Hong 2015(다중 클래스 LDA)는 ">75%"로 보인다.
- 전처리 열은 대부분 low-pass 또는 band-pass이고, 몇몇 연구는 ECG·호흡·혈압·피부전도를 **분류 특징으로 추가**했다(Falk 2011, Zimmermann 2013).

### 응용
- 실제 응용은 대부분 훈련·시연 수준. 두 가지 한계: **느린 정보전송속도와 높은 오류율**, 그리고 실험실 밖에서는 집중이 필요한 정신 과제를 수행하기 어렵다.
- **신경재활·neurofeedback**: Mihara 2012(motor imagery 혈역학 상관 증강), Mihara 2013(뇌졸중 환자), Kober 2014(장기 반복 neurofeedback은 국소 활성을, sham feedback은 넓게 퍼진 활성을 유도).
- **의사소통**: Naito 2007·Naseer 2014 이진 예/아니오(온라인 약 82%), Sitaram 2007 좌우 손 motor imagery로 커서를 움직이는 word speller.
- **운동 복원**: 의수·휠체어 제어. 안전상 낮은 오류율과 실시간성이 필요.
- 기타: 환경 제어, 오락(fNIRS 기반 게임은 아직 없음).

### 전망과 결론
- 혈역학 지연이 정보전송속도를 제한하지만, fast optical response와 **initial dip**(신경 발화 직후 HbO 감소·HbR 증가) 검출이 대안으로 제시된다.
- 저자들은 **hybrid EEG–fNIRS**가 각각 단독보다 낫다고 본다(Fazli 2012, Kaiser 2014, Khan 2014, Koo 2014): 분류 정확도를 높이거나 제어 명령 수를 늘린다.
- 상용 fNIRS-BCI는 아직 없다(2015 기준).

### 내부 모순·주의할 점
- **"fNIRS는 fMRI와 비교해 피질하 신호 접근에 매우 매력적"**이라는 문장(Neuro-rehabilitation 절)은 앞 문장의 EEG 한계("피질하 접근 불가")와 이어지는 맥락상 오기로 보인다. fNIRS는 피질 표면 몇 cm만 보므로 피질하 신호를 잴 수 없다([[yucel-2021-best-practices-for-fnirs]]도 fNIRS는 깊은 피질을 보지 못한다고 명시).
- **0.1–0.4 Hz band-pass 권고**: 같은 문단에서 Mayer wave를 약 0.1 Hz, 호흡을 0.2–0.5 Hz로 제시하고 바로 다음 문단에서 호흡은 band-pass로 못 뺀다고 쓴다. 0.1–0.4 Hz 통과대역은 Mayer wave 경계와 호흡 대역을 그대로 통과시키고, "10 s 주기 과제"의 기본 주파수(0.1 Hz)도 경계에 걸린다. 따라서 이 권고는 문자 그대로 받아들이기 어렵다.
- "몸에 부착하므로 움직임 아티팩트에 덜 민감하다"는 서술과 "움직임이 spike 잡음을 만든다"는 전처리 절 서술이 공존한다(fMRI 대비 상대적 의미로 읽어야 함).
- 본문과 Table 1 수치가 어긋나 보이는 곳: 본문은 Sitaram 2007을 "80% 이상", Tai & Chau 2009를 "75–94%"라고 쓰지만 표의 해당 구역에는 73(SVM)·89(HMM), 96.6(LDA)·94.6(SVM)이 보인다(표 정렬 문제일 가능성도 있음).
- Table 1의 정확도는 대부분 소표본·오프라인·서로 다른 과제에서 나왔고, 교차검증 방식과 전처리를 학습 데이터 안에 넣었는지가 보고되지 않아 **직접 비교·기대치로 쓰기 어렵다**([[von-luehmann-2020-using-the-general-linear]]의 정보 누설 경고 참조).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 리뷰는 hub의 "BCI·디코딩 응용" 쪽 초기 정리.
- [[von-luehmann-2020-using-the-general-linear]] — 이 리뷰가 다룬 band-pass·휴리스틱 특징 중심 BCI 파이프라인을 GLM + short-separation 회귀로 대체하고, 전처리를 교차검증 안에 넣으라고 처방한 후속 관점 논문.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — 이 리뷰가 "band-pass로 못 빼는 생리 잡음"의 대안으로 든 회귀·adaptive 접근을 다중 생리 신호로 확장(tCCA).
- [[yucel-2021-best-practices-for-fnirs]] — §3.6.10(기계학습: 비신경 성분이 정확도를 부풀린다) 기준으로 이 리뷰의 Table 1 정확도를 다시 읽어야 한다.
- [[kirilina-2012-the-physiological-origin-of]] — 이 리뷰가 두피 혈류 혼입 근거로 인용한 논문.
- [[pinti-2020-the-present-and-future-use]] — 같은 배치의 인지신경과학 fNIRS 리뷰. BCI·neurofeedback보다 자연주의 실험·hyperscanning 쪽을 다룬다.
- [[li-2026-fnirs-guided-neuronavigated-rtms-augments]] — 이 리뷰가 전망한 "신경재활·신경자극 후 가소성 모니터링" 방향의 임상 사례(fNIRS로 rTMS 표적 선정).
- [[concept-digital-therapeutics]] — fNIRS neurofeedback을 DTx로 만들 때 이 리뷰의 한계(느린 정보전송속도, 실험실 밖 집중 곤란)가 그대로 걸린다.
