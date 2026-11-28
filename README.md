# UMCine

TMDB의 실제 영화 데이터를 바탕으로 영화를 탐색하고, 나만의 즐겨찾기와 별점·후기를 관리하는 영화 웹 서비스입니다.

UMC 프론트엔드 스터디에서 React로 시작해 API 연동, 서버 상태 관리, JWT 로그인과 Next.js 마이그레이션을 단계적으로 적용했습니다.

## 주요 기능

### 영화 탐색

- 인기 영화 목록 조회 및 페이지 이동
- 검색어를 URL에 반영하는 영화 검색
- 영화별 포스터, 배경 이미지, 개봉일, 장르, 상영 시간과 줄거리 조회
- 로딩·오류·빈 결과 상태 구분 및 이미지가 없는 경우 대체 화면 표시
- 반응형 영화 카드와 TMDB 출처 표기

### 회원

- 이메일·닉네임 중복 확인 및 입력값 검증을 포함한 회원가입
- JWT 로그인과 브라우저 저장소를 이용한 로그인 상태 유지
- 로그인한 회원의 정보 조회 및 닉네임 수정
- 마이페이지와 정보 수정 화면의 공통 로그인 접근 제어

### 즐겨찾기·평점

- 영화 목록·검색·상세 화면에서 즐겨찾기 등록 및 해제
- 마이페이지에서 서버에 저장된 내 즐겨찾기 조회
- 로그인한 회원의 영화별 별점과 후기 조회·등록·수정·삭제
- 별점 1~5점, 선택 입력인 후기 최대 500자 검증
- 변경 후 관련 Query 캐시를 갱신해 화면 간 데이터 반영

프로필 이미지는 서버 업로드 없이 브라우저 메모리 상태로 관리하며, 새로고침하면 초기화됩니다. 정보 수정 화면의 닉네임 중복 확인 버튼과 회원 탈퇴 버튼은 현재 비활성 상태입니다.

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 프레임워크·라우팅 | Next.js 16 / App Router |
| UI·언어 | React 19 / TypeScript |
| 스타일 | Tailwind CSS 4 |
| 서버 상태 관리 | TanStack Query 5 |
| 클라이언트 상태 관리 | Zustand 5 |
| HTTP 요청 | ky 2 |
| 외부 영화 데이터 | TMDB API |
| 회원·즐겨찾기·평점 API | 별도 Spring 백엔드 |
| 배포 플랫폼 | Vercel |

## 페이지

| 경로 | 화면 | 로그인 필요 |
| --- | --- | --- |
| `/` | 인기 영화 목록 | 아니요 |
| `/search` | 영화 검색 | 아니요 |
| `/search?query=검색어` | 영화 검색 결과 | 아니요 |
| `/movies/[movieId]` | 영화 상세 | 조회는 가능, 즐겨찾기·평점 변경은 로그인 필요 |
| `/login` | 로그인 | 아니요 |
| `/signup` | 회원가입 | 아니요 |
| `/mypage` | 내 정보·즐겨찾기 | 예 |
| `/mypage/edit` | 내 정보 수정 | 예 |

## 로컬 실행

`package.json`이 있는 프로젝트 폴더에서 실행합니다. Node.js와 pnpm이 필요합니다.

```bash
pnpm install
cp .env.example .env.local
```

`.env.local`에 실제 사용 값을 설정합니다.

```dotenv
NEXT_PUBLIC_TMDB_API_BASE_URL=https://api.themoviedb.org/3
NEXT_PUBLIC_TMDB_ACCESS_TOKEN=your_tmdb_access_token
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080
```

- TMDB 토큰에는 본인이 발급받은 API Read Access Token을 입력합니다.
- `NEXT_PUBLIC_API_BASE_URL`은 회원·즐겨찾기·평점을 처리하는 Spring 백엔드 주소입니다.
- `.env.local`은 Git에 올리지 않습니다. `NEXT_PUBLIC_` 변수는 브라우저 코드에 포함되므로 DB 비밀번호나 JWT 서명 비밀키를 넣지 않습니다.

```bash
pnpm dev
```

기본 접속 주소는 `http://localhost:3000`이며, 실제 주소는 터미널의 `Local` 항목에서 확인합니다. 환경 변수를 변경했다면 개발 서버를 재시작합니다.

회원 기능을 사용하려면 별도 Spring 백엔드와 DB가 실행 중이어야 합니다. 백엔드 CORS 설정에는 실제 프론트 주소가 허용되어 있어야 합니다. 기존 백엔드가 `5173` 포트만 허용한다면 다음처럼 실행할 수 있습니다.

```bash
pnpm dev --port 5173
```

## 검사·프로덕션 실행

```bash
pnpm lint
pnpm build
pnpm start
```

`pnpm start`는 `pnpm build`로 생성한 결과를 실행합니다.

## 프로젝트 구조

```text
src/
├── app/                  # App Router 페이지, 레이아웃, Query Provider
│   └── (protected)/      # 로그인 전용 공통 레이아웃과 회원 페이지
├── api/                  # API 요청 함수와 응답 타입
├── components/           # 공통 레이아웃, 영화 카드, 평점 폼, 로그인 가드
├── config/               # 환경 변수 설정
├── hooks/                # Mutation, 즐겨찾기, 브라우저 준비 상태 관련 훅
├── screens/              # 경로에서 사용하는 화면 컴포넌트
├── stores/               # 로그인 토큰과 화면용 프로필 상태
├── utils/                # 이미지 주소, 토큰 정보 읽기 등 유틸리티
└── examples/             # 이전 주차의 Promise·fetch 학습 기록
public/                   # 아이콘, 로고와 정적 이미지
```

루트 레이아웃은 Server Component로 두고, 상태·이벤트·클라이언트 훅이 필요한 부분은 Client Component로 분리했습니다. 로그인 가드는 화면 접근을 제어하며, API 요청의 토큰 검증과 권한 확인은 백엔드가 담당합니다.

## Vercel 배포

1. UMCine 코드가 있는 GitHub 저장소를 Vercel 프로젝트에 연결합니다.
2. Framework Preset은 **Next.js**로 설정합니다.
3. 앱 코드가 저장소 최상위에 있으면 Root Directory를 `./`로 설정합니다. 스터디 단체 저장소에서는 `mongoo/week10/mission1/umcine`를 사용합니다.
4. 위 환경 변수 3개를 Vercel에 등록합니다. 로컬 `.env.local`의 값은 자동으로 등록되지 않습니다.
5. 배포 후 페이지 직접 접근·새로고침과 회원·즐겨찾기·평점 기능을 확인합니다.

배포 환경의 회원 API에는 인터넷에서 접근할 수 있는 HTTPS 백엔드 주소가 필요합니다. `localhost:8080`은 방문자 자신의 컴퓨터를 가리키므로 운영 API 주소로 사용할 수 없습니다. 백엔드에서는 배포된 프론트 도메인을 CORS 허용 목록에 등록해야 합니다. 환경 변수 변경 후에는 새 배포가 필요합니다.

## TMDB 출처

영화 정보와 포스터는 [TMDB](https://www.themoviedb.org/)에서 제공합니다.

> This product uses the TMDB API but is not endorsed or certified by TMDB.
