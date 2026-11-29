---
title: "에너지 절약을 위한 시상하부 경로: ARC^AgRP→MnPO^EP3R와 torpor (Douglass 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 bioRxiv (Lowell) A Hypothalamic Pathway for Energy Conservation.pdf"
authors: [Amelia M. Douglass, Nicole Lynch, Matias Andina, Oscar D. Ramirez-Plascencia, Hakan Kucukdereli, David Melville, Luis H. A. Costa, Yuelin Yang, Chenxi Qiu, Sathyajit S. Bandaru, Alexander S. Banks, Sinisa Hrvatin, Clifford B. Saper, Bradford B. Lowell, Natalia L.S. Machado]
year: 2026
journal: "bioRxiv 2026.10.06.756421 (posted 2026-10-11), doi:10.64898/2026.10.06.756421 — BIDMC/Harvard Medical School, 교신 Natalia L.S. Machado. preprint(미심사)."
---

> [!takeaway] 연구 방향 관점의 핵심
> 굶주림 신호(AgRP)가 섭식만이 아니라 **에너지 지출(EE) 자체를 끄는 출력**을 갖는다는 회로 증거 — ARC^AgRP→MnPO^EP3R 경로가 fasting-induced torpor(저체온·서맥·BAT 열생성 억제)를 **필요·충분**하게 만든다. 사용자 NMPU 틀에서 Need(에너지 결핍)가 Motivation(먹기)뿐 아니라 **대사 소비 억제**로도 분기함을 보여, 체중감량 치료([[concept-glp-1|GLP-1]]·DTx)에서 흔히 문제되는 **적응적 EE 감소(metabolic adaptation)의 회로 후보**를 제공한다. 표적 후보: POA^Npy1r interneuron(활성화 시 torpor 완전 차단 = EE 감소 방지).

# 에너지 절약을 위한 시상하부 경로: ARC^AgRP→MnPO^EP3R와 torpor (Douglass 2026)

## 한 줄 요약
공복으로 활성화된 ARC의 AgRP 뉴런이 median preoptic nucleus(MnPO)로 **NPY와 GABA를 함께 방출**해 POA의 Npy1r⁺ 억제성 interneuron을 끄고, 그 결과 탈억제된 MnPO^EP3R "torpor 뉴런"이 체온·심박·에너지 지출·BAT 열생성을 떨어뜨린다 — 이 경로를 억제하면 fasting-induced torpor가 **완전히 사라진다**. (bioRxiv 2026, Lowell·Saper·Machado lab)

## 핵심 내용

### 배경·문제
- **torpor**: 먹이가 부족하고 환경이 추울 때 포유류가 쓰는 생존 전략 — 저체온·부동·대사율 급감. 생쥐는 22 °C에서 밤샘 절식하면 다음 light phase 시작 무렵 torpor(보통 체온 Tb < 33 °C가 1시간 이상)에 든다. 사람도 칼로리 제한 시 체온 저하·추위 못 견딤·기초대사율 감소를 보인다.
- 저자들의 선행 연구: MnPO에서 **prostaglandin E2 수용체 EP3(Ptger3)를 발현하는 glutamatergic 뉴런**(MnPO^EP3R)을 없애면 절식성 torpor가 생기지 않고, 활성화하면 Tb·EE·심박이 정상의 20–30% 수준으로 떨어진다. 이 뉴런은 `Slc17a6`·`Adcyap1`·`Qrfp`·`Esr1`을 함께 발현.
- 미해결 문제: MnPO^EP3R 뉴런이 **에너지 상태 정보를 어디서 받는가**. ARC가 torpor에 필요하다는 보고는 있었으나(비특이적 ablation) 세포 정체와 회로는 불명.
- 가설: 공복으로 활성화되는 [[concept-npy-agrp-neurons|ARC^AgRP 뉴런]]이 MnPO^EP3R 뉴런을 조절해 에너지 절약을 구동한다.

### 모델·방법
- 마우스 `Agrp-IRES-Cre`, `Npy1r-Cre`, `Npy2r-Cre`, `NPY-hrGFP`; 교배주 `Agrp-IRES-cre;Vgat^fl/fl`(AgRP에서 GABA 방출 차단), `Agrp-IRES-cre;NPY-KO`, 그리고 둘을 합친 삼중 유전자 마우스.
- fiber photometry(GCaMP6s — 세포체 및 MnPO 축삭 말단), 광유전 활성(ChR2·ChrimsonR)·억제(eOPN3), 시냅스 전달 차단(TeLC), CTb 역행추적 + Fos, monosynaptic tracing + ISH, Allen Brain Institute **공간전사체 데이터 재분석**([[concept-spatial-transcriptomics]]), indirect calorimetry(EE)·심박·적외선 BAT 영상.
- 새 도구: `Ptger3` 프로모터로 Cre를 발현하는 **AAV-cre_Ptger3** — 형질전환 마우스 없이 MnPO^EP3R 뉴런을 화학유전 활성(hM3Dq) 또는 caspase로 제거.

### 결과 1 — AgRP 뉴런은 torpor에 필요하다
- photometry: 절식 중 ARC^AgRP 활성과 Tb는 **역상관**. torpor 동안 칼슘 신호 증가.
- ARC^AgRP에 **TeLC**(파상풍독소 유래, 시냅스 전달 차단)를 넣은 암컷은 긴 torpor bout에 잘 들어가지 못함. 평균 bout 길이 **217 ± 45분(대조) → 49 ± 27분**, 총 torpor 시간도 감소. 자유 급식 시 최저 Tb는 대조와 차이 없음 → 절식 특이적 결손. 체중 차이와 무관했고, Cre 없는 C57BL/6에 AAV-DIO-TeLC를 넣은 대조에서는 표현형 없음.

### 결과 2 — ARC^AgRP→MnPO 경로가 torpor 중 켜진다
- CTb 역행추적 + Fos: torpor 중 **ARC^NPY 뉴런의 약 85%**가 Fos⁺, 그중 **MnPO 투사(CTb⁺) 뉴런의 약 70%**가 활성.
- MnPO 축삭 말단 photometry: torpor 진입부터 Tb 최저점까지 GCaMP 신호가 **점진적으로 증가**하고, 각성(inter-bout) 구간에는 감소.
- 다만 세포체 신호는 torpor 진입 시점에는 뚜렷하지 않아, 말단 신호와 **불일치**. 저자들은 AgRP 하위집단(Campbell et al.)이 서로 다르게 반응해 세포체 평균이 가려졌을 가능성을 제시.

### 결과 3 — 경로 활성화는 torpor의 생리를 재현, 억제는 torpor를 없앤다
- ChR2로 ARC^AgRP→MnPO 말단을 4시간(ZT3–ZT7) 자극: Tb가 자유 급식 시 **최대 2.8 °C**, 같은 동물 절식 시 **3.1 °C** 하강(paired t, p<0.0001, n=5). **심박 감소**, **EE 감소**, 적외선 영상에서 **BAT 열생성 억제**. 꼬리 온도는 불변 → 열 발산(혈관확장)이 아니라 **열 생성 차단**이 기전.
- 같은 자극이 일부 개체에서 **섭식도 증가**시켜, 자유 급식 조건에서 저체온이 약하고 지연되는 데 prandial 체온 상승이 기여할 수 있음.
- eOPN3로 ZT12–ZT6(18시간) 동안 MnPO 말단을 억제하면서 절식시키면 **fasting-induced torpor가 완전히 차단**됨(운동량은 불변). 주입 실패·광섬유 오위치 동물은 정상 torpor.

### 결과 4 — 신호물질: NPY와 GABA의 공동 방출
- GABA만 차단(`Agrp-IRES-cre;Vgat^fl/fl`): 절식 시 torpor **정상 발생**, 광자극 시 Tb도 강하게 하강 → GABA 단독은 필수 아님.
- NPY만 결손(`Agrp-IRES-cre;NPY-KO`): 4마리 중 2마리가 torpor 기준(Tb<33 °C 1시간)을 못 채움 — 부분 결손. MnPO에 **NPY 4 µg 직접 주입**하면 약 3시간 지속되는 저체온 유발(쥐에서의 선행 보고와 일치 → 종간 보존).
- **둘 다 차단한 삼중 마우스**(`Agrp-cre;NPY-KO;Vgat^fl/fl`): 48시간 절식에도 **한 번도 torpor에 들지 않음**(Tb는 ~0.5 °C만 감소). 광자극도 Tb를 ~0.6 °C만 낮춤(정상 ~3 °C). mCherry 대조는 자극에도 Tb 변화 없음 → 레이저 발열 아님. 결론: **NPY + GABA 공동 방출이 필요**(AgRP 펩타이드 등은 미미한 기여).

### 결과 5 — 하류: MnPO^EP3R 뉴런과 POA^Npy1r interneuron
- ChrimsonR로 ARC^AgRP→MnPO를 2시간 자극하면서 MnPO^EP3R 뉴런을 photometry로 보면 **칼슘 신호 증가 + Tb 하강**.
- AAV-cre_Ptger3 + DIO-caspase로 MnPO^EP3R 뉴런을 제거하면 경로 자극의 저체온이 **약화**(정상 ~2.3 °C → ablation ~1.5 °C).
- AgRP 뉴런은 억제성 전달물질만 쓰므로 MnPO^EP3R을 **탈억제(disinhibition)**로 켠다는 모델. 실제로 monosynaptic tracing + ISH 결과 **Npy1r⁺ POA 뉴런이 MnPO^EP3R에 직접 투사**하는 반면, **ARC^AgRP는 MnPO^EP3R에 직접 투사하지 않음**. 공간전사체 재분석에서도 `Npy1r`·`Npy2r`는 여러 POA 집단(대부분 억제성)에 있고 `Ptger3` 뉴런에는 없음.
- POA^Npy1r 뉴런을 ChR2로 18시간 활성화: 자유 급식에서는 Tb가 약 1 °C **상승**, 절식에서는 **torpor를 완전히 차단**. POA^Npy2r 활성화는 일부에서 torpor를 막았으나 초반 Tb 하강도 동반(집단이 더 이질적).
- 이 결과는 AgRP→PVH^CRH에서 알려진 **탈억제 기전**(GABA성 말단 억제 → CRH 뉴런 활성, HPA축 가동)과 구조가 같다.

### 해석·한계
- 제안 회로: **공복 → ARC^AgRP ↑ → (NPY/Y1R + GABA) POA^Npy1r interneuron 억제 → MnPO^EP3R 탈억제 → BAT 열생성 차단·서맥·EE 감소 = torpor.**
- 한계: **preprint(미심사)**. ① 세포체 vs 말단 칼슘 신호 불일치(AgRP 하위집단 가설 미검증), ② POA^Npy1r 뉴런의 **억제**(필요성) 실험은 없음 — 활성화로 차단된다는 충분성만 제시, ③ circadian 입력 등 추가 회로 가능성, ④ 성별이 실험마다 다름(TeLC는 암컷, ChR2는 수컷), ⑤ 작은 n(예: 광자극 n=5, NPY-KO n=4).
- 번역 함의: 저자들은 몸 크기 차이(표면적/질량비, BAT 양)로 사람은 같은 회로라도 **경도 저체온**만 보일 것이라 예측하며, 심한 칼로리 제한 환자의 저체온 보고와 부합한다고 주장(추론 수준).

## 관련 페이지
- [[concept-npy-agrp-neurons]] — AgRP/NPY 뉴런 hub. 본 논문은 AgRP의 출력 목록에 **에너지 지출 억제·체온 하강(torpor)**을 추가하고, 그 매개가 **NPY+GABA 공동 방출**임을 유전학으로 보임.
- [[concept-arcuate-nucleus]] — ARC가 섭식뿐 아니라 **열생성·대사 적응의 상류 노드**임을 보강.
- [[concept-medial-preoptic-area]] — preoptic 체온조절 중추. 본 논문은 MnPO 안의 **EP3R⁺ glutamatergic "torpor 뉴런"**과 그 앞단 Npy1r⁺ 억제성 interneuron 층을 더한다.
- [[bacharach-2026-a-hypothalamic-circuit-links-hunger]] — 같은 **NPY→Y1R 억제** 모티프가 PVH에서는 음식-dopamine 게이팅으로 쓰임. 두 논문을 합치면 AgRP가 **같은 신호(NPY/Y1R)를 표적 핵에 따라 다른 출력**(보상 증폭 vs 열생성 차단)으로 분기시킨다는 그림.
- [[concept-paraventricular-nucleus]] — 본 논문이 모델의 근거로 인용하는 **AgRP→PVH^CRH 탈억제** 기전의 무대. 같은 disinhibition 논리를 MnPO에 적용.
- [[concept-ghrelin]] — 공복 호르몬 ghrelin이 저체온·torpor를 촉진하고 ghrelin 결손 마우스가 torpor 장애를 보인다는 배경(본 논문 서론).
- [[johansen-2025-brain-control-of-energy]] — 항비만 약물 관점의 에너지 항상성 총론. 본 논문은 그 중 **EE 억제 쪽 회로**의 구체적 배선을 제공(체중감량 중 metabolic adaptation의 후보 기전).
- [[concept-need-motivation-pleasure-utility]] — NMPU에서 Need(에너지 결핍) 신호가 Motivation(섭식)뿐 아니라 **대사 소비 억제**로도 갈라짐을 보여주는 사례.
- [[concept-spatial-transcriptomics]] — POA 뉴런 class 분류(`Npy1r`·`Npy2r` vs `Ptger3`)에 Allen 공간전사체 데이터를 재분석해 쓴 부분.
- [[person-lowell-bradford]] — 공동 저자(Bradford B. Lowell). AgRP 회로 유전학 계보의 연장선.
