# Claude Code v2.1.318부터는 IDE 터미널에서 실행해도 IDE 확장이 자동으로 설치·업데이트되지 않으므로, 외부 터미널의 /ide나 편집기의 확장 화면에서 직접 설치·업데이트한다.

⚠️ 다시 확인 필요 · Claude Code 릴리스 노트 (CHANGELOG)

예전처럼 VS Code 같은 IDE의 터미널에서 claude를 실행해도 v2.1.318부터는 IDE 확장이 설치되거나 업데이트되지 않는다. 확장이 없거나 오래됐다면 IDE 바깥 터미널에서 /ide를 실행하거나 편집기의 확장 화면을 이용한다. 터미널의 Claude Code를 업데이트해도 확장까지 함께 업데이트된다고 여기지 말고 따로 확인한다.

- 근거 policy · 처음 2026-11-06 · 최근 확인 2026-11-06 · 재검토 2026-12-06 · 검증 공식 출처

## 출처
- ashwin-ant · 2026-11-06 · https://github.com/anthropics/claude-code/releases/tag/v2.1.318
  > Changed Claude Code to no longer install or update the IDE extension when started in an IDE terminal
