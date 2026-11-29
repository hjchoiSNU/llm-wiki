---
title: GLP-1 신경보호·신경퇴행 repurposing
type: concept
created: 2026-07-09
updated: 2026-11-29
aliases: [GLP-1 neuroprotection, GLP-1RA 신경보호, incretin repurposing, GLP-1 알츠하이머, GLP-1 파킨슨]
---

> [!takeaway] 연구 방향 관점의 핵심
> GLP-1 작용제는 **당뇨·비만 밖에서도 뇌를 보호**할 수 있다는 가설군. 전임상에서 β-amyloid·tau·신경염증·인슐린저항·시냅스 손실을 다면적으로 개선하고, 관찰연구에서 **치매·AD 발생 감소** 신호가 축적됨. **그러나 2026년 결정적 3상 [[cummings-2026-efficacy-and-safety-of-oral|EVOKE/EVOKE+]](경구 세마글루타이드, n=3,808)가 초기 AD에서 임상 종점 완전 음성으로 조기 중단** — [[edison-2026-liraglutide-in-mild-to-moderate|liraglutide ELAD]]의 1차 음성과 합쳐 **증상성 AD에서 GLP-1RA의 임상 이득은 현재 확립되지 않았다**. 핵심 긴장: **관찰연구 양성(HR↓) vs RCT 음성**, 그리고 **바이오마커(tau·염증)는 움직이나 인지는 그대로**인 해리. 기전 쪽에선 [[du-2026-oral-glp1-receptor-agonist-promotes|뇌투과 GLP-1RA(OHP2)]]가 sema 실패를 **뇌 도달 부족**으로 재해석하며 성상교세포 대사 표적을 제시. 사용자 lab에는 **비만-당뇨를 넘는 뇌 효과**라는 확장축을 주되, 근거 성숙도는 **전임상 강함 / 임상(증상기) 음성 / 관찰 양성이나 인과 아님**으로 냉정히 구분.

# GLP-1 신경보호·신경퇴행 repurposing

## 정의·범위
[[concept-glp-1|GLP-1]] 수용체 작용제(GLP-1RA)를 대사질환이 아닌 **신경퇴행성 질환(알츠하이머·파킨슨) 치료로 재목적화(drug repurposing)**하려는 연구 흐름. GLP-1R가 인간 뇌(대부분의 cortex·간뇌·brainstem 등; 인간 부검에서는 **frontal cortex 최대, OFC·cerebellum 미검출**)에 발현하고, 소분자·펩타이드가 CNS 표적을 약역학적으로 engage한다는 점에 근거. 다만 이 '인간 발현' 근거는 층위(부검 조직·단일세포·기능영상)마다 강도와 결론이 달라 아래 '인간 뇌 GLP-1R 근거의 등급' 절에 정리했다.

## 전임상 근거(주로 마우스 AD 모델)
- 기억 개선·시냅스 손실 방지.
- **β-amyloid·tau 응집 감소**, tau 인산화 억제(PI3K/Akt/**GSK3β** 경유).
- 신경염증·**microglia 활성**·산화스트레스 감소.
- **뇌 인슐린 신호 개선**(IRS-1 pS616 상향 완화) — 뇌 인슐린저항이 amyloid–tau를 잇는 고리라는 가설.
- 신경발생(치상회)·신경돌기 성장 촉진.

## 인간 뇌 GLP-1R 근거의 등급 (이 위키 안의 자료만)

| 층위 | 무엇을 보였나 | 한계 | 출처 |
|---|---|---|---|
| 인간 부검 조직 | GLP-1R mRNA가 대뇌 cortex 전반에 존재(**frontal cortex 최대**), 간뇌(thalamus·hypothalamus PVN)·hippocampus·교뇌는 **중등도**, medulla는 낮음, **OFC·cerebellum는 무발현**. 리간드인 **GLP-1 펩타이드 단백은 frontal 최대·hypothalamus 최소** | IHC n=30 / RT-PCR n=10(27–60세) / western n=10의 반정량, 통계검정 미보고, **ΔCt 방향 표기가 통상 규약과 반대**(Just-Accepted proof) | [[gupta-2021-glucagon-like-peptide-1-and\|Gupta 2021]] |
| 인간 단일세포 | AD hippocampus에서 평활근·성상교세포·상의세포·OPC에 GLP-1R | 소수 데이터셋, AD 조직 | [[sabbagh-2026-repurposing-glucagon-like-peptide-1\|Sabbagh 2026]] |
| 인간 cortex(AD) | 전두cortex·SEA-AD에서 **성상교세포 GLP-1R 상승** | AD 조건 특이(보상성 상향조절), 기능 미검증 | [[du-2026-oral-glp1-receptor-agonist-promotes\|Du 2026]] |
| 인간 hypothalamus | POMC 뉴런의 `GLP1R` 발현 확인(마우스 POMC보다 낮음) | 발현 수준만, 인과 없음 | [[takacs-2026-transcriptome-profiling-of-human-hypothalamic\|Takács 2026]] |
| 인간 기능 | GLP-1RA가 음식 cue 뇌반응 변화(fMRI) | 수용체 위치를 직접 보여주지 않음 | [[bae-2019-glucagon-like-peptide-1-receptor\|Bae 2019]] |

> ⚠️ 즉 "인간 뇌에 GLP-1R가 있다"는 성립하지만, **어느 부위·어느 세포**인지는 층마다 결론이 다르다. 특히 [[gupta-2021-glucagon-like-peptide-1-and\|Gupta 2021]]의 종특이 소견에 주의: 인간 hypothalamus에 GLP-1R가 **없는 것은 아니고(중등도, PVN·hippocampus는 설치류–원숭이–인간 간 보존)**, 다만 **최대 발현부가 동물의 hypothalamus가 아니라 인간에서는 frontal cortex**이고 인간 cortex 발현 자체가 rat·비인간 영장류에서 보고되지 않은 이탈이다. 동물 기반 'hypothalamus 중심' 프레임을 인간 근거로 곧장 옮길 수 없다는 뜻이다.

## 임상 근거(축적 중)

### RCT
| 약물 | 질환 | 핵심 신호 | 출처(본 위키) |
|---|---|---|---|
| **semaglutide(경구)** | **초기 증상성 AD** | **1차 CDR-SB·모든 2차 음성 → 조기 중단(n=3,808)**; 단 CSF p-tau·총tau·neurogranin·YKL-40 5–10%↓, GFAP↑ | **[[cummings-2026-efficacy-and-safety-of-oral]] (EVOKE/EVOKE+, Lancet 2026)** |
| liraglutide | 알츠하이머(비당뇨) | 1차 FDG-PET 음성; 2차 인지(ADAS-Exec)·탐색 뇌위축 유리(더 큰 EVOKE에서 미재현) | [[edison-2026-liraglutide-in-mild-to-moderate]] (ELAD, Nat Med 2026) |
| dulaglutide | T2DM | REWIND 인지저하 지연(n=9,901) | ELAD 인용 |
| liraglutide·semaglutide | T2DM | pooled 치매 발생 감소 | ELAD 인용 |
| exenatide·lixisenatide | 파킨슨 | 운동·비운동 증상 개선, 중단 후 12개월 유지 | ELAD 인용 |

> **RCT 음성 ↔ 관찰 양성 충돌**: 아래 실사용 역학은 치매·AD 위험 감소(HR 0.6–0.7)를 반복 관측하나, 전향적 **EVOKE/EVOKE+·ELAD RCT는 증상성 AD에서 임상 이득 없음**. → 관찰연구의 HR은 **잔여 교란·healthy-user bias**로 부풀려졌을 가능성이 크며, 인과 해석 금지. 단 두 갈래가 완전 모순은 아님: RCT는 **이미 증상이 있는 초기 AD**(늦은 표적)를, 코호트는 **무증상 대규모·장기 예방**을 봄 → "예방 창(window)" 가설은 아직 미검증으로 열려 있음.

> **메타분석 수준의 정리**([[nauck-2026-glp-1-receptor-agonists-and-next-generation|Nauck 2026]], Lancet 리뷰·문헌검색 2025-10-13): GLP-1RA는 **전체 치매 발생을 유의하게 줄였으나 AD·혈관성 치매를 따로 보면 유의차가 없었고**, 전향 시험 EVOKE에서는 진행 차이가 없었다. 즉 '치매 전체 ↓ / 질환별·전향적 ↔ 미확립'이라는 위 구도와 일치한다.
> ⚠️ **SGLT-2i는 방향이 갈린다**: 같은 메타분석에서 **SGLT2i는 치매 감소가 유의하지 않았다**([[nauck-2026-glp-1-receptor-agonists-and-next-generation|Nauck 2026]]) — 아래 실사용 역학 표의 **SGLT-2i AD ↓(HR ≤0.67)** ([[zhang-2025-real-world-observations-of-glp1|Zhang 2025]])와 충돌한다. 설계 층위(메타분석 vs 단일 EHR 코호트)·결과 정의(전체 치매 vs AD)가 다르므로 한쪽을 폐기하지 말고 병기한다. 따라서 "신경보호는 GLP-1 특이적이 아니라 대사-신경 축 공통"이라는 확장 해석은 **더 약한 근거** 위에 있다.

### 실사용 역학(real-world / EHR 코호트)
| 비교 | 결과 | HR | 출처 |
|---|---|---|---|
| 차세대 GLP-1RA(sema/tirze) vs 기타 항당뇨제 | **치매 ↓**·뇌졸중 ↓·사망 ↓ (PD·뇌출혈 무차) | 0.63 / 0.81 / 0.70 | [[lin-2025-neurodegeneration-and-stroke-after-semaglutide]] (JAMA Netw Open 2025, n=60,860) |
| GLP-1RA vs DPP-4i | **AD ↓** (liraglutide·semaglutide 유효) | ≤0.69 | [[zhang-2025-real-world-observations-of-glp1]] (Alz Dement 2025) |
| **SGLT-2i** vs DPP-4i | **AD ↓** (dapa/cana/empagliflozin) | ≤0.67 | 상동 |

> **주의**: 관찰연구는 잔여 교란·healthy-user bias·처방≠복약·biomarker 부재로 **인과 아님**. 파킨슨병은 역학에서 일관되게 무효과(초기 GLP-1RA의 PD RCT 신호와 대조).
> **SGLT-2i 확장**: [[zhang-2025-real-world-observations-of-glp1]]는 신경보호가 GLP-1 특이적이 아니라 **대사-신경 축(BBB 투과·autophagy·인슐린저항) 공통** 가능성을 시사. 단 이 기전 서술은 해당 코호트에서 **측정된 것이 아니라 저자의 사후 추정**이며(원 논문 페이지의 '기전 논의 (제안)' 절), 여기서의 'BBB 투과 높음'은 **DPP-4i 대비 상대 비교**다 — 아래 '임상 음성의 해석'이 말하는 **cortex·hippocampus 병리 표적까지의 도달 부족**과는 다른 층위의 주장이므로 혼동하지 말 것.

## 기전 가설(수렴점)
1. **뇌 인슐린저항 교정** — AD·PD 공통 병리; GLP-1R→cAMP-PKA·PI3K/Akt 신호가 이를 상류에서 개선.
2. **다표적성** — 단일 표적(항amyloid)과 달리 amyloid·tau·염증·대사를 동시에 건드림 → 저자들이 강조하는 "multitargeted approach".
3. **구조 보존** — 회백질·temporal lobe 위축 둔화가 임상 이득의 형태학적 상관일 가능성(donepezil·blarcamesine과 유사).
4. **성상교세포 대사 커플링(신규)** — [[du-2026-oral-glp1-receptor-agonist-promotes|Du 2026]]이 hypothalamus가 아닌 **cortex·hippocampus**를 겨냥해 본 결과, 이 부위의 GLP-1R는 **성상교세포 표면에 우세**하고 뉴런에는 소수였다(1차 분리세포 발현 순위: 성상교세포 > 미세아교세포 > hippocampal 뉴런 > cortical 뉴런). **AD(APP/PS1)에서는 성상교세포와의 공국재만 추가로 증가**하고 뉴런·미세아교세포는 무변화였으며, 저자들은 이를 대사 항상성 교란에 대한 **보상성 상향조절**로 보고 OHP2가 그 창을 이용한다고 해석한다. 이 축이 [[concept-astrocyte-neuron-lactate-shuttle|젖산 셔틀]]·H3K9 젖산화·지질 대사를 재건해 뇌 에너지 위기를 구제하며, 작동하려면 **BBB 투과**가 필요(수컷 마우스·Aβ 우세 모델 한정).
   ⚠️ **세포종류 귀속은 아직 미해결**: 같은 해 [[sabbagh-2026-repurposing-glucagon-like-peptide-1|Sabbagh 2026]]은 "CNS GLP-1R는 **우세하게 뉴런형** 발현 양상이며 성상교세포·(주로)희소돌기아교세포·내피·혈관평활근·일부 주피세포·일부 T세포에도 발현"이라 기술한다(단 같은 문단에서 인간 AD hippocampus 단일세포로는 평활근·성상교세포·상의세포·OPC 발현을 인정). [[gonzalez-rellan-2026-weight-loss-independent-actions-of|Gonzalez-Rellan 2026]]은 **뉴런**(조혈·내피 아님) GLP-1R 결손만으로 말초 GLP-1RA의 TLR 매개 염증 억제가 소실됨을 든다. 따라서 '성상교세포 우세'는 **부위(cortex·hippocampus)·종·모델 특이 소견**으로 읽고, hypothalamus·hindbrain 회로로 그대로 일반화하지 않는다.

## 임상 음성의 해석(왜 RCT가 실패했나)
- **뇌 도달 부족 가설**: 세마글루타이드·liraglutide는 지방산 수식으로 **BBB 투과가 제한적** → 말초·hypothalamus 위주 작용. [[du-2026-oral-glp1-receptor-agonist-promotes|Du 2026]]은 뇌투과형(OHP2)이 sema보다 우월함을 마우스에서 보이며, 임상 실패를 뇌 도달로 귀인. → 차세대 **CNS-침투 GLP-1RA** 설계 동기.
- **바이오마커–임상 해리**: EVOKE에서 CSF tau·neurogranin·YKL-40이 5–10% 감소했으나 CDR-SB는 불변 → GLP-1RA가 신경병리·염증에 실제 영향을 주지만 **증상기에는 궤적을 못 바꿈**(표적 병기·시점 문제). 대사 개선·체중감소가 인지보호로 전환되지 않음.

> [!warning] BBB 가설은 여러 후보 중 하나 — 위키 안의 반대 근거
> - **말초 GLP-1RA도 CNS에 신호가 닿는다**: [[concept-glp-1]]에 정리된 [[concept-tanycytes|tanycyte]] GLP-1R 매개 hypothalamus 수송(Imbernon 2022), 그리고 [[sabbagh-2026-repurposing-glucagon-like-peptide-1|Sabbagh 2026]]의 관찰 — "큰 분자(maridebart cafraglutide·albiglutide)도 제한적 침투에도 CNS FOS를 강하게 유발 → 접근 가능한 CNS GLP-1R가 미정의 세포간 경로로 신호를 중계". 같은 리뷰는 liraglutide·semaglutide·exenatide의 BBB 통과 자체는 전임상에서 보고됐다고 적는다. → '뇌에 전혀 못 간다'는 서술은 과장.
> - **배제되지 않은 대안**: 경구 sema의 **순환농도 부족**, **이미 진행된 병기**(예방 창 통과), **용량-반응 미확립**, 바이오마커-임상 연결 불확실, 최적 시점·기간 미상 — 모두 [[sabbagh-2026-repurposing-glucagon-like-peptide-1]]이 뇌 침투 제한과 **병렬로** 나열한다.
> - ⚠️ **뇌 투과형이 성공했다는 임상 근거는 아직 없다**: 파킨슨병에서 단기작용 exenatide·lixisenatide 세 시험은 운동기능 저하 둔화를 보였으나, **주 1회 exenatide와 뇌 투과형 pegylated exenatide(NLY01) 시험에서는 재현되지 않았다**([[nauck-2026-glp-1-receptor-agonists-and-next-generation|Nauck 2026]]). 위 '뇌 도달 부족 가설'(마우스 OHP2 기반, [[du-2026-oral-glp1-receptor-agonist-promotes|Du 2026]])은 이 임상 음성과 나란히 읽어야 하며, 투과성 개선만으로 효능이 따라오지 않는다는 반대 사례다.
> - **근거의 종(種)·투여경로 불일치**: [[du-2026-oral-glp1-receptor-agonist-promotes|Du 2026]]은 마우스에서 **경구(i.g.) OHP2 vs 피하(s.c.) 세마글루타이드**를 비교한 전임상이며, 저자 스스로 "더 높은 뇌 전달 효율이 AD 치료효과 향상으로 이어지는지는 추가 검증이 필요하다"고 명시한다. [[cummings-2026-efficacy-and-safety-of-oral|EVOKE/EVOKE+]](**경구** sema 14 mg) 실패의 직접 설명으로 쓸 수 없다.

## 방법론적 함정(해석 주의)
- **FDG-PET washout**: ELAD는 마지막 투약 3일 후 스캔 → 급성 대사 효과 배제, pilot(투약 유지)과 상반된 대사 결과의 주원인.
- **다중비교 미보정·검정력 부족**(attrition) → 2차·탐색 결과는 가설생성.
- 인구 다양성 부족(대부분 백인), 12개월로 disease-modifying 판정 불충분.

## 사용자 lab 연관
- [[concept-glp-1]]·[[kim-2025-mechanisms-of-glucagon-like-peptide]]: 뇌 GLP-1R 작용 기전 종합 — 신경보호 가설의 분자 배경.
- [[bae-2019-glucagon-like-peptide-1-receptor]]: GLP-1RA 인체 뇌 fMRI 효과 측정 선례(방법론 전이 가능).
- 함의: 사용자의 GLP-1 뇌 작용 연구가 **섭식 회로 → 인지·신경보호**로 외연 확장 가능. 단 근거 성숙도 명확히 구분.

## PD·ALS로의 확장 (Sabbagh 리뷰)
- **PD**: 전임상 다수 양성. **lixisenatide**(NEJM 2024, 156인) MDS-UPDRS 개선(+); 그러나 **최대·최장 phase 3 exenatide 주1회(194인·96주) 음성**. → AD와 동일한 "관찰/소규모 양성 vs 대규모 RCT 음성" 패턴.
- **ALS**: 전임상 무효, 임상은 **가속·악화 신호** → 치료로 부적합.
- 상세·근거지도: [[sabbagh-2026-repurposing-glucagon-like-peptide-1]] (Nature Aging 2026, Drucker·Holst·Cummings 등).

## 관련 페이지
- [[sabbagh-2026-repurposing-glucagon-like-peptide-1]] — **이 hub의 서술형 종합본**(AD·PD·ALS 근거·기전 총정리, Nature Aging 2026).
- [[fang-2025-glucagon-like-peptide-1-medicines]] — Drucker의 광역 리뷰: 신경퇴행 + **SUD·정신질환·발작·두통·뇌졸중**까지(Cell Rep Med 2025).
- [[cummings-2026-efficacy-and-safety-of-oral]] — **pivotal 3상 EVOKE/EVOKE+**: 경구 sema 초기 AD 임상 음성·조기 중단(Lancet 2026). 이 hub의 결론을 재편.
- [[edison-2026-liraglutide-in-mild-to-moderate]] — 정박 논문(ELAD phase 2b RCT); 1차 음성·2차 탐색 신호(EVOKE에서 미재현).
- [[du-2026-oral-glp1-receptor-agonist-promotes]] — 뇌투과 GLP-1RA(OHP2)의 성상교세포-뉴런 젖산·H3K9la 기전; "왜 sema RCT가 실패했나(뇌 도달)"의 기전적 대안(Cell Metab 2026).
- [[concept-astrocyte-neuron-lactate-shuttle]] — 성상교세포 대사 커플링이라는 신규 기전 축.
- [[lin-2025-neurodegeneration-and-stroke-after-semaglutide]] — sema/tirze 치매·뇌졸중·사망 ↓ 대규모 코호트(JAMA NO 2025); RCT 음성과 대비.
- [[zhang-2025-real-world-observations-of-glp1]] — GLP-1RA·SGLT-2i AD ↓ vs DPP-4i(Alz Dement 2025); RCT 음성과 대비.
- [[person-edison-paul]] — 이 연구 라인 총괄.
- [[concept-glp-1]] — 상위 호르몬·약리 hub.
- [[gupta-2021-glucagon-like-peptide-1-and]] — 인간 뇌 GLP-1R 분포(CNS engagement 근거).
- [[kim-2025-mechanisms-of-glucagon-like-peptide]] — 뇌 GLP-1R 신호 종합(사용자 lab).
- [[overview-next-gen-incretin-obesity-drugs-2026]] — 대사 응용 지형(대비축).
- [[dolgin-2026-brain-shuttle-biologics-chart-new]] · [[concept-blood-brain-barrier-shuttle]] — CNS 침투 차세대 GLP-1RA를 위한 BBB shuttle 기술.
- [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] — ★ '뇌 도달 부족' 가설의 **측정 근거**이자, 그 가설이 **2025-04에 이미 문헌 종합으로 제기되어 있었음**을 보여 주는 리뷰(Neurol Ther 2025, McIntyre 그룹, 14편): 약물별 뇌 유입속도(Ki) 비교에서 exendin-4·lixisenatide는 통과하나 **liraglutide·semaglutide는 유의한 유입이 측정되지 않으며**, 원인으로 acylation→albumin 결합을 지목. 인간 근거는 뇌 영상 변화라는 **간접 대리지표**가 대부분이고 표적 engagement 재현성은 미확립. ⚠️ **초록 주의** — 초록은 "전임상에서 liraglutide·semaglutide·exenatide가 BBB를 통과"라고 요약하지만 본문 데이터는 위와 같다. 위 경고 상자가 Sabbagh를 들어 적은 "BBB 통과 자체는 전임상에서 보고됐다"도 Sabbagh가 이 리뷰를 인용한 문장이므로(Sabbagh ref #74) 독립 근거로 세지 말 것. ⚠️ **시점 주의** — 이 리뷰는 신경보호를 "예비 근거 있음"으로 낙관적으로 적고 [[cummings-2026-efficacy-and-safety-of-oral|EVOKE]]·[[edison-2026-liraglutide-in-mild-to-moderate|ELAD]] 음성 이전이며, CSF 수치의 출처로 인용한 exenatide PD 3상의 음성 결과도 다루지 않는다. '신경보호의 근거'로 인용하면 시점 오류이며, **침투 경고와 3상 음성의 연대기적 정합**으로만 쓸 것.
- [[concept-glp1ra-cns-access]] — 그 측정을 경로·증거등급·약물별로 정리한 hub(이 페이지의 '뇌 도달' 논점을 전담). '뇌 도달 부족' 가설의 **약동학 근거를 1차 문헌 수준으로 정리**: 인간 CSF:plasma liraglutide **0.02%**(Christensen 2015, *Int J Obes* 39:1651–1654, n=8, **CSF 농도–체중감소 무상관** P=0.69) / semaglutide **≈0.4%**(EVOKE 하위연구, 1.0 mg s.c. 12주 후 10명 중 8명 LLOQ 초과, CTAD 2025 포스터) / exenatide **1.4–2.1%**, 그리고 아실화 약물의 BBB influx 음성(Salameh 2020). ⚠️ CSF가 parenchyma의 대리지표로 체계적으로 틀리는 이유(choroid plexus GLP-1R·plasma–CSF 무상관)도 함께 — 즉 이 수치들은 가설을 **지지하지만 증명하지는 않는다**.
- [[gonzalez-rellan-2026-weight-loss-independent-actions-of]] — 체중 비의존 GLP-1R 작용의 총론; 신경 GLP-1R–면역 축을 신경보호 가설의 기전 후보로 제시 (Cell Metab 2026).
- [[borchers-2026-obesity-pharmacotherapies-and-cognition]] — 특집 리뷰. 직접 CNS 작용 vs 간접 대사 개선을 Fig. 3으로 가른다. ⚠️ REWIND 인지 결과를 이 페이지와 **다르게**(사전 지정 결과는 차이 없음, 사후 분석 14%↓) 서술한다.
- [[hicks-2026-glp-1-therapies-and-cancer]] — 암에서 같은 구조의 관찰–RCT 해석 문제(비교약 선택·당뇨 집단 근거의 일반화).
- [[nauck-2026-glp-1-receptor-agonists-and-next-generation]] — 인크레틴 임상 성적표 전체(Lancet 2026). 치매·PD·SUD 신규 적응증 절이 이 hub의 요약과 교차(위 ⚠️ 두 건의 출처).
- [[volkow-2026-glp-1-receptor-agonists-in]] — GLP-1RA의 **다른 신경·정신 적응증**(중독). "보상 도파민 spike↓·tonic 유지" 기전 가설과 전신(whole-person) 틀 (Science Perspective 2026).
- [[nusinovich-2026-going-beyond-glp-1]] — 같은 Science 특집 서문. 신경퇴행·중독을 GLP-1RA의 "예상 밖 효과"로 꼽으며 모르는 것이 많다고 명시.
