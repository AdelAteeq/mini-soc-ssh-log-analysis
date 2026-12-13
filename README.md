# Mini SOC Lab — SSH Authentication Analysis

**Domain:** Cybersecurity · **Status:** Controlled manual lab

A hands-on investigation of Linux SSH authentication events, covering evidence collection, timeline reconstruction and incident reporting.

## Overview

The SSH client and server ran on the same Ubuntu VM using loopback (`127.0.0.1`). All activity was intentional and authorized.

## Technologies

Ubuntu · VirtualBox · OpenSSH · journalctl · grep · SHA-256

## Workflow

```text
Controlled SSH events → Export logs → Correlate events
                      → Build timeline → Report findings
```

## Repository Contents

| File | Purpose |
| --- | --- |
| [incident-report.md](incident-report.md) | Investigation timeline and assessment |
| [ssh-events.log](ssh-events.log) | Exported authentication evidence |
| [ssh-events.log.sha256](ssh-events.log.sha256) | Reference checksum |

## Getting Started

Clone the repository and verify the exported evidence:

```bash
git clone https://github.com/AdelAteeq/mini-soc-ssh-log-analysis.git
cd mini-soc-ssh-log-analysis
sha256sum -c ssh-events.log.sha256
```

Expected output: `ssh-events.log: OK`.

## Results & Validation

| Observation | Result |
| --- | --- |
| Failed password attempts | 3 within 11 seconds |
| Successful login | 2 minutes 59 seconds after the final failure |
| Session closure | Recorded after successful login |
| Evidence integrity | SHA-256 reference verification documented |

See the [investigation report](incident-report.md) for event-level details.

## Limitations & Next Steps

- The activity does not establish a compromise or malicious intent.
- A checksum detects changes relative to the reference; it does not independently prove authenticity.
- This lab does not yet include a SIEM, remote attack attribution or automated alerts.
- Future work: ingest synthetic authentication logs into a SIEM and test detection rules.

## Author

[Adel Bin Ateeq](https://github.com/AdelAteeq)
