## # (해쉬)
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>Document</title>
  </head>
  <body>
    <a href="#div2">go div2</a>
    <a href="#div3">go div3</a>
    <a href="#">don't move</a>
    <div id="div1" style="width:100px; height: 100px; margin-bottom: 2000px;">
      div1
    </div>
    <div id="div2" style="width:100px; height: 100px; margin-bottom: 2000px;">
      div2
    </div>
    <div id="div3" style="width:100px; height: 100px; margin-bottom: 50px;">
      div3
    </div>
  </body>
</html>
```
`<a href="#div2">go div2</a>` 에서 #div2는 id가 div2인 태그를 가리키며 해당 a태크 클릭시 id가 div2인 태그로 화면 이동,
URL뒤에 #div2가 붙는다.
- ex) 페이지내에 게시글이 길어질경우 위에 방법으로 스크롤 이동을 할수있다.

`<a href="#">go div2</a>` or `<a href="#div4">go div2</a>`
- 단순히 # or #뒤에 #div4 같이 존재하지 않는 값이 들어가면 동작하지 않음, 이 방식을 응용하여
- ex) `http://named.com/main/sub#/medalpick/ranking/#src%3D` 주소창에 입력했을때 네트워크 탭에서 확인을 하게되면 실제로는`http://named.com/main/sub/` 로 요청이 가게되며 #뒤로는 무시되는것을 확인할수있다
- 그러나 브라우저 히스토리에는 기록이 됨