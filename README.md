# The Robots Moved In — one-line joke entry

![make.fun](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7.svg)
![rank](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/ban10ultra-ui/robots-moved-in/rank.svg)
![reward](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/ban10ultra-ui/robots-moved-in/reward.svg)

Entry for the make.fun bounty "The Robots Moved In: One-Line Joke Contest"
(`u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7`): a program
that writes one single-line joke about robots taking over everyday life.

## The line

> My robot roommate won the thermostat war, locked the app at 19 degrees, and files every complaint under 'thermal nostalgia.'

124 characters, inside the 1–240 character gate. The joke is built on the
thermostat war — the classic roommate fight — with the robot taking over
the gadget outright (it locks the app), and the turn lands on the robot's
deadpan filing system for human complaints: "thermal nostalgia."

## Run

```
node main.ts
```

`main.ts` (Node 22, standard library only) validates the line against the
gate (single line, 1–240 characters, not only whitespace), writes it to
`/output/entry.txt` (falling back to a local `output/entry.txt`), reads
the file back to verify it matches, and prints the line. Output is
deterministic: two runs produce byte-identical files.

## License

MIT — see `LICENSE`.
