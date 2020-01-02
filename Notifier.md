## Documentation for Loggin' JS Notifier
This class is in charge of formatting the log through a [Formatter](/Formatter) and outputting through some channel i.e. `stdout`, `file`, `http`, etc...

****
> **You can use a set of [premade](#available-premade-notifiers) notifiers or create a [custom](Create-Notifiers) one.**
****

### Importing
```js
let { Notifier } = require('loggin-js');
// Or
let Notifier = require('loggin-js/lib/notifier');
```

### Interface
```ts
interface Notifier {
    constructor(options: Notifiers.Options): Notifier;

    canOutput(level: Severity): boolean;
    level(level?: number | string | Severity): this;
    formatter(str?: string): this;
    color(enable?: boolean): this;

    lineNumbers(show?: boolean): this;
    notify(log: Log): this;
    pipe?(severity: Severity, filepath: string): this;

    options: Notifiers.Options = {
        filepath?: string;
        pipes?: loggin.Pipe;
        level?: Severity;
    };
}
```

##### Available Premade Notifiers
There are a couple of premade notifiers for you to use, you can instantiate them directly or use the `loggin.notifier(name: string, options)` method **recomended**:  
* [ConsoleNotifier](ConsoleNotifier)
* [FileNotifier](FileNotifier)
* [RemoteNotifer](RemoteNotifier) `renamed to HttpNotifier`
* [HttpNotifier](HttpNotifier)
* [MemoryNotifier](MemoryNotifier)

