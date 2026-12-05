# 맥에서 클로드 코드의 컴퓨터 사용(computer use) 기능으로 붙여넣기·복사·저장을 시킬 때 한글 키보드가 켜져 있으면 전체 선택만 되는 문제가 있었으므로, 2.1.337 이상으로 업데이트한 뒤 써야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

클로드 코드의 컴퓨터 사용 기능은 화면을 대신 눌러 주고 글자를 쳐 준다. 그런데 맥에서 한글처럼 영어가 아닌 키보드가 켜져 있으면 붙여넣기·복사·저장 단축키가 '전체 선택'으로 잘못 들어가는 문제가 있었다. 이 문제는 2.1.337 버전에서 고쳐졌다. 'claude --version'으로 버전을 확인하고, 낮으면 업데이트한 뒤에 컴퓨터 사용 자동화를 돌려야 한다. 업데이트가 어렵다면 작업하는 동안 입력 소스를 영문으로 바꿔 두면 된다.

- 근거 policy · 처음 2026-12-06 · 최근 확인 2026-12-06 · 재검토 2027-01-05 · 검증 공식 출처

## 출처
- anthropics · 2026-12-06 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Fixed computer use on a Mac selecting all the text instead of pasting, copying or saving when a Korean, Russian or similar keyboard is on
