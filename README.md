<p align="center">
  <img src="assets/banner.svg" alt="Kim Ki-Ho · AI Engineer · LLM Agent / RAG / LLMOps" width="100%">
</p>

## Kim Ki-Ho

LLM 에이전트와 RAG 기반 AI 서비스를 설계하고 구현하는 AI 엔지니어입니다.<br>
SK네트웍스 Family AI 캠프 34기에서 LangChain·LangGraph 기반 다중 에이전트 오케스트레이션과 작가 승인 중심의 Human-in-the-loop 흐름을 구축했습니다.<br>
Langfuse·DeepEval로 평가와 회귀 검증 체계를 만들어 프롬프트와 모델 변경을 수치로 판단하고, 그 결과를 운영 화면에 연결했습니다.<br>
문서 구조에 맞춘 청킹과 메타데이터 필터 설계로 RAG 챗봇의 검색 범위와 근거 품질을 다듬었습니다.<br>
스파이킹 신경망(SNN)의 백도어 제거 기법을 연구해 *Electronics*(MDPI, 2026)에 1저자 논문을 게재했습니다.

## Project

### 1. 다중 AI 에이전트 기반 독자 참여형 스토리 창작 플랫폼, STORYFORK

(2026.10 ~ 2026.12)

- **프로젝트 원본 링크 :** https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-4TEAM
- 작가와 AI가 함께 회차를 집필하는 집필 AI의 다중 에이전트 구조를 맡아, 커밋 435건으로 AI 서비스의 오케스트레이션과 평가 모듈 개발을 주도.
- LangGraph 기반 집필 AI를 메인 에이전트 오케스트레이션 구조로 전환하고, Writing & Editing·Manuscript Review·Research·Rating 등 업무 Agent를 `create_agent`와 공통 미들웨어로 통일해 병렬 호출하도록 구현.
- LangChain 미들웨어로 Decision Guard 입력 가드레일을 구현하고, 라우팅 평가 세트(49건)를 회귀 평가에 연결한 뒤 moderation 병렬 판정과 클라이언트 재사용으로 판정 지연을 줄이고 일상 대화의 오거절을 해소.
- `AsyncPostgresSaver` 체크포인트로 승인 대기 중단·재개를 처리하고, 작가가 승인 카드에서 고르거나 고쳐서 승인한 결과만 Content MCP로 원고에 반영하는 HITL 흐름 구현.
- SSE로 작업 진행 단계와 답변 본문을 스트리밍하고, 5턴을 넘는 대화의 요약 전달과 실패 원인별 자동 재시도를 더해 긴 집필 대화의 안정성을 높임.
- 원고 검수 에이전트의 지적을 조건부 부분 수정으로 잇고, 항목별 수준 평가와 코드 문턱값으로 19세 이용가 여부를 판정하는 심의 등급 에이전트 구현.
- Langfuse·DeepEval 기반으로 역할 8개의 G-Eval·Faithfulness 집필 평가와 Celery 평가 워커, 운영 화면 평가 패널을 구축하고, 회귀 평가를 통과한 프롬프트만 후보로 등록되는 LLMOps 체계 구성.
- 프롬프트가 33개로 늘며 2\~4초 걸리고 기동 직후 시간 초과되던 프롬프트 목록 API를 프롬프트별 병렬 조회로 바꿔 개선.

**사용 기술**

- **AI 에이전트:** LangChain, LangGraph, MCP, OpenAI API
- **LLMOps:** Langfuse, DeepEval, Ragas
- **Backend:** FastAPI, Celery, PostgreSQL
- **Frontend:** React, TypeScript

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

### 2. 부트캠프 LMS를 확장한 AI 학습·취업 코치, PLAYDATA LXP 2.0

(2026.09 ~ 2026.10)

- **프로젝트 원본 링크 :** https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team
- 학생 LXP 챗봇 개선을 맡아 질문 유형별 검색과 스트리밍 응답을 구현.
- 공지 이미지 업로드 기능을 추가하고, 이미지에서 추출한 텍스트와 공지 본문을 별도 청크로 Pinecone에 적재하는 파이프라인 구현.
- 새 정책 문서 양식에 맞춰 장·조 구조를 보존하는 조문 단위 청킹으로 정책 적재 파이프라인을 재설계.
- 정책·공지·프로젝트별 namespace와 기수 메타데이터 필터 중심으로 벡터 DB 스키마를 설계하고, 정책 검색에 기수가 반영되지 않거나 오래된 공지가 우선되던 문제를 해결.
- 주요 기능 테스트를 계획·수행해 학생 챗봇 Python 테스트 231개, 라우팅 50/50턴, RAG 8/8개 통과를 확인하고 README와 필수 산출물 작성.

**사용 기술**

- **AI 에이전트:** LangGraph, LangChain, OpenAI API
- **검색:** Pinecone
- **Backend:** Django Ninja, FastAPI
- **Infra & Cloud:** PostgreSQL, AWS(RDS, S3)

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

### 3. 스파이킹 신경망 백도어 제거 연구, SNN Fine-Pruning (HS-FP · SS-FP)

(2025.12 ~ 2026.02)

- **프로젝트 원본 링크 :** https://github.com/gggggggho/SNN-Fine-pruning
- **논문 :** [HS-FP and SS-FP: Fine-Pruning-Based Backdoor Elimination for Spiking Neural Networks on Neuromorphic Event Data](https://doi.org/10.3390/electronics15050937), *Electronics* 15(5), 937, 2026 (1저자)
- 뉴로모픽 이벤트 데이터로 학습한 SNN의 백도어를 제거하는 두 가지 fine-pruning 기법을 제안하고, 연구 설계부터 구현·실험·논문 작성까지 수행.
- hook으로 은닉층 평균 활성값을 측정해 저활성 FC 뉴런부터 순차 제거한 뒤 surrogate gradient로 미세 조정하는 HS-FP 구현.
- 누적 spike 수로 제거 순서를 정하고 convolution 층은 STDP, 나머지는 surrogate gradient로 미세 조정하는 SS-FP 구현.
- static·moving·smart 백도어 공격과 N-MNIST·DVS128-Gesture로 평가해, N-MNIST에서 HS-FP로 정확도 99.25\~99.34%를 유지하면서 공격 성공률을 9.94\~12.35%로 억제.
- 공격 학습·방어 적용 명령과 체크포인트 구성을 문서화해 실험 재현성을 확보.

**사용 기술**

- **DL:** PyTorch, SpikingJelly
- **GPU:** CUDA, CuPy

## Tech Stack

| 영역 | 적용 기술 |
|---|---|
| Language | Python, TypeScript, Kotlin |
| AI 에이전트 | LangChain, LangGraph, MCP, OpenAI API |
| AI 평가·모니터링 | Langfuse, DeepEval, Ragas, LangSmith |
| 검색 | Pinecone, Elasticsearch(BM25), E5 임베딩 |
| ML/DL | PyTorch, SpikingJelly |
| 백엔드 | FastAPI, Django Ninja, Spring Boot |
| 프론트엔드 | React, Vite |
| 데이터 저장 | PostgreSQL, Neo4j, Redis |
| 비동기 처리 | Celery, RabbitMQ |
| Infra & Cloud | Docker, Nginx, AWS(EC2, RDS, S3), GitHub Actions |
