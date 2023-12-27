URL | 설명 | GET | POST | PUT | PATCH | DEL | Auth | Permit
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
/ | Index | ✔️​ |   |   |   |   |   |  |
/users/login/ | 로그인 |   | ✔️​ |   |   |   |   |  |
/users/logout/ | 로그아웃 |   | ✔️​ |   |   |  | ✔️​ ||  
/users/signup/ | 회원 가입 |   | ​✔️ |   |   |   |   ||  
/users/profile/ | 프로필 수정 |   |   | ✔️​ |   |  | ✔️​ | ​✔️|
/users/{user_id}/profile/ | 프로필 조회 | ​✔️ |   |   |   |  | ✔️​ |  |
/users/deactivate/ | 회원 탈퇴 |   |   |   |  | ​✔️ | ✔️ ​ |  |
/token/refresh/ | 토큰 갱신 |   | ✔️​ |   |   |  | ✔️​ | ✔️ ​|
/token/verify/ | 토큰 검증 |   | ​✔️ |   |   |   |   |  |
/book/recent/ | 최신 도서 정보 조회 | ✔️​ |   |   |   |   |   |  |
/notifications/ | 알림 목록 조회 | ​✔️ |   |   |   |   | ✔️​ |  |
/notifications/read/ | 알림 읽음 처리 |   |   |   | ✔️​ |   | ✔️​ |  |
/notifications/unread/ | 미확인 알림 조회 | ✔️​ |   |   |   |   | ✔️​ |  |
/posts/ | 게시글 생성 |   | ​✔️ |   |   |   | ​✔️ |  |
/posts/ | 게시글 목록 조회 | ✔️​ |   |   |   |   |   |  |
/posts/notices/ | 공지사항 목록 조회 | ✔️​ |   |   |   |   |   |  |
/posts/hot/ | 인기 게시글 조회 | ​✔️ |   |   |   |   |   |  |
/posts/{post_id}/ | 게시글 상세 조회 | ✔️​ |   |   |   |   |   |  |
/posts/{post_id}/ | 게시글 수정 |   |   |   | ✔️​ |   | ✔️​ | ✔️ ​|
/posts/{post_id}/ | 게시글 삭제 |   |   |   |   | ✔️​ | ✔️​ | ✔️ ​|
/recruits/ | 게시글 목록 조회 | ✔️​ |   |   |   |   |   |  |
/recruits/hot/ | 인기 모집 게시글 조회 | ✔️​ |   |   |   |   |   |  |
/recruits/{recruit_id}/ | 모집 게시글 상세 조회 | ✔️​ |   |   |   |   |   |  |
/recruits/ | 모집 게시글 생성 |   | ​✔️ |   |   |   | ✔️​ |  |
/recruits/{recruit_id}/ | 모집 게시글 수정 |   |   | ✔️​ |   |   | ✔️​ | ✔️ ​|
/recruits/{recruit_id}/ | 모집 게시글 삭제 |   |   |   |   | ✔️​ | ✔️​ | ✔️​|
/recruits/{recruit_id}/apply/ | 모임 참가 신청 |   | ​✔️ |   |   |   | ​✔️ |  |
/recruits/{recruit_id}/apply/ | 모임 참가 신청 취소 |   |   |   |   | ​✔️ | ✔️​ |  |
/recruits/{recruit_id}/apply/ | 참가 신청 확인 조회 | ​✔️ |   |   |   |   | ✔️​ |  |
/teams/ | 모임 목록 조회 | ✔️​ |   |   |   |   |   |  |
/teams/{team_id}/ | 모임 정보 조회 | ✔️​ |   |   |   |   |   |  |
/teams/{team_id}/ | 모임 정보 변경 |   |   | ✔️​ |   |   | ✔️​ | ✔️​|
/teams/{team_id}/join/ | 구성원 신청 승인 |   |   | ✔️​ |   |   | ​✔️ | ​✔️|
/teams/{team_id}/leave/ | 모임 나가기 |   |   |   |   | ​✔️ | ✔️​ |  |
/teams/{team_id}/kick/ | 구성원 추방 |   | ​ |   |   | ✔️ | ​✔️ | ✔️​|
/teams/{team_id}/leader/ | 모임 리더 변경 |   |   | ✔️​ |   |   | ✔️​ | ✔️​|
/teams/{team_id}/ | 모임 삭제 |   |   |   |   | ​✔️ | ​✔️ | ✔️​|
/teams/{team_id}/members/ | 구성원 목록 조회 | ✔️​ |   |   |   |   | ✔️​ | ✔️​|
/teams/{team_id}/myappliedteams/ | 참가 신청한 팀 조회 | ✔️​ |   |   |   |   | ✔️​ | ​|
/teams/{team_id}/myteams/ | 소속된 팀 목록 조회 | ✔️​ |   |   |   |   | ✔️​ | ​|
/schedules/{id}/change/ | 일정 변경 |   |   | ​ | ✔️  |   | ✔️​ | ✔️​|
/comments/ | 댓글 작성 |   | ✔️​ |   |   |   | ✔️​ |  |
/comments/{comment_id}/ | 댓글 수정 |   |   | ✔️​ |   |   | ✔️​ | ✔️​|
/comments/{comment_id}/ | 댓글 삭제 |   |   |   |   | ​✔️ | ​✔️ | ​✔️|
/comments/{id} | 댓글 목록 조회 | ​✔️ |   |   |   |   |   |  |
/comments/ | 댓글 상세 보기 | ​✔️ |   |   |   |   |   |  |
/likes/like_post/ | 추천 등록 |   | ​✔️ |   |   |   | ✔️​ |  |
/likes/unlike_post/ | 추천 삭제 |   | ​ |   |   | ✔️  | ​✔️ ||
/likes/is_liked/ | 추천 여부 확인 | ✔️  | ​ |   |   | ✔️  | ​ | |
/likes/like_count/ | 추천 수 조회 | ✔️  | ​ |   |   |   | ​ |  |
/chatrooms/ | 채팅방 조회 | ✔️​ |   |   |   |   | ✔️​ |  |
/reports/ | 신고하기 |   | ​✔️ |   |   |   | ✔️​ |  |