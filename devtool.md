# devtool이란?
[공식 문서](https://webpack.kr/configuration/devtool/)<br>
소스맵 생성 여부와 방법 제어


<br>

## 적용 예시
```javascript
// webpack.config.js
var path = require("path");

module.exports = {
  mode: "production",
  entry: "./js/app.js",
  output: {
    path: path.resolve(__dirname, "build"),
    filename: "main.bundle.js",
  },
  module: {
    rules: [
      {
        test: /\.m?js$/,
        exclude: /(node_modules|bower_components)/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
    ],
  },
  stats: {
    colors: true,
  },
  devtool: "source-map",
};
```