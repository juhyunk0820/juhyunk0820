# Juhyun Kang (강주현)

**AI Engineer · FDE · AX** | 고객의 요구를 구현할 조건으로 바꾸고, AI의 답은 근거로 확인합니다

📍 Seoul, Korea · 🎓 세종대학교 컴퓨터공학과 (2019.03–2026.02, 졸업) · 📱 iOS / Android

---

## 👋 About Me

AI 기능을 만들고, 직접 운영하는 서버에 올리고, 결과를 수치로 확인하는 개발자입니다. 집 데스크탑을 홈 서버로 바꿔 배포와 복구를 자동화했고, 그 위에서 GraphRAG와 AI 주식 운용 시스템을 만들고 있습니다. 구현에는 Claude Code 같은 AI 코딩 도구를 함께 씁니다. 문제 정의와 배포 기준, 운영 반영은 직접 결정합니다.

AI가 업무를 처리한 뒤에도 사용자가 근거와 실행 결과를 확인할 수 있도록 설계합니다. 개인 프로젝트 [KIS AI Trading](https://github.com/juhyunk0820/kis-ai-trading)에서는 “지금 보이는 기사와 장전 AI가 읽은 기사가 같을까?”라는 질문에서 출발해 당시의 입력과 기사 판본을 연결했습니다. 외부 AI도 같은 주문 기록을 조회할 수 있도록 MCP 서버를 직접 구현했습니다.

AI 기반 실시간 교통안내 팀 프로젝트에서는 공공데이터포털 VDS 데이터의 수집·정제·DB 적재와 A* 알고리즘 구현을 경험했습니다. React, Flask REST API 연계와 LightGBM을 활용한 이 프로젝트로 캡스톤 디자인 우수상(2등)을 받았습니다.

React Native 프론트엔드 개발자로 AI 펫닥터와 Healing Sound를 개발했고, AI 펫닥터는 양대 스토어 출시와 후속 개선까지 이어갔습니다. AI 펫닥터에서는 8인 팀의 앱 프론트엔드를 단독 담당했으며, 백엔드와 AI 모델은 별도 담당자가 개발했습니다. 고객·백엔드·디자이너와 범위와 일정을 조율하고 PASS 본인인증, Toss Payments 결제, Firebase 알림과 SSE 응답 처리 등을 연동했습니다.

개인 프로젝트 Artiv에서는 Spring Boot로 작품별 접근 권한을 검사하는 API를 구현하고 계정을 바꿔 프론트엔드에서 검증했습니다.

### 🏅 Awards
- 🥈 **세종대학교 컴퓨터공학과 캡스톤 디자인 우수상 (2등)** — AI 기반 실시간 교통안내 시스템
- 🥉 **교내 창업시연대회 3등** — AI 페어링 앱 (데이팅 매칭 서비스)

### 💼 Key Experiences
- 📱 React Native 앱 **App Store / Play Store 정식 출시** 경험
- 🛠 **Expo / React Native CLI / EAS** 세 가지 환경 모두 실전 경험
- 🧩 BLE, 소셜 로그인(Apple/Kakao/Google), 결제(Toss Payments), 본인인증(PASS) 연동 경험
- 🔁 **GitHub Actions + Fastlane** 및 **EAS Build/Submit** 기반 CI/CD 구축 경험
- 🧮 A* 알고리즘 구현, 공공데이터포털 VDS 수집·정제·DB 인덱싱 경험

---

## 🚀 Featured Projects

### KIS AI Trading · AI가 읽은 기사부터 모의 주문의 체결까지

> **2026.11 – 현재 · 1인 기획·설계·개발·운영** · 한국투자증권 모의계좌

![Node.js](https://img.shields.io/badge/Node.js-236339?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-245F9F?style=flat-square&logo=typescript&logoColor=white) ![PostgreSQL + pgvector](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-335875?style=flat-square&logo=postgresql&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-16564E?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-146AB6?style=flat-square&logo=docker&logoColor=white)

- **[금융 온톨로지와 GraphRAG](https://juhyunkang-portfolio.notion.site/422595a00da98110be3ec4ec1bce4aff)** · PostgreSQL 지식 그래프에서 종목을 언급한 기사와 AI에 실제 전달한 판본을 구분했습니다.
- **[AX 업무 자동화](https://github.com/juhyunk0820/kis-ai-trading/blob/b8086a41d8c95385409f0c7e998528db083ae3e4/docs/ax-benchmark.md)** · 주문 경위와 보류 사유 등을 조사하는 합성 3문항의 근거 조회를 **12회에서 3회**로 줄였습니다. 내부 SQL은 12회에서 31회로 늘었습니다.
- **[직접 만든 MCP 서버](https://github.com/juhyunk0820/kis-ai-trading/blob/b8086a41d8c95385409f0c7e998528db083ae3e4/src/mcp.ts#L75-L185)** · 앱과 조회 로직을 공유하고 외부에는 읽기 도구 32개만 열었습니다. 채팅의 변경 요청은 앱에서 오너가 승인합니다.
- **[LLMOps](https://github.com/juhyunk0820/kis-ai-trading/blob/b8086a41d8c95385409f0c7e998528db083ae3e4/src/quality-experiment.ts#L176-L196)** · 새 모델이 이전에 맞힌 문항을 틀리거나 비용·응답 지연 기준을 넘으면 교체를 보류합니다.

[Notion 상세 사례](https://juhyunkang-portfolio.notion.site/422595a00da98110be3ec4ec1bce4aff) · [합성 계좌 데모](https://juhkang-lab.tail85afb5.ts.net/projects/kis-ai-trading) · [소스와 테스트](https://github.com/juhyunk0820/kis-ai-trading)

---

### AI 펫닥터 — 반려동물 건강상담 앱

> **대모산개발단 프리랜서 프로젝트 (2025.11–2026.04)** — 반려동물 건강상담·커머스·멤버십 앱. **8인 팀 중 앱 프론트엔드 단독 담당, 2026.03 양대 스토어 v2.0 출시 및 v2.0.6 개선.** 백엔드·AI 모델은 별도 담당자가 개발했습니다.

**Key Contributions**
- `결제 구조 개선` — AI 펫닥터에서 Apple 인앱결제 대신 **Toss Payments PG 결제**를 연동해 결제 구조를 변경하고, 수수료 **30% → 3%** 구조 확보
- `커머스·정기결제` — 구매·장바구니·결제 내역·취소와 멤버십 정기결제의 앱 흐름 구현, 카드 등록 절차·상태 표시 추가
- `PASS 본인인증` — 인증 여부·CI와 PetPass 등록 상태를 가입·로그인·정보 입력 흐름에 연동
- `상태 관리` — TanStack Query로 서버 데이터를, Zustand로 로그인·화면 상태를 관리
- `AI 보조 개발·검증` — Figma MCP와 화면별 테스트 프롬프트를 활용하고, 버튼 연타와 결제 완료 후 뒤로가기 오류를 직접 재현해 수정·재검증

**Tech Stack** `React Native` `TypeScript` `Expo` `React Query` `Zustand` `Toss Payments`

<a href="https://apps.apple.com/kr/app/id6484592134"><img src="https://img.shields.io/badge/App_Store-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a>
<a href="https://play.google.com/store/apps/details?id=com.anlicy.petdoctor"><img src="https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white" /></a>
<a href="https://juhyunkang-portfolio.notion.site/"><img src="https://img.shields.io/badge/📖_Portfolio-FF5722?style=for-the-badge" /></a>

> 📝 **코드는 클라이언트 소유 private 레포로 관리되므로 공개되지 않습니다. 포트폴리오 링크에서 상세 내용을 확인하실 수 있습니다.**

---

### Juhkang Lab — 스스로 복구하는 홈랩과 직접 만든 GraphRAG

> **2026.11 – 현재 · 1인 기획·인프라·보안·GraphRAG·웹** · 집 Windows 데스크탑 한 대에서 공개 운영 중

![Next.js 16](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-335875?style=flat-square&logo=postgresql&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-146AB6?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1F6FBF?style=flat-square&logo=githubactions&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-16564E?style=flat-square)

- **[Zero-Framework GraphRAG](https://github.com/juhyunk0820/lab/blob/main/docs/graphrag.md)** · 노드 8종·관계 10종 온톨로지부터 출발점 탐색, 근거 번호 검증까지 그래프 DB와 프레임워크 없이 구현했습니다. 의미 단절, 허브 노드 쏠림, 두 조건의 교집합, 근거 없는 문장을 각각 코드로 막았습니다.
- **[무포트 공개와 격리](https://github.com/juhyunk0820/lab/blob/main/docs/tailscale-funnel.md)** · 공유기 포트를 열지 않고 Tailscale Funnel로 HTTPS를 냅니다. 프로젝트마다 Compose, DB 볼륨, 배포 작업을 나눠 Lab을 멈춰도 KIS 거래 서버는 계속 돕니다.
- **[무결성 CI/CD와 자동 롤백](https://github.com/juhyunk0820/lab/blob/main/docs/delivery.md)** · `commit`·`imageId`·`sha256`이 모두 맞는 이미지만 받아 후보의 HTTP 응답을 확인한 뒤 교체하고, 실패하면 이전 이미지로 되돌립니다.
- **[HTTP 복구 감시기](https://github.com/juhyunk0820/lab/blob/main/ops/recovery/README.md)** · 응답이 멈춘 컨테이너만 재시작합니다. 이미지 ID, 라벨, 포트가 모두 맞을 때만 움직입니다.
- **AX 자동화** · KIS 운용 결과는 계좌 금액 없이 5분마다, 프로젝트 소개는 README의 바뀐 줄을 확인하고 승인하면 게시됩니다.

[사이트](https://juhkang-lab.tail85afb5.ts.net/) · [지식 그래프](https://juhkang-lab.tail85afb5.ts.net/projects/lab-graph) · [소스와 테스트](https://github.com/juhyunk0820/lab)

---

## 🛠 Tech Stack

### AI / Data & Backend

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge" alt="OpenAI API" />
<img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/PostgreSQL_·_pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL, pgvector" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />

RAG · GraphRAG · MCP · WebSocket · SQLite · Flask REST API · LightGBM (팀 프로젝트) · Spring Boot · A*

**Mobile / Frontend**
<br/>
<img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Expo-1B1F23?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />

**State Management & Data**
<br/>
<img src="https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" />
<img src="https://img.shields.io/badge/Zustand-2D3748?style=for-the-badge" />
<img src="https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white" />

**DevOps & Tools**
<br/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" />
<img src="https://img.shields.io/badge/Fastlane-00F200?style=for-the-badge&logo=fastlane&logoColor=white" />
<img src="https://img.shields.io/badge/EAS-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />

**Collaboration**
<br/>
<img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white" />
<img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white" />

---

## 📂 Projects

| Project | Description | Tech | Link |
|---------|-------------|------|------|
| **Juhkang Lab** | 스스로 복구하는 홈랩과 직접 만든 GraphRAG · **운영 중** | Next.js, PostgreSQL, OpenAI API, Docker | [Demo](https://juhkang-lab.tail85afb5.ts.net/) · [Repo](https://github.com/juhyunk0820/lab) |
| **KIS AI Trading** | 국내·미국 모의 운용의 AI 판단 근거 추적과 검증 | TypeScript, PostgreSQL, GraphRAG, MCP, LLMOps | [Repo](https://github.com/juhyunk0820/kis-ai-trading) · [Demo](https://juhkang-lab.tail85afb5.ts.net/projects/kis-ai-trading) |
| **아라드리서치** | 게임 패치 근거 검색 · 고정 질문 36개 중 상위 3개 문서에 정답 근거가 든 질문 **4개 → 36개** | Python, Cloudflare Workers, BM25, RAG | [Service](https://aradrsh.xyz/) |
| **AI 펫닥터** | 대모산개발단 프리랜서 · AI 기반 반려동물 건강상담 앱 · **스토어 정식 출시** | RN, TS, Toss Payments | [App Store](https://apps.apple.com/kr/app/id6484592134) · [Play Store](https://play.google.com/store/apps/details?id=com.anlicy.petdoctor) |
| **AI 기반 실시간 교통안내 시스템** | VDS 수집·정제·결측 보완·A* 구현 · **캡스톤 우수상(2등)** | React, Flask REST 연계, LightGBM, A* | [FE](https://github.com/AI-based-ETA/Capstone_Kakaomap) · [Org](https://github.com/AI-based-ETA) |
| **Healing Sound** | 대모산개발단 프리랜서 · Android 웰니스 디바이스 BLE 연동 앱 · 고객 시연 후 BLE PoC 납품 | RN, BLE, 로컬 DB | *private* |
| **Wit** | 여행 동행찾기 앱 · GitHub Actions + Fastlane CI/CD | RN, Expo, Zustand, React Query | [Repo](https://github.com/with-travel/FE-Wit-Cli) |
| **AI 페어링 앱** | AI 궁합 분석 데이팅 앱 · **창업시연대회 3등** | RN CLI, Redux, 네이티브 코드 | *private* |
| **항공 사고 조회 앱** | 기종·항공사·날짜 검색·필터링 앱 (별도 외주) | RN, React Query, Zustand | [Repo](https://github.com/InquiryingAccident/IA-FE) |
| **Malsami** | 세종대 자료 게시판 앱 확장 · 모바일 API 협업 · EAS Build/Submit | RN, Expo | *private* |
| **Match** | 테니스 대회 신청 앱 | RN, Expo | [Repo](https://github.com/Team-ServeItUp/FE-MatchExpo) |

---

## 📈 GitHub Stats

![juhyunk0820's GitHub stats](https://github-readme-stats.vercel.app/api?username=juhyunk0820&show_icons=true&theme=tokyonight&count_private=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=juhyunk0820&layout=compact&theme=tokyonight)

---

## 📫 Contact

- 📧 **Email** — kjh002899@gmail.com
- 📱 **Phone** — 010-9642-4868
- 📖 **Portfolio** — [포트폴리오](https://juhyunkang-portfolio.notion.site/)

---

<p align="center"><i>"동작하는 코드를 넘어, 사용자에게 도달하는 제품을 만듭니다."</i></p>
