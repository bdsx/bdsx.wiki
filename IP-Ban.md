bdsx IP-ban feature is not permanent, It will lose all when it shutdown.  
it needs to store and re-add.  
bdsx will skip all packets at receiving before reaching BDS. so clients cannot receive any message.  
```ts

import { ipfilter } from 'bdsx';
// const { ipfilter } = require('bdsx'); // js

ipfilter.add('11.22.33.44'); // ban
ipfilter.add('11.22.33.44', 10*60); // 10min ban
ipfilter.remove('11.22.33.44'); // unban
const has = ipfilter.has('11.22.33.44');  // just check

ipfilter.setTrafficLimit(1000000); // if traffic exceeds 1MB/s, it's banned.
ipfilter.setTrafficLimitPeriod(10*60); // 10min ban, if traffic exceeds.

```