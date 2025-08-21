## **1. 요구사항과 문제 상황**

새로운 UI와 기능을 배포했는데도 일부 사용자가 이전 화면이나 기능을 계속 보는 문제가 발생했습니다. 이는 CDN과 브라우저의 캐시 때문에 **어떤 사용자가 어떤 버전을 보는지 알 수 없는 상태**를 만든 것입니다. 요구사항은 다음과 같습니다.

- **최신 버전 즉시 노출**: 배포 후 사용자가 사이트를 방문하면 즉시 최신 버전이 적용돼야 합니다.
- **배포 상태 확인**: 팀원이 배포 후 실제로 최신 버전이 노출되는지 확인할 수 있도록 버전 정보, 해시, 배포 로그 등을 제공해야 합니다.
- **기술 역량 확보**: CloudFront 캐시 무효화, cache‑busting 기법, Webpack contenthash/chunkhash의 역할을 이해하고 캐시 문제를 해결해야 합니다.

## **2. 구현 과정**

### **2.1 AWS Lambda로 CloudFront 캐시 무효화**

CodePipeline에서 호출되는 Lambda 함수는 CloudFront의 캐시를 삭제해 **사용자가 항상 최신 정적 파일을 내려받도록** 합니다. 주된 동작은 다음과 같습니다.

- **동적 배포 ID 사용**: UserParameters에서 전달된 distributionId를 사용해 여러 배포 환경에서 재사용할 수 있습니다.
- **캐시 무효화 요청**: AWS SDK의 CreateInvalidationCommand로 `/*` 경로를 무효화합니다. CloudFront에서 파일을 무효화하면 이전 버전의 파일이 캐시에서 제거되고, **다음 요청 시 새로운 파일이 원본에서 전달됩니다**. 예시에서는 `/*`로 전체 경로를 무효화하지만, 변경된 파일만 무효화하도록 개선할 수 있습니다.
- **CodePipeline 상태 보고**: 성공 시 PutJobSuccessResultCommand, 실패 시 PutJobFailureResultCommand를 호출해 파이프라인에 결과를 보고합니다.

이 과정으로 CDN 수준의 캐시는 지워져 **최신 index.html과 자바스크립트 파일이 전 세계 엣지 서버에서 제공**됩니다.

### **2.2 Webpack 설정 분리 및 캐시‑버스팅 적용**

캐시 문제를 해결하기 위해 Webpack 설정을 **공통(common), 개발(dev), 배포(prod)** 환경으로 분리했습니다. Webpack 문서에 따르면 --env 플래그로 환경을 전달하고 module.exports를 함수로 만들면 환경에 따라 서로 다른 설정을 적용할 수 있습니다.

#### 2.2.1 파일 구조

설정 파일 | 역할 및 특징
-- | --
webpack.common.js | 모든 환경에서 사용하는 공통 설정(엔트리, 모듈 규칙, alias, HtmlWebpackPlugin, ForkTsCheckerWebpackPlugin, .env 로딩 등)
webpack.dev.js | mode: 'development', devServer 설정, 핫 모듈 리로드 등 개발에 필요한 옵션. 기본 출력 파일명은 지정하지 않아 Webpack 기본값([name].js)을 사용합니다.
webpack.prod.js | mode: 'production'과 [name].[contenthash].js를 사용해 파일 내용이 변경될 때만 이름이 바뀌도록 함. runtimeChunk: 'single'과 splitChunks.cacheGroups.vendor로 런타임 코드와 서드파티 모듈을 분리. sentryWebpackPlugin을 통해 Sentry 릴리스를 등록합니다.
webpack.config.js | 환경 변수에 따라 dev 혹은 prod 설정을 merge하는 진입점. npm run build --env production과 같은 방식으로 환경을 전달합니다.

#### **2.2.2 contenthash로 캐시‑버스팅 구현**

Webpack 공식 가이드는 `output.filename`에 `[contenthash]`를 사용하면 **자산의 내용이 변경될 때마다 파일명에 새로운 해시가 붙어 브라우저 캐시를 무효화할 수 있다**고 설명합니다. 해시를 포함한 파일명을 사용하면 **내용이 같으면 파일명이 같고, 내용이 달라지면 파일명이 달라져 브라우저가 새 파일을 가져온다**고 소개합니다.

webpack.prod.js에서 다음과 같이 설정했습니다.

```jsx
output: {
  filename: "[name].[contenthash].js",
  chunkFilename: "[name].[contenthash].js",
},
optimization: {
  minimize: true,
  runtimeChunk: "single",
  splitChunks: {
    cacheGroups: {
      vendor: {
        test: /[\\/]node_modules[\\/]/,
        name: "vendors",
        chunks: "all",
      },
    },
  },
},
```

이렇게 하면 빌드 시점의 파일 내용에 따라 파일명이 변하고, HTML 파일에서는 새 파일명을 자동으로 참조하므로 **브라우저 캐시 문제 없이 최신 파일을 가져옵니다**. 또한 `runtimeChunk: 'single'`과 벤더 분리로 코드 변경 범위를 줄여 해시 변경을 최소화합니다.

#### **2.3 기타 설정**

- **Sentry 플러그인**: 배포 시 Sentry 릴리스를 생성하도록 설정했습니다. 이는 에러 모니터링과 릴리스 추적에 활용됩니다.
- **Dev Server**: 개발 시 webpack-dev-server를 사용해 핫 리로딩과 빠른 컴파일을 지원합니다.
- **자산 로더**: 이미지 파일에 대한 asset/resource 설정에서 [name][hash][ext]를 사용했는데, 이는 빌드 단위 해시이며 내용 기반 해시([contenthash])를 사용하는 것이 더 명확합니다. 추후 개선할 수 있습니다.

## 3. 요구사항 충족 여부 분석

요구사항 | 충족 분석
-- | --
최신 버전 즉시 적용 | Lambda가 CloudFront 캐시를 무효화해 이전 파일을 제거하고 , Webpack 프로덕션 빌드에서 [contenthash]를 적용해 파일명이 변경될 때마다 브라우저가 새 파일을 가져옵니다. 따라서 배포 후 사용자는 새 HTML과 JS/CSS 파일을 즉시 받게 됩니다.
배포 상태 확인 | CodePipeline에서 Lambda 로그와 invalidation ID를 확인할 수 있지만, 애플리케이션 자체에는 버전 정보를 표시하지 않습니다. 현재 구현만으로는 팀원이 웹 페이지에서 버전을 쉽게 확인하기 어렵습니다.
CDN Cache Invalidation 이해 | CloudFront invalidation을 자동화하여 CDN 캐시를 비우는 방법을 적용했습니다. 다만 전체 경로 `/*`를 무효화하는 것은 비용과 지연이 크므로, 주요 파일(index.html)만 무효화하는 방식으로 개선할 수 있습니다.
Cache Busting 및 contenthash 사용 | 배포 환경에서 [contenthash]를 적용하여 캐시‑버스팅을 구현했습니다. 개발 환경에서는 기본 파일명을 사용해 빌드 속도를 높였습니다.
배포 검증 방법 습득 | 현재 버전 확인 경로가 없으므로, 버전과 커밋 정보를 빌드에 주입하여 /version 페이지나 응답 헤더로 노출하는 방법을 도입하면 요구사항을 더 완벽히 충족할 수 있습니다.

## **4. 향후 개선 제안**

1. **버전/커밋 정보 주입** – Webpack DefinePlugin이나 Vite의 define 옵션을 사용해 __APP_VERSION__과 __COMMIT_HASH__ 상수를 주입하고, /version 페이지 또는 응답 헤더에 표시해 팀원이 배포 버전을 즉시 확인할 수 있도록 합니다.
2. **부분 캐시 무효화** – 모든 파일(`/*`)을 무효화하는 대신, 변경된 파일이나 index.html만 무효화하면 비용을 절감하고 Edge 서버의 무효화 시간을 단축할 수 있습니다.
3. **정적 자산의 Cache‑Control** – 해시가 포함된 자산에는 Cache-Control: max-age=31536000, immutable 헤더를, HTML 파일에는 no-cache를 설정하여 브라우저 캐시 정책을 세분화하세요.
4. **자산 해시 개선** – 이미지와 폰트 파일의 로더 설정에서도 [contenthash]를 사용해 내용 기반 해시를 적용하면 캐시 일관성이 높아집니다.
5. **감사 로그 및 알림** – Lambda에서 오류 발생 시 자세한 로그를 기록하고 Slack/SNS 알림을 설정해 문제를 빠르게 파악할 수 있도록 합니다.

## **5. 결론**

AWS Lambda를 활용한 **CloudFront 캐시 무효화**와 Webpack의 **환경별 설정 및 contenthash 적용**으로 배포 후 사용자가 최신 버전을 즉시 보게 하는 구조를 마련했습니다. 특히 contenthash는 파일 내용 변화 시에만 이름이 바뀌도록 하여 브라우저 캐시 문제를 해결해 줍니다. 그러나 애플리케이션 레벨에서 버전 정보를 제공하지 않아 팀원의 배포 확인에는 한계가 있으므로, **버전/커밋 정보 주입과 부분 무효화 전략**을 도입하면 요구사항을 더욱 완벽하게 충족할 수 있습니다.

## **6. 참조**
- [[🗺️ AWS Lambda]]
- [Caching | webpack](https://webpack.js.org/guides/caching/)
- [Output | webpack](https://webpack.js.org/configuration/output/#assetmodulefilename)
- [Invalidate files to remove content - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html)
- [Exploring AWS: Using CloudFront Distributions and Invalidations for Efficient Content Delivery](https://medium.com/@David_Barahona/discovering-aws-using-cloudfront-distributions-and-invalidations-for-efficient-content-delivery-828fc90d3a02)