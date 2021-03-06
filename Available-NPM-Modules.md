### Errored at `createScript` / Language problem
ChakraEngine does not support almost of ES2020. You should use the lower version of the package.  
ChakraCore cannot support ES2020 
features and some npm modules use them.  
You need to install a previous version for those modules.  
### Errored with `A dynamic link library (DLL) initialization routine failed.` / native module problem.  
bdsx uses node-chakracore. and it cannot run native modules for the original node.js. If you want to use it, you need to rebuild that module with chakra-node.

## Modules that have problems.
* discord.js, after 12.x - use [discord.js@11.x](https://discord.js.org/#/docs/main/v11/general/welcome), 12.x uses regexp-lookbehind-assertion, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/3448)
* mariadb, after 2.4 - use [mariadb@2.3.x](https://mariadb.com/kb/en/connector-nodejs-promise-api/), it uses BigInt after 2.4, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/5440)
* sqlite3 - It uses a Native Module. Need to rebuild with ChakraCore
* socket.io - use 2.1.1