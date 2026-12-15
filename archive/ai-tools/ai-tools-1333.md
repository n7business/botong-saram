---
id: ai-tools-1333
domain: ai-tools
claim: 클로드 코드에서 /compact 직후 이어서 연 세션을 되감으면(rewind) 엉뚱한 내용으로 파일이 복원될 수 있었으므로, 되감기에
  기대는 작업이라면 v2.1.348 이상으로 업데이트하고 복원된 파일 내용을 직접 확인해야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-16'
  quote: Fixed a session resumed right after a compaction overwriting its earlier
    file backups, so that rewinding code restored the wrong text
  source: Claude Code 릴리스 노트 (CHANGELOG)
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: '2027-01-15'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- claude-code
- 되감기
- 백업
- v2.1.348
verified_by: 공식 출처
---
클로드 코드의 되감기는 AI가 고친 파일을 이전 상태로 돌려 주는 기능입니다. 그런데 이전 버전에서는 대화 압축(compaction) 직후 이어서 연 세션이 이전 파일 백업을 덮어써, 되감으면 다른 내용이 복원될 수 있었습니다. 클라우드 세션과 원격 제어 세션에서는 되감기가 완료됐다고 나와도 실제로는 저장되지 않은 경우도 있었습니다. v2.1.348로 업데이트하세요. 중요한 파일은 되감기만 믿지 말고 git 같은 별도 백업을 함께 두세요.
