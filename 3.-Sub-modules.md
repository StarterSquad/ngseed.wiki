Sub-modules are exactly the same like usual modules, but they're used as a nested modules. For example there is `app.settings` module and it contains `app.settings.general`, `app.settings.profile` and `app.settings.notifications`.

Wherein files structure looks:

```
- modules/
  - settings/
    - general/
    - profile/
    - notifications/
    - index.js
```