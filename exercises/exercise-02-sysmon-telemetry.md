# Exercise 02 — Sysmon Process Creation Telemetry

**Status:** Raw telemetry ingestion verified; Threat Hunting search limitation documented.

## Goal
Validate Sysmon Process Create event generation, Wazuh Agent collection, forwarding, and SIEM record visibility.

## Collection
The Windows Agent collected `Microsoft-Windows-Sysmon/Operational` as an event channel using `eventchannel` log format. Agent log evidence confirmed collection.

## Results
- Sysmon Event ID `1` (Process Create) was visible in Windows Event Viewer.
- Raw Sysmon XML was confirmed in the Wazuh raw events index.
- Examples included `powershell.exe`, `whoami.exe`, and `ipconfig.exe`.
- Threat Hunting searches for Sysmon/process names/Event ID 1 did not return the raw XML documents.

## Searchability investigation
The index mapping showed:
```json
"event": {
  "properties": {
    "original": {
      "type": "keyword",
      "index": false,
      "doc_values": false
    }
  }
}
```
`event.original` stores the XML but is not indexed for normal field searches. This explains why searches against the XML content did not return matching records.

## Conclusion
**Confirmed:** Sysmon generation, Agent collection, forwarding, and raw-event storage.  
**Not confirmed:** Custom parsed Sysmon detections or a PowerShell threat alert.

**Follow-up:** Validate an appropriate Wazuh 5.0 parsing/search pipeline before developing detections.

## Evidence to attach
- Sysmon Event Viewer Event ID 1
- Agent log showing event-channel collection
- Raw indexed event evidence
- Mapping excerpt showing `event.original` is not indexed
- Threat Hunting query with no results, labeled as a searchability limitation
