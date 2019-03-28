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

  /**
   * This is kinda weird, need to refactor, PR's welcome
   */
  replaceables: [{ regexp: RegExp, fn: (str: string) => string }];

  /**
   * Colors logs, predefined segments will be colored as well as anything matching `<%gTEXT>` where `g` is the color of the segment 
   * Check the wiki for more info on formating
   * @param str 
   */
  colored(str): string;
  format(formatter: Formatter): string;
}
```
