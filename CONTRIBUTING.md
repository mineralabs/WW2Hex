# Contributing

Fixes, ideas, playtest reports and historical corrections are all welcome.

## Getting started

You need Node.js 22.12 or newer.

```sh
npm install
npm run host       # builds the client and starts the game → http://localhost:8790
npm run check      # type checks and tests; run this before a pull request
```

For hot reload, run `npm run host:dev` and `npm run dev` side by side. To play both sides on one
computer, open the invitation link in a private window. The [README](README.md) has the layout of
the code, and the **synthetic test map** is the quickest scenario to try a change on.

## Reporting something

Open an issue. For a bug, say which scenario, side and turn, what you did and what happened. For a
balance problem, say what the result was and what you expected; the **why?** link beside a shot in
the event log shows the sums behind it.

## Pull requests

- Keep each one to a single change, and say what a player will notice.
- Add or update a test when you change the rules.
- Rules and balance values live in `packages/engine`, which has no UI or network code. If you change
  a number, update [docs/combat-rules.md](docs/combat-rules.md) where it appears.
- The host must never send a player anything their side should not know. The tests check the exact
  messages each player receives; extend them if you add to what is sent.
- The same orders must always give the same result, so no clocks or unseeded randomness in the engine.

## History and map data

- Give a source for historical changes, and mark anything uncertain as provisional.
- Cite books for facts; do not paste passages from them.
- Use only map data whose licence allows sharing changed versions, and add it to
  [CREDITS.md](CREDITS.md). Do not trace or import the Kadaster "Topotijdreis" maps: their terms
  conflict, and one version forbids derived services.

## Licence

By contributing you agree that your work is shared under the [MIT licence](LICENSE), and that
changes to the historical map data are shared under the ODbL 1.0, as [CREDITS.md](CREDITS.md)
explains.
