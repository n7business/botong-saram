# 텔레그램·디스코드·아이메시지로 들어오는 알림이나 요청을 클로드 코드 세션이 바로 받아 처리하게 하려면 채널(Channels) 기능으로 연결하면 된다.

🏛 공식 발표 · Claude Code 공식 문서

클로드 코드의 채널(Channels) 기능은 텔레그램·디스코드·아이메시지나 직접 만든 웹훅에서 생긴 이벤트를 실행 중인 세션으로 보내 줍니다. 메신저로 들어온 요청을 사람이 컴퓨터 앞에서 옮겨 적지 않아도 세션이 받아서 작업할 수 있습니다. 내 컴퓨터에서 도는 세션에 바깥 메시지가 들어오는 구조이므로, 누가 메시지를 보낼 수 있는지 허용 범위를 좁게 정해 두는 것이 좋습니다.

- 근거 policy · 처음 2026-12-09 · 최근 확인 2026-12-09 · 재검토 2027-01-08 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-09 · https://code.claude.com/docs/en/overview
  > Push events from Telegram, Discord, iMessage, or my own webhooks into a session
