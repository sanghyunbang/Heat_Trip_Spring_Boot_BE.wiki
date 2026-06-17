# LLM 추천 서버 연동

> LLM 추천 결과를 그대로 노출하지 않고, 추천된 카테고리 label을 내부 `cat3` 코드로 매핑한 뒤 실제 장소 데이터에 대해 랭킹을 수행하는 구조로 설계했습니다.

## 1. 구현 목적

HeatTrip의 LLM 연동은 LLM이 생성한 문장을 그대로 사용자에게 보여주는 구조가 아니다.

LLM은 사용자의 감정 상태와 여행 목적을 바탕으로 추천 테마, 카테고리 label, 키워드 등을 생성하고, 백엔드는 이 label을 내부 Tour API `cat3` 코드로 변환한다. 이후 변환된 `cat3`를 기반으로 실제 DB에 저장된 장소 후보를 조회하고, 자체 추천 점수화 로직으로 최종 장소 랭킹을 계산한다.

즉, LLM은 추천 방향을 제안하고, 실제 장소 선택과 정렬은 내부 데이터와 랭킹 로직이 담당한다.

관련 코드:

- [CurationRecommendService.recommend:28-97](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L28-L97)
- [ScoringService.rank:55-163](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/ScoringService.java#L55-L163)

## 2. 전체 처리 흐름

```mermaid
flowchart TD
    A[RankRequest 입력] --> B{cat3Filter 존재?}
    B -- Yes --> C[LLM 호출 생략]
    C --> H[ScoringService.rank 실행]
    B -- No --> D[LLM 추천 서버 /recommend 호출]
    D --> E[category_groups에서 label 추출]
    E --> F[Cat3DictionaryService로 label -> cat3 변환]
    F --> G[RankRequest.cat3Filter에 cat3 주입]
    G --> H[ScoringService.rank 실행]
    H --> I[places + llm meta + cat3FromLlm 응답]
```

핵심 포인트:

- 이미 `cat3Filter`가 있으면 LLM 호출을 생략한다.
- LLM 결과의 `category_groups.categories`를 내부 `cat3` 코드로 변환한다.
- 최종 장소 추천은 LLM 응답이 아니라 `ScoringService.rank()` 결과를 사용한다.

관련 코드:

- [CurationRecommendService.java:30-34](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L30-L34)
- [CurationRecommendService.java:38-47](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L38-L47)
- [CurationRecommendService.java:56-63](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L56-L63)
- [CurationRecommendService.java:65-69](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L65-L69)

## 3. LLM 요청 모델

LLM 추천 서버에는 사용자의 감정 상태와 여행 의도를 전달한다.

요청 필드:

- `pleasure`
- `arousal`
- `dominance`
- `energy`
- `social`
- `moodKey`
- `purpose_keywords`
- `notes`

관련 코드:

- [LlmRecommendRequest.kt:5-19](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/dto/LlmRecommendRequest.kt#L5-L19)

`CurationRecommendService`는 기존 추천 요청인 `RankRequest`에서 필요한 값만 뽑아 LLM 전용 DTO로 변환한다.

관련 코드:

- [CurationRecommendService.java:38-47](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L38-L47)

## 4. LLM 응답 모델

LLM 추천 서버는 다음 정보를 반환한다.

| 필드 | 설명 |
|---|---|
| `schema_version` | LLM 응답 스키마 버전 |
| `emotion_diagnosis` | 사용자 감정 상태에 대한 요약 |
| `theme_name` | 추천 테마 이름 |
| `theme_description` | 추천 테마 설명 |
| `category_groups` | 추천 카테고리 label 목록 |
| `activities` | 추천 활동 |
| `keywords` | 추천 키워드 |
| `comfort_letter` | 사용자에게 보여줄 짧은 메시지 |

관련 코드:

- [LlmRecommendResponse.kt:5-43](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/dto/LlmRecommendResponse.kt#L5-L43)

응답 DTO는 snake_case JSON을 Kotlin DTO로 매핑하기 위해 `@JsonProperty`를 사용한다.

관련 테스트:

- [LlmRecommendResponseJsonTest.java:10-55](../blob/main/src/test/java/com/heattrip/heat_trip_backend/curation/dto/LlmRecommendResponseJsonTest.java#L10-L55)

## 5. Port / Adapter 구조

LLM 호출은 서비스 로직에서 WebClient 구현체에 직접 의존하지 않도록 `RecommendationPort`로 분리했다.

관련 코드:

- [RecommendationPort.kt:6-7](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/port/RecommendationPort.kt#L6-L7)
- [OpenAiRecommendationAdapter.kt:17-51](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/adapter/out/OpenAiRecommendationAdapter.kt#L17-L51)

이 구조를 통해 추천 orchestration 로직은 외부 LLM 서버가 OpenAI 기반인지, 별도 FastAPI 서버인지, mock 구현인지 알 필요 없이 `RecommendationPort`만 호출한다.

```java
private final RecommendationPort recommender;
```

관련 코드:

- [CurationRecommendService.java:20-24](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L20-L24)

## 6. WebClient 기반 LLM 호출

`OpenAiRecommendationAdapter`는 `llmWebClient`를 사용해 외부 추천 서버의 `/recommend` 엔드포인트를 호출한다.

구현 내용:

- `POST /recommend`
- JSON request/response
- 4xx/5xx 상태 코드 로깅
- 응답 body를 `LlmRecommendResponse`로 역직렬화
- 180초 timeout
- 5xx 계열 장애에 대해 backoff retry

관련 코드:

- [OpenAiRecommendationAdapter.kt:27-40](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/adapter/out/OpenAiRecommendationAdapter.kt#L27-L40)
- [OpenAiRecommendationAdapter.kt:41](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/adapter/out/OpenAiRecommendationAdapter.kt#L41)
- [OpenAiRecommendationAdapter.kt:42-46](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/adapter/out/OpenAiRecommendationAdapter.kt#L42-L46)

## 7. LLM label을 내부 cat3 코드로 변환

LLM은 `"healing"`, `"quiet"` 같은 사람이 이해하기 쉬운 category label을 반환한다. 하지만 실제 장소 데이터는 Tour API의 `cat3` 코드로 분류되어 있으므로, label을 내부 `cat3` 코드로 변환해야 한다.

이 역할은 `Cat3DictionaryService`가 담당한다.

관련 코드:

- [Cat3DictionaryService.java:27-151](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/Cat3DictionaryService.java#L27-L151)
- [Cat3DictionaryService.java:134-146](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/Cat3DictionaryService.java#L134-L146)

`Cat3DictionaryService`는 DB와 CSV에서 label-code 매핑을 로드하고, 메모리 Map에 캐싱한다.

관련 코드:

- [Cat3DictionaryService.java:38-42](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/Cat3DictionaryService.java#L38-L42)
- [PlaceTraitRepository.java:36](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/repository/PlaceTraitRepository.java#L36)
- [Cat3DictionaryService.java:32-36](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/Cat3DictionaryService.java#L32-L36)

## 8. 최종 응답 구조

최종 응답은 세 가지 정보를 함께 반환한다.

| 필드 | 설명 |
|---|---|
| `places` | 내부 랭킹 로직으로 계산된 실제 장소 추천 결과 |
| `llm` | LLM이 생성한 테마, 활동, 키워드 등 메타 정보 |
| `cat3FromLlm` | LLM label에서 변환된 내부 CAT3 코드 목록 |

관련 코드:

- [RecommendResultDto.kt:5-33](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/dto/RecommendResultDto.kt#L5-L33)
- [CurationRecommendService.java:75-97](../blob/main/src/main/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendService.java#L75-L97)

## 9. 테스트

### 9.1 cat3Filter가 있으면 LLM 호출 생략

클라이언트가 이미 `cat3Filter`를 전달한 경우, LLM을 호출하지 않고 바로 `ScoringService.rank()`를 수행하는지 검증한다.

관련 코드:

- [CurationRecommendServiceTest.java:45-58](../blob/main/src/test/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendServiceTest.java#L45-L58)

### 9.2 LLM 결과를 cat3로 변환 후 랭킹

LLM이 반환한 label을 `Cat3DictionaryService`로 CAT3 코드로 변환하고, 변환된 값을 `RankRequest.cat3Filter`에 주입한 뒤 랭킹하는지 검증한다.

관련 코드:

- [CurationRecommendServiceTest.java:63-103](../blob/main/src/test/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendServiceTest.java#L63-L103)

### 9.3 LLM 응답이 null이면 실패 처리

LLM 응답이 null이면 추천 계약이 깨진 것으로 보고 즉시 예외를 발생시킨다.

관련 코드:

- [CurationRecommendServiceTest.java:108-113](../blob/main/src/test/java/com/heattrip/heat_trip_backend/curation/service/CurationRecommendServiceTest.java#L108-L113)

### 9.4 snake_case 응답 역직렬화 테스트

LLM 서버가 반환하는 snake_case JSON을 Kotlin DTO로 정상 역직렬화하는지 검증한다.

관련 코드:

- [LlmRecommendResponseJsonTest.java:10-55](../blob/main/src/test/java/com/heattrip/heat_trip_backend/curation/dto/LlmRecommendResponseJsonTest.java#L10-L55)

## 10. 이 구현에서 보여줄 수 있는 기술 포인트

- 외부 LLM 서버 호출을 Port / Adapter 구조로 분리
- LLM 추천 결과를 그대로 노출하지 않고 내부 데이터 모델로 변환
- 자연어 category label을 Tour API `cat3` 코드로 매핑
- LLM 추천 방향과 내부 장소 랭킹 로직의 책임 분리
- WebClient 기반 timeout/retry 처리
- LLM 응답 JSON 역직렬화 테스트
- LLM 호출 생략 조건과 `cat3` 변환 흐름에 대한 단위 테스트

## 11. 한계와 개선 방향

현재 구조는 LLM 서버가 반환한 category label을 내부 dictionary로 매핑하는 방식이다. 따라서 LLM이 dictionary에 없는 label을 반환하면 추천 후보가 줄어들 수 있다.

개선 방향:

- LLM category label schema를 더 엄격히 제한
- `cat3` 매핑 실패 label에 대한 fallback 전략 추가
- LLM 호출 실패 시 기본 추천 또는 인기 추천 fallback 제공
- WebClient 호출에 circuit breaker 적용
- LLM 요청/응답 로그를 별도 audit table에 저장