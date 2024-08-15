# Loader란?
로더(Loader)는 웹팩이 웹 애플리케이션을 해석할 때<br>자바스크립트 파일이 아닌 웹 자원(HTML, CSS, Images, 폰트 등)들을 변환할 수 있도록 도와주는 속성
<br><br>module이라는 이름을 사용한다.
```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: []
  }
}
```
<br><br>
# Loader가 필요한 이유
다음과 같은 코드가 있을 때
```javascript
// index.js
import "./base.css";
```
```css
/* base.css */
p {
  color: blue;
}
```
<br>
아래와 같이 module 없이 빌드하게 되면?

```javascript
// webpack.config.js
var path = require("path");

module.exports = {
  mode: "none", // production, development, none
  entry: "./index.js",
  output: {
    filename: "bundle.js",
    path: path.resolve(__dirname, "dist"),
  },
  /* module: {} */
};

```
<br>다음과 같은 에러가 발생한다.
에러 메세지의 내용은 파일을 해석하기 위한 적절한 로더를 추가해 달라는 것.<br>
(일반적으로 js 파일 안에 css가 들어갈 수 없으니까)
![image](https://github.com/user-attachments/assets/8cbba4f8-5254-4685-a6f4-c63112062b52)
<br><br>
# CSS Loader 적용하기
## css-loader 적용
```javascript
// webpack.config.js
var path = require("path");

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
        use: ["css-loader"],
      },
    ],
  },
};
```
<br>


### 적용 결과
빌드 에러는 나지 않았다. css 해석이 가능했다.

![image](https://github.com/user-attachments/assets/608bf7c3-341f-42a0-9b22-520e807493f3)

하지만 브라우저에서 css가 적용되지 않았다.

![image](https://github.com/user-attachments/assets/41a479ca-7480-456a-87fc-586c5e643e4d)
<br><br>
# style-loader의 적용
눈여겨 볼 것은 css-loader와 style-loader의 순서이다.
```javascript
// webpack.config.js
var path = require("path");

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
        use: ["css-loader", "style-loader"],
      },
    ],
  },
};
```
<br>
css-loader를 먼저 적용할 경우 다음과 같은 에러가 발생한다.

![image](https://github.com/user-attachments/assets/81e7cd28-58bd-4219-a10e-e53694380174)
<br><br>

css-loader를 나중에 적용할 경우 에러가 발생하지 않는다.
```javascript
// webpack.config.js
var path = require("path");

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
        use: ["style-loader", "css-loader"],
      },
    ],
  },
};

```
<br>
화면도 의도한대로 스타일이 적용되었다.

![image](https://github.com/user-attachments/assets/4460d219-5ca3-432b-8e9f-9e4737e04eb0)

