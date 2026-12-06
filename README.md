# CS 457 Final Project: Two-Player Connect 4 Over a Network

- **Student:** Mitchel Mata
- **Server name:** server.mata.edu
- **Video walkthrough:** https://youtu.be/LjE_j2yyPo4

A two-player Connect 4 game written in Python with sockets. One server keeps the game, and two clients connect to it over TCP. The game runs on a small network built in Cisco CML: one router, three subnets, DHCP, and DNS. If a player's connection drops, the server pauses the game and lets that player rejoin with the same nickname.

## What it does

- Two players take turns dropping tokens into a 7-column board. The first to connect four wins.
- The server is the only copy of the game. It checks every move (right turn, valid column, column not full) and sends the new board to both players.
- The server is a single thread that uses the `selectors` module, so it handles both clients without threads or locks.
- Messages use my own protocol (C4P) over TCP. Each message is a 4-byte length followed by a JSON body, so every message is read whole even if it arrives in pieces.
- **Reconnection:** if a client drops without quitting (for example Ctrl+C), the server pauses the game and keeps the board, scores, and turn in memory. The player can rejoin with the same nickname before the grace period ends (60 seconds by default). Both players then get the saved game back. If the player quits on purpose, it counts as a forfeit.

## Requirements

- Python 3 (standard library only, no packages to install)

## How to run

Run these from the project folder. Use the same port on the server and both clients.

**Server**

```
python3 src/server.py -p 8081
```

| Option | Meaning |
| --- | --- |
| `-p`, `--port` | TCP port to listen on (1024-65535). Required. |
| `-g`, `--grace` | Seconds a dropped player has to rejoin. Default is 60. |

**Clients** (one on each client node)

```
python3 src/client.py -i server.mata.edu -p 8081 -n Alice
python3 src/client.py -i server.mata.edu -p 8081 -n Bob
```

| Option | Meaning |
| --- | --- |
| `-i`, `--host` | Server hostname. Resolved with DNS, so on the CML network this is `server.mata.edu`. Required. |
| `-p`, `--port` | Server port. Required. |
| `-n`, `--name` | Your nickname. The client asks for one if you leave this out. |

**Playing:** when the second player joins, the game starts and the first player goes first. On your turn, type a column number from 0 to 6.

**Rejoining:** if a client drops, start it again with the same nickname and port before the grace period ends:

```
python3 src/client.py -i server.mata.edu -p 8081 -n Alice
```

To test on one computer without CML, use `127.0.0.1` in place of `server.mata.edu`.

## CML network

One IOSv router (MM-R1) connects three subnets. Client 1 is on 192.168.10.0/24, Client 2 is on 192.168.11.0/24, and the server is on 192.168.20.0/24 at 192.168.20.100. R1 is the default gateway for all three, the DHCP server for both client subnets, and the DNS server. It has a host entry that maps `server.mata.edu` to 192.168.20.100. The CML topology is in `docs/sprint_4_topology.yaml`.

## Repository layout

| Path | What it is |
| --- | --- |
| `src/server.py` | Server: connections, game phases, move checking, pause and rejoin |
| `src/client.py` | Client: console game, nickname, rejoin handling |
| `src/game_engine.py` | Connect 4 rules and board display |
| `src/network_transport.py` | Message framing (length prefix and JSON) and send/receive helpers |
| `docs/sow.md` | Statement of work |
| `docs/protocol_blueprint.md` | C4P protocol design |
| `docs/fsm_specification.md` | Server state machine |
| `docs/concurrency_design.md` | Single-threaded server design |
| `docs/sprint_4_topology.yaml` | CML lab file |
| `docs/sprint_4_dns_lookup.pcap` | Sprint 4 DNS capture |
| `docs/Sprint 4 Network Verification Report.pdf` | Sprint 4 report |
| `docs/sprint_5_report.pdf` | Sprint 5 report: degraded-network analysis, reconnection, architecture, and retrospective |
| `docs/sprint_5_degraded_network.pcap` | Wireshark capture of a game with 100 ms delay, 20 ms jitter, and 6% loss |
| `docs/ai_prompts.md` | AI use log |
| `docs/execution_log.txt` | Sample game log |

## Sprint 5 notes

The degraded-network capture was made on port 8081, with the delay, jitter, and loss set on the router-to-server link in CML. The report explains the retransmissions, duplicate ACKs, and round-trip delays seen in it, and shows a dropped player rejoining a paused game.
