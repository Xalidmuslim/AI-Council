# Release readiness

The first public release should be a preview (for example v0.1.0), not a claim of production stability.

## Required gates

- [x] Maintainer confirmed MIT licensing of original AI-Council additions; license and Replica Skill notices are included in this draft PR. Verify both are retained in the final release.
- [ ] Verify the chosen commit with the complete Python suite and the documented dependency ranges.
- [ ] Review open draft PRs against their exact head SHA and dependency order; integrate only approved changes.
- [ ] Verify the cloud input boundary and retry semantics offline; leave paid features disabled by default.
- [ ] Demonstrate the local screenshot comparison using synthetic fixtures, then separately verify a real authorized Android screenshot if available.
- [ ] Demonstrate a real authorized Codex maintenance task with a pinned base commit, draft PR, actual CI logs and separately initiated review. If unavailable, describe the feature as experimental, not released.
- [ ] Verify documentation commands and record known limitations.
- [ ] Prepare an accurate changelog and tag the reviewed commit.
- [ ] Obtain maintainer approval before publishing a GitHub Release.

## Candidate branches

PR #6 is the cloud queue safety improvement. PR #7 -> #8 -> #9 -> #10 form a dependent experimental sequence. PR #11 is a separate manual Codex handoff path that does not require the Responses API in the handoff generator. Do not merge the stack blindly. The current public preview should prioritize reusable offline tools; model-powered and target-specific pilots remain opt-in.

Real external adoption should be reported only with genuine evidence. Stars, forks and green tests do not establish adoption by themselves.
