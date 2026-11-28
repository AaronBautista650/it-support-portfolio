# Network Basics

## Objective

I wanted to learn how to check a Linux machine's network from the terminal: its addresses, where its traffic goes, how it resolves names, which ports it listens on, and whether it can reach another machine. Help desk tickets often start with "I can't get to the server" or "the internet is down," and I need to work from the machine outward without guessing. I used the two-adapter setup on UBU01 to see how labnet and the internet are separated.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, running in VirtualBox
- Adapter 1: `enp0s3`, on labnet, `192.168.10.30/24`, static
- Adapter 2: `enp0s8`, NAT, `10.0.3.15/24`, from DHCP. Default gateway `10.0.3.2`
- DC01 on labnet at `192.168.10.10`
- User: `labadmin`, home folder `/home/labadmin`
- Tools: `ip`, `resolvectl`, `getent`, `ss`, `ping`, `tracepath`

## Steps

**Part 1: Check the interfaces and addresses.** I ran:

```
ip -br addr
```

The short format shows one line per interface. `lo` is the loopback at `127.0.0.1`. `enp0s3` is `UP` with `192.168.10.30/24`, the labnet address. `enp0s8` is `UP` with `10.0.3.15/24`, the NAT address. Both also have IPv6 addresses. The `/24` after each IPv4 address is the subnet mask in short form, meaning the first 24 bits are the network part.

![ip -br addr showing lo, enp0s3 with 192.168.10.30/24, and enp0s8 with 10.0.3.15/24](../images/ubu01-ip-addr.png)

**Part 2: Check the routing table.** I ran:

```
ip route
```

The `default via 10.0.3.2 dev enp0s8` line is where traffic goes when no other route matches, so internet traffic leaves through the NAT adapter. The `192.168.10.0/24 dev enp0s3` line sends lab traffic out the labnet adapter. The `10.0.3.0/24` line is the NAT network itself. Labnet traffic and internet traffic leave through different interfaces, so a problem on one path doesn't automatically affect the other.

![ip route showing the default route through enp0s8 and the labnet route through enp0s3](../images/ubu01-ip-route.png)

**Part 3: Check DNS.** I ran:

```
resolvectl status | head -20
getent hosts archive.ubuntu.com
```

`resolvectl` shows which DNS servers each interface uses. `enp0s3` has no DNS and no default route, which is correct for labnet. `enp0s8` is the default route and uses DNS server `192.168.1.254`, with the search domain `attlocal.net`. `getent hosts` asked the system to resolve `archive.ubuntu.com`, and it returned Cloudflare IPv6 addresses for the Ubuntu archive.

![resolvectl status showing enp0s8 as the default route with its DNS server, and getent resolving archive.ubuntu.com](../images/ubu01-dns-status.png)

**Part 4: Check listening ports.** I ran:

```
sudo ss -tulpn
```

The list shows programs waiting for connections, and the `sudo` lets `ss` show the program name for each one. `systemd-resolve` handles DNS on `127.0.0.53` and `127.0.0.54` port 53. `chronyd` listens on port 323 on `127.0.0.1` and `[::1]`, and it's the time service. `avahi-daemon` listens on port 5353 on all addresses for local name discovery (mDNS). `cupsd` handles printing on port 631 on `127.0.0.1` and `[::1]`. There's no SSH listener, so nothing from outside can log in to this VM over SSH.

![sudo ss -tulpn listing the listening UDP and TCP ports on UBU01, with the program names](../images/ubu01-listening-ports.png)

**Part 5: Check the path to DC01.** I ran:

```
ping -c 2 192.168.10.10
ip neigh show 192.168.10.10
```

Both pings replied, with about 0.5 ms round-trip time and 0% loss. `ip neigh` shows the neighbor table, which maps each IP address to a MAC address on the local network. The line `192.168.10.10 dev enp0s3 lladdr 08:00:27:b9:7e:58 REACHABLE` means UBU01 learned DC01's MAC address through ARP on labnet, and the entry is current.

![ping to 192.168.10.10 with 0% loss, and ip neigh showing DC01 as REACHABLE on enp0s3](../images/ubu01-dc01-neighbor.png)

**Part 6: Trace the path to the internet.** I ran:

```
tracepath archive.ubuntu.com | head -8
```

The first line, `[LOCALHOST] pmtu 1500`, is UBU01 itself, with a path MTU of 1500 bytes. The first hop was `_gateway`, which is the name the system gives to the default gateway from `ip route`, `10.0.3.2`. It replied in about 0.3 to 0.5 ms. Hops 2 through 6 showed `no reply`. This output doesn't show why. The devices past the gateway may not answer `tracepath` probes. Internet access still works, because the earlier ping and `apt update` both succeeded. The useful part is confirming that the first hop is the gateway.

![tracepath showing the first hop as _gateway and no replies after it](../images/ubu01-tracepath.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `Command 'getet' not found` | I typed `getet` instead of `getent` | I typed `getent hosts archive.ubuntu.com` and the lookup worked |
| `ping 192.168.10.10` returned `Destination Host Unreachable` | DC01 was powered off, so nothing answered on the labnet segment | I turned DC01 on, and the ping replied |
| The Process column in `ss -tulpn` was blank | Without `sudo`, `ss` can't read the program names for processes owned by other users | I ran it as `sudo ss -tulpn`, and the program names showed |
| `tracepath` showed `no reply` after hop 1 | The output doesn't say why the devices past the gateway didn't reply | This is expected for this check. The first hop confirmed the gateway, and the internet worked through the earlier ping and `apt update` |

## What I learned

- `ip -br addr` shows each interface's address and state in one line. If an interface is `DOWN` or has no address, that's the first problem to fix.
- `ip route` shows where traffic goes. The default route handles everything without a more specific match, so a wrong default route explains "I can reach the lab but not the internet" or the reverse.
- `resolvectl status` shows which DNS server each interface uses. If a name won't resolve but an IP address works, DNS is the problem, not the network.
- `sudo ss -tulpn` shows what a machine listens on and which program owns each port. That tells me what's exposed and which services should be running.
- `ip neigh` shows whether the machine has learned the MAC address of a neighbor on its local network. A `REACHABLE` entry means the local link works.
- `tracepath` shows the first hop, which tells me whether traffic leaves through the right gateway, even when routers beyond it don't reply.