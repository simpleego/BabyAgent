# 정책 데이터 스키마

| 필드 | 설명 |
|---|---|
| `policy_id` | 단계가 바뀌어도 유지할 고유 식별자 |
| `policy_name` | 안내서에 표시된 정책명 |
| `region_level` | `national`, `province`, `city_county` 중 하나 |
| `region_name` | 정책 적용 지역 |
| `life_stage` | 임신준비, 출산지원, 출산이후, 보육비, 돌봄 등 |
| `target_summary` | 지원 대상 요약 |
| `benefit_summary` | 지원 내용 요약 |
| `application_method` | 신청 경로와 기한 |
| `contact` | 문의 기관·전화·웹사이트 |
| `eligibility_rules` | 검색과 조건 판정에 사용할 구조화 전 단계 규칙 |
| `keywords` | 동의어와 사용자 표현을 포함한 검색어 |
| `source_document` | 근거 문서 파일명 |
| `source_page` | 안내서 인쇄 페이지 번호 |
| `last_verified_at` | 원문 대조일, ISO 날짜 |
| `notes` | 예외, 유의사항, 데이터 품질 메모 |

CSV에서는 `eligibility_rules`와 `keywords`를 `|`로 구분한다. JSON에서는 두 필드를
문자열 배열로 저장한다. 향후 RAG용 원문 청크는 별도 파일로 관리하며 이 정형 데이터에
원문 전체를 복제하지 않는다.
