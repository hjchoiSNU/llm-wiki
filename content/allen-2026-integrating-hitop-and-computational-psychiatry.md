---
title: "Integrating HiTOP and Computational Psychiatry for a New Era of Clinical Science"
type: paper
created: 2026-12-07
updated: 2026-12-14
source: "raw/HiTOP_CP_Manuscript_preprintv2.pdf"
authors: [Timothy A. Allen, Alison M. Schreiber, Scott D. Blain, Christina Carlisi, Colin G. DeYoung, Alex Fornito, Claire M. Gillan, Vina M. Goghari, Nathan T. Hall, Philipp Homan, Antonia N. Kaczkurkin, Roman Kotov, Robert F. Krueger, Robert D. Latzman, Aysenur Okan, Jennifer L. Tackett, Michael N. Hallquist, "HiTOP Neurobiological Foundations Workgroup"]
year: 2026
journal: preprint
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> 이 논문이 사용자 lab에 주는 것은 기전이 아니라 **측정 모델(measurement model)의 설계 규범**이다. 핵심 주장은 "진단 범주를 버리고 **위계적 차원(superspectrum → spectra → subfactors → syndromes → traits/symptoms)** 위에 계산모델 파라미터를 올려라"이며, 결정적 증거는 Gillan 2016·Brown 2021·Allen 2024 — **같은 데이터에서 차원 점수로는 효과가 보이고 진단 범주로는 사라지거나 뒤집힌다**는 재분석들이다. 사용자 lab에 곧바로 걸리는 지점: [[lee-2025-hijacked-brain-modern-obesity-cue|cue·habit·addiction·emotion·restraint 5 표현형]]은 지금 **이론적으로 나눈 축**이고 증상 공분산에서 유도된 것이 아니다. 이 논문의 규범을 적용하면 ① 증상 수준 문항으로 요인구조를 **실증 유도**하고 ② 환자/비환자를 가르지 말고 **전체 심각도 범위에서 dimensional sampling** 하고 ③ 계산 파라미터가 "그 차원과 상관한다"가 아니라 **"왜 그 차원의 하위요소들이 같이 움직이는지, 왜 옆 차원과 분리되는지를 설명한다"**까지 요구해야 한다. 역으로 가장 쓸모 있는 경고는 reliability 쪽이다 — 과제 기반 계산 파라미터는 집단 효과 극대화를 위해 **개인차 분산을 일부러 줄여놓은** 설계에서 나오고, "표본을 키우면 된다"는 해법이 아니다.
> ⚠️ **preprint(v2)이고 새 데이터가 없는 framework 제안서다.** HiTOP 컨소시엄 workgroup의 합의문이며, 본문의 "통합"은 거의 전부 **제안**이고, 인용된 증거는 타 연구의 재해석이다. **섭식병리(eating pathology)는 본문에 한 번도 등장하지 않는다** (아래 참조).

# Integrating HiTOP and Computational Psychiatry (Allen 2026)

> ⚠️ **연도 미확정.** 추출 텍스트에는 copyright line·"in press"·preprint DOI·투고일자 등 **연도를 명시하는 어떤 표기도 없다**. 참고문헌의 최신 연도는 **2025**(13건; 날짜 확인 가능한 최신은 Zhang et al. 2025 *JAMA Netw Open* 8(9):e2530008 = 2025년 9월, Cao et al. 2025 medRxiv = 2025-07-09 posted)이고 **2026년 인용은 0건**이다. 따라서 텍스트가 보증하는 것은 "**2025년 9월 이후**"뿐이며, 2026년 인용이 전무한 점만 보면 실제로는 **2025년 말** 원고일 가능성도 상당하다. 위키 규약상 연도를 특정할 수 없을 때의 기본값으로 **2026**을 파일명·frontmatter에 사용했다. 원 PDF에서 psyArXiv/OSF 게시일을 확인하면 정정 필요.

## 한 줄 요약
DSM-5 범주 진단의 실패에 대한 두 갈래 대응 — **HiTOP**(증상 공분산에서 실증 유도한 위계적 차원 분류체계)과 **computational psychiatry**(생성모델·기계학습) — 가 서로의 결함을 정확히 메운다고 주장하는 **framework 제안서**. HiTOP은 계산정신의학에 "**신뢰할 수 있는 표적(phenotype)**"을, 계산정신의학은 HiTOP에 "**왜 그 차원이 존재하는지에 대한 기전적 설명과 검증 수단**"을 제공한다는 상호보완 논증이다.

## 핵심 내용

### Background — 범주적 진단체계의 실패와 두 갈래 대응

- **DSM-5 비판 3축** (Cuthbert & Insel 2013; Kotov 2017; Ruggero 2019; Stephan & Mathys 2014): 증상이 실제로 어떻게 조직되는지 포착 실패, 생물학적 시스템과의 대응 불량, 임상적 타당도 제한.
- **범주의 경험적 붕괴**: 수백 편의 taxometric 연구 메타분석에서 증상은 연속적으로 분포하며, 진단 역치가 과학적으로 타당하다면 나타나야 할 "**zones of rarity**"(Kendell & Jablensky 2003)가 없다(Haslam 2012, 2020). 건강/병리 경계는 임의적이고(주요 장애의 핵심 증상이 무진단자에게도 흔함; 증상–결과 관계는 연속적 gradient — Ruscio 2019), 장애 간 경계도 흐려 공존질환율이 우연 수준을 크게 초과한다(Caspi 2020; Kessler 2005; Krueger & Markon 2006).
- **계산정신의학의 자기배반**: Montague 2012 등 초기 계산정신의학자들은 "증상·징후 대신 객관적 지표로" 임상 기술을 바꾸려 했다. 그러나 진단용 "biomarker"·"computational phenotype" 탐색은 **지금까지 거의 성과가 없었고**, 저자들은 그 이유를 정신질환이 본질적으로 **정서·행동적 고통의 자기보고와 사회적 well-being 통념으로 정의**되는 대상이기 때문이라고 본다(Maddux 2019). 그 결과 현대 계산 연구는 분류체계 개정을 포기하고, **결함이 알려진 기존 범주를 예측·설명하는 쪽으로 회귀**했다 — 이것이 이 논문이 지목하는 병목이다.

### HiTOP의 구조 (논문이 명시하는 수준 그대로)

**위계 수준** (Figure 1a; ⚠️ 그림 자체는 추출되지 않았고 캡션만 남음 — 아래 '한계' 참조):

| 수준 | 내용 |
|---|---|
| **superspectrum** | 최상위 **general factor of psychopathology**(일명 p factor) |
| **spectra** (6) | **internalizing, disinhibited externalizing, antagonistic externalizing, thought disorder, detachment**, 그리고 **잠정적(provisionally) somatoform** |
| **subfactors** | spectra의 하위 (예: internalizing의 **fear**·**distress** subfactor) |
| **syndromes** | 증후군 수준 |
| **traits / symptoms** | "eventually" — 개별 특질·증상 수준까지 (아직 완성 아님) |

- **상위 차원의 역할**: internalizing처럼 범주 체계가 아예 기술하지 못하거나 여러 진단으로 **쪼개져 흩어진** 주요 특징을 포착(Forbes, Neo, et al. 2024). **하위 차원**은 더 세밀한 표현형 기술 담당.
- **선행 정량모델 대비 HiTOP의 3가지 확장**:
  1. **포괄성** — 모든 징후·증상을 대표하려 함 (단 저자들 스스로 Michelini et al. 2024의 유보를 단다: "though, see Michelini et al., 2024").
  2. **증거량** — 원 구조에 **261편**이 기여. DSM 진단 기반 요인분석 메타분석(**참가자 12만 명 초과, 35편**)에서 HiTOP과 유사한 모델이 데이터에 잘 적합(Ringwald 2023). DSM-5 **증상 수준** 공분산을 bottom-up으로 모델링한 결과도 HiTOP spectra와 매우 유사해, spectra가 DSM 범주 안에 암묵적으로 "**baked in**"되어 있음을 시사(Forbes, Baillie, et al. 2024).
  3. **공식 분류체계 지향** — 임상 통합 튜토리얼·워크숍(Hopwood 2018; Su 2025), 표준화 측정도구 개발(Simms 2023), HiTOP 프로파일을 **청구코드로 변환하는 cross-walk**(Ruggero 2019), 임상가가 DSM보다 HiTOP을 더 호의적으로 평가(Balling 2023). 새 측정도구는 **하위척도가 90개 초과**.

**논문이 실제로 명시한 개별 배치** (이것만이 확인 가능한 범위):
- **compulsivity(강박) + intrusive thoughts** → **internalizing spectrum의 fear subfactor**에 적재. 같은 subfactor에 **physiological anxiety, panic, phobias**가 함께 있다(Figure 2).
- **anhedonia** → **detachment에 cross-load**. detachment는 extraversion과의 밀접한 관련을 통해 보상학습 변이와 연결(Blain 2021).
- **negative affect (dysphoria)** → **internalizing** 소속.
- **callousness, exploitativeness** → **antagonistic externalizing spectrum의 두 facet**.
- **disinhibition(impulsivity) + antagonism** → 상위에서 **externalizing**으로 lump, 하위에서 split (부분적으로 구별되는 기전을 인정).

> ⚠️ **섭식병리(eating pathology)의 HiTOP 내 위치는 이 논문에 없다.** 본문 전체에서 "eating"·"obesity"·"appetite"·"addiction"은 **한 번도 등장하지 않는다**. 참고문헌에만 Forbush 계열 2편이 있고 — Forbush et al. 2018 *Int J Eat Disord* "A new approach to eating-disorder classification: Using empirical methods to delineate diagnostic dimensions and inform care", Forbush et al. 2024 *Clin Psychol Sci* "Integrating 'Lumpers' versus 'Splitters' Perspectives: Toward a Hierarchical Dimensional Taxonomy of Eating Disorders from Clinician Ratings" — 본문에서는 오직 "**차원모델이 진단보다 임상 개선·치료반응·기능 결과 예측에서 우월하다**"는 주장의 괄호 인용(Cervin 2021; Conway 2021; Forbush 2018, 2024; E. A. Martin 2021)으로만 쓰인다. 즉 **이 논문은 섭식장애의 계층적 차원 분류가 별도로 진행되고 있다는 사실만 간접 확인해 주고, 섭식병리가 어느 spectrum/subfactor에 속하는지에 대해서는 아무 주장도 하지 않는다.** 위키에서 이 framework를 섭식 쪽으로 가져올 때 그 연결은 **사용자가 만드는 추론**이지 이 논문의 주장이 아님을 반드시 구분할 것. (섭식병리 차원화의 1차 출처는 위 Forbush 2편이며 위키에 아직 없음 → ingest 후보.)

### Computational psychiatry 쪽이 가져오는 것

저자들은 Bennett, Silverstein & Niv 2019의 "**two cultures**" 구분을 채택한다(Huys, Maia 2016; 더 세분한 구분은 Kind & Dayan 2024 참조).

**(1) Data-driven (기계학습)** — Figure 1b
- 목표: 다수의 feature로 결과 **예측 극대화** (Chekroud 2021). 전통적 가설검정과 달리 다출처·다변량 입력.
- **unsupervised** — 여기가 HiTOP과의 **수렴점**: 정량 정신병리학의 주력 도구인 **요인분석 자체가 비지도 잠재구조 추출 절차**다. 그 외 clustering, PCA, mixture modeling.
- **supervised** — 예: whole-brain fMRI beta → 진단/치료결과 라벨 학습. 비선형·상호작용 효과를 고차원 공간에서 포착하나, **데이터 생성과정을 추론하지 못해 설명력이 제한**된다(완화 시도: J. Chen 2023).
- **LLM** — self-supervised(토큰 마스킹·예측) 학습 모델을 EHR·임상노트 등 비정형 텍스트에 적용. **증거**: McCoy & Perlis 2024a,b에서 LLM이 임상노트에서 **RDoC 영역 점수**를 차원적으로 추출했고, 그 점수가 입원·재원기간을 예측. **제안**: 이를 HiTOP으로 확장하면 **기존 archival data에서 추가 수집 없이 HiTOP 차원을 유도**해 임상적 유용성을 검증할 수 있다.

**(2) Theory-driven (생성모델)** — Figure 1c
- 논문이 명시하는 모델 계열: **reinforcement learning**, **sequential sampling model**(대표적으로 **drift diffusion model**), **ideal Bayesian observer model**, **dynamic causal modeling (DCM)**. ("by no means exhaustive"라고 단서)
- 공통점은 모두 **generative** — 입력을 출력(행동 또는 신경활동)으로 사상하는 **잠재 상태와 동역학을 형식적으로 명시**(Hallquist 2024; Stephan 2015). 모델 구성요소/가정을 바꿔 시뮬레이션 행동의 변화를 관찰함으로써 경쟁 가설 검정. 이것이 "느슨한 언어적 가설"에 머무는 전통 심리학 이론과의 차이(Smaldino 2020).
- **작동 예시(논문이 수식으로 전개하는 유일한 모델: RL)** — [[concept-reward-prediction-error|prediction error]] → learning rule → choice rule 3요소:
  - `δ_t = r_t − Q_t(a_t)`
  - `Q_{t+1}(a_t) = Q_t(a_t) + α·δ_t` — **[[concept-dopamine-learning-rate|learning rate α]]**가 새 결과의 반영 폭 결정
  - `P(a) = exp(β·Q_t(a)) / Σ_{a'} exp(β·Q_t(a'))` — softmax, **inverse temperature β**가 가치 민감도(높으면 최적선택 일관, 낮으면 탐색적)
  - [[concept-anhedonia|Anhedonia]]를 예로 **경쟁 가설을 파라미터로 분해**: ① α↓ = 결과가 덜 반영됨(Chase 2010; Dombrovski 2010), ② **이득·손실 학습률 분리**로 보상 특이적 결손(Brown 2021; Mukherjee 2020), ③ **reward scaling 파라미터 ρ↓** = 학습은 온전하나 주관적 보상가치 저하(Huys 2013), ④ **β↓** = 학습이 아니라 **학습된 가치를 행동으로 번역하는 단계**의 문제(Pike & Robinson 2022).
  - **model inversion**(예측–관측 불일치 최소화로 파라미터 추정) → 행동 패턴(예: 역전학습) 또는 다른 수준 데이터(BOLD)에 대한 예측력으로 **모델 비교**.
  - **저자들의 솔직한 진단**: anhedonia 관련 경험적 결과는 **지금까지 일관되지 않으며**, 한 가지 이유는 본질적으로 차원적인 표현형을 **case-control 설계(우울증 vs 건강대조)**로 연구해 온 것이다. 필요한 것은 더 큰 표본, 더 정교한 모델, 그리고 **"most importantly, a stronger descriptive framework"**(Hallquist 2024).

### 통합이 해결한다고 주장하는 문제들

#### HiTOP → 계산정신의학: ① 표현형 정밀도

- **내비게이션 비유**: 위치 정보가 정확해도 **지도(도로 데이터)가 부정확하면** 경로가 비효율적이거나 막힌다. 타당하지 않은 분류체계는 가장 강력한 계산 기법의 효용도 제한한다.
- **핵심 논증 — 범주 설계는 해석 불가능한 효과를 만든다**: 어떤 계산 파라미터에서 군간 차이가 나왔을 때, 그것은 ① **전반적 심각도**(어떤 진단이든 대조군 대비 같은 차이를 보일 것 — Chapman & Chapman 1978의 *differential deficit*), ② 진단 전체가 아닌 **진단의 특정 한 가지 특징**, ③ 다른 장애에도 공존하는 **특정 증상 차원**(여러 진단을 표집하면 모두 같은 패턴을 보일) 중 무엇이든 될 수 있다. **군 기반 설계는 이 셋을 원리적으로 분리할 수 없다.** 이것이 외견상 다른 질환에서 같은 학습·인지 결손이 반복 관찰되는 이유이며, 실제로는 **장애를 횡단하는 단일 증상·특질 차원에 귀속되는 것이 더 적절**하다(Garbusow 2022; Gillan 2016; Smith 2021; Weigard & Sripada 2021).
- **증거 — Gillan 2016 (Figure 2)**: 이질적 표본에서 **9개 설문의 요인분석**으로 상위 **[[concept-compulsion|compulsivity]] 요인**을 유도했더니, RL 과제의 **goal-directed(model-based) control 결손 βMB**를 예측. 이 연관은 **compulsivity에 특이적**이어서, 기존 결과들이 "강박성이 여러 장애에 편재하는" 부수효과였음을 시사. 그리고 결정적으로 **OCD 진단 자체보다 compulsivity 차원에서 효과가 더 강했다**(Gillan 2020) — 더 신뢰할 수 있는 차원 표현형이 진단보다 큰 효과크기를 낸다는 주장과 일치. 후속 연구는 같은 **transdiagnostic compulsivity 차원**이 action–outcome 관계의 신경 표상 약화와 연결됨을 보여, 환경의 **내적 모델 손상**일 가능성을 제기(Dück 2024; Seow 2021). Figure 2는 βMB가 **EEG alpha power**와도 연결됨을 표시.
- **정량적 이득**: 연속 측정은 범주 진단보다 **통계적 검정력과 신뢰도**가 높다(Carcone 2015; MacCallum 2002; Markon 2011). **dimensional sampling**(전체 심각도 범위에서 표집, 이분화 금지)은 역치하 개인의 정보를 보존하고 모델 오지정 위험을 줄이며 일반화 가능성을 높인다(Conway & Brown 2018; Kotov 2018; Preacher 2005). Kotov 2022 리뷰: HiTOP 차원이 동시·전향적 validator(임상 상태, 기능, 서비스 이용, biomarker)에서 전통 진단보다 **약 3배의 분산을 설명**.
- **공존질환의 재프레이밍**: HiTOP은 증상 간 공유분산을 활용해 상위 구성개념을 드러내므로, **공존질환을 결함이 아니라 정보**로 다룬다.

#### HiTOP → 계산정신의학: ② 구성개념 타당화와 이론 구축 (이 논문의 가장 독창적인 요구)

- **CFM과의 관계**: "computational factor modeling"(Wise, Robinson & Gillan 2023)은 대규모 비선별 표본에서 탐색적 요인분석으로 transdiagnostic 차원을 얻고 계산모델로 후보 기전을 검정한다. 저자들은 **차원 유도 절차가 이상적으로는 HiTOP 연구와 동일**하며 두 진영이 **동일한 표집·측정 전략을 옹호**한다고 명시한다. 차이는 CFM이 **기저 신경인지 과정 연결**을 강조한다는 점뿐이다. (각주 2: 실제로는 증상 수준 데이터가 희박할 때 **HiTOP 연구가 차선인 진단 수준 지표에 의존해 온** 반면 CFM은 정의상 증상 수준 지표만 쓴다. 단 **양 진영 모두 증상 수준 > 진단 수준임을 분명히 한다.**)
- **HiTOP을 쓸 이유**: HiTOP은 더 넓고 실증 유도된 구조를 제공해, **어떤 차원이 특정 과정과 관련되고 어떤 차원은 관련되지 않는지에 대한 예측**을 가능하게 한다 → 더 강한 심리학 이론. 계산정신의학은 오래전부터 "**약한 이론의 증식**"(부정확한 예측, 모호한 구성개념)을 우려해 왔다(Grahek 2021; Guest & Martin 2021; Kent 2023; Millner 2020). 아이러니는 **많은 모델링 연구가 신경·인지 과정에는 수학적 엄밀성을 적용하면서 표현형 표적의 정의에는 같은 엄밀성을 적용하지 않는다**는 것이다.
- **HiTOP의 구성개념 = 예측된 증상 공분산 패턴**: 개별 연구에서 **factor loadings와 cross-loadings**로 표현되며, 이는 "증상들이 서로·외부변수와 **어떤 크기로** 관련되어야 하는가"에 대한 **명시적이고 반증 가능한 가설**이다. 연구자는 증상 수준 데이터를 모아 관측 공분산을 모델 예측과 비교해 검정할 수 있다.
- **★ 핵심 제안 (측정모델 규범)**: 구성개념 타당화 틀에서 **증상 차원 간의 위계적 관계 자체가 계산모델이 설명해야 할 핵심 현상**이다. 따라서 계산정신의학자의 과제는 "후보 신경·인지 과정을 모델의 한 차원에 연결하는 것"에 그치지 않고, **그 과정이 (ㄱ) 왜 그 차원의 구성요소들이 공변하는지(예: internalizing의 subfactor들이 왜 상관하는지)와 (ㄴ) 왜 그 차원이 같은 수준의 다른 구성개념과 구별되는지(예: internalizing이 왜 externalizing과 다른지)를 설명함**을 입증하는 것이다(Allen 2020, 2022; DeYoung & Krueger 2020). HiTOP의 위계는 가설 검정 시 **"lumping"과 "splitting"을 함께 쓰는 접근**을 허용하므로 이에 적합하다(DeYoung, Blain, et al. 2024).
- **그 규범이 실제로 드러내는 공백 (Gillan 2016 재검토)**: compulsivity와 intrusive thoughts는 **fear subfactor**에 physiological anxiety·panic·phobias와 함께 적재되는데, 원 연구는 **이 추가 증상들을 측정하지 않았다**. 따라서 goal-directed control 결손이 compulsivity·intrusive thoughts에 특이적인지, **fear subfactor 전체에 해당하는지는 미해결**이다(다만 Gillan 2021 참조). 구성개념 포괄성(construct coverage), 수렴·판별 타당도의 문제는 **넓고 명시적인 정신병리 구조 모델 위에서야 비로소 보인다**는 것이 논증.
- **구조적 구분이 인지 과정으로 사상된 사례**: Wise & Dolan 2020이 위협/안전 학습 RL 모델로 불안 개인차를 검토 → 1차 분석에서 불안은 **더 나은 안전학습**과 **안전가능성 추정치 상승**과 연관. 이어 불안척도의 요인분석에서 **somatic anxiety**(HiTOP **fear** subfactor 유사)와 **cognitive anxiety**(HiTOP **distress** subfactor 유사) 2개 하위요인이 나왔고, somatic은 광의 불안과 같은 패턴(안전학습↑·안전가능성↑), **cognitive는 위협학습 강화·불확실성 추정 강화**라는 **반대 방향** 패턴을 보였다. Gillan 2016의 compulsivity·intrusive thoughts 요인도 더 나은 안전학습·강한 안전지각과 연관되어, **compulsivity와 somatic anxiety가 모두 상위 fear 차원의 일부**라는 해석과 일치. → **HiTOP의 구조적 구분이 혐오학습의 구별되는 인지과정에 직접 사상된 사례.**

#### HiTOP → 계산정신의학: ③ 신경생물학과의 정합성

- **유전**: 정신병리 유전부하는 인구 전체에 **연속 분포**하며, 동일 유전요인이 경증과 중증 모두에 작용하고 진단 범주를 폭넓게 횡단한다(J. Martin 2018; Smoller 2019). 많은 변이가 **pleiotropic**이어서 상위 차원과 부합하는 방식으로 transdiagnostic 위험을 부여(Lee 2021). 행동유전·분자유전 모두 **superspectrum–spectra–subfactors를 닮은 위계적 유전구조**로 수렴(Kotov 2020; Krueger 2021; Waldman 2020; Waszczuk 2020; Watson 2022; Williams 2024).
- **영상**: 구조·기능 변화가 진단 경계를 횡단하고 장애 특이 효과는 드물다(Brandl 2022; Elliott 2018; Goodkind 2015; McTeague 2017, 2020; Repple 2023; Romer 2021 등). 특정 진단 범주의 **견고한 신경해부학적 표현형 탐색은 수십 년간 성과가 없었다**(Cao 2025). 여러 상위 HiTOP 차원은 **인구 기준(population-based reference) 대비 개인별 편차**(규준적 모델링)와 연결되며, 이는 생물학적 과정이 연속적으로 변한다는 관점과 부합(Kist 2025; Marquand 2019; Parkes 2021; Segal 2023).
- **head-to-head 비교**: 같은 표본에서 둘을 모두 측정한 **3편의 연구에서 HiTOP 차원이 진단보다 신경 변수의 더 좋은 예측자**였다(Kircanski 2018; E. A. Martin 2021; Reininghaus 2019). 메타분석: **amygdala–anterior cingulate 회로 교란이 internalizing 전반에 존재**(Marusak 2016). 전기생리: performance monitoring ERP 변이가 개별 장애보다 **상위 차원과 더 밀접**(Lutz 2021; Pasion 2023; Perkins 2024; Trayvick 2025).
- **비교신경과학 — 사용자 관점에서 중요한 대목**: 동물모델은 전형적으로 **진단 기준이 아니라 개별 증상·특징을 대표**하며 공식 진단 기준과의 정합성이 낮다(Hyman 2007; Nestler & Hyman 2010). 반면 성격·정신병리 **차원**은 종간 보존된 신경계에 뿌리를 두므로(Latzman 2018, 2015a, 2015b), 동물–인간 연구의 **번역적 가교**가 될 수 있다. 구체 사례로 Depue 계열 연구(Depue 1994; Depue & Collins 1999; Depue & Lenzenweger 2015)가 **mesolimbic [[concept-dopamine-reward-system|도파민]]이 접근행동과 incentive motivation을 조절**한다는 설치류·비인간영장류 결과에서 trait extraversion 모델을 세웠고, 이것이 **detachment와 anhedonia** 이해를 형성했다. 유사하게 피질하 방어회로 동물연구가 **amygdala–prefrontal 회로**를 규명해 internalizing과 그 **fear·distress** subfactor의 생물학적 기초에 통찰을 제공(Gray & McNaughton 2000; Panksepp 2004, 2011; Shackman 2016).

#### 계산정신의학 → HiTOP: 세 가지 기능

HiTOP은 **무이론적(atheoretical) 기술 분류체계**이고(단 이론적 가정이 없는 것은 아님 — DeYoung 2022), 선행 연구 대부분이 구조적 속성(차원의 수와 성격)을 밝히는 **요인분석적 작업**이었다. DSM의 실질적 대안이 되려면 **구조적 구분이 정신병리의 원천(생물학·유전)에 대한 설명력과 임상 결과 예측력으로 이어짐을 입증**해야 한다(Blashfield & Draguns 1976; Forbes, Ringwald, et al. 2024). 계산적 접근은 ① 차원의 기저 신경인지 과정 규명·형식화, ② 생물·인지 데이터로 **HiTOP 구조 자체를 타당화·제약**, ③ 임상적 유용성 증대에 쓰인다.

**(i) 신경인지 과정 규명 — 왜 상관만으로는 안 되는가**
- 전통 인지과학은 과제 수행지표(정확도·오경보·반응시간)를 증상 개인차에 연결했으나, **이 지표들은 해석이 어렵고 기저 인지과정을 간접적으로만 비춘다**(Miyake 2000). 신경과학 연구는 증상·특질을 신경 상관물에 직접 연결했으나 **그 상관물이 어떤 인지연산을 지지하는지는 거의 명시하지 않는다**. 과정 수준 설명 없이는 **비특이적 결과의 증식**만 남는다 — 많은 특질이 같은 신경 상관물에, 서로 다른 상관물이 같은 특질에 연결됨(Allen 2020; Yarkoni 2015). 저자들의 비유: **"관현악단이 음악을 만드는 방식을 각 악기의 물리적 속성만 분석해 설명하려는 것"**(Krakauer 2017; Marr 1982).
- **모범 사례 — EEA (efficiency of evidence accumulation)**: 실행기능 결손은 장애 전반에 문서화되어 있으나 전통 과제 지표는 응집성이 낮고 진단 특이성이 떨어진다. Weigard & Sripada 2021은 **drift diffusion model**로 광의의 실행기능 이상이 **잡음 환경에서 목표 관련 정보를 얼마나 효율적으로 모으는가**라는 단일 모델 기반 과정(EEA)의 결손임을 보였다. EEA는 **과제 간 신뢰도가 강하고, 시간적 안정성이 합리적이며, 전통 수행지표보다 응집적**이다(Tomlinson 2025; Weigard, Clark, et al. 2021). 또한 ADHD·양극성장애·조현병에 걸쳐 감소(Sripada & Weigard 2021), 기저 신경망의 기능적 동역학에 반영(Weigard 2024), **차원적 externalizing 평가와 밀접**(Hall 2021; Tomlinson 2025), 전향적 결과와 연관(Weigard, Brislin, et al. 2021). → **"계산 파라미터가 설문 지표보다 심리측정학적으로 더 나을 수 있다"는 이 논문 유일의 구체적 성공 사례.**
- **수준 연결 사례 — policy learning**: 고전 RL은 과거에 보상이 있었을 때만 협력해야 한다고 본다. 그러나 이웃에게 선물을 안 줬는데 상대도 안 줬으면 **안도**(보상 없이도 예상 외 긍정), 상대가 줬으면 **당혹**이 온다 — 보상이 아니라 **사회적 예측의 정확도**가 좌우한다(Figure 3a). Vanyukov 2019는 사람이 행동의 보상가치가 아니라 **대인 policy(상대에 대한 접근방식)의 가치를 추적**한다고 형식화했고, 다회차 2인 trust game에서 **policy-learning 모델이 전통 RL을 능가**했으며, 참가자가 상대 행동을 **(협력이든 비협력이든) 올바르게 예측했을 때 striatum 활동이 증가**해 "뇌가 긍정적 결과를 선호하는 것이 아니라 사회적 예측 정확도를 추적한다"는 수렴 증거를 제공(Figure 3b).
- **정상 과정 → 병리 (Allen 2024, PNAS)**: antagonistic externalizing의 두 facet인 **callousness와 exploitativeness**가 policy learning과 반대로 관계했다 — 성격병리가 풍부한 표본에서 **callousness는 default network의 policy-learning 신호 부호화 약화**, **exploitativeness는 그 반대**(Figure 3c). 이는 callousness가 타인의 마음·행동을 추론하는 능력(mentalization) 결손과, exploitativeness가 그 반대 패턴과 연관된다는 선행 연구와 정합(Allen 2017; Blain 2025). **결정적 대비**: 같은 데이터를 전통적 case-control로 분석하면 **BPD 진단군은 policy learning 신호 약화만 보여 callousness 결과만 재현**됐다 — BPD 참가자가 두 특질 모두에서 대조군보다 유의하게 높았음에도. 즉 **진단의 이질성이 exploitativeness의 양(+) 방향 연관을 상쇄**해 버렸고, 이는 표현형 부정확성이 **잘못된 추론**으로 이어짐을 보여준다.

**(ii) HiTOP 구조의 타당화·제약**
- **출발점의 한계**: HiTOP과 DSM-5 모두 **자기보고·면담 지표에만 의존**하며(Wittchen & Beesdo-Baum 2018), 이는 체계적 편향에 취약하고(Pavlova & Uher 2020) **자연언어에 과도하게 의존하는 기술**이다. 따라서 핵심 질문은 "**모델에 대한 지지가 다른 분석 수준에서도 발견되는가, 그리고 하위 수준이 언젠가 모델 자체를 수정·정보화할 수 있는가**"이다.
- **일반요인 지지**: 구조·기능 네트워크 연결성 저하가 장애 전반에 공통(Elliott 2018; Kebets 2019; Repple 2023).
- **spectra/subfactor 지지**: Xia 2018 — 데이터 주도로 **distress, fear, thought disorder, externalizing 4개 뇌 기반 차원**을 도출, HiTOP 영역과 유사하며 discovery/hold-out 표본에서 재현. Royer 2024 — 부모보고 증상 + 다중모드 영상의 공분산을 포착하는 **3개 잠재성분**(영상 특징과 공분산이 가장 큰 일반요인 + 더 좁은 internalizing/externalizing + 신경발달 성분, 각각 고유 신경 signature). Qu 2025 — 대규모·다양 아동 표본에서 **kernel ridge regression**으로 안정 상태 기능연결성에서 internalizing/externalizing 차원을 예측했고, 각 차원과 강하게 연결된 연결성 패턴이 **차원 간보다 차원 내에서 더 유사**(J. Chen 2022도 참조).
- **계산 수준에서의 구조 검정**: Wise & Dolan 2020에 **PLS 회귀**를 적용해 자기보고 특질불안 + 위협/안전 학습 RL 지표에서 **internalizing 하위구조와 대체로 일치하는 2개 성분**을 추출(1성분 = fear subfactor 증상 적재 + 안전학습 지표 상관, 2성분 = distress subfactor 정렬 + 위협학습 지표). Fox 2025(*Mol Psychiatry*) — **9개 데이터셋 7,500명 초과**의 자기보고 요인분석에서 HiTOP fear·distress 유사 차원을 확인하고, 이 요인들이 **인지와의 연관을 명시적으로 최대화한 지도학습 방식으로 유도한 차원과 동등한 강도**로 인지와 연관됨을 보였다. → **fear·distress subfactor가 기저 인지·학습 과정의 차이를 포착하는 응집적·기전적으로 타당한 구성개념**이라는 지지. 저자들은 **다른 HiTOP 차원으로의 확장이 향후 과제**라고 제안.

**(iii) 임상적 유용성**
- **현황**: 차원모델이 임상 개선·치료반응·기능 결과 예측에서 전통 진단보다 우월(Cervin 2021; Conway 2021; **Forbush 2018, 2024** ← 섭식장애 2편이 여기에만 등장; E. A. Martin 2021). 다만 기존 HiTOP 임상유용성 연구는 소수 차원에 대한 사전 가설 검정이 대부분이어서 **계산적 방법이 불필요했다**(feature/outcome 비가 낮고 가설이 단순).
- **제안 — 데이터 주도가 필요해지는 3가지 국면**: ① **90개 초과 하위 차원**의 탐색, ② 개인차와의 연결이 불확실한 **새로운 결과변수**, ③ HiTOP 차원과 **다른 데이터 출처의 통합**. 특히 ML로 **자기보고만으로 유도한 HiTOP 차원 vs 다중모드 입력으로 유도한 차원**의 결과 예측력을 직접 비교할 수 있고(Fox 2025이 예), 이는 임상가가 **"언제, 누구에게 생물·계산 측정을 추가할 가치가 있는가"**를 판단하는 근거가 된다. ← 사용자 lab의 임상 프로토콜 설계에 그대로 쓰이는 논리.
- **증거 1건**: Zhang 2025 — 기저 기능연결성으로 학습한 **비지도 모델이 internalizing 환자에서 12주 증상 개선을 유의하게 예측**. 단 저자들 스스로 "이 영역 대부분의 연구가 **소표본·범주 진단 중심·외부검증 부재**로 제한되어 더 많은 작업이 필요"하다고 적는다.
- **개입 쪽 제안**: 데이터 주도 연구는 **어떻게 개입할지에 대한 통찰을 거의 주지 않는다**(예측 정확도 > 기전). 이론 주도 접근은 과정을 **핵심 파라미터로 구성된 알고리즘**으로 모델링하므로, 역기능 과정의 핵심 구성요소를 특정하고 **표적화된 수정(예: 임상 개입을 통한 모델 입력 조정)**이 증상 개선으로 이어지는지 평가할 수 있다(Brown 2023; Reiter 2021; Yip 2022). 선행 증거: 학습 과정이 증상 심각도에 따라 변하고, 결과를 예측하며, **개입에 반응**한다(Brown 2024; Huys, Gölzer 2016; Weigard, Brislin 2021). 개입의 **구성요소별로 특정 계산 기전에 영향**(Norbury 2024), 치료로 인한 학습 과정 변화가 **증상 개선을 매개**(Berndt 2025; Fosco 2017; Queirazza 2019; Vrieze 2013).
- **★ 가장 구체적인 사례 (Brown 2021, *JAMA Psychiatry*)**: 우울증 유·무 집단에서 보상·손실 학습을 측정하고 일부가 **12주 CBT**를 완료. **anhedonia**는 보상처리 중 학습 결손과 연관 — 즉각 보상을 **장기 기대로 통합하지 못함**. **손실 학습**에서는 **negative affect**가 더 부정적인 손실평가와 **subgenual ACC의 약한 prediction error**와 연관. **두 효과 모두 우울증 진단(범주)으로 보면 나타나지 않았고 차원 점수에서만 나타났다.** HiTOP 렌즈의 기여: **negative affect(dysphoria)는 internalizing, anhedonia는 detachment에 cross-load**하므로 두 효과는 서로 다른 spectra에 속한 것이며, detachment는 extraversion과의 연관을 통해 보상학습 변이와 연결된다(Blain 2021). **CBT는 증상을 개선하면서 교란된 학습 파라미터를 정상화**했다 → CBT가 보상학습 증진·부정적 손실평가 감소를 통해 작동함을 시사. (각주 3: **이 결과는 우울군에 한정되고 건강대조군으로 일반화되지 않았다.** 대조군이 어떤 정신과 진단 이력도 없어야 했던 엄격한 배제기준 때문일 수 있다.)
- **여기서 나오는 제안**: CBT는 보상·손실 학습을 **모두 정상화하는 "둔한 도구(blunt tool)"**로 보이며, 따라서 **한쪽 기전만 특이적으로 표적하는 개입**을 개발해 개인의 **internalizing·detachment 점수 프로파일에 따라 개인화**하는 것이 가능할 수 있다(Norbury 2024 등). ⚠️ 이 개인화 주장은 **제안이며, 그런 개입이 시험된 바는 이 논문에 없다.**

### 심리측정학 — 이 논문에서 가장 실용적인 부분

사용자 연구에 직접 걸리는 내용이므로 논문이 **실제로 말한 것**과 **말하지 않은 것**을 분리한다.

**논문이 말하는 것**
1. **범주 진단 자체의 신뢰도가 낮다**(= 측정오차가 크다; Clark 2017; Regier 2013). 낮은 신뢰도는 행동·신경 측정과의 연관을 **약화**시키고 관찰 효과크기의 **변동성을 키워** 재현성을 훼손한다(Gell 2024; Nikolaidis 2022). 이것이 임상군 간 학습·의사결정 차이 메타분석들이 **막대한 이질성**을 보고하는 한 이유일 수 있다(Halahakoon 2020; Lloyd 2024; Pike & Robinson 2022).
2. **연속 측정 > 범주 측정**: 검정력과 신뢰도 모두에서(Carcone 2015; MacCallum 2002; Markon 2011).
3. **교차모달 효과크기는 작고 매우 큰 표본을 요구한다**(Joyner & Perkins 2023; Marek 2020).
4. **★ 과제 기반·계산 측정의 신뢰도 문제와 그 원인**: 많은 행동·생물·계산 측정의 신뢰도가 낮다(Elliott 2020; Hedge 2018; **Karvelis 2023** = "Individual differences in computational psychiatry: A review of current challenges"). 원인은 우연이 아니라 **설계 의도**다 — 이 과제들은 **견고한 집단 수준 효과를 내면서 개인 간 변이를 최소화하도록 설계**되었고, 그 설계 선택이 **임상연구자가 가장 설명하고 싶어하는 바로 그 변이를 체계적으로 감쇠**시킨다. (이것이 흔히 "reliability paradox"로 불리는 문제의 정확한 진술이다.)
5. **해법 방향 두 갈래**: **과제 설계 개선**(Burgoyne 2023; **Zorowitz 2023** = Pavlovian go/no-go 과제의 신뢰도 개선) 또는 **분석 접근 개선**(Bolger 2019; G. Chen 2021 = 위계적 모델링으로 test-retest 신뢰도 추정; DeYoung, Hilger 2024 = "Beyond Increasing Sample Sizes: Optimizing Effect Sizes"; Rouder & Haaf 2019).
6. **★ 가장 인용 가치가 높은 한 문장의 요지**: **"표본 크기를 늘리는 것은 측정 정밀도 부족에 대한 만병통치약이 아니다"**(Gell 2024).
7. **반례 — 잘 만든 계산 파라미터는 심리측정학적으로 우수할 수 있다**: EEA는 **강한 과제 간 신뢰도, 합리적 시간 안정성, 전통 수행지표보다 높은 응집성**을 보인다(Tomlinson 2025; Weigard, Clark 2021).

**논문이 말하지 않는 것 (⚠️ 중요)**
- **구체적 신뢰도 수치가 하나도 없다.** ICC·Cronbach α·test–retest 상관계수 등 **수치는 전혀 보고되지 않으며**("ICC"·"intraclass"는 텍스트에 0회), 신뢰도 논의는 전부 **정성적·인용 기반**이다. 따라서 "task-vs-questionnaire reliability gap"을 **수치로 인용하려면 이 논문이 아니라 Hedge 2018 / Karvelis 2023 / Elliott 2020 원문을 봐야 한다.**
- **measurement invariance는 단 한 번도 언급되지 않는다**("invarian" 0회). 서로 다른 집단·시점·문화에서 HiTOP 차원이나 계산 파라미터가 동일하게 측정되는지의 문제는 **이 논문의 사각지대**다.
- **구체적 표본 크기 목표·검정력 계산이 없다.** "very large sample sizes"라는 정성적 표현과 인용(Marek 2020)만 있다.
- **"계산 파라미터를 위계적 측정모델의 지표(indicator)로 넣자"는 형태의 제안은 명시되지 않는다.** "measurement model"·"endophenotype"·"generative embedding"·"normative model"·"predictive processing"·"active inference"는 **텍스트에 등장하지 않는다.** 가장 가까운 것은 ⓐ Xia 2018·Royer 2024·Qu 2025의 "뇌 데이터에서 차원을 유도", ⓑ Wise & Dolan 2020·Fox 2025의 "자기보고 요인과 계산지표를 함께 차원분해", ⓒ 자기보고 기반 차원 vs 다중모드 기반 차원의 **예측력 비교** 제안이다. **"파라미터를 지표로 삽입"은 이 논문을 넘어서는 해석이므로 그렇게 인용하지 말 것.**

### 미해결·반론 (저자들이 직접 적은 것)

**"Challenges to Integration" 절의 3가지**
1. **학습곡선 / 인력**: 계산 연구자 다수가 HiTOP 차원(특히 하위 구성개념), 그 유도·측정 기법, 구성개념 타당화의 미묘함에 익숙하지 않다. 반대로 HiTOP 연구자 다수는 현대 계산 방법의 소프트웨어·언어·모델링 틀에 노출이 적다. → **협업과 교차훈련** 필요.
2. **방법론적**: 위 심리측정학 항목 (작은 교차모달 효과크기, 낮은 신뢰도, 설계가 개인차를 감쇠, 표본 확대는 해법이 아님).
3. **★ 개념적 — 가장 솔직하고 가장 미해결인 부분**: 계산적 접근이 HiTOP에 **외적 타당도 증거**를 줄 수 있다는 것은 분명하나, **그 증거로 모델의 실제 구조를 수정·정보화할 수 있는지는 거의 알려지지 않았다.** HiTOP 내부와 계산·생물정신의학 양쪽 모두 분류체계가 자기보고를 넘어 다른 모달리티를 포함하길 강하게 원하지만, **"그것이 어떻게 전개되어야 하는지에 대한 로드맵은 현재 없다."** 저자들이 열어 둔 질문 그대로:
   - 생물 데이터와 증상 보고를 통합한 분석이 **기존 HiTOP 구조와 다른 차원**을 드러내면, 모델을 수정해야 하는가?
   - 생물·계산 지표를 임상 측정 대비 **어떤 가중치**로 반영해야 하는가?
   - **자기보고만으로 충분한 차원**과 **인지·생물 지표가 뚜렷하게 유익한 차원**이 따로 있는가?
   - 컨소시엄의 개정 틀(Forbes, Ringwald, et al. 2024, *J Psychopathol Clin Sci*)이 투명한 개정 절차의 토대를 제공하나, **다중모드 증거가 쌓일 때의 통합 방식에는 추가적 신중함이 필요**하다.

**본문에 흩어진 유보**
- HiTOP의 **포괄성 주장에 대한 유보**: "though, see Michelini et al., 2024".
- **somatoform spectrum은 잠정적(provisional)** — 6개 spectra 중 하나는 아직 확정되지 않았다.
- **HiTOP 연구의 자기 결함 인정**(각주 2): 증상 수준 데이터가 희박할 때 HiTOP 연구들은 **차선인 진단 수준 지표에 의존해 왔다**.
- **anhedonia 계산 결과는 일관되지 않다** (case-control 설계 의존이 한 원인).
- Brown 2021 효과는 **우울군에 한정**되고 건강대조군으로 일반화되지 않았다(각주 3).
- 치료 예측 연구 대부분은 **소표본·범주 중심·외부검증 부재**.

### 한계

**저자들이 적지 않은, 그러나 이 페이지가 기록해야 하는 것**

1. **peer review 없는 preprint(v2)**. 게재지·게재 여부 미확인. 본문에 투고·수락 일자 표기 없음.
2. **workgroup 합의문 = 제도적 이해관계**. 저자진에 **HiTOP 컨소시엄의 설계자들**(Kotov, Krueger, DeYoung, Latzman 등)과 **HiTOP Neurobiological Foundations Workgroup**이 포함되어 있다. "HiTOP이 더 나은 표적이다"라는 결론은 **HiTOP의 채택을 과제로 삼는 집단의 자기평가**로 읽어야 한다. HiTOP의 우월성을 지지하는 증거 상당수(Kotov 2022 리뷰, DeYoung 2024 로드맵, Forbes 2024 개정틀 등)가 **같은 컨소시엄 산출물**이다. ⚠️ 또한 저자 중 Robert D. Latzman의 소속은 **Otsuka Pharmaceutical Development & Commercialization, Inc.**로 표기되어 있는데, **추출 텍스트에는 이해상충·연구비 진술이 없다**(COI/funding 섹션 미추출 또는 부재).
3. **새 데이터가 없다.** 모든 사례는 기존 출판 연구의 재해석이며, "통합"이 실제로 수행된 연구는 제시되지 않는다. 정확히 말하면 이 논문은 **통합의 사례가 아니라 통합의 설계도**다.
4. **순환성 위험 (circularity)**: 이 논문은 HiTOP이 자기보고·면담에만 의존한다는 점을 명확히 인정하면서, 계산 파라미터의 타당성을 **바로 그 자기보고 차원과의 상관**으로 입증하려 한다. 파라미터가 설명해야 할 대상이 파라미터를 검증하는 기준이기도 하므로, **"계산 파라미터가 차원을 설명한다"와 "차원이 계산 파라미터를 타당화한다"가 서로를 지탱하는 구조**가 될 수 있다. 저자들이 제시한 유일한 탈출구 — 개념적 과제 3 (생물·계산 데이터가 구조 자체를 수정할 수 있는가) — 에 대해 스스로 **"로드맵이 없다"**고 적는다.
5. **역방향 증거가 선택적으로 제시된다.** "HiTOP 차원이 진단보다 신경 변수를 더 잘 예측한다"는 **3편**의 head-to-head 연구에 근거하는데, 반대 결과를 보고한 연구가 있는지, 3편이 체계적 검색의 결과인지는 밝히지 않는다.
6. **섭식병리 공백** (위 상세 ⚠️ 참조). 대사·섭식 영역 전반이 부재하며, somatoform이 잠정 spectrum인 점을 생각하면 **대사·신체 기반 표현형은 HiTOP에서 가장 미성숙한 영역**일 가능성이 있다. 이 논문은 그 문제를 다루지 않는다.
7. **임상 적용 비용 논의 부재**: 90개 초과 하위척도 + 계산 과제 + 영상을 요구하는 체계의 **현실적 실행 가능성**(소요 시간, 환자 부담, 비용)은 "언제 추가 측정이 가치 있는가"라는 질문으로만 언급되고 추정치는 없다.

**추출(extraction) 관련 ⚠️**
- 전 페이지에 러닝헤더 `HITOP AND COMPUTATIONAL PSYCHIATRY`와 **zero-width/비가시 서식문자**가 반복 삽입되어 단락이 끊긴다. 특히 **수식 영역(RL 3수식, 본 페이지 lines 118–195 대응)이 한 글자/한 줄 단위로 파편화**되어 있다. 위 수식은 파편을 재조립한 것이며, 원 PDF의 조판과 대조 권장. (의미가 달라질 여지는 낮다 — 표준 Q-learning + softmax.)
- **Figure 1, 2, 3은 이미지이므로 추출되지 않았고 캡션만 남았다.** 그중 **Figure 1a가 "현재 HiTOP 모델의 축약판"으로 위계 구조 전체를 담은 핵심 그림**이다. 즉 **이 페이지의 HiTOP 위계 기술은 본문 산문에서 복원한 것이고, 그림이 보여 줄 cross-loading·syndrome 수준의 세부는 확인되지 않았다.** Figure 1b/1c(데이터 주도 파이프라인 / 이론 주도 접근 개요), Figure 2(compulsivity vs OCD 비교 + βMB–EEG alpha), Figure 3(policy learning 3패널)도 캡션만 있다.
- **본문 인용 오류 1건**: line 415 대응 부분에서 **"Wise and Dayan (2020)"**로 인용하지만, 참고문헌에는 해당 항목이 없고 **Wise, T., & Dolan, R. J. (2020), *Nature Communications* 11(1)**만 존재한다(line 314 대응 부분에서는 올바르게 "Wise and Dolan (2020)"). **동일 연구를 두 이름으로 인용한 preprint 단계의 오류**로 판단. 이 페이지는 Wise & Dolan 2020으로 통일했다.
- 연도 미확정 (페이지 상단 ⚠️ 참조).

## 관련 페이지

- [[lee-2025-hijacked-brain-modern-obesity-cue]] — **가장 중요한 연결.** 사용자 lab이 제안한 비만 5 표현형(cue·habit·addiction·emotion·restraint)과 방사형 차트 subtyping은 이 논문이 요구하는 **"위계적·차원적 표현형"의 비만판**이지만, 증상 공분산에서 **실증 유도된 것이 아니라 이론적으로 구획된** 축이다. 이 논문의 규범(증상 수준 지표 → 요인구조 실증 유도 → lumping/splitting 검정)을 적용하면 5 표현형은 **검정 가능한 측정모델 가설**로 재정식화된다.
- [[concept-need-motivation-pleasure-utility]] — NMPU의 Need/Motivation/Pleasure/Utility 4축도 **이론 주도 분해**다. 이 논문의 구성개념 타당화 요구를 적용하면 "각 축이 왜 내부적으로 공변하고 왜 옆 축과 분리되는지"를 계산모델이 설명해야 한다는 부담이 생긴다 — NMPU를 심리측정학적으로 검정하는 틀.
- [[concept-compulsion]] — 이 논문의 **대표 성공 사례**(Gillan 2016)가 바로 transdiagnostic compulsivity 차원이다. 위키의 강박 페이지가 동물 처벌저항(bimodal 개체 분류)으로 조작화하는 것과, HiTOP이 **internalizing의 fear subfactor에 적재되는 설문 유도 차원**으로 다루는 것은 **서로 다른 조작적 정의**이므로 대조가 필요하다.
- [[concept-anhedonia]] — 논문이 RL 파라미터 분해(α·ρ·β)의 예시로 쓰는 표현형이며, HiTOP에서 **detachment에 cross-load**한다. 위키의 anticipatory vs consummatory 구분이 논문의 "학습 결손 vs 가치 결손 vs 선택 결손" 분해와 맞물린다.
- [[mehrhof-2026-computational-phenotyping-of-effort]] — 이 논문이 요구하는 설계를 **실제로 수행한** 사례: 차원적(FINDRISC 선형) 표집 + 계산 파라미터(acceptance bias) + 정신증상과의 독립성 검정. 이 논문을 읽은 뒤의 추가 질문은 "acceptance bias가 어느 HiTOP 수준(spectrum인가 subfactor인가)에 대응하는가".
- [[concept-effort-based-decision-making]] — 노력 기반 의사결정 파라미터가 이 논문이 말하는 "generative model parameter as phenotype"의 전형. 신뢰도 논의가 그대로 적용된다.
- [[kelly-2026-evaluating-the-reliability-of-functional]] — 이 논문의 신뢰도 경고에 **숫자를 채워 주는 페이지**. 이 논문은 "과제 기반 측정의 신뢰도가 낮다"고만 말하고 수치를 주지 않는데, Kelly 2026은 조건 간 차이 대비의 재검사 **ICC 0.13–0.18** vs 기능연결성 **r ≈ .70–.74**라는 구체적 수치를 제공한다. 두 페이지를 함께 읽어야 "개인 단위 바이오마커로 쓸 수 있는가"에 답할 수 있다.
- [[concept-dopamine-learning-rate]] — 논문이 전개하는 learning rate α가 바로 이 개념. 단 논문은 α를 **계산 파라미터**로만 다루고 도파민 신호와의 대응은 다루지 않는다.
- [[concept-reward-prediction-error]] — RL 3요소의 첫 항(δ). Brown 2021에서 **subgenual ACC의 약한 prediction error가 negative affect와 연관**된 것이 임상 연결점.
- [[gong-2026-reward-magnitude-determines-reinforcement-learning]] — RL 파라미터가 **과제·보상 조건에 따라 달라진다**는 결과는, 이 논문이 "파라미터를 안정적 표현형으로 쓰자"고 제안할 때 마주할 **구성타당도 위협**(파라미터가 특질이 아니라 조건 함수일 가능성)을 보여준다.
- [[redish-2016-the-computational-complexity-of-valuation]] — "가치는 측정 방법마다 다른 시스템에 접근해 양립 불가한 순위를 낸다"는 논증은, 이 논문의 **구성개념 타당화 요구에 대한 가장 강한 선행 경고**다. 단일 파라미터를 단일 차원에 사상하는 전략의 한계.
- [[weber-2025-interoceptive-origin-reinforcement-learning]] / [[mehrhof-2025-an-interoceptive-model-of-energy]] / [[concept-interoception]] — 이 논문이 다루지 않는 **대사·내부감각 축**. HiTOP의 somatoform spectrum이 **잠정적**이라는 사실은 내부감각 기반 표현형이 현 분류체계에서 가장 정비되지 않은 영역임을 시사한다 → 사용자 lab의 기회 지점.
- [[nord-2021-disrupted-dorsal-mid-insula]] — transdiagnostic(불안·우울 횡단) insula 이상 보고로, 이 논문의 "구조·기능 변화가 진단 경계를 횡단한다"는 주장의 섭식·내부감각판 실례.
- [[concept-loss-of-control-eating]] / [[concept-food-addiction]] / [[concept-emotional-eating]] / [[concept-habit]] — 위키의 섭식 표현형 개념들. ⚠️ **이 논문은 이들 중 어느 것도 HiTOP 위계에 배치하지 않는다.** 연결은 "이 framework를 적용할 대상"으로서의 연결이며 논문의 주장이 아니다.
- [[stuber-2025-the-neurobiology-of-overeating]] — 과식을 단일 범주(중독)로 환원하지 말고 복합 모델로 보자는 신중론으로, 이 논문의 "범주 대신 차원" 논증과 같은 방향의 섭식 영역 주장.
- [[concept-digital-therapeutics]] — Brown 2021 기반 제안("CBT는 둔한 도구이며 기전 특이적 개입을 개인의 internalizing·detachment 프로파일에 맞춰 개인화할 수 있다")은 DTx 개인화 논리와 구조가 같다. ⚠️ 논문에 "digital"은 등장하지 않으므로 이 연결은 사용자 측 적용.
- [[concept-joint-brain-behaviour-modelling]] — "디코딩 정확도는 기전 통찰의 증거가 아니다"라는 경고가 이 논문의 data-driven 비판("데이터 생성과정을 추론하지 못해 설명력이 제한")과 동일 논점.
- [[concept-computational-ethology]] — 동물 쪽 대응 문제. 이 논문은 동물모델이 **진단이 아니라 개별 증상·특징을 대표**하므로 차원적 접근이 번역적 가교라고 주장하는데, 그 가교가 성립하려면 행동 측정 해상도가 필요하다.
- [[concept-inhibitory-control-demand]] — HiTOP의 disinhibited externalizing과 EEA(evidence accumulation efficiency) 논의가 교차하는 지점.
- [[fleming-2026-metabolism-and-the-mind]] — 대사 상태가 RL 파라미터를 바꾼다는 결과는, 이 논문이 전제하는 "계산 파라미터 = 안정적 개인 표현형"에 대한 **대사적 교란 변수**를 제기한다.
- [[kim-2026-eating-disorder-treatment-clinical-guideline]] — 범주 진단의 한계가 국내 지침에서도 드러난다(비정형 섭식장애가 임상 인구의 30–60%)
