<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="ATM API. 계층을 나누고 테스트를 쓰는 연습. Java · Spring Boot · JPA · H2" width="100%">
</picture>

# ATM API

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![H2](https://img.shields.io/badge/H2-09476B?style=flat-square)

은행 ATM을 흉내 내는 REST API 토이 프로젝트입니다. 계층을 나누고 테스트를 쓰는 연습을 하려고 2023년에 시작했습니다.

## 지금 되는 것

| 메서드 | 주소 | 하는 일 |
|---|---|---|
| `POST` | `/api/v1/members` | 회원 등록. 이미 있는 아이디면 오류를 돌려줍니다 |

입금, 출금, 이체는 **아직 없습니다.**

## 실행
Java 17이 필요합니다. DB는 메모리에서 도는 H2라서 따로 설치하지 않아도 되고, 끄면 내용이 사라집니다. 포트는 9000입니다.

```bash
./gradlew bootRun
```

```bash
curl -X POST http://localhost:9000/api/v1/members \
  -H "Content-Type: application/json" -H "X-USER-ID: kim" \
  -d '{"id":"kim","password":"연습용","name":"김"}'
```

테스트는 `./gradlew test`로 돌립니다.

## 구조
`controller` → `service` → `repository` → `entity` 순서로 부릅니다. 오류는 `common/GlobalExceptionHandler`가 한곳에서 응답으로 바꿉니다. 테스트는 컨트롤러, 서비스, 저장소마다 따로 있습니다.

## 알아 둘 점
연습용이라 **비밀번호를 그대로 저장합니다.** 실제 서비스라면 bcrypt 같은 느린 해시로 바꿔 저장해야 합니다.

## 라이선스
[MIT](LICENSE)
