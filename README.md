# Enterprise Network Security Lab

**James Stahler | Cisco Packet Tracer | December 25, 2026**

A hands-on Layer 2 networking and switch-hardening lab that simulates an IT department and an employee network on one Cisco Catalyst 2960 access switch. I designed and configured the VLANs, verified normal and blocked connectivity, analyzed ARP and MAC learning, tested two port-security violation modes, and restored service after a simulated unauthorized-device incident.

This is an educational simulation, not a production deployment.

## Highlights

- Created two VLANs and assigned four access interfaces using Cisco IOS.
- Verified 0% packet loss within each VLAN and 100% loss between the two unrouted subnets.
- Isolated the Layer 2 variable by temporarily placing a host in the same IPv4 subnet but a different VLAN; reviewed ARP forwarding in Simulation Mode.
- Verified the switch learned all four workstation MAC addresses dynamically.
- Configured sticky MAC port security on Fa0/1, tested shutdown and restrict modes, and recovered an error-disabled interface.
- Disabled 20 unused FastEthernet ports and saved the final IOS configuration to NVRAM.

## Topology

![Original four-workstation topology](screenshots/02-vlan-segmentation/08-physical-network-topology.png)

| Device | Switch interface | VLAN | IPv4 address | MAC address |
|---|---|---|---|---|
| IT-PC1 | Fa0/1 | 10 (IT) | 192.168.10.10/24 | 0030.F2C4.AEE4 |
| IT-PC2 | Fa0/2 | 10 (IT) | 192.168.10.11/24 | 00D0.BC27.5464 |
| EMP-PC1 | Fa0/3 | 20 (EMPLOYEES) | 192.168.20.10/24 | 0090.0C3D.983D |
| EMP-PC2 | Fa0/4 | 20 (EMPLOYEES) | 192.168.20.11/24 | 0009.7CC7.D411 |
| ROGUE-PC | Temporarily substituted on Fa0/1 | 10 (test only) | 192.168.10.99/24 | 00D0.D3C5.D486 |

All four legitimate PCs connect via copper straight-through Ethernet. No default gateway or DNS server is configured; no router is present. ROGUE-PC (displayed as ROUGE-PC in the screenshots) is disconnected at the end of the test. Fa0/5–24 are administratively disabled; Gi0/1–2 are disconnected but left enabled for future uplinks. VLAN 1 contains the remaining default access ports; its management SVI has no IP address and is shut down.

## 1. Switch provisioning and VLAN configuration

I inspected the baseline, assigned the hostname `SW2-ACCESS`, configured a disposable privileged EXEC secret, tested authentication, and saved the configuration.

```ios
enable
configure terminal
hostname SW2-ACCESS
vlan 10
 name IT
exit
vlan 20
 name EMPLOYEES
exit
interface fastEthernet 0/1
 description IT-PC1
 switchport mode access
 switchport access vlan 10
exit
! Repeat for Fa0/2–4 using the addressing table above.
end
show vlan brief
show ip interface brief
```

![Verified VLAN port membership](screenshots/02-vlan-segmentation/07-access-port-assignment.png)

The VLAN identifier and IPv4 subnet are independent: matching their numbers is an administrative convention, not a protocol requirement.

## 2. Connectivity validation and packet analysis

| Test | Observed result | Evidence |
|---|---|---|
| IT-PC1 → IT-PC2 | 4/4 replies, 0% loss | [VLAN 10 ping](screenshots/02-vlan-segmentation/11a-vlan10-successful-ping.png) |
| EMP-PC1 → EMP-PC2 | 4/4 replies, 0% loss | [VLAN 20 ping](screenshots/02-vlan-segmentation/11b-vlan20-successful-ping.png) |
| IT-PC1 → EMP-PC1 | 0/4 replies, 100% loss | [IT to Employees](screenshots/02-vlan-segmentation/12a-cross-vlan-it-to-employees.png) |
| EMP-PC1 → IT-PC1 | 0/4 replies, 100% loss | [Employees to IT](screenshots/02-vlan-segmentation/12b-cross-vlan-employees-to-it.png) |
| IT-PC1 → temporary 192.168.10.50 in VLAN 20 | 100% loss, no target ARP entry | [Controlled test](screenshots/02-vlan-segmentation/13b-layer2-isolation-test.png) |
| ARP broadcast | Forwarded to IT-PC2 only, not employee ports | [Simulation event list](screenshots/03-packet-analysis/14a-arp-broadcast-forwarding.png) |
| Dynamic MAC learning | Four correct VLAN-to-port entries | [CAM table](screenshots/03-packet-analysis/15-dynamic-mac-address-table.png) |

Cross-subnet failure alone does not prove VLAN isolation because the default gateway is missing. To remove that variable, I temporarily assigned EMP-PC1 192.168.10.50/24 while keeping it in VLAN 20. IT-PC1 attempted local ARP resolution, but the broadcast never reached EMP-PC1. I then restored EMP-PC1 to 192.168.20.10.

![ARP frame analysis](screenshots/03-packet-analysis/14b-arp-ethernet-frame.png)

The captured Ethernet II frame has broadcast destination MAC FFFF.FFFF.FFFF, EtherType 0x0806, and an ARP request (opcode 1) for 192.168.10.50. The switch associates the untagged frame with VLAN 10 based on ingress port Fa0/1. A Layer 2 switch learns source MAC addresses and uses destination MAC addresses for forwarding; an endpoint ARP cache maps IPv4 addresses to MAC addresses.

## 3. Port security and incident response

I enabled port security only on Fa0/1 for this exercise, with a maximum of one secure MAC and sticky learning. IT-PC1's MAC was automatically learned and added to the running configuration.

```ios
configure terminal
interface fastEthernet 0/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
end
show port-security interface fastEthernet 0/1
show port-security address
copy running-config startup-config
```

The authorized sticky MAC was 0030.F2C4.AEE4. I substituted a simulated rogue PC on the same interface and generated traffic with a ping. Its distinct MAC caused a violation.

| Test | Observed result | Evidence |
|---|---|---|
| Sticky learning | Secure-up, one sticky MAC, zero violations | [Configuration verification](screenshots/04-port-security/16-sticky-mac-port-security-verification.png) |
| Shutdown violation | Secure-shutdown, err-disabled, violation count 1; rogue MAC logged | [CLI](screenshots/04-port-security/18-shutdown-violation-cli.png) · [Topology](screenshots/04-port-security/17-shutdown-violation-topology.png) |
| Manual recovery | Secure-up, authorized sticky MAC retained | [Recovery](screenshots/04-port-security/interface-recovery.png) · [Successful ping](screenshots/04-port-security/post-recovery-ping.png) |
| Restrict violation | Secure-up, connected, four violations logged and counted; rogue ping 100% loss | [CLI](screenshots/04-port-security/port-security-restrict-violation.png) · [Ping](screenshots/04-port-security/port-security-restrict-ping.png) |
| Final restoration | Original PC reconnected; shutdown mode restored; 0% packet loss | [Final verification](screenshots/04-port-security/port-security-final-verification.png) · [Connectivity](screenshots/04-port-security/port-security-restored-connectivity.png) |

![Shutdown violation and err-disabled interface](screenshots/04-port-security/18-shutdown-violation-cli.png)

After removing the unauthorized device and reconnecting the original workstation, I recovered the interface:

```ios
configure terminal
interface fastEthernet 0/1
 shutdown
 no shutdown
end
show interfaces status
show port-security address
```

Restrict mode blocks unauthorized frames and counts/logs violations while leaving the port operational. Protect mode silently drops unauthorized frames; it was studied but not physically tested in this lab. The final mode is shutdown. MAC-based controls are supplementary, not proof of device identity.

## 4. Final hardening and persistence

```ios
configure terminal
interface range fastEthernet 0/5 - 24
 shutdown
exit
end
show interfaces status
copy running-config startup-config
show startup-config
```

![Final interface status](screenshots/05-final-hardening/unused-ports-verification.png)

The four active interfaces remained connected. All 20 unused FastEthernet interfaces were disabled. A successful save was confirmed with `[OK]`; an unnecessary second save attempt had a mistyped destination filename, but the later startup-config captures confirm the intended settings persisted. The screenshots do not demonstrate a reboot test.

## Troubleshooting and lessons learned

- **Duplicate IPv4 warning:** During restoration of the temporary EMP-PC1 address, Packet Tracer reported that the address was already used. I checked endpoint addressing, corrected the conflict, restored the design, and repopulated the switch MAC table. The exact duplicate assignment is not separately evidenced in the final capture set.
- **Empty or incomplete CAM table:** Dynamic MAC addresses age out. Generating same-VLAN traffic immediately before inspection populated all four expected entries.
- **Simulation noise:** An initial capture showed STP rather than ARP. I narrowed the event filters to ARP and ICMP and repeated the controlled experiment.
- **Port security initially did not trigger:** The rogue PC had no IPv4 address, so it was not generating the intended ping/ARP traffic. After assigning the test address, the switch logged the violation.
- **CLI syntax:** The simulator rejected a VLAN-specific MAC-table command. Context-sensitive help revealed supported arguments, including `dynamic`, which I used instead.
- **Configuration persistence:** Running configuration and startup configuration are separate; the Packet Tracer project must also be saved as a separate file.

## Repository contents and reproduction

- [Sanitized configuration guide](configurations/SW2-ACCESS.txt): reconstructed implementation commands from the documented lab, not a verbatim device export.
- [Evidence inventory](documentation/evidence-index.md): all 33 submitted screenshots plus two original shutdown test captures.
- [Publication checklist](documentation/publication-checklist.md): binary credential review and safe publication instructions.
- `packet-tracer/enterprise-network-security-lab.pkt`: original saved simulator project, renamed without modifying bytes; contains a disposable lab-only credential as confirmed by the author; the embedded configuration has not been independently scanned.

To reproduce, open a new Packet Tracer workspace, add a Catalyst 2960 and four PCs, apply the configuration guide, connect and configure endpoints using the topology table, and repeat the verification commands. Alternatively, download and open the included original project in an isolated Packet Tracer workspace. The configuration guide omits any original secret or hash; choose a new disposable lab-only secret if testing authentication. If rebuilding with new PCs, let sticky learning discover the new authorized MAC instead of copying the original simulated MAC.

## Scope and limitations

This is a single-switch educational lab. The tests demonstrate behavior in Packet Tracer, not on physical production equipment. No trunk, inter-VLAN routing, ACL, DHCP snooping, DAI, 802.1X, SSH, parking VLAN, BPDU Guard or PortFast deployment is claimed. The two unused Gigabit uplinks are reserved for future expansion and remain enabled; production hardening would also disable unused uplinks. Port security was enabled only on Fa0/1. The simulator uses a legacy Type 5 hash; production systems should use stronger supported secret mechanisms. No live reboot, long-duration monitoring, throughput benchmark or independent re-execution of the final binary was performed.

## Skills demonstrated

Cisco IOS CLI navigation · VLAN provisioning · Ethernet switching · IPv4 addressing · ARP/ICMP packet analysis · MAC address learning · switch port security · syslog interpretation · incident triage and recovery · Layer 1–3 troubleshooting · NVRAM persistence · technical documentation.

## Related portfolio projects

- [Active Directory Homelab](https://github.com/JamesStahler/active-directory-homelab) — Windows Server, DNS, domain joins, and identity administration.
- [Cybersecurity & IT Project Collection](https://github.com/JamesStahler/soc-analyst-portfolio) — log analysis, Wireshark, Nmap, coursework, and Python simulations.
- [Live portfolio](https://jamesstahler.github.io/cybersecurity-portfolio/)

**Author:** James Stahler | [GitHub](https://github.com/JamesStahler)
