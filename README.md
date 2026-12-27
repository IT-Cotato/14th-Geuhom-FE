# Geuhom FE

야구 팬을 위한 경기 기록 서비스 Geuhom의 프론트엔드 레포지토리입니다.

## 주요 기능

| 구분 | 기능 | 설명 |
| --- | --- | --- |
| MVP 1 | 캘린더 기록 | 사진·한줄감상·스티커·경기 결과를 기록하고 날짜별로 조회 |
| MVP 2 | 티켓 꾸미기 | 구단별 티켓 템플릿에 사진·스티커·텍스트를 배치해 티켓을 만들고 이미지로 저장 |
| MVP 3 | 경기 데이터 | 경기 정보를 불러오거나 직접 입력하고, 승률·직관/집관·상대 팀별 통계 조회 |
| MVP 4 | 커뮤니티 | 응원팀별 게시판에서 글과 티켓을 공유하고 좋아요·댓글로 소통 |

## 기술 스택

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS 4
- ESLint
- pnpm

## 시작하기

```bash
pnpm install
pnpm dev
```

실행 후 [http://localhost:3000](http://localhost:3000)에서 확인할 수 있습니다.

| 명령어 | 설명 |
| --- | --- |
| `pnpm dev` | 개발 서버 실행 |
| `pnpm build` | 프로덕션 빌드 |
| `pnpm start` | 빌드 결과 실행 |
| `pnpm lint` | 린트 검사 |

## 폴더 구조

기능별 구조에 FSD(Feature-Sliced Design)의 레이어 개념을 일부 더했습니다.

```text
src/
├── app/                  # 라우팅, 레이아웃, Provider, 전역 스타일
├── views/                # 라우트별 화면 (features를 조립)
│   ├── calendar/
│   ├── ticket/
│   ├── stats/
│   └── community/
├── features/             # 사용자가 하는 동작 단위
│   ├── calendar/         # 월별 캘린더, 날짜 선택
│   ├── record-editor/    # 사진·한줄감상·스티커·경기 결과 입력
│   ├── ticket-editor/    # 티켓 요소 배치, 크기 조절, 이미지 저장
│   ├── stats/            # 승률, 상대 전적, 필터
│   └── community/        # 게시글, 댓글, 좋아요 (MVP 후보)
├── entities/             # 여러 기능이 함께 쓰는 도메인 데이터
│   ├── team/             # 구단 정보, 컬러, 마스코트
│   ├── game/             # 경기 정보
│   ├── record/           # 경기 기록
│   ├── sticker/          # 스티커 목록, 카테고리
│   └── ticket/           # 티켓 데이터, 미리보기
└── shared/               # 도메인과 무관한 공통 코드
    ├── ui/               # 공통 UI 컴포넌트
    ├── api/              # HTTP 클라이언트, 이미지 업로드
    ├── hooks/
    └── lib/              # 날짜 포맷 등 유틸
```

각 기능 폴더 안은 필요에 따라 `components/`, `hooks/`, `types.ts`, `index.ts`로 나눕니다.

> `src/pages`는 Next.js가 Pages Router로 인식하므로 화면 폴더 이름은 `views`를 사용합니다.

### 규칙

- import는 `app → views → features → entities → shared` 방향으로만 합니다.
- feature끼리는 직접 import하지 않습니다. 조합은 `views`에서 하고, 함께 쓰는 데이터는 `entities`로 옮깁니다.
- 기능 폴더 밖에서는 `index.ts`로만 접근합니다. (`@/features/stats` O, `@/features/stats/hooks/useX` X)
- 한 곳에서만 쓰는 코드는 해당 기능에 두고, 두 곳 이상에서 쓸 때 공통화합니다.

## 커밋 규칙

`타입: 한 일` 형식으로 작성합니다.

```text
feat: 월별 캘린더 조회 구현
fix: 한줄감상 글자 수 제한 오류 수정
```

| 타입 | 설명 |
| --- | --- |
| `feat` | 기능 추가 |
| `fix` | 버그 수정 |
| `design` | 화면, 스타일 변경 |
| `refactor` | 동작 변화 없는 코드 개선 |
| `docs` | 문서 수정 |
| `chore` | 설정, 패키지, 폴더 구조 변경 |

- 한 커밋에는 한 가지 작업만 담습니다.
- 제목은 50자 이내로, 마침표 없이 명사형으로 끝냅니다.
- 이유가 필요한 변경은 본문에 설명을 덧붙입니다.
- 기능 구분이 필요하면 `feat(calendar): ...`처럼 범위를 붙입니다.
