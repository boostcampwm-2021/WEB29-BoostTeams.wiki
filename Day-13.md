## 오늘의 TMI
수용: 이클립스를 10개 넘게 보유중
민지: 대용량 요구르트에 중독
명재: 규카츠에 빠짐 후라토 식당에 매달 2만원씩 충성 맹세
원주: 잔여백신 맞고 부작용에 시달림


## 궁금한점
### 팀 관리

- 초대 목록을 어떻게 관리할지 고민입니다. 일단은 Team-User Table에 초대 데이터도 관리하기로 결정했습니다. (현재는 recoil에서 Dummy 데이터 사용중)
- 팀이 삭제되면, 다른 데이터 (Team-User, Schedule, Chat rooms, postit)도 같이 삭제되면(cascade) 좋을 것 같은데 어떻게 생각하시나요?

### 팀 일정

이벤트마다 any 붙이니까 경고가 거슬리는데 구글링해서 타입 붙여보니까 에러가 나네요.. 해결법 아시는 분.

- `e.currentTarget`?

### BE Response

원래 status code 말고 다른 것을 꼭 보내야 하나요? 보내면 보통 어떤 것을 보내나요??
- BE에서 넘겨줄 데이터 없으면 sendStatus 사용 `res.sendStatus(400);`
- catch에서도 err이 아니라 `res.send()`
- send(), json()을 구분하자
    - json 데이터를 보낼 때 한정 `json()`이 연산 횟수가 한 번 적음
- 리팩토링은 5주로

### PATCH vs PUT

- 성능 때문에 구분을 하는 건가요?
- typeORM `repository.update()`
    ![](https://i.imgur.com/8KrzjGy.png)

### 팀 초대 에러처리

- 초대 보낼 때, 백이요!

### 라우팅

team/:team_id/       calendar

1. FE에서 Routing, 달력 template render 후 서버 요청 (useEffect?)
2. 받아온 달력 데이터를 render

### 앞으로의 일정

민지, 수용: 소켓 팀별로 붙이기 + (내부관리 api)