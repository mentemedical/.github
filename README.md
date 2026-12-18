# Mente organization defaults

GitHub uses the files in this repository as defaults for every repository of the organization that has no file of the same kind of its own.

- `PULL_REQUEST_TEMPLATE.md`: the pull request template, with the privacy impact section.
- `.github/workflows/presubmits.yml`: the check on this repository's own pull requests (every tracked text file is UTF-8). It applies to this repository only, not as a default.

GitHub requires this repository to be public for the defaults to apply. Keep it to these files: no code, no data, nothing sensitive.
