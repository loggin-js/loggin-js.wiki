## Documentation for Loggin' JS Severity
##### Follows the standard RFC3164 code (https://tools.ietf.org/html/rfc3164)

Each log **Priority** has a decimal **Severity** level indicator.  
These are described in the following table along with their numerical
values.
```yml
    Severity  Priority
  -----------------------------------------------------
    0         Emergency:   system is unusable
    1         Alert:       action must be taken immediately
    2         Critical:    critical conditions
    3         Error:       error conditions
    4         Warning:     warning conditions
    5         Notice:      normal but significant condition
    6         Information: informational messages
    7         Debug:       debug-level messages
```

### Importing
```js
const { Severity } = require('loggin-js');
const Severity = require('loggin-js/lib/severity');
```

### Usage
```js
const { Severity } = require('loggin-js');

const debug = Severity.get('debug'); // This will follow standard RFC3164, mentioned above
const debug = Severity.get('debug', 
                  { strict: true }); // This will only output exact level match `debug === debug`

logger.level(debug);
```


### Interface
```ts
interface Severity {
  constructor(level: number, name: string);

  static get(level: any, { strict: boolean }): Severity;
  static fromInt(level: number): Severity;
  static fromString(level: string): Severity;

  static EMERGENCY: Severity;
  static ALERT: Severity;
  static CRITICAL: Severity;
  static ERROR: Severity;
  static WARNING: Severity;
  static NOTICE: Severity;
  static INFO: Severity;
  static DEBUG: Severity;
  static DEFAULT: Severity = Severity.DEBUG;

  level: number;
  name: string;
  strict: boolean;
  
  fileLogginLevel: string;

  /**
   * Check whether this severity can log other severity
   */
  canLog(severity: Severity): boolean;

  /**
   * Returns string representation of this severity
   */
  toString(): string;

  /**
   * Returns int representation of this severity
   */
  toInt(): number;
}

```

