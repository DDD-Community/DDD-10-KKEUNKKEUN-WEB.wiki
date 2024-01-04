### Commit 컨벤션

<br />

### 기능 구현 Commit

```
[commit type]: [commit message]

# example
feat: 로그인 구현
```

<br>
<br>

타입 | 설명
-- | --
feat | 새 기능 구현
fix | 버그 수정
docs | 문서/주석 관련 작업
refactor | 리팩토링
test | 테스트 관련 작업
style | 디자인 관련 작업
chore | 기타 작업

<br />
<hr />
<br />

### QA 이슈 Commit

- QA prefix 추가 

- 해당 이슈 기능 명시

ex)

```
- 기능 개발 브랜치
feat/fetch_userInfo

- QA이슈 브랜치
QA/fetch_userInfo_01_내정보_API_호출에러

- 해당 브랜치 커밋 메세지
QA: fetch_userInfo_01 api로직 변경
QA: fetch_userInfo_01 NextAuth설정 수정
QA: fetch_userInfo_01 ...
```