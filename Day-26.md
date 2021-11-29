# 6주차 최종 계획 회의

## 주말 근황
- 민지: 작업, '지옥' 시청
- 명재: 카페가서 작업함
- 원주: 카페가서 db 작업. 할아버지 생신 파티
- 수용: 친구누나 결혼식 갔다가 공모전 발표함

## 했으면 좋겠는 것 || 해야하는 것

### 필수 
- [ ] 최대한 any 제거
- [ ] 타입 폴더 완전 분리
- [ ] 매직넘버, 메시지 정리
- [ ] 소켓 로직 분리, 에러처리 👍👍
- [ ] 미들웨어 보완 👍

### 기능 개발 
- [ ] 회원 탈퇴
- [ ] 드롭다운 밖 눌렀을 때 꺼지는 기능
- [ ] 확인 모달 만들기
- [ ] 로그인 로직 수정 (refresh token, access token) 👍👍
- [ ] 커스텀 스크롤
- [ ] 포스트잇 목록

### 성능 개선
- [ ] 번들 최적화(bundle analyzer) 👍
- [ ] 빌드 최적화, 필요 없는 라이브러리 정리 👍
- [ ] 코드 난독화
- [ ] 곳곳 UI 수정

- socket 성능 개선 (BE)
    - [ ] artillery로 부하 테스트 👍👍
- lighthouse 진단, 최적화 👍👍 (FE)
    - [ ] react lazy로 코드 스플리팅 해보기
    - [ ] 최대한 100 만들기
    - [ ] 지금 콘솔에 뜨고 있는 에러 두 개 잡기(Best Practice)
        - `Error while trying to use the following icon from the Manifest: https://www.boostteams.kro.kr/logo192.png (Download error or resource isn't a valid image)`
            - manifest.json에서 logo192.png 삭제

### 테스트 
- [ ] common에 UI 테스트 코드(storybook)
- [ ] BE 테스트 (Jest) 👍

### 기타
- [ ] frontend/src/apis 함수들 custom hook으로 리팩토링... ㅠㅠ
- [ ] navbar, header 한번만 렌더링되게..

## 오늘 계획
- 민지, 원주
    - 소켓 로직 분리, 에러처리
    - BE any 제거
    - 회원 탈퇴 기능 구현 (BE)
- 명재
    - 곳곳 UI 수정
    - common UI 테스트 코드
    - 확인 모달
    - 그림자 통일
    - 회원 탈퇴 버튼
        - api 따로 안붙이고 버튼만 만들어 놓을게요
- 수용
    - 로그인 로직 수정 (refresh token, access token)
    - 미들웨어 보완