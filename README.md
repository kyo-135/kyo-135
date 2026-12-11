<p align="center">
  <img src="assets/banner.svg" alt="Kim Ki-Ho · AI Engineer · LLM Agent / RAG / LLMOps" width="100%">
</p>

<p align="center">
  <a href="#about">About</a> · <a href="#projects">Projects</a> · <a href="#publication">Publication</a> · <a href="#tech-stack">Tech Stack</a>
</p>

<a id="about"></a>

## Kim Ki-Ho

LLM 에이전트와 RAG 기반 AI 서비스를 설계·구현하는 AI 엔지니어입니다.<br>
LangChain·LangGraph로 **다중 에이전트 오케스트레이션**과 작가 승인 기반 **Human-in-the-loop** 흐름을 구축했습니다.<br>
Langfuse·DeepEval·Ragas로 **평가·회귀 검증 체계**를 만들어, 프롬프트와 모델 변경을 수치로 판단하고 운영 화면에 반영했습니다.<br>
문서 구조에 맞춘 청킹·메타데이터 필터 설계로 RAG 챗봇의 검색 범위와 근거 품질을 개선했습니다.<br>
스파이킹 신경망(SNN)의 백도어 제거 기법(HS-FP·SS-FP)을 연구해 *Electronics*(MDPI, 2026)에 1저자 논문을 게재했습니다.

- 🎓 SK네트웍스 Family AI 캠프 34기
- 🔬 Focus: Multi-Agent · RAG · LLMOps · Neuromorphic Security

<a id="projects"></a>

## Projects

### 1. 📖 STORYFORK — 다중 AI 에이전트 기반 독자 참여형 스토리 창작 플랫폼

`2026.10 ~ 2026.12` · SK네트웍스 Family AI 캠프 34기 최종 프로젝트 · 5인 팀<br>
**Repository :** [SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-4TEAM](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-4TEAM)

작가가 AI와 회차를 집필하고, 독자는 원작의 특정 회차에서 이야기를 분기(Fork)해 이어 쓰는 창작 플랫폼입니다.<br>
AI는 제안만 하고 원고·설정 변경은 작가가 승인한 것만 반영합니다.

- **Role :** 집필 AI(다중 에이전트) 오케스트레이션 · LLMOps 집필 평가 · 집필실 화면 프로토타입
- **Contribution :** 커밋 435개(merge 제외) — AI Service 오케스트레이션·평가 모듈 중심

**주요 작업**
- LangGraph 기반 집필 AI를 **메인 에이전트 오케스트레이션 구조**로 전환하고, Writing & Editing·Manuscript Review·Research·Rating 등 업무 Agent를 `create_agent`와 공통 미들웨어로 통일하여 **병렬 호출**하도록 구현.
- **Decision Guard** 입력 가드레일을 LangChain 미들웨어로 구현해 프롬프트 인젝션·민감정보·유해 요청만 거절하고 필요한 기능을 판정.
- **HITL 승인 흐름** — `AsyncPostgresSaver` 체크포인트로 승인 대기 중단·재개를 처리하고, 승인 카드에서 일부 선택·다시 쓰기·고쳐서 승인한 결과만 **Content MCP**로 원고·설정에 반영.
- **SSE 스트리밍** — 작업 진행 목록(activity)과 답변 본문을 스트리밍하고, 멀티턴 대화가 5턴을 넘으면 이전 대화를 요약해 메인 에이전트에 전달.
- 원고 검수 Review 에이전트와 검수 지적 → 조건부 부분 수정 연결, 항목별 수준 평가와 코드 문턱값으로 판정하는 **심의 등급 에이전트** 구현.
- **LLMOps 집필 평가 v3** — 역할 8개의 G-Eval·Faithfulness 평가 실행기, Celery jobs 워커, 운영 화면 평가 패널, Langfuse RAG 추적과 답변 피드백(좋아요·싫어요) 점수 연동.
- 운영 화면에서 에이전트별 모델·프롬프트를 골라 반영하고, 평가 세트가 있는 프롬프트는 **회귀 평가를 통과해야 후보로 등록**되도록 구성.

**개선한 점**
- Decision Guard 라우팅 평가 세트(49건)를 회귀 평가에 연결하고, moderation을 판정과 동시에 보내며 OpenAI 클라이언트를 재사용해 **판정 지연을 단축**. 인사·일상 대화까지 거절하던 문제도 해소.
- 프롬프트가 33개로 늘며 2~4초 걸리고 기동 직후 시간 초과되던 프롬프트 목록 API를 **프롬프트별 병렬 조회 + 프롬프트당 최대 2회 조회**로 개선.
- 답변 실패 원인을 분류해 일시 장애·출력 문제만 한 번 자동 재시도하고, 그 외 실패는 사유와 함께 표시.
- 원고 검수 평가가 Content 인증 오류(401)로 전부 미채점되던 문제 등 평가 파이프라인 결함 수정.

**사용 기술**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square)
![DeepEval](https://img.shields.io/badge/DeepEval-6D28D9?style=flat-square)
![Ragas](https://img.shields.io/badge/Ragas-F59E0B?style=flat-square)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

<details>
<summary>프로젝트 전체 기술 스택 보기</summary>

| 영역 | 기술 |
|---|---|
| 언어 | Kotlin, TypeScript, Python |
| 프론트엔드 | React 19, Vite, Tailwind CSS, Redux Toolkit |
| 업무 API | Spring Boot 4, Spring Security(JWT), Spring Data JPA, Flyway |
| AI API·Agent | FastAPI, LangChain, LangGraph, OpenAI Responses API, Celery |
| 검색·ML | Elasticsearch(BM25), E5 임베딩, ONNX Runtime |
| LLMOps·평가 | Langfuse, Ragas, DeepEval, GEPA |
| 데이터 | PostgreSQL, Neo4j, S3(MinIO) |
| 메시징·배포 | RabbitMQ, Docker Compose, nginx, GitHub Actions, AWS EC2·RDS·S3·CloudFront |

</details>

---

### 2. 🎓 PLAYDATA LXP 2.0 — AI 학습·취업 코치

`2026.09 ~ 2026.10` · SK네트웍스 Family AI 캠프 34기 4차 프로젝트 · 4인 팀<br>
**Repository :** [SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-2Team)

부트캠프 LMS를 학습 경험 플랫폼(LXP)으로 확장한 프로젝트입니다.<br>
학생은 훈련 정책·공지·전 기수 프로젝트를 챗봇에 질문하고, 채용공고 추천·이력서 첨삭·복습 튜터를 이용합니다.

- **Role :** 학생 LXP 챗봇 개선·트러블슈팅 · 정책 문서 청킹·벡터 적재 파이프라인 재설계 · 벡터 DB 스키마 설계 · 주요 기능 테스트 · README·산출물 작성

**주요 작업**
- 학생 챗봇의 **질문 유형별 검색(task-specific retrieval)과 스트리밍 응답** 구현.
- 공지 이미지 업로드 기능을 추가하고, 이미지에서 추출한 텍스트와 공지 본문을 **별도 청크로 Pinecone `notice` namespace에 적재**.
- 새 정책 문서 양식에 맞춰 장·조 구조를 보존하는 **조문 단위 청킹으로 정책 적재 로직을 재작성**.
- 정책·공지·프로젝트별 Pinecone namespace와 `cohort` 메타데이터 필터 중심의 벡터 DB 스키마 설계.
- 주요 기능 테스트 계획·결과 보고서와 README·필수 산출물 작성.

**개선한 점**
- 정책 검색에 기수 정보가 반영되지 않던 문제를 고쳐 **로그인 학생의 기수 범위로 검색**하도록 개선.
- 챗봇이 현재 기수보다 오래된 공지를 우선하던 문제를 수정.
- 학생 챗봇 테스트: **Python 테스트 231개 통과, 라우팅 50/50턴, RAG 8/8개, OCR 1/1개**.

**사용 기술**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django_Ninja-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

<details>
<summary>프로젝트 전체 기술 스택 보기</summary>

| 영역 | 기술 |
|---|---|
| 웹·모바일 | React 18, TypeScript, Vite, TanStack Query, Expo·React Native |
| 업무 API | Django 5.2, Django Ninja, SimpleJWT, Gunicorn |
| AI API | FastAPI, Pydantic, OpenAI API, LangChain, LangGraph |
| 검색·데이터 | Pinecone, PostgreSQL, Amazon RDS·S3 |
| 비동기 | Celery, Redis |
| 배포·검증 | Docker, Nginx, GitHub Actions, Vitest, pytest, LangSmith |

</details>

---

### 3. 🧠 SNN Fine-Pruning — 스파이킹 신경망 백도어 제거 (HS-FP · SS-FP)

`2025.12 ~ 2026.02` · 연구 프로젝트 · *Electronics* 2026 게재<br>
**Repository :** [gggggggho/SNN-Fine-pruning](https://github.com/gggggggho/SNN-Fine-pruning) (학교 계정)

뉴로모픽 이벤트 데이터로 학습한 스파이킹 신경망(SNN)에서 백도어를 제거하는 fine-pruning 기법을 제안·구현한 연구 코드입니다.

- **Role :** 연구 설계 · 방어 기법 구현 · 실험 · 논문 1저자

**주요 작업**
- **HS-FP** — hook으로 깨끗한 데이터의 은닉층 평균 활성값을 측정해 저활성 FC 뉴런부터 순차 제거하고 surrogate gradient로 미세 조정.
- **SS-FP** — 뉴런의 누적 spike 수로 제거 순서를 정하고, convolution 층은 **STDP**, 나머지는 surrogate gradient로 미세 조정.
- static·moving·smart 백도어 공격 모델 학습과 N-MNIST·DVS128-Gesture 데이터셋 평가 파이프라인 구성.
- 공격 학습·방어 적용 명령과 체크포인트 경로를 README로 정리해 **실험 재현성** 확보.

**결과** (fine-tuning 종료 시 ACC / ASR, static·moving·smart 공격 범위)

| 방법 | 데이터셋 | ACC | ASR |
|---|---|---:|---:|
| HS-FP | N-MNIST | 99.25–99.34% | 9.94–12.35% |
| HS-FP | DVS128-Gesture | 67.01–75.69% | 0.39–7.64% |
| SS-FP | N-MNIST | 96.02–96.50% | 10.02–10.24% |
| SS-FP | DVS128-Gesture | 67.01–72.22% | 6.94–11.11% |

**사용 기술**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SpikingJelly](https://img.shields.io/badge/SpikingJelly-1F2937?style=flat-square)
![CuPy](https://img.shields.io/badge/CuPy-76B900?style=flat-square&logo=nvidia&logoColor=white)

<a id="publication"></a>

## Publication

- **Ki-Ho Kim**, Eun-Kyu Lee. "HS-FP and SS-FP: Fine-Pruning-Based Backdoor Elimination for Spiking Neural Networks on Neuromorphic Event Data." *Electronics* 15(5), 937, 2026. [doi:10.3390/electronics15050937](https://doi.org/10.3390/electronics15050937)

<a id="tech-stack"></a>

## Tech Stack

| 영역 | 기술 |
|---|---|
| Language | Python, TypeScript, Kotlin |
| AI Agent | LangChain, LangGraph, MCP, OpenAI API |
| RAG·검색 | Pinecone, Elasticsearch(BM25), E5 임베딩 |
| LLMOps·평가 | Langfuse, DeepEval, Ragas, LangSmith |
| ML/DL | PyTorch, SpikingJelly |
| Backend | FastAPI, Django Ninja, Spring Boot |
| Frontend | React, Vite |
| Data | PostgreSQL, Neo4j, Redis |
| Async·Infra | Celery, RabbitMQ, Docker, Nginx, AWS(EC2·RDS·S3), GitHub Actions |
