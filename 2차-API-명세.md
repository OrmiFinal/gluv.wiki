테스트는 ThunderClient에서 실행되었습니다.  
URL의 경우 설계가 아닌 실행한 기준으로 기록하였습니다.  
오류가 나는지 아닌지 위주로 테스트했으며, 적절한 data가 반환되고 있는지에 대한 것은 고려하지 못했습니다.

# users 앱
Header의 토큰 관련은 생략
## 로그인
```
URL: /users/login/
METHOD : POST
```
REQUEST
```
{
  "email":"testadmin@ggg.com",
  "password":"testpw111"
}
```
RESPONSE
```
{
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTcwMzE0MDc4NywiaWF0IjoxNzAzMDU0Mzg3LCJqdGkiOiJhN2RlZTQ2MTBhMDA0NzhkYTllZGVmMmIyYjE3NTc5MCIsInVzZXJfaWQiOjF9.3ThkXwv1XDjRnaxH_AEU5ar6lBrMDTMDWJIUwaXmvho",
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzAzMDU3OTg3LCJpYXQiOjE3MDMwNTQzODcsImp0aSI6IjY2ZTQ5MDBhYzU0NjRkN2FhMWFhOWFiMTMwZDkyNmE2IiwidXNlcl9pZCI6MX0.tEDDE7P0V4_ubn25dynD_HV8Av1oBKqx6rb01iuIOyI"
}

```

## 로그아웃
```
URL: /users/logout/
METHOD: POST
*refresh토큰 테스트를 못해봤습니다. 테스트할 때는 None으로 처리되었습니다.
```
RESPONSE
```
{
  "detail": "성공적으로 로그아웃되었습니다."
}
```
Access토큰이 잘못되었을 때 RESPONSE
```
*의도된 것이 아닙니다. default 에러메시지 같습니다. 일단 PASS합니다.

{
  "detail": "찾을 수 없는 사용자입니다",
  "code": "user_not_found"
}
```

## 회원가입
```
URL : /users/signup/
METHOD : POST
```
REQUEST
```
{
  "email": "testuser@test.com",
  "password": "xptmxm1",
  "password2": "xptmxm1",
  "nickname": "테스트"
}
```
RESPONSE
```
{
  "id": 4,
  "email": "testuser@test.com",
  "password": "pbkdf2_sha256$320000$FgKncsU3b6A6NNmwSKHXaZ$uliENnYgrZmjNfMLL95guzxX4EC8wdhjtlRQENjV+jQ=",
  "created_at": "2023-12-20T16:49:35.304891+09:00",
  "region": "",
  "nickname": "테스트",
  "profile_image": null,
  "profile_content": "",
  "is_blocked": false
}
```
## 프로필 조회
```
URL : /users/1/profile/
METHOD : GET
```
RESPONSE
```
{
  "id": 1,
  "email": "testadmin@ggg.com",
  "created_at": "2023-12-18T15:17:05.376210+09:00",
  "region": "",
  "nickname": "관리자",
  "profile_image": null,
  "profile_content": "",
  "is_blocked": false
}
```
- 로그인하지 않았을 경우
```
{
  "detail": "로그인 해야 볼 수 있습니다."
}
```

## 프로필 수정
```
URL : /users/profile/
METHOD : PUT, PATCH

* PUT METHOD로 할 경우 Nickname이 비어있을 때 에러가 반환됩니다.
그냥 PATCH로 통일하면 될까요? view는 일단 두 메소드 다 적용시켰습니다.
```
REQUEST
```
{
  "region": "서울",
  "nickname": "관리자",
  "profile_image": null,
  "profile_content": ""
}
```
RESPONSE
```
{
  "id": 1,
  "email": "testadmin@ggg.com",
  "password": "pbkdf2_sha256$320000$NgQXk0ac8KtAyUnOnzGYbm$cb8AvtyHVHB3BbAycCwtOaIjGwuCEvS5ZV2mVtNQAQE=",
  "created_at": "2023-12-18T15:17:05.376210+09:00",
  "region": "서울",
  "nickname": "관리자",
  "profile_image": null,
  "profile_content": "",
  "is_blocked": false
}
```
## 회원 탈퇴
```
URL: /users/deactivate/
METHOD: DELETE
```
RESPONSE
```
{
  "detail": "성공적으로 탈퇴되었습니다."
}
```
## 유저 검증 (비밀번호 확인)
```
URL: /users/verify/
METHOD: POST
```
REQUEST
```
{
  "password":"비밀번호"
}
```
RESPONSE
```
* Status: 200 OK

{
  "detail": "비밀번호가 일치합니다."
}
```
실패시 RESPONSE
```
* Status: 400 Bad Request

{
  "detail": "비밀번호가 일치하지 않습니다."
}
```

## 토큰 갱신
```
URL: /token/refresh/
METHOD: POST
```
REQUEST
```
{
	"refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTcwMzE0NjA2NywiaWF0IjoxNzAzMDU5NjY3LCJqdGkiOiIxYzcwYmMyNWU1NzE0NjEwOTQ1NTQ3Mzc0MDhjMDc4MCIsInVzZXJfaWQiOjZ9.UA7641vhYHKI3JucNek44PfsEXdmWKNrr7NxF0LgDCI"
}
```
RESPONSE
```
{
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzAzMDYzNDM3LCJpYXQiOjE3MDMwNTk2NjcsImp0aSI6Ijc3ZmNjMDA5MGY3MTRkZTVhNDg0OWQxYTE2MjYwMWRiIiwidXNlcl9pZCI6Nn0.ibbMg43NMrjre_NAlohAye8Z1yAjzjMUL-Jbf1ms4Kw"
}
```

## 토큰 검증
```
URL: /token/verify/
METHOD: POST
```
REQUEST
```
{
	"token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzAzMDYzMjY3LCJpYXQiOjE3MDMwNTk2NjcsImp0aSI6IjVlMDdhNjA2OTRhZTQ3M2M5NGM4N2ExYmVhNmI5YjI0IiwidXNlcl9pZCI6Nn0._K8iCVdNPKW4JJ_D_B_vrUl7wufaVrsqkifrsxdQ10M"
}
```

RESPONSE
```
*Status: 200 OK
{}
```

# books 앱
## 최근 도서 정보 조회
```
URL: /book/recent/?count={count}
METHOD: GET
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "data": [
    {
      "title": "테스트 1권",
      "author": "관리자",
      "publisher": "오르미",
      "detail_url": "http://127.0.0.1:8000/",
      "book_image": "https://picsum.photos/200/300",
      "published_date": "2023-12-16",
      "content": "테스트"
    }
  ]
}
```

# notifications 앱
## 알림 조회 (읽지 않은 알림)
```
URL: /notifications/unread/
METHOD: GET
```
RESPONSE
```
{
  "status": "success",
  "message": "성공적으로 읽지 않은 알림을 반환했습니다.",
  "data": [
    {
      "id": 1,
      "is_read": false,
      "message": "읽지 않은 메시지",
      "url": "picsum.photos/200/300",
      "created_at": "2023-12-20T17:42:05.581834+09:00",
      "user": 6
    }
  ]
}
```
## 알림 상태 변경
```
URL: /notifications/read/
METHOD: PATCH
```
REQUEST
```
* list로 처리

{
	"ids": [1]
}
```
RESPONSE
```
{
  "status": "success",
  "message": "성공적으로 알림 수신 확인했습니다.",
  "data": [
    {
      "id": 1,
      "is_read": true,
      "message": "읽지 않은 메시지",
      "url": "picsum.photos/200/300",
      "created_at": "2023-12-20T17:42:05.581834+09:00",
      "user": 6
    }
  ]
}
```
## 알림 목록 조회 (전체 알림)
```
URL: '/notification/?page=1'
METHOD: GET
```
RESPONSE
```
{
  "status": "success",
  "message": "성공적으로 전체 알림을 반환했습니다.",
  "data": [
    {
      "id": 1,
      "is_read": false,
      "message": "읽지 않은 메시지",
      "url": "picsum.photos/200/300",
      "created_at": "2023-12-20T17:42:05.581834+09:00",
      "user": 6
    },
    {
      "id": 2,
      "is_read": true,
      "message": "읽은 메시지",
      "url": "picsum.photos/200/300",
      "created_at": "2023-12-20T17:42:17.974929+09:00",
      "user": 6
    }
  ]
}
```

# posts 앱
## 글 생성
```
URL: /posts/
METHOD: POST
```
REQUEST
```
{
	"title": "post 테스트 제목",
	"category": "공지사항",
	"content": "테스트 내용"
}
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "data": {
    "post_id": 1
  }
}
```
## 공지사항 목록 조회
```
URL: /posts/notices/?page=1
METHOD: GET
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "title": "공지사항",
      "category": "notice",
      "created_at": "2023-12-21T00:21:14.498326+09:00",
      "updated_at": "2023-12-21T00:21:14.498326+09:00",
      "view_count": 0,
      "is_pinned": true,
      "author": 1
    },
    {
      "id": 2,
      "title": "공지1",
      "category": "notice",
      "created_at": "2023-12-21T00:22:05.328023+09:00",
      "updated_at": "2023-12-21T00:22:05.329022+09:00",
      "view_count": 0,
      "is_pinned": false,
      "author": 1
    }
  ]
}
```
## 목록 조회
```
URL: /posts/?category=creation
METHOD: GET
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 4,
      "title": "테스트 소설",
      "category": "creation-novel",
      "created_at": "2023-12-21T00:24:10.679280+09:00",
      "updated_at": "2023-12-21T00:24:10.679280+09:00",
      "view_count": 0,
      "is_pinned": false,
      "author": 1
    }
  ]
}
```

## 인기 목록 조회
```
URL: /posts/hot/
METHOD: GET

*명세에는 ‘/posts/hot/?count={count}’라고 되어있는데 count의 경우 들고오는 갯수 지정
```
RESPONSE
```
* 공지사항을 제외한 게시글 반환받았습니다.

{
  "status": "success",
  "message": "Success message",
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 3,
      "title": "테스트 질의",
      "category": "qna",
      "created_at": "2023-12-21T00:23:47.142752+09:00",
      "updated_at": "2023-12-21T00:23:47.142752+09:00",
      "view_count": 0,
      "is_pinned": false,
      "author": 2
    },
    {
      "id": 4,
      "title": "테스트 소설",
      "category": "creation-novel",
      "created_at": "2023-12-21T00:24:10.679280+09:00",
      "updated_at": "2023-12-21T00:24:10.679280+09:00",
      "view_count": 0,
      "is_pinned": false,
      "author": 1
    }
  ]
}
```

## 상세 조회
```
URL: /posts/1/
METHOD: GET
```
RESPONSE
```
*view_count 올라가는 것 확인했습니다

{
  "status": "success",
  "message": "Success message",
  "data": {
    "id": 1,
    "title": "공지사항",
    "category": "notice",
    "content": "테스트",
    "created_at": "2023-12-21T00:21:14.498326+09:00",
    "updated_at": "2023-12-21T00:32:07.103619+09:00",
    "view_count": 1,
    "is_pinned": true,
    "author": 1
  }
}
```
## 게시글 생성
```
URL: /posts/
METHOD: POST
```
REQUEST
```
* category에 의미 없는 값을 넣을 때에도 생성이 됩니다. 이 때 Category는 비어있습니다.


{
    "title" : "POST_TITLE",
    "category" : "CATEGORY",
    "content" : "POST_CONTENT"
}
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "data": {
    "post_id": 5
  }
}
```
## 게시글 수정
```
URL: /posts/6/
METHOD: PATCH

*PUT 불가
```
REQUEST
```
{
    "title" : "수정"
}
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "data": null
}
```
게시글 작성자가 아닐 때 RESPONSE
```
{
  "status": "UNAUTHORIZED",
  "message": "게시글 작성자가 아닙니다.",
  "data": null
}
```

## 게시글 삭제
```
URL: /posts/6/
METHOD: DELETE
```
RESPONSE
```
*여기서도 게시글 작성자가 아니면 위와 같은 결과

{
  "status": "success",
  "message": "Success message",
  "data": null
}
```

# recruits 앱
## 인기 목록 조회
```
URL: /recruits/hot/
METHOD: GET

* ?쿼리 미적용상태
```
RESPONSE
```
[
  {
    "id": 1,
    "team": 1,
    "author": 2,
    "title": "테스트 모집글 제목",
    "content": "테스트",
    "region": "서울",
    "created_at": "2023-12-21T00:18:26.452834+09:00",
    "updated_at": "2023-12-21T00:18:26.455831+09:00",
    "view_count": 0
  }
]
```

## 목록 조회
```
URL: /recruits/
METHOD: GET

* ?쿼리 구현 필요, pagination 필요
```
RESPONSE
```
[
  {
    "id": 1,
    "team": 1,
    "author": 2,
    "title": "테스트 모집글 제목",
    "content": "테스트",
    "region": "서울",
    "created_at": "2023-12-21T00:18:26.452834+09:00",
    "updated_at": "2023-12-21T00:18:26.455831+09:00",
    "view_count": 0
  }
]
```

## 상세 조회
```
URL: /recruits/1/
METHOD: GET
```
RESPONSE
```
{
  "id": 1,
  "team": 1,
  "author": 2,
  "title": "테스트 모집글 제목",
  "content": "테스트",
  "region": "서울",
  "created_at": "2023-12-21T00:18:26.452834+09:00",
  "updated_at": "2023-12-21T00:44:45.539830+09:00",
  "view_count": 1
}
```

## 모집글 생성
```
URL: /recruits/
METHOD: POST
```
REQUEST
```
{
  "title": "테스트 테스트!",
  "content": "테스트내용",
  "region": "경기",
  "frequency": "매월",
  "week": "첫번째, 세번째",
  "day": "월요일, 목요일",
  "category": "독서모임",
  "max_attendance": 10
}
```
RESPONSE
```
*id만 덜렁 날아왔습니다..

2
```

## 모집글 수정
```
URL: /recruits/2/
METHOD: PATCH

* PUT도 받을 수는 있으나 모든 내용이 들어있어야하며, author 값을 같이 첨부해야합니다. 필요하다면 수정
```
REQUEST
```
{
  "title": "테스트 테스트!",
  "content": "테스트내용",
  "region": "경기",
  "frequency": "없음",
  "week": "두번째, 네번째",
  "day": "수요일, 일요일",
  "category": "합평모임",
  "max_attendance": 10
}
```
RESPONSE
```
{
  "id": 1,
  "team": 1,
  "author": 2,
  "title": "테스트 테스트!",
  "content": "테스트내용",
  "region": "경기",
  "created_at": "2023-12-21T00:18:26.452834+09:00",
  "updated_at": "2023-12-21T00:51:46.721861+09:00",
  "view_count": 2
}
```

## 모집글 삭제
```
URL: /recruits/1/
METHOD: DELETE
```
RESPONSE
```
* 메시지가 첨부가 안됩니다. Status Code 204

```

## 참가 신청
```
URL: /recruits/3/apply/
METHOD: POST
```
RESPONSE
```
{
  "detail": "신청이 완료되었습니다."
}
```
이미 신청한 모임에 신청 시 RESPONSE
```
{
  "detail": "이미 신청한 멤버입니다."
}
```

## 참가 신청 취소
```
URL: /recruits/3/apply/
METHOD: DELETE
```
RESPONSE
```
{
  "detail": "신청이 취소되었습니다."
}
```
신청하지 않은 모임에 취소 요청 시 RESPONSE
```
{
  "detail": "취소할 신청이 없습니다."
}
```

## 참가 신청 확인
```
URL: /recruits/3/apply/
METHOD: GET
```
RESPONSE
```
* is_approved=false만 출력됩니다.

[
  {
    "user": 2,
    "team": 3,
    "is_leader": false,
    "is_approved": false
  }
]
```

# teams 앱
## 모임 생성
```
모집 게시글 작성 시 자동으로 생성됩니다
```
## 모임 목록 조회
```
URL: /teams/
METHOD: GET

* ?쿼리 구현 필요
```
RESPONSE
```
[
  {
    "id": 1,
    "name": "테스트유저의 모임",
    "category": "독서모임",
    "is_closed": false,
    "location": null,
    "max_attendance": 10,
    "current_attendance": 0,
    "introduce": null,
    "image": null
  },
  {
    "id": 2,
    "name": "테스트유저의 모임",
    "category": "독서모임",
    "is_closed": false,
    "location": null,
    "max_attendance": 10,
    "current_attendance": 1,
    "introduce": null,
    "image": null
  },
  {
    "id": 3,
    "name": "관리자모임",
    "category": "독서모임",
    "is_closed": false,
    "location": "",
    "max_attendance": 10,
    "current_attendance": 1,
    "introduce": "",
    "image": null
  }
]
```
## 모임 정보 조회
```
URL: /teams/1/
METHOD: GET
```
RESPONSE
```
{
  "name": "테스트유저의 모임",
  "category": "독서모임",
  "is_closed": false,
  "location": null,
  "max_attendance": 10,
  "current_attendance": 0,
  "introduce": null,
  "image": null,
  "applied_member": 0,
  "is_leader": true,
  "frequency": "매월",
  "day": "월요일, 목요일",
  "week": "첫번째, 세번째",
  "start_time": null,
  "end_time": null
}
```

## 모임 정보 변경
```
URL: /teams/1/
METHOD: PATCH

* 위에 언급된 바와 같이 모든 정보를 다 넣으면(team까지) PUT도 가능합니다
```
REQUEST
```
{
	"name" : "팀명",
	"category" : "합평모임",
	"is_closed" : true, 
	"max_attendance" : 123,
	"introduce" : "팀 소개"
}
```
RESPONSE
```
* is_leader는 모임 정보가 아니지만 모임 프로필에서 로그인한 유저가 리더인지 아닌지 보여줘야하기 때문에 들어있습니다.

{
  "name": "팀명",
  "category": "합평모임",
  "is_closed": true,
  "location": null,
  "max_attendance": 123,
  "current_attendance": 0,
  "introduce": "팀 소개",
  "image": null,
  "applied_member": 0,
  "is_leader": true,
  "frequency": "매월",
  "day": "월요일, 목요일",
  "week": "첫번째, 세번째",
  "start_time": null,
  "end_time": null
}
```

카테고리 외 다른 것 입력 시 RESPONSE
```
{
  "category": [
    "\"모임\"이 유효하지 않은 선택(choice)입니다."
  ]
}
```
## 참가 신청 승인
```
URL: /teams/1/join/
METHOD: PUT, PATCH

*PUT PATCH 결과는 같습니다
```
REQUEST
```
*신청넣어둔 관리자의 id입니다

{
	"user": 1
}
```
RESPONSE
```
{
  "detail": "참가신청 승인 완료되었습니다."
}
```

## 모임 나가기
```
URL: /teams/1/leave/
METHOD: DELETE
```
RESPONSE
```
* 메시지가 없이 204 NO Content만 전달받습니다
* 모임의 리더가 나가서 다음 index인 관리자가 리더를 받았습니다.

```
리더 혼자일 때 모임 나가기 RESPONSE
```
* 다음 리더를 찾아야하는데 찾을 수 없어서 404 Not Found가 떴습니다..

{
  "detail": "찾을 수 없습니다."
}
```


## 리더 변경
```
URL: /teams/1/leader/
METHOD: PUT
```
REQUEST
```
{
	"user": 1
}
```
RESPONSE
```
* Response 메시지를 작성해두었지만 serializer.data가 출력됩니다..
* 요청한 계정은 is_leader false, 요청받은 계정은 is_leader true로 변경됩니다.

{
  "user": 2
}
```

## 구성원 추방
```
URL: /teams/1/kick/
METHOD: DELETE
```
REQUEST
```
{
	"user_id": 3
}
```
RESPONSE
```
* 메시지 없이 204 No Content

```

## 모임 삭제
```
URL: /teams/1/
METHOD: DELETE
```
RESPONSE
```
* Status 204 No Content만 옵니다.

```

## 구성원 목록 조회
```
URL: /teams/1/members/
METHOD: GET
```
RESPONSE
```
[
  {
    "user": 1,
    "team": 1,
    "is_leader": false,
    "is_approved": true
  },
  {
    "user": 2,
    "team": 1,
    "is_leader": true,
    "is_approved": true
  }
]
```
## 내가 소속된 모임 조회
```
URL: /teams/myteams/
METHOD: GET
```
RESPONSE
```
[
  {
    "id": 2,
    "name": "테스트유저의 모임",
    "category": "독서모임",
    "is_closed": false,
    "location": null,
    "max_attendance": 10,
    "current_attendance": 1,
    "introduce": null,
    "image": null
  },
  {
    "id": 3,
    "name": "관리자모임",
    "category": "독서모임",
    "is_closed": false,
    "location": "",
    "max_attendance": 10,
    "current_attendance": 1,
    "introduce": "",
    "image": null
  }
]
```

# schedules 앱
## 일정 생성
```
모집 게시글 생성 때 같이 생성됩니다.
특정일 field를 제거하면서 모임과 1:1 관계가 되었기 때문에 추가로 생성할 일이 없을 것 같습니다.
```
## 일정 정보 변경
```
URL: /schedule/{schedule_id}/
METHOD: PATCH

*위의 형태로 형섭님이 작성해주셨습니다...만
모임 정보 변경 페이지에서 일정을 변경하기 때문에
이 URL을 쓸 용도를 찾지 못했습니다.
* 테스트도 미뤘습니다.
```

# comments 앱
## 댓글 작성
```
URL: /comments/
METHOD: POST
```
REQUEST
```
* post_id, recruit_id중 하나만 있어야합니다. 둘 다 들어가있으면 post_id만 인식합니다.
* to_user의 경우 필드명이 직관적이지 않습니다. 유저에 관계된 것이 아니라 '원댓글'의 형태라서 Comment의 ID가 들어갑니다.

{
    "post_id" : 2,
		"recruit_id" : 2,
		"content": "내용",
		"to_user": 1
}
```
RESPONSE
```
{
  "detail": "댓글이 생성되었습니다."
}
```

## 댓글 수정
```
URL: /comments/1/
METHOD: PATCH
```
REQUEST
```
{
		"content": "변경한 내용"
}
```
RESPONSE
```
{
  "datail': '댓글이 수정되었습니다."
}
```
## 댓글 삭제
```
URL: /comments/1/
METHOD: DELETE
```
RESPONSE
```
Status: 204 No Content
```

## 댓글 리스트 조회
```
URL: /comments/
METHOD: GET

*URL
/comments/?post_id=1
/comments/?recruit_id=2&page1
등으로 게시물 검색, 페이지네이션 구현되었습니다.
```
RESPONSE
```
{
  "status": "success",
  "message": "Success message",
  "count": 5,
  "next": null,
  "previous": null,
  "results": [
    {
      "user_id": 4,
      "recruit_id": null,
      "post_id": 1,
      "content": "내용4",
      "to_user": null,
      "created_at": "2023-12-22T01:10:45.582867+09:00",
      "updated_at": "2023-12-22T01:10:45.582867+09:00"
    },
    {
      "user_id": 4,
      "recruit_id": null,
      "post_id": 1,
      "content": "내용3",
      "to_user": null,
      "created_at": "2023-12-22T01:10:44.151862+09:00",
      "updated_at": "2023-12-22T01:10:44.151862+09:00"
    },
    {
      "user_id": 4,
      "recruit_id": null,
      "post_id": 1,
      "content": "내용2",
      "to_user": null,
      "created_at": "2023-12-22T01:10:42.593439+09:00",
      "updated_at": "2023-12-22T01:10:42.593439+09:00"
    },
    {
      "user_id": 4,
      "recruit_id": null,
      "post_id": 1,
      "content": "내용1",
      "to_user": null,
      "created_at": "2023-12-22T01:10:38.365240+09:00",
      "updated_at": "2023-12-22T01:10:38.365240+09:00"
    },
    {
      "user_id": 4,
      "recruit_id": null,
      "post_id": 1,
      "content": "내용",
      "to_user": null,
      "created_at": "2023-12-22T01:10:32.611876+09:00",
      "updated_at": "2023-12-22T01:10:32.611876+09:00"
    }
  ]
}
```

# likes 앱

## 추천 등록
```
URL: /likes/like_post/
METHOD: POST
```
REQUEST
```
*원래 post_id, recruit_id 중 하나만 받아야합니다.
*오류로 2개 같이 보내면 post_id를 우선 취급하는 것을 확인했습니다

{
		"post_id" : 1,
		"recurit_id" : 1
}
```
RESPONSE
```
{
  "user": 4,
  "community_post": 1,
  "recruitment_post": null
}
```
## 추천 취소
```
URL: /likes/unlike_post/
METHOD: DELETE
```
REQUEST
```
* 추천 등록과 같습니다.
{
		"post_id" : 1,
		"recurit_id" : 1
}
```
RESPONSE
```
{
  "message": "좋아요가 취소되었습니다."
}
```


## 해당 view의 주석으로 대체
```
- 내가 해당 게시물에 좋아요했는지 확인:
  - URL: GET /likes/is_liked/?post_id=1 또는 GET /likes/is_liked/?recruit_id=1

- 해당 게시물에 좋아요를 얼마나 했는지 확인:
  - URL: GET /likes/like_count/?post_id=1 또는 GET /likes/like_count/?recruit_id=1
```
RESPONSE
```
해당 게시물에 좋아요를 했는지 확인
{
  "is_liked": false
}

게시물에 좋아요 얼마나 했는지 확인
{
  "likes_count": 0
}
```


# reports 앱
## 신고하기
```
URL: /reports/
METHOD: POST

* POST 외 다른 기능은 설계되어있지 않습니다.
```
REQUEST
```
{
  "user_id": 1,
  "content": "관리자 신고해봤습니다"
}
```
RESPONSE
```
{
  "status": "success",
  "message": "성공적으로 신고했습니다."
}
```