# Project state

## Workflow 1.2.3 — checkpoint reference

- Repository: `hajosattila/service.subtitles.supersubtitles`; state branch: `master`; remote ref: `refs/heads/master`.
- Verified pre-1.2.2 migration remote tip: `82474a6bea35b5236b1750dbdefcfcb6bdc14d57`. The 1.2.2 documentation migration extended that tip. Explicit EXIT checkpoints remain authoritative for RESUME; verify the live ref and ancestry.
- Earlier recorded checkpoint: `3817f35c3b52a3916a5e2546bd52a2784a2e276a`. Previously verified application version: `0.0.27`.
- Implementation, versions, acceptance and pending work are unchanged. Only documentation and remote metadata are verified by this migration.

## Baseline and release status

- Fork: `hajosattila/service.subtitles.supersubtitles`; upstream: `fape/service.subtitles.supersubtitles`. The `master` application baseline is upstream `a224a1bda2eb833ee9a5f91880166f08029af8bb`, version 0.0.27 (base URL change).
- `addon.xml` declares the Kodi Python 3 add-on; `service.py` is the subtitle entry point. The movie-support implementation and its tests are not present on `master`.
- The owner-side handoff lives on `feature/movie-support`; consult its PROJECT_STATE.md for implementation details, verification history, limitations and pending work. The separate `pr/movie-support` branch contains implementation commit `02eb2048cfc6e50de5ddc5e17dc9c2911d856cd1`. Upstream PR #13 is open as checked during this migration. Keep the PR diff free of owner-side workflow documentation.
- No upstream merge or new add-on release was authorized. Follow maintainer feedback without changing the baseline or publishing an add-on release without approval.
