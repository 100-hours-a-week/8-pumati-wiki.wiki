# pumati AI's API
# 링크: [pumati AI API 명세서 바로가기](https://docs.google.com/spreadsheets/d/11mC2l4wSilvr1A9-pm-k6sO7oHnlzVz36EtErmSniaQ/edit?usp=sharing)

## 1. 설계한 API의 엔드포인트 목록과 각 엔드포인트의 기능 설명

| 엔드포인트           | 메서드 | 기능 설명                                                    |
|----------------------|--------|-------------------------------------------------------------|
| `/api/llm/fortune`   | POST   | 사용자의 트랙과 날짜를 기반으로 맞춤형 개발자 운세 생성 요청 |
| `/api/reviews`       | POST   | 프로젝트 정보를 기반으로 댓글 생성 요청을 비동기 처리         |
| `/images/data`       | POST   | 이미지 + 설명 기반 AI 분석 요청 (뱃지, 노트북 이미지 생성)     |

---

## 2. API의 입력(JSON)과 출력 형식에 대한 명세서

<details>
<summary>📌 (1) 개발자 운세 요청 <code>/api/llm/fortune</code></summary>

### 📥 입력 스키마

```json
{
  "userId": "dev_12345",
  "track": "인공지능",
  "date": "2025-04-14"
}
```

| 필드명 | 타입   | 설명                              |
|--------|--------|-----------------------------------|
| userId | String | 사용자 고유 ID                    |
| track  | String | 서비스 트랙명 (예: "AI", "백엔드") |
| date   | String | YYYY-MM-DD 형식 (한국 시간 기준)   |

---

### 📤 출력 예시

```json
{
  "message": "success",
  "fortune": {
    "overall": "오늘은 창의력이 번뜩이는 날!",
    "devLuck": "오류를 빠르게 해결할 운세입니다."
  }
}
```

---

### ⚠️ 에러 응답

| 상태 코드               | 메시지 내용 |
|------------------------|-------------|
| 400 Bad Request        | `{"message": "invalid_request", "fortune": null}` |
| 422 Unprocessable Entity | `{"message": "invalid_date_format", "fortune": null}` |
| 500 Internal Server Error | `{"message": "internal_server_error", "fortune": null}` |

</details>



<details>
<summary>📌 (2) 댓글 생성 요청 <code>/api/reviews</code></summary>

### 📥 입력 스키마

```json
{
  "commentRequestId": "req-abc-123",
  "userId": "dev_12345",
  "postId": "post_67890",
  "commentType": "칭찬",
  "projectSummary": {
    "projectName": "AI 이력서 생성기",
    "shortIntro": "LLM 기반 이력서 자동 생성",
    "deployedUrl": "https://resume.site",
    "githubUrl": "https://github.com/example",
    "description": "FastAPI + React 기반 프로젝트",
    "tags": ["AI", "LLM", "FastAPI"]
  }
}
```

#### `projectSummary` 필드 설명

| 필드명       | 타입         | 설명                        |
|--------------|--------------|-----------------------------|
| projectName  | String       | 프로젝트 이름               |
| shortIntro   | String       | 한 줄 소개                 |
| deployedUrl  | String (URL) | 배포된 서비스 주소          |
| githubUrl    | String (URL) | GitHub 링크                |
| description  | String       | 상세 설명                   |
| tags         | Array[String]| 태그 목록 (예: ["AI", "LLM"]) |

---

### 📤 출력 예시

```json
{
  "message": "comment_request_accepted",
  "commentRequestId": "req-abc-123",
  "status": "pending"
}
```

---

### ⚠️ 에러 응답

| 상태 코드               | 메시지 내용 |
|------------------------|-------------|
| 400 Bad Request        | `{"message": "invalid_request", "missingFields": ["commentType", "postId"]}` |
| 422 Unprocessable Entity | `{"message": "invalid_comment_type", "acceptedValues": ["칭찬", "응원", "피드백"]}` |
| 500 Internal Server Error | `{"message": "internal_server_error"}` |

</details>


<details>
<summary>📌 (3) 이미지 추론 요청 <code>/images/data</code></summary>

### 📥 입력 스키마

```json
{
  "requestId": "req-001",
  "image": "https://s3.bucket.com/upload.jpg",
  "description": "AI 분석용 이미지입니다.",
  "termNumber": 2,
  "group": 4
}
```

| 필드명     | 타입   | 설명                                      |
|------------|--------|-------------------------------------------|
| requestId  | String | 요청 고유 ID                              |
| image      | String | S3 이미지 URL                             |
| description| String | 이미지 설명 텍스트                         |
| termNumber | Number | 학기 정보 (예: 판교 1기 → 1, 2기 → 2 등)  |
| group      | Number | 팀 번호 (예: 2조 → 2)                      |

---

### 📤 출력 예시

```json
{
  "message": "request_received",
  "status": "pending"
}
```

---

### ⚠️ 에러 응답

| 상태 코드               | 메시지 내용 |
|------------------------|-------------|
| 400 Bad Request        | `{"message": "invalid_request", "missingFields": ["image", "description"]}` |
| 422 Unprocessable Entity | `{"message": "invalid_format", "termNumber": 1, "group": 2}` |
| 500 Internal Server Error | `{"message": "internal_server_error"}` |

</details>

---

## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

### 🔗 연동 구조 설명

```text
Client ──────▶ Backend
               └── 사용자 입력 수신
                   ├─ /api/llm/fortune         → 운세 요청 (LLM)
                   ├─ /api/reviews             → 댓글 요청 (LLM)
                   └─ /images/data             → AI 이미지 분석 요청 (텍스트/이미지 입력), 깃허브 크롤링 대기 요청

               └── 비동기 처리 큐 등록 (task queue)
               └── 응답 {"status": "pending", "requestId": "xyz123"}

⏳ [AI 모델 내부 처리]
               ├─ 운세 생성 (LLM 모델)
               ├─ 댓글 생성 (LLM + 프롬프트)
               ├─ 이미지-to-텍스트 분석 + SD 기반 이미지 생성
               └─ GitHub Repo 요약 (크롤링 + AI 요약)

AI 서버 ─────▶ Backend 콜백 API
               ├─ /api/comments/result
               ├─ /images/badge/result
               ├─ /images/notebook/result
               └─ /github/weekly               

               └── 결과 DB 저장 + S3 업로드

Client ◀───── 결과 조회 (Polling 또는 GET /result/{id})
```

- 프론트엔드는 유저 이벤트 발생 시 BE 서버에 추론 요청을 보냄  
- BE 서버는 해당 요청을 AI 서버에 전달하며, **각 요청은 비동기로 처리됨**  
- AI 서버는 추론 완료 후, 다시 BE 서버의 `/result` API로 결과를 전달  
- BE 서버는 이를 DB에 저장하거나 사용자에게 반환함

---

## 4. API 호출 예시와 예시 응답 (테스트를 통해 확인한 결과)


<details>
<summary>✅ 예시 1: 개발자 운세 생성 <code>/api/llm/fortune</code></summary>

```bash
curl -X POST http://your-server/api/llm/fortune \
  -H "Content-Type: application/json" \
  -d '{
        "userId": "dev_12345",
        "track": "백엔드",
        "date": "2025-04-17"
      }'
```

✅ 응답:

```json
{
  "message": "success",
  "fortune": {
    "overall": "프로덕션 배포에 최적인 날!",
    "devLuck": "DB 튜닝에서 행운이 따릅니다."
  }
}
```

</details>


<details>
<summary>✅ 예시 2: 댓글 생성 요청 <code>/api/reviews</code></summary>

```bash
curl -X POST http://your-server/api/reviews \
  -H "Content-Type: application/json" \
  -d '{
        "commentRequestId": "req-abc-123",
        "userId": "dev_12345",
        "postId": "post_67890",
        "commentType": "칭찬",
        "projectSummary": {
          "projectName": "AI 이력서 생성기",
          "shortIntro": "LLM 기반 이력서 자동 생성",
          "deployedUrl": "https://resume.site",
          "githubUrl": "https://github.com/example",
          "description": "FastAPI + React 기반 프로젝트",
          "tags": ["AI", "LLM", "FastAPI"]
        }
      }'
```

✅ 응답:

```json
{
  "message": "comment_request_accepted",
  "commentRequestId": "req-abc-123",
  "status": "pending"
}
```

</details>


<details>
<summary>✅ 예시 3: 이미지 추론 요청 <code>/images/data</code></summary>

```bash
curl -X POST http://your-server/images/data \
  -H "Content-Type: application/json" \
  -d '{
        "requestId": "req-001",
        "image": "https://s3.bucket.com/image.jpg",
        "description": "AI 분석용 이미지입니다.",
        "termNumber": 2,
        "group": 5
      }'
```

✅ 응답:

```json
{
  "message": "request_received",
  "status": "pending"
}
```

</details>


