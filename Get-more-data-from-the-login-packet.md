### Example
    events.packetAfter(1/*LoginPacket*/).on((packet, netId, packetId) => {
        const connreq = packet.connreq;
        if (!connreq) return; //WRONG VERSION
    
        const model = connreq.getJsonValue()!.DeviceModel;
        const inputmode = connreq.getJsonValue()!.CurrentInputMode;
        const capeId = connreq.getJsonValue()!.CapeId;
    });