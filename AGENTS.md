# Running Sherlock (for agents / LLMs)

Sherlock is a username-hunting tool: given one or more usernames, it checks
hundreds of social networks and reports where that username exists.

## TL;DR

The `sherlock` command is installed globally on this machine and on PATH:

```bash
sherlock <username>
```

Example:

```bash
sherlock octocat
```

This prints found accounts and writes results to `./octocat.txt` in the
current working directory. Run it from whatever folder you want output saved in.

## Install details (how it's set up here)

- Installed as a **uv tool** using a self-contained Python 3.12.
  - Binary: `~/.local/bin/sherlock` (on PATH)
  - Source repo: `~/sherlock` (this directory)
- It is **not** a normal `pip install` and **not** using Homebrew Python.
  The Homebrew Python on this machine is broken (a `libexpat` symbol
  mismatch breaks `pip`/`ensurepip`), and the macOS system Python (3.9) is
  too old for Sherlock's code. So a uv-managed Python 3.12 is used.

### Reinstall / upgrade (if ever needed)

```bash
cd ~/sherlock && git pull
uv tool install --python 3.12 --reinstall ~/sherlock
```

## `osint` wrapper (recommended quick path)

A convenience wrapper is installed alongside Sherlock. Source of truth:
`~/sherlock/scripts/osint`, symlinked to `~/.local/bin/osint` (on PATH).

```bash
osint <username> [username2 ...] [extra sherlock flags]
```

It runs Sherlock with `--print-found` (console shows only hits) and `--csv`,
and **always saves `<username>.csv`** into a results folder
(default `~/osint-results`, override with the `OSINT_OUTDIR` env var).

```bash
osint johndoe                         # search, save ~/osint-results/johndoe.csv
osint johndoe janedoe                 # multiple users, one csv each
osint --site GitHub --site Reddit u   # limit sites (faster)
OSINT_OUTDIR=~/cases/acme osint u     # custom output folder
osint --help                          # usage
```

Note: plain `sherlock` v0.16 does **not** write a result file by default —
that's why the wrapper adds `--csv`. The CSV columns are:
`username,name,url_main,url_user,exists,http_status,response_time_s`.

## Common usage (raw `sherlock`)

```bash
# Multiple usernames at once
sherlock user1 user2 user3

# Only check specific sites (faster)
sherlock --site GitHub --site Reddit someuser

# Save as CSV
sherlock --csv someuser

# Only print sites where the account was FOUND
sherlock --print-found someuser

# Put all output files in a folder
sherlock --folderoutput results someuser

# Be patient with slow sites
sherlock --timeout 15 someuser
```

Useful flags: `--site NAME` (repeatable), `--timeout N`, `--print-found`,
`--csv`, `--xlsx`, `--output FILE`, `--folderoutput DIR`, `--no-color`,
`--nsfw` (include adult sites), `--tor` / `--unique-tor` (route via Tor).

See `sherlock --help` for the full list.

## Notes

- A harmless `NotOpenSSLWarning` about LibreSSL may print to stderr; ignore it.
- It may say "Update available 0.16.1 --> 0.16.0" — this is because the local
  source build is slightly ahead of the PyPI release. Harmless.
- Default output is `<username>.txt` in the current directory, one URL per line.
