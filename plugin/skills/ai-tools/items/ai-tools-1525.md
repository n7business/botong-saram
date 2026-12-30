# 클로드 코드의 자동 코드 리뷰(Code Review)에서 '문제 없음'이 나와도 안전하다고 믿지 말고, 프로그램을 직접 실행해 본 뒤 반영해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

클로드의 Code Review는 바뀐 코드와 주변 코드를 읽어서 검토할 뿐, 프로그램을 빌드하거나 실행해 보지는 않습니다. 공식 문서도 버그나 보안 문제를 놓칠 수 있고, 지적이 없다고 해서 오류가 없거나 안전하다는 뜻은 아니라고 밝힙니다. 리뷰 결과만으로 수정 요청(PR)이 승인되거나 차단되지도 않습니다. 결제·예약·로그인처럼 틀리면 손해가 큰 기능은 반영하기 전에 사람이 직접 눌러 확인하세요.

- 근거 policy · 처음 2026-12-30 · 최근 확인 2026-12-30 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-30 · https://code.claude.com/docs/en/code-review
  > A review with no findings doesn't mean your code is error-free or secure.
