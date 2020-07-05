## Deprecated
It's deprecated, Please use node.js instead

##

get HTTP/HTTPS pages as a string

```ts
import { wget } from 'bdsx';

(async()=>{
    const result = await wget("http://echo.jsontest.com/foo/bar");
    console.log(result); // {"foo": "bar"}
})();
```