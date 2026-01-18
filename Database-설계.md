# Database 설계

> RDBMS는 PostgreSQL을 사용하며, NoSQL은 Redis를 사용합니다.

---

## 목차

- [PostgreSQL](#PostgreSQL)
  - [테이블 상세](#테이블-상세)
  - [테이블 관계](#테이블-관계)
  - [인덱스 전략](#인덱스-전략)
- [Redis](#Redis)

---

## PostgreSQL

### ERD (Entity Relationship Diagram)

```
┌─────────────────────────────────────────────────────────────────┐
│                        content                                  │
├─────────────────────────────────────────────────────────────────┤
│ PK  content_id            BIGINT         IDENTITY               │
│     content_media_type    VARCHAR(255)   NOT NULL               │
│     display_media_type    VARCHAR(255)   NOT NULL               │
│     api_id                VARCHAR(255)   NOT NULL               │
│     title                 VARCHAR(500)   NOT NULL               │
│     thumbnail_image_url   VARCHAR(255)   NULL                   │
│     create_time           TIMESTAMP      NOT NULL               │
│     update_time           TIMESTAMP      NOT NULL               │
│                                                                 │
│ UK  content_unique (content_media_type, api_id)                 │
│ IDX idx_content_media_type_api_id (content_media_type, api_id)  │
│ IDX idx_api_id (api_id)                                         │
└────────┬────────────────────────────────────────────────────────┘
         │
         │ 1:N
         │
    ┌────┴───────────────────────────────────────────┐
    │                                                │
┌───▼─────────────────────────────────────┐  ┌───────▼──────────────────────────────┐
│              comment                    │  │             wishlist                 │
├─────────────────────────────────────────┤  ├──────────────────────────────────────┤
│ PK  comment_id    BIGINT    IDENTITY    │  │ PK  wishlist_id   BIGINT   IDENTITY  │
│ FK  content_id    BIGINT    NOT NULL    │  │ FK  content_id    BIGINT   NOT NULL  │
│ FK  user_id       BIGINT    NOT NULL    │  │ FK  user_id       BIGINT   NOT NULL  │
│     star_rating   DECIMAL(2,1) NULL     │  │     create_time   TIMESTAMP NOT NULL │
│     comment       VARCHAR(500) NOT NULL │  │     update_time   TIMESTAMP NOT NULL │
│     good          BIGINT    NULL        │  │                                      │
│     bad           BIGINT    NULL        │  │ UK  wishlist_unique (user_id,        │
│     create_time   TIMESTAMP NOT NULL    │  │                     content_id)      │
│     update_time   TIMESTAMP NOT NULL    │  │ IDX idx_wishlist_user_id (user_id)   │
│                                         │  │ IDX idx_user_id_content_id           │
│ IDX idx_content_id (content_id)         │  │     (user_id, content_id)            │
│ IDX idx_user_id (user_id)               │  └───┬──────────────────────────────────┘
│ IDX idx_create_time (create_time)       │      │
│ IDX idx_star_rating (star_rating)       │      │ N:1
└──────────┬──────────────────────────────┘      │
           │                                     │
           │ N:1                                 │
           │                                     │
      ┌────▼─────────────────────────────────────▼────┐
      │                    user                       │
      ├───────────────────────────────────────────────┤
      │ PK  user_id       BIGINT         IDENTITY     │
      │     provider      VARCHAR(50)    NOT NULL     │
      │     provider_id   VARCHAR(255)   NOT NULL     │
      │     nickname      VARCHAR(50)    NOT NULL     │
      │     email         VARCHAR(255)   NULL         │
      │     status        VARCHAR(255)   NULL         │
      │     create_time   TIMESTAMP      NOT NULL     │
      │     update_time   TIMESTAMP      NOT NULL     │
      │                                               │
      │ UK  user_unique (provider, provider_id)       │
      │ IDX idx_provider_provider_id                  │
      │     (provider, provider_id)                   │
      └───────────────────────────────────────────────┘
```

## 테이블 상세

### 1. content (콘텐츠)

**용도:** 검색/상세 조회된 콘텐츠의 기본 정보 저장

| 컬럼명 | 타입 | 크기 | 제약조건 | 설명 |
|--------|------|------|----------|------|
| **content_id** | BIGINT | - | PK, IDENTITY | 콘텐츠 식별자 (자동 증가) |
| content_media_type | VARCHAR | 255 | NOT NULL | 콘텐츠 미디어 타입 (tv, movie, comics 등) |
| display_media_type | VARCHAR | 255 | NOT NULL | 화면 표시용 미디어 타입 (ani, drama, movie 등) |
| api_id | VARCHAR | 255 | NOT NULL | 외부 API ID (TMDB ID, AniList ID) |
| title | VARCHAR | 500 | NOT NULL | 콘텐츠 제목 |
| thumbnail_image_url | VARCHAR | 255 | NULL | 썸네일 이미지 URL |
| create_time | TIMESTAMP | - | NOT NULL | 생성 시간 |
| update_time | TIMESTAMP | - | NOT NULL | 수정 시간 |

**제약조건:**
- **UK content_unique**: (content_media_type, api_id) - 동일 타입/ID 중복 방지
- **IDX idx_content_media_type_api_id**: (content_media_type, api_id) - 검색 성능 향상
- **IDX idx_api_id**: (api_id) - API ID 단독 검색 최적화

**예시 데이터:**
```sql
INSERT INTO content (
    content_media_type, display_media_type, api_id, title, 
    thumbnail_image_url, create_time, update_time
) VALUES (
    'tv', 'ani', '12345', '전생했더니 슬라임이었던 건에 대하여',
    'https://image.tmdb.org/t/p/w500/abc.jpg',
    NOW(), NOW()
);
```

---

### 2. user (유저)

**용도:** 로그인 유저 정보 저장 (OAuth 기반)

| 컬럼명 | 타입 | 크기 | 제약조건 | 설명 |
|--------|------|------|----------|------|
| **user_id** | BIGINT | - | PK, IDENTITY | 유저 식별자 (자동 증가) |
| provider | VARCHAR | 50 | NOT NULL | OAuth Provider (NAVER, KAKAO) |
| provider_id | VARCHAR | 255 | NOT NULL | Provider가 발급한 유저 ID |
| nickname | VARCHAR | 50 | NOT NULL | 닉네임 |
| email | VARCHAR | 255 | NULL | 이메일 |
| status | VARCHAR | 255 | NULL | 로그인 상태 (1:LOGIN, 0:LOGOUT) |
| create_time | TIMESTAMP | - | NOT NULL | 생성 시간 |
| update_time | TIMESTAMP | - | NOT NULL | 수정 시간 |

**제약조건:**
- **UK user_unique**: (provider, provider_id) - Provider별 유저 ID 중복 방지
- **IDX idx_provider_provider_id**: (provider, provider_id) - 로그인 조회 최적화

**예시 데이터:**
```sql
INSERT INTO user (
    provider, provider_id, nickname, email, status,
    create_time, update_time
) VALUES (
    'NAVER', 'naver_12345678', '홍길동', 'hong@example.com', 'LOGIN',
    NOW(), NOW()
);
```

---

### 3. wishlist (위시리스트)

**용도:** 유저의 콘텐츠 위시리스트 저장

| 컬럼명 | 타입 | 크기 | 제약조건 | 설명 |
|--------|------|------|----------|------|
| **wishlist_id** | BIGINT | - | PK, IDENTITY | 위시리스트 식별자 (자동 증가) |
| **user_id** | BIGINT | - | FK, NOT NULL | 유저 식별자 (user.user_id) |
| **content_id** | BIGINT | - | FK, NOT NULL | 콘텐츠 식별자 (content.content_id) |
| create_time | TIMESTAMP | - | NOT NULL | 생성 시간 |
| update_time | TIMESTAMP | - | NOT NULL | 수정 시간 |

**제약조건:**
- **FK user_id**:  user(user_id) - 유저 참조
- **FK content_id**: content(content_id) - 콘텐츠 참조
- **UK wishlist_unique**: (user_id, content_id) - 유저당 동일 콘텐츠 중복 방지
- **IDX idx_wishlist_user_id**: (user_id) - 유저별 위시리스트 조회 최적화
- **IDX idx_user_id_content_id**: (user_id, content_id) - 위시리스트 존재 여부 확인 최적화

**예시 데이터:**
```sql
INSERT INTO wishlist (
    user_id, content_id, create_time, update_time
) VALUES (
    1, 100, NOW(), NOW()
);
```

---

### 4. comment (댓글/평점)

**용도:** 콘텐츠에 대한 유저의 댓글 및 평점 저장

| 컬럼명 | 타입 | 크기 | 제약조건 | 설명 |
|--------|------|------|----------|------|
| **comment_id** | BIGINT | - | PK, IDENTITY | 댓글 식별자 (자동 증가) |
| **user_id** | BIGINT | - | FK, NOT NULL | 유저 식별자 (user.user_id) |
| **content_id** | BIGINT | - | FK, NOT NULL | 콘텐츠 식별자 (content.content_id) |
| star_rating | DECIMAL | (2,1) | NULL | 별점 (0.0 ~ 5.0) |
| comment | VARCHAR | 500 | NOT NULL | 댓글 내용 |
| good | BIGINT | - | NULL | 추천 수 |
| bad | BIGINT | - | NULL | 비추천 수 |
| create_time | TIMESTAMP | - | NOT NULL | 생성 시간 |
| update_time | TIMESTAMP | - | NOT NULL | 수정 시간 |

**제약조건:**
- **FK user_id**: user(user_id) - 유저 참조
- **FK content_id**: content(content_id) - 콘텐츠 참조
- **IDX idx_content_id**: (content_id) - 콘텐츠별 댓글 조회 최적화
- **IDX idx_user_id**:  (user_id) - 유저별 댓글 조회 최적화
- **IDX idx_create_time**: (create_time) - 최신순 정렬 최적화
- **IDX idx_star_rating**: (star_rating) - 평점 정렬 최적화

**예시 데이터:**
```sql
INSERT INTO comment (
    user_id, content_id, star_rating, comment, good, bad,
    create_time, update_time
) VALUES (
    1, 100, 4.5, '정말 재미있게 봤습니다!', 10, 2,
    NOW(), NOW()
);
```

---

## 테이블 관계

### 1. user ↔ wishlist (1:N)

```
user (1) ──── (N) wishlist
```

- 한 유저는 여러 위시리스트를 가질 수 있음
- 위시리스트는 반드시 한 유저에 속함
- **JPA 매핑:**
  ```java
  @NotNull
  @ManyToOne(targetEntity = UserEntity.class, fetch = FetchType.LAZY)
  @JoinColumn(name = "user_id", referencedColumnName = "user_id")
  private UserEntity user;
  ```

---

### 2. content ↔ wishlist (1:N)

```
content (1) ──── (N) wishlist
```

- 한 콘텐츠는 여러 유저의 위시리스트에 추가될 수 있음
- 위시리스트는 반드시 한 콘텐츠를 참조
- **JPA 매핑:**
  ```java
  @NotNull
  @ManyToOne(targetEntity = ContentEntity.class, fetch = FetchType.LAZY)
  @JoinColumn(name = "content_id", referencedColumnName = "content_id")
  private ContentEntity content;
  ```

---

### 3. user ↔ comment (1:N)

```
user (1) ──── (N) comment
```

- 한 유저는 여러 댓글을 작성할 수 있음
- 댓글은 반드시 한 유저가 작성
- **JPA 매핑:**
  ```java
  @NotNull
  @ManyToOne(targetEntity = UserEntity.class, fetch = FetchType.LAZY)
  @JoinColumn(name = "user_id", referencedColumnName = "user_id")
  private UserEntity user;
  ```

---

### 4. content ↔ comment (1:N)

```
content (1) ──── (N) comment
```

- 한 콘텐츠는 여러 댓글을 가질 수 있음
- 댓글은 반드시 한 콘텐츠에 속함
- **JPA 매핑:**
  ```java
  @NotNull
  @ManyToOne(targetEntity = ContentEntity.class, fetch = FetchType.LAZY)
  @JoinColumn(name = "content_id", referencedColumnName = "content_id")
  private ContentEntity content;
  ```

---

## 인덱스 전략

### 1. content 테이블

| 인덱스명 | 컬럼 | 용도 |
|----------|------|------|
| **PK** | content_id | 기본키 인덱스 (자동 생성) |
| **UK content_unique** | (content_media_type, api_id) | 중복 방지 + 검색 최적화 |
| **idx_content_media_type_api_id** | (content_media_type, api_id) | 복합 검색 최적화 |
| **idx_api_id** | api_id | API ID 단독 검색 최적화 |

**쿼리 예시:**
```sql
-- UK content_unique 활용
SELECT * FROM content 
WHERE content_media_type = 'tv' AND api_id = '12345';

-- idx_api_id 활용
SELECT * FROM content WHERE api_id = '12345';
```

---

### 2. user 테이블

| 인덱스명 | 컬럼 | 용도 |
|----------|------|------|
| **PK** | user_id | 기본키 인덱스 (자동 생성) |
| **UK user_unique** | (provider, provider_id) | 중복 방지 + 로그인 조회 |
| **idx_provider_provider_id** | (provider, provider_id) | 로그인 조회 최적화 |

**쿼리 예시:**
```sql
-- UK user_unique 활용
SELECT * FROM user 
WHERE provider = 'NAVER' AND provider_id = 'naver_12345678';
```

---

### 3. wishlist 테이블

| 인덱스명 | 컬럼 | 용도 |
|----------|------|------|
| **PK** | wishlist_id | 기본키 인덱스 (자동 생성) |
| **UK wishlist_unique** | (user_id, content_id) | 중복 방지 + 존재 확인 |
| **idx_wishlist_user_id** | user_id | 유저별 위시리스트 조회 |
| **idx_user_id_content_id** | (user_id, content_id) | 위시리스트 존재 확인 |

**쿼리 예시:**
```sql
-- idx_wishlist_user_id 활용
SELECT * FROM wishlist WHERE user_id = 1;

-- UK wishlist_unique 활용
SELECT * FROM wishlist 
WHERE user_id = 1 AND content_id = 100;
```

---

### 4. comment 테이블

| 인덱스명 | 컬럼 | 용도 |
|----------|------|------|
| **PK** | comment_id | 기본키 인덱스 (자동 생성) |
| **idx_content_id** | content_id | 콘텐츠별 댓글 조회 |
| **idx_user_id** | user_id | 유저별 댓글 조회 |
| **idx_create_time** | create_time | 최신순 정렬 |
| **idx_star_rating** | star_rating | 평점순 정렬 |

**쿼리 예시:**
```sql
-- idx_content_id + idx_create_time 활용
SELECT * FROM comment 
WHERE content_id = 100 
ORDER BY create_time DESC;

-- idx_content_id + idx_star_rating 활용
SELECT * FROM comment 
WHERE content_id = 100 
ORDER BY star_rating DESC;
```

---

## Redis

### 주요 저장 데이터

#### 1. 리프레시 토큰
- **용도**: "쿠키에서 가져온 리프레시 토큰"이 "redis에서 가져온 리프레시 토큰" 과 일치하는지 체크
- **키**: `디바이스ID:제공자명:제공자ID`
- **값**: `리프레시 토큰`
- **만료시각**: 365일(보안 정책과 사용자 편의성을 고려해 1년으로 설정)

#### 2. 제공자 정보
- **용도**: 리프레시 토큰을 조회하기 위한 키정보 조회
- **키**: `디바이스ID:리프레시 토큰`
- **값**: `제공자명:제공자ID`
- **만료시각**: 365일(보안 정책과 사용자 편의성을 고려해 1년으로 설정)

#### 3. API 요청 횟수
- **용도**: API 요청 횟수를 카운트하고, 제한된 횟수 초과 시 응답 헤더 "Retry-After"에 담아 화면에 표시
- **키**: `rate_limit:device:디바이스ID:API 요청 경로`
- **값**: `요청 횟수`
- **만료시각**: 1분

---

**문서 버전:** 1.0  
**최종 수정:** 2026-01-18  
**작성자:** Choi Jaeyoung
