---
title: "2026-12-12 · AI와 함께 일하는 법을 설계하다 · 릴리스 40건"
description: "12월 6일부터 12일까지 저장한 Readray 노트 40건을 다섯 가지 작업 영역으로 묶어, AI와 함께 일하는 방법을 설계하는 관점으로 정리했습니다."
tags:
  - curation
  - ai-trends
  - ai-agents
  - ai-education
created: "2026-12-12"
modified: "2026-12-12"
publish: true
cssclasses:
  - quick-note
---
# AI와 함께 일하는 법을 설계하다

**2026년 12월 12일 · 코너 속의 코너 · Readray 최신 노트 40선**

![AI 비서와 팀 운영, 코딩 검증, 브라우저 환경, 수업·문서·데이터, 검색·영상·3D 제작의 다섯 흐름을 연결한 Readray 노트 40선](./2026-12-12-ai-work-design-40-infographic.png)

12월 6일부터 12일까지 저장한 Readray 노트 40건을 모았다. AI 도구를 수업에 적용하려는 교사, 작은 앱을 만드는 개발자, 반복 작업을 줄이려는 학습자가 목적에 맞는 사례를 골라 읽을 수 있다.

## 이번 자료에서 보이는 흐름

- **AI에게 일을 맡길 때 검토 방법까지 설계한다.** Orca와 Hermes 자료에서는 역할을 나누는 방법이, Codex와 Claude Code 자료에서는 AI가 파일을 바꾸고 결과를 확인하는 과정이 드러난다. 결과물을 확인할 사람과 기준을 먼저 정하면 여러 도구를 써도 비교하기 쉽다.
- **수업 준비는 평가 증거에서 출발할 수 있다.** K-Teacher Skills로 학생이 보여 줄 결과를 정하고, Preimage로 문항 후보를 대조하거나, Typst·한글고수로 배포 양식을 만들 수 있다.
- **작업 내용을 작게 나누면 수정 범위도 분명해진다.** 워크스페이스의 파일, 영상의 장면, 3D의 카메라 동선처럼 수정하려는 단위를 정하고 한 번에 한 가지씩 바꿔 본다.

## AI 비서와 팀 운영

5·11·32번은 봇의 역할 분담을, 20·24·38번은 작업 환경과 검토 기록을 보여 준다. 반복 업무 하나를 골라 담당자, 결과물, 사람에게 돌아오는 지점을 한 장에 적어 보자.

### 5. Orca 봇에 기획·검수·이미지 역할 맡기기

Claude Code, Codex, Gemini를 연결하고 총괄, 교차 검수, 이미지 제작 역할을 나누는 시연이다. 같은 웹페이지를 맡기더라도 각 봇이 제출해야 할 결과를 따로 정해 보는 사례다.

[원본](https://www.youtube.com/watch?v=bMkqFsfll7s) · [공개 요약](https://readray.ai/digest/12454716/16413421?noteVersionId=15827017)

### 7. Hermes 업데이트로 보는 개인 AI 비서

영상은 모델 교체, 여러 기기에서의 작업 이어가기, 반복 업무 예약을 살핀다. 같은 알림을 두 환경에서 설정해 보고, 실행 기록과 실패 알림을 어디서 확인할 수 있는지 비교해 보자.

[원본](https://www.youtube.com/watch?v=lWkyfFLocbo) · [공개 요약](https://readray.ai/digest/12454651/16413350?noteVersionId=15826937)

### 8. Google Workspace에 들어온 Gemini 에이전트

Google은 Workspace 앱 사이의 여러 단계를 이어 처리하는 Gemini 에이전트와 특정 작업용 Minis를 소개한다. 회의록에서 할 일을 뽑고 구성원이 확인하는 흐름을 설계할 때 참고할 수 있다.

[원본](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · [영문 설정 링크](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace?hl=en) · [공개 요약](https://readray.ai/digest/12451892/16410272?noteVersionId=15823706)

### 10. Muse에서 국내 웹서비스를 연결하는 사례

국내 웹서비스를 에이전트에 연결하는 설정 사례를 모았다. 검색, 로그인, 제출을 각각 적어 보고 어느 단계에서 사람이 이어받을지 정하는 실습에 활용할 수 있다.

[원본](https://github.com/oswarld/muse-korea) · [공개 요약](https://readray.ai/digest/12451828/16410201?noteVersionId=15823634)

### 11. Hermes에서 역할별 봇과 수치 검사 설계하기

여러 봇이 서로 다른 관점에서 자료를 읽고, 제시한 숫자를 원자료와 대조하는 과정을 보여 준다. 공개 통계표를 두 봇에게 읽힌 뒤 값과 단위까지 서로 검토하게 해 볼 수 있다.

[원본](https://www.youtube.com/watch?v=EiLKuSCh74Y) · [공개 요약](https://readray.ai/digest/12449558/16407761?noteVersionId=15820927)

### 20. OpenWorker에서 로컬 에이전트 실행 살펴보기

데스크톱에서 사용할 모델을 선택하고 작업 도구를 연결하는 에이전트 앱과 개발 도구다. 파일 읽기와 수정 작업을 각각 요청해 보고 실행 전후 화면에 어떤 기록이 남는지 확인해 볼 수 있다.

[원본](https://github.com/andrewyng/openworker) · [공개 요약](https://readray.ai/digest/12417486/16372451?noteVersionId=15782780)

### 22. Monid로 보는 에이전트 도구 연결 구조

여러 제공업체의 API를 공통 연결 방식으로 제공하는 프로젝트다. 날씨 조회, 번역, 문서 변환처럼 서로 다른 도구의 입력, 반환 결과, 요금 단위를 표로 비교해 보자.

[원본](https://github.com/monid-ai/monid) · [공개 요약](https://readray.ai/digest/12414979/16369660?noteVersionId=15779761)

### 24. oh-my-hermes로 실행과 검토 역할 나누기

Hermes에서 작업 유형별 모델을 배정하고 실행 기록과 검증 결과를 남기는 방법을 제안한다. 같은 수정안을 만든 모델과 따로 검사한 모델의 결과를 얼마나 쉽게 대조할 수 있는지 살펴보자.

[원본](https://github.com/rlaope/oh-my-hermes) · [공개 요약](https://readray.ai/digest/12414537/16369193?noteVersionId=15779269)

### 32. Orca에서 Claude·Codex·Antigravity로 팀 구성하기

세 에이전트를 한 환경에서 운영하며 프로젝트를 나눠 맡기는 사례다. 코드 작성, 실행 확인, 변경점 요약을 나눈 뒤 다음 담당자가 이전 결과를 이어받기 쉬웠는지 확인해 보자.

[원본](https://www.youtube.com/watch?v=IoRV8nEj-2A) · [공개 요약](https://readray.ai/digest/12397115/16350521?noteVersionId=15759447)

### 38. OpenMausBot에서 봇별 작업 공간 살펴보기

에이전트마다 작업 환경, 기억, 연결 앱을 따로 두는 방식을 제안한다. 자료 찾기와 초안 작성 작업이 각자 어떤 파일을 보고 어디에 결과를 남기는지 그려 볼 수 있다.

[원본](https://github.com/milind-soni/OpenMausBot) · [공개 요약](https://readray.ai/digest/12393290/16346702?noteVersionId=15755339)

## 코딩 실습과 검증

Codex의 도구 호출에서 Claude API 사례의 결과 비교까지, 에이전트가 한 일을 확인하는 방법이 이어진다. Colab 실습이나 작은 앱을 만들 때 같은 입력으로 다시 실행할 수 있게 기록해 보자.

### 13. Gemini DemoLab에서 스킬 구성 살펴보기

Gemini 데모를 만들 때 쓴 스킬, 프롬프트, 스크립트를 공개한 저장소다. 조사나 화면 설계처럼 주기적으로 하는 일의 입력과 완료 조건을 문서로 남기는 방식을 볼 수 있다.

[원본](https://github.com/google-gemini/demolab) · [공개 요약](https://readray.ai/digest/12439580/16396655?noteVersionId=15808953)

### 16. Claude API 재작성 사례에서 결과 비교 배우기

영상은 Python에서 Rust로 옮긴 사례를 바탕으로 기존 시스템과 새 시스템에 같은 입력을 넣어 결과를 비교하는 방법을 설명한다. 작은 실습에서는 기존 채점기와 새 채점기에 같은 답안을 넣고 결과가 달라지는 사례를 찾을 수 있다.

[원본](https://www.youtube.com/watch?v=uRHw6TMUSvw) · [공개 요약](https://readray.ai/digest/12432616/16389251?noteVersionId=15800891)

### 18. ECC로 코딩 에이전트의 작업 절차 정리하기

코딩 에이전트에 계획, 구현, 검증 지침을 제공하는 스킬과 설정을 묶어 놓았다. 여러 프로젝트에서 매번 반복하는 테스트 절차를 골라 공통 지침으로 옮겨 볼 수 있다.

[원본](https://github.com/affaan-m/ECC) · [공개 요약](https://readray.ai/digest/12426474/16382275?noteVersionId=15793502)

### 27. Google Colab에서 Antigravity CLI 살펴보기

공식 글은 Colab에서 Antigravity CLI로 노트북과 코드를 다루는 흐름을 소개한다. 샘플 CSV를 쓴 노트북에서 에이전트가 바꾼 셀을 검토하고 처음부터 다시 실행해 결과를 확인해 보자.

[원본](https://medium.com/google-colab/antigravity-cli-now-works-in-google-colab-f72fc4d45d52) · [공개 요약](https://readray.ai/digest/12411746/16366025?noteVersionId=15775883)

### 30. Google Skills로 서비스별 작업 지침 찾아보기

Gemini API, BigQuery, GKE 등 Google 제품을 다루는 에이전트용 지침을 모은 저장소다. 수업에서 이미 쓰는 서비스 하나를 골라 공식 문서에서 확인할 항목을 정리하는 출발점이 된다.

[원본](https://github.com/google/skills) · [공개 요약](https://readray.ai/digest/12407050/16360828?noteVersionId=15770423)

### 31. Boris Cherny가 말하는 Claude Code 지시문 줄이기

Claude Code를 만들며 기본 지시를 덜어 내고 모델이 작업하는 방식을 관찰한 경험을 설명한다. 같은 과제에 긴 지시문과 짧은 지시문을 각각 써 보고 산출물과 수정 횟수를 비교해 보자.

[원본](https://www.youtube.com/watch?v=qyPCVqFUyDo) · [공개 요약](https://readray.ai/digest/12406766/16360475?noteVersionId=15770045)

### 33. Neon과 Antigravity로 앱을 기획하고 배포하기

작은 서비스의 요구를 정리하고 데이터베이스를 연결해 배포까지 진행하는 실습 영상이다. 학급 행사 목록처럼 부담이 작은 예제로 입력, 저장, 화면 표시가 배포 후에도 되는지 검토해 보자.

[원본](https://www.youtube.com/watch?v=ZkjN1v1nsKk) · [공개 요약](https://readray.ai/digest/12396702/16350115?noteVersionId=15759015)

### 34. Codex가 코드 수정과 실행을 이어 가는 원리

모델의 판단, 도구 호출, 파일 변경, 실행 결과가 어떻게 연결되는지 설명한다. 계산기 예제로 입력한 요청, 수정한 코드, 테스트 결과를 세 칸에 나눠 기록해 볼 수 있다.

[원본](https://www.youtube.com/watch?v=AsvlDbocZVE) · [공개 요약](https://readray.ai/digest/12396693/16350106?noteVersionId=15759004)

### 35. Matt Pocock이 제안하는 AI 시대의 설계 학습

기능의 경계, 프로젝트에서 쓰는 용어, 변경하기 쉬운 구조를 정하는 데 초점을 둔다. 작은 웹앱의 용어집을 먼저 만든 뒤 같은 용어가 화면과 코드에서 어떻게 쓰이는지 대조해 보자.

[원본](https://www.youtube.com/watch?v=T8ccKI9Wn2E) · [공개 요약](https://readray.ai/digest/12396651/16350052?noteVersionId=15758947)

### 40. Microsoft FreeHand에서 최소한의 실행 환경 살펴보기

짧은 기본 지침과 셸을 중심으로 모델이 작업 순서를 선택하게 하는 에이전트 실행 환경이다. 같은 코드 수정에 지침이 많은 설정과 적은 설정을 대입해 결과, 재시도, 비용을 비교하는 질문을 던진다.

[원본](https://github.com/microsoft/FreeHand) · [공개 요약](https://readray.ai/digest/12392045/16345367?noteVersionId=15753910)

## 브라우저와 작업 환경

브라우저 안에서 작업을 맡기는 도구, 일을 별도 폴더에 두는 도구, 다른 기기에서 상태를 보는 도구를 비교한다. 작업 중단 뒤 이전 결과를 찾는 데 몇 단계가 필요한지 직접 세어 볼 수 있다.

### 12. ego lite에서 반복 웹 작업 맡기기

화면과 웹페이지 구조를 읽어 입력이나 클릭 같은 작업을 수행하는 브라우저를 소개한다. 실습용 페이지에서 정보 찾기, 폼 채우기, 제출 전 확인을 단계별로 나눠 맡겨 보자.

[원본](https://www.youtube.com/watch?v=G72lXKwk8rM) · [공개 요약](https://readray.ai/digest/12445734/16403581?noteVersionId=15816397)

### 14. RustDesk로 원격 지원 환경 비교하기

다른 컴퓨터 화면을 보거나 조작하는 RustDesk의 사용 사례를 살펴본다. 원격 지원 대상 기기, 접속 승인, 연결 종료 절차를 사용 상황별로 비교해 볼 수 있다.

[원본](https://www.youtube.com/watch?v=n5ZVHOvDHPs) · [공개 요약](https://readray.ai/digest/12432851/16389523?noteVersionId=15801173)

### 15. Orca 워크스페이스로 작업 단위 나누기

Orca의 프로젝트와 워크스페이스를 처음 만드는 과정을 다룬다. 화면 문구 수정과 기능 추가를 서로 다른 Git 작업 폴더에서 진행해 바뀐 파일을 따로 검토해 보자.

[원본](https://www.youtube.com/watch?v=ApCiXR79taI) · [공개 요약](https://readray.ai/digest/12432668/16389317?noteVersionId=15800959)

### 19. 작업표시줄 마스코트로 AI 작업 상태 보기

Windows 작업표시줄의 캐릭터가 Antigravity나 Claude의 상태를 보여 주는 프로젝트다. 진행 중과 사용자 확인 대기를 어떤 표시로 구분하면 알아보기 쉬울지 살펴보자.

[원본](https://github.com/maker-KK/antigravity-mascot) · [공개 요약](https://readray.ai/digest/12420491/16375764?noteVersionId=15786397)

### 28. Aside와 Chrome 확장의 작업 환경 비교하기

제작사 글은 별도 AI 브라우저와 Chrome 확장 프로그램의 작업 방식 차이를 설명한다. 같은 공개 페이지 세 개를 정리하게 하고 탭 이동, 결과 확인, 작업 이어가기가 각각 어떤지 비교해 볼 수 있다.

[원본](https://aside.com/blog/aside-vs-claude-in-chrome) · [공개 요약](https://readray.ai/digest/12407730/16361580?noteVersionId=15771214)

### 36. Aside 2.0에서 탭·기록·에이전트 상태 따라가기

가로 탭, 에이전트 상태 표시, 여러 기기에서의 작업 이어가기 등 입문자가 자주 쓰는 화면을 보여 준다. 다른 자료를 열어도 작업 목표와 이전 결과를 다시 찾을 수 있는지 살펴보자.

[원본](https://www.youtube.com/watch?v=gnb-PTw288c) · [공개 요약](https://readray.ai/digest/12396621/16350026?noteVersionId=15758919)

### 37. Phonebox로 안드로이드 폰을 작업 패널로 쓰기

남는 안드로이드 폰에 PC 상태나 미디어 조작 버튼을 띄우는 프로젝트다. 실습에서는 자료 타이머, 화면 전환, 시스템 상태 가운데 꼭 필요한 기능만 골라 배치해 볼 수 있다.

[원본](https://github.com/ersinkoc/phonebox) · [공개 요약](https://readray.ai/digest/12393327/16346754?noteVersionId=15755393)

### 39. Homedroid로 안드로이드 폰을 작은 서버로 쓰기

오래된 안드로이드 기기에 사진 백업이나 미디어 공유 서비스를 설치하는 사례를 소개한다. 연습용 파일을 대상으로 기기의 용량, 발열, 전력 사용량을 적어 보며 운영 가능성을 판단해 볼 수 있다.

[원본](https://gitlog.kr/i/c1l7e) · [공개 요약](https://readray.ai/digest/12393252/16346669?noteVersionId=15755304)

## 수업·문서·데이터

수업 목표와 평가 기준을 정하는 데서 시작해 문제 출처 대조, 표 정리, 배포용 문서 제작으로 이어진다. 교사용 실습에서는 예제 데이터와 같은 양식을 써서 교정 전후를 비교해 보자.

### 1. Typst로 재사용할 문서 양식 만들기

텍스트로 문서의 구조와 서식을 정의하는 조판 도구다. 제목, 본문, 표의 규칙을 한 번 정해 두고 같은 양식의 실습지를 여러 장 만들어 볼 수 있다.

[원본](https://github.com/typst/typst) · [공개 요약](https://readray.ai/digest/12461842/16421265?noteVersionId=15835704)

### 6. 두킷으로 엑셀의 반복 작업 줄이기

엑셀에서 견적서 항목을 구조화하거나 데이터를 정리하는 추가 기능을 시연한다. 가상의 견적서로 숫자 인식, 중복 제거, 합계 계산 결과를 원본과 한 줄씩 대조해 보자.

[원본](https://www.youtube.com/watch?v=yZqbmc_fxgM) · [공개 요약](https://readray.ai/digest/12454703/16413408?noteVersionId=15827002)

### 9. Preimage로 수학 문항과 교재 대조하기

시험 문항과 교재 PDF를 비교해 비슷한 문제와 출처 후보를 찾는 도구다. 교사가 후보의 조건과 풀이 구조를 직접 확인하며 단순한 표현 유사성과 같은 유형의 문항을 구분해 볼 수 있다.

[원본](https://github.com/jiwonMe/preimage) · [공개 요약](https://readray.ai/digest/12451839/16410214?noteVersionId=15823647)

### 17. 한국어 음성 인식 모델을 비교하는 법

공개 음성 인식 모델의 한국어 받아쓰기 사례를 다룬다. 조용한 녹음과 주변 소음이 있는 녹음에서 고유명사, 숫자, 띄어쓰기가 얼마나 정확히 남는지 비교해 보자.

[원본](https://www.youtube.com/watch?v=hAYKLC6L5Og) · [공개 요약](https://readray.ai/digest/12432566/16389191?noteVersionId=15800827)

### 25. 한글고수로 HWPX 양식 작성과 점검하기

한글 보고서나 안내문에 표와 도형을 넣고 문장과 수치를 확인하는 도구다. 가상의 학교 행사 안내문을 만든 뒤 날짜, 표, 페이지 구성이 한글에서 의도대로 보이는지 점검해 볼 수 있다.

[원본](https://github.com/yoorrard/hangeul-gosu) · [공개 요약](https://readray.ai/digest/12414201/16368835?noteVersionId=15778892)

### 26. K-Teacher Skills로 평가 기준부터 설계하기

학생이 목표에 도달했음을 무엇으로 확인할지 먼저 정하고 그에 맞춰 활동을 설계하는 교사용 스킬 모음이다. 데이터 시각화 수업이라면 차트를 고른 이유를 설명할 수 있는지부터 평가 기준으로 잡아 보자.

[원본](https://github.com/pblsketch/k-teacher-skills) · [공개 요약](https://readray.ai/digest/12414153/16368776?noteVersionId=15778824)

### 29. Game-Anything으로 학습 개념을 게임 규칙에 옮기기

배울 개념을 규칙과 피드백이 있는 게임 활동으로 바꾸는 프로젝트다. 조건문을 퀴즈로 만들 때 선택에 따라 어떤 결과와 설명이 나와야 하는지 먼저 써 보자.

[원본](https://github.com/HKUDS/Game-Anything) · [공개 요약](https://readray.ai/digest/12407154/16360956?noteVersionId=15770556)

## 검색·영상·3D 제작

사이트 설명, 영상 장면, 3D 공간은 작업 단위를 작게 나눌 때 수정과 검토가 쉬워진다. 동아리 소개를 예로 들면 사이트에는 활동 요약을, 영상에는 보여 줄 장면을, 3D에는 카메라 동선을 먼저 정할 수 있다.

### 2. rea-video로 영상의 장면 구성 읽기

영상을 장면 단위로 나눠 촬영 화면, 생성 이미지, 코드 애니메이션 같은 제작 방식을 기록한다. 수업 홍보 영상의 도입과 전환을 분석한 뒤 자기 소재로 새 콘티를 그려 보는 데 활용할 수 있다.

[원본](https://github.com/JuneYaooo/rea-video) · [공개 요약](https://readray.ai/digest/12460734/16420082?noteVersionId=15834368)

### 3. OpenAEO로 웹페이지의 설명 점검하기

AI 검색에서 사이트의 내용을 어떤 단서로 파악할지 진단하는 도구다. 동아리 사이트에 대상, 활동, 문의처가 각 페이지에 분명히 적혀 있는지 살펴보자.

[원본](https://github.com/wespreadjam/openaeo) · [공개 요약](https://readray.ai/digest/12460638/16419964?noteVersionId=15834247)

### 4. Hunyuan3D 2.0으로 3D 에셋 이해하기

입력 이미지를 바탕으로 3D 모양을 만드는 단계와 표면 질감을 입히는 단계를 살펴볼 수 있다. 결과를 여러 각도에서 보며 형태와 질감 중 어느 쪽을 손봐야 할지 기록해 보자.

[원본](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) · [공개 요약](https://readray.ai/digest/12455799/16414586?noteVersionId=15828262)

### 21. Forma에서 AI와 3D 도구를 연결하는 방식 보기

소개 글은 Forma가 MCP를 통해 AI 에이전트에 3D 장면을 다루는 기능을 제공하는 방식을 설명한다. 카메라 위치와 물체 좌표를 다르게 요청하고 두 결과를 비교하는 실습으로 확장할 수 있다.

[원본](https://explainx.ai/blog/forma-rust-headless-blender-replacement-mcp-3d-agents-github-december-2026) · [공개 요약](https://readray.ai/digest/12416493/16371314?noteVersionId=15781523)

### 23. Splat Walkthrough로 3D 장면의 카메라 움직임 만들기

공간을 여러 점으로 표현한 가우시안 스플랫을 바탕으로 이동 경로와 초점을 정해 영상을 만드는 도구다. 같은 장면에서 카메라 속도와 시선만 바꿔 공간이 어떻게 달리 느껴지는지 비교할 수 있다.

[원본](https://github.com/michaelrubloff/splat-walkthrough) · [공개 요약](https://readray.ai/digest/12414669/16369348?noteVersionId=15779434)

## 복사용 링크 표

번호는 최신순으로 수집한 위치를 가리킨다. 원본은 실제 페이지의 제목·주소나 영상 ID를 확인했다. 공개 요약 40건은 로그아웃 상태에서 본문을 열어 확인했다. 별도 HTTP 상태 코드 검사는 DNS 오류가 발생했다.

| 카테고리 | 주제 | 제목 | 원본 링크 | 릴리스 공개 링크 | 원본 접속 상태 |
|---|---|---|---|---|---|
| AI 비서와 팀 운영 | 역할 분담 | 5. Orca 봇에 기획·검수·이미지 역할 맡기기 | [원본](https://www.youtube.com/watch?v=bMkqFsfll7s) | [공개 요약](https://readray.ai/digest/12454716/16413421?noteVersionId=15827017) | 브라우저 확인 |
| AI 비서와 팀 운영 | 개인 비서 | 7. Hermes 업데이트로 보는 개인 AI 비서 | [원본](https://www.youtube.com/watch?v=lWkyfFLocbo) | [공개 요약](https://readray.ai/digest/12454651/16413350?noteVersionId=15826937) | 브라우저 확인 |
| AI 비서와 팀 운영 | 협업 도구 | 8. Google Workspace에 들어온 Gemini 에이전트 | [원본](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) · [영문 설정 링크](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace?hl=en) | [공개 요약](https://readray.ai/digest/12451892/16410272?noteVersionId=15823706) | 브라우저 확인 |
| AI 비서와 팀 운영 | 웹 작업 | 10. Muse에서 국내 웹서비스를 연결하는 사례 | [원본](https://github.com/oswarld/muse-korea) | [공개 요약](https://readray.ai/digest/12451828/16410201?noteVersionId=15823634) | 브라우저 확인 |
| AI 비서와 팀 운영 | 결과 검증 | 11. Hermes에서 역할별 봇과 수치 검사 설계하기 | [원본](https://www.youtube.com/watch?v=EiLKuSCh74Y) | [공개 요약](https://readray.ai/digest/12449558/16407761?noteVersionId=15820927) | 브라우저 확인 |
| AI 비서와 팀 운영 | 로컬 작업 | 20. OpenWorker에서 로컬 에이전트 실행 살펴보기 | [원본](https://github.com/andrewyng/openworker) | [공개 요약](https://readray.ai/digest/12417486/16372451?noteVersionId=15782780) | 브라우저 확인 |
| AI 비서와 팀 운영 | 도구 연결 | 22. Monid로 보는 에이전트 도구 연결 구조 | [원본](https://github.com/monid-ai/monid) | [공개 요약](https://readray.ai/digest/12414979/16369660?noteVersionId=15779761) | 브라우저 확인 |
| AI 비서와 팀 운영 | 모델 선택 | 24. oh-my-hermes로 실행과 검토 역할 나누기 | [원본](https://github.com/rlaope/oh-my-hermes) | [공개 요약](https://readray.ai/digest/12414537/16369193?noteVersionId=15779269) | 브라우저 확인 |
| AI 비서와 팀 운영 | 모델 협업 | 32. Orca에서 Claude·Codex·Antigravity로 팀 구성하기 | [원본](https://www.youtube.com/watch?v=IoRV8nEj-2A) | [공개 요약](https://readray.ai/digest/12397115/16350521?noteVersionId=15759447) | 브라우저 확인 |
| AI 비서와 팀 운영 | 실행 공간 | 38. OpenMausBot에서 봇별 작업 공간 살펴보기 | [원본](https://github.com/milind-soni/OpenMausBot) | [공개 요약](https://readray.ai/digest/12393290/16346702?noteVersionId=15755339) | 브라우저 확인 |
| 코딩 실습과 검증 | 재사용 지침 | 13. Gemini DemoLab에서 스킬 구성 살펴보기 | [원본](https://github.com/google-gemini/demolab) | [공개 요약](https://readray.ai/digest/12439580/16396655?noteVersionId=15808953) | 브라우저 확인 |
| 코딩 실습과 검증 | 검증 설계 | 16. Claude API 재작성 사례에서 결과 비교 배우기 | [원본](https://www.youtube.com/watch?v=uRHw6TMUSvw) | [공개 요약](https://readray.ai/digest/12432616/16389251?noteVersionId=15800891) | 브라우저 확인 |
| 코딩 실습과 검증 | 개발 환경 | 18. ECC로 코딩 에이전트의 작업 절차 정리하기 | [원본](https://github.com/affaan-m/ECC) | [공개 요약](https://readray.ai/digest/12426474/16382275?noteVersionId=15793502) | 브라우저 확인 |
| 코딩 실습과 검증 | 노트북 실습 | 27. Google Colab에서 Antigravity CLI 살펴보기 | [원본](https://medium.com/google-colab/antigravity-cli-now-works-in-google-colab-f72fc4d45d52) | [공개 요약](https://readray.ai/digest/12411746/16366025?noteVersionId=15775883) | 브라우저 확인 |
| 코딩 실습과 검증 | 제품 스킬 | 30. Google Skills로 서비스별 작업 지침 찾아보기 | [원본](https://github.com/google/skills) | [공개 요약](https://readray.ai/digest/12407050/16360828?noteVersionId=15770423) | 브라우저 확인 |
| 코딩 실습과 검증 | 지시문 설계 | 31. Boris Cherny가 말하는 Claude Code 지시문 줄이기 | [원본](https://www.youtube.com/watch?v=qyPCVqFUyDo) | [공개 요약](https://readray.ai/digest/12406766/16360475?noteVersionId=15770045) | 브라우저 확인 |
| 코딩 실습과 검증 | 앱 개발 | 33. Neon과 Antigravity로 앱을 기획하고 배포하기 | [원본](https://www.youtube.com/watch?v=ZkjN1v1nsKk) | [공개 요약](https://readray.ai/digest/12396702/16350115?noteVersionId=15759015) | 브라우저 확인 |
| 코딩 실습과 검증 | 코딩 에이전트 | 34. Codex가 코드 수정과 실행을 이어 가는 원리 | [원본](https://www.youtube.com/watch?v=AsvlDbocZVE) | [공개 요약](https://readray.ai/digest/12396693/16350106?noteVersionId=15759004) | 브라우저 확인 |
| 코딩 실습과 검증 | 소프트웨어 설계 | 35. Matt Pocock이 제안하는 AI 시대의 설계 학습 | [원본](https://www.youtube.com/watch?v=T8ccKI9Wn2E) | [공개 요약](https://readray.ai/digest/12396651/16350052?noteVersionId=15758947) | 브라우저 확인 |
| 코딩 실습과 검증 | 에이전트 구조 | 40. Microsoft FreeHand에서 최소한의 실행 환경 살펴보기 | [원본](https://github.com/microsoft/FreeHand) | [공개 요약](https://readray.ai/digest/12392045/16345367?noteVersionId=15753910) | 브라우저 확인 |
| 브라우저와 작업 환경 | 브라우저 자동화 | 12. ego lite에서 반복 웹 작업 맡기기 | [원본](https://www.youtube.com/watch?v=G72lXKwk8rM) | [공개 요약](https://readray.ai/digest/12445734/16403581?noteVersionId=15816397) | 브라우저 확인 |
| 브라우저와 작업 환경 | 원격 지원 | 14. RustDesk로 원격 지원 환경 비교하기 | [원본](https://www.youtube.com/watch?v=n5ZVHOvDHPs) | [공개 요약](https://readray.ai/digest/12432851/16389523?noteVersionId=15801173) | 브라우저 확인 |
| 브라우저와 작업 환경 | 작업 분리 | 15. Orca 워크스페이스로 작업 단위 나누기 | [원본](https://www.youtube.com/watch?v=ApCiXR79taI) | [공개 요약](https://readray.ai/digest/12432668/16389317?noteVersionId=15800959) | 브라우저 확인 |
| 브라우저와 작업 환경 | 상태 알림 | 19. 작업표시줄 마스코트로 AI 작업 상태 보기 | [원본](https://github.com/maker-KK/antigravity-mascot) | [공개 요약](https://readray.ai/digest/12420491/16375764?noteVersionId=15786397) | 브라우저 확인 |
| 브라우저와 작업 환경 | 브라우저 환경 | 28. Aside와 Chrome 확장의 작업 환경 비교하기 | [원본](https://aside.com/blog/aside-vs-claude-in-chrome) | [공개 요약](https://readray.ai/digest/12407730/16361580?noteVersionId=15771214) | 브라우저 확인 |
| 브라우저와 작업 환경 | 브라우저 입문 | 36. Aside 2.0에서 탭·기록·에이전트 상태 따라가기 | [원본](https://www.youtube.com/watch?v=gnb-PTw288c) | [공개 요약](https://readray.ai/digest/12396621/16350026?noteVersionId=15758919) | 브라우저 확인 |
| 브라우저와 작업 환경 | 기기 재활용 | 37. Phonebox로 안드로이드 폰을 작업 패널로 쓰기 | [원본](https://github.com/ersinkoc/phonebox) | [공개 요약](https://readray.ai/digest/12393327/16346754?noteVersionId=15755393) | 브라우저 확인 |
| 브라우저와 작업 환경 | 자가 호스팅 | 39. Homedroid로 안드로이드 폰을 작은 서버로 쓰기 | [원본](https://gitlog.kr/i/c1l7e) | [공개 요약](https://readray.ai/digest/12393252/16346669?noteVersionId=15755304) | 브라우저 확인 |
| 수업·문서·데이터 | 문서 조판 | 1. Typst로 재사용할 문서 양식 만들기 | [원본](https://github.com/typst/typst) | [공개 요약](https://readray.ai/digest/12461842/16421265?noteVersionId=15835704) | 브라우저 확인 |
| 수업·문서·데이터 | 스프레드시트 | 6. 두킷으로 엑셀의 반복 작업 줄이기 | [원본](https://www.youtube.com/watch?v=yZqbmc_fxgM) | [공개 요약](https://readray.ai/digest/12454703/16413408?noteVersionId=15827002) | 브라우저 확인 |
| 수업·문서·데이터 | 문항 분석 | 9. Preimage로 수학 문항과 교재 대조하기 | [원본](https://github.com/jiwonMe/preimage) | [공개 요약](https://readray.ai/digest/12451839/16410214?noteVersionId=15823647) | 브라우저 확인 |
| 수업·문서·데이터 | 음성 인식 | 17. 한국어 음성 인식 모델을 비교하는 법 | [원본](https://www.youtube.com/watch?v=hAYKLC6L5Og) | [공개 요약](https://readray.ai/digest/12432566/16389191?noteVersionId=15800827) | 브라우저 확인 |
| 수업·문서·데이터 | 한글 문서 | 25. 한글고수로 HWPX 양식 작성과 점검하기 | [원본](https://github.com/yoorrard/hangeul-gosu) | [공개 요약](https://readray.ai/digest/12414201/16368835?noteVersionId=15778892) | 브라우저 확인 |
| 수업·문서·데이터 | 수업 설계 | 26. K-Teacher Skills로 평가 기준부터 설계하기 | [원본](https://github.com/pblsketch/k-teacher-skills) | [공개 요약](https://readray.ai/digest/12414153/16368776?noteVersionId=15778824) | 브라우저 확인 |
| 수업·문서·데이터 | 게임형 학습 | 29. Game-Anything으로 학습 개념을 게임 규칙에 옮기기 | [원본](https://github.com/HKUDS/Game-Anything) | [공개 요약](https://readray.ai/digest/12407154/16360956?noteVersionId=15770556) | 브라우저 확인 |
| 검색·영상·3D 제작 | 영상 구성 | 2. rea-video로 영상의 장면 구성 읽기 | [원본](https://github.com/JuneYaooo/rea-video) | [공개 요약](https://readray.ai/digest/12460734/16420082?noteVersionId=15834368) | 브라우저 확인 |
| 검색·영상·3D 제작 | AI 검색 | 3. OpenAEO로 웹페이지의 설명 점검하기 | [원본](https://github.com/wespreadjam/openaeo) | [공개 요약](https://readray.ai/digest/12460638/16419964?noteVersionId=15834247) | 브라우저 확인 |
| 검색·영상·3D 제작 | 3D 생성 | 4. Hunyuan3D 2.0으로 3D 에셋 이해하기 | [원본](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) | [공개 요약](https://readray.ai/digest/12455799/16414586?noteVersionId=15828262) | 브라우저 확인 |
| 검색·영상·3D 제작 | 3D 편집 | 21. Forma에서 AI와 3D 도구를 연결하는 방식 보기 | [원본](https://explainx.ai/blog/forma-rust-headless-blender-replacement-mcp-3d-agents-github-december-2026) | [공개 요약](https://readray.ai/digest/12416493/16371314?noteVersionId=15781523) | 브라우저 확인 |
| 검색·영상·3D 제작 | 3D 영상 | 23. Splat Walkthrough로 3D 장면의 카메라 움직임 만들기 | [원본](https://github.com/michaelrubloff/splat-walkthrough) | [공개 요약](https://readray.ai/digest/12414669/16369348?noteVersionId=15779434) | 브라우저 확인 |

## 용어 정리

| 용어 | 쉬운 뜻 | 예시 |
|---|---|---|
| AI 에이전트 | 목표를 받아 도구를 써서 여러 단계의 작업을 이어 가는 프로그램 | 회의록을 읽고 담당자별 할 일을 정리한다. |
| 하네스 | 모델이 파일을 읽고 도구를 쓰며 실행 결과를 받도록 연결하는 프로그램 | 코드 수정 요청을 받아 편집기를 열고 테스트 결과를 돌려준다. |
| 스킬 | 특정 일을 할 때 AI가 참고하는 재사용 가능한 지침 | 안내문을 쓸 때 날짜, 장소, 문의처를 확인하라는 작업 지침이다. |
| 워크스페이스 | 한 작업의 파일과 진행 내용을 모아 두는 공간 | 출석 화면과 통계 화면을 다른 폴더에서 수정한다. |
| Git 워크트리 | 한 저장소의 서로 다른 작업을 별도 폴더에 펼쳐 두는 Git 기능 | 한쪽에서 버그를 고치면서 다른 쪽에서 새 기능을 만들 수 있다. |
| CLI | 버튼 대신 글로 명령을 입력하는 방식 | 터미널에 명령을 써서 노트북의 작업 환경을 연다. |
| MCP | AI와 외부 도구가 기능과 데이터를 주고받는 공통 규격 | AI가 3D 편집기에 카메라를 이동하라고 요청한다. |
| API | 프로그램끼리 기능이나 데이터를 주고받는 약속 | 학급 웹페이지가 날씨 서비스에 오늘 기온을 요청한다. |
| 회귀 테스트 | 바꾼 뒤에도 기존 기능이 제대로 되는지 확인하는 시험 | 검색 기능을 추가한 뒤 기존 등록 버튼도 계속 동작하는지 확인한다. |
| 섀도잉 | 기존 시스템과 새 시스템에 같은 입력을 보내 결과를 비교하는 방법 | 기존 채점기와 새 채점기에 같은 답안을 넣고 점수가 다른지 찾는다. |
| HWPX | 한글 문서의 내용과 구조를 XML 기반으로 저장하는 파일 형식 | 학교 행사 안내문을 한글에서 열고 다시 편집할 수 있다. |
| AEO | AI 답변 시스템이 페이지의 주제와 내용을 이해하기 쉽게 정리하는 일 | 동아리 홈페이지에 대상, 신청 방법, 담당자 정보를 분명하게 적는다. |
| 가우시안 스플랫 | 크기와 색을 가진 많은 점을 모아 3D 장면을 표현하는 방식 | 교실을 촬영한 자료로 만들고 화면 속에서 카메라를 이동해 본다. |
| 자가 호스팅 | 서비스를 내 기기에 설치하고 직접 운영하는 방식 | 남는 기기에서 가족 사진 백업 서비스를 운영한다. |
