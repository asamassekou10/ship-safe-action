# Ship Safe Security Scan Action

[![Ship Safe](https://img.shields.io/badge/Ship_Safe-A+-22c55e)](https://shipsafecli.com)

Scan your codebase with 23 AI security agents on every push and pull request. Blocks merges if secrets leak or the score drops below your threshold. Posts findings as a job summary.

## Usage

```yaml
- uses: asamassekou10/ship-safe-action@v1
  with:
    threshold: 75
```

### Full example

```yaml
name: Security Audit
on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: asamassekou10/ship-safe-action@v1
        id: scan
        with:
          path: '.'
          threshold: 75
          severity: medium
          sarif: results.sarif
          fail-on-secrets: 'true'

      - name: Upload SARIF to GitHub Security tab
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: results.sarif

      - name: Print score
        run: echo "Score ${{ steps.scan.outputs.score }}/100 (${{ steps.scan.outputs.grade }})"
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `path` | Directory to scan | `.` |
| `threshold` | Minimum passing score (0–100). Fails the check if the score is below this. | `0` |
| `fail-on` | Fail if any finding at this severity or above (`critical`, `high`, `medium`). Leave empty to use threshold only. | _(disabled)_ |
| `sarif` | Path to write SARIF output (upload to GitHub Security tab) | _(disabled)_ |
| `fail-on-secrets` | Fail the check if any secrets are detected | `true` |
| `node-version` | Node.js version used to run the scanner | `20` |

## Outputs

| Output | Description |
|--------|-------------|
| `score` | Security score (0–100) |
| `grade` | Security grade (A+ through F) |
| `findings` | Total number of findings |
| `secrets` | Number of secret findings |
| `passed` | `true` if the scan passed all checks |

## What Ship Safe scans

23 agents run in parallel across 80+ attack classes:

- Secrets & API keys in source and git history
- SQL/NoSQL injection, XSS, command injection, path traversal
- JWT flaws, CSRF, OAuth misconfig, BOLA/IDOR
- SSRF (cloud metadata, internal IPs)
- Supply chain: typosquatting, wildcard versions, dependency confusion
- Docker, Kubernetes, Terraform misconfigs
- OWASP LLM Top 10: prompt injection, excessive agency
- MCP server misuse, tool poisoning
- CI/CD pipeline poisoning, unpinned actions
- OWASP Mobile Top 10 2024
- PII/compliance: SSNs, credit cards, emails in source
- ...and more

See [shipsafecli.com](https://shipsafecli.com) for the full list.

## No API key required

Scanning works offline and without any API key. AI-powered fix suggestions are optional.

## License

MIT — [shipsafecli.com](https://shipsafecli.com)
