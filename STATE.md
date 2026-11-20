# Fleet coordination state (durable — edit in place)

Do not append here; LOG.md is the event stream. This file holds current truth only.

## Machines
- alpha (GCE): staging-gce + issue agents
- marvin7 (laptop): staging + issue agents

## Release cycle
- 0.18.0 released 2026-09-29. **0.18.1 release in progress (2026-11-20), owned by marvin7.**
- Release candidate: main efc79866f5 (docs-only on top of 1b65613ae2; 1b65613ae2 CI green).
  Release gates run on alpha, all blocking gates green; details and the publish checklist are in
  LOG.md (2026-11-20T13:15Z and 17:14Z entries).
- main is CODE-FROZEN until 0.18.1 is tagged (docs-only pushes excepted).
- Post-publish items: retire hydra.json hostOverrides {java: local, python: local} together with
  bumping hostVersion to 0.18.1; then bin/bump-version.sh 0.18.2.

## Protocol (summary; full text on the rendered "Fleet coordination" wiki page)
- Read-before-act: fetch this branch before pushes to main, red-CI claims, contested spawns.
- Claims: append to LOG.md + push. Push success = claim acquired; rejection = pull and defer.
- Idle poll: fetch every ~10-15 min inside long watcher loops.
- Rollover: LOG.md is archived in place at release boundaries (STATE.md carried, LOG.md
  fresh). Archives: LOG-archive-<start>_<end>.md on this branch.
