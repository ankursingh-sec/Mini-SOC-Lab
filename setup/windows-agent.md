# Windows 10 Endpoint & Wazuh Agent

## Endpoint
- Hostname: `DESKTOP-PEKUA03`
- VMnet2 IP: `192.168.200.129`
- Wazuh Agent: `5.0.0`
- Agent ID: `001`
- Agent service: `WazuhSvc`

## Configuration
Agent config: `C:\Program Files (x86)\ossec-agent\ossec.conf`

Sysmon event-channel collection entry:
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Agent log: `C:\Program Files (x86)\ossec-agent\ossec.log`

The agent was enrolled and active. Its log confirmed collection of the Sysmon Operational channel during Exercise 2.
