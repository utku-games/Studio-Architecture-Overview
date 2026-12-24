# utku-games Studio: Architecture Overview

> A public, high-level overview of how the utku-games studio is put together.
> Game repositories are private; this describes the architecture and the rules, not their code.

<a href="https://utku-games.github.io/Studio-Architecture-Overview/architecture.html">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/utku-games/Studio-Architecture-Overview/main/images/studio-map-dark.png">
    <img alt="Interactive map of the utku-games studio" src="https://raw.githubusercontent.com/utku-games/Studio-Architecture-Overview/main/images/studio-map-light.png">
  </picture>
</a>

**[Open the interactive studio map](https://utku-games.github.io/Studio-Architecture-Overview/architecture.html)**

utku-games is a **one-studio, many-games** setup. Nine games run on two runtimes, the **browser** (three.js, on
utku-engine) and **Godot 4** (on the utku-godot addon). None of them carries its own copy of the shared work: models
come from one **asset pipeline**, are published to one **asset store**, and each game **pins** the versions it uses.
**gaming-hq** holds no game code. It holds the standards every game follows, the register of what each game pins, the
pipeline rules and the **bus**, an append-only log of every release, publish and pin.

The guiding idea is **one way in for every asset and one bar for every release**: assets move only from the
pipeline through the store to a game, and a release ships only after a blind review against reference images, a
frame-rate gate and its budgets.

---

## Studio map

The interactive map at **[utku-games.github.io/Studio-Architecture-Overview/architecture.html](https://utku-games.github.io/Studio-Architecture-Overview/architecture.html)** shows
gaming-hq and the documents it holds, the shared repos, the two runtimes and the games on them, the asset pipeline
from source to load, the quality gate, the bus events and where each game ships. Click a node to see everything it
connects to.

---

## How an asset gets into a game

1. **Source.** A model is built by script in Blender, made with a character maker, or taken from a CC0 library
   (Poly Haven, ambientCG, Kenney, Quaternius, KayKit). No paid packs and no AI 3D generators.
2. **Pipeline (utku-models).** Scale, origin and axes fixed, LODs built, textures compressed, budgets checked, and a
   test render in both runtimes.
3. **Publish (utku-assets).** A new tagged version with a manifest entry for every asset: source, author, licence,
   triangles, texture sizes and tags. An `asset.published` event goes on the bus.
4. **Pin (the game).** The game names the store version it uses, and a `game.pinned` event goes on the bus.
5. **Load (the runtime).** utku-engine or utku-godot fetches the pinned ids and reads them by manifest. Release
   builds refuse placeholders.

## How a release gets approved

- **References set the bar.** Each game has three to five reference screenshots, picked by the owner, that it must
  reach. They stay on the owner's machine and are never committed or copied.
- **Blind review.** Fixed review cameras are captured headless. Three fresh reviewers score unlabelled before and
  after sets against the references, on composition, assets, materials, lighting, atmosphere, characters and
  performance. The median is the score, and a scene the new version loses by majority is fixed or reverted.
- **Frame-rate gate and budgets.** Release frame rates are measured on a quiet machine, one capture at a time, and
  each game has limits on triangles, download size and draw calls.
- **Git flow.** Feature branches go into `develop` by pull request; every release is a tagged merge into `main`
  with a GitHub release, and browser games deploy once per release.

---

## Design principles

- **One way in.** Tools never hand files to a game; everything passes through the versioned store.
- **Pin, don't copy.** Games pin engine and asset versions, so a shared change never moves a game until it opts in.
- **Announce, don't poll.** Every release, publish and pin is a line on the bus, so no repo needs to read another.
- **Measure the look.** Visual work is judged blind against references, not by the person who made it.
- **Pure core, thin I/O.** Logic stays testable and separate from rendering, files and network.

---

## System shape (conceptual)

```
   CC0 libraries    Blender scripts    character makers
          \               |               /
           +---------------+--------------+
                           |
                 utku-models  (pipeline)
                           |  publish
                 utku-assets  (versioned store)
                    /                  \
          utku-engine (three.js)    utku-godot (Godot 4 addon)
             |                          |
     browser games                Godot games          pin and load
             \                          /
              +--- review capture -----+
                           |
     blind review against references, fps gate, budgets
                           |
          tagged release: GitHub release, Vercel, desktop builds

   every release, publish and pin  -->  gaming-hq bus (append-only)
```

---

## Tech

TypeScript · three.js · Vite · Vitest · Godot 4 · GDScript · Python · Blender · glTF · GitHub Actions · Vercel

---

*This overview intentionally omits implementation details. Game repositories are private.*

## Contents

- [architecture.html](architecture.html): the interactive map, one self-contained page with no external scripts.
- [images/](images/): light and dark previews of the map, rendered from the page.
