# 스프린트

## TMI
- 민지: 피곤했지만 이력서 작성
- 명재: 트레이의 간식을 먹기 시작
- 원주: 이력서 작성
- 수용: 공모전 떨어지고 현타옴

## 했으면 좋겠는 것 || 해야하는 것

### 필수 
- [ ] 최대한 any 제거
- [ ] 타입 폴더 완전 분리 (+백엔드도..!!!)
- [ ] 매직넘버, 메시지 정리
- [x] 소켓 로직 분리(BE), 에러처리 👍👍
- [△] 미들웨어 보완 👍
- [ ] 소켓 로직, 이벤트 분리(FE)

### 기능 개발 
- [△] 회원 탈퇴
- [ ] 드롭다운 밖 눌렀을 때 꺼지는 기능
- [x] 확인 모달 만들기
- [x] 로그인 로직 수정 (refresh token, access token) 👍👍
- [ ] 커스텀 스크롤
- [ ] 포스트잇 목록
- [ ] 놀이터

### 성능 개선
- [ ] 번들 최적화(bundle analyzer) 👍
- [ ] 빌드 최적화, 필요 없는 라이브러리 정리 👍
- [ ] 코드 난독화
- socket 성능 개선 (BE)
    - [ ] 쓰로틀링
    - [ ] 무한 스크롤
    - [ ] artillery로 부하 테스트 👍👍
    - [ ] 소켓 메시지 최적화(필요한 데이터만) + API도
- lighthouse 진단, 최적화 👍👍 (FE)
    - [ ] react lazy로 코드 스플리팅 해보기
    - [ ] 최대한 100 만들기
    - [ ] SEO?
    - [ ] 지금 콘솔에 뜨고 있는 에러 잡기(Best Practice)
        - `Error while trying to use the following icon from the Manifest: https://www.boostteams.kro.kr/logo192.png (Download error or resource isn't a valid image)`
            - manifest.json에서 logo192.png 삭제

### 테스트 
- [x] common에 UI 테스트 코드(storybook)
- [ ] BE 테스트 (mocha/Jest) 👍
    - account
        - sign in
        - sign up
        - sign out
    * codecov라는 것도 있대요

### 기타
- [ ] frontend/src/apis 함수들 custom hook으로 리팩토링... ㅠㅠ
- [ ] navbar, header 한번만 렌더링되게..
- [△] 곳곳 UI 수정
    - 그림자 아직 안함
- [ ] redis 스키마 작성

## 질문
- 로그아웃을 했다가 다시 로그인을 하면 전 팀 목록이 유지되는데 트리거를 써야하겠죠..?
- 그러면 그냥 refresh token으로 user authentication, authorization을 하면되는 거 아닌가??
- 리펙토링을 하면서 파라미터 타입이 여러 개 생겼는데, 마땅히 좋은 변수명이 생각이 안납니다. 좋은 방법 추천받습니다

## 역할분담
- 백엔드: 민지, 원주, 수용
- 프론트: 명재