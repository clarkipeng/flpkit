# Repository instructions

Judgment is in [TASTE.md](TASTE.md); what flpkit does is in [README.md](README.md); this file is the repo's mechanics.

## Checks

There is no CI on pull requests, so run these before pushing:

- `uv run pytest -q` (the corpus and FL-template tests skip unless FL Studio is installed; `FL_APP` points them at a specific app bundle).
- `uv run ruff check`
- `scripts/check-release.sh` when packaging or the public API changed: it builds the sdist and wheel, installs the wheel into a fresh venv and round-trips a golden file.

Never regenerate the goldens in `tests/golden/` to make a test pass; `tests/test_differential.py` explains why.

## Delivery

Open a draft pull request once the checks pass, review the diff before marking it ready, and squash-merge.
Pass PR bodies and other long text as a file kept outside the repo, for example `gh pr create --body-file "$TMPDIR/pr.md"`, never inline in a shell command.
Releases follow [RELEASING.md](RELEASING.md).
