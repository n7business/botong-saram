---
id: ai-tools-1422
domain: ai-tools
claim: 영업 연락을 자동화할 때는 보내기 직전에 발송 기록 파일을 직접 열어 이미 연락한 사람인지 다시 확인해야 합니다. 같은 사람에게 두 번
  연락하거나 한 회사의 두 사람에게 연락하는 일을 막기 위해서입니다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/automation/post/만들어-둔-영업-자동화를-새-채널로-옮기는-중-그대로-쓸-것과-버릴-것부터-나눴어요-mxw0jos2
  author: 광밤
  seen: '2026-12-21'
  quote: 확인하는 부분이 기록 파일을 직접 열어 보게 바꿨어요.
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
- 영업 자동화
- 중복 연락 방지
- 발송 기록
- 안전장치
---
사례에서는 검사 지적이 모양만 바꿔 반복됐는데, 원인은 하나였습니다. 보내기 직전에 확인하는 부분이 '이미 연락한 사람 목록'을 다른 부분에서 건네받아 그대로 믿고 있었습니다. 그래서 확인하는 부분이 기록 파일을 직접 열어 보게 바꿨습니다. 보낸 기록은 사람이 보는 스프레드시트와 섞지 않고, 코드만 쓰는 파일로 따로 둡니다. 사람이 승인한 목록이어도 한 회사에는 한 사람에게만 연락합니다. 상대 이름을 못 읽었으면 그 사람을 목록에서 뺍니다. 경고나 확인 요청 화면이 뜨면 그날 작업을 멈춥니다.
