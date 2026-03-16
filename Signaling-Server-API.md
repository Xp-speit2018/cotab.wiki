# Signaling Server API

> **Auto-generated** — do not edit manually. Last updated: 2026-03-16

## Overview

The signaling server provides room management via REST and real-time peer coordination via WebSocket. It is compatible with the y-webrtc signaling protocol.

## Contents

- [REST Endpoints](#rest-endpoints)
- [WebSocket Protocol](#websocket-protocol)
  - [Authentication](#authentication)
  - [Client → Server Messages](#client--server-messages)
  - [Server → Client Messages](#server--client-messages)
- [Configuration](#configuration)

## REST Endpoints

All responses are `application/json`. CORS is enabled for all origins.

| Method | Path | Description | Status Codes |
|--------|------|-------------|-------------|
| `GET` | `/` | Health check | `200` |
| `POST` | `/api/rooms` | Create a new room | `201` |
| `GET` | `/api/rooms/:code` | Get room info | `200`, `400`, `404` |

### `GET /`

Health check.

**Response fields:**

- `status`
- `rooms`

### `POST /api/rooms`

Create a new room.

**Response fields:**

- `code`

### `GET /api/rooms/:code`

Get room info.

**Response fields:**

- `code`
- `topic`
- `peerCount`
- `peers`
- `createdAt`

## WebSocket Protocol

Connect via `ws://host:port` (or `wss://` in production).

### Authentication

Authentication is required before any other message can be sent.

**Option 1 — Query parameters:**

```
ws://host:port?roomCode=A3K7M2&name=Alice
```

**Option 2 — Auth message** (first message after connecting):

```json
{ "type": "auth", "name": "Alice", "roomCode": "A3K7M2" }
```

On success the server responds with `auth-ok`. On failure it responds with `auth-error`.

### Client → Server Messages

| Message Type | Fields | Description |
|-------------|--------|-------------|
| `auth` | `name: string`, `roomCode: string` | Authenticate with a room code and display name |
| `subscribe` | `topics: string[]` | Subscribe to one or more topics for message relay |
| `unsubscribe` | `topics: string[]` | Unsubscribe from one or more topics |
| `publish` | `topic: string` | Publish a message to all other subscribers of a topic |
| `ping` | — | Application-level keepalive ping |

#### `auth`

Authenticate with a room code and display name.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"auth"` | Yes |
| `name` | `string` | Yes |
| `roomCode` | `string` | Yes |

#### `subscribe`

Subscribe to one or more topics for message relay.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"subscribe"` | Yes |
| `topics` | `string[]` | Yes |

#### `unsubscribe`

Unsubscribe from one or more topics.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"unsubscribe"` | Yes |
| `topics` | `string[]` | Yes |

#### `publish`

Publish a message to all other subscribers of a topic.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"publish"` | Yes |
| `topic` | `string` | Yes |

#### `ping`

Application-level keepalive ping.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"ping"` | Yes |

### Server → Client Messages

| Message Type | Fields | Description |
|-------------|--------|-------------|
| `auth-ok` | `roomTopic: string`, `peers: Array<{ id: string; name: string }>` | Authentication succeeded, includes room topic and current peer list |
| `auth-error` | `reason: string` | Authentication failed with a reason string |
| `peer-joined` | `peerId: string`, `name: string` | A new peer joined the room |
| `peer-left` | `peerId: string`, `name: string` | A peer left the room |
| `pong` | — | Response to a ping message |

#### `auth-ok`

Authentication succeeded, includes room topic and current peer list.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"auth-ok"` | Yes |
| `roomTopic` | `string` | Yes |
| `peers` | `Array<{ id: string; name: string }>` | Yes |

#### `auth-error`

Authentication failed with a reason string.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"auth-error"` | Yes |
| `reason` | `string` | Yes |

#### `peer-joined`

A new peer joined the room.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"peer-joined"` | Yes |
| `peerId` | `string` | Yes |
| `name` | `string` | Yes |

#### `peer-left`

A peer left the room.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"peer-left"` | Yes |
| `peerId` | `string` | Yes |
| `name` | `string` | Yes |

#### `pong`

Response to a ping message.

| Field | Type | Required |
|-------|------|----------|
| `type` | `"pong"` | Yes |

## Configuration

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX_NAME_LENGTH` | `32` | — |
| `PORT` | `4444 (env override)` | — |
| `HEARTBEAT_INTERVAL_MS` | `30_000` | — |
| `ROOM_CODE_LENGTH` | `6` | — |
| `GRACE_PERIOD_MS` | `60_000` | — |
