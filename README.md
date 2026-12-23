# MOEM · 팀원 모집과 프로젝트 관리 API

프로젝트를 올리고 협업할 사람을 찾는 팀 서비스의 Spring Boot 백엔드입니다. [React 프런트엔드](https://github.com/yurim6858/meom_front)와 함께 개발했습니다.

**Java 17 · Spring Boot 3.5.4 · Spring Security · JWT · Spring Data JPA · MySQL / H2 · Jsoup**

## 팀에서 만든 기능

- 회원 인증과 프로젝트·사용자 모집 공고 관리
- 추천 프로젝트 조회, 지원서 처리와 팀 구성
- 팀 일정, 과제, 주간 보고서 관리 및 공모전 수집

## 제가 맡은 작업

매칭 기능의 컨트롤러·서비스·저장소와 요청 및 응답 객체를 구성하고, 포지션과 협업 기간 정보를 추가했습니다. 프런트엔드와 매칭 요청 경로를 맞추고 공모전 수집 일정과 파싱 로직도 수정했습니다.

[기여 기록](https://github.com/yurim6858/moem/commits/master/?author=yurim6858) · [공모전 수집 변경](https://github.com/yurim6858/moem/commit/7872436)

## 추천 사유를 조회하는 과정

[매칭 컨트롤러](src/main/java/com/metaverse/moem/matching/controller/ProjectMatchController.java)가 요청을 받아 [서비스](src/main/java/com/metaverse/moem/matching/service/ProjectMatchServiceImplements.java)에 전달합니다.

| 요청 | 용도 |
| --- | --- |
| `GET /api/project-match/recommendations/{userId}` | 사용자의 추천 프로젝트 목록 조회 |
| `GET /api/project-match/reason/{userId}/{projectId}` | 특정 프로젝트를 추천한 이유 조회 |

[오류 처리 변경](https://github.com/yurim6858/moem/commit/28a3199)에서는 프로필이 없을 때와 프로젝트가 없을 때 서로 다른 안내를 반환하도록 했습니다. [화면의 요청 코드](https://github.com/yurim6858/meom_front/commit/54b5c7e)도 함께 확인할 수 있습니다.

## 로컬 실행 전 확인

> 기본 설정은 시작 시 스키마를 다시 생성하고 초기 데이터를 읽습니다. 반드시 데이터를 지워도 되는 **빈 개발용 DB**를 사용하세요.

1. JDK 17과 별도 MySQL 데이터베이스를 준비합니다.
2. [실행 설정](src/main/resources/application.properties)의 데이터베이스 주소·계정과 JWT 키를 로컬 환경에 맞게 설정합니다. 비밀값은 환경변수로 주입합니다.
3. 기본 프로필은 `mock`입니다. 외부 모델 호출이 필요한 경우 해당 서비스의 설정을 별도로 확인합니다.
4. 저장소 루트에서 Windows는 `.\gradlew.bat bootRun`, macOS/Linux는 `bash gradlew bootRun`을 실행합니다.
