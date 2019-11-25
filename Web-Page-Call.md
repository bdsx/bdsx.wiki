### Reference
```ts
export function wget(url:string):Promise<string>;
```

### Example
```ts
import {wget} from 'bdsx';
wget('https://www.naver.com').then(data=>{
    console.log(data);
});
```