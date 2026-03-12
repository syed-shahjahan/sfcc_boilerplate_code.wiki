
### ⚡ JavaScript Utility Snippets

| Shortcut | Description | Generated Code |
|----------|-------------|----------------|
| `objectCreate`, `objcreate`, `objc` | Create null object | `var ${1} = Object.create(null);` |
| `object.define`, `objectdefine`, `objdef` | Define property with value | `Object.defineProperty(object, '${1}', {enumerable: true,value: ${2}});` |
| `object.define`, `objectdefine`, `objdef` | Define property with IIFE | `Object.defineProperty(object, '${1}', {enumerable: true,value: (function () {${2}}()));` |
| `require` | Module require statement | `const ${1:module} = require('${1:module}');` |
| `typeof`, `to` | Type checking | `typeof ${1:source} === '${2:undefined}'` |
| `instanceof`, `io` | Instance checking | `${1:source} instanceof ${2:Object}` |
| `oa`, `object.assign`, `objectassign` | Object.assign shallow copy | `Object.assign({}, ${1:original}, ${2:source})` |