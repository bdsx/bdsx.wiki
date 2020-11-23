ChakraCore cannot support ES2020 features and some npm modules use them.  
You need to install a previous version for those modules.  

## Modules that have problems.
* discord.js@11.x - 12.x uses regexp-lookbehind-assertion, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/3448)
* mariadb@2.3.x - it uses BigInt after 2.4, ChakraCore does not support it yet(https://github.com/microsoft/ChakraCore/issues/5440) (but 2.3.x also has error currently(bdsx@2.3.39), I will fix it)