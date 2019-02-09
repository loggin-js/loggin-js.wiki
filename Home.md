

<!-- Links -->
[npm-image]: https://img.shields.io/npm/v/loggin-js.svg?style=flat-square
[npm-url]: https://npmjs.org/package/loggin-js

[travis-image]: https://img.shields.io/travis/nombrekeff/loggin-js.svg?style=flat-square
[travis-url]: https://travis-ci.org/nombrekeff/loggin-js

[code-quality-badge]: http://npm.packagequality.com/shield/loggin-js.svg?style=flat-square
[code-quality-link]: https://packagequality.com/#?package=loggin-js

[downloads-badge]: https://img.shields.io/npm/dt/loggin-js.svg?style=flat-square
[downloads-link]: https://www.npmjs.com/package/loggin-js

[dependencies-badge]: https://img.shields.io/david/nombrekeff/loggin-js.svg?style=flat-square
[dependencies-link]: https://david-dm.org/nombrekeff/loggin-js?view=tree

[vulnerabilities-badge]: https://snyk.io/test/npm/loggin-js/badge.svg?style=flat-square
[vulnerabilities-link]: https://snyk.io/test/npm/loggin-js

[docs:severity]: https://github.com/nombrekeff/loggin-js/wiki/Severity
[docs:notifiers]: https://github.com/nombrekeff/loggin-js/wiki/Notifiers
[docs:formatter]: https://github.com/nombrekeff/loggin-js/wiki/Formatter
[docs:formatting]: https://github.com/nombrekeff/loggin-js/wiki/Formatter
[docs:Logger]: https://github.com/nombrekeff/loggin-js/wiki/Logger
[docs:channel]: https://github.com/nombrekeff/loggin-js/wiki/Logger#channel
[docs:logger-options]: https://github.com/nombrekeff/loggin-js/wiki/Logger#options
[docs:helper:logger]: https://github.com/nombrekeff/loggin-js/wiki/Helper-.logger
[docs:helper:notifier]: https://github.com/nombrekeff/loggin-js/wiki/Helper-.notifier
[docs:helper:formatter]: https://github.com/nombrekeff/loggin-js/wiki/Helper-.formatter
[docs:helper:severity]: https://github.com/nombrekeff/loggin-js/wiki/Helper-.severity
[docs:customizing]: https://github.com/nombrekeff/loggin-js/wiki/logger#customizing
[docs:premades]: https://github.com/nombrekeff/loggin-js/wiki/premades

<div align="center">

# Loggin'JS `v1.x Wiki` ![](https://img.shields.io/badge/PRs-welcome-green.svg) <!-- omit in toc -->

<!-- ![](./.github/code-example.png) -->

[![NPM version][npm-image]][npm-url]
[![Downloads][downloads-badge]][downloads-link]
[![Dependencies][dependencies-badge]][dependencies-link]
[![Known Vulnerabilities][vulnerabilities-badge]][vulnerabilities-link]  
[![CircleCI](https://circleci.com/gh/nombrekeff/loggin-js.svg?style=svg)](https://circleci.com/gh/nombrekeff/loggin-js)
[![build status][travis-image]][travis-url]
[![NPM quality][code-quality-badge]][code-quality-link]  
  
<p>
A little customizable logger for NodeJS.  
Log to the <b>console</b>, to a <b>file</b>, to a <b>remote service</b> or create a custom one.
</p>
</div>

****

## Bump to `v1.x`
> Reasons of the bump were primarly design changes in the **API**, and the change in the formatting library, now: [strif](https://github.com/nombrekeff/strif)  
> **!NOTICE!** Api not compatible with v0.x

Hopefully the bump to version `v1.x` is an improvement over the old **API** an the general cohesion of the library, here are some features and changes:
* Made a bit more straight forward
* Made more comprensible
* Made more composable
* Better typing