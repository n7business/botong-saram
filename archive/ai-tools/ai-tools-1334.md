---
id: ai-tools-1334
domain: ai-tools
claim: 클로드 코드 플러그인 마켓플레이스 폴더에서 직접 고친 내용이 업데이트 뒤 사라졌다면, v2.1.348부터는 지워지지 않고 ~/.claude/plugins/.trash에
  한동안 보관되므로 그곳부터 찾아봐야 한다.
status: verified
evidence: policy
confidence: 0.8
sources:
- url: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
  author: Anthropic
  seen: '2026-12-16'
  quote: they now go to `~/.claude/plugins/.trash` for a while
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
- 플러그인
- 복구
- v2.1.348
verified_by: 공식 출처
---
플러그인 마켓플레이스 폴더 안에서 내가 고쳤지만 아직 올리지(push) 않은 내용은 이전 버전에서 마켓플레이스가 업데이트되면 지워질 수 있었습니다. v2.1.348부터는 지우는 대신 ~/.claude/plugins/.trash로 옮겨 한동안 보관합니다. 보관 기간이 길지 않으니 사라진 것을 알게 되면 바로 꺼내세요. 애초에 마켓플레이스 폴더에서 직접 고치지 말고, 고친 내용은 바로 커밋하고 올려 두는 편이 안전합니다.
