---
title: 뇌심부자극술 (Deep Brain Stimulation, DBS)
type: concept
created: 2026-06-01
updated: 2026-12-14
aliases: [DBS, deep brain stimulation, 뇌심부자극, 침습 신경자극]
---

> [!takeaway] 연구 방향 관점의 핵심
> DBS는 비만·섭식장애 치료 스펙트럼의 **침습(invasive) electroceutical 끝**이다. 표적이 곧 회로 가설이다 — **hypothalamus(LHA/VMH)=homeostatic·energy expenditure 축**, **NAc/ventral striatum=hedonic·reward·loss-of-control 축**. 사용자가 동물·세포에서 분해하는 [[concept-need-motivation-pleasure-utility|NMPU]] 회로가 인간에서 "전극으로 켜고 끌 수 있는 표적"으로 환원되는 장(場)이다. 핵심 교훈: **20년 인간 사례를 모아보면 hypothalamus DBS는 체중 감량에 비일관적(때로 체중 증가·정동 부작용)인 반면 NAc DBS가 더 유망**했고, 이 흐름이 [[concept-responsive-neurostimulation|폐루프 rDBS]]·[[concept-digital-therapeutics|DTx]]로 수렴한다. 부작용(정동·불안·조증)은 hypothalamus가 섭식 회로이자 limbic system hub임을 역설적으로 증명한다.

# 뇌심부자극술 (Deep Brain Stimulation, DBS)

## 한 줄 요약
정위(stereotactic) 수술로 뇌 심부 핵에 전극을 영구 이식하고, 피하 자극기(IPG)로 만성 전기자극을 주는 가역적·조절가능(adjustable) 신경조절. 파킨슨·진전·근긴장이상에서 확립됐고, 비만·섭식장애·중독·강박·우울에는 대부분 **case report/small series 수준의 연구 단계**. 자극은 보통 양측·고주파(~130–185 Hz)지만, 표적·목적에 따라 저주파(40–50 Hz)·맞춤 파형도 사용.

## 핵심 내용

### 비만·섭식 표적과 회로 논리
| 표적                  | 회로 가설                                     | 대표 인간 연구                                                                                                                                                                                          | 관찰된 효과                                     |            |
| ------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ---------- |
| **LHA** (lateral hypothalamus)    | "feeding center"; 식욕·motivation·에너지소비 hub | [[whiting-2013-lateral-hypothalamic-area-deep]], [[whiting-2019-deep-brain-stimulation-of]] (1차 비만), [[franco-2018-assessment-of-safety-and]] (Prader-Willi)                                      | RMR(휴식대사율) 16–28%↑; 체중은 비일관(PWS에선 오히려 증가)  |            |
| **VMH** (ventromedialhypothalamus)   | "satiety center"; SF1·thermogenesis       | [[hamani-2008-memory-enhancement-induced-by]] (ventral hypothalamus, n=1), Wilent 2010(공황발작)                                                                                                                   | 식욕 변화 미미·정동 부작용; 이후 비만 trial 중단            |            |
| **NAc** (nucleus accumbens)       | hedonic·reward·"wanting"; addiction 유사    | [[harat-2016-nucleus-accumbens-stimulation-in]], [[tronnier-2018-massive-weight-loss-following]], [[rezai-2018-feasibility-of-nucleus-accumbens]], [[mantione-2010-smoking-cessation-and-weight]] | 사례에서 큰 체중 감소(8.8–32% BMI↓)·craving↓; 가장 유망 |            |
| **NAc shell (폐루프)** | LOC eating 직전 저주파 biomarker               | [[wu-2022-local-accumbens-in-vivo]], [[barbosa-2022-aberrant-impulse-control-circuitry]]                                                                                                          | [[wu-2022-local-accumbens-in-vivo]]는 마우스 기계론 연구이고, 인간 결과는 pilot n=2에서 6개월 LOC −80%/−87%·체중 −5.9/−8.2 kg([[shivacharan-2022-pilot-study-of-responsive-nucleus]]; 프로토콜 [[wu-2020-brain-responsive-neurostimulation-for-loss]]) → [[concept-responsive-neurostimulation\|rDBS]]로 분기 |

### 자극의 기전 — 표적·주파수 의존
- **LHA**: 고주파가 **에너지소비(RMR/SEE)↑**를 유발(식욕 억제보다 대사 축) — [[whiting-2019-deep-brain-stimulation-of]]에서 RMR 16–20%↑가 야간 수면대사까지 지속. 정확한 contact·최대 내약 전압이 주파수보다 중요.
- **NAc**: 보상·craving 회로 조절. core(전, "wanting") vs shell(중, "liking")·medial vs lateral shell이 기능적으로 분리되며, 자극 timing(식이 전/중)이 효과를 좌우.
- **D2 의존**: 설치류에서 NAc shell DBS의 고지방 섭취 억제는 D2R 길항제로만 차단(D1 아님), diet-induced obese에서만 효과적 — 비만 상태 특이성.
- **주파수**: LHA는 고주파→체중감소/저주파→food hoarding, VMH는 그 반대로 보고되는 등 표적별 frequency-response가 상반.

### 안전성·부작용 (hypothalamus 표적의 역설)
hypothalamus는 섭식 핵이자 limbic system hub여서 자극이 강한 정동·자율신경 반응을 부른다:
- **VMH/ventromedial 자극**: 공황발작·불안(Wilent 2010), 복합 음성정동(수치·슬픔·공포; [[parvizi-2022-complex-negative-emotions-induced]]), déjà vu·기억 현상([[hamani-2008-memory-enhancement-induced-by]]).
- **LHA 자극**: 온감·오심·불안(전압의존, 가역), [[franco-2018-assessment-of-safety-and]]에서 조증 증상 2/4명.
- **NAc**: 비교적 양호(수면장애 정도). 단 [[rezai-2018-feasibility-of-nucleus-accumbens]]에서 자살 1명(저자들은 DBS 무관 판단, 고도비만·정신과 동반질환의 기저 위험 강조).
- **공통**: 출혈·감염·전극 파손 등 수술 위험; 모집 난항(난치 비만에서 침습 수용도 낮음).

### 역사·궤적
1. **lesioning → DBS**: 과거 hypothalamus 절제(hypothalamotomy)에서 가역적 자극으로 전환.
2. **우연 발견**: 다른 적응증(OCD·우울) NAc DBS에서 금연·체중감소가 부수적으로 관찰([[mantione-2010-smoking-cessation-and-weight]], [[tronnier-2018-massive-weight-loss-following]]) → 비만 표적 가설.
3. **hypothalamus pilot**: LHA([[whiting-2013-lateral-hypothalamic-area-deep]])·VMH가 시도됐으나 비일관.
4. **NAc 부상 + 폐루프 전환**: 동물·인간 biomarker 연구([[wu-2022-local-accumbens-in-vivo]], [[barbosa-2022-aberrant-impulse-control-circuitry]])가 상시 자극의 한계(습관화)를 보이며 [[concept-responsive-neurostimulation|responsive DBS]]로 수렴.
5. **경제성·비침습화**: 비용효과 모델([[mahajan-2022-can-responsive-deep-brain]])과 비침습 심부자극(temporal interference 등) 논의.

## 관련 페이지
- [[concept-responsive-neurostimulation]] — DBS의 폐루프 진화형(biomarker 검출 시에만 자극).
- [[concept-vagus-nerve-stimulation]] — electroceutical의 말초(미주/gut-brain) 자매 modality(침습 중추 표적과 대비).
- [[concept-nucleus-accumbens]] · [[concept-lateral-hypothalamus]] · [[concept-ventromedial-hypothalamus]] — 핵심 표적 핵.
- [[concept-hypothalamic-obesity]] — DBS가 시도되는 난치 비만 표현형(craniopharyngioma·PWS).
- [[concept-loss-of-control-eating]] — NAc 폐루프 DBS의 표적 행동.
- [[concept-digital-therapeutics]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] — electroceutical/neuromodulation을 비만 치료 스펙트럼에 두는 사용자 lab 관점.
- [[person-whiting-donald]] — LHA DBS for obesity 임상 주도.
- [[person-halpern-casey]] — NAc 폐루프 DBS 개척.
- [[dupre-2015-deep-brain-stimulation-for]] · [[formolo-2019-deep-brain-stimulation-for]] · [[roh-2021-deep-brain-stimulation-for]] — 표적별 종합 리뷰.
- [[contreras-lopez-2022-effectiveness-of-deep-brain]] · [[hsu-2022-effectiveness-of-deep-brain]] · [[dassen-2023-could-deep-brain-stimulation]] — 체계적 고찰(효능 정량).
- [[yuen-2022-deep-brain-stimulation-for]] — 중독 DBS([[concept-food-addiction|food addiction]] 인접).
- [[overview-appetite-energy-homeostasis]] — 큰 그림(임상 축).
- [[luscher-2021-consolidating-the-circuit-model-for]] · [[concept-drug-evoked-synaptic-plasticity]] — **"광유전학에서 착안한 DBS" 3원칙**: ① 고주파 연속이 아닌 **간헐·저주파**, ② **D1R 길항제 병용**(전기자극은 도파민도 함께 방출시키므로), ③ 자극 중에만이 아니라 **지속되는 효과**. 저주파 DBS+SCH 23390이 광유전 depotentiation과 동등하게 locomotor sensitization을 역전(Creed 2015); 쥐 OFC >100 Hz DBS가 morphine CPP 소거 촉진·재발 차단(Fakhrieh-Asl 2020) (Annu Rev Neurosci 2021).
- [[shivacharan-2022-pilot-study-of-responsive-nucleus]] — 인간 NAc 폐루프 DBS first-in-human pilot(n=2, 6개월).
- [[wu-2020-brain-responsive-neurostimulation-for-loss]] — 그 pilot의 임상 프로토콜(NCT03868670, "BITES").
- [[wu-2018-closing-the-loop-on]] — 마우스 NAc delta-triggered RNS 원전(폐루프 개념의 전임상 근거).
- [[parker-2022-appetitive-mapping-of-the-human]] — 수술 중(급성·open-loop) NAc 자극이 용량의존적 기분 상승을 유발한 매핑.
- [[choi-2025-brain-activity-associated-with-breakthrough]] — 이식 전극으로 약물(tirzepatide) 반응을 읽은 n=1 biomarker 사례.
- [[de-vrind-2019-effects-of-gaba-and]] — LHA DBS 에너지 소비 축의 세포 후보. 마우스 [[concept-lh-gabaergic-neurons|LH GABA]](Vgat)·LepR 활성 → 체온↑·체중↓, Vgat는 운동↓에도 체온↑ (Obesity 2019, Adan lab).
- [[jo-2026-non-invasive-high-precision-and]] — omTIS가 정밀도 벤치마크로 삼는 침습 DBS의 비침습 대안 시도.
- [[dai-2026-chemogenetic-neuromodulation-for-refractory]] — 전기자극이 못 하는 **세포형 특이적** 신경조절의 첫 인간 적용(난치성 간질 3명)
- [[concept-chemogenetics-dreadd]] — 화학유전학 방법론 hub(DBS와의 분업·한계 비교)
