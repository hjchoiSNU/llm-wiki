---
title: "False positives and false negatives in fNIRS (Tachtsidis & Scholkmann 2016)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/NPh-003-031405.pdf"
authors: [Ilias Tachtsidis, Felix Scholkmann]
year: 2016
journal: "Neurophotonics 3(3):031405 (Jul–Sep 2016; published online 2016-03-09, corrected 2016-03-15). DOI: 10.1117/1.NPh.3.3.031405"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]] 신호 변화가 **신경혈관 결합이 아닌 전신 생리(호흡·PaCO₂, 평균 동맥압, 자율신경)와 두피 혈류에서 올 수 있다**는 문제를 "위양성/위음성"으로 정의한 짧은 commentary다. 이후 SPA-fNIRS([[scholkmann-2022-systemic-physiology-augmented-functional]])와 best-practice 지침([[yucel-2021-best-practices-for-fnirs]])의 출발점이다.
> - 음식 cue·실제 섭취·공복/포만 조작은 심박·혈압·호흡과 자율신경을 바꾸는 조작이다. 그래서 섭식 fNIRS 연구는 원문이 말하는 "강한 전신 활성을 일으키는 과제"에 해당한다(원문은 섭식을 다루지 않음). 최소한 **short channel(성인 8.4 mm)과 심박·혈압·호흡(가능하면 PETCO₂) 동시 기록**을 설계에 넣어야 한다.
> - **O₂Hb와 HHb가 함께 오르거나 함께 내리면 전신 혼입을 의심**하라는 판정 규칙은 바로 쓸 수 있다. 다만 원문은 "O₂Hb↑·HHb↓라는 전형적 패턴이 보여도 혼입이 없다는 근거는 아니다"라고 못 박는다.
> - 압박이 센 optode 고정은 두피 혈액을 짜내지만, 통증이 자율신경을 자극해 오히려 혼입을 키울 수 있다. 장시간 식사 과제에서 캡 착용감을 신경 써야 하는 이유다.

# False positives and false negatives in functional near-infrared spectroscopy: issues, challenges, and the way forward

- **저널/연도**: Neurophotonics 3(3):031405 (2016년 7–9월호). 2015-12-16 접수, 2016-02-05 수락, 2016-03-09 온라인 게재(2016-03-15 정정). CC BY 3.0. 형식은 **Commentary(의견 논문)**.
- **저자·소속**: Ilias Tachtsidis(UCL Medical Physics and Biomedical Engineering), Felix Scholkmann(University Hospital Zurich, Biomedical Optics Research Laboratory, 교신).

## 한 줄 요약
fNIRS에서 측정한 혈역학 반응이 신경혈관 결합이 아니라 **과제에 따른 전신 생리 변화(뇌 안)나 뇌 밖 조직 혈류 변화**에서 올 때, 이를 뇌 활성으로 오인하면 **위양성**, 실제 뇌 활성을 가리면 **위음성**이라고 정의했다. 원인을 신호 6성분 모형과 생리 결합 강도 표로 정리하고, 실험 설계·장비·분석·다중모달 측정 네 갈래의 대응책을 제시했다.

## 핵심 내용

### 전제와 정의
- fNIRS는 fMRI처럼 **신경혈관 결합**으로 신경 활동을 추정한다. 신경 흥분 → 산화 대사 변화 → 혈관 확장으로 CBF·CBV가 대사 요구보다 과하게 늘어(functional hyperemia) **[O₂Hb]↑, [HHb]↓, [tHb] = [O₂Hb] + [HHb]↑**가 된다. 저자들은 논문들이 흔히 [O₂Hb]만 보고한다고 지적한다.
- 이 의견 논문은 장비가 [O₂Hb]·[HHb] 변화를 정확히 분해한다고 **가정**한다. 다만 파장 조합에 따라 한 chromophore의 실제 변화가 다른 chromophore의 가짜 변화로 나타나는 **crosstalk**가 생길 수 있어, 사용 파장을 보고하는 것이 좋은 관행이라고 덧붙인다.
- **위양성**: 검출된 혈역학 반응을 뇌 기능 활동으로 잘못 돌리는 오류. **위음성**: 뇌 기능 활동이 있는데 반응이 관찰되지 않는 오류. 원인은 (i) 과제 관련 전신 활동이 일으킨 **뇌 안 혈역학 변화**, (ii) **뇌 밖(extracerebral) 혈역학 변화**.
- 이 문제는 fMRI 등 모든 혈역학 기반 영상의 문제지만, 뇌 밖(표층) 구획에 민감하다는 점이 fNIRS 고유의 혼입 요인이다. 혼입의 크기는 프로토콜(수동 vs 능동 과제)과 개인(같은 스트레스에도 반응이 크게 다름)에 따라 달라진다.

### 신호의 6성분 (Fig. 1)
- 각 fNIRS 신호는 (i) 출처(cerebral vs extracerebral), (ii) 자극 관련성(evoked vs non-evoked), (iii) 생리적 원인(neuronal vs systemic)으로 분류된다. fNIRS가 원하는 것은 **neuronal/task-evoked/cerebral** 성분 하나뿐이고 **나머지 5성분은 모두 잠재적 혼입**이다(Scholkmann 등의 2014 리뷰를 따름).
- Fig. 1 설명: non-evoked/cerebral/neuronal과 non-evoked/cerebral/systemic 성분도 상당히 기여할 수 있지만, 과제 패러다임에서는 evoked 성분이 대체로 더 강하다.

### 과제가 일으키는 전신 변화 — 보고된 크기
다중모달 fNIRS 연구(전신 생리를 함께 잰 연구)에서 보고된 값을 원문이 모은 것이다(원문 PDF에서 변화 기호가 깨져 있어 부호는 추출된 그대로 옮김).
- **PaCO₂(PETCO₂로 추정)**: 말하기 최대 약 −9 mmHg, 암산 0.5–3 mmHg, 속말(inner speech) 약 −0.5 mmHg.
- **평균 동맥압(MAP)**: 팔 들기 약 6 mmHg, 시각 자극 약 2 mmHg, anagram 풀기 3–5 mmHg(다른 연구 6–7 mmHg), 고탄산혈증 약 4 mmHg, 저탄산혈증 약 4.5 mmHg(다른 연구 약 −10 mmHg), 저산소혈증 약 2 mmHg, 고산소혈증 약 2 mmHg.
- MAP = CO × SVR − CVP, CO = HR × SV이므로 과제에 따른 HR·SVR 변화도 MAP에 반영된다. 자율신경(ANS)은 CO·SVR, 특히 **두피 혈류(ScBF)**에 직접 영향을 준다.

### 결합 강도 표 (Table 1, 저자 의견)
- 혈류(BF)와 MAP·PaCO₂·ANS 사이 결합 강도를 구획(두피 ScBF vs 뇌 CBF)과 변화 속도(분 단위 slow vs 초 단위 fast)로 나눴다.
- 두피(ScBF): MAP–BF는 slow·fast 모두 **High**, PaCO₂–BF는 **미상/논쟁(*)**, ANS–BF **High**.
- 뇌(CBF): 본문 설명은 "결합은 대체로 모두 강하고, **느린 혈압 변화와 CBF 사이만 동적 뇌 자동조절(dynamic cerebral autoregulation)로 제한**된다"이다. 다만 자동조절의 효율과 CBF 전달함수 모양 자체도 최근 논쟁 중이라고 단서를 단다.

### 뇌 밖 조직이 문제인 이유
- 확산 반사광은 뇌뿐 아니라 뇌 밖 조직에서도 크게 감쇠한다. 확산 근사에 따르면 **침투 깊이 D는 source–detector 간격(SDS)의 절반보다 상당히 작다(D < 0.5 SDS)**.
- 뇌 밖 혈역학 변화가 fNIRS를 오염시킨다는 연구가 늘고 있고, 그 변화가 **공간적으로 이질적**이라는 보고도 있다(Kirilina 등 — [[kirilina-2012-the-physiological-origin-of]]).

### 대응책 네 갈래 (§4, 순서는 중요도와 무관)
1. **실험 설계**: 강한 전신 활성을 일으키는 과제와 추가 스트레스·불편을 피한다. 뇌 활성은 반드시 대조 조건·기저선과 비교해 평가하므로, 가짜 반응을 빼낼 **가장 좋은 기저선 조건**과 높은 대비를 설계한다.
2. **장비**:
   - **TD-fNIRS**는 측정된 시간 photon point-spread function으로 뇌층과 뇌 밖 층 변화를 구분할 수 있다.
   - CW·FD fNIRS에서는 **multidistance(MD)** 측정으로 SDS에 따른 광강도 감소 기울기를 계산해 뇌 민감도를 높인다(spatially resolved spectroscopy, self-calibrating method).
   - **short channel**을 추가해 뇌 밖 층 영향을 회귀로 뺀다. 최적 SDS는 **성인 8.4 mm, 만삭 영아 2.15 mm**(Brigadoi & Cooper 2015 인용). short channel의 수와 위치는 해부·생리 제약을 따라 정한다.
   - **optode 압박**: 세게 붙이면 두피 혈액을 짜내 뇌 밖 오염을 줄이지만, 불편·국소 통증이 **ANS를 활성화해 전신 혼입을 키울 수 있다**. 압박을 바꿔 가며 MD 측정과 결합해 뇌 밖 영향을 제거하는 방법(Baker 등)도 있다.
3. **분석**: 생리 신호를 추가 regressor로 넣은 **GLM**, [O₂Hb]와 [HHb]를 **같은 모형에 함께** 넣기, MD 측정과 결합한 **ICA**(전신 측정과 결합하면 유망), fNIRS와 전신 신호의 시간 의존성에서 regressor를 만드는 Kirilina 등의 잡음 제거, 전역/국소 성분 분리용 **PCA**. 과제 유발 전신 변화의 크기는 개인의 심리생리 상태에 크게 좌우되므로 **개인 수준 분석도 중요**하며, 개인 수준과 집단 수준 분석의 조합이 최적일 수 있다고 본다.
4. **다중모달 측정**: MAP, 호흡, PETCO₂, HR, 피부전도, ScBF를 함께 재서 (a) 과제 관련 전신 변화가 큰 **개인을 찾아 분석에서 제외**하고, (b) 기저선과 과제 조건의 전신 상태가 비슷한지 검증하며, (c) regressor나 독립 성분으로 써서 비신경 반응을 설명한다.

### 휴지기(resting-state) 연구에 대한 경고
- 휴지기에도 신경·비신경 혈역학 요인이 함께 있다. 환경 소음, 졸림 증가, optode 부착에 따른 불쾌감이 ANS를 바꿀 수 있다.
- fMRI 휴지기 연구도 "어느 정도 전신 변동과 연관된 혈관 해부를 반영할 수 있다"(Tong 등), "상당 부분이 상류 뇌 혈역학의 혈관 효과일 수 있다"(Zhu 등)는 문제를 제기했다. fNIRS는 ScBF 영향까지 받으므로, 저자들은 측정한 연결성을 **"vascular connectivity"** 또는 "뇌 안·밖 혈역학 기능 연결성의 합"처럼 부르자고 제안한다.

### 앞으로의 방향 (§5)
- **[O₂Hb]와 [HHb]의 시간 동역학과 둘의 관계를 모두 고려**한 뒤에 신경과학적 결론을 내야 한다. 둘을 함께 보고하면 해석이 나아진다. **둘 다 크게 오르거나 둘 다 크게 내리면 전신 혼입일 가능성이 높다.** 반대로 [O₂Hb]↑·[HHb]↓ 전형 패턴이 보인다고 전신 혼입이 없었다고 결론 낼 수는 없다.
- **[O₂Hb]가 [HHb]보다 전신·두피 과정에 더 강하게 오염**된다(Kirilina 2012 인용). 생리적 이유로 교감신경 섬유가 정맥(venule)보다 **세동맥(arteriole)**에 더 많이 분포한다는 점을 든다. 심박 진동도 [O₂Hb]에서 더 뚜렷하다. 그러나 [HHb]가 덜 오염된다고 해서 오염되지 않는다는 뜻은 아니다.
- 당시 대부분 연구는 **SDS 3 cm 고정의 CW-fNIRS**였다. 이 경우 ScBF 영향을 (i) short channel 추가 후 short-channel regression, (ii) **전체 채널 평균 신호**를 표층 regressor로 사용, (iii) 둘의 조합으로 보정하라고 권고한다.
- 휴대형·저가 장비로 전신 생리 동시 측정이 쉬워졌으니, 이를 회귀와 강한 전신 반응자 식별에 쓰자고 한다. 제조사들도 MD probe와 short-channel regression 옵션을 내놓기 시작했다고 적었다.

### 한계와 성격, 내부 문제
- 실험 데이터가 없는 **의견(commentary) 논문**이다. Table 1은 저자 스스로 "문헌과 자기 경험에 기반한 의견"이라고 밝힌다.
- **Table 1과 본문의 불일치 가능성**: 본문은 "느린 혈압–CBF 결합만 약하다"고 하는데, PDF에서 추출한 표 레이아웃에는 뇌(CBF) 행에 "Low"가 하나 더 있어(위치상 ANS–CBF 또는 PaCO₂ slow로 읽힘) 본문 설명과 맞지 않을 수 있다. 추출 텍스트만으로는 어느 칸인지 확정할 수 없어, 표의 해당 칸은 원문 그림으로 확인해야 한다.
- 영아 short channel 최적 거리 **2.15 mm**(이 논문, 만삭 영아)는 [[yucel-2021-best-practices-for-fnirs]]의 **4–5 mm**(영아)와 다르다. 두 값의 출처·연령 정의가 다를 수 있으니 영아 연구 설계 시 원 연구(Brigadoi & Cooper 2015)를 확인할 것.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 이 논문은 hub의 "신호에 무엇이 섞이나" 축의 출발점이 되는 정의 논문.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — 같은 Scholkmann이 이 논문의 §4(iv) 다중모달 측정 제안을 SPA-fNIRS로 정식화한 후속 논문.
- [[kirilina-2012-the-physiological-origin-of]] — 이 논문이 "[O₂Hb]가 [HHb]보다 전신·두피 과정에 더 오염된다"는 근거로 인용한 원 연구.
- [[yucel-2021-best-practices-for-fnirs]] — 이 논문의 경고(long channel 단독 보고 금지, HbO·HbR 동시 보고, 생리 측정 결합)를 보고 체크리스트로 바꾼 합의 지침. 영아 short channel 거리 값이 다르다.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — §4(iii)의 "fNIRS와 전신 신호의 시간 의존성에서 regressor를 만드는" 방향을 GLM + temporally embedded CCA로 구현한 후속 방법.
- [[von-luehmann-2020-using-the-general-linear]] — short-separation regressor를 넣은 GLM. §5의 short-channel regression 권고를 구현한 사례.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 처리 선택에 따라 결과가 달라진다는 재현성 연구. 위양성/위음성 문제가 파이프라인 수준에서도 나타남을 보여 준다.
- [[concept-cue-reactivity]] — 음식 cue 반응은 자율신경 반응을 동반하므로 이 논문이 말한 "강한 전신 활성 과제"에 해당할 수 있다.
- [[concept-interoception]] — 심박·혈압·호흡 같은 전신 신호가 여기서는 혼입원이지만, 내수용 연구에서는 측정 대상이기도 하다.
- [[stute-2025-the-fnirs-glossary-project-a]] — 같은 저자(Tachtsidis, Scholkmann)가 참여한 용어집. 이 논문의 cross-talk 정의가 용어집 항목에 거의 그대로 들어갔다. 다만 용어집의 Channel 항목은 깊이를 "source–detector 거리의 약 절반"으로 표시해, 이 논문의 "D < 0.5 SDS"와 표현이 다르다.
- [[kawaguchi-2025-phantom-for-standardization-in-functional]] — 이 논문이 언급한 파장 선택·crosstalk 문제가 장비 간 신호 크기 차이로 나타남을 phantom으로 보여 준 표준화 논문.
- [[ward-2026-full-model-optimisation-of-the]] — HbO 단독 사용 논쟁의 근거로 이 논문을 인용했다(인용 번호를 030401로 잘못 적음). 가설에 맞춰 파이프라인을 최적화하는 방식은 이 논문이 경고한 위양성 위험과 긴장 관계에 있다.
- [[jiang-2012-neural-synchronization-during-face-to-face]] — 두 사람이 번갈아 말하는 대화 조건 hyperscanning을 HbO만·short channel 없이 분석. 말하기에 따른 PaCO₂ 변화가 뇌간 coherence로 섞일 수 있는 사례.
