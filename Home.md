Welcome to the Apoapsis wiki!

## Global-scope variables and functions

The followings variables are exposed to the global scope (available by `window.` in your browser's console):

* `apoapsis_generator` - the system generator instance (**[system-gen.js](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js)**).
* `apoapsis_renderer` - the renderer instance (**[renderer.js](https://github.com/RedReaper420/apoapsis/blob/main/js/renderer/renderer.js)**).
* `apoapsis_system` - the instance of a currently generated system (**[types.js](https://github.com/RedReaper420/apoapsis/blob/main/js/data/types.js)**).
* `apoapsis_version()` - returns current app version.