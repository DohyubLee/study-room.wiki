## next js란?
- React
- Routing (next 자체적으로 제공)
- SSR

=> 들이 포함된 프레임워크

- Link 사용하기

사용예)
```
export default index;

import Link from 'next/link';

const Index = () => (
    <div>
        <Link href="/about">
            <a>About Page</a>
        </Link>
        <p>Hello Next</p>
    </div>
)
```
Link를 사용하게 되면 서버 요청없이 브라우저 안에서 라우팅이 동작, 네트워크 탭을 확인하면 요청이 없는걸 볼수있다<br>
=> 클라이언트 사이드 라우팅

- getInitialProps 라이프 사이클

사용예)
```
static async getInitialProps(context) {
        return req
            ? { from: 'server' } // 서버에서 실행 할 시
            : { from: 'client '} // 클라이언트에서 실행 할 시
        return {}
    }
```
인자로 전달되는 context라는 객체는<br>
pathname, query, asPath <br>
req, res, err (서버쪽에서만 인자값이 전달)<br>
기본적으로 6개가 있으며