# 스프린트

## TMI
- 민지: 커피를 못마심
- 명재: 파마가 풀리고 있음..
- 원주: 카페인 끊는중
- 수용: 아메리카노만 마심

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
- [ ] 로그인 로직 수정 (refresh token, access token) 👍👍
- [ ] 커스텀 스크롤
- [ ] 포스트잇 목록
- [ ] 놀이터

### 성능 개선
- [ ] 번들 최적화(bundle analyzer) 👍
- [ ] 빌드 최적화, 필요 없는 라이브러리 정리 👍
- [x] 코드 난독화
- socket 성능 개선 (BE)
    - [ ] 쓰로틀링
    - [ ] 무한 스크롤
    - [x] artillery로 부하 테스트 👍👍
- lighthouse 진단, 최적화 👍👍 (FE)
    - [ ] react lazy로 코드 스플리팅 해보기
    - [ ] 최대한 100 만들기
    - [x] SEO?
    - [x] 지금 콘솔에 뜨고 있는 에러 잡기(Best Practice)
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
- [ ] api 명세서 위키에


## 질문

## 역할분담
- 원주, 명재: 쓰로틀링
- 민지, 수용: [필수] 채우기, (시간되면) jest

## FE 남은거

- [ ] Navbar 현재 위치 표시
- [ ] 각 팀 페이지에서 Lighthouse 돌리기 (Accessibility 다름)
- [ ] 팀 첫 페이지 팀 보드로
- [ ] 탈퇴 API
- [ ] 알림 빼기
- [ ] 새 일정 버튼 수정
- [ ] 기타 UI 수정