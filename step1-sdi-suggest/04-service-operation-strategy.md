# **SDI PoC 이후 서비스 운영 전략 - 종합 문서**

---

## **📋 문서 개요**

**목적**: SDI PoC 완료 후 실제 서비스를 운영하기 위한 전체 전략 수립
**범위**: 고객 가치 → 시스템 아키텍처 → SI/솔루션 전략 → 실행 계획
**기간**: 3-6개월 (PoC 완료 → 운영 서비스 전환)

---

# **1. 고객 제공 가치 (지식 유형별 전략)**

## **1.1 비정형 지식 제공 전략**

### **대상 지식**
- 설비 매뉴얼 (PDF, Word)
- 작업 표준서 (SOP, WI)
- 보고서 (월간/주간/고장 보고서)
- 개선 제안서
- 회의록
- 이메일 기록
- 공정 설명서

### **제공 가치**

**현장 작업자 관점:**
```
AS-IS: 200페이지 매뉴얼 검색 → 30분 소요
TO-BE: "센서 A 이상 시 조치법?" → 10초 응답
효과: 시간 95% 단축
```

**엔지니어 관점:**
```
AS-IS: 과거 보고서 5개 뒤져서 유사 사례 찾기 → 2시간
TO-BE: "이 증상 과거 사례 찾아줘" → 1분 내 결과
효과: 시간 97% 단축
```

### **기술 구현 방안**

**파이프라인:**
```
문서 수집 → 전처리 → Chunking → Embedding → Vector 저장 → 검색
```

**구체적 기술 스택:**
```yaml
Chunking 전략:
  - 크기: 800자 (한글 기준)
  - Overlap: 200자
  - 분할 기준: 문단 단위 (semantic chunking)

Embedding 모델:
  - 한국어 특화: multilingual-e5-large
  - 대안: OpenAI text-embedding-3-small
  - Dimension: 1024

Vector DB:
  - Primary: Qdrant (온프레미스 배포 가능)
  - Alternative: Chroma (가볍고 빠름)
  - Index: HNSW (검색 속도 최적화)

메타데이터 필터링:
  필수 필드:
    - source: 문서명
    - doc_type: manual|sop|report|email
    - equipment_id: 설비 ID
    - date: 작성일
    - author: 작성자
    - category: 고장|품질|안전|교육
```

**Collection 관리:**
```yaml
문서 분류 체계:
  L1_설비매뉴얼:
    - 설비별 분리 (설비당 1개 Collection)
  L2_작업표준:
    - 공정별 분리
  L3_보고서:
    - 시간별 분리 (분기별 또는 연도별)
  L4_임시문서:
    - 단기 보관용
```

### **운영 전략**

**문서 갱신:**
- 신규 문서: 자동 수집 → 검증 → 임베딩
- 수정 문서: 버전 관리 + 재임베딩
- 삭제 문서: Soft delete (메타데이터만 비활성화)

**품질 관리:**
```
1. 문서 품질 점수 산정
   - 완성도, 최신성, 참조 빈도
2. 검색 품질 모니터링
   - Hit rate, MRR (Mean Reciprocal Rank)
3. 사용자 피드백 수집
   - 도움됨/안됨 버튼
```

---

## **1.2 반정형 지식 제공 전략**

### **대상 지식**
- Trouble 이력 (고장 발생-원인-조치)
- 품질 불량 사례
- WO (Work Order) 이력
- FMEA 기록
- 설비 이벤트 로그
- 조치 일지

### **제공 가치**

**현장 작업자:**
```
AS-IS: 유사 고장 찾기 → DB 쿼리 몰라서 포기
TO-BE: "이런 증상 과거에 있었어?" → 즉시 사례 제시
효과: 의사결정 속도 80% 향상
```

**품질 엔지니어:**
```
AS-IS: 불량 원인 분석 → 3일
TO-BE: AI가 유사 사례 + 원인 후보 제시 → 반나절
효과: 분석 시간 85% 단축
```

### **기술 구현 방안**

**Hybrid Retrieval 전략:**
```yaml
검색 방식:
  - Vector Search: 70% (의미적 유사도)
  - Keyword Search: 30% (BM25 알고리즘)
  - 결합: Reciprocal Rank Fusion (RRF)

구조화 필드 활용:
  필수 필드:
    - equipment_id: 설비 ID (필터링)
    - fault_code: 고장 코드 (정확 매칭)
    - timestamp: 발생 시간 (시간 가중치)
    - severity: 심각도 (우선순위)
    - resolution_status: 해결 여부

  자연어 필드:
    - symptom: 증상 설명 (Vector)
    - root_cause: 원인 설명 (Vector)
    - action_taken: 조치 내용 (Vector)
```

**CBR (Case-Based Reasoning) 알고리즘:**
```python
# 의사 코드
def find_similar_cases(query_symptom, equipment_id):
    # 1단계: 필터링
    candidates = filter_by_equipment(equipment_id)

    # 2단계: Vector 검색
    vector_results = vector_search(query_symptom, candidates)

    # 3단계: Keyword 검색
    keyword_results = bm25_search(query_symptom, candidates)

    # 4단계: RRF 결합
    combined = reciprocal_rank_fusion(vector_results, keyword_results)

    # 5단계: Re-ranking
    reranked = rerank_by_recency(combined)

    return top_k(reranked, k=5)
```

### **운영 전략**

**이력 데이터 관리:**
```yaml
수집 주기: 일배치 (매일 02:00)
수집 대상:
  - 전날 발생한 신규 WO
  - 완료된 조치 이력
  - 품질 불량 기록

데이터 정제:
  - 중복 제거
  - 필수 필드 검증
  - 텍스트 정규화

임베딩 갱신:
  - 증분 업데이트 (신규만)
  - 주간 전체 재임베딩 (일요일)
```

---

## **1.3 정형 지식 제공 전략**

### **대상 지식**
- MES 데이터 (생산 실적, WO 현황)
- EMS 데이터 (설비 상태, 알람)
- LIMS 데이터 (품질 지표)
- Time-series (센서 데이터)
- 통계 데이터 (집계 테이블)

### **제공 가치**

**현장 관리자:**
```
AS-IS: MES 로그인 → 메뉴 5번 클릭 → 엑셀 다운 → 분석
TO-BE: "오늘 A라인 WO 현황 보여줘" → 즉시 결과
효과: 데이터 접근 시간 90% 단축
```

**경영진:**
```
AS-IS: 주간 보고서 작성 → 3시간
TO-BE: "지난주 BM TOP5와 트렌드 보고서 만들어줘" → 3분
효과: 보고서 작성 95% 단축
```

### **기술 구현 방안**

**NL2SQL 파이프라인:**
```yaml
1. 자연어 → SQL 변환:
   도구: LangChain SQLDatabaseChain
   LLM: GPT-4 or Qwen-72B

2. Schema 매핑:
   형식: JSON Metadata
   내용:
     - 테이블명 + 한글명
     - 컬럼명 + 한글명 + 데이터 타입
     - 주요 Join 관계
     - 샘플 쿼리

3. Query 검증:
   - Dry-run 실행 (EXPLAIN)
   - Row 제한 (MAX 1000)
   - Timeout (10초)
   - Dangerous keyword 차단 (DROP, DELETE, UPDATE)

4. 결과 정규화:
   형식: JSON → LLM 친화적
   예시:
   {
     "data": [...],
     "summary": "총 15건, 평균 3.2회",
     "chart_type": "bar",
     "insights": ["BM이 QR보다 2배 많음"]
   }
```

**Schema Metadata 예시:**
```json
{
  "table": "work_orders",
  "korean_name": "작업지시",
  "columns": [
    {
      "name": "wo_id",
      "korean": "WO번호",
      "type": "string",
      "sample": "WO-2024-001"
    },
    {
      "name": "equipment_id",
      "korean": "설비ID",
      "type": "string",
      "values": ["EQ-001", "EQ-002"]
    },
    {
      "name": "fault_type",
      "korean": "고장유형",
      "type": "enum",
      "values": ["BM", "QR", "PM"]
    }
  ],
  "sample_queries": [
    {
      "question": "오늘 BM 건수는?",
      "sql": "SELECT COUNT(*) FROM work_orders WHERE fault_type='BM' AND DATE(created_at) = CURDATE()"
    }
  ]
}
```

### **운영 전략**

**DB 접근 관리:**
```yaml
Read-Only 계정:
  - SELECT만 허용
  - 특정 스키마만 접근

Connection Pooling:
  - 최대 동시 연결: 20
  - Timeout: 30초

캐싱 전략:
  - 집계 쿼리 결과 캐싱 (Redis)
  - TTL: 5분
  - Cache key: query_hash + date
```

---

# **2. 시스템 아키텍처 (6-Layer 구조)**

## **2.1 사용자 UI/UX Layer**

### **필수 기능**

**모바일 우선 설계** (SDI 요구사항)
```yaml
플랫폼:
  - 모바일 웹 (PWA)
  - iOS/Android 네이티브 (선택)
  - 데스크톱 웹

반응형 디자인:
  - 브레이크포인트: 320px / 768px / 1024px
  - 터치 최적화 (버튼 크기 48px 이상)
  - 오프라인 대응 (Service Worker)
```

**핵심 UI 기능:**

**1. 대화형 인터페이스**
```
[채팅 UI]
  - 자연어 입력창
  - 음성 입력 (선택)
  - 이미지 첨부 (고장 사진)

[응답 표시]
  - Markdown 렌더링
  - 표/차트 시각화
  - 파일 다운로드
  - 소스 출처 표시 (Citation)
```

**2. 컨텍스트 관리**
```
[세션 관리]
  - 대화 이력 저장 (무한 스크롤)
  - 세션 전환 (멀티탭)
  - 즐겨찾기

[연계 질문]
  - 이전 대화 컨텍스트 유지
  - "더 자세히", "비슷한 사례" 버튼
  - Follow-up 추천 질문
```

**3. 사용자 설정**
```
[개인화]
  - 담당 설비 등록 → 필터링 자동 적용
  - 자주 쓰는 질문 템플릿
  - 알림 설정

[권한 관리]
  - Role-based: 작업자/엔지니어/관리자
  - Data-level: 설비별/라인별 접근 제어
```

### **사용자 경험 설계**

**응답 속도 목표:**
```
- 일반 질문: <3초
- DB 쿼리: <5초
- 복잡한 분석: <10초

로딩 상태 표시:
  - Skeleton UI
  - 진행률 표시 (분석 중...)
  - 스트리밍 응답 (GPT 스타일)
```

---

## **2.2 지식 제공 Layer (기술 구현)**

### **RAG 엔진**

**아키텍처:**
```
[Query] → [Router] → [Retriever] → [Reranker] → [Generator]
```

**Query Router (질의 분류):**
```python
def route_query(query: str) -> str:
    """
    질의를 3가지 지식 유형으로 분류
    """
    if is_db_query(query):
        return "structured"  # NL2SQL
    elif is_case_query(query):
        return "semi-structured"  # Hybrid
    else:
        return "unstructured"  # Vector
```

**Retriever (검색 엔진):**
```yaml
비정형:
  - Vector 검색 (top-k=10)
  - Metadata 필터링

반정형:
  - Hybrid (Vector 70% + BM25 30%)
  - 구조 필드 필터링

정형:
  - NL2SQL 실행
  - 결과 정규화
```

**Reranker (재정렬):**
```yaml
모델: cross-encoder/ms-marco-MiniLM-L-12-v2
목적: 검색 결과 정확도 향상
처리: top-10 → top-3 재정렬
```

**Generator (응답 생성):**
```yaml
LLM:
  - Primary: Qwen-72B (온프레미스)
  - Fallback: GPT-4o-mini (클라우드)

Prompt Template:
  - System: 역할 정의 (제조 전문가)
  - Context: 검색 결과
  - Query: 사용자 질문
  - Constraints: 답변 제약 (출처 명시, 환각 방지)
```

### **지식 베이스 관리**

**데이터 파이프라인:**
```
[수집] → [검증] → [변환] → [임베딩] → [저장] → [인덱싱]
```

**수집 (Ingestion):**
```yaml
비정형:
  - 파일 시스템 감시 (FileWatcher)
  - SharePoint 연동
  - 이메일 수집 (IMAP)

반정형:
  - DB 배치 (매일 02:00)
  - API 폴링 (MES/EMS)

정형:
  - 실시간 연동 (JDBC/ODBC)
```

---

## **2.3 에이전트 운영 관리 Layer**

### **Agent Hell 방지 전략**

**Hierarchical Agent Architecture:**
```
[Master Agent]
  ├─ [Retrieval Team]
  │   ├─ Document Agent
  │   ├─ Case Agent
  │   └─ DB Agent
  ├─ [Analysis Team]
  │   ├─ Fault Analysis Agent
  │   └─ Quality Analysis Agent
  └─ [Generation Team]
      ├─ Report Generator
      └─ Chart Generator
```

**Agent 표준화 (LangGraph 기반):**
```python
from langgraph.graph import StateGraph

# 표준 Agent 인터페이스
class StandardAgent:
    def __init__(self, name, tools, llm):
        self.name = name
        self.tools = tools
        self.llm = llm

    def execute(self, state):
        # 표준화된 실행 로직
        pass
```

**Agent 통신 프로토콜 (MCP):**
```yaml
메시지 형식:
  - type: request|response|error
  - agent_id: 발신자
  - payload: 데이터
  - metadata: 추적 정보

Routing:
  - Message Queue: RabbitMQ
  - Protocol: AMQP
```

### **Agent 모니터링**

**성능 메트릭:**
```yaml
응답 시간:
  - p50: <2초
  - p95: <5초
  - p99: <10초

성공률:
  - Agent 실행 성공: >95%
  - 최종 응답 성공: >90%

토큰 사용량:
  - 일일 평균: 추적
  - 비용 알람: 설정값 초과 시
```

**Observability (Galileo AI):**
```yaml
추적:
  - Request tracing (분산 추적)
  - Agent 호출 체인
  - 병목 지점 식별

알림:
  - 응답 시간 초과
  - 에러율 급증
  - 토큰 사용량 초과
```

---

## **2.4 인프라 & 스케일링 Layer**

### **동시 접속자 대응**

**예상 부하:**
```yaml
SDI 규모:
  - 총 직원: ~500명
  - 동시 사용자: 50-100명 (peak)
  - 일일 요청: ~2,000건

응답 시간 목표:
  - 평균: 3초
  - Peak 시: 5초
```

**스케일링 전략:**

**1. Load Balancer**
```yaml
도구: Nginx or HAProxy
전략:
  - Round-robin (기본)
  - Least connections (peak 시)

Health Check:
  - Interval: 10초
  - Timeout: 5초
  - Unhealthy threshold: 3회
```

**2. Agent Pool (동적 스케일링)**
```yaml
Agent 서버:
  - 최소: 2대
  - 최대: 5대
  - Scale-up 조건: CPU >70% for 5min
  - Scale-down 조건: CPU <30% for 15min

컨테이너화:
  - Docker + Kubernetes
  - Auto-scaling: HPA (Horizontal Pod Autoscaler)
```

**3. LLM 서빙 (vLLM)**
```yaml
GPU 서버:
  - GPU: NVIDIA A100 40GB × 2 or H100 80GB × 1
  - vLLM: 최대 처리량 최적화

모델 배치:
  - Qwen-72B-Instruct (양자화 INT4)
  - Max batch size: 32
  - Max tokens: 4096

성능:
  - Throughput: ~50 tokens/sec
  - Latency: <2초 (평균)
```

**4. Cache Layer (Redis)**
```yaml
캐싱 전략:
  - 자주 묻는 질문 (FAQ)
  - DB 쿼리 결과
  - Embedding 결과 (문서)

TTL:
  - FAQ: 1시간
  - DB 쿼리: 5분
  - Embedding: 무제한 (LRU 정책)

용량:
  - 메모리: 32GB
  - Hit rate 목표: >60%
```

### **인프라 구성**

**온프레미스 구성:**
```yaml
서버 사양:
  Frontend:
    - CPU: 8 core
    - RAM: 16GB
    - Disk: 500GB SSD
    - 수량: 2대 (HA)

  Agent Server:
    - CPU: 16 core
    - RAM: 64GB
    - Disk: 1TB SSD
    - 수량: 2-5대 (Auto-scaling)

  GPU Server:
    - GPU: A100 40GB × 2
    - CPU: 32 core
    - RAM: 256GB
    - Disk: 2TB NVMe
    - 수량: 1대 (우선), 2대 (이상적)

  Vector DB:
    - CPU: 16 core
    - RAM: 128GB
    - Disk: 4TB SSD
    - 수량: 1대

  Cache/MQ:
    - CPU: 8 core
    - RAM: 64GB
    - Disk: 500GB SSD
    - 수량: 1대
```

---

## **2.5 개발 지원 도구 Layer**

### **평가 프레임워크**

**자동 평가 (RAGAS 기반):**
```yaml
메트릭:
  Retrieval 품질:
    - Context Precision: >0.80
    - Context Recall: >0.85

  Generation 품질:
    - Faithfulness: >0.85
    - Answer Relevancy: >0.90

  Business 품질:
    - Response Time: <3초
    - Success Rate: >90%
```

**평가 데이터셋:**
```yaml
구성:
  - Golden QA pairs: 300개
  - 카테고리별: 고장(100), 품질(100), 일반(100)
  - 난이도별: 쉬움(100), 중간(150), 어려움(50)

갱신:
  - 월 1회 리뷰
  - 실패 케이스 추가
  - 사용자 피드백 반영
```

**사람 평가 도구:**
```yaml
기능:
  - Side-by-side 비교 (응답 vs 실제 데이터)
  - 5점 척도 평가
  - 코멘트 입력
  - 출처 검증

UI:
  - 웹 기반 평가 대시보드
  - 평가 대상 무작위 샘플링
  - 평가자별 통계
```

### **개발 도구**

**Prompt Engineering:**
```yaml
도구: LangSmith or PromptLayer
기능:
  - Prompt 버전 관리
  - A/B 테스트
  - 성능 비교
  - 최적화 추적
```

**Debugging:**
```yaml
로깅:
  - 구조화된 로그 (JSON)
  - 레벨: DEBUG, INFO, WARN, ERROR
  - 추적: Request ID 기반

Trace:
  - LangSmith Tracing
  - Agent 호출 체인 시각화
  - 병목 지점 식별
```

**CI/CD:**
```yaml
파이프라인:
  1. 코드 푸시 → GitHub
  2. 자동 테스트 (pytest)
  3. Docker 이미지 빌드
  4. 스테이징 배포
  5. 자동 평가 (RAGAS)
  6. 승인 후 프로덕션 배포

도구:
  - GitHub Actions or GitLab CI
  - Docker Registry
  - Kubernetes rolling update
```

---

## **2.6 평가 & 모니터링 Layer**

### **실시간 모니터링**

**시스템 메트릭:**
```yaml
인프라:
  - CPU/Memory/Disk 사용률
  - Network I/O
  - GPU 활용률

애플리케이션:
  - 요청 처리량 (RPS)
  - 응답 시간 (p50/p95/p99)
  - 에러율
  - Active users
```

**품질 메트릭:**
```yaml
AI 성능:
  - Faithfulness 추세
  - Answer Relevancy 추세
  - 사용자 만족도 (Thumbs up/down)

비즈니스:
  - DAU/MAU
  - 질문 카테고리 분포
  - 해결률 (Follow-up 없이 종료)
```

**대시보드:**
```yaml
도구: Grafana + Prometheus
패널:
  - System Overview
  - AI Performance
  - User Activity
  - Cost Tracking (토큰 사용량)

알람:
  - Slack/Teams 연동
  - PagerDuty (Critical)
```

---

# **3. SI vs 솔루션 전략**

## **3.1 SI 요소 (프로젝트별 커스터마이징)**

### **고객사별 맞춤 개발**

**데이터 연동:**
```yaml
SI 작업:
  - MES/EMS/LIMS DB 스키마 분석
  - ETL 파이프라인 구축
  - Schema Metadata 작성 (NL2SQL용)
  - 초기 데이터 마이그레이션

소요 기간: 2-4주
인력: DataOps 엔지니어 2명
```

**도메인 지식 구축:**
```yaml
SI 작업:
  - 고객사 문서 수집 및 분류
  - Chunking & Embedding
  - Collection 설계
  - 초기 품질 검증

소요 기간: 4-6주
인력: ML 엔지니어 1명, 도메인 전문가 1명
```

**커스텀 Agent 개발:**
```yaml
SI 작업:
  - 고객 시나리오 분석
  - 전용 Agent 설계
  - Tool 개발 (특수 DB 쿼리 등)
  - 통합 테스트

소요 기간: 4-8주
인력: Agent 개발자 2명
```

**UI/UX 커스터마이징:**
```yaml
SI 작업:
  - 고객사 브랜딩 적용
  - 워크플로우 최적화
  - 권한 체계 구현
  - 모바일 최적화

소요 기간: 3-4주
인력: Frontend 개발자 2명
```

---

## **3.2 솔루션 요소 (재사용 가능 플랫폼)**

### **Core Platform (공통 기능)**

**MKS (Manufacturing Knowledge System) Engine:**
```yaml
재사용 가능 모듈:
  1. RAG Core Engine
     - Query Router
     - Vector Retriever
     - Reranker
     - Generator

  2. Agent Framework
     - Hierarchical Agent 구조
     - LangGraph 기반 표준 인터페이스
     - MCP 통신 프로토콜

  3. Knowledge Management
     - Document Ingestion Pipeline
     - Embedding Pipeline
     - Vector DB 관리

  4. NL2SQL Engine
     - Schema Mapper
     - Query Generator
     - Result Normalizer

  5. Evaluation Framework
     - RAGAS 통합
     - Custom Metrics
     - Dashboard
```

**Admin Console:**
```yaml
기능:
  - 사용자 관리
  - 권한 설정
  - 문서 업로드/관리
  - Agent 설정
  - 모니터링 대시보드
  - 평가 도구

재사용률: 95%
```

**Reference Stack:**
```yaml
배포 패키지:
  - Docker Compose 파일
  - Kubernetes Helm Chart
  - 설치 가이드
  - 기본 설정 템플릿

구성:
  - Frontend (React)
  - Backend API (FastAPI)
  - Agent Server (LangGraph)
  - Vector DB (Qdrant)
  - Cache (Redis)
  - MQ (RabbitMQ)
  - LLM Server (vLLM)
```

### **비즈니스 모델**

**패키지형 제품:**
```yaml
MKS Core Platform:
  - 가격: 라이선스당 월 500만원
  - 포함: Core Engine + Admin Console + 기본 지원
  - 제외: 커스터마이징, 데이터 연동

Add-on Modules:
  - Advanced Analytics: 월 200만원
  - Multi-language: 월 100만원
  - Premium Support: 월 300만원
```

**프로젝트형 + 라이선스:**
```yaml
Phase 1 - 구축 (SI):
  - 기간: 3-6개월
  - 비용: 2-5억원
  - 내용: 데이터 연동, 커스터마이징, 구축

Phase 2 - 운영 (솔루션):
  - 라이선스: 월 500만원
  - 유지보수: 월 300만원
  - GPU 클라우드: 월 1,000만원 (선택)
```

---

# **4. 실행 로드맵 & 리소스**

## **4.1 3-6개월 실행 계획**

### **Week 1-2: 평가 프레임워크 구축**
```yaml
목표: SDI 중간보고 피드백 대응
작업:
  - RAGAS 통합
  - 평가 데이터셋 300개 구축
  - 자동 평가 파이프라인
  - 사람 평가 도구 개발

산출물:
  - 평가 대시보드
  - 주간 평가 리포트

인력: 2명 (ML 엔지니어)
```

### **Week 3-4: Agent 관리 체계**
```yaml
목표: Agent Hell 방지
작업:
  - Hierarchical Architecture 설계
  - LangGraph 표준화
  - MCP 프로토콜 구현
  - Monitoring 통합 (Galileo)

산출물:
  - Agent Framework 문서
  - 표준 Agent 템플릿

인력: 3명 (Agent 개발자)
```

### **Week 5-8: 지식 3분류 구현**
```yaml
목표: 비정형/반정형/정형 파이프라인 완성
작업:
  비정형:
    - Chunking 전략 최적화
    - Qdrant 배포
    - Collection 관리 시스템

  반정형:
    - Hybrid Retrieval 구현
    - CBR 알고리즘
    - 이력 데이터 ETL

  정형:
    - NL2SQL 고도화
    - Schema Metadata 자동화
    - Query 검증 강화

산출물:
  - 통합 RAG Engine
  - 지식 관리 Admin

인력: 4명 (ML 2, DataOps 2)
```

### **Week 9-12: 운영 인프라 구축**
```yaml
목표: 안정적 서비스 운영 기반
작업:
  - GPU 서버 구축 & vLLM 배포
  - Load Balancer 설정
  - Auto-scaling 구성
  - Redis 캐싱
  - 모니터링 대시보드

산출물:
  - 프로덕션 환경
  - 운영 매뉴얼

인력: 3명 (DevOps 2, SRE 1)
```

### **Week 13-16: UI/UX 개발**
```yaml
목표: 모바일 우선 UI 완성
작업:
  - 채팅 UI (PWA)
  - 세션 관리
  - 사용자 설정
  - 권한 체계
  - 모바일 최적화

산출물:
  - 프로덕션 UI
  - 사용 가이드

인력: 3명 (Frontend 2, Designer 1)
```

### **Week 17-20: 통합 테스트 & 최적화**
```yaml
목표: 품질 검증 및 성능 최적화
작업:
  - 부하 테스트 (50-100 동시 사용자)
  - 성능 튜닝
  - 보안 점검
  - 사용자 수용 테스트 (UAT)

산출물:
  - 테스트 리포트
  - 성능 벤치마크

인력: 4명 (QA 2, Security 1, Performance 1)
```

### **Week 21-24: 파일럿 운영 & 피드백**
```yaml
목표: 실사용자 검증
작업:
  - 50명 파일럿 운영
  - 주간 피드백 수집
  - 버그 수정
  - 기능 개선

산출물:
  - 사용자 만족도 조사
  - 개선 백로그

인력: 5명 (Full-stack 3, Support 2)
```

---

## **4.2 인력 구성**

### **필수 역할 (총 12-15명)**

```yaml
Core Team (8명):
  1. LLM/ML 엔지니어: 2명
     - RAG 파이프라인
     - Embedding 최적화
     - 평가 프레임워크

  2. Agent 개발자: 2명
     - LangGraph 구현
     - Agent 표준화
     - MCP 통신

  3. DataOps 엔지니어: 2명
     - DB 연동
     - ETL 파이프라인
     - Schema 관리

  4. Frontend 개발자: 2명
     - React/PWA
     - 모바일 최적화
     - UX 구현

Support Team (4-7명):
  5. DevOps/SRE: 2명
     - 인프라 구축
     - 모니터링
     - Auto-scaling

  6. QA: 1명
     - 테스트 설계
     - 품질 검증

  7. 도메인 전문가: 1-2명
     - 지식 검증
     - 시나리오 설계

  8. UI/UX Designer: 1명

  9. Project Manager: 1명
```

---

## **4.3 비용 산출**

### **초기 구축 비용 (3-6개월)**

```yaml
인건비:
  - Core Team (8명 × 6개월): 2.4억원
  - Support Team (5명 × 4개월): 1.0억원
  - 소계: 3.4억원

인프라 (온프레미스):
  - GPU 서버 (A100 × 2): 1.5억원
  - Agent/Web 서버 (5대): 0.5억원
  - Vector DB 서버: 0.3억원
  - 네트워크/스토리지: 0.2억원
  - 소계: 2.5억원

소프트웨어:
  - LLM 라이선스: 무료 (Qwen)
  - 개발 도구: 0.2억원
  - 모니터링: 0.1억원
  - 소계: 0.3억원

기타:
  - 교육/컨설팅: 0.2억원
  - 예비비 (10%): 0.6억원

총계: 7.0억원
```

### **연간 운영 비용**

```yaml
인건비:
  - 운영 인력 (5명): 3.0억원/년

인프라:
  - 전기/냉각: 0.5억원/년
  - 유지보수: 0.3억원/년

소프트웨어:
  - 모니터링/도구: 0.2억원/년

총계: 4.0억원/년
```

---

## **4.4 성공 지표 (KPI)**

### **기술 지표**

```yaml
Phase 1 (3개월):
  - Faithfulness: >0.80
  - Answer Relevancy: >0.85
  - Response Time: <5초
  - Availability: >95%

Phase 2 (6개월):
  - Faithfulness: >0.85
  - Answer Relevancy: >0.90
  - Response Time: <3초
  - Availability: >99%
```

### **비즈니스 지표**

```yaml
Phase 1 (파일럿):
  - Active Users: 50명
  - Daily Queries: 100건
  - User Satisfaction: >70%

Phase 2 (전사 확대):
  - Active Users: 200명
  - Daily Queries: 500건
  - User Satisfaction: >80%
  - MTTR 단축: 30%
  - 보고서 시간 절감: 50%
```

---

## **5. SDI-엠아이큐브 협업 전략**

### **5.1 단기 협력 (PoC 완료 후 6개월)**

**SDI 역할:**
```yaml
데이터 제공:
  - 제조 데이터 (MES/EMS/LIMS)
  - 문서 (매뉴얼, 보고서, SOP)
  - 도메인 전문가 지원

검증 및 피드백:
  - 파일럿 사용자 50명 제공
  - 주간 피드백 세션
  - 평가 데이터셋 구축 협력

인프라 지원:
  - 온프레미스 서버 공간 제공
  - 네트워크 접근 권한
```

**엠아이큐브 역할:**
```yaml
시스템 구축:
  - MKS Platform 개발
  - 데이터 연동
  - UI/UX 개발

운영 지원:
  - 기술 지원
  - 장애 대응
  - 성능 최적화
```

### **5.2 중기 협력 (1-2년)**

**레퍼런스 구축:**
```
- SDI 성공 사례 → 제조업 마케팅 자료
- 공동 백서 발간
- 산업 컨퍼런스 발표
```

**기술 공동 개발:**
```
- 2차전지 특화 모델 개발
- 품질 예측 AI 고도화
- Digital Twin 연동 PoC
```

### **5.3 장기 협력 (3년+)**

**테스트베드:**
```
- SDI를 첨단 제조 AI 테스트베드로 활용
- 신기술 우선 적용 (Ontology, Knowledge Graph)
- 연구개발 협력
```

**사업 확장:**
```
- 2차전지 산업 레퍼런스 → 타 산업 확대
- SDI 그룹사 확대 (SDI → 삼성전자 등)
- 글로벌 시장 진출 협력
```

---

## **6. 향후 제안 프레임워크**

### **6.1 완료 보고 구성안 (10-15분)**

**1. PoC 성과 요약 (3분)**
- 주요 달성 지표
- 시연 (2분)
- 효과 측정 결과

**2. 중간보고 피드백 대응 (3분)**
- 평가 프레임워크 구축 계획
- Agent 관리 전략
- 유지보수 효율화 방안

**3. 향후 제안 (4분)**
- 단기: 운영 서비스 전환 (6개월)
- 중기: 레퍼런스화 및 확산 (1-2년)
- 장기: 차세대 제조 AI (3년+)

**4. 협업 전략 (3분)**
- SDI-엠아이큐브 역할 분담
- 기대 효과
- Next Steps

**5. Q&A (2-3분)**

---

## **7. 핵심 메시지**

### **기술적 우위:**
```
✅ 지식 3분류 체계 (비정형/반정형/정형)
✅ Hierarchical Agent Architecture
✅ 평가 기반 품질 관리
✅ 모바일 우선 UX
```

### **비즈니스 가치:**
```
✅ MTTR 30% 단축
✅ 보고서 작성 시간 70% 절감
✅ 지식 자산화 및 인력 리스크 감소
✅ 데이터 기반 의사결정 문화
```

### **확장 가능성:**
```
✅ SI + 솔루션 Hybrid 모델
✅ 재사용 가능한 Core Platform
✅ Digital Twin/Ontology 진화 경로
✅ 타 산업 적용 가능
```

---

## **8. 결론**

본 전략은 SDI PoC 완료 후 **실제 운영 서비스로 전환**하기 위한 종합 계획입니다.

**핵심 요약:**
1. ✅ **지식 3분류** 기반 차별화된 기술 전략
2. ✅ **6-Layer 아키텍처**로 확장 가능한 시스템 설계
3. ✅ **SI/솔루션 분리** 전략으로 비즈니스 모델 명확화
4. ✅ **24주 실행 로드맵**과 구체적 인력/비용 산출
5. ✅ **SDI 협업 전략**으로 Win-Win 구조 구축

**다음 단계:**
- Step1 strategy-overview.md에 핵심 요약 반영
- 완료 보고 PPT 작성
- S&S 사업부와 협업 전략 논의
