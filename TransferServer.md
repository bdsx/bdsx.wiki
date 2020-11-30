A simple typescript function to transfer players to other servers.

```js
import { PacketId, createPacket, sendPacket } from "bdsx";

function transferServer(networkIdentifier, address/*string*/, port/*integer*/) {
    const transferPacket = createPacket(PacketId.Transfer);
    transferPacket.setCxxString(address, 0x28);
    transferPacket.setUint16(port, 0x48);
    sendPacket(networkIdentifier, transferPacket);
    transferPacket.dispose();
}

```