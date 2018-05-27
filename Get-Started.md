## Get Started
There are multiple ways of using Logging'JS, and different types of [Notifiers](/nombrekeff/logging-js/wiki/Notifiers).  
You can log to the **console**, to a **file**, to a **remote service** or you can create your own **Notifier**.

But let's start simple, **requiring the library**:
```js
const logging = require('loggin-js');

// Setup shortcuts
const { Severity } = logging;
```

Now let's **create a logger**, the simpler way, using the `getLogger` helper function:
```js
const logger = logging.getLogger({
  level: Severity.DEBUG
});
```
* We set the level to **DEBUG** wich will output all logs.
* In this case as we havent specified any special options in the `getLogger` function it will return a [ConsoleLogger](/nombrekeff/logging-js/wiki/ConsoleLogger) instance, wich will log the output to the console.

We can also set the level and other properties after creating the logger:
```js
logger.setLevel(Severity.DEBUG);
logger.setColor(true);
```

#### Lets log some stuff
```js
logger.info('Logging some info log');
logger.error('Logging some error log');
```
* The above will output something similar to:
```sass
[2018-27-5 18:00:45] - root - INFO - Logging some info log
[2018-27-5 18:00:46] - root - ERROR - Logging some error log
```

***




<!--### Usage
* Using in node
```js
// Require the logging library
const logging = require('loggin-js');
```

### Basic-Usage
##### Basic Example
```js
// Require the logging library
const logging = require('loggin-js');

// Shortcuts
const { Severity } = logging;

// Get a logger with DEBUG severity. 
// Severity DEBUG will output any severity.
const logger = logging.getLogger({
  level: Severity.DEBUG,
  color: true
});

// Does the same as passing into settings, as done above
logger.setLevel(Severity.DEBUG);
logger.setColor(true);


// Available predefined log levels
logger.info('info', { user: 'pedro', id: 10 });
logger.error('error');
logger.warning('warning');
logger.alert('alert');
logger.emergency('emergency');
logger.critical('critical');
logger.debug('debug');
logger.notice(['notice', 'notice']);


// If enabled set to false logs will not be output
logger.setEnabled(false);
```
In the above example we create a new logger with a severity of DEBUG, and we set color to true.  
This means it will output any log to the console as DEBUG englobes all other severities

We create it making use of the `logging.getLogger(options?)` method that creates a logger based on the options.  
_There are other ways of creating a Logger as described in the examples and docs_





<!-- ### Loggers
#### ConsoleLogger
Logs to the console.
* Extends from [Logger](#Logger)

#### FileLogger
Logs to one or more files, depending on configuration.
* Extends from [Logger](#Logger)

#### RemoteLogger
Logs to some remote service.
* Extends from [Logger](#Logger)

#### Logger
* .log(message: `string`, data: `any`, severity: [`Severity`](#Severity), channel: `string`)
* .debug(message: `string`, data: `any`, channel: `string`) | Severity.DEBUG
* .warning(message: `string`, data: `any`, channel: `string`) | Severity.WARNING
* .alert(message: `string`, data: `any`, channel: `string`) | Severity.ALERT
* .emergency(message: `string`, data: `any`, channel: `string`) | Severity.EMERGENCY
* .error(message: `string`, data: `any`, channel: `string`) | Severity.ERROR
* .info(message: `string`, data: `any`, channel: `string`) | Severity.INFO -->-->