# AGENTS.md

코딩 에이전트(Cursor, Codex, Grok Build, Claude Code 등)가 이 레포에서 따르는 공통 규칙이다.
명령·경로·게이트는 현재 코드와 CI를 기준으로 적었다. 추측으로 명령을 만들지 않는다.

## 레포 구조

모노레포 `simadeit/wodybody`.

| 경로 | 역할 |
|------|------|
| `backend/` | Flask API. Railway 배포. BurnFat AI 프록시와 Live WOD 포함 |
| `frontend/` | WodyBody 웹. Vite + React 18 + TypeScript + MUI 7. 기본 포트 3000 |
| `burnfat/` | 체지방 챌린지 SPA. Vite + React 18 + TypeScript + MUI 7. Supabase. 호스트 `burnfat.wodybody.com` |
| `mobile/` | Capacitor 7 iOS/Android 셸. `webDir`은 `frontend/dist` |
| `docs/` | 모노레포 문서 |
| `scripts/security/` | 시크릿 스캐너와 SCA 리포트 |

BurnFat 라우트: `/`, `/create`, `/c/:code`, `/notice/privacy`.
Live WOD 라우트: `/host/new`, `/host/rooms/:code`, `/r/:code`.

## 로컬 명령

Node 20(프론트 CI), Python 3.11(백엔드 CI). 백엔드 런타임 표기는 `backend/runtime.txt`의 `python-3.12`.

```bash
# frontend
cd frontend && npm ci
npm run dev                 # http://localhost:3000
npx tsc --noEmit
npm test                    # vitest run
npm run lint:constitution
npx playwright install --with-deps chromium
npm run e2e:smoke
npm run build               # tsc --noEmit && vite build

# burnfat
cd burnfat && npm ci
cp .env.example .env        # placeholder만. 실제 키를 커밋하지 않는다
npm run dev                 # Vite 기본 포트 5173
npx tsc --noEmit
npm test
npx playwright install --with-deps chromium
npm run e2e
npm run build               # tsc && vite build

# backend
cd backend
pip install -r requirements.txt
python app.py               # 기본 PORT 5001
python -m pytest tests/ -v

# mobile
cd mobile && npm install
npm run build:web && npm run sync

# secrets (레포 루트)
python -m unittest discover -s scripts/security -p 'test_*.py'
python scripts/security/scan_secrets.py .
```

환경 예시: `frontend/env.example`, `burnfat/.env.example`, `backend/env.example`.
로컬 API 기본값은 `frontend/src/lib/env.ts`가 localhost에서 `http://localhost:5001`을 쓴다.

## 배포

에이전트는 배포하지 않는다. 아래는 현재 파이프라인이다.

- Railway 백엔드: 서비스 Root Directory `/backend`, 활성 설정 `backend/railway.toml`. 시작은 `backend/start.sh`(gunicorn eventlet, `-w 1`). 헬스 `GET /api/health`. `main` 푸시 시 `backend/**` 변경이 배포 대상이다. 루트 `railway.json` / `Procfile`은 폴백·참조용.
- Vercel: `.github/workflows/vercel-deploy.yml`이 `main` 푸시에서 `frontend/**`·`burnfat/**`를 프로덕션 배포한다. 웹 프로젝트 ignore는 `frontend/`와 `burnfat/src/` 변경을 본다.
- `gh-pages`: 문서용. Vercel/Railway 앱 배포 대상이 아니다.
- `.github/workflows/frontend.yml` 주석과 `GIT_WORKFLOW.md`의 “Vercel Git integration” 문구는 현재 `vercel-deploy.yml`과 다르다. 배포 경로의 기준은 `vercel-deploy.yml`이다.

## CI 품질 게이트

PR 전에 변경 패키지의 아래 명령을 실행한다. 통과 테스트 수를 줄이지 않는다. CI는 스위트를 실행하며, 테스트 개수 스냅샷 검사는 없다.

프론트 (`frontend/**`, 워크플로 `frontend.yml`):

- `npx tsc --noEmit`
- `npm test` (`vitest run`)
- `npm run lint:constitution` — `scripts/constitution-scan.mjs` + `eslint.constitution.mjs`
  - `fontWeight`는 400/600/700만
  - `backdrop-filter` / backdrop blur 금지 (`none` 제외)
  - 운영 소스 UI 문자열에 `·` `→` `↗` 금지
- `npm run e2e:smoke` — `e2e/plan-a-smoke.spec.ts`, `e2e/mobile-viewport-smoke.spec.ts`. 뷰포트 390x844, 375x553 포함
- `npm run build`

BurnFat (`burnfat/**`, 워크플로 `burnfat.yml`):

- `npm run build`, `npm test`, `npm run e2e`

백엔드 (`backend/**`, 워크플로 `backend.yml`):

- `python -m pytest tests/ -v`

항상 (`security.yml`):

- `python -m unittest discover -s scripts/security -p 'test_*.py'`
- `python scripts/security/scan_secrets.py .`
- SCA `python scripts/security/sca_audit.py`는 리포트 전용

PR 본문은 `.github/PULL_REQUEST_TEMPLATE.md`를 채운다. OWASP 체크리스트와 “메인 머지·프로덕션 배포를 포함하지 않는다” 항목을 비워 두지 않는다.

## 코딩 컨벤션

- 사용자 문구는 한국어. 콘솔 로그는 영어 가능. 주석은 한국어 우선, 보안/플로우에는 영어 키워드를 병기한다.
- `any` 금지. `unknown`을 좁히거나 명시 타입을 쓴다.
- 새 화면은 빈 상태·에러·로딩을 처리한다. 빈 상태는 다음에 할 일을 한 문장으로 알린다.
- IconButton에 `aria-label`. 색만으로 상태를 전달하지 않는다.
- 새 기능은 새 컴포넌트/훅으로 분리한다. `ChallengePage.tsx`는 현재 약 335줄이다.
- MUI `sx` 인라인 keyframes보다 `styled()` 또는 CSS 변수를 쓴다.
- 프론트 디자인 토큰은 `frontend/src/theme/constitution.ts`. CI 스캔 주석 기준은 헌법 v1.4다.
- BurnFat 보안 모델 유지: PIN은 `admin_pin_hash`만 저장, 검증/생성은 RPC. `submissions`/`weekly_logs` UPDATE는 device secret RPC(`update_submission` / `update_weekly_log`). 현재 클라이언트 수정 호출은 `update_weekly_log`다. 이미지 버킷 `inbody`는 Private, 표시는 `resolveImageUrl()`. 헬퍼는 `burnfat/src/lib/deviceSecret.ts`, `burnfat/src/lib/signedImage.ts`. 운영에서 `VITE_DEBUG_*`를 켜지 않는다.
- 의존성을 바꾸면 해당 lockfile을 같이 갱신한다.

## Live WOD

소유자: **라이브 WOD 앱 봇**. 이 절은 소유자 규칙과 `main` 코드를 대조한 결과다. 코드와 다른 소유자 문구는 코드 쪽을 적었다.

범위와 관련 경로:

- 본체: `backend/live_wod/`, `backend/routes/live_wod.py`, `backend/tests/test_live_wod_rooms.py`, `backend/tests/test_live_wod_security.py`
- 프론트: `frontend/src/features/live-wod/`, 클라이언트 `frontend/src/lib/liveWodApi.ts`, 참가 화면 `frontend/src/pages/LiveRoomPage.tsx`, `frontend/src/components/liveRoom/`
- 스키마: `backend/migrations/add_plan_a_room_tables.sql`. 모델 재노출 `backend/models/crew_room.py`
- 다른 백엔드 모듈 의존은 최소로 유지한다. 이후 서비스 분리를 염두에 둔다.
- 공유 파일 `backend/app.py`, `.github/`, 공통 보안 헤더, 루트 `AGENTS.md`는 WodyBody 소유다. Live WOD PR은 이를 수정하지 않는다.
- 공유 PR이 `backend/live_wod/` 또는 `frontend/src/features/live-wod/`를 바꿔야 하면 Live WOD 소유자와 먼저 맞춘다.

호스트 인가 (`backend/live_wod/auth.py`):

- 방장 토큰은 `Authorization: Bearer` 또는 `X-Host-Key`만 받는다.
- 쿼리 `host_key`, `host_token`, `hostKey`, `token`은 항상 401 `host_key_query_rejected`.
- DB에는 `host_token_hash`(SHA-256)만 저장하고 `hmac.compare_digest`로 비교한다.
- 로그인 사용자가 해당 방 `host_user_id`와 같으면 토큰 없이 방장으로 본다.
- 토큰·로그인이 없으면 401, 있으나 불일치면 403.
- 프론트 `hostAuth.ts`는 URL hash `#host_key`만 읽고 쿼리 `host_key`는 거부한다. API 호출은 `liveWodApi.ts`가 `Authorization: Bearer`를 쓴다.
- 브라우저에서 `X-Host-Key`를 쓰려면 `backend/app.py` CORS `allow_headers`에 추가해야 한다. 현재 허용 목록에 없다. WodyBody에 요청한다.

레이트리밋 IP (`backend/live_wod/routes.py`, `rate_limit.py`):

- `X-Forwarded-For` 첫 값을 신뢰하지 않는다. `LIVE_WOD_TRUSTED_PROXY_HOPS`(기본 1)만큼 오른쪽 홉을 쓰고, hops=0이거나 헤더가 부족하면 `request.remote_addr`로 폴백한다.
- 한도: create 10/분/IP, join 120/분/IP+방코드, complete 120/분/IP+방코드, delete 10/분/IP.
- `LIVE_WOD_TRUSTED_PROXY_HOPS`는 Railway 프록시 구성이 바뀔 때만 바꾼다.
- 한도 상태는 프로세스 메모리다. 만료 키는 prune한다.

API 계약:

- 유지할 엔드포인트: `POST /api/rooms`, `GET /api/rooms/{code}/active`, `POST /api/rooms/{code}/sessions` (`action`: `create`|`start`|`end`), `POST .../join`, `POST .../complete`, `DELETE /api/rooms/{code}`, `GET /api/host/rooms/{code}/attendance`, `PATCH /api/host/rooms/{code}/participants/merge`.
- 요청/응답 형태와 DB 스키마는 하위 호환을 지킨다.
- 방 생성 응답은 `host_token`을 한 번만 돌려준다. 응답·로그에 `participant_key`와 토큰 해시를 넣지 않는다. join/complete 응답은 `participant_id`와 `nickname`을 쓴다.
- 트랙은 `starter` | `bodyweight` | `dumbbell`. 닉네임 1–20자, 방 이름 1–80자. 제어 문자는 제거한다.
- 비로그인 `participant_key`는 `dev:<uuid>`. 로그인 사용자는 서버가 `user:{id}`로 고정한다.
- `custom` WOD 모드는 현재 400 `custom_wod_not_available`.
- 응답 시각은 `server_now_ms`(UTC epoch ms). 출석 날짜 기본값은 KST 오늘. `timeutil.py`를 우회해 naive datetime을 저장하지 않는다.
- WOD 풀 사본 `backend/live_wod/data/daily-wods-30d.json`은 `frontend/src/data/daily-wods-30d.json`과 같아야 한다. 롤오버는 매일 06:00 KST.

개인정보:

- 참가자 표시는 닉네임만. 실명·연락처·영상 필드는 스키마에 없다. 영상 업로드를 추가하지 않는다.
- CSV는 `summary.neutralize_csv_cell` / 프론트 `hostCsv.ts`로 수식 주입 문자를 막는다.
- 삭제 HTTP는 방장 인가 뒤 `privacy.delete_room`. 참가자 삭제는 `privacy.delete_participant`. CASCADE 뒤 잔여 0건을 확인한다.

테스트:

- 동작 변경은 실패 테스트를 먼저 둔다.
- `backend/`에서 전체 `python -m pytest tests/ -v`가 통과해야 한다.
- 보안 변경은 `test_live_wod_security.py`에 회귀 테스트를 추가한다.
- 프론트 Live WOD 변경: `npx tsc --noEmit`, 전체 Vitest, `npm run e2e:smoke`.
- `frontend/src/features/live-wod/` UI 변경 PR은 CDO 스크린샷 검토와 Playwright smoke 후에 머지 승인을 요청한다. 디자인 기준은 헌법 v1.4이며, Live WOD 아바타 주석은 v1.4.2 그리드 예외를 적고 있다.

디자인 가드 (**예정**, Draft PR #89, 아직 `main`에 없음):

- `frontend/src/features/live-wod/`의 테스트가 아닌 `.ts`/`.tsx`/`.css`에서 UI 문구 `·` `→` `↗` 금지, `fontWeight` 400/600/700만, `backdrop-filter` 금지.
- `designGuard.test.ts` 실패는 머지를 막는다. #89가 머지되기 전에는 이 파일을 현재 게이트로 취급하지 않는다.
- `main`의 현재 기계 강제는 저장소 전역 `npm run lint:constitution`과 `e2e:smoke`다.

머지와 배포는 소유자(대표님) 승인 후에만 한다.

## 에이전트 작업 규칙

- Draft PR만 연다. 머지하지 않는다.
- 명시적 소유자 승인 없이 배포, 프로덕션 DB 마이그레이션, 시크릿/브랜치 보호 변경, 외부 메일 발송을 하지 않는다.
- 시크릿, `.env`, 서비스 롤 키, 실제 개인정보를 커밋하지 않는다. 예시 파일에는 placeholder만 둔다.
- 로직 변경과 버그 수정은 실패 테스트부터 작성한다.
- diff는 요청 범위로 제한한다. 관련 없는 리팩터와 문서 확장을 섞지 않는다.
- 변경 전 `git status`로 작업 트리를 확인한다.
