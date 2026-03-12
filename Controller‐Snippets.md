
### 🎮 Controller Snippets

Controllers are the backbone of SFCC storefront development. These snippets help you quickly scaffold server-side JavaScript controllers.

#### `newsrv` — New Server Route
Creates a complete controller file with a single route handler.

**Usage:** Type `newsrv` and press Tab

**Generated Code:**
```javascript
'use strict';

var server = require('server');

server.${1|get,post,use|}('${2:route}', function(req, res, next) {
    ${4};
    res.${5|render,json,xml,page,redirect,getViewData,setViewData,log,print|}(${6});
    next();
});

module.exports = server.exports();
```

**Features:**
- Dropdown selection for HTTP methods (GET, POST, USE)
- Route path placeholder
- Response method selection with common SFCC response types
- Proper module exports structure

---

#### `newroute` — Add Route to Existing Controller
Adds a new route handler within an existing controller file.

**Usage:** Type `newroute` and press Tab

**Generated Code:**
```javascript
server.${1|get,post,use|}('${2:route}', function(req, res, next) {
    ${4};
    res.${5|render,json,xml,page,redirect,getViewData,setViewData,log,print|}(${6});
    next();
});
```

---

#### `extsrv` — Extend Super Module
Creates a controller that extends a parent module using `module.superModule`.

**Usage:** Type `extsrv` and press Tab

**Generated Code:**
```javascript
'use strict';

var server = require('server');
server.extend(module.superModule);

server.${1|append,prepend,append|}('${2:route}', function(req, res, next) {
    ${4};
    res.${5|render,json,xml,page,redirect,getViewData,setViewData,log,print|}(${6});
    next();
});

module.exports = server.exports();
```

**Features:**
- Dropdown for extension methods (append, prepend, replace)
- Inherits functionality from parent controller

---

#### `extroute` — Extend Existing Route
Adds route extension logic to an existing extended controller.

**Usage:** Type `extroute` and press Tab

**Generated Code:**
```javascript
server.${1|append,prepend,replace|}('${2:route}', function(req, res, next) {
    ${4};
    res.${5|render,json,xml,page,redirect,getViewData,setViewData,log,print|}(${6});
    next();
});
```

---

#### `expmodule`, `module.exports`, `mexpo` — Module Export
Quickly add the standard SFCC module export statement.

**Usage:** Type any of the three keywords and press Tab

**Generated Code:**
```javascript
module.exports = server.exports();
```