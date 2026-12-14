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

| 섹션 | 주제 | 핵심 키워드 및 배운 점 | 관련 커밋 / PR |
| :--- | :--- | :--- | :--- |
| **Section 1~3** | 테스트가 필요한 이유 & 단위 테스트 | 수동 테스트의 한계, `@DisplayName` 작성법, 경계값 테스트, BDD 스타일(`given/when/then`) | `#커밋해시` |
| **Section 4** | TDD (테스트 주도 개발) | Red-Green-Refactor 사이클, 선(先) 테스트 작성이 설계에 미치는 영향 | `#커밋해시` |
| **Section 5** | 테스트는 [ ]다 | 문서로서의 테스트, `@DisplayName`을 섬세하게 작성하는 기준 | `#커밋해시` |
| **Section 6** | Spring & JPA 기반 테스트 | 레이어드 아키텍처별 테스트 전략 (`@DataJpaTest`, `@SpringBootTest`, `@WebMvcTest`) | `#커밋해시` |
| **Section 7** | Mock을 마주하는 자세 | Test Double(Dummy, Fake, Stub, Spy, Mock)의 차이, `@MockBean` vs `@MockitoBean`, Stubbing 주의점 | `#커밋해시` |
| **Section 8** | 더 나은 테스트를 작성하기 위한 구체적 팁 | 한 문단에 한 주제, 완벽하게 제어하기(시간/환경 분리), 테스트 간 독립성 보장(`@AfterEach` vs `@Transactional`), `@DynamicTest`, `@ParameterizedTest` | `#커밋해시` |
| **Section 9~10** | 학습 테스트 (Learning Test) | Spring REST Docs | `#커밋해시` |

---

## 💡 인상 깊었던 개념 & 나만의 인사이트


---

## 🔧 Troubleshooting 



