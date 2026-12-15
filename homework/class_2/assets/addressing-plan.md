# Addressing Plan

## 1. Which hosts are in the Republic, and which are in the Sith network?

Jedi-PC1 and Jedi-PC2 are in the Republic network. Sith-PC1 and Sith-PC2 are in the Sith network.

## 2. What is each network's network ID, subnet mask, usable host range, and broadcast address?

### Republic Network

- **Network Address (Network ID):** `10.10.10.0`
- **Network Prefix (CIDR):** `10.10.10.0/24`
- **Subnet Mask:** `255.255.255.0`
- **Usable Host Range:** `10.10.10.1 - 10.10.10.254`
- **Broadcast Address:** `10.10.10.255` (last address in subnet)

> [!TIP]
> Reserve the first usable host address (`10.10.10.1`) for the default gateway. This is typically a router or a layer 3 switch.

> [!IMPORTANT]
> - In the IP address, all host bits set to 0 = network address.
> - In the IP address, all host bits set to 1 = broadcast address.

### Sith Network

- **Network Address (Network ID):** `192.168.50.0`
- **Network Prefix (CIDR):** `192.168.50.0/24`
- **Subnet Mask:** `255.255.255.0`
- **Usable Host Range:** `192.168.50.1 - 192.168.50.254`
- **Broadcast Address:** `192.168.50.255`

> [!TIP]
> Reserve the first usable host address (`192.168.50.1`) for the default gateway. This is typically a router or a layer 3 switch.

## 3. Which IP address should each router interface use? Why must the two router interfaces have different subnets?

Both router interfaces should occupy the first usable host address (`10.10.10.1` for the Republic Network, `192.168.50.1` for the Sith Network).

This makes it easy to identify the default gateway for each subnet. It's a standard convention that minimizes confusion and simplifies troubleshooting.

The router interfaces must belong to different subnets because each interface connects to a distinct network. This allows the router to distinguish the two networks and determine how to forward traffic.

## 4. What default gateway will each PC use?

Jedi-PC1 and Jedi-PC2 will use Manaan-R1's `Fa0/0` interface (`10.10.10.1`), the Republic Network's default gateway.

Sith-PC1 and Sith-PC2 will use Manaan-R1's `Fa0/1` (`192.168.50.1`), the Sith Network's default gateway.

> [!NOTE]
> Switches like Coruscant-SW1 and Korriban-SW1 (Model 2950-24) are layer 2 switches. A layer 2 switch handles local communication between devices in the same network using MAC addresses.

> [!NOTE]
> A router like Manaan-R1 (Model 2811) makes routing decisions between networks using IP addresses.

## 5. Which devices can talk without a router? Which require Layer 3 forwarding?

Jedi-PC1 and Jedi-PC2 can communicate on the Republic Network without a router by using Coruscant-SW1, a layer 2 switch that facilitates network communication using MAC addresses. Likewise, Sith-PC1 and Sith-PC2 can communicate on the Sith Network using Korriban-SW1. Communication between the Republic Network and Sith Network is handled by layer 3 routing via Manaan-R1.