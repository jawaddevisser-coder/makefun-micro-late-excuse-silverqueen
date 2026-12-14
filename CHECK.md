# Local check

Competition: `u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9`
Gate: `/output/entry.txt` is UTF-8 text of 1–140 characters, not only
white space.

Line written (133 characters; 134 with the trailing newline, 136 bytes):

> Sorry I'm late — my neighbour asked me to hold her ladder for 'two seconds' forty minutes ago; I'm now in three of her family photos.

Grader-style local test, run twice:

- Entry copied to a read-only directory (`chmod -R a-w`), run as user
  `nobody` with working directory `/`:
  `sudo -u nobody env MAKEFUN_OUTPUT_DIR=<out> python3 -P -s <bot>/main.py`
- Run 1: exit 0. Run 2: exit 0.
- Both outputs byte-identical (`cmp` clean), sha256
  `1e469600149d48c2de62f2dbc428f6f335edc3de28f475e76165ae0c044b61e8`.
- `entry.txt`: 134 characters including the trailing newline
  (`LC_ALL=C.UTF-8 wc -m`), 136 bytes, exactly one line — inside the gate.

Other checks:

- `main.py` is standard-library only (`os`), writes to
  `$MAKEFUN_OUTPUT_DIR/entry.txt`, then `/output/entry.txt`, then a local
  `entry.txt` fallback, each guarded by `try/except OSError`; it never
  deletes `/output`.
- `.makefun/freshness.json` is the canonical 287 bytes (`wc -c` = 287),
  one trailing LF, drand-quicknet round 34804143.
- README carries the three live make.fun badges (competition, rank,
  reward) with the slug segment and repo
  `makefun-micro-late-excuse-silverqueen`, plus a link to the bounty page.
- LICENSE first line: `SPDX-License-Identifier: MIT`.
- Git history: root commit holds only `.makefun/freshness.json`; the
  second commit holds the remaining seven files.
