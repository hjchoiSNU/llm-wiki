---
title: "Reproducibility of fNIRS within subject for visual and motor tasks (Wagner 2025)"
type: paper
created: 2026-11-30
updated: 2026-11-30
source: "raw/2025 Neuroimage. Reproducibility of fNIRS within subject for visual and motor tasks.pdf"
authors: [Julie C. Wagner, Anthony Zinos, Scott A. Beardsley, Wei-Liang Chen, Lisa Conant, Marsha Malloy, Joseph Heffernan, Brendan Quirk, Robert W. Prost, Mohit Maheshwari, Jeffrey Sugar, Harry T. Whelan]
year: 2025
journal: "NeuroImage 321 (2025-11). 원고본: e-Publications@Marquette(출판본 아님). DOI는 원고본에 링크로만 표기됨"
ingested_by: claude-opus5.5
---

> [!takeaway] 연구 방향 관점의 핵심
> 같은 사람을 10–11번(최소 7주) 다시 재면 강한 시각·운동 과제의 [[concept-fnirs|fNIRS]] 활성은 **세션의 약 85%에서 기대 영역에 다시 나타났다**(PVA 84.5 ± 15.7%). 그러나 **유의 영역의 공간 겹침(Dice)은 0.16–0.43**에 그쳤고, 캡이 1 cm 밀릴 때마다 시각 과제 HbO의 Dice가 평균 0.22씩 떨어졌다. 비만 [[concept-digital-therapeutics|DTx]]·신경조절 전후처럼 **같은 사람을 반복 측정하는 섭식 fNIRS**에서는 세션마다 optode 위치를 디지타이즈해 source 공간으로 옮기는 것이 개인 MRI보다 우선한다(기본 head model의 재현성이 개인 MRI와 비슷하거나 더 높았다). 단 이 연구는 SS 채널 없이 PCA로 두피 성분을 뺐으므로, "HbO가 HbR보다 재현성이 높다"는 결과를 "HbO가 더 타당하다"로 읽으면 안 된다.

# Reproducibility of fNIRS within subject for visual and motor tasks

- **저널/연도**: NeuroImage Vol. 321(2025-11). 이 PDF는 Marquette University e-Publications 원고본(출판본 아님, 저자 허가 게재).
- **소속**: Marquette University·Medical College of Wisconsin 생의공학·신경과, Children's Wisconsin, Children's National Medical Center(George Washington University). 교신 Scott A. Beardsley. Bleser Family Foundation, Baumann Research Endowment, Office of Naval Research N00014-19-1-2560 지원. 이해상충 없음.

## 한 줄 요약
건강한 성인 4명(5명 중 1명은 두개골 이상으로 제외)이 **각자 10–11회 세션**에서 머리 전체(whole-head) 102채널 NIRScoutX로 좌·우손 순차 finger tapping과 7 Hz 체커보드 시각 과제(20 s on/20 s off)를 수행했다. TDDR → MBLL → 기저선 PCA(두피 성분 제거) → AR-IRLS GLM으로 분석하고, 채널·개인 MRI head model·기본(Colin) head model의 source 수준에서 세션 간 재현성을 **PVA**(유의 세션 비율, 부호 반영)와 **Dice(DSC)** 로 쟀다. HbO가 HbR보다 PVA가 유의하게 높았고(F(1, 66) = 5.03, p = 0.028), source 수준이 채널 수준보다 재현성이 높았으며, optode 위치 이동이 클수록 세션 간 공간 겹침이 줄었다.

## 핵심 내용

### 배경
- fNIRS는 비침습·휴대·저비용이라 임상(침상 뇌영상, 의식장애(DOC) 평가 등) 활용이 기대되지만, **개인 안에서 여러 세션에 걸친 재현성**은 확립되지 않았다. 과거 fNIRS는 간질 초점 국재화·WADA 대체 시도에서 일관성이 부족했다.
- 선행 재현성 연구는 2–3 세션에 그쳤다(Novi 2020, Plichta 2006, Tripathy 2021). Tripathy 2021은 후두부 HD-DOT(1200채널)로 1명을 10 세션 재서 거의 완벽한 재현성을 보였다. 저자들은 영역을 미리 겨냥하지 않은 머리 전체 배치와 일반적인 센서 밀도에서도 그런지 물었다.
- 센서 밀도가 낮을수록 세션마다 달라지는 optode 위치가 결과 해석에 더 크게 영향을 준다.

### 참가자·장비
- 5명 모집, **4명 분석**(1명은 MRI에서 두꺼운 두개관·이질적 골수 신호로 두개골 SNR 이상 → 제외). 25–30세, **4명 모두 여성**, 오른손잡이(Edinburgh), 정상 시력. 각자 **10–11 세션**, 최소 7주(Table 1의 기간 7–66주; 1명은 COVID-19 제한으로 오래 걸림). 머리 둘레 53–57 cm, 캡 54 또는 56 cm. MCW IRB 승인.
- **NIRScoutX**(NIRx, CW), NIRStar 15-2, **760·850 nm**, LED 25 mW·duty cycle 16 ms, **3.125 Hz**. 광원 32 + 검출기 32 = **102채널**, 확장 10–20 배치, optode 간격 **약 3 cm**. **SS 채널 없음.**
- 세션마다 Polhemus FastTrak으로 채널 위치·해부 지표 디지타이즈. 3T GE Signa Premier T1(1 mm 등방) 1회(fMRI 세션 때 같은 캡 착용).

### 과제
- 세션마다 5분 휴지 기저선(검은 화면) 후 세 과제를 무작위 순서로: **좌손·우손 순차 finger tapping**(엄지를 검지→새끼→역순으로 최대한 빠르게, 화면 LEFT/RIGHT 표시 동안) 각 10 주기, **7 Hz 흑백 체커보드** 12 주기. 모두 **20 s 과제/20 s 휴식** block. PsychoPy3.

### 전처리·통계
- MATLAB R2018b + NIRS Brain AnalyzIR([[santosa-2018-the-nirs-brain-analyzir]]) + 자체 스크립트.
- 광강도 → OD → **TDDR**(Fishburn 2019)로 < 0.5 Hz 움직임 보정 → MBLL.
- **SS가 없어서 기저선 구간에 PCA**를 적용해 두피 혈류를 제거했다(Huppert 2016, Yücel 2021 근거). 시간·스펙트럼·지형 분포를 보고 Mayer wave(0.08–0.12 Hz)·심박(1–1.5 Hz)·호흡(0.25 Hz) 정점이 있거나 두피 전체에 비슷한 가중을 가진 성분을 제거. **과제 주파수(0.025–0.05 Hz)에 정점이 있고 block 모양이 보이는 성분은 남김**(보수적). HbO·HbR 따로, 세션당 102개 중 최대 5개 제거. 예시 제거 성분의 채널 가중 −0.084 ± 0.053, 0.10 Hz 정점.
- **GLM**: 설계행렬 = block 순서 × canonical HRF. OLS 초기화 → 잔차 AR 적합 → prewhitening → IRLS 반복(β 변화 < 1%) = **AR-IRLS**([[barker-2013-autoregressive-model-based-algorithm]]). 채널 결과는 Benjamini–Hochberg FDR p < 0.05.
- **bad channel**: 잔차 분산이 상위 사분위 + 3 IQR을 넘는 채널(과제·휴지 중 하나라도) 제거, 세션당 0–5개.
- **source localization**: 개인 MRI(fMRIPrep 1.4.1, FreeSurfer 6.0.1, CAT12 분할) 또는 **기본 Colin head model**(Brainstorm 3.220401). 15,000 vertex 피질 mesh, Nirstorm 0.6.8 + MCXLAB(광원-검출기 쌍마다 10⁷ 광자 Monte Carlo)로 민감도 행렬, **MNE**(정규화 모수는 GCV). 개인 모형은 세션별 디지타이즈 위치, 기본 모형은 **세션 1 위치를 모든 세션의 템플릿**으로 사용. vertex 통계는 자유도 > 1000이라 Z로 보고, BH-FDR.

### 재현성 지표
- **PVA(Percent Value Analysis)**: 채널·vertex마다 세션별 유의(1/0) × z 부호를 세션 평균 × 100%. ±100%면 모든 세션에서 같은 방향 유의. 방향이 뒤집히면 벌점. 분석에는 |PVA|(HbO는 +, HbR은 −가 기대 방향).
- 채널 PVA는 과제 ROI(Schaefer 200-ROI 아틀라스로 정의한 체성감각·1차운동/후두 영역) 안 최대 |PVA|. arcsin 변환 후 2요인 반복측정 ANOVA(색소 × 공간 척도: 채널/개인 vertex/기본 vertex).
- **DSC**: 세션 쌍마다 유의 채널·ROI·vertex 이진 지도의 Dice. 2요인 ANOVA(색소 × 파이프라인 5개).
- **SNR**: 세션별 block 평균에서 과제 block RMS ÷ 휴식 block RMS, 각 20 s block의 마지막 10 s.
- **캡 위치**: 세션별 디지타이즈 위치를 개인 해부에 정합 → 각 optode의 세션 간 중심 → M-estimator sample consensus로 세션 1 대비 강체 변환 → Euler 각 3개, 평균 절대편차와 머리 크기 기반 호 길이. 세션 1 위치를 모든 세션에 가정한 source 결과와 실제 위치 결과의 DSC를 optode 거리와 상관 분석.

### 결과
- **세션 안(예: S028 세션 10)**: 시각 과제에서 후두엽 HbO 증가·HbR 감소(채널 |Z| ≥ 2.64; source 개인 |Z| ≥ 4.33, 기본 |Z| ≥ 4.29, 모두 p < 0.05). 운동 과제는 반대측 운동·체성감각 채널에서 같은 패턴(채널 |Z_Left| ≥ 2.84, |Z_Right| ≥ 3.12). 운동 과제 중 후두 활성은 시각 cue 때문으로 해석. 기본 head model은 좌손 과제에서 내측–외측 국재화가 참가자에 따라 달랐다(S028·S044는 더 내측, S032·S043은 더 외측).
- **채널 수준 PVA**: HbO **81.0 ± 16.8%**, HbR **74.3 ± 21.6%**. S043의 운동 과제 HbR을 빼면 모든 과제·참가자에서 ≥ 50%. S028 시각 과제 후두 채널은 PVA_HbO = 100%, PVA_HbR = 90%였고 다른 곳은 0 근처.
- **SNR**(ROI 평균): 참가자 1.83–2.20, 과제 1.94–2.03, HbO 2.02 ± 0.22 vs HbR 1.92 ± 0.15로 비슷. 과제 ROI 안 최대 평균 SNR은 2.59–4.72였고 PVA 최대 채널과 늘 일치하지는 않았다.
- **source 수준 PVA**: 기본 head model(HbO 92.5 ± 10.6%, HbR 84.2 ± 15.1%)이 개인 MRI head model(HbO 87.5 ± 12.9%, HbR 80.9 ± 17.3%)보다 **오히려 높았다**(집단·개인 모두). ANOVA: 색소 효과 유의(**F(1, 66) = 5.03, p = 0.028**, HbO > HbR), 공간 척도 효과 비유의(F(2, 66) = 2.96, p = 0.059). source PVA는 대체로 채널 PVA와 같거나 높았다.
- **DSC**: 색소(F(1, 110) = 3.60, p = 0.060)·파이프라인(F(4, 110) = 2.38, p = 0.056) 모두 비유의. 참가자별 DSC: S043 **0.16 ± 0.06**, S028 0.37 ± 0.13, S032 0.43 ± 0.11, S044 0.43 ± 0.07. 10 세션 중 한 세션에 유의 활성이 없으면 모든 쌍 조합의 DSC가 20% 줄어든다(S043은 색소마다 최소 1개, 최대 4개 세션이 과제 영역에서 비유의).
- **캡 위치 변동(Table 2, 세션 중심 대비)**: 회전 1.25–4.15°, 호 길이 1.98–9.19 mm. 가장 큰 축은 참가자마다 X 또는 Y(앞뒤로 늘어나는 캡 탄성, 턱끈). 예: S044 Y축 4.15°·9.19 mm, S043 Z축 3.66°·6.09 mm.
- **위치 이동과 Dice(Table 3)**: 시각 과제에서 모든 색소·파이프라인에서 위치 이동이 클수록 DSC가 줄었다(예: 기본 ROI HbO R² = 0.29, p < 0.001; 채널 HbO R² = 0.20, p = 0.003). 1 cm 이동당 DSC 감소율 평균 **HbO 0.22 ± 0.02, HbR 0.16 ± 0.03**(시각). 운동 과제는 더 완만(좌손 HbO −0.12 ± 0.07, HbR −0.07 ± 0.10; 우손 HbO −0.01 ± 0.05, HbR −0.11 ± 0.13), 우손 HbO는 상관 비유의(R² 0.01–0.02).
- **요약 수치(고찰)**: 모든 조건에서 기대 영역 검출 **84.5 ± 15.7%**(S043 제외 시 91.3 ± 9.4%). source(개인 PVA 84.2 ± 15.3%, DSC 0.32 ± 0.13; 기본 PVA 88.3 ± 13.4%, DSC 0.40 ± 0.15) > 채널(PVA 77.7 ± 19.2%, DSC 0.33 ± 0.15).

### 저자 주장
1. HbO는 HbR보다 재현성이 높다(PVA_HbO 88.2 ± 13.2%, DSC 0.37 ± 0.15 vs PVA_HbR 80.9 ± 17.2%, DSC 0.33 ± 0.14 — 고찰 수치). SNR 차이는 없었지만 HbO는 세션 내 진폭과 유의 범위가 넓어 반복 검출 확률이 높았다. HbR은 더 국소적이다.
2. source localization이 채널 분석보다 재현성을 높인다. 채널 분석은 캡 위치 변동에 취약하다.
3. **optode 위치를 정합하면 기본 head model도 개인 MRI만큼 재현성이 좋았다.** 102채널 머리 전체 격자의 공간 해상도와 비균일 민감도 때문에 개인 MRI의 이점이 드러나지 않았을 수 있다.
4. 시각·운동처럼 강한 과제는 개인 수준에서 반복 검출이 가능하며, 침상 DOC 평가(운동 심상)에 쓸 수 있다. 더 작은 인지 반응에는 SS 채널, 높은 채널 밀도, 해부 기반 배치가 필요하다.
5. 기저선 PCA + AR-IRLS로 HbO 과대추정이 생긴 것 같지 않다(활성이 기대 ROI에 국한). 그러나 두피 혈류가 비균질하면 PCA가 덜 효과적이며(Kirilina 2012, Wyser 2020), SS의 적절한 수·배치는 후속 연구가 필요하다.

### 한계(위키 정리)
- **n = 4, 모두 여성**, 25–30세. 개인 간 차이가 컸다(S043). 세션 간격·기간이 참가자마다 달랐다(7–66주).
- **SS 채널 없음.** 두피 성분은 기저선 PCA로 뺐고 성분 선택에 판단이 들어갔다(세션당 최대 5개). 과제와 상관된 두피 성분은 "보수적 기준"으로 남겼으므로 HbO 재현성에 두피 성분이 기여했을 가능성을 배제할 수 없다.
- 강한 1차 시각·운동 과제만 썼다. 인지·정서 과제로의 일반화는 저자도 제한적이라고 본다.
- 출판본이 아닌 원고본이다. 그림·보충표(Table S1–S2) 수치는 원고본에 없다.

### 내부 불일치
- 결과 절의 source PVA(기본 HbO 92.5%·HbR 84.2%, 개인 HbO 87.5%·HbR 80.9%)와 고찰의 색소별 평균(HbO 88.2%, HbR 80.9%)이 서로 다른 집계를 쓴다. 고찰의 "PVA_Default 88.3%"도 결과 절의 색소별 값과 직접 맞지 않는다. 집계 단위(채널 포함 여부)가 명시되지 않았다.
- 시각 과제 DSC 감소율이 한 문장에서 HbR "0.16 ± 0.03", 다음 문장에서 "−0.12 ± 0.07"로 다르다.
- 축 이름: 방법 절은 X = transverse, Y = sagittal, Z = coronal이라 쓰고, 결과 절은 X = sagittal, Y = frontal, Z = horizontal이라 쓴다.
- 초록은 p < 0.05, 결과 절은 p = 0.028(같은 검정).

### 다른 위키 페이지와의 관계·충돌
- ⚠️ **HbO가 더 재현적 vs HbO가 더 오염됨**: 이 논문은 HbO 재현성이 더 높다고 보고한다. 위키의 생리 근거([[kirilina-2012-the-physiological-origin-of]], [[tachtsidis-2016-false-positives-and-false]], [[yucel-2015-short-separation-regression-improves]])는 HbO가 과제 유발 두피·자율신경 혼입을 가장 많이 받는다고 말한다. SS 없이 측정한 자료에서 "재현성이 높다"는 것은 안정적인 전신·두피 성분이 반복된 결과일 수도 있다 — [[kelly-2026-evaluating-the-reliability-of-functional]]가 인용한 Sinfield 2025의 경고와 같은 구조다. 재현성(reliability)은 타당성(validity)을 보장하지 않는다(위키 해석). [[naseer-2015-fnirs-based-brain-computer-interfaces]]의 "HbO 재검사 신뢰도가 높으니 HbO를 쓰라"는 권고와는 같은 방향이다.
- ⚠️ **SS 없는 long 채널 결과 보고**: [[yucel-2021-best-practices-for-fnirs]]는 성인에서 long 채널만 쓰고 생리 처리를 안 한 결과는 보고하지 말라고 권한다. 이 논문은 SS 대신 PCA(Yücel 2021의 "전략 2", 깊이 정보 없는 대안)를 썼으므로 권고를 위반하지는 않지만, 그 대안의 위험(뇌 활동 제거·전신 성분 잔존 — [[overview-fnirs-hrf-analysis]] §4d)이 그대로 남는다.
- **개인 수준 신뢰도의 두 얼굴**: 이 논문의 개인 내 검출 재현성(PVA 약 85%)은 [[kelly-2026-evaluating-the-reliability-of-functional]]의 개인 활성 ICC 0.13–0.18과 충돌해 보인다. 그러나 지표가 다르다(유의 여부의 반복 vs 진폭의 개인 간 순위 안정성). 과제도 강한 1차 감각운동 과제 vs 관계 추론 과제로 다르다(위키 해석).
- **정합·ROI**: optode 위치 정합 후 해부 공간으로 옮기라는 FRESH 권고([[yucel-2025-fnirs-reproducibility-varies-with]])를 개인 내 종단 자료로 뒷받침한다. 영아 HD-DOT([[collins-jones-2024-whole-head-high-density-diffuse-optical]])와 HD 착용형 장비([[vidal-rosas-2023-wearable-high-density-fnirs-and]], [[obrien-2024-ninjanirs-an-open-hardware]], [[fogarty-2025-functional-brain-mapping-using]])는 저자들이 말한 "고밀도·균일 민감도" 방향의 사례다([[concept-diffuse-optical-tomography]]).
- 파이프라인(TDDR → MBLL → AR-IRLS, BH-FDR)은 [[kelly-2026-evaluating-the-reliability-of-functional]]과 거의 같다(Kelly는 SS nuisance 포함).

### 섭식 fNIRS 설계에 옮기면(위키 해석)
- 비만 DTx·tES·약물(예: GLP-1) 전후로 **같은 사람의 음식 cue 반응 변화**를 보려면, 세션마다 optode 위치를 디지타이즈하고 source/ROI 공간에서 비교한다. 1 cm 이동만으로도 공간 겹침이 크게 준다(시각 HbO Dice −0.22/cm).
- 세션 간 변화의 기준선으로, 같은 세션에 **강한 localizer**(체커보드·finger tapping)를 넣어 그 세션의 측정 품질을 확인할 수 있다. 이 논문에서 강한 과제도 세션의 약 15%는 놓쳤다. 음식 cue처럼 약한 반응은 더 자주 놓칠 것이다.
- SS를 넣는다. 이 논문의 결론 자체가 "SS로 비균질 두피 혈류를 다뤄야 한다"이고, 음식 cue는 자율신경 반응이 큰 과제다([[yucel-2015-short-separation-regression-improves]]).
- 개인 MRI가 없어도 정합된 기본 head model로 충분했다는 결과는 임상 비만 코호트의 비용을 줄인다. 다만 채널 밀도가 높아지면 개인 MRI의 이점이 커질 수 있다.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 재현성 축에 "개인 내 다세션(10회 이상)" 근거를 더한다.
- [[kelly-2026-evaluating-the-reliability-of-functional]] — 개인 활성 재검사 ICC 0.13–0.18. 지표(진폭 ICC vs 검출 반복)와 과제 강도가 달라 이 논문과 결론이 다르다.
- [[yucel-2025-fnirs-reproducibility-varies-with]] — FRESH. 팀 간 재현성, optode 정합·ROI 공간 권고.
- [[barker-2013-autoregressive-model-based-algorithm]] — 이 논문이 쓴 AR-IRLS의 원 논문.
- [[santosa-2018-the-nirs-brain-analyzir]] — 분석에 쓴 NIRS Brain AnalyzIR 툴박스.
- [[yucel-2015-short-separation-regression-improves]] · [[kirilina-2012-the-physiological-origin-of]] — SS 없이 측정한 HbO 재현성을 해석할 때의 두피·자율신경 혼입 경고.
- [[yucel-2021-best-practices-for-fnirs]] — SS 없을 때 PCA·global component 대안과 그 위험.
- [[naseer-2015-fnirs-based-brain-computer-interfaces]] — "HbO 재검사 신뢰도가 더 높다"(Plichta 2006 인용)는 같은 방향의 주장.
- [[collins-jones-2024-whole-head-high-density-diffuse-optical]] · [[vidal-rosas-2023-wearable-high-density-fnirs-and]] · [[concept-diffuse-optical-tomography]] — 정합·고밀도 배치로 공간 재현성을 높이는 방향.
- [[concept-digital-therapeutics]] — 같은 사람의 전후 fNIRS 변화를 바이오마커로 쓰려는 응용.
- [[overview-fnirs-event-related-analysis]] · [[overview-fnirs-hrf-analysis]] — 정합·통계 공간·개인 수준 신뢰도의 종합.
