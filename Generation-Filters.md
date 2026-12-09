# Generation Filters

A filter searches generated systems until it finds a match, reaches the attempt limit, or you stop it. Open **Generation settings** (⚙️) → **Filter** and choose a **Filter mode**.

- **Builder** lets you choose a target and combine conditions in the interface.
- **Script** runs a preset or a trusted JavaScript snippet. See [Script Filters](Script-Filters).

Turn on **Enable filter** and click **Generate** to start the search.

## Build a filter

1. Under **Find at least one**, select **Planet**, **Moon**, **Binary planet component**, **Any planetary body**, or **Star**. Choose a **System type** if you want to restrict the number of stars in the system.
2. Use **Add condition** to add a field, comparison, and value. All conditions in the main list must pass on the same target body. Use **Add alternatives** to create a group in which any one condition can pass. The group must pass along with the other conditions in the list.
3. Add conditions on related bodies as needed. The options depend on the target.

| Option | What it matches |
| --- | --- |
| **Filter moons** | Counts the target's direct moons that satisfy all moon conditions. Choose **At least**, **Exactly**, or **At most**. Leave the condition list empty to count all of those moons. |
| **Filter host star** | Restricts the orbit to one star or a stellar pair. Around a pair, either star can satisfy the conditions, and all the conditions must pass on that same star. |
| **Filter parent body** | Restricts the planet or planet pair a moon orbits. |
| **Filter binary companion** | Applies conditions to the other planet in a binary pair. |

A **Moon** target includes moons that orbit a planet pair. The two planets making up that pair are **Binary planet components**. See [Definitions & Glossary](Definitions-%26-Glossary#body-roles-and-orbits).

## Find a rocky planet orbiting two stars

1. Select **Planet** under **Find at least one** and leave **System type** set to **Any**.
2. Add **Planet type** → **Is** → **Terrestrial**.
3. Enable **Filter host star** and set **Stellar orbit** to **Around a stellar pair**. Leave the host-star conditions empty.
4. With the default generation settings and seed `apoapsis-wiki`, enable the filter and click **Generate**. Apoapsis 2.0.0 finds **Pracus** on attempt 3, with result seed `apoapsis-wiki#attempt2`.

This selects a planet orbiting both stars. The **System type** control checks the number of stars in the whole system.

## Find a gas giant with at least two large moons

1. Select **Planet** and add **Planet type** → **Is** → **Gas Giant**.
2. Enable **Filter moons** and set **Matching moon count** to **At least** `2`.
3. Add a moon condition **Mass** → **≥** → `1` and select **M☾** (lunar masses).
4. With the default generation settings and seed `apoapsis-moons-6`, enable the filter and click **Generate**. Apoapsis 2.0.0 finds **Flaclo** on the first attempt. Each counted moon meets the mass threshold on its own.

## Attempts and result seeds

Builder defaults to **1,000** attempts, with a range of **100–100,000**. **Generation status** shows progress and the outcome. With a fixed seed, the first attempt uses that seed and subsequent attempts append `#attempt1`, `#attempt2`, and so on. An empty seed lets the generator pick a fresh random seed for each attempt.

On a match, Builder opens the new system, selects the matching body, and offers **Copy result seed**. If Builder exhausts the limit, the previously displayed system remains open. Use **Stop filter** to cancel a search and keep the previous system. To repeat a search, use the same base seed, settings, filters, and app version. To generate the matching system directly, use the result seed with the filter disabled.
