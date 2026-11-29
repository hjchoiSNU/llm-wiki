---
title: "Fatty Acid Transporter CD36 Mediates Hypothalamic Effect of Fatty Acids on Food Intake in Rats"
type: paper
created: 2026-07-02
updated: 2026-11-30
source: raw/Moulle2013.pdf
authors: [Valentine S. Moullé, Christelle Le Foll, Erwann Philippe, Nadim Kassis, Claude Rouch, Nicolas Marsollier, Linh-Chi Bui, Christophe Guissard, Julien Dairou, Anne Lorsignol, Luc Pénicaud, Barry E. Levin, Céline Cruciani-Guglielmacci, Christophe Magnan]
year: 2013
---

> [!takeaway] 연구 방향 관점의 핵심
> **혀의 지방 센서 [[concept-cd36|CD36]]가 뇌 안(hypothalamus)에서도 지방산 감지기로 작동** — 같은 분자, 다른 장기. 식후 상승하는 TG-지단백이 뇌로 오면 국소 LPL이 유리지방산을 만들고, **VMH의 CD36가 이를 감지해 식이를 억제**. VMN CD36 knockdown 또는 acyl-CoA 합성 억제가 이 억제를 차단하나, β-산화 억제는 무효. 사용자 관점: **지방 감지가 구강([[concept-fat-taste|taste bud]])–장([[li-2022-gut-brain-circuits-for-fat-preference|미주]])–뇌([[concept-ventromedial-hypothalamus|VMH]]) 3층**에서 CD36를 공유; 식후 지방 satiety의 중추 노드이자 비만 시 지방감지 오작동의 표적.
> ⚠️ 정정(2026-11-30, 원문 재확인): "구강–장–뇌 3층이 CD36를 공유"에서 **장(gut) 층은 근거가 맞지 않다**. 여기 링크된 [[li-2022-gut-brain-circuits-for-fat-preference|Li 2022]]는 장–미주 지방 선호에 **GPR40/GPR120이 필수이고 CD36은 불필요**함을 CRISPR 결손으로 보였다. 실험으로 뒷받침되는 CD36 공유는 구강([[laugerette-2005-cd36-involvement-in-orosensory-detection|Laugerette 2005]])과 시상하부 VMN(본 논문) 두 층이다.

# Fatty Acid Transporter CD36 Mediates Hypothalamic FA Effect on Food Intake (Moullé 2013)

## 한 줄 요약
경동맥으로 짧게 주입한 heparinized triglyceride 에멀전(ILH)이 rat 식이를 **VMN [[concept-cd36|CD36]]·acyl-CoA 합성 의존적으로 억제**(β-산화는 불필요) — hypothalamus 지방산 감지의 in vivo CD36 역할 규명. *PLoS ONE* 8(9):e74021 (Magnan·Levin lab).

## 핵심 내용

### Background
- hypothalamus 등엔 **지방산 감지 뉴런**이 있어 혈중 지방산 변동을 감지해 식이·간 포도당 생산을 조절(Oomura 1975 이래). Le Foll 2009: VMH 뉴런 FA 감지의 **≥50%가 CD36 매개**, 세포내 대사(acyl-CoA)는 ~20%.
- 역설: 혈중 지방산은 **금식 시 상승·식후 하강** → "지방산=포만신호"는 반직관적. 해법: 식후 상승하는 **TG-지단백**을 **국소 LPL**이 가수분해해 뇌 내 지방산을 국소 공급한다는 가설.

### Method
- rat 경동맥(뇌 방향) 카테터 → 5h 금식 후 10분 주입: Intralipid ±heparin(IL/ILH) vs saline/heparin(SH). 이후 5h 식이 측정.
- 개입: ① VMN에 **anti-CD36 shRNA** vs scramble, ② **etomoxir**(CPT1 억제=β-산화 차단), ③ **triacsin C**(acyl-CoA synthase 억제). VMH microdialysis·c-fos·GC-MS.

### Result
1. **ILH만 식이 억제**: heparin 없는 IL은 무효, **ILH는 1h −91%·5h −70%**(Wistar; Sprague-Dawley에서는 5h만 유의하게 재현). 혈중 TG·FA는 불변 → **forebrain 국소 FA**가 작용. 혈당도 동반 하강.
   > ⚠️ 정정(2026-11-30, 원문 재확인): Sprague-Dawley에서 **1h 억제는 P=0.06으로 유의하지 않았고**, 5h만 −55%(P<0.05)로 유의했다(Fig 1E–F). "재현"은 5h 결과에 한정된다.
2. **국소 FA 미세변화**: microdialysis·GC-MS에서 VMH FA 총량은 큰 변화 없음(astrocyte 흡수 추정) — 소량 신호분자로 작용 가설. c-fos는 ARC·PVN·VMN에서 ~60%↑(cortex 불변), NPY/AgRP·POMC/CART mRNA는 불변.
3. **CD36·acyl-CoA 의존, β-산화 비의존**: VMN CD36 shRNA(발현 ~35%↓) 또는 triacsin C가 ILH 식이억제를 **차단**. etomoxir는 5h 억제를 못 막음(1h만 일시 반전) → **β-산화 불필요**. CD36가 transporter보다는 **수용체**로 기능한다는 해석 강화.
   > ⚠️ 정정·보충(2026-11-30, 원문 재확인): (a) Fig 5에서 ILH 대비 유의한 반전 표시가 붙은 것은 **5h 시점뿐**(CD36 shRNA P<0.05, triacsin C P<0.01, etomoxir는 ILH 대비 표시 없음). 1h 시점에는 세 개입 모두 ILH 대비 유의 표시가 없으므로, 본문이 말하는 "etomoxir의 1h 일시적 반전"은 통계로 뒷받침된 결과가 아니라 관찰에 가깝다. (b) shRNA 효과는 VMN 조직이 아니라 **hypothalamus 전체 mRNA**로 측정했다(scramble 1.38 → shRNA 0.90, P<0.05, n≥5; cortex 불변). 감소율이 본문 안에서 34%·35%·~36%로 엇갈려 적혀 있다. (c) "CD36가 transporter가 아니라 receptor"라는 해석은 본 논문 데이터가 아니라 **Le Foll 2009 in vitro 비교(CD36 ≥50% vs acyl-CoA synthase <20%)에서의 추론**이다.

### 원문 재확인 보충 — 방법·수치 (2026-11-30)

**동물**: 2개월령 수컷 **Wistar·Sprague-Dawley rat**(225–250 g, Charles River), 개별 사육, 22±1°C, 명기 7am–7pm. 표준식의 지방은 **총 에너지의 4.6%**(단백 19.4%, 탄수화물 59.5%).

**주입 프로토콜**: isoflurane(1.5%)+xylazine(10 mg/kg) 마취 하에 **좌측 경동맥에 뇌 방향 카테터** 삽입. 회복 기간이 Methods에는 10일, 초록에는 1주로 적혀 있어 서로 어긋남. 5h 절식 후 10분 주입하고 이후 5h 섭식 측정. **하루 1회씩 3일 반복**: 1–2일째는 saline(20 µl/min), 3일째에 IL/ILH 또는 S/SH를 **20 µl/min × 10분**(= Intralipid 20% 총 200 µl) 주입. Intralipid 지방산 조성은 포화 16%, 단일불포화 23%, 다중불포화 61%. heparin은 LPL에 의한 TG 가수분해를 촉진하려고 넣었다. etomoxir(CPT1 억제) 150 µM, triacsin C(acyl-CoA synthase 억제) 80 µM을 ILH 또는 SH와 함께 주입. 통계: GraphPad Prism, unpaired t-test 또는 one-way repeated measures ANOVA + Bonferroni, P<0.05.

**Fig 1 — 섭식(g/kg 체중, n≥6)**: Wistar에서 IL 단독은 1h·5h 모두 무효(S와 차이 없음). **ILH는 SH 대비 1h ~8.1 → ~0.7(−91%, P<0.01), 5h ~17.5 → ~5.2(−70%, P<0.01)**. Sprague-Dawley는 1h P=0.06, 5h −55%(P<0.05). **24h에는 차이 소실**(data not shown). 혈장 FA는 SH 403.4±47.3 vs ILH 404.5±53.5 µM, TG는 0.8±0.3 vs 0.7±0.2 mg/ml로 불변. 혈당은 **108±3.5 vs 92.8±3.2 mg/dl(P<0.01)**.

**Fig 2 — VMH microdialysis (Sprague-Dawley, n=7/군)**: 절식 중과 주입 후 5h 동안 30분 간격 수집, 3% fatty-acid-free BSA를 포함한 인공뇌척수액 1.0 µl/min 관류. ILH와 SH 사이에 **차이 없음**(repeated measures ANOVA). 그림 범례의 별표는 SH/ILH 간 차이가 아니라 **basal 대비** 차이다.

**Table 1 — GC-MS 전체 시상하부 지방산 조성(%)**: SH vs ILH에서 유의차는 **vaccenic acid(18:1 ω7) 6.75±0.15 → 6.16±0.20(P<0.05, ILH에서 감소)** 하나뿐. palmitic 30.53→30.60, oleic 22.01→22.11, 포화 60.2→60.6%, MUFA 28.8→28.3%, PUFA 11.0→11.2% 등 나머지는 모두 불변. cortex도 불변. 즉 **FA 공급 증가를 직접 보여준 측정치는 없으며**, 저자는 "주입량이 적고 수집 간격이 길어 astrocyte가 흡수했을 것"이라고 해석한다 — 즉 핵심 전제인 '국소 FA 증가'는 **추론**이다.

**Fig 3 — c-fos(주입 1h 후, n≥6)**: pixel²당 양성핵 수가 **ARC 9.4 → 15.0(P<0.001), PVN 12.3 → 19.8(P<0.01), VMN 4.5 → 7.0(P<0.001)**, **cortex는 7.2 → 7.2로 불변**(비지질감수 대조). 영역당 6–12절편을 양측 계수. VMH의 NPY·AgRP·POMC·CART mRNA는 5h 후 차이 없음(data not shown).

**Fig 4 — 유전자 발현**: 시상하부에서 CD36·FATP1·GPR119·GPR120 **네 수송체/수용체가 모두 검출**되며 발현 수준도 비슷(mRNA/HKG 약 0.5–1.1; rpL19 정규화). shRNA(서열 TTGTACCTATACTGTGGCTAAATGAGAC, pGFP-V-RS 벡터, jetPEI 1.5 µg/측)를 **VMN 양측에 0.15 µl/min × 20분** 주입(좌표: bregma 기준 AP −2.4 mm, ML ±0.6 mm, 두개 표면에서 −9.6 mm), 경동맥 카테터 삽입 10일 전 시행.

**Fig 5 — 개입별 섭식(n≥4)**: scramble에서는 ILH가 1h(P<0.01)·5h(P<0.001) 모두 억제했으나 **CD36 shRNA에서는 5h 섭식이 ILH에서도 ~15 g/kg로 회복**(SH+shRNA 대비 P<0.05). triacsin C 공주입 시 ILH의 5h 억제가 소실(P<0.01). etomoxir 공주입에서는 **5h 억제가 유지**(SH+etomoxir 대비 P<0.01).


### Claim
- **hypothalamus CD36 = in vivo 지방산 감지의 주 effector**, 식후 TG-지단백→LPL→국소 FA→VMH CD36 경로로 식이를 억제.
- 중추 지방 감지 회로의 표적 후보(CD36) 제시. Obici 2002(oleic acid ICV→식이·간 포도당↓)의 in vivo 분자 확장.

## 방법·해석 유의
- 효과는 5h 일시적(24h엔 소실) — 소량 주입.
- CD36가 astrocyte·뉴런 양쪽에서 작동 가능(astrocyte ketone body 생성→뉴런 FA 감지 조절).
- **저자 주장 vs 데이터 (2026-11-30 원문 재확인)**:
  - 제안된 경로 "식후 TG-지단백 → 뇌 LPL 가수분해 → 국소 FA↑ → VMH CD36"에서 **LPL 단계와 FA 증가 단계는 모두 미측정**이다. heparin의 효과를 LPL 활성화로 해석했을 뿐 뇌 LPL은 억제하거나 측정하지 않았고, microdialysis·GC-MS는 FA 증가를 보여주지 못했다(오히려 vaccenic acid 감소).
  - 경동맥 주입은 전뇌 전체로 가므로 **VMH 특이성의 근거는 shRNA 실험 하나뿐**이며, 그 녹다운 확인조차 시상하부 전체 수준에서 이뤄졌다. c-fos는 ARC·PVN에서도 증가한다.
  - 10분 주입은 생리적 식후 동역학과 다르다(저자도 식후 TG는 식사 40–50분 뒤부터 오른다고 적음). 또한 섭식 억제가 **−91%에 달할 만큼 크고 5h에 그친다**는 점은 생리적 포만보다 급성 약리 자극에 가까울 가능성을 남긴다. 불쾌감·활동 저하 같은 비특이 효과는 대조하지 않았다.
  - etomoxir 결과에 대해 저자 스스로 **"VMH FA 산화를 직접 측정하지 않아 실제로 억제됐는지 알 수 없다"**고 적는다. 따라서 "β-산화 불필요"는 음성 결과의 해석 한계를 안고 있다. 이 1h 결과는 CPT1 억제가 섭식을 줄인다는 Obici 2003과도 어긋나며, 저자는 방법 차이로만 설명한다.
  - 각 군 n이 4–7로 작고, Fig 5의 여섯 패널은 서로 다른 실험 세트다.

## 관련 페이지
- [[concept-cd36]] — 본 논문이 규명한 hypothalamus 지방산 감지 역할(구강·장과 공유하는 분자).
- [[concept-ventromedial-hypothalamus]] — 본 논문의 무대(VMH FA 감지 뉴런).
- [[laugerette-2005-cd36-involvement-in-orosensory-detection]] — 같은 CD36의 구강 지방 감지.
- [[martin-2011-the-lipid-sensor-candidates-cd36]] — taste bud CD36 조절.
- [[li-2022-gut-brain-circuits-for-fat-preference]] — 장 지방 감지(미주). ⚠️ 장에서는 GPR40/GPR120이 필수이고 **CD36은 불필요** — 본 논문의 중추 CD36 역할과 대비되는 지점.
- [[concept-free-fatty-acid-receptors]] — 병렬 지방 수용체(GPR40/120도 hypothalamus 발현).
- [[concept-arcuate-nucleus]] · [[concept-npy-agrp-neurons]] — 인접 감지 뉴런.
- [[concept-microbiota-gut-brain-axis]] — 지방 과잉·중추 대사 맥락.
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
