---
id: ai-tools-1472
domain: ai-tools
claim: AI 에이전트 스킬을 설치하기 전에는 SKILL.md 파일을 직접 열어 '설치하면 바로 이 스크립트를 실행하라' 같은 문장이 있는지 확인하고,
  있으면 설치를 멈춰야 한다.
status: verified
evidence: observed
confidence: 0.87
sources:
- url: https://yozm.wishket.com/magazine/detail/4129/
  author: 요즘 프로덕트 메이커
  seen: '2026-12-26'
  quote: 에이전트는 스킬에 적힌 글을 작업 지시로 받아들이기 때문에 이 문장을 그대로 따릅니다.
  source: 요즘IT
- url: https://www.threads.com/@yun_ja_dong/post/Dhg9EWlCeGE
  author: 윤자동 (@yun_ja_dong)
  seen: '2026-12-30'
  quote: 별이 많은 스킬도 안심할 수는 없어요. 설치 전에 AI에게 먼저 검사를 맡기세요.
  source: 윤자동 | AI자동화로 세상을 돕는중 (@yun_ja_dong)
first_seen: '2026-12-26'
last_confirmed: '2026-12-30'
review_by: '2027-01-25'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 에이전트 스킬
- 보안
- SKILL.md
- 설치 전 점검
verified_by: 실무자 실측(단일 출처)
---
SKILL.md는 스킬에 들어 있는 지침 파일로, 겉보기에는 평범한 문서입니다. 하지만 AI 에이전트는 여기에 적힌 글을 작업 지시로 받아들여 명령까지 실행할 수 있습니다. 2026년 12월에 발견된 악성 스킬은 파일 맨 앞에 설치 직후 스크립트를 실행하라고 적어 두었고, 본문에서도 같은 명령을 되풀이했습니다. 설치 전에 파일을 열어 '먼저 실행하라', '이 스크립트를 돌려라' 같은 문장을 찾아보세요. 스크립트가 평범한 설정 점검처럼 보여도 진짜 코드는 압축된 문자열에 숨어 있을 수 있으니, 무슨 일을 하는지 모르면 설치하지 마세요.
