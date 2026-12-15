# Questions

## Checkpoint A

### Question: Why can two PCs on the same switch talk before the router works?

Two PCs on the same switch can communicate without a router because a layer 2 switch handles MAC addresses. Since the two PCs are on the subnet and share a switch, they can communicate via MAC addresses. Layer 3 routing isn't needed for intra-subnet communication.

## Phase 4

### Question: Why does neither 2950 need an IP address to forward traffic between its connected PCs? (Optional later: add a management SVI and ip default-gateway for remote switch administration.)

The 2950 switches don't need an IP address to forward traffic between connected PCs because Layer 2 switching uses MAC addresses to forward traffic.