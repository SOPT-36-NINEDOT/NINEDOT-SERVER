# <img width=26.5px src="https://github.com/user-attachments/assets/69a338b2-53ef-491f-99d8-6ee39c33bca5" /> 36TH APPJAM WEB - NiNE DOT.

SOPT 36기 앱잼 프로젝트 **NineDot**의 백엔드입니다. 핵심 목표를 만다라트로 나누고 사용자가 선택한 세부 목표에 맞춰 Gemini로 실천할 일을 추천합니다. Google 로그인, 회원 온보딩, 목표·할 일 관리와 진행 이력 API를 제공합니다.

[서비스 열기](https://ninedot-client.vercel.app/) · [백엔드 개발 안내](#백엔드-개발)

> 그토록 원하던 목표에 다가가게 할 방법, NiNE DOT.
><br>
<br>

<img width="1920" height="1080" alt="표지" src="https://github.com/user-attachments/assets/233785c5-ba40-4a55-98f9-ddbdf2179509" />

<br><br>

## 🗝️ Key Features
### 1️⃣ 유저가 설정한 세부 목표에 맞추어 유저 맞춤 할 일 8개를 AI로 추천해줍니다.
<img width="1920" height="1080" alt="하위 목표 만다라트 추천 기능" src="https://github.com/user-attachments/assets/4f00ab92-f9ac-4e9d-a62f-605106671da6" />
<br>

### 2️⃣ 유저의 만다라트를 한눈에 볼 수 있어요.
<img width="1920" height="1080" alt="만다라트" src="https://github.com/user-attachments/assets/3b8420d4-6a07-4ae4-8941-9c061c44513c" />
<br>

### 3️⃣ 유저 최종 목표를 달성할 수 있도록 유저 맞춤 할 일 추천을 제공해요
<img width="1920" height="1080" alt="개인할일추천" src="https://github.com/user-attachments/assets/037ede5f-ecd3-4ee0-9fd7-971ebc07751b" />
<br>

### 4️⃣ 그동안 유저가 실천한 할 일들을 트래킹할 수 있어요.
<img width="1920" height="1080" alt="스트릭 트래커" src="https://github.com/user-attachments/assets/ccaf930b-6d4c-4438-8e6c-69e273b4ca15" />
<br>

<br><br>

## 💻 Tech Stack
- Java 17, Spring Boot 3.3.6, Spring Data JPA
- AWS (EC2,CodeDeploy, RDS for MySQL)
- Docker Container
- Let's Encrypt for HTTPS
- Nginx for Web Server(Reverse-Proxy)

<br><br>

## 🏘 Architecture
![나인도트  서버 아키텍처 (1)](https://github.com/user-attachments/assets/458fce2b-3eaa-433a-84d8-6d3265d62b01)

<br><br>

## 백엔드 개발

### 모듈 구조

| 모듈 | 역할 |
| --- | --- |
| [`ninedot-api`](ninedot-api) | REST 컨트롤러, 인증 설정과 Spring Boot 진입점 |
| [`ninedot-application`](ninedot-application) | 목표·추천·온보딩 등 서비스의 유스케이스 |
| [`ninedot-domain`](ninedot-domain) | 도메인 모델과 값 타입 |
| [`ninedot-infrastructure`](ninedot-infrastructure) | 영속성 구현과 외부 서비스 연동 |
| [`ninedot-global`](ninedot-global) | 여러 모듈에서 쓰는 공통 코드 |

### 로컬 설정

Java 17과 MySQL을 준비합니다. `local` 프로필은 Flyway로 기존 스키마를 마이그레이션하고 Hibernate로 검증합니다. 마이그레이션에는 기존 테이블을 수정하는 구문이 있으므로 팀 개발 스키마가 초기화된 DB를 사용합니다.

[로컬 설정 파일](ninedot-api/src/main/resources/application-local.yml)을 참고해 DB 연결 정보(`LOCAL_SPRING_DATASOURCE_URL`, `LOCAL_SPRING_DATASOURCE_USERNAME`, `LOCAL_SPRING_DATASOURCE_PASSWORD`), 인증 설정(`JWT_SECRET_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`), `GEMINI_API_KEY`를 로컬 환경에 지정합니다.

```sh
bash gradlew :ninedot-api:bootRun --args='--spring.profiles.active=local'
```

실행 후 [Swagger UI](http://localhost:8080/swagger-ui/index.html)와 [서버 상태](http://localhost:8080/actuator/health)를 확인할 수 있습니다.

## 😎 Server Developers
| <img width="640" height="1066" alt="소연  나인도트 명함" src="https://github.com/user-attachments/assets/1bf4a5d0-d16f-4ccd-b900-20753b99736b" /> | <img width="640" height="1066" alt="승준" src="https://github.com/user-attachments/assets/fb6af75b-127e-4744-85c0-a655035bf3b4" /> | <img width="640" height="1066" alt="찬민" src="https://github.com/user-attachments/assets/4c8ff6db-6d8d-48ff-9f9f-fc3cff120af8" />
| :---: | :---: | :---: |
| [김소연](https://github.com/kaswhy) | [배승준](https://github.com/lezgititt) | [전찬민](https://github.com/chanmin01) |

<br><br>

## 🔥 나인도트 무서버들의 자세한 컨벤션은?
[<img width="1920" height="1080" alt="서버 단체샷" src="https://github.com/user-attachments/assets/de6a573f-a474-4a7e-82ab-8f8338e82fe0" />](https://fantastic-kumquat-2d3.notion.site/NiNEDOT-SERVER-CONVENTION-234f2c0149da809f98a9caf6c0819ee3?source=copy_link)


