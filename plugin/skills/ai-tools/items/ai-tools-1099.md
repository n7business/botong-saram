# 2.1.339부터 클로드 코드는 리모트 컨트롤을 기본으로 켜기 전에 터미널에서 먼저 묻고, 설정에 'disableRemoteControl: true'가 남아 있으면 꺼진 상태로 유지되므로 휴대폰으로 이어 붙이려면 이 줄을 지워야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

2.1.339부터 리모트 컨트롤은 기본으로 켜기 전에 터미널에서 사용자에게 먼저 묻습니다. 'disableRemoteControl' 설정을 읽는 방식도 바뀌었습니다. 이제 꺼진 리모트 컨트롤을 다시 쓰려면 설정 파일에서 'disableRemoteControl: true' 줄을 지워야 합니다. 2.1.340부터는 컴퓨터가 다른 계정으로 로그인하면 리모트 컨트롤도 멈춥니다. 휴대폰에서 세션이 보이지 않으면 설정 파일과 로그인 계정부터 확인하세요.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- anthropics · 2026-12-09 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > to get Remote Control back where it's now off, remove `disableRemoteControl: true` from your settings files
