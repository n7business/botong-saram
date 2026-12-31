---
id: ai-tools-1607
domain: ai-tools
claim: 클로드 데스크톱 앱의 Code 탭에서 시작한 세션은 30일이 지나도 자동으로 지워지지 않으므로, 고객 자료를 다뤘다면 desktopSessionCleanupPeriodDays로
  보관 기간을 따로 정해야 한다.
status: candidate
evidence: consensus
confidence: 0.75
sources:
- url: https://www.gpters.org/news/post/클로드-코드-세션-삭제-하나만-지우는-법과-30일-자동-삭제-기간-바꾸기-my9qb10q
  author: 지피터스_강지인
  seen: '2026-12-31'
  quote: 클로드 데스크톱 앱의 Code 탭에서 시작한 세션은 이 기간과 상관없이 기본으로 계속 남아요.
  source: 지피터스 GPTers
first_seen: '2026-12-31'
last_confirmed: '2026-12-31'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드데스크톱
- 클로드코드
- 보관기간
- 개인정보
---
터미널 세션에 적용되는 cleanupPeriodDays는 데스크톱 앱의 Code 탭에서 시작한 세션에는 적용되지 않습니다. 이 세션들은 기본으로 계속 남기 때문에, 자동으로 정리되고 있다고 생각하면 고객 자료가 든 기록이 쌓일 수 있습니다. 기한을 두려면 desktopSessionCleanupPeriodDays 값을 별도로 정하세요. 회사가 관리 설정으로 보관 기간을 정해 두었다면 그 값이 먼저 적용됩니다. 설정하기 전에 남겨야 할 세션이 있는지 확인하세요.
