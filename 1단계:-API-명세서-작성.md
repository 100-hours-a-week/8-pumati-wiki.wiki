# 링크: [pumati AI API 명세서 바로가기](https://docs.google.com/spreadsheets/d/11mC2l4wSilvr1A9-pm-k6sO7oHnlzVz36EtErmSniaQ/edit?usp=sharing)

## 1. 설계한 API의 엔드포인트 목록과 각 엔드포인트의 기능 설명

### BE → AI API
| 엔드포인트           | 메서드 | 기능 설명                                                    |
|----------------------|--------|-------------------------------------------------------------|
| `/api/llm/fortune`   | POST   | 사용자의 트랙과 날짜를 기반으로 맞춤형 개발자 운세 생성 요청 |
| `/api/projects/{projectId}/comments/{count}`       | POST   | 프로젝트 요약, 태그, 이미지 기반으로 댓글 여러 개 비동기 생성 요청         |
| `/api/images/data`       | POST   | 이미지 + 설명 기반 AI 분석 요청 (비동기 뱃지 이미지 생성)     |
| `/api/images/data`       | PUT   | 이미지 + 설명 기반 AI 분석 요청 (이미지 수정버튼 → 재요청)     |

> 위의 **비동기 처리**는, AI 서버가 결과 생성 후 별도 콜백 API 호출로 결과를 전달합니다.

### AI → BE API 

| 엔드포인트                  | 메서드 | 기능 설명                                                         |
|------------------------------|--------|--------------------------------------------------------------------|
| `/api/projects/{projectId}/ai-comments`       | POST   | 생성된 댓글 결과를 전달 (여러 개의 댓글 등록, 배열 형태)            |
| `/api/teams/{teamId}/images/badge`       | POST   | 생성된 뱃지 이미지 S3 URL을 전달                     |
| `/api/v1/projects/github-urls`    | GET   | GitHub URL 목록 조회 (AI가 전달한 정보 기반 프론트 조회용)                   |

[BE API](https://docs.google.com/spreadsheets/d/1qNipjPk-KIijezN7nLtT1a6lQQy5DS0XM7w0wLd3mrw/edit?gid=1878554884#gid=1878554884)

### AI → FE API
| 엔드포인트                  | 메서드 | 기능 설명                                                         |
|------------------------------|--------|--------------------------------------------------------------------|
| `/api/chat/team/{teamId}`       | POST   | 사용자가 특정 팀에게 자연어로 질문하면, AI가 팀별 깃허브 업데이트 기반으로 답변 생성            |
---

## 2. API의 입력(JSON)과 출력 형식에 대한 명세서

<details>
<summary>📌 (1) 개발자 운세 요청 <code>/api/llm/fortune</code></summary>

### 📥 입력 스키마

```json
{
  "memberId": 1,
  "course": "AI",
  "date": "2025-04-14"
}
```

필드명 | 타입 | 설명
-- | -- | --
memberId | Number | 사용자 고유 ID (필수)
course | String | 사용자 트랙명 (예: "FULL_STACK", "CLOUD", "AI") (필수)
date | String | YYYY-MM-DD 형식의 운세 날짜 (한국 시간 기준) (필수)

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
<summary>📌 (2) 댓글 생성 요청 <code>/api/projects/{projectId}/comments/{count}</code></summary>

### 📥 입력 스키마

```json
{
  "commentType": "compliment",
  "projectSummary": {
    "title": "프로젝트 제목",
    "introduction": "한 줄 소개",
    "detailedDescription": "프로젝트 상세 설명",
    "projectImageUrl": "{projectImageUrl}",
    "deploymentUrl": "{deploymentUrl}",
    "githubUrl": "{githubUrl}",
    "tags": ["tag1", "tag2", "tag3"],
    "teamId": 8
  }
}

```

#### `projectSummary` 필드 설명


필드명 | 타입 | 설명
-- | -- | --
commentType | String | "compliment", "encouragement", "feedback" 중 하나 (필수)
projectSummary | Object | 프로젝트 요약 정보 (필수)
├─ title | String | 프로젝트 제목
├─ introduction | String | 한 줄 소개
├─ detailedDescription | String | 상세 설명
├─ projectImageUrl | String (URL) | 대표 이미지의 S3 URL
├─ deploymentUrl | String (URL) | 배포 링크
├─ githubUrl | String (URL) | GitHub 저장소 링크
├─ tags | Array[String] | 태그 목록 (예: ["AI", "React"])
└─ teamId | Number | 팀 고유 ID (예: 8)


---

### 📤 출력 예시

```json
{
  "message": "requestGenerateCommentsSuccess",
  "data": {
    "status": "pending"
  }
}
```

---

### ⚠️ 에러 응답

| 상태 코드               | 메시지 내용 |
|------------------------|-------------|
| 400 Bad Request        | `{"message": "invalid_request"}` |
| 422 Unprocessable Entity | `{"message": "invalidCommentType"}` |
| 500 Internal Server Error | `{"message": "internalServerError"}` |

</details>


<details>
<summary>📌 (3) 뱃지 이미지 생성 <code>/api/images/data</code></summary>

### 📥 입력 스키마

```json
{
  "commentType": "compliment",
  "projectSummary": {
    "title": "프로젝트 제목",
    "introduction": "한 줄 소개",
    "detailedDescription": "프로젝트 상세 설명",
    "projectImageUrl": "{projectImageUrl}",
    "deploymentUrl": "{deploymentUrl}",
    "githubUrl": "{githubUrl}",
    "tags": ["tag1", "tag2", "tag3"],
    "teamId": 8
  }
}

```

필드명 | 타입 | 설명
-- | -- | --
commentType | String | "compliment", "encouragement", "feedback" 중 하나 (필수)
projectSummary | Object | 프로젝트 요약 정보 (필수)
├─ title | String | 프로젝트 제목
├─ introduction | String | 한 줄 소개
├─ detailedDescription | String | 상세 설명
├─ projectImageUrl | String (URL) | 대표 이미지의 S3 URL
├─ deploymentUrl | String (URL) | 배포 링크
├─ githubUrl | String (URL) | GitHub 저장소 링크
├─ tags | Array[String] | 태그 목록 (예: ["AI", "React"])
└─ teamId | Number | 팀 고유 ID (예: 8)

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

<details>
<summary>📌 (4) 뱃지 이미지 생성(수정 버튼을 눌렀을 경우) <code>/api/images/data</code></summary>

### 📥 입력 스키마

```json
{
  "commentType": "compliment",
  "projectSummary": {
    "title": "프로젝트 제목",
    "introduction": "한 줄 소개",
    "detailedDescription": "프로젝트 상세 설명",
    "projectImageUrl": "{projectImageUrl}",
    "deploymentUrl": "{deploymentUrl}",
    "githubUrl": "{githubUrl}",
    "tags": ["tag1", "tag2", "tag3"],
    "teamId": 8
  }
}

```

필드명 | 타입 | 설명
-- | -- | --
commentType | String | "compliment", "encouragement", "feedback" 중 하나 (필수)
projectSummary | Object | 프로젝트 요약 정보 (필수)
├─ title | String | 프로젝트 제목
├─ introduction | String | 한 줄 소개
├─ detailedDescription | String | 상세 설명
├─ projectImageUrl | String (URL) | 대표 이미지의 S3 URL
├─ deploymentUrl | String (URL) | 배포 링크
├─ githubUrl | String (URL) | GitHub 저장소 링크
├─ tags | Array[String] | 태그 목록 (예: ["AI", "React"])
└─ teamId | Number | 팀 고유 ID (예: 8)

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

<details>
<summary>📌 (5) AI 댓글 작성 결과 저장 <code>/api/projects/{projectId}/ai-comments</code></summary>

### 📥 입력 스키마

```json
{
  "count": 2,
  "commentsData": [
    {
      "content": "정말 최고예요!",
      "authorName": "김민선",
      "authorNickname": "anna"
    },
    {
      "content": "박하맛 박하사탕이라니..",
      "authorName": "박효빈",
      "authorNickname": "vicky"
    }
  ]
}

```

필드명 | 타입 | 설명
-- | -- | --
count | Number | 생성된 댓글 수
commentsData | Array | 생성된 댓글 리스트
├─ content | String | 댓글 본문
├─ authorName | String | 작성자 이름
└─ authorNickname | String | 작성자 닉네임

---

### 📤 출력 예시

```json
{
  "message": "registerSuccess",
  "data": {
    "idList": [1, 2]
  }
}

```

---

### ⚠️ 에러 응답

상태 코드 | 메시지 내용
-- | --
400 Bad Request | {"message": "invalidCommentContent"}
500 Internal Server Error | {"message": "internalServerError"}

</details>


<details>
<summary>📌 (6) 팀 뱃지 이미지 추가 <code>/api/teams/{teamId}/images/badge</code></summary>

### 📥 입력 스키마

```json
{
  "badgeImageUrl": "https://s3.bucket.com/badge.png"
}

```
필드명 | 타입 | 설명
-- | -- | --
badgeImageUrl | String | S3에 저장된 이미지 URL (필수)

---

### 📤 출력 예시

```json
{
  "message": "registerSuccess",
  "data": {
    "imageUrl": "https://s3.bucket.com/badge.png"
  }
}


```

---

### ⚠️ 에러 응답

상태 코드 | 메시지 내용
-- | --
404 Not Found | {"message": "teamNotFound"}
500 Internal Server Error | {"message": "internalServerError"}

</details>

<details>
<summary>📌 (7) 프로젝트 깃허브 리스트 조회 <code>/api/v1/projects/github-urls</code></summary>

### 📥 입력 스키마

요청 Body 없음

---

### 📤 출력 예시

```json
{
  "message": "getProjectsGithubUrlsSuccess",
  "data": [
    "https://github.com/team1/project1",
    "https://github.com/team2/project2"
  ]
}

```

---

### ⚠️ 에러 응답

상태 코드 | 메시지 내용
-- | --
400 Bad Request | {"message": "invalidRequest"}
500 Internal Server Error | {"message": "internalServerError"}

</details>

<details>
<summary>📌 (8) 팀별 챗봇 질의 <code>/api/chat/team/{teamId}</code></summary>

### 📥 입력 스키마

```json
{
  "question": "이번 주 어떤 기능이 추가됐어?",
  "userId": "user_456"
}
```

필드명 | 타입 | 설명
-- | -- | --
question | String | 질문 텍스트 (필수)
userId | String | 사용자 고유 식별자 (선택)
teamId | Path | 질문 대상 팀 ID (예: 3 → /team/3)


---

### 📤 출력 예시

```json
{
  "message": "success",
  "answer": "3조는 이미지 생성 기능을 추가했습니다."
}


```

---

### ⚠️ 에러 응답

상태 코드 | 메시지 내용
-- | --
400 Bad Request | {"message": "invalid_request", "answer": null}
500 Internal Server Error | {"message": "internal_server_error", "answer": null}

</details>



---

## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

### 🔗 연동 구조 설명

```text
## 3. 해당 API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

### 🔗 연동 구조 설명

```text
Client ──────▶ Backend
               └── 사용자 입력 수신
                   ├─ /api/llm/fortune                 → 운세 요청 (LLM)
                   ├─ /api/reviews                     → 댓글 요청 (LLM)
                   └─ /api/images/data                     → 뱃지 이미지 생성 요청

               └── 비동기 처리 큐 등록 (task queue)
               └── 응답 {"status": "pending", "requestId": "xyz123"}

⏳ [AI 모델 내부 처리]
               ├─ 운세 생성 (LLM 기반)
               ├─ 댓글 생성 (프롬프트 기반 멀티 코멘트 생성)
               ├─ 이미지-to-텍스트 분석 + Stable Diffusion 이미지 생성
               └─ 주기적 GitHub 크롤링 수행
                   └─ /api/v1/projects/github-urls → 백엔드 서버로 전달 (일주일 1회)

AI 서버 ─────▶ Backend 콜백 API
               ├─ /api/projects/{projectId}/ai-comments    → 댓글 결과 저장
               ├─ /api/teams/{teamId}/images/badge         → 뱃지 이미지 저장
               └─ /github/weekly                           → GitHub 크롤링 요약 저장

               └── 결과 DB 저장 + S3 URL 포함 응답 처리

Client ◀───── 결과 조회 (Polling or Refresh)

Client ⇄ AI 서버 (LLM 모델)
               └─ /api/chat/team/{teamId}              → 팀별 깃허브 기반 질문 응답 (챗봇 기능)
               └─ 팀별 챗봇 질문 응답
                   └─ GitHub 기반 프로젝트 챗봇
                   └─ 유사 커밋 검색 / AI 요약 응답 등 제공

```

* 클라이언트는 프롬프트 기반 요청으로 챗봇과 직접 대화하며, AI 서버는 자체적으로 GitHub 데이터 기반 응답을 생성
* GitHub 크롤링은 클라이언트 입력과 무관하게 AI 서버가 주기적으로 수행하며, /github/weekly 및 /api/v1/projects/github-urls로 결과를 저장
* 챗봇 기능은 팀별 분리된 인스턴스로 제공되며, RAG 방식이나 유사 커밋 검색 기능을 통해 LLM 기반 질의응답 제공

---

## 4. API 호출 예시와 예시 응답 (테스트를 통해 확인한 결과)


<details>
<summary>✅ 예시 1: 개발자 운세 생성 <code>/api/llm/fortune</code></summary>

```bash
curl -X POST http://your-server/api/llm/fortune \
  -H "Content-Type: application/json" \
  -d '{
        "memberId": 1,
        "course": "FULL_STACK",
        "date": "2025-04-17"
      }'

```

✅ 응답:

```json
{
  "message": "generateFortuneSuccess",
  "data": {
    "overall": "오늘은 창의력이 번쩍이는 날!",
    "devLuck": "오후에 버그 해결 운이 상승합니다."
  }
}
```

</details>


<details>
<summary>✅ 예시 2: 댓글 생성 요청 <code>/api/projects/{projectId}/comments/{count}</code></summary>

```bash
curl -X POST http://your-server/api/projects/12/comments/3 \
  -H "Content-Type: application/json" \
  -d '{
        "commentType": "compliment",
        "projectSummary": {
          "title": "AI 프로젝트 툴킷",
          "introduction": "한줄 소개",
          "detailedDescription": "프로젝트 상세 설명",
          "projectImageUrl": "https://s3.bucket.com/img1.png", "sequence": 1
          "deploymentUrl": "https://deploy.me",
          "githubUrl": "https://github.com/team/project",
          "tags": ["AI", "툴킷", "추천시스템"],
          "teamId": 8
        }
      }'

```

✅ 응답:

```json
{
  "message": "requestGenerateCommentsSuccess",
  "data": {
    "status": "pending"
  }
}

```

</details>


<details>
<summary>✅ 예시 3: 뱃지 이미지 생성 <code>/api/images/data</code></summary>

```bash
curl -X POST http://your-server/api/image/data \
  -H "Content-Type: application/json" \
  -d '{
        "commentType": "compliment",
        "projectSummary": {
          "title": "AI 프로젝트 툴킷",
          "introduction": "한줄 소개",
          "detailedDescription": "프로젝트 상세 설명",
          "projectImageUrl": "https://s3.bucket.com/img1.png", "sequence": 1
          "deploymentUrl": "https://deploy.me",
          "githubUrl": "https://github.com/team/project",
          "tags": ["AI", "툴킷", "추천시스템"],
          "teamId": 8
        }
      }'

```

✅ 응답:

```json
{
  "message": "requestReceived",
  "status": "pending"
}
```

</details>

<details>
<summary>✅ 예시 4: 뱃지 이미지 생성(수정 버튼을 눌렀을 경우) <code>/api/images/data</code></summary>

```bash
curl -X POST http://your-server/api/image/data \
  -H "Content-Type: application/json" \
  -d '{
        "commentType": "compliment",
        "projectSummary": {
          "title": "AI 프로젝트 툴킷",
          "introduction": "한줄 소개",
          "detailedDescription": "프로젝트 상세 설명",
          "projectImageUrl": "https://s3.bucket.com/img1.png", "sequence": 1
          "deploymentUrl": "https://deploy.me",
          "githubUrl": "https://github.com/team/project",
          "tags": ["AI", "툴킷", "추천시스템"],
          "teamId": 8
        }
      }'

```

✅ 응답:

```json
{
  "message": "requestReceived",
  "status": "pending"
}
```

</details>

<details>
<summary>✅ 예시 5: 댓글 결과 저장 <code>/api/projects/{projectId}/ai-comments</code></summary>

```bash
curl -X POST http://your-server/api/projects/12/ai-comments \
  -H "Content-Type: application/json" \
  -d '{
        "count": 2,
        "commentsData": [
          {
            "content": "정말 최고예요!",
            "authorName": "김민선",
            "authorNickname": "anna"
          },
          {
            "content": "박하맛 박하사탕이라니..",
            "authorName": "박호빈",
            "authorNickname": "vicky"
          }
        ]
      }'

```

✅ 응답:

```json
{
  "message": "registerSuccess",
  "data": {
    "idList": [1, 2]
  }
}

```

</details>

<details>
<summary> ✅ 예시 6: 뱃지 이미지 저장 <code>/api/teams/{teamId}/images/badge</code></summary>

```bash
curl -X POST http://your-server/api/teams/8/images/badge \
  -H "Content-Type: application/json" \
  -d '{
        "badgeImageUrl": "https://s3.bucket.com/badge_001.png"
      }'

```

✅ 응답:

```json
{
  "message": "registerSuccess",
  "data": {
    "imageUrl": "https://s3.bucket.com/badge_001.png"
  }
}


```

</details>

<details>
<summary> ✅ 예시 7: 주간 깃허브 요약 저장 <code>/github/weekly</code></summary>

```bash
curl -X POST http://your-server/github/weekly \
  -H "Content-Type: application/json" \
  -d '{
        "dateRange": {
          "from": "2025-04-14",
          "to": "2025-04-21"
        },
        "summaryList": [
          {
            "teamId": 8,
            "repoName": "resume-gen",
            "type": "AI",
            "summary": "Gemma 2B를 활용한 추론 테스트 진행",
            "commits": [
              {
                "sha": "abc123",
                "message": "Refactor tokenizer for Korean",
                "author": "refactor-dev",
                "date": "2025-04-16T10:22:00Z"
              }
            ]
          }
        ]
      }'

```

✅ 응답:

```json
{
  "message": "registerSuccess"
}



```

</details>

<details>
<summary> ✅ 예시 8: 팀별 챗봇 질의 <code>/api/chat/team/{teamId}</code></summary>

```bash
curl -X POST http://your-server/api/chat/team/3 \
  -H "Content-Type: application/json" \
  -d '{
        "question": "이번 주 어떤 기능이 추가됐어?",
        "userId": "user_456"
      }'


```

✅ 응답:

```json
{
  "message": "success",
  "answer": "3조는 이미지 생성 기능을 추가했습니다."
}

```

</details>
