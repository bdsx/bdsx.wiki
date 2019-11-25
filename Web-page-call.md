### Reference
```ts
export function wget(url:string):Promise<string>;
```

### Example
```ts
wget('https://www.naver.com').then(data=>{
    console.log(data);
});
```