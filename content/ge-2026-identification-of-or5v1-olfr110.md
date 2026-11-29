---
title: "Or5v1/Olfr110: 간 이소성 후각수용체가 옥시리핀 감지 항비만 표적 (Ge 2026)"
type: paper
created: 2026-07-28
updated: 2026-11-30
source: "raw/Ge et al. - 2026 - Identification of Or5v1Olfr110 as an oxylipin receptor and anti-obesity target.pdf"
authors: [Xiao-Yan Ge, Jie Cheng, Xiao Yu, Ji-Chun Yang, Jin-Peng Sun]
year: 2026
---

> [!takeaway] 연구 방향 관점의 핵심
> 코 밖(간)에 **이소성(ectopic) 발현된 후각 GPCR이 대사 센서**로 작동한다 — "후각수용체=저친화 냄새수용체"라는 통념을 깨는 사례. 식이(생선유)·운동이 올리는 내인성 리간드(옥시리핀 12(S)-HEPE)를 **소분자 작용제(HOR1-C59)로 대체**해 식욕 변화 없이 지방산화로 감량 → [[concept-glp-1|GLP-1RA]]와 기전이 다른 **말초(간) 표적 항비만/항지방간 전략**. [[concept-cd36|CD36]]·[[concept-free-fatty-acid-receptors|FFAR]]와 나란한 새로운 **지질감지 수용체 계층(혈중 옥시리핀 → 간 OR)** 으로 사용자의 lipid sensing·GPCR 표적 관점에 신규 축을 더한다.

# Or5v1/Olfr110: 간 이소성 후각수용체가 옥시리핀 감지 항비만 표적 (Ge 2026)

## 한 줄 요약
간·갈색지방·hypothalamus에 이소성 발현되는 후각수용체 **Or5v1/Olfr110**(인간 OR5V1)이 오메가-3 유래 옥시리핀 **12(S)-HEPE**의 고친화성(nM) 수용체임을 밝히고, 간세포에서 **Gs–PKA–pATF2–CPT1α** 축으로 지방산 산화를 촉진해 비만·고혈당을 억제하며, 합성 작용제 HOR1-C59로 이를 약물화했다. (Cell 2026, Jin-Peng Sun lab)

## 핵심 내용
- **동정**: orphan class A OR을 ARIG(reverse-G-protein pull-down + 질량분석)로 간에서 동정. 인간 상동체 **OR5V1**; 마우스 paralog Olfr111(97.8% 동일)은 간 저발현으로 보상 못함.
- **리간드 = 12(S)-HEPE**: 생선유 성분 EPA를 **12-LOX**가 산화한 [[concept-oxylipins|옥시리핀]]. Or5v1/Olfr110을 **EC50 = 16.0 ± 1.1 nM**의 고친화성으로 Gs 활성화(고전 냄새수용체의 저친화성과 대조). 같은 자극이 **Or5v1b/Olfr111(paralog)·인간 OR5V1**도 활성화.
- **발현**: 후각상피 외 **간(HNF4α+), BAT(UCP1+), hypothalamus([[concept-pomc-neurons|POMC]]+), 췌장 islet**. 간세포의 ~10%만 발현.
- **인간 관련성**: 혈중 12(S)-HEPE는 **BMI와 역상관**, 비만 환자 혈장은 수용체 활성이 낮음. 생선유·유산소운동이 12(S)-HEPE를 상승.
- **전신 KO(Olfr110⁻/⁻)**: NCD·HFD 모두 체중↑, **에너지소비·호흡지수↓, 식이량 불변**, 내당능장애·인슐린저항·간지방증 → 감량 효과는 **식욕이 아닌 에너지소비/지방산화** 경로.
- **조직 특이성**: **간특이 결손(Alb-Cre)** 이 전신 KO를 phenocopy하나 POMC-Cre·Adipoq-Cre·Pdx1-Cre는 무표현형 → 핵심 조직은 **간**. 간 AAV8-Olfr110 과발현이 rescue.
- **기전**: 12(S)-HEPE→Olfr110→**Gs–cAMP–PKA→ATF2 인산화·핵이동→Cpt1α 전사↑→CPT1α↑→간 지방산 β-산화↑**. β-arrestin 무관. 간특이 ATF2 knockdown이 효과 소실.
- **합성 작용제 HOR1-C59**: Olfr110의 비보존 QHIR motif를 표적으로 AI 큐레이션 100만 화합물 in silico 스크리닝에서 도출. **EC50 = 7.1 nM**, 고선택성. HFD-WT 마우스에서 체중↓·EE↑·내당능 개선, **효과는 Olfr110⁻/⁻에서 소실**(표적 특이성 유전 검증).
- **함의**: 이소성 발현 OR의 **소분자 표적화**가 비만·당뇨·지방간의 미개척 창구(S1PR-fingolimod 계보).

### 정확한 방법과 n (원문 재확인, 2026-11-30)
- **게재**: *Cell* 189, 1481–1498 (2026-03-05), doi 10.1016/j.cell.2025.12.016. Lead contact Xiao Yu; 교신 5인(Y. Hao, R.-J. Chai, X. Yu, J.-C. Yang, J.-P. Sun).
- **동물**: C57BL/6N WT(Vital River). ***Olfr110⁻/⁻*** 와 ***Olfr110-GFP* knockin**은 CRISPR-Cas9(Cyagen)로 제작, **WT과 12세대 이상 교배**해 off-target 배제. *Olfr110^fl/fl^* × **Alb-Cre(간)·Pomc-Cre(hypothalamus)·Adipoq-Cre(지방)·Pdx1-Cre(islet)**. 신호 대조로 ***Gnas^fl/fl^* (Gαs)**, ***Arrb1⁻/⁻*·*Arrb2⁻/⁻*** (Lefkowitz lab 제공).
- **식이**: HFD = **60% kcal fat / 20% protein / 20% carb (Research Diets D12492)** vs 정상식(NCD). 대사 표현형은 주로 **14주령**, 조직학은 **16주**.
- **n**: 대사 표현형 **n = 6/군**(체중·indirect calorimetry·GTT·ITT·PTT·공복 glucose/insulin), AAV8 실험 **n = 7–8**, 생선유·운동 모델 **n = 7**(혈중 12(S)-HEPE 정량은 n = 10), 세포 실험은 **독립 3회(n = 3)**, 면역조직·p-ATF2 염색 **n = 6**. 조직학은 절편당 3–5개 무작위 영역, 마우스당 6–8절편.
- **통계**: 대부분 **two-way ANOVA + Dunnett**, 다군 단일요인은 **one-way ANOVA + Tukey**, 2군 비교는 **two-sided unpaired t-test**. 유의수준 *p*<0.05/0.01/0.001 표기.
- **ARIG**: 일차 간세포 **형질막 분획** + 체외 정제 **FLAG-Gαs + Gβ1-Gγ2**를 **100 nM 12(S)-HEPE** 존재 하에 재구성 → 면역침강 → 질량분석. OLFR110은 **aa 279–290 펩타이드**로 동정.
- **인간 코호트(윤리)**: Qilu Hospital(산둥대), 승인번호 **ECSBMSSDU2022-1-39**, 전원 서면동의. 혈청 **71명** — 정상(18.5<BMI<25) **19명(남9/여10)**, 과체중(25–30) **20명(남8/여12)**, 비만(30–35) **20명(남8/여12)**, 극도비만(BMI>35) **12명(남7/여5)**. 동물실험 승인번호 **ECSBMSSDU2022-2-39**.
- **식이·운동 모델**: HFD + **저용량 생선유 7.5%(LFO)** 또는 **고용량 15%(HFO)** 14주(GTT/ITT는 12주). 운동은 **treadmill 주 5일 × 8주**(첫 주 15분 적응, 최대 20 m/min).
- **투여**: 12(S)-HEPE **50 ng·g⁻¹/일 i.p. 8주**(일부 12주), HOR1-C59 **50 ng·g⁻¹/일 i.p. 8–10주**. 간 특이 발현은 **AAV8-TBG-Olfr110**(대조 AAV8-control), ATF2 억제는 **AAV8-shATF2**.
- **데이터 공개**: transcriptome **GSA: CRA031607**, phosphoproteome **iProX: PXD069702**. 신규 시약 없음, 원본 코드 없음.

### 리간드·농도 수치
- 마우스 혈중 12(S)-HEPE: **NCD 192 ± 35 nM → HFD 119 ± 35 nM**; 간 **3.2 ± 0.5 → 2.1 ± 0.4 pg/mg**; BAT **10.9 ± 2.2 → 2.6 ± 0.6 pg/mg**(LC-MS/MS, HFD 12주). 이 HFD 수준의 혈중 농도만으로도 체외 Olfr110-Gs 신호가 재현됨(**70 nM 12(S)-HEPE**로도 유의 활성화).
- 인간 혈장 12(S)-HEPE는 **5.9–21.1 nM** 범위에서 **BMI와 역상관**, 과체중·비만·극도비만군 혈장 지질분획의 Olfr110 활성화가 정상군보다 낮음(*p*<0.001).
- ⚠️ **정정 겸 주의(2026-11-30, 원문 재확인)**: "BMI 역상관"은 **인간 71명 코호트**의 결과이고, **마우스 혈중 농도(~119–192 nM)는 인간 범위(5.9–21.1 nM)보다 10배 이상 높다**. 저자들은 EC50 16 nM이 "마우스·인간 생리적 범위 안"이라고 서술하지만, 인간 범위는 EC50 전후(일부는 EC50 미만)에 걸친다는 점을 그대로 적어둔다.
- 생선유·운동 모델은 **체중증가↓ + GTT/ITT 개선 + 혈중 12(S)-HEPE↑** 라는 상관을 보인 것이며, 두 중재가 Olfr110을 경유한다는 **유전적 검증은 하지 않았다**(상관 수준).

### 그림별 핵심 정량 결과
- **Fig 1**: ARIG 질량분석에서 **8개 단백질** 검출 → 대조군과 신호가 같은 **IGKC·ATP5F1A·ATP5F1B 비특이** 제외, **TITIN**은 기능상 제외 → 남은 **4개(OLFR110·CACNA1E·histone H4·MRPS11)** 를 HEK293에 발현시켜 검증 → **OLFR110만** 12(S)-HEPE에 Gs 반응. **간·BAT에 발현되는 상위 10개 OR**도 모두 무반응.
- **Fig 2(전신 KO)**: NCD·HFD 모두 체중증가↑, **14주령 에너지소비·호흡지수(RQ)↓, 섭식량은 유의차 없음**. GTT·ITT AUC 악화, **공복 glucose·insulin↑**, PTT·당신생 유전자로 **당신생↑**, oil red O **지질액적 면적비↑**, 정소주위 adipocyte 크기↑. HFD에서 **인슐린저항은 4–6주 조기부터** 갈림.
- **Fig 3(조직 특이성)**: *Olfr110-GFP*는 OE에서 **OMP⁺ 성숙 OSN**(soma·dendrite·cilia·axon)에, 간 **HNF4α⁺**, BAT **UCP1⁺**, hypothalamus **POMC⁺** 와 공염색. **Alb-Cre만** 체중↑·GTT/ITT 악화·RQ↓·공복 glucose/insulin 악화·간지방증·adipocyte 비대를 보이고 **Pomc-Cre·Adipoq-Cre·Pdx1-Cre는 전부 무표현형**.
- **Fig 4(간 rescue)**: HFD *Olfr110⁻/⁻* + **AAV8-Olfr110** → 체중증가↓, 에너지소비↑, **MRI 전신·간 지방량↓**, GTT·ITT 개선, 간 포도당생산(PTT)↓, 간 지질 축적↓. **12(S)-HEPE 효과도 AAV8-Olfr110군에서만 복원**(AAV8-control군은 무반응) → 수용체 재도입이 리간드 반응성을 되돌림.
- **Fig 5(전사·대사)**: WT vs *Olfr110⁻/⁻*에 12(S)-HEPE **8주 투여**(HFD 10주 후) → WT만 체중증가↓·GTT/ITT 개선(**KO에서 epistatic 소실**). 간세포 RNA-seq: **상향 644 / 하향 672 유전자**(>1.5배, *p*<0.05). KEGG에서 **"fatty acid degradation" 포함 5개 경로 활성화, "fatty acid biosynthesis" 포함 6개 경로 억제**. *Cpt1α* mRNA↑는 KO에서 소실. 표적 MS: **포화 long-chain acylcarnitine C14:0·C16:0·C18:0·C20:0**(CPT1α 산물)이 WT에서만 증가(1 µM 자극). CPT1α 단백 상승은 **Alb-Cre Gnas^fl/fl^(Gαs 결손)에서 감소**하나 ***Arrb1⁻/⁻·Arrb2⁻/⁻*(β-arrestin)에서는 유지**.
- **Fig 6(신호)**: 인산화프로테옴 **단백 1,104개·인산화 부위 2,880개** 동정, 12(S)-HEPE로 **43개 상승/43개 감소**. PI3K-AKT 범주에서 **ATF2·PDPK1·EIF4B·MAPK1** 인산화 상승. **ATF2 pT51/pT53** 상승은 KO에서 감소하고 **Gs 억제제 NF-449 10 µM** 또는 **PKA 억제제 PKI 14-22 10 µM**로 차단. p-ATF2 **핵 이동**은 *Gnas^fl/fl^*에서 관찰, **Alb-cre Gnas^fl/fl^에서 소실**; HepG2(인간)에서도 100 nM로 재현. **ATF2 siRNA**가 Cpt1α mRNA·단백 상승을 폐지. qChIP: ATF2 점유가 *Cpt1α* 전사개시점 **−1,761 ~ −2,000 bp**에서 peak.
- **ATF2 생체 검증**: HFD + **AAV8-shATF2**는 체중증가 악화·에너지소비 저하·인슐린저항·당신생↑·중증 간지방증·adipocyte 비대를 유발하고 **12(S)-HEPE가 전혀 듣지 않음**(대조군에서는 이 결함들이 교정됨).
- **Fig 7(합성 작용제)**: 병행 연구의 **PL45–OLFR110–Gs 구조**로 pocket(SiteMap) 확인 → **QHIR motif(Q80^2.60^·H84^2.64^·I105^3.33^·R272^7.35^)** 가 근연 OR에서 비보존 → **AI 큐레이션 100만 화합물** 가상 스크리닝(SP·XP 도킹 + 핵심잔기 스크리닝 + 클러스터링) → **50개 합성, 그중 3개만 활성**, 최종 **HOR1-C59**(N4,N5-dibenzyl-2,2-dimethyl-1,3-dioxolane-4,5-dicarboxamide), **EC50 = 7.12 ± 1.57 nM**. 모델상 두 carbonyl 산소가 **Y278^7.41^·S275^7.38^** 과 수소결합, 벤젠 고리는 **H84^2.64^ π–π** 및 A255^6.51^·T258^6.54^·Y259^6.55^·L268^7.31^·I274^7.37^ 소수성 상호작용(돌연변이로 검증). HFD-WT에서 **체중증가↓·에너지소비↑·ITT/GTT 개선·PTT(당신생) 개선·간지방증↓·adipocyte 크기↓**, 모든 효과가 ***Olfr110⁻/⁻*에서 epistatic 소실**.

### 대조군과 특이성 확인
- 수용체 특이성: 상위 10개 간·BAT OR 무반응, ARIG 후보 4개 중 OLFR110만 반응, 공형질감염 대조(Fig S1N).
- 신호 특이성: Gαs 결손(Alb-cre *Gnas^fl/fl^*) vs β-arrestin 1/2 결손 비교, NF-449·PKI 14-22 약리 차단, ATF2 siRNA·AAV8-shATF2.
- 표적 특이성: 12(S)-HEPE와 HOR1-C59 효과 모두 ***Olfr110⁻/⁻*에서 소실**(유전적 epistasis).
- Knockin 보정 확인: *Olfr110-GFP*는 간·hypothalamus·BAT에서 WT과 **발현량 차이 없음**(qPCR), OE에서 정상적 생성·수송.

### 저자들이 밝힌 한계
- **Olfr110-GFP 융합 전략**: 발현량은 WT과 다르지 않으나 **GFP 융합이 세포내 분포를 바꿀 수 있음** → 향후 **Olfr110 특이 항체**로 WT에서 국재를 다시 확인해야 한다.
- **Olfr110⁺ 간세포(전체의 ~10%)가 비만·HFD에서 12(S)-HEPE 효과의 핵심 매개인지는 미확정** — 혈관 대식세포 Olfr2(~30%)·islet 대식세포 GPR132(10–15%)처럼 소수 분획이 표현형을 끄는 선례를 들어 추가 연구가 필요하다고 서술.
- 혈장에는 **12(S)-HEPE 외의 소형 친수성 분자**도 Olfr110을 활성화할 수 있다(Fig S1W–X) → 혈장 활성 = 12(S)-HEPE 단독의 지표는 아니다.
- "해안 지역 저비만율을 EPA/DHA–12(S)-HEPE로 설명한다"는 해석은 **역학 검증이 필요한 가설**로 명시.
- 위키 관점의 추가 유보: **섭식량 불변은 전신 KO에서 측정된 것**이고, HOR1-C59 투여군의 섭식량은 본문에 제시되지 않는다. 또 성별 구성·연령 등 일부 동물 조건이 본문에 명시되지 않는다.

## 관련 페이지
- [[concept-ectopic-olfactory-receptors]] — 비강 밖 이소성 OR의 대사 기능 hub (본 논문이 대표 근거).
- [[concept-oxylipins]] — PUFA 유래 지질 messenger(12-LOX/12(S)-HEPE) hub.
- [[concept-free-fatty-acid-receptors]] · [[concept-cd36]] — 지질 감지 GPCR/translocase와 나란한 새 계층.
- [[concept-fat-taste]] — "지방 감지" hub; 말초 대사 감지 층으로 확장.
- [[garrido-2026-lipid-sensing-and-brain-hormone]] — 지질 감지 종합(gut–kidney–brain)과 상보.
- [[concept-pomc-neurons]] — Olfr110이 hypothalamus POMC에 공발현(단 POMC-Cre 결손은 무표현형).
- [[dong-2026-nose-to-brain-axis-spoiled-food]] — OR의 정통 후각 기능(대조).
- [[concept-hypothalamic-obesity]] · [[overview-next-gen-incretin-obesity-drugs-2026]] — 항비만 표적 맥락.
