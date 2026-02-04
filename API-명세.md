## API 명세서

### `1. Projects API`
#### 프로젝트 생성 및 조회
| Method | Endpoint | Request Body | Response Body | HTTP Status | Description |
|--------|----------|--------------|---------------|-------------|-------------|
| POST | `/api/projects` | Multipart form-data<br>- `file`: ZIP 파일 (최대 300MB) | `{ "success": boolean, "projectId": string }` | 201 | ZIP 파일을 업로드하여 새 프로젝트 생성 |
| POST | `/api/projects/github` | `{ "githubUrl": string }` | `{ "success": boolean, "projectId": string }` | 201 | GitHub 저장소 URL로 프로젝트 생성 |
| GET | `/api/projects/:projectId` | - | `{ "title": string, "files": array, "structure": object }` | 200 | 프로젝트 구조 조회 |

---

### `2. Analyses API`
#### 프로젝트 분석 요청 및 분석 진행 사항 조회

| Method | Endpoint | Request Body | Response Body | HTTP Status | Description |
|--------|----------|--------------|---------------|-------------|-------------|
| POST | `/api/analyses/:projectId` | - | `{ "analysisId": string, "status": "pending" }` | 202 | 프로젝트 분석 요청 (BullMQ 큐에 등록) |
| GET | `/api/analyses/:analysisId/events` | - | Server-Sent Events (SSE) stream<br>- `event: progress`<br>- `event: complete`<br>- `event: error` | 200 | 분석 진행 상황 실시간 스트리밍 |

---

### `3. Code API`
#### 코드 탭 상세 설명 조회

| Method | Endpoint | Request Body | Response Body | HTTP Status | Description |
|--------|----------|--------------|---------------|-------------|-------------|
| GET | `/api/code/:analysisId?filePath={path}` | Query: `filePath` (required) | `{ "filePath": string, "markdownContent": string }` | 200 | 특정 파일의 코드 설명(마크다운) 조회 |

---

### ` 4. Visualizations API`
#### 시각화 데이터 조회 및 좌표 업데이트 
| Method | Endpoint | Request Body | Response Body | HTTP Status | Description |
|--------|----------|--------------|---------------|-------------|-------------|
| GET | `/api/visualizations/:analysisId` | - | `{ "nodes": array, "edges": array, "formattedData": object }` | 200 | 의존성 그래프 시각화 데이터 조회 |
| PUT | `/api/visualizations/:visualizationId` | `{ "formattedData": object }` | `{ "id": string, "analysisId": string, "formattedData": object, "updatedAt": string }` | 200 | 시각화 데이터 업데이트 |
| GET | `/api/visualizations/:visualizationId/reset` | - | `{ "id": string, "analysisId": string, "formattedData": object, "updatedAt": string }` | 200 | 시각화 데이터를 원래 상태로 리셋 |

---

### `5. Intentions API`
### 프로젝트 의도 조회 
| Method | Endpoint | Request Body | Response Body | HTTP Status | Description |
|--------|----------|--------------|---------------|-------------|-------------|
| GET | `/api/intentions/:analysisId` | - | `{ "project_intent": {...}, "user_stories": [...] }` | 200 | 프로젝트 의도 및 사용자 스토리 조회 |
