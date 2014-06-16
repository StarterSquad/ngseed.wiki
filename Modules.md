**ngseed** use modular paradigm and each module should be isolated. 

The basic modules structure is:

- modules/
   - common
   - moduleA
   - moduleB
   - ui

### "common" module
The "common" module is actually abstract module and isn't isolated. It is just a container for most used global directives, filters and services.

As a rule, in a middle of development there are already `directives.js` and `filters.js`. Some directives or filters are large and it migrated to own file in `common` folder like `common/reset-form-directive.js`

### "ui" module
If "common" module is abstract container for files then "ui" module is a container for sub-modules that solve ui/ux problems. For example, sub-module "ui/menu" is a standalone module that adds menu support into your app.

### ModuleA..Z
All modules in **ngseed** should be defined in a special way.

**Structure**

Every basic module has:
- `index.js` -- *entry point. It's used when we include the module into another module*
- `module.js` -- *module definition and definition of external dependencies*
- Other module components -- *services, directive, filters, templates and etc*
- [Sub-modules](asf) if needed

**Naming**

Name of module and files is an important thing. For example we want create a module that has own page with calendar, So, name of module will be `calendar`