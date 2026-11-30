---
title: Free fatty acid receptors (GPR40/FFAR1, GPR120/FFAR4)
type: concept
created: 2026-07-02
updated: 2026-11-30
aliases: [FFAR1, FFAR4, GPR40, GPR120, free fatty acid receptor, 유리지방산 수용체]
---

> [!takeaway] 연구 방향 관점의 핵심
> GPR40(FFAR1)·GPR120(FFAR4) = **long-chain fatty acid에 반응하는 GPCR형 지방 수용체**로, [[concept-cd36|CD36]](비-GPCR)과 함께 지방 감지의 두 축. taste bud(지방맛)·장(EEC의 CCK·GLP-1 분비)·hypothalamus에 발현. 사용자 핵심: **장 gut-brain 지방 선호(wanting)엔 GPR40/GPR120이 필수**([[li-2022-gut-brain-circuits-for-fat-preference|Li 2022]] CRISPR) — 구강 CD36와 부위·기능이 분리. GPR120은 **GLP-1 분비**도 매개 → 지방 감지와 [[concept-glp-1|incretin]]·항비만 약물의 접점.

# Free fatty acid receptors (GPR40 / GPR120)

## 정의
Long-chain fatty acid(LCFA, MUFA·PUFA 포함)에 반응하는 **G protein-coupled receptor(GPCR)** 계열 지방 수용체.
- **GPR40 = FFAR1**: 췌장 β-cell(인슐린 분비 증강)·장 EEC·taste bud.
- **GPR120 = FFAR4**: 장 EEC(GLP-1 분비)·대식세포(항염)·지방조직·taste bud.
- CD36(scavenger receptor, 비-GPCR)과 함께 지방 화학감지 담당하나 **신호 방식·조절이 다름**.

## 부위별 역할

### taste bud(지방맛)
- 둘 다 결손 시 지방(oleic·linoleic acid) 선호↓(Cartoni 2010).
- **GPR120은 CD36과 달리 식이지방에 불변**(안정 센서) — [[martin-2011-the-lipid-sensor-candidates-cd36|Martin 2011]]. CD36=food-sensitive, GPR120=stable.
- GPR40 taste bud 발현은 논쟁(Besnard lab 미검출).

### 장(gut-brain 지방 선호) ★
- **장 지방 gut-brain 선호(post-oral wanting)의 필수 수용체 = GPR40 + GPR120**([[li-2022-gut-brain-circuits-for-fat-preference|Li 2022]]): 이중/삼중 결손만 지방 미주 반응·선호를 소실, **CD36 결손은 정상**.
- EEC에서 LCFA 감지 → **CCK·GLP-1 분비** → 미주 구심성.

#### Li 2022의 정확한 수치 (2026-11-30 원문 재확인 보강)
- **결손 조합 전수 검증**: CRISPR로 CD36·GPR40·GPR120의 **단일·이중·삼중 7개 조합**을 모두 만들어, 장내 10% linoleic acid 자극에 대한 미주 반응을 **Snap25-GCaMP6s** 배경에서 측정. 대조군 대비 유의한 감소는 **GPR40/GPR120 이중(P=5×10⁻⁶, n=7)과 삼중(P=4×10⁻⁶, n=6)** 뿐 — CD36 단독 P=0.99, GPR40 단독 P=0.89, GPR120 단독 P=0.53, CD36/GPR40 P=0.96, CD36/GPR120 P=0.99(ANOVA+Tukey).
- **행동도 같은 경계선**: 48h 지방 선호 형성(pre vs post)은 CD36·GPR40·GPR120 단독과 CD36 포함 이중에서 **모두 정상 획득**(P=4.8×10⁻³ ~ 2×10⁻²), **GPR40/GPR120 이중(n=7, P=0.81)·삼중(n=9, P=0.46)에서만 실패**. 당 선호는 모든 결손에서 보존.
- **"필수"의 의미**: GPR40과 GPR120은 **서로 중복(redundant)** 이며 **합쳐서** 필수다 — 어느 하나만 지우면 표현형이 없다. 단일 결손 실험으로 FFAR의 기여를 부정하는 추론은 성립하지 않는다.
- **두 미주 경로가 같은 수용체를 공유**: GPR40/GPR120 이중 결손에서 **CCK-의존 generalist(VIP/UTS2b)와 CCK-비의존 fat-only(TRPA1) 양쪽의 지방 반응이 모두 소실** → 수용체 층위는 공통, 분기는 EEC→미주 전달 단계(CCK 의존성)에서 일어난다.
- **결손의 분자적 범위**(ED Fig. 9f): CD36는 지방산 결합 소수성 포켓을 포함한 잔기 107–185 제거, GPR40은 단백질 75% 이상 제거, GPR120은 frameshift로 잔여 2/3 번역 파괴 → **발현 감소가 아닌 기능 제거**.
- **구강과의 분리는 '같은 생쥐 안에서' 확인됨**: 이 이중·삼중 결손 생쥐는 **지방의 즉각 매력(30분 brief-access)이 정상**(Tukey vs WT, P=0.25·0.98) → 장 FFAR는 **wanting(후섭취 선호 학습)** 전용이고 **liking(구강 매력)** 과는 분리된다.
- ⚠️ 한계: **global KO**(저자 명시)이며 장 특이·EEC 특이 조건부 제거는 없음. 따라서 "장의 GPR40/GPR120"이라는 국재 주장은 **장내 직접 자극 + 미주 의존성**이라는 맥락 증거에 기댄 것이다.

### GLP-1 분비
- **GPR120이 유리지방산의 GLP-1 분비를 매개**(Hirasawa 2005 *Nat Med*) → [[concept-incretin-effect|incretin]] 축과 지방 감지 연결.

### hypothalamus
- GPR119·GPR120·FATP1과 함께 hypothalamus 발현([[moulle-2013-fatty-acid-transporter-cd36-mediates|Moullé 2013]]); 중추 FA 감지에서 CD36가 주도.

## CD36 vs GPR40/GPR120 요약
| | CD36 | GPR40/GPR120 |
|---|---|---|
| 유형 | scavenger receptor(비-GPCR) | GPCR |
| 구강 지방선호 | 필수 | 기여(결손 시↓) |
| **장 gut-brain 선호** | **불요** | **필수**(Li 2022) |
| 식이지방 조절(taste bud) | 후전사 급감 | 불변 |
| GLP-1 분비 | — | GPR120 매개 |

### 상피 극성이 설명하는 분업 (Garrido 2026)
[[garrido-2026-lipid-sensing-and-brain-hormone|Garrido 2026]]은 장세포·EEC의 지질 수용체가 **막 극성으로 분업**한다고 정리한다(Fig. 1).

| 수용체 | 막 위치 | 감지 대상·역할 |
|---|---|---|
| **[[concept-cd36\|CD36]]** | **apical**(내강 쪽) | 지방산 translocase; [[concept-cck\|CCK]] 분비세포와 공발현, PPARγ가 발현 조절, 번역후 수식·막 수송이 국재를 제어 → 지방산 흡수·호르몬 분비에 관여 |
| **GPR40·GPR120** | **basolateral**(주로) | 흡수된 지방산 감지 → CCK·GIP·GLP-1 분비 |
| GPR119 | apical + basolateral | 2-oleoyl glycerol·oleoylethanolamide 등 |

- 이 배치는 위키 안의 겉보기 충돌 — [[li-2022-gut-brain-circuits-for-fat-preference|Li 2022]]의 "장 선호엔 CD36 불요"(미주 반응·선호 학습 지표) vs [[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025]]의 GPR40/120/CD36 3중 **약리** 차단·Garrido 2026의 "CD36 = 지질 감지의 상류 매개자" — 을 **어느 단계(내강 접촉 vs 흡수 후 감지)·어느 지표(호르몬 분비 vs 선호 학습)를 봤는가**의 문제로 재정의한다.
- 실무 함의: 장 지질 감지를 약물로 건드릴 때 apical(CD36·GPR119)과 basolateral(GPR40/120) 표적은 **투여 경로·제형이 달라진다**.

### ⚠️ Li 2022 vs Grove 2025 — CD36의 지위 (2026-11-30 양측 원문 재확인)
두 논문이 **"장 지방 센서"를 다르게 쓴다**. 어느 쪽도 상대를 반증하지 않으며, 설계가 다르다.

| | [[li-2022-gut-brain-circuits-for-fat-preference\|Li 2022]] (Zuker) | [[grove-2025-lateralized-pathway-associating-nutrients\|Grove 2025]] (Knight) |
|---|---|---|
| 조작 | **유전적**: CRISPR 단·이·삼중 KO 전수 | **약리적**: GPR40/120/CD36 **3중 동시 차단** |
| 지표 | nodose Ca²⁺ 반응 + 48h 선호 학습 | **aBLA 도파민** 신호 |
| CD36 결론 | **불요**(단독·CD36 포함 이중 모두 정상, P≥0.96) | 3중 차단으로 신호 소실 — **CD36 개별 기여는 분해되지 않음** |
| 미주 조작 | **양측 vagotomy → cNST 지방 반응 완전 소실**(P=4.9×10⁻⁸, n=6) | **편측 vagotomy → 양쪽 반구에서 모두 감소**(좌우 비대칭의 말초 기원 기각) |

- **해석의 요점**: Grove의 3중 차단은 **CD36가 필요하다는 증거가 아니다**(3중에는 GPR40/120이 포함되므로 Li의 이중 KO 결과만으로 설명된다). 반대로 Li의 CD36 음성 결과는 **선호 학습·미주 반응 지표**에 한정되며, Grove가 본 **aBLA 도파민**이나 [[garrido-2026-lipid-sensing-and-brain-hormone|Garrido 2026]]의 **호르몬 분비** 지표에서 CD36가 불요라는 말은 아니다.
- **미주 결과도 모순이 아니다**: Li는 **양측** 절단으로 경로의 **필요성**을, Grove는 **편측** 절단으로 **비대칭의 기원**을 물었다. 두 결과는 "영양소 신호는 미주를 통해 올라오며, 좌우 비대칭은 말초가 아니라 상위에서 생긴다"로 합쳐 읽는 것이 맞다.
- 미해결로 남는 질문: **CD36 단독 결손에서 aBLA 도파민이 정상인가**(Li식 유전 조작 + Grove식 지표). 위키 안에서 아직 자료 없음.

## 임상 함의
- **GPR120 작용제**: 항염·인슐린 감수성·GLP-1 분비 → 대사질환 표적.
- **GPR40 작용제**: 인슐린 분비 증강(당뇨) — 일부 간독성으로 개발 난항.
- 지방 감지 수용체 조절로 지방 선호·섭취 조절 가능성.

## 관련 페이지
- [[concept-cd36]] — 병렬 지방 수용체(비-GPCR); 부위별 분업.
- [[concept-fat-taste]] — taste bud 지방 감지 hub.
- [[li-2022-gut-brain-circuits-for-fat-preference]] — 장 gut-brain 지방 선호엔 GPR40/GPR120 필수.
- [[martin-2011-the-lipid-sensor-candidates-cd36]] — taste bud GPR120(안정) vs CD36(가변).
- [[laugerette-2005-cd36-involvement-in-orosensory-detection]] — 구강 지방 감지 원전.
- [[moulle-2013-fatty-acid-transporter-cd36-mediates]] — hypothalamus FA 수용체.
- [[concept-glp-1]] — GPR120이 GLP-1 분비 매개.
- [[concept-cck]] — LCFA가 FFAR1/4·CD36로 CCK 분비 자극.
- [[concept-enteroendocrine-cells]] — 장 지방 감지 세포.
- [[concept-incretin-effect]] — 지방 감지 ↔ incretin.
- [[proposal-oral-fat-taste-pleasure-desire]] — 구강 vs 장 지방 수용체 분리 연구.
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[garrido-2026-lipid-sensing-and-brain-hormone]] — GPR40/GPR120의 **basolateral** 국재·GPR119(apical+basolateral) 추가, 지질 감지 → CCK(~5–10분)·GLP-1·PYY·GIP(~15분)·GDF15(1–6 h) 시간차 분비 종합 (Nat Rev Endocrinol 2026).
- [[tellez-2013-flavor-independent-maintenance-extinction-and-reinstatement]] — **이 수용체들이 올라앉는 행동 축의 1차 근거**: 구강을 완전히 우회한 intragastric 지방 자가투여만으로 중독 유사 지표가 성립하고, PR break point가 **위 주입 > 같은 emulsion의 구강 전달**이었다. 즉 장 지질 감지의 강화 효력이 구강 쪽보다 크다는 행동 증거. ⚠️ 이 논문은 수용체를 조작하지 않았고 "위장관 자극이 midbrain 도파민으로 가는 생리 경로는 미규명"으로 남겼다 — GPR40/GPR120은 그 상류 후보일 뿐이다(Biol Psychiatry 2013, de Araujo lab).
- [[dipatrizio-2011-endocannabinoid-signal-in-the-gut]] — **병렬 지질 신호 층위**: 같은 소장에서 FFAR/CD36와는 별개로 **구강 유래 미주 원심성 신호 → 공장 2-AG·anandamide 동원 → 국소 CB1**이 지방 섭취를 구동한다(십이지장 내 rimonabant ED50 ≈ 0.3 mg/kg). ⚠️ 두 축은 방향이 반대다 — FFAR는 **내강 지방 → 뇌(구심성)**, 이 논문은 **구강 → 뇌 → 장(원심성)**. 또 이 논문의 반응은 **sham feeding(후섭취 신호 제거)** 상태에서 일어나므로 FFAR 활성화를 전제하지 않는다.
- [[ge-2026-identification-of-or5v1-olfr110]] — 지방산 자체가 아니라 **산화 대사물(옥시리핀 12(S)-HEPE)**을 읽는 별도 수용체 계층(간 이소성 후각수용체 Or5v1/Olfr110) (Cell 2026).
- [[khorisantono-2026-the-human-hypothalamus-encodes]] — 인간에서는 지방산 수용체가 아니라 **구강 질감 추론**이 지방 판단을 이끌고, 그 오차를 시상하부가 담았다(흡수 전 신호).
