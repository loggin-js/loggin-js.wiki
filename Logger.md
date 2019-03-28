## Documentation for Logger
<!-- ##### A set of premade Loggers -->

This is the main interface for logging, it can handle multiple [Notifiers](/Notifier) and manages [Logs](/Log) and [Severities](/Severity). This means when you log through a **Logger**, that it will filter logs by level and/or by additional options callbacks.


### Importing
```js
let { Logger } = require('loggin-js');
// Or
let Logger = require('loggin-js/lib/logger');
```

### Interface
```ts
export class Logger {
  constructor(options: LoggerOptions);

  static get(opts = 'default', args = {}): Logger;
  static merge(loggers, opts = {}): Logger;

  enabled(enabled?: boolean): this;
  user(user?: string): this;
  channel(channel?: boolean): this;
  level(level?: number | string | Severity): this;
  formatter(name?: SupportedFormatters): this;
  color(enable: boolean): this;
  lineNumbers(show: boolean): this;
  canLog(severity: Severity): boolean;

  notifier(...notifier: Notifiers.Notifier): this;
  hasNotifier(name: string): boolean;
  getNotifier(name: string): Notifiers.Notifier;
  setNotifiers(notifiers: Notifiers.Notifier[]): this;

  options: LoggerOptions;

  /**
   * Clone the logger
   */
  clone(options: LoggerOptions): Logger;

  /**
   * Alias for clone
   */
  fork(options: LoggerOptions): Logger;

  /**
   * Log a message to set notifier
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  log(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to DEBUG
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  debug(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to WARNING
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  warning(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to EMERGENCY
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  emergency(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to CRITICAL
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  critical(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to ERROR
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  error(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to NOTICE
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  notice(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;


  /**
   * @description Logs with severity set to INFO
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  info(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;

  /**
   * @description Logs with severity set to SILLY
   * @param message - message to be logged
   * @param data - some data to log
   * @param options - overwrite options for that specific log
   */
  silly(
    message: string,
    data?: any,
    options?: LogOptions
  ): this;
}

```
