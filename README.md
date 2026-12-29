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

1. Offer three choices: keep everything, skip the empty parts, or keep only the highlights.
2. Give the reason for each range that is kept.
3. Respect the ranges that must not be cut, given in the instructions for cuts.

## Not in scope

- Writing out the video.
- Having rules that belong to one subject, such as "do not cut a song".

## Not decided yet

| To decide | How to decide it |
|---|---|
| What counts as a highlight | The plan of each subject, and taking good examples apart |
| The right length | The research "Know-how of videos that people like" |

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
