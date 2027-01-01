---
id: ai-tools-1671
domain: ai-tools
claim: VS Code에서 클로드 코드를 쓸 때는 지금 열어 둔 파일과 드래그해 선택한 글자를 클로드가 기본으로 알게 되므로, 고객 정보가 든
  파일은 닫고 선택도 풀어 둔 뒤 질문해야 한다.
status: verified
evidence: policy
confidence: 0.82
sources:
- url: https://code.claude.com/docs/en/vs-code
  author: Anthropic
  seen: '2027-01-02'
  quote: By default, Claude sees which file you have open and the text you select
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
- VSCode
- 개인정보
- 보안
verified_by: 공식 출처
---
VS Code의 클로드 코드 확장은 기본 설정에서 어떤 파일을 열어 두었는지와 선택한 글자를 클로드가 볼 수 있게 합니다. 따로 붙여 넣지 않았어도 선택해 둔 고객 명단이나 비밀번호가 질문과 함께 전달될 수 있습니다. 질문하기 전에 관계없는 고객 파일은 닫고 글자 선택을 풀어 주세요. 다만 파일을 닫는 것만으로 완전히 막히지는 않습니다. 클로드는 답하기 위해 프로젝트 폴더의 다른 파일도 검색하고 읽을 수 있습니다. 보여 주면 안 되는 자료는 작업 폴더 밖에 따로 보관하는 편이 안전합니다.
