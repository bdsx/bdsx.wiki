get HTTP/HTTPS pages as string

```ts
import { wget } from 'bdsx';

(async()=>{
    const result = await wget("http://echo.jsontest.com/foo/bar");
    console.log(result); // {"foo": "bar"}
})();
```