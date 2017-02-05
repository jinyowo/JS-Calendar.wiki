### 들어가며

calendar 프로젝트를 진행하면서 window나 element의 크기를 알수 있는 property를 사용할 기회가 생겼다. 사용했던 속성 및 비슷한 속성들에 대해  정리한 내용을 공유한다.

### 예제

새로운것을 배울 때에는 항상 기초적인 형태를 보는 것이 가장 빠르게 이해하는 길이다.

```html
<html>
<head>
    <title>test</title>
    <style>
        #test {
            border: 50px solid black;
            width: 200px;
            height: 100px;
            margin: 10px;
            padding: 20px;
            background-color:skyblue;
            background-clip:content-box;
            overflow-x: scroll;
            overflow-y: scroll;
        }
    </style>
</head>

<body>
    <div id="test">
      border:50px solid black; width:200px; height:100px; margin:10px; padding:20px;
      <br>
      <br>
LoremIpsumissimplydummytextoftheprintingandtypesettingindustry.Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.
    </div>
    <span>offsetHeight 결과는</span><div id="offsetheight"></div>
    <hr>
    <span>offsetWidth 결과는</span><div id="offsetwidth"></div>
    <hr>
    <span>clientHeight 결과는</span><div id="clientheight"></div>
    <hr>
    <span>clientWidth 결과는</span><div id="clientwidth"></div>
    <hr>
    <span>scrollHeight 결과는</span><div id="scrollheight"></div>
    <hr>
    <span>scrollWidth 결과는</span><div id="scrollwidth"></div>
    <script>
        var ele = document.querySelector("#test");
        var div1 = document.querySelector("#offsetheight");
        var div2 = document.querySelector("#offsetwidth");
        var div3 = document.querySelector("#clientheight");
        var div4 = document.querySelector("#clientwidth");
        var div5 = document.querySelector("#scrollheight");
        var div6 = document.querySelector("#scrollwidth");
      
        var offsetHeight = ele.offsetHeight;
        var offsetWidth = ele.offsetWidth;
        var clientHeight = ele.clientHeight
        var clientWidth = ele.clientWidth
        var scrollHeight = ele.scrollHeight
        var scrollWidth = ele.scrollWidth
        
        div1.innerHTML = offsetHeight;
        div2.innerHTML = offsetWidth;
        div3.innerHTML = clientHeight;
        div4.innerHTML = clientWidth;
        div5.innerHTML = scrollHeight;
        div6.innerHTML = scrollWidth;
    </script>
</body>
</html>
```



✔️위코드에서 css부분부터 살펴보도록 하자

```html
<style>
      #test {
            border: 50px solid black;
            width: 200px;
            height: 100px;
            margin: 10px;
            padding: 20px;
            background-color:skyblue;
            background-clip:content-box;
            overflow-x: scroll;
            overflow-y: scroll;
        }
</style>
```

> border두게를 50px으로 지정하고, content의 width와 height를 각각 200px, 100px로 설정하였다.
> margin은 10px, padding은 20px로 지정하였다.
> background-color는 skyblue로 지정하였고, 보통 div안의 content 배경을 지정하면 padding까지 배경이 지정된다.
> 그래서 background-color를 padding을 제외한 content까지만 적용하여, content와 padding을 가시적으로 분리되도록 설정하였다.
> 그리고 overflow-x와 overflow-y를 사용하여 x,y축에서 각각 내용이 넘칠때 scroll로 표현하여 넘치는 내용을 볼수 있도록 설정하였다.



:heavy_check_mark:script부분을 살펴보도록 하자

```html
<script>
		var ele = document.querySelector("#test");
        var div1 = document.querySelector("#offsetheight");
        var div2 = document.querySelector("#offsetwidth");
        var div3 = document.querySelector("#clientheight");
        var div4 = document.querySelector("#clientwidth");
        var div5 = document.querySelector("#scrollheight");
        var div6 = document.querySelector("#scrollwidth");
      
        var offsetHeight = ele.offsetHeight;
        var offsetWidth = ele.offsetWidth;
        var clientHeight = ele.clientHeight
        var clientWidth = ele.clientWidth
        var scrollHeight = ele.scrollHeight
        var scrollWidth = ele.scrollWidth
</script>
```

> div에 있는 test라는 id를 통해서 해당 div를 select하였다. div에 6개의 속성을 적용하여 변수에 저장한뒤 html에 결과를 출력하였다. 



✔️위코드의 결과는 아래 그림과 같다.

![](https://github.com/likelion-lulushu/NTS_Intern/blob/master/document/%E1%84%8B%E1%85%A8%E1%84%8C%E1%85%A61.png)

> offsetHeight의 결과는 240이 나왔다. 간단히 설명하자면, (height:100px) + (padding:20px) x 2 + (border:50px)  x 2 = 240px이다.
>
> offsetWidth의 결과는 340이 나왔다. (width:200px) + (padding:20px) x 2 + (border:50px)  x 2 = 340px이다.
>
> clientHeight의 결과는 140, (height:100px) + (padding:20px) x 2 =140px이다. offsetHeight에서 border를 제외한 값이다.
>
> clientWidth의 결과는 240, (width:200px) + (padding:20px) x 2 = 240px이다. 마찬가지로 offsetWidth에서 border를 제외한 값이다.
>
> scrollHeight와 scrollWidth의 경우는 조금 다르다. 보이지 않지만 scroll로 표현되는 전체영역의 값을 나타낸다. 그러므로 css의 값들과 상관없이 위와 같은 결과가 나오게 된다. 

[예제코드 jsbin 링크](http://jsbin.com/xarihe/edit?html,output)
<br />
:lollipop:위 예제를 아래와 같이 정리해보았다.

## 1. element.offsetHeight, element.offsetWidth

- 일반적으로 엘리먼트의 전체 크기를 알고 싶다면, `offsetWidth`와 `offsetHeight` 속성을 가져오면 된다.
  이 속성은 엘리먼트의 패딩과 보더, 스크롤바의 사이즈를 포함한 값을 리턴한다.

![](https://developer.mozilla.org/@api/deki/files/186/=Dimensions-offset.png)

## 2. element.clientHeight, element.clientWidth

- 실제로 보여지고 있는 컨텐츠가 얼마만큼의 공간을 차지하고 있는지 확인하고 싶다면,
  `clientWidth`와 `clientHeight` 속성을 사용하는 것이 좋다. 이 속성은 보더와 스크롤바의 크기를 제외한 실제 컨텐츠의 크기를 리턴한다. (패딩은 포함하고 있다)

![](https://developer.mozilla.org/@api/deki/files/185/=Dimensions-client.png)

## 3. element.scrollHeight, element.scrollWidth

- 보이는 것과 상관 없이 실제 컨텐츠 영역이 얼마만큼의 크기를 갖고 있는지 확인하고 싶다면,
  `scrollWidth`와 `scrollHeight` 속성을 확인하면 된다. 이 속성은 전체 스크롤바를 사용하게 되어 숨겨진 영역까지 포함한 크기를 리턴한다.



------

위 6가지 속성들은 아래 그림과 같이 엘리먼트 외에 윈도우(window 객체) 창 크기를 구할때도 적용가능하다.(처음 div예제와 같이 사용하면 된다.)
![](http://cfile21.uf.tistory.com/image/14536D134B904BAF4E3FCE)

------

# 윈도우 창 크기(window object property)

### 예제
우선 예제부터 살펴보도록 하자
```html
  <h1>innerwidth</h1>
    <span></span>
    <h1>innerheight</h1>
    <span></span>
    <h1>outerwidth</h1>
    <span></span>
    <h1>outerheight</h1>
    <span></span>
    <script>
        var innerwidth = window.innerWidth;
        var innerheight = window.innerHeight;
        var outerwidth = window.outerWidth;
        var outerheight = window.outerHeight;
        var span = document.querySelectorAll("span");
        span[0].innerHTML = innerwidth;
        span[1].innerHTML = innerheight;
        span[2].innerHTML = outerwidth;
        span[3].innerHTML = outerheight;
    </script>
```
>위 코드를 설명하자면 window객체에 4가지 property를 사용하여 그값을 html에 출력하였다.
<br/>

위 코드의 결과는 아래와 같다.
![](https://github.com/likelion-lulushu/NTS_Intern/blob/master/document/%EC%82%AC%ED%8C%8C%EB%A6%AC.png)
![](https://github.com/likelion-lulushu/NTS_Intern/blob/master/document/%ED%81%AC%EB%A1%AC.png)
> 위 그림들은 4가지 속성들을 크롬(chrome)과 사파리(safari)에서 테스트해본 결과이다.
innerHeight 크기 다른것을 알수 있다. 사파리와 크롬의 창 윗부분의 크기가 다르기 때문이다.
outerHeight와 outerWidth는 두 브라우저 모두 전체화면 크기 상태에서 테스트하였기때문에 전체화면의 크기만큼의 값이 나오게 된다.
하지만 innerHeight와 innerWidth는 브라우저 별로 window틀의 크기가 다르므로 다르게 나오게 된다.

<br/>
:lollipop:위 예제를 아래와 같이 정리해보았다.

## window.innerWidth, window.innerHeight

- 창(window)틀을 뺀 내용과 스크롤을 포함한 크기이다.

## window.outerWidth, window.outerHeight

- 창(window)틀의 크기가 된다.

![](http://cfile23.uf.tistory.com/original/2624D14C56F80D2A0337E7)

참고:
https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model/Determining_the_dimensions_of_elements

참고: http://www.w3schools.com/jsref/obj_window.asp