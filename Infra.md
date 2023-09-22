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
**사용 기술**: Grafana, Prometheus
### 로그가 화면으로 보여지기까지
### 모니터링 요소


## EC2 인스턴스 내부
- Nginx
   - //WAS를 프록시해서 서버를 숨기거나 무중단으로 배포 가능
- Redis
   - Session 정보 저장 및 메시지 알림 모듈의 메시지 큐로 이용
- 점주 WAS
   - 점주 서비스 제공
- 고객 WAS
   - 고객 서비스 제공
- 알람 WAS
   - 알람 서비스 제공
