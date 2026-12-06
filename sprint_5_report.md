# Sprint 5 Report

Forrest Fisher

## Part A — Impairment and reconnection testing

I used the Sprint 4 CML lab. FF-Client1 (192.168.10.2) and FF-Client2 (192.168.11.2) got their addresses, gateways, and DNS settings from FF-R1. FF-Server kept its static address of 192.168.20.100 and used 192.168.20.1 as its gateway. Both clients connected to `server.fisher.edu` on TCP port 45700. For example, Client 1 sends a move through FF-R1's Gi0/1 and out Gi0/3 to the server. The server replies through its gateway and R1 routes the reply back out Gi0/1. Client 2 uses Gi0/2 on its side of the router.

I enabled **220 ms RTT, 20 ms jitter, and 10% packet loss** on the FF-R1 Gi0/3 to FF-Server eth0 link. That put both players' game traffic through the same impaired link. I captured 186 packets with the capture filter `tcp port 45700` while playing three games. The [raw PCAP](sprint_5_degraded_network.pcap) is the CML export. The screenshots below show that recording in CML's packet viewer. I checked the frame numbers, filters, and timing fields in TShark, the command-line Wireshark analyzer.

![Active CML link condition for FF-R1 Gi0/3 and FF-Server eth0 showing 220 ms RTT, 20 ms jitter, and 10% loss](docs/sprint5/link-condition-detail.jpg)

**Retransmission and timeout.** The `tcp.analysis.retransmission` filter found eight frames. In game 001, the server sent the move 2 `STATE_UPDATE` to Client 2 in frame **28** at 28.389031 s and sent the same 235 bytes again in frame **29** at 29.559368 s (TCP sequence 466). Wireshark measured **1.170337 s** from the first send to the retry. Frame **30** acknowledges through byte 700. The trace shows how long TCP waited to retry when an ACK had not arrived.

![Retransmission list showing frame 29 from FF-Server to FF-Client2, sequence 466 and length 235](docs/sprint5/retransmissions.jpg)

![TCP analysis of frame 29 showing the RTO and pointing back to original frame 28](docs/sprint5/retransmission-timeout.jpg)

**Duplicate ACK and out-of-order delivery.** With `tcp.analysis.duplicate_ack`, frame **115** is a good example of a gap. Client 1 repeats ACK 1351 from frame 108 and selectively acknowledges 1787–1788 after seeing the server's later FIN. The server resends the missing data starting at 1351 in frame **117**, and frame **118** advances the cumulative ACK to 1788. Separately, `tcp.analysis.out_of_order` identifies frame **47** in game 001. The FIN at sequence 1787 appears in frame **46**, about 8.56 ms before the data segment at sequence 1351 in frame **47**. TCP delivers the application bytes in order even when the capture shows this reversal.

![Duplicate ACK list showing frame 115 repeating ACK 1351 and SACK for 1787–1788](docs/sprint5/duplicate-acks.jpg)

![Out-of-order frame 47 showing the earlier byte sequence 1351](docs/sprint5/out-of-order.jpg)

**RTT during a move.** In game 003, frame **139** carries the server's move 1 `STATE_UPDATE` to Client 1 at 139.222489 s. That client acknowledges it in frame **141** at 139.472886 s. Subtracting the timestamps gives **250.397 ms**, also shown by `tcp.analysis.ack_rtt` in frame 141. The difference is measured between a segment and its ACK, so it excludes the time the player took to choose a move.

![Frame 141 TCP analysis showing it acknowledges frame 139 with an RTT of 0.250397 seconds](docs/sprint5/state-update-rtt.jpg)

**Reconnection.** After two completed rounds, Forrest had two wins and Guest had two losses. In game 003 the first two moves placed X in cell 1 and O in cell 4. I ran Client 1 with zero socket linger for this test and used a timed interrupt to end it without sending `DISCONNECT`. Frame **149** is the resulting TCP reset. The server caught `ConnectionResetError`, kept the match in memory for 60 seconds, and sent Guest `STATE_PAUSED` in frame **150**.

I restarted `python3 client.py -i server.fisher.edu -p 45700 -n Forrest`. The server matched the alias to Player 1 and sent each client a `STATE_RESUME` (frames **156** and **158**, about 14.6 seconds after the reset). Both clients showed game 003, move 2, X in cell 1, O in cell 4, Player 1's turn, and the same scores as before the reset. The server then accepted moves 3, 4, and 5. The match ended with a normal Player 1 win.

![Server console showing ConnectionResetError, preserved state, STATE_RESUME, and the completed game](docs/sprint5/server-completed.jpg)

![Client 1 before and after reconnect showing the same board, turn, and two existing wins](docs/sprint5/client1-resume.jpg)

![Client 2 seeing STATE_PAUSED followed by the same STATE_RESUME snapshot](docs/sprint5/client2-resume.jpg)

## Part B — Architecture and retrospective

I kept the server on one `selectors.DefaultSelector` event loop. It watches the listener and both player sockets and only watches for writes when there are bytes to send. If a write is partial, that socket keeps the rest of the frame in its queue. Each socket has its own receive buffer too. Just one loop owns the board, turns, scores, player assignments, and reconnect timers, so checking a move and updating the board happen together. The server can close a failed socket and keep the player's slot and game state in memory.

A thread per client would make the socket reads easier to write with blocking I/O. It would also need a lock around the board and turn or a queue to hand requests to a game thread. I'd have to coordinate disconnect and timer events with those same updates. Threads have separate stacks and can incur scheduling and context-switch overhead as connections grow. Selectors use one thread and per-socket buffers, which fits two players and small messages. It takes more care to handle partial I/O, and a slow event handler can delay both players. For more matches I'd separate rooms and limit work per ready socket before considering multiple event loops or processes.

| Standard library | How the game uses it |
|---|---|
| `socket` | TCP connections, hostname resolution, nonblocking server I/O, and TCP keepalive settings where supported. |
| `selectors` | Waits for listening, readable, and writable sockets in one server loop. |
| `select` | Lets the interactive Unix client watch the socket while waiting for keyboard input. |
| `argparse` | Parses the hostname, port, and player name and provides `-h` help. |
| `json` | Encodes and decodes the ten application message types. Each compact UTF-8 object ends with one newline. |
| `dataclasses` | Holds the board, move results, player slots, connection buffers, and protocol errors. |
| `time` | Uses Unix time for message timestamps and monotonic time for the 60-second grace deadline. |
| `sys` | Reads CLI input, checks terminal support, and writes server startup errors to standard error. |

The exact framing rules from Sprint 1 helped. The same buffer already handled partial and combined reads, so I could add pause and resume messages without changing how frames cross the wire. Keeping the router's DHCP and DNS setup from Sprint 4 also let me repeat tests using the same hostname from both subnets. The automated reset test checks the board, score, turn, and role, and confirms a new alias cannot take the reserved slot.

The hardest part was separating a failed connection from the match itself. The old cleanup path immediately awarded a forfeit. With separate player slots, a reset can discard the socket and buffers while keeping the player's role. I also had to check packet sequence numbers and ACKs to distinguish TCP retries from slow player input. If I kept working on the project, I'd add a private resume token, save scores between server restarts, and test several rooms with slow clients to check fairness. For this lab the exact alias is enough to rejoin, and the server only holds state while it runs.
