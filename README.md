# Sherlock

This repository is a copy of the open-source [**Sherlock Project**](https://github.com/sherlock-project/sherlock)
— the OSINT tool that hunts down social-media accounts by username across
hundreds of sites. All credit for Sherlock belongs to its upstream authors.

- **Upstream:** https://github.com/sherlock-project/sherlock
- **License:** MIT — Copyright (c) 2019 Sherlock Project (see [`LICENSE`](LICENSE), unchanged)
- **Coverage:** ~482 site definitions in
  [`sherlock_project/resources/data.json`](sherlock_project/resources/data.json)

Sherlock is **not proprietary**. It is upstream open source, used here as one
stage of a private lead-refinement pipeline. Upstream docs live in
[`docs/README.md`](docs/README.md).

## How this copy is used (Brent's pipeline)

This copy is the **presence-resolution stage** of the `/refine` refinery: given
a username/handle, Sherlock resolves where that person has a *cross-platform
presence* across ~482 sites. THE REFINERY is two repos chained — Sherlock
resolves **presence**, then [**blue-healer**](https://github.com/bbrysonelite-max/blue-healer)
(private) resolves **identity + contact cards**.

```
Datamine ──▶ leads.jsonl ──▶ Sherlock (presence — you are here) ──▶ blue-healer (contact cards)
```

Pipeline siblings:

- [**Datamine**](https://github.com/bbrysonelite-max/Datamine) (private, Python)
  — THE MINE: digs raw ore (public handle + signal), emits `leads.jsonl`.
- **Sherlock** (this repo, **public** upstream OSS) — resolves cross-platform
  presence across ~482 sites.
- [**blue-healer**](https://github.com/bbrysonelite-max/blue-healer) (private)
  — resolves identity + contact cards.
- [**signal-atlas**](https://github.com/bbrysonelite-max/signal-atlas) (private)
  — the original proven 5-track signal-mining pipeline; Datamine is its
  generalized, agnostic successor.

Sherlock is the only **public** repo in this set.

## Local additions

Only two files have been added on top of upstream; nothing else is modified:

- [`AGENTS.md`](AGENTS.md) — how to run `sherlock` on this machine
  (installed as a `uv` tool, on PATH).
- [`scripts/osint`](scripts/osint) — a convenience wrapper that runs Sherlock
  with `--print-found --csv` and saves a `<username>.csv` of found accounts to
  a results folder (default `~/osint-results`, override with `OSINT_OUTDIR`).

```bash
osint johndoe                         # search, save ~/osint-results/johndoe.csv
osint --site GitHub --site Reddit u   # limit sites (faster)
```

For full Sherlock usage, flags, and installation, see [`AGENTS.md`](AGENTS.md)
and the upstream [`docs/`](docs/).
