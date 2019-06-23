This class makes hold of the log related information, and has some logic built in.

### Import:
```js
let { Log } = require('loggin-js');
// Or
let Log = require('loggin-js/lib/log');
```

### Interface
```ts
export interface Log {
  constructor(message:string, data:any, level: loggin.Severity, channel: string, time: Date, user: string)

  message: string;
  data: any;
  level: loggin.Severity;
  channel: string;
  levelStr: string;
  time: number | Date;
  user: string;
}
```
