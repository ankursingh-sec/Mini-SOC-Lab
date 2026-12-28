# Incident 002 — Sysmon Telemetry Ingestion & Searchability Gap

| Field | Value |
|---|---|
| Case ID | INC-002 |
| Type | Telemetry validation / SIEM visibility investigation |
| Endpoint | `DESKTOP-PEKUA03` |
| Sysmon event | Event ID `1` — Process Create |
| Status | Raw ingestion verified; searchability limitation identified |

## Summary
Sysmon Process Create events were generated on Windows and collected through the Wazuh Agent. Raw XML records were confirmed in the Wazuh 5.0 raw events index, but Threat Hunting searches did not return them.

## Confirmed observations
- Sysmon Event ID 1 records existed in Windows Event Viewer.
- Wazuh Agent collected `Microsoft-Windows-Sysmon/Operational`.
- Agent log confirmed event-channel collection.
- Raw event documents existed in `wazuh-events-raw-v5`, with original XML in `event.original`.
- Examples included `powershell.exe`, `whoami.exe`, and `ipconfig.exe`.

## Searchability finding
The mapping for `event.original` showed:
```json
{
  "type": "keyword",
  "index": false,
  "doc_values": false
}
```
The field is stored but not indexed. Therefore, searches against the XML text do not work as ordinary indexed-field queries.

## Assessment
- **PASS:** Sysmon event generation.
- **PASS:** Wazuh Agent collection and forwarding.
- **PASS:** Raw-event storage verified.
- **LIMITATION:** XML content is not searchable through the tested Threat Hunting queries.
- **NOT VERIFIED:** Custom parsed Sysmon detections or a PowerShell threat alert.

## Next action
Investigate a supported Wazuh 5.0 parsing/normalization approach, validate extracted fields, and then develop and test detection rules.

## Evidence
Attach sanitized local Sysmon event, agent collection evidence, raw index document, field mapping, and unsuccessful Threat Hunting query. Distinguish stored telemetry from searchable/detected telemetry.
