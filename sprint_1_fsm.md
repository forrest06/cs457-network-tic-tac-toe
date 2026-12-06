# Sprint 1 Game State Machine

Forrest Fisher · Updated for the final implementation

```mermaid
stateDiagram-v2
    [*] --> Lobby
    Lobby --> Lobby: First CONNECT assigns X and sends LOBBY_WAIT
    Lobby --> Lobby: Waiting player leaves and frees slot
    Lobby --> PlayerTurn: Second CONNECT assigns O and sends GAME_START
    PlayerTurn --> PlayerTurn: Invalid move sends ERROR
    PlayerTurn --> PlayerTurn: Legal nonterminal move sends STATE_UPDATE
    PlayerTurn --> Paused: Socket fails and server reserves the slot
    PlayerTurn --> GameOver: Win, draw, or intentional quit
    Paused --> Paused: Check failed move or another socket drops
    Paused --> Paused: One slot reattaches while another is absent
    Paused --> PlayerTurn: Both slots connected and STATE_RESUME sent
    Paused --> GameOver: Deadline or quit with a connected opponent
    Paused --> Lobby: Deadline or quit with both players absent
    GameOver --> Lobby: Flush queued results and close match sockets
```

| State | What the server does |
|---|---|
| Lobby | Listens for TCP connections, checks `CONNECT`, and assigns Player 1/X then Player 2/O. The server starts the board at sequence 0 on Player 1's turn. |
| Player turn | Checks game ID and socket identity. The active player can select an empty cell 1–9. A winning row, column, or diagonal ends the game. A full board with no win is a draw. A valid nonterminal move increments the sequence and switches the player. |
| Paused | Holds the game ID, board, sequence, current turn, and scores in memory. The missing player has a 60-second deadline. Moves receive `GAME_PAUSED`. Matching aliases can reattach to reserved slots. |
| Game over | Sets the active player to null, freezes the board, records the score once, and sends the result and leaderboard. After the output is flushed or the socket fails, the server closes the match sockets and opens the next lobby. |

Every accepted move, including a winning or drawing move, advances the sequence exactly once. An out-of-turn or occupied-cell request leaves the board, turn, and score alone. A TCP reset in the middle of a match also leaves those values alone. If the missing player returns before the deadline, the server sends both clients the saved board, score, and turn using `STATE_RESUME`. If only one player returns and the other is still absent, the board stays paused.

The [wire schemas](sprint_1_protocol.md) define the messages in the diagram. The [original Sprint 1 FSM](docs/fsm_specification.md) records the earlier project design.
