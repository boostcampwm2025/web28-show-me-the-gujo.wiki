# SSE 및 분석 로딩

### 1. 실시간 진행 상태 전달 방식 선택 (SSE vs WebSocket vs 폴링)

**고민**

분석은 백그라운드에서 수 분~수십 분 걸리므로, 클라이언트에 “지금 어느 단계인지”를 실시간으로 보여줘야 했다. 이걸 어떤 방식으로 할지 정해야 했다.

**검토한 방식**

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| **폴링** | 구현 단순, 방화벽 친화적 | 지연·부하 증가, 불필요한 요청 많음 |
| **WebSocket** | 양방향, 저지연 | 우리는 서버→클라이언트 단방향만 필요, 구현·인프라 부담 큼 |
| **SSE** | 서버→클라이언트 단방향에 최적, HTTP 기반으로 단순, 브라우저 `EventSource` 지원 | 양방향 통신은 부적합 (우리 요구사항과 무관) |

**결정**

- 진행 상태는 서버 → 클라이언트 단방향만 필요하므로 **SSE**를 선택했다.
- NestJS `@Sse()` 데코레이터와 RxJS `Observable`을 사용해 스트림을 반환하는 방식으로 구현했다.

---

### 2. `analysisId`별 스트림 분리 및 수명 관리

**고민**

여러 사용자가 동시에 분석을 요청하면, 각 요청마다 서로 다른 `analysisId`에 대한 이벤트만 해당 클라이언트에 전달되어야 한다. 한 스트림에 모든 분석 이벤트가 섞이면 안 된다.

**해결**

- **ProgressPublisher**에서 `analysisId`를 키로 하는 `Map<string, Subject<>>`로 스트림을 관리했다.
- 클라이언트가 `GET /analyses/:analysisId/events`로 SSE 연결할 때, 해당 `analysisId`에 대한 Subject가 없으면 `createStream(analysisId)`로 새로 만들고, 있으면 기존 Subject를 재사용한다.
- 분석 **완료** 또는 **실패** 시 해당 `analysisId`의 Subject에 `complete()`를 호출하고 Map에서 제거해, 스트림과 메모리를 정리했다.

이렇게 해서 “어떤 분석의 진행 이벤트를 어느 스트림으로 보낼지”가 명확해졌고, 다중 분석 동시 진행 시에도 이벤트가 섞이지 않는다.

---

### 3. 백엔드 이벤트와 SSE 스트림 연결 (파이프라인 → 클라이언트)

**고민**

분석 파이프라인(PipelineRunner)은 단계별로 “Step 시작 / Step 완료 / 전체 완료 / 실패”를 알려줘야 하는데, 이걸 SSE로 보내려면 파이프라인 코드와 SSE 발행 로직이 결합되지 않아야 했다. 파이프라인은 “이벤트를 발생시키기만” 하고, “누가 그 이벤트를 SSE로 보낼지”는 별도 계층에서 처리하고 싶었다.

**해결**

- **EventEmitter2** 기반의 도메인 이벤트를 정의했다.
    - `analysis.step.started`, `analysis.step.completed`, `analysis.completed`, `analysis.failed`
- **AnalysisEmitter**가 파이프라인(및 실패 처리 로직)에서 호출되며, Redis 상태 저장 + `EventEmitter2.emit(이벤트명, payload)`만 수행한다.
- **ProgressPublisher**가 `@OnEvent(이벤트명)`으로 해당 이벤트를 수신해, `analysisId`에 해당하는 Subject에만 `next(페이로드)`로 넣는다.
- **SseService**는 “해당 analysisId의 Subject를 Observable로 노출하고, 메시지를 `data: JSON.stringify(...)` 형태로 변환”하는 역할만 한다.

그래서 “파이프라인은 이벤트만 발생 → ProgressPublisher가 analysisId별 스트림으로 전달 → SseService가 HTTP SSE 형식으로 내보냄”이라는 한 방향 흐름이 유지된다.

### 4. 프론트엔드: 연결 종료 및 정리

**고민**

사용자가 분석 로딩 화면에서 이탈하거나, 완료/실패로 SSE를 더 이상 쓸 필요가 없을 때 연결을 닫고, 메모리 누수가 나지 않게 해야 했다.

**해결**

- **completed** / **failed** 수신 시 `eventSource.close()` 호출.
- `useEffect`의 cleanup 함수에서 `eventSource?.close()` 호출해, 컴포넌트 언마운트 시 항상 SSE 연결을 닫았다.
- 서버 측은 “스트림 complete + Map에서 제거”로 위 2번에서 정리했기 때문에, 클라이언트가 먼저 떠나도 해당 analysisId 스트림은 완료 시점 또는 이후 정리 로직에서 제거된다.

---

### 5. 예상 소요 시간 및 단계별 메시지

**고민**

분석이 오래 걸리므로, “지금 뭐 하는 중인지”, “대략 얼마나 더 걸릴지”를 보여주면 UX가 좋아진다.

**해결**

- 백엔드에서 오는 `step`, `message`만으로는 “남은 시간”을 정확히 알 수 없어, 프론트에서 **단계별 예상 소요 시간** 을 상수로 두었다.
- `step_completed`가 올 때마다 “완료된 단계 수”를 올리고, “아직 안 끝난 단계들의 예상 시간 합”을 예상 남은 시간으로 표시했다.
- 단계별 문구는 `STEP_MESSAGES`로 매핑해, `step_started` / `step_completed` 시 현재 단계 메시지를 갱신했다.

---

## 

## 시퀀스 다이어그램

---

### 1. 분석 시작 API

클라이언트가 분석을 요청하면 → Controller가 analysisId를 만들고 큐에 job을 넣은 뒤 → 곧바로 202로 응답한다.

```mermaid
sequenceDiagram
  participant Client as 클라이언트
  participant Controller as AnalysesController
  participant Queue as BullMQ Queue

  Client->>Controller: POST /analyses/:projectId
  Controller->>Controller: uuid() → analysisId 생성
  Controller->>Queue: add('run-analysis', { analysisId, projectId })
  Controller-->>Client: 202 { analysisId, status: 'pending' }

```

---

### 2. SSE 연결 및 진행 이벤트

클라이언트가 SSE 연결 → SseService가 analysisId 전용 스트림 생성 → 분석 워커가 job 실행하면서 PipelineRunner가 단계 이벤트 발생 → AnalysisEmitter가 Redis 저장 + 이벤트 emit → ProgressPublisher가 해당 스트림으로 푸시 → 클라이언트가 SSE로 수신.

```mermaid
sequenceDiagram
  participant Client as 클라이언트
  participant Controller as AnalysesController
  participant SseService as SseService
  participant ProgressPublisher as ProgressPublisher
  participant Worker as AnalysesProcessor
  participant PipelineRunner as PipelineRunner
  participant AnalysisEmitter as AnalysisEmitter

  Client->>Controller: GET /analyses/:analysisId/events (SSE)
  Controller->>SseService: getAnalysisStream(analysisId)
  SseService->>ProgressPublisher: createStream(analysisId)
  SseService-->>Controller: Observable → SSE 스트림
  Controller-->>Client: 연결 유지

  Note over Worker: Queue에서 job poll
  Worker->>PipelineRunner: run(context)

  PipelineRunner->>AnalysisEmitter: emitStepStatus(STEP1, STARTED)
  AnalysisEmitter->>AnalysisEmitter: Redis set + EventEmitter.emit(STEP_STARTED)
  AnalysisEmitter->>ProgressPublisher: @OnEvent(STEP_STARTED)
  ProgressPublisher-->>Client: SSE: step_started (STEP1)

  PipelineRunner->>PipelineRunner: Step1 실행 (Gemini 등)
  PipelineRunner->>AnalysisEmitter: emitStepStatus(STEP1, COMPLETED, result)
  AnalysisEmitter->>ProgressPublisher: @OnEvent(STEP_COMPLETED)
  ProgressPublisher-->>Client: SSE: step_completed (STEP1)

  Note over PipelineRunner: Step2, Step3 동일 (emitStepStatus → Emitter → Publisher → Client)

  alt 성공
    PipelineRunner->>AnalysisEmitter: emitCompleted(analysisId)
    AnalysisEmitter->>ProgressPublisher: @OnEvent(COMPLETED)
    ProgressPublisher->>ProgressPublisher: completeStream(analysisId)
    ProgressPublisher-->>Client: SSE: completed
    Note over Client: eventSource.close() → 결과 페이지 이동
  else 실패
    PipelineRunner->>AnalysisEmitter: emitFailed(analysisId, reason)
    AnalysisEmitter->>ProgressPublisher: @OnEvent(FAILED)
    ProgressPublisher->>ProgressPublisher: completeStream(analysisId)
    ProgressPublisher-->>Client: SSE: failed
    Note over Client: 에러 표시, eventSource.close()
  end

```

| SSE 이벤트 | 클라이언트 동작 |
| --- | --- |
| `step_started` | 현재 단계 메시지 갱신 |
| `step_completed` | 완료 단계 수·예상 시간 갱신 |
| `completed` | 연결 종료 → 결과 페이지 이동 |
| `failed` | 에러 표시, 연결 종료 |

---

###