---
title: "Non-invasive, high-precision, and independently controllable neuromodulation via optimized multiple temporal interference stimulation (Jo 2026)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2026 Science Advances. Non-invasive, high-precision, and independently controllable neuromodulation via optimized multiple temporal interference stimulation.pdf"
authors: [Kyunghyun Jo, Yeji Kim, Yeonzu Son, Joonhee Won, Woojin Jeon, Joonhyung Kwon, Hyung Jin Choi, Young-Gyun Park, Jong-Seok Kim, Seongjun Park]
year: 2026
journal: "Science Advances 12, eaej8897 (2026-11-18). CC BY 4.0"
ingested_by: claude-opus5
---

> [!takeaway] 연구 방향 관점의 핵심
> 기존 [[concept-temporal-interference-stimulation|TI]]의 세 가지 약점(초점이 넓음·전극을 옮겨야 조향됨·여러 표적을 동시에 따로 자극 못 함)을 **다전극 + FEA 최적화 + 서로 간섭하지 않는 carrier 주파수 쌍(3 kHz·5 kHz)**으로 푼 **omTIS**. 마우스 in vivo에서 표적 1 mm 옆까지 반응을 줄였고, 두 표적을 각각 2 Hz·3 Hz로 **서로 영향 없이 동시 조절**했다. 사용자 lab이 공저자([[person-choi-hyung-jin|최형진]])로 참여한 국내 연구이며, [[proposal-ttis-feeding-reward-circuits]]의 Aim 1(montage 최적화)에 바로 이어지는 기술 기반이다 — **NAc와 medial hypothalamus처럼 떨어진 섭식·보상 결절을 한 세션에서 독립 조절**한다는 구상을 물리적으로 뒷받침한다.

# Non-invasive, high-precision, and independently controllable neuromodulation via optimized multiple temporal interference stimulation

- **저널/연도**: Science Advances 12, eaej8897 (2026-11-18). CC BY 4.0.
- **소속**: KAIST(Brain and Cognitive Engineering · Bio and Brain Engineering · Materials Science) · 서울대학교(Medical Research Center, Interdisciplinary Program in Bioengineering, Department of Biomedical Science, School of Transdisciplinary Innovations, SNUH Transdisciplinary Medicine, Interdisciplinary Program in Neuroscience, SNU AI Institute) · 한양대학교(School of Electrical Engineering). 교신 Seongjun Park.

## 한 줄 요약
전극을 4개에서 16–32개로 늘리고 각 전극의 진폭·위상·주파수를 **finite element analysis(FEA) 기반 수치최적화**로 정하면, TI의 간섭 envelope을 훨씬 좁은 부피에 가두고(−3 dB 부피비 20.79% → 1.78%), 전극을 옮기지 않고 전자적으로 표적을 옮기며, **조화(harmonic) 관계가 아닌 두 carrier 쌍**으로 두 표적을 cross-talk 없이 동시·독립 조절할 수 있다.

## 핵심 내용

### 배경 — 기존 TI의 세 가지 구조적 한계
[[concept-temporal-interference-stimulation|TI]]는 두 kHz 전류의 간섭으로 심부에만 저주파(<1 kHz) envelope을 만들어 표층 cortex를 건드리지 않고 자극한다. 그러나 저자들이 지목한 한계는 **파라미터를 잘못 골라서가 아니라 자유도 자체가 부족해서** 생긴다.
1. **초점이 넓다**: 고정된 4전극 배치에서 envelope이 의도한 표적에 잘 가두어지지 않아 off-target 활성이 불가피.
2. **조향이 전극 배치에 묶인다**: 전류 비율로 초점을 옮길 수 있지만 범위가 좁고, 다른 부위를 자극하려면 **전극을 다시 붙여야** 한다(편의성·재현성 손실).
3. **여러 표적을 독립적으로 못 한다**: 같은 carrier 주파수를 공유하는 전기장들이 겹치면 cross-talk이 생겨 비표적이 함께 활성화된다. Parkinson's disease·간질·강박장애처럼 **분산된 회로 간 상호작용**이 문제인 질환에 특히 제약.

선행 연구들이 다전극 최적 전류로 TI 공간해상도를 높이려 시도했으나 **대부분 전산 시뮬레이션에 그쳤고 in vivo 검증이 없었다**. 다중 carrier로 multi-focal을 제안한 연구도 **서로 다른 carrier 쌍이 실제로 독립적으로 신경활동을 조절하는지** 보이지 못했다.

### 방법 1 — 최적화 틀
- 목적함수: 표적 영역에서 envelope 최대 진폭 E^max_AM을 키우고 그 밖에서는 억제. 공간 가중함수 w(r)이 표적 안에서 양수, 밖에서 비양수. 전극별 **진폭·위상·주파수**가 산출된다.
- 다표적 버전은 표적 k마다 가중함수 w_k(r)를 두어 **해당 carrier의 envelope만 그 표적에서 강화**하고, 모든 표적 밖에서는 envelope 중첩을 벌점화한다.
- FEA: ∇·(−σ∇V) = 0을 정상전류 solver로 풂(인간 머리 모델은 Sim4Life, 나머지는 COMSOL Multiphysics 6.2). 모델은 원통형(saline 모사, σ = 0.333 S/m, 지름 50 mm), **4층 구형 두부 모델**(scalp·skull·cerebrospinal fluid·brain; 반지름 25 mm), 마우스 뇌(Scalable Brain Atlas, 7.0 T MRI 기반, 등방 32 μm), 인간 머리(IXI025, 23개 조직 분류·IT'IS V5.0 물성).
- 안전 제약으로 **총 주입전류 상한 Imax = 2 mA**를 최적화에 포함(저강도 경두개 전기자극 지침 준거).

### 방법 2 — carrier 주파수 선택 규칙 (이 논문의 독립적 기여)
서로 다른 carrier 성분이 상호작용하면 의도치 않은 저주파 envelope이 생긴다. 이동최대 필터(1 ms 창)로 정량화한 결과, 상호간섭 envelope 진폭은 주파수 간격에 따라 **감쇠하는 진동 형태**를 보이고 **f₂가 f₁의 정수배일 때 뚜렷하게 커졌다**. 예: f₁ = 3 kHz일 때 **6 kHz가 5 kHz보다 더 강한 envelope**을 만든다 — 즉 간격을 넓히는 것만으로는 최적이 아니다. beat frequency 자체는 상호간섭에 거의 영향이 없었다.

→ 네 가지 선택 규칙:
1. 두 carrier 모두 **1 kHz 초과**(직접 저주파 자극 회피).
2. **f₂ − f₁ > 1 kHz**(둘 사이의 의도치 않은 저주파 envelope 방지).
3. **f₂ ≠ n·f₁**(조화 관계 회피).
4. 지나치게 높은 주파수는 금물 — 조직 전도도가 주파수에 따라 오르므로 역치 도달에 더 큰 전류가 필요해진다.

→ 본 연구의 선택: **3 kHz와 5 kHz**.

### 결과 1 — 시뮬레이션: 초점·조향
- 원통 모델에서 최대 envelope의 **−3 dB 면적비**: 기존 TI(4전극) **7.46%** → omTIS 16전극 **2.08%** → 32전극 **1.01%**. 최대 **7배** 공간 집중 개선.
- 4층 구형 두부 모델에서 **−3 dB 부피비**: 기존 TI **20.79%** → 16전극 **4.89%** → 32전극 **1.78%**. 기존 TI는 전극이 놓인 평면 밖에서 초점이 무너지는데(직교 평면으로 길게 퍼짐), omTIS는 세 직교 평면 모두에서 일관되게 좁았다.
- 조향: 전극을 옮기지 않고 3차원 공간의 다양한 좌표를 정밀 표적화. 마우스 뇌·인간 머리 모델에서도 기존 4전극으로는 불가능한 표적으로 성공적으로 옮겼다.

### 결과 2 — 팬텀 실험
- 16개 은선 전극(지름 1 mm)을 원주에 등간격 배치한 saline 팬텀(내경 50 mm, 높이 10 mm). 자체 제작 다채널 전류자극기(개량 Howland current pump 기반 절연 전압제어 전류원)로 구동.
- 2축 모터 스테이지로 **24 × 24 mm 영역을 2 mm 간격 13 × 13 = 169 지점** 측정(계측 증폭기 INA128 + DAQ NI-9223).
- 측정된 E^max_AM 분포가 시뮬레이션과 잘 일치했고, (x, y) = (0, 0)·(8, 8)·(0, 10) mm 세 표적에서 peak가 지정 위치에 놓였다.
- 다표적: 총 2 mA를 3 kHz·5 kHz 두 carrier에 분배(beat 10 Hz). 공간 분리 표적과 **같은 자리에 겹친 표적** 모두 시뮬레이션대로 재현되었고, 겹쳤을 때는 envelope이 **상쇄 없이 보강**되어 더 강한 초점 자극이 되었다.

### 결과 3 — 마우스 in vivo: 공간 선택성
- 설계: 두개골을 노출해 **스테인리스 스크류 전극 8개를 반경 2.5 mm 원형 배치**(중심 AP −1.2 mm, ML 1.2 mm). AAV9-syn-jGCaMP8f를 5지점(I~V)에 주입(DV −1.1 mm), 2주 후 urethane 마취 하에 **fiber photometry**로 기록 — 전기자극 아티팩트 없이 칼슘 동역학을 실시간으로 본다는 것이 핵심 설계.
- 표적은 중앙 III, 주변 네 곳(I, II, IV, V)은 AP·ML 축으로 **1 mm 떨어진** 비표적.
- 1000 Hz + 1002 Hz(beat 2 Hz) 자극: **omTIS는 2 Hz 칼슘 진동이 표적에서만 두드러지고 주변은 미미**했던 반면, 기존 TI(2쌍 4전극)는 **다섯 지점 모두에서 비슷한 2 Hz 진동**을 유발 — 공간 변별 실패.
- 주파수영역 분석과 선택성 지수 SI = (A_target − A_non-target)/(A_target + A_non-target)에서 omTIS가 유의하게 높았다.
- **대조 실험**: sham(0 전류)과 Δf = 0 Hz(두 주파수 동일) 모두 2 Hz 반응 없음 → 관찰된 조절이 **간섭 beat에 의한 것**이지 비특이적 전기 효과가 아님을 확인.
- **조향**: 전극을 그대로 둔 채 파라미터만 바꿔 I·II·IV·V 각각으로 표적을 옮기는 데 성공.
- **면역반응**: 자극 7일 후 Iba1(microglia)·GFAP(astrocyte) 면역반응성이 표적부(Stim+)·반대쪽(Stim−)·sham 간에 유의차 없음(각 n = 5, 1.3 mA·5 s on/15 s off·30분).

### 결과 4 — 마우스 in vivo: 독립적 multi-focal 조절
- 먼저 전제 검증(2전극, beat 2 Hz 고정): 같은 carrier 쌍(2 kHz + 2.002 kHz)이 가장 강한 칼슘 진동을 유발했고, 서로 다른 carrier 조합은 약했다. 그중 **조화 관계인 2 kHz + 4.002 kHz가 비조화인 2 kHz + 3.001 kHz보다 강했다** — 더 높은 주파수(= 더 약한 전기장)인데도 그렇다는 것은 **신경 조절을 지배하는 것이 carrier가 아니라 envelope 진폭**임을 뜻한다. 3 kHz + 6.002 kHz에서도 같은 패턴.
- 본 실험: 표적 1(위치 II)은 Δf₁ = 2 Hz, 표적 2(위치 IV)는 Δf₂ = 3 Hz. **omTIS**(3000/3002 Hz와 5000/5003 Hz)와 **단일 carrier 중첩 TI**(1000/1002 Hz와 1000/1003 Hz)를 비교.
- omTIS: 2 Hz와 3 Hz 반응이 각자의 표적에서만 분리되어 나타남(공간·주파수 선택성 동시 확보).
- 단일 carrier 중첩 TI: 표적·비표적 모두에서 2 Hz와 3 Hz가 섞이고 **1 Hz 성분까지 두드러지게** 출현 — 1002 Hz와 1003 Hz의 상호작용이 만든 1 Hz envelope. 전형적 spectral cross-talk.
- **독립 제어 검증**: 표적 2의 Δf₂를 3 Hz → 2 Hz로 바꾸자(5003 → 5002 Hz), 그 위치에서만 3 Hz가 유의하게 줄고 2 Hz가 유의하게 늘었다. **표적 1의 2 Hz 반응 크기와 선택성은 변하지 않았고**, 다른 비표적(I·III·V)도 영향 없음.

### 한계·유보 (저자 서술)
- **효율 trade-off**: omTIS는 기존 TI보다 높은 전류가 필요하다(예시 조건에서 **1.3 mA vs 0.9 mA**). 자유도를 늘려 off-target에 상쇄 간섭을 적극적으로 만드는 원리의 대가로, 단위 주입전류당 표적 peak 강도가 낮아진다. 다만 총전류 **44.4% 증가가 전극당 최대 전류는 26.4% 증가**에 그쳐 — 발열·계면 효과를 좌우하는 **국소 전류밀도 기준 위험은 총전류에 sublinear하게 증가**한다. 단 저자들은 이것이 **계산된 관계일 뿐 안전성 보증이 아니라고** 명시한다.
- 면역조직화학에서 반응이 없었던 것도 **시험 조건 한정**이며 일반적 안전성을 확립하지 않는다. 더 높은 초점을 위해 더 큰 총전류가 필요해지면 온도 상승 등 조직손상 지표를 따로 조사해 전류밀도 한계를 최적화 제약으로 넣어야 한다.
- **in vivo 검증 자체가 침습적**이었다: 두피를 절개해 두개골에 전극을 고정했고 기록은 이식 광도파관으로 했다. 인간에서는 두피 위 전극을 쓰므로 **전도도가 높은 두피로 전류가 상당부분 shunt되어 심부 전기장이 약해진다**. 또 fiber photometry를 쓸 수 없으므로 효과 평가는 fMRI·**[[von-luehmann-2020-using-the-general-linear|fNIRS]]**·행동과제 같은 비침습 수단에 의존해야 한다.
- **공간 표집이 5지점뿐**이라 조절된 신경 부피의 경계를 연속적으로 그리지 못했다. 전극 바로 아래 고강도 carrier 전기장의 생물물리 효과(축삭 전도차단·긴장성 활성화)도 조사하지 못했다.
- 기록을 **지점 간 순차로** 수행해(광학 cross-talk·물리적 충돌 회피, 표적부터 기록해 역치 결정) **순서 효과**가 있을 수 있다.
- 모델은 **비피험자 특이적**이고 전도도를 **주파수 비의존·등방**으로 가정했다. 임상 번역에는 MRI 기반 개인 두부 모델과, carrier마다 따로 수행하는 lead-field 계산, DTI 기반 백질 이방성 반영이 권고된다. 다만 선행 분석들은 이런 불확실성이 주로 **강도 변동**을 낳고 초점 위치를 크게 옮기지는 않는다고 보고한다.

## 관련 페이지
- [[concept-temporal-interference-stimulation]] — TI/tTIS 개념 hub. 이 논문은 그 hub가 정리한 "초점·조향·확장성" 한계에 대한 공학적 응답.
- [[kwak-2023-effect-of-temporal-interference]] — rat striatum에서 TI 2 Hz가 phasic 도파민을 ~40% 감소시킨 신경화학 증거. 공저자 소속(한양대 전기공학)이 겹치며, **본 논문의 다전극·다주파수 틀을 그 패러다임에 얹으면** 표층 혼입 없이 심부 보상 결절만 조절했음을 더 강하게 주장할 수 있다.
- [[violante-2023-non-invasive-temporal-interference]] — 인간 hippocampus TI의 초점·조향 실증. 본 논문은 그 조향을 **전극 재배치 없이, 그리고 동시 다표적으로** 확장하는 경로를 제시.
- [[vieira-2024-temporal-interference-stimulation-disrupts]] — 영장류 단일뉴런에서 TI가 tACS보다 ~80% 약하다는 냉정한 반대 증거. 본 논문이 보고한 **omTIS의 역치 상승(0.9 → 1.3 mA)**은 이 우려와 같은 방향이며, 인간 두피 shunting까지 더하면 **용량 문제는 오히려 커진다** — 둘을 나란히 읽어야 한다.
- [[hummel-2024-non-invasive-deep-brain]] — 비침습 심부자극 분야 전망. omTIS는 거기서 요구한 "개인화·폐루프·네트워크 수준 조절"의 전제 기술.
- [[proposal-ttis-feeding-reward-circuits]] · [[proposal-ttis-nrf-junggyeon]] — 사용자의 tTIS 연구계획서. Aim 1 montage 최적화에 omTIS의 FEA 최적화와 carrier 선택 규칙(>1 kHz 간격·비조화)을 그대로 채택할 수 있고, **NAc와 medial hypothalamus 동시·독립 조절**이라는 설계가 이 논문으로 실현 가능성을 얻는다.
- [[concept-transcranial-electrical-stimulation]] — tDCS/tACS 등 상위 비침습 전기자극 축. omTIS는 그 한계(공간해상도·침투 깊이)를 겨냥한 분파.
- [[person-choi-hyung-jin]] — 본 wiki 사용자, 공저자.
- [[concept-deep-brain-stimulation]] — 침습 DBS. omTIS가 벤치마크로 삼는 임상적 정밀도의 기준점.
- [[concept-fnirs]] — fNIRS hub: 신호 혼입, 혼입 제거 방법의 발전 순서, 재현성, 섭식 연구 적용.
