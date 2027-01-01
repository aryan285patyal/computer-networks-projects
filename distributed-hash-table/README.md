# Distributed Hash Table over UDP

**Several computers share one large table, with no central database, and keep it intact as computers leave and join.**

[All projects](../)

![Setting up the table, running queries and removing a peer in the terminal](figures/dht-terminal.gif)

*Output from a run on one machine, with the packet trace lines hidden. The `(first prime > 97068)` line is the program showing how it sized the table.*

## The idea in plain words

A hash table finds things fast by calculating where they are instead of searching. A *distributed* hash table spreads that table over many computers, so each one holds only a share. The same idea sits underneath systems like BitTorrent's peer lookup.

The data here is real: storm events recorded by the US National Weather Service. The 1996 file has 48,534 of them.

## Results

| Measure | Result |
|---|---|
| Records stored | 48,534 over 5 peers |
| Balance between peers | 9,691 to 9,714 records each |
| Records lost when a peer leaves or joins | 0 |
| Machines in the demo | 4 (one Windows PC, one Ubuntu laptop, two Ubuntu virtual machines) |
| Automated tests | 62, plus a test that drives all four machines over SSH |

## How it is built

![A manager and six peers spread over four machines](figures/dht-architecture.png)

- **The manager** is a directory. It knows which peers exist and which are in the ring, but never holds the data.
- **The peers** form a ring and hold the records. Each can also ask questions or lead a rebuild.

## How it works

### 1. Storing the records

![Records travelling around the ring to the peer that owns them](figures/dht-build.gif)

Two small calculations turn a record's ID into a position and an owner. The leader passes each record to its neighbour, and it moves round the ring until it reaches its owner.

### 2. Finding a record

![A query hopping between random peers until it finds the record](figures/dht-query.gif)

The project calls for a "hot potato" search. A peer that does not have the record throws the question to a random peer that has not been asked yet. The list of visited peers travels inside the message, so a search takes at most one visit per peer.

### 3. Surviving change

![A peer leaves and the remaining four rebuild the table](figures/dht-leave.gif)

When a peer leaves, the ring empties its tables, renumbers itself and refills from a new leader. The assignment left the join procedure open, so this design reuses the same teardown, renumber and rebuild steps and adds the newcomer as the last node.

## Problems I had to solve

| Problem | What I did |
|---|---|
| **A peer must wait for a message that only it can receive.** Waiting inside the listener would deadlock. | The listener thread only listens. Long jobs run in worker threads and receive messages through a queue. |
| **Messages in the middle of a rebuild** could corrupt the state. | The manager has a gate. During a multi-step command it accepts only the one message that finishes it. |
| **UDP does not guarantee delivery**, and fast senders can overrun slow receivers. | Larger receive buffers, paced sending, and timeouts on every wait. |
| **Windows reports an error on a UDP socket** when a peer it wrote to is gone, which could stop the program. | Turned that behaviour off for the sockets, and made the listener survive socket errors. |
| **48,534 records flood the log.** | The trace samples large transfers and keeps every control message. |

## Limits and next steps

- **Every change rebuilds the whole table.** That took about 40 seconds for 1996 on one machine. Consistent hashing, as in Chord, would move only a share of the records.
- **Lost record messages are not resent.** It worked on my home network, but a wider one would need acknowledgements and retries.
- **One copy of each record.** A crash, unlike a clean leave, would break the ring and lose that peer's share.

## Skills I learned

UDP socket programming · protocol design with JSON messages · hashing and data placement · ring topology and membership changes · threads, queues and timeouts · state machines · pytest (unit, end-to-end, multi-machine) · SSH and virtual machines · Git branches and pull requests

## Source code

About 1,200 lines of Python plus tests, in a private repository because the course requires it. I am happy to walk through it in an interview.

Data: [NOAA Storm Events Database](https://www.ncdc.noaa.gov/stormevents/).
