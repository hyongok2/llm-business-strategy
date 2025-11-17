# **1. UI / UX (사용자 인터페이스)**

### 1) 사용자 인터페이스

* 챗 기반 질문 UI
* 시각화(차트/표/카드뷰)
* 모바일 최적화 UI
* 최근 질의 히스토리
* 고장 사례 추천 패널

### 2) 관리자 인터페이스

* 에이전트/Tool 모니터링
* 벡터·DB 상태 확인
* 평가 결과 대시보드
* 모델 라우팅 설정 화면

---

# **2. 지식 소스 정리 & 분류 체계**

### 1) 정형 데이터

* WO 테이블(고장/조치)
* 설비 기본정보
* 품질 로그
* 공정 파라미터 기록
* 알람/이벤트 로그

### 2) 비정형 데이터

* 보고서(PDF/Word)
* 매뉴얼
* 작업 지침서
* 개선 사례 문서
* 교육 자료

### 3) 지식 구조(온톨로지 기반 시맨틱 구조)

* 고장–증상–원인–조치
* 설비–공정–제품군
* WO 타입–원인코드–품질코드
* 제조 환경의 고유 용어·관계 정의

---

# **3. 처리 방법론 (LLM + Vector + DB 통합 엔진)**

### 1) MCP 기반 Tool Processing

* DB Query Tool → 정확한 수치 조회
* Vector Search Tool → 유사 사례 검색
* Document Tool → 문서 요약/추출
* Rule-based Tool → 주기/패턴 분석

### 2) Hybrid Query Pipeline

사용자 질의 → Intent 파악 → Tool 조합 → 결과 통합 → LLM 응답 구성.

### 3) Data Validation & Clean-Up

* 조치 데이터 정합성 확인
* 설비 정보/코드 자동 정제
* 벡터와 DB 간 Sync 점검

---

# **4. 정확성 평가 체계(Evaluation Framework)**

### 평가 요소

* Intent Accuracy
* Vector Recall@k
* DB 기반 Ground Truth 매칭
* Tool Execution Precision
* Follow-up Consistency

### 평가 도구

* 질문셋/정답셋 관리
* 응답–정답 diff view
* 점수 자동 산출
* Regression Test 자동화

---

# **5. LLM 운영 엔진(Serving & Routing Engine)**

### 1) 모델 라우팅 (Model Selection Routing)

* 시나리오 기반 모델 선택(FAQ→8B, 분석→20B)
* 토큰 길이 기반 Routing
* SLA 기반 Routing(빠른 모델·정확성 모델 선택)

### 2) Replica 라우팅

* 여러 GPU 노드 간 부하 기반 분산
* least-queue, round-robin, failover 전략

### 3) 동시접속 대응

* vLLM batching
* 스트리밍 응답
* 비동기 리포트 처리
* LLM 캐싱

---

# **6. Agent 운영 체계**

### 1) Scenario DSL/JSON

* Agent를 코드가 아닌 설정 파일로 정의
* 재사용 가능한 시나리오 템플릿

### 2) Workflow Builder

* 조건/벡터/DB/LLM 호출을 블록처럼 조립

### 3) Agent 버전 관리

* 변경 diff
* 영향도 분석(어떤 Tool 사용하는지)

---

# **7. 인프라 구성(On-Premise)**

### GPU 노드

* 최소 구성(동접 20~30): A10 2~3대
* 표준 구성(동접 50~100): A10 4~8대
* 확장 구성(동접 300+): L40/A100 기반 10~20대

### 서버 노드

* Backend API 서버
* Agent Orchestrator
* Vector DB(Qdrant)
* RDB
* 로그/모니터링 서버

### DevOps

* CI/CD
* 모델 버전 관리
* 모니터링(Grafana/Prometheus)
* Seq/ELK 로깅

---

# **8. 인력 & 기간 산정(예시: 실서비스 수준)**

## ① **기본 구성(6개월 구축)**

| 역할                | 투입     | 내용                |
| ----------------- | ------ | ----------------- |
| AI Architect      | 0.5명   | 구조 설계, 라우팅, 모델 운영 |
| Backend Dev       | 2명     | API/Agent/Tool 개발 |
| FE/UX             | 1명     | 사용자 UI 구축         |
| Data Engineer     | 1명     | DB/Vector/문서 처리   |
| MLOps             | 0.5명   | 모델 배포/서빙/모니터링     |
| Domain Expert(PI) | SDI 협업 | 지식 정의·평가          |

**총: 4~5명 중심 / 6개월 구축**

## ② **운영·확장 단계(1년)**

* 운영 1명
* 개선 개발 1~2명
* 데이터/지식 보강 1명

---

# 🎯 **최종 핵심 요약: SDI 제조지식서비스 = 아래 3가지의 결합**

## ✔ **A. 최종 사용자 서비스(6종)**

고장 분석, 설비 조회, 자동 리포트, 엔지니어 Q&A, 문서 지식, 자연어 DB 질의

## ✔ **B. 이를 위한 8대 구성요소**

UI/UX
지식 소스 분류 체계
Hybrid 처리 엔진(MCP 기반)
정확성 평가
LLM 운영 엔진(라우팅·Replica·Batching)
Agent 운영
인프라
조직·인력

## ✔ **C. 기간 & 인력**

4~5명 핵심팀 · 6개월 구축 → 운영 1년 확장 가능

* 이미지 같은 지식을 어떻게 사용자에게 제공할 것인지에 고민 필요
* 이미지를 생성하는 것은 현재 시점에 현실적이지 않음.
* 이미지 그 자체와 관련된 문서를 공통적인 방식으로 저장하는 플랫폼이 필요함.
* 그리고 그것은 LLM이 인식할 수 있게, 이미지 및 문서에 대한 설명을 Vector DB화 하여, LLM이 해당 URL 링크를 제공할 수 있도록 하는 방향으로 검토 필요함.
* 지식 시스템이 사용할 수 있는 지식 저장소를 구축하는 작업이 필요할 것 같음.
* 텍스트는 그 자체로 지식으로서 저장함. 멀티미디어는 별도의 저장공강에 보관하지만 그에 대한 설명과 URL을 가지고 활용하는 방안으로..
