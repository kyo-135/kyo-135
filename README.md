<img src="assets/banner.svg?v=202612151010" alt="Kim Ki-Ho · AI / AX / Backend Engineer" width="100%">

<img src="assets/typing.svg?v=202612151010" width="100%" alt="AI · AX · Backend Engineer — AI Agent Architecture · RAG Retrieval Strategy · LLM Evaluation">

<img src="assets/label-contact.svg?v=202612151010" width="100%" alt="Contact">

<a href="mailto:rlarlgh1358@gmail.com"><img src="assets/contact-email.svg?v=202612151010" width="49%" alt="Email: rlarlgh1358@gmail.com"></a>

<img src="assets/label-community.svg?v=202612151010" width="100%" alt="Community">

<a href="https://github.com/kyo-135"><img src="assets/community-github.svg?v=202612151010" width="49%" alt="GitHub: github.com/kyo-135"></a>
<a href="https://velog.io/@kimkyo/posts"><img src="assets/community-velog.svg?v=202612151010" width="49%" alt="velog: velog.io/@kimkyo"></a>

<div align="center">

[![Paper](https://img.shields.io/badge/Paper-Electronics_2026_·_1st_Author-D9534F?style=flat-square&logo=googlescholar&logoColor=white&labelColor=1E2A3D)](https://doi.org/10.3390/electronics15050937)
![Incheon National University](https://img.shields.io/badge/Incheon_National_Univ.-Information_%26_Telecommunication_Eng.-3A7DC4?style=flat-square&labelColor=1E2A3D)
![SKN AI Camp](https://img.shields.io/badge/SK_Networks_Family_AI_Camp-34th-7A5BC9?style=flat-square&labelColor=1E2A3D)

[About](#about) · [Projects](#projects) · [Tech Stack](#tech-stack)

</div>


<a id="about"></a>

<img src="assets/section-about.svg?v=202612151010" width="100%" alt="About Me">

<img src="assets/about-intro.svg?v=202612151010" width="100%" alt="Human-in-the-Loop Engineer: 에이전트에게 일을 맡기는 방식을 설계하는 엔지니어입니다.">

LLM 에이전트와 RAG 기반 AI 서비스를 설계하고 구현하는 AI 엔지니어입니다. SK네트웍스 Family AI 캠프 34기에서 다중 에이전트 아키텍처, RAG 검색 전략, LLM 평가·개선을 맡았고, 스파이킹 신경망 백도어 방어 연구로 *Electronics*(MDPI, 2026)에 1저자 논문을 게재했습니다.

- **문제의식** — 코딩 에이전트를 써 볼수록 확신했습니다. 아직은 사람이 없으면 프로젝트도, 협업도 굴러가지 않습니다.
- **관찰** — 아키텍처 세부 설계와 테스트·검증은 아직 사람의 몫이고, 지침·Hook·MCP·오케스트레이션·Skill·Plugin 구성에 따라 결과가 천차만별입니다.
- **방식** — Orca로 에이전트를 오케스트레이션하고 도구를 단계마다 배치해, 아래 다섯 단계를 지킵니다.

<img src="assets/about-workflow.svg?v=202612151010" width="100%" alt="문제 정의 → 수정·구현 설계 → 구현 → 테스트 → 검증">

<img src="assets/label-can-do.svg?v=202612151010" height="30" alt="What I Can Do">

- **AI 에이전트 설계** — LangGraph/LangChain 기반 다중 Agent 오케스트레이션, 입력 가드레일, 체크포인트 기반 멀티턴 대화 및 Human-in-the-loop 승인 흐름을 설계·구현할 수 있습니다.
- **MCP 도구 계층** — 에이전트가 사용자 권한 범위 안에서 읽고, 승인된 변경만 쓰도록 MCP 도구와 서비스 간 조회 범위 검증을 설계할 수 있습니다.
- **RAG 검색 설계** — 문서 구조를 보존하는 청킹과 Pinecone namespace·메타데이터 필터를 설계하고, Neo4j 지식 그래프·E5 임베딩 벡터·Elasticsearch BM25 검색을 RRF로 결합한 하이브리드 검색과 시점·권한 필터로 노출 범위를 제어하는 검색 파이프라인을 구현하며, 평가 세트로 근거 재현율과 정보 누설을 검증할 수 있습니다.
- **LLMOps·평가** — Langfuse로 질문·근거·답변을 추적하고, RAGAS·DeepEval 기반 회귀 평가를 통과한 프롬프트만 후보로 올리는 버전 관리와 사용자 피드백 점수 연동을 구축할 수 있습니다.
- **백엔드** — FastAPI AI 서비스와 Spring Boot(Kotlin) 업무 서비스를 SSE 스트리밍·내부 API로 연결하고, PostgreSQL 데이터 계층과 Docker Compose·GitHub Actions 배포 파이프라인을 구성하며, pytest·JUnit 테스트로 계약을 검증할 수 있습니다.
- **데이터 전처리·ML/DL** — pandas·NumPy로 대용량 원본 데이터를 chunk 단위로 정제·적재하고 시계열 활동 이력을 집계 피처로 설계하는 전처리 파이프라인을 구현할 수 있습니다. 시간 기반 교차 검증으로 데이터 누수를 막으며 선형·트리·부스팅·앙상블 모델을 비교·선정하고, PyTorch로 딥러닝 실험을 설계·재현할 수 있습니다.

<a id="projects"></a>

<img src="assets/section-projects.svg?v=202612151010" width="100%" alt="Projects">

<img src="assets/entry-001.svg?v=202612151010" width="100%" alt="No.001 PLAYDATA LXP 2.0">

### 부트캠프 LMS를 확장한 AI 학습·취업 코치

> SK네트웍스 Family AI 캠프 34기 4차 프로젝트 · 2026.09 ~ 2026.10<br>
> Repository : [SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team)

<img src="assets/intro-001.svg?v=202612151010" width="100%" alt="부트캠프 LMS를 학습 경험 플랫폼(LXP)으로 확장해, 학생이 훈련 정책·공지·전 기수 프로젝트를 챗봇에 묻고 채용 추천과 이력서 첨삭을 받는 서비스입니다.">

> <sub>▶ 시연 영상 : 학생 대시보드의 학습 도우미 챗봇에 34기 장려금 정책(출석률 기준·월 최대 합계·일일 산정액)을 질문하고, 정책 문서를 근거로 한 답변을 받는 장면</sub>

<img src="assets/demo-lxp.gif?v=202612151010" width="100%" alt="PLAYDATA LXP 학생 챗봇 시연: 34기 장려금 정책 질문 → 답변">

**담당 역할** : 학생 LXP 챗봇 개선·트러블슈팅 · 정책 문서 청킹·벡터 적재 파이프라인 재설계 · 벡터 DB 스키마 설계 · 주요 기능 테스트 · README·필수 산출물 작성

- 학생 챗봇의 질문 유형별 검색과 스트리밍 응답을 구현.
- 공지 이미지 업로드 기능을 추가하고, 이미지에서 추출한 텍스트와 공지 본문을 별도 청크로 Pinecone에 적재하는 파이프라인 구현.
- 새 정책 문서 양식에 맞춰 장·조 구조를 보존하는 조문 단위 청킹으로 정책 적재 파이프라인을 재설계.
- 정책·공지·프로젝트별 namespace와 기수 메타데이터 필터 중심으로 벡터 DB 스키마를 설계하고, 정책 검색에 기수가 반영되지 않거나 오래된 공지가 우선되던 문제를 해결.
- 주요 기능 테스트를 계획·수행해 학생 챗봇 Python 테스트 231개, 라우팅 50/50턴, RAG 8/8개 통과를 확인하고 README와 필수 산출물 작성.

![Python](https://img.shields.io/badge/Python-1E2A3D?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django_Ninja-1E2A3D?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1E2A3D?style=flat-square&logo=fastapi&logoColor=009688)
![LangGraph](https://img.shields.io/badge/LangGraph-1E2A3D?style=flat-square&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-1E2A3D?style=flat-square&logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-1E2A3D?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E2A3D?style=flat-square&logo=postgresql&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-1E2A3D?style=flat-square&logo=amazons3&logoColor=569A31)

<details>
<summary>전체 사용 기술 보기</summary>

| 영역 | 기술 |
|---|---|
| Web·Mobile | React 18, TypeScript, Vite, TanStack Query, Expo·React Native |
| Backend | Django 5.2, Django Ninja, SimpleJWT, Gunicorn |
| AI API | FastAPI, Pydantic, OpenAI API, LangChain, LangGraph |
| 검색·데이터 | Pinecone, PostgreSQL, Amazon RDS·S3 |
| 비동기 | Celery, Redis |
| 배포·검증 | Docker, Nginx, GitHub Actions, Vitest, pytest, LangSmith |

</details>

<img src="assets/entry-002.svg?v=202612151010" width="100%" alt="No.002 STORYFORK">

### 다중 AI 에이전트 기반 독자 참여형 스토리 창작 플랫폼

> SK네트웍스 Family AI 캠프 34기 최종 프로젝트 · 2026.10 ~ 2026.12<br>
> Repository : [SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-4TEAM](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-4TEAM)

<img src="assets/intro-002.svg?v=202612151010" width="100%" alt="작가와 AI가 함께 회차를 집필하고, 독자는 원작의 특정 회차에서 이야기를 분기(Fork)해 이어 쓰는 창작 플랫폼입니다.">

> <sub>▶ 시연 영상 : 집필실에서 새 회차를 만들고 AI 채팅에 장면 집필을 요청 → 작업 진행 단계(요청 확인·회차 읽기·원고·설정 검색) 표시 → 승인 카드에서 반영 전후 비교 → 초안에 반영하는 장면</sub>

<img src="assets/demo-storyfork.gif?v=202612151010" width="100%" alt="STORYFORK 집필 AI 시연: 요청 → 작업 진행 단계 → 승인 카드 → 원고 반영">

**담당 역할** : AI 에이전트 전체 아키텍처 설계·구현 · RAG 검색 전략·아키텍처 설계·구현 · LLM 평가 및 개선

- LangGraph 기반 집필 AI를 메인 에이전트 오케스트레이션 구조로 전환하고, Writing & Editing·Manuscript Review·Research·Rating 등 업무 Agent를 `create_agent`와 공통 미들웨어로 통일해 병렬 호출하도록 구현.
- LangChain 미들웨어로 Decision Guard 입력 가드레일을 구현하고, 라우팅 평가 세트(49건)를 회귀 평가에 연결한 뒤 moderation 병렬 판정과 클라이언트 재사용으로 판정 지연을 줄이고 일상 대화의 오거절을 해소.
- `AsyncPostgresSaver` 체크포인트로 승인 대기 중단·재개를 처리하고, 작가가 승인 카드에서 고르거나 고쳐서 승인한 결과만 Content MCP로 원고에 반영하는 HITL 흐름 구현.
- SSE로 작업 진행 단계와 답변 본문을 스트리밍하고, 5턴을 넘는 대화의 요약 전달과 실패 원인별 자동 재시도를 더해 긴 집필 대화의 안정성을 높임.
- 원고 검수 에이전트의 지적을 조건부 부분 수정으로 잇고, 항목별 수준 평가와 코드 문턱값으로 19세 이용가 여부를 판정하는 심의 등급 에이전트 구현.
- PM과 공동 설계·개발한 세계관 검색 시스템 NovelBrain: 지식 그래프 PPR·원고 벡터·BM25를 RRF로 결합하고, 인물·회차 시점 필터로 독자에게 아직 공개되지 않은 설정을 거르는 구조.
  - 원고 후보·anchor를 업무 Agent별로 분리하고, 관계 검색 문서를 통일하면서 Recall@8 1.00·MRR@8 0.917을 유지.
  - 질의응답·집필·검수·세계관 4개 역할의 평가 세트 559문항을 구축해 근거 재현율(질의응답 0.655·집필 0.604·검수 0.975·세계관 1.000)과 미래 회차 누설 0건을 검증하고, 지표를 LLMOps 화면에 연결.
- Langfuse·DeepEval 기반으로 역할 8개의 G-Eval·Faithfulness 집필 평가와 Celery 평가 워커, 운영 화면 평가 패널을 구축하고, 회귀 평가를 통과한 프롬프트만 후보로 등록되는 LLMOps 체계 구성.
- 프롬프트가 33개로 늘며 2\~4초 걸리고 기동 직후 시간 초과되던 프롬프트 목록 API를 프롬프트별 병렬 조회로 바꿔 개선.

![Python](https://img.shields.io/badge/Python-1E2A3D?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1E2A3D?style=flat-square&logo=fastapi&logoColor=009688)
![LangChain](https://img.shields.io/badge/LangChain-1E2A3D?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1E2A3D?style=flat-square&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-1E2A3D?style=flat-square&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-1E2A3D?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-1E2A3D?style=flat-square)
![DeepEval](https://img.shields.io/badge/DeepEval-1E2A3D?style=flat-square)
![Celery](https://img.shields.io/badge/Celery-1E2A3D?style=flat-square&logo=celery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E2A3D?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-1E2A3D?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-1E2A3D?style=flat-square&logo=typescript&logoColor=white)

<details>
<summary>전체 사용 기술 보기</summary>

| 영역 | 기술 |
|---|---|
| Language | Kotlin, TypeScript, Python |
| Frontend | React 19, Vite, Tailwind CSS, Redux Toolkit |
| Backend | Spring Boot 4, Spring Security(JWT), Spring Data JPA, Flyway |
| AI API·Agent | FastAPI, LangChain, LangGraph, OpenAI Responses API, Celery |
| 검색·ML | Elasticsearch(BM25), E5 임베딩, ONNX Runtime |
| LLMOps | Langfuse, Ragas, DeepEval, GEPA |
| Data | PostgreSQL, Neo4j, S3(MinIO) |
| Infra | RabbitMQ, Docker Compose, nginx, GitHub Actions, AWS EC2·RDS·S3·CloudFront |

</details>

<img src="assets/entry-003.svg?v=202612151010" width="100%" alt="No.003 SNN Fine-Pruning">

### 스파이킹 신경망 백도어 제거 연구 (HS-FP · SS-FP)

> 연구 프로젝트 · 2025.12 ~ 2026.02 · *Electronics* 2026 게재 (1저자)<br>
> Repository : [gggggggho/SNN-Fine-pruning](https://github.com/gggggggho/SNN-Fine-pruning) · Paper : [doi:10.3390/electronics15050937](https://doi.org/10.3390/electronics15050937)

<img src="assets/intro-003.svg?v=202612151010" width="100%" alt="뉴로모픽 이벤트 데이터로 학습한 SNN의 백도어를 제거하는 두 가지 fine-pruning 기법을 제안하고, 연구 설계부터 구현·실험·논문 작성까지 수행했습니다.">

- hook으로 은닉층 평균 활성값을 측정해 저활성 FC 뉴런부터 순차 제거한 뒤 surrogate gradient로 미세 조정하는 HS-FP 구현.
- 누적 spike 수로 제거 순서를 정하고 convolution 층은 STDP, 나머지는 surrogate gradient로 미세 조정하는 SS-FP 구현.
- static·moving·smart 백도어 공격과 N-MNIST·DVS128-Gesture로 평가해, N-MNIST에서 HS-FP로 정확도 99.25\~99.34%를 유지하면서 공격 성공률을 9.94\~12.35%로 억제.
- 공격 학습·방어 적용 명령과 체크포인트 구성을 문서화해 실험 재현성을 확보.

![Python](https://img.shields.io/badge/Python-1E2A3D?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1E2A3D?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![SpikingJelly](https://img.shields.io/badge/SpikingJelly-1E2A3D?style=flat-square)
![CUDA](https://img.shields.io/badge/CUDA_·_CuPy-1E2A3D?style=flat-square&logo=nvidia&logoColor=76B900)


<a id="tech-stack"></a>

<img src="assets/section-stack.svg?v=202612151010" width="100%" alt="Tech Stack">

<div align="center">

<img src="assets/stack-ai-llm.svg?v=202612151010" height="30" alt="AI · LLM"><br>
![LangChain](https://img.shields.io/badge/LangChain-1E2A3D?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1E2A3D?style=for-the-badge&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-1E2A3D?style=for-the-badge&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-1E2A3D?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-1E2A3D?style=for-the-badge)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-1E2A3D?style=for-the-badge&logo=elasticsearch&logoColor=white)

<img src="assets/stack-llmops-evaluation.svg?v=202612151010" height="30" alt="LLMOps · Evaluation"><br>
![Langfuse](https://img.shields.io/badge/Langfuse-1E2A3D?style=for-the-badge)
![DeepEval](https://img.shields.io/badge/DeepEval-1E2A3D?style=for-the-badge)
![Ragas](https://img.shields.io/badge/Ragas-1E2A3D?style=for-the-badge)
![LangSmith](https://img.shields.io/badge/LangSmith-1E2A3D?style=for-the-badge&logo=langchain&logoColor=white)

<img src="assets/stack-ml-dl.svg?v=202612151010" height="30" alt="ML · DL"><br>
![PyTorch](https://img.shields.io/badge/PyTorch-1E2A3D?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![SpikingJelly](https://img.shields.io/badge/SpikingJelly-1E2A3D?style=for-the-badge)
![CUDA](https://img.shields.io/badge/CUDA-1E2A3D?style=for-the-badge&logo=nvidia&logoColor=76B900)

<img src="assets/stack-backend.svg?v=202612151010" height="30" alt="Backend"><br>
![Python](https://img.shields.io/badge/Python-1E2A3D?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1E2A3D?style=for-the-badge&logo=fastapi&logoColor=009688)
![Django](https://img.shields.io/badge/Django-1E2A3D?style=for-the-badge&logo=django&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-1E2A3D?style=for-the-badge&logo=springboot&logoColor=6DB33F)
![Celery](https://img.shields.io/badge/Celery-1E2A3D?style=for-the-badge&logo=celery&logoColor=white)

<img src="assets/stack-frontend.svg?v=202612151010" height="30" alt="Frontend"><br>
![TypeScript](https://img.shields.io/badge/TypeScript-1E2A3D?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-1E2A3D?style=for-the-badge&logo=react&logoColor=61dafb)
![Vite](https://img.shields.io/badge/Vite-1E2A3D?style=for-the-badge&logo=vite&logoColor=646CFF)

<img src="assets/stack-data-infra.svg?v=202612151010" height="30" alt="Data · Infra"><br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E2A3D?style=for-the-badge&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-1E2A3D?style=for-the-badge&logo=neo4j&logoColor=4581C3)
![Redis](https://img.shields.io/badge/Redis-1E2A3D?style=for-the-badge&logo=redis&logoColor=FF4438)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-1E2A3D?style=for-the-badge&logo=rabbitmq&logoColor=FF6600)
![Docker](https://img.shields.io/badge/Docker-1E2A3D?style=for-the-badge&logo=docker&logoColor=2496ED)
![Nginx](https://img.shields.io/badge/Nginx-1E2A3D?style=for-the-badge&logo=nginx&logoColor=009639)
![AWS](https://img.shields.io/badge/AWS-1E2A3D?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1E2A3D?style=for-the-badge&logo=githubactions&logoColor=2088FF)

</div>

<br>

<img src="assets/footer.svg?v=202612151010" alt="Thanks for visiting" width="100%">
