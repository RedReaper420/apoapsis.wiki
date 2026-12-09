# Quick Start

Open [Apoapsis](https://redreaper420.github.io/apoapsis/) in a modern browser with WebGL support. For local hosting, serve the repository with a static HTTP server. For example, run `python -m http.server 8000` from the project root and open `http://localhost:8000/`.

## Generate and explore a system

1. Click **Generate**. Leave **Seed** empty for a new random system on each click, or enter a seed in **Generation settings** (⚙️) to reuse it.
2. Click a body in **Navigation** or select it in the view. **Inspector** shows its role, physical properties, and orbit. The sections depend on the selected body.
3. Use the view buttons to switch between the perspective **Normal view**, the orthographic **Top-down view**, and **Schematic view**, a diagram of the system hierarchy. Select a body on the schematic to open its profile.
4. In Normal or Top-down view, drag to rotate the camera and scroll to zoom. On a touchscreen, drag with one finger and pinch to zoom. Double-click empty space with a mouse or tap it on a touchscreen to frame the parent system. Repeat to return to the full system.
5. Use the pause/play button and speed slider along the bottom to control orbital motion. **Surface lock** (🔒) follows the rotation of the selected body. The other display buttons control effects and overlays such as lighting, atmospheres, magnetic fields, orbits, and trails.

<details>
<summary><b>See the Girecus–Jax system in all three views</b></summary>

The screenshots use the same system as the [rocky circumbinary planet example](Generation-Filters#find-a-rocky-planet-orbiting-two-stars).

**Normal view**

![Perspective view focusing on Pracus with its Inspector profile open](https://github.com/user-attachments/assets/c661abc5-c271-450b-a284-c51f1c0a7660)

**Top-down view**

![The orbits of the Girecus–Jax system seen from above](https://github.com/user-attachments/assets/fbd5d672-d485-43a4-9d97-b8ba7ceae7e5)

**Schematic view**

![Diagram of the stars, planets, and moons of the Girecus–Jax system with Pracus selected](https://github.com/user-attachments/assets/1d745443-16fb-4a51-a6cd-b39d691a5108)

</details>

## Change generation settings

Open **Generation settings** (⚙️). Changes apply when you click **Generate**.

| Tab | What it controls |
| --- | --- |
| **Filter** | Search for matching systems using [Builder or Script](Generation-Filters). |
| **Stars** | Binary star chance, mass range and sampling, metallicity, and system age. |
| **Planets' orbits** | S-type and P-type orbit settings, migration, Grand Tack, and the Hill safety factor. |
| **Planets** | Planet count, solid material and water ice in the disk, bonus giant impacts, binary planet chance, and life chance. |

To regenerate the same system, use its actual seed, the same generation settings, and the same Apoapsis version. After a Builder search, **Copy result seed** copies the seed of the matching attempt. To generate that system directly, paste the result seed into **Seed**, disable the filter, and click **Generate**. See [Generation Overview](Generation-Overview#seeds-and-reproducibility).

## Save, reload, or share

| File | Where to use it | What it contains |
| --- | --- | --- |
| **System JSON** | **Save system** and **Load system** in the top bar | A generated system with its bodies and generation settings. Load this file to reopen the saved system. |
| **Settings JSON** | **Save settings** and **Load settings** in Generation settings | Parameters for a future generation, including the seed fields and the Builder configuration when Builder is selected. Click **Generate** after loading. Keep custom Script snippets in separate files. |
| **HTML report** | **Save document** in the top bar | A standalone system schematic, navigation list, and body profiles. Open the downloaded HTML file in a browser to read it offline. |
