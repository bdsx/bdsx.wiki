In the low-level program, The whole is an array of bytes.  
C++ packets are also an array of bytes.  
the best way to dig it up. need to reverse it from the program.  

### Common fields of packets
Packets have common fields under 0x28 bytes. no need to touch them.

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

### TransferPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x28~0x48 | std::string            | address       |
| 0x48~0x50 | uint16_t               | port number   |

### DisconnectPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x28~0x30 | ???                    |               |
| 0x30~0x50 | std::string            | message       |

### ModalFormRequestPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x28~0x2c | uint32_t               | form Id         |
| 0x2c~0x30 | ???                    | dummy for alignment |
| 0x30~0x50 | std::string            | form content (as json)         |

### ChangeDimensionPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x28~0x2c | uint32_t               | dimension Id  |
| 0x2c~0x30 | float                  | x?            |
| 0x30~0x34 | float                  | y?            |
| 0x34~0x38 | float                  | z?            |
| 0x38~0x39  | bool                   | respawn       |


