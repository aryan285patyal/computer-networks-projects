![Computer Networks: a distributed hash table, and networks measured on real hardware](assets/banner.png)

# Computer Networks Projects

One distributed system I built from raw UDP sockets, and four hands-on network studies run on lab hardware and the [CloudLab](https://www.cloudlab.us/) research testbed. By **Aryan Patyal**.

| Project | In one line | Key result |
|---|---|---|
| [**Distributed hash table**](distributed-hash-table/) | Peers on a network share one big table with no central database | 48,534 records over 5 peers, all kept when a peer leaves or joins |
| [**Spanning tree and SDN**](spanning-tree-and-sdn/) | How a network survives losing a switch, and how software can redirect traffic | Recovered by itself in **52.2 s** |
| [**Switching and ARP**](switching-and-arp/) | How a switch learns where everyone is | Learning nearly doubled throughput: **970 to 1,912 Kbps** |
| [**TCP, video and home gateway**](tcp-video-and-home-gateway/) | What happens to a stream when the link gets 10 times slower | Quality dropped, playback **never froze** |
| [**Subnetting and routing**](subnetting-and-routing/) | Splitting one address block across three networks | 3 LANs, 3 routers, all reachable |

---

## Featured: a distributed hash table over UDP

Imagine a phone book too big for one computer. Tear it into pieces, give each friend a piece, and agree on a rule that says who holds which page. That is a distributed hash table. This one stores a year of US storm records across several computers, and keeps working as computers come and go.

[![A peer leaves the ring, the others renumber themselves and refill their tables](distributed-hash-table/figures/dht-leave.gif)](distributed-hash-table/)

Written in Python with the standard library only, covered by 62 automated tests, and demonstrated on four machines running Windows and Linux.

**[See how it works](distributed-hash-table/)**

## When the main switch dies

[![A broadcast storm, a spanning tree that stops it, and recovery after the root bridge fails](spanning-tree-and-sdn/figures/stp-failover.gif)](spanning-tree-and-sdn/)

Four bridges wired in a loop. Without protection, one message multiplies until the network chokes. With the spanning tree protocol the loop is cut, and when I took the root bridge down the others found a new path.

**[See the experiment](spanning-tree-and-sdn/)**

---

## Skills I learned

| Skill | Where I used it |
|---|---|
| **Socket programming** in Python, UDP, designing a message protocol | [Distributed hash table](distributed-hash-table/) |
| **Distributed systems**: hashing, ring topology, membership changes, coordinating state | [Distributed hash table](distributed-hash-table/) |
| **Concurrency**: listener and worker threads, queues, timeouts | [Distributed hash table](distributed-hash-table/) |
| **Testing**: pytest unit, end-to-end and multi-machine tests over SSH | [Distributed hash table](distributed-hash-table/) |
| **Packet analysis** with Wireshark and tcpdump | All four network studies |
| **Linux networking**: `ip`, `brctl`, `tc`, `iptables`, `dnsmasq`, `iperf3`, `ss` | All four network studies |
| **Software defined networking**: Open vSwitch, OpenFlow, POX | [Spanning tree and SDN](spanning-tree-and-sdn/) |
| **TCP behaviour**: congestion control, queues, throughput | [TCP, video and home gateway](tcp-video-and-home-gateway/) |
| **IP design**: subnetting, static routes, DHCP, DNS, NAT | [Subnetting](subnetting-and-routing/), [home gateway](tcp-video-and-home-gateway/) |

## About this repository

Built for CSE 434 (Computer Networks) at Arizona State University, Fall 2026. The course requires project source code to stay private, so this repository shows the design, demos and results. I am happy to walk through the code in an interview.

The animations are drawings of real runs: names, paths, counts and timings come from program output and packet captures.

[GitHub profile](https://github.com/aryan285patyal)
