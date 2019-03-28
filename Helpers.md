Loggin also exports a some helper functions to ease the creation of logger, notifier, etc...

### `.logger`
Returns a premade logger or creates one from a set of options.
```ts
type SupportedLoggers = 'console' | 'file' | 'remote' | 'memory' | 'default';

function logger(name: SupportedLoggers, opts: LoggerOptions): Logger;
function logger(opts: LoggerOptions, ...args: Notifiers.Notifier): Logger;
```

### `.notifier`
Returns a premade notifier or creates one from a set of options.
```ts
type SupportedLoggers = 'console' | 'file' | 'remote' | 'memory' | 'default';


function notifier(opts: Notifiers.Options): Notifiers.Notifier;
function notifier(name: SupportedLoggers, opts: Notifiers.Options): Notifiers.Notifier;
```

### `.severity`
Returns a severity instance.
```ts
type SupportedSeverities = 'DEBUG' | 'INFO' | 'NOTICE' | 'WARNING' | 'ERROR' | 'CRITICAL' | 'ALERT' | 'EMERGENCY';

function severity(level: SupportedSeverities): Severity<level>;
function severity(level: number): Severity<level>;
function severity(level: Severity): Severity<level>;
function severity(): Severity<'DEBUG'>;
```

### `.formatter`
Returns a premade formatter or creates one from a strif template.
```ts
type SupportedFormatters = 'short' | 'medium' | 'long' | 'detailed' | 'minimal' | 'default';


function formatter(name: SupportedFormatters): Formatter;
function formatter(template: strif.StrifTemplate): Formatter;
```

### `.pipe`
Returns a Pipe instance.

```ts
function pipe(level: string, filepath: string): Pipe;
```