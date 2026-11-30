---
title: "Gut-brain circuits for fat preference"
type: paper
created: 2026-07-02
updated: 2026-11-30
source: raw/Li2022.pdf
authors: [Mengtong Li, Hwei-Ee Tan, Zhengyuan Lu, Katherine S. Tsang, Ashley J. Chung, Charles S. Zuker]
year: 2022
---

> [!takeaway] 연구 방향 관점의 핵심
> **지방 선호는 혀가 아니라 장에서 만들어진다.** 미각 없이도(TRPM5-KO) 지방이 **[[concept-vagal-afferent-neurons|미주]] gut-brain 축**을 통해 강한 선호를 형성. Zuker lab은 두 병렬 경로를 분리: ① **CCK-의존 generalist**(당·지방·아미노산 공통, VIP⁺ nodose, [[concept-free-fatty-acid-receptors|GPR40/GPR120]] 수용체) + ② **CCK-비의존 fat-only**(TRPA1⁺ nodose). 사용자 핵심 함의: **liking(미각)과 wanting(gut-brain)의 명시적 분리** — "지방을 원함(wanting)은 gut-brain 축, 좋아함(liking)은 미각계"라고 논문이 직접 규정. [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]](Knight)의 자매 규명이자 [[proposal-oral-fat-taste-pleasure-desire|구강 지방 연구계획서]]의 post-oral 회로 원전.

# Gut-brain circuits for fat preference (Li 2022, Zuker lab)

## 한 줄 요약
지방이 **미각 비의존적으로 장→미주→뇌(caudal NST)** 축을 통해 선호를 형성하며, 이를 매개하는 두 병렬 미주 경로(CCK-의존 generalist = GPR40/GPR120, CCK-비의존 fat-only = TRPA1)와 수용체를 유전학적으로 규명. *Nature* 610:722–730 (Zuker lab).

## 핵심 내용

### Background
- 당(sugar)은 미각과 독립적으로 **gut-brain 축**을 통해 선호를 만든다(Tan 2020 *Nature*: SGLT1→미주). 인공감미료는 미각 수용체를 켜도 선호를 못 만듦 → **post-ingestive 신호가 craving을 구동**.
- 본 연구는 **지방(fat)** 에 같은 논리를 적용·확장.

### Method
- fat(1.5% Intralipid) vs 인공감미료(AceK) **48h 선호 전환** 패러다임(초기 단맛→48h 지방 배타적 선호).
- 미각 비의존성: **TRPM5-KO**(지방 맛맹) 생쥐도 지방 선호 형성.
- 회로: cNST(caudal NST) Fos, 위내 직접 주입, **미주절단(vagotomy)**, TRAP2-TetTox로 fat-활성 cNST 뉴런 침묵, nodose ganglion **calcium imaging**(당·지방·아미노산 자극).
- 수용체: CCKAR 길항(devazepide), CRISPR로 **CD36·GPR40·GPR120 단·이·삼중 결손** + 미주 imaging + 선호 검사. VIP-cre·Trpa1-cre로 nodose 세포타입 표적(TetTox/DREADD).

### Method 상세 (2026-11-30 원문 재확인 보충)
- **동물**: 6주령 이상 성체, **암수 모두**. C57BL/6J, TRAP2, TRPM5-KO, Ai96/Ai162, Vglut2-IRES-cre, Vip-IRES-cre, Uts2b-cre, Trpa1-IRES-cre(본 논문 제작), Gpr65-cre, Piezo2-cre, Calca-cre, Oxtr-cre, Snap25-2A-GCaMP6s, Penk-IRES2-cre. Columbia IACUC 승인.
- **행동 검사에 물·먹이 제한을 쓰지 않음**(저자 강조): 48h 선호 검사·단시간 미각 검사 모두 ad libitum. 물·먹이 제한은 선호·미각 행동을 심하게 왜곡한다고 명시. 단, **Fos·TRAP 라벨링 실험만** 23h 물 제한(먹이는 ad libitum 유지 — 먹이 제한 시 food-reward 회로가 같이 켜져 라벨이 오염되기 때문).
- **농도가 실험마다 다름**: 48h 선호 검사 = **1.5% Intralipid vs 3 mM AceK**(두 자극의 매력도를 맞추기 위해 낮은 농도), Fos/TRAP = **20% Intralipid**(90분 창에 충분히 섭취·소화되도록), nodose imaging = **10% linoleic acid**(및 10% ALA/DHA/oleic/hexanoic), sugar = **500 mM glucose**, 아미노산 = **250 mM 혼합**(methionine·serine·alanine·glutamine·cysteine 각 50 mM). 질감 대조 = 0.1–0.3% xanthan gum(+0.05% Tween 80), 10% mineral oil.
- **선호 지수 산출**: 사전 100 trial(각 trial = 첫 lick으로 시작, 5초, ITI 30초) → 양 병 500 lick 노출 2회 → 36h(또는 48h LCD 카운터 세션) 자유 선택. pre = 첫 2–4h(또는 4h) 지방 lick 분율, post = 마지막 2–4h(또는 4h). **pre index > 0.75 생쥐는 제외**(초기 지방 편향; 전체의 20% 미만).
- **위내(intragastric) 주입**: 카테터 유치 후 5일 이상 회복, PBS 또는 **20% Intralipid 1.5 ml을 0.050 ml/min**으로.
- **장내(intestinal) 자극**: 십이지장 bulb에 카테터, **10 cm 원위부를 절단해 배출구**를 만듦. 자극은 **10초(33 µl)** — 10초로 제한한 이유는 비선택적 osmolarity 반응(>250 mM, 60초 이상에서 큰 비영양소 미주 반응) 회피. 세척 180초, 자극당 3회 이상 반복.
- **중요한 기술적 주의**: Intralipid는 복합 유제라 imaging용으로는 **lipase 4 mg/ml, 10 mM CaCl₂, 37°C 5시간 이상 사전 소화**가 필요. 미소화 복합유로 장을 자극하면 "부정확·불안정한 반응"(data not shown). 섭취 실험에서는 위 내인성 lipase가 대신한다.
- **약물**: devazepide(CCKAR 길항) **4 mg/kg**, 장내+복강 동시 투여 후 5분. 글루타메이트 대조 = **AP3 2 mg/kg + kynurenic acid 300 µg/kg**. CCK 펩타이드 **1 µg/ml, 60초**. DREADD 작용제 clozapine **5 mg/l**(음용수).
- **좌표·바이러스**: cNST = bregma 기준 caudal 7.5 mm, lateral ±0.3 mm, ventral 3.7–4 mm. photometry 400 µm core 0.48 NA. TRAP2에 AAV9 CBA.FLEX-TetTox 300 nl/마우스(cNST), nodose는 **600 nl/ganglion 양측**, **26일 이상 회복 후** 행동 검사.
- **TRAP 프로토콜**: 20% Intralipid 1시간 노출 → 4-OHT **12.5 mg/kg** i.p. → 3시간 추가 노출(총 4h) → 10일 이상 후 사용.
- **수술 생존율 한계(저자 명시)**: Vip-cre는 거의 전부 생존했으나 **Trpa1-cre는 50%만 양측 주입 수술에서 생존**.
- **Imaging 분석**: 5 Hz 획득, NoRMCorre 운동보정, ImageJ Cell Magic Wand 수동 분할, FISSA neuropil 제거, OASIS deconvolution. 수용체 KO 연구는 **responder 기준 최소 피크 1% ΔF/F**, wild type responder 수를 100%로 정규화. GCaMP6s는 Cre 교배 대신 **Snap25-GCaMP6s 직접 융합주**를 사용(KO 조합 교배 부담 때문).
- **통계**: 표본 크기 사전 계산 없음, **맹검 없음, 무작위 배정 없음**(저자 명시). one-way/two-way ANOVA + Tukey HSD, two-tailed t-test, two-sided Mann–Whitney U.

### Result
1. **미각 비의존 gut-brain 지방 선호**: 지방은 cNST를 강하게 활성(위내 주입으로 충분, vagotomy로 소실). fat-활성 cNST 뉴런 침묵 → **즉각 매력(innate attraction)은 정상**이나 **post-ingestive 지방 선호 형성 실패** → liking≠wanting 분리.
2. **두 병렬 미주 경로**:
   - **Generalist(당·지방·아미노산 공통)**: **CCK-의존**. **VIP⁺(UTS2b) nodose** 뉴런; CCKAR 길항으로 세 영양소 반응 모두 차단. VIP 뉴런 침묵→선호 형성 실패, 인공활성(DREADD)→새 선호 창출.
   - **Fat-only**: **CCK-비의존**. **TRPA1⁺ nodose** 뉴런; CCKAR 길항 무효. TRPA1 뉴런 침묵→지방 선호만 소실(당 선호 보존).
3. **장 지방 수용체 = GPR40 + GPR120**: 삼중/이중 결손 imaging·행동에서 **GPR40/GPR120 이중결손(및 삼중결손)만** 지방 미주 반응·지방 선호를 소실. **CD36 단독결손·CD36 포함 이중결손은 정상** → 장의 gut-brain 지방 선호엔 **GPR40/GPR120이 필수, CD36는 불요**(구강 taste bud와 대비!). 당 반응은 모든 결손에서 보존(SGLT1 별도).

### 그림별 정량 결과 (2026-11-30 원문 재확인 보충)
- **Fig. 1 선호 전환**: 1.5% IL vs 3 mM AceK. 초기에는 **감미료 선호(index < 0.5)**였으나 24h에 거의 지방 병에서만 마시고 48h에 전환 완료. n=7, paired t-test **P=1.9×10⁻⁵**. Fos: 20% IL vs 0.3% xanthan gum, cNST(bregma −7.5 mm, 200×200 µm 창) n=5, Mann–Whitney **P=7.9×10⁻³**.
- **ED Fig. 1 — 칼로리·미각 대조**(페이지에 없던 핵심 대조):
  - 즉각 매력: AceK vs 물 n=9 **P=2×10⁻⁶**, 1.5% IL vs 물 n=9 **P=2×10⁻⁵**.
  - **TRPM5-KO는 지방의 즉각 매력이 소실**(30분 검사에서 두 병 무작위 선택; WT n=11 vs KO n=12, Mann–Whitney **P=1.6×10⁻³**)지만, **48h 후섭취 지방 선호는 정상 형성**(n=6, **P=7.4×10⁻⁴**).
  - **칼로리 대조**: SGLT1을 켜지 않아 후섭취 선호를 만들지 않는 **fructose**를 비교자로 선택. 등칼로리(각 0.15 kcal/ml) 조건 n=7 **P=8×10⁻⁴**, fructose를 **2배 칼로리(0.3 kcal/ml)** 로 올려도 전원이 지방으로 전환 n=7 **P=1×10⁻⁵** → **칼로리가 지방 선호를 만드는 것이 아님**.
- **ED Fig. 2 — 지방 종류·투여 경로**: 10% linoleic acid(n=5, **P=3.4×10⁻⁵** vs 10% mineral oil n=5)·10% oleic acid 모두 cNST Fos 유발, mineral oil은 아님(→ **질감·지질 그 자체가 아니라 유리지방산**). 위내 IL vs PBS n=5 **P=8×10⁻³**. area postrema 라벨은 가변적이며 경구/위내 무관.
- **Fig. 2 — 미주 필수성**: cNST photometry 반응은 **양측 vagotomy 후 완전 소실**(n=6, paired t-test sugar **P=4.6×10⁻⁸**, fat **P=4.9×10⁻⁸**). cNST TetTox: 대조 n=10 vs TetTox n=9, 지방 섭취 분율 Mann–Whitney **P=1.4×10⁻³**; **총 섭취량은 동일**(대조 9.9±2.3 ml, TetTox 8.3±2.1 ml) → 섭취 자체가 아니라 선호 형성이 선택적으로 차단.
- **미주 세포 수치(핵심 정량)**: Vglut2-GCaMP6s **1,813개 뉴런/22 ganglia** 중 **323개(17%)** 가 영양소 반응. 그 중 **151개(47%) = sugar/fat 양쪽(= nutrient responder, 아미노산도 반응)**, **153개(47%) = fat-only**. 당·아미노산엔 반응하나 지방엔 반응하지 않는 뉴런은 **1,884개 중 14개(ganglion당 1개 미만)** 로 무시 가능 → **"지방에 반응하지 않는 영양소 센서는 사실상 없다."** fat responder 예시: 10% LA에 **84/515 cells(8 ganglia)**.
- **ED Fig. 4 — 지방산 범용성**: 같은 뉴런이 10% LA와 사전소화 Intralipid에 모두 반응(116/634, 7 ganglia). α-linolenic 49/322, DHA 51/348, oleic 39/418, hexanoic 52/495 → **사슬 길이·포화도와 무관하게 광범위 식이 지방산**.
- **Fig. 3 / ED Fig. 6 — CCK 의존성 정량**: devazepide 후 nutrient responder는 LA·glucose·AA 전부 소실(각 n=37, **P=1×10⁻⁹**), **fat-only는 무변화**(n=38, **P=0.11**; 반복 세트 n=19, P=0.54). 글루타메이트 길항(AP3+kynurenic acid)은 당 반응에 **무효**(nutrient responder P=0.07). CCK(1 µg/ml) 직접 적용 시 **nutrient responder는 전원 반응, fat-only는 무반응**; 반대로 **CCK에 반응하는 미주 뉴런의 대다수(n=136)는 영양소에 반응하지 않음** → CCK 반응성만으로는 선호 회로를 정의할 수 없다.
- **Fig. 3d / ED Fig. 7 — VIP·Uts2b 동일성**: VIP 미주 뉴런 중 **~30%(60/203, 9 ganglia)** 가 영양소 반응, **지방 전용은 ~4%뿐**. Uts2b-GCaMP6s에서 **52/207(7 ganglia)** 가 nutrient responder → **VIP = UTS2b = generalist 클러스터**. Cckar-cre 검증은 724 뉴런/12 ganglia.
- **Fig. 4 — VIP 침묵/인공활성**: VIP-TetTox는 지방 선호 소실(대조 n=7 vs n=8, **P=3×10⁻⁴**)·당 선호도 소실(**P=6×10⁻⁴**). hM3Dq(라벨 효율 **43±4%**, n=9): cherry/grape 중 **덜 선호한 맛**에 clozapine을 넣어 48h 조건화 → DREADD 군 **전원 전환**(n=6, **P=9.6×10⁻⁴**), 비발현 대조는 전환 없음(n=8, **P=0.061**, 오히려 약한 회피 경향).
- **Fig. 5 — TRPA1 = fat-only**: Trpa1-GCaMP6s 163 뉴런/5 ganglia 중 **~24%** 가 지방에만 반응(당·AA 무반응). 후보 5개 중 **Gpr65(4 ganglia)·Piezo2·Calca(168 뉴런/5)·Oxtr(89 뉴런/6)** 는 지방·당 모두 무반응(GPR65는 고농도·장시간 자극에서 비선택적 osmolarity 반응자로 알려짐). Trpa1-TetTox: **지방 선호만 소실**(n=6 vs 대조 n=7, **P=1.1×10⁻³**), **당 선호 보존**(**P=0.23**).
- **ED Fig. 8 — 특이성 대조**(중요): cNST·VIP·TRPA1 침묵 생쥐 모두 총 섭취량 차이 없음(P=0.151 / 0.69 / 0.44), 30분 즉각 매력도 정상(AceK P=0.36·0.66; 200 mM glucose P=0.45·0.67; 1.5% IL **P=0.87·0.91**), **체중 변화 없음**(VIP-TetTox n=7 vs 대조 n=10, two-way ANOVA **P=0.37**) → 포만·섭식 일반 결함이 아님.
- **Fig. 6 — 수용체 유전학 정량**: SGLT1-KO는 **당 미주 반응 전멸, 지방 반응 정상**(174/903 뉴런, 10 ganglia). 미주 지방 반응(ANOVA+Tukey vs Snap25-GCaMP6s 대조): CD36-KO P=0.99, GPR40-KO P=0.89, GPR120-KO P=0.53, CD36/GPR40 P=0.96, CD36/GPR120 P=0.99 — **GPR40/GPR120 이중 P=5×10⁻⁶(n=7), 삼중 P=4×10⁻⁶(n=6)** 만 소실. 행동(pre vs post 지방 선호 paired t-test): WT n=11 **P=2×10⁻⁶**, CD36 n=8 P=4.8×10⁻³, GPR40 n=12 P=1×10⁻⁴, GPR120 n=14 P=1.03×10⁻⁴, CD36/GPR40 n=5 P=2×10⁻², CD36/GPR120 n=6 P=1.7×10⁻³ — 즉 **이들은 모두 정상적으로 지방 선호를 획득**; 반면 **GPR40/GPR120 이중 n=7 P=0.81, 삼중 n=9 P=0.46(선호 형성 실패)**. 당 선호는 보존(WT n=10 P=2.9×10⁻⁵, 이중 n=9 P=8.0×10⁻⁵, 삼중 n=7 P=1.9×10⁻³). 이중·삼중 KO의 **지방 즉각 매력도 정상**(Tukey vs WT: 지방 P=0.25·0.98, 감미료 P=0.96·0.26).
- **KO 분자 구조(ED Fig. 9f)**: CD36는 지방산 결합 소수성 포켓 일부(잔기 107–185)를 포함한 626 nt 결손, GPR40은 단백질 75% 이상 제거(695 nt), GPR120은 412 nt 결손 + frameshift로 잔여 2/3 번역 파괴 → **단순 발현 저하가 아닌 기능 제거**임을 구조적으로 명시.

### Claim
- 당·지방 모두 **미각을 넘어 전용 gut-brain 회로**로 소비를 구동. 지방 선호 형성의 4단계(수용체 결합→EEC-CCK 신호→미주 활성→cNST 방송) 어디를 막아도 선호 차단.
- **CCK = generalist 축의 전달자**(포만호르몬이자 영양소 선호 신호의 이중 역할). VIP/UTS2b nodose = generalist, TRPA1 nodose = fat-specialist.
- Discussion 명제(사용자 핵심): **"Liking sweet and fat(선천적 매력)은 미각계의 활성; Wanting sugar and fat은 gut-brain 축의 결과."**

## 방법·해석 유의
- 본 회로는 **post-oral** 지방(장 수용체 GPR40/GPR120). 구강 taste bud의 [[concept-cd36|CD36]]([[laugerette-2005-cd36-involvement-in-orosensory-detection|Laugerette 2005]])와 **분자적으로 분리** — 같은 지방이라도 감지 부위별 수용체가 다름.
- [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]](Knight)는 같은 fat gut sensor를 **GPR40/120 + CD36**로 기술 — 본 논문은 CD36 불요를 CRISPR로 명시(경미한 문헌 강조 차이; 향후 조율 필요).
- global(비-조건부) knockout — 발달 보상 가능성은 저자도 명시("these are global knockouts, rather than conditional knockouts"). 또한 GPR40/GPR120은 장 EEC 외 여러 조직에 발현하므로 **장 특이성은 직접 증명되지 않음**(저자는 장 CCK⁺ EEC가 SGLT1·GPR40·GPR120을 공발현할 것이라 "예상"하며 단일세포 아틀라스를 근거로 들지만, 직접 확인은 future work으로 남김).
- **아미노산 수용체는 미지**("the nature of the amino acid receptor is not yet known") — generalist 축의 세 영양소 중 하나는 분자 수준에서 빈칸.
- **저자 주장 vs 데이터 간극**: ① CCK가 "호르몬이 아니라 전달자(transmitter)로서" 작동한다는 주장은 약리학(devazepide)·외인성 CCK 적용에 근거하며, **CCK⁺ EEC의 조건부 제거나 CCK 방출 측정은 없음**. ② 4단계 모델(수용체→EEC-CCK→미주→cNST)의 2단계(EEC)는 본 논문에서 직접 조작되지 않았다. ③ "CCK에 반응하는 미주 뉴런의 대다수는 영양소에 무반응"(ED Fig. 7e, n=136)이므로 **CCKAR 발현 자체가 선호 회로의 충분 조건이 아니며**, VIP/UTS2b라는 추가 분자 좌표가 필요하다.
- **설계상 한계**: 맹검·무작위 배정·표본크기 사전계산 모두 없음(Methods 명시). 초기 지방 편향(pre index > 0.75) 생쥐 제외는 **선호 전환 효과를 과대 추정할 수 있는 선택 편향**(전체의 <20%).
- **이중 해리의 방향성 주의**: TRPM5-KO는 **즉각 매력은 잃고 후섭취 선호는 유지**, GPR40/GPR120 이중 KO·cNST/VIP/TRPA1 침묵은 **즉각 매력은 유지하고 후섭취 선호를 잃음** → liking/wanting 분리의 근거는 이 **양방향 해리**이며, 단일 조작이 아니다.
- cNST photometry는 **좌측 cNST 단측 기록**(AP 라벨 혼입을 줄이려 Penk-cre + AAV-GCaMP6s로 cNST 표적)이므로, Fos의 양측 활성과 달리 편측화(lateralization)는 검증되지 않았다 — [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]의 편측화 주장과 직접 비교할 데이터가 아니다.

## 관련 페이지
- [[concept-vagal-afferent-neurons]] — 지방 gut-brain 축의 미주 conduit(VIP·TRPA1 nodose 세포타입).
- [[concept-cck]] — generalist 경로의 전달자(CCK-의존 vs fat-only 분리).
- [[concept-free-fatty-acid-receptors]] — 장 지방 수용체 GPR40(FFAR1)/GPR120(FFAR4) — 본 논문이 필수로 규명.
- [[concept-cd36]] — 구강엔 필수, 장 gut-brain 선호엔 불요(대비).
- [[concept-enteroendocrine-cells]] — CCK⁺ EEC가 당·지방·아미노산 gut sensor.
- [[grove-2025-lateralized-pathway-associating-nutrients]] — 자매 규명(fat→VTA-DA-CCK→aBLA); 병렬 회로 정체.
- [[concept-flavor-nutrient-conditioning]] — post-oral 영양=진짜 reinforcer; 지방 평행 경로.
- [[concept-primary-reward-signals]] — event-driven fat primary reward(GPR40/120/CD36).
- [[concept-liking-wanting]] — liking(미각) vs wanting(gut-brain) 명시적 분리.
- [[proposal-oral-fat-taste-pleasure-desire]] — 구강 vs post-oral 지방 신호 분리 연구계획서(본 논문=post-oral 원전).
- [[person-zuker-charles]] — 저자 hub(gut-brain 당·지방 선호, 미각 coding).
- [[concept-fat-taste]] — 구강 지방 감지와 대비되는 post-oral 축.
- [[de-lartigue-2026-critical-role-gut-brain-signalling]] — gut-brain 종합 맥락.
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[dipatrizio-2011-endocannabinoid-signal-in-the-gut]] — 선행 연구: 지방 sham feeding(구강 감각 격리)이 **미주 원심성(efferent vagal) 섬유**를 통해 rat 공장(jejunum)의 2-AG·anandamide를 동원하고, 십이지장 내 rimonabant가 지방 sham 섭취를 억제 → 장 CB1이 지방 섭취를 구동(Piomelli lab, PNAS 2011). ⚠️ 두 논문에 **공유 저자 없음**(Xiaosong Li ≠ Mengtong Li, 성만 동일) — 주제상의 상보 관계.
- [[concept-endocannabinoid-system]] — CB1 축 hub.
- [[bai-2022-enteroendocrine-cell-types-that-drive]] — 상보: 장→뇌 선호/혐오를 EEC 아형으로 해부.
- [[tellez-2016-separate-circuitries-encode-hedonic-nutritional]] — 당 vs 지방의 gut-brain 후-섭취 보상(동일 계열).
- [[concept-parabrachial-cgrp-alarm]] — **대조**: 지방 선호의 영양소 identity 분해는 vagal afferent 수준(VIP generalist vs TRPA1 fat-only)에서 일어나고 PBN은 이 경로에 등장하지 않는다.
- [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement]] — 미각 비의존 지방 보상의 행동학적 선행 증거(2013). 본 논문이 그 상류 미주 회로를 규명.
- [[khorisantono-2026-the-human-hypothalamus-encodes]] — **앞단(구강·흡수 전) 인간 짝**: 이 논문의 장–뇌 축보다 이른 시점에, 구강 질감이 만든 지방 예측오차가 시상하부에 나타난다. 저자들은 느린 post-ingestive 되먹임의 보완으로 위치시킨다.
