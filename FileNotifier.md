## Documentation for FileNotifier
<!-- ##### A set of premade Loggers -->

A premade [Notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier) wich logs the output to a set of files. Pipe severities to a file.  
Check this [example](https://github.com/nombrekeff/logging-js/blob/master/examples/file-logging.js) for more detail.

### Logging.Notifiers.FileNotifier
##### Signature
  * constructor(`options?`)
    * `options?` **Object**
      * `level:Severity`  
      * `formatter:string` 
      * `filepath:string`
      * `pipes:Pipe[]`
##### Methods
  * output(`level:Severity`): self
  * pipe(`level:Severity`, `filepath:string`): self
  * getFile(`level:Severity`): self
  * getPipe(`level:Severity`): self
  * Extends [Notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier)