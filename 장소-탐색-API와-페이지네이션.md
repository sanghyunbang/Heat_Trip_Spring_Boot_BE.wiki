# 장소 탐색 API와 페이지네이션

> 장소 탐색 API에서 일반 목록 조회와 무한 스크롤의 요구사항을 분리해 Offset Pagination과 Cursor Pagination을 각각 구현했습니다. Cursor 방식은 `createdtime`과 `contentid`를 복합 정렬 키로 사용해 안정적인 다음 페이지 조회가 가능하도록 했습니다.

## 1. 구현 목적

장소 탐색 API는 두 가지 조회 요구사항을 가진다.

1. 일반 목록 조회
   - 사용자가 특정 페이지 번호로 이동할 수 있어야 한다.
   - 전체 개수, 현재 페이지, 마지막 페이지 여부 같은 메타 정보가 필요하다.

2. 무한 스크롤 조회
   - 다음 페이지를 계속 이어 받아야 한다.
   - 전체 개수보다 다음 데이터가 있는지가 더 중요하다.
   - 깊은 페이지로 갈수록 커지는 OFFSET 비용을 줄이는 구조가 필요하다.

그래서 HeatTrip에서는 일반 목록 조회와 무한 스크롤 조회를 분리했다.

| API | 방식 | 용도 |
|---|---|---|
| `GET /api/explore/places` | Offset Pagination | 일반 목록, 페이지 번호 기반 조회 |
| `GET /api/explore/places/scroll` | Cursor Pagination | 무한 스크롤, 다음 페이지 이어받기 |

관련 코드:

- [ExploreController.java:75-96](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/web/ExploreController.java#L75-L96)
- [ExploreController.java:102-124](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/web/ExploreController.java#L102-L124)
- [ExploreService.java:101-116](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L101-L116)
- [ExploreService.java:136-195](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L136-L195)

## 2. Offset Pagination

일반 장소 목록 조회는 `page`, `size` 기반의 Offset Pagination을 사용한다.

요청 예시:

```
GET /api/explore/places?page=0&size=20&areacode=1&cat3=A01010100
```

응답은 `PageResponse` 형태로 내려간다.

```json
{
  "content": [
    {
      "contentid": 3386455,
      "title": "장소명",
      "firstimage": "https://..."
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1234,
  "last": false
}
```

관련 코드:

- [PageResponse.java:34-56](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/dto/PageResponse.java#L34-L56)

## 3. Offset Pagination 구현

서비스 계층에서는 요청받은 `page`, `size`를 보정한 뒤 `PageRequest`를 생성한다.

```java
int safeSize = Math.max(1, Math.min(size, 100));
var sort = Sort.by(
    Sort.Order.desc("createdtime"),
    Sort.Order.desc("contentid")
);
var pageable = PageRequest.of(Math.max(page, 0), safeSize, sort);
```

구현 포인트:

- `size`는 1 이상 100 이하로 제한한다.
- `page`는 최소 0으로 보정한다.
- 정렬 기준은 `createdtime DESC`, `contentid DESC`이다.
- `contentid`를 보조 정렬 키로 사용해 같은 생성 시각을 가진 장소들의 순서를 안정화한다.

관련 코드:

- [ExploreService.java:101-116](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L101-L116)

## 4. Offset 조회 Repository

Offset 조회는 `ExplorePlaceRepository.findSummaries()`에서 처리한다.

JPQL의 DTO 생성자 표현식을 사용해 `Place` 엔티티 전체가 아니라 목록에 필요한 필드만 `PlaceSummaryDto`로 조회한다.

```sql
SELECT NEW com.heattrip.heat_trip_backend.explore.dto.PlaceSummaryDto(
    p.contentid, p.title, p.firstimage, p.areacode, p.sigungucode, p.createdtime
)
FROM Place p
WHERE ...
ORDER BY p.createdtime DESC, p.contentid DESC
```

관련 코드:

- [ExplorePlaceRepository.java:36-46](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/repository/ExplorePlaceRepository.java#L36-L46)
- [ExplorePlaceRepository.java:70-76](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/repository/ExplorePlaceRepository.java#L70-L76)

`Page<PlaceSummaryDto>`를 반환하기 때문에 Spring Data JPA가 count 쿼리를 함께 수행하고, 이 값을 `PageResponse.totalElements`로 내려준다.

관련 코드:

- [PageResponse.java:52](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/dto/PageResponse.java#L52)

## 5. Cursor Pagination

무한 스크롤 API는 Cursor Pagination을 사용한다.

첫 페이지 요청:

```
GET /api/explore/places/scroll?size=20
```

다음 페이지 요청:

```
GET /api/explore/places/scroll?size=20&cursor=MTcyMDAwMDAwMDAwMDozMzg2NDU1
```

응답은 `CursorPageResponse` 형태로 내려간다.

```json
{
  "items": [
    {
      "contentid": 3386455,
      "title": "장소명"
    }
  ],
  "nextCursor": "MTcyMDAwMDAwMDAwMDozMzg2NDU1",
  "hasNext": true
}
```

관련 코드:

- [CursorPageResponse.java:16-19](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/dto/CursorPageResponse.java#L16-L19)

## 6. Cursor Token 설계

Cursor token은 마지막으로 조회한 행의 정렬 키를 기반으로 만든다.

포맷:

```
Base64URL("epochMillis:contentid")
```

예시:

```
1720000000000:3386455
```

이 값을 Base64 URL-safe 문자열로 인코딩해 클라이언트에 전달한다.

관련 코드:

- [ExploreService.java:141-155](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L141-L155)
- [ExploreService.java:176-191](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L176-L191)

## 7. Keyset 조건

Cursor Pagination은 `createdtime DESC`, `contentid DESC` 정렬을 기준으로 다음 페이지를 조회한다.

이전 페이지의 마지막 행이 `(afterCreated, afterId)`라면, 다음 페이지는 그보다 뒤에 오는 데이터만 조회한다.

```sql
AND (
  :afterCreated IS NULL
  OR p.createdtime < :afterCreated
  OR (p.createdtime = :afterCreated AND p.contentid < :afterId)
)
ORDER BY p.createdtime DESC, p.contentid DESC
```

이 조건의 의미:

- 첫 페이지는 `afterCreated`가 null이므로 최신순으로 시작한다.
- 다음 페이지부터는 이전 마지막 `createdtime`보다 더 과거 데이터를 가져온다.
- `createdtime`이 같은 경우 `contentid`를 보조 키로 사용해 순서를 안정화한다.

관련 코드:

- [PlaceQueryRepository.java:61-68](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/repository/PlaceQueryRepository.java#L61-L68)
- [PlaceQueryRepository.java:71-79](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/repository/PlaceQueryRepository.java#L71-L79)

## 8. size + 1 조회로 hasNext 판단

무한 스크롤에서는 전체 개수 count가 필요하지 않다. 대신 요청 `size`보다 하나 더 조회해서 다음 페이지 존재 여부를 판단한다.

```java
int safeSize = Math.max(1, Math.min(size, 100));
int sizePlusOne = safeSize + 1;

var pageable = PageRequest.of(0, sizePlusOne);
List<PlaceSummaryProjection> rows = cursorRepo.findNextByCursor(...);

boolean hasNext = rows.size() > safeSize;
var slice = rows.stream().limit(safeSize).toList();
```

구현 포인트:

- `size + 1`개를 조회한다.
- 조회 결과가 `size`보다 많으면 `hasNext = true`이다.
- 실제 응답에는 `size`개만 내려준다.
- count 쿼리 없이 다음 페이지 존재 여부를 판단한다.

관련 코드:

- [ExploreService.java:136-167](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L136-L167)
- [ExploreService.java:170-173](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/service/ExploreService.java#L170-L173)

## 9. Projection 기반 조회

Cursor 조회는 native query 결과를 `PlaceSummaryProjection`으로 받는다. 엔티티 전체를 로딩하지 않고 목록 화면에 필요한 필드만 조회하기 위한 구조다.

Projection에서 중요한 필드:

- `contentid`: cursor 보조 정렬 키
- `createdtime`: cursor 기준 정렬 키
- `title`, `firstimage`, `addr1`, `addr2`: 목록 표시 정보
- `cat3`, `cat3Name`, `shortDesc1`, `shortDesc2`: 장소 카테고리/설명 정보

관련 코드:

- [PlaceSummaryProjection.java:24-50](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/repository/PlaceSummaryProjection.java#L24-L50)
- [PlaceQueryRepository.java:31-58](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/repository/PlaceQueryRepository.java#L31-L58)

## 10. Offset과 Cursor를 분리한 이유

| 항목 | Offset Pagination | Cursor Pagination |
|---|---|---|
| 요청 방식 | `page`, `size` | `cursor`, `size` |
| 응답 메타 | 전체 개수, 현재 페이지, 마지막 페이지 여부 | 다음 cursor, 다음 페이지 존재 여부 |
| 장점 | 특정 페이지 이동이 쉬움 | 무한 스크롤에 적합 |
| 단점 | 깊은 페이지에서 OFFSET 비용 증가 | 임의 페이지 점프가 어려움 |
| 사용 위치 | 일반 목록 조회 | 무한 스크롤 조회 |

이 프로젝트에서는 두 방식을 하나로 합치지 않고 API를 분리했다.

관련 코드:

- [ExploreController.java:75-96](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/web/ExploreController.java#L75-L96)
- [ExploreController.java:102-124](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/web/ExploreController.java#L102-L124)

## 11. 이 구현에서 보여줄 수 있는 기술 포인트

- 일반 목록과 무한 스크롤의 조회 요구사항 분리
- Offset Pagination과 Cursor Pagination을 각각 별도 API로 구현
- `createdtime` + `contentid` 복합 정렬 키 기반 keyset pagination
- Base64 cursor token 설계
- `size + 1` 조회로 count 없이 `hasNext` 판단
- Projection 기반 목록 조회
- `size` 상한 제한으로 과도한 요청 방지
- `createdtime`이 같은 데이터에 대해 `contentid` 보조 정렬 키 사용

## 12. 한계와 개선 방향

현재 Cursor Pagination은 `createdtime DESC`, `contentid DESC` 기준으로 동작한다. 따라서 정렬 기준이 바뀌면 cursor 포맷과 keyset 조건도 함께 바뀌어야 한다.

개선 방향:

- cursor token에 정렬 기준 버전 포함
- cursor 변조 방지를 위한 서명 추가
- 잘못된 cursor 요청에 대한 명시적 에러 응답
- cursor pagination 통합 테스트 추가
- 대용량 데이터 기준 EXPLAIN 분석 및 인덱스 검증