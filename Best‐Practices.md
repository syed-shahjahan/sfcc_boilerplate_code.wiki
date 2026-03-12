## Usage Workflow

1. **Create a new controller file** (e.g., `Product.js`)
2. Type `newsrv` and press Tab to scaffold the basic structure
3. Use Tab to navigate through placeholders:
   - Select HTTP method from dropdown
   - Enter route path
   - Add business logic
   - Select response type
4. Add additional routes using `newroute` snippet
5. For extending existing controllers, use `extsrv` instead

---

## Best Practices

### Controller Development
- Always use `'use strict';` at the top (included in snippets)
- Extend controllers rather than override when possible
- Use `module.superModule` to inherit parent functionality
- Properly call `next()` to continue middleware chain

### Service Integration
- Use `lcr` snippet for all external service calls
- Implement proper error handling in `parseResponse`
- Use `mockCall` for unit testing without external dependencies
- Always log requests and responses for debugging

### ISML Templates
- Use `sitepref` for configurable values that vary by site
- Use `globalpref` for system-wide configuration values
- Cache preference lookups when used multiple times in a template

---

## File Type Support

| File Extension | Available Snippets |
|---------------|-------------------|
| `.js` (Controllers) | `newsrv`, `newroute`, `extsrv`, `extroute`, `expmodule`, `mexpo`, `lcr` |
| `.js` (Scripts) | `expmodule`, `objectCreate`, `object.define`, `require`, `typeof`, `instanceof`, `object.assign` |
| `.isml` | `sitepref`, `globalpref` |

---

## Keyboard Shortcuts

All snippets support VS Code's IntelliSense:
- **Trigger:** Type the shortcut keyword
- **Accept:** Press `Tab` or `Enter`
- **Navigate:** Press `Tab` to move to next placeholder
- **Select:** Use arrow keys for dropdown options in `${1|option1,option2|}` syntax

---

## Troubleshooting

### Snippets Not Appearing
1. Check file extension matches snippet type (.js or .isml)
2. Verify extension is enabled in VS Code
3. Reload window if recently installed (Ctrl+Shift+P → "Reload Window")

### Placeholder Navigation Issues
- Use `Tab` to move forward through placeholders
- Use `Shift+Tab` to move backward
- Use `Esc` to