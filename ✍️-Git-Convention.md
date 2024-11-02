## Git 브랜치 전략
- GitHub Flow를 사용해요.
- main 브랜치는 배포를 위한 브랜치에요.
- dev-be, dev-fe는 백엔드, 프론트엔드를 위한 브랜치에요.
- feature/#issue는 이슈 번호에 해당하는 구현을 위한 브랜치에요.


```mermaid
gitGraph
    commit
    branch dev-be
    branch dev-fe
    checkout dev-be
    branch "feature/#1"
    commit
    commit
    checkout dev-be
    merge "feature/#1"
    checkout main
    checkout dev-fe
    branch "feature/#2"
    commit
    commit
    checkout dev-fe
    merge "feature/#2"
    checkout main
    merge dev-be
    merge dev-fe
```

## Issue Labels

| Label| 설명  |
|:---------:|:---------:|
|🥰 accessibility|웹 접근성|
|📪API|서버 API|
|💻 cross browsing|브라우저 호환성|
|:earth_asia: deploy|배포 설정|
|✨feature|기능 개발|
|🎨 html&css|마크업 & 스타일링|
|:lady_beetle: bugfix|버그|
|🙋‍♂️ question|정보 요청|
|🔨 refactor|리팩토링|
|⚙setting|개발 환경 설정|
|:white_check_mark: test|테스트 관련|


## Commit 단위

- 하나의 기능에 대해서 구현과 테스트를 묶어서 commit해요.