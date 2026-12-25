# Evidence inventory and sanitization

33 screenshots from the updated ZIP, plus two original shutdown-mode captures supplied earlier in the same lab conversation. All reviewed visually; copies were re-encoded as PNG without metadata. Opaque pixel redactions or cropping remove credential values where observed. No test outputs were otherwise altered. MAC addresses and IPv4 addresses are simulated lab identifiers, not passwords.

| Evidence | Review / handling |
|---|---|
| [01-initial-interface-status.png](../screenshots/01-switch-setup/01-initial-interface-status.png) | Removed Windows taskbar |
| [02-hostname-configuration.png](../screenshots/01-switch-setup/02-hostname-configuration.png) | No credential values visible; re-encoded, metadata stripped |
| [03-startup-configuration.png](../screenshots/01-switch-setup/03-startup-configuration.png) | Removed Windows taskbar |
| [04-privileged-access-security.png](../screenshots/01-switch-setup/04-privileged-access-security.png) | Opaque redaction of password command argument and entire hash value; Removed Windows taskbar |
| [05-default-vlan-database.png](../screenshots/02-vlan-segmentation/05-default-vlan-database.png) | No credential values visible; re-encoded, metadata stripped |
| [06-vlan-creation.png](../screenshots/02-vlan-segmentation/06-vlan-creation.png) | No credential values visible; re-encoded, metadata stripped |
| [07-access-port-assignment.png](../screenshots/02-vlan-segmentation/07-access-port-assignment.png) | No credential values visible; re-encoded, metadata stripped |
| [08-physical-network-topology.png](../screenshots/02-vlan-segmentation/08-physical-network-topology.png) | Removed Windows taskbar |
| [09-interface-link-verification.png](../screenshots/02-vlan-segmentation/09-interface-link-verification.png) | Removed Windows taskbar |
| [10a-it-ip-configuration.png](../screenshots/02-vlan-segmentation/10a-it-ip-configuration.png) | Removed Windows taskbar |
| [10b-employee-ip-configuration.png](../screenshots/02-vlan-segmentation/10b-employee-ip-configuration.png) | Removed Windows taskbar |
| [11a-vlan10-successful-ping.png](../screenshots/02-vlan-segmentation/11a-vlan10-successful-ping.png) | No credential values visible; re-encoded, metadata stripped |
| [11b-vlan20-successful-ping.png](../screenshots/02-vlan-segmentation/11b-vlan20-successful-ping.png) | No credential values visible; re-encoded, metadata stripped |
| [12a-cross-vlan-it-to-employees.png](../screenshots/02-vlan-segmentation/12a-cross-vlan-it-to-employees.png) | No credential values visible; re-encoded, metadata stripped |
| [12b-cross-vlan-employees-to-it.png](../screenshots/02-vlan-segmentation/12b-cross-vlan-employees-to-it.png) | No credential values visible; re-encoded, metadata stripped |
| [13a-controlled-ip-change.png](../screenshots/02-vlan-segmentation/13a-controlled-ip-change.png) | No credential values visible; re-encoded, metadata stripped |
| [13b-layer2-isolation-test.png](../screenshots/02-vlan-segmentation/13b-layer2-isolation-test.png) | No credential values visible; re-encoded, metadata stripped |
| [14a-arp-broadcast-forwarding.png](../screenshots/03-packet-analysis/14a-arp-broadcast-forwarding.png) | No credential values visible; re-encoded, metadata stripped |
| [14b-arp-ethernet-frame.png](../screenshots/03-packet-analysis/14b-arp-ethernet-frame.png) | No credential values visible; re-encoded, metadata stripped |
| [15-dynamic-mac-address-table.png](../screenshots/03-packet-analysis/15-dynamic-mac-address-table.png) | No credential values visible; re-encoded, metadata stripped |
| [16-sticky-mac-port-security-verification.png](../screenshots/04-port-security/16-sticky-mac-port-security-verification.png) | Cropped below secure MAC table and before running-config credential hash |
| [interface-recovery.png](../screenshots/04-port-security/interface-recovery.png) | No credential values visible; re-encoded, metadata stripped |
| [port-security-final-verification.png](../screenshots/04-port-security/port-security-final-verification.png) | No credential values visible; re-encoded, metadata stripped |
| [port-security-restored-connectivity.png](../screenshots/04-port-security/port-security-restored-connectivity.png) | No credential values visible; re-encoded, metadata stripped |
| [port-security-restrict-ping.png](../screenshots/04-port-security/port-security-restrict-ping.png) | No credential values visible; re-encoded, metadata stripped |
| [port-security-restrict-topology.png](../screenshots/04-port-security/port-security-restrict-topology.png) | No credential values visible; re-encoded, metadata stripped |
| [port-security-restrict-violation.png](../screenshots/04-port-security/port-security-restrict-violation.png) | No credential values visible; re-encoded, metadata stripped |
| [post-recovery-ping.png](../screenshots/04-port-security/post-recovery-ping.png) | No credential values visible; re-encoded, metadata stripped |
| [18-shutdown-violation-cli.png](../screenshots/04-port-security/18-shutdown-violation-cli.png) | Removed Windows taskbar |
| [17-shutdown-violation-topology.png](../screenshots/04-port-security/17-shutdown-violation-topology.png) | Removed Windows taskbar |
| [configuration-save-confirmation.png](../screenshots/05-final-hardening/configuration-save-confirmation.png) | No credential values visible; re-encoded, metadata stripped |
| [startup-config-verification-part1.png](../screenshots/05-final-hardening/startup-config-verification-part1.png) | Opaque redaction of entire hash value |
| [startup-config-verification-part2.png](../screenshots/05-final-hardening/startup-config-verification-part2.png) | No credential values visible; re-encoded, metadata stripped |
| [unused-ports-shutdown-configuration.png](../screenshots/05-final-hardening/unused-ports-shutdown-configuration.png) | No credential values visible; re-encoded, metadata stripped |
| [unused-ports-verification.png](../screenshots/05-final-hardening/unused-ports-verification.png) | No credential values visible; re-encoded, metadata stripped |
