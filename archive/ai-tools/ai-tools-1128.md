---
id: ai-tools-1128
domain: ai-tools
claim: AI 작업물을 검토하다 바로잡은 내용은 그 자리에서 끝내지 말고 규칙으로 적어 두어, 이후 AI가 같은 실수를 반복하지 않게 해야 한다.
status: merged
evidence: anecdote
confidence: 0.65
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-10'
  quote: We didn’t want engineers to have to make the same correction twice
  source: Anthropic Engineering 블로그
first_seen: '2026-12-10'
last_confirmed: '2026-12-11'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- AI에이전트
- 메모리
- 업무규칙
- 피드백
merged_into: ai-tools-0973
---
Anthropic은 엔지니어가 같은 지적을 두 번 하지 않도록 검토에서 나온 교정 내용과 AI가 일하며 겪은 실수를 기록했습니다. 이 기록은 뒤이어 일하는 모든 AI 에이전트에 적용했습니다. 사장이나 직원이 AI 결과물을 고쳐 줄 때도 마찬가지입니다. '왜 틀렸고 앞으로는 어떻게 해야 하는지'를 한 줄 규칙으로 적어, 다음 작업 지시문이나 AI의 메모리·지침 파일에 넣으세요. 그러면 같은 교정을 되풀이하는 시간이 줄어듭니다.
