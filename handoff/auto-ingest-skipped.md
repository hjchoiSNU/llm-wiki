# 예약 자동 ingest — 건너뛴 파일

CLAUDE.md §5가 관리합니다. 여기 있는 `llm-wiki-raw` 파일은 예약 작업이 다시 시도하지 않습니다. 줄을 지우면 다음 실행에서 재시도합니다. 데스크톱에서 직접 ingest하면 해당 줄을 지워 주세요.

| 파일명 | 날짜 | 사유 |
|---|---|---|
| 2027 Cell Reposrts. Cell-type-resolved spatial mapping of opioid system transcripts across reward- and aversion-related mouse brain regions.pdf | 2026-12-30 | 전문 미확보 — 75MB, Drive 커넥터 `read_file_content`가 빈 문자열 반환(텍스트 추출 실패). 공간전사체 아틀라스라 그림 해석도 필수. 데스크톱 세션에서 직접 읽을 것. |
