Here is a simple function for your scripts to enable transferring players to other servers.

```
import { PacketId, createPacket, sendPacket } from "bdsx";

function transferServer(networkIdentifier, address/*string*/, port/*integer*/) {
    const transferPacket = createPacket(PacketId.Transfer);
    transferPacket.setCxxString(address, 0x28);
    transferPacket.setUint16(port, 0x48);
    sendPacket(networkIdentifier, transferPacket);
    transferPacket.dispose();
}
```