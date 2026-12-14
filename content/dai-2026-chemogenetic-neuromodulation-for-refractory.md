---
title: "Chemogenetic Neuromodulation for Refractory Epilepsy (first-in-human)"
type: paper
created: 2026-12-14
updated: 2026-12-14
source: "raw/2026 NEJM Chemogenetic Neuromodulation for Refractory Epilepsy.pdf"
authors: [Yang Dai, Quanlei Liu, Yihe Wang, Tao Yu, Huaqiang Zhang, Danwei Weng, Yi Wang, Minmin Shi, Zhiming Li, Yongzhi Shan, Minmin Luo, Guoguang Zhao]
year: 2026
journal: "N Engl J Med 395(18):1867–1869 (Correspondence)"
doi: 10.1056/NEJMc2606815
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> **DREADD이 동물 실험 도구에서 인간 치료 플랫폼으로 넘어온 첫 보고다.** 약물난치성 내측측두엽간질(MTLE-HS) 성인 3명에게 **CaMKII 프로모터 하의 hM4D(Gi)를 AAV로 해마 내 직접 주입**하고, 2주 뒤부터 **저용량 경구 clozapine(12.5 mg q8h)** 으로 활성화했다. 12주 효능 평가기간에 **발작빈도 평균 92.6% 감소**(4.5→0.5 / 4.0→0 / 4.5→0.5회/월), 발작간 극파·FDG PET 대사 비대칭·중증도 척도가 모두 내려갔고, **이상반응은 전부 grade 1–2**였다.
> 사용자 lab(비만 electroceutical·[[concept-deep-brain-stimulation|DBS]]·[[concept-digital-therapeutics|DTx]] 라인)에 주는 함의는 **표적 질환이 아니라 _전달 공학_** 이다. ① **convection-enhanced delivery + 가돌리늄 공동주입 + 수술 중 MRI**로 **벡터 분포를 실시간으로 보면서** 주입했고, 계획 표적 대비 **피복률 95.0/108.1/97.9%** 를 달성했다 — 시상하부처럼 작은 표적에 **"어디까지 퍼졌는지 보면서" 넣는 문제**의 기성 해법이다. ② **세포형 특이성(CaMKII = 흥분성 뉴런)** 은 전기자극이 원리적으로 줄 수 없는 것이다. 비만 표적(LH·VMH·NAc)에서 "자극"이 아니라 **"어떤 세포를 끌지"** 를 고를 수 있게 된다 — 위키의 [[concept-lh-camkii-neurons|LH CaMKII 뉴런]] 자료와 바로 접속한다. ③ **외부 리간드로 켜고 끄는 가역성**: 환자 3이 clozapine을 **임의 중단하자 돌발발작 2회 → 재개 후 즉시 소실**. 이것은 부작용이 아니라 **인과의 증거이자 용량조절 가능한 치료라는 증명**이다.
> ⚠️ **n=3, 대조군 없음, 1차 종결점은 안전성, 12주 효능은 "예비"다.** 전원 남성, 단일 센터, 모든 환자가 기존 항발작약을 그대로 유지했다. **clozapine의 비특이적 항발작·진정 효과**를 배제할 설계가 아니며(저자는 혈중 평균 최고치 61.55 ng/mL로 저용량임을 제시), **위약·용량무작위 구간이 없다**. 저자 소속에 **벡터 개발사(GenAns Biotechnology)** 가 포함된다. 이 위키에서 효능 수치는 **proof-of-concept 이상으로 인용하지 않는다**.

# Chemogenetic Neuromodulation for Refractory Epilepsy (Dai 2026)

## 한 줄 요약
약물난치성 **해마경화 동반 내측측두엽간질(MTLE-HS)** 성인 남성 3명에게 **hM4D(Gi)를 CaMKII 프로모터로 흥분성 뉴런에 발현시키는 AAV 벡터(GA002)** 를 수술 중 MRI 유도 convection-enhanced delivery로 경화 해마에 주입하고 **저용량 경구 clozapine**으로 활성화한 **최초의 인간 화학유전학 치료 연구**(NEJM 2026;395:1867–9, Xuanwu Hospital·Capital Medical University 외, Correspondence 형식).

## 핵심 내용

### 원리
- **DREADD**(designer receptors exclusively activated by designer drugs, Armbruster 2007 · Urban & Roth 2015): 자연 리간드(아세틸콜린)에는 반응하지 않도록 변형한 **인간 M4 무스카린 수용체 = hM4D(Gi)**. 불활성 외인성 리간드로만 켜진다.
- 여기서는 **저용량 clozapine**이 hM4D(Gi)를 선택적으로 활성화 → **흥분성 뉴런의 막 과분극** → 간질파 억제.
- **세포형 특이성은 프로모터로 준다**: **CaMKII 프로모터**가 흥분성(글루탐산성) 뉴런에 발현을 한정한다.
- 전임상 근거: 비인간 영장류 피질 발작의 화학유전학적 억제(Miyakawa 2023, Nat Commun), 측두엽간질 마우스 모델의 장기 자발발작 억제(Desloovere 2019, Epilepsia).

### Method
- **환자**: 28–37세 남성 3명, 진단 후 10–25년 경과, **2종 이상 항발작약에 저항**, **간질 수술 기왕력 없음**. 수술 전 평가(발작 증상학, MRI, FDG PET, ictal–interictal continuum EEG 패턴 분석)로 **일측 경화 해마에 간질원성 영역을 일관되게 국소화**.
- **벡터·주입**: GA002, **2×10¹² vector genomes/mL**. 수술 당일 **수술 중 MRI 감시 하 convection-enhanced delivery**(Christine 2019의 파킨슨병 피각 AADC 유전자치료 프로토콜 계보).
  - **가돌리늄 조영제를 1:500 부피비로 공동주입**(최종 1 mmol/L) → **벡터 분포를 실시간 MRI로 가시화**.
  - 주입량은 수술 전 3D-MRI로 잰 경화 해마 용적에 따라 **개인화**. **해마 머리·몸통·꼬리를 겨냥한 3개 정위 궤적**.
  - 결과: 계획 용적 2.42 / 2.10 / 2.36 cm³ → 주입량 0.80 / 0.92 / 0.64 mL → **실제 분포 2.30 / 2.27 / 2.31 cm³ = 피복률 95.04% / 108.10% / 97.88%**. **평균 주입 119분, 뇌실·지주막하 역류 없음**.
- **활성화**: 수술 후 **2주 관찰** → 3–4주 **용량 탐색기**에 경구 clozapine **12.5 mg q8h** 시작 → 5–12주 **효능 평가기**에 유지. **기존 항발작약은 전원 그대로 유지**. 투여 2시간 후 **평균 최고 혈중 clozapine 61.55 ng/mL**.
- **종결점**: **1차 = 안전성**. 주요 2차 = 발작빈도, EEG 간질형 방전, PET 대사 변화 — **평가자 맹검**.

### Result
- **발작빈도**: 수술 전 2개월 기저 대비 **평균 92.6% 감소**. 월 발작 4.5→0.5(환자1), 4.0→0(환자2), 4.5→0.5(환자3).
- **중증도(Liverpool Seizure Severity Scale 2.0, 0–40)**: 13→2, 9→0, **13→9**(환자3은 개선폭이 작다).
- **발작간 극파(video-EEG, 시간당)**: 27→5, 124→69, 348→128 — 모두 감소하나 **절대치는 환자별로 10배 이상 차이**.
- **FDG PET 해마 대사 비대칭 지수**: 15.27%→2.14%, 28.62%→13.37%, 22.32%→6.26%.
- **삶의 질** 전반적 개선. **MoCA·MMSE에서 임상적으로 유의한 인지 저하 없음**.
- **장기 추적**(환자1 12개월, 환자2·3 8개월): 이익 지속. **환자 1·2는 발작 소실 유지.**
  - **환자 3: clozapine을 계획 없이 중단한 동안 돌발발작 2회 → 재개 후 즉시 발작 조절 회복, 이후 추가 발작 없음.**
- **안전성**: **모든 이상반응 grade 1–2**. 수술 후 영상·검사실·뇌척수액 소견에 임상적으로 유의한 이상 없음. **무증상 간효소 상승 1건이 중재 없이 소실**. **무과립구증·발작 악화·벡터 배출(shedding) 없음**. 장기 안전성 추적 진행 중.

### Claim
MRI 유도 해마 내 GA002 전달 + 저용량 경구 clozapine 활성화의 **예비 실현가능성과 안전성**을 확인했으며, 약물난치성 간질에서 화학유전학적 신경조절의 **초기 개념증명**이다. 더 큰 연구가 필요하다.

## ⚠️ 한계 — 이 수치를 인용하기 전에
- **n=3, 대조군 없음, 비무작위, 비맹검 치료**(평가자만 맹검). **1차 종결점은 안전성이고 효능은 2차·예비**다.
- **전원 남성, 단일 센터**. MTLE-HS라는 비교적 균질한 표현형에 한정.
- **clozapine 자체의 효과를 분리할 수 없다.** 저용량이지만 clozapine은 중추작용 약물이며, **위약 구간이나 벡터 미주입 대조가 없다**. 반대로 환자 3의 **중단–재발–재개–관해** 시퀀스는 리간드 의존성을 시사하는 가장 강한 개별 근거다(단 n=1 사건).
- **기존 항발작약을 전원 유지**했으므로 단독요법 효과는 알 수 없다.
- **추적이 짧다**(8–12개월). AAV 발현의 지속성·감쇠, 장기 면역반응, 세포형 특이성의 장기 유지는 미지.
- **이해관계**: 저자 소속에 **GenAns Biotechnology**(벡터 개발사)가 포함. 중국 뇌계획·NSFC 등 공적 연구비 지원. 상세 공개서식은 NEJM 온라인.
- **Correspondence 형식**이라 본문이 매우 짧고 **대부분의 방법·안전성 자료가 Supplementary Appendix(Fig. S1–S12, Table S1–S12)에 있다**. 이 위키에는 **보충자료가 없다** — 피복률·약동학·이상반응 세부를 더 봐야 하면 원문 부록을 받아야 한다.

## 사용자 연구 관점의 함의
1. **"자극"에서 "세포형 선택"으로** — 위키의 비만 신경조절 자료는 거의 전부 **전기자극**([[concept-deep-brain-stimulation|DBS]], [[concept-responsive-neurostimulation|RNS]], [[concept-vagus-nerve-stimulation|VNS]], [[concept-transcranial-electrical-stimulation|tDCS]], [[concept-temporal-interference-stimulation|tTIS]])이고, 이들의 공통 한계는 **표적 안의 세포형을 가리지 못한다**는 점이다. LH처럼 **GABA성·CaMKII성·orexin성이 섞여 반대 방향 행동을 내는 핵**([[concept-lateral-hypothalamus]], [[concept-lh-gabaergic-neurons]], [[concept-lh-camkii-neurons]])에서는 이 한계가 치명적이다. 화학유전학은 그 벽을 **프로모터로** 넘는다.
2. **전달 공학이 당장 이식 가능** — CED + 가돌리늄 공동주입 + 수술 중 MRI로 **분포를 보면서 넣고 피복률을 정량화**하는 절차는 표적이 무엇이든 동일하다. 시상하부 표적(LHA/VMH)의 용적은 해마보다 작아 **역류 없이 2 cm³ 수준을 채운 이 공정의 정밀도**가 그대로 요구된다.
3. **가역성 = 용량조절 가능한 치료** — 전극 DBS는 자극 파라미터로, 화학유전학은 **경구약 용량**으로 조절된다. 환자 3의 사례는 **중단하면 되돌아온다**는 뜻이기도 하다(지속 복약 필요). 비만처럼 **만성·재발성** 질환에서는 오히려 적합한 성질이다 — [[concept-weight-regain-defended-adiposity]] 참조.
4. **리간드 선택이 다음 병목** — clozapine은 무과립구증·진정 등 기성 부작용을 가진 약이다(본 연구에서는 미관찰). DREADD 분야가 DCZ 등 차세대 리간드로 옮겨가는 맥락에서, **리간드 안전성이 플랫폼 확장의 율속단계**가 된다.
5. **윤리·규제의 선례** — 비가역적 수술(절제술)이 대안인 간질에서 먼저 시도된 것은 **위험–이익 비**가 성립하기 때문이다. 비만에 같은 논리를 적용하려면 [[concept-hypothalamic-obesity|시상하부성 비만]]처럼 **다른 치료가 실패한 중증 표현형**이 첫 적응증이 될 것이다 — 위키의 PWS LHA DBS 시도([[franco-2018-assessment-of-safety-and]])와 같은 자리.

## 관련 페이지
- [[concept-chemogenetics-dreadd]] — 방법론 hub(원리·프로모터·리간드·한계)
- [[concept-deep-brain-stimulation]] — 비교 대상: 전기자극 기반 침습 신경조절
- [[concept-responsive-neurostimulation]] — 폐쇄루프 전기자극(간질에서 출발해 비만으로 넘어온 계보)
- [[concept-lh-camkii-neurons]] — 같은 CaMKII 프로모터로 겨냥되는 세포군
- [[concept-lateral-hypothalamus]] · [[concept-lh-gabaergic-neurons]] — 세포형 특이성이 꼭 필요한 표적
- [[concept-hypothalamic-obesity]] · [[franco-2018-assessment-of-safety-and]] — 침습 치료가 정당화되는 중증 표현형
- [[concept-vagus-nerve-stimulation]] · [[concept-temporal-interference-stimulation]] — 비침습 대안의 좌표
- [[luscher-2026-optogenetic-mimicry-of-drug-action]] — 광유전/화학유전 조작으로 행동을 인과적으로 규정하는 계보
