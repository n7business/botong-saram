---
id: ai-tools-1420
domain: ai-tools
claim: AI 하나가 만든 코드를 다른 AI에게 검사시킬 때는 검사 요청에 '막을 것'과 '막지 않을 것'을 처음부터 적어 주어야 합니다. 그래야
  실제로 생길 수 없는 문제를 끝없이 지적하며 통과시키지 않는 일을 피할 수 있습니다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/automation/post/만들어-둔-영업-자동화를-새-채널로-옮기는-중-그대로-쓸-것과-버릴-것부터-나눴어요-mxw0jos2
  author: 광밤
  seen: '2026-12-21'
  quote: 연락 기능 쪽은 이틀 동안 검사 13번을 받았는데, 한 번도 통과하지 못했어요.
  source: 지피터스 GPTers
first_seen: '2026-12-21'
last_confirmed: '2026-12-21'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI 코드 검사
- 코덱스
- 클로드 코드
- 검사 범위
---
사례에서는 클로드가 코드를 만들고 코덱스가 검사했습니다. 그런데 이틀 동안 검사 13번을 받으면서 한 번도 통과하지 못했습니다. 검사 AI가 '내 계정만 쓰는 기록 파일을 누가 일부러 고치면 속일 수 있다'는 지적을 계속 냈기 때문입니다. 그래서 검사 요청에 범위를 적었습니다. '막을 것: 실수와 버그, 개인정보 노출. 막지 않을 것: 내 계정만 쓰는 파일을 일부러 고치는 경우. 막지 않을 것에 해당하는 지적은 하지 마.' 이 줄을 넣자 지적이 실제로 생길 수 있는 문제로 좁혀졌습니다.
