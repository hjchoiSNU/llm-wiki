---
title: "fNIRS reproducibility varies with data quality, analysis pipelines, and researcher experience (Yücel 2025)"
type: paper
created: 2026-11-29
updated: 2026-11-29
source: "raw/2025 Communications Biology. fNIRS reproducibility varies with data quality, analysis pipelines, and researcher experience.pdf"
authors: [Meryem A. Yücel, Robert Luke, Rickson C. Mesquita, Alexander von Lühmann, David M. A. Mehler, Michael Lührs, Jessica Gemignani, "... (FRESH 참여 연구자 포함 총 100여 명)", Sungho Tak, Dariusz Zapala, Vit Zemanek]
year: 2025
journal: "Communications Biology 8:1149 (published online 2025-08-04). DOI: 10.1038/s42003-025-08412-1"
---

> [!takeaway] 연구 방향 관점의 핵심
> 같은 fNIRS 데이터를 **38개 팀**이 각자 분석하게 한 many-analyst 연구(FRESH). 문헌 근거가 강한 **집단 수준 가설에서는 팀 간 일치가 높았지만**(7개 중 5개 가설에서 ≥80% 합의), **개인 수준 가설은 일치도가 낮고 SNR이 낮은 피험자일수록 더 낮았다**. 인간 섭식·음식 cue·[[concept-digital-therapeutics|DTx]]·비침습 자극 효과처럼 **효과가 작고 선행 문헌이 약한 질문**일수록 결과가 파이프라인 선택에 흔들린다는 뜻이다. 실무 처방: (1) block averaging 대신 **GLM + short-separation 회귀**, (2) 개별 채널보다 **사전 정의 ROI**에서 검정, (3) 채널 pruning은 **SNR 단독 말고 복수 품질 지표**, (4) **다중비교 보정**(참여 팀의 52%가 하지 않았다), (5) 피험자 단위 반응(예: 개인별 자극 반응자 판정)을 주장하려면 데이터 품질부터 확보. 저자들은 **일치가 곧 정확도는 아니다**라고 못박는다.

# fNIRS reproducibility varies with data quality, analysis pipelines, and researcher experience

- **저널/연도**: Communications Biology 8:1149 (2025). Received 2024-09-20, accepted 2025-06-18, published online 2025-08-04. Open Access.
- **소속**: Boston University Neurophotonics Center(Yücel) · Macquarie University(Luke) · University of Birmingham / UNICAMP(Mesquita) · TU Berlin IBS Lab / BIFOLD(von Lühmann) 등 40개 기관. 교신 Meryem A. Yücel, Rickson C. Mesquita, Alexander von Lühmann.
- **프로젝트**: fNIRS Reproducibility Study Hub (**FRESH**). 데이터는 OSF(osf.io/b4wck), 익명화 보고서·분석 코드는 GitHub(ibs-lab/FRESH)에 공개.

## 한 줄 요약
같은 두 fNIRS 데이터셋(청각·운동)을 전 세계 **38개 분석 팀**이 독립적으로 분석한 결과, **어떤 두 팀도 같은 파이프라인을 쓰지 않았지만** 문헌 근거가 강한 집단 수준 가설에서는 대체로 합의했고, 개인 수준에서는 일치도가 낮으며 데이터 품질(SNR)이 좋을수록 개선됐다. 팀 간 변동의 주요 원인은 **나쁜 품질 데이터 처리(pruning), HRF 모델링(GLM vs block averaging, HRF regressor), 통계 공간(channel vs ROI)·다중비교 보정**이었고, 분석 자신감(=fNIRS 경력과 상관)이 높은 팀일수록 결과가 더 일치했다.

## 핵심 내용

### 배경 — 왜 many-analyst 연구인가
- 신경영상 분석은 데이터 선택 기준, 전처리, ROI 선택, 후처리, 통계 모형까지 단계마다 선택지가 많다. 이 **분석 유연성**은 장점이지만, 같은 데이터에서도 결과가 크게 갈리거나(**analytical variability**) 기대에 맞는 파이프라인만 골라 보고하는 문제를 낳는다.
- fMRI·EEG에서는 같은 데이터를 여러 팀에 맡기는 연구로 이 변동이 이미 드러났다. fNIRS는 휴대성·저비용·생태적 타당도 덕에 영유아·저중소득국·자연 움직임 패러다임에 쓰이지만, **머리카락·피부 특성이 신호 품질에 영향**을 주고 하드웨어·파이프라인이 계속 새로 나와 표준화가 부족하다. fNIRS 고유의 변동을 정면으로 정량화한 연구는 없었다.

### 방법 — 참여자, 데이터, 가설
**참여 연구자·팀**
- 223명 등록 → **102명(여성 55명) 제출**. 8명은 개인으로, 나머지는 2–8명씩 **30개 그룹** → **38개 고유 분석 제출**(데이터셋별 35개; 한쪽 또는 양쪽 제출 가능).
- 40개 기관. 제출 기준 유럽 9개국 52.5%, 미국 20%, 캐나다·중동 각 7.5%, 아시아·중남미 각 5%, 호주 2.5%. 30개 그룹 중 27%(8개)는 기관 간 협업, **59%는 fNIRS 전문가를 1명 이상 포함**.
- 연구자 fNIRS 경력 평균 **5.7년**(중앙값 4.0, SD 5.1, 범위 0–25년). 박사 60%, 석사 21%, 학부 15%. 66%가 응용 연구(발달·인지 42%, 임상 14%, 운동 12%, 청각·언어 12% 등), 34%가 방법론·기기 개발.
- 분석 방법에 대한 지시는 **없었다** — 각자 전문성과 판단대로. 결과 수합·메타분석은 **보고서를 내지 않은 독립 연구자 그룹**이 수행.

**Dataset I — 청각, 집단 수준 가설(7개)**
- 건강한 성인 **17명**(22–40세). 조건: speech(문장 3개, 5.25 s), noise(300–700 Hz 균일, 5 s), silence(5 s). 무작위 순서, 자극 간 간격 10–20 s, 조건당 20회.
- Probe: 소스 12·검출기 12 → long-separation **24채널 + short-separation 8채널**. 좌 IFG, 좌우 STG, 후두엽 커버. CW 장비(NIRScout, 760/850 nm).
- 가설: H1 speech → 좌 Heschl's gyrus(HG) 반응 / H2 좌 HG에서 speech > noise / H3 speech에서 좌 HG > 우 HG / H4 speech → LIFG 반응 / H5 LIFG에서 speech > noise / H6 speech → 후두엽 반응 / H7 silence → 후두엽 반응.
- **H1·H2는 문헌 근거 강함, H7은 강하게 부정**(거짓이 기대됨), **H3–H6은 참으로 기대되나 근거가 약함**.

**Dataset II — 운동, 개인 수준 가설(4개 × 10명)**
- 건강한 오른손잡이 성인 **10명**(20–35세). 좌·우 손 finger tapping(FT) 2 s·3 s, 무작위 block, 휴식 10–20 s, 2 s는 30회·3 s는 25회, 4 run.
- Probe: 소스 14·검출기 32 → ~3 cm **64채널 + 0.8 cm short channel 4개**, 운동피질. 8.9 Hz. optode 위치는 피험자마다 전자기 추적(Polhemus Fastrak)으로 등록.
- 가설(반대측 일차운동피질): H1 좌손 FT 2 s 반응 / H2 좌+우 FT 2 s 반응 / H3 좌+우 FT 2·3 s 반응 / H4 3 s > 2 s. **H1–H3은 문헌 근거 강함, H4는 덜 확정적**. 피험자마다 개별 보고 → 개인 수준 가설 40개.

**보고·분석**
- 1차 설문: 가설별 채택(yes)/기각(no)/미검정 + 통계값. 약 6주 뒤 후속 설문: 언어·툴박스, 전처리–통계 각 단계, 기본값(default) 사용 여부, **분석 기술·결과에 대한 자기보고 자신감**.
- 팀 간 일치: **Sørensen-Dice 유사도**(팀 쌍별 가설 결과 벡터). 파이프라인 단계의 영향: 47개 가설(집단 7 + 개인 40) 각각에 **이항 로지스틱 회귀**(가장 흔한 범주를 reference), 단계 간 다중공선성은 χ² 검정 후 **다중 로지스틱 회귀**.

### 결과 1 — 가설 검정 결과의 팀 간 일치도
**집단 수준(Dataset I)**
- **7개 가설 중 5개에서 팀의 80% 이상이 같은 결론**. (초록 표현: "nearly 80% of teams agreed on group-level results".)
- 문헌 근거가 강한 H1·H2·H7에서 팀 결과가 문헌과 맞았다. 본문 수치: 첫 두 가설에서 가장 높은 일치(**81%, 58%**), H7은 **80%가 기각**하는 강한 합의.
- 근거가 약하거나 엇갈리는 H3–H6은 일치가 낮았고, **참으로 기대됨에도 팀 다수가 기각**했다.

**개인 수준(Dataset II)**
- H1·H4는 10명 전원에서 60% 넘는 팀이 일치. H2는 10명 중 7명, H3는 4명에서 합의.
- 기대 결과와의 일치율(평균 ± SD): H1 **0.44 ± 0.26**, H2 **0.51 ± 0.19**, H3 **0.54 ± 0.17**, H4 **0.22 ± 0.07**.
- 논의 절 요약: 개인 수준에서 집단 수준과 비슷한 일치에 이른 것은 **두 가설, 그것도 10명 중 2명에서뿐**이었다.

**데이터 품질(SNR)의 효과**
- 피험자별 평균 SNR로 고SNR(1, 2, 6, 7, 8, 9번)·저SNR(3, 4, 5, 10번) 두 군으로 나눴다.
- 평균 일치율: 고SNR군 H1 **52%**, H2 **58%**, H3 **59%**, H4 21% / 저SNR군 H1 **31%**, H2 **41%**, H3 **47%**, H4 24%. H1–H3에서 저SNR 피험자의 일치가 뚜렷이 낮았다.
- 단, Dataset II가 10명뿐이라 인구학적 특성–SNR–일치도의 관계는 통계적으로 검토하지 못했다.

### 결과 2 — 파이프라인은 어떻게 갈렸나
- **어떤 두 팀도 같은 워크플로를 쓰지 않았다**.
- **툴박스**: Homer3, NIRS Brain AnalyzIR, MNE가 가장 많았고, 품질 평가(pruning)에는 QT-NIRS. 약 4분의 1은 자체 MATLAB 스크립트.
- **Pruning**: 91.4%가 나쁜 채널 제거. 46%는 복수 지표를 결합, 37%는 단일 지표. SCI(Scalp Coupling Index)는 전체의 27%(결합 16% + 단독 11%), PSP(Peak Spectral Power)는 17%이며 **항상 다른 지표와 결합**해서만 쓰였다.
- **Motion artifact**: 88.6%가 보정. 방법(TDDR, spline, wavelet, CBSI 등)이 매우 다양.
- **시간 필터**: 90%가 smoothing(band-pass 70%, low-pass 20%).
- **HRF 추정**: 약 **79%가 GLM**, **20%는 block averaging**(HRF 추출에 생리 모형 없음). GLM 사용자 중 근소한 다수가 OLS 대신 **AR-IRLS**(46% vs 33%). GLM 사용자의 약 **71%가 short channel 또는 short channel의 주성분을 생리 regressor로** 사용(논의 절에서는 70%로 기술). HRF regressor는 FIR부터 canonical까지 6가지 변형.
- **통계**: 34%는 여러 통계 방법을 병용. 약 72%가 t-test 계열, 37%가 혼합효과 모형. 신호: **HbO만 52%**, HbO+HbR 40%. 공간: **ROI 53%**, channel 29%, 둘 다 15%, image space ROI 3%. 검정 대상: GLM β 69%, 나머지는 windowed amplitude 등. **84%는 정규성 검정 안 함**, 93%가 α = 0.05, **다중비교 보정은 48%만**.
- **기본값(default) 사용**: 모든 파라미터를 직접 설정한 분석은 약 27%. 필터·artifact 보정 파라미터는 약 절반이 기본값, pruning은 3분의 1 조금 못 미치는 팀이 기본값. 약 3분의 1은 세 단계 이상에서 기본값. 기본값 사용 빈도와 자기보고 자신감 사이 **유의한 상관 없음**.

### 결과 3 — 어떤 선택이 결과를 갈랐나 (로지스틱 회귀)
47개 가설 각각에서 해당 단계 범주가 팀 간 결과 변동을 유의하게(p < 0.05) 설명한 **가설 개수**(Table 1):

| 단계 | reference | 유의 기여 범주 (가설 수) |
|---|---|---|
| Pruning | Auto | Combo 3, Visual 4, None 1 |
| HRF regressor | Fixed (Gamma·Canonical·SPM·Glover) | Flexible (consecutive Gaussian·FIR) 4, None (block averaging) 4 |
| HRF estimation | GLM | **Block averaging 9** |
| Signal space | ROI | **Channel 9** (Channel/ROI 0, Image/ROI 0) |
| 다중비교 보정 | None | Benjamini–Hochberg 2, Bonferroni 2, Benjamini–Yekutieli 0 |

- Motion artifact 보정, 필터링, 통계 방법 단계는 **어느 범주도 유의하지 않았다**.
- ⚠️ **47개 로지스틱 회귀에 Benjamini–Hochberg FDR 보정을 적용하면 유의한 p값은 하나도 남지 않았다.** 위 표는 보정 전 결과다.
- 단계 간 연관: HRF estimation은 pruning(χ² = 8, p = 0.04), HRF regressor(χ² = 30, p < 0.001), 다중비교 보정(χ² = 16, p = 0.001)과 연관. 이 셋을 빼고 HRF estimation + signal space로 다중 로지스틱 회귀를 하면 block averaging(vs GLM) **5개**, channel(vs ROI) **5개** 가설에서 유의.
- **AR-IRLS 사례**(Fig. 5): AR-IRLS 사용 팀(46%)에서, 문헌 근거 강한 가설(H1·H2·H7)은 기대와 일치한 결과(36%)가 불일치(10%)의 3배 이상. 반대로 근거 약한 가설에서는 AR-IRLS 사용자 다수가 기대와 **불일치**하는 결과를 냈다. 저자들은 이를 AR-IRLS의 **위양성 통제력**과 부합하는 경향으로 해석한다.

### 결과 4 — 연구자 경험·자신감
- 팀 쌍별 Sørensen-Dice 평균: **집단 수준 0.59 ± 0.24 (n = 595) > 개인 수준 0.52 ± 0.20 (n = 561)** (two-sided unpaired t-test, t = 5.7, p < 0.001, Cohen's d = 0.34).
- 자기보고 분석 자신감별 Dice (Table 2):

| 자신감 | Dataset I 집단 수준 | Dataset II 개인 수준 |
|---|---|---|
| 2 | 0.57 ± 0.00 | 0.50 ± 0.21 |
| 3 | 0.49 ± 0.20 | 0.52 ± 0.19 |
| 4 | 0.57 ± 0.27 | 0.46 ± 0.20 |
| 5 | **0.80 ± 0.16** | 0.58 ± 0.16 |
| 평균 | 0.59 ± 0.24 | 0.51 ± 0.20 |

- 저자신감 {2, 3} vs 고자신감 {4, 5}: **집단 수준에서 유의** (0.50 ± 0.20, n = 37 vs 0.61 ± 0.27, n = 148; t = −2.5, p = 0.015, d = −0.45), **개인 수준에서는 유의하지 않음** (0.52 ± 0.19 vs 0.48 ± 0.20; t = 1.0, p = 0.32).
- 기대 결과와의 일치(고 vs 저자신감): H1 **90% vs 60%**, H2 **67% vs 40%**, H7 기각 83% vs 73%.
- 자신감은 팀원 평균 **fNIRS 경력 연수와 상관**: 분석 기술 자신감 r = 0.36 (p < 0.002, 95% CI [0.14, 0.55], n = 69), 결과 자신감 r = 0.27 (p < 0.027, n = 69). 두 자신감끼리는 r = 0.62 (p < 0.001).

### 결과 5 — 일치도 높은 팀의 분석 습관
Sørensen 유사도가 높은 팀 vs 나머지:
- **Pruning**: 고유사도 팀 중 **SNR만 단독 지표로 쓴 팀은 0**, 저유사도 팀은 21.7%. 복수 품질 지표 사용 61.5% vs 34.8%. **수동(시각) pruning은 저유사도 군에서만** 관찰.
- **GLM** 사용 92.3% vs 78.3% (그만큼 block averaging은 적음).
- **Gamma HRF regressor** 30.8% vs 4.3%.
- **Short-separation 회귀** 계열 77.0% vs 69.5% (SS 단독 46.2% vs 47.8%, SS + 다른 regressor 15.4% vs 13.0%, PCA of SS + 다른 regressor 7.7% vs 4.3%, PCA of SS 단독 7.7% vs 4.3%).
- 전체 whole-trial rejection은 고유사도 군에서 1팀뿐.

### 저자 해석·권고
- **문헌 근거 = 기대 CNR**: 근거가 강한 가설일수록 contrast-to-noise ratio(CNR)가 높을 것으로 기대되며, 그럴수록 **파이프라인이 달라도 팀 간 합의가 높았다**. 개인 차이를 잡음으로 다루는 집단 수준 분석에서 fNIRS는 신뢰할 만한 도구라는 근거.
- **개인 수준의 취약성**: 개인 수준은 해부·생리의 내재적 차이에 민감해 분석 선택(어느 시행·채널을 제외하느냐 등)에 더 좌우된다. SNR이 낮은 피험자에서 합의가 떨어지며, SNR에는 **인구 다양성·생리·해부 특성**이 작용하므로 전 세계 대표성 있는 집단을 측정할수록 고SNR 확보가 어렵다. 그렇다고 형평·포용의 중요성이 줄지는 않으며, **더 강건한 분석법과 더 큰 표본**이 필요하다.
- **전신 생리 처리**: 전신 신호 혼입은 잘 알려진 문제이며, 가능하면 **short channel 측정 같은 추가 생리 정보를 분석에 포함**해야 false discovery를 크게 줄인다. block averaging은 전신 생리를 처리하지 못하는 **덜 강건한 방법**.
- **AR-IRLS**: fNIRS 신호의 내재적 시간 상관을 자기회귀 모형(최적 차수 선택)으로 처리해 위양성을 줄인다. 필터링(90%가 사용)으로 생긴 상관도 GLM의 시간 상관 추정에 반영해야 하며, 무시하면 **자유도·표준오차가 편향**돼 통계 검정이 무효가 된다.
- **HbO 단독 사용의 위험**: HbO는 반응이 크지만 **과제 관련 전신 생리 변화에 더 취약**해 false discovery가 늘 수 있다.
- **ROI vs channel**: channel 수준 분석은 공간 변동에 민감하다(특히 공간 정보가 부족한 저밀도 장비). **실험 전 optode 등록**과 적절한 해부학적 정합 후 ROI·voxel 공간으로 옮기면 변동이 준다.
- **다중비교 보정**: 52%가 보정하지 않았다. 예: 64채널에 보정 없는 p = 0.05를 쓰면 평균 **약 3채널이 위양성**일 수 있고, image space(DOT·보간 커널)에서는 더 늘어난다. Benjamini–Hochberg, Bonferroni, random field theory 등으로 통제해야 한다.
- **HRF regressor 합의 필요**: 6가지 변형이 쓰였고, 고유사도 팀과 나머지 사이 Gamma HRF 사용 차이(30.8% vs 4.3%)는 혈역학 모델링 방식의 분기를 시사한다.
- **경험의 효과**: 자신감이 경력과 상관하므로, 낮은 변동은 **분석 오류가 적거나 경험이 쌓이며 특정 방법으로 수렴**한 결과일 수 있다. 그러나 자신감은 결정 정확도와 흔히 연결되지만, **ground truth를 아는 합성 데이터 같은 추가 검증 없이 이 일관성을 결과의 정확성으로 단정할 수 없다**.
- **일치 ≠ 정확도**: 일관되고 재현 가능한 결과가 자동으로 ground truth를 반영하지는 않는다. 앞으로는 변동을 기술하는 데서 **파이프라인의 정확도 평가**로 넘어가야 한다.
- **방법론 다양성의 가치**: 표준·best practice는 필요하지만, **서로 다른 방법이 같은 결론으로 수렴**하는 것은 fNIRS의 강건성을 보여주며 혁신 여지를 준다.
- **처방**: 투명성·open science 관행 확대, **데이터·코드 공유**, 단계별 교육, ENIGMA 같은 **글로벌 컨소시엄**(메타·메가 분석, 품질관리 표준화), 학회·기관이 지원하는 문화적 전환. Best practice 정리는 [[yucel-2021-best-practices-for-fnirs]] 참고.

### 한계
- 연구자 모집은 학회·SNS 공개 모집. **아시아·아프리카가 과소대표**.
- 두 데이터셋 모두 **건강한 젊은 성인**, **같은 제조사의 상용 CW 장비**. 영유아·노인, TD-fNIRS(심부 선택적 민감도)·FD-fNIRS(위상 정보)로의 일반화는 제한.
- 패러다임이 finger tapping·청각처럼 **일차 기능의 단순 block design**이라 인지 과제보다 일관성이 높을 것으로 예상됨. 두 데이터셋 모두 이미 출판돼 있어 원 결과를 참조하지 말라고 했어도 **anchor bias** 가능성. 사전 정의 ROI 덕에 double-dipping 위험은 낮았으나(보고서에서 증거 없음), 그만큼 커뮤니티 내 그런 오류의 빈도는 평가하지 못했다.
- 짧은 과제 시간 때문에 **SNR이 전통적 fNIRS 연구보다 낮아** 파이프라인별 영향이 달랐을 수 있다.
- 다중모달·AI 기반 같은 고급 분석은 다루지 못했다. 가설 문구 해석 차이(공개 포럼 운영에도)가 검정·보고 차이를 낳았을 수 있다.
- 로지스틱 회귀 결과는 **FDR 보정 후 유의하지 않았다** — 파이프라인 단계 효과는 경향으로 읽어야 한다.
- 이해상충: 일부 저자가 fNIRS 장비 회사(Cortivision, Artinis, NIRx) 및 Brain Innovation 소속.

## 관련 페이지
- [[concept-fnirs]] — fNIRS hub. 본 논문은 "같은 데이터에서도 분석 선택이 결론을 바꾼다"는 재현성 근거를 제공한다.
- [[yucel-2021-best-practices-for-fnirs]] — 같은 제1저자 그룹의 fNIRS 출판 best practice. 본 연구가 확인한 변동 원인(pruning, HRF 모델, 통계 공간, 다중비교 보정)이 바로 그 권고들이 겨냥하는 단계다.
- [[von-luehmann-2020-using-the-general-linear]] — GLM + short-separation 회귀의 근거 논문. 본 연구에서 일치도 높은 팀이 GLM(92.3%)·SS 회귀(77.0%)를 더 많이 썼다는 관찰과 맞물린다. 저자들의 "ground truth 합성 데이터로 정확도를 평가하라"는 권고도 이 논문의 검증 방식과 같다.
- [[von-luehmann-2020-improved-physiological-noise-regression]] — short channel 외 보조 생리 신호까지 GLM에 넣는 tCCA. "추가 생리 정보를 분석에 포함하라"는 본 논문 권고의 확장.
- [[kirilina-2012-the-physiological-origin-of]] — 과제 유발 전신 아티팩트의 생리적 기원. HbO가 과제 관련 전신 변화에 취약하다는 본 논문 경고의 배경.
- [[scholkmann-2022-systemic-physiology-augmented-functional]] — SPA-fNIRS. 전신 생리를 함께 측정하자는 제안으로, 본 논문의 전신 신호 처리 권고와 같은 방향.
- [[wu-2022-rapid-learning-of-a]] — 신생아 fNIRS 연구. 본 논문은 영유아로의 일반화를 한계로 명시했고, 개인 수준·저SNR에서 일치도가 떨어진다는 결과는 영유아 데이터 해석에도 주의를 요구한다.
- [[concept-digital-therapeutics]] — DTx 효과를 fNIRS로 재려면 효과가 작고 선행 근거가 약한 경우가 많아, 본 연구 기준으로 파이프라인 사전 등록·ROI 사전 정의·다중비교 보정이 특히 중요하다.
- [[concept-transcranial-electrical-stimulation]] — 자극 반응을 개인 수준으로 판정하려 할 때, 개인 수준 일치도가 낮고 SNR에 좌우된다는 본 결과가 직접 적용된다.
- [[concept-joint-brain-behaviour-modelling]] — 분석 결과가 일관돼 보여도 정확도를 보장하지 않는다는 경고(일치 ≠ 정확도)와 같은 논지.
- [[brigadoi-2014-motion-artifacts-in-functional]] — 실제 발화 과제의 턱 움직임(HRF 연동) 아티팩트: wavelet 보정 최선, PCA_97은 HRF까지 제거. 씹기·삼키기 과제에 참고.
- [[gerloff-2024-nireject-toward-automated-bad]] — bad channel 자동 탐지(NiReject)와 보고 카드. 최다 인용 100편 중 68%가 채널 배제를 보고하지 않음.
- [[gemignani-2023-reproducibility-of-infant-fnirs]] — 영아 fNIRS 23개 연구 메타분석: 전처리를 통일하면 lab 간 효과가 재현.
- [[ward-2026-full-model-optimisation-of-the]] — 파이프라인 자동 최적화(PSO). ⭐ HbO 단독 block 평균 판정기라 가설 확인 쪽으로 최적화될 위험.
- [[sherafati-2025-a-high-density-diffuse-optical]] — 공개 [[concept-diffuse-optical-tomography|HD-DOT]] 자연 시청 데이터셋(58명). 데이터 품질(pulse SNR)에 따라 ISC 결과가 달라짐.
- [[rahimpour-jounghani-2025-wearable-fnirs-platform-for]] — 가정 자가 착용 fNIRS + 클라우드 dense sampling: 다세션으로 개인 신뢰도 0.25 → 0.92.
- [[kelly-2026-evaluating-the-reliability-of-functional]] — fNIRS 재검사 신뢰도: 개인 활성 ICC 0.13–0.18로 낮고 연결성은 안정. 차이 점수 바이오마커 경고.
- [[wagner-2025-reproducibility-of-fnirs-within]] — 팀 간이 아닌 **개인 내 다세션** 재현성. optode 정합 후 source 공간이 채널보다 재현적이라는 결과가 이 연구의 정합·ROI 권고를 뒷받침.
