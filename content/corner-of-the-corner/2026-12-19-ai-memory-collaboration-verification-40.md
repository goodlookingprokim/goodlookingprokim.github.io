---
title: "2026-12-19 · AI가 기억하고, 협업하고, 검증하는 작업 시스템 · 릴리스 40건"
description: "12월 8일부터 14일까지의 Readray 최신 노트 40건을 기억·협업·검증의 작업 시스템 관점에서 여섯 가지 흐름으로 정리했습니다."
tags:
  - curation
  - ai-trends
  - ai-agents
  - ai-education
created: "2026-12-19"
modified: "2026-12-19"
publish: true
cssclasses:
  - quick-note
---
# 2026-12-19 · AI가 기억하고, 협업하고, 검증하는 작업 시스템 · 릴리스 40건

**2026년 12월 19일 · 코너 속의 코너 · Readray 최신 노트 40선**

![기억·협업·검증을 중심으로 여섯 주제와 40개 Readray 노트를 연결한 12월 19일 작업 시스템 인포그래픽](./2026-12-19-ai-memory-collaboration-verification-40-infographic.png)

12월 8일부터 14일까지 저장된 최신 노트 40개를 모았다. 지난 정리 이후 새로 확인된 13개와 이전 목록에서 다시 포함된 27개를 이번 최신 순서 기준으로 구성했다. 교사 개발자, AI 도구 학습자, 작은 프로젝트를 운영하는 사람이 읽고 직접 시험할 수 있는 사례를 담았다. 같은 원본을 별도로 저장한 노트는 각각의 공개 요약을 유지했다.

## 이번 자료에서 보이는 흐름

- **AI의 기억은 관리할 수 있는 기록이어야 한다.** Obsidian Second Brain과 OpenKnowledge처럼 지식과 작업 결정을 파일로 관리하면 다음 작업에서 이전 판단을 확인할 수 있다.
- **좋은 협업에는 실행·검토·승인 경계가 필요하다.** Musemation, Agent Office, Orca 사례를 통해 역할과 파일 권한을 정하고 결과의 근거를 대조하는 구조를 마련해 보자.
- **수업용 AI는 학생의 사고와 안전을 먼저 설계한다.** 질문형 챗봇과 School Vibe Guard를 조합해 가상 데이터로 먼저 시험하고 성취기준 및 개인정보 보호를 교사가 확인한다.
- **비용보다 결과 품질까지 같이 측정한다.** TokenEconomizer와 DemoLab의 아이디어를 작은 동일 과제로 비교하면서 실행 비용, 반복 실패, 테스트 통과 여부를 남긴다.

제품 기능과 지원 환경은 원본에서 확인하며, 아래의 실습 제안은 학습 아이디어이지 실제 설치·성능·보안을 보증하지 않는다.

## AI 에이전트와 팀 운영 (12개)

에이전트의 역할과 권한을 명시하고 실행과 교차 검토를 나누려는 흐름이 두드러진다. 반복 업무 하나를 골라 작성·검토·승인 담당, 실패 기록 및 사람에게 돌아오는 지점을 한 장에 적어 보자.

### 5. Musemation으로 에이전트의 작업 범위 정하기

Meta Muse 요청을 로컬 API·CLI·MCP로 관리하며 작업 대기열과 실행 범위를 제어하는 프로젝트다. 읽기 전용 작업부터 시험하고 파일 접근과 명령 실행은 필요한 범위만 허용해 보자.

[원본](https://github.com/remorser58/Musemation) · [공개 요약](https://readray.ai/digest/12487331/16448781?noteVersionId=15865356)

### 10. 12월 12일 세미나에서 서비스 개발과 에이전트 협업 살펴보기

영어 회화 서비스의 운영 문제, 응원봉 제어, Muse·Openbot·Orca 등 AI 작업 흐름을 나눈 세미나다. 프로젝트별 목표, 지금 해결할 문제, 다음 검증 단계를 한 장에 기록해 보는 데 참고할 수 있다.

[원본](https://www.youtube.com/watch?v=jDCehErIZ8g) · [공개 요약](https://readray.ai/digest/12475041/16435554?noteVersionId=15851161)

### 12. muse-korea 소개에서 국내 서비스 로그인 구조 이해하기

국내 서비스의 QR 로그인과 브라우저 세션을 에이전트에서 활용하는 구성 사례를 소개한 글이다. 로그인, 조회, 실제 결제·예약을 분리하고 계정 인증과 중요한 제출은 사용자가 확인하도록 설계하자.

[원본](https://digitalbourgeois.tistory.com/m/5043) · [공개 요약](https://readray.ai/digest/12469639/16429763?noteVersionId=15845134)

### 13. Agent Office에서 여러 AI의 교차 검토 살펴보기

여러 AI를 한 팀처럼 연결해 작성과 검토를 나누는 데스크톱 앱이다. 같은 문서의 주장과 근거를 서로 비교하되 여러 모델의 동의 자체를 정확성의 증거로 보지는 말자.

[원본](https://github.com/cheng80/agent-office-releases) · [공개 요약](https://readray.ai/digest/12469520/16429642?noteVersionId=15845006)

### 18. Orca 봇에 기획·검수·이미지 역할 맡기기

Claude Code, Codex, Gemini를 연결하고 총괄, 교차 검수, 이미지 제작 역할을 나누는 시연이다. 같은 웹페이지를 맡기더라도 각 봇이 제출해야 할 결과를 따로 정해 보는 사례다.

[원본](https://www.youtube.com/watch?v=bMkqFsfll7s) · [공개 요약](https://readray.ai/digest/12454716/16413421?noteVersionId=15827017)

### 20. Hermes 업데이트로 보는 개인 AI 비서

영상은 모델 교체, 여러 기기에서의 작업 이어가기, 반복 업무 예약을 살핀다. 같은 알림을 두 환경에서 설정해 보고, 실행 기록과 실패 알림을 어디서 확인할 수 있는지 비교해 보자.

[원본](https://www.youtube.com/watch?v=lWkyfFLocbo) · [공개 요약](https://readray.ai/digest/12454651/16413350?noteVersionId=15826937)

### 21. Google Workspace에 들어온 Gemini 에이전트

Google은 Workspace 앱 사이의 여러 단계를 이어 처리하는 Gemini 에이전트와 특정 작업용 Minis를 소개한다. 회의록에서 할 일을 뽑고 구성원이 확인하는 흐름을 설계할 때 참고할 수 있다.

[원본](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · [영문 설정 링크](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace?hl=en) · [공개 요약](https://readray.ai/digest/12451892/16410272?noteVersionId=15823706)

### 23. Muse에서 국내 웹서비스를 연결하는 사례

국내 웹서비스를 에이전트에 연결하는 설정 사례를 모았다. 검색, 로그인, 제출을 각각 적어 보고 어느 단계에서 사람이 이어받을지 정하는 실습에 활용할 수 있다.

[원본](https://github.com/oswarld/muse-korea) · [공개 요약](https://readray.ai/digest/12451828/16410201?noteVersionId=15823634)

### 24. Hermes에서 역할별 봇과 수치 검사 설계하기

여러 봇이 서로 다른 관점에서 자료를 읽고, 제시한 숫자를 원자료와 대조하는 과정을 보여 준다. 공개 통계표를 두 봇에게 읽힌 뒤 값과 단위까지 서로 검토하게 해 볼 수 있다.

[원본](https://www.youtube.com/watch?v=EiLKuSCh74Y) · [공개 요약](https://readray.ai/digest/12449558/16407761?noteVersionId=15820927)

### 33. OpenWorker에서 로컬 에이전트 실행 살펴보기

OpenWorker는 로컬 환경에서 구동되는 AI 에이전트 데스크톱 앱 및 SDK로, 선택한 모델에 작업 도구를 연결한다. 파일 읽기와 수정 작업을 각각 요청하고 실행 전후 승인 기록을 확인해 보자.

[원본](https://github.com/andrewyng/openworker) · [공개 요약](https://readray.ai/digest/12417486/16372451?noteVersionId=15782780)

### 35. Monid로 보는 에이전트 도구 연결 구조

여러 제공업체의 API를 공통 연결 방식으로 제공하는 프로젝트다. 날씨 조회, 번역, 문서 변환처럼 서로 다른 도구의 입력, 반환 결과, 요금 단위를 표로 비교해 보자.

[원본](https://github.com/monid-ai/monid) · [공개 요약](https://readray.ai/digest/12414979/16369660?noteVersionId=15779761)

### 37. oh-my-hermes로 실행과 검토 역할 나누기

Hermes에서 작업 유형별 모델을 배정하고 실행 기록과 검증 결과를 남기는 방법을 제안한다. 같은 수정안을 만든 모델과 따로 검사한 모델의 결과를 얼마나 쉽게 대조할 수 있는지 살펴보자.

[원본](https://github.com/rlaope/oh-my-hermes) · [공개 요약](https://readray.ai/digest/12414537/16369193?noteVersionId=15779269)

## 기억·지식·작업 환경 (8개)

작업 중 얻은 지식을 저장하고 원하는 환경에서 다시 꺼내는 도구가 모였다. 프로젝트 폴더에 결정 기록과 다음 할 일을 남긴 뒤 다른 환경에서 재개하는 연습을 해 보자.

### 1. Rustyfiles로 파일 탐색과 정리 속도 비교하기

Rust로 만든 파일 관리자는 탭, 두 개의 탐색 패널, 압축 파일 탐색과 미리보기를 제공한다. 같은 테스트 폴더에서 열기와 이동 속도를 비교하고 macOS 지원 상태는 실제 배포판에서 확인해 보자.

[원본](https://github.com/gelenmedya/rustyfiles) · [공개 요약](https://readray.ai/digest/12488697/16450354?noteVersionId=15867086)

### 2. OpenKnowledge로 AI와 마크다운 지식베이스 만들기

로컬 마크다운 편집과 AI 도구 연동을 결합해 지식 문서를 읽고 편집하는 프로젝트다. 작은 수업 위키를 만든 뒤 MCP 연결과 Git 변경 기록을 확인해 보자.

[원본](https://github.com/inkeep/open-knowledge) · [공개 요약](https://readray.ai/digest/12488691/16450348?noteVersionId=15867078)

### 3. Obsidian Second Brain으로 에이전트의 기억 남기기

에이전트의 대화와 작업에서 얻은 정보를 Obsidian에 남겨 다음 작업에 활용하는 도구다. 계획과 결정 기록을 저장하되, 개인정보 유입이나 서로 모순되는 기억은 사람이 점검하도록 하자.

[원본](https://github.com/eugeniughelbur/obsidian-second-brain) · [공개 요약](https://readray.ai/digest/12488680/16450336?noteVersionId=15867065)

### 8. 전자책 리더를 E-Ink 정보 대시보드로 활용하기

리디북스 페이퍼 프로의 E-Ink 대시보드는 EPUB으로 날씨와 여러 생활 정보를 넘겨 보는 구성이다. 지원 기기와 루트 권한 필요 여부를 먼저 확인하고, 실제 기기에 적용하기 전 가상 데이터로 화면 구성을 시험해 보자.

[원본](https://github.com/jayjung1230-dot/Epub_WhetherForecast) · [공개 요약](https://readray.ai/digest/12475316/16435873?noteVersionId=15851531)

### 25. ego lite에서 반복 웹 작업 맡기기

화면과 웹페이지 구조를 읽어 입력이나 클릭 같은 작업을 수행하는 브라우저를 소개한다. 실습용 페이지에서 정보 찾기, 폼 채우기, 제출 전 확인을 단계별로 나눠 맡겨 보자.

[원본](https://www.youtube.com/watch?v=G72lXKwk8rM) · [공개 요약](https://readray.ai/digest/12445734/16403581?noteVersionId=15816397)

### 27. RustDesk로 원격 지원 환경 비교하기

다른 컴퓨터 화면을 보거나 조작하는 RustDesk의 사용 사례를 살펴본다. 원격 지원 대상 기기, 접속 승인, 연결 종료 절차를 사용 상황별로 비교해 볼 수 있다.

[원본](https://www.youtube.com/watch?v=n5ZVHOvDHPs) · [공개 요약](https://readray.ai/digest/12432851/16389523?noteVersionId=15801173)

### 28. Orca 워크스페이스로 작업 단위 나누기

Orca의 프로젝트와 워크스페이스를 처음 만드는 과정을 다룬다. 화면 문구 수정과 기능 추가를 서로 다른 Git 작업 폴더에서 진행해 바뀐 파일을 따로 검토해 보자.

[원본](https://www.youtube.com/watch?v=ApCiXR79taI) · [공개 요약](https://readray.ai/digest/12432668/16389317?noteVersionId=15800959)

### 32. 작업표시줄 마스코트로 AI 작업 상태 보기

Windows 작업표시줄의 캐릭터가 Antigravity나 Claude의 상태를 보여 주는 프로젝트다. 진행 중과 사용자 확인 대기를 어떤 표시로 구분하면 알아보기 쉬울지 살펴보자.

[원본](https://github.com/maker-KK/antigravity-mascot) · [공개 요약](https://readray.ai/digest/12420491/16375764?noteVersionId=15786397)

## 코딩·스킬·비용 검증 (6개)

AI 코딩을 한 번의 긴 지시가 아니라 재사용 가능한 작은 규칙과 검증 과정으로 다룬다. 같은 과제를 두 환경에서 해결하게 하고 비용·수정 파일 수·테스트 통과 여부를 기록해 보자.

### 6. TokenEconomizer로 코딩 에이전트의 토큰 낭비 줄이기

실패에서 재사용할 규칙을 찾고 불필요한 도구 호출과 반복 작업을 줄이는 프로젝트다. 특정 에이전트·모델 벤치마크에서 18.4~30.9% 비용 감소를 보고했으므로 동일한 실습 과제를 비교해 실제 절감과 결과 품질을 함께 확인하자.

[원본](https://github.com/microsoft/TokenEconomizer) · [공개 요약](https://readray.ai/digest/12485162/16446443?noteVersionId=15862914)

### 11. Gemini DemoLab에서 조사와 화면 설계 스킬 분리하기

Gemini 에이전트가 조사하거나 프런트엔드를 설계할 때 재사용하는 프롬프트·스크립트·스킬 사례다. 조사 결과에 출처를 남기고 화면 구현 후 별도 검토하는 작은 작업으로 시험하자. 26번은 같은 저장소의 별도 저장 노트다.

[원본](https://github.com/google-gemini/demolab) · [공개 요약](https://readray.ai/digest/12470620/16430926?noteVersionId=15846405)

### 26. Gemini DemoLab에서 스킬 구성 살펴보기

Gemini 데모를 만들 때 쓴 스킬, 프롬프트, 스크립트를 공개한 저장소다. 조사나 화면 설계처럼 주기적으로 하는 일의 입력과 완료 조건을 문서로 남기는 방식을 볼 수 있다.

[원본](https://github.com/google-gemini/demolab) · [공개 요약](https://readray.ai/digest/12439580/16396655?noteVersionId=15808953)

### 29. Claude API 재작성 사례에서 결과 비교 배우기

클로드 API를 파이썬에서 러스트로 전환한 사례를 소개하며, 반복 검증을 위한 루프 엔지니어링에 주목한다. 기존 코드와 새 코드에 같은 입력을 주어 결과가 일치하는지 확인하는 실습을 해 보자.

[원본](https://www.youtube.com/watch?v=uRHw6TMUSvw) · [공개 요약](https://readray.ai/digest/12432616/16389251?noteVersionId=15800891)

### 31. ECC로 코딩 에이전트의 작업 절차 정리하기

코딩 에이전트에 계획, 구현, 검증 지침을 제공하는 스킬과 설정을 묶어 놓았다. 여러 프로젝트에서 매번 반복하는 테스트 절차를 골라 공통 지침으로 옮겨 볼 수 있다.

[원본](https://github.com/affaan-m/ECC) · [공개 요약](https://readray.ai/digest/12426474/16382275?noteVersionId=15793502)

### 40. Google Colab에서 Antigravity CLI 살펴보기

공식 글은 Colab에서 Antigravity CLI로 노트북과 코드를 다루는 흐름을 소개한다. 샘플 CSV를 쓴 노트북에서 에이전트가 바꾼 셀을 검토하고 처음부터 다시 실행해 결과를 확인해 보자.

[원본](https://medium.com/google-colab/antigravity-cli-now-works-in-google-colab-f72fc4d45d52) · [공개 요약](https://readray.ai/digest/12411746/16366025?noteVersionId=15775883)

## 교사 개발자·안전·수업 설계 (5개)

성취기준, 질문, 평가 증거와 개인정보 보호를 개발 과정에 함께 넣는 사례다. 가상 학생 데이터만 사용해 수업 챗봇을 만들고 교사가 답변·평가 기준·출처를 검사해 보자.

### 4. Korean Law MCP로 법령 원문과 인용 대조하기

법제처의 법령·판례·행정규칙 검색을 AI에서 사용할 수 있게 연결한 프로젝트다. 교육 관련 법령을 예제로 조문, 시행일, 원문 링크를 대조하되 실제 법률 판단은 공식 원문과 전문가 확인에 맡기자.

[원본](https://github.com/chrisryugj/korean-law-mcp) · [공개 요약](https://readray.ai/digest/12487379/16448813?noteVersionId=15865389)

### 7. 학생에게 정답 대신 질문을 건네는 수업 챗봇

교사 인터뷰와 성취기준을 바탕으로 학생의 추론을 이끄는 질문과 힌트 지시문을 만드는 스킬이다. 가상 학생의 오답을 넣어 정답을 바로 알려 주지 않고 다음 생각을 이끌어 내는지 검토해 보자.

[원본](https://github.com/pblsketch/designing-learning-chatbots) · [공개 요약](https://readray.ai/digest/12478532/16439661?noteVersionId=15855782)

### 9. School Vibe Guard로 교육 웹앱 안전 점검하기

교사가 만든 교육 웹앱의 기획과 코드에서 개인정보 및 보안 문제를 찾아보는 MCP 도구다. 가상 학생 데이터로 검사를 실행하고 API 키·외부 전송·접근 권한은 사람이 추가 검토하자.

[원본](https://github.com/BRT-cloud/school-vibe-guard-mcp) · [공개 요약](https://readray.ai/digest/12475246/16435790?noteVersionId=15851436)

### 22. Preimage로 수학 문항과 교재 대조하기

시험 문항과 교재 PDF를 비교해 비슷한 문제와 출처 후보를 찾는 도구다. 교사가 후보의 조건과 풀이 구조를 직접 확인하며 단순한 표현 유사성과 같은 유형의 문항을 구분해 볼 수 있다.

[원본](https://github.com/jiwonMe/preimage) · [공개 요약](https://readray.ai/digest/12451839/16410214?noteVersionId=15823647)

### 39. K-Teacher Skills로 평가 기준부터 설계하기

학생이 목표에 도달했음을 무엇으로 확인할지 먼저 정하고 그에 맞춰 활동을 설계하는 교사용 스킬 모음이다. 데이터 시각화 수업이라면 차트를 고른 이유를 설명할 수 있는지부터 평가 기준으로 잡아 보자.

[원본](https://github.com/pblsketch/k-teacher-skills) · [공개 요약](https://readray.ai/digest/12414153/16368776?noteVersionId=15778824)

## 문서·데이터·음성 생산성 (4개)

문서의 형식과 데이터 처리, 음성 기록을 반복 가능한 작업으로 만든다. 공개 데이터와 가상 회의록으로 문서 템플릿을 채운 뒤 숫자·서식·내용을 원자료와 비교해 보자.

### 14. Typst로 재사용할 문서 양식 만들기

Typst는 마크업 기반 조판 시스템으로, 증분 컴파일과 문서 서식 규칙을 활용할 수 있다. 제목, 본문, 표의 규칙을 한 번 정해 같은 양식의 실습지에 적용해 보자.

[원본](https://github.com/typst/typst) · [공개 요약](https://readray.ai/digest/12461842/16421265?noteVersionId=15835704)

### 19. 두킷으로 엑셀의 반복 작업 줄이기

엑셀에서 견적서 항목을 구조화하거나 데이터를 정리하는 추가 기능을 시연한다. 가상의 견적서로 숫자 인식, 중복 제거, 합계 계산 결과를 원본과 한 줄씩 대조해 보자.

[원본](https://www.youtube.com/watch?v=yZqbmc_fxgM) · [공개 요약](https://readray.ai/digest/12454703/16413408?noteVersionId=15827002)

### 30. 한국어 음성 인식 모델을 비교하는 법

공개 음성 인식 모델의 한국어 받아쓰기 사례를 다룬다. 조용한 녹음과 주변 소음이 있는 녹음에서 고유명사, 숫자, 띄어쓰기가 얼마나 정확히 남는지 비교해 보자.

[원본](https://www.youtube.com/watch?v=hAYKLC6L5Og) · [공개 요약](https://readray.ai/digest/12432566/16389191?noteVersionId=15800827)

### 38. 한글고수로 HWPX 양식 작성과 점검하기

한글 보고서나 안내문에 표와 도형을 넣고 문장과 수치를 확인하는 도구다. 가상의 학교 행사 안내문을 만든 뒤 날짜, 표, 페이지 구성이 한글에서 의도대로 보이는지 점검해 볼 수 있다.

[원본](https://github.com/yoorrard/hangeul-gosu) · [공개 요약](https://readray.ai/digest/12414201/16368835?noteVersionId=15778892)

## 검색·영상·3D 제작 (5개)

검색에 잘 드러나는 콘텐츠, 영상 장면 분석, 3D 자산과 동선을 설계하는 도구를 살핀다. 직접 만든 짧은 콘텐츠를 분석하여 장면·설명·카메라 동선을 하나씩 정하고 개선해 보자.

### 15. rea-video로 영상의 장면 구성 읽기

영상을 장면 단위로 나눠 촬영 화면, 생성 이미지, 코드 애니메이션 같은 제작 방식을 기록한다. 수업 홍보 영상의 도입과 전환을 분석한 뒤 자기 소재로 새 콘티를 그려 보는 데 활용할 수 있다.

[원본](https://github.com/JuneYaooo/rea-video) · [공개 요약](https://readray.ai/digest/12460734/16420082?noteVersionId=15834368)

### 16. OpenAEO로 웹페이지의 설명 점검하기

OpenAEO는 AI 검색 엔진 최적화(AEO)를 위한 오픈소스 도구로 웹 콘텐츠를 진단하고 개선할 점을 제시한다. 직접 만든 사이트의 자주 묻는 질문, 명확한 제목, 근거 링크를 확인해 보자.

[원본](https://github.com/wespreadjam/openaeo) · [공개 요약](https://readray.ai/digest/12460638/16419964?noteVersionId=15834247)

### 17. Hunyuan3D 2.0으로 3D 에셋 이해하기

Hunyuan3D 2.0은 형상 생성과 텍스처 합성을 나눠 고해상도 3D 에셋을 만드는 프로젝트다. 직접 만든 단순한 3D 물체를 예로 형상과 표면 재질이 각각 어떻게 표현되는지 살펴보자.

[원본](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) · [공개 요약](https://readray.ai/digest/12455799/16414586?noteVersionId=15828262)

### 34. Forma에서 AI와 3D 도구를 연결하는 방식 보기

소개 글은 Forma가 MCP를 통해 AI 에이전트에 3D 장면을 다루는 기능을 제공하는 방식을 설명한다. 카메라 위치와 물체 좌표를 다르게 요청하고 두 결과를 비교하는 실습으로 확장할 수 있다.

[원본](https://explainx.ai/blog/forma-rust-headless-blender-replacement-mcp-3d-agents-github-december-2026) · [공개 요약](https://readray.ai/digest/12416493/16371314?noteVersionId=15781523)

### 36. Splat Walkthrough로 3D 장면의 카메라 움직임 만들기

공간을 여러 점으로 표현한 가우시안 스플랫을 바탕으로 이동 경로와 초점을 정해 영상을 만드는 도구다. 같은 장면에서 카메라 속도와 시선만 바꿔 공간이 어떻게 달리 느껴지는지 비교할 수 있다.

[원본](https://github.com/michaelrubloff/splat-walkthrough) · [공개 요약](https://readray.ai/digest/12414669/16369348?noteVersionId=15779434)

## 복사용 링크 표

| 분류 | 주제 | 제목 | 원본 링크 | 공개 요약 링크 |
|---|---|---|---|---|
| 기억·지식·작업 환경 | 파일 관리 | 1. Rustyfiles로 파일 탐색과 정리 속도 비교하기 | https://github.com/gelenmedya/rustyfiles | https://readray.ai/digest/12488697/16450354?noteVersionId=15867086 |
| 기억·지식·작업 환경 | 지식 관리 | 2. OpenKnowledge로 AI와 마크다운 지식베이스 만들기 | https://github.com/inkeep/open-knowledge | https://readray.ai/digest/12488691/16450348?noteVersionId=15867078 |
| 기억·지식·작업 환경 | 지속적 기억 | 3. Obsidian Second Brain으로 에이전트의 기억 남기기 | https://github.com/eugeniughelbur/obsidian-second-brain | https://readray.ai/digest/12488680/16450336?noteVersionId=15867065 |
| 교사 개발자·안전·수업 설계 | 법령 검색과 출처 검증 | 4. Korean Law MCP로 법령 원문과 인용 대조하기 | https://github.com/chrisryugj/korean-law-mcp | https://readray.ai/digest/12487379/16448813?noteVersionId=15865389 |
| AI 에이전트와 팀 운영 | 에이전트 운영 | 5. Musemation으로 에이전트의 작업 범위 정하기 | https://github.com/remorser58/Musemation | https://readray.ai/digest/12487331/16448781?noteVersionId=15865356 |
| 코딩·스킬·비용 검증 | 비용·반복 작업 검증 | 6. TokenEconomizer로 코딩 에이전트의 토큰 낭비 줄이기 | https://github.com/microsoft/TokenEconomizer | https://readray.ai/digest/12485162/16446443?noteVersionId=15862914 |
| 교사 개발자·안전·수업 설계 | 질문·단계별 힌트 | 7. 학생에게 정답 대신 질문을 건네는 수업 챗봇 | https://github.com/pblsketch/designing-learning-chatbots | https://readray.ai/digest/12478532/16439661?noteVersionId=15855782 |
| 기억·지식·작업 환경 | 저전력 정보 화면 | 8. 전자책 리더를 E-Ink 정보 대시보드로 활용하기 | https://github.com/jayjung1230-dot/Epub_WhetherForecast | https://readray.ai/digest/12475316/16435873?noteVersionId=15851531 |
| 교사 개발자·안전·수업 설계 | 개인정보·코드 검토 | 9. School Vibe Guard로 교육 웹앱 안전 점검하기 | https://github.com/BRT-cloud/school-vibe-guard-mcp | https://readray.ai/digest/12475246/16435790?noteVersionId=15851436 |
| AI 에이전트와 팀 운영 | 프로젝트 공유·협업 | 10. 12월 12일 세미나에서 서비스 개발과 에이전트 협업 살펴보기 | https://www.youtube.com/watch?v=jDCehErIZ8g | https://readray.ai/digest/12475041/16435554?noteVersionId=15851161 |
| 코딩·스킬·비용 검증 | 재사용 스킬 | 11. Gemini DemoLab에서 조사와 화면 설계 스킬 분리하기 | https://github.com/google-gemini/demolab | https://readray.ai/digest/12470620/16430926?noteVersionId=15846405 |
| AI 에이전트와 팀 운영 | 세션·승인 | 12. muse-korea 소개에서 국내 서비스 로그인 구조 이해하기 | https://digitalbourgeois.tistory.com/m/5043 | https://readray.ai/digest/12469639/16429763?noteVersionId=15845134 |
| AI 에이전트와 팀 운영 | 다중 AI 검토 | 13. Agent Office에서 여러 AI의 교차 검토 살펴보기 | https://github.com/cheng80/agent-office-releases | https://readray.ai/digest/12469520/16429642?noteVersionId=15845006 |
| 문서·데이터·음성 생산성 | 문서 조판 | 14. Typst로 재사용할 문서 양식 만들기 | https://github.com/typst/typst | https://readray.ai/digest/12461842/16421265?noteVersionId=15835704 |
| 검색·영상·3D 제작 | 영상 구성 | 15. rea-video로 영상의 장면 구성 읽기 | https://github.com/JuneYaooo/rea-video | https://readray.ai/digest/12460734/16420082?noteVersionId=15834368 |
| 검색·영상·3D 제작 | AI 검색 | 16. OpenAEO로 웹페이지의 설명 점검하기 | https://github.com/wespreadjam/openaeo | https://readray.ai/digest/12460638/16419964?noteVersionId=15834247 |
| 검색·영상·3D 제작 | 3D 생성 | 17. Hunyuan3D 2.0으로 3D 에셋 이해하기 | https://github.com/Tencent-Hunyuan/Hunyuan3D-2 | https://readray.ai/digest/12455799/16414586?noteVersionId=15828262 |
| AI 에이전트와 팀 운영 | 역할 분담 | 18. Orca 봇에 기획·검수·이미지 역할 맡기기 | https://www.youtube.com/watch?v=bMkqFsfll7s | https://readray.ai/digest/12454716/16413421?noteVersionId=15827017 |
| 문서·데이터·음성 생산성 | 스프레드시트 | 19. 두킷으로 엑셀의 반복 작업 줄이기 | https://www.youtube.com/watch?v=yZqbmc_fxgM | https://readray.ai/digest/12454703/16413408?noteVersionId=15827002 |
| AI 에이전트와 팀 운영 | 개인 비서 | 20. Hermes 업데이트로 보는 개인 AI 비서 | https://www.youtube.com/watch?v=lWkyfFLocbo | https://readray.ai/digest/12454651/16413350?noteVersionId=15826937 |
| AI 에이전트와 팀 운영 | 협업 도구 | 21. Google Workspace에 들어온 Gemini 에이전트 | https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace | https://readray.ai/digest/12451892/16410272?noteVersionId=15823706 |
| 교사 개발자·안전·수업 설계 | 문항 분석 | 22. Preimage로 수학 문항과 교재 대조하기 | https://github.com/jiwonMe/preimage | https://readray.ai/digest/12451839/16410214?noteVersionId=15823647 |
| AI 에이전트와 팀 운영 | 웹 작업 | 23. Muse에서 국내 웹서비스를 연결하는 사례 | https://github.com/oswarld/muse-korea | https://readray.ai/digest/12451828/16410201?noteVersionId=15823634 |
| AI 에이전트와 팀 운영 | 결과 검증 | 24. Hermes에서 역할별 봇과 수치 검사 설계하기 | https://www.youtube.com/watch?v=EiLKuSCh74Y | https://readray.ai/digest/12449558/16407761?noteVersionId=15820927 |
| 기억·지식·작업 환경 | 브라우저 자동화 | 25. ego lite에서 반복 웹 작업 맡기기 | https://www.youtube.com/watch?v=G72lXKwk8rM | https://readray.ai/digest/12445734/16403581?noteVersionId=15816397 |
| 코딩·스킬·비용 검증 | 재사용 지침 | 26. Gemini DemoLab에서 스킬 구성 살펴보기 | https://github.com/google-gemini/demolab | https://readray.ai/digest/12439580/16396655?noteVersionId=15808953 |
| 기억·지식·작업 환경 | 원격 지원 | 27. RustDesk로 원격 지원 환경 비교하기 | https://www.youtube.com/watch?v=n5ZVHOvDHPs | https://readray.ai/digest/12432851/16389523?noteVersionId=15801173 |
| 기억·지식·작업 환경 | 작업 분리 | 28. Orca 워크스페이스로 작업 단위 나누기 | https://www.youtube.com/watch?v=ApCiXR79taI | https://readray.ai/digest/12432668/16389317?noteVersionId=15800959 |
| 코딩·스킬·비용 검증 | 검증 설계 | 29. Claude API 재작성 사례에서 결과 비교 배우기 | https://www.youtube.com/watch?v=uRHw6TMUSvw | https://readray.ai/digest/12432616/16389251?noteVersionId=15800891 |
| 문서·데이터·음성 생산성 | 음성 인식 | 30. 한국어 음성 인식 모델을 비교하는 법 | https://www.youtube.com/watch?v=hAYKLC6L5Og | https://readray.ai/digest/12432566/16389191?noteVersionId=15800827 |
| 코딩·스킬·비용 검증 | 개발 환경 | 31. ECC로 코딩 에이전트의 작업 절차 정리하기 | https://github.com/affaan-m/ECC | https://readray.ai/digest/12426474/16382275?noteVersionId=15793502 |
| 기억·지식·작업 환경 | 상태 알림 | 32. 작업표시줄 마스코트로 AI 작업 상태 보기 | https://github.com/maker-KK/antigravity-mascot | https://readray.ai/digest/12420491/16375764?noteVersionId=15786397 |
| AI 에이전트와 팀 운영 | 로컬 작업 | 33. OpenWorker에서 로컬 에이전트 실행 살펴보기 | https://github.com/andrewyng/openworker | https://readray.ai/digest/12417486/16372451?noteVersionId=15782780 |
| 검색·영상·3D 제작 | 3D 편집 | 34. Forma에서 AI와 3D 도구를 연결하는 방식 보기 | https://explainx.ai/blog/forma-rust-headless-blender-replacement-mcp-3d-agents-github-december-2026 | https://readray.ai/digest/12416493/16371314?noteVersionId=15781523 |
| AI 에이전트와 팀 운영 | 도구 연결 | 35. Monid로 보는 에이전트 도구 연결 구조 | https://github.com/monid-ai/monid | https://readray.ai/digest/12414979/16369660?noteVersionId=15779761 |
| 검색·영상·3D 제작 | 3D 영상 | 36. Splat Walkthrough로 3D 장면의 카메라 움직임 만들기 | https://github.com/michaelrubloff/splat-walkthrough | https://readray.ai/digest/12414669/16369348?noteVersionId=15779434 |
| AI 에이전트와 팀 운영 | 모델 선택 | 37. oh-my-hermes로 실행과 검토 역할 나누기 | https://github.com/rlaope/oh-my-hermes | https://readray.ai/digest/12414537/16369193?noteVersionId=15779269 |
| 문서·데이터·음성 생산성 | 한글 문서 | 38. 한글고수로 HWPX 양식 작성과 점검하기 | https://github.com/yoorrard/hangeul-gosu | https://readray.ai/digest/12414201/16368835?noteVersionId=15778892 |
| 교사 개발자·안전·수업 설계 | 수업 설계 | 39. K-Teacher Skills로 평가 기준부터 설계하기 | https://github.com/pblsketch/k-teacher-skills | https://readray.ai/digest/12414153/16368776?noteVersionId=15778824 |
| 코딩·스킬·비용 검증 | 노트북 실습 | 40. Google Colab에서 Antigravity CLI 살펴보기 | https://medium.com/google-colab/antigravity-cli-now-works-in-google-colab-f72fc4d45d52 | https://readray.ai/digest/12411746/16366025?noteVersionId=15775883 |

## 용어 정리

| 용어 | 쉽게 이해하기 | 생활 속 예시 |
|---|---|---|---|
| AI 에이전트 | 목표를 받은 뒤 도구를 이용해 여러 단계를 수행하는 프로그램 | 자료 찾기 → 요약하기 → 결과 파일 만들기 |
| MCP | AI가 외부 도구나 자료를 공통 방식으로 사용하는 연결 규약 | 여러 전자기기에 맞는 공통 연결 단자 |
| CLI | 글자 명령으로 프로그램을 실행하는 화면 | 터미널에서 파일 목록을 요청하기 |
| API | 프로그램끼리 정해진 방식으로 자료나 기능을 요청하는 통로 | 식당 주문표처럼 메뉴와 요청 형식을 정해 전달하기 |
| 워크스페이스 | 한 프로젝트의 파일·설정·작업이 모이는 공간 | 수업별 준비물을 모아 둔 서랍 |
| 세션 | 인증하거나 작업 중이라는 상태를 이어 주는 정보 | 도서관 출입증으로 잠시 이용 상태 유지하기 |
| 권한 | 도구가 수행하거나 읽을 수 있는 범위 | 도서관 책을 읽는 권한과 대출 기록을 고치는 권한 구분하기 |
| 스킬 | 반복 업무를 처리할 규칙과 자료를 모아 재사용하는 묶음 | 매주 같은 방식으로 실습지를 제작하는 체크리스트 |
| 토큰 | 모델이 글을 처리하기 위해 나눈 작은 단위 | 문장을 여러 조각으로 끊어 계산하기 |
| 루프 가드 | 같은 실패를 무한히 반복하지 않도록 멈추는 규칙 | 문이 잠겨 있으면 계속 돌리지 말고 열쇠 확인하기 |
| 지식베이스 | 필요할 때 찾아볼 수 있게 정리된 지식 모음 | 수업 질문과 답변을 기록한 교과 노트 |
| 마크다운 | 텍스트 기호로 제목·강조·목록 등을 표현하는 문서 방식 | # 기호로 제목을 표시한 수업 안내문 |
| Git | 파일 변경 내용과 이전 상태를 기록하는 도구 | 초안·수정안·최종본을 차례로 남겨 비교하기 |
| WYSIWYG | 편집할 때 최종 결과와 비슷한 모습을 보는 방식 | 글꼴과 표가 편집 화면에 바로 표시되는 문서 작성 |
| E-Ink | 전력 소모를 줄이며 종이처럼 보이는 화면 기술 | 전자책을 정지된 페이지로 오래 읽기 |
| 성취기준 | 수업을 통해 학생이 무엇을 할 수 있어야 하는지 나타낸 기준 | 그래프를 만들고 선택한 이유를 설명하기 |
| 교차 검토 | 만든 결과를 다른 역할이나 사람이 독립적으로 검사하는 방식 | 친구가 작성한 보고서의 숫자와 출처를 따로 확인하기 |
| 개인정보 최소화 | 필요한 정보만 수집하고 불필요한 정보를 다루지 않는 원칙 | 실습 데이터에서 실제 학생 이름 대신 가상 이름 쓰기 |
| 조판 | 글과 그림, 표를 문서로 읽기 좋게 배치하는 일 | 시험지 제목·본문·여백을 일정하게 맞추기 |
| STT | 말소리를 문자로 변환하는 기술 | 회의 녹음을 받아써 회의록 초안 만들기 |
| AEO | 질문에 대한 답을 제공하는 시스템에서 콘텐츠가 이해되고 검색되도록 정리하는 접근 | 자주 묻는 질문에 짧고 명확한 답과 출처 붙이기 |
| Gaussian Splatting | 여러 3차원 점의 위치·색·크기로 장면을 표현하는 기술 | 여러 방향에서 본 교실 사진으로 공간 모습을 재구성하기 |
| HWPX | XML 기반의 한글 문서 파일 형식 | 학교 안내문 표와 문단을 편집 가능한 한글 문서로 저장하기 |
| 벤치마크 | 같은 과제를 정한 기준으로 시험해 비교하는 방법 | 두 프로그램에서 같은 100개 파일을 열고 시간을 비교하기 |
