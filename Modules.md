**ngseed** uses a modular paradigm according to which each component should be isolated into a module.

Here is example of how modules should be into a project:

- modules/
   - common
   - moduleA
   - moduleB
   - resources
   - ui

### "common" module
The "common" module is actually a place for collection of small modules - a container for most used global directives, filters and services.

As a rule when project is already under development, it's likely to see there `directives.js` and `filters.js` files. Some large directives or filters should be placed into own file in `common` folder like `common/reset-form-directive.js`.

### "ui" module
Just like a "common" module, this one is a container for sub-modules that solve ui/ux problems. For example, sub-module "ui/menu" is a standalone module that introduces menu directive.

### ModuleA..Z
All modules in **ngseed** should be defined in a certain way.

**Structure**

Every module has:
- `index.js` -- *loader/entry point. It's used to include the module into another module*
- `module.js` -- *module definition and setup of external dependencies*
- Other module components go into own files -- *services, directive, filters, templates and etc*
- [Sub-modules](asf) if needed

**Naming**

Name of a module and its files is no less important than the structure itself. Try your best to find a good condensed name that describes exactly what a module is doing. For example we want create a module that has own page with calendar, so name of module will be `calendar` (simple one, huh?).