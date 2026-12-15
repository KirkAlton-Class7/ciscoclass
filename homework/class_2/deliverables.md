# Class 2 Lab Deliverables

## Overview
- [Addressing plan](assets/addressing-plan.md)
- [Packet Tracer file](assets/kotor-manaan-routing-works.pkt)
- [Written answers](assets/questions.md)

## Checkpoint A — Before routing

| Evidence | Replies |
| --- | --- |
| [Jedi-PC1 → Jedi-PC2](assets/checkpoint-a/jedi-pc1-to-jedi-pc2.png) | 4/4 |
| [Sith-PC1 → Sith-PC2](assets/checkpoint-a/sith-pc1-to-sith-pc2.png) | 4/4 |
| [Jedi-PC1 → Sith-PC1](assets/checkpoint-a/jed-pc1-to-sith-pc1-fail.png) | 0/4 |
| [Sith-PC1 → Jedi-PC1](assets/checkpoint-a/sith-pc1-to-jedi-pc1-fail.png) | 0/4 |

## Checkpoint B — Router and gateways

| Evidence | Result |
| --- | --- |
| [Interface status](assets/checkpoint-b/manaan-show-ip-interface-brief.png) | Fa0/0 and Fa0/1 up/up |
| [Routing table](assets/checkpoint-b/manaan-show-ip-route.png) | Both /24 networks directly connected |
| [Jedi-PC1 gateway ping](assets/checkpoint-b/jedi-pc1-gateway-ping.png) | 4/4 |
| [Sith-PC1 gateway ping](assets/checkpoint-b/sith-pc1-gateway-ping.png) | 4/4 |

## Phase 4 — Switch inspection

| Switch | Port status | MAC learning | Configuration save |
| --- | --- | --- | --- |
| CORUSCANT-SW1 | [Interfaces](assets/phase-4/coruscant-sw1-show-interface-status.png) | [MAC table](assets/phase-4/coruscant-show-mac-address-table.png) | [Startup config saved](assets/phase-4/coruscant-sw1-copy-running-config.png) |
| KORRIBAN-SW1 | [Interfaces](assets/phase-4/korriban-sw1-show-interface-status.png) | [MAC table](assets/phase-4/korriban-show-mac-address-table.png) | [Startup config saved](assets/phase-4/korriban-sw1-copy-running-config.png) |

## Checkpoint C — After routing

| Evidence | Result |
| --- | --- |
| [Jedi-PC1 pings and traceroute](assets/checkpoint-c/inter-network-pings-jedi-pc1.png) | Remote PC1 4/4, remote PC2 3/4. Trace through `10.10.10.1`. |
| [Sith-PC1 pings and traceroute](assets/checkpoint-c/sith-network-pings-jedi-pc1.png) | Remote PC1 4/4, remote PC2 3/4. Trace through `192.168.50.1`. |

### Simulation

![Packet Tracer simulation of traffic between the two LANs](assets/checkpoint-c/pdu-simulation.gif)

[Siulation MP4 Recording](assets/checkpoint-c/pdu-simulation.mp4)


## Evidence In Progress

- Phase 6: In progress
- Phase 7: In progress