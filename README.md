# Juhyun Kang (강주현)

**문제가 있는 곳까지 영역을 넓혀 가며 제품을 끝까지 만드는 개발자입니다.**

앱 화면을 만드는 일로 시작했고, 출시한 앱에서 서버 쪽 문제를 만나면서 백엔드를 익혔습니다. 지금은 24시간 도는 서버 위에서 AI가 판단하고, 그 판단을 기록하고 검증하는 운영 계층까지 직접 설계하고 있습니다. 도구와 환경이 빠르게 바뀌는 만큼, 새 방식을 실제 프로젝트에 넣어 보고 결과로 확인하는 것을 꾸준히 해 왔습니다.

세종대학교 컴퓨터공학과 졸업 (2019.03–2026.02) · Seoul, Korea

---

## 지금까지 걸어온 길

**2024 · 팀 프로젝트에서 문제를 기술로 푸는 법을 배웠습니다.**
캡스톤 프로젝트 AI 기반 실시간 교통안내 시스템에서 공공데이터포털 VDS 데이터를 수집·정제하고 결측을 보완했으며, A* 경로 탐색을 구현해 학과 캡스톤 디자인 우수상(2등)을 받았습니다. 창업팀에서 만든 AI 페어링 앱으로는 교내 창업시연대회 3등을 받았습니다.

**2025–2026 · 앱을 출시하고, 출시 뒤의 문제까지 책임졌습니다.**
대모산개발단 프리랜서 프론트엔드 개발자로 AI 펫닥터와 Healing Sound를 개발했습니다. AI 펫닥터는 8인 팀에서 앱 프론트엔드를 혼자 맡아 2026년 3월 양대 스토어에 v2.0을 출시하고 v2.0.6까지 개선했습니다. Apple 인앱결제 대신 Toss Payments PG 결제로 구조를 바꿔 수수료를 30%에서 3% 구조로 낮췄고, 결제 심사 소명도 직접 맡았습니다. 맡은 범위 밖이던 서버 쪽 문제도 풀었습니다. 외부 API 연동에서 나던 500 에러를 복구하고, 클라이언트와 서버의 API 형식과 타입을 맞췄습니다.

**2026.06–09 · 서버를 직접 설계했습니다.**
개인 프로젝트 Artiv에서 Spring Boot 백엔드와 Expo 앱을 함께 만들며, 작품별 접근 권한을 검사하는 API를 구현하고 계정을 바꿔 가며 검증했습니다.

**2026.11 · 주식 자동매매 v1, 데스크톱 앱 안에서 모든 것을 해결했습니다.**
Electron·React 화면과 Python 엔진, SQLite로 Windows 앱을 만들었습니다. 주문별 접수·부분 체결·잔량을 기록하고, 응답이 유실된 주문은 다시 보내지 않도록 막았습니다.

**2026.12 · v2, 앱을 서버와 여러 화면으로 다시 나눴습니다.**
v1의 경험을 바탕으로 [KIS AI Trading](https://github.com/juhyunk0820/kis-ai-trading)을 새로 설계했습니다. 홈 서버의 Docker 안에서 24시간 도는 Node.js(TypeScript) 서버와 PostgreSQL이 시세 수집, 신호 탐색, 전략 검증, 주문, 체결 대사를 맡고, Windows 앱과 웹은 같은 서버와 같은 원장을 봅니다. `main`에 병합되면 홈 서버가 새 이미지로 바꾸고, 실패하면 이전 이미지로 되돌립니다.

**2026.12 · 그 위에 AI 운영 계층을 올렸습니다.**
AI가 장 시작 전에 종목을 고르고, 1·5·20거래일 뒤 수익으로 자기 판단을 채점받으며, 성적이 나빠지면 서버 규칙이 매수를 줄이거나 멈춥니다. 앱 안의 AI 비서는 조회 도구 32개로 근거를 모아 답하고, 주문과 설정 변경은 사람이 확인 카드를 눌러야만 실행됩니다. 흩어진 기록의 연결을 한 곳에 정리한 데이터 이해 계층, 외부 AI가 같은 도구를 쓰도록 연 앱 전용 MCP 서버, 키워드와 임베딩 검색을 함께 쓰는 RAG 지식 저장소, 모든 AI 호출의 비용과 프롬프트 버전을 남기는 LLMOps 화면을 직접 설계하고 구현했습니다.

---

## 대표 프로젝트

### KIS AI Trading — AI가 판단하고, 서버가 지키는 개인 주식 운용 시스템

> 개인 프로젝트 · 2026.11 – 현재 · KIS 모의계좌로 매일 자동 운용 중

<a href="https://github.com/juhyunk0820/kis-ai-trading"><img src="https://raw.githubusercontent.com/juhyunk0820/kis-ai-trading/main/docs/screenshots/desk-ax.jpg" alt="운용 데스크와 AX 패널 (검증용 합성 계좌)" width="720" /></a>

<sub>화면은 외부에 접속하지 않는 검증용 합성 계좌로 찍었습니다.</sub>

- **AI의 판단을 서버 규칙 안에 둡니다.** 오너가 정한 위임 한도 안의 주문만 자동으로 나가고, 한도를 넘으면 제안 카드로 남습니다. DART 위험 공시가 있는 종목은 일정 기간 자동으로 사지 않습니다.
- **판단의 결과를 다시 판단에 넣습니다.** 지난 판단의 사후 수익이 다음 판단의 입력이 되고, 매주 40개 규칙 조합을 학습·검증 구간으로 나눠 시험해 기준을 넘는 것만 추천 전략으로 올리며, 기준에 못 미치면 스스로 강등합니다.
- **돈이 걸린 곳은 테스트로 확인합니다.** 주문 의도를 먼저 저장하고 보내며, 같은 주문이 두 번 나가지 않는지를 실제 PostgreSQL에서 동시 요청으로 시험합니다. 서버 테스트 203개가 `develop`과 `main`마다 돕니다.
- **AI를 쓰되, 방향은 제가 정합니다.** 무엇을 만들지, 구조와 화면을 어떻게 나눌지, 주문 안전 규칙을 어디에 둘지는 제가 설계하고, 구현 일부를 Claude Code에 작업 단위로 맡긴 뒤 서버 테스트와 CI로 결과를 확인했습니다. 이렇게 12월 3일부터 9일 동안 PR 84개를 병합했습니다.

실제 실전 계좌 주문은 아직 내 보지 않았습니다. 현재 상태와 남은 일은 [저장소 README](https://github.com/juhyunk0820/kis-ai-trading#지금-상태-2026-12-11)에 그대로 적어 두었습니다.

### AI 펫닥터 — 반려동물 건강상담 앱

> 대모산개발단 프리랜서 · 2025.11 – 2026.04 · 8인 팀 중 앱 프론트엔드 단독 담당

- 구매·장바구니·결제 내역·취소와 멤버십 정기결제 흐름을 구현하고, PASS 본인인증 결과를 가입·로그인 흐름에 연동했습니다.
- 실기기에서 채팅방을 나가면 AI 답변이 끊기는 문제를 재현해, SSE 응답을 끝까지 수신하도록 고쳤습니다.
- 버튼 연타, 결제 완료 후 뒤로 가기 같은 오류를 직접 재현해 수정하고 다시 검증했습니다.

<a href="https://apps.apple.com/kr/app/id6484592134"><img src="https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=app-store&logoColor=white" alt="App Store" /></a>
<a href="https://play.google.com/store/apps/details?id=com.anlicy.petdoctor"><img src="https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=google-play&logoColor=white" alt="Google Play" /></a>

<sub>코드는 클라이언트 소유 비공개 저장소에 있어 공개하지 않습니다. 자세한 내용은 포트폴리오에 정리했습니다.</sub>

### Juhkang Lab — 직접 운영하는 개인 랩 사이트

> 개인 프로젝트 · 2026.11 – 현재 · [저장소](https://github.com/juhyunk0820/lab)

Next.js와 PostgreSQL을 Docker Compose로 띄워 홈 서버에서 운영합니다. 개발과 운영 환경을 나누고, GitHub Actions의 빌드 결과와 후보 웹의 응답을 확인한 뒤 운영 버전을 바꾸며, 전환에 실패하면 이전 이미지로 되돌립니다. KIS AI Trading의 운용 요약도 이 사이트에서 공개합니다.

---

## 다른 프로젝트

| 프로젝트 | 내용 | 링크 |
|---|---|---|
| **AI 기반 실시간 교통안내 시스템** | VDS 수집·정제·결측 보완과 A* 구현, 캡스톤 우수상(2등) | [FE](https://github.com/AI-based-ETA/Capstone_Kakaomap) · [Org](https://github.com/AI-based-ETA) |
| **Healing Sound** | 대모산개발단 프리랜서, 웰니스 디바이스 BLE 연동 Android 앱, 고객 시연 후 BLE PoC 납품 | 비공개 |
| **Wit** | 여행 동행 찾기 앱, GitHub Actions와 Fastlane으로 배포 자동화 | [Repo](https://github.com/withtravel/FE-WitCli) |
| **AI 페어링 앱** | AI 궁합 분석 데이팅 앱, 교내 창업시연대회 3등 | 비공개 |
| **항공 사고 조회 앱** | 기종·항공사·날짜 검색과 필터링 앱 (별도 외주) | [Repo](https://github.com/InquiryingAccident/IA-FE) |
| **Malsami** | 세종대 자료 게시판 앱 확장, 모바일 API 협업과 EAS Build/Submit | 비공개 |
| **Match** | 테니스 대회 신청 앱 | [Repo](https://github.com/Team-ServeItUp/FE-MatchExpo) |

---

## 기술

쓰는 도구는 프로젝트가 필요로 하는 곳을 따라 넓어졌습니다.

**앱과 화면** · 스토어에 출시한 모바일 앱, Windows 데스크톱 앱과 웹
<br/>
<img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
<img src="https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Expo-1B1F23?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/React_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="React Query" />
<img src="https://img.shields.io/badge/Zustand-2D3748?style=flat-square" alt="Zustand" />

**서버와 데이터** · 24시간 도는 매매 서버, 권한 검사 API, 랩 사이트
<br/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />

**AI** · 함수 호출, 구조화 출력, RAG(pgvector), MCP 서버, 호출 기록과 비용 관리
<br/>
<img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API" />
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square" alt="MCP" />
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />

**배포와 운영** · 앱 스토어 배포 자동화부터 홈 서버 자동 배포와 되돌리기까지
<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Fastlane-00F200?style=flat-square&logo=fastlane&logoColor=black" alt="Fastlane" />
<img src="https://img.shields.io/badge/EAS-000020?style=flat-square&logo=expo&logoColor=white" alt="EAS" />
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />

---

## GitHub Stats

![juhyunk0820's GitHub stats](https://github-readme-stats.vercel.app/api?username=juhyunk0820&show_icons=true&theme=tokyonight&count_private=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=juhyunk0820&layout=compact&theme=tokyonight)

---

## Contact

- **Email** · kjh002899@gmail.com
- **Phone** · 010-9642-4868
- **Portfolio** · [juhyunkang-portfolio.notion.site](https://juhyunkang-portfolio.notion.site/)
