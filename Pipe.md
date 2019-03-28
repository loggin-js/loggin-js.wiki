Pipes/maps a severity to a file.

### Importing
```js
let { Pipe } = require('loggin-js');
// Or
let Pipe = require('loggin-js/lib/pipe');
// Or
let pipe = loggin.pipe(...);
```

### Interface
```ts 
interface Pipe {
  severity: Severity;
  filepath: string;
  constructor(severity: Severity, filepath: string);
}

```