## Global Use

To use **Crimson Tools** globally it is a simple as:

```js
npm install -g crimson-tools
```

## In Project use

first install the package with

```js
npm install crimson-tools
```

Then you simply need to require it and use the function(s):

```js
const crimsonTools = require('crimson-tools');
```

### Example

```js
// Require the Crimson Tools
const crimsonTools = require('crimson-tools');
// Get 5 proxies from France
crimsonTools.getProxy(5,"fr");
```

The `getProxy` function returns an array of proxies.

The `getProxy` function by default is logged you can always cancel logging as follows

```js
crimsonTools.getProxy(5,"fr", false);
```
