### 🔗 [AWS Lambda](https://ap-northeast-2.console.aws.amazon.com/lambda/home?region=ap-northeast-2#/functions/moaon-cloudfront-invalidation-after-deploy?subtab=permissions&tab=code)

**주요 역할:** 

1. 서버 관리 없이 코드를 실행할 수 있는 컴퓨팅 서비스이다. 개발자는 인프라 걱정 없이 비즈니스 로직에만 집중할 수 있다.

2. 다양한 AWS 서비스의 이벤트에 반응하여 자동 실행되어 이벤트 기반 처리가 가능하다.
  - S3: 파일 업로드/삭제 시 자동 실행
  - API Gateway: HTTP 요청 처리
  - CloudWatch: 스케줄 기반 실행 (cron 작업)
  - CodePipeline: CI/CD 파이프라인 단계로 실행
  - DynamoDB: 데이터 변경 시 실행

3. 복잡한 애플리케이션을 작은 단위로 분리하여 각각 독립적으로 관리할 수 있다.
  - 단일 책임: 각 함수가 하나의 명확한 역할 수행
  - 독립 배포: 다른 서비스에 영향 없이 개별 업데이트 가능
  - 기술 스택 자유도: 함수마다 다른 언어/라이브러리 사용 가능