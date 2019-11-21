## Migrating to `v1.x`
Here is a little example on how to migrate from `v0.x` to `v1.x`.


### Example 1
Method `.getLogger` now becomes `.logger`, and by default return a `console` notifier attached.  
All `set{Property}` methods are now just `{property}`.

**BEFORE `v0.x`:**
```js
const logging = require('loggin-js');
const logger = loggin.getLogger();

logger.setColor(true);
logger.setFormatter('medium');
```

**AFTER `v1.x`:**
```js
const logging = require('loggin-js');
const logger = loggin.logger();

logger.color(true);
logger.formatter('medium');
```

### Example 2
**BEFORE `v0.x`:**
```js
const logging = require('loggin-js');
const logger = new loggin.Loggers.FileLogger({
  lineNumbers: true,
  pipes: [
    new Notifiers.Pipe(Severity.ERROR, 'logs/error-logs.log'),
    new Notifiers.Pipe(Severity.INFO, 'logs/info-logs.log')
  ]
});
```

**AFTER `v1.x`:**
```js
const logging = require('loggin-js');

const file = loggin
  .notifier('file', { 
    pipes: [ loggin.pipe(loggin.severity('debug'), './logs/debug.log') ] 
  })
  .pipe(loggin.severity('error'), './logs/error.log');

const logger = loggin
  .logger({
    notifiers: [file]
  });
```



[back to top](#table-of-content-)
****


