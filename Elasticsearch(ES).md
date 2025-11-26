# Elasticsearch(ES)

---

## 0)

* ES에 존재하던 인덱스 `nhnacademy_books`를 복제(reindex) 해서 `trillion_books`를 만들었고,
* **태그/리뷰요약/인기도/평점/리뷰수** 같은 요구사항을 반영하기 위해 우리 인덱스에만 필드 추가해서 검색/정렬을 ES에서 처리한다.

---

## 1) ES가 우리 시스템에서 하는 일

### 1.1 역할

* **키워드 검색(가중치 적용)**: 제목/저자/태그/ISBN/출판사/본문/리뷰요약에 가중치(Boost)를 주어 `_score`를 만들고 랭킹을 만든다.
* **정렬(Sort)**: 신상품/최저가/최고가/인기도/평점/리뷰수 같은 정렬 옵션을 ES에서 처리한다.

### 1.2 전체 흐름

1. (사용자 요청) `/api/books/search?query=...&sort=...`
2. (Search 서비스) ES에 `_search` 요청(가중치 + 정렬)
3. (응답) 페이지네이션 결과 반환

---

## 2) 인덱스 전략(왜 `trillion_books`를 만들어서 사용하는지)

### 2.1 공용 인덱스를 직접 수정하면 안 되는 이유

* 기존 인덱스는 매핑/필드 변경은 다른 팀에 영향(쿼리 실패, 정렬 오류, 비용 증가 등)을 줄 수 있음
* ES 매핑은 일단 만들어지면 되돌리기 어렵기 때문

### 2.2 우리 인덱스

* 원본: `nhnacademy_books` (읽기 전용처럼 사용)
* 새로 만든 인덱스: `trillion_books` (우리가 마음대로 수정/업데이트 가능)

---

## 3) 데이터 모델(필드 설계)

### 3.1 기존 주요 필드

* `metadata.title`(text) / `title`(text)
* `metadata.author`(text) / `authorName`(text)
* `metadata.publisher`(text) / `publisherName`(text)
* `metadata.isbn`(text+keyword) / `isbn`(keyword)
* `metadata.content`(text) / `bookContent`(text)
* `metadata.price`(long)
* `metadata.editionPublishDate`(date)
* `embeddingVector`(dense_vector)

> 주의: 같은 의미의 값이 **top-level**과 **metadata 객체**에 동시에 있을 수 있음. 검색 쿼리는 둘 다 target에 넣어 유실을 막는다.

### 3.2 우리가 추가(또는 사용할) 필드

#### 검색 가중치용(스코어링)

* `metadata.tags` (text, + keyword subfield 권장)
* `metadata.reviewSummary` (text)

#### 정렬용(숫자 필드)

* `popularityScore` (float)
* `ratingAvg` (float)
* `ratingCount` (integer)  ← “평점 100건 이상” 조건 필터링에 사용
* `reviewCount` (integer)

---

## 4) 검색 가중치(Boost) 정책

요구사항(예시):

* 제목 100
* 저자 90
* 태그 80
* ISBN 70
* 출판사 60
* 설명/본문 50
* 리뷰요약 40

### 4.1 ES Query 방식

* `multi_match` + `best_fields` + `operator: and`
* fields에 `^가중치` 적용

예시(개념):

```json
{
  "query": {
    "multi_match": {
      "query": "한강",
      "type": "best_fields",
      "operator": "and",
      "fields": [
        "metadata.title^100",
        "title^100",
        "metadata.author^90",
        "authorName^90",
        "metadata.tags^80",
        "metadata.isbn^70",
        "isbn^70",
        "metadata.publisher^60",
        "publisherName^60",
        "metadata.content^50",
        "bookContent^50",
        "metadata.reviewSummary^40"
      ]
    }
  }
}
```

---

## 5) 정렬(Sort) 정책

* `RELEVANCE`: 기본 `_score desc`
* `NEW`: `metadata.editionPublishDate desc`
* `LOW_PRICE`: `metadata.price asc` (가격 정보가 없으면 뒤로 보냄)
* `HIGH_PRICE`: `metadata.price desc` (가격 정보가 없으면 뒤로 보냄)
* `POPULARITY`: `popularityScore desc` 
* `RATING`: `ratingAvg desc` + (조건) `ratingCount >= 100`
* `REVIEW_COUNT`: `reviewCount desc`

### 5.1 평점 정렬(조건 포함) 예시

```json
{
  "query": {
    "bool": {
      "must": {
        "multi_match": { "query": "한강", "fields": ["metadata.title^100", "metadata.author^90"] }
      },
      "filter": [
        { "range": { "ratingCount": { "gte": 100 } } }
      ]
    }
  },
  "sort": [
    { "ratingAvg": { "order": "desc", "missing": "_last" } },
    { "_score": { "order": "desc" } }
  ]
}
```

---

## 6) API 

### 6.1 검색 API

* `GET /api/books/search`

Query Params:

* `query` (필수) : 검색어
* `page` (기본 0)
* `size` (기본 10, max 50)
* `sort` (기본 RELEVANCE)

  * `RELEVANCE | NEW | LOW_PRICE | HIGH_PRICE | POPULARITY | RATING | REVIEW_COUNT`

예시:

* `/api/books/search?query=한강&page=0&size=10&sort=HIGH_PRICE`

---

## 7) Spring 설정(환경변수로 관리)

### 7.1 application.yml

```yaml
elasticsearch:
  host: ${ES_HOST}
  port: ${ES_PORT}
  username: ${ES_USERNAME:}
  password: ${ES_PASSWORD:}
  index:
    book: ${ES_INDEX_BOOK:trillion_books}
```

---

## 8) 운영 커맨드(점검/디버깅)

> 아래는 ES에 직접 날리는 curl 기준 예시. (환경에 맞게 host/port/인증만 맞추기)

### 8.1 인덱스 목록/상태

```bash
curl -s "http://localhost:9200/_cat/indices?v"
```

### 8.2 문서 수 확인

```bash
curl -s "http://localhost:9200/trillion_books/_count"
```

### 8.3 특정 ID 조회(검색/문서)

* 검색으로 확인:

```bash
curl -s "http://localhost:9200/trillion_books/_search" \
  -H 'Content-Type: application/json' \
  -d '{"query":{"term":{"id":3153205}}}'
```

### 8.4 매핑 확인

```bash
curl -s "http://localhost:9200/trillion_books/_mapping?pretty"
```

---


## 9) DB → ES 동기화(추가 필드 채우기)

### 9.1 왜 필요한가?

* `popularityScore`, `ratingAvg`, `ratingCount`, `reviewCount`, `metadata.tags`, `metadata.reviewSummary`는 원본 데이터에 없거나 DB에서 계산해야 하는 값.

### 9.2 동기화 방식 (아직 방식 선택 안함)

1. **배치(새벽 3시)**

   * 전날 변경된 리뷰/태그/통계만 모아서 ES `_bulk update`
2. **이벤트 기반**

   * 리뷰 작성/태그 변경/조회수 증가 이벤트 발생 시 해당 bookId만 ES update

### 9.3 Bulk Update 예시(개념)

```json
POST /_bulk
{ "update": { "_index": "trillion_books", "_id": "3153205" } }
{ "doc": { "metadata": { "tags": ["소설","한국문학"], "reviewSummary": "잔잔한 여운..." }, "reviewCount": 120, "ratingAvg": 4.7, "ratingCount": 350, "popularityScore": 987.3 } }
```

---

## 10) Kibana 사용 예시

# 11.1 인덱스/문서수 확인(복제 정상 체크)
```bash
GET _cat/indices/trillion_books?v
GET trillion_books/_count
```

# 11.2 매핑 확인(필드 추가됐는지)
```bash
GET trillion_books/_mapping
```

# 11.3 검색 테스트(가중치 relevance)
```bash
POST trillion_books/_search
{
  "size": 10,
  "query": {
    "multi_match": {
      "query": "한강",
      "fields": ["metadata.title^100","metadata.author^90","metadata.tags^80","metadata.reviewSummary^40","metadata.content^50"]
    }
  }
}
```

# 11.4 정렬 테스트(예: HIGH_PRICE)
```bash
POST trillion_books/_search
{
  "size": 10,
  "query": { "match": { "metadata.title": "한강" } },
  "sort": [{ "metadata.price": { "order": "desc", "missing": "_last" } }]
}
```

# 11.5 추가필드 값 들어갔는지 샘플 확인
```bash
POST trillion_books/_search
{
  "size": 3,
  "_source": ["id","metadata.title","metadata.tags","metadata.reviewSummary","popularityScore","ratingAvg","reviewCount"],
  "query": { "match_all": {} }
}
```
