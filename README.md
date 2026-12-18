<p align="center">
  <img src="assets/banner.svg" alt="LLM Agent Output Validation Risk Auditor banner" width="1280">
</p>

<h1 align="center">LLM Agent Output Validation Risk Auditor</h1>

<p align="center"><strong>Audit declared LLM-agent output handling for validation risk: schema enforcement, unsafe-action blocking, citation checks, PII filtering and human review gates. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

An agent answer is an input to the next system. Validate it like one. This tool turns a declared agent output posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 llm_agent_output_validation_risk_auditor.py examples/sample-hardened.json
python3 llm_agent_output_validation_risk_auditor.py examples/sample-exposed.json --format json
python3 llm_agent_output_validation_risk_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 llm_agent_output_validation_risk_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "agent_outputs": [
    {"id": "agent-output-1", "criticality": "critical",
     "schema_enforced": true, "unsafe_actions_blocked": false}
  ]
}
```

Each agent output declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `schema_enforced` | critical | 20 | Output schema not enforced |
| `unsafe_actions_blocked` | critical | 18 | Unsafe actions not blocked |
| `pii_filtered` | high | 14 | PII not filtered from output |
| `citations_verified` | high | 12 | Citations not verified |
| `injection_echo_checked` | high | 12 | Injected instructions echoed unchecked |
| `confidence_labelled` | medium | 10 | Confidence not labelled |
| `human_review_gate` | medium | 8 | No human review gate |
| `output_logged` | low | 6 | Output not logged |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
