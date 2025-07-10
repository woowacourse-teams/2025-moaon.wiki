긍정적으로 생각하기 ⇒ 벌써 Trouble Shooting 할 게 생겼다!

프로젝트 기본 세팅

https://github.com/yesjuhee/2025-moaon/tree/feat/1/project-setting

Docker 실행하기

```bash
docker compose -p moaon up -d
```

/docker/docker-compose.yml

```docker
version: "3.9"
services:
  db:
    image: mysql:8.0.28
    platform: linux/x86_64
    restart: always
    ports:
      - "13306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: moaon
      MYSQL_USER: user
      MYSQL_PASSWORD: password
      TZ: Asia/Seoul
    volumes:
      - ./db/mysql/data:/var/lib/mysql
      - ./db/mysql/config:/etc/mysql/conf.d
      - ./db/mysql/init:/docker-entrypoint-initdb.d
```

application.yml

```yaml
spring:
  application:
    name: backend

  profiles:
    include: secret

  jpa:
    database: mysql
    show-sql: true
    properties:
      hibernate:
        format_sql: true
    hibernate:
      ddl-auto: create

  logging:
    level:
      org.hibernate.SQL: DEBUG
      org.hibernate.orm.jdbc.bind: trace
```

application-secret.yml

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:13306/moaon?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Seoul
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: root
```

# 해결책

- ❌ : `docker-compose -p moaon up -d`
- ⭕️ :  `docker compose -p moaon up -d`

왜???

https://docs.docker.com/compose/releases/migrate/#command-line-flags-and-subcommands