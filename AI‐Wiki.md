


# 1. AI 모델 설계 페이지

| 단계 | 링크 | 승인 여부(과제 진행률) |
|------|------|-----------|
| 1단계 | [1단계- API 명세서 작성](1단계‐-API-명세서-작성) | O(승인) |
| 2단계 | [2단계- 모델 선정 및 모델 추론 성능 최적화](2단계‐-모델-선정-및-모델-추론-성능-최적화) | O(승인) |
| 3단계 | [3단계- 서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/8-pumati-wiki/wiki/3%EB%8B%A8%EA%B3%84%E2%80%90-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94) | O(승인) |
| 4단계 | [4단계- Langchain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/8-pumati-wiki/wiki/4%EB%8B%A8%EA%B3%84%E2%80%90-LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0) | O(승인) |
| 5단계 | [5단계- RAG (Retrieval Augmented Generation) 적용 설계](https://github.com/100-hours-a-week/8-pumati-wiki/wiki/5%EB%8B%A8%EA%B3%84%E2%80%90-RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84) | O(승인) |
| 6단계 | [6단계- MCP 활용 설계](https://github.com/100-hours-a-week/8-pumati-wiki/wiki/6%EB%8B%A8%EA%B3%84%E2%80%90-MCP-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84) | O(승인) |
| 7단계 | [7단계- 서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/8-pumati-wiki/wiki/7%EB%8B%A8%EA%B3%84%E2%80%90-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84) | O(승인) |
| 8단계 | [8단계- 최종 통합 설계 및 회고](https://github.com/100-hours-a-week/8-pumati-wiki/wiki/8%EB%8B%A8%EA%B3%84%E2%80%90-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0) | O(승인) |

<br>

# 2. AI 작업 페이지: [AI repository](https://github.com/100-hours-a-week/8-pumati-ai)

<br>

# 3. AI 추후 개발 계획
## V2 배포 기준
### 💬 챗봇 [# 86](https://github.com/orgs/100-hours-a-week/projects/132/views/4?sliceBy%5Bvalue%5D=sunnyanna0&pane=issue&itemId=112308987&issue=100-hours-a-week%7C8-pumati-ai%7C86)
**✅ ~ 06/05**
- [x] 데이터 전처리 개선: 유사도 높이기 위한 청킹/벡터 구조 정리  
- [x] 커밋/PR/README 등 문서별 비중 조정 설계  

🗓️ **06/09 ~ 6/11**
- [ ] 간단한 질문들에만 응답가능하도록 필터링
- [ ] 멀티 프롬프트 분기 구조 재정리 (`question_router` + `chat_prompt`)  
- [ ] API 명세서 업데이트 (SSE 흐름 포함)  
- [ ] CPU 기반 자동 크롤링 개발  

🗓️ **06/12 ~ 6/16**
- [ ] SSE 통신 로직 구현  
- [ ] GCP에 올려서 크롤링부터 전체 파이프라인 테스트  
- [ ] 통합 테스트  
- [ ] 에러 처리 및 챗봇 응답 예외 케이스 커버  

🎯 **6/16**

- [ ] 챗봇 MVP 최종 제출 및 데모 정리

### 🌟 뱃지
🗓️ **~6/5**
- [ ] 1차 배포 후 API 통신테스트

🗓️ **06/06 ~ 6/11** : 뱃지 기능 고도화 작업 진행
- [ ] BLIP 7B -> BLIP 2B, SDXL -> SD1.5, refine모델 제거등 최적화 방안 고안
- [ ] 프롬프팅 엔지니어링
- [ ] 프롬프팅 자동화 로직 구축

🗓️ **06/12 ~ 6/15** : 뱃지 응답 속도 최적화 진행
- [ ] 양자화
- [ ] 파라미터 튜닝

🎯 **6/16~**

- [ ] 뱃지 V2 배포 완료 및 유지 보수