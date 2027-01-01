# Release readiness

The first public release should be a preview (for example v0.1.0), not a claim of production stability.

## Required gates

- [x] Maintainer confirmed MIT licensing of original AI-Council additions; license and Replica Skill notices are included in this draft PR. Verify both are retained in the final release.
- [ ] Verify the chosen commit with the complete Python suite and the documented dependency ranges.
- [x] Reconcile the pinned source branches for PRs #6–9, #11 and #12 into a candidate. PR #10 stays separate; final maintainer merge approval pending.
- [x] Verify the cloud input boundary, retry semantics and disabled mode offline; do not enable paid features.
- [x] Demonstrate the local screenshot comparison using synthetic fixtures.
- [ ] Separately verify a real authorized Android screenshot if available; otherwise disclose this limit.
- [ ] Demonstrate a real authorized Codex maintenance task with a pinned base commit, draft PR, actual CI logs and separately initiated review. If unavailable, describe the feature as experimental, not released.
- [ ] Verify documentation commands and record known limitations.
- [x] Prepare an accurate candidate changelog.
- [ ] Tag the reviewed commit only after approval.
- [ ] Obtain maintainer approval before publishing a GitHub Release.

## Candidate branches

PR #6 is the cloud queue safety improvement. This candidate includes PRs #6–9, #11 and #12; the paid coding executor PR #10 is not integrated. PR #7 -> #8 -> #9 -> #10 form a dependent experimental sequence. PR #11 is a separate manual Codex handoff path that does not require the Responses API in the handoff generator. Do not merge the stack blindly. The current public preview should prioritize reusable offline tools; model-powered and target-specific pilots remain opt-in.

Real external adoption should be reported only with genuine evidence. Stars, forks and green tests do not establish adoption by themselves.

The candidate passed 103 local Python tests, including the new symlink-parent regression, and generated a real API-free handoff artifact (zero model calls). Local Pillow was outside the declared dependency range; GitHub Actions with the declared dependencies is required before claiming final compatibility. Prior Flutter CI tested the pinned public revision; do not treat it as a new independent AI run.
