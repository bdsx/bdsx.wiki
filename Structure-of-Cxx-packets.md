* TransferPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x00~0x08 | Virtual function Table |               |
| 0x08~0x28 | ???                    |               |
| 0x28~0x48 | std::string            | c++ string    |
| 0x48~0x50 | uint16_t               |               |

* DisconnectPacket

| Offset    | Type                   | Description   |
|-----------|------------------------|---------------|
| 0x00~0x08 | Virtual function Table |               |
| 0x08~0x30 | ???                    |               |
| 0x30~0x50 | std::string            | c++ string    |
