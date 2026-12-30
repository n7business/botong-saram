---
id: ai-tools-1524
domain: ai-tools
claim: 자동화 오류를 AI에게 처리시킬 때는 오류가 날 때마다 부르지 말고, 같은 종류끼리 묶어 처음 보는 종류가 나왔을 때만 AI에게 알리게
  해야 한다.
status: candidate
evidence: anecdote
confidence: 0.7
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic
  seen: '2026-12-30'
  quote: then alerted a coordinating Claude agent only when it saw a new kind of record
  source: Anthropic Engineering 블로그
first_seen: '2026-12-30'
last_confirmed: '2026-12-30'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 자동화
- 오류 관리
- AI 에이전트
- 알림
---
오류 하나가 거의 똑같은 기록을 수없이 만들 수 있습니다. 앤트로픽은 기록을 건마다 AI에게 보내지 않고, 10~30분마다 간단한 프로그램으로 같은 종류끼리 묶은 뒤 새로운 종류가 나타났을 때만 AI에게 알렸습니다. 작은 자동화에서도 오류가 난 단계와 오류 문구를 기준으로 묶고, 종류마다 발생 건수와 대표 사례 하나만 넘기면 됩니다. 이미 원인을 아는 오류는 기존 기록에 연결해 두세요. 다만 결제 실패처럼 한 건만으로도 피해가 생기는 오류는 묶음 처리를 기다리지 말고 바로 알림이 오게 따로 두는 것이 좋습니다.
