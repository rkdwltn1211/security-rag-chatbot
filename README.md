<div align="center">

# 🔐 기업 IT 보안 정책 Self-Correction RAG 에이전트
### 공개 보안 가이드 PDF 기반 AI 어시스턴트

**검색 관련성과 답변 근거성을 평가하고, 사용자 역할에 따라 문서를 검색하는 RAG 웹 서비스**

**핵심 개발 기술**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-4B8BBE?style=flat-square)](https://langchain-ai.github.io/langgraph/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square)](https://www.trychroma.com)
[![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)

**배포·실행 환경**

[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white)](https://pages.cloudflare.com/)
[![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)](https://render.com/)
[![Neon](https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=neon&logoColor=black)](https://neon.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com)

### [🌐 서비스 직접 체험하기 (Live Demo)](https://security-rag-chatbot.pages.dev/)

무료 호스팅 환경으로 인해 최초 요청 시 응답이 지연될 수 있습니다.

</div>

## 프로젝트 소개

RAG 기술을 실제 서비스에 적용해 보고자 시작한 **1인 개인 프로젝트**입니다. 기업에서 보안 정책과 사고 대응 지침을 정확하게 확인하는 것이 중요하다는 점에 착안하여, 사용자가 보안 문서를 직접 탐색하지 않고도 자연어로 질문하고 관련 근거와 함께 답변받을 수 있는 AI 챗봇을 구현했습니다.

- **데이터:** KISA 등에서 공개한 보안 가이드 PDF 6개. 실제 기업 내부 정책 문서를 사용하지 않은 학습·구현 목적의 프로토타입입니다.
- **담당 범위:** PDF 처리, 검색·LangGraph 파이프라인, FastAPI·React, PostgreSQL, 배포 및 개선 전 과정.
- **현재 배포 구성:** Cloudflare Pages(프론트엔드), Render(백엔드), Neon PostgreSQL(사용자·로그·스냅샷). AWS에서 해당 구성으로 재배포하고 서비스 동작을 직접 확인했습니다.

실제 기업 도입이나 상용 운영 성과를 의미하지 않습니다.

### 핵심 프로젝트 특징

| 특징 | 구현 내용 |
|---|---|
| **LangGraph Self-Correction RAG** | 검색 관련성·답변 근거성 평가와 각각 최대 2회 재시도 |
| **Chroma + BM25 Hybrid Search** | 의미 기반·키워드 검색을 함께 활용하고 재검색 시 검색 개수 확장 |
| **사용자 역할 기반 문서 검색** | DB 현재 역할에 따라 EMPLOYEE / SECURITY / ADMIN 문서 접근 범위 구분 |
| **Chroma 스냅샷 복원 메모리 최적화** | 스트리밍 복원·RAG 지연 초기화·프로세스 내 동시 실행 제한 |

---

## 📸 서비스 화면

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/login.png" alt="로그인" width="100%"/>
      <br/><sub><b>JWT 기반 로그인</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/dashboard.png" alt="대시보드" width="100%"/>
      <br/><sub><b>ADMIN 전용 로그 분석 대시보드</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/chatbot_action.png" alt="ACTION 답변" width="100%"/>
      <br/><sub><b>ACTION 유형 — 단계별 절차 답변</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/chatbot_security.png" alt="SECURITY 권한" width="100%"/>
      <br/><sub><b>SECURITY 권한 — 다중 문서 출처 표시</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/chatbot_blocked.png" alt="범위 밖 질문 응답" width="100%"/>
      <br/><sub><b>문서 범위 밖 질문에 대한 응답 예시</b></sub>
    </td>
    <td align="center"></td>
  </tr>
</table>

기존 실행 화면 예시이며 통계는 당시 데이터입니다. 문서 범위 밖 질문의 거절 응답에도 검색 출처가 표시될 수 있습니다.

---

## 🏗️ 시스템 아키텍처

### 질문 처리와 Self-Correction

```mermaid
graph TD
    A["사용자 · React"] -->|"HTTP + JWT"| B["FastAPI · DB 현재 역할 확인"]
    B --> C["LangGraph 워크플로우"]
    C --> D1["categorize · 질문 유형 분류"]
    D1 --> D2["retrieve · Hybrid Search + 권한 필터"]
    D2 --> D3["grade_docs · 검색 관련성 평가"]
    D3 -->|"IRRELEVANT · 재검색 여유 있음"| R["횟수 증가 · 질문 재작성"]
    R --> D2
    D3 -->|"RELEVANT 또는 재검색 2회 소진"| D4["generate · 유형별 답변 생성"]
    D4 --> D5["check_hallucination · 답변 근거성 평가"]
    D5 -->|"FAIL · 재생성 여유 있음"| T["재생성 횟수 증가"]
    T --> D4
    D5 -->|"PASS 또는 재생성 2회 소진"| S{"출처가 있는가?"}
    S -->|"있음"| E["최종 답변 · 출처"]
    S -->|"없음"| N["차단 문구로 교체"]
    D2 <-->|"검색"| F[("Chroma · 벡터와 문서")]
    E --> L["PostgreSQL 로그 저장"]
    N --> L
    L --> O["FastAPI 응답 · React 표시"]
```

각 반복은 **최초 시도 + 최대 2회 재시도**입니다. 재검색 때 질문 재작성은 `retrieve()` 안에서 수행합니다. 관련성 평가가 계속 실패해도 재검색 한도에 도달하면 생성으로 진행하며, 재생성 한도에 도달하면 최종 FAIL 답변도 출처가 있는 경우 반환될 수 있습니다.

### 배포 및 검색 데이터 복원

```mermaid
graph LR
    P["React · Cloudflare Pages"] -->|"HTTPS + JWT"| W["FastAPI · Render"]
    W --> DB[("Neon PostgreSQL · 사용자 / 로그 / rag_snapshot")]
    DB -->|"시작 시 스냅샷 복원"| V[("Render 임시 디스크 · Chroma")]
    W -->|"문서 검색"| V
    W -->|"질문 임베딩 · 생성 · 평가"| API["OpenAI API"]
    I["로컬 PDF 수집 · 임베딩"] --> X["스냅샷 export / publish"]
    X --> DB
```

로컬에서 수집한 문서·메타데이터·기존 임베딩을 압축 스냅샷으로 게시하고, 서버 시작 시 Chroma에 복원합니다. **복원 자체는 OCR·임베딩 API를 다시 호출하지 않습니다.** 새로운 질문의 임베딩·생성·평가에는 OpenAI API를 사용합니다.

---

## ⚙️ 기술 스택

| 기술 | 프로젝트에서의 역할 |
|---|---|
| **Python · LangGraph** | 질문 분류·검색·평가·생성과 조건부 재시도 흐름 |
| **PyMuPDF · Tesseract OCR** | PDF 페이지별 추출 및 이미지·도형 중심 페이지의 OCR |
| **ChromaDB · BM25** | 의미 기반 검색과 키워드 검색 결과 결합 |
| **OpenAI API** | `text-embedding-3-small` 임베딩, `gpt-4o-mini` 생성·평가 |
| **FastAPI · Pydantic** | 요청·응답 모델, 인증·질문·로그·관리자 API |
| **React · Vite** | 로그인, 질문·답변·출처 화면, 관리자 대시보드 |
| **PostgreSQL · psycopg2** | 사용자·질문 로그 및 압축 검색 스냅샷 저장 |
| **JWT (HS256) · bcrypt** | 토큰 인증·비밀번호 해싱, DB 현재 역할과 연계한 인가 |
| **Cloudflare Pages · Render · Neon** | 프론트엔드·백엔드·DB 분리 배포 |
| **Docker · Docker Compose** | 로컬 컨테이너 실행 환경 |

---

## 🔑 핵심 구현

### 1. PDF 처리와 증분 갱신

[ingest.py](backend/ingest.py)는 공개 PDF 6개를 페이지 단위로 처리합니다.

1. PyMuPDF로 기본 텍스트를 추출합니다. 공백 제외 40자 미만이고 이미지 또는 도형이 있는 페이지에 `kor+eng`, 300 DPI, 전체 페이지 OCR을 적용합니다. OCR 결과가 더 길 때만 기존 텍스트를 교체합니다.
2. 페이지별로 `RecursiveCharacterTextSplitter`의 **500자 청크·50자 overlap** 설정을 적용하고, 파일명·1부터 시작하는 페이지 번호·문서 권한을 유지합니다.
3. `text-embedding-3-small` 임베딩과 문서·메타데이터를 Chroma에 저장합니다.
4. **파일명·페이지·권한·본문·동일 청크 출현 순번의 SHA-256**을 ID로 사용합니다. 기존 ID는 다시 추가하지 않고, 신규 청크를 128개씩 저장한 뒤 이번 입력에 포함된 문서의 오래된 ID를 삭제합니다.

[setup_ocr.py](backend/setup_ocr.py)는 고정 버전의 한국어·영어 언어 데이터를 SHA-256으로 검증합니다.

### 2. Hybrid Search + Query Rewriting

[rag_chain.py:retrieve()](backend/rag_chain.py)는 재검색 시 원래 질문을 키워드 중심으로 재작성한 뒤, **벡터 검색 → BM25 검색**을 순서대로 실행합니다. 각 검색기의 `k`는 **4 → 8 → 12**로 늘어납니다.

아래는 실제 결합 코드 발췌입니다. 권한 필터와 BM25 검색기를 준비한 뒤 실행합니다.

```python
vector_docs = vectorstore.similarity_search(
    question,
    k=k,
    filter=filter_dict
)

bm25_retriever.k = k
bm25_docs_result = bm25_retriever.invoke(question)

seen = set()
combined = []
for doc in vector_docs + bm25_docs_result:
    if doc.page_content not in seen:
        seen.add(doc.page_content)
        combined.append(doc)
```

벡터 결과를 먼저 두고 BM25 결과를 이어 붙여 **동일 본문을 제거**합니다. RRF·가중치 점수 결합·Reranker는 적용하지 않았습니다. 결합된 본문은 `context`, 파일명·페이지는 `sources`로 변환하며, 출처는 검색 결과 기준입니다.

| 사용자 역할 | 접근 가능한 문서 권한 |
|---|---|
| EMPLOYEE | EMPLOYEE |
| SECURITY | EMPLOYEE, SECURITY |
| ADMIN | EMPLOYEE, SECURITY, ADMIN |

벡터 검색에는 Chroma 메타데이터 필터를, BM25에는 검색기 구성 전 문서 필터를 적용합니다. PDF별 권한은 [DOC_PERMISSIONS](backend/ingest.py)에 파일명으로 지정합니다.

### 3. LangGraph Self-Correction

- **질문 분류:** POLICY / ACTION / DEFINITION에 따라 생성 지시문을 구분합니다.
- **관련성 평가:** 결합한 `context`가 질문에 답하기 충분한지 평가하고, 실패 시 질문 재작성·재검색을 수행합니다.
- **답변 근거성 평가:** 답변이 문서에 근거하는지 PASS/FAIL로 평가하고, 실패 시 재생성합니다.
- **종료 처리:** 그래프 실행 후 출처가 비어 있으면 차단 문구로 교체합니다. 재시도 종료 조건은 위 아키텍처에 표시했습니다.

재생성은 같은 질문·문서·유형 지시문을 사용하며 이전 FAIL 사유를 별도 수정 지시로 전달하지 않습니다.

### 4. 인증·로그·관리자 대시보드

[auth.py](backend/auth.py)와 [main.py](backend/main.py)는 bcrypt 비밀번호 검증과 60분 만료 HS256 JWT 인증을 연결합니다. 인가는 토큰의 역할 값을 그대로 신뢰하지 않고 **DB에서 조회한 현재 역할**을 사용하므로, 다음 요청부터 역할 변경이 반영됩니다.

[database.py](backend/database.py)는 질문·답변·출처·유형·최종 검증값·재시도 횟수·사용자명을 저장합니다. 일반 사용자는 본인 로그만 조회하고, ADMIN은 전체 최근 로그와 대시보드에 접근합니다.

React 대시보드는 총 로그 수, 최종 PASS/FAIL, 질문 유형, 사용자별 상위 5명, 최근 질문 10개를 표시합니다. **PASS 비율은 저장된 LLM 평가 결과의 비율이며 실제 답변 정확도가 아닙니다.**

---

## 🔧 주요 개선과 확인 결과

### 대표 사례 · Chroma 스냅샷 복원의 메모리 최적화

**개선 배경:** 기존 복원은 Chroma 삽입을 배치로 수행해도, 그 전에 압축 해제한 JSON 전체와 임베딩 배열을 메모리에 전개했습니다.

**변경:** [chroma_snapshot.py](backend/chroma_snapshot.py)를 `ijson` 기반 스트리밍 처리와 임시 JSONL 파일로 변경했습니다. 형식·개수·권한·벡터 차원을 검증한 뒤 128개씩 복원하고, DB 응답 버퍼·연결은 복원 전에 정리합니다. RAG 모듈 초기화도 복원 이후로 미뤘습니다.

| 구분 | 최대 프로세스 Working Set 기록 |
|---|---:|
| 기존 복원 방식 | 약 568 MiB |
| 스트리밍 복원 방식 | 약 174~176 MiB |
| 감소율 | 약 69% |

**측정 조건:** Windows 로컬 모의 DB 환경, 2,225개 청크, 새 프로세스의 시작 경로 비교. [DEPLOYMENT.md의 측정 기록](DEPLOYMENT.md#512-mib-서버의-복원-메모리)에 근거합니다. 원본 측정 로그는 저장소에 포함되어 있지 않으며, **Render/Linux 운영 서버에서 측정한 결과나 운영 부하 검증 수치가 아닙니다.**

서버는 단일 worker를 사용하고 `BoundedSemaphore(1)`로 한 프로세스의 RAG 구간을 직렬화합니다. 로그인·대시보드는 같은 잠금에 포함하지 않습니다. 메모리 대응에서 최종 삽입 배치뿐 아니라 **입력 데이터를 적재하는 방식과 초기화 순서**를 함께 개선했습니다.

관련 커밋: [93ce370](https://github.com/rkdwltn1211/security-rag-chatbot/commit/93ce370)

### 그 밖의 개선

| 항목 | 변경 내용과 확인 범위 |
|---|---|
| **사용자명 저장 누락** | `save_log()`는 username을 전달받았지만 SQL INSERT의 컬럼·값에서 누락했습니다. INSERT에 username을 추가하고 구 스키마의 컬럼 보완을 구현했습니다. Git 수정 전후가 확인되며, 과거 NULL 행의 사용자명은 자동 복원하지 않습니다. |
| **PDF 수집·갱신** | 조건부 OCR, 안정적 청크 ID, 신규 청크 저장 후 구 청크 삭제로 반복 수집과 갱신을 보완했습니다. |
| **Chroma 영속성 대응** | PostgreSQL의 `rag_snapshot`에 본문·메타데이터·기존 임베딩을 보관하고, 임시 디스크가 비어도 서버 시작 시 복원하도록 구현했습니다. 스냅샷 게시와 문서 갱신은 운영자 작업입니다. |
| **권한·오류·출력** | 가입 역할을 EMPLOYEE로 고정하고 본인 로그 조회를 제한했습니다. 브라우저 토큰·일부 사용자/질문 출력과 `/ask`·`/logs`·`/dashboard`의 내부 예외 상세 응답을 제거·축소했습니다. |

관련 커밋: [58aa50b](https://github.com/rkdwltn1211/security-rag-chatbot/commit/58aa50b), [8208bde](https://github.com/rkdwltn1211/security-rag-chatbot/commit/8208bde)

**배포 이력:** 초기 AWS EC2·Docker 환경에서 프론트엔드·백엔드·DB를 분리한 Cloudflare Pages·Render·Neon 구성으로 전환했습니다.

---

## 테스트 및 검증 범위

| 파일 | 작성된 자동 테스트 메서드 | 주요 대상 |
|---|---:|---|
| [test_ingest.py](backend/test_ingest.py) | 7 | OCR 분기, 재수집 중복 억제·메타데이터 유지 |
| [test_database.py](backend/test_database.py) | 2 | 테이블·username 저장, 구 스키마 보완 |
| [test_security.py](backend/test_security.py) | 4 | 설정 검증, 가입·관리자·역할·로그 접근 |
| [test_snapshot.py](backend/test_snapshot.py) | 8 | 스냅샷 검증·중단 후 재복원·데이터 유지 |
| [test_startup.py](backend/test_startup.py) | 4 | 초기화 순서·HTTP 연결·직렬화·오류 상세 비노출 |
| **합계** | **25** | |

[test_permission.py](backend/test_permission.py)는 별도의 수동 점검 스크립트입니다. 테스트는 Mock·대체 임베딩·임시 Chroma 및 선택적 PostgreSQL 통합 검증으로 구성되며, **전체 25개 실행·통과 기록은 확보되지 않았습니다.**

작성된 테스트를 실행하는 명령 예시는 다음과 같습니다. 실행 전 전용 환경과 설정을 확인해야 합니다. DB 테스트는 실제 DB에 임시 스키마·데이터를 생성하고 삭제합니다.

```powershell
# 프로젝트 루트에서, 의존성·테스트용 환경변수 설정 후
.\venv\Scripts\python.exe -m unittest discover -s backend -p test_ingest.py -v

# PostgreSQL 통합 테스트 포함: 운영 DB에 실행하지 않음
$env:RUN_DB_TESTS = '1'
.\venv\Scripts\python.exe -m unittest discover -s backend -p test_security.py -v
.\venv\Scripts\python.exe -m unittest discover -s backend -p test_database.py -v
```

---

## 📁 프로젝트 구조

```text
security-rag-chatbot/
├── backend/
│   ├── rag_chain.py       # LangGraph·Hybrid Search·평가·재시도
│   ├── main.py            # API·로그 접근·대시보드 집계·시작 순서
│   ├── ingest.py          # PDF 추출·OCR·청킹·증분 저장
│   ├── setup_ocr.py       # OCR 언어 데이터 설치·검증
│   ├── auth.py            # JWT·bcrypt·현재 사용자·관리자 확인
│   ├── database.py        # PostgreSQL 연결·테이블·사용자·로그 저장
│   ├── bootstrap_admin.py # 최초 관리자 승격 명령
│   ├── chroma_snapshot.py # 스냅샷 export·publish·복원
│   ├── settings.py        # 환경변수·Chroma 경로·CORS
│   ├── test_*.py          # 자동 테스트 및 수동 점검
│   ├── data/              # 공개 보안 가이드 PDF 6개
│   └── vectorstore/       # 로컬 생성 Chroma 데이터, Git 제외
├── frontend/src/          # React 로그인·챗봇·관리자 대시보드
├── docs/screenshots/      # 기존 서비스 화면 5개
├── docker-compose.yml     # 로컬 개발용 컨테이너 구성
├── .env.example           # 로컬 설정 예시
├── .env.production.example # 운영 설정 예시
└── DEPLOYMENT.md           # 설정 분리·스냅샷·배포 상세
```

---

## 🚀 로컬 실행 및 배포 안내

### 환경변수 준비

루트 [.env.example](.env.example)을 참고해 `.env`를 만들고 `OPENAI_API_KEY`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `SECRET_KEY`를 설정합니다. 실제 `.env`는 Git에 추가하지 않습니다. `SECRET_KEY`는 강한 무작위 값을 직접 지정해야 하며, 누락·공백이면 서버 시작을 거부합니다.

PDF 수집·질문 처리는 OpenAI API를 사용하며 비용이 발생할 수 있습니다. 수집이 완료된 Chroma 데이터 또는 게시된 스냅샷이 있어야 정상 검색할 수 있습니다.

### Docker 로컬 실행

Docker Compose를 준비합니다. 백엔드 이미지 기준은 Python 3.11, 프론트 빌드 이미지는 Node 20이며, OCR 언어 데이터는 이미지 빌드 때 설치합니다. Compose는 로컬 개발용으로 DB 주소를 `db:5432`, 프론트 빌드를 development 모드로 지정합니다.

```bash
docker compose up -d db
docker compose build backend
docker compose run --rm backend python ingest.py  # 최초 수집, OpenAI API 사용
docker compose up -d --build
# 화면: http://localhost
# API 문서: http://localhost:8001/docs
```

수집 전에 백엔드 이미지를 빌드해 현재 코드를 반영합니다. Chroma는 `backend/vectorstore`, PostgreSQL은 named volume에 저장합니다.

### Windows 로컬 실행 (PowerShell)

Python 3.12, Node.js 24.x, npm, PostgreSQL 15를 준비합니다. Docker의 런타임 버전과는 구분합니다. PostgreSQL에 `.env`의 `DB_NAME`과 일치하는 DB 및 접속 계정을 먼저 생성합니다.

프로젝트 루트에서:

```powershell
py -3.12 -m venv venv
.\venv\Scripts\python.exe -m pip install -r backend/requirements.txt
.\venv\Scripts\python.exe backend/setup_ocr.py # 한국어·영어 OCR 언어 데이터 설치
$env:DB_HOST = 'localhost' # 현재 프로세스에만 적용
.\venv\Scripts\python.exe backend/ingest.py # 최초 수집, OpenAI API 사용
.\venv\Scripts\python.exe -m uvicorn main:app --app-dir backend --host 127.0.0.1 --port 8001
```

별도 터미널에서:

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev -- --port 5173 --strictPort
```

화면: [http://localhost:5173](http://localhost:5173) / API 문서: [http://localhost:8001/docs](http://localhost:8001/docs)

서버 시작 시 `users`, `chat_logs`를 만들고 기존 로그의 username 컬럼이 없으면 추가합니다. PDF를 다시 수집한 뒤 백엔드를 재시작합니다. OCR 언어 데이터 기본 위치는 `backend/.tessdata`이며, `TESSDATA_PREFIX`를 지정하면 해당 경로에 언어 파일을 별도로 준비해야 합니다.

### 가입·최초 관리자·역할 변경

새 DB에는 계정이 자동 생성되지 않습니다. 화면에서 가입·로그인하며 가입 역할은 항상 EMPLOYEE입니다. 최초 관리자는 운영자가 기존 가입 계정에 한해 지정합니다.

```powershell
# 프로젝트 루트, 대상 DB 설정을 확인한 운영자만 실행
.\venv\Scripts\python.exe backend/bootstrap_admin.py <가입한_아이디>
```

Docker 로컬 환경에서는 같은 작업을 `docker compose run --rm backend python bootstrap_admin.py <가입한_아이디>`로 수행할 수 있습니다. 관리자가 이미 있으면 부트스트랩 명령은 거부됩니다.

이후 역할 변경은 ADMIN 토큰으로 `PATCH /admin/users/{username}/role`에 `{"role":"EMPLOYEE"}`, `{"role":"SECURITY"}` 또는 `{"role":"ADMIN"}`을 보냅니다. 관리자는 자신의 ADMIN 권한을 해제할 수 없습니다. `/logs`는 일반 사용자에게 본인 최근 20개, ADMIN에게 전체 최근 20개를 반환합니다.

### 운영 환경

[운영 환경변수 예시](.env.production.example)와 [프론트 설정 예시](frontend/.env.production.example)를 참고해 호스팅 환경에 값을 지정합니다.

- **백엔드:** `APP_ENV=production`, DB 접속·TLS, `SECRET_KEY`, `OPENAI_API_KEY`, 실제 프론트 HTTPS origin인 `CORS_ORIGINS`를 설정합니다. 운영에서는 루트 `.env`를 자동 로드하지 않습니다.
- **검색 데이터:** `CHROMA_DIR`와 `CHROMA_RESTORE_FROM_DB=true`를 설정하고 서버 시작 전에 스냅샷을 게시합니다. 게시·재복원 절차는 [배포 가이드](DEPLOYMENT.md#chroma-재시작-복구)를 따릅니다.
- **Render 시작 명령:** `backend` 기준 `uvicorn main:app --host 0.0.0.0 --port $PORT --workers 1`.
- **프론트:** 실제 HTTPS 백엔드 주소를 `VITE_API_URL`로 빌드 시 지정합니다. 운영 빌드는 값 누락·HTTP 주소를 거부합니다. 개발 모드 기본 주소는 `http://localhost:8001`입니다.

```powershell
# frontend 폴더에서, 실제 서비스 주소로 바꿔 빌드
$env:VITE_API_URL = 'https://api.example.com'
npm.cmd run build
```

개별 프론트 실행·빌드는 프론트 환경변수 또는 프로세스 변수를 사용하며, Compose는 루트 `.env` 값을 빌드 인자로 전달합니다. CORS 허용 규칙·DB TLS·시크릿 관리 등 상세 설정은 [배포 가이드](DEPLOYMENT.md)를 참고하세요. 호스팅 제한·취약점 점검 내용은 해당 문서의 작성 시점 기준입니다.

---

## 한계 및 향후 개선

OCR 인식 정확도, 검색 성능 개선율, 환각 감소율, 운영 부하 성능에 대한 정량 비교 결과는 확보되지 않았습니다.

| 현재 한계 | 개선 방향 · 미구현 |
|---|---|
| 검색·답변 평가가 LLM에 의존하고 관련성을 결합 context 단위로 판단 | 안전한 종료 처리, 독립 평가 데이터셋·일반 RAG 비교 실험 |
| 출처가 검색 결과 기준이며 답변 문장과 직접 대응하지 않음 | 문장별 근거 검증 강화 |
| BM25를 매 검색마다 전체 문서에서 재구성 | 검색기 재사용·메모리·지연 시간 측정 |
| 미등록 PDF·누락 권한의 EMPLOYEE 기본 처리 | 권한 누락 거부 및 역할별 검색 회귀 검증 |
| 삭제·이름 변경 문서의 잔여 청크, 모델 변경 시 재임베딩 보장 부족 | 문서 목록·임베딩 버전 관리 |
| 스냅샷은 수동 게시, Chroma 변경 자동 역동기화 없음 | 갱신·복원 절차 자동화 |
| 프로세스별 RAG 직렬화, 운영 부하·비용 측정 부족 | 응답 시간·토큰·비용 관찰 및 부하 검증 |
| 로그 보관·삭제 정책 없음 | 보관 기간·접근 감사·삭제 정책 수립 |

화면은 대화 형태이지만 다음 질문에 이전 대화를 전달하지 않는 독립 QA입니다.
