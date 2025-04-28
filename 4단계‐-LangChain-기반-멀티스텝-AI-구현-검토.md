<h3>1. ✅ AI 추론 흐름도 및 단계별 작동 방식</h3>

```
[Document Collection (GitHub)] (직접 구현)
     ↓
[TextSplitter] (LangChain)
     ↓
[HuggingFaceEmbeddings] (문서 임베딩)
     ↓
[Chroma VectorStore] (저장)
────────────────────────────
     ↓
[사용자 질문 입력]
     ↓
[HuggingFaceEmbeddings] (질문 임베딩)
     ↓
[Chroma.similarity_search()] (Top-k 검색)
     ↓
[PromptTemplate] (질문 + context 프롬프트 생성)
     ↓
[RetrievalQA] (LLM 응답 생성)
     ↓
[최종 사용자 응답 출력]
```
<details>
<summary>각 단계별 설명</summary>

| 단계 | 단계별 설명 |
|:---|:---|
| 문서 수집 | 각 팀의 GitHub에서 README, Issues, Wiki 등을 크롤링 |
| Text Splitting | 문서를 500~1000자 단위로 의미 있는 덩어리(chunk)로 분리 |
| 임베딩 변환 | 문장을 의미 기반 벡터로 변환 (SentenceTransformer 기반 모델 사용) |
| Vector DB 저장 | Chroma에 벡터 저장 |
| 질문 임베딩 | 사용자의 질문도 벡터화 |
| 코사인 유사도 검색 | 가장 유사한 문서 chunk 추출 |
| Prompt 구성 | 검색된 문서 + 질문을 LLM에게 전달할 프롬프트로 구성 |
| LLM 응답 생성 | 자연어 요약 및 응답 생성 |

</details>

<br>

<h3>2. 🔧 체인 내 도구 및 외부 리소스</h3>

구성 요소 | 도구/리소스 | 역할
-- | -- | --
문서 임베딩 | HuggingFaceEmbeddings("intfloat/multilingual-e5-small") | 문장 의미를 벡터화
Vector DB | Chroma | 문서 벡터 저장 및 검색
검색 알고리즘 | cosine similarity | 질문 벡터와 유사한 문서 찾기
프롬프트 구성 | PromptTemplate | 문서 + 질문을 하나의 입력문으로 구성
언어모델 | HuggingFaceHub (HyperCLOVAX-SEED-Text-Instruct-1.5B) | 최종 응답 생성


<br>

### 3. 🧪 구현 코드 일부 (요약)

```python
python
복사편집
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Chroma
from langchain.llms import HuggingFaceHub
from langchain.prompts import PromptTemplate
from langchain.chains import RetrievalQA

# 1. 임베딩 모델
embedding = HuggingFaceEmbeddings(model_name="intfloat/multilingual-e5-small")

# 2. Vector DB
vector_db = Chroma(persist_directory="./team_vectors", embedding_function=embedding)

# 3. 프롬프트 템플릿
prompt = PromptTemplate(
    input_variables=["context", "question"],
    template="""
A팀의 최근 작업 내역이야:

{context}

사용자의 질문:
{question}

이 정보를 바탕으로 자연스럽게 요약해서 알려줘.
"""
)

# 4. LLM 설정
llm = HuggingFaceHub(repo_id=""naver-hyperclovax/HyperCLOVAX-SEED-Text-Instruct-1.5B"")

# 5. 체인 정의
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=vector_db.as_retriever(),
    chain_type_kwargs={"prompt": prompt}
)

# 사용 예시
qa_chain.run({"question": "FE팀에 로그인 기능 업데이트 되었어?", "team": "Team 8"})

```
<br>

<h3>4. ✅ 체인을 도입한 이유 및 장점</h3>


항목 | 설명
-- | --
🎯 정확도 향상 | 문서 전체가 아닌 관련된 조각만 추출하여 질문에 더 정밀하게 응답 가능<br>문맥 없는 단일 호출보다 GitHub 커밋 기반 문맥을 포함한 RAG 방식이 더 정확한 답변 생성 가능(문맥 기반 코드 변경 설명 제공) |  
⚙️ 복잡한 작업 자동화 | “작업 목록 알려줘” 같은 질의에 대해 검색 + 요약 + 생성까지 자동화 가능
💬 서비스 연관성 | 팀별 GitHub 데이터를 기반으로 맞춤형 챗봇 서비스 구현이 목표인 만큼 RAG 기반이 적합
📈 확장성 | 추후 API 호출, 계산기, 문서 생성 등 Agent 기능 확장 용이
재사용성 | LangChain Retriever, Prompt Template, Guardrails 모듈은 재사용 가능
멀티스텝 효과 | 입력 전처리 + 검색 + 프롬프트 구성 + 후처리를 명확히 분리할 . 수있어서 테스트/유지보수 용이


<p><strong>🔄 확장 계획</strong></p>
<ul>
<li>나중에 각 팀에게 <strong>자동 알림/보고서 생성 기능</strong> 붙이고 싶을 때 → Agent 도입, MCP 도입</li>
<li>질문 흐름이 복잡해질 경우 → <code>ConversationalRetrievalChain</code> 활용 가능</li>
</ul>
<ol>
<li>
<p>체인을 도입하지 않기로 한 경우, <strong>현재 단일 단계 모델 호출로도 서비스 요구를 충족할 수 있는 근거</strong>와, 향후 필요 시 어떻게 확장할 수 있을지에 대한 언급.</p>
<p>운세/댓글 기능에는 체인을 도입하지 않은 이유</p>

이유 | 설명
-- | --
단일 입력 → 단일 응답 구조 | 운세나 댓글 생성은 외부 지식 검색이 필요하지 않음 (pure generation task)
Prompt tuning으로 충분 | 프롬프트만 잘 구성하면 좋은 결과 가능 (e.g., tone="유쾌하게")
복잡도 증가 불필요 | LangChain 체인 도입 시 오히려 오버헤드 발생 가능


</li>
</ol>
