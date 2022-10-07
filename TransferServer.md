A simple typescript function for transferring players to other servers.

```ts
import { NetworkIdentifier} from "bdsx";
import { TransferPacket } from "bdsx/bds/packets";

function transferServer(networkIdentifier:NetworkIdentifier, address:string, port:number):void {
    const transferPacket = TransferPacket.allocate();
    transferPacket.address = address;
    transferPacket.port = port;
    transferPacket.sendTo(networkIdentifier, 0);
    transferPacket.dispose();
}


```