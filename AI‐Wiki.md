# 1단계 : API 명세서 작성
링크: [pumati AI API 명세서 바로가기](https://docs.google.com/spreadsheets/d/11mC2l4wSilvr1A9-pm-k6sO7oHnlzVz36EtErmSniaQ/edit?usp=sharing)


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

<br><br>

# 2단계: 모델 선정 및 모델 추론 성능 최적화

<br>

## 1. 서비스 내 AI 기능 설명


모듈 이름(버전) | 모델 종류 | 담당 기능 |
| -- | -- | -- |
|1. 운세 생성 (MVP) | llm | 사용자 프로필(역할, 요일 등)에 기반한 텍스트 운세 생성- 협업 조언 / 개발 관련 메시지 출력 |
|2. 댓글 생성 (MVP) | llm | 블로그, 게시글 등 요약 후 칭찬, 피드백, 응원 댓글 자동 생성- 사용자 맞춤형 말투 적용 |
|3. 팀 이미지 분석(V2) | 이미지 분류 | 업로드된 이미지에 대한 시맨틱한 텍스트 설명 생성- 예: "이 이미지는 팀 프로젝트 발표 장면입니다." |
|4. 팀 뱃지 생성(V2) | 이미지 생성 | 사용자 설명(텍스트)을 기반으로 대표 이미지 생성- 예: "3명의 개발자가 코딩하는 모습" |
|5. 팀 노트북 생성(V2) | 이미지 생성 | 사용자 설명(텍스트)을 기반으로 대표 이미지 생성- 예: "3명의 개발자가 코딩하는 모습" |
|6. GitHub 버전 요약(확정안됨) | llm | GitHub commit, release note 등에서 버전 변화 요약- 예: "React 19에서 useOptimistic 훅 추가됨" |
|7. AI 검열/블러처리(확정안됨) | 이미지 생성 | 이미지/텍스트에서 부적절한 요소 탐지 후 블러 처리 또는 마스킹- 예: 얼굴, 욕설, 민감 이미지 등 |
<br>

<!-- notionvc: bbac9da3-d848-43fe-96eb-68f14c5d4e9e -->


<!-- notionvc: 1f02a8f8-2e73-49d4-bf1a-e434e084883b -->

## 2. 모델 선정 목표

평가 항목 | 설명
-- | --
💸 경량화 | Colab, CPU 환경에서 잘 돌아가는지 / API 비용은 적은지
🔥 트렌드 성 | 현재 많이 사용되고, 커뮤니티/지원이 활발한 모델인지
🧠 성능 | 문장 품질, 감성 표현력, 문맥 이해력
🎯 목적 적합성 | 한글 잘 되는지 + 운세/댓글의 텍스트 길이 잘 맞는지
🛠 파인튜닝 용이성 | LoRA, Unsloth, PEFT 등으로 커스터마이징 가능 여부
⚡ 응답 속도(시간) | 특히 운세는 실시간성이 중요 → 빠르게 응답되는지


## 3. 모델 선정 과정


### 3-1. llm 최종 선정 모델

* **llm 모델**:  
  운세 생성: Gemma 2B Instruct, 
  댓글 생성: Mistral-7B Instruct(v0.3)

* **이미지 분석 및 생성 모델**:  
  이미지 분석: BLIP-2 OPT 2.7B
  이미지 생성: Stable Diffusion v1.5

<br>


### 3-2. 모델 선정 이유

### 📊 모델별 성능 및 최적화 요약

| 모델명 | 기존 성능 지표 | 병목 요소 및 원인 | 최적화 기법 | 최적화 후 기대 성능 |
|--------|----------------|--------------------|--------------|----------------------|
| **Gemma 2B Instruct** | ⏱️ 지연시간 2초<br>💻 GPU 11.6GB<br>🧠 RAM 3.4GB | - 운세 특화 표현 부족<br>- 지식 설명 말투<br>- 메모리 과다 사용 | - LoRA 튜닝<br>- 스타일 프롬프트 설계<br>- 양자화(fp16/int8)<br>- 토큰 수 제한 | ⏱️ 지연시간 1~1.2초<br>💻 GPU 3~5GB<br>🧠 RAM 감소<br>🎨 문체 개선 |
| **Mistral 7B Instruct (v0.3)** | ⏱️ 지연시간 6.9~7.4초<br>💻 GPU 최대 33.3GB | - 모델 로딩 시간 소요<br>- 토큰 길이 증가<br>- FlashAttention 미사용 | - 4bit 양자화<br>- FlashAttention2<br>- 프롬프트 정리<br>- LoRA | ⏱️ 지연시간 2.5~3.5초<br>💻 GPU 8~12GB<br>📈 처리량 2~3배 증가 |
| **BLIP-2 OPT 2.7B** | ⏱️ 지연시간 12초<br>💻 GPU 4.7GB<br>🧠 RAM 5.3GB | - 멀티모달 구조<br>- 추론 파이프라인 직렬<br>- 연산량 과다 | - 양자화(fp16/int8)<br>- TorchScript<br>- 이미지 크기 축소 | ⏱️ 지연시간 6초 이하<br>💻 GPU 2.5~3GB<br>🧠 RAM 3GB 이하 |
| **Stable Diffusion v1.5** | ⏱️ 지연시간 3초<br>💻 GPU 7.7GB<br>🧠 RAM 6.0GB | - UNet 구조 복잡성<br>- Cross-Attention 부하<br>- VAE 후처리 비용 | - fp16 추론<br>- Cross-Attn 최적화<br>- ONNX + TensorRT<br>- 빠른 scheduler 적용 | ⏱️ 지연시간 1.5~2초<br>💻 GPU 4~5GB<br>🧠 RAM 4GB 이하 |




## 이후 진행 사항

- BLIP vs CLIP 이미지 분석 모델 비교
- Stable diffusion 2.1 / SDXML 사용 고려.


<br><br>

# 3단계 : 서비스 아키텍처 모듈화

## 1. 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램

🔗 [아키텍처 다이어그램 보기 (Google Drive)](https://drive.google.com/file/d/1nMYAOPnuudFe_FVZI1ChoYI9pESD9Omu/view?usp=sharing)


## 2. 각 모듈의 책임(domain)과 기능에 대한 설명

| 모듈 이름 | 사용 모델 | 담당 기능 | 모듈 분리 이유 |
| --- | --- | --- | --- |
| **1. 운세 생성 모듈** | Gemma 2B Instruct | - 사용자 프로필(역할, 요일 등)에 기반한 텍스트 운세 생성<br>- 협업 조언 / 개발 관련 메시지 출력 | - 프롬프트 형식과 응답 포맷이 고정된 **전용 생성 기능**<br>- 향후 퍼스널라이징이나 파인튜닝 시 **독립적인 실험 및 배포** 가능 |
| **2. 댓글 생성 모듈** | Mistral-7B Instruct (v0.3) | - 블로그, 게시글 등 요약 후 칭찬, 피드백, 응원 댓글 자동 생성<br>- 사용자 맞춤형 말투 적용 | - 요약 + 자연스러운 응답 생성이라는 **복합 기능 수행**<br>- 다른 생성 모델보다 **코멘트 특화된 문체 조정** 필요 |
| **3. 이미지 설명 생성 모듈** | BLIP2 | - 업로드된 이미지에 대한 시맨틱한 텍스트 설명 생성<br>- 예: `"이 이미지는 팀 프로젝트 발표 장면입니다."` | - 입력 타입이 유일하게 **이미지**이며<br>- 다른 텍스트 생성과는 **입력 전처리 / 후처리 구조가 다름** |
| **4. 설명 기반 이미지 생성 모듈** | Stable Diffusion 1.5 | - 사용자 설명(텍스트)을 기반으로 대표 이미지 생성<br>- 예: `"3명의 개발자가 코딩하는 모습"` | - 결과물이 **이미지**이며 GPU 리소스 사용량이 높고<br>- 프롬프트 엔지니어링이 **시각적 톤 조절**과 밀접 |
| **5. GitHub 버전 요약 모듈** | (모델 미정) | - GitHub commit, release note 등에서 버전 변화 요약<br>- 예: `"React 19에서 useOptimistic 훅 추가됨"` | - 입력이 **구조화된 기술 문서 또는 코드 로그**이므로<br>- 일반 생성 모델과는 **입력 전처리 및 응답 스타일**이 다름 |
| **6. AI 검열/블러처리 모듈** | (모델 미정) | - 이미지/텍스트에서 부적절한 요소 탐지 후 블러 처리 또는 마스킹<br>- 예: 얼굴, 욕설, 민감 이미지 등 | - 생성 결과물에 대한 **검증/후처리용 서브모듈**<br>- 향후 모든 기능에서 **공통으로 활용되는 필터 역할** |


## 3. 모듈 간 인터페이스 설계 내용 (API 명세, 데이터 포맷, 통신 방식 등)

| 기능 | Method | URL | 요청 예시 | 응답 예시 | 비고 |
|------|--------|-----|-----------|------------|------|
| **운세 생성** | POST | `/api/llm/fortune` | `{ "userId": "dev_123", "track": "AI", "date": "2025-04-14" }` | `{ "fortune": { "overall": "...", "devLuck": "...", ... } }` | 동기 요청 |
| **댓글 생성 요청** | POST | `/api/reviews` | `{ "commentRequestId": "...", "projectSummary": {...} }` | `{ "status": "pending" }` | 비동기 시작 |
| **댓글 생성 결과 등록** | POST | `/api/reviews/result` | `{ "commentRequestId": "...", "generatedComments": [...] }` | `{ "message": "comment_saved" }` | 비동기 응답 |
| **이미지 설명 생성** | POST | `/api/vision/describe` | `multipart/form-data (image)` | `{ "description": "..." }` | BLIP2 활용 |
| **텍스트 기반 이미지 생성** | POST | `/api/vision/generate` | `{ "prompt": "..." }` | `{ "image_url": "..." }` | Stable Diffusion |
| **배지 이미지 생성** | POST | `/images/badge` | `{ "description": "...", "group": 1 }` | `{ "image_out": "url" }` | 스타일/조건 기반 생성 |
| **노트북 이미지 생성** | POST | `/images/notebook` | `{ "description": "...", "group": 1 }` | `{ "image_out": "url" }` | 동일 구조 사용 |


## 4. 모듈화로 기대되는 효과와 장점 (개발 및 운영 측면)

| 항목 | 기대 효과 / 장점 | 설명 |
| --- | --- | --- |
| **개별 개발 책임 분리** | 담당자별 역할 분담 | 운세, 댓글, 이미지 생성 등 독립 기능마다 책임자 지정 가능 |
| **유지보수 효율성** | 기능별 수정 영향 최소화 | 댓글 생성 방식이 바뀌어도 다른 기능에는 영향 없음 |
| **재사용성** | 다양한 서비스에 활용 가능 | 예: 이미지 생성 모듈을 다른 프로젝트에도 적용 가능 |
| **배포 유연성** | 서비스 단위 배포 가능 | 문제가 생긴 모듈만 롤백하거나 재배포 가능 |
| **성능/비용 최적화** | 모듈별로 자원 설정 가능 | GPU 필요한 모듈 (예: Stable Diffusion)만 별도 서버로 분리 |
| **확장성 확보** | 새로운 기능 모듈 쉽게 추가 | GitHub 요약 모듈 등 추후 기능이 쉽게 붙을 수 있음 |

## 5. 모듈화된 설계가 팀 서비스 시나리오에 부합함을 설명하는 근거

| 사례 | 설명 | 모듈화의 효과 |
| --- | --- | --- |
| **1. 댓글 모델 교체 (ex. Mistral → Claude)** | 댓글 품질 향상을 위해 모델을 교체해야 할 때 | 댓글 모듈만 수정하고 전체 서비스는 그대로 유지 가능 |
| **2. 이미지 생성 속도 최적화 필요** | 이미지 생성 속도가 느려 GPU 서버로 이전 필요 | Stable Diffusion 모듈만 서버 분리 및 리소스 조정 가능 |
| **3. 운세 형식 변경 요청** | 운세 응답을 JSON → Markdown으로 바꿔야 할 때 | 운세 모듈만 응답 포맷 변경, 다른 기능에는 영향 없음 |
| **4. GitHub 버전 요약 기능 신설** | 새로 기능 추가 결정 | 독립 모듈로 붙여도 기존 시스템과 충돌 없이 동작 가능 |
| **5. 댓글 요청 비동기 처리 도입** | 댓글 생성 응답을 빠르게 반환하고, 결과는 나중에 받게 개선 | `/reviews → /reviews/result`로 흐름 분리, 모듈 간 의존도 낮음 |
