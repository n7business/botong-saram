---
id: ai-tools-1245
domain: ai-tools
claim: 슬랙·회의록처럼 매일 쌓이는 대량의 글을 분류하거나 잡담을 거를 때는 글을 쓰는 대형 AI 대신, 확률만 돌려주는 판정 전용 AI(Google
  Decisions API 등)에 맡기고 바뀐 글만 다시 판정하게 하면 비용을 크게 줄일 수 있다.
status: verified
evidence: observed
confidence: 0.5
sources:
- url: https://www.gpters.org/ax-education/post/사내-ai-비용-월-270달러에서-8달러로-34배-줄인-google-decisions-api-mxi75dqa
  author: 김태현
  seen: '2026-12-12'
  quote: 출력 토큰이 0개라서 출력 요금이 아예 없고
  source: 지피터스 GPTers
first_seen: '2026-12-12'
last_confirmed: '2026-12-12'
review_by: '2027-01-11'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 비용절감
- 분류
- GoogleDecisionsAPI
- 주간보고
verified_by: 실무자 실측(단일 출처)
---
분류와 잡담 거르기에는 긴 답이 필요 없습니다. 출력 토큰 없이 예/아니오나 객관식의 확률만 돌려주는 판정 전용 모델에 맡기세요. 한 회사는 2주치 5,150건을 이렇게 분류해 추정 월 270달러이던 비용을 월 8달러 선으로 줄였다고 밝혔습니다(2026년 12월 구글 공식 단가 기준, 입력 100만 토큰당 0.10달러). 직원마다 자기 PC에서 같은 채널을 따로 긁어 오지 말고, 한곳에서 하루 한 번 새 글만 모으게 하세요. 어제와 같은 글은 이전 판정을 그대로 쓰면 됩니다. 확률이 애매한 글은 사람이 검토할 후보로 남겨 두고, 보고서를 쓰는 대형 AI에는 걸러진 핵심만 넘기면 됩니다.
