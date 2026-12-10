# 렙타일링크 운영·GitHub·연결 인프라 점검 기록

점검 기준: **2026년 11월 11일 15:18 KST**

프로젝트 경로: `/home/eykim/projects/reptilelink`

상세 관측 자료: [infrastructure-audit-2026-11-11.json](.local/infrastructure-audit-2026-11-11.json)

이 문서는 위 시점의 GitHub 연결 도구, 공급업체의 읽기 전용 API·공식 CLI, 공개 HTTP·브라우저 점검, 로컬 백업 파일 메타데이터를 정리한 운영 인계 자료다. 문서 작성에 따른 새 외부 점검 결과를 추가한 것은 아니다. 서버 비밀값, OAuth 비밀값, 세션, 토큰, 백업 키의 실제 값은 기재하지 않는다.

## 1. 전체 상태와 우선 조치

| 대상 | 확인 결과 | 운영상 의미 |
|---|---|---|
| GitHub 앱 연결 | 정상 | 비공개 저장소 조회와 권한 확인 가능 |
| WSL 터미널 Git 인증 | 실패 | 인증 도우미 실행 파일이 없어 로컬 원격 Git 작업에 인증 복구 필요 |
| 운영 웹사이트 | 정상 응답 | Netlify에서 운영 중이며 GitHub 자동 배포 연결은 없음 |
| Netlify 비용 설정 | Free·카드 없음·자동충전 꺼짐 | 현재 설정은 무료 플랜이며 정확한 최신 크레딧 잔량은 별도 확인 필요 |
| 운영 Supabase | `ACTIVE_HEALTHY`, 서울, Free | DB·Auth·비공개 Storage 사용 중 |
| Google OAuth | Google만 활성화, 인증 요청 연결 정상 | 새 로그인 완료와 콘솔 설정 전체를 이번에 검증한 것은 아님 |
| DB 접근 제어 | 앱 테이블 32개 모두 RLS 적용 | 일반 역할의 테이블 직접 조회·쓰기 권한은 없으며 앱 RPC를 통해 접근 |
| 정리 Cron | 활성, 최근 24시간 실패 0건 | 일일 백업 작업과는 별개의 데이터 보관 정리 작업 |
| Cloudflare 구 호스트 | 프로젝트·배포·비밀값이 남아 있고 API 응답 | Netlify 전환 뒤 임시 자원 철거 미완료 |
| 복구용 Supabase | `INACTIVE` | 운영 중인 복구 서비스가 아니며 재개하지 않음 |
| 운영 백업 | 최신 확인 파일이 약 12일 전 자료 | 수동 일일 백업 절차에 따른 갱신 필요 |
| 현재 공개 범위 | 프로필 1개·개체 1개 공개 | 10월 인계서의 당시 비공개 기록과 달라짐 |

후속 작업은 다음 세 가지를 우선 처리한다. 이 문서는 해당 작업을 실행하거나 완료한 기록이 아니다.

1. WSL 저장소의 Git 인증 도우미 경로와 기존 인증 연결 복구.
2. 기존 운영 절차에 따른 Cloudflare 구 프로젝트·배포·전용 저장 비밀값 정리.
3. 운영 원본의 새 암호화 백업과 최신 journal 생성.

## 2. 서비스 구성과 접속 주소

소스는 GitHub에서 관리하고, WSL에서 빌드한 결과를 Netlify에 수동 배포한다. Netlify는 정적 프런트엔드와 Edge Functions를 제공하고, Supabase는 DB·Google 인증·비공개 파일 저장을 담당한다. Google 인증은 Supabase Auth를 거친다. 이전 Cloudflare Pages 호스트도 별도로 남아 있다.

| 용도 | 주소 또는 식별자 |
|---|---|
| GitHub | <https://github.com/KimEunYeol/reptilelink> |
| 운영 홈페이지 | <https://reptilelink.netlify.app> |
| 실제 로그인 경로 | <https://reptilelink.netlify.app/auth/login> |
| 개체 관리 | <https://reptilelink.netlify.app/dashboard/animals> |
| 현재 공개 프로필 | <https://reptilelink.netlify.app/u/reptilelink> |
| 이용약관 | <https://reptilelink.netlify.app/terms> |
| 개인정보처리방침 | <https://reptilelink.netlify.app/privacy> |
| Netlify 관리 | <https://app.netlify.com/projects/reptilelink> |
| 운영 Supabase API | <https://suuemuqwjwbddbjevvmg.supabase.co> |
| 운영 Supabase 관리 | <https://supabase.com/dashboard/project/suuemuqwjwbddbjevvmg> |
| 복구 Supabase 관리 | <https://supabase.com/dashboard/project/berprfddzalsotnrxpdb> |
| Cloudflare 구 호스트 | <https://reptilelink.pages.dev> |
| 남은 운영·출시 항목 | [GitHub 이슈 #62](https://github.com/KimEunYeol/reptilelink/issues/62) |

`770.kr`은 참고 문서에 사용한 주소다. 운영 서비스 도메인이나 DNS 대상으로 사용하지 않는다. Netlify의 사용자 지정 도메인과 별칭 목록은 비어 있었다. 공개 문의 주소 `770_official@naver.com`과 내부 Google 관리 계정은 서로 다른 용도다.

## 3. GitHub 연결과 로컬 Git 인증

| 항목 | 관측 결과 |
|---|---|
| 저장소 | `KimEunYeol/reptilelink` |
| 공개 범위 | Private |
| 기본 브랜치 | `main` |
| 원격 main | `b9cbea79666792422efa7804a2a3b9784fc05e5e` |
| 로컬 main | 위 원격 main과 일치 |
| 점검 시작 당시 작업 폴더 | 변경 사항 없이 깨끗함 |
| 연결 도구에서 확인한 권한 | `admin`, `maintain`, `push`, `triage`, `pull` |
| 열린 이슈 | #62 한 개 |
| 열린 PR | 0개 |
| GitHub Actions 실행 이력 | 조회 결과 0개 |
| main 서버 보호 | 비활성으로 조회됨 |

GitHub 앱 연결과 WSL 터미널의 Git 인증은 별개다. 연결 도구에서는 저장소를 읽을 수 있었으나, 터미널의 `git ls-remote origin HEAD refs/heads/main`은 종료 코드 128과 다음 오류로 실패했다.

```text
fatal: could not read Username for 'https://github.com': No such device or address
```

저장소 로컬 `credential.helper`가 Windows `cmd.exe`를 통해 아래 실행 파일을 사용하도록 설정되어 있었고, 해당 파일이 존재하지 않았다.

```text
C:\Users\kimeu\.cache\codex-runtimes\codex-primary-runtime\dependencies\native\git\mingw64\bin\git-credential-manager.exe
```

따라서 로컬의 fetch·push가 정상이라고 표시할 수 없다. 기존 인증 관리자의 실제 설치 경로와 저장소 로컬 helper를 복구하고 원격 읽기부터 확인해야 한다. 비공개 저장소를 공개로 전환하거나 토큰을 문서·명령행·Git에 저장하는 방식으로 해결하지 않는다.

서버 브랜치 보호와 로컬 훅도 구분한다. 기존 Free 비공개 저장소의 보호 제약과 PR 절차는 [개발 하네스 문서](docs/07-agentic-workflow.md)를 따른다. 설정 파일의 Actions 비활성 의도와 실행 이력 0건은 확인했지만, 이번 점검에서 별도 관리 API로 Actions 활성 설정 전체를 재조회하지는 않았다.

## 4. Netlify 운영 호스팅과 비용

### 배포·접근 설정

| 항목 | 관측 결과 |
|---|---|
| 사이트 이름 | `reptilelink` |
| 사이트 ID | `c2125a54-71be-478c-9a9b-4d24a87783fd` |
| 팀 slug | `gimeunyeol` |
| 사이트 상태 | `current` |
| 현재 production 배포 | `6ae4a79b1485f6e33851bd3f` |
| 배포 상태 | `ready` |
| 게시 시각 | 2026-10-30 23:20:14 KST |
| 기존 인계서에 기록된 빌드 소스 | `71f9bc3d4046c6a0bbcba1edbb99d6bfae9c4c81` |
| Git provider·repo URL·연결 브랜치 | 모두 미설정 |
| Netlify Edge Functions | 존재 |
| 공개 설정 | 운영 주소 공개, 비운영 배포는 SSO 보호 설정 |
| 무료 배지 | 활성 |
| 사용자 지정 도메인·별칭 | 없음 |

현재 배포 ID는 [기존 운영 인계서](docs/48-live-operations-handoff.md)의 배포와 일치한다. Netlify API의 `commit_ref`와 `branch`는 `null`이므로, 빌드 소스 SHA는 인계서 기록에 근거한다. 최신 GitHub main과 운영 배포 소스를 같은 커밋으로 표시하지 않는다.

배포는 기존 기록상 WSL에서 공식 CLI `27.16.0`의 `--no-build --prod`로 수행했다. 현재도 Git 자동 배포 연결은 없다. 조회한 Netlify build hooks·hooks·Forms·service instances·cloud builds·snippets는 각각 0개였다. 서버 요청은 [Netlify 어댑터](netlify/edge-functions/reptilelink.ts)와 기존 Worker 구현을 사용한다.

### 운영 환경 변수

실제 값은 기록하지 않고 이름·저장 유형·적용 범위만 기재한다.

| 이름 | 비밀값 지정 | 적용 컨텍스트 | 조회된 scope |
|---|---|---|---|
| `APP_ORIGIN` | 아니오 | production | builds, functions, post_processing, runtime |
| `SUPABASE_URL` | 아니오 | production | builds, functions, post_processing, runtime |
| `SUPABASE_PUBLISHABLE_KEY` | 아니오 | production | builds, functions, post_processing, runtime |
| `SUPABASE_SECRET_KEY` | 예 | production | builds, functions, runtime |
| `ANALYTICS_HMAC_KEY` | 예 | production | builds, functions, runtime |

Free 기본 scope 구성을 유료 Functions-only 범위로 오인하지 않는다. 이번 공개 JS 확인에서는 운영 Supabase 호스트가 발견됐고 `sb_secret_` 키 패턴은 발견되지 않았다. 마스킹된 서버 비밀값의 실제 값 일치나 모든 형태의 비밀값 부재를 이번 검사만으로 보증하지 않는다.

### 비용 설정

| 항목 | 관측 결과 |
|---|---|
| 플랜 | Free / `credit-free` |
| 포함 크레딧 | 300 |
| 저장된 카드·결제수단 | 없음 |
| 자동충전 | 꺼짐 |
| Pro·Enterprise 체험판 | 사용 중 아님 |
| 사용량 초과 표시 | 계정·사이트 목록 모두 비어 있음 |
| 정확한 최신 사용량·잔량 | 이번 점검에서 확인하지 못함 |

`capabilities.credits.used=0`은 기존에 실제 billing UI와 불일치했던 값이므로 잔량 근거로 사용하지 않는다. 기존 인계서의 **270/300 잔여** 역시 10월 관측값이며 현재 잔량으로 표시하지 않는다.

계정 메타데이터의 `ai_usage_enabled_setting`은 `enabled`로 조회됐다. 이 값만으로 렙타일링크 앱의 AI API 연결이나 실제 AI 사용을 뜻하지 않는다. 추가 지출 0원, 카드·유료 플랜·체험·자동충전·AI API·클라우드 빌드·Actions를 임의로 추가하지 않는 기존 운영 원칙을 유지한다.

## 5. Supabase DB·Storage·Cron·공개 상태

### 프로젝트와 데이터

| 항목 | 관측 결과 |
|---|---|
| 운영 프로젝트 | `reptilelink` |
| 운영 ref | `suuemuqwjwbddbjevvmg` |
| 조직 ID | `gogttwftrpejsekuxjbq` |
| 조직 플랜 | Free |
| 리전 | 서울 / `ap-northeast-2` |
| 상태 | `ACTIVE_HEALTHY` |
| Postgres 버전 | `17.11.0.003` |
| migration | 37개 |
| 개발 브랜치 | 0개 |
| Supabase Edge Functions | 0개 — Netlify Edge Functions와 별개 |
| Auth 사용자 | 1명, identity provider는 Google |
| 프로필 / 공개 프로필 | 1개 / 1개 |
| 개체 / 공개 개체 | 1개 / 1개 |
| 프로필 상한 | 10개 |
| 앱 가입 허용 / 쓰기 허용 | `admission_open=true` / `writes_enabled=true` |
| 통계 수집 | `analytics_enabled=false` |

현재 프로필과 개체는 **공개 상태**이며 공개 프로필 URL도 응답했다. 이는 기존 10월 인계서의 당시 비공개 상태와 다른 관측이다. 공개 상태의 변경 시각이나 변경 주체는 이번 점검에서 추적하지 않았다.

앱 테이블 32개 모두 RLS가 켜져 있었고, `anon`·`authenticated`가 테이블을 직접 SELECT하거나 INSERT·UPDATE·DELETE할 수 있는 테이블은 0개였다. 이 결과는 RPC까지 모든 접근이 차단됐다는 뜻이 아니다. 앱은 허용된 RPC를 사용하며 각 RPC의 사용자·소유권·공개 조건을 별도로 지켜야 한다. `private` schema의 USAGE 권한 자체는 두 역할에 있으나 테이블 직접 권한은 없었다.

### 비공개 파일 저장

| 항목 | 관측 결과 |
|---|---|
| 버킷 | `animal-media` |
| 버킷 공개 여부 | 비공개 |
| 허용 형식 | `image/webp` |
| 버킷 파일당 제한 | 225,280 bytes / 220 KiB |
| 저장 객체 수 | 6개 |
| 실제 저장 바이트 | 296,724 bytes |
| 프로젝트 미디어 한도 | 734,003,200 bytes / 700 MiB |
| 예약 바이트 | 0 |

Storage 객체 수를 사용자에게 보이는 사진 수로 단정하지 않는다. 사진 변형 파일과 프로필 미디어 등이 객체 수에 포함될 수 있다. 비공개 버킷 설정과 앱의 공개 프로필·사진 제공은 별개의 접근 경로다.

### 정리 Cron

| 항목 | 관측 결과 |
|---|---|
| 작업명 | `reptilelink-activity-retention` |
| 스케줄 | `17 * * * *` — 매시 17분 |
| 활성 여부 | 켜짐 |
| 최신 확인 완료 | 2026-11-11 14:17:00 KST |
| 최신 실행 상태 | `succeeded` |
| 조회 시점 직전 24시간 실패 | 0건 |

이 Cron은 데이터 보관·정리 작업이다. 운영 DB와 파일의 일일 암호화 백업을 자동 생성하는 작업으로 표시하지 않는다. 외부 HTTP 확장 `pg_net`·`http`와 foreign server 연결은 해당 DB 조회에서 발견되지 않았고, 관련 확장으로 `pg_cron`이 확인됐다.

### 별도 프로젝트

복구 전용 `reptilelink-recovery-verification` / `berprfddzalsotnrxpdb`는 `INACTIVE`였다. 기존 `gain-music-club` / `jlxrhjblfdyqkfnjimgx`도 목록에서 `INACTIVE`로 관측했으며 렙타일링크 정리 대상으로 취급하지 않는다. 중지된 프로젝트를 재개하거나 내부 데이터를 이번에 다시 검증하지 않았다.

## 6. Google 인증·가입 제한·운영 정책

Supabase 공개 Auth 설정에서 Google만 활성화되어 있었다. 이메일·전화·익명 로그인과 그 밖의 provider는 비활성이고, SAML도 비활성이었다. `disable_signup=false`로 가입 자체는 닫혀 있지 않았다.

Google authorize 요청은 HTTP 302로 `accounts.google.com`에 연결됐고 OAuth client ID가 설정되어 있음을 확인했다. 두 callback의 역할을 구분한다.

| 구분 | 주소 |
|---|---|
| Google → Supabase Auth callback | `https://suuemuqwjwbddbjevvmg.supabase.co/auth/v1/callback` |
| 앱 callback | `https://reptilelink.netlify.app/auth/callback` |

기존 운영 계약은 Google 전용·초대 allowlist Hook·계정 승인·프로필 10개 제한이다. 이번 DB 점검에서는 `api.before_user_created(jsonb)`의 allowlist 검사 코드가 존재하고 실행 권한이 `postgres`·`supabase_auth_admin`에만 있는 것을 확인했다. **현재 Auth 콘솔의 Hook 활성 설정은 별도로 재조회하지 않았다.** 함수 존재만으로 초대 차단의 전체 원격 흐름을 새로 검증했다고 표시하지 않는다.

기존 10월 인계서에는 실제 본인 Google 로그인·승인·필수동의·개체 및 사진 저장·재로그인과 OAuth 앱 Production 게시의 검증 이력이 있다. 이번에는 새 로그인·동의·세션 생성이나 Google 콘솔의 게시·결제·프로젝트 전체 설정을 확인하지 않았다.

| 정책·연락처 | 관측 또는 운영 기준 |
|---|---|
| 서비스 표시명 | 렙타일링크 |
| 공개 문의 | `770_official@naver.com` |
| 개인정보 담당자 | 고경윤 |
| 필수 정책 버전 | `reptilelink-20261030-v1` |
| 정책 모드 | `published` |
| 미리보기 문서 여부 | `is_preview=false` |
| 실제 정책 화면 | `/terms`, `/privacy` 렌더링 및 문의·담당자 표기 확인 |

게시된 필수 정책은 기존 immutable 버전을 유지한다. 정책 내용 변경은 새 버전과 확인된 운영 사실에 근거해야 하며 사용자 동의를 대신 수행하지 않는다.

## 7. 남아 있는 Cloudflare 임시 인프라

| 항목 | 관측 결과 |
|---|---|
| Pages 프로젝트 | `reptilelink` |
| 프로젝트 도메인 | `reptilelink.pages.dev` |
| Git provider | No |
| 최근 production 배포 ID | `13a7de4d-b6a5-47a5-b113-201c6c9d2d9b` |
| 이전 production 배포 ID | `6a0455f9-6eaa-4f49-ae6d-4b23a2ca6143` |
| 두 배포의 기록된 source | `78e9029`, branch `main` |
| 구 API | `https://reptilelink.pages.dev/api/health` |
| 구 API 응답 | HTTP 200, `{"status":"ok","backend":"supabase"}` |
| production 저장 비밀값 이름 | `ANALYTICS_HMAC_KEY`, `SUPABASE_SECRET_KEY` |

Wrangler는 두 비밀값을 `Value Encrypted`로 표시했다. 실제 값은 조회하지 않았다. 계정의 Pages 목록에는 이 프로젝트 1개가 표시됐으며, 계정 전체 Workers·R2·D1·KV 등 모든 제품의 전수 목록을 조사한 것은 아니다.

Netlify가 최종 앱 호스트이지만 Cloudflare의 프로젝트·이전 배포·비밀값 저장 항목이 남아 있어 철거 완료 상태가 아니다. [기존 Cloudflare 준비 기록](docs/45-public-hosting-preparation.md)과 [Netlify 전환 절차](docs/46-netlify-single-host.md)에 따라 운영 의존성을 확인한 뒤 전용 임시 자원을 정리한다.

Cloudflare에 저장된 항목 제거와 Supabase 운영 키 자체 폐기는 다른 작업이다. 값의 동일성은 확인하지 않았으므로 Netlify에서 사용하는 운영 자격 증명을 일괄 폐기하지 않는다. `770.kr` DNS와 다른 프로젝트는 보존한다.

## 8. 도메인·TLS·웹 화면 검사

운영 주소는 Netlify 제공 호스트명이고 사용자 지정 도메인은 없었다. HTTPS 연결에서 TLS 1.3과 DigiCert 인증서를 확인했다. 관측한 인증서의 만료는 **2027-03-19 23:59:59 UTC / 2027-03-20 08:59:59 KST**다. DNS 응답과 인증서는 공급업체 갱신에 따라 바뀔 수 있다.

| 검사 경로 | HTTP·브라우저 결과 |
|---|---|
| `/` | HTTP 200, 홈페이지 렌더링 |
| `/terms` | HTTP 200, 이용약관 본문·문의·담당자 표기 렌더링 |
| `/privacy` | HTTP 200, 개인정보처리방침 본문·문의·담당자 표기 렌더링 |
| `/api/health` | HTTP 200, `status=ok`, `backend=supabase`, `no-store` |
| `/u/reptilelink` | HTTP 200, 공개 프로필 렌더링, `no-store` |
| `/dashboard/animals` | HTML HTTP 200 후 익명 브라우저가 `/auth/login`으로 이동, Google 버튼 표시 |
| `/login` | 임의로 확인한 경로로 앱의 페이지 없음 화면 표시. 실제 로그인 경로는 `/auth/login` |
| `/.dev.vars` | HTTP 200이지만 631-byte SPA 진입 HTML 응답. 환경 파일 공개로 관측되지 않음 |
| `/netlify.toml` | HTTP 404 |
| `/assets/index-C5brDfVA.js` | HTTP 200, `public,max-age=31536000,immutable` |

브라우저에서 확인한 6개 화면의 JavaScript page error는 0건이었다. 해당 화면에서 관측한 요청 호스트는 `reptilelink.netlify.app`과 `suuemuqwjwbddbjevvmg.supabase.co` 두 곳이었다. 별도 authorize 요청에서는 Google로의 연결을 확인했다. 이는 모든 회원 기능·사용자 입력 외부 링크·모든 서비스 계정의 연결 목록을 전수 조사했다는 뜻이 아니다.

관리 HTML의 HTTP 200만으로 인증 성공을 판단하지 않는다. 공개 화면 로딩과 인증 후 쓰기·타인 권한 검증도 구분한다. 이번 검사는 익명 접근과 공개 화면 중심이다.

## 9. 보안·성능 진단 항목

Supabase health advisory는 0건이었다. 보안·성능 advisor에는 아래 항목이 남아 있었다.

| 분류 | 수준·개수 | 해석 및 참고 |
|---|---|---|
| RLS 활성·정책 없음 | INFO 24건 | 테이블 직접 접근을 막고 RPC를 사용하는 설계가 포함됨. [진단 설명](https://supabase.com/docs/guides/database/database-linter?lint=0008_rls_enabled_no_policy) |
| 익명 역할의 SECURITY DEFINER RPC 실행 | WARN 11건 | 공개 RPC 포함. 각 함수의 공개 조건·반환 데이터·권한 경계를 검토해야 함. [진단 설명](https://supabase.com/docs/guides/database/database-linter?lint=0028_anon_security_definer_function_executable) |
| 로그인 역할의 SECURITY DEFINER RPC 실행 | WARN 63건 | 로그인 여부에 더해 소유권·계정 상태·입력 검사가 필요함. [진단 설명](https://supabase.com/docs/guides/database/database-linter?lint=0029_authenticated_security_definer_function_executable) |
| 유출 비밀번호 차단 | WARN 1건 | 현재 Google 전용 구성과 함께 해석. [설명](https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection) |
| 인덱스 없는 외래키 | INFO 14건 | 실제 쿼리·사용량을 기준으로 검토. [설명](https://supabase.com/docs/guides/database/database-linter?lint=0001_unindexed_foreign_keys) |
| 사용되지 않은 인덱스 | INFO 19건 | 짧은 관측 기간이나 낮은 사용량만으로 제거를 결정하지 않음. [설명](https://supabase.com/docs/guides/database/database-linter?lint=0005_unused_index) |

RPC 경고 74건을 곧바로 취약점 74개 또는 안전성 검증 완료로 표시하지 않는다. 이번 점검에서 함수별 전체 코드 감사와 실회원 간 권한 검증을 수행한 것은 아니다.

## 10. 암호화 백업·journal·복구 운영

### 현재 로컬 보관 상태

| 항목 | 경로·관측 결과 |
|---|---|
| 백업·journal 저장소 | `/home/eykim/projects/.reptilelink-production-backups` |
| 별도 키 위치 | `/home/eykim/projects/.reptilelink-production-backup-keys/backup-v1.key` |
| 키 파일 | 존재 확인, 실제 값 조회 안 함 |
| 최신 archive | `cf6335a4-a690-4ab6-ad6e-e5a02afa6585.rlbk` |
| archive 최종 수정 시각 | 2026-10-31 00:12:32 KST |
| archive 크기 | 252,748 bytes |
| 최신 journal | `901a4830-6f8c-4bdf-a8a5-482e1983f297.rljr` |
| journal 최종 수정 시각 | 2026-10-31 00:38:56 KST |
| journal 크기 | 459 bytes |
| 점검 당시 경과 시간 | archive 약 11.63일, journal 약 11.61일 |

확인한 로컬 저장소에는 11월 11일 기준 더 최신 파일이 없었다. 다른 디스크·오프라인·원격 저장소의 사본은 조사하지 않았다. 이 파일 메타데이터 확인을 archive 복호화·무결성 인증·현재 복구 성공으로 표시하지 않는다.

기존 기록의 최신 archive는 실제 파일 2개를 포함하고, 현재 운영 Storage에는 객체 6개가 관측됐다. 따라서 현재 상태의 새 백업 필요성을 별도로 확인해야 한다. 기존 archive를 지금 상태의 완전한 복구본으로 간주하지 않는다.

### 기존 운영 절차

기본 담당자는 사용자이며 **일일 수동 백업·7일 보관·키 분리**를 따른다. 자동 백업 데몬은 기존 운영 절차에 없다. 계정·탈퇴·공개·중지 상태가 바뀐 뒤와 복구 직전에는 최신 journal을 만든다.

아래는 [운영 백업·복구 문서](docs/47-production-backup-recovery.md)의 실행 참고이며 이번 점검·문서 작성에서 실행한 명령이 아니다.

```bash
cd /home/eykim/projects/reptilelink
npm run production:backup -- create suuemuqwjwbddbjevvmg
npm run production:backup -- journal suuemuqwjwbddbjevvmg
```

`create`는 운영 source의 DB·Auth identity·실제 파일을 읽어 인증 암호화하고 journal을 함께 처리한다. `create`·`prune`는 인증된 동일 소유 store/source/id의 7일 경과 파일을 정리할 수 있으므로 단순 상태 조회 명령으로 취급하지 않는다. 실행하지 않는 기간에 자동 삭제된다고 약속하지 않는다.

복구 journal은 15분 이내·archive 이후·동일 epoch 조건을 만족해야 한다. 키와 archive를 함께 공개하거나 Git에 넣지 않는다. 세션·refresh token·Vault·Google secret·서버 API 키·HMAC는 백업의 자동 재연결 대상이 아니므로 별도 운영 설정이 필요하다.

복구는 고정한 별도 대상 ref에만 수행한다. 운영 원본, 기존 다른 서비스, 비어 있지 않은 대상에 덮어쓰지 않는다. 복구 대상은 가입·쓰기·통계·Cron·공개를 중지한 상태로 검증하며, 실패를 일반 reset·전역 cleanup으로 덮지 않는다.

### 과거 원격 복구 증거와 현재 범위

10월 인계서에는 archive `dfad2bec-629f-4d19-9932-abdd12fdb205`로 별도 Free 대상에 앱 32테이블·실제 Google identity 1개·실파일 2개/198,396 bytes를 복구한 증거가 있다. 복구본의 실제 재로그인·사진/API 조회와 별도 승인된 복사본 탈퇴·기존 요청 토큰 401·기존 파일 경로 제거를 확인했다는 기록이다. 운영 원본은 보존했다.

이 과거 결과를 최신 archive의 재복구나 현재 중지된 복구 프로젝트의 재검증으로 표시하지 않는다. 만료 전 동일 signed URL의 삭제 후 재요청과 실제 운영 회원의 백업 후 탈퇴→최신 journal→원격 재복구 통합은 기존 인계서에서 미검증으로 남아 있다.

## 11. 후속 작업과 미검증 범위

| 우선 작업 | 완료 판단에 필요한 증거 |
|---|---|
| 로컬 Git 인증 복구 | 실제 존재하는 인증 도우미·기존 인증을 사용한 원격 읽기 성공. 필요한 push는 저장소 PR 절차 안에서 별도 검증 |
| 새 운영 백업·journal | 현재 원본의 새 인증 암호화 archive와 최신 journal 생성·검사 결과 |
| Cloudflare 임시 자원 철거 | 운영 Netlify 의존성 보존, 대상 프로젝트·배포·전용 비밀값 정리 후 재조회 |
| 현재 billing 확인 | Netlify 실제 billing 화면의 최신 사용량·잔량. 오래된 270/300과 capabilities의 0 사용값 제외 |
| RPC 권한 검토 | 공개 조건·반환 데이터·소유권·승인 상태·세션·입력 검사와 의미 있는 권한 검증 |
| Auth 콘솔 확인 | 현재 초대 Hook 활성 설정과 Google 콘솔 게시·프로젝트·비용 상태 확인 |

이번 점검은 새 로그인 완료, 필수동의, 데이터 저장·수정·탈퇴·복구·재배포·자원 삭제를 수행하지 않았다. 정확한 최신 Netlify 크레딧 잔량, GCP 콘솔 전체 인벤토리와 OAuth 게시 상태, 모든 공급업체 계정의 전체 자원은 확인 범위 밖이었다.

이슈 #62의 기존 잔여 항목도 이번 점검으로 완료 처리하지 않는다.

- 다른 실회원·타인 권한을 포함한 모든 운영 기능과 오류·취소·미저장·재동의 조합.
- 실제 운영 회원의 백업 후 탈퇴·최신 journal·원격 재복구 통합.
- 삭제 후 만료 전 동일 signed URL 재요청.
- 실제 Netlify CPU·전송량 및 경고선 측정. HTTP 왕복시간을 CPU 사용량으로 취급하지 않음.
- 최종 디자인·브랜드·자산 권리 확인과 사용자 최종 출시 판단.

## 12. 근거 파일과 유지 방법

- [상세 관측 JSON](.local/infrastructure-audit-2026-11-11.json): 이번 점검의 식별자·상태·HTTP·브라우저·백업 메타데이터. `.local`의 로컬 보관 파일이다.
- [기존 실제 운영 인계](docs/48-live-operations-handoff.md): 10월 실제 로그인·배포·백업·복구 증거.
- [운영 백업·복구 절차](docs/47-production-backup-recovery.md): 백업·journal·격리 복구와 실패 처리 기준.
- [Netlify 단독 호스팅](docs/46-netlify-single-host.md): 배포·비용·환경 변수·Cloudflare 전환 절차.
- [과거 Cloudflare 준비](docs/45-public-hosting-preparation.md): 구 호스트의 역사적 배포 근거.
- [작업 규칙](AGENTS.md), [GitHub 개발 절차](docs/07-agentic-workflow.md), [구현 상태](docs/05-implementation-status.md).
- [Netlify 설정](netlify.toml), [Netlify 어댑터](netlify/edge-functions/reptilelink.ts), [기존 Worker 설정](wrangler.jsonc), [GitHub 설정 기준](.github/repository-settings.json).

나중에 상태가 바뀌면 새 점검 시각과 실제 증거를 추가한다. 과거 관측을 최신 사실로 재사용하거나 미검증 항목을 완료로 바꾸지 않는다. 원격에 문서를 게시할 때는 포함할 운영 식별자와 로컬 근거 파일의 공개 범위를 검토하고 저장소의 문서 변경·PR 절차를 따른다.
