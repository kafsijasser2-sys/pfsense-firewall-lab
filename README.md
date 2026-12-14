# pfSense Firewall Lab

Installation and configuration of a pfSense firewall in VMware Workstation, with three zones: WAN (Internet), LAN (internal network) and DMZ (web server).

## Architecture

| Element | Interface / network | IP address |
| --- | --- | --- |
| pfSense WAN | em0, bridged | DHCP |
| pfSense LAN | em1, VMnet11 | 192.168.11.1/24 |
| pfSense DMZ | em2, VMnet12 | 192.168.12.1/24 |
| Windows 10 client | LAN | 192.168.11.2/24 |
| Windows Server 2019 | DMZ | 192.168.12.2/24 |

## Firewall objectives

1. Internet access from the LAN client
2. Social network blocking with pfBlockerNG (Facebook, YouTube, TikTok, Instagram)
3. Ping and web access from the LAN client to the DMZ server
4. Remote access with OpenVPN (UDP 1194, tunnel 10.8.0.0/24)
5. SSH to the server only from the administrator client

## Files

- `pfSense.gns3`: GNS3 topology. The VMs are not included, so update the `vmx_path` values to match your machine.

## Results
All five rules were tested and work.

![Topology](screenshots/topology.png)
![LAN rule ](screenshots/lan-rule.png)
![LAN rule 2](screenshots/lan-rule2.png)
![LAN rule 3](screenshots/lan-rule3.png) 
![Web server access](screenshots/web-test.png)
