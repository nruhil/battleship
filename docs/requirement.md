# Battleship Backend System Requirements

## 1. Purpose
This document defines backend requirements for a Battleship game service that supports creating games, joining games, placing ships, taking turns, and determining winners.

## 2. Scope
The backend must expose APIs and business logic for:
- User-independent gameplay sessions (player identity can be anonymous or token-based).
- Two-player Battleship matches.
- Turn-based attacks and game-state management.
- Validation and persistence of game progress.

Out of scope:
- Frontend UI implementation.
- Real-time chat and social features.
- Ranking/leaderboard systems (optional future enhancement).

## 3. Core Domain Concepts
- **Game**: A single Battleship match between two players.
- **Player Slot**: Position within a game (Player A / Player B).
- **Board**: Grid owned by a player where ships are placed.
- **Ship**: Vessel with fixed length and orientation.
- **Coordinate**: Grid position (`row`, `column`) used for placement and attack.
- **Turn**: One valid attack action from the active player.
- **Shot Result**: `miss`, `hit`, or `sunk`.
- **Game Status**: `waiting`, `setup`, `in_progress`, `completed`, `cancelled`.

## 4. Functional Requirements

### 4.1 Game Lifecycle
1. The system shall allow a client to create a new game session.
2. The system shall return a unique game identifier.
3. The system shall allow a second player to join an existing game.
4. The game shall transition from `waiting` to `setup` when both player slots are filled.
5. The game shall transition to `in_progress` only after both players confirm valid ship placement.
6. The game shall transition to `completed` when one player's fleet is fully sunk.

### 4.2 Board and Ship Setup
1. The backend shall support configurable board size (default `10x10`).
2. The backend shall support configurable fleet composition (default lengths: `5, 4, 3, 3, 2`).
3. The system shall validate ship placements:
   - Within board boundaries.
   - No overlap with existing ships.
   - Orientation restricted to `horizontal` or `vertical`.
   - Exact fleet composition required.
4. The backend shall reject invalid placement requests with descriptive errors.
5. The backend shall lock a player's board after confirmation.

### 4.3 Gameplay Rules
1. The backend shall enforce strict turn order.
2. A player may attack exactly one coordinate per turn.
3. Repeated attacks on the same coordinate by the same player shall be rejected.
4. The shot result shall be computed and stored as one of: `miss`, `hit`, `sunk`.
5. Turn control shall transfer to the other player after a valid shot (configurable variant rules optional).
6. When all cells of all ships on a board are hit, the opposing player is declared winner.
7. After completion, attack actions shall be rejected.

### 4.4 State Retrieval
1. The backend shall provide endpoints to retrieve game summary and per-player view.
2. A player view shall include:
   - Own board with ship and hit status.
   - Opponent board masked except discovered shot results.
   - Current turn and game status.
3. Unauthorized access to another player's private board data shall be prevented.

### 4.5 Idempotency and Concurrency
1. The system shall prevent duplicate turn processing caused by retries.
2. The backend shall enforce atomic turn updates to avoid race conditions.
3. Concurrent attack requests for the same game shall result in only one accepted turn.

## 5. API Requirements (REST baseline)

### 5.1 Endpoints
- `POST /games` — create game.
- `POST /games/{gameId}/join` — join game.
- `POST /games/{gameId}/players/{playerId}/placement` — submit ship placement.
- `POST /games/{gameId}/players/{playerId}/ready` — confirm setup.
- `POST /games/{gameId}/players/{playerId}/attack` — fire at coordinate.
- `GET /games/{gameId}` — game summary.
- `GET /games/{gameId}/players/{playerId}/view` — player-specific game view.

### 5.2 Response and Error Handling
1. All endpoints shall return JSON.
2. Standard response envelope should include `data`, `error`, and `requestId`.
3. Error responses shall include machine-readable code and human-readable message.
4. Suggested status codes:
   - `200/201` success.
   - `400` validation error.
   - `401/403` auth/authz failures.
   - `404` game or player not found.
   - `409` conflict (out-of-turn, duplicate shot, already ready).

## 6. Data Model Requirements

### 6.1 Entities
- **games**: `id`, `status`, `board_size`, `created_at`, `updated_at`, `winner_player_id`.
- **players**: `id`, `game_id`, `slot`, `joined_at`, `is_ready`.
- **ships**: `id`, `game_id`, `player_id`, `type`, `length`, `start_row`, `start_col`, `orientation`.
- **shots**: `id`, `game_id`, `attacker_player_id`, `defender_player_id`, `row`, `col`, `result`, `turn_number`, `created_at`.
- **turn_state**: `game_id`, `current_player_id`, `turn_number`, `version`.

### 6.2 Persistence Constraints
1. Unique constraint on (`game_id`, `attacker_player_id`, `row`, `col`) for shot deduplication.
2. Referential integrity between game, players, ships, and shots.
3. Optimistic or pessimistic locking on turn state updates.

## 7. Security Requirements
1. Each player action shall be authenticated (session token/JWT/API token).
2. Authorization shall ensure players can only act within games they belong to.
3. Sensitive data (tokens, secrets) shall never be logged in plaintext.
4. Rate limiting shall be applied on attack and state endpoints.

## 8. Non-Functional Requirements
1. **Reliability**: game state consistency must be preserved under retries and concurrent requests.
2. **Performance**: attack and state read endpoints should respond under 300 ms at normal load.
3. **Scalability**: support horizontal scaling with stateless API instances.
4. **Observability**:
   - Structured logs with gameId/playerId/requestId.
   - Metrics: request latency, error rate, active games, completed games.
   - Audit trail for critical game actions.
5. **Maintainability**: game-rule logic must be isolated from transport/controller layer.

## 9. Validation and Testing Requirements
1. Unit tests for:
   - Ship placement validation.
   - Shot resolution (`miss/hit/sunk`).
   - Win condition detection.
   - Turn-order enforcement.
2. Integration tests for full game lifecycle: create → join → place → ready → attacks → win.
3. Concurrency tests to verify only one turn is accepted in race scenarios.
4. Contract tests for API schemas and error codes.

## 10. Future Enhancements (Optional)
- Computer AI opponent.
- Matchmaking service.
- WebSocket events for real-time turn updates.
- Leaderboard and player profiles.
