MariaDB Access.  
You need the DB server If you want to use this API

```ts
import { MariaDB } from 'bdsx';

(async()=>{

    const sql = new MariaDB("localhost", "username", "password", "db");
    const res = await sql.query("select 1");
    const value = await res.fetch();
    console.log(`selected value: ${value![0]}`); // selected value: 1
    res.close(); // cannot make the other query without close the result
    sql.close();

})();

```