# CS 457 Network Tic-Tac-Toe

Forrest Fisher

Two players connect to one Python server over TCP. The first player is X and goes first. The server checks the moves, sends the updated board to both clients, and records wins, losses, and draws across games. If a player loses their connection, the server holds the board, score, and turn for up to 60 seconds.

## Run locally

Use Python 3.10 or newer and Git. The game uses only the Python standard library. The interactive client can show network updates while waiting for input on macOS and Linux. Use two different player names.

```bash
git clone https://github.com/forrest06/cs457-network-tic-tac-toe.git
cd cs457-network-tic-tac-toe
python3 server.py -p 45700
```

In two separate terminals in the same folder, run one command per player.

```bash
python3 client.py -i localhost -p 45700 -n Forrest
python3 client.py -i localhost -p 45700 -n Guest
```

| Program | Flag | Meaning |
|---|---|---|
| Both | `-h`, `--help` | Show usage and exit. |
| Server | `-p`, `--port` | Required TCP port from 1024 to 65535. The server binds to `0.0.0.0`. |
| Client | `-i`, `--host` | Required IPv4 address or DNS hostname. |
| Client | `-p`, `--port` | Required server TCP port from 1024 to 65535. |
| Client | `-n`, `--name` | Optional player alias of 1–20 printable characters. The client prompts for a name when omitted. |

On your turn, enter an empty cell from 1 to 9. Three in a row wins. A full board with no winner is a draw. To test reconnecting, interrupt a client mid-game with Ctrl+C and run the same client command within 60 seconds. The other client sees the pause, then both get the saved state. Typing `q` is an intentional quit and awards a forfeit to the connected opponent.

## Run in CML

Import [the topology YAML](sprint_4_topology.yaml) and start the lab. It contains FF-R1, two DHCP clients, a static server at `192.168.20.100`, and an external NAT connector for package and Git access. On each Alpine node, install Python and Git if needed with `sudo apk add python3 git`. Clone the repo on each node, or use `git pull --ff-only` on an existing checkout. Start the server on FF-Server with the command above. Run one client on each of FF-Client1 and FF-Client2, replacing `localhost` with `server.fisher.edu`.

For the Sprint 5 test I enabled 220 ms RTT, 20 ms jitter, and 10% loss on FF-R1 Gi0/3 to FF-Server eth0. I started the CML packet capture on that link with `tcp port 45700` and played through a disconnect and reconnect.

## Project files

| Path | Contents |
|---|---|
| [client.py](client.py), [server.py](server.py), [src/](src/) | Client, selector server, game rules, and NDJSON framing. |
| [tests/](tests/) | CLI, game rules, framing, two-client gameplay, and reconnect tests. |
| [sprint_0_sow.md](sprint_0_sow.md) | Sprint 0 proposal and game scope. |
| [sprint_1_protocol.md](sprint_1_protocol.md), [sprint_1_fsm.md](sprint_1_fsm.md) | Final wire schemas and game state diagram. |
| [sprint_2_concurrency.md](sprint_2_concurrency.md) | Server event loop, state ownership, and message sequence. |
| [Sprint 3 gameplay log](docs/sprint3_execution_log.txt) | Intermediate two-client gameplay. |
| [sprint_4_topology.yaml](sprint_4_topology.yaml), [Sprint 4 report](sprint_4_network_report.pdf), [DNS capture](sprint_4_dns_lookup.pcap) | CML topology and verification evidence. |
| [sprint_5_report.md](sprint_5_report.md), [sprint_5_degraded_network.pcap](sprint_5_degraded_network.pcap) | Final report, console evidence, and raw impaired-link trace. |

Run the tests from the repo root.

```bash
python3 -m unittest discover -s tests -v
```
