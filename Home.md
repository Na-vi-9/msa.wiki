Welcome to the msa wiki!

## API Document
https://www.notion.so/teamsparta/API-4ba9bac386d04650a27fa38f1a0fc2c2

## 프로젝트 패키지 구조
```
msa
│
├── ai/ # ai application
│   └── src/main/java/com/sparta/msa/ai/ # AI 호출 메시지 생성 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── alert/ # alert application
│   └── src/main/java/com/sparta/msa/alert/ # Slack 메시지 송신 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── auth/ # auth application
│   └── src/main/java/com/sparta/msa/auth/ # 인증 및 인가 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── company/ # company application
│   └── src/main/java/com/sparta/msa/company/ # 업체(공급/수령) 관리 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── delivery/ # delivery application
│   └── src/main/java/com/sparta/msa/company/ # 배달, 배달 담당자 지정, 배달 기록 관리 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── gateway/ Spring Cloud Gateway 설정
│   └── src/main/java/com/sparta/msa/gateway/
│                                    └── Filter/ # GateWay Filter 정의
│
├── hub/ # hub application
│   └── src/main/java/com/sparta/msa/company/ # 허브, 허브 간 이동거리 관리 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── order/ # order application
│   └── src/main/java/com/sparta/msa/company/ # 주문 관리 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── product/ # product application
│   └── src/main/java/com/sparta/msa/company/ # 물품 관리 기능
│   │                                ├── application/ # application(서비스) 계층
│   │                                ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
│   │                                ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
│   └──                              └── presentation/ # 클라이언트 서버 상호 작용 계층
│
├── server/ # Spring Cloud Eureka 서버
│   └── src/main/java/com/sparta/msa/server/ # Eureka 서버 설정
│
└── user/ # user application
    ├── src/main/java/com/sparta/msa/user/ # 유저 관리 기능
    │                               ├── application/ # application(서비스) 계층
    │                               ├── domain/ # 비즈니스 규칙과 로직 캡슐화 계층
    │                               ├── infrastructure/ #DB, 메시지 브로커, 외부 시스템과의 통신 처리 계층
    └──                             └── presentation/ # 클라이언트 서버 상호 작용 계층
```

## Application Architecture

## 시작하기
### 필수 요구사항
- Java OpenJDK 17
- Gradle
- PostgreSQL
- Redis

1. git clone 
    ```
   git clone https://github.com/Na-vi-9/msa.git
   ```

2. docker postgresql db 설치
   ```
   docker run --name my_postgres -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=password -e POSTGRES_DB=msa -p 5432:5432 -d postgres
   - name, user, password, db, port는 수정해서 사용
   ```

3. Eureka Server 실행

4. Gateway 실행

5. Application 실행

6. Gateway로 요청
   ```
   http://localhost:{gatewayport}/endpoint
   ```
