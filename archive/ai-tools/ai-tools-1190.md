---
id: ai-tools-1190
domain: ai-tools
claim: 웹 작업 자동화 도구를 고를 때 매번 똑같이 반복해야 하는 시험(배포 전 회귀·E2E 테스트)에는 플레이라이트를 쓰고, 내 로그인으로
  그때그때 다른 일을 맡길 때는 이고라이트처럼 로그인된 브라우저 안에서 일하는 AI 브라우저를 쓰는 편이 맞다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.youtube.com/watch?v=H6eWvPguMg4
  author: 샘 호트만 (@ai.sam_hottman)
  seen: '2026-12-11'
  quote: 이고라이트는 방식이 정반대예요.
  source: '샘 호트만 : AI 엔지니어의 시선 (@ai.sam_hottman)'
first_seen: '2026-12-11'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 플레이라이트
- 이고라이트
- AI브라우저
- E2E테스트
- 도구선택
---
플레이라이트는 기본적으로 새 브라우저를 띄우고 정해 둔 로케이터대로 매번 똑같이 움직인다. 그래서 배포 전에 같은 시나리오를 반복하는 테스트에 맞다. 이고라이트는 사용자가 로그인해 둔 브라우저 안에서 에이전트가 화면 구조(스냅샷)를 보고 그 자리에서 동작을 짠다. 화자의 비교에서 로그인이 필요 없는 공개 페이지는 두 도구 속도가 거의 같았고(1분 25초 대 1분 24초), 차이는 로그인이 필요한 일에서만 났다. 이 영상은 시트러 랩스의 협찬 영상이므로 비교 결과는 화자 한 사람의 측정으로 봐야 한다.
