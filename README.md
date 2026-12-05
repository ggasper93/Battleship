# Networked Multiplayer Battleship (CS 457)

A terminal-based, two-player networked Battleship game built in Python using TCP sockets, newline-delimited JSON messaging, multi-threaded server concurrency, and stateful disconnect/reconnection recovery.

**Author:** Garret Gasper  
**Course:** CS 457 — Computer Networks  

---

## Features

- **Custom TCP + JSON Protocol:** Newline-delimited (`\n`) JSON framing with a streaming `MessageFramer` buffer for fragmented or coalesced TCP segments.
- **Multi-Threaded Server (`threading.Thread` + `threading.Lock`):** Dedicated worker thread per client with mutex-protected shared game state and non-blocking socket transmissions outside lock acquisition.
- **Graceful DNS Resolution:** Clients resolve the server hostname via `socket.gethostbyname()` with explicit error handling (`gaierror`, `herror`, `OSError`) and clean exit without raw tracebacks.
- **Interactive or Random Fleet Deployment:** Players can choose `[M]` Manual placement (in order, with bounds and overlap validation) or `[R]` Random placement for all 5 ships:
  - `A`: Aircraft Carrier (5 slots)
  - `B`: Battleship (4 slots)
  - `C`: Cruiser (3 slots)
  - `S`: Submarine (3 slots)
  - `D`: Destroyer (2 slots)
- **Colorized Terminal UI & Scoreboard:**
  - Hits (`X`) in **Red**, Misses (`M`) in **Blue**, and Ships (`A`, `B`, `C`, `S`, `D`) in **Green**.
  - Live `[SCOREBOARD]` (Hits, Misses, Ships Remaining) and `[ MOVE RESULT ]` displayed below the boards.
- **Stateful Disconnect & Reconnection Recovery:**
  - Abrupt mid-game disconnects mark the player `TEMPORARILY_DISCONNECTED`, preserve boards, scores, and active turn for a configurable grace period (default `60` seconds), and notify the opponent (`RECONNECT_PROMPT`).
  - Reconnecting with the same `-u` player alias restores the session and sends `STATE_RESUME` to both clients.
  - Voluntary `DISCONNECT` (`quit` / `exit`) or grace-period expiration triggers `GAME_OVER` by forfeit.

---

## Project Structure

```text
Battleship/
├── client.py                  # Client CLI, DNS resolution, UI, and FSM
├── server.py                  # Multi-threaded game server, state lock, and FSM
└── docs/
    ├── sow_battleship.md      # Statement of Work & topology plan
    ├── protocol_blueprint.md  # Application-layer JSON message schemas
    ├── fsm_specification.md   # Finite State Machine diagram
    ├── concurrency_design.md  # Multi-threading & lock strategy
    └── ai_prompts.md          # AI prompt log
```

---

## Requirements

- Python 3.8+ (uses only the Python standard library: `socket`, `threading`, `json`, `argparse`, `signal`, `enum`, `re`, `random`, `time`, `os`, `sys`, `typing`).

---

## Quick Start

### 1. Start the Server

Binds to `0.0.0.0` on the specified port:

```bash
python3 server.py -p 8080
```

Optional flags:
- `--reconnect-timeout <seconds>`: Grace period to hold game state on abrupt disconnect (default: `60`).
- `-h` / `--help`: Display help instructions.

### 2. Start Clients

Connect two clients using the server's DNS hostname (e.g., `server.gasper.edu` or `127.0.0.1` locally) and distinct player aliases (`-u`):

**Client 1:**
```bash
python3 client.py -i server.gasper.edu -p 8080 -u Garret
```

**Client 2:**
```bash
python3 client.py -i server.gasper.edu -p 8080 -u Gwen
```

Client options:
- `-i` / `--ip` / `--hostname` *(required)*: Server DNS hostname (resolved via `socket.gethostbyname()`).
- `-p` / `--port` *(required)*: Server TCP port (`1`–`65535`).
- `-u` / `--player` / `--player-id` *(optional)*: Player alias/ID (default: `Player`).
- `-h` / `--help`: Display help instructions.

---

## Gameplay & Reconnection Flow

1. **Lobby & Match Start:** Player 1 waits in `LOBBY_WAIT` until Player 2 connects, then both receive `GAME_START`.
2. **Fleet Deployment:** Each player chooses `[M]` Manual (`A1 H`, `B3 V`, etc.) or `[R]` Random placement and transmits `PLACE_SHIPS`. Once both fleets are ready, the server flips a coin for the first turn and broadcasts `STATE_UPDATE`.
3. **Turns & Scoring:** Players alternate firing coordinates (`A1`–`J10`). Invalid or out-of-turn moves return `ERROR` without losing the turn.
4. **Reconnection:** If a player's connection drops abruptly mid-match, the server holds the match in `CONNECTION_INTERRUPTED` for 60 seconds. Re-running `client.py` with the same `-u` alias resumes the match via `STATE_RESUME`.
5. **Game Over:** Sinking all 5 enemy ships (or an opponent forfeit) broadcasts `GAME_OVER`, after which clients exit cleanly.
