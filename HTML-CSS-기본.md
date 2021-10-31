
# CSS 적용 우선순위
    1. style 속성 직접 적용 
    2. id 선택자
    3. class 선택자
    4. 태그

# 태그 기본 정렬
## `<img />` 태그 가운데 정렬
```css
{
  width: 100px;
  display: block;
  margin-left: auto;
  margin-right: auto;
}
```

## [기본 layout] 구조 정렬
<img src="https://user-images.githubusercontent.com/36531420/139576865-044be408-12f9-4bd4-879e-536b362a92cd.png" title="레이아웃" alt="layout"></img><br/>
```html
<!-- HTML 코드 -->
<div class="container">
   <div class="header">header</div>
   <div class="left-menu">left-menu</div>
   <div class="right">right</div>
   <div class="footer">footer</div>
</div>
```
```css
/* CSS 코드 */
.container {
  width: 800px;
}

.header {
  width: 100%; /* 부모의 100% */
  height: 50px;
  background: aquamarine;
}

.left-menu {
  width: 20%;
  height: 400px;
  background: cornflowerblue;
  float: left;
  /* 
  float: left;
  붕 띄어서 좌측정렬
  공중에 떠있음 footer박스가 무시하게됨
  */
}

.right {
  width: 80%;
  height: 400px;
  background-color: coral;
  float: left;
}

.footer {
  width: 100%;
  height: 100px;
  background: gray;
  clear: both;
  /*
  clear: both;
  float로 생긴 무시현상 해결해줌
  */
}

```

## [기본 layout] `display: inline-block;`방식으로 left, right box 정렬
- ### prettier 적용된 에디터일 경우
이 방식으로 정렬은 비추임
```css
.container {
  width: 800px;
  font-size: 0px;
  /*
  font-size: 0px;
  div 태그사이에 공백도 인식되기 때문에 공간은 딱 맞게 설정한거라면 0으로 해줌
  */
}
.left-menu {
  width: 20%;
  height: 400px;
  background: cornflowerblue;
  display: inline-block;
  vertical-align: top;
  /*
  display: inline-block;
  가로영역 전체가 아닌 자기 영역만을 가지는 box
  vertical-align: top;
  오른쪽 박스에서 글자를 썻을경우 baseline에 따른 이상현상을 방지하기위해서 사용
  */
}

.right {
  width: 80%;
  height: 400px;
  background-color: coral;
  display: inline-block;
  font-size: 15px;
  /*
  font-size: 15px;
  부모인 container 박스의 inherit(상속)을 받아 font-size가 0으로 기본설정이 되기때문에 다시 설정해줌
  참고로 inherit(상속)은 적용 우선순위가 가장 낮음
  */
}

```
## [기본 blog] 레이아웃 만들기
<img src="https://user-images.githubusercontent.com/36531420/139580150-f9f7dccb-bb40-4e8a-a63b-d9d8f727135e.png" title="블로그" alt="blog"></img><br/>
```html
<!-- HTML 코드 -->
<div class="container">
   <div class="blog-content">
      <div>
         <img src="lion.png" class="blog-profile" />
         <div class="blog-name">
            <h4 style="margin: 5px">이름</h4>
            <p style="margin: 5px">날짜</p>
         </div>
      </div>
      <!-- float 효과 끝내기, 영역 인식됨 -->
      <div style="clear: both">
         <h4>블로그글</h4>
         <p>가성비 맛집 발견</p>
      </div>
   </div>
   <div class="blog-img">
      <img src="lion.png" alt="" width="100%" />
   </div>
</div>
```
```css
/* CSS 코드 */
.container {
  width: 800px;
  margin-left: auto;
  margin-right: auto;
  /* box 가운데 정렬 시키기 */
}

.blog-content {
  width: 80%;
  height: 200px;
  float: left;
}

.blog-img {
  width: 20%;
  height: 200px;
  float: left;
}

.blog-profile {
  width: 50px;
  float: left;
}

.blog-name {
  float: left;
}

```

## [기본 blog] `clear: both` 추가 설명 및 수정 버전
```html
<!-- 수정 버전 -->
<div class="container">
   <div class="blog-content">
      <div>
         <img src="lion.png" class="blog-profile" />
         <div class="blog-name">
            <h4 style="margin: 5px">이름</h4>
            <p style="margin: 5px">날짜</p>
         </div>
      </div>
      <div style="clear: both"></div>
      <!-- 기존 처럼 아래 div에서 clear: both를 했을경우
      margin-top 적용이 애매하니 임의의 div를 중간에 삽입해
      clear: both;를 주고 float효과를 꺼주고 거서부터 다시 시작
      위에 div 없애고 아래 div에서 기존처럼 
      clear: both; margin-top; 줘보면 알수있음 -->
      <div style="margin-top: 10px">
         <h4>블로그글</h4>
         <p>가성비 맛집 발견</p>
      </div>
   </div>
   <div class="blog-img">
      <img src="lion.png" alt="" width="100%" />
   </div>
</div>
```
## [기본 blog] navbar 추가
```html
<nav>
   <ul class="navbar addclass"> <!-- class를 여러개 적용가능 -->
   <li><a href="#">영화</a></li>
   <li><a href="#">맛집</a></li>
   <li><a href="#">IT</a></li>
   <li><a href="#">컴퓨터</a></li>
   </ul>
</nav>
<div class="container">
<!-- 생략 -->
</div>
```
```css
/* 하위 모든 li태그에 적용 */
.navbar li { 
}
/* 직속 li태그에만 적용 */
.navbar > li {
  display: inline-block;
  width: 60px;
  background: #eee;
  text-align: center;
  /* 태그 내 글자 정렬 */
  padding: 10px;
  border-radius: 5px;
}

.navbar a {
  font-size: 16;
  text-decoration: none;
  /* a태그 밑줄 제거 */
}

```