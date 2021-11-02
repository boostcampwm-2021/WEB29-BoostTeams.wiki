## 오늘의 TMI

민지 : 유럽 여행 갔다 오니까 코로나가 터져있었음

원주 : 홈트

수용 : 혼자 여행가는 걸 좋아해서 아프리카에 다녀와봄

명재 : 오스트리아 가고 싶음

- - -

## 오늘의 안건

### 브랜치 이름

- feat/login#7

### 프리티어, eslint 설정

- useTab

### 색깔 상수

- utils/constants.ts

```typescript=
enum MyStatus { 
    sleep = '수면중'; 
    study = '공부하는중'; 
    play = '노는중'; 
    work = '일하는중'; 
};
```

### 전역으로 관리할 상태

- 유저 정보(이름, 이메일, 상태, 직급 등)
- 팀 목록 : 그때그때 DB에서 가져오기
- 팀원 목록 : "

### className x

- styled-components 쓸거임

### Styled-Components naming

```jsx=
<Container>
    <NavWrapper>
        <Nav />
    </NavWrapper>
    <TabContainer>
        <IconWrapper>
            <아이콘이름/>
        </IconWrapper>
        <IconWrapper>
            <아이콘이름/>
        </IconWrapper>
    </TabContainer>
</Container>
```
- 1개 감싸면 Wrapper
- 2개 이상이면 Container
```jsx=
<Layout>
    {content}
</Layout>
```

### css 단위

- px -> rem
- px = 1픽셀
- em rem = 글자 1개 크기
- border, box-shadow: px
- 나머지: %, vw, vh, rem

### pr 시간 너무 이르지 않나요

9시 -> 10시로 (그래도 모자라면 11시까지)

### fetch vs axios

fetch 사용
