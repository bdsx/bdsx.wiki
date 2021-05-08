PMMP implements almost packet protocols.  
It's helpful. When parsing raw packets.  
[https://github.com/pmmp/PocketMine-MP/tree/stable/src/pocketmine/network/mcpe/protocol](https://github.com/pmmp/PocketMine-MP/tree/stable/src/pocketmine/network/mcpe/protocol)


| function         |       PMMP       |    bdsx    |   |
|------------------|------------------|------------|---|
| 1 byte / boolean | getBool           | readBoolean | |
| 1 byte / signed   | ❌              | readInt8    | |
| 1 byte / unsigned | getByte          | readUint8  | |
| 2 bytes / signed  | getSignedLShort  | readInt16  | |
| 2 bytes / unsigned| getLShort        | readUint16 | |
| 4 bytes / signed  | getInt           | readInt32   | |
| 4 bytes / unsigned | getLInt         | readUint32 | | 
| 8 bytes / signed   | ❌             | ❌         | |
| 8 bytes / unsigned | getLLong        | ❌         | JS does not support 64bits integer, use readBin(4) instead |
| 8 bytes / pointer | ❌              | readPointer | |
| 4 bytes / float   | getLFloat       | readFloat32 | |
| 8 bytes / float   | ❌              | readFloat64 | |
| 16 bytes / uuid   | getUUID()        | ❌          | use readBin(8) instead |
| n bytes / string | get(n)            | readString(n, encoding) | encoding is optional<br>defualt encoding is UTF-8<br>JS will store string to UTF-16|
| n bytes / binary | get(n)            | readBuffer(n) | it will read as Uint8Array |
| n*2 bytes / binary-2 | ❌           | readBin(n) | It will store 16bits integer per character. |
| 1-∞ bytes / string | getString       | readVarString | Variable length string |
| 1-5 bytes / signed | getVarInt       | readVarInt | Variable length integer |
| 1-5 bytes / unsigned | getUnsignedVarInt | readVarUint | Variable length integer |
| 1-10 bytes / signed | getVarLong         | ❌         | JS does not support 64bits integer, use readVarBin() instead |
| 1-10 bytes / unsigned | getUnsignedVarLong | ❌ | JS does not support 64bits integer, use readVarBin() instead |
| 1-10 bytes / entityid | getEntityUniqueId  | ❌    | use readVarBin() instead |
| 1-∞ bytes / binary-2 | ❌                 | readVarBin | it reads as number |
| 3-15 bytes / mixed   | getBlockPosition  | ❌          | x: varInt / y: varUint / z: varInt |
| 12 bytes / Vec3   | getVector3  | ❌          | x: float32_t / y: float32_t / z: float32_t |
* binary-2 - Javascript uses UTF-16 string, so bdsx puts two bytes to one character for optimizing.
* bdsx functions are based on little-endian