# ChangeOfBite | 식단 관리 서비스

개인 건강 정보에 맞춘 식단 추천과 캘린더 기록을 목표로 개발한 SSAFY 교육 프로젝트입니다.

## Tech Stack

| Backend | Frontend |
| --- | --- |
| Java 17, Spring Boot, MyBatis, MySQL | Vue 3, Pinia, Vue Router, Axios |
| JWT, WebSocket, Maven | Vite, vue-cal |

## Project Structure

```mermaid
flowchart LR
    V[Vue Client] --> A[Spring Boot REST API]
    V --> W[WebSocket]
    A --> S[Service]
    S --> M[MyBatis]
    M --> DB[(MySQL)]
```

| 모듈 | 경로 |
| --- | --- |
| Frontend | [3Team_PJT_vue/cob_vue](3Team_PJT_vue/cob_vue) |
| Backend | [3team_pjt/COB/demo](3team_pjt/COB/demo) |

## Features

- 사용자 정보 및 JWT 인증
- 식단 캘린더 조회 및 관리
- 커뮤니티 게시판
- WebSocket 기반 채팅과 파일 전송 관련 API

AI 맞춤 식단 추천은 기존 프로젝트의 서비스 목표이며, 외부 API 연결 및 추천 결과의 품질은 별도 검증이 필요합니다.

## Backend Code Guide

- [UserRestController](3team_pjt/COB/demo/src/main/java/com/ssafy/cob/domain/user/controller/UserRestController.java)
- [MealCalendarRestController](3team_pjt/COB/demo/src/main/java/com/ssafy/cob/domain/mealcalendar/controller/MealCalendarRestController.java)
- [BoardRestController](3team_pjt/COB/demo/src/main/java/com/ssafy/cob/domain/community/controller/BoardRestController.java)
- [WebSocketServer](3team_pjt/COB/demo/src/main/java/com/ssafy/cob/domain/chat/server/WebSocketServer.java)
- [JwtInterceptor](3team_pjt/COB/demo/src/main/java/com/ssafy/cob/global/interceptor/JwtInterceptor.java)

팀 전체 구현을 기준으로 설명하며 개인 기여 범위는 별도로 확인이 필요합니다.

## Development Notes

실행에는 DB와 외부 API 설정이 필요합니다. 실제 접속 정보와 비밀값은 문서에 포함하지 않습니다.
