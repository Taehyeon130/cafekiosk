# 🧪 Practical Testing: 실용적인 테스트 가이드 실습

인프런 [Practical Testing: 실용적인 테스트 가이드](https://www.inflearn.com/course/practical-testing-%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C) 강의를 수강하며, **유지보수하기 좋은 테스트 코드 작성법과 테스트 가능한 설계**를 학습하고 실습한 저장소입니다.

## 🛠 Tech Stack
- **Language & Framework**: Java 17, Spring Boot 4.2.0, Spring Data JPA
- **Database**: H2 Database
- **Testing**: JUnit 5, AssertJ, Mockito, Spring REST Docs

---

## 🎯 학습 목표
- 단순 기능 검증을 넘어 **문서로서의 역할을 하는 테스트 코드** 작성
- 단위 테스트(Unit Test)와 통합 테스트(Integration Test)의 명확한 역할 분리
- 계층별(Persistence, Business, Presentation) 테스트 전략 및 Mocking 기준 확립
- 외부 시스템 연동 및 테스트하기 어려운 영역(시간, 랜덤 값 등)을 분리하는 객체지향 설계 연습

---

## 📚 섹션별 핵심 학습 내용 & 커밋 기록

| 섹션 | 주제 | 핵심 키워드 및 배운 점 | 관련 커밋 |
| :--- | :--- | :--- | :--- |
| **Section 1~3** | 테스트가 필요한 이유 & 단위 테스트 | 수동 테스트의 한계, `@DisplayName` 작성법, 경계값 테스트, BDD 스타일(`given/when/then`) | [#930a1c3](https://github.com/Taehyeon130/cafekiosk/commit/930a1c3f00867992b758ed69ce6899bf786466bb)<br>[#829afbf](https://github.com/Taehyeon130/cafekiosk/commit/829afbfe167124ae5e80f5d2ac1a5a3c03fb6ebf)<br>[#9c1e735](https://github.com/Taehyeon130/cafekiosk/commit/9c1e73597fd28289e2145e22e45bbd02082549cf)<br>[#4e81d08](https://github.com/Taehyeon130/cafekiosk/commit/4e81d08d031e4cdd26a1baccbdef4556c9e1cfae)|
| **Section 4** | TDD (테스트 주도 개발) | Red-Green-Refactor 사이클, 선(先) 테스트 작성이 설계에 미치는 영향 |[#088ea99](https://github.com/Taehyeon130/cafekiosk/commit/088ea99903d1462b2fd57fc6d2c3e65016ac7f21)<br>[#8909536](https://github.com/Taehyeon130/cafekiosk/commit/89095360361e1be744120e2bb5f1bb8cdfad70ab) |
| **Section 5** | 테스트는 [ ]다 | 문서로서의 테스트, `@DisplayName`을 섬세하게 작성하는 기준 | [#2e9d3a5](https://github.com/Taehyeon130/cafekiosk/commit/2e9d3a5ca372116c4d31d5b2c15e4524c19794de)<br>[#81d77de](https://github.com/Taehyeon130/cafekiosk/commit/81d77de7147b946a6bf5c1bd8f23b5eab434424c) |
| **Section 6** | Spring & JPA 기반 테스트 | 레이어드 아키텍처별 테스트 전략 (`@DataJpaTest`, `@SpringBootTest`, `@WebMvcTest`) | [#44e943e](https://github.com/Taehyeon130/cafekiosk/commit/44e943e07bb066961aa43d8406683df96b90d089)<br>[#8b127f2](https://github.com/Taehyeon130/cafekiosk/commit/8b127f26d3c696895cef872e216053f5de07a704)<br>[#3322a4e4](https://github.com/Taehyeon130/cafekiosk/commit/3322a4e47f2eee1d61deab24cf86009e07635ac8) |
| **Section 7** | Mock을 마주하는 자세 | Test Double(Dummy, Fake, Stub, Spy, Mock)의 차이, `@MockBean` vs `@MockitoBean`, Stubbing 주의점 | `` |
| **Section 8** | 더 나은 테스트를 작성하기 위한 구체적 팁 | 한 문단에 한 주제, 완벽하게 제어하기(시간/환경 분리), 테스트 간 독립성 보장(`@AfterEach` vs `@Transactional`), `@DynamicTest`, `@ParameterizedTest` | `` |
| **Section 9~10** | 학습 테스트 (Learning Test) | Spring REST Docs | `` |

---

## 💡 나만의 인사이트
- **`@Transactional`을 테스트에 쓸 때의 주의점**
  - 편리하지만 실제 프로덕션 코드의 트랜잭션 경계를 놓칠 수 있고, JPA 지연 로딩이나 더티 체킹 동작을 오해할 여지가 있음. 
  - 데이터 클렌징은 `deleteAllInBatch()` 로 명확히 제어하는 것이 안전함.
  

- **테스트하기 어려운 코드를 상위 계층으로 분리하기**
  - `LocalDateTime.now()` 같은 제어 불가능한 값은 파라미터로 외부에서 주입받도록 설계를 변경하면, 순수 단위 테스트로 빠르게 검증할 수 있음.

---

## 🔧 Troubleshooting 



