### getLogger(`options:LoggerOptions`): ConsoleLogger | FileLogger | RemoteLogger



### LoggerOptions
All options are optional.

Basic options:
* `level: Severity = DEBUG` - Logger level, see: [Severity](https://github.com/nombrekeff/loggin-js/wiki/Severity)
* `color: boolean = false` - If the logger should color format the output
    * Should only be used with a [ConsoleLogger](https://github.com/nombrekeff/loggin-js/wiki/ConsoleLogger)
* `lineNumbers: boolean = false` - Wether to log line numbers or not
* `formatter: string = '[{time.toLocaleString}] - <%m{channel}> - {user} - {severityStr} - {message} - {JSON.stringify(message)}'` - Custom formatter for log, see: [Formatting](https://github.com/nombrekeff/loggin-js/wiki/Formatting)

Options for remote, if any of this is passed the logger returned will be a [RemoteLogger](https://github.com/nombrekeff/loggin-js/wiki/RemoteLogger):
* `port:number` - port to post to
* `host:string` - host to post to

Options for file logger, if any of this is passed the logger returned will be a [FileLogger](https://github.com/nombrekeff/loggin-js/wiki/FileLogger):
 * `filepath: string` - If filepath is passed it will pipe `option.level` logs to that file
 * `pipes: string[]` - An array of [Pipes](https://github.com/nombrekeff/loggin-js/wiki/Pipe)
