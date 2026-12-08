# Mendorong-Server

멘도롱대학 스프링부트 기반 서버 저장소입니다. 멘토와 멘티를 이어 주는 멘토링 서비스의 백엔드를 목표로 합니다.

## 기술 스택

| 구분 | 내용 |
|------|------|
| 언어 | Java 17 |
| 프레임워크 | Spring Boot 2.7.11 (Web, Thymeleaf, Data JPA) |
| 인증 | Spring Security, OAuth2 Client (소셜 로그인) |
| 데이터베이스 | H2(개발·테스트), MariaDB |
| 실시간 통신 | WebSocket (SockJS, STOMP) |
| 프런트 자원 | WebJars (Bootstrap 5.2.3, jQuery 3.6.4) |
| 빌드 | Gradle (Wrapper 포함) |

## 주요 도메인

- `User` : 이름, 이메일, 학번·전공, 소개, 포인트, 평점을 가진 사용자
- `Role` : `ADMIN`, `MENTOR`, `MENTEE`, `USER`, `GUEST`
- `Posts` : 멘토링 모집 글. 제목, 내용, 위도·경도·주소(멘토링 장소), 신청 포인트를 가짐

## 패키지 구조

```
src/main/java/com/mendorong
├── common        # 공통 엔티티 (BaseEntity)
├── config        # 보안·OAuth2·웹 설정
├── domain        # JPA 엔티티
├── repository    # 데이터 접근
└── service       # 비즈니스 로직
```

## 접근 권한

- 누구나 접근: `/`, 정적 리소스(`/css`, `/img`, `/js`), `/api/v1/**`
- 관리자만: `/admin/**`
- 그 외: 로그인 필요 (OAuth2 로그인 후 `/signUp`으로 이동)

## 실행 방법

사전 요구사항: JDK 17

```bash
./gradlew bootRun     # 서버 실행
./gradlew test        # 테스트 실행
```

DB 접속 정보와 OAuth2 클라이언트 설정은 `src/main/resources/application.properties`에 둡니다. 비밀 값은 저장소에 커밋하지 말고 환경 변수로 넣어 주세요.

## 참고

저장소의 마지막 갱신은 2024-01-06이며, 초기 빌드 상태입니다. 일부 클래스(`MentoringRoom`, `Payment` 등)는 엔티티에서 참조하지만 이 저장소에는 아직 포함되어 있지 않습니다.
