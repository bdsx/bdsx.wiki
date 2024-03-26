### Language problem
> Errored at `createScript`

> FATAL ERROR: v8::ToLocalCehcked Empty MaybeLocal  
> Important: This didn't happen because of an uncaught Javascript exception.

ChakraEngine does not support almost of ES2020. You should use the lower version of the package.  
### Errored with `A dynamic link library (DLL) initialization routine failed.` / native module problem.  
bdsx uses node-chakra-core. and it cannot run native modules for the original node.js. If you want to use it, you need to rebuild that module with chakra-node.

## Modules that have problems.
* discord.js - Script version problem. need to use [discord.js@11.x](https://discord.js.org/#/docs/main/v11/general/welcome), 12.x uses regexp-lookbehind-assertion, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/3448)
* mariadb - Script version problem. need to use [mariadb@2.3.x](https://mariadb.com/kb/en/connector-nodejs-promise-api/), it uses BigInt after 2.4, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/5440)
* jimp - Script version problem. need to use the older version
* socket.io - use 2.1.1
* sqlite3 - It's the Native Module. Need to rebuild with chakra-core
* node-canvas - It's the Native Module. Need to rebuild with chakra-core
* cron - Script version problem. need to use the older version (worked with `v2.1.0`)