# Back-End
![image](https://github.com/prgrms-be-devcourse/BE-04-DevTable/assets/79970349/3247fbf8-3de5-4b8d-ae93-29e29646ffd1)

### 🚀 JAVA 17, Spring boot 3.1.1, Spring Security, MySQL
- Java 8의 Optional, Stream 을 이용해 분기문 없이 코드 작성
- Java 13의 text block을 이용해 쿼리 가독성 향상
- java 16의 record를 이용해 dto의 불변성 보장
- Spring 6에 추가된 ProblemDetails를 활용해 글로벌 예외 응답
- Spring Security, Spring Session을 이용해 안전하고 Stateful한 로그인 구현

### 🚀 Spring data JPA, QueryDSL
- JPQL, Native 쿼리의 한계로 QueryDSL을 이용해 동적쿼리 작성


### 🚀 Gradle, Spring Rest Docs
- 빌드 툴로 gradle을 이용해 읽기 쉬운 build task작성(rest docs 관련 task 추가)
- gradle의 멀티모듈 기능을 이용해 공통, 점주, 손님, 알림 모듈로 분리

### 🚀 Redis
- Pub/Sub 기능을 이용해 알림 모듈 <-> 손님 모듈, 점주 모듈의 메시지 큐로 사용하여 실시간 알림처리
- Session 저장소로 이용하여 서버 확장시 및 빠른 세션 정보 조회를 가능하게 하여 성능과 확장성을 향상
- 예약 선점, 웨이팅 큐 기능 구현시 Redis 자료구조를 사용하여 빠른 데이터 처리와 높은 동시성을 지원

# Infra
![image](https://github.com/prgrms-be-devcourse/BE-04-DevTable/assets/79970349/538ac55e-818e-4ab4-b9cc-6623097953cf)

### 🚀 Git, GitHub Actions
- git을 이용해 프로젝트 버전관리
- GitHub Actions을 이용해 PR 시 테스트 스크립트 실행 자동화
- GitHub Actions을 이용해 배포 파이프라인 구축

### 🚀 Grafana, Prometheus
- Spring Actuator와 Prometheus를 이용한 데이터 수집 
- Grafana와 Grafana Alert을 이용한 데이터 시각화와 알림

### 🚀 S3, CodeDeploy, RDS, EC2, Nginx
- RDS를 이용해 데이터베이스를 안정적으로 운영하며, EC2 인스턴스에서 애플리케이션 서버를 호스팅
- S3를 이용해 jar 파일 CodeDeploy에 전달 및 CodeDeploy를 통한 배포 



