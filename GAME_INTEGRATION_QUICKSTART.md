# Game Integration Quick-Start — Steam

One-page guide for game developers integrating Gamers Lab into a Steam multiplayer game.
Covers the full loop: login, match, events, scores, and logout.

---

## Prerequisites

| What | Where to get it |
|---|---|
| Game auth key (`X-Game-Key`) | Created in the Gamers Lab dashboard under API Keys. Use a `development` key for testing, `production` for live. |
| Steam tenant auth config | Dashboard → Tenant → Auth Providers → Steam. Requires `apiKey`, `appId`, and `webApiIdentity`. |
| Event definitions | Dashboard → Tenant → Event Definitions. Create at least one match-scoped definition (e.g. `kill`, `assist`). Or enable auto-create in tenant settings. |

In all request examples below, fields marked with `*` are **required**. Unmarked fields are optional.

This quick-start intentionally omits source-signing fields for the simplest Steam integration.
The same game write endpoints also accept signed payloads, but the unsigned examples in this
guide only work when source signing is optional or disabled for your tenant/table configuration.

All game write endpoints use the same game key header:

```
X-Game-Key: gk_live_...
```

Game write endpoints below also require a player bearer token:

```
Authorization: Bearer <accessToken>
```

That includes:
- all game write endpoints: create match, join, leave, end, submit results, submit match events, and submit player events

### Player JWT Ownership Rules

Game write endpoints require a valid player JWT so writes can be tied to the player who made
the request. Some actions also require the request body identity to match the `player_id` claim
inside that JWT.

| Action | Endpoint | JWT ownership rule |
|---|---|---|
| Create match | `POST /api/game/matches` | If `players` is supplied, the authenticated bearer player must be one of them. Empty match creation is allowed. |
| Join match | `POST /api/game/matches/join` | `playerId` must match the authenticated bearer token player. |
| Leave match | `POST /api/game/matches/leave` | `playerId` must match the authenticated bearer token player. |
| End match | `POST /api/game/matches/end` | Requires a valid player bearer token, but the JWT player does not need to be in the match. |
| Submit match events | `POST /api/game/events` | Each event actor resolved from `matchPlayerId` must match the authenticated bearer token player. |
| Submit player events | `POST /api/game/player-events` | Each event's `playerId` must match the authenticated bearer token player. |
| Submit results | `POST /api/game/matches/results` | `playerId` must match the authenticated bearer token player. |

Player auth refresh and logout use the `refreshToken` in the request body and do not require
an `Authorization` header. Logout also requires the `sessionId` from the login response so the
API can end the correct login session.

---

## Flow Overview

```
Login ──► Create Match ──► Join (late joiners) ──► Submit Events ──► End Match ──► Submit Results ──► Logout
  │                                                                                                      │
  └── Refresh token periodically (keeps session alive) ──────────────────────────────────────────────────┘
```

---

## Player State — What to Cache

As you move through the lifecycle, build up a per-player state object like this. Each step
populates a section, and later API calls pull values from it.

```jsonc
{
  "tenantId": "tenant-guid",
  "playerId": "player-guid-1",
  "username": "76561198000000000",
  "displayName": "Player One",
  "auth": {
    "accessToken": "eyJ...",
    "refreshToken": "rt_...",
    "tokenType": "Bearer",
    "expiresIn": 7200,
    "sessionId": "login-session-guid"
  },
  "currentMatch": {                     // populated after match create/join
    "matchSessionId": "match-session-guid",
    "matchPlayerId": "match-player-guid-1",
    "isHost": true,
    "teamId": 1,
    "teamLabel": "Counter-Terrorists",
    "joinedAt": "2026-04-14T18:00:00Z"
  }
}
```

- `tenantId`, `playerId`, `username`, `displayName` — from login response (step 1)
- `auth.*` — from login response; update `accessToken` and `refreshToken` on every refresh (step 2)
- `currentMatch.*` — from match create (step 3) or join (step 4) response; clear on match end or leave

---

## 1. Log In a Player

The game server obtains a Steam Web API auth ticket via `ISteamUser::GetAuthTicketForWebApi`
and forwards it to Gamers Lab.

`POST /api/player-auth/login`

```jsonc
{
  "provider": "Steam",
  "token": "<steam_web_api_auth_ticket_hex>",
  "createAccountIfMissing": true,
  "clientInfo": {
    "platform": "PC_Windows",
    "clientVersion": "1.0.0",
    "clientBuild": "12345"
  },
  "deviceInfo": {
    "deviceFingerprint": "abc-unique-device-id",
    "hardwareModel": "Custom PC"
  }
}
```

Required fields:
- `provider`
- `token`

Conditionally required:
- `clientInfo.platform` if `clientInfo` is supplied
- `deviceInfo.deviceFingerprint` if `deviceInfo` is supplied

Notes:
- For Steam, `username` and `displayName` are auto-synced from Steam on login, so you do not need to send them.
- `clientInfo` and `deviceInfo` are independent.
- Send `clientInfo` when you want platform/version logged on the session.
- Send `deviceInfo` only when you have a stable fingerprint and want device registration/blocking.

**Response** (`200 OK`; `isNewPlayer` tells you whether the account was created):

```jsonc
{
  "accessToken": "eyJ...",             // short-lived JWT (2 hours)
  "refreshToken": "rt_...",            // 14-day TTL, rotates on every use
  "tokenType": "Bearer",               // Save this token for all future calls for user
  "expiresIn": 7200,
  "playerId": "...",                   // cache this value for future use to refer to this player on GL
  "username": "76561198000000000",     // Steam ID (synced from provider on each login)
  "displayName": "Player One",         // Steam persona name (synced from provider on each login)
  "tenantId": "...",                   // this is your 'product/tenant ID'. Fixed value.
  "sessionId": "...",                  
  "isNewPlayer": true                  // returns true if this is the first time a player has signed in (new account created)
}
```

Store `accessToken`, `refreshToken`, `playerId`, and `sessionId` on the client.

---

## 2. Keep the Session Alive

There is no dedicated heartbeat endpoint. Call refresh before the access token expires.

`POST /api/player-auth/refresh`

```jsonc
{ "refreshToken": "rt_..." }              // *
```

Returns a new 2-hour access token + new 14-day refresh token. The old refresh token is
immediately revoked.

Refresh does not currently update the match login session freshness window used by match
create/join. If the cached `sessionId` is older than 2 hours, log in again and use the new
`sessionId` before creating or joining a match.

---

## 3. Create a Match

Called by the game server when a match lobby is ready. A "match" is required for all games, even single player games. A match for example could be a single level in Super Mario Brothers. 

`POST /api/game/matches`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "idempotencyKey": "match-abc-123", // random GUID to prevent duplication of calls by accident
  "levelName": "de_dust2", // level or map name as a string
  "isMultiplayer": true, // true or false only
  "startedAt": "2026-04-14T18:00:00Z", // ISO 8601 UTC (trailing Z)
  "metadata": { "mode": "competitive", "region": "us-east" }, // can be left as null, only required if you want extra logging
  "players": [
    {
      "playerId": "<playerId_from_login>", // pass the global player ID from login
      "loginSessionId": "<sessionId_from_login>", // pass the login Session ID
      "joinedAt": "2026-04-14T18:00:00Z", // optional set UTC time (defaults to match startedAt)
      "teamId": 1, // number value only
      "teamLabel": "Counter-Terrorists", // string for display purposes
      "isHost": true // if the player is the 'host of the match'. Some games dont have hosts.
    },
    {
      "playerId": "<player2_id>",
      "loginSessionId": "<player2_sessionId>",
      "joinedAt": "2026-04-14T18:00:00Z",
      "teamId": 2,
      "teamLabel": "Terrorists",
      "isHost": false
    }
  ]
}
```

Required fields:
- `idempotencyKey`
- `levelName`
- `startedAt`
- `isMultiplayer`

Conditionally required:
- `players[].playerId` if `players` is supplied
- `players[].loginSessionId` if `players` is supplied

Defaults / notes:
- `players` is optional; you can create a match with no initial players
- `players[].joinedAt` defaults to `startedAt`
- `metadata`, `players[].teamId`, `players[].teamLabel`, and `players[].isHost` are optional
- If `players` is supplied, the authenticated bearer player must be one of them
- If `players` is omitted or empty, empty match creation is allowed

**Response:**

```jsonc
{
  "alreadyProcessed": false,
  "matchId": "<matchSessionId>",       // use this for all match operations
  "players": [
    { "matchPlayerId": "...", "playerId": "...", "loginSessionId": "..." },
    { "matchPlayerId": "...", "playerId": "...", "loginSessionId": "..." }
  ],
  "errors": []
}
```

Store each player's `matchPlayerId`: this is that player's match-scoped ID for this specific
match. 

The `playerId` remains the player's global identity across the platform. Match events use
`matchPlayerId`; leave and results use `playerId`.

---

## 4. Add Late Joiners

One join call per player.

`POST /api/game/matches/join`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "idempotencyKey": "join-player3",
  "matchSessionId": "<matchSessionId>",
  "playerId": "<player3_id>",
  "loginSessionId": "<player3_sessionId>",
  "joinedAt": "2026-04-14T18:05:00Z",     // defaults to now
  "teamId": 2,
  "teamLabel": "Terrorists",
  "isHost": false
}
```

Required fields:
- `idempotencyKey`
- `matchSessionId`
- `playerId`
- `loginSessionId`

Defaults / notes:
- `joinedAt` defaults to the current UTC time if omitted
- `teamId`, `teamLabel`, and `isHost` are optional
- `playerId` must match the authenticated bearer token player

**Response:**

```jsonc
{
  "alreadyProcessed": false,
  "matchSessionId": "...",
  "playerId": "...",
  "matchPlayerId": "...",
  "loginSessionId": "...",
  "joinedAt": "2026-04-14T18:05:00Z",
  "eventType": "joined"
}
```

Join requires a fresh login session (activity within the last 2 hours — see session note in section 2).

---

## 5. Set the Host

The host flag is set per player at create or join time via `"isHost": true`. The platform does
not currently enforce a single-host rule, so a match can have zero, one, or multiple players
marked as host. Host cannot be transfered. A player must leave and rejoin the match to change host role. No special powers are associated with the host role.
It acts as a "tag" for permissions on data output. For example data permissions may allow the host to see match details without a delay, while other players may not.
Data permissions are set per game. (Delays are not set by default, this is an example only).

---

## 6. Submit Match Events

Match events track in-game actions (kills, assists, objectives). Each event is tied to the
actor's `matchPlayerId` and the match session.

`POST /api/game/events`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "events": [
    {
      "matchSessionId": "<matchSessionId>",
      "matchPlayerId": "<actor_matchPlayerId>",          // actor's match-scoped player ID
      "eventDefinitionId": "<kill_definition_id>",       // use this if you already know the definition ID
      "idempotencyKey": "kill-001",
      "value": 1,
      "occurredAt": "2026-04-14T18:02:30Z",
      "targetMatchPlayerId": "<victim_matchPlayerId>"    // optional; must be in same match
    },
    {
      "matchSessionId": "<matchSessionId>",
      "matchPlayerId": "<actor_matchPlayerId>",
      "eventDefinitionId": "<assist_definition_id>",
      "idempotencyKey": "assist-001",
      "value": 1,
      "occurredAt": "2026-04-14T18:02:30Z"
    },
    {
      "matchSessionId": "<matchSessionId>",
      "matchPlayerId": "<actor_matchPlayerId>",
      "eventKey": "kill",                                // use this if you do not have eventDefinitionId
      "eventValue": "wolf",
      "idempotencyKey": "kill-002",
      "value": 1,
      "occurredAt": "2026-04-14T18:03:10Z"
    }
  ]
}
```

Required fields for each event:
- `matchSessionId`
- `matchPlayerId`
- `idempotencyKey`
- `occurredAt`

One of these is required for each event:
- `eventDefinitionId`
- or `eventKey`

Defaults / notes:
- `matchPlayerId` is the actor's match-scoped ID for this specific match
- `targetMatchPlayerId` is the target's match-scoped ID for this specific match
- `targetMatchPlayerId` is optional, but if present it must belong to the same match
- `value` is the optional numeric payload for the event, such as `1`, `25`, or `350`
- `eventValue` is optional and can be used with `eventKey` to distinguish definition variants
- `value` is not the same as `eventValue`; `value` is the numeric event payload
- every event in the batch needs its own `idempotencyKey`
- the actor resolved from `matchPlayerId` must match the authenticated bearer token player

**Response**:

```jsonc
{
  "records": [
    { "index": 0, "eventRecordId": "...", "eventDefinitionId": "...", "matchPlayerId": "...", "matchSessionId": "..." }
  ],
  "warnings": [],
  "errors": []
}
```

What this means:
- accepted events appear in `records`
- rejected events appear in `errors` with their original `index`
- one bad event does not fail the whole batch
- `warnings` is used when the event was accepted but something was adjusted or inferred

### Definition resolution

Events can reference a definition by `eventDefinitionId` (preferred) or by `eventKey` with
optional `eventValue` as a fallback. If auto-create is enabled on the tenant, unknown
key/value pairs create a new definition automatically. If auto-create is disabled, unknown
key/value pairs fail with `422`.

### targetMatchPlayerId

Optional. When provided, the target must belong to the same match session. Read endpoints
resolve it to a `targetPlayerId` automatically. The target is not included in the write response.
Redaction rules apply equally to actor and target identities.

---

## 7. Submit Player Events

Player events are not tied to a match. Use them for lobby actions, menu interactions, or any
telemetry outside of a match context.

`POST /api/game/player-events`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "events": [
    {
      "playerId": "<playerId>",                           // *
      "eventDefinitionId": "<lobby_chat_definition_id>", // * (or use eventKey, optionally eventValue)
      "idempotencyKey": "chat-001",                      // *
      "value": 1,
      "occurredAt": "2026-04-14T17:55:00Z"               // *
    }
  ]
}
```

Same partial-success response shape as match events. Player event definitions must have scope
`player` or `both`. Each event's `playerId` must match the authenticated bearer token player.

---

## 8. End the Match

`POST /api/game/matches/end`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "idempotencyKey": "end-match-abc-123",  // *
  "matchSessionId": "<matchSessionId>",  // *
  "endReason": "completed",              // * — completed | abandoned | timeout | server_error | host_disconnect
  "endedAt": "2026-04-14T18:30:00Z",    // *
  "metadata": { "winningTeam": 1 }
}
```

---

## 9. Submit Results / Scores

Called after end. One result per request. Uses the player's global `playerId` (not `matchPlayerId`), and the bearer token must match that same player.

`POST /api/game/matches/results`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "idempotencyKey": "results-player1-match-abc-123", // unique per player result write
  "matchSessionId": "<matchSessionId>",              // the match this result belongs to
  "playerId": "<playerId_from_login>",               // your global player ID
  "result": "win",                                   // win | loss | draw | forfeit | disconnect | incomplete | continue
  "finalScore": 2500,
  "matchPosition": 1,                                // placement/rank
  "recordedAt": "2026-04-14T18:30:05Z"
}
```

Required fields:
- `idempotencyKey`
- `matchSessionId`
- `playerId`
- `result`
- `recordedAt`

Defaults / notes:
- This endpoint is self-only. Submit one result per player.
- `playerId` must match the authenticated bearer token player.
- `playerId` is the player's global identity across the platform, not the match-scoped `matchPlayerId`.
- If you need to record results for multiple players, call this endpoint once per player.

---

## 10. Player Leaves (optional)

If a player disconnects or leaves mid-match, record it explicitly.

`POST /api/game/matches/leave`

Header: `Authorization: Bearer <accessToken>`

```jsonc
{
  "idempotencyKey": "leave-player2",      // *
  "matchSessionId": "<matchSessionId>",  // *
  "playerId": "<player2_id>",            // *
  "occurredAt": "2026-04-14T18:20:00Z", // *
  "reason": "disconnect"
}
```

Leave does not require a fresh login session window, but it still requires a valid bearer token.

---

## 11. Log Out

`POST /api/player-auth/logout`  

```jsonc
{
  "refreshToken": "rt_...",                  // *
  "sessionId": "<sessionId_from_login>",   // *
  "playerId": "<playerId>",               // for session logging
  "tenantId": "<tenantId>",               // for session logging
  "deviceId": "<deviceId>"                // for device correlation
}
```

`refreshToken` is required because logout revokes it so it cannot be used to mint new access
tokens. The access token remains valid until its natural expiry.

`sessionId` is required so the API can identify and end the correct login session. If the
player is still in an active match, the system automatically appends a leave event for that
player using this session.

---

## Match Events vs Player Events

| | Match events | Player events |
|---|---|---|
| Endpoint | `POST /api/game/events` | `POST /api/game/player-events` |
| Identity key | `matchPlayerId` + `matchSessionId` | `playerId` |
| Requires active match | Yes | No |
| Supports `targetMatchPlayerId` | Yes | No |
| Definition scope | `match` or `both` | `player` or `both` |
| Table | `game_app_event_records` | `game_app_player_events` |

---

## Idempotency

Every write endpoint requires an `idempotencyKey` (max 64 characters, tenant-scoped).
Duplicate keys with the same payload replay the original response. Reusing a key with a
different payload returns a conflict. Use deterministic keys (e.g. `match-{matchId}`,
`kill-{matchId}-{tick}`) so retries are safe.

---

## Common Errors

| Code | Meaning | Typical cause |
|---|---|---|
| 400 | Bad request | Missing required field or malformed JSON |
| 401 | Unauthorized | Invalid or missing `X-Game-Key` / invalid or expired bearer token |
| 403 | Forbidden | Player is banned, or device is blocked |
| 404 | Not found | Match, player, or definition does not exist |
| 409 | Conflict | Target match player belongs to a different session |
| 410 | Session expired | Login session inactive for 2+ hours (create/join only) |
| 422 | Validation error | Definition disabled, wrong scope, or `Guid.Empty` submitted |
| 429 | Rate limited | Too many requests for this game key or authenticated player |
