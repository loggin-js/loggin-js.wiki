This page will try to show and explain how to create your own notifiers.

****
> **First of all check the [notifier](https://github.com/nombrekeff/loggin-js/wiki/Notifier) page to get a better understanding on how they work.**
****



Check this example out, I will explain it below:
```js
const loggin = require('loggin-js');
const { Notifiers } = loggin;

class CustomNotifier extends Notifiers.Notifier {
  constructor(options) {
    super(options);
    this.name = 'custom';
  }

  output(log) {
    console.log(logOut);
    return this;
  }
}


let notif = new CustomNotifier({ level: loggin.severity('debug') });

let logger = loggin.logger({ 
  notifiers: [notif], 
  level: 'debug' 
}); 

```
* First we need to import the loggin' library, in particular, the Notifier class, accessible at `loggin.Notifiers.Notifier` 
* We now need to create a class extending from `Notifiers.Notifier` I will call it **CustomNotifier**  
  * We must call `super(options);` in the constructor, and additionaly create a `name` property _(used internally)_.  
  * This is the most important step, we need to create a output method, will receives the message, a level and a [Log](Log) instance as it's arguments, this is the method in charge of sending the log to were ever we want, in this case I will output to the console.
* Finally we can make use of it, just instantiate the Notifier, and pass it in as any other notifier, job done! Now it's up to you!

