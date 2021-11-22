## 오늘의 TMI 🙋‍♂️🙋‍♀️

민지 : 권진아 콘서트에 못갔음, 청소를 했음

수용 : 학회 시험 뒷풀이 참여

명재 : 친구랑 곱창집가서 곱창 먹음, 매운거 못먹음

원주 : 햄버거먹음, Recoil / Git branch 공부, 힙합에 관심

## 우리의 Git Branch 전략

- 기본 : Git Flow
    - `master`
    - `develop`
    - `feat/login`(epic 단위)
    - `feat/login#1`(story 단위)
- story 단위 = issue 단위
    - task는 issue의 
- commit은 기본 task 단위로 작성
- 만약 하루에 issue를 두 개 이상 처리했다면?
    - `feat/login#1#2` 이렇게 브랜치를 파서 PR

## 프로젝트 구조

- PC는 의미 없는 듯
- atomic까지는 필요 없음
- components(view) < templates(view) < pages(logic)
- 테스트 코드를 생각해서 컴포넌트를 폴더로 정리
    ```
    Login/
    ┣ index.ts
    ┗ LoginBtn/
      ┣ LoginBtn.tsx
      ┣ LoginBtn.stories.tsx
      ┣ LoginBtn.test.tsx
      ┗ style.ts
    ```

## API 명세서

- Postman => 세 명 초과는 과금....
- 일단 Notion에서 관리하고 추후에 swagger 적용

## Github 관리 전략

- Project
    - BoostTeams
        - memo로 epic 생성
    - BoostTeams - [Epic 명]
        - Epic 단위로 issue 관리
- MileStone
    - Sprint 단위

## 데모 시나리오

### Login - 명재, 원주

> 1. 모든 유저는 로컬 로그인을 할 수 있다.
> 1. 모든 유저는 깃허브 로그인을 할 수 있다.
> 1. 모든 유저는 회원가입을 할 수 있다.
> 1. 모든 유저는 상단 바에서 프로필 아이콘을 눌러 로그아웃을 할 수 있다.
> 1. 모든 유저는 로그인을 유지할 수 있다.
> 1. 유저는 자신의 이름을 변경할 수 있다.

### 일정 - 민지, 수용

> 1. 모든 멤버는 공유 달력의 일정을 확인할 수 있다. (주/월)
> 1. 모든 멤버는 공유 달력에 일정을 추가할 수 있다.
>     - 제목 / 시작일시 / 종료일시 / 반복 여부 / 내용 / 색)
> 1. 모든 멤버는 공유 달력에 일정을 수정할 수 있다.
> 1. 모든 멤버는 공유 달력에 일정을 삭제할 수 있다.
> 1. 일정에는 일정을 추가한 사람. 수정한 사람의 이름이 표시된다.
> 1. 모든 멤버는 다가오는 일정 알림을 모달창으로 확인할 수 있다.

<br />
<br />

<div align="end">

_최종 수정 2021-11-01 12:03_

</div>