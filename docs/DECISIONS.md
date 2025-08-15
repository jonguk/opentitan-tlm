Subtree: OpenTitan fork
---------------------------------
- Decision: Bring `https://github.com/jonguk/opentitan` in as a git subtree under `external/opentitan`.
- Rationale: Keep this repo standalone while referencing RTL/docs as ground truth; enable selective syncing without submodules.
- Mechanism: `git subtree add --prefix external/opentitan opentitan-fork master --squash`.
- Tradeoffs: Squash reduces history size but loses granular commit history inside this repo.
- Maintenance:
  - Update from fork: `git fetch opentitan-fork master && git subtree pull --prefix external/opentitan opentitan-fork master --squash`
  - Contribute back: make changes under `external/opentitan/` then: `git subtree push --prefix external/opentitan opentitan-fork master`


