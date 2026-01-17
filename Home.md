# Content Hub

> 영화, TV 시리즈, 애니메이션, 만화 등 다양한 미디어 콘텐츠를 통합 검색하고 관리하는 웹 애플리케이션입니다.

---
## 웹 어플리케이션 접속
- https://content-hub.info/

---

## 목차

- [프로젝트 소개](#프로젝트-소개)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [시스템 아키텍처](#시스템-아키텍처)
- [프로젝트 구조](#프로젝트-구조)
- [데이터베이스 설계](#데이터베이스-설계)
- [API 연동](#api-연동)
- [보안 및 성능](#보안-및-성능)
- [개발 환경](#개발-환경)
- [배포 및 인프라](#배포-및-인프라)
- [모니터링](#모니터링)
- [시작하기](#시작하기)
- [라이선스](#라이선스)

---

## 프로젝트 소개

**Content Hub**는 다양한 미디어 콘텐츠를 하나의 플랫폼에서 통합 검색할 수 있는 개인 포트폴리오 프로젝트입니다. 

### 프로젝트 배경
- 여러 플랫폼에 흩어진 콘텐츠 정보를 한곳에서 검색
- 개인화된 위시리스트 관리
- 사용자 간 평가 및 의견 공유
- 다국어 지원을 통한 글로벌 콘텐츠 접근성 향상

### 프로젝트 목표
- **통합 검색**: TMDB와 AniList API를 활용한 포괄적인 콘텐츠 검색
- **사용자 경험**: 직관적인 UI/UX 및 반응형 디자인
- **유지보수/확장성**: 유지보수 및 확장성을 고려한 설계
- **성능 최적화**: 스프링 캐시 및 비동기 처리

---

## 주요 기능

### 1️. 콘텐츠 검색 및 탐색

#### 통합 검색
- 실시간 자동완성 키워드 검색 지원
- 애니메이션/드라마/영화/다큐멘터리/뉴스/키즈/버라이어티/만화 카테고리별 검색
- 실시간 콘텐츠 인기도 순위 확인
- 성인 콘텐츠 필터링 옵션
- TMDB API 연동을 통한 다국어(KO, EN, JP) 검색 지원
- 페이지네이션 및 무한 스크롤

### 2️. 상세 정보 조회

#### TV 시리즈 & 영화
- 기본 정보 (줄거리, 장르, 개봉일, 상태)
- 출연진 및 제작진 정보
- 시청 가능한 OTT 플랫폼 정보
- 관련 작품 추천

#### 만화
- Anilist GraphQL API를 통한 상세 정보
- 캐릭터 정보 (나이, 성별, 생일, 설명)
- 스태프 정보 (작가, 일러스트레이터 등)
- 관련 작품 추천

#### 인물 정보
- 배우, 감독, 성우 등의 상세 프로필
- 출연 작품 목록
- 경력 및 수상 내역 등

### 3️. 사용자 인터랙션

#### 소셜 로그인
- **네이버 OAuth 2.0**: 간편 로그인 및 회원가입
- **카카오 OAuth 2.0**: 카카오 계정 연동
- **JWT 토큰 인증**: 액세스 토큰 + 리프레시 토큰 방식
- **쿠키 기반 세션 관리**: HttpOnly, Secure 옵션 적용

#### 위시리스트
- **즐겨찾기 추가/삭제**: 최대 500개 등록 가능
- **위시리스트 조회**: 개인화된 콘텐츠 목록 관리
- **중복 등록 방지**: 자동 검증 시스템

#### 댓글 및 평가
- **별점 평가**: 0. 5점 단위 평가 (0~5점)
- **댓글 작성**: 최대 500자 리뷰 작성
- **댓글 수정/삭제**: 본인 댓글 관리
- **공감/비공감**: 커뮤니티 피드백 시스템 (※추후 기능 추가 예정)
- **평균 별점 표시**: 전체 사용자 평가 집계

### 4️. 다국어 지원
- **DeepL API 연동**: 자동 번역 기능
- **i18n 지원**: 프론트엔드 다국어 UI (※현재는 한국어만, 추후 확장 예정)

### 5️. 보안 및 성능

#### 보안 기능
- **CSRF 보호**: 토큰 기반 요청 검증
- **Rate Limiting**: 디바이스 기반 요청 제한
- **Spring Security**: 인증/인가 관리
- **Secure Cookie**: 프로덕션 환경 HTTPS 적용

#### 성능 최적화
#### 백엔드
- **캐싱**: Caffeine Cache를 활용하여 외부 API 응답 데이터 캐싱
- **비동기 처리**: WebClient를 활용한 병렬 API 호출
#### 프론트엔드
- **캐싱**: react-qeury 캐시 활용
- **렌더링**: React.memo를 통한 리렌더링 방지 및 Intersection Observer 기반의 무한 스크롤 구현
- **UX**: Lazy Loading & Suspense를 활용한 코드 분리로 초기 로딩 속도 최적화

---

## 기술 스택

### Frontend

| 분류 | 기술 | 버전 | 설명 |
|------|------|------|------|
| **Framework** | React | 19.0.0 | UI 라이브러리 |
| **Language** | TypeScript | 5.7.2 | 타입 안정성 |
| **Build Tool** | Vite | 6.2.0 | 빠른 빌드 및 HMR |
| **Styling** | TailwindCSS | 4.1.3 | 유틸리티 기반 CSS |
| **State Management** | Zustand | 5.0.4 | 경량 상태 관리 |
| **Data Fetching** | TanStack Query | 5.75.0 | 서버 상태 관리 |
| **Routing** | React Router | 7.5.0 | SPA 라우팅 |
| **Form** | React Hook Form + Zod | 7.55.0 / 3.24.2 | 폼 검증 |
| **HTTP Client** | Axios | 1.8.4 | REST API 클라이언트 |
| **i18n** | react-i18next | 15.4.1 | 다국어 지원 |
| **Monitoring** | Sentry | 10.19.0 | 에러 트래킹 |
| **Testing** | Vitest + Testing Library | 4.0.14 | 단위/통합 테스트 |
| **Code Quality** | ESLint + Prettier | 9.39.1 / 3.6.2 | 린팅 및 포맷팅 |

### Backend

| 분류 | 기술 | 버전 | 설명 |
|------|------|------|------|
| **Framework** | Spring Boot | 3. 4.4 | 웹 애플리케이션 프레임워크 |
| **Language** | Java | 21 | LTS 버전 |
| **ORM** | Spring Data JPA | - | 데이터 접근 계층 |
| **Database** | PostgreSQL | 17 | 관계형 데이터베이스 |
| **Cache** | Redis + Caffeine | - | 분산/로컬 캐시 |
| **Migration** | Flyway | - | 데이터베이스 버전 관리 |
| **Security** | Spring Security + JWT | - | 인증/인가 |
| **HTTP Client** | Apache HttpClient 5 | 5.5 | 외부 API 호출 |
| **Reactive** | Spring WebFlux | - | 비동기 처리 |
| **Validation** | Hibernate Validator | - | 입력 검증 |
| **Mapping** | MapStruct | 1.6.3 | DTO 매핑 |
| **Monitoring** | Spring Actuator | - | 헬스체크 및 메트릭 |
| **Documentation** | SpringDoc OpenAPI | 2.7.0 | API 문서 자동 생성 |
| **Code Quality** | SonarQube + JaCoCo | - | 코드 분석 및 커버리지 |

### Infrastructure

| 분류 | 기술 | 설명 |
|------|------|------|
| **Container** | Docker + Docker Compose | 컨테이너화 및 오케스트레이션 |
| **Web Server** | Nginx | 리버스 프록시 및 정적 파일 서빙 |
| **SSL/TLS** | Let's Encrypt (Certbot) | 무료 SSL 인증서 |
| **Build** | Gradle | 백엔드 빌드 도구 |
| **CI/CD** | GitHub Actions (예정) | 자동화 배포 |

---

## 시스템 아키텍처

### 전체 아키텍처

```
┌───────────────────────────────────────────┐
│     Client Layer(React App Execution)     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ Browser  │  │  Mobile  │  │  Tablet  │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘ │
└───────┼─────────────┼─────────────┼───────┘
        │             │             │       
        └─────────────┴─────────────┘
                      │
        ┌─────────────┴─────────────────┐
        │                               │
┌───────▼───────────────────────────────▼──────────┐
│          Nginx (Reverse Proxy + SSL)             │
│  ┌────────────────┐      ┌──────────────────┐    │
│  │  Static Files  │      │   API Gateway    │    │
│  │  (React SPA)   │      │   (/api/*)       │    │
│  └────────────────┘      └─────────┬────────┘    │
└────────────────────────────────────┼─────────────┘
                                     │
        ┌────────────────────────────┘
        │                                                    
┌───────▼────────────┐   ┌───────────-──────────┐ 
│   Spring Boot      │   │      Redis           │   
│   (Backend API)    │◄─►│  (Cache Layer)       │   
│                    │   │                      │   
│  ┌──────────────┐  │   └──────────────────────┘   
│  │ REST API     │  │
│  │ Controllers  │  │   ┌────────-──────┐
│  └──────┬───────┘  │   │  PostgreSQL   │
│         │          │◄─►│ (Primary      │
│  ┌──────▼───────┐  │   │    Database)  │
│  │   Service    │  │   └───────────────┘
│  │    Layer     │  │
│  └──────┬───────┘  │
│         │          │
│  ┌──────▼───────┐  │
│  │ Repository   │  │
│  │    Layer     │  │
│  └──────────────┘  │
└────────┬───────────┘
         │
    ┌────┴────┐─────────┐─────────┐
    │         │         │         │
┌───▼───┐ ┌───▼───┐ ┌───▼────┐┌───▼─────────┐
│ TMDB  │ │Anilist│ │ DeepL  ││ Naver/Kakao │
│  API  │ │  API  │ │  API   ││     API     │
└───────┘ └───────┘ └────────┘└─────────────┘
```

### 요청 처리 흐름

```
┌──────┐
│Client│
└───┬──┘
    │ 1.  HTTPS Request
    ▼
┌────────────┐
│   Nginx    │──────► Static Files (React SPA)
└─────┬──────┘
      │ 2. Proxy /api/*
      ▼
┌──────────────────────┐
│   Spring Security    │──► CSRF Token Validation
│   Filter Chain       │──► JWT Authentication
└──────────┬───────────┘
           │ 3. Authenticated Request
           ▼
┌──────────────────────┐
│  Rate Limiter        │──► Redis Check (IP/Device)
└──────────┬───────────┘
           │ 4. Rate Limit Passed
           ▼
┌──────────────────────┐
│   Controller         │──► Request Mapping
└──────────┬───────────┘
           │ 5. Business Logic
           ▼
┌──────────────────────┐
│   Service Layer      │──► Cache Check (Redis/Caffeine)
└──────────┬───────────┘
           │ 6. Data Access
           ├──────────────┐
           │              │
      ┌────▼─── ─┐    ┌───▼─────┐
      │   JPA    │    │External │
      │Repository│    │  APIs   │
      └────┬─── ─┘    └───┬─────┘
           │              │
      ┌────▼─────┐  ┌─────▼─────────────────────────┐
      │PostgreSQL│  │TMDB/AniList/DeepL/Naver/Kakao │
      └──────────┘  └───────────────────────────────┘
```

---

## 프로젝트 구조

### Backend 구조

```
backend/                                                 # 백엔드 (Spring Boot)
├── env/                                                 # 환경 변수 파일
│   └── .env. prod                                       
├── redis/                                               # Redis 설정
│   ├── redis.conf
│   └── data/
└── content-hub-backend/
    └── content-hub/
        ├── gradle/
        ├── src/
        │   ├── main/
        │   │   ├── java/com/cjy/contenthub/
        │   │   │   ├── ContentHubApplication.java       # 메인 클래스
        │   │   │   │
        │   │   │   ├── app/                             # 앱 공통 기능
        │   │   │   │   └── controller/
        │   │   │   │
        │   │   │   ├── character/                       # 캐릭터 기능
        │   │   │   │   ├── controller/
        │   │   │   │   └── service/
        │   │   │   │
        │   │   │   ├── common/                         # 공통 모듈
        │   │   │   │   ├── advice/                     # Exception Handler (AOP)
        │   │   │   │   ├── annotation/                 # 커스텀 어노테이션
        │   │   │   │   ├── aspect/                     # AOP (Aspect)
        │   │   │   │   ├── cache/                      # 캐시 설정
        │   │   │   │   ├── config/                     # 공통 설정
        │   │   │   │   ├── constants/                  # 상수
        │   │   │   │   ├── exception/                  # 예외 클래스
        │   │   │   │   ├── integration/                # 외부 API 통합
        │   │   │   │   │   ├── anilist/                # AniList API
        │   │   │   │   │   ├── deepl/                  # DeepL API
        │   │   │   │   │   ├── kakao/                  # Kakao API
        │   │   │   │   │   ├── naver/                  # Naver API
        │   │   │   │   │   └── tmdb/                   # TMDB API
        │   │   │   │   ├── interceptor/                # 인터셉터
        │   │   │   │   ├── properties/                 # 설정 Properties
        │   │   │   │   ├── ratelimit/                  # Rate Limit
        │   │   │   │   ├── record/                     # Record 클래스
        │   │   │   │   └── util/                       # 유틸리티
        │   │   │   │
        │   │   │   ├── core/                            # 핵심 도메인
        │   │   │   │   ├── constants/
        │   │   │   │   ├── facade/                      # Facade 패턴
        │   │   │   │   ├── integration/                 # 외부 서비스 통합
        │   │   │   │   │   ├── deepl/                  # DeepL 번역 API
        │   │   │   │   │   │   └── service/
        │   │   │   │   │   └── tmdb/                   # TMDB 통합
        │   │   │   │   │       └── service/
        │   │   │   │   ├── repository/                  # JPA Repository
        │   │   │   │   │   └── entity/
        │   │   │   │   └── shared/                      # 공유 서비스
        │   │   │   │       └── service/
        │   │   │   │
        │   │   │   ├── detail/                          # 상세 정보 기능
        │   │   │   │   ├── comments/                    # 상세 코멘트
        │   │   │   │   │   └── controller/
        │   │   │   │   │   └── helper/
        │   │   │   │   │   └── mapper/
        │   │   │   │   │   └── repository/
        │   │   │   │   │   └── service/
        │   │   │   │   ├── information/                 # 상세 정보
        │   │   │   │   │   └── controller/
        │   │   │   │   │   └── function/
        │   │   │   │   │   └── helper/
        │   │   │   │   │   └── mapper/
        │   │   │   │   │   └── service/
        │   │   │   │   └── recommendation/              # 상세 추천
        │   │   │   │   │   └── controller/
        │   │   │   │   │   └── helper/
        │   │   │   │   │   └── mapper/
        │   │   │   │   │   └── service/
        │   │   │   │
        │   │   │   ├── home/                            # 홈 (랭킹) 기능
        │   │   │   │   ├── controller/
        │   │   │   │   ├── mapper/
        │   │   │   │   ├── repository/
        │   │   │   │   │   └── entity/
        │   │   │   │   └── service/
        │   │   │   │
        │   │   │   ├── login/                           # 로그인/인증 기능
        │   │   │   │   ├── client/
        │   │   │   │   ├── controller/
        │   │   │   │   ├── helper/
        │   │   │   │   ├── mapper/
        │   │   │   │   └── service/
        │   │   │   │
        │   │   │   ├── my/                              # 마이페이지 기능
        │   │   │   │   └── comments/
        │   │   │   │       └── controller/
        │   │   │   │       └── mapper/
        │   │   │   │       └── repository/
        │   │   │   │       └── service/
        │   │   │   │
        │   │   │   ├── person/                          # 인물 정보 기능
        │   │   │   │   ├── controller/
        │   │   │   │   ├── helper/
        │   │   │   │   ├── mapper/
        │   │   │   │   └── service/
        │   │   │   │
        │   │   │   ├── search/                          # 검색 기능
        │   │   │   │   ├── controller/
        │   │   │   │   ├── helper/
        │   │   │   │   ├── mapper/
        │   │   │   │   └── service/
        │   │   │   │
        │   │   │   └── wishlist/                        # 위시리스트 기능
        │   │   │       ├── controller/
        │   │   │       ├── mapper/
        │   │   │       ├── repository/
        │   │   │       │   └── entity/
        │   │   │       └── service/
        │   │   │           └── dto/
        │   │   │
        │   │   ├── resources/
        │   │   │   ├── db/
        │   │   │   │   └── migration                   # flyway 마이그레이션 SQL 폴더
        │   │   │   ├── environment                     # 환경별 application-dev/local/prod/staging.yml 파일
        │   │   │   ├── graphql/                        # GraphQL 쿼리 폴더 (AniList API용)
        │   │   │   └── META-INF/                       # META-INF 관련 폴더
        │   │   │   └── application.yml                 # 환경설정 파일
        │   │   │   └── messages.properties             # 메세지 정의 파일
        │   │   └── lombok.config                       # lombok 커스텀 설정 파일
        │   │
        │   └── test/                                   # 테스트 코드
        ├── build.gradle                                # gradle 빌드 설정
        └── Dockerfile                                  # 백엔드 도커 이미지
```

### Frontend 구조

```
frontend/                                               # 프론트엔드 (React + TypeScript)
└── content-hub-frontend/                               
    ├── public/                                         # 공통 리소스
    ├── src/                                            
    │   ├── api/                                        # API 클라이언트 (swagger 자동생성)
    │   │   ├── Api.ts                                  
    │   │   ├── AppApi.ts                               
    │   │   ├── CharacterApi.ts                         
    │   │   ├── HomeApi.ts                              
    │   │   ├── LoginApi.ts                             
    │   │   ├── MyApi.ts                                
    │   │   ├── PersonApi.ts                            
    │   │   ├── SearchApi. ts                           
    │   │   ├── WishlistApi.ts                          
    │   │   ├── data-contracts. ts                      
    │   │   └── http-client.ts                          
    │   │                                               
    │   ├── assets/                                     # 정적 파일
    │   │   ├── buttons/                                # 버튼 이미지
    │   │   ├── images/                                 # 아이콘 이미지
    │   │   └── images/                                 # 공통 이미지
    │   │                                               
    │   ├── components/                                 # 컴포넌트
    │   │   ├── common/                                 # 공통 컴포넌트
    │   │   │   ├── config/                             # 각종 설정
    │   │   │   ├── constants/                          # 상수
    │   │   │   ├── error/                              # 에러 컴포넌트
    │   │   │   ├── hooks/                              # 공통 커스텀 훅
    │   │   │   ├── interceptor/                        # 요청/응답 인터셉터
    │   │   │   ├── layout/                             # 레이아웃
    │   │   │   ├── router/                             # 라우터
    │   │   │   ├── store/                              # Zustand 전역상태
    │   │   │   └── utils/                              # 유틸리티
    │   │   │                                           
    │   │   ├── features/                               # 기능별 컴포넌트
    │   │   │   ├── character/                          # 캐릭터 화면
    │   │   │   ├── detail/                             # 상세 화면
    │   │   │   │   ├── queryKeys/                      # 상세 화면 react-query 키 정의
    │   │   │   │   └── tabs/                           # 탭별 컴포넌트
    │   │   │   │       ├── comments/                   # 코멘트 탭
    │   │   │   │       ├── information/                # 정보 탭
    │   │   │   │       │   ├── contentInformation/
    │   │   │   │       │   └── creditsInformation/
    │   │   │   │       └── recommendation/             # 추천 탭
    │   │   │   │
    │   │   │   ├── header/                             # 헤더 react-query 키 정의
    │   │   │   │   ├── hooks/                          # 헤더 훅
    │   │   │   │   └── queryKeys/                      # 헤더 
    │   │   │   │
    │   │   │   ├── home/                               # 홈 화면
    │   │   │   │   └── queryKeys/                      # 홈 화면 react-query 키 정의
    │   │   │   │
    │   │   │   ├── login/                              # 로그인 화면
    │   │   │   │                                       
    │   │   │   ├── my/                                 # 마이페이지 화면
    │   │   │   │   └── comments
    │   │   │   │       └── queryKeys/                  # 마이 페이지 react-query 키 정의
    │   │   │   │                                       
    │   │   │   ├── person/                             # 인물 화면
    │   │   │   │   └── queryKeys/                      # 인물 화면 react-query 키 정의
    │   │   │   │
    │   │   │   ├── search/                             # 검색 화면
    │   │   │   │   ├── modal/                          # 전체보기 모달
    │   │   │   │   └── queryKeys/                      # 검색 화면 react-query 키 정의
    │   │   │   │
    │   │   │   └── wishlist/                           # 위시리스트 화면
    │   │   │       └── queryKeys/                      # 위시리스트 화면 react-query 키 정의
    │   │   │
    │   │   ├── layout/                                 # 레이아웃 컴포넌트
    │   │   │                                           
    │   │   └── ui/                                     # UI 컴포넌트
    │   │       ├── common/                             # 공통 UI 컴포넌트
    │   │       └── hooks/                              # 공통 UI 훅
    │   │
    │   ├── lib/                                        # 라이브러리 유틸
    │   ├── styles/                                     # 스타일
    │   ├── test/                                       # 테스트 설정
    │   ├── App.tsx                                     # 앱 루트
    │   ├── main.tsx                                    # 엔트리 포인트
    │   ├── index.css                                   # 글로벌 CSS
    │   ├── i18n.ts                                     # 다국어 설정
    │   ├── sentry.ts                                   # Sentry 에러 추적
    │   └── vite-env.d.ts                               # Vite 타입 정의
    │
    ├── index.html                                      # 앱의 메인 HTML 파일
    ├── package.json                                    # 프로젝트 의존성/스크립트/메타데이터
    ├── package-lock.json                               # 의존성 버전 고정(자동 생성)
    ├── tsconfig.json                                   # TypeScript 전역 설정
    ├── tsconfig.app.json                               # 앱 소스용 TypeScript 설정
    ├── tsconfig.node.json                              # Node.js용 TypeScript 설정
    ├── vite.config.ts                                  # Vite 빌드 도구 설정
    ├── tailwind.config.ts                              # Tailwind CSS 설정
    ├── eslint.config.ts                                # ESLint 린트 설정
    ├── prettier.config.js                              # Prettier 포매터 설정
    ├── .env.production.template                        # 배포 환경 변수 예시
    ├── api-docs.yaml                                   # 백엔드 API 정의
    ├── Dockerfile                                      # 컨테이너 이미지 빌드 명령어
    ├── sonar-project.properties                        # Sonar Cloud 설정
    └── nginx. conf                                     # Nginx 웹 서버 설정
```

---

## 데이터베이스 설계

### ERD (Entity Relationship Diagram)

```
┌─────────────────────────────────────────┐
│        content                          │
├─────────────────────────────────────────┤
│ PK  content_id   BIGINT                 │
│     create_time  TIMESTAMP              │
│     update_time  TIMESTAMP              │
│     title        VARCHAR(500)           │
│     api_id       VARCHAR(255)           │
│     content_media_type VARCHAR(255)     │
│     display_media_type VARCHAR(255)     │
│     thumbnail_image_url VARCHAR(255)    │
│ UK  (content_media_type, api_id)        │
└────────┬────────────────────────────────┘
         │
         │ 1:N
         │
    ┌────┴────────────────────────┐
    │                             │
┌───▼──────────────────┐  ┌───────▼───────────────────┐
│      comment         │  │      wishlist             │
├──────────────────────┤  ├───────────────────────────┤
│ PK  comment_id       │  │ PK  wishlist_id           │
│ FK  content_id       │  │ FK  content_id            │
│ FK  user_id          │  │ FK  user_id               │
│     star_rating      │  │     create_time           │
│     comment          │  │     update_time           │
│     good             │  │ UK  (user_id, content_id) │
│     bad              │  └───┬───────────────────────┘
│     create_time      │      │
│     update_time      │      │
└──────────┬───────────┘      │ N:1
           │                  │
           │ N:1              │
           │                  │ 
      ┌────▼──────────────────▼─────┐
      │        user                 │
      ├─────────────────────────────┤
      │ PK  user_id    BIGINT       │
      │     create_time             │
      │     update_time             │
      │     nickname                │
      │     provider                │
      │     email                   │
      │     provider_id             │
      │     status                  │
      │ UK  (provider, provider_id) │
      └─────────────────────────────┘
```

### 주요 테이블 상세

#### `content` (콘텐츠)
- **용도**: 모든 콘텐츠의 메타데이터 저장
- **인덱스**:
  - `idx_api_id`: API ID 기반 조회
  - `idx_content_media_type_api_id`: 복합 인덱스 (타입 + ID)
- **제약조건**: `content_media_type`과 `api_id` 조합의 유니크 제약

#### `user` (사용자)
- **용도**: 소셜 로그인 사용자 정보 관리
- **제약조건**: `provider`와 `provider_id` 조합의 유니크 제약
- **지원 프로바이더**: NAVER, KAKAO

#### `comment` (댓글)
- **용도**: 사용자 리뷰 및 별점 저장
- **인덱스**:
  - `idx_user_id`: 사용자별 댓글 조회
  - `idx_content_id`: 콘텐츠별 댓글 조회
  - `idx_create_time`: 최신순 정렬
  - `idx_star_rating`: 별점 기반 조회
- **별점 범위**: `NUMERIC(2,1)` (0. 0 ~ 5.0)

#### `wishlist` (위시리스트)
- **용도**: 사용자의 관심 콘텐츠 저장
- **인덱스**:
  - `idx_wishlist_user_id`: 사용자별 위시리스트 조회
  - `idx_user_id_content_id`: 중복 체크용 복합 인덱스
- **제약조건**: 사용자당 동일 콘텐츠 중복 등록 불가

### 데이터베이스 마이그레이션

- **도구**: Flyway
- **버전 관리**: `V{version}__{description}. sql` 네이밍 규칙
- **스키마**: `content` (커스텀 스키마 사용)
- **환경별 설정**:
  - Local: Flyway 비활성화, JPA `update` 모드
  - Dev/Staging/Prod: Flyway 활성화, `validate` 모드

---

## API 연동

### 외부 API 목록

#### 1. TMDB (The Movie Database)
- **용도**: 영화 및 TV 시리즈 정보
- **Base URL**: `https://api.themoviedb.org`
- **인증**: API Key + Bearer Token
- **주요 엔드포인트**:
  - `/3/search/tv`: TV 시리즈 검색
  - `/3/search/movie`: 영화 검색
  - `/3/search/multi`: 통합 검색
  - `/3/tv/{id}`: TV 상세 정보
  - `/3/movie/{id}`: 영화 상세 정보
  - `/3/tv/{id}/recommendations`: 추천 작품
  - `/3/genre/tv/list`: TV 장르 목록
- **캐싱 전략**:
  - 장르: 1440분 (24시간)
  - 상세 정보: 180분 (3시간)
  - 검색 결과: 15분
  - 추천: 60분

#### 2. Anilist
- **용도**: 만화 정보
- **Base URL**: `https://graphql.anilist.co`
- **프로토콜**: GraphQL
- **인증**: 불필요 (Public API)
- **주요 쿼리**:
  - `Media`: 만화 상세 정보 조회
  - `Character`: 캐릭터 정보 조회
  - `Staff`: 스태프 정보 조회
  - `Page`: 페이지네이션 검색
- **GraphQL 파일 위치**: `src/main/resources/graphql/`
- **캐싱 전략**:
  - 만화 상세: 180분
  - 캐릭터/스태프: 720분 (12시간)
  - 검색 결과: 15분

#### 3. DeepL
- **용도**: 자동 번역 서비스
- **Base URL**: `https://api-free.deepl.com/v2`
- **인증**: API Key
- **엔드포인트**: `/translate`
- **지원 언어**: 한국어, 영어, 일본어 등
- **캐싱**: 60분 (동일 텍스트 재번역 방지, 월 500,000자 이상이면 비용 지출)

#### 4. OAuth 2.0 (네이버, 카카오)
- **네이버**:
  - Token URL: `https://nid.naver.com/oauth2.0/token`
  - UserInfo URL: `https://openapi.naver.com/v1/nid/me`
  - Refresh Token 유효기간: 365일
- **카카오**:
  - Token URL: `https://kauth.kakao.com/oauth/token`
  - UserInfo URL: `https://kapi.kakao.com/v2/user/me`
  - Logout URL: `https://kapi.kakao.com/v1/user/logout`
  - Refresh Token 유효기간: 60일

### API 호출 최적화

#### HTTP Client 설정
```yaml
# Apache HttpClient5 설정
connection-request-timeout: 10초
response-timeout: 15초
max-conn-total: 80
max-conn-per-route: 20
```

#### 병렬 처리
- **TMDB**: 최대 2페이지 병렬 조회
- **Anilist**: WebFlux를 활용한 비동기 처리
- **캐시 워밍**: 자주 사용되는 데이터 사전 로드

---

## 보안 및 성능

### 보안 기능

#### 1. CSRF (Cross-Site Request Forgery) 보호
```yaml
# application.yml
security:
  csrf:
    cookie:
      http-only: false         # JavaScript 접근 필요
      secure: true             # HTTPS only (Prod)
      same-site: Lax           # CSRF 방어
      domain: ${DOMAIN}
```
- **구현**: Spring Security CSRF 토큰
- **쿠키 전송**: `XSRF-TOKEN`
- **헤더 검증**: `X-XSRF-TOKEN`

#### 2. Rate Limiting (요청 속도 제한)
```yaml
app:
  rate-limit:
    defaults:
      max-request-count: 60
      seconds: 60
    rules:
      - path: "/search/searchKeyword"
        max-request-count: 180
        seconds: 60
```
- **저장소**: Redis (분산 환경 대응)
- **키 생성**: `IP + URI + Device ID`
- **응답**: HTTP 429 Too Many Requests
- **TTL**: 동적 설정 (엔드포인트별 상이)

#### 3. JWT 인증
```java
// JWT 구성
- Access Token: 2시간 유효 (짧은 수명)
- Refresh Token: 네이버 365일, 카카오 60일
- 알고리즘: HS256
- 저장: Access Token (메모리), Refresh Token (HttpOnly Cookie)
```

#### 4. Spring Security 설정
- **인증 필요 엔드포인트**: 댓글 작성, 위시리스트 관리
- **공개 엔드포인트**: 검색, 상세 조회
- **세션 관리**: Stateless JWT + Redis Session Store

#### 5. 쿠키 보안
```yaml
# 프로덕션 환경
server:
  servlet:
    session:
      cookie:
        http-only: true        # XSS 방어
        secure: true           # HTTPS only
        same-site: lax         # CSRF 방어
```

### 성능 최적화

#### 1. 캐싱 전략

##### 로컬 캐시 (Caffeine)
```yaml
cache:
  default-cache:
    expire-after-write: 15분
    maximum-size: 1000개
```
- **대상**: 자주 변경되지 않는 정적 데이터
- **장점**: 네트워크 지연 없음
- **예시**: 장르 목록, 번역 결과

##### 분산 캐시 (Redis)
```yaml
spring:
  data:
    redis:
      host: redis
      port: 6379
```
- **대상**: 사용자별 데이터, Rate Limiting
- **장점**: 다중 인스턴스 간 공유
- **예시**: 리프레시 토큰, API 호출 횟수

#### 2. 데이터베이스 최적화
- **인덱스**: 자주 조회되는 컬럼에 인덱스 생성
- **N+1 문제 해결**: Native Query 및 Join을 통한 조회 최적화
- **읽기 전용 트랜잭션**: `@Transactional(readOnly = true)`
- **페이지네이션**: Offset 대신 Cursor 기반 (검토 중)

#### 3. 프론트엔드 최적화
- **번들 사이즈**: Vite Tree Shaking(빌드시 미사용 모듈 배제)
- **코드 스플리팅**: React.lazy() 및 동적 import
- **이미지 최적화**: Lazy Loading
- **캐시 전략**: TanStack Query의 staleTime 및 cacheTime 설정

#### 4. API 호출 최적화
- **병렬 처리**: 서비스 로직 한정 WebClient 에서 외부 API 병렬 호출 후 Mono.block()반환
                → 기존 Spring MVC 구조와의 호환성을 유지하면서 외부 API만 비동기로 병렬 처리하여 자원을 효율적으로 사용
- **캐시 설정**: 자주 호출되는 API를 캐싱하여 응답 최적화
- **타임아웃 설정**: 요청 및 응답 타임아웃을 설정하여 무한 대기 방지

---

## 개발 환경

### 필수 요구사항

#### Backend
- **Java**: 21 (Eclipse Temurin 권장)
- **Gradle**: 8.10.3
- **PostgreSQL**: 17
- **Redis**: latest
- **IDE**: IntelliJ 또는 STS

#### Frontend
- **Node.js**: 22+ (LTS)
- **npm**: 10+
- **IDE**: VSCode (권장)

### 로컬 개발 환경 설정

#### 1. 환경 변수 설정
```bash
# backend/env/. env. local
TMDB_API_KEY=your_tmdb_api_key
TMDB_API_TOKEN=your_tmdb_bearer_token
DEEPL_API_KEY=your_deepl_api_key
JWT_SECRET_KEY=your_jwt_secret_key
NAVER_CLIENT_ID=your_naver_client_id
NAVER_CLIENT_SECRET=your_naver_client_secret
KAKAO_CLIENT_SECRET=your_kakao_client_secret
APP_URL=http://localhost:3000
DOMAIN=localhost
```

#### 2. 데이터베이스 설정
```bash
# PostgreSQL 로컬 실행
docker run --name postgres \
  -e POSTGRES_USER=myuser \
  -e POSTGRES_PASSWORD=mypassword \
  -e POSTGRES_DB=content_hub \
  -p 5432:5432 \
  -d postgres:17

# Redis 로컬 실행
docker run --name redis \
  -p 6379:6379 \
  -d redis:latest
```

#### 3. Backend 실행
```bash
cd backend/content-hub-backend/content-hub
./gradlew bootRun --args='--spring.profiles.active=local'
```

#### 4. Frontend 실행
```bash
cd frontend/content-hub-frontend
npm install
npm run dev
```

### 환경별 프로파일

| 환경 | 프로파일 | 설명 | 특징 |
|------|----------|------|------|
| **Local** | `local` | 로컬 개발 | Flyway OFF, JPA `update` |
| **Dev** | `dev` | 도커 개발 | Flyway ON, JPA `validate` |
| **Staging** | `staging` | QA 테스트 | 프로덕션 유사 환경 |
| **Prod** | `prod` | 운영 환경 | 최적화, 보안 강화 |

---

## 배포 및 인프라

### Docker Compose 구성

```yaml
services:
  frontend:     # Nginx + React
  backend:      # Spring Boot
  db:           # PostgreSQL
  redis:        # Redis
```

#### 빌드 및 실행
```bash
# 개발 환경
docker compose -f docker-compose.dev.yml up --build

# 프로덕션 환경
docker compose up --build
```

---

## 모니터링

### Spring Boot Actuator

#### 엔드포인트
```yaml
management:
  endpoints:
    web:
      exposure:
        include: info, health, beans, conditions, metrics
  endpoint:
    health:
      show-details: when-authorized
```

- **Health Check**: `/actuator/health`
- **Application Info**: `/actuator/info`
- **Metrics**: `/actuator/metrics`
- **Environment**: `/actuator/env`

#### 프로덕션 보안
```yaml
management:
  server:
    port: 8081           # 관리 포트 분리
    address: 127.0.0.1   # 로컬 접근만 허용 (선택)
```

### Sentry (Frontend)

```typescript
// src/sentry.ts
Sentry.init({
  dsn: import.meta.env. VITE_SENTRY_DSN,
  environment: import.meta.env.MODE,
  enabled: import.meta.env. VITE_SENTRY_ENABLE === 'true',
  tracesSampleRate: 0.1,
});
```

- **에러 트래킹**: 자동 수집
- **소스맵 업로드**: Vite 플러그인 연동
- **환경 분리**: 프로덕션만 활성화

### SonarQube (Code Quality)

```gradle
// build.gradle
sonar {
  properties {
    property "sonar.projectKey", "jaeyoung0207_content-hub"
    property "sonar.organization", "jaeyoung0207"
  }
}
```

- **코드 커버리지**: JaCoCo 연동
- **코드 스멜 검출**: 자동 분석
- **보안 취약점**: 정적 분석

### 로깅

#### Backend (Logback)
```yaml
logging:
  file:
    name: /app/logs/app.log
  logback:
    rollingpolicy:
      max-file-size: 100MB
      max-history: 30
      total-size-cap: 3GB
```

#### Frontend (Console + Sentry)
- 개발: `console.log()` 활성화
- 프로덕션: Sentry로 에러만 전송

---

## 시작하기

### 1. 저장소 클론
```bash
git clone https://github.com/jaeyoung0207/content-hub.git
cd content-hub
```

### 2. 환경 변수 설정
```bash
# .env 파일 생성 (backend/env/.env.prod)
cp backend/env/.env.example backend/env/.env.prod
# 필요한 API 키 입력
```

### 3.  Docker Compose 실행
```bash
docker compose -f docker-compose.dev.yml up -d db
docker compose -f docker-compose.dev.yml up -d redis
```

### 4. 접속
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8080
- **Actuator**: http://localhost:8081/actuator (컨테이너 내부)

---

## 라이선스

본 프로젝트는 개인 포트폴리오 목적으로 제작되었습니다. 

### 외부 API 라이선스
- **TMDB**: [API 약관](https://www.themoviedb.org/terms-of-use)
- **Anilist**: [API 약관](https://anilist.gitbook.io/anilist-apiv2-docs/)
- **DeepL**: [Free API 제한](https://www.deepl.com/pro-api)

---

## 개발자

**Choi Jae Young**

- GitHub: https://github.com/jaeyoung0207
- Email: jaeyoung0207@gmail.com

---

## Powered By

이 프로젝트는 다음 오픈소스 및 서비스를 활용하여 제작되었습니다:
- [Spring Boot](https://spring.io/projects/spring-boot)
- [React](https://reactjs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [Redis](https://redis.io/)
- [TMDB](https://www.themoviedb.org/)
- [Anilist](https://anilist.co/)
- [Docker](https://www.docker.com/)

---

**Last Updated**: 2026-01-18  
**Version**: 1.0.0  