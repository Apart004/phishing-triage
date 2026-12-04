# phishtriage

Automated phishing triage and threat intel enrichment tool for SOC analysts.

> Status: work in progress, built incrementally.

## What it does (planned pipeline)

`.eml -> parse -> extract IOCs -> enrich -> score -> report`

## Roadmap

- [x] Project setup and packaging
- [x] Identity header parsing (From / Reply-To / Return-Path) with mismatch flags
- [ ] Received hop chain and originating IP
- [ ] SPF / DKIM / DMARC results
- [ ] IOC extraction and defanging (URLs, IPs, attachment hashes)
- [ ] Threat intel enrichment (VirusTotal, AbuseIPDB, URLScan) with `--mock` mode
- [ ] Transparent 0-100 risk scoring
- [ ] JSON and Markdown incident reports
- [ ] FastAPI mode, Docker, more samples

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest -v
phishtriage version
```

## Safety note

All sample emails are fabricated and use reserved domains (`.example`, `.test`) and documentation IP ranges. No real phishing content is stored in this repo.
