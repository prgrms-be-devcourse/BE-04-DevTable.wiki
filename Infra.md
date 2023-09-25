## 서버 구조
<image src="https://github.com/prgrms-be-devcourse/BE-04-DevTable/assets/79970349/23bbc2c9-8476-46cf-ae5d-94c2a818a5f8" width="750" height="450">

## 정적인 코드가 서비스가 되어가는 과정
**사용 기술**: GitHub, GitHub Action, S3, EC2, CodeDeploy, RDS
1. GitHub release 브랜치 병합 전 GitHub Actions에 의한 테스트 스크립트 실행
2. GitHub release 브랜치 병합 후 GitHub Actions에 의한 배포 스크립트 실행
3. S3에 Jar zip 파일 전송
4. S3에서 CodeDeploy로 Jar 파일 전송
5. CodeDeploy에서 EC2 인스턴스 내로 배포

## 모니터링
**사용 기술**: Spring Actuator, Prometheus, Grafana
### 로그가 화면으로 보여지기까지
- 모니터링 프로그램은 시중에 여러가지가 있습니다. DB의 종류가 여러 개이고, 사용자 입장에서는 JDBC만 알면 되고, 해당 구현체는 업체에서 각자 구현을 해두면 사용 할 수 있는 것처럼, 모니터링은 마이크로미터라는 인터페이스를 통해 원하는 구성체를 편하게 사용 할 수 있게 됩니다.
- Actuator가 만들어내는 api를 prometheus에 수집 시간(interval)마다 해당 api의 데이터들을 수집을 합니다. 대표적으로 HttpRequest, jvm, os 등을 호출합니다.
- Prometheus는 api에 대한 수집 데이터들을 더욱 더 보기 쉽게 제공해주는 쿼리를 제공을 해줍니다.
- Grafana는 이러한 데이터들을 더욱 더 보기 쉽게 시각화를 해줍니다. 그래프 형식으로 시각화가 되어 모니터링을 더욱 하기 쉽게 해줍니다.
- 결국 모니터링은 잘못된 상황에 대한 대비이기에 비정상적인 데이터가 있다면 slack으로 알림을 보내도록 해두었습니다. 이러한 알림을 Grafana에서 굉장히 쉽게 해줍니다.

### 모니터링 요소
- 시스템적인 모니터링 요소
  - JVM(힙 영역), OS(cpu 사용량), HikariCP, Thread Connection
- 애플리케이션 모니터링 요소
  - 예약 등록, 예약 취소, 웨이팅 등록, 웨이팅 취소, 상점에 대한 페이징 조회 시간
  - 알림 횟수

## EC2 인스턴스 내부
- Redis
   - Session 정보 저장 및 메시지 알림 모듈의 메시지 큐로 이용
- 점주 WAS
   - 점주 서비스 제공
- 고객 WAS
   - 고객 서비스 제공
- 알람 WAS
   - 알람 서비스 제공
- 모니터링
   - 모니터링 서버는 따로 구성하는 것이 좋으나, free로 메모리 사용량을 확인해봤을 때 swap 메모리 사용 시 메모리의 사용량이 과도하지 않은 것 같다고 판단하여 하나의 서버에 구성
