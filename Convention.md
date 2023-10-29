# 🚨 Git Flow
1. **Issue** 를 생성한다.
2. main 브랜치로부터 **Branch** 를 생성한다.
3. 해당 Branch에서 개발을 진행한다.
4. `Add - Commit - Push - Pull Request` 의 과정을 거친다.
5. Pull Request가 작성되면 다른 팀원들이 **Code Review** 를 한다.
6. Code Review가 완료되면 main Branch로 **Merge** 한다.

***

## ✅ Issue
`[타입] 제목(기능 요약)`

생성한 Branch를 Development 항목에 지정한다.

**타입**
- **DEV** : 기능 개발
- **FIX** : 버그 수정

**예시**
```
[DEV] ... 기능 구현
[FIX] ... 버그 수정
```

## ✅ Branch
브랜치 생성 : `git branch 이름(타입/이슈번호-설명)`

브랜치 이동 : `git checkout 이름`

Issue 생성 후 표시되는 **Issue Number** 를 참조하여 Branch Name를 작성한다.

**타입**
- **dev** : 기능을 개발하는 브랜치
- **fix** : 버그를 수정하는 브랜치

**예시**
```
dev/1-login
fix/2-login-error
```

## ✅ Commit
`git commit -m "[타입] 커밋 메세지"`

커밋 메세지는 **한글**로 작성한다.

**타입**
- **FEAT** : 새로운 기능 추가
- **FIX** : 기능에 대한 버그 수정
- **DOCS** : 문서(주석) 수정
- **REFACTOR** : 기능의 변화가 아닌 코드 리팩터링

**예시**
```
[FEAT] 회원가입 구현
[DOCS] README.md 작성
[REFACTOR] 불필요한 코드 삭제
```

## ✅ Pull Request
해당하는 Issue를 Development 항목에 지정한다.
- 구현한 기능에 대한 설명을 작성한다.
- Pull Request 요청을 보낸다.
- 다른 팀원들이 PR 내용을 확인하고 문제 없을 시 merge한다.
