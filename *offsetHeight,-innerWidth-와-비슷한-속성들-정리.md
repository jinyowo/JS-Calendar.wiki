###들어가며###

calendar 프로젝트를 진행하면서 window나 element의 크기를 알수 있는 property를 사용할 기회가 생겼다. 사용했던 속성 및 비슷한 속성들에 대해  정리한 내용을 공유한다.


##1. element.offsetHeight, element.offsetWidth##
- 일반적으로 엘리먼트의 전체 크기를 알고 싶다면, `offsetWidth`와 `offsetHeight` 속성을 가져오면 된다.
이 속성은 엘리먼트의 패딩과 보더, 스크롤바의 사이즈를 포함한 값을 리턴한다.

![](https://developer.mozilla.org/@api/deki/files/186/=Dimensions-offset.png)

##2. element.clientHeight, element.clientWidth##
- 실제로 보여지고 있는 컨텐츠가 얼마만큼의 공간을 차지하고 있는지 확인하고 싶다면,
`clientWidth`와 `clientHeight` 속성을 사용하는 것이 좋다. 이 속성은 보더와 스크롤바의 크기를 제외한 실제 컨텐츠의 크기를 리턴한다. (패딩은 포함하고 있다)

![](https://developer.mozilla.org/@api/deki/files/185/=Dimensions-client.png)

##3. element.scrollHeight, element.scrollWidth##
- 보이는 것과 상관 없이 실제 컨텐츠 영역이 얼마만큼의 크기를 갖고 있는지 확인하고 싶다면,
`scrollWidth`와 `scrollHeight` 속성을 확인하면 된다. 이 속성은 전체 스크롤바를 사용하게 되어 숨겨진 영역까지 포함한 크기를 리턴한다.





***
위 6가지 속성들은 아래 그림과 같이 엘리먼트 외에 윈도우(window 객체) 창 크기를 구할때도 적용가능하다.
![](http://cfile21.uf.tistory.com/image/14536D134B904BAF4E3FCE)


-------------------------------

#윈도우 창 크기(window object property)#

##window.innerWidth, window.innerHeight##
- 창(window)틀을 뺀 내용과 스크롤을 포함한 크기이다.

##window.outerWidth, window.outerHeight##
- 창(window)틀의 크기가 된다.

아래 그림들은 직접 위 속성들을 크롬(chrome)과 사파리(safari)에서 테스트해본 결과이다.

innerHeight 크기 다른것을 알수 있다. 사파리와 크롬의 창 윗부분의 크기가 다르기 때문이다.

outerHeight와 outerWidth는 모든 브라우저에서는 같은 결과가 나오는 반면에

innerHeight와 innerWidth는 브라우저 별로 window틀의 크기가 다르므로 다르게 나오게 된다.

```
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

![](https://github.com/likelion-lulushu/NTS_Intern/blob/master/document/%EC%82%AC%ED%8C%8C%EB%A6%AC.png)
![](https://github.com/likelion-lulushu/NTS_Intern/blob/master/document/%ED%81%AC%EB%A1%AC.png)

참고:
https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model/Determining_the_dimensions_of_elements

참고: http://www.w3schools.com/jsref/obj_window.asp