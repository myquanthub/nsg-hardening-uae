# Azure NSG Hardening – UAE North (NESA SC-07 Compliant)
**Date:** November 2025

### 15-Second Pitch
Hardened NSG in UAE North to allow only UAE-sourced HTTPS (443) + my RDP from India. Simulated outbound C2 beacon — blocked at DNS resolution (zero exfil possible). Hit Microsoft’s official NSG Flow Logs retirement (creation blocked since June 30, 2025) — proves stronger zero-trust than logging.

### Results
| Metric                | Status                                 |
|-----------------------|----------------------------------------|
| Region                | UAE North (sovereign)                  |
| Inbound Allowed       | 443 from UAE IPs only + RDP (my IP)    |
| UAE IP Whitelisting   | Top 5 Etisalat/du CIDRs                |
| Outbound C2           | Blocked at DNS — no resolution         |
| Flow Logs             | Creation blocked (Microsoft retirement)|
| Compliance            | NESA SC-07 network segmentation       |

### Live Demo
[60-sec Loom coming soon]

### Screenshots
![RG UAE North](screenshots/rg-overview.png)
![VMs Running](screenshots/vms-running.png)
![NSG Rules](screenshots/nsg-rules.png)
![UAE IPs](screenshots/uae-ips.png)
![C2 Blocked at DNS](screenshots/c2-beacon-attempt.png)
![Flow Logs Retired](screenshots/flow-logs-retirement.png)

