# WW2Hex

A two-player, simultaneous-turn WWII operational wargame on hex maps. The design is in
[WW2_Hex_Game_Development_Brief.md](WW2_Hex_Game_Development_Brief.md).

![Allied artillery firing over the woods at Groesbeek, in the 3D view](docs/images/artillery-groesbeek.jpg)

| The replay, in 3D | The Market Garden campaign map |
| --- | --- |
| ![The game screen during a turn replay](docs/images/full-interface-3d.jpg) | ![The campaign map, looking north past Nijmegen to Arnhem](docs/images/campaign-map.jpg) |

**Status: Stage 5, part 1 (a legible game).**

- One player's computer runs the game host. Both players play in a web browser, each on their own
  computer.
- Both sides plan in secret and lock their orders. The turn then resolves on the host for both at
  once: two hours in twelve ten-minute steps.
- Each player watches a replay of only what their own side saw. The host never sends a browser
  anything its side should not know.
- A match ends when a side holds its objective, wipes out the other side, or the turn limit
  passes. Games are saved as you play and survive closing a browser or restarting the host.

Four scenarios:

- **Nijmegen bridges, 19–20 September 1944.** A researched but **provisional** scenario. It
  covers the US 82nd Airborne and the Guards Armoured Division against the Nijmegen garrison and
  the German counter-attacks from the Reichswald. It is played on a georeferenced 1 km hex map
  of the real ground in 1944, with supply and reinforcements. See
  [docs/stage-4-notes.md](docs/stage-4-notes.md) and [docs/research](docs/research).
- **Arnhem bridge, 17–18 September 1944.** Also researched and **provisional**: the 1st British
  Airborne Division's dash for the Arnhem road bridge against the 9th SS, the 10th SS, Division
  von Tettau and the reinforcements gathering from every direction. Its map sits directly north
  of Nijmegen's on the same hex grid. See [docs/arnhem-notes.md](docs/arnhem-notes.md) and
  [docs/research-arnhem](docs/research-arnhem).
- **Market Garden campaign, 17–20 September 1944.** The two joined: 39 turns on one map from
  Grave to Arnhem, from the landings to the evening of the Waal crossing, with XXX Corps arriving
  on the 19th. The Allies must open the whole corridor, holding the Grave, Heumen, Nijmegen and
  Arnhem bridges at once. See [docs/campaign-notes.md](docs/campaign-notes.md).
- **Synthetic test map.** Placeholder counters for engine development; nothing in it is
  historical.

## Requirements

- **Computers:** Windows or macOS, in any combination. Either can host.
- **Host player:** Node.js 22.12 or newer (developed on 24.15). Nothing else: no database, no paid
  service, no account.
- **Both players:** a desktop browser with WebGL (any current Chrome, Edge, Firefox or Safari).
- **Players in different houses:** Tailscale (free), on both computers; or, when software cannot
  be installed (work laptops), a tunnel program run from a folder on the host computer and
  nothing on the guest's. See the connection guide.

## Start

```sh
npm install
npm run host       # builds the client and starts the game host → http://localhost:8790
```

The host window prints the addresses the other player can use. On the host computer, open
http://localhost:8790/ and choose **Host a new game**. Then send the other player the invitation
link.

**[docs/connection-guide.md](docs/connection-guide.md)** covers:

- the home network, Tailscale and firewall setup;
- stopping and resuming;
- troubleshooting;
- a test checklist for two computers.

To try both sides on one computer, open the invitation link in a private window or a second
browser.

For development with hot reload, run the host and the dev server side by side:

```sh
npm run host:dev   # game host without rebuilding (port 8790)
npm run dev        # client with hot reload → http://localhost:5173 (talks to the host)
```

## Playing a turn

1. **Plan.** Click a counter, pick **Advance** (`A`), **Attack** (`T`) or **Withdraw** (`W`), then
   right-click the map. **Defend** (`D`) holds and digs in. Hover first to preview the route and
   arrival time. Shift+right-click adds waypoints, then a plain right-click on the destination
   places the order. Artillery's Attack button reads **Bombard**: right-click a hex within range.
   A selected unit shows its reach on the map, a ring round every hex it can fire into, and its
   panel gives the ranges in hexes. On a Mac, right-click is a two-finger click on the trackpad, or
   Ctrl+click.
2. **Lock orders.** Your orders are frozen and stay secret. The top bar shows whether the other
   player has locked.
3. **Watch the replay** once both have locked. You can play or pause (`Space`), step (`←` `→`),
   scrub, or change speed. Red lines are fire. Faded dashed counters are enemies last seen at the
   time shown.
4. **Finish replay.** The next turn starts once both players have finished.

**Following the battle.** The replay pauses on the moments that matter, with a caption, and pans
to them; the diamonds under the scrub bar jump between them, and **Skip to summary** goes
straight to the end. At the end, **Turn N in brief** gives the turn in a few sentences, and the
map shows the turn in one picture: a ghost where each unit started, a trail to where it ended, a
starburst where there was fighting, a cross where a unit was lost. During planning, **show it on
the map** brings that picture back. Click **why?** on any shot in the event log, or select a unit
during the replay, to see the reasons behind a result. **Pictures / Symbols** in the top bar
switches counters between silhouettes and military map symbols.

The **Objectives** panel shows who holds each objective hex: a star and ring on the map, in the
holder's colour. The **Reinforcements** panel lists your own units still to arrive. A unit's
panel shows its supply: reserves fall as it fires and moves, and refill only while a supply
route reaches it.

At Nijmegen, the Allied side must hold both ends of the Waal road bridge by 20:00 on
20 September, with a supplied unit there. The German side wins by stopping that, or by taking
both ends of the Heumen lock bridge. The assault boats for crossing the Waal arrive at 14:00 on
20 September; they are shown as a dashed crossing west of the railway bridge.

## Things to try

| Do this | To see |
| --- | --- |
| Attack the town across the bridge with the tanks | Contact made, assault, losses reported as light/moderate/heavy |
| Bombard a hex none of your units can see | Your log says "results not observed"; the German log says "shelled by unseen artillery" |
| Advance towards the enemy | The advance halts when the unit spots an enemy within 2 hexes |
| Compare both players' reports after a turn | The same events described from each point of view |
| Lock, then close the tab and reopen the link | Back in your seat with the orders still locked |
| Stop the host after one side locks, then start it again | Both pages reconnect; the turn resolves when the other side locks |
| Take and hold Northton and the bridge end | The objective hexes change colour, then the result screen after two turn ends |

**How to play:** [docs/players-guide.md](docs/players-guide.md) covers the controls, orders,
seeing, fighting, cohesion, supply and winning; the **Rules** button in the game has the same in
brief, and the game serves the guide as a searchable page at `/guide.html` (linked from the lobby,
the Help panel and the Rules card). The arithmetic and four worked examples are in
[docs/combat-rules.md](docs/combat-rules.md), served at `/combat-rules.html`. All numbers are
provisional playtest values.

## Checks

```sh
npm test           # 207 tests (Vitest): engine, protocol, host, client narrative and map tools
npm run typecheck  # TypeScript across all packages
npm run check      # both
```

The tests cover:

- geometry, scenario validation, river crossings and route finding;
- movement and collisions;
- every combat worked example;
- spotting and line of sight;
- simultaneous fire;
- batch retreats;
- contact tracking;
- objectives, control and victory;
- supply routes, reserves, air drops and reinforcements;
- limited crossings (railway bridge, assault boats);
- the Nijmegen scenario validating, with every uncertain value labelled;
- the reasons behind fire results, and that enemy fire reports only what the target could observe;
- turn summaries and key moments from a real fight, for both sides;
- information leakage, checked on the exact messages each player receives;
- message validation, seats, credentials and origin checks;
- duplicate commits;
- reconnecting after a commit;
- restarting the host;
- a failed save never half-applying a turn;
- save and reload producing the same next turn;
- a full match played to victory over real WebSockets;
- determinism.

## Layout

| Path | Contents |
| --- | --- |
| `packages/engine` | Rules with no UI or network code: geometry, map, route finding, orders, spotting, combat, step resolution, observed events, the match lifecycle, validation and balance values |
| `packages/protocol` | Messages between host and browser, per-player view types, and validation of browser messages |
| `apps/client` | React panels and a PixiJS map. Holds only what the host sends this player |
| `apps/server` | The local game-host program: serves the client, rooms and seats, authoritative turns, saving |
| `scenarios/nijmegen-1944` | The Nijmegen scenario (`scenario.json`) and the sources it is built from (`source/`) |
| `scenarios/arnhem-1944` | The Arnhem scenario, built the same way: `npm run build:map:arnhem`, `npm run build:scenario:arnhem` |
| `scenarios/market-garden-1944` | The campaign, on the two maps joined: `npm run build:map:campaign`, `npm run build:scenario:campaign` |
| `scenarios/synthetic-test` | The synthetic engine-development scenario |
| `tools/map-builder` | Builds georeferenced hex maps and scenarios from open data and research: `npm run build:map`, `npm run build:scenario` |
| `saves` | Saved matches (created by the host; not in git) |
| `docs` | [Player's guide](docs/players-guide.md), [connection guide](docs/connection-guide.md), [combat rules](docs/combat-rules.md), [research](docs/research), [Arnhem research](docs/research-arnhem), [Arnhem notes](docs/arnhem-notes.md), [campaign notes](docs/campaign-notes.md), [Stage 5 notes](docs/stage-5-notes.md), [Stage 4 notes](docs/stage-4-notes.md), [Stage 3 notes](docs/stage-3-notes.md), [Stage 2 notes](docs/stage-2-notes.md), [Stage 1 notes](docs/stage-1-notes.md), [scenario format](docs/scenario-format.md), [Europe grid and 3D view](docs/europe-grid.md) |

## Contributing

Fixes, ideas, playtest reports and historical corrections are welcome: see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Licence and credits

The code and documentation are under the [MIT licence](LICENSE). The historical map data is under
the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), because it is partly derived from
OpenStreetMap.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright); Dutch woodland:
Staatsbosbeheer, Stichting Bosdata and the Rijksdienst voor het Cultureel Erfgoed; elevation:
Copernicus. The full credits and terms are in [CREDITS.md](CREDITS.md).

## Next

Play Nijmegen. The first game decides the second part of Stage 5: formation orders, night, and
tuning from what the game shows. See [docs/stage-5-notes.md](docs/stage-5-notes.md).
