# exclude란?
조건과 일치하는 모든 모듈을 제외한다.
<br><br>

## 적용 예시
프로젝트 내부에서 모든 자바스크립트를 대상으로 babel-loader를 적용하는데<br>
이 때 라이브러리와 관련된 node-modules 폴더는 제외처리가 필요하다.<br>
※ babel-loader: 최신 문법들을 여러 브라우저가 호환할 수 있게끔 변환해주는 도구

```javascript
// webpack.config.js
var path = require("path");
var MiniCssExtractPlugin = require("mini-css-extract-plugin");

module.exports = {
  mode: "none", // production, development, none
  entry: "./index.js",
  output: {
    filename: "bundle.js",
    path: path.resolve(__dirname, "dist"),
  },
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
      {
        test: /\.js$/,
        loader: 'babel-loader',
        exclude: /node-modules/
      }
    ],
  },
  plugins: [new MiniCssExtractPlugin()],
};
```