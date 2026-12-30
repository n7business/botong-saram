# 맥북 덮개를 닫아 둔 밤사이 클로드 코드 사용량이 줄어든 적이 있다면 v2.1.349 이상으로 업데이트해야 한다.

🏛 공식 발표 · Claude Code 릴리스 노트 (CHANGELOG)

이전 버전에서는 덮개를 닫은 맥북이 잠깐씩 깨어날 때마다 같은 긴 요청을 다시 보내, 밤사이 사용량을 쓰고 작업도 실패하는 문제가 있었습니다. 이 문제는 v2.1.349에서 고쳐졌습니다. 터미널에서 claude --version으로 버전을 확인하고, 낮으면 업데이트하세요. 밤새 돌려야 하는 일이라면 덮개를 닫은 노트북에 맡기지 말고 클라우드 세션이나 클라우드 예약 작업으로 옮기는 편이 낫습니다.

- 근거 policy · 처음 2026-12-30 · 최근 확인 2026-12-30 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-30 · https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  > Fixed a MacBook with its lid closed sending the same long request again at each short wake, which used up usage overnight
