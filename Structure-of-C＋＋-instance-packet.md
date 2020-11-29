* TransferPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x00~0x08 | Virtual function Table |               |
| 0x08~0x28 | ???                    |               |
| 0x28~0x30 | char[16]               | string        |
| 0x38~0x40 | 64bits int             | string length |

* DisconnectPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x00~0x08 | Virtual function Table |               |
| 0x30~0x50 | std::string            | c++ string    |
