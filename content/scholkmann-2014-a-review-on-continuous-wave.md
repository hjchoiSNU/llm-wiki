---
title: "A review on continuous wave fNIRS and imaging instrumentation and methodology (Scholkmann 2014)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2014 Neuroimage. A review on continuous wave functional near-infrared spectroscopy and imaging instrumentation and methodology.pdf"
authors: [Felix Scholkmann, Stefan Kleiser, Andreas Jaakko Metz, Raphael Zimmermann, Juan Mata Pavia, Ursula Wolf, Martin Wolf]
year: 2014
journal: "NeuroImage 85:6–27 (2014; 온라인 2013-05-16). DOI: 10.1016/j.neuroimage.2013.05.004"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> CW-[[concept-fnirs|fNIRS]] 장비·광원·검출기·파장·probe 배치·mBLL·신호 성분 분류를 한 번에 정리한 고전 리뷰다. 섭식 연구자에게 쓸모 있는 점은 세 가지다.
> - **신호의 대부분은 뇌가 아니다.** 3 cm 채널에서 빛 에너지의 약 76%는 두피, 약 20%는 두개골에 흡수되고 회백질은 약 3%다. 단일 거리 채널은 뇌보다 두피에 약 10–20배 민감하다. 음식 cue·섭취 과제는 혈압·자율신경·안면 홍조를 바꾸기 쉬우므로 short-separation 회귀나 다거리 방법이 필수다.
> - **침 분비도 두피 혈역학을 바꾼다**(Sato 2011, Matsumoto 2012 인용). 씹기·삼키기·침 분비가 들어가는 섭식 과제에서는 이 혼입원이 특히 문제다.
> - **파장 선택**: 830 nm와 짝을 이루는 파장은 780 nm 미만이 좋고, 일반적 최적쌍은 704 ± 7 nm + 887 ± 12 nm다. 다만 이 최적화들은 머리카락·두피 층을 모형에 넣지 않았다. 피부·머리카락 문제는 [[yucel-2025-quantifying-the-impact-of-hair]]가 정량했다.

# A review on continuous wave functional near-infrared spectroscopy and imaging instrumentation and methodology

- **저널/연도**: NeuroImage 85 (2014) 6–27, Review. 2013-05-03 수락, 2013-05-16 온라인. fNIRS 20주년 특집.
- **소속**: Biomedical Optics Research Laboratory, Division of Neonatology, University Hospital Zurich; ETH Zürich Rehabilitation Engineering Lab; University of Bern Institute of Complementary Medicine. 교신 Martin Wolf. 이해상충 없음 선언. 스위스 국립과학재단, Nano-Tera 등 지원.

## 한 줄 요약
상용 CW 장비 17종(4채널 초과)을 제조사 설문으로 표로 정리하고, 광원(LED vs LD)·검출기(PD·APD·PMT)·파장 선택·probe 배치·mBLL·다거리(SRS, self-calibrating) 방법·신호 성분 6분류(SC1–SC6)·성분 분리 알고리즘·소프트웨어·전망을 리뷰했다. 저자들은 "diffuse"라는 말을 버리고 영상 기반 측정을 **fNIRI**(functional near-infrared imaging)로 부르자고 제안한다.

## 핵심 내용

### 배경과 범위
- CW는 광 강도만 잰다. FD(주파수 영역)는 위상 지연, TD(시간 영역)는 광자 도착 시간까지 잰다. CW는 μs(산란)·μa(흡수)를 완전히 정할 수 없어 HbO·HbR의 **절대 농도가 아닌 변화량**만 얻는다. 리뷰는 CW만 다룬다.
- 역사: Jöbsis 1977이 뇌 산소화를 처음 비침습 측정했다. 1993년 네 그룹(Chance, Hoshi & Tamura, Kato, Villringer)이 동시에 fNIRS 뇌 활성 측정을 보고했다. 이후 단일 위치 → 2D topography → 3D tomography로 발전했다.
- 당시 판단: 집단 연구에는 신뢰할 만하지만 **단일 피험자 신뢰도는 아직 부족하다**(Plichta 2006·2007 등 인용). 임상 적용의 전제 조건이다.

### 상용 장비(Table 1)
- 4채널 초과 상용 장비 17종(D1–D17)을 제조사 답변으로 정리했다. 예: OXYMON(Artinis; 760·850 nm, APD), NIRScout·NIRSport(NIRx; 760·850 nm LED, PD), CW6(TechEn; 690·830 nm 레이저, APD), FOIRE-3000(Shimadzu; 780·805·830 nm, PMT), Imagent(ISS; FD 장비, 690·830 nm).
- 가격은 단순 장비 약 $10,000에서 머리 전체 장비 수십만 달러까지다. 광원당 평균 출력은 보통 5–20 mW 이하다.
- 16 광원 × 32 검출기 장비의 이론 채널 수는 512개지만, 실제로 쓸 수 있는 채널은 배치에 따라 **50–200개**다. 그래서 표에 채널 수를 넣지 않았다.
- 비공개 알고리즘은 결과 해석을 막는다. raw 강도나 OD를 내주는 장비와 공개 도구(HomER2, NIRS-SPM, NIRFAST)를 권한다.

### 광원과 검출기
- **LED vs LD(Table 2)**: LED는 대역폭 약 35 nm(FWHM), 작고 싸고 안전하며 파장 선택이 넓다. LD는 대역폭 1 nm 미만, 광섬유 결합이 쉽지만 부피가 크고 눈 안전 문제가 있다. 695–775 nm 사이 LD는 구하기 어렵고 760 nm는 HbR 흡수 정점이다.
- **검출기(Table 3)**: PD는 이득이 없지만 동적 범위 약 100 dB, 주변광·자기장에 강하다. APD는 이득 약 100, 동적 범위 약 60 dB, 안정화 전원·냉각이 필요하다. PMT는 이득 최대 10⁷로 단일 광자 계수가 가능하지만 크고, 자기장·주변광에 약하다. SiPM은 PMT의 대안으로 소개된다.
- 잡음은 shot noise, 암전류, 열잡음 세 가지다. shot noise는 피할 수 없으므로 주변광 차단(불투명 덮개, NIR 대역통과 필터)이 중요하다.

### 파장 선택
- NIR "광학 창"은 약 650–950 nm다. 650 nm 아래는 헤모글로빈, 950 nm 위는 물이 너무 많이 흡수한다. 등흡수점은 약 800 nm다.
- **두 파장**:
  - 664 + 830 nm는 흔히 쓰는 780 + 830 nm보다 HbO를 2배, HbR을 6배 정밀하게 잰다(Yamashita 2001).
  - 830 nm와는 690 또는 760 nm를 짝지어야 하고, 770–800 nm는 산소화 정보가 빈약하다(Strangman 2003).
  - 4명 실측에서 692 + 830 nm가 SNR 최고였다(Sato 2004).
  - 두 파장이 모두 780 nm를 넘으면 안 되고, 하나는 730 nm 초과, 다른 하나는 720 nm 미만일 때 crosstalk가 낮다(Uludağ 2004).
  - 3층 모형 최적화의 최적쌍은 **704 ± 7 nm + 887 ± 12 nm**다(Correia 2010).
- **세 파장 이상**: 680/725/877 nm(3파장), 685/719/731/873 nm(4파장)(Correia 2010). 새끼돼지 실측으로 고른 782/832/884 nm(Zhu 2012) 등.
- **저자 결론**: 최적 파장은 분석 가정에 따라 다르다. 830 nm와 짝지을 파장은 780 nm 미만이어야 한다. 어느 최적화도 **피부·두피 층을 모형에 넣지 않았다.** 짙은 머리색과 모낭이 NIR를 강하게 흡수하므로 기존 권고는 유보적으로 봐야 한다.
- broadband(다파장 스펙트럼) 방식은 계산이 무겁고, 입사광 출력을 낮춰야 한다. 이론상 SNR이 가장 높은 방법은 최적 두 파장을 가능한 한 자주 샘플링하는 것이다.

### Probe 설계
- 광섬유: 광원은 코어 약 0.5 mm 다중모드 광섬유, 검출기는 지름 약 3 mm 번들을 쓴다. 광섬유는 무게·관성·결합 손실·움직임 제한이 단점이고, 직접 부착은 결합 손실이 적지만 발열·전기 안전을 챙겨야 한다.
- 광 결합은 **머리색·밀도와 피부 색소에 크게 좌우된다**(Strangman 2002 인용). 머리카락을 optode에서 치워야 하고, 검출 면적이 클수록 머리카락에 가려지기 쉽다. brush optode(Khan 2012)가 대안으로 제시된다. 접촉 압력 변화는 아티팩트를 만든다 → 스프링 홀더.
- 배치의 발전:
  1. 같은 간격·같은 거리 배열 + backprojection. 해상도는 채널 중점 사이 거리 수준이고 표층에 민감하다.
  2. 약 5 mm의 짧은 거리 채널을 추가해 표층 성분을 줄인다.
  3. 여러 거리의 중첩 측정으로 3D tomography를 한다. 높은 동적 범위가 필요하다. 육각 배열이 직사각 배열보다 동적 범위 요구가 낮다(Boas 2004). 실제 장비로 backprojection보다 해상도와 fMRI 일치가 좋음을 확인했다(Joseph 2006).
- 해상도는 SNR, 대상 깊이, optode 밀도에 좌우된다(Culver 2001). 가장 중요한 요인은 **측정 밀도**(한 부피를 지나는 광 경로 수)이며, 중첩 경로 수가 늘수록 이득은 점근적으로 작아진다(Tian 2009). 거리 종류를 늘리면 20 mm보다 깊은 조직에 민감해진다(Dehghani 2009).

### mBLL과 정량화
- ΔOD(t, λ) = Σ εᵢ(λ)·Δcᵢ·DPF(λ)·d. 두 파장 식을 풀어 ΔHbO·ΔHbR을 얻는다. 산란 손실 G는 시간에 따라 일정하다고 가정해 소거한다.
- 머리가 불균질한 것 자체는 G에 흡수되어 문제가 되지 않는다. 문제는 **변화가 뇌에만 국소적으로 일어난다는 점**이다. 그래서 mBLL은 변화 크기를 크게 과소추정한다. partial pathlength 보정으로 고칠 수 있지만 보통 하지 않는다. 활성 유무·위치·조건 비교에는 추세만으로 충분하다는 이유다.
- DPF는 나이·성별·파장·조직에 따라 다르다. 성인 머리 100명 평균은 **6.53 ± 0.99**(Duncan), 즉 개인 간 약 15% 변동이며 개인 농도 추정에 약 15% 오차를 준다. 집단 평균에서는 상쇄된다. 저자들은 **사용한 DPF 값을 반드시 보고하라**고 권한다.
- 다거리(MD) 방법: SRS(Hamamatsu, 감쇠 기울기로 μa 추정)와 self-calibrating(ISS, 대칭 배치로 결합 계수 소거)이 StO₂ 절대값을 준다. MD는 결합 변화가 모든 거리에 비슷하게 작용해 상쇄되므로 움직임에 강하고, 표층 영향을 자동으로 줄인다. 다만 두피 성분을 완전히 없애지는 못한다(Davie & Grocott 2012 인용).

### 신호 성분 6분류(Table 4)
- 세 축으로 나눈다: 출처(뇌 vs 뇌 밖), 자극 관련성(유발 vs 비유발), 원인(신경 vs 전신).

| | 유발(evoked) | 비유발(non-evoked) |
|---|---|---|
| 뇌·신경 | **SC1** 기능적 뇌 활성(신경혈관 결합) | **SC4** 자발 뇌 활성(resting-state FC의 근거) |
| 뇌·전신 | **SC2** 혈압·PaCO₂·CBF/CBV 변화 | **SC5** 심박·호흡·Mayer wave·VLF |
| 뇌 밖·전신 | **SC3** 혈압·피부 혈류/혈액량 변화 | **SC6** 심박·호흡·Mayer wave·VLF |

- **SC1의 크기**: HbO 약 0.5 μM, HbR 약 −0.2 μM(Wolf 2002). 전체 신호 변동 약 1 μM에 비해 작다. 저자들은 SC1을 "neuronal hemodynamic response", SC2–3을 "systemic hemodynamic response"로 부르자고 제안한다.
- **두피 민감도**: 단일 거리 채널은 뇌 밖 조직에 약 10–20배 더 민감하다(Al-Rawi 2001, Liebert 2004). 3 cm 거리 Monte Carlo(Haeussinger 2011)에서 흡수 에너지는 두피 약 76%, 두개골 약 20%, CSF 약 0.4%, 회백질 약 3%, 백질 약 0.0005%였다. 다거리·영상·단층 방법은 이 영향을 크게 줄인다.
- **과제 유발 전신 성분(SC2–3)의 예**:
  - PaCO₂: 말하기·암산 과제가 PaCO₂를 바꿔 fNIRS를 크게 흔든다. 고탄산은 CBF를 크게 늘리지만 두피 혈류는 거의 늘리지 않는다(Durduran 2010).
  - 혈압: 팔 들기, anagram, 단어 생성, 감정 사진 제시 등이 혈압을 바꾼다. 이마 인지 과제의 HbO 변화 상당 부분이 두피 혈류 변화였다(Takahashi 2011).
  - 자율신경: 손 쥐기 같은 단순 과제에서도 안면 홍조가 생긴다. 과제 유발 교감 동맥 수축이 신호에 섞일 수 있다(Kirilina 2012 → [[kirilina-2012-the-physiological-origin-of]]).
  - 20분 정신 스트레스 과제는 헤모글로빈 농도·hematocrit도 바꿨다. 긴 과제에서만 문제가 된다.
  - **침 분비 속도가 두피 혈역학 변화를 동반한다**(Sato 2011이 처음 보이고 Matsumoto 2012가 확인).
  - 과제에 따른 머리 움직임은 광 결합 변화로 움직임 아티팩트를 만든다.
- **비유발 진동(SC5–6)**: 심박 약 1 Hz, 호흡 약 0.3 Hz, LF(Mayer wave) 약 0.1 Hz, VLF <0.1 Hz. 진폭은 과제 상태·수면 단계·자세·나이에 따라 변하므로 SC2–3의 일부일 수도 있다. 0.1 Hz로 호흡하면 LF 진동이 공명 증폭된다. Toronov 2000은 fNIRS·fMRI 활성 신호가 주로 **자발 진동이 자극 리듬에 동기화된 결과**라고까지 결론 내렸다.

### 성분 분리 방법
- **단변량**: 대역통과·저역통과 필터(흔히 0.2 Hz 차단), 심박 적응 제거, wavelet, EMD, 블록 평균(conventional averaging). 이 방법들은 SC1–3의 주파수 대역이 SC4–6과 겹쳐 **SC1을 SC2–3에서 분리하지 못한다.**
- **다변량 1형(fNIRS 신호만)**:
  - 다거리·단층 방법(위 절).
  - 회귀: 비활성 영역 채널 빼기(Franceschini 2003), 5 mm short SD 채널을 LMMSE 회귀자로 쓰기(Saager & Berger 2005), 1.3 cm 채널 평균 회귀(Gregg 2010). 회귀 채널과 관심 채널의 간격은 **<1.5 cm**여야 하고, short 채널을 long 채널의 광원 쪽과 검출기 쪽에 하나씩 둔 2개가 1개보다 낫다(Gagnon 2011·2012·2014).
  - Kalman 필터·재귀 최소제곱, GLM, ICA·PCA(PCA가 ICA와 같거나 낫다는 보고와 ICA가 유발 반응 추출에 낫다는 보고가 공존), TRCA 등.
  - HbO–HbR 상관 부호를 쓰는 방법: 신경 성분은 음의 상관, 전신 성분은 양의 상관이라는 가정(Cui 2010의 CBSI류, Yamada 2012). 저자들은 이 둘이 SC1을 SC2–3에서 원리상 분리할 수 있는 유일한 1형 방법이라고 평가한다.
- **다변량 2형(외부 생리 신호 추가)**: 손가락 맥박산소계 심박 파형으로 적응 필터(Morren 2004), 평균 혈압·심박·두피 혈류를 GLM에 넣기(Tachtsidis 2010), fMRI로 잰 두피 정맥 신호를 회귀자로 쓰기(Kirilina 2012; HbO가 특히 오염됨), ICA 후 생리 신호와 상관(Patel 2011). 2014년 시점에는 이런 방법이 드물었다. 이 흐름의 후속 체계화가 [[scholkmann-2022-systemic-physiology-augmented-functional]](SPA-fNIRS)이다.

### 소프트웨어와 전망
- 도구: NIRS-SPM(GLM + Euler characteristic), TOAST(UCL, FEM), NIRFAST(FEM, 형광 재구성 가능), PMI(선형화 확산 방정식, 해부 정보 불가), MCX(GPU Monte Carlo), NAVI(NIRx 상용), Jichi Medical University MATLAB 함수.
- 전망: CW 장비는 광원·검출기 수와 동적 범위를 늘릴 것이다. 광원보다 검출기를 늘리는 편이 조직에 들어가는 에너지를 늘리지 않고 정보를 늘린다. TD는 SPAD·TDC 기반 소형화로 가장 크게 발전할 것이다. probe는 머리카락 영향을 줄이는 방향(brush optode, 생체적합 접착제, 광섬유 직물)으로 발전해야 한다. 응용으로 단일 피험자 임상 진단, 신경피드백, hyperscanning, 동물 복지, 단일 시행 BCI를 든다.

### 한계와 내부 불일치
- 체계적 문헌 검색이 아닌 서술형 리뷰다. 장비 표는 제조사 답변을 그대로 옮겼고 독립 검증이 없다. 2013년 시장 기준이라 이후 장비(착용형 HD, LUMO, Kernel Flow 등)는 없다.
- 초록은 "20주년"(1993년 기준), 결론은 "35번째 생일"(1977년 Jöbsis 기준)이라고 쓴다. 기준 연도가 다를 뿐이다.
- 신호 크기 수치: SC1이 HbO 약 0.5 μM이라는 값은 partial volume 보정 없는 mBLL 기준으로 보인다. [[huppert-2006-a-temporal-comparison-of-bold]]는 partial volume 보정 50을 넣어 HbO 7.9 ± 1.8 μM을 보고한다. 단위가 같아도 보정 계수에 따라 한 자릿수 이상 다르다(위키 메모).

### 위키 내 다른 주장과의 관계
- ⚠️ **short-separation 거리**: 이 리뷰는 약 5 mm 채널(Saager & Berger)과 1.3 cm 채널(Gregg) 회귀를 모두 소개하고, 회귀 채널–관심 채널 간격 <1.5 cm를 권한다. 위키의 다른 기준은 성인 <15 mm·최적 8 mm([[yucel-2021-best-practices-for-fnirs]]), <10 mm([[cooper-2012-a-systematic-comparison-of]])다. 1.3 cm 채널은 다른 기준으로는 short-separation이 아니다.
- ⚠️ **"몇 cm" 침투**: 이 리뷰의 "NIR 빛은 조직 속으로 몇 cm 전파된다"는 생체 조직 일반의 광 전파 서술이다. 피질 측정 깊이(1.5–2 cm, [[pinti-2020-the-present-and-future-use]]; 0.5–2 cm, [[huppert-2006-a-temporal-comparison-of-bold]])와 혼동하면 안 된다. 같은 리뷰가 회백질 흡수 에너지를 약 3%로 적는다.
- HbO가 전신 혼입에 더 취약하다는 점(Kirilina 2012 인용)은 [[kirilina-2012-the-physiological-origin-of]], [[overview-fnirs-methodology]]의 HbO vs HbR 논의와 일치한다.

### 섭식 연구에서의 의미 (위키 해석)
- **씹기·삼키기·침 분비**: 리뷰가 든 침 분비–두피 혈역학 연관(원 연구는 위키 자료 없음)과 혈압·자율신경 반응은 음식 섭취 과제에서 동시에 커진다. short-separation 회귀(간격 <1.5 cm, 가능하면 광원·검출기 쪽 각각)와 심박·혈압·PETCO₂ 기록(2형 방법)을 함께 계획해야 한다. 근거 틀은 [[scholkmann-2022-systemic-physiology-augmented-functional]].
- **음식 cue 영상**: 감정 사진 제시가 혈압을 바꾼다는 인용은 음식 사진·광고 같은 각성 자극에도 그대로 걸린다. 이마(전전두) 채널은 두피 혈류 혼입에 특히 취약하다(Takahashi 2011 인용). 섭식 연구의 주 표적이 전전두([[concept-prefrontal-cortex-feeding]], [[concept-orbitofrontal-cortex]])라 이 문제를 피할 수 없다.
- **장비 고르기**: raw 강도를 내주는 장비, 830 nm와 780 nm 미만을 짝지은 파장, 머리카락 대응 optode가 기준이 된다. 피부·머리카락이 다양한 표본이면 [[yucel-2025-quantifying-the-impact-of-hair]]의 결론(850 nm 쪽이 피부 색소 영향이 작음, 검출기 감도가 중요)을 함께 본다.
- **보고**: DPF 값, 파장, 장비, 회귀 방법을 반드시 적는다. 체크리스트는 [[overview-fnirs-event-related-analysis]].

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 리뷰는 CW 장비·mBLL·신호 성분 분류의 기초 참고문헌이다.
- [[overview-fnirs-methodology]] — fNIRS 방법론 지도. 장비·파장·생리 혼입 절의 배경.
- [[concept-diffuse-optical-tomography]] — 리뷰가 소개한 다거리 중첩 측정 → 3D tomography의 이후 발전.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 같은 제1저자의 후속. 이 리뷰의 "다변량 2형"(외부 생리 신호)을 SPA-fNIRS로 체계화.
- [[kirilina-2012-the-physiological-origin-of]] — 리뷰가 인용한 과제 유발 두피 혈역학·HbO 오염의 원 연구.
- [[pinti-2020-the-present-and-future-use]] — 6년 뒤의 인지신경과학용 fNIRS 리뷰. 침투 깊이·HbO vs HbR 서술 비교.
- [[stute-2025-the-fnirs-glossary-project-a]] — mBLL·DPF·short-separation 용어 정의.
- [[huppert-2006-a-temporal-comparison-of-bold]] — 리뷰가 인용한 파장 최적화(690/830 nm)를 실제로 쓴 BOLD·ASL 동시 측정.
- [[eggebrecht-2014-mapping-distributed-brain-function-and]] — 리뷰가 전망한 고채널 CW 장비·DOT의 실현 사례.
- [[yucel-2025-quantifying-the-impact-of-hair]] — 리뷰가 "향후 과제"로 남긴 머리카락·피부 색소의 영향을 115명으로 정량.
- [[cooper-2012-a-systematic-comparison-of]] — 리뷰가 단변량 방법의 한계로 든 움직임 아티팩트 보정 비교.
- [[concept-prefrontal-cortex-feeding]] — 두피 혼입에 가장 취약한 전전두가 섭식 fNIRS의 주 표적.
