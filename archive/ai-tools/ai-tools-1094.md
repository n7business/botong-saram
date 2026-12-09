---
id: ai-tools-1094
domain: ai-tools
claim: 클로드 코드의 권한 확인 창에서 한글로 입력하거나 붙여 넣은 내용이 사라진 적이 있다면 2.1.339 이상으로 업데이트해야 한다.
status: verified
evidence: policy
confidence: 0.9
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: anthropics
  seen: '2026-12-09'
  quote: Fixed text that you paste, dictate or type in Japanese, Chinese or Korean
    at a permission prompt being lost
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-09'
last_confirmed: '2026-12-09'
review_by: '2027-01-08'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 한글
- 업데이트
- 2.1.339
verified_by: 공식 출처
---
2.1.339 전에는 권한 확인 창이 떠 있을 때 한국어·일본어·중국어로 타이핑하거나 붙여 넣거나 받아쓰기한 내용이 사라지는 문제가 있었습니다. 2.1.339부터는 이 내용이 메시지 입력란으로 넘어갑니다. 2.1.340에서는 빠르게 두 번 붙여 넣을 때 글이 사라지거나 일부 비영어 글자가 깨지는 문제도 고쳐졌습니다. 한글로 긴 지시를 붙여 넣는 일이 잦다면 'claude --version'으로 버전을 확인하고 최신으로 올려 두세요.
