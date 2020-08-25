## Deprecated
It's deprecated, Please use node.js instead

##
MariaDB Access.  
You need the DB server If you want to use this API

```ts
import { MariaDB } from 'bdsx';

const sql = new MariaDB("localhost", "username", "password", "db");

sql.transaction(async()=>{
    const fieldCount = await sql.query("select 1");
    const value = await sql.fetch();
    console.log(`selected value: ${value![0]}`); // selected value: 1
    sql.closeResult();
});

```