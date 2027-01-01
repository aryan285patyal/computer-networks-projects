# TCP, Adaptive Video and a Home Gateway

**How connections share a slow link, how a video player copes when the link collapses, and what the router in your house is doing.**

[All projects](../)

## Video that bends instead of breaking

![Video bitrate and buffer while the link is cut to a tenth of its speed](figures/video-adaptation.png)

Streaming services store each video at many quality levels, and the player picks a level every few seconds. I streamed a video between CloudLab machines, then cut the link from 1,000 to 100 Kbps for one minute.

The player lived off its buffer, stepped down to the lowest level (45 Kbps), and climbed back once the link returned. The buffer touched zero, but playback never stopped.

I also replayed speeds recorded by people travelling in New York by ferry, bus, car and subway, at two strengths. None of the eight runs froze. At the lower strength, the quality was about 2.5 to 4 times lower.

## Three connections, one slow link

Three TCP connections shared a 1 Mbps bottleneck on lab PCs, and I logged how much each one allowed itself to send.

- Each sped up until the queue overflowed, backed off, then tried again. This is the sawtooth that TCP Reno is known for.
- In one connection, a loss at 24.9 s halved the sending window from 44 to 22 segments, just as the theory says.

## Building a home gateway

I configured a Linux machine to do the three jobs of a home router, then captured each one.

| Job | In plain words | What I captured |
|---|---|---|
| **DHCP** | Gives a new device its address | All four messages of the exchange, and the address the client ended up with |
| **DNS** | Turns names into addresses | A lookup answered through the gateway, then traced from the root servers down |
| **NAT** | Lets a whole house share one outside address | The same connection on both sides of the gateway, matched by sequence number, with only the address changed |

**The bug worth remembering:** my first NAT capture was empty. The client had a second route to the website and was going around the gateway. Checking the routing table found it, and one host route fixed it.

## Skills I learned

TCP congestion control · traffic shaping with `tc` · adaptive streaming (DASH) · logging and plotting measurements in Python · DHCP, DNS and NAT with `dnsmasq` and `iptables` · debugging with routing tables and packet captures
