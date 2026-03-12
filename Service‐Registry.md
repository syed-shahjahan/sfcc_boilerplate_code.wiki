### 🔌 Service Registry Snippets

#### `lcr` — Local Service Registry
Creates a complete service registry configuration for external API calls.

**Usage:** Type `lcr` and press Tab

**Generated Code:**
```javascript
var LocalServiceRegistry = require('dw/svc/LocalServiceRegistry');
var $service = LocalServiceRegistry.createService(\$2\, {
    mockCall : function(service, params) {
        return {};
    },
    createRequest: function (service, params) {
        if (params.URL && !empty(params.URL)) {
            service.URL = params.URL;
        }
        if (params.body) {
             return params.body;
        }
        return service;
    },
    parseResponse: function (service, serviceResponse) {
        return serviceResponse;
    },
    getRequestLogMessage: function(serviceRequest) {
        return serviceRequest;
    },
    getResponseLogMessage: function(serviceResponse) {
        return serviceResponse;
    }
});
```

**Features:**
- Complete service lifecycle methods
- Mock call implementation for testing
- Request/response logging support
- Dynamic URL and body parameter handling