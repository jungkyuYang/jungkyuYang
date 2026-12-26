<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="양정규 (Jungkyu Yang) — Frontend & Product Engineer" src="./assets/header-light.svg" width="100%" />
</picture>

<br/>

복잡한 비즈니스 흐름을 예측 가능한 UI와 안정적인 상태로 설계하는 **프론트엔드·프로덕트 엔지니어**입니다.  
결제·환전 무인 키오스크(KONDA)와 Chrome 웹 스토어 출시 도구([ReproSnap](https://chromewebstore.google.com/detail/reprosnap-%E2%80%94-bug-to-ai-age/elponamamiancmkbkmbaobllfbhmjccp))를 설계·구현·운영하고 있습니다.

---

### Core Stack

| 영역 | 주요 기술 |
| :--- | :--- |
| **Frontend** | `TypeScript` · `React` · `Next.js` · `JavaScript (ESM)` · `Tailwind CSS` · `TanStack Query` · `Zustand` · `Three.js (R3F)` |
| **Backend & Runtime** | `Node.js` · `Express` · `PostgreSQL` · `MySQL` · `WebSocket` · `Service Worker` · `AWS` |
| **Quality & Platform** | `Playwright` · `Vitest` · `Jest` · `node:test` · `Sentry` · `Chrome Extension (MV3)` · `GitHub Actions` · `Jenkins` |

---

### Selected Work

#### 케이워크파트너스 (2026.03 ~ 현재) — Frontend Developer
- **온라인 무인 환전 키오스크 (KONDA)**: 다날 API 흐름과 화면을 대조해 카드 재발급·충전 절차를 **7→6단계(약 14%)**로 단축. 보류·조회 복구 기준 재정의, 브라우저 기반 미들웨어 에러 시뮬레이터·Vitest 회귀 테스트로 안정화 이후 **거래 장애·금전·시재 사고 0건** 유지. Service Worker 사전 캐시(**6.68MB→0B**), FSD 구조화 및 점진적 JS→TS 전환. *(React · Vite · TypeScript · Zustand · TanStack Query · WebSocket)*
- **오프라인 무인 환전 키오스크**: React UI + Node.js 로컬 서버 + Windows EXE 전 과정 단독 구축. COEX 제84회 프랜차이즈 창업박람회 시연 및 TIPS 온누리상품권 키오스크(7개 언어) 확장.
- **테일러머신 공식 웹**: Next.js · Three.js(R3F) · next-intl(4개 언어) · NextAuth.js · React Hook Form · Zod 기반 3D 제품 뷰어 및 도입 문의 구축, 3D 키오스크 안내 영상 2편 적용.

#### 컬처메이커스 (2020.08 ~ 2022.06) — Frontend Developer *(산업기능요원 복무)*
- **ChallenZ ON 고객 경험 개선**: GA(Google Analytics) 기반 핵심 퍼널 이탈 구간 분석 및 화면 구조 개편으로 **전환율 약 20% 개선**.
- **결제·정산 백오피스**: 주문·정산 관리 화면 및 어드민 운영 기능 구축·유지보수.

#### [ReproSnap](https://github.com/jungkyuYang/reprosnap) — 1-Click Browser Bug to Playwright & AI Context
- **문제**: QA·운영 중 버그가 발생할 때마다 콘솔 에러·네트워크 응답·클릭 단계를 수동으로 모아 AI 코딩 에이전트(Claude Code / Cursor)에 넘기는 반복 비용.
- **구현**: 최소 권한 Chrome MV3(`activeTab` + `chrome.scripting` `world: "MAIN"`, strict CSP 대응) · `PerformanceResourceTiming` 소급 Rewind 캡처 · 2.5초 인과 트리거 체인 · 로컬 시크릿 마스킹(`sanitizer.js`) · 실행 가능한 Playwright `.spec.ts` 및 AI 디버깅 컨텍스트 출력 (`51KB 무의존성 · node:test 65/65 PASS`). *(`JavaScript (ESM)` · `Chrome MV3` · `Playwright` · `Node.js` · `node:test`)*
- **링크**: [Chrome Web Store (v0.3.6)](https://chromewebstore.google.com/detail/reprosnap-%E2%80%94-bug-to-ai-age/elponamamiancmkbkmbaobllfbhmjccp) · [Overview](https://jungkyuyang.github.io/reprosnap/) · [Source Code (MIT)](https://github.com/jungkyuYang/reprosnap)

#### Open Source & Engineering Labs
- **[Perplexity 공식 Node.js SDK PR #22](https://github.com/perplexityai/perplexity-node/pull/22)** *(병합 완료)*: TypeScript 타입 정의를 역추적해 공식 SDK README 스트리밍 응답 예제 오류 수정.
- **[Backend Visual Lab](https://github.com/jungkyuYang/backend-visual-lab)**: 6대 실전 백엔드 아키텍처 설계 가이드(쇼핑몰·결제·게임·토스급·채팅·티켓팅, ERD/SQL/패턴/Scale/DevOps) + 실제 Node.js·Hono·SQLite 8단계 장애 실습실 *(15종 인터랙티브 SVG · Strict TS/ESLint · 29개 통합 테스트)*.
- **[template-vite-fsd-react](https://github.com/jungkyuYang/template-vite-fsd-react)**: Vite + React 기반 Feature-Sliced Design(FSD) 아키텍처 스타터 및 엄격한 린트·커밋 컨벤션 템플릿.

---

### Links

- **Portfolio PDF (v2.1.0)**: [개발자 양정규_포트폴리오.pdf (Google Drive)](https://drive.google.com/file/d/1bmcLXYZ6U4fe5KPqvUmewyDf8eeAL4UG/view?usp=sharing)
- **LinkedIn**: [linkedin.com/in/yangjungkyu](https://www.linkedin.com/in/yangjungkyu/)
- **Contact**: `didwjd8590412@gmail.com`
