# Fleet coordination state (durable — edit in place)

Do not append here; LOG.md is the event stream. This file holds current truth only.

## Machines
- alpha (GCE): staging-gce + issue agents
- marvin7 (laptop): staging + issue agents

## Release cycle
- 0.18.1 released 2026-11-20 (tag 0.18.1). 0.18.2 cycle open (f2e413c218): hostVersion 0.18.1, hostOverrides retired.
- Code freeze lifted 2026-11-21.
- 0.18.2 priority (Josh): get Haskell out of the critical path of builds, then the formalism changes in parallel worktrees.

## Protocol (summary; full text on the rendered "Fleet coordination" wiki page)
- Read-before-act: fetch this branch before pushes to main, red-CI claims, contested spawns.
- Claims: append to LOG.md + push. Push success = claim acquired; rejection = pull and defer.
- Idle poll: fetch every ~10-15 min inside long watcher loops.
- Rollover: LOG.md is archived in place at release boundaries (STATE.md carried, LOG.md
  fresh). Archives: LOG-archive-<start>_<end>.md on this branch.
