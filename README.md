# The World in One Day — Sunday, 29 November 2026

Entry for the make.fun bounty
[news-image-20261129](https://make.fun/c/news-image-20261129):
sum up 29 November 2026's world news in one image.

## The image

`entry.png` (1024×1024) is a front-page poster of the day:

- **Israel** — Netanyahu offers rival Eisenkot the PM chair first in a
  unity-government bid; coalition talks set for 29 November.
- **Taiwan** — the ruling DPP loses the Taipei mayoral race; the KMT keeps
  the capital.
- **California** — a magnitude 5.0 quake shakes Los Angeles; smoke seen at
  Chevron's El Segundo refinery.
- **Afghanistan** — a blast at a school in the east kills at least 10 and
  injures more than 100.
- **Spain** — general election day, watched across Europe.
- **New Zealand** — the election ends in deadlock; the ruling coalition
  falls short of a majority.
- Also: Alcaraz powers Spain into the Davis Cup final; UK net migration at
  its lowest since 1997.

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png`, byte for byte. No network access, deterministic:
two runs write the same bytes.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
