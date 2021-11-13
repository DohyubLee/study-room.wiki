
# CSS 적용 우선순위
    1. style 속성 직접 적용 
    2. id 선택자
    3. class 선택자
    4. 태그

# 태그 기본 정렬, CSS 예시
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
## [background 화면] 기본 사용, margin collapse 현상
```html
<div class="main-background">
   <h4 class="main-title">Buy Our Shoes!</h4>
</div>

```
```css
.main-background {
  width: 100%;
  height: 500px;
  background-image: url(../img/shoes.jpg);
  background-size: cover;
  /* 현재 설정된 사이즈에 맞춰서 배경이 채워짐
  비율상 이미지가 안맞으면 짤림 */
  background-repeat: no-repeat;
  /* background는 기본적으로 여백이 있으면 반복해서 채우기때문에 이 값을 주면 반복하지않음 */
  background-position: center;
  /* 이미지가 채워지는 위치 값 바꿔보면서 화면 늘려보면
  알 수있음 */
  /* background-attachment: fixed; */
  /* 스크롤시 배경위치 설정, fixed값을 설정하면 스크롤해도
  배경이 고정됨 */
  /* filter: brightness(70%); */
  /* 박스에 보정입히기, 위 설정은 밝기 조절 */
  padding: 1px;
  /* margin collapse 현상을 방지하기 위해 padding값 적용 */
}

.main-title {
  color: white;
  font-size: 40px;
  margin-top: 200px;
  /* 박스들간에 테두리가 안쪽에서든 바깥에서든 겹칠때 margin collapse 현상이 발생한다. 
  일종의 버그현상(겹쳐진 margin이 같이 인식됨). 그렇기에 한쪽 박스에 padding을 적용하는
  방식으로 겹치진 테두리를 띄어주면 margin collapse 현상이 없어짐 */
}
```
## [background 화면] position 속성 사용하기 및 수정
<img src="https://user-images.githubusercontent.com/36531420/139692649-5859bafd-6735-478f-b14f-f6ffa4fd9eb2.png" title="배경" alt="back"></img><br/>

```html
<body style="margin: 0px">   <!-- body 태그에 기본적으로 적용된 마진 없애기 -->
   <div class="main-background">
      <h4 class="main-title">Buy Our Shoes!</h4>
      <p class="main-content">
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Iusto modi beatae vitae nulla
        voluptates cupiditate.
      </p>
      <button class="main-button">구매하기</button>
   </div>
</body>
```
```css
.main-background {
  width: 100%;
  height: 500px;
  background-image: url(../img/shoes.jpg);
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
  padding: 1px;
  text-align: center;
  /* 해당 박스내의 요소들 가로방향 가운데 정렬 */
}

.main-title {
  color: white;
  font-size: 40px;
  margin-top: 100px;
}

.main-content {
  color: white;
}

.main-button {
  padding: 15px;
  font-size: 20px;
  background: white;
  border: none;
  border-radius: 5px;
  /* position: static; */
  /* 좌표 이동 안함 */

  /* position: fixed; */
  /* 현재화면 기준으로 좌표이동 고정된 효과
  화면 사이즈를 조정해도 기준좌표에 고정됨 */

  /* position: relative; */
  /* 현재 나를 기준으로 좌표이동 */

  position: absolute;
  /* 부모중에 position: relative; 가 적용된 부모기준으로
  좌표이동 */
  left: 0;
  right: 0;
  margin-left: auto;
  margin-right: auto;
  width: 150px;
  /* position: absolute; 적용된 박스의 가운데 정렬할때 사용 */
}

```
## [background 화면] position 겹치기 및 z-index
<img src="https://user-images.githubusercontent.com/36531420/139696452-6b0266a7-b816-4498-92c4-6a0a191e4890.png" title="배경" alt="back"></img><br/>
```html
<div class="main-background">
  <!-- 생략 -->
</div>
<div class="explain-box">
   <h4>How we design our shoes</h4>
   <p>
      Lorem ipsum dolor sit amet consectetur adipisicing elit. Quas cupiditate, aliquam ipsum esse
      magni vero ut deleniti aspernatur ea obcaecati corrupti nobis quidem beatae?
   </p>
</div>
```
```css
.main-button {
  /* 생략 */
  z-index: 5;
  /* 누가 앞에나올지 정함, 숫자가 높을수로 화면 앞으로나옴 */
}

.explain-box {
  width: 80%;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  padding: 20px;
  background-color: #eee;
  position: relative;
  top: -220px;
  z-index: 4;
}
```
## [background 화면] `box-sizing: border-box;` 설명
<img src="https://user-images.githubusercontent.com/36531420/139698919-eb947752-73d0-4f21-9c39-1dcb3682b039.png" title="배경" alt="back"></img><br/>
```html
<div class="explain-box">
   <h4>How we design our shoes</h4>
   <p>
     Lorem ipsum dolor sit amet consectetur adipisicing elit. Quas cupiditate, aliquam ipsum esse
     magni vero ut deleniti aspernatur ea obcaecati corrupti nobis quidem beatae?
   </p>
</div>
<br />
<div class="explain-box" style="padding: 50px">
   <h4>How we design our shoes</h4>
   <p>
     Lorem ipsum dolor sit amet consectetur adipisicing elit. Quas cupiditate, aliquam ipsum esse
     magni vero ut deleniti aspernatur ea obcaecati corrupti nobis quidem beatae?
   </p>
</div>
```
```css
.explain-box {
  width: 80%;
  max-width: 600px;
  /* width값을 %로 주었을때 최대사이즈를 지정할 수있음
  반응형 UI에 사용됨 */
  /* 생략 */
}
```
<img src="https://user-images.githubusercontent.com/36531420/139698926-890d1713-9d03-422f-8196-74ff53dae065.png" title="배경" alt="back"></img><br/>
```css
div {
  box-sizing: border-box;
  /* 위 예시에서 max-width값을 설정했는데도 padding값이 
  추가 적용된것은 border, padding를 포함한 값이 기준이
  아니라 안쪽에 content만 기준을 삼기때문에 일어난 현상
  기본적으로 box-sizing: border-box; 값을 주면
  border, padding까지 포함하여 인식함 */
}
```
## [form&input] 기본 설명
<img src="https://user-images.githubusercontent.com/36531420/139725680-b4d533c9-8891-4354-8639-183e07219156.png" title="배경" alt="back"></img><br/>
```html
<form>
   <input type="text" value="aaaa" name="age" class="text-input" />
   <input type="password" />
   <input type="date" />
   <!-- 여러가지 type의 input태그. value는 미리입력된값, name은 전송시 서버에서
   판별한 인식표 -->

   <input type="submit" />
   <button type="submit">전송</button>
   <!-- form 전송버튼의 형태들 -->

   <select>
      <option>fdgdf</option>
      <option>dfgdfg</option>
      <option>hhhh</option>
   </select>
   <textarea rows="10">sdsads</textarea>
   <!-- input외에 여러가지 입력폼들이 있음 -->
</form>
```
```css
/* 특정 type의 input태그만 적용시 */
input[type="text"] {
  padding: 10px;
  font-size: 20px;
  border: 1px solid red;
  border-radius: 5px;
}
```
## [form&input] 예제 만들어보기
<img src="https://user-images.githubusercontent.com/36531420/140722115-c2e224d3-7589-4c18-adc3-ce6b50d4d7df.png" title="배경" alt="back"></img><br/>
```html
<div class="form-background">
   <div class="form-white">
      <form>
         <div class="w-100">
            <h3>Contact Us</h3>
            <p>Your Email</p>
            <input class="form-input" type="email" placeholder="ddd@ddd.com" />
         </div>
         <div class="w-50">
            <p>First Name</p>
            <input class="form-input" type="text" />
         </div>
         <div class="w-50">
            <p>Last Name</p>
            <input class="form-input" type="text" />
         </div>
         <div style="clear: both"></div>
         <!-- float 효과 꺼주기 위해서 삽입 -->
         <div class="w-100">
            <p>Message</p>
            <textarea class="form-input"></textarea>
         </div>
         <div>
            <input id="sub" type="checkbox" />
            <label for="sub">Subscribe</label>
            <!-- input의 id와 label의 for를 맞춰주면 label을 눌러도 체크가
            되는 효과가 있음 -->
            <button class="yellow-button">SEND</button>
         </div>
      </form>
   </div>
</div>
```
```css
.form-background {
  background-color: black;
  padding: 30px;
}

.form-white {
  background-color: white;
  padding: 30px;
  width: 80%;
  max-width: 600px;
  margin: auto;
  /* 가운데 정렬, width값만 지정되있기때문에
  양 옆으로만 마진 적용 */
}

.form-input {
  padding: 10px;
  font-size: 20px;
  border: 1px solid black;
  border-radius: 5px;
  width: 100%;
  box-sizing: border-box;
  /* input 태그가 가지고있는 기본 속성값으로인해
  width값 100%를 주면 옆으로 조금 튀어나감
  box-sizing: border-box;를 주어 border까지
  영역으로 인식하여 딱 100%를 맞춰줌 */
}

/* 보통 이렇게 맨앞부분에 이렇게 선언하고 씀 */
div,
input,
textarea {
  box-sizing: border-box;
}

.w-100 {
  width: 100%;
  padding: 10px;
}

.w-50 {
  width: 50%;
  float: left;
  padding: 10px;
}

.yellow-button {
  padding: 10px;
}

```
## [table] table 기본설명
<img src="https://user-images.githubusercontent.com/36531420/140726853-d1862746-7378-4cce-b3c5-52fd54647915.png
" title="배경" alt="back"></img>
<img src="https://user-images.githubusercontent.com/36531420/140726856-3e27f5f4-7c18-4dd5-9576-b0dd3df0c7a9.png" title="배경" alt="back"></img>
셀 간의 간격은 `border-collapse: collapse;` 속성으로
없앨수있음
```html
<div>
   <table>
      <!-- thead, tbody 단지 구분을 위한 태그, 기능X -->
      <thead>
         <tr>
            <th>
               <p>ddddd</p>
               <p>fffff</p>
            </th>
            <td style="vertical-align: top">2</td>
            <!-- 테이블 셀 내에서 상하정렬할 땐 vertical-align 
            top, bottom, middle 만 사용가능
            display : inline 혹은 inline-block 의 박스들에선
            좀 더 다양한 속성으로 vertical-align 사용가능 -->
            <td>3</td>
         </tr>
      </thead>
      <tbody>
         <tr>
            <!-- th는 글씨가 좀더 찐해짐 -->
            <th>1</th>
            <td>2</td>
            <td>3</td>
         </tr>
      </tbody>
   </table>
</div>
```
```css
table {
  border-collapse: collapse;
  /* 태그들 간에 간격 제거 */
}

td,
th {
  border: 1px solid black;
}

```
## [table] cart 예제, `nth-child`, `colspan`
<img src="https://user-images.githubusercontent.com/36531420/140776161-1820634e-f463-4fb9-b056-399b1009e453.png" title="배경" alt="back"></img><br/>
```html
<div class="cart-background">
   <h3>Your Shopping Cart</h3>
   <table class="cart-table">
      <thead>
         <tr>
            <th></th>
            <th>Item</th>
            <th>Amount</th>
            <th>Price</th>
            <th>Total</th>
         </tr>
      </thead>
      <tbody>
         <tr>
            <td>
               <img src="img/item1.png" alt="신발" width="50px" />
            </td>
            <td>카메라</td>
            <td>1</td>
            <td>2</td>
            <td>3</td>
         </tr>
         <tr>
            <!-- colspan은 쉽게 말해 병합같은거 아래 예는
            5칸을 하나로 하겠단의미 -->
            <td colspan="5" style="text-align: right">총가격 : 7000</td>
         </tr>
      </tbody>
   </table>
</div>
```
```css
.cart-background {
  width: 100%;
  background-color: #c2d3de;
  padding: 30px;
}

.cart-table {
  width: 100%;
  max-width: 700px;
  margin: auto;
  background: white;
  border-radius: 10px;
}

.cart-table td,
.cart-table th {
  padding: 15px;
  border-bottom: 1px solid #c2d3de;
}
.cart-table thead th:nth-child(2) {
  text-align: left;
}

/* cart-table밑에 th중 두번째에 적용 */
.cart-table th:nth-child(2) {
  width: 200px;
  /* 테이블 특성상 같은 열에 있는 셀들까지 같이 적용됨!!! */
}

```
<img src="https://user-images.githubusercontent.com/36531420/140776158-a23e9b3a-be3c-44d5-b5b0-c1d3abf98ab4.png" title="배경" alt="back"></img><br/>

## [table] cart 예제, pseudo-class
- 상태별 스타일 지정  
 <img src="https://user-images.githubusercontent.com/36531420/140902000-224063e9-3c6f-41e7-8cb6-e522761b207c.png" title="배경" alt="back"></img><br/>
```html
<button class="btn">구매하기</button>
<a href="#" class="custom-link">링크</a>
```
```css
.btn {
  padding: 15px;
  font-size: 20px;
  border: none;
  border-radius: 10px;
  background-color: coral;
  color: white;
  cursor: pointer;
}

/* hover => focus => active
순서가 중요 */
.btn:hover {
  background-color: chocolate;
}

/* 커서가 가리키고 있을때
input만 커서가 있는게 아님 */
.btn:focus {
  background-color: gray;
}

/* 클릭을 한 상태 */
.btn:active {
  background-color: brown;
}

.custom-link {
  text-decoration: none;
}

/* 방문전 링크 스타일 설정시 */
.custom-link:link {
  color: violet;
}

/* 방문후 링크 스타일 설정시 */
.custom-link:visited {
  color: black;
}

```
## class 작명법, `OOCSS`, `BEM 룰`
```
근데 지금 설명한 OOCSS 클래스 작성방식, BEM 작명방식 이런건 

html css 파일이 크고 방대할 때 장점을 보이는 것이기 때문에 

요즘 React, Vue를 이용해서 웹앱을 만들 때는 크게 유용하진 않습니다.

React 이런 곳에선 html 페이지 단위가 아니라 작은 컴포넌트 단위로 개발하게 되며

class 중복되어도 컴포넌트끼리 스타일이 간섭되지 않게 코드를 짤 수 있습니다.

대표적으로 React 안에서 styled-components 라이브러리를 쓰면 그런게 가능합니다. 

그래서 요즘은 BEM 이런거 깊게 익힐 필요는 없고 여기서 설명하는 것 까지만 아셔도 충분합니다. 
```

## 폰트 넣는법, `ttf`, `woff`, `안티앨리어싱`

```css
/* 폰트 설정시 css파일 최상단에 작성해야함
ttf 방식 => 내 프로그램 내에 설치하여 적용하는방식
용량이 커서 많이 적용하면 안좋음
woff 방식 => 웹폰트 방식 용량이 적어 이걸 쓰는걸 추천 */
@font-face {
  font-family: "이쁜폰트";
  src: url(../font/NanumSquareR.ttf);
}

/* 볼드체를 따로 추가해줌, 볼드체 추가없이 굵기를 키우면
자연스럽지 않을수있기때문 */
@font-face {
  font-family: "이쁜폰트";
  font-weight: 800;
  /* 800이 되면 자동 적용된다는 의미 */
  src: url(../font/NanumSquareB.woff);
}

body {
  margin: 0px;
  font-family: "이쁜폰트", "gulim", "dotum", "arial";
  /* 폰트를 설정할때, 폰트가 내 컴퓨터에 설치가 안되어
  있던가 에러가 나서 적용 안될때 순차적으로 적용됨 */
}

```

### - 안티앨리어싱 `transform : rotate(0.04deg); `
폰트마다 다를지만 어떤 폰트들은 확대시 깨지는 문제가 있음 특히 원도우에서
그래서 글자를 아주 살짝 돌려주면 좀 더 부드러워질수가 있음
문제가 있을시 사용하면 좋은 방법

## [flex] 기본 설명
### 기본 상태
<img src="https://user-images.githubusercontent.com/36531420/141198820-2dd2136d-d4f9-445a-b450-24353d91c82d.png" title="배경" alt="back"></img><br/>
```html
<div class="flex-container">
   <div class="flex-item">1</div>
   <div class="flex-item">2</div>
   <div class="flex-item">3</div>
</div>
```
```css
.flex-container {
  background-color: greenyellow;
  height: 400px;
}

.flex-item {
  width: 100px;
  height: 100px;
  background-color: gray;
  margin: 5px;
}

```
### [flex] 적용
<img src="https://user-images.githubusercontent.com/36531420/141199229-80841241-2baf-4534-b9b2-09716278fd1a.png" title="배경" alt="back"></img><br/>
```css
.flex-container {
  /* 기본적으로 가로 배치가 됨 */
  display: flex;
  /* 생략 */
}
```
### [flex] `justify-content`
<img src="https://user-images.githubusercontent.com/36531420/141199899-4dd45f67-962d-4f60-b5b8-3c3f6e64cdb2.png" title="배경" alt="back"></img><br/>
- flex가 적용된 box 내의 box들을 가로 방향으로 정렬할때
```css
.flex-container {
  display: flex;
  justify-content: center;
}
```
### [flex] `flex-direction`
<img src="https://user-images.githubusercontent.com/36531420/141198820-2dd2136d-d4f9-445a-b450-24353d91c82d.png" title="배경" alt="back"></img><br/>
- flex가 적용된 box의 기본 배치 방향이 가로인데 배치 방향을 세로로 바꿀때, => 그에 따라 `justify-content`,`align-items` 정렬 방향이 바뀔수있음
```css
.flex-container {
  display: flex;
  flex-direction: column;
}
```
### [flex] `flex-wrap`
<img src="https://user-images.githubusercontent.com/36531420/141201264-af4bced4-6c21-4a53-8cf2-62344d1737dc.png" title="배경" alt="back"></img><br/>
- flex가 적용된 box는 기본적으로 내부 요소들의 크기를 늘려도 아래로 넘어가지 않는 선에서 최대화가 진행되는데 `flex-wrap: wrap;`으로 설정하면 바꿀수있음
```css
.flex-container {
  display: flex;
  flex-wrap: wrap;
}
```

### [flex] `align-items`
<img src="https://user-images.githubusercontent.com/36531420/141202086-c97e338c-2550-4222-942e-91e247776efc.png" title="배경" alt="back"></img><br/>
- flex가 적용된 box의 상하 정렬시 사용
```css
.flex-container {
  display: flex;
  align-items: center;
}
```
### [flex] `flex-grow`
<img src="https://user-images.githubusercontent.com/36531420/141202852-defc7156-1d26-492e-93bd-804c1adbe6e0.png" title="배경" alt="back"></img><br/>
- flex가 적용된 box내의 요소들의 영역 비율(기본적으로 가로방향), `flex-grow`를 설정한 요소들끼리의 비율을 의미하며 설정이 안되 요소들은 자기 기본값을 유지
```html
<div class="flex-container">
   <div class="flex-item">1</div>
   <div class="flex-item" style="flex-grow: 1">2</div>
   <div class="flex-item">3</div>
   <div class="flex-item">4</div>
</div>
```

## head 태그에 들어갈 내용 정리
### 2. 스타일 태그
```html
<head>
  <style>
    .button {
      color : red;
    }
  </style>
</head>
```
CSS 파일을 만들기 귀찮으면 <style> 태그를 열어서 CSS를 작성하기도 합니다.<br/>
CSS 파일과 유사하게 동작합니다.<br/>
<body> 안에 넣어도 동작하는데 html 파일안의 코드는 위에 있을 수록 먼저 읽기 때문에<br/>
<body>태그 맨 밑 같은 곳에 두면 사이트 로딩시 스타일이 잠깐 깨질 수 있습니다.<br/>
그래서 넣을거면 <head>에 넣는 사람이 많습니다.<br/>

### 4. 여러가지 meta 태그
```html
<head>
  <meta charset="UTF-8">
  <meta name="description" content="자바스크립트 인강 전문 코딩애플입니다.">
  <meta name="keywords" content="HTML,CSS,JavaScript,자바스크립트,코딩">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```
1. 사이트의 인코딩 형식을 지정할 때 charset="UTF-8" 이라고 속성을 적을 수 있습니다.<br/>
2. 사이트의 검색 결과 화면에 뜨는 글귀를 수정하고 싶으면 이런 속성들을 추가할 수 있습니다. name="description" content="어쩌구"<br/>
description은 구글 검색시 파란 제목으로 뜨는 글귀,<br/>
keywords는 검색에 도움을 주는 키워드 등입니다.<br/>
(이런건 온라인 마케팅 하는 사람들이 잘 압니다)<br/>

3. 사이트 초기 zoom 레벨이나 폭을 지정해주려면 name="viewport" 라는 속성을 부여하시면 됩니다.<br/>
width=device-width는 모바일 기기의 실제 폭으로 렌더링 해주세요 라는 뜻입니다.<br/>
요즘 스마트폰 가로 해상도가 1920px을 넘어가는 폰들이 많죠.<br/>
그럼 이것만 보고 1920px 에 해당하는 페이지를 띄워줄 수는 없겠죠?<br/>
그래서 실제 접속시 스마트폰 기기의 실제 가로폭을 보고 렌더링하라고 명령하는 부분이라고 보시면 됩니다.<br/>
initial-scale=1 이 부분은 접속시의 화면 줌레벨 설정입니다.<br/>
그래서 반응형 웹을 만들 때 저 meta 태그를 복붙하시고 시작하시면 되겠습니다.<br/>

## 단위와 반응형 UI
### - 웹에서 쓰는 단위
```css
.box {
  width : 16px; /* 기본 px 단위 */
  width : 1.5rem; /* html태그 혹은 기본 폰트사이즈의 1.5배 */
  width : 2em; /* 내 폰트사이즈 혹은 상위요소 폰트사이즈의 2배 */
  width : 50vw; /* 브라우저(viewport) 화면 폭의 50% */
  width : 50vh; /* 브라우저(viewport) 화면 높이의 50% */
}
```

### - 반응형 UI 사용하기, `media query`
```html
<head>
   <!-- 생략 -->
   <!-- 반응형 UI를 하기위해 추가해줌 -->
   <meta name="viewport" content="width=device-width, initial-scale=1.0" />
</head>
```
```css
/* 반응형 UI를 위한 코드 */

/*보통 맨 밑에 작성한다 */
@media screen and (max-width: 1200px) {
  /* 1200px보다 작을때 밑에 코드를 [추가]하라는 의미 */
  /* 기존에 적용된 속성이 있으면 밑에 값으로 바뀜(우선 적용) */
  .main-title {
    font-size: 30px;
  }
}

/* 여러개 작성 가능 */
@media screen and (max-width: 768px) {
  /* 768px 보다 작을때부터는 이 코드가 적용됨 */
  .main-title {
    font-size: 20px;
  }
}

```
#### - 권장 Breakpoint
**1200px** / 992px / **768px** / 576px

## 반응형 UI 예시
### - pc버전(보통 pc버전 먼저 작성한다)
<img src="https://user-images.githubusercontent.com/36531420/141381963-ff90a676-402a-4e35-a43d-a4e53777fd0e.png" title="배경" alt="back"></img><br/>
```html
<div class="product-container">
   <div>
      <h4>Fast Shipping</h4>
      <p>Lorem isum</p>
   </div>
   <div>
      <h4>Fast Shipping</h4>
      <p>Lorem isum</p>
   </div>
   <div>
      <h4>Fast Shipping</h4>
      <p>Lorem isum</p>
   </div>
   <div>
      <h4>Fast Shipping</h4>
      <p>Lorem isum</p>
   </div>
   <div style="float: none; clear: both"></div>
   <!-- float 꺼주기 위해서 -->
</div>
```
```css
/* 반응형 UI pc버전 */
/* 보통 pc버전을 먼저 만들고 시작한다 */
.product-container {
  width: 80%;
  max-width: 1000px;
  margin: auto;
  margin-top: 50px;
  margin-bottom: 50px;
}

.product-container div {
  float: left;
  width: 25%;
  text-align: center;
}
```
### - 태블릿 버전
<img src="https://user-images.githubusercontent.com/36531420/141381966-8e205082-f322-4b61-b498-052fca10399b.png" title="배경" alt="back"></img><br/>
```css
/* 태플릿 버전 */
@media screen and (max-width: 1200px) {
  .product-container {
    max-width: 700px;
  }

  .product-container div {
    width: 50%;
  }
}
```
### - 모바일 버전
<img src="
https://user-images.githubusercontent.com/36531420/141381968-f00f9f40-d3d4-463d-b18c-ddf38387feb7.png" title="배경" alt="back"></img><br/>
```css
/* 모바일 버전 */
@media screen and (max-width: 768px) {
  .product-container div {
    width: 100%;
  }
}
```

## 익스플로러 호환성 해결법
### css파일 조건부 적용법
- head 태그에 작성해서 사용하며
  아래 코드의 의미는
  버전9 미만부터 적용하라는 의미
```html
<!--[if lt IE 9]>
  <link rel="stylesheet" type="text/css" href="css/ie8.css" />
<![endif]-->
```

## Font Awesome(라이브러리) 아이콘 넣기
<img src="https://user-images.githubusercontent.com/36531420/141388394-6481cc8e-3d49-4665-8dd0-23297ae7024c.png" title="배경" alt="back"></img><br/>
### `cdn`방식과 `직접다운`방식 => 둘 중 하나 선택해서 사용하면됨
#### - `cdn`방식
```html
    <!-- fontawesome cdn 방식 -->
    <!-- 장점은 적용이 쉽다 => 아래코드만 복붙하면 사용이 가능하다 -->
    <!-- 단점은 해당 서버가 불능시 사용불가 => 불안함 -->
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta2/css/all.min.css"
      integrity="sha512-YWzhKL2whUzgiheMoBFwW8CKV4qpHQAEuvilg9FAn5VJUDwKZZxkJNuGM4XkWuk94WCrrwslk8yWNGmY1EduTA=="
      crossorigin="anonymous"
      referrerpolicy="no-referrer"
    />
```
#### - `직접다운`방식
```html
    <!-- 직접 파일을 다운로드해서 사용하는 방식 -->
    <!-- 장점은 cdn 방식보다 불능에대해서 안전하다 -->
    <!-- 단점은 직접 가지고있다보니 무겁다 -->
    <link rel="stylesheet" href="fontawesome/css/all.min.css" />
```
### 아이콘 적용 예시
```html
<div class="product-container">
   <div>
      <!-- fontawesome에서 가져온 아이콘 -->
      <!-- 이미지가 아니고 font!! 즉 font-size같은 속성 사용가능 -->
      <!-- fa-3x같은 지정된 class명으로 크기 조절도 가능 -->
      <i class="fas fa-shopping-cart fa-3x"></i>
      <h4>Fast Shipping</h4>
      <p>Lorem isum</p>
   </div>
<!-- 생략 -->
</div>
```
```css
/* 직접 태그에 css 적용 가능 */
.product-container i {
  background-color: burlywood;
  width: 100px;
  height: 100px;
  border-radius: 50px;
  padding-top: 25px;
  box-sizing: border-box;
  color: blueviolet;
  /* fontawesome에서 가져온 아이콘은 */
  /* font이기때문에 color 속성 사용가능 */
}
```

## `transition` 애니메이션 효과주기
<img src="https://user-images.githubusercontent.com/36531420/141660120-2a7155c4-7d95-4e0d-83f6-238aecb3df28.png" title="배경" alt="back"></img><br/>
<img src="https://user-images.githubusercontent.com/36531420/141660121-38a29c6a-ecae-4149-84ab-8613dfb64a5b.png" title="배경" alt="back"></img><br/>
```html
<div class="shop-bg">
   <div class="shop-container">
      <div class="shop-item">
         <!-- 밑에 overlay박스에서 absolute적용하기위해 부모에 relative설정하기 -->
         <div style="position: relative">
            <div class="overlay">
               <!-- 반투명하게 덮어질 box, 붕띄어서 겹쳐지는 효과를 보기위해
                    position: absolute을 적용 -->
            </div>
            <img src="/img/product1-1.jpg" alt="" />
         </div>
      </div>
      <div class="shop-item"><img src="img/product2.jpg" alt="" /></div>
      <div class="shop-item"><img src="img/product3.jpg" alt="" /></div>
   </div>
</div>
```

```css
.shop-bg {
  background-color: #eee;
  padding: 20px;
}

.shop-container {
  /* 박스들을 가로배치하기위해 flex설정 */
  display: flex;
  width: 90%;
  margin: auto;
}

.shop-item {
  width: 33%;
  padding: 10px;
}

.overlay {
  position: absolute;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  /* transition: all 1s; (위 속성전체중 아무거나 변화를 감지하며 동작하라는 의미)*/
  transition: opacity 1s;
  /* opacity라는 속성이 변하면 1초동안 변화를 하라는 의미 */
}

.overlay:hover {
  /* 마우스를 갖다대면 0=>1까지 1초동안 변함 */
  opacity: 1;
  /* 1은 불투명도 100%를 의미 */
}

.shop-item img {
  width: 100%;
  display: block;
}
```
### 아래서 올라오는 애니메이션효과
<img src="https://user-images.githubusercontent.com/36531420/141660972-5199297d-9d11-456d-a570-f79bbfc39299.png" title="배경" alt="back"></img><br/>
- 이번 예제는 `html`과 `css`만으로만 작성하였지만 `자바스크립트`를 이용하여 애니메이션의 트리거를 설정할수있다.
```html
<div class="shop-bg">
   <div class="shop-container">
      <div class="shop-item">
         <div style="position: relative">
            <div class="overlay-wrap">
               <div class="overlay-black">
                  <span style="color: white">$80</span>
               </div>
            </div>
            <img src="/img/product1-1.jpg" alt="" />
         </div>
      </div>
      <div class="shop-item"><img src="img/product2.jpg" alt="" /></div>
      <div class="shop-item"><img src="img/product3.jpg" alt="" /></div>
   </div>
</div>
```
```css
.overlay-wrap {
  position: absolute;
  width: 100%;
  height: 100%;
  overflow: hidden;
  /* 영역 넘어가는거 숨겨진다는 의미 */
}

.overlay-black {
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.3);
  margin-top: 100%;
  transition: all 1s;
}

.overlay-wrap:hover .overlay-black {
  margin-top: 50%;
}
```