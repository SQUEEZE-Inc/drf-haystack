# Verification

Run `bash scripts/verify.sh syntax` with Python 3.12 to compile the tracked Python source and test directories without installing runtime dependencies.
The PR workflow runs this same syntax check. It records the revision, command, and exit code. The syntax check does not exercise application behavior.

Run `bash scripts/verify.sh legacy` in an environment prepared for the legacy suite. It runs `python setup.py test`. Follow the Python, dependency and service requirements declared in `.travis.yml` and the repository's test configuration. That existing workflow still runs the suite.

Pass the full expected Git SHA as the second argument to require a clean checkout at that revision.
