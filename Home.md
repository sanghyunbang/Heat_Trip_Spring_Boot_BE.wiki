<!-- Home 페이지 -->
# Heat_Trip_Spring_Boot_BE Wiki

HeatTrip 백엔드 구현 기술 문서입니다.  
사용자의 감정 상태 기반 여행지 추천 시스템의 설계와 구현을 정리합니다.

## 목차

| 주제 | 설명 |
|---|---|
| [주제 1. 감정 기반 개인화 추천 로직](주제-1.-감정-기반-개인화-추천-로직) | PAD 감정 모델 기반 장소 랭킹 점수화 로직 |
| [주제 2. LLM 추천 서버 연동](주제-2.-LLM-추천-서버-연동) | LLM 카테고리 추천 결과를 내부 cat3 코드로 변환 후 랭킹 |
| [주제 3. 장소 탐색 API와 페이지네이션](주제-3.-장소-탐색-API와-페이지네이션) | Offset / Cursor Pagination 분리 구현 |
| [주제 4. 검색용 Read Model / 반정규화](주제-4.-검색용-Read-Model-/-반정규화) | search_text 반정규화 및 MySQL FULLTEXT ngram 검색 |
| [주제 5. 외부 API 기반 데이터 파이프라인](주제-5.-외부-API-기반-데이터-파이프라인) | Tour API 수집, Kakao 보강, Trait Snapshot 생성 |
| [주제 6. S3 기반 미디어 업로드](주제-6.-S3-기반-미디어-업로드) | S3 파일 저장과 DB metadata 분리 구조 |
| [주제 7. API Rate Limit](주제-7.-API-Rate-Limit) | bucket 분리 인메모리 rate limit 필터 |
| [주제 8. 운영 관측성](주제-8.-운영-관측성) | AOP 로깅, fingerprint 기반 Slack 알림 |
| [주제 9. 인증 / 보안](주제-9.-인증-/-보안) | OAuth2 + JWT 인증, secret 분리, gitleaks |
| [주제 10. 테스트 / 품질 관리](주제-10.-테스트-/-품질-관리) | 핵심 흐름 단위 테스트, JaCoCo, Qodana |