# API 문서

Content Hub의 REST API 명세서입니다.

---

## 목차

- [개요](#개요)
- [인증](#인증)
- [공통 사항](#공통-사항)
- [API 엔드포인트](#api-엔드포인트)
  - [App API](#1-app-api)
  - [Login API](#2-login-api)
  - [Search API](#3-search-api)
  - [Home API](#4-home-api)
  - [Character API](#5-character-api)
  - [Person API](#6-person-api)
  - [Wishlist API](#7-wishlist-api)
  - [Detail Information API](#8-detail-information-api)
  - [Detail Comments API](#9-detail-comments-api)
  - [Detail Recommendation API](#10-detail-recommendation-api)
  - [My Comments API](#11-my-comments-api)
- [API별 추가 설정](#API별-추가-설정)

---

## 개요

### Base URL

```
http://localhost:8080/api/
```

### 공통 응답 형식

#### 성공 응답
```json
{
  "data": { ...}
}
```

#### 에러 응답
```json
{
  "path": "/api/...",
  "status": 400,
  "message": "에러 메시지",
  "name": "Validation Error"
}
```

---

## 인증

### JWT 토큰 인증

**헤더**
```
Authorization: Bearer <access_token>
```

**쿠키**
- `JSESSIONID`: 사용자 세션 식별용 고유 ID
- `XSRF-TOKEN`: CSRF 토큰
- `deviceId`: 디바이스 ID
- `refreshToken`: 리프레시 토큰 (로그인 시에만)
- `provider`: 로그인 제공자 (로그인 시에만)

---

## 공통 사항

### HTTP 메서드

| 메서드 | 용도 |
|--------|------|
| `GET` | 리소스 조회 |
| `POST` | 리소스 생성 |
| `PUT` | 리소스 수정 |
| `DELETE` | 리소스 삭제 |

### 상태 코드

| 코드 | 의미 | 설명 |
|------|------|------|
| `200` | OK | 요청 성공 |
| `201` | Created | 생성 성공 |
| `400` | Bad Request | 잘못된 요청 |
| `401` | Unauthorized | 인증 실패 |
| `403` | Forbidden | 권한 없음 |
| `404` | Not Found | 리소스 없음 |
| `429` | Too Many Requests | 요청 제한 초과 |
| `500` | Internal Server Error | 서버 에러 |

### 공통 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `user_id` | Long | 선택 | 로그인 사용자 ID |
| `page` | Integer | 선택 | 페이지 번호 (기본값: 1) |

---

## API 엔드포인트

## 1. App API

앱 전반에서 공통으로 사용되는 API

### `GET /app/getCsrfToken`

CSRF 토큰 조회

#### 요청
```http
GET /api/app/getCsrfToken
```

#### 응답
```json
{
  "token": "csrf-token-value",
  "headerName": "X-XSRF-TOKEN",
  "parameterName": "_csrf"
}
```

---

### `GET /app/getLoginCookies`

로그인 쿠키 정보 조회

#### 요청
```http
GET /api/app/getLoginCookies
```

#### 응답
```json
{
  "provider": "NAVER",
  "hasRefreshToken": true,
  "deviceId": "device-uuid"
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `provider` | String | 로그인 제공자 (naver, kakao) |
| `hasRefreshToken` | Boolean | 리프레시 토큰 존재 여부 |
| `deviceId` | String | 디바이스 고유 ID |

---

### `GET /app/getMediaTypes`

미디어 타입 목록 조회

#### 요청
```http
GET /api/app/getMediaTypes
```

#### 응답
```json
{
  "contentMediaTypeDto": {
    "aniCode": "1101",
    "dramaCode": "1102",
    "documentaryCode": "1103",
    "kidsCode": "1104",
    "newsCode": "1105",
    "varietyCode": "1106",
    "movieCode": "1201",
    "personCode": "1301",
    "comicsCode": "2101"
  },
  "displayMediaTypeDto": {
    "aniCode": "1",
    "dramaCode": "2",
    "documentaryCode": "4",
    "kidsCode": "5",
    "newsCode": "6",
    "varietyCode": "7",
    "movieCode": "3",
    "personCode": "31",
    "comicsCode": "21"
  }
}
```

---

### `POST /app/setAdultFlg`

성인 콘텐츠 표시 플래그 설정

#### 요청
```http
POST /api/app/setAdultFlg?adult_flg=true
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `adult_flg` | Boolean | ✅ | 성인 콘텐츠 표시 여부 |

#### 응답
```http
200 OK
```

---

### `POST /app/clearAdultFlg`

성인 콘텐츠 표시 플래그 해제

#### 요청
```http
POST /api/app/clearAdultFlg
```

#### 응답
```http
200 OK
```

---

## 2. Login API

소셜 로그인 관련 API

### `GET /login/getNaverLoginInfo`

네이버 로그인

#### 요청
```http
GET /api/login/getNaverLoginInfo?code=CODE&state=STATE
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `code` | String | ✅ | 네이버 인증 코드 |
| `state` | String | ✅ | 네이버 상태 토큰 |

#### 응답
```json
{
  "resultcode": "00",
  "message": "success",
  "userInfo": {
    "userId": 1,
    "provider": "naver",
    "id": "naver_user_id",
    "nickname":  "홍길동",
    "name": "홍길동",
    "email": "user@example.com",
    "gender": "M",
    "age": "30-39",
    "birthday": "10-01",
    "birthyear": "1990",
    "profileImage": "https://...",
    "mobile": "010-1234-5678"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.. .",
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn":  7200,
  "expireDate": "2026-01-04T12:00:00Z"
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `resultcode` | String | 결과 코드 (00: 성공) |
| `message` | String | 결과 메시지 |
| `userInfo` | Object | 사용자 정보 |
| `userInfo.userId` | Long | 사용자 테이블 ID |
| `userInfo.provider` | String | 로그인 제공자 (NAVER) |
| `userInfo.id` | String | 네이버 고유 ID |
| `userInfo.nickname` | String | 닉네임 |
| `userInfo.email` | String | 이메일 |
| `userInfo.gender` | String | 성별 (M/F) |
| `userInfo.age` | String | 연령대 |
| `userInfo.birthday` | String | 생일 (MM-DD) |
| `userInfo.birthyear` | String | 출생연도 |
| `userInfo.profileImage` | String | 프로필 이미지 URL |
| `userInfo.mobile` | String | 휴대폰 번호 |
| `userInfo.status` | String | 계정 상태 |
| `accessToken` | String | JWT 액세스 토큰 |
| `jwt` | String | JWT 토큰 |
| `expiresIn` | Integer | 토큰 만료 시간 (초) |
| `expireDate` | String | 토큰 만료 날짜 |

**쿠키 설정**

| 쿠키명 | 값 | 속성 |
|--------|-----|------|
| `refreshToken` | 리프레시 토큰 | HttpOnly, Secure, SameSite=Lax, Max-Age=365일 |
| `provider` | NAVER | HttpOnly, Secure, SameSite=Lax, Max-Age=365일 |

---

### `POST /login/updateNaverLoginInfo`

네이버 로그인 정보 갱신 (액세스 토큰 갱신)

#### 요청
```http
POST /api/login/updateNaverLoginInfo
```

**쿠키 요구사항**
- `refreshToken`: 리프레시 토큰 필요
- `deviceId`: 디바이스 ID 필요

#### 응답
```json
{
  "resultcode": "00",
  "message": "success",
  "userInfo":  {
    "userId": 1,
    "provider": "naver",
    "id": "naver_user_id",
    "nickname": "홍길동",
    "email": "user@example.com"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 7200,
  "expireDate": "2026-01-04T14:00:00Z"
}
```

---

### `GET /login/getNaverUserInfo`

네이버 유저 정보 조회

#### 요청
```http
GET /api/login/getNaverUserInfo?access_token=ACCESS_TOKEN&expires_in=7200
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `access_token` | String | ✅ | 액세스 토큰 |
| `expires_in` | Integer | ✅ | 토큰 만료 시간 (초) |

#### 응답
```json
{
  "resultcode": "00",
  "message": "success",
  "userInfo": {
    "userId": 1,
    "provider": "naver",
    "id": "naver_user_id",
    "nickname": "홍길동",
    "name": "홍길동",
    "email": "user@example.com",
    "gender":  "M",
    "age":  "30-39",
    "birthday": "10-01",
    "birthyear": "1990",
    "profileImage":  "https://...",
    "mobile": "010-1234-5678"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 7200,
  "expireDate": "2026-01-04T14:00:00Z"
}
```

---

### `DELETE /login/deleteNaverToken`

네이버 토큰 삭제 (로그아웃)

#### 요청
```http
DELETE /api/login/deleteNaverToken?access_token=ACCESS_TOKEN&target_id=PROVIDER_ID&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `access_token` | String | ✅ | 액세스 토큰 |
| `target_id` | String | ✅ | 제공자 ID |
| `user_id` | Long | ✅ | 사용자 테이블 ID |

**쿠키 요구사항**
- `refreshToken`: 리프레시 토큰 필요
- `deviceId`: 디바이스 ID 필요

#### 응답
```http
200 OK
```

**쿠키 삭제**
- `refreshToken`: Max-Age=0으로 삭제
- `provider`: Max-Age=0으로 삭제

---

### `GET /login/getKakaoLoginInfo`

카카오 로그인 정보 조회

#### 요청
```http
GET /api/login/getKakaoLoginInfo?client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&code=AUTHORIZATION_CODE
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `client_id` | String | ✅ | 카카오 REST API 키 |
| `redirect_uri` | String | ✅ | 리다이렉트 URI |
| `code` | String | ✅ | 카카오 인증 코드 |

#### 응답
```json
{
  "resultcode": "00",
  "message": "",
  "userInfo": {
    "userId": 2,
    "provider": "kakao",
    "id": "kakao_user_id",
    "nickname": "김철수",
    "email": "user@kakao.com",
    "profileImage": "https://..."
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 7200,
  "expireDate": "2026-01-04T12:00:00Z"
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `resultcode` | String | 결과 코드 (00: 성공) |
| `message` | String | 결과 메시지 |
| `userInfo` | Object | 사용자 정보 |
| `userInfo.userId` | Long | 사용자 테이블 ID |
| `userInfo.provider` | String | 로그인 제공자 (NAVER) |
| `userInfo.id` | String | 네이버 고유 ID |
| `userInfo.nickname` | String | 닉네임 |
| `userInfo.email` | String | 이메일 |
| `userInfo.gender` | String | 성별 (M/F) |
| `userInfo.age` | String | 연령대 |
| `userInfo.birthday` | String | 생일 (MM-DD) |
| `userInfo.birthyear` | String | 출생연도 |
| `userInfo.profileImage` | String | 프로필 이미지 URL |
| `userInfo.mobile` | String | 휴대폰 번호 |
| `userInfo.status` | String | 계정 상태 |
| `accessToken` | String | JWT 액세스 토큰 |
| `jwt` | String | JWT 토큰 |
| `expiresIn` | Integer | 토큰 만료 시간 (초) |
| `expireDate` | String | 토큰 만료 날짜 |

**쿠키 설정**

| 쿠키명 | 값 | 속성 |
|--------|-----|------|
| `refreshToken` | 리프레시 토큰 | HttpOnly, Secure, SameSite=Lax, Max-Age=60일 |
| `provider` | kakao | HttpOnly, Secure, SameSite=Lax, Max-Age=60일 |

---

### `POST /login/updateKakaoLoginInfo`

카카오 로그인 정보 갱신 (액세스 토큰 갱신)

#### 요청
```http
POST /api/login/updateKakaoLoginInfo?client_id=CLIENT_ID
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `client_id` | String | ✅ | 사용자 테이블 ID |

**쿠키 요구사항**
- `refreshToken`: 리프레시 토큰 필요
- `deviceId`: 디바이스 ID 필요

#### 응답
```json
{
  "resultcode": "00",
  "message": "",
  "userInfo": {
    "userId": 2,
    "provider": "kakao",
    "id": "kakao_user_id",
    "nickname":  "김철수",
    "email": "user@kakao.com"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 7200,
  "expireDate": "2026-01-04T14:00:00Z"
}
```

---

### `GET /login/getKakaoUserInfo`

카카오 유저 정보 조회

#### 요청
```http
GET /api/login/getKakaoUserInfo?access_token=ACCESS_TOKEN&expires_in=7200
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `access_token` | String | ✅ | 액세스 토큰 |
| `expires_in` | Integer | ✅ | 토큰 만료 시간 (초) |

#### 응답
```json
{
  "resultcode": "00",
  "message": "",
  "userInfo": {
    "userId": 2,
    "provider": "kakao",
    "id": "kakao_user_id",
    "nickname": "김철수",
    "email": "user@kakao.com",
    "profileImage": "https://...",
    "status": "ACTIVE"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 7200,
  "expireDate": "2026-01-04T14:00:00Z"
}
```

---

### `DELETE /login/deleteKakaoToken`

카카오 토큰 삭제 (로그아웃)

#### 요청
```http
DELETE /api/login/deleteKakaoToken?access_token=ACCESS_TOKEN&target_id=PROVIDER_ID&user_id=2
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `access_token` | String | ✅ | 액세스 토큰 |
| `target_id` | String | ✅ | 카카오 회원번호 |
| `user_id` | Long | ✅ | 사용자 테이블 ID |

**쿠키 요구사항**
- `refreshToken`: 리프레시 토큰 필요
- `deviceId`: 디바이스 ID 필요

#### 응답
```http
200 OK
```

**쿠키 삭제**
- `refreshToken`: Max-Age=0으로 삭제
- `provider`: Max-Age=0으로 삭제

---

## 3. Search API

콘텐츠 검색 API

### `GET /search/searchKeyword`

검색어 자동완성

#### 요청
```http
GET /api/search/searchKeyword?keyword=공각기동대
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `keyword` | String | ✅ | 검색 키워드 |

#### 응답
```json
[
  "공각기동대 S.A.C",
  "공각기동대 ARISE",
  "공각기동대 2045"
]
```

---

### `GET /search/searchVideo`

비디오 통합 검색 (TV + 영화)

#### 요청
```http
GET /api/search/searchVideo?keyword=공각기동대&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `keyword` | String | ✅ | 검색 키워드 |
| `user_id` | Long | ❌ | 사용자 ID (위시리스트 표시용) |

#### 응답
```json
{
  "aniResults": [
      {
      "adult": false,
      "backdrop_path": "/ydf1CeiBLfdxiyNTpskM0802TKl.jpg",
      "genre_ids": [
        16,
        10765,
        10759
      ],
      "id": 12971,
      "origin_country": [
        "JP"
      ],
      "original_language": "ja",
      "original_name": "ドラゴンボールゼット",
      "overview": "흥미진진한 드래곤 볼! 계속되는 이야기! 성장한 손오공이 치치와 결혼하여 손오반이라는 아들까지 둔 모습을 보여주고 있다...",
      "popularity": 81.6269,
      "poster_path": "/70gAmYUfEVOFMuC3gJBIo0MSfbh.jpg",
      "first_air_date": "1989-04-26",
      "name": "드래곤볼 Z",
      "vote_average": 8.353,
      "vote_count": 4718,
	  "contentMediaType": "1101",
	  "genreNames": [
	    "애니메이션", "Sci-Fi & Fantasy", "Action & Adventure"
	  ],
	  "isWishlisted": true
    },
  ],
  "dramaResults": [...],
  "documentaryResults": [...],
  "kidsResults": [...],
  "newsResults": [...],
  "varietyResults": [...],
  "movieResults": [...],
  "page": 1,
  "totalPages": 5,
  "totalResults": 100,
  "isAniViewMore": true,
  "isDramaViewMore": false,
  "isDocumentaryViewMore": false,
  "isKidsViewMore": false,
  "isNewsViewMore":  false,
  "isVarietyViewMore": false,
  "isMovieViewMore": true
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `aniResults` | List<DTO> | 애니메이션 검색 결과 |
| `dramaResults` | List<DTO> | 드라마 검색 결과 |
| `documentaryResults` | List<DTO> | 다큐멘터리 검색 결과 |
| `kidsResults` | List<DTO> | 키즈 검색 결과 |
| `newsResults` | List<DTO> | 뉴스 검색 결과 |
| `varietyResults` | List<DTO> | 버라이어티 검색 결과 |
| `movieResults` | List<DTO> | 영화 검색 결과 |
| `page` | Integer | 현재 페이지 |
| `totalPages` | Integer | 전체 페이지 수 |
| `totalResults` | Integer | 전체 결과 수 |
| `isAniViewMore` | Boolean | 애니메이션 전체보기 버튼 표시 여부 |
| `isDramaViewMore` | Boolean | 드라마 전체보기 버튼 표시 여부 |
| `isDocumentaryViewMore` | Boolean | 다큐멘터리 전체보기 버튼 표시 여부 |
| `isKidsViewMore` | Boolean | 키즈 전체보기 버튼 표시 여부 |
| `isNewsViewMore` | Boolean | 뉴스 전체보기 버튼 표시 여부 |
| `isVarietyViewMore` | Boolean | 버라이어티 전체보기 버튼 표시 여부 |
| `isMovieViewMore` | Boolean | 영화 전체보기 버튼 표시 여부 |

---

### `GET /search/searchAni`

애니메이션 검색

#### 요청
```http
GET /api/search/searchAni?keyword=원피스&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `keyword` | String | ✅ | 검색 키워드 |
| `page` | Integer | ❌ | 페이지 번호 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "aniResults": [
    {
      "id": 31243,
      "name": "ONE PIECE",
      "originalName": "ワンピース",
      "overview": "해적왕을 꿈꾸는 소년의 모험...",
      "posterPath": "/poster.jpg",
      "backdropPath": "/backdrop.jpg",
      "firstAirDate": "1999-10-20",
      "voteAverage": 8.7,
      "voteCount":  3254,
      "contentMediaType": "1101",
      "genreNames": ["액션", "어드벤처", "코미디"],
      "isWishlisted": false
    }
  ],
  "page": 1,
  "totalPages": 3,
  "totalResults": 45
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `aniResults` | List<DTO> | 애니메이션 검색 결과 |
| `page` | Integer | 현재 페이지 |
| `totalPages` | Integer | 전체 페이지 수 |
| `totalResults` | Integer | 전체 결과 수 |

---

### `GET /search/searchTvExceptAni`

TV 시리즈 검색 (애니 제외)

#### 요청
```http
GET /api/search/searchTvExceptAni?keyword=오징어게임&content_media_type=1102&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `keyword` | String | ✅ | 검색 키워드 |
| `content_media_type` | String | ✅ | 콘텐츠 타입 (drama, documentary, kids, news, variety) |
| `page` | Integer | ❌ | 페이지 번호 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "dramaResults": [
    {
      "id": 93405,
      "name": "오징어 게임",
      "originalName": "Squid Game",
      "overview": "456억의 상금이 걸린 서바이벌...",
      "posterPath": "/poster.jpg",
      "firstAirDate": "2021-09-17",
      "voteAverage": 7.8,
      "contentMediaType": "1102",
      "genreNames": ["미스터리", "드라마"],
      "isWishlisted": true
    }
  ],
  "page": 1,
  "totalPages": 1,
  "totalResults": 5
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `dramaResults` | List<DTO> | 드라마 검색 결과 |
| `documentaryResults` | List<DTO> | 다큐멘터리 검색 결과 |
| `kidsResults` | List<DTO> | 키즈 검색 결과 |
| `newsResults` | List<DTO> | 뉴스 검색 결과 |
| `varietyResults` | List<DTO> | 버라이어티 검색 결과 |
| `page` | Integer | 현재 페이지 |
| `totalPages` | Integer | 전체 페이지 수 |
| `totalResults` | Integer | 전체 결과 수 |

---

### `GET /search/searchMovie`

영화 검색

#### 요청
```http
GET /api/search/searchMovie?keyword=인터스텔라&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `keyword` | String | ✅ | 검색 키워드 |
| `page` | Integer | ❌ | 페이지 번호 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "movieResults": [
    {
      "id":  157336,
      "title": "인터스텔라",
      "originalTitle": "Interstellar",
      "overview": "세계 각국의 정부와 경제가 완전히 붕괴된 미래...",
      "posterPath": "/poster.jpg",
      "releaseDate": "2014-11-07",
      "voteAverage": 8.4,
      "contentMediaType": "1201",
      "genreNames": ["모험", "드라마", "SF"],
      "isWishlisted": false
    }
  ],
  "page": 1,
  "totalPages": 1,
  "totalResults":  3
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `movieResults` | List<DTO> | 영화 검색 결과 |
| `page` | Integer | 현재 페이지 |
| `totalPages` | Integer | 전체 페이지 수 |
| `totalResults` | Integer | 전체 결과 수 |

---

### `GET /search/searchComics`

만화 검색

#### 요청
```http
GET /api/search/searchComics?keyword=진격의거인&page=1&is_main_page=true&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `keyword` | String | ✅ | 검색 키워드 |
| `page` | Integer | ❌ | 페이지 번호 |
| `is_main_page` | Boolean | ✅ | 메인 페이지 여부 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "comicsResults": [
    {
      "id": 1534,
      "title": "진격의 거인",
      "coverImage": "/cover.jpg",
      "startDate": "2009-09-09",
      "averageScore": 85,
      "contentMediaType": "comics",
      "genreNames": ["액션", "드라마", "판타지"],
      "isWishlisted": false
    }
  ],
  "page":  1,
  "totalPages": 2,
  "totalResults": 15,
  "isComicsViewMore": true
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `comicsResults` | List<DTO> | 만화 검색 결과 |
| `page` | Integer | 현재 페이지 |
| `totalPages` | Integer | 전체 페이지 수 |
| `totalResults` | Integer | 전체 결과 수 |
| `isComicsViewMore` | Boolean | 만화 전체보기 버튼 표시 여부 |

---

## 4. Home API

홈 화면 관련 API

### `GET /home/rankings`

콘텐츠 랭킹 조회

#### 요청
```http
GET /api/home/rankings?user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `user_id` | Long | ❌ | 사용자 ID (위시리스트 표시용) |

#### 응답
```json
{
  "aniRankings": [
    {
      "id":  1534,
      "rank": 1,
      "title": "진격의 거인",
      "posterPath": "/poster.jpg",
      "voteAverage": 8.9,
      "contentMediaType": "animation",
      "isWishlisted": false
    },
  ],
  "dramaRankings": [...],
  "movieRankings": [...],
  "comicsRankings": [...]
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `aniRankingList` | List<DTO> | 애니 랭킹 리스트 |
| `dramaRankingList` | List<DTO> | 드라마 랭킹 리스트 |
| `documentaryRankingList` | List<DTO> | 다큐멘터리 랭킹 리스트 |
| `kidsRankingList` | List<DTO> | 키즈 랭킹 리스트 |
| `newsRankingList` | List<DTO> | 뉴스 랭킹 리스트 |
| `varietyRankingList` | List<DTO> | 버라이어티 랭킹 리스트 |
| `movieRankingList` | List<DTO> | 영화 랭킹 리스트 |
| `comicsRankingList` | List<DTO> | 만화 랭킹 리스트 |

---

## 5. Character API

캐릭터 및 스태프 정보 API

### `GET /character/getCharacter`

캐릭터 상세 조회

#### 요청
```http
GET /api/character/getCharacter?character_id=40882
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `character_id` | Integer | ✅ | 캐릭터 ID |

#### 응답
```json
{
  "id": 40882,
  "name": "에렌 예거",
  "image": "/character.jpg",
  "description": "진격의 거인의 주인공...",
  "age": "15-19",
  "gender": "Male",
  "dateOfBirth": "March 30",
  "bloodType": "AB"
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | int | 캐릭터 ID |
| `image` | AniListCharactersImageDto | AniList 캐릭터 이미지 DTO |
| `name` | AniListNameDto | AniList 캐릭터 이름 DTO |
| `age` | String | 캐릭터 나이 |
| `gender` | String | 캐릭터 성별 |
| `description` | String | 캐릭터 설명 |
| `bloodType` | String | 캐릭터 혈액형 |
| `dateOfBirth` | AniListDateDto | AniList 날짜 DTO |
| `favourites` | int | 인기 점수 |
| `isFavourite` | boolean | 즐겨찾기 여부 |
| `isFavouriteBlocked` | boolean | 인기 점수 추가 가능 여부 |
| `siteUrl` | String | 사이트 URL |

---

### `GET /character/getStaff`

스태프 상세 조회

#### 요청
```http
GET /api/character/getStaff?staff_id=95185
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `staff_id` | Integer | ✅ | 스태프 ID |

#### 응답
```json
{
  "id":  95185,
  "name": "이사야마 하지메",
  "image": "/staff.jpg",
  "description": "일본의 만화가...",
  "dateOfBirth": "August 29, 1986",
  "homeTown": "Ōita, Japan",
  "primaryOccupations": ["Story & Art"]
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | int | 캐릭터 ID |
| `age` | String | 캐릭터 나이 |
| `gender` | String | 캐릭터 성별 |
| `bloodType` | String | 캐릭터 혈액형 |
| `dateOfBirth` | AniListDateDto | AniList 날짜 DTO |
| `dateOfDeath` | AniListDateDto | AniList 날짜 DTO |
| `homeTown` | String | 출생지 |
| `name` | AniListNameDto | 캐릭터 이름 DTO |
| `image` | AniListCharactersImageDto | 캐릭터 이미지 DTO |
| `siteUrl` | String | 웹사이트 |
| `description` | String | 캐릭터 설명 |
| `primaryOccupations` | List<String> | 주요 직무 |
| `yearsActive` | List<Integer> | 활동 연도 |

---

## 6. Person API

인물 정보 API (배우, 감독 등)

### `GET /person/getPersonDetails`

인물 상세 정보 조회

#### 요청
```http
GET /api/person/getPersonDetails?person_id=287
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `person_id` | Integer | ✅ | 인물 ID |

#### 응답
```json
{
  "adult": false,
  "also_known_as": [
    "石川 由依",
    "یویی ایشیکاوا"
  ],
  "biography": "",
  "birthday": "1989-05-30",
  "deathday": null,
  "gender": 1,
  "homepage": "https://mittma.com/profile/yui_ishikawa",
  "id": 1224288,
  "imdb_id": "nm3426369",
  "known_for_department": "Acting",
  "name": "이시카와 유이",
  "place_of_birth": "Hyogo, Japan",
  "popularity": 2.0263,
  "profile_path": "/2y1y1W4q8UIR0Vbs4NNvc7722XT.jpg",
  "genderValue": "여성",
  "castCount": 89,
  "crewCount": 23,
  "cast": [
      {
        "adult": false,
        "backdrop_path": "/rqbCbjB19amtOtFQbb3K2lgm2zv.jpg",
        "genre_ids": [
          16,
          10765,
          10759
        ],
        "id": 1429,
        "origin_country": [
          "JP"
        ],
        "original_language": "ja",
        "original_name": "進撃の巨人",
        "overview": "2013년 4월 MBS에서 방영을 시작한 애니메이션. 100여 년 전 갑자기 나타난 거인들에 의해 멸종 위기에 처한 인류는 거대한 벽을 쌓고 그 안에서 살아가고 있다...",
        "popularity": 35.5266,
        "poster_path": "/kTYFXRdvo7GZWULKjeD4YZ929NC.jpg",
        "first_air_date": "2013-04-07",
        "name": "진격의 거인",
        "vote_average": 8.67,
        "vote_count": 7151,
        "character": "Mikasa Ackerman (voice)",
        "credit_id": "5256dab319c2956ff60b748a",
        "episode_count": 87,
        "first_credit_air_date": "2013-04-07"
      },
  ],
  "crew": [
      {
        "adult": false,
        "backdrop_path": null,
        "genre_ids": [
          16,
          28,
          878
        ],
        "id": 755094,
        "original_language": "ja",
        "original_title": "アリス・ギア・アイギス ～ドキッ！アクトレスだらけのマーメイドグランプリ♥～",
        "overview": "",
        "popularity": 0.6497,
        "poster_path": "/r8S4PKF1TWL0XYzOmeN4gilO9GS.jpg",
        "release_date": "2021-09-15",
        "title": "앨리스 기어 아이기스 ~두근! 액트리스로 가득한 머메이드 그랑프리♥～",
        "video": false,
        "vote_average": 6.3,
        "vote_count": 3,
        "credit_id": "600d6de0391b9c0042d7e01b",
        "department": "Sound",
        "job": "Theme Song Performance"
      }
  ]
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `adult` | Boolean | 성인 작품 여부 |
| `alsoKnownAs` | List<String> | 활동명 |
| `biography` | String | 약력 |
| `birthday` | String | 생년월일 |
| `deathday` | String | 사망일 |
| `gender` | Integer | 성별 코드 (0:없음/1:여성/2:남성/3:논 바이너리) |
| `homepage` | String | 홈페이지 |
| `id` | Integer | 인물 ID |
| `imdbId` | String | IMDB ID |
| `knownForDepartment` | String | 주요 분야 |
| `name` | String | 이름 |
| `placeOfBirth` | String | 출생지 |
| `popularity` | BigDecimal | 인기 점수 |
| `profilePath` | String | 프로필 이미지 경로 |
| `genderValue` | String | 성별 값 (없음/여성/남성/논 바이너리) |
| `castCount` | Integer | 출연작 수 |
| `crewCount` | Integer | 제작 참여작 수 |
| `cast` | List<DTO> | 출연작 목록 |
| `crew` | List<DTO> | 제작 참여작 목록 |

---

## 7. Wishlist API

위시리스트 관리 API (인증 필요)

### `POST /wishlist/saveWishlist`

위시리스트 등록

#### 요청
```http
POST /api/wishlist/saveWishlist
Content-Type: application/json

{
  "userId": 1,
  "contentMediaType": "1301",
  "apiId": "1534",
  "title": "진격의 거인",
  "thumbnailImageUrl": "/thumbnail.jpg"
}
```

**요청 바디**

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `userId` | Long | ✅ | 사용자 ID |
| `contentMediaType` | String | ✅ | 콘텐츠 미디어 타입 |
| `apiId` | String | ✅ | 콘텐츠 API ID |
| `genreIds` | List<Integer> | ❌ | 장르 ID 리스트 |
| `displayMediaType` | String | ❌ | 디스플레이 미디어 타입 |
| `title` | String | ✅ | 콘텐츠 제목 |
| `thumbnailImageUrl` | String | ✅ | 썸네일 URL |

#### 응답
```json
true
```

---

### `DELETE /wishlist/deleteWishlist`

위시리스트 삭제

#### 요청
```http
DELETE /api/wishlist/deleteWishlist
Content-Type: application/json

{
  "userId": 1,
  "apiId": "1534",
  "contentMediaType": "1301"
}
```

#### 응답
```json
true
```

---

### `GET /wishlist/checkWishlist`

위시리스트 존재 여부 확인

#### 요청
```http
GET /api/wishlist/checkWishlist?user_id=1&api_id=1534&content_media_type=1301
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `user_id` | Long | ✅ | 사용자 ID |
| `api_id` | String | ✅ | 콘텐츠 API ID |
| `content_media_type` | String | ✅ | 콘텐츠 타입 |

#### 응답
```json
{
  "maxWishlistCount": 0,
  "wishlists": null
}
```

---

### `GET /wishlist/getWishlist`

위시리스트 목록 조회

#### 요청
```http
GET /api/wishlist/getWishlist?user_id=1&content_media_type=all&page_no=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `user_id` | Long | ✅ | 사용자 ID |
| `content_media_type` | String | ✅ | 필터 타입 (all, animation, drama, movie, comics 등) |
| `page_no` | Integer | ✅ | 페이지 번호 |

#### 응답
```json
{
  "aniWishlist": [
    {
      "userId": 123,
	  "contentMediaType": "1101",
      "displayMediaType": "1",
      "apiId": "19845",
      "title": "뽀롱뽀롱 뽀로로",
      "thumbnailImageUrl": "/thumbnail.jpg",
    },
  ],
  "dramaWishlist": [],
  "documentaryWishlist": [],
  "kidsWishlist": [],
  "newsWishlist": [],
  "varietyWishlist": [],
  "movieWishlist": [],
  "comicsWishlist": [],
}
```

---

## 8. Detail Information API

콘텐츠 상세 정보 API

### `GET /detail/information/getTvDetail`

TV 상세 정보 조회

#### 요청
```http
GET /api/detail/information/getTvDetail?series_id=1429&content_media_type=animation&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `series_id` | Integer | ✅ | TV 시리즈 ID |
| `content_media_type` | String | ✅ | 콘텐츠 타입 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "adult": false,
  "backdropPath": "/2meX1nMdScFOoV4370rqHWKmXhY.jpg",
  "homepage": "https://www.netflix.com/title/81040344",
  "originalLanguage": "ko",
  "id": 93405,
  "overview": "빚에 쫓기는 수백 명의 사람들이 서바이벌 게임에 뛰어든다. 거액의 상금으로 새로운 삶을 시작하기 위해. 하지만 모두 승자가 될 순 없는 법. 탈락하는 이들은 치명적인 결과를 각오해야 한다.",
  "posterPath": "/yACIAqAkSLkX4coHafpyLWAtQjw.jpg",
  "status": "Ended",
  "genres": [
    {
      "id": 10759,
      "name": "Action & Adventure"
    },
    {
      "id": 9648,
      "name": "미스터리"
    },
    {
      "id": 18,
      "name": "드라마"
    }
  ],
  "episodeRunTime": [],
  "firstAirDate": "2021-09-17",
  "languages": [
    "en",
    "ko",
    "ur"
  ],
  "lastAirDate": "2025-06-27",
  "lastEpisodeToAir": {
    "id": 5884557,
    "name": "사람은",
    "overview": "서둘러 섬으로 향하는 준호. 그사이 마지막 게임의 긴장감은 최고조에 달한다. 이제 게임의 끝이 보이는 순간, 남은 참가자들은 답을 찾지 못할 최악의 상황에 직면한다.",
    "voteAverage": 7.359,
    "voteCount": 99,
    "airDate": "2025-06-27",
    "episodeNumber": 6,
    "episodeType": "finale",
    "productionCode": "",
    "runTime": 0,
    "seasonNumber": 3,
    "showId": 93405,
    "stillPath": "/yHXKHLQdpUdJRVDTfCuycAPSJ01.jpg"
  },
  "name": "오징어 게임",
  "nextEpisodeToAir": null,
  "numberOfEpisodes": "22",
  "numberOfSeasons": "3",
  "originCountry": [
    "KR"
  ],
  "originalName": "오징어 게임",
  "seasons": [
    {
      "airDate": "2021-09-17",
      "episodeCount": 9,
      "id": 131977,
      "name": "시즌 1",
      "overview": "빚에 쫓기는 수백 명의 사람들이 서바이벌 게임에 뛰어든다. 거액의 상금으로 새로운 삶을 시작하기 위해. 하지만 모두 승자가 될 순 없는 법. 탈락하는 이들은 치명적인 결과를 각오해야 한다.",
      "posterPath": "/wgrW3fMgmzOxYcVHBek5usvr4MH.jpg",
      "seasonNumber": "1",
      "voteAverage": 8.3
    },
  ],
  "type": "Scripted",
  "credits": {
    "cast": [
      {
        "adult": false,
        "gender": 2,
        "id": 73249,
        "knownForDepartment": "Acting",
        "name": "이정재",
        "originalName": "이정재",
        "popularity": 4.4112,
        "profilePath": "/lx8oiTXL9lIx78KOXlrlvNfoz43.jpg",
        "castId": 0,
        "character": null,
        "creditId": null,
        "roles": [
          {
            "creditId": "68622d402334bf8c607b4d6d",
            "character": "Seong Gi-hun / Player 456",
            "episodeCount": "22"
          }
        ],
        "totalEpisodeCount": 22,
        "order": 1
      },
    ],
    "crew": [
      {
        "adult": false,
        "gender": 1,
        "id": 2200531,
        "knownForDepartment": "Art",
        "name": "채경선",
        "originalName": "채경선",
        "popularity": 1.9431,
        "profilePath": "/liRRaTF7vE1PVgWPR7n4o60Zzpk.jpg",
        "creditId": null,
        "jobs": [
          {
            "creditId": "688774aab357b167298a6fea",
            "job": "Art Direction",
            "episodeCount": "22"
          }
        ],
        "department": "Art",
        "job": null,
        "totalEpisodeCount": 22
      },
    ]
  },
  "aggregateCredits": null,
  "genreIds": [
    10759,
    9648,
    18
  ],
  "link": "https://www.themoviedb.org/tv/93405/watch?locale=KR",
  "starRatingAverage": null,
  "wishlisted": false
}
```

---

### `GET /detail/information/getMovieDetail`

영화 상세 정보 조회

#### 요청
```http
GET /api/detail/information/getMovieDetail?movie_id=157336&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `movie_id` | Integer | ✅ | 영화 ID |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "adult": false,
  "backdropPath": "/9BBTo63ANSmhC4e6r62OJFuK2GL.jpg",
  "homepage": "",
  "originalLanguage": "en",
  "id": 24428,
  "overview": "에너지원 큐브를 이용한 적의 등장으로 인류가 위험에 처하자 국제평화유지기구인 쉴드의 국장 닉 퓨리는 어벤져스 작전을 위해 전 세계에 흩어져 있던 슈퍼히어로들을 찾아나선다...",
  "posterPath": "/krgjV3rJtBcEpQehODKXNCt6uFL.jpg",
  "status": "Released",
  "genres": [
    {
      "id": 878,
      "name": "SF"
    },
    {
      "id": 28,
      "name": "액션"
    },
    {
      "id": 12,
      "name": "모험"
    }
  ],
  "imdbId": "tt0848228",
  "originalTitle": "The Avengers",
  "releaseDate": "2012-04-25",
  "runtime": 142,
  "title": "어벤져스",
  "credits": {
    "cast": [
      {
        "adult": false,
        "gender": 2,
        "id": 3223,
        "knownForDepartment": "Acting",
        "name": "로버트 다우니 주니어",
        "originalName": "Robert Downey Jr.",
        "popularity": 10.4224,
        "profilePath": "/5qHNjhtjMD4YWH3UP0rm4tKwxCL.jpg",
        "castId": 46,
        "character": "Tony Stark / Iron Man",
        "creditId": "52fe4495c3a368484e02b251",
        "roles": null,
        "totalEpisodeCount": 0,
        "order": 0
      },
    ],
    "crew": [
      {
        "adult": false,
        "gender": 2,
        "id": 12891,
        "knownForDepartment": "Writing",
        "name": "조스 웨던",
        "originalName": "Joss Whedon",
        "popularity": 1.6868,
        "profilePath": "/mVvpZnKYKSCtkOQixQnOonV5kv3.jpg",
        "creditId": "52fe4495c3a368484e02b1ab",
        "jobs": null,
        "department": "Writing",
        "job": "Screenplay",
        "totalEpisodeCount": 0
      },
    ]
  },
  "genreIds": [
    878,
    28,
    12
  ],
  "link": "https://www.themoviedb.org/movie/24428-the-avengers/watch?locale=KR",
  "starRatingAverage": null,
  "wishlisted": true
}
```

---

### `GET /detail/information/getComicsDetail`

만화 상세 정보 조회

#### 요청
```http
GET /api/detail/information/getComicsDetail?comics_id=87216&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `comics_id` | Integer | ✅ | 만화 ID |
| `page` | Integer | ✅ | 캐릭터 페이지 번호 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "adult": false,
  "backdropPath": "https://s4.anilist.co/file/anilistcdn/media/manga/cover/medium/bx87216-c9bSNVD10UuD.png",
  "homepage": "https://anilist.co/manga/87216",
  "originalLanguage": null,
  "id": 87216,
  "overview": "The setting is Taisho era Japan. Tanjirou is a kindhearted young boy who lived peacefully with his family as a coal seller. Their normal life changes completely when his family is slaughtered by demons. The only other survivor, Tanjirou's younger sister Nezuko, has become a ferocious demon. In order to return Nezuko to normal and get revenge on the demon that killed their family, the two of them depart on a journey. From a young talent, an adventure tale of blood and swords begins!\n<br><br>\n(Source: Shonen Jump)\n<br><br>\n<i>Notes:<br>\n- Includes two extra chapters.<br> \n- Nominated to the 24th and 25th Annual Tezuka Osamu Cultural Prize.</i>",
  "posterPath": "https://s4.anilist.co/file/anilistcdn/media/manga/cover/large/bx87216-c9bSNVD10UuD.png",
  "status": "FINISHED",
  "title": "Kimetsu no Yaiba",
  "synonyms": [
    "KnY",
    "Guardianes de la Noche",
    "Miecz zabójcy demonów",
    "Les Rôdeurs de la nuit",
    "İblis Keser",
    "Zabiják démonů",
    "귀멸의 칼날",
    "قاتل الشياطين",
    "ดาบพิฆาตอสูร",
    "Thanh gươm diệt quỷ",
    "Guardians de la Nit",
    "Истребитель демонов",
    "Ubica demona",
    "鬼滅之刃"
  ],
  "comicsGenres": [
    "Action",
    "Adventure",
    "Drama",
    "Supernatural"
  ],
  "genreIds": [
    28,
    12,
    18,
    0
  ],
  "characters": {
    "pageInfo": {
      "total": 134,
      "lastPage": 6,
      "currentPage": 1,
      "hasNextPage": true,
      "perPage": true
    },
    "edges": [
      {
        "id": 152245,
        "role": "MAIN",
        "node": {
          "id": 126071,
          "image": {
            "large": "https://s4.anilist.co/file/anilistcdn/character/large/b126071-BTNEc1nRIv68.png",
            "medium": "https://s4.anilist.co/file/anilistcdn/character/medium/b126071-BTNEc1nRIv68.png"
          },
          "name": {
            "full": "Tanjirou Kamado",
            "userPreferred": "Tanjirou Kamado",
            "alternative": null,
            "alternativeSpoiler": null,
            "native": "竈門炭治郎"
          },
          "age": "13-16",
          "gender": "Male",
          "description": "__Height:__ 165 cm (5'5\")\n__Combat Style:__ Water Breathing & ~!Sun Breathing!~\n\nTanjirou is kind by nature and has been described by others as having very gentle eyes. He has a great deal of determination and will not give up once he has a goal to achieve, an example being finding a cure for Nezuko. Even though he is relatively strong on his own, he isn't opposed to asking others for help when he needs it. He is very protective of his friends and even more so of his younger sister. His biggest attribute is his ability to empathize with anyone, even demons.\n\n~!Eventually, he discovers that he is a legendary Sun Breathing user.!~",
          "bloodType": null,
          "dateOfBirth": {
            "year": 0,
            "month": 7,
            "day": 14
          },
          "favourites": 15334,
          "siteUrl": "https://anilist.co/character/126071",
          "favouriteBlocked": false,
          "favourite": false
        }
      },
    ]
  },
  "staff": {
    "pageInfo": {
      "total": 20,
      "lastPage": 1,
      "currentPage": 1,
      "hasNextPage": false,
      "perPage": true
    },
    "edges": [
      {
        "id": 86495,
        "role": "Story & Art",
        "node": {
          "id": 119973,
          "age": 36,
          "gender": null,
          "bloodType": null,
          "dateOfBirth": null,
          "dateOfDeath": null,
          "homeTown": null,
          "name": {
            "full": "Koyoharu Gotouge",
            "userPreferred": "Koyoharu Gotouge",
            "alternative": null,
            "alternativeSpoiler": null,
            "native": "吾峠呼世晴 "
          },
          "image": {
            "color": null,
            "medium": "https://s4.anilist.co/file/anilistcdn/staff/medium/n119973-pzMtyCVGBWNt.jpg",
            "large": "https://s4.anilist.co/file/anilistcdn/staff/large/n119973-pzMtyCVGBWNt.jpg",
            "extraLarge": null
          },
          "siteUrl": null,
          "description": null,
          "primaryOccupations": null,
          "yearsActive": null
        }
      },
    ]
  },
  "volumes": 23,
  "chapters": 207,
  "startDate": "2016/02/15",
  "wishlisted": true
}
```

---

### `GET /detail/information/getComicsCharacterList`

만화 캐릭터 목록 조회

#### 요청
```http
GET /api/detail/information/getComicsCharacterList?comics_id=87216&page=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `comics_id` | Integer | ✅ | 만화 ID |
| `page` | Integer | ✅ | 페이지 번호 |

#### 응답
```json
{
  "pageInfo": {
    "total": 134,
    "lastPage": 6,
    "currentPage": 1,
    "hasNextPage": true,
    "perPage": true
  },
  "edges": [
    {
      "id": 152245,
      "role": "MAIN",
      "node": {
        "id": 126071,
        "image": {
          "large": "https://s4.anilist.co/file/anilistcdn/character/large/b126071-BTNEc1nRIv68.png",
          "medium": "https://s4.anilist.co/file/anilistcdn/character/medium/b126071-BTNEc1nRIv68.png"
        },
        "name": {
          "full": "Tanjirou Kamado",
          "userPreferred": "Tanjirou Kamado",
          "alternative": null,
          "alternativeSpoiler": null,
          "native": "竈門炭治郎"
        },
        "age": "13-16",
        "gender": "Male",
        "description": "__Height:__ 165 cm (5'5\")\n__Combat Style:__ Water Breathing & ~!Sun Breathing!~\n\nTanjirou is kind by nature and has been described by others as having very gentle eyes. He has a great deal of determination and will not give up once he has a goal to achieve, an example being finding a cure for Nezuko. Even though he is relatively strong on his own, he isn't opposed to asking others for help when he needs it. He is very protective of his friends and even more so of his younger sister. His biggest attribute is his ability to empathize with anyone, even demons.\n\n~!Eventually, he discovers that he is a legendary Sun Breathing user.!~",
        "bloodType": null,
        "dateOfBirth": {
          "year": 0,
          "month": 7,
          "day": 14
        },
        "favourites": 15334,
        "siteUrl": "https://anilist.co/character/126071",
        "favouriteBlocked": false,
        "favourite": false
      }
    },
  ]
}
```

---

### `GET /detail/information/getComicsStaffList`

만화 스태프 목록 조회

#### 요청
```http
GET /api/detail/information/getComicsStaffList?comics_id=87216&page=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `comics_id` | Integer | ✅ | 만화 ID |
| `page` | Integer | ✅ | 페이지 번호 |

#### 응답
```json
{
  "pageInfo": {
    "total": 20,
    "lastPage": 1,
    "currentPage": 1,
    "hasNextPage": false,
    "perPage": true
  },
  "edges": [
    {
      "id": 86495,
      "role": "Story & Art",
      "node": {
        "id": 119973,
        "age": 36,
        "gender": null,
        "bloodType": null,
        "dateOfBirth": null,
        "dateOfDeath": null,
        "homeTown": null,
        "name": {
          "full": "Koyoharu Gotouge",
          "userPreferred": "Koyoharu Gotouge",
          "alternative": null,
          "alternativeSpoiler": null,
          "native": "吾峠呼世晴 "
        },
        "image": {
          "color": null,
          "medium": "https://s4.anilist.co/file/anilistcdn/staff/medium/n119973-pzMtyCVGBWNt.jpg",
          "large": "https://s4.anilist.co/file/anilistcdn/staff/large/n119973-pzMtyCVGBWNt.jpg",
          "extraLarge": null
        },
        "siteUrl": null,
        "description": null,
        "primaryOccupations": null,
        "yearsActive": null
      }
    },
  ]
}
```

---

## 9. Detail Comments API

콘텐츠 댓글 관리 API (일부 인증 필요)

### `POST /detail/comments/saveComment`

댓글 등록 (인증 필요)

#### 요청
```http
POST /api/detail/comments/saveComment
Content-Type:  application/json

{
  "contentMediaType": "animation",
  "apiId": "1429",
  "genreIds": [16, 10765],
  "title": "진격의 거인",
  "thumbnailImageUrl": "/thumbnail.jpg",
  "provider": "NAVER",
  "providerId": "user123",
  "nickname": "홍길동",
  "starRating": 5.0,
  "comment": "정말 재미있게 봤습니다! ",
  "good": 0,
  "bad": 0
}
```

**요청 바디**

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `contentMediaType` | String | ✅ | 콘텐츠 타입 |
| `apiId` | String | ✅ | 콘텐츠 API ID |
| `genreIds` | List<Integer> | ✅ | 장르 ID 목록 |
| `title` | String | ✅ | 콘텐츠 제목 |
| `thumbnailImageUrl` | String | ❌ | 썸네일 URL |
| `provider` | String | ✅ | 로그인 제공자 (NAVER, KAKAO) |
| `providerId` | String | ✅ | 사용자 고유 ID |
| `nickname` | String | ✅ | 닉네임 |
| `starRating` | BigDecimal | ✅ | 별점 (0.0 ~ 5.0, 소수점 1자리) |
| `comment` | String | ✅ | 댓글 내용 (최대 500자) |
| `good` | Long | ❌ | 추천 수 (기본값: 0) |
| `bad` | Long | ❌ | 비추천 수 (기본값:  0) |

#### 응답
```json
true
```

---

### `PUT /detail/comments/updateComment`

댓글 수정 (인증 필요)

#### 요청
```http
PUT /api/detail/comments/updateComment
Content-Type:  application/json

{
  "commentId": 456,
  "contentMediaType":  "animation",
  "apiId": "1429",
  "providerId": "user123",
  "nickname": "홍길동",
  "starRating": 4.5,
  "comment":  "수정된 댓글 내용입니다.",
  "good": 12,
  "bad": 1
}
```

**요청 바디**

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `commentId` | Long | ✅ | 댓글 ID |
| `contentMediaType` | String | ✅ | 콘텐츠 타입 |
| `apiId` | String | ✅ | 콘텐츠 API ID |
| `providerId` | String | ✅ | 사용자 고유 ID |
| `nickname` | String | ✅ | 닉네임 |
| `starRating` | BigDecimal | ✅ | 별점 |
| `comment` | String | ✅ | 댓글 내용 |
| `good` | Long | ❌ | 추천 수 |
| `bad` | Long | ❌ | 비추천 수 |

#### 응답
```json
true
```

---

### `DELETE /detail/comments/deleteComment`

댓글 삭제 (인증 필요)

#### 요청
```http
DELETE /api/detail/comments/deleteComment?comment_id=456
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `comment_id` | Long | ✅ | 댓글 ID |

#### 응답
```json
true
```

---

### `GET /detail/comments/getCommentList`

댓글 목록 조회

#### 요청
```http
GET /api/detail/comments/getCommentList?content_media_type=1101&api_id=1429&page=1&provider_id=user123
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `content_media_type` | String | ✅ | 콘텐츠 타입 |
| `api_id` | String | ✅ | 콘텐츠 API ID |
| `page` | Integer | ❌ | 페이지 번호 (기본값:  1) |
| `provider_id` | String | ❌ | 사용자 고유 ID (본인 댓글 표시용) |

#### 응답
```json
{
  "totalElements": 125,
  "responseList": [
    {
      "commentId": 456,
      "contentMediaType":  "animation",
      "apiId": "1429",
      "providerId": "user***",
      "nickname": "홍길동",
      "starRating": 5.0,
      "comment":  "정말 재미있게 봤습니다!",
      "good": 12,
      "bad": 1,
      "createTime": "2026-01-01T15:30:00"
    },
    {
      "commentId": 455,
      "contentMediaType":  "animation",
      "apiId": "1429",
      "providerId": "user***",
      "nickname": "김철수",
      "starRating": 4.5,
      "comment": "스토리가 탄탄합니다.",
      "good": 8,
      "bad": 0,
      "createTime": "2026-01-01T14:20:00"
    }
  ]
}
```

---

### `GET /detail/comments/getStarRatingAverage`

평균 별점 조회

#### 요청
```http
GET /api/detail/comments/getStarRatingAverage?content_media_type=1101&api_id=1429
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `content_media_type` | String | ✅ | 콘텐츠 타입 |
| `api_id` | String | ✅ | 콘텐츠 API ID |

#### 응답
```json
4.8
```

**설명**: 해당 콘텐츠의 모든 사용자 평가 평균 (소수점 1자리)

---

## 10. Detail Recommendation API

추천 작품 조회 API

### `GET /detail/recommendation/getTvRecommendations`

TV 추천 작품 조회

#### 요청
```http
GET /api/detail/recommendation/getTvRecommendations?series_id=93405&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `series_id` | Integer | ✅ | TV 시리즈 ID |
| `page` | Integer | ❌ | 페이지 번호 (기본값:  1) |
| `user_id` | Long | ❌ | 사용자 ID (위시리스트 표시용) |

#### 응답
```json
{
  "page": 1,
  "results": [
    {
      "adult": false,
      "backdropPath": "/bKxiLRPVWe2nZXCzt6JPr5HNWYm.jpg",
      "genreIds": [
        9648,
        18,
        10759
      ],
      "id": 110316,
      "originalLanguage": "ja",
      "overview": "이곳은 또 다른 도쿄, 치명적인 게임의 배경. 그 세계로 세 청년이 던져진다. 무의미한 세월을 보내던 게이머와 두 친구. 선택의 여지는 없다. 살고 싶다면 싸워야 한다.",
      "popularity": 42.7646,
      "posterPath": "/u3GIRjeqIKEf6kqsrsA253ikYJs.jpg",
      "voteAverage": 8.13,
      "voteCount": 2567,
      "originCountry": [
        "JP"
      ],
      "originalName": "今際の国のアリス",
      "firstAirDate": "2020-12-10",
      "name": "아리스 인 보더랜드",
      "contentMediaType": "1102",
      "wishlisted": false
    },
  ],
  "totalPages": 2,
  "totalResults": 40
}
```

---

### `GET /detail/recommendation/getMovieRecommendations`

영화 추천 작품 조회

#### 요청
```http
GET /api/detail/recommendation/getMovieRecommendations?movie_id=24428&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `movie_id` | Integer | ✅ | 영화 ID |
| `page` | Integer | ❌ | 페이지 번호 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "page": 1,
  "results": [
    {
      "adult": false,
      "backdropPath": "/kIBK5SKwgqIIuRKhhWrJn3XkbPq.jpg",
      "genreIds": [
        28,
        12,
        878
      ],
      "id": 99861,
      "originalLanguage": "en",
      "overview": "토니 스타크는 뉴욕전쟁 때와 같은 사태가 벌어지지 않도록 한때 가동하려다 중단된 휴면 상태의 평화 유지 프로그램을 작동 시키려 한다. 배너 박사와 함께 지구를 지킬 최강의 인공지능 울트론을 탄생시키게 되지만, 울트론은 예상과 다르게 지배를 벗어나 폭주하기 시작하고 어벤져스는 지구의 운명이 걸린 거대한 시험대에 오르게 된다. 울트론이 자신을 복제해 위협을 가하자 이를 저지하기 위해 아이언맨, 캡틴 아메리카, 토르, 헐크, 블랙위도우, 호크아이 등으로 구성된 어벤져스와 새로 합류하게 되는 퀵 실버, 스칼렛 위치 남매와 불안한 동맹을 맺는다.",
      "popularity": 18.4484,
      "posterPath": "/y8pY5MIzpPAnF5vYUNm1tw1AzL3.jpg",
      "voteAverage": 7.271,
      "voteCount": 23970,
      "originalTitle": "Avengers: Age of Ultron",
      "releaseDate": "2015-04-22",
      "title": "어벤져스: 에이지 오브 울트론",
      "video": false,
      "contentMediaType": "1201",
      "wishlisted": false
    },
  ],
  "totalPages": 2,
  "totalResults": 40
}
```

---

### `GET /detail/recommendation/getComicsRecommendations`

만화 추천 작품 조회

#### 요청
```http
GET /api/detail/recommendation/getComicsRecommendations?media_id=1534&page=1&user_id=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `media_id` | Integer | ✅ | 만화 미디어 ID |
| `page` | Integer | ❌ | 페이지 번호 |
| `user_id` | Long | ❌ | 사용자 ID |

#### 응답
```json
{
  "results": [
    {
      "adult": false,
      "backdropPath": "https://s4.anilist.co/file/anilistcdn/media/manga/cover/medium/bx108817-S8hrTFoS2sfZ.jpg",
      "genreIds": [
        28,
        12,
        0
      ],
      "id": 108817,
      "originalLanguage": null,
      "overview": null,
      "popularity": null,
      "posterPath": "https://s4.anilist.co/file/anilistcdn/media/manga/cover/large/bx108817-S8hrTFoS2sfZ.jpg",
      "voteAverage": null,
      "voteCount": 0,
      "title": "Kimetsu no Yaiba: Tomioka Giyuu Gaiden",
      "contentMediaType": "2101",
      "wishlisted": false
    },
  ]
}
```

**응답 필드**

| 필드 | 타입 | 설명 |
|------|------|------|
| `results` | List<DTO> | 추천 만화 목록 (페이지네이션 없음) |
| `averageScore` | Integer | 평균 점수 (0-100) |

---

## 11. My Comments API

사용자 댓글 관리 API (인증 필요)

### `GET /my/comments/getMyCommentList`

내 댓글 목록 조회

#### 요청
```http
GET /api/my/comments/getMyCommentList?user_id=1&page_no=1
```

**파라미터**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `user_id` | Long | ✅ | 사용자 ID |
| `page_no` | Integer | ✅ | 페이지 번호 |

#### 응답
```json
{
  "comments": [
    {
      "commentId": 456,
      "contentId": 1534,
	  "contentMediaType": "1101",
	  "apiId": "1429",
      "title": "진격의 거인",
      "thumbnailImageUrl": "/thumbnail.jpg",
      "comment": "정말 재미있게 봤습니다!",
      "starRating": 5.0,
      "createTime": "2026-01-01T15:30:00"
    }
  ],
  "totalPages": 1,
  "totalElements": 10
}
```

---

## API별 추가 설정

### Rate Limiting

요청 제한은 Redis를 사용하여 Device ID + URI 기반으로 적용됩니다.

#### 기본 설정

| 항목 | 값 |
|------|-----|
| **기본 제한** | 60회/분 |
| **제한 방식** | Device ID + URI |
| **저장소** | Redis |
| **응답 코드** | 429 Too Many Requests |

#### 엔드포인트별 제한

##### App API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/app/getCsrfToken` | 20회/분 | CSRF 토큰 조회 |
| `/app/getMediaTypes` | 20회/분 | 미디어 타입 조회 |
| `/app/setAdultFlg` | 20회/분 | 성인 콘텐츠 플래그 설정 |
| `/app/clearAdultFlg` | 20회/분 | 성인 콘텐츠 플래그 해제 |

##### Character API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/character/getCharacter` | 60회/분 | 캐릭터 상세 조회 |
| `/character/getStaff` | 60회/분 | 스태프 상세 조회 |

##### Detail Comments API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/detail/comments/saveComment` | 10회/분 | 댓글 등록 |
| `/detail/comments/updateComment` | 10회/분 | 댓글 수정 |
| `/detail/comments/deleteComment` | 10회/분 | 댓글 삭제 |
| `/detail/comments/getCommentList` | 100회/분 | 댓글 목록 조회 |
| `/detail/comments/getStarRatingAverage` | 60회/분 | 평균 별점 조회 |

##### Detail Information API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/detail/information/getTvDetail` | 60회/분 | TV 상세 조회 |
| `/detail/information/getMovieDetail` | 60회/분 | 영화 상세 조회 |
| `/detail/information/getComicsDetail` | 60회/분 | 만화 상세 조회 |
| `/detail/information/getComicsCharacterList` | 100회/분 | 만화 캐릭터 목록 조회 (기본값) |
| `/detail/information/getComicsStaffList` | 100회/분 | 만화 스태프 목록 조회 (기본값) |

##### Detail Recommendation API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/detail/recommendation/getTvRecommendations` | 100회/분 | TV 추천 작품 조회 (기본값) |
| `/detail/recommendation/getMovieRecommendations` | 100회/분 | 영화 추천 작품 조회 (기본값) |
| `/detail/recommendation/getComicsRecommendations` | 100회/분 | 만화 추천 작품 조회 (기본값) |

##### Home API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/home/rankings` | 60회/분 | 콘텐츠 랭킹 조회 (기본값) |

##### Login API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/login/getNaverLoginInfo` | 10회/분 | 네이버 로그인 (기본값) |
| `/login/updateNaverLoginInfo` | 10회/분 | 네이버 토큰 갱신 (기본값) |
| `/login/getNaverUserInfo` | 10회/분 | 네이버 유저 정보 조회 (기본값) |
| `/login/deleteNaverToken` | 10회/분 | 네이버 토큰 삭제 (기본값) |
| `/login/getKakaoLoginInfo` | 10회/분 | 카카오 로그인 (기본값) |
| `/login/updateKakaoLoginInfo` | 10회/분 | 카카오 토큰 갱신 (기본값) |
| `/login/getKakaoUserInfo` | 10회/분 | 카카오 유저 정보 조회 (기본값) |
| `/login/deleteKakaoToken` | 10회/분 | 카카오 토큰 삭제 (기본값) |

##### My API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/my/comments/getMyCommentList` | 60회/분 | 내 댓글 목록 조회 (기본값) |

##### Person API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/person/getPersonDetails` | 60회/분 | 인물 상세 정보 조회 (기본값) |

##### Search API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/search/searchKeyword` | 180회/분 | 검색어 자동완성 |
| `/search/searchVideo` | 60회/분 | 비디오 통합 검색 (기본값) |
| `/search/searchAni` | 100회/분 | 애니메이션 검색 (기본값) |
| `/search/searchTvExceptAni` | 100회/분 | TV 검색 (애니 제외) (기본값) |
| `/search/searchMovie` | 100회/분 | 영화 검색 (기본값) |
| `/search/searchComics` | 100회/분 | 만화 검색 (기본값) |

##### Wishlist API

| 엔드포인트 | 제한 | 설명 |
|-----------|------|------|
| `/wishlist/saveWishlist` | 100회/분 | 위시리스트 등록 (기본값) |
| `/wishlist/deleteWishlist` | 60회/분 | 위시리스트 삭제 (기본값) |
| `/wishlist/checkWishlist` | 100회/분 | 위시리스트 존재 여부 확인 (기본값) |
| `/wishlist/getWishlist` | 60회/분 | 위시리스트 목록 조회 (기본값) |

#### 제한 초과 시 응답

```json
{
  "path": "/api/search/searchKeyword",
  "status": 429,
  "message": "Too many requests",
  "name": "Rate Limit Error"
}
```

**응답 헤더**
- `Retry-After`: 재시도 가능 시간 (초)

#### 주요 특징

- **분산 처리**: Redis를 사용하여 다중 인스턴스 환경에서도 일관된 제한 적용
- **키 생성**: `Device ID + URI` 조합으로 고유 키 생성
- **TTL 관리**: Redis에 자동 만료 시간 설정 (60초)
- **부하 방지**: 악의적인 요청이나 과도한 API 호출 차단

---

### 캐싱

다음 API는 캐싱이 적용됩니다:

#### Core API

| 캐시명 | API | 캐시 시간 | 최대 크기 |
|--------|-----|----------|----------|
| `translate` | DeepL 번역 | 60분 | 2000개 |
| `tvGenre` | TV 장르 목록 | 1440분 (24시간) | 100개 |
| `movieGenre` | 영화 장르 목록 | 1440분 (24시간) | 100개 |

#### Character API

| 캐시명 | API | 캐시 시간 | 최대 크기 |
|--------|-----|----------|----------|
| `character` | 캐릭터 상세 | 720분 (12시간) | 1000개 |
| `staff` | 스태프 상세 | 720분 (12시간) | 1000개 |

#### Detail Information API

| 캐시명 | API | 캐시 시간 | 최대 크기 |
|--------|-----|----------|----------|
| `tvDetail` | TV 상세 정보 | 180분 (3시간) | 1000개 |
| `movieDetail` | 영화 상세 정보 | 180분 (3시간) | 1000개 |
| `comicsDetail` | 만화 상세 정보 | 180분 (3시간) | 1000개 |
| `comicsCharacterList` | 만화 캐릭터 목록 | 720분 (12시간) | 1000개 |
| `comicsStaffList` | 만화 스태프 목록 | 720분 (12시간) | 1000개 |

#### Detail Recommendation API

| 캐시명 | API | 캐시 시간 | 최대 크기 |
|--------|-----|----------|----------|
| `tmdbTvRecommendations` | TV 추천 작품 | 60분 | 1000개 |
| `tmdbMovieRecommendations` | 영화 추천 작품 | 60분 | 1000개 |
| `anilistComicsRecommendations` | 만화 추천 작품 | 60분 | 1000개 |

#### Person API

| 캐시명 | API | 캐시 시간 | 최대 크기 |
|--------|-----|----------|----------|
| `personDetails` | 인물 상세 정보 | 180분 (3시간) | 1000개 |

#### Search API

| 캐시명 | API | 캐시 시간 | 최대 크기 |
|--------|-----|----------|----------|
| `searchKeyword` | 검색어 자동완성 | 10분 | 2000개 |
| `searchVideo` | 비디오 통합 검색 | 15분 | 1500개 |
| `searchAni` | 애니메이션 검색 | 15분 | 2000개 |
| `searchTvExceptAni` | TV 검색 (애니 제외) | 15분 | 2000개 |
| `searchMovie` | 영화 검색 | 15분 | 2000개 |
| `searchComics` | 만화 검색 | 15분 | 2000개 |

#### 기본 캐시

| 설정 | 값 |
|------|-----|
| **기본 캐시 시간** | 15분 |
| **기본 최대 크기** | 1000개 |

**캐시 전략**
- **로컬 캐시**: Caffeine (애플리케이션 메모리)
- **분산 캐시**: Redis (Rate Limiting)
- **만료 정책**: expire-after-write (쓰기 후 만료)
- **크기 제한**: maximum-size (LRU 방식으로 제거)

---

### 외부 API 설정

#### TMDB API

| 설정 | 값 |
|------|-----|
| **Connection Request Timeout** | 10초 |
| **Response Timeout** | 15초 |
| **Max Connections (Total)** | 80 |
| **Max Connections (Per Route)** | 20 |
| **메인 페이지 표시 개수** | 10개 |
| **자동완성 표시 개수** | 15개 |
| **병렬 처리 페이지** | 2페이지 |

#### AniList API

| 설정 | 값 |
|------|-----|
| **Connection Request Timeout** | 10초 |
| **Response Timeout** | 15초 |
| **Max Connections (Total)** | 80 |
| **Max Connections (Per Route)** | 20 |
| **메인 페이지 표시 개수** | 12개 |
| **전체보기 페이지 표시 개수** | 18개 |
| **캐릭터 페이지 표시 개수** | 25개 |

#### DeepL API

| 설정 | 값 |
|------|-----|
| **Connection Request Timeout** | 10초 |
| **Response Timeout** | 15초 |
| **Max Connections (Total)** | 80 |
| **Max Connections (Per Route)** | 20 |
---

### Swagger UI

API 문서는 Swagger UI에서도 확인 가능합니다:

```
http://localhost:8080/swagger-ui/index.html
```

---

**Last Updated**: 2026-01-04  
**Version**: 1.0.0