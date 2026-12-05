## CML Link Conditions
 ![CML Link Conditions](../Sprint%205/images/LinkConditions.png)

## Wireshark Link Degradation
 ![TCP Retransmision](../Sprint%205/images/Retransmits.png)
 ![Duplicate ACKs](../Sprint%205/images/DuplicateACK.png)

## Reconnection Console Logs
 ![C1 Disconnect Detected](../Sprint%205/images/C1Disconnectdetected.png)
 ![Server Disconnect Detected](../Sprint%205/images/Serverdisconnectdetected.png)
 ![Reconnection Succesful](../Sprint%205/images/ReconnectionSuccessful.png)

## Architectural Model Selection
### Technical Rationale:
I chose to go with a Multi-Threading approach, almost entirely for the fact that thread locking makes perfect sense for a turn based game such as battleship. By locking out the player that is not currently taking their turn, we can ensure that the game state is not corrupted by multiple players trying to make moves at the same time. This also allows for a more straightforward implementation of the reconnect architecture, as we can simply lock the game state while a player is reconnecting and then resume the game once they are back online.

### Trade-Off Evalutation:
While the Multi-Threading approach is more straightforward to implement, it does come with some trade-offs. The main trade-off is that it can be less efficient than a Non-blocking I/O multiplexing approach, as threads can consume more resources and can lead to context switching overhead. However, for a turn-based game like Battleship, the performance impact is negligible, and the benefits of thread safety and simplicity outweigh the potential downsides.

OS thread scheduling introduces some Python overhead, however, the overhead is minimal and does not significantly impact the performance of the game. The use of thread locks ensures that the game state is protected from concurrent access, which is crucial for maintaining the integrity of the game.

All socket transmissions are executed outside of the thread lock, while building the message payloads under the lock. This prevents connection degradation from blocking other threads from accessing the shared game state. This was shown quite well during the link degradation testing, Client 2 had its link degraded, while Client 1 did not. Both clients received their data perfectly, with only a slight delay for Client 2.

As battleship is a two player game, scalability is not a major concern, and the Multi-Threading approach is more than sufficient for our needs.

## Library Choices & Rationale
| Library | Used In | Why Selected & How It Supports Protocol / App Requirements |
| --- | --- | --- |
| `socket` | `server.py`, `client.py` | Core TCP (`AF_INET`, `SOCK_STREAM`) transport, `0.0.0.0` binding, `SO_REUSEADDR`, `TCP_NODELAY`, `settimeout(0.5)` for clean Ctrl+C shutdown, and `socket.gethostbyname()` for DNS resolution with explicit `gaierror`/`herror` handling. |
| `threading` | `server.py`, `client.py` | Implements the multi-threaded concurrency model (`Thread`), shared-state mutex (`Lock`), client turn/placement signaling (`Event`), and the 60s reconnection grace-period countdown (`Timer`). |
| `json` | `server.py`, `client.py` | Serializes and deserializes application-layer protocol payloads (`CONNECT`, `LOBBY_WAIT`, `GAME_START`, `PLACE_SHIPS`, `MOVE`, `STATE_UPDATE`, `STATE_RESUME`, `RECONNECT_PROMPT`, `ERROR`, `GAME_OVER`, `DISCONNECT`) over `\n`-delimited TCP framing. |
| `argparse` | `server.py`, `client.py` | Enforces required CLI flags (`-h`, `-i` hostname, `-p` port, optional `-u` player alias, and `--reconnect-timeout`) with automatic usage/validation output. |
| `sys` | `server.py`, `client.py` | Clean process termination (`sys.exit`), platform detection (`sys.platform` for Windows ANSI setup), and `stdout`/`stderr` flushing before exit. |
| `os` | `client.py` | Enables Windows terminal ANSI escape-code processing (`os.system("")`) for colorized boards and performs immediate process exit (`os._exit(0)`) on `GAME_OVER` even if the main thread is blocked in `input()`. |
| `signal` | `server.py`, `client.py` | Captures `SIGINT`, `SIGBREAK` (Windows), and `SIGTERM` to trigger graceful socket teardown and clean exit. |
| `enum` | `server.py`, `client.py` | Enforces explicit `ServerState` and `ClientState` finite state machine (`str, Enum`) constants matching `fsm_specification.md`. |
| `re` | `server.py`, `client.py` | Validates and parses coordinate strings (`A1`–`J10`), ship placement inputs (`A1 H`, `B3 V`), and board cell ANSI colorization. |
| `random` | `server.py`, `client.py` | Performs the initial-turn coin flip on the server and generates valid non-overlapping random fleet placements on the client. |
| `time` | `server.py`, `client.py` | Generates Unix `timestamp` fields required by every protocol message and tracks disconnection timestamps. |
| `typing` | `server.py`, `client.py` | Provides static type annotations (`Dict`, `List`, `Optional`, `Set`, `Tuple`) for maintainability and code clarity. |

## Project Retrospective
### What Went Right
Overall, the project as a whole went incredibly smoothly. By preplanning all of the architecture, message protocol, and finite state machine, asking the AI to code the project was a very smooth process. Making use of the AI to generate the code was a huge timer saver, and was a great introduction to using AI agents for coding and to speed up the process.

### What Went Wrong
I had very little go wrong, the big thing I ran into was during Sprint 4 I had a lot of issues with the server and router not retaining their settings. The game server client still had to be reinitialized every time I wanted it to connect to the router while recording the walk through. One thing that I would have preferred to have more refined but is not a capability of the CML labs is to have a unique UI and not just a console based game. Battleship specifically would benefit from a more visual UI rather than constant scrolling text.