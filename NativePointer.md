### NativePointer

Accessing native address with JS.  
It's unsafe functions.  
It has similar methods with PMMP's BinaryStream  
[PMMP's-BinaryStream-vs-bdsx's-NativePointer](https://github.com/karikera/bdsx/wiki/PMMP's-BinaryStream-vs-bdsx's-NativePointer)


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