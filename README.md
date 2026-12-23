# DevTalk

**DevTalk은 개발자가 오류의 원인을 함께 찾고, 코드 개선에 대한 의견을 나누며, 해결 과정을 기록하는 커뮤니티입니다.**

이 저장소는 게시글과 댓글, 답변 채택, 친구와 메시지, 알림을 처리하는 **Spring Boot API 서버**입니다. [프론트엔드 저장소](https://github.com/DevTalkToday/devtalk-Frontend)에서 사용 예시와 웹 화면 구현을 볼 수 있습니다.

## 만든 계기

개발을 하다가 오류에 막혔을 때, 혹은 잘 돌아가는 코드도 더 읽기 쉽고 효율적으로 고치고 싶을 때 다른 개발자에게 편하게 물어볼 수 있는 곳이 있으면 좋겠다고 생각했습니다. 그렇게 시작한 프로젝트가 DevTalk입니다.

오류 메시지가 같아도 어떤 순서로 코드를 실행했는지에 따라 원인은 달라질 수 있습니다. 그래서 질문을 쓸 때 **기대 결과, 실제 결과, 재현 절차**를 함께 적을 수 있게 했습니다. 문제가 풀린 뒤에는 어떤 답변이 도움이 됐고 코드를 어떻게 고쳤는지 남겨, 같은 문제를 만난 사람도 해결 과정을 따라갈 수 있도록 했습니다.

## 질문이 해결 기록으로 남기까지

‘검색어를 바꿨는데 이전 검색 결과가 뒤늦게 나타난다’는 질문을 예로 들면, 질문부터 해결까지의 과정은 다음과 같습니다.

1. **질문 등록** — 작성자가 **도움 필요**로 글을 올리면 본문과 함께 기대 결과, 실제 결과, 재현 절차, 태그를 저장합니다.
2. **답변과 채택** — 다른 개발자가 댓글로 원인과 수정 방법을 제안합니다. 작성자가 답변을 채택하면 서버는 해당 댓글이 그 글에 속하는지와 채택 권한을 확인하고, 채택한 댓글의 ID를 글에 기록합니다.
3. **해결 기록으로 전환** — 작성자가 이전 검색 요청을 취소하도록 코드를 수정하고 글의 상태를 **해결됨**으로 바꾸면, 서버는 글을 **해결 기록**으로 분류합니다.
4. **다시 찾기** — 같은 증상을 겪는 개발자가 제목, 본문, 태그 또는 재현 절차에 포함된 단어로 기록을 검색할 수 있습니다.

**답변 채택과 해결 상태 변경은 별개입니다.** 예를 들어 원인을 짚어 준 댓글을 먼저 채택하고, 수정한 코드가 정상 작동하는지 확인한 뒤에 글을 해결됨으로 바꿀 수 있습니다.

## 주요 API

아래 경로는 백엔드 서버를 직접 호출할 때 기준입니다. 글 작성, 댓글 작성, 채택 등에는 로그인이 필요합니다.

| 요청 | 동작 |
| --- | --- |
| `GET /posts` | 검색어, 기록 유형, 해결 상태, 정렬 순서와 페이지 조건에 맞는 글을 조회합니다. |
| `POST /posts` | 글과 유형별 부가 정보를 저장합니다. |
| `GET /posts/{id}` | 게시글 본문과 댓글, 채택 정보를 조회합니다. |
| `PUT /posts/{id}` | 게시글 내용과 해결 상태를 수정합니다. |
| `POST /posts/{id}/comments` | 게시글에 댓글을 작성합니다. |
| `PATCH /posts/{id}/comments/{commentId}` | `{"accepted": true}`로 댓글을 채택하고 `false`로 취소합니다. |

예를 들어 아래 요청은 **도움 필요**로 등록된 **미해결** 글을 최신순으로 최대 10개 조회합니다.

```sh
curl "http://localhost:4000/posts?category=bug&resolution=unresolved&match=and&sort=latest&page=1&limit=10"
```

기록 유형과 해결 상태를 함께 지정하면 `match=and`는 두 조건을 모두 만족하는 글을, `match=or`는 둘 중 하나라도 만족하는 글을 반환합니다.

## 백엔드 구성

- [게시글과 댓글](src/main/java/com/example/demo/post/PostService.java) — 입력값을 검증하고 글 유형과 해결 상태를 처리합니다. **나만 보기** 글은 작성자만 조회할 수 있습니다.
- [메시지](src/main/java/com/example/demo/message/MessageService.java) — 친구 목록을 불러온 뒤 최근 메시지와 읽지 않은 메시지 수를 각각 한 번에 조회해 친구별로 연결합니다.
- [알림](src/main/java/com/example/demo/notification/NotificationService.java) — 댓글 작성과 답변 채택 같은 활동을 관련 사용자에게 알립니다.

**사용 기술** · Java 21, Spring Boot 4, Spring Data JPA, Spring Security, MySQL, Gradle

## 로컬 실행

1. JDK 21과 MySQL을 준비하고 로컬 개발용 데이터베이스 `devtalk`를 생성합니다. 시작할 때 테이블과 인덱스를 갱신하므로 개발 전용 데이터베이스를 사용하세요.
2. [local.env.example](local.env.example)을 참고해 실행할 터미널에 `DB_USERNAME`과 `DB_PASSWORD` 환경 변수를 설정합니다. 기본 접속 대상은 `localhost:3306/devtalk`입니다. 다른 주소를 쓰려면 `DB_URL`에 JDBC URL을 지정합니다.
3. 저장소 루트에서 운영체제에 맞는 명령으로 서버를 시작합니다.

   | 환경 | 명령 |
   | --- | --- |
   | Windows PowerShell | `.\gradlew.bat bootRun` |
   | macOS / Linux | `sh ./gradlew bootRun` |

4. [상태 확인 API](http://localhost:4000/health)에서 `{"ok":true}`가 반환되면 [프론트엔드](https://github.com/DevTalkToday/devtalk-Frontend#로컬-실행)를 실행해 게시판을 확인합니다.
