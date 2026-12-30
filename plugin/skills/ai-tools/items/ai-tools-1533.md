# 클로드 코드에서 오퍼스 5.5나 소넷 5.5에 작업 강도(effort)를 저장해 두고 썼다면, 5.6으로 바뀐 뒤에는 그 값이 이어지지 않고 중간(medium)에서 시작하므로 /effort로 다시 정해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

v2.1.354부터 대부분의 요금제에서 기본 오퍼스와 소넷이 5.6으로 바뀌었고, 계정에 저장한 5.5 선택도 5.6으로 옮겨집니다. 엔터프라이즈는 관리자가 허용해야 바뀝니다. 이때 5.5에 저장해 둔 작업 강도와 자동 압축 기준은 따라오지 않고, 강도는 중간에서 시작합니다. 결과가 전과 달라졌다면 /effort로 강도를, /autocompact로 압축 기준을 다시 정하세요. 이전 모델로 돌아가려면 /model claude-opus-5-5를 입력하면 됩니다.

- 근거 policy · 처음 2026-12-30 · 최근 확인 2026-12-30 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-30 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Changed effort to start at medium on Opus 5.6 and Sonnet 5.6
