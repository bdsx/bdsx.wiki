ChakraCore cannot support ES2020 features and some npm modules use them.  
You need to install a previous version for those modules.  

## Modules that have problems.
* discord.js, after 12.x - use [discord.js@11.x](https://discord.js.org/#/docs/main/v11/general/welcome), 12.x uses regexp-lookbehind-assertion, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/3448)
* mariadb, after 2.4 - use [mariadb@2.3.x](https://mariadb.com/kb/en/connector-nodejs-promise-api/)(it has problems by bdsx yet, I will fix it), it uses BigInt after 2.4, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/5440)
* sqlite3 - It uses a Native Module. ChakraCore cannot run the native module from the original node. It needs to rebuild with `node-chakracore`.