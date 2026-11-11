# SSH Authentication Activity Analysis

## Summary
A controlled SSH lab on an Ubuntu virtual machine generated
three failed password attempts followed by a successful login.
The activity was performed locally by the lab operator.

## Environment
- Platform: Ubuntu on VirtualBox
- Service: OpenSSH
- Account: kali
- Source address: 127.0.0.1 (loopback)
- Log source: systemd journal, identifier sshd
- Evidence file: ssh-events.log
- Time zone: UTC

## Timeline - 11 November 2026
| Time (UTC) | Event |
|---|---|
| 09:23:46 | First failed password attempt |
| 09:23:52 | Second failed password attempt |
| 09:23:57 | Third failed password attempt |
| 09:23:59 | Unauthenticated connection closed |
| 09:26:56 | Password accepted and session opened |
| 09:29:34 | User disconnected and session closed |

## Findings
- Three failed attempts occurred within 11 seconds.
- A successful login occurred 2 minutes 59 seconds after
  the final failed attempt.
- The failed attempts used source port 60336.
- The successful login used source port 44880,
  indicating a separate connection.
- PAM messages describe related authentication events;
  they were not counted as additional password attempts.

## Assessment
In a real environment, repeated failures followed by success
would warrant investigation. These logs alone do not prove
brute force, stolen credentials, or malicious intent.

In this lab, both the failed and successful attempts were
intentional and authorized. No compromise was demonstrated.

## Recommended Follow-up
- Confirm whether the account owner recognizes the activity.
- Review session activity and other relevant logs.
- Consider SSH keys and appropriate authentication controls.
- Restrict SSH access to necessary sources.
- Monitor repeated failures and investigate suspicious patterns.

These are recommendations, not controls implemented in this lab.

## Evidence Integrity
A SHA-256 checksum was generated after exporting the logs.
Verification returned OK.

The checksum can detect later changes against this reference.
It does not independently prove the original logs are authentic.

## Limitations
This exercise used one VM and a loopback connection.
It did not test remote attack attribution, a SIEM,
automated alerting, or automated response.


