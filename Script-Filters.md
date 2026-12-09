# Script Filters

Choose **Generation settings** (⚙️) → **Filter** → **Script** to run a built-in preset or write a JavaScript filter. Run scripts from sources you trust. They execute in the app's browser context and can change generation settings.

## Run a preset

Select **Ringed planet**, turn on **Enable filter**, and click **Generate**. The preset searches for a planetary body with at least one ring. With default generation settings and seed `apoapsis-wiki`, Apoapsis 2.0.0 finds a match on attempt 5. Select the ringed body in **Navigation** and expand its **Rings** section in Inspector. The matching script is [rings.js](https://github.com/RedReaper420/apoapsis/blob/main/filters/rings.js).

## Write a filter

| Slot | When it runs | What to use it for |
| --- | --- | --- |
| **Pre-generation script** | Once before the first attempt | Adjust the attempt limit or set up the search. The default limit is 1,000. |
| **Predicate** | On each visited body of each generated candidate until a match | Inspect `body` and call `finish()` to mark the search successful. |
| **Post-generation script** | Once after a match or after the limit is reached | Inspect the final candidate via `this.system`. A cancelled search skips this slot. |

The predicate visits the system hierarchy, including the members of binary pairs and their orbiting bodies. It can use `T` for body classes, type constants, and units. The **Ringed planet** preset uses this predicate:

```js
if (body instanceof T.Planet && body.rings.length > 0) {
    finish();
}
```

For a short trial, put `attemptsLimit = 100;` in **Pre-generation script**. Use **Generation status** to confirm a match. If a Script search reaches the limit, the app reports failure and displays the last candidate. **Stop filter** keeps the previous system. See [the generation loop](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js#L313) for the scope of each script slot.

## Add a preset to the repository

1. Put the predicate in `filters/my_group/my_filter.js`. Add `my_filter.pre.js` and `my_filter.post.js` in the same directory for any optional slots.
2. Add an entry in the appropriate group's `scripts` array in [`filters/_filters.json`](https://github.com/RedReaper420/apoapsis/blob/main/filters/_filters.json). A new group has `thumb`, `groupName`, and `scripts` fields.

| Field | Value |
| --- | --- |
| `thumb` | Icon displayed in the preset selector. Existing entries use emoji and small HTML fragments. |
| `name`, `desc` | Display name and the conditions the preset matches. |
| `rarity` | Estimated attempts per match, displayed as `1/N`. Measure it on repeated searches with documented settings. |
| `script` | Path relative to `filters/`, without extension or slot suffix, such as `my_group/my_filter`. |
| `pre`, `post` | Booleans indicating which optional files to load. |

Reload the app, select the new preset, check that all its slots load, and run it. Compare the result in Inspector with the predicate. The [preset directory](https://github.com/RedReaper420/apoapsis/tree/main/filters) includes examples with and without pre-generation scripts.

Keep custom snippets in separate files if you want to use them later. [Settings JSON](Quick-Start#save-reload-or-share) stores the visual Builder configuration when Builder is selected.
