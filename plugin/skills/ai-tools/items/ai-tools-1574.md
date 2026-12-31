# 오래된 맥에서 클로드 코드를 설치하다 'dyld' 오류가 나면 Homebrew로 다시 깔아도 해결되지 않으므로, macOS가 13.0 이상인지 확인하고 운영체제부터 업데이트해야 한다.

🏛 공식 발표 · Claude Code 공식 문서

클로드 코드는 macOS 13.0 이상에서만 돌아갑니다. 설치 중에 'dyld: cannot load', 'dyld: Symbol not found', 'built for Mac OS X 13.0' 같은 문구가 나오면 macOS가 오래됐을 가능성이 큽니다. 애플 메뉴의 '이 Mac에 관하여'에서 버전을 확인하고, 13.0보다 낮으면 소프트웨어 업데이트로 올린 뒤 다시 설치하세요. Homebrew 같은 다른 설치 방법도 같은 파일을 내려받으므로 이 오류는 그대로 납니다. 업무용으로 중고 맥을 살 때도 macOS 13 이상으로 올릴 수 있는 기종인지 먼저 확인하는 것이 좋습니다.

- 근거 policy · 처음 2026-12-31 · 최근 확인 2026-12-31 · 재검토 2027-01-30 · 검증 공식 출처

## 출처
- Anthropic · 2026-12-31 · https://code.claude.com/docs/en/troubleshoot-install
  > Alternative install methods like Homebrew download the same binary and won't resolve this error.
