### Build(빌드)란?
본격적으로 빌드에 대해 알아보기전에, 간단하게 개념 정리를 해보자
- [컴파일(compile)](https://ko.wikipedia.org/wiki/%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC) : 소스코드의 문법을 분석해 기계어로 번역함
- [링크(link)](https://ko.wikipedia.org/wiki/%EB%A7%81%EC%BB%A4_(%EC%BB%B4%ED%93%A8%ED%8C%85)) : 컴파일된 소스코드와 라이브러리 파일들을 모아 실행가능한 파일로 만듬
- [빌드(build)](https://ko.wikipedia.org/wiki/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4_%EB%B9%8C%EB%93%9C) : 컴파일 + 링크 = "분석한 소스코드로 실행가능한 프로그램을 만듬"
- [인터프리터(interpreter)](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%84%B0%ED%94%84%EB%A6%AC%ED%84%B0) : 소스코드를 한 번에 한 줄씩 읽어들여 바로 실행(컴파일러와 달리 중간 형태가 없음)  
(보통 요즘 IDE에서 'run'을 하면 **빌드 + 실행**이 한꺼번에 된다.)

***

### Javascript에서의 Build
나는 지금까지 주로 컴파일언어를 사용해와서 위와 같은 정의에 익숙해져 있었다. 즉, 빌드는 컴파일을 포함하는 개념이고 컴파일언어에서만 존재한다고 생각했던 단어였다. 그래서 처음 인터프리터 기반 언어인 Javascript를 빌드하라는 말이 너무나도 낯설게 느껴졌었다. *'Javascript build'* 등의 키워드로 한참을 구글링 한 결과 어느정도 해답을 얻을 수 있었다.  
빌드라는 과정은 단순히 실행 가능한 파일(프로그램)을 만든다는 뜻도 있지만, **'해당 프로그램을 테스트하고 검사하여 배포하기 위해 수행하는 행위의 집합'**이라는 더 넓은 의미로 확장해서도 사용된다.  

그렇다면 Javascript 배포를 위해 수행해야하는 행위는 무엇이 있을까? 다양한 행위가 있겠지만 대표적인 몇가지만 알아보자.   
> 1. linting  
배포될 코드의 오류를 줄이기 위해 코드 검사를 하는 과정이다. 대표적으로 JSLint, JSHint, ESLint 등이 있으며 정해진 규칙에 따라 오류가 발생할만한 구문을 찾아준다. 옵션은 camel 표기법, 중괄호 생략, ES6문법, 비교문(== or ===), 세미콜론 등으로 굉장히 많지만 원하는 옵션을 키거나 끌 수 있다.  
> 2. bundling (= packaging)  
여러개로 모듈화 되어 있는 javascript, css파일들을 하나로 묶어줄 필요가 있다. 파일 수가 적을수록 HTTP 요청 수가 적어지고, 이것은 첫 페이지가 로드되는 시간을 줄여준다.  
**(before bundling)**  
![](./build/unbundle.png)    
**(after bundling)**   
![](./build/bundle.png)  
HTTP 요청 수가 적어지면서 실제로 로드시간이 단축된 것을 확인할 수 있다.  
> 3. minifying  
기능의 변화 없이 불필요한 문자를 생략하는 minifying 과정을 사용할 수 있다. 이 과정은 다운받아야 하는 데이터의 양을 줄여준다.  
(before minifying)  
```css
h1 {
    color: #0000ff;
    font-size: 2em;
}
```
(after minifying)
```css
h1{color:#0000ff;font-size:2em;}
```  
 라이브러리를 다운받을 때 자주 볼 수 있는 'styles.min.css'과 같은 min파일이 바로 minifying 과정을 거친 결과로 볼 수 있다.

***

### Javascript Build Tools
위와 같은 내용들을 수행하기 위한 다양한 빌드 도구들이 있다. 각각이 해결하려는 문제가 다르기 때문에 비교가 어렵지만 대표적인 몇 가지만 알아보자.

1. grunt, gulp
2. webpack(plugin)  
3. npm script  
Node Package Manager의 약자인 npm은 Nodejs에서 사용하는 모듈을 패키지로 모아 놓은 곳이다. 나 또한 Nodejs서버를 만들때 npm을 많이 사용했었다. npm으로 모듈을 배포하기 위해 package.json에 모듈에 대한 설명들을 입력하는데, 이 중 scripts라는 항목을 통해 Javascipt 빌드를 할 수 있다. 실습은 Linting과 Uglifying을 해본다.  

> * Linting  
 터미널에서 npm으로 eslint를 설치한다. (기본적으로 nodejs가 설치되어야하고, 권한에러가 나면 관리자 권한으로 설치)  
 ```
 npm i -D -g eslint
 ```  
 정상적으로 설치가 완료되면, 아래 명령어를 통해 eslint 초기 설정을 진행한다. 주로 위에서 언급했던 옵션들을 키거나 끄는 설정이다.(ES6문법을 사용했는지, 세미콜론을 붙였는지 검사할건지...)
 ```
 eslint --init
 ```
 설정을 마치면 프로젝트 폴더에 package.json파일을 만든다. name과 version은 필수 항목으로 먼저 추가해준다. 이 파일에는 description, homepage 등 배포에 필요한 다양한 정보들이 들어가지만 여기서는 스크립트 빌드과정에서 필요한 scripts 항목만 다룬다. scripts항목에 아래와 같은 구문을 추가한다. 뒤에 붙은 `template/js`는 검사할 경로를 적는다. 다음은 template/js 경로에 있는 모든 .js파일들을 검사한다는 뜻이다.
 ```Javascript
 {
     "name": "simple calendar",
     "version": "1.0.0",
     ...
     "scripts": {
         "lint": "eslint template/js",
     ...
 }
 ```
 파일이 완성되었으면 다시 터미널로 돌아와 다음 명령어를 실행하면 lint가 실행된다. 여기서 `lint`는 package.json에서 key위치에 쓴 단어와 일치해야한다.
 ```
 npm run lint
 ```

> * Uglifying  
 Uglifying는 위에서 설명했던 minifying와 비슷한 행동으로 볼 수 있다. 굳이 구분하자면 minifying가 필요 없는 부분인 주석, 빈칸, 필요 없는 괄호 등을 제거해서 크기를 줄이는 과정이라면, Uglifying는 minifying의 과정에 추가로 지역 변수명을 짧게 바꾼다든지, 인코딩을 바꾼다든지 해서 코드의 크기를 조금 더 줄이는 것을 말한다.  <br><br>
 터미널에서 npm으로 uglify-js를 설치한다.
 ```
 npm i -D -g uglify-js
 ```
 그리고 마찬가지로 package.json에 'uglify'구문을 아래와 같이 추가한다. 아래 내용은 `dist/js`폴더가 없으면 만들고(mkdir -p dist/js), `template/js/util.js` 파일을 uglify해서 `dist/js/util.min.js`파일로 생성하라는 의미다.  
&&는 명령을 구분하는 단어다.
```Javascript
{
    ...
    "scripts": {
        "uglify": "mkdir -p dist/js && uglifyjs template/js/util.js -m -c -o dist/js/util.min.js",
    ...
}
```
파일이 완성되었으면 다시 터미널로 돌아와 다음 명령어를 실행하면 압축된 파일이 생성되었음을 확인 할 수 있다.
```
npm run uglify
```  
![](./build/minifying.png)  
또한, 여러개의 빌드 스크립트를 한꺼번에 실행 할 수도 있다. 아래와 같이 `build:js`로 npm run을 묶어서 저장한 후 `npm run build:js`로 실행하면 js에 관련된 빌드 스크립트들이 실행된다.
```Javascript
{
    ...
    "scripts": {
        "lint": "eslint template/js",
        "uglify": "mkdir -p dist/js && uglifyjs template/js/util.js -m -c -o dist/js/util.min.js",
        "build:js": "npm run uglify && npm run lint"
    }
}
```
> build:js = js관련 빌드 스크립트 실행  
build:all = 모든 빌드 스크립트 실행

***
[참고하면 좋은 사이트]
[npm scripts](https://css-tricks.com/why-npm-scripts/)
[gulp vs Grunt vs Webpack](https://stackshare.io/stackups/gulp-vs-grunt-vs-webpack)
