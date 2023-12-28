# gluv Wiki
프로젝트를 진행하면서 준비한 기획문서, 필요한 내용 등을 기록한 Wiki입니다.

## gluv 바로가기
 - [Backend Repository](https://github.com/OrmiFinal/gluv)
 - [Frontend Repository](https://github.com/OrmiFinal/gluv-FE)
 - [Project Readme](https://github.com/OrmiFinal/gluv/blob/development/README.md)

## Page 설명

### [1차 API 및 URL 명세](https://github.com/OrmiFinal/gluv/wiki/1%EC%B0%A8-API-%EB%AA%85%EC%84%B8)
기획을 하면서 작성한 URL과 API 설계입니다.  
각 기능에 대한 Endpoint, 예상되는 요청 Data와 반환 Data를 정의하였습니다.  
기능 구현 작업은 해당 설계를 최대한 반영하며 진행되었습니다.  

### [2차 API 명세](https://github.com/OrmiFinal/gluv/wiki/2%EC%B0%A8-API-%EB%AA%85%EC%84%B8)
구현작업 도중 기획 변경사항이 많아지면서 테스트를 겸해 새로 만든 API 명세입니다.  
리팩토링을 하기 전까지 각 Endpoint 별 요청 Data와 반환 Data를 정리하기 위한 용도로 만들어졌습니다.  
이후 구현을 마무리짓고 Swagger를 적용하여 최종 API 명세를 준비하게 되었습니다.

### [3차 API 명세(Swagger)](https://github.com/OrmiFinal/gluv/wiki/3%EC%B0%A8-API-%EB%AA%85%EC%84%B8-(Swagger))
기능 별 API를 완성하고 Swagger를 적용해 만든 API 명세입니다.

### [실시간 채팅방 WebSocket API 문서](https://github.com/OrmiFinal/gluv/wiki/%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%B1%84%ED%8C%85%EB%B0%A9-WebSocket-API-%EB%AC%B8%EC%84%9C)
실시간 채팅방의 WebSocket API를 설명하기 위해 작성한 문서입니다.

### [Folder Tree](https://github.com/OrmiFinal/gluv/wiki/Folder-Tree)
Backend와 Frontend의 폴더 구조 입니다.
BE의 경우,
book 앱에는 알라딘 API에 신간 정보를 요청하기 위한 crawler.py가 있으며
chatrooms에는 django channels를 이용해 채팅방을 구현하기 위한 consumers.py가 별도로 존재합니다.
FE의 경우,
리액트를 기반으로 만들어졌으며 서비스를 구성하기 위한 페이지 외에도
재사용성을 위한 Components와 API 모듈 등이 있습니다.

### [Sequence Diagram](https://github.com/OrmiFinal/gluv/wiki/Sequence-Diagram)
서비스의 기능별 시퀀스를 표현한 도표입니다.  
링크와 함께 각 파트별 스크린샷을 찍어 기록하였습니다.

### [URL 명세](https://github.com/OrmiFinal/gluv/wiki/URL-%EB%AA%85%EC%84%B8)
URL 명세를 정리해 놓은 문서입니다.
URL과 GET, POST, PUT, DELETE 등의 메소드 및 필요 인증, 그리고 설명을 포함하고 있습니다.

### [컨벤션 정리](https://github.com/OrmiFinal/gluv/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%A0%95%EB%A6%AC)
협업을 위해 Python, HTML, CSS, JavaScript 등의 코드와  
Commit 메시지 컨벤션을 정리한 문서입니다.

### [회의록](https://github.com/OrmiFinal/gluv/wiki/%ED%9A%8C%EC%9D%98%EB%A1%9D)
원활한 협업을 위해 가능하면 매일 일정시간에 모여 회의를 진행하였습니다.  
맡은 작업 현황, 다음 계획에 관한 것을 공유하였으며,  
기획 상 명세 추가나 수정이 필요한 경우 토의하는 시간을 가졌습니다.