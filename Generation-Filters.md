## What is a filter?

Filters are pure JS snippets evaluated in the generation loop (study **[system-gen.js](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js)** file). A filter consists of one mandatory script, two optional scripts, and a JSON entry (see **[_filters.json](https://github.com/RedReaper420/apoapsis/blob/main/filters/_filters.json)**).

Three script slots are:
* **Pre-generation** (_optional_) – runs once before the system generation loop.
* **Predicate / search script** (**mandatory**) – runs on every body after each system generation (attempt).
* **Post-generation** (_optional_) – runs after the generation loop.

## Adding a new filter

To add a new filter into the app, you need to:
1. Create a text file somewhere in the `filters` folder.
2. Rename it and change its extention to `.js`. [`my_filter.js`]
3. If your filter needs pre-gen and/or post-gen script(s), create files in the similar to stated above manner, only this time adding `.pre` or `.post` to the file's name. [`my_filter.js` & `my_filter.pre.js`] 
4. In `_filters.json`, add a new entry to the scripts array of the desired group. An entry has these properties:
  * `thumb`: Thumbnail, is expected to have emojis and snippets of HTML (see **[script-selector.js](https://github.com/RedReaper420/apoapsis/blob/main/js/ui/script-selector.js)**).
  * `name`: Filter's name/header in the filters list.
  * `desc`: A brief description for the filter.
  * `rarity`: An estimate of how many systems it takes on average to find the specified object. Calculated and set manually, as an average value from at least 10 successful searches.
  * `script`: path to the script from the `filters` folder and its name, without the suffix and the extention. [`my_filter`]
  * `pre`: boolean indicating if a pre-generation script is used. 
  * `post`: boolean indicating if a post-generation script is used. 