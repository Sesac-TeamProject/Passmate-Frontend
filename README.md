# 패스메이트 (PassMate) — Web

> 방 하나 열고 PIN 6자리만 알려 주면, 같은 문제를 같은 시간에 함께 푸는 실시간 문제풀이 플랫폼.

**서비스** [passmate.kr](https://passmate.kr) · **백엔드** [Passmate-Backend](https://github.com/Sesac-TeamProject/Passmate-Backend) · **앱(KMP)** [Passmate-KMP](https://github.com/Sesac-TeamProject/Passmate-KMP)

![랜딩 페이지](docs/images/landing.gif)

패스메이트의 웹 프런트엔드다. 방을 여는 사람(호스트)의 문제 에디터·진행 화면·리포트, 참여자의 입장·풀이·결과 화면, 마이페이지와 결제, 관리자 콘솔을 담는다.

## 주요 화면

### 호스트 — 방을 열고 시험을 진행한다

대기실에서 PIN·QR로 참여자를 받고, 문항을 넘기며 제출 현황·정답 분포·순위를 실시간으로 본다.

![호스트 진행 화면](docs/images/host-live.gif)

### 참여자 — PIN으로 들어와 함께 푼다

회원가입 없이 PIN과 닉네임만으로 입장한다. 제출하면 점수가 바로 나오고, 끝나면 순위와 문항별 결과를 받는다.

|                  입장 → 풀이 → 결과                   |               폰 폭 둘러보기               |
| :---------------------------------------------------: | :----------------------------------------: |
| ![참여자 풀이 흐름](docs/images/participant-play.gif) | ![폰 폭 화면](docs/images/mobile-tour.gif) |

> 위 화면은 모두 백엔드 없이 도는 목 모드(`pnpm dev`)에서 녹화했다.

## 기능

- **방 개설** — 문제 세트를 고르면 PIN 6자리가 발급된다. 문항별 제한 시간을 방마다 조정할 수 있다.
- **문제 에디터** — 객관식·서술형·OX 문항을 직접 쓰거나 주제·난이도를 주고 AI로 초안을 만든다.
- **실시간 세션** — 문항 시작·마감, 제출 현황, 순위, 음성 힌트, 화면 잠금이 모든 참여자 화면에 동시에 반영된다. 새로고침·재접속 시 스냅샷으로 복구한다.
- **결과·리포트** — 참여자는 순위와 문항별 정오, 호스트는 문항별·참여자별 리포트와 서술형 첨삭을 본다.
- **코인·참가비 결제** — 포트원 결제창으로 코인을 충전하고 유료 방 참가비를 낸다. 적립은 서버 검증이 끝난 뒤에만 반영한다.
- **마이페이지** — 참여 기록, 등급·뱃지, 캐릭터, 정산 계좌, 알림 설정, 회원 탈퇴.
- **관리자 콘솔** — 대시보드, 사용자·방·신고·결제·광고 관리 (백엔드 미구현 구간은 목으로만 동작).
- **PC·폰 대응** — 768px를 기준으로 폰에서는 하단 탭바·바텀시트로 바뀐다.

## 기술 스택

| 구분            | 사용                                            |
| --------------- | ----------------------------------------------- |
| 프레임워크      | Next.js 16 (App Router) · React 19 · TypeScript |
| 스타일          | Tailwind CSS v4 · shadcn/ui (Base UI)           |
| 서버 상태       | TanStack Query                                  |
| 클라이언트 상태 | Zustand                                         |
| 실시간          | STOMP over WebSocket (`@stomp/stompjs`)         |
| 결제            | PortOne (`@portone/browser-sdk`)                |
| 테스트          | Vitest                                          |
| 배포            | Docker · GitHub Actions → AWS ECR · EC2         |

## 아키텍처

한 방향으로만 흐르는 3층 구조다. 화면은 `fetch`를 직접 부르지 않는다.

```
UI          app/**/page.tsx (컨테이너)  →  features/**/*-view.tsx (렌더 전용)
              │
상태        lib/queries (서버 상태 · TanStack Query)   lib/stores (인증 · 실시간 세션 · Zustand)
              │
전송        lib/api (fetch 래퍼 · 도메인별 함수)        lib/stomp (실시간 연결)
              │
            Spring 백엔드 (REST + STOMP)
```

- **계약 1:1 DTO** — `lib/types/dto`는 백엔드 응답과 필드가 같다. 서버가 비워 보낸 값을 프런트가 `0`이나 기본값으로 채우지 않는다.
- **에러 처리** — 모든 실패를 `AppError`로 바꾸고, 화면은 문구가 아니라 서버의 오류 `code`로 분기한다.
- **인증** — 구글 로그인. access 토큰은 메모리, refresh 토큰은 localStorage에 둔다. 401이면 재발급을 한 번 시도하고 원래 요청을 다시 보낸다.
- **실시간 세션** — 제어(시작·다음 문항·마감·종료)는 전부 REST이고, 화면 전환은 서버가 보낸 이벤트가 만든다. 타이머·제출 현황·순위처럼 자주 오는 이벤트는 Zustand 스토어 하나가 리듀서로 받는다.
- **화면 2단 구성** — `page.tsx`가 쿼리·스토어·효과를 갖고, `*-view.tsx`는 props만 받아 그린다.
- **목 모드** — API 주소를 비우면 `lib/mocks`의 라우터가 82개 경로를 대신 응답한다. 백엔드 없이 전 화면을 개발·확인할 수 있고, 실시간 세션도 이벤트 버스로 흉내 낸다.

자세한 내용은 [아키텍처 설계](Passmate_Web_아키텍처_설계.md)와 [코드 패턴 규칙](Passmate_Web_코드_패턴_규칙.md)에 있다.

## 실행

```bash
nvm use            # Node 22
pnpm install
pnpm dev           # http://localhost:3000
```

환경 변수 없이 실행하면 목 모드로 뜬다(자동 로그인, 시연 방 PIN `482913`). 실서버에 붙이려면 `.env.example`을 `.env.local`로 복사해 채운다.

| 변수                           | 설명                                                                                   |
| ------------------------------ | -------------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_API_BASE_URL`     | 백엔드 주소. 비우면 목 모드. 경로 prefix는 붙이지 않는다 — 예: `http://localhost:8080` |
| `NEXT_PUBLIC_WS_URL`           | STOMP 엔드포인트. 비우면 API 주소에서 유도한다 — 예: `ws://localhost:8080/ws`          |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | 구글 로그인 버튼용 웹 클라이언트 ID. 비우면 버튼이 비활성화된다                        |
| `NEXT_PUBLIC_ENABLE_DEV_LOGIN` | `1`일 때만 로그인 화면에 개발용 로그인 칸을 띄운다. 운영 배포는 CI가 끈다              |

| 스크립트                            | 설명                                              |
| ----------------------------------- | ------------------------------------------------- |
| `pnpm dev`                          | 개발 서버                                         |
| `pnpm build` / `pnpm start`         | 프로덕션 빌드 / 실행                              |
| `pnpm lint`                         | ESLint                                            |
| `pnpm format` / `pnpm format:check` | Prettier                                          |
| `pnpm test`                         | Vitest 단위 테스트 (36개 파일 · 357개)            |
| `pnpm check:routes`                 | 빌드 후 모든 라우트 응답 검증 (`pnpm build` 선행) |

## 폴더 구조

```
src/
├─ app/                라우트 (45개)
│  ├─ (public)/        공개 방 목록 · 호스트 공개 프로필
│  ├─ (bare)/          셸 없는 화면 — 로그인 · 입장 · 풀이 · 약관 · 계정 삭제
│  ├─ (participant)/   결과 · 리포트
│  ├─ (member)/        홈 · 마이페이지 · 참가비 결제
│  ├─ host/            방 개설 · 에디터 · 대기실 · 진행 · 리포트
│  └─ admin/           관리자 콘솔
├─ features/           구역별 화면 컴포넌트 — `*-view.tsx`는 렌더 전용
├─ components/
│  ├─ ui/              shadcn 생성물
│  ├─ common/          공용 컴포넌트 (RequireAuth, ScreenLoading, ScreenError …)
│  └─ layout/          헤더 · 사이드바 · 하단 탭바
├─ config/routes.ts    라우트 메타 단일 소스 (경로 · 제목 · 구역)
└─ lib/
   ├─ api/             fetch 래퍼(인증 헤더 · 401 재발급 · AppError) + 도메인별 api 함수
   ├─ types/           계약 1:1 DTO · AppError · 실시간 이벤트
   ├─ queries/         TanStack Query 훅
   ├─ stores/          Zustand (auth-store · session-store)
   ├─ mocks/           목 라우터 · 핸들러 · 픽스처
   └─ stomp.ts         STOMP 연결
```

| 구역   | 경로                                                         | 화면                                  |
| ------ | ------------------------------------------------------------ | ------------------------------------- |
| 공개   | `/` `/rooms` `/login` `/terms` `/privacy`                    | 랜딩 · 공개 방 목록 · 로그인 · 약관   |
| 참여   | `/join` `/play/[code]` `/result/[sessionId]` `/pay/[roomId]` | 입장 · 풀이 · 결과·리포트 · 참가비    |
| 회원   | `/home` `/me/*`                                              | 홈 · 마이페이지(코인 · 정산 · 설정)   |
| 호스트 | `/host/*`                                                    | 방 · 문제 세트 · 에디터 · 진행 · 첨삭 |
| 관리자 | `/admin/*`                                                   | 대시보드 · 사용자 · 방 · 신고 · 결제  |

전체 목록은 [`src/config/routes.ts`](src/config/routes.ts)에 있다.

## 팀

새싹(SeSAC) 팀 프로젝트. 웹은 세 명이 나눠 만들었다.

| 담당                                             | 주로 맡은 영역                                                             |
| ------------------------------------------------ | -------------------------------------------------------------------------- |
| [@pocariri](https://github.com/pocariri)         | API 계층 · 계약 DTO · 실시간 세션(진행·풀이) · 결제 · 마이페이지 · 폰 대응 |
| [@JeonHyerim86](https://github.com/JeonHyerim86) | 호스트 진행·첨삭·에디터 · 문항별 시간 설정 · 배포 워크플로                 |
| [@hankyeol3922](https://github.com/hankyeol3922) | 디자인 · 관리자 콘솔 · 리포트 · 랜딩 목업 · 약관·계정 삭제 페이지          |

브랜치는 `feature/<이름>` → `develop`(통합) → `main`(배포) 순서로 PR을 거친다. `main`에 병합되면 GitHub Actions가 테스트 후 이미지를 빌드해 배포한다.
