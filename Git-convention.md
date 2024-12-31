## 커밋 메시지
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
- subject 규칙
	- 무조건 영문
	- 너무 길게 하지 않기(50자 내외)
	- 상대방이 잘 이해할 수 있는 메시지로 작성

## repo 관리
### 1. Fork를 해서 각자 관리할 것
- `[type]/[subject]`
- type
	- feature
	- bugfix
	- hotfix
- subject
	- 영문 20자 내외
### 2. Upstream repo 브랜치 전략
- Upstream에서는 GitHub-flow 전략을 채택