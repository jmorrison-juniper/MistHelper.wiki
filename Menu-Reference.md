# Menu Reference

**Operation Count:** MistHelper currently defines 161 actionable menu entries (0-160) with some gaps for future expansion.

Below is the authoritative list derived directly from `menu_actions` in code. **WIP** = unstable schema, **DESTRUCTIVE** = requires explicit user confirmation.

| Range | Focus | Highlights |
|-------|-------|-----------|
| 0 | Exit | Exit MistHelper |
| 1-4 | Alarms & Definitions | Org alarms, device events, audit logs (24h), gateway management IPs |
| 5-8 | WebSocket Commands | MAC table (switches), forwarding table (gateways), routing table (switches - BGP/OSPF/Static), SSR/SRX routing (128T/SRX gateways - Advanced BGP analysis) |
| 9-10 | Packet Capture | Site & org-level packet captures (wireless/wired/gateway/**switch**/scan/MxEdge) with WebSocket streaming |
| 11-15 | Org Inventory Core | Sites, inventory, device stats, port stats, VPN peer stats |
| 16-19 | Gateway Exports | Synthetic tests, devices list, site settings (HEAVY), test results by site |
| 20-28 | Location & Enrichment | Sites/gateways/devices with location info, guests, switch VC stats, combined inventory, templates, WAN overrides |
| 29-34 | Site-Scoped | Per-site ports, clients, devices, device stats, virtual chassis, Wi-Fi clients |
| 35-39 | Template Bundles | All templates, network, RF, AP, switch templates |
| 40-44 | Clients & Security | Wireless/wired clients, security events, rogue clients/APs |
| 45-53 | Configuration | Licenses, PSKs, webhooks, WLANs (org/site), beacons, maps, zones, insights |
| 54-59 | Admin & Org Mgmt | API tokens, admins, MSP (info only - requires MSP-level access), SSO, usage, MX Edge |
| 60-62 | Monitoring / Analytics | Firmware upgrade status, inventory diff (address similarity), Marvis AI troubleshooting |
| 63-65 | WIP Bulk History | 52-week device events, 52-week audit logs, gateway configs (HEAVY) |
| 66-69 | Insights API | Org SLE metrics, sites SLE summary, site insight metrics, client insights |
| 70-74 | Interactive Views | Site selection, inventory browser, device stats/tests/config views |
| 75-76 | Continuous Loops | Both run same continuous collection (5 core API calls with rate limiting) - legacy duplicate |
| 77-78 | Processing & Support | SFP transceiver merge, site support package generation |
| 79-80 | CLI / WebSocket | Interactive CLI shell, ARP via WebSocket |
| 81-86 | Advanced Insights | Device insights, const definitions export, org insights, site/device/client anomaly events |
| 87-89 | WebSocket Device Commands | Device ping, ARP, and service ping via WebSocket (real-time output) |
| 90 | AP Firmware | **DESTRUCTIVE**: Advanced AP firmware upgrade with site selection or template-based targeting, family-based auto-upgrade configuration |
| 91 | Reboot by Template | **DESTRUCTIVE**: Reboot devices by gateway template list (GatewayTemplateRebootList.CSV) |
| 92-93 | Virtual Chassis | **DESTRUCTIVE**: Convert VC switches to virtual MAC (single or bulk via VCConvert.CSV) |
| 94 | VC Status | Check virtual chassis to virtual MAC conversion status |
| 95-96 | Gateway Status | Gateway stats with freshness check, WAN port conflict detection |
| 97-98 | SSH Runner | Enhanced SSH command execution (interactive or by gateway template) |
| 99 | Switch Firmware | **DESTRUCTIVE**: Advanced switch firmware upgrade with mode selection |
| 100 | SSR Firmware | **DESTRUCTIVE**: Advanced SSR/SRX firmware upgrade with mode selection |
| 101 | TUI Mode | Launch Terminal User Interface for visual Mist API library navigation |
| 102 | WLAN RADIUS Timers | Manage WLAN RADIUS authentication timers (timeout, retries, selection, fast_dot1x) |
| 103-104 | Gateway WAN2 Variable | Set WAN2 site variables & **DESTRUCTIVE**: migrate templates to {{wan2_interface}} |
| 105-106 | Template Config | Extract DIA_Pico/Picocell configs to JSON & **DESTRUCTIVE**: apply to other templates |
| 107 | Create Test Sites | **DESTRUCTIVE**: Create 137 test sites from NorthAmericanTestSites.csv |
| 108 | Country RF Templates | **DESTRUCTIVE**: Create country-specific RF templates and assign sites |
| 109 | AP Device Profiles | **DESTRUCTIVE**: Create Device Profile per AP model with inherit/auto settings |
| 110 | Assign APs to Profiles | **DESTRUCTIVE**: Assign APs to matching Device Profiles (AP-{model}) |
| 111 | Clone Templates | **DESTRUCTIVE**: Clone Gateway Template by State/Country geography |
| 112 | Maps Manager | Interactive site floorplan and map operations (sub-menu with 19 operations) |
| 113 | WAN Probe Templates | **DESTRUCTIVE**: Configure WAN Probe Override on Gateway Templates (supports --dry-run) |
| 114 | WAN Probe Devices | **DESTRUCTIVE**: Configure WAN Probe on Device Port Overrides (supports --dry-run) |
| 115 | Interactive Login | Switch to interactive login (email/password) - Enables MSP-level API access |
| 116 | AP Firmware Report | Export AP firmware versions with upgrade recommendations (current/available/suggested) |
| 117 | MSP Inventory | MSP Inventory Export - Device inventory across all MSPs and orgs (requires MSP privileges) |
| 118 | Site Auto-Upgrade | Configure AP auto-upgrade settings for sites (all, single, list, or range) |
| 119 | Site Config Analysis | Scan all sites for zone, engagement dwell tag, and occupancy setting deviations |
| 120 | Site Analytics Config | **DESTRUCTIVE**: Apply standard RTSA/Rogue/Engagement/Occupancy settings to deviating sites |
| 121 | Site Inventory Health | Find sites with APs missing switches/gateways, or with offline infrastructure |
| 122 | Bulk RADIUS WLAN Config | Configure RADIUS WLAN auth timers (timeout, retries, fast_dot1x) for org-level WLANs |
| 123 | Traceroute | Traceroute from device to destination host (AP/Switch/Gateway) |
| 124 | OSPF Neighbors | Show OSPF neighbor adjacencies (Gateway) |
| 125 | OSPF Interfaces | Show OSPF interface status (Gateway) |
| 126 | OSPF Database | Show OSPF link-state database (Gateway) |
| 127 | OSPF Summary | Show OSPF routing summary (Gateway) |
| 128 | Show Sessions | Show active sessions on SSR/SRX gateway |
| 129 | Show Service Path | Show SSR service path entries |
| 130 | Show BGP Summary | Show BGP peer summary (Gateway/Switch) |
| 131 | Show ARP Table | Show ARP table entries (Gateway/Switch) |
| 132 | Show DHCP Leases | Show DHCP lease table (Gateway/Switch) |
| 133 | Show 802.1X Table | Show 802.1X authenticated clients (Switch) |
| 134 | Show EVPN Database | Show EVPN database entries (Switch/Gateway) |
| 135 | Resolve DNS | Test DNS resolution on SSR device |
| 136 | Monitor Traffic | Stream live traffic counters (AP/Switch/Gateway) |
| 137 | Run Top | Stream top processes on SRX gateway |
| 138 | Locate Device | Start LED blink for physical device locate (AP/Switch/Gateway) |
| 139 | Unlocate Device | Stop LED blink on device (AP/Switch/Gateway) |
| 140 | Bounce Port | **DESTRUCTIVE**: Bounce (disable/enable) a switch port |
| 141 | Cable Test | Run cable diagnostics on a switch port |
| 142 | Reprovision Device | **DESTRUCTIVE**: Reprovision Octerm-managed device |
| 143 | Re-adopt Device | **DESTRUCTIVE**: Re-adopt Octerm-managed device |
| 144 | Get ZTP Password | Retrieve ZTP password for a device |
| 145 | Get Config Commands | Retrieve rendered CLI config commands for a device |
| 146 | Upload Support File | Upload device support/debug file to Mist cloud |
| 147 | Clear ARP Cache | **DESTRUCTIVE**: Clear ARP cache on SSR device |
| 148 | Clear BGP Routes | **DESTRUCTIVE**: Clear BGP neighbor routes on SSR |
| 149 | Clear Session | **DESTRUCTIVE**: Clear active session on device |
| 150 | Clear MAC Table | **DESTRUCTIVE**: Clear MAC address table on Switch |
| 151 | Clear BPDU Errors | **DESTRUCTIVE**: Clear BPDU errors on switch ports |
| 152 | Clear Learned MACs | **DESTRUCTIVE**: Clear learned MACs from switch port |
| 153 | Clear Policy Hit Count | **DESTRUCTIVE**: Clear policy hit counters on device |
| 154 | Release DHCP Lease | **DESTRUCTIVE**: Release DHCP lease from device port |
| 155 | Release DHCP SSR | **DESTRUCTIVE**: Release DHCP lease on SSR device |
| 156 | Poll Switch Stats | Force immediate stats poll on switch |
| 157 | Create Device Snapshot | Create configuration snapshot on switch |
| 158 | Offline Device Report | Scan org inventory for devices offline beyond configurable threshold (default 48h), display summary + PrettyTable, save CSV |
| 159 | SSID Template Consolidation | 5-phase guided workflow: audit matrix, site variables, site groups, template creation, and old SSID disable |
| 160 | E911 BSSID Compliance Report | Generate CSV of all BSSIDs per radio per AP across the org, organized by site/floor for E911 compliance |

## Important Notes

- Options **14 & 18** are resource-intensive (multi-hour) and skipped during `--test`.
- **63-65** are intentionally marked WIP; expect evolution.
- **90-93, 99-100, 104, 106-111, 113-114, 140, 142-143, 147-155** should never be scripted unattended without explicit review.

## Operation Categories

```mermaid
pie title Menu Operation Categories
    "Safe (51)" : 51
    "Interactive Safe (22)" : 22
    "Interactive (25)" : 25
    "WebSocket (22)" : 22
    "Destructive (32)" : 32
    "Resource Intensive (7)" : 7
    "Continuous (2)" : 2
```
