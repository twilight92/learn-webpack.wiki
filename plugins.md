# MiniCssExtractPlugin 플러그인의 적용
MiniCssExtractPlugin 플러그인을 적용하면 별도의 파일로 css를 분리할 수 있다.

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
    ],
  },
  plugins: [new MiniCssExtractPlugin()],
};

```
<br>
dist 폴더에 main.css가 생성되었음을 알 수 있다.

![image](https://github.com/user-attachments/assets/bbf391cc-8602-45ab-9742-b77e639c6aee)

<br>
이 분리된 파일을 html에 연결시켜주는 작업이 필요하다.

![image](https://github.com/user-attachments/assets/f4f4c6ec-1d5a-4413-ae1b-a35d9dcbbaf8)

