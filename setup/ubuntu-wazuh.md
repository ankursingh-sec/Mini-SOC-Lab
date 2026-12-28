# Ubuntu Wazuh SIEM Setup Notes

Ubuntu VM hosts the Wazuh 5.0 all-in-one deployment.
- VMnet2 address: `192.168.200.128`
- Dashboard: `https://192.168.200.128`
- Manager service: `wazuh-manager.service`

## Wazuh 5.0 path notes
This lab uses Wazuh 5.0's newer layout; older Wazuh 4 paths may not apply.
- Manager installation: `/var/wazuh-manager`
- Configuration: `/etc/wazuh-manager`
- Main manager config: `/etc/wazuh-manager/wazuh-manager.conf`
- Manager log: `/var/wazuh-manager/logs/wazuh-manager.log`

Indexer endpoint used during investigation: `https://127.0.0.1:9200`. Local credentials are stored in `/etc/wazuh-indexer/export/credentials.env`; **never commit that file or its contents**.

The manager service was verified active during lab work. Keep passwords, tokens, certificates, and private configuration files out of GitHub.
