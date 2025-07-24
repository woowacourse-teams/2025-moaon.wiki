### 🔗 [Amazon S3(Simple Storage Service)](https://ap-northeast-2.console.aws.amazon.com/s3/buckets/techcourse-project-2025?region=ap-northeast-2&bucketType=general&prefix=moaon/&showversions=false)

주요 역할:

- 정적 파일 호스팅: React 빌드 결과물(HTML, CSS, JavaScript)을 저장
- 웹사이트 호스팅: `techcourse-project-2025/moaon/fe-build` 경로에 빌드 결과물 저장
- 정적 웹 사이트 엔드포인트 제공: 직접적인 웹 접근 가능

왜 필요한가:

- 비용 효율성: EC2 서버 운영 대비 월등히 저렴한 정적 호스팅 비용
- 고가용성: 99.999999999%(11 9's) 내구성으로 데이터 손실 위험 최소화
- 확장성: 트래픽 증가에 따른 자동 스케일링으로 성능 저하 방지
- 간편한 관리: 서버 관리, 패치, 보안 업데이트 등의 운영 부담 제거