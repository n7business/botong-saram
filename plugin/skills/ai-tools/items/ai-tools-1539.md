# 맥에서 클로드 코드 백그라운드 세션이 데스크탑·문서·다운로드 폴더를 'Operation not permitted'라며 못 읽으면, 터미널 권한과 별개로 시스템 설정에서 클로드 코드 항목에 폴더 접근을 허용해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

맥에서 백그라운드 세션은 터미널과 다른 프로그램으로 실행되므로, 터미널에 폴더 권한을 주었더라도 따로 허용해야 합니다. 시스템 설정의 '개인정보 보호 및 보안'에서 '파일 및 폴더'를 열어 Claude Code 항목에 접근을 허용하세요. 항목 이름이 2.1.316 같은 버전 번호로 보일 수도 있습니다. 업데이트한 뒤 같은 오류가 다시 나오면 새 버전 이름의 항목이 생겼는지 보고 다시 허용하면 됩니다. '전체 디스크 접근 권한'으로도 해결되지만 허용 범위가 넓으므로 필요한 폴더만 먼저 허용해 보세요.

- 근거 policy · 처음 2026-12-30 · 최근 확인 2026-12-30 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-30 · https://code.claude.com/docs/en/agent-view
  > the background session host runs as its own process and requests access to protected folders separately from your terminal
