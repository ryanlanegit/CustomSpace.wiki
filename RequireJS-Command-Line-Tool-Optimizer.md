# RequireJS Command Line Tool Optimizer
[r.js](CustomSpace\build\r.js) is a command line tool for running JavaScript scripts that use the [Asynchronous Module Definition API (AMD)](https://github.com/amdjs/amdjs-api/blob/master/AMD.md) for declaring and using JavaScript modules and regular JavaScript script files.

It is part of the [RequireJS project](http://requirejs.org), and works with the RequireJS implementation of AMD.

r.js is a single script that has two major functions:
* Run AMD-based projects in [Node](http://requirejs.org/docs/node.html) and Nashorn, Rhino and xpcshell.
* Includes the [RequireJS Optimizer](http://requirejs.org/docs/optimization.html) that combines scripts for optimal browser delivery.
## Optimizer

### What makes it special

The optimizer is better than using a plain concatenation script because it runs
require.js as part of the optimization, so it knows how to:

* Use [Loader Plugins](http://requirejs.org/docs/plugins.html) to load non-script
dependencies and inline them in built files.
* [Name anonymous modules](http://requirejs.org/docs/api.html#modulename).
If your optimization step does not do this, and you use anonymous modules, you
will get errors running the built code.

### Relative path resolution rules

In general, if it is a path, it is relative to the build.js file used to hold the build options, or if just using command line arguments, relative to the current working directory. Example of properties that are file paths: appDir, dir, mainConfigFile, out, wrap.startFile, wrap.endFile.

For **baseUrl**, it is relative to **appDir**. If no appDir, then baseUrl is relative to the build.js file, or if just using command line arguments, the current working directory.

For **paths** and **packages**, they are relative to **baseUrl**, just as they are for require.js.

For properties that are module IDs, they should be module IDs, and not file paths. Examples are **name**, **include**, **exclude**, **excludeShallow**, **deps**.

#### Full Documentation

Full documentation for RequireJS Optimization can be found at [https://requirejs.org/docs/optimization.html](https://requirejs.org/docs/optimization.html).

## Version Note
The [r.js](\build\r.js) provided in this repo is a modified version 2.3.5 that provides additional configurations options for Source Map generation.
**Note** A modified version 2.3.5 of r.js is included in this repo.

If needed, r.js can be downloaded directly from the source [r.js repo](https://github.com/requirejs/r.js) or installed via npm:
```
npm install requirejs
```