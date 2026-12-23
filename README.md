### 이상현 · Sanghyeon Lee

**AI Engineer · Backend Developer**

LLM을 백엔드 시스템에 안전하게 통합하고, 정량 평가 파이프라인과 가드레일로 응답 신뢰성을 검증합니다.  
정보의 변동성과 오류 비용에 따라 검색·도구 호출·원문 안내의 시스템 경계를 설계하며, 데이터 정합성과 권한 검증을 중시합니다.

---

#### Selected Repositories

- **[billilge/stream-ai](https://github.com/billilge/stream-ai)** — 대학 통합 플랫폼 AI 챗봇 서버 `Python` `FastAPI` `RAG` `Function Calling`
  - 정적 안내(BM25 RAG)·실시간 재고 및 개인 조회(내부 API 도구 호출)·학사 공식 일정(원문 안내) 파이프라인 분리
  - 78문항 골든셋 및 `LLM-as-a-Judge` 기반 정량 평가 체계 구축, 프롬프트 인젝션·타인 조회 차단 가드레일 및 인덱스 주기 동기화

- **[billilge/stream-server](https://github.com/billilge/stream-server)** — 통합 플랫폼 백엔드 스트리밍 중계 `Java` `Spring Boot` `SSE`
  - 내부 토큰 검증·JWT 전달 기반 SSE 스트리밍 중계 API, AI 서버용 읽기 전용 내부 API, `conversationId` 단위 세션 격리

- **[WINK-009/backend](https://github.com/WINK-009/backend)** — 지역 기반 공동구매 플랫폼 백엔드 `Java 21` `Spring Boot` `WebSocket(STOMP)` `JPA` `MySQL`
  - 페이머니 결제 `confirm` 멱등성(Idempotency) 처리 및 정합성 검증 단위 테스트, STOMP `CONNECT` JWT 인증 및 Cursor 기반 메시지 페이징

---

#### Skills

- **AI / LLM** — Python, FastAPI, RAG (BM25 · Vector DB), Function Calling, LLM-as-a-Judge Evaluation, Prompt Guardrails
- **Backend** — Java 21, Spring Boot, Spring Security (JWT · OAuth2), Spring Data JPA, WebSocket (STOMP), SSE, JUnit 5
- **Data & Infra** — MySQL, Docker, AWS (EC2 · RDS · S3), Nginx

---

#### Contact

- Email: [pjrlks2002@gmail.com](mailto:pjrlks2002@gmail.com)
