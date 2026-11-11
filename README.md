# Mini SOC Lab: SSH Authentication Analysis

A hands-on investigation of SSH authentication logs on an
Ubuntu virtual machine.

## Objective
Generate controlled authentication events, analyze the logs,
build a timeline, and document findings without overstating
what the evidence proves.

## Tools
- Ubuntu on Oracle VirtualBox
- OpenSSH
- journalctl
- grep
- sha256sum

## Lab Design
The SSH client and server ran on the same VM.
Connections used 127.0.0.1 (loopback).
All activity was performed by the lab operator.

## Results
- Three failed password attempts within 11 seconds.
- One successful login 2 minutes 59 seconds after the last failure.
- Session closure recorded after the successful login.
- Exported evidence protected with a SHA-256 reference checksum.

## Files
- [Investigation report](incident-report.md)
- [SSH event logs](ssh-events.log)
- [Evidence checksum](ssh-events.log.sha256)

## Verify Evidence Integrity
Run from the project directory:

```bash
sha256sum -c ssh-events.log.sha256
```

Expected result: `ssh-events.log: OK`

## Skills Practiced
- Linux authentication log analysis
- Event filtering and correlation
- Timeline reconstruction
- Evidence integrity verification
- Technical reporting

## Limitations
This is a manual log-analysis lab.
It does not include a SIEM or automated detection.
The activity was authorized and does not demonstrate a compromise.
