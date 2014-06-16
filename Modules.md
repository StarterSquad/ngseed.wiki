**ngseed** use modular paradigm and each module should be isolated. 

The basic modules structure is:

* modules/
   * common
   * moduleA
   * moduleB
   * ui

### "common" module
The "common" module is actually abstract module and isn't isolated. It is just a container for most used global directives, filters and services.

As a rule, in a middle of development there are already `directives.js` and `filters.js`. Some directives or filters are large and it migrated to own file in `common` folder like `common/reset-form-directive.js`

### "ui" module
If "common" module is abstract container for files then "ui" module is a container for sub-modules that solve ui/ux problems. For example, sub-module "ui/menu" is a standalone module that adds menu support into your app.

### ModuleA..Z
All others real modules should be defined in a special way.

**Naming**