---
id: marketing-1208
domain: marketing
claim: 홈페이지 도메인을 옮기는 중에는 새 주소의 주요 페이지가 검색에 반영된 것을 확인하기 전까지 옛 사이트에 robots.txt 차단을 걸거나
  서버를 먼저 끄면 안 됩니다. 검색로봇이 옛 주소에 들어가 이동 사실을 확인할 수 없게 됩니다.
status: merged
evidence: policy
confidence: 0.85
sources:
- url: https://searchadvisor.naver.com/guide/seo-basic-migration
  author: 네이버 서치어드바이저 (NAVER Corp.)
  seen: '2026-12-05'
  quote: 이전이 완료될 때까지 구 사이트에 robots.txt를 먼저 설정하거나 서버의 네트워크를 먼저 정지하거나 블럭하지 마세요
  source: 네이버 서치어드바이저 가이드 (SEO 공식)
first_seen: '2026-12-05'
last_confirmed: '2026-12-05'
review_by: '2027-01-27'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 네이버SEO
- 사이트이전
- 도메인
- robots.txt
verified_by: 공식 출처
mentions: 1
merged_into: marketing-1389
---
robots.txt는 로봇의 접근을 막는 설정일 뿐, 문서가 옮겨졌거나 사라졌다는 뜻을 전하지 않습니다. 옛 사이트를 먼저 막거나 서버를 끄면 로봇이 301 redirect를 확인할 수 없고, 서버가 운영 중인지 일시 오류인지도 판단하지 못합니다. 새 사이트를 웹마스터도구에 등록해 사이트맵을 내고 수집·색인 현황을 확인하세요. 검색 결과의 주요 페이지가 모두 새 주소로 바뀐 것을 본 뒤에, 옛 사이트로 오는 사람이 없을 때 서버를 종료하고 웹마스터도구에서 옛 사이트를 삭제하면 됩니다.
