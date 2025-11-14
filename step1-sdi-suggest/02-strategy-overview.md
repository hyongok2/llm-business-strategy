# **1. 단기 전략 — SDI PoC 이후 운영·완성도 확보 및 제품화 전략**

> **전략 목표**: SDI PoC 완료 후 3-6개월 내 실제 운영 서비스로 전환
> **핵심 방향**: 지식 3분류 기반 차별화 + 확장 가능한 아키텍처 + SI/솔루션 Hybrid 모델

---

## **📋 핵심 전략 요약**

### **1. 고객 제공 가치 — 지식 유형별 3분류 전략**

#### **비정형 지식** (문서 기반)
```yaml
대상: 매뉴얼, SOP, 보고서, 이메일
기술: Vector Search (Qdrant) + Semantic Chunking
효과: 검색 시간 95% 단축 (30분 → 10초)
```

#### **반정형 지식** (이력 기반)
```yaml
대상: 고장 이력, WO, 품질 사례
기술: Hybrid Retrieval (Vector 70% + BM25 30%)
효과: 분석 시간 85% 단축 (3일 → 반나절)
```

#### **정형 지식** (DB 기반)
```yaml
대상: MES/EMS/LIMS 데이터
기술: NL2SQL + Schema Metadata
효과: 데이터 접근 90% 단축 (클릭 10번 → 질문 1번)
```

**→ 상세 내용**: [04-service-operation-strategy.md](./04-service-operation-strategy.md) Section 1

---

### **2. 시스템 구조 — 6-Layer 아키텍처**

```
┌─────────────────────────────────────────────┐
│ Layer 1: UI/UX (모바일 우선 PWA)             │
├─────────────────────────────────────────────┤
│ Layer 2: 지식 제공 (RAG + Hybrid + NL2SQL)   │
├─────────────────────────────────────────────┤
│ Layer 3: 에이전트 관리 (Hierarchical Agent)  │
├─────────────────────────────────────────────┤
│ Layer 4: 인프라 & 스케일링 (GPU + K8s)       │
├─────────────────────────────────────────────┤
│ Layer 5: 개발 지원 도구 (RAGAS + LangSmith)  │
├─────────────────────────────────────────────┤
│ Layer 6: 평가 & 모니터링 (Grafana + Galileo) │
└─────────────────────────────────────────────┘
```

**핵심 기술 스택:**
- **LLM**: Qwen-72B (vLLM 서빙)
- **Vector DB**: Qdrant (온프레미스)
- **Agent**: LangGraph + MCP
- **Infra**: GPU A100 × 2, Kubernetes

**→ 상세 내용**: [04-service-operation-strategy.md](./04-service-operation-strategy.md) Section 2

---

### **3. SI vs 솔루션 전략**

#### **SI 요소** (프로젝트별 커스터마이징)
- 고객사 데이터 연동 (MES/EMS/LIMS)
- 도메인 지식 구축 (문서 수집 & Embedding)
- 커스텀 Agent 개발
- UI/UX 브랜딩

**소요**: 3-6개월, 2-5억원

#### **솔루션 요소** (재사용 가능 플랫폼)
- MKS Core Engine (RAG + Agent Framework)
- Admin Console (사용자/권한/모니터링)
- Reference Stack (Docker/K8s 배포)

**비즈니스 모델**: 월 500만원 라이선스 + SI 구축비

**→ 상세 내용**: [04-service-operation-strategy.md](./04-service-operation-strategy.md) Section 3

---

### **4. 실행 로드맵 — 24주 계획**

| 기간 | 목표 | 주요 작업 | 인력 |
|------|------|-----------|------|
| **Week 1-2** | 평가 프레임워크 | RAGAS 통합, 평가셋 300개 | 2명 |
| **Week 3-4** | Agent 관리 체계 | Hierarchical 설계, MCP 구현 | 3명 |
| **Week 5-8** | 지식 3분류 구현 | Vector/Hybrid/NL2SQL 파이프라인 | 4명 |
| **Week 9-12** | 인프라 구축 | GPU 서버, K8s, 모니터링 | 3명 |
| **Week 13-16** | UI/UX 개발 | 모바일 PWA, 세션 관리 | 3명 |
| **Week 17-20** | 통합 테스트 | 부하 테스트, 보안 점검 | 4명 |
| **Week 21-24** | 파일럿 운영 | 50명 파일럿, 피드백 수집 | 5명 |

**→ 상세 일정**: [04-service-operation-strategy.md](./04-service-operation-strategy.md) Section 4.1

---

## **📊 주요 수치 및 지표**

### **투자 비용**
```yaml
초기 구축 (6개월):
  인건비: 3.4억원 (12-15명)
  인프라: 2.5억원 (GPU 서버 포함)
  기타: 0.5억원
  총계: 7.0억원

연간 운영:
  인건비: 3.0억원 (5명)
  인프라: 0.8억원
  총계: 4.0억원/년
```

### **기술 목표 (6개월 후)**
```yaml
AI 품질:
  - Faithfulness: >0.85
  - Answer Relevancy: >0.90
  - Response Time: <3초

시스템 안정성:
  - Availability: >99%
  - 동시 접속: 50-100명
```

### **비즈니스 효과**
```yaml
정량:
  - MTTR 단축: 30%
  - 보고서 작성 시간: 70% 절감
  - 데이터 접근 시간: 90% 단축

정성:
  - 지식 자산화 (인력 리스크 감소)
  - 의사결정 속도 향상
  - 데이터 기반 운영 문화
```

---

## **🎯 SDI 중간보고 피드백 대응**

### **1. 평가 프레임워크** ✅
- **RAGAS 기반** 자동 평가 (17개 메트릭)
- **평가 데이터셋** 300개 구축
- **사람 평가 도구** (Side-by-side 비교)
- **주간 평가 리포트** 자동화

### **2. Agent Hell 방지** ✅
- **Hierarchical Architecture** (Master-Sub Agent)
- **LangGraph 표준화** (재사용 가능 템플릿)
- **MCP 프로토콜** (Agent 간 통신)
- **Galileo AI** 모니터링

### **3. 유지보수 효율화** ✅
- **시나리오 자동 추가** (Admin Console)
- **표준 Agent 템플릿** (코드 재사용 80%)
- **평가 자동화** (품질 관리)

---

## **🤝 SDI-엠아이큐브 협업 전략**

### **단기 (6개월)**
```yaml
SDI:
  - 데이터/문서 제공
  - 도메인 전문가 지원
  - 파일럿 사용자 50명

엠아이큐브:
  - MKS Platform 개발
  - 데이터 연동
  - 기술 지원
```

### **중기 (1-2년)**
- 성공 사례 레퍼런스화
- 공동 백서 발간
- 2차전지 특화 모델 개발

### **장기 (3년+)**
- 첨단 제조 AI 테스트베드
- 타 산업 확대 (반도체, 디스플레이)
- 글로벌 시장 진출

---

## **📌 완료 보고 핵심 메시지 (10-15분)**

### **1. PoC 성과** (3분)
- 주요 달성 지표
- 시연 (2분)
- 효과 측정

### **2. 피드백 대응** (3분)
- 평가 프레임워크
- Agent 관리
- 유지보수 전략

### **3. 향후 제안** (4분)
- **단기**: 운영 서비스 전환 (6개월, 7억원)
- **중기**: 레퍼런스화 (1-2년)
- **장기**: 차세대 제조 AI (3년+)

### **4. 협업 전략** (3분)
- 역할 분담
- 기대 효과
- Next Steps

---

## **✅ Next Steps**

### **즉시 착수 (1주 내)**
1. ✅ S&S 사업부와 협업 전략 논의
2. ✅ 완료 보고 PPT 작성
3. ✅ 평가 프레임워크 설계 착수

### **1개월 내**
1. ✅ 인력 확보 (12-15명)
2. ✅ GPU 서버 발주
3. ✅ 평가 데이터셋 구축 시작

### **3개월 내**
1. ✅ 지식 3분류 파이프라인 완성
2. ✅ Hierarchical Agent 구현
3. ✅ 인프라 구축 완료

### **6개월 내**
1. ✅ 파일럿 운영 (50명)
2. ✅ 전사 확대 준비
3. ✅ 레퍼런스 사례 정리

---

## **📚 관련 문서**

- **상세 전략**: [04-service-operation-strategy.md](./04-service-operation-strategy.md)
- **고객 가치**: [03-served-value.md](./03-served-value.md)
- **회의 결과**: [01-meeting-result.md](./01-meeting-result.md)
- **중기 전략**: [../step2-knowledge-service/01-strategy-overview.md](../step2-knowledge-service/01-strategy-overview.md)
- **차세대 전략**: [../step4-next-gen-ontology-ai/01-strategy-overview.md](../step4-next-gen-ontology-ai/01-strategy-overview.md)

---

## **🎯 핵심 차별화 포인트**

```
✅ 지식 3분류 체계 (비정형/반정형/정형)
✅ Hierarchical Agent Architecture
✅ 평가 기반 품질 관리 (RAGAS)
✅ 모바일 우선 UX (PWA)
✅ SI + 솔루션 Hybrid 모델
✅ 온프레미스 완전 지원
```

**→ 이 전략은 "실행 가능하고, 확장 가능하며, 검증 가능한" 구체적 계획입니다.**
