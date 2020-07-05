## Deprecated
It's deprecated, Please use node.js instead

## File
```ts
/**
* Native file, It will open file with CreateFile WinAPI function
* Must be closed
*/
class File
{
    /**
    * @param path file path
    * @param access bit flags, NativeFile.WRITE or NativeFile.READ
    * @param creation NativeFile.CREATE_NEW or NativeFile.CREATE_ALWAYS or NativeFile.OPEN_EXISTING or NativFile.OPEN_ALWAYS
    */
    constructor(path:string, access:number, creation:number);
    /**
    * NativeFile must be closed after used
    */
    close(): void;
    /**
    * Read as buffer
    * @param offset position from begin of file
    * @param size reading size
    * @param callback callback, error is zero if succeeded
    */
    readBuffer(offset:number, size:number, callback:(error:Error|null, buffer:Uint8Array)=>void):Promise<Uint8Array>;
    /**
    * Read as string
    * @param offset position from begin of file
    * @param size reading size
    * @param callback callback, error is zero if succeeded
    */
    readUtf8(offset:number, size:number, callback?:(error:Error|null, buffer:string, bytes:number)=>void):Promise<string>;
    /**
    * Write file
    * @param offset position from begin of file
    * @param buffer buffer for writing
    * @param callback callback, error is zero if succeeded
    */
    writeBuffer(offset:number, buffer:ArrayBuffer|ArrayBufferView|DataView, callback?:(error:Error|null, bytes:number)=>void):Promise<number>;
    /**
    * Write file
    * @param offset position from begin of file
    * @param buffer buffer for writing
    * @param callback callback, error is zero if succeeded
    */
    writeUtf8(offset:number, buffer:string, callback?:(error:Error|null, bytes:number)=>void):Promise<number>;
    close():void;

    static readonly WRITE:number;
    static readonly READ:number;
    static readonly CREATE_NEW:number;
    static readonly CREATE_ALWAYS:number;
    static readonly OPEN_EXISTING:number;
    static readonly OPEN_ALWAYS:number;
}
```

## Example
```ts

const file = new File("foobar.txt");
file.read(0, 1024).then(data=>{
    console.log(data);
});

```