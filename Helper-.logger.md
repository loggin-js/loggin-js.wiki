
[docs:severity]: https://github.com/loggin-js/loggin-js/wiki/Severity
[docs:notifier]: https://github.com/loggin-js/loggin-js/wiki/Notifier
[docs:formatter]: https://github.com/loggin-js/loggin-js/wiki/Formatter
[docs:formatting]: https://github.com/loggin-js/loggin-js/wiki/Formatter
[docs:log]: https://github.com/loggin-js/loggin-js/wiki/Log
[docs:Logger]: https://github.com/loggin-js/loggin-js/wiki/Logger
[docs:channel]: https://github.com/loggin-js/loggin-js/wiki/Logger#channel
[docs:logger-options]: https://github.com/loggin-js/loggin-js/wiki/Logger#options
[docs:helper:logger]: https://github.com/loggin-js/loggin-js/wiki/Helper-.logger
[docs:helper:notifier]: https://github.com/loggin-js/loggin-js/wiki/Helper-.notifier
[docs:helper:formatter]: https://github.com/loggin-js/loggin-js/wiki/Helper-.formatter
[docs:helper:severity]: https://github.com/loggin-js/loggin-js/wiki/Helper-.severity
[docs:customizing]: https://github.com/loggin-js/loggin-js/wiki/logger#customizing
[docs:premades]: https://github.com/loggin-js/loggin-js/wiki/premades
[docs:plugins]: https://github.com/loggin-js/loggin-js/wiki/Plugins

## Documentation for `loggin.logger`
This document will explain how the `.logger` function works.

### Usage
By default if **no arguments** are passed, it will return a logger with a **Console Notifier** attached,   
and a level of **DEBUG** _(see [here][docs:severity] for more info)_, this means it will output all logs to the console.
```js
const loggin = require('loggin-js');
loggin.logger();
```

You can also pass in a **string** representing the name of a [premade logger][docs:premades],  
for example the following code will return a logger with a **file** notifier attached instead:
```js
loggin.logger('file');
loggin.logger('file', { /* opts */ });
```

Alternatively you can pass in an **object** with a set of options to generate a logger,  
this example will return a logger with two notifers and set to level **INFO**:
```js
loggin.logger({
  level: 'INFO',
  notifiers: [fileNotifier, consoleNotifier]
});
```
> **Notice** you can add, remove and change the notifiers after creating them.  
> See [here](#adding-notifiers) for info on creating notifiers.


### Importing
```js
let loggin = require('loggin-js');
loggin.logger();

let { logger } = require('loggin-js');
let logger = require('loggin-js').logger;
logger();
```

### Interface
```ts
export function logger(name?: SupportedLoggers, opts?: LoggerOptions): Logger;
export function logger(opts?: LoggerOptions, ...args: Notifier[]): Logger;
```