Loggin also exports a some helper functions to ease the creation of logger, notifier, etc...

### `.logger`
```ts
function logger(name: SupportedLoggers, opts: LoggerOptions): Logger;
function logger(opts: LoggerOptions, ...args: Notifiers.Notifier): Logger;
```

### `.notifier`
```ts
function notifier(opts: Notifiers.Options): Notifiers.Notifier;
function notifier(name: SupportedLoggers, opts: Notifiers.Options): Notifiers.Notifier;
```

### `.severity`
```ts
function severity(level: SupportedSeverities): Severity<level>;
function severity(level: number): Severity<level>;
function severity(level: Severity): Severity<level>;
function severity(): Severity<'DEBUG'>;
```

### `.formatter`
```ts
function formatter(name: SupportedFormatters): Formatter;
function formatter(template: strif.StrifTemplate): Formatter;
```

### `.pipe`
```ts
function pipe(): Pipe;
```