# CS 457 Project Statement of Work (SOW) & Protocol Specification Template

**Student Name:** Mitchel Mata  
**Date:** 9/20/2026 
**Course:** CS 457 - Computer Networks  
**Target Server Domain:** `server.mata.edu`

---

## 1. Game Selection & Scope (Sprint 0)

> Planning is going to be an iterative process through the sprints so you don't have to have all the details now. Focus on big overview concepts. You will be updating the SOW as we plan.
> You have a lot of freedom to choose a game. There are a couple caveats.  

> - It must run in the console. The lab nodes won't be able to handle extensive graphics.
> - It has to be self-contained. You can use a internet-connector to download you code, but because the architecture must run 5 nodes you won't be able to run 
> - You are encouraged to use python, but I'm not going to make it a strict requirement. The instructor and TA's ability to help with C or Rust, etc will be diminished in other languages.

### 1.1 Game Overview
- **Chosen Game:** Connect 4
- **Player Capacity:** 2 Players (Simulated via 2 CML Client nodes)
- **Game Summary:** Connect 4 is a classic turn-based connection game played on a standard vertical 6x7 board. Two networked clients connect to a central server and take turns dropping tokens into columns. The tokens drop to the lowest unoccupied slot in the selected column. The game will run strictly in the console using ASCII rendering so it stays lightweight and doesn't run into rendering issues on CML nodes.

### 1.2 Core Game Rules & Win/Draw Conditions
- **Turn Mechanics:** The server is authoritative and tracks whose turn it is. The first client to connect gets assigned Player 1 (`X`) and takes the first turn. The second client to connect gets Player 2 (`O`). The server only accepts inputs from the active player's socket connection—any input sent out of turn is ignored or returned with a turn error. On their turn, a player picks a column index (0–6). If the column has space, the move is placed and turn control flips to the other player.
- **Victory Condition:** A player wins as soon as they get 4 matching tokens in an unbroken line:
  - **Horizontal:** 4 in the same row.
  - **Vertical:** 4 in the same column.
  - **Diagonal:** 4 along either an ascending or descending slope.
- **Victory Condition:** A player wins as soon as they get 4 matching tokens in an unbroken line:
- **Draw/Tie Condition:** A draw happens if all 42 slots on the 6x7 board fill up without either player getting 4 in a row. The server checks if the top row across all columns is completely occupied; if so and there's no winner, it broadcasts a `GAME_OVER` draw state and shuts down the match cleanly.
---

## 2. Application-Layer Messaging Protocol Blueprint (Sprint 1 Deliverable)

### 2.1 Message Transport & Serialization Format
- **Transport Protocol:** TCP
- **Serialization Format:** JSON
- **Framing Mechanism:** Each message is a 4-byte big-endian length prefix followed by a UTF-8 JSON body (maximum 64 KiB). TCP is a byte stream, so the length tells the receiver exactly where one message ends and the next begins, even when a message arrives in pieces or two arrive together.

### 2.2 Message Schema Definitions

#### Message Types:
1. `CONNECT` (Client -> Server): Request to join the game session.
2. `LOBBY_WAIT` (Server -> Client): Informs Client 1 they are waiting for Client 2.
3. `GAME_START` (Server -> Clients): Notifies both clients that the match is starting and assigns roles (`Player 1` vs `Player 2`).
4. `MOVE` (Client -> Server): Active client sends their chosen column (0–6).
5. `STATE_UPDATE` (Server -> Clients): Server broadcasts the updated 6x7 board state and indicates whose turn is next.
6. `GAME_OVER` (Server -> Clients): Broadcasts the game result (winner or draw) and final board state.
7. `ERROR` (Server -> Client): Sent to a client when a request is refused. The error codes are `ERR_INVALID_COLUMN`, `ERR_COLUMN_FULL`, `ERR_OUT_OF_TURN`, `ERR_GAME_PAUSED` (a move was sent while the game is paused), `ERR_LOBBY_FULL`, `ERR_ALIAS_TAKEN`, `ERR_NOT_IN_LOBBY`, and `ERR_MALFORMED_JSON`.
8. `DISCONNECT` (Client -> Server): The player is quitting on purpose. The server counts this as a forfeit.
9. `OPPONENT_STATUS` (Server -> Client): Added in Sprint 5. Tells a player that the opponent disconnected, and how many seconds they have to rejoin (`grace_seconds`), or that the opponent is back.
10. `STATE_RESUME` (Server -> Clients): Added in Sprint 5. Sent to both players after a dropped player rejoins. It carries the saved game: the board, whose turn it is, the move count, the scores, and each player's role.

#### Example JSON Protocol Schema:
```json
{
  "msg_type": "MOVE",
  "player_id": "Alice",
  "payload": {
    "col": 3
  },
  "timestamp": 1727000000
}
```

---

### 2.3 Game State Machine (FSM) Design (Sprint 1 Deliverable)
- **State Transitions:** Detail state flow: `INIT` -> `WAITING_FOR_PLAYERS` -> `PLAYER_TURN` -> `EVALUATE_MOVE` -> `CHECK_WIN_DRAW` -> `GAME_OVER` -> `CLEANUP`.
- **Added in Sprint 5 (`PAUSED`):** If a player's connection drops without a `DISCONNECT` message, the server moves from `PLAYER_TURN` to `PAUSED`, keeps the board, scores, and turn in memory, and tells the other player with `OPPONENT_STATUS`. While paused, moves are refused with `ERR_GAME_PAUSED`. If the player rejoins with the same nickname within the grace period (60 seconds by default, set with `-g`), the server sends `STATE_RESUME` to both players and returns to `PLAYER_TURN`. If the grace period runs out and the other player is still connected, that player wins by forfeit. If both players are gone, the match is abandoned and the scores do not change. A `DISCONNECT` message is an immediate forfeit and skips `PAUSED`.

---

## 3. Game Behavior & Server Concurrency Architecture (Sprint 2 Deliverable)

### 3.1 Server Concurrency Strategy
- **Architecture Choice:** Non-blocking I/O multiplexing (`selectors.DefaultSelector`). The server runs a single-threaded event loop monitoring the listening socket and client sockets configured with `sock.setblocking(False)`. Ready descriptors are dispatched sequentially via `selector.select(timeout=1.0)`. Non-blocking reads accumulate bytes into an per-connection `rx_buf` where frames are extracted only after the full 4-byte header and exact payload length arrive, preventing head-of-line blocking and busy loops without using multithreading.
- **Synchronization Logic:** Shared game state (board grid, active turn, move count, connected client list, and scores) is serialized by execution order rather than thread locks (`threading.Lock`). Because the server is single-threaded and handlers run indivisibly to completion, race conditions and deadlocks are impossible by design. Client identity is strictly bound to the internal socket connection handle (`conn.slot`) rather than any client-provided payload alias, preventing state tampering or spoofing.

### 3.2 State & Score Synchronization Across Clients
- **Turn Enforcement:** Inbound `MOVE` frames are evaluated against a strict validation sequence: ensuring the match phase is `PLAYER_TURN`, the sender's alias matches `engine.current_turn`, the column index is within bounds ($0 \le \text{col} \le 6$), and the target column is not full (`board[0][col] == " "`). Any failure emits a unicast `ERROR` packet exclusively to the offending client while leaving the board, move count, and turn pointer completely unchanged. Out-of-turn submissions do not forfeit the player's turn.
- **Score & Board Synchronization:** Upon a valid move, the server applies gravity, executes win/draw vector scans, and toggles the active turn in one uninterrupted step. A unified `STATE_UPDATE` payload containing the latest move coordinates, current turn, and the updated $6 \times 7$ board matrix is serialized once and enqueued back-to-back to both clients' transmit buffers (`tx_buf`), ensuring identical board views and ordered state history over TCP. In-memory session scores (`wins`, `losses`, `draws`) are tracked across consecutive rounds and broadcast to both players inside `GAME_START` and `GAME_OVER` payloads[cite: 4].

---

## 4. Coding & AI Implementation Plan (Sprint 3)

- **Permitted AI Tools:** Claude (Anthropic).
- **AI Prompting & Constraint Strategy:** I gave Claude the protocol blueprint, the state machine, and the concurrency design from Sprints 1 and 2 as the specification, and asked it to build code that follows them: the length-prefixed JSON messages, the message types, and the single-threaded `selectors` server. I then ran and tested the code myself, on my own computer and on the CML nodes, and checked the behavior against the design. My prompts are logged in `docs/ai_prompts.md`.
- **Implementation Risk Management:** I got the game working and tested on my own computer first, then moved it onto the CML network once the routers, DHCP, and DNS were ready. This kept problems with the game separate from problems with the network.

---

## 5. CML Multi-Subnet Topology & Wireshark Deployment Plan (Sprint 4 & 5 Deliverable)

> For now you can use the topology below. We may update this when we get to defining subnets.

### 5.1 Subnet & Router Design
The final network has one router and three subnets. Nodes are named `MM-R1`, `MM-Client1`, `MM-Client2`, and `MM-Server`.
- **Subnet A (Client 1):** `192.168.10.0/24` (Interface `Gi0/1` on Router R1, gateway `192.168.10.1`)
- **Subnet B (Client 2):** `192.168.11.0/24` (Interface `Gi0/2` on Router R1, gateway `192.168.11.1`)
- **Subnet C (Game Server):** `192.168.20.0/24` (Interface `Gi0/3` on Router R1, gateway `192.168.20.1`, server at `192.168.20.100`)
- **External connector:** `Gi0/0` on R1 gets an address by DHCP from the CML external connector (`192.168.255.x`) with NAT. It is used only to install Python and git on the nodes.
- **Change from the first plan:** the first plan used two routers (R1 and R2) with a `10.0.0.0/30` backbone. I simplified to one router for Sprint 4.

### 5.2 DHCP Pools & DNS Configuration
- **Router R1 DHCP:** One pool for Subnet A and one for Subnet B. The clients get their address, gateway, and DNS server from R1 (Client 1 got `192.168.10.2`, Client 2 got `192.168.11.2`). The DNS server given to the clients is R1's own address on their subnet.
- **Router R1 DNS:** Configured with `ip dns server` and the host entry `ip host server.mata.edu 192.168.20.100`, so the clients reach the game server by name.

### 5.3 Deployment Strategy & Wireshark Trace Capture
- **CML Deployment Strategy:** `server.py` runs on `MM-Server` (`192.168.20.100`), and `client.py` runs on `MM-Client1` and `MM-Client2`. Everything goes through `MM-R1`. The CML lab file is `docs/sprint_4_topology.yaml`.
- **Wireshark Trace Captures:**
  - `docs/sprint_4_dns_lookup.pcap`: the DNS query and response for `server.mata.edu` (UDP port 53).
  - `docs/sprint_5_degraded_network.pcap`: a full game played with a link condition on the R1 to server link (100 ms delay, 20 ms jitter, 6% packet loss), made on port 8081. The Sprint 5 report analyzes the retransmissions, duplicate ACKs, and delays in it.
