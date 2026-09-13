# The Zone FPV maps

Maps of real places for [The Zone](https://store.steampowered.com/app/3491280/), built from Estonian open
geodata by the pipeline in [lightheaded/the-zone-fpv-maps](https://github.com/lightheaded/the-zone-fpv-maps). This wiki is the picture house:
every map has a page with its whole camera tour. The facts live in the repository.

| Map | Area | Buildings | Triangles | File | Pictures |
|-----|------|-----------|-----------|------|----------|
| [`tartu`](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu) | 81 km2 | 23,745 | 2.87 M | 126 MB | 4 |
| [`tartu-old-town`](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-old-town) | 1 km2 | 549 | 0.55 M | 26 MB | 6 |
| [`tartu-ulejoe`](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-ulejoe) | 1 km2 | 883 | 0.54 M | 26 MB | 4 |
| [`tartu-vaksali`](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-vaksali) | 1 km2 | 776 | 0.55 M | 27 MB | 5 |
| [`tartu-annelinn-test`](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-annelinn-test) | 1 km2 | 145 | 0.51 M | 23 MB | 5 |

## One picture of each

**[tartu](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu)**

[![tartu](https://raw.githubusercontent.com/lightheaded/the-zone-fpv-maps/main/docs/screenshots/tartu-tour-2-cruise.jpg)](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu)

**[tartu-old-town](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-old-town)**

[![tartu-old-town](https://raw.githubusercontent.com/lightheaded/the-zone-fpv-maps/main/docs/screenshots/tartu-old-town-tour-2-raekoja-plats.jpg)](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-old-town)

**[tartu-ulejoe](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-ulejoe)**

[![tartu-ulejoe](https://raw.githubusercontent.com/lightheaded/the-zone-fpv-maps/main/docs/screenshots/tartu-ulejoe-tour-2-peetri-kirik.jpg)](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-ulejoe)

**[tartu-vaksali](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-vaksali)**

[![tartu-vaksali](https://raw.githubusercontent.com/lightheaded/the-zone-fpv-maps/main/docs/screenshots/tartu-vaksali-tour-2-tartu-mill.jpg)](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-vaksali)

**[tartu-annelinn-test](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-annelinn-test)**

[![tartu-annelinn-test](https://raw.githubusercontent.com/lightheaded/the-zone-fpv-maps/main/docs/screenshots/tartu-annelinn-test-tour-2-landmark-1.jpg)](https://github.com/lightheaded/the-zone-fpv-maps/wiki/tartu-annelinn-test)

## Where every picture comes from

A map carries three kinds of picture.

- **The preview** is the ground texture from above, with every roof marked red.
  The build writes it.
- **The tour** comes from `fpv-maps tour`. It flies a camera over the built glTF
  file and renders the frames offline. The geometry, the ground texture and the
  spawn point are the true ones. There is no shadow, no vegetation and no in-game
  material, so a tour picture shows the shape of a map, not the look of a flight.
- **The in-game picture** comes from a person who flies the map. The game has no
  free camera and no command line option that loads a map, so no script can make
  one.

## Get a map

1. Download the `.glb` file of a map from the [newest release](https://github.com/lightheaded/the-zone-fpv-maps/releases/latest).
2. Open the game folder of The Zone.
3. Create `custom_maps/<name>/` and put `<name>.glb` in it. The folder name and the
   file name must be equal.
4. Start the game and open Play Offline. The map stands under the custom maps.

## Read more

- [README](https://github.com/lightheaded/the-zone-fpv-maps#readme): what the project is and how to build a map.
- [docs/maps.md](https://github.com/lightheaded/the-zone-fpv-maps/blob/main/docs/maps.md): the inventory,
  with the box, the spawn point and the source data of every map.
- [docs/decisions.md](https://github.com/lightheaded/the-zone-fpv-maps/blob/main/docs/decisions.md): every
  decision and its reason.
- [docs/the-zone-format.md](https://github.com/lightheaded/the-zone-fpv-maps/blob/main/docs/the-zone-format.md):
  what the game loads, and what the engine can do.
