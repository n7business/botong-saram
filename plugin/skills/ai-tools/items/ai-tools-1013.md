# 파일을 고칠 때마다 서식을 맞추는 일처럼 클로드 코드가 매번 빠짐없이 해야 하는 작업은, 지시문에 적는 데 그치지 말고 훅(hooks)으로 등록해 두어야 자동으로 실행된다.

🏛 공식 발표 · Claude Code 공식 문서

CLAUDE.md에 적은 규칙은 AI가 읽고 따르는 지시라서 빠뜨릴 수 있습니다. 훅을 쓰면 클로드 코드가 어떤 동작을 하기 전이나 한 뒤에 정해 둔 명령이 자동으로 실행됩니다. 공식 문서는 파일을 고칠 때마다 서식을 자동으로 맞추거나, 커밋하기 전에 코드 검사(lint)를 돌리는 것을 예로 듭니다. 매번 반드시 지켜야 하는 절차부터 훅으로 옮기면 됩니다.

- 근거 policy · 처음 2026-12-06 · 최근 확인 2026-12-06 · 재검토 2027-01-05 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-06 · https://code.claude.com/docs/en/overview
  > Hooks let you run shell commands before or after Claude Code actions, like auto-formatting after every file edit
