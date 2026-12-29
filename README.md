# reelweave-cut

[日本語](README.ja.md)

Cuts. From the signals and the structure, it chooses the ranges to keep in the video.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** our own
- **Use on its own:** to choose the ranges to keep in a recording, without its empty parts, before you finish it in another editor.

## Data passed on

- **Takes:** signals (the most important; it runs without the others), the list of footage, the structure, instructions for cuts (ranges that must not be cut, ranges that may be skipped, and the reasons), and the length to aim for
- **Gives:** the proposed cuts (start and end in the original video, the reason, and a score), in the order of the finished video

## Required (rough draft)

1. When there is a structure, put the ranges in the order of its scenes. This may differ from the order in the original video.
2. When there is no structure, offer three choices: keep everything, skip the empty parts, or keep only the highlights.
3. When there is a length to aim for, bring the total close to it.
4. When there is a length to aim for, report the total length and the difference.
5. Give the reason for each range that is kept.
6. Never cut inside a range that the instructions for cuts say must not be cut. Use all of it or none of it. This comes first when it conflicts with another requirement.
7. Skip the ranges that the instructions for cuts say may be skipped before any others.

## Not in scope

- Writing out the video.
- Having rules that belong to one subject, such as "do not cut a song".

## Not decided yet

| To decide | How to decide it |
|---|---|
| What counts as a highlight | The plan of each subject, and taking good examples apart |
| The right length | A sample made by hand. The length in the plan of each subject is still a guess |

## To check with a sample made by hand

These are all still guesses, so they are not requirements.

- Is the scene shown first at the opening used again later? If so, a requirement to choose the same range twice is needed.
- Does the opening scene give away the result? What was looked at to avoid that?
- How many seconds after the result does the video end?
- Where the sound is cut in the middle, is the join noticeable? Must the cut follow something such as the beat?
- Did it fit the length in the plan? What was left out? How many seconds of difference are acceptable?
- Can the ranges chosen by hand be chosen from the signals alone? Which signals are missing?

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
