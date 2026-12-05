---
id: ai-tools-1033
domain: ai-tools
claim: 유튜브 API로 영상을 올릴 때 'AI 사용' 표시를 켜서 보냈더라도 그대로 믿지 말아야 한다. 업로드 직후 같은 값을 한 번 더 바꾸게(videos.update)
  하고, 켜졌는지는 유튜브 스튜디오 화면에서 확인해야 한다.
status: candidate
evidence: anecdote
confidence: 0.55
sources:
- url: https://www.gpters.org/media/post/자동-업로드-다음에-막힌-곳-52편-올리고-65-되돌린-기록-mxab354b
  author: lyh7745
  seen: '2026-12-06'
  quote: API 응답에는 이 값이 나오지 않아서, 확인은 스튜디오 화면으로 합니다.
  source: 지피터스 GPTers
first_seen: '2026-12-06'
last_confirmed: '2026-12-06'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 유튜브
- AI표시
- API
- 업로드자동화
---
화자는 업로드할 때 'AI 사용' 값을 켜서 보냈지만 스튜디오에는 꺼진 채로 나왔다. 업로드 직후 videos.update로 같은 값을 한 번 더 바꾸게 하자 그제야 스튜디오에 '예'로 보였다. API 응답에는 이 값이 나오지 않으므로 자동화 로그만 봐서는 확인할 수 없다. 업로드할 때마다 스튜디오 화면에서 AI 표시가 켜졌는지 직접 보는 단계를 점검 목록에 넣어 둔다.
