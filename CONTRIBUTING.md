# Contributing to AI-Council

AI-Council is an early-stage engineering toolkit. Contributions should solve a specific, reproducible maintenance problem.

1. Open a GitHub issue with the expected and actual behavior, a minimal reproduction, and the affected tool or skill. Do not include private source, user data or secrets.
2. Use a short-lived branch from the intended base commit. Read AGENTS.md first.
3. Keep changes narrowly scoped. For behavior changes, add a regression test that fails before your fix.
4. Run `python3 -m pip install -r requirements-visual-qa.txt` and `python3 -m unittest discover -s tests -v`.
5. Open a draft PR with the exact base SHA, changed paths, test results and limitations. Do not treat generated suggestions as executed tests. Report any unavailable dependencies or device testing separately.
6. Keep third-party copyright and license notices intact. The original AI-Council code's license is pending confirmation; do not contribute code you lack permission to share.

For Android or Flutter, do not claim a tested APK or measured FPS without device/build evidence. The maintainer reviews changes before any merge.
