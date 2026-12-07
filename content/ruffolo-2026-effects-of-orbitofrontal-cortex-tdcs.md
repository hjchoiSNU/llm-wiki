---
title: "Effects of Orbitofrontal Cortex tDCS on Cognitive Control in Individuals With Obesity: A Randomized Sham-Controlled Trial"
type: paper
created: 2026-12-07
updated: 2026-12-07
source: "raw/Obesity - 2026 - Ruffolo - Effects of Orbitofrontal Cortex tDCS on Cognitive Control in Individuals With Obesity  A.pdf"
authors: [Jessica Ruffolo, Alexander McGirr, Stephanie L. Borgland]
year: 2026
journal: Obesity
doi: 10.1002/oby.70319
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **이것은 null RCT다.** 좌 OFC 표적 단회 anodal [[concept-transcranial-electrical-stimulation|tDCS]](2 mA·20분, F9 anode/AF8 cathode, n=30 vs sham 30)는 1차 결과인 Food Stroop(high/low-calorie)은 물론 Word-Color Stroop·IGT·SSRT·FCQ-T·RED-13 **전부에서 sham과 차이가 없었다**(time×group 전부 p ≥ 0.133, η² ≤ 0.041). 이 위키의 tDCS-비만 자료가 대부분 양성 보고([[jeong-2024-efficacy-of-transcranial-direct|Jeong 2024]]·[[saeki-2022-a-systematic-review-on|Saeki 2022]]·[[beaumont-2022-modulating-eating-behavior-with|Beaumont 2022]])인 상황에서, **trial 설계 목적으로는 이 null이 더 정보량이 큰 데이터 포인트**다.
> 사용자 electroceutical 프로토콜에 즉시 반영할 세 가지. ① **sham arm을 양보하지 말 것** — 갈망(FCQ-T: time 주효과 F(1,58)=14.0, p<0.001, η²=0.194)·IGT(η²=0.180)·SSRT(η²=0.329)가 **active·sham 양 군에서 똑같이 개선**됐다. 단일군 pre-post 설계는 이 시간/연습 효과를 치료효과로 오독하며, 위키의 [[jeong-2024-efficacy-of-transcranial-direct|Jeong 2024]]가 정확히 그 설계다. ② **단회 + 단일표적 + anodal + 좌측 + 공복** 조합은 비만에서 듣지 않는다 — 다회기, (OFC 과흥분 전제 시) cathodal, 양측/우측 montage, 인지훈련·운동 병용, prandial state 통제를 설계변수로 끌어올릴 것. ③ 이 위키를 지배하는 "비만 = dlPFC 저활성 → anodal로 executive 통제 복원" 서술은 **OFC로 전이되지 않는다** — [[concept-prefrontal-cortex-feeding]]의 brake/drive 양방향 논지와 합치한다.
> ⚠️ **moderation 결과(고 YFAS → tDCS에서 오히려 악화 / 저충동·저정서섭식·고인지제한 → 개선)를 효능 근거로 읽으면 안 된다.** 저자가 **exploratory**로 명시한 분석이고, 18개 상호작용을 검정해 4개가 p=0.014–0.044로 걸린 것이며, **다중비교 보정이 적용·보고되지 않았다**(Bonferroni라면 α=0.0028). 유의 상호작용의 ΔR²는 0.017–0.028(1.7–2.8%)에 불과하다. **가설이지 효과가 아니다.**

# Effects of Orbitofrontal Cortex tDCS on Cognitive Control in Individuals With Obesity (Ruffolo 2026)

## 한 줄 요약
비만 성인 60명(BMI ≥ 30)을 active(n=30)/sham(n=30)으로 무작위 배정해 **좌 OFC 단회 anodal tDCS(2 mA·20분)**를 준 single-blind sham 대조 RCT로, Food Stroop(1차)·Word-Color Stroop·[[concept-effort-based-decision-making|IGT]]·Stop Signal·갈망 척도 **전 결과에서 sham과 차이가 없었고**(Obesity 2026, Univ. of Calgary, Borgland lab; NCT04218383), 탐색적 moderation에서만 기저 [[concept-food-addiction|food addiction]] 증상 수가 tDCS 효과 방향을 뒤집었다.

## 핵심 내용

### Background
- 비만은 충동성↑·억제통제↓와 동반되고, 이는 [[concept-orbitofrontal-cortex|OFC]]의 구조·기능 변화(회백질 용적↓, 총 OFC 용적↓, reward 회로 연결성 변화, medial-reward vs lateral-non-reward subregion의 반대 방향 morphometric similarity 변화)와 연결돼 왔다. Stroop 수행은 BMI와 음의 상관, Stop Signal 오류는 비만에서 유의하게 많다(선행 문헌).
- 비만 [[concept-transcranial-electrical-stimulation|tDCS]] 문헌은 **표적이 거의 전부 dlPFC**이고, 메타분석 수준에서 갈망·체중 감소를 지지한다([17] Alhindi 2023). 반면 **OFC** 표적은 건강인에서만 보고돼 있었다 — anodal OFC tDCS가 [[concept-effort-based-decision-making|IGT]] delay discounting을 줄이고 Color Stroop 충동통제를 개선([18] Moro 2023; [19] Ouellet 2015 — ⚠️ 두 원전 모두 이 위키에 페이지 없음).
- 본 연구의 설계 논리는 단순하다: **Ouellet 2015의 anodal OFC 프로토콜을 그대로 가져와 비만 집단으로 전이 검증**한다. 가설은 (ⅰ) active tDCS가 Food Stroop 수행을 개선(1차), (ⅱ) IGT 의사결정·자가보고 갈망/reward-based eating도 개선, (ⅲ) 기저 신경인지 trait이 효과를 조절(탐색적).

### Method — 설계·자극 파라미터·과제

**설계·무작위화·맹검**
- **Single-blind**, 2-arm, randomized, sham-controlled. 1:1 배정. ⚠️ **double-blind가 아니다** — 참가자만 맹검, **실험자는 배정을 알았고, 임상 평가를 수행한 연구원이 tDCS도 직접 투여**했다(실험자는 참가자 시야 밖에 위치). 비맹검 평가자 효과를 구조적으로 배제하지 못한다.
- 무작위화: Sealed Envelope 컴퓨터 생성 목록, **block size 6**.
- **맹검 확인(blinding check)은 공식적으로 시행되지 않았다.** 저자는 "참가자 중 자기 배정을 알았다고 보고한 사람은 없었고, 동일 파라미터의 선행 연구[19]에서 맹검이 유효했다"고만 적는다. ⚠️ 즉 맹검 성공은 **측정되지 않은 가정**이다.
- 등록: **ClinicalTrials.gov NCT04218383**. 윤리: University of Calgary Conjoint Health Research Ethics Board **REB19-0171**.
- **결과 위계(논문 기술 기준)**: 1차 = Food Stroop에 대한 tDCS 효과. 2차 = IGT, RED-13, FCQ-T. Stop Signal Task는 "OFC 표적 tDCS로는 변하지 않을 것으로 예상한 **control task**"로 규정(1·2차 목록에 없음). ⚠️ 이 위계가 **등록 당시 registry 기재와 동일한지는 본문에서 확인되지 않는다**(§ 한계 참조).

**자극 파라미터 (재사용 가능한 부분)**
| 항목 | 값 |
|---|---|
| 기기 | Soterix Medical 1 × 1 tDCS Low-Intensity Stimulator |
| 표적 | **좌 OFC** (MNI −11, 38, −19 ≈ BA11) |
| 표적 산출 | **ROAST** 전기장 시뮬레이터, **MNI 템플릿 뇌** (개인 구조 MRI 미취득) |
| Montage | **F9 = anode / AF8 = cathode** (10–20 EEG system) — 하전두 영역에 전류 집중, 상전두 확산 최소화(Figure S1) |
| 전류 | **2 mA** anodal |
| 시간 | **20분** (단일 세션, 총 1회) |
| 전극 | 식염수 적신 스펀지 **35 cm² (5 × 7 cm)**, EASYPads, 전도성 고무 inset, head strap 고정 |
| 전류밀도 | 논문 미기재. **계산값 2 mA / 35 cm² ≈ 0.057 mA/cm²**, 전하량 2.4 C → ≈ 0.069 C/cm² |
| Sham | **동일 전극 위치**, 세션 시작·종료 시 **30초 ramp up/down만** 수행해 체감만 모사, 지속 전류 없음 |
| Ramp (active) | ⚠️ **보고되지 않음** (sham의 30초 ramp만 명시) |
| 세션 수 | **1회** |
| 과제 타이밍 | **offline** — 과제 배터리를 자극 **전·후**에 실시. 자극 중 과제 수행(online) 기술 없음. **post 배터리는 자극 종료 후 30분 내 완료** |

- 저자는 "좌측" 선택 근거로 좌·우 OFC 자극 효과가 비슷했다는 선행 보고[19]와 좌측 전용 연구[21]를 든다.
- ⚠️ **본 페이지의 관찰(논문 미논의)**: F9(좌 하전두/측두)–AF8(**우** 전전두)는 **반구를 횡단하는 montage**다. 논문은 이를 일관되게 "좌 OFC 자극"으로 서술하면서, 동시에 Discussion에서 "좌 OFC에 국한된 자극은 우반구 병태를 놓칠 수 있다(right brain hypothesis[36])"는 해석을 제시한다 — 귀환 전극이 우 전두에 있는 montage에서 이 두 서술은 긴장 관계다. 복제 설계 시 e-field 모델을 반구별로 분리해 보고할 필요가 있다.

**대상자**
- n = 60, Calgary 지역 온라인 광고 모집. **평균 연령 48.0 ± 10.6세**, **여 54명 / 남 6명**.
- 포함: 18–65세, **BMI ≥ 30 kg/m²**, 세션 전 **4시간 공복** 가능, 무작위화 전 2주 내 약물 용량 변경·신규 투약 없음.
- 배제: 도박장애·거식증·폭식증의 현재/과거 진단, 간질, 외상성 뇌손상, 뇌졸중, 운동기능 영향 신경질환(Parkinson·Huntington 등), 과제 수행을 방해할 시각장애, **tDCS 경험자**.
- 자가보고 신장·체중 + 방문 시 BMI 재확인. 의학·정신과 병력은 REDCap 자가보고 후 연구원 검토. ⚠️ **실제 평균 BMI·체중은 Table S1(보충자료)에만 있어 본문 추출로는 알 수 없다.**
- 군 간 인구학·신체계측·동반질환·투약·기저 자가보고(BIS-11, BES, TFEQ-R18, YFAS) **유의차 없음**.

**측정 도구**
- 1회성 trait 측정(기저): **BIS-11**(30문항, 30–120, α≈0.789), **BES**(16문항, 0–46, α≈0.850), **TFEQ-R18**(18문항; cognitive restraint / uncontrolled eating / **emotional eating** 각 0–100, α≈0.822), **YFAS**(25문항, **증상 수 0–7**, α≈0.756).
  - ⚠️ YFAS 버전 표기 없음. 25문항·증상 수 0–7은 **원판 YFAS(Gearhardt 2009, YFAS 1.0) 채점 방식**과 일치하며 YFAS 2.0(35문항·11증상)이나 mYFAS와는 다르다 — 단 논문이 버전을 명시하지 않았으므로 추정이다.
- 자극 전·후 반복 측정: **FCQ-T**(21문항, 21–126, α≈0.940), **RED-13**(13문항, 0–52, α≈0.906), **VAS** 3종(우울·불안·배고픔, 0–100).
- 신경인지 과제: Inquisit(Millisecond) 전용 노트북. 수정 **Food Stroop**(low-calorie / high-calorie 조건, 대조는 animal words), **Word-Color Stroop**, **IGT**, **Stop Signal Task(SSRT)**. 세부 절차·채점은 보충자료.

**통계**
- SPSS 25. 정규성 Shapiro–Wilk. 기저 군 비교는 independent t / Mann–Whitney U(양측), 범주형은 Fisher exact.
- 주 분석: **repeated measures ANOVA** — within = time(pre/post), between = group(active/sham). 효과크기 = **partial η²**. α < 0.05.
- **이상치 제거**: 각 과제의 **기저(pre) 수행**에 Tukey box plot 기법을 적용해 해당 참가자를 반복측정 분석에서 제외. ⚠️ 이 때문에 결과별 df가 (1,54)~(1,58)로 달라지는데(유효 n ≈ 56–60), **결과별 분석 n이 명시되지 않는다.**
- Moderation: **PROCESS v5.0 macro**, 예측변수 = tDCS group, 결과 = Stroop interference 변화량(post − pre), 조절변수 = BIS-11 / BES / YFAS / TFEQ-R18 3개 하위척도, **공변량 = pre-tDCS Stroop 수행**. 유의 상호작용은 **Johnson–Neyman**으로 유의영역 탐색. 저자는 이를 **"exploratory"**로 명시.
- **검정력**: a priori G*Power — n=60이 **f = 0.35**를 α ≤ 0.05에서 80% power로 검출. ⚠️ Cohen 기준으로 f=0.35는 **큰 효과에 가깝다**(0.10 소/0.25 중/0.40 대). 즉 이 trial은 **소–중등 크기 효과를 배제할 검정력이 없다.**

### 1차 결과 — 전 과제에서 sham과 차이 없음

> ⚠️ **CI 부재**: 신경인지·자가보고 ANOVA 결과에 대해 논문은 **F·p·partial η²만 제시하고 95% 신뢰구간을 전혀 보고하지 않는다.** 95% CI는 moderation 표(Table 3)에만 있다. null의 정밀도를 독자가 직접 평가할 수 없다는 뜻이다.

**Food Stroop — 1차 결과 (normalized interference index, mean ± SD)**

| 조건 | Sham pre → post | Active pre → post | Time | Group | **Time × Group** |
|---|---|---|---|---|---|
| **Low-calorie** | 0.091 ± 0.251 → 0.049 ± 0.155 | 0.118 ± 0.231 → 0.034 ± 0.102 | F(1,57)=3.29, p=0.075, η²=0.055 | F(1,57)=0.03, p=0.874, η²=0.000 | **F(1,57)=0.36, p=0.553, η²=0.006** |
| **High-calorie** | 0.133 ± 0.231 → 0.034 ± 0.159 | 0.119 ± 0.297 → 0.085 ± 0.196 | F(1,57)=2.75, p=0.103, η²=0.046 | F(1,57)=0.19, p=0.664, η²=0.003 | **F(1,57)=0.67, p=0.418, η²=0.012** |

- 반응시간(RT) 수준에서는 **시간 주효과가 매우 컸다**(연습효과): RT low-calorie words F(1,57)=44.36, p<0.001, η²=0.438; RT animal words(low 블록) F=35.16, p<0.001, η²=0.396; RT high-calorie words **F(1,57)=66.22, p<0.001, η²=0.537**; RT animal words(high 블록) F=29.45, p<0.001, η²=0.341. **어느 RT에서도 group·time×group은 무유의**(p ≥ 0.112).
- ⚠️ **내적 불일치(Table 1)**: "RT low-calorie words"의 time × group 행이 **F(1,57)=3.61, p=0.112, η²=0.044**로 인쇄돼 있는데, F=3.61·df(1,57)이면 p ≈ 0.062, η² ≈ 0.060이어야 한다. 반대로 p=0.112·η²=0.044는 F ≈ 2.62와 일치한다 → **F 값이 오타일 가능성이 높다.** 어느 쪽이든 결론(무유의)은 바뀌지 않지만 그대로 인용하면 안 된다.

**Word-Color Stroop (normalized interference index)**
- Sham 0.560 ± 0.395 → 0.433 ± 0.300; Active 0.408 ± 0.369 → 0.441 ± 0.269.
- Time F(1,54)=0.80, p=0.375, η²=0.015 / Group F(1,54)=0.98, p=0.328, η²=0.018 / **Time × Group F(1,54)=2.32, p=0.133, η²=0.041**.
- RT incongruent: time F(1,54)=72.80, p<0.001, η²=0.574(군간 무유의). RT congruent: time F=48.20, p<0.001, η²=0.472(군간 무유의).
- 저자 관찰: 본 표본의 incongruent 반응이 **이례적으로 느려 interference index가 규준치[35]보다 현저히 크다** → 비만에서 OFC 변화가 "깊이 고착"됐다는 증거로 해석. **즉 ceiling이 아니라 오히려 과도한 interference 쪽에서의 바닥 문제**다.

**Iowa Gambling Task (net score)**
- Sham −10.5 ± 18.7 → 10.9 ± 45.1; Active −4.7 ± 40.0 → 4.9 ± 40.0.
- **Time F(1,54)=11.82, p=0.001, η²=0.180**(양 군 모두 개선) / Group F(1,54)=0.00, p=0.995, η²=0.000 / **Time × Group F(1,54)=1.72, p=0.195, η²=0.031**.
- SD가 평균의 수 배에 달하는 극단적 분산(예: sham post 10.9 ± 45.1)에 주의 — 이 과제에서 개인차가 집단 신호를 압도한다.

**Stop Signal Task (SSRT, ms) — ⚠️ 본문과 표·그림이 상충**
- Table 1: Sham 288.7 ± 39.1 → 259.9 ± 41.4; Active 297.1 ± 51.3 → 257.4 ± 44.5. **Time F(1,58)=28.48, p<0.001, η²=0.329** / Group F(1,58)=0.097, p=0.757, η²=0.002 / **Time × Group F(1,58)=0.718, p=0.400, η²=0.012**. Figure 4 캡션도 이와 일치("significant main effect of session, p ≤ 0.001, SSRT 감소").
- 반면 **Results 본문**은 "no significant main effect of **time (F(1,57)=0.62, p=0.434, η²=0.011)**, group (F(1,57)=0.27, p=0.605, η²=0.005), time × group (F(1,57)=0.12, p=0.731, η²=0.002)"이라고 적는다.
- ⚠️ **df(57 vs 58)와 time 주효과의 방향이 정면으로 모순된다** — 본문은 "시간효과 없음", 표·그림은 "p<0.001의 큰 시간효과(η²=0.329)". 여기서 임의로 하나를 택해 해결하지 않는다. **군간 비교가 null이라는 결론만 두 기술에서 공통**이며, 인용 시 반드시 Table 1 값을 쓰고 이 불일치를 함께 적을 것.

**자가보고 (Table 2)**
- VAS(불안·기분·배고픔): 전 측정에서 유의한 pre-post 변화 없음(모두 p ≥ 0.177, 본문은 "p > 0.177"로 기술). 예: VAS hunger sham 48.1 ± 19.2 → 45.4 ± 21.1, active 45.2 ± 23.3 → 45.2 ± 25; time F(1,58)=0.24, p=0.625.
- **RED-13**: sham 32.2 ± 9.6 → 31.7 ± 8.8, active 32.5 ± 9.1 → 30.7 ± 8.5. Time F(1,58)=3.72, **p=0.059**(경계), η²=0.060 / Group p=0.971 / Time × Group F(1,58)=1.27, p=0.261, η²=0.022.
- **FCQ-T**: sham 65.4 ± 17.1 → 62.0 ± 17.4, active 64.7 ± 16.6 → 60.1 ± 16.6. **Time F(1,58)=14.0, p<0.001, η²=0.194** / Group F(1,58)=0.097, p=0.763 / **Time × Group F(1,58)=0.34, p=0.562, η²=0.006**.
- → **갈망은 배정과 무관하게 양 군에서 감소**했다. 저자 해석: 실험 과제에 의한 주의 분산 또는 포만의 자연 변동. **[[concept-cue-reactivity|cue reactivity]]·갈망을 결과변수로 쓰는 모든 설계에 대한 직접 경고**다.
- 안전성: **이상반응 보고 없음**, 저자는 "OFC 표적 tDCS가 비만에서 실행가능하고 내구성이 좋다"는 feasibility 결론을 유지. ⚠️ 단 **표준화된 부작용 설문·AE 척도를 썼다는 기술은 없다**(실험자 관찰 모니터링만 기재).

### 조절효과(moderation) 분석

> ⚠️ **먼저 분석의 지위를 고정한다.** 저자 본문 표현은 "a series of **exploratory** moderation analyses"이며, Introduction에서도 "**exploratory** analyses to determine whether individual differences ... moderated the effects"로 예고된다. **3개 Stroop 조건 × 6개 조절변수 = 18개 상호작용**을 검정했고, **다중비교 보정은 적용되지도 보고되지도 않았다.** Bonferroni 보정 시 α = 0.05/18 ≈ 0.0028이므로 **유의했다는 4개 중 어느 것도 생존하지 못한다**(최소 p = 0.014). 아래 수치는 "효과"가 아니라 "후속 검증 대상 가설"로만 읽어야 한다.

**(1) High-calorie Food Stroop — 유일한 유의 조절변수는 YFAS**
- 도구: **YFAS**(25문항, **증상 수 0–7**, α≈0.756; 버전 미표기). 기저 1회 측정.
- 상호작용: **b = 0.060, SE = 0.026, t = 2.266, p = 0.028**, ΔR² = 0.028, **95% CI [0.007, 0.113]**, 모델 R² = 0.704.
- 조건부 효과: 16th pct b = −0.095, p = 0.233 / 50th pct b = 0.025, p = 0.604 / **84th pct b = 0.144, p = 0.023**.
- Johnson–Neyman(Table S3): **YFAS > 0.87(mean-centered)** 에서 효과가 유의해진다. ⚠️ 기저 YFAS 평균이 Table S2에만 있어 **절대 YFAS 증상 수로 환산할 수 없다.**
- **방향**: YFAS 점수가 높을수록 **active군이 sham보다 interference가 더 커진다 = 수행이 더 나빠진다**(Figure 5a). 즉 food addiction 증상 부하가 큰 사람에서 tDCS는 **역효과 방향**이다.
- 같은 조건의 다른 조절변수: TFEQ-emotional eating이 **경계(trend)** b = 0.043, SE = 0.022, p = 0.058, 95% CI [−0.002, 0.087]. 나머지는 모두 p > 0.10(BES p=0.402, BIS p=0.672, TFEQ-uncontrolled eating p=0.172, TFEQ-cognitive restraint p=0.108).

**(2) Low-calorie Food Stroop — 세 개가 유의**

| 조절변수 | b | SE | t | p | ΔR² | 95% CI |
|---|---|---|---|---|---|---|
| BIS-11 (충동성) | 0.008 | 0.004 | 2.163 | **0.035** | 0.019 | [0.001, 0.016] |
| TFEQ emotional eating | 0.039 | 0.015 | 2.529 | **0.014** | 0.026 | [0.008, 0.070] |
| TFEQ cognitive restraint | −0.019 | 0.009 | −2.062 | **0.044** | 0.017 | [−0.038, −0.001] |
| YFAS | 0.034 | 0.020 | 1.701 | 0.095 | 0.012 | [−0.006, 0.074] |
| BES | 0.003 | 0.005 | 0.649 | 0.519 | 0.002 | [−0.006, 0.013] |
| TFEQ uncontrolled eating | 0.007 | 0.006 | 1.163 | 0.250 | 0.006 | [−0.005, 0.012] |

- 조건부 효과: 충동성 16th pct **b = −0.100, p = 0.05** / 50th p = 0.761 / 84th p = 0.299. 정서적 섭식 16th pct **b = −0.118, p = 0.029** / 50th p = 0.964 / 84th p = 0.126. 인지제한 16th p = 0.242 / 50th p = 0.341 / **84th pct b = −0.110, p = 0.049**.
- Johnson–Neyman(Tables S4–S6): **BIS < −11.16**, **emotional eating < −1.85**, **cognitive restraint > +4.37** (모두 mean-centered)에서 유의. ⚠️ 역시 기저 평균이 보충자료에만 있어 **원 점수 절단값으로 환산 불가**.
- **방향**: 충동성·정서적 섭식이 **낮고** 인지제한이 **높은** 사람에서 active가 sham보다 interference가 작다 = **수행 개선**(Figure 5b–d). 저자 표현으로는 "**lean phenotype을 닮은 프로파일**"에서만 이득이 나온다.

**(3) Word-Color Stroop — 전부 무유의** (모든 상호작용 p ≥ 0.177; YFAS p=0.212, BES p=0.308, BIS p=0.211, uncontrolled eating p=0.908, emotional eating p=0.177, cognitive restraint p=0.860).
- ⚠️ **내적 불일치(Table 3)**: Color Stroop의 BIS 행이 **ΔR² = 0.133**으로 인쇄돼 있는데 같은 행이 p = 0.211, 95% CI [−0.006, 0.026]이다. p가 0.2인 항이 분산의 13.3%를 추가 설명할 수는 없다 — **ΔR² 오타로 보이며 그대로 인용 금지.**

**저자의 기전 해석(검증되지 않은 사후 설명)**
- 저열량 음식 cue는 OFC·reward 회로를 **덜** 동원하므로 조절 여지가 남아 있고, 고열량 cue는 이 집단에서 salience가 커 OFC 활성·interference가 이미 높아 조절이 어렵다. YFAS가 높은 사람에서는 자극이 **고열량 cue의 salience를 오히려 증폭**했을 수 있다.
- **state dependence**: 전원이 **4시간 공복 상태**에서 검사받았고, 공복은 reward 영역 활성과 고·저열량 모두에 대한 주의편향을 높인다 → 양 범주의 salience가 동시에 올라가 OFC의 인지 부하가 커지고 단회 tDCS의 조절 여지가 줄었다는 해석.
- 즉 저자 결론은 "**OFC tDCS 효과는 trait- 및 state-의존적**"이다. ⚠️ 이 결론 자체가 18개 비보정 상호작용 위에 서 있다.

### 선행 연구(비만 아닌 집단)와의 대조
- **직접 대조군이 되는 원전**: Ouellet 2015(J Psychiatr Res)은 **동일한 anodal OFC 프로토콜**로 건강인에서 IGT 의사결정과 Color Stroop 충동통제 개선을 보고했고, 좌·우 OFC 간 차이도 없었다. Moro 2023(Front Behav Neurosci)은 OFC tDCS가 **delay discounting**을 줄였다. Danon 2025(J Affect Disord)은 좌 OFC tDCS가 기분장애 환자의 의사결정을 개선했다. ⚠️ **이 세 원전은 모두 이 위키에 페이지가 없다** — OFC tDCS 라인의 양성 선행 근거가 위키에 비어 있으므로, 본 null을 맥락 없이 읽을 위험이 있다.
- Ruffolo의 핵심 주장: **건강인·기분장애에서 재현된 효과가 비만에서는 전이되지 않는다.** 저자는 trait/state 설명만으로는 IGT·Word-Color Stroop의 null을 설명할 수 없다고 명시하고, 추가 기전으로 다음을 든다.
  - **비만 자체의 OFC 변화**: 회백질↓·총 용적↓·신경활동 조절이상. 특히 같은 lab의 동물 연구(Seabrook 2023, *Nat Neurosci* — "Disinhibition of the OFC biases decision-making in obesity")는 비만이 **OFC 과흥분(hyperexcitability)**을 유발함을 보였다 → **anodal(흥분↑) 자극이 애초에 맞는 극성인지 의심**해야 하고, 저자는 **cathodal로 흥분–억제 균형 회복**을 대안으로 제시한다. ⚠️ Seabrook 2023도 위키에 페이지 없음(ingest 가치 높음 — Borgland lab 원전이자 본 null의 기전 해석 축).
  - **반구 비대칭**: right brain hypothesis(Alonso-Alonso & Pascual-Leone 2007, JAMA)에 따르면 우 전전두 저활성이 과식·억제결손에 기여 → 좌측 표적이 가장 손상된 영역을 비껴갔을 가능성. 우측 또는 양측 montage 제안.
  - **용량·세션**: 단회 anodal로는 부족하고, **다회기**가 누적 after-effect로 효능을 높이며(다회기 tDCS가 단회보다 갈망·섭취에 큰 효과), **유산소 운동·인지훈련 병용**이 효과를 키운다는 근거를 인용.
- **갈망 축의 표적 분리**: dlPFC tDCS가 갈망을 줄인다는 문헌과 달리 본 연구는 OFC 자극으로 갈망을 바꾸지 못했다. 저자 해석은 **회로 분업**이다 — medial OFC는 cue의 주관적 가치를 부호화하고 **dlPFC가 맥락에 따라 그 신호를 조절**하므로(dlPFC 자극 시 OFC 갈망 관련 활성 감소가 관찰됨), 갈망 조절에는 **dlPFC–OFC 통합 회로**가 필요하고 OFC 단독 자극은 불충분하다. → 이 위키의 [[jeong-2024-efficacy-of-transcranial-direct|Jeong 2024]]·[[perri-2021-transcranial-direct-current-stimulation|Perri 2021]](둘 다 dlPFC)과 **표적이 다르므로 직접 모순은 아니지만, "prefrontal tDCS = 갈망↓"라는 거친 일반화는 본 연구로 반증된다.**
- **"효과는 trait에 의존한다"는 공통 결론, 방향은 반대**: [[beaumont-2022-modulating-eating-behavior-with|Beaumont 2022]] 메타분석은 **eating-behavior trait이 있는 집단(frequent craver·binge·PWS)에서만** small–moderate 효과가 나고 건강인은 무반응이라고 정리한다. Ruffolo의 moderation은 **정반대 방향** — trait 부하가 큰 사람(고 YFAS)에서 **악화**, trait 부하가 낮은 "lean-like" 프로파일에서 개선. ⚠️ 표적(dlPFC vs OFC)·결과(갈망/섭취 vs Stroop interference)가 달라 직접 비교는 제한되지만, **"trait 있는 사람을 골라 자극하면 더 듣는다"는 stratification 전제를 그대로 OFC에 적용하면 안 된다**는 경고로는 유효하다.

### 한계

**저자가 명시한 한계 (저자 표현 그대로)**
1. **단회 자극이 비만 집단의 신경 흥분성을 조절하기에 불충분**할 수 있다 — 지속 효과엔 반복 세션이 필요. 더해 동물 전기생리에서 비만이 **OFC 과흥분**을 유발하므로 "**anodal tDCS가 이 맥락에서 이상적이지 않을 수 있다**"고 직접 적고 **cathodal 탐색**을 권고.
2. **OFC 활성 자체를 측정하지 않았다** — 개인별 전기장 모델링도 없어 **자극의 범위·일관성을 확인할 수 없다**. 향후 신경영상 + 개인 모델링 결합 필요.
3. **표본의 대다수가 여성**(54/60) — 성별 일반화 불가, 균형 모집 필요.
4. **참가자 맹검을 공식 평가하지 않았다** — 다만 아무도 배정을 알았다고 보고하지 않았고 동일 파라미터 선행 연구에서 맹검이 유효했으므로 기대효과 편향 가능성은 낮다고 주장.

**본 페이지에서 추가로 짚는 한계**
5. **Single-blind + 평가자 = 자극 투여자 동일인**. 가장 교정 가능한 설계 결함인데 교정되지 않았다. 사용자 lab의 복제·확장 시 **double-blind + 평가자 분리**는 타협 대상이 아니다.
6. **검정력이 f = 0.35(≈대효과)에만 맞춰져 있고, 1차·2차 결과에 95% CI가 전혀 없다.** 따라서 이 논문은 "효과가 없다"를 보인 것이 아니라 "**대효과가 없다**"를 보였다. η² 값(time×group 0.000–0.041)은 소효과 가능성을 배제하지 못한다. null을 인용할 때 반드시 이 구분을 붙일 것.
7. **다중비교 미보정 + 사후 moderation**. 18개 상호작용, 보정 없음, ΔR² 1.2–2.8%. 더해 조절변수 6개가 서로 강하게 상관하는 섭식 trait 척도들(BIS/BES/YFAS/TFEQ 3축)이므로 독립 검정 18회라는 가정도 성립하지 않는다.
8. **이상치 제거가 사후적이고 결과별 n이 비공개**. 기저 수행 기준 Tukey box plot 제거로 df가 54–58에서 흔들리는데, 어느 결과에서 몇 명이 빠졌는지 알 수 없다. 1차 결과에서의 제외는 특히 민감하다.
9. **과제 민감도**: Word-Color Stroop interference가 규준[35]보다 현저히 커 "바닥" 쪽에 몰려 있고, IGT의 SD가 평균을 압도한다. **과제가 단회 자극의 작은 변화를 담아낼 해상도를 가졌는지 자체가 미검증**이다. 반면 모든 과제에서 **거대한 연습/시간 효과**(RT η² 0.34–0.57, SSRT η²=0.329, IGT η²=0.180)가 나왔으므로 **pre-post 반복 측정 자체가 효과 추정의 주 잡음원**이다.
10. **1차/2차 결과의 사전등록 일치 여부 미확인**. 논문은 NCT04218383만 제시하고 registry의 primary outcome 기재와 본문 기술이 동일한지는 밝히지 않는다. 또 **Stop Signal Task를 "control task"로 규정한 것이 사전 규정인지 사후 재분류인지 본문으로는 판정 불가**(Table 1에는 다른 결과와 동등하게 실려 있다).
11. **공복 4시간 고정 = state를 한 점에 묶었다.** 저자 스스로 state dependence를 핵심 해석으로 쓰는데, 설계에는 prandial state 조건이 하나뿐이어서 그 가설을 검증할 수 없다(사후 설명으로만 남는다).
12. **인쇄값 불일치 3건**(SSRT 본문 vs Table 1/Figure 4; RT low-calorie words의 F; Color Stroop BIS의 ΔR²) — 위 각 절의 ⚠️ 참조. 임의 해결하지 않았다.

## 관련 페이지
- [[concept-transcranial-electrical-stimulation]] — **tES hub. 반대 방향 증거로 반드시 올려야 할 페이지.** 현 hub의 식욕 절은 "DLPFC tDCS → food craving↓"로 구성돼 있는데, 본 연구는 **OFC 표적·단회에서 갈망·인지통제 모두 null**이고 갈망 감소가 **sham에서도 동일하게** 나타났다. hub의 "효과는 modest·brain-state 의존·sham 맹검 어려움"이라는 한계 서술의 가장 강한 1차 사례.
- [[concept-orbitofrontal-cortex]] — **OFC hub에 비침습 자극 항목이 없다.** 본 연구가 그 공백을 채운다(인간 OFC를 tDCS로 조절하려는 첫 비만 RCT). 동시에 Borgland lab 동물 데이터의 **OFC 과흥분** 논지가 "anodal이 맞는 극성인가"라는 질문을 OFC hub에 추가한다.
- [[concept-prefrontal-cortex-feeding]] — **합치.** 이 hub의 명제("PFC는 brake와 drive 양방향, 부호를 정하는 것은 출력 경로이며 anodal dlPFC 일변도 프로토콜은 brake 결손군을 전제한다")를 본 null이 임상에서 지지한다. 특히 "**PFC 과활성군에는 하향 조절이 맞을 수 있다**"는 hub의 가설과 Ruffolo의 **cathodal 제안**이 같은 결론에 도달한다.
- [[jeong-2024-efficacy-of-transcranial-direct]] — **직접 대조(설계 수준의 반증).** Jeong은 **sham 없는 open-label 단일군 pre-post**로 G-FCQ-T 81.3→59.0(p=0.004)·YFAS 29.4→17.3(p=0.001)을 보고했다. Ruffolo에서는 **sham군도 FCQ-T가 유의하게 떨어졌다**(time 주효과 p<0.001, η²=0.194; time×group p=0.562) → Jeong이 관찰한 변화의 상당 부분은 **대조군 없이는 치료효과로 귀속될 수 없다**. 표적(dlPFC vs OFC)·세션 수(10 vs 1)가 달라 효능 자체의 모순은 아니지만, **갈망 결과변수의 비특이적 감소**라는 해석 위험을 Jeong 페이지에 반드시 붙여야 한다.
- [[beaumont-2022-modulating-eating-behavior-with]] — **방향 충돌.** Beaumont의 핵심 교훈은 "**trait 있는 사람(frequent craver·binge)에서만 효과**"인데, Ruffolo의 탐색적 moderation은 **고 YFAS에서 악화 / lean-like 프로파일에서 개선**으로 반대 방향이다. 어느 쪽도 확정적이지 않다는 점(한쪽은 메타의 하위군, 한쪽은 비보정 상호작용)이 오히려 **stratification 가설 자체가 아직 미해결**이라는 결론을 준다.
- [[saeki-2022-a-systematic-review-on]] — **부분 합치.** "uniform 프로토콜이 아니라 precision neuromodulation이 필요하다"는 Saeki의 결론을 본 null이 강화한다. 단 Saeki가 검토한 14 RCT가 **전부 dlPFC**였다는 점이 본 연구로 명확한 공백으로 드러난다(OFC 표적 비만 RCT = 본 연구가 처음).
- [[antal-2022-non-invasive-brain-stimulation-and]] — **합치.** IFCN consensus의 "효과는 brain-state·baseline·파라미터·병용훈련 의존, 만능 프로토콜 없음"을 본 연구가 그대로 재현한다(공복 state 고정, 단회 용량, 병용 없음 → null).
- [[concept-food-addiction]] — **YFAS가 자극 반응의 방향을 뒤집는 조절변수로 등장한 첫 사례**(본 위키 내). food addiction 증상이 많을수록 자극이 고열량 cue interference를 **키웠다**(84th pct b=0.144, p=0.023) — "중독 표현형을 골라 자극하면 더 듣는다"는 직관의 반례 가설. ⚠️ 비보정 탐색 결과임을 함께 적을 것.
- [[hone-blanchet-2014-overlap-of-food-addiction]] — YFAS 기반 FA 구성개념의 타당성 논의 축. 본 연구는 YFAS(원판 25문항·증상 수 0–7 추정)를 **자극 반응 예측자**로 쓴 사례이며, FA 척도가 치료 반응 층화에 쓰일 수 있는지라는 새 질문을 던진다.
- [[concept-compulsion]] — **설계 교훈이 겹친다.** Lüscher/Janak 틀의 "강박은 집단 평균이 아니라 개체 분류이며 평균만 보는 설계로는 검출되지 않는다"가 본 연구에서 그대로 재현됐다 — 저자가 반복해 적은 "significant individual variability"가 집단 평균 null 밑에 깔려 있다. 다만 Ruffolo는 처벌-저항 같은 **행동 기준** 대신 자기보고 척도(YFAS)로 개체를 나눴고, 그 결과가 비보정 상호작용에 머물렀다 → compulsion 페이지가 권하는 조작적 정의의 필요성을 역으로 입증.
- [[concept-cue-reactivity]] — **결과변수 설계 경고.** 고열량 vs 저열량 Food Stroop interference를 cue reactivity 지표로 쓸 때, 본 연구는 (ⅰ) 고열량 조건이 **더 포화돼 조절 여지가 작고**, (ⅱ) 공복 state가 양 범주의 salience를 함께 올리며, (ⅲ) **갈망 지표는 개입 없이도 떨어진다**는 세 가지 제약을 동시에 보여준다.
- [[concept-inhibitory-control-demand]] — **긴장 관계.** 이 개념은 craving↑ → 제어 부하↑ → dlPFC·ACC 활성↑을 전제로 VR craving-provocation을 개인별 제어역량 측정·tDCS 표적화에 쓰자고 제안한다. Ruffolo는 **제어 부하가 높을 것으로 예상되는 쪽(고 YFAS·고열량 cue)에서 자극이 오히려 역효과**였음을 시사하므로, "부하가 큰 사람을 더 세게 자극한다"는 운용 규칙을 그대로 쓰면 위험하다.
- [[concept-digital-therapeutics]] — **DTx·electroceutical 임상 라인의 음성 대조.** 사용자 lab 프로토콜에 주는 최소 요건 세 개: double-blind + sham arm, 다회기 용량, 병용 모듈(인지훈련·운동). 특히 **단일군 pre-post로 얻은 개선치를 효능으로 보고하지 않는다**는 규칙.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 사용자 lab의 5 신경행동 표현형 틀. Ruffolo의 moderation은 "표현형별로 자극 **방향이 뒤집힐 수 있다**"는 가설을 임상 데이터로 제기한 것이라, Cue-evoked(dlPFC hypoactive) vs Restraint(제어 과동원) 구분에 **극성(anodal/cathodal) 선택**이라는 설계 차원을 추가한다.
- [[barbosa-2022-aberrant-impulse-control-circuitry]] — **대조되는 접근.** Barbosa/Halpern은 vmPFC→NAc shell 충동조절 회로를 **개인별 biomarker로 매핑한 뒤 폐루프 NAc-shell DBS**로 자극해 LOC eating을 줄였다. Ruffolo는 **biomarker 없이 템플릿 좌표·open-loop·피질 표면 자극**으로 접근해 null이었다 — "표적 검증과 폐루프 여부가 결과를 가른다"는 대비의 양 끝.
- [[nho-2026-human-orbitofrontal-neural-activity-is]] — **OFC 신호 기반 접근의 상위 버전.** amOFC low-gamma를 증상 biomarker로 쓰고 자극 효과를 그 biomarker로 검증한 설계와 비교하면, Ruffolo의 "OFC 활성 자체를 측정하지 않았다"는 한계가 왜 치명적인지 분명해진다. 저자 권고(신경영상 + 개인별 e-field 모델링)가 가리키는 방향이 바로 이 쪽.
- [[concept-effort-based-decision-making]] — IGT가 본 연구의 2차 결과. 양 군 모두 개선(η²=0.180)하고 군간 차 없음 → **가치·비용 계산 과제의 반복 측정은 연습효과가 지배**한다는 실무 경고.
- [[concept-emotional-eating]] — TFEQ-R18 emotional eating이 저열량 조건의 유의 조절변수(b=0.039, p=0.014)이자 고열량 조건의 경계 조절변수(p=0.058). 정서적 섭식이 **낮을 때** 자극 이득이 나타났다 — 정서적 섭식을 표적 인구로 보는 통상 전략과 반대 방향의 (미확정) 신호.
- [[concept-temporal-interference-stimulation]] — 본 연구의 구조적 한계(OFC 깊이 vs tDCS 초점성, 템플릿 기반 montage, 반구 횡단 전류)가 TI 같은 **심부·고초점 비침습 자극**을 필요로 하는 이유를 임상 데이터로 제시한다.
