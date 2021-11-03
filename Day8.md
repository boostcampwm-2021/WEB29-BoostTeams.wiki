## 오늘의 TMI

원주 : 우리집 차가 방전됨

민지 : 노엘 갤러거의 사인이 있음

수용 : 산책시간에 마포대교를 뛰고 있음

명재 : 지난 주말에 태블릿 거치대 구매

- - -

## 오늘의 안건

### routing

- 만약, 채팅 페이지일 경우 `/chat` ? `/:teamId/chat` ? exact
- `/team/:teamId/chat`
- `/team`
- 라우팅마다 로그인 확인, 그 팀에 소속되어 있는 지 확인
- 로그인 `/`
- 팀 선택 `/team`
- 팀 관리 `/team/:teamId/admin`
- 채팅방 `/team/:teamId/chat`
    - 채팅방의 채팅방은?
- 팀 보드 `/team/:teamId` `/team/:teamId/board`
- 팀 일정 `/team/:teamId/calendar`
    - 일정의 주/월은?
    - 왼쪽 오른쪽 이동 말고도 새로운 달력 모달로 한번에 이동 가능하게
        - 일단 보류

### single quote

- jsx ''
1. 오늘 conflict 해결된 후
2. 제(명재)가 일괄적으로 적용해서 PR을 새로 하나 올릴게요
3. 그러면 이거 머지 후 git pull 받고 오늘 작업 시작하시면 될 것 같아요!

### 궁금한점
![](https://i.imgur.com/2fI4KGU.png)
- [주간 달력] 왜 튀어나와있는지 모르겠습니다.. 이거때문에 시간 간격이랑 div랑 간격이 다른데 왜이럴까요..
    - flex-wrap
- [월간 달력] 일정을 넣을 때 day elem 안에 넣어야할지, 독립적으로 위에 띄워야할지 고민입니다.
    - 안에 넣게 되면 로직이 너무 깊어지고, 독립적으로 놓으면 자리를 찾기가 어려워집니다.

### conflict.......

```
    frontend/.eslintrc

    frontend/src/App.tsx
    frontend/src/utils/contants.ts
    frontend/src/index.css
```

```
    Github Desktop
```

### Git Branch 전략, 이대로 괜찮은가

- 괜찮다.

### 오늘 할 일

**Conflict부터 수정하고 작업해주세요!!!**

수용 민지 - 주간 달력 수정, 토글버튼 적용, (되면 일정 추가 도전)

명재 원주 - FE BE 로그인 연동