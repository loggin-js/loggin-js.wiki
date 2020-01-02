## Documentation for RemoteNotifer
<!-- ##### A set of premade Loggers -->

> ### DEPRECATED
> RemoteNotifier (remote) is being deprecated, it's being renamed to [HttpNotifier](HttpNotifier) <http>,  
> will be removed in `v2.0.0`

A premade [Notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier) wich logs the output to a set of files. Pipe severities to a file.  
Check this [example](https://github.com/nombrekeff/logging-js/blob/master/examples/remote-logger.js) for more detail.

### Logging.Notifiers.RemoteNotifer
##### Signature
  * constructor(`options?`)
    * `options?` **Object**
      * `host:string`  
      * `port:number|string` 
      * `headers:Object` 

##### Methods
  * output(`level:Severity`): self
  * Extends [Notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier)