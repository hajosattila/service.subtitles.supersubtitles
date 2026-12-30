# Project state

## Remote checkpoint and verification

- Workflow: 1.2.1; remote ref: `refs/heads/master`. This documentation migration does not change implementation or acceptance status. Existing branch-specific status and pending work remain authoritative. Resume an explicit EXIT handoff on its recorded branch; defaults apply only to fresh tasks. Do not treat the latest tip alone as proof of a prior EXIT checkpoint.

- Repository: `hajosattila/service.subtitles.supersubtitles`; checkpoint branch: `master`.
- Verified pre-state-update checkpoint: `3817f35c3b52a3916a5e2546bd52a2784a2e276a`. Verify live ref and ancestry before resuming; the subsequent state-only commit extends this checkpoint.
- Application version verified in the pre-migration remote source: `0.0.27`. No application changes, version bump, release, or acceptance decision are part of this migration.
- Existing acceptance, pending work, and historical checks remain as documented below. This migration verifies repository metadata and documentation diffs only; no new application runtime, build, external sync, or deployment validation was performed.

## Baseline and release status

- Fork: `hajosattila/service.subtitles.supersubtitles`; upstream: `fape/service.subtitles.supersubtitles`. The `master` application baseline is upstream `a224a1bda2eb833ee9a5f91880166f08029af8bb`, version 0.0.27 (base URL change).
- `addon.xml` declares the Kodi Python 3 add-on; `service.py` is the subtitle entry point. The movie-support implementation and its tests are not present on `master`.
- The owner-side handoff lives on `feature/movie-support`; consult its PROJECT_STATE.md for implementation details, verification history, limitations and pending work. The separate `pr/movie-support` branch contains implementation commit `02eb2048cfc6e50de5ddc5e17dc9c2911d856cd1`. Upstream PR #13 is open as checked during this migration. Keep the PR diff free of owner-side workflow documentation.
- No upstream merge or new add-on release was authorized. Follow maintainer feedback without changing the baseline or publishing an add-on release without approval.
