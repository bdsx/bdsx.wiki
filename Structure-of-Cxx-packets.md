in bdsx, Packet classes are the wrapper of C++ classes.  
In the low-level program, The whole is an array of bytes.  
C++ packets are also an array of bytes.  
the best way to dig it up. need to reverse it from the program.  

### Common fields of packets
Packets have common fields under 0x30 bytes. no need to touch them.

> These offsets are before 1.16.210.05

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x00~0x08 | vftable                | a field for std::shared_ptr |
| 0x08~0x0c | int                    | _Uses, a field for std::shared_ptr |
| 0x0c~0x10 | int                    | _Weaks, a field for std::shared_ptr |
| 0x10~0x18 | vftable                | a virtual function table of the packet class |
| 0x18~0x1c | int                    | (unknown)     |
| 0x1c~0x20 | int                    | (unknown)     |
| 0x20~0x22 | uint16_t               | (unknown)     |
| 0x22~0x28 | ???                    | dummy for alignment |

### Packets
after bdsx 2.0. C++ class can be defined as a JS class.  
but almost packets are unknown.  
[https://github.com/bdsx/bdsx/tree/master/bdsx/bds/packets.ts](https://github.com/bdsx/bdsx/tree/master/bdsx/bds/packets.ts)


