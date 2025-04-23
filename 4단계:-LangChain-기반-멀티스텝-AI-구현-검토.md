<h3>1. ✅ AI 추론 흐름도 및 단계별 작동 방식</h3>
<p><strong>설명:</strong></p>
<ol>
<li><strong>문서 수집</strong>: 각 팀의 GitHub에서 README, Issues, PR 등을 크롤링</li>
<li><strong>Text Splitting</strong>: 문서를 500~1000자 단위로 의미 있는 덩어리(chunk)로 분리</li>
<li><strong>임베딩 변환</strong>: 문장을 의미 기반 벡터로 변환 (SentenceTransformer 기반 모델 사용)</li>
<li><strong>Vector DB 저장</strong>: FAISS 또는 Chroma에 벡터 저장</li>
<li><strong>질문 임베딩</strong>: 사용자의 질문도 벡터화</li>
<li><strong>코사인 유사도 검색</strong>: 가장 유사한 문서 chunk 추출</li>
<li><strong>Prompt 구성</strong>: 검색된 문서 + 질문을 LLM에게 전달할 프롬프트로 구성</li>
<li><strong>LLM 응답 생성</strong>: 자연어 요약 및 응답 생성</li>
</ol>
<hr>
<h3>2. 🔧 체인 내 도구 및 외부 리소스</h3>

구성 요소 | 도구/리소스 | 역할
-- | -- | --
문서 임베딩 | HuggingFaceEmbeddings("all-MiniLM-L6-v2") | 문장 의미를 벡터화
Vector DB | Chroma | 문서 벡터 저장 및 검색
검색 알고리즘 | cosine similarity | 질문 벡터와 유사한 문서 찾기
프롬프트 구성 | PromptTemplate | 문서 + 질문을 하나의 입력문으로 구성
언어모델 | HuggingFaceHub (Mistral-7B-Instruct) | 최종 응답 생성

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
embedding = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")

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
llm = HuggingFaceHub(repo_id="mistralai/Mistral-7B-Instruct-v0.3")

# 5. 체인 정의
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=vector_db.as_retriever(),
    chain_type_kwargs={"prompt": prompt}
)

```

---

<h3>4. ✅ 체인을 도입한 이유 및 장점</h3>

항목 | 설명
-- | --
🎯 정확도 향상 | 문서 전체가 아닌 관련된 조각만 추출하여 질문에 더 정밀하게 응답 가능
⚙️ 복잡한 작업 자동화 | “작업 목록 알려줘” 같은 질의에 대해 검색 + 요약 + 생성까지 자동화 가능
💬 서비스 연관성 | 팀별 GitHub 데이터를 기반으로 맞춤형 챗봇 서비스 구현이 목표인 만큼 RAG 기반이 적합
📈 확장성 | 추후 API 호출, 계산기, 문서 생성 등 Agent 기능 확장 용이



<hr>
<h3>🔄 확장 계획</h3>
<ul>
<li>나중에 각 팀에게 <strong>자동 알림/보고서 생성 기능</strong> 붙이고 싶을 때 → Agent 도입</li>
<li>질문 흐름이 복잡해질 경우 → <code>ConversationalRetrievalChain</code> 활용 가능</li>
</ul>
