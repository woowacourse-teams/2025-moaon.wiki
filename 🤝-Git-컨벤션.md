## 1. git branch 전략

[👉 깃 브랜치 전략 정리](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-github-flow-git-flow-%F0%9F%93%88-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5)

- git flow vs github flow vs gitlab flow
    - **git flow (선정)**
        - ⚠️ 가장 복잡
        - ✅ 가장 안전
    - **github flow**
        - ✅ 가장 간단
        - ⚠️ 가장 불안정
    - **gitlab flow**
        - ❓중간 복잡도
        - ❓중간 안정성
- 브랜치 네이밍
    - prefix태그/이슈번호/도메인
    - `feat/111/subject`

## 2. 커밋 컨벤션

- [👉 Commit Message Conventions](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)

- [👉 Commit Message Convention](https://velog.io/@archivvonjang/Git-Commit-Message-Convention)

- tag: title
- `feat: subject`

| Tag Name | Description |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| refactor | 코드 리팩토링 |
| test | 테스트 코드, 리팩토링 테스트 코드 추가 |
| docs | 문서 수정 |
| chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트 |
| rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 |
| remove | 파일을 삭제하는 작업만 수행한 경우 |
| style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |

## 3. merge 방식

- 3-way merge vs squash merge vs rebase merge
    - **3-way merge**: 기본 방식(조상, 현재, 병합 브랜치 비교)
        - ✅ 상세 추적이 용이함.
        - ⚠️ 히스토리가 더러워짐.
        - 모든 커밋이 기록에 그대로 남음.
    - **squash merge**: 작업을 하나로 요약해서 병합 (선정)
        - 커밋 수가 줄어듦.
        - ✅ 히스토리가 깔끔해짐.
        - ⚠️ 상세 추적이 어려워짐
        - 세부 작업 이력 증발
    - **rebase merge**: 기록을 깔끔하게 재정렬해서 병합
        - main 브랜치 뒤로 복사해서 재배열
        - ✅ 히스토리가 일직선이 됨.
        - ⚠️ 히스토리가 바뀌므로 협업 시 주의!

## 4. 이슈 템플릿

경로: `.github/ISSUE_TEMPLATE/ISSUE_TEMPLATE.md`

```markdown
---
name: 이슈 생성 템플릿
about: 이슈 생성 템플릿입니다.
title: "type: title" => 카테고리 나눌 예정
labels: ''
assignees: ''
---

## #️⃣ 작업 설명

> 해결하려는 문제를 자세히 설명해주세요!

## 📝 태스크 목록

> 위의 문제를 해결하기 위해 어떤 기능을 추가하고 싶은 지 설명해주세요!

- [ ] todo 1
- [ ] todo 2
- [ ] todo 3
- [ ] todo 4

## 비고

> 기타 참고할만한 사항들을 작성해주세요!
```

## 5. PR 템플릿

경로: `.github/PULL_REQUEST_TEMPLATE.md`

```markdown
작성자: @github_nickname

#{이슈 번호 기입}

## 체크 리스트

- [ ] Target Branch를 올바르게 설정했나요?
- [ ] Reviewers/Assignees/Labels을 알맞게 설정했나요?

## 작업 내역

- 작업한 내용을 간략하게 작성해주세요.

## 비고

- 참고 사항을 적어주세요. 코드 리뷰하는 사람이 참고해야 하는 내용을 자유로운 형식으로 적을 수 있습니다.
```

### PR labeling

- FE / BE 구분
- 도메인별 구분