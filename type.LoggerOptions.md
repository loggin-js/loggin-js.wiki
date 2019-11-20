## Documentation for `loggin.LoggerOptions`
### Interface
```ts
export class LoggerOptions {
  color?: boolean;
  lineNumbers?: boolean;
  level?: number | string | Severity;
  user?: string;
  channel?: string;
  formatter?: SupportedFormatters;
  notifiers?: Notifier[];

  /**
   * Runs for each notifier
   * check wether to ignore loggin to that notifier
   */
  ignore?(log: Log, notifier: Notifier): boolean;

  /**
   * Runs for each notifier
   * you can modify the log inside and it will affect the log outputed
   */
  preNotify?(log: Log, notifier: Notifier): void;
}
```