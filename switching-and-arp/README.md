# Switching and ARP

**How a switch works out where every computer is, and how much that is worth.**

[All projects](../)

## A switch teaches itself

![A bridge floods the first frame, learns from the reply, then forwards directly](figures/switch-learning.gif)

A switch starts out knowing nothing. It reads the sender's address on every message it sees and remembers which port it came from. Until it knows a destination, it sends the message everywhere.

I watched this happen on a four-port Linux bridge on CloudLab, capturing traffic on all four hosts at once. The first message reached everybody. From the second one on, only the two hosts in the conversation saw anything.

## What learning is worth

![Throughput with learning on, learning off, and three flows to one host](figures/switch-throughput.png)

- **Learning on:** two conversations ran side by side at nearly full speed each.
- **Learning off:** every message went everywhere, so total throughput was cut in half.
- **Three senders, one receiver:** learning did not help, because all three had to share the receiver's own link. Knowing which limit you are hitting decides whether a better switch would help.

## ARP: finding a neighbour's hardware address

Computers know each other by IP address, but a local network delivers by hardware (MAC) address. ARP is the question "who has this IP?" On three lab PCs joined by a physical switch I captured:

- a normal lookup followed by a ping
- the same ping with the answer already remembered, so no lookup was sent
- a quiet check that a remembered address still works, sent to one machine and not to everyone
- a search for an address that does not exist, asked three times and never answered

## Skills I learned

Ethernet and MAC learning · ARP and its cache · capturing on several machines at once · ordering events by cause when the machines' clocks disagree · `tcpdump` and Wireshark · throughput tests with `iperf3` · finding a bottleneck
