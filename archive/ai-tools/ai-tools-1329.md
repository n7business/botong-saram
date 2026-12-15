---
id: ai-tools-1329
domain: ai-tools
claim: AI로 만든 새 프로그램이 시험을 거의 다 통과했더라도, 옛 프로그램을 끄기 전에 실제 업무 데이터를 양쪽에 넣어 결과가 같은지 비교해야
  한다.
status: merged
evidence: observed
confidence: 0.8
sources:
- url: https://www.anthropic.com/research/migrating-api-to-rust
  author: Anthropic Engineering
  seen: '2026-12-16'
  quote: only about a quarter of inputs matched on production traffic
  source: Anthropic Engineering 블로그
first_seen: '2026-12-16'
last_confirmed: '2026-12-16'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 마이그레이션
- 테스트
- 실데이터
- 검증
merged_into: ai-tools-1218
---
시험은 누군가 미리 떠올린 경우만 확인하므로 실제 업무에서 생기는 예외를 놓칩니다. 앤트로픽의 Rust 버전 API는 4월에 시험의 약 98%를 통과했지만, 실제 운영 트래픽에서 입력이 Python 버전과 똑같았던 경우는 약 4분의 1뿐이었습니다. 실제 업무에서는 흔한 버그 하나가 해당 요청마다 반복해서 나타나므로 시험 결과보다 피해가 훨씬 커집니다. 엑셀 매크로나 업무 프로그램을 AI로 새로 만들었다면 실제 몇 주치 데이터를 옛것과 새것에 똑같이 넣어 보고 결과가 일치할 때 바꿔야 합니다.
