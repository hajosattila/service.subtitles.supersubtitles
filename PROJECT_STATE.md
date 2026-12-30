# Project state

## Remote checkpoint and verification

- Workflow: 1.2.1; remote ref: `refs/heads/feature/movie-support`. This documentation migration does not change implementation or acceptance status. Existing branch-specific status and pending work remain authoritative. Resume an explicit EXIT handoff on its recorded branch; defaults apply only to fresh tasks. Do not treat the latest tip alone as proof of a prior EXIT checkpoint.

- Repository: `hajosattila/service.subtitles.supersubtitles`; checkpoint branch: `feature/movie-support`.
- Verified pre-state-update checkpoint: `ca0f89b847136594776d3161ba5ccf2329385541`. Verify live ref and ancestry before resuming; the subsequent state-only commit extends this checkpoint.
- Application version verified in the pre-migration remote source: `0.0.27`. No application changes, version bump, release, or acceptance decision are part of this migration.
- Existing acceptance, pending work, and historical checks remain as documented below. This migration verifies repository metadata and documentation diffs only; no new application runtime, build, external sync, or deployment validation was performed.

## Repository and delivery

- Fork: `hajosattila/service.subtitles.supersubtitles`. Upstream: `fape/service.subtitles.supersubtitles`.
- Development handoff branch: `feature/movie-support`. This branch carries the owner-side workflow and handoff documents; the application remains at the upstream baseline. For the reviewable implementation, use `pr/movie-support` on the fork.
- Implementation: `02eb2048cfc6e50de5ddc5e17dc9c2911d856cd1`, **Add movie subtitle search and download support**, based on upstream `a224a1bda2eb833ee9a5f91880166f08029af8bb`. The diff consists of `service.py` and two unittest files under `tests/`.
- [Upstream pull request #13](https://github.com/fape/service.subtitles.supersubtitles/pull/13) is open against `master`. At handoff, GitHub reported a clean merge state and no review decision. Upstream review, merge, and any release decision remain pending. The add-on version is `0.0.27`.
- The original development checkout also held uncommitted copies of the implementation and tests. At handoff they matched the PR commit byte for byte. A fresh checkout of the handoff branch gets the documentation and baseline code. The owner explicitly chose to leave the open PR branch unchanged by this workflow migration. Inspect the pushed PR branch for the feature.

## Implemented and verified

- Movie search uses the Feliratok.eu movie catalog. It matches title and year, filters by language, ranks by release information, and excludes known RAR/CBR results. Episode queries and download URLs continue to use the series path.
- Movie downloads support direct SRT and ZIP members without altering subtitle bytes. ZIP selection declines ambiguous and multipart archives. Filename-derived title matching requires corroborating year information when Kodi omits the original title.
- Run `python3 -m unittest discover -s tests -v` from the implementation checkout. At handoff, 37 offline tests, three offline smoke checks, Python syntax validation, and Git whitespace checks passed. The smoke helper is local tooling outside the repository. The unittests cover Kodi dispatch, series compatibility, and movie selection and download behavior.
- User-reported testing on CoreELEC 22 (Ugoos AM6 B+, NFS source) passed movie search and ranking, Hungarian filtering, SRT and Dune ZIP playback with Hungarian characters, multipart ZIP rejection, compact episode filenames, and Sweetpea and Yellowjackets series playback. CoreELEC 21 has no practical validation.

## Follow-up and known limits

- Follow PR #13 and address maintainer feedback on the PR branch. Check the latest base and head before making changes.
- Movie RAR/CBR downloads, multipart assembly, and manual search are outside the feature scope.
- Game of Thrones also returned no results in the user's stock add-on comparison. The underlying cause remains undetermined.
- Inherited series error-handling and archive limitations are separate maintainer work. Keep potential security findings in a private maintainer discussion.
