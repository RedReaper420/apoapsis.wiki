# Developer Notes

## Browser console objects

| Name | What it exposes |
| --- | --- |
| `window.apoapsis_generator` | The generator instance and its current generation settings. |
| `window.apoapsis_renderer` | The renderer instance, including camera and selection state. |
| `window.apoapsis_system` | The system currently displayed, whether it came from generation or **Load system**. |
| `window.apoapsis_version()` | The version from `version.js`. |

These objects come from the [generator](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js), [renderer](https://github.com/RedReaper420/apoapsis/blob/main/js/renderer/renderer.js), and [version module](https://github.com/RedReaper420/apoapsis/blob/main/version.js).

## How a generation setting reaches the model

1. Defaults and limits live in [`consts.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/data/consts.js). [`GeneratorSettings`](https://github.com/RedReaper420/apoapsis/blob/main/js/data/types.js) holds the values used by the generator.
2. [`settings.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/ui/settings.js) builds the controls. Changes are emitted through the [event bus](https://github.com/RedReaper420/apoapsis/blob/main/js/dependencies/event-bus.js) using names from [`events.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/data/events.js). For standard controls, `setting_` prefixes the property name in the event, as in `setting_star_binary_chance`.
3. [`system-gen.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/system-gen.js) subscribes to the events and updates `GeneratorSettings`. The model reads those properties the next time it generates a system.
4. [`ui.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/ui/ui.js) handles Settings JSON. Numeric and range controls restore their values through `loadNumericSettings()`. Builder uses `readBuilderFilter()` and `loadBuilderFilter()`. The Builder configuration has a separate schema version and is validated by [`compileBuilderFilter()`](https://github.com/RedReaper420/apoapsis/blob/main/js/data/filter-builder.js).

## Saved files

- **System JSON** uses [`system-json.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/data/system-json.js) to save the body graph, settings, and relationships without renderer state. Loading restores the graph's references, typed values, rings, and history maps. The loader recognizes older representations of ring ice fraction and certain infinite values.
- **Settings JSON** stores generation parameters. `seed_user` is the user-entered seed and can be empty. `seed` records the last generation seed and supplies the placeholder on load. The optional `filter` field stores the visual Builder configuration. Keep custom Script snippets in the preset files or another separate file.
- **HTML report** is assembled by [`document.js`](https://github.com/RedReaper420/apoapsis/blob/main/js/ui/document.js) using the active system's schematic and Inspector profiles.

When extending a setting or changing a file format, test a save/load round trip through the UI and use the loaded system or settings in the next step of the workflow.
