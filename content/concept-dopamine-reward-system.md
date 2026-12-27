---
title: Dopamine reward system (VTA·NAc·RPE)
type: concept
created: 2026-04-30
updated: 2026-11-30
aliases: [VTA, NAc, nucleus accumbens, ventral tegmental area, mesolimbic dopamine, RPE, reward prediction error]
---

> [!takeaway] 연구 방향 관점의 핵심
> 도파민 회로 (VTA → NAc 등)는 [[kim-2024-unified-theoretical-framework-underlying-regulation|Need-Motivation-Pleasure-Utility framework]]에서 **Motivation과 Pleasure 둘 다** 매개 (혹은 그 이상). 30년 지배적이었던 **Reward Prediction Error (RPE) 가설**이 [[adam-2026-dopamine-takes-hit-how-neuroscience|2026년 현재 도전 중]] — 도파민이 reward 외 movement·threat·novelty·action prediction까지 인코딩한다는 새 데이터. 비만의 5 maladaptive types (특히 cue·addiction·habit) 회로의 핵심.

# Dopamine reward system

## 핵심 회로

### Mesolimbic pathway
- **VTA** (ventral tegmental area, midbrain) → **NAc** (nucleus accumbens, ventral striatum)
- 보상 가치·동기 인코딩, 약물 중독 회로의 핵심.

### Nigrostriatal pathway
- Substantia nigra pars compacta (SNc) → dorsal striatum
- Motivated intake에 필수 — DA-deficient mouse는 aphagia (Zhou & Palmiter 1995; Palmiter 2008).
- Dorsolateral striatum가 habit 학습 (Yin & Knowlton 2006).

### 추가 표적
- VTA → mPFC, amygdala, hippocampus
- 보상 회로 + 인지·감정·기억 통합

## RPE 가설 (classic, 1997-)

**Schultz, Dayan, Montague 1997 Science**:
- Unexpected reward → DA spike
- Cue → reward 학습 후 → DA spike가 cue로 transfer
- Expected reward → no signal
- Missing reward → downward dip

이후 **TDRL** (Temporal Difference RL)로 확장 — 시간 격차 학습.

## 도전 ([[adam-2026-dopamine-takes-hit-how-neuroscience|Adam 2026 Nature Feature]])

### 비-보상 변수 인코딩
- **Engelhard 2019 Nature**: maze position·speed.
- **Brown 2026 Nature**: goal proximity (movement).
- **Roeser 2023 Nature**: 다중 reward 우선순위 (state-dependent retuning).

### 비-보상 자극
- Foot shock에 DA 분비 (**Kutlu 2021**, Calipari).
- Threat, novelty, aversion 인코딩 (Menegas 2018, Kutlu 2022).
- **Greenstreet 2025 Nature**: action prediction → 반복 행동·중독 설명 가능.

### ANCCR 모델 (**Namboodiri**, UCSF)
- **Jeong 2022 Science**: RPE 역방향 — 보상이 도파민 burst 일으켜 거꾸로 cue 검색.
- 흡연 cue로 인한 relapse를 RPE보다 잘 설명.
- 논쟁 진행 중 (Seville Dopamine Society Session 31, 2026 May).
- (2026-10-03, 원전 보강) [[jeong-2022-mesolimbic-dopamine-release-conveys-causal|원전]] 기준 정밀화: 회고적 탐색은 **eligibility trace(기억)** 가 수행하고, NAcc 도파민은 "그 사건이 원인을 학습해야 할 **meaningful causal target**인가(ANCCR 값)"를 신호한다. 흡연 cue relapse 예시는 원전이 아닌 Adam 기사 해설이며, 원전의 가장 가까운 근거는 **행동 소거 후에도 cue 도파민이 양성으로 남는 결과**(Test 6). 개념 hub [[concept-anccr]].

### Calipari의 입장
- 도파민은 단일 기능 아님 — 신경계 학습 효율 modulator.
- "I think it plays a role in whatever you're studying."

### 학습률 가설 (Dudman, Janelia) — 2026-11-01 추가
- 도파민 = 갱신식의 **학습률 α**(곱셈·부호 없음)이지 RPE δ(덧셈·부호 있음)가 아니라는 가설. 원전 [[coddington-2023-mesolimbic-dopamine-adapts-the-rate|Coddington 2023]](ACTR): Pavlovian 정책 학습, 보정 폐루프 VTA DA 자극이 학습률 예측대로 역설적 결과를 냄, 비보정 큰 자극은 오류처럼 작동.
- [[grima-2026-a-global-dopaminergic-learning-rate|Grima 2026]]: 6선택지 foraging에서 NAcC 보상 DA = 지수 감쇠하는 전역 학습률, 보정 VTA DA 자극이 모델 예측대로 학습을 양방향으로 바꿨다.
- [[gong-2026-reward-magnitude-determines-reinforcement-learning|Gong 2026]]: 같은 총량을 큰 보상으로 나누면 학습 ≥10배↑. 소비 중 DA 지속(1 s 자극)이 학습률과 관여를 함께 올린다.
- 개념 hub: [[concept-dopamine-learning-rate]].

### 진화적 보존 — Drosophila evidence
- **[[huang-2024-dopamine-mediated-interactions-between-short|Huang 2024 Nature]]**: 무척추 voltage-imaging으로 PPL1-DAN의 **bi-directional**·heterogeneous valence coding 입증. Anti-Hebbian plasticity, STM↔LTM gating, paradoxical extinction enhancement (10분 후 extinction이 LTM 강화 → habit 끊기 어려움의 회로 단서). 포유류 basal ganglia로의 일반화 시사.

## 음식·비만 맥락

### Reinforcement learning
- Post-ingestive nutrient → VTA DA → NAc → cue-nutrient 학습 (McDougle 2024 Cell Metab).
- Fat·sugar 별도 vagal 경로 → DA → reinforcement (Han 2018 Cell, Tan 2020 Nature).
- Fat-sugar 조합은 supra-additive (DiFeliceantonio 2018) — UPF의 위험성.

### 비만에서의 변화
- D2R 발현 ↓ (Johnson & Kenny 2010 Nat Neurosci) — anhedonia·강박 식이.
- 인간 fMRI: 비만에서 striatum 식 cue 반응 ↓ (paradoxical).
- **Tellez 2013 Science**: 고지방 식이 → 장 lipid messenger → 도파민 결핍.

### 5 maladaptive eating types
- **Cue-evoked**: cue → DA ↑, OFC·ventral striatum hyperactive.
- **Habit-context**: dorsolateral striatum 우세 (goal → habit 전이).
- **Food addiction**: VTA → NAc DA, OFC, amygdala. D2R ↓, opioid 변화.
- **[[concept-emotional-eating|Emotional eating]]**: 감정 cue → DA·amygdala·insula.
- **Restrained eating**: NAc·OFC reward 민감 ↑, 동시에 [[concept-prefrontal-cortex-feeding|dlPFC]] 제어 ↑.

## DA 자원별 sub-system (Knight 랩, 2022–2025) ★

[[grove-2022-dopamine-subsystems-track-internal|Grove 2022 Nature]]가 단일 RPE 가설에 결정적 도전. DA가 자원·표적·timescale별 분리된 sub-system:

| Sub-system | 자원 | Source | DA target | 신호 timescale |
|---|---|---|---|---|
| Water | Osmolarity | LH GABAergic → VTA | DS | Slow ramp post-absorptive |
| Sugar/fat | Caloric | Vagal → nodose → hindbrain → VTA-DA-CCK | DS, **left aBLA** | Slow ramp post-oral |
| Cue/effort | Predictive | Cortical → VTA-DA classical | NAc | Phasic |

[[grove-2025-lateralized-pathway-associating-nutrients|Grove 2025 bioRxiv]] ★ — flavor-nutrient learning은 NAc DA가 아닌 **left anterior basolateral amygdala** ([[concept-basolateral-amygdala]]) DA 매개. **Left lateralized in mouse + human PET/fMRI**. VTA-DA-**CCK+** subset이 source.

[[weber-2025-interoceptive-origin-reinforcement-learning|Weber 2025 Trends Cogn Sci]] — RL framework에 통합:
- **Primary reward** ([[concept-primary-reward-signals]]) = post-oral interoceptive (DS).
- **Proxy reward** = oral taste/flavor (VS).
- **Secondary reward** = cue (VS phasic shift).
- State-driven (water) vs Event-driven (sugar/fat) 구분.
- VS = hedonic/anticipation, **DS = action/primary reinforcement**.

→ "RPE의 어떤 측면을 도파민이 인코딩하는가" 논쟁이 **"어떤 도파민 채널을 보고 있느냐"** 의 문제로 재편.

## LH–VTA–NAc 회로

[[concept-lateral-hypothalamus|LH]] GABAergic → VTA GABAergic 억제 → DA disinhibition → NAc DA ↑ → palatable food 섭취 (Nieh 2015·2016).

[[cheon-2025-lateral-hypothalamus-and-eating-cell|Cheon 2025]]에서 핵심 호메오·헤도닉 통합 회로로 정리.

★ **역방향 VTADA → LH** ([[hoang-2026-methamphetamine-potentiates-the-use-of|Hoang 2026 Neuron]]): LH-투사 VTA 뉴런 ~64% 도파민성, D1/D2로 LH 국소 시냅스 조절. 이 입력이 cue–**특정 결과** 학습·의사결정(PIT)에 필요·충분. LH 도파민은 cue-onset RPE가 아니라 **보상 근접 ramp**(보상 근접 cue 편향) — NAcC의 "일반 흥분 성분"(Taira 2024) 신호와 질적으로 다른 채널. 메스암페타민이 LH-VTA를 **양방향 강화**(LH→VTA ICSS↑ + VTA→LH↑)해 cue의 결과-특이적 통제력↑.

## 임상

- **Bupropion-naltrexone**: NAc opioid 표적, 일부 emotional·addiction eating에 효과.
- **GLP-1RA**: hedonic eating 억제 (Zhu 2025 Science) — DA 회로 저하 매개.
- **Setmelanotide** (MC4R agonist): downstream pathway 자극.
- **Electroceuticals** (tDCS·rTMS·TIS): dlPFC top-down 제어 강화 ([[lee-2025-hijacked-brain-modern-obesity-cue]]).

## 관련 페이지
- [[concept-liking-wanting]] — 도파민은 ‘갈망(wanting)’을 매개하되 ‘좋아함(liking)’에는 불필요; 보상 이중 해리 hub.
- [[concept-incentive-sensitization]] — 중limbic system 도파민 감작이 ‘갈망’을 ‘좋아함’과 무관하게 폭주시키는 중독·과식 기전.
- [[concept-hedonic-hotspot]] — 도파민 ‘갈망’ 회로와 대조되는 오피오이드 ‘좋아함’ 증폭 부위.
- [[guillaumin-2023-disentangling-the-role-of-nac]] — NAc D1/D2 세포의 좋아함–갈망 분리(세포 수준).
- [[warlow-2021-incentive-motivation-wanting-roles]] — central amygdala가 중limbic system(VTA·NAc)를 동원해 ‘갈망’을 표적에 집중.
- [[onimus-2026-dopamine-ensembles-regulating-appetite]] — 이 hub를 'reward 너머 에너지항상성'으로 확장한 통합 리뷰(DA ensembles, TEM 2026).
- [[adam-2026-dopamine-takes-hit-how-neuroscience]] — RPE 도전 종합.
- [[jeong-2022-mesolimbic-dopamine-release-conveys-causal]] · [[concept-anccr]] — **ANCCR 원전**: NAcc 도파민 방출이 TDRL RPE가 아닌 회고적 인과 연합(meaningful causal target)을 전달; 무예측 sucrose 반복 시 보상 반응↑·직전 IRI와 양의 상관·소거 후 cue 반응 잔존 등 11개 검증 (Science 2022).
- [[kim-2024-unified-theoretical-framework-underlying-regulation]] — Motivation·Pleasure 분리.
- [[concept-need-motivation-pleasure-utility]] — DA의 multi-component 역할.
- [[concept-lateral-hypothalamus]] — LH→VTA 회로.
- [[concept-arcuate-nucleus]] — ARC AgRP가 NAc·VTA 영향.
- [[lee-2025-hijacked-brain-modern-obesity-cue]] — 5 maladaptive types.
- [[de-lartigue-2026-critical-role-gut-brain-signalling]] — gut-DA reinforcement.
- [[johansen-2025-brain-control-of-energy]] — 비만 striatal DA blunting·HFD NAc 가소성·gut→reward를 항비만 약물 맥락에서 (Cell 2025).
- [[stuber-2025-the-neurobiology-of-overeating]] — 약물중독 시냅스 가소성 모델을 과식에 매핑; NAc D2R↓·VTA glutamate potentiation (Neuron 2025).
- [[godschall-2026-a-brain-reward-circuit-inhibited]] — GLP1RA가 CeA^Glp1r→VTA 경유 NAc 도파민 방출을 억제 → hedonic feeding brake (Nature 2026).
- [[concept-central-amygdala-glp1r]] — VTA DA를 억제하는 GLP-1R GABAergic 상류 노드 개념 hub.
- [[huang-2024-dopamine-mediated-interactions-between-short]] — fly MB voltage-imaging, STM↔LTM gating, paradoxical extinction.
- [[grove-2022-dopamine-subsystems-track-internal]] — DA 자원별 sub-system (water).
- [[hoang-2026-methamphetamine-potentiates-the-use-of]] — VTADA→LH(역방향) outcome-specific 학습 신호(비-RPE ramp); 메스암페타민 LH-VTA 양방향 강화 (Neuron 2026).
- [[person-sharpe-melissa]] — 도파민=결과-특이적·model-based 학습 신호 진영의 인물 hub.
- [[grove-2025-lateralized-pathway-associating-nutrients]] — flavor-nutrient는 left aBLA DA 매개.
- [[weber-2025-interoceptive-origin-reinforcement-learning]] — primary/proxy/secondary RL framework.
- [[hjort-2026-prefrontal-to-ventral-tegmental-area]] — mPFC↔VTA DA가 contingency degradation을 meta-RPE(RPE의 rolling-gain)로 표상·구동 (Nature 2026).
- ★ [[gordon-2026-lateral-hypothalamic-control-of-the]] · [[concept-striatal-dopamine-gradient]] — **"단일 보상 broadcast" 가정에 대한 공간적 반례**. 소비 중 striatum 도파민은 전후축을 따라 기능이 갈리고(전방=가치·이력 / 후방=감각운동 / TS=평행 채널), **후→전 파동**으로 전개되며, **한 아구역의 방출이 다른 아구역을 끌어올리지 않는다**(초 단위에서 striato-nigro-striatal spiral 불성립). 상류는 [[concept-lateral-hypothalamus|LHA]] GABA/Glut 비로, 그 균형이 이 지형을 **인과적으로 설정**한다. 행동적으로 도파민은 소비의 **개시(bout 수)** 를 강화하고 지속은 강화하지 않는다 (Neuron 2026, Stuber lab).
- [[knight-liberles-2025-interoception]] — interoception × reward frontier.
- [[concept-interoception]] — primary reward의 토대 개념.
- [[concept-primary-reward-signals]] — post-oral interoceptive primary.
- [[concept-basolateral-amygdala]] — flavor-nutrient 학습 hub.
- [[concept-flavor-nutrient-conditioning]] — primary reward 행동 paradigm.
- [[jia-2026-novelty-exploration-activated-ensemble-in]] — LH novelty ensemble의 VTA 투사가 CPP/CPA(보상·혐오) 매개; [[concept-lh-gabaergic-neurons|LH^GABA]]→VTA는 혐오, LH^Glu→VTA는 진통 (Nat Commun 2026).
- [[liu-2026-granular-motivational-interaction-and]] — VTA^DA가 feeding initiation(approach)·hedonic maintenance phase 매개; LH^GABA→VTA 탈억제 (Neuron 2026).
- [[bae-2019-glucagon-like-peptide-1-receptor]] — 비만 T2DM의 OFC·reward 영역 food cue 과반응을 인체 fMRI로 확인 (DMJ 2019, 본 lab).
- [[lee-2017-glp-1-based-combination-therapy]] — [[concept-glp-1|GLP-1]]+naltrexone(opioid antagonist)이 reward계 작용으로 식이 시너지↓; 병용요법 editorial (JOMES 2017, 본 lab).
- [[kim-2025-mechanisms-of-glucagon-like-peptide]] — 뇌 GLP-1R brain-wide 리뷰; mesolimbic 보상계 GLP-1R 작용을 부위별로 정리 (APEM 2025, 본 lab).
- [[wilbrecht-2024-experimental-biology-can-inform]] — 발달기 식품 불안정이 VTA→NAc DA(AMPA:NMDA↓·striatum DA 분비↓)를 장기 재프로그램 (J Exp Biol 2024).
- [[concept-food-insecurity]] — 환경적 먹이 불확실성이 reward 회로를 reshape하는 상류.
- [[concept-food-addiction]] — 초가공식품이 mesolimbic 보상을 약물 유사 활성한다는 가설.
- [[tomiyama-2019-stress-and-obesity]] — cortisol/CRF가 NAc/dorsal striatum를 민감화해 palatable food wanting↑.
- [[thanarajah-2019-food-intake-recruits-orosensory]] — 인체 PET; 식이 시 즉시 orosensory DA vs 지연 post-ingestive DA를 분리, wanting과의 상관 (Cell Metab 2019).
- [[onimus-2026-the-gut-brain-vagal-axis-governs]] — SDV(미주절단)이 mesolimbic VTA→NAc DA를 약화(DS는 보존); 미주 tone이 음식·약물 보상 DA를 gating (Sci Adv 2026).
- [[neuser-2020-vagus-nerve-stimulation-boosts]] — taVNS가 reward 추동(invigoration)↑(food 특이적); 미주→NTS→도파민 tone 가설(인간) (Nat Commun 2020).
- [[concept-nucleus-accumbens]] — mesolimbic DA의 핵심 표적 핵; 인간 침습 biomarker 발생지 개념 hub.
- [[person-halpern-casey]] — 인간 NAc/OFC reward 회로를 침습 전기생리로 직접 측정·자극.
- [[shivacharan-2022-pilot-study-of-responsive-nucleus]] — 인간 NAc 저주파 biomarker로 LOC eating closed-loop 차단 (Nat Med 2022).
- [[nho-2026-human-orbitofrontal-neural-activity-is]] — OFC–NAc reward 루프의 강박(OCD) biomarker (Cell 2026).
- [[berridge-2023-separating-desire-from-prediction-of]] — 도파민='원함'(incentive salience) 분자이며 예측·'좋아함'과 분리됨; TD/예측 RL 도파민론에 대한 반론 (TiCS 2023).
- [[pascoli-2026-conditioned-accumbal-dopamine-transients]] — **cue-유발 NAc 도파민=주관적 가치**(객관적 보상 크기 아님); 약한 인공보상 선호가 compulsion 예측 (Nat Neurosci 2026, Lüscher lab).
- [[person-luscher-christian]] — 중독 회로·시냅스 가소성·oDASS·compulsion 인물 hub.
- [[wang-2026-ventral-pallidal-gabaergic-neurons]] · [[concept-ventral-pallidum]] — VP^GABA→VTA 탈억제→DA↑가 hedonic 섭식 구동 (bioRxiv 2026, Kravitz).
- [[chen-2026-striatal-control-of-amygdalar]] — D1/D2 MSN이 BLA의 **콜린성(ACh)** modulator를 양방향 통제(도파민과 대비) (Nat Neurosci 2026).
- [[overview-appetite-energy-homeostasis]] — 큰 그림.
- [[ravichandran-2026-spatiomolecular-mapping-reveals-anatomical]] — mesolimbic 표적 NAc의 D1/D2 MSN·도파민 gradient.
- [[dong-2026-reward-prediction-is-encoded-by]] — orexin의 reward prediction 부호화(도파민 PE와 비교).
- [[concept-orexin-neurons]] — orexin→VTA/mesolimbic dopamine 연결.
- [[murray-2014-hormonal-and-neural-mechanisms]] — leptin·ghrelin·insulin이 VTA→NAc 보상계 조율(food reward 종합).
- [[hankir-2015-distinctive-striatal-dopamine-signaling-after]] — 다이어트 vs 위우회술의 중limbic system/substantia nigrastriatum 도파민 재설정.
- [[tellez-2016-separate-circuitries-encode-hedonic-nutritional]] — striatum 도파민의 미각(VS)/영양(DS) 별개 부호화.
- [[meye-2014-feelings-about-food-the]] — VTA 도파민이 팔라터블·스트레스·큐 섭식을 통합.
- [[derman-2018-junk-food-enhances-conditioned-food-cup]] — junk-food가 cue-triggered incentive motivation 증폭.
- [[yang-2026-a-sync-state-in-the]] — VTA DA 아집단의 0.8 Hz "sync state"가 RPE로 환원되지 않는 interoceptive 영양 학습(credit assignment)을 매개 (Neuron 2026).
- [[fleming-2026-metabolism-and-the-mind]] — 중추 인슐린이 striatum 도파민·보상학습을 조율; 혈당 조절 악화→보상학습률↑(인간).
- [[concept-effort-based-decision-making]] · [[mehrhof-2026-computational-phenotyping-of-effort]] — VTA→striatum 도파민의 effort/vigor 동기; T2D에서 effort 편향↓.
- [[concept-metabolic-interoception]] — 대사신호가 도파민 보상계를 재조정하는 상위 프레임.
- [[gruzdeva-2026-hunger-neurons-track-available-food]] — **부호 대비**: 원거리 보상으로 접근할수록 도파민 ramp는 상승, AgRP ramp는 하강. 해소되는 hunger와 다가오는 보상이 거울상 신호를 이룸 (bioRxiv 2026).
- [[piette-2026-striatal-endocannabinoids-drive-one-shot]] — **presynaptic D2R이 DLS eCB-LTP에 필수** → 도파민이 보상 신호를 넘어 **가소성 규칙 자체를 gating**; D2R 결손 시 단일시행 학습 실패 (Nat Neurosci 2026). 개념 [[concept-one-shot-learning]].
- [[kim-2026-early-life-stress-alters-h3k4me1]] — 초기 역경이 **VTA 도파민 뉴런의 크로마틴을 priming**해 성체 스트레스 시에만 흥분성·I_h·행동 취약성을 증폭(기저는 정상); SETD7/H3K4me1 양방향 인과 (Neuron 2026). 개념 [[concept-epigenetic-priming]].
- [[jamieson-2026-neural-circuits-for-mammalian-parental]] — MPOA→VTA→NAc가 **새끼 자극에 incentive salience**를 부여; 산후 쥐에서 새끼 강화가가 코카인을 넘을 수 있음. 도파민 보상계의 비-섭식 자연 보상 사례 (NRN 2026).
- [[ochan-2026-dopamine-drives-persistent-remodelling-of]] — 도파민의 **제3의 작용 양식**: 수용체 신호가 아닌 **히스톤 공유결합 변형(H3 dopaminylation)**이 dorsal hippocampus 전사·모성 행동 적응을 인과 매개; 인간 subiculum에서 parity 의존 보존 (Nature 2026, Maze lab).
- [[zhang-2026-inherited-input-and-local-transformations]] — 도파민 표적인 dSPN/iSPN에서 **경로 대립 가치·보상근접 ramping이 글루탐산 입력에 없음** → striatum 국소 변환의 산물이며 도파민 의존 가소성이 유력 후보 (bioRxiv 2026).
- [[concept-h3-dopaminylation]] — 도파민 작용의 **제3의 층**: 수용체를 거치지 않고 TG2가 히스톤 H3Q5에 도파민을 공유결합, 주–개월 시간척도의 전사 상태를 만든다.
- [[gazit-shimoni-2025-changes-in-neurotensin-signalling-drive]] — 비만의 **도파민 저하에 대한 상류 원인**: 만성 HFD가 lateral NAc→VTA 뉴런의 *Nts* 발현·NTS 방출을 낮춰 NTSR1 매개 도파민 뉴런 흥분이 실패. 수용체는 온전한 **presynaptic 병변**이며, NTS 과발현으로 hedonic feeding·체중·활동성이 함께 정상화 (Nature 2025, Lammel lab). 개념 [[concept-hedonic-devaluation]] · 인물 [[person-lammel-stephan]].
- [[luscher-2021-consolidating-the-circuit-model-for]] — 중독성 약물의 **약리적 공통분모=NAc 도파민 상승**과 그 결과: 자연 보상의 도파민은 예측되면 감쇠하지만 약물 도파민은 **지속** → 반복되는 **비정상 RPE 교사신호**가 cue·행동을 과대평가. VTA disinhibition motif(GABA 뉴런 억제→DA 활성)가 오피오이드 강화의 회로 문법 (Annu Rev Neurosci 2021). 개념 [[concept-drug-evoked-synaptic-plasticity]] · [[concept-compulsion]].
- [[concept-lateral-habenula]] — 도파민을 **끄는** 상류 축(MRN→LHb→RMTg→VTA); negative RPE를 도파민 dip이 담당하지 않을 가능성의 유력 후보.
- [[cunningham-2026-early-life-experiences-the-neural]] — 초기역경이 중limbic system(VTA·NAc·PFC)를 재편하는 후성유전 경로 종합. NAc **Drd2⁺ MSN 특이 H3K79me2·DOT1L/KDM2B**가 취약성을 양방향으로 좌우(Dot1l 넉다운·약리 억제가 취약성을 되돌리고, 과발현이 재현). PFC→VTA 투사 과흥분성이 노출 직후 나타나 중limbic system 취약성을 prime (NRN 2026, Maze lab).
- [[person-maze-ian]] — 도파민의 **후성유전 작용 축**(개월 시간척도)을 연 그룹.
- [[mingote-2019-dopamine-glutamate-neuron-projections-to]] — 도파민 채널을 source·target이 아닌 **전달물질 정체**로 가르는 축. VGLUT2⁺ DA 뉴런의 빠른 시냅스 신호는 **CNQX-민감 글루타메이트**이고 표적은 NAc medial shell 한정 → '도파민이 무엇을 부호화하는가' 논쟁에 **일하는 물질이 도파민이 아닐 수 있다**는 항을 추가. 개념 [[concept-neurotransmitter-cotransmission]].
- [[holton-2026-the-adaptive-value-of-stubborn]] · [[concept-goal-commitment]] — 도파민 바깥의 동기 원천: 선택된 목표 자체가 만드는 **내재 보상(bonus)**·주의 필터·감시-임계값 알고리즘(인간 행동·계산 리뷰, 회로 자료 거의 없음).
- [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons]] — **"예측 입력을 끊으면 오차가 커진다"는 RPE 논리를 행동으로 검증**: LH^GABA의 VTA 말단만 광억제하면 cue 학습이 **촉진**되고 레이저를 끈 뒤에도 유지된다(Curr Biol 2017). 저자들은 OFC(추론된 가치, Takahashi 2009)·ventral striatum(state 지속시간, Takahashi 2016)와 더불어 LH^GABA(기대 보상)가 VTA에 **질적으로 다른** 연합 정보를 준다고 보아 "도파민 입력은 분산·혼합되어 구분 불가"(Tian 2016) 주장에 반대한다. ⚠️ 도파민은 측정하지 않았고, "LH GABA→VTA GABA 억제→DA 탈억제" 통념과는 DA 부호 예측이 반대다(병기).
- [[leinninger-2009-leptin-acts-via-leptin]] — ⚠️ **"NAc DA↑ = 섭식·wanting↑" 프레임에 대한 고전적 반례**(Cell Metab 2009, Myers lab). *Lep^ob/ob*의 LHA에 250 pg leptin을 주면 동측 **VTA *Th* mRNA ~2.5배·NAc 도파민 함량 ~40%↑**(p<0.05)인데 **섭식·체중 증가는 억제**된다. 저자들의 해소 시도는 두 갈래다 — ① 측정한 것은 **DA 생산 용량·조직 함량(tonic)** 이고 **방출(phasic)** 은 다르게 조절될 수 있다, ② mesolimbic DA는 섭식만이 아니라 여러 행동의 incentive를 부호화하므로 leptin이 성분별로 다르게 작용할 수 있다(코카인·암페타민도 NAc DA↑·섭식↓). **intra-VTA leptin은 *Th*를 바꾸지 못했다**(Fig 6G) → 이 축의 중계는 **LHA LepRb(GABA, VTA 투사)**. [[gordon-2026-lateral-hypothalamic-control-of-the|Gordon 2026]]의 초 단위 DA 지형과는 **시간척도가 다른 층위**로 병기.
- [[leinninger-2011-leptin-action-via-neurotensin]] — ⚠️ **"leptin → mesolimbic DA" 서술의 종말점 수정**(Cell Metab 2011, Myers lab). 생리적 Nts-LepRbKO에서 **VTA *Th* mRNA·NAc DA 함량은 모두 불변**(대조 n=12, KO n=15)이고, 바뀌는 것은 **NAc shell의 유발 DA 방출 동역학**(carbon fiber amperometry: peak 진폭↓, t₁ᐟ₂↑ → DAT 기능 저하 추정)과 **AMPH 유발 운동 반응의 둔화**뿐이다. 즉 [[leinninger-2009-leptin-acts-via-leptin|Leinninger 2009]]의 "leptin → *Th* ~2.5배·DA 함량 ~40%↑"는 **ob/ob(만성 leptin 결핍)에 한정**되며 저자들 스스로 보상 반응일 수 있다고 물러선다. "DA 저장량"과 "DA 수송·방출 kinetics"를 분리해 병기할 것.
- [[nieh-2016-inhibitory-input-from-the]] — LH–VTA–NAc 절의 1차 원전. GABA성 LH→VTA가 VTA GABA를 억제해 DA를 disinhibition(NAc DA↑), glutamate성은 DA↓·회피 (Neuron 2016, Tye lab).
- [[sharpe-2021-past-experience-shapes-the]] — LH^GABA 광억제를 **TD(λ)+Mackintosh 주의 모델에서 "cue에 쌓이는 연합 가중치 업데이트의 70% 차단"(η=0.3)**으로 모형화해, cue 학습 감소와 **맥락으로의 학습 이전**을 동시에 설명했다(Nat Neurosci 2021). RPE 틀 안에서 "무엇에 학습을 배분하는가"가 **값 계산과 별개의 조절 축**임을 보이는 사례. 같은 lab의 [[sharpe-2017-lateral-hypothalamic-gabaergic-neurons|Sharpe 2017]](LH^GABA→VTA 기대값 relay)와 짝을 이룬다.

- [[siemian-2021-lateral-hypothalamic-lepr-neurons]] — LH^LepR→VTA를 RPE·기대보상 틀의 교사 신호로 둔 인과 증거: 경로 억제(ArchT)가 Pavlovian 변별 학습을 강화하고 활성(ChR2)이 지운다(extinction까지 지속). VTA 비도파민 뉴런 경유의 간접 scaling 해석(Sharpe 2017 relay를 마우스 LepR subset에서 재현).
- [[concept-habit]] — DLS 습관 학습(Yin & Knowlton)을 섭식 맥락에서 확장한 hub — dorsal 도파민의 다음 섭취 예측, dorsalization 시간척도 단서.
- [[rangel-2008-a-framework-for-studying-the]] — 예측 오차 학습을 **습관 가치계의 학습 규칙**(model-free: Q-learning·SARSA·actor–critic)으로 배치한 틀. 2008년의 열린 문제(음의 예측 오차의 부호화, 보상 크기 범위에 따른 발화 조정, fictive learning)와 "Pavlovian·목표지향계의 갱신 알고리즘은 미상"이라는 단서를 기록 (Nat Rev Neurosci 2008, 공저자 Montague).
- [[zhu-2025-hedonic-eating-is-controlled-by]] — ★ 소비 국면(1–60초) 도파민이라는 **네 번째 시간척도**. 현재 임상 항목의 "GLP-1RA: hedonic eating 억제 (Zhu 2025 Science)" 한 줄은 **억제가 일시적이고 수일 내 회복된다**는 원문 결과로 보완 필요.
- [[schultz-2016-dopamine-reward-prediction-error-signalling]] — "RPE 가설 (classic)"의 2016년 정밀화: phasic 반응 = 비선택적 감지(현저성) 성분 → 주관적 가치·경제학적 효용 주성분, 혐오 활성은 물리적 충격 탓이라는 재해석 (Nat Rev Neurosci 2016).
- [[chen-2021-neuromodulation-a-model-for-dopamine]] — "Foot shock에 DA 분비 (Kutlu 2021)" 항목의 세부(2차): NAc core 방출이 sucrose에선 RPE형, footshock은 학습 뒤에도 남고 cue로 안 옮겨 가며, 크기는 valence 무관 강도 추적 → 지각된 현저성(KCS) 모형 (Curr Biol Dispatch 2021).
- [[concept-reward-prediction-error]] — "도파민 상승을 무엇으로 읽나" 판별 hub: RPE(효용 예측 오류·두 성분) vs 현저성(6가지 뜻) vs ANCCR vs 유인 현저성 vs 가치·활력, 조건별 판별표·측정 수준 체크리스트.
- [[kang-2011-dopamine-system-and-antipsychotic-drugs]] — 도파민 = 쾌감이 아니라 salience: volume transmission·tonic/phasic·D2H 모델, 보상 누락 반응을 salience 에러·참신성으로 재해석한 국문 종설(JKNA 2011).
- [[zhao-2026-serotonin-neurons-in-the-dorsal]] — 5-HT^DRN→VTA 글루타메이트성 단일시냅스 입력; 이 축을 켜면 임신기 기호식 추구가 줄어 도파민 보상축의 세로토닌 상류 brake를 제공 (Nat Neurosci 2026).
- [[overview-dopamine-roles-by-striatal-region]] — Striatal subregion별 도파민 역할 지도(그림 + 표 2개): ventral=가치·학습·동기, dorsal=행동·습관·영양, TS(tail)=위협 채널.
- [[concept-dopamine-learning-rate]] · [[grima-2026-a-global-dopaminergic-learning-rate]] · [[gong-2026-reward-magnitude-determines-reinforcement-learning]] — 학습률 가설(Dudman, Janelia). 위 "도전" 절에 추가.
- [[touponse-2026-cholinergic-modulation-of-dopamine-release]] — 체세포 발화와 말단 방출의 해리를 **노력 맥락**에서 보인 사례: VTA 세포체 칼슘은 낮은 FR에서 포화하지만 NAc 방출은 계속 오르고, 그 추가분은 국소 ACh–nAChR가 만든다(Nature 2026).
- [[ahmadlou-2025-a-subcortical-switchboard-for-perseverative|Ahmadlou 2025]] — **explore–exploit의 비도파민 subcortical 축**: median raphe nucleus의 세 세포타입이 고집·탐색·포기를 조절하며, LHb·LHA 축삭 조작이 **MRN 발화는 바꾸되 VTA는 바꾸지 않음**을 Neuropixels로 통제했다. 도파민 중심 explore–exploit 서술에 병기할 대안 축 (Nature 2025).
- [[khorisantono-2026-the-human-hypothalamus-encodes]] — prediction error 개념이 **항상성 핵(시상하부)**에서 **영양소 특이** 형태로 관측된 인간 사례.
- [[concept-lean-mouse-test]] — DIO 연구에서 이 회로의 변화가 **mediator인지 bystander인지** 가르는 체크리스트. 보상 회로는 마른 쥐에서 이미 완비되어 있으므로 비만 모델에서의 발견은 비만 기전 발견이 아니다.
