## Commit
- 기본 틀
```
[type]: [subject]
```
- `type` 종류
	- feat : 새로운 기능 추가
	- fix : 버그 수정
	- docs : 문서 수정
	- style : 코드 포맷팅, 세미콜론 누락
	- refactor : 코드 리팩토링
	- test : 테스트 코드
	- chore : 빌드 업무 수정, 패키지 매니저 수정
	- update : 문서 추가 및 업데이트
        - remove : 삭제만 진행한 경우
- subject 규칙
	- 무조건 영문으로 작성합니다.
	- 50자 내외로 작성합니다.
	- 상대방이 잘 이해할 수 있는 메시지로 작성

## Branch
- Git Brnach를 기반으로 한 branch 전략을 사용합니다.
        - main : master branch로, 버전 관리를 위한 branch 입니다.
        - release : 실제 발매가 되는 branch 입니다.
        - develop : 실제 개발이 진행되는 branch 입니다.
- 기본 틀
```
[type]/[name]/[subject]
```
- `type` 종류
        - `feature` : develop에서 새로운 기능을 추가할 때 생성합니다.
        - `fix` : develop에서 버그 혹은 오류가 발생했을 때 생성합니다.
        - `hotfix` : release에서 버그 혹은 오류가 발생했을 때 생성합니다.
- `name` : branch를 생성한 사람의 성을 제외한 이름만 작성합니다.
- `subject` 규칙
        - 영문 20자 내외로 작성합니다.
        - 무엇을 작업하는지를 명시해야 합니다.

## Issue
- branch를 생성하기 전, 먼저 issue를 생성해야만 합니다.
- 적절한 issue 템플릿을 선택해서 생성합니다.
- issue를 생성할 때 반드시 milestone과 Labels, 기간을 명시해야 합니다.
- issue는 하나의 기능(feature) 혹은 하나의 버그(bug)만 명시합니다.
- issue 하나는 필요하다면 sub-issue를 생성할 수 있습니다.
- sub-issue가 필요한 경우, sub-issue를 당담하게 된 사람들을 모두 Assignees에 설정해야 합니다.
- sub-issue가 있는 issue는 sub-issue가 모두 close될 때까지 close 될 수 없습니다.

## Github project에서 작업 방식
- issue의 label은 반드시 `클라이언트` label이 있어야 합니다.
- milestone 역시 해당 작업의 마일스톤을 지정해야 합니다.
    - 3월 현재 : `개발팀 1차 목표`
- 한달 동안의 목표(main issue)는 다른 sub-issue와의 구분을 위해 `Ready` 상태에 두어야 합니다.
- sub-issue들은 주차별 목표이며, 아직 진행되지 않은 sub-issue들은 `Backlog` 상태에 두어야 합니다.