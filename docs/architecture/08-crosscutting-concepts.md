# 8. Crosscutting concepts

## Authentication and credentials

- There is no user login. Each run uses one Trello API key and one token, sent as query
  parameters on every request (`trello_gantt_board.py`, `api` helper).
- The key and token come from environment variables or from the local env file at the
  repo root. The README says that file is git-ignored. See
  [11. Risks and technical debt](11-risks-and-technical-debt.md), item R-01.
- Error messages print the method and the API path. They do not print the query string,
  so the key and token are not echoed on an API error.

## Configuration

- `load_env` reads `NAME = value` lines and strips spaces and quotes. Lines that are blank,
  start with a hash, or have no equals sign are skipped.
- A value already in the environment is kept. The env file only fills gaps
  (`os.environ.setdefault`).
- `load_env` runs when `trello_gantt_board.py` is imported. Every other script imports that
  module, so the env file is read on every run.

## Error handling

- Error handling is simple. The helper raises `SystemExit` with a message on a non-429 HTTP
  error, on a network error, or after five 429 responses.
- Phase board and reorg cards that fail stop the whole run. There is no per-card retry or
  rollback. A partly created board is left behind.
- The phase board wraps member lookups in a `SystemExit` handler. A missing member is printed
  and skipped.

## Rate limiting

- The helper retries HTTP 429 with a wait of 2 times the attempt number in seconds, up to five
  attempts.
- Loops that create many objects add a short pause after each call (0.1 to 0.15 s).

## Validation

- Card keys are validated only with a regular expression: a prefix, a hyphen and digits at
  the start of the name.
- The CSV rows are not validated. A row whose List value is unknown goes to Backlog. A bad
  date is sent as it is, and Trello rejects it.
- The builders and the sync script send dates as ISO strings. Starts are fixed at 09:00 UTC
  and due dates at 17:00 UTC. The reorg script copies the dates from the source card.

## Logging and output

- No logging library is used. Progress is printed to standard output with plus and warning
  markers.
- The chart script prints a summary (counts, spans, categories and skipped cards).

## Persistence

- Trello is the only store for board data.
- The CSV file and the Python task tables are copies of the same schedule. They are edited by hand.
- The chart HTML embeds a JSON payload with no card descriptions. Only keys, titles,
  dates, labels, flags and the card links are embedded.

## Output safety in the generated HTML

- The JSON is written inside a script block. A closing-tag sequence in the data is escaped
  with a backslash before the slash, so a title cannot close the script early.
- The screen template builds the table and tooltip with `textContent`, so card text is not
  parsed as HTML. The A4 template uses the same JSON escaping and builds its DOM the same way.

## Dates and time zones

- Card dates are calendar days. The script writes them as a fixed UTC time of day, so the
  displayed day depends on the viewer's time zone (inferred from the 09:00 and 17:00 UTC values).

## Internationalisation

- Interface text is English. The chart headings and the A4 page header include Bengali text,
  and the A4 template loads a Bengali font family.
- Card data is in English.

## Idempotency

- Builders are create-only. Re-running creates a second board.
- The sync script is key-based. It skips any row whose key already exists on the board,
  whatever the title. See [11. Risks and technical debt](11-risks-and-technical-debt.md), item R-02.
- The chart script is read-only and safe to repeat.

## Dependencies

Only these standard library modules are imported across the scripts: argparse, csv, datetime,
json, os, re, sys, time, and urllib (error, parse and request).
