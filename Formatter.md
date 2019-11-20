This document will try to explain how the formatting works inside of **Loggin'JS**.

Internally **loggin-js** uses [strif](https://github.com/nombrekeff/strif) for template procesing, check it out for more details.  

### Available formatters
* short
* medium 
* long
* detailed
* minimal
* default
* json

### Usage Example  
You can set a formatter in various ways, the easiest way would be to pass it in when creating the logger:
```js
let logger = loggin.logger({ formatter: 'minimal' })
```
If you want to modify or get a hand on the formatter instance you can create it with the `loggin.formatter(name)` helper function:
```js
let minimal = loggin.formatter('minimal');
let logger = loggin.logger({ formatter: minimal });
// Or set it after creating the logger
logger.formatter(minimal);

```

**Should output:**  
```zsh
$ example.js - A cool message
```

### Custom Strif Template
Additionaly you can pass in a [`strif.Template`](https://github.com/nombrekeff/strif#striftemplate):
```js
const strif = require('strif');
let template = new strif.Template('', {});

logger.formatter(template);

logger.debug('A cool message');
```
