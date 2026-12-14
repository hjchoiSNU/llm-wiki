---
title: "Blood–brain barrier shuttle (BBB 셔틀)"
type: concept
created: 2026-07-28
updated: 2026-12-14
---

> [!takeaway] 연구 방향 관점의 핵심
> BBB 셔틀은 뇌혈관 내피의 수송수용체(TfR·CD98hc·IGF-1R)를 "탈취"해 항체·효소·펩타이드를 뇌로 실어 나른다. 다만 위키에 기록된 임상 사례는 **항체·효소 cargo**뿐이다([[dolgin-2026-brain-shuttle-biologics-chart-new]] — tividenofusp alfa=효소 ERT, trontinemab=항체). [[concept-glp-1|GLP-1]]/incretin 펩타이드를 이 RMT 셔틀에 태우는 것은 **아직 위키 안에 데이터가 없는 설계 아이디어**이며, 위키에 있는 뇌투과 설계 GLP-1RA 사례([[du-2026-oral-glp1-receptor-agonist-promotes|OHP2]], 마우스 전임상·임상 미진입)는 RMT가 아니라 **caveolae 수송** 기반이다. 그럼에도 affinity tuning·monovalent shuttle arm·말초(reticulocyte) 독성이라는 설계 원칙은 사용자의 CNS-침투 항비만/신경보호 biologic 설계에 그대로 적용된다.

# Blood–brain barrier shuttle (BBB 셔틀)

## 한 줄 요약
receptor-mediated transcytosis(RMT)를 이용해 대형분자 약물을 혈액뇌장벽 너머로 수송하는 엔지니어링 플랫폼.

## 핵심 내용
- **수송 수용체**: **TfR**(transferrin receptor, 최다 사용), **CD98hc**(덜 degradative·긴 뇌 잔류), **IGF-1R**, insulin receptor, alkaline phosphatase. TfR+CD98hc dual-targeting은 additive 이상.
- **포맷**([[dolgin-2026-brain-shuttle-biologics-chart-new|Dolgin 2026]]): (1) 항체-효소 융합(Trojan horse), (2) Fc-engineered transport vehicle(재사용 모듈), (3) 2+1 bispecific(shuttle arm은 monovalent).
- **설계 원칙**: TfR affinity를 **낮춰** transient engagement로 지속 수송; monovalent로 crosslinking 억제.
- **안전성**: TfR이 reticulocyte에 발현 → 빈혈 등 말초 독성; inverted binding·Fc attenuation으로 완화.
- **임상**: 첫 승인약 tividenofusp alfa(Hunter 증후군), trontinemab(AD, phase III; ARIA 저발생).
- **대사 연결**: GLP-1/GIP 펩타이드·항체 conjugate의 CNS 노출 강화([[concept-glp1-neuroprotection]]·[[liu-2025-gipr-ab-glp-1-peptide]]).
- **경로 구분(중요)**: 위 대사 연결 사례들은 RMT 셔틀이 아니다 — [[liu-2025-gipr-ab-glp-1-peptide]]의 GIPR-Ab/GLP-1 접합체는 **circumventricular organ(CVO: OVLT·SFO·median eminence·AP) 경유로 BBB를 우회**해 검출되었고, [[du-2026-oral-glp1-receptor-agonist-promotes|OHP2]]는 **caveolae 수송**으로 경구 흡수·BBB 투과를 개선한 exendin 계열 펩타이드(마우스 AD 모델, 수컷 한정·임상 미진입)다. 즉 위키에 실물 데이터가 있는 GLP-1 계열의 뇌 접근은 **수송수용체 탈취(RMT)가 아닌 다른 기전**이므로, 두 경로를 구분해 인용할 것.

## 관련 페이지
- [[dolgin-2026-brain-shuttle-biologics-chart-new]] — 산업 동향(근거).
- [[concept-tanycytes]] — median eminence의 자연 펩타이드 관문(대비).
- [[concept-glp1-neuroprotection]] · [[sabbagh-2026-repurposing-glucagon-like-peptide-1]] — CNS 침투 차세대 GLP-1RA.
- [[liu-2025-gipr-ab-glp-1-peptide]] · [[concept-peptide-drug-conjugate]] — 접합·표적 전달.
- [[du-2026-oral-glp1-receptor-agonist-promotes]] — 위키 내 유일한 CNS-침투 GLP-1RA 실물 사례(OHP2, caveolae 수송; 마우스 AD 전임상). RMT 셔틀과 다른 기전.
- [[thorens-2024-building-the-glucagon-like-peptide-1-receptor]] — ⚠️ **대비 서술**: 형광 리간드 근거로 말초 투여 exendin-4·semaglutide가 **hypothalamus·brainstem에 "쉽게 접근(readily access)"**한다고 적는다. 셔틀 없이 닿는 구역(circumventricular organ·tanycyte 경유)과 셔틀이 필요한 심부 구역을 구분해 읽을 것 (Diabetes 2024 Classics).
- [[concept-glp1ra-cns-access]] — **자연 경로**(CVO·tanycyte·BBB 본체의 수용체매개/수동확산·미주 간접) 쪽 hub로, 본 페이지의 공학적 우회와 짝을 이룬다. RMT 셔틀이 **왜 대안으로 필요한가**를 약동학으로 정리한다: 현행 GLP-1RA는 CVO·tanycyte 우회로만 쓰고(Gabery 2020, *JCI Insight* 5:e133429), 아실화 펩타이드는 BBB 본체를 측정 가능하게 통과하지 못한다(Salameh 2020). 접근 요구가 가장 높은 적응증(cortex·hippocampus 신경보호)이 임상에서 실패한 구조도 함께.
- [[west-2025-are-glucagon-like-peptide-1-glp-1-receptor]] — 왜 셔틀이 필요한지의 정량 근거(Neurol Ther 2025, 14편 종합): acylation(albumin 결합)이 혈중 안정성을 얻는 대신 BBB 투과를 희생한다는 설계 trade-off. 본문 데이터(Salameh 2020)에서 liraglutide·semaglutide는 뇌 유입이 측정되지 않고 exendin-4·lixisenatide는 측정된다. ⚠️ 이 리뷰의 **초록**은 "전임상에서 liraglutide·semaglutide·exenatide가 BBB를 통과"라고 요약해 셔틀 전략의 전제("기존 GLP-1RA는 뇌에 못 간다")를 약화시키는 것처럼 읽히지만, **본문**은 아실화 펩타이드에 대해 오히려 그 전제를 지지한다 — 초록이 아니라 본문 수치로 인용할 것. 기준도 다르다: 리뷰가 재는 것은 유입 여부·속도이고, 셔틀·OHP2 노선이 요구하는 것은 **cortex·hippocampus의 치료적 농도**다. 따라서 "침투를 무엇으로 입증할 것인가"(분자 도달·수용체 점유·회로 engagement·행동의 네 층위) 문제를 셔틀 종점 설계에 세워 두는 근거로도 쓸 수 있다.
- [[menegas-2026-gene-therapy-improves-phenotypes-in]] — 전신 정맥 AAV로 뇌에 도달시키는 캡시드 공학(Deverman) 적용 사례
- [[dai-2026-chemogenetic-neuromodulation-for-refractory]] — 반대 전략: BBB를 우회하는 국소 정위 주입(CED + 수술 중 MRI)
