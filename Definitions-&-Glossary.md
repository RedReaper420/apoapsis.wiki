
## Planet classification/categorization

Definitions that can be seen in "Classification" field in planet inspector (`category` property of a planet's instance):

### By temperature

Assigned by the average surface temperature:
* $\color{darkblue}\textsf{Super-cold}$**:** below 110K (<-163°C). Chosen after methane's boiling point (-161.58°C).
* $\color{blue}\textsf{Cold}$**:** below 260K (<-13°C). Chosen after 18%-salty water's freezing point. For the info, common sea water is ~3.5% salty and freezes at -1.9°C, and Dead Sea's water salinity gets up to 35%, with freezing point at -20°C.
* $\color{green}\textsf{Temperate}$**:** below 360K (<87°C). Chosen after assumption that at normal conditions, with such temperature most of the water will turn into vapor.
* $\color{orange}\textsf{Hot}$**:** below 800K (<527°C). See the note further.
* $\color{red}\textsf{Super-hot}$**:** 800K and above (>527°C). Chosen after the [Draper point](https://en.wikipedia.org/wiki/Draper_point): above ~525°C things start to glow in visible light.

### By composition

* For terrestrial planets (classes can be combined):
  * **[Chtonian](https://en.wikipedia.org/wiki/Chthonian_planet):** mass >= 7.5 M⊕ and SMA☉ <= 0.1. Assumed that if a massive (terrestrial) planet is placed very close to a star, its gaseous envelope (which normally should've been accumated) must've been stripped by violent solar radiation. Thus, "a gas dwarf/giant who lost its envelope - a chtonian planet".
  * **[Oceanic](https://en.wikipedia.org/wiki/Ocean_world):** ice amount in the planet's interior is 10% and above.
  * **[Iron](https://en.wikipedia.org/wiki/Iron_planet):** iron amount in the planet's interior is 60% and above.
  * **[Coreless](https://en.wikipedia.org/wiki/Coreless_planet):** iron amount in the planet's interior is below 1%.
* For gaseous planets:
  * Ice amount in the envelope below 40%: "**[gas](https://en.wikipedia.org/wiki/Gas_giant)** (planet)".
  * Ice amount in the envelope between 40% and 60%: "**hybrid** (planet)". Still, internall classification is binary: `ice >= 50% ? "ice" : "gas"`.
  * Ice amount in the envelope above 60%: "**[ice](https://en.wikipedia.org/wiki/Ice_giant)** (planet)".
* For brown dwarfs:
  * [Spectral class](https://en.wikipedia.org/wiki/Brown_dwarf#Classification_of_brown_dwarfs) from M7 to Y2, based on the brown dwarf's effective temperature.

### By mass

* For terrestrial planets:
* For gaseous planets:
  * For ice planets:
  * For gas planets:
* For brown dwarfs:
  * Low-mass: below 20650 M⊕ (~65 M♃).
  * High-mass: 20650 M⊕ and above. Chosen after the mass threshold after which a brown dwarf [can burn lithium](https://en.wikipedia.org/wiki/Brown_dwarf#Lithium_test).
