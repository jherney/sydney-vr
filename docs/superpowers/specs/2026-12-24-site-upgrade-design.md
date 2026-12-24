# Virtual Sydney upgrade: design and work split

**Why:** people open this link on a phone or laptop; the first minute should look like Sydney and be easy to move around in.
**Approved scope:** all six items below. **Approach:** upgrade the existing single `index.html` in place (a rewrite or a build step would add risk and tooling for no visitor benefit).

1. **Opening:** short glide over the harbour landing on the sunlit side of the Big Fiddle; skippable; off for reduced motion and for share links.
2. **Streets:** storefronts, windows, doors at believable scale, sidewalks, road markings; labels readable and hidden behind buildings.
3. **Atmosphere:** smooth sky with sun and clouds, livelier water with reflected light, distinct golden dusk and lit-up night.
4. **Phone layout:** scene nearly full-screen, slim title, small button bar, places and search in a slide-up sheet.
5. **Sound:** optional waves, gulls, wind; off until turned on.
6. **Unchanged:** map data, landmarks, `#v=` share links, keyboard controls, VR support. Single page, nothing to install, no noticeable slowdown.

## Global constraints
- Only `index.html` changes. three.js stays at 0.160.0 from the same URL. No new network requests, libraries or image/audio files.
- Never edit the `GEO` or `BLD` data lines.
- Do not add or remove calls to the seeded `rng()/rand()/pick()` before or inside existing world generation: it would reshuffle the city. Use `hash()` or `Math.random()` for new variation.
- No invented business names on storefronts. No added facts about real places.
- Every shader must also work in WebXR (use `cameraPosition`, built-in matrices).
- Touch only your own area, keep edits local, match the file's compact style, so three branches merge cleanly.

## Ownership and shared names
| Area | Owns |
|---|---|
| Atmosphere | renderer/light setup, sky dome, stars, terrain material, water, `TOD`/`cur`/`applyTod`/`cycleTod`, lamp glow material, Big Fiddle materials |
| Streets | `Ribbon`, roads/boardwalk, real-building block, lamp *positions* and posts, labels (creation and per-frame update), welcome-dialog building note |
| Interface | all CSS and HTML except that note, input handlers, flights/tour, places list, help, minimap placement, share-link writer, sound |

`cur.lamp` (0 day to 1 night) and `cur.win` (window glow) keep their names and meaning; materials in `ALL_WALLS` get `emissiveIntensity = cur.win`. Streets defines its own `uNight = {value:0}` and sets it from `cur.lamp` in `update()`.
`flight` keeps `{from,to,t,dur,arc}` and gains optional `path(t)` and `end()`.
