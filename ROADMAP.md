# 이커머스 백엔드 포트폴리오 로드맵

## Phase 0: 프로젝트 초기 설정
> 개발을 시작하기 위한 기반 작업

**Dependencies 추가**
- [ ] Spring Data JPA
- [ ] MySQL Driver
- [ ] H2 Database (테스트용)
- [ ] Lombok
- [ ] Validation (Bean Validation)
- [ ] SpringDoc OpenAPI (Swagger)

**패키지 구조 생성**
```
src/main/java/com/kkmdev/ecommerce
├── domain/           # Entity 클래스
├── repository/       # JPA Repository
├── service/          # 비즈니스 로직
├── controller/       # REST Controller
├── dto/              # Request/Response DTO
│   ├── request/
│   └── response/
├── config/           # 설정 클래스
├── exception/        # 커스텀 예외 및 핸들러
└── common/           # 공통 유틸, 상수
```

**설정 파일**
- [ ] application.yml (공통 설정)
- [ ] application-local.yml (로컬 DB 설정)
- [ ] application-test.yml (H2 테스트용)

**기본 설정**
- [ ] DB 연결 설정 (MySQL)
- [ ] JPA 설정 (ddl-auto, dialect)
- [ ] Swagger 설정

---

## Phase 1: MVP (Minimum Viable Product)
> 기본기를 보여주는 단계

**핵심 기능**
- [ ] 회원가입/로그인 (JWT 인증)
- [ ] 상품 CRUD
- [ ] 주문 생성/조회
- [ ] 장바구니

**기술 스택**
- Spring Boot + JPA
- MySQL/PostgreSQL
- REST API

**포인트**: 깔끔한 코드 구조, API 문서화(Swagger), 기본적인 예외 처리

---

## Phase 2: 안정성 강화
> 실무에서 중요하게 보는 부분

**추가 기능**
- [ ] 입력값 검증 (Bean Validation)
- [ ] 전역 예외 처리
- [ ] 로깅 체계화
- [ ] 단위 테스트 / 통합 테스트
- [ ] API 버저닝

**기술 추가**
- JUnit5 + Mockito
- Logback
- Docker로 로컬 환경 구성

---

## Phase 3: 성능 최적화
> 차별화 포인트

**개선 사항**
- [ ] 쿼리 최적화 (N+1 문제 해결, 인덱스)
- [ ] 캐싱 도입 (Redis)
- [ ] 페이지네이션 (Cursor 기반)
- [ ] 비동기 처리 (이메일 발송 등)

**기술 추가**
- Redis
- Spring Async / @Scheduled

---

## Phase 4: 확장성 고려
> 시니어가 주목하는 설계 능력

**아키텍처 개선**
- [ ] 도메인 주도 설계(DDD) 적용
- [ ] 멀티 모듈 구조
- [ ] 이벤트 기반 처리 (주문 → 재고 차감 → 알림)
- [ ] 결제 연동 (PG사 또는 Mock)

**기술 추가**
- Spring Events / Kafka (선택)
- 헥사고날 아키텍처

---

## Phase 5: 운영 환경 준비
> DevOps 역량까지 보여주기

**인프라**
- [ ] CI/CD 파이프라인 (GitHub Actions)
- [ ] Docker Compose → Kubernetes (선택)
- [ ] 모니터링 (Prometheus + Grafana)
- [ ] 중앙 집중식 로깅

**추가 고려**
- [ ] 무중단 배포
- [ ] 부하 테스트 (k6, nGrinder)

---

## 추천 진행 순서

| 순서 | 목표 | 예상 결과물 |
|------|------|------------|
| 0 | Phase 0 완성 | 빌드 가능한 프로젝트 골격 |
| 1 | Phase 1 완성 | 동작하는 API 서버 |
| 2 | Phase 2 완성 | 테스트 커버리지 70%+ |
| 3 | Phase 3 일부 | Redis 캐싱, 쿼리 개선 |
| 4 | Phase 4 일부 | 이벤트 기반 주문 처리 |
| 5 | Phase 5 일부 | Docker + CI/CD |

---

## 진행 가이드

1. **Phase 1~2가 가장 중요** - 기본기가 탄탄해야 함
2. **각 Phase마다 README와 기술 결정 문서 작성** - 왜 이 기술을 선택했는지 설명
3. **Git 커밋 히스토리 관리** - 작업 단위별로 깔끔하게
4. **Phase 3~5는 선택적** - 전부 할 필요 없이, 관심 있는 부분을 깊게
