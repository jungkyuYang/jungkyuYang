<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="양정규 (Jungkyu Yang) — Frontend & Product Engineer" src="./assets/header-light.svg" width="100%" />
</picture>

<br/>

복잡한 비즈니스 흐름을 예측 가능한 UI와 안정적인 상태로 설계하는 **프론트엔드·프로덕트 엔지니어**입니다.  
실서비스 결제·운영 플랫폼(KONDA)과 AI 코딩 에이전트용 브라우저 디버깅 도구([ReproSnap](https://jungkyuyang.github.io/reprosnap/))를 만들고 있습니다.

---

### Core Stack

| 영역 | 주요 기술 |
| :--- | :--- |
| **Frontend** | `TypeScript` · `React` · `Next.js` · `JavaScript` · `Tailwind CSS` · `TanStack Query` · `Zustand` |
| **Backend & Data** | `Node.js` · `PostgreSQL` · `REST API` |
| **Quality & Platform** | `Playwright` · `Vitest` · `Chrome Extension (MV3)` · `GitHub Actions` |

---

### Selected Work

#### [ReproSnap](https://github.com/jungkyuYang/reprosnap) — 1-Click Browser Bug to Playwright & AI Context
- **문제**: QA·운영 중 버그가 발생할 때마다 콘솔 에러·네트워크 응답·클릭 단계를 수동으로 모아 AI 코딩 에이전트(Claude Code / Cursor)에 넘기는 반복 비용.
- **구현**: 최소 권한 Chrome MV3(`activeTab` + `chrome.scripting` `world: "MAIN"`, strict CSP 대응) · 2.5초 인과 트리거 체인 · JWT/토큰 자동 로컬 마스킹(`sanitizer.js`) · 실행 가능한 Playwright `.spec.ts` 및 로컬 에이전트 브릿지(`127.0.0.1:49210`) 출력.
- **링크**: [Chrome Web Store](https://chromewebstore.google.com/detail/reprosnap-%E2%80%94-bug-to-ai-age/elponamamiancmkbkmbaobllfbhmjccp) · [Overview](https://jungkyuyang.github.io/reprosnap/) · [Source Code (MIT)](https://github.com/jungkyuYang/reprosnap)

#### KONDA Platform (케이워크파트너스) — Frontend Engineer
- **역할**: 다날 KONDA 카드 발급·결제 흐름 및 내부 운영 어드민 프론트엔드 설계·구현·운영.
- **집중 영역**: TypeScript·Next.js·TanStack Query·Zustand 기반 상태 일관성 확보, 중복 요청·예외 케이스 방어, 실사용 피드백 기반 UX 개선.

---

### Links

- **Portfolio**: [jungkyu.dev](https://github.com/jungkyuYang/jungkyu.dev)
- **LinkedIn**: [linkedin.com/in/yangjungkyu](https://www.linkedin.com/in/yangjungkyu/)
- **Contact**: `didwjd8590412@gmail.com`
