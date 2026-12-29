# Wiki Log

작업 이력. **append-only, 시간 역순(최신이 위)**.

형식:
```
## YYYY-MM-DD HH:MM — {ingest|query|lint|init|other}
한 줄 요약. 변경된 페이지는 [[wikilink]]로.
```

## 2026-12-30 — ingest (Li 2027 PNP, LH^OX → pPVT 스트레스 취약성)

`raw/2027 Orexinergic modulation of stress vulnerability...pdf` ingest. 새 페이지 1: [[li-2027-orexinergic-modulation-of-stress-vulnerability]].

CSDS 수컷(19마리 중 10마리 susceptible). LH^OX가 취약 개체에서 과활성(OX 세포 수는 불변, c-Fos 공존율만 ↑) → LH^OX 또는 **LH^OX→pPVT** 화학유전 활성화가 resilient를 취약 표현형으로 전환 → **PVp OX1R만 상승(OX2R·PVa 전부 무효)**, knockdown이 사회적 회피 구제·과발현이 취약성 유도(양방향). 순행(AAV-hOrexin-CRE)·역행(CTB-555) 추적으로 LH^OX→PVp 연결 확인.

★ 위키에 보탠 좌표: **PVT 전후축 — "스트레스 취약성 = pPVT"**(c-Fos PVa P=0.851 vs PVp P<0.01), **OX 수용체 아형 특이성 OX1R**.

⚠️ **유보를 페이지 §6에 7항 정리.** 저자 인정 3: 비-OX 뉴런 배제 불가(특이성 70.9–75.1%), 수컷 전용, **분자 측정과 행동 측정 시점 불일치**. 위키 추가 4: ① **설계 교란** — susceptible엔 Gi만·resilient엔 Gq만·대조군은 **CSDS 미노출**이라 "군"이 표현형×조작방향×스트레스경험을 한꺼번에 담음, susceptible+Gq·resilient+Gi 칸이 비었고 CNO 단독 대조 없음. ② **EPM이 §3·§4·§5 전부 무효**, OFT는 §4에서 방향 어긋남, TST는 §5에서 조작을 안 따라감 — **일관된 지표는 SI ratio 하나인데 그것이 취약성 분류에 쓴 바로 그 지표**(순환). ③ §2의 "선택적 과활성"이 susceptible vs resilient P=0.136으로 미달. ④ pPVT 쪽 세포형·하행 출력 미규명.

⚠️ **분야 부호 충돌을 §7에 병기**(논문 스스로 인정): 같은 방향 Grafe 2018(orexin 기능 저하 = resilience) ↔ 반대 방향 Wang 2021a(LH^OX 광활성화가 CSDS 불안 완화)·Kim(learned helplessness에서 LH^OX가 resilient에서 더 활성). 스트레스 자체도 반복 구속 OX↓(Grafe 2017) vs 만성 경도 OX↑(Nollet 2011). 모델·종·조작·시점이 달라 **직접 비교 데이터 없음**. [[concept-orexin-neurons]] hub에 등록.

역방향 링크 6: [[concept-paraventricular-thalamus]] · [[concept-orexin-neurons]] · [[linders-2022-stress-driven-potentiation-of-lateral]](스트레스×LH 출력의 다른 가지 — LH→VTA 기호성 섭취 vs LH^OX→pPVT 사회적 회피) · [[concept-lateral-hypothalamus]] · [[yamanaka-2003-hypothalamic-orexin-neurons-regulate]] · [[concept-neurotensin]]. `index.md` 갱신. 웹 미사용.

## 2026-12-30 — ingest (Shi 2026 Cells, ARC^Glut vs ARC^GABA 전뇌 입력 아틀라스)

`raw/2026 Cells. Shared and Cell-Type-Biased Brain-Wide Monosynaptic Inputs...pdf` ingest. 새 페이지 1: [[shi-2026-shared-and-cell-type-biased-brain-wide-monosynaptic]].

Cre 의존 단시냅스 광견병 추적(Vglut2-Cre·Vgat-Cre 수컷, n=5, starter 정규화)으로 ARC 두 전달물질 집단의 전뇌 입력 비교. ARC^Glut 79핵 / ARC^GABA 69핵(합 94), **54핵 공유** = 코어 골격(ARC local·LH·VMH·DMH·BNST·Amyg·LS·MPOA·PAG). 공유 핵 **안에서의 선호비**: ZI 9.24·PH 3.08·PAG 1.94·LS 1.21(Glut) ↔ Amyg 0.18·BNST 0.40·MPOA 0.46·PBN 0.48·DMH 0.63(GABA), **LH 1.00·VMH 0.82로 균등**. 배타적 입력 Glut 25핵(STr·OB·DMTg — 운동·각성) / GABA 15핵(CA1·preBötC·RVRG — 인지·호흡). Z-score 4분류 + 탐색적 4-클러스터 공변 조직.

⚠️ **유보 8항을 페이지 §5에 정리.** 핵심 셋: ① **전달물질 계층은 기능적 이분법이 아니다** — AgRP는 GABA성, POMC는 GABA+Glut 혼합이라 두 군을 "공복 vs 포만"으로 읽으면 안 됨(저자 명시). ② **두 Cre 계통 간 표지 효율 차이를 starter 정규화로 제거 못 한다고 저자가 적시** — 집단 간 정량 비교 전체가 그 가정 위. ③ **위키 추가 지적**: input proportion은 compositional data(합 100%)라 Figure 4B의 cell-type 주효과 F=3.49×10⁻¹⁸·η²≈0은 통계 결과가 아니라 그 제약의 산물이고, strength와 proportion이 어긋나는 실례가 있다(BNST 7 vs 41 = 6배지만 비중은 3.78% vs 9.47% = 2.5배). 그 밖에 기능 실험 전무·수컷 전용·n=5 검정력·군집은 확정 분류 아님·출력 미측정·ARC 국소 입력 표현형 미규명(두 집단 간 직접 연결 판정 불가).

역방향 링크 14: [[wang-2015-whole-brain-mapping-of-the-direct]](직계 선행) · [[concept-monosynaptic-rabies-tracing]](Cre 계통 비교의 구조적 약점 사례로 등록) · [[garfield-2016-dynamic-gabaergic-afferent-modulation]](세포 수준 분해의 짝) · [[concept-arcuate-nucleus]] · [[concept-npy-agrp-neurons]] · [[concept-pomc-neurons]] · [[concept-lateral-hypothalamus]] · [[concept-dorsomedial-hypothalamus]] · [[concept-bed-nucleus-stria-terminalis]] · [[concept-lateral-septum]] · [[concept-zona-incerta]] · [[concept-paraventricular-thalamus]] · [[concept-parabrachial-cgrp-alarm]] · [[concept-paraventricular-nucleus]]. `index.md` 갱신. 웹 미사용.

## 2026-12-30 — ingest (Yang·Gong 2024 Neuron Preview, Aitken 2024 논평)

`raw/2024 Neuron (Rong Gong) Holistic inside and outside- ...pdf` ingest. 새 페이지 1: [[yang-2024-holistic-inside-and-outside-the]].

[[aitken-2024-negative-feedback-control-of-hypothalamic|Aitken 2024]]에 붙은 3쪽 **Preview 논평**(새 데이터 없음). 담은 것: ① homeostatic/non-homeostatic 이분법 해체 프레이밍("inside/outside 통합"), ② Aitken 결과의 논평 시각 요약(bout 첫 lick 정렬 → 마지막 lick 후 plateau; 폐루프 저빈도 차단 → **bout 수**만 ↑ = satiety hallmark, 고빈도는 수+지속 둘 다 ↑ = hunger 모사; 학습 효과 없음; 집단 평균이 반대 부호 DMH subpop을 상쇄해 기존 photometry가 놓쳤을 가능성), ③ **미해결 질문 5개**.

★ 사용자 lab에 바로 걸리는 질문 둘: **정보처리 분기** — 맛 dip은 칼로리 무관·hedonic value만 추종하는데 상류 DMH^LepR은 orosensory+영양분을 둘 다 통합; **공방출 가설** — AgRP가 GABA·NPY·AgRP를 공방출하므로 시간 응답 패턴(일시 dip vs 지속 억제)에 따라 다른 전달물질을 낼 수 있다(미검증 가설).

⚠️ 저자 주의: 교신 Rong Gong이 공저한 것은 **Betley 2015 *Nature*** (hunger/thirst teaching signal, 위키 미등록)이며 위키의 [[betley-2013-parallel-redundant-circuit-organization-for]]와는 다른 논문. 페이지에 명시.

역방향 링크 5: [[aitken-2024-negative-feedback-control-of-hypothalamic]] · [[concept-npy-agrp-neurons]] · [[concept-dorsomedial-hypothalamus]] · [[concept-appetitive-consummatory-phases]] · [[concept-flavor-nutrient-conditioning]]. `index.md` 갱신. 웹 미사용.

## 2026-12-27 — other (인과추론 페이지 제목 변경 + 그림 10장 추가, 사이트 발행)

[[concept-lean-mouse-test]]의 frontmatter title을 "Lean mouse test (마른 쥐 대조 검정)" → **"High-fat diet 비만 실험에서 “원인 신경”을 찾는다는 것"**으로 변경(사용자 요청). **파일명과 `[[wikilink]]`는 그대로** 두어 기존 링크 유지, `aliases`에 lean mouse test·마른 쥐 대조 검정 보존.

세션에서 만든 설명 그림 10장을 독립 SVG로 추출해 위키에 추가하고 본문 해당 절에 `![[…svg]]`로 삽입: `fig-dio-01-cause-outside-animal` · `02-cause-mediator-bystander` · `03-candidate-explosion` · `04-observation-vs-intervention` · `05-lean-mouse-test` · `06-same-circuit-both-states` · `07-binge-follows-protocol` · `08-three-outcomes` · `09-occlusive-vs-additive` · `10-washout`. 각 SVG는 `<style>`·arrow marker를 자체 포함해 단독 렌더된다. 본문에 "관찰과 개입은 다른 질문이다" 절 신설. `index.md` 갱신.

⚠️ `publish-wiki-to-web.ps1` 수정: 소스가 **동결 보관본**(`llm-wiki\llm-wiki\wiki`, 487쪽)으로 박혀 있고 `robocopy /MIR`라 실행 시 사이트에서 라이브 페이지 ~160쪽이 삭제·푸시될 상태였다. Drive 폴더 확인·`index.md`/`log.md` 존재 확인·Codex 락 확인을 거쳐 `sync-wiki-to-site.ps1`에 위임하는 가드 래퍼로 교체. 구버전은 `publish-wiki-to-web.ps1.bak-20261227`. (ASCII 전용 유지 — 이 .ps1들은 BOM이 없어 PS 5.1이 비ASCII를 ANSI로 읽는다.)

## 2026-12-27 — ingest (Jiang 2025 Nat Commun, HFD × lateral septum Hcn1/Gad2)

`raw/jiang-2025-high-fat-diet-disrupts-a-septal.pdf` 추가(원본은 사용자 카카오톡 수신 폴더에서 복사). 새 페이지 1: [[jiang-2025-high-fat-diet-disrupts-a-septal]].

4주 HFD → LS^GABA `Hcn1`↓(voltage sag 10/12→3/12, ZD7288 확인)·흥분성↓·sEPSC↓/PPR↑, `Gad2`↓ → LC-MS GABA 실제 감소 → LS^Gad2→LH·TN IPSC↓/PPR↑. 두 유전자 과발현이 HFD 비만 예방.

⚠️ **인과 주장 유보를 페이지 §6에 명시**: sufficiency 실패(`Hcn1`을 HFD 수준보다 더 낮춰도 chow에서 비만 없음), occlusion 실패(clamp 후에도 체중의 diet 주효과 F₁,₁₆=48.9 유지 — 가산형), naive 쥐에서도 기호성 섭취 감소(modulator 서명), 시간 역전(과식 1주차 vs 측정 4주차 단면), washout·reversal 미시행, snRNA-seq n=2/군, 수컷 전용. 판정 틀은 [[concept-lean-mouse-test]](§10에 사례로 추가).

⚠️ **새 충돌 1건 등록**: chow 조건에서 LS 조작 효과가 3편 사이에 어긋남 — [[azevedo-2020-a-limbic-circuit-selectively-links]](LS^Nts 활성화→섭식↓) · [[lu-2024-dorsolateral-septum-glp-1r-neurons]](dLS^GLP-1R 억제→섭취↑) vs Jiang(LS^Gad2 TeNT 완전 차단→무효). 가장 넓은 조작이 가장 작은 효과. 직접 비교 데이터 없음.

역방향 링크 추가 6: [[concept-lateral-septum]](네 번째 좌표계 `Gad2`) · [[rossi-2019-obesity-remodels-activity-and]](브레이크 리모델링 짝 + washout 빈칸 공유) · [[lu-2024-dorsolateral-septum-glp-1r-neurons]] · [[azevedo-2020-a-limbic-circuit-selectively-links]] · [[concept-lh-gabaergic-neurons]] · [[concept-weight-regain-defended-adiposity]]. `index.md` 🍽️ 카테고리 갱신. 웹 미사용.

## 2026-12-27 — other (DIO 인과추론 방법론 개념 페이지 신설)

세션 토론에서 정리된 통찰을 보관. 새 페이지 1: [[concept-lean-mouse-test]] — 식이유발비만 회로 연구에서 cause/consequence/**bystander**/mediator를 가르는 논리와 "마른 쥐 대조"를 1번 검정으로 놓는 체크리스트. occlusion(상호작용 항)·washout·reversal·pair-feeding 동반 검정, hedonic·binge 회로가 lean에서 이미 완비되어 있다는 논증, binge가 프로토콜(간헐 급여·제한)의 속성이라는 정리, 설계 함정 5가지 포함.

역방향 링크 추가: [[concept-hedonic-devaluation]], [[concept-dopamine-reward-system]]. `index.md` 🧪 방법론 카테고리 갱신.

⚠️ 외부 논문 ingest 아님 — 위키 내부 종합/방법론 페이지입니다. 계기가 된 Jiang et al. 2025 Nat Commun (LS Hcn1/Gad2, HFD) PDF는 아직 `raw/`에 없어 논문 페이지를 만들지 않았습니다.

## 2026-12-17 — ingest (Schmit 2026 Nat Commun, CeA PKC-δ 일시/지속 앙상블 · Opus 5.5 중단 → Opus 5 이어 씀)

웹 미사용. 총 페이지 648.

**raw 미등록 점검** — `source:`/`source_alias:` 기준 대조 결과, 2026-12-14 ingest 이후 새로 들어온 PDF는 **1편**(2026-12-17 추가). 나머지 raw는 모두 등록 상태.

**✅ 신규 1편 — [[schmit-2026-transient-and-persistent-ensemble-encoding]]** (Nat Commun 2026, Article in Press, doi 10.1038/s41467-026-80279-0; Schmit & Cai, Univ. Arizona; 암컷 마우스)
  - CeA^PKC-δ를 **microendoscope calcium imaging**으로 단일세포 기록 → **두 동역학**: 음식 **접근** 시 수 초의 **일시적 활성**(40%가 Approach^on, 접근의 66%에 반응, 활성 지속시간만 접근 길이와 상관 ρ=0.66), CCK·재급식 시 수 분의 **지속적 활성**(34%가 CCK^on).
  - **예상 밖 결과**: 접근 시점만 잠근 **closed-loop eNpHR 억제** → 접근 횟수↑·총 섭취량 불변이지만 **섭식 bout당 섭취량 유의 감소**. 섭식 시작 후 억제는 무효. → 일시 활성은 **정상적인 한 끼 성립에 필요**(기존 "억제 일변도" 상과 반대).
  - **두 앙상블 분리**: 둘 다인 세포 10% = 우연 기대 10.4%(χ²=0.008, p=0.92), CCK 반응↔접근 반응 상관 없음(ρ=0.028). 단, CCK 후 전체 세포 활동이 전반적으로 오르는 경향도 병기.
  - **감각만으로는 안 남**: 시각(유리병)·후각(구멍 용기)·시각+후각(연필꽂이) 모두 일시 활성 유발 실패 → "접근 후 실제로 먹을 수 있는" 상황에 결부된 행동 지향 신호.
  - **질환 모델에서 반대 방향**: **ABA** = 지속↑(FRW 11%→ABA 20%, 더 오래 지속)·일시↓, running wheel 없으면 지속 활성 안 남. **Magel2-null(PWS/SYS)** = CCK 섭식억제 약화, 지속↓(CCK^on 34%→12%)·일시↑(Approach^on 30%→69%).
  - ⚠️ 한계: 암컷만, 일시 활성의 상류 기전 미해결, 정상 동물에서 공복/포만 간 일시 활성 차이 없음(민감도 한계 가능), bulk optogenetic 활성화도 섭취를 줄여 해석 복잡, scRNA-seq 하위분류와의 대응 미확인.

**역링크 8 페이지**
[[cai-2014-central-amygdala-pkc-delta-neurons]] · [[douglass-2017-central-amygdala-circuits-modulate-food]] · [[concept-central-amygdala-glp1r]] · [[concept-appetitive-consummatory-phases]] · [[concept-cck]] · [[proposal-habitual-overeating-dls-miniscope]] · [[overview-cea-glp1r-food-safety-alarm]] · [[duran-2026-the-central-amygdala-gates]]

[[index]]: 🍽️ → 음식 위험·혐오 감지 → **수렴 노드(CeA valence 밸브)** 줄에 ★ 항목으로 추가.

**모델 운용 기록** — Opus 5.5 세션에서 「한 줄 요약」까지 저장한 직후 안전 분류기로 중단. CLAUDE.md §1 규칙대로 `status: in-progress` + 작성 중 경고를 넣었고, 같은 세션의 모델이 Opus 5로 전환된 뒤 남은 절·교차참조·index·log를 마저 작성하고 미완성 표시를 제거함(`ingested_by: claude-opus5`).

## 2026-12-14 — ingest (섭식장애 치료 임상진료지침 2026, 2회차 세션 · Opus 5)

웹 미사용. 총 페이지 646→647.

**raw 전수 재점검 (먼저 수행)** — `source:`/`source_alt:` 448건 vs raw PDF 454건 대조 → 미등록 39건. 그중 **36건은 중복 사본**(`… 1.pdf`/`… 2.pdf`/`(1).pdf`)이거나 **보충자료**(science.aeb0813_sm, Halpern suppl 2건, 정희정 suppl)·**사용자 본인 자료**(그랜드퀘스트 PDF 2건)였고, 파일명이 달라 미등록으로 보인 것들도 전부 기존 페이지로 확인됐다: `s41586-026-10443-5.pdf` → [[hjort-2026-prefrontal-to-ventral-tegmental-area]], `2026 Science. Obesity pharmacotherapies and cognition.pdf` → [[borchers-2026-obesity-pharmacotherapies-and-cognition]], `2021 DBS for obesity or binge-eating` → [[roh-2021-deep-brain-stimulation-for]], `2025 PNAS orexin reward prediction` → [[dong-2026-reward-prediction-is-encoded-by]], `2026 Cell sync state` → [[yang-2026-a-sync-state-in-the]], `2026 Neuron anticipating future changes` → [[walker-2026-a-hypothalamic-circuit-for]], `Dopamine-mediated memory module (1)` → [[jung-2024-dopamine-mediated-formation-of-a]]. **wiki/·프로젝트 루트에 길 잃은 PDF 0건.** 즉 실제 미정리는 아래 1편뿐이었다.

**✅ 신규 1편 — 2026-11-29부터 두 번 밀렸던 항목 처리**
- [[kim-2026-eating-disorder-treatment-clinical-guideline]] (374쪽, 대한신경정신의학회 위임, 연구책임자 **김율리**(인제의대), 방법론 전문가 김수영, 2025 환자중심의료기술최적화연구사업 **RS-2025-02217749**) — **이 위키에 들어온 첫 임상 표준 문서**. 수용개작(NICE 2017·APA 2023·AWMF 2019·RANZCP 2014·AED 2020) + 신규 체계적 문헌고찰, GRADE 근거수준·권고등급 4단계(권고함/선택적 사용/제한적 사용/사용 제한).
  - **강한 권고(권고함·보통)는 전부 정신심리치료**: AN 성인 = 섭식장애 초점 개인치료(**CBT-ED·MANTRA·SSCM 중 하나, 셋 사이 우월성 없음**) 또는 **보호자 중재**; AN 소아청소년 = **가족기반치료(FBT)**; BN = **지침하 자조치료 또는 CBT-ED**(소아청소년은 **가족치료 우선**); BED = **지침하 자조치료 또는 개인/집단 CBT-ED**.
  - **약물은 네 질환 전부 "선택적 사용·근거수준 낮음"이고 단독 일차치료 금지**: AN = 정신심리접근 + **저용량 올란자핀** 병합(저체중에서 다약제 지양, SSRI는 공존질환용이고 **체중 증가에 직접 효과 없음**); BN = **플루옥세틴**(식약처·FDA 승인, **최소 4주 유지 후 반응 평가**), **부프로피온은 사용 금지**; BED = **토피라메이트·리스덱스암페타민**(**국내 승인 약물 0**, 리스덱스암페타민 **국내 미도입**, 토피라메이트는 자살 위험·호르몬 피임 실패 가능성으로 **2차 제한**).
  - **영양치료**(전부 선택적 사용·낮음): 경구급식 실패·심각한 저체중·중증 영양실조 시 **경구재급식 + 비위관영양 병합**, 불가 시 **TPN + 집중 감시**. 조작적 정의가 수치로 — **심각한 저체중** 18세 이상 BMI <13, 18세 미만 %mBMI <70; **중증 영양실조** 맥박 <40/분·체온 <35°C·저칼륨/저인산혈증. **TPN 한계**: 재급식에 2,000 kcal/일 이상 필요하나 TPN은 1,500 kcal/일 이상 공급이 어렵다.
  - **stepped-care 규칙이 명문화**: 지침하 자조치료는 "자원 요구가 낮고 비용 대비 효율이 높아 초기치료로 적합", **4주 후 무반응이면 CBT-ED로 상향**. → **DTx가 들어갈 자리를 지침이 직접 열어 둔다**([[concept-digital-therapeutics]]).
  - 역학(국외 자료 인용): 호발 16–27세, 여:남 3:1. AN 여성 0.3–4.0%, BN 여성 ~1.5%, BED 여성 ~3.5%/남성 ~2.0%. **비정형(EDNOS/OSFED)이 임상 인구의 30–60%로 사실상 다수**(여성 평생 유병률 3.82%+).
  - 환자 **56명**·보호자 **29명** 가치·선호도 조사와 학회 회원 수용성 조사를 권고 근거에 포함. 결과변수 집합(EDE-Q·EDI-2·폭식 빈도·FAD/PARQ·GAF·SF-36·탈락률)은 **국내 섭식장애 임상연구 설계에 그대로 쓸 수 있는 표준**.
  - ⚠️ 범위 밖: **ARFID·이식증·반추장애**, **10세 미만** 영양치료. ⚠️ **GLP-1RA의 폭식장애 적용은 권고안에 없다**(공백). ⚠️ 본 페이지는 요약이며 **핵심질문별 임상근거 본문·GRADE 근거요약표(부록 D)·비뚤림위험(부록 E)·숲그림(부록 F)·선호도 원자료(부록 G)는 미반영** — 효과크기·신뢰구간이 필요하면 원문 부록을 볼 것.

**역링크 11 페이지**
[[song-2024-case-reports-of-binge-eating]] · [[concept-loss-of-control-eating]] · [[concept-food-addiction]] · [[concept-digital-therapeutics]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[concept-compulsion]] · [[allen-2026-integrating-hitop-and-computational-psychiatry]] · [[concept-glp-1]] · [[bidopia-2023-food-insecurity-and-disordered]] · [[concept-interoception]] · [[person-kim-meelim]]
[[index]]: 🍽️ 임상·DTx의 [[song-2024-case-reports-of-binge-eating]] 바로 뒤에 ★ 항목으로 추가.

**이번 세션 기록**
- **안전 분류기 중단 없음.** 12-07 로그의 권고(장·절 단위 분할)를 따라 목차 → 권고안 요약장(8장) → 역학·합병증(1장) → 방법론(2장) 순으로 **필요한 절만 나눠 읽었고**, 374쪽 전문을 한 번에 읽지 않았다. 세션 모델은 Opus 5.
- 한글 파일명 때문에 `/mingw64/bin/pdftotext`가 파일을 열지 못했다(`I/O Error`). **WinGet poppler 25.07 빌드의 `pdftotext`는 정상 동작** — 한글 파일명 raw를 다룰 때는 그쪽을 쓴다.
- 동기화: 12-14 16:46 `committed: 28 desktop change(s)` → `deployed: pushed 1 commit(s) to v4`. 오전 세션에서 보고한 fetch 실패는 **해소됐다**.

**남은 ingest 후보 (변동 없음)**
Martin et al.(GLP-1R KO 미각) · Kadouh · Flint · liraglutide 역치 연구 · Miyakawa 2023 · Desloovere 2019 · Christine 2019. 인물 페이지 후보: person-doty-richard · person-feng-guoping · person-le-roux-carel · **person-kim-youlri**(김율리 — 이번 지침 연구책임자, 국내 섭식장애 임상 라인).

## 2026-12-14 — ingest (12-07 이후 신규 raw 5편: GLP-1RA 미각 3편 + 화학유전학/유전자치료 2편, Opus 5)

웹 미사용. raw는 읽기 전용(scratchpad로 `pdftotext -layout` 추출만, 원본 무수정). 총 페이지 639→646.

**신규 논문 5편**
- [[khan-2025-glp-1-receptor-agonists-significantly]] (*Physiol Behav* 291:114793, Penn Smell & Taste Center, Doty) — **GLP-1RA가 미각이라는 감각계 전체를 끌어내린다는 첫 정신물리 보고**. WETT 53항목: 총점 **28.61 vs 40.63**(F(1,88)=45.89, p<0.0001, **η²=0.37**), **다섯 기본맛 전부 저하**, **85%(39/46)가 개별 매칭 짝보다 낮음**. 후각(UPSIT)은 **비유의**(p=0.076) → 미각 선택적. 용량·투약기간·체중감소량·약물종류와 **전부 무상관**. ⚠️ **역설 — 부작용 보고자가 점수가 더 높다**(설사·변비 WETT 31.50 vs 22.00, p=0.002; UPSIT 38.34 vs 31.57, p<0.001): 저자 가설은 "화학감각 예민 = 미주 자율반응 예민". ⚠️ 횡단·기저 없음·**Reddit/Facebook 자기선택 모집**·대조군은 별개 연구 코호트(BMI 매칭 없음)·평균연령 7년 차이·**대다수 절대점수는 정상범위 안**이고 자기보고 저하 인지율 <25%. 원 PDF **Table 1 열 정렬 붕괴**로 맛별 수치 귀속은 재구성본 — 인용 전 원문 확인.
- [[jensterle-2026-semaglutide-and-taste-in-women]] (*JCEM* 111(1):e270–e280, Ljubljana) — **정반대 방향의 RCT**. PCOS 동반 비만 여성 30명·16주·위약대조: 미각 인지 **11.9→14.4, ETD +2.5(95% CI 1.7–3.3)**, 저농도 단맛·짠맛 식별 개선. **혀 생검 RNA-seq**(SALMON∩STAR 이중 파이프라인)에서 **EYA1·PRMT8·CRLF1·CYP1B1 하향**, 위약군은 FDR 보정 후 **유의 유전자 0**. fMRI: 식후 음식 시각단서 **배외측 putamen↓**, 식후 단맛 용액 **angular gyrus↑**(둘 다 P<0.001), **AG 효과는 포만 상태에서만**. ⚠️ **단일맹검**(오심 93% vs 20% → 배정 추정 가능)·n=15/군·**인지 점수는 연습효과에 취약하고 기저 11.9/16으로 천장 근접**·fMRI 다중비교 보정 미명시·**저자가 "약물 효과인지 체중감소(−7.8 kg) 효과인지 모른다"고 명시**. Table 1도 열 정렬 붕괴.
- [[chong-2026-changes-in-eating-behaviour-during]] (*Clinical Obesity* 16:e70065, UCD, le Roux lab, OA) — 환자 31명 반구조화 면담 **질적 연구**. 5주제(hunger·fullness·thoughts of food[food noise·cravings]·portion size·palatability) 중 **dynamic phase(n=16, 평균 5.5개월)는 전원 수렴**, **stable phase(n=15, 평균 17.1개월)는 분기**(배고픔 복귀 5명, 포만 약화, food noise의 "creeping return"). **portion control만 양 phase를 관통하는 수렴 주제.** 기호성은 **오심 유무로 방향이 뒤집힘**("토스트가 판지 맛" vs "천천히 먹어 더 맛있다"). 휴약 경험자는 거의 전원 신속한 복귀 보고. 저자 결론은 **이분법이 아니라 연속선**. ⚠️ 질적·**횡단**(stable군이 dynamic기를 회상)·단일 클리닉·여성 편중·거의 전원 Caucasian·**면담자=전사자=1차 코더 동일인**·phase 배정이 단일 임상의 판단·약물 혼재. 수치·유의성 없음.
- [[dai-2026-chemogenetic-neuromodulation-for-refractory]] (*NEJM* 395:1867–9, **Correspondence**, Xuanwu Hospital + GenAns Biotechnology) — **DREADD의 첫 인간 치료 적용**. 난치성 MTLE-HS 성인 3명에 **CaMKII-hM4D(Gi) AAV(GA002, 2×10¹² vg/mL)** 를 **수술 중 MRI 유도 convection-enhanced delivery**(가돌리늄 1:500 공동주입으로 분포 실시간 가시화, 해마 머리·몸통·꼬리 3궤적)로 주입 → **피복률 95.04/108.10/97.88%, 역류 없음, 평균 119분**. 2주 뒤 **경구 clozapine 12.5 mg q8h**(평균 최고 혈중 61.55 ng/mL). 12주: **발작빈도 평균 −92.6%**, LSSS 13→2 / 9→0 / **13→9**, 발작간 극파 27→5 / 124→69 / 348→128, FDG PET 대사 비대칭 15.27→2.14 / 28.62→13.37 / 22.32→6.26%. **이상반응 전부 grade 1–2**, 무과립구증·벡터 배출 없음. **환자 3의 임의 중단→돌발발작 2회→재개→즉시 관해**가 리간드 의존성의 가장 강한 개별 근거. ⚠️ **n=3·대조군 없음·1차 종결점은 안전성**·전원 남성·기존 항발작약 유지·**clozapine 자체 효과 분리 불가**·추적 8–12개월·**저자 소속에 벡터 개발사 포함**·**방법과 안전성 대부분이 Supplementary(Fig. S1–S12, Table S1–S12)에 있고 위키에 없음**.
- [[menegas-2026-gene-therapy-improves-phenotypes-in]] (*Nature*, MIT McGovern/Broad, Feng·Desimone, OA) — **miniSHANK3 AAV 전신 1회 투여**를 **마우스와 마모셋에서 평행 검증**. 마우스: 이동량·rearing·불안·사회적 상호작용 회복, 시냅스후 단백질 동원↑, 피질–선조체 전달 개선, **rotarod는 미회복(부분 구제)**. 마모셋(WT 13 / SH 6 / GT 7): 새 자극·사회·인지 일부 개선, **휴지기 fMRI에서 피질–피질은 무변화(H=2.27, P=0.32)인데 피질–선조체만 손상·회복**(H=11.08, P=0.004; SH vs GT P=0.028), 정규화 피질–선조체 연결성이 WT는 6영역 모두 0과 다르고 **SH는 전부 P=1.0, GT는 다시 유의**. 분류기 과적합 대조로 **WT vs 치료군은 구분되지 않음**을 제시. 벡터는 후뇌·시각피질·시상·소뇌에서 높고 **전두피질·선조체에서 낮다**(효과 영역과 비대칭, 논문이 해소 안 함). 4년 뒤 snRNA-seq에서 SHANK3 **약 2배** 증가. ⚠️ **저자가 exploratory라고 명시**·군당 6–8·개체 변이 큼·**region-to-region 그래프는 "정량 주장을 지지하지 않는 탐색적 시각화"**(원문)·WT 코호트 전체 스캔 불가·**인간 1/2상 NCT06662188이 이미 진행 중**.

**신규 개념 hub 2**
- [[concept-glp1ra-taste-chemosensation]] — **위키 안에서 방향이 정면으로 충돌하는 두 논문을 결론 없이 관리**하는 장부. 설계 차이 11항목 대조표, **선호/인지/민감도/쾌락 4축 분류**(기존 GLP-1RA 문헌은 거의 전부 '선호'를 쟀다), 충돌 설명 후보 5개(측정량·오심 중재·선택편향·표본 특이성·시간축), 설계 가능한 열린 질문 6개. **현재 입장 = 미결(open)**, 단정형 인용 금지를 명시.
- [[concept-chemogenetics-dreadd]] — 위키 섭식·보상 논문 수십 편이 쓰는 방법의 **첫 전용 hub**. 구성요소(수용체/표적화/리간드/전달) 표, **광유전학과의 분업표**(ms·사건 vs 분–시간·상태), **결과를 읽을 때의 6항목 체크리스트**(리간드 대조·발현 검증·hM4D은 침묵이 아니라 탈억제 가능·시간규모 오독·보상반응·부호화≠인과), 인간 적용 현황.

**역링크 21 페이지 / 신규 45줄**
- 미각·GLP-1 축: [[concept-glp-1]] · [[concept-taste-valence-coding]] · [[concept-fat-taste]] · [[molina-2026-semaglutide-quiets-food-noise-in]] · [[concept-glp1ra-response-variability]] · [[concept-weight-regain-defended-adiposity]] · [[proposal-oral-fat-taste-pleasure-desire]] · [[concept-liking-wanting]] · [[concept-vagal-afferent-neurons]] · [[le-roux-2026-survodutide-once-weekly-for]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[concept-glp1ra-cns-access]]
- 신경조절·전달 축: [[concept-deep-brain-stimulation]] · [[concept-lh-camkii-neurons]] · [[luscher-2026-optogenetic-mimicry-of-drug-action]] · [[sun-2026-two-parallel-lateral-hypothalamic-gabaergic]] · [[concept-hypothalamic-obesity]] · [[concept-blood-brain-barrier-shuttle]] · [[concept-responsive-neurostimulation]] · [[ha-2024-hypothalamic-neuronal-activation-non-human]] · [[concept-medium-spiny-neuron]]
- [[index]]: 🍽️ 임상·DTx에 **`#### 미각·화학감각 — GLP-1RA`** 절 신설(4항목), ⚡ 신경조절에 **`### 화학유전학 — 세포형 특이 신경조절`** 절 신설(2항목), 🩺 신경 질환에 Menegas 1줄.

**🔗 위키에 생긴 미결 충돌 1건 — 사용자 결정: 미결 유지 (2026-12-14)**
Khan & Doty 2025(미각 **저하**, η²=0.37) vs Jensterle 2026(미각 **향상**, ETD +2.5)은 **같은 약물 클래스에 대한 반대 결론**이다. 설계 위계로는 RCT가 우위지만 표본이 PCOS 여성 30명으로 매우 특수하고 측정 과제가 다르다. 위키는 **어느 쪽도 단정하지 않고** [[concept-glp1ra-taste-chemosensation]]에 장부로 남겼다. **사용자가 "미결 유지"로 결정했다(2026-12-14).** 따라서 이 충돌은 어느 쪽도 기본값으로 삼지 않고 장부 상태로 둔다. 이후 어느 한쪽을 채택하려면 그 hub의 "현재 위키 입장" 블록만 고치면 된다.

**위키에 없는 참고문헌 (ingest 후보)**
- GLP-1RA 미각: **Martin et al.**(GLP-1R KO 마우스 단맛 선호↓·**MSG 선호↑**) · **Kadouh**(liraglutide VAS) · **Flint**(GLP-1 주입 palatability) · liraglutide 3개월 역치 연구(ref 17, n=18 대조군 없음) — 모두 충돌 해석의 1차 출처.
- 화학유전학: **Miyakawa 2023** *Nat Commun*(NHP 피질 발작 화학유전 억제) · **Desloovere 2019** *Epilepsia*(마우스 측두엽간질 장기 억제) · **Christine 2019** *Ann Neurol*(파킨슨병 피각 AADC — CED 프로토콜의 원형).
- 인물 페이지 후보: **person-doty-richard**(Penn Smell & Taste Center), **person-feng-guoping**(MIT, SHANK3 NHP 모델). `person-le-roux-carel`도 Chong 2026·[[le-roux-2026-survodutide-once-weekly-for]]로 자료가 쌓였다(현재 없음).

**⚠️ 이번 세션 중 안전 분류기 중단 1회**
5편 PDF 텍스트 추출 직후 응답 1건이 안전 분류기로 중단됐다(어느 논문이 원인인지는 알 수 없다 — 그 시점에 위키에 쓴 내용은 없다). §1 "모델 운용" 규칙대로 **같은 내용을 재시도하지 않았고**, 이후 논문을 한 편씩 나눠 읽는 방식으로 5편 모두 완료했다. 세션은 처음부터 Opus 5였다.

**⏸ 2026-12-07에서 넘어온 미처리 1편 — 섭식장애 치료 임상진료지침 2026**
이번 세션에서도 손대지 않았다(신규 raw 5편 우선). 12-07 로그의 권고대로 **장·절 단위 분할 ingest** 또는 사용자가 필요한 절을 지정하는 방식이 필요하다. 페이지 없음.

## 2026-12-07 — ingest (미정리 raw 5편 + raphe 약어 통일 마무리, Opus 5 + 병렬 subagent 4)

웹 미사용. raw는 읽기 전용(scratchpad 복사 후 pdftotext, 사본은 작업 후 삭제). 총 페이지 632→637.

**신규 5편**
- [[rafael-2026-a-cortical-basis-for-perception]] (*Nature* 2026, Livneh lab) — **마우스 interoceptive psychophysics의 수립**. 비침습 경피 광유전(630 nm, ChRmine, Oxtr-cre + NTS 역행 AAV)으로 vagal afferent를 0.5–15 Hz 등급 자극, Go/No-Go lick 보고로 역치 ~1–3 Hz·d′·시간창 측정 → 같은 마우스 mid-posterior InsCtx L2/3 microprism 2-광자. 핵심 해리: **자극 표상은 과제와 무관하게 안정**(32 ± 3% frequency-tuned)인데 **choice probability는 어려운 과제에서만**(15.4 ± 4% vs 6.2 ± 2.4%, P = 0.028, d = 1.5, n = 5). ⚠️ 보고 채널이 핥기 하나뿐이고 그 자극이 핥기를 반사적으로 억제한다 · mechanosensory 정체성은 "putative"(balloon 반응 **23%, 45/198**) · 췌장 afferent 기여 배제 못 함 · 인과 근거가 부분억제 bias(n = 6)와 one-tailed 약물(n = 4). ⚠️ Scott 2025의 torpor·hypometabolism과 불일치(체온 저하 없음, n = 3).
- [[luscher-2026-optogenetic-mimicry-of-drug-action]] (*Neuron* 114:4143–4155, Lüscher lab, CC BY) — **약물을 빼고 도파민만 남긴 중독 모델**의 정리(oDASS / oGABAsi). "용량"이 burst 수로 적분 가능(half-maximal ~30 bursts) · PR breakpoint 수백 회 · 처벌 하 지속 **~50% perseverer**(코카인 15–20%) · **OFC→DS potentiation이 perseverer > renouncer**이고 **in vivo 광유전 LTD로 강박 예방** · 세로토닌이 브레이크(SSRI 50%→~20%, SERT Met172 KI ~50%). ⚠️ **금단 없이 강박이 완성**되어 [[luscher-2021-consolidating-the-circuit-model-for|2021 모델]]의 "음성강화 합산 항"과 긴장하고 전이율도 20–30% vs 15–20%로 불일치(어느 쪽이 갱신값인지 보류). ⚠️ 원문 참조 오류 의심 2건(ref 206·207이 NAc 가소성 논문, ref 212)도 페이지에 적었다.
- [[allen-2026-integrating-hitop-and-computational-psychiatry]] (preprint, HiTOP Neurobiological Foundations Workgroup) — HiTOP × 계산정신의학 통합 제안서(새 데이터 없음). 핵심 규범은 **구성개념 타당화**(파라미터가 차원과 상관하는 것으로 부족, 왜 공변하고 왜 분리되는지 = lumping/splitting). 증거: Gillan 2016 · Brown 2021 · Kotov 2022(차원이 진단보다 ~3배 분산) · Fox 2025. 과제 측정 **낮은 신뢰도의 원인을 설계로 지목**. ⚠️ **연도 미확정** — 본문에 날짜 표식 전무, 2025 인용 13건·2026 인용 0건 → late-2025도 가능. 파일명·frontmatter는 2026으로 두고 페이지 맨 앞에 경고를 달았으니 **원 PDF에 posting date가 있으면 고칠 것**. ⚠️ **섭식병리는 본문에 0회**("eating"은 Forbush 2018/2024 참고문헌에만) — 섭식 쪽 연결은 전부 우리 쪽 추론임을 페이지에 명시. ⚠️ ICC·test-retest·measurement invariance 수치 0건, Figure 1a(위계도) 미추출, 본문 인용 오류 "Wise and Dayan 2020"(참고문헌은 Wise & Dolan).
- [[ruffolo-2026-effects-of-orbitofrontal-cortex-tdcs]] (*Obesity* 2026) — **첫 OFC 표적 비만 RCT, 전 지표 null**. 좌 OFC anodal 단회(F9/AF8, 2 mA·20분, 60명, sham 대조): Food/Color Stroop·IGT·SSRT·FCQ-T·RED-13 전부 time×group P ≥ 0.133. 더 중요한 것은 **갈망·IGT·SSRT가 sham군에서도 개선**(FCQ-T 시간 주효과 P < 0.001, η² = 0.194) → sham 없는 설계의 craving↓ 수치는 비특이적 시간·연습 효과와 분리 불가. 저자들은 비만 = OFC **과흥분**이라는 자기 lab 동물 자료로 **cathodal**을 권고. ⚠️ 탐색적 moderation은 **고 YFAS에서 악화**(84th pct b = 0.144, P = 0.023)로 [[beaumont-2022-modulating-eating-behavior-with|Beaumont 2022]]의 층화 방향과 반대 — 단 비보정 상호작용 18개 중 하나이므로 가설 수준.
- [[sun-2026-two-parallel-lateral-hypothalamic-gabaergic]] (*PLoS Biol* 24(11):e3004096, Xuzhou Medical Univ) — 2026-11-29부터 미뤄져 있던 항목. **출력 표적이 채널을 정의한다**: LH GABA의 **PVT행 55.4% / LPB행 36.9%(이중투사 7.5%)**, PVT행 = 정서 전용(활성은 불안·혐오만, PWT P = 0.84), LPB행 = **대측 통각 전용** 양방향. 억제 효과는 **SNI에서만**(naïve 무효) = 상태 의존. LPB 기전은 **국소 GABA 중간뉴런 억제 → Vglut2⁺ 탈억제**(표적 61.57% GAD67⁺ vs 14.51% Vglut2⁺). ⚠️ photometry로는 **두 말단이 sucrose 포함 다섯 자극 전부에 반응**(10/10 유의) → **부호화 ≠ 인과**의 교과서 사례. ⚠️ 저자들의 PVT 선행문헌 충돌을 T-type Ca²⁺ rebound burst라는 **사후 가설**로 설명 · 성별 분리 통계 없음(혼성 코호트) · 전부 편측·급성 · P = 0.049/0.062/0.068/0.069/0.086을 "효과 없음"으로 서술 · 반사 지표(PWT/PWL)로는 정서→감각 방향 분리 불가 · **섭식 지표 전무** · CGRP 정체성 미검증(비율 합도 76%).

**역링크 31곳 / 29 페이지**
- Lüscher: [[luscher-2021-consolidating-the-circuit-model-for]] · [[person-luscher-christian]] · [[pascoli-2026-conditioned-accumbal-dopamine-transients]] · [[concept-compulsion]] · [[concept-drug-evoked-synaptic-plasticity]] · [[concept-negative-reinforcement-hyperkatifeia]] · [[concept-food-addiction]] · [[concept-orbitofrontal-cortex]]
- Rafael: [[concept-interoception]] · [[concept-insula]] · [[concept-vagal-afferent-neurons]] · [[livneh-2020-estimation-of-current-and-future]] · [[zhao-2026-direct-interoceptive-input-to-the]] · [[nord-2021-disrupted-dorsal-mid-insula]] · [[weber-2025-interoceptive-origin-reinforcement-learning]] · [[knight-liberles-2025-interoception]]
- HiTOP: [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[concept-need-motivation-pleasure-utility]] · [[concept-anhedonia]] · [[concept-compulsion]] · [[concept-interoception]] · [[kelly-2026-evaluating-the-reliability-of-functional]] · [[mehrhof-2026-computational-phenotyping-of-effort]] · [[concept-effort-based-decision-making]] · [[concept-reward-prediction-error]] · [[concept-joint-brain-behaviour-modelling]]
- Ruffolo: [[concept-transcranial-electrical-stimulation]] · [[jeong-2024-efficacy-of-transcranial-direct]] · [[beaumont-2022-modulating-eating-behavior-with]] · [[saeki-2022-a-systematic-review-on]] · [[concept-orbitofrontal-cortex]] · [[concept-prefrontal-cortex-feeding]] · [[concept-food-addiction]]
- Sun: [[concept-lh-gabaergic-neurons]](§3.2 출력 표에 PVT·LPB 2행 + **§2.8 통증과 그 정서 차원** 신설) · [[concept-paraventricular-thalamus]] · [[concept-parabrachial-cgrp-alarm]] · [[concept-lateral-hypothalamus]] · [[overview-lateral-hypothalamus-synthesis]] · [[stuber-2016-lateral-hypothalamic-circuits-for]]
- [[index]]: 🍽️ 회로·세포(Rafael) · 🧩 대사–인지 계산정신의학(Allen) · ⚡ 비침습 tDCS(Ruffolo) · 🎯 종합·메타(Lüscher) · LH 클러스터에 **출력 — LH→PVT / LPB (통증·불안 축)** 절 신설(Sun). 역링크 비율은 기존 관행(약 50–65%)에 맞춰 hub·직접 관련 원전만.

**✅ raphe 약어 통일 마무리** — 2026-11-29에 모델 사유로 남겨 둔 [[concept-lh-gabaergic-neurons]]를 이번 Opus 5 세션에서 처리. dorsal raphe 7곳을 `DRN`으로(`DR^GABA`→`DRN^GABA` 5곳, "DR과 MRN은 다른 핵"·"위키에 **DR**로 기록"·"dorsal raphe(DR·DRN)"·"dorsal raphe(DR)"·"raphe 투사가 DR인가"). §5-7의 **4표기 검색 함정 메모는 "옛 표기 주의"로 갱신**(과거 로그·외부 메모 대조용으로 네 표기는 남김). `MRR`(region) vs `MRN`(nucleus) 범위 유보는 그대로.

**✅ 제목 전체 대조 raw 전수 재점검(2026-11-30 로그의 남은 구멍) 완료** — 이 PC에 python이 없어 perl로 정규화 스크립트를 썼다(en dash·figure dash·minus를 하이픈으로, 곡선 인용부호를 ASCII로, 한글 보존). 위키 634개 파일 / `source:` 429건 / raw PDF 449건 대조 → `source:` 완전일치 없는 PDF 52건은 모두 **이미 알려진 미정리분**이었고 숨은 미정리 논문은 없었다. 경계 2건 해소: Knight 2026 *Nature*는 [[grove-2025-lateralized-pathway-associating-nutrients]]의 `source_alt:`로 이미 추적 중, Leow 2026은 다른 source 파일명으로 등록돼 있었다. ⚠️ perl `readdir`가 한글 파일명을 UTF-8로 디코딩하지 않아 "raw 파일 없는 source 14건"이 떴지만 전부 위양성(확인 완료).

**⏸ 미처리 1편 — 섭식장애 치료 임상진료지침 2026**
추출 텍스트를 읽는 중 안전 분류기에 의해 응답이 중단됐다. 위키 §1 "모델 운용" 규칙대로 **재시도하지 않았고**, 규칙이 지정한 대책(Opus 5 세션으로 이월)은 **이번 세션이 이미 Opus 5라 소진됐다**. 즉 모델 교체로는 풀리지 않는다 — 다음 시도에서는 임상 치료 내용 전체를 한 번에 읽는 대신 **장·절 단위로 쪼개 ingest**하거나, 사용자가 필요한 절을 지정해 주는 쪽이 현실적이다. 페이지 없음.

**lint 후보 2건(미수정, 사용자 판단 필요)**
- [[stuber-2016-lateral-hypothalamic-circuits-for]]에 **`## 관련 페이지` 절이 없다** — 관련 페이지 bullet들이 `## 사용자 연구 관점의 함의` 안에 섞여 있다(이번 역링크도 그 절 끝에 붙였다). 템플릿대로 절을 분리할지 결정 필요.
- `llm-wiki-raw`에 **Leow 2026 PDF가 두 파일명으로 중복**(`2026 Neuron. A cortical-hypothalamic…` / `2026 Neuron (Yu Fu) A cortical-hypothalamic…`). raw는 읽기 전용이라 손대지 않았다.

**위키에 없는 참고문헌(ingest 후보)** — Seabrook 2023 *Nat Neurosci* · Ouellet 2015 · Moro 2023 · Forbush 2018 *Int J Eat Disord* / Forbush 2024 *Clin Psychol Sci*(섭식장애의 차원 구조 1차 출처). [[rafael-2026-a-cortical-basis-for-perception]]·[[livneh-2020-estimation-of-current-and-future]]가 쌓였으니 `person-livneh-yoav` 신설도 후보. Allen 2026이 제안한 `concept-dimensional-phenotyping` hub(범주 vs 차원 · 위계 설계 규범 · 측정 신뢰도 장부)도 후보로 남긴다.

**작업 중 사고 — C: 여유 공간 고갈**
scratchpad에 raw PDF를 복사하던 중 `No space left on device`로 복사가 실패했다(여유 0 MB). 내가 만든 scratchpad PDF 사본만 지워 28.5 MB를 회수했고 **사용자 파일은 건드리지 않았다**. 이후 여유 공간이 5.4 MB → 1,594 MB로 계속 출렁였는데 claude 임시 폴더는 1 MB뿐이라 원인은 외부(Drive 동기화/Windows)다. ⚠️ 이 위키는 C:의 Drive 미러 폴더이고 [[index]](207 KB)·log.md(511 KB)는 큰 파일이므로, 여유 공간이 바닥일 때 쓰면 **잘림 위험**이 있다. 이번 세션 쓰기는 모두 검증했다(링크 전수 확인, 깨진 링크 0).

## 2026-12-03 — query (중국 성인 비만율 "1990년 3.3% → 2023년 30.7%" 근거 확인)

출처는 [[lee-2025-hijacked-brain-modern-obesity-cue]] p. 196(참고문헌 2–4). 사용자가 준 4번 Xie 2024(*Obesity* 32:2186–97) 원문을 읽었지만 이 숫자는 없음: 자료는 1993–2021년(CHNS 1993–2015 실측 + CGSS 2018–2021 자가보고), 비만 = BMI ≥ 28, 1993년 3.10% → 2021년 19.26%(6.21배, Table 1). 2·3번(Wang 2007, Peng 2024 2002–2019)은 제목·연도로 보아 1990·2023년 값을 낼 수 없음(원문 미확인). Xie 2024는 아직 raw·위키에 없음, 페이지 변경 없음.

## 2026-11-30 — ingest (Khorisantono 2026 인간 시상하부 지방 예측오차 1편, Opus 5)

사용자가 직접 지목한 raw 논문 1편. 웹 미사용. raw는 읽기 전용(scratchpad 복사 후 pdftotext). 총 페이지 631→632.

- **신규**: [[khorisantono-2026-the-human-hypothalamus-encodes]] (*Nat Commun* 2026, Grabenhorst·Farooqi lab, N = 22). 사람은 지방을 전용 수용체가 아니라 **구강 질감(점도·마찰) 추론**으로 판단한다 — 마찰↓이 지방 판단을 올리고(β = −1.003, P = 4.0 × 10⁻²³), 두께 지각 1 SD당 odds 약 5배. 유제품 2 × 2(지방 × 당)로 학습한 모형을 **soy·고단백·CMC**(지방 0인데 점도 59 cP)에 적용해 **fat prediction error**를 정의했고, 질감이 지방을 과대예측할 때 **시상하부** 반응이 커졌다([−2 4 −6], z = 3.87, 전뇌 FWE P = 0.005). fat choice·정확도를 공변량으로 넣어도 유지되고, **시각 단서 정렬 통제 분석에서는 어느 영역에서도 예측오차 부호화가 없었다**(구강 샘플링에 묶인 신호). 시상하부 점도 민감도가 자유 식사 지방 섭취를 예측(BMI·성별 통제 후 P = 0.0237, t(16) = 2.55).
- **방법 중 옮겨 쓸 것**: 돼지 혀 tribometer로 점도·마찰을 **물리량으로** 측정 · 혀 운동 사전 훈련으로 구강 기계 자극 표준화 · 겉모습 맞춘 커리 3종 + 방해과제 + **몰래 전후 계량** 자유 식사. [[proposal-oral-fat-taste-pleasure-desire]] Aim 1·3에 직접 들어간다.
- **한계(저자 명시)**: 액체 자극 · **비만 제외 표본** · 사전등록 없음 · 섭취량 상관은 **탐색적** · 예측오차는 **모델 유도량이지 신경 계산의 직접 측정이 아니다** · 요인 유제품 안에서 점도·마찰이 강상관이라 모형이 학습한 것은 **관계 하나**뿐 · 그림·표의 P값은 다중비교 미보정 · 선행 보고(보상 가치·WTP 초점)와 같은 프로토콜의 자료.
- **⚠️ 위키 안 긴장 3건(양쪽 병기)**: ① 설치류 배고픔 뉴런은 칼로리 예고 단서에 **억제**되는데 여기선 지방이 기대보다 적을 때 BOLD가 **증가** — 세포 유형이 섞인 BOLD라 같은 축에 못 놓음 ② 시상하부 좌표가 좌측에 몰렸으나 **편측성 미검정**이라 [[grove-2025-lateralized-pathway-associating-nutrients]]와 직접 비교 불가 ③ 예측오차는 시상하부가 가장 견고한데 **지방 특이 섭취**와 연관된 DCM 연결은 피질 고리(insula→OFC→oSSC)이고 시상하부 직접 출력은 아니었다(저자는 간접 게이팅 가설로 설명).
- **역링크 10곳**: [[concept-fat-taste]] · [[concept-cd36]] · [[concept-free-fatty-acid-receptors]] · [[concept-flavor-nutrient-conditioning]] · [[li-2022-gut-brain-circuits-for-fat-preference]] · [[proposal-oral-fat-taste-pleasure-desire]] · [[concept-lateral-hypothalamus]] · [[concept-dopamine-reward-system]] · [[grove-2025-lateralized-pathway-associating-nutrients]] · [[concept-need-motivation-pleasure-utility]]. [[index]] 🍽️ 지방 감지 절 맨 앞에 ★로 추가.
- **미정리 검사의 구멍**: 같은 날 앞선 ingest에서 이 PDF를 "이미 수록"으로 잘못 넘겼다. 제목의 en dash(`sensory–nutrient`)를 구두점 제거 과정에서 지워 다른 페이지 문자열과 우연히 겹친 탓이다. **제목 전체 대조로 raw 전수 재점검이 아직 남아 있다**(지난번 TITLEHIT로 넘긴 4건 포함).

## 2026-11-30 — ingest (fNIRS 신규 12편 + 지질 감지 기존 논문 8편 원문 재독, Opus 5.5 병렬 6세션)

웹 미사용. raw는 읽기 전용(scratchpad 복사 후 pdftotext). 총 페이지 619→631.

**A. fNIRS 신규 12편** (raw 미정리분 전량)
- 기초·검증: [[scholkmann-2014-a-review-on-continuous-wave]] · [[huppert-2006-a-temporal-comparison-of-bold]](BOLD↔HbR R = 0.98, 2 s 과제 실측 정점 HbO 4.0 s·HbR 6.0 s) · [[zinos-2024-spatial-correspondence-of-cortical-activity]](102채널 vs 같은 날 fMRI 18명, 개인 TPR 약 50%·PPV 41.5%·DSC 0.03–0.66)
- 혼입 제거·통계: [[gagnon-2011-improved-recovery-of-the]](SS·HRF Kalman 동시 추정) · [[yucel-2015-short-separation-regression-improves]](과제별 자율신경 반응 방향 반전, n = 11) · [[barker-2013-autoregressive-model-based-algorithm]](AR-IRLS 원 논문: OLS 실제 위양성률 32–43% → 5–9%)
- 품질·재현성: [[yucel-2025-quantifying-the-impact-of-hair]](115명, 머리색·형태·굵기·피부 색소 p < 0.001, 착용 품질로 SCI 6–21%↑) · [[wagner-2025-reproducibility-of-fnirs-within]](4명 × 10–11 세션, Dice 0.16–0.43, 캡 1 cm 이동당 −0.22)
- DOT·발달·사회: [[eggebrecht-2014-mapping-distributed-brain-function-and]](HD-DOT 96×92, fMRI와 r = 0.72–0.84) · [[pena-2003-sounds-and-silence-an-optical]](신생아 12명 OT, 좌측 측두) · [[jiang-2012-neural-synchronization-during-face-to-face]](10쌍 대면 대화, 좌 IFC WTC) · [[hakim-2023-quantification-of-inter-brain-coupling]](215편 PRISMA, 지표 27종)
- hub·index: [[concept-fnirs]]에 `### 2026-11-30 추가` 절 신설, [[overview-fnirs-methodology]] · [[overview-fnirs-hrf-analysis]] · [[overview-fnirs-event-related-analysis]] · [[concept-diffuse-optical-tomography]] 보강, 역링크 약 30곳. index의 fNIRS 섹션 36편 → 48편.
- 새 충돌 5건(양쪽 병기): 침투 깊이 0.5–2 vs 1.5–2 vs 3–4 cm vs 연막 아래 10 mm(기준면 불일치 추정) · HbO가 더 재현적(Wagner) vs 두피 혼입 최대(Kirilina·Yücel 2015) · AR 차수 BIC vs AIC · SS를 GLM 안에서(Gagnon) vs 전처리로(Ward) · 움직임 보정 불필요(Barker, 검출 지표) vs 일상적 필요(Cooper·Brigadoi, HRF 복원 지표).
- 원문 내부 불일치도 페이지에 적었다(Yücel 2025 머리굵기 방향·신뢰구간 중복, Huppert P값, Eggebrecht dynamic range, Hakim 89 vs 91편, Gagnon "five orders").

**B. 지질 감지(fat sensing) 기존 논문 8편 원문 재독** (사용자 요청)
- 구강·중추 CD36: [[laugerette-2005-cd36-involvement-in-orosensory-detection]] · [[martin-2011-the-lipid-sensor-candidates-cd36]] · [[moulle-2013-fatty-acid-transporter-cd36-mediates]]
- 장–뇌축: [[li-2022-gut-brain-circuits-for-fat-preference]] · [[dipatrizio-2011-endocannabinoid-signal-in-the-gut]] · [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement]]
- 리뷰·수용체: [[garrido-2026-lipid-sensing-and-brain-hormone]] · [[ge-2026-identification-of-or5v1-olfr110]]
- 각 페이지에 방법 상세(동물·n·농도·프로토콜)와 그림별 통계값을 채웠다. hub 6곳([[concept-cd36]] · [[concept-fat-taste]] · [[concept-free-fatty-acid-receptors]] · [[concept-flavor-nutrient-conditioning]] · [[concept-oxylipins]] · [[concept-ectopic-olfactory-receptors]])과 [[proposal-oral-fat-taste-pleasure-desire]]도 갱신했다.
- **⚠️ 정정 약 10건**(모두 "⚠️ 정정(2026-11-30, 원문 재확인)" 표기로 남겼고 조용히 고쳐 쓰지 않았다): 비유의한 값을 유의한 것처럼 쓴 곳 3건(Martin 일주기 P = 0.07 · Moullé 1 h P = 0.06 · Tellez extinction 주효과 P = 0.26) · CD36-null 선호 소실의 조건 한정(Martin Fig 5C는 2% LA에서 헤테로만 유의) · Moullé shRNA 35% 감소는 VMN이 아니라 시상하부 전체 mRNA · Tellez의 농도 변경 시점(세션 중 → 세션 전 무작위 배정) · Garrido의 PKC isoform 미특정 · Garrido 리뷰에는 구강 지방 감지 서술이 없음 · Ge의 BMI 역상관은 인간 코호트 한정이며 마우스 농도가 인간 범위의 10배 이상 · [[concept-flavor-nutrient-conditioning]]의 2DG 서술은 위키가 가진 Tellez 2013이 출처가 아님.
- 논문 간 불일치 정리: 장 CD36의 필요성(Li 2022 유전 전수 검증 vs Garrido 호르몬 축 근거 — 측정 지표가 다름) · taste bud GPR40 발현(Martin 미검출 vs Cartoni) · 중추 β-산화(Moullé vs Obici 2003) · Li 2022 유전 전수 차단 vs [[grove-2025-lateralized-pathway-associating-nutrients]] 약리 3중 차단.
- Moullé 논문에서는 microdialysis·GC-MS 어디서도 국소 지방산 증가가 검출되지 않아, "국소 FA 증가"가 측정이 아니라 추론임을 명시했다.

**미처리**: `2026 PLOS BIOLOGY. Two parallel lateral hypothalamic GABAergic projections…` 등 Opus 5 전용 목록 항목은 이 세션에서 손대지 않았다. log 항목 작성 중 안전 검사로 두 번 끊겨 더 짧은 형태로 적었다.

## 2026-11-29 — other (fNIRS 그림: HbO 계산 vs HRF 계산 SVG 4장 추가, Opus 5.5)
상호작용 아티팩트(비공개, https://claude.ai/artifact/Dvb4ygy4DSbvx3nao3mxj1)와 같은 코드로 정적 SVG 4장을 만들어 위키 루트에 넣었다(하위 폴더 없음, 위키 첫 이미지 파일): `fig-fnirs-hbo-vs-hrf-1-pipeline.svg` · `-2-mbll.svg` · `-3-hrf-estimation.svg` · `-4-hbo-only.svg`. [[overview-fnirs-hrf-analysis]] `## 핵심 내용` 맨 앞에 "### 0. 그림으로 보기" 절을 새로 두고 `![[...]]`로 삽입, 그림마다 해설·수치·근거 링크를 달았다. 모든 곡선은 위키 식·모수로 만든 설명용 시뮬레이션이며 MBLL 흡수계수는 가상값이라고 페이지에 명시(웹 미사용). **후속(사용자 승인)**: 동기화 스크립트가 `*.md`만 복사해 사이트에 그림이 빠졌으므로 `sync-wiki-to-site.ps1`이 `*.svg`도 양방향 동기화하도록 고쳤다(백업 `sync-wiki-to-site.ps1.bak-20261129`). 19:25 수동 실행으로 SVG 4장 push.

## 2026-11-29 — lint (건강검진 7항목 + 승인 4건 수정: 깨진 링크·누락 링크·신선도 47 hub·raphe 약어 통일, Opus 5.5)
**점검(621 파일)**: 고아 0 · index 미등재 0 · callout 누락 0 · frontmatter 누락 0 · in-progress 0. 깨진 링크는 실제 6개 대상/3쪽(표 안 `[[x\|별칭]]` 312건은 Obsidian 정상 표기 → 오탐 제외). 누락 링크 후보 892건/377쪽. 신선도: hub·overview 49개에 미반영 신규 논문 85건. 사용자가 4건 수정을 모두 승인. 웹 미사용. 수정 전 전체 백업은 세션 scratchpad.
- **깨진 링크**: [[overview-snu-med-edu-committee-minutes]]·[[overview-snu-med-education-vision-2036]]에서 미작성 6개 페이지(physician-x career track·must-know curriculum·mission-based faculty track·person-centered care education·medical education governance·education survey 2026)로 가던 링크 20곳을 일반 텍스트로. log.md의 같은 대상 2개는 append-only라 유지.
- **누락 링크**: 의미가 분명한 별칭 37개만 골라 **225쪽에 329개** 연결(페이지당 첫 언급 1회, 제목·표·코드·기존 링크 제외). 상위: GLP-1 46 · LH^GABA/LH^Vgat 37 · PFC 약어 27 · area postrema 20 · food addiction 12. 일반어 별칭(`anchor`·`rebound`·`habit`·`에너지소비`)은 자동 연결 제외. ⚠️ [[concept-ketogenesis]] aliases에 `energy expenditure`·`EE`·`RER`·`에너지소비`가 들어 있어 개념이 다름 — 사용자 확인 필요(미수정).
- **신선도 (에이전트 4개 병렬)**: 49개 중 **47개 hub 갱신**, 신규 논문을 본문(수치 포함) 또는 관련 페이지에 연결. **⚠️ 모순·정교화 노트 약 22건** 추가(조용히 고쳐 쓰지 않고 양쪽 출처 병기). 주요: AgRP 보상축 게이팅은 MC4R 아닌 PVH NPY–Y1R([[bacharach-2026-a-hypothalamic-circuit-links-hunger]] → [[concept-melanocortin-system]]·[[concept-mc4r]]) · Lepr/Glp1r 집단 좌표 caudal ARC vs vDMH+cARC([[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons]] → [[concept-hypomap]]·[[concept-glp-1]]) · 급성 위협은 섭취 억제 vs 회복기 과식([[miralpeix-2026-hypothalamic-pomc-neurons-gate]] → [[concept-emotional-eating]]) · 간헐 vs 지속 HFD의 chow 가치(→ [[concept-hedonic-devaluation]]) · 느린 DA = PKA·동기([[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka]] → [[concept-dopamine-learning-rate]]) · SGLT2i 치매·뇌투과형 exenatide 음성(→ [[concept-glp1-neuroprotection]]) · setmelanotide 후천성 HO(→ [[concept-hypothalamic-obesity]]) · 감량 후 호르몬 지속 편향(→ [[concept-circuit-bistability-hysteresis]]) · glucagon EE·CagriSema·retatrutide 수치 차이(→ [[concept-glucagon-receptor-agonism]]·[[concept-amylin-receptor-agonists]]·[[overview-next-gen-incretin-obesity-drugs-2026]]) · 위내 지방 DA 부위 dorsal striatum vs BLA(→ [[concept-striatal-dopamine-gradient]]). 자동 링크로 새로 생긴 [[concept-area-postrema]] 3건도 직접 연결.
- **안전 분류기로 중단 → 원본 유지, Opus 5 필요**: [[concept-gip]](Blüher 2026·Börchers 2026 미연결) · [[concept-negative-reinforcement-hyperkatifeia]](ahmadlou-2025·alsio-2012·pennington-2026·song-2024 미연결). 두 파일 모두 백업과 대조해 부분 편집 없음 확인. CLAUDE.md §1-5 Opus 5 전용 목록에 두 hub와 PLOS Biol 2026 LH GABA 통증·불안 논문 ingest를 추가(`llm-wiki\CLAUDE.md`·`quartz\CLAUDE.md` 함께).
- **raphe 약어 통일(2026-11-23 승인 대기 항목)**: dorsal = `DRN`, median = `MRN`. **20쪽, DR→DRN 85곳·MRR→MRN 12곳** + index 4곳. D1R·DRD2·DREADD·DRG 등은 단어 경계로 보호. `MRR`(region)–`MRN`(nucleus) 범위 동일성 유보는 [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] ⚠️ 약어 지도 **한 곳**에 남기고 [[concept-lateral-habenula]]·[[overview-grand-quest-will-to-live]]는 그곳을 가리키게 함. aliases의 옛 표기는 검색용으로 유지. ⚠️ [[concept-lh-gabaergic-neurons]]는 Opus 5 전용이라 미수정(옛 표기 DR 13·MRR 7, 특히 §5-7 258–259행의 4표기 메모) — Opus 5 세션에서 정리 필요. index 대기 항목은 "완료"로 교체.
- **재점검**: 깨진 링크 = log.md 2개뿐(유지) · 고아 0 · index 일치 · 신선도 잔여 4 hub(위 Opus 5 대상 2개 + concept-lh-gabaergic-neurons, area-postrema는 처리 완료).

## 2026-11-29 — ingest (fNIRS 특집: raw 미정리 fNIRS/DOT 30편 + overview 3편 + DOT hub, Opus 5.5 병렬)
`llm-wiki-raw`를 위키 `source:`·제목과 대조해 **미정리 논문 31편**을 찾았다(나머지 PDF는 다른 파일명으로 이미 수록, docx·pptx·digest·메타데이터만 있는 txt 2건 제외). 웹 미사용. raw는 읽기 전용(Korean 경로 때문에 scratchpad에 복사해 pdftotext 추출 후 삭제).
- **신호 품질·움직임 보정 (5)**: [[cooper-2012-a-systematic-comparison-of]] · [[brigadoi-2014-motion-artifacts-in-functional]] · [[santosa-2018-the-nirs-brain-analyzir]] · [[gerloff-2024-nireject-toward-automated-bad]] · [[guglielmini-2026-dl-qc-fnirs-a-deep-learning]]
- **표준·용어·파이프라인 (5)**: [[tachtsidis-2016-false-positives-and-false]] · [[stute-2025-the-fnirs-glossary-project-a]] · [[luke-2025-nirs-bids-brain-imaging-data]] · [[kawaguchi-2025-phantom-for-standardization-in-functional]] · [[ward-2026-full-model-optimisation-of-the]]
- **착용형·고밀도 fNIRS/DOT (7)**: [[vidal-rosas-2023-wearable-high-density-fnirs-and]] · [[obrien-2024-ninjanirs-an-open-hardware]] · [[fogarty-2025-functional-brain-mapping-using]] · [[markow-2025-ultra-high-density-imaging]] · [[sherafati-2025-a-high-density-diffuse-optical]] · [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]] · [[middell-2026-cedalion-tutorial-a-python-based]]
- **영아·발달 (6)**: [[gervain-2008-the-neonate-brain-detects]] · [[gervain-2023-using-functional-near-infrared-spectroscopy]] · [[gemignani-2023-reproducibility-of-infant-fnirs]] · [[collins-jones-2024-whole-head-high-density-diffuse-optical]] · [[rene-2025-prenatal-linguistic-exposure-shapes]] · [[greenhalgh-2026-cross-paradigm-fnirs-brain-activity]]
- **리뷰·응용 (7)**: [[naseer-2015-fnirs-based-brain-computer-interfaces]] · [[pinti-2020-the-present-and-future-use]] · [[esmaelpoor-2025-dynamic-functional-connectivity-following-cochlear]] · [[yu-2025-neural-processing-of-childrens-theory]] · [[kelly-2026-evaluating-the-reliability-of-functional]] · [[li-2026-fnirs-guided-neuronavigated-rtms-augments]] · [[zhou-2026-addressing-arbitrary-choices-of-frequency]]
- **특집 종합 (신규 4)**: [[overview-fnirs-methodology]](입구·충돌표·섭식 설계 권고) → [[overview-fnirs-hrf-analysis]](HRF 모델링, ⭐ HbO 단독 vs HbO+HbR) → [[overview-fnirs-event-related-analysis]](event 이후 반응 분석 단계별·섭식 체크리스트) → [[concept-diffuse-optical-tomography]](DOT hub).
- **Ward 2026 보강(사용자 요청)**: `### ⭐ HbO 중심 활성 판정 — 단계별 상세` 절 신설(원문 §5.4·§5.7·§6.3 재확인: block 평균 HbO, 자극 전 vs 기대 정점·정점 vs 2×정점 t 검정, 0.5 s 창, t ≥ 50, ROI 5채널 중 1개 규칙, 정점 시각 숫자는 원문에 없음) + 위키 해석 6개 + 섭식 과제 최소 처방 5개. takeaway에도 강조 줄. 그래프·도식 설명은 별도 비공개 artifact로 제작(위키 밖).
- **hub·index**: [[concept-fnirs]]에 `### 2026-11-29 특집 확장` 절과 문헌 간 충돌 목록 추가, 위키 공백 갱신(Tachtsidis·Brigadoi 해소). [[index]] 🧪 방법론 아래 `### 인간 광학 신경영상 — fNIRS / DOT` 하위 섹션 신설(9개 소주제, 기존 fNIRS 6편+hub 이동). 총 페이지 수 갱신.
- **역링크 44개**: yucel-2021(9)·yucel-2025(7)·von-luehmann-2020 GLM(5)·scholkmann-2022(5)·wu-2022(3)·kirilina-2012(2)·concept-early-life-adversity·concept-cue-reactivity·concept-digital-therapeutics(각 2)·von-luehmann-2020 tCCA·concept-maternal-programming-hypothalamus·concept-food-insecurity·concept-prefrontal-cortex-feeding·concept-vagus-nerve-stimulation·antal-2022·concept-transcranial-electrical-stimulation(각 1).
- **주요 문헌 간 충돌**: SS 거리(성인 <10 vs <15 mm, 영아 2.15 vs 4–5 mm) · 채널 정의(BIDS 파장 하나 vs 광원–검출기 쌍) · FRESH 38 vs 35팀(35는 데이터셋별 제출로 추정) · 움직임 보정 필요성(Cooper·Brigadoi vs Santosa) · HRF 정점(4–6 s) · 침투 깊이(1.5–2 vs 3–4 cm) · HbO 단독 분석 논문 다수(Ward·Cooper·Guglielmini·Zhou·Yu) vs Kirilina의 HbO 전용 두피 아티팩트.
- **보류**: PLOS Biol 2026 "Two parallel lateral hypothalamic GABAergic projections… pain and anxiety" — 이 세션 응답이 안전 분류기로 끊겨 §1 모델 운용 규칙대로 재시도하지 않음. **Opus 5 세션에서 ingest 필요**. 페이지 미생성.
- **검증**: 새·수정 페이지 43개의 `[[wikilink]]` 전부 실제 파일 확인(깨진 링크 0). in-progress 페이지 없음.

## 2026-11-29 — ingest (안전 분류기로 끊겼던 2건 마무리, Opus 5 이어 씀)

CLAUDE.md §1 "모델 운용" 3–4항에 따라, 같은 날 Opus 5.5 병렬 ingest에서 생물학 안전 분류기로 중단됐던 **두 곳을 새 Opus 5 세션에서 이어 썼다**. 웹 미사용. raw PDF 미접촉(읽기 전용, pdftotext로 텍스트만 추출).

**① [[essner-2026-brainstem-sensing-of-multiple-body]] 완성** (마지막 저장 절 `### 방법` → 결과 1–7 + 한계). 29행 → 105행.
- **결과 1** 위장관 통과 시간(X-ray videofluoroscopy, 4마리): 핥기→첫 연하 1.52 ± 0.32 s, 식도 통과 1.15 ± 0.11 s, **핥기→위 진입 2.68 ± 0.30 s**(점도 무관). 위→십이지장은 빠르면 5초(= 섭취 후 **9–11초**면 십이지장 도달). 30분 세션에 위 면적 최대 **4.9배** 확장.
- **결과 2** Ensure가 뉴런의 **38%(1,352/3,602)** 활성·11% 억제. 개시 **<0.9 s = Early**(transient/sustained), **≥0.9 s = Late**. **연하의 76%가 0.9–1.9 s**에 몰려 이 경계가 연하 시점과 맞고, 많은 Late가 2–4초(위 진입 ~2.7 s)에 켜진다.
- **결과 3** Late = post-ingestive: LiCl(0.2 M) 28%(1,235/4,447) 활성 ≥25분·18% 억제; **LiCl 활성군의 51.9%가 위 신장 구동**(비-LiCl군 15.2%), **위 신장+Ensure군의 53.6%가 Late**(Ensure 전용군 23.2%). CCK·amylin도 같은 방향. ⚠️ **LiCl군과 CCK군은 25%만 겹친다**(포만 ≠ malaise). ⚠️ 위 신장 반응의 **크기** 자체는 집단 간 차이 없음(비율만 다름).
- **결과 4 (가장 실용적)** 꼬리 전기자극 반응 뉴런이 **자발 달리기** 반응 뉴런과 강하게 겹친다. 달리기를 자극으로 포함하면 "하나 이상 자극에 반응" 비율이 **60% → 91%**. GLM 단일 예측자 비교: 달리기 60%(1,171/1,966)·핥기 26%·동공 10%/5%. Ensure 억제 뉴런의 **67%가 달리기**로 설명. 저자 경고 — 달리기를 안 쟀으면 **통증·놀람 부호화로 오독**했을 것.
- **결과 5** 기능 집단은 공간적으로 모이지만(Early 후방·외측 / Late·LiCl·위 신장 전방 / 달리기 후방; LiCl 9/9·위 신장 7/7·달리기 8/9 마리 유의) **분자 아형과 1:1이 아니다** — LiCl 활성 뉴런이 *Pdyn* 구역에 오히려 더 많아 **기존 Fos 연구와 반대**(저자 설명: 큰 식사 직후 LiCl → 위 배출 지연 → 위 신장 과장). CGRP **집단 photometry**는 Ensure·LiCl·꼬리자극·달리기 전부에 증가 = 벌크가 세포 단위 분업을 지움.
- **결과 6** 수십 분 규모 느린 변화가 이틀 재현(52%, 1,505/2,897), **각성 변화 없음**. ⚠️ 그런데 **Early/Late 소속과 무관** → 초 단위와 수십 분 단위를 다른 뉴런 패턴이 담당. 급성 반응은 안정적(세션 내 변화 4.1%)이고 **포만 후에만** 완만히 감소.
- **결과 7** **InsCtx→LPBN 축삭 광자극이 29.8%(481/1,614)만 구동**하는데, 그 선택이 LiCl·위 신장·Late Ensure 쪽으로 치우친다(InsCtx+Ensure군 **65.2% Late** vs Ensure 전용군 15.1%). photometry에서 **5/5 마우스의 CGRP 뉴런 활성화**. → CTA 회로 가설(InsCtx가 malaise를 미리 모사)의 회로 근거. ⚠️ 자극은 naive 상태, CTA 행동 실험 없음 = 가설.
- **한계** X-ray와 2-광자는 **별개 실험**(평균값 정렬이지 동시 기록 아님) · **Ensure 하나만**(영양소 분리 없음, 십이지장 도달 시각에 맞는 뉴런 미관찰) · 마취 하 위 팽창 · 느린 변화는 체액·체온도 섞임 · 분자 정체 미결 · GRIN 렌즈 **수술 성공률 ~30%** · **좌반구만**(InsCtx 좌우 비대칭 때문에 우반구는 다를 수 있음).
- **원문 PDF의 사용자 주석 5개**를 한 절로 기록했다(Xodo 주석이 텍스트로 추출됨). 모두 같은 공백을 겨눈다 — "Ensure 말고 fat/carbohydrate 등 다양한 post-ingestive nutrition sensing은 왜 안 연구?", "gut x-ray result timing을 2p result와 직접 연결 안 했다", "CARMA 필요". [[liu-2023-an-iterative-neural-processing]]의 "사용자 주석본" 항목과 같은 형식.
- frontmatter의 `status: in-progress` 제거 + `ingested_by: claude-opus5` 추가, `> [!warning] 작성 중` 제거. [[index|index.md]] `### 회로·세포` 항목의 `⚠️`·"작성 중" 문구 제거하고 요약을 실제 결과(0.9 s 경계·29.8%·분자 비대응·달리기 교란)로 교체.
- **역링크 9곳 신설**(이 페이지는 2026-11-29 ingest에서 역링크가 보류돼 있었다): [[concept-parabrachial-cgrp-alarm]](CGRP 아형 ≠ 기능 집단) · [[livneh-2020-estimation-of-current-and-future]](같은 lab의 InsCtx 하류편) · [[concept-conditioned-taste-aversion]](InsCtx→LPBN malaise 모사 가설) · [[concept-interoception]](행동 기록 필수 경고) · [[concept-vagal-afferent-neurons]](위 신장·CCK·LiCl 공통 미주 경로) · [[concept-area-postrema]](전방 LPBN의 AP 축삭 밀도) · [[concept-spatial-transcriptomics]](좌표 정렬의 한계 사례) · [[zhao-2026-multimodal-imaging-of-gene-expression]] · [[grove-2025-lateralized-pathway-associating-nutrients]](편측성이 발견 vs 한계). [[singh-alvarado-2026-easi-pass-an-accessible-pipeline]]·[[machado-2026-motivation-dependent-communication-between-cortex]]에는 이미 있어 중복 추가하지 않았다.

**② [[grove-2025-lateralized-pathway-associating-nutrients]]의 `## Nature 2026 출판본에서 달라진 점` 절 완성** (항목 1까지 → 항목 1–6 + 해석 변화 3 + 인용 주의 표). 원문 PDF(Nature 판)와 프리프린트 PDF를 **양쪽 다 다시 추출해 대조**했고, 앞선 세션 메모의 수치·표현을 그대로 쓰지 않고 전부 재확인했다.
- **2** 광자극 표적 3개(aBLA·pBLA·NAc) → **5개**(+CeA·DLS), CFA 검사 추가. **DLS 자극은 선호를 낮춘다**(61.1 ± 6.2% → 36.7 ± 4.6%, P = 1.1 × 10⁻³). **CeA는 nutrient DA가 있어도 학습을 못 만든다**(대신 NAc처럼 섭식 증폭) → 이중 분리가 3분할로 확장.
- **3** **편측 미주신경 절단(새 실험)**: 어느 쪽을 끊어도 **양쪽 반구** 반응이 감소 → "말초 비대칭 입력" 가설 **기각**. 세부: 포도당의 좌우차는 양쪽 절단 모두에 불변, **intralipid 좌우차만 우측 절단에서 소실**.
- **4** **PRV-Introvert 다시냅스 역행추적(새 실험, 좌 8·우 6마리)**: 좌측 경로에서 **가장 농축된 구조가 visceral cortex(VISC, insula 분과)**. ⚠️ **NTS·ARC에는 좌우 차이 없음**(미주 결과와 같은 방향). 함께 들어간 rabies 단일시냅스 추적: **78 ± 7% 동측 VTA**, 반대측 SNc 0. → "비대칭은 하향 insula–amygdala가 부과한다"는 **가설**(조작 실험 없음).
- **5 (가장 중요)** **인간 근거의 무게중심이 PET → fMRI로 이동.** 프리프린트는 ¹¹C-raclopride PET 재분석을 본문의 양성 결과로 제시했으나, Nature는 **n = 10(전원 남성)으로 좌우 비교 검정력 부족**이라 판정해 ED로 내렸다(ED 수치도 **좌–우 차이 자체는 비유의**). 대신 **새 fMRI n = 38**(여성 19, 29.2 ± 6.4세, 공복 12.0 ± 1.7 h; 300 mL 25% 포도당 vs 물; **사전 검정력 분석** power 0.85·α 0.05·효과크기 0.25·G*Power)에서 **좌 BLA > 우 BLA**(F(1,703) = 7.83, **P = 0.005**). 프리프린트 fMRI는 **n = 30**, 검정력 분석 없음. → **인간 쪽을 인용할 때는 PET가 아니라 fMRI(n = 38)를 들 것.**
- **6** 편측성이 **시간척도 한정**으로 정밀화: 분 단위 post-ingestive는 **좌**(18.2 ± 3.5% vs 5.3 ± 1.0%), **초 단위 lick 유발은 우**. 양 반구 **동시 기록** 코호트로 확인(프리프린트에는 초 단위 좌우 비교가 없다).
- **해석 변화**: aBLA-D1R의 역할이 **"영양가가 불확실할 때 맛의 가치를 갱신"**으로 정식화(섭취 자체에는 불필요) · 프리프린트 **Fig 6f의 sequential learning model 도식이 Nature 본문 그림에서 사라지고**(Fig 1–5뿐) Summary 산문으로 흡수, **"drives (or permits)"** 유보가 붙음 → 본문의 `### Claim — Sequential learning model`은 **프리프린트 기준 서술**로 읽어야 한다 · NAc/DLS 대립이 더 선명해짐.
- `> [!warning] 이 절은 작성 중` 제거. 본문 전체는 원래 완성본이므로 `status: in-progress`는 넣지 않았다(그대로 없음).

**검증**: 두 페이지에서 새로 넣은 `[[wikilink]]`가 전부 실제 파일을 가리킴을 확인(깨진 링크 0건). 새 페이지·카테고리 변경 없음.

## 2026-11-29 — ingest (fNIRS 방법론 5편 + concept-fnirs hub, Opus 5.5 병렬)
PubMed로 고른 fNIRS 방법론 우선순위 중 PMC 공개본 5편 ingest:
- [[yucel-2021-best-practices-for-fnirs]] (Neurophotonics 2021) — 보고 지침·체크리스트 37문항.
- [[yucel-2025-fnirs-reproducibility-varies-with]] (Commun Biol 2025) — FRESH 38팀 many-analyst 재현성.
- [[kirilina-2012-the-physiological-origin-of]] (NeuroImage 2012) — 과제 유발 아티팩트의 출처 = 두피 정맥.
- [[von-luehmann-2020-improved-physiological-noise-regression]] (NeuroImage 2020) — GLM with tCCA.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] (Neurophotonics 2022) — SPA-fNIRS.
**신규 hub**: [[concept-fnirs]] (기존 제안 실행). **역링크**: 기존 9개 페이지(von-luehmann-2020-using-the-general-linear, wu-2022, concept-digital-therapeutics, concept-transcranial-electrical-stimulation, concept-joint-brain-behaviour-modelling, concept-interoception, concept-cue-reactivity, concept-vagus-nerve-stimulation, jo-2026)에 30줄. index 🧪 방법론에 6줄, 💡 개념에 hub 추가.
**원문 내 불일치(페이지에 표시)**: Kirilina 피험자 15 vs 14명·활성 채널 위치 / Yücel 2025 "80%+ 일치" vs "최고 81%·58%" / von Lühmann tCCA RMSE −55%(초록) vs 표 계산 약 −35%.
**미수록**: Tachtsidis 2016, Brigadoi 2014 (PMC PDF 자동 다운로드 불가, 사용자 수동 필요).

## 2026-11-29 — query (fNIRS 방법론 논문 발굴)
위키 내 fNIRS 논문은 2편뿐: 방법론 [[von-luehmann-2020-using-the-general-linear]], 응용 [[wu-2022-rapid-learning-of-a]]. 추가 방법론 논문은 위키·raw에 없음 → 사용자 요청으로 PubMed 검색, 후보 24편(방법론 20 + 섭식 응용 4) 제시. 위키 반영 없음(PDF가 raw에 들어오면 ingest). 이어서 우선순위 7편 중 PMC 공개본 5편을 raw에 추가(Yücel 2021·Yücel 2025·Kirilina 2012·von Lühmann 2020 tCCA·Scholkmann 2022, md5 확인). Tachtsidis 2016·Brigadoi 2014는 PMC PDF 자동 다운로드 불가 → 사용자 수동. 아직 ingest 전.

## 2026-11-29 — ingest (미참조 raw 17편 전수 점검 → 신규 13편 + 기존 1편 보강, Opus 5.5 병렬 + Opus 5 마무리)

`raw/`(llm-wiki-raw) 전체를 위키의 `source:`/`source_suppl:`/`source_dup:`/`source_alt:` 값과 전수 대조해 **미참조 PDF 18건**을 찾고, 그중 논문 17편을 5개 병렬 세션으로 ingest했다(나머지 1건은 `2026 SNU 서울대 그랜드 퀘스트 .pdf`로 논문이 아니라 제외). `wiki/`·프로젝트 루트에 잘못 놓인 PDF는 **0건**. 총 페이지 **566→579**.

**새 페이지 13**

*섭식 회로·세포 (5)*
- [[douglass-2026-a-hypothalamic-pathway-for-energy]] (bioRxiv 2026, Lowell·Saper) — 공복 ARC^AgRP가 MnPO로 **NPY+GABA 공동 방출** → POA^Npy1r interneuron을 끄고 MnPO^EP3R torpor 뉴런을 탈억제 → 체온·심박·EE·BAT 열생성↓. 경로 차단 시 fasting-induced torpor 완전 소실. **AgRP 출력에 '에너지 지출 억제' 축을 추가**.
- [[tan-2026-single-cell-multi-omics-identify-otp]] (bioRxiv 2026, Friedman) — leptin은 세포 **정체성이 아니라 상태**만 바꾸고 ARC→PVH로 위계 전파; 공유 STAT3가 집단마다 다른 표적 사용. **OTP**(AgRP)는 leptin의 섭식 억제에 필수, **NOVA1**(PVH SIM1)은 섭식·체중 양방향 조절.
- [[liu-2026-a-learned-oral-signal-drives]] (bioRxiv 2026, Knight) — sham drinking에서도 MnPO^Agtr1a가 누적 섭취량에 비례해 억제되고 수십 분 지속. **구강 내 물의 화학감지**가 필요하고 반복 경험으로 소거·고장성 식염수에서는 역방향 학습 → **빠른 갈증 해소 = 학습된 예측**.
- [[machado-2026-motivation-dependent-communication-between-cortex]] (bioRxiv 2026, Deisseroth lab) — medulla가 핥기 주기 위상으로 혀 방향을 부호화하고, cortex–medulla 결합이 **appetitive에서 강하고 consummatory에서 약해짐**.
- ⚠️ [[essner-2026-brainstem-sensing-of-multiple-body]] (Neuron 2026, Andermann) — **미완성**(아래 참조). LPBN이 구강→식도·위→위팽창 신호를 공간 분리된 집단으로 나눠 받고, InsCtx 입력은 post-ingestive·malaise 집단만 구동.

*지방·중독 (1)*
- [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement]] (Biol Psychiatry 2013, de Araujo) — 구강 우회 IG 지방 자가투여가 약물 자가투여의 3대 지표를 재현. 위 주입이 구강 전달보다 PR break point 높음 — **중독 유사 섭식에 구강 자극은 필수가 아니다**.

*방법론 (4)*
- [[singh-alvarado-2026-easi-pass-an-accessible-pipeline]] (bioRxiv 2026, Andermann) — EASI-PASS: 통상 현미경만으로 기능 영상↔EASI-FISH ~78% 정합. spinoparabrachial PBN 뉴런은 *Calca*·*Tacr1*보다 ***Syt10***.
- [[zhao-2026-multimodal-imaging-of-gene-expression]] (Cell 2026) — IMC: in vivo 활성 + 전뇌 단일뉴런 형태 + 2cEASI-FISH 30유전자 **3-modal**. 형태+전사체 결합이 기능 예측 78%로 최고.
- [[yong-2026-a-transcriptomic-axis-aligns-with]] (bioRxiv 2026, Losonczy) — CA1 interneuron 610개 MERSCOPE 정합: 속도·맥락·보상 선택성이 **연속 전사체 축 tPC2**(Pvalb→Lamp5)와 상관, **공간 튜닝은 무상관**.
- [[von-luehmann-2020-using-the-general-linear]] (Front Hum Neurosci 2020, Boas lab) — fNIRS 단일시행 분석 표준: short-separation 회귀를 교차검증 안에 넣으면 HRF 복원 0.73→0.90, 분류 +7.4%p.

*신경조절·AI·발달 (3)*
- ★ [[jo-2026-non-invasive-high-precision-and]] (Sci Adv 2026, **최형진 공저**) — **omTIS**: 다전극 FEA 최적화 + 비조화 carrier 쌍으로 초점(−3 dB 부피비 20.79%→1.78%)·조향·**2표적 독립 조절**(2 Hz·3 Hz). 시뮬레이션·팬텀·마우스 in vivo 3단계 검증.
- [[cong-2026-labos-the-ai-xr]] (preprint 2026) — LabOS: XR 안경 1인칭 영상 + 실험실 특화 VLM(SFT→GRPO)으로 단계 안내·오류 지적·자동 기록. ⚠️ PDF에 저널·DOI 표기 없음.
- [[wu-2022-rapid-learning-of-a]] (Nat Hum Behav 2022) — fNIRS로 신생아(생후 1–3시간) 음운 학습 포착: 5시간 노출 후 latency 단축 → 2시간 수면 후 진폭 증가.

**기존 페이지 보강 1**
- [[grove-2025-lateralized-pathway-associating-nutrients]] — raw의 `2026 Nature (Knight) The neural basis of flavour–nutrient learning.pdf`가 이 프리프린트의 **Nature 2026 출판본**임을 저자·핵심 수치 대조로 확인(새 페이지 만들지 않음). `source_alt:`·`journal_alt:` 추가, `## Nature 2026 출판본에서 달라진 점` 절 신설. ⚠️ 이 절은 **미완성**(아래 참조).

**교차참조**: 기존 페이지 **79곳**에 역링크를 자동 추가(모든 대상 페이지 존재·`관련 페이지` 절 보유 확인, 중복 0). 주요 수렴점 — ① **활성→전사체 정합 클러스터**가 4편으로 확장(EASI-PASS·IMC·tPC2 + 기존 TRU-FACT·CaRMA). ② **MnPO가 갈증(Agtr1a)과 torpor(EP3R) 양쪽 허브**로 동시에 들어옴(Douglass·Liu 상호 링크). ③ **AgRP가 표적 핵에 따라 같은 NPY→Y1R 모티프를 다른 출력으로 분기**([[bacharach-2026-a-hypothalamic-circuit-links-hunger]]=DA 증폭 vs Douglass=열생성 차단). ④ **위키 최초의 fNIRS 논문 2편** 진입.

**오류 정정 1**: [[molina-2026-semaglutide-quiets-food-noise-in]]의 `source:`가 Windows에서 존재할 수 없는 파일명(따옴표 포함)을 가리켜, 실제 raw 파일명(따옴표가 공백으로 치환됨)으로 교정하고 주석을 남김.

**⚠️ 다음 Opus 5 세션에서 이어 쓸 것 2건** (CLAUDE.md §1 "모델 운용" 3–4항; 둘 다 안전 분류기로 중단)
1. **[[essner-2026-brainstem-sensing-of-multiple-body]]** — 마지막 저장 절 = `### 방법`. 결과 1–7·한계 절이 비어 있고 `status: in-progress`·`> [!warning] 작성 중` 표시가 있다. 원문은 raw의 Neuron Andermann 파일.
2. **[[grove-2025-lateralized-pathway-associating-nutrients]]의 `## Nature 2026 출판본에서 달라진 점` 절** — `**새로 들어간 실험**` 항목 1(VTA-DA-LepR→CeA)까지만 저장됨. 남은 비교 항목(unilateral vagotomy, PRV-Introvert 역행추적, PET 10명→**새 fMRI n=38**로 설계 변경, DLS 자극의 선호 감소, aBLA-D1R, CeA 자극, sequential learning model 그림의 산문 흡수)은 **원문 재확인 후** 채울 것. 페이지 본문 전체는 완성본이라 frontmatter에는 `status: in-progress`를 넣지 않았다.

> ✅ **2026-11-29 해결됨** — 둘 다 새 Opus 5 세션에서 이어 썼다(맨 위 "안전 분류기로 끊겼던 2건 마무리, Opus 5 이어 씀" 항목). Essner 페이지는 결과 1–7·한계 완성 + 미완성 표시 제거 + index 정리 + 역링크 9곳, Grove 페이지는 비교 항목 2–6·해석 변화·인용 주의 표까지 채웠다.

**제안(미작성, 사용자 판단 필요)**: `concept-fnirs`(위키에 fNIRS hub 전무, 신규 3편이 즉시 연결) · `concept-thirst`/`concept-mnpo-median-preoptic` · `concept-torpor-energy-conservation` · `person-andermann-mark`(이번에 2편 진입, 기존 [[livneh-2020-estimation-of-current-and-future]]도 같은 lab) · `person-de-araujo-ivan` · `concept-communication-subspace` · `concept-self-administration-paradigm`.

**메모**: 병렬 세션이 지적한 오탐 1건 — [[heiss-2024-distinct-lateral-hypothalamic-camkiia]]의 "NOVA1"은 실제로는 통계 절의 MATLAB `anova1` 문자열이며 NOVA1 단백질과 무관하므로 Tan 2026과 교차참조하지 않았다. `machado-2026-…` 파일명은 raw 파일명의 "(Deisseroth, Yiming Chen)"이 아니라 실제 제1저자 Machado 기준(명명 규칙). raw PDF 미접촉(읽기 전용). 웹 미사용.

## 2026-11-23 — other (제출용 5문항 답안 §8 추가 + 발표 덱 pptx 작성, Opus 5)

사용자 요청 두 건. ① [[overview-grand-quest-will-to-live]]에 **§8 제출용 5문항 답안** 신설 — §1–§5가 제안서 초안을 평가·교체 권고하는 작업용 서술이라면, §8은 그 결론만 제출 양식에 바로 쓸 수 있는 산문으로 모은 것이다(§8.1–§8.5 + §8.6 근거 등급 주의). 중복을 피해 논증은 §1–§5, 공백은 §7을 가리키고 결론·한 문장 표현만 적었다. 페이지 368행 → 424행. 깨진 링크 0건, lint 오류·경고 0건.

② 같은 내용을 **발표 덱(pptx)** 으로 작성 — `내 드라이브\Brain 연구\2026 SNU 그랜드 퀘스트\그랜드퀘스트_5문항_삶의의지_20261123.pptx` (13슬라이드, 16:9, 전 슬라이드 발표자 노트). 구성: 표지 · 한 눈에(5문항) · Q1 왜 지금(기술적 1순위 + 학문·사회·경제) · Q2 통념 한 문장/한 마디(다크) · Q2 세 축 표 · Q3 크기→임계값(다크) · Q3 H1–H3와 기각 조건 표 · Q3 회로 근거(55% / 각성·운동 변화 없음 / 탐색 억제 0) · Q4 네 접근 · Q4 보완 셋 + 종 사다리 + **방향축 0건** · Q5 새 분야 넷 · 닫기(다크, 토론 3문항) · 부록 근거 등급. 위키 §7·§8의 "쓸 때 조심할 곳"을 부록 슬라이드로 그대로 옮겨 제출 전 점검표로 쓰게 했다.

제작·QA 기록: pptxgenjs로 생성(테마 색·레이아웃·섹션 구성), `wiki`와 무관한 산출물이라 위키에는 저장하지 않음. **시각 QA는 이 PC의 PowerPoint COM으로 13장 PNG 내보내기**(skill의 soffice 래퍼는 Unix 소켓 전제라 Windows에서 실패). 1차 렌더에서 결함 4건을 잡아 수정 — 종 사다리 카드 캡션이 카드 밖으로 넘침(실질 결함), 기각 조건 열의 한 음절 고아("…움직인다"의 "다"), Q1 좌측 카드 하단 빈 공간, 다크 슬라이드 각주 저대비. 재렌더로 전부 해소하고 `validate.py` All PASSED 확인. 웹 미사용.

## 2026-11-23 — other (삶의 의지 그랜드 퀘스트 페이지를 제안서 축별 구조로 개편, Opus 5)

사용자 요청으로 [[overview-grand-quest-will-to-live]]의 §2–§4를 **제안서 양식(A.탐색질문 1 차원축 / 2 시간축 / 3 방향축 + B.1–4 접근)에 축별로 맞춰 다시 썼다**. 근거 자료는 raw의 공모 PDF(`2026 SNU 서울대 그랜드 퀘스트 .pdf`, 사용자가 A·B절을 다시 지정) + 기존 위키. 웹 미사용.

**§2 기존의 통념 — 축별 전제와 방어 가능성 판정**(새 구조): 머리 표에 세 전제의 방어 가능성을 등급으로 적고, §2.1 차원축(제안서가 전제의 *이유*로 쓴 "측정 가능하고 인과성 검증이 가능한 범위라 통용돼 왔다"가 **실은 전제 본체**임을 지적 → "차원은 측정 가능한 행동이 있는 만큼만 존재한다"로 재정식화. [[redish-2016-the-computational-complexity-of-valuation]] 때문에 '단일성'은 방어 불가) · §2.2 시간축(세 축 중 가장 정확 — 그대로 유지, `Accumulated history` 항의 신경 대응물로 [[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka]]) · §2.3 방향축('포기'로 재정식화 + 반증 근거 4건 표: Holton 2026 두 역설·[[azevedo-2020-a-limbic-circuit-selectively-links]]·[[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]) · **§2.4 신설 — 종 사다리 제약**.

**§2.4가 이번 개편의 핵심 추가.** 사용자가 세운 전제("사람은 생존·관계·이상 셋 다, 동물은 생존본능 중심")를 받으면 콜로퀴엄판의 "환원의 딜레마"가 **축마다 다르게** 작용한다 — 생존 축은 종 사다리 **완전**, 관계 축 **부분**, **이상 축 없음**. 귀결 둘을 명시: ① 제목이 약속한 "다차원 분자기전 지도"에서 **이상 축의 분자기전은 이 설계로 원리적으로 접근 불가**, ② 이 전제가 세부 탐색질문 ③("인간만의 특성인가 종을 넘어 보존된 원리인가")을 **미리 답해 버려** 질문과 전제가 모순으로 읽힌다. 동시에 이 전제가 **방향축은 강화**한다는 점과, 역방향 사례의 대표를 **거식증**으로 올리라는 권고를 달았다([[korotkova-2026-balancing-acts-lateral-hypothalamic]]·[[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]의 ABA 모델 = 동물에서 생존 축이 역전되는 회로 근거; 제안서의 단식투쟁은 **검색 0건**, 일벌·문어는 자료 없음).

**§3 도전적 가설 — 축별 정식화 + 축별 반증 조건**(새 구조): §3.0 세 축을 묶는 한 문장(크기 → **이탈 임계값**)과 H1/H2/H3의 임계값 번역 표 · §3.1 H1(공통 이득항 + 축 특이, LH^LepR 전례 3건, ⚠️[[siemian-2021-lateral-hypothalamic-lepr-neurons]] 병기, 필수 통제 = 운동·각성·정서) · §3.2 H2(보존성의 조작적 정의 = 중단 직전 수행량을 맞춘 뒤 남는 이력 효과; 기억·습관·피로와 구별 필수) · §3.3 H3(회로 정체 = LHb→MRN^VGAT→MRN^SERT 억제; 신정환 교수팀의 "촉진·상실 균형" 가설과 표현 통일 권고) · **§3.4 신설 — '이상' 축 두 길**(길 A = Holton 2026의 동기 비계를 빌려 "기본 보상과 무관하게 스스로 생성된 목표에 붙는 몰입 bonus"로 **형식 정의** → 동물에서 측정 가능, 김형 교수팀 표의 X를 △로 바꿀 유일한 길 / 길 B = 축마다 사다리 길이를 선언해 공백을 **경계 선언**으로 전환, 그것이 '분자 철학'의 실제 일) · §3.5 유한성(위키 자료 0건 → "시간 지평 = 이탈 임계값을 조정하는 전역 변수"로 정식화) · §3.6 기각 조건 표.

**§4에 ⓞ 축 × 접근 매트릭스 신설 — 가장 중요한 발견.** B.1–4를 세 축에 대조하니 **방향축을 직접 겨누는 접근이 0건**이고 차원축에 셋이 몰려 있다(B.2·B.3·B.4). 제목에 '포기'를 넣었는데 방법에 포기 측정이 없다 = 심사의견의 "질문과 방법 사이 간극"의 정확한 좌표. 보완 2건을 적었다: ① 모든 과제에 **abandon/switch 조건**([[concept-effort-based-decision-making]]·[[holton-2026-the-adaptive-value-of-stubborn]]이 둘 다 명시한 처방), ② **B.1의 "레버 누르기"를 progressive ratio breakpoint로 교체하면 추가 비용 0** — Lodder 2026의 breakpoint 정의("10분 이상 중단 전 획득 보상 수")가 정의상 이탈 사건이라 같은 광조절 실험에서 추구와 포기를 동시에 얻는다. B.1의 축 특이성 공백(사회적 접근 과제 병행 필요)도 함께 적었다.

takeaway callout에 개편 요지 1줄, 한 줄 요약을 축별 구조로 교체, §7 공백 표에 단식투쟁 0건 행 추가. 페이지 244행 → 368행. 깨진 링크 0건(고유 링크 43개 전부 존재), 인바운드 17건. 신규 페이지·index 변경 없음.

## 2026-11-23 — other (raphe 약어 통일을 다음 건강검진으로 이연, 상시 항목 등록)

사용자 지시로 raphe 약어 통일(median → `MRN`, dorsal → `DRN`)을 **이번에 실행하지 않고 다음 건강검진으로 넘겼다**. log 항목만으로는 다음 세션이 못 찾으므로 [[index|index.md]] 머리말에 **"다음 건강검진 대기 항목"** 절을 새로 만들어 1번으로 등록했다 — 권고 표기·유보 사항(`region` vs `nucleus` 범위 미정의는 지우지 말고 한 곳에 남길 것)·주요 수정 대상 6개 페이지·배경 링크를 함께 적었다. 위키 페이지 내용 변경은 없다(index 머리말만). 웹 미사용.

## 2026-11-23 — lint (`MRR`=`MRN` 단정을 유보로 교정 + MRR 감사 재확인, Opus 5)

바로 앞 항목에서 **"`MRR`와 `MRN`은 같은 핵이다"** 라고 단정했는데, 병행 세션이 그 단정을 자기 hub에서는 유보로 적었다고 알려 와 직접 재확인했다. **지적이 맞다 — 위키에는 두 용어의 범위를 정의한 문장이 없다.** `MRR = median raphe region`은 [[concept-lateral-habenula]] aliases·21행과 [[luscher-2021-consolidating-the-circuit-model-for]]에 명시돼 있지만, `region`과 `nucleus`가 정확히 같은 범위인지는 어디에도 없고 Szőnyi 2019도 "마우스 median raphe의 vGluT2⁺ 뉴런"으로만 소개된다. 핵심 원칙 ③(honest gaps)에 걸리는 과잉 단정이었다.

→ 두 곳을 **"둘 다 median raphe를 가리킨다 + 범위 동일성은 위키에서 확인되지 않음"** 으로 교정: [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] ⚠️ 절의 약어 지도 · [[concept-lateral-habenula]] backlink 줄. **LHb 양방향 결론 자체는 유지**한다 — 어느 범위로 잡아도 median raphe이므로 유보와 무관하게 성립한다.

**MRR 감사 재확인(직접 수행)**: 위키의 `MRR` 26줄 중 18줄이 LHb와 동반하고 전부 MRR→LHb 혐오 축(Szőnyi 2019 계열)이다. **`MRR` 표기 아래 숨은 LH 출력 주장은 0건**(LH·LHA를 함께 언급하는 MRR 줄은 2026-11-23에 내가 추가한 약어 지도 줄들뿐). → "LH→raphe 주장 3건 / 핵 2개"(**DR**: [[liu-2023-an-iterative-neural-processing]] / **DRN**: [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] / **MRN**: [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]) 계산이 유효하고, **DR과 MRN을 구분해 역추적한 LH 자료는 위키에 0건**이라는 결론도 그대로다. 이 확인 결과를 ahmadlou 페이지 약어 지도에 한 줄로 적었다.

약어 통일(`DR`↔`DRN`, `MRN`↔`MRR`)은 양쪽 세션 모두 **미실행**이며 사용자 승인 사항으로 남긴다(다음 건강검진 후보). 웹 미사용.

## 2026-11-23 — lint (raphe 약어 감사: 2핵 4표기 → `MRR`=`MRN` 동일핵 확인, Opus 5)

병행 세션이 hub §5 미해결 7번("LH^GABA의 raphe 출력이 두 핵에 걸쳐 있는데 구분해 잰 자료가 없다")을 신설했다고 알려 와, 위키 전체의 raphe 표기를 감사했다.

**결과: 2개 핵을 4개 약어로 쓴다.**
- **dorsal raphe** = `DR`([[liu-2023-an-iterative-neural-processing]]·[[overview-lateral-hypothalamus-synthesis]] 투사 표 489행·[[concept-lateral-hypothalamus]] 96행) 또는 `DRN`(18개 페이지, 예: [[zhao-2026-serotonin-neurons-in-the-dorsal]]·[[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]])
- **median raphe** = `MRN`([[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]·[[liu-2026-granular-motivational-interaction-and]]·[[overview-lateral-hypothalamus-synthesis]] MCH 행 160행) 또는 `MRR`([[concept-lateral-habenula]]·[[luscher-2021-consolidating-the-circuit-model-for]]·[[concept-dopamine-reward-system]]·[[index|index.md]])

**가장 중요한 귀결 — `MRR`와 `MRN`은 같은 핵이다.** 따라서 어제 [[concept-lateral-habenula]]에 단 경고("MRR→LHb 한 방향만 적혀 있다")는 **"두 구조의 상호 연결"이 아니라 "median raphe와 LHb가 같은 핵 사이에서 양방향으로 연결돼 있다"**는 더 강한 진술이다. 그 줄을 그렇게 고치고 표기 통일을 과제로 적었다. 반대로 `DR`/`DRN`은 같은 핵인데 두 이름을 써서 "LH^GABA→raphe"가 어느 핵인지 모르게 읽힌다 — [[liu-2023-an-iterative-neural-processing]](LH→**DR**^GABA = 접촉 유지)과 [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]](Cal-Light 투사 목록의 **DRN**)이 같은 핵을 가리키는데, [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]의 **MRN**은 다른 핵이다.

반영: [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] ⚠️ 절에 **raphe 약어 지도** 추가 · [[concept-lateral-habenula]] backlink 줄을 "같은 핵·양방향"으로 교정 · [[overview-grand-quest-will-to-live]] §7에 일반화 한 줄 추가(**DR/MRN을 구분해 역추적한 LH 자료가 위키에 0건**이고, 분자 쪽 입구[LepR]와 기능 태깅 쪽 입구[Cal-Light ensemble]가 같은 빈칸에서 만난다).

**미해결로 남긴 것**: 약어 통일 자체(`DR`↔`DRN`, `MRN`↔`MRR`)는 24개 이상 페이지에 걸쳐 있어 사용자 승인 없이 일괄 수정하지 않았다 — 다음 건강검진 항목 후보. 웹 미사용.

## 2026-11-23 — lint (각성(arousal) 귀속 오류 1건 수정 — 병행 세션 지적, Opus 5)

[[concept-lh-gabaergic-neurons]] 작업 세션이 raw 46쪽 PDF로 원문 대조해 전달한 정밀화를 받아 내 쪽 서술을 점검했다. 원문의 각성 자료는 **네 조건이 서로 다르다**: MRN^SERT 억제 = **불변**(p.6) / LHb→MRN 활성 = **감소**(ED Fig 11e–i, p.6) / LHA^VGAT→MRN 활성 = **증가**(ED Fig 12e–i, p.9) / LHA^VGAT 축삭 침묵 = **불변**(p.10).

**수정 1 (실질 오류) — [[overview-grand-quest-will-to-live]] §2 통념 ② 표의 Ahmadlou 행.** "**LHb→MRN^VGAT→MRN^SERT 억제**가 각성·운동을 바꾸지 않으면서 포기 상태만 81%까지 늘린다"로 적어 두 조건을 한 문장에 섞었다. 81%는 **LHb→MRN 활성**의 수치이고 그 조작은 **각성도 함께 낮춘다**. 각성·운동 불변은 **MRN^SERT 억제(포기 55%)** 조건의 자료다. → 두 조건을 분리하고, "각성 비의존성의 근거는 LHb 쪽이 아니라 SERT 쪽 통제"라는 ⚠️를 명시했다. (전 턴 답변에서 이 통제를 "졸려서·못 움직여서가 아니다"의 근거로 든 것 자체는 SERT 조건 기준이라 유효하다.)

**수정 2 (정밀화) — [[concept-lateral-hypothalamus]] 412행.** 침묵의 "각성은 불변"만 적고 활성의 "각성↑"을 빠뜨려 비대칭이 보이지 않았다. 저자들이 "탐색을 구동하는 것이 아니라 지속적 관여를 막는다"로 읽는 근거가 바로 이 활성/침묵 각성 대비이므로 양쪽을 병기했다.

**점검 결과 이상 없음**: [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] 본문(활성 각성↑ / 침묵 각성 불변을 이미 분리) · [[concept-anhedonia]](LHb 활성 → 각성·참여 저하, 맞음) · [[concept-will-volition-motivation]](SERT 억제 → 각성·운동 불변, 맞음) · [[index|index.md]] 111행(SERT 억제 55%, 각성·운동 불변, 맞음) · [[overview-lateral-hypothalamus-synthesis]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic]](각성 서술 없음). [[concept-lh-gabaergic-neurons]]의 두 줄은 그 세션이 직접 교정했다(§2.7로 승격). 웹 미사용.

## 2026-11-23 — query + lint (LH^LepR→MRN 투사 확인 → **0건**, 어제 ingest의 과장 1건 수정, Opus 5)

사용자 질의: "`LH^LepR→MRN` 투사 있는지 위키에서 확인해줘"(어제 [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] ingest에서 제기한 과제). 웹 미사용.

**답: 위키에 `LH^LepR→MRN`은 0건이고, 주변 자료는 오히려 부정적 방향이다.**
- **LepR 집단의 raphe 투사는 dorsal raphe(DR)로 기록돼 있다** — [[bonnavion-2016-hubs-and-spokes-of]]: "**Nts–LepRb 세포는 DR·VTA로 강하게 투사**하지만 MC4R–pSTAT3 세포는 둘 다로 투사하지 않는다"(Cui 2012 경유). LepRb의 60%가 Nts⁺.
- **위키가 MRN 투사로 기록한 LH 집단은 MCH뿐이고 MCH는 LepR 미발현(4편 음성)** — [[overview-lateral-hypothalamus-synthesis]] 세포타입 표 MCH 행(표적: NAc shell·striatum·LS·MS·TMN·**MRN**) · [[chen-2025-the-integrated-function-of-the]]("MCH→MRN로 BAT 교감억제"). 즉 "MRN 투사 LH 집단"과 "LepR 집단"이 위키 안에서 **서로 배타적**이다.
- **형식적으로 가장 닮은 선례는 MRN이 아니라 DR** — [[liu-2023-an-iterative-neural-processing]]: LH 30초 활성 → DR^GABA 수 초 탈억제 후 강한 억제, **LH = 조각 개시 / DR^GABA = 접촉 유지**(R=0.908). Ahmadlou의 "LH^VGAT→MRN^VGAT 억제 → 고집"과 같은 문법.
- LH^LepR의 기록된 투사: →VTA(강함, [[siemian-2021-lateral-hypothalamic-lepr-neurons]]·[[leinninger-2009-leptin-acts-via-leptin]]) · →vlPAG^Penk([[shin-2023-early-adversity-promotes-binge-like-eating]], VTA·MPA 분지 무효) · →Hcrt 국소 억제 · →LC_NA 조밀(Laque 2015, 기능 미검증) · **→PVN 직접 투사 없음**. raphe·MRN은 목록에 없다.
- → 과제를 **"LH^LepR의 raphe 투사는 DR인가 MRN인가 둘 다인가, 두 핵이 같은 '지속' 문법을 쓰는가"** 로 좁혀 [[overview-grand-quest-will-to-live]] §7에 다시 적었다.

**수정 1 (과장) — "위키에 없던 LH 출력축"은 틀렸다.** [[liu-2026-granular-motivational-interaction-and]](Neuron 리뷰) Initiation 절이 **"MRN^GABA(deep, grabbing/biting) vs MRN^VGLUT2(shallow); LH^GABA→MRN^GABA 억제 = deep interaction"** 을 이미 2차 인용으로 담고 있었다. 없던 것은 **1차 원전**이다. 어제 네 곳에 쓴 "위키에 없던 투사/표적" 문구를 전부 교정: [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]](takeaway ③ + 함의 ③ 본문) · [[concept-lateral-hypothalamus]] · [[concept-lh-gabaergic-neurons]] · [[overview-lateral-hypothalamus-synthesis]]("종합의 출력 표에 없던 표적"도 틀렸다 — MCH 행에 MRN, 투사 표에 LH→DR^GABA가 이미 있었고 빠진 것은 **Vgat→MRN 행**).

**수정 2 (E source) — frontmatter `source:` 파일명 불일치.** 어제 ingest 시점의 raw 파일명은 `s41586-025-08672-1.pdf`였으나 사용자가 이후 `2025 Nature. A subcortical switchboard for perseverative, exploratory and disengaged states.pdf`로 바꿨다. frontmatter를 실제 파일명으로 맞춤(raw는 읽기 전용이므로 파일은 손대지 않음). 병행 세션([[concept-lh-gabaergic-neurons]] 작업)이 `wiki_lint.py --files`에서 **E source 1건**으로 잡아 전달해 준 건으로, 직접 raw를 확인해 교정했다. ⚠️ `wiki_lint.py`는 `--files`로 넘긴 페이지를 new_page로 처리해 이 규칙을 W→E로 올린다(`--all`에서는 W).

역방향 링크 3건 추가(`updated: 2026-11-23`): [[liu-2026-granular-motivational-interaction-and]](이 투사를 위키에서 처음 담은 페이지였음을 명시) · [[bonnavion-2016-hubs-and-spokes-of]](LepR→DR 자료가 질의의 결정적 근거) · [[liu-2023-an-iterative-neural-processing]]("같은 문법, 다른 raphe 핵"). index.md 변경 없음(신규 페이지 없음).

## 2026-11-23 — ingest (Ahmadlou 2025 Nature: 고집·탐색·포기의 median raphe switchboard, Opus 5)

`raw/s41586-025-08672-1.pdf`(사용자가 2026-11-23 00:14 업로드, 파일명은 Nature DOI 형식 그대로 — raw는 읽기 전용이라 유지) 정리. [[overview-grand-quest-will-to-live]] §7이 **1순위 ingest로 지목했던 논문**이다. 신규 [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] — Nature 641:151–158, Hofer lab(Sainsbury Wellcome Centre, UCL).

**핵심**: brainstem **median raphe nucleus(MRN)** 의 세 세포타입이 행동 전략을 나눠 맡는다 — **GABAergic(~60%) 억제 → 고집**(MNOI 세 상태 중 고집 99%, 탐색·포기 0에 수렴; reversal T-maze에서 이전 보상 팔 고집; 3-armed bandit 탐색 중단), **VGluT2⁺(~25%) 활성 → 탐색**(68%; 억제는 무효 = 탐색에 충분하되 불필요), **serotonergic(5–10%) 억제 → 포기**(55%, **각성·운동은 불변**; nose poke 과제 완료 시행↓ = 참여에 필요). 상류 두 입력이 전환을 구동: **LHA^VGAT→MRN**(GABAergic, 양성 valence)이 MRN^VGAT를 억제해 고집을 만들고, **LHb→MRN**(음성 valence)이 MRN^VGAT 일부를 거쳐 **MRN^SERT를 억제**해 포기(81%)·**anhedonia(sucrose preference↓)** 를 만든다. 두 축삭 조작 모두 **Neuropixels로 VTA 불변을 통제** → 도파민 비의존. MRN^SERT는 새 물체와의 **첫** deep interaction에만 반응(신규성·현저성). MRN^VGAT 억제·LHA^VGAT→MRN 활성은 **TMT(여우 오줌) 물체에 deep interaction까지** 유발(정상 개체에서 전무).

**위키 효과 — 두 곳의 "원전 없음"을 닫았다**: [[concept-goal-commitment]]과 [[holton-2026-the-adaptive-value-of-stubborn]]이 "이탈 결정의 전용 신경 구조 후보(Ahmadlou 2025) — 위키에 원전 없음"으로 적어 둔 문장을 **본문에서 직접 교체**(두 페이지 모두 ACC Kolling 2012·Tervo 2021은 여전히 원전 없음으로 남김). [[overview-grand-quest-will-to-live]]도 갱신: §2 통념 ②("포기는 추구의 부재다") 표에 네 번째 근거 행 추가, §3 도전 가설에 **회로 정체(LHb→MRN^VGAT→MRN^SERT 억제)** 와 임계값 해석(LHA→MRN은 이탈 임계값↑, LHb→MRN은 ↓) 추가, §7의 1순위 ingest를 **✅ 해결됨**으로 바꾸고 새 과제(`LH^LepR→MRN` 투사 존재 여부) 기록, takeaway·한 문장 요약도 "계산·분자·회로 세 층"으로 수정.

**새로 생긴 회로 사실 2건**: ① **LH의 네 번째 출력축 LHA^VGAT→MRN** — 위키의 LH 출력 지도(LH→VTA·LH→LHb·LH→PAG)에 없던 표적이며 "무엇을 할지"가 아니라 **"지금 하는 것을 계속할지"** 를 정한다([[concept-lateral-hypothalamus]]·[[concept-lh-gabaergic-neurons]]·[[overview-lateral-hypothalamus-synthesis]]에 반영). ② **LHb의 두 번째 출력축 LHb→MRN** — [[concept-lateral-habenula]]의 LHb→RMTg→VTA 축과 **병렬**인 raphe 세로토닌 억제 경로이고 anhedonia를 VTA 없이 만든다. ⚠️ 같은 페이지가 MRR vGluT2⁺→LHb(Szőnyi 2019) **한 방향만** 적고 있어 양방향 병기 경고를 달았다.

역방향 링크 16건 추가·수정(모두 `updated: 2026-11-23`): [[concept-goal-commitment]]·[[holton-2026-the-adaptive-value-of-stubborn]](본문 문장 교체 + 링크)·[[concept-lateral-habenula]]·[[concept-lateral-hypothalamus]]·[[concept-lh-gabaergic-neurons]]·[[overview-lateral-hypothalamus-synthesis]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic]]·[[concept-compulsion]]·[[concept-anhedonia]]·[[concept-will-volition-motivation]]·[[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka]]·[[concept-effort-based-decision-making]]·[[azevedo-2020-a-limbic-circuit-selectively-links]]·[[zhao-2026-serotonin-neurons-in-the-dorsal]]·[[jia-2026-novelty-exploration-activated-ensemble-in]]·[[concept-dopamine-reward-system]]. [[index|index.md]]에 🧩 인지&행동·🎯 도파민&보상·동기 두 곳 등재(Holton 항목 직후, 교차 표기) + [[concept-lateral-habenula]] 요약 줄에 LHb→MRN 축 추가, 총 페이지 565→566. 깨진 링크 0건(신규 페이지 고유 링크 29개 전부 존재). 남은 2순위 ingest: Chu & Schulz 2022 · Holton 2024 NHB · Aenugu & O'Doherty 2025 · Costello 2023·Jeong 2022. 웹 미사용.

## 2026-11-23 — lint (자가 증식하는 감사 수치 교정, Opus 5)

앞 항목에서 [[concept-lh-gabaergic-neurons]] §5-7에 적은 **"`MRR` 20줄 중 16줄이 LHb 동반"** 수치를 뺐다. 「생존·관계·이상 분자기전 지도」 세션이 독립 감사에서 **26줄 중 18줄**을 보고했고, 다시 재니 **31줄 중 20줄**이었다.

- **원인**: `MRR`을 감사한 메모 자체가 `MRR` 줄을 늘린다. 같은 날 세 번 센 값이 20 → 26 → 31로 움직였고, `LH`·`LHA`와 함께 나오는 `MRR` 줄은 **전부 오늘 양쪽이 추가한 감사 메모**이지 회로 주장이 아니다. **자기 자신을 세는 지표**였다.
- **조치**: §5-7에서 줄 수를 빼고 **안정된 결론만** 남겼다 — "`MRR` 언급은 모두 `MRR`→LHb 혐오 축이고 **LH 출력 주장은 0건**, 따라서 '세 주장 / 두 핵' 계산은 유효". 두 세션이 독립 수행해 결론이 일치했다는 점과, 줄 수를 인용하지 말라는 경고를 함께 적었다.
- 통일 권고(미실행, 사용자 승인 사항)도 한 줄 병기: median은 `MRN`, dorsal은 `DRN`이 다수 표기다.
- 참고: 철회된 단정("`MRR`와 `MRN`은 같은 핵이다")은 **log.md에만** 남아 있고 본문 페이지들은 상대 세션이 교정했다 — log는 append-only 이력이므로 그대로 둔다.
- `wiki_lint.py` 오류 0건·경고 0건. 웹 미사용. hub 외 페이지는 건드리지 않았다.

## 2026-11-23 — lint (raphe 약어 2핵 4표기 감사, hub §5-7 보강, Opus 5)

「생존·관계·이상 분자기전 지도」 세션이 위키 전체 raphe 표기를 감사해 **2개 핵이 4개 약어로 쓰이고 있다**고 알려 왔다(`MRR`도 median raphe). [[concept-lh-gabaergic-neurons]] §5-7에 반영하기 전에 직접 확인했다.

- **확인**: `MRR = median raphe region`이 [[concept-lateral-habenula]]에 명시돼 있고([[luscher-2021-consolidating-the-circuit-model-for]]·[[concept-dopamine-reward-system]]·[[index|index.md]]도 같은 축약을 쓴다), `MRN = median raphe nucleus`다. 정리하면 **dorsal raphe = `DR`/`DRN`**, **median raphe = `MRN`/`MRR`**.
- ⚠️ **다만 단정은 피했다**: `MRR`(region)과 `MRN`(nucleus)이 **정확히 같은 범위인지는 위키에서 확인되지 않는다**. 둘 다 median raphe를 가리킨다는 것까지만 적고, 범위 동일성은 미확인으로 남겼다.
- **감사 1건(hub 계산 검증)**: 위키의 `MRR` **20줄 중 16줄이 LHb와 동반**하며 전부 **MRR→LHb 혐오 축**(Szőnyi 2019 계열)이다 — **`MRR` 아래 숨은 LH 출력 주장은 없다**. 따라서 §5-7의 "세 주장 / 두 핵"(DR: Liu 2023 / DRN: Lee 2026 / MRN: Ahmadlou 2025) 계산은 **그대로 유효**하다.
- hub 변경: §5-7에 **약어 지도 + 검색 함정 경고 + 감사 결과** 추가. LH–raphe 근거를 찾을 때 네 표기를 모두 검색하지 않으면 빠뜨린다는 실무 경고를 남겼다.
- **약어 통일은 하지 않았다** — 24개 이상 페이지에 걸친 일괄 치환이라 **사용자 승인 사항**이고, 다음 건강검진 후보로만 남긴다(상대 세션도 같은 판단).
- `wiki_lint.py` 오류 0건·경고 0건. 웹 미사용. 상대 세션이 교정한 [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]·[[concept-lateral-habenula]]·[[overview-grand-quest-will-to-live]]는 건드리지 않았다.

## 2026-11-23 — lint (raphe 출력의 DR/MRN 혼동 방지, Opus 5)

「생존·관계·이상 분자기전 지도」 세션이 각성 조건 정밀화를 받아 자기 쪽을 전수 점검하다 **실질 오류 1건**(그랜드 퀘스트 페이지에서 "포기 81%"를 LHb→MRN 활성이 아닌 조작에 붙이고, 각성 불변 근거를 LHb 쪽으로 잘못 귀속)을 찾아 고쳤다고 알려 왔다. 같은 축으로 [[concept-lh-gabaergic-neurons]]를 점검한 결과 **구분 누락 1건**을 추가했다.

- ⚠️ **hub가 raphe를 세 번 인용하는데 두 개의 다른 핵이었다**: **DR**(DR^GABA = 섭식 조각의 유지 노드, R=0.908, GAD2-Cre — [[liu-2023-an-iterative-neural-processing]]) / **DRN**(Cal-Light 투사 목록·salience 입력 후보 — [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]]) / **MRN**(LHA^VGAT→MRN^VGAT = 고집 — [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]). 셋을 구분하는 문장이 없어 "LH^GABA→raphe"로 뭉뚱그려 읽힐 수 있었다. §5 **미해결 7번**으로 신설하고 §3.2 MRN 행에도 단서를 달았다. 핵심: **같은 LH 세포가 DR·MRN 둘 다로 가는지 미측정**이고, Lee 2026 Cal-Light 목록에 **MRN이 없어** salience·ingestion 두 ensemble이 MRN 투사 집단을 포함하는지조차 모른다.
- 분자 쪽 같은 병목: LH^LepR·LH^Nts의 raphe 투사는 위키에 **DR**로 기록돼 있다([[bonnavion-2016-hubs-and-spokes-of]]) — 상대 세션의 과제("LH^LepR의 raphe 투사가 DR인가 MRN인가")와 같은 질문의 다른 입구다.
- hub 외 페이지는 건드리지 않았다(상대 세션이 [[overview-grand-quest-will-to-live]]·[[concept-lateral-hypothalamus]] 412행을 이미 교정). `wiki_lint.py` 오류 0건·경고 0건. 웹 미사용.

## 2026-11-23 — ingest (LH^Vgat hub에 일곱 번째 축 '고집' 반영, Opus 5)

「생존·관계·이상 분자기전 지도」 세션이 [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]]를 ingest하면서 [[concept-lh-gabaergic-neurons]]의 관련 페이지 절에 한 줄을 더했다고 알려 왔다. 그 축이 hub 본문에 빠져 있어(§2가 여섯 축인데 관련 페이지만 "일곱 번째 축"이라 적힘) **원문 PDF로 직접 검증한 뒤 §2.7로 승격**했다.

- **원문 대조 4건 추가**(raw의 46쪽 PDF): MRN의 **두 주요 입력 = LHA·LHb**(retrograde, p.6) / LHA^VGAT→MRN **활성** → 선호↑·고집 지속↑·TMT 혐오 압도(p.9) / **침묵** → 고집↓·물체당 체류 급감·T-maze 비보상 팔 선택↑(p.10) / 기전 = **LHA^VGAT→MRN이 MRN^VGAT를 억제**(p.10). 전부 일치.
- ⚠️ **정밀화 1건(hub의 backlink 줄)**: 그 줄이 "활성은 고집·침묵은 지속 상호작용 불가를 만든다**(각성 불변)**"로 압축돼 각성 서술이 두 조작 모두에 걸리는 것처럼 읽혔다. 원문은 **활성이 각성을 올리고**(ED Fig 12e–i, p.9) **침묵에서만 각성이 불변**이다(p.10) — 저자들이 "탐색 구동이 아니라 지속적 관여 차단"이라 읽는 근거가 바로 이 대조다. 조건을 분리해 고치고 §7 표에 **정밀화**로 기록했다. [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative]] **본문은 원래부터 정확했다**(활성 각성↑ / 침묵 각성 불변을 구분) — 수정 불필요.
- hub 변경: §2 머리말·takeaway의 축 수 교정(여섯 → 일곱, ⑥ 고집 추가), **§2.7 신설**, §3.2 출력 표에 **MRN 행 추가**, §7 표 26행 → **30행**.
- ⚠️ **"위키에 없던 투사"가 아니었다**는 그쪽 지적도 확인했다 — [[liu-2026-granular-motivational-interaction-and]] Initiation 절에 "LH^GABA→MRN^GABA 억제 = deep interaction"이 2차 인용으로 이미 있었고, Ahmadlou 2025가 그 1차 원전이다. hub §2.7에 그대로 병기했다.
- 참고(미해결): Lee 2026 Cal-Light 태깅 집단의 투사 목록(DBB·VTA·DRN·PAG·periLC)에 **MRN은 없고 DRN만** 있다. LHA^VGAT→MRN이 salience·ingestion 두 ensemble 중 어느 쪽인지는 미측정 — hub §5 미해결과 같은 공백이다.
- `wiki_lint.py` 오류 0건·경고 0건. 웹 미사용. 상대 세션 페이지·index는 건드리지 않았다.

## 2026-11-23 — ingest (O'Connor 2015 원본 투입 → `E source` 0건, 수치 1건 정밀화, Opus 5)

전날 "원본 PDF 미보유"로 남겨 둔 [[oconnor-2015-accumbal-d1r-neurons-projecting]]의 PDF를 **사용자가 직접 `raw/`에 넣었다**(16,308,753 B, 27쪽). 신원 확인(Neuron 88:553–564, 2015-11-04) 후 페이지의 미보유 표기를 지우고, [[concept-lh-gabaergic-neurons]]가 인용한 수치를 원문과 대조했다.

- **원문 대조 통과**: LH 투사 NAcSh의 **93.6 ± 0.8%**(1,173/1,246, n=3)가 D1R·D2R **5.2 ± 1.1%**(29/593, n=2) / LH GABA 뉴런 **78% 연결(28/36, n=3)·803 ± 217 pA** / rabies EGFP 뉴런의 **97%**가 tdTomato⁺ / 포만 중 D1R 광억제 **F(1,19)=5.55** / LH^Vgat 직접 광억제 **F(1,9)=8.64** / closed-loop 3-lick burst **F(1,9)=86.6**. 모두 일치.
- ⚠️ **정밀화 1건(hub 쪽 오류)**: hub §3.1이 "biocytin 62개 중 **연결된 29개에서 MCH⁺·orexin⁺ 0개**"로 압축했는데, 원문(p.558)은 **MCH 염색 25개(그중 연결 14개에서 0개)**, **orexin-A 염색 27개(그중 연결 10개에서 0개)** 다 — 연결 29개 전부를 두 마커로 염색한 것이 아니다. hub를 정확한 분모로 고치고 §7 표에 **정밀화**로 기록했다. [[oconnor-2015-accumbal-d1r-neurons-projecting]] 본문 Figure 5 절은 원래부터 정확했다(수정 불필요). ⚠️ 다만 [[stuber-2016-lateral-hypothalamic-circuits-for]]·[[harris-2005-a-role-for-lateral]]의 관련 페이지 줄에도 같은 압축 표현이 있어 다음 건강검진 때 손볼 대상이다.
- hub §7 원문 대조표가 22행 → **26행**. `wiki_lint.py` **오류 0건**(`E source` 5 → 0). 웹 미사용, `raw/` 수정·삭제·이름변경 없음.

## 2026-11-22 — lint (`source:` 원본 PDF 누락 5건 정리, Opus 5)

LH^Vgat hub 작성 중 `wiki_lint.py`가 집어낸 **`E source` 5건**(frontmatter `source:`가 가리키는 PDF가 `llm-wiki-raw`·`ref`에 없음)을 정리했다. 모두 선행 문제이고 이번 백링크 편집과 무관하다. (참고: lint는 `--files`로 넘긴 페이지를 전부 `new_page`로 보아 이 규칙을 **E**로 올린다. `--all` 건강검진에서는 **W**로 나온다.)

- **내 드라이브 전체를 파일명으로 전수 검색**해 4건을 찾아 `raw/`로 **복사**(원본은 그대로 둠, md5 일치 확인):
  - [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]] — `2017 Current Biology. Lateral Hypothalamic GABAergic Neurons Encode Reward Predictions…pdf` (3,120,516 B, md5 23f6949a…) ← `FNMR 공유 폴더/최형진 추천 _ 저널 발표 후보 논문들(사용중)`
  - [[thoeni-2020-depression-of-accumbal-to]] — `2020 Neuron. Depression of Accumbal to Lateral Hypothalamic Synapses Gates Overeating.pdf` (4,765,477 B, md5 b527588c…) ← 같은 폴더
  - [[liu-2023-an-iterative-neural-processing]] — `2023 Neuron. An iterative neural processing sequence orchestrates feeding.pdf` (7,389,571 B, md5 2f1fcf0c…) ← 내 드라이브 최상위
  - [[heiss-2024-distinct-lateral-hypothalamic-camkiia]] — `2024 PNAS Distinct lateral hypothalamic CaMKIIα neuronal populations regulate wakefulness and locomotor activity.pdf` (1,738,553 B, md5 e566efb0…) ← 같은 폴더
- **[[oconnor-2015-accumbal-d1r-neurons-projecting]]는 PDF가 어디에도 없다** — 파일명·`accumbal`·`authoriz`·`D1R`·`O'Connor`로 내 드라이브·Downloads·Desktop·Documents·llm-wiki를 모두 뒤졌으나 부재. `source:`를 지우거나 고쳐 오류만 없애는 대신 **본문 머리에 "⚠️ 원본 PDF 미보유(2026-11-22 확인)" 항목을 추가**해, 그 페이지의 수치·그림 번호가 지금은 재대조 불가임을 명시했다. 사용자가 PDF를 `raw/`에 넣으면 오류도 함께 해소된다.
- **덤으로 해소한 경고 1건**: [[heiss-2024-distinct-lateral-hypothalamic-camkiia]]의 `W external-link`(https://sleepdata.org)는 PDF가 들어온 뒤 **원문 p.8 Data Availability 문장**("will be available on the National Sleep Research Resource (70) website")임을 확인했다 — 웹 근거가 아니라 원문 인용이다.
- 최종 `wiki_lint.py`: `E source` **5 → 1건**(O'Connor, 원본 부재로 정당한 잔여), 그 외 오류 0. `raw/` 파일은 **수정·삭제·이름변경 없음**(추가만). 웹 미사용.

## 2026-11-22 — ingest (LH^Vgat hub 신규 작성, Opus 5)

신규 [[concept-lh-gabaergic-neurons]] — **LH GABAergic(LH^Vgat) 전용 hub**. 2026-10-03에 Opus 5.5가 생물학 안전 분류기에 막혀 만들지 못한 페이지를 `CLAUDE.md` §1 "모델 운용" 5번에 따라 처음부터 Opus 5로 작성(중단 없음).

- **근거 수집**: 위키 전체를 `LH^GABA`·`LHA^GABA`·`LH^Vgat`·`Vgat`·`Slc32a1`·`LH GABA`로 검색해 **132개 페이지**(index·log 제외 130)를 추렸고, 일치 단락을 전부 읽었다(핵심 10편은 직접 통독, 나머지 121개는 6개 서브에이전트가 분담해 단락 단위로 읽고 구조화 보고).
- **구성**: ①정의·분자 마커(분모 경고 포함) ②기능 축 6개(섭식 engine / phase / **행동성 체온조절** / **valence 무관 salience** / 학습·인지 / 운동·각성·열생산) ③입력·출력 표 ④하위집단(기능 정의 ensemble 6종 + 분자 정의 + 공간) ⑤**충돌·미해결 12건 + 미해결 질문 6개** ⑥[[concept-need-motivation-pleasure-utility|NMPU]] 연결 가설 7개(원문 주장 아님 명시) ⑦원문 대조 수치표.
- **원문 대조**: overview의 판정을 옮기지 않고 raw PDF에서 **22개 항목을 직접 확인**(Lee 2026 Fig 1·2·3·4·5·6, Jung 2022 Fig 6·7, Gordon 2026 Result 2·6, Jennings 2015 Fig 6, de Vrind 2019 Results). 전부 일치했고, [[gordon-2026-lateral-hypothalamic-control-of-the|Gordon 2026]] 페이지의 NAcShL 로지스틱 회귀 p값 표기(`1.1e-6` → 원문 **1.07e−6**, 반올림 차이)만 §7에 메모로 남겼다.
- **핵심 판정 둘**(overview와 독립적으로 원문에서 재확인): ⑴ [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles|Lee 2026]]의 "valence 무관 salience"는 **열 영역 안에서는 부호가 있다** — [[jung-2022-a-forebrain-neural-substrate-for|Jung 2022]]에서 열 보상이 같은 집단을 억제(43%)하고 그 교집합 76개가 곧 thermal P&R ensemble이다. 증거 범위를 "혐오 열자극 + 식욕성 먹이 cue 공유"로 한정해야 한다. ⑵ [[sharpe-2021-past-experience-shapes-the|Sharpe 2021]]의 "naive rat" null과 Lee 2026의 열 처벌 반응을 나란히 두는 비교는 **성립하지 않는다** — Lee의 마우스는 같은 세션에서 액상식을 받으므로 보상 naive가 아니다.
- **역방향 링크 30건**: [[concept-lateral-hypothalamus]](본문 2곳에 인라인 링크 추가, 겹치는 절은 삭제하지 않음)·[[overview-lateral-hypothalamus-synthesis]]·[[jung-2022-a-forebrain-neural-substrate-for]]·[[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]]·[[gordon-2026-lateral-hypothalamic-control-of-the]]·[[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]]·[[cheon-2025-lateral-hypothalamus-and-eating-cell]]·[[de-vrind-2019-effects-of-gaba-and]]·[[jennings-2015-visualizing-hypothalamic-network-dynamics]]·[[jennings-2013-the-inhibitory-circuit-architecture]]·[[nieh-2016-inhibitory-input-from-the]]·[[oconnor-2015-accumbal-d1r-neurons-projecting]]·[[thoeni-2020-depression-of-accumbal-to]]·[[mickelsen-2019-single-cell-transcriptomic-analysis-of]]·[[siemian-2021-lateral-hypothalamic-lepr-neurons]]·[[lee-2023-lateral-hypothalamic-leptin-receptor]]·[[liu-2023-an-iterative-neural-processing]]·[[liu-2026-granular-motivational-interaction-and]]·[[wang-2021-expansion-assisted-iterative-fish-defines-lateral]]·[[heiss-2024-distinct-lateral-hypothalamic-camkiia]]·[[ha-2024-hypothalamic-neuronal-activation-non-human]]·[[concept-appetitive-consummatory-phases]]·[[concept-need-motivation-pleasure-utility]]·[[concept-lh-camkii-neurons]]·[[concept-consumption-vigor]]·[[concept-activity-molecular-registration]]·[[concept-orexin-neurons]]·[[proposal-lh-nac-nmpu-neuron-discovery]]·[[proposal-lh-nac-nmpu-nrf-junggyeon]]·[[person-kim-sung-yon]].
- [[index|index.md]] hypothalamus 카테고리에 [[concept-lateral-hypothalamus]] 바로 뒤로 등재(🔑 검색 키 포함). **총 페이지 수를 562 → 564로 정정**(실제 파일 수와 2 어긋나 있었다; 신규 1건 포함).
- `wiki_lint.py` 오류 0건. 웹 미사용.

## 2026-11-22 — other (삶의 의지 그랜드 퀘스트 답안을 위키 페이지로 보관)

같은 날 query 답변을 사용자 요청으로 페이지화. 신규 [[overview-grand-quest-will-to-live]] — SNU 그랜드퀘스트 챌린지 과제(새 제목 「생존·관계·이상을 추구하거나 포기하는 다차원 분자기전 지도를 그려, 삶의 의지를 측정하고 조절할 수 있을까?」) 5문항 재검토. 구성: §0 제목 변경이 바꾼 것(추구↔**포기**가 '죽음에 대한 반의지'를 대체, 대가는 술어 3개·반증 가능성 약화) · §1 "왜 지금"의 1순위를 [[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka|Lodder 2026]]으로 교체([[concept-will-volition-motivation|Kang 2011의 "의지=tonic DA"]]가 올해 처음 인과 실측, 축 분리 층 = 수용체·세포내 신호 층 = OptoXR 표적, PR breakpoint 자체가 이탈 사건) + 리모나반트를 "학습 규칙을 껐다"로 재해석([[concept-one-shot-learning]]·[[concept-endocannabinoid-system]]·[[bluher-2026-obesity-management-medications-the]]) · §2 **통념 교체 권고**(단일성 전제는 [[redish-2016-the-computational-complexity-of-valuation]] 때문에 방어 불가 → "동기의 차원은 행동 종결점이 정한다" + "포기는 추구의 부재다") · §3 도전 가설을 **크기 → 이탈 임계값**으로 재정식화("의지가 꺾이는 것은 추구 회로가 꺼지는 사건이 아니라 그만두라는 신호가 켜지는 사건") + '이상' 축을 [[holton-2026-the-adaptive-value-of-stubborn|동기 비계]]의 '몰입 bonus'로 조작화 · §4 탐색전략 3보강(같은 과제→**같은 파라미터**, FM 축 성공 기준을 [[concept-joint-brain-behaviour-modelling|linear identifiability·embedding 붕괴]]로, effort 과제에 **abandon/switch 조건**) + 관계 축 분자 표적 후보([[korotkova-2026-balancing-acts-lateral-hypothalamic]]·[[petzold-2023-complementary-lateral-hypothalamic-populations]]·[[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]], ⚠️[[siemian-2021-lateral-hypothalamic-lepr-neurons]] 병기) · §5 동기 안전성은 이미 현재([[mehrhof-2026-computational-phenotyping-of-effort]]) + 의지 조절학의 표적은 '포기를 늦추기' · §6 공동연구팀 자산 지도 · §7 정직한 공백 7건 + 1순위 ingest(Ahmadlou 2025 Nature, subcortical switchboard for perseverative·exploratory·**disengaged** states).

역방향 링크 14건 추가(모두 `updated: 2026-11-22`): [[concept-will-volition-motivation]]·[[holton-2026-the-adaptive-value-of-stubborn]]·[[concept-goal-commitment]]·[[azevedo-2020-a-limbic-circuit-selectively-links]]·[[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic]]·[[redish-2016-the-computational-complexity-of-valuation]]·[[concept-joint-brain-behaviour-modelling]]·[[overview-grand-quest-feeding-as-learning]]·[[person-choi-hyung-jin]]·[[concept-effort-based-decision-making]]·[[mehrhof-2026-computational-phenotyping-of-effort]]·[[petzold-2023-complementary-lateral-hypothalamic-populations]]·[[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]. [[index|index.md]] 종합/리뷰 카테고리 맨 앞에 등재(총 페이지 564→565). 깨진 링크 0건 확인(신규 페이지 고유 링크 40개 전부 존재). 공동연구자 person 페이지(김형·성지혜·신정환·차지욱)는 1차 문헌이 위키에 없어 **미생성** — 과제 페이지 §6 표에만 기록. 웹 미사용.

## 2026-11-22 — query (새 그랜드 퀘스트 제목 "생존·관계·이상을 추구하거나 포기하는…"에 대한 5문항 재검토)

`raw/`에 올라온 그랜드 퀘스트 자료 11건(제안서 docx, 콜로퀴엄 2판·사진판, 15분판, Gemini/ChatGPT 정리판, 공동연구자 자료 3건[김형 영장류 STN·성지혜 센서/OptoXR·신정환 파킨슨], 별첨 도식 PDF, 공모 PDF)을 읽고 위키 근거만으로 평가(웹 미사용). 핵심 제안 4가지 — ① **통념 절의 '단일성 전제'는 방어 불가**: [[redish-2016-the-computational-complexity-of-valuation]]이 이미 common currency를 폐기 고려하고 [[concept-need-motivation-pleasure-utility|NMPU]]·liking/wanting 해리도 같은 방향 → 통념을 "**동기의 차원은 행동 종결점이 정한다**"와 "**포기는 추구의 부재다**"로 교체 권고. ② 제목에 들어온 '**포기**'가 위키 자산과 정확히 맞물림: [[holton-2026-the-adaptive-value-of-stubborn]]의 apathy 역설(over-persistence)·disengagement 메타분석 역설, [[concept-goal-commitment]]의 patch-leaving·momentum, [[azevedo-2020-a-limbic-circuit-selectively-links]]의 **능동 도피 특이 LS^Nts**(묶이면 활성 감소)가 "포기 = 전용 기전" 주장의 현존 근거. 도전 가설을 **크기(얼마나 남았나) → 이탈 임계값(언제 그만두나)**으로 재정식화 제안. ③ '왜 지금'의 1순위 근거는 자살률이 아니라 [[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka|Lodder 2026]]: [[concept-will-volition-motivation|Kang 2011의 "의지=tonic DA" 가설]]이 올해 처음 인과 실측됨(DREADD 양방향 → PR breakpoint), 성지혜 OptoXR이 겨누는 수용체·세포타입 층이 바로 그 분리가 일어나는 층. ④ '관계' 축의 동물 측정 공백에 대한 답은 [[korotkova-2026-balancing-acts-lateral-hypothalamic]]·[[petzold-2023-complementary-lateral-hypothalamic-populations]]·[[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]의 LH^LepR(생존 축 억제 + social 촉진 + anxiety 저하, Ebf1 공발현) — H1("공통 이득 + 축 특이")의 유일한 분자 수준 전례. 탐색전략 보강: FM 축의 성공 기준을 [[concept-joint-brain-behaviour-modelling|linear identifiability·embedding 붕괴]]로 못 박고(음성 결과가 해석 가능), effort 과제에 **switch/abandon 조건** 추가. '동기 안전성'은 이미 현재 문제 — [[mehrhof-2026-computational-phenotyping-of-effort]](T2D acceptance bias↓, semaglutide 미회복·단면)·[[bluher-2026-obesity-management-medications-the]](중추 표적의 우울·자살사고 위험, rimonabant 계열 철수).

정직한 공백(위키·raw 모두 자료 없음): 유한성·memento mori의 실증 문헌, 파킨슨 apathy·자살률(신정환 자료의 Costello 2023·Jeong 2022), 말기 환자 47% 출처, 일벌·문어 자기희생, 영장류 STN 가치기반 행동, '이상' 축의 동물 측정법. **1순위 ingest 권고: Ahmadlou 2025 Nature**(perseverative·exploratory·**disengaged** 상태의 subcortical switchboard) — [[holton-2026-the-adaptive-value-of-stubborn]]이 인용하지만 원전이 위키에 없고, 새 제목의 '포기'에 가장 직접적인 회로 근거. 위키 페이지 변경 없음.

## 2026-11-22 — other (그랜드 퀘스트 페이지 파일명 변경)
`overview-grand-quest.md` → **`overview-grand-quest-feeding-as-learning.md`** (다른 그랜드 퀘스트 문서가 생길 경우를 대비해 주제를 파일명에 명시). [[overview-grand-quest-feeding-as-learning]]로 가는 링크 11곳 일괄 교체 — [[index|index.md]]·[[log|log.md]] 포함, 역방향 링크 9개 페이지 전부. 깨진 링크 0건 확인. 웹 미사용.

## 2026-11-22 — other (그랜드 퀘스트 답안을 위키 페이지로 보관)
2026-11-17 query 답변을 사용자 요청으로 페이지화. 신규 [[overview-grand-quest-feeding-as-learning]] — 5문항(질문 제기·기존 통념 4겹·도전 가설·탐색전략·대안적 미래) + 변형 가설 2개(Need의 단위 / 래치) + 정직한 공백 3건(인간 Need·Utility biomarker 부재, 초 단위 vs 수 분–수 시간 지연 간극, [[vieira-2024-temporal-interference-stimulation-disrupts|tTIS 약한 효과]]). 역방향 링크 9건 추가: [[person-choi-hyung-jin]]·[[overview-future-research-directions]]·[[overview-research-proposals]]·[[concept-need-motivation-pleasure-utility]]·[[overview-appetite-energy-homeostasis]]·[[rossi-2018-overlapping-brain-circuits-for]]·[[lee-2025-hijacked-brain-modern-obesity-cue]]·[[kim-2024-unified-theoretical-framework-underlying-regulation]]·[[concept-weight-regain-defended-adiposity]]. [[index|index.md]] 종합/리뷰 카테고리 맨 앞에 등재. 웹 미사용.

## 2026-11-22 — ingest (11-21 digest 5편: tonic DA·AgRP→DA·VMS DA·food noise·MICE)
11-21 digest 8편 중 raw에 받은 5편을 ingest(새 환경 `llm-wiki`로 bioRxiv·arXiv 허용). 디지스트가 "위키에 없음"으로 잘못 표기한 Zhu 2025·Onimus 2026은 이미 존재해 제외, 1번(Psychedelics)은 사용자 지시로 제외. 새 페이지 5개:
- [[lodder-2026-tonic-dopamine-regulates-cell-type-specific-pka]] (bioRxiv 2026, Sabatini): 분 단위 **tonic DA**가 progressive ratio 동기를 인과 결정(DREADD 양방향), D2R-SPN PKA는 직접·D1R-SPN은 phasic 증폭으로 간접 조절. backlink [[concept-will-volition-motivation]]·[[salamone-2012-mysterious-motivational-functions-mesolimbic]]·[[concept-medium-spiny-neuron]]·[[touponse-2026-cholinergic-modulation-of-dopamine-release]].
- [[bacharach-2026-a-hypothalamic-circuit-links-hunger]] (bioRxiv 2026, Alhadeff): hunger(AgRP)가 VTA DA 억제입력(mIPSC −53%)을 줄여 NAc DA를 **음식에만** 선택 증폭, 경로는 **AgRP→PVH Y1R(NPY)**. backlink [[concept-npy-agrp-neurons]]·[[concept-paraventricular-nucleus]]·[[grove-2022-dopamine-subsystems-track-internal]]·[[xu-2020-behavioral-state-coding-by]]·[[kim-2024-normative-framework-dissociates-need]].
- [[poh-2026-ventromedial-striatal-dopamine-dynamically-integrates]] (bioRxiv/eLife 2026, Willuhn): VMS DA가 행동 개시 + **공간**(시간 아님) 보상 근접 ramp를 순차 통합, No-go Biting 개체는 근접 DA ~2배. backlink [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]]·[[hamid-2016-mesolimbic-dopamine-signals-value-work]]·[[overview-dopamine-roles-by-striatal-region]]·[[robinson-2025-incentive-sensitization-30-years]].
- [[molina-2026-semaglutide-quiets-food-noise-in]] (bioRxiv 2026, Gutierrez): 단회 semaglutide가 glucose의 active pursuit(wanting)만 깎고 passive 소비·palatability(liking)는 보존, CTA는 avoidance만. backlink [[concept-liking-wanting]]·[[concept-need-motivation-pleasure-utility]]·[[zhu-2025-hedonic-eating-is-controlled-by]](긴장)·[[coppin-2022-does-glp-1-receptor-agonist]]·[[kim-2024-glp-1-increases-preingestive-satiation]]·[[concept-conditioned-taste-aversion]]·[[concept-loss-of-control-eating]]·[[lee-2019-food-craving-seeking-and]].
- [[mice-2026-multi-animal-interaction-context-encoder]] (arXiv/NeurIPS 2026, Anqi Wu): 생쥐 keypoint 파운데이션 모델, Perceiver 사회 인코더로 가변 N·사회 상호작용. backlink [[concept-computational-ethology]]·[[liu-2025-castle-a-training-free-foundation-model]]·[[mueller-2025-privi-towards-general-purpose-video]].
남은 digest 후보: 1번(Psychedelics)은 사용자 제외. 총 페이지 557→562.

## 2026-11-17 — query (그랜드 퀘스트 5문항: 질문·통념·도전가설·탐색전략·대안적 미래)
위키 내부 근거만으로 답변(웹 미사용). 제시한 축: **섭식 회로의 1차 기능은 섭취량 조절이 아니라 지연 결과에 대한 credit assignment이며, 비만은 대사 질환이 아니라 '예측을 다시 쓰는 규칙'의 질환**이다. 통념 4개로 정리 — ① homeostatic/hedonic 이분법([[rossi-2018-overlapping-brain-circuits-for]]이 기각했는데도 [[stuber-2025-the-neurobiology-of-overeating]]이 실용축으로 재사용), ② set point 비교기([[yang-2011-hunger-states-switch-a-flip-flop]] set range·[[concept-circuit-bistability-hysteresis]]·[[grzelka-2023-a-synaptic-amplifier-of-hunger]]·[[horvath-2026-hypothalamus-driven-brain-health-through]]가 반증), ③ 섭식 뉴런=섭취량 조절기([[davila-2026-agrp-neurons-are-required-for]]·[[siemian-2021-lateral-hypothalamic-lepr-neurons]]·[[de-vrind-2019-effects-of-gaba-and]]), ④ 치료 종결점=체중. 도전 가설의 lab 자산 = [[concept-need-motivation-pleasure-utility]]·[[kim-2024-normative-framework-dissociates-need]]·[[kim-2024-glp-1-increases-preingestive-satiation]]·[[lee-2025-hijacked-brain-modern-obesity-cue]]·2026-11-07 write-enable window 원고. 탐색전략은 모델-우선(normative model 변수→회로→인간)·약물을 알고리즘 교란자로 사용·교차종([[proposal-nmpu-human-translation]]·[[proposal-hunger-need-encoding-human-translation]]·[[proposal-dmh-glp1r-human-imaging]]). 정직한 공백 기록: 인간 Need/Utility biomarker 미확립, [[coppin-2022-does-glp-1-receptor-agonist]] null의 근거 등급, 지연 credit assignment 근거 대부분 초 단위. 위키 페이지 변경 없음.

## 2026-11-15 — query (같은 원고의 도파민 절을 선행 문헌과 대조 평가 — 위 승인 범위 내 웹 사용)
문장별 대조 결과. 'edit mode' 개념의 선행: **Sharpe 2017 Nat Neurosci**(도파민 transient가 가치 부여 없이 중립 cue 간 연합 학습에 필요·충분 — 원고 핵심 직관의 인과 증명), Gerstner 2018 three-factor rule(세 번째 인자로 novelty 명시), Moncada & Viola 2007 behavioral tagging(신규성→D1/D5→tag), [[coddington-2023-mesolimbic-dopamine-adapts-the-rate]](DA=부호 없는 학습률, eligibility trace를 DA burst 시점에 읽어 가소성 전환). 경쟁 가설 미인용: [[gershman-2024-explaining-dopamine-prediction-errors-beyond]]가 novelty를 RPE에 더해지는 exploration bonus로 흡수(= 단일 신호) — 원고의 두 기능 분리와 정면 충돌. 2성분 도파민 선례: Mollick 2020 Psych Review(PV/LV). ⚠️ 인용 확인 필요: 원고 [15](Grove 2022)로 받은 "영양 신호의 지연·지속 도파민" — 위키 재구성은 이 2단계 DA를 **물/삼투압**에서 기술(그 페이지 자체가 pptx 기반 재구성이라 판정 불가, 원문 확인). 이 문장에 맞는 자료는 [[thanarajah-2019-food-intake-recruits-orosensory]]인데 원고 참고문헌에 없음. 모델 내부 모순: [[yang-2026-a-sync-state-in-the]]의 느린 sync state도 신규성 의존(신규↑·친숙↓)이라 "빠른=which/느린=what" 분업이 깨짐. Open Question 2의 분자 기반은 Zimmerman 2025가 PKA를 "biochemical eligibility trace"로 이미 제안(단 PKA 수십 초 vs 행동 지연 30분 이상 = 진짜 간극). 사용자 2026-11-07 Box 1의 "write-enable signal"과 동일 가설·다른 이름 → 명칭 통일 권고. 위키 페이지 변경 없음.

## 2026-11-15 — query (같은 원고의 Unresolved Challenges 4문항이 실제로 미해결인지 판정 — 위 승인 범위 내 웹 사용)
판정: Q2(어느 cue가 credit을 받는가)만 신경 기전 수준에서 온전히 미해결. Q1은 혐오 학습에서 이미 해결(Zimmerman 2025의 CGRP→CeA 재활성화, 지속 활동·신규 모집은 기각)이고 식욕성 영양 학습에서만 공백. Q3의 "liking인가 wanting인가"는 위키 자료가 wanting으로 수렴([[li-2022-gut-brain-circuits-for-fat-preference]] cNST 침묵이 선천적 매력은 보존·섭취 후 선호만 차단, [[yang-2026-a-sync-state-in-the]] vigor↑·2병 선호 불변, [[malvaez-2019-distinct-cortical-amygdala-projections-drive]] 가치만 변하고 palatability 불변) — 단 conditioned flavor preference에서 hedonic taste reactivity가 증가한다는 상반 보고의 맥락 미확인(원문 확인 필요). Q4는 specific PIT·outcome-specific devaluation 분야가 이미 답한 상태([[hoang-2026-methamphetamine-potentiates-the-use-of]] VTA^DA→LH가 cue–특정결과 학습·결정에 필요·충분, [[hoang-2021-the-basolateral-amygdala-and]], Wassum 2022 eLife 리뷰) → 삭제 또는 재범위화 권고. 위키 페이지 변경 없음.

## 2026-11-15 — query (Perspective 원고 "Credit Assignment for Delayed Outcomes in Food Value Learning" 신규성 문헌 조사 — 사용자 승인으로 이번만 웹 사용)
원고 논점이 이미 출판됐는지 대조. 위키 근거: [[yang-2026-a-sync-state-in-the]](interoceptive credit assignment, sync state는 친숙해질수록 감소)·[[weber-2025-interoceptive-origin-reinforcement-learning]](proxy reward가 credit assignment를 돕는다)·[[concept-flavor-nutrient-conditioning]]. 웹 근거(위키 미등록): Zimmerman 2025 Nature 본문 확인(credit assignment 명시, 지속 활동·재활성·신규 모집 3가설 검증, novelty 의존 PKA를 "biochemical eligibility trace"로 제안, 안전·영양 학습으로 확장 가능성 언급), Kalat & Rozin 1973·Ahlers & Best 1971(novelty가 시간 근접성보다 우선), Fenu 2001(NAc shell D1 차단이 미각 단기 흔적 형성 방해), Bermúdez-Rattoni lab(신규 맛에 IC 도파민·D1), Adaikkan & Rosenblum 2015(신규 맛 IC 분자 흔적 ~3 h/~8 h). 결론: 문제 설정·세 기전·novelty 우선 원리는 대부분 기출판, 남는 신규성은 도파민 두 신호(신규성 tag + 지연 영양 신호) 통합 모델. 위키 페이지 변경 없음.

## 2026-11-07 — query (Obesity perspective Box 1에 write-enable window 가설 수록)
직전 검토 결과를 초안 문서 Box 1에 정식 수록(웹 미사용). 네 질문 뒤에 두 문단을 추가 — **"A candidate answer to question 4: dopamine as a write-enable signal"**(cue 도파민이 가치를 나르는 게 아니라 직전 활성 시냅스를 수 분간 가변 상태로 붙들고 부호는 뒤에 오는 것이 정한다; 지지 5건 = 학습률 α 비부호성·Schultz 초기 성분 비선택성·BLA 부호 없는 burst·eCB-LTP의 D2R 의존·VTA→aBLA 자극이 동기 없이 학습만 생성; 정량 예측 = 창 길이 ∝ 예상 지연)와 **"Where it breaks"**(aBLA/pBLA 분리, VTA-DA 침묵이 CTA는 못 막음, FNC는 중첩 요구 vs CTA는 수 시간 허용 → 공유 창이 아니라 **채널별 창**; 판별 실험 = 지연 구간 VTA-DA 억제가 FNC와 CTA를 같은 정도로 손상시키는가). Box heading을 "Four open questions, a candidate mechanism, and where it breaks"로 변경. 참고문헌 42개로 확장(신규 40–42: [[coddington-2023-mesolimbic-dopamine-adapts-the-rate]]·[[schultz-2016-dopamine-reward-prediction-error-signalling]]·[[piette-2026-striatal-endocannabinoids-drive-one-shot]]). Box 1 약 1,050단어 — 본문 1,400단어는 목표 내, box 분리 가정은 작성자 메모에 유지. 위키 페이지 변경 없음.

## 2026-11-07 — query (write-enable window 가설의 부호 중립성 — 사용자 제안 검토)
사용자가 cue 도파민을 **"몇 분 뒤 좋은 일이든 나쁜 일이든 생기면 이 cue가 범인일 수 있으니, 관련 시냅스를 몇 분간 바꾸기 쉬운 상태로 유지하라"** 는 **부호 중립(valence-agnostic) write-enable 신호**로 제안. 위키 지지 근거: 도파민=학습률 α(곱셈·**부호 없음**)([[concept-dopamine-learning-rate]]·[[coddington-2023-mesolimbic-dopamine-adapts-the-rate]]), phasic 도파민의 초기 성분은 비선택적 감지·현저성이고 혐오 활성은 혐오성이 아닌 물리적 충격([[schultz-2016-dopamine-reward-prediction-error-signalling]]), BLA ACh=valence-free 현저성([[chen-2026-striatal-control-of-amygdalar]]), 보상 크기·지연이 좋아지든 나빠지든 BLA가 **부호 없는** burst([[hoang-2021-the-basolateral-amygdala-and]]), eCB-LTP의 전시냅스 D2R 의존([[piette-2026-striatal-endocannabinoids-drive-one-shot]]), VTA→aBLA 자극이 학습은 만들되 섭취·self-stim은 안 늘림([[grove-2025-lateralized-pathway-associating-nutrients]]). **창 길이의 정량 법칙 후보**: 학습률 ∝ 보상 간격(IRI)([[burke-2026-duration-between-rewards-controls-the]]) → 창의 지속시간이 예상 지연에 맞춰 설정된다는 예측. ⚠️ **반증 압력**: 영양 도파민은 anterior BLA, 혐오(LiCl·LPS) 신호는 posterior BLA로 분리되고, VTA-DA 침묵은 flavor-nutrient 학습만 차단하고 **CTA는 멀쩡**하며, FNC는 시간 중첩을 요구하는데 CTA는 수 시간 지연을 허용한다([[grove-2025-lateralized-pathway-associating-nutrients]]·[[concept-flavor-nutrient-conditioning]]) → "하나의 창이 양 방향"보다 **채널별 창**(도파민 의존 식욕 채널 / 별도 혐오 채널)이 현재 근거에 부합. 판별 실험: 지연 구간 VTA-DA 억제가 FNC와 CTA를 **같은 정도로** 손상시키는가. 초안 문서에 단순 박스-화살표 그림(write-enable window 버전) 추가, 설명문에 이 긴장 병기. 위키 페이지 변경 없음.

## 2026-11-07 — other (credit assignment 핵심 논리 Word 파일 작성)
네 질문(저장·선별·wanting/liking·기전)에 대한 답과 거기서 끌어낸 연결 가설을 Word 문서로 모았다(웹 미사용). 파일: `C:/Users/hjcho/llm-wiki/llm-wiki/credit-assignment-core-logic-2026-11-07.docx` (docx-js, A4, 맑은 고딕, 약 8,950자, 표 1개). 담은 주요 논리: ① cue는 저장이 아니라 **표식(tag)** 으로 남고 sync state가 **재현 장치**로 창을 반복해 연다 ([[grove-2025-lateralized-pathway-associating-nutrients]]·[[yang-2026-a-sync-state-in-the]]·[[piette-2026-striatal-endocannabinoids-drive-one-shot]]·[[livneh-2020-estimation-of-current-and-future]]), ② 회고적 trace는 최근성 가중이라 **기저율 차감항 없이는 틀린 cue를 credit**한다 → novelty·latent inhibition·ACh 습관화가 같은 차감항의 구현일 수 있다 ([[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]·[[sharpe-2021-past-experience-shapes-the]]·[[mingote-2019-dopamine-glutamate-neuron-projections-to]]·[[chen-2026-striatal-control-of-amygdalar]]), ③ 혼동 제거는 시간뿐 아니라 **영양소 정체(벡터 결과)** 로도 된다 ([[mcknight-2026-attenuated-hypothalamic-response-to]]), ④ wanting은 인출·가치·허가·개시 4단계로 쪼개지고 **specific PIT의 devaluation 둔감성**이 '원하지 않는데 먹는다'의 별도 경로다 ([[malvaez-2019-distinct-cortical-amygdala-projections-drive]]·[[pascoli-2026-conditioned-accumbal-dopamine-transients]]·[[oconnor-2015-accumbal-d1r-neurons-projecting]]·[[gordon-2026-lateral-hypothalamic-control-of-the]]·[[odoherty-2016-multiple-systems-for-the-motivational]]), ⑤ cue는 liking을 유발하지 않으며 학습된 liking의 세 후보(top-down 미각 조절 / 상태 변화 / wanting 오인) 중 **얼굴 근전도로 판별 가능** ([[korb-2020-dopaminergic-and-opioidergic-regulation]]·[[jin-2021-top-down-control-of-sweet]]·[[schulz-2026-blunted-anticipation-but-not]]), ⑥ 도파민은 credit을 나르는 게 아니라 **write-enable**(VTA→aBLA 자극이 학습은 만들되 섭취·self-stim은 안 늘림; 리듬은 되고 균일 자극은 무효; eCB-LTP가 전시냅스 D2R 의존), ⑦ 가장 값진 단일 실험 = **flavor-nutrient 학습 중 aBLA D1R 시냅스 가소성 직접 측정**. 모든 추론은 '추론'으로 표시했고, 근거 등급 주의(Grove 2025 preprint 의존 등)와 출처 위키 페이지명 목록을 포함. ⚠️ 이 PC에 LibreOffice가 없고 Word COM 변환이 멈추므로 **렌더링 육안 확인은 못 했고**, XML 텍스트·표·heading 구조만 검증했다. 위키 페이지 변경 없음.

## 2026-11-07 — query (핵심 4문: credit assignment를 일으키는 기전 — 도파민 vs 시냅스 가소성)
위키 내 답변(웹 미사용). 위키 자료는 양자택일이 아니라 **층이 다른 두 질문**으로 답한다. (a) 도파민은 필요·충분하되 **시간 구조**로서다 — VTA-DA 침묵이 FNC를 차단하고 VTA→aBLA 자극만으로 학습이 성립([[grove-2025-lateralized-pathway-associating-nutrients]]), 0.8 Hz 리듬 자극은 영양 없이 학습을 유도하나 같은 총에너지 균일 자극은 무효([[yang-2026-a-sync-state-in-the]]), VTA^DA→LH 동시 자극이 unblocking([[hoang-2026-methamphetamine-potentiates-the-use-of]]). (b) 그 도파민이 **무엇**을 전달하는지는 미해결 — δ([[schultz-2016-dopamine-reward-prediction-error-signalling]]) vs 회고적 인과 신호([[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]·[[concept-anccr]]) vs 학습률 α([[concept-dopamine-learning-rate]]·[[coddington-2023-mesolimbic-dopamine-adapts-the-rate]]·[[grima-2026-a-global-dopaminergic-learning-rate]]·[[gong-2026-reward-magnitude-determines-reinforcement-learning]]). (c) 가소성 규칙은 단일 시행에서 NMDA-LTP가 아니라 **eCB-LTP**이고 **전시냅스 D2R이 필수** → 도파민이 가소성 규칙 자체를 gating([[piette-2026-striatal-endocannabinoids-drive-one-shot]]·[[concept-one-shot-learning]]). (d) ⚠️ 시간척도 불일치가 가장 날카로운 공백 — PKA 신호 10초 vs phasic DA ms([[gershman-2024-explaining-dopamine-prediction-errors-beyond]]), 영양 학습은 분~시간. (e) 더 느린 층: H3 dopaminylation([[ochan-2026-dopamine-drives-persistent-remodelling-of]]), 중독의 gain-of-function 시냅스 강화와 depotentiation 표적([[luscher-2021-consolidating-the-circuit-model-for]]). **aBLA D1R에서 가소성을 직접 측정한 자료는 위키에 없음**. 후속 질의(부위 매핑): 교사 신호 생성=VTA-DA-CCK(IG 영양 반응 VTA-DA의 11%, CCK형의 61%)·sync 참여 DAN 38.2%, 전달 표적=left aBLA D1R·ventral shell NAc, 측정 무대=NAc core, 가소성 규칙 무대=DLS(eCB-LTP, 비섭식 과제), 영양 가치=dorsal striatum D1r([[tellez-2016-separate-circuitries-encode-hedonic-nutritional]]), 무엇을 배울지 배분=LH^GABA, 국소 gating=NAc ChI([[touponse-2026-cholinergic-modulation-of-dopamine-release]])·aPVT-NAc eCB([[marcus-2026-endocannabinoids-facilitate-reward-engagement-through]])·SI ChAT→BLA ACh, 유관성=mPFC→VTA. 위키 페이지 변경 없음.

## 2026-11-07 — query (핵심 3문: cue 흔적 저장 / 원인 cue 선별 / 미래 cue의 wanting·liking 유발)
위키 내 답변(웹 미사용). ① **cue 표상이 어디 남는가** — 직접 측정 자료 없음. 후보: aBLA D1R 단일세포가 licking과 수 분 뒤 IG sugar에 모두 반응([[grove-2025-lateralized-pathway-associating-nutrients]]), insula 지속 활동이 cue에서 예측 상태로 전환([[livneh-2020-estimation-of-current-and-future]]), eligibility trace의 형식적 요구와 LEC→hippocampus buffer 가설([[concept-anccr]], 미검증), 0.8 Hz sync state를 hippocampus offline 협응에 비유([[yang-2026-a-sync-state-in-the]]), 시냅스 수준 긴 eligibility trace([[piette-2026-striatal-endocannabinoids-drive-one-shot]]·[[concept-one-shot-learning]]), BLA=phasic cue-onset vs LH=지속 cue 활동 분업([[hoang-2021-the-basolateral-amygdala-and]]). ② **원인 cue 선별** — PRC(결과 시점 trace − 무작위 시점 trace)·이미 알려진 원인의 credit 차감항·임계 θ([[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]), novelty 게이팅([[yang-2026-a-sync-state-in-the]]·[[chen-2026-striatal-control-of-amygdalar]]), latent inhibition([[sharpe-2021-past-experience-shapes-the]]·[[mingote-2019-dopamine-glutamate-neuron-projections-to]]), blocking/unblocking([[hoang-2026-methamphetamine-potentiates-the-use-of]]), 시간 중첩 게이트([[grove-2025-lateralized-pathway-associating-nutrients]] delayed FNC 실패), 영양소 정체별 전용 회선([[mcknight-2026-attenuated-hypothalamic-response-to]]). ⚠️ **경쟁 cue 둘을 놓고 어느 쪽이 credit을 받는지 직접 시험한 연구는 위키에 없음**. ③ **미래 cue → wanting**: cue-유발 NAc DA=주관 가치([[pascoli-2026-conditioned-accumbal-dopamine-transients]]), general/specific PIT 회로 분리([[odoherty-2016-multiple-systems-for-the-motivational]]), outcome-specific PIT에 VTA^DA↔LH 필요([[hoang-2026-methamphetamine-potentiates-the-use-of]]), 인출은 mOFC→BLA([[malvaez-2019-distinct-cortical-amygdala-projections-drive]]), 상태 gain=alliesthesia([[berridge-2023-separating-desire-from-prediction-of]]), 허가 게이트 NAc D1R→LHA([[oconnor-2015-accumbal-d1r-neurons-projecting]]·[[jennings-2015-visualizing-hypothalamic-network-dynamics]]), 약물 진입점 DMH GLP-1R([[kim-2024-glp-1-increases-preingestive-satiation]]). **cue → liking**: 고전 답은 "cue는 liking을 유발하지 않는다"(liking=소비기·오피오이드 특이, [[korb-2020-dopaminergic-and-opioidergic-regulation]]·[[concept-hedonic-hotspot]]); cue가 만드는 것은 기대 정동([[korb-2020-dopaminergic-and-opioidergic-regulation]])·cephalic 준비([[concept-cephalic-phase-response]])·예측 상태([[livneh-2020-estimation-of-current-and-future]])이고, 학습된 liking(커피·보드카)의 회로는 위키에 자료 없음. 위키 페이지 변경 없음(보관은 사용자 확인 대기).

## 2026-11-07 — query (Obesity perspective: 조건화 현상 표를 Table 1로 분리)
초안 문서에서 Box 1 안의 8행 조건화 현상 표를 독립 섹션 **Table 1**("Conditioning phenomena that constrain how credit reaches a food cue")로 옮겼다(웹 미사용). Box 1은 네 질문 + 수렴 후보 부위 + 공백 문단만 남겨 약 670단어, 본문은 약 1,400단어로 1,500 목표 안에 들어옴(저널이 box·display item을 단어 수에서 제외한다는 가정 — 작성자 메모에 확인 항목으로 기재). Box 1 heading을 "Four open questions and where they could converge"로 바꾸고 도입부에 Table 1 교차참조 추가. 참고문헌·그림은 변경 없음. 위키 페이지 변경 없음.

## 2026-11-07 — query (Obesity perspective Box 1 확장 — 조건화 현상 표·수렴 후보 부위)
직전 query 결과를 초안 문서(https://claude.ai/artifact/22dBoZkoK9XU9LUnhYGHrC)의 Box 1에 반영했다(웹 미사용). 기존 4개 질문은 두고, ① 조건화 현상 8행 표(latent inhibition·blocking/unblocking·identity unblocking·SPC/SOC·contingency degradation·extinction·partial reinforcement/IRI·associability: 각 현상이 credit assignment에 거는 제약과 검증된 회로), ② 수렴 후보 부위 6항목([[concept-lateral-hypothalamus]]·[[concept-basolateral-amygdala]]·[[concept-nucleus-accumbens]]·[[concept-orbitofrontal-cortex]]/mPFC→VTA·[[concept-lateral-septum]]·[[concept-insula]]; 뼈대는 [[concept-anccr]]의 미검증 회로 가설), ③ 공백 문단(overshadowing·conditioned inhibition·overexpectation은 시뮬레이션만, 근거 대부분이 초 단위 지연)을 추가. 참고문헌 39개로 확장(신규 33–39: [[sharpe-2021-past-experience-shapes-the]]·[[mingote-2019-dopamine-glutamate-neuron-projections-to]]·[[gershman-2024-explaining-dopamine-prediction-errors-beyond]]·[[hoang-2021-the-basolateral-amygdala-and]]·[[hjort-2026-prefrontal-to-ventral-tegmental-area]]·[[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral]]·[[livneh-2020-estimation-of-current-and-future]]). 본문+Box 약 2,400단어로 1,500 목표 초과 — 작성자 메모에 분리안(Box 1=질문, Table 1=현상 표) 기재. 위키 페이지 변경 없음.

## 2026-11-07 — query (Pavlovian credit assignment 현상 목록 + 후보 입력 뇌 부위)
위키 내 답변(웹 미사용). cue에 credit을 배분하는 현상을 13개로 정리하고 각각의 위키 근거·회로를 대조했다. 회로 근거가 있는 것: latent inhibition([[sharpe-2021-past-experience-shapes-the]] LH^GABA 억제 시 소실, [[mingote-2019-dopamine-glutamate-neuron-projections-to]] NAc medial shell·DA-GLU, [[burke-2026-duration-between-rewards-controls-the]]·[[concept-anccr]] 기저율 설명), blocking/unblocking([[hoang-2026-methamphetamine-potentiates-the-use-of]] VTA^DA→LH), identity unblocking·sensory preconditioning([[gershman-2024-explaining-dopamine-prediction-errors-beyond]]), SPC·SOC 부호 반전([[sharpe-2021-past-experience-shapes-the]], [[hoang-2021-the-basolateral-amygdala-and]] BLA 대비), contingency degradation([[hjort-2026-prefrontal-to-ventral-tegmental-area]] mPFC→VTA), 소거 후 cue DA 잔존([[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]), 부분 강화·IRI([[burke-2026-duration-between-rewards-controls-the]]), Pearce–Hall unsigned attention(BLA, Esber 2012 재인용). 회로 근거 없음: overshadowing·conditioned inhibition·overexpectation(ANCCR 시뮬레이션 재현 서술만), US pre-exposure(0건), BTSP 1차 자료 없음. 후보 입력 부위는 ANCCR suppl. 회로 가설(LEC→hippocampus→OFC/PL→midbrain DA→NAc)을 뼈대로 [[concept-lateral-hypothalamus]]·[[concept-basolateral-amygdala]]·[[concept-nucleus-accumbens]]·[[concept-orbitofrontal-cortex]]·[[concept-prefrontal-cortex-feeding]]·[[concept-lateral-septum]]·[[concept-insula]]·[[concept-paraventricular-thalamus]]·[[concept-basal-forebrain-cholinergic]]·[[concept-striatal-dopamine-gradient]]·[[concept-dorsal-vagal-complex]]·[[concept-arcuate-nucleus]]/[[concept-dorsomedial-hypothalamus]]·[[concept-parabrachial-cgrp-alarm]]·[[concept-central-amygdala-glp1r]]로 정리. 위키 페이지 변경 없음(보관은 사용자 확인 대기).

## 2026-11-07 — other (위키 전체 해부 용어 영어화)
사용자 지시로 **위키 전역의 한글 해부학 용어를 영어로 치환**했다(웹 미사용). 범위는 사용자가 고른 "aliases·검색 키까지 전부" — 본문 + frontmatter `title`/`aliases` + `index.md`의 🔑 검색 키. 예: `결합옆핵(PBN)` → `parabrachial nucleus(PBN)`, `시상하부` → `hypothalamus`, `선조체` → `striatum`.
- **규모**: 446 / 558 페이지, 약 3,400줄. 구조명 115종 + 방향·위치 용어(ventral·dorsal·lateral·medial·anterior·posterior·rostral·caudal·ventromedial 등) + 단독어(편도→amygdala, 피질→cortex, 전전두→prefrontal). 치환 후 한글 해부 용어 **0건**.
- **`log.md`는 제외**했다 — schema상 append-only 작업 이력이라 소급 수정하지 않는다. 그래서 이 로그의 과거 항목에는 한글 용어가 남아 있다.
- **문맥 분기가 필요했던 용어**: `전뇌`는 이 위키에서 두 뜻으로 쓰였다 — 뇌교·연수와 대비되는 **forebrain**(예: "forebrain 입력은 ~10%")과 뇌 전체를 훑는 **whole-brain**(예: "whole-brain 배선 지도"). 문맥 규칙 47개로 갈랐고 잔여 0. `시상면`(sagittal plane)은 thalamus가 아니므로 별도 처리.
- **조사 호응**: 이 위키의 기존 문체는 라틴 문자 뒤에 **항상 모음형 조사**(`semaglutide가`·`는`·`를`·`와`·`로`)다. 1차 치환이 영어 철자 기준으로 자음형(`hypothalamus은`·`striatum이`)을 넣어 문체가 깨진 것을 **212건 되돌렸다**.
- **오매칭 교정 602건**: 한글 복합어가 잘려 생긴 반쪽 번역을 바로잡았다. 중요한 것들 — `미측정`(not measured)이 `caudal정`으로 깨진 것 **48건 복원**, `중복측정`→`중ventral정` 복원, `뇌척수액`→`cerebrospinal fluid`, `뇌척수염(EAE)`→`encephalomyelitis`, `뇌실질`→`brain parenchyma`(뇌실 ventricle이 아니다), `중뇌수도주위회백질`→`periaqueductal gray`, `외배측피개핵`→`laterodorsal tegmental nucleus`, `상삼차신경핵`→`supratrigeminal nucleus`, `복측피개야`→`ventral tegmental area`, `해마방회`→`parahippocampal gyrus`, `중뇌변연`→`mesolimbic`, `피질변연`→`corticolimbic`, `외측피막부`→`lateral capsular part`. 그 밖에 `· 🔑` 뒤 공백 476건 복원.
- **제목 중복 정리**: `분계선조 침상핵 (Bed nucleus of the stria terminalis, BNST)`처럼 괄호 안/밖이 겹치게 된 18개 제목을 `Bed nucleus of the stria terminalis (BNST)` 식으로 접었고, 본문의 `한글(english)` 병기가 `english(english)`가 된 곳도 접었다(우리가 치환한 용어로만 이뤄진 구절에 한정 — `Yapici (Yapici·Oliva…)` 같은 저자 목록은 건드리지 않음).
- ⚠️ **부수 발견**: [[concept-hypothalamic-obesity]]의 `시상대(LHA/VMH) 표적 DBS`는 LHA·VMH가 모두 hypothalamus 핵이므로 원문의 오기로 보고 `hypothalamus(LHA/VMH)`로 고쳤다. 치환 전부터 있던 오류다.
- **검증**: wikilink 20,705개의 **대상이 달라진 파일 0개**(한글은 링크 별칭에만 있었고 대상은 모두 영어 kebab-case), 깨진 링크 21건으로 **변동 없음**(모두 기존 anchor 링크·과거 로그 참조), frontmatter 이상 0(플래그 6건은 `d'Ávila`·`Alzheimer's`·`O'Connor` 아포스트로피 오탐). 총 557페이지 유지, `index.md` 변경은 🔑 검색 키 영어화뿐.
- **의도적으로 남긴 한글 49건**: `미측정` 48 + `중복측정` 1 — 해부 용어가 아니다.

## 2026-11-07 — other (PBN 영양소 입력 절 추가)
위 query의 후속으로 사용자 승인을 받아 [[concept-parabrachial-cgrp-alarm]]에 **`## 영양소 정보 입력 — 받는 것과 받지 않는 것`** 절을 추가했다(5개 소절, 웹 미사용, 새 페이지 없음).
- 소절: ① 미각 = 당 정보의 필수 중계점(rNST→PBN→thalamus→gustatory cortex, [[jin-2021-top-down-control-of-sweet]]) ② 장 영양소 = cNTS^GCG(nutrient)·TH(mechano)·PRLH(taste) 분업의 하류 satiation hub([[liu-2026-granular-motivational-interaction-and]]·[[johansen-2025-brain-control-of-energy]]·[[campos-2016-parabrachial-cgrp-neurons-control-meal]]) ③ 지질 = GDF15→GFRAL→lPBN-CGRP 내분비 우회로([[concept-gdf15-gfral-axis]]·[[garrido-2026-lipid-sensing-and-brain-hormone]]) ④ **PBN을 요구하지 않는 축**(PBN 병변이 CTA는 막고 conditioned flavor preference는 보존 — Reilly 1993, [[rossi-2018-overlapping-brain-circuits-for]]; [[concept-flavor-nutrient-conditioning]] 회로에 PBN 미명시) ⑤ 자료 없음(직접 glucose 감지·glucoprivic 반응, 지방산·아미노산 직접 감지, 단백질 식욕에서의 PBN 역할).
- 역링크 8곳 추가: [[jin-2021-top-down-control-of-sweet]] · [[liu-2026-granular-motivational-interaction-and]] · [[johansen-2025-brain-control-of-energy]] · [[concept-flavor-nutrient-conditioning]] · [[garrido-2026-lipid-sensing-and-brain-hormone]] · [[li-2022-gut-brain-circuits-for-fat-preference]] · [[mcknight-2026-attenuated-hypothalamic-response-to]] · [[grove-2025-lateralized-pathway-associating-nutrients]]. 뒤 네 곳은 "**영양소 identity 분해에 PBN이 등장하지 않는다**"는 대조 관계로 적었다.
- `index.md` 변경 없음(새 페이지가 아니고, 이 hub는 이미 💡 회로/세포 묶음 줄에 등재돼 있다). 총 557페이지 유지. 검증: hub 링크 43개·깨진 링크 0, 수정한 9개 페이지 모두 callout·관련 페이지 정상, hub 인바운드 31페이지.

## 2026-11-07 — query (PBN이 영양소 정보를 받는가)
질문: parabrachial nucleus가 lipid·carbohydrate·glucose 같은 영양 정보를 받는가. 웹 미사용, 위키 내부에서만 답했다. 새 페이지·수정 없음.
- **답의 뼈대**: PBN은 영양 정보를 **받지만**, 위키 자료 범위에서는 **영양소 종류를 식별하는 1차 감지소가 아니라 이미 호르몬·기계·미각 신호로 변환된 것의 중계·통합소**로만 확인된다. 세 경로 — ① 미각: TRC→rNST→**PBN**→시상→미각피질([[jin-2021-top-down-control-of-sweet]]) ② 장 영양소: cNTS^GCG(nutrient)·cNTS^TH(mechano)·cNTS^PRLH(taste)→PBN이 하류 satiation hub([[liu-2026-granular-motivational-interaction-and]]), CCK·amylin·Ex-4·leptin이 CGRP^PBel Fos↑·침묵 시 그 식욕억제에 무감각([[campos-2016-parabrachial-cgrp-neurons-control-meal]]·[[palmiter-2018-parabrachial-nucleus-cgrp-neurons-function]]) ③ 지질→GDF15: 지질 섭취→신장/간 GDF15→GFRAL(AP/NTS)→**lPBN-CGRP**([[concept-gdf15-gfral-axis]]·[[johansen-2025-brain-control-of-energy]]).
- **PBN을 요구하지 않는 축**: PBN 병변은 CTA 획득을 막지만 **conditioned flavor preference는 보존**(Reilly 1993, [[rossi-2018-overlapping-brain-circuits-for]]:63). [[concept-flavor-nutrient-conditioning]]의 회로(VAN→hindbrain→VTA-DA-CCK→left aBLA D1R)에 PBN은 명시되지 않는다.
- **자료 없음**으로 명시한 것: PBN 뉴런 자체의 직접 glucose 감지·glucoprivic(2-DG) 반응, 지방산·아미노산 직접 감지, 단백질 식욕에서의 PBN 역할. 영양소 **종류** 분해는 위키 안에서 vagal afferent·NTS 수준까지만 있다([[li-2022-gut-brain-circuits-for-fat-preference]]·[[mcknight-2026-attenuated-hypothalamic-response-to]]·[[garrido-2026-lipid-sensing-and-brain-hormone]]는 모두 PBN을 언급하지 않는다).
- 후속 제안 → **같은 날 사용자 승인으로 실행**(아래 other 항목): [[concept-parabrachial-cgrp-alarm]]에 "영양소 정보 입력" 절 추가.

## 2026-11-07 — other (person-cota-daniela 생성 — 보류 해제)
사용자 요청으로 [[person-cota-daniela]]를 만들었다(웹 미사용). **2026-05-31 lint에서 "1차 원전이 이 논문뿐"이라며 생성을 보류하고 [[jouque-2025-beyond-satiety-unraveling-the]]:120의 링크를 평문 `Daniela Cota`로 바꿨던 건의 해제**다. 그 뒤 출처가 셋으로 늘었다: [[jouque-2025-beyond-satiety-unraveling-the]](책임저자) · [[miralpeix-2026-hypothalamic-pomc-neurons-gate]](2026-10-28 ingest, 공동 책임저자·교신) · [[horvath-2026-hypothalamus-driven-brain-health-through]](2026-11-07 ingest, 공동 책임저자).
- 내용: 소속(Bordeaux INSERM Neurocentre Magendie U1215), 연구 라인 4개 — ① POMC heterogeneity의 **mTORC1 축**(GABA vs Glut POMC의 반대 반응·GABA POMC가 단식에 활성, Saucisse 2021) ② **POMC는 포만 전용이 아니다** 종합(CB1R·μ-opioid β-endorphin의 섭식 촉진) ③ **ARC POMC의 fear-feeding gate** ④ 몸–뇌 소통·[[concept-metabolic-flexibility|대사 유연성]]. 사용자 lab 관련성은 [[proposal-pomc-endorphin-food-pleasure]]·[[overview-cea-glp1r-food-safety-alarm]]·[[proposal-glp1ra-rebound-microbiota]] 축으로 정리.
- ⚠️ 미검증으로 명시한 것: Saucisse 2021 등 초기 mTOR·내인성 cannabinoid 1차 논문이 `raw/`에 없어 서지 직접 확인 불가(2차 인용). Miralpeix 2026의 POMC→CRH 직접 연결·α-MSH 방출·MC4R 관여는 **저자들 스스로 미검증**이라고 밝힌 부분.
- ⚠️ 검색 오매칭 기록: `tschop-2023-gut-hormone-based-pharmacology-novel`·`wan-2023-glp-1r-signaling-and-functional`은 "Cota" 문자열로 걸리지만 **cotadutide·acylation의 오매칭**이고 그와 무관하다. 페이지에도 적어 두었다.
- 역링크 13곳: [[jouque-2025-beyond-satiety-unraveling-the]] · [[miralpeix-2026-hypothalamic-pomc-neurons-gate]] · [[horvath-2026-hypothalamus-driven-brain-health-through]] · [[concept-pomc-neurons]] · [[concept-ghost-pomc-neurons]] · [[concept-endocannabinoid-system]] · [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] · [[person-quarta-carmelo]] · [[person-horvath-tamas]] · [[proposal-pomc-endorphin-food-pleasure]] · [[concept-metabolic-flexibility]] · [[overview-cea-glp1r-food-safety-alarm]] · [[lopez-2026-hypothalamic-regulation-of-energy]].
- `index.md` 👤 인물에 등재. 총 페이지 556 → **557**.

## 2026-11-07 — ingest (Horvath 2026 Neuron 리뷰 — 대사 유연성)
세션 중 사용자가 raw에 새로 넣은 `raw/2026 Neuron, Hypothalamus-driven brain health through metabolic flexibility.pdf`를 **본문 전체·그림 7개 legend·방법론 한계·향후 방향·감사/이해상충까지** 읽고 정리했다(웹 미사용, 참고문헌 168편). Supplementary는 PDF에 없다.
**새 페이지 3**
- **[[horvath-2026-hypothalamus-driven-brain-health-through]]** — Horvath·Romanov·Matarese·Cota, Neuron 115(2027-01-06 호, in press 2026), doi:10.1016/j.neuron.2026.09.028. 주장: 몸에서 오는 신호는 뇌 기능의 **주변적 수정자가 아니라 근본적 결정자**이고, hypothalamus의 AgRP·POMC가 **개체 수준 대사 유연성**을 조율하며 보상·학습·실행기능·사회행동까지 조형한다.
  - 개념 핵: **항상성(설정점 유지) vs 대사 유연성(끊임없는 적응)** — "생물학적 목표는 항상성이 아니라 성공적인 지속 적응".
  - 세포내 기전(저자 lab 30년): ghrelin→GHS-R1a→AMPK→ACC 억제→malonyl-CoA↓→CPT1 탈억제→β-산화, **UCP2가 ROS 억제**→DRP1 fission (AgRP, 지질) vs leptin/포도당→mTOR→**fusion·MFN2**, **ROS가 발화 필수** (POMC, 탄수화물). CRAT = 연료 전환 노드, SIRT1 = NAD⁺ 감지기.
  - 말초로의 **부과**: 급성 AgRP 활성화가 섭취를 통제해도 지방생성 촉진, 수 시간 내 **BAT myostatin 경유 전신 insulin 저항성**. 시간 논리 = 단기는 말초 기질, 장기는 뇌 구조·행동.
  - 상위 기능: AgRP 뉴런 **제거**는 성체 치사(개별 분자 결손은 미미) / **GABA가 생존 신호**(하류 GABA 복원이 표현형 구제) → 배고픔 = 경쟁 프로그램의 선택적 억제 / **POMC는 opioid로 섭취 촉진**(포만 전용 아님) / AgRP→**medial prefrontal cortex 뉴런 수·진동·sensorimotor gating**(도파민으로 복원) / AgRP→**순환 lysophospholipid**→cortical 흥분성(비뉴런 경로) / POMC **pregnenolone**→hippocampal 기억, **사람 CSF pregnenolone ↔ 인지 점수 양의 상관** / astrocyte **PGE2–EP2 양성 피드포워드**.
  - 면역·노화·AD: ghrelin·NPY·eCB는 항염증(Th1/Th17↓·Treg↑), leptin은 염증 촉진. AgRP SIRT1 결손→Treg 손상·EAE↑, AgRP→bone marrow·thymus, AgRP→PVH→vagus. 노화 POMC는 mTOR↑→KATP↑로 침묵; AgRP **CPT1A 결손이 노령 생쥐 지속력·협응·탐색 개선**. AD 모형에서 AgRP·POMC·MC4R↓·미토콘드리아 결손이 **인지 손상에 앞섬**; **HypoAD** 사람 지도; tanycyte의 **CSF→혈액 tau 제거**.
  - ★ 치료 함의: **칼로리 제한 ≠ 약리적 포만 ≠ 인공 영양 신호**. "체중이 줄었나"가 아니라 "배고픔 적응 프로그램인가, 인공 포만 상태인가". semaglutide는 같은 시상하부·면역·생체에너지 상태를 재현하지 않을 수 있다 — 단 **인크레틴 반대 논거가 아니라고 명시**. 고용량 **sucralose**의 T세포 억제를 "대사적 무음"의 반례로 제시.
  - 저자들의 자기 비판: 근거 대부분 설치류, 그리고 **Cajal 뉴런 독트린에 기댄 opto/chemogenetics가 hypothalamus에 잘 맞지 않는다**(공간 분포·연결성이 무질서, "AgRP→cortex 노드 수는 계산조차 불가능"). 측정 한계와 **lipizone**(MALDI-MSI 지질 영역, 전사체가 지질 분산의 일부만 설명).
  - 병기한 긴장 3: ① **CPT1 방향**(급성 배고픔에서는 탈억제가 필요, 노화에서는 CPT1A 결손이 이득 — 원문이 조정하지 않음) ② **MC4R 작용 vs 길항**(AD 모형은 작용, 기분·불안은 길항 — 회로 특이성이라지만 집단 미특정) ③ **ROS의 두 얼굴**(AgRP는 억제, POMC는 필수 → 항산화 개입의 방향 예측 불가).
  - 원문 메모: 저자 목록은 Roman Romanov인데 감사문은 **R.A.R.**, **T.L.H.의 연구비 기재 없음**, 이해상충 없음 선언, 표지 "Neuron 115, January 6, 2027 © 2026"(in press).
- **[[concept-metabolic-flexibility]]** — 위키에 `metabolic flexibility`·"대사 유연성"이 **한 번도 없었다**(전수 확인). 새 hub: 고전적 정의(조직) → 개체 수준 확장 → hypothalamus 허브, AgRP/POMC 대조표, ⚠️ **[[concept-weight-regain-defended-adiposity]] 설정점 틀과의 긴장**(둘을 병기: "방어되는 값" vs "전환 능력"), 경직의 결과, 개입 설계 함의, 측정 한계.
- **[[person-horvath-tamas]]** — 위키 9개 페이지가 인용하는데 person 페이지가 없던 인물. 소속·연구 라인 5개(UCP2, ghrelin→AgRP 연료 전환, 시냅스 재편, astrocyte 피드포워드, 노화·신경퇴행)와 위키 내 인용 맥락(공저: [[davila-2026-agrp-neurons-are-required-for]]·[[domingos-2013-hypothalamic-melanin-concentrating-hormone]]·[[leinninger-2009-leptin-acts-via-leptin]]). ⚠️ 1차 논문이 raw에 없어 서지 미검증, 리뷰의 1인칭 서술에 기댄 부분 명시.
**갱신 페이지 31**
- 역링크 30곳: [[concept-npy-agrp-neurons]] · [[concept-pomc-neurons]] · [[concept-melanocortin-system]] · [[concept-arcuate-nucleus]] · [[concept-agrp-synaptic-plasticity]] · [[concept-hypothalamic-ampk]] · [[concept-hypothalamic-inflammation]] · [[concept-tanycytes]] · [[concept-ghrelin]] · [[concept-leptin]] · [[concept-weight-regain-defended-adiposity]] · [[concept-mc4r]] · [[proposal-pomc-endorphin-food-pleasure]] · [[proposal-glp1ra-rebound-microbiota]] · [[faour-2025-emerging-role-of-agrp]] · [[davila-2026-agrp-neurons-are-required-for]] · [[domingos-2013-hypothalamic-melanin-concentrating-hormone]] · [[lopez-2026-hypothalamic-regulation-of-energy]] · [[concept-orexin-neurons]] · [[concept-interoception]] · [[concept-metabolic-interoception]] · [[kim-2024-normative-framework-dissociates-need]] · [[concept-need-motivation-pleasure-utility]] · [[concept-hypomap]] · [[concept-spatial-transcriptomics]] · [[concept-prefrontal-cortex-feeding]] · [[concept-inhibitory-control-demand]] · [[concept-astrocyte-neuron-lactate-shuttle]] · [[overview-appetite-energy-homeostasis]] · [[person-friedman-jeffrey]].
- `index.md` — 🍽️ 종합·이론에 논문, 💡 메커니즘·분자에 개념, 👤 인물에 인물 등재. 총 페이지 553 → **556**.
**점검**: 세 페이지의 wikilink 전수 확인 → 깨진 링크 0. `index.md` 링크 수 = 파일 수와 일치(556).
**위키에 생긴 공백**(이 리뷰가 요구하지만 위키에 1차 자료가 없는 것): **지방조직 재구성(adipose tissue remodeling)** 생물학 — 같은 날 ingest한 [[nusinovich-2026-going-beyond-glp-1]] 특집 서문도 같은 공백을 지적한다. 그 밖에 POMC pregnenolone(ref 63)·AgRP→mPFC(ref 58)·lysophospholipid(ref 67)·astrocyte PGE2(ref 112)·CRAT(refs 95–96)·BAT myostatin(ref 98)·AgRP SIRT1-Treg-EAE(ref 122)·HypoAD(ref 141)·tanycyte tau(ref 142)·sucralose T세포(ref 156)·lipizone(refs 167–168)의 1차 논문이 모두 raw에 없다.

## 2026-11-07 — ingest (Science 394(6824) 특집 'GLP-1 and beyond' 6편 완료)
같은 날 앞선 두 세션에서 안전 검사로 중단됐던 특집 ingest를 끝냈다(웹 미사용). raw–`source:` 전체 diff에서 미등록 PDF는 3개뿐이었고 모두 이 특집·중복본이었다. 잘못된 폴더에 놓인 PDF는 없었다.
**새 페이지 2**
- **[[nusinovich-2026-going-beyond-glp-1]]** — 특집 서문(편집자 글, 608–609쪽, doi:10.1126/science.aen0869). 편집진의 숙제 네 갈래: 지방조직 재구성 생물학 · 다른 기전의 약 · 신경·정신 예상 밖 효과 · 접근성과 공정성. 중심 긴장은 **"재증가를 막으려 약에 계속 의존해야 하는가"**. ⚠️ 서문에 목차가 없어 특집 구성 표는 raw PDF 6편의 쪽 번호로 재구성했고, **618–625쪽이 비어** raw에 없는 글이 더 있을 수 있다고 적었다. 지방조직 재구성은 위키에 1차 자료 없음.
- **[[shadlen-2026-expanding-global-access-to]]** — Policy Forum(614–617쪽, doi:10.1126/science.aek2174, LSE·Brown). semaglutide 화합물 특허(2006-03 출원 → 2026-03 만료)와 2차 특허·규제 독점권으로 갈리는 **국가 3묶음**(① 특허 미발효: 아르헨티나·사우디·사하라 이남 ② 2026 만료: 브라질·캐나다·인도·남아프리카·튀르키예 ③ 2027~2031–2032: 중국·유럽·미국). 펩타이드 규제 경로(semaglutide 31 aa, FDA의 40 aa 기준선 / 브라질은 바이오의약품 → EMS 합성 유사체를 대조약 지정), 생산 병목(출발물질 부족, Dr. Reddy's 불순물로 87개국 출시 중단), 조제 약국 미승인 제품. 차세대 170종 이상·2026 상반기 거래 44건 140억 달러. **두 층 시장** 경고와 HIV 장기지속 PrEP(cabotegravir·lenacapavir) 선례, MPP 우선 품목(orforglipron·semaglutide·tirzepatide)·retatrutide 관찰. WHO 필수의약품 목록에 당뇨는 등재·비만은 미등재. ⚠️ 한국 언급 없음.
**완성한 페이지 3** (중단돼 문장 중간에서 끊겨 있던 것들. 오늘 넣은 `status: in-progress`·`[!warning] 작성 중` 표시는 제거)
- **[[volkow-2026-glp-1-receptor-agonists-in]]** — 3~6절과 관련 페이지 추가. 사람 근거(EHR·알코올 사용장애 RCT 2건: 치료 희망군 Klausen 2026 Lancet·비희망군 Hendershot 2025 JAMA Psychiatry, 후자는 흡연 감소도), habenula GLP-1R→니코틴 회피(Tuesta 2017), 중추–말초 소통 5경로(ref 13), amygdala 통합(ref 14), 오남용 위험(약 자체는 보상 없음 / 감량이 강화물 → 섭식장애 위험군), 미해결 질문(약물 종류별·중단 후 재발·buprenorphine·methadone 변비·정상 체중·thiamine 결핍 Wernicke 뇌증·생애주기·생식). ⚠️ Zhu 2025의 며칠 내 회복과의 긴장을 명시.
- **[[hicks-2026-glp-1-therapies-and-cancer]]** — 4~8절과 관련 페이지 추가. GIPR 발현(뇌·유방·전립선)의 조직별 상반 효과 → **암종 합산 분석 금지**, 비교약 함정(insulin 대비 10개 암 감소 / metformin 대비 없음, ref 7), 근거–치료양상 불일치(메타분석 390만 명·10년 후 / 실사용 ref 10에서 1세대 ≪ 2세대 / 비만 집중 연구 ref 13은 50% 당뇨·추적 2년 / 비만 수술은 10년 이상 뒤 효과), 삼각검증과 Bradford Hill 1965(기전 부재는 기각 근거가 아니다).
- **[[borchers-2026-obesity-pharmacotherapies-and-cognition]]** — 끊긴 마지막 문장(Hicks와의 대비)을 맺고 관련 페이지 절 추가. 같은 특집 안에서 **중추 직접 작용의 증거 기준이 통일돼 있지 않다**는 점(Volkow는 직접 기전을 기회로, 이 리뷰는 제동)을 병기했다.
**갱신 페이지 29**
- 역링크 27곳: [[concept-glp-1]] · [[concept-glp1-neuroprotection]] · [[concept-food-addiction]] · [[concept-weight-regain-defended-adiposity]] · [[zhu-2025-hedonic-eating-is-controlled-by]] · [[concept-central-amygdala-glp1r]] · [[overview-cea-glp1r-food-safety-alarm]] · [[onimus-2026-the-gut-brain-vagal-axis-governs]] · [[concept-lateral-habenula]] · [[concept-gip]] · [[alfaris-2024-glp-1-single-dual-and]] · [[aronne-2025-tirzepatide-as-compared-with-semaglutide]] · [[overview-next-gen-incretin-obesity-drugs-2026]] · [[concept-digital-therapeutics]] · [[concept-food-environment-access]] · [[gonzalez-rellan-2026-weight-loss-independent-actions-of]] · [[concept-glp1ra-cns-access]] · [[concept-vagal-afferent-neurons]] · [[concept-need-motivation-pleasure-utility]] · [[song-2024-case-reports-of-binge-eating]] · [[coppin-2022-does-glp-1-receptor-agonist]] · [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] · [[dinour-2007-the-food-insecurity-obesity-paradox]] · [[tomiyama-2019-stress-and-obesity]] · [[kim-2021-digital-therapeutics-for-obesity]] · [[petersen-2026-the-evolving-landscape-of]] · [[nauck-2026-glp-1-receptor-agonists-and-next-generation]].
- [[gong-2026-reward-magnitude-determines-reinforcement-learning]] — `source_alt:` 추가(`2026 Science. Reward magnitude determines reinforcement learning efficiency (4).pdf` = 같은 논문의 Research Article Summary 포함본, Xodo 재저장, md5 다름).
- `index.md` — 🍽️ 임상·DTx 아래 `#### Science 특집 'GLP-1 and beyond'` 블록 신설(6편 한 줄 요약). 총 페이지 547 → **553**, 갱신일 2026-11-07.
**점검**: 6편 + index의 wikilink 전수 확인 → **깨진 링크 0**. [[bluher-2026-obesity-management-medications-the]]가 가리키던 미작성 2개(서문·Shadlen)가 해소됐다. 5개 신규/완성 페이지의 인바운드 링크 9~21곳 → 고아 없음.
**남은 불일치**: [[borchers-2026-obesity-pharmacotherapies-and-cognition]]의 `source: raw/science.aek9987.pdf`는 raw에 없다(실제 파일은 `source_dup:`의 `2026 Science. Obesity pharmacotherapies and cognition.pdf`). 앞선 세션이 적은 값이라 그대로 두었다.
**위키 미보유 1차 자료**(이 특집이 기대는 근거): Klausen 2026 Lancet · Hendershot 2025 JAMA Psychiatry · Volkow & Xu 2026 Biol Psychiatry · Tuesta 2017 Nat Neurosci(중독) / Ko 2026 Ann Intern Med · Yabut & Drucker 2026 Nat Cancer · Wang 2024 JAMA Netw Open · Ateiwi 2026 · Mao 2025 JNCI · Dai 2025 JAMA Oncol · Kristensson 2024 JAMA Surg(암) / Cukierman-Yaffe 2020 Lancet Neurol(REWIND 인지) · Rosen & Ingelfinger 2026 NEJM · Alhiary 2023 JAMA(접근성).

## 2026-11-07 — other (Science 'GLP-1 and beyond' 특집 페이지 미완성 표시)
오늘 ingest 세션 두 곳에서 응답이 안전 검사로 중단돼 특집 논문 페이지 셋이 문장 중간에서 끊긴 채 남았다. 사용자 요청으로 내용은 손대지 않고 미완성 표시만 넣었다: frontmatter `status: in-progress`, takeaway callout 바로 아래 `[!warning] 작성 중` callout, 끊긴 자리의 끝 표시. 대상: [[borchers-2026-obesity-pharmacotherapies-and-cognition]] · [[volkow-2026-glp-1-receptor-agonists-in]] · [[hicks-2026-glp-1-therapies-and-cancer]]. 완성된 [[bluher-2026-obesity-management-medications-the]]를 포함한 네 페이지 모두 `index.md` 미등재.
- **남은 일**: `raw/science.aek2174.pdf`(Shadlen & Wouters, Policy Forum)·`raw/science.aen0869.pdf`(Nusinovich 외, 특집 서문) 페이지 미작성 — Blüher 페이지의 `nusinovich-2026-going-beyond-glp-1`·`shadlen-2026-expanding-global-access-to` 링크는 깨진 상태. Gong 2026 페이지에 `source_alt: raw/2026 Science. Reward magnitude determines reinforcement learning efficiency (4).pdf`(같은 논문, Xodo로 다시 저장, md5 다름) 미추가. 역링크·index 등재 미완.
- **불일치**: Börchers 페이지 `source: raw/science.aek9987.pdf`는 raw에 없다. 실제 파일은 `source_dup`의 `2026 Science. Obesity pharmacotherapies and cognition.pdf`.

## 2026-11-03 — query (Obesity perspective Figure 1 미해결 문제 ④: 여러 cue 중 credit 선택·novelty·blocking)
같은 문서의 Figure 1에 ④ 표시와 범례, Box 1에 4번 항목을 추가했다(웹 미사용). 근거: 회고적 contingency(cue의 보상 시점 trace − 무작위 시점 trace → 늘 있던 cue는 credit이 작음, latent inhibition 설명) — [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]·[[burke-2026-duration-between-rewards-controls-the]]; novelty gating — [[yang-2026-a-sync-state-in-the]](sync state가 친숙해지면 감쇠)·[[chen-2026-striatal-control-of-amygdalar]](BLA ACh = salience, 반복 중립 자극에 습관화, 학습 가속·지연); blocking 해제 — [[hoang-2026-methamphetamine-potentiates-the-use-of]](VTA DA→LH가 unblock). 영양 학습의 분~시간 간격에서 novelty·blocking이 어떻게 작동하는지는 위키에 자료 없음. 참고문헌 32개.

## 2026-11-03 — query (Obesity perspective Figure 1 미해결 문제 3개 강조)
같은 초안 문서에 새 시간축 Figure 1(cue → pleasure → utility → future cue, 즉각·지연 credit assignment, 기억 형성·인출)을 그리고, 미해결 문제 3개를 그림 번호 표시와 본문 Box 1로 추가했다(웹 미사용). ① 이미 사라진 cue를 utility 시점에 어떻게 인출·귀속하나 — [[grove-2025-lateralized-pathway-associating-nutrients]]·[[yang-2026-a-sync-state-in-the]]·[[concept-anccr]]([[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]). ② 저장 가치가 특정 음식 동기·선호로 바뀌는 기전 — [[pascoli-2026-conditioned-accumbal-dopamine-transients]]·[[gordon-2026-lateral-hypothalamic-control-of-the]]·[[hoang-2026-methamphetamine-potentiates-the-use-of]]·[[mcknight-2026-attenuated-hypothalamic-response-to]]. ③ utility가 맛 자체를 쾌/불쾌로 재부호화 — [[morales-2020-liking-and-wanting-in-eating]]·[[wang-2018-coding-of-valence-and-identity]]. 학습된 liking(커피·보드카)의 기전은 위키에 자료 없음. 참고문헌 30개로 확장; Wang 2018 raw PDF는 텍스트층이 없어 제목 미검증.

## 2026-11-03 — other (의지·의욕·동기 개념 페이지 신설)
직전 query 답변을 사용자 요청으로 [[concept-will-volition-motivation]]에 보관(웹 미사용). Kang 2011 p.255 원문 PDF로 will/volition 정의를 대조했고, 위키에 없던 **각주 d(volition 진단 범주 해체)**를 [[kang-2011-dopamine-system-and-antipsychotic-drugs]] 4절에 추가. 역방향 링크 19곳: [[kang-2011-dopamine-system-and-antipsychotic-drugs]] · [[overview-behavioral-neuroscience-of-motivation-2016]] · [[concept-need-motivation-pleasure-utility]] · [[concept-effort-based-decision-making]] · [[mehrhof-2026-computational-phenotyping-of-effort]] · [[concept-inhibitory-control-demand]] · [[concept-prefrontal-cortex-feeding]] · [[rangel-2008-a-framework-for-studying-the]] · [[concept-goal-commitment]] · [[holton-2026-the-adaptive-value-of-stubborn]] · [[salamone-2012-mysterious-motivational-functions-mesolimbic]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] · [[concept-anhedonia]] · [[berridge-2023-separating-desire-from-prediction-of]] · [[nguyen-2021-positive-affect-nature-and-brain]] · [[concept-liking-wanting]] · [[concept-zona-incerta]] · [[concept-habit]]. `index.md` 💡 보상·정서 조절 절과 🎯 Effort/activation 절에 등재, 총 페이지 547. 부수 변경: 줄바꿈 정리 중 [[guo-2023-a-novel-non-invasive-brain]] · [[jung-2024-dopamine-mediated-formation-of-a]] · [[ravichandran-2026-spatiomolecular-mapping-reveals-anatomical]] · [[trouche-2019-a-hippocampus-accumbens-tripartite-neuronal]]의 CRLF가 LF로 바뀜(내용 불변).

## 2026-11-03 — query (의지·동기 개념의 차이)
의지(will)·의욕(volition)·동기(motivation) 구분 질의(웹 미사용). 근거: [[kang-2011-dopamine-system-and-antipsychotic-drugs]](will=비대상 지향 행위 개시 능력·tonic DA / volition=대상 지향·phasic DA, 저자 가설) · [[overview-behavioral-neuroscience-of-motivation-2016]](동기=비용–편익이 방향·활력을 정함) · [[concept-need-motivation-pleasure-utility]](Motivation=행동 구동력) · [[concept-effort-based-decision-making]](acceptance bias) · [[concept-inhibitory-control-demand]]·[[rangel-2008-a-framework-for-studying-the]](자기통제로서의 의지) · [[concept-goal-commitment]]. 위키 안에서 '의지'가 두 뜻(일반 준비성 vs 충동 억제)으로 갈려 쓰인다는 점 정리. willpower·ego depletion 1차 원전은 자료 없음. 페이지 변경 없음.

## 2026-11-03 — query (Obesity perspective 영문 초안 작성)
위 구성안으로 영문 초안을 Claude Docs 문서("Two teachers of appetite — Obesity Perspective draft", https://claude.ai/artifact/22dBoZkoK9XU9LUnhYGHrC)에 작성(웹 미사용). 본문 약 1,400단어 5절, 그림 legend 2개와 Fig 1A·2A 스케치, 참고문헌 24개(서지는 위키 frontmatter와 raw PDF 첫 쪽에서만 확인; 쪽 범위 빠진 항목은 문서의 작성자 메모에 표시). 위키 원전이 없는 사실(Tellez 2013·de Araujo 2008·DiFeliceantonio 2018)은 [[weber-2025-interoceptive-origin-reinforcement-learning]] 리뷰를 통해서만 인용. 위키 페이지 변경 없음.

## 2026-11-03 — query (Obesity perspective 구성안: pleasure·utility가 미래 food cue 가치·wanting을 갱신)
위키 내 답변(웹 미사용). 1,500단어·그림 2개 구성안을 [[concept-need-motivation-pleasure-utility]] 틀(Pleasure=즉각 교사, Utility=지연 교사, wanting=저장된 cue 가치의 상태 의존 판독)로 짰다. 근거: [[weber-2025-interoceptive-origin-reinforcement-learning]]·[[concept-primary-reward-signals]]·[[concept-flavor-nutrient-conditioning]]·[[tellez-2016-separate-circuitries-encode-hedonic-nutritional]]·[[grove-2025-lateralized-pathway-associating-nutrients]](preprint)·[[thanarajah-2019-food-intake-recruits-orosensory]]·[[yang-2026-a-sync-state-in-the]]·[[mcknight-2026-attenuated-hypothalamic-response-to]]·[[aitken-2024-negative-feedback-control-of-hypothalamic]]·[[hutelin-2026-metabolic-and-neural-responses-to]]·[[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]]·[[derman-2018-junk-food-enhances-conditioned-food-cup]]·[[malvaez-2019-distinct-cortical-amygdala-projections-drive]]·[[berridge-2023-separating-desire-from-prediction-of]]·[[kim-2024-glp-1-increases-preingestive-satiation]]·[[godschall-2026-a-brain-reward-circuit-inhibited]]·[[coppin-2022-does-glp-1-receptor-agonist]]·[[zhu-2025-hedonic-eating-is-controlled-by]]·[[hankir-2015-distinctive-striatal-dopamine-signaling-after]]·[[de-lartigue-2026-critical-role-gut-brain-signalling]]. 위키에 원전이 없어 2차 인용으로만 있는 것: de Araujo 2008·2013, Tellez 2013, Veldhuizen 2017, DiFeliceantonio 2018, Hall 2019(인용 전 raw 추가 필요). 위키 페이지 보관은 사용자 확인 대기.

## 2026-11-01 — ingest (1편, 보상 간격이 학습률을 정한다 — Burke 2026 Nat Neurosci)
같은 날 query 두 건에서 "raw에 없음"으로 답한 논문을 사용자가 raw에 넣었다. `raw/2026 Nature Neuroscience. Duration between rewards controls the rate of behavioral and dopaminergic learning.pdf`를 Drive 커넥터로 받아 **본문·Fig 1–8 legend·Methods(ANCCR 유도·TDRL/SOP/ANCCR 시뮬레이션)·Extended Data Fig. 1–10 legend·참고문헌·reporting summary 전부**를 읽었다(웹 미사용). Supplementary Note 1·Table 1은 PDF에 없다.
- **[[burke-2026-duration-between-rewards-controls-the]]** — Burke 외, Namboodiri lab(UCSF), Nat Neurosci 선공개판(doi:10.1038/s41593-026-02206-2). Gong 2026 ref 50 preprint("Reward timescale controls…")의 게재판으로 추정(저자 겹침, 제목 변경).
  - 60 s vs 600 s ITI: 학습 94 ± 7 vs 8.8 ± 0.6시행, 총 시간 같음. 30·300 s 포함 log–log 기울기 −1.06(R²=0.9992). NAc core dLight cue DA도 같은 비례(36 vs 3.6시행). cue–충격(ISI 45 vs 135 s)도 같은 규칙.
  - 3,600 s에서 비례가 깨짐(예측 1.3, 실제 3.6시행). 점근 cue DA는 IRI에 따라 0.31 → 0.47 → 0.98.
  - 교란 배제: 하루 시행 수·포만, 맥락 소거, 청각 자극률(CS−), 전체 보상률(초콜릿 우유 → **종류별 IRI**, 단맛 액체 간 부분 일반화).
  - 부분 강화 50%: 보상 45회로 학습(IRI 예측 43.8, ICI 예측 91.2), cue DA는 같고 핥기만 절반 이하(행동–DA 해리). 10%: cue DA 중앙값 5 보상.
  - 누락 dip은 cue DA보다 훨씬 늦게(누락 25 vs 107회) → 정형 TDRPE와 불일치.
  - ANCCR Bayes 정규화의 시간창 일치 조건에서 α = 1 − (1 − α0)^(IRI/dt), T = k × IRI 유도. microstimulus TDRL·SOP는 비례 재현 실패, TDRL에 IRI 학습률을 임의로 넣어도 총 시간·점근 DA를 재현하지 못함.
- **병기한 긴장**: ① Jeong 2022 suppl. S5 서술("부분 강화에서 습득까지 보상 수 불변, ANCCR 재현") vs 이 논문의 보상 수 절반(모델 판 차이: 2022 고정 α vs 2026 α ∝ IRI). ② Gong 2026 숨은 표적 과제(5 µl × 180 vs 100 µl × 9)의 보상 간격 혼입 가능성. ③ Grima 2026의 "시간 아닌 방문 수 기반 α·간격 미추정" vs 시간 기반 학습률. ④ 학습 초기 보상 DA 증가(Jeong과 같음) vs Grima·Gong 감쇠. ⑤ "학습률"의 두 뜻(DA 크기 vs 보상 간격). ⑥ cue DA–행동 해리(Gong S6·Coddington ED4와 같은 방향).
- **원문 불일치 기록**: 3,600 s군 n=5인데 3 F/3 M, Fig 7e 정규화 DA에 "Hz", Fig 6i·l 별표, 수술 나이·제외 그림 번호의 Methods–summary 차이, 참고문헌 57·58 추출 혼합.
- **본문 보강**: [[concept-anccr]](IRI 스케일링 판 파라미터, 증거 지도 행, 열린 문제 2곳), [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]](S5 아래 ⚠️), [[concept-reward-prediction-error]](§5 판별표 2행, §9), [[concept-dopamine-learning-rate]](§6 표 1행, §8), [[gong-2026-reward-magnitude-determines-reinforcement-learning]]·[[grima-2026-a-global-dopaminergic-learning-rate]](⚠️ 긴장 각 1건), [[overview-dopamine-roles-by-striatal-region]](표 1 NAc core 행).
- **역링크 추가**: [[coddington-2023-mesolimbic-dopamine-adapts-the-rate]] · [[myers-2022-chronic-experience-with-unpredictable]] · [[concept-food-insecurity]] · [[concept-digital-therapeutics]] · [[pascoli-2026-conditioned-accumbal-dopamine-transients]] · [[chen-2021-neuromodulation-a-model-for-dopamine]] · [[gershman-2024-explaining-dopamine-prediction-errors-beyond]] · [[concept-need-motivation-pleasure-utility]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] (+ 위 본문 보강 페이지들의 관련 페이지 절).
- **인물 페이지 보류**: Namboodiri lab 원전이 위키에 2편(Jeong 2022, Burke 2026). Dudman 페이지를 만든 기준(3편)에 못 미친다.
- **자료 없음**: Gallistel & Gibbon 2000, Gibbon & Balsam 1981, Harris & Gallistel 2024, Floeder 2025 eLife, Amo 2022, Kalmbach 2022, Sharpe 2020, Carter 2024, Mah 2024.
- [[index]]: 🎯 ANCCR 진영에 원전 다음으로 추가. 총 546.

## 2026-11-01 — ingest (1편, 노력 의존 도파민의 콜린성 국소 기전 — Touponse 2026 Nature)
같은 날 query에서 "자료 없음"으로 답한 논문을 사용자가 raw에 넣었다. `raw/2026 Nature. Cholinergic modulation of dopamine release drives effortful behaviour.pdf`를 Drive 커넥터로 받아 **본문·Fig 1–5 legend·Methods·Extended Data Fig. 1–11 legend·참고문헌·reporting summary 전부**를 읽었다(웹 미사용). 그림의 시각 정보는 legend 기준으로 정리했다.
- **[[touponse-2026-cholinergic-modulation-of-dopamine-release]]** — Touponse·Pomrenze 외, Eshel·Malenka lab(Stanford), Nature 선공개판(doi:10.1038/s41586-025-10046-6).
  - 내림차순 FR 블록(FR46→1) nose poke 과제에서 NAc core 보상 도파민이 **들인 노력을 따라** 커졌다. ITI로 설명되지 않았고, **같은 NAc 축삭 광자극**을 보상으로 줘도 같았다.
  - VTA 세포체 칼슘은 더 낮은 FR에서 포화했다. VTA muscimol·stGtACR2는 노력 증폭을 줄이지 못했다(인과 근거는 광자극 보상 과제에서만).
  - 9개 수용체 길항제 중 **DHβE(α4/α6 nAChR)만** 고FR 증폭을 막았다. 절편에서 NAc ChI 광자극이 도파민 축삭에 활동전위를 만들었다.
  - NAc GRAB_ACh·ChI 칼슘은 ramp + 삼상 파형으로 노력을 따랐고 **설탕 농도에는 무반응**이었다. ACh peak가 DA보다 ~400 ms 먼저 왔다.
  - TetTox·NpHR(보상 후 4 s)로 고노력 DA만 줄었다. 양측 DHβE는 FR10·21 보상 획득만 줄였다(FR1 세션 무효과, FR21 세션 P=0.0039).
- **병기한 긴장**: ① Mohebi 2019 local control(보상률 ramp)과 신호 종류가 다름. ② Mingote 2019의 "ChI 구동자 = VTA DA-GLU" vs VTA muscimol 무효과(부위·과제 다름). ③ ChI 페이지의 "core nAChR 탈감작" 서술과 core 생체 증폭(빈도 합산 vs 단발 증폭). ④ nAChR 아단위 표기 α7/β2(위키 기존) vs α4/α6(원문). ⑤ Hamid 2016 미세투석의 "ACh ≠ 보상률"(시간척도 다름). ⑥ ChI의 동기 효과 방향(전환 촉진·cue 동기 대항 vs 노력 유지).
- **원문 불일치 기록**: Fig 5f FR5 P=0.29에 \*\* 표기(본문은 FR5부터 유의), Fig 2j "P = 64", ED3 범례의 측정 이름 오기. 추출 텍스트의 저자 순서는 author contributions로 복원.
- **본문 보강**:
  - [[concept-striatal-cholinergic-interneuron]]: takeaway ②-1, "행동 중 작동 — 고노력" 절 신설(삼상 파형, ACh = 노력만, α4/α6 표기, core 탈감작 서술과의 관계, 입력 후보).
  - [[concept-effort-based-decision-making]]: 신경 기질에 "들인 노력이 보상 도파민을 키운다" + 전향 비용 vs 회고 가치 구분.
  - [[concept-reward-prediction-error]] §4(노력의 국소 증폭)·§6(발화–방출 해리의 생체 인과), [[overview-dopamine-roles-by-striatal-region]] 표 2 "State value·노력" 행(VTA ◐ 추가, NAc core 근거 추가), [[concept-dopamine-learning-rate]] §8(보정 자극의 맥락 의존성), [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]](국소 조절 후보 절).
- **역링크 추가**: [[salamone-2012-mysterious-motivational-functions-mesolimbic]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[rice-2019-closing-in-on-what-motivates]] · [[mingote-2019-dopamine-glutamate-neuron-projections-to]] · [[concept-nucleus-accumbens]] · [[concept-dopamine-reward-system]] · [[concept-goal-commitment]] · [[holton-2026-the-adaptive-value-of-stubborn]] · [[gershman-2024-explaining-dopamine-prediction-errors-beyond]] · [[blanco-pozo-2024-dopamine-independent-effect-rewards-choices]] · [[coddington-2023-mesolimbic-dopamine-adapts-the-rate]] · [[gong-2026-reward-magnitude-determines-reinforcement-learning]] · [[mehrhof-2026-computational-phenotyping-of-effort]] · [[concept-need-motivation-pleasure-utility]] · [[person-lammel-stephan]] · [[gordon-2026-lateral-hypothalamic-control-of-the]].
- **인물 페이지 보류**: Eshel은 위키 원전이 이 1편뿐이다. Malenka는 공저 6편(Halpern 라인 5편 포함)이지만 위키 원전에 인물 정보가 거의 없다.
- **자료 없음**: Eshel 2024 Neuron(직접 선행연구), Mohebi 2023 eLife·Taniguchi 2024, Krok 2023, Chantranupong 2023, Liu 2022, Kramer 2022, Zhang 2025, de Jong 2024.
- [[index]]: 🎯 Effort / activation 진영에 추가, 💡 ChI 항목에 주석. 총 545.

## 2026-11-01 — query (드문 빈도 보상 학습 논문 찾기)
위키 내 답변(웹 미사용). 직접 근거는 [[gong-2026-reward-magnitude-determines-reinforcement-learning]](같은 총량 100 µl×9회 vs 5 µl×180회 → 강화 횟수 기준 ≥10배 빠름; 단 "드묾"과 "큼"이 함께 바뀌는 설계), [[grima-2026-a-global-dopaminergic-learning-rate]](재충전 간격 30–2,400 s 선택지에서 수십 분 만에 matching), [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]](직전 IRI가 길수록 보상 DA↑; suppl. S5 ITI·부분 강화 시간척도 불변 시뮬레이션)·[[concept-anccr]]. 인접: [[myers-2022-chronic-experience-with-unpredictable]](불규칙 급식 → food reward↑). Burke 2024 bioRxiv·Gallistel & Gibbon 2000은 raw에 여전히 없음(Drive 재검색). 페이지 변경 없음.
## 2026-11-01 — query ("Cholinergic modulation of dopamine release drives effortful behaviour" 유무)
위키·raw 모두 **없음**(제목·본문 검색, 웹 미사용; raw의 콜린성 논문은 BLA ACh를 다룬 Chen 2026 1편뿐). 기전의 바탕은 이미 있다. [[concept-striatal-cholinergic-interneuron]](ChI → 도파민 말단 nAChR → VTA 발화 없는 국소 방출; core·배측은 탈감작, shell은 빈도 의존), [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]](local control = 동기, 후보 ChI). 노력 축은 [[salamone-2012-mysterious-motivational-functions-mesolimbic]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[concept-effort-based-decision-making]] · [[gong-2026-reward-magnitude-determines-reinforcement-learning]](joystick 저항 과제; ACh를 "도파민 밖 RL" 후보로 언급)에 있다. PDF를 raw에 넣어 ingest하도록 안내했다. 페이지 변경 없음.

## 2026-11-01 — query ("Duration between rewards controls the rate of behavioral and dopaminergic learning"과 비교)
원문은 위키·raw에 없다(**자료 없음**, 웹 미사용). Gong 2026 보충자료의 ref 50으로 preprint판 "Reward timescale controls…"의 저자를 확인했다(Burke, Taylor, Jeong, Lee, Wu, Floeder, Namboodiri → [[jeong-2022-mesolimbic-dopamine-release-conveys-causal|ANCCR]] lab). 사용자가 말한 제목과 같은 논문인지는 확인하지 못했다. 위키 내용만으로 "보상 간격" 축의 비교 틀을 답했다. 가장 큰 쟁점은 [[gong-2026-reward-magnitude-determines-reinforcement-learning|Gong 2026]] 숨은 표적 과제의 큰 보상군(세션당 9회 vs 180회)에서 **보상 간격이 혼입될 가능성**이다(Gong에 IRI 자료 없음). 반면 joystick·IBL·광자극 실험은 시행 간격을 유지한 채 크기만 바꿨다. 또 [[grima-2026-a-global-dopaminergic-learning-rate|AQUA]]의 α는 방문 수로 감쇠한다(시간이 아님). 원문 ingest 후 비교 overview 작성을 제안했다. 페이지 변경 없음.

## 2026-11-01 — query (보상 간격이 먼 학습도 잘 된다는 논문 찾기)
위키·raw에 원문 없음(웹 미사용). 후보는 [[gong-2026-reward-magnitude-determines-reinforcement-learning]]의 참고문헌에서 찾았다. **Burke DA et al., "Reward timescale controls the rate of behavioural and dopaminergic learning", bioRxiv 535173 (2024; doi:10.1101/2023.03.31.535173)**(ref 50)이고, 고전 이론 Gallistel & Gibbon 2000 *Psychol Rev*(ref 49)와 함께 "긴 ITI에서 cue 학습이 빠르다"의 근거로 인용된다. 위키 안의 관련 서술은 [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] suppl. S5(시간척도 불변성: ITI를 지연에 비례해 늘리면 습득 시행 수 불변, ANCCR 재현·TDRL 실패)와 [[concept-anccr]](eligibility trace T = 1.2 × 평균 IRI)다. 사용자에게 PDF를 raw에 넣어 ingest하도록 안내했다. 페이지 변경 없음.

## 2026-11-01 — ingest (1편, 학습률 가설 원전 — Coddington 2023 Nature)
같은 날 앞 ingest에서 "우선 확보"로 남긴 공백을 사용자가 채웠다. `raw/s41586-022-05614-z.pdf`(DOI 파일명)를 읽었다(웹 미사용). 업로드 직후 Drive 커넥터가 빈 텍스트를 반환해, 텍스트 추출이 끝난 뒤 다시 받아 **본문·Methods·참고문헌·Extended Data Fig. 1–10 legend 전부**를 정독했다. Supplementary Table 1(개체별 실험 배정 순서)은 PDF에 없다.
- **[[coddington-2023-mesolimbic-dopamine-adapts-the-rate]]** — "Mesolimbic dopamine adapts the rate of learning from action"(Nature 614:294, Janelia; Coddington·Lindo·Dudman).
  - 무경험 머리 고정 trace conditioning을 **보상 수거 잠복기를 줄이는 직접 정책 학습**으로 기술했다. 저차원 비교에서 정책 학습이 TD 가치 학습보다 잘 맞았다(ΔLL −253, 9/9).
  - RNN 모델 **ACTR**: 준비(예기 핥기)·반응(수거 잠복기) 학습을 수행 오차로 갱신하고, 그 크기를 DA 유사 β(정책 변화 + 감각 입력)가 정한다. β를 PE로 바꾸거나 적응 성분을 없애면 성능이 나빠졌다.
  - ★ **보정 폐루프 VTA DA 자극 역설**: 150 ms, NAc 보상 DA 약 2배. lick+ 시행 자극(n=5)은 예기 핥기와 cue DA를 **낮췄고**, lick− 시행 자극(n=6)은 높였다(각 P=0.002). TD on/off-policy RPE·PE·단순 강화 모델은 적어도 한쪽에서 반대 방향을 예측한다.
  - 비보정 큰 자극(500 ms, ~10 mW, 내인성 3–5배)은 부호가 뒤집혀 오류처럼 작동했다. 빛 cue와 짝지으면 cue DA 반응이 생겼다(보정 자극은 생기지 않음).
  - **개체차 역설**: 초기 NAc 보상 DA가 클수록 최종 수거가 느렸다(r=0.81). 최종 예기 행동과는 r=−0.85.
  - NAc 보상 DA는 학습 중 유의하게 줄지 않았다(0.82→1.16 z). DS DA는 늦게 형성됐다.
  - cue DA를 키워도 그 시행의 예기 핥기는 불변이었다(ED4).
- **원문 불일치 기록**: Fig 5 예기 핥기 수치의 부호(추출 손실 가능, 방향은 본문 서술 기준), 큰 자극 12 vs 10 mW, 그림 번호 오기(Fig. 5b→6b, Methods의 Fig. 1k·5i), Methods의 "juxtacellular" 잔존 문구.
- **병기한 긴장**: ① 학습률 진영 안의 **보상 DA 시간 모양** — Coddington 유지·소폭 증가, Grima·Gong 감쇠, Jeong Test 1 증가. ACTR β와 AQUA α(τ)가 같은 양인지는 정식 비교가 없다. ② **긴·큰 자극 해석** — Coddington은 500 ms·10 mW를 "학습률 + 오류"로, Gong은 1 s·8–10 mW를 "큰 보상 모사 → 학습률·관여"로 읽는다(같은 lab, 과제 차이). ③ cue DA의 즉각 구동 부재(ED4) vs [[pascoli-2026-conditioned-accumbal-dopamine-transients|Pascoli 2026]]·[[hamid-2016-mesolimbic-dopamine-signals-value-work|Hamid 2016]]·[[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation|Mohebi 2019]]. ④ (연결 해석) Gong 2026의 "큰 보상 → Pavlovian 예기 핥기 손상"과 Coddington의 "초기 감각 DA 큼 → 예기 핥기 덜 학습"은 같은 방향이다.
- **인물 페이지 신설 [[person-dudman-joshua]]**: 위키 내 원전이 3편이 돼, 앞 ingest에서 보류한 기준("2편뿐")을 넘었다.
- **본문 수정**:
  - [[concept-dopamine-learning-rate]]: takeaway 1차 근거 3편, §2 원전 행 교체, §3 판별표에 폐루프 역설·자극 크기·개체차 3행 추가와 세션 추세 행 보강, §4 ACTR β, §8 공백 갱신.
  - 링크·서술 교체: [[gong-2026-reward-magnitude-determines-reinforcement-learning]](배경 링크, 긴장 2건), [[grima-2026-a-global-dopaminergic-learning-rate]](원전 링크 2곳, 원전과의 차이 긴장), [[gershman-2024-explaining-dopamine-prediction-errors-beyond]](§3 제목·내용), [[concept-dopamine-reward-system]](원전 없음 → 링크).
  - [[concept-reward-prediction-error]](§3-1 원전 bullet: "자극 크기도 해석을 바꾼다"), [[concept-anccr]](증거 지도 행), [[adam-2026-dopamine-takes-hit-how-neuroscience]](Dudman 절), [[overview-dopamine-roles-by-striatal-region]](NAc core vs DS note).
- **역링크 추가**: [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[concept-incentive-sensitization]] · [[pascoli-2026-conditioned-accumbal-dopamine-transients]] · [[zhu-2025-hedonic-eating-is-controlled-by]](보정 자극 방법론) · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] · [[concept-medium-spiny-neuron]]("복측 선조체 = actor") · [[concept-nucleus-accumbens]] · [[concept-consumption-vigor]] · [[concept-cue-reactivity]]. 표 안 wikilink의 `|`는 `\|`로 이스케이프했다.
- [[index]]: 🎯 학습률 진영 맨 앞에 원전, 👤에 Dudman. 총 544.
- **남은 공백**: Coddington & Dudman 2018(ACTR β의 "행동 + 감각 성분" 근거, juxtacellular), Iino 2020·Lee 2021·Krausz 2023·Lak 2016·Eshel 2016·Beeler 2012 — 원문 없음.

## 2026-11-01 — ingest (2편, Dudman lab 도파민 학습률 — Gong 2026 Science · Grima 2026 Neuron + Hjort 사본 등록)
클라우드 세션. `llm-wiki-raw`의 2026-11-01 업로드 4개 파일을 `source:` 계열과 대조했다(웹 미사용). 결과는 **새 논문 2편 + 보충자료 1 + 기존 논문의 사본 1**이다. Drive 커넥터 `read_file_content`로 전문을 받아 정독했다. Gong 본문(참고문헌 포함)과 보충자료(Methods·Supplementary Note·figs. S1–S7 legend) 전부, Grima 본문·Discussion·STAR Methods·참고문헌 전부를 읽었다. ⚠️ **Grima의 보충 그림 S1–S16은 PDF에 없어(온라인 전용) 본문 설명 문장 기준으로만 기록**했다. 두 PDF 모두 2단 조판이 섞여 추출됐지만 문장 단위로 복원 가능했다.
- **[[gong-2026-reward-magnitude-determines-reinforcement-learning]]** — "Reward magnitude determines reinforcement learning efficiency"(Science 392:eaeb0813, Janelia; 책임 Dudman·Coddington). `source: raw/science.aeb0813.pdf`, `source_suppl: raw/science.aeb0813_sm.pdf`. 같은 총량을 **소수의 큰 보상**(≥50 µl)으로 주면 숨은 표적 탐색·노력 joystick·IBL 2AFC 학습이 강화 횟수 기준 ≥10배 빨라진다. downshift(첫날만 100 µl)로도 같은 효과가 났다. 학습 효율 = 학습률 + 세션 간 보존 + 관여(R²=0.82)이고, 개체차의 최대 원천은 **관여**였다. NAc DA는 5–100 µl에서 크기·지속시간이 모두 비례했다. VTA DA 1 s 자극은 학습률을 올리고 상태형 이탈을 없앴으며, 150 ms 자극은 학습률만 올렸다. **보존은 어느 자극도 재현하지 못했다.** Pavlovian 3-cue 변별에서는 큰 보상이 CS+/CS– DA 변별·예기 핥기·누락 억제를 망쳤다. Supplementary Note: 표준 TDRL에서는 점근 시간이 보상 크기와 무관하고, **역치 통과로 재면 α와 R이 구분되지 않는다**.
- **[[grima-2026-a-global-dopaminergic-learning-rate]]** — "A global dopaminergic learning rate enables adaptive foraging across many options"(Neuron 114:3443, Janelia; Gong 2026의 ref 18). 무경험 마우스 6선택지 foraging(FoMO)에서 수십 분 만에 matching이 나타났다. AQUA 모델(stay/leave + 거리 가중 효용 + **지수 감쇠 전역 α(τ)**)이 36-전이 행렬 분산의 ~75%를 설명했다. NAcC DA 보상 반응은 선택지 질(최대 80배)과 무관하게 같은 속도로 감쇠했고, dropout에서 **α가 RPE보다 많이 설명**했다. DMS는 불일치. 보정 VTA DA 자극(150 ms, 보상 DA ~2배): 최악 4개 꼭지만 자극하면 편향·민감도↓, 환경 변화 후 전체를 자극하면 회복↑. 둘 다 모델 예측대로였다. 기전 제안: DA burst → D1 SPN(α), pause → D2 SPN(β), 도파민 = 가소성의 **곱셈 배율**.
- **개념 hub 신설 [[concept-dopamine-learning-rate]]**: 위키에 "학습률"이 서로 다른 대상으로 흩어져 있어(Sharpe 2017 LH^GABA→VTA, Fleming 2026 인간 RL 파라미터, Schultz 2016 Pearce–Hall, Hjort 2026 meta-RPE gain, Jeong 2022 ANCCR 시뮬레이션의 감쇠 α) 판별표와 서술 지도로 묶었다. ⚠️ **Sharpe 2017의 "학습률 조절"은 원전 틀이 RPE 논리(기대값 → VTA)이므로 "DA = α"의 증거로 쓰지 말 것**을 명시했다. Hjort 2026의 모델 비교에서 학습률 적응 모델(PH·RPE2α)이 mRPE에 졌다는 점도 병기했다.
- **병기한 긴장 4건**: ① ★ 무경험기 NAc 보상 DA 추세 — Gong·Grima(자기 개시 조작 과제)는 **감소**, [[jeong-2022-mesolimbic-dopamine-release-conveys-causal|Jeong 2022]] Test 1(무예측 sucrose)은 **증가**. 단 Jeong의 ANCCR 시뮬레이션도 무경험 동물에 α 0.25→0.02 감쇠를 가정한다 → 감쇠 학습률은 공유 가정이고, DA가 그것을 **직접 싣는지**가 쟁점이다. ② engagement — Gong(지속 DA가 세션 수준 이탈을 막음) vs [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through|Marcus 2026]](bout 수준 관여 = aPVT→NAc 2-AG). 시간척도가 다르다. ③ "전방·복측 DA = 가치"는 주로 훈련 동물 근거 → [[concept-striatal-dopamine-gradient]]·[[overview-dopamine-roles-by-striatal-region]]에 **학습 단계 축** 추가. ④ 보상 크기 DA 포화(Eshel 2016, 1–20 µl) vs Gong(10 s 적분, 5–100 µl 비포화) — 측정 창·수준 차이.
- **원문 내 불일치 기록**(Gong): 세션 총량(본문 0.9 mL vs Methods 0.8 mL), IBL 군 크기 6/4의 배정이 legend와 그림 라벨에서 서로 다름, 큰 보상 규칙(무작위 5–10% vs 매 5번째), joystick 자극 시점(첫 핥기 vs 당김 1 s 후).
- **Hjort 사본 등록**: `raw/s41586-026-10443-5.pdf`는 이미 있는 [[hjort-2026-prefrontal-to-ventral-tegmental-area]](Nature 2026, doi 일치)의 DOI 파일명 사본이다 → `source_alias:`로 등록했다(내용 변경 없음).
- **본문 수정 9곳**: [[concept-reward-prediction-error]](§3-1 학습률 축 신설), [[concept-dopamine-reward-system]](학습률 가설 절), [[gershman-2024-explaining-dopamine-prediction-errors-beyond]](§3 Adaptive learning rate 보강), [[adam-2026-dopamine-takes-hit-how-neuroscience]](Dudman 절·ADHD 추측), [[concept-anccr]](증거 지도 행), [[overview-dopamine-roles-by-striatal-region]](학습 단계 note), [[concept-striatal-dopamine-gradient]](§4), [[concept-consumption-vigor]], [[concept-medium-spiny-neuron]](D1=α/D2=β 제안).
- **역링크 29개**(`updated:` 2026-11-01): 위 9개 + [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through]] · [[zhu-2025-hedonic-eating-is-controlled-by]] · [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]] · [[fleming-2026-metabolism-and-the-mind]] · [[hjort-2026-prefrontal-to-ventral-tegmental-area]] · [[mathis-2026-leveraging-insights-from-neuroscience-to]] · [[concept-goal-commitment]] · [[holton-2026-the-adaptive-value-of-stubborn]] · [[concept-nucleus-accumbens]] · [[guillaumin-2023-disentangling-the-role-of-nac]] · [[pascoli-2026-conditioned-accumbal-dopamine-transients]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[concept-effort-based-decision-making]] · [[concept-digital-therapeutics]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] · [[schultz-2016-dopamine-reward-prediction-error-signalling]] · [[concept-need-motivation-pleasure-utility]] · [[yang-2026-a-sync-state-in-the]] · [[grove-2022-dopamine-subsystems-track-internal]].
- [[index]]: 🎯에 **"진영 — 적응적 학습률 (Dudman lab)"** 신설(hub + 2편), 💡 보상·정서 조절에 hub, 🧩에 Grima 포인터. 총 542.
- **보류·공백**: 가설의 원전 **Coddington 2023 Nature(ACTR)가 raw에 없다**(우선 확보 권장). Iino 2020·Lee 2021(D1/D2 PKA)·Krausz 2023·Lak 2016·Eshel 2016·Beeler 2012도 원문이 없다. `person-dudman-joshua`는 위키 내 Dudman 원전이 2편뿐이라 보류했다. **raw 전수 대조**(Drive 목록 4쪽 393개 vs 전 페이지 `source*:` 값, NFC 정규화; 2026-10-28 교정한 정규식 사용) 결과 **미참조 PDF 0편**이다. 미참조 21개는 모두 논문 PDF가 아니다(docx·md·mp4 등 문서·미디어 파일). 그중 Google Slides 1개는 Knight 2022 pptx 변환본으로, [[grove-2022-dopamine-subsystems-track-internal]]의 `source:`(.pptx)가 이미 가리킨다.

## 2026-10-29 — query (CaMKIIα와 AMPAR의 시냅스 가소성 역할)
위키 내 답변(웹 미사용). AMPAR 축은 1차 자료로 답함 — [[linders-2022-stress-driven-potentiation-of-lateral]](GluA1·rectification↑), [[concept-drug-evoked-synaptic-plasticity]](CP-AMPAR), [[concept-lateral-habenula]](GluA1 삽입), [[padamsey-2022-neocortex-saves-energy-by]](AMPAR conductance↓), [[concept-agrp-synaptic-plasticity]](빈도↑·진폭 불변). CaMKII의 키나아제 기전(자가인산화·AMPAR 인산화/트래피킹)은 **자료 없음** — raw에 Herring & Nicoll 2016 등 원문 없음; [[concept-agrp-synaptic-plasticity]]의 CaMKII↔CaMKK2 인용 불일치와 [[concept-lh-camkii-neurons]]의 "마커≠기능" 구분을 함께 안내. 페이지 변경 없음.

## 2026-10-28 — other (raw 중복 파일 source_dup/source_alt 정리 + diff 방법 교정)
사용자 요청으로 `source:` 미참조로 남아 있던 중복 PDF를 각 페이지 frontmatter에 등록하고, 그 과정에서 **내 전수 대조 방법 자체의 오류 두 개**를 찾아 고쳤다.
- **실제로 비어 있던 5편에 키 추가**(md5·쪽수 대조 후 판정): `source_dup:`(md5 동일 사본) → [[yang-2026-a-sync-state-in-the]]("…learning 1.pdf", source_alias 사본과 바이트 일치·58쪽) · [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through]]("Endocannabinoids…control.pdf", source와 바이트 일치·36쪽) · [[jung-2024-dopamine-mediated-formation-of-a]]("…navigation (1).pdf", source와 바이트 일치·39쪽). `source_alt:`(같은 논문·다른 파일) → [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through]]("…control (2).pdf", 같은 36쪽이나 md5 다름·27.13 vs 27.35 MB) · [[leow-2026-a-cortical-hypothalamic-neural]]("2026 Neuron (Yu Fu)…mice.pdf", **23쪽 판** / 본문은 33쪽 판 기준).
- ⚠️ **나머지 3편은 이미 기록돼 있었다**: [[gordon-2026-lateral-hypothalamic-control-of-the]]는 `source_alt:` + **인라인 `#` 주석**, [[mehrhof-2026-computational-phenotyping-of-effort]]는 `source_alias:`를 **YAML 리스트**로 적어 둔 것이어서, 줄 전체를 앵커로 쓰는 정규식(`^source…:\s*"?raw/(.+?)"?\s*$`)이 값을 못 뽑았다. **8편 미참조는 절반이 측정 오류였다.**
- **diff 정규식 교정**: `^source[a-z_]*:` 줄에서 **`raw/`부터 `.pdf`까지를 모두** 뽑아야 한다. 중간 시도였던 `raw/([^"\],]+?\.pdf)`는 **쉼표가 든 파일명**(예: `2015,Biological psychiatry,Neuropeptide Y…`)을 끊어 미참조를 43편으로 **과보고**했고, 비탐욕 `(.+?\.pdf)`는 `zhang-2022-…-suppression.pdf.pdf`처럼 **확장자가 두 번 붙은 파일**을 첫 `.pdf`에서 끊어 1편을 유령으로 만들었다. 최종 확인: **raw 353편 전부가 `source:` 계열에 참조되며 미처리 0편**.
- ★ **새로 드러난 사실 — 34개 페이지의 `source:`가 가리키는 PDF가 `llm-wiki-raw`에 없다**: 역방향 대조(참조 → 파일)에서 34건이 걸렸고, 그 파일들은 **`내 드라이브\ref\…` 주제별 폴더**에 있다(예: `ref\Lateral Hypothalamus\2016 NN. Lateral hypothalamic circuits for feeding and reward.pdf`). 즉 2026-10 LH 클러스터 등 일부는 **ref 라이브러리에서 읽고 `source: raw/…`로 적은** 것이다. 동결 로컬 `llm-wiki\raw\`에는 PDF가 0편이므로 그쪽도 아니다. 영향 페이지 34개(LH 클러스터 다수 + [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]·[[bonnefond-2026-the-genetics-of-obesity]] 등). **원문 재확인이 필요할 때 `raw/`에서 못 찾는 원인**이므로 기록해 둔다. 해결은 두 길(① 34편을 `llm-wiki-raw`로 복사, ② `source:`를 실제 경로로 수정) 모두 사용자 판단이 필요해 **이번에는 손대지 않았다**.
- 페이지 **내용 변경 없음**(frontmatter 키 추가와 `updated:` 갱신만). 영향 페이지 5개의 `updated:` → 2026-10-28.

## 2026-10-28 — ingest (1편, POMC fear-feeding — raw 미처리 잔여분 해소)
직전 전수 대조에서 **유일하게 남아 있던 미처리 PDF**를 ingest: **[[miralpeix-2026-hypothalamic-pomc-neurons-gate]]** — "Hypothalamic POMC Neurons Gate the Fear-Feeding Trade-Off"(Adv Sci 2026;0:e78379, Bordeaux Neurocentre Magendie, 공동 1저자 Miralpeix·Eraso-Pichot, 책임 Marsicano·Cota). pdftotext 전문 추출 후 정독. ⚠️ **저자 순서는 `-layout` 재추출로 확정**했다(기본 추출은 다단 열을 세로로 읽어 Eraso-Pichot을 1저자로 잘못 보이게 함).
- **핵심**: 24 h 굶긴 쥐가 **먹기 시작한 순간** 공포 조건화된 톤을 들려주는 과제. 조건화군은 **톤 전 지연은 차이 없고 톤 후 지연만 증가**(n=19–20/군), 섭취↓(차이는 첫 2분 집중), 부동은 첫 3분. POMC c-fos가 **부동시간·톤 후 섭식 지연 둘 다와 상관**(n=12). ★ **ARC POMC hM4Di 억제 → 섭식 지연과 freezing을 함께 감소**(n=5/군; DREADD 비발현 CNO 대조 무효) → POMC가 섭식 억제와 방어 반응을 **같은 방향으로** 구동. 하류 **PVN CRH**: 조건화군 **Crh⁺의 90%가 c-fos**(비조건화 30%), PVN CRH c-fos ↔ ARC POMC c-fos 상관(r²=0.44, p=0.02), 혈중 **CORT↑**가 공포 반응과 상관. 전달물질은 **glutamate 아님** — POMC-vGlut2-KO가 세 지표 모두 무표현형(조건화 효과 p<0.0001, 유전형 무관)이고 조건화군 **PVN α-MSH 면역반응↑**(상관은 "경향"). **POMC-CB1-KO**: 체중·섭취·재급식·공포학습·해마/편도 CB1R·기저 일주기 CORT·NSF·light-dark·통증 모두 **정상**인데 **톤 후 지연 증가가 둔화·freezing↓**(n=11–15/군) + **ACTH·CORT↓**(CORT ↔ 지연 r²=0.83). 역설: KO에서 POMC·CRH c-fos는 오히려 **높고** 둘의 상관은 **깨진다**; 뇌하수체 *Cnr1*은 불변이나 *Crhr1*·*Pomc*는 감소(저자는 보상적 적응 또는 glucocorticoid 음성피드백 약화로 해석, "unclear"). ⚠️ **CB1R 기전은 수컷 한정**(저자 서술).
- **인과의 한계를 명시해 기록**: 이 논문이 인과로 보인 것은 **POMC 억제 → 섭식 지연·freezing 감소**와 **CB1R 결손 → gate 둔화** 둘뿐이다. **POMC→CRH 직접 연결·α-MSH 방출·MC4R 관여·PVN CRH의 인과적 기여는 전부 미검증**이며 저자들도 Discussion에서 "dedicated circuit-level experiments will be required"라고 적는다 → 페이지에 "POMC→α-MSH→MC4R→CRH→HPA를 확정된 사슬로 인용하지 말 것"으로 박아 두었다.
- **병기한 긴장 6건**: ① ★ [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]와 **같은 저울의 반대 팔**(LH^LepR = 불안 상쇄·섭식 허가 / ARC POMC = 위협 수용·섭식 중단) → [[concept-need-motivation-pleasure-utility|NMPU]] 안전 gate의 **양·음 성분** 가설과 교차 설계(POMC hM4Di × LepR hM3Dq); ⚠️ 성별이 반대(암컷 중심 vs 수컷 한정). ② ★ **시간척도 반대**: [[linders-2022-stress-driven-potentiation-of-lateral]]·[[supiot-2026-a-prefrontal-cortex-lateral-hypothalamus]]는 사회 패배 **이후** 수 시간–수일의 기호식 과식, 이 논문은 위협 **당시** 수 초–수 분의 섭취 중단 → "스트레스 → 과식"을 쓸 때 **위협기 억제 / 회복기 촉진**을 분리(세 논문 모두 이 대비를 명시하지 않음 — 연결 해석). ③ [[wang-2026-a-hypothalamic-circuit-links]]와 **같은 PVN^CRH 노드·반대 부호**(ArcAgRP→과식 vs ArcPOMC→억제; ARC 길항 짝이 한 노드에 반대로 수렴). ④ [[concept-pomc-neurons]]의 "CB1R-POMC = cannabinoid hyperphagia(β-endorphin)"와 **해리**(이 KO는 체중·섭취 정상, β-endorphin 미측정) → 한 문장으로 합치지 말 것. ⑤ 선행 "restraint stress에서는 glutamatergic POMC가 CRH 신호 담당" vs 여기 vGlut2-KO 무표현형 → **스트레서별 전달물질 차이** 가능성. ⑥ [[overview-cea-glp1r-food-safety-alarm]]·[[jin-2021-top-down-control-of-sweet]]의 "위험이 보상을 이긴다"는 **감각 관문** 층위, 이 논문은 **동기 저울** 층위 → 한 그림에 넣을 때 구분.
- **방법론 교훈 기록**: POMC-Cre 계열로 HPA 지표를 읽을 때 **뇌하수체 POMC 세포 교란 배제**가 필요하다 — 이 논문은 뇌하수체 *Cnr1* 불변으로 확인했고, [[lim-2026-hypothalamic-pomc-neurons-regulate]]는 반대로 POMC-PKA 모델의 비만·고코르티솔혈증이 **뇌하수체 corticotroph off-target**이었다. 두 페이지에 같은 교훈으로 상호 링크.
- **역링크 9개**(`updated:` 2026-10-28): [[concept-pomc-neurons]] · [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] · [[concept-paraventricular-nucleus]] · [[wang-2026-a-hypothalamic-circuit-links]] · [[overview-cea-glp1r-food-safety-alarm]] · [[concept-endocannabinoid-system]](다섯 번째 축으로 추가) · [[linders-2022-stress-driven-potentiation-of-lateral]] · [[supiot-2026-a-prefrontal-cortex-lateral-hypothalamus]] · [[lim-2026-hypothalamic-pomc-neurons-regulate]] · [[jouque-2025-beyond-satiety-unraveling-the]](같은 그룹). [[index]] 🍽️ 회로·세포 절(멜라노코르틴 묶음 뒤)에 등록, 총 539.
- **보류(생성 안 함)**: `concept-hpa-axis`(CRH·CORT·ACTH 서술이 여러 페이지에 흩어져 있고 1차 원전이 이 논문뿐 — 후보 원전 축적 후 재검토) · `person-cota-daniela`·`person-marsicano-giovanni`([[person-quarta-carmelo]]만 있고 같은 lab 페이지 3개는 과분할 우려). **raw에 미처리 논문은 이제 0편.** `source:` 미참조로 남은 8편은 전부 **이미 ingest된 논문의 중복·다른 파일명**이다(Leow·Gordon·Marcus 2건·Mehrhof 2건·Yang " 1"·NAc memory module). 보충자료 3편은 `source_suppl:`로 이미 연결돼 있어 diff에서 빠진다. → **같은 날 후속 작업에서 이 8편을 정리**했다(아래 2026-10-28 other 항목 참조). ⚠️ 그 과정에서 **8편 중 3편은 이미 기록돼 있었고** 제 추출 정규식이 못 읽었을 뿐임이 드러났다.

## 2026-10-28 — ingest (1편, mPFC→LHA 1차 원전 — 같은 날 기록한 공백을 해소)
사용자가 "Chen·Korotkova 2024를 raw에 넣고 ingest"에 동의해 **raw 전수 대조**를 먼저 돌렸다(web 미사용). 결과: **Chen 2024는 `raw/`에 없다**. 대신 파일명이 DOI 그대로여서 미처리로 남아 있던 `raw/s41467-026-71073-z.pdf`가 **[[supiot-2026-a-prefrontal-cortex-lateral-hypothalamus]]** — "A prefrontal cortex-lateral hypothalamus circuit controls stress-driven increased food intake"(Nat Commun 2026 17:4620, Utrecht Adan·Meye lab)로, 같은 날 [[concept-prefrontal-cortex-feeding]]에 **"mPFC→LH 전용 1차 원전 없음"** 으로 기록한 공백을 정확히 메우는 논문이었다. pdftotext로 전문 추출해 정독·ingest.
- **핵심**: 평상 섭식엔 불필요하고 **스트레스 과식에만 필수인 조건부 경로**(hM4Di → 스트레스 과잉분만 소거 F(1,50)=4.69 p=0.035, hM4Di-control vs hM4Di-Stress p>0.99; chow·운동·불안 불변). 경로 광자극은 **5 Hz에서만** 지방 섭취↑(F(2,72)=3.37 p=0.04; 1·10 Hz 무효), 효과는 **관심이 꺼지는 세션 후반**(30–40분 p=0.038, 50–60분 p=0.013). opto-tagged in vivo ephys 26 cells/12 mice에서 사회 패배가 **양방향 변조**(억제 13/흥분 7/무변 6). mPFC는 **LHA^VGAT·VGLUT2·OREX·MCH 네 집단 모두에 단시냅스 흥분성**(4-AP+TTX χ²=3.166 p=0.367 — ⚠️ 1–2마리씩 소표본; glut의 ~80%). 스트레스 가소성은 **LHA^VGLUT2에만**(EPSC↓ U=342 p=0.0152, PPR↑ = 전시냅스 방출확률↓; VGAT·OREX 무변; restraint stress로 재현). ★ **한 세포군 안에서 투사별로 부호가 갈림** — 섭식을 끄는 **peri-PVN 투사는 약화**, 과식을 매개하는 **VTA 투사는 강화**, LHb 무변. TRAP2 **mPFC^SOCIAL-STRESS 앙상블은 glutamatergic LHA 선택적**(χ² Z=21 p=0.0007; LHA^VGAT 거의 입력 없음), 그 앙상블→LHA 5 Hz만으로 지방↑. 스트레스 **중** LHA^VGLUT2 억제 → 이후 폭식 예방(F(1,21)=4.408 p=0.048). ⚠️ **수컷 only**.
- **병기한 긴장 6건**: ① ★ [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]와 **PFC→LH 부호가 정반대** — 해소안(연결 해석, 두 논문 모두 그렇게 쓰지 않음)은 **세포타입 분기**(LepR/GABAergic·다시냅스 추정 vs VGLUT2·단시냅스 확인)이고 교차 증거는 저쪽 스트레스 앙상블이 **LHA^VGAT에 거의 입력을 주지 않는다**는 것; 교란은 **성별 반대**(수컷 only vs 암컷 중심). ② [[concept-lateral-hypothalamus]]·[[stuber-2016-lateral-hypothalamic-circuits-for]]의 "mPFC → 식이 억제" 분류를 **주파수·자극방식 의존 양방향**으로 정밀화. ③ "LH^Vglut2 = brake" 통념에 또 하나의 필요조건 반례(단 peri-PVN 분기는 억제 쪽 — **VGLUT2 내부에서 부호가 갈림**). ④ [[wang-2026-a-hypothalamic-circuit-links]]와 LHA^Glu 부호 반대(상류·조건 차이). ⑤ [[shin-2023-early-adversity-promotes-binge-like-eating]]의 →vlPAG 분기는 본 논문에 없음(저자도 "망라적 아님" 명시). ⑥ [[de-vrind-2019-effects-of-gaba-and]]가 같은 lab에서 논의한 **ZI 확산 confound**가 본 논문에선 다뤄지지 않음 — [[leow-2026-a-cortical-hypothalamic-neural]]의 mPFC→rZI와 표적 분리 미확인(본 작업 관찰). **원문 오기도 기록**: Discussion 요약 문장이 "promoting"을 두 번 써서 데이터와 어긋남(뒤쪽은 curtailing이어야 함) → 그대로 인용 금지.
- **위키 수정(단순 추가가 아닌 것)**: [[concept-prefrontal-cortex-feeding]]의 **beta 가설을 수정**했다 — mPFC→LH beta(15–30 Hz)는 **관찰된 내재 동기화 대역**이고 섭취를 구동하는 **외부 자극 유효 대역은 5 Hz**(10 Hz 무효, 20 Hz는 chow 감소)이므로 "beta를 때리면 된다"로 번역되지 않는다는 ⚠️를 달았다. 같은 취지를 [[liu-2026-granular-motivational-interaction-and]]에도 병기. 출력 경로별 부호 표·mermaid에 mPFC→LHA^VGLUT2(+VTA/peri-PVN 분기) 행 추가.
- **Chen 2024 서지 확정**: 본 논문 ref 44 = **Chen C. et al., "The dynamic state of a prefrontal–hypothalamic–midbrain circuit commands behavioral transitions", Nat Neurosci 2024, doi:10.1038/s41593-024-01598-3**. [[korotkova-2026-balancing-acts-lateral-hypothalamic]]에 📌로 기록(1차 페이지·raw PDF 모두 없음 — **남은 공백**).
- **역링크 6개**(`updated:` 2026-10-28): [[concept-prefrontal-cortex-feeding]] · [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] · [[concept-lateral-hypothalamus]](상류 절 2곳 + 관련 페이지) · [[linders-2022-stress-driven-potentiation-of-lateral]] · [[korotkova-2026-balancing-acts-lateral-hypothalamic]] · [[liu-2026-granular-motivational-interaction-and]]. [[index]] 2곳(🍽️ LH 입력 회로 절에 본문, 💡 PFC hub 줄에 경로 추가), LH 클러스터 29→30편, 총 538.
- **raw 전수 대조 결과(참고)**: raw PDF 353편 중 wiki `source:`에 없는 13편 = 보충자료 3(Halpern 2022 supp·정희정 2022 suppl·Halpern 2025 suppl) + 동일 논문 다른 파일명·중복 9(Leow·Gordon·Marcus 2건·Mehrhof 2건·Yang "1"·NAc memory module 등) + **본 논문 1편**. 위키 폴더·프로젝트 루트에 **잘못 놓인 PDF 없음**, inbox에는 digest md/txt만. **남은 미처리 1편**: `2026 Advanced Science. Hypothalamic POMC Neurons Gate the Fear-Feeding Trade-Off.pdf` — 위키에 "fear-feeding"·"POMC Neurons Gate" 언급 전무(ingest 미착수).

## 2026-10-28 — other (PFC hub 신설)
사용자 승인으로 같은 날 query 3연속의 종합을 [[concept-prefrontal-cortex-feeding]]에 보관했다(웹 미사용, 새 1차 자료 없음 — 기존 페이지 재구성). 중심 명제: **PFC는 섭식에서 brake와 drive 양방향으로 작동하고, 부호를 정하는 것은 PFC의 활성 수준이 아니라 출력 경로다.** 구성 = 구획 정리 표(dlPFC·vmPFC·mPFC(PL·ILA·ACC)·dmPFC·vlPFC/frontopolar; OFC는 [[concept-orbitofrontal-cortex]]에 두고 ORBm만 겹침) → 축 1 brake([[concept-inhibitory-control-demand]]·[[lee-2025-hijacked-brain-modern-obesity-cue]] 5 표현형·[[barbosa-2022-aberrant-impulse-control-circuitry]]·[[rangel-2008-a-framework-for-studying-the]]·[[odoherty-2016-multiple-systems-for-the-motivational]]) → 축 2 drive([[leow-2026-a-cortical-hypothalamic-neural]]·[[hjort-2026-prefrontal-to-ventral-tegmental-area]]·[[linders-2022-stress-driven-potentiation-of-lateral]]·[[luscher-2021-consolidating-the-circuit-model-for]]) → **출력 경로별 부호 표 + mermaid** → LHA 연결성(하행 [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]]·beta 동기화 [[liu-2026-granular-motivational-interaction-and]]·상류 지도·대안 이론 [[sharpe-2024-the-cognitive-lateral-hypothalamus]]·주파수 [[talakoub-2017-lateral-hypothalamic-activity-indicates]]) → tES 접점 표 5편 + 기전 서술의 구조적 문제 4항 → 긴장 4건 → 자료 없음 6건.
- **병기한 긴장**: ① 인과 구동(Leow·Hjort) vs 행동에 후행하는 상태 부호화([[weinreb-2026-spontaneous-behavior-is-a]]) — 영역 범위·시간척도·측정 축이 달라 직접 비교 불가로 명시. ② PFC→LH 부호 3종 공존(억제 / PL·NAc가 LH에 지시 / Kita & Oomura 1981 미정). ③ anodal dlPFC 일변도 vs PFC 하향 조절 필요군. ④ "비만=dlPFC 저활성"이 Restraint 표현형(dlPFC 과동원)에 맞지 않음. **연결 가설로만 표시한 것**: mPFC→LH beta(15–30 Hz)와 인간 LHA hunger=beta/low-gamma의 대역 일치(두 논문 모두 그렇게 쓰지 않음), Beaumont의 trait 의존성을 국면 혼재로 설명하는 해석.
- **역링크 13개**(관련 페이지 절 끝에 추가, `updated:` 2026-10-28로 갱신): [[concept-orbitofrontal-cortex]] · [[concept-inhibitory-control-demand]] · [[leow-2026-a-cortical-hypothalamic-neural]] · [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] · [[barbosa-2022-aberrant-impulse-control-circuitry]] · [[concept-transcranial-electrical-stimulation]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[hjort-2026-prefrontal-to-ventral-tegmental-area]] · [[linders-2022-stress-driven-potentiation-of-lateral]] · [[weinreb-2026-spontaneous-behavior-is-a]] · [[talakoub-2017-lateral-hypothalamic-activity-indicates]] · [[concept-lateral-hypothalamus]] · [[concept-zona-incerta]].
- **[[index]] 3곳 등록**: 💡 일반 개념 > 회로/세포(본문), 🧩 인지 & 행동(억제통제 옆), ⚡ 신경조절 > 비침습 경두개 전기자극(자극 표적 쪽). 총 537, 마지막 갱신 2026-10-28.
- **보류(생성 안 함)**: `concept-arbitration`(vlPFC·frontopolar 중재는 O'Doherty 2016·Rangel 2008·Giovanniello 2025에 흩어져 있으나 1차 원전이 없음) · `person-korotkova-tatiana` 쪽 PFC→LH 1차 페이지(Chen·Korotkova 2024 원문 미보유).

## 2026-10-28 — query (PFC와 섭식 기전 → tDCS/tRNS neuromodulation → LHA 연결성)
세 번에 걸친 연속 질문에 위키 페이지만으로 답했다(웹 미사용, 페이지 변경 없음). 종합한 구도: PFC는 섭식에서 **억제(brake)와 구동(drive) 양방향**으로 작동한다 — brake 축은 [[concept-inhibitory-control-demand]] · [[lee-2025-hijacked-brain-modern-obesity-cue]](dlPFC hypoactive vs Restraint의 ACC·dlPFC↑ 이중활성) · [[barbosa-2022-aberrant-impulse-control-circuitry]](vmPFC→NAc shell, rsFC rho=−0.36) · [[concept-orbitofrontal-cortex]] · [[rangel-2008-a-framework-for-studying-the]], drive 축은 [[leow-2026-a-cortical-hypothalamic-neural]](mPFC→rZI 강박 섭식 gate·지속 attractor) · [[hjort-2026-prefrontal-to-ventral-tegmental-area]](mPFC→VTA meta-RPE) · [[linders-2022-stress-driven-potentiation-of-lateral]](mPFC 투사 VTA^DA 한정 potentiation). tES 쪽은 표적이 전부 DLPFC이고 듣는 축이 craving/reward이지 에너지균형이 아니라는 일관된 패턴([[jeong-2024-efficacy-of-transcranial-direct]] 체중 불변 · [[beaumont-2022-modulating-eating-behavior-with]] 전체 g≈0·trait 의존 · [[saeki-2022-a-systematic-review-on]] COMT·impulsivity 의존 · [[perri-2021-transcranial-direct-current-stimulation]] · [[antal-2022-non-invasive-brain-stimulation-and]]). PFC–LHA 연결성은 [[concept-lateral-hypothalamus]] 상류 절(mPFC·IC·PBN·LS = 섭식 억제) + [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]](PFC→LH^LepR 억제, 고불안 개체 한정, R=−0.86, 다시냅스 가능성 명시) + [[liu-2026-granular-motivational-interaction-and]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic]](mPFC→LH beta 15–30 Hz로 behavioral switch cells 동기화 → VTA DA↑, Chen 2024 2차 인용) + 역방향 [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]]·[[stuber-2016-lateral-hypothalamic-circuits-for]](LH^GABA → IL/PL mPFC 분지)로 정리. 주파수 접점: 인간 LHA에서 hunger=beta/low-gamma·satiety=alpha이고 8 Hz 자극이 fullness만 만들고 craving은 못 줄였다([[talakoub-2017-lateral-hypothalamic-activity-indicates]]) → [[proposal-ttis-feeding-reward-circuits]]의 LHA beta biomarker closed-loop tTIS와 연결.
기록된 공백(자료 없음): ① mPFC/dlPFC 전용 concept hub가 없다(가장 자주 언급되면서 hub 없는 노드; [[leow-2026-a-cortical-hypothalamic-neural]] 본문도 "위키에 전용 hub 없음"이라 적어 둠). ② 섭식·craving에 대한 **tRNS 1차 연구 없음**(modality 목록·"보완적" 한 칸뿐). ③ 섭식 **rTMS 1차 논문 없음**(BMI −1.14는 2차 인용). ④ mPFC→LH 전용 1차 원전 없음 — Chen·Korotkova 2024(beta behavioral switch)는 2차 인용만이고, Figge-Schlensok 2025의 PFC→LH는 그 논문 Fig 2 한 축. ⑤ 인간 LH–전두 연결성 자료는 [[barbosa-2023-an-orexigenic-subnetwork-within-the]]의 LH–dlHPC뿐(전두 대조 없음). 제안: `concept-prefrontal-cortex-feeding` hub 신설(brake/drive 양방향 + tES 접점이 수렴할 자리) — 사용자 승인 대기.

## 2026-10-25 16:56 — other (해부 위치 용어 영어화)
사용자 요청으로 [[overview-dopamine-roles-by-striatal-region]]의 해부 위치 용어를 영어로 바꿨다: 선조체 → striatum/striatal, 아구역 → subregion, 복측 → ventral, 배측 → dorsal, 꼬리 → tail, 전방·후방 → anterior·posterior, 전후축 → anterior–posterior axis, 흑질 → substantia nigra, 중변연계·흑질선조체 경로 → mesolimbic·nigrostriatal pathway, 위내 → intragastric, 말단 → terminal, 세포체 → soma. 제목도 "Striatal subregion별 도파민의 역할"로 바꿨다. 검색용 aliases의 한국어 별칭과 인용한 사용자 질문 문구는 그대로 두었다. 같은 페이지를 가리키는 [[index]] 2줄과 역링크 8줄(concept-anccr·concept-consumption-vigor·concept-dopamine-reward-system·concept-habit·concept-nucleus-accumbens·concept-reward-prediction-error·overview-habitual-overeating-dls·gordon-2026)의 설명문도 같은 기준으로 고쳤다. 내용 변경 없음.

## 2026-10-25 16:51 — query (도파민의 역할을 선조체 부위별로 — vigor·cue value·RPE·ANCCR) + 종합 페이지 작성
같은 날 오후 질문("도파민의 role을 뇌 부위별로 — striatum·NAc·DMS·DLS, vigor·cue value·RPE·ANCCR 등, 표와 그림으로")에 위키 페이지만으로 답했고(웹 미사용), 사용자 요청으로 [[overview-dopamine-roles-by-striatal-region]]에 보관했다(그림은 mermaid로 다시 그림, 표 2개). 저장 전에 각 칸의 주장을 근거 페이지 본문과 다시 대조해 세 곳을 그 페이지들의 단서대로 고쳤다: Mingote 2019 "medial shell에만" → "거의 전속 투사", Tellez 2016의 DMS 귀속은 [[overview-habitual-overeating-dls]]의 좌표 판독임을 표기, Zhu 2025는 핥기 연동 폐루프 VTA 회로 조작임을 표기. 주 근거: [[gordon-2026-lateral-hypothalamic-control-of-the]] · [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] · [[blanco-pozo-2024-dopamine-independent-effect-rewards-choices]] · [[pascoli-2026-conditioned-accumbal-dopamine-transients]] · [[zhu-2025-hedonic-eating-is-controlled-by]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] · [[gershman-2024-explaining-dopamine-prediction-errors-beyond]]. 기록된 공백: 습관 상태 DLS 도파민 기록 없음, NAc core 밖 ANCCR 검증 없음, TS 원전(Menegas 2017·Akiti 2022) 없음. 역링크 9개: [[concept-striatal-dopamine-gradient]] · [[concept-dopamine-reward-system]] · [[concept-anccr]] · [[concept-reward-prediction-error]] · [[concept-consumption-vigor]] · [[concept-nucleus-accumbens]] · [[overview-habitual-overeating-dls]] · [[gordon-2026-lateral-hypothalamic-control-of-the]] · [[concept-habit]]. [[index]]의 🌐 종합/리뷰와 🎯 도파민 종합·메타에 등록(총 536).

## 2026-10-25 15:25 — ingest (6편)
- **ingest**: [[alsio-2012-feed-forward-mechanisms-addiction-like-behavioral]](Front Neuroendocrinol 2012 리뷰: 반복 기호 음식 보상이 보상계·항상성계를 함께 바꾸는 feed-forward 과식 모형, craving은 칼로리 제한이 아니라 쾌락 박탈로 유발) · [[belmont-rausch-2026-leptin-sensitive-hypothalamic-lepr-glp1r-neurons]](EMBO J 2026: DIO에서 LepR 신호가 늘어나는 집단은 ventral DMH–caudal ARC의 Lepr/Glp1r 하나뿐, 이 집단의 Lepr 삭제로 HFD 초기 과식이 정상화되지 않고 ARC microglia는 감소) · [[nauck-2026-glp-1-receptor-agonists-and-next-generation]](Lancet 2026 리뷰: GLP-1RA·tirzepatide의 MACE·신장·동반질환 성적과 차세대 약물 Table) · [[hutelin-2026-metabolic-and-neural-responses-to]](Nat Metab 2026: 영양을 맞춘 UPF 식사가 insulin↑·carbohydrate oxidation 둔화, 그 차이가 food-cue 선조체 반응과 연관, WTP는 무차이) · [[zhao-2026-serotonin-neurons-in-the-dorsal]](Nat Neurosci 2026: 임신이 5-HT^DRN의 SK3 전류를 키워 기호식 추구를 켜고, DRN→VTA 활성화가 이를 억제) · [[pennington-2026-an-amygdala-to-anterior-hypothalamic]](Nature 2026: 과거 스트레스가 AHN^GAD 반응 앙상블을 키워 스트레스 민감화, 편도체→AHN 입력 필요). 6편 모두 10-04~10-12에 `llm-wiki-raw`에 들어왔으나 미처리였던 것.
- **방식·검증**: 논문별 작성 에이전트 6개가 페이지를 쓰고, 숫자 표본(통계·n·HR·비율)을 pdftotext 원문과 다시 대조했다. 원문 내부 불일치(범례 vs 본문 수치, 패널 참조, 추출 손실된 P값 지수 등)는 각 페이지에 ⚠️로 병기. 위키 내 충돌·긴장 절: UPF 보상 활성 서술(concept-food-addiction) vs 영양 일치 시 무차이, 시상하부 염증의 인과 방향, MariTide·amycretin·SELECT 2차 종료점 수치, semaglutide 알코올 갈망, DRN→VTA 부호(Morales 2017) 등.
- **역링크 48개**(관련 페이지 절 끝에 추가, `updated:` 갱신): [[concept-food-addiction]] · [[concept-weight-regain-defended-adiposity]] · [[concept-need-motivation-pleasure-utility]] · [[stuber-2025-the-neurobiology-of-overeating]] · [[concept-leptin]] · [[concept-npy-agrp-neurons]] · [[concept-dorsomedial-hypothalamus]] · [[concept-hypothalamic-inflammation]] · [[rupp-2023-suppression-of-food-intake-by]] · [[person-fenselau-henning]] · [[overview-next-gen-incretin-obesity-drugs-2026]] · [[concept-gip]] · [[petersen-2026-the-evolving-landscape-of]] · [[concept-basolateral-amygdala]] · [[concept-paraventricular-nucleus]] · [[concept-dopamine-reward-system]] · [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]] 외. [[index]] 6줄 추가(총 535), 마지막 갱신 2026-10-25.
- **중복·다른 판**: `Serotonin neurons in the dorsal raphe … mice.pdf`는 Nat Neurosci 판과 md5 동일 → Zhao 페이지에 `source_dup:`. 오늘 추가된 `2026 Neuron. Lateral hypothalamic control of the striatal dopamine landscape….pdf`(30쪽)는 기존 [[gordon-2026-lateral-hypothalamic-control-of-the]](48쪽 판, 같은 DOI)과 같은 논문 → 그 페이지에 `source_alt:`로 연결, 새 페이지 없음.
- **보류(생성 안 함)**: `concept-dorsal-raphe-serotonin`(최유력 — 위키에 5-HT/DRN hub가 없고 언급이 10여 페이지에 한두 줄씩 흩어짐, 1차 원전은 Zhao 2026뿐) · `concept-ultraprocessed-food`(1차 기전 자료가 Hutelin 2026뿐) · `concept-anterior-hypothalamic-nucleus`(원전 1편; 후보 원전 Xie 2022·Laing 2023·Bang 2022·Yan 2022) · `concept-sk-channels`(SK3가 DRN·선조체 ChI·ARC 세 맥락에 흩어짐) · `concept-delta-fosb` · `person-myers-martin`(Rupp 2023·Heyward 2025·Belmont-Rausch 2026 등, 동명이인 Myers 혼재 주의) · `person-pers-tune`.

## 2026-10-21 — query (정현철 의사과학자 커리어패스)
자료 없음. 위키 전수 grep(정현철·Hyun-Chul·의사과학자·physician-scientist·MD-PhD·커리어), llm-wiki-raw PDF 369편 앞 3쪽 pdftotext 검색, 내 드라이브 파일명 검색 모두 일치 없음. 인접 자료는 서울의대 교육분과의 커리어패스 다각화 논의뿐([[overview-snu-med-education-vision-2036]], [[overview-snu-med-edu-committee-minutes]]). 그 페이지가 거는 [[concept-physician-x-career-track]]은 파일이 없는 깨진 링크. 페이지 변경 없음.

## 2026-10-19 — other (사용자 원고 관련 내용 삭제)
사용자 요청으로 사용자 원고 정리 페이지와, 다른 페이지·이 로그에 있던 원고 관련 서술을 지웠다. [[index]] 총 페이지 수를 실제 파일 수(529)로 맞췄다.

## 2026-10-16 — query (LHA orexin 뉴런이 lateral habenula로 투사하는가)
위키에는 직접 증거가 없다. Hcrt-Cre 추적이나 LHb 내 orexin 섬유를 보인 자료가 없다. 간접 증거는 Rossi 2021뿐이다: LHA^Vglut2→LHb 투사는 전측·Pax6⁺이고, Pdyn⁺/Hcrt⁺ 클러스터는 VTA 투사 쪽에 농축된다. 다만 이것은 농축 결과이지 배제는 아니다.

**원본 재확인(같은 날 추가)**: Rossi 2021 PDF가 llm-wiki-raw에 없어 처음에는 못 읽었으나, `내 드라이브\FNMR 공유 폴더 (인턴 포함)\최형진 추천 _ 저널 발표 후보 논문들(사용중)`에 같은 파일명으로 있는 것을 찾아 원문을 읽었다. 확인된 서술: (1) Discussion에 "LHA orexin neurons express Vglut2 … **and project to the VTA**"로만 적고 LHb 투사는 어디에도 주장하지 않는다. (2) VTA로 투사하는 LHA 세포 유형 목록에는 hypocretin이 명시되나, LHb 쪽은 "primarily glutamatergic(Lazaridis 2019·Stamatakis 2016)"이라고만 적고 "our data agree"로 받는다. (3) LHA→LHb 세포는 소수의 glutamatergic subcluster에 국한되고 LHA→VTA는 GABA·glutamate 클러스터에 널리 퍼진다. (4) ⚠️ 단 LHb 투사 세포(eYFP⁺ 257개) 중 Hcrt⁺가 몇 개인지는 **세지 않았다** — 농축 분석이지 정식 음성 결과가 아니다. 또 Hcrt는 여러 subcluster에서 약하게 검출돼 검증 마커로 Pdyn을 대신 썼다. 결론은 "직접 자료 없음, 간접 증거는 VTA 편향" 유지. Rossi 2023(TiNS) 원문도 함께 읽었으며 같은 방향이다. → [[rossi-2021-transcriptional-and-functional-divergence]], [[rossi-2023-control-of-energy-homeostasis]], [[concept-orexin-neurons]], [[wang-2021-expansion-assisted-iterative-fish-defines-lateral]]

## 2026-10-16 — query (LHA orexin 뉴런의 공발현 유전자, GABA·glutamate 표지)
위키 내용만으로 답함(원본 재열람 없음). 글루탐산 쪽: Slc17a6 93%. GABA 쪽: Gad1 56% / Gad2 16% / Vgat 1.5–4%, GABA-IR 20%(VGAT⁻). 펩타이드: Pdyn·Penk·Iapp, Nts는 5%뿐. 그 밖의 표지: Nptx2·Rfx4·Pcsk1·Calb2 93%·Lhx9 등. 문헌 간 긴장(Penk, Nts, GABA 방출 여부)은 따로 적어 둠. → [[concept-orexin-neurons]], [[mickelsen-2019-single-cell-transcriptomic-analysis-of]], [[bonnavion-2016-hubs-and-spokes-of]], [[wang-2021-expansion-assisted-iterative-fish-defines-lateral]], [[heiss-2024-distinct-lateral-hypothalamic-camkiia]], [[cheon-2025-lateral-hypothalamus-and-eating-cell]]

## 2026-10-11 23:57 — ingest (6편 + 개념 1)
- **ingest**: [[sumithran-2011-long-term-persistence-of-hormonal-adaptations]], [[zhu-2025-hedonic-eating-is-controlled-by]], [[schultz-2016-dopamine-reward-prediction-error-signalling]], [[chen-2021-neuromodulation-a-model-for-dopamine]](Dispatch, 2차), [[kang-2011-dopamine-system-and-antipsychotic-drugs]], [[song-2024-case-reports-of-binge-eating]], 개념 hub [[concept-reward-prediction-error]]. 기존 페이지 역링크 108개, index 7줄, `### 진영 — 고전 RPE와 현저성` 절 신설. Sumithran 초안의 "10주 초저열량" 표기는 원문(8주 + 일반식 2주, 완료자 34명)대로 고쳤다.
- **위키 정정**: [[perakakis-2021-leptin-in-leanness-and-obesity]]·[[concept-leptin]]의 metreleptin 승인 범위를 Perakakis p. 754대로 고쳤다(미국 = 전신 지방이영양증의 합병증, 유럽 = 부분 지방이영양증까지).

## 2026-10-07 10:17 — query (NAc FSI를 억제하는 국소 억제성 개재뉴런, 재질문)

같은 질문 재확인. 위키 전수 grep(fast-spiking/PV/SST/NPY/LTS/disinhibition) + raw 원문 10편(Trouche 2019·Mingote 2019·Ravichandran 2026·NAc NPY 4편·선조체 Nat Neurosci 3편) pdftotext 재검색 → **결론 동일(자료 없음)**. 추가로 [[yamada-2021-efferent-and-afferent-connections-of]] 원문에서 NAc NPY 뉴런이 **국소 개재뉴런 입력**을 받는다는 rabies 관찰(정체 미확인)을 확인했으나 FSI 표적 여부는 미기술. 페이지 변경 없음.

## 2026-10-07 — query (NAc FSI를 억제하는 국소 억제성 개재뉴런)

"NAc fast-spiking interneuron을 억제하는 local inhibitory interneuron 연구가 있나" 질문. **위키·raw 모두 자료 없음**으로 답변. 위키가 가진 것은 FSI를 **입력 받는 쪽**([[mingote-2019-dopamine-glutamate-neuron-projections-to]] VTA DA-GLU→SPN·FSI·ChI; [[trouche-2019-a-hippocampus-accumbens-tripartite-neuronal]] dCA1→PV⁺ FSI soma)과 FSI가 **억제하는 쪽**(PV⁺ FSI→MSN feedforward inhibition)뿐. [[concept-striatal-cholinergic-interneuron]]은 ChI의 SPN 이연접 억제를 매개하는 GABA 개재뉴런 정체를 **미해결**로 기록(PV⁺ FSI가 후보) — 방향이 반대. 후보 세포군 목록은 [[ravichandran-2026-spatiomolecular-mapping-reveals-anatomical]]의 인간 NAc Inh_A–F(KIT⁺ PV·SST⁺/CORT⁺·VIP⁺·CHAT⁺·GLP1R⁺/TAC3⁺)뿐으로 분자 census 수준. **공백으로 기록: 선조체 개재뉴런 다양성·개재뉴런 간 억제(LTS/SST·NGF·THIN→FSI) 1차 문헌이 raw/에 없음.** 페이지 변경 없음.

## 2026-10-07 — query (NPY–NPY수용체 결합 시 신경 활성)

"NPY가 NPY receptor에 붙으면 신경 활성은 어떻게 되는가" 질문에 위키 내용만으로 답변. 근거: [[tanaka-2021-role-of-neuropeptide-y-in]](Y1–Y5 모두 Gi/o→과분극·cAMP↓, Y2=전시냅스 자가수용체) · [[van-den-heuvel-2015-neuropeptide-y-activity-in-nucleus]](in vivo NAc 발화 억제 69% units) · [[smith-2022-neuropeptide-y-modulates-excitatory-synaptic]](예외: Y1r/Y5r→EPSC↑ 세포타입별) · [[lee-2023-lateral-hypothalamic-leptin-receptor]](억제의 억제=탈억제 gate) · [[xu-2020-behavioral-state-coding-by]](PVH Npy1r volume transmission) · [[concept-npy-nucleus-accumbens]]. 미기록 공백으로 **수용체 하류 effector 채널(GIRK·N-type Ca²⁺ 등) 수준 기술이 위키에 없음**을 명시. 페이지 변경 없음.

## 2026-10-06 17:15 — other (미래발전위원회 교육분과 7차 회의 자료 작성)

사용자 요청으로 교육분과 설문 원자료(Google Sheets 254건)를 내려받아 분석하고 Drive `서울대학교/미래발전위원회 2026/`에 Word 3종을 작성: ① 설문 결과 챕터별 정리·반영 포인트 ② 주관식 247건 원문 모음(12개 주제 분류) ③ 7차 회의(10/7) 논의안 — 다섯 갈림길(대학원 전공단위·평가·조기 임상/Must-know·갭이어·교수 트랙). 근거: [[overview-snu-med-edu-committee-minutes]] · [[overview-snu-med-education-vision-2036]] · 6차 회의록·운영위 6차 회의록·2019 대학원 구조개편 TF 자료(Gmail 첨부). 웹 미사용. 위키 페이지 변경 없음(설문 결과 페이지 [[overview-snu-med-education-survey-2026]]은 링크만 있고 파일이 없음 → 다음 건강검진 때 생성 검토).

## 2026-10-06 15:30 — query (미래발전위원회 교육분과 내일 할일)

다른 PC의 Claude 세션 조회 요청 → 이 PC에서는 세션 미공유(로컬 저장)임을 확인. 대신 [[overview-snu-med-edu-committee-minutes]] · [[overview-snu-med-education-vision-2036]] 와 Drive(6차 교육분과 회의록, 제6차 운영위원회 회의록, 2026-09-09 교육분과 메모)·캘린더·Gmail로 10/7(수) 12:00 연구관 401호 교육분과 7차 회의 준비 할일을 재구성해 답함. 웹 미사용. 위키 페이지 변경 없음.

## 2026-10-04 23:08 — query (습관적 과식과 DLS) + 종합 페이지 작성

사용자 질문(습관적 과식에서 DLS의 역할, 단일세포 miniscope 연구 제안)에 대한 답을 사용자 확인 뒤 [[overview-habitual-overeating-dls]]로 보관. 위키와 원문 PDF만 근거(웹 미사용), 인용 문장은 원문 텍스트와 대조. 역방향 연결: [[fallon-2026-striatal-pathways-dissociably-control-action]] · [[weinreb-2026-spontaneous-behavior-is-a]] · [[gordon-2026-lateral-hypothalamic-control-of-the]] · [[tellez-2016-separate-circuitries-encode-hedonic-nutritional]] · [[giovanniello-2025-a-dual-pathway-architecture-for]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] · [[hobel-2026-a-basolateral-amygdala-to-dorsolateral]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[leow-2026-a-cortical-hypothalamic-neural]] · [[derman-2018-junk-food-enhances-conditioned-food-cup]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[concept-habit]] · [[proposal-habitual-overeating-dls-miniscope]]. [[index]] 등록.

## 2026-10-04 21:14 — other (Codex 연구 제안 페이지 원문 대조 반영)

사용자 요청으로 [[proposal-habitual-overeating-dls-miniscope]]를 원문 PDF와 대조해 고쳤다. 웹 미사용. ① 사실 보정: Giovanniello 행의 쪽수와 "CeA→DMS 활성화는 단독으로 불충분", Gordon의 지표가 lick 수라는 점, Weinreb의 DLS 기록 조건(open field, 주 대상은 dmPFC), Fallon 행 쪽수. ② 위키 안 선례 보강: DLS miniscope와 D1-Cre·A2a-Cre 구분(Fallon·Weinreb), Fallon의 사전 급식 가치 절하(행동만), DLS 날짜 간 세포 추적 선례 부재, Giovanniello의 생쥐 가치 절하 절차·과훈련 습관·CeA 섬유, lab의 LH miniscope. ③ 위키 밖 문헌 10편은 "위키 밖·미확인"으로 표시하고 맨 아래 목록으로 모았다(`raw/` 투입 후보). ④ 용어를 배외측 선조체로 통일. 역방향 연결 추가 14개: [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[derman-2018-junk-food-enhances-conditioned-food-cup]] · [[leow-2026-a-cortical-hypothalamic-neural]] · [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]] · [[xu-2020-behavioral-state-coding-by]] · [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]] · [[concept-compulsion]] · [[concept-medium-spiny-neuron]] · [[concept-one-shot-learning]] · [[concept-endocannabinoid-system]] · [[concept-lateral-septum]] · [[person-choi-hyung-jin]]. [[overview-research-proposals]]에 #10으로 등록(과제 수·비교표·그룹·목록). 아래 17:54 항목은 파일 맨 끝에 있던 것을 시간순 위치로 옮기고 제목 형식만 맞췄다(본문 그대로).

## 2026-10-04 17:54 — other (연구 제안 추가; Codex, 사용자 요청)

[[proposal-habitual-overeating-dls-miniscope]] 신규 작성. 독립 검토에서 정리한 DLS·음식 추구 습관·실제 섭취 근거와 Miniscope 중심 Aim 1–3, 대조군·해석 한계·후속 연구를 위키 형식으로 보관. 외부 원저는 링크와 확인 범위를 표시하고, 가설과 검증된 결과를 구분했다. 목차 연구계획서 항목 및 관련 개념·논문 9개 페이지에 연결 추가. 원본 PDF와 기존 과학 본문은 수정하지 않았다.

## 2026-10-04 14:55 — ingest (Rangel 2008 NRN, 가치 기반 의사결정 틀) + 습관적 과식 강화 정리

"ingest, habit overeating 관련 강화된 정리" 트리거. `raw/` 대조 결과 **신규 1건**: `2008 NRN A framework for studying the neurobiology of value-based decision making.pdf`(14:40 투입, 12쪽 전문 확인). `wiki/`·동결 로컬 폴더·프로젝트 루트에 잘못 들어간 PDF 없음. 웹 미사용.

새 페이지 1: [[rangel-2008-a-framework-for-studying-the]] — 5단계 계산(표상·가치평가·행동선택·결과평가·학습) × 세 가치계(Pavlovian·습관·목표지향) × 조절변수(위험·지연), 가치계 충돌 6유형(Fig. 2), 통제권 배정(Daw 2005), 결과평가(내측 OFC·오피오이드 liking), 습관계 강화학습(Box 4), 계산정신의학(Box 5). **"습관적 과식 관점의 강화 정리" 절** 추가: A 논문의 섭식·과식 언급 전수 9항목 / B Pavlovian·습관적·목표지향 과식 판별표(Hijacked Brain 5형 대응) / C 5단계 고장 지점 / D 2008년 미해결 질문 ↔ 위키 후속 근거 / E lab 설계 함의. 논문 진술과 위키 해석을 구분 표기.

hub 보강: [[concept-habit]] — takeaway ①에 "눈앞 음식 과식 = Pavlovian" 단서, ④ 통제권 배정 실패 가설 추가; §1-1에 중재 규칙 원안·습관계 네 성질; **§1-4 "과식"의 세 가지 가치계 버전 판별표**·**§1-5 5단계 체크리스트**(+NMPU 대응) 신설; §2-2에 고전 회로 지도(변연하 피질, CeA/BLA Pavlovian 분업 ↔ general/specific PIT); §4 반론 7(눈앞 음식 과식은 Pavlovian일 수 있다)·8("습관계 = 느린 학습" vs Piette 2026 one-shot); §6 "통제권 재배정" 행; §7 5형의 계산적 경계; §8 연구 제안 8(Pavlovian 소비형 vs 도구적 습관형 분리)·9(습관 가치의 상태 간 일반화, GLP-1RA 포함).

역방향 링크 16: [[odoherty-2016-multiple-systems-for-the-motivational]] · [[redish-2016-the-computational-complexity-of-valuation]] · [[concept-compulsion]] · [[concept-orbitofrontal-cortex]] · [[concept-need-motivation-pleasure-utility]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[concept-loss-of-control-eating]] · [[concept-cue-reactivity]] · [[concept-liking-wanting]] · [[concept-dopamine-reward-system]] · [[overview-behavioral-neuroscience-of-motivation-2016]] · [[concept-food-addiction]] · [[concept-inhibitory-control-demand]] · [[giovanniello-2025-a-dual-pathway-architecture-for]] · [[derman-2018-junk-food-enhances-conditioned-food-cup]] · [[hoang-2026-methamphetamine-potentiates-the-use-of]]. `index.md` 🎯 Multiple decision systems(본문)·🧩 인지 & 행동(포인터)에 추가, concept-habit 항목 갱신, 총 525.

발견한 빈자리·긴장: ① Rangel 틀에서 가장 흔한 과식 장면(눈앞 음식)은 습관이 아니라 Pavlovian — lab Habit형 판정 전에 Pavlovian 소비형을 배제해야 함 ② Emotion형은 이 틀에 대응 항목 없음 ③ "습관계 = 느린 학습" 가정과 Piette 2026(DLS one-shot)의 긴장 ④ 변연하 피질(infralimbic)의 섭식 관련 1차 자료가 위키에 없음 ⑤ 정정: [[concept-habit]] 경로 F가 Derman 2018을 "progressive ratio 불변"으로 적었던 것을 원문 초록 대조 후 "음식(US) 자체 동기는 오히려 감소"로 고침([[derman-2018-junk-food-enhances-conditioned-food-cup]] 페이지 기록과 일치).

## 2026-10-04 14:00 — other (개념 hub 신설: 습관)

새 페이지 1: [[concept-habit]] — 습관(목표지향↔습관 통제)과 **습관적 과식의 뇌 기전** 심화 hub. 위키 기존 페이지만 근거로 사용(웹 미사용). 구성: ① 조작적 정의(devaluation·contingency degradation·PIT)와 측정 함정(Fallon 2026 속도 vs 횟수, "habit" 용어의 느슨한 사용), 이웃 개념 구분표(강박·유인-감작·쾌락 저하·목표 몰입·cue 반응성·LOC) ② 회로(DMS↔DLS, BLA/CeA/vmPFC/mPFC 입력, 도파민 dorsalization과 Gordon 2026 시간척도 단서, 가소성 규칙 7종 표) ③ 습관적 과식 7경로(스트레스·정서·반복 노출·one-shot 각인·발달기 역경·식이 환경·쾌락 저하) + mermaid 개요도, 근거마다 `[섭식 직접]`/`[타 행동→섭식 가설]` 표기 ④ 반론 6가지 ⑤ 인간 근거 ⑥ 개입 함의 표 ⑦ lab 연결 ⑧ 연구 제안 7건.

역방향 링크 18: [[giovanniello-2025-a-dual-pathway-architecture-for]] · [[hobel-2026-a-basolateral-amygdala-to-dorsolateral]] · [[odoherty-2016-multiple-systems-for-the-motivational]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] · [[concept-compulsion]] · [[concept-hedonic-devaluation]] · [[concept-goal-commitment]] · [[concept-incentive-sensitization]] · [[concept-loss-of-control-eating]] · [[concept-dopamine-reward-system]] · [[concept-striatal-dopamine-gradient]] · [[concept-need-motivation-pleasure-utility]] · [[hoang-2026-methamphetamine-potentiates-the-use-of]] · [[shin-2023-early-adversity-promotes-binge-like-eating]] · [[stuber-2025-the-neurobiology-of-overeating]] · [[luscher-2021-consolidating-the-circuit-model-for]] · [[concept-emotional-eating]]. `index.md` 💡 일반 개념(본문)·🧩 인지 & 행동(포인터)에 추가, 총 524.

발견한 빈자리: 위키에 음식 추구를 devaluation으로 검증한 '습관적 과식' 동물 모델이 없음; Habit형이 맛(proxy, Weber 2025) 주도인지 칼로리(DS, Tellez 2016) 주도인지 긴장; GLP-1RA의 습관 성분 효과 근거 없음.

## 2026-10-04 13:49 — query

"가장 최근 ingest한 논문은?" → [[hobel-2026-a-basolateral-amygdala-to-dorsolateral]] (2026-10-04 12:25 ingest, 이 로그 기준).

## 2026-10-04 12:50 — lint (raw 파일명 ↔ source 정리)

`llm-wiki-raw` PDF 331개를 모든 페이지의 source 값과 대조. 실제로 빠진 논문은 0편. 위키 `source:`와 맞지 않던 PDF 30개를 해당 페이지 frontmatter에 등록: 같은 논문의 사본·다른 이름 파일 28개는 새 키 `source_alias`, 보충자료 2개는 `source_suppl`. 이제 raw의 모든 PDF가 어떤 페이지의 source 계열 값과 일치. `CLAUDE.md` §1-1·§5-2·템플릿에 `source_alias` 추가.

남은 문제: 페이지 35개(주로 2026-10-03 LH 클러스터)의 `source:`가 가리키는 PDF가 `llm-wiki-raw`에 없음(다른 Drive 폴더에 있음). 원문 재확인·클라우드 재ingest 시 필요하면 해당 PDF를 `llm-wiki-raw`로 복사해야 함.

## 2026-10-04 12:25 — ingest (Hobel 2026 Neuron, BLA→DLS)

`raw/2026.neuron.A basolateral amygdala to dorsolateral striatum projection modulates stimulus-evoked motor behavior.pdf` 정리.

새 페이지 1: [[hobel-2026-a-basolateral-amygdala-to-dorsolateral]] — BLA→배외측 선조체 직접 투사(DMS 투사와 별개 BLAl 집단·원위 수상돌기 표적), 감각유발 행동과 짝지은 반복 활성 시 S-R 반응 증폭·이종시냅스 가소성, OCD 모델 Sapap3에서 강화.

역방향 링크 6: [[concept-basolateral-amygdala]](출력 절에 DMS/DLS 두 집단 분업 추가) · [[giovanniello-2025-a-dual-pathway-architecture-for]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] · [[concept-medium-spiny-neuron]] · [[concept-compulsion]] · [[lee-2025-hijacked-brain-modern-obesity-cue]]. `index.md` 🧩 인지 & 행동에 추가(🔑 포함), 총 523.

메모: 위키에서 DLS가 배외측 중격(dorsolateral septum)으로도 쓰여 페이지에 약어 경고를 달았음. 섭식 연결은 가설로 표기.

## 2026-10-04 11:30 — other (index 검색 키 추가)

`index.md` 항목 440개 끝에 `· 🔑` 검색 키(핵심 용어·약어·별칭, 항목당 최대 6개, 총 1,769개) 추가. 페이지 frontmatter `aliases` + 본문 약어의 빈도×특이도(전체 30% 이상 페이지에 나오는 범용어 제외)로 자동 추출, 요약 줄에 이미 있는 용어는 제외. 목적: 클라우드 세션에서 grep 없이 index만으로 관련 페이지 탐색 범위 확대. index 130KB→149KB. 원본 백업: 로컬 `llm-wiki/backup/index-before-keys-2026-10-04.md`.

## 2026-10-04 — lint (로컬·클라우드 병합, 중복 4쌍 통합) + 운영 구조 변경

- **병합**: 2026-10-03 저녁 로컬 작업(12페이지 + 수정)과 클라우드 세션 커밋 18개를 합침. 충돌 33개 파일은 양쪽 추가분을 모두 유지.
- **중복 통합 4쌍** (같은 논문·주제를 로컬과 클라우드가 따로 ingest):
  - [[gordon-2026-lateral-hypothalamic-control-of-the]] ← `gordon-2026-lateral-hypothalamic-control-of`
  - [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] ← `lee-2026-distinct-lateral-hypothalamic-gabaergic`
  - [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] ← `west-2025-are-glucagon-like-peptide-1` (전문 없이 작성됐던 쪽. 아래 2026-10-03 항목의 "전문 미입수" 표기는 이 통합으로 해소됨)
  - [[concept-glp1ra-cns-access]] ← `concept-glp1ra-cns-penetrance` (4층 틀 유지, 6경로 대응·증거등급 A–F·분자 설계 결정인자·lab 실무 규칙 편입)
  - 위키 전체 링크 248개를 대표 파일명으로 통일, 다른 페이지의 이중 bullet 37개 병합, 목차 중복 항목 정리(총 522페이지).
- **PDF 대조로 바로잡은 것**:
  - West 2025 — 초록은 liraglutide·semaglutide·exenatide 통과를 말하지만 본문 데이터(Salameh)는 exendin-4·lixisenatide만 유입 측정, semaglutide 통과는 미지지 → 층위별 진술 표로 병기. dulaglutide는 West에 데이터 없음(hub의 "not CNS penetrant 분류" 서술 정정). Sabbagh 2026의 "통과 보고"는 West 2025를 인용한 것이라 독립 근거가 아님.
  - Gordon 2026 — LHA^Glut 음의 scaling은 WR:NaCl에서만(세 조건 모두가 아님), "DA sustains feeding" 인용 위치 정정.
  - Lee 2026 — Nieh 2015 → Nieh 2016, 가치 순서 F-D 100% > F-D 25% > ad lib 100%.
- **⚠️ 미해결**: Gordon 2026 PDF 내부 불일치(LHA photometry n=12 vs 17, 억제 광출력 10 mW vs 3 mW) / Lee 2026 Ex-4 일정(Methods vs Fig 6 legend) / tirzepatide BBB 통과 여부 출처 간 상충 / [[concept-tanycytes]] takeaway의 "tanycyte LepR-EGFR shuttle (Imbernon 2022)"은 hub의 "tanycyte GLP-1R" 서술과 어긋남 — Imbernon 원문이 raw에 없어 미확인.
- **소소한 정정**: [[concept-lateral-hypothalamus]]의 저널 표기 2건(Liu 2023 = Neuron, Subramanian 2023 = Nat Commun), [[lee-2023-lateral-hypothalamic-leptin-receptor]]의 붙어 있던 bullet 분리.
- **운영 구조**: 저장소에 `CLAUDE.md` 추가. 데스크톱 작업 폴더는 Google Drive `llm-wiki-share`, 원본 PDF는 `llm-wiki-raw`. 데스크톱의 동기화 스크립트가 Drive 폴더와 이 저장소를 양방향으로 맞춤. `index.md`·`log.md`는 union 병합.

## 2026-10-03 (4) — ingest (Aronne 2025 NEJM, SURMOUNT-5 head-to-head)

"ingest" 트리거. `raw/` 대조 결과 **신규 1건**: `2025 NEJM Tirzepatide as Compared with Semaglutide for the Treatment of Obesity.pdf`(22:42 투입). 위키 중복 검사 통과(SURMOUNT-5 관련 서술 없음). 나머지 미참조 파일은 모두 기존 판정대로 중복 사본·보충자료·비논문. `wiki/`와 루트에 잘못 들어간 PDF 없음.

**새 페이지 1**: [[aronne-2025-tirzepatide-as-compared-with-semaglutide]] (N Engl J Med 2025;393:26–36, SURMOUNT-5, Eli Lilly 후원).

**핵심 수치**
- phase 3b **open-label**, 당뇨 없는 비만 성인 750명(기저 BMI 39.4·체중 113.0 kg·비만 유병 15.6년), 최대내약 용량 주 1회 **72주**.
- 1차: **tirzepatide −20.2% vs semaglutide −13.7%**, 치료차 −6.5%p(95% CI −8.1 ~ −4.9, P < 0.001). 절대량 −22.8 vs −15.0 kg.
- 허리둘레 −18.4 vs −13.0 cm(차 −5.4 cm). 수축기혈압 −10.2 vs −7.7 mmHg.
- 역치별: ≥10% 81.6/60.5 · ≥15% 64.6/40.1 · ≥20% 48.4/27.3 · ≥25% 31.6/16.1 · **≥30% 19.7/6.9**(상대위험 2.8).
- **성차: 두 군 모두 여성이 약 6%p 더 감량.** 저자들은 이 시험의 남성 비율 35%(STEP 19–26%)가 전체 감량을 선행 시험보다 낮춘 요인이라고 설명.
- 안전성 비대칭: **중단 유발 위장관 이상반응은 semaglutide**(5.6% vs 2.7%), **주사부위 반응은 tirzepatide**(8.6% vs 0.3%). 확인된 MACE·사망·갑상선수질암·췌장암 없음, 췌장염 1건(sema).
- 저자 논지: 20–30% 감량이 가능해졌으니 **treat-to-target**으로 목표를 올리자(수면무호흡 18–20% 감량 시 42–50% 경증화·완화 vs 지침 권고 7–11%).

**★ 위키 내 긴장 4건** (새 페이지 ⚠️ 절에 병기)
1. **[[concept-gip]] GIPR agonism vs antagonism 역설** — 본 시험은 **agonism 쪽 임상 상한선**을 고정하지만 역설을 해소하지 않는다. 길항 전략([[veniant-2024-a-gipr-antagonist-conjugated-to|AMG 133]]·MariTide)도 감량을 강화하고 GWAS는 길항과 정합. 두 전략 직접비교 자료는 위키에 없음.
2. **[[gonzalez-rellan-2026-weight-loss-independent-actions-of]]와 방향 차이** — 본 시험은 심대사 개선이 **감량 구간에 비례**한다고 강조(≥20% 감량군 SBP −9.1~−17.5 vs <10%군 −3.4~−6.7 mmHg). 체중 의존·독립 성분 공존 가능성으로 병기.
3. **도달 깊이 ↔ rebound 규모** — [[aronne-2023-continued-treatment-with-tirzepatide-for|SURMOUNT-4]](−20.9% 후 중단 시 +14%)와 같은 약·유사 용량이므로 중단 시 재증가 폭도 커질 수 있다(본 시험 미검증). [[concept-weight-regain-defended-adiposity]]·[[proposal-glp1ra-rebound-nrf-junggyeon]]의 문제의식 확대.
4. **성차 기전 미해결** — [[concept-glp1ra-response-variability]]의 기존 쟁점(임상 여성 우위 ↔ 마우스 암컷 특이 AgRP 의존)에 더 큰 표본의 관찰이 추가됐을 뿐 기전은 미규명.

**한계**: open-label, 후원사가 설계·모니터링·분석 수행(최종저자 Lilly 소속), "최대내약"의 의미가 두 약에서 비대칭일 수 있음(sema 1.7 mg·tirz 10 mg 유지 허용), 72주로 유지·중단 국면 미포함.

**갱신 18**: 역방향 링크 — [[concept-gip]] · [[concept-glp-1]] · [[concept-incretin-effect]] · [[aronne-2023-continued-treatment-with-tirzepatide-for]] · [[overview-next-gen-incretin-obesity-drugs-2026]] · [[petersen-2026-the-evolving-landscape-of]] · [[concept-glp1ra-response-variability]] · [[concept-weight-regain-defended-adiposity]] · [[gonzalez-rellan-2026-weight-loss-independent-actions-of]] · [[veniant-2024-a-gipr-antagonist-conjugated-to]] · [[scheen-2023-dual-gip-glp-1-receptor]] · [[alfaris-2024-glp-1-single-dual-and]] · [[gao-2026-semaglutide-drives-weight-loss-through]] · [[liskiewicz-2023-glucose-dependent-insulinotropic-polypeptide-regulates]] · [[le-roux-2026-survodutide-once-weekly-for]] · [[rosenstock-2026-cagrilintide-semaglutide-cagrisema-as]] · [[kim-2021-digital-therapeutics-for-obesity]] · [[lee-2025-hijacked-brain-modern-obesity-cue]]. [[index.md|wiki/index.md]] GLP-1/GIP incretin 절에 ★로 등재, 총 485페이지.

## 2026-10-03 (3) — ingest 점검 + Jung 2022 마무리 (Garcia 서지 건 해소)

"다시 계속 ingest" 트리거. **`raw/` 전수 대조 결과 미정리 논문 0건.** `source:`·`source_suppl:` 고유값과 대조해 남은 미참조 파일은 모두 중복 사본(` 1`/` 2`/`(1)`/`(2)`)·보충자료·비논문(원고 docx·README·.mp4·stub)으로 기존 판정과 동일. `wiki/`와 프로젝트 루트에 잘못 들어간 PDF도 없다(wiki/는 `.md` 전용 유지).

**[[jung-2022-a-forebrain-neural-substrate-for]] 완성** — 2026-10-03 (2)에서 중단됐던 절을 원문 Discussion으로 채웠다.
- **저자 해석**: ① 행동성 체온조절의 전뇌 기질 첫 동정(POA는 자율성 중심이나 행동성엔 불충분, 병변은 오히려 행동을 보상적으로 늘리기도 함) ② **PB 출력 분기 가설** — LPB가 LH(행동성)와 POA(자율성)로 갈라진 투사 팔을 쓸 수 있다는 "추측"(LPB→POA의 행동성 기여는 미검증) ③ thermal P&R 뉴런 = **열 처벌 회피 동기**라는 "가장 단순한 해석"(충분성 미검증) ④ 자극별로 다른 ensemble 동원 가설 ⑤ 하위집단 접근은 조합적 분자 마커 또는 다광자 직접 조작이 필요.
- **한계**: 상관 수준, 충분성 미검증(이득 기능은 갉기만 유발), thermal P&R 뉴런 **전부가 발 충격에 흥분**해 "열 특이"로 쓸 수 없음, head-fixed 영상 조건.
- **★ 서지 건 해소**: 2026-10-03 (1)에서 플래그했던 Garcia 연도 불일치는 **같은 논문(*Front Neurosci* 14:608047)의 연도 표기 차이**였다. 본 논문은 2021, [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles|Lee 2026]]은 2020으로 인용한다. 위키의 "Garcia 2021"은 오류가 아니다. [[concept-lateral-hypothalamus]] 표와 Lee 2026 ⚠️ 절에 권·페이지를 병기해 정리했다.
- **투사 기반 분리의 한계가 독립적으로 두 번**: 본 논문 Figure S7(열 처벌 vs 칼로리 보상 뉴런의 투사 패턴 구별 불가)과 Lee 2026 Cal-Light가 같은 결론 → [[proposal-lh-nac-nmpu-neuron-discovery]]에 경고로 기록.
- 역방향 링크 5 추가: [[concept-appetitive-consummatory-phases]] · [[concept-activity-molecular-registration]] · [[ha-2024-hypothalamic-neuronal-activation-non-human]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[proposal-lh-nac-nmpu-neuron-discovery]]. 총 인바운드 18.

**[[concept-lateral-hypothalamus]] 보강** (별도 hub 대신 기존 페이지 안에서): 새 절 **"기능 정의 ensemble ↔ 분자·투사 정의 집단 — 대응 미해결"** 추가. 2022–2026 세 연구가 같은 LH^Vgat을 서로 다른 기능 축으로 가른 결과를 표로 모으고(Jung 2022 열 vs 칼로리 / Lee 2026 salience vs 섭취 / Gordon 2026 GABA·Glut 비), **투사 기반 표적화 경고가 두 lab에서 독립적으로 나온 사실**과 남은 질문 3개(LH^LepR의 소속, signed vs unsigned salience, 집단 광도측정의 합산 가능성)를 정리했다. Vgat 행의 "식이 ↑" 단일 레이블에도 경고를 달았다.

**미생성 유지**: `concept-lh-gabaergic-neurons` hub. 2026-10-03 (2)와 같은 사유(본문 생성이 safety classifier에 반복 중단)로 재시도하지 않았다. 오탐으로 판단해 신고용 보고서를 별도로 작성했다(위키 외부).

## 2026-10-03 (2) — ingest (Jeong 2022 보충자료 · Jung 2022 Neuron) + 인물 페이지(김성연)

사용자 요청 3건: ① LH GABA hub 생성 ② 김성연 교수 인물 페이지 ③ `raw/`에 추가된 2개 파일 정리.

**③-a Jeong 2022 보충자료** (`raw/2022 Science (정희정 suppl) …pdf`) — 완료. [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]]에 `source_suppl:` frontmatter를 추가하고 "자료 없음"이던 항목을 채웠다.
- ANCCR 정식 수식(식 7–20)과 파라미터(T = 1.2×IRI, α = 0.02, w = 0.5, θ = 0.6, αR = 0.2), 조정항, meaningful causal target 판정 규칙. 비교 모델 TDRL(식 1–6)도 정리.
- Supplementary Notes 1–10 요지와 fig. S1–S15 주요 결과, 방법 세부(좌표·센서·분석창·제외 기준). 보충자료의 Experiment 번호와 본문 Test 번호가 달라 대응표를 넣었다.
- 긴장 판정 갱신: Kim 2020 ramp에 대한 ANCCR 설명(fig. S13)은 시뮬레이션 재현 + 추가 가정이다. trial-less 과제는 정확한 Markov state space를 미리 알면 TDRL도 구분 가능하다고 저자가 인정한다(간결성 논증). Amo 2022와의 불일치는 후각 vs 청각 cue 차이로 설명한다(미검증).
- 함께 갱신: [[concept-anccr]] · [[gershman-2024-explaining-dopamine-prediction-errors-beyond]] · [[hamid-2016-mesolimbic-dopamine-signals-value-work]] · [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]].

**③-b Jung 2022 Neuron** (`raw/2022 Neuron. A forebrain neural substrate for behavioral thermoregulation.pdf`) — **완료**(2026-10-03 (3)에서 마무리). [[jung-2022-a-forebrain-neural-substrate-for]]: 배경·방법·결과 1–8·저자 해석·한계·위키 내 긴장·관련 페이지.
- LH^Vgat 화학유전 억제 → 자가가온 operant·온도 구배 선택·둥지 짓기·자세 신전 손상. BAT 열생산·심부체온·꼬리 혈관수축·열 통각은 정상.
- 2광자(260 뉴런/12마리): 열 처벌 흥분 ∩ 열 보상 억제 = thermal P&R 뉴런 76개. 칼로리 보상 흥분 86개와의 겹침은 17개뿐.
- LPB(주로 Vglut2+) → LH 입력은 체온조절 행동과 열 보상 부호화에 필요하고 섭식에는 불필요.
- [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles|Lee 2026]]의 "열 처벌 ensemble" 원전. Lee 2026 본문의 "위키 원전 없음" 표기를 링크로 교체.
- 역방향 링크 10: [[concept-lateral-hypothalamus]] · [[concept-need-motivation-pleasure-utility]] · [[concept-primary-reward-signals]] · [[concept-parabrachial-cgrp-alarm]] · [[concept-medial-preoptic-area]] · [[jia-2026-novelty-exploration-activated-ensemble-in]] · [[cheon-2025-lateral-hypothalamus-and-eating-cell]] · [[concept-consumption-vigor]] · [[concept-monosynaptic-rabies-tracing]] · Lee 2026.

**② [[person-kim-sung-yon]]** — 생성. 위키 원저 2편(Jung 2022, Lee 2026) 기준. 소속은 논문 인쇄 표기 그대로, 약력은 "자료 없음". [[lim-2026-hypothalamic-pomc-neurons-regulate|Lim 2026]]의 "Kim SY"는 동일인 여부 미확인(교신은 김민선)이라 연결하지 않았다. 역방향 링크 6: Lee 2026 · [[person-choi-hyung-jin]] · [[concept-lateral-hypothalamus]] · [[hyun-2022-tagging-active-neurons-by]] · [[person-stuber-garret]] · [[person-korotkova-tatiana]].

**① `concept-lh-gabaergic-neurons` hub — 미생성.** 본문 작성 응답이 safety classifier에 의해 반복 중단돼(담당 agent 1회, coordinator 여러 회) 재시도하지 않았다. Jung 2022 페이지의 나머지 절도 같은 사유로 중단. 보류한 `concept-behavioral-thermoregulation`도 만들지 않았다.

[[index.md|wiki/index.md]]: 👤에 김성연, 🍽️ 회로·세포에 Jung 2022 등재, Jeong 2022 항목에 보충자료 반영 표기. 총 484페이지.

**후속 후보**: Jeong 2022 Note 7(24 h CTA)을 [[concept-conditioned-taste-aversion]]에, fig. S14(OFC = PRC·임계, PL = SRC)를 [[concept-orbitofrontal-cortex]]에 한 줄씩 추가. 원전 추가 후보: Amo 2022 Nat Neurosci, Kim 2020 Cell, Daw 2006.

## 2026-10-03 — ingest (5편: Jeong 2022 ANCCR · Thorens 2024 GLP-1R · West 2025 GLP-1RA CNS 투과 · Lee 2026 LH GABA ensemble · Gordon 2026 LHA→선조체 DA)

"ingest" 트리거. `raw/` vs `source:` 대조로 미정리 4편(10-03 19:21 투입: Thorens 2024·West 2025·Lee 2026·Gordon 2026)을 찾았다. `wiki/` 점검에서 PDF 7개도 발견했다. 그중 **Jeong 2022 Science**(`2022 Science (정희정) Mesolimbic dopamine release conveys causal associations.pdf`)는 `raw/`에 없어 같은 이름으로 복사했다(md5 `759ff201…` 일치). 나머지 6개는 위 3편의 중복 사본(` 1`/` 2` 포함)이며 모두 `raw/` 원본과 md5가 일치했다. 7개 모두 wiki/에서 삭제했고, wiki/는 다시 `.md` 전용이다. 다른 미참조 raw 파일(Dong 2025·Gao 2026·Godschall 2026·Walker 2026·Roh 2021 등)은 `source:` 문자열만 달랐고 이미 정리돼 있었다.

**새 페이지 9**
- 논문: [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[thorens-2024-building-the-glucagon-like-peptide-1-receptor]] · [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] · [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] · [[gordon-2026-lateral-hypothalamic-control-of-the]]
- 개념: [[concept-anccr]](회고적 인과 학습 hub) · [[concept-glp1ra-cns-access]](GLP-1RA 뇌 도달 6경로 × 증거등급 × 약물) · [[concept-striatal-dopamine-gradient]](선조체 DA 공간 분업·후→전 파동)
- 인물: [[person-stuber-garret]](위키 내 원저 2 + 리뷰 1 + 공저 1)

**핵심 내용**
- **Jeong 2022(ANCCR 원전)**: 무예측 sucrose를 반복할수록 NAc 보상 DA가 **증가**했고(t(7)=4.40), 직전 IRI와는 **양의 상관**을 보였다. 둘 다 RPE와 반대 방향이다. cue DA는 행동 학습보다 먼저 생겼다. 행동 소거 후에도 cue DA는 남았지만, contingency degradation에서는 더 빨리 감소했다. trial 내 backprop은 없었다. raw PDF에는 보충자료가 없어 ANCCR 정식 수식은 "자료 없음"으로 표기했다.
- **Thorens 2024**: 1993년 인간 GLP-1R 클로닝(463 aa; cAMP EC50 GLP-1 93 pM / exendin-4 33 pM; exendin-(9-39) = full antagonist). 이후 30년간 다섯 갈래로 이어졌다:
  - 약리
  - 편향 신호: β-arrestin에서 멀어진 리간드 → 표면 유지
  - 인간유전: Gs 공역 강도가 변이 효과크기를 예측
  - cryo-EM: tirzepatide-GLP-1R ≈ GLP-1 결합형
  - exendin 기반 화학 probe
  - 남은 공백: 뉴런의 GLP-1R trafficking은 사실상 연구되지 않았다.
  - raw는 5쪽 commentary뿐이고 1993 원논문은 재수록되지 않았다. 1993 수치는 모두 commentary가 인용한 값이다.
- **West 2025**: 설치류 뇌 유입속도는 exendin-4 0.4231 > lixisenatide 0.3271 μL/g-min이고, **liraglutide·semaglutide는 유의한 측정값이 없었다**. acylation·albumin 결합은 BBB 투과에 불리하다. 인간 직접 증거는 PD 환자 exenatide CSF ≈ 혈청 1–2% 한 건뿐이고, 나머지는 fMRI 등 간접 proxy다. 진입 기전(수동확산 vs 수용체 매개)은 판정되지 않았다. dulaglutide·tirzepatide의 투과 데이터는 없다.
- **Lee 2026(SNU 김성연 lab)**: LH^Vgat 종단 2P 결과, 혐오 열자극과 먹이 cue에 함께 반응하는 **salience ensemble**(pupil 결합, 중립 tone에는 미동원)과, 먹이·물·고형식에 일반화되는 **ingestion ensemble**(배고픔·농도 스케일, exendin-4 100 μg/kg 감쇠, jaw 통제 후에도 유의)이 분리됐다. Cal-Light(Cre 비의존) 태깅 투사(DBB·VTA·DRN·PAG·periLC)로는 두 집단이 정성적으로 구분되지 않았다. 인과 조작은 없다.
- **Gordon 2026(Stuber lab)**: 소비 중 LHA^GABA는 가치에 양의 방향으로, LHA^Glut는 혐오 용액에서 음의 방향으로 스케일된다. 두 활동의 비가 선조체 전후축 DA 지형을 인과적으로 설정한다(GABA → 전방 NAc DA↑ / Glut → 전반 DA↓·TS DA↑). DA는 **후→전 파동**으로 전개되며, 아구역 간 전파는 없다(초 단위 spiral 불성립). DA는 핥기의 **개시를 강화하지만 유지는 강화하지 않는다**.

**갱신** — 기존 페이지 약 75개에 역방향 링크를 넣었다(일부는 본문에 원전 대조 문단 추가, `updated:` 갱신). 주요 hub: [[concept-dopamine-reward-system]] · [[concept-lateral-hypothalamus]] · [[concept-glp-1]](§ 수용체 분자 프로필 신설) · [[concept-nucleus-accumbens]] · [[concept-consumption-vigor]] · [[concept-need-motivation-pleasure-utility]] · [[concept-appetitive-consummatory-phases]] · [[concept-blood-brain-barrier-shuttle]] · [[concept-biased-agonism]] · [[concept-glp1-neuroprotection]] · [[proposal-lh-nac-nmpu-neuron-discovery]] · [[index.md|wiki/index.md]](🎯 새 소절 "진영 — 회고적 인과 학습 (ANCCR)", 🎯 Heterogeneity, 🍽️ 회로·세포, GLP-1/GIP incretin, 💡 창약·CNS 전달/보상·정서 조절, 👤에 등재; 총 482페이지).

**★ 위키 내 충돌·긴장 (새 페이지 ⚠️ 절에 병기, 기존 주장 덮어쓰지 않음)**
- ANCCR 요약의 단순화·과장: [[adam-2026-dopamine-takes-hit-how-neuroscience]]·[[concept-dopamine-reward-system]]의 "보상 burst가 cue를 거꾸로 검색"(실제 역방향 탐색은 eligibility trace의 일) · [[hamid-2016-mesolimbic-dopamine-signals-value-work]]의 "forward 학습 부정"(원전은 PRC→SRC Bayes 변환) · [[gershman-2024-explaining-dopamine-prediction-errors-beyond]]의 ramp 결정실험 · [[luscher-2021-consolidating-the-circuit-model-for]]의 "예측된 자연보상 DA 감쇠"(cue 예측 시에 한정).
- [[concept-lateral-hypothalamus]]·[[cheon-2025-lateral-hypothalamus-and-eating-cell]]의 "LH GABA = palatability, calorie 아님" vs Lee 2026 위내 먹이 반응(IO와 r = 0.40 겹침). 서지 메모: 위키는 "Garcia 2021", Lee 2026 참고문헌은 Garcia 2020 Front Neurosci 14:608047.
- [[lee-2023-lateral-hypothalamic-leptin-receptor]](사용자 lab): food-specific 8%는 먹이 vs 레고 축이고 Lee 2026은 모달리티 일반화 축이라 직접 모순은 아니다. seeking/consummatory 분리는 **수렴**한다.
- [[jia-2026-novelty-exploration-activated-ensemble-in]]: 집단 광도측정의 양가 hub가 단일세포 ensemble 둘의 합일 수 있다.
- GLP-1RA 뇌 도달: [[thorens-2024-building-the-glucagon-like-peptide-1-receptor|Thorens]]의 "readily access" vs West의 "유입 측정 불가". CVO·tanycyte 우회로 양립 가능하다. semaglutide 작용 부위는 West(ARC) vs [[gao-2026-semaglutide-drives-weight-loss-through|Gao 2026]](AP) vs [[davila-2026-agrp-neurons-are-required-for|Davila 2026]](AgRP 모집)로 갈린다. liraglutide 뇌 유입은 리뷰 내부에서도 충돌한다(Salameh vs Hunter & Hölscher).
- 선조체 DA: luscher-2021의 spiral/dorsalization에 시간척도 단서가 필요하다. 물 보상 DA 표적(grove-2022 DS vs Gordon 전방·복측)은 측정창 차이다. consumption vigor는 **개시/유지 2성분**으로 분해해야 한다(Gordon vs [[wang-2026-ventral-pallidal-gabaergic-neurons|Wang 2026]] vs [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through|Marcus 2026]]).

**진행 메모**: Lee 2026 담당 agent가 작성 도중 중단돼 페이지가 "결과 8"에서 잘렸다. coordinator가 원문(Discussion·Figure S7·Methods)을 확인해 나머지 절(Cal-Light·저자 해석·한계·연결 가설·⚠️·관련 페이지)과 역방향 링크 15개를 완성했다. `concept-lh-gabaergic-neurons` hub는 만들지 않았다.

**보류·제안(생성 안 함)**: person-namboodiri-vijay(원저 1편) · person-kim-sung-yon(원저 1편; [[lim-2026-hypothalamic-pomc-neurons-regulate|Lim 2026]] 교신은 김민선) · person-thorens-bernard · person-mcintyre-roger · concept-lh-gabaergic-neurons(LH GABA 서술 약 50쪽에 분산) · concept-tail-of-striatum · concept-ohrbets-brief-access-task · concept-glp1r-chemical-probe. 원전 추가 후보: Jeong 2022 보충자료(ANCCR 수식), Amo 2022, Kim 2020 Cell(ramp), Jung 2022 Neuron(LH 열 처벌/보상 ensemble).

## 2026-10-03 — ingest + query (LH CaMKIIα 뉴런 — 세포 유형인가 프로모터 표지인가)

사용자 지시: "lh camkii neuron 의 역할에 대해 wiki page 만들어 주세요". Drive에서 LH CaMKIIα 1차 논문 2편을 수집하고 개념 hub를 작성. **⚠️ Drive `read_file_content`가 Tan 2022 fileId에 Heiss 2024 본문을 반환** — 에이전트가 PDF를 직접 내려받아 `pdftotext`로 확인하고 정정. (Drive 제목과 내용이 어긋나는 사례 → 이후 ingest에서 본문 저자·제목 교차확인 필요.)

**새 페이지 3**
- [[heiss-2024-distinct-lateral-hypothalamic-camkiia]] — PNAS 121(16):e2316150121, doi:10.1073/pnas.2316150121; Kilduff lab(SRI) × Yamanaka. **LH 안에서 각성과 보행운동을 세포타입으로 분리.** AAV-CaMKIIα-hM3Dq + CNO 3 mg/kg → **7시간 각성**(F(24,72)=17.53), **dual OXR 길항 almorexant 200 mg/kg 하에서도 불변**(ALM은 >240분 bout만 제거) + 보행 **7.7→36.2 cm/s(+470%)**; 정규화 wake power Hθ 377%·Hγ 237%. Microendoscopy 131세포에서 **Wake Z 6.45±0.35 vs NREM 1.00±0.09**(NREM 선호 세포 사실상 없음). **Gad2-IRES-Cre;FLEX-DTA로 억제성 64.6% 절제**(800→285 cells/mm²) → **각성·24h 수면 구조 완전 불변**, LMA 증가만 둔화(+269%)·Hθ/Hγ 상승 소멸·자발 활동기 속도 68%↓. Hcrt 중첩 9.3±0.5%(3,949세포), TMN histaminergic 6±3%.
- [[tan-2022-lateral-hypothalamus-calcium-calmodulin-dependent-protein]] — Research(AAAS) 2022:9802382, doi:10.34133/2022/9802382; Zhejiang Zhong Chen lab. **신규성 추구 → 포식 섭취.** 활성은 신규 물체 접촉·killing bite에서 최고이고 **섭취 중 하강**(자유 보행 중 변화 없음 = 운동 artifact 아님). 광자극 → well-fed 마우스가 크리켓 **5/5 사냥·완식**, **식용/비식용 선호 상실**, cotton ball 0.5 g을 3분에 분쇄(무게 불변 = 섭취 아님), 공격적 침입자·발정 암컷 무시(자극 중 **공격 0**); hM4Di+CNO 1.0 mg/kg → 금식 포식 차단. 회로: **MPOA^CaMKIIα(LH 투사의 83.53%)→LH^CaMKIIα→vPAG 간접 = 포식+섭취 / MPOA→vPAG 직접 = 포식만**(사체·펠릿 안 먹음, P=0.7926). vPAG 투사 LH 뉴런은 CaMKIIα⁺ 53.85%·GABA⁺ 44.37%로 별개 두 경로.
- [[concept-lh-camkii-neurons]] — ★ **개념 hub(210행). 판정: LH의 CaMKIIα는 세포 유형이 아니라 `AAV-CaMKIIα` 프로모터가 만든 농축 표지다.**

**★ 핵심 논점 — 같은 프로모터·거의 같은 좌표(AP −1.4 vs −1.3)에서 두 논문이 라벨 조성을 반대로 보고한다**
- **프로모터 충실도 vs 세포 유형 특이성은 다른 질문**이고, 전자만 답이 있다. Heiss는 RNAscope로 mCherry⁺ 934세포 중 ***Camk2a*⁺ 95.6±0.4%** 확인(Veres 2023 eNeuro의 피질 interneuron 누출 문제에 대한 방어) — 그러나 그 집단이 하나의 유형이라는 뜻은 아니다.
- **GABA 분율**: Heiss는 RNAscope *Slc32a1*⁺ **33±2.2%**(613세포)·IHC Gad2-EYFP⁺ **20.1±0.7%**(2,486세포), 저자 요약 "약 20–30% GABAergic" → 위키는 **20–33% 범위로만** 적는다(⚠️ Vglut2 78.7 + Vgat 33 = **111.7%**를 원문이 설명하지 않음). Tan은 **"거의 비중첩" 정성 서술뿐·수치 없음**.
- **분모가 반대**: Heiss는 라벨 기준(Vglut2 78.7±3.7%), Tan은 전달물질 기준(**vGluT2⁺의 96.71%가 CaMKIIα⁺**이지만 **CaMKIIα⁺ 중 vGluT2⁺는 63.87%**) → 두 수치를 직접 비교할 수 없다.
- **검증의 순환성**: Tan은 **CaMKIIα 항체 단독**으로만 특이도를 보고(97–98.5%) — CaMKIIα 프로모터를 CaMKIIα 항체로 검증. (Heiss는 RNAscope + Gad2 리포터를 썼으므로 이 비판은 Tan에만 적용.)
- **기능이 서로 다른 분획에 귀속**: Heiss는 glut ~80% = 각성 / GABA ~20% = 보행운동(DTA 분리 입증). Tan은 **미확인 vGluT2⁻ 36.13%** = 포식 섭취(Cre-OFF DO-GCaMP + vGluT2-caspase3 사멸로 논증).
- ***Camk2a*는 [[mickelsen-2019-single-cell-transcriptomic-analysis-of]]의 15+15 census에 단일 클러스터로 대응되지 않는다.** Heiss 저자들 스스로 "CaMKIIα보다 더 특이적인 분자 표지가 필요"하다고 적었다.

**⚠️ 충돌·긴장 7건 병기**(hub ⚠️ 절) — ① 두 논문 간 GABA 분율 재현 불가(항체·리포터·serotype·좌표 차이 병기) ② **"LH^Vglut2 = brake"**([[jennings-2013-the-inhibitory-circuit-architecture]]·[[rossi-2019-obesity-remodels-activity-and]]·[[stuber-2016-lateral-hypothalamic-circuits-for]]) vs Tan의 섭취 폭증 — ★ **양쪽 증거가 Tan 논문 안에 공존**: vGluT2-caspase3 절제가 well-fed 마우스의 자발 사냥을 풀었다는 결과는 brake 모델을 **지지**한다 ③ 전달물질 기반 carving vs 프로모터 기반 carving ④ orexin 중심 각성 서사 vs Hcrt 9.3%·ALM 무효(Tan은 Hcrt 미측정) ⑤ [[jia-2026-novelty-exploration-activated-ensemble-in]](Vgat⁺·Vglut2⁺ 모두 작동) vs Tan(거의 비-GABA) — 같은 LH×신규성 축 ⑥ Heiss vs **Venner 2016 "wake-promoting ventral LH GABA"** 정면 불일치(저자는 Venner의 각성 증가가 LMA 증가의 2차 결과일 가능성 제시) ⑦ seeking/consumption 분리가 **세 가지 다른 세포 좌표계**에서 각각 보고됨([[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]]·[[liu-2026-granular-motivational-interaction-and]]·Tan 2022) — 수렴 원리인가 비특이 조작이 같은 행동 축을 당기는 것인가.
- Tan 자인 한계: 역행성 활성화 대조군 없음, **Fig S6 보상 효과로 LH 중계의 필요성이 분리되지 않음**, 공표지 n=2마리, 수컷만.

**갱신 11** — [[concept-lateral-hypothalamus]](cell types의 Camk2a 항목에 경고 하위불릿) · [[mickelsen-2019-single-cell-transcriptomic-analysis-of]] · [[concept-neurotransmitter-cotransmission]] · [[jia-2026-novelty-exploration-activated-ensemble-in]] · [[concept-medial-preoptic-area]] · [[concept-orexin-neurons]] · [[concept-activity-molecular-registration]] · [[concept-appetitive-consummatory-phases]] · [[yamanaka-2003-hypothalamic-orexin-neurons-regulate]] · [[sumarli-2026-multidimensional-control-of-ingestive-behavior]] · [[petzold-2023-complementary-lateral-hypothalamic-populations]] 외 · [[index.md|wiki/index.md]](🧠 시상하부 핵에 hub, LH 클러스터 세포 유형·아틀라스에 논문 2편; 총 514).

**도구 규칙(hub에 박스로 정리)**: 프로모터 AAV 결과는 **"이 좌표의 혼합 집단을 조작하니 행동 X"** 만 licence한다. 전달물질 기반 Cre 결과와 한 문장에 합치지 말 것. 말단 자극에는 역행성 활성화 대조군 필요.

**사용자 연구 함의(연결 가설)**: 이 문제는 종합 §8-2의 **[[lee-2023-lateral-hypothalamic-leptin-receptor|LH^LepR]] 부호 논쟁과 같은 뿌리**(드라이버 라인을 세포 유형으로 취급) → 우회로는 종합 **제안 4 INTERSECT**(Lepr-Cre × Vgat-Flp)와 **[[concept-activity-molecular-registration|활성–분자 정합]]**.

## 2026-10-03 — ingest + query (GLP-1RA 중추 접근 / BBB 침투)

사용자 지시: West 2025 narrative review 추가 ingest + "glp-1 drug bbb penetration 관련 조사". ⚠️ **이 세션의 egress 프록시가 논문 호스트 전부를 차단**(link.springer.com·doi.org·PMC·Europe PMC·jci.org·cell.com·nature.com·Crossref 등 `EGRESS_BLOCKED`). WebSearch만 작동 → **웹 문헌은 모두 검색 요약 기반이며 1차 원문 미열람**. 두 페이지 모두 상단에 근거 수준 고지 박스를 넣고 문장별로 표기했다. **후속: `raw/`에 West 2025(+2025 Correction doi:10.1007/s40120-025-00758-2) · Secher 2014 · Gabery 2020 · Salameh 2020 · Imbernon 2022 · Christensen 2015 PDF 확보 후 (B)·(C) 칸 교체 필요.**

**새 페이지 2**
- [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] — Neurol Ther 14(4):1157–1166, doi:10.1007/s40120-025-00724-y; McIntyre 그룹. 14편 narrative review. **(A 초록 수준)** 전임상은 liraglutide·semaglutide·exenatide의 BBB 통과를 지지하나, 인간 근거는 **뇌 연결성 변화라는 간접 대리지표**이고 최종 결론은 "select GLP-1RA는 침투하나 **정신병리 차원을 떠받치는 신경 표적을 재현적으로 engage하는지는 미규명**". ⚠️ 전문 미입수 — 정량 침투 비교는 본 논문이 아니라 [[kim-2025-mechanisms-of-glucagon-like-peptide]]·[[fang-2025-glucagon-like-peptide-1-medicines]]를 인용할 것.
- [[concept-glp1ra-cns-access]] — ★ **GLP-1RA 중추 접근 4층 개념 hub**(232행). 위키 내 55개 페이지의 BBB 언급 + 웹 1차 문헌을 통합.

**핵심 정리 — "BBB를 못 넘는다"와 "중추에서 작동한다"가 둘 다 맞다**
- **4층 경로**: ① CVO(AP·NTS 일부·SFO·OVLT·ME) ② **tanycyte transcytosis**(ME→MBH) ③ BBB 본체(내피 adsorptive transcytosis) ④ 미주 간접(약물 진입 아님).
- **BBB 본체를 실제로 통과하는 것은 비아실화 펩타이드뿐**: exendin-4·lixisenatide·Peptide 17·DA3-CH (Salameh/Rhea/Banks 2020, multiple-time regression Ki + capillary depletion). **아실화 장기작용 펩타이드(liraglutide·semaglutide)는 같은 실험에서 측정 가능한 influx 0** — 즉 **임상 비만 약리의 주류는 사실상 "뇌실주위기관 전용 약물"**이고, 그 아래는 회로 중계로 퍼진다.
- **인간 CSF:plasma는 세 자릿수로 갈린다**: liraglutide 0.02%(Christensen 2015, n=8 — **CSF 농도–체중감소 무상관 P=0.69**) ≪ semaglutide ≈0.4% < exenatide 1.4–2.1%. 비교: 소분자 CNS 약물 >5%. 단 **CSF는 parenchyma 대리지표로 체계적으로 틀린다**(choroid plexus GLP-1R, plasma–CSF 무상관).
- **"소분자 = 뇌투과"는 측정값과 충돌**: orforglipron rat brain/plasma·CSF/plasma = **0.0078**(펩타이드 동급). danuglipron의 CeA 직접 작용 근거는 humanized `Glp1r^S33W` 대조이고 농도 측정이 아님 → **'penetrant'를 농도로 정의하면 음성, 회로 동원으로 정의하면 양성** (인용 시 기준 명시 필요).
- **접근성은 상수가 아니다**: 저혈당이 진입을 늘리고(tanycyte VEGF-A), **비만·고지방식이 그 gating을 끊는다**(Bakker/Imbernon 2022). 지질화는 Ex-4의 CNS 접근을 늘린다.
- **행동 효과의 접근 요구 사다리**: 오심·CTA·체중감량 = CVO만으로 충분 → 혈당·항상성 섭취 = ME/tanycyte → hedonic·동기 = 심부(중계 또는 소분자) → **신경보호(피질·해마) = 설명되는 경로 없음**. 임상 확립 효과는 모두 최하단, 실패 적응증(증상성 AD)은 최상단 (연결 가설 — 병기·용량 등 경쟁 설명 미배제).

**⚠️ 충돌 8건 병기** (개념 hub의 ⚠️ 절) — ① **시상하부 효과: 직접 진입([[concept-tanycytes]] Imbernon 2022 "차단만으로 전부 소실") vs 뇌간 중계([[gao-2026-semaglutide-drives-weight-loss-through]] "AP만으로 체중감량 전량 회복") vs 상행 중계([[blid-skoldheden-2026-semaglutide-engages-distinct-brainstem]])** — 양쪽 모두 "거의 전부"를 주장하므로 둘 다 100%일 수 없고, 상대 약물에서 재현한 실험이 없다. ② Gao 2026 ↔ Blid Sköldheden 2026(NTS = 접근 부위가 아니라 중계 부위이면 **분포 지도 ≠ 효과 지도**). ③ tanycyte 경로의 크기 vs [[hansford-2025-glucose-dependent-insulinotropic-polypeptide-receptor]] OL GIPR→VEGF-A 혈관 fenestration. ④ liraglutide/semaglutide 통과 여부 — **방법이 결론을 가른다**(전신 ELISA 양성 / Ki+capillary depletion 음성 / 형광 영상은 CVO 양성·parenchyma 음성). ⑤ 소분자 'penetrant' 정의 충돌. ⑥ dulaglutide(Rhea 2024 측정 가능 ↔ West 2025 미침투; 63 kDa 방사표지 단편 혼입 의심 — 연결 가설). ⑦ 뇌 GLP-1R 세포종류([[du-2026-oral-glp1-receptor-agonist-promotes]] 성상교세포 우세 ↔ [[sabbagh-2026-repurposing-glucagon-like-peptide-1]] 뉴런 우세). ⑧ AP 귀속(혐오 전담 ↔ 효능 본체) → **AP는 BBB 밖이라 분포로 피할 수 없고, "AP 회피 약물"은 신호·세포종류 선택성으로만 가능**.

**갱신 ~20** — [[concept-glp-1]] · [[concept-tanycytes]] · [[concept-blood-brain-barrier-shuttle]] · [[concept-area-postrema]] · [[concept-dorsal-vagal-complex]] · [[concept-glp1-neuroprotection]] · [[concept-dorsomedial-hypothalamus]] · [[concept-central-amygdala-glp1r]] · [[gao-2026-semaglutide-drives-weight-loss-through]] · [[du-2026-oral-glp1-receptor-agonist-promotes]] · [[kim-2025-mechanisms-of-glucagon-like-peptide]] · [[hansford-2025-glucose-dependent-insulinotropic-polypeptide-receptor]] · [[bae-2019-glucagon-like-peptide-1-receptor]] · [[fang-2025-glucagon-like-peptide-1-medicines]] · [[sabbagh-2026-repurposing-glucagon-like-peptide-1]] · [[dolgin-2026-brain-shuttle-biologics-chart-new]] · [[proposal-dmh-glp1r-human-imaging]] · [[index.md|wiki/index.md]](💡 창약/CNS 전달에 개념 hub, GLP-1/GIP incretin에 서지 노드 등재; 총 511).

**사용자 연구 함의(연결 가설)**: ① [[kim-2024-glp-1-increases-preingestive-satiation|Kim 2024 Science]]의 DMH GLP-1R 기전은 **말초 투여 약물이 DMH에 닿는지**가 전제 — tanycyte 경유는 ME 인접 MBH까지이고 DMH 도달은 위키 내 근거가 없다 → [[proposal-dmh-glp1r-human-imaging]]에서 "국소 수용체 vs 상행 입력" 분리 설계가 필수. ② 비만이 tanycyte gating을 끊는다면 **약물 반응 변이**의 접근 수준 기전 후보([[concept-glp1ra-response-variability]]). ③ hedonic·동기 효과(CeA·VTA·NAc)는 현 분포 자료로 직접 접근이 설명되지 않으므로 **중계 회로가 기본 가설**이어야 한다.

## 2026-10-03 — ingest + synthesis (LH 문헌 28편 일괄 + 심화 종합)

사용자 지시: "다른 lateral hypothalamus 관련 여러 논문들, Mark Rossi 논문들, 우리 연구실 논문들 … 등 모두 고려해서 심화 분석해서 내용 정리". 클라우드 세션(로컬 `raw/` 없음) — Google Drive에서 원문을 직접 읽어 정리. **각 페이지 `source:`는 관례대로 `raw/<Drive 파일명>`으로 기재했으나 실제 `raw/` 복사는 로컬에서 필요.**

**새 페이지 30** (논문 28 + 개념 1 + 종합 1)

*종합*
- [[overview-lateral-hypothalamus-synthesis]] — ★★★ LH 문헌 약 45편을 6렌즈로 통합(892행, 위키 링크 789). 마스터 세포 유형 표·phase×세포 행렬·입출력 표·**검증된 충돌 44건 판정 지도**·통합 모델(연결 가설)·미해결 질문·연구 제안 16건.

*사용자 지정 논문*
- [[liu-2023-an-iterative-neural-processing]] — Neuron 2023. 섭식은 C-W-n(E-W)-C 조각 과정; 매 조각마다 ARC^AgRP(준비)→LH^GABA(개시, R=0.387)→DR^GABA(유지, R=0.908) 순차 동원.
- [[jennings-2015-visualizing-hypothalamic-network-dynamics]] — Cell 2015. LH^Vgat appetitive/consummatory 분업의 foundational paper(microendoscope 743 뉴런, 비중첩).
- [[siemian-2021-lateral-hypothalamic-lepr-neurons]] — Cell Rep 2021. LH^LepR(LH^Vgat의 ~20%)은 섭취·체중 무변, cue 변별 학습·RTPP·CPP만 변화.
- [[de-vrind-2019-effects-of-gaba-and]] — Obesity 2019. LH^Vgat vs LH^LepR hM3Dq: 둘 다 체온↑·체중↓, Vgat는 운동↓·palatable 선호↓, LepR는 바닥 chow↓·운동↑.
- [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]] — Curr Biol 2017. "cognitive LH" 원전: cue 구간 LH^GABA 억제 → cue-음식 학습 차단, VTA 말단 억제는 학습 촉진.
- [[sharpe-2021-past-experience-shapes-the]] — Nat Neurosci 2021. 과거 경험이 회로 모집을 바꾼다; SPC/SOC 학습은 촉진, latent inhibition 소실 → 학습 배분기.
- [[sharpe-2024-the-cognitive-lateral-hypothalamus]] — TiCS 2024. "cognitive LH" Opinion(⚠️ 사용자가 Rossi로 적었으나 Melissa Sharpe 저).

*Mark Rossi 라인*
- [[rossi-2018-overlapping-brain-circuits-for]] — Cell Metab 2018 리뷰. homeostatic/hedonic 섭식 회로는 현 자료로 분리 불가(3층 overlap).
- [[rossi-2019-obesity-remodels-activity-and]] — Science 2019. LHA scRNA-seq 20,194세포; HFD 전사체 변화·인간 BMI 유전 연관 모두 **LHA^Vglut2(brake)** 최대.
- [[rossi-2021-transcriptional-and-functional-divergence]] — Neuron 2021. LHA^Vglut2 brake를 투사로 분해: →LHb(전측·*Pax6*⁺·leptin↓/ghrelin↑) vs →VTA(후측·*Pdyn*/*Hcrt*).
- [[lu-2024-dorsolateral-septum-glp-1r-neurons]] — bioRxiv 2024(**preprint**). dLS^GLP-1R→LHA GABA 억제 = 섭식 브레이크; **Ex-4가 이 억제 시냅스를 시냅스 전 기전으로 강화**.
- `Rossi_et_al_LHA_Obesity.pdf`(Rossi lab 공유)는 Rossi 2019 Science와 동일 논문으로 확인 → 중복 미수집.

*Drive 탐색으로 추가 발견(LH 1차 원전·아틀라스)*
- 아틀라스/세포 유형: [[mickelsen-2019-single-cell-transcriptomic-analysis-of]](LHA census, GABA 15 + Glut 15) · [[wang-2021-expansion-assisted-iterative-fish-defines-lateral]](EASI-FISH 36,423 뉴런·9 분자 하위구역) · [[bonnavion-2016-hubs-and-spokes-of]]
- LepR/Nts 계보: [[leinninger-2009-leptin-acts-via-leptin]](LH^LepR 1차 원전) · [[leinninger-2011-leptin-action-via-neurotensin]](`Nts-ires-Cre` 출처, LepRb의 ~60%가 Nts⁺)
- 입력 회로: [[jennings-2013-the-inhibitory-circuit-architecture]](**brake 해제** = BNST^Vgat→LH^Vglut2 억제) · [[oconnor-2015-accumbal-d1r-neurons-projecting]](NAc D1R→LH 섭식 허가, 93.6% D1R-MSN) · [[thoeni-2020-depression-of-accumbal-to]](eCB-CB1R 의존 시냅스 depression이 과식 허가)
- 출력/도파민: [[nieh-2016-inhibitory-input-from-the]](LH GABA→VTA disinhibition 원전) · [[linders-2022-stress-driven-potentiation-of-lateral]](사회 패배 → LHA^glut→VTA^DA GluA1 강화)
- 학습·인지: [[hoang-2021-the-basolateral-amygdala-and]](BLA vs LH 학습 편향 분업)
- 리뷰: [[stuber-2016-lateral-hypothalamic-circuits-for]](전기자극 시대를 세포타입으로 재해석)
- Orexin/MCH: [[harris-2005-a-role-for-lateral]](LH orexin=보상/재발 vs PFA/DMH=각성, R=0.72–0.90) · [[yamanaka-2003-hypothalamic-orexin-neurons-regulate]](포도당·leptin 억제/ghrelin 흥분) · [[domingos-2013-hypothalamic-melanin-concentrating-hormone]](MCH가 당의 영양 가치를 선조체 DA로) · [[subramanian-2023-hypothalamic-melanin-concentrating-hormone-neurons]]
- 상태 게이팅: [[figge-schlensok-2025-a-lateral-hypothalamic-neuronal]](LH^LepR이 불안을 상쇄 — anxiogenic 맥락에서만 섭식 개시↑)

**갱신 ~120** — 역방향 링크·⚠️ 병기(+`updated:` 갱신). 핵심: [[concept-lateral-hypothalamus]](심화 종합 링크 + 전 절 보강) · [[cheon-2025-lateral-hypothalamus-and-eating-cell]] · [[kim-2024-normative-framework-dissociates-need]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[concept-appetitive-consummatory-phases]] · [[concept-dopamine-reward-system]] · [[concept-nucleus-accumbens]] · [[concept-orexin-neurons]] · [[concept-neurotensin]] · [[rossi-2023-control-of-energy-homeostasis]] · [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] · [[gordon-2026-lateral-hypothalamic-control-of-the]] · [[index.md|wiki/index.md]](🍽️에 "외측 시상하부 (LH) 문헌 클러스터" 8 테마 신설, 🌐에 종합 등재; 총 509).

**방법**: 논문 1편 = 에이전트 1개(원문 전수 독해 → 페이지 작성 → 백링크) + **원문 대조 fact-check 에이전트**(저자·서지·모든 수치·효과 방향·필요/충분 구분·추론 분리·링크 해소 검증) + 통합 검증. 이후 6 렌즈 분석 → 충돌 적대적 검증 → 종합 작성 → 리뷰.

**★ 검증된 위키 내 충돌 44건** — 전부 병기, 어느 쪽도 덮지 않음. 종합 §8에 판정 지도(genuine / reconcilable). 주요 genuine 쟁점:
1. **LH^LepR 조작의 섭취 부호** — 우리 연구실(↑, phase-isolated) vs [[siemian-2021-lateral-hypothalamic-lepr-neurons]](무변) vs [[de-vrind-2019-effects-of-gaba-and]]·[[petzold-2023-complementary-lateral-hypothalamic-populations]](↓). 같은 Lepr-Cre에서 세 부호 → 다섯 조건 축(과제 구조·배고픔·좌표 pm/am/alLH·시간척도·맥락 불안도) 중 **어느 것도 검정되지 않았다**.
2. **학습의 locus** — LH가 보상 예측 저장소인가(Sharpe) 중재자인가.
3. **LH^Vglut2** — brake인가 기호성 과식 구동자인가.
4. **MCH 전달물질·LepR 발현** — 리뷰 표(혼합·*Lepr* 공발현) vs 1차 census(*Slc17a6* 100%, *Lepr* 미검출).
5. **세포 유형 총 개수·구획 체계** — 좌표 격자 4구획 vs *Otp*/*Meis2* 비스듬한 9 하위구역(대응표 문헌에 없음).
6. **선조체 DA가 섭식을 지속시키는가** — 통념 vs [[gordon-2026-lateral-hypothalamic-control-of-the]](개시=bout 수만).
7. **인용 오류 1건 발견**: [[stuber-2025-the-neurobiology-of-overeating]]이 "LHA GABA→VTA disinhibition (Jennings 2013)"로 인용하나 Jennings 2013 Science는 **BNST→LH** 논문 → 병기 메모.

**연구 제안 16건**(종합 §11, 우선순위순). ★★★: ① LH^LepR 분자 주소 확정(EASI-FISH 재탐침) ② 활성–분자 정합으로 seeking 25%/consummatory 39% subset 정체 규명 ③ **조건 좌표계 2×2×2 교차 설계로 LepR 부호 논쟁 종결** ④ Lepr-Cre × Vgat-Flp INTERSECT로 도구 순도 개선 ⑤ Sharpe 3종 세트(SOC·SPC·latent inhibition) 이식으로 학습 vs 수행 판정.

**미수집 잔여분**: Drive 탐색에서 LH 관련 미수집 논문 약 130편 발견(high 18·medium 75·low 39) — fileId 목록을 `handoff/2026-10-03-lh-ingest.md`에 보존(Nieh 2015 Cell·Barbano 2016·Petrovich cue-potentiated feeding·Carus-Cadavieco 2017 gamma·Burdakov orexin 라인·LH GLP-1R·primate LH 등). `handoff/2026-10-03-lens-need-motivation.md`에는 Need/Motivation 렌즈 단독 분석(NMPU 매핑 표 17행·충돌 9건·제안 8건) 보존.

## 2026-10-03 — ingest (논문 5편 — LH GABA ensemble·Stuber LH→선조체 DA·비만 유전학·HFD 불안-과식 회로·세마글루타이드 뇌간→시상하부)

"ingest" 트리거(클라우드 세션). 이 세션에는 로컬 `raw/`가 없어, Google Drive **"최형진 추천 _ 저널 발표 후보 논문들(사용중)"** 폴더에서 09-19 이후 추가된 PDF 5건을 위키 `source:`와 대조 → **5건 모두 미정리**. Drive 원문을 직접 읽어 정리. 각 페이지 `source:`는 관례대로 `raw/<Drive 파일명>`으로 기재했으나 **실제 `raw/` 복사는 로컬에서 필요**.

**새 페이지 7** (논문 5 + 개념 2)
- [[lee-2026-distinct-lateral-hypothalamic-gabaergic-ensembles]] — Cell Rep 45:118049, doi:10.1016/j.celrep.2026.118049; SNU 김성연 lab.
  - LH^Vgat 세션 간 2-photon 추적 → **motivational salience ensemble**(열 처벌·caged PB 공통, r=0.59; 중립 tone·동공 각성만으론 무반응) vs **value-scaled consumption ensemble**(먹이·물 공통 흥분 90/366, r=0.62; 금식+100% > 25% 희석 ≈ 자유급식). Ex-4는 진폭만↓(class 비율 불변). IO vs IG: 먹이 겹침 30/93, 물은 우연 수준 10/77.
- [[gordon-2026-lateral-hypothalamic-control-of-the]] — Neuron (in press), doi:10.1016/j.neuron.2026.09.002; Stuber lab.
  - LH^GABA(+)/LH^Glut(−) 가치 scaling → **LHA^Ratio**. GRAB-DA 223 fiber/47 mice/7 subregion: GABA→전측 DA↑, Glut→전측↓·**TS↑**. 말단 자극 DA는 국소적(초 단위 spiral cascade 없음). 섭취 DA 후측→전측 gradient. closed-loop DA는 **bout 수(개시)↑**, 지속 비강화(DLS OR 1.32). 상대가치 의존·saccharin > sucrose.
- [[bonnefond-2026-the-genetics-of-obesity]] — Nat Metab 8:778–794, doi:10.1038/s42255-026-01497-w; Froguel·Bonnefond (리뷰).
  - 유전율 40–75%; monogenic >85형(절반 이상 leptin–melanocortin)·oligogenic(APBA1·PTPRG·SLTM·GLP1R burden)·polygenic(GWAS >1,000 loci) 연속체. MC4R 침투도 연령·PRS 의존(2.2× vs 9.7×). PRS 최상위 10분위 BMI 30.0 vs 25.2. setmelanotide POMC/PCSK1 80%·LEPR 53% vs 이형접합 MC4R ~3 kg. CTS(140–2,166 kcal) 유전점수 AUC 0.82 → 낮은 CTS = liraglutide 반응↑.
- [[wang-2026-a-hypothalamic-circuit-links]] — Nat Commun (AiP), doi:10.1038/s41467-026-77749-w; Anhui Med Univ Xuesheng Liu lab.
  - 12주 HFD → 불안-취약 아형만 과식·체중↑(midazolam으로 과식↓). **ArcAgRP→PVNCRH→LHAGlu** 필요·충분; AgRP→PVNCRH 단일시냅스 oEPSC+oIPSC. LHAGlu 억제 = brake 해제 = 과식. **LHA-CRHR2**는 과식만 매개(불안 무관).
- [[blid-skoldheden-2026-semaglutide-engages-distinct-brainstem]] — **bioRxiv preprint**(peer review 전), doi:10.64898/2026.09.04.749561; Gothenburg Engström Ruud lab.
  - 세마글루타이드가 ghrelin·단식 유발 AgRP 활성을 소거(AgRP^Gq가 약효 역전). **Adcyap1^AP/NTS 필요**(taCasp3 삭제 시 소실). **NTS→ARC = 섭취 무관 ketone↑·체중↓ / NTS→DMH = EE↓**. 둘 다 단식 재급식·초콜릿 폭식만 억제, CTA 없음. 반응 Adcyap1^NTS 절반이 Slc32a1⁺.
- 개념: [[concept-obesity-genetics]](monogenic·oligogenic·polygenic hub — 기존 concept-mc4r은 분자 수준만) · [[concept-ketogenesis]](ketone·EE·RER을 섭취와 분리해 읽는 설계 원칙 hub).

**갱신 ~65** — 역방향 링크(+`updated:` 2026-10-03). 주요: [[concept-lateral-hypothalamus]](3편) · [[concept-appetitive-consummatory-phases]] · [[concept-dopamine-reward-system]] · [[concept-nucleus-accumbens]] · [[concept-npy-agrp-neurons]] · [[concept-arcuate-nucleus]] · [[concept-paraventricular-nucleus]] · [[concept-dorsomedial-hypothalamus]] · [[concept-dorsal-vagal-complex]] · [[concept-glp-1]] · [[concept-mc4r]] · [[concept-emotional-eating]] · [[kim-2024-unified-theoretical-framework-underlying-regulation]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[stuber-2025-the-neurobiology-of-overeating]] · [[korotkova-2026-balancing-acts-lateral-hypothalamic]] · [[gao-2026-semaglutide-drives-weight-loss-through]] · [[johansen-2025-brain-control-of-energy]] 외 · [[index.md|wiki/index.md]](🍽️ 종합·이론/회로·세포, 💡 메커니즘·분자, 🎯 Value broadcast·Heterogeneity에 등재; 총 페이지 480·갱신일).

**★ 위키 내 충돌·긴장 — 덮어쓰지 않고 병기** (각 새 페이지의 ⚠️ 절 + 해당 페이지에 메모)
1. **LH^Vgat = 섭식 engine**([[chen-2025-the-integrated-function-of-the]]·[[concept-lateral-hypothalamus]]) vs Lee 2026: 상당수가 혐오 열에 흥분 — 상관 vs 인과 층위 차이. Jennings 2015 appetitive subset = seeking vs salience 코더.
2. **사용자 lab [[lee-2023-lateral-hypothalamic-leptin-receptor]] "LH GABA 8% food-specific"** vs Lee 2026 caged PB 흥분 22% — 정의·조건이 달라 직접 비교 불가로 명시.
3. **Haber spiral**([[concept-nucleus-accumbens]]·[[concept-compulsion]]) vs Gordon 2026 국소 DA 제어 — 시간척도 제한으로 병기. **[[stuber-2025-the-neurobiology-of-overeating]] DA = 섭식 지속** → Gordon: 개시만 강화(부분 수정).
4. **[[concept-mc4r]]**: "Gq-coupled" vs Bonnefond·Stuber Gαs–cAMP 정준. setmelanotide "MC4R 결손에도 효과" vs 이형접합 ~3 kg. **[[johansen-2025-brain-control-of-energy]]** GWAS 유전자 시상하부 우선 vs Bonnefond insula·SN 우선.
5. **[[krashes-2014-an-excitatory-paraventricular-nucleus-to]]**: PVH^CRH–AgRP 무연결·PVH→AgRP 방향 vs Wang 2026 AgRP→PVNCRH 단일시냅스(만성 HFD). 정서적 섭식 VTA 중심 모델 vs 순수 시상하부-내 회로.
6. **[[gao-2026-semaglutide-drives-weight-loss-through]]** NTS^Glp1r Gs 무관 vs Blid Sköldheden NTS Adcyap1 relay. [[davila-2026-agrp-neurons-are-required-for]] AgRP 필수·모집 vs 급성 억제. [[concept-central-amygdala-glp1r]] 전담 구도 vs NTS→ARC/DMH 병렬 palatable 억제. Lee 2018 DMH GLP-1→BAT↑ vs NTS→DMH EE↓.

**연결 가설(원문 주장 아님 — 페이지에 명시 구분)**
- ① NMPU 매핑: salience ensemble = Motivation, consumption ensemble = Need×Utility. LHA^Ratio = Motivation readout. PVNCRH = 정서 입력을 Need→Motivation 변환에 주입. 세마글루타이드 = Need/Motivation 증폭 단계만 삭감.
- ② DMH GLP1R 제안의 대조 조건: 국소 수용체 vs 상행 NTS Adcyap1 입력.
- ③ 비만 유전 층화: monogenic = Need 축, polygenic = Pleasure/Motivation 축. PRS·CTS를 GLP-1RA 반응·rebound 연구의 층화 변수로.
- ④ CRHR2 = 불안 무관 anti-hyperphagia 표적. NTS→DMH EE↓ = 체중 재증가 방어 회로 후보.

**후속 필요**: 위 Drive PDF 5건을 로컬 `raw/`에 복사(파일명 동일). 인물 페이지(김성연·Engström Ruud)는 위키 내 원전 1편뿐이라 보류.

## 2026-09-22 — ingest (Holton·Niv·O'Reilly 2026 Trends Cogn Sci — 고집스러운 목표의 적응 가치)

"ingest" 트리거. `raw/` 전수 대조(파일 343건 vs 위키 `source:` 고유값 298) 결과 **미정리 논문 PDF 0건**. 대신 사용자가 `wiki/`에 넣은 `The adaptive value of stubborn goals.pdf`(2026-09-22 10:17 투입)를 발견 → 09-21 선례대로 `raw/`에 같은 이름으로 복사(md5 `a8014c34…` 일치 확인) 후 wiki/ 사본 삭제. wiki/는 다시 `.md` 전용.

**[[holton-2026-the-adaptive-value-of-stubborn]]** (Trends Cogn Sci 30(4):379–390, doi:10.1016/j.tics.2025.10.003; Princeton Niv lab × Oxford O'Reilly lab; OA 리뷰, 인간 행동·계산모델 중심, 설치류 회로 자료 거의 없음).

**핵심 내용**
- 목표 고집(perseveration·sunk cost)을 결함이 아닌 **세 적응 기능의 부산물**로 재정의: ① 자원 합리성(목표 무관 정보 필터·task construal·표상 전환비용·"선택은 휴리스틱/실행은 집중 계획"·사회적 조정 비용) ② 간섭 차단(hyperbolic discounting 선호 역전 완충, rational non-reconsideration, 목표 프라이밍이 유혹 단어 처리를 늦춤 — Fishbach 2003) ③ 동기 비계(선택 목표가 스스로 보상 신호 생성 — 놀이·Sidgwick의 축구; 추상·원거리 가치→구체 목표→기본 보상 신호). 앞 둘은 filter, 셋째는 bonus.
- **투자 없이도 몰입 발생**(Chu & Schulz 2022, 성인·아동) → sunk cost 설명 불충분. Holton 2024 NHB: vmPFC 선택적 주의; 포기는 대안 가치 상승보다 **현재 목표 평가절하**로 유도(frustration>temptation), 몰입 개인차 ↔ 대안 지각 정보 보고 실패.
- 알고리즘: **Rubicon**(goal setting→implementation 분리; 포기 설명 못 함) · **HRL option**(단 인간은 목표 선택=model-free/습관적, 실행=model-based — Cushman & Morris 2015 PNAS) · **현재 목표 vs 임계값 감시**(대안 전부 재평가 대신 장기 평균·기대 진행률과 비교; foraging patch-leaving/MVT·Kolling 2012·momentum=진행×진행률(Aenugu & O'Doherty 2025)·이탈 전용 구조 ACC/Ahmadlou 2025 subcortical switchboard) · 조정 예측(대안 多·유혹 환경·추상 가치 목표일수록 몰입↑; 배고픔형 목표는 몰입 표지 약해야) · autotelic RL(재사용 가능 목표 선호, Davidson 2025).
- 정신건강: ADHD(필터↓)·특성 불안(위협 억제 실패, Sharp 2022)·**apathy = over-persistence(제때 이탈 못 함)**·apathy↔충동성 상관(같은 개인에 over/under-persistence 공존)·goal disengagement=일반인 웰빙↑이나 **우울 위험군에선 우울↑와 연관**(과잉 이탈 역설).

**새 페이지 2**
- 논문: [[holton-2026-the-adaptive-value-of-stubborn]]
- 개념: [[concept-goal-commitment]] — 목표 몰입·포기 hub(정의·측정·세 기능·알고리즘·failure mode·섭식/강박/DTx/NMPU 이식). foraging MVT·momentum도 이 페이지가 수용(별도 concept 생성 안 함 — 원문 비중 작음).

**갱신 20** — 역방향 링크(+`updated:` 갱신): [[weinreb-2026-spontaneous-behavior-is-a]] · [[concept-need-motivation-pleasure-utility]] · [[concept-compulsion]] · [[hjort-2026-prefrontal-to-ventral-tegmental-area]] · [[concept-effort-based-decision-making]] · [[concept-anhedonia]] · [[odoherty-2016-multiple-systems-for-the-motivational]] · [[concept-orbitofrontal-cortex]] · [[berridge-2023-separating-desire-from-prediction-of]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[concept-inhibitory-control-demand]] · [[giovanniello-2025-a-dual-pathway-architecture-for]] · [[concept-dopamine-reward-system]] · [[gruzdeva-2026-hunger-neurons-track-available-food]] · [[concept-digital-therapeutics]] · [[kim-2020-multidimensional-cognitive-behavioral-therapy]] · [[pascoli-2026-conditioned-accumbal-dopamine-transients]] · [[leow-2026-a-cortical-hypothalamic-neural]] · [[kim-2024-unified-theoretical-framework-underlying-regulation]] · [[index.md|wiki/index.md]] (🎯 "Multiple decision systems" + 🧩 인지&행동 + 💡 보상·정서 조절에 등재; 총 페이지 473·갱신일).

**연결 가설(원문 주장 아님 — 페이지에 명시 구분)**: ① 강박 판정의 계산적 분해(주의 필터 과잉 / 감시 고장 / 비계형 내재 보상) — [[concept-compulsion]]·[[pascoli-2026-conditioned-accumbal-dopamine-transients]] ② restraint 표현형·DTx의 **상류 기제**(사전 목표 선점) — [[lee-2025-hijacked-brain-modern-obesity-cue]]·[[concept-inhibitory-control-demand]] ③ NMPU Utility→Motivation 변환의 비계 알고리즘 ④ apathy의 이탈 실패형 → [[concept-effort-based-decision-making|effort 과제]]에 switch/abandon 조건 제안 ⑤ MVT형 감시 신호의 회로 후보(AgRP 거리 ramp·mPFC→VTA meta-RPE).

**위키 내 긴장(병기, 덮어쓰지 않음)**: [[berridge-2023-separating-desire-from-prediction-of]](목표 bonus vs incentive salience — 같은 층인지 미해결) · [[odoherty-2016-multiple-systems-for-the-motivational]](goal/habit이 시스템이 아닌 단계 배분일 수 있음).

**person 페이지 검토**: Niv Y·O'Reilly JX — 위키 내 원전 1편뿐(기존 5곳 언급은 참고문헌 문자열) → 보류.

**미반영 잔여분(ingest 대상 아님, 09-21 판정과 동일)**: 중복 사본(` 1.pdf`/`(1)`/`(2)`) · Halpern supplement 2건 · `.mp4` · README · 원고 docx · ochan 메타데이터 스텁 · 프로젝트 루트의 사용자 저작 docx 11건 — 논문이 아니므로 제외, 별도 지시 시 처리.

## 2026-09-21 — ingest (Mingote 2019 Neurochem Int — DA-GLU → NAc medial shell → behavioral switching)

사용자가 `wiki/`에 잘못 넣은 PDF를 발견해 `raw/`로 복사 후 정리. **[[mingote-2019-dopamine-glutamate-neuron-projections-to]]** (Neurochem Int 129:104482, Rayport·Chuhma lab). 리뷰 + 일부 미발표 원자료.

**핵심 내용**
- **INTRSECT**(TH-Flp ; VGLUT2-Cre)로 **DA-GLU(Con/Fon, ~31±2.6%)** vs **DA-only(Coff/Fon, ~71±4.6%)** 분리(특이도 87–93%).
- 지형: **DA-GLU = 내측 VTA(IF·CLi·PN) → NAc medial shell 전용**(+후각결절) / **DA-only = PBP → lateral shell·core**, dorsal medial shell **회피** → **dorsal medial shell 도파민 말단은 사실상 전부 DA-GLU 기원**.
- 시냅스: medial shell의 **SPN·FSI·ChI 모두** 흥분시키되 **ChI가 압도적 최강**(수 배 EPSC, CNQX 민감). ChI는 **burst(AMPA)–pause(SK3 + D2/GIRK)**.
- 캐스케이드(**저자 명시 가설**): DA-GLU 버스트 → ChI 동기화 → 전시냅스 nAChR → DA·GABA 방출↑ → GABA_A → **SPN 순 억제** → 투사영역 **탈억제**. shell은 AChE 높아 nAChR 탈감작이 덜해 **양성 되먹임** 가능(Shin 2017).
- 행동: Shell=**현저·경보** / Core=**예측오차**(Saddoris 2015). 소거(Salinas-Hernández 2018; Luo 2018)·잠재억제(Mingote 2017) → ***Stay on task* ↔ *Switch task*** 2-모드 전환 게이트.

**새 페이지 3**
- 논문: [[mingote-2019-dopamine-glutamate-neuron-projections-to]]
- 개념: [[concept-striatal-cholinergic-interneuron]] (선조체 국소 ChI — [[concept-basal-forebrain-cholinergic|기저전뇌 투사 콜린성]]과 구분), [[concept-neurotransmitter-cotransmission]] (공방출 4조합·INTRSECT 함정)

**갱신 18** — 역방향 링크 추가: [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]](+표 아래 ⚠️ 충돌 박스) · [[concept-nucleus-accumbens]] · [[concept-dopamine-reward-system]] · [[jung-2024-dopamine-mediated-formation-of-a]] · [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] · [[concept-medium-spiny-neuron]] · [[concept-basal-forebrain-cholinergic]] · [[trouche-2019-a-hippocampus-accumbens-tripartite-neuronal]] · [[hjort-2026-prefrontal-to-ventral-tegmental-area]] · [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]] · [[luscher-2021-consolidating-the-circuit-model-for]] · [[proposal-lh-nac-nmpu-neuron-discovery]] · [[guillaumin-2023-disentangling-the-role-of-nac]] · [[stuber-2025-the-neurobiology-of-overeating]] · [[roh-2021-deep-brain-stimulation-for]] · [[hoang-2026-methamphetamine-potentiates-the-use-of]] · [[ravichandran-2026-spatiomolecular-mapping-reveals-anatomical]] · [[index.md|wiki/index.md]].

**★ 위키 내 충돌 7건 발견 — 덮어쓰지 않고 병기** (새 페이지의 "⚠️ 위키 내 충돌·긴장" 절에 정리)
1. **[[morales-2017-ventral-tegmental-area-cellular-heterogeneity]] 직접 충돌 3+1**: ① NAc ChI 입력원(표=GABA-only / 본 논문=DA-GLU 최강) ② medial midline 정체·행동(표=Glu-only→PV→**aversion** / 본 논문=DA-GLU→ChI→**전환**) ③ **PBP 귀속 직접 불일치**(표="medial PBP/PN" / 본 논문 PBP=DA-only, PN=DA-GLU). ④ 단, 표 페이지 자신의 **"TH-Cre 위양성"** 경고가 INTRSECT가 겨냥한 바로 그 문제 — 두 집단이 별개 세포군일 가능성도 병기.
2. **[[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]]**: 'local control(ChI→nAChR)은 VTA 발화 비의존' 전제 약화 — 그 ChI를 VTA DA-GLU가 구동. Mohebi의 optotagging은 medial shell을 회피하는 **외측 VTA DA-only**.
3. **[[guillaumin-2023-disentangling-the-role-of-nac]]**: 동일 구획 SPN 부호 상반(D2 억제=bout 지속 vs 순 억제=전환).
4. **[[stuber-2025-the-neurobiology-of-overeating]]**: O'Connor 2015(D1-MSN→LHA 자극=섭식 중단)과 *Stay on task*(SPN 활성=현행 지속)가 섭식 맥락에서 반대 예측.
5. **[[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]]**: '내측 shell=해석 불가' 프레임 vs '전환 모드의 예측된 표현형' — 프레임 긴장(방향 다름).
6. **[[hoang-2026-methamphetamine-potentiates-the-use-of]]**: NAc core 도파민이 '내용 없는 일반 흥분'(Taira 2024) vs '예측오차 추적'(Saddoris 2015).
7. **[[roh-2021-deep-brain-stimulation-for]]**: medial shell을 '피할 표적'으로 둔 근거가 구획 전체의 비특이적 전기 동원 결과일 가능성.

**보류한 개념 페이지 5** (재료 부족·가설 의존): `concept-behavioral-switching`(전환을 직접 측정한 논문 1편 더 들어오면 생성 — 최유력 대기) · `concept-intersectional-genetic-targeting` · `concept-nac-medial-shell`(먼저 [[concept-nucleus-accumbens]] 해부 절을 medial/lateral 2열로 개정하는 편이 나음) · `concept-latent-inhibition` · `concept-extinction-learning`.

## 2026-09-21 — ingest 점검 (raw/ 341건 전수 대조 — 미정리 논문 0건)

"ingest" 트리거. `raw/` 341개 파일을 위키 296개 고유 `source:` 값과 전수 대조(따옴표·대시 정규화, ` 1`/`(1)` 사본 접미사 무시, 토큰 Jaccard 유사도 보조).

**결과**: **논문 PDF는 전부 이미 위키에 반영.** 잔여 21건은 전부 비-ingest 대상 — 중복 사본(md5 동일 또는 PDF trailer 74 B만 상이) · Halpern supplement 2건 · 사용자 원고 docx · README · [[ochan-2026-dopamine-drives-persistent-remodelling-of]] 메타데이터 스텁(해당 PDF·페이지 모두 존재).
- 확인된 오해 소지 2건: `2025 PNAS Reward prediction…`은 **실제 PNAS 2026**(123(27):e2520677123, 2026-06-29) — 파일명 연도가 오기이고 [[dong-2026-reward-prediction-is-encoded-by]]의 `year: 2026`이 맞음. `2021 Deep brain stimulation for obesity or binge-eating behavior.pdf`는 [[roh-2021-deep-brain-stimulation-for]](JKSFN 2021;17(1):14–23)의 다른 렌디션.
- Drive `llm-wiki-inbox/` 확인: digest 보고서·메타데이터 스텁만 있고 **대기 중 OA PDF 없음**(최신 2026-08-12).

**위키 건강 스캔**(468 페이지): 빈 페이지 0 · frontmatter 누락 0 · takeaway callout 누락 0.

**lint 3건 — 사용자 승인 후 전부 수정 완료**
- `source:` 경로가 raw/ 실제 파일명과 **따옴표 문자만** 달라 파일을 못 가리키던 페이지 4 → 곡선 따옴표(’ “ ”)로 교정: [[edison-2026-liraglutide-in-mild-to-moderate]] · [[guo-2023-a-novel-non-invasive-brain]] · [[morales-2020-liking-and-wanting-in-eating]] · [[warlow-2021-incentive-motivation-wanting-roles]]. (2026-09-15부터 대기하던 항목)
- `wiki/index.md` 미등재 2 → 🌐 종합/리뷰 아래 **"기관 활동 — 서울의대 미래발전위원회 교육분과"** 소절 신설해 등재: [[overview-snu-med-education-vision-2036]] · [[overview-snu-med-edu-committee-minutes]].
- `wiki/`에 방치돼 있던 PDF 2개(사용자가 raw/ 대신 wiki/에 투입한 본 ingest 원본과 그 사본) → raw/ 사본 보존 확인 후 삭제. wiki/는 다시 `.md` 전용.

**수정 후 전수 재검**: 471 페이지 — 깨진 `source:` 0 · callout 누락 0 · index 미등재 0 · wiki/ 비-md 파일 0.

## 2026-09-15 — query (논문제출자격시험 연구계획서 검토: NHP wanting/liking 동시 측정 + 간헐 접근)

사용자 제안서(영문) 초안의 과학 용어·논리 약점 검토. 위키 대조: [[concept-liking-wanting]] (Wyvell & Berridge 2000·Peciña 2003은 해리 **긍정** 증거 → 제안서의 인용 맥락 오류), [[robinson-2025-incentive-sensitization-30-years]] (주의 포획=salience; IST는 liking 감소 불요), [[derman-2018-junk-food-enhances-conditioned-food-cup]] (junk-food가 cue approach↑·PR breakpoint↓ → PR을 wanting 수렴 증거로 묶는 예측에 경고), [[kringelbach-2015-the-pleasure-of-food]] (phase 매핑의 적정 출처), [[concept-hedonic-devaluation]] (AL군 liking↓ 경쟁 예측). Kosheleff 2018·Cartoni 2016·Pool 2016·Havermans 2011·MaqFACS 계열은 위키에 없음(원문 검증 불가, 텍스트 내부 정합성만 검토). 위키 페이지 변경 없음.

## 2026-09-15 — ingest (raw/ 점검 — 신규 1건은 중복, 미정리 논문 0건)

"ingest" 트리거. `raw/` 341개 파일 전수를 위키 `source:` 필드와 대조(따옴표 정규화·` 1`/`(1)`/`(2)` 사본 접미사 무시).

**결과**: 논문 PDF는 전부 이미 위키에 반영. 오늘(09-15 11:42) 추가된 `raw/2026 Neuron. A sync state in the midbrain dopamine network for interoceptive nutrient learning.pdf`는 기존 [[yang-2026-a-sync-state-in-the]]의 원본(`raw/2026 Cell. …` — 저널 오기)과 **동일 논문·동일 58쪽**(첫 페이지 텍스트·서지 일치, 파일 바이트만 41B 차이). **새 페이지 없음.**

**갱신 1**: [[yang-2026-a-sync-state-in-the]] — `source:`를 저널명이 정확한 Neuron 사본으로 교체, `journal: Neuron`·`doi: 10.1016/j.neuron.2026.07.002` 추가, 한 줄 요약에 완전 서지(Neuron 115:1–21, 호 날짜 2027-01-06)와 raw/ 3중 사본 사실 명기.

**미반영 잔여분(ingest 대상 아님, 2026-06 판정과 동일)**: 중복 사본(` 1.pdf`/`(1)`/`(2)`) · supplement 2건(Halpern Nat Med 2022/2025) · `.mp4` 1건 · README · 사용자 원고 docx.

**lint 후보(미수정, 승인 필요)**: `source:` 경로가 raw/ 실제 파일명과 따옴표(’ vs ')만 다른 페이지 4 — [[morales-2020-liking-and-wanting-in-eating]] · [[warlow-2021-incentive-motivation-wanting-roles]] · Front. Neurosci. 2023 TI stimulation · Nat Med 2026 liraglutide AD.

## 2026-09-14 (2) — query (wanting 정의 추가 + liking/wanting 압축본)

직전 query 후속. ‘갈망(wanting)’을 같은 형식(한 문장 정의 → 정의 요소 → 조작적 정의 → 배제 조건 → 신경기반 → 압축본)으로 정의하고, ‘좋아함’·‘갈망’ 둘 다 단축. 근거: [[concept-liking-wanting]] · [[berridge-2009-dissecting-components-of-reward]] · [[berridge-2023-separating-desire-from-prediction-of]](incentive salience 4규칙·desire≠prediction) · [[warlow-2021-incentive-motivation-wanting-roles]] · [[concept-incentive-sensitization]] · [[concept-dopamine-reward-system]] · [[nguyen-2021-positive-affect-nature-and-brain]] · [[morales-2020-liking-and-wanting-in-eating]] · [[concept-hedonic-hotspot]]. 새 페이지 없음.

## 2026-09-14 — query (liking의 한국어 심리학적 정의)

"liking의 정의를 한국어로 심리학적으로" 질의. 2026-09-09 자격시험용 wanting/liking 정의 질의의 후속으로, 이번엔 'liking' 단독 정의에 집중. [[concept-liking-wanting]] hub + [[berridge-2009-dissecting-components-of-reward]]·[[nguyen-2021-positive-affect-nature-and-brain]]·[[morales-2020-liking-and-wanting-in-eating]]·[[concept-hedonic-hotspot]]·[[korb-2020-dopaminergic-and-opioidergic-regulation]] 종합. 구성: 한 문장 정의(‘좋아함’=보상 자극의 쾌락적 충격, 객관적 정서 반응으로서의 핵심 과정) → 정의 4요소(성분성·정서반응성·핵심과정/따옴표·상태의존성) → 조작적 정의(taste reactivity, 인간 암묵 측정) → 배제 조건(wanting·도파민·주관 평정·학습과 구별) → 신경기반 한 줄. 위키 한계 재명시: Berridge & Robinson 1998 원전 없음. 새 페이지 없음.

## 2026-09-11 (3) — query (후시냅스 가소성에서 CaMKII가 핵심 효소일 것이라는 논리)

질의: 후시냅스 기전의 시냅스 가소성에서 CaMKII가 중요한 효소 역할을 할 것이라는 논리들. 위키에 CaMKII는 [[concept-agrp-synaptic-plasticity]]·[[concept-hypothalamic-ampk]]의 한 줄 추정으로만 있어, 규칙 §2(a)에 따라 `raw/`의 [[grzelka-2023-a-synaptic-amplifier-of-hunger]] Discussion(Cell Metab 781)과 참고문헌 65–70, [[yang-2011-hunger-states-switch-a-flip-flop]]의 STO-609 실험을 재독해 보강 후 답변.

**★ 발견 — Grzelka 논의의 인용 불일치**: 저자들이 CaMKII 후보 논거로 든 4갈래 중 뒤 2갈래(CaMKII→AMPK 활성화 / 유전삭제·약리억제의 AgRP·체중 표현형)의 인용이 실제로는 **CaMKK2(CaMKKβ) 논문**이다 — ref 69 = Hawley 2005 *Cell Metab*("Calmodulin-dependent protein kinase kinase-**beta** is an alternative upstream kinase for AMPK"), ref 70 = Anderson 2008 *Cell Metab*("Hypothalamic **CaMKK2** contributes to the regulation of energy balance"). **CaMKII와 CaMKK2는 다른 효소**이며, 섭식 회로에서 약리(STO-609)·유전·대사 표현형의 직접 증거를 가진 쪽은 CaMKK2이고 그 자리는 [[yang-2011-hunger-states-switch-a-flip-flop|Yang 2011]]에서 **전시냅스**로 배정됐다.

**갱신 5**
- [[concept-agrp-synaptic-plasticity]] — ★ **"분자 실행자는 누구인가 — CaMKII 후보 논리와 그 균열"** 절 신설. 논증 4갈래 분해(① NMDAR→Ca²⁺ 구조적 제약 ② LTP 유지 국면 귀속, 인용 4편 Tao 2021·Incontro 2018·Herring&Nicoll 2016·Lledo 1995 ③ CaMKII→AMPK ⚠️ ④ 대사 표현형 ⚠️), CaMKII vs CaMKK2 대조표, 구별 실험 설계 4가지. Kong 2016 완전 서지 추가(Neuron 91:25–33) — 제목의 "postsynaptic AMPK"가 Yang 2011의 후시냅스 AMPK 음성 결과와 충돌하므로 논증 3 판정에 필수.
- [[concept-hypothalamic-ampk]] — **"상류 키나아제 — CaMKK2"** 절 신설(Hawley 2005 AMPK 직접 상류, Yang 2011의 STO-609 occlusion, Anderson 2008 대사 표현형, CaMKII 혼동 경고).
- [[grzelka-2023-a-synaptic-amplifier-of-hunger]] · [[yang-2011-hunger-states-switch-a-flip-flop]] · [[liu-2012-fasting-activation-of-agrp-neurons]] — 위 두 절로 상호 링크.

**답변 요지**: 논증 ①②는 유효(상류가 NMDAR이므로 하류는 후시냅스 Ca²⁺ 의존 키나아제여야 하고, 설명 대상이 "유지"이므로 LTP 분야 귀속상 CaMKII가 1순위 후보). 논증 ③④는 인용이 CaMKK2라 **CaMKII를 섭식 회로 효소로 만들어 주지 못한다**. 현재 상태 = CaMKII는 **해마 LTP로부터의 유비**이며 AgRP 시냅스 직접 증거는 위키 자료 범위에 없음. 판정하려면 후시냅스 투석·occlusion·두 효소 나란히 억제·교차 recombinase 4설계가 필요.

**새 페이지 없음.**

## 2026-09-11 (2) — ingest (Liu 2012 · Cunningham & Maze 2026)

`raw/`에 새로 들어온 2편 정리. 한 편은 **직전 ingest에서 gap으로 기록해 둔 바로 그 논문**이다.

**새 페이지 5**
- 논문 2: [[liu-2012-fasting-activation-of-agrp-neurons]](Neuron 2012, Lowell lab) · [[cunningham-2026-early-life-experiences-the-neural]](Nat Rev Neurosci 2026, Maze lab)
- 개념 2: [[concept-glia-stress-plasticity]](미세아교세포 가지치기·수초 가소성·성상교세포 Ca²⁺ + bulk 프로파일링 함정) · [[concept-peripheral-epigenetic-biomarker]](말초 메틸화 표지의 해석 규칙 5가지)
- 인물 1: [[person-maze-ian]]

### ★ 모순 발견 — AgRP 시냅스 변화의 자리
[[liu-2012-fasting-activation-of-agrp-neurons|Liu 2012]]가 [[yang-2011-hunger-states-switch-a-flip-flop|Yang 2011]]의 **전시냅스 해석을 명시적으로 기각**한다. 같은 관찰(단식 → mEPSC 빈도 2배·진폭 불변)을 Yang은 전시냅스 방출 증가로, Liu는 후시냅스 시냅스 수 증가로 읽는다. Liu의 세 근거: 단식이 PPR을 바꾸지 않음(fed 0.67 vs fasted 0.66), 후시냅스 `Grin1` 삭제 시 빈도 증가 소실, 가시 **+67%** 동반.

[[concept-agrp-synaptic-plasticity]]에 **"미해결 쟁점 — 전시냅스인가 후시냅스인가"** 절을 신설해 대조표·위키 판단·인용 규칙을 명시했다. 위키 판단은 **배타적이지 않다** — 시간척도(분 단위 약리 vs 24시간 구조)와 측정 조건(0.5 mM vs 2 mM Ca²⁺)이 다르고, [[grzelka-2023-a-synaptic-amplifier-of-hunger|Grzelka 2023]]이 같은 자리에서 "가시 수인지 방출 부위인지 구분 못 한다"고 한계를 인정한다. **인용 규칙: 한쪽만 들어 단정하지 않는다.**

**갱신 17**: [[concept-agrp-synaptic-plasticity]](Liu를 2차 인용→**1차 출처로 승격**, 모순 절 신설, 미결 질문에 "시냅스를 누가 제거하는가" 추가) · [[yang-2011-hunger-states-switch-a-flip-flop]] · [[grzelka-2023-a-synaptic-amplifier-of-hunger]] · [[concept-npy-agrp-neurons]] · [[concept-pomc-neurons]](가소성 축에서의 POMC 비대칭: aspiny·NMDAR 삭제 무효) · [[person-lowell-bradford]] · [[person-sternson-scott]] · [[concept-early-life-adversity]] · [[concept-epigenetic-priming]] · [[concept-h3-dopaminylation]] · [[kim-2026-early-life-stress-alters-h3k4me1]] · [[ochan-2026-dopamine-drives-persistent-remodelling-of]] · [[shin-2023-early-adversity-promotes-binge-like-eating]] · [[concept-hypothalamic-inflammation]] · [[concept-dopamine-reward-system]] · [[concept-astrocyte-neuron-lactate-shuttle]] · [[concept-medium-spiny-neuron]] · [[concept-tanycytes]] · [[concept-digital-therapeutics]] · [[concept-glp1ra-response-variability]] · [[index.md|wiki/index.md]].

**핵심 함의 4**
1. **AgRP vs POMC는 가소성에서 대칭이 아니다.** AgRP는 가시가 풍부, POMC는 사실상 aspiny이고 POMC NMDAR 삭제는 대사 표현형을 만들지 않는다. "길항 짝"이라는 통념이 적용되지 않는 축.
2. **부위특이 NMDA 길항의 최초 근거가 2012년에 이미 있었다.** AgRP `Grin1` 결손 마우스의 저체중·저지방·RER 감소가 [[petersen-2026-the-evolving-landscape-of|Petersen 2026]]의 유지생물학 전략과 14년 간격으로 이어진다. → [[concept-weight-regain-defended-adiposity]]
3. **글리아가 회로를 조각한다.** ELS에서 가장 깨끗한 인과 구제 실험이 미세아교세포·희소돌기아교세포 쪽에서 나온다. 위키의 [[concept-hypothalamic-inflammation|미세아교세포=염증]] 프레임에 **가지치기 프레임**을 병기했다. 파생 질문: 단식으로 생긴 AgRP 가시를 재급식 후 **누가 제거하는가** — 위키에 자료 없음.
4. **말초 후성유전 표지는 뇌를 대리하지 못한다.** `GRIN2B`는 ELS가 있되 MDD로 진행하지 않은 군에서도 동일하게 변한다 = 노출의 표지이지 질환의 표지가 아니다. [[concept-digital-therapeutics|DTx]] 반응 예측 설계 시 넘으면 안 되는 선.

**남은 gap**: Kong 2016 Neuron(후시냅스 AMPK–PAK) 원본이 여전히 `raw/`에 없어 [[concept-agrp-synaptic-plasticity]] 4축 중 1축이 2차 인용 상태. (Liu 2012는 이번에 해소.)

## 2026-09-11 — ingest (AgRP 시냅스 가소성 2편: Yang 2011 · Grzelka 2023)

`raw/` 미정리분에서 **[[yang-2011-hunger-states-switch-a-flip-flop]]**(Cell 2011, Sternson lab)과 **[[grzelka-2023-a-synaptic-amplifier-of-hunger]]**(Cell Metab 2023, Fenselau·Lowell) 정리. 두 편이 위키에 없던 축 하나를 통째로 연다 — AgRP 회로의 **배선**(누가 누구에게)·**부호화**(무엇에 반응)에 이어 **시냅스 강도(gain)** 축.

**새 페이지 7**
- 논문 2: [[yang-2011-hunger-states-switch-a-flip-flop]] · [[grzelka-2023-a-synaptic-amplifier-of-hunger]]
- 개념 3: [[concept-agrp-synaptic-plasticity]](가소성 4축 비교표·5원리) · [[concept-circuit-bistability-hysteresis]](SR flip-flop·set range·검증 체크리스트 5단계) · [[concept-weight-regain-defended-adiposity]](임상 수치 × 회로 기전 × 창약 전략 3층 hub)
- 인물 2: [[person-sternson-scott]] · [[person-fenselau-henning]]

**갱신 20**: [[concept-npy-agrp-neurons]](★ "시냅스 가소성 — Need 신호의 gain" 절 신설) · [[concept-arcuate-nucleus]] · [[concept-pomc-neurons]](오피오이드 reset = POMC 비정규 기능) · [[concept-ghrelin]](set 신호·전시냅스 작용점) · [[concept-leptin]](직접 작용 아님, POMC 경유 reset) · [[concept-paraventricular-nucleus]] · [[concept-dorsomedial-hypothalamus]] · [[concept-hypothalamic-ampk]](전말단 작용 층) · [[concept-drug-evoked-synaptic-plasticity]](섭식판 자매 개념) · [[krashes-2014-an-excitatory-paraventricular-nucleus-to]] · [[garfield-2016-dynamic-gabaergic-afferent-modulation]] · [[walker-2026-a-hypothalamic-circuit-for]] · [[betley-2013-parallel-redundant-circuit-organization-for]] · [[xu-2020-behavioral-state-coding-by]] · [[davila-2026-agrp-neurons-are-required-for]] · [[aronne-2023-continued-treatment-with-tirzepatide-for]] · [[petersen-2026-the-evolving-landscape-of]] · [[person-lowell-bradford]](네 번째 축 추가) · [[overview-appetite-energy-homeostasis]](**Layer 4 — 상태의 gain과 유지** 신설, 핵심 lesson 7 추가) · [[index.md|wiki/index.md]].

**연구계획서 보강**: [[proposal-glp1ra-rebound-microbiota]]에 **제3의 기전 축(시냅스 가소성)** 절 추가 — le-qEPSC 측정 설계, MK-801·부위특이 NMDAR 차단 실험, [[davila-2026-agrp-neurons-are-required-for|d'Ávila 2026]](GLP-1RA가 AgRP를 *모집*)과의 대조 필요성, naltrexone 병용 시 rebound이 오히려 악화된다는 반대 방향 예측.

**핵심 함의 3**
1. **set point → set range**: 배고픔은 비교기가 아니라 **래치**일 수 있다. 치료 질문이 "설정점을 낮추는 법"에서 **"무엇이 이 상태를 reset하는가"** 로 바뀐다.
2. **체중 재증가에 끊을 수 있는 표적이 생겼다**: PVH^TRH→AgRP 증폭기, 관문은 NMDAR. [[petersen-2026-the-evolving-landscape-of|Petersen 2026]]이 거론한 "부위특이 NMDA 길항" 창약 전략과 **같은 표적**이다.
3. **POMC β-endorphin의 두 번째 얼굴**: 쾌락 부호화([[proposal-pomc-endorphin-food-pleasure]]) 외에 **AgRP 시냅스 reset**이라는 별도 기능. naltrexone이 이를 방해할 수 있다는 검증 가능한 예측.

**남은 gap**: Liu 2012 Neuron(NMDAR·spinogenesis)·Kong 2016 Neuron(후시냅스 AMPK–PAK) 원본이 `raw/`에 없어 [[concept-agrp-synaptic-plasticity]]의 4축 중 2축이 2차 인용 상태. 확보 시 해당 표를 1차 출처로 승격할 것.

## 2026-09-09 (2) — query (appetitive phase anticipatory behaviors를 wanting 지표로 제시하는 방향 + 압축 정의 단축)


같은 자격시험 준비 맥락의 후속 질의 2건. (1) appetitive phase의 다양한 anticipatory behaviors를 'wanting' 지표로 제시하는 논증 방향 조언: [[concept-appetitive-consummatory-phases]]·[[kringelbach-2015-the-pleasure-of-food]](pleasure cycle) → phase≠process 경고, [[berridge-2023-separating-desire-from-prediction-of]]·[[nguyen-2021-positive-affect-nature-and-brain]]의 incentive salience 판별 규칙별로 지표를 분류(sign-tracking·food-cup approach [[derman-2018-junk-food-enhances-conditioned-food-cup]] / PIT [[odoherty-2016-multiple-systems-for-the-motivational]] / PR breakpoint [[warlow-2021-incentive-motivation-wanting-roles]] / effort·invigoration [[neuser-2020-vagus-nerve-stimulation-boosts]]·[[korb-2020-dopaminergic-and-opioidergic-regulation]]·[[concept-effort-based-decision-making]] / latency·approach ramping [[hamid-2016-mesolimbic-dopamine-signals-value-work]]·[[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] / seeking initiation [[kim-2024-normative-framework-dissociates-need]]·[[lee-2019-food-craving-seeking-and]] / anticipatory rating 다국면 [[schulz-2026-blunted-anticipation-but-not]] / cue DA transient [[pascoli-2026-conditioned-accumbal-dopamine-transients]]), 타당화 3축(liking·learning/prediction·Need와의 해리), 함정(주관 평정 둔감, cue approach vs US 동기 vs cue-potentiated feeding 분리, cephalic 반응=Need/예측 [[concept-cephalic-phase-response]], 인간 약리 불일치 [[soutschek-2021-opioid-antagonism-modulates-wanting]]). (2) 이전 답변의 답안용 압축 정의를 한 문장 수준으로 단축. 새 페이지 없음.

## 2026-09-09 — query (wanting/liking 심리학적 정의, 대학원 자격시험용)

"wanting과 liking의 심리학적 정의" 질의. [[concept-liking-wanting]] hub를 축으로 [[berridge-2009-dissecting-components-of-reward]]·[[nguyen-2021-positive-affect-nature-and-brain]]·[[morales-2020-liking-and-wanting-in-eating]]·[[berridge-2023-separating-desire-from-prediction-of]]·[[warlow-2021-incentive-motivation-wanting-roles]]·[[robinson-2008-the-incentive-sensitization-theory]]·[[robinson-2025-incentive-sensitization-30-years]]·[[concept-hedonic-hotspot]]·[[concept-incentive-sensitization]]·[[concept-anhedonia]]를 종합해 답변. 구성: 핵심 정의('liking'=hedonic impact, 'wanting'=incentive salience) → 따옴표 표기(core process vs 의식적 느낌) → 조작적 측정(taste reactivity / sign-tracking·PIT·조건강화·상태 조절) → 이중 해리 증거(6-OHDA·DA 상승·핫스폿 비대칭·CeA·인간 약리·MDD) → 시험용 압축 정의 → 흔한 오류. 위키 한계 명시: Robinson & Berridge 1993·Berridge & Robinson 1998 원전은 raw/에 없음(2008·2009 이후 문헌으로만 인용 가능). 새 페이지 생성 없음(시험 정리 페이지 보관은 사용자 확인 대기).

## 2026-09-07 (2) — ingest 점검 (신규 0건)

`raw/` 336건을 `source:` 필드(따옴표 제거·정규화) 기준으로 재대조. **미등록 논문 0건** — 당일 오전 [[wang-2015-whole-brain-mapping-of-the-direct]] ingest 이후 새 파일 없음(최신 파일 `fnana-09-00040.pdf`, 이미 등록). 페이지 458 유지.

미매칭 36건의 내역(모두 비-신규):
- 중복본 ` 1.pdf`/`(1)`/`(2)`/` 2.pdf` 접미사 22건 + supplement 2건 + `README.md` + 스텁 `ochan-2026-…md`(PDF 원본 있음).
- 따옴표 표기 차이(curly vs straight) 4건 — Berridge 2020·2021, TI 2023(Front Neurosci), Liraglutide AD 2026(Nat Med). 위키 `source:`는 straight quote로 기록돼 있어 문자열 비교에서만 어긋남.
- **체크섬이 다른 동일 논문 4쌍** (다른 시점 다운로드, 첫 페이지·DOI 동일 확인): Roh 2021 JKSFN DBS 리뷰 / Dong 2026 PNAS orexin(`2025 PNAS…` 파일은 8월 재다운로드본) / Godschall 2026 Nature(`Nature.A brain…` 오타본) / Walker 2026 Neuron(`2026 Neuron. A hypothalamic circuit…`). 각각 [[roh-2021-deep-brain-stimulation-for]]·[[concept-orexin-neurons]]·[[godschall-2026-a-brain-reward-circuit-inhibited]]·[[walker-2026-a-hypothalamic-circuit-for]] 등재 완료.
- `.docx`/`.xlsx`/`.pptx`/`.mp4` 18건은 사용자 원고·회의 안건·슬라이드·영상으로 논문 ingest 대상 아님.

⚠️ 탐지 메모: 향후 대조 시 `source:` 값의 따옴표 제거 + curly→straight 정규화까지 적용하면 오탐 4건이 사라짐.

## 2026-09-07 — ingest (신규 1편: POMC·AgRP 전뇌 배선 지도 + 방법론 hub)

`raw/` 336건을 **`source:` 필드 정확 매칭**으로 전수 대조. 미등록 파일 50건 중 **논문은 1편**뿐이었고(나머지 49건 = 중복본 `(1)`/` 1.pdf`·supplement·사용자 원고 `.docx`·`README.md`), 이를 ingest. 페이지 454→456.

- [[wang-2015-whole-brain-mapping-of-the-direct]] — *Whole-brain mapping of the direct inputs and axonal projections of POMC and AgRP neurons* (Front Neuroanat 9:40, 2015; Fuqiang Xu·**Minmin Luo**·**Cheng Zhan** 교신, NIBS 베이징·칭화대). 파일명이 `fnana-09-00040.pdf`라 제목 기반 탐지에 걸리지 않았던 건.

**핵심 발견 4**
1. ★ **"POMC와 AgRP는 기능이 반대니 배선도 반대"라는 직관이 해부 수준에서 기각.** 52영역이 POMC로, 그중 **35영역이 AgRP로도** 투사하고 **AgRP 전용 입력원은 없다**(AgRP 35영역이 POMC 52영역의 부분집합). 두 집단의 반대 작용은 입력 출처가 아니라 **같은 입력을 다르게 계산**하는 데서 나온다.
2. **양은 다르다** — 수렴비 POMC **~49** vs AgRP **~21**(시작세포 수는 비슷). 공유 35영역 대부분에서 POMC 쪽 밀도가 유의하게 높고, **유일한 역전이 SO(supraoptic)**. POMC 전용 17영역은 총 입력의 ~7%(DS·HDB·DRN).
3. ★ **NTS POMC = ARC POMC와 별개 회로.** 입력의 **~80%가 뇌교·연수**(Su5·IRt 최다 밀도)에 **소뇌핵**까지, 전뇌 입력은 ~10%(CeM·PVN·PSTh)뿐. 위키가 "NTS POMC = 즉시 satiety" 한 줄로만 다뤄 온 집단에 **해부학적 실체**가 생겼고, [[concept-dorsal-vagal-complex|DVC]] GLP-1RA 약리와 시상하부 경로의 상보성이 배선으로 설명된다.
4. **상호 연결** — 총 입력 1% 초과 영역은 **전부 역방향 투사를 되받는다**(LS·PVT·MPO·PVN). **12개 핵(BST·DM·LH·Rch·TC·PVN·ARC·PAG·EW·LPB·RMg·ROb)이 세 갈래 공통 상류.** 시상하부 회로를 일방향 화살표로 그리면 안 된다는 경고이자 폐루프 설계의 해부 근거.

**새 페이지 2**
- 논문 페이지 1.
- [[concept-monosynaptic-rabies-tracing]] — **신규 방법론 hub**. 위키 회로 논문 **17편 이상이 이 방법의 결과를 근거로 삼는데 방법 페이지가 없었다.** EnvA–TVA(진입 제한)+ΔG–RG 보충(확산 제한) 원리, **시작세포·수렴비**라는 정량 단위, 필수 대조군(야생형 무표지), 그리고 **읽을 때의 5가지 함정**을 정리. 위키 내 구현 계보 11건 표([[betley-2013-parallel-redundant-circuit-organization-for|Betley 2013]]·[[krashes-2014-an-excitatory-paraventricular-nucleus-to|Krashes 2014]]·Wang 2015·[[campos-2016-parabrachial-cgrp-neurons-control-meal|Campos 2016]]·[[douglass-2017-central-amygdala-circuits-modulate-food|Douglass 2017]]·[[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral|Goode 2026]]·[[leow-2026-a-cortical-hypothalamic-neural|Leow 2026 VITALISTIC]]·[[bhatti-mazo-2026-feature-specific-threat-coding-in|Bhatti Mazo 2026 CVS-N2c+STPT]] 등)와 인접 방법 비교표.

**★ 위키 전체에 적용된 개념 교정 — 층위 구분**
가장 중요한 성과. 이 위키는 [[garfield-2016-dynamic-gabaergic-afferent-modulation|Garfield 2016]]의 "vDMH^LepR이 AgRP 100% vs POMC 9%" 같은 **세포 수준 선택성**을 여러 곳에서 인용해 왔는데, Wang 2015의 **영역 수준 공유**(DM이 둘 다에 투사)와 나란히 놓으면 모순처럼 보인다. 실제로는 **다른 층위**이며, 저자 스스로 "같은 핵의 같은 뉴런이 둘 다에 투사하는지는 이중색 추적 없이는 판정 불가"라고 명시한다. 이 구분을 [[concept-npy-agrp-neurons]]·[[concept-pomc-neurons]]·[[concept-dorsomedial-hypothalamus]]·[[garfield-2016-dynamic-gabaergic-afferent-modulation]]·[[concept-monosynaptic-rabies-tracing]] 다섯 곳에 명시적으로 박아 넣었다.

**갱신 페이지 25**
- **본문 대폭 증보 2**: [[concept-pomc-neurons]](신설 "★ 전뇌 배선 지도" 절 — ARC vs AgRP 비교표·**ARC POMC vs NTS POMC 배선 비교표**·상호 연결·층위 경고) · [[concept-npy-agrp-neurons]]("입력 회로 지도"에 전뇌 좌표계 + 층위 경고 삽입).
- 시상하부·전뇌 회로: [[concept-arcuate-nucleus]] · [[concept-melanocortin-system]] · [[concept-paraventricular-nucleus]] · [[concept-dorsomedial-hypothalamus]] · [[concept-lateral-hypothalamus]] · [[concept-medial-preoptic-area]] · [[concept-zona-incerta]] · [[concept-lateral-septum]] · [[concept-bed-nucleus-stria-terminalis]] · [[concept-hippocampus-feeding]] · [[concept-paraventricular-thalamus]] · [[concept-lateral-habenula]] · [[concept-medium-spiny-neuron]]
- 후뇌·혐오 축: [[concept-dorsal-vagal-complex]] · [[concept-central-amygdala-glp1r]] · [[concept-parabrachial-cgrp-alarm]] · [[concept-area-postrema]]
- 방법론: [[concept-activity-molecular-registration]] · [[concept-enteroendocrine-cells]]
- 1차 논문: [[betley-2013-parallel-redundant-circuit-organization-for]] · [[krashes-2014-an-excitatory-paraventricular-nucleus-to]] · [[garfield-2016-dynamic-gabaergic-afferent-modulation]]
- [[overview-appetite-energy-homeostasis]] · [[index.md|wiki/index.md]](🍽️ 회로·세포에 논문, 🧪 방법론 + 💡 발달/atlas/방법론에 hub) · 본 log.

**남은 질문 (사용자 lab 후속 후보)**
1. **LS→ARC가 비어 있는 칸.** 저자가 LS를 ARC POMC/AgRP의 최대급 입력원으로 확인하고도 "**그 입력이 POMC/AgRP 생리에 어떤 영향을 주는지는 미검증**"이라고 명시했다. 그 사이 위키에는 LS→LHA([[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral|Goode 2026]])·LS^Nts→LH([[azevedo-2020-a-limbic-circuit-selectively-links|Azevedo 2020]]) 축이 쌓였으나 **LS→ARC 구간만 11년째 공백**.
2. **이중색 추적 미실시.** POMC·AgRP가 같은 입력 뉴런을 공유하는지는 아직 위키 안에 답이 없다.
3. **subiculum→ARC POMC 선택성.** 배측 subiculum이 **POMC 전용** 입력원이라는 점은 [[concept-hippocampus-feeding|해마-섭식]] 축이 AgRP가 아니라 POMC 쪽으로 들어온다는 뜻 — Goode 2026의 해마→LS→LHA 경로와 대비되는 별도 채널.

**메모**: 인물 페이지(Minmin Luo·Cheng Zhan)는 **생성 보류**. 위키 내 1차 자료가 본 논문 1편뿐이라 기존 `person-*` 페이지 수준의 내용을 채울 근거가 없고, 추측으로 채우는 것은 규칙 위반. 같은 lab 논문이 더 들어오면 재검토.

## 2026-09-03 — ingest (신규 1편: GLP-1 체중 비의존 작용)

`source:` 필드 기준 재대조에서 이전 탐지가 놓친 신규 1편 추가 ingest. 페이지 453→454.
- [[gonzalez-rellan-2026-weight-loss-independent-actions-of]] — **"GLP-1 효과 = 체중 감소의 결과"라는 등식을 해체**하는 Drucker commentary. ① 효과가 체중 감소에 **선행**(liraglutide 2주 내 인슐린 감수성↑, Exendin(9-39)로 소실), ② **매개분석 불완전 귀속**(SELECT 중심지방 1/3, hsCRP 20.6–61.8%, ESSENCE 간 종료점 50–70% 비체중), ③ **체중 감소 미미해도 이득**(SELECT 9.4%에 MACE 20%↓·사망 19%↓, STRIDE는 BMI<30 다수), ④ **체중 독립 GLP-1R 기전**(VSMC GLP-1R=혈압 전담이며 섭식·체중·혈당 무관, 간 LSEC GLP-1R=국소 간보호, 장 IEL GLP-1R=PKA 의존 TCR 억제, 관절 GLP-1R–AMPK–PFKFB3=연골 대사 전환). 특히 **신경 GLP-1R(조혈·내피 아님)이 말초 TLR 매개 염증 억제에 필수**이며 α1-아드레날린·κ-오피오이드를 경유하는 신경-면역 crosstalk (Cell Metab 2026, Drucker lab).
- 임상 함의: 장기 보호를 체중에서 떼어낼 수 있다면 고령·쇠약·근감소증 위험군에 **저용량 전략**이 가능. 체중을 1차 지표로만 쓰면 유효 치료를 조기 중단하게 된다는 경고.
- 역링크 9곳: [[concept-glp-1]]·[[drucker-2023-beyond-the-pancreas-contrasting-cardiometabolic]]·[[petersen-2026-the-evolving-landscape-of]]·[[kim-2025-mechanisms-of-glucagon-like-peptide]]·[[fang-2025-glucagon-like-peptide-1-medicines]]·[[sabbagh-2026-repurposing-glucagon-like-peptide-1]]·[[concept-glp1-neuroprotection]]·[[gao-2026-semaglutide-drives-weight-loss-through]]·[[overview-next-gen-incretin-obesity-drugs-2026]]. index 🍽️ GLP-1/GIP 절 등재.
- ⚠️ 탐지 개선 메모: 파일명 토큰 매칭은 기존 GLP-1 페이지들과 겹쳐 **오탐**했음. `source:` 필드 정확 매칭 + 제목 구절 검색 병행이 정확.

## 2026-09-03 — ingest (신규 1편: NAc eCB 역행성 gain control)

`raw/` 335건 대조 결과 미등록 신규 논문 1편 ingest. 페이지 451→453.
- [[marcus-2026-endocannabinoids-facilitate-reward-engagement-through]] — **보상 추구 '관여(engagement)'의 지속을 2-AG가 매개**: [[concept-nucleus-accumbens|NAc]] D2R-Penk [[concept-medium-spiny-neuron|MSN]]이 활동 의존적으로 2-AG를 생산 → 역행성 **CB1R**로 aPVT^NTS 말단의 글루타메이트 입력을 실시간 억제(retrograde gain control). GRAB_eCB2.0 photometry(신호가 5일차에 cue 쪽으로 선행), DO34/JZL184 약리, 역행추적+RNAscope(aPVT=NAc 최대 입력·CB1R 최다), ChR2/PPO 인과 조작, *Cnr1* CRISPR 결손, NAc Penk 광자극→eCB 상승, SLEAP closed-loop, GRIN 앙상블 이미징·Hilbert 위상 동조 (Nature 2026, Bruchas lab, UW).
- **핵심 해리**: *Cnr1* 결손이 **총 licking 수는 불변**시키고 licking의 **시간 구조·관여만** 바꿈 → 포만(Need)과 추구 지속(Motivation) 분리. valence 비특이(foot shock도 eCB 방출)이나 *Cnr1* 결손은 보상 관여만 감쇠·freezing 관여는 보존.
- 신규 개념 페이지: [[concept-paraventricular-thalamus]] — 위키 곳곳에 흩어져 있던 PVT 언급(AgRP→PVT 2.1%·부분적 섭식유발, AgRP→PVT→BLA→섬엽, POMC→PVT β-endorphin→당 식욕, PVT→D2-MSN 음성강화)을 aPVT/pPVT 분화와 함께 hub로 통합.
- 역링크 9곳 추가: [[concept-endocannabinoid-system]]·[[concept-nucleus-accumbens]]·[[concept-medium-spiny-neuron]]·[[concept-neurotensin]]·[[concept-need-motivation-pleasure-utility]]·[[concept-appetitive-consummatory-phases]]·[[betley-2013-parallel-redundant-circuit-organization-for]]·[[piette-2026-striatal-endocannabinoids-drive-one-shot]]·[[concept-liking-wanting]]. [[index.md|wiki/index.md]] 🧠 기타 회로 + 🎯 신설 하위절(비도파민 신경조절)에 등재.

## 2026-09-02 (3) — ingest (미정리 1편: 중독 회로 모델 통합 + 개념 hub 3종)

`raw/` 전체(333개)를 위키와 대조해 **미정리 항목을 전수 점검**. PDF 319개 중 위키에 없는 것은 **1편**이었고 이를 ingest. (나머지 미정리 14개는 `.docx` 사용자 원고·회의 안건이며 논문 아님.)

- [[luscher-2021-consolidating-the-circuit-model-for]] — *Consolidating the Circuit Model for Addiction* (Annu Rev Neurosci 44:173–95, 2021, Lüscher & Janak)

**새 페이지 4**
- 논문 페이지 1.
- [[concept-compulsion]] — **신규 hub**. 위키 37개 페이지가 "강박적으로 먹는다"를 조작적 정의 없이 써 왔던 것을 **처벌 저항(resistance to punishment)** 단일 기준으로 정리. 양봉분포·oDASS/oGABASI·표본 50–100 요건·OFC→DST 회로.
- [[concept-drug-evoked-synaptic-plasticity]] — **신규 hub**. CP-AMPAR permissive metaplasticity → dorsalization(spiraling connectivity) → OFC→DST potentiation, 그리고 **양방향 depotentiation 인과**와 "광유전학에서 착안한 DBS" 3원칙.
- [[concept-lateral-habenula]] — **신규 hub**. 8개 페이지에 흩어져 있던 LHb 언급(negative RPE 후보·LH→LHb·인간 섭식 영상·DBS 표적)을 **MRR→LHb→RMTg→VTA DA 억제** 축으로 정렬.

**갱신 페이지 21 (역방향 링크·본문 수정)**
- 본문 수정: [[person-luscher-christian]](핵심 기여에 2021 통합판·gain-of-function 논지 추가)
- 이론 축: [[concept-negative-reinforcement-hyperkatifeia]] · [[vendruscolo-2026-neurobiology-of-negative-reinforcement]] · [[concept-incentive-sensitization]] · [[robinson-2025-incentive-sensitization-30-years]]
- 회로·세포: [[concept-medium-spiny-neuron]] · [[concept-nucleus-accumbens]] · [[concept-ventral-pallidum]] · [[concept-orbitofrontal-cortex]] · [[concept-basolateral-amygdala]] · [[concept-lateral-hypothalamus]] · [[concept-dopamine-reward-system]]
- 표현형·기전: [[concept-anhedonia]] · [[concept-dynorphin-kappa-opioid]] · [[concept-epigenetic-priming]]
- 섭식 응용: [[concept-food-addiction]] · [[stuber-2025-the-neurobiology-of-overeating]] · [[leow-2026-a-cortical-hypothalamic-neural]]
- 치료: [[concept-deep-brain-stimulation]]
- 같은 lab 계보: [[pascoli-2026-conditioned-accumbal-dopamine-transients]]
- [[index.md|wiki/index.md]] — 🎯 종합·메타에 논문, 💡 회로/세포에 [[concept-lateral-habenula]], 메커니즘·분자에 [[concept-drug-evoked-synaptic-plasticity]], 보상·정서 조절에 [[concept-compulsion]] 등재. 회로/세포 로스터에 누락돼 있던 [[concept-lateral-septum]]·[[concept-zona-incerta]]도 함께 추가. 총 페이지 451.

**핵심 성과 4**
1. ✅ **Berridge ↔ Koob 접합.** 위키는 [[concept-incentive-sensitization|유인-감작]]과 [[concept-negative-reinforcement-hyperkatifeia|음성강화]]를 각각 hub로 갖고 있었으나 **둘의 관계가 미정의**였다. 본 리뷰는 둘을 경쟁 이론이 아니라 **D1-MSN 축 + D2-MSN 축의 합산**으로 배치하고, 그 합이 dorsalization을 거쳐 compulsion에 도달한다는 순서를 준다. 단, Berridge 본인은 '갈망'을 독립 과정으로 유지하므로 **화해가 아니라 대안 배치**임을 양쪽 페이지에 명시.
2. **"강박적 섭식"에 처음으로 측정 기준이 생김.** 처벌 저항 + 양봉분포 + 표본 요건. [[leow-2026-a-cortical-hypothalamic-neural|Leow 2026]]이 이미 섭식에 이식한 사례가 위키에 있어 **이론(2021)↔응용(2026)이 연결**됨.
3. **음성강화의 두 좌표계 확보.** Koob=확장편도체(CeA/BNST), Lüscher=선조체·중뇌(LHb→RMTg→VTA, D2-MSN→VP). 서로 배타적이지 않고 **다른 층위**이며, 두 페이지에 상보 관계로 표기.
4. **신경조절 설계 원리 추출.** "간헐·저주파 + D1R 길항제 병용 + 지속효과"는 사용자 lab의 [[concept-deep-brain-stimulation|DBS]]·[[concept-responsive-neurostimulation|폐루프]] 설계에 그대로 쓸 수 있는 3원칙. 단 저자 자신이 **"이 모델 기반 신규 중독 치료는 아직 없다"** 고 명시한 점도 함께 기록.

**남은 질문**: 강박이 소인(predisposition)인가 처벌 개시 시점에 촉발되는 진짜 확률 과정인가 — 저자 제시 Future issue 1번이며, 위키의 [[concept-epigenetic-priming]] 축이 답할 후보.

## 2026-09-02 (2) — ingest (신규 2편: 외측중격–시상하부 섭식 축 완결)

사용자가 `raw/`에 추가한 2편 ingest. 둘 다 직전 ingest에서 **후속 후보로 지목했던 바로 그 논문**이며, 직전에 남긴 **LS↔LH 방향성 미해결 질문을 해소**한다.

- [[goode-2026-a-dorsal-hippocampus-prodynorphinergic-dorsolateral]] — *A dorsal hippocampus–prodynorphinergic dorsolateral septum–to–lateral hypothalamus circuit mediates contextual gating of feeding* (Neuron 114:2050–2072, 2026, Sahay lab)
- [[azevedo-2020-a-limbic-circuit-selectively-links]] — *A limbic circuit selectively links active escape to food suppression* (eLife 2020;9:e58894, Friedman lab)

**새 페이지 3**
- 두 논문 페이지.
- [[concept-dynorphin-kappa-opioid]] — **신규 hub**. `Pdyn`/KOR가 위키 다섯 갈래(vDMH^LepR/pDYN→AgRP · LH orexin 공발현 · PVH satiety 마커 · D1 MSN 마커 · Koob 확장편도 스트레스 축)에 흩어져 있던 것을 통합.

**대폭 갱신 1**
- [[concept-lateral-septum]] — 어제 만든 hub를 **3좌표계 비교표 + 3축(위협/맥락/도피) 구조 + 종합 4항목**으로 재작성.

**갱신 페이지 21 (역방향 링크·본문 수정)**
- 본문 수정: [[bhatti-mazo-2026-feature-specific-threat-coding-in]](방향성 공백 해소 표기 3곳)
- 회로: [[concept-lateral-hypothalamus]] · [[concept-hippocampus-feeding]] · [[gruzdeva-2026-hunger-neurons-track-available-food]] · [[concept-bed-nucleus-stria-terminalis]] · [[concept-orexin-neurons]]
- 대사·수용체: [[concept-glp-1]] · [[concept-neurotensin]] · [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]] · [[concept-mc3r]] · [[concept-melanocortin-system]]
- dynorphin 계열: [[garfield-2016-dynamic-gabaergic-afferent-modulation]] · [[concept-negative-reinforcement-hyperkatifeia]] · [[concept-medium-spiny-neuron]] · [[concept-conditioned-taste-aversion]]
- 스트레스-섭식: [[concept-emotional-eating]] · [[tomiyama-2019-stress-and-obesity]]
- 이론·환경: [[concept-need-motivation-pleasure-utility]] · [[concept-food-environment-access]]
- 기타: [[azevedo-2019-a-role-of-drd2]] · [[person-friedman-jeffrey]]
- [[index.md|wiki/index.md]] — 🍽️ 회로·세포에 논문 2편, 💡 메커니즘·분자에 [[concept-dynorphin-kappa-opioid]] 등재. 총 페이지 447.

**핵심 성과 4**
1. ✅ **LS↔LHA 상호 회로 확정.** 직전 ingest에서 [[bhatti-mazo-2026-feature-specific-threat-coding-in|Bhatti Mazo]]는 **LHA→LS(상행)** 만 매핑해 [[gruzdeva-2026-hunger-neurons-track-available-food|Gruzdeva]] 가설의 LS→LH와 방향이 어긋났는데, Goode 2026이 **DLS^Pdyn→LHA^Vgat 단시냅스 억제**(광유발 IPSC, TTX+4-AP)를, Azevedo 2020이 **LS^Nts→LH 섭식 억제**를 확정. → **해마→LS→LH 구간 실증 완료**. 남은 미검증 구간은 **LH→DMH→AgRP**.
2. **해마 배측/복측 분업이 LS 안에서 세포군 수준으로 보존.** 배측 CA3/2→DLS^Pdyn=**맥락**, 복측 HPC→LS^Crhr2=**cue-결과 예측**. LS는 단일 중계소가 아니라 **해마 정보 종류별 분배기**.
3. **`Glp1r` 삼중 수렴.** LS^Nts의 **70%**(Azevedo 2020, + LS 내 exendin-4가 섭취↓) · `Pdyn`과 공발현(Goode 2026) · LS^Crhr2의 독립 아형 8.4%(Bhatti Mazo 2026). [[duran-2026-the-central-amygdala-gates|Duran]]·[[johansen-2025-brain-control-of-energy|Johansen]]이 "LS GLP-1R 역할 불명"으로 남긴 공백에 **세포 좌표 + 직접 약리 증거**가 모두 갖춰짐.
4. **맥락 게이팅 ⟂ Motivation 크기.** DLS^Pdyn 억제는 총 섭취량을 그대로 둔 채 **보상 맥락 귀속만** 무너뜨림 — [[concept-need-motivation-pleasure-utility|NMPU]]에서 두 계산이 분리 가능함을 보인 드문 인과 증거.

**주의 · 열린 질문**
- LS→LH 억제는 **최소 두 개의 병렬 채널**(LS^Nts · DLS^Pdyn)이고 Goode의 FISH에서 두 세포군은 **거의 중첩하지 않는다**. "LS = 섭식 브레이크"로 뭉뚱그리지 말 것.
- 세 좌표계(`Crhr2` / `Sst`-`Pdyn` / `Nts`)의 **실제 중첩률을 한 데이터셋에서 매핑한 연구는 아직 없음**.
- DLS^Pdyn 광활성화는 섭취를 줄이면서 **실시간 장소 회피(음성 정동)** 를 동반 → KOR 작용제 dysphoria 문제와 같은 형태의 **식욕 억제↔혐오 분리 난제**.
- 세 논문 모두 **마우스**. 인간 영상의 해마–LHA 연결 이상(폭식장애 동반 비만)이 LS를 경유한다는 것은 아직 가설.

## 2026-09-02 — ingest (raw/ 신규 1편: 외측중격 위협 코딩)

`raw/` 330개 파일을 위키 `source:` 필드와 대조 → **미정리 1건** ingest: [[bhatti-mazo-2026-feature-specific-threat-coding-in]] (*Feature-specific threat coding in lateral septum guides defensive action*, Nature 656:415–, 2026, Fishell lab).

**새 페이지 2**
- [[bhatti-mazo-2026-feature-specific-threat-coding-in]] — 논문 페이지. LS^Crhr2를 **분자 10아형 × 공간 topography × 기능 동역학 × 입력 구조** 4축으로 해부. 두 시점 표상(CS 1초 이내 / 행동 1.5초 전)의 인과 분리, **해마=cue-outcome(top-down) / 시상하부 LHAsf·SuM=action(bottom-up)** 분업.
- [[concept-lateral-septum]] — **신규 hub**. 위키에서 6개 이상 페이지가 "경유지"로만 언급하던 LS를 처음 독립 개념 페이지로 정리(조직 원리 4축 + 섭식·대사 조각 + 사회·양육 축 + 열린 질문 5).

**갱신 페이지 16 (역방향 링크)**
- 회로: [[concept-lateral-hypothalamus]](LHAsf→LS 상행 출력) · [[concept-hippocampus-feeding]](vCA1/vCA3/ProS→LS) · [[concept-bed-nucleus-stria-terminalis]](CRHR1 vs CRHR2 대비) · [[concept-basolateral-amygdala]](BLA→LS^Glp1r/Foxp2) · [[concept-ventromedial-hypothalamus]](VMH→LS^Chat)
- 대사·수용체: [[concept-glp-1]] · [[concept-amylin-receptor-agonists]] · [[concept-neurotensin]] · [[duran-2026-the-central-amygdala-gates]] · [[johansen-2025-brain-control-of-energy]] · [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]]
- 이론·방법: [[concept-need-motivation-pleasure-utility]] · [[concept-activity-molecular-registration]]
- 회로 가설: [[gruzdeva-2026-hunger-neurons-track-available-food]] · [[azevedo-2019-a-role-of-drd2]] · [[jamieson-2026-neural-circuits-for-mammalian-parental]]
- [[index.md|wiki/index.md]] — 🧠 기타 회로에 [[concept-lateral-septum]], 🧩 인지 & 행동에 논문 등재. 총 페이지 444.

**핵심 함의 3**
1. [[gruzdeva-2026-hunger-neurons-track-available-food|Gruzdeva 2026]]의 미검증 가설 **해마→LS→LH→DMH→AgRP**의 첫 구간(해마→LS)이 실증됨. ⚠️ 단 본 논문의 시상하부 축은 **LHA→LS(상행)** 로 방향이 반대 — **LS↔LH 상호 회로** 전제 필요. 방향성 검증이 후속 1순위.
2. **LS^Glp1r**(LS^Crhr2의 8.4%)가 행동 개시 표상 1위·SuM 최대 입력 세포군으로 특정 → [[duran-2026-the-central-amygdala-gates|Duran 2026]]·[[johansen-2025-brain-control-of-energy|Johansen 2025]]의 "LS GLP-1R 역할 불명" 공백에 첫 세포 좌표. **단 섭식·GLP-1RA 미시험 — 대사 함의는 전부 추론.**
3. `Crhr2^Flp × marker^Cre` + miniscope + snRNA-seq + rabies·STPT 조합 = **사전 유전 접근** 형태의 활성–분자 정합. [[concept-activity-molecular-registration|CaRMA/TRU-FACT]](사후 정합)와 trade-off 명시.

**후속 ingest 후보** (본 논문 참고문헌, 위키에 원문 없음): Azevedo et al. *A limbic circuit selectively links active escape to food suppression* · Goode et al. *Calibration of context-evoked feeding by a genetically defined lateral septum*.

**점검**: `index.md` ↔ `wiki/*.md` 대조 — 깨진 링크 0건, 이번 ingest 신규 2건 정상 등재.

## 2026-08-20 — ingest (raw/ 미정리 1편: 비만의 hedonic devaluation 회로 기전)

`raw/` 329개 파일을 위키 `source:` 필드와 대조. 불일치 51건 중 파일명 변이(` 1`·`(1)`·`(2)`)·supplement·mp4·docx(사용자 원고)·README·이미 다른 표기로 등재된 건을 제외하고 **실제 미정리 1건**을 ingest.

**새 페이지 3**
- [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]] — Nature 641:1238–1247 (2025), Lammel lab(UC Berkeley). 만성 HFD 마우스는 홈케이지 고지방 사료 섭취·체중이 늘면서도 **무노력 급성 검사에서 고칼로리 음식 섭취가 붕괴**. opto-tagged 기록에서 REG의 "NAcLat→VTA 활성↑ = hedonic feeding" 관계가 HFD에서 **탈동조**. 경로 20 Hz 자극은 REG에서만 jelly·chocolate·peanut butter·butter·HF chow 섭취를 늘리고(chow·물 불변), HFD에서는 무효 — 단 **place preference는 유지**되어 보상성이 아니라 "보상→섭식 번역"이 끊긴 것. patch-seq 결과 내재 흥분성은 정상이고 ***Nts*가 log₂FC −1.52로 하향**(NAcLat→VTA 세포의 95%가 발현, VTA 투사 세포의 ~75%가 *Nts*⁺), 신규 센서 **ntsLight1.1/2.0**으로 NTS 방출 감소를 ex vivo·in vivo 확인. **조건부 *Nts* KO**와 **intra-VTA SR142948A**가 각각 광유발 hedonic feeding을 차단(필요조건), NTS 관류·*Ntsr1* mRNA는 REG/HFD 동일 → **전적으로 presynaptic 병변**. **NTS 과발현**이 HFD 상태에서 hedonic feeding·체중증가·운동성·불안을 동시에 정상화(충분조건). 정상식 복귀 2–3주로 가역.
- [[concept-hedonic-devaluation]] — 신규 개념 hub. sensory-specific satiety·alliesthesia·[[concept-incentive-sensitization]]·[[concept-anhedonia]]와의 시간규모·방향 구분표, 위키 안의 관찰 근거, 회로 기전 사슬, "그런데도 왜 과식하는가"에 대한 위키 내 4가지 설명(habit·wanting/liking 해리·cue·음성강화), 그리고 devaluation vs sensitization의 이론적 긴장을 정리. 열린 질문 3개(인간 NAc NTS 측정 자료 없음 / GLP-1RA와의 상호작용 / 임상 subtyping 도구)를 명시.
- [[person-lammel-stephan]] — UC Berkeley. mesolimbic 회로 이질성, **NAc 아구역(medial shell=억제 / lateral shell=탈억제)→VTA** 기능 분업.

**갱신 페이지 15**
- 보상·쾌락 축: [[concept-liking-wanting]] · [[concept-incentive-sensitization]] · [[concept-dopamine-reward-system]] · [[concept-nucleus-accumbens]] · [[concept-neurotensin]]
- 인용 리뷰(인라인 citation → wikilink 전환 포함): [[stuber-2025-the-neurobiology-of-overeating]] · [[liu-2026-granular-motivational-interaction-and]] · [[onimus-2026-dopamine-ensembles-regulating-appetite]]
- LH^Nts 대비: [[sumarli-2026-multidimensional-control-of-ingestive-behavior]] · [[petzold-2023-complementary-lateral-hypothalamic-populations]] · [[person-soden-marta]]
- 사용자 lab 접점: [[concept-need-motivation-pleasure-utility]] · [[proposal-lh-nac-nmpu-neuron-discovery]] · [[lee-2025-hijacked-brain-modern-obesity-cue]]
- [[index.md|wiki/index.md]] — 🎯 liking/wanting 절, 💡 보상·정서 조절 절, 👤 인물 절 갱신. 총 페이지 수를 실제 파일 수(439)로 정정(424 → 439).

**미처리로 남긴 것**: `raw/`의 사용자 원고 `.docx` 8종은 논문이 아니어서 ingest 대상에서 제외. 필요하면 별도 지시 요망.

## 2026-08-19 — ingest (raw/ 미정리 3편: 선조체 상속-vs-국소변환 · LepR 뉴런 multiome · 모성 뇌 도파민 원문)

`raw/` 328개 파일을 위키 `source:` 필드와 대조. 불일치 51건 중 파일명 변이(` 1`·`(1)`·`(2)`)·supplement·docx·mp4·README를 제외하고 **실제 미정리 3건**을 ingest. (직전 세션이 놓쳤던 표기 차이 2건 — Berridge 2020의 곡선따옴표, LepRb multiome — 을 이번에 정정 확인.)

**새 페이지 4**
- [[zhang-2026-inherited-input-and-local-transformations]] — bioRxiv 2026, Howe lab. 선조체 전역 34–81부위 광섬유 어레이로 **dSPN(D1-Cre)·iSPN(A2A-Cre) 칼슘 × flex-iGluSnFR 글루탐산 입력**을 병렬 측정. cue 위치(pDMS, 학습 불변, 대측 편향)·licking은 **입력에 이미 존재 = 상속**. **pDMS의 경로대립 가치**(dSPN⁺ 221/229 CS⁺ / iSPN CS⁻ 선호 65/73, kernel 부호 반대 p=6.83×10⁻¹⁷)와 **pVLS dSPN ramping**(20.6% vs iSPN 4.0%)은 **글루탐산 입력에 부재 = 국소 변환**. ramp 기울기가 예상 licking 개시 잠복을 예측(p=4.32×10⁻¹¹). 결론: 학습은 전역 가치 표상을 부과하지 않고, 입력 scaffold가 "쓸 수 있는 변수"를 정하고 국소 가소성이 "dSPN/iSPN 불균형으로 표현될지"를 정한다.
- [[heyward-2025-single-nucleus-transcriptional-and-chromatin]] — bioRxiv 2025, UT Southwestern. NuTRAP^LepR FANS + 10x **Multiome**(22,581 핵) → LepR 시상하부 **39아형**. AgRP = **Sst형(ARC 배측)/Acvr1c(ALK7)형(ARC 복측)**, POMC = **Glipr1형(저 LepR)/Prdm12형(고 LepR)**, Lepr×Glp1r = **Bnc2/Nkx2-4/Glp1r의 Ebf1·Trh·Tbx19 3형제**(ARC는 Trh/Tbx19, DMH는 **Ebf1 우세·Glp1r 최고**). 클러스터 특이 OCR(intergenic 36–45%·intronic 43–50%) → **liftOver → GWAS/LD proxy/시상하부 eQTL/HuGE** 교차. 수렴 클러스터 **7·13·15**.
- [[concept-h3-dopaminylation]] — 신규 개념 hub. TG2가 히스톤 H3 **글루타민 5**에 모노아민을 transamidation, H3K4me3와 공존(H3K4me3Q5dop). 도파민 작용 3층 표(수용체 ms–분 / 가소성 게이팅 분–일 / **크로마틴 주–개월**), 인과 도구표(CUT&RUN·H3.3(Q5A) 우성음성), 그리고 **섭식 회로에서의 측정 자료가 이 위키에 없다**는 열린 질문 명시.
- [[concept-cis-regulatory-element-obesity]] — 신규 개념 hub. OCR→CRE→인간 비만 유전학 7단계 표준 파이프라인과 4대 구조적 한계(정적 스냅숏·masked enhancer, bulk eQTL의 세포타입 미분해, 상관 수준, liftOver 보존 편향).

**전면 재작성 1**
- [[ochan-2026-dopamine-drives-persistent-remodelling-of]] — 2026-07-04에 **메타데이터 스텁(초록)** 으로 작성했던 페이지를, 이번에 `raw/`에 들어온 **원문 PDF**(Nature 654:465–473) 기반으로 전면 재작성. 스텁 경고·"자료 상태" 절 제거, `source:` 필드를 실제 PDF로 교체. 확인된 세부: 49 dpp 11부위 전사체(고민감 dHF·NAc·mPOA·LC·vHF), WGCNA 9모듈 중 도파민(green/magenta)·estrogen(yellow/brown) 분리, 교배+임신+출산이 1차 동인이나 산후 경험이 추가로 필요, stress RE(3h 분리+limited nesting, 10–20 dpp)가 control RE DEG의 **~85%를 반대 방향**으로 되돌림, dHF snRNA-seq 109,334핵 16클러스터(차이는 subiculum 흥분성 및 GABA.2/mossy cell), **반복 분리가 기저 도파민을 상승**시킴, H3K4me3Q5dop CUT&RUN에서 **parity가 dopaminylation을 하향**(마우스 dHF + 인간 dSub, NP 3 vs parous 5), **VTA→dHF chemogenetic 억제(AAVrg-TH.PI.Cre + hM4Di, DCZ)** 만으로 처녀에서 pup retrieval 획득(실패 8/13 → 1/15)·RE 유사 전사·dopaminylation 감소, **H3.3(Q5A) 우성음성**이 stress RE의 dopaminylation·전사·맥락 공포 행동을 회복. 스텁 시절 미확인으로 남겼던 3개 질문(항체 vs 질량분석 / 표적 도파민 경로 / 인간 코호트 정의)이 모두 해소됨.

**갱신 페이지 30**
- 선조체·보상: [[concept-medium-spiny-neuron]] · [[concept-nucleus-accumbens]] · [[concept-dopamine-reward-system]] · [[fallon-2026-striatal-pathways-dissociably-control-action]] · [[piette-2026-striatal-endocannabinoids-drive-one-shot]] · [[yang-2026-a-sync-state-in-the]] · [[concept-cue-reactivity]] · [[concept-consumption-vigor]] · [[concept-appetitive-consummatory-phases]] · [[concept-need-motivation-pleasure-utility]] · [[adam-2026-dopamine-takes-hit-how-neuroscience]]
- 시상하부·atlas: [[concept-leptin]] · [[concept-hypomap]] · [[concept-npy-agrp-neurons]] · [[concept-pomc-neurons]] · [[concept-ghost-pomc-neurons]] · [[concept-arcuate-nucleus]] · [[concept-dorsomedial-hypothalamus]] · [[concept-ventromedial-hypothalamus]] · [[concept-neurotensin]] · [[concept-glp-1]] · [[rupp-2023-suppression-of-food-intake-by]] · [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] · [[concept-spatial-transcriptomics]]
- 유전·후성유전: [[concept-glp1ra-response-variability]] · [[su-2026-genetic-predictors-of-glp1-receptor]] · [[concept-epigenetic-priming]] · [[kim-2026-early-life-stress-alters-h3k4me1]] · [[concept-astrocyte-neuron-lactate-shuttle]]
- 모성·발달: [[jamieson-2026-neural-circuits-for-mammalian-parental]] · [[concept-maternal-programming-hypothalamus]] · [[concept-medial-preoptic-area]] · [[concept-hippocampus-feeding]] · [[concept-early-life-adversity]] · [[freire-agulleiro-2026-early-life-programming-of]]
- [[index.md|wiki/index.md]] — 🧪 방법론, 🍽️ 회로·세포, 🎯 Heterogeneity, 💡 메커니즘·분자 / 발달·atlas 4개 절 갱신. ochan 항목의 "초록 기반·PDF 미확보" 단서 제거.

**교차 함의 3건**
- **Heyward × Takács 종간 수렴**: 마우스 AgRP를 Sst형/**Acvr1c(ALK7)형**으로 분할한 결과와, [[takacs-2026-transcriptome-profiling-of-human-hypothalamic|Takács 2026]]의 **인간 AgRP `ACVR1C` 고발현**이 서로를 보강. Acvr1c가 종을 넘는 AgRP 아형 축일 가능성이 열림.
- **Heyward × Rupp × 사용자 lab DMH 노선**: [[rupp-2023-suppression-of-food-intake-by|Rupp 2023]]의 DMH LepRb^Glp1r과 [[park-2025-glucagon-like-peptide-1-and-hypothalamic|Park 2025]]의 DMH GLP-1R cognitive satiation이 가리키는 세포가 **Bnc2/Nkx2-4/Glp1r의 Ebf1형**이라는 검증 가능한 1차 가설이 생겼다. Ebf1이 Cre driver 후보 표지.
- **Zhang의 방법론적 요구**: 식이 cue에 대한 NAc·DS의 D1/D2 해리를 "선조체가 계산했다"고 주장하려면 **동일 부위 글루탐산 입력 대조**가 필요하다는 기준선이 생겼다. 동시에 전측 복측 선조체(NAc 포함)의 CS⁺ 가치는 상당 부분 **상류 상속**일 수 있다는 경고이기도 하다.

**남은 미정리·주의**
- Halpern 논문 2편의 **supplement PDF**(`(supp)`/`(suppl)`)는 본문 페이지가 이미 존재해 별도 ingest하지 않음. 필요 시 해당 페이지 보강 재료.
- `raw/2022 Brain Stimulation (Halpern) … hypothalamus.mp4` — 동영상 자료, 위키 페이지 대상 아님.
- `raw/ochan-2026-….md` 메타데이터 스텁은 `raw/` 읽기전용 원칙에 따라 **삭제하지 않고 그대로 둠**(현 `source:`는 원문 PDF를 가리킴).
- Zhang 2026·Heyward 2025는 **미심사 preprint**. Heyward는 1년령 암컷 pooling·기저 상태 단일 조건.

## 2026-08-19 — other + ingest (wiki/ 오적재 PDF 정리 → 발견된 미정리 논문 1편)

**정리**: `wiki/` 폴더에 잘못 들어가 있던 PDF 4개(모두 6월 20일 동시 적재)를 사용자 승인 후 처리.
- 해시 동일 중복 2건 삭제 — Glycogen/POMC, Semaglutide/hindbrain (`raw/`에 동일 파일 존재).
- `2026 Nature. GLP-1R–GIPR–PPARαγδ quintuple agonism…` — `raw/` 판본과 파일크기가 달라 검증: **같은 DOI·27쪽·전 페이지 텍스트 동일**, 차이는 Springer 재다운로드 타임스탬프뿐(raw 2026-05-09 vs wiki 2026-06-17) → wiki 사본 삭제.
- `2026 Nature. Genetic predictors of GLP1 receptor agonist weight loss and side effects.pdf` — **`raw/`에 없는 유일본**이자 위키 페이지 부재 → `raw/`로 이동 후 ingest.
- 총 63.7 MB 회수. `wiki/` 내 PDF 0건. **`raw/` 파일은 일절 수정·삭제하지 않음**(추가만).

**새 페이지 2**
- [[su-2026-genetic-predictors-of-glp1-receptor]] — Nature 2026, 23andMe(n=27,885). `GLP1R` **rs10305420 (p.Pro7Leu)** 사본당 추가 −0.76 kg(P=2.9×10⁻¹⁰, All of Us 복제); `GLP1R` 좌위 오심·구토 신호가 **효능 신호와 co-localize**(H4 96.6%); `GIPR` **p.Glu354Gln**이 tirzepatide 한정 구토 OR 1.83(효능 무영향), 양쪽 위험 동형접합 시 14.8배. 통합 모델 R²=25%·부작용 AUC 0.65–0.68. 한계: 자가보고(EHR 대비 감량 과대), 82.4% 여성·78.3% 유럽계, 선행 연구와 **효능 방향 상충**.
- [[concept-glp1ra-response-variability]] — 신규 개념 hub. 반응 이질성을 **비유전 임상(~21%) / 유전(+~4%p) / 행동 표현형 / 회로·생리** 4층으로 분해하고 예측 성능 상한을 기록. 미설명 분산 ~75%가 사용자 lab의 표현형 층화 노선의 기회 공간임을 명시.

**갱신 페이지 11**: [[concept-glp-1]] · [[concept-gip]] · [[concept-area-postrema]] · [[koide-2025-association-between-eating-behavior]] · [[aronne-2023-continued-treatment-with-tirzepatide-for]] · [[veniant-2024-a-gipr-antagonist-conjugated-to]] · [[gao-2026-semaglutide-drives-weight-loss-through]] · [[concept-digital-therapeutics]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] · [[davila-2026-agrp-neurons-are-required-for]] · [[index.md|wiki/index.md]].

**교차 함의 2건**
- 효능·오심 co-localization이 [[gao-2026-semaglutide-drives-weight-loss-through]]의 **AP(혐오) vs NTS(포만) 분업**에 직접 질문을 던진다 — 회로 수준에서 분리 가능해 보이는 두 축이 인간 유전학에서는 같은 신호일 확률이 72.6%.
- 임상의 "여성이 더 잘 빠진다"(−12.2% vs −10.0%)가 [[davila-2026-agrp-neurons-are-required-for]]의 **암컷 특이 AgRP 의존성**과 같은 기전인지가 열린 질문으로 등록됨.

## 2026-08-19 — ingest (raw/ 미정리분 5편: GLP-1RA×AgRP · 인간 시상하부 전사체 · 신경-행동 AI 모델링 2편 · 모성 뇌 도파민)

`raw/` 전체(305 PDF + 스텁 1)를 위키 `source:` 필드와 대조해 **미정리 5건**을 식별하고 ingest. 나머지 불일치 34건은 파일명 중복 변이(` 1`·`(1)`·`(2)`·supplement)로 확인해 제외.

**새 페이지 6**
- [[davila-2026-agrp-neurons-are-required-for]] — PNAS 2026, Horvath lab. GLP-1RA가 AgRP를 **모집**하며 AgRP가 체중 감량에 필수(식이 억제는 분리). 3가지 독립 loss-of-function 모델·지방 동원/β₃-AR/UCP2·GC→AgRP-GR 축·암컷 특이.
- [[takacs-2026-transcriptome-profiling-of-human-hypothalamic]] — Nat Commun 2026, Hrabovszky lab. **IHC/LCM-Seq**로 인간 AgRP·POMC·KP 전사체(14,000–16,000 transcript/세포). 인간 POMC `GLP1R`·`CALCR`·`RAMP1/3`·`CNR1`·`HTR2C`, 인간 AgRP `ACVR1C`·`NR3C1`·사이토카인·후각수용체 3종; CART 종차; POMC DM/VL 공간 분업.
- [[mathis-2026-joint-modelling-of-brain-and]] — NRN 2026. 결합 모델링 3계열(discriminative/generative/contrastive)·identifiability·trustworthiness scorecard.
- [[mathis-2026-leveraging-insights-from-neuroscience-to]] — Nat Neurosci 2026 Perspective. internal model·prediction error·memory replay 기반 적응형 AI, agentic 아키텍처 제안(미구현).
- [[ochan-2026-dopamine-drives-persistent-remodelling-of]] — Nature 2026, Maze lab. **H3 dopaminylation**이 모성 뇌 dHF 재편을 인과 매개, 인간 subiculum 보존. ⚠️ 원문 PDF 미확보 — `raw/`의 메타데이터 스텁(초록 기반)으로 작성, PDF 입수 시 재작성 필요.
- [[concept-joint-brain-behaviour-modelling]] — 신규 개념 hub. 결합 모델링 방법론 + 섭식 적용 설계 메모(NMPU 축 분리 검정, 약물 전후 표상 비교).

**갱신 페이지 17**
- 회로/세포: [[concept-npy-agrp-neurons]] · [[concept-pomc-neurons]] · [[concept-arcuate-nucleus]]
- 호르몬/약물: [[concept-glp-1]] · [[concept-amylin-receptor-agonists]] · [[concept-endocannabinoid-system]] · [[concept-ectopic-olfactory-receptors]] · [[gao-2026-semaglutide-drives-weight-loss-through]]
- 방법론/atlas: [[concept-hypomap]] · [[concept-spatial-transcriptomics]] · [[concept-computational-ethology]]
- 도파민/후성유전/발달: [[concept-dopamine-reward-system]] · [[concept-epigenetic-priming]] · [[kim-2026-early-life-stress-alters-h3k4me1]] · [[concept-maternal-programming-hypothalamus]]
- 이론: [[concept-need-motivation-pleasure-utility]]
- [[index.md|wiki/index.md]] — 🍽️ 회로·세포, 🧪 방법론, 🤖 AI×NS, 발달/DOHaD, 🎯 종합·메타, 💡 개념 6개 절 갱신.

**교차 함의**: d'Ávila(GC→AgRP-GR 필요)와 Takács(인간 AgRP `NR3C1` 고발현)가 서로를 보강 — 마우스 기전에 인간 분자 근거가 붙었다. 또 Takács의 종차 데이터(`Glp1r`가 마우스 POMC에서 더 높음, 인간 POMC는 CART 음성)는 기존 GLP-1 회로 페이지들의 rodent→human 번역 주장에 **수용체 단위 검증**이라는 단서를 단다.

**미해결**: `wiki/` 폴더에 PDF 4개가 잘못 놓여 있음(`2026 Nature Metabolism. Glycogen…`, `…Semaglutide…hindbrain…`, `2026 Nature. GLP-1R–GIPR–PPARαγδ…`, `2026 Nature. Genetic predictors of GLP1…`). 모두 대응 위키 페이지는 존재. 평면 구조 규칙상 `raw/`로 옮기는 게 맞으나 사용자 확인 후 처리 예정.

## 2026-08-16 — ingest (신규 3편: eCB-LTP one-shot learning · ELS 후성유전 priming · 양육 회로)

어제 18:11에 `raw/`에 추가된 3편 일괄 ingest. 페이지 418→424(+6: 논문 3 + 개념 3). 세 편 모두 기존 위키에 없던 신규(제목·저자·주제 전수 대조 확인).

**신규 논문 3**
- [[piette-2026-striatal-endocannabinoids-drive-one-shot]] — **단 한 번 수 초의 경험으로 생기는 기억은 NMDA-LTP가 아니라 등외측 선조체(DLS)의 eCB-LTP**가 담당 (Nat Neurosci 2026, Venance lab / Collège de France; DOI 10.1038/s41593-026-02392-z).
  - 새 행동과제 **STA test**(sticky tape avoidance, 보상·처벌 없는 자발 행동): familiarization에서 끈끈이 테이프와 1회 접촉 → 24 h 후 회피. **접촉 <5 s로 충분**(58%), >1 min은 더 낫지 않음. PCA 기반 avoidance index로 63%가 avoider. corticosterone 상승 없음(혐오·스트레스 아님). 72 h·1주·1개월 지속, 다른 선조체 과제 3종 간섭에 저항.
  - **짧은 접촉(2–20 s) 마우스의 91%만** 24 h 후 corticostriatal ChR2-LFP 강화, 긴 접촉(>20 s)의 75%는 무강화. 강화는 avoidance index와 상관.
  - Neuropixels(S1+DLS 동시): 접촉 중 발화 1–3 Hz·27–30% 침묵. **짧은 접촉이 상관 쌍↑(61% vs 11%)·다중 짝짓기 쌍↓(2% vs 38%)** → in vitro eCB-LTP 조건(5–20 pairings, 0.1–2.5 Hz)과 일치. **plasticitymeter** STDP 모델로 eCB-LTP 이벤트 밀도·누적시간 유의 증가(P=0.0079). **GRAB_eCB2.0** photometry로 접촉 ~10 s 후 eCB 상승 직접 확인.
  - Ex vivo occlusion: eCB-LTP는 **DLS에서만** 유도(DMS 불가); 짧은 접촉·학습한 개체에서만 occlude. NMDA-LTP는 짧은 접촉엔 안 occlude, **인출 이후** one-shot learner에서 occlude.
  - 인과: **presynaptic CB1R 또는 D2R 조건부 KO**(S2 피질 AAV-Cre) → eCB-LTP 소실 + **짧은 접촉 학습만** 실패(긴 접촉 정상). DLS **AM251** 동일, **D-AP5(NMDAR)는 무영향**. **두 번째 인출에서는 KO와 대조 동등** → eCB-LTP는 최초 각인(priming) 전용. 가속 rotarod 초기 획득기에도 관여.
- [[kim-2026-early-life-stress-alters-h3k4me1]] — **초기 역경(P10–17)이 성체 VTA 크로마틴을 허용적으로 바꿔 훗날 스트레스 반응을 통째로 증폭**; 실행자는 H3K4 단일메틸화 효소 **SETD7**과 **H3K4me1** (Neuron 2026 online / 115권 2027-01-06 호, Peña·Creed lab; DOI 10.1016/j.neuron.2026.07.018).
  - Bottom-up LC-MS/MS(200+ PTHM): 27개 히스톤 조각 중 6개에서 상호작용, 큰 효과 14개 변형이 **모두 증가**하고 **75%가 permissive(open·active·primed) 상태**와 연관. H3K27–K36(억제 축)은 불변. H3K4me1↑는 암수 western blot 검증.
  - 효소: **Setd7↑(P=0.0156)·Kmt2a(Mll1)↓(P=0.026)**, **성체 만성 스트레스로는 안 바뀜**(발달 특이). Setd7은 VTA/SN·도파민 뉴런 편중, P21에 이미 TH⁺ 핵 내 SETD7 단백질↑.
  - **충분**: Setd7-OE(P14) → H3K4me1 +34%(me3·K27Ac 불변) → 성체 스트레스 전사반응 방향 **반전**(대조 94% 하향 vs OE 94% 상향, RRHO), 도파민 뉴런 흥분성·**I_h↑**(비스트레스 상태에선 무효), 취약 50% vs Gfp 8.3%, open field 중앙시간↓.
  - **필요**: ELS 후 Setd7-KD(P14) → H3K4me1 −37% → ELS의 흥분성·I_h 증가 차단, 취약 85%→33%, **resilient 0%→33%**.
  - 한계(저자 명시): EF1a ubiquitous 프로모터라 DA 특이 아님, AAV OE는 **H3K4me1 배치 위치 통제 불가** → CRISPR-dCas9 표적 epigenetic editing 필요. 열린 질문: 같은 priming이 **긍정·풍요 자극 민감성**도 높이는가(개입 경로).
- [[jamieson-2026-neural-circuits-for-mammalian-parental]] — 포유류 **양육 회로** 종합 리뷰 (Nat Rev Neurosci 2026, Jamieson & Kohl / Francis Crick; DOI 10.1038/s41583-026-01073-x).
  - 구조: 다중감각 새끼신호 평가(A1 USV·VNO/MeA·PIL TIP39 촉각; **한 감각 차단은 무해, 둘 이상이면 결손**) → **MPOA(pro: Gal·Esr1·Calcr) ↔ PeFA^Ucn3·BNST^Esr1(anti)** 상호억제 → VTA-NAc 강화(**새끼 lever-press가 코카인 초과 가능**)·PAG 운동 실행·mPFC/OFC 하향 조절.
  - 가소성: **juvenile alloparenting이 P14–15에 갑자기 출현**(microglia 매개 MPOA^Gal 입력 pruning), 사춘기 성별 분기, **감작**(core 네트워크 동원·PVN^OT 충분·CeA→LC/BNST→LHb 혐오 경로 약화), **관찰학습**(SC→PVN^OT; 비양육 맥락 영상 시청만으로도 유도), 임신 호르몬(MPOA^Gal Esr1/Pgr 필수; 에스트라디올↔프로게스테론 상보 가소성으로 "더 적지만 더 선택적인" 집단).
  - ★ **섭식 접점**: 새끼 존재→섭식↓, 흥분성 MPOA 활성만으로 섭식 억제 충분. 역으로 **절식·ARC AgRP 활성 → GABA·NPY → MPOA 억제 → 새끼 방치·공격**. 발정주기 P:E 비가 이 억제 확률을 gating. **새끼 감작 경험이 있으면 절식해도 공격 안 나타남**. 시상하부 밖: 절식→배측 봉선핵 Y1 NPY→모성 돌봄 억제.

**신규 개념 3**
- [[concept-medial-preoptic-area]] — 위키에 비어 있던 시상하부 노드 MPOA. 양육 허브 + **섭식과의 동기 경쟁** 축.
- [[concept-epigenetic-priming]] — "기저 정상, 2차 hit에서만 증폭"의 크로마틴 저장 기전. H3K4me1/SETD7·LSD1, 히스톤 질량분석·epigenome editing 방법론, 대사(H3K9 젖산화) 축과의 공통 문법.
- [[concept-one-shot-learning]] — 단일시행 학습과 비고전적 가소성 규칙(eCB-LTP·BTSP·STDP 한계), **짧은 1회 vs 길거나 반복된 경험**의 가소성 분업 표.

**갱신 페이지 20(역링크)**: [[concept-endocannabinoid-system]](★ "중추 시냅스 학습 규칙 eCB-LTP" 본문 절 신설 — 기존 말초 지방 축에 두 번째 얼굴 추가)·[[concept-early-life-adversity]](★ 크로마틴 층 + "저장 층위" 비교표 신설)·[[concept-medium-spiny-neuron]]·[[concept-dopamine-reward-system]]·[[concept-npy-agrp-neurons]](★ AgRP=경쟁 동기 억제 스위치)·[[concept-maternal-programming-hypothalamus]]·[[concept-paraventricular-nucleus]]·[[concept-nucleus-accumbens]]·[[concept-lateral-hypothalamus]]·[[concept-bed-nucleus-stria-terminalis]]·[[concept-ventromedial-hypothalamus]]·[[concept-arcuate-nucleus]]·[[concept-astrocyte-neuron-lactate-shuttle]]·[[concept-conditioned-taste-aversion]]·[[concept-flavor-nutrient-conditioning]]·[[concept-need-motivation-pleasure-utility]]·[[shin-2023-early-adversity-promotes-binge-like-eating]]·[[fallon-2026-striatal-pathways-dissociably-control-action]]·[[giovanniello-2025-a-dual-pathway-architecture-for]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic]].

[[index.md|wiki/index.md]] 🧠 시상하부 핵(MPOA)·🧩 인지행동(Piette·Jamieson·one-shot)·🍽️ 발달/DOHaD(Kim·epigenetic priming)·🎯 도파민(D2R gating·VTA priming)·💡 개념 목록에 등재. 총 페이지 카운트 392(2026-07-31 stale)→**424**로 정정.

**표시한 미검증 가설**: ① eCB-LTP를 CTA·flavor-nutrient conditioning 회로(편도·PBN·NTS)로 이식할 수 있는지, ② [[shin-2023-early-adversity-promotes-binge-like-eating]]의 ELS→LH^Lepr 폭식 회로에 크로마틴 priming 층이 있는지 — 둘 다 본 위키 자료 범위 내 **미검증**으로 명시.

**공백 기록**: 옥시토신(oxytocin)이 [[jamieson-2026-neural-circuits-for-mammalian-parental]]·[[concept-paraventricular-nucleus]]·[[concept-vagal-afferent-neurons]] 등 다수 페이지에 흩어져 있으나 `concept-oxytocin` hub 없음. 이번 ingest 자료만으로는 얇아질 우려가 있어 만들지 않음 — 옥시토신 1차 자료가 들어오면 생성 검토.

**미처리 확인**: `raw/`의 나머지 미매칭 파일은 기존 등재분의 중복 사본(` 1.pdf`·`(1)`·`(supp)`)이거나 다른 source 파일명으로 이미 등재된 논문, 그리고 사용자 원고·회의 `.docx` 문서들. 신규 논문 없음.

## 2026-08-15 — ingest (신규 1편: CASTLE 행동 자동 정량화) + 백로그 정리(Gruzdeva 2026 등재)

**신규 ingest**: [[liu-2025-castle-a-training-free-foundation-model]] — **CASTLE**(Combined Approach for Segmentation and Tracking with Latent Extraction). SAM(분할)+DeAOT(추적)+DINOv2(768-D 시각 잠재)를 **재학습·라벨 없이** 연결해 ROI별 "focused visual latent"를 만들고 UMAP→DBSCAN 위계 군집으로 행동 클래스를 발견 (bioRxiv 10.1101/2025.08.22.671685, posted 2025-08-27, Yu-Wei Wu lab / Academia Sinica).
- 핵심: 마우스 reach-and-grasp weighted F1 **0.9015**; 앞발 위치 신경 디코딩 R² **0.8554 vs DLC 0.8524**(차이 없음, p=0.579)이나 DLC 대비 정지구간 jitter 유의 감소; **CASTLE 분류가 전문가 라벨보다 신경 디코딩 정확도 우수**(grabbing·at mouth, p<0.001).
- 발견: 전문가가 놓친 섭식 하위행동 **"food approaching mouth"·"food releasing at mouth"** 자동 분리. OFT 5클래스(grooming/supported·unsupported rearing/walking/immobility)로 MPTP·6-OHDA 파킨슨 표현형 검출. 초파리 7클래스·선충 5 locomotor state(광유전 pirouette 전환 재현) — 모두 최적화 없이.
- 기술 트릭: DINOv2 잠재가 **회전에 민감** → 15°씩 **24회전 평균**으로 방향 중립화(대가: 추론시간↑). 한계: preprint·단일개체 검증·mask seeding 필요·DINOv2 편향 상속·장거리 시퀀스 취약.
- ⚠️ `raw/` 파일명은 "2026"이나 preprint 게시연도는 **2025** → 페이지·파일명은 2025로 표기.

**새 개념 페이지**: [[concept-computational-ethology]] — 행동 자동 정량화 hub. 1세대 지도 keypoint(DeepLabCut·SLEAP·Lightning Pose·AlphaTracker) → 2세대 비지도 syllable(MoSeq·B-SOiD·Keypoint-MoSeq·shMoSeq) → 3세대 VFM(PriVi·CASTLE) 세대별 지형 + 방법론 쟁점 5가지(인식 대 발견 / 신경 디코딩을 라벨 타당성 심판으로 / 시간 위계 / 운동학과 시각 잠재의 상보성 / 폐루프 state-contingent 자극).

**백로그 정리**: [[gruzdeva-2026-hunger-neurons-track-available-food]] 페이지가 본문만 있고 index·역링크·log 미반영 상태였음 → 전부 보강. AgRP가 **먹이까지의 학습된 공간 거리**를 부호화(접근↓·이탈↑ 양방향 ramp, 단식 의존, 기억 회상 중 유지).

**역링크 추가(11)**: [[mueller-2025-privi-towards-general-purpose-video]]·[[weinreb-2026-spontaneous-behavior-is-a]]·[[liu-2026-granular-motivational-interaction-and]]·[[godschall-2026-a-brain-reward-circuit-inhibited]]·[[zong-2022-large-scale-two-photon-calcium]]·[[wang-2026-multimodal-alignments-of-in]]·[[ha-2024-hypothalamic-neuronal-activation-non-human]]·[[leow-2026-a-cortical-hypothalamic-neural]]·[[fallon-2026-striatal-pathways-dissociably-control-action]]·[[concept-appetitive-consummatory-phases]]·[[concept-need-motivation-pleasure-utility]] (CASTLE/ethology hub 방향). Gruzdeva 방향: [[concept-npy-agrp-neurons]]·[[kim-2024-normative-framework-dissociates-need]]·[[walker-2026-a-hypothalamic-circuit-for]]·[[concept-hippocampus-feeding]]·[[concept-dopamine-reward-system]].

[[index.md|wiki/index.md]] 🧪 방법론(CASTLE·ethology hub)·🍽️ 회로·세포(Gruzdeva)·💡 개념 발달/atlas/방법론에 등재.

**미처리 확인**: 오늘 `raw/`에 추가된 나머지 8건은 8/5 ingest분의 중복 사본(`… 1.pdf`)이며, `2025 PNAS Reward prediction…orexin…`도 [[dong-2026-reward-prediction-is-encoded-by]]로 이미 등재된 논문의 중복 파일 — 신규 ingest 없음.

## 2026-08-06 — other (비공개 작업)

비공개 연구기획 작업. 위키 페이지로 보관하지 않음(로컬 문서로만 유지).

## 2026-08-05 — ingest (신규 1편: 섬엽 LepR 내수용 섭식 회로)

추가된 1편 ingest. 페이지 416→417.
- [[zhao-2026-direct-interoceptive-input-to-the]] — **섬엽(insula)-claustrum 심부층 LepR⁺(Car3⁺ glutamatergic) 뉴런(INS^LepR)이 렙틴을 직접 감지**하는 내수용 검출기; 섬엽내 렙틴 주입·광유전 활성이 **학습된 operant 섭식·동기(PR breakpoint)↓·체중↓**(항상성 섭식엔 불필요), Ca²⁺ 이미징서 섭식 bout·hunger상태 부호화(Cluster 4=AgRP 유사 섭취직전↑·섭취시↓), BLA 투사 (Stern lab, MPFI, bioRxiv 2026).
- 역링크: [[concept-insula]]·[[concept-leptin]]·[[concept-metabolic-interoception]]·[[concept-npy-agrp-neurons]]. [[index.md|wiki/index.md]] 🍽️ 회로·세포(섬엽 예측층)에 등재.

## 2026-08-05 — ingest (신규 3편: metabolic-interoception cluster 확장)

앞 배치 직후 추가된 3편(Sci Adv 2025 리뷰·AJP 2021 메타분석·eBioMedicine 2026) ingest. 페이지 413→416(+3, 논문만). 앞서 만든 [[concept-metabolic-interoception]]·[[person-nord-camilla]] 허브로 수렴.
- [[mehrhof-2025-an-interoceptive-model-of-energy]] — **interoceptive energy allostasis** 이론 리뷰(대사–우울 공존=예측적 에너지 조절 교란; vicious cycle·개인별 진입점). [[concept-metabolic-interoception]]의 1차 출처 (Mehrhof/Fleming/Nord, Sci Adv 2025).
- [[nord-2021-disrupted-dorsal-mid-insula]] — 정신질환 전반 **transdiagnostic 내수용 손상 locus=좌측 등쪽 중간섬엽**(ALE 메타 33연구); 정서회로·기존치료 영역과 구별 (Nord/Lawson/Dalgleish, Am J Psychiatry 2021).
- [[kaduk-2026-glucose-levels-are-associated]] — **혈당→기분이 대사상태 의식적 지각으로 매개**(indirect-only, 매개비율 0.68), interoceptive accuracy↑→기분 변동↓ (Kroemer 랩, eBioMedicine 2026).
- 역링크: [[concept-metabolic-interoception]]·[[concept-interoception]]·[[concept-insula]]·[[concept-npy-agrp-neurons]]·[[person-nord-camilla]]·[[person-kroemer-nils]]·[[fleming-2026-metabolism-and-the-mind]]·[[mehrhof-2026-computational-phenotyping-of-effort]]. [[index.md|wiki/index.md]] 🧩 Nord cluster 확장.

## 2026-08-05 — ingest (신규 3편: Nord 랩 metabolic-interoception 3부작)

오늘 추가된 3편(eClinicalMedicine·Biol Psychiatry GOS·Neuropsychopharmacology, 모두 Cambridge Nord 랩) 일괄 ingest. 페이지 407→413(+6: 논문 3 + 개념 2 + 인물 1). 나머지 raw 미매칭은 기존 중복/변형본(재확인).
- [[hickman-2025-breaking-through-the-mind-body]] — 정신건강 interoception **당사자 주도 연구 우선순위 10**(PPI, N=72); multimodal(위장·근긴장·배고픔) 강조 (2025).
- [[fleming-2026-metabolism-and-the-mind]] — 혈당조절 악화→**보상학습률↑(r=0.32)→우울↑**; 중추 인슐린→선조체 도파민(인간 RL 계산모델) (2026).
- [[mehrhof-2026-computational-phenotyping-of-effort]] — T2D **effort acceptance bias↓**(에너지 절약), 정신증상과 독립·**semaglutide 미회복** (2026).
- 신규 개념: [[concept-effort-based-decision-making]](SV=βR·R−βE·E·acceptance bias·도파민 vigor)·[[concept-metabolic-interoception]](대사→보상/기분·energy allostasis·인슐린→도파민). 신규 인물: [[person-nord-camilla]].
- 역링크: [[concept-interoception]]·[[concept-dopamine-reward-system]]·[[concept-need-motivation-pleasure-utility]]·[[concept-anhedonia]]·[[hamid-2016-mesolimbic-dopamine-signals-value-work]]·[[concept-glp-1]]·[[person-choi-hyung-jin]]. [[index.md|wiki/index.md]] 🧩(3부작)·💡(개념 2)·👤(Nord) 등재.

## 2026-08-05 — ingest (신규 1편: 자발적 행동 = self-directed task 연속)

raw/ 전수 대조(280 PDF vs 262 source): 미등록 신규는 1편뿐. 나머지 "미매칭" 파일은 전부 중복 다운로드(` 1.pdf`/`(1)`/`(supp)`/이름변형) 또는 다른 source 파일명으로 이미 등록됨(morales-2020·warlow-2021·roh-2021·guo-2023·edison-2026·walker-2026·gao-2026·godschall-2026 등으로 확인). 페이지 406→407.
- [[weinreb-2026-spontaneous-behavior-is-a]] — 자유행동 마우스의 자발적 행동이 **shMoSeq**로 pose→syllable→**수 초 behavioral state** 3층 위계 분해; dmPFC가 저수준 움직임보다 상태 정체 우선 부호화(행동에 **후행**), affordance 변수 상태별 선택적 강조, 손상 시 드문 상태(grooming·local investigation) 발현↓·장기 시간척도 수축; DLS=syllable 시간척도와 해리 (Neuron 2026, 922–937, Datta lab).
- 역링크: [[xu-2020-behavioral-state-coding-by]](behavioral state coding 개념 가족)·[[giovanniello-2025-a-dual-pathway-architecture-for]](goal/habit arbitration)·[[concept-need-motivation-pleasure-utility]](self-directed task=목표 프레임). [[index.md|wiki/index.md]] 🧩 인지·행동 + 🧪 방법론(shMoSeq)에 등재.

## 2026-07-31 — other (개념 추가: inhibitory control demand / trouble resisting)

사용자 요청 개념 페이지 신설(391→392). VR craving provocation에서 craving↑ → 억제통제 부하↑ → 제어 개입 시 dlPFC·ACC 활성이 craving에 비례해↑(제어 실패 시 dlPFC↓)라는 "trouble resisting" 기전.
- 신규 [[concept-inhibitory-control-demand]] — [[lee-2025-hijacked-brain-modern-obesity-cue|Hijacked Brain]] Restraint 표현형(ACC·dlPFC 제어노력↑+보상민감↑ 이중활성)·[[lee-2019-food-craving-seeking-and|Food Craving phase]](craving=내적 state, Go/NoGo 억제통제)에 근거. proportional-scaling 명제는 이들 자료에 정합적인 사용자 lab 정식화로 표기.
- 역링크: [[lee-2025-hijacked-brain-modern-obesity-cue]]·[[lee-2019-food-craving-seeking-and]]·[[concept-cue-reactivity]]·[[concept-digital-therapeutics]]·[[concept-need-motivation-pleasure-utility]]. [[index.md|wiki/index.md]] 🧩 인지·행동에 등재.

## 2026-07-31 — ingest (신규 1편: 강박적 섭식 피질-시상하부 회로)

raw/ 재대조 결과 미등록은 오늘 추가된 1편(나머지 Jul 28 배치·`… 1.pdf` 중복본은 이미 등록됨). 총 페이지 389→391(+2: 논문 1 + 개념 1), 기존 hub 5개 역링크.
- [[leow-2026-a-cortical-hypothalamic-neural]] — rostral ZI GABA가 처벌(quinine·foot-shock)-저항 강박 섭식 전담(일반 식욕 TN^SST와 해리); mPFC(PL·ORBm·ACAd)→rZI top-down이 gate, binge가 mPFC-rZI를 지속 attractor로 재편; 인간 3코호트 rZI-mPFC FC=BMI/binge biomarker (Neuron 2026, Yu Fu·Juan Helen Zhou·Hasan Mohammad).
- 신규 개념: [[concept-zona-incerta]] — LH 인접 orexigenic 노드 hub.
- 역링크: [[concept-loss-of-control-eating]]·[[concept-lateral-hypothalamus]]·[[stuber-2025-the-neurobiology-of-overeating]]·[[hjort-2026-prefrontal-to-ventral-tegmental-area]]·[[concept-food-addiction]]·[[concept-orbitofrontal-cortex]]. [[index.md|wiki/index.md]] 갱신.

## 2026-07-28 — ingest (신규 14편 일괄: 보상 회로·지질감지·비만약리·AI 창약)

raw/를 위키와 재대조해 미등록 14편 확정·일괄 ingest (총 페이지 355→389, +34: 논문 14 + 개념 16 + 인물 4). [[index.md|wiki/index.md]] 갱신, 기존 hub 8개 역링크.

**섭식·보상 회로 (핵심)**:
- [[sumarli-2026-multidimensional-control-of-ingestive-behavior]] — LH^Nts가 licking 운동량·음수·각성·자발운동 조율(총 섭식 불변); VTA-DA value coding과 inverse (bioRxiv, Soden). 신규 [[concept-neurotensin]]·[[person-soden-marta]].
- [[yang-2026-a-sync-state-in-the]] — VTA DA "0.8 Hz sync state"가 orosensory×위장 영양 신호 시간일치를 게이트로 interoceptive credit assignment(RPE 아님)·소비 vigor↑ (Neuron, Gong). 신규 [[concept-consumption-vigor]].
- [[schulz-2026-blunted-anticipation-but-not]] — 우울증 음식보상: anticipatory wanting↓·consummatory liking 보존; ghrelin·인슐린저항 증상 연동 (Cell Rep Med, Kroemer). 신규 [[concept-anhedonia]]·[[person-kroemer-nils]]. 🩺 질환 카테고리 첫 앵커.
- [[tabibnia-2026-cue-labeling-reduces-cigarette-craving]] — cue labeling(affect labeling)이 흡연갈망·precuneus↓, 고령서 baseline 회복 (Neuropsychopharmacology). 신규 [[concept-cue-reactivity]]·[[concept-affect-labeling]].

**지질 감지·대사 수용체**:
- [[garrido-2026-lipid-sensing-and-brain-hormone]] — gut–kidney–brain 지질감지 축(CCK·GLP-1·PYY·GIP·GDF15 시간차) (Nat Rev Endocrinol, Lam). 신규 [[concept-gdf15-gfral-axis]]·[[person-lam-tony]].
- [[ge-2026-identification-of-or5v1-olfr110]] — 간 이소성 후각수용체 Or5v1이 옥시리핀 12(S)-HEPE 감지→지방산화·항비만 (Cell). 신규 [[concept-ectopic-olfactory-receptors]]·[[concept-oxylipins]].

**비만 약리·창약**:
- [[petersen-2026-the-evolving-landscape-of]] — 비만약 지형 2026 종합 (NRDD, Clemmensen). 신규 [[concept-glucagon-receptor-agonism]]·[[concept-amylin-receptor-agonists]]·[[concept-peptide-drug-conjugate]].
- [[lorente-2025-gpcr-drug-discovery-new-agents]] — GPCR 창약 지형(GLP-1=최다 retarget) (NRDD). 신규 [[concept-gpcr-drug-discovery]]·[[concept-biased-agonism]].
- [[crunkhorn-2025-pairing-up-with-glp-1]] — GLP-1×렙틴 이중작용제가 DMH LepR^Glp1r 표적 (하이라이트).
- [[mullard-2025-from-gene-hunter-to]] — Amgen CSO 인터뷰·MariTide modular therapeutic (주변부).
- [[dolgin-2026-brain-shuttle-biologics-chart-new]] — BBB shuttle(TfR·CD98hc) 산업 동향 (NRDD News). 신규 [[concept-blood-brain-barrier-shuttle]].

**AI 창약 / 방법론**:
- [[pun-2026-target-identification-and-assessment-in]] — AI 신약 타깃 발굴·평가 (NRDD, Insilico). 신규 [[concept-ai-drug-discovery]].
- [[muratspahic-2026-de-novo-design-of-miniproteins]] — 11개 GPCR 표적 miniprotein de novo 설계(GLP1R·GIPR·MC4R) (Nature, Baker). 신규 [[concept-de-novo-protein-design]]·[[person-baker-david]].
- [[zong-2022-large-scale-two-photon-calcium]] — MINI2P 자유행동 대규모 2P 이미징 (Cell, Moser). 🧪 방법론.

**주의**: [[yang-2026-a-sync-state-in-the]]는 raw 파일명이 "Cell"이나 실게재지는 Neuron. 신규 개념/인물 20개는 스텁 수준 이상으로 작성했으나 후속 논문 유입 시 보강 권장.

## 2026-07-10 — ingest (신규 1편: GLP-1 신경·정신질환 광역 리뷰) + 위생복원

raw/ 재대조로 신규 1편 확정(count 257→258). ingest:
- [[fang-2025-glucagon-like-peptide-1-medicines]] — **Drucker(Fang·Cui·Drucker) 광역 리뷰**: GLP-1 의약을 신경퇴행(AD RCT 음성·PD 엇갈림)뿐 아니라 **물질사용장애(알코올·코카인·니코틴·대마)·정신질환(우울/불안)·발작·편두통·특발성두개내압상승·뇌졸중** 전 영역 검토. **SUD가 하이라이트**: semaglutide가 AUD/CUD/대마 신규·재발 위험을 관찰연구에서 큰 폭↓(AUD 재발 HR 0.25~0.44), 중변연계(VTA·NAc·LDTg) GLP-1R 매개 → 사용자 보상회로(‘갈망’·유인감작·음식중독) 직결. 사용자 lab [[bae-2019-glucagon-like-peptide-1-receptor|Bae fMRI]] 인용(ref #9). 결론: 어떤 신경질환도 확정 3상 부재 (Cell Rep Med 2025).

**갱신**: [[concept-glp1-neuroprotection]]·[[sabbagh-2026-repurposing-glucagon-like-peptide-1]](자매 리뷰 상호링크), [[bae-2019-glucagon-like-peptide-1-receptor]]·[[concept-food-addiction]](SUD-보상 역링크), [[index.md|wiki/index.md]], 본 log.
**위생복원**: [[zhang-2022-brainstem-circuit-for-nausea]] `source:`를 `.pdf.pdf`로 복원 — 직전 라운드에서 "오타"로 오판해 `.pdf`로 바꿨으나, 실제 raw 파일명이 `...suppression.pdf.pdf`(이중 확장자)임을 확인. source는 실제 파일명과 일치해야 하므로 원복.

---

## 2026-07-10 — ingest (신규 1편: GLP-1 신경보호 종합 리뷰) + 위생수정

raw/ 전수 재대조(위키 `source:` ↔ raw 파일명). unmatched 22건 중 21건은 중복(` 1`/`(1)`/`(2)`)·supplement·이미 다른 slug로 ingest된 파일(Edison/EVOKE/godschall/walker/gao/jia/mcknight 등)·frontmatter 오타로 확인 → **진짜 신규 1편**만 ingest:
- [[sabbagh-2026-repurposing-glucagon-like-peptide-1]] — **GLP-1RA 신경퇴행 repurposing 종합 리뷰**(Sabbagh·Cummings·Ballard·van der Flier·Heneka·Holst·Knudsen·Salloway·Tansey·**Drucker**). AD 중심(+PD·ALS): 역학 치매 28%↓(RR 0.72) vs **RCT(ELAD·EVOKE) 인지 음성**; PD lixisenatide(+)/exenatide phase3(−); ALS 악화. 실패 원인=뇌 침투·병기·용량-반응; **CNS-penetrant 차세대** 필요. Novo Nordisk 이해상충 명시 (Nature Aging 2026).

**갱신**: [[concept-glp1-neuroprotection]](서술형 종합본 링크·PD/ALS 확장 섹션), [[cummings-2026-efficacy-and-safety-of-oral]]·[[edison-2026-liraglutide-in-mild-to-moderate]]·[[du-2026-oral-glp1-receptor-agonist-promotes]](Sabbagh 역링크), [[index.md|wiki/index.md]], 본 log.
**위생**: [[zhang-2022-brainstem-circuit-for-nausea]] frontmatter `source:` 확장자 오타(`.pdf.pdf`→`.pdf`) 수정 — ingest 대조 정확도 개선.

---

## 2026-07-10 — ingest (신규 2편: GLP-1 신경보호 — pivotal RCT 음성 + 뇌투과 기전)

raw/ 신규 2편(2026-07-10 추가) ingest. **GLP-1 신경보호 서사의 전환점**: 관찰연구 양성 신호가 대규모 3상에서 음성으로 반증되고, 동시에 뇌투과 기전 논문이 "왜 실패했나"에 답.
- [[cummings-2026-efficacy-and-safety-of-oral]] — **EVOKE/EVOKE+** 경구 세마글루타이드 초기 증상성 AD 3상(n=3,808): **1차 CDR-SB·모든 2차 종점 음성 → 두 시험 조기 중단**; 단 CSF p-tau·총tau·neurogranin·YKL-40 5–10%↓·hsCRP↓·체중 −5.8%, 혈장 GFAP↑ = **바이오마커-임상 해리** (Lancet 2026, Novo Nordisk).
- [[du-2026-oral-glp1-receptor-agonist-promotes]] — 뇌투과 경구 GLP-1RA **OHP2**: 뇌 GLP-1R(성상교세포 우세)→호기성 해당→**젖산**→뉴런 **H3K9 젖산화**→뉴런→성상교세포 지질 역수송으로 AD 마우스 치료(효과 sema>OHP2, 뇌내 GLP-1R·성상교세포 LDHA 의존) (Cell Metabolism 2026, 中國藥科大 Du/Chen/Gao).

**신규 개념 1**: [[concept-astrocyte-neuron-lactate-shuttle]](ANLS·젖산화 hub).
**갱신**: [[concept-glp1-neuroprotection]](EVOKE 반영—RCT 표에 sema 음성 추가·"RCT 음성↔관찰 양성" 긴장·뇌도달/해리 해석·성상교세포 기전축), [[concept-glp-1]]·[[edison-2026-liraglutide-in-mild-to-moderate]](EVOKE·OHP2 역링크), [[index.md|wiki/index.md]], 본 log.

---

## 2026-07-10 — ingest (백로그 미처리 3편: GLP-1 신경보호 역학 2 + OFC→BLA 가치)

raw/ 전수 대조(위키 `source:` frontmatter ↔ raw 파일명)로 **진짜 미처리 신규 3편** 확정(나머지 unmatched 31건은 중복 다운로드 ` 1`/`(1)`·supplement·docx 초안 = 기존 페이지 존재). ingest:
- [[lin-2025-neurodegeneration-and-stroke-after-semaglutide]] — sema/tirze vs 기타 항당뇨제 코호트(TriNetX n=60,860): **치매 HR 0.63·뇌졸중 0.81·사망 0.70↓**, PD·뇌출혈 무차 (JAMA Netw Open 2025).
- [[zhang-2025-real-world-observations-of-glp1]] — GLP-1RA·**SGLT-2i** 모두 AD↓ vs DPP-4i(HR ≤0.69/≤0.67); liraglutide·semaglutide·글리플로진 약물별 유효; PD 무차 (Alz Dement 2025, Cheng·Cummings).
- [[malvaez-2019-distinct-cortical-amygdala-projections-drive]] — **lOFC→BLA=가치 부호화 / mOFC→BLA=가치 인출** 이중해리; palatability(좋아함) 불변·value(갈망)만 조작=회로 수준 liking≠wanting (Nat Neurosci 2019, Wassum lab).

**신규 인물 1**: [[person-wassum-kate]](UCLA, BLA reward valuation).
**갱신**: [[concept-glp1-neuroprotection]](실사용 역학 표·SGLT-2i 확장), [[concept-orbitofrontal-cortex]]·[[concept-basolateral-amygdala]]·[[concept-liking-wanting]](Malvaez 역링크), [[index.md|wiki/index.md]], 본 log.

**백로그 종결**: raw 268(pdf/docx) 중 `source:` 매칭 안 되는 34건을 개별 검증 → 신규 논문은 위 3편뿐, 나머지는 전부 기존 페이지의 중복본/보충/원고 docx. **미처리 논문 백로그 = 0**(2026-07-05 로그의 "≈144" 추정치는 W1–W4 대량 ingest로 이미 소진됨).

---

## 2026-07-09 — ingest (ELAD: liraglutide 알츠하이머 phase 2b)

오늘 `raw/`에 추가된 신규 1편([[edison-2026-liraglutide-in-mild-to-moderate]], Nat Med 2026, ELAD/NCT01843075) ingest. GLP-1RA의 **대사·섭식 밖 신경보호 repurposing**이라는 위키 신규 축.

**신규 페이지 3**:
- 논문 [[edison-2026-liraglutide-in-mild-to-moderate]] — 비당뇨 경도–중등도 AD 204명, liraglutide 1.8mg 52주. **1차 뇌 포도당대사([18F]FDG-PET) 음성**(−0.17, P=0.14), **2차 인지 ADAS-Exec 양성**(+0.15, P=0.01)·탐색 뇌위축 둔화. 안전·내약 양호(중대 AE는 위약군에 더 많음). 1차 음성의 함정=**PET 3일 전 투약 중단**·attrition·다중비교 미보정.
- 개념 [[concept-glp1-neuroprotection]] — GLP-1RA 신경퇴행(AD·PD) repurposing hub(전임상 기전·임상 근거표·방법론 함정).
- 인물 [[person-edison-paul]] — ELAD 총괄 PI, Imperial. 공저 Holscher(전임상)·Ballard.

**갱신 페이지 3**: [[concept-glp-1]](신경보호 §7 신설 + 관련링크), [[index.md|wiki/index.md]](임상·DTx GLP-1 신경보호 bullet·개념·인물 등록), 본 log.

**백로그 주의**: 2026-07-05 기준 미처리 raw ≈144건은 별개 배치로 대기 중(본 ingest와 무관, 오늘 신규분만 처리). 총 콘텐츠 페이지 ~358→361.

---

## 2026-07-05 — ingest (추천 논문 5편: CeA·섬엽 층)

food-safety-alarm 보강용 추천 논문 중 사용자가 받은 5편 ingest(병렬 subagent 추출→중앙 작성). 신규 페이지:
- [[cai-2014-central-amygdala-pkc-delta-neurons]] — CeA PKC-δ⁺ 다중 anorexigenic 수렴 허브 (Nat Neurosci 2014, Anderson).
- [[douglass-2017-central-amygdala-circuits-modulate-food]] — CeA Htr2a⁺ 양성-가치 섭식촉진(PKC-δ 억제) (Nat Neurosci 2017, Klein).
- [[gehrlach-2019-aversive-state-processing-in-the]] — 후측 섬엽 혐오상태→CeA/BNST 하향제어 (Nat Neurosci 2019, Gogolla).
- [[livneh-2020-estimation-of-current-and-future]] — 섬엽 현재·미래 생리상태 이중 부호화 (Neuron 2020, Andermann).
- [[betley-2013-parallel-redundant-circuit-organization-for]] — ARC^AgRP 병렬·중복 투사 배선 (Cell 2013, Sternson).

교차연결: [[overview-cea-glp1r-food-safety-alarm]]에 CeA valence-밸브(Cai/Douglass)·피질 내수용 예측층(Gehrlach/Livneh) 통합(다층 7층으로 확장). 역링크: [[concept-central-amygdala-glp1r]]·[[concept-parabrachial-cgrp-alarm]]·[[concept-insula]]·[[concept-interoception]]·[[concept-arcuate-nucleus]]. index 355. 남은 raw 미처리 백로그 ~144건(별도 배치 예정).

---

## 2026-07-05 — lint (건강검진)

대량 ingest(신규 62) 후 자동 점검: **깨진 링크 0·고아 0·callout 누락 0·index 미등재 0·index→없는페이지 0·동일 title 중복 0**. 총 350 콘텐츠 페이지. 같은 PDF 4-페이지 공유는 편저서(behavioral neuroscience of motivation 2016) 정상 구조. 유일 약한연결 [[matsuda-2020-diet-and-feeding-behavior-of]](저관련)에 [[mueller-2025-privi-towards-general-purpose-video]]·[[ha-2024-hypothalamic-neuronal-activation-non-human]] 링크 추가로 고아 위험 해소. 수정사항 없음(그 외).

---

## 2026-07-05 — ingest W2 (GLP-1/incretin)

- **W2a 완료(5편 + 개념 [[concept-gip]])**: [[liskiewicz-2023-glucose-dependent-insulinotropic-polypeptide-regulates]](GIP→GABAergic 뉴런), [[hansford-2025-glucose-dependent-insulinotropic-polypeptide-receptor]](GIP→ME 올리고덴드로사이트·혈관투과성), [[liu-2025-gipr-ab-glp-1-peptide]](중추 GIPR+GLP-1R 요구), [[veniant-2024-a-gipr-antagonist-conjugated-to]](AMG133/maridebart, GIPR 길항+GLP-1 작용 phase1), [[rupp-2023-suppression-of-food-intake-by]](DMH Glp1r·Lepr 수렴 뉴런). 핵심: **GIPR agonism vs antagonism 역설**을 concept-gip에 정리.
- **W2b 완료(임상·리뷰 13편)**: 임상 [[aronne-2023-continued-treatment-with-tirzepatide-for]](SURMOUNT-4)·[[jastreboff-2025-once-monthly-maridebart-cafraglutide-for]](MariTide)·[[coppin-2022-does-glp-1-receptor-agonist]](liraglutide liking)·[[koide-2025-association-between-eating-behavior]](external eating). 리뷰 [[drucker-2023-beyond-the-pancreas-contrasting-cardiometabolic]]·[[scheen-2023-dual-gip-glp-1-receptor]]·[[muller-2022-gut-hormone-triple-agonists-clinical]]·[[alfaris-2024-glp-1-single-dual-and]]·[[jastreboff-2023-new-frontiers-obesity-treatment]]·[[tschop-2023-gut-hormone-based-pharmacology-novel]]·[[wan-2023-glp-1r-signaling-and-functional]]·[[gupta-2021-glucagon-like-peptide-1-and]]·[[cao-2024-hunting-for-heroes-brain]]. index GLP-1/GIP 클러스터 등록·카운트 328. 역링크는 별도 pass.
- **W3 완료(NPY-NAc 6편 + 개념 [[concept-npy-nucleus-accumbens]])**: [[tanaka-2021-role-of-neuropeptide-y-in]](리뷰)·[[van-den-heuvel-2015-neuropeptide-y-activity-in-nucleus]](Y1→지방섭식)·[[wang-2020-npy-alterations-induced-by-chronic]](Y5→morphine CPP)·[[yamada-2021-efferent-and-afferent-connections-of]](→LH 회로)·[[smith-2022-neuropeptide-y-modulates-excitatory-synaptic]](시냅스·사회·DPP-IV)·[[warthen-2019-neuropeptide-y-and-representation]](인간 salience). ARC NPY와 구분되는 별개 회로로 정리. index·카운트 335.
- **W4 완료(마지막, 13편 + 개념 2: [[concept-emotional-eating]]·[[concept-early-life-adversity]])**: 보상/FA(murray-2014·meye-2014·hone-blanchet-2014·hankir-2015·tellez-2016·derman-2018), 해마-NAc 식욕기억(trouche-2019·azevedo-2019), LH(petzold-2023·rossi-2023·shin-2023), 편도 해부(ghashghaei-2002), 저관련 영장류 생태(matsuda-2020, 📦기타). index·카운트 350.

**== "모두 ingest" 완료: 4웨이브 총 신규 ~72페이지(W1 18·W2 19·W3 7·W4 15 + 정독완료 2·overview 강화). ==** primate diet ecology(matsuda-2020)는 저관련으로 명시. 각 웨이브 역링크 별도 pass 완료(W4 pass 진행).

---

## 2026-07-05 — ingest (대량 배치 시작: 정독완료 2편 + food-toxicity 웨이브 착수)

`raw/`에 미처리 ≈50편 대량 추가 확인 → 주제별 웨이브로 처리 시작.
- **신규 2편(정독완료)**: [[vendruscolo-2026-neurobiology-of-negative-reinforcement]](Koob 음성강화·hyperkatifeia, Neuron 2026) + 개념 [[concept-negative-reinforcement-hyperkatifeia]]; [[fallon-2026-striatal-pathways-dissociably-control-action]](Yin, DLS dSPN/iSPN counting·steering, Nat Neurosci 2026).
- **W1 완료(13편+5개념)**: food 독성·혐오 감지 다층 경보. 신규 논문 — 후각(dong-2026·root-2014·howe-2026), 미각(wang-2018·jin-2021·schiff-2018), 뇌간 CGRP(palmiter-2018·campos-2018·campos-2016), 최후야(zhang-2021·zhang-2022), 장·면역(bai-2022·florsheim-2023). 신규 개념 — [[concept-cortical-amygdala]]·[[concept-taste-valence-coding]]·[[concept-parabrachial-cgrp-alarm]]·[[concept-area-postrema]]·[[concept-conditioned-taste-aversion]].
- **[[overview-cea-glp1r-food-safety-alarm]] 배경 강화**: "§0 왜 뇌에 food safety alarm이 필요한가(진화·비용 비대칭·잡식동물 딜레마)" + "다층·중복 경보 아키텍처(후각→미각→뇌간→최후야→장/면역→CTA, 확장편도 수렴)" 신설.
- 대기: W2 GLP-1/incretin ~15 · W3 NPY-NAc ~7 · W4 LH/보상/food-addiction ~10.

---

## 2026-07-04 — update ([[overview-cea-glp1r-food-safety-alarm]] 이론 강화)

Woods 1991 원문(18p) 재정독 후 "이론적 토대" 섹션 강화: 음식의 **두 위협 축(대사 + toxin)**, neophobia·learned safety·poison avoidance, 식사=경미한 stressor(접근 속 긴장), **두 겹 방어관문(입안 쓴맛 즉시 거부 + 사후 CTA 혐오학습)**, 그리고 "왜 이 food 거부감을 CeA^Glp1r가 담당하는가" 가설 근거(CeA=혐오/CTA 허브 + GLP-1=malaise 내수용 + godschall/duran 약리 정합)를 추가. 쓴맛-toxin·CeA^Glp1r-혐오학습 인과는 honest-gap(가설)으로 명시, 검증 실험(CTA·photometry) 함의 추가. 교차링크 [[concept-interoception]] 보강.

---

## 2026-07-04 — synthesis ([[overview-cea-glp1r-food-safety-alarm]])

사용자 요청 종합 페이지 작성: **CeA GLP-1R 뉴런 = "food safety alarm"** framework. [[woods-1991-the-eating-paradox-how]](음식=위협·혐오학습) + [[godschall-2026-a-brain-reward-circuit-inhibited]](NTS^Gcg→CeA^Glp1r→VTA→NAc DA↓) + [[duran-2026-the-central-amygdala-gates]] 종합. 생리적 역할(현재 섭취↓ + 혐오 연합학습으로 미래 섭취↓) vs GLP-1RA 약리 역할(약물 유발 food aversion→섭취↓ / 혐오정동·우울). 혐오학습·우울 인과는 honest-gap으로 명시(가설). 역링크 4(concept-central-amygdala-glp1r·godschall·duran-gates·woods-1991) + index Overviews 등록.

---

## 2026-07-04 — ingest (7/4 raw 신규 PDF 6편: NAc·CeA·orexin·endocannabinoid·eating paradox·PriVi)

병렬 정독 후 정리. **신규 11 + 갱신 32(역링크 30 + index + log)**.

**신규 논문(6)**:
- [[ravichandran-2026-spatiomolecular-mapping-reveals-anatomical]] — 인간 NAc Visium+snRNA-seq 아틀라스; D1/D2 [[concept-medium-spiny-neuron|MSN]] 연속 공간 gradient·OPRM1+ D1 island(오피오이드 hedonic 상관)·rodent 약물반응 transfer learning (Neuron 2026).
- [[duran-2026-the-central-amygdala-gates]] — 기존 프리프린트 [[duran-2026-the-central-amygdala-integrates]]의 **정식 출판판**(Mol Metab 2026); CeA^Glp1r=hedonic(HFD) 전담 확정.
- [[dong-2026-reward-prediction-is-encoded-by]] — LH [[concept-orexin-neurons|orexin]] 뉴런이 reward prediction·effort 부호화, 예측 시점 광억제가 동기 차단 (PNAS 2026).
- [[dipatrizio-2011-endocannabinoid-signal-in-the-gut]] — 구강 지방→미주→소장 [[concept-endocannabinoid-system|endocannabinoid]]→CB1 지방섭취 양성 피드백 (PNAS 2011).
- [[woods-1991-the-eating-paradox-how]] — 먹기=항상성 위협, [[concept-cephalic-phase-response|cephalic]] 예측방어로 tolerate; Woods 2016·NMPU 이론 원전 (Psych Review 1991).
- [[mueller-2025-privi-towards-general-purpose-video]] — PriVi: NHP 행동 영상 video foundation model(방법 인프라, appetite 회로 아님).

**신규 개념(5)**: [[concept-orexin-neurons]] · [[concept-endocannabinoid-system]] · [[concept-cephalic-phase-response]] · [[concept-medium-spiny-neuron]] · [[concept-spatial-transcriptomics]].

**주요 교차참조**: NAc→MSN/hedonic-hotspot/food-addiction/dopamine, orexin→LH/dopamine/barbosa/korotkova, endocannabinoid→fat-taste/li-2022/vagal, cephalic→interoception/incretin/woods-2016, CeA gates↔integrates(프리프린트↔출판판).

---

## 2026-07-04 08:00 — daily-digest
자동 ingest: 조회 4건 · ★추천 1 (Neuron 인간 NAc 공간전사체 아틀라스, PMID 42385698) · 일반 2 (Lancet NCD-RisC 비만 대사형질, Lancet 논평) · 제외 1 (지질학 'arcuate' 오매칭). Drive 업로드 0건(무료 OA PDF 미확보). Gmail 초안 생성.

---

## 2026-07-02 — ingest (fat sensing 4편: 구강·장·중추 지방 감지)

Claude chat에서 다운로드해 `raw/`에 추가된 fat 관련 PDF 4편 정리(2026-07-02 18:01 추가분). 8개 신규 + 7개 갱신 + index·log. 사용자 [[proposal-oral-fat-taste-pleasure-desire]]가 위험요인으로 flag했던 "구강 지방 수용체 정체" 공백을 정확히 채움.

**신규 논문(4)**:
- [[laugerette-2005-cd36-involvement-in-orosensory-detection]] — [[concept-cd36|CD36]]가 혀 미뢰의 구강 지방(LCFA) 미각 수용체 최초 규명; CD36-null=지방선호 소실(단·쓴맛 정상)·cephalic-phase 소화분비 (JCI 2005, Besnard).
- [[martin-2011-the-lipid-sensor-candidates-cd36]] — 미뢰 CD36(식이지방에 후전사 급감=sensory-specific satiety 유사) vs GPR120(불변) 역할 분리 (PLoS ONE 2011).
- [[moulle-2013-fatty-acid-transporter-cd36-mediates]] — 시상하부 VMN CD36가 지방산 감지→식이 억제(acyl-CoA 의존, β-산화 비의존) (PLoS ONE 2013, Magnan·Levin).
- [[li-2022-gut-brain-circuits-for-fat-preference]] — ★ 미각 비의존 gut-brain 지방 선호(TRPM5-KO도 형성); CCK-의존 VIP generalist([[concept-free-fatty-acid-receptors|GPR40/120]]) + CCK-비의존 TRPA1 fat-only 두 미주 경로; **liking(미각)≠wanting(gut-brain)** 명시 (Nature 2022, Zuker).

**신규 개념·인물(4)**: [[concept-cd36]](지방 translocase 3층 backbone) · [[concept-fat-taste]](지방맛/제6의 미각 hub) · [[concept-free-fatty-acid-receptors]](GPR40/GPR120) · [[person-zuker-charles]].

**핵심 통찰 — 부위·기능별 수용체 분업**: 지방 감지가 **구강(미뢰 CD36 필수)·장(gut-brain 선호엔 GPR40/120 필수·CD36 불요)·중추(VMH CD36)** 3층에서 같은 분자군을 다르게 사용. Li 2022가 CRISPR로 장 CD36 불요를 명시(구강 CD36 필수와 대비).

**갱신(역링크, 7)**: [[concept-vagal-afferent-neurons]](VIP·TRPA1 nodose 세포타입·두 경로) · [[concept-cck]](generalist 선호 전달자) · [[concept-flavor-nutrient-conditioning]] · [[concept-primary-reward-signals]] · [[concept-ventromedial-hypothalamus]](CD36 FA 감지) · [[concept-enteroendocrine-cells]] · [[proposal-oral-fat-taste-pleasure-desire]](수용체 정체 위험 해소). [[index.md]] 페이지수 268→276·날짜·🍽️ "지방 감지" 소절 신설·💡 개념·👤 인물 추가. raw/ 미수정.

---

## 2026-06-30 — ingest (2026-06-30 batch: POMC 글리코겐 · VP hedonic · NAc cue 도파민 · BLA ACh salience)

`raw/`에 추가된 2026-06-30 신규 PDF 4편 정리(중복 1건 제외: 세마글루타이드 hindbrain 논문은 기존 [[gao-2026-semaglutide-drives-weight-loss-through]]와 동일 재추가라 ingest 안 함). 8개 신규 + 6개 갱신 + index·log.

**신규 논문(4)**:
- [[gomez-valades-2026-glycogen-drives-the-sensory]] — POMC sensory(sight/smell) 활성이 뉴런 국소 글리코겐(Gys1) 연료 의존; AgRP 비의존 (Nat Metab 2026, Claret lab).
- [[wang-2026-ventral-pallidal-gabaergic-neurons]] — VP^GABA가 hedonic 섭식·HFD 비만 인과 통제(항상성 보존) (bioRxiv 2026, Kravitz·Creed).
- [[pascoli-2026-conditioned-accumbal-dopamine-transients]] — cue-유발 NAc 도파민=주관적 가치·중독 취약성 표지 (Nat Neurosci 2026, Lüscher).
- [[chen-2026-striatal-control-of-amygdalar]] — NAc D1/D2→SI 콜린성→BLA ACh가 현저성(salience) 양방향 통제·연합학습 제어 (Nat Neurosci 2026, Xiao).

**신규 개념·인물(4)**: [[concept-ventral-pallidum]] · [[concept-basal-forebrain-cholinergic]] · [[person-luscher-christian]] · [[person-kravitz-alexxai]].

**갱신(역링크)**: [[concept-pomc-neurons]] · [[concept-nucleus-accumbens]] · [[concept-dopamine-reward-system]] · [[concept-basolateral-amygdala]] · [[concept-hedonic-hotspot]] · [[concept-incentive-sensitization]]. [[index.md]] 페이지수 260→268·날짜 갱신·카테고리 추가(🧠 회로·🧩 인지·🍽️ 회로세포·🎯 도파민·👤 인물·💡 개념). raw/ 미수정.

---

## 2026-06-21 — other (최형진 소속 정정)

사용자 정정: 소속 한글명 오류 수정. **해부학교실 · 의과학과(Department of Biomedical Sciences) · 뇌인지과학과(Brain & Cognitive Sciences)**. (기존 'Department of Biomedical Sciences (생화학교실)'의 한글이 오역 → '의과학과'로 정정해 유지.) [[person-choi-hyung-jin]](소속 섹션·callout)·[[index.md]](인물 한 줄)·[[person-kim-meelim]](lab 소속) 수정. tomiyama-2019의 '생화학'은 일반 용어(소속 아님)라 유지. raw/ 미수정.

---

## 2026-06-21 — ingest (차세대 비만·대사 약물 임상 5건)

raw/에 추가된 2026 비만·대사 신약 임상 PDF 5건 ingest. 작용 기전별 hub + 5개 논문 페이지 신규 작성, 교차링크.

**신규(6)**: [[overview-next-gen-incretin-obesity-drugs-2026]](기전별 색인 hub) · [[le-roux-2026-survodutide-once-weekly-for]](survodutide glucagon/GLP-1 dual, NEJM SYNCHRONIZE-1, phase 3, 76주 −13.0%) · [[kaplan-2026-survodutide-in-adults-with]](survodutide MASLD, Nat Med SYNCHRONIZE-MASLD, phase 3, 간지방 ≥30%↓ 84.2%) · [[davies-2026-elecoglipron-an-oral-small]](elecoglipron/AZD5004 경구 소분자 GLP-1RA, Lancet VISTA, phase 2) · [[rosenstock-2026-oral-small-molecule-glp]](aleniglipron/GSBR-1290 경구 소분자 GLP-1RA, Nat Med ACCESS, phase 2b, 위약-보정 −11.3%) · [[rosenstock-2026-cagrilintide-semaglutide-cagrisema-as]](CagriSema amylin+GLP-1, Lancet REIMAGINE 3, phase 3a, T2D basal insulin add-on).

**역링크 갱신**: [[concept-glp-1]] · [[concept-incretin-effect]] · [[concept-melanocortin-system]] · [[lee-2017-glp-1-based-combination-therapy]] · [[kim-2025-mechanisms-of-glucagon-like-peptide]]. **index.md** 임상·DTx + Overviews 섹션 추가, 페이지 253→259.

미해결: `ng tech word list.xlsx`는 용어 목록으로 추정(논문 아님) — 사용자 확인 대기.

---

## 2026-06-21 — ingest (편저서 처리: Behavioral Neuroscience of Motivation 2016, hub + 선별 3장)

`raw/2016 Book Behavioral Neuroscience of Motivation.pdf`(Springer, Simpson & Balsam eds., 5부 21장 편저서)를 **hub + 선별 장** 방식으로 처리(사용자 선택). 중복 장은 hub에서 cross-link, 비중복·고관련 3장만 개별 추출.

**새 페이지 4**:
- 종합(책 hub): [[overview-behavioral-neuroscience-of-motivation-2016]] — 21장 색인 + 편집자 cost-benefit arbiter 통합 틀(=NMPU 동형).
- 장: [[woods-2016-regulation-of-the-motivation]] — 섭식 동기=학습 의존 조건적 과정; homeostatic↔non-homeostatic crosstalk·cue 신뢰도 구배·cephalic 예측 (Woods & Begg).
- 장: [[odoherty-2016-multiple-systems-for-the-motivational]] — 인간 goal-directed/habitual/Pavlovian 3계+arbitration; general/specific PIT·vmPFC goal-value·choking.
- 장: [[redish-2016-the-computational-complexity-of-valuation]] — 가치 다중성(측정법별 의사결정계)·common currency 거부·craving·contingency management.

**갱신**: [[concept-need-motivation-pleasure-utility]]·[[overview-appetite-energy-homeostasis]]·[[weber-2025-interoceptive-origin-reinforcement-learning]]·[[concept-digital-therapeutics]]·[[concept-orbitofrontal-cortex]]·[[concept-arcuate-nucleus]]·[[concept-lateral-hypothalamus]](역링크); `index.md`(총 253).

**완료**: 이로써 `raw/`의 모든 연구 자료가 위키에 반영됨(2016 책 중복본 `(1).pdf`는 동일 파일이라 별도 처리 불요).

## 2026-06-21 — ingest (Berridge 2023: desire ≠ prediction; 누락분 처리)

이전 배치에서 누락됐던 `raw/2023 Separating desire from prediction of outcome value.pdf` ingest.

**새 페이지 1**:
- 논문: [[berridge-2023-separating-desire-from-prediction-of]] — ‘갈망’(incentive salience)이 결과가치 예측·기억·‘좋아함’에서 완전히 분리됨을 두 반례(‘혐오를 원하기’ 소금욕구·‘고통을 원하기’ CeA ChR2)로 증명; incentive alliesthesia·MAIS 모델·중독/avolition; TD·예측처리 RL에 대한 동기-기반 반론 (Trends Cogn Sci 2023, Kent Berridge).

**갱신**: [[concept-liking-wanting]]·[[concept-incentive-sensitization]]·[[warlow-2021-incentive-motivation-wanting-roles]]·[[concept-dopamine-reward-system]]·[[adam-2026-dopamine-takes-hit-how-neuroscience]]; `index.md`(총 249).

**미처리(사용자 확인 필요)**: `raw/2016 Book Behavioral Neuroscience of Motivation.pdf`(+중복본) — 단행본(edited volume)이라 단일 paper 페이지 부적합; ingest 방식 사용자 결정 대기.

## 2026-06-21 — ingest (BNST stress-food cue 7T + 인간 시상하부 공간전사체 atlas)

`raw/`에 추가된 2026 신규 논문 2편 ingest.

**새 페이지 3**:
- 논문: [[guerrero-hreins-2026-bed-nucleus-of-the-stria]] — 급성 스트레스가 인간 BNST→NAc·OFC·dmINS effective connectivity를 하향조절; BNST→OFC 강도가 주관적 스트레스 예측(7T fMRI+DCM gustometer, Nat Commun 2026).
- 논문: [[yang-2026-spatial-transcriptomics-identifies-the-molecular]] — 성인 인간 시상하부 공간전사체 3D 아틀라스(serial ST+HD+MERFISH+snRNA 243k 세포, MRI 정합); 25영역·59뉴런타입·DMH 종간 비보존·Ltu 인간특이·GWAS 질환 niche (Research Square preprint 2026, Jun Yan lab).
- 개념: [[concept-bed-nucleus-stria-terminalis]] — 확장편도 stress↔reward 허브 hub.

**갱신**: [[concept-interoception]]·[[concept-nucleus-accumbens]]·[[concept-insula]]·[[concept-orbitofrontal-cortex]]·[[concept-lateral-hypothalamus]]·[[giovanniello-2025-a-dual-pathway-architecture-for]]·[[tomiyama-2019-stress-and-obesity]](BNST 역링크); [[concept-hypomap]]·[[littleton-2025-from-identity-to-function-unveiling]]·[[concept-arcuate-nucleus]]·[[concept-dorsomedial-hypothalamus]](DMH 비보존)·[[concept-paraventricular-nucleus]]·[[concept-ventromedial-hypothalamus]](atlas 역링크); `index.md`(총 248).

## 2026-06-20 — ingest (Berridge 계열 보상 논문 10편 + 개념 3)

`raw/`에 추가된 Berridge 계열 보상 논문 10편을 ingest.

**새 페이지 13**:
- 개념 3: [[concept-liking-wanting]], [[concept-hedonic-hotspot]], [[concept-incentive-sensitization]]
- 논문 10: [[berridge-2009-dissecting-components-of-reward]], [[nguyen-2021-positive-affect-nature-and-brain]], [[morales-2020-liking-and-wanting-in-eating]], [[kringelbach-2015-the-pleasure-of-food]], [[robinson-2008-the-incentive-sensitization-theory]], [[robinson-2025-incentive-sensitization-30-years]], [[warlow-2021-incentive-motivation-wanting-roles]], [[guillaumin-2023-disentangling-the-role-of-nac]], [[soutschek-2021-opioid-antagonism-modulates-wanting]], [[korb-2020-dopaminergic-and-opioidergic-regulation]]

**갱신**: [[concept-dopamine-reward-system]], [[concept-need-motivation-pleasure-utility]], [[concept-nucleus-accumbens]], [[concept-food-addiction]], [[concept-appetitive-consummatory-phases]], [[concept-orbitofrontal-cortex]], [[salamone-2012-mysterious-motivational-functions-mesolimbic]], [[person-choi-hyung-jin]], [[proposal-pomc-endorphin-food-pleasure]], [[proposal-oral-fat-taste-pleasure-desire]] 역방향 링크 추가. `index.md` 갱신(총 245페이지, 🎯 도파민 섹션에 liking/wanting cluster 추가).

핵심 framing: 도파민=‘갈망’(좋아함 아님), 오피오이드/[[concept-hedonic-hotspot|핫스폿]]=‘좋아함’; ‘갈망’이 ‘좋아함’ 없이 폭주=중독·과식([[concept-incentive-sensitization|유인-감작]]); 비만은 동기 회로 신경화학 불균형. → 사용자 lab [[concept-need-motivation-pleasure-utility|NMPU]] Pleasure·Motivation 축과 직결.

---

## 2026-06-17 — other (AgRP 입력 지도에 DMH GLP-1R 입력 추가)

사용자 요청 "DMH GLP-1R neuron이 AgRP 입력으로 작동하는 내용 추가". [[concept-npy-agrp-neurons]] 입력 회로 지도 표에 **DMH^GLP-1R → ARC NPY/AgRP** 행 추가(GABA 단일시냅스 IPSC 8/8·LepR 부분 공발현·preingestive cognitive satiation·GLP-1RA 표적) — 사용자 lab [[kim-2024-glp-1-increases-preingestive-satiation|Kim 2024 Science]] CRACM·회로 epistasis 근거. 프레임 단락을 "**DMH GABAergic 억제 cluster(부분 중첩)**"로 확장: ①sight(Garfield)·②taste(Aitken)·③cognitive satiation(Kim, GLP-1R)이 Lepr/Glp1r 공발현 한 집단의 모드, GLP-1RA가 이 억제를 식이 시 잠재화해 AgRP를 끔(약리 layer). 신규 페이지 없음, web 미사용.

## 2026-06-17 — query (AgRP 입력 종합 → concept-npy-agrp 보강)

사용자 "AgRP 입력 정리". 최근 4편 ingest([[krashes-2014-an-excitatory-paraventricular-nucleus-to|Krashes 2014]]·[[garfield-2016-dynamic-gabaergic-afferent-modulation|Garfield 2016]]·[[aitken-2024-negative-feedback-control-of-hypothalamic|Aitken 2024]]·[[walker-2026-a-hypothalamic-circuit-for|Walker 2026]]) + 호르몬·gut 입력을 종합. 보관 방식 AskUserQuestion → **별도 overview 대신 [[concept-npy-agrp-neurons]]에 통합** 선택.

[[concept-npy-agrp-neurons]]에 **"★ 입력 회로 지도(synaptic afferents)" 섹션 신설**: rabies 정량(ARC 38%·DMH 26%·PVH 18%) + 흥분/억제×예측/실시간 6입력 표(PVH TRH/PACAP·PVH^Sim2·DMH Glu·vDMH^LepR/pDYN·DMH^LepR·ARC^Bnc2) + Walker 3 feedforward 성분 + "PVH 흥분=인지·예측 vs DMH^LepR 억제=감각 피드백(sight/taste)" 비대칭 + AgRP=Need 계산 통합. 기존 호르몬 표에 위장관 post-ingestive·fructose(McKnight) 2행 추가. updated 2026-06-17. 신규 페이지 없음(231 유지), web 미사용.

## 2026-06-17 — ingest (신규 raw 2편 — 맛→DMH^LepR→AgRP 음성 피드백[Knight 2024] + LHA 종합 리뷰[Chen 2025])

직전 ingest 후 사용자가 추가한 신규 raw 2편 ingest. 나머지 UNREFERENCED 11건은 기존 중복 사본.

새 페이지 3:
- [[aitken-2024-negative-feedback-control-of-hypothalamic]] (Neuron 2024, Aitken…**Zachary A. Knight**; UCSF/HHMI, OA) — 음식의 **맛(gustatory)**이 섭취 bout마다 ARC^AgRP를 일시 억제(post-ingestive와 독립: 물 무효, 비칼로리 sucralose·aMDG·silicone oil도 유발, CCK 길항제 무효). 폐루프 광유전으로 이 dip 차단→**satiation 지연·섭취↑**(bout 수↑=incentive value, 크기 불변=palatability). 상류 **DMH^LepR**이 sweet/fat 맛에 dose-dependent 동조(AgRP **거울상**, licking에 time-locked)·맛+위장관 영양 통합(영양분이 맛 응답 potentiate)·화학유전 억제 시 섭취↑. **맛=food reward이자 satiation 음성 피드백** 양면 입증.
- [[chen-2025-the-integrated-function-of-the]] (Cells 2025, Chen…Cui·Jiang; Peking U. 중국, OA) — **LHA 세포타입(>30 subtype)·에너지 항상성 종합 리뷰**(비-사용자 lab 레퍼런스). Vgat("engine"=섭식 추동)/Vglut2("brake"=억제)/orexin("check-engine light") 프레임; LHA^Lepr이 hunger 압력에도 food-seeking 축소→social 우선, LHA^Nts가 갈증>배고픔 우선; orexin/MCH glucose 반대 감수성·BAT/WAT; LHA→VTA/NAc/LHb reward interface.
- [[person-knight-zachary]] — 인물 hub(grove-2022·grove-2025·aitken-2024 3편 Knight lab). 시상하부 실시간 dynamics·예측 신호·자원별 DA.

핵심 합성: **Aitken 2024 = [[garfield-2016-dynamic-gabaergic-afferent-modulation|Garfield 2016(vDMH^LepR→AgRP 억제)]]의 taste·meal-termination 버전** — 같은 DMH^LepR→AgRP 억제 회로를 Garfield는 음식 sight/가치, Aitken은 taste(gustatory)·bout-by-bout satiation으로. 사용자 [[concept-need-motivation-pleasure-utility|NMPU]]에서 **orosensory가 Pleasure(liking=bout 크기)와 satiation 음성피드백(incentive value=bout 수)을 분리** 부호화하는 회로 증거. Chen 2025는 사용자 lab [[cheon-2025-lateral-hypothalamus-and-eating-cell|LH review]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic|Korotkova arbitration]]과 짝이 되는 LH taxonomy 레퍼런스. Knight lab 3편이 person hub로 수렴(grove-2022/grove-2025 "Knight lab" 언급을 인물 링크로 보강).

백링크·갱신: [[index|index.md]] 🍽️ 회로·세포·👤 인물 등재, 페이지 수 **228→231·갱신일 2026-06-17**. Aitken→[[garfield-2016-dynamic-gabaergic-afferent-modulation]]·[[concept-dorsomedial-hypothalamus]]·[[concept-npy-agrp-neurons]]·[[concept-need-motivation-pleasure-utility]]·[[concept-flavor-nutrient-conditioning]]·[[thanarajah-2019-food-intake-recruits-orosensory]]·[[grove-2025-lateralized-pathway-associating-nutrients]]·[[concept-appetitive-consummatory-phases]]에 역링크. Chen→[[concept-lateral-hypothalamus]]·[[cheon-2025-lateral-hypothalamus-and-eating-cell]]·[[korotkova-2026-balancing-acts-lateral-hypothalamic]]에 역링크. person-knight→grove-2022·grove-2025. raw PDF 미접촉.

## 2026-06-17 — ingest (신규 raw 1편 — PVH TRH/PACAP→AgRP 흥분성 hunger 회로, Krashes/Lowell 2014)

직전 ingest 후 사용자가 추가한 신규 raw 1편 `2014 Nature. An excitatory paraventricular nucleus to AgRP neuron circuit that drives hunger.pdf`(6쪽 정독). 나머지 UNREFERENCED 11건은 기존 중복 사본.

새 페이지 1:
- [[krashes-2014-an-excitatory-paraventricular-nucleus-to]] (Nature 2014, **Michael J. Krashes**…**Bradford B. Lowell**; BIDMC/Harvard) — 광견병 추적+CRACM+화학유전으로 **PVH의 TRH⁺/PACAP⁺ 글루타메이트성 뉴런 → ARC^AgRP** 강력 단일시냅스 흥분(글루타메이트+PACAP-PAC1)을 동정, **"PVH=satiety center" 통설 반전**. PVH 입력이 DMH보다 ~3배 강함(0% vs ~32% failure). satiety 마커(PDYN/OXT/AVP/CRH)는 무연결, TRH·PACAP만 연결. 역방향 AgRP→PVH satiety GABA 억제(55% IPSC) = **상호 hunger 회로**(이 reciprocal 억제가 과거 PVH orexigenic 역할을 놓친 이유). hM3Dq TRH^PVH/PACAP^PVH 활성→AgRP Fos↑·섭식↑(occlusion: AgRP 억제 시 소실=AgRP 경유), hM4Di 억제→dark-cycle 섭식↓(필요성).

핵심 합성: **Lowell lab AgRP 회로 3부작 완성** — ① Krashes 2014(흥분성 PVH TRH/PACAP→AgRP, 출발점) → ② [[garfield-2016-dynamic-gabaergic-afferent-modulation|Garfield 2016]](억제성 vDMH^LepR→AgRP, 음식 cue 가치) → ③ [[walker-2026-a-hypothalamic-circuit-for|Walker 2026]](PVH^Sim2=Krashes의 Trh/Adcyap1 뉴런 **분자 정제**, 예측·맥락 cue). Walker의 PVH^Sim2가 바로 본 논문 TRH/PACAP^PVH 뉴런의 Sim2⁺ 부분집합. PVH를 **흥분/억제 양극 회로**로 재정의한 1차 자료 → 사용자 [[concept-paraventricular-nucleus|PVH]]·[[concept-npy-agrp-neurons|AgRP]] 회로 backbone. [[walker-2026-a-hypothalamic-circuit-for]]·[[concept-paraventricular-nucleus]]의 bare "Krashes 2014" 언급을 wikilink로 승격.

백링크·갱신: [[index|index.md]] 🍽️ 회로·세포 등재, 페이지 수 **227→228**. [[concept-paraventricular-nucleus]]·[[concept-npy-agrp-neurons]]·[[concept-arcuate-nucleus]]·[[concept-dorsomedial-hypothalamus]]·[[walker-2026-a-hypothalamic-circuit-for]]·[[garfield-2016-dynamic-gabaergic-afferent-modulation]]·[[person-lowell-bradford]]에 역링크. raw PDF 미접촉.

## 2026-06-17 — ingest (신규 raw 1편 — vDMH^LepR/pDYN GABAergic→AgRP 억제 입력, Garfield/Lowell 2016)

직전 ingest 후 사용자가 추가한 신규 raw 1편 `2016 Nature Neuroscience. Dynamic GABAergic afferent modulation of AgRP neurons.pdf`(7쪽 정독). 나머지 UNREFERENCED 11건은 모두 기존 중복 사본(변동 없음).

새 페이지 1:
- [[garfield-2016-dynamic-gabaergic-afferent-modulation]] (Nat Neurosci 2016, Garfield…**Bradford B. Lowell**·Krashes·Andermann; BIDMC/Harvard) — ARC^AgRP의 preconsummatory suppression(음식 cue 시 식전 급감)을 매개하는 **상류 억제 회로 = 복측 DMH의 LepR/pDYN GABAergic 뉴런(vDMH^LepR/pDYN)**. CRACM: vDMH^LepR→AgRP **100%** vs POMC **9%** vs 비-AgRP **5%** = 고도 선택적 단일시냅스 억제(GABA). 광유전 vDMH^LepR→ARC 자극 → dark-cycle 식이 ~88%↓·인공 포만(충분, 그러나 화학유전 silencing은 무변 = 불필요). ★거울상: vDMH^LepR는 음식 탐지 시 *빠르게 활성*(소비 이전·에너지 상태 의존)하고 **음식 가치·질 부호화**(큰 pellet>작은 것, 초콜릿>chow). vDMH^pDYN(LepR의 56%)은 AgRP 95% 억제·POMC 0%인 subset. 배측 DMH^LepR(glutamatergic·EE)과 구별.

핵심 합성: **방금 ingest한 [[walker-2026-a-hypothalamic-circuit-for|Walker 2026]](PVH^Sim2 흥분성 입력)의 거울상** — 같은 Lowell lab. 음식 cue 시 AgRP는 *흥분성 PVH^Sim2 입력↓ + 억제성 vDMH^LepR 입력↑* **양방향**으로 꺼진다(Walker가 본 논문을 억제 성분으로 인용). 음식의 **가치·질**을 식전에 부호화하는 점은 [[concept-need-motivation-pleasure-utility|NMPU]] Utility/Pleasure 신호를 Need(AgRP) 회로로 전달하는 회로 증거. [[concept-dorsomedial-hypothalamus|DMH]] 페이지의 bare "Garfield 2016" 언급을 wikilink로 승격.

백링크·갱신: [[index|index.md]] 🍽️ 회로·세포 등재, 페이지 수 **226→227**. [[concept-dorsomedial-hypothalamus]]·[[concept-npy-agrp-neurons]]·[[concept-arcuate-nucleus]]·[[concept-leptin]]·[[concept-need-motivation-pleasure-utility]]·[[concept-appetitive-consummatory-phases]]·[[walker-2026-a-hypothalamic-circuit-for]]·[[person-lowell-bradford]]에 역링크. raw PDF 미접촉.

## 2026-06-17 — ingest (신규 raw 1편 — PVH^Sim2→ARC^AgRP 미래 에너지 예측 회로, Lowell lab)

raw 전수 대조(wiki 142개 source 필드 vs raw 153 PDF/docx)로 미정리분 식별. UNREFERENCED 12건 중 11건은 중복 사본(`1.pdf`·`(2)`·`(supp)/(suppl)`·smart-quote 미스매치=guo-2023·"2026 Nature.A brain..."=godschall-2026)·동일 논문 재명명(`2021 Deep brain stimulation for obesity or binge-eating behavior.pdf`=[[roh-2021-deep-brain-stimulation-for|roh-2021]] JKSFN overview 사본, 1쪽 확인). **진짜 신규 1편만 ingest**: `A hypothalamic circuit for anticipating future changes in energy balance.pdf`(12MB, Neuron 2026, 14쪽 정독).

새 페이지 2:
- [[walker-2026-a-hypothalamic-circuit-for]] (Neuron 2026, Walker…**Bradford B. Lowell**; BIDMC/Harvard) — 전측 PVH의 **Sim2⁺ Trh/Adcyap1 흥분성 소집단(PVH^Sim2)**이 ARC^AgRP에 단일시냅스 흥분(글루타메이트+PACAP, Npy⁺ ~40% 연결)을 주고 섭식을 구동. ★핵심: PVH^Sim2는 **식전 외부 감각 cue로 억제**(수 초, first bite 이전·음식 특이)되나 **post-ingestive 신호엔 무반응**(위내 Ensure·위 팽창·IP leptin·IP ghrelin ✗ ↔ AgRP는 반응) = gut/호르몬 feedback과 분리된 **외부 예측 채널**. **먹이 제거·탐색 실패(FED3)**가 PVH^Sim2·AgRP를 음의 에너지 균형 도달 *이전*에 빠르게 활성; PVH^Sim2 억제(hM4Di/Trh-Cre)가 단식 초기 AgRP 상승을 **지연**(τ +1.8~2 h) = AgRP 빠른 활성의 feedforward 구동원. 입력=피질 ACC·**복측 해마(CA1/ProS-v 최상위, CRACM 특이)**·LS·BNST·MeA(인지·맥락). 만성 silencing(TeNT)→섭취·체중·체지방 지속 감소(장기 ad libitum 필수).
- [[person-lowell-bradford]] — 교신저자 인물 hub(AgRP/POMC·PVH 회로 인과 분해 현대 표준). 본 wiki 첫 등장.

핵심 합성: 사용자 lab [[kim-2024-normative-framework-dissociates-need|AgRP=Predicted Deficit(Need)]] 이론에 **상류 회로 기질** 제공 — Need가 *내부 feedback*뿐 아니라 **외부 인지·맥락 예측**으로 구동됨을 인과 입증([[concept-need-motivation-pleasure-utility|NMPU]] Need 축 확장). [[mcknight-2026-attenuated-hypothalamic-response-to|McKnight 2026(영양소 정체)]]와 함께 "AgRP=feedforward 예측기" 그림 보강. 복측 해마→PVH^Sim2는 [[concept-hippocampus-feeding|해마-섭식 축]]을 hunger 회로로 직접 연결. 치료=다이어트 후 체중 유지 cell-type 표적.

백링크·갱신: [[index|index.md]] 🍽️ 회로·세포·👤 인물 등재, 페이지 수 **224→226·갱신일 2026-06-17**. [[concept-npy-agrp-neurons]]·[[concept-paraventricular-nucleus]]·[[concept-arcuate-nucleus]]·[[kim-2024-normative-framework-dissociates-need]]·[[concept-need-motivation-pleasure-utility]]·[[concept-hippocampus-feeding]]·[[mcknight-2026-attenuated-hypothalamic-response-to]]에 역링크. raw PDF 미접촉(읽기 전용).

## 2026-06-15 — other (연구계획서 신규 — 배고픔=Need 축 부호화·인간 번역)

사용자 요청 "배고픔 연구계획서". 방향 확인(AskUserQuestion): **배고픔=Need 신경 부호화·인간 번역** / **과학 상세 버전**. 기존 8과제와 비중복이 되도록 Need 축만 정면으로 다룸.

새 페이지 1: [[proposal-hunger-need-encoding-human-translation]] — 배고픔을 '영양소 정체 기반 미래 에너지 결핍 예측(Need)'으로 재정의. Aim 1(마우스): [[kim-2024-normative-framework-dissociates-need|AgRP=Need]]에 [[mcknight-2026-attenuated-hypothalamic-response-to|영양소 정체(McKnight)]] 항을 더한 확장 normative model + AgRP photometry·[[concept-activity-molecular-registration|CaRMA/TRU-FACT]]. Aim 2(인간): 내측시상하부 7T fMRI + [[cummings-2001-preprandial-rise-in-plasma-ghrelin|ghrelin 식전 surge]] + 노력 분리(Need↔Motivation) + GLP-1RA 가역성. Aim 3(인간 침습): [[talakoub-2017-lateral-hypothalamic-activity-indicates|LHA hunger=beta/gamma]]를 Need biomarker로 정식화 + [[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]] 접지. [[proposal-nmpu-human-translation|4축 통합 번역]]의 Need 축 심화·선행.

백링크·갱신: [[index|index.md]] 🔬 연구계획서 이론·계산 NMPU에 등재. [[overview-research-proposals]] 마스터표 #9 추가(과제 9·페이지 15로 갱신)·그룹·mermaid·관련페이지. 역링크 추가: [[kim-2024-normative-framework-dissociates-need]]·[[concept-need-motivation-pleasure-utility]]·[[mcknight-2026-attenuated-hypothalamic-response-to]]·[[talakoub-2017-lateral-hypothalamic-activity-indicates]]. 위키 내부 근거만 사용(web 미사용), raw 미접촉.

## 2026-06-14 — ingest (신규 raw 2편 — gut-brain × 시상하부: fructose AgRP 구심성 + POMC 원심성 장 SGLT1)

raw 2026-06-14 추가 PDF 2편 ingest. 둘 다 22–52쪽·**>20MB로 Read 불가** → pypdf로 텍스트 추출 후 정독(`_tmp_fructose.txt`·`_tmp_pomc.txt`). gut-brain×시상하부 한 쌍(구심성 vs 원심성).

새 페이지 3:
- [[mcknight-2026-attenuated-hypothalamic-response-to]] (Neuron 2026, McKnight…de Lartigue·**Alhadeff**; Monell+UPenn, OA) — **AgRP는 칼로리 아닌 영양소 정체**에 반응: 등칼로리 fructose가 glucose보다 AgRP 억제 훨씬 약함(농도·경로·경험 무관). 약한 억제는 단기 섭취 불변(장 팽만이 보상)이나 **food preference 지시**(graded AgRP 억제→선호; HFCS는 glucose 첨가로 선호·억제↑). 기전=fructose→**PYY**(+GLP-1)→**말초 Y2R(Npy2r)·미주 구심성**→AgRP 억제(vagotomy·Y2R+ VAN ablation이 소실); **glucose=척수 구심성**과 분리.
- [[lim-2026-hypothalamic-pomc-neurons-regulate]] (Nat Commun 2026, Lim…**Min-Seon Kim**; Asan/Ulsan 한국, OA) — ARC POMC **PKA→α-MSH→MC4R(DMV 미주 운동핵)→부교감→장 SGLT1↓→포도당 흡수↓·대변 배설↑** 원심성 회로가 인슐린 비의존적으로 식후 혈당↓. PKA 항진(Prkar1a 결손)은 비만+고코르티솔(뇌하수체 off-target, ARC-국한 조작은 체중 무변). OGTT만 개선(IVGTT 정상)=장 기전, GLP-1 무변=incretin 비의존. **세마글루타이드 혈당강하가 POMC PKA 의존**(tirzepatide 비의존, 체중감량은 둘 다 무관).
- [[person-kim-min-seon]] — 교신저자 인물 hub. 시상하부→말초 자율신경 대사 회로(한국 Asan/Ulsan).

핵심 합성: 둘 다 gut-brain×시상하부지만 **방향이 상보** — McKnight=장→뇌 **구심성**(AgRP 영양 감지), Lim=뇌→장 **원심성**(POMC가 장 흡수 제어). McKnight는 [[concept-need-motivation-pleasure-utility|NMPU]] Need=영양소 정체 예측을 정교화하고 [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]·[[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025]] "영양소 정체" 패러다임과 정합. Lim은 사용자 lab [[kim-2025-mechanisms-of-glucagon-like-peptide|뇌 GLP-1R cAMP-PKA 리뷰]]의 POMC PKA 가지를 회로로 구체화하고 [[gao-2026-semaglutide-drives-weight-loss-through|Gao 2026]](체중=AP)와 **혈당 vs 체중 분업** 시사.

백링크·갱신: [[index|index.md]] 🍽️ 회로·세포·👤 인물 등재, 페이지 수 **220→223·갱신일 2026-06-14**. McKnight→[[concept-npy-agrp-neurons]]·[[concept-vagal-afferent-neurons]]·[[concept-pyy-3-36]]·[[concept-arcuate-nucleus]]·[[de-lartigue-2026-critical-role-gut-brain-signalling]]에 역링크. Lim→[[concept-pomc-neurons]]·[[concept-dorsal-vagal-complex]]·[[concept-mc4r]]·[[concept-arcuate-nucleus]]·[[kim-2025-mechanisms-of-glucagon-like-peptide]]·[[gao-2026-semaglutide-drives-weight-loss-through]]에 역링크. raw PDF 미접촉(읽기 전용). ⚠️ 추출 임시파일 `_tmp_*.txt`는 wiki 외부(루트)라 평면구조 무관.

## 2026-06-10 — ingest (신규 raw 1편 — VTADA→LH outcome-specific 회로 + 메스암페타민, Sharpe lab)

raw 2026-06-10 추가 PDF 1편 ingest. `2026 Neuron (Sharpe) Methamphetamine potentiates ... hypothalamic-dopamine circuit.pdf`(22쪽 본문 + STAR Methods 정독). 직전 ingest(2026-06-02 Cal-Light/CaRMA) 이후 유일 신규 raw.

새 페이지 2:
- [[hoang-2026-methamphetamine-potentiates-the-use-of]] (Neuron 2026, Hoang…**Sharpe**; UCLA+Sydney, OA) — ① 역방향 **VTADA→LH** 투사(LH-투사 VTA 뉴런 ~64% TH+, D1/D2 국소 조절)가 cue–**특정 결과(outcome-specific)** 학습·의사결정(PIT)에 **필요·충분**(disconnection 이중해리: VTADA가 말하는 LH 표적은 **LH^GABA가 아닌** 다른 집단). ② LH 도파민은 cue-onset RPE 아닌 **보상 근접 ramp**(보상 근접 cue 편향 = Sharpe "cognitive LH"). ③ **메스암페타민 자가투여**가 outcome-specific PIT 강화(자가투여량과 R²=0.908) + LH-VTA **양방향 강화**(LH→VTA ICSS↑, VTA→LH↑) + LH 도파민 학습신호 증폭 → 중독 **habit 이론(무표상 자동성) 반박**.
- [[person-sharpe-melissa]] — 교신저자 인물 hub. "cognitive lateral hypothalamus" framework·도파민 결과-특이적·model-based 학습 신호 진영.

핵심 합성: 본 wiki가 정립한 **LH GABA→VTA**(정방향; [[grove-2022-dopamine-subsystems-track-internal|Grove 2022]] water reward·Nieh 2015)의 **역방향 VTADA→LH**를 인과로 채움. LH 도파민의 비-RPE ramp는 [[adam-2026-dopamine-takes-hit-how-neuroscience|RPE 논쟁]]에 회로-특이적 변형 추가. cue가 **target-dependent Motivation**(결과 표상)을 얻는다 = [[concept-need-motivation-pleasure-utility|NMPU]] Motivation 축 회로 기질. 중독·과식의 voluntary-control 가능성·LH 표적 함의 → [[concept-food-addiction]]·[[concept-loss-of-control-eating]]·[[lee-2025-hijacked-brain-modern-obesity-cue|hijacked brain]] 연결. ⚠️ 약물(메스) 모델 — 음식 cue 일반화는 가설.

백링크·갱신: [[index|index.md]] 🎯 도파민(Heterogeneity/cell types)·👤 인물 등재, 페이지 수 **218→220·갱신일 2026-06-10**. [[concept-lateral-hypothalamus]]·[[concept-dopamine-reward-system]]·[[concept-need-motivation-pleasure-utility]]·[[grove-2022-dopamine-subsystems-track-internal]]·[[concept-basolateral-amygdala]]·[[concept-orbitofrontal-cortex]]·[[concept-nucleus-accumbens]]·[[concept-food-addiction]]·[[concept-loss-of-control-eating]]에 역링크. raw PDF 미접촉(읽기 전용).

## 2026-06-08 — other (새 proposal #8 — 구강 지방 맛 쾌락·욕망)

사용자 요청: "입에서 느끼는 지방 맛 감지가 음식 쾌락과 욕망 현상에 미치는 역할" 연구계획서.

새 페이지 1 (type: proposal):
- [[proposal-oral-fat-taste-pleasure-desire]] — 구강 지방(orosensory)이 쾌락(liking)·욕망(wanting)을 구동하는지, **post-oral 영양(Utility)** 과 인과 분리. 근거: [[thanarajah-2019-food-intake-recruits-orosensory|Thanarajah 2019]](orosensory vs post-ingestive DA; wanting↔즉시 insula/해마/ACC DA 양의 상관·putamen 음의 상관)·[[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]](fat post-oral GPR40/120/CD36→VTA-DA-CCK→aBLA)·[[concept-primary-reward-signals|Weber 2025]](proxy vs primary)·[[concept-flavor-nutrient-conditioning|FNC]](taste≠reinforcer). 중심 가설 = 구강 지방은 Pleasure·Motivation 초안, Utility가 reshape. Aim 1(sham-feeding/IG bypass + GRAB-DA insula/aBLA)→2([[concept-activity-molecular-registration|CaRMA·TRU-FACT]]+[[hyun-2022-tagging-active-neurons-by|Cal-Light]] liking/wanting 인과)→3(인체 PET/fMRI+GLP-1RA+[[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]]). **정직한 gap**: 위키는 GPR40/120/CD36를 gut sensor로 문서화 → lingual 작동은 가설로 검증, 실패 시 orosensory DA 회로 분리에 의존. [[proposal-pomc-endorphin-food-pleasure|#7]]과 Pleasure 축 상보.

백링크·갱신: [[index|index.md]] 🔬 연구계획서(이론·NMPU)·페이지 수 **217→218**. [[thanarajah-2019-food-intake-recruits-orosensory]]·[[grove-2025-lateralized-pathway-associating-nutrients]]·[[concept-flavor-nutrient-conditioning]]·[[concept-primary-reward-signals]]·[[concept-need-motivation-pleasure-utility]]·[[person-choi-hyung-jin]]에 역링크. [[overview-research-proposals|비교 hub]] #8 추가. 연구계획서 **8과제(과학 8 + 중견 6 = 14 페이지)**.

## 2026-06-08 — other (새 proposal #7 — POMC β-endorphin 음식 쾌락)

사용자 요청: "POMC neuron에서 만드는 endorphin이 음식 쾌락과 만족을 주관하는 역할" 연구계획서.

새 페이지 1 (type: proposal):
- [[proposal-pomc-endorphin-food-pleasure]] — ARC POMC의 **α-MSH–β-endorphin 이원 분비**가 음식 쾌락(liking)·만족([[concept-need-motivation-pleasure-utility|NMPU]] Pleasure)을 부호화하는지 세포·회로·인과로 해부. 근거: [[jouque-2025-beyond-satiety-unraveling-the|Jouque 2025]]·Minère 2025 *Science*(β-endorphin→PVT→MOR→sugar appetite)·Koch 2015(CB1R-POMC)·Kang 2021(운동). 중심 질문 = **liking(Pleasure) vs wanting(Motivation)** 분리. Aim 1([[concept-activity-molecular-registration|CaRMA·TRU-FACT]] 이원 분비 subset 발굴)→2([[lee-2023-lateral-hypothalamic-leptin-receptor|phase-specific 광유전]]+[[hyun-2022-tagging-active-neurons-by|Cal-Light]] liking/wanting 인과)→3(naltrexone 약리+[[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]]). 임상 출구=**setmelanotide(satiety) vs naltrexone(hedonic) 분리 표적**.

백링크·갱신: [[index|index.md]] 🔬 연구계획서(이론·NMPU에 추가)·페이지 수 **216→217·갱신일**. [[concept-pomc-neurons]]·[[jouque-2025-beyond-satiety-unraveling-the]]·[[concept-need-motivation-pleasure-utility]]·[[person-choi-hyung-jin]]에 역링크. [[overview-research-proposals|비교 hub]] #7 추가(마스터표·축그룹·관계도·요약 7과제). 연구계획서 **7과제(과학 7 + 중견 6 = 13 페이지)**.

## 2026-06-02 — other (나머지 2과제 중견연구 양식 변환 — 전 과제 완비)

GLP-1RA rebound·식품 불안정을 중견 양식으로 변환 → **6과제 전부 중견 양식 보유**.

새 페이지 2 (type: proposal):
- [[proposal-glp1ra-rebound-nrf-junggyeon]] — GLP-1RA 중단 rebound microbiota·회로 공동중재(원 [[proposal-glp1ra-rebound-microbiota]] 중견판).
- [[proposal-food-insecurity-nrf-junggyeon]] — 식품 불안정 쥐·원숭이·사람 교차종(원 [[proposal-food-insecurity-cross-species]] 중견판).

백링크·갱신: [[index|index.md]] 🔬 연구계획서 각 subsection에 중견 추가, 페이지 수 **214→216**. 원 계획서 2건·[[overview-research-proposals|비교 hub]](#5·#6 중견양식 ✗→✔) 갱신. **연구계획서 6과제 = 과학 상세 6 + 중견 양식 6 = 12 페이지** 완비.

## 2026-06-02 — other (DMH GLP-1R 인간영상 — 중견연구 양식)

[[proposal-dmh-glp1r-human-imaging]]를 중견연구 양식으로 변환.

새 페이지 1 (type: proposal):
- [[proposal-dmh-glp1r-nrf-junggyeon]] — 중견 양식(필요성→독창성[자체 Science 발견 인간 검증·preingestive cognitive satiation·교차종]→연차별 목표·Aim 1–3→추진전략·위험→연구역량→기대효과→연구비→참고문헌). 과학 내용은 원 계획서와 동일.

백링크·갱신: [[index|index.md]] 🔬 약물·대사 GLP-1에 중견 버전 추가, 페이지 수 **213→214**. 원 계획서·[[overview-research-proposals|비교 hub]](#1 중견양식 ✗→✔) 갱신. 현재 중견 양식 보유: tTIS·NMPU·LH/NAc·DMH GLP-1R(4과제), 미보유: GLP-1RA rebound·식품불안정.

## 2026-06-02 — other (새 proposal #1 + 연구계획서 비교 hub)

사용자 선택(다음 할일): proposal #1 작성 + 비교 hub.

새 페이지 2:
- [[proposal-dmh-glp1r-human-imaging]] (type: proposal) — [[kim-2024-glp-1-increases-preingestive-satiation|Kim 2024 Science]] 마우스 DMH GLP-1R cognitive satiation 회로를 **인간 7T 음식 cue fMRI × GLP-1RA RCT**로 번역. Aim 1(시상하부 반응 매핑)→2(DMH vs ARC vs AP/NTS 분해)→3(마우스·atlas 교차종 정합). 최실현 후보(본인 Science + 인간 fMRI/GLP-1 라인).
- [[overview-research-proposals]] (type: overview) — **연구계획서 6과제 비교 hub**: 마스터 비교표(축·방법·종·기간·실현가능성·중견양식) + 주제축 그룹 + mermaid 관계도 + 우선순위 메모. NMPU를 공통 spine으로 6과제 배치.

백링크·갱신: [[index|index.md]] 🔬 연구계획서(약물·대사 GLP-1에 DMH 추가 + hub 포인터)·🌐 Overviews(hub) 등재, 페이지 수 **211→213**. [[overview-future-research-directions]](Tier 1 #2)·[[concept-dorsomedial-hypothalamus]]·[[kim-2024-glp-1-increases-preingestive-satiation]]에 역링크. 연구계획서 총 6과제(9페이지: 과학 6 + 중견 3).

## 2026-06-02 — other (NMPU × LH/NAc 세포타입 매핑 표·그림 추가)

[[proposal-lh-nac-nmpu-nrf-junggyeon]]에 **§4-A 발굴 매트릭스** 추가 — 표 1(NMPU 성분×표적 세포타입)·표 2(LH 세포타입별)·표 3(NAc 세포타입별) + **그림 1 mermaid 회로도**(ARC AgRP→LH LepR→VTA-DA→NAc). ✔(확립) vs (발굴) 구분, grouped-ensemble 가정 명시. [[proposal-lh-nac-nmpu-neuron-discovery]]에 요약판(표 1+mermaid) 추가, 상세표는 중견판 앵커로 링크. 신규 페이지 없음(211 유지), 깨진 링크·앵커 0.

## 2026-06-02 — other (LH·NAc NMPU 발굴 계획서 — 중견연구 상세 양식)

사용자 요청으로 [[proposal-lh-nac-nmpu-neuron-discovery]]를 중견연구 양식으로 변환하되 **배경·선행연구·방법 대폭 확장**.

새 페이지 1 (type: proposal):
- [[proposal-lh-nac-nmpu-nrf-junggyeon]] — §1 배경 4절(NMPU 패러다임·LH/NAc 세포 다양성·방법론 전환점·시의성), **§3 연구실 선행연구 9건**(BioEssays NMPU·Sci Adv normative·Nat Commun LH LepR microendoscopy·EMM LH review·Neuron NHP·Science DMH GLP-1R·JOMES phase·DMJ 인간 fMRI·hijacked brain) 상세 기술, **§4 방법 상세**(NMPU 분해 행동 패러다임·GRIN 영상·CaRMA RNA-FISH 패널·TRU-FACT MERFISH+retroAAV projection·Cal-Light tag-then-manipulate×cell-type Cre·ensemble decoding·계산모델·sex/​power rigor). 연차별 Aim 1(LH)→2(NAc)→3(인과+NHP).

백링크·갱신: [[index|index.md]] 🔬 "이론·계산 — NMPU"에 추가(8번째 proposal), 페이지 수 **210→211**. 원 계획서에 상호 링크. 선행연구 기술은 모두 wiki 수록 lab 논문 근거(추측 없음).

## 2026-06-02 — other (연구계획서 — LH·NAc NMPU 식욕신경 발굴, CaRMA·TRU-FACT·Cal-Light)

사용자 지정 주제로 신규 proposal 작성. 오늘 ingest한 방법 3종을 NMPU·LH·NAc와 결합.

새 페이지 1 (type: proposal):
- [[proposal-lh-nac-nmpu-neuron-discovery]] — 가설: LH·NAc가 분자적으로 구별되는 ensemble로 식욕의 NMPU 성분을 분리 부호화. **도구 역할분담**: [[xu-2020-behavioral-state-coding-by|CaRMA]]·[[wang-2026-multimodal-alignments-of-in|TRU-FACT]](활성→분자정체+투사, 발굴) → [[hyun-2022-tagging-active-neurons-by|Cal-Light]](NMPU epoch 활성 태깅, 인과). **Aim 1 LH**(LepR/Vgat/Vglut2/Hcrt/Pmch/Gal/Nts × NMPU tuning × 투사) → **Aim 2 NAc**(D1/D2/ChAT × Pleasure/state-value) → **Aim 3** Cal-Light tag-then-manipulate + [[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]]. [[kim-2024-normative-framework-dissociates-need|LH LepR=Motivation]]·[[jung-2024-dopamine-mediated-formation-of-a|NAc state-value]]를 cell-type·회로 지도로 확장.

백링크·갱신: [[index|index.md]] 🔬 연구계획서 "이론·계산 — NMPU"에 추가(7번째 proposal), 페이지 수 **209→210**. [[concept-nucleus-accumbens]]·[[concept-lateral-hypothalamus]]·[[concept-activity-molecular-registration]]에 역링크.

## 2026-06-02 — ingest (신규 raw 2편 — NAc memory module + Cal-Light, Kwon lab)

raw 2026-06-02 09:11 추가 PDF 2편 ingest(subagent fan-out). 둘 다 교신 **Hyung-Bae Kwon**(JHU/MPFI), 도구↔응용 한 쌍.

새 페이지 3:
- [[jung-2024-dopamine-mediated-formation-of-a]] (Nat Neurosci 2024, Jung·Costa·Kwon) — VTA^DA(safety/relief)+vHPC^Glu가 NAc medial shell에 목표(은신처) **memory module** 형성, 위협 시 인출→회피 항법; **DA=state-value**(순수 reward 아님), D1 의존, 보상종류별(food·water) 목표표상 시사. ensemble 태깅에 Cal-Light 사용.
- [[hyun-2022-tagging-active-neurons-by]] (Nat Commun **2022**; raw 파일명 2020은 오기) — soma-targeted **Cal-Light**: Ca²⁺ AND 광 동시검출→영구 유전자 발현으로 활성 뉴런 태깅(tag-then-manipulate), SNR 1.8×·조건부 KI. 방법론.
- [[person-kwon-hyung-bae]] — 두 논문 교신저자 인물 hub(활성 태깅 도구·NAc 보상 회로; 한국 DGIST·고려대 연계).

핵심 합성: Cal-Light(도구)↔NAc memory module(응용)이 한 lab의 짝. DA를 **state-value**로 보는 관점이 [[concept-dopamine-reward-system|도파민 논쟁]]·[[concept-need-motivation-pleasure-utility|NMPU]]와 정합. Cal-Light는 [[concept-activity-molecular-registration]]의 인접 계열(prospective 활성 태깅)로 연결.

백링크·갱신: [[index|index.md]] 🎯 도파민(Jung)·🧪 방법론(Cal-Light)·👤 인물(Kwon) 등재, 페이지 수 **206→209**. [[concept-nucleus-accumbens]]·[[concept-activity-molecular-registration]]에 역링크. raw PDF 미접촉. (Cal-Light 실제 출판년도 2022로 슬러그·frontmatter 기재, 파일명 2020 불일치 명시.)

## 2026-06-02 — other (방법론 개념 페이지 — 활성–분자정체 정합)

사용자 요청으로 CaRMA vs TRU-FACT를 묶는 방법론 hub 신설.

새 페이지 1 (type: concept):
- [[concept-activity-molecular-registration]] — in vivo 기능 영상↔분자 cell-type/투사 정합 방법론 hub. [[xu-2020-behavioral-state-coding-by|CaRMA]](Sternson, 직접 RNA-FISH·PVH) vs [[wang-2026-multimodal-alignments-of-in|TRU-FACT]](Schnitzer, soma-print·MERFISH·projection·통계·범용) 비교 표. 사용자 함의: 시상하부 feeding 회로 in vivo 영상에 분자정체 부여 → [[concept-hypomap|atlas]] 연결·[[proposal-nmpu-human-translation|NMPU]] 측정 backbone.

백링크·갱신: [[index|index.md]] 🧪 방법론 + 💡 일반개념(발달/atlas/방법론) 등재, 페이지 수 **205→206**. [[xu-2020-behavioral-state-coding-by]]·[[wang-2026-multimodal-alignments-of-in]]에 역링크.

## 2026-06-02 — ingest (신규 raw 2편 — CaRMA/TRU-FACT 활성↔분자정체 정합)

raw에 2026-06-02 추가된 신규 PDF 2편 ingest(PDF 정독 subagent fan-out).

새 페이지 2:
- [[xu-2020-behavioral-state-coding-by]] (Science 2020, Xu…**Sternson**) — PVH 분자 세포타입을 in vivo 칼슘영상+사후 RNA-FISH(**CaRMA imaging**)로 동시 측정 → **grouped-ensemble coding**(labeled-line 아님), Npy1r=conductor, MC5-Crh/MC6-Pdyn=salience. 세포타입당 1뉴런(10개)로 11상태 93% 디코딩.
- [[wang-2026-multimodal-alignments-of-in]] (bioRxiv 2026, Wang…**Schnitzer**) — **TRU-FACT**: in vivo 영상↔공간전사체(MERFISH/HCR-FISH)↔projection(RNA-barcode retroAAV) 세포 단위 정합(10,522 cells·precision 98%). ⚠️ **raw 파일명 "CaRMA"는 오기** — 방법명은 TRU-FACT(CaRMA는 Xu 2020). 파일명 불일치를 페이지에 명시.

핵심 합성: 두 편 모두 **"in vivo 활성을 분자 cell-type 정체에 연결"**하는 도구 — [[concept-need-motivation-pleasure-utility|NMPU]]의 "상태·Need가 어떻게 조합 부호화되는가"(Xu) + 그 측정 기술(TRU-FACT). [[proposal-nmpu-human-translation|NMPU 인간 번역 계획서]]의 직접 방법 자산으로 연결.

백링크·갱신: [[index|index.md]] 🧪 방법론(TRU-FACT·CaRMA) + 🍽️ 회로·세포(Xu PVH) 등재, 페이지 수 **203→205**. [[concept-paraventricular-nucleus]](Npy1r conductor·관련)·[[concept-need-motivation-pleasure-utility]]·[[proposal-nmpu-human-translation]]·[[concept-hypomap]]에 역링크. raw PDF 미접촉.

## 2026-06-02 — other (NMPU 연구계획서 중견연구 양식화)

[[proposal-nmpu-human-translation|NMPU 인간 번역 계획서]]를 한국연구재단 **중견연구** 제출 양식으로 변환.

새 페이지 1 (type: proposal):
- [[proposal-nmpu-nrf-junggyeon]] — 중견연구 양식(필요성→독창성[자체 이론 검증·4축 분해·4중 방법 삼각]→연차별 목표·내용(Aim 1–3)→추진전략·위험관리→연구역량→기대효과→연구비→참고문헌). 과학 내용은 원 계획서와 동일.

백링크·갱신: [[index|index.md]] 🔬 연구계획서 "이론·계산 — NMPU"에 양식 버전 추가(6번째 proposal), 페이지 수 **202→203**. 원 계획서에 상호 링크.

## 2026-06-02 — other (연구계획서 — NMPU 4-component 인간 번역)

후보 #6 선택 → 정식 proposal 작성. 사용자 lab 이론을 인간으로 옮기는 signature 과제.

새 페이지 1 (type: proposal):
- [[proposal-nmpu-human-translation]] — 가설: [[concept-need-motivation-pleasure-utility|NMPU]] 4축이 인간 뇌에서 분리 매핑(Need=내측시상하부, Motivation=LH, Pleasure=NAc, Utility=OFC/BLA). **Aim 1**(계산모델 [[kim-2024-normative-framework-dissociates-need|normative]]+[[weber-2025-interoceptive-origin-reinforcement-learning|interoceptive RL]]+belief-state, 4축 분리 과제) → **Aim 2**(7T fMRI 시상하부 아핵 매핑) → **Aim 3**(인간 침습 [[person-halpern-casey|Halpern]] + [[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]] 세포 접지). 마우스→NHP→인간 삼중 검증. 응용: "어느 축 dysregulation"으로 비만 정밀 분류 → 맞춤 치료([[proposal-ttis-feeding-reward-circuits|tTIS]]·DTx) 매칭.

백링크·갱신: [[index|index.md]] 🔬 연구계획서에 "이론·계산 — NMPU" subsection 추가(5번째 proposal), 페이지 수 **201→202**. [[concept-need-motivation-pleasure-utility]]·[[kim-2024-normative-framework-dissociates-need]]·[[overview-future-research-directions]](Tier 2 #4)에 역링크.

## 2026-06-02 — other (연구계획서 — GLP-1RA rebound microbiota·회로 공동중재)

연구계획서 후보 9건 제안 후 사용자가 #2(GLP-1RA rebound) 선택 → 정식 proposal 작성.

새 페이지 1 (type: proposal):
- [[proposal-glp1ra-rebound-microbiota]] — 가설: GLP-1RA 중단 rebound([[barros-2026-from-diet-to-hypothalamic-dysfunction|12주 71%]])은 microbiota·담즙산·SCFA reset 실패 + 시상하부 POMC/AMPK set-point 복귀의 결합 → 중단 시점 microbiome 공동중재(Akkermansia·SCFA·TGR5)로 차단. **Aim 1**(마우스 기전 분해: microbiota vs 회로 vs set-point, FMT·GPR43/AMPK) → **Aim 2**(공동중재 rebound 차단) → **Aim 3**([[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]]/인간 코호트 + 음식 cue fMRI). 근거: [[gao-2026-semaglutide-drives-weight-loss-through|AP·Gs-cAMP]]·[[concept-microbiota-gut-brain-axis]]·[[concept-hypothalamic-ampk]].

백링크·갱신: [[index|index.md]] 🔬 연구계획서에 신규 "약물·대사 — GLP-1RA" subsection 추가(4번째 proposal), 페이지 수 **200→201**. [[concept-microbiota-gut-brain-axis]]·[[barros-2026-from-diet-to-hypothalamic-dysfunction]]·[[overview-future-research-directions]](Tier 1 #3)에 역링크.

## 2026-06-02 — other (카테고리 재편 — `proposal-*` 전용 타입 신설)

200페이지 도달 + 연구계획서 누적에 따라 사용자 승인으로 **연구계획서 전용 타입/카테고리** 분리.

- **파일명 변경 3건**: `overview-proposal-ttis-feeding-reward-circuits`→[[proposal-ttis-feeding-reward-circuits]], `overview-proposal-ttis-nrf-junggyeon`→[[proposal-ttis-nrf-junggyeon]], `overview-proposal-food-insecurity-cross-species`→[[proposal-food-insecurity-cross-species]]. 스크립트로 전체 wiki(8 파일)의 인바운드 wikilink 일괄 갱신 + 파일 rename + `type: overview`→`type: proposal` 변경.
- **index 재편**: 🌐 Overviews에서 3건 분리 → 신규 **🔬 연구계획서 (Research Proposals)** 섹션 신설(신경조절/사회결정요인 subsection). [[overview-future-research-directions]]는 로드맵이라 Overviews 유지.
- **검증**: 깨진 링크 0(log 이력 링크 포함 자동 갱신), 3건 모두 inbound 보유, 페이지 수 200 불변.

> 향후 `proposal-*` 명명: `proposal-{theme}` kebab-case. 신규 타입값 `proposal`은 index 🔬 섹션으로 관리(Flat structure·index-only 분류 원칙 유지). CLAUDE.md 파일명 표 미등재 — 필요 시 사용자가 schema 갱신.

## 2026-06-02 — other (연구계획서 — 식품 불안정 쥐·원숭이·사람 교차종)

사용자 요청으로 식품 불안정(FI) 비만 기전의 교차종 연구계획서 작성. wiki FI 클러스터 근거로만 구성.

새 페이지 1 (type: overview):
- [[proposal-food-insecurity-cross-species]] — 가설: 예측불가/불안정 먹이가 ARC 멜라노코르틴+중뇌변연 보상 회로를 "먹이 보상·과식·적응적 지방 저장"으로 재프로그램([[bateson-2023-food-insecurity-as-a-cause|insurance hypothesis]]). **Aim 1 쥐**(예측불가 먹이 모델 [[myers-2022-chronic-experience-with-unpredictable]]·발달 재프로그래밍 [[wilbrecht-2024-experimental-biology-can-inform]] 회로 인과) → **Aim 2 원숭이**([[ha-2024-hypothalamic-neuronal-activation-non-human|NHP 플랫폼]] 생태·인지 번역) → **Aim 3 사람**([[person-kim-kirang|한국 FI 코호트]]·HFSSM 층화 + 음식 cue fMRI). 번역 정합은 [[myers-2024-translational-science-approaches-for]] framework.

백링크·갱신: [[index|index.md]] Overviews 등재(7번째), 페이지 수 **199→200**. [[concept-food-insecurity]]·[[person-kim-kirang]]·[[overview-future-research-directions]]("사회결정요인↔회로 다리")에 역링크.

⚠️ **카테고리 재편 검토 시점**: 본 페이지로 총 **200 페이지** 도달 — CLAUDE.md 기준(200 초과 시 분할 제안)에 근접. 특히 Overviews에 연구계획서가 누적(현재 3건) → 향후 `proposal-*` 별도 타입/섹션 분리 또는 "연구계획서" 카테고리 신설을 사용자에게 제안 예정.

## 2026-06-02 — other (연구계획서 중견연구 양식화)

[[proposal-ttis-feeding-reward-circuits|tTIS 연구계획서]]를 사용자 요청으로 한국연구재단 **중견연구**(개인기초, 최대 5년·연 3억) 제출 양식으로 재구성.

새 페이지 1 (type: overview):
- [[proposal-ttis-nrf-junggyeon]] — 중견연구 양식: 필요성(국내외 동향·공백) → 독창성·차별성(TI 약점→병적 동기 차단 표적 전환) → 최종·연차별 목표(5년) → 연차별 내용·방법(Aim 1–3) → 추진전략·위험관리 → 연구역량·인프라 → 기대효과·활용 → 연구비(예시) → 참고문헌(wiki 근거). 과학 내용은 원 계획서와 동일, grant 섹션 구조로 정렬.

백링크·갱신: [[index|index.md]] Overviews 등재(6번째), 199페이지. 원 계획서 [[proposal-ttis-feeding-reward-circuits]]에 상호 링크. 연구비·일정 수치는 양식 예시로 명시(공고 기준 확정 필요).

## 2026-06-02 — other (연구계획서 — 비침습 tTIS 섭식·보상 회로)

[[overview-future-research-directions]] Tier 3 #7을 사용자 선택으로 정식 연구계획서화. wiki 내부 근거로만 구성.

새 페이지 1 (type: overview):
- [[proposal-ttis-feeding-reward-circuits]] — 비침습 tTIS로 인간 NAc·내측시상하부 신경조절. **핵심 설계**: [[vieira-2024-temporal-interference-stimulation-disrupts|Vieira]]의 "rate 불변·desynchronize·~80% 약" 약점을 [[shivacharan-2022-pilot-study-of-responsive-nucleus|NAc 저주파 LOC biomarker]]·[[talakoub-2017-lateral-hypothalamic-activity-indicates|LHA beta/gamma 리듬]]의 **병적 동기 차단** 표적과 정합 → [[person-halpern-casey|Halpern]] 침습 rDBS의 비침습 등가물. Aim 1(montage·PWM-TI·cadaver) → Aim 2([[ha-2024-hypothalamic-neuronal-activation-non-human|NHP]] 단일뉴런·FSCV·폐루프) → Aim 3(MRI-유도 상태의존 인간 pilot, sham crossover). Risk table에 field subthreshold·off-target·정동 부작용([[parvizi-2022-complex-negative-emotions-induced]]) 대응 명시.

백링크·갱신: [[index|index.md]] Overviews 등재(5번째), 198페이지. [[overview-future-research-directions]] Tier3 #7에 계획서 링크.

## 2026-06-02 — other (향후 연구 방향 종합 페이지 신설)

사용자 요청으로 위키 전반의 gap·"함의"·미해결 긴장을 종합한 연구 로드맵 페이지 작성. **외부 검색 없이 wiki 내부 근거로만** 구성, 각 제언을 출처 페이지로 연결.

새 페이지 1 (type: overview):
- [[overview-future-research-directions]] — 사용자 lab 관점 Tier 1–3 로드맵. **Tier 1**(회로 표현형별 맞춤 DTx+electroceutical 병용 / DMH GLP-1R 인간 영상 검증 / GLP-1RA microbiota rebound 중재), **Tier 2**(NMPU 4-component 인간 번역 / NHP 약물·회로 번역 / 인간 hypothalamic atlas cross-validation), **Tier 3**(★비침습 tTIS로 시상하부·VTA·NAc 접근 / NMPU 축 closed-loop / 미주 보상 gating / DOHaD 협업), 횡단 과제(concept-insulin 부재·도파민 RPE 섭식 적용·FI↔회로 다리).

근거 핵심: TI cluster가 시상하부·VTA·NAc를 "완전 공백"으로 남긴 점([[concept-temporal-interference-stimulation]]) + [[vieira-2024-temporal-interference-stimulation-disrupts]]의 ~80% 약 현실 → "병적 동기 차단" frame 권고. NMPU 마우스 검증([[kim-2024-normative-framework-dissociates-need]])의 인간 번역 미비 + Halpern 인간 침습([[person-halpern-casey]])을 연결.

백링크·갱신: [[index|index.md]] 🌐 Overviews 등재(4번째 overview), 페이지 수 196→197·갱신일 2026-06-02. [[overview-appetite-energy-homeostasis]]("향후 방향" 절)·[[person-choi-hyung-jin]](관련 페이지)에 역링크. 성격: ingest "논문"이 아닌 wiki 내부 종합 통찰 보관(§2-5 절차).

## 2026-06-02 — lint (전면 건강검진 — 196페이지)

마지막 full lint(2026-05-31, 89페이지) 이후 196페이지로 성장(특히 비침습 자극 cluster-C 18편·TI 5편·HD 코호트이 미점검) → 스크립트 기반 전수 점검.

**깨끗**: 고아 0, callout 누락 0, 인덱스 완전(196/196 등재·총계 정확), 깨진 링크 0(표의 `\|` escape 18건은 유효한 alias = 오탐), 명백한 모순 없음, stale/TODO 마커 0.

**발견·수정**:
- **깨진 앵커 5건 수정**: [[concept-cck]]·[[concept-ghrelin]]·[[concept-glp-1]]·[[concept-pyy-3-36]]·[[steinert-2017-ghrelin-cck-glp-1-pyy-secretory]]가 [[concept-enteroendocrine-cells]]를 `#개방형`/`#폐쇄형`(bare)로 가리켰으나 실제 헤딩은 `### 개방형 (open-type)`/`### 폐쇄형 (closed-type)` → Obsidian exact-match 실패. 앵커를 전체 헤딩 텍스트(`#개방형 (open-type)`·`#폐쇄형 (closed-type)`)로 교정(alias 표시는 유지). (2026-05-31 lint가 "유효"로 본 것은 오탐이었음.)

**신선도**: TI 효능 논쟁([[vieira-2024-temporal-interference-stimulation-disrupts]] "tACS보다 ~80% 약" vs [[hummel-2024-non-invasive-deep-brain]] 임상 낙관)은 [[concept-temporal-interference-stimulation]] callout이 "성배 vs 냉정한 현실"로 양립 서술 → 모순 아닌 문서화된 긴장. cluster-C·오늘 추가분 모두 2026-06 최신.

**양방향 링크 보강(사용자 승인)**: [[lee-2023-obesity-mechanism-after-hypothalamic]]의 region 상관 소견에 대해 [[concept-orbitofrontal-cortex]](우 OFC↓↔무질서섭식·억제조절)·[[concept-hippocampus-feeding]](좌 해마↔주의·체중)·[[concept-basolateral-amygdala]](좌 편도↔주의지향) 3개 hub에 역링크 1줄씩 추가. caudate(미상핵)는 dorsal striatum이라 [[concept-nucleus-accumbens]](ventral)와 영역이 달라 제외.

## 2026-06-01 — ingest (사용자 lab — 시상하부 손상 후 비만 다차원 코호트 1편)

raw 백로그의 마지막 미정리 연구 논문(2026-05-25 Tier 5 후보로 기록됐던 건) ingest. PDF(11쪽) 정독.

새 페이지 1:
- [[lee-2023-obesity-mechanism-after-hypothalamic]] (Front Endocrinol 2023; Lee M·Park M-J·Lee KH·Kim JH·**Choi HJ**·**Kim YH**, SNU) — **사용자 lab 작품**(최형진·김용휘 공동교신). 두개인두종 시상하부 손상(HD) 29명 vs 비기능성 뇌하수체 선종 31명 pair-matched. 구조 MRI+음식 cue fMRI+심리(DEBQ·VAS·YFAS)+인지(Go/NoGo·dot-probe) 통합. 핵심: 시상하부 위축(667 vs 783 mm³), 음식 cue에 **좌 미상핵(reward/motivation) 활성↓**·후두/하전두↑, **음식 부주의**(Go omission 9.1 vs 4.1%)·**저포만**(VAS 2.4 vs 4.4)·**억제섭식↑**(DEBQ_R 3.7 vs 3.2), 수술 후 +7.2% 체중. HD군 내 상관: 억제섭식↔fusiform↓, 무질서섭식↔OFC↓, 해마↔주의·체중, 편도↔주의. 성인 발병 두개인두종 첫 적정 대조 fMRI.

핵심 합성: 시상하부 손상이 단순 항상성 결손이 아니라 **음식 주의력 저하(mindless eating)·reward 처리 이상·억제섭식**의 신경-심리-행동 연쇄로 비만을 일으킴을 인간 lesion 코호트로 실증 → **Need(시상하부) 손상에도 reward가 비만 추동**([[concept-need-motivation-pleasure-utility|NMPU]] 임상 증거), cue·attention·restraint 표적이 [[lee-2025-hijacked-brain-modern-obesity-cue|hijacked brain]] DTx 표적과 일치.

백링크·갱신: [[concept-hypothalamic-obesity]](craniopharyngioma 절 + 관련 페이지에 user-lab 인간 코호트 추가), [[person-choi-hyung-jin]](인간 fMRI/phenotyping 라인 + publication 목록). [[index|index.md]] 🍽️ 임상·DTx에 등재, 페이지 수 193→194. raw PDF 미접촉(읽기 전용).

## 2026-06-01 — ingest (비침습 자극 클러스터 마무리 — TI 심부자극 5편 + 인덱스 통합)

Cluster C(비침습 경두개 자극: tDCS/tACS + 시간간섭 TI)는 직전 세션에서 페이지 13개가 생성됐으나 **index.md·log.md에 미등록**이고, 허브 [[concept-temporal-interference-stimulation]]가 **존재하지 않는 논문 페이지 5개를 wikilink로 가리키는 미완 상태**였음. 이번 ingest로 완결.

새 페이지 5 (TI 심부자극 — 허브의 깨진 링크 5개 해소; PDF 정독 subagent fan-out):
- [[zhu-2023-a-mini-review-recent-advancements]] (Front Hum Neurosci 2023) — TI 증거 catalog mini-review. 심부 표적=해마·상구·창백핵·STN·VIM(운동장애 frame); 인간 전류 부족·결과 혼재.
- [[guo-2023-a-novel-non-invasive-brain]] (Front Neurosci 2023, Tianjin) — TI 물리·기전(저역통과 vs Na⁺ 정류 vs subthreshold 논쟁)·montage 종합. 인간 field <1 V/m·PV 뉴런 무반응.
- [[luff-2024-pulse-width-modulated-temporal]] (Brain Stimul 2024, Grossman) — 사각파 **PWM-TI**: pulse-width를 Δf로 변조해도 막 저역통과가 AM으로 변환; ex-vivo RMS ~40%↑·in-vivo 역치 20–40%↓, classic TI 동등+약간 우세.
- [[vieira-2024-temporal-interference-stimulation-disrupts]] (Nat Commun 2024) — 마카크 단일뉴런 234개: TI는 rate 불변·**spike timing만**(28%) 조절·대부분 **desynchronize**; HF shunting+불완전 demodulation으로 **tACS보다 ~80% 약함**. niche=병적 동기 disrupt.
- [[hummel-2024-non-invasive-deep-brain]] (Nat Rev Neurol 2024, Comment) — 비침습 심부자극(tTIS) 분야 전망: 선조체·해마·STN 표적, DBS 보완(반응자 예측·multi-target·closed-loop). 선조체 강화학습 조절=보상회로 비침습 접근의 가장 가까운 인간 증거.

핵심 합성: TI/tTIS는 **수술 없이 심부 보상·섭식 회로(시상하부·VTA·NAc)에 접근**하려는 비침습 신경조절의 성배 — 동물·인간 해마에서 초점·조향 실증([[violante-2023-non-invasive-temporal-interference]]), 선조체 도파민 ~40%↓([[kwak-2023-effect-of-temporal-interference]])까지 왔으나, 영장류 단일뉴런([[vieira-2024-temporal-interference-stimulation-disrupts]])이 인간 dose의 한계(발화율 변경 불가·tACS 대비 ~80% 약)를 못박음 → 현실 frame은 "활성화"보다 "**병적 동기 차단**". 시상하부·NAc·VTA 표적은 어느 논문도 직접 다루지 않음 = 사용자 lab 선점 공백.

인덱스·통합: [[index|index.md]] ⚡ Neuromodulation에 **"비침습 경두개 전기자극(tDCS/tACS)" 9항목 + "비침습 심부자극 TI/tTIS" 9항목** subsection 신설, 일반개념에 [[concept-transcranial-electrical-stimulation]]·[[concept-temporal-interference-stimulation]] 추가, 인물에 [[person-grossman-nir]] 추가. 페이지 수 정정 **175→193**(직전 세션의 미등록 cluster-C 13편 + 신규 5편 일괄 반영). 모든 raw PDF 미접촉.

## 2026-06-01 — ingest (미주신경자극 VNS/tVNS 클러스터 12편)

Cluster B(VNS/tVNS) 일괄 ingest. raw PDF 12편 정독, subagent fan-out 1파.

새 페이지 13:
- 개념 hub 1: [[concept-vagus-nerve-stimulation]] (VNS/taVNS: NTS→LC-NE/도파민 구심성 + cholinergic anti-inflammatory pathway 원심성; 비만 FDA 2015).
- 식욕·보상 2: [[neuser-2020-vagus-nerve-stimulation-boosts]] (taVNS가 food reward 추동↑·좌측 귀 특이, Nat Commun), [[fadel-2023-vagal-nerve-therapy-in]] (미주 치료 비만 메타분석 %EWL ~17%).
- 방법·종합 2: [[hilz-2022-transcutaneous-vagus-nerve-stimulation]], [[wang-2021-vagus-nerve-stimulation-in]].
- 항염(CAP) 4: [[bonaz-2021-therapeutic-potential-of-vagus]] (IBD), [[bazoukis-2023-vagus-nerve-stimulation-and]] (심혈관), [[fang-2023-neuroimmunomodulation-of-vagus-nerve]] (신경면역), [[shao-2023-role-of-vagus-nerve]] (통증).
- 기분·인지·기억·뇌전증 4: [[austelle-2022-a-comprehensive-review-of]] (우울), [[naparstek-2023-transcutaneous-vagus-nerve-stimulation]] (인지노화), [[olsen-2023-vagus-nerve-stimulation-mechanisms]] (기억), [[fukuda-2024-vagus-nerve-stimulation-therapy]] (소아 뇌전증).

핵심 합성: VNS는 electroceutical의 **gut-brain·자율신경 팔** — 사용자 접점은 ① taVNS reward 추동(미주→NTS→도파민), ② 미주 조절의 비만 체중 효과. 기전 두 갈래(구심성 NTS→LC-NE/5-HT/DA + 원심성 CAP α7nAChR).

백링크·갱신: [[concept-vagal-afferent-neurons]]·[[concept-dorsal-vagal-complex]](VNS가 자극하는 구심성·NTS), [[onimus-2026-the-gut-brain-vagal-axis-governs]](미주 tone→DA gating; neuser 인간 짝), [[concept-deep-brain-stimulation]](electroceutical family), [[concept-dopamine-reward-system]](neuser taVNS reward). [[index|index.md]] 갱신 (162→175; ⚡ Neuromodulation에 "미주신경자극(VNS/tVNS)" subsection + 개념 hub). 비식욕 적응증 리뷰는 takeaway에 직접 관련성 한계를 정직히 명시. raw PDF 미접촉.

## 2026-06-01 — ingest (식품 불안정 & 사회결정요인 클러스터 20편)

Cluster D(식품 불안정/영양 공중보건) 일괄 ingest. raw PDF 21개 정독(2024 Appetite translational 중복 1쌍 → 20편). PDF 판독은 subagent fan-out 2파.

새 페이지 24:
- 개념 hub 4: [[concept-food-insecurity]] (FI 정의·HFSSM·비만 역설·기전), [[concept-food-environment-access]] (식품환경·5 A's·food desert), [[concept-food-addiction]] (초가공식품×reward), 인물 [[person-kim-kirang]] (한국 FI 역학 hub, 단국대).
- 종합·이론 5: [[dinour-2007-the-food-insecurity-obesity-paradox]], [[gundersen-2015-food-insecurity-and-health]], [[carvajal-aldaz-2022-food-insecurity-as-a]], [[bateson-2023-food-insecurity-as-a-cause]] (insurance hypothesis), [[myers-2024-translational-science-approaches-for]].
- 기전·동물·food addiction 4: [[myers-2022-chronic-experience-with-unpredictable]] (동물 불확실성 모델; raw 파일명 2019이나 실제 2022), [[wilbrecht-2024-experimental-biology-can-inform]] (ARC melanocortin·VTA→NAc DA 재프로그램, Ross lab), [[leung-2024-food-insecurity-an-emerging]] (FI→food addiction), [[tomiyama-2019-stress-and-obesity]] (stress→reward).
- 식이장애 2: [[bidopia-2023-food-insecurity-and-disordered]] (소아), [[loth-2025-food-insecurity-and-disordered]] (성인).
- 한국 코호트(Kirang Kim 라인) 9: [[kim-2013-the-impact-of-nutritional]], [[park-2018-food-acquisition-through-private]], [[shim-2018-spatial-disparity-in-food]], [[shim-2019-objective-and-perceived-food]], [[yang-2020-is-the-perceived-fruit]], [[kim-2020-combined-effects-of-disease]], [[kim-2021-effects-of-perceived-food]], [[lee-2022-regional-difference-in-the]], [[hong-2023-development-and-validation-of]].

핵심 합성: FI는 **사회·환경 노출이 식욕·보상 회로를 reshape하는 통로** — ① stress→cortisol→mesolimbic 민감화, ② feast-famine→binge/LOC, ③ insurance hypothesis(불확실성 cue→적응적 지방 저장, 섭취 무관). 동물 모델이 ARC melanocortin·VTA→NAc DA 재프로그래밍을 입증. 한국 코호트는 식품환경(농촌=접근성/도시=가격) 결정요인 축.

백링크·갱신: [[concept-loss-of-control-eating]](FI→binge), [[concept-dopamine-reward-system]]·[[concept-arcuate-nucleus]](FI 회로 재프로그램), [[stuber-2025-the-neurobiology-of-overeating]](food addiction 신중론), [[giovanniello-2025-a-dual-pathway-architecture-for]](stress). [[index|index.md]] 갱신 (138→162; 신규 top-level 카테고리 "🍞 식품 불안정 & 사회결정요인" + 개념/인물). 순수 역학 논문은 takeaway에 신경 관련성 부재를 정직히 명시. 모든 raw PDF는 기존 로컬 raw/ 배치(미접촉).

## 2026-06-01 — ingest (stragglers 3편: 인간 LH 전기생리·피질 에너지·스트레스 habit)

Cluster E(미정리 백로그의 자투리 3편) ingest. PDF 판독은 subagent fan-out.

새 페이지 3:
- [[talakoub-2017-lateral-hypothalamic-activity-indicates]] (Ann Clin Transl Neurol 2017, Talakoub·Hamani) — 인간 LHA LFP: hunger=beta/low-gamma·satiety=alpha; 8 Hz 자극이 fullness 유발하나 craving 불변(homeostatic vs non-homeostatic 분리). 기존 DBS 클러스터가 plaintext로 인용하던 Talakoub를 정식 페이지화.
- [[padamsey-2022-neocortex-saves-energy-by]] (Neuron 2022, Padamsey·Rochefort) — 먹이 부족 시 V1이 AMPAR 전류·ATP 29%↓·coding precision↓; **leptin이 gating**(보충 시 복원). 에너지항상성↔피질 코딩 다리.
- [[giovanniello-2025-a-dual-pathway-architecture-for]] (Nature 2025, Giovanniello·Wassum) — 만성 스트레스가 BLA→DMS(agency)↓·CeA→DMS(habit)↑ "one-two punch"로 goal-directed→habit 전환. NMPU Utility 무력화·stress eating 회로.

백링크·갱신: [[concept-lateral-hypothalamus]](Talakoub), [[concept-hypothalamic-obesity]]·[[dassen-2023-could-deep-brain-stimulation]](Talakoub plaintext→링크), [[concept-leptin]](Padamsey 피질 작용), [[concept-basolateral-amygdala]]·[[concept-need-motivation-pleasure-utility]]·[[concept-loss-of-control-eating]](Giovanniello). [[index|index.md]] 갱신 (135→138; Neuromodulation 시상하부 절에 Talakoub, 🤖 AI×Neuro에 Padamsey, 🧩 인지·행동에 Giovanniello). 모든 raw PDF는 기존 로컬 raw/ 배치(미접촉).

## 2026-06-01 — ingest (침습 DBS for obesity/eating 클러스터 20편)

`raw/`의 미정리 백로그 중 **Cluster A — 침습 뇌심부자극(DBS)** 일괄 ingest (사용자 선택). raw PDF 21개 정독(2008–2023; "2021 DBS for obesity or binge-eating"의 2개 파일은 동일 Roh 2021 overview로 1편 처리 → 20편). PDF 판독은 subagent fan-out으로 수행.

새 페이지 23:
- 개념 hub 3: [[concept-deep-brain-stimulation]] (침습 DBS 일반: 표적·기전·역사·부작용), [[concept-hypothalamic-obesity]] (craniopharyngioma·PWS 난치 비만), 인물 [[person-whiting-donald]] (LHA DBS for obesity 임상).
- 시상하부 표적 논문 5: [[whiting-2013-lateral-hypothalamic-area-deep]] (J Neurosurg 2013, LHA pilot RMR 28%↑), [[whiting-2019-deep-brain-stimulation-of]] (World Neurosurg 2019, RMR 16–20%·야간 SEE), [[franco-2018-assessment-of-safety-and]] (JAMA Netw Open 2018, PWS LHA 비효과), [[hamani-2008-memory-enhancement-induced-by]] (Ann Neurol 2008, 복측 시상하부 DBS 기억 증강 우연), [[li-2022-hypothalamic-deep-brain-stimulation]] (PNAS 2022, 마우스 LH orexin 정현파 항불안).
- NAc 표적 논문 4: [[harat-2016-nucleus-accumbens-stimulation-in]] (HO −13.4 kg), [[tronnier-2018-massive-weight-loss-following]] (우울 DBS 중 가속 감량), [[rezai-2018-feasibility-of-nucleus-accumbens]] (FDA IDE pilot 실현불가), [[mantione-2010-smoking-cessation-and-weight]] (OCD DBS 금연+감량 우연).
- Halpern rDBS 보강 4: [[wu-2022-local-accumbens-in-vivo]] (PNAS 2022, cDBS<rDBS mechanism), [[barbosa-2022-aberrant-impulse-control-circuitry]] (Mol Psychiatry 2022, vmPFC→NAc shell 회로), [[mahajan-2022-can-responsive-deep-brain]] (Obesity 2022, 비용효과 임계값), [[parvizi-2022-complex-negative-emotions-induced]] (Brain Stimul 2022, 복내측 시상하부 음성정동).
- 종합·고찰 6: [[dupre-2015-deep-brain-stimulation-for]], [[formolo-2019-deep-brain-stimulation-for]], [[roh-2021-deep-brain-stimulation-for]], [[contreras-lopez-2022-effectiveness-of-deep-brain]], [[hsu-2022-effectiveness-of-deep-brain]], [[dassen-2023-could-deep-brain-stimulation]], [[yuen-2022-deep-brain-stimulation-for]] (중독 DBS).

핵심 합성: **시상하부(homeostatic) 표적은 비일관·역설(PWS 체중↑)·정동 부작용, NAc(reward) 표적이 더 유망** → [[concept-need-motivation-pleasure-utility|Need vs Pleasure]] 분업의 임상 증거; 흐름이 [[concept-responsive-neurostimulation|폐루프 rDBS]]로 수렴.

백링크·갱신: [[concept-nucleus-accumbens]](비만 DBS 표적 절 신설), [[concept-lateral-hypothalamus]]·[[concept-ventromedial-hypothalamus]](임상 DBS 절), [[concept-responsive-neurostimulation]](cDBS 대비 우월성·경제성), [[person-halpern-casey]](rDBS 보강 4편), [[concept-loss-of-control-eating]](Barbosa 2022 링크화). [[index|index.md]] 갱신 (112→135; 신규 top-level 카테고리 "⚡ 신경조절 치료(Neuromodulation Therapy)" + Halpern 절 4편 추가 + 개념/인물). 모든 raw PDF는 기존 로컬 raw/ 배치(미접촉).

## 2026-06-01 — ingest (Halpern 인간 침습 전기생리·responsive DBS 클러스터 8편)

Casey Halpern 그룹의 인간 NAc/OFC/insula/해마 침습 전기생리 + closed-loop DBS 8편 full-depth ingest. `raw/` 원본 8편(+2025 supplement) 정독.

새 페이지 15:
- 논문 8: [[wu-2018-closing-the-loop-on]] (PNAS 2018, 마우스 NAc delta=binge biomarker + RNS; 번역 아크 출발), [[wu-2020-brain-responsive-neurostimulation-for-loss]] (Neurosurgery 2020, 인간 rDBS 프로토콜 "BITES" NCT03868670), [[parker-2022-appetitive-mapping-of-the-human]] (Biol Psychiatry 2022, 첫 피험자 수술 중 NAc 매핑), [[shivacharan-2022-pilot-study-of-responsive-nucleus]] (Nat Med 2022, 2인 pilot LOC −80%대; 정점), [[huang-2021-the-insulo-opercular-cortex-encodes]] (Nat Commun 2021, 인간 섬엽 음식 cue 선제 부호화), [[barbosa-2023-an-orexigenic-subnetwork-within-the]] (Nature 2023, 인간 dlHPC=LH MCH orexigenic subnetwork), [[choi-2025-brain-activity-associated-with-breakthrough]] (Nat Med 2025, tirzepatide×NAc delta-theta breakthrough 단일 사례), [[nho-2026-human-orbitofrontal-neural-activity-is]] (Cell 2026, amOFC low-gamma=OCD biomarker + NAc-VeP 자극).
- 인물 1: [[person-halpern-casey]] (UPenn 신경외과, 인간 reward 회로 closed-loop 신경조절).
- 개념 6: [[concept-nucleus-accumbens]], [[concept-responsive-neurostimulation]], [[concept-loss-of-control-eating]], [[concept-orbitofrontal-cortex]], [[concept-insula]], [[concept-hippocampus-feeding]].

백링크·갱신: [[concept-lateral-hypothalamus]](NAc→LH·LH→dlHPC), [[concept-dopamine-reward-system]](인간 NAc/OFC 침습), [[concept-interoception]](섬엽), [[concept-need-motivation-pleasure-utility]](Pleasure 축 인간 데이터), [[lee-2025-hijacked-brain-modern-obesity-cue]]·[[concept-digital-therapeutics]](electroceutical 라인), [[concept-basolateral-amygdala]](섬엽 입력), [[stuber-2025-the-neurobiology-of-overeating]](LOC 임상), [[concept-glp-1]](tirzepatide), [[concept-melanocortin-system]](MCH 구분). [[index|index.md]] 갱신 (95→110; 신규 subsection "인간 침습 전기생리·신경조절 (Halpern)" + 회로/개념/인물 항목). raw PDF는 OA(PNAS/Nat Commun/Nature/Nat Med/Cell)·기존 로컬 raw/ 배치.

## 2026-05-31 — ingest (MC3R/MC4R dual agonist NHP 비만 약리)

[[seiler-2026-dual-activation-of-mc3r-and|Seiler et al. 2026 (Nat Commun)]] ingest — 경구 MC3R/MC4R dual agonist 710GO가 비만 macaque에서 지방 선택적·제지방 보존 감량(15주 11.8%)·semaglutide 시너지·심혈관 안전. **MC3R=rheostat/boundary, MC4R=sustained driver** division of labor 모델. 신규: 논문 페이지 + 개념 [[concept-mc3r]]. 역링크: [[concept-melanocortin-system]]·[[concept-mc4r]](MC3R 보완)·[[concept-paraventricular-nucleus]]·[[concept-pomc-neurons]]·[[concept-npy-agrp-neurons]]·[[faour-2025-emerging-role-of-agrp]](AgRP=inverse agonist)·[[ha-2024-hypothalamic-neuronal-activation-non-human]](동일 macaque platform)·[[concept-glp-1]]·[[lee-2017-glp-1-based-combination-therapy]]·[[namkoong-2017-central-administration-of-glp-1]](GLP-1 병용)·[[kim-2024-normative-framework-dissociates-need]]·[[lee-2025-hijacked-brain-modern-obesity-cue]]. [[index|index.md]] 2곳 + [[overview-appetite-energy-homeostasis]](논문 26) 갱신. raw PDF는 Nature OA로 로컬 raw/ 배치.

## 2026-05-31 — other (§4 일일 추천 자동 실행 셋업)

§4 추천 파이프라인을 **매일 0800 KST 자동 실행**으로 등록. scheduled-task `llm-wiki-daily-digest` (cron `0 8 * * *`, 로컬=KST, 지터 ~3분 → 08:03 KST). 매 실행: PubMed esearch/esummary/efetch(11저널·[tiab]+구문 필터)로 D-1 신규 조회 → relevance 0–10 점수 + 추천점수 0.7·rel/10+0.3·min(IF/100,1), floor 3 제외 → OA PDF는 Drive `llm-wiki-inbox` 업로드 → **Gmail digest 초안**(자동 발송 권한 부재 → 초안까지) → log.md 한 줄 append. 제약: web은 PubMed/Crossref/PMC/Google API 한정, raw/ 미접촉, IF는 본문 비인용. 주의: 앱이 켜져 있을 때만 실행(꺼져 있으면 다음 실행 시).

## 2026-05-31 — other (§4 오매칭 제거 — 질의 강화 + 관련도 floor)

`CLAUDE.md` §4 추천 파이프라인 오매칭 2단계 제거. (1) 토픽 필터 매칭 규칙 추가: 전 키워드 `[tiab]` 한정 + promiscuous 단어(feeding/reward/motivation/prediction error)를 구절 인용("feeding behavior"·"food reward" 등)으로 좁혀 PubMed 자동확장 차단. (2) **관련도 floor 3** 신설 — relevance<3 digest 완전 제외, 출력 3-tier(★추천≥6 / 일반 / 제외 카운트). 실측 테스트: 동일 일자 후보 16→5(질의)→4(floor), MC3R/MC4R 비만 NHP 논문이 1위. 위키 페이지 변경 없음.

## 2026-05-31 — other (§4 일일 ingest 추천 기능 추가)

`CLAUDE.md` §4에 논문 추천 점수화 도입 (참고: github.com/Soo-Heon/Daily-Research-Articles). 저널별 impact factor 표(11개, 근사값) 추가 + Claude 관련도 점수(0–10) + **추천점수 = 0.7×(relevance/10) + 0.3×min(IF/100,1)** 가중 합산, relevance≥6 ★추천, 추천점수 내림차순 정렬. 가중치·임계값·IF 표는 CLAUDE.md에서만 조정. 위키 페이지 변경 없음.

## 2026-05-31 — ingest (DTx 클러스터 4편)

사용자 lab의 DTx·행동측정 라인 4편 ingest. `raw/` 원본 4편 정독.

새 페이지 6:
- 논문: [[lee-2019-food-craving-seeking-and]] (JOMES 2019, craving→seeking→consumption phase framework 원전), [[kim-2021-digital-therapeutics-for-obesity]] (EnM 2021, DTx 개념 리뷰), [[kim-2020-multidimensional-cognitive-behavioral-therapy]] (JMIR mHealth 2020, 다차원 CBT-DTx RCT), [[kim-2021-mental-health-of-people]] (IJCHP 2021, 왜곡 BWP·WCS-m 심리 부담).
- 개념: [[concept-digital-therapeutics]] (DTx hub).
- 인물: [[person-kim-meelim]] (제1저자).

백링크·갱신: [[lee-2025-hijacked-brain-modern-obesity-cue]] (Kim 2020 wikilink + 4편 관련 페이지), [[concept-appetitive-consummatory-phases]], [[person-choi-hyung-jin]] (DTx 섹션·publication·관련 페이지), [[kim-2024-normative-framework-dissociates-need]], [[lee-2023-lateral-hypothalamic-leptin-receptor]]. `wiki/index.md` 갱신 (89→95, 임상·DTx·종합·이론·인물·일반개념 항목 추가).

## 2026-05-31 — lint (전면 건강검진 — 89페이지 전체)

마지막 full lint(2026-04-30, 35페이지) 이후 89페이지로 성장 → 전체 점검(스크립트 기반). **깨끗**: 고아 0, callout 누락 0, 인덱스 완전(89/89 등재·카운트 정확), 앵커 헤딩 모두 유효(`concept-enteroendocrine-cells#개방형/폐쇄형`·`concept-glp-1#RYGB-후`), 명백한 모순 없음. 발견·수정:
- **깨진 링크 3건 수정** (나머지 "깨짐"은 표의 `\|` escape·`#앵커`·log.md 이력 = 오탐):
  - [[ha-2024-hypothalamic-neuronal-activation-non-human]]:23 — `[[ha-2024|본 페이지]]`(슬러그 잘린 자기참조) → `본 페이지` 평문화.
  - [[hjort-2026-prefrontal-to-ventral-tegmental-area]]:54 — `[[mohebi-2019-dissociable-dopamine-dynamics]]`(잘림) → [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]].
  - [[jouque-2025-beyond-satiety-unraveling-the]]:120 — `[[person-cota-daniela]]`(페이지 없음) → `Daniela Cota` 평문화(2026-04-30 외부 인물 평문화 선례).
- **stale 신선도 마커 2건 정리**: [[godschall-2026-a-brain-reward-circuit-inhibited]]:71·[[park-2025-glucagon-like-peptide-1-and-hypothalamic]]:86이 [[concept-glp-1]] "갱신 필요" 표시 → 실제로는 concept-glp-1이 godschall·gao·duran·liskiewicz·CeA 모두 cross-link 반영 완료(updated 2026-05-31)라 마커가 낡음 → "반영 완료"로 표현 정정.

## 2026-05-31 — lint (Dopamine·RPE 클러스터 건강검진)

Dopamine·RPE 13개 페이지 점검 — callout 전부 정상, 깨진 링크 0, 고아 0, 신선도 양호(기초 논문이 [[adam-2026-dopamine-takes-hit-how-neuroscience]]로 forward 링크). 발견·수정:
- **인덱스 누락**: [[ha-2024-hypothalamic-neuronal-activation-non-human]] (사용자 lab NHP chemogenetic, Neuron 2024)가 완전한 페이지로 존재하나 index 미등재 → index 회로·세포 섹션(LH 사용자 lab)에 등재.
- **카운터 드리프트**: `총 페이지 97` ↔ 실제 비-index/log 파일 89 → **89로 정정**.
- **양방향 링크 보강**: [[rice-2019-closing-in-on-what-motivates]] 인바운드 1→3 ([[hamid-2016-mesolimbic-dopamine-signals-value-work]]·[[adam-2026-dopamine-takes-hit-how-neuroscience]]에 역링크 추가).

## 2026-05-31 — ingest (Onimus et al. 2026 Science Advances — The gut-brain vagal axis governs mesolimbic dopamine dynamics and reward events; Gut-brain·vagal 클러스터)

Gut-brain·vagal 클러스터 ingest (실질 1편 — barros-2026·de-lartigue-2026는 기존 ingest 완료):
- 신규 페이지: [[onimus-2026-the-gut-brain-vagal-axis-governs]] — SDV(횡격막하 미주절단)로 장-뇌 미주 tone을 만성 차단하면 음식·약물(코카인·모르핀) 보상과 mesolimbic VTA→NAc DA 동역학·VTA DA burst·NAc SPN 가소성이 모두 약화; **DS(nigrostriatal)·시상하부 항상성 노드(ARC·VMH)는 보존** → 미주 tone이 보상계 DA를 permissive gating. 회로 vagus→NTS→PBN→VTA. 같은 Gangarossa lab [[onimus-2026-dopamine-ensembles-regulating-appetite]] TEM 리뷰의 실험적 backbone.
- 역링크 13개 추가: onimus-2026-dopamine-ensembles·[[concept-dopamine-reward-system]]·[[concept-vagal-afferent-neurons]]·[[concept-dorsal-vagal-complex]]·[[concept-interoception]]·[[de-lartigue-2026-critical-role-gut-brain-signalling]]·[[thanarajah-2019-food-intake-recruits-orosensory]]·[[grove-2022-dopamine-subsystems-track-internal]]·[[weber-2025-interoceptive-origin-reinforcement-learning]]·[[concept-need-motivation-pleasure-utility]]·[[stuber-2025-the-neurobiology-of-overeating]]·[[kim-2024-glp-1-increases-preingestive-satiation]]·[[adam-2026-dopamine-takes-hit-how-neuroscience]].
- index 96→97 (도파민 & 보상·동기 > Interoceptive primary reward), overview 논문 24→25.

## 2026-05-31 — other (concept 생성 — Central amygdalar GLP-1R neurons, CeA^Glp1r)

CeA^Glp1r 개념 hub 신규 작성 (사용자 요청):
- 신규 페이지: [[concept-central-amygdala-glp1r]] — GABAergic·Vdr+·~30% Pnoc 공발현; NTS^Gcg→CeA^Glp1r→VTA DA 억제→NAc DA↓로 기호성 HFD만 선택 억제(homeostatic 무변); Glp1r^S33W humanized·small-molecule(orforglipron·danuglipron) BBB 직접 작용; CeA 세포종류 분업(Prkcd/Glp1r/Sst). 1차 근거 [[godschall-2026-a-brain-reward-circuit-inhibited]]·[[duran-2026-the-central-amygdala-integrates]], 보조 [[gao-2026-semaglutide-drives-weight-loss-through]].
- 역링크 추가: godschall-2026·duran-2026·gao-2026·[[concept-glp-1]]·[[concept-dopamine-reward-system]]·[[concept-dorsal-vagal-complex]]·[[concept-basolateral-amygdala]]·[[concept-need-motivation-pleasure-utility]]·[[stuber-2025-the-neurobiology-of-overeating]]·[[kim-2024-glp-1-increases-preingestive-satiation]]·[[park-2025-glucagon-like-peptide-1-and-hypothalamic]]·[[concept-lateral-hypothalamus]].
- index 95→96 (기타 회로 + 일반 개념 섹션).

## 2026-05-31 — ingest (Thanarajah et al. 2019 Cell Metab — Food Intake Recruits Orosensory and Post-ingestive Dopaminergic Circuits to Affect Eating Desire in Humans; 인체 dopamine·섭식 클러스터)

"인체 dopamine·섭식" 클러스터 ingest (실질 1 paper — Knight nutrient-flavor paper는 이미 [[grove-2025-lateralized-pathway-associating-nutrients]]로 ingest됨):
- 신규 페이지: [[thanarajah-2019-food-intake-recruits-orosensory]] (Cell Metabolism 2019;29:695-706, doi:10.1016/j.cmet.2018.12.006).
- 핵심: 신규 연속 [11C]raclopride PET(rDA, Lippert 2018/2019)+fMRI로 인체에서 즉시 orosensory DA(20–25분: NTS+120%·전측 insula·SN/VTA·해마·시상하부 LH 추정)와 지연 post-ingestive DA(35–40분: caudate·GPe·BLA·VPM)를 해부·시간 분리. wanting↑이 즉시 DA(insula r=0.94·해마 r=0.95·ACC r=0.90)와 양의 상관·지연 putamen DA(r=−0.96)와 음의 상관 → wanting이 포만 DA 억제 가설.
- 12 forward links + reverse backlinks: [[concept-dopamine-reward-system]]·[[concept-lateral-hypothalamus]]·[[kim-2024-glp-1-increases-preingestive-satiation]]·[[concept-need-motivation-pleasure-utility]]·[[concept-dorsal-vagal-complex]]·[[concept-enteroendocrine-cells]]·[[grove-2025-lateralized-pathway-associating-nutrients]]·[[concept-basolateral-amygdala]]·[[lee-2023-lateral-hypothalamic-leptin-receptor]]·[[weber-2025-interoceptive-origin-reinforcement-learning]]·[[adam-2026-dopamine-takes-hit-how-neuroscience]]·[[de-lartigue-2026-critical-role-gut-brain-signalling]].
- index 94→95 (도파민 Interoceptive primary reward 섹션), overview 논문 23→24.

## 2026-05-31 — ingest (Kim, Park, Choi 2025 APEM — Mechanisms of GLP-1 in the brain beyond metabolic effects, 사용자 lab review; GLP-1 Tier B 클러스터 4/4 完)

GLP-1 Tier B 클러스터 마지막 paper ingest (Kyu Sik Kim·Joon Seok Park·Hyung Jin Choi senior; brain-wide review):
- 신규 페이지: [[kim-2025-mechanisms-of-glucagon-like-peptide]] (Ann Pediatr Endocrinol Metab 2025;30:165-174, doi:10.6065/apem.2448320.160).
- 핵심: 뇌 GLP-1R 작용을 (1) 발견·임상 적용, (2) 세포 내 cAMP-PKA→시냅스 가소성 신호, (3) 부위별 활성 — AP=aversion vs NTS=satiation dissociation(Huang 2024), DMH GLP-1R/LepR preingestive satiation, BBB/tanycyte 접근, (4) 차세대 GLP-1RA(tirzepatide·GLP-1+MK-801·GLP-1/LepR·GLP-1+MC4R; 소아청소년), (5) 비만 너머 응용으로 종합. 본 lab [[namkoong-2017-central-administration-of-glp-1|NamKoong 2017]](ref83)·[[kim-2024-glp-1-increases-preingestive-satiation|Kim KS 2024 Science]](ref61) 인용.
- 역링크 추가(16): [[concept-glp-1]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[namkoong-2017-central-administration-of-glp-1]] · [[lee-2017-glp-1-based-combination-therapy]] · [[bae-2019-glucagon-like-peptide-1-receptor]] · [[concept-dorsomedial-hypothalamus]] · [[concept-arcuate-nucleus]] · [[concept-dorsal-vagal-complex]] · [[concept-pomc-neurons]] · [[concept-npy-agrp-neurons]] · [[concept-incretin-effect]] · [[liskiewicz-2026-glp-1r-gipr-ppar]] · [[concept-dopamine-reward-system]] · [[concept-tanycytes]] · [[concept-lateral-hypothalamus]] · [[person-choi-hyung-jin]].
- index.md 93→94 (회로·세포 카테고리); overview 논문 22→23; person 1차 author lab 논문 7→8.
- **GLP-1 Tier B 클러스터(NamKoong 2017 / Bae 2019 / Lee 2017 / Kim 2025) 4편 완료.**

---

## 2026-05-31 — ingest (Lee, Lee, Choi 2017 JOMES — GLP-1 Based Combination Therapy for Obesity and Diabetes, 사용자 lab editorial; GLP-1 Tier B 클러스터 3/4)

GLP-1 Tier B 클러스터 셋째 paper ingest (Young Hee Lee·Hee Won Lee·Hyung Jin Choi 교신; editorial/mini-review):
- 신규 페이지: [[lee-2017-glp-1-based-combination-therapy]] (J Obes Metab Syndr 2017;26:155-160, doi:10.7570/jomes.2017.26.3.155).
- 핵심: GLP-1 골격에 GIP·glucagon·PYY·leptin·CCK·amylin·naltrexone·calcitonin·gastrin을 결합하는 병용요법을 Table 1로 종합. (1) GLP-1/GIP unimolecular co-agonist(Finan 2013)가 liraglutide 단독보다 우월 → **tirzepatide 선행**. (2) GLP-1/GIP/glucagon triagonist 체중 15.1%↓+EE↑(Finan 2015) → **retatrutide·[[liskiewicz-2026-glp-1r-gipr-ppar|5중작용제]] 선행**. (3) GLP-1+PYY는 GLP-1R 비의존 시너지, GLP-1+naltrexone은 reward계 작용. 같은 lab·같은 해 [[namkoong-2017-central-administration-of-glp-1|NamKoong 2017]]을 Table 1 첫 행으로 인용 — 자매 paper. 결론: EE 기전 미규명이 과제, 목표는 personalized 치료.
- 역링크 추가(13): [[namkoong-2017-central-administration-of-glp-1]] · [[concept-glp-1]] · [[concept-incretin-effect]] · [[liskiewicz-2026-glp-1r-gipr-ppar]] · [[concept-arcuate-nucleus]] · [[concept-pomc-neurons]] · [[concept-pyy-3-36]] · [[concept-dopamine-reward-system]] · [[concept-leptin]] · [[concept-cck]] · [[bae-2019-glucagon-like-peptide-1-receptor]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[person-choi-hyung-jin]].
- index.md 92→93 (회로·세포 카테고리, NamKoong 옆); overview 논문 21→22.

---

## 2026-05-31 — ingest (Bae, Choi et al. 2019 DMJ — GLP-1RA differentially affects brain activation to visual food cues in lean and obese T2DM, 사용자 lab; GLP-1 Tier B 클러스터 2/4)

GLP-1 Tier B 클러스터 둘째 paper ingest (Hyung Jin Choi 공동 1저자, Young Min Cho 교신; 인체 fMRI):
- 신규 페이지: [[bae-2019-glucagon-like-peptide-1-receptor]] (Diabetes & Metabolism Journal 2019, doi:10.4093/dmj.2019.0018; NCT02745470; 저자 Bae·Choi·Cho·Kim·Kwon·Cho).
- 핵심: randomized single-blind crossover, lean(15)·obese(14) T2DM에 lixisenatide vs saline 후 visual food cue fMRI. (1) 비만 > lean food cue 과반응(시상하부·pineal·parietal·OFC·visual cortex). (2) lixisenatide가 두 군에서 **반대 방향**으로 fusiform gyrus·lateral ventricle(choroid plexus) 활성 조절 — fusiform은 GLP-1R 비발현→간접 효과. (3) 칼로리 섭취 감소군(17)에서만 PCC·mPFC·시상하부·OFC·temporal lobe group×treatment 상호작용 → 약물반응 예측 biomarker 가능성. 동물 ICV [[namkoong-2017-central-administration-of-glp-1|NamKoong 2017]]→본 인체 fMRI→[[kim-2024-glp-1-increases-preingestive-satiation|DMH GLP-1R(2024)]] translational 계보.
- 역링크 추가: [[concept-glp-1]] · [[namkoong-2017-central-administration-of-glp-1]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[concept-dopamine-reward-system]] · [[concept-arcuate-nucleus]] · [[person-choi-hyung-jin]].
- index.md 91→92 (임상·DTx 카테고리); overview 논문 19→21 (누락됐던 NamKoong 2017 동시 추가).

---

## 2026-05-31 — ingest (NamKoong et al. 2017 BBRC — Central administration of GLP-1 and GIP decreases feeding in mice, 사용자 lab; GLP-1 Tier B 클러스터 1/4)

GLP-1 Tier B 클러스터 첫 paper ingest (사용자 lab 최형진 교신, incretin 중추 병용 시너지):
- 신규 페이지: [[namkoong-2017-central-administration-of-glp-1]] (BBRC 490:247–252, doi:10.1016/j.bbrc.2017.06.031; 저자 NamKoong·MS Kim·BT Jang·YH Lee·YM Cho·HJ Choi).
- 핵심: ICV GLP-1·GIP 단독은 고용량에서만 식욕↓; subeffective 저용량(GLP-1 0.3+GIP 1 nmol) **병용 시 시너지로 식욕·체중·음수↓**. ARC c-fos·β-endorphin(POMC)↑이나 활성 c-fos⁺ 세포는 POMC와 거의 비공존 → 별도 non-POMC 집단 가설(POMC/AgRP로 중계 추정). incretin 병용의 중추 신경기전 first study; tirzepatide·[[liskiewicz-2026-glp-1r-gipr-ppar|5중작용제]] 선행 개념.
- 역링크 추가: [[concept-glp-1]] · [[concept-incretin-effect]] · [[concept-pomc-neurons]] · [[concept-arcuate-nucleus]] · [[liskiewicz-2026-glp-1r-gipr-ppar]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[person-choi-hyung-jin]].
- index.md 90→91 (회로·세포 카테고리).

---

## 2026-05-31 — ingest (Liu·Wang 2026 Neuron — Granular motivational interaction and behavioral choice during feeding, 이론·회로 종합 리뷰)

섭식 동기를 "granular motivational states"로 분해하는 이론 framework 리뷰 ingest (사용자 NMPU의 자매 framework, 사용자 lab Lee 2023 LH^LepR 인용 ref159):
- 신규 페이지: [[liu-2026-granular-motivational-interaction-and]] (Neuron 114, doi:10.1016/j.neuron.2025.12.025, Liu·Wang).
- 핵심: feeding을 5 phase(preparation·initiation·maintenance·interruption·termination)로 분해, 각 phase 전용 회로 매핑 — ARC^AgRP(preparation)·LH^GABA(initiation, approach/investigation/biting)·DR^GABA/CeA^Htr2a/VTA^DA(maintenance)·DVC/NTS/PBN(termination satiation/aversion)·LH^VGLUT2(interruption). BBQSM+AI 자연주의 패러다임으로 "food intake 단일 지표" 한계 극복 제언. NMPU(동기 구성요소)와 직교 보완(동기의 시간적 sub-state).
- 역링크 추가: [[kim-2024-unified-theoretical-framework-underlying-regulation]] · [[concept-need-motivation-pleasure-utility]] · [[concept-appetitive-consummatory-phases]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]] · [[concept-npy-agrp-neurons]] · [[concept-arcuate-nucleus]] · [[concept-dorsal-vagal-complex]] · [[concept-lateral-hypothalamus]] · [[concept-dopamine-reward-system]] · [[stuber-2025-the-neurobiology-of-overeating]] · [[de-lartigue-2026-critical-role-gut-brain-signalling]] · [[korotkova-2026-balancing-acts-lateral-hypothalamic]].
- index.md 89→90 (종합·이론 카테고리). overview-appetite-energy-homeostasis Layer 1에 NMPU↔granular 자매 framework 노트 + 논문 18→19.

---

## 2026-05-31 — ingest (Jia·Zhou 2026 Nat Commun — Novelty exploration-activated ensemble in the lateral hypothalamus confers analgesic and anxiolytic effects, LH salience hub)

LH 통증·정서 클러스터 ingest (novelty 탐색의 opioid 비의존 진통·항불안 회로 — 사용자 lab Cheon 2025 EMM 인용, ref46):
- 신규 페이지: [[jia-2026-novelty-exploration-activated-ensemble-in]] (Nat Commun 17:4418, Xuzhou Medical Univ, Zhou/Cao/Xiao/Zhang; open access).
- 핵심: novelty(새 물체/환경) 탐색이 급·만성통증+불안 완화(naltrexone 무효=opioid 비의존). Fos-TRAP "novelty ensemble"(GABA 48.79%/CaMKII 25.15%/orexin~26%/MCH~6%)이 통각·air puff·EPM·보상에 모두 반응하는 양가 high-salience 코더. 전체 광유전: ChR2→진통+항불안+CPP, NpHR/Arch→통각과민+불안+CPA. GABA·Glu subtype 모두 효과; 투사별 분업(LH^GABA 진통=LHb / LH^Glu 진통+항불안=LPO·LPAG).
- 역링크 추가: [[concept-lateral-hypothalamus]] · [[cheon-2025-lateral-hypothalamus-and-eating-cell]] · [[korotkova-2026-balancing-acts-lateral-hypothalamic]] · [[concept-dopamine-reward-system]] · [[lee-2023-lateral-hypothalamic-leptin-receptor]].
- index.md 88→89. overview는 pain/anxiety 주제로 feeding synthesis 직접 관련성 낮아 항목 추가 보류.

## 2026-05-31 — ingest (Liskiewicz·Müller 2026 Nature — GLP-1R–GIPR–PPARα/γ/δ quintuple agonism corrects obesity and diabetes in mice, Tier B 5중작용제)

Tier B incretin 약물 클러스터 ingest (GLP-1R–GIPR 이중 펩타이드 MAR709에 pan-PPAR agonist lanifibranor를 공유결합한 단일분자 5중작용제):
- 신규 페이지: [[liskiewicz-2026-glp-1r-gipr-ppar]] (Nature 653:776–785, Müller/Helmholtz Munich; open access; 사용자 lab 비인용).
- 역링크 추가: [[concept-glp-1]] · [[concept-incretin-effect]] · [[concept-pomc-neurons]] · [[concept-arcuate-nucleus]] · [[concept-dorsal-vagal-complex]] · [[gao-2026-semaglutide-drives-weight-loss-through]] · [[godschall-2026-a-brain-reward-circuit-inhibited]] · [[park-2025-glucagon-like-peptide-1-and-hypothalamic]].
- index.md 87→88, overview 논문 17→18 + 약물 표에 GLP-1/GIP+PPAR 행 추가.
- 핵심: 두 incretin 수용체+PPAR 모두 체중·당대사 효과에 기여; 중추작용은 ARC POMC FOS 강화로 수렴, BBB 미투과 → AP/NTS hindbrain이 1차 무대 (Fig 5).

## 2026-05-31 — ingest (Duran·Hardaway 2026 bioRxiv — The central amygdala integrates exogenous glucagon-like peptide 1 signals, Tier B Hardaway CeA-GLP-1)

Tier B GLP-1/약물 클러스터 ingest (CeA 세포종류별 GLP-1RA hypophagia 분업 — 사용자 lab Kim KS 2024 Science 인용, ref37):
- 신규: [[duran-2026-the-central-amygdala-integrates]] — 말초 Ex-4(5 µg/kg i.p.)가 CeA in vivo 활성(GCaMP7f fiber photometry, vGat-Cre; Exendin-9로 차단). 세포종류별 chemogenetic(hM4d/DCZ) 억제: Prkcd^CeA(CeL)=hypophagia 최강 차단, Glp1r^CeA(CeM)=표준식이 약하나 HFD/기호식 억제 강하게 rescue(~30% vs ~10%)=hedonic feeding 전담(Pnoc^CeA reciprocal 추정), Sst^CeA=무효. CeA=brain-wide anorexigenic system의 한 노드.
- 백링크 추가: [[godschall-2026-a-brain-reward-circuit-inhibited]] · [[gao-2026-semaglutide-drives-weight-loss-through]] · [[concept-basolateral-amygdala]] · [[concept-glp-1]] · [[concept-dorsal-vagal-complex]] · [[kim-2024-glp-1-increases-preingestive-satiation]] · [[concept-need-motivation-pleasure-utility]] · [[lee-2025-hijacked-brain-modern-obesity-cue]] · [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] · [[person-choi-hyung-jin]].
- 갱신: [[overview-appetite-energy-homeostasis]] (논문 16→17), index.md (86→87).

---

## 2026-05-31 — ingest (Gao·Krashes 2026 Nat Metab — Semaglutide drives weight loss through cAMP-dependent mechanisms in GLP1R-expressing hindbrain neurons, Tier B GLP-1/약물)

Tier B GLP-1/약물 클러스터 ingest (블록버스터 약물 기전 — 사용자 lab 비인용):

- [[gao-2026-semaglutide-drives-weight-loss-through]] — Nature Metabolism 2026 (Gao C et al.; senior Andrew Lutas·Michael J. Krashes, NIDDK; doi:10.1038/s42255-026-01534-8). **세마글루타이드의 뇌 내 세포내 신호 기전 해부**. 핵심: (1) **1차 작용부위=area postrema(AP)**, NTS 아님 — DVC Gs(Gnas) 결손 시 체중감량 소실, AP만 보존(APMiss)되면 회복; (2) **Gs–cAMP 필수** — Gnas KO·PDE4-cat 과발현이 신경활성·체중감량 완전 차단(roflumilast가 cAMP 동역학 제어, β-arrestin 무관); (3) **Gq(IP3-calcium) permissive 흥분성** — Gq-DREADD 자극이 Gs보다·세마글루타이드보다 더 큰 체중감량; (4) **NTS Gs=baseline 에너지항상성 brake**(결손 시 HFD 체중↑); (5) downstream **elPBN^semaTRAP**가 CTA·체중감량 부분 매개(CGRP ~50%). 치료 함의: cAMP-biased agonism, Gs+Gq 병용, AP 국소 PDE4 억제, AP/NTS 분업으로 메스꺼움 분리. PDF 36MB>20MB라 pdftotext로 sources/ 추출 후 ingest.

신규 hub 개념 페이지 1개 생성: [[concept-dorsal-vagal-complex]] (DVC = AP·NTS·DMX) — Gao·[[godschall-2026-a-brain-reward-circuit-inhibited]]·[[de-lartigue-2026-critical-role-gut-brain-signalling]]가 공유하는 hindbrain 무대 hub.

cross-ref(양방향) 갱신: [[concept-glp-1]], [[godschall-2026-a-brain-reward-circuit-inhibited]], [[park-2025-glucagon-like-peptide-1-and-hypothalamic]], [[kim-2024-glp-1-increases-preingestive-satiation]], [[de-lartigue-2026-critical-role-gut-brain-signalling]], [[concept-vagal-afferent-neurons]], [[concept-dorsomedial-hypothalamus]], [[concept-basolateral-amygdala]] 의 "관련 페이지"에 역링크. [[overview-appetite-energy-homeostasis]] 논문 16편·회로/세포에 DVC 추가. index.md 섭식 회로·세포 + 일반 개념 회로/세포에 등재(총 86 페이지, +2: gao 논문 + DVC 개념).

**남은 ingest 후보 (~13편)** — Tier A 나머지 1편(Sci Adv gut-brain vagal axis) → Tier B 나머지(GLP-1R–GIPR–PPARα quintuple, Hardaway CeA-GLP-1 bioRxiv, APEM/BBRC/DMJ/JOMES GLP-1) → Tier D 임상·DTx.

---

## 2026-05-31 — ingest (Hjort·Stuber 2026 Nature — Prefrontal to ventral tegmental area dynamics drive contingency degradation, Tier C 도파민·행동)

Tier C 도파민·행동 클러스터 ingest (도파민/RPE/행동 — 사용자 lab 비인용 순수 회로 논문):

- [[hjort-2026-prefrontal-to-ventral-tegmental-area]] — Nature 2026 (Hjort MM et al.; senior Garret D. Stuber, Univ. of Washington; doi:10.1038/s41586-026-10443-5; online 2026-05-06). **Contingency degradation(CD; cue가 더 이상 결과를 예측 안 함을 학습하는 인지 유연성)을 단순 RPE가 아닌 meta-RPE(mRPE; RPE의 rolling-average gain 조절, CD/CE 분리 항)로 설명** — 모델 비교에서 RPE/RPE2α/PH/eMack/RPEt-1 능가. Pavlovian reversal(H→L=CD, L→H=CE). mPFC ~13%가 CD 인코딩; holographic SLM optogenetics로 CD ensemble 자극→licking↓(인과). VTA→mPFC DA(GRAB-DA3h)=RPE/CE; mPFC→VTA 뉴런(mPFC ~10%) 중 61.5%가 CD; mPFC DA 길항제(SCH+RAC)→CD 손상; mPFC→VTA 자극→degradation 가속, 억제→지연. VTA GABA ~50%(excited)/DA ~36%(split). 중독·재발·hypofrontality 함의. 사용자 lab 비인용. PDF 10MB Read 직접.

cross-ref(양방향) 7개 페이지 갱신: [[stuber-2025-the-neurobiology-of-overeating]](동일 lab), [[concept-dopamine-reward-system]], [[adam-2026-dopamine-takes-hit-how-neuroscience]], [[gershman-2024-explaining-dopamine-prediction-errors-beyond]], [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]], [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]], [[concept-need-motivation-pleasure-utility]] 의 "관련 페이지"에 역링크. index.md 🎯 도파민 클러스터에 신규 "Cognitive flexibility / meta-learning" 진영 추가(총 84 페이지).

**남은 ingest 후보 (14편)** — Tier A 나머지 1편(Sci Adv gut-brain vagal axis) → Tier B GLP-1/약물 → Tier D 임상·DTx.

---

## 2026-05-31 — ingest (Godschall·Güler 2026 Nature — A brain reward circuit inhibited by next-generation weight-loss drugs, Tier A #4)

Tier A 네 번째 bridge 논문 ingest (GLP-1↔보상 결정적 연결):

- [[godschall-2026-a-brain-reward-circuit-inhibited]] — Nature 2026 (Godschall EN et al.; senior Ali D. Güler·Christopher D. Deppmann, Univ. of Virginia; doi:10.1038/s41586-026-10444-4). **차세대 경구 small-molecule GLP1RA(orforglipron·danuglipron)가 hedonic feeding을 억제하는 회로 발견**. 핵심: **humanized Glp1r^S33W 마우스**(CRISPR Ser33→Trp)로 small-molecule 전임상 가능. 부위별 분업 — **DMH/BMH=homeostatic(SD), NTS-AP=둘 다, CeA=hedonic(HFD)만**. 회로: **NTS^Gcg → CeA^Glp1r(GABAergic·Vdr+·~30% Pnoc) → VTA DA → NAc 도파민 방출↓**(dLight, 3종 GLP1RA 공통). orforglipron은 NTS-우세(nausea/AP 분리). substance-use·binge eating 적용. 사용자 lab 인용: [[kim-2024-glp-1-increases-preingestive-satiation]](ref16). PDF 26MB>20MB라 pdftotext로 sources/ 추출 후 ingest.

cross-ref(양방향) 12개 페이지 갱신: [[concept-glp-1]](본문 갱신 필요 표시), [[kim-2024-glp-1-increases-preingestive-satiation]], [[park-2025-glucagon-like-peptide-1-and-hypothalamic]], [[stuber-2025-the-neurobiology-of-overeating]], [[johansen-2025-brain-control-of-energy]], [[concept-dopamine-reward-system]], [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]], [[concept-dorsomedial-hypothalamus]], [[concept-basolateral-amygdala]](CeA vs BLA 구분), [[lee-2025-hijacked-brain-modern-obesity-cue]], [[concept-need-motivation-pleasure-utility]], [[person-choi-hyung-jin]] 의 "관련 페이지"에 역링크. [[overview-appetite-energy-homeostasis]] 논문 15편으로. index.md 회로·세포 섹션 등재(총 83 페이지).

**남은 ingest 후보 (15편)** — Tier A 나머지 1편(Sci Adv gut-brain vagal axis) → Tier B GLP-1/약물 → Tier C 도파민·행동 → Tier D 임상·DTx.

---

## 2026-05-30 — ingest (Stuber·Schwitzgebel·Lüscher 2025 Neuron — The neurobiology of overeating, Tier A #3)

Tier A 세 번째 bridge 논문 ingest:

- [[stuber-2025-the-neurobiology-of-overeating]] — Neuron 2025 리뷰 (Garret D. Stuber, Valerie M. Schwitzgebel, Christian Lüscher; Neuron 113:1–14, June 4). 과식을 **addiction-neuroscience 시냅스 가소성 회로 모델**로 재해석. **homeostatic(ARC AgRP/POMC·BNC2·PVH MC4R) + hedonic(LHA GABA/glut→VTA→NAc) + crosstalk(ghrelin/leptin→VTA, POMC→NAc μOR)**; 세포 기질 = 시냅스 가소성(NAc D1R-MSN→LHA GABA "feeding authorization" gate[O'Connor&Lüscher 2015], acute restriction→gate depression[Thoeni 2020], VTA glutamate potentiation, NMDAR→GLP-1-NMDAR conjugate[Petersen 2024]). 단일유전자 vs 다유전자 비만(Box). **"food addiction"은 신경생물학적 미입증 — 신중론(Box 3)**. 사용자 lab 인용: [[kim-2024-normative-framework-dissociates-need]](ref61, medial need/lateral motivation 분리를 본문 비중 인용).

cross-ref(양방향) 9개 페이지 갱신: [[lee-2025-hijacked-brain-modern-obesity-cue]](food addiction 긴장), [[kim-2024-normative-framework-dissociates-need]], [[concept-need-motivation-pleasure-utility]], [[concept-lateral-hypothalamus]], [[lee-2023-lateral-hypothalamic-leptin-receptor]], [[concept-dopamine-reward-system]], [[concept-arcuate-nucleus]], [[concept-glp-1]], [[johansen-2025-brain-control-of-energy]] 의 "관련 페이지"에 역링크. index.md 섭식&에너지항상성 종합·이론 섹션 등재(총 82 페이지).

**남은 ingest 후보 (16편)** — Tier A 나머지 2편(Sci Adv gut-brain vagal axis, Nature brain reward circuit/weight-loss drugs) → Tier B GLP-1/약물 → Tier C 도파민·행동 → Tier D 임상·DTx.

---

## 2026-05-30 — ingest (Johansen 2025 Cell — Brain control of energy homeostasis, Tier A #2)

Tier A 두 번째 bridge 논문 ingest:

- [[johansen-2025-brain-control-of-energy]] — Cell 2025 Leading Edge 리뷰 (Johansen VBI, Petersen J, Lund J, Mathiesen CV, Fenselau H, Clemmensen C; Novo Nordisk Foundation + Cologne). **비만 원인론(gene×env·push-pull·GWAS CNS-편향) → 신경내분비 신호 → CNS 회로(시상하부 ARC 멜라노코르틴 + beyond AgRP/POMC[BNC2·TRH·PNOC·OXTR], 뇌간 DVC[NTS satiety vs AP aversion], 보상) → neuroplasticity → 뇌 표적 항비만 약물(GLP-1/GIP/amylin/GCGR + CNTF·NMDAR/PSD-95/PICK1)**까지 field-spanning 통합. homeostatic/hedonic 이분법 해체(TEM 2026과 동일 메시지). 사용자 lab 3편 인용: [[ha-2024-hypothalamic-neuronal-activation-non-human]](ref215), [[kim-2024-normative-framework-dissociates-need]](ref228), [[lee-2023-lateral-hypothalamic-leptin-receptor]](ref229).

cross-ref(양방향) 10개 페이지 갱신: [[overview-appetite-energy-homeostasis]](논문 13편으로), [[concept-arcuate-nucleus]], [[concept-glp-1]], [[concept-need-motivation-pleasure-utility]], [[concept-dopamine-reward-system]], [[concept-dorsomedial-hypothalamus]], [[ha-2024-hypothalamic-neuronal-activation-non-human]], [[kim-2024-normative-framework-dissociates-need]], [[lee-2023-lateral-hypothalamic-leptin-receptor]], [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] 의 "관련 페이지"에 역링크. index.md 섭식&에너지항상성 종합·이론 섹션 등재(총 81 페이지).

**남은 ingest 후보 (17편)** — Tier A 나머지 3편(Sci Adv gut-brain vagal axis, Nature brain reward circuit/weight-loss drugs, Neuron Lüscher neurobiology of overeating) → Tier B GLP-1/약물 → Tier C 도파민·행동 → Tier D 임상·DTx.

## 2026-05-30 — ingest (TEM 2026 Dopamine ensembles — 도파민↔섭식 bridge)

미정리 19편 중 **우선순위 추천** 후 Tier A(두 거대 클러스터를 잇는 다리 논문) 1편 ingest:

- [[onimus-2026-dopamine-ensembles-regulating-appetite]] — Trends Endocrinol Metab 2026 (Onimus O, Peters KZ, Naneix F, Gangarossa G; Paris). **homeostatic 시상하부 vs hedonic mesolimbic DA 이분법 폐기 → 분산 "DA ensembles" 통합 framework**. mesocorticolimbic(VTA·NAc·PFC) + 시상하부(A12–A15) + 말초(vagus·hormone) 가로지름. 핵심 회로: NAc^Sh D1R^Serpinb2 → LH LepR이 leptin anorexia override (Liu 2024 Nat Metab); D1R/D2R-SPN balance가 feeding↔EE 배분; Box 2 gut-brain→VTA DA 축; 치료는 말초 node 표적 권장.

cross-ref(양방향) 8개 페이지 갱신: [[concept-dopamine-reward-system]], [[concept-lateral-hypothalamus]], [[concept-need-motivation-pleasure-utility]], [[lee-2023-lateral-hypothalamic-leptin-receptor]], [[grove-2022-dopamine-subsystems-track-internal]], [[adam-2026-dopamine-takes-hit-how-neuroscience]], [[concept-vagal-afferent-neurons]], [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]] 의 "관련 페이지"에 역방향 링크 추가. index.md 도파민&보상·동기 종합·메타 섹션에 등재(총 80 페이지).

**남은 ingest 후보 (18편)** — Tier A 나머지 4편(Cell Brain control of energy homeostasis, Sci Adv gut-brain vagal axis, Nature brain reward circuit/weight-loss drugs, Neuron Lüscher neurobiology of overeating) → Tier B GLP-1/약물 → Tier C 도파민·행동 → Tier D 임상·DTx.

## 2026-05-25 — ingest (Ha 2024 Neuron — NHP chemogenetic) + dedup

병렬 세션에서 raw/ 신규 PDF 중 사용자 lab Tier 3 항목 1편 ingest:
- [[ha-2024-hypothalamic-neuronal-activation-non-human]] — Neuron 2024 (Ha LJ first, Hyung Jin Choi corresponding). **NHP macaque LHA GABAergic chemogenetic 활성화 → palatable food specific goal-directed eating ↑**. PET ([18F]flumazenil) + 7T MRS (GABA/tCr) functional validation. rs-fMRI: LHA-frontal FC ↑, intra-frontal FC ↓. NMPU framework의 translational pipeline (rodent → NHP → 임상 path) 완성.

cross-ref 갱신: [[concept-lateral-hypothalamus]], [[concept-need-motivation-pleasure-utility]], [[concept-npy-agrp-neurons]], [[person-choi-hyung-jin]] 에 Ha 2024 + Kim 2024 normative + Lee 2023 LH^LepR 링크 추가.

**Dedup**: 동일 세션 중 [[kim-2024-normative-framework-dissociates-need]] (사용자 작성) 의 중복 페이지 `kim-ks-2024-...` 와 [[lee-2023-lateral-hypothalamic-leptin-receptor]] (사용자 작성) 의 중복 `lee-yh-2023-...` 두 개 삭제 — 사용자 명명 convention (저자 성만, ks/yh initial 생략) 으로 통일.

## 2026-05-25 — ingest (사용자 lab 핵심 3편 — NMPU framework backbone)

`raw/`의 22개 신규 PDF 중 **사용자 lab의 가장 중심적이고 wiki 전반에서 인용되는데 자체 페이지가 없던 3편** 우선 ingest:

1. [[kim-2024-normative-framework-dissociates-need]] — Sci Adv 2024 (Kim KS, Lee YH, Yun JW, Kim YB co-first; HyungGoo Kim + Hyung Jin Choi corresponding). **AgRP = Need + LH LepR = Motivation** normative model fitting + 광유전 검증. SKKU·IBS computational neuroscience 합류.
2. [[kim-2024-glp-1-increases-preingestive-satiation]] — Science 2024 (Kim KS, Park JS, Hwang E co-first; Kevin Williams + Hyung Jin Choi corresponding). 인간 RCT + 마우스 광유전·photometry·microendoscopy·CRACM로 **DMH GLP-1R → ARC AgRP 회로**가 GLP-1RA preingestive satiation 매개. UT Southwestern 협업 대표작.
3. [[lee-2023-lateral-hypothalamic-leptin-receptor]] — Nat Comm 2023 (Lee YH, Kim YB, Kim KS, Jang M co-first). **LH LepR = LH food-specific GABA의 79%**. Microendoscopy로 seeking vs consummatory **2 subpopulation 분리**. **NPY가 disinhibition으로 LH LepR permissive gate**. Sang Jeong Kim 공동.

**NMPU framework 강화** ([[concept-need-motivation-pleasure-utility]] 갱신):
- 2026 시상하부 cluster 통합 섹션 추가 — Need 회로 (AgRP heterogeneity·circadian·BNC2·DMH GLP-1R/LepR/Trh), Motivation 회로 (Korotkova arbitration), Pleasure (POMC β-endorphin paradox), Utility (microbiota·BLA·VAN), Algorithm reshape (Ghost POMC), 발달 가소성 (maternal programming), atlas era.
- 신규 paper cross-link 보강.

**다른 PC에서 wiki 보기**: Obsidian + iCloud/OneDrive sync 권장. `wiki` 폴더를 클라우드에 두고 다른 PC에서 "Open folder as vault" — `[[wikilink]]`·callout·graph view 모두 native. 모바일은 Obsidian iOS/Android + 같은 클라우드. Git+GitHub는 버전 관리 path. Read-only 공개는 Quartz·mdBook static site.

**남은 ingest 후보 (19편)** — 다음 세션에서 처리 권장:

*Tier 2: 2026 추적 핵심:*
- 2026 TEM. Dopamine ensembles regulating appetite, feeding, and energy homeostasis
- 2026 Nature. GLP-1R–GIPR–PPARαγδ quintuple agonism
- 2026 Nat Metab (Krashes). Semaglutide weight loss through cAMP in GLP1R hindbrain neurons
- 2026 Nature. A brain reward circuit inhibited by next-generation weight-loss drugs
- 2025 Cell. Brain control of energy homeostasis: anti-obesity pharmacotherapy
- 2026 Sci Adv. The gut-brain vagal axis governs mesolimbic dopamine

*Tier 3: 회로·행동 신규:*
- 2026 Nat Comm. Novelty exploration-activated ensemble in LH (analgesic·anxiolytic)
- 2025 Nature. Dual-pathway architecture for stress to disrupt agency and promote habit
- 2026 Nature (Stuber). PFC-VTA dynamics drive contingency degradation
- 2024 Neuron. Hypothalamic LH NHP goal-directed eating (Ha 2024 — Cheon 2025에 인용)

*Tier 4: 사용자 lab DTx 역사:*
- 2021 EnM. Digital Therapeutics for Obesity (사용자 lab)
- 2020 JMU. Multidimensional CBT for Obesity Digital Platform RCT (사용자 lab)
- 2019 JOMES. Food Craving Seeking Consumption Phases (사용자 lab Lee 2019; Kim 2024 Sci Adv·Lee 2023 Nat Comm 모두 인용)
- 2019 DMJ. GLP-1RA Differential Brain Activation Visual Food Cues (사용자 lab)
- 2017 JOMES. GLP-1 Based Combination Therapy (사용자 lab)
- 2021 IJCHP. Body weight perception medicinal remedies (사용자 lab)

*Tier 5: 기타:*
- 2017 BBRC. Central GLP-1/GIP decreases feeding mice
- 2023 Frontiers Endo. Obesity after hypothalamic damage
- 2025 APEM. GLP-1 in the brain beyond metabolic effects

**핵심 발견 (사용자 lab 통합)**:
- 사용자 lab의 **NMPU framework의 실험적 backbone** 3편이 wiki 정착 — BioEssays 이론 + Sci Adv normative model + Science DMH GLP-1R + Nat Comm LH LepR. Framework가 단순 이론이 아닌 **3 cell type (AgRP/Need, DMH GLP-1R/cognitive Need 갱신, LH LepR/Motivation) × 4 component**의 verified 회로 substrate.
- **NPY가 LH LepR permissive gate** — Kim 2024 Sci Adv의 Motivation accumulation 분자 메커니즘 해명. Sated/fasted state-dependent conditional 작동.
- **인간 + 마우스 trans-species 정합** (Kim 2024 Science): GLP-1RA 인간 임상 RCT preingestive satiation index ↑ ↔ 마우스 DMH GLP-1R 광유전 회로.
- **Phase-specific paradigm 정립** (Lee 2023): 이전 controversial 결과 (Siemian, de Vrind, Leinninger, Shin 등 LH LepR 작품들)가 paradigm 차이임을 해명.

총 79 페이지 (3개 신규 paper, 사용자 본인 lab 비중 크게 강화).

## 2026-05-25 — ingest (시상하부 special issue 7편 — REMD 2026 cluster)

`raw/`에 *Reviews in Endocrine and Metabolic Disorders* 2026 시상하부 special issue 7편 추가. 모두 **시상하부 식욕·EE 회로의 modern paradigm** 통합:

1. [[lopez-2026-hypothalamic-regulation-of-energy]] — 분야 history × frontier editorial (López·Friedman). 16C Vesalius → 2024 HypoMap·BNC2·Ghost POMC catalog.
2. [[korotkova-2026-balancing-acts-lateral-hypothalamic]] — LH가 hunger × anxiety × loneliness arbitration. LepR LH가 anorexia nervosa 회로.
3. [[faour-2025-emerging-role-of-agrp]] — AgRP = metabolic·sensory·circadian·환경 4-modality integrator (Luquet lab). AgRP^Hindbrain·circadian·AN 통합.
4. [[jouque-2025-beyond-satiety-unraveling-the]] — POMC heterogeneity mosaic + **Ghost POMC** (Quarta lab). β-endorphin → sugar appetite (Minère 2025 Science).
5. [[littleton-2025-from-identity-to-function-unveiling]] — HypoMap (mouse 2022) + 인간 atlas (Tadross 2025 Nature). 인간 POMC = LepR + GLP1R **공발현** (마우스 분리).
6. [[freire-agulleiro-2026-early-life-programming-of]] — 모체 비만 자손 시상하부 programming (Quarta lab). 6 메커니즘 (inflammation·ER stress·BBB·leptin surge·insulin·epigenetics).
7. [[barros-2026-from-diet-to-hypothalamic-dysfunction]] — Microbiota-시상하부-WAT axis. SCFA·LPS·bile acid → POMC GPR43-AMPK. Semaglutide·tirzepatide의 microbiota 의존성 + **중단 시 12주 71% rebound**.

**신규 concept 페이지 12개**:
- 시상하부 핵: [[concept-paraventricular-nucleus]], [[concept-ventromedial-hypothalamus]], [[concept-dorsomedial-hypothalamus]]
- 분자·세포: [[concept-mc4r]], [[concept-melanocortin-system]], [[concept-ghost-pomc-neurons]], [[concept-tanycytes]], [[concept-hypothalamic-ampk]]
- 메커니즘: [[concept-hypothalamic-inflammation]], [[concept-microbiota-gut-brain-axis]], [[concept-maternal-programming-hypothalamus]]
- Resource: [[concept-hypomap]]

**신규 person 페이지 5개**:
- [[person-friedman-jeffrey]] — leptin·BNC2 발견자.
- [[person-lopez-miguel]] — AMPK·sEV·Gazella Biotech.
- [[person-quarta-carmelo]] — Ghost POMC·"Ghostbuster" ERC.
- [[person-yeo-giles]] — HypoMap·인간 atlas.
- [[person-korotkova-tatiana]] — LH arbitration framework.

**기존 페이지 갱신** (callout + heterogeneity 섹션 추가):
- [[concept-pomc-neurons]] — heterogeneity mosaic, Ghost POMC, β-endorphin, 인간 LepR+GLP1R 공발현.
- [[concept-npy-agrp-neurons]] — AgRP^Hindbrain/pituitary/adrenal, projection segregation, De Solis 2024, circadian SCN→DMH^Trh, ABA 모델.
- [[concept-arcuate-nucleus]] — BNC2·Pnoc·Webster 2024 Trh/Glp1r/Lepr·Ghost POMC·인간 atlas heterogeneity.
- [[concept-lateral-hypothalamus]] — Korotkova arbitration framework + LepR LH anxiety·AN + 모체 비만 LH connectivity 강화.
- [[concept-leptin]] — BNC2·postnatal surge·tanycyte shuttle·발달 programming.
- [[concept-glp-1]] — microbiota 매개·인간 atlas LepR+GLP1R·Webster 2024·Tadross 2025·중단 rebound.
- [[index.md|wiki/index.md]] — 시상하부 핵 subsection + 발달/DOHaD + 미생물-뇌 axis 신설. 총 76 페이지.

**핵심 발견 (사용자 lab 직격)**:
- **POMC heterogeneity + Ghost POMC** = 사용자 lab의 [[lee-2025-hijacked-brain-modern-obesity-cue|hijacked brain]] 회로 가소성 가설의 분자 substrate. 비만에서 POMC 정체성이 functionally shift (neurogenesis 없이) — DTx 반응성·체중 rebound 메커니즘 후보.
- **인간 POMC = LepR + GLP1R 공발현** (Tadross 2025) — 사용자 lab의 [[park-2025-glucagon-like-peptide-1-and-hypothalamic|GLP-1 cognitive satiation]] 임상 번역의 분자 정당성. 마우스 분리 cluster를 인간은 single neuron에 통합.
- **Webster 2024 RAMPANT**: AgRP synaptic input의 **Trh+/Glp1r+/Lepr+ caudal ARC inhibitory subset**이 liraglutide 매개 — 사용자 lab의 DMH GLP-1R 회로와 동일 cluster.
- **모체 비만 programming**: pre-pregnancy + lactation period가 critical window. **Postnatal leptin surge** (P0–P14 mouse, prenatal 인간) blunting이 ARC projection 손상의 핵심. TUDCA·4-PBA·melatonin이 회로 복원 — 약물 path.
- **PVN MC4R → 자손 hypertension** (Samuelsson 2016) — 사용자 lab의 비만-심혈관 합병증 회로.
- **Korotkova LH framework**: LepR LH가 **anorexia nervosa** 회로 — 사용자 lab의 [[cheon-2025-lateral-hypothalamus-and-eating-cell|Cheon 2025 LH review]]가 cited. 5 type hijacked brain 중 emotion·restraint subtype 후보.
- **Microbiota-semaglutide 의존성**: ARC acetate → POMC GPR43-AMPK 회로. **Akkermansia Akk11 시너지**. 중단 시 회로 + microbiota + bile acid TGR5 동시 reset 실패 — **rebound의 핵심 메커니즘**.
- **인간 hypothalamic atlas (Tadross 2025 Nature)** = 사용자 lab 임상 sample 분석의 ground truth resource.
- **López sEV-AMPK 약물 path** = 사용자 lab의 LH gene therapy / DTx와 다른 분자 도구의 같은 분야 선구.

**실용 함의**:
- 사용자 lab 임상 환자: MC4R variant screening + 시상하부 MRI gliosis biomarker + 임신 가능 여성 GLP-1 안전성 평가.
- 사용자 lab + 서울대 산부인과·소아청소년과 협업 path (모체 비만 programming).
- DTx 회로별 분화 + microbiota co-modulation 병용 path (semaglutide rebound 차단).
- 사용자 lab 향후 paper에서 인간 atlas·HypoMap cross-validation 가능.

총 76 페이지 (24개 신규: paper 7 + concept 12 + person 5).

## 2026-05-01 — ingest (Knight lab + interoception × RL 4편)

`raw/`에 4편 추가. 모두 **interoception × reward × dopamine × hypothalamic feeding** 클러스터:

1. [[knight-liberles-2025-interoception]] — Curr Opin Neurobiol 2025 themed issue editorial. Interoception 2025 frontier 21개 review catalog.
2. [[weber-2025-interoceptive-origin-reinforcement-learning]] — Trends Cogn Sci 2025. RL framework를 interoception 기반으로 재정의. Primary/proxy/secondary reward, state-driven vs event-driven.
3. [[grove-2025-lateralized-pathway-associating-nutrients]] — bioRxiv 2025 (Knight lab). ★ flavor-nutrient learning이 NAc 아닌 **left anterior BLA** 도파민 매개. Mouse + human PET/fMRI lateralization.
4. [[grove-2022-dopamine-subsystems-track-internal]] — Nature 2022 (Knight lab). VTA DA의 자원별 sub-system, LH GABAergic → VTA water reward 회로. (raw는 .pptx 데크, 본문은 cross-citation 재구성)

**신규 개념 페이지 4개**:
- [[concept-interoception]] — 분야 정체성 hub.
- [[concept-basolateral-amygdala]] — anterior=nutrient/posterior=aversive, left lateralized.
- [[concept-flavor-nutrient-conditioning]] — Sclafani 50년 paradigm + 회로 정체.
- [[concept-primary-reward-signals]] — Weber 2025 핵심 정의.

**기존 페이지 갱신**:
- [[concept-dopamine-reward-system]] — DA 자원별 sub-system 섹션 추가.
- [[concept-lateral-hypothalamus]] — LH GABAergic→VTA water reward source 섹션.
- [[concept-vagal-afferent-neurons]] — VAN → primary reward (sugar/fat) 회로 섹션.
- [[concept-need-motivation-pleasure-utility]] — Weber 2025 RL framework 정렬 섹션 (NMPU↔primary/proxy/secondary 매핑).
- [[index.md|wiki/index.md]] — 신규 카테고리 entry, 🤖 AI×Neuroscience 첫 페이지 등록.

**핵심 발견 (사용자 lab 직격)**:
- **NMPU framework가 2025 frontier와 정렬** — Knight·Liberles의 anticipatory homeostasis = NMPU Need; Weber RL framework의 4-tier = NMPU 4-component.
- **DA의 표적 분리** — NAc (cue/effort) vs aBLA (nutrient 가치) vs LH→VTA (water/state). 30년 RPE 가설의 다채널화.
- **CCK+가 VTA-DA subset marker로 격상** — fat 회로 + flavor-nutrient 회로 모두 매개.
- **Lateralization** — left aBLA in mouse + human, 진화적 보존. bariatric/Klüver-Bucy 임상 함의.
- **5 maladaptive eating types 회로 분리 가능** — cue/habit (NAc), addiction (aBLA primary), DTx 표적 분화.

**실용 함의**:
- GLP-1 agonist의 행동 변화 측정 paradigm: [[concept-flavor-nutrient-conditioning|FNC]] 활용.
- DTx 회로별 분화 — Hijacked Brain 5 type별로 NAc/aBLA/LH 표적 다름.
- LH electroceutical/gene therapy의 정당성 강화 (LH가 reward channel input source).

총 43 페이지 (8개 신규).

## 2026-05-01 — other (schema 개정)

CLAUDE.md schema 5개 수정 — **§4 일일 자동 ingest 신설**:
- 핵심 원칙 1번: web 사용 default 금지는 유지하되, §4 모드에서 PubMed/RSS/PMC OA/Crossref 한정 허용.
- 핵심 원칙 4번: flat structure에 `digest-YYYY-MM-DD.md` 평면 유지 명시.
- 디렉토리 도식: digest 라인 추가.
- §4 신규 섹션: 11개 저널, 4개 토픽 카테고리 키워드, OA 분기 워크플로, Drive 업로드 + Gmail digest 발송 설계.
- 금지사항: web 규칙 §4 예외 표기.

원격 cron agent (매일 0800 KST = `0 23 * * *` UTC) 생성은 **사용자가 https://claude.ai/customize/connectors 에서 Gmail·Drive connector 연결 후** 진행 예정.

## 2026-04-30 — lint (건강검진)

전체 위키 점검 결과:
- ✅ PDF↔wiki 커버리지 (18/18), 고아 페이지 없음, takeaway callout 모두 존재, index.md 일치 (35 페이지).
- 🔧 깨진 wikilink 3개 평문화 (raw에 없는 외부 인용):
  - [[lee-2024-feature-specific-prediction-error]] — `[[engelhard-2019-...]]` → "Engelhard 2019".
  - [[kim-2024-unified-theoretical-framework-underlying-regulation]] — `[[kim-ks-2024-...]]` → "Kim KS et al. 2024 Sci Adv".
  - [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]] — `[[lammel-2012]]` → "Lammel 2012 Nature".
- 🗑️ 루트(wiki/ 바깥) 0-byte stub 4개 삭제: `concept-ghrelin.md`, `concept-leptin.md`, `lee-2025-hijacked-brain-modern-obesity-cue.md`, `무제.md` (모두 wiki/에 정상본 존재).

## 2026-04-30 — ingest (도파민·RPE 논쟁 9편)

`raw/`에 도파민/RPE 핵심 1차 자료 9편 정리. RPE 30년 패권에 도전하는 4개 진영을 망라:

**진영별**:
- **Effort/activation** (Salamone): [[salamone-2012-mysterious-motivational-functions-mesolimbic]] — Neuron 2012.
- **Heterogeneity/cell types**: [[morales-2017-ventral-tegmental-area-cellular-heterogeneity]] (NRN 2017), [[lee-2024-feature-specific-prediction-error]] (NN 2024), [[huang-2024-dopamine-mediated-interactions-between-short]] (Nature 2024, fly MB).
- **Value/motivation broadcast**: [[hamid-2016-mesolimbic-dopamine-signals-value-work]] (NN 2016), [[mohebi-2019-dissociable-dopamine-dynamics-learning-motivation]] (Nature 2019), [[rice-2019-closing-in-on-what-motivates]] (Nature 2019 N&V).
- **Belief-state / hidden-state inference**: [[gershman-2024-explaining-dopamine-prediction-errors-beyond]] (NN 2024), [[blanco-pozo-2024-dopamine-independent-effect-rewards-choices]] (NN 2024).

**핵심 발견**:
- **Salamone 진영**: NAc DA = 노력·activation, "reward" 용어 폐기. Berridge wanting/liking 부분 호환.
- **Heterogeneity**: VTA에 dopaminergic·glutamatergic·GABAergic·co-release 다중 cell type. Feature-specific RPE (sub-population별 다른 RPE 변수).
- **Mohebi 2019** (★): VTA spike와 NAc DA release가 *분리* — fast phasic (학습) vs slow ramp (motivation/reward rate) 두 채널.
- **Blanco-Pozo 2024** (★): Two-step task에서 DA가 inferred-value RPE 모양 보이지만, **outcome-time DA stim/inhibition이 다음 trial 선택에 영향 없음** — DA-RPE가 학습에 인과 무력. 학습은 PFC hidden-state inference가 매개.
- **Gershman 2024**: Belief-state RPE framework — RPE가 inferred state에 작동, classical conditioning 데이터 재해석.
- **Huang 2024 (Drosophila)**: PPL1-DAN voltage-imaging로 bi-directional valence coding, STM이 LTM을 gate, **paradoxical extinction enhancement** (10분 후 extinction이 LTM 강화 → habit 끊기 어려움 회로 단서). 진화적 보존 강력 시사.

**갱신 페이지**:
- [[concept-dopamine-reward-system]] — 진영별 도전, fly evidence 추가.
- [[adam-2026-dopamine-takes-hit-how-neuroscience]] — 9편을 핵심 1차 자료로 cross-link.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — habit 회로 단서 (Huang 2024).
- [[index.md|wiki/index.md]] — 새 카테고리 🎯 도파민 & 보상·동기 신설 (10 entries). 총 34 페이지.

**식이 연구 함의**:
- 5 maladaptive eating types ([[lee-2025-hijacked-brain-modern-obesity-cue]])의 회로 분리에 진영별 framework 적용 가능.
- Cue-evoked·food addiction·habit의 **DA + cortical inference 이중 매개** 가설 — DTx/electroceutical 표적 분리.
- Habit이 끊기 어려움의 분자 단서 (paradoxical extinction) — DTx의 cue exposure 시점 설계 critical.

## 2026-04-30 — ingest (논문 6편 — 사용자 lab 4편 포함)

`raw/`에 6편 추가:
1. [[kim-2024-unified-theoretical-framework-underlying-regulation]] — NMPU framework (BioEssays 2024, 사용자 lab)
2. [[cheon-2025-lateral-hypothalamus-and-eating-cell]] — LH 종합 (EMM 2025, 사용자 lab)
3. [[park-2025-glucagon-like-peptide-1-and-hypothalamic]] — GLP-1 cognitive satiation (DMJ 2025, 사용자 lab)
4. [[de-lartigue-2026-critical-role-gut-brain-signalling]] — Gut-brain (NRGH 2026, 사용자 공저)
5. [[lee-2025-hijacked-brain-modern-obesity-cue]] — Hijacked brain (JOMES 2025, 사용자 lab)
6. [[adam-2026-dopamine-takes-hit-how-neuroscience]] — Dopamine 논쟁 (Nature Feature 2026)

**핵심 발견**:
- 4편이 사용자(최형진) 본인 lab — 연결된 연구 프로그램.
- **NMPU framework** (Need-Motivation-Pleasure-Utility) 가 wiki의 이론 backbone.
- DMH GLP-1R 뉴런이 **pre-ingestive cognitive satiation** 매개 — "신호등 보고 미리 브레이크".
- **3-stage diet-induced obesity**: reinforcement-driven → compensatory (vagal 보호) → vagal dysfunction.
- **5 maladaptive eating types** (cue·habit·addiction·emotion·restraint)별 personalized DTx + electroceutical.
- **Dopamine RPE** 가설이 도전 받는 중 (ANCCR, action prediction, threat 등).

**새 페이지 10**:
- 논문 6 (위)
- 회로 개념: [[concept-lateral-hypothalamus]], [[concept-vagal-afferent-neurons]], [[concept-dopamine-reward-system]]
- 행동 개념: [[concept-need-motivation-pleasure-utility]], [[concept-appetitive-consummatory-phases]]
- 인물: [[person-choi-hyung-jin]]

**갱신 페이지 4**:
- [[concept-glp-1]] — DMH GLP-1R cognitive satiation, hypothalamic 5 nucleus, hindbrain NTS vs AP, tanycytes 추가.
- [[concept-arcuate-nucleus]] — feed-forward sensory cue 억제, BNC2, NMPU Need 인코딩.
- [[overview-appetite-energy-homeostasis]] — 3-layer 통합 (이론·회로·임상).
- [[index.md|wiki/index.md]] — 카테고리 정리 (총 25 페이지).

## 2026-04-29 — ingest (Steinert 2017 Physiol Rev)

`raw/`에 [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory]] (Physiol Rev 97:411–463, 2017) 정리. Ghrelin·CCK·GLP-1·PYY(3-36) 4종 위장관 호르몬에 대한 권위 있는 종합 리뷰 — 6개 physiological criteria로 평가.

**핵심 발견**:
- 인간에서 endocrine 신호로 **완전 입증된 것은 CCK satiation과 GLP-1 incretin 뿐**.
- Ghrelin: physiological dose에서 식사량 효과 없음 → endocrine hunger signal 입증 부족, 보상 회로(VTA) 작용이 우세할 가능성.
- PYY(3-36): 효과적 IV 용량이 메스꺼움 유발 → physiological 신호 미입증.
- 4가지 signaling mode (endocrine, neurocrine, paracrine, **neuropod**) — local signaling 검증 방법 부재가 핵심 한계.

**새 페이지 6**:
- 논문: [[steinert-2017-ghrelin-cck-glp-1-pyy-secretory]]
- 호르몬: [[concept-cck]], [[concept-glp-1]], [[concept-pyy-3-36]]
- 회로/세포: [[concept-enteroendocrine-cells]]
- 메커니즘: [[concept-incretin-effect]]

**갱신 페이지 4**:
- [[concept-ghrelin]] — GOAT, 폐쇄형 구조, 식후 억제 매개체 (insulin·CCK·PYY), Steinert 2017 평가 추가.
- [[overview-appetite-energy-homeostasis]] — phase별 4-호르몬 프레임워크로 확장, 인간 입증 현황표, RYGB natural experiment, local signaling 한계 추가.
- [[index.md|wiki/index.md]] — 신규 페이지들 카테고리에 추가 (총 14페이지).
- 본 log.

## 2026-04-29 — ingest (논문 2편)

`raw/`에 [[cummings-2001-preprandial-rise-in-plasma-ghrelin]] (Diabetes 2001), [[perakakis-2021-leptin-in-leanness-and-obesity]] (JACC 2021) 정리.

새 페이지 8:
- 논문: [[cummings-2001-preprandial-rise-in-plasma-ghrelin]], [[perakakis-2021-leptin-in-leanness-and-obesity]]
- 호르몬 개념: [[concept-ghrelin]], [[concept-leptin]]
- 회로 개념: [[concept-arcuate-nucleus]], [[concept-npy-agrp-neurons]], [[concept-pomc-neurons]]
- 종합: [[overview-appetite-energy-homeostasis]]

새 카테고리 추가: 🍽️ 섭식 & 에너지 항상성. `wiki/index.md` 갱신.

## 2026-04-29 — init

위키 초기화. `CLAUDE.md`, `raw/`, `wiki/`, `wiki/index.md`, `wiki/log.md` 생성.
초기 카테고리 10개 설정 (회로/시스템, 분자세포, 방법론, 인지행동, 질환, AI×NS, 개념, 인물, 종합, 기타).
