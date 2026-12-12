# 같은 내용이 www 유무 등 여러 주소나 사이트로 열리면 중복 판정을 받을 수 있으므로, 대표 주소 하나를 정해 나머지를 301 redirect로 보내고, 그게 어려우면 각 페이지에 rel="canonical"로 대표 주소를 적어야 합니다.

🏛 공식 발표 · 네이버 서치어드바이저 가이드 (SEO 공식)

같은 내용을 여러 호스트·주소로 열어 둬도 검색 노출 가능성은 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다. 특히 www.mysite.com과 mysite.com 가운데 하나를 골라 다른 쪽을 서버에서 301 redirect로 보내야 합니다. 이때 자바스크립트가 아니라 HTTP redirect를 써야 합니다. 호스팅 설정상 redirect가 어렵다면 <link rel="canonical" href="대표주소">를 넣어 대표 주소를 알려 줍니다. 그러면 검색 결과에 중복 없이 대표 주소로 나올 가능성이 커집니다.

- 근거 policy · 처음 2026-12-06 · 최근 확인 2026-12-06 · 재검토 2027-01-29 · 검증 공식 출처

## 출처
- 네이버 서치어드바이저 (NAVER Corp.) · 2026-12-06 · https://searchadvisor.naver.com/guide/seo-basic-create
  > 여러 hostname 쓴다고 검색에 노출이 될 가능성이 높아지지 않습니다. 똑같은 내용은 중복 판정을 받습니다.
- 네이버 서치어드바이저 (NAVER Corp.) · 2026-12-06 · https://searchadvisor.naver.com/guide/seo-basic-intro
  > 이 경우 검색 노출에 불이익을 받을 수 있으니 유의하세요. 모든 페이지의 제목을 동일하게 표현하지 마세요.
