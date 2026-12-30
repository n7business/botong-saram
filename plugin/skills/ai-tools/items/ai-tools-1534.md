# 클로드 코드 에이전트 뷰에서 세션을 지우면 클로드가 만든 워크트리와 커밋하지 않은 수정까지 함께 지워지므로, 남길 내용은 먼저 커밋해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

에이전트 뷰에서 Ctrl+X를 두 번 누르면 세션이 목록에서 사라지고, 클로드가 그 세션용으로 만든 작업 폴더(워크트리)도 커밋하지 않은 수정과 함께 지워집니다. 지우기 전에 필요한 수정은 커밋해 두세요. 터미널에서 claude rm으로 지우면 커밋하지 않은 수정이 있는 워크트리는 남겨 두므로 더 안전합니다. 대화 기록은 컴퓨터에 남아 claude --resume으로 다시 열 수 있지만, 지워진 파일 수정까지 돌아오는 것은 아닙니다. 내가 직접 만든 워크트리 안에서 시작한 세션이라면 그 폴더는 지워지지 않습니다.

- 근거 policy · 처음 2026-12-30 · 최근 확인 2026-12-30 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-30 · https://code.claude.com/docs/en/agent-view
  > Agent view removes it, including uncommitted changes, so commit what you want to keep first.
