# Sprint 2 Concurrency Design

Forrest Fisher · Updated for the final implementation

One `selectors.DefaultSelector` loop runs the server. It registers the nonblocking listener for reads and accepts new TCP sockets until `accept()` would block. Each socket has a receive buffer for incomplete NDJSON frames and a send queue for unwritten bytes. The loop watches for writes only while a queue has data. A partial `send()` leaves the remaining bytes queued for the next ready event. The 64 KiB output limit prevents a slow socket from growing an unlimited queue.

The loop owns both player slots, the match and its sequence, the reconnect deadlines, and all score rows. Turns and validation run on that one loop. A message cannot advance the turn before the previous message's validation and board update finish. This gives two simultaneous TCP sessions without per-client threads, locking, or a thread-to-thread message queue.

```mermaid
sequenceDiagram
    participant X as Client 1 (X)
    participant S as Selector server
    participant O as Client 2 (O)
    X->>S: MOVE game-003 Player_1 cell 1
    Note over S: Check game ID, socket identity, turn and cell
    par Same accepted move snapshot
        S-->>X: STATE_UPDATE sequence 1
    and
        S-->>O: STATE_UPDATE sequence 1
    end
    X-xS: TCP reset
    Note over S: Close socket and retain slot and state for 60 seconds
    S-->>O: STATE_PAUSED
    O->>S: MOVE during pause
    S-->>O: ERROR GAME_PAUSED
    X->>S: CONNECT with the same alias on a new socket
    Note over S: Reattach Player_1 and copy the saved board and scores
    par Same saved game state
        S-->>X: STATE_RESUME for Player_1
    and
        S-->>O: STATE_RESUME for Player_2
    end
```

For `STATE_UPDATE` and `GAME_OVER`, the server encodes once and queues the same frame for both players before handling the next move. Each `STATE_RESUME` includes its recipient's ID and the same game snapshot. TCP may deliver the frames at different times. The sequence and board let clients display the same result. The interactive Unix clients watch input and the server socket together so a pause message can display while a player is choosing a move.

The server compares reconnect deadlines with a monotonic clock while polling the selector. It discards a failed socket's buffers immediately. On timeout with a connected opponent, it records the forfeit once and queues the final result. The leaderboard stays in memory across matches. It records one win and one loss for a decisive result, one draw for each player in a tie, and one forfeit for a player who quits or misses the deadline.

See the [original Sprint 2 specification](docs/concurrency_design.md) and the [Sprint 5 report](sprint_5_report.md) for the trade-offs and test results.
