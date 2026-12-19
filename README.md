# Diplomacy Globe Game

A single-player 3D diplomacy strategy prototype on a real globe. Pick a real
nation, act against other nations, and check the real distances between
capitals before you move.

Play it here: https://alien-servant.github.io/diplomacy-globe-game/

This is prototype v0.1. It is built in small parts, one at a time. This
README describes the game only as it actually is in this repository right
now. Multiplayer is planned, not present.

## How to open it

No build step and no server are needed.

- **Online:** open https://alien-servant.github.io/diplomacy-globe-game/
- **Locally:** download `index.html` from this repository and open it in a
  web browser.

The whole game is one self-contained file, `index.html` (about 8.4 MB). The
3D globe code, the Earth textures, and the concept images are embedded in
that file. An internet connection is only needed for the display fonts; the
globe itself does not fetch a texture or a script from another site.

## How to play

1. Open the **SELECT NATION** tab, search or browse the list, and click a
   nation to claim it. You can also click a glowing capital marker on the
   globe: the first click claims your nation, later clicks set your target.
2. In the **DIPLOMACY** tab, choose a target nation and act: form an
   alliance, sign a trade deal, sanction, send a spy mission, or declare
   war. Each action changes your relation with that nation, is written to
   the command log, and (for trade) changes your treasury.
3. Press **END TURN** to advance the turn. Each new turn adds $25B of tax
   income, plus $5B for every nation that is Friendly or Allied with you,
   minus $5B for every Hostile nation and $15B for every nation you are at
   war with. The command log shows the breakdown each turn.
4. Your game saves automatically in this browser: your nation, target,
   turn, treasury, and relations are restored when you reopen the page.
   **SAVE GAME** saves on demand; **NEW GAME** clears the saved game and
   starts again at Turn 1 with $500B.
5. In the **DISTANCES** tab, pick two capitals and calculate the
   great-circle distance between them. The arc is drawn on the globe.

## What works in this build

- **Interactive 3D globe.** A real equirectangular photo of Earth (NASA Blue
  Marble). Drag to rotate, scroll to zoom, toggle auto-spin, toggle the
  day/night texture, and focus the globe on your nation.
- **Nation picker.** 48 major nations have a capital plotted at its real
  latitude and longitude, with population, GDP, and a power rating. Search
  the list, click a nation card, or click its marker on the globe.
- **Full roster.** All 195 countries (193 UN members plus Vatican City and
  Palestine) are named in the full roster. The 147 beyond the 48 plotted
  nations appear by name only and cannot be picked yet.
- **Turns and treasury.** You start on Turn 1 with $500B. Ending a turn
  adds $25B of tax, plus $5B per Friendly/Allied nation, minus $5B per
  Hostile nation and $15B per war, so relations change your income every
  turn. A trade deal adds $40B and improves relations by 15.
- **Diplomacy actions.** Alliance (+35 relation), trade deal (+15 relation,
  +$40B), sanction (−25 relation), spy mission (succeeds or is exposed, at
  random), and declare war (relation set to −100). Relations are shown as
  Allied, Friendly, Neutral, Hostile, or At War, with a numeric score
  from −100 to 100. The arc on the globe to your target changes color with
  the relation: green for Friendly/Allied, cyan for Neutral, amber for
  Hostile, and red for At War. The Diplomacy tab also shows what that
  nation adds to or costs your treasury each turn.
- **Saving in the browser.** Your nation, target, turn, treasury, and
  relations are saved automatically in this browser (local storage) after
  every pick, action, and turn, and restored when the page is reopened.
  **SAVE GAME** saves on demand and **NEW GAME** clears the saved game.
- **Real distances.** Great-circle (haversine) distance between capitals,
  shown in kilometres and miles with an estimated jet time, and drawn as a
  green arc on the globe. Example: Washington, D.C. to Beijing is about
  11,147 km. The distance from your nation to your target is also shown
  under the globe.
- **Green digital menu tabs.** World Globe, Select Nation, Diplomacy,
  Distances, and Vision Board, in the green war-room style the game was
  asked for. The Vision Board tab shows three concept frames made for this
  build.

## What is not in this build

- **No multiplayer.** There is no lobby, no other human player, and no
  server. The header says "Prototype — Single-Player", and that is what it
  is. Online multiplayer is planned for a later part.
- **No cloud or multi-device saving.** The saved game lives only in the
  browser it was saved in, on that one device. There is no account, no
  server copy, and no way to move a saved game to another browser.
- **No AI opponents, armies, or fleets.** Other nations do not take turns
  or move units. There is no combat beyond declaring war and the relation
  score changing.
- **No recorded video.** The motion preview is the live, spinning globe
  itself.

## Data and credits

- Earth texture: NASA Blue Marble equirectangular image, embedded in
  `index.html`.
- Capital coordinates: real latitude/longitude for the 48 plotted capitals.
- Distances: haversine great-circle distance between capitals.
- 3D globe: Three.js, bundled into `index.html`.

## Planned next steps

These are planned, not present: online multiplayer lobby, armies/fleet
movement, turn-based AI nations, letting every roster nation be picked,
and a recorded trailer video.
