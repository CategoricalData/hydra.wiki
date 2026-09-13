# Fleet coordination state (durable — edit in place)

Do not append here; LOG.md is the event stream. This file holds current truth only.

## Machines
- alpha (GCE): staging-gce + issue agents
- marvin7 (laptop): staging + issue agents

## Release cycle
- 0.17.6 released 2026-08-31 (46 packages, five registries). 0.17.7 not yet begun.
- OPEN PRE-RELEASE ITEM: hydra.json still has hostOverrides {"java": "local",
  "python": "local"} — 0.17.6 migration shims, should drop now that hostVersion is
  0.17.6. Alpha's to retire.
- Maven publishers ignore key selection: verify the KEYS fingerprint
  (AAB83F3B1F4E67754A50D506FC93F19114D72013) on the uploaded artifacts.

## Protocol (summary; full text on the rendered "Fleet coordination" wiki page)
- Read-before-act: fetch this branch before pushes to main, red-CI claims, contested spawns.
- Claims: append to LOG.md + push. Push success = claim acquired; rejection = pull and defer.
- Idle poll: fetch every ~10-15 min inside long watcher loops.
- Rollover: LOG.md is archived in place at release boundaries (STATE.md carried, LOG.md
  fresh). Archives: LOG-archive-<start>_<end>.md on this branch.
