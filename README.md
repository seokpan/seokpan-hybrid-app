# seokpan-hybrid-app

**「石나가는 판단(SeokPan)」은 같은 팀의 플레이어들이 매 턴 투표로 한 수를 정하는 실시간 오목 서비스입니다.** 이 저장소는 2차 프로젝트의 프론트엔드와 백엔드 소스, 테스트, 컨테이너 이미지 빌드와 배포 버전 갱신 코드를 관리합니다.

[1차 프로젝트](https://github.com/seokpan/seokpan-app)에서 온프레미스 Kubernetes에 구축한 서비스를 **Red Hat OpenShift Service on AWS**(ROSA)에 배포했습니다. 2차에서는 배포 환경별로 DB와 Valkey의 접속 대상을 검증하도록 변경했습니다. 또 승리한 수를 저장한 직후 해당 팀이 전원 퇴장하면 승패가 뒤바뀌는 오류를 로컬에서 재현하고 수정했습니다.

[전체 아키텍처](https://github.com/seokpan/seokpan-hybrid-docs#architecture) · [승패 판정 오류와 수정 과정](backend/docs/turn-departure-finalization.md) · [ROSA 배포와 게임 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md)

## 애플리케이션 개요

![브라우저에서 보낸 투표를 FastAPI가 처리하고 MariaDB와 Valkey에 반영하는 순서와 흑의 9번째 수 직후 퇴장 사례](docs/images/seokpan-hybrid-app.svg)

[구성도 확대](docs/images/seokpan-hybrid-app.svg) · [게임 방법](frontend/docs/game-help.md) · [투표 API](backend/src/seokpan/api/game.py) · [턴 마감 처리](backend/docs/turn-resolution-runner.md)

1. **투표** — 브라우저는 화면과 같은 호스트의 `/api/v1/games/{game_id}/turns/{turn_no}/vote`로 요청을 보냅니다. `PUT`으로 좌표를 선택하고 `DELETE`로 투표를 취소합니다.
2. **착수 결정** — 여러 백엔드가 동시에 턴 마감을 감지하면 처리 권한(Lease)을 얻은 작업자가 투표 결과를 확정합니다. 가장 많은 표를 받은 좌표에 돌을 놓고, 동률이면 서버가 그중 하나를 선택합니다. 투표가 없으면 한 턴을 넘기고, 두 턴 연속 0표면 양 팀 모두 패배합니다.
3. **기록과 화면 갱신** — 확정된 수를 MariaDB에 먼저 저장합니다. 이 수로 경기가 끝났다면 결과도 함께 기록합니다. 그다음 Valkey의 보드와 진행 상태를 갱신합니다. 브라우저는 [로비와 방의 WebSocket](backend/docs/lobby-room-websocket.md)으로 변경을 전달받고, 버전이 어긋나면 HTTP로 최신 상태를 다시 조회합니다.

## 2차 프로젝트에서 달라진 점

| 영역 | 주요 변경 | 관련 코드와 기록 |
| --- | --- | --- |
| 접속 대상과 인증 | `SEOKPAN_CONNECTION_PROFILE`의 기본값은 `legacy`입니다. `cloud`, `lab`, `recovery`에서는 승인된 호스트와 포트, DB 이름을 접속 설정과 대조합니다. TLS 인증서와 호스트 이름을 확인하고 Valkey 인증 토큰은 접속 URL과 분리합니다. | [연결 설정](backend/docs/hybrid-connections.md) · [App #1](https://github.com/seokpan/seokpan-hybrid-app/issues/1) |
| DB 연결 수 | 백엔드 프로세스마다 회원용과 게임용 연결 풀을 따로 사용합니다. 풀 크기와 추가 연결 한도, 대기 시간을 설정할 때는 세 값을 함께 검증하고 무제한 풀을 허용하는 크기 `0`을 거부합니다. | [입력 검증](backend/src/seokpan/database_pool.py) · [PR #43](https://github.com/seokpan/seokpan-hybrid-app/pull/43) |
| 게임 화면 | 데스크톱에서 방 정보를 한 줄로 배치해 보드와 채팅 공간을 확보했습니다. 경기 결과 창을 닫은 뒤에도 요약을 보고 다시 열 수 있습니다. | [화면 변경](https://github.com/seokpan/seokpan-hybrid-app/pull/22) |
| 브라우저 시험 | 공유 환경에서 회원 2명과 게스트 1명이 고유한 비공개 방에 참여합니다. 로비의 전체 접속자 수에 의존하지 않고 각 클라이언트의 화면과 WebSocket 메시지를 확인합니다. | [시험 절차](frontend/docs/external-browser-functional.md) · [PR #46](https://github.com/seokpan/seokpan-hybrid-app/pull/46) |

클라우드에서는 **Amazon RDS for MariaDB**에 회원과 경기 기록을 저장하고 **Amazon ElastiCache for Valkey**에서 세션, 방, 투표와 보드 상태를 공유합니다. Valkey에 접속할 때는 기존 `redis-py` 클라이언트와 `SEOKPAN_REDIS_*` 환경변수를 그대로 사용합니다.

### 승리한 수를 두고도 기권패로 기록된 이유

로컬에서 재현한 대국에서 흑은 **9번째 수로 E1**에 돌을 놓아 오목을 완성했습니다. 이 수가 DB에 저장된 직후, 경기 결과를 기록하기 전에 흑 팀 두 명이 모두 퇴장했습니다. 퇴장 처리 코드는 아직 **8수까지만 반영된 보드**를 보고 흑의 기권패를 먼저 기록했습니다.

- **착수 확정 중**(`RESOLVING`)에는 턴 처리 작업자가 이미 저장된 수를 바탕으로 경기 결과와 보드를 먼저 반영합니다. 경기가 계속될 때만 다음 투표 단계에서 퇴장을 처리합니다.
- **투표 중**(`VOTING`)에는 현재 방의 참가자를 다시 확인합니다. 한 팀이 모두 퇴장했다면 종료 사유와 승자를 Valkey에 기록합니다. 도중에 작업자가 바뀌어도 이 결정을 이어받습니다.

[턴 처리 코드](backend/src/seokpan/game/application/resolution.py) · [퇴장 처리 Lua 스크립트](backend/src/seokpan/persistence/redis/vote_scripts.py)

[회귀 테스트](backend/tests/application/test_departure_turn_fence.py)에서는 흑의 승리가 유지되는지 확인했습니다. [Lua 통합 테스트](backend/tests/integration/test_departure_redis_lua.py)는 로컬 Redis OSS 7.2.4에서 실행했습니다. ROSA에서 여러 Pod가 동시에 턴 마감과 퇴장을 처리하는 [경쟁 상황 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_FINAL_SCOPE_DISPOSITION_20261021.md)은 수행하지 않았습니다.

## 저장소 구조

| 경로 | 역할 |
| --- | --- |
| [frontend/](frontend/) | React, TypeScript, Vite 기반 화면과 브라우저 시험, [Nginx 설정](frontend/nginx.conf) |
| [backend/](backend/) | FastAPI 기반 HTTP·WebSocket API, 게임 규칙, SQLAlchemy를 통한 DB 접근과 Valkey 연동 |
| [scripts/](scripts/) | 이미지 버전과 소스 커밋 연결, 환경별 [GitOps 변경 요청 생성](scripts/promote_gitops.py) |
| [Jenkinsfile](Jenkinsfile) · [이미지 파이프라인](Jenkinsfile.image-pipeline) | 소스 검사와 컨테이너 이미지 빌드, 스캔, 기동 확인 |
| [docs/](docs/) | [CI 검사 절차](docs/ci-verification.md)와 [Lua 회귀 테스트 실행 조건](docs/HYBRID_LUA_REGRESSION.md) |

## 이미지 빌드와 배포

Jenkins의 [빌드 #11](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/T21/jenkins-build-scan-smoke-20261014-01/summary.md)에서 프론트엔드와 백엔드 이미지를 빌드하고 스캔했습니다. 두 컨테이너의 `/health/live`가 HTTP 200을 반환하고 Harbor와 Amazon ECR의 이미지 다이제스트가 일치하는지 확인했습니다.

기본 설정(`PROMOTION_MODE=OFF`)에서는 GitOps PR을 만들지 않습니다. `WRITE` 모드로 실행한 [빌드 #13](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/T21/jenkins-promotion-write-20261014-01/summary.md)에서는 앞서 검증한 이미지를 재사용해 [Recovery PR #48](https://github.com/seokpan/seokpan-hybrid-gitops/pull/48)과 [Cloud PR #49](https://github.com/seokpan/seokpan-hybrid-gitops/pull/49)를 생성했습니다. 두 PR을 병합해 환경별 이미지 버전을 확정했습니다.

ROSA에서는 Argo CD로 앱을 동기화했고, 복구 환경에서는 [Valkey 단독 기동](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/evidence/B06-VALKEY-01/b06-valkey-20261016-01/summary.md)까지 확인했습니다.

## 환경별 검증 결과

| 환경 | 확인한 내용 |
| --- | --- |
| [OCP Lab](https://github.com/seokpan/seokpan-hybrid-app/issues/4#issuecomment-6145407122) | 외부 브라우저 클라이언트 3개로 대국 진행, 참여자 간 화면 일치, 새로고침 후 재연결, 게스트 참여와 방장 승계를 확인했습니다. |
| [ROSA Cloud](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) | 프론트엔드와 백엔드 각각 3개 Pod를 기동했습니다. 새 테스트 DB에서 클라이언트 6개를 방 2개에 나눠 180초간 관측한 결과, **상태 조회 169건과 투표 24건이 모두 성공**했습니다. |

[별도 부하 시험](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/HPA_ATTEMPT04_VERIFIED_RESULTS_20261021.md)에서는 게스트가 로비와 랭킹을 조회하는 상황을 시험했습니다. 가상 사용자 200명 구간은 로비 조회 200건 중 16건의 응답을 확인하지 못해 조기 중단했습니다.

기존 데이터 이관과 운영 서비스 전환은 [이번 시험 범위](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_FINAL_SCOPE_DISPOSITION_20261021.md)에서 제외했습니다. 전체 애플리케이션의 복구와 복구 시간도 검증하지 않았습니다. 시험을 마친 뒤 [ROSA 클러스터를 삭제](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_ROSA_FINAL_CLOSEOUT_20261021.md)했습니다.

<details>
<summary>로컬에서 소스 검사하기</summary>

저장소 루트에서 실행합니다. 프론트엔드는 Node.js 24와 npm 12, 백엔드는 Python 3.13.15와 uv 0.12.5를 사용합니다.

```bash
# 프론트엔드 타입 검사와 빌드
(
  cd frontend && npm ci && npm run typecheck && npm run build
)

# 백엔드 기본 테스트
(
  cd backend && uv sync --locked && uv run pytest
)
```

외부 브라우저 시험과 실제 Redis를 사용하는 Lua 검사는 별도의 준비가 필요합니다. 접속 비밀번호와 인증 토큰은 외부에서 공급합니다. 회원용과 게임용 DB 계정을 분리하고 스키마 변경용 계정은 마이그레이션 프로세스에만 전달합니다.

[프론트엔드 실행 안내](frontend/README.md) · [백엔드 실행 안내](backend/README.md) · [기동 시 DB와 Valkey 연결 검사](backend/src/seokpan/production.py)

</details>

<details>
<summary>1차 소스 이관 기준, 이력 보존과 프로젝트 종료 기록</summary>

2026년 10월 2일에 1차 App의 `7fce757`을 이관 기준으로 선택했습니다. [이관 기준](MIGRATION_SEED.md)과 [이관 당시 README](README.phase1.md)에서 출처를 확인할 수 있습니다.

1차 커밋 이력, 이관 당시의 병합 커밋, 2차 초기 수정분을 포함한 총 78개 커밋을 [이력 보존 브랜치](https://github.com/seokpan/seokpan-hybrid-app/tree/reference/app-migration-history-20261002) (`c837120c25c34b88bf6c6ee8e122ff50cbff062d`)에 보존합니다. 이 브랜치는 이동하거나 일괄 삭제하지 않습니다. `main`의 보호 규칙에 따라 Squash 방식으로 병합하므로 `main`만 복제하면 보존 이력이 모두 포함되지 않습니다.

2026년 10월 21일 [종료 기록](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/B_ROSA_FINAL_CLOSEOUT_20261021.md)에 따라 ROSA 담당자가 관리한 클러스터와 잔여 자원, 모니터링 스냅샷 4개의 삭제를 확인했습니다. 공통 인프라와 다른 담당자의 자원은 확인 범위에서 제외했습니다. 이전 문서의 실행 대기 항목은 당시 기록이며, 최종 상태는 종료 기록과 실제 시험 결과를 기준으로 합니다.

[이관과 사용자 경로 검토](https://github.com/seokpan/seokpan-hybrid-app/issues/4) · [이미지 파이프라인 전환](https://github.com/seokpan/seokpan-hybrid-app/issues/2) · [최종 실행 기록 대조](https://github.com/seokpan/seokpan-hybrid-docs/pull/140)

</details>

## 저장소 간 관계

정태훈은 애플리케이션 이관과 수정, 외부 브라우저 시험과 ROSA 배포를 담당했습니다. 최유준은 Jenkins 이미지 파이프라인과 레지스트리 연동을 담당했습니다. [팀 전체 역할과 인계 기준](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/TEAM_WORK_AND_HANDOFF_GUIDE.md#role-navigation)

- [seokpan-hybrid-infra](https://github.com/seokpan/seokpan-hybrid-infra)에서 AWS 기반 자원과 ROSA 클러스터를 구성합니다.
- [seokpan-hybrid-gitops](https://github.com/seokpan/seokpan-hybrid-gitops)에서 환경별 이미지와 배포 설정, Argo CD 동기화 대상을 관리합니다.
- [seokpan-hybrid-docs](https://github.com/seokpan/seokpan-hybrid-docs)에서 [상세 설계](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/design/03_DETAILED_DESIGN.md)와 [구현 및 검증 기록](https://github.com/seokpan/seokpan-hybrid-docs/blob/main/execution/05_IMPLEMENTATION_AND_VALIDATION.md)을 확인할 수 있습니다.
