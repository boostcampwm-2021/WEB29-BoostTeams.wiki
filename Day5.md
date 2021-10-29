# :people_holding_hands: 디테일 개선 의견 공유
## Nav bar에서 팀 생성 가능
- 팀 생성 Modal 띄우고, 생성하면 새로운 팀으로 전
## 어드민 유저가 팀 탈퇴하면, 팀 삭제? 다음 어드민 지정?
- 어드민은 팀 삭제, 팀 탈퇴 둘 다 가능
- 어드민인 혼자일 경우, 팀 탈퇴 불가능 popup
- 일반 유저는 팀 탈퇴만 가능
## 모든 page redirect에 loading 화면 출력

## 유저 직위 별로, 팀 edit 메뉴를 달리 하자
### 모든 유저 가능 
- 팀 나가기
- 멤버 추가
### 어드민 유저만 가능
- 팀 관리 : 해당 팀의 '팀 관리 page'로 redirect
- 팀 편집 : '팀 편집' modal 등장
- 팀 삭제 : '팀 삭제 확인' popup 등장

# 기능 문제점
## local login 지원 여부
현 상황
1. signup page(modal) 없음
2. local login의 email 인증 구현이 어려움
해결책
1. local login 기능 삭제 / 소셜 로그인 (google, github)만 지원
2. local login 구현, but email 인증은 제거

## Thumbnail 지원 여부
현 상황
1. Thumbnail 수정에 대한 기능이 고려되지 않음
해결책

