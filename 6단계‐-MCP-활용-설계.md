<h3>MCP 미적용 개요</h3>

현재 우리 서비스는 GitHub 기반 문서를 사전 임베딩하여 Vector DB에 저장하고,
사용자의 질문에 따라 관련 문서를 검색해 응답하는 구조이다.
이 과정에서 외부 도구나 API와의 실시간 상호작용이 없으며,
LLM이 직접 실행해야 하는 명령도 존재하지 않기에 MCP 구조를 도입할 필요성이 낮다.
향후 외부 시스템과의 연계 수요가 발생할 경우, LangChain + MCP 기반 Agent 아키텍처로 확장하는 것을 고려하고 있다.

<hr>
<h3>MCP 미적용 구조의 장점</h3>

항목 | 설명
-- | --
✅ 단순한 구조 | FastAPI → Context → 모델 실행까지 흐름이 명확함
✅ 모듈 간 직접 호출로 빠른 응답 | 모듈 간 직접 호출 (함수 or 내부 API)로 latency 적음
✅ 개발 초기/중소 서비스에 적합 | MCP 없이도 팀 내 모듈 간 협업과 기능 구현이 충분히 가능


<hr>
<h3>MCP 없어도 되는 이유</h3>
<ul>
<li>현재는 <strong>하나의 FastAPI 앱 내부</strong>에서 모듈을 관리하며, 모든 서비스가 같은 코드베이스 안에 있음</li>
<li>각 모듈이 <strong>함수 수준에서 연결되거나, 내부 REST 호출만으로도 충분히 안정적</strong></li>
<li>외부 연계 대상(GitHub, S3, VectorDB 등)이 <strong>상대적으로 단순하며, 요청 빈도가 낮음</strong></li>
<li><strong>모듈 수(4개)</strong>, <strong>트래픽 수준</strong>, <strong>실시간성 요구</strong> 모두 중간 규모로 MCP 도입 없이도 운영 가능</li>
</ul>
<hr>
<h2>향후 MCP가 필요해질 수 있는 조건</h2>
<ul>
<li>여러 팀이 서로 다른 도메인 서비스/모델을 분리 배포하게 될 경우</li>
<li>요청 큐(예: Kafka, RabbitMQ 등)를 기반으로 비동기 메시지 처리량이 증가할 경우</li>
<li>기능별 서브시스템(예: AI 추론, 크롤링, 알림 등)이 완전히 독립된 배포/스케일링을 요구할 경우</li>
<li>다양한 외부 시스템(GitHub, Notion, GitLab 등)과 연계하는 SaaS 구조로 확장될 경우</li>
</ul>
<!-- notionvc: 0b8cde10-5ca0-42a5-aec1-ff9eda3444f9 -->