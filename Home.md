Welcome to the bdsx wiki!

# JS API Reference
## setOnErrorListener
```ts
/**
* Catch global errors
* default error printing is disabled if cb returns false
*/
function setOnErrorListener(cb:(err:Error)=>void|boolean): void;
```
## NativeFile
```ts
/**
* Native file, It will open file with CreateFile WinAPI function
* Must be closed
*/
class NativeFile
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
    readBuffer(offset:number, size:number, callback:(error:number, buffer:Uint8Array)=>void):void;
    /**
    * Read as string
    * @param offset position from begin of file
    * @param size reading size
    * @param callback callback, error is zero if succeeded
    */
    readUtf8(offset:number, size:number, callback:(error:number, buffer:string, bytes:number)=>void):void;
    /**
    * Write file
    * @param offset position from begin of file
    * @param buffer buffer for writing
    * @param callback callback, error is zero if succeeded
    */
    writeBuffer(offset:number, buffer:ArrayBuffer|ArrayBufferView|DataView, callback:(error:number, bytes:number)=>void):void;
    /**
    * Write file
    * @param offset position from begin of file
    * @param buffer buffer for writing
    * @param callback callback, error is zero if succeeded
    */
    writeUtf8(offset:number, buffer:string, callback:(error:number, bytes:number)=>void):void;
    close():void;

    static readonly WRITE:number;
    static readonly READ:number;
    static readonly CREATE_NEW:number;
    static readonly CREATE_ALWAYS:number;
    static readonly OPEN_EXISTING:number;
    static readonly OPEN_ALWAYS:number;
}
```
## namespace netevent
```ts
/**
* Maybe you cannot find any documents about the parsed packet structure
* You need to discover it self!
*/
function before<ID extends PacketId>(id:ID):CapsuledEvent<BeforeListener<ID>>;
/**
* Maybe you cannot find any documents about the parsed packet structure
* You need to discover it self!
*/
function after<ID extends PacketId>(id:ID):CapsuledEvent<AfterListener<ID>>;
const close:CapsuledEvent<(networkIdentifier:string)=>void>;
```
T: function that returns boolean or void
## krevent.CapsuledEvent
interface CapsuledEvent<T> {
    isEmpty(): boolean;
    on(listener: T): void;
    onBefore(listener: T, needle: T): void;
    onAfter(listener: T, needle: T): void;
    remove(listener: T): boolean;
}
## NativePointer
```ts
/**
* for access native pointer
*/
class NativePointer
{
    clone():NativePointer;

    setAddress(lowBits: number, highBits: number): void;
    getAddressHigh():number;
    getAddressLow():number;
    move(lowBits: number, highBits?: number): void;

    /**
     * allocate native memory, It needs to free
     */
    alloc(size: number):void;
    /**
     * free native memory
     */
    free():void;

    readUint8(): number;
    readUint16(): number;
    readUint32(): number;
    readInt8(): number;
    readInt16(): number;
    readInt32(): number;
    readPointer(): NativePointer;
    writeUint8(value: number):void;
    writeUint16(value: number):void;
    writeUint32(value: number):void;
    writeInt8(value: number):void;
    writeInt16(value: number):void;
    writeInt32(value: number):void;
    writePointer(value: NativePointer): void;

    /**
    * read C++ std::string
    */
    readCxxString(): string;

    /**
    * write C++ std::string
    * Need to target pointer to string
    * It will call string::assign method to pointer
    */
    writeCxxString(str:string): void;

    /**
    * read UTF16 string
    * @param bytes if it's not provided, It will read until reach null character
    */
    readUtf16(bytes?: number): string;

    /**
    * write UTF16 string
    */
    writeUtf16(text: string): void;

    /**
    * read UTF8 string
    * @param bytes if it's not provided, It will read until reach null character
    */
    readUtf8(bytes?: number): string;

    /**
    * write UTF8 string
    */
    writeUtf8(text: string): void;

    readBuffer(bytes: number): Uint8Array;
    writeBuffer(buffer: Bufferable): void;
}

enum PacketId;
```
## fs
```ts
namespace fs
{
    function writeFileSync(path: string, content: string): Promise<void>;
    function readFileSync(path: string): Promise<string>;
    function writeFile(path: string, content: string): Promise<void>;
    function readFile(path: string): Promise<string>;

    /**
    *  Current working directory
    */
    cwd(): string;

    /**
    *  Change directory
    */
    chdir(dir:string): void;
}
```
## Watcher
```ts
/**
* Watch directory changes
*/
export class Watcher {
    constructor(path:string, subtree?:boolean);
    setOnCreated(func: (name: string) => void): void;
    setOnDeleted(func: (name: string) => void): void;
    setOnModified(func: (name: string) => void): void;
    setOnRenamed(func: (oldname: string, newname: string) => void): void;
}
```
* Example
```ts
import {Watcher} from 'bdsx';
const watcher = new Watcher(".");
watcher.setOnCreated(name=>console.log(`${name} created`));
watcher.setOnDeleted(name=>console.log(`${name} deleted`));
watcher.setOnModified(name=>console.log(`${name} modified`));
watcher.setOnRenamed(name=>console.log(`${name} renamed`));
```
## NativeModule
```ts

/**
 * Load external DLL
 * You can call native functions by name
 */
export class NativeModule
{
    constructor(moduleName:string);
    get(name:string):NativeFunction|null;
}

```
* Example
```ts
import { NativeModule } from "bdsx/native";
const kernel32 = new NativeModule("Kernel32.dll");
const user32 = new NativeModule("User32.dll");
const GetConsoleWindow = kernel32.get("GetConsoleWindow");
const SetWindowText = user32.get("SetWindowTextW");
const wnd = GetConsoleWindow!();
SetWindowText!(wnd, "BDSX Window!!!");
```