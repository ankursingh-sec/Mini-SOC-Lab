# Troubleshooting & Lab Findings

## Sysmon command not recognized
PowerShell did not find `sysmon` by command name because the executable was not in PATH. It was located at:
- `C:\Windows\sysmon64.exe`
- `C:\Users\Soc Lab\Downloads\Sysmon\sysmon64.exe`

Use the full path, e.g.:
```powershell
& "C:\Windows\sysmon64.exe" -c
```

## Sysmon configuration status
Sysmon v15.31 configuration check reported:
- Service name: `sysmon64`
- Driver name: `SysmonDrv`
- `No rules installed`

Record this as a configuration limitation. Do not claim that the current Sysmon configuration is generating all desired event types until a suitable configuration is applied and validated.

## Wazuh raw XML search limitation
`event.original` was mapped with `index: false` and `doc_values: false`. Raw XML may be stored in a document without being searchable using ordinary text queries. This does not by itself prove telemetry was not ingested.

## Safe GitHub publishing checklist
- Never commit passwords, API tokens, enrollment keys, private keys, credential environment files, or certificates.
- Review screenshots for sensitive information.
- Consider replacing lab IPs and hostnames with placeholders if you prefer not to publish them.
- Distinguish verified findings from assumptions.
