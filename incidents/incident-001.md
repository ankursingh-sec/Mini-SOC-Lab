# Incident 001 — Controlled Failed Windows Logon

| Field | Value |
|---|---|
| Case ID | INC-001 |
| Type | Security event validation / failed logon |
| Endpoint | `DESKTOP-PEKUA03` |
| Event ID | Windows Security `4625` |
| Account | `fakeuser` |
| Status | Detection validated |
| MITRE ATT&CK | T1110 — Brute Force (Wazuh mapping) |

## Summary
A controlled failed logon using a nonexistent username was performed in the isolated Windows lab. Windows recorded Event ID 4625, and Wazuh displayed a `Logon failed - fakeuser` finding.

## Event details
- Logon Type: `2` (interactive)
- Status: `0xC000006D`
- Substatus: `0xC0000064` (unknown username)
- Wazuh finding: `Logon failed - fakeuser`

## Investigation
The Windows event and Wazuh finding corresponded to the intentionally generated failed logon. The event pipeline and alert behavior were validated.

## Assessment
**PASS — controlled failed-logon telemetry and Wazuh finding validated.**

This was one authorized lab simulation. It should not be described as a confirmed real brute-force attack.

## Evidence
Attach Event Viewer and Wazuh finding screenshots. Do not include passwords or unrelated personal data.
