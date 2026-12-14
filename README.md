# 실시간 티케팅 시뮬레이터

인기 공연 티켓 오픈 순간처럼 요청이 한꺼번에 몰리는 상황을 재현하는 시뮬레이터입니다.
공연을 골라 대기열에 줄을 서고, 다른 관객과 좌석을 다투고, 제한시간 안에 결제하는 과정을 직접 체험할 수 있습니다.
k6 가상 관객을 같은 회차에 보내면 내 화면에서 좌석이 실시간으로 팔려 나갑니다.

대기열(Kafka), 좌석 선점 동시성 제어(Redis), 결제 제한시간(TTL), 실시간 브로드캐스트(WebSocket)를 핵심으로 다룹니다.

## 시연

![예매부터 취소까지 시연](./docs/demo.gif)

k6 가상 관객 150명과 같은 회차에 줄을 서서 예매하고, 예매를 취소해 좌석이 다시 열리는 과정입니다(250석 공연).

1. 공연을 고르면 새 회차가 열리고 대기열에 들어갑니다. 먼저 온 가상 관객 뒤에서 순번이 줄어듭니다.
2. 좌석 화면에 들어간 뒤 두 번째 가상 관객 80명을 보냅니다. 다른 관객이 잡은 좌석이 WebSocket으로 실시간 회색(결제 진행 중)으로 바뀝니다.
3. 남은 좌석을 선점해 결제하고, 결과 화면에서 예매를 취소합니다. 환불이 먼저 끝난 뒤 좌석이 다시 열립니다.
4. 좌석 화면으로 돌아가면 방금 취소한 좌석(빨간 원)이 다시 선택 가능합니다.

대기열과 좌석 경쟁 구간은 자막에 적은 배속으로 빨리 감았습니다.

## 핵심 구현

| 주제 | 구현 | 기록 |
|---|---|---|
| 대기열 완충 | 입장 요청을 Kafka `entry.requested`에 쌓고, Queue Worker가 설정한 처리량(TPS)으로만 입장시킨다 | [TPS 제한](./docs/trade-offs/2026-10-28-queue-worker-sleep-throttle.md) |
| 대기 순번 | 접수 순서를 Redis Sorted Set에 따로 기록해 `ZRANK`로 순번, 뒤 인원, 예상 대기 시간을 계산한다 | [순번 계산](./docs/trade-offs/2026-10-29-waiting-position-redis-zset.md) |
| 입장 토큰 | 입장이 허용되면 Redis에 TTL 토큰을 발급한다. requestId 단위 `SET NX`라 중복 소비에도 한 번만 발급된다 | [Redis 토큰 vs JWT](./docs/trade-offs/2026-10-28-entry-token-redis-vs-jwt.md) |
| 좌석 동시성 | 좌석 단위 Redis 락(`SET NX PX`)으로 동시 선점 중 1건만 통과시키고, 엔티티 상태 검증으로 이중 방어한다. 결제도 좌석 단위 락으로 한 번에 하나만 진행해 승인이 중복으로 나가지 않는다 | [Redis 락 선택](./docs/trade-offs/2026-10-26-redis-lock-vs-optimistic-lock.md) |
| 결제 TTL | 결제 없이 5분이 지난 좌석은 결제/해제 시점에 거절하고, 스케줄러가 행 잠금으로 찾아 해제한 뒤 `seat.released`를 발행한다 | [스케줄러 vs 만료 이벤트](./docs/trade-offs/2026-10-26-seat-ttl-scheduler-vs-keyspace-notification.md) |
| 예매 취소 | 환불이 성공한 뒤에만 결제를 `REFUNDED`로 바꾸고 좌석을 다시 연다. 결제와 같은 좌석 락과 행 잠금으로 동시 취소에도 환불은 한 번만 나가고, 다시 열린 좌석은 선점 락으로 1명만 잡는다 | [환불 먼저](./docs/trade-offs/2026-11-04-booking-cancel-refund-first.md) |
| 이벤트 발행 보장 | 좌석 확정/해제와 `seat.*` 이벤트를 같은 트랜잭션에 outbox로 기록하고, 발행기가 `FOR UPDATE SKIP LOCKED`로 나눠 가져가 적어도 한 번 발행한다 | [Transactional Outbox](./docs/trade-offs/2026-10-29-transactional-outbox.md) |
| 실시간 반영 | 좌석 상태 변경을 커밋 이후 STOMP로 브로드캐스트하고, 입장 허용은 `entry.granted`를 릴레이해 알린다 | [브로드캐스트 방식](./docs/trade-offs/2026-10-28-websocket-broadcast-after-commit.md) |
| 실패 처리 | Consumer는 3회 재시도 후 DLT로 보내고, 역직렬화할 수 없는 메시지는 재시도 없이 원본 그대로 DLT로 보낸다. 입장 요청 DLT는 1회 자동 재투입하고, 그래도 실패하면 사용자에게 다시 줄 서기를 안내한다 | [재시도/DLT](./docs/trade-offs/2026-10-28-consumer-retry-and-dlt.md), [DLT 재처리](./docs/trade-offs/2026-10-29-dlt-redrive-and-stats.md) |
| 통계 | 입장 허용/결제 완료/결제 실패/시간 초과/예매 취소를 Kafka로 구독해 Redis에 멱등 집계한다(Lua 스크립트) | [DLT 재처리와 통계](./docs/trade-offs/2026-10-29-dlt-redrive-and-stats.md) |
| 부하 제한 | 좌석 수는 서버가 정한 공연 템플릿(50~500석)에서만 나오고, 지난 회차는 24시간 뒤 자동 정리한다 | [공연 템플릿](./docs/trade-offs/2026-10-29-concert-template-runs.md), [회차 정리](./docs/trade-offs/2026-10-29-run-cleanup-scheduler.md) |

## 아키텍처

![아키텍처](./docs/architecture.png)

- 백엔드는 하나의 Spring Boot 앱(모놀리식)입니다. 그림에서는 요청을 받는 부분(REST API, WebSocket)과 Kafka Consumer/스케줄러를 나눠 그렸고, Kafka는 앱 밖의 브로커입니다.
- 회색 선은 HTTP/WebSocket 호출과 저장소 접근, 주황색 선은 Kafka 이벤트입니다. 재시도를 다 쓴 메시지는 각 토픽의 `.DLT`로 갑니다(선 생략).

## 동작 흐름

```
공연 선택 ─ POST /concerts/{id}/runs ─▶ 새 회차(Event) + 좌석 생성
    │
입장 요청 ─ POST /events/{id}/entries ─▶ Redis 대기 줄(순번) ─▶ Kafka entry.requested
    │                                                              │
    │                                   Queue Worker (TPS 제한) ◀──┘  실패 시 재시도 → DLT → 재투입/최종 실패
    │                                         │
대기 화면 ◀─ 1초 폴링(순번/예상 시간) ─────────┤ 입장 토큰 발급(Redis) + entry.granted
          ◀─ WebSocket /topic/entries/{requestId} ─┘
    │
좌석 선택 ─ POST /seats/{id}/hold (X-Entry-Token) ─▶ Redis 락 → HELD ─▶ WebSocket /topic/events/{id}/seats
    │                                                   └ 5분 미결제 → 스케줄러 해제 → seat.released
결제 ─ POST /payments (X-Entry-Token) ─▶ Mock 게이트웨이 ─▶ CONFIRMED + seat.confirmed / AVAILABLE + seat.released
    │
예매 완료 ◀─ GET /events/{id}/stats (통계 Consumer 집계)
    │
예매 취소 ─ POST /payments/{id}/cancel ─▶ 환불 ─▶ AVAILABLE + seat.released ─▶ 좌석 다시 열림(WebSocket)
```

## 부하 테스트: 대기열 적용 전/후



오픈 직후 가상 유저 300명이 동시에 입장해서 좌석 100석을 두고 선점을 시도하는 상황을 k6로 재현했다.



| 지표 | 대기열 적용 전 (`direct.js`) | 대기열 적용 후 (`queue.js`) |

|---|---|---|

| 좌석 선점 요청 p95 | 9.09s | 0.69s |

| 좌석 선점 요청 중앙값 | 6.44s | 6.17ms |

| 입장 요청 p95 | 9.05s | 1.19s |

| 전체 요청 p95 | 9.09s | 1.04s |

| 요청 실패율 | 0% | 0% |

| 대기열 대기 시간 p95 | - | 23.6s |



- **적용 전**: 300명이 토큰을 즉시 받고 동시에 선점을 시도한다. 20개 요청 스레드와 DB 커넥션 5개가 한꺼번에 막혀서 선점 응답이 수 초씩 밀린다. 첫 측정에서는 p95가 12.4s였다.

- **적용 후**: 입장 요청은 Kafka에 쌓이고 Queue Worker가 초당 20명씩만 입장시킨다. 서버에 동시에 들어오는 선점 요청이 줄어서 선점 응답 중앙값이 6ms로 유지된다. 그 대신 사용자는 줄을 서서 기다린다(p95 23.6s).

- 대기열은 서버가 처리할 수 있는 만큼만 들여보내서 "들어온 사용자의 경험"과 서버 안정성을 지키는 구조이고, 기다림은 대기 화면(WebSocket 알림)으로 보여 준다.



**측정 조건**: 한 대의 Windows PC(WSL2)에서 앱(JVM 최대 512MB), Docker의 MySQL 8.4 / Redis 7 / Kafka 3.9(힙 256MB), k6(CPU 1개)를 함께 실행.

작은 서버를 가정해 `server.tomcat.threads.max=20`, `spring.datasource.hikari.maximum-pool-size=5`, `queue.worker.tps=20`으로 제한했다.

같은 PC에서 가상 유저 2,000명으로 대기열 적용 전 시나리오를 돌렸을 때는 요청의 51%가 실패(연결 거부, 60초 타임아웃)했지만, PC 자체가 버티지 못해 적용 후 시나리오는 같은 규모로 측정하지 못했다.

절대 수치보다 같은 조건에서의 전/후 차이를 봐야 한다. 실행 방법은 [`load-generator/README.md`](./load-generator/README.md) 참고.

## 모니터링

k6로 부하를 거는 동안 Grafana 대시보드에서 아래 지표를 5초 단위로 본다. 대기열 지표는 직접 정의했고, 나머지는 Spring Boot actuator가 내보내는 기본 지표다.

| 패널 | 지표 | 보는 것 |
|---|---|---|
| 대기 인원 | `ticketing_queue_waiting` (Redis 대기 줄 크기) | 줄이 얼마나 길어졌는지 |
| 초당 입장 허용 | `ticketing_queue_wait_seconds_count`의 증가율 | 설정값(`queue.worker.tps`)이 아닌 실제 입장 속도 |
| 실제 대기 시간 p50/p95/p99 | `ticketing_queue_wait_seconds` (접수→입장 허용) | 대기 화면의 예상 시간과 실제 대기의 차이 |
| 좌석 선점 결과 | `http_server_requests` (hold, 상태 코드별) | 선점 성공(200)과 경쟁 실패(409), 서버 오류(5xx) |
| 결제 결과 | `ticketing_payments_total` (success/failed/cancelled/refunded) | 승인 거절, 확정 실패로 인한 승인 취소, 예매 취소 |
| API 응답 시간 p95 | `http_server_requests` (경로별) | 어떤 API가 느려지는지 |
| DB 커넥션 | `hikaricp_connections_*` | 커넥션 풀이 병목인지 |
| Kafka 소비 지연, JVM 힙 | Kafka 클라이언트 지표, `jvm_memory_*` | 이벤트 처리 밀림, 메모리 |

지표를 고른 이유는 [모니터링 트레이드오프](./docs/trade-offs/2026-11-12-monitoring-prometheus-grafana.md)에 정리했다.

### 대시보드로 찾은 병목: Redis만 쓰는 조회가 DB 커넥션 풀을 고갈

가상 관객 300명이 대기열에 들어오고, 동시에 결제와 예매 취소를 섞는 부하를 걸었다. 그러자 대기 상태 조회와 좌석 선점에서 500 에러가 났다.

- **원인:** 대기 상태 조회는 Redis만 읽는데, 서비스 클래스의 `@Transactional(readOnly = true)` 때문에 호출마다 DB 커넥션을 잡았다.
- **영향:** 1초 폴링만으로 커넥션 10개가 바닥나, 좌석 선점과 큐 워커의 입장 처리까지 커넥션을 기다렸다.
- **수정:** Redis만 쓰는 두 서비스에서 트랜잭션을 걷어냈다.

| 지표 | 수정 전 | 수정 후 |
|---|---|---|
| 요청 실패율 | 3.43% | 0% |
| 대기 시간 평균 / p95 | 1분 39초 / 3분 3초 | 3.3초 / 6.0초 |
| 최대 입장 속도 | 초당 7.9명 | 초당 25.9명 |
| 대기 상태 조회 p95 | 30초(타임아웃) | 0.08초 |

![수정 후 대시보드](./docs/monitoring-after.png)

수정전 대시보드와 남은 병목(입장 직후 좌석 선점이 몰릴 때의 커넥션 대기)은 [트러블슈팅 기록](./docs/troubleshooting/2026-11-12-redis-only-service-exhausts-db-pool.md)에 정리했다.

## 기술 스택

- **백엔드**: Java 17, Spring Boot 4.1, Spring Data JPA, Spring Kafka, Spring Data Redis, Spring WebSocket(STOMP)
- **인프라**: MySQL 8.4, Redis 7, Kafka 3.9(KRaft), Docker Compose
- **프론트엔드**: React 19, TypeScript, Vite, `@stomp/stompjs`
- **부하 테스트 / 모니터링**: k6, Micrometer, Prometheus, Grafana
- **테스트**: JUnit 5, Mockito, Testcontainers(Redis), EmbeddedKafka, H2

## 실행 방법

### 1. 인프라

```bash
docker compose up -d        # MySQL(root/ticketing) · Redis · Kafka
```

### 2. 백엔드

`backend/src/main/resources/application-local.properties.example`을 `application-local.properties`로 복사하고
DB 계정을 `root` / `ticketing`으로 바꾼다(이 파일은 git에 올라가지 않는다).

```bash
cd backend
./gradlew bootRun           # http://localhost:8080, local 프로필
```

8080 포트가 이미 쓰이고 있다면 `--args='--server.port=18080'`처럼 바꾼다. 기동 시 공연 10개가 자동 등록된다.

### 3. 프론트엔드

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

백엔드 포트를 바꿨다면 `VITE_API_TARGET=http://localhost:18080 npm run dev`로 실행한다.

### 4. 가상 관객 (선택)

화면에 표시된 회차 번호로 k6 가상 관객을 같은 회차에 보낸다.

```bash
k6 run -e EVENT_ID=12 -e VUS=100 load-generator/queue.js
```

### 5. 모니터링 (선택)

```bash
docker compose --profile monitoring up -d   # Prometheus · Grafana
```

Grafana(http://localhost:3000)에 로그인 없이 들어가면 "티케팅 시뮬레이터" 대시보드가 등록되어 있다.
Prometheus는 호스트의 `localhost:8080`을 수집하므로, 앱 포트를 바꿨다면 `monitoring/prometheus/prometheus.yml`의 포트도 같이 바꾼다.

### 테스트

```bash
cd backend
./gradlew test              # Docker 필요 (Redis Testcontainers)
```

## 주요 API

모든 응답은 `{ "success": true, "data": ..., "error": null }` 형식이다.

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/v1/concerts` | 공연 목록 |
| POST | `/api/v1/concerts/{concertId}/runs` | 공연의 새 회차 생성 |
| POST | `/api/v1/events` | 이벤트 직접 생성 (k6용, 최대 500석) |
| GET | `/api/v1/events/{eventId}` | 회차 조회 |
| POST | `/api/v1/events/{eventId}/entries` | 입장 요청 (대기열, 202) |
| GET | `/api/v1/events/{eventId}/entries/{requestId}` | 입장 상태: 대기 순번/예상 시간, 토큰, 실패 |
| POST | `/api/v1/events/{eventId}/entries/direct` | 대기열 없이 즉시 입장 (부하 비교 기준선용, `local`/`bench` 프로필에서만 열림) |
| GET | `/api/v1/events/{eventId}/seats` | 좌석 현황 |
| POST | `/api/v1/seats/{seatId}/hold` | 좌석 선점 (`X-Entry-Token` 헤더 필요) |
| POST | `/api/v1/seats/{seatId}/release` | 선점 해제 (`X-Entry-Token` 헤더, 선점자 본인만) |
| POST | `/api/v1/payments` | Mock 결제 `{ "seatId": 1 }` (`X-Entry-Token` 헤더, 선점자 본인만) |
| POST | `/api/v1/payments/{paymentId}/cancel` | 예매 취소, 환불 후 좌석 다시 열기 (`X-Entry-Token` 헤더, 결제한 본인만) |
| GET | `/api/v1/events/{eventId}/stats` | 회차 통계 |

WebSocket(STOMP) 엔드포인트는 `/ws`이고, `/topic/entries/{requestId}`(입장 허용), `/topic/events/{eventId}/seats`(좌석 상태)를 구독한다. 같은 Origin의 접속만 받으며, 화면을 다른 도메인에서 서비스하면 `websocket.allowed-origin-patterns`에 그 Origin을 넣는다.

## Kafka 토픽

| 토픽 | 발행 | 구독 |
|---|---|---|
| `entry.requested` | 입장 요청 접수 | Queue Worker |
| `entry.requested.DLT` | 재시도 소진 | DLT 재처리 Consumer |
| `entry.granted.DLT`, `seat.*.DLT` | 통계/릴레이 재시도 소진 | 통계 DLT 재집계 Consumer |
| `entry.granted` | 입장 허용 | WebSocket 릴레이, 통계 |
| `seat.confirmed` | 결제 완료 | 통계 |
| `seat.released` | 결제 실패 / 시간 초과 해제 / 예매 취소 | 통계 |

## 프로젝트 구조

```
backend/src/main/java/com/ticketing/api
├── domain
│   ├── concert   공연 템플릿, 회차 생성
│   ├── event     회차, 지난 회차 정리
│   ├── queue     입장 요청/대기 순번/입장 토큰, Queue Worker, DLT 재처리
│   ├── seat      좌석, Redis 락, TTL 해제, WebSocket 브로드캐스트
│   ├── payment   Mock 결제
│   ├── outbox    seat.* 이벤트 기록/발행 (Transactional Outbox)
│   └── stats     통계 Consumer
└── global        Kafka/WebSocket 설정, 공통 응답, 예외 처리
frontend/src
├── pages         공연 목록, 대기, 좌석 선택, 결제, 예매 완료
└── shared        API 클라이언트, STOMP 훅, 공통 UI
load-generator    k6 시나리오 (direct.js / queue.js)
monitoring        Prometheus 수집 설정, Grafana 데이터소스/대시보드 프로비저닝
```

## 문서

- 설계: [`DESIGN.md`](./DESIGN.md)
- 도메인 정의: [`docs/domain`](./docs/domain)
- 기술 선택과 트레이드오프: [`docs/trade-offs`](./docs/trade-offs)
- 트러블슈팅: [`docs/troubleshooting`](./docs/troubleshooting)
- 작업 규칙: [`CLAUDE.md`](./CLAUDE.md)

## 범위 밖 / 남은 과제

- 배포 환경 구성: 로컬(docker-compose) 실행까지만 다룬다
- 입장 직후 좌석 선점이 한꺼번에 몰리면 DB 커넥션 대기가 생긴다(선점 p95 약 12초, 타임아웃 없음). 선점 트랜잭션 범위나 커넥션 풀 크기 조정이 다음 개선 후보다
- 사용자 인증 없음: 입장 토큰은 requestId를 아는 사람이 조회할 수 있다
- 기본 프로필이 `local`이라 대기열 우회 API(`entries/direct`)가 열려 있다. 배포 시에는 `local`/`bench`가 아닌 프로필로 실행해야 한다
- 통계 DLT 재집계까지 실패한 메시지는 error 로그와 DLT 원본으로 수동 처리한다. WebSocket 릴레이 실패는 대기 화면 폴링(1초)으로 대체하고 재처리하지 않는다
- 
