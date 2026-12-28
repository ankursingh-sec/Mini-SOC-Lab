# Exercise 01 — Failed Windows Logon Detection

**Status:** PASS  
**Goal:** Generate a controlled failed logon and verify Windows telemetry reaches Wazuh and creates a finding.

## Simulation
A failed logon using a nonexistent account (`fakeuser`) was generated on the Windows 10 lab endpoint.

## Evidence
- Windows Security Event ID: `4625` — An account failed to log on
- Account: `fakeuser`
- Logon Type: `2`
- Status: `0xC000006D`
- Substatus: `0xC0000064` — unknown username
- Wazuh finding: `Logon failed - fakeuser`
- Wazuh MITRE mapping: Brute Force / `T1110`

## Assessment
**PASS:** Windows recorded the controlled failed logon and Wazuh generated a finding.

One controlled failure is not enough to claim a real brute-force attack. This exercise validates the event pipeline and alert behavior.

## Evidence to attach
- Event Viewer Event ID 4625 screenshot
- Wazuh finding screenshot
- Redact unrelated user/system details as appropriate
