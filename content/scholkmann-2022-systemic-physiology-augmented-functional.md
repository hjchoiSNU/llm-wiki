---
title: "Systemic physiology augmented functional near-infrared spectroscopy: a powerful approach to study the embodied human brain (Scholkmann 2022)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2022 Neurophotonics. Systemic physiology augmented functional near-infrared spectroscopy- a powerful approach to study the embodied human brain.pdf"
authors: [Felix Scholkmann, Ilias Tachtsidis, Martin Wolf, Ursula Wolf]
year: 2022
journal: "Neurophotonics 9(3):030801 (2022-07-11, Outlook). DOI: 10.1117/1.NPh.9.3.030801"
---

> [!takeaway] 연구 방향 관점의 핵심
> [[concept-fnirs|fNIRS]]로 인간 섭식·음식 cue·[[concept-digital-therapeutics|DTx]]·비침습 자극 효과를 잴 때, 머리에서 잰 HbO/HbR 변화는 **뇌 활동(NVC) 하나가 아니라 여섯 성분의 합**이고 그중 전신 생리(PaCO2·혈압·자율신경)만으로도 **전형적인 "활성화" 모양을 그대로 만들 수 있다**(false positive) — 반대로 뇌 반응을 지워버릴 수도 있다(false negative). 그래서 저자들은 fNIRS와 함께 **최소 HR, RR, MAP(연속 비침습 혈압), PETCO2(capnograph), SpO2, SC(피부전도)** 를 재라고 권한다(SPA-fNIRS). 이유는 둘: (1) 혼입 제거(GLM regressor 등), (2) **뇌–몸 상호작용 자체를 연구**(neurosystemic functional connectivity). 원문은 위장 활동–뇌 alpha 리듬 결합, heartbeat-evoked response, neurovisceral integration을 "전신 생리가 뇌 활동을 직접 조절한다"는 근거로 든다.
> 시사점(원문에 없는 연결): 음식 cue·식사·[[concept-glp-1|GLP-1]] 계열 약물·[[concept-vagus-nerve-stimulation|VNS]]처럼 **자율신경·호흡·혈압을 함께 움직이는 조작**에서는 SPA-fNIRS가 필수에 가깝고, 동시에 같은 데이터가 [[concept-interoception|interoception]] 측정치(뇌–몸 결합)로 쓰일 수 있다.

# Systemic physiology augmented functional near-infrared spectroscopy: a powerful approach to study the embodied human brain

- **저널/연도**: Neurophotonics 9(3):030801, 2022 (Outlook 논문; 접수 2022-02-15, 게재 2022-07-11). CC BY 4.0.
- **소속**: University of Bern (Institute of Complementary and Integrative Medicine) · University Hospital Zurich (Biomedical Optics Research Laboratory, Neonatology) · UCL (Biomedical Optics Research Laboratory). 교신 Felix Scholkmann.
- **이해상충(원문 공개)**: MW는 OxyPrem AG 공동창업·이사회 의장, FS는 NIRx·Kernel 자문, IT는 Metabolight Ltd. 창업·Kernel 자문.

## 한 줄 요약
fNIRS 신호에는 신경혈관 결합(NVC) 외에 전신 생리·혈관·근육 성분이 섞여 있고, 현대적 이해로는 cerebral autoregulation(CA)과 cerebrovascular reactivity(CVR)가 이를 충분히 막아주지 못하므로, **fNIRS와 전신 생리 신호를 동시에 재는 SPA-fNIRS**를 써서 (i) 혼입을 걷어내 오해석을 줄이고 (ii) "체화된 뇌(embodied brain)"의 뇌–몸 상호작용을 직접 연구하자는 관점 논문.

## 핵심 내용

### 배경 1 — fNIRS 신호의 여섯 성분 (Fig. 2)
- 1차 근사로 세 성분: (i) **뇌 구획의 신경 유발 변화**(관심 성분), (ii) 뇌 구획의 전신 유발 변화, (iii) 뇌외(extracerebral) 구획의 전신 유발 변화.
- 추가 세 성분: (iv) 뇌 구획의 혈관 유발 변화, (v) 뇌외 구획의 혈관 유발 변화 — 둘 다 **vasomotion**(혈관벽 긴장의 자발적 요동), (vi) 뇌외 구획의 **근육 유발 변화**(측두근 활동).
- 이 구성은 과제 유발 반응과 resting-state 자발 변동 모두에 해당한다. 각 성분의 비중은 일반화할 수 없고 패러다임·측정 위치·SDS 등 측정 구현·개인 생리와 해부에 따라 달라진다 → **추가 생리 측정으로 어떤 성분이 얼마나 있는지 평가해야 한다**.
- **뇌외 성분은 short SDS(short-channel)로 잡을 수 있지만, 전신 성분은 별도 방법으로 재야 한다**(Fig. 2 설명).
- 비신경 전신 성분의 주 요인: **심폐계(심장 활동·호흡), PaCO2, 자율신경계(ANS) 상태**.
- 두 가지 위험: 뇌 활동이 없는데 활성화처럼 보이는 **false positive**, 실제 반응을 가리는 **false negative**. 예: 과제 중 PaCO2 상승은 [O2Hb] 큰 증가 + [HHb] 약간 감소라는 **정상 혈역학 반응을 흉내 낸다**.
- 저자들의 계산 생리 모델(기저 MAP 100 mmHg, PaCO2 40 mmHg 가정; Fig. 3): 전신 변화만으로 NVC 패턴 재현(false positive), 뇌 활동과 전신 변화가 상쇄돼 신호가 변하지 않음(false negative). fNIRS–전신 신호 관계는 **강하게 비선형** — 예: [O2Hb]와 MAP은 약 50–70 mmHg에서 양의 관계, 약 75–125 mmHg에서 음의 관계, 약 125 mmHg 이상에서 다시 양의 관계. 기저 PaCO2·MAP이 달라지면 결과도 달라진다.
- 이것이 오래 무시된 이유로 저자들은 "전신 변화는 머리에서 감쇠된다"는 통념과 **CBF가 일정하게 유지된다는 과단순화된 시각**을 든다(개인적 대화에서 얻은 경험이라고 명시).

### 배경 2 — cerebral autoregulation(CA)의 현대적 이해 (Fig. 4)
- 고전적 Lassen 모형: MAP 50–150 mmHg 넓은 범위에서 CBF 일정. 현대적 이해: (i) Lassen의 결론은 **잘못된 분석·해석에서 나온 artefact에 가깝고**, (ii) 안정 plateau는 **훨씬 좁고** 개인차가 크며, MAP의 급격한 transient는 CA로 거의 감쇠되지 않는다. static CA와 dynamic CA(주파수 의존)를 구분해야 한다.
- plateau의 유무·범위는 분석 방식에 따라 다르다 — 메타분석에서 심혈관 약물로 MAP을 바꾼 연구를 포함하면 pressure-passive 관계, 제외하면 좁은 plateau.
- CA는 NVC·CVR·기저 생리(PETCO2)의 영향을 받고, 정맥 쪽도 CA를 수행한다는 증거가 쌓인다. dynamic CA는 **비대칭**(혈압 상승 때 더 약함)인데 흔한 CA 측정법은 대칭을 가정한다.
- 지역차: gray matter가 white matter보다 MAP 변화에 따른 CBF 하락이 크고 회복이 느리며, prefrontal·occipital에서 차이가 있는 경향(통계적으로 유의하지 않음). 심폐 활동 변화는 뇌 혈역학에 전반적 영향을 주되 **frontal·occipital lobe에서 더 강하다**.
- 결론: CBF와 [O2Hb]·[HHb]·[tHb]는 생각보다 MAP에 독립적이지 않다.

### 배경 3 — cerebrovascular reactivity(CVR)와 PaCO2 (Fig. 5)
- CVR 강도는 **나이, 기저 resting PaCO2, 개인, 성별**에 따라 다르다. 개인의 기저 PETCO2가 CVR과 과제 유발 반응 크기를 결정한다(fMRI 예: 개인 resting PETCO2 대신 40 mmHg isocapnic 기저에서 스캔하면 CVR과 finger-tapping 반응 진폭이 감소).
- 지역차: 한 연구에서 CVR은 parietal > temporal > frontal > occipital, 노화는 특히 temporal CVR을 낮춤. 개인 간 CVR 지도도 다르다.
- **PaCO2는 단순하고 쉬운 과제 중에도 자주 변한다** → false positive/negative 위험.

### 배경 4 — 전신 생리는 혼입일 뿐 아니라 NVC와 뇌 활동 자체를 조절한다
**NVC 조절**
- Hypercapnia → 혈관 확장 → 확장 여력 감소 → **NVC 감쇠**. Hypocapnia → 혈관 수축 → NVC 간섭.
- Resting-state functional connectivity도 PaCO2에 따라 달라진다: **hypocapnia에서 연결성 최고, hypercapnia에서 최저**. resting 혈역학은 자발적 PaCO2 변동과 동기해 요동한다.
- 질환에 따른 NVC 변화(대개 감소): 제2형 당뇨, 고혈압, 만성 편두통, Alzheimer병, 뇌혈관 폐색 질환, 심방세동. 다발성 경화증에서는 연구에 따라 증가·감소. 공통 요인으로 vascular oxidative stress가 제시된다.
- **심폐 체력(cardiorespiratory fitness)** 도 NVC와 혈역학 반응 진폭에 영향.

**뇌 활동(전기 활동) 직접 조절**
- 유도된 hypercapnia → 뇌 oscillation power 감소, 뇌 산소대사율(CMRO2) 감소. 아주 경미한 hypercapnia에서도 alpha·beta·gamma power 감소, 정상 호흡 중 작은 자발적 PaCO2 변동도 oscillatory power에 유의한 영향.
- 과제 중 비자발적 호흡 변화(빈도·깊이), tidal volume·호흡 위상도 뇌 활동에 직접 영향. respiration-entrained brain rhythm은 "often overlooked"라고 원문은 인용한다.
- **심장**: heartbeat-evoked response가 특정 피질 영역("heartbeat-induced network")을 증가시키고, 기분·체성감각 지각·의식적 지각과 연결된다.
- **위(stomach)**: 자발적 alpha 리듬 요동이 **위 활동과 phase-amplitude coupling**을 보이고, 위–뇌 상호작용에 연관된 특정 resting-state network가 있다(원문 refs 76, 77).
- Thayer의 **neurovisceral integration model** — 심장 활동이 중추–말초 신경계 관계에서 중요한 역할.
- 저자 그룹 결과: 실험 전 resting 기저 혈압이 빨강·파랑 빛 노출 간 visual cortex 혈역학 차이의 개인차와 상관.
- 결론: **embodied cognitive neuroscience** — respiration–brain, heart–brain 같은 양방향 모듈 상호작용을 포함해야 전체 그림이 보인다.

### SPA-fNIRS의 등장과 정의
- 2013년 Bern·Zurich 그룹이 호흡 변화가 예상되는 fNIRS 연구에서 PaCO2가 큰 역할을 할 수 있음을 인식 → **경미한 자극도 예상 밖으로 PaCO2를 바꿈**을 확인 → 허리 반복 기계적 통증 자극에서 자극 유발 **PaCO2 하락**이 머리 fNIRS 신호를 간섭함을 관찰 → fNIRS와 전신 생리를 동시에 재는 셋업 개발, **2017년 "SPA-fNIRS"라는 용어 도입**.
- 정의(Q&A): fNIRS 신경영상 데이터를 전신 생리 데이터와 **함께 측정·분석**하는 방법.
- **두 가지 근거**: (i) 머리 fNIRS 신호의 더 완전한 해석 — 전신 신호를 regressor로 써서 혼입을 빼고 오해석 최소화, (ii) **체화된 뇌 연구** — 뇌를 몸 전체의 생리 상태와 연결해 그 상호작용을 새롭게 이해.

### 무엇을 재야 하나 — 권장 전신 생리 신호
| 신호 | 원문 권고·이유 |
|---|---|
| **PETCO2** (PaCO2 대리, capnograph) | MAP과 함께 **CBF에 직접 영향** → 최우선급. 말하기 등 **호흡을 바꾸는 과제면 필수**. 호흡수로 PaCO2 변화 크기를 추정할 수 없으므로 둘 다 잴 것 |
| **MAP** (연속 비침습 혈압) | CBF에 직접 영향. 연속·비침습 혈압계 포함 권고 |
| **HR** (ECG) | 가장 쉽고 전신 상태 정보 제공. 스트레스 유발 과제에서 권장 |
| **RR** (호흡수, ECG 등) | 가장 쉬운 측정 중 하나 |
| **SpO2** (pulse oximeter) | 건강인에서는 덜 중요할 수 있으나 쉽다 |
| **SC** (피부전도) | ANS 상태의 직접 지표. 스트레스 과제에서 권장. **좌·우 손 동시 측정** 2대 권장(체온도 측정) |
| 추가 후보 | 말초(손가락·귀·발가락) **PPG**, 말초 NIRS/StO2, HRV, Mayer wave power, pulse pressure, perfusion index, 피부 온도, scalp blood flow |
- 원칙: **과제·자극에 맞춰 선택**. 단 경미한 자극도 예상 밖 생리 변화(특히 PaCO2)를 일으키므로 포함하는 쪽이 안전하다. 모두 비침습이라 피험자 부담이 적다.
- 장비 예(Fig. 6): 환자 모니터(capnograph·ECG·pulse oximeter 통합), 연속 비침습 혈압계, 손목형 SC 밴드, fNIRS 장비에 붙는 전신 생리 모듈. 웨어러블 버전이 있어 **자유롭게 움직이는 피험자에서도 가능**, 아동·신생아는 사지에 PPG/StO2 센서 부착. 모든 장비는 인증·동기화·기록 가능해야 한다.
- 말초 PPG가 여러 심폐·ANS 지표의 대리로 쓰일 수 있는지, short-channel에서 전신 정보를 뽑을 수 있는지는 **연구 중**.

### SPA-fNIRS 실측 예
- **시각 자극(20 s light on/off, 10 min; Fig. 7)**: VC에 특징적 혈역학 반응과 함께 **모든 전신 신호에도 자극 유발 변화**. PFC [O2Hb]의 장기 추세가 PETCO2(**r = 0.711**, 95% CI [0.679, 0.741], p < 0.001), MAP(**r = 0.520**, 95% CI [0.473, 0.564], p < 0.001)과 상관, 고주파 pulse pressure와는 음의 상관(**r = −0.305**, 95% CI [−0.369, −0.248], p < 0.01). 상관의 크기·부호는 주파수·신호마다 다르다. (미발표 자체 데이터)
- 같은 계열 연구: 전신 생리 반응의 **개인차가 특히 컸고**, fNIRS 시간 경과가 **HRV·Mayer wave power와 상관** → 심장계·ANS가 자극에 의해 조절됨. fNIRS 변동의 상당 부분이 전신 생리에서 왔고, 전신 신호를 재지 않았다면 NVC로만 오해석했을 것. 후속 연구에서 **단일 피험자 분석**으로 장기 시각 자극의 혈역학 반응 모양을 여러 그룹으로 분류했고 각 그룹이 특정 전신 생리 변화와 연관.
- **장기 청색광 노출 하 verbal fluency task(Fig. 8a)**: PFC·VC의 [O2Hb]·StO2·[tHb] 증가가 MAP·HR·SpO2·SC 증가와 동반. 남성에서 **PETCO2 큰 하락**, PFC [O2Hb] 요동이 PETCO2·RR과 유사.
- **continuous performance task(Fig. 8b, [[kirilina-2012-the-physiological-origin-of|Kirilina 2012]] 데이터)**: 각 과제 epoch 시작마다 MAP·SC 강한 증가, scalp blood flow 변화.
- 타 그룹: 손가락·발가락 말초 NIRS 신호가 BOLD fMRI와 높게 상관하고 일부 resting-state network와 강하게 상관.

### 어떻게 분석하나 — 원문에 정리된 방법과 권고
- **표준 절차는 아직 없다**(2022 기준, "research … just started"). 지금까지 쓰인 방법:
  - 자극 유발 변화의 block average, block average 후 상관으로 **neurosystemic functional connectivity** 분석
  - 전신 신호를 **추가 regressor로 넣은 GLM**
  - wavelet coherence, 연속 wavelet 변환 위상 기반 coupling function, oblique subspace projection 분해
  - **GLM + regularized temporally embedded CCA(tCCA)** ([[von-luehmann-2020-improved-physiological-noise-regression|von Lühmann 2020]]): 신호 간 비순간적·비일정 결합을 고려하고 전신 생리 + short-channel 등 보조 신호를 최적 조합해 nuisance regressor를 만든다. 전신 혼입이 있고 CNR이 낮고 시행 수가 적을 때 반응 검출이 대체로 개선된다. 저자들은 "particular promising"이라고 평가.
- **다중공선성 경고**: 공변량끼리 상관하면 GLM이 불안정 → VIF 또는 weighted VIF로 진단, 상관 변수를 하나로 합치거나 Ridge·Lasso 사용. 설계행렬의 underfitting/overfitting은 **교차검증 Bayesian model selection**으로.
- **Physiological response function(PRF)**: 전신 신호를 그대로 넣지 말고 PRF와 convolution한 뒤 넣는 것이 중요할 수 있다. fMRI에는 PRF가 있으나 **SPA-fNIRS용 일반 PRF는 아직 발표되지 않았고**, PRF는 피험자마다 달라 **피험자·실험별 추정이 이상적**. 대안: 특정 주파수 대역의 시간 의존 wavelet coherence를 GLM regressor로(Kirilina 2013), 생리 모델링으로 일반 PRF 도출.
- **소프트웨어**: SPA-fNIRS 전용은 없음. Homer3, NIRS-SPM, NIRS Brain AnalyzIR toolbox에서 전신 신호를 GLM 추가 regressor로 쓸 수 있다.

### short-channel regression과의 관계
- short-channel 권장 SDS: **성인 ~0.8 cm, 만삭 영아 0.2 cm**, 대응 long-channel에서 **1.5 cm 이내**, 개수는 long-channel 수·위치에 맞춰 최적화. 뇌외 혈역학의 이질성도 고려. short-channel regression은 NVC 관련 변화 측정 능력과 **단일 피험자 수준 재현성**을 높인다.
- **Abdalmalak 2022 비교(Fig. 9)**: whole-head 몽타주(long-channel 121개, SDS 3 cm; short-channel 8개, SDS 0.8 cm)로 resting-state network 검출. short-channel과 전신 생리(HR·MAP·PETCO2)는 **둘 다 유용하고 필요**하며 "complementary information"을 제공. PCA 기반 regression도 group 수준에선 비슷한 네트워크를 냈으나 **단일 피험자에서는 차이가 더 뚜렷**. PCA는 넓은 머리 영역 커버가 필요하고 제거할 성분 수가 임의적(예: 공분산 80%). 다른 비교 분석에서도 short-channel 없는 PCA는 도움이 되지만 short-channel regression이 우월.
- 요약: **short-channel과 전신 신호는 공유 성분과 각자 고유 성분을 가진다** — whole-head GLM에서 둘을 함께 쓰면 생리 잡음 제거가 개선됨이 보고됐다.

### 지역차 — "지역 차이 = NVC"라는 가정은 틀릴 수 있다
- CVR·CA는 1차 근사로 전뇌에 적용되지만 지역차가 있고 특히 CVR에서 크다. fNIRS에서 자주 재는 **PFC는 PaCO2(CVR)·MAP(CA)·ANS 모두의 영향을 받는다**. 따라서 지역 간 차이를 모두 NVC로 돌리는 것은 "not quite correct".

### 저자 권고·전망
- 응용 확장 대상: **hyperscanning**("SPA-fNIRS hyperscanning" 용어 도입, body-to-body·body-to-brain·brain-to-brain 결합), 자연 환경, 아동, EEG 등과의 결합.
- 개발 과제: 모든 관련 생리 신호를 fNIRS와 함께 재는 **통합 장비**, SPA-fNIRS 신호처리 수학적 방법과 (가급적 오픈소스) 구현.
- 기대 효과: 생리 혼입 제거로 해석 가능성↑ → false positive/negative를 줄여 **기능 신경영상 재현성 위기 해결에 기여**([[yucel-2025-fnirs-reproducibility-varies-with|Yücel 2025]] 참조). **personalized neuroscience**(개인 특이 neurosystemic functional connectivity), fNIRS resting-state·task-positive network가 **"생리 네트워크"인지 진짜 NVC 신경 네트워크인지** 가리는 데 기여 가능.
- 표준이 될까: 저자들은 중요성이 커질 것으로 **기대**하지만, 실제 적용은 연구 설계·장비 가용성·분석 부담·실현 가능성에 달렸다고 유보한다.

### 한계 (원문이 인정한 것 포함)
- **Outlook(관점) 논문** — 새 체계적 실험이 아니라 저자 그룹의 기존 연구·미발표 데이터·계산 모델·문헌을 근거로 한 주장. 원문에 공개할 데이터·코드 없음.
- 어떤 패러다임·대상군(성인·아동·신생아)에 어떤 전신 변수를 재야 하는지, 최적 신호처리, SPA-fNIRS에서 추가로 뽑을 수 있는 정보는 **열린 질문**. 신생아·영아에서의 실현성과 부가가치 데이터도 아직 부족.
- 추가 센서가 실험을 방해하거나 움직임을 제약하거나 피부 접촉으로 불쾌감을 줄 수 있어, **필요성·실현성은 실험마다 개별 평가**해야 한다.
- 이해상충: 저자들이 fNIRS·광학 장비 회사와 관계(위 소속 항목).

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 본 논문은 "신호 = 여섯 성분의 합" 틀과 전신 생리 동시 측정(SPA-fNIRS) 권고를 제공한다.
- [[kirilina-2012-the-physiological-origin-of]] — 과제 유발 전신 artefact의 생리적 기원(두피 혈류·MAP·SC). 본 논문 Fig. 8b가 이 연구 데이터를 다시 그린 것.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — GLM + tCCA. 본 논문이 전신 신호 + short-channel을 nuisance regressor로 결합하는 가장 유망한 분석법으로 꼽은 방법.
- [[von-luehmann-2020-using-the-general-linear]] — GLM + short-separation 회귀와 "생리 성분이 분류 정확도를 부풀린다"는 경고. 본 논문은 short-channel만으로는 전신 성분을 다 잡지 못한다고 보완한다.
- [[yucel-2021-best-practices-for-fnirs]] — fNIRS 논문 보고 기준. short-channel·생리 잡음 처리 보고와 맞물린다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — 분석 파이프라인에 따른 재현성 차이. 본 논문은 SPA-fNIRS가 false positive/negative를 줄여 재현성 위기에 기여한다고 주장.
- [[concept-interoception]] — 원문이 든 heartbeat-evoked response, 위–뇌 phase-amplitude coupling, neurovisceral integration은 interoception 연구와 직접 겹친다. SPA-fNIRS 데이터는 뇌–몸 결합 측정으로 쓰일 수 있다(시사점).
- [[concept-digital-therapeutics]] — 웨어러블 전신 생리 센서와 휴대형 fNIRS의 결합은 실생활 DTx 효과 측정과 맞닿는다(시사점).
- [[concept-vagus-nerve-stimulation]] · [[concept-transcranial-electrical-stimulation]] — 자율신경·심폐계를 함께 움직일 수 있는 비침습 자극의 뇌 효과를 fNIRS로 읽을 때 SPA-fNIRS 측정이 필요해지는 경우(시사점; 원문은 tDCS–fNIRS 결합 사례만 언급).
- [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]] — 심박 대역 scalogram + CNN 신호 품질 판정(DL-QC). resting 자료로만 검증.
- [[tachtsidis-2016-false-positives-and-false]] — 위양성·위음성 정의와 대응 4가지. O₂Hb·HHb가 같은 방향이면 전신 혼입 의심.
- [[luke-2025-nirs-bids-brain-imaging-data]] — NIRS-BIDS 데이터 저장·공유 표준(BIDS v1.8.0, SNIRF). 채널 = 파장 하나 정의는 다른 문헌과 다름.
- [[vidal-rosas-2023-wearable-high-density-fnirs-and]] — 착용형·고밀도 fNIRS/DOT perspective. HD 정의, 머리카락·모낭에 의한 오산.
- [[zhou-2026-addressing-arbitrary-choices-of-frequency]] — hyperscanning 주파수 대역 선택 문제. 찾은 대역이 심박·RSA·Mayer wave와 겹침.
- [[hakim-2023-quantification-of-inter-brain-coupling]] — hyperscanning IBC 리뷰. 행동·전신 생리를 함께 기록해 뇌–뇌·몸–몸·뇌–몸 결합을 다변량으로 보라는 결론이 SPA-fNIRS 노선과 같다.
- [[scholkmann-2014-a-review-on-continuous-wave]] — 같은 제1저자의 2014 CW 리뷰. 신호 성분 6분류(SC1–SC6)와 '다변량 2형' 방법이 SPA-fNIRS의 출발점.
