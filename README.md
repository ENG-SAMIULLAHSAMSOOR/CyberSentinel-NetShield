# CyberSentinel NetShield — v1.0 portfolio

**Samiullah Samsoor | Cybersecurity / Security Operations**

NetShield is a local Windows firewall monitoring and security operations workspace integrated into CyberSentinel. It presents native firewall evidence, network telemetry, SOC findings, threat intelligence and audit/reporting tools through a browser dashboard.

This repository is a **source contribution portfolio**, not a standalone installer or the complete integrated application. The full integration is maintained separately. Inherited Signalith source history, private runtime evidence, backups and live configuration are intentionally not included.

## Architecture

```mermaid
flowchart TD
    W[Windows firewall and network telemetry] --> P[PowerShell collectors]
    E[Windows Security audit] --> P
    S[SOC findings and threat intelligence] --> D[Local database]
    P --> A[NetShield Python API]
    D --> A
    A -->|Loopback and bearer token| U[Browser workspace]
    U --> R[Reports and evidence exports]
```

## Implemented features

- Native firewall profile, policy, rule and log visibility
- Sampled TCP/UDP endpoints, interface counters and VPN adapter discovery
- Threat intelligence matching, expiration, provider health and correlation
- SOC findings investigation, report preview and native audit inspection
- CSV and SHA-256 evidence export support
- Separately launched controlled policy and application enforcement labs

Windows Firewall remains the enforcement engine. Production monitoring is read-only and automatic production blocking is disabled.

## Validation

Results observed on the integrated Windows release candidate on 6 December 2026:

| Check | Result |
| --- | --- |
| Integrated release candidate Python regression | 143 passed, 0 failed (16.937 s) |
| NetShield-specific Python regression | 29 passed |
| Authenticated API | HTTP 200 with token; HTTP 401 without token |
| Listener | IPv4 loopback, port 8772 |
| Application enforcement lab | 5/5, cleanup complete |
| Reputation enforcement primitive | 5/5, isolated lab |
| Reputation correlation / pipeline | 8/8 and 6/6, temporary databases |
| Audit evidence | Controlled rule addition and deletion observed |
| Audit JSON integrity | SHA-256 payload verification passed |

These are observed development and regression results, not an independent security certification. The 143 tests apply to the complete integrated release, not this reduced portfolio package.

## Running in the integration environment

Requires the parent CyberSentinel source and compatible SOC setup, Windows PowerShell, Windows Firewall, and its configured Python environment. The portfolio is not a standalone deployment. In the configured parent repository, run the launcher from an elevated PowerShell terminal:

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\cybersentinel\modules\netshield\Start-NetShield-Live.ps1"
```

Open http://127.0.0.1:8772/?live=1 and authenticate using the existing locally stored token. Never share that token. Installation on a second Windows system has not been independently validated.

## Limitations

This is host firewall visibility and investigation, not a production next-generation firewall, full DPI engine, or independent packet inspection appliance. Socket tuples do not prove packet paths or firewall verdicts. VPN inventory does not establish negotiated tunnel encryption. SOC findings require investigation. No claim of comprehensive attack detection or automatic production mitigation is made.

## Attribution and license

CyberSentinel builds upon [Signalith](https://github.com/jrsamsanchez/Signalith), an open-source SIEM. Preserve the accompanying upstream LICENSE, NOTICE, copyright statements and third-party attribution. NetShield and the associated SOC integration changes are presented as project contributions; inherited product functionality is not claimed as original work.

Source revision: `97e7ac98` (integrated repository). Portfolio export contains selected files only.

## Project screenshots

[View dashboard screenshots](screenshots/README.md)
