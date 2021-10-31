
## CSS 적용 우선순위
    1. style 속성 직접 적용 
    2. id 선택자
    3. class 선택자
    4. 태그

## 태그 기본 정렬
### `<img />` 태그 가운데 정렬
```
{
  width: 100px;
  display: block;
  margin-left: auto;
  margin-right: auto;
}
```

### 기본 layout 구조
<img src="https://user-images.githubusercontent.com/36531420/139576865-044be408-12f9-4bd4-879e-536b362a92cd.png" title="레이아웃" alt="layout"></img><br/>
```
// HTML 코드
<div class="container">
   <div class="header">header</div>
   <div class="left-menu">left-menu</div>
   <div class="right">right</div>
   <div class="footer">footer</div>
</div>
```
```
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
