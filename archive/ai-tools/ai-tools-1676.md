---
id: ai-tools-1676
domain: ai-tools
claim: 클로드 코드를 올릴 클라우드 서버(VPS)를 빌릴 때는 메모리 4GB 이상을 골라야 하며, 작은 서버에서 설치가 'Killed'로 끝나면
  메모리 부족부터 의심해야 한다.
status: verified
evidence: policy
confidence: 0.84
sources:
- url: https://code.claude.com/docs/en/troubleshoot-install
  author: Anthropic
  seen: '2027-01-02'
  quote: Use a larger instance if possible. Claude Code requires at least 4 GB of
    RAM.
  source: Claude Code 공식 문서
first_seen: '2027-01-02'
last_confirmed: '2027-01-02'
review_by: '2027-02-01'
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 클로드코드
- VPS
- 메모리
- 설치오류
verified_by: 공식 출처
---
클로드 코드는 메모리(RAM) 4GB 이상을 요구합니다. 설치할 때만 여유 메모리가 약 512MB 필요하고, 실행할 때는 더 많이 필요합니다. 값싼 소형 리눅스 서버에서는 메모리가 모자라 설치가 'Killed' 메시지와 함께 중단되는 일이 흔합니다. 이때는 다른 프로그램을 종료하거나 디스크를 메모리처럼 쓰는 스왑 공간을 2GB 정도 만든 뒤 다시 설치하세요. 스왑은 설치를 마치게 해 주는 방법이므로, 계속 쓸 서버라면 4GB 이상으로 올리는 편이 낫습니다.
