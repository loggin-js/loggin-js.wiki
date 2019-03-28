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
let { Severity } = require('loggin-js');
// Or
let Severity = require('loggin-js/lib/severity');
// Or
let DEBUG = loggin.severity('debug');
```


### Interface
```ts
interface Severity {
  constructor(level: number, name: string);

  static get(level: any): Severity;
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

  level: number;
  name: string;
  englobes: Severity[];
  fileLogginLevel: string;

  /**
   * Check wether this severity englobes `severity`
   */
  canLogSeverity(severity: Severity): boolean;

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

