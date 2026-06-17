# 검색용 Read Model / 반정규화

> 장소 원천 데이터와 검색/노출용 데이터를 분리하고, 장소명·카테고리·설명 텍스트를 `search_text`로 반정규화해 키워드 검색에 활용할 수 있는 구조를 설계했습니다.

## 1. 구현 목적

Tour API에서 수집한 장소 원천 데이터는 `places` 테이블에 저장된다. 하지만 사용자가 장소를 검색할 때는 장소명뿐 아니라 카테고리명, 카테고리 설명, 짧은 소개 문구까지 함께 검색 대상이 되어야 한다.

이를 매번 여러 테이블을 조인해 검색하면 검색 조건이 복잡해지고, 검색 대상 텍스트를 관리하기도 어렵다.

그래서 HeatTrip에서는 다음 두 가지 read model을 사용했다.

| 모델 | 목적 |
|---|---|
| `places.search_text` | 검색 전용 텍스트를 모아둔 반정규화 컬럼 |
| `place_trait_snapshots` | CAT3 카테고리별 설명, 태그, 감정 특성을 미리 구성한 조회용 스냅샷 |

관련 코드:

- [Place.java:77-78](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L77-L78)
- [PlaceTraitSnapshot.java:11-44](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/PlaceTraitSnapshot.java#L11-L44)
- [PlaceRepository.java:16-28](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/repository/PlaceRepository.java#L16-L28)

## 2. 원천 데이터와 검색용 데이터 분리

`places`는 Tour API에서 받은 장소 원천 정보를 저장한다.

주요 필드:

- `contentid`
- `title`
- `addr1`, `addr2`
- `mapx`, `mapy`
- `cat1`, `cat2`, `cat3`
- `firstimage`, `firstimage2`
- `createdtime`, `modifiedtime`

관련 코드:

- [Place.java:28-88](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L28-L88)

이 중 검색에 필요한 텍스트를 `search_text` 컬럼에 별도로 구성한다.

```java
@Lob
@Column(name = "search_text", columnDefinition = "LONGTEXT")
private String searchText;
```

관련 코드:

- [Place.searchText](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L77-L78)

## 3. 기본 search_text 구성

장소 저장/수정 시 기본 검색 텍스트는 장소명과 카테고리 코드로 구성된다.

```java
private String buildBaseSearchText() {
    return String.join(" ",
        safeToken(title),
        safeToken(cat1),
        safeToken(cat2),
        safeToken(cat3)
    ).trim();
}
```

이 로직은 `@PrePersist`, `@PreUpdate`에서 실행된다.

관련 코드:

- [Place.java:90-99](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L90-L99)
- [Place.java:101-108](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/Place.java#L101-L108)

## 4. place_trait_snapshots Read Model

`place_trait_snapshots`는 장소 개별 row가 아니라 CAT3 카테고리 단위의 설명/태그/감정 특성을 담는 read model이다.

주요 필드:

- `cat3`
- `cat3Name`
- `pScore`, `aScore`, `dScore`
- `sociality`, `noise`, `crowdness`
- `hashtags`
- `simpleTags`
- `shortDesc1`
- `shortDesc2`
- `snapshotAt`

관련 코드:

- [PlaceTraitSnapshot.java:13-44](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/domain/PlaceTraitSnapshot.java#L13-L44)

이 스냅샷은 장소 검색/목록 조회 시 `places.cat3 = place_trait_snapshots.cat3`로 조인되어 카테고리명과 설명을 함께 제공한다.

관련 코드:

- [ExploreSearchJpaAdapter.java:35-38](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L35-L38)

## 5. Snapshot 생성 흐름

`TraitSnapshotService.rebuildAllSnapshots()`는 현재 `places`에 실제로 존재하는 CAT3 목록을 기준으로 snapshot을 다시 만든다.

```mermaid
flowchart TD
    A[places 전체 조회] --> B[사용 중인 cat3 목록 수집]
    B --> C[기존 place_trait_snapshots 삭제]
    C --> D[cat3별 trait/hashtag/simpleTag/description 조회]
    D --> E[PlaceTraitSnapshot 생성]
    E --> F[snapshotRepo.saveAll]
    F --> G[places.search_text 재생성]
```

관련 코드:

- [TraitSnapshotService.java:44-128](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L44-L128)
- [TraitSnapshotService.java:49-61](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L49-L61)
- [TraitSnapshotService.java:72-88](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L72-L88)
- [TraitSnapshotService.java:106-121](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L106-L121)
- [TraitSnapshotService.java:123-124](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/service/TraitSnapshotService.java#L123-L124)

## 6. search_text 재생성

`search_text`는 `places`와 `place_trait_snapshots`를 조인해 구성한다.

포함되는 텍스트:

- 장소명 `p.title`
- 카테고리 코드 `p.cat1`, `p.cat2`, `p.cat3`
- 카테고리 표시명 `s.cat3name`
- 카테고리 설명 `s.short_desc1`, `s.short_desc2`

```sql
UPDATE places p
LEFT JOIN place_trait_snapshots s ON s.cat3 = p.cat3
SET p.search_text = TRIM(CONCAT_WS(' ',
    NULLIF(TRIM(p.title), ''),
    NULLIF(TRIM(p.cat1), ''),
    NULLIF(TRIM(p.cat2), ''),
    NULLIF(TRIM(p.cat3), ''),
    NULLIF(TRIM(s.cat3name), ''),
    NULLIF(TRIM(s.short_desc1), ''),
    NULLIF(TRIM(s.short_desc2), '')
))
```

관련 코드:

- [PlaceRepository.java:16-28](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/repository/PlaceRepository.java#L16-L28)
- [PlaceRepository.java:32-45](../blob/main/src/main/java/com/heattrip/heat_trip_backend/tour/repository/PlaceRepository.java#L32-L45)

## 7. MySQL FULLTEXT ngram 검색 구조

`search_text` 컬럼에 MySQL FULLTEXT ngram 인덱스를 생성한다.

```sql
CREATE FULLTEXT INDEX ft_places_search_text
  ON places (search_text) WITH PARSER ngram;
```

ngram parser를 사용하는 이유는 한국어 검색에서 공백 단위 token만으로는 검색 품질이 떨어질 수 있기 때문이다.

관련 문서:

- [search_fulltext_mysql.sql:2-27](../blob/main/docs/search_fulltext_mysql.sql#L2-L27)
- [search_fulltext_mysql.sql:21-22](../blob/main/docs/search_fulltext_mysql.sql#L21-L22)

보조 필터를 위해 다음 인덱스도 함께 고려했다.

```sql
CREATE INDEX idx_places_contenttypeid ON places (contenttypeid);
CREATE INDEX idx_places_cat3 ON places (cat3);
CREATE INDEX idx_cat3_category_mapping_category_cat3
  ON cat3_category_mapping (category_id, cat3_code);
```

관련 문서:

- [search_fulltext_mysql.sql:25-27](../blob/main/docs/search_fulltext_mysql.sql#L25-L27)

## 8. 검색 API 구현

검색 API는 `ExploreSearchJpaAdapter`에서 native query로 처리한다.

검색 조건:

- `q`: `search_text` FULLTEXT 검색
- `contentTypeId`: 장소 타입 필터
- `cat3`: CAT3 코드 목록 필터
- `emotionCategoryId`: 감정 카테고리와 CAT3 매핑 기반 필터
- `page`, `size`, `sort`: 페이지네이션 및 정렬

관련 코드:

- [ExploreSearchJpaAdapter.java:31-104](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L31-L104)
- [PlaceSearchCond.java:14-23](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/dto/search/PlaceSearchCond.java#L14-L23)

## 9. FULLTEXT 검색 조건

키워드가 있는 경우 `MATCH ... AGAINST` 조건을 추가한다.

```sql
AND MATCH(p.search_text) AGAINST (:keyword IN BOOLEAN MODE)
```

관련 코드:

- [ExploreSearchJpaAdapter.java:40-43](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L40-L43)

검색어는 Boolean Fulltext 예약 문자를 제거하고 공백을 정리한 뒤 사용한다.

관련 코드:

- [ExploreSearchJpaAdapter.java:22](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L22)
- [ExploreSearchJpaAdapter.java:161-166](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L161-L166)

## 10. 검색 결과에 Snapshot 정보 포함

검색 결과에는 `places` 원천 정보뿐 아니라 `place_trait_snapshots`의 표시 정보도 함께 포함된다.

응답에 포함되는 snapshot 기반 필드:

- `cat3Name`
- `shortDesc1`
- `shortDesc2`

관련 코드:

- [ExploreSearchJpaAdapter.java:67-84](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L67-L84)
- [ExploreSearchJpaAdapter.java:139-157](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L139-L157)

이 구조를 통해 목록/검색 API에서 매번 카테고리 설명을 별도 후처리하지 않고, SQL 조회 결과에서 바로 응답 DTO를 구성할 수 있다.

## 11. 검색 Port / Adapter 분리

검색 기능은 `ExploreSearchPort` 인터페이스를 두고, 현재 구현체로 JPA native query adapter를 사용한다.

관련 코드:

- [ExploreSearchPort.java](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/port/ExploreSearchPort.java)
- [ExploreSearchJpaAdapter.java:20](../blob/main/src/main/java/com/heattrip/heat_trip_backend/explore/adapter/jpa/ExploreSearchJpaAdapter.java#L20)

이 구조는 향후 검색 구현을 MySQL native query에서 Elasticsearch, OpenSearch, QueryDSL 등으로 바꿀 때 service/controller 변경 범위를 줄이기 위한 의도다.

## 12. 이 구현에서 보여줄 수 있는 기술 포인트

- 원천 데이터와 검색/노출용 read model 분리
- `search_text` 반정규화 컬럼 설계
- 장소명, 카테고리 코드, 카테고리명, 설명 텍스트를 검색 대상으로 통합
- `place_trait_snapshots`를 통해 CAT3별 설명/태그 정보를 미리 구성
- MySQL FULLTEXT ngram 검색 구조 설계
- 검색어 정규화 후 `MATCH ... AGAINST` 조건 사용
- content type, cat3, emotion category 필터 조합
- 검색 구현을 `ExploreSearchPort` / `ExploreSearchJpaAdapter`로 분리

## 13. 한계와 개선 방향

현재 문서와 구현은 검색 구조를 설계한 단계이며, 대용량 데이터 기준의 정량적인 성능 검증은 별도로 필요하다.

개선 방향:

- LIKE 검색 대비 FULLTEXT 검색의 EXPLAIN ANALYZE 비교
- 데이터 건수별 p50/p95 응답 시간 측정
- `search_text` 갱신 시점과 snapshot 갱신 시점의 정합성 보완
- 검색어 하이라이팅 추가
- 동의어/오타 보정 사전 추가
- 검색 랭킹 점수 반영
- 필요 시 Elasticsearch/OpenSearch adapter 추가