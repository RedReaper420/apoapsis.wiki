
## Generation overview

_See [system-gen.js](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js)_

## "The Butterfly Effect"

Only one instance of PRNG is currently being used in the system generation process. Every time when PRNG is called, it returns a random value and increments the seed value internally. Thus, any change in number of calls at one stage of the generation significantly alters the outcome of all following operations. Until the sub-seeding has not been implemented, systems generated with the same seed but with different generators will continue to be drastically different.

## Generation settings setup

Generation settings implementation is spread out across multiple different spots inside the project.

* Default values _constants_ inside the **[consts.js](https://github.com/RedReaper420/apoapsis/blob/main/js/data/consts.js)**.
* _Enum_ for a setting's value change event, with an assigned setting name _string_ inside the **[events.js](https://github.com/RedReaper420/apoapsis/blob/main/js/data/events.js)**.
* A setting _element_ description inside the **[settings.js](https://github.com/RedReaper420/apoapsis/blob/main/js/ui/settings.js)**, takes _enum_ and _constants_ from above.
* _Properties_ definition for the `GeneratorSettings` class inside the **[types.js](https://github.com/RedReaper420/apoapsis/blob/main/js/data/types.js)**. _Properties_ should be named exactly like the enum's _string_ value.
* Events _subscriptions_ for the generator inside the **[system-gen.js](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js)**. _Properties_ and events _enums_ are used.
* _Properties_ inside the code of generator's modules. Example: **[star-gen.js](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/star-gen.js)**.

## Global-scope variables and functions

The followings variables are exposed to the global scope (available by `window.` in your browser's console):

* `apoapsis_generator` - the system generator instance (**[system-gen.js](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js)**).
* `apoapsis_renderer` - the renderer instance (**[renderer.js](https://github.com/RedReaper420/apoapsis/blob/main/js/renderer/renderer.js)**).
* `apoapsis_system` - the instance of a currently generated system (**[types.js](https://github.com/RedReaper420/apoapsis/blob/main/js/data/types.js)**).
* `apoapsis_version()` - returns current app version.