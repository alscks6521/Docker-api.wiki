# Docker Compose를 활용한 Spring Boot, MySQL, Redis 통합 배포 가이드

## 개요

이 문서는 Docker Compose를 사용하여 Spring Boot 애플리케이션과 MySQL, Redis를 함께 배포하는 방법을 단계별로 안내합니다. Docker Compose를 활용하면 여러 개의 도커 컨테이너를 정의하고 한 번에 관리할 수 있어 배포 과정이 간소화되고 개발 및 운영 환경을 일관되게 유지할 수 있습니다.

## 준비 사항

- Docker 버전 20.10.0 이상 설치
- Docker Compose 버전 1.29.0 이상 설치

## 시스템 구성

- Spring Boot 애플리케이션: 핵심 비즈니스 로직을 담당하고 API를 제공하는 메인 애플리케이션
- MySQL: 데이터 저장을 위한 데이터베이스 서버
- Redis: 캐싱 및 세션 관리 등을 위한 인메모리 데이터 저장소

## 배포 설정

`docker-compose.yml` 파일에는 다음과 같은 서비스 설정이 포함되어 있습니다:

### MySQL 서비스

- 컨테이너 이름: `mysql`
- 포트: `3307:3306`
- 환경 변수:
  - `MYSQL_ROOT_PASSWORD`: MySQL 루트 사용자 비밀번호 (변수로 설정)
  - `MYSQL_DATABASE`: 기본 생성할 데이터베이스 이름 (`user`)
- 볼륨: `mysql_data`를 사용하여 MySQL 데이터 지속성 보장

### Redis 서비스

- 컨테이너 이름: `redis`
- 포트: `6378:6379`
- 볼륨: `redis_data`를 사용하여 Redis 데이터 지속성 보장

### Spring Boot 애플리케이션 서비스

- 컨테이너 이름: `my-springboot-app`
- 포트: `8080:8080`
- 환경 변수:
  - `SPRING_DATASOURCE_URL`: MySQL 접속 정보
  - `SPRING_DATASOURCE_USERNAME`: MySQL 사용자 이름
  - `SPRING_DATASOURCE_PASSWORD`: MySQL 비밀번호 (변수로 설정)
  - `SPRING_REDIS_HOST`: Redis 호스트명
- 의존성: MySQL 서비스에 대한 의존성 설정

## 배포 과정

1. `docker-compose.yml` 파일이 위치한 디렉토리로 이동합니다.
2. 아래 명령어를 실행하여 서비스를 빌드하고 배포합니다:

   ```bash
   docker-compose up -d
   ```

3. 배포 상태 확인:

   ```bash
   docker-compose ps
   ```

## 유의 사항

### 환경 변수

- `MYSQL_ROOT_PASSWORD`: MySQL 루트 사용자의 실제 비밀번호로 안전하게 대체 필요
- `SPRING_DATASOURCE_PASSWORD`: Spring Boot 애플리케이션에서 사용할 MySQL 비밀번호로 실제 값으로 변경 필요

### 볼륨과 네트워크

- `mysql_data`, `redis_data`: MySQL과 Redis의 데이터 유지를 위한 볼륨
- `backend`: 서비스 간 통신을 위한 브리지 네트워크

### 이슈 해결

- 포트 충돌 발생 시 `docker-compose.yml`의 포트 매핑 변경
- Spring Boot 애플리케이션의 데이터베이스 연결 정보가 MySQL 서비스 이름과 일치해야 함

## 추가 참고 자료

- [Docker Compose 공식 문서](https://docs.docker.com/compose/)
- [Spring Boot 공식 문서](https://spring.io/projects/spring-boot) 
- [MySQL 공식 문서](https://dev.mysql.com/doc/)
- [Redis 공식 문서](https://redis.io/documentation)