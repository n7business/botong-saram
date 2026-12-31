# 공식 설치 명령으로 깐 클로드 코드를 안정적으로 쓰려면 /config에서 자동 업데이트 채널을 stable로 바꾸되, 지금보다 낮은 버전으로 내려가지 않게 '현재 버전 유지'를 함께 골라야 한다.

🏛 공식 발표 · Claude Code 공식 문서

공식 설치 명령(Native Install)으로 깐 클로드 코드는 기본으로 최신(latest) 채널을 따라갑니다. /config의 자동 업데이트 채널(Auto-update channel)을 stable로 바꾸면 보통 일주일쯤 지난 버전을 받고, 큰 문제가 있는 배포는 건너뜁니다. 다만 채널만 바꾸면 지금 버전보다 낮은 버전으로 내려갈 수 있으므로, 이어서 나오는 선택지에서 현재 버전에 머무르는 쪽을 고르세요. 새로 나온 모델은 stable보다 높은 버전이 필요할 수 있으니, 바로 써야 한다면 latest로 돌아가야 합니다. Homebrew로 설치했다면 이 설정이 아니라 설치한 패키지 이름(claude-code 또는 claude-code@latest)으로 채널이 정해집니다.

- 근거 policy · 처음 2026-12-31 · 최근 확인 2026-12-31 · 재검토 2027-01-30 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-31 · https://code.claude.com/docs/en/setup
  > a native installation can move down to a version that's older than yours
