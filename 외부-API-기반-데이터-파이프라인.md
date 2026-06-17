# 외부 API 기반 데이터 파이프라인

> Tour API 기반 장소 데이터를 저장하고, Kakao Local API를 통해 장소 정보를 보강했습니다. 외부 데이터의 길이, null, 형식 차이를 고려해 저장 전 정제 로직을 적용했습니다.

## 1. 구현 목적

HeatTrip은 자체적으로 장소 데이터를 직접 생성하지 않고, 외부 API에서 수집한 장소 데이터를 기반으로 탐색/추천 기능을 제공한다.

데이터 파이프라인은 크게 다섯 단계로 구성된다.

1. Tour API에서 지역별 장소 데이터 수집
2. 수집한 JSON을 DTO로 파싱
3. DTO를 `Place` 엔티티로 변환하고 DB에 batch 저장
4. Kakao Local API를 통해 장소 URL과 좌표를 보강
5. CAT3 기준으로 장소 trait snapshot과 검색용 `search_text` 재구성

```mermaid
flowchart TD
    A[Tour API areaBasedList2] --> B[JSON 파싱]
    B --> C[PlaceItemDto]
    C --> D[Place Entity 변환]
    D --> E[places batch 저장]
    E --> F[Kakao Local keyword search]
    F --> G[place_kakao_links 저장]
    E --> H[CAT3 trait snapshot 생성]
    H --> I[places.search_text 갱신]
```

## 2. Tour API 장소 데이터 수집

Tour API 호출은 `TourApiClient`가 담당한다.

사용 API:

- `/areaBasedList2`
- 지역 코드 `areaCode`
- 페이지 번호 `pageNo`
- 페이지 크기 `numOfRows`
- 응답 형식 `_type=json`

관련 코드:

- [TourApiClient.java:9-37](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TourApiClient.java#L9-L37)
- [TourApiClient.java:23-37](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TourApiClient.java#L23-L37)

## 3. 지역별 전체 수집 흐름

`PlaceImportService`는 미리 정의한 지역 코드 목록을 순회하면서 Tour API 데이터를 수집한다.

지역 코드:

```java
private static final List<Integer> AREAS =
    List.of(1,2,3,4,5,6,7,8,31,32,33,34,35,36,37,38,39);
```

처리 방식:

- 지역별로 `pageNo=1`부터 시작
- 한 페이지에 `numOfRows=1000`개 요청
- 응답 item이 없으면 종료
- 마지막 페이지는 `items.size() < numOfRows`로 판단
- DTO 변환 후 batch 저장

관련 코드:

- [PlaceImportService.java:26-31](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/PlaceImportService.java#L26-L31)
- [PlaceImportService.java:34-63](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/PlaceImportService.java#L34-L63)

## 4. JSON 파싱과 DTO 변환

Tour API 응답은 `ObjectMapper`로 파싱한다.

```java
JsonNode items = objectMapper.readTree(json)
    .path("response").path("body").path("items").path("item");
```

각 item은 `PlaceItemDto`로 변환한다.

```java
dtos.add(objectMapper.treeToValue(n, PlaceItemDto.class));
```

관련 코드:

- [PlaceImportService.java:40-51](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/PlaceImportService.java#L40-L51)

## 5. DTO → Entity 매핑

외부 API 응답 DTO는 DB 엔티티와 분리했다. `PlaceMapper.toEntity()`에서 Tour API DTO를 `Place` 엔티티로 변환한다.

매핑되는 주요 필드:

- `contentid`
- `title`
- `addr1`, `addr2`
- `zipcode`
- `mapx`, `mapy`
- `firstimage`, `firstimage2`
- `cat1`, `cat2`, `cat3`
- `areacode`, `sigungucode`
- `tel`
- `contenttypeid`
- `createdtime`, `modifiedtime`

관련 코드:

- [PlaceMapper.java:29-56](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/mapper/PlaceMapper.java#L29-L56)

## 6. Batch 저장

장소 데이터는 한 번에 모두 저장하지 않고 batch 단위로 나누어 저장한다.

```java
placeService.saveInBatches(entities, 200);
```

`PlaceService.saveInBatches()`는 지정한 batch size만큼 잘라 `saveAll()` 후 `flush()`를 수행한다.

관련 코드:

- [PlaceImportService.java:56-59](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/PlaceImportService.java#L56-L59)
- [PlaceService.java:25-33](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/PlaceService.java#L25-L33)

`Place.contentid`가 PK이므로 같은 `contentid`가 다시 들어오면 JPA 저장 흐름에서 기존 row 갱신 대상으로 취급될 수 있다.

관련 코드:

- [Place.java:28-37](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L28-L37)

## 7. 외부 데이터 정제

외부 API 데이터는 길이가 DB 컬럼 제한을 넘거나 전화번호 형식이 일정하지 않을 수 있다. 이를 위해 `Place` 엔티티 저장 전 `@PrePersist`, `@PreUpdate`에서 정제 로직을 실행한다.

정제 대상:

- 전화번호 `tel`
- 장소명 `title`
- 주소 `addr1`, `addr2`
- 우편번호 `zipcode`
- 검색용 텍스트 `searchText`

관련 코드:

- [Place.java:31-34](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L31-L34)
- [Place.java:90-99](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L90-L99)

`Sanitizers`는 문자열 길이 자르기와 전화번호 문자 정제를 담당한다.

관련 코드:

- [Sanitizers.java:7-10](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/util/Sanitizers.java#L7-L10)
- [Sanitizers.java:14-21](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/util/Sanitizers.java#L14-L21)

## 8. Kakao Local API 기반 장소 정보 보강

Tour API 데이터만으로는 Kakao 장소 상세 URL이 없으므로, Kakao Local keyword search API를 통해 장소 정보를 보강한다.

Kakao 호출 파라미터:

- `query`: 장소명
- `x`: 경도
- `y`: 위도
- `radius`: 검색 반경
- `size`: 15
- `sort`: `distance` 또는 `accuracy`

관련 코드:

- [KakaoLocalClient.java:48-63](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/client/KakaoLocalClient.java#L48-L63)

## 9. Kakao Backfill 실행 구조

Kakao 보강은 `KakaoLinkBackfillRunner`를 통해 실행된다. `backfill.kakao.enabled=true`일 때만 실행되도록 조건부 runner로 구성했다.

관련 코드:

- [KakaoLinkBackfillRunner.java:15-25](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/runner/KakaoLinkBackfillRunner.java#L15-L25)

`KakaoLinkBackfillService`는 다음 모드를 지원한다.

| 설정 | 설명 |
|---|---|
| `backfill.kakao.only-contentid` | 특정 장소 1건만 보강 |
| `backfill.kakao.sample-size` | 앞에서 N건만 샘플 보강 |
| `backfill.kakao.page-size` | `places` 조회 page size |
| `backfill.kakao.delay-ms` | Kakao API 호출 간 지연 시간 |
| `backfill.kakao.max-distance-m` | Tour 좌표와 Kakao 좌표 간 허용 거리 |

관련 코드:

- [KakaoLinkBackfillService.java:27-41](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L27-L41)
- [KakaoLinkBackfillService.java:44-74](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L44-L74)

## 10. Kakao 매칭 로직

각 장소에 대해 다음 흐름으로 Kakao 장소 링크를 생성한다.

1. 이미 `place_kakao_links`에 저장된 장소면 skip
2. 장소명이 비어 있으면 실패 row 저장
3. Tour API의 좌표를 기준으로 Kakao keyword search 호출
4. 첫 번째 검색 결과를 후보로 선택
5. Kakao 좌표와 Tour 좌표 간 거리를 계산
6. 허용 거리 이내이면 `placeUrl`, `kakaoMapx`, `kakaoMapy` 저장
7. 허용 거리 밖이면 URL 없이 row 저장

관련 코드:

- [KakaoLinkBackfillService.java:97-134](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L97-L134)
- [KakaoLinkBackfillService.java:100](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L100)
- [KakaoLinkBackfillService.java:114-115](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L114-L115)
- [KakaoLinkBackfillService.java:125-127](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L125-L127)
- [KakaoLinkBackfillService.java:134](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/KakaoLinkBackfillService.java#L134)

거리 계산은 Haversine 공식을 사용한다.

관련 코드:

- [GeoUtils.java:3-14](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/service/GeoUtils.java#L3-L14)

## 11. Kakao 보강 결과 저장 모델

Kakao 보강 결과는 `place_kakao_links` 테이블에 저장된다.

저장 필드:

- `id`: `places.contentid`
- `title`
- `placeUrl`
- `kakaoMapx`
- `kakaoMapy`
- `created`

관련 코드:

- [PlaceKakaoLink.java:9-35](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/entity/PlaceKakaoLink.java#L9-L35)

매칭 실패 시에도 `placeUrl`, `kakaoMapx`, `kakaoMapy`를 null로 두고 row를 저장할 수 있도록 설계했다. 이를 통해 다음 실행에서 같은 장소를 반복 호출하지 않도록 제어할 수 있다.

## 12. Kakao 응답 DTO 방어적 매핑

Kakao API 응답은 필요한 필드만 매핑하고, 알 수 없는 필드는 무시한다.

```java
@JsonIgnoreProperties(ignoreUnknown = true)
```

좌표 `x`, `y`는 문자열로 받은 뒤 필요한 시점에 `Double`로 변환한다. 외부 API가 좌표를 문자열로 내려주는 경우 전체 역직렬화 실패를 줄이기 위한 방식이다.

관련 코드:

- [KakaoKeywordResponse.java:11-44](../blob/main/src/main/java/com/heattrip/heat_trip_backend/kakao/dto/KakaoKeywordResponse.java#L11-L44)

## 13. CAT3 기반 Trait Snapshot 생성

Tour API로 수집된 장소는 `cat3` 카테고리 코드를 가진다. 이 `cat3`를 기준으로 카테고리 설명, 태그, 감정 특성을 묶은 `place_trait_snapshots`를 생성한다.

처리 흐름:

1. 현재 `places`에 존재하는 `cat3` 목록 수집
2. 기존 snapshot 삭제
3. `cat3`별 trait, hashtag, simple tag, description 조회
4. `PlaceTraitSnapshot` 생성
5. snapshot 저장
6. `places.search_text` 재생성

관련 코드:

- [TraitSnapshotService.java:44-128](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L44-L128)
- [TraitSnapshotService.java:49-61](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L49-L61)
- [TraitSnapshotService.java:72-88](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L72-L88)
- [TraitSnapshotService.java:106-121](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L106-L121)
- [TraitSnapshotService.java:123-124](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L123-L124)

## 14. 이 구현에서 보여줄 수 있는 기술 포인트

- Tour API 기반 지역별 장소 데이터 수집
- 외부 API JSON 응답을 DTO로 파싱 후 엔티티로 변환
- batch 단위 저장으로 대량 저장 흐름 구성
- 외부 데이터의 길이 초과, null, 전화번호 형식 차이를 저장 전 정제
- Kakao Local API를 이용한 장소 URL/좌표 보강
- 좌표 거리 검증으로 잘못된 Kakao 매칭 결과 필터링
- 조건부 runner를 통한 backfill 실행 제어
- `cat3` 기반 trait snapshot 생성
- snapshot 생성 후 검색용 `search_text` 재구성

## 15. 한계와 개선 방향

현재 파이프라인은 기본적인 수집/저장/보강 흐름을 구현한 상태이며, 운영 수준의 데이터 파이프라인으로 보려면 추가 보완이 필요하다.

개선 방향:

- Tour API 호출 실패 시 retry/backoff 적용
- Kakao API quota 초과 대응
- import/backfill 실행 이력 테이블 추가
- 실패한 row만 재처리하는 retry job 추가
- `saveAll` + `flush` 방식 대신 대량 upsert native query 도입 검토
- 수집 데이터 품질 검증 리포트 추가
- 외부 API 응답 변경에 대비한 contract test 추가