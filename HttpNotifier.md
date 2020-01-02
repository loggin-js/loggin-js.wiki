## Documentation for HttpNotifier
A premade [Notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier) wich logs the output through HTTP.

Check this [example](https://github.com/nombrekeff/logging-js/blob/master/examples/remote-logger.js) for more detail.

### Logging.Notifiers.HttpNotifier
##### Signature
  * constructor(`options?`)
    * `options?` **Object**
      * `host:string`  
      * `port:number|string` 
      * `headers:Object` 

##### Methods
  * output(`level:Severity`): self
  * Extends [Notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier)