*  **HTTP 요청은 기본적으로 Cross-Site HTTP Requests가 가능하다.**<br>
<img>태그로 다른 도메인의 이미지를 요청하거나 <link> 태그로 다른 도메인의 CSS를 가져오거나 등등은 가능하다.<br>
=> same-origin<br>
**but** 자바스크립트로 다른 도메인 요청은 허용하지않는다 (ex) ajax 등등    => cross-origin<br>

* **cross-origin 이슈를 처리하기 위한 3가 방식**
  * CORS
  * 브라우저 자체적으로 플러그인 설치
  * JSONP 방

1. **CORS(Cross-Origin Resource Sharing)**<br>
웹 브라우저에서 다른 도메인 서버와 통신하기 위한 방식을 표준화한 스팩<br>
외부 도메인으로부터 요청이 들어왔을때 cross-origin 이슈를 해결하기위해선 요청을 받는쪽 즉 응답해주는 서버에서 몇가지 응답헤더를 설정해줘야한다 
   1. **access-control-allow-origin**
       1. `access-control-allow-origin: *`<br>
이 헤더값을 *로 주게되면 모든 도메인의 요청을 허용한다는 의미가된다. 가장 간단한 cross-origin 이슈 핸들링 방법이다
       2. `access-control-allow-origin: http://sports.named.com`<br>
이 헤더값에 특정 도메인을 넣어주게되면 해당 도메인의 요청은 허용이 된다는 의미 
   2. **access-control-allow-methods**
       1. `access-control-allow-methods: GET, POST, PUT, DELETE, OPTION`<br>
이 헤더는 지정해주지않으면 GET, POST만 요청이가능하고 지정해주게됨면 지정된 method만 요청 할 수있다.
       2. `OPTION`
이 값은 preflight request(사전요청)과 관련이 있는데 클라이언트(브라우저)에서 요청을 할때 요청하려는 url이 외부 도메인이라면 브라우저는 OPTION 메서드로 요청을 미리 날려보거 요청권한을 확인하고 나서 본 요청을 하기된다.<br>
단, preflight 요청은 서버쪽에 처리 할 수있는 기능이 추가로 필요하다.

2. **JSONP(JSON with padding)**<br>
cross-origin 이슈가 발생했을때 CORS 방식을 사용할수없는 상황이 있는데(익스플로러9 버전이하) 이때 유일하게 해당 이슈를 **우회할수있는** 방법이 JSONP 방식이다. <U>HTML의 <script>태그로 요청되는 호출에는 cross-origin 정책이 적용되지 않는점을 이용한 우회 방법.</U>
    1. 클라이언트쪽 설정<br>
    `<script type="text/javascript" src="외부도메인?callback=myfunc"></script>`
        1. 미리 myfunc라는 함수를 정의<br>
        ```
        <script>
          function myfunc(data) {
            console.log(data)
          }
        </script>
        ```
        2. <script> 태그는 src에 설정된 주소로 호출한 결과로 javascript를 불러오고 해당 코드는 요청할때 url에 파라미터로 보낸 
           callback 이라는 변수에 들어있는 값을 함수명으로 가지는 함수가 리턴.<br>
           위에 <script>가 실행이되면<br>
           => myfunc({data}) 실제 필요로하는 데이터는 함수의 인자로 들어가있는 객체이다  <br>
    2. 서버쪽 설정<br>
    서버쪽에서는 요청이 들어오면 파라미터로 전달된 callback이라는 변수의 값을 체크하고 해당값을 함수명으로 가지는 함수를 반환을 해주 
    게되는데 반환을 해줄때 인자로 필요로하는 데이터를 넣어서 문자열형태로 보내줌 ex) `"myfunc({data})"` 

    3. **JSONP ≒ jquery**<br>
    JSONP는 <script>태그를 사용하는거지만 실제로 가장 많이 쓰는 방법은 jquery를 통해 ajax 쓰듯이 사용하는 방법이 제일 흔함<br>
    또한 fetch 나 axios를 통해서는 불가능하기때문에 jsonp는 jquery라 밀접한 관계가 형성되어있음

    4. react 내에서 jsonp 사용하기
         1. 함수 정의
         ```
         let funcScript = document.createElement("script");
         funcScript.text = function myfunc(data) {
             console.log("data", data)
         }
         document.getElementsByTagName('body')[0].appendChild(funcScript);
         ```
         2. <script>를 통해 요청
         ```
         let script = document.createElement("script");
         script.type = "text/javascript";
         script.src = url + 'portal_api/get_banner.php' + '?callback=myfunc';
         document.getElementsByTagName('body')[0].appendChild(script);
         ```
