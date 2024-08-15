# Loader란?
로더(Loader)는 웹팩이 웹 애플리케이션을 해석할 때 자바스크립트 파일이 아닌 웹 자원(HTML, CSS, Images, 폰트 등)들을 변환할 수 있도록 도와주는 속성
modules라는 이름을 사용한다.
```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: []
  }
}
```