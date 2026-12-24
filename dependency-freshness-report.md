# Dependency freshness report

## Python dependencies (PyPI)

| Package | Declared in | Requirement | Latest | Status |
| --- | --- | --- | --- | --- |
| `scrapling` | `requirements.txt` | `scrapling[fetchers]>=0.3.0` | `0.5.4` | REVIEW UPDATE |
| `scrapegraphai` | `requirements.txt` | `scrapegraphai>=1.0.0` | `2.3.1` | DEFERRED at 2.3.1: Install already resolves to 2.3.1. Checked offline against 2.3.1: SmartScraperGraph(prompt, source, config) keeps its signature and still splits 'provider/model' names such as ollama/llama3.2. Nothing here needs 2.x, so the floor stays. Separate finding: the 'ollama_url' config key this repo sets is not read by scrapegraphai (see the 2026-10-28 freshness report). |
| `agent-reach` | `requirements.txt` | `agent-reach>=0.1.0` | `0.1.0` | OK |
| `playwright` | `requirements.txt` | `playwright>=1.40.0` | `1.66.1` | HELD: only provides the `playwright install` CLI from the README; no code here calls the Playwright API, and the installed version is set by what scrapling[fetchers] and scrapegraphai require |

## GitHub Actions (pinned in .github/workflows/)

| Package | Declared in | Requirement | Latest | Status |
| --- | --- | --- | --- | --- |
| `actions/checkout` | `ci.yml, codeql.yml, dependency-freshness.yml` | `actions/checkout@v7.0.1` | `7.0.1` | OK |
| `actions/setup-python` | `ci.yml, dependency-freshness.yml` | `actions/setup-python@v7.1.0` | `7.1.0` | OK |
| `github/codeql-action/analyze` | `codeql.yml` | `github/codeql-action/analyze@v4.39.6` | `4.39.7` | REVIEW UPDATE |
| `github/codeql-action/init` | `codeql.yml` | `github/codeql-action/init@v4.39.6` | `4.39.7` | REVIEW UPDATE |

Declared floors in `requirements.txt` are compared against PyPI, and pinned
Actions against the GitHub Releases API. The installed environment is not
inspected and no file is edited by this check.

## Review policy

0. A `>=` floor is a compatibility promise; installs already get the latest
   release. A red line asks two things: does the code still work on that
   release, and does the promise still hold? Raise the floor only when the
   code needs the newer release. Raising it to silence the report is not an
   exit.
1. Read the release notes and check the supported Python versions (CI tests
   3.10 and 3.13).
2. Check the calls this repo makes against the new release, then run
   `python -m unittest discover -s tests` and `tools/dev_check.ps1`.
3. Repin a GitHub Action by its new commit SHA with a `# vX.Y.Z` comment; do
   not switch a pinned SHA back to a floating tag.
4. Leave the reason behind, one of exactly two ways:
   `# freshness-hold: <why>` on the declaring line for a standing policy, or
   an entry in `.github/dependency-deferrals.json` with `deferredLatest` for
   "reviewed, not now" -- that one expires by itself once the upstream source
   moves past the release it was reviewed against.
