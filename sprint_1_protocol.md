# Sprint 1 Protocol Blueprint

Forrest Fisher · Updated for the final implementation

The clients connect to `server.fisher.edu` over IPv4 TCP. The default lab command uses port 45700. The server owns the board and assigns Player 1 to X and Player 2 to O. Cell numbers 1–9 go from left to right, top to bottom.

## Framing

Each frame is one compact JSON object encoded as UTF-8 followed by a single line feed (`0x0A`). The object may occupy at most 4096 bytes before the delimiter. JSON string escapes stay inside the object. Each peer appends received bytes to a per-socket buffer, takes out every complete line in order, and keeps the unfinished suffix for the next read. This works for both a split frame and several frames in a single TCP read.

```text
{"version":1,"msg_type":"CONNECT","alias":"Forrest","timestamp":1796575000}\n
```

`\n` represents the delimiter byte. Empty lines, invalid UTF-8, invalid JSON, and JSON values other than objects produce `MALFORMED_JSON`. Oversized frames produce `FRAME_TOO_LARGE` and the server closes that connection after flushing the error if possible.

## Message schemas

Every message has `version` (integer `1`), `msg_type` (string from this table), and `timestamp` (nonnegative Unix seconds). The other top-level keys are listed below. Incoming messages use exact fields. A board is always nine entries, each `"X"`, `"O"`, or `null`. A player ID is `"Player_1"` or `"Player_2"`. The game ID is assigned by the server, such as `game-003`. The integer sequence starts at 0 and advances once per accepted move.

| Message | Direction | Other top-level keys | Payload fields |
|---|---|---|---|
| `CONNECT` | Client to server | `alias` (1–20 printable characters after trimming) | No payload. |
| `LOBBY_WAIT` | Server to first player | `game_id`, `player_id`, `payload` | `mark` = `"X"`, `players_connected` = 1, `message` (string). |
| `GAME_START` | Server to both | `game_id`, `sequence` = 0, `payload` | `roles` maps the two player IDs to their marks, `board`, `active_player` = `"Player_1"`. |
| `MOVE` | Client to server | `game_id`, `player_id`, `payload` | `cell` (integer 1–9). |
| `STATE_UPDATE` | Server to both | `game_id`, `sequence`, `payload` | `board`, `last_move` with the mover's `player_id` and `cell`, `active_player`. |
| `STATE_PAUSED` | Server to connected player | `game_id`, `sequence`, `payload` | `player_id` and `alias` of the missing player, `grace_seconds` = 60. |
| `STATE_RESUME` | Server to each connected player | `game_id`, recipient's `player_id`, `sequence`, `payload` | `board`, `active_player`, `scores` keyed by player ID, `waiting_for` (array of still-missing player IDs). |
| `ERROR` | Server to requesting peer | `game_id` and `player_id` (nullable), `payload` | `code` (string), `message` (string), `recoverable` (boolean). |
| `DISCONNECT` | Client to server | `game_id`, `player_id`, `payload` | `reason` = `"QUIT"`. |
| `GAME_OVER` | Server to reachable players | `game_id`, `sequence`, `payload` | `result` (`WIN`, `DRAW`, or `FORFEIT`), `winner` (player ID or null), `reason`, `final_board`, `active_player` = null, `leaderboard` (ranked score rows). |

Score rows contain `alias`, `wins`, `losses`, `draws`, `forfeits`, and `games_played`. All counts are nonnegative integers. Leaderboard rows also contain a one-based `rank`. Game-over reasons are `THREE_IN_A_ROW`, `BOARD_FULL`, `PLAYER_QUIT`, and `RECONNECT_TIMEOUT`.

For example, after two moves the server can send this snapshot to the returning Player 1. The other player's message has the same snapshot and its own recipient ID. On the wire this is serialized on one line.

```json
{
  "version": 1,
  "msg_type": "STATE_RESUME",
  "game_id": "game-003",
  "player_id": "Player_1",
  "sequence": 2,
  "payload": {
    "board": ["X", null, null, "O", null, null, null, null, null],
    "active_player": "Player_1",
    "scores": {
      "Player_1": {"alias": "Forrest", "wins": 2, "losses": 0, "draws": 0, "forfeits": 0, "games_played": 2},
      "Player_2": {"alias": "Guest", "wins": 0, "losses": 2, "draws": 0, "forfeits": 0, "games_played": 2}
    },
    "waiting_for": []
  },
  "timestamp": 1796575025
}
```

## Validation and recovery

- Before assigning a role, the server accepts only `CONNECT`. An exact alias match to a reserved slot takes priority over new lobby assignment. A different alias cannot take an assigned slot.
- A `MOVE` must pass checks for framing, version, schema, game ID, socket-bound player ID, pause state, active turn, and open cell before the server changes the board.
- `ERROR` codes include `MALFORMED_JSON`, `INVALID_PAYLOAD`, `UNEXPECTED_MESSAGE`, `UNSUPPORTED_VERSION`, `WRONG_TURN`, `OUT_OF_RANGE`, `CELL_OCCUPIED`, `GAME_PAUSED`, `GAME_ALREADY_OVER`, `SERVER_FULL`, and `FRAME_TOO_LARGE`. An unsupported version, an oversized frame, a full room, or a duplicate live lobby alias closes the connection after the error when possible.
- TCP EOF and socket failures in an active match close the failed socket, reserve the role for 60 seconds, and send `STATE_PAUSED` to the reachable peer. The player sends `CONNECT` on a new TCP socket with the same alias. `STATE_RESUME` carries the current sequence, which can equal the sequence already displayed. An empty `waiting_for` list allows moves again.
- An explicit `DISCONNECT` means quit. It awards the connected opponent a forfeit win immediately. Expiration awards the connected opponent a forfeit win with `RECONNECT_TIMEOUT`. If both players are absent when a deadline expires, the server abandons that match without scoring it. Lobby departures simply release the slot.

See the [final state machine](sprint_1_fsm.md) and the [original Sprint 1 blueprint](docs/protocol_blueprint.md).
