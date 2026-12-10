# 클로드 코드에 '커밋하면 항상 푸시해'처럼 매번 허락하는 말을 기억시키면 2.1.345부터는 묻지 않고 그대로 실행하므로, 푸시·삭제·발송처럼 되돌리기 어려운 동작은 기억시키지 말아야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.345부터 자동 메모리에 저장된 허락은 다시 묻지 않고 실행된다. 예를 들어 '커밋 후 항상 푸시'를 기억시키면 이후 세션에서도 확인 없이 푸시한다. 외부에 효력이 생기거나 되돌리기 어려운 동작은 기억된 허락 대신 매번 확인받는 쪽이 안전하다. 이미 그런 허락을 기억시켰다면 메모리에서 찾아 지워야 한다. 같은 버전에서 자동 메모리를 꺼도 열려 있던 대화에서는 계속 메모리를 저장하던 문제도 고쳐졌다.

- 근거 policy · 처음 2026-12-11 · 최근 확인 2026-12-11 · 재검토 2027-01-10 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-11 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Claude can again act on a go-ahead that you asked it to remember, such as "always push after you commit"
