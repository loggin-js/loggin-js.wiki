This document will try to explain how the formatting works inside of **Loggin'JS**.

Internally **loggin-js** uses [strif](https://github.com/nombrekeff/strif) for template procesing, check it out for more details on how to create [your own templates][docs:formatting].  

### Normal Usage Example  
Create a formatter using the 'formatter' helper function, you can pass in a string representing a premade formatter:
```js
const formatter = loggin.formatter('minimal');
logger.formatter(formatter);

logger.debug('A cool message');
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

logger.formatter(
  loggin.formatter(template)
);

logger.debug('A cool message');
```
