# API Rate Limit

> 인증, 검색, 추천, 업로드 API별로 bucket을 분리한 인메모리 rate limit 필터를 구현해 기본적인 오남용 방어 로직을 적용했습니다.

## 1. 구현 목적

HeatTrip에는 로그인, 추천, 검색, 피드백, 업로드처럼 반복 호출되기 쉬운 API가 있다. 이런 API는 무제한으로 열어두면 다음 문제가 발생할 수 있다.

- 로그인 API brute force 시도
- 추천/검색 API 과도 호출
- 파일 업로드 남용
- 피드백 API spam
- 외부 API/LLM 연동 비용 증가

이를 막기 위해 `OncePerRequestFilter` 기반의 인메모리 Rate Limit 필터를 구현했다.

관련 코드:

- [ApiRateLimitFilter.java:23-119](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L23-L119)

## 2. 전체 동작 흐름

```mermaid
flowchart TD
    A[HTTP Request] --> B[ApiRateLimitFilter]
    B --> C[요청 path/method 기반 bucket 결정]
    C --> D{rate limit 대상인가?}
    D -- No --> H[다음 필터로 진행]
    D -- Yes --> E[clientIp + bucket 기준 counter key 생성]
    E --> F[현재 time window에서 count 증가]
    F --> G{limit 초과?}
    G -- No --> H[다음 필터로 진행]
    G -- Yes --> I[429 Too Many Requests 응답]
```

관련 코드:

- [ApiRateLimitFilter.java:33-59](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L33-L59)

## 3. Bucket 분리

요청의 HTTP method와 path를 기준으로 rate limit bucket을 분리한다.

| Bucket | 대상 API |
|---|---|
| `login` | `POST /auth/login` |
| `curation` | `/api/curation/**` |
| `search` | `GET /api/explore/places/search` |
| `feedback` | `POST /feedback`, `POST /api/explore/places/{id}/feedback` |
| `upload` | `/media/**`, journey image upload API |

관련 코드:

- [ApiRateLimitFilter.java:62-91](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L62-L91)

이렇게 bucket을 분리한 이유는 API 성격마다 허용 요청 수가 다르기 때문이다. 예를 들어 검색 API는 비교적 많은 호출을 허용할 수 있지만, 로그인과 업로드 API는 더 보수적으로 제한할 수 있다.

## 4. 설정값

Rate limit 설정은 `app.security.rate-limit` 하위 property로 관리한다.

| 설정 | 기본값 | 설명 |
|---|---|---|
| `enabled` | `true` | rate limit 활성화 여부 |
| `ipHeader` | `X-Forwarded-For` | client IP 판단에 사용할 header |
| `windowSeconds` | `60` | time window 길이 |
| `loginMaxRequests` | `10` | 로그인 bucket 제한 |
| `curationMaxRequests` | `30` | 추천 bucket 제한 |
| `uploadMaxRequests` | `20` | 업로드 bucket 제한 |
| `feedbackMaxRequests` | `30` | 피드백 bucket 제한 |
| `searchMaxRequests` | `120` | 검색 bucket 제한 |

관련 코드:

- [PublicSecurityProperties.java:18-26](../blob/main/src/main/java/com/heattrip/heat_trip_backend/config/PublicSecurityProperties.java#L18-L26)
- [application.properties:26-33](../blob/main/src/main/resources/application.properties#L26-L33)

## 5. Client IP 기준 제한

counter key는 다음 형식으로 만든다.

```
{clientIp}|{bucket}
```

예시:

```
203.0.113.10|search
203.0.113.10|login
```

client IP는 설정된 header를 우선 사용한다. 기본값은 `X-Forwarded-For`이고, header가 없으면 `request.getRemoteAddr()`를 사용한다.

관련 코드:

- [ApiRateLimitFilter.java:42-44](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L42-L44)
- [ApiRateLimitFilter.java:94-100](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L94-L100)

## 6. Time Window 계산

현재 구현은 고정 window 방식이다.

```java
long now = Instant.now().getEpochSecond();
long windowSeconds = Math.max(1, props.getRateLimit().getWindowSeconds());
long currentWindow = now / windowSeconds;
```

현재 epoch second를 window 크기로 나눈 값을 현재 window id로 사용한다.

관련 코드:

- [ApiRateLimitFilter.java:41-43](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L41-L43)

## 7. ConcurrentHashMap.compute() 기반 카운터 갱신

카운터 저장소는 인메모리 `ConcurrentHashMap`이다.

```java
private final Map<String, CounterWindow> counters = new ConcurrentHashMap<>();
```

요청이 들어오면 `compute()`로 현재 window의 count를 원자적으로 갱신한다.

```java
CounterWindow result = counters.compute(key, (k, current) -> {
    if (current == null || current.startedAtEpochSecond() != currentWindow) {
        return new CounterWindow(currentWindow, 1);
    }
    return new CounterWindow(current.startedAtEpochSecond(), current.count() + 1);
});
```

구현 포인트:

- 같은 IP + bucket 조합에 대해 count를 증가시킨다.
- window가 바뀌면 count를 1로 초기화한다.
- `ConcurrentHashMap.compute()`를 사용해 단일 JVM 내 concurrent request에서 counter 갱신을 안전하게 처리한다.

관련 코드:

- [ApiRateLimitFilter.java:30](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L30)
- [ApiRateLimitFilter.java:46-51](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L46-L51)

## 8. 초과 시 429 응답

count가 bucket limit을 넘으면 요청을 다음 필터로 넘기지 않고 `429 Too Many Requests`를 반환한다.

```json
{
  "status": 429,
  "error": "Too Many Requests",
  "message": "Rate limit exceeded for bucket: search",
  "windowSeconds": 60,
  "limit": 120
}
```

관련 코드:

- [ApiRateLimitFilter.java:53-56](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L53-L56)
- [ApiRateLimitFilter.java:103-114](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L103-L114)

## 9. 오래된 Counter 정리

window가 지난 counter가 계속 쌓이지 않도록 stale entry를 정리한다.

```java
counters.entrySet().removeIf(
    entry -> entry.getValue().startedAtEpochSecond() + 2 < currentWindow
);
```

관련 코드:

- [ApiRateLimitFilter.java:117-119](../blob/main/src/main/java/com/heattrip/heat_trip_backend/security/ApiRateLimitFilter.java#L117-L119)

## 10. Security Filter Chain 등록

Rate limit 필터는 Spring Security filter chain에 등록된다. JWT 인증 필터보다 앞에 배치되어 인증 처리 전에 기본적인 요청 제한을 수행한다.

```java
http.addFilterBefore(apiRateLimitFilter, JWTAuthenticationFilter.class);
```

관련 코드:

- [SecurityConfig.java:82-83](../blob/main/src/main/java/com/heattrip/heat_trip_backend/config/SecurityConfig.java#L82-L83)

## 11. 이 구현에서 보여줄 수 있는 기술 포인트

- `OncePerRequestFilter` 기반 공통 API 보호
- 로그인, 추천, 검색, 피드백, 업로드 API별 bucket 분리
- IP + bucket 조합 기준 rate limit key 설계
- 고정 window 기반 request count 제한
- `ConcurrentHashMap.compute()`를 사용한 단일 JVM 내 원자적 counter 갱신
- 초과 요청에 대해 429 JSON 응답 반환
- property 기반 limit 값 조정
- JWT 인증 필터보다 앞단에서 요청 오남용 방어

## 12. 한계와 개선 방향

현재 구현은 인메모리 기반이므로 단일 애플리케이션 인스턴스 기준으로 동작한다. 서버가 여러 대로 늘어나면 각 인스턴스가 별도의 counter를 가지므로 전체 트래픽 기준의 전역 rate limit은 보장하지 않는다.

개선 방향:

- Redis 기반 분산 rate limiter로 전환
- fixed window 대신 sliding window 또는 token bucket 적용
- 사용자 ID 기반 rate limit 추가
- IP spoofing 방지를 위한 trusted proxy 설정
- `Retry-After` header 추가
- bucket별 모니터링 지표 수집