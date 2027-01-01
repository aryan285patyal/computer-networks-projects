# Spanning Tree and Software Defined Networking

**What happens when a network has a loop, how it recovers when its main switch dies, and how a program can redirect traffic without touching a cable.**

[All projects](../)

## Part 1: a network that heals itself

![A broadcast storm, a spanning tree that stops it, and recovery after the root bridge fails](figures/stp-failover.gif)

Extra links make a network safer, but they also create loops, and a switch will send a broadcast round a loop forever. The spanning tree protocol lets the switches agree on which link to keep in reserve.

I built a loop of four Linux bridges on CloudLab and measured each stage.

| Stage | What I measured |
|---|---|
| No protection | One ping became 50 copies on a single bridge in about 7 ms |
| Spanning tree on | Exactly 1 copy on every bridge, with one port blocked |
| Root bridge taken down | 52.2 s without traffic, then full recovery over the other path |

The outage is close to what the protocol's default timers predict (20 + 15 + 15 = 50 s). It also shows why many networks now use the faster Rapid Spanning Tree.

**How I measured the outage:** I kept a ping running between two hosts, captured it on the destination's network segment, and compared the last packet before the failure with the first one after it (223.71 s and 275.94 s in the capture).

## Part 2: a network controlled by software

![The same client command reaches host2 first, then host3 after the controller adds a rule](figures/sdn-proxy.gif)

In software defined networking, a central program decides where traffic goes and the switch follows its rules. I ran four controller apps on Open vSwitch with the POX framework.

| Controller app | What I saw |
|---|---|
| Learning switch | First ping took 5.95 ms because it visited the controller, later ones about 0.4 ms |
| Traffic duplicator | A third host received a copy of a conversation it was not part of |
| Port forwarder | Text sent to port 5000 arrived on port 6000 |
| Server proxy | Text sent to one host arrived at another, and the client could not tell |

The apps came from a public tutorial written for Python 2. They needed fixes for Python 3, and the controller had to move onto the switch's own machine because the original setup could not reach it.

## Skills I learned

Spanning tree protocol · failure testing and measuring recovery time · reading protocol messages in Wireshark · Linux bridges · Open vSwitch and OpenFlow · POX controllers · moving Python 2 code to Python 3
