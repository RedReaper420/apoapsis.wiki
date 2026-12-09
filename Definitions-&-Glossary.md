# Definitions & Glossary

The terms below describe the classifications and measurements used by Apoapsis 2.0.0. In Inspector, **Type** describes the body, **Role** describes its place in the system, and a planetary **Classification** combines temperature, composition, and mass labels.

## Star system types

| Type | Stars | Hierarchy |
| --- | ---: | --- |
| **Single** | 1 | One star. |
| **Binary** | 2 | Two stars in a close pair or on a wide orbit. |
| **Triple** | 3 | A close pair and a single star on a wide orbit. |
| **Quadruple** | 4 | Two close pairs on a wide orbit. |

## Body roles and orbits

- The **barycenter** is the shared center of mass of two bodies. Inspector gives each primary and secondary component its own orbit and shows the **mutual orbit** on the pair's profile. The mutual semi-major axis describes the relative orbit of the two components.
- An **S-type orbit** goes around one star in a binary. A **P-type orbit** goes around the stellar pair. Inspector calls a planet on the latter orbit a **circumbinary planet**.
- A **moon** orbits a planet or a planetary pair. A **circumbinary moon** orbits both planets in a pair. The planets making up the pair have roles **Primary binary component** and **Secondary binary component**. For generated moons, **Moon origin** can show impact debris, circumplanetary or circumbinary disk, or likely capture.
- A **binary planet** is modeled as a pair orbiting a barycenter. The companion generator uses a nominal threshold of **1:25** (0.04) and samples the companion's initial mass relative to the primary's core. A large envelope can make the final companion-to-primary mass ratio smaller than 1:25. Apoapsis still represents that system as a planetary pair. The **Massive moon** Script preset searches for examples. [Body roles](https://github.com/RedReaper420/apoapsis/blob/main/js/data/body-role.js) · [Companion generation](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/moon-system-gen.js#L207)

## Planet types

Here **envelope** means the bulk layer used to classify giant planets. A **Terrestrial** planet can have a surface atmosphere.

| Envelope | Total mass (M⊕) | Type |
| --- | ---: | --- |
| None | Any | **Terrestrial** |
| Gas-rich | < 15 | **Gas Dwarf** |
| Ice-rich | < 15 | **Mini-Neptune** |
| Gas-rich | 15 ≤ M < 4,100 | **Gas Giant** |
| Ice-rich | 15 ≤ M < 4,100 | **Ice Giant** |
| Present | ≥ 4,100 (≈ 12.9 M♃) | **Brown Dwarf** |

At formation, the giant model chooses between the gas-rich and ice-rich branches. After a merger, it recomputes the type from the combined mass and envelope, using a gas fraction below 50% for the ice-rich branch. [Envelope formation](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/giants/giants.js) · [Merger rules](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/migration-sim.js#L404)

## Planet classification

### Temperature

The label uses the modeled mean surface temperature for terrestrial worlds and the modeled effective temperature for giants.

| Label | Temperature T (K) |
| --- | ---: |
| Super-cold | T < 110 |
| Cold | 110 ≤ T < 250 |
| Temperate | 250 ≤ T < 370 |
| Hot | 370 ≤ T < 800 |
| Super-hot | T ≥ 800 |

### Composition

| Body | Label | Rule |
| --- | --- | --- |
| Terrestrial | **Chtonian** | Mass ≥ 7.5 M⊕ and normalized stellar semi-major axis ≤ 0.1. |
| Terrestrial | **Oceanic** | Core ice fraction ≥ 10%. Surface liquids and coverage are shown separately in **Ocean**. |
| Terrestrial | **Iron** | Core iron fraction ≥ 60%. |
| Terrestrial | **Coreless** | Core iron fraction < 1%. |
| With an envelope, below brown dwarf mass | **Gas** | Envelope ice fraction < 40%. |
| With an envelope, below brown dwarf mass | **Hybrid** | Envelope ice fraction from 40% to 60%, inclusive. |
| With an envelope, below brown dwarf mass | **Ice** | Envelope ice fraction > 60%. |
| Brown dwarf | **Spectral class** | M, L, T, or Y subtype determined from the temperature corresponding to the body's intrinsic heat flux. |

Terrestrial composition labels can be combined. The [classification rules](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/planet-gen.js#L949) live in the planet generator. The [brown dwarf spectral class](https://github.com/RedReaper420/apoapsis/blob/main/js/generators/giants/thermal.js#L169) uses the giant thermal model.

### Mass

| Type family | Label | Total mass (M⊕) |
| --- | --- | ---: |
| Terrestrial | Asteroid | M < 0.0001 |
| Terrestrial | Micro-Earth | 0.0001 ≤ M < 0.02 |
| Terrestrial | Sub-Earth | 0.02 ≤ M < 0.2 |
| Terrestrial | Earth | 0.2 ≤ M < 2 |
| Terrestrial | Super-Earth | 2 ≤ M < 10 |
| Terrestrial | Mega-Earth | M ≥ 10 |
| Gas Dwarf, Mini-Neptune, Gas Giant, or Ice Giant | Sub-Neptune | M < 10 |
| Gas Dwarf, Mini-Neptune, Gas Giant, or Ice Giant | Neptune | 10 ≤ M < 20 |
| Mini-Neptune or Ice Giant | Super-Neptune | 20 ≤ M < 90 |
| Mini-Neptune or Ice Giant | Mega-Neptune | M ≥ 90 |
| Gas Dwarf or Gas Giant | Sub-Saturn | 20 ≤ M < 90 |
| Gas Dwarf or Gas Giant | Jupiter | 90 ≤ M < 630 |
| Gas Dwarf or Gas Giant | Super-Jupiter | 630 ≤ M < 4,100 |
| Brown Dwarf | Low-mass brown dwarf | 4,100 ≤ M < 20,650 |
| Brown Dwarf | High-mass brown dwarf | M ≥ 20,650 (≈ 65 M♃) |

## Reading Inspector

- **Semi-major axis** measures half the major axis of the orbital ellipse. **Periapsis** and **apoapsis** are the closest and farthest orbital distances.
- **Rotation period** is one spin relative to inertial space. The **synodic day** measures the cycle of the star in the sky. A synchronous body can have an infinite synodic day with respect to the star.
- **Incident stellar flux** is incoming starlight per unit area. **Absorbed stellar flux** accounts for the reflected fraction. For giants, the effective temperature also includes intrinsic and tidal heating.
- **Earth Similarity Index (ESI)** combines radius, density, escape velocity, and surface temperature. Check the **Ocean**, **Atmosphere**, and **Life** fields for the corresponding model outcomes.
- An **eyeball world** has a localized star-facing region with a different surface phase, such as thawed or evaporated volatiles or molten rock. **Ocean** can list separate liquid and ice coverage for these worlds.

See [Generation Overview](Generation-Overview) for where these properties enter the model.
