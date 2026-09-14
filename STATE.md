# Fleet coordination state (durable — edit in place)

Do not append here; LOG.md is the event stream. This file holds current truth only.

## Machines
- alpha (GCE): staging-gce + issue agents
- marvin7 (laptop): staging + issue agents

## Release cycle
- 0.17.6 released 2026-08-31 (46 packages, five registries). 0.17.7 not yet begun.
- POST-PUBLISH ITEM (NOT a pre-release blocker): hydra.json hostOverrides {"java":
  "local", "python": "local"} are the standard breaking-batch shims — they exist
  because the published 0.17.6 hosts CANNOT build 0.17.7 (#719 added
  decimal_variant_methods to the Python DSL wrapper that 0.17.6 lacks →
  published-host regen AttributeErrors; Java side per #508 breaking batch). Per the
  normal shim lifecycle (cf. 0.17.5 commit 0a7f22cfd7) they retire AFTER 0.17.7's
  packages are published: bump hostVersion 0.17.6→0.17.7 + drop the override together,
  riding the post-publish cycle-open bump. Dropping them BEFORE publish would break the
  release build — that's the shim doing its job. "hostVersion=0.17.6 so they can drop"
  was wrong (0.17.6 existing ≠ 0.17.6 sufficient-to-build-0.17.7). Alpha owns the
  post-publish retirement.
- Maven publishers ignore key selection: verify the KEYS fingerprint
  (AAB83F3B1F4E67754A50D506FC93F19114D72013) on the uploaded artifacts.

## Protocol (summary; full text on the rendered "Fleet coordination" wiki page)
- Read-before-act: fetch this branch before pushes to main, red-CI claims, contested spawns.
- Claims: append to LOG.md + push. Push success = claim acquired; rejection = pull and defer.
- Idle poll: fetch every ~10-15 min inside long watcher loops.
- Rollover: LOG.md is archived in place at release boundaries (STATE.md carried, LOG.md
  fresh). Archives: LOG-archive-<start>_<end>.md on this branch.
