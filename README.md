# SOC Automation Toolkit

Practical Python utilities for SOC triage — the small, repetitive tasks an
analyst does dozens of times a day, scripted so they take seconds instead of
minutes. Built as an installable package with a single `soctools` CLI, a test
suite, and CI across Python 3.10–3.12.

![tests](https://github.com/YOUR_USERNAME/soc-automation-toolkit/actions/workflows/tests.yml/badge.svg)

---

## What it does

| Tool | What it solves |
|------|----------------|
| **IOC extractor** | Pull IPs, domains, URLs, emails, and hashes out of any text (logs, reports, emails). Handles defanged indicators (`hxxp://`, `1.2.3[.]4`). |
| **Phishing header analyzer** | Parse an `.eml`, check SPF/DKIM/DMARC, flag From/Reply-To/Return-Path mismatches and display-name impersonation, and surface body URLs — with a weighted verdict. |
| **Reputation enrichment** | VirusTotal v3 lookups for any indicator, with offline/demo mode so it runs without a key. |
| **Auth-log analyzer** | Summarize SSH auth logs: top attacking IPs, targeted users, and likely *successful* brute force (burst of failures followed by a success). |

These mirror the day-to-day of phishing investigation and log analysis — the
work I do in a SOC, turned into reusable tooling.

---

## Install

```bash
git clone https://github.com/YOUR_USERNAME/soc-automation-toolkit.git
cd soc-automation-toolkit
pip install -e .
```

## Usage

```bash
# Extract IOCs from any text (file or stdin)
soctools iocs report.txt
cat alert.json | soctools iocs -

# Analyze a suspicious email
soctools phish examples/phishing_sample.eml

# Summarize an SSH auth log
soctools authlog /var/log/auth.log

# Reputation lookup (set VT_API_KEY for live results; omit for demo mode)
export VT_API_KEY="your_key"
soctools rep 203.0.113.66 secure-login-example.com

# Add --json to any command for machine-readable output
soctools phish examples/phishing_sample.eml --json
```

### Example: phishing triage

```
$ soctools phish examples/phishing_sample.eml
Verdict: HIGH — likely phishing  (score 11)

From:        no-reply@account-security-example.com
Reply-To:    helpdesk@mail-recovery-example.net
Auth:        SPF=fail DKIM=fail DMARC=fail

Signals:
  - SPF fail
  - DKIM fail
  - DMARC fail
  - Reply-To domain (mail-recovery-example.net) != From domain (...)
  - Display name mentions 'microsoft' but sender domain is ...
  - Body contains link to a domain unrelated to sender
```

---

## Use as a library

Every tool is importable, returns structured dataclasses, and has no hidden state:

```python
from soctools.parsers.ioc_extractor import extract_iocs
from soctools.phishing.header_analyzer import analyze_email

iocs = extract_iocs(open("report.txt").read())
print(iocs.as_dict())

finding = analyze_email(open("suspect.eml").read())
print(finding.verdict, finding.reasons)
```

---

## Testing

```bash
pip install pytest
pytest -q
```

The suite runs fully offline (reputation lookups use demo mode), so it's
deterministic and CI-safe. CI runs it on Python 3.10, 3.11, and 3.12.

---

## Project layout

```
soc-automation-toolkit/
├── soctools/
│   ├── parsers/        # ioc_extractor, auth_log
│   ├── phishing/       # header_analyzer
│   ├── enrichment/     # reputation (VirusTotal)
│   └── cli/            # unified `soctools` entrypoint
├── tests/              # pytest suite
├── examples/           # sample .eml and auth.log
└── .github/workflows/  # CI
```

---

## Notes

- All sample data uses documentation IP ranges (RFC 5737) and example.com
  domains (RFC 2606). No real indicators are included.
- API keys are read from the environment only — never hard-code them.

## License

MIT — see [LICENSE](LICENSE).
# soc-automation-toolkit
