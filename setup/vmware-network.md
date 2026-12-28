# VMware Lab Network

## Known layout
- Isolated network: `VMnet2`
- Ubuntu Wazuh VM: `192.168.200.128`
- Windows 10 endpoint: `192.168.200.129`
- Ubuntu also uses NAT for setup/update internet access.

## Purpose
VMnet2 provides a separate lab segment for SIEM-to-endpoint communication. Keep test activity inside systems you own or are authorized to monitor.

If the lab configuration changes, verify addresses using VMware adapter settings, `ipconfig` on Windows, or `ip addr` on Ubuntu. Avoid screenshots exposing unrelated private network details.
