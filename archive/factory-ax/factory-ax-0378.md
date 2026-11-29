---
id: factory-ax-0378
domain: factory-ax
claim: JH Mastercam Tabs를 설치하는 가공업체는 작업을 저장하고 마스터캠을 완전히 끈 뒤 install.cmd를 실행해야 하고,
  같은 연도의 이전 설치분이 있으면 먼저 백업하고 분리해야 하며, 다른 연도의 DLL과 섞어 쓰지 말아야 한다.
status: candidate
evidence: anecdote
confidence: 0.5
sources:
- url: https://www.youtube.com/watch?v=3kEQ3-vho5M
  author: 오군아
  seen: '2026-11-29'
  quote: 설치 기준은 Shared Mastercam 2026 폴더 아래 애드인입니다.
  source: 오군아 (@오군아)
first_seen: '2026-11-29'
last_confirmed: '2026-11-29'
review_by: null
supersedes: null
superseded_by: null
experiment: null
law_ref: null
contributor: null
tags:
- 마스터캠
- CAM
- 애드인
- 설치
---
받은 파일을 별도 폴더에 풀고 안에 있는 '설치 삭제 로그 안내' TXT 파일에 적힌 순서대로 따라 합니다. 설치 전에는 작업을 저장하고 마스터캠을 종료해야 하며, 켜져 있는 프로그램이 없어야 하는 것으로 보입니다. install.cmd를 실행하면 Shared Mastercam 2026 폴더 아래 애드인(Add-ins) 폴더에 설치되므로, 그 폴더에 파일이 들어갔는지 먼저 확인합니다. 명령은 사용자 정의 그룹에만 추가되므로, '툴바 사용자 지정'에서 새 그룹을 만든 뒤 JH Mastercam Tabs 명령을 넣어야 툴바에 나타납니다. 안내문에는 다른 연도의 DLL과 섞지 말고 같은 패키지에 든 DLL을 함께 쓰라고 적혀 있습니다.
