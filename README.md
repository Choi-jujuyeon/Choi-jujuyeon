# 최주연 · Frontend · PM

**문제를 정하고, 화면을 설계하고, 그 화면을 서버까지 이어 끝까지 동작하게 만든다.**

SSAFY 15기. 팀 프로젝트 다섯 개 중 네 개에서 PM을 맡았고, 네 개에서 화면 설계와 프론트엔드 구현을 함께 했다. 수상은 세 번이다.

<!-- 연락처(이메일 · 블로그 · 이력서 링크)를 이 줄 대신 적는다 -->

---

## 대표 프로젝트

| 프로젝트 | 무엇 | 내 역할 | 결과 | 영상 |
|---|---|---|---|---|
| [Ditto](https://github.com/Choi-jujuyeon/ditto-showcase) | 나를 본뜬 AI Twin이 소비자에게는 스킨케어를 골라 주고, 브랜드에게는 신제품 반응을 출시 전에 시험해 준다 | PM · UI/UX · Frontend | Pre-SKALA AI 해커톤 2026 최우수상 | [소개](https://youtu.be/bW6Mq6foTAg) |
| [PinGo](https://github.com/Choi-jujuyeon/PinGo) | GPS가 닿지 않는 지하철역 안에서 카메라 한 장면으로 위치를 찾고, 막히면 번역 자막이 붙는 영상 상담으로 넘어간다 | PM · UI/UX · Frontend | SSAFY 공통 프로젝트 우수상 | [시연](https://youtu.be/DzPUHR3tQJg) |
| [앞서가게](https://github.com/Choi-jujuyeon/apseogage) | 흩어진 가게 거래를 모아 12개월 현금흐름을 미리 계산하는 소상공인 AI CFO | Frontend · 인증 Backend · 기획 | SSAFY 특화 프로젝트(핀테크) 우수상 | [영상 포트폴리오](https://youtu.be/JTtsf94USYI) |
| [mairor](https://github.com/Choi-jujuyeon/mairor) | 메이크업 영상을 AI가 단계로 나누고, 하프미러 거울 속 얼굴 위에 바를 자리를 그려 주는 스마트 미러 | PM · UI/UX · Frontend | 스마트 미러 시제품 | [소개](https://youtu.be/NQyPt_pJyRs) |

---

## 직무별로 보기

### 프론트엔드

각 README의 **5. 기술적 도전**과 **6. 설계 결정과 검증**에 내가 직접 만든 부분만 모았다.

- [PinGo 5-1](https://github.com/Choi-jujuyeon/PinGo#5-1-끊기던-상담-연결을-끝까지-붙게-만들기) · 화면은 있는데 붙지 않던 WebRTC 상담 연결의 원인(SDP 8KB 버퍼, 알림 시점, 메시지 순서)을 찾아 끊겨도 다시 붙게 만들었다.
- [앞서가게 5-2](https://github.com/Choi-jujuyeon/apseogage#5-2-같은-사람의-다른-탭을-탈취로-오인하던-문제) · 같은 사람의 다른 탭을 토큰 탈취로 오인해 모든 세션을 끊던 문제를 찾아 고쳤다.
- [Ditto 5-1](https://github.com/Choi-jujuyeon/ditto-showcase#5-1-디자인-원본을-그대로-옮기고-그-위에-서버-값을-끼워-넣기) · 정적 디자인 22개 화면을 원본과 글자 단위로 같게 옮기고, 그 위에 서버 값을 끼워 넣었다.
- [mairor 5-1](https://github.com/Choi-jujuyeon/mairor#5-1-몇-분-걸리는-분석을-끊김-없이-보여-주기) · 몇 분 걸리는 AI 분석의 진행 상황을 SSE로 보여 주고, 연결이 끊기면 상태 조회로 이어 갔다.

### PM · PO

- [PM 케이스 스터디](pm-case-studies.md) · Ditto, PinGo, 앞서가게에서 문제를 무엇으로 정했고, 무엇을 뺐고, 무엇을 검증하지 못했는지 정리했다.

---

## 그 밖의 프로젝트

| 프로젝트 | 한 줄 | 내 역할 |
|---|---|---|
| 막써장 [FE](https://github.com/Choi-jujuyeon/magsseojang-fe) · [BE](https://github.com/Choi-jujuyeon/magsseojang-be) | 엉킨 생각을 LLM이 사실 · 해석 · 감정 · 걱정으로 나누고 질문 다섯 개로 따라간다 | PM · Backend |
| [SSAFY AI 대회 VQA](https://github.com/Choi-jujuyeon/ssafy-ai-vqa-competition) | Qwen3-VL LoRA 파인튜닝으로 Public 0.93180. 대회 뒤 검증셋 누수를 스스로 찾아 회고했다 | 개인 실험 |
| [CELEBDAY](https://github.com/Choi-jujuyeon/CelebDay) | 친구들이 토큰으로 생일 선물 금액을 채우고, 함께한 이름을 NFT로 남긴다 | UI/UX · Full-Stack |
| [느낌한조각](https://github.com/Choi-jujuyeon/OnePieceADay) | 하루의 감정 · 일기 · 할 일을 기록하고 감정 통계로 돌아본다 | UI/UX · Frontend |

---

## 주로 쓰는 기술

| 영역 | 기술 |
|---|---|
| Frontend | React · TypeScript · Vite · TanStack Query · Zustand · Next.js · Vue 3 |
| 실시간 · 연동 | WebRTC · WebSocket · SSE · openapi-typescript |
| 함께 다룬 백엔드 | Spring Boot(인증 · JWT) · FastAPI · PostgreSQL · MySQL |
| 일하는 방식 | Jira · GitLab · Claude Code(에이전트 규칙 · 자동 코드리뷰 봇) |
