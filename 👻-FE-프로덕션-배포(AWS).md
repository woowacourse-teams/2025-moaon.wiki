## AWS 서비스별 역할 및 필요성
- [[🛢️ AWS CodePipeline]]
- [[🔥 AWS CodeBuild]]
- [[📬 Amazon S3(Simple Storage Service)]]
- [[🎰 Amazon CloudFront]]
- [[🗺️ AWS Lambda]]

<img width="50%" alt="3" src="https://github.com/user-attachments/assets/066dc5dc-ba75-403b-846b-c7196d331db9" />

## CI/CD 파이프라인 상세 플로우

### 1. Source 단계(Github → CodePipeline)

Github 저장소의 특정 브랜치(`main or develop`)에 코드가 push되면 CodePipeline이 변경사항을 자동으로 감지한다.

소스 코드는 S3 아티팩트 버킷에 임시 저장되어 다음 단계로 전달된다.

### 2. Build 단계(CodeBuild 실행)

CodeBuild는 `buildspec.yml` 파일의 설정에 따라 다음 작업을 순차적으로 진행한다.

- 의존성 설치: `pnpm install` 로 의존성들을 설치한다.
- 빌드 실행: `pnpm build` 로 빌드 결과물을 생성한다.
- 아티팩트 준비: 빌드된 결과물의 모든 파일(`**/*`)을 아티팩트로 패키징

### 3. Deploy 단계(S3 업로드 + CloudFront 배포, CloudFront 캐시 무효화)

- 아티팩트 추출: CodeBuild에서 생성된 아티팩트 패키지 추출
- S3 동기화: 추출된 빌드 파일들을 `techcourse-project-2025/moaon/fe-build` 경로에 업로드
- CloudFront 캐시 무효화: 기존 캐시된 파일들을 무효화하여 새 버전 즉시 반영