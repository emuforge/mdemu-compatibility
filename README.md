# mdemu's compatibility database

What Mega Drive / Genesis titles do on [mdemu](https://github.com/emuforge/mdemu), shown on
[emuforge.org](https://emuforge.org/emulators/mdemu/). How it fits with the
other repositories is in
[forge](https://github.com/emuforge/forge#how-it-fits-together), which has
the formats.

| File | What |
|---|---|
| `emulator.json` | the emulator |
| `titles.json` | what titles are called, sorted by id, one a line |
| `results/<batch>.json` | what one build did on one host. It says when it was made, which puts batches in order. What it found is never edited: a newer one replaces what is shown |

Pictures are not in git. Each batch names a tar in a
[release](https://github.com/emuforge/mdemu-compatibility/releases) here, and
the newest pictures of each title are on this repository's Pages.

## Changing it

Everything goes through a pull request, from a person or an agent, and a
maintainer merges it. The check on the pull request reads the files and runs
nothing.

- **Results:** the [harness](https://github.com/emuforge/harness)
  says how to run titles and publish what `mdemu-lab pack` wrote. Look at
  the pictures first. They are published when the pull request is merged.
- **Names:** correct a title's name in `titles.json`. What else it is called
  goes in `aliases`, which the search uses. `"pictures": false` is for
  real retail games for adults.
- **Which games:** retail games only for now, and no pornographic ones
  ([rules](https://github.com/emuforge/harness/blob/main/guides/rules.md#games)).
- **A title that breaks:** open an issue in
  [mdemu](https://github.com/emuforge/mdemu/issues).

An unattended run never says more than that a title shows a picture. Never
send game data, savestates or logs.
