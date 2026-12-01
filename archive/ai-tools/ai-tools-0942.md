---
id: ai-tools-0942
domain: ai-tools
claim: AI로 만든 웹서비스에 구글 로그인을 넣었다면 카카오톡·인스타그램 앱 안의 브라우저에서는 구글 로그인이 막힌다는 점을 감안해, 그런 경우
  외부 브라우저로 열라는 안내를 띄워야 한다.
status: candidate
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.gpters.org/vibe-coding/post/바이브코딩-gemini-antigravity로-3d-실시간-온라인-서재-만들고-배포한-과정-프롬프트-전략디버-mx4prigo
  author: blackowlpipi
  seen: '2026-12-02'
  quote: 카톡·인스타 인앱 브라우저에서는 구글 로그인이 차단되므로
  source: 지피터스 GPTers
first_seen: '2026-12-02'
last_confirmed: '2026-12-02'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 구글로그인
- 인앱브라우저
- 카카오톡
- 인스타그램
- 웹서비스
---
고객이 카카오톡 단톡방이나 인스타그램에서 링크를 누르면 앱 안의 브라우저로 열리는데, 이곳에서는 구글 로그인이 차단됩니다. 데스크톱이나 일반 브라우저에서만 시험하면 이 문제를 발견하지 못합니다. 화자는 접속 환경(User-Agent)을 감지해 앱 안 브라우저이면 외부 브라우저로 열라는 안내 창을 띄우도록 예외 처리했습니다. 링크를 주로 카톡·인스타로 퍼뜨린다면 배포 전에 실제로 그 앱 안에서 링크를 눌러 로그인까지 해 봐야 합니다.
