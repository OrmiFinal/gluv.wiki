# 실시간 채팅방 WebSocket API 문서 
- 이 API는 실시간 채팅방 기능을 위한 WebSocket EndPoint를 제공합니다. 
- 사용자는 WebSocket을 통해 채팅 메시지를 주고 받을 수 있으며, 현재 접속중인 사용자를 식별할 수 있습니다.

## EndPoint 
```
ws://[SERVER_IP]/ws/v1/:chatroom_id
```
- ChatRoom ID에 따라 원하는 채팅방에 입장할 수 있습니다.
- 입장 권한이 없는 경우 WebSocket 연결이 중단됩니다.

## WebSocket 연결
위에서 주어진 EndPoint를 통해 WebSocket 연결을 수립합니다. 

## WebSocket 인증
클라이언트는 WebSocket 연결 시 서버로부터 아래의 형식으로 로그인을 요구받습니다. 동시에 채팅방 이름을 전달 받습니다.
```json
{
    "type" : "login",
    "name" : "채팅방 이름",
    "message": "required"
}
```
이후 클라이언트는 JWT 토큰을 가지고 아래의 형식으로 인증을 시도합니다. 
```json
{
    "type" : "auth",
    "access_token" : "JWT_ACCESS_TOKEN",
}
```
인증 성공 시 이전 채팅 기록과 실시간 채팅 내용을 수신할 수 있습니다.

## 채팅 메시지 수신
클라이언트는 아래의 형식으로 채팅 내역을 수신할 수 있습니다.
```json
{
    "type": "chat_message",
    "message" : "채팅 내용",
    "sender": "UserID",
    "nickname" : "Nickname"
}
```

## 채팅 메시지 발신
클라이언트는 아래의 형식으로 채팅 메시지를 발신할 수 있습니다.
```json
{
    "type": "chat_message",
    "message" : "채팅 내용",
    "sender": "UserID"
}
```

## 현재 접속자 정보 수신
클라이언트는 아래의 형식으로 현재 접속중인 사용자의 정보를 전달받습니다.
```json
{
    "type": "current_users",
    "users": [{
        "id" : "UserID_1",
        "nickname": "Nickname_2"
    },{
        "id" : "UserID_2",
        "nickname": "Nickname_2"
    }]
}
```