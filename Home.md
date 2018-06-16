## Welcome to the Loggin' JS wiki!
Loggin'JS is a little customizable library for logging, similar to the [one used in python](https://docs.python.org/2/library/logging.html) made for NodeJS.

> Based on standard RFC3164

[![npm version](https://badge.fury.io/js/loggin-js.svg)](https://badge.fury.io/js/loggin-js)
[![npm](https://img.shields.io/npm/dm/loggin-js.svg?colorB=blue)](https://www.npmjs.com/package/loggin-js)

[![CircleCI](https://img.shields.io/circleci/project/github/nombrekeff/loggin-js.svg)](https://www.npmjs.com/package/loggin-js)
[![David](https://img.shields.io/david/nombrekeff/loggin-js.svg)](https://david-dm.org/nombrekeff/loggin-js?view=tree)
[![Maintainability](https://api.codeclimate.com/v1/badges/bef29a84728f23c52c21/maintainability)](https://codeclimate.com/github/nombrekeff/loggin-js/maintainability)

### References
* [Get started](/nombrekeff/logging-js/wiki/Get-Started)
* [Basic Usage](/nombrekeff/logging-js/wiki/Basic-Usage)

### Class Definitions
* [Log](/nombrekeff/logging-js/wiki/Log)
* [Logger](/nombrekeff/logging-js/wiki/Logger)
* [Notifier](/nombrekeff/logging-js/wiki/Notifier)
* [Severity](/nombrekeff/logging-js/wiki/Severity)
* [Formatter](/nombrekeff/logging-js/wiki/Formatter)
* [Pipe](/nombrekeff/logging-js/wiki/Pipe)

### Examples
* [Examples](/nombrekeff/logging-js/wiki/Examples)


### Installing
* Install with npm
```bash
npm install loggin-js --save
```

### Usage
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
* .info(message: `string`, data: `any`, channel: `string`) | Severity.INFO -->