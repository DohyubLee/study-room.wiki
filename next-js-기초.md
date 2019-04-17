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
