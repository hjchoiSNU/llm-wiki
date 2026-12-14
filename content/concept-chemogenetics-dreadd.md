---
title: "화학유전학 (Chemogenetics / DREADD)"
type: concept
created: 2026-12-14
updated: 2026-12-14
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> 이 위키의 섭식·보상 회로 논문 **수십 편이 DREADD로 인과를 주장한다**(AgRP·POMC·LH·NAc·DVC…). 그런데 그 도구 자체의 **해상도와 함정**을 정리한 페이지가 없었다. 이 페이지가 그 자리다. 핵심 세 가지: ① **특이성은 수용체가 아니라 _프로모터·Cre·주입부위_ 가 준다** — hM4D(Gi) 자체는 어떤 세포에 들어가든 작동한다. ② **시간해상도는 분–시간 단위**다(광유전학의 ms와 다름). 따라서 "이 뉴런이 행동을 _매개한다_"는 말할 수 있어도 "**이 순간의 발화가 그 행동을 만든다**"는 말할 수 없다 — [[concept-computational-ethology|행동 미세구조]]를 논할 때 특히 주의. ③ **리간드가 깨끗하지 않다** — CNO는 체내에서 **clozapine으로 역대사**되고, clozapine은 그 자체로 중추작용을 한다. 그래서 **DREADD 미발현 대조군에 같은 리간드를 투여하는 통제**가 없는 결과는 위키에서 한 단계 낮춰 읽는다.
> 2026년에 이 도구는 **인간 치료 플랫폼으로 넘어왔다**([[dai-2026-chemogenetic-neuromodulation-for-refractory|Dai 2026 NEJM]], 난치성 간질 3명). 사용자 lab 관점에서 중요한 것은 적응증이 아니라 **세포형 특이적 신경조절이 임상에서 가능해졌다**는 사실이다 — 전기자극([[concept-deep-brain-stimulation|DBS]])이 원리적으로 못 하는 일이고, LH처럼 상반된 세포군이 뒤섞인 표적에서는 결정적이다.

# 화학유전학 (Chemogenetics / DREADD)

## 한 줄 요약
자연 리간드에 반응하지 않도록 변형한 수용체를 특정 세포군에 발현시킨 뒤, **불활성 외인성 화합물**을 전신 투여해 그 세포군의 활동만 **분–시간 규모로 가역적으로** 올리거나 내리는 기법.

## 구성 요소
| 요소 | 내용 | 주의 |
|---|---|---|
| **수용체(DREADD)** | **hM4D(Gi)** = 억제(Gi/o → GIRK 활성화·막 과분극·말단 전달물질 방출 억제). **hM3D(Gq)** = 흥분(Gq → 탈분극·발화 증가). KORD(Gi, salvinorin B) 등 다중 조합용 변종. | hM4D은 **체세포 억제와 축삭말단 억제가 기전이 다르다**(말단 투여 실험 해석 시) |
| **발현 표적화** | 세포형 특이 **프로모터**(예: **CaMKII = 흥분성 뉴런**), **Cre 의존 AAV**(DIO/FLEX) + 계통 특이 Cre 라인, **역행 AAV·Retro-Cre**로 투사 특이성 | **특이성의 출처는 여기**다. 누출 발현(leak), Cre 라인의 비특이 발현, 주입 확산을 반드시 확인 |
| **리간드** | **CNO**(고전), **저용량 clozapine**(직접), **DCZ**(차세대, 저용량·고친화), salvinorin B(KORD) | **CNO는 체내에서 clozapine으로 역대사**된다 — 이것이 CNO 결과의 가장 흔한 교란원 |
| **전달** | AAV 정위 주입. 임상에서는 **convection-enhanced delivery + 조영제 공동주입 + 수술 중 MRI**로 분포 가시화 | [[dai-2026-chemogenetic-neuromodulation-for-refractory\|Dai 2026]]: 피복률 95–108%, 역류 없음 |

## 광유전학과의 분업
| | 화학유전학 | 광유전학 |
|---|---|---|
| 시간해상도 | **분–시간** | **밀리초** |
| 공간 범위 | 발현된 **전체** 세포군(전신 리간드) | 광섬유 조사 범위 |
| 침습도 | 리간드는 **경구·복강** — 자유행동에 테더 불필요 | 광섬유 이식·연결 필요 |
| 적합한 질문 | "이 세포군이 **필요/충분한가**" (상태 수준) | "**이 시점의** 발화가 무엇을 만드는가" (사건 수준) |
| 임상 전이 | **가능**(경구약으로 조절) | 경피 자극 등 제한적 시도 단계 |

위키 안의 대비 사례: [[luscher-2026-optogenetic-mimicry-of-drug-action|Lüscher 2026]]은 **광유전으로 "용량"을 버스트 수로 적분**하는 사건 수준 설계이고, [[dai-2026-chemogenetic-neuromodulation-for-refractory|Dai 2026]]은 **상태를 몇 주간 눌러 두는** 설계다. 같은 "인과 조작"이지만 답할 수 있는 질문이 다르다.

## 결과를 읽을 때의 체크리스트
1. **리간드 대조가 있는가** — DREADD **미발현** 동물에 **같은 리간드**를 주었는가. 없으면 clozapine/CNO의 비특이 효과를 배제 못 한다.
2. **발현 검증** — 조직학으로 발현 범위·세포형 특이성·주입 확산을 보였는가. Cre 라인의 비특이 발현은 흔하다.
3. **효과 방향의 해석** — hM4D은 "침묵"이 아니라 **흥분성 감소**다. 회로에 따라 **탈억제로 하류가 오히려 켜질 수 있다**(위키 내 LH→LPB 사례: 국소 GABA 중간뉴런 억제 → Vglut2⁺ 탈억제, [[sun-2026-two-parallel-lateral-hypothalamic-gabaergic]]).
4. **시간 규모의 오독** — 분–시간 조작으로 얻은 결과를 **초 단위 행동 미세구조**(lick bout, 접근 지연시간)의 인과로 옮기지 않는다.
5. **보상 효과(compensation)** — 수 시간 지속 조작은 항상성 보상을 부른다. 급성 광유전 결과와 어긋날 때 **둘 다 참일 수 있다**.
6. **"부호화 ≠ 인과"의 반대쪽 함정** — 화학유전 조작 결과가 photometry 부호화와 어긋나는 것은 흔하며, 위키에는 그 교과서 사례가 있다([[sun-2026-two-parallel-lateral-hypothalamic-gabaergic]]: 두 말단이 다섯 자극 전부에 반응하지만 인과 효과는 분리된다).

## 인간 적용 (2026–)
- **[[dai-2026-chemogenetic-neuromodulation-for-refractory|Dai 2026, NEJM]]** — 난치성 MTLE-HS 3명, **CaMKII-hM4D(Gi) AAV 해마 내 주입 + 저용량 경구 clozapine**. 12주 발작빈도 **−92.6%**, 이상반응 전부 grade 1–2. **n=3·대조군 없음·1차 종결점은 안전성.**
- 전임상 선례: 비인간 영장류 피질 발작 억제(Miyakawa 2023), 측두엽간질 마우스 장기 자발발작 억제(Desloovere 2019). **두 원전 모두 위키에 페이지 없음.**
- 계보: 파킨슨병 피각 AADC 유전자치료의 **MRI 유도 CED 프로토콜**(Christine 2019)을 그대로 이어받았다 — 즉 **전달 기술은 유전자치료에서, 스위치는 화학유전학에서** 왔다.

## 사용자 lab 관점의 전이 가능성
- **세포형 특이적 비만 신경조절**: LH·VMH·NAc는 상반된 기능의 세포군이 섞여 있어 전기자극의 효과가 뒤섞인다. 프로모터·Cre로 **한 축만 누르는** 치료가 원리적으로 가능해진다. [[concept-lh-camkii-neurons]] · [[concept-lh-gabaergic-neurons]] · [[concept-npy-agrp-neurons]] 참조.
- **가역성·적정(titration)**: 경구 리간드 용량으로 조절되고 중단하면 되돌아온다 — 만성·재발성 질환에 맞는 성질이자, **지속 복약 의존**이라는 제약.
- **첫 적응증의 조건**: 다른 치료가 실패한 중증 표현형에서만 위험–이익이 성립한다 → [[concept-hypothalamic-obesity|시상하부성 비만]], PWS([[franco-2018-assessment-of-safety-and]]) 같은 자리.
- **병목**: 리간드 안전성, AAV 발현 지속성·면역반응, 작은 시상하부 표적에서의 분포 제어.

## 관련 페이지
- [[dai-2026-chemogenetic-neuromodulation-for-refractory]] — 최초 인간 적용
- [[concept-deep-brain-stimulation]] · [[concept-responsive-neurostimulation]] · [[concept-vagus-nerve-stimulation]] — 전기자극 기반 대안
- [[concept-temporal-interference-stimulation]] · [[concept-transcranial-electrical-stimulation]] — 비침습 대안
- [[luscher-2026-optogenetic-mimicry-of-drug-action]] — 광유전 조작의 대비 사례
- [[sun-2026-two-parallel-lateral-hypothalamic-gabaergic]] — 탈억제·부호화≠인과의 교과서 사례
- [[concept-lh-camkii-neurons]] · [[concept-lh-gabaergic-neurons]] · [[concept-lateral-hypothalamus]] — 세포형 특이성이 필요한 표적
- [[concept-monosynaptic-rabies-tracing]] — 회로 표적화 방법론의 이웃
- [[concept-hypothalamic-obesity]] · [[franco-2018-assessment-of-safety-and]] — 침습 치료의 적응증 조건
- [[concept-computational-ethology]] — 시간해상도 불일치가 문제되는 자리
