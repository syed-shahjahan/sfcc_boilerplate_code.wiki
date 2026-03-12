
### 🏷️ ISML Snippets

ISML (Internet Store Markup Language) templates are used for rendering storefront pages.

#### `sitepref` — Site Preference Value
Quickly access custom site preferences.

**Usage:** Type `sitepref` in an `.isml` file

**Generated Code:**
```isml
${dw.system.Site.getCurrent().getCustomPreferenceValue('${1}')}
```

---

#### `globalpref` — Global System Preference
Access global system preferences with existence checking.

**Usage:** Type `globalpref` in an `.isml` file

**Generated Code:**
```isml
${'${pref}' in dw.system.System.getPreferences().getCustom() ? dw.system.System.getPreferences().getCustom()['${pref}'] : ''}
```
