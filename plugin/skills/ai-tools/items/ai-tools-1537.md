# 클로드 코드로 고객 자료를 다루면서 화면을 남과 함께 보거나 공유한다면, 데스크톱 알림에 답변 앞부분이 뜨지 않도록 /config에서 알림 미리보기를 꺼야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

v2.1.353부터 대부분의 claude.ai 계정에서 데스크톱 알림에 세션 이름과 클로드 답변의 첫 부분이 함께 표시됩니다. 화면 공유 중이거나 손님이 모니터를 볼 수 있는 자리라면 고객 이름이나 업무 내용이 알림으로 드러날 수 있습니다. /config를 열어 'Show previews in local notifications'를 끄면 미리보기가 숨겨집니다. 세션 이름에도 고객 이름을 넣지 않는 것이 안전합니다.

- 근거 policy · 처음 2026-12-30 · 최근 확인 2026-12-30 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-30 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > to hide them, turn off "Show previews in local notifications" in `/config`
