# txstack

여러 프로젝트에서 재사용할 수 있는 **범용 React 라이브러리 세트**. npm 에 개별 배포한다.

이 문서가 저장소의 출발점이다. **무엇을 만드는지 · 어디까지 왔는지 · 다음에 뭘 할 차례인지**가 여기 있다.

---

## 왜 만드는가

같은 UI 컴포넌트와 같은 axios 설정을 여러 프로젝트가
각자 복사해 쓰고 있었다. 고칠 일이 생기면 여러 번 고쳐야 하고, 복사본이 조금씩 달라졌다.

그래서 **공통분모만 뽑아 도메인 지식 없는 라이브러리로 분리**한다.
핵심 판정 기준은 하나다 — **네 번째 프로젝트가 그대로 설치해 쓸 수 있는가.**
못 쓴다면 그건 앱 코드지 라이브러리가 아니다.

## 6개 패키지

| 번호  | 패키지                | 한 줄 목적                                                   | React | 문서                                           |
| ----- | --------------------- | ------------------------------------------------------------ | ----- | ---------------------------------------------- |
| `001` | `@txstack/ui`         | Tx\* 컴포넌트. 쉬운 사용법, 쉬운 커스터마이징                | O     | [001_ui](001_ui/000_README.md)                 |
| `002` | `@txstack/route-meta` | 라우트를 메타데이터 트리로 선언 → 라우터·메뉴·현재위치       | O     | [002_route_meta](002_route_meta/000_README.md) |
| `003` | `@txstack/hooks`      | 의존 없는 범용 훅 + URL 쿼리를 상태처럼                      | O     | [003_hooks](003_hooks/000_README.md)           |
| `004` | `@txstack/axios`      | axios 래퍼. 인증·에러·봉투 정책을 주입받는다                 | **X** | [004_axios](004_axios/000_README.md)           |
| `012` | `@txstack/fns`        | 작은 함수 모음. 포맷 · 날짜 · 폼 · 전화번호 · 쿠키           | **X** | [012_fns](012_fns/000_README.md)               |
| `014` | `@txstack/dev-guide`  | 개발 기준. 스크립트 · 규칙 · 문서 프로세스 · 양식 (마크다운) | **X** | [014_dev_guide](014_dev_guide/000_README.md)   |

새 PC 에서 세팅하려면 [900_setup](900_setup.md) 을 본다.

### 경계 — 이게 흐려지면 라이브러리가 아니다

**의존 방향은 `ui → hooks` 하나뿐이다.**

```
       ui ──▶ hooks
  route-meta        axios        fns
   (서로 참조하지 않는다)
```

- `hooks` / `route-meta` / `axios` / `fns` 는 **서로를 import 하지 않는다.** 넷 다 독립 설치 가능해야 한다.
- `fns` 는 **lodash 에 있는 것을 만들지 않고**, 런타임 의존이 없다. `browser/` 밖의 진입점은 Node 에서 돈다.
- `axios` 는 **React 를 모른다.** 훅도 컨텍스트도 없다. Node 스크립트에서도 돌아가야 한다.
- **런타임 정책은 패키지가 정하지 않는다.** 토큰을 어디서 읽는지, 401 에 무엇을 할지,
  응답 봉투가 `{ body }` 인지 `{ data }` 인지는 전부 **옵션으로 주입받는다.**
- **앱 전역 타입·전역 변수에 의존하지 않는다.** `import.meta.env` 를 패키지가 직접 읽지 않는다.
- **무거운 선택적 의존(`ag-grid`, `react-day-picker`)은 서브패스로 분리한다.**
  루트 배럴을 import 한 소비자는 그것들을 설치하지 않아도 동작해야 한다.

---

## 현재 상태

**2026-08-27 — 저장소를 비우고 문서부터 다시 시작했다.**

이전 구현 전체(4개 패키지 소스 · Storybook · playground)와 git 커밋 53개는
**저장소 밖 번들**(`txstack-legacy.bundle`)에 보존되어 있다. 원격의 `legacy` 브랜치는 2026-11-17 에 지웠다.
**필요한 파일만 `git show legacy:<경로>` 로 꺼내 읽는다** — 받는 법은 [900_setup](900_setup.md) 3장.
원격 저장소(`github.com/code7004/txstack`)의 히스토리도 이때 리셋했다.

다시 시작한 이유는 코드가 나빠서가 아니라 **문서가 코드보다 앞서 나갔기 때문**이다.
직전 문서 체계는 1,800줄이었는데 실제 정리된 컴포넌트는 4개였다.
그래서 이번에는 **코드가 생긴 만큼만 문서가 자란다.**

| 영역          | 상태                                                                                                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 문서          | **완료** — 이 문서 + 패키지마다 한 폴더. 컴포넌트·API 마다 한 장이고 `000_README.md` 가 목차다                                                                                                                                   |
| 모노레포 설정 | **완료** — pnpm workspace · tsconfig · eslint · prettier · vitest · tsup                                                                                                                                                         |
| `axios`       | **완료** — 테스트 37개 통과. `apps/site` 의 `Example` 이 공개 API 를 실제로 부른다                                                                                                                                               |
| `hooks`       | **가져온 만큼 완료** — 테스트 28개 통과. `useUrlQuery` 는 `apps/site` 의 검색 화면이 쓴다. **원본 4개 중 2개만 왔다** — 나머지 둘은 쓸 자리가 생길 때 (아래 "아직 안 가져온 것")                                                 |
| `route-meta`  | **완료** — 테스트 25개 통과. `ui` 의 메뉴 컴포넌트와 이어 붙였고, **실사용 검증은 `apps/site` 가 한다**                                                                                                                          |
| `fns`         | **이식 완료**(2026-10-20) — 루트 + 그룹 진입점 13개. 함수마다 예제가 있고 테스트가 그 예제를 실행해 본다. 사이트 `API › fns` 가 첫 소비자 ([012_fns](012_fns/000_README.md))                                                     |
| `ui`          | **컴포넌트 50개 완료** — 목록·진행은 [001_ui](001_ui/000_README.md). 테스트 1,674개                                                                                                                                              |
| `apps/*`      | **storybook** — 컴포넌트 레퍼런스 + `소개/시작하기`(MDX) + `Recipes` 5종. **`site`** — 소개·검증용 사이트. 뼈대·내용·진짜 데이터까지 섰고 **배포(D)가 남았다** ([005_site](005_site.md)). `pnpm dev:storybook` · `pnpm dev:site` |
| 배포 도구     | **changesets 붙였다** — 다섯 패키지 모두 `0.1.0`. **husky 도 붙였다**(커밋할 때 포맷 자동 정리). commitlint 는 아직 (사람이 둘 이상 커밋할 때)                                                                                   |

`pnpm build` 가 **진입점 22개**(`ui` 3 · `hooks` 2 · `axios` 2 · `route-meta` 1 · `fns` 14)를
ESM + `.d.ts` 로 내고, `pnpm check`(lint · typecheck · test)가 통과한다.

### 배포 파일 검증

사이트와 Storybook 은 패키지 **소스**에 별칭을 걸어 쓴다. npm 에 올라갈 **파일**이 실제로 쓰이는지는
`pnpm build && pnpm verify:packages` 가 따로 본다 — `.tgz` 를 만들어 저장소 밖 소비자 앱에 설치한다.

| 소비자 앱     | 무엇을 쓰나                                                      | 보는 것                                                                                            |
| ------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `core-ui`     | `@txstack/ui` 루트 + `styles.css`. ag-grid · 달력 **설치 안 함** | 타입 검사 · 빌드 · 스타일이 실리는지 · **선택 peer 가 설치되지도, 번들에 끌려오지도 않는지**       |
| `ui-subpaths` | `/aggrid` · `/daypicker` + 선택 peer                             | 타입 검사(`skipLibCheck: false`) · 빌드 · ag-grid 가 번들에 들어오는지                             |
| `app`         | `route-meta` · `hooks` 두 진입점 · `react-router-dom`            | 타입 검사 · 빌드                                                                                   |
| `node-axios`  | `@txstack/axios` · `/singleton`. **React 설치 안 함**            | Node 에서 실제 실행 — 토큰 헤더 · 로그 가리기(URL 쿼리 포함) · `parseApiError` · 싱글턴            |
| `node-fns`    | `@txstack/fns` 루트 · 그룹 진입점. **React 설치 안 함**          | 타입 검사 · Node 에서 실제 실행 — `browser/` 진입점도 불러오기만으로는 `document` 를 안 건드리는지 |
| `react18`     | `core-ui` 를 React 18 로                                         | 타입 검사 · 빌드                                                                                   |
| `router6`     | `app` 을 react-router-dom 6 으로                                 | 타입 검사 · 빌드                                                                                   |

2026-10-15 결과: **여섯 모두 통과** — React 19.3.0 · 18.3.1, react-router-dom 7.18.3 · 6.30.6, Node 24.

**확인하지 못한 것**

- **CommonJS(`require`) 소비자는 지원하지 않는다.** 다섯 패키지 모두 `exports` 에 `import` 조건만 있다(ESM 전용)
- UI 소비자는 **빌드까지**다. 브라우저에서 띄워 동작을 보지 않았다(React 18 포함)
- React 18.0 ~ 18.2, react-router-dom 6.30 미만, Node 24 외의 버전, Next.js 같은 SSR 환경
- 실제 서비스에 적용하는 일은 이 검증과 별개다 — [006_adoption](006_adoption.md)

### 버전은 changesets 가 매긴다

구현이 0줄일 때는 안 넣었다 — 커밋 훅도 버전도 그때는 마찰만 된다. **붙이는 시점을
"첫 `export` 가 확정될 때" 로 잡아 두었고, 그때가 왔다.** 다섯 패키지 모두 `0.1.0` 이다.

```sh
pnpm changeset           # 무엇이 어떻게 바뀌었는지 적는다
pnpm changeset:version   # 쌓인 것을 모아 버전을 올리고 CHANGELOG 를 쓴다
pnpm release             # 빌드하고 배포한다 — 사용자가 명시적으로 요청할 때만
```

**커밋 메시지와 changeset 은 읽는 사람이 다르다.** 커밋은 "왜 그렇게 했나" 를 남기고
(이 저장소의 커밋이 유난히 긴 이유다), changeset 은 **소비자에게 무엇이 달라졌는지**를
남긴다. 자세한 것은 [.changeset/README.md](../.changeset/README.md).

아직 `0.x` 라 **`minor` 가 깨지는 변경도 담는다**(semver 가 그렇다). 그래도 깨지는 것은
`major` 로 적어 둔다 — `1.0.0` 이 되는 날 그 기록이 그대로 뜻을 갖는다.

**husky 는 붙였다 — 다만 포맷 때문이지 사람이 늘어서가 아니다.** `pnpm check` 에
`format:check` 가 없어서 prettier 미준수 파일이 **122개까지 조용히 쌓인 적이 있다.**
`check` 에 넣으면 작업 도중에 포맷 때문에 실패하므로, 커밋 시점에 스테이징된 파일만
자동으로 맞추는 쪽을 골랐다 (`.husky/pre-commit` → `lint-staged`).

전체 검사는 넣지 않았다. 테스트가 26초라 커밋마다 기다리면 훅을 끄게 된다 —
`lint` · `typecheck` · `test` 는 `pnpm check` 가 계속 갖는다.

**commitlint 는 아직이다.** 그건 여전히 **사람이 둘 이상 커밋하기 시작할 때** 붙인다.

## 다음 할 일

사용자 요청에 따른 **홈의 제품 설명·UI 시연 보완과 후속 검수 작업안**은
[008 · 프로젝트 검수와 사이트 개선 작업안](008_review_and_site_plan.md)에 정리했다.
008 반영 후 재검수와 다음 사이트 작업 기준은
[009 · 사이트 재검수와 후속 개선 작업안](009_site_followup_review.md)에 정리했다.
다음 사이트 작업은 009의 실행 환경 안내 수정부터 진행한다. 구현 진행 상태는 이 문서에서 관리한다.

- [x] **UI · 라우트 사용 편의 검수 반영**(2026-10-22, [reports/2026-10-22](reports/2026-10-22-ui-route-site-review.md)) —
      R1 홈 「입력과 폼」 · 「창과 피드백」에 결과/코드 탭(코드는 실물 파일을 `?raw` 로) 과 「컴포넌트가 맡는 것 / 앱이 하는 것」 ·
      R2 · R4 · R5 Getting Started 를 공통 준비(1~3) 뒤 **A. UI 로 첫 화면** · **B. 라우트와 메뉴** 두 갈래로 나누고, 홈에 두 갈래로 가는 한 줄.
      B 의 네 파일은 `scripts/verify-packages/route-start` 이고 사이트가 그 파일을 그대로 보인다 — **CI 가 새 앱에 설치해 타입 검사 · 빌드한다**
      (`pnpm verify:packages route-start`). 브라우저에서도 한 번 띄워 `/` → `/members`, 메뉴 · 경로가 함께 바뀌는 것을 확인했다 ·
      R3 홈 route 데모를 결과 → 코드 순서로(DOM 순서째) · R6 Footer 에 fns, 실습 문구에 쓰는 패키지를 명시.
      R7 route-meta 에 순수 함수 [`getBreadcrumbs(tree, pathname, basename?)`](002_route_meta/007_getBreadcrumbs.md) 를 공개하고
      `useBreadcrumbs` 를 그 위의 얇은 포장으로 — 홈 데모가 라우터 내부(`UNSAFE_LocationContext`) 대신 이것을 쓴다

Profile의 공개용 콘텐츠·화면 구성·대표 프로젝트 연결 계획은
[010 · Profile 구축 계획](<010 profile.md>)에서 구체화한다.
확정한 공개용 문구와 확인 내역은 [011 · Profile 공개용 콘텐츠 초안](011_profile_content.md)에 있고,
Profile 한 페이지(010 §8의 3단계)는 2026-10-15에 `apps/site/src/pages/Profile.tsx`로 구현했다. 내용은 `pages/profile/profile.ts`가 갖는다.
2026-11-30에 Projects 맨 위에 TxCasino 카드(공개 미리보기 링크)를 더했다 — 눈으로 확인할 수 있는 결과물이라서다.
iOS · Android 서비스가 열리면 그 카드에 링크를 더한다.

- [x] **홈 개편 1차**(2026-10-15) — 제목 "관리 화면과 서비스를 위한 React 라이브러리 (UI & ETC)", 주요 행동 `UI 둘러보기` · `시작하기`,
      첫 화면에 샘플 데이터로 동작하는 팀원 관리 데모(검색 · 필터 · 상태 표시 · 편집 창 · 저장 알림 · 로딩/빈 결과/오류 상태),
      기능군 다섯의 작은 실물, 토큰 · 다크 모드 체험(판에만 적용), 패키지 선택 표, 예제 · 시작하기 연결, 배경과 원칙 순.
      배포 전에는 홈에서 설치 명령을 복사하게 하지 않는다. "49" 숫자와 실행되지 않던 코드 발췌는 뺐다. 홈은 AG Grid · 외부 요청을 불러오지 않는다.
      **사용자 확인 대기** — 첫 화면만 보고 "무엇을 제공하고 어디서 시작하는가" 가 읽히는지
- [x] **홈 4.5 — 라우트 하나로 GNB · 사이드바**(2026-10-15) — 첫 화면에 한 줄로 알리고, UI 범위 다음에 시연 구역
      (`One route tree, both menus`). 왼쪽 코드는 오른쪽 화면이 쓰는 **같은 트리 객체를 글자로 옮긴 것**이고,
      메뉴는 `getNavRoutes`, 지금 화면은 `buildRouteObjects` + `matchRoutes` 로 찾는다(사이트 라우터 안이라 라우터를 더 두지 않는다).
      메뉴 추가 · 이름 변경 · 뷰어 전환에 코드 · GNB · 사이드바 · 경로 표시가 함께 바뀐다. 연결 코드와 Routing · Example 링크
- [x] **후속 A — HTTP 로그 마스킹**(2026-10-15) — `debug` 오류 로그가 오류 응답 본문을, 로그 URL 이 `?token=` 을 그대로
      내보내던 것을 테스트로 재현하고 고쳤다. 중첩 객체 · 배열 · JSON 문자열 · `URLSearchParams` · URL 쿼리까지 가리고, 원본 요청 · 응답과
      `onError` 의 오류는 바꾸지 않는다. 공개 옵션은 그대로다 — 범위와 한계는 [004_axios/003](004_axios/003_logging.md)
- [x] **후속 B — 배포 파일 설치 검증**(2026-10-15) — `pnpm build && pnpm verify:packages`. 네 패키지를 `pnpm pack` 으로 묶어
      저장소 밖 임시 폴더의 소비자 앱에 설치하고 타입 검사 · 빌드 · 실행을 돌린다(`scripts/verify-packages.mjs`, 앱은 `scripts/verify-packages/`).
      아래 "배포 파일 검증" 에 결과와 확인하지 못한 범위를 적었다
- [x] **후속 C — CI**(2026-10-15) — [`ci.yml`](../.github/workflows/ci.yml): 패키지 빌드 → `pnpm check` → `verify:packages`.
      PR 마다 돌고, [`pages.yml`](../.github/workflows/pages.yml) 이 배포 전에 불러 **통과해야만 빌드 · 배포한다.**
      main 푸시에는 직접 걸지 않아 같은 커밋에서 두 번 돌지 않는다. npm publish 는 넣지 않았다.
      PR 을 머지 전에 막으려면 GitHub 저장소 설정의 브랜치 보호에서 이 검사를 필수로 지정해야 한다(저장소 설정 — 사람이 한다)
- [x] **후속 D — 번들 · 폰트 · 딥링크**(2026-10-15) — 라우트의 화면을 **그 주소에 처음 들어올 때 받는다**
      (`apps/site/src/lib/page.ts` 의 `page()` = `React.lazy` + 소스 경로). 검색 색인은 화면 모듈 대신 그 경로의 소스 글자만 읽어
      정적 · 동적 import 중복 경고가 없어졌고, 목차는 본문 변화를 지켜보다 다시 읽고, 조각(`#…`) 이동은 자리가 생길 때까지 기다린다.
      폰트는 무효가 되던 CSS `@import` 를 `index.html` 의 `<link>` 로 옮겼다 — **배포된 사이트에는 Pretendard 가 적용되지 않고 있었다.**
      `/txstack/` 빌드 전 → 후 — 첫 번들(index) 805KB (gzip 251KB) → **303KB (gzip 99KB)**, JS 57개 → 111개.
      Home 이 받는 JS · CSS 2개 · 938KB (gzip 273KB) → 25개 · 635KB (gzip 187KB). 경고는 폰트 `@import` · 중복 import · 큰 청크 → 큰 청크 하나.
      남은 큰 청크는 ag-grid 자체(1.1MB)이고 표가 있는 화면에서만 받는다 — 한도를 올려 숨기지 않았다.
      빌드 미리보기에서 확인: 직접 링크 + 앵커(`/docs/guide/tables#4-…`)가 그 제목에 서고 목차가 채워진다 · 검색 섹션이 전 페이지에서
      나오고 아직 안 받은 화면으로도 그 자리에 간다 · Example 의 mock · 표 · 폰트 적용.
      **배포 후 확인**(`1ae0ecf`) — Pretendard 적용(`document.fonts.check` 참). Home 의 사이트 전송량(HTML · JS · CSS, 압축)은
      약 270KB → **176KB**, ag-grid 는 받지 않는다. 폰트는 CDN 에서 따로 **약 277KB**(CSS + 이 화면 글자에 필요한 조각 10개)를
      받는다 — 전에는 폰트가 아예 안 와서 없던 비용이다. `font-display: swap` 이라 글자를 막지 않고, 조각은 다른 화면과 다음 방문에 재사용된다.
      **404 폴백 평가** — 배포 사이트에서 `/` 와 `/storybook/` 은 200, **그 밖의 직접 링크 · 새로고침은 화면은 돌아오지만 HTTP 404** 다
      (`404.html` = `index.html`). 사람에게는 문제없지만 검색 엔진 · 링크 미리보기는 "없는 페이지" 로 본다.
      고치려면 주요 소개 페이지를 경로마다 HTML 로 내보내야 한다(사전 렌더링 + 공유 메타) — 008 대로 **별도 작업**으로 둔다
- [x] **라우트 트리에서 브레드크럼**(2026-10-22) — 기존 프로젝트의 회원 목록에 `TxBreadcrumb` 을 붙이며 나왔다.
      칸을 화면마다 손으로 적으면 `routeTree` 를 다시 쓰는 것이라 편한 것이 없다. 경계(`ui → hooks` 하나)를 지키려고 둘로 가른다 —
      데이터는 route-meta 의 [`useBreadcrumbs`](002_route_meta/006_useBreadcrumbs.md)(루트는 `meta.breadcrumb: false` 로 뺀다),
      그리기는 `TxBreadcrumb` 의 [`items` · `itemAs`](001_ui/042_TxBreadcrumb.md). 같은 주소가 겹치면 앞 칸을 남긴다(합의).
      **사용자 확인 대기** — Storybook `Layout/TxBreadcrumb › 목록으로 넘기기` · `Recipes/RouteMeta`
- [x] **도입 안내 정리**(2026-10-15, [008](008_review_and_site_plan.md) 6장) — Getting Started · Tutorial 을 **적힌 그대로** 새 Vite 앱
      (`create vite` react-ts — Vite 8 · TypeScript 6 · React 19)에서 따라 쳤다. 저장소 클론 · 빌드 · `.tgz` 설치 → 첫 화면(SignUp)의
      오류 표시 · 알림 → Tailwind 레이어 순서(`className` 우선, preflight 가 버튼을 지우지 않음) → Tutorial 의 다섯 파일 + 전체 코드
      (목록 · 주소의 검색 조건)까지 타입 검사 · 빌드 · 브라우저에서 돈다. 고친 것:
      Node 요구 버전(20 → **20.19 / 22.12 이상**, Vite 기준) · 네 패키지를 한 번에 설치하는 줄(Tutorial 이 넷을 다 쓴다) ·
      peer 표(ui 에 `react-dom`, hooks 는 `useUrlQuery` 만) · 표 · 달력의 "쓸 때만" 설치 명령과 진입점 · 문제 해결 두 줄(npm 404, 서브패스 모듈 없음).
      **ag-grid 는 `@35` 로 받게 했다** — 그냥 `pnpm add ag-grid-community ag-grid-react` 하면 지금 36 이 와서 peer(`^35`) 밖이다.
      36 에서도 기본 표는 떴지만 검증한 범위가 아니다. peer 를 넓힐지는 따로 정한다
- [x] **공유 메타데이터 · 직접 링크 200**(2026-10-15, [008](008_review_and_site_plan.md) 7장 6) — 빌드가 라우트 트리를 읽어
      **주소마다 `index.html`** 을 만든다(`apps/site/scripts/share-meta.mjs`, `vite build` 다음). `<title>` · `description` ·
      `og:title` · `og:description` 이 그 페이지 것이고, `SITE_ORIGIN` 을 주면(Pages) `canonical` · `og:url` 도 넣는다.
      출처는 라우트의 `label` · `description` 이라 비어 있던 15개 화면에 설명을 채웠다(검색 결과의 설명도 같이 생긴다).
      Pages 는 폴더 주소에 슬래시를 붙여 301 로 보낸 뒤 200 으로 답한다 — 대표 주소는 슬래시 붙은 쪽이고, 앱은 그리기 전에
      슬래시를 뗀다(`main.tsx`). 없는 주소는 빌드가 쓰는 `404.html`(noindex)이 맡는다. 정적 서버(폴더 → 301, 폴백 없음)로
      직접 링크 + 쿼리 + 앵커 · 탭 제목 · 다음 장을 확인했다. **공유 이미지(`og:image`)는 없다** — 그림이 정해지면 index.html 한 줄이다
- [x] **AI 가이드**(2026-10-21, [013](013_ai_guide.md)) — 소비자 프로젝트의 AI 코딩 도구가 손으로 `<button>` · collapsible · 카드 · GNB 를 짜고
      Tx\* 컴포넌트를 거의 안 쓴 일에서 나왔다. 원인은 컴포넌트 문서가 tarball 에 없어 AI 가 읽을 수 없었던 것과 「txstack 우선」 규칙이 없던 것.
      규칙(결정표 · 원시 요소 · 토큰 · 컴포넌트의 한계 · CLAUDE.md 문단 · eslint `react/forbid-elements`)은 013 이 갖고, **빌드가 그것과 패키지 문서를 묶는다**
      (`scripts/ai-guide.mjs`). `@txstack/ui` 의 tarball 에 `ai/` 로 실려 코드와 같은 버전이고, 사이트는 `/llms.txt` · `/llms-full.txt` · `/ai/…` 와
      `Documents › AI Guide` 를 낸다. 결정표가 공개 컴포넌트와 어긋나면 테스트가 깨지고, `verify:packages` 가 설치본에 가이드가 있는지 본다
- [x] **009 후속 다섯 가지**(2026-10-15, [009](009_site_followup_review.md)) —
      ① **실행 환경**: Getting Started 를 앱(React 18+, Node 는 앱 도구 — Vite 20.19 / 22.12+)과 **저장소 빌드**(Node 24.14.0 · pnpm 10, `nvm use`)로 나눴다.
      확인 범위는 Node 24 뿐이라고 밝혔다(다른 Node 는 미확인).
      ② **모바일 첫 화면**: 제목을 "관리 화면을 만드는 React UI와 도구" 로, 설명을 한 문장으로 줄였다(`(UI & HOOK)` 제거).
      390px 에서 대표 데모의 시작이 766px → 517px 로 올라와 첫 화면에 든다. 가로 넘침 없음.
      ③ **route-meta 시연**: 바뀐 코드 줄을 바탕 · 줄 앞 표식(▸)으로 짚고(판 밖이면 판 안에서만 굴린다), 두 메뉴의 바뀐 항목에
      글자 표식(＋ 더함 · ✎ 이름 바꿈), 결과를 한 줄 안내(`role="status"`)로 알린다. 포커스는 누른 버튼에 남는다.
      연결 코드는 "발췌" 라고 밝히고 완성 코드(Example › Routes · App)로 잇는다. `CodeBlock` 에 `marked` 를 더했다.
      ④ **Case Study**(`/about/case-study`): 문제 → 판단(패키지 경계 · 앱이 정하는 것) → 대표 사례(route-meta) →
      결함 셋(로그 마스킹 · 서랍 · 강조색 대비)의 원인 · 고침 · 막은 테스트 → 증거 → 한계. 저장소로 확인되는 것만 썼다.
      Home 의 "Why txstack" 과 About 에서 잇는다. **Profile 은 [010](<010 profile.md>) 이 맡는다** — [011](011_profile_content.md) 에서 확정한 내용으로 구현했다.
      ⑤ **공유 그림**: `public/og.png`(1200×630, 원본 `apps/site/scripts/og-image.html` — 헤드리스 Chrome 으로 굽는다).
      빌드가 `og:image` 를 배포 주소로 넣고, 카드는 `summary_large_image` 다

**컴포넌트는 다 만들었다 — 50개.** 마지막 `TxTabBar` 는 모바일 화면을 적용하며 요구돼 2026-10-21 에 더했다. 목록 · 목적 · 진행은 [001_ui](001_ui/000_README.md) 가
소유하고, 하나하나의 기능과 정한 것은 `docs/001_ui/NNN_TxName.md` 각 장에 있다.

가벼운 표(`TxTable`)는 **후보였다가 접었다** — 표는 `TxAgGrid` 하나로 간다.
이유는 [001_ui](001_ui/000_README.md) 의 "자른 것" 에 있다.

**남은 일은 만드는 것이 아니라 쓰기 쉽게 하는 것이다.**

1. ~~**스토리북을 사용 안내로 다듬는다**~~ **끝났다.** 컴포넌트마다 "무엇을 할 수 있는지" 는
   있었지만 **처음 쓰는 사람이 따라갈 길**이 없었다.
   - [x] `소개/시작하기` — 설치 · 토큰 · 다크모드 · Tailwind · 서브패스 · app shell
   - [x] `TxAgGrid` 를 **쓰는 순서**로 다시 세웠다 (모듈 등록 → 열 → 정렬 둘 → 편집 → 순번·쪽번호 → 테마)
   - [x] 한 화면 조립 레시피 — `LoginForm` · `RegisterForm` · `ListScreen` · `EditInPanel`.
         가짜 서버(`recipes/members.ts`) 하나로 흉내 내고 **폼·목록 조각을 레시피끼리 재사용한다**
2. **`apps/site` 의 배포(D)** — 소개 사이트이자 **네 패키지의 첫 진짜 소비자**다.
   뼈대(A) · 내용(B) · 진짜 데이터(C)까지 섰다. 계획과 진행은 [005_site](005_site.md) 가 갖는다.
   - [x] `Profile` — 소개 · 역량 · 대표 프로젝트 · txstack으로 이어진 과정 · 경력 · 기술 (2026-10-15, [011](011_profile_content.md))
   - [x] `Contact` — 라이브러리 문의는 GitHub 이슈, 협업 제안은 메일 카드로 나눴다. Profile 머리에도 메일을 둔다 (2026-10-16)
   - [x] GitHub Pages — `https://code7004.github.io/txstack/`, Storybook 은 그 아래 `/storybook/`.
         `main` 에 푸시하면 [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) 이 다시 올린다.
         **npm 배포보다 먼저 올렸다** — 소비자 프로젝트에 적용하며 볼 문서 자리가 필요했다

   **`route-meta` · `hooks` · `axios` 의 남은 검증을 이 앱이 끌고 간다** — 주소창 ·
   새로고침 · 딥링크 · 진짜 요청은 테스트와 카탈로그가 못 겪는 것들이다. 실제로
   여기서 결함 셋이 나왔다 (콤마 분해 · 로그로 새던 토큰 · AA 미달 강조색)

3. **기존 프로젝트에 적용한다** — **끝났다** (2026-11-11). 적용한 프로젝트들이 운영에 배포했다.
   **배포 전에 완성도를 올리는 단계다.** 절차 · 붙이는 방법 · 기록할 곳은
   [006_adoption](006_adoption.md) 이 갖는다. 기존 저장소는 이제 원본이 아니라 **소비자**다.
4. **npm 배포** — **`0.1.0` 을 올렸다.** 이제부터 이름을 바꾸는 것은 깨는 변경이다.
   - [x] `removeUndefined` · `isTokenExpired` 를 빼고 `IApiError` → `ApiError` (2026-11-11) —
         적용한 프로젝트에서 쓰는 곳이 0이었다. [004_axios/005_utils](004_axios/005_utils.md)
   - [x] `urlKeys` 의 타입 — API 는 그대로, "`T` 를 직접 적는다" 를 사용 규칙으로 (2026-11-11).
         적용한 프로젝트의 27개 화면이 그렇게 쓴다. [003_hooks/002](003_hooks/002_useUrlQuery.md)
   - [x] npm 로그인 · `txstack` 조직 · 2FA(보안 키) — 사용자가 했다 (2026-11-11)
   - [x] 쌓인 changeset 정리 (2026-11-11) — 15개를 지우고 각 패키지 CHANGELOG 의 `0.1.0` "첫 버전" 에
         녹였다. 처음 배포는 `0.1.0` 그대로다. 그 뒤부터 changeset 을 다시 쌓는다
   - [x] 다섯 패키지 `0.1.0` 업로드 (2026-11-11) — npm 이 이제 배포에 2FA 를 요구한다. 보안 키 방식이라
         `changeset publish` 대신 `pnpm -r --filter "./packages/*" publish` 로 올렸다(브라우저 인증이 보여야 한다)
   - [x] **배포됐다** (2026-11-11) — 다섯 패키지 `latest: 0.1.0`. 새 패키지의 첫 버전은 npm 의 stage 대기열에
         들어가 **메인테이너가 npmjs.com 에서 승인해야** 공개된다(그동안은 `0.0.0-stage` 자리표시자).
         레지스트리에서 받아 설치 · import · 타입까지 확인했다
   - [x] `0.1.1` (다섯 패키지 patch, 2026-11-12) — 새 README 와 `homepage` 를 npm 에 실었다. 코드는 그대로이고 `hooks` 는
         JSDoc 예제만 고쳤다. **이미 있는 패키지도 새 버전마다 stage 승인이 필요하다** — npmjs.com 계정 설정의
         **Staged Packages** 탭에서 Approve(보안 키). CLI(`npm stage approve`)는 npm 11.15.0 이상
   - [x] 소비자를 `link:` · `.tgz` 에서 npm 버전으로 (2026-11-17, 사용자 요청으로 Claude 가) — 모두 `^0.1.2`, typecheck · 빌드 통과.
         한 곳은 `react-day-picker` 가 `^9` 였다 — link 일 때는 txstack 쪽 v10 이 잡혀 가려져 있었다. `^10` 으로 올렸다
   - [x] **기존 프로젝트 정보를 공개 저장소에서 걷어 냈다** (2026-11-17, 사용자 요청) — 공개 저장소라 소비자를 특정할 수 있는
         이름 · 경로 · 업무 데이터를 두지 않는다(CLAUDE.md 에 규칙으로). 작업 트리 정리, 원격 `legacy` 브랜치 삭제(저장소 밖 번들로 백업),
         `ui` · `axios` `0.1.3` 배포(문서 · 주석만). **옛 판 `0.1.0`~`0.1.2` 와 `main` 의 지난 git 기록에는 남아 있다** —
         옛 판은 deprecate 하지 않고 그대로 두기로 했다
   - [ ] 사이트를 만들며 드러난 열린 자리들 — [005_site](005_site.md) 의 "만들며 드러난 것"
   - [x] **`@txstack/dev-guide` `0.1.0` 배포** (2026-11-17) — 스크립트 이름 · 코딩 규칙 · 문서 프로세스 · 양식을 버전 있는 패키지로.
         그것을 따르는 새 프로젝트 골격은 `templates/starter` 다. [014_dev_guide](014_dev_guide/000_README.md) —
         설정 프리셋(0.2.0 · 0.3.0) · 스타터 · 네 프로젝트 적용(2026-11-18) 완료. 다음: 프로젝트마다 설정 프리셋 적용

`ui` 의 이식은 **원본 26개 중 23개로 끝났다.** 자른 셋과 그 이유는
[001_ui](001_ui/000_README.md) 의 "자른 것" 이 갖는다.

playground 는 아직 없다. Storybook 은 세웠다 (`pnpm dev:storybook`, 포트 6310).

### 아직 안 가져온 것

**`hooks` 는 원본 4개 중 2개만 왔다.** 자른 것이 아니라 **미룬 것**이다 —
`useObjectChanged`(바뀐 필드만 콜백) · `useSafePolling`(겹치지 않는 폴링) 둘 다
`legacy` 번들에 그대로 있다. **쓸 자리가 생기면** 같은 절차로 옮긴다.
지금 옮기면 소비자가 0인 API 가 된다.

### 이식은 복사가 아니다

`axios` 659줄에서 **경계 규칙 위반 3건**(쿠키 기본값, 콘솔 오염, Node 미지원)과
**동작 결함 1건**(FormData 업로드가 깨짐)이 나왔다. 사실이 아닌 주석도 하나 있었다 —
`delete` 가 예약어라 `del` 을 썼다는 것인데, 객체 메서드명으로는 유효하다.

`hooks` 333줄에서는 **무한 반복의 원인**이 나왔다. `useUrlQuery` 가 상태 변경마다 URL 로
되쓰는 `useEffect` 를 돌렸는데, `setSearchParams` 의 identity 가 매번 바뀌는 탓에 그 effect 가
자기 자신을 다시 트리거했다. URL 을 단일 출처로 바꿔 effect 자체를 없앴다.

`route-meta` 391줄에서는 **라우터와 어긋나는 매칭**이 나왔다. 경로 매칭을 자체 정규식으로
구현해 순회 순서에 의존했고, `/users/:id` 가 `/users/new` 를 가로챘다 — 화면과 타이틀·
브레드크럼이 갈리는 버그다. `matchRoutes` 에 위임해 없앴다. 테스트가 하나도 없던 부분이다.

`ui` 의 `TxForm` 240줄에서는 **배선이 통째로 없는 것**이 나왔다. 캡션이 `<label>` 이 아니라
어떤 컨트롤과도 이어지지 않았고, 에러는 `aria-invalid` 도 `aria-describedby` 도 없이 화면에만 떴다.
`labelWidth` 는 읽는 쪽이 없어 **아무 일도 하지 않았는데 그것을 보여주는 스토리가 있었다.**

**그러니 다음 패키지도 파일을 옮기기 전에 전부 읽는다.** 옮긴 뒤에 고치면 무엇이 원본이고
무엇이 판단이었는지 구분되지 않는다. 고친 내역은 각 패키지 문서의 "이식하며 고친 것" 에 남긴다.

## 문서 규칙

- **패키지마다 한 폴더.** `docs/00X_<패키지>/` 안에 컴포넌트·API 마다 한 장을 두고,
  `000_README.md` 가 목차와 진행 체크를 갖는다. 파일 이름은 `NNN_이름.md`, 번호는 만든 차례다.
- **패키지 문서는 설명이 아니라 예제 코드로 쓴다.** 사용법 스니펫이 곧 API 합의서다.
- **상태(현재 상태 · 다음 할 일)는 이 문서 한 곳에만 쓴다.** 여러 곳에 쓰면 반드시 어긋난다.
- 아직 만들지 않은 것을 만든 것처럼 쓰지 않는다. **없으면 "없음" 이라고 쓴다.**
