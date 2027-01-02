# My Cybersecurity Portfolio
Final-year CSE student | Targeting Blue Team / SOC Internships  
Focus: Network Security, Log Analysis, Python Tooling & Risk Assessment (NIST CSF 2.0)

## Completed Projects
- **[http-header-checker](https://github.com/Pearly108/http-header-checker)** — Python CLI tool that checks HTTP→HTTPS redirects, TLS certificate validity, and 5 core HTTP security headers with risk and remediation guidance. Verified against `example.com` (0/5) and `github.com` (5/5).
- **[ssh-bruteforce-detector](https://github.com/Pearly108/ssh-bruteforce-detector)** — Python script that parses auth logs to flag repeated failed SSH login attempts. *(add repo link once public)*
- **[Risk Register (NIST CSF 2.0)](https://github.com/Pearly108/nist-csf-risk-register)** — Threat, likelihood/impact, and control mapping covering Identify, Protect, and Detect functions. 
- **[phish-header-triage](https://github.com/Pearly108/phish-header-triage)** — Offline Python stdlib CLI tool (`triage.py`) that parses `.eml` headers (`From`, `Reply-To`, `Return-Path`, `Authentication-Results`, `Received`), flags SPF/DKIM/DMARC failures and domain mismatches, scores high-entropy URLs, defangs IOCs (`hxxp://`, `[.]`), and outputs `LOW`/`MEDIUM`/`HIGH` risk verdicts with JSON export. Tested against `suspicious_invoice.eml` and `benign_receipt.eml`.
- **[ai-prompt-guard](https://github.com/Pearly108/ai-prompt-guard)** — Local-first Python stdlib CLI that screens prompts and simulated MCP/tool calls for instruction-override patterns, exfiltration commands, and secret/PII leakage (with redaction and tool allowlist gating), outputting `ALLOW`/`REVIEW`/`BLOCK` verdicts and JSON reports.
  
## Technical Skills
- **Scripting & CLI:** Python (`requests`), Git/GitHub, Linux CLI, Windows PowerShell
- **Blue Team Foundations:** HTTP/HTTPS, TLS verification, HTTP security headers, log triage, CIA triad, NIST CSF 2.0

## Labs & Certifications
- **OverTheWire Bandit:** Levels 0–6 cleared (in progress) — CLI navigation, file inspection, hidden files, filenames with spaces, and locating files by size/permissions
- **Cisco NetAcad:** Introduction to Cybersecurity (Sep 2026) | Networking Basics (in progress, Module 11/17)

## Active Next Steps
- [ ] Completing Cisco Networking Basics 
- [ ] Wazuh SIEM home lab: simulate and detect a brute-force attack
## Goal
Cybersecurity internship in Bengaluru, then an MS in the US.

## Contact
LinkedIn: www.linkedin.com/in/pearly-hannah-p-bb3909244
