---
title: "A cortical basis for perception of internal gut sensations"
type: paper
created: 2026-12-07
updated: 2026-12-07
source: "raw/2026_Nature_Rafael_A cortical basis for perception of internal gut sensations.pdf"
authors: [Omer Rafael, Stav Shtiglitz, Juliet Miller, Yael Prilutski, Itay Talpir, Ayal Lavi, Yoav Livneh]
year: 2026
journal: Nature
doi: 10.1038/s41586-026-11340-7
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **마우스가 자기 장(gut) 감각을 "보고(report)"하게 만든 첫 정량 패러다임.** 비침습 경피 red LED + ChRmine로 nodose ganglion의 Oxtr⁺ vagal mechanosensory 뉴런을 켜고, Go/No-Go lick 보고로 **detection threshold ~1–3 Hz, d′, 시간적 한계(4 s→1 s→4 pulse 열화, 2–8 s delay 열화)** 까지 뽑았다 — [[concept-interoception|interoception]]을 외부감각과 같은 psychophysics 문법으로 다룰 수 있게 된 지점이고, 사람의 ingestible vibrating capsule 프로토콜과 직접 맞춰볼 수 있는 동물 대응물이다.
> 가져올 것 셋: (1) **보고 과제 설계 자체** — hunger/satiety를 "섭취량"이 아니라 **역치·d′·시간창**으로 정량화하는 틀 ([[concept-need-motivation-pleasure-utility|NMPU]]의 Need=감각증거 vs Utility=읽어내기를 행동에서 분리); (2) **비침습 말초 광유전** — nerve cuff 수술 없이 afferent를 켜는 electroceutical/DTx 친화 도구; (3) **인공자극의 생리적 눈금 맞추기** — refeeding 후 장 직경 1.5배(2.06±0.33→3.25±0.23 mm)에 상응하는 vagal firing과 15 Hz 광자극을 등가 비교해, 역치가 "식후 vagal firing의 약 5–20%"라고 환산한 방식.
> 핵심 해리: **자극 표상은 과제와 무관하게 안정(InsCtx 32±3% 뉴런이 frequency-tuned)인데, 지각 보고(choice probability)는 어려운 psychophysics 과제에서만 나타남**(15.4±4% vs 1-frequency 6.2±2.4%, P=0.028).
> ⚠️ 가장 약한 고리: 보고 채널이 **licking 하나**인데 그 자극이 licking을 **반사적으로 억제**한다(Fig 1i–k) — 지각과 운동 억제의 분리가 reversal 과제 하나에 걸려 있다. mechanosensory 정체성도 "putative" — balloon 팽창에 반응한 건 23%(45/198)뿐이고 췌장 afferent 기여는 배제 못 함. 그리고 "불확실성 하 지각 지원" 주장의 인과 근거는 **부분 억제가 'stimulus present' 쪽으로 편향(bias)시킨 결과**(n=6)와 **one-tailed 약물 실험(n=4)** 이다.

# A cortical basis for perception of internal gut sensations (Rafael 2026)

## 한 줄 요약
Weizmann Institute **Yoav Livneh lab** (제1저자 Omer Rafael·Stav Shtiglitz 공동)이 *Nature*에 보고한, **마우스 interoceptive psychophysics**의 수립. Oxtr⁺ vagal afferent(NG-OxtR⁺)를 비침습 광유전으로 등급화해 자극하고, head-fixed Go/No-Go lick 보고로 심리측정함수를 얻은 뒤, 같은 마우스의 **mid-posterior insular cortex(InsCtx) L2/3를 microprism 2-photon으로 단일세포 해상도 영상**하고 광유전·약물로 교란했다. 결론은 두 층의 분리다 — InsCtx는 **자극(감각) 표상**을 과제 맥락과 무관하게 유지하지만, **지각 보고의 상관(choice probability)** 은 자극 강도가 매 시행 변하는 어려운 과제에서만 나타나고, 그 맥락에서만 부분 억제가 보고를 편향시킨다. 광범위 약물 억제는 두 과제 모두에서 보고를 망가뜨린다.

## 핵심 내용

### Background
- interoception이 정서·인지·행동을 형성한다는 틀은 ([[concept-interoception]], [[knight-liberles-2025-interoception|Knight & Liberles 2025]]) 자리 잡았지만, **내부 신호가 어떻게 의식적 percept가 되어 행동을 유도하는지**는 미지. 외부감각에서 통했던 psychophysics(Mountcastle 1967, Parker & Newsome 1998, Carandini & Churchland 2013)가 interoception에 적용되지 못한 이유는 **내부 자극을 정량적으로 변주하면서 동시에 신경활동을 기록·조작할 수 없었기 때문**.
- 사람에서는 ingestible vibrating capsule(Mayeli 2023 Nat Commun)로 통제가 가능해졌으나 세포 해상도 기록·유전 조작과 결합 불가.
- 위장 mechanosensory 신호는 특화된 vagal afferent → **NTS**([[concept-dorsal-vagal-complex]])로 전달되고, NTS는 장기·modality별 표상을 보존(Zhao 2022 Nature, Ran 2022 Nature). 피질 종착은 **InsCtx** — 원래 "vagal receptive cortex"로 동정된 영역이며 posterior/mid는 내장·체감각, anterior는 정서·인지 통합 쪽으로 기울어진 구배 ([[concept-insula]]).
- 저자들이 mechanosensation을 고른 이유: **시간적으로 국한(temporally confined)** 되어 있어 trial 구조에 넣기 쉽고, 사람 capsule 연구와 비교 가능.

### Method
**유전 접근 + 비침습 광유전**
- `retro-AAV-EF1a-DIO-ChRmine-mScarlet`을 **Oxtr-t2a-cre**(JAX 031303) 마우스 **NTS**에 양측 주입(AP −7.5, ML ±0.4, DV −5.2~−4.8 mm) → 역행 표지로 **NG-OxtR⁺** 뉴런에 ChRmine 발현. 목 수술로 vagus를 노출하지 않아도 되는 것이 설계의 핵심.
- 대조군: Oxtr-cre + `retro-AAV-CAG-FLEX-tdTomato`, 또는 C57BL6. 8–24주령, 양성(both sexes), food restriction 자유체중의 80–85%.
- 자극: **630 nm LED(UHP-F-5-630), 102 mW mm⁻²(마우스별 15–102 mW mm⁻² 범위), 15 Hz, duty 10%(pulse 6.67 ms), 4 s**, 목 아래·측면 light guide 2개. **masking light** 625 nm, ~28 mW mm⁻², 10 Hz, duty 20% + 불투명 neck cover로 시각 탐지 차단.
- 검증 4종: ① NG 조직학(양측 발현, DMV motor 뉴런엔 없음), ② 장 IGLE 표지, ③ vagus nerve cuff 전기생리(platinum-iridium, 1,000× 증폭, 300 Hz–5 kHz, 200 ms bin), ④ **NG 2-photon 칼슘영상 중 근위 소장 balloon 팽창**(90/115/140 µl, 50 s 자극 = 10 s 팽창 + 10 s 수축).

**행동 과제(모두 head-fixed, MonkeyLogic2, capacitance lickspout, 보상 600 mM sucrose ~5 µl)**
- **Sucrose consumption test**: lick-triggered closed-loop 1 s 자극, 40 trial, ITI 30 s. lick reduction index = (opto − no-opto)/(opto + no-opto).
- **VagalOpto→NoReward (1-frequency detection)**: odour(ethyl butyrate) 2 s → lick window 2 s. **odour 앞에 4 s 자극이 있으면 무보상**, 없으면 보상. odour는 양 조건 동일 → 자극이 유일한 판별 단서. 180–200 trial/session, 1:1.
- **VagalOpto→Reward (reversal)**: 새 odour(isoamyl acetate), 자극이 있으면 보상. 자극 파라미터 동일, 의미만 반전.
- **Interoceptive psychophysics**: 지속 4 s 고정, **빈도 0.5/1/3/5/7.5/10/15 Hz 7수준을 무작위 혼합**(등확률), 보상확률 50% 고정. 세션 시작 20 trial(0 또는 15 Hz만)은 분석 제외, 이후 ~280 trial. **추가 훈련 없이 1–2일만 시행**. 빈도를 변주한 이유: 피부·지방·근육·침샘의 광흡수 때문에 **광강도 간 정량비교가 불가**하고, ChRmine의 느린 kinetics가 4 s 동안 pulse를 합산해주기 때문.
- 보조 과제: conditioned taste preference(2 odour–2 juice, acesulfame K 25 mM), odour 일반화, 세션 내 contingency 반전, pulse 수 시험(60/15/4/1 pulse), delay 시험(0/2/4/6/8 s). d′는 모두 **Hautus correction**.

**기록·조작**
- **InsCtx 2-photon**: `AAV8-hSyn-GCaMP7f` 4지점 250 nl + **2 mm microprism**(hypotenuse alumium coating) 좌측 InsCtx 위 ~2.2×2.2 mm craniotomy, squamosal plate 아래로 삽입. 발현 ≥6주 후 훈련. 15 fps, 920 nm, ×10/0.5 NA, 1.5× zoom, FOV 906×906 µm(512×512 px), 깊이 90–200 µm(⚠️ 추출본 Methods에 "90–200 mm"로 찍혀 있음 — µm 오타), laser 15–80 mW(objective 앞단). Suite2p 정합 → **DeepInterpolation** denoise → ROI → neuropil 0.7 차감 → ΔF/F(4.5분 창 10th percentile baseline) → z-score. 움직임 성분은 PCA/ICA로 x–y displacement와 상관된 component 제거.
- **광유전 억제**: `AAV1-CaMKIIa-stGtACR2-FusionRed` 양측 InsCtx(AP 0, ML ±4, DV −4~−3.8), fibre DV −3.3 mm, **blue ~10 mW 5 s**. 발현 면적 기준 **47 ± 3%**(mean ± s.d.) 추정. 검증은 **InsCtx→CeA axon fibre photometry**([[schiff-2018-an-insula-central-amygdala-circuit|insula→CeA]] 축 이용). ⚠️ pilot에서 **약한 흥분만으로도 발작**이 생겨(piriform과 유사) 흥분 조작은 포기, 억제만 사용 — 즉 "InsCtx 활동을 올리면 어떻게 되는가"는 이 논문에 없다.
- **약물 억제**: muscimol 0.05 µg µl⁻¹ + baclofen 0.02 µg µl⁻¹ **0.3 µl/반구**, 0.1 µl min⁻¹, 15분 후 검사. 같은 마우스에서 saline day 교차. 부분 psychophysics는 1/3/5 Hz 3수준 180 trial.
- 분석: auROC + permutation(500–1,000회), neurometric sigmoid/Gaussian 적합(shuffle보다 나은 적합만 채택), **choice probability**(CR vs FA, trial-history 균형 bootstrap 500회, **동일 CR을 둘로 쪼갠 CR–CR 대조로 마우스별 null 분포**를 만들어 5%/2.5%/1%/0.5% false-positive 역치 설정), SVM/naive Bayes sliding-window decoder(0.3 s 창, 70/30 holdout, 500 iteration), Laplacian eigenmap 2단 임베딩(20→6차원) + 8-cluster manifold 분석([[concept-joint-brain-behaviour-modelling]] 계열). 통계는 Shapiro–Wilk/Levene 기반 자동 검정 선택 + FDR + bootstrap 10,000회 CI.

### 결과 1 — NG-OxtR⁺는 장 팽창에 반응하고, 비침습 광유전으로 섭취를 줄인다
- **장 팽창 반응**: NG-OxtR⁺의 **약 23%(45/198 뉴런, 4마리)** 가 소장 balloon 팽창에 반응. 저자 해석: balloon이 소장 길이의 **~3–6%**만 덮으므로 과소추정일 것. (= 이 집단이 "순수 mechanosensory"임을 보인 게 아니라 **일부가 mechanosensitive**임을 보인 것. 본문도 일관되게 "putative"라고 씀.)
- **섭취 억제**: ChRmine⁺(n=14) vs 대조(n=5) lick reduction index 차이 **P = 0.003**(two-sided Mann–Whitney, rank-biserial **r = 0.86**). WT·tdTomato 대조는 무효과. 성차 없음(ChRmine⁺ male 12 vs female 5, P = 0.8; 대조 male 5 vs female 2, P = 0.38). water restriction에서도 재현(ChRmine⁺ n=3 vs 대조 n=5, **P = 1.3×10⁻⁴**, Hedges g = 5.47). opto trial 보상 개수 감소 P = 7×10⁻⁴(Welch, Hedges g = 1.74, n=17 vs 7), no-opto trial은 차이 없음(P = 0.3).
- **혐오 때문이 아니라는 논거**: ① 자극이 끝나면 다음 trial에서 즉시 핥기 재개(일시적 반사성 억제), ② head-fixed conditioned taste preference에서 조건화 중에는 선호가 크게 떨어지지만(**0.06 → −0.55**, adj. P = 0.03, r = −0.855) 자극 없는 test day에는 **0.06 → −0.06**로 아주 작은 변화만(adj. P = 0.03, r = −0.86), ③ 아래 reversal에서 같은 자극이 **보상 예측 cue로도 학습**됨. 그래도 저자는 "**transiently mildly aversive일 가능성은 배제 못 한다**"고 명시.
  - ⚠️ 본문은 "about 0.5 during conditioning versus around −0.06 after conditioning"이라고 적었는데 Extended Data Fig 1f 범례는 **−0.55**다. 본문의 "0.5"는 −0.55의 탈자/부호 누락으로 보이지만, 추출본만으로 확정 불가하므로 양쪽 숫자를 모두 남긴다.
- **생리적 눈금**: 금식 소장 외경 **2.06 ± 0.33 mm** → 2시간 재급식 후 **3.25 ± 0.23 mm**(약 1.5배, mean ± s.e.m., 군당 n=4). 그 1.5배 팽창이 유발한 vagal spike rate 증가와 15 Hz 광자극이 **유사**(P = 0.84, paired t-test, n=4). ⚠️ 이는 **차이 없음을 보인 것**이지 등가를 증명한 것이 아니다(n=4, 동등성 검정 아님). 저자도 "자연 자극은 장 분절을 순차적으로 동원하지만 광자극은 동시 동원"이라는 질적 차이를 적어 둠.

### 결과 2 — 마우스는 vagal mechanosensation을 "보고"할 수 있고, 그 보고는 학습된 의미를 따른다
- **VagalOpto→NoReward**: ChRmine⁺ **n=19**에서 hit↑·FA↓, **P = 3.6×10⁻²¹, Cohen's d = −12.08**(two-sided paired t-test). 대조 n=5는 무학습(P = 0.42). 15 Hz에서는 **첫 세션 내에 학습**, 이후 유지. 1 Hz 코호트(n=4)는 더 서서히 학습하되 결국 d′ 상승·FA 감소.
- **reversal로 "lick 억제 반사" 가설 기각**: 같은 마우스 **n=9**가 VagalOpto→Reward도 학습. 두 과제 간 hit·FA는 비슷(**Padj = 0.099 / 0.164**), 각 과제 내 hit vs FA는 유의(**둘 다 Padj = 0.0078**, r = −0.87, FDR-corrected Wilcoxon). 즉 동일 자극으로 **행동 보류와 실행을 모두** 유도 → 고정된 suppression bias로는 설명 불가. d′는 reversal을 거쳐도 유지. 훈련 효과: 첫 세션 전반부 vs 마지막 세션 d′ 개선 P = 0.012(Wilcoxon, r = −0.79).
- **학습된 의미 의존성**: 새 odour로 바꿔도 d′·hit 유지·FA 낮음(n=6, 일반화 성립). 반면 **세션 내에서 contingency만 뒤집으면 성능 붕괴**, 재학습 필요(n=6).
- **시간적 한계**(둘 다 주로 FA 증가로 열화, hit은 유지):
  - **지속시간**: 60 pulse(4 s) → 15 pulse(1 s) → 4 pulse(~0.26–0.27 s) → 1 pulse(6.67 ms)로 갈수록 d′ 하락(n=6). → 내부 신호를 **시간 적분**한다는 해석.
  - **지연**: 자극 종료–odour 간 0/2/4/6/8 s에서 지연이 길어질수록 하락(n=6). → 유발된 내부 mechanosensory 신호의 **행동적 접근 가능 시간이 수 초**.
- **특이성 통제**:
  - **caspase 절제**(`AAV9-flex-taCasp3-TEVp` 양측 NG): **거의 완전 절제 n=3은 반복 훈련에도 학습 실패(P = 0.129)**, 부분 절제 n=3은 여전히 판별(P = 8.4×10⁻⁴, Cohen's d = −19.9). → NG-OxtR⁺가 과제 수행에 필요.
  - **aortic depressor nerve 양측 절단** 후에도 정상 수행(n=4, P = 0.002, Cohen's d = −5.18) → **대동맥궁 입력은 불필요**.
  - 심박: 일부 마우스에서만 감소했고, 감소군/비감소군 모두 성능 높음. **체온 저하·torpor 없음**(n=3) → Scott 2025 Nat Metab의 hypometabolism 보고와 Oxtr-t2a-cre 계통의 불일치는 여기서도 후자 쪽.
  - 췌장 afferent 기여는 **배제하지 못했고**, 저자는 "대사 신호는 느려서 이 빠른 행동 반응을 설명하기 어렵다"는 **논증으로** 처리(측정 아님).

### 결과 3 — interoceptive psychophysics: 역치 ~1–3 Hz
- 15 Hz 훈련 후 안정 성능(**CR = 92.8 ± 2.6%, d′ = 3.1 ± 0.3**, n=10)에서 7빈도 혼합 시행.
- 고전적 **sigmoidal detection curve**, 15 Hz 최대 CR **98.5 ± 1.5%**, sigmoid 적합 **R² = 0.98 ± 0.01**(n=10). shuffle 대비 적합 우월 **P = 3.28×10⁻¹³**, Cohen's d = 19.9. 역치는 sigmoid 변곡점 x₀로 정의, bootstrap 1,000회 95% CI.
- **행동 역치 ≈ 1–3 Hz**, 저자 환산으로 **식후 vagal firing rate의 약 5–20%**. (환산은 결과 1의 n=4 비교에 의존한 **추론**.)
- 보상 이력 무영향: after-reward vs not-after-reward 역치 차이 없음(P = 0.27, n=10).

### 결과 4 — InsCtx 단일세포는 자극 강도를 sigmoid/Gaussian으로 부호화
- **2,763 뉴런 / 5마리**(마우스당 553 ± 262, mean ± s.d.; 범위 228–915; ⚠️ 5×553 = 2,765로 반올림 불일치).
- **감쇠 동역학**: deconvolved 반응이 peak의 2/3까지 **0.85 ± 0.47 s**, 자극 종료(odour 개시) 시점에 peak의 **35.6 ± 8.6%** 잔존. 행동의 delay 의존성(결과 2)과 시간상수가 맞물림. 또한 자극이 trial을 넘어 지속되는 상태 변화를 만들지 않음을 보임.
  - ⚠️ **본문·Extended Data Fig 3e는 "two-thirds of peak"**, **Methods는 "one-third of peak amplitude"** 로 적혀 있다(상호 모순). 0.85 ± 0.47 s가 어느 기준인지 추출본으로 확정 불가.
- **frequency–response 유형**: **sigmoidal 14.5 ± 2.6%**(단조 증가, 고전적 neurometric), **Gaussian 17.4 ± 1.6%**(특정 빈도에 tuned). 합 **32 ± 3%**, 두 유형 비율 차이 없음(P = 0.41, paired t-test, n=5). 억제 반응형도 존재하나 흥분형보다 드묾(sigmoid P = 0.007, d = −2.3; Gaussian P = 0.013, d = −1.9; two-way RM-ANOVA condition P = 0.004, type P = 1.0, interaction P = 0.65).
- **분포**: sigmoidal 반응 역치(최대반응 50%)는 **행동 역치 근방에 몰리면서도 빈도 전역에 넓게 분포**, Gaussian peak는 **행동과 무관하게 저빈도(1·3 Hz)에 집중**. 예시 마우스 116 sigmoidal / 71 Gaussian 뉴런. 전체 **sigmoidal n=367 / Gaussian n=461**(5마리). ⚠️ 범례의 "73.4 ± 32.1"·"92.2 ± 42.2"는 367/5·461/5와 정확히 일치하므로 **역치 값이 아니라 마우스당 뉴런 수**이며, 범례가 이를 mean ± s.e.m.로 표기한 것은 오기로 보인다. 변이계수(CV)는 **91.7 / 85.6**(뉴런 쪽)과 **24.8**(행동 쪽)이 제시되지만, ⚠️ 어느 숫자가 sigmoidal/Gaussian/행동에 대응하는지 추출본에서 축 라벨이 깨져 확정 불가 — 요지는 **뉴런 역치 분포의 개체 간 변이가 행동 역치 변이보다 3–4배 크다**는 것.
- **공간 구조 없음**: sigmoidal/Gaussian은 공간적으로 섞여 있고 일관된 topography 없음(마우스별 permutation P = 0.72/0.98/0.95/0.45/0.07; radial AUC P = 0.31/0.93/0.82/0.03/0.3).
- **licking·보상 이력 독립**: after-reward / not-after-reward로 나눠도 유형 비율 동일(P = 0.62 / 0.125).
- **집단 디코더가 행동보다 민감**: SVM을 각 마우스의 행동 역치보다 2단계 낮은 빈도에서 훈련해도 **5마리 모두에서 디코더 정확도 > 행동 탐지율**(Δ 전부 양수). **모든 마우스가 탐지 못하는 0.5 Hz도 chance 이상으로 디코딩**. 반대로 15 Hz로 훈련한 디코더는 저빈도로 일반화 실패(빈도 tuning이 분리되어 있다는 증거). Gaussian·sigmoidal·무작위 부분집합 제거 후에도 디코딩 대체로 유지(단 sigmoidal 제거 시 15 Hz 훈련 디코더의 저빈도 성능이 소폭 하락).
- → **측정된 것**: 행동으로 보고되지 않는 감각정보가 InsCtx 집단에 남아 있다. **추론**: 그 정보가 "읽히지 않는다"는 것 — 이 논문이 다음 결과로 밀고 가는 지점.

### 결과 5 — 핵심 해리: 지각 보고는 psychophysics 과제에서만 부호화된다
동일한 물리 자극에서 **detected(CR)** vs **undetected(FA)** 를 비교(모두 odour·행동반응 **이전** 구간).
- **단일세포 choice probability**: psychophysics **15.4 ± 4%** vs 1-frequency VagalOpto→NoReward **6.2 ± 2.4%**(5% false-positive 기준) — **P = 0.028, Cohen's d = 1.5, n=5**. 1%·2%·10% 역치에서도 같은 방향(P = 0.048 / 0.047 / 0.031, d = 1.3 / 1.3 / 1.5). 즉 1-frequency 과제의 6.2%는 **명목 false-positive rate 5%와 사실상 구별되지 않는 수준**.
- Gaussian·sigmoidal 양쪽 모두 choice probability를 가짐(두 유형 간 차이 없음). CP 양/음 뉴런의 **공간 clustering은 5마리 중 3마리에서만** 유의.
- **집단 디코딩**: detected vs undetected가 **psychophysics에서는 유의하게 디코딩되지만 1-frequency에서는 안 됨**(과제 비교 **P = 0.024, Cohen's d = 1.58, n=5**; naive Bayes로도 동일). 결정적 대조: **자극 유무(presence) 디코딩은 두 과제에서 동등하게 정확**(Extended Data Fig 4g) → 차이는 신호 품질이 아니라 **보고 관련 성분의 유무**. detected/undetected trial 수가 비슷한 빈도만으로 제한해도 유지 → 자극 강도 교란 아님.
- **manifold cluster dynamics**(n=4, 1마리는 trial 간 상관이 낮아 제외):
  - 1-frequency 과제의 FA는 "자극 표상 + 보상 기대"의 단순 합처럼 보임.
  - psychophysics의 FA는 **빈도와 무관하게 자극 표상이 결여**되고 보상 기대만 닮음.
  - 정량화: detected vs undetected 유사도가 psychophysics에서 더 낮음(**P = 0.04, Cohen's d = −1.3**), reward(hit) vs undetected는 두 과제 모두 유사(P = 0.42, d = −0.11), reward vs detected P = 0.1, d = −0.8 (**one-sided** paired t-tests).

### 결과 6 — InsCtx 조작: 부분 억제는 "편향", 광범위 억제는 "보고 자체의 요구조건"
> ⚠️ Fig 3 범례의 패널 문자가 추출본에서 어긋나 있다(본문은 psychophysics를 3i,j / 1-frequency를 3k / hit을 3l로 인용하는데, 범례는 j = 1-frequency, k = hit으로 배정하고 이어서 l·m·n을 다시 서술한다). **숫자 자체는 모호하지 않으므로** 아래는 범례의 조건–숫자 쌍으로 정리한다.

**부분 광유전 억제(stGtACR2, 47 ± 3% 발현, vagal 자극 1 s 전~종료까지 5 s, vagal 자극 trial의 50%·보상 trial 300개 중 60개, 빈도당 ≥50 inhibition trial; floor/ceiling 회피를 위해 마우스별 medium/low/very low 3수준 선택, 보통 5/3/1 Hz)**
- **psychophysics에서 CR 증가(= FA 감소)**: 전체 **P = 0.002, Cohen's d = 2.42, n=6**. 수준별 **very low P = 0.0009(d = 2.86), low P = 0.007(d = 1.81), medium P = 0.013(d = 1.54)**.
- **같은 빈도를 단일빈도 과제로 따로 주면 효과 없음**: medium P = 0.61(n=5), low P = 0.61(n=5), very low P = 0.59(n=3).
- **그러나 자극이 없는 trial에서도 "자극 있음" 쪽 오보고가 증가**: psychophysics **P = 0.03, n=6, rank-biserial r = −0.86**(hit rate 변화) / 1-frequency는 모두 무효과(P = 0.47 / 0.81 / 0.75). → **민감도 개선이 아니라 criterion shift(보고 편향)**. 논문 본문도 "biased perception toward 'stimulus present'"로 적는다. ⚠️ 본문의 "increased (incorrect) stimulus-present reports on no-stimulus trials (hits)"라는 표현은 **hit rate가 내려갔다**는 뜻이며(no-opto trial에서 핥기를 보류), 괄호의 "(hits)"는 trial 종류 라벨이다 — 추출본에서 가장 오독하기 쉬운 문장.
- 특이성 대조: **odour만 쓰는 2-odour Go/NoGo**에서 동일 타이밍 억제는 무효과(n=6, hit 양 조건 100%, CR P = 0.44) → odour 판별·licking·일반 동기 문제 아님. **15 Hz VagalOpto→NoReward / →Reward**에서도 모두 무효과(n=5; P = 0.31 / 0.063 / 0.625 / 0.068).
- **in silico 교란으로 기전 추정**: detected trial에서 가장 억제된 **상위 20% 뉴런**(디코딩 정확도가 plateau되는 비율)에 **중등도** 억제를 FA trial에 더하면 FA가 detected class로 이동하며 **행동 개선폭과 정량적으로 일치**. **강한** 억제는 대응이 깨지고, **전체 집단** 또는 **상위 20% 최대 활성 뉴런**을 억제하면 디코딩이 **악화**. → 광유전 억제는 네트워크를 통째로 침묵시킨 것이 아니라 **특정 활동 패턴을 바꾼 것**이라는 해석(단, 이는 **모델 내 추론**이며 실험적 세포군 특이 조작이 아님).

**광범위 약물 억제(muscimol + baclofen)**
- **psychophysics에서 CR 감소(= 탐지 손상), hit은 보존**: 전체 **P = 0.03, n=4**; 수준별 very low **P = 0.12(비유의)**, low **P = 0.049(d = 1.19)**, medium **P = 0.01(d = 2.21)** — **one-tailed** paired t-tests. hit rate는 변화 없음(P = 0.85, n=4).
- **1-frequency 과제에서도 동일하게 손상**: CR **P = 0.005, Cohen's d = 1.7(one-sided), n=6**; hit P = 0.41.
- ⚠️ 범례의 효과크기 부호가 엇갈린다(전체 Cohen's d = **−1.42**인데 같은 방향 효과의 수준별 d는 **+1.19 / +2.21**). 부호 규약 불일치로 보이며 방향 자체는 본문(탐지 감소)과 일치.
- → **대비가 결론의 핵심**: 부분 억제는 **불확실성이 높은 맥락에서만** 보고를 편향시키고, 광범위 억제는 **두 과제 모두에서** 자극 의존 보고를 없앤다. 저자 결론: InsCtx는 **보고 일반에 필요**하고, **불확실성 하 지각에 추가 역할**.

### 결과 7 — 자극 표상과 보상 표상은 구별되며 과제 맥락에 둔감
- 대부분 InsCtx 뉴런이 **vagal 자극 또는 보상** 중 하나에 유의 반응, 일부는 양쪽에 반응. 범주별 값(vagal-opto only / reward only / both): psychophysics **16.7 ± 3.4 / 22.8 ± 4.8 / 49.8 ± 4.8%**, VagalOpto→NoReward **27.8 ± 3.8 / 19.8 ± 6.6 / 54.7 ± 6.7%**, VagalOpto→Reward **22.0 ± 6.3 / 26.9 ± 5.1 / 45.4 ± 2.8%**. ⚠️ 추출본이 Venn 라벨–숫자 대응을 보존하지 못했고 두 번째 조합은 합이 100%를 넘으므로(102.3%) **어느 값이 어느 범주인지는 확정 불가** — 다만 Extended Data Fig 5g의 마우스별 개수(psychophysics light-only/reward-only = 24/219, 24/100, 78/102, 24/355, 50/420)로 보아 **가장 큰 값이 보상 반응군**인 것은 분명하다.
- **동시 반응 뉴런에서 vagal 유발 억제는 보상 반응과 역상관**(모든 마우스에서 음의 상관, **mean r = −0.22, 범위 −0.36~−0.16, 전부 P ≤ 0.004, n=5**) → 두 신호가 이질적 집단 안에 **때로 상반된 패턴으로** 심겨 있음.
- **과제 간 비교**: 보상·vagal 반응 비율이 psychophysics vs 1-frequency에서 차이 없음(P = 0.812 / 1, Wilcoxon, n=5), VagalOpto→NoReward vs →Reward에서도 차이 없음(P = 0.72 / 0.9, paired t, n=4). 단 **psychophysics 중 15 Hz에 반응하는 뉴런 수는 더 적어**(P = 0.06) **맥락 의존적 빈도 tuning 이동**을 시사.
- VagalOpto→Reward에서 opto-hit trial은 **vagal 표상과 보상 표상의 순차적 단순 합**으로 나타남 → InsCtx 반응은 과제 contingency나 후속 행동반응과 **대체로 독립적인 감각 특성**을 반영.
- 공간 clustering은 과제에 따라 들쭉날쭉(VagalOpto→NoReward 5마리 중 4, psychophysics 5마리 중 1) → 일관된 topography 없음.
- **저자 종합 프레임(해석)**: InsCtx가 등급화된 vagal 감각 표상을 **감각 증거의 신뢰도(Bayesian/predictive coding의 'precision')에 따라** 보고로 변환한다. mid-posterior는 증거·prediction error, anterior는 예측·allostatic command라는 기존 predictive-processing 모델(Barrett & Simmons 2015 — [[concept-interoception]] 참조)에 자신들의 해리를 끼워 넣는 방식. 불확실성에서 어떻게 가중이 바뀌는지는 **serotonergic/cholinergic/adrenergic neuromodulation**을 "speculate"한다고 명시 — 데이터 없음.

### 한계

**저자가 직접 적은 것**
- "**we cannot rule out that NG-OxtR⁺ stimulation is transiently mildly aversive**" — 반사성 lick 억제가 혐오가 아님을 세 갈래로 논증하되 완전 배제는 포기.
- **NG-OxtR⁺는 대동맥궁·췌장도 신경지배**할 수 있음(Zhao 2022, Scott 2025). 대동맥궁은 절단 실험으로 배제했으나 **췌장 afferent 기여는 "배제할 수 없다"**(느린 대사 신호라서 빠른 반응을 설명하기 어렵다는 **논증**으로만 처리).
- 자연 자극은 장 분절을 **순차** 동원하는데 광자극은 **동시** 동원 → 시공간 패턴이 생리적이지 않음.
- Go/No-Go 성능은 **decision bias·response propensity**를 반영할 수 있음(reversal로 반박하되 한계로 명시).
- **심박 반응이 마우스마다 달랐다**(일부 감소). 선행 연구(torpor/hypometabolism 보고)와 계통 간 불일치는 미해결.
- **InsCtx 흥분 조작 불가** — 약한 흥분에도 발작이 생겨 억제만 시험. 양방향 인과 비대칭.
- InsCtx의 anterior/mid/posterior **구획 명명이 문헌마다 불일치**해 "mid-posterior"로 타협했고, 영상 영역 내 기능–해부 조직화는 찾지 못함.
- manifold 분석에서 **1마리 제외**(유의한 반응은 있었으나 trial 간 상관이 낮았음). mis-targeted 임플란트·주입 마우스는 post-hoc 조직학으로 제외. **blinding 없음**(저자는 post-hoc 제외가 내부 대조 역할을 한다고 주장).
- 불확실성 하 가중 변화의 기전(neuromodulation)은 **speculation**이라고 자기 표기.

**추가로 짚을 것**
- **보고 채널이 licking 하나**다. 신뢰도 보고·metacognition·2AFC가 없어 **sensitivity와 criterion의 분리가 구조적으로 제한**된다. d′(Hautus correction)이 보완하지만 Go/No-Go는 두 성분을 섞는다. 사람 interoceptive psychophysics의 핵심 지표(confidence, metacognitive efficiency)가 빠져 있어, "사람 프로토콜과 교량" 주장은 아직 탐지 역치 수준에서만 성립.
- **보고해야 하는 자극이 보고 effector를 직접 억제한다**(Fig 1i–k의 lick 억제). reversal 과제로 반박했지만, VagalOpto→Reward에서도 보상을 받으려면 **자극이 진행 중/직후인 상태에서 핥아야** 하므로 반사성 억제와 보고가 완전히 분리되지는 않는다. 이 논문에서 가장 구조적인 교란.
- **비침습 광유전의 공간 특이성**. 102 mW mm⁻²의 red light가 목 피부를 통과하며 침샘·근육·경부 vagus 간선까지 지난다. 특이성 논거는 간접(대조 바이러스/WT, caspase 절제, 대동맥 절단, masking light, 절제 시 InsCtx photometry 반응 소실)이고 **광경로 상 축삭 통과 자극(axon of passage)** 을 직접 배제한 실험은 없다. 게다가 **FA 수를 확보하려고 마우스별 광강도를 15–102 mW mm⁻²로 달리** 썼으므로 **개체 간 자극 강도가 정렬되어 있지 않다**(빈도·duty만 공통).
- **"자극 강도" 축이 임의 단위**다. 광흡수 때문에 강도 대신 빈도를 변주했으므로 심리측정함수의 x축은 Hz이고, 생리적 단위(장 팽창 mm, vagal spike/s)로의 환산은 n=4의 비유의 비교 하나에 의존한다.
- **psychophysics가 1–2 세션 naive probing**이다. 역치는 안정화된 수행이 아니라 첫 노출 상태의 값이며, "어려운 과제"는 자극 분포·trial 당 보상률·세션 이력이 1-frequency 과제와 동시에 다르다. 핵심 음성 결과(단일빈도에서 효과 없음)는 **n=5/5/3**에 걸려 있다.
- **licking/movement 회귀**: 움직임은 Suite2p displacement와 상관된 PCA/ICA component 제거로 다루고, 반응 분류는 masking-light 대조 + trial-history 균형 bootstrap으로 통제했다. 그러나 **보상 반응과 lick 반응을 하나의 'reward/licking' 범주로 합쳤다**(저자 명시: 분리가 본 연구의 목표가 아님). 따라서 결과 7의 "보상 표상"은 **보상 + 핥기 운동**이며, 보상 가치의 표상으로 읽으면 과대해석이다.
- **n이 작고 일부 핵심 검정이 one-tailed**: 영상 n=5, manifold n=4(→Reward는 n=3), 광유전 억제 n=6, 약물 n=4(psychophysics)/n=6(1-frequency). 약물 실험의 주요 CR 비교는 one-tailed, manifold 유사도 비교도 one-sided paired t-test.
- **결론의 비대칭**: "일반적으로 보고에 필요"는 **약물 실험 하나**(과제 특이성 없음, 그러나 one-tailed·n=4/6)에, "불확실성 하 지각에 추가 역할"은 **편향 효과**(민감도 개선이 아니라 criterion shift)에 근거한다. 저자가 abstract에서 쓴 "supporting perception under conditions of uncertainty"는 이 bias 결과 위에 올린 **해석적 도약**이며, in silico 교란은 그 도약을 **모델 안에서** 보강한 것이다.
- **데이터 가용성**: 원자료는 "큐레이션 중"으로 요청 시 제공. 코드는 https://github.com/livnehlab/InsulaGutSensations_2026 (Suite2p + custom MATLAB/Python).

## 관련 페이지
- [[concept-interoception]] — 본 위키 interoception hub. 이 논문은 그 hub에 **"의식적 보고(conscious report)" 축의 동물 모델**을 처음 채워 넣는다. hub가 정리한 "의식/비의식 수준"이라는 교과서적 구분을 **역치·d′·시간창**으로 조작화한 사례.
- [[concept-insula]] — mid-posterior insula의 내장·체감각 편향이라는 구배 서술에 **세포 해상도 증거**를 추가. 단, 저자들은 **mid/posterior 구획 명명 자체가 문헌마다 불일치**하며 자기 영상 영역 안에서 기능–해부 조직화를 찾지 못했다고 명시 — hub의 "전방=정서/후방=1차 내수용" 구배를 마우스에 그대로 옮길 때 주의 신호.
- [[livneh-2020-estimation-of-current-and-future]] — **같은 lab의 직접 선행 연구**. 2020은 insula가 **현재·미래 생리상태**를 지속활동과 cue 반응으로 부호화함을 보였고(L2/3 1,953 뉴런, 9마리), 본 논문은 같은 microprism·manifold 파이프라인(Talpir & Livneh 2024)으로 **단일 trial 수준의 "지각 보고"** 로 내려간다. 연속선이자 해상도 전환.
- [[concept-vagal-afferent-neurons]] — VAN hub가 적어 둔 **Oxtr⁺ = distension-sensitive, 활성 시 AgRP 억제·장기 satiety (Bai 2019, Scott 2025)** 항목의 후속. 본 논문은 같은 집단이 **행동적으로 보고 가능한 감각**을 만든다는 점을 추가하는 동시에, **balloon 팽창 반응은 23%(45/198)뿐**이라는 제약을 남긴다 — hub의 "mechanosensors" 분류를 쓸 때 "집단 전체가 mechanosensory"로 읽지 말 것. Scott 2025의 torpor/hypometabolism 보고와는 **본 논문이 체온 저하 없음(n=3)으로 불일치**.
- [[concept-dorsal-vagal-complex]] — vagal 신호의 1차 관문. 본 논문은 NTS를 **역행 표지 경로로만 사용**하고(NTS 자체는 기록·조작 안 함) 바로 피질로 올라간다. DVC hub의 "AP vs NTS 분업"과 충돌하지 않지만, **NTS→InsCtx 중계(PBN·thalamus 경유) 자체는 미측정**이라는 공백을 남긴다.
- [[zhao-2026-direct-interoceptive-input-to-the]] — insula 내수용 입력의 **다른 modality**(leptin/adiposity, INS^LepR). 두 논문을 겹치면 insula가 **빠른 mechanosensory(초 단위)** 와 **느린 adiposity(시간·일 단위)** 를 모두 받는 다중 시간축 내수용 피질이라는 그림. Zhao는 학습된 operant 섭식을, Rafael은 지각 보고를 읽어 **"insula 출력의 행동 읽기"가 서로 보완**.
- [[nord-2021-disrupted-dorsal-mid-insula]] — 인간 정신질환 전반에서 수렴하는 손상 locus가 **좌측 dorsal mid-insula**. 본 논문이 영상·조작한 영역이 그 마우스 대응 후보이며, Nord가 제시한 "내수용 prediction error 중계" 가설에 대해 **Rafael의 결과는 부분 지지·부분 긴장** 관계다 — 자극 표상은 과제 무관하게 안정적이었고(순수 prediction error라면 맥락 의존이 기대됨), 맥락 의존성은 **보고 성분**에서만 나타났다.
- [[weber-2025-interoceptive-origin-reinforcement-learning]] — "진짜 reinforcer는 post-oral interoceptive 신호"라는 RL 재구성. 본 논문은 그 interoceptive 신호가 **보상 표상과 같은 피질 집단 안에서, 때로 반대 부호로**(co-responsive 뉴런의 r = −0.22) 공존함을 보여 Weber의 primary/proxy 분리에 피질 기질을 제공. 단 본 논문의 "보상" 범주는 **보상 + 핥기**가 합쳐진 것이어서 Weber의 primary reward와 1:1 대응시키면 안 된다.
- [[concept-need-motivation-pleasure-utility]] — NMPU에서 **Need(감각 증거)와 그 증거를 행동으로 읽어내는 단계**가 이 논문에서 실험적으로 갈라진다(자극 표상 상시 vs 보고 표상 조건부). Need를 "AgRP 활성"처럼 **상류 신호로만** 정의하던 방식에, "같은 신호가 읽히는지 여부가 따로 결정된다"는 층을 더한다.
- [[de-lartigue-2026-critical-role-gut-brain-signalling]] — 사용자 공저 NRGH 리뷰의 3-stage 비만 모델에서 **stage 3 = vagal dysfunction**. 본 논문의 psychophysics는 그 dysfunction을 **"역치 상승·d′ 감소"로 측정 가능한 표현형**으로 만든다 — DIO 마우스에서 같은 과제를 돌리는 것이 가장 직접적인 후속 실험.
- [[onimus-2026-the-gut-brain-vagal-axis-governs]] — vagal tone이 mesolimbic dopamine을 permissive하게 gating한다는 인과 증거. Onimus는 **vagus 제거 → 보상계 약화**(하류 dopamine), Rafael은 **vagus 활성화 → 피질 지각 보고**(상류 cortex). 같은 축의 두 출구이며, 본 논문에서 InsCtx 뉴런이 vagal 자극과 보상에 상반 부호로 반응한 것은 두 출구가 **피질에서 교차**함을 시사.
- [[mehrhof-2025-an-interoceptive-model-of-energy]] / [[concept-metabolic-interoception]] — 사람 쪽 energy allostasis 프로그램. 본 논문은 그 모델이 요구하는 "**bottom-up 내수용 증거의 정밀도(precision)**"를 마우스에서 조작 가능하게 만든다. 저자들도 결론을 Bayesian precision 언어로 적는다. 역으로 Mehrhof/Nord 라인이 쓰는 지표(confidence·metacognition)는 **본 과제에 아직 없다**는 것이 교량의 남은 격차.
- [[schiff-2018-an-insula-central-amygdala-circuit]] — insula→CeA 축. 본 논문은 **이 투사를 stGtACR2 억제 검증용 photometry 경로로 사용**했다(InsCtx→CeA axon 신호). 즉 억제의 효력 검증이 Schiff 축을 경유하지만, **CeA 하류에서 지각 보고가 어떻게 변하는지는 측정하지 않았다** — 두 페이지 사이의 빈칸.
- [[essner-2026-brainstem-sensing-of-multiple-body]] — Andermann lab의 LPBN 다중 신체신호 감지(Andermann은 본 논문 acknowledgements에도 등장). brainstem에서 다중 신호가 섞이는 단계와, 피질에서 **하나의 modality가 보고로 변환되는** 단계를 나란히 놓고 읽을 수 있다.
- [[concept-joint-brain-behaviour-modelling]] — 본 논문의 핵심 분석 무기(SVM sliding-window decoder, Laplacian eigenmap manifold + 8-cluster 전이, in silico perturbation)가 이 hub의 범주에 정확히 들어온다. hub의 경고("디코딩 정확도는 기전 증거가 아니다")가 그대로 적용되는 사례 — **디코더는 0.5 Hz를 읽지만 마우스는 보고하지 못한다**는 것이 본 논문의 가장 흥미로운 지점이자, "읽히지 않는다"는 해석이 디코딩에서 기전으로 넘어가는 경계.
- [[person-kim-sung-yon]] — 이 논문의 **peer review에 Sung-Yon Kim이 Hyeongjun Cho와 공동 리뷰어로 참여**(Nature 공개 peer review 정보). 서울대 같은 분야 내 리뷰 네트워크 기록.
