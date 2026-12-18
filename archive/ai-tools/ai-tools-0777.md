---
id: ai-tools-0777
domain: ai-tools
claim: Nginx로 돌리는 홈페이지나 서버가 있다면 로그인 없이 원격 코드 실행이 가능한 HTTP 처리 취약점(9.2점) 때문에 11월 18일
  보안 패치 버전으로 업데이트하고, 업데이트 뒤에는 컨테이너 안에서 돌리더라도 Nginx를 완전히 껐다가 다시 켜야 한다.
status: verified
evidence: observed
confidence: 0.75
sources:
- url: https://www.youtube.com/watch?v=D6J93trpZKQ
  author: 코드깎는노인
  seen: '2026-11-24'
  quote: 엔진엑스를 완전히 껐다가 다시 켜야 예전 프로그램 대신 새 버전이 돌아간다.
  source: 코드깎는노인
- url: https://www.youtube.com/watch?v=K8y9zyC-jeY
  author: 조코딩 JoCoding
  seen: '2026-11-24'
  quote: Nginx의 HTTP 처리에도 인증 없는 원격 코드 실행 취약점(9.2점)이 발견됐습니다.
  source: 조코딩 JoCoding
first_seen: '2026-11-24'
last_confirmed: '2026-11-24'
review_by: '2026-12-24'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 보안
- Nginx
- 서버
- 취약점
verified_by: 실무자 실측(단일 출처)
mentions: 2
---
11월 18일 공개된 '엔진엑스 투 루트' 버그 5개는 모두 위험도 9.2점(치명적)입니다. 리눅스 커널 버그와 이어 쓰면 서버의 최고 관리자(루트) 권한까지 빼앗길 수 있습니다. 서버를 관리한다면 F5가 같은 날 낸 새 버전으로 올려야 합니다. 설치한 뒤에는 Nginx를 완전히 껐다가 다시 켜야 예전 프로그램 대신 새 버전이 돌아갑니다. 티오리의 시험에서는 컨테이너 안의 Nginx를 공격해 컨테이너 밖 서버의 루트 권한까지 얻었습니다. 공격 재연 코드는 이미 공개됐습니다. 웹사이트를 이용하기만 하는 사람은 직접 할 일이 없습니다.
