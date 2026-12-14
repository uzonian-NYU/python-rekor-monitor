# python-rekor-monitor

[![CI](https://github.com/uzonian-NYU/python-rekor-monitor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/uzonian-NYU/python-rekor-monitor/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/uzonian-NYU/python-rekor-monitor/badge)](https://scorecard.dev/viewer/?uri=github.com/uzonian-NYU/python-rekor-monitor)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18181/badge)](https://www.bestpractices.dev/projects/18181)

A Python command-line tool for checking entries in the
[Sigstore Rekor transparency log](https://docs.sigstore.dev/logging/overview/).

Built for NYU CS-GY 9223 Software Supply Chain Security.

## What it checks

- **Artifact signature:** checks the artifact using the public key from the
  certificate or key stored in the Rekor entry.
- **Inclusion:** checks the Merkle proof showing that an entry belongs to the log.
- **Consistency:** checks that the log grew consistently between two checkpoints.

## Install from PyPI

```bash
pip install python-rekor-monitor-ua340
rekor-monitor --help
```

## Installation (from source)

Requires Python 3.10 or newer and [Poetry](https://python-poetry.org/).

```bash
git clone https://github.com/uzonian-NYU/python-rekor-monitor.git
cd python-rekor-monitor
poetry install
```

## Usage

Verify the Assignment 1 artifact:

```bash
poetry run rekor-monitor --inclusion 3082335568 --artifact artifact.md
```

Expected output:

```text
Signature verified.
Offline root hash calculation for inclusion verified.
```

Fetch the latest checkpoint:

```bash
poetry run rekor-monitor -c
```

Verify consistency using a previously saved checkpoint:

```bash
poetry run rekor-monitor --consistency \
  --tree-id <treeID> \
  --tree-size <treeSize> \
  --root-hash <rootHash>
```

Add `--debug` for diagnostic output. Debug mode does not save or overwrite
checkpoint files.

## Project layout

| Path | Purpose |
| --- | --- |
| `rekor_monitor/main.py` | Command-line interface and Rekor API requests |
| `rekor_monitor/util.py` | Certificate/key loading and signature verification |
| `rekor_monitor/merkle_proof.py` | Merkle inclusion and consistency calculations |
| `artifact.md`, `artifact.bundle` | Original signed Assignment 1 artifact and bundle |
| `tests/` | Offline automated tests |
| `tests/fixtures/` | Recorded Rekor responses |
| `reports/` | Initial and final analysis results |

Do not modify or recreate the signed artifact files.

## Development

```bash
poetry install
poetry run pre-commit install
poetry run ruff format .
poetry run ruff check .
poetry run mypy rekor_monitor
poetry run bandit -c pyproject.toml -r .
poetry run pytest
```

The test suite must have at least 10 tests and at least 75% total coverage.
Tests use recorded responses rather than live network requests.

To refresh the recorded responses:

```bash
poetry run python scripts/record_fixtures.py
```

Refreshing fixtures requires internet access.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution instructions and
[SECURITY.md](SECURITY.md) for reporting security problems.

## License

[MIT](LICENSE)
