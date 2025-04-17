# 링크: [pumati AI API 명세서 바로가기](https://docs.google.com/spreadsheets/d/11mC2l4wSilvr1A9-pm-k6sO7oHnlzVz36EtErmSniaQ/edit?usp=sharing)


## 📌 1. 엔드포인트 목록 및 기능 설명

| 엔드포인트 | 기능 설명 |
|------------|-----------|
| `POST /images/data` | 이미지 및 설명 데이터를 받아 AI 모델 추론을 수행하고, 해당 데이터를 저장 |
| `POST /images/badge` | term/group 정보를 기반으로 뱃지를 생성 |
| `POST /images/notebook` | term/group 정보를 기반으로 노트북 형식의 이미지 생성 |
| `POST /api/llm/fortune` | 사용자 ID와 날짜 정보를 기반으로 오늘의 운세 생성 |
| `POST /api/reviews` | 프로젝트 정보를 기반으로 댓글(AI 리뷰)을 생성하며, 비동기 처리로 요청 ID 반환 |



## 📌 2. API 입력 및 출력 명세 (스키마 + 예시)

### ✅ /images/data
Request Body

```json
{
  "image": "https://your-cdn.com/sample.png",
  "description": "sample description",
  "termNumber": 1,
  "group": 2
}
```

Response 예시 (200 OK)

```
{
  "message": "RegisterSuccess",
  "termNumber": 1,
  "group": 2
}
```
### ✅ /images/badge & /images/notebook
Request Body

```
{
  "termNumber": 1,
  "group": 2
}
```

Response 예시 (200 OK)

```
{
  "image_out": "https://your-cdn.com/badge_out.png",
  "termNumber": 1,
  "group": 2
}
```
### ✅ /api/llm/fortune
Request Body
```

{
  "userId": "dev_12345",
  "track": "인공지능",
  "date": "2025-04-14"
}
```
Response 예시 (200 OK)

```
{
  "message": "success",
  "fortune": {
    "overall": "오늘은 창의력이 반짝이는 날!",
    "devLuck": "오후에 버그 해결 운이 상승합니다.",
    "music": "Daft Punk - Harder, Better, Faster, Stronger"
  }
}
```
### ✅ /api/reviews
Request Body

```
{
  "commentRequestId": "req-abc-123",
  "userId": "dev_12345",
  "postId": "post_67890",
  "commentType": "칭찬",
  "projectSummary": {
    "projectName": "AI 이력서 생성기",
    "shortIntro": "LLM 기반으로 나만의 이력서를 자동 생성해주는 서비스입니다.",
    "deployedUrl": "https://ai-resume.site",
    "githubUrl": "https://github.com/team/resume-gen",
    "description": "FastAPI 백엔드와 React 프론트엔드를 사용하였으며, 사용자 입력을 바탕으로 AI가 자동으로 이력서를 작성합니다. LLaMA 기반의 자연어 생성 기능을 활용합니다.",
    "tags": ["AI", "이력서", "LLM", "React", "FastAPI"]
  }
}
```
Response 예시 (200 OK)

```
{
  "message": "comment_request_accepted",
  "commentRequestId": "req-abc-123",
  "status": "pending"
}
```

## 📌 3. API와 전체 서비스 구조 내 역할 및 연동 흐름

```
사용자 요청 (프론트엔드)
    ↓
[FastAPI 서버]
    ├── /images/data         → 이미지 및 설명 추론 요청 → 이미지 AI 모델
    ├── /images/badge        → 뱃지 생성 요청          → 이미지 생성 모델 (Stable Diffusion)
    ├── /images/notebook     → 노트북 이미지 생성 요청  → 텍스트-to-이미지 생성 모델
    ├── /api/llm/fortune     → 운세 생성 요청          → 텍스트 생성 LLM (Gemma 등)
    └── /api/reviews         → 댓글 생성 비동기 요청     → LLM + 비동기 Queue 처리
```
LLM 및 이미지 생성 모델은 백엔드 Model Router를 통해 호출됨

일부 요청은 비동기 큐로 전환되어 추론 결과를 비동기 처리

## 📌 4. API 호출 예시 및 응답
💬 운세 생성 예시
```
curl -X POST https://yourdomain.com/api/llm/fortune \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "dev_12345",
    "track": "인공지능",
    "date": "2025-04-14"
  }'
```
```
{
  "message": "success",
  "fortune": {
    "overall": "오늘은 창의력이 반짝이는 날!",
    "devLuck": "오후에 버그 해결 운이 상승합니다.",
    "music": "Daft Punk - Harder, Better, Faster, Stronger"
  }
}
```
💬 댓글 생성 예시
```
curl -X POST https://yourdomain.com/api/reviews \
  -H "Content-Type: application/json" \
  -d '{
    "commentRequestId": "req-abc-123",
    "userId": "dev_12345",
    "postId": "post_67890",
    "commentType": "칭찬",
    "projectSummary": {
      "projectName": "AI 이력서 생성기",
      "shortIntro": "LLM 기반 이력서 생성 서비스",
      "deployedUrl": "https://ai-resume.site",
      "githubUrl": "https://github.com/team/resume-gen",
      "description": "FastAPI와 React를 이용한 서비스입니다.",
      "tags": ["AI", "이력서"]
    }
  }'
```
```
{
  "message": "comment_request_accepted",
  "commentRequestId": "req-abc-123",
  "status": "pending"
}
```
