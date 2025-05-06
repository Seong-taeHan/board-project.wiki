## 작업 순서
- 깃 이슈에서 작업 확인
- branch 생성
- push
- 이슈 문서 작성
- main merge
- pull

## 명명 규칙

### type 종류
- feature: 기능 추가
- bug: 버그 수정
- refactor: 리팩토링
- chore: 잡무/환경 설정
- test: 테스트 코드 작성
- doc: 문서 작업

### branch 명
- `<type>`/<이슈번호>-<작업 설명>
  - ex) feature/1-add-README
  - ex) bug/5-fix-null-error
  - ex) refactor/12-user-service

### commit 메세지
- `<type>`: <설명> (#이슈번호)
  - ex) feat: 로그인 기능 구현 (#3)