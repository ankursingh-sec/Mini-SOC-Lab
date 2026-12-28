# Mini-SOC Lab | Wazuh SIEM & Windows Endpoint Monitoring

A hands-on SOC learning lab built in VMware to practice endpoint telemetry collection, security event monitoring, alert investigation, and incident documentation.

> **Status:** Exercise 1 passed. Exercise 2 raw telemetry ingestion verified; a searchability limitation is documented. Exercise 3 is planned, not completed.

## Objectives
- Deploy and operate Wazuh SIEM in a virtualized lab.
- Connect a Windows endpoint using the Wazuh Agent.
- Generate controlled security events and validate telemetry.
- Investigate findings and map activity to MITRE ATT&CK where appropriate.
- Document evidence, limitations, and results.

## Lab Architecture

| Component | Role | Details |
|---|---|---|
| Ubuntu VM | Wazuh 5.0 all-in-one SIEM | VMnet2: `192.168.200.128` |
| Windows 10 Pro VM | Monitored endpoint | VMnet2: `192.168.200.129` |
| VMware network | Isolated lab segment | `VMnet2` |
| Wazuh Agent | Endpoint collection | Agent ID `001`, version 5.0.0 |
| Endpoint hostname | Windows host | `DESKTOP-PEKUA03` |

Ubuntu also had a NAT interface for setup and updates. The SIEM and endpoint communicate over the isolated VMnet2 segment.

## Technology Stack
VMware Workstation · Ubuntu · Wazuh 5.0 · Windows 10 Pro · Wazuh Agent 5.0.0 · Sysmon 15.31 · Windows Event Viewer · PowerShell · MITRE ATT&CK

## Completed Exercises

### Exercise 1 — Failed Windows Logon Detection
**Status: PASS**

A controlled failed logon using a nonexistent account was generated on the Windows endpoint. Windows Security recorded Event ID `4625`, and Wazuh displayed a `Logon failed - fakeuser` finding.

Verified details:
- Account: `fakeuser`
- Logon Type: `2`
- Status: `0xC000006D`
- Substatus: `0xC0000064` (unknown username)
- Wazuh finding: `Logon failed - fakeuser`
- Wazuh MITRE mapping: Brute Force / `T1110`

This was a controlled single failed-logon simulation—not proof of a real brute-force campaign.

See [Exercise 01](exercises/exercise-01-failed-logon.md) and [Incident 001](incidents/incident-001.md).

### Exercise 2 — Sysmon Process Creation Telemetry
**Status: Raw telemetry ingestion verified; searchability limitation documented**

Sysmon Event ID `1` (Process Create) was generated. The Wazuh Agent collected the `Microsoft-Windows-Sysmon/Operational` event channel, and raw Sysmon XML records were confirmed in the Wazuh raw events index. Observed process examples included `powershell.exe`, `whoami.exe`, and `ipconfig.exe`.

Threat Hunting searches did not return these raw records. Investigation showed `event.original` was mapped as `index: false` and `doc_values: false`, meaning the XML was stored but not indexed for normal searches.

**Confirmed:** event generation, agent collection, forwarding, and raw storage.  
**Not confirmed:** custom parsed detections or a PowerShell threat alert.

See [Exercise 02](exercises/exercise-02-sysmon-telemetry.md) and [Incident 002](incidents/incident-002.md).

## Current Limitations / Next Work
- Validate a supported parsing/normalization path to make Sysmon fields searchable.
- Build detections only after extracted fields and alert behavior are tested.
- Windows persistence investigation (`T1547.001`) is planned, not yet completed.
- Add sanitized screenshots of the architecture, verified alert, Sysmon event, and raw ingestion.

## Repository Structure
```text
Mini-SOC-Lab/
├── README.md
├── architecture/soc-network.mmd
├── setup/
│   ├── vmware-network.md
│   ├── ubuntu-wazuh.md
│   └── windows-agent.md
├── exercises/
│   ├── exercise-01-failed-logon.md
│   └── exercise-02-sysmon-telemetry.md
├── incidents/
│   ├── incident-001.md
│   └── incident-002.md
├── docs/troubleshooting.md
└── screenshots/README.md
```

## Safety & Scope
All activity described here was performed in a controlled virtual lab on systems owned or authorized by the user. This is a learning project focused on defensive monitoring and incident response.

## Disclaimer
This is a learning project, not a production SOC deployment. Conclusions are limited to the evidence collected in the lab.
