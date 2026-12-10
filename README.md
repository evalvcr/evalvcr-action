# evalvcr GitHub Action

The standalone reference is `evalvcr/evalvcr-action@v0.2.1`. The same Action remains available from the main monorepo as `evalvcr/evalvcr@v0.2.1`.

Deterministic cassette replay and evaluation with GitHub summaries, SARIF output, and optional PR comments. See [evalvcr](https://github.com/evalvcr/evalvcr).

```yaml
name: evalvcr
on: [pull_request]
permissions:
  contents: read
  pull-requests: write
  security-events: write
jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: eval
        uses: evalvcr/evalvcr-action@v0.2.1
        with:
          paths: ./evals
          mode: strict
          fail-on: error
          comment: "true"
      - uses: github/codeql-action/upload-sarif@v4
        if: always() && steps.eval.outputs.sarif-file != ''
        with:
          sarif_file: ${{ steps.eval.outputs.sarif-file }}
```

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `paths` | `.` | Space-separated evaluation paths |
| `mode` | `replay` | Cassette mode |
| `threshold` | empty | Optional score threshold override |
| `cassette-dir` | `.evalvcr/cassettes` | Cassette directory |
| `report-file` | empty | Use an existing report instead of running the CLI |
| `sarif-file` | `evalvcr.sarif` | SARIF output path |
| `fail-on` | `off` | Enforcement: `off`, `error`, or `warning` |
| `comment` | `false` | Post or update a sticky PR comment |
| `github-token` | GitHub token | Token for PR comments |
| `node-version` | `22` | Node version |
| `evalvcr-version` | `0.2.1` | npm version for fallback installation |

## Outputs

| Output | Meaning |
|---|---|
| `passed` | Whether effective status is passed |
| `score` | Average score |
| `findings-count` | Security and integrity finding count |
| `sarif-file` | Absolute SARIF path |
| `status` | Effective status |
| `report-file` | Absolute report path |

MIT licensed; see [LICENSE](LICENSE).
