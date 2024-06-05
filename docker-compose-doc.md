
# Docker Compose를 사용한 Spring Boot, MySQL, Redis 배포

## 개요
이 문서는 Docker Compose를 사용하여 Spring Boot 애플리케이션, MySQL, Redis를 함께 배포하는 방법을 설명합니다. 이를 통해 애플리케이션의 배포 과정을 간소화하고 개발 및 운영 환경을 일관성 있게 관리할 수 있습니다.

## 필수 구성 요소
- Docker 버전 20.10.0 이상
- Docker Compose 버전 1.29.0 이상

## 아키텍처
- Spring Boot 애플리케이션: 메인 애플리케이션으로, 비즈니스 로직을 처리하고 API를 제공합니다.
- MySQL: 데이터베이스 서버로 사용되며, 애플리케이션의 데이터를 저장합니다.
- Redis: 인메모리 데이터 저장소로 사용되며, 캐싱 및 세션 관리 등의 용도로 활용됩니다.

## 설정
`docker-compose.yml` 파일에는 다음과 같은 주요 설정이 포함되어 있습니다:

- MySQL 서비스:
  - 컨테이너 이름: `mysql`
  - 포트: `3307:3306`
  - 환경 변수:
    - `MYSQL_ROOT_PASSWORD`: MySQL 루트 사용자의 비밀번호 (변수로 설정)
    - `MYSQL_DATABASE`: 기본 생성할 데이터베이스 이름 (`user`)
  - 볼륨: `mysql_data`를 사용하여 MySQL 데이터 지속성 보장

- Redis 서비스:
  - 컨테이너 이름: `redis`
  - 포트: `6378:6379`
  - 볼륨: `redis_data`를 사용하여 Redis 데이터 지속성 보장

- Spring Boot 애플리케이션 서비스:
  - 컨테이너 이름: `my-springboot-app`
  - 포트: `8080:8080`
  - 환경 변수:
    - `SPRING_DATASOURCE_URL`: MySQL 접속 정보
    - `SPRING_DATASOURCE_USERNAME`: MySQL 사용자 이름
    - `SPRING_DATASOURCE_PASSWORD`: MySQL 비밀번호 (변수로 설정)
    - `SPRING_REDIS_HOST`: Redis 호스트명
  - 의존성: MySQL 서비스에 대한 의존성 설정

## 배포 과정
1. `docker-compose.yml` 파일이 있는 디렉토리로 이동합니다.
2. 다음 명령어를 실행하여 서비스를 빌드하고 배포합니다:
   ```
   docker-compose up -d
   ```
   - `-d` 옵션은 백그라운드에서 실행되도록 합니다.
3. 배포가 완료되면 다음 명령어로 서비스의 상태를 확인할 수 있습니다:
   ```
   docker-compose ps
   ```

## 환경 변수
- `MYSQL_ROOT_PASSWORD`: MySQL 루트 사용자의 비밀번호를 설정합니다. 실제 비밀번호로 대체되어야 하며, 안전한 방법으로 관리해야 합니다.
- `SPRING_DATASOURCE_PASSWORD`: Spring Boot 애플리케이션에서 사용할 MySQL 비밀번호를 설정합니다. 역시 실제 비밀번호로 대체되어야 합니다.

## 볼륨과 네트워크
- `mysql_data`: MySQL 데이터를 저장하는 볼륨입니다. 컨테이너가 재시작되어도 데이터가 유지됩니다.
- `redis_data`: Redis 데이터를 저장하는 볼륨입니다. 마찬가지로 데이터 지속성을 보장합니다.
- `backend`: 서비스 간 통신을 위한 브리지 네트워크입니다. 서비스들은 이 네트워크를 통해 서로 통신할 수 있습니다.

## 트러블슈팅
- 포트 충돌: 호스트에서 이미 사용 중인 포트와 충돌이 발생할 수 있습니다. 이 경우 `docker-compose.yml` 파일에서 포트 매핑을 변경해야 합니다.
- 데이터베이스 연결 문제: Spring Boot 애플리케이션의 데이터베이스 연결 정보가 올바르게 설정되어 있는지 확인해야 합니다. 특히 `SPRING_DATASOURCE_URL`의 호스트명은 MySQL 서비스의 이름과 일치해야 합니다.

## 참고 자료
- Docker Compose 공식 문서: [https://docs.docker.com/compose/](https://docs.docker.com/compose/)
- Spring Boot 공식 문서: [https://spring.io/projects/spring-boot](https://spring.io/projects/spring-boot)
- MySQL 공식 문서: [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/)
- Redis 공식 문서: [https://redis.io/documentation](https://redis.io/documentation)
