---
id: ai-tools-1238
domain: ai-tools
claim: 회사 규칙을 AI 봇이 답하게 하려면 담당자가 '지금 효력 있음'으로 확인한 문서만 행동 근거로 쓰게 하고, 확인 뒤 본문이 바뀐 문서는
  봇이 '미확정'이라고 밝히고 담당자에게 묻게 해야 한다.
status: candidate
evidence: anecdote
confidence: 0.6
sources:
- url: https://www.gpters.org/knowledge-research/post/사내-위키를-ai-봇이-검색하게-만들기-사람-컴퓨터-n대를-허브-하나로-묶고-기억을-세-층으로-나눴어요-mxibcq7p
  author: primadonna(지피터스 AX팀 현진우)
  seen: '2026-12-12'
  quote: '확인필요: 판단이 없거나, 판단 뒤 본문이 바뀐 문서예요.'
  source: 지피터스 GPTers
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 사내위키
- AI봇
- 문서관리
- 규칙
---
환불 기준이나 법인카드 규칙이 슬랙·노션·드라이브에 흩어져 있으면 봇은 답을 못 하거나 오래된 슬랙 글을 지금 규칙처럼 말합니다. 맞다고 정한 문서를 한곳에 모으고, 문서마다 담당자가 효력을 확인한 날짜를 붙여 두세요. 확인한 지 90일이 지났거나 확인한 뒤 본문이 고쳐진 문서는 자동으로 '확인필요' 등급으로 내려가게 하면 봇이 낡은 규칙을 확정된 것처럼 말하지 않습니다. 금액이나 계정 상태처럼 수시로 바뀌는 값은 문서에 의존하지 말고 원래 시스템에서 다시 읽게 해야 합니다.
