# commerce-contract

commerce-fe(Next.js)와 commerce-be(Spring Boot, Kotlin)가 함께 쓰는 API 계약이다. 두 저장소 모두 이 저장소를 `contract/` submodule로 둔다.

| 파일               | 내용                                                                                                          |
|--------------------|---------------------------------------------------------------------------------------------------------------|
| `openapi.yaml`     | 유일한 계약(source of truth). 프론트엔드 타입과 백엔드 인터페이스, DTO, 제약 상수를 모두 이 파일에서 생성한다 |
| `BACKEND_GUIDE.md` | 계약만으로 정할 수 없는 백엔드 규칙. 트랜잭션, 잠금, 멱등, 토스 결제, 소셜 로그인                             |

두 파일에 나오는 `spec/`, `scripts/`, `mock-server/`, `e2e/`, `docs/`, `src/` 경로와 `npm` 명령은 commerce-fe 저장소 기준이다.

## 계약을 바꾸는 순서

1. fe나 be의 `contract/` 안에서 고치고, 그 안에서 커밋하고 push한다.
2. 같은 저장소의 바깥에서 바뀐 submodule 포인터(`contract`)를 커밋한다. fe는 `npm run lint:api`와 `npm run gen:api`를, be는
   `./gradlew openApiGenerate`를 먼저 돌린다.
3. 다른 저장소에서 `git submodule update --remote contract`로 새 계약을 받고, 포인터를 커밋한다.

fe와 be의 포인터가 같은 커밋을 가리킬 때 두 쪽이 같은 계약을 구현한다.
