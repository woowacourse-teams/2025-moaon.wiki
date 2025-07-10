## 1. 프로젝트 폴더 생성 및 초기화

```bash
mkdir frontend && cd frontend
pnpm init
```

## 2. React, ReactDOM, TypeScript 관련 패키지 설치

```bash
pnpm add react react-dom
pnpm add -D typescript @types/react @types/react-dom
```

## 3. Webpack 관련 패키지 설치

```bash
pnpm add -D webpack webpack-cli webpack-dev-server
pnpm add -D html-webpack-plugin
pnpm add -D ts-loader style-loader css-loader
```

## 4. Typescript 설정 파일 생성

```bash
npx tsc --init
```

🔧 tsconfig.json 주요 설정

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "lib": ["DOM", "ESNext"],
    "jsx": "react-jsx",
    "module": "ESNext",
    "moduleResolution": "Node",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

## 5. Webpack 설정 파일 생성

**webpack.config.js**

```jsx
import path from "path";
import HtmlWebpackPlugin from "html-webpack-plugin";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

export default {
  entry: "./src/main.tsx", // 진입점
  output: {
    filename: "bundle.js", // 출력 파일 이름
    path: path.resolve(__dirname, "dist"), // 출력 파일이 저장될 절대 경로
    clean: true, // 빌드 전에 dist 폴더 내용 삭제
  },
  resolve: {
    extensions: [".ts", ".tsx", ".js"], // 모듈을 불러올 때 생략 가능한 파일 확장자 목록
  },
  module: {
    rules: [
      {
        test: /\.(ts|tsx)$/,
        use: "ts-loader", // typescript loader
        exclude: /node_modules/,
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"], // css 관련 loader (현재 reset.css를 사용하고 있어서 필요)
      },
    ],
  },
  plugins: [
    // script 태그 삽입해주는 플러그인
    new HtmlWebpackPlugin({
      template: "./public/index.html",
    }),
  ],
  devServer: {
    static: "./dist",   // 정적 파일이 위치한 폴더를 설정합니다.
    port: 3000,         // 개발 서버가 실행될 포트를 지정합니다.
    open: true,         // 서버 시작 시 브라우저를 자동으로 엽니다.
    hot: true           // HMR(Hot Module Replacement)을 활성화하여 변경 사항을 페이지 새로고침 없이 반영합니다.
  },
  mode: "development", // 추후 "production" 설정 추가 예정
};

```