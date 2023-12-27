# ERD 기반으로 API 설계

## 1. Entitiy 식별

- User, Book, Notification
- Post, Recruit, Comment, Like
- Team, Schedule, ChatRoom, Message
- Report

## 2. Entitiy Relationship

Relationship | From | To
-- | -- | --
1:1 | Team | Recruit, ChatRoom
1:M | User | Notification, Post, Recruit, Report
1:M | Post | Comment, Like
1:M | Recruit | Comment
1:M | Team | Schedule
1:M | ChatRoom | Message
M:M | User | Team
Independent | Book | Book

## 3. API Endpoint

### 3.0. URL 명세

URL | 설명 | GET | POST | PUT | PATCH | DEL | Auth | Permit
|---|---|---|---|---|---|---|---|---|
/ | Index | ✔️​ |   |   |   |   |   |  
/users/login/ | 로그인 |   | ✔️​ |   |   |   |   |  
/users/logout/ | 로그아웃 |   | ✔️​ |   |   |  | ✔️​ |  
/users/signup/ | 회원 가입 |   | ​✔️ |   |   |   |   |  
/users/profile/ | 프로필 수정 |   |   | ✔️​ |   |  | ✔️​ | ​✔️
/users/{user_id}/profile/ | 프로필 조회 | ​✔️ |   |   |   |  | ✔️​ |  
/users/deactivate/ | 회원 탈퇴 |   |   |   |  | ​✔️ | ✔️ ​ |  
/token/refresh/ | 토큰 갱신 |   | ✔️​ |   |   |  | ✔️​ | ✔️ ​
/token/verify/ | 토큰 검증 |   | ​✔️ |   |   |   |   |  
/book/recent/ | 최신 도서 정보 조회 | ✔️​ |   |   |   |   |   |  
/notification/ | 알림 목록 조회 | ​✔️ |   |   |   |   | ✔️​ |  
/notification/read/ | 알림 읽음 처리 |   |   |   | ✔️​ |   | ✔️​ |  
/notification/unread/ | 미확인 알림 조회 | ✔️​ |   |   |   |   | ✔️​ |  
/posts/ | 게시글 생성 |   | ​✔️ |   |   |   | ​✔️ |  
/posts/ | 게시글 목록 조회 | ✔️​ |   |   |   |   |   |  
/posts/notices/ | 공지사항 목록 조회 | ✔️​ |   |   |   |   |   |  
/posts/hot/ | 인기 게시글 조회 | ​✔️ |   |   |   |   |   |  
/posts/{post_id}/ | 게시글 상세 조회 | ✔️​ |   |   |   |   |   |  
/posts/{post_id}/ | 게시글 수정 |   |   |   | ✔️​ |   | ✔️​ | ✔️ ​
/posts/{post_id}/ | 게시글 삭제 |   |   |   |   | ✔️​ | ✔️​ | ✔️ ​
/recruits/ | 게시글 목록 조회 | ✔️​ |   |   |   |   |   |  
/recruits/hot/ | 인기 모집 게시글 조회 | ✔️​ |   |   |   |   |   |  
/recruits/{recruit_id}/ | 모집 게시글 상세 조회 | ✔️​ |   |   |   |   |   |  
/recruits/ | 모집 게시글 생성 |   | ​✔️ |   |   |   | ✔️​ |  
/recruits/{recruit_id}/ | 모집 게시글 수정 |   |   | ✔️​ |   |   | ✔️​ | ✔️ ​
/recruits/{recruit_id}/ | 모집 게시글 삭제 |   |   |   |   | ✔️​ | ✔️​ | ✔️​
/recruits/{recruit_id}/apply/ | 모임 참가 신청 |   | ​✔️ |   |   |   | ​✔️ |  
/recruits/{recruit_id}/apply/ | 모임 참가 신청 취소 |   |   |   |   | ​✔️ | ✔️​ |  
/recruits/{recruit_id}/apply/ | 참가 신청 확인 조회 | ​✔️ |   |   |   |   | ✔️​ |  
/teams/ | 모임 목록 조회 | ✔️​ |   |   |   |   |   |  
/teams/{team_id}/ | 모임 정보 조회 | ✔️​ |   |   |   |   |   |  
/teams/{team_id}/ | 모임 정보 변경 |   |   | ✔️​ |   |   | ✔️​ | ✔️​
/teams/{team_id}/join/ | 구성원 신청 승인 |   |   | ✔️​ |   |   | ​✔️ | ​✔️
/teams/{team_id}/leave/ | 모임 나가기 |   |   |   |   | ​✔️ | ✔️​ |  
/teams/{team_id}/kick/ | 구성원 추방 |   | ​ |   |   | ✔️ | ​✔️ | ✔️​
/teams/{team_id}/leader/ | 모임 리더 변경 |   |   | ✔️​ |   |   | ✔️​ | ✔️​
/teams/{team_id}/ | 모임 삭제 |   |   |   |   | ​✔️ | ​✔️ | ✔️​
/teams/{team_id}/members/ | 구성원 목록 조회 | ✔️​ |   |   |   |   | ✔️​ | ✔️​
/schedule/{schedule_id}/ | 일정 변경 |   |   | ✔️​ |   |   | ✔️​ | ✔️​
/comments/ | 댓글 작성 |   | ✔️​ |   |   |   | ✔️​ |  
/comments/{comment_id}/ | 댓글 수정 |   |   | ✔️​ |   |   | ✔️​ | ✔️​
/comments/{comment_id}/ | 댓글 삭제 |   |   |   |   | ​✔️ | ​✔️ | ​✔️
/comments/ | 댓글 목록 조회 | ​✔️ |   |   |   |   |   |  
/like/ | 추천 등록 |   | ​✔️ |   |   |   | ✔️​ |  
/unlike/ | 추천 삭제 |   | ​ |   |   | ✔️  | ​✔️ |  
/chatroom/ | 채팅방 조회 | ✔️​ |   |   |   |   | ✔️​ |  
/report/ | 신고하기 |   | ​✔️ |   |   |   | ✔️​ |  


### 3.1. Web Page

- 메인 페이지
    - Endpoint : ‘’
    - Method : GET
    - Response
        
        ```html
        <html>
        <!-- frontend SPA ? -->
        </html>
        ```
        

### 3.2. User 모델




- 로그인
    - Endpoint : ‘/users/login/’
    - Method : POST
    - Request Body
        
        ```json
        {
        	"email" : "USER_NAME@DOMAIN.COM",
        	"password" : "PASSWORD",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"access_token" : "JWT_ACCESS_TOKEN",
        	"refresh_token" : "JWT_REFRESH_TOKEN"
        }
        ```
        
- 로그아웃
    - Endpoint : ‘/users/logout/’
    - Method : POST
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지"
        }
        ```
        
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지"
        }
        ```
        
- 회원 가입
    - Endpoint : ‘/users/signup/’
    - Method : POST
    - Request Body
        
        ```json
        {
        	"email" : "USER_NAME@DOMAIN.COM",
        	"password1" : "PASSWORD1",
        	"password2" : "PASSWORD2",
        	"nickname" : "NICK_NAME"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지"
        }
        ```
        
- 프로필 조회
    - Endpoint : ‘/users/{user_id}/profile’
    - Method : GET
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"nickname" : "닉네임",
        	"region" : "서울시",
        	"profile_image" : "PROFILE_URL",
        	"profile_content" : "PROFILE_BIO",
        }
        ```
        
- 프로필 수정
    - Endpoint : ‘/users/profile’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	// 선택적으로 전달된 필드만 업데이트
        	"password" : "PASSWORD",
        	"region" : "서울시",
        	"profile_image" : "NICK_NAME"
        	"profile_image" : "PROFILE_URL",
        	"profile_content" : "PROFILE_BIO",
        	// 모델에 modified_at가 추가로 필요할 것으로 생각됨.
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
          
          // 변경된 프로필 정보도 같이 전달할지 결정해야함.
        	// "nickname" : "닉네임",
        	// "region" : "서울시",
        	// "profile_image" : "PROFILE_URL",
        	// "profile_content" : "PROFILE_BIO",
        }
        ```
        
- JWT 사용 시
    - 토큰 갱신
        - Endpoint : ‘/token/refresh'
        - Method : POST
        - Request Body
            
            ```json
            {
            	"refresh_token" : "JWT_REFRESH_TOKEN"
            }
            ```
            
        - Response
            
            ```json
            {
            	"status" : "성공 코드",
            	"message" : "메시지",
            	"access_token" : "JWT_ACCESS_TOKEN",
            	"refresh_token" : "JWT_REFRESH_TOKEN"
            }
            ```
            
    - 토큰 검증
        - Endpoint : ‘/token/verify'
        - Method : POST
        - Request Body
            
            ```json
            {
            	"access_token" : "JWT_ACCESS_TOKEN"
            }
            ```
            
        - Response
            
            ```json
            {
            	"status" : "성공 코드",
            	"message" : "메시지",
            }
            ```
            
- 회원 탈퇴
    - Endpoint : ‘/users/deactivate’
    - Method : DELETE
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        

### 3.3. Book 모델
- 최근 도서 정보 조회
    - Endpoint : ‘/book/recent/?count={count}’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [ 
        		// 
        	]
        }
        ```
        

### 3.4. Notification 모델

- 알림 조회
    - Endpoint : ‘/notification/unread/’
    - Method : GET
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [
        		{
        			"id" : "NOTIFICATION_ID",
        			"message" : "MESSAGE CONTENT",
        			"url" : "관련 LINK"
        		},{
        			"id" : "NOTIFICATION_ID",
        			"message" : "MESSAGE CONTENT",
        			"url" : "관련 LINK"
        		}, // ...
        	]
        }
        ```
        
- 알림 상태 변경
    
    읽음 표시 등 알림의 상태를 변경하는 API
    
    - Endpoint : ‘/notification/read/’
    - Method : PATCH
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	"ids" : [1,2,3,4,5]
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 알림 목록 조회
    - Endpoint : ‘/notification/?page={page}’
    - Method : GET
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"count" : 1337,
        	"next" : "",
        	"previous" : "", 
        	"results" : [
        		{
        			"id" : "NOTIFICATION_ID",
        			"message" : "MESSAGE CONTENT",
        			"url" : "관련 LINK"
        		},{
        			"id" : "NOTIFICATION_ID",
        			"message" : "MESSAGE CONTENT",
        			"url" : "관련 LINK"
        		}, // ...
        	]
        }
        ```
        

### 3.5. Post 모델
- 공지사항 목록 조회
    - Endpoint : ‘/posts/notices/&page={page}’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"count" : 1337,
        		"next" : "",
        		"previous" : "", 
        		"results" : [{
        				"id" : "POST_ID",
        				"title" : "POST_TITLE",
        				"user_id" : "USER_ID",
        				"category" : "CATEGORY",
        				"views_count" : "VIEW_COUNT",
        				"created_at" : "Sat May 19 11:14:27 2018",
        				"updated_at" : "Sat May 19 11:14:27 2018",
        				// "likes" : "LIKE_COUNT"
        			},{
        				"id" : "POST_ID",
        				"title" : "POST_TITLE",
        				"user_id" : "USER_ID",
        				"category" : "CATEGORY",
        				"views_count" : "VIEW_COUNT",
        				"created_at" : "Sat May 19 11:14:27 2018",
        				"updated_at" : "Sat May 19 11:14:27 2018",
        				// "likes" : "LIKE_COUNT"
        			} // ....
        		]
        	}
        }
        ```
        
- 목록 조회
    
    공지 사항 제외한 게시글 목록 조회
    
    - Endpoint : ‘/posts/?search={search}&category={category}&order_by={order_by}&order={order}&page={page}?author={author}’
    - Method : GET
    - Response

    ```json
    {
    	"status" : "성공 코드",
    	"message" : "메시지",
    	"data" : {
    		"count" : 1337,
    		"next" : "",
    		"previous" : "", 
    		"results" : [{
    				"id" : "POST_ID",
    				"title" : "POST_TITLE",
    				"user_id" : "USER_ID",
    				"category" : "CATEGORY",
    				"views_count" : "VIEW_COUNT",
    				"created_at" : "Sat May 19 11:14:27 2018",
    				"updated_at" : "Sat May 19 11:14:27 2018",
    				// "likes" : "LIKE_COUNT"
    			},{
    				"id" : "POST_ID",
    				"title" : "POST_TITLE",
    				"user_id" : "USER_ID",
    				"category" : "CATEGORY",
    				"views_count" : "VIEW_COUNT",
    				"created_at" : "Sat May 19 11:14:27 2018",
    				"updated_at" : "Sat May 19 11:14:27 2018",
    				// "likes" : "LIKE_COUNT"
    			} // ...
    		]
    	}
    }
    ```
    
- 인기 목록 조회
    - Endpoint : ‘/posts/hot/?count={count}’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [{
        				"id" : "POST_ID",
        				"title" : "POST_TITLE",
        				"user_id" : "USER_ID",
        				"category" : "CATEGORY",
        				"views_count" : "VIEW_COUNT",
        				"created_at" : "Sat May 19 11:14:27 2018",
        				"updated_at" : "Sat May 19 11:14:27 2018",
        				// "likes" : "LIKE_COUNT"
        			},{
        				"id" : "POST_ID",
        				"title" : "POST_TITLE",
        				"user_id" : "USER_ID",
        				"category" : "CATEGORY",
        				"views_count" : "VIEW_COUNT",
        				"created_at" : "Sat May 19 11:14:27 2018",
        				"updated_at" : "Sat May 19 11:14:27 2018",
        				// "likes" : "LIKE_COUNT"
        			} // ...
        		]
        	}
        }
        ```
        
- 상세 조회
    - Endpoint : ‘/posts/{post_id}/’
    - Method : GET
    - Response
        
        ```json
        // data 에 wrap 
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"id" : "POST_ID",
        		"title" : "POST_TITLE",
        		"user_id" : "USER_ID",
        		"category" : "CATEGORY",
        		**"content" : "POST_CONTENT",** 
        		"views_count" : "VIEW_COUNT",
        		"likes" : "LIKE_COUNT"
        	}
        }
        // unwrapped model
        {
        		"id" : "POST_ID",
        		"title" : "POST_TITLE",
        		"user_id" : "USER_ID",
        		"category" : "CATEGORY",
        		**"content" : "POST_CONTENT",** 
        		"views_count" : "VIEW_COUNT",
        		"likes" : "LIKE_COUNT"
        	}
        ```
        
- 글 생성
    - Endpoint : ‘/posts/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        {
        		"title" : "POST_TITLE",
        		// "user_id" : "USER_ID",
        		"category" : "CATEGORY",
        		**"content" : "POST_CONTENT",**
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"post_id" : "CREATED_POST_ID"
        	}
        }
        ```
        
- 글 수정
    - Endpoint : ‘/posts/{post_id}’
    - Method : PATCH
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	// 선택적으로 전달된 필드만 업데이트
        	"title" : "POST_TITLE",
        	"content" : "POST_CONTENT", 
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 글 삭제
    - Endpoint : ‘/posts/{post_id}’
    - Method : DELETE
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        

### 3.6. Recruit 모델

- 인기 목록 조회
    - Endpoint : ‘/recruits/hot/?count={count}&order_by={order_by}’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [
        			// 내용 필드를 제외한 Recruit 목록 
        		]
        	}
        }
        ```
        
- 목록 조회
    - Endpoint : ‘/recruits/?search={search}&region={region}&category={category}&order_by={order_by}&order={order}&page={page}’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"count" : 1337,
        		"next" : "",
        		"previous" : "", 
        		"results" : [
        			// 내용 필드를 제외한 Recruit 목록 
        		]
        	}
        }
        ```
        
- 상세 조회
    - Endpoint : ‘/recruits/{recruit_id}/’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 내용 필드를 포함한 Recruit 게시글 정보 
        	}
        }
        ```
        
- 모집 글 생성
    - Endpoint : ‘/recruits/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        // 모집 글 생성과 팀 생성을 동시에 하려면
        // Recruit와 Team Model 필드를 동시에 사용해야함
        {
        		"title" : "RECRUIT_TITLE",
        		"content" : "RECRUIT_CONTENT",
        		// 팀 모델 관련 필수 파라미터
        		"category" : "CATEGORY",
        		"leader_id" : "USER_ID",
        		"max_attendance" : 5,
        		// region
        		// 일정 모델 관련 옵션 파라미터
        		"frequency" : "frequency"
        		"week": "week",
        		"day": "day",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"recruit_id" : "CREATED_RECRUIT_ID"
        	}
        }
        ```
        
- 모집 글 수정
    - Endpoint : ‘/recruits/{recruit_id}’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	// 선택적으로 전달된 필드만 업데이트
        	"title" : "RECRUIT_TITLE",
        	"content" : "RECRUIT_CONTENT",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 모집 글 삭제
    - Endpoint : ‘/recruits/{recruit_id}/’
    - Method : DELETE
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 참가 신청
    - Endpoint : ‘/recruits/{recruit_id}/apply/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"대기 상태"
        	}
        }
        ```
        
- 참가 신청 취소
    - Endpoint : ‘/recruits/{recruit_id}/apply/’
    - Method : DELETE
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 참가 신청 확인
    - Endpoint : ‘/recruits/{recruit_id}/apply/’
    - Method : GET
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        

### 3.7. Team 모델(모임)

- 모임 생성(자동 생성)
    
    모집 게시글 작성 시 자동으로 생성
    
- 모임 목록 조회
    - Endpoint : ‘/teams/?search={search}&category={category}&order_by={order_by}&order={order}?page={page}’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"count" : 1337,
        		"next" : "",
        		"previous" : "", 
        		"results" : [
        			// 팀 목록 
        		]
        	}
        }
        ```
        
- 모임 정보 조회
    - Endpoint : ‘/teams/{team_id}/’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 팀 상세 정보 
        	}
        }
        ```
        
- 모임 정보 변경
    - Endpoint : ‘/teams/{team_id}/’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	// 선택적으로 전달된 필드만 업데이트
        	"name" : "팀명", // 팀명 변경
        	"category" : "카테고리", // 카테고리 변경
        	"is_closed" : true, // 임의로 모집 여부 변경, 현재 인원이 최대 인원 이상인 경우 변경 불가
        	"max_attendance" : 123, // 인원 변경
        	"introduce" : "팀 소개", // 팀 소개 변경
        	"image" : "팀 이미지 URL", // 이미지 변경 
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 팀 상세 정보
        			// 응답 값을 이용하여 UI 상 정보를 업데이트
        	}
        }
        ```
        
- 참가 신청 승인
    - Endpoint : ‘/teams/{team_id}/join/’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	"user_id" : "팀원 1의 ID",
        	"status" : "accept",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 팀 상세 정보
        			// 응답 값을 이용하여 UI 상 정보를 업데이트
        	}
        }
        ```
        
- 모임 나가기
    - Endpoint : ‘/teams/{team_id}/leave/’
    - Method : DELETE
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 팀 상세 정보
        			// 응답 값을 이용하여 UI 상 정보를 업데이트
        	}
        }
        ```
        
- 리더 변경
    - Endpoint : ‘/teams/{team_id}/leader/’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	// 선택적으로 전달된 필드만 업데이트
        	"id" : "팀 ID", // 팀 ID 변경
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 팀 상세 정보
        			// 응답 값을 이용하여 UI 상 정보를 업데이트
        	}
        }
        ```
        
- 모임 삭제
    - Endpoint : ‘/teams/{team_id}’
    - Method : DELETE
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 구성원 추방
    - Endpoint : ‘/teams/{team_id}/kick/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	"user_id" : "팀원 1의 ID",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 구성원 목록 조회
    - Endpoint : ‘/teams/{team_id}/members/’
    - Method : GET
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [] // "구성원 목록"
        }
        ```
        

### 3.8. Schedule 모델

- 일정 생성(자동 생성)
    
    모집 게시글 작성 시 Team 모델과 함께 자동 생성
    
- 일정 정보 변경
    - Endpoint : ‘/schedule/{schedule_id}/’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	"Authorization" : "Bearer JWT_ACCESS_TOKEN"
        }
        ```
        
    - Request Body
        
        ```json
        {
        	// 선택적으로 전달된 필드만 업데이트
        	"frequency" : "주기 변경",
        	"day" : "",
        	"week" : "",
        	"start_time" : "시작 시간 변경",
        	"start_time" : "종료 시간 변경",
        }
        ```
        
    - Response
        
        ```json
        
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		// 일정 정보
        	}
        }
        ```
        

### 3.9. Comment 모델

- 댓글 작성
    - Endpoint : ‘/comments/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        {
        		"post_id" : "커뮤니티 게시글 ID",
        		"recurit_id" : "모임 게시글 ID",
        		"content" : "댓글 내용",
        		"to_user" : "원 댓글 작성자",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"comment_id" : "CREATED_COMMENT_ID"
        	}
        }
        ```
        
- 댓글 수정
    - Endpoint : ‘/comments/{comment_id}/’
    - Method : PUT
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        {
        		"content" : "댓글 내용",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"comment_id" : "COMMENT_ID"
        	}
        }
        ```
        
- 댓글 삭제
    - Endpoint : ‘/comments/{comment_id}/’
    - Method : Delete
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
- 댓글 리스트 조회
    - Endpoint : ‘/comments/?post_id={post_id}&recurit_id={recurit_id}&page={page}’
    - Method : GET
    - Request Body
        
        ```json
        {
        		"content" : "댓글 내용",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [{
        			// 댓글 상세 정보
        		}
        	]
        }
        ```
        

### 3.10. Like 모델

- 추천 등록
    - Endpoint : ‘/like/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        {
        		"post_id" : "커뮤니티 게시글 ID",
        		"recurit_id" : "모임 게시글 ID",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"like" : true, // false
        	}
        }
        ```
        
- 추천 상태 확인
    - Endpoint : ‘/like?post_id={post_id}&recurit_id={recurit_id}’
    - Method : GET
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Response
        
        ```json
        
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"id" : "LIKE ID"
        		"is_like" : true, // false
        	}
        }
        ```
        
- 추천 해제
    - Endpoint : ‘/unlike/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        {
        		"like_id" : "LIKE_ID",
        }
        ```
        
    - Response
        
        ```json
        
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : {
        		"like" : true, // false
        	}
        }
        ```
        

### 3.11. ChatRoom모델

- 채팅방 입장
    - WebSocket Endpoint : ‘ws://[domain]/chatroom/{chatroom_id}/’
    - Method : GET
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 채팅방 입장 가능
        	// 웹소켓 인증 구현 해야함
        	// 1. Connect 시 JWT 토큰 인증
        	// 2. 연결 후 특정 시간 이내에 인증 절차 진행**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Response
        
        ```json
        // WS DATA Stream
        // 임의 예시
        {
        	"
        		"last_messages" : [{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	},{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	},{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	},{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	}]
        }
        
        ```
        
- 채팅방 목록 조회
    - Endpoint : ‘/chatroom/’
    - Method : GET
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [{
        			
        		}
        	]
        }
        ```
        

### 3.11. ChatRoom모델

- 채팅방 입장
    - WebSocket Endpoint : ‘ws://[domain]/chatroom/{chatroom_id}/’
    - Method : GET
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 채팅방 입장 가능
        	// 웹소켓 인증 구현 해야함
        	// 1. Connect 시 JWT 토큰 인증
        	// 2. 연결 후 특정 시간 이내에 인증 절차 진행**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Response
        
        ```json
        // WS DATA Stream
        // 임의 예시
        {
        	"
        		"last_messages" : [{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	},{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	},{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	},{
        			"user" : "유저 닉네임",
        			"message" : "메시지 내용"
        	}]
        }
        
        ```
        
- 채팅방 목록 조회
    - Endpoint : ‘/chatroom/’
    - Method : GET
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        	"data" : [{
        			
        		}
        	]
        }
        ```
        

### 3.12. Message 모델

- 이전 메시지 조회
    
    
- 메시지 전송
    - Endpoint : ‘ws://’
    - Payload
        
        ```json
        {
        		"message" : "메시지 내용"
        }
        ```
        

### 3.13. Report 모델

- 신고하기
    - Endpoint : ‘/report/’
    - Method : POST
    - Request Header
        
        ```json
        {
        	**// 로그인 된 사용자만 모집 글 쓰기 가능**
        	**"Authorization" : "Bearer JWT_ACCESS_TOKEN"** 
        }
        ```
        
    - Request Body
        
        ```json
        {
        		"user_id" : "유저 ID",
        		"content" : "신고 내용",
        }
        ```
        
    - Response
        
        ```json
        {
        	"status" : "성공 코드",
        	"message" : "메시지",
        }
        ```
        
    

## 4. 실시간 채팅방 WebSocket API 문서

## **개요 (Overview)**

이 API는 실시간 채팅방을 구현하기 위한 WebSocket 엔드포인트를 제공합니다. 사용자는 WebSocket을 통해 채팅 메시지를 보낼 수 있으며, 서버는 실시간으로 메시지를 전달합니다.

## **엔드포인트 목록 (Endpoint List)**

### **1. WebSocket 연결 (WebSocket Connection)**

### 엔드포인트

```arduino
arduinoCopy code
ws://example.com/chat

```

### 설명

클라이언트는 위 엔드포인트를 통해 WebSocket 연결을 수립합니다.

### **2. 메시지 송신 (Message Sending)**

### 엔드포인트

```bash
bashCopy code
SEND /chat/send

```

### 설명

클라이언트는 이 엔드포인트를 통해 메시지를 서버에 전송합니다.

### 요청 예제

```json
jsonCopy code
{
  "message": "안녕하세요!"
}

```

### **3. 메시지 수신 (Message Receiving)**

### 엔드포인트

```bash
bashCopy code
RECEIVE /chat/receive

```

### 설명

서버는 새로운 메시지가 도착할 때마다 클라이언트에게 메시지를 전송합니다.

### 응답 예제

```json
jsonCopy code
{
  "username": "john_doe",
  "message": "안녕하세요!",
  "timestamp": "2023-12-14T12:34:56"
}

```

## **프로토콜 및 데이터 포맷 (Protocol and Data Format)**

이 API는 웹소켓 (WebSocket) 프로토콜을 사용하며, 메시지는 JSON 형식으로 전송됩니다.

## **인증 및 보안 (Authentication and Security)**

현재는 별도의 인증이 필요하지 않습니다. 그러나 보안을 강화하기 위해 SSL/TLS를 사용하는 것이 권장됩니다.

## **에러 처리 (Error Handling)**

다양한 상황에 대한 에러 코드와 그에 따른 응답을 정의합니다. 예를 들면, 인증 에러, 유효하지 않은 메시지 형식 등이 있을 수 있습니다.

## **WebSocket 연결 관리 (WebSocket Connection Management)**

WebSocket 연결이 수립되면 일정 주기로 특정 메시지를 서버에 보내어 연결을 유지하는 것이 권장됩니다.

## **사용 예제 (Usage Examples)**

### **JavaScript (using WebSocket API)**

```jsx
javascriptCopy code
const socket = new WebSocket('ws://example.com/chat');

socket.addEventListener('open', (event) => {
  console.log('WebSocket 연결이 열렸습니다.');
});

socket.addEventListener('message', (event) => {
  const data = JSON.parse(event.data);
  console.log(`새로운 메시지: ${data.message}`);
});

// 메시지 전송 예제
const messageToSend = {
  message: '안녕하세요!'
};
socket.send(JSON.stringify(messageToSend));

```

## **변경 이력 (Changelog)**

- **버전 1.0.0 (2023-12-14):**
    - 초기 릴리스.



