## Get Started
There are multiple ways of using Logging'JS, and different types of [Notifiers](https://github.com/nombrekeff/loggin-js/wiki/Notifier).  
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
