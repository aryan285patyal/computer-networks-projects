# Subnetting and Routing

**Splitting one block of addresses across three networks, then making them talk to each other.**

[All projects](../)

![One /25 block split into three subnets behind three routers](figures/subnet-design.png)

## The problem

Given 128 addresses, serve three separate networks with room for 45, 27 and 11 computers. Blocks only come in powers of two, so the sizes have to be chosen to fit without overlapping.

## What I did

1. **Designed** the three subnets, largest first: a /26, a /27 and a /28.
2. **Built** it on CloudLab with three routers and six hosts.
3. **Tested before routing.** Computers on the same network could reach each other. Computers on different networks could not, as expected.
4. **Added the routes** and ran the same tests again. Every network could reach the others.

## How I knew it was right

- **The hop counter.** Each router lowers a packet's time-to-live by one. Replies arrived with 62 instead of 64, so they had crossed exactly two routers.
- **The path.** A traceroute showed router-a, then router-c, then the destination. Router-b was absent, which matches the design.

## On physical hardware

In the lab I also set mismatched subnet masks on four PCs joined by a switch and explained each failure. One PC could reach two others, yet a ping between those two failed, because each computer had its own idea of who was local.

## Skills I learned

Subnet design · static routes and route summaries · `ifconfig`, `route`, `ping`, `traceroute` · predicting a result before testing it · telling an addressing fault from a routing fault
