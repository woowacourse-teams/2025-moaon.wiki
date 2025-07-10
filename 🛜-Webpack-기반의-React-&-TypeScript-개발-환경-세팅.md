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
  entry: "./src/main.tsx",
  output: {
    filename: "bundle.js",
    path: path.resolve(__dirname, "dist"),
    clean: true,
  },
  resolve: {
    extensions: [".ts", ".tsx", ".js"],
  },
  module: {
    rules: [
      {
        test: /\.(ts|tsx)$/,
        use: "ts-loader",
        exclude: /node_modules/,
      },
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./public/index.html",
    }),
  ],
  devServer: {
    static: "./dist",
    port: 3000,
    open: true,
    hot: true,
  },
  mode: "development",
};

```