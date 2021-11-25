## 오늘의 TMI

민지: 윈11 멈춰

명재: 넷플릭스 버닝 볼 예정

수용: 만성 비염

원주: http 교재 구매

## 안건

### 생각해보니까 만약 사용자가 팀을 나가면 지난 채팅에서 이름을 가져오는데 문제가 생길 것 같습니다.. 채팅 메시지에 유저 이름도 저장해야 할지 고민입니다.

- 알 수 없음 처리
- id: 0 또는 다른 수를 임의로 관리자 계정으로 설정, 관리자가 보낸 메시지 => 공지 형식으로 스타일링

### 채팅 1명이 있을 때 나가면 채팅방을 지워야겠죠..?
- 네!!

### selector를 이용해서 하다보니 계속해서 suspense 창이 뜨는데, 이걸 막는 방법이 있긴 하더라구요. 막는게 좋을까요? (물론 막는건 5주차에..^^.. ) 화면이 뭔가 부자연스러운 것 같습니다..!
- 화이팅
- 어렵네요
- [로딩지연](https://stackoverflow.com/questions/57404653/react-suspense-prevent-flashing-of-fallback-spinner)
- 최소 loading 시간 / skeleton ui
- 투명 suspense?
    - atom 만들고 useEffect로 가져오는 거랑 똑같은 거 같아요!

### cascade on delete.. 엔티티에 이미 되어있는데 왜 삭제가 안될까요
- 추가적인 cascade 옵션 찾아보기
- 해결!

### 노션 페이지 마무리 및 발표 주제..&기술공유..
- 팀원 소개
    - 안..예뻐요.....
- 발표 주제
    - 좌충우돌 실시간 서비스 개발 후기
    - recoil에 어떤값을 저장해야할까
- 기술 공유
    - react-konva
    - RESTful status code

## 오늘 할 일
- 수용
    - RESTful status code 갈아엎기 (채팅 빼고)
[github api](https://docs.github.com/en/rest/reference)

- 채팅 우선순위
    1. 메시지 redis 연결
    2. 최근 메시지 띄우기
    3. 채팅방 목록 최근순 정렬
    4. 무한스크롤..
    5. ~~채팅방 입장, 나가기 메시지 띄우기~~
    6. ~~유저온라인표시~~

- 팀 보드
    - 동시 이동 막기
    - 동시 수정?

## 미래에 할 일
- nav바 팀 목록 
- 팀 선택 page에서 팀 목록이 초대 목록을 가림
- canvas stage, layer 컴포넌트 높이 조정 (스크롤 생김)
- 이미 member인 유저는 초대 불가능하게 하기 

### DB 업데이트

- postit, message, reaction 테이블 삭제
- team_user 테이블 `user_id` `team_id` NotNull

### 수요일까지
- 팀 노션 완성

### 목요일까지
- 서비스 구성도 준비
- 기술공유 발표 준비
