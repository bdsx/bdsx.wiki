* bdsx is no more the npm module. It's provided as the git project
* Almost all things are script-based
* ~~Provided as TypeScript with the custom bundler~~
* C++ Packets are provided with wrapped JS class. but almost all fields are not defined.
* It's possible to get identity and titleId from LoginPacket
* node.js is launched earlier than BDS. and launches BDS with the JS function.
* without launching BDS. It's pure node.js with chakra-core.  bedrock_server.exe works like node.exe
* bdsx will install BDS to the internal project directory
* Some deprecated APIs are deleted (fs of bdsx, MariaDB class, NativeFile class, ...)
* Send terminal commands directly through stdin with bedrockServer.executeCommandOnConsole
* Precise timer. bdsx@1.x calls timers at update. but bdsx@2.0 calls at the actual time.