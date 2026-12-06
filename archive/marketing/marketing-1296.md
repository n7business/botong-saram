---
id: marketing-1296
domain: marketing
claim: 홈페이지를 새 도메인으로 옮길 때는 이전이 끝나기 전에 옛 사이트에 robots.txt 차단을 걸거나 서버를 먼저 꺼서는 안 됩니다.
  그러면 검색로봇이 주소가 옮겨진 것을 확인하지 못합니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: NAVER Corp. (네이버 서치어드바이저)
  seen: '2026-12-07'
  quote: 이전이 완료될 때까지 구 사이트에 robots.txt를 먼저 설정하거나 서버의 네트워크를 먼저 정지하거나 블럭하지 마세요
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-07'
last_confirmed: '2026-12-07'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버
- SEO
- 사이트이전
- 도메인변경
- robots.txt
merged_into: marketing-1208
---
옛 사이트에서 새 사이트로 301 redirect를 건 뒤에도 검색로봇은 옛 주소를 방문해야 이동 사실을 알 수 있습니다. 옛 사이트에 robots.txt 차단을 먼저 걸거나 서버·네트워크를 먼저 끊으면 이 확인이 막혀 이전 내용이 검색에 반영되지 않을 수 있습니다. 새 사이트를 웹마스터도구에 등록하고 사이트맵을 제출한 뒤, 검색 결과의 주요 페이지가 모두 새 주소로 바뀐 것을 확인하고 나서 옛 사이트를 정리하세요. 옛 사이트로 들어오는 사람이 없어지면 그때 서버를 끄고 웹마스터도구에서 옛 사이트를 삭제하면 됩니다.
